---
title: 'RxJS 7.8.2 Angular 應用：HttpClient、async pipe、takeUntilDestroyed 與 toSignal'
categories:
  - 前端
  - Angular
tag:
  - RxJS
  - Angular
date: 2027-03-09 12:00:00
updated: 2027-03-09 12:00:00
---

![](assets/images/banner/angular.png)

RxJS 7.8.2 系列的收尾篇：Angular 22 預設用 signal 管狀態，RxJS 還該留在哪裡？OrderDesk 的搜尋框、30 秒自動刷新、分類快取，正好落在兩邊的交界。閱讀順序：邊界畫在哪裡 → `HttpClient` 與 `async` pipe 的訂閱規則 → `takeUntilDestroyed` 防洩漏 → `toSignal`／`toObservable` 的行為與陷阱 → 完整的搜尋與輪詢範例 → Signals 與 RxJS 的決策指南 → toSignal 錯誤／SSR 邊界 → 路由、表單與 WebSocket → 測試與易混點 → 接下來的 NgRx SignalStore 系列 → 名詞。

<!-- more -->

本篇鎖定 RxJS 7.8.2 與 Angular 22.2.7，把前面留下的待辦收在一起：{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 的「兩個 `async` pipe 兩次請求」、{% post_link angular-22-signals Angular 22.2.7 響應式狀態 %} 說「改用 `toObservable` 加 `switchMap`」卻沒展開的搜尋，以及 {% post_link angular-22-production Angular 22.2.7 專業實務 %} 說「完整機制見這篇」的 `takeUntilDestroyed`。分類快取的 `shareReplay` 見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}；運算子與高階映射見 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}、{% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}、{% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}；流的基礎見 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}。元件、DI、路由背景見 {% post_link angular-22-components Angular 22.2.7 元件 %}、{% post_link angular-22-di Angular 22.2.7 依賴注入 %}、{% post_link angular-22-routing Angular 22.2.7 路由 %}。

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名檔放進 Angular 22.2.7 的 standalone 專案（路徑以 `src/app/` 為根；`OrderService`、`API_BASE_URL`、`CategoryService` 都來自前面的文章）。API 行為對照 angular.dev 22 版的 RxJS interop 指南（`takeUntilDestroyed`、`toSignal`、`toObservable`）與 RxJS 7.8 文件；請在自己的專案用 DevTools（Console／Network）對照文中的觀察點。`AbortController` 取消請求以 Chromium／Firefox 現行實作為準；若 `provideHttpClient` 仍走舊 XHR 後端，Network 的 canceled 標示可能略有不同，但退訂即中止的語意不變。
{% endnote %}

{% note info %}
**本篇在系列裡的位置**
這是 RxJS 7 系列最後一篇「應用篇」：前面把 Observable、運算子、多播講完，這裡專門回答「在 Angular 22 專案裡，這些東西放哪裡、怎麼退訂、怎麼跟 signal 交接」。讀完之後若狀態開始跨多頁面共用，再進 {% post_link ngrx-22-why-signal-store NgRx 22 為何要 Store %} 系列；`rxMethod` 吃的就是你在這篇練熟的管線。
{% endnote %}

{% note primary %}
**先備知識**
假設你已經會：standalone 元件、`inject()`、`signal`／`computed`、`HttpClient` 回傳 Observable。若 `toSignal` 的注入環境報錯看不懂，先補 {% post_link angular-22-di Angular 22.2.7 依賴注入 %}；若還分不清 cold／hot，先補 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}。本篇不再重講運算子本身，只講它們在 Angular 邊界上的位置。
{% endnote %}

# Signals 與 RxJS 的邊界

Angular 22 已經有 signal，RxJS 為什麼沒有被取代，兩者各擅長什麼，以及邊界的轉換要發生在哪裡。

## 兩種資料

OrderDesk 後台裡有兩種長得很不一樣的資料。第一種是**狀態**：目前選中的訂單、篩選條件、購物車件數。它們的共同點是「任何時刻都有一個目前值，讀的人同步拿到」，變了就通知。第二種是**時間上的事件流**：使用者在搜尋框一連串的輸入、每 30 秒的刷新、伺服器推來的新訂單通知、一次可被取消的 HTTP 請求。它們的共同點是「值是隨時間陸續到來的，而且你常想對『時間』做事」：等一下再處理（debounce）、新的來了就丟掉舊的（取消）、把兩個來源合起來。

signal 是為第一種設計的：永遠有值、同步讀取、依賴自動追蹤、不需要退訂。RxJS 是為第二種設計的：描述「值如何隨時間到來」，並提供一整組處理時間的運算子。拿 signal 去做 debounce 與取消，需要自己寫計時器與競態處理；拿 RxJS 去存目前狀態，要處理「沒有初始值」「晚訂閱錯過值」「什麼時候退訂」。**各用在自己擅長的地方，在邊界轉換**，就是這一篇的全部立場。

## OrderDesk 櫃檯頁上的交界

用一個具體畫面把邊界釘死。OrderDesk 櫃檯頁上方是搜尋框，中間是待處理訂單清單，右側是目前選中的訂單明細，底下有一顆「每 30 秒自動刷新」的開關。拆開之後：

- **搜尋關鍵字的「目前字串」**可以是 signal，也可以是 `FormControl`；但「輸入後要等 300 毫秒、取消上一次請求」一定是 RxJS。
- **清單資料**來自 HTTP，本質是 Observable；進模板前通常轉成 signal（或用 `async` pipe）。
- **目前選中的訂單 id**是同步 UI 狀態 → `signal`。
- **明細內容**若依選中 id 去請求 → `toObservable(selectedId)` 再 `switchMap` 打 API，最後 `toSignal`。
- **30 秒刷新**是時間來源 → `timer`／`interval`，必須處理退訂。

{% mermaid graph TB %}
UI["櫃檯頁 UI"] --> KW["關鍵字<br/>FormControl / signal"]
UI --> SEL["選中訂單 id<br/>signal"]
UI --> POLL["自動刷新開關<br/>signal"]
KW -->|"toObservable 或 valueChanges"| RX["RxJS 管線<br/>debounce / switchMap"]
SEL -->|"toObservable"| RX
POLL -->|"toObservable"| RX
RX -->|"HttpClient"| API["/api/orders"]
RX -->|"toSignal"| VIEW["清單／明細 signal"]
VIEW --> UI
classDef sig fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef rx fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
classDef net fill:#ffe9d6,stroke:#e65100,color:#bf360c
class SEL,POLL,VIEW sig
class KW,RX rx
class API net
{% endmermaid %}

## 邊界的樣子

資料從外部世界進來時，很多是 Observable（`HttpClient`、表單的 `valueChanges`、Router 事件）；進到畫面時，模板要的是同步可讀的值（signal）。轉換發生在中間：

{% mermaid graph LR %}
A["HttpClient<br/>valueChanges<br/>Router 事件"] --> B["RxJS 管線<br/>debounceTime<br/>switchMap<br/>catchError"]
B -->|"toSignal"| C["signal<br/>computed"]
C --> D["模板<br/>@if / @for"]
C -->|"toObservable"| B
classDef rx fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
classDef sig fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class A,B rx
class C,D sig
{% endmermaid %}

藍色是 RxJS 的領地，綠色是 signal 的領地。兩條橋都在 `@angular/core/rxjs-interop`：`toSignal` 從 Observable 走向 signal，`toObservable` 反方向。**橋要少而明確**：管線在藍色這邊整段寫完，只在最後一步 `toSignal`；不要在兩邊來回過好幾次。

## 錯：什麼都先轉成 signal

常見的「統一成 signal」衝動會長這樣：

```ts everything-signal.wrong.ts
// everything-signal.wrong.ts —— 錯：先 toSignal，再在 effect 裡自己做 debounce
import { Component, effect, inject, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { OrderService } from './order.service';

@Component({ selector: 'app-bad-search', template: `…` })
export class BadSearch {
  private readonly orders = inject(OrderService);
  protected readonly keyword = signal('');
  protected readonly rows = signal<{ id: string }[]>([]);

  constructor() {
    effect((onCleanup) => {
      const q = this.keyword();
      const handle = setTimeout(() => {
        // 沒有取消上一筆 HTTP；競態靠運氣
        this.orders.search(q).subscribe((rows) => this.rows.set(rows));
      }, 300);
      onCleanup(() => clearTimeout(handle));
    });
  }
}
```

**解析**

- 你用 `effect`＋`setTimeout` 手刻了一個殘缺的 `debounceTime`。
- HTTP 訂閱沒有跟「新的關鍵字」綁在一起取消，慢的舊回應仍可能蓋掉新結果。
- 錯誤處理、loading 狀態都要再手寫一遍。

正解是把「時間」留在 RxJS：`toObservable(keyword)` → `debounceTime` → `switchMap` → `toSignal`。後面章節會寫完整版。

## 勉強：整頁只用 async pipe

另一個極端是拒絕 signal，模板到處 `| async`。在 Angular 22 能跑，但會碰到：

- 同一個 Observable 寫兩次 `| async` → 兩次訂閱（cold 就兩次 HTTP），除非你已 `shareReplay`。
- 派生資料不好做：不能直接 `computed`，要再開一條 pipe 或在模板用嵌套 `async`。
- 與 signal 輸入、`input()`、路由 signal 綁定不好接。

`async` pipe 仍然有位置（快速原型、就是要留在 Observable 世界），但新的 OrderDesk 畫面預設走 `toSignal`。

# HttpClient 與 async pipe

為什麼 service 的方法仍然回傳 Observable、`async` pipe 替你做了什麼、哪些情況手動 `subscribe` 才是對的。

## service 保持 Observable，轉換留給畫面

