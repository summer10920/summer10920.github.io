---
title: 'RxJS 7.8.2 多播：Subject、BehaviorSubject、share 與 shareReplay'
categories:
  - 前端
  - Angular
tag:
  - RxJS
  - Angular
date: 2027-03-05 12:00:00
updated: 2027-03-05 12:00:00
---

![](assets/images/banner/angular.png)

RxJS 7.8.2 系列的多播篇：OrderDesk 的商品分類清單被三個畫面各自請求一次，Network 面板出現三筆一模一樣的 `GET /api/categories`。閱讀順序：cold Observable 為什麼「訂閱幾次就執行幾次」→ Subject 家族（`Subject`、`BehaviorSubject`、`ReplaySubject`、`AsyncSubject`）各自記住什麼 → `share` 怎麼把一次執行分給多個訂閱者 → `shareReplay` 做分類快取，為什麼要放在 service 的欄位而不是方法 → 快取失效、錯誤、參數化與記憶體 → 什麼時候不該快取 → 與 signal 的選型 → 名詞。

<!-- more -->

本篇鎖定 RxJS 7.8.2，範例放在 Angular 22.2.7 的 OrderDesk 情境，但多播本身是純 RxJS 的觀念，沒有 Angular 也成立。前面的 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 已經證明「兩個 `async` pipe 就是兩次請求」，並刻意把解法延後；這篇就是那份延後的答案。流的基礎（Observable、訂閱、退訂、cold／hot）見 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}；`pipe`、錯誤處理見 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}；`switchMap` 在「快取失效」會當場解釋，完整高階映射見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。畫面怎麼接（`toSignal`、`async` pipe、`takeUntilDestroyed`）見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名檔：`fake-http.ts` 是不依賴 Angular 的假 HTTP（用 `timer` 模擬 300 毫秒回應並記錄「送出第幾次請求」），其他純 RxJS 範例都引用它，可在任何 TypeScript 專案用 `rxjs@7.8.2` 跑出同樣的 Console 順序與次數。時間點以毫秒標在註解裡；行為對照 [rxjs.dev](https://rxjs.dev) 與 7.x 的 `share`／`ReplaySubject`／`BehaviorSubject` 語意。Angular 部分的 `CategoryService`、`NoticeService` 對照 angular.dev 22 版 API。
{% endnote %}

{% note info %}
**本篇跟 foundations 的 Subject 章怎麼分工**
{% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %} 只給 Subject 家族的「晚到者拿到什麼」速覽，並點出「不要公開 Subject」。本篇把同一組 API 放到 OrderDesk 的真實痛點裡：重複 HTTP、事件轉播、分類快取、刷新與錯誤。讀完 foundations 再讀本篇，不會覺得重複；直接從本篇進來，cold／hot 也會當場補齊。
{% endnote %}

# 冷 Observable 與重複請求

為什麼同一份分類資料會被請求好幾次，cold 與 hot 的差別到底在哪裡，以及「多播」要補上的是哪一塊。

## OrderDesk 分類清單的第一版

OrderDesk 的商品分類（主機、週邊、耗材、配件）幾乎不會變，卻有三個地方要用：訂單列表的篩選列、下單頁的商品選單、側欄的分類徽章。最直覺的寫法是做一個 `CategoryService`，每個畫面各自呼叫 `list()`：

```ts category.service.wrong.ts
// category.service.wrong.ts —— 錯：每個畫面各自訂閱，各自送一次請求
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { API_BASE_URL } from './api-base-url';

export interface Category {
  readonly id: string;
  name: string;
  sortOrder: number;
}

@Injectable({ providedIn: 'root' })
export class CategoryService {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);

  list(): Observable<Category[]> {
    return this.http.get<Category[]>(`${this.base}/categories`);
  }
}
```

三個畫面各自用 `toSignal` 接成 signal，程式碼本身沒有任何一行「看起來有問題」：

```ts order-filter-bar.wrong.ts
// order-filter-bar.wrong.ts（節錄）—— 篩選列：自己訂閱一份
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { CategoryService } from './category.service.wrong';

@Component({
  selector: 'app-order-filter-bar',
  template: `
    <select aria-label="依分類篩選">
      @for (c of categories(); track c.id) {
        <option [value]="c.id">{{ c.name }}</option>
      }
    </select>
  `,
})
export class OrderFilterBarWrong {
  protected readonly categories = toSignal(inject(CategoryService).list(), {
    initialValue: [] as { id: string; name: string; sortOrder: number }[],
  });
}
```

```ts product-picker.wrong.ts
// product-picker.wrong.ts（節錄）—— 下單頁選單：再訂閱一份
protected readonly categories = toSignal(inject(CategoryService).list(), { initialValue: [] });
```

```ts category-badge.wrong.ts
// category-badge.wrong.ts（節錄）—— 側欄徽章：又訂閱一份
protected readonly categories = toSignal(inject(CategoryService).list(), { initialValue: [] });
```

打開 DevTools 的 Network 面板，篩選 `categories`，進到下單頁，你會看到三筆 `GET /api/categories`：篩選列一筆、商品選單一筆、側欄一筆。回應內容完全相同，伺服器卻處理了三次；分類又很少變，這三次請求沒有一次是必要的。若再打開「庫存總覽」這種同時掛著篩選列與徽章的頁，請求數還會再往上疊。

{% mermaid graph LR %}
A["篩選列<br/>toSignal"] --> D["list()<br/>cold Observable"]
B["商品選單<br/>toSignal"] --> D
C["側欄徽章<br/>toSignal"] --> D
D --> E["GET /categories<br/>第 1 次"]
D --> F["GET /categories<br/>第 2 次"]
D --> G["GET /categories<br/>第 3 次"]
classDef bad fill:#ffe0e0,stroke:#c62828,color:#b71c1c
class E,F,G bad
{% endmermaid %}

**解析**

- 三個元件各自呼叫 `list()`，每次呼叫都回傳一個**新的** cold Observable。
- `toSignal` 在欄位初始化時立刻訂閱，所以三個元件建立時就各送一次請求。
- Network 面板的 Timing 幾乎重疊，不是「使用者連點三次」，是「同一輪渲染就打了三次」。
- TypeScript 與 Angular 編譯器不會警告：型別完全正確，錯在資料來源的語意。

## cold 與 hot 的差別

差別只有一句話：**資料來源（producer）是在訂閱時才建立，還是在訂閱之前就已經存在。**

先用最小的純 RxJS 範例看 cold。下面的 `Observable` 把「送出請求」寫在訂閱函式裡，所以每個訂閱者都會觸發一次：

```ts cold-hot.ts
// cold-hot.ts —— cold：producer 在訂閱時才建立
import { Observable, Subject } from 'rxjs';

let requestCount = 0;
const cold$ = new Observable<string>((subscriber) => {
  requestCount++;
  console.log(`送出第 ${requestCount} 次請求`); // 這行在每次訂閱時執行
  subscriber.next('分類清單');
  subscriber.complete();
});

cold$.subscribe((v) => console.log('A 收到', v));
cold$.subscribe((v) => console.log('B 收到', v));
```

Console 輸出：

```text
送出第 1 次請求
A 收到 分類清單
送出第 2 次請求
B 收到 分類清單
```

`HttpClient.get()` 回傳的就是這種東西：Observable 本身只是「怎麼送請求」的說明書，每個訂閱者各自拿一份說明書去執行。接著看 hot，把 producer 放到訂閱之外：

```ts cold-hot.ts
// 接續上面 —— hot：producer（Subject）在訂閱之前就存在
const hot$ = new Subject<string>();

hot$.subscribe((v) => console.log('A 收到', v));
hot$.next('分類清單 v1');            // A 在線，收到
hot$.subscribe((v) => console.log('B 收到', v));
hot$.next('分類清單 v2');            // A、B 都在線，都收到
```

```text
A 收到 分類清單 v1
A 收到 分類清單 v2
B 收到 分類清單 v2
```

**解析**

- hot 有兩個特性：**所有訂閱者看到的是同一份推送**（沒有「每人各一份」），以及**晚來的訂閱者錯過已經推過的值**（B 沒收到 v1）。
- cold 與 hot 沒有好壞，是不同的資料來源：HTTP 請求、`timer`、`defer` 是 cold；DOM 事件、WebSocket 推播、`Subject` 是 hot。
- 實用判斷法：問自己「第二個訂閱者進來時，工作會不會再做一次？」會就是 cold，不會就是 hot。

{% note info %}
**為什麼 foundations 也講 cold／hot，這裡又講一次**
基礎篇用抽象計數器示範；這裡把同一條規則對到 Network 面板的三筆 `GET`。後面的 `share`／`shareReplay` 全部建立在「把 cold 轉成『共享一次執行的 hot』」這句話上，所以這章不能省略。
{% endnote %}

## 勉強解法：把結果存進 signal

有人會先這樣修：service 自己訂閱一次，把結果塞進 signal，畫面只讀 signal。

```ts category.service.half.ts
// category.service.half.ts —— 勉強：service 自己訂閱，畫面讀 signal
import { HttpClient } from '@angular/common/http';
import { Injectable, inject, signal } from '@angular/core';
import { API_BASE_URL } from './api-base-url';

@Injectable({ providedIn: 'root' })
export class CategoryServiceHalf {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);

  readonly categories = signal<{ id: string; name: string; sortOrder: number }[]>([]);
  readonly error = signal<string | null>(null);
  private loaded = false;

  ensureLoaded(): void {
    if (this.loaded) return;
    this.loaded = true;
    this.http.get<{ id: string; name: string; sortOrder: number }[]>(`${this.base}/categories`).subscribe({
      next: (rows) => this.categories.set(rows),
      error: () => this.error.set('分類載入失敗'),
    });
  }
}
```

這確實把請求壓成一次，但代價很清楚：

- **失去可組合性。** 呼叫端不能再對這份資料做 `switchMap`、`retry`、`combineLatest`；它已經是同步的 signal 快照管線。
- **載入時機要自己管。** 誰呼叫 `ensureLoaded()`？忘了呼叫就空陣列；每個畫面都呼叫又要靠 `loaded` 旗標防重入。
- **錯誤與重試散落。** 失敗後要把 `loaded` 設回 `false` 才能重試，等於自己實作一半的快取狀態機。
- **刷新要另寫。** 後台新增分類後，沒有乾淨的「讓所有訂閱者同時拿到新清單」入口。

勉強解法證明「一次請求」做得到；本篇的正解是把「共享」留在 Observable 這一層（`share`／`shareReplay`），讓畫面端仍然可以決定要用 `toSignal`、`async` pipe 還是接進更大的管線。

## 多播要補上的那一塊

分類清單的需求是「請求只做一次，三個畫面共用結果，後來的畫面也能拿到」。這是 cold 與 hot 之間的轉換：在 cold 的來源前面放一個 hot 的中間人（Subject），讓它去訂閱來源一次，再把值分給所有下游。這件事叫多播（multicast）。RxJS 把它包成運算子 `share` 與 `shareReplay`，內部就是「來源 → Subject → 多個訂閱者」。要看懂這兩個運算子，先要懂 Subject。

{% mermaid graph TB %}
SRC["cold 來源<br/>HttpClient.get"] -->|"訂閱一次"| SUBJ["內部 Subject<br/>（hot 中間人）"]
SUBJ --> A["訂閱者 A"]
SUBJ --> B["訂閱者 B"]
SUBJ --> C["訂閱者 C（晚到）"]
classDef src fill:#ffe9d6,stroke:#e65100,color:#bf360c
classDef mid fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
classDef sub fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class SRC src
class SUBJ mid
class A,B,C sub
{% endmermaid %}

# Subject 家族

Subject 同時是 Observable 與 Observer 是什麼意思，四種 Subject 各自「記住」什麼、晚來的訂閱者拿到什麼，以及怎麼避免把它整個暴露出去。

## Subject：沒有記憶的轉播站

`Subject` 同時是 Observable（可以被訂閱）與 Observer（有 `next`／`error`／`complete`，可以被呼叫），所以它能一邊接收值、一邊轉播給所有目前的訂閱者。OrderDesk 的客服後台有「新訂單通知」：WebSocket 收到新訂單就推給側欄徽章與通知彈窗。

```ts order-notice.ts
// order-notice.ts —— Subject：只轉播「現在在線的人」
import { Subject } from 'rxjs';

interface OrderNotice {
  orderId: string;
  total: number;
  customer: string;
}

const notices = new Subject<OrderNotice>();

notices.subscribe((n) => console.log('側欄徽章', n.orderId));
notices.next({ orderId: 'A-1001', total: 1280, customer: '王小明' });

notices.subscribe((n) => console.log('通知彈窗', n.orderId)); // 晚到
notices.next({ orderId: 'A-1002', total: 560, customer: '陳怡君' });
```

```text
側欄徽章 A-1001
側欄徽章 A-1002
通知彈窗 A-1002
```

通知彈窗晚了一步訂閱，錯過 `A-1001`。這對「事件」是正確的語意（錯過的事件就是錯過了），但對「目前狀態」是錯的，下一節的 `BehaviorSubject` 就是為此而生。

Subject 結束之後的行為也要知道，因為它決定了多播的壞掉方式：

```ts order-notice.ts
// 接續上面
notices.complete();
notices.next({ orderId: 'A-1003', total: 99, customer: '林大偉' }); // 被忽略：Subject 已結束

notices.subscribe({
  next: (n) => console.log('永遠不會執行', n.orderId),
  complete: () => console.log('晚到者只收到 complete'),
});
```

```text
晚到者只收到 complete
```

`complete()` 或 `error()` 之後，Subject 就**終結了**：之後的 `next` 無效，新的訂閱者立刻拿到 complete（或 error）。Subject 不能「重開」，這一點在後面 `share` 的「重置」設計裡很重要。

再看錯誤終結：

```ts order-notice-error.ts
// order-notice-error.ts —— error 之後 Subject 同樣終結
import { Subject } from 'rxjs';

const notices = new Subject<string>();
notices.subscribe({
  next: (v) => console.log('收到', v),
  error: (e) => console.log('訂閱者 A 錯誤', e.message),
});
notices.error(new Error('socket closed'));
notices.next('這行不會出去');
notices.subscribe({
  next: () => console.log('不會執行'),
  error: (e) => console.log('晚到者立刻拿到同一個錯誤', e.message),
});
```

```text
訂閱者 A 錯誤 socket closed
晚到者立刻拿到同一個錯誤 socket closed
```

**解析**

- Subject 是 hot：推送發生在「誰訂閱」之外。
- 沒有緩衝：錯過就是錯過。
- 終結是永久的：一個誤觸的 `complete()`／`error()` 會讓整條通知通道停擺。

## 不要把 Subject 整個暴露出去

Subject 有個常見錯誤：為了方便，把它直接掛成 service 的公開欄位。

```ts notice.service.wrong.ts
// notice.service.wrong.ts —— 錯：任何元件都能 next／complete
import { Injectable } from '@angular/core';
import { Subject } from 'rxjs';

export interface OrderNotice {
  orderId: string;
  total: number;
  customer: string;
}

@Injectable({ providedIn: 'root' })
export class NoticeServiceWrong {
  readonly notices = new Subject<OrderNotice>(); // 公開的是 Subject 本體
}
```

```ts notice-abuse.ts
// notice-abuse.ts —— 某個元件裡一行就讓全站通知永久停擺
import { inject } from '@angular/core';
import { NoticeServiceWrong } from './notice.service.wrong';

inject(NoticeServiceWrong).notices.complete();
```

公開 Subject 等於把「發送權」交給全站，任何一個元件呼叫 `complete()`，其他訂閱者就再也收不到通知；呼叫 `next` 塞假資料也不會被型別擋下。慣用寫法是私有 Subject、對外只給唯讀的 Observable，發送入口收成具名方法：

```ts src/app/notice.service.ts
// notice.service.ts —— 對：私有 Subject，對外 asObservable()
import { Injectable } from '@angular/core';
import { Observable, Subject } from 'rxjs';

export interface OrderNotice {
  orderId: string;
  total: number;
  customer: string;
}

@Injectable({ providedIn: 'root' })
export class NoticeService {
  private readonly subject = new Subject<OrderNotice>();
  readonly notices$: Observable<OrderNotice> = this.subject.asObservable();

  push(notice: OrderNotice): void {
    if (!notice.orderId) {
      return; // 唯一的發送入口，之後要加驗證、記錄都在這裡
    }
    this.subject.next(notice);
  }
}
```

`asObservable()` 回傳的物件沒有 `next` 方法，TypeScript 會在編譯時擋下誤用。這與 Angular signal 的 `asReadonly()` 是同一個設計：**寫入權收在擁有者手上，對外只給讀取。**

{% note danger %}
**測試裡也常踩這個洞**
單元測試為了方便，有時會直接 `service.notices.next(...)`。若型別是 `Observable`，測試就被迫走公開 API（`push`），這正是你要的：測試與正式程式走同一條入口，假資料不會繞過驗證。
{% endnote %}

## BehaviorSubject：永遠有「目前值」

`BehaviorSubject` 是 Subject 加兩個保證：建立時**必須給初始值**，以及**新訂閱者一訂閱就同步收到目前值**。它代表的是「狀態」，不是「事件」。OrderDesk 訂單列表的狀態篩選（已下單／已出貨）就是狀態：

```ts status-filter.ts
// status-filter.ts —— BehaviorSubject：訂閱當下就拿到目前值
import { BehaviorSubject } from 'rxjs';

type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

const status$ = new BehaviorSubject<OrderStatus>('placed'); // 必須有初始值

status$.subscribe((s) => console.log('列表依', s, '篩選')); // 立刻執行一次
status$.next('shipped');
console.log('目前值', status$.value);                       // 同步讀取
status$.subscribe((s) => console.log('徽章讀到', s));        // 晚到，仍拿到 shipped
```

```text
列表依 placed 篩選
列表依 shipped 篩選
目前值 shipped
徽章讀到 shipped
```

晚到的徽章沒有錯過任何事：它訂閱的瞬間就拿到最新的 `shipped`。`.value`（或 `getValue()`）可以同步讀取目前值，但這是**快照**，不是訂閱，用錯地方會得到「不會更新」的程式：

```ts status-filter.wrong.ts
// status-filter.wrong.ts —— 錯：用 .value 取代訂閱，之後的變化完全看不到
type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';
declare const status$: { value: OrderStatus; next(v: OrderStatus): void };
declare function loadOrders(status: OrderStatus): unknown[];

const rows = loadOrders(status$.value); // 只在這一刻讀一次 'placed'
status$.next('shipped');                // rows 不會跟著重算
```

```ts status-filter.pipe.ts
// status-filter.pipe.ts —— 對：讓篩選條件變成串流的一環
import { BehaviorSubject, switchMap } from 'rxjs';
import type { Observable } from 'rxjs';

type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';
declare const status$: BehaviorSubject<OrderStatus>;
declare const orders: { list(status: OrderStatus): Observable<unknown[]> };

// switchMap：換新條件就取消舊請求，改用新的
const rows$ = status$.pipe(switchMap((s) => orders.list(s)));
```

`.value` 適合在事件處理函式裡「讀一下目前值再做事」，不適合用來組合串流。另外兩個邊界：

- `BehaviorSubject` 結束（`complete()`）之後，新訂閱者只會收到 complete，**不會**再拿到最後的值。
- `error()` 之後讀 `.value` 會丟出那個錯誤；之後訂閱者立刻收到同一個 error。

```ts behavior-terminated.ts
// behavior-terminated.ts —— complete／error 之後的晚到者
import { BehaviorSubject } from 'rxjs';

const a = new BehaviorSubject<string>('placed');
a.complete();
a.subscribe({
  next: (v) => console.log('不會印', v),
  complete: () => console.log('complete 後晚到者只拿到 complete'),
});

const b = new BehaviorSubject<string>('placed');
b.error(new Error('boom'));
try {
  console.log(b.value);
} catch (e) {
  console.log('讀 .value 丟出', (e as Error).message);
}
```

```text
complete 後晚到者只拿到 complete
讀 .value 丟出 boom
```

{% note warning %}
**Angular 22 的同步狀態，預設先想 signal**
「永遠有目前值、同步可讀、會通知變化」正是 `signal()` 的定義，而且 signal 沒有 `complete`／`error` 的終結問題，也不需要退訂。OrderDesk 的狀態篩選在新程式碼裡會寫成 `signal<OrderStatus>('placed')`；`BehaviorSubject` 留給「這個狀態要直接進 RxJS 管線」或既有程式碼。兩者之間怎麼轉換，見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %} 與 {% post_link angular-22-signals Angular 22.2.7 響應式狀態 %}。
{% endnote %}

## ReplaySubject 與 AsyncSubject

另外兩種 Subject 少用，但 `shareReplay` 的內部就是 `ReplaySubject`，所以要懂。

`ReplaySubject(n)` 記住**最近 n 個值**，晚來的訂閱者一訂閱就按順序重播這 n 個。`bufferSize` 不給就是無限（記住全部）；第二個參數 `windowTime` 限制「只重播最近幾毫秒內的值」。

```ts recent-notices.ts
// recent-notices.ts —— ReplaySubject(2)：晚到者補看最近兩則
import { ReplaySubject } from 'rxjs';

const recent = new ReplaySubject<{ orderId: string }>(2);
recent.next({ orderId: 'A-1001' });
recent.next({ orderId: 'A-1002' });
recent.next({ orderId: 'A-1003' });

recent.subscribe((n) => console.log('剛打開的通知面板', n.orderId));
```

```text
剛打開的通知面板 A-1002
剛打開的通知面板 A-1003
```

`A-1001` 被擠出緩衝區了。與 `BehaviorSubject` 的差別有兩點：

- `ReplaySubject` **不需要初始值**（沒有值就什麼都不重播）。
- 它**結束後仍會重播緩衝區**再收到 complete——這正是 `shareReplay` 能讓 HTTP 回應「完成後還能被晚到者拿到」的原因。