`OrderService.list()` 回傳 `Observable<Order[]>`，而不是 signal 或 Promise。這是刻意的：Observable 是 cold 的（訂閱才送請求）、可取消的（退訂就中止請求）、可組合的（接 `switchMap`、`retry`、`combineLatest`）。service 如果提早轉成 signal 或 Promise，這三個能力就在 service 這一層被鎖死，呼叫端想取消、想重試都沒辦法。所以 service 提供「原料」，在最靠近畫面的地方才決定要 `async` pipe、`toSignal` 還是手動訂閱。

```ts src/app/order.service.ts
// order.service.ts —— 原料保持 Observable
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { API_BASE_URL } from './api-base-url';
import type { Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderService {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);

  list(status: string): Observable<Order[]> {
    return this.http.get<Order[]>(`${this.base}/orders`, { params: { status } });
  }

  search(keyword: string): Observable<Order[]> {
    return this.http.get<Order[]>(`${this.base}/orders`, { params: { q: keyword } });
  }

  create(draft: Omit<Order, 'id'>): Observable<Order> {
    return this.http.post<Order>(`${this.base}/orders`, draft);
  }

  getById(id: string): Observable<Order> {
    return this.http.get<Order>(`${this.base}/orders/${id}`);
  }
}
```

例外是 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %} 的分類快取：那是「全站共用、幾乎不變」的資料，service 欄位上的 `shareReplay` 仍然回傳 Observable，只是已經多播；要不要再 `toSignal` 仍由畫面決定。

## async pipe 做了什麼

`async` pipe 在模板第一次渲染時訂閱，值到達時通知 Angular 重新檢查畫面，元件銷毀時自動退訂。它的行為有四點要記：

- **每個 async 都是一次獨立訂閱。** 同一個 cold Observable 寫兩次，就是兩次請求；用 `@if (orders$ | async; as orders)` 取別名，之後都用 `orders`。
- **第一個值到達之前是 null。** 型別是 `Order[] | null`，所以模板要處理 `null`（上面的 `@if` 就是）。
- **不處理錯誤。** Observable 失敗時，`async` pipe 不會顯示錯誤畫面，錯誤會變成未處理錯誤（交給 `ErrorHandler`）。錯誤要在 Observable 這一側用 `catchError` 轉成資料。
- **只在模板裡訂閱。** 需要用到值的邏輯（`computed`、事件處理）拿不到它，這時就是 `toSignal` 的場景。

```html order-list-async.html
<!-- order-list-async.html —— 對：一個 async，取別名後重用 -->
@if (orders$ | async; as orders) {
  <p>共{{ orders.length }}筆</p>
  <ul>
    @for (o of orders; track o.id) {
      <li>{{ o.id }}</li>
    }
  </ul>
} @else {
  <p>載入中…</p>
}
```

```html order-list-async.wrong.html
<!-- order-list-async.wrong.html —— 錯：兩個 async，兩次 GET -->
<p>共{{ (orders$ | async)?.length }}筆</p>
<ul>
  @for (o of orders$ | async; track o.id) {
    <li>{{ o.id }}</li>
  }
</ul>
```

## 手動 subscribe 什麼時候合理

「能不手動訂閱就不要」不是絕對的。事件處理函式裡的**一次性寫入**，手動訂閱是對的，例如按下「送出訂單」：

```ts order-note.wrong.ts
// order-note.wrong.ts（節錄）—— 錯：忘記訂閱，什麼事都沒發生
protected onSubmit(): void {
  this.orders.create(this.draft()); // cold：沒人訂閱，POST 根本沒送出
}
```

按下按鈕，畫面沒有反應，Network 面板沒有任何 `POST /api/orders`。原因是 `create()` 只回傳「怎麼送」的說明書，沒有訂閱就不會執行。對的寫法：

```ts order-note.ts
// order-note.ts（節錄）—— 對：事件處理函式裡明確訂閱，成功與失敗都處理
import { Component, inject, signal } from '@angular/core';
import type { Order } from './order-model';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-note', template: `…` })
export class OrderNote {
  private readonly orders = inject(OrderService);
  protected readonly draft = signal<Omit<Order, 'id'>>({
    customer: '',
    status: 'placed',
    total: 0,
  });
  protected readonly created = signal<Order | null>(null);
  protected readonly errorMessage = signal('');

  protected onSubmit(): void {
    this.orders.create(this.draft()).subscribe({
      next: (order) => this.created.set(order),
      error: () => this.errorMessage.set('下單失敗，請稍後再試'),
    });
  }
}
```

`HttpClient` 的請求收到回應就完成，所以這種一次性訂閱不會洩漏；只有「元件在請求還在飛的時候被銷毀」才有一個小風險：回應回來時會寫入已經銷毀元件的 signal。這個風險在實務上通常無害（Angular 不會因為寫 signal 就爆），但如果你要連這個也避免，就用下一章的 `takeUntilDestroyed`。

{% note warning %}
**不要用 firstValueFrom 取代「按鈕送出」卻忘記處理取消**
`await firstValueFrom(this.orders.create(...))` 在 async 事件處理函式裡很常見，語意清楚。但元件若在 await 期間被銷毀，Promise 仍會 settle 並往下跑。需要嚴格取消時，還是 Observable 加 `takeUntilDestroyed` 比較乾淨；多數表單送出用 `subscribe` 或 `firstValueFrom` 都可接受。
{% endnote %}

## 和 httpResource 的關係

{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 介紹過 `httpResource`：用 signal 驅動的宣告式載入。它適合「參數變了就重新載入、畫面顯示 resource 的 value／error／isLoading」這種模式。它**不取代**本篇的搜尋管線：當你需要 `debounceTime`、自訂 `catchError` 位置、或把多個來源 `combineLatest` 時，仍走 RxJS 再 `toSignal`。選型規則：

- 參數是 signal、沒有複雜時間運算 → 優先考慮 `httpResource`。
- 需要 debounce／取消策略／多來源合流 → RxJS 管線。
- 一次性 POST／PATCH → 手動 `subscribe` 或 `firstValueFrom`。

# takeUntilDestroyed

哪些訂閱會洩漏、`takeUntilDestroyed` 怎麼自動退訂、為什麼它要在注入環境呼叫，以及放在 `pipe` 的哪個位置才不會留下殘餘請求。

## 會洩漏的訂閱

洩漏的條件是「來源不會自己結束，而元件已經銷毀」。OrderDesk 的自動刷新是典型情境（{% post_link angular-22-production Angular 22.2.7 專業實務 %} 已出現過）：

```ts order-dashboard.wrong.ts
// order-dashboard.wrong.ts —— 錯：interval 不會結束，離開頁面後仍每 30 秒送一次請求
import { Component, inject, signal } from '@angular/core';
import { interval } from 'rxjs';
import type { Order } from './order-model';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-dashboard-wrong', template: `…` })
export class OrderDashboardWrong {
  private readonly orders = inject(OrderService);
  readonly list = signal<Order[]>([]);

  constructor() {
    interval(30_000).subscribe(() => this.orders.list('placed').subscribe((os) => this.list.set(os)));
  }
}
```

離開這個頁面後，開 DevTools 的 Network 面板，會看到每 30 秒仍有 `GET /api/orders`，而且每次回來都在寫入一個看不到的 signal。會洩漏的來源通常是：`interval`、`timer(0, n)`、`fromEvent(window, …)`、表單的 `valueChanges`、WebSocket、service 裡長壽的 `Subject`。**會完成的來源**（單次 HTTP）不會洩漏。

巢狀 `subscribe` 還有第二個問題：外層 `interval` 每次滴答都開一條新的內層訂閱，即使你後來退訂外層，已經飛出去的內層 HTTP 仍各自為政。正確寫法是把內層放進 `switchMap`，讓 RxJS 管理取消。

## takeUntilDestroyed 的用法

`takeUntilDestroyed()` 是來自 `@angular/core/rxjs-interop` 的運算子：當所在的注入環境被銷毀（元件銷毀、service 所屬的 injector 銷毀），它讓 Observable 完成，訂閱隨之結束。在建構子或欄位初始化式裡可以直接呼叫，不用傳參數：

```ts src/app/order-dashboard.ts
// order-dashboard.ts —— 對：建構子裡呼叫，元件銷毀時自動退訂
import { Component, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { interval, switchMap } from 'rxjs';
import type { Order } from './order-model';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-dashboard', template: `<p>共 {{ list().length }} 筆</p>` })
export class OrderDashboard {
  private readonly orders = inject(OrderService);
  protected readonly list = signal<Order[]>([]);

  constructor() {
    interval(30_000)
      .pipe(
    switchMap(() => this.orders.list('placed')),
    takeUntilDestroyed(),
      )
      .subscribe((os) => this.list.set(os));
  }
}
```

這同時修掉了專業實務篇留下的競態：上一次請求還沒回來、下一輪又開始，`switchMap` 會取消前一個請求，回應順序不會亂。

## 在注入環境之外要傳 DestroyRef

`takeUntilDestroyed()` 不帶參數時，需要知道「該跟著誰銷毀」，它從目前的注入環境取得。在建構子與欄位初始化式裡有注入環境，在一般方法裡沒有，直接呼叫會在執行期丟出錯誤（錯誤碼 NG0203，訊息說 `takeUntilDestroyed()` 只能在注入環境內使用）：

```ts order-dashboard.method.ts
// order-dashboard.method.ts —— 錯與對：方法裡呼叫
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { interval } from 'rxjs';

@Component({ selector: 'app-poll-button', template: `…` })
export class PollButton {
  private readonly destroyRef = inject(DestroyRef);

  protected startPollingWrong(): void {
    // 錯：按鈕事件裡呼叫，已不在注入環境 → NG0203
    interval(30_000).pipe(takeUntilDestroyed()).subscribe(() => this.reload());
  }

  protected startPolling(): void {
    // 對：先在欄位取得 DestroyRef，再傳進去
    interval(30_000).pipe(takeUntilDestroyed(this.destroyRef)).subscribe(() => this.reload());
  }

  private reload(): void {
    /* … */
  }
}
```

`DestroyRef` 是 Angular 提供的「銷毀時通知我」的物件，每個元件、directive、service 的 injector 都有一個。`takeUntilDestroyed` 概念上等同於 `takeUntil(destroyed$)`，其中 `destroyed$` 就是在 `DestroyRef` 的銷毀回呼裡發出值的 Observable，只是 Angular 替你寫好了。

你也可以不用 `takeUntilDestroyed`，直接註冊清理：

```ts destroy-ref-manual.ts
// destroy-ref-manual.ts（節錄）—— 等價的手動寫法
import { DestroyRef, inject } from '@angular/core';
import { interval, Subscription } from 'rxjs';

const destroyRef = inject(DestroyRef);
const sub: Subscription = interval(30_000).subscribe(/* … */);
destroyRef.onDestroy(() => sub.unsubscribe());
```

`takeUntilDestroyed` 只是把這段模式收成運算子，讓它能出現在 `pipe` 裡。

## 一定放在 pipe 的最後

位置會影響行為。放在 `switchMap` 前面是常見的錯：

```ts order-dashboard.order.ts
// order-dashboard.order.ts —— 錯：takeUntilDestroyed 在 switchMap 之前
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { interval, switchMap } from 'rxjs';

declare const orders: { list(status: string): import('rxjs').Observable<unknown> };

interval(30_000).pipe(
  takeUntilDestroyed(),
  switchMap(() => orders.list('placed')),
);
```

```ts order-dashboard.order.ok.ts
// order-dashboard.order.ok.ts —— 對：takeUntilDestroyed 放最後
interval(30_000).pipe(
  switchMap(() => orders.list('placed')),
  takeUntilDestroyed(),
);
```

元件銷毀時，錯的寫法只讓外層（`interval`）完成。`switchMap` 要等外層完成、而且目前的內層（飛行中的 HTTP 請求）也完成，整條才會完成——所以那個請求還會繼續跑完，回應也會抵達 `subscribe`。對的寫法把 `takeUntilDestroyed` 放最後一個：銷毀時是整條管線退訂，內層請求跟著被取消（Network 面板會顯示 canceled）。簡單的規則：最後一個運算子就是 `takeUntilDestroyed`，後面直接接 `subscribe`。

{% mermaid graph TB %}
A["錯：takeUntilDestroyed<br/>在 switchMap 前"] --> B["外層 interval 結束"]
B --> C["內層 HTTP 仍跑完"]
D["對：takeUntilDestroyed<br/>在最後"] --> E["整條管線退訂"]
E --> F["內層 HTTP canceled"]
classDef bad fill:#ffe0e0,stroke:#c62828,color:#b71c1c
classDef good fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class A,B,C bad
class D,E,F good
{% endmermaid %}

{% note info %}
**能 toSignal 就不用手動訂閱**
上面的刷新其實可以整條交給 `toSignal`：`toSignal(timer(0, 30_000).pipe(switchMap(() => orders.list('placed'))), { initialValue: [] })`。`toSignal` 本身會在銷毀時退訂，不需要另外加 `takeUntilDestroyed`。`takeUntilDestroyed` 留給「需要真正的 `subscribe`」的情境：把值寫進外部（記錄、分析事件）、或訂閱結果不是要變成 signal。
{% endnote %}

## 舊寫法對照：takeUntil + Subject

Angular 16 之前常見這種手寫：

```ts take-until-old.ts
// take-until-old.ts —— 舊：私有 Subject + ngOnDestroy
import { Component, OnDestroy } from '@angular/core';
import { interval, Subject, takeUntil } from 'rxjs';

@Component({ selector: 'app-old-poll', template: `…` })
export class OldPoll implements OnDestroy {
  private readonly destroyed$ = new Subject<void>();

  constructor() {
    interval(30_000).pipe(takeUntil(this.destroyed$)).subscribe(/* … */);
  }

  ngOnDestroy(): void {
    this.destroyed$.next();
    this.destroyed$.complete();
  }
}
```

行為等價，但每個元件都要重複樣板碼，且容易忘了 `complete`。新程式碼用 `takeUntilDestroyed`；維護舊碼時看到這段，知道它在做同一件事即可。

## 多條訂閱共用同一個 DestroyRef

同一個元件裡若有兩條必須手動 `subscribe` 的長來源（例如分析事件 + 捷徑鍵），不要建兩個 `destroyed$`，共用一個 `DestroyRef` 即可：

```ts multi-subscribe.ts
// multi-subscribe.ts（節錄）—— 兩條管線都掛同一個 DestroyRef
import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { fromEvent, interval } from 'rxjs';

const destroyRef = inject(DestroyRef);

interval(30_000)
  .pipe(takeUntilDestroyed(destroyRef))
  .subscribe(() => {
  /* 刷新副作用 */
});

fromEvent<KeyboardEvent>(document, 'keydown')
  .pipe(takeUntilDestroyed(destroyRef))
  .subscribe((e) => {
  if (e.key === '/') {
    /* 聚焦搜尋框 */
  }
});
```

元件銷毀時兩條都會結束。若其中一條其實可以變成 `toSignal`，優先改掉，少一條手訂閱就少一個審核點。

## 和 switchMap 以外的高階映射

刷新與搜尋預設用 `switchMap`（只要最新）。若 OrderDesk 的「匯出 CSV」按鈕在使用者連點時要**忽略**進行中的匯出，改 `exhaustMap`；若每筆掃描槍事件都要依序寫入庫存，改 `concatMap`。選型細節見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}——本篇只強調：取消／忽略／排隊的策略寫在管線裡，不要寫在 `subscribe` 回呼的旗標裡。

```ts export-exhaust.ts
// export-exhaust.ts（節錄）—— 匯出進行中忽略重複點擊
import { inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { Subject, exhaustMap } from 'rxjs';

const clicks = new Subject<void>();
const api = inject(OrderService);

clicks
  .pipe(
    exhaustMap(() => api.list('placed')), // 前一次沒完成，後續 click 直接丟
    takeUntilDestroyed(),
  )
  .subscribe((rows) => {
  /* 觸發下載 */
  console.log(rows.length);
});
```

# toSignal 與 toObservable

`toSignal` 有哪些行為會咬人、`toObservable` 的時序跟你想的不一樣在哪裡，以及怎麼把搜尋輸入、`switchMap` 與錯誤處理寫成一條完整的管線。

## toSignal 的行為

`toSignal(source, options)` 回傳一個唯讀 signal，跟它的行為有關的重點：

- **立刻訂閱。** 呼叫的當下就訂閱，來源是 cold 的 HTTP 就在這時送請求，不是等到模板讀它。
- **在注入環境呼叫，並隨之退訂。** 欄位初始化式、建構子裡可以直接寫；訂閱在該環境銷毀時自動取消。在別處要傳 `injector` 選項。
- **初始值的三種處理。** 不給選項，signal 的型別是 `T | undefined`；給 `initialValue`，型別是 `T`；來源保證同步發出第一個值（例如 `BehaviorSubject`）時給 `requireSync: true`，型別也是 `T`，但來源若沒有同步發值會丟出執行期錯誤。
- **錯誤在讀值時丟出。** Observable 失敗後，讀這個 signal 會 throw，所以錯誤要先在管線裡變成資料。
- **來源完成後，signal 保留最後一個值。**

`requireSync` 適合 `BehaviorSubject`，因為它訂閱當下就同步給目前值：

```ts status-filter.ts
// status-filter.ts（節錄）—— BehaviorSubject 搭配 requireSync
import { BehaviorSubject } from 'rxjs';
import { toSignal } from '@angular/core/rxjs-interop';

type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';
private readonly status$ = new BehaviorSubject<OrderStatus>('placed');
readonly status = toSignal(this.status$, { requireSync: true }); // Signal<OrderStatus>
```

最常見的錯是把 `toSignal` 放進「會被重複呼叫」的地方：

```ts order-list.wrong.ts
// order-list.wrong.ts（節錄）—— 錯：模板每次讀取都在呼叫方法
protected orders() {
  return toSignal(this.service.list('placed')); // 離開注入環境後呼叫會丟 NG0203
}
```

```ts order-list.ok.ts
// order-list.ok.ts（節錄）—— 對：欄位只建立一次
protected readonly orders = toSignal(this.service.list('placed'), { initialValue: [] as Order[] });
```

即使剛好在注入環境內，錯的寫法每次呼叫都會**新增一個訂閱與一個新的 signal**。`toSignal` 要放在欄位（只執行一次），不要放在方法、`computed` 或模板會反覆執行的地方。

## service 欄位與元件欄位

分類快取（{% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}）有兩種接法，取捨不同：

```ts order-filter-bar.ts
// order-filter-bar.ts（節錄）—— 元件欄位：每個元件各自 toSignal，共用 service 的 shareReplay 快取
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { CategoryService } from './category.service';

@Component({ selector: 'app-order-filter-bar', template: `…` })
export class OrderFilterBar {
  protected readonly categories = toSignal(inject(CategoryService).categories$, { initialValue: [] });
}
```

```ts category.service.signal.ts
// category.service.signal.ts（節錄）—— service 欄位：service 自己提供 signal
import { Injectable } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import type { Category } from './category.model';

@Injectable({ providedIn: 'root' })
export class CategoryServiceWithSignal {
  // 假設 this.categories$ 已是 shareReplay 過的 Observable
  declare readonly categories$: import('rxjs').Observable<Category[]>;
  readonly categories = toSignal(this.categories$, { initialValue: [] as Category[] });
}
```

元件欄位版是懶的：元件被建立才訂閱，沒人用就不會請求；缺點是每個元件各有一個訂閱（但後端只有一次請求，因為 `shareReplay`）。service 欄位版是急的：service 第一次被注入就訂閱，請求在那時送出，所有元件讀同一個 signal，不必各自 `toSignal`；缺點是即使沒有畫面真正需要分類，也會送出請求。分類是幾乎每頁都用的資料，用 service 欄位版合理；只有後台某頁才用的清單，改用元件欄位版。