```ts replay-after-complete.ts
// replay-after-complete.ts —— complete 之後仍重播緩衝區
import { ReplaySubject } from 'rxjs';

const recent = new ReplaySubject<string>(1);
recent.next('分類 v3');
recent.complete();
recent.subscribe({
  next: (v) => console.log('晚到者仍拿到', v),
  complete: () => console.log('然後才 complete'),
});
```

```text
晚到者仍拿到 分類 v3
然後才 complete
```

加上 `windowTime` 的行為：

```ts replay-window.ts
// replay-window.ts —— 只重播最近 1000 毫秒內的值（示意）
import { ReplaySubject } from 'rxjs';

const recent = new ReplaySubject<string>(Number.POSITIVE_INFINITY, 1000);
recent.next('太舊');
// 假設此處經過超過 1000 毫秒
setTimeout(() => {
  recent.subscribe((v) => console.log('只會看到夠新的', v));
  recent.next('夠新');
}, 1100);
```

`AsyncSubject` 只在 `complete()` 時發出**最後一個值**，之前的 `next` 都不會送出：

```ts async-subject.ts
// async-subject.ts —— 結算金額：中間值不送，complete 才送最後一個
import { AsyncSubject } from 'rxjs';

const settlement = new AsyncSubject<number>();
settlement.subscribe((v) => console.log('結算金額', v));
settlement.next(100);
settlement.next(250);
settlement.next(320);
settlement.complete();
```

```text
結算金額 320
```

結束後的晚到者也拿得到那個最後值。它最像 Promise（只有一個最終結果），實務上直接用 `Promise` 或單值的 Observable 通常更清楚，知道有它即可。

## 四種 Subject 怎麼選

晚到的訂閱者拿到什麼，是選型的唯一標準：

- `Subject`：什麼都沒有，只收到之後的值。適合**事件**（通知、點擊、推播）。
- `BehaviorSubject`：拿到目前值，再收到之後的值。適合**狀態**，必須有合理的初始值。
- `ReplaySubject(n)`：重播最近 n 個（可加時間窗），再收到之後的值。適合「晚到者要補看一小段歷史」。
- `AsyncSubject`：完成時才拿到最後一個值。接近 Promise，很少用。

{% mermaid graph TD %}
Q1{"晚到的訂閱者<br/>要補到什麼？"} -->|"不補，只要之後的"| A["Subject"]
Q1 -->|"一個目前值<br/>（有合理初始值）"| B["BehaviorSubject"]
Q1 -->|"最近幾個"| C["ReplaySubject(n)"]
Q1 -->|"只要最後結果"| D["AsyncSubject<br/>或直接用 Promise"]
classDef pick fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef rare fill:#fff3cd,stroke:#664d03,color:#664d03
class A,B,C pick
class D rare
{% endmermaid %}

「沒有初始值，但晚到者要拿到最新一個」是最容易選錯的情境：`BehaviorSubject` 不能用（沒有合理初始值，硬塞 `null` 會讓下游多一層判斷），要用 `new ReplaySubject<T>(1)`。這也是 `shareReplay(1)` 的行為。

## 用 Subject 橋接「非 RxJS 的回呼」

除了 WebSocket，OrderDesk 還會碰到第三方 SDK 只提供回呼的情況——例如列印服務、掃碼槍、客製支付端末。Subject 是把它們接進 RxJS 世界的標準接頭：

```ts barcode.service.ts
// barcode.service.ts —— 掃碼槍回呼 → Subject → Observable
import { Injectable } from '@angular/core';
import { Observable, Subject } from 'rxjs';

declare const BarcodeScanner: {
  onScan(handler: (code: string) => void): void;
  offScan(handler: (code: string) => void): void;
};

@Injectable({ providedIn: 'root' })
export class BarcodeService {
  private readonly scans = new Subject<string>();
  readonly scans$: Observable<string> = this.scans.asObservable();
  private readonly handler = (code: string) => this.scans.next(code.trim());

  start(): void {
    BarcodeScanner.onScan(this.handler);
  }

  stop(): void {
    BarcodeScanner.offScan(this.handler);
  }
}
```

下單頁只訂閱 `scans$`，再用 `filter` 丟掉空字串；測試時直接呼叫私有入口的替代——公開一個 `emitForTest` 或把 `handler` 抽成可注入——而不用真的接硬體。重點仍是：**回呼進 Subject，畫面只看 Observable**。

{% note warning %}
**回呼橋接時不要忘記解除註冊**
`start()` 若在多個元件各呼叫一次，SDK 可能重複註冊同一個 handler，掃一次碼會 `next` 兩次。要嘛做成 root 單例只註冊一次，要嘛用引用計數（第一個訂閱者 `start`、最後一個退訂 `stop`），寫法類似 `share` 的 refCount 語意。
{% endnote %}

## 把 WebSocket 接進 NoticeService

回到 OrderDesk 客服後台：WebSocket 推來的訊息要進 `NoticeService`，再分給側欄與彈窗。這裡 Subject 是「邊界適配器」，不是「狀態倉庫」：

```ts src/app/notice.service.ts
// notice.service.ts —— WebSocket → Subject → 多個畫面
import { Injectable, inject, OnDestroy } from '@angular/core';
import { Observable, Subject } from 'rxjs';
import { WS_URL } from './ws-url';

export interface OrderNotice {
  orderId: string;
  total: number;
  customer: string;
}

@Injectable({ providedIn: 'root' })
export class NoticeService implements OnDestroy {
  private readonly subject = new Subject<OrderNotice>();
  readonly notices$: Observable<OrderNotice> = this.subject.asObservable();
  private readonly socket: WebSocket;

  constructor() {
    this.socket = new WebSocket(inject(WS_URL));
    this.socket.addEventListener('message', (event) => {
      const notice = JSON.parse(String(event.data)) as OrderNotice;
      this.push(notice);
    });
  }

  push(notice: OrderNotice): void {
    this.subject.next(notice);
  }

  ngOnDestroy(): void {
    this.socket.close();
    // 注意：root service 幾乎不會銷毀；若真的銷毀，再決定要不要 complete
  }
}
```

**解析**

- WebSocket 是 hot 來源；Subject 只是把它轉成 Observable 介面，方便畫面用 `toSignal` 或手動訂閱。
- 不要對這種長壽 Subject 呼叫 `complete()`，除非整個應用真的結束。
- 若晚到的通知面板要補看最近幾則，把內部改成 `ReplaySubject(20)`，對外仍然 `asObservable()`。

# share：把一次執行分給多個訂閱者

`share()` 在內部做了什麼、什麼時候它會「重置」讓下一個訂閱者重新送請求，以及怎麼調整，才能用它修好第一章的重複請求。

## 共用的假 HTTP

先建立不依賴 Angular 的假 HTTP，後面所有範例共用：

```ts fake-http.ts
// fake-http.ts —— 模擬 OrderDesk 的 GET /categories（300 毫秒回應）並記錄次數
import { defer, map, timer, throwError, Observable } from 'rxjs';

export interface Category {
  id: string;
  name: string;
  sortOrder: number;
}

export const stats = { hits: 0 };

const respond = (): Observable<Category[]> =>
timer(300).pipe(
  map(() => [
  { id: 'c1', name: '主機', sortOrder: 1 },
  { id: 'c2', name: '週邊', sortOrder: 2 },
  { id: 'c3', name: '耗材', sortOrder: 3 },
  ]),
);

export const fakeCategories$: Observable<Category[]> = defer(() => {
  stats.hits++;
  console.log(`HTTP 第 ${stats.hits} 次`);
  return respond();
});

// 第一次訂閱失敗、之後成功：用來觀察錯誤的處理
let flakyRound = 0;
export const fakeFlaky$: Observable<Category[]> = defer(() => {
  stats.hits++;
  console.log(`HTTP 第 ${stats.hits} 次`);
  return ++flakyRound === 1 ? throwError(() => new Error('503')) : respond();
});

export function resetFakeHttp(): void {
  stats.hits = 0;
  flakyRound = 0;
}
```

`defer` 讓每次訂閱都重新執行函式，所以計數器會準確反映「來源被執行了幾次」。`stats.hits` 是整支程式共用的計數，同一個檔案跑多段範例時會接續累加，下面的輸出以「每段範例單獨執行」為準；需要時呼叫 `resetFakeHttp()`。

## share() 的預設行為

現在用 `share()` 包住來源，同時有 A、B 訂閱，一秒後再來一個 C：

```ts share-basic.ts
// share-basic.ts —— share() 預設：同時在線者共用，完成後就重置
import { share } from 'rxjs';
import { fakeCategories$, resetFakeHttp } from './fake-http';

resetFakeHttp();
const shared$ = fakeCategories$.pipe(share());

shared$.subscribe((c) => console.log('A 收到', c.length, '筆'));
shared$.subscribe((c) => console.log('B 收到', c.length, '筆'));

setTimeout(() => shared$.subscribe((c) => console.log('C（晚到）收到', c.length, '筆')), 1000);
```

```text
HTTP 第 1 次                  // t=0：A 訂閱，觸發來源；B 加入同一次執行
A 收到 3 筆                   // t=300
B 收到 3 筆                   // t=300
HTTP 第 2 次                  // t=1000：C 晚到，來源已完成且被重置，重新執行
C（晚到）收到 3 筆            // t=1300
```

A 與 B 共用了一次請求，這解決了「同時渲染的兩個 `async` pipe」問題。但 C 晚到時又送了第二次請求：`share()` 預設在來源**完成**後重置，下一個訂閱者會重新訂閱來源。這是設計，不是 bug——`share()` 是為了「共享一次進行中的執行」，不是為了「快取結果」。

{% mermaid graph LR %}
A["訂閱者 A"] --> S["share 內部<br/>Subject"]
B["訂閱者 B"] --> S
S --> U["來源 cold Observable<br/>只訂閱一次"]
U --> H["GET /categories"]
C["訂閱者 C（晚到）"] -. "來源已完成<br/>重置後重新訂閱" .-> S
classDef ours fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef net fill:#ffe9d6,stroke:#e65100,color:#bf360c
class A,B,C,S ours
class U,H net
{% endmermaid %}

運作機制（`share` 的原始碼語意）：

1. 第一個訂閱者進來時，`share` 建立一個內部 Subject 並訂閱來源。
2. 後續訂閱者只是訂閱這個 Subject，不會再觸發來源。
3. 當**所有訂閱者都退訂**、或來源**完成**、或來源**出錯**，內部狀態就依設定決定要不要重置。
4. 重置的意思是丟掉那個（已終結的）Subject，下一個訂閱者進來時重新建立並重新訂閱來源。

## 飛行中共用：請求還沒回來就有第二個訂閱者

把時間軸拉近，才能看清 `share` 真正擅長的場景：

```ts share-inflight.ts
// share-inflight.ts —— 兩個訂閱者在 300 毫秒回應前都進來
import { share } from 'rxjs';
import { fakeCategories$, resetFakeHttp } from './fake-http';

resetFakeHttp();
const shared$ = fakeCategories$.pipe(share());

shared$.subscribe((c) => console.log('篩選列', c.map((x) => x.name).join(',')));
setTimeout(() => {
  shared$.subscribe((c) => console.log('側欄', c.map((x) => x.name).join(',')));
}, 50); // 仍在飛行中
```

```text
HTTP 第 1 次
篩選列 主機,週邊,耗材
側欄 主機,週邊,耗材
```

只有一次 HTTP。這正是「同模板兩個 `async` pipe」或「父元件與子元件幾乎同時 `toSignal`」的情況。

## share 的設定物件

`share` 在 RxJS 7 接受一個設定物件，預設值如下，每一項決定一種「重置」：

- `connector`：用來多播的 Subject 工廠，預設 `() => new Subject()`。換成 `() => new ReplaySubject(1)` 就有重播能力。
- `resetOnError`：來源出錯時重置，預設 `true`。
- `resetOnComplete`：來源完成時重置，預設 `true`。
- `resetOnRefCountZero`：所有訂閱者都退訂時重置（並取消對來源的訂閱），預設 `true`。

把三個 reset 都關掉、connector 換成 `ReplaySubject(1)`，就得到「永遠快取最新值」的行為，也就是 `shareReplay` 的前身：

```ts share-config.ts
// share-config.ts —— 手動設定 share，行為等同 shareReplay(1)（refCount 為 false）
import { ReplaySubject, share } from 'rxjs';
import { fakeCategories$, type Category } from './fake-http';

const cached$ = fakeCategories$.pipe(
  share({
  connector: () => new ReplaySubject<Category[]>(1), // 記住最新一個
  resetOnError: true,         // 失敗不快取，下次重試
  resetOnComplete: false,     // 完成後保留快取
  resetOnRefCountZero: false, // 沒人訂閱也保留（來源已完成，無資源可釋放）
}),
);
```

實務上不需要手寫：`shareReplay` 是同一份設定的縮寫（下一章）。但要知道它不是魔法，而是 `share` 加上固定設定，所以「為什麼 `shareReplay` 會有那些行為」都可以從這四個開關推出來。

{% note info %}
**RxJS 7 的 multicast 運算子清單**
舊教學常見的 `publish`、`publishReplay`、`multicast`、`refCount` 在 7 版已標示棄用，官方標示 8 版移除；它們的用途都能用 `share`／`shareReplay` 設定物件取代。唯一例外是「我要自己決定何時開始訂閱來源」，7 版提供 `connectable()` 與 `connect()` 這組新 API。OrderDesk 的分類快取用不到手動 connect；若你在讀舊碼看到 `publish().refCount()`，就把它對應成 `share()`。
{% endnote %}

## 用 share 修兩個 async pipe 的問題

回到 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 的 cold Observable 章節：同一個模板有兩個 `orders$ | async`，一個顯示筆數、一個渲染列表。在 service 裡加 `share()` 就能讓兩個訂閱者共用一次請求：

```ts order-summary.shared.ts
// order-summary.shared.ts（節錄）—— 兩個 async pipe 同時訂閱，共用一次請求
import { inject } from '@angular/core';
import { share } from 'rxjs';
import { OrderService } from './order.service';

readonly orders$ = inject(OrderService).list('placed').pipe(share());
```

這在**同一輪渲染、兩個訂閱者幾乎同時進來**時有效，因為第二個訂閱者進來時，第一次請求還在飛。但它依賴時機：如果列表是在 `@if` 的某個分支裡、晚幾毫秒才訂閱，而請求剛好已經完成，就又會多送一次。需要「不管何時訂閱都共用」時，要用重播版本，也就是 `shareReplay`。對這個特定問題，更簡單的解法其實是 `toSignal`（只訂閱一次，signal 讀幾次都一樣），這也是 Angular 22 的預設——細節見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。

## 全部退訂時會取消來源

`resetOnRefCountZero: true`（預設）還有一個副作用：最後一個訂閱者離開時，對來源的訂閱會被取消。對 `HttpClient` 來說，取消等於中止請求：