{% note warning %}
**root service 裡的 toSignal 需要注入環境**
`providedIn: 'root'` 的 service 在建構／欄位初始化時通常有注入環境，`toSignal` 可用。若你在一般方法裡呼叫，一樣要傳 `injector`。詳見 {% post_link angular-22-di Angular 22.2.7 依賴注入 %} 的 Injection Context。
{% endnote %}

## 搜尋：valueChanges、debounceTime 與 switchMap

OrderDesk 的搜尋框：使用者輸入關鍵字，300 毫秒沒再輸入才送請求，關鍵字變了就取消前一個請求，失敗時顯示錯誤並讓搜尋框繼續能用。先把 service 補上搜尋方法（見本篇開頭的 `OrderService.search`）。

畫面狀態是三態加閒置，沿用 HTTP 入門篇的 discriminated union 想法：

```ts src/app/order-search.ts
// order-search.ts —— 搜尋框：valueChanges → debounce → switchMap → toSignal
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { catchError, debounceTime, distinctUntilChanged, map, of, startWith, switchMap } from 'rxjs';
import type { Order } from './order-model';
import { OrderService } from './order.service';

type SearchState =
| { kind: 'idle' }
| { kind: 'loading' }
| { kind: 'ok'; rows: Order[] }
| { kind: 'error'; message: string };

const IDLE: SearchState = { kind: 'idle' };
const LOADING: SearchState = { kind: 'loading' };
const FAILED: SearchState = { kind: 'error', message: '搜尋失敗，請稍後再試' };

@Component({
  selector: 'app-order-search',
  imports: [ReactiveFormsModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input [formControl]="keyword" placeholder="訂單編號或客戶名稱" aria-label="搜尋訂單" />
    @let s = state();
    @if (s.kind === 'loading') {
      <p>搜尋中…</p>
    } @else if (s.kind === 'error') {
      <p role="alert">{{ s.message }}</p>
    } @else if (s.kind === 'ok') {
      <p>找到{{ s.rows.length }}筆</p>
      @for (o of s.rows; track o.id) {
        <p>{{ o.id }}：{{ o.status }}</p>
      }
    }
  `,
})
export class OrderSearch {
  private readonly orders = inject(OrderService);
  protected readonly keyword = new FormControl('', { nonNullable: true });

  protected readonly state = toSignal(
  this.keyword.valueChanges.pipe(
    map((k) => k.trim()),
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((k) =>
    k === ''
    ? of(IDLE)
    : this.orders.search(k).pipe(
    map((rows): SearchState => ({ kind: 'ok', rows })),
    startWith(LOADING),
    catchError(() => of(FAILED)),
  ),
  ),
  ),
  { initialValue: IDLE },
  );
}
```

幾個值得拆開看的決定：

- **整條管線在 RxJS 側寫完，最後才轉 signal。** 最後一步才呼叫 `toSignal`，模板只讀 `state()`，不知道背後有 debounce。
- **取消交給 switchMap。** 使用者連續輸入時，前一個請求還沒回來就被取消，在 DevTools 的 Network 面板看會是 `canceled`（有 debounce 時，只有請求本身很慢才會看到）。這就是 `HttpClient` 回傳 Observable 的好處，也避免了「慢的舊結果覆蓋快的新結果」的競態。
- **搜尋中的狀態放在內層。** `startWith(LOADING)` 讓每個新關鍵字都從「搜尋中」開始；放在外層只會在最開始出現一次。
- **錯誤處理也放在內層。** `catchError` 的位置，這是整篇最容易錯的一個位置，看下面的對照。

```ts order-search.wrong.ts
// order-search.wrong.ts —— 錯：catchError 放在外層，第一次失敗後整條搜尋管線就結束了
import { catchError, debounceTime, of, switchMap } from 'rxjs';

declare const keyword: { valueChanges: import('rxjs').Observable<string> };
declare const orders: { search(k: string): import('rxjs').Observable<unknown> };
declare const FAILED: unknown;

keyword.valueChanges.pipe(
  debounceTime(300),
  switchMap((k) => orders.search(k)),
  catchError(() => of(FAILED)), // 錯誤到這裡，外層 Observable 已經終結
);
```

外層的 Observable 一旦收到 error，就**終結**了（和 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %} 的 Subject 一樣），`catchError` 只是把錯誤換成一個值再正常完成。之後使用者再怎麼輸入，`valueChanges` 的值都不會再被這條管線處理，搜尋框「壞掉了」而且沒有任何提示。把 `catchError` 放進 `switchMap` 的內層，錯誤只終結那一次請求，外層繼續等下一個關鍵字。

## 當來源已經是 signal：toObservable

如果搜尋關鍵字本來就是 signal（例如來自 `input()`、路由參數綁定，或其他元件傳進來），不要先轉成 FormControl，直接用 `toObservable`：

```ts order-search-signal.ts
// order-search-signal.ts（節錄）—— 來源是 signal：toObservable → 同一條管線 → toSignal
import { Component, signal } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, map, of, switchMap } from 'rxjs';

@Component({ selector: 'app-order-search-signal', template: `…` })
export class OrderSearchSignal {
  protected readonly query = signal('');

  protected readonly state = toSignal(
  toObservable(this.query).pipe(
    map((k) => k.trim()),
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((k) => (k === '' ? of({ kind: 'idle' as const }) : /* 同上一節的內層 */ of({ kind: 'ok' as const, rows: [] }))),
  ),
  { initialValue: { kind: 'idle' as const } },
  );

  protected onInput(event: Event): void {
    this.query.set((event.target as HTMLInputElement).value);
  }
}
```

`toObservable` 的時序要特別知道：它用 `effect` 實作，**不是同步**，而且**同一輪裡連續設定會被合併**。

```ts to-observable-timing.ts
// to-observable-timing.ts（節錄，在建構子內）—— toObservable 不會發出每一個中間值
import { signal } from '@angular/core';
import { toObservable } from '@angular/core/rxjs-interop';

const query = signal('');
toObservable(query).subscribe((v) => console.log('toObservable 發出', JSON.stringify(v)));

query.set('A-10');
query.set('A-100');
console.log('同步程式執行完畢');
```

```text
同步程式執行完畢
toObservable 發出 "A-100"
```

`A-10` 和一開始的空字串都沒有被看到：值是在 `effect` 執行時才被讀取，那時 signal 已經是 `A-100`。這跟 `BehaviorSubject`（每次 `next` 都同步通知）不同。結論是：

- 想要「最終狀態變了就做事」（搜尋、重新載入）→ `toObservable` 合適，合併反而是優點。
- 想要「記錄每一次按鍵」或「每個事件都不能漏」→ 來源不能是 signal，要用 `valueChanges`、`fromEvent` 或 `Subject`。

## 選中訂單明細：signal id → HTTP

櫃檯頁點清單列，右側顯示明細。選中 id 是 signal；明細是 HTTP：

```ts src/app/order-desk-detail.ts
// order-desk-detail.ts —— selectedId signal → toObservable → switchMap → toSignal
import { Component, inject, input } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, switchMap } from 'rxjs';
import type { Order } from './order-model';
import { OrderService } from './order.service';

type DetailState =
| { kind: 'empty' }
| { kind: 'loading' }
| { kind: 'ok'; order: Order }
| { kind: 'error'; message: string };

@Component({
  selector: 'app-order-desk-detail',
  template: `
    @let s = state();
    @if (s.kind === 'empty') {
      <p>請選擇一筆訂單</p>
    } @else if (s.kind === 'loading') {
      <p>載入明細…</p>
    } @else if (s.kind === 'error') {
      <p role="alert">{{ s.message }}</p>
    } @else {
      <h2>{{ s.order.id }}</h2>
      <p>{{ s.order.customer }}／{{ s.order.status }}</p>
    }
  `,
})
export class OrderDeskDetail {
  private readonly orders = inject(OrderService);
  readonly orderId = input<string | null>(null);

  protected readonly state = toSignal(
  toObservable(this.orderId).pipe(
    switchMap((id) => {
    if (id == null || id === '') return of<DetailState>({ kind: 'empty' });
    return this.orders.getById(id).pipe(
    map((order): DetailState => ({ kind: 'ok', order })),
    catchError(() => of<DetailState>({ kind: 'error', message: '明細載入失敗' })),
    // loading：可用 startWith，或讓模板在 id 變化時先顯示 loading
    );
  }),
  ),
  { initialValue: { kind: 'empty' } as DetailState },
  );
}
```

**解析**

- `input()` 本身是 signal；`toObservable(this.orderId)` 在 id 變化時才往下推。
- `switchMap` 保證快速點選時，只會顯示最後一筆的明細，舊請求被取消。
- 空 id 回 `empty`，不要打 `/orders/null`。

## equal 選項與不必要的更新

`toSignal` 預設用 `Object.is` 比較新舊值。若 HTTP 每次都回新陣列參照（即使內容相同），signal 仍會更新，依賴它的 `computed`／模板會重跑。多數列表這可接受；若你在對「同一份內容」做昂貴派生，可以傳 `equal`：

```ts to-signal-equal.ts
// to-signal-equal.ts（節錄）—— 依內容相等略過更新
import { toSignal } from '@angular/core/rxjs-interop';

declare const source$: import('rxjs').Observable<{ id: string }[]>;