```ts share-cancel.ts
// share-cancel.ts —— 最後一個訂閱者退訂，飛行中請求被取消
import { share } from 'rxjs';
import { fakeCategories$, resetFakeHttp } from './fake-http';

resetFakeHttp();
const shared$ = fakeCategories$.pipe(share());
const subA = shared$.subscribe();
const subB = shared$.subscribe();
subA.unsubscribe();
subB.unsubscribe(); // refCount 歸零 → 取消來源（若仍在 300 毫秒內）
```

若兩個畫面幾乎同時離開，剛好請求還在飛，Network 面板會看到 `canceled`。這通常是好事（省流量）；若你需要「就算暫時沒人看也要把請求跑完並快取」，就要關掉 `resetOnRefCountZero`，或改用下一章的 `shareReplay({ refCount: false })`。

# shareReplay：分類快取

怎麼用 `shareReplay` 讓 OrderDesk 的分類清單只請求一次、之後所有畫面都拿到同一份，快取要放在哪裡才有效，以及它在錯誤、記憶體、參數化與失效四個面向各有什麼行為。

## 快取放在欄位，不是方法

`shareReplay(1)` 的意思是：共用一次執行，並記住最新 1 個值給後來的訂閱者。直覺的第一版是在原本的 `list()` 方法尾巴加上去：

```ts category.service.wrong2.ts
// category.service.wrong2.ts —— 錯：每次呼叫方法都建立一條新的 pipe，快取形同虛設
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable, shareReplay } from 'rxjs';
import { API_BASE_URL } from './api-base-url';
import type { Category } from './category.model';

@Injectable({ providedIn: 'root' })
export class CategoryServiceWrong2 {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);

  list(): Observable<Category[]> {
    return this.http.get<Category[]>(`${this.base}/categories`).pipe(shareReplay(1));
  }
}
```

`shareReplay(1)` 的快取記在**它自己那個 operator 實例**裡（內部的 ReplaySubject）。方法每被呼叫一次，就建立一條新的 `http.get().pipe(shareReplay(1))`，每條都有自己的快取，彼此完全不知道對方存在。用純 RxJS 驗證這件事：

```ts method-vs-field.ts
// method-vs-field.ts —— 方法版 vs 欄位版
import { shareReplay } from 'rxjs';
import { fakeCategories$, resetFakeHttp } from './fake-http';

resetFakeHttp();

const listMethod = () => fakeCategories$.pipe(shareReplay(1)); // 每次呼叫都是新的 pipe
listMethod().subscribe(); // HTTP 第 1 次
listMethod().subscribe(); // HTTP 第 2 次 —— 沒有共用

const listField$ = fakeCategories$.pipe(shareReplay(1)); // 只建立一次
listField$.subscribe(); // HTTP 第 3 次
listField$.subscribe(); // 沒有新的 HTTP —— 共用同一次
```

```text
HTTP 第 1 次
HTTP 第 2 次
HTTP 第 3 次
```

方法版送了兩次，欄位版只送一次。對的寫法是把快取放在 service 的**欄位**上，讓整個應用只建立一條 pipe：

```ts src/app/category.service.ts
// category.service.ts —— 對：快取放在欄位，整個應用只有一份
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable, shareReplay } from 'rxjs';
import { API_BASE_URL } from './api-base-url';

export interface Category {
  readonly id: string;
  name: string;
  sortOrder: number;
}

@Injectable({ providedIn: 'root' })
export class CategoryService {
  private readonly http = inject(HttpClient);   // 必須宣告在 categories$ 之前
  private readonly base = inject(API_BASE_URL);

  // 欄位初始化只執行一次；providedIn: 'root' 讓整個應用共用同一個實例
  readonly categories$: Observable<Category[]> = this.http
    .get<Category[]>(`${this.base}/categories`)
    .pipe(shareReplay({ bufferSize: 1, refCount: false }));
}
```

有三個細節：

- **欄位順序有意義。** class 欄位依宣告順序初始化，`categories$` 的初始化式用到 `this.http` 與 `this.base`，它們必須寫在前面，否則拿到 `undefined`。
- **請求還沒送出。** 欄位初始化只是建好 pipe，`http.get()` 仍是 cold，要等第一個訂閱者出現才送請求。沒人用分類的頁面不會多打一次 API。
- **實例要是單例。** 快取活在 service 實例裡，所以 service 要 `providedIn: 'root'`（或其他確定單一的層級）。如果這個 service 被放進元件層級的 `providers`，每個元件實例就各有一份快取，等於又回到方法版。

三個畫面改成都訂閱 `categories$`，進到下單頁，Network 面板只剩**一筆** `GET /api/categories`：

```ts src/app/order-filter-bar.ts
// order-filter-bar.ts（節錄）—— 其他兩個畫面寫法相同，訂閱的是同一條 pipe
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { CategoryService } from './category.service';

@Component({ selector: 'app-order-filter-bar', template: `…` })
export class OrderFilterBar {
  readonly categories = toSignal(inject(CategoryService).categories$, { initialValue: [] });
}
```

{% mermaid graph LR %}
A["篩選列 toSignal"] --> P["categories$<br/>shareReplay(1)"]
B["商品選單 toSignal"] --> P
C["側欄徽章 toSignal"] --> P
P --> H["GET /categories<br/>只一次"]
classDef good fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef net fill:#ffe9d6,stroke:#e65100,color:#bf360c
class A,B,C,P good
class H net
{% endmermaid %}

## refCount：要不要在沒人訂閱時放掉來源

`shareReplay` 的設定物件有個 `refCount`，預設 `false`。它對應前面 `share` 的 `resetOnRefCountZero`：`refCount: true` 表示所有訂閱者都退訂時，取消對來源的訂閱並重置；`false` 表示沒人訂閱了也**繼續**訂閱來源。

對會完成的 HTTP，兩者差別很小；但對**不會完成**的長來源，差別就是資源洩漏。用 `interval` 模擬「訂單即時計數」的長來源：

```ts refcount.ts
// refcount.ts —— refCount: false 時，退訂後來源仍在跑
import { interval, shareReplay, tap } from 'rxjs';

const ticks$ = interval(1000).pipe(
  tap((n) => console.log('來源仍在跑', n)),
  shareReplay(1), // 等同 { bufferSize: 1, refCount: false }
);

const sub = ticks$.subscribe();
setTimeout(() => sub.unsubscribe(), 2500); // 2.5 秒後唯一的訂閱者離開
```

```text
來源仍在跑 0      // t=1000
來源仍在跑 1      // t=2000
來源仍在跑 2      // t=3000 —— 訂閱者早已離開，來源還在跑
來源仍在跑 3      // t=4000 …… 永遠不會停
```

把 `shareReplay(1)` 改成 `shareReplay({ bufferSize: 1, refCount: true })`，輸出到 `來源仍在跑 1` 就停，因為最後一個訂閱者退訂時來源也被取消了。所以選擇規則是：

- **來源會完成**（HTTP）且是 root 單例 service 的快取 → `refCount: false` 沒問題，也是最直白的「快取到天荒地老」。
- **來源不會完成**（`interval`、WebSocket、DOM 事件）→ 一律 `refCount: true`，否則沒人在聽了來源還在跑。
- 同一條 pipe 在元件之間反覆有人訂閱、有人退訂 → `refCount: true` 且請求還在飛時全部退訂，**請求會被取消**，下一個訂閱者重新送。這是 `HttpClient` 退訂即中止請求帶來的結果。

有個細節值得一提：`refCount: true` 並不會讓**已經完成**的 HTTP 快取消失。RxJS 在來源已完成後，訂閱者數量歸零不會觸發重置（`resetOnComplete` 在 `shareReplay` 裡固定為 `false`），所以回應回來之後，快取仍然保留，直到你自己讓它失效。

{% note warning %}
**shareReplay(1) 的短寫法預設 refCount: false**
很多人以為「有 refCount 行為」是預設。不是。`shareReplay(1)` ≡ `shareReplay({ bufferSize: 1, refCount: false })`。對長來源務必寫完整物件並設 `refCount: true`。
{% endnote %}

## 快取失效：手動刷新，不要用 windowTime

分類「幾乎不會變」不等於「永遠不會變」。後台新增一個分類後，快取必須能更新。常見的第一直覺是 `windowTime`：

```ts category.service.window.ts
// category.service.window.ts —— 錯：以為 5 秒後會自動重新請求
import { shareReplay } from 'rxjs';
declare const source$: import('rxjs').Observable<unknown>;

source$.pipe(shareReplay({ bufferSize: 1, windowTime: 5000, refCount: true }));
```

這個寫法的行為跟直覺相反：`windowTime` 只決定「緩衝區裡的值最多保留多久」。5 秒後值過期了，但來源早已完成、內部 Subject 也已終結（沒有重置），晚到的訂閱者會得到**什麼值都沒有、直接 complete**，畫面是空的，而且不會重新請求。（這是從 `ReplaySubject` 的實作推出的行為，你可以用前面的 `fake-http.ts` 搭 `setTimeout` 6 秒後訂閱，自己確認 Console 沒有輸出任何分類。）

可靠的做法是讓「刷新」成為串流的一部分：用一個 `BehaviorSubject` 當觸發器，每次觸發就重新請求，結果再被 `shareReplay` 快取。

```ts src/app/category.service.ts
// category.service.ts —— 對：可手動刷新的快取
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { BehaviorSubject, Observable, shareReplay, switchMap } from 'rxjs';
import { API_BASE_URL } from './api-base-url';

export interface Category {
  readonly id: string;
  name: string;
  sortOrder: number;
}

@Injectable({ providedIn: 'root' })
export class CategoryService {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);
  private readonly reload$ = new BehaviorSubject<void>(undefined); // 有初始值：第一個訂閱者進來就會請求

  readonly categories$: Observable<Category[]> = this.reload$.pipe(
    switchMap(() => this.http.get<Category[]>(`${this.base}/categories`)),
    shareReplay({ bufferSize: 1, refCount: false }),
  );

  refresh(): void {
    this.reload$.next(); // 後台新增分類成功後呼叫
  }
}
```

運作順序：

1. 第一個訂閱者進來，`BehaviorSubject` 同步送出初始值，觸發第一次請求。
2. 之後所有訂閱者共用 `shareReplay` 的快取。
3. 呼叫 `refresh()` 時，`reload$` 再送一個值，`switchMap` 重新請求（若上一次還在飛就取消）。
4. 新結果進入 `shareReplay`，**所有目前的訂閱者同時收到新清單**，不需要重新訂閱。

這裡用到的 `switchMap` 做的事只有一件：外層（`reload$`）每來一個新值，就取消前一個內層請求、改訂閱新的。更完整的高階映射比較見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。

後台「新增分類」表單成功後呼叫：

```ts category-admin.ts
// category-admin.ts（節錄）—— 新增成功後刷新快取
import { inject } from '@angular/core';
import { CategoryService } from './category.service';

private readonly categories = inject(CategoryService);

protected onCreated(): void {
  this.categories.refresh();
}
```

## 錯誤：失敗不會被快取

另一個常見的誤解是「`shareReplay` 會把錯誤記住，之後永遠失敗」。在 RxJS 7.8（`shareReplay` 內部是 `share`，`resetOnError: true`）並非如此：出錯時內部狀態重置，下一個訂閱者會重新訂閱來源。

```ts flaky.ts
// flaky.ts —— 第一次失敗，之後重新訂閱會再試
import { shareReplay } from 'rxjs';
import { fakeFlaky$, resetFakeHttp } from './fake-http';

resetFakeHttp();
const cached$ = fakeFlaky$.pipe(shareReplay(1));

cached$.subscribe({ error: (e) => console.log('第一次失敗', (e as Error).message) });
setTimeout(() => cached$.subscribe((c) => console.log('第二次成功', c.length, '筆')), 1000);
```

```text
HTTP 第 1 次                    // t=0
第一次失敗 503                  // t=0（throwError 同步失敗，快取被重置）
HTTP 第 2 次                    // t=1000：新訂閱者重新訂閱 fakeFlaky$
第二次成功 3 筆                 // t=1300
```

好處是暫時性的 503 不會「毒化」整個快取；代價是**每個晚到的訂閱者都可能再觸發一次失敗請求**。在 Angular 裡，如果 `categories$` 失敗，畫面端要自己處理（`toSignal` 的錯誤處理見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 的三態寫法，以及 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}），並且在使用者點「重試」時重新訂閱或呼叫 `refresh()`。

若你希望「失敗也變成資料、不要讓訂閱者進 error 通道」，在 `shareReplay` **之前**把錯誤轉成值：

```ts category.service.catch.ts
// category.service.catch.ts（節錄）—— 錯誤轉成空陣列再快取（取捨：空陣列會被快住）
import { catchError, of, shareReplay } from 'rxjs';

readonly categories$ = this.http.get<Category[]>(`${this.base}/categories`).pipe(
  catchError(() => of([] as Category[])),
  shareReplay({ bufferSize: 1, refCount: false }),
);
```

這時空陣列會被快取，之後不會自動重試——要重試仍得靠 `refresh()`。兩種策略都合理，選之前先問：「暫時失敗時，你要顯示空清單還是錯誤畫面？」

## 有參數的請求：Map 各自快取

`listByWarehouse(warehouseId)` 這種依參數回傳不同結果的方法，不能共用一個欄位快取，否則不同倉庫會互相覆蓋。正確做法是「每個參數一把鎖」：

```ts src/app/category.service.by-warehouse.ts
// category.service.by-warehouse.ts —— 依倉庫各自 shareReplay
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable, shareReplay } from 'rxjs';
import { API_BASE_URL } from './api-base-url';
import type { Category } from './category.model';

@Injectable({ providedIn: 'root' })
export class CategoryByWarehouseService {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);
  private readonly cache = new Map<string, Observable<Category[]>>();

  listByWarehouse(warehouseId: string): Observable<Category[]> {
    const hit = this.cache.get(warehouseId);
    if (hit) return hit;

    const fresh$ = this.http
      .get<Category[]>(`${this.base}/warehouses/${warehouseId}/categories`)
      .pipe(shareReplay({ bufferSize: 1, refCount: false }));
    this.cache.set(warehouseId, fresh$);
    return fresh$;
  }

  invalidate(warehouseId?: string): void {
    if (warehouseId) this.cache.delete(warehouseId);
    else this.cache.clear();
  }
}
```

**解析**

- 同一個 `warehouseId` 多次呼叫，回傳的是**同一條** Observable，所以 `shareReplay` 生效。
- 不同 `warehouseId` 各有快取，不會互相覆蓋。
- 失效要顯式：登出、切換租戶、後台改了某個倉庫的分類時呼叫 `invalidate`。
- Map 會一直長大；若倉庫極多且很少重訪，可改成 LRU，或登出時 `clear()`。

{% note danger %}
**不要把 warehouseId 拼進「單一欄位」再靠 switchMap 假裝快取**
`warehouseId$.pipe(switchMap(id => http.get(...)), shareReplay(1))` 只快取「最後一個倉庫」的結果。切到倉庫 B 再切回 A，A 會重新請求——若這是你要的「只記最新」，可以；若要「每個倉庫記一份」，必須用 Map。
{% endnote %}

## 跟登入者有關的資料

單例 service 的快取活到整個應用結束。分類是全站共用，沒事；「我的最愛分類」「我的權限樹」會踩雷：

```ts favorite-categories.wrong.ts
// favorite-categories.wrong.ts —— 錯：使用者 A 的快取被使用者 B 看到
readonly favorites$ = this.http
  .get<Category[]>(`${this.base}/me/favorite-categories`)
  .pipe(shareReplay({ bufferSize: 1, refCount: false }));
```

使用者 A 登出、使用者 B 登入，若 service 實例沒重建，B 會先看到 A 的最愛。修法任選其一：

- 登出時呼叫 `invalidate()`／重建觸發器（前面的 `reload$` 模式）。
- 乾脆不快取，每次進入頁面重新請求。
- 把 service 的提供層級綁在「已登入」的路由 injector，離開登入區就銷毀（見 {% post_link angular-22-di Angular 22.2.7 依賴注入 %} 的作用域討論）。

## 不該快取的情況

`shareReplay` 很好用，但也很容易用過頭。以下情況不要用：

- **會變的資料。** 訂單列表、庫存，使用者在另一個分頁下單後這邊就過期了。快取的前提是「過期了也無所謂，或有明確的失效時機」。
- **跟登入者有關的資料。** 見上一節。
- **有參數卻只用一個欄位。** 見 Map 作法。
- **你其實只要「同時共用」。** 只想避免兩個 `async` pipe 各送一次，用 `toSignal` 或 `share()` 更小、更不容易留下過期資料。
- **來源不會完成且忘記 refCount。** 會洩漏計時器或 socket。

{% note danger %}
**快取放在方法裡，是這個主題最常見的錯**
症狀是 Network 面板看起來「沒有生效」：明明加了 `shareReplay`，請求次數照舊。判斷方式很簡單：把 `pipe(shareReplay(…))` 那一行搬到 class 欄位，請求次數就會降下來。如果 service 本身沒被 root 共用（例如放在元件的 `providers`），欄位版也會失效，要同時檢查 `providedIn`。
{% endnote %}

# 多播機制深挖：重播、重置與記憶體

`share`／`shareReplay` 內部的 Subject 什麼時候被丟掉、重播緩衝區佔多少記憶體、以及 `connectable` 什麼時候才值得用。讀完前面實務章節後，這章用來把「為什麼會這樣」補齊。

## 內部 Subject 的一生

用時間軸把一次 `shareReplay({ bufferSize: 1, refCount: false })` 的生命週期攤開：

```text
t=0    第一個訂閱者進來
       → 建立 ReplaySubject(1)
       → 訂閱 cold 來源（送出 GET）
t=50   第二個訂閱者進來
       → 只訂閱同一個 ReplaySubject，不碰來源
t=300  來源 next(分類) + complete
       → ReplaySubject 記住分類
       → 兩個訂閱者都收到；來源已結束
t=500  兩個訂閱者都退訂
       → refCount:false → 不重置、不丟 ReplaySubject
t=800  第三個訂閱者進來
       → 立刻重播緩衝區裡的分類，然後收到 complete
       → 沒有新的 GET
```

若改成 `share()`（預設全部 reset 為 true）：

```text
t=0    第一個訂閱者 → 建立 Subject → 訂閱來源
t=300  來源 complete → 重置（丟掉 Subject）
t=800  第三個訂閱者 → 重新建立 Subject → 再送一次 GET
```