const rows = toSignal(source$, {
  initialValue: [] as { id: string }[],
  equal: (a, b) => a.length === b.length && a.every((row, i) => row.id === b[i]?.id),
});
```

不要一開始就寫複雜 `equal`；先確認真的有無謂重跑，再加。

# 組裝：櫃檯頁的搜尋、刷新與分類

把前面的積木收成一個 OrderDesk 櫃檯頁，並標出每一段屬於 signal 還是 RxJS。

## 完整元件

```ts src/app/order-desk.ts
// order-desk.ts —— 搜尋 + 可開關的 30 秒刷新 + 分類快取
import { ChangeDetectionStrategy, Component, computed, inject, signal } from '@angular/core';
import { takeUntilDestroyed, toObservable, toSignal } from '@angular/core/rxjs-interop';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import {
  catchError,
  combineLatest,
  debounceTime,
  distinctUntilChanged,
  map,
  of,
  startWith,
  switchMap,
  timer,
} from 'rxjs';
import { CategoryService } from './category.service';
import type { Order } from './order-model';
import { OrderService } from './order.service';

type ListState =
| { kind: 'loading' }
| { kind: 'ok'; rows: Order[] }
| { kind: 'error'; message: string };

@Component({
  selector: 'app-order-desk',
  imports: [ReactiveFormsModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label>
      <input type="checkbox" [checked]="autoRefresh()" (change)="toggleRefresh($event)" />
      每 30 秒刷新
    </label>
    <input [formControl]="keyword" placeholder="搜尋" aria-label="搜尋訂單" />
    <p>分類數：{{ categoryCount() }}</p>
    @let s = state();
    @if (s.kind === 'loading') {
      <p>載入中…</p>
    } @else if (s.kind === 'error') {
      <p role="alert">{{ s.message }}</p>
    } @else {
      <p>共{{ s.rows.length }}筆</p>
      @for (o of s.rows; track o.id) {
        <button type="button" (click)="selectedId.set(o.id)">{{ o.id }} {{ o.customer }}</button>
      }
    }
  `,
})
export class OrderDesk {
  private readonly orders = inject(OrderService);
  private readonly categories = inject(CategoryService);

  protected readonly keyword = new FormControl('', { nonNullable: true });
  protected readonly autoRefresh = signal(false);
  protected readonly selectedId = signal<string | null>(null);

  protected readonly categoryCount = computed(
  () => this.categoryRows().length,
  );
  private readonly categoryRows = toSignal(this.categories.categories$, { initialValue: [] });

  protected readonly state = toSignal(
  combineLatest([
    this.keyword.valueChanges.pipe(
      startWith(this.keyword.value),
      map((k) => k.trim()),
      debounceTime(300),
      distinctUntilChanged(),
    ),
    toObservable(this.autoRefresh).pipe(
      switchMap((on) => (on ? timer(0, 30_000) : timer(0))),
    ),
  ]).pipe(
  switchMap(([q]) =>
  (q === '' ? this.orders.list('placed') : this.orders.search(q)).pipe(
    map((rows): ListState => ({ kind: 'ok', rows })),
    startWith({ kind: 'loading' } as ListState),
    catchError(() => of({ kind: 'error', message: '載入失敗' } as ListState)),
  ),
  ),
  ),
  { initialValue: { kind: 'loading' } as ListState },
  );

  constructor() {
    // 若還有「只做副作用、不進 signal」的訂閱，才需要 takeUntilDestroyed
    // 本例 state 已由 toSignal 管理退訂
  }

  protected toggleRefresh(event: Event): void {
    this.autoRefresh.set((event.target as HTMLInputElement).checked);
  }
}
```

**解析**

- **分類**走多播篇的 `categories$`，元件只 `toSignal` 一次，再用 `computed` 算筆數。
- **搜尋關鍵字**留在 `FormControl.valueChanges`（要保留每一次輸入事件的時間語意，debounce 才有意義）。
- **自動刷新**是 signal 開關；`toObservable` 後用 `switchMap` 在 `timer(0, 30000)` 與「只跳一次的 timer(0)」之間切換。關掉刷新時不會繼續滴答。
- **combineLatest** 讓「關鍵字變了」或「刷新滴答」都會重打列表；內層仍用 `switchMap` 取消飛行中請求。
- **selectedId** 是純 UI 狀態，本例還沒接明細；接法見上一章。

{% note danger %}
**combineLatest 與「第一次」**
`combineLatest` 要等每個來源都發出過至少一個值才往下。`valueChanges` 在使用者輸入前不會發值，所以範例加了 `startWith(this.keyword.value)`；`toObservable(autoRefresh)` 會在 effect 後發出目前值。漏了 `startWith`，頁面會一直停在 `initialValue: loading`，看起來像壞掉。
{% endnote %}

## 手動訂閱的分析事件

假設行銷要在「搜尋成功且結果為空」時打一筆分析事件。這不是畫面狀態，不適合塞進 `ListState`；用 `takeUntilDestroyed` 做副作用：

```ts order-desk-analytics.ts
// order-desk-analytics.ts（節錄）—— 副作用訂閱
import { inject } from '@angular/core';
import { takeUntilDestroyed, toObservable } from '@angular/core/rxjs-interop';
import { filter } from 'rxjs';

declare const analytics: { track(name: string, payload: object): void };
declare const state: () => { kind: string; rows?: { length: number } };

toObservable(state)
  .pipe(
    filter((s) => s.kind === 'ok' && (s.rows?.length ?? 0) === 0),
    takeUntilDestroyed(),
  )
  .subscribe(() => analytics.track('order_search_empty', {}));
```

這裡 `toObservable(state)` 的 `state` 若是 signal，記得傳 signal 本身：`toObservable(this.state)`（假設 `state` 是欄位上的 signal）。不要把「分析」寫進 `effect` 又在裡面 `subscribe` HTTP——那是雙重錯誤。

# Signals 與 RxJS 怎麼選

遇到一個新需求，我決定用 signal 還是 RxJS 的順序，以及哪些常見組合是壞味道。

## 決策流程

{% mermaid graph TD %}
Q1{"需要隨時間處理？<br/>debounce、取消、<br/>合流、重試"} -->|"是"| R["RxJS 管線<br/>最後 toSignal"]
Q1 -->|"否"| Q2{"是單次 HTTP 載入？<br/>沒有組合需求"}
Q2 -->|"是"| S1["toSignal 接 HttpClient<br/>或 httpResource"]
Q2 -->|"否"| Q3{"值是別的 signal<br/>算出來的？"}
Q3 -->|"是"| S2["computed<br/>或 linkedSignal"]
Q3 -->|"否"| S3["signal<br/>元件內可寫狀態"]
classDef rx fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
classDef sig fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class R rx
class S1,S2,S3 sig
{% endmermaid %}

## 對照清單

用條件對應選擇：

- 同步、永遠有值的 UI 狀態（篩選條件、選中項目）→ `signal()`；有派生關係 → `computed`。
- 單次請求載入畫面，沒有取消、重試等組合 → `toSignal` 接 `HttpClient`；畫面只是顯示一份跟著 signal 走的資料時可考慮 `httpResource`（選型見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}）。
- 輸入要 debounce、請求要取消、錯誤要重試、多個來源要合流 → RxJS 管線，管線最後 `toSignal`。
- 來源本來就是 Observable（`valueChanges`、Router 事件、WebSocket）→ 留在 RxJS，不要為了「統一」先轉成 signal 再轉回來。
- 多個元件共用一份**不會常變的**資料（分類）→ service 欄位的 `shareReplay`（{% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}），或再 `toSignal`。
- 事件（新訂單通知）要分給多個訂閱者 → 私有 `Subject` 加 `asObservable()`。
- 元件銷毀時要停的長訂閱 → `takeUntilDestroyed`；能改 `toSignal` 就改。

## 壞味道

下面四種寫法看起來「能動」，但都在邊界上繞圈：

- **用 toObservable 加 subscribe 把 signal 抄到另一個 signal。** 寫成 `toObservable(a).subscribe((v) => b.set(v))`，用 RxJS 把 signal 抄到 signal，是 `computed` 或 `linkedSignal` 的工作，多了一輪非同步與一個要管理的訂閱。
- **在 effect 裡訂閱 HTTP。** 在 `effect` 裡 `subscribe` 一個請求，沒有取消、有競態，正解是前面的 `toObservable` 加 `switchMap` 加 `toSignal`（{% post_link angular-22-signals Angular 22.2.7 響應式狀態 %} 的 `effect` 一章有對照）。
- **新寫的同步狀態用 BehaviorSubject。** signal 有同樣的保證，而且沒有 `complete`／`error` 的終結問題，也不需要退訂。
- **把每個 Observable 都轉成 signal。** 一次性的事件、「按下按鈕才送出」的 POST 本來就不是「值」，手動 `subscribe` 反而更直接。

{% note danger %}
**最容易在邊界出事的三個位置**
`catchError` 放在 `switchMap` 外層（管線被錯誤終結）、`takeUntilDestroyed` 不是最後一個運算子（飛行中的請求不會被取消）、`toSignal` 寫在方法裡（重複訂閱或 NG0203）。這三個錯誤的共同點是「看起來沒問題，直到某個時機才出事」，審 code 時優先看它們。
{% endnote %}

## 不要期待什麼

- `toSignal` **不會**替你處理錯誤；失敗的 Observable 讀值就是 throw。
- `toObservable` **不會**同步發出每個中間值；需要逐一事件，來源要是 Observable。
- `async` pipe 與 `toSignal` **不會**讓 cold 的請求變成共用；共用要靠 `shareReplay` 或單一個 `toSignal`。
- RxJS **不是**必要的；一個只做單次 GET 的畫面，直接 `toSignal` 或 `httpResource` 就夠，不需要為了「用 RxJS」硬加運算子。
- `takeUntilDestroyed` **不是**萬能清理；它不管你在 `subscribe` 回呼裡開的 `setInterval`，那種仍要自己清。

## 與 Angular 22 其他篇的對照

- 元件模板怎麼綁 signal：{% post_link angular-22-components Angular 22.2.7 元件與模板 %}。
- signal／computed／effect 本身：{% post_link angular-22-signals Angular 22.2.7 響應式狀態 %}。
- `inject` 與 Injection Context：{% post_link angular-22-di Angular 22.2.7 依賴注入 %}。
- 路由參數當 signal、resolve：{% post_link angular-22-routing Angular 22.2.7 路由 %}。
- 表單：{% post_link angular-22-forms Angular 22.2.7 表單 %}（Reactive Forms 的 `valueChanges` 正是本篇搜尋的來源）。
- HTTP、攔截器、三態：{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}。
- 測試與洩漏排查：{% post_link angular-22-production Angular 22.2.7 專業實務 %}。

# toSignal 的錯誤、injector 與 SSR 邊界

`toSignal` 在錯誤通道、非注入環境、以及伺服器端渲染時還有哪些行為要先講清楚，避免櫃檯頁在「本機正常、上線才爆」的地方踩雷。

## 錯誤會在讀值時丟出

Observable 若走到 `error`，`toSignal` 不會把錯誤變成 `undefined`；下一次讀取這個 signal（模板插值、`computed`、事件處理）會 **throw**。這是刻意設計：強迫你在管線裡決定錯誤長什麼樣子。

```ts to-signal-error.ts
// to-signal-error.ts —— 錯：沒有 catchError，模板讀值就炸
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { OrderService } from './order.service';

@Component({
  selector: 'app-boom',
  template: `<p>共 {{ rows()?.length }} 筆</p>`, // 請求失敗時這裡 throw
})
export class BoomList {
  protected readonly rows = toSignal(inject(OrderService).list('placed'));
}
```

```ts to-signal-error-ok.ts
// to-signal-error-ok.ts —— 對：錯誤變成資料
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, startWith } from 'rxjs';
import { OrderService } from './order.service';

type State =
| { kind: 'loading' }
| { kind: 'ok'; rows: { id: string }[] }
| { kind: 'error'; message: string };

@Component({
  selector: 'app-safe-list',
  template: `
    @let s = state();
    @if (s.kind === 'error') {
      <p role="alert">{{ s.message }}</p>
    } @else if (s.kind === 'ok') {
      <p>共{{ s.rows.length }}筆</p>
    } @else {
      <p>載入中…</p>
    }
  `,
})
export class SafeList {
  protected readonly state = toSignal(
  inject(OrderService)
    .list('placed')
    .pipe(
  map((rows): State => ({ kind: 'ok', rows })),
  startWith({ kind: 'loading' } as State),
  catchError(() => of({ kind: 'error', message: '載入失敗' } as State)),
    ),
  { initialValue: { kind: 'loading' } as State },
  );
}
```

**解析**

- `catchError` 放在 `toSignal` **之前**，signal 的型別永遠是 `State`，模板用 `@if` 分支，不會 throw。
- 若你故意讓錯誤冒泡（例如全域 `ErrorHandler` 要接手），可以不 catch，但模板就不能直接讀這個 signal，要改用手寫 `subscribe` 或包一層 error boundary——OrderDesk 列表頁通常不走這條。

## 在非注入環境呼叫：injector 選項

少數情況你必須在方法裡建立訂閱（例如動態開啟的 Overlay 內容）。`toSignal` 接受 `injector`：

```ts dynamic-to-signal.ts
// dynamic-to-signal.ts（節錄）—— 方法裡傳 injector
import { EnvironmentInjector, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { OrderService } from './order.service';

export class OverlayHost {
  private readonly injector = inject(EnvironmentInjector);
  private readonly orders = inject(OrderService);

  open(): void {
    const rows = toSignal(this.orders.list('placed'), {
      injector: this.injector,
      initialValue: [],
    });
    // 把 rows 交給 overlay 內容；injector 銷毀時退訂
  }
}
```

沒傳 `injector` 又離開注入環境，就是 NG0203。能放欄位就放欄位，這條是後備。

## SSR／Hydration 時的訂閱時機

{% post_link angular-22-production Angular 22.2.7 專業實務 %} 談 SSR 時會碰到：伺服器端也會跑欄位上的 `toSignal`，於是 cold HTTP 在伺服器就送出。這不一定是壞事（資料可進 HTML），但要注意：

- 伺服器與瀏覽器若各打一次，使用者會看到重複請求——需要 transfer state 或只在瀏覽器訂閱。
- 長輪詢／WebSocket **不要**在 SSR 路徑訂閱；用 `afterNextRender` 或平台檢查包起來。
- `toObservable` 依賴 `effect`，在 SSR 的行為以當版 Angular 文件為準；不確定時，把「需要瀏覽器 API 的管線」延後到瀏覽器。

本篇範例假設客戶端後台（OrderDesk 櫃檯），沒有把 SSR 當成主路徑；若你的專案開了 SSR，上線前用專業實務篇的清單逐項對。

## manualCleanup：進階退訂控制

`toSignal` 還有 `manualCleanup: true` 選項：關掉「跟著注入環境自動退訂」，改由你呼叫回傳 signal 上的清理（進階 API，名稱以當版型別為準）。OrderDesk 幾乎用不到——預設自動退訂就是你要的。只有在「signal 的壽命必須長過建立它的 injector」這種罕見設計才打開，而且要自己保證不洩漏。

{% note warning %}
**不要為了「靈活」打開 manualCleanup**
預設行為已經對齊元件／service 生命週期。關掉自動清理卻忘了手動清，等於回到手寫 `subscribe` 忘了 `unsubscribe` 的年代。
{% endnote %}

## zoneless 下為什麼還需要 RxJS

Angular 22 預設可走無 `zone.js`（見 {% post_link angular-22-foundations Angular 22.2.7 入門與專案 %}）。有人以為「沒有 zone 就不用 RxJS」——這是兩件獨立的事：

- **zone／zoneless** 管的是「什麼時候檢查畫面」。
- **RxJS** 管的是「值如何隨時間到來、如何取消與合流」。

`toSignal` 在值到達時會通知 Angular 排程更新（透過 signal 的通知機制），不依賴 zone 去「碰巧」掃到變更。因此 zoneless 專案裡，本篇的寫法不但仍適用，而且比手寫 `subscribe` 再手動標記更乾淨：你少了一條「忘記 markForCheck」的路可錯。

```ts zoneless-friendly.ts
// zoneless-friendly.ts（節錄）—— toSignal 本身會推進變更
protected readonly rows = toSignal(this.orders.list('placed'), { initialValue: [] });
// 模板讀 rows()；HTTP 回來後 signal 更新 → 畫面更新
// 不需要 NgZone.run，也不需要 ChangeDetectorRef.markForCheck
```

若你手動 `subscribe` 且元件是 `OnPush`，在 zoneless 下更要確保寫入的是 signal（或明確通知框架）；把結果塞進普通欄位再期待畫面更新，是舊 zone 時代才能僥倖過關的寫法。

## 和 resource／rxResource 的再對照

官方的 `resource`／`rxResource` 讓「signal 參數 → 非同步結果」更宣告式。它適合參數清楚、載入態固定的場景。本篇仍花大量篇幅寫手搓管線，原因有三：

1. 你必須懂 `switchMap`／`catchError` 位置，才能看懂 `rxResource` 幫你做了什麼，也才能在它不夠用時自己接。
2. OrderDesk 的搜尋同時有 debounce、空字串短接、內層錯誤恢復——手搓管線一次寫清，比塞進多層 resource 選項更直。
3. 進 NgRx 的 `rxMethod` 時，手搓管線是直接可搬的原料。

實務選型可以記成：

- 參數 signal、載入／錯誤／值的形狀都標準 → 先試 `httpResource`／`rxResource`。
- 時間運算、多來源、錯誤要變成業務狀態 → 手搓 RxJS + `toSignal`。
- 跨頁實體集合、樂觀更新 → SignalStore + `rxMethod`。

把這條選型鏈記成「由小到大」：先 signal，再單條 RxJS 管線，再多播快取，最後才是 Store。跳級通常會讓簡單頁面變難測，而不是變強。

# 路由、表單與 WebSocket 的接法

除了搜尋與刷新，OrderDesk 另外三個常見來源——路由參數、Reactive Forms、WebSocket——在 Angular 22 要怎麼接到 signal／RxJS 邊界。這三個來源幾乎每個後台都會碰到；把它們接對，比再記十個運算子更重要。

## 路由參數：signal 輸入還是 paramMap

{% post_link angular-22-routing Angular 22.2.7 路由 %} 已經可以用 `input()` 綁路由參數。訂單明細頁若路由是 `orders/:orderId`，最乾淨的寫法是：把「目前這筆 id」當成 signal，把「依 id 取明細」當成 RxJS，最後再轉回 signal 給模板。

```ts src/app/order-detail-page.ts
// order-detail-page.ts —— 路由參數當 input signal，再進 RxJS
import { Component, inject, input } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, switchMap } from 'rxjs';
import type { Order } from './order-model';
import { OrderService } from './order.service';

type DetailState =
| { kind: 'loading' }
| { kind: 'ok'; order: Order }
| { kind: 'error'; message: string };

@Component({
  selector: 'app-order-detail-page',
  template: `
    @let s = state();
    @if (s.kind === 'loading') {
      <p>載入中…</p>
    } @else if (s.kind === 'error') {
      <p role="alert">{{ s.message }}</p>
    } @else {
      <h1>{{ s.order.id }}</h1>
      <p>{{ s.order.customer }}</p>
    }
  `,
})
export class OrderDetailPage {
  private readonly orders = inject(OrderService);
  readonly orderId = input.required<string>();

  protected readonly state = toSignal(
  toObservable(this.orderId).pipe(
    switchMap((id) =>
    this.orders.getById(id).pipe(
    map((order): DetailState => ({ kind: 'ok', order })),
    catchError(() => of({ kind: 'error', message: '找不到訂單' } as DetailState)),
  ),
  ),
  ),
  { initialValue: { kind: 'loading' } as DetailState },
  );
}
```

若你還在用舊的 `ActivatedRoute.paramMap`，它本身就是 Observable，不必先轉 signal：

```ts route-param-map.ts
// route-param-map.ts（節錄）—— 舊寫法：paramMap 直接進 pipe
import { inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { toSignal } from '@angular/core/rxjs-interop';
import { map, switchMap } from 'rxjs';
import { OrderService } from './order.service';

const route = inject(ActivatedRoute);
const orders = inject(OrderService);

const state = toSignal(
route.paramMap.pipe(
  map((p) => p.get('orderId') ?? ''),
  switchMap((id) => orders.getById(id)),
),
{ initialValue: null },
);
```

兩種都可以；新程式碼優先 `input()`，少一層 Router 依賴，測試也好假造。

## 表單：valueChanges 與 statusChanges

搜尋用的是 `valueChanges`。若你要在「表單從 invalid 變 valid」時才啟用某個自動儲存，來源改 `statusChanges`：

```ts auto-save.ts
// auto-save.ts（節錄）—— 狀態變 valid 才打 API
import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { FormGroup } from '@angular/forms';
import { debounceTime, filter, switchMap } from 'rxjs';

declare const form: FormGroup;
declare const api: { save(v: unknown): import('rxjs').Observable<unknown> };
const destroyRef = inject(DestroyRef);

form.statusChanges
  .pipe(
    filter((s) => s === 'VALID'),
    debounceTime(500),
    switchMap(() => api.save(form.getRawValue())),
    takeUntilDestroyed(destroyRef),
  )
  .subscribe();
```

注意：`statusChanges` 不會在訂閱當下重播目前狀態（它比較像事件），若一進頁面就已經 VALID，要自己先讀 `form.status` 或加 `startWith(form.status)`。這又是 cold／hot 語意在表單 API 上的投影。

## WebSocket：長來源的退訂

{% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %} 的 `NoticeService` 對外是 `notices$`。櫃檯頁若要顯示「最新一則通知」：

```ts desk-notice.ts
// desk-notice.ts（節錄）—— 長來源用 toSignal，銷毀自動退訂
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { map } from 'rxjs';
import { NoticeService } from './notice.service';

@Component({
  selector: 'app-desk-notice',
  template: `
    @if (latest(); as n) {
      <p role="status">新訂單{{ n.orderId }}</p>
    }
  `,
})
export class DeskNotice {
  protected readonly latest = toSignal(
  inject(NoticeService).notices$.pipe(map((n) => n)),
  { initialValue: null },
  );
}
```

`toSignal` 會在元件銷毀時退訂 `notices$`；因為 `NoticeService` 內部 Subject 是熱的、多人共用，**你的退訂不會關掉 WebSocket**，只是不再接收——這正是你要的。若錯誤地在元件裡 `new WebSocket` 又忘記關，才會洩漏連線。

## Router 事件：只在導覽結束時做事

有時要在「每次成功導覽」時清掉暫存搜尋關鍵字。Router 事件是 Observable：

```ts clear-on-navigate.ts
// clear-on-navigate.ts（節錄）—— NavigationEnd 時重置
import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { NavigationEnd, Router } from '@angular/router';
import { filter } from 'rxjs';
import { FormControl } from '@angular/forms';

const router = inject(Router);
const destroyRef = inject(DestroyRef);
const keyword = new FormControl('', { nonNullable: true });

router.events
  .pipe(
    filter((e): e is NavigationEnd => e instanceof NavigationEnd),
    takeUntilDestroyed(destroyRef),
  )
  .subscribe(() => keyword.reset());
```

不要把 Router 事件先 `toSignal` 再 `effect`——事件不是「目前值」，signal 會強迫你保留最後一次導覽物件，語意彆扭。

# 測試視角：怎麼驗證退訂與取消

不靠「感覺 Network 比較少」，用測試與 DevTools 把本篇的關鍵行為釘死。

## HttpTestingController 驗證取消

當 `switchMap` 取消前一個請求時，`HttpClient` 會 abort。在單元測試裡可以這樣確認（概念節錄，完整 TestBed 設定見 {% post_link angular-22-production Angular 22.2.7 專業實務 %}）：

```ts search.cancel.spec.ts
// search.cancel.spec.ts（概念）—— 第二次搜尋應取消第一次
import { HttpTestingController } from '@angular/common/http/testing';

// 1. 輸入「王」→ 期待一個 GET ?q=王
// 2. 在 flush 之前輸入「王小」→ 期待第二個 GET ?q=王小
// 3. 第一個 request 的 cancelled 應為 true（或 verify 時不再掛著）
// 4. flush 第二個 → 畫面狀態為 ok 且只有「王小」的結果
```

重點是**斷言打在 HTTP 層**，不要只斷言「最後畫面是對的」——畫面對了也可能兩次請求都跑完、只是剛好順序沒出事。

## 離開頁面後不應再有請求

對自動刷新元件：

1. 建立元件，開啟自動刷新。
2. `tick(30_000)`，期待一筆 GET。
3. `fixture.destroy()`。
4. 再 `tick(60_000)`，`HttpTestingController.verify()` 應通過（沒有未決請求，也沒有新請求）。

若第 4 步失敗，就是洩漏——回頭查有沒有 `takeUntilDestroyed`／`toSignal`。

## toObservable 合併的測試含義

測試裡若同步連續 `query.set('a'); query.set('ab'); query.set('abc');`，訂閱 `toObservable(query)` 的 spy 往往只看到最後的 `'abc'`（外加可能的初始值時序）。這不是 flaky，是 effect 排程。寫測試時用 `fixture.detectChanges()` 或 `await fixture.whenStable()` 對齊時序，並接受「中間值可能被合併」。

# 易混點總表與排錯

把全文最常踩的雷收成「症狀 → 原因 → 修法」，方便回查。

## 症狀對照

- **Network 出現兩筆一模一樣的 GET。** 兩個 `async` pipe 或兩個 `toSignal` 打到未共享的 cold Observable。修法：同一個模板取別名、或 service 欄位 `share`／`shareReplay`、或只留一個 `toSignal`。
- **離開頁面後仍每 N 秒請求。** 長來源沒退訂。修法：`takeUntilDestroyed` 或改 `toSignal`。
- **搜尋一次失敗後再也不動。** `catchError` 在 `switchMap` 外層。修法：移到內層。
- **點選很快時明細顯示舊訂單。** 沒用 `switchMap`（或用了 `mergeMap`）。修法：換 `switchMap`。
- **toSignal 丟 NG0203。** 不在注入環境呼叫。修法：移到欄位／建構子，或傳 `injector`／`DestroyRef`。
- **頁面一直 loading。** `combineLatest` 某個來源還沒發過值。修法：`startWith`。
- **toObservable 少了中間按鍵。** 預期內行為。若不能丟事件，來源改 Observable。
- **分類快取沒生效。** `shareReplay` 寫在方法裡。見多播篇。
- **導覽後搜尋框沒清。** 沒訂閱 `NavigationEnd`，或訂閱了但忘了 `takeUntilDestroyed`。
- **表單一進頁已 VALID 卻沒觸發自動儲存。** `statusChanges` 不重播目前值；加 `startWith`。

## 審 code 時的三個優先位置

1. 每個 `subscribe`：有沒有結束條件？該不該改 `toSignal`？
2. 每個 `catchError`：在內層還是外層？
3. 每個 `toSignal`／`takeUntilDestroyed`：是不是在注入環境？是不是 pipe 最後一個？

## 錯／勉強／正確：同一條搜尋需求

把開場的搜尋再對一次三種寫法：

- **錯：** `effect` 裡 `setTimeout` + `subscribe` HTTP，無取消、無統一錯誤態。
- **勉強：** 只用 `async` pipe 顯示 `valueChanges.pipe(debounceTime(300), switchMap(...))`，但模板寫兩次 `| async`，或錯誤沒轉成資料。
- **正確：** 整條管線在 RxJS 寫完（debounce、`switchMap`、內層 `catchError`、`startWith(loading)`），最後 `toSignal`；模板只讀 `state()`。

## 一張從需求到 API 的對照卡

把櫃檯頁會講到的句子，直接對到本篇用過的 API，方便以後回查：

- 「使用者打字，停一下才搜」→ `debounceTime`
- 「關鍵字沒變就不要重打」→ `distinctUntilChanged`
- 「新條件來了，舊請求丟掉」→ `switchMap`
- 「匯出按鈕連點，進行中就忽略」→ `exhaustMap`
- 「兩個來源都到了才算、之後誰變都重算」→ `combineLatest`
- 「錯誤不能讓整條輸入流死掉」→ 內層 `catchError`
- 「元件走了訂閱要停」→ `toSignal` 或 `takeUntilDestroyed`
- 「分類全站只打一次」→ 多播篇的 `shareReplay` 欄位
- 「同步 UI 狀態」→ `signal`／`computed`，不要 `BehaviorSubject`
- 「跨很多頁的訂單集合」→ 下一串 `ngrx-22-*`

若你發現自己在 `subscribe` 回呼裡用布林旗標模擬上面任何一句，停下來改回運算子——旗標版通常是競態與洩漏的溫床。

## 回查時優先看

- `toSignal`／`toObservable`／`takeUntilDestroyed` 的注入環境規則；`toObservable` 合併中間值。
- `catchError` 終結外層、`switchMap` 取消內層、`combineLatest` 需要每個來源先發一值。
- Network 的 canceled、離開頁面後是否仍有輪詢、搜尋失敗後能否繼續輸入。
- `rxResource`、Signal Forms 與 RxJS 的互通細節，以你專案的 Angular 22.2.7 與當日官方文件為準。

讀完若只能帶走三句話，就是這三句：時間與取消留給 RxJS；同步狀態留給 signal；橋樑（`toSignal`／`toObservable`／`takeUntilDestroyed`）要少、要明確、要放對生命週期。其餘細節都可以從這三句推回去查章節。若你在 code review 只抽查一件事，抽查「錯誤與退訂」：`catchError` 有沒有放對層、離開頁面後 Network 還會不會自己跳——這兩項過了，多數 RxJS／Angular 邊界問題就不會在上線後才爆。

# 接下來：NgRx SignalStore

這篇的做法撐到哪裡會吃力，以及接下來的系列接什麼。

單一元件或一個 service 管一塊狀態，用本篇的寫法就夠：signal 存狀態、RxJS 管線處理非同步、`toSignal` 接回畫面。OrderDesk 長大之後會遇到下一種痛：購物車、訂單列表要在**多個頁面**共用、要增刪改單筆訂單而不重新載入整份清單、載入中與錯誤狀態散在好幾個 service 裡。這時「signal 加 service」的寫法不是不行，而是每個團隊成員會各自發明一套結構。

下一個系列是 `ngrx-22-*`，用 NgRx SignalStore 把這件事收成固定的形狀：

- {% post_link ngrx-22-why-signal-store 為何要 Store %}：區域 signal 與跨頁面狀態的分界。
- {% post_link ngrx-22-signal-store-basics Store 基礎 %}：`signalStore`、`withState`、`withMethods`、`withComputed`。
- {% post_link ngrx-22-rxmethod-entities 非同步與實體 %}：`rxMethod`、`withEntities` 入門——`rxMethod` 接受的就是一條 RxJS 管線，本篇的 `debounceTime`、`switchMap`、`catchError` 位置與取消行為會原封不動搬進去。
- {% post_link ngrx-22-entities-relations 實體與關聯 %}：訂單與品項正規化。
- {% post_link ngrx-22-boundaries 邊界與對照 %}：裸 service、SignalStore、經典 `@ngrx/store` 怎麼選。

本篇不預支 SignalStore 的 API 細節；你只需要知道：**RxJS 不會因為上了 Store 就消失**，它從「元件裡的管線」變成「store 方法裡的管線」。

## 什麼時候還不用上 Store

導入 SignalStore 有成本：依賴、約定、學習。下列情況本篇的寫法通常就夠，不必為了「看起來專業」先上 Store：

- 狀態只活在單一路由／單一元件樹（櫃檯頁的選中 id、搜尋關鍵字）。
- 跨頁共用的是**幾乎不變的參考資料**（分類）——`shareReplay` 的 service 欄位即可。
- 非同步流程可以收在「一條管線 + `toSignal`」，還沒有複雜的實體正規化。
- 團隊人數少，service 命名與資料流還能靠 code review 對齊。

開始痛的訊號通常是：同一個 `Order[]` 在三個 service 各存一份、樂觀更新要改五個地方、新人不知道「載入中」該寫在哪。那時再讀 {% post_link ngrx-22-why-signal-store 為何要 Store %}，把本篇的管線原封搬進 `rxMethod`。

## 從本篇管線搬到 rxMethod 的心智圖

不必先會 SignalStore，只要先建立這個對應：

```text
元件裡：
  toObservable(query).pipe(debounceTime(300), switchMap(...), catchError(...))
  → toSignal(...)

SignalStore 裡（概念）：
  rxMethod<string>(pipe(debounceTime(300), switchMap(...), catchError(...)))
  → 方法被呼叫時把參數推進同一條管線
  → 結果用 patchState 寫進 store 的 signal 狀態
```

差異不在 RxJS，而在「狀態住在哪裡、誰有權寫入」。你在本篇練的 `catchError` 位置與 `switchMap` 取消，到了 `rxMethod` 仍然一字不差地重要。

# 瀏覽器支援

本篇的關鍵行為是「退訂會取消飛行中的請求」，底層靠 `AbortController`（Angular 22 預設的 Fetch 後端）。RxJS 與 Angular 的 signal 本身不是瀏覽器功能，沒有 caniuse 資料；瀏覽器門檻以 Angular 22 官方支援清單為準。OrderDesk 這類內部後台通常只支援現代瀏覽器，不必為了舊版 IE 回頭改寫訂閱模型；若真有內嵌 WebView 過舊，先確認它是否實作 `AbortController`，再決定要不要降級 HTTP 後端。

{% caniuse abortcontroller %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/API/AbortController %}
`AbortController` 可以中止一個或多個 Web 請求。
{% endblockquote %}

# 版本與官方文件

本篇用到的 `takeUntilDestroyed`、`toSignal`、`toObservable` 都在 `@angular/core/rxjs-interop`；`switchMap`、`debounceTime`、`catchError`、`combineLatest` 在 RxJS 7.8.2 都是穩定運算子。`resource`／`rxResource`、Signal Forms 與 RxJS 的互通方式，以當版官方文件為準；本篇示範仍以 Reactive Forms 的 `valueChanges` 為搜尋來源，與 {% post_link angular-22-forms Angular 22.2.7 表單 %} 的選型一致。版本鎖定的用意是：之後若 Angular 小改 interop 預設值，你可以對照本篇的「不要期待」清單，快速判斷是文件變了還是自己用錯生命週期。

{% blockquote Angular https://angular.dev/ecosystem/rxjs-interop %}
`toSignal`、`toObservable`、`takeUntilDestroyed` 的用法與限制。
{% endblockquote %}

{% blockquote RxJS https://rxjs.dev/api/operators/switchMap %}
`switchMap` 的行為，與取消前一個內層 Observable 的規則。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/signals %}
signal、computed、effect 與 RxJS 的邊界說明。
{% endblockquote %}

# 專有名詞中英對照

## Signals 與 RxJS 的邊界

- 信號（signal）：永遠有目前值、同步讀取、自動追蹤依賴的響應式狀態。
- 可觀察物件（Observable）：描述值如何隨時間到來的 RxJS 型別，可被訂閱、可被取消。
- 互通（interop）：signal 與 Observable 之間的轉換 API，位於 `@angular/core/rxjs-interop`。
- 冷（cold）：訂閱時才建立來源、每個訂閱者各自執行一次的 Observable，例如 `HttpClient.get()`。
- 注入環境（injection context）：可以呼叫 `inject()` 的執行位置，如建構子與欄位初始化式。

## HttpClient 與 async pipe

- 非同步管道（async pipe）：模板中訂閱 Observable、值到達時更新畫面、銷毀時自動退訂的 pipe。
- 退訂（unsubscribe）：結束對 Observable 的訂閱；對 HTTP 請求等於中止請求。
- 洩漏（leak）：元件已銷毀，訂閱仍在執行並持有資源。
- HTTP 資源（httpResource）：以 signal 驅動的宣告式 HTTP 載入 API。

## takeUntilDestroyed

- 銷毀時完成（takeUntilDestroyed）：在注入環境銷毀時讓 Observable 完成的運算子。
- 銷毀參考（DestroyRef）：Angular 提供的「銷毀時通知我」物件，用於註冊清理回呼。
- 飛行中請求（in-flight request）：已送出但尚未回應的請求。
- 競態（race condition）：多個非同步操作的完成順序影響結果，導致舊結果覆蓋新結果。

## toSignal 與 toObservable

- 可觀察物件轉信號（toSignal）：把 Observable 轉成唯讀 signal 的函式，立刻訂閱。
- 信號轉可觀察物件（toObservable）：把 signal 轉成 Observable，以 `effect` 實作，值會被合併。
- 初始值（initialValue）：`toSignal` 在來源發值之前的 signal 值。
- 同步發值要求（requireSync）：`toSignal` 選項，要求來源訂閱時同步發出第一個值。
- 相等比較（equal）：`toSignal` 用來決定是否更新 signal 的比較函式。
- 防抖（debounceTime）：等一段時間沒有新值才往下傳的運算子。
- 高階映射（switchMap）：每來一個外層值就取消前一個內層 Observable、改訂閱新的運算子。
- 錯誤捕捉（catchError）：把錯誤換成另一個 Observable 的運算子，位置決定管線是否終結。
- 可辨識聯集（discriminated union）：以共同欄位區分各狀態的聯集型別，用來表示載入中、成功、失敗。
- 最新合流（combineLatest）：每個來源都有值之後，任一來源新值就組合輸出的運算子。

## Signals 與 RxJS 怎麼選

- 衍生信號（computed）：由其他 signal 算出的唯讀 signal。
- 連結信號（linkedSignal）：預設值跟著來源、又可被覆寫的 signal。
- 行為主體（BehaviorSubject）：必須有初始值、新訂閱者立刻拿到目前值的 Subject。

## 路由、表單與 WebSocket

- 路由參數輸入（router input）：用 `input()` 綁定路由參數的寫法。
- 參數對應表（paramMap）：`ActivatedRoute` 提供的參數 Observable。
- 狀態變更（statusChanges）：Reactive Forms 在驗證狀態改變時發出的 Observable。
- 導覽結束（NavigationEnd）：Router 成功完成一次導覽時的事件。

## toSignal 進階

- 手動清理（manualCleanup）：關閉 `toSignal` 自動隨 injector 退訂的進階選項。
- 環境注入器（EnvironmentInjector）：可傳給 `toSignal`／`runInInjectionContext` 的 injector。
- 伺服器端渲染（SSR）：在伺服器產生 HTML；欄位上的 `toSignal` 也可能在伺服器訂閱。
- 狀態轉移（transfer state）：把伺服器已取得的資料帶到瀏覽器，避免重複請求。

## 接下來：NgRx SignalStore

- 信號儲存庫（SignalStore）：NgRx 以 signal 為基礎的狀態管理方案。
- 響應式方法（rxMethod）：SignalStore 中接受 RxJS 管線的方法工廠。
- 實體（entity）：有唯一識別、可正規化存放的資料，如訂單與品項。
- 樂觀更新（optimistic update）：先改畫面再等伺服器確認，失敗再回滾的更新策略。
- 區域狀態（local state）：只活在單一元件或單一路由的狀態，通常不必進 Store。
- 變更偵測（change detection）：框架決定何時把狀態同步到畫面的機制；zoneless 下更依賴 signal 通知。