**解析**

- `shareReplay` 能「完成後還給晚到者」靠的是：內部用 `ReplaySubject`，且 `resetOnComplete: false`。
- `share` 完成後重置，是因為內部預設 `Subject` 在 complete 後無法再重播任何值；與其留一個已死的 Subject，不如下次重來。
- `refCount: false` 在來源**已完成**時幾乎不佔用額外網路資源，只是把最後一個值留在記憶體；在來源**未完成**時才會變成「沒人聽還在跑」。

## 緩衝區與記憶體

`ReplaySubject`／`shareReplay` 的 `bufferSize` 決定記住幾個值。分類清單通常 `1` 就夠；若你拿去快取「最近 100 次庫存快照」卻不設上限，記憶體會線性長大：

```ts memory-trap.ts
// memory-trap.ts —— 錯：無限緩衝快取高頻資料
import { interval, shareReplay } from 'rxjs';

// 每秒一個數字，全部記住 → 跑一天就八萬多筆
const bad$ = interval(1000).pipe(shareReplay()); // bufferSize 預設無限
```

```ts memory-ok.ts
// memory-ok.ts —— 對：只留最新，或明確限制
import { interval, shareReplay } from 'rxjs';

const latest$ = interval(1000).pipe(shareReplay({ bufferSize: 1, refCount: true }));
const lastFive$ = interval(1000).pipe(shareReplay({ bufferSize: 5, refCount: true }));
```

規則很短：

- 快取「目前結果」→ `bufferSize: 1`。
- 快取「一小段歷史給 UI 回放」→ 明確的小數目（例如 20）。
- 高頻、無界的來源 → 不要用無界 `shareReplay()`，改 `share({ resetOnRefCountZero: true })` 或不快取。

## 錯：在 pipe 中間插入有狀態的運算子再 share

有人會把 `scan`、自己寫的快取 Map 放在 `shareReplay` 前面，以為「狀態會被共用」。共用的是**訂閱**，不是你對運算子狀態的直覺：

```ts scan-share.ts
// scan-share.ts —— 先看：share 之後，scan 的累加器只有一份
import { of, scan, share } from 'rxjs';

const shared$ = of(1, 2, 3).pipe(
  scan((acc, n) => acc + n, 0),
  share(),
);
shared$.subscribe((v) => console.log('A', v));
shared$.subscribe((v) => console.log('B', v));
```

```text
A 1
A 3
A 6
B 1
B 3
B 6
```

等等——B 也從 1 開始？因為 `of` 是同步 cold，且 `share` 在同步完整跑完後已重置；B 訂閱時是新的一輪。改成非同步再看「真的共用累加器」：

```ts scan-share-async.ts
// scan-share-async.ts —— 飛行中共用時，scan 只有一份狀態
import { interval, map, scan, share, take } from 'rxjs';

const shared$ = interval(100).pipe(
  take(3),
  map((n) => n + 1),
  scan((acc, n) => acc + n, 0),
  share(),
);
shared$.subscribe((v) => console.log('A', v));
setTimeout(() => shared$.subscribe((v) => console.log('B', v)), 50);
```

```text
A 1
A 3
B 3
A 6
B 6
```

B 從中途加入，接到的是同一份 `scan` 往下推的值，不會自己再從 0 累加。這對「多播」是對的；若你誤以為每個訂閱者該有獨立累加器，那就**不該** `share`。

## connectable：手動決定何時訂閱來源

極少數場景你需要「先讓大家都訂閱好看戲，再一聲令下開始請求」——例如儀表板要等三個面板都掛好，才打一支很貴的彙總 API。RxJS 7 的寫法是 `connectable`：

```ts connectable-dashboard.ts
// connectable-dashboard.ts —— 手動 connect 才訂閱來源
import { connectable, interval, take } from 'rxjs';
import { fakeCategories$ } from './fake-http';

const connected$ = connectable(fakeCategories$);

connected$.subscribe((c) => console.log('面板甲', c.length));
connected$.subscribe((c) => console.log('面板乙', c.length));
// 此時還沒有 HTTP

connected$.connect(); // 現在才訂閱來源 → HTTP 第 1 次
```

OrderDesk 的分類清單**不需要**這套：第一個畫面出現就請求是對的。看到舊碼的 `publish().connect()` 時，知道它對應這裡即可。日常快取繼續用 `share`／`shareReplay`。

## 測試時怎麼觀察「只請求一次」

不開瀏覽器也能驗。重點是把「計數」放在來源那一側（如 `fake-http.ts` 的 `stats.hits`），而不是數訂閱者人數：

```ts category.service.spec.ts
// category.service.spec.ts（節錄）—— 概念：兩個訂閱者，hits 仍為 1
import { firstValueFrom } from 'rxjs';
import { fakeCategories$, resetFakeHttp, stats } from './fake-http';
import { shareReplay } from 'rxjs';

resetFakeHttp();
const categories$ = fakeCategories$.pipe(shareReplay({ bufferSize: 1, refCount: false }));

await Promise.all([firstValueFrom(categories$), firstValueFrom(categories$)]);
console.log(stats.hits); // 1
```

在 Angular 測試裡，用 `HttpTestingController` 期望 `GET /categories` 只 match 一次，道理相同：斷言打在 HTTP 層，不要只斷言「兩個元件都拿到資料」。

## 與上一章的銜接檢查清單

寫完 `CategoryService` 之後，用這五題自查：

- 快取是不是在**欄位**上，而不是 `list()` 方法裡？
- service 是不是確定的單例（`providedIn: 'root'` 或同等層級）？
- 來源會完成還是長駐？長駐有沒有 `refCount: true`？
- 需要刷新時，有沒有顯式的 `refresh()`／`invalidate()`，而不是幻想 `windowTime`？
- 跟登入者有關的資料，登出時有沒有清快取？

任何一題答「沒有」或「不確定」，快取行為就還不穩定。

## 把三個畫面的訂閱寫完整

最後用「對」的版本把開場三個畫面收斂一次，方便對照第一章的錯寫。`CategoryService` 使用可刷新的欄位版；三個元件都訂閱同一條 `categories$`：

```ts src/app/category.service.ts
// category.service.ts —— 最終版：欄位快取 + 手動刷新（與前章相同，集中於此）
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { BehaviorSubject, Observable, shareReplay, switchMap } from 'rxjs';
import { API_BASE_URL } from './api-base-url';

export interface Category {
  readonly id: string;
  name: string;
  sortOrder: number;
}

@Injectable({ providedIn: 'root' })
export class CategoryService {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);
  private readonly reload$ = new BehaviorSubject<void>(undefined);

  readonly categories$: Observable<Category[]> = this.reload$.pipe(
    switchMap(() => this.http.get<Category[]>(`${this.base}/categories`)),
    shareReplay({ bufferSize: 1, refCount: false }),
  );

  refresh(): void {
    this.reload$.next();
  }
}
```

```ts src/app/order-filter-bar.ts
// order-filter-bar.ts —— 篩選列
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { CategoryService } from './category.service';

@Component({
  selector: 'app-order-filter-bar',
  template: `
    <select aria-label="依分類篩選">
      @for (c of categories(); track c.id) {
        <option [value]="c.id">{{ c.name }}</option>
      }
    </select>
  `,
})
export class OrderFilterBar {
  protected readonly categories = toSignal(inject(CategoryService).categories$, {
    initialValue: [] as { id: string; name: string; sortOrder: number }[],
  });
}
```

```ts src/app/product-picker.ts
// product-picker.ts —— 下單頁商品選單（節錄）
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { CategoryService } from './category.service';

@Component({
  selector: 'app-product-picker',
  template: `
    <label>
      分類
      <select>
        @for (c of categories(); track c.id) {
          <option [value]="c.id">{{ c.name }}</option>
        }
      </select>
    </label>
  `,
})
export class ProductPicker {
  protected readonly categories = toSignal(inject(CategoryService).categories$, { initialValue: [] });
}
```

```ts src/app/category-badge.ts
// category-badge.ts —— 側欄徽章（節錄）
import { Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { CategoryService } from './category.service';

@Component({
  selector: 'app-category-badge',
  template: `<span aria-label="分類數">{{ count() }}</span>`,
})
export class CategoryBadge {
  private readonly categories = toSignal(inject(CategoryService).categories$, { initialValue: [] });
  protected readonly count = computed(() => this.categories().length);
}
```

**解析**

- 三個 `toSignal` 是三次訂閱，但打到的是同一條已 `shareReplay` 的 pipe，所以 HTTP 仍只有一次。
- 側欄用 `computed` 從同一個 signal 派生筆數，沒有再打 API。
- 後台呼叫 `refresh()` 後，三個畫面的 signal 會一起更新——因為它們訂閱的是同一條還活著的多播串流。
- 若改用 `async` pipe，記得同一模板內不要寫兩次 `| async` 卻忘記共用；有 `shareReplay` 時兩次也只打一次 HTTP，但更乾淨的作法仍是 `@if (categories$ | async; as categories)` 取別名，或直接 `toSignal`。

到這裡，開場的「三筆 GET」已經從機制到程式都關起來了。下一章把選型收成可查的清單。

# 怎麼選：Subject、share、shareReplay 與 signal

遇到「多個地方要用同一份資料」時，選哪一個工具，以及不要期待什麼。

## 決策流程

{% mermaid graph TD %}
Q1{"是事件還是狀態／資料？"} -->|"事件<br/>（通知、推播）"| S["私有 Subject<br/>+ asObservable"]
Q1 -->|"狀態／資料"| Q2{"需要時間運算子<br/>或本來就是 Observable？"}
Q2 -->|"否，同步 UI 狀態"| SIG["signal()"]
Q2 -->|"是"| Q3{"多個訂閱者要共用<br/>同一次執行？"}
Q3 -->|"否"| RAW["保持 cold<br/>各自訂閱"]
Q3 -->|"是"| Q4{"晚到者也要拿到<br/>已完成的結果？"}
Q4 -->|"否"| SH["share()"]
Q4 -->|"是"| SR["欄位上的<br/>shareReplay"]
classDef pick fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class S,SIG,RAW,SH,SR pick
{% endmermaid %}

## 條件清單

- **同一份資料、請求只做一次、後來的人也要拿到**（分類、設定檔、功能旗標）→ service 欄位上的 `shareReplay({ bufferSize: 1, refCount: false })`，需要更新時用 `BehaviorSubject` 觸發器加 `switchMap`。
- **只想讓同時在線的訂閱者共用一次執行**（不要快取）→ `share()`。
- **要把「事件」分給多個訂閱者**（新訂單通知）→ 私有 `Subject` 加 `asObservable()`；晚到者要補看歷史才用 `ReplaySubject(n)`。
- **同步的「目前值」狀態**（篩選條件、選取的訂單）→ Angular 22 優先用 `signal()`；只有在這個狀態要進 RxJS 管線時才用 `BehaviorSubject` 或 `toObservable`。
- **在元件裡接 HTTP 結果給畫面** → `toSignal`，它本身只訂閱一次，不需要再 `share`。
- **依參數各自快取** → `Map<string, Observable<T>>`，不要單欄位硬塞。

## 錯／勉強／正確對照（回到開場）

同一份 OrderDesk 分類需求，三種寫法並排：

- **錯：** 每個畫面 `toSignal(service.list())` → 三筆 HTTP。
- **勉強：** service 內手動 `subscribe` 寫進 signal，自管 `loaded` 旗標 → 一次請求，但失去組合與乾淨刷新。
- **正確：** `categories$` 欄位加 `shareReplay`，可選 `reload$` 刷新；畫面用 `toSignal(categories$)` → 一次請求、可組合、可刷新。

## 不要期待的事

- `share()` **不是**快取；來源完成後，晚到者會重新請求。
- `shareReplay` **不會**自動過期；`windowTime` 不是 TTL。
- `shareReplay` **不會**自動隨使用者登出清除；你要自己讓它失效。
- `BehaviorSubject` **不是**所有狀態的預設；它有 `complete`／`error` 的終結問題，signal 沒有。
- `asObservable()` **不是**執行期封印；它主要靠 TypeScript 拿掉 `next`，惡意 `as any` 仍可繞過——規範靠 code review，不靠執行期魔法。

快取放好之後，下一個問題是「畫面怎麼接」：什麼時候保留 Observable、什麼時候 `toSignal`、元件銷毀時怎麼退訂，見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}，它會用本篇的 `CategoryService.categories$` 接上篩選列，並銜接 {% post_link angular-22-signals Angular 22.2.7 響應式狀態 %} 與後續的 {% post_link ngrx-22-why-signal-store NgRx SignalStore %} 系列。

## 和系列其他篇的分工（再對一次）

讀完本篇之後，你手上有的是「怎麼讓一次工作分給多人、怎麼記住結果」。還沒講完的是：

- **運算子怎麼串：** `map`／`filter`／`catchError` 的位置，見 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}。
- **高階映射怎麼選：** `switchMap`／`mergeMap`／`concatMap`／`exhaustMap`，見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。本篇的 `refresh()` 只用到 `switchMap` 的「換新就取消舊」這一句。
- **組合與時間：** `combineLatest`、`debounceTime`，見 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}。
- **Angular 邊界：** `async` pipe、`takeUntilDestroyed`、`toSignal`／`toObservable`，見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。
- **HTTP 與攔截器本身：** 見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}；本篇假設你已經知道 cold Observable 與退訂即取消。

這樣切題是為了讓每一篇都能把一個決策講完，而不是把「多播＋所有運算子＋Angular 互通」塞進同一篇摘要。

# 版本與官方文件

以下收官方入口，方便日後回查 RxJS 7.8.2 的多播 API。

RxJS 是純 JavaScript 函式庫，沒有 caniuse 資料；瀏覽器門檻看的是你的建置目標與 Angular 22 的官方支援清單，不是 RxJS 本身。本篇用到的 `share`、`shareReplay`、`Subject`、`BehaviorSubject`、`ReplaySubject`、`AsyncSubject` 在 7.x 都是穩定 API；`publish`／`multicast`／`refCount` 等舊運算子已棄用，以官方標示為準。Angular 端建議搭配 22.2.7；`toSignal` 等互通 API 見下一篇。

若你在 7.8.2 以外的小版本看到行為差異，以該版 changelog 與原始碼為準，並把差異記回這篇的「不要期待」清單。

實務上最常回頭查的三件事是：快取為什麼沒生效（方法版 vs 欄位版）、晚到者為什麼又打了一次 HTTP（用了 `share` 而不是 `shareReplay`）、以及長來源退訂後為什麼還在跑（`refCount` 仍是 `false`）。把這三個症狀對回前面的章節，通常就能定位，不必整篇重讀。若還要第四個：登出後仍看到上一個人的資料——那是「跟登入者有關卻當全站快取」的問題，記得在登出路徑呼叫 `invalidate()` 或重建觸發器。把這四個症狀當成多播篇的「急救卡」，比整篇重讀更快。

{% blockquote RxJS https://rxjs.dev/guide/subject %}
Subject 的定義、多播行為與四種 Subject 的差別。
{% endblockquote %}

{% blockquote RxJS https://rxjs.dev/api/index/function/share %}
`share` 的設定物件（connector、resetOnError、resetOnComplete、resetOnRefCountZero）。
{% endblockquote %}

{% blockquote RxJS https://rxjs.dev/api/index/function/shareReplay %}
`shareReplay` 的 bufferSize、windowTime、refCount 與使用警告。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/http %}
`HttpClient` 回傳 cold Observable；退訂即取消請求。
{% endblockquote %}

# 專有名詞中英對照

## 冷 Observable 與重複請求

- 冷（cold）：producer 在訂閱時才建立，每個訂閱者各自觸發一次執行，例如 `HttpClient.get()`。
- 熱（hot）：producer 在訂閱之前就存在，所有訂閱者看到同一份推送，晚到者錯過已推送的值。
- 生產者（producer）：Observable 背後實際產生值的來源，如請求、計時器、事件。
- 多播（multicast）：讓一次來源執行同時分給多個訂閱者。
- 訂閱者（subscriber）：訂閱 Observable、接收值的一方。
- 延遲建立（defer）：每次訂閱才執行工廠函式、回傳新 Observable 的 Creation 函式。

## Subject 家族

- 主體（Subject）：同時是 Observable 與 Observer 的物件，可用 `next` 推值並轉播給所有訂閱者。
- 觀察者（Observer）：提供 `next`、`error`、`complete` 的接收方。
- 行為主體（BehaviorSubject）：必須有初始值、新訂閱者立刻拿到目前值的 Subject。
- 重播主體（ReplaySubject）：記住最近 n 個值並重播給晚到者的 Subject。
- 非同步主體（AsyncSubject）：只在完成時發出最後一個值的 Subject。
- 緩衝區大小（bufferSize）：`ReplaySubject` 保留的值數量。
- 時間窗（windowTime）：`ReplaySubject` 只重播最近若干毫秒內的值。
- 唯讀化（asObservable）：把 Subject 轉成沒有 `next` 的 Observable，用於對外暴露。

## share 與 shareReplay

- 共享（share）：把一次來源訂閱分給多個訂閱者的運算子，預設完成後重置。
- 共享並重播（shareReplay）：`share` 加上 `ReplaySubject`，記住最新值給晚到者。
- 連接器（connector）：`share` 內部用來多播的 Subject 工廠。
- 重置（reset）：丟棄已終結的內部 Subject，讓下一個訂閱者重新訂閱來源。
- 引用計數（refCount）：所有訂閱者退訂時是否取消對來源的訂閱。
- 飛行中（in-flight）：已送出但尚未完成的請求或來源執行。
- 高階映射（higher-order mapping）：把外層每個值轉成內層 Observable 的運算子，如 `switchMap`。
- 快取失效（cache invalidation）：決定快取何時過期或被重新取得的機制。
- 可連接（connectable）：手動決定何時訂閱來源的多播變體（`connectable`／`connect`）。
- 累加（scan）：在串流上維護累加狀態的運算子；與 `share` 併用時累加器只有一份。

## 怎麼選

- 信號（signal）：Angular 的同步響應式狀態，永遠有目前值。
- 互通（interop）：signal 與 Observable 之間的轉換，見 `@angular/core/rxjs-interop`。
- 參數化快取（keyed cache）：以參數為鍵、各自保留一條 `shareReplay` 管線的快取策略。
