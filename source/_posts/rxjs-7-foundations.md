---
title: 'RxJS 7.8.2 基礎：Observable、Subscription、cold／hot 與 Creation'
categories:
  - 前端
  - Angular
tag:
  - RxJS
  - Angular
date: 2027-02-17 12:00:00
updated: 2027-02-17 12:00:00
---

![](assets/images/banner/angular.png)

本篇是 RxJS 7.8.2 系列的起點：先把「流是什麼、怎麼開始、怎麼結束、誰在什麼時候執行」講清楚，後面的運算子與高階映射才有地基。

承接 Angular 22 系列的 OrderDesk：{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 裡只把 Observable 當成「會在未來送來一個值的東西」，這篇才真正打開它。閱讀順序：手寫計時器、事件、Promise 混在一起的痛點 → Observable 與 Observer 的合約 → Subscription 與退訂（teardown）→ cold 與 hot → Creation 函式 → Subject 家族導讀 → 怎麼選 → 名詞。

<!-- more -->

本篇鎖定 RxJS 7.8.2（不是 RxJS 8、9 的 API），Angular 以 22.2.7 為情境，但大部分範例是純 TypeScript；退訂與 Subject 兩處會碰到 `takeUntilDestroyed`、signal。運算子（`map`、`filter`、`catchError`）在下一篇 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}；`switchMap` 等攤平在 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}；多播與分類快取的完整落點在 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}；Angular 邊界收尾見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名 `.ts` 檔，在裝了 `rxjs@7.8.2` 的專案（或 Angular 22.2.7 專案）裡跑。文中的「預期輸出」依 RxJS 7.x 行為合約標註；涉及時間的以秒為單位，實際毫秒會有誤差，但相對順序不變。想自己確認，用瀏覽器 Console 或 `ts-node`／`tsx` 看輸出順序即可。
{% endnote %}

# 為什麼需要 Observable

OrderDesk 客服看板同時要處理計時輪詢、按鈕點擊、API 回應三種「未來才會發生的事」，現有寫法的問題在哪，以及 Observable 把什麼統一了。

## 看板需求與手寫版本

OrderDesk 是電商後台：訂單有狀態 `draft`／`placed`／`shipped`／`cancelled`，客服看板要顯示「待處理訂單數」。需求有三條：頁面載入先查一次；之後每 5 秒自動更新；客服也可以按「立即更新」。領域模型沿用 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 的 `order-model.ts`（`Order`、`OrderItem`、`OrderStatus`），本篇不重貼整份。

第一版最直覺的寫法，是把三種瀏覽器原生機制各自接起來：

```ts order-board.wrong.ts
// order-board.wrong.ts —— 錯：三種來源、三種取消方式，沒有一個被保存
import { ChangeDetectionStrategy, Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-order-board-wrong',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" id="refresh">立即更新</button>
    <p>待處理{{ pending }}筆</p>
  `,
})
export class OrderBoardWrong implements OnInit {
  pending = 0;

  ngOnInit() {
    const load = () =>
      fetch('/api/orders?status=placed')
        .then((res) => res.json())
        .then((orders: unknown[]) => {
          this.pending = orders.length;
        });

    load(); // 來源 1：Promise，載入時一次
    setInterval(load, 5000); // 來源 2：計時器，id 沒存，離開頁面也停不掉
    document.getElementById('refresh')!.addEventListener('click', load); // 來源 3：事件，沒移除，還用全域查按鈕
  }
}
```

這份程式碼上線後會痛的點：

- **三種取消方式各不相同。** 計時器要 `clearInterval`、事件要 `removeEventListener`、請求要 `AbortController`，三樣都沒存、也沒人清。客服切到別的頁面，計時器仍然每 5 秒打一次 API；切回來再建一份元件，變成每 5 秒打兩次。
- **沒有統一的「完成」概念。** Promise 只會有一個值就結束，計時器永遠不結束，事件也不結束；呼叫端沒辦法用同一套語言問「這件事還在進行嗎」。
- **回應順序不保證。** 客服連按兩次「立即更新」，第一次的回應晚到，畫面會被舊資料蓋回去（這個問題要靠 `switchMap`，見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}）。
- **Angular 22 預設 zoneless。** 計時器與 `addEventListener` 都不是 Angular 管理的事件，普通欄位 `pending = …` 改了，畫面不會自動刷新；要改成 signal。

## 勉強修：各自存起來、各自清

有人會說「那就把 id 存起來啊」。勉強版大概長這樣：

```ts order-board.partial.ts
// order-board.partial.ts —— 勉強：能清，但三種清理路徑仍各寫一套
import { Component, OnDestroy, OnInit, signal } from '@angular/core';

@Component({
  selector: 'app-order-board-partial',
  template: `
    <button type="button" #refreshBtn>立即更新</button>
    <p>待處理{{ pending() }}筆</p>
  `,
})
export class OrderBoardPartial implements OnInit, OnDestroy {
  protected readonly pending = signal(0);
  private timerId: ReturnType<typeof setInterval> | null = null;
  private abort: AbortController | null = null;
  private onClick: (() => void) | null = null;
  private refreshBtn: HTMLButtonElement | null = null;

  ngOnInit() {
    const load = () => {
      this.abort?.abort();
      this.abort = new AbortController();
      fetch('/api/orders?status=placed', { signal: this.abort.signal })
        .then((res) => res.json())
        .then((orders: unknown[]) => this.pending.set(orders.length))
        .catch((err: unknown) => {
          if (err instanceof DOMException && err.name === 'AbortError') return;
          console.error(err);
        });
    };

    load();
    this.timerId = setInterval(load, 5000);
    // 真實專案會用 ViewChild；這裡示意「還要記得拿 DOM 參考」
    this.refreshBtn = document.querySelector('button');
    this.onClick = () => load();
    this.refreshBtn?.addEventListener('click', this.onClick);
  }

  ngOnDestroy() {
    if (this.timerId !== null) clearInterval(this.timerId);
    this.abort?.abort();
    if (this.refreshBtn && this.onClick) {
      this.refreshBtn.removeEventListener('click', this.onClick);
    }
  }
}
```

勉強版修好了洩漏，卻換來另一層痛：

- **清理路徑有三條，漏一條就再漏一次。** 新人加第四個來源（例如 `visibilitychange` 暫停輪詢）時，又要再記一組存取與清理。
- **合併來源要手寫。** 「計時器或按鈕任一觸發就 load」只能把 `load` 塞進兩個地方；之後若要加「分頁切回前景再查一次」，又是第三個呼叫點。
- **測試難。** 要測「離開頁面後不再打 API」，必須真的跑計時器與 DOM，Mock 三套原生 API。

## Observable 把什麼統一了

Observable 是「**可以被訂閱（subscribe）、會在一段時間內推送（push）零到多個值的來源**」。計時器、事件、Promise、WebSocket、HTTP 回應，都能包成 Observable，之後只剩一套介面：用 `subscribe` 開始接收、用 `unsubscribe` 停止、用同樣的運算子轉換。同一個看板的目標形狀長這樣：

```ts order-board.sketch.ts
// order-board.sketch.ts（節錄）—— 目標形狀：三個來源合成一個，一種退訂
import { fromEvent, merge, timer } from 'rxjs';

const refresh$ = fromEvent(button, 'click'); // 事件 → Observable
const poll$ = timer(0, 5000); // 計時器 → Observable：立刻一次，之後每 5 秒
const sub = merge(poll$, refresh$).subscribe(() => load()); // 兩個來源合併，訂閱一次

sub.unsubscribe(); // 一次停掉計時器與事件監聽
```

這段只是預告形狀：`load()` 的競態還沒處理，高階映射篇才補；`merge` 的細節在 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}。要記得的是：**來源的種類不重要，重要的是它們都服從同一份合約，能被同一種方式取消。**

{% mermaid graph LR %}
A["setInterval<br/>clearInterval"] --> X["Observable<br/>subscribe / unsubscribe"]
B["addEventListener<br/>removeEventListener"] --> X
C["Promise<br/>then"] --> X
D["WebSocket<br/>close"] --> X
X --> Y["next / error / complete<br/>一套合約"]
classDef old fill:#ffe9d6,stroke:#e65100,color:#bf360c
classDef rx fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class A,B,C,D old
class X,Y rx
{% endmermaid %}

橘色是各自為政的原生機制，綠色是統一後的介面。

## 跟 Promise、async／await、事件怎麼選

這裡先畫邊界，細節後面章節展開：

- 只要一個最終值、呼叫端用 `await` 較自然 → Promise／`async` 函式；若來源已是 Observable，用 `firstValueFrom`／`lastValueFrom` 轉（見 Creation 章）。
- **零到多個值、可能無限、要能中途取消** → Observable。
- **只要目前狀態、同步可讀、給模板用** → Angular signal（見 {% post_link angular-22-signals Angular 22.2.7 Signals %}），不要硬包成永遠活著的 Observable。
- **DOM 事件本身** → 可以繼續用原生；一旦要和計時器、HTTP 合成一條流，就包成 `fromEvent`。

{% note info %}
**本篇不處理什麼**
不會教 `map`／`filter`／`catchError`（運算子篇）、不會教 `switchMap`（高階映射篇）、不會把 `shareReplay` 放到 service 欄位做分類快取（多播篇）。看板 sketch 裡的 `merge` 只當「形狀預告」。
{% endnote %}

# Observable 與 Observer

一個 Observable 到底是什麼東西，它和訂閱它的人之間有哪些規則，這些規則會怎麼影響你寫出來的程式。

## 自己寫一個 Observable

先不用任何 Creation 函式，直接 `new Observable`，才看得到最底層在做什麼。下面是一個「依序推送訂單編號」的 Observable：

```ts order-ids.ts
// order-ids.ts —— 最小的 Observable
import { Observable } from 'rxjs';

const orderIds$ = new Observable<string>((subscriber) => {
  console.log('Observable 函式開始執行');
  subscriber.next('ORD-1001');
  subscriber.next('ORD-1002');
  subscriber.complete();
});

console.log('訂閱之前');
orderIds$.subscribe({
  next: (id) => console.log('收到', id),
  complete: () => console.log('完成'),
});
console.log('訂閱之後');
```

預期的 Console 輸出：

```text
訂閱之前
Observable 函式開始執行
收到 ORD-1001
收到 ORD-1002
完成
訂閱之後
```

這段輸出有三個重點：

- **建立 Observable 不會執行任何事。** 「Observable 函式開始執行」出現在 `subscribe` 之後，不是 `new Observable` 的當下。傳給 `new Observable` 的函式是「訂閱時才跑的說明書」。
- **這裡是同步的。** 「完成」比「訂閱之後」先印出來。Observable 不等於非同步；來源如果是同步推送，訂閱者就在 `subscribe()` 這一行裡面同步收完所有值。很多人以為 RxJS 一定非同步，這是第一個誤會。
- **參數 subscriber 是推送的出口。** 你在函式裡呼叫 `subscriber.next(v)`，值就會送到訂閱者的 `next` 處理函式。

## Observer 的寫法：物件與單函式

`subscribe` 接受一個 Observer 物件（含 `next`、`error`、`complete` 三個可選處理函式）。只關心值時可以直接傳一個函式 `subscribe((id) => …)`；但「把 `next`、`error`、`complete` 分成三個位置參數」的寫法在 7.x 已標為棄用，請一律用物件形式。

```ts subscribe-forms.ts
// subscribe-forms.ts —— 7.8.2 建議的兩種寫法
import { of } from 'rxjs';

// 只關心值：單函式（內部會包成只有 next 的 Observer）
of('ORD-1001').subscribe((id) => console.log(id));

// 要處理錯誤或完成：一定用物件
of('ORD-1001').subscribe({
  next: (id) => console.log('next', id),
  error: (e) => console.error('error', e),
  complete: () => console.log('complete'),
});

// 棄用：位置參數（7.x 仍能跑，但型別與文件都標 deprecated）
// of('ORD-1001').subscribe(nextFn, errorFn, completeFn);
```

{% note danger %}
**只有 next、沒有 error 的風險**
可能失敗的來源（HTTP、WebSocket、自己的 `throwError`）若只用單函式訂閱，錯誤會變成未處理錯誤丟到全域。HTTP、輪詢這類來源，請一律寫物件形式並處理 `error`，或在串流裡用 `catchError`（見運算子篇）。
{% endnote %}

## 合約：next、error、complete

Observable 與訂閱者之間有一份嚴格的合約（官方文件稱 Observable Contract）：

- 可以推送零到無限多個 `next`。
- 最後最多推送**一個**終止通知：要嘛 `error`，要嘛 `complete`，兩者互斥。
- 終止之後，不會再有任何通知；多餘的 `next`、`error`、`complete` 會被忽略。

{% mermaid graph LR %}
A["subscribe"] --> B["next × 0..N"]
B --> C["complete<br/>正常結束"]
B --> D["error<br/>異常結束"]
C --> E["teardown<br/>清理資源"]
D --> E
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef bad fill:#ffe0e0,stroke:#c62828,color:#b71c1c
class C ok
class D bad
{% endmermaid %}

用兩個 Observable 驗證「終止之後就沒了」：

```ts contract.ts
// contract.ts —— complete 與 error 互斥，終止後不再推送
import { Observable } from 'rxjs';

const observer = {
  next: (v: string) => console.log('next', v),
  error: (e: unknown) => console.log('error', (e as Error).message),
  complete: () => console.log('complete'),
};

new Observable<string>((s) => {
  s.next('ORD-1001');
  s.complete();
  s.next('ORD-1002'); // 已經 complete，被忽略
}).subscribe(observer);
// next ORD-1001 → complete

new Observable<string>((s) => {
  s.next('ORD-1001');
  s.error(new Error('API 掛了'));
  s.complete(); // 已經 error，被忽略
}).subscribe(observer);
// next ORD-1001 → error API 掛了（沒有 complete）
```

這份合約的實務意義是：**error 就是結束。** 一個 Observable 失敗之後不能「繼續推下一個值」，整條串流死了。要「失敗後換個備援繼續」或「重試一次」，都是在失敗**之前**的另一層處理，這是 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %} 的 `catchError`、`retry` 主題。

## 沒有 error 處理函式的下場

```ts unhandled.ts
// unhandled.ts —— 沒有 error 處理函式
import { throwError } from 'rxjs';

throwError(() => new Error('API 掛了')).subscribe({ next: (v) => console.log(v) });
console.log('這行仍然會執行');
```

`console.log('這行仍然會執行')` 會照常印出，隨後 Console 出現一則 `Uncaught Error: API 掛了`。RxJS 7 把沒人處理的錯誤丟到全域（用計時器非同步地 throw），所以它不會打斷 `subscribe` 之後的程式，卻會被全域錯誤監聽（例如 Angular 的 `ErrorHandler`、`window.onerror`）看到。**訂閱可能失敗的來源（HTTP、WebSocket），一定要寫 error 處理函式，或先在 pipe 裡把錯誤變成資料。**

## 懶惰：沒訂閱就不執行

Observable 預設是「**懶（lazy）**」的：沒有任何人訂閱，裡面的函式就不會執行，副作用（打 API、開計時器）也就不會發生。這與 Promise 相反：Promise 一建立，工作就已經開始。{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 說過的「呼叫 `list()` 時請求還沒送出」就是這個原因。

```ts lazy.ts
// lazy.ts —— 懶：只建立，不訂閱，什麼都不會發生
import { Observable } from 'rxjs';

const createOrder$ = new Observable<string>((s) => {
  console.log('POST /api/orders'); // 假裝這裡真的送出請求
  s.next('ORD-2001');
  s.complete();
});

console.log('建立完成'); // 只會看到這一行，POST 還沒發生
```

這個特性有一個容易誤用的後果：把「寫入」包成 Observable 之後，**忘了訂閱，下單就沒有送出**。寫入型的 Observable 通常在事件處理函式裡立刻 `subscribe`（見 HTTP 篇的 `OrderForm`），或交給高階映射篇的攤平運算子去訂閱。

## 同步推送與非同步推送並排

同一個合約下，來源可以同步也可以非同步。並排看一次，避免「RxJS＝非同步」的刻板印象：

```ts sync-vs-async.ts
// sync-vs-async.ts —— 同步與非同步都是合法的 Observable
import { Observable } from 'rxjs';

console.log('A 開始');
new Observable<string>((s) => {
  s.next('同步 ORD-1');
  s.complete();
}).subscribe((v) => console.log('A 收到', v));
console.log('A 結束');

console.log('B 開始');
new Observable<string>((s) => {
  setTimeout(() => {
    s.next('非同步 ORD-2');
    s.complete();
  }, 0);
}).subscribe((v) => console.log('B 收到', v));
console.log('B 結束');
```

預期輸出順序：

```text
A 開始
A 收到 同步 ORD-1
A 結束
B 開始
B 結束
B 收到 非同步 ORD-2
```

A 在 `subscribe` 裡就把值收完；B 的 `subscribe` 立刻返回，值之後才到。**合約不變，只有排程變了。**

## 兩個訂閱者：各自一份執行（預告 cold）

```ts two-subscribers.ts
// two-subscribers.ts —— 預設每個訂閱各跑一次建構函式
import { Observable } from 'rxjs';

let runs = 0;
const ids$ = new Observable<string>((s) => {
  runs++;
  console.log('執行第', runs, '次');
  s.next(`ORD-${runs}`);
  s.complete();
});

ids$.subscribe((v) => console.log('訂閱者甲', v));
ids$.subscribe((v) => console.log('訂閱者乙', v));
```

預期：印兩次「執行第 N 次」，甲拿到 `ORD-1`、乙拿到 `ORD-2`。這就是後面 Cold 章的核心：預設 Observable 是 cold，訂閱幾次就執行幾次。

## 易混點：Observable 不是 Promise 的陣列版

常見誤會與對照：

- **「Observable 一定非同步」** → 錯。同步推送完全合法。
- **「subscribe 會回傳值」** → 錯。`subscribe` 回傳的是 `Subscription`，值走 `next`。
- **「error 之後還能 next」** → 錯。終止後一律忽略。
- **「建立時就會打 API」** → 錯（對 cold）。沒訂閱就不執行；Promise 才是建立就執行。
- **「一個 Observable 只能有一個訂閱者」** → 錯。可以有很多，但預設各自獨立執行。

# Subscription 與退訂

`subscribe()` 回傳的東西是什麼、清理（teardown）什麼時候會發生，以及忘了退訂在 OrderDesk 會造成什麼具體問題。

## unsubscribe 與 teardown

`subscribe()` 回傳 `Subscription`，用它的 `unsubscribe()` 告訴 Observable「我不要了」。Observable 可以在建構函式裡**回傳一個清理函式**（teardown），退訂時就會被呼叫，用來關計時器、移除監聽、中止請求：

```ts ticker.ts
// ticker.ts —— 帶 teardown 的 Observable
import { Observable } from 'rxjs';

const ticker$ = new Observable<number>((subscriber) => {
  console.log('開始計時');
  let n = 0;
  const id = setInterval(() => subscriber.next(n++), 1000);
  return () => {
    clearInterval(id);
    console.log('teardown：已清掉計時器');
  };
});

const sub = ticker$.subscribe((n) => console.log('tick', n));
setTimeout(() => sub.unsubscribe(), 3500);
```

預期輸出（括號為大約時間）：

```text
開始計時
tick 0   (1 秒)
tick 1   (2 秒)
tick 2   (3 秒)
teardown：已清掉計時器   (3.5 秒)
```

3.5 秒時 `unsubscribe()`，teardown 函式執行，計時器被清掉，之後不會再有 `tick 3`。**沒有 teardown 的 Observable，退訂只會讓訂閱者不再收到值，但來源（上面的計時器）仍會一直跑下去。** 所以自己寫 `new Observable` 時，凡是開了資源，就要在回傳的函式裡關掉。

teardown 也可以回傳另一個 `Subscription`，RxJS 會在清理時一併退訂它；實務上最常見的還是回傳函式。

## teardown 的三種觸發時機

teardown 的觸發時機不只是 `unsubscribe()`：

- `complete()` 之後會呼叫 teardown。
- `error()` 之後也會呼叫 teardown。
- 手動 `unsubscribe()` 會呼叫。

三種結束路徑都會清理，所以 `of`、`from(array)` 這類會自己 complete 的來源，通常不需要你退訂。用一個會立刻完成的來源對照：

```ts teardown-complete.ts
// teardown-complete.ts —— complete 也會跑 teardown
import { Observable } from 'rxjs';

new Observable<string>((s) => {
  s.next('ORD-1001');
  s.complete();
  return () => console.log('teardown 因 complete 觸發');
}).subscribe({
  next: (v) => console.log(v),
  complete: () => console.log('observer complete'),
});
```

預期：先 `ORD-1001`，再 `observer complete`，再 `teardown 因 complete 觸發`。錯誤路徑同理：`error` 通知送到 Observer 之後，teardown 會跑。

{% note info %}
**HTTP 的 teardown 就是中止請求**
HTTP 篇提過「退訂會中止進行中的請求」，原理就是 `HttpClient` 內部的 Observable 在 teardown 裡呼叫了 `AbortController.abort()`（Fetch 後端）或 XHR 的 `abort()`。下面 Creation 章「Promise 與 defer」會自己寫一個一樣的版本。
{% endnote %}

## 忘了退訂的後果

回到看板。把計時器改成 `interval`，但沒有退訂：

```ts order-board.leak.ts
// order-board.leak.ts —— 錯：訂閱沒有退訂，元件銷毀後仍在跑
import { Component, OnInit } from '@angular/core';
import { interval } from 'rxjs';

@Component({ selector: 'app-order-board-leak', template: `<p>看板</p>` })
export class OrderBoardLeak implements OnInit {
  ngOnInit() {
    interval(1000).subscribe(() => console.log('poll /api/orders')); // Subscription 被丟掉
  }
}
```

重現方式：路由到看板，Console 每秒印一行 `poll /api/orders`；導向別的路由，仍然每秒印一行——`interval` 的計時器和你的訂閱不會因為元件銷毀而消失；再導回看板，變成每秒印兩行。真實專案裡，這一行 `console.log` 是一個 HTTP 請求加上畫面更新，數量會隨著使用者來回切頁線性增加。這就是 Observable 的記憶體與效能洩漏（leak）。

## Angular 22：takeUntilDestroyed

Angular 22 的修法，是把「元件銷毀」也當成一個結束訊號，用 `takeUntilDestroyed()`（來自 `@angular/core/rxjs-interop`）：

```ts src/app/order-board.ts
// order-board.ts —— 對：元件銷毀時自動 complete
import { ChangeDetectionStrategy, Component, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { interval } from 'rxjs';

@Component({
  selector: 'app-order-board',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>已輪詢 {{ polls() }} 次</p>`,
})
export class OrderBoard {
  protected readonly polls = signal(0);

  constructor() {
    interval(5000)
      .pipe(takeUntilDestroyed()) // 沒傳參數：必須在注入環境（建構子、欄位初始化）呼叫
      .subscribe(() => this.polls.update((n) => n + 1));
  }
}
```

`takeUntilDestroyed()` 是一個運算子：元件銷毀時讓這條串流 `complete`，接著 teardown 照常清掉計時器。它不帶參數時會自己 `inject(DestroyRef)`，所以只能在注入環境裡呼叫；要在 `ngOnInit` 這類注入環境之外使用，要自己傳 `DestroyRef`：`takeUntilDestroyed(this.destroyRef)`。signal 與 `DestroyRef` 的來龍去脈見 {% post_link angular-22-signals Angular 22.2.7 Signals %}；RxJS 與 Angular 邊界的完整討論見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。

## 管理多個訂閱

訂閱不只一個時，有四種常用做法，優先順序由上到下：

- **不要手動訂閱。** 模板用 `async` pipe，或用 `toSignal()`，由 Angular 替你退訂（HTTP 篇的做法）。
- **用運算子讓串流自己結束。** `take(1)`／`first()` 在收到第一個值後 complete；`takeUntilDestroyed()` 在元件銷毀時 complete。
- **把訂閱收進一個 Subscription。** 非 Angular 環境，或要成組管理時用 `add`。
- **自己保存並在 ngOnDestroy 裡呼叫 unsubscribe。** Angular 22 已經很少需要。

第三種的寫法：

```ts subscription-bag.ts
// subscription-bag.ts —— 一個 Subscription 收多個訂閱
import { Subscription, interval, fromEvent } from 'rxjs';

const bag = new Subscription();
bag.add(interval(5000).subscribe(() => console.log('poll')));
bag.add(fromEvent(document, 'visibilitychange').subscribe(() => console.log('visibility')));

// 要停的時候一次全停
bag.unsubscribe();
console.log(bag.closed); // true
```

`Subscription.add()` 把子訂閱掛在父訂閱底下，父的 `unsubscribe()` 會連帶退訂所有子訂閱；已經退訂過的 `Subscription`，`closed` 為 `true`，再次呼叫 `unsubscribe()` 是安全的（不會重複清理）。

## closed、add 與移除

再補三個實務細節：

```ts subscription-details.ts
// subscription-details.ts —— closed 與 add／remove
import { Subscription, interval } from 'rxjs';

const bag = new Subscription();
const child = interval(1000).subscribe((n) => console.log('n', n));
bag.add(child);

console.log(bag.closed); // false
bag.remove(child); // 只從 bag 拿掉，不會自動 unsubscribe child
child.unsubscribe(); // 要自己停
bag.unsubscribe();
console.log(bag.closed); // true
bag.unsubscribe(); // 再呼叫仍安全
```

- `closed` 表示這份訂閱是否已結束（退訂或來源終止後都會變 `true`）。
- `add` 之後的 `remove` 只是解除父子關係，不會替你退訂子訂閱；拿掉之後要自己負責清理。
- **來源自己 complete／error 時**，對應的 `Subscription` 也會變成 `closed`，不一定要你手動 `unsubscribe`。

## 錯／勉強／正確：輪詢看板的退訂

並排三種寫法，方便回查：

```ts order-board.compare.ts
// order-board.compare.ts（節錄）—— 三種退訂策略對照

// 錯：Subscription 丟掉
interval(5000).subscribe(() => poll());

// 勉強：自己存、ngOnDestroy 清（能用，但 Angular 22 較囉嗦）
// this.sub = interval(5000).subscribe(...);
// ngOnDestroy() { this.sub.unsubscribe(); }

// 對：注入環境裡 takeUntilDestroyed
interval(5000).pipe(takeUntilDestroyed()).subscribe(() => poll());
```

條件式結論：

- 模板只顯示資料 → `async` pipe 或 `toSignal`，不要手動訂閱。
- 建構子／欄位初始化就要訂閱長壽命來源 → `takeUntilDestroyed()`。
- `ngOnInit` 才訂閱 → 注入 `DestroyRef` 再 `takeUntilDestroyed(this.destroyRef)`。
- 非 Angular 腳本 → `Subscription` 袋子，或確定來源會自己 complete。

# Cold 與 Hot

為什麼同一個 Observable 訂閱兩次，有時候會送兩次請求、有時候卻共用同一次；cold／hot 的差別在哪裡，以及怎麼把前者變成後者。多播落到 OrderDesk 分類快取的完整做法，見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}；本篇先把觀念與最小驗證寫清楚。

## Cold：每個訂閱各跑一次

**cold Observable**（冷的）的「生產者」是在訂閱時才建立的：每個訂閱者都觸發一次獨立的執行。`HttpClient.get()`、`of`、`interval`、`timer`、上面手寫的 `new Observable` 都是 cold。用 OrderDesk 的庫存查詢驗證：

```ts stock-cold.ts
// stock-cold.ts —— cold：兩個訂閱者，兩次查詢
import { defer, map, timer } from 'rxjs';

const stock$ = defer(() => {
  console.log('查詢庫存 API'); // 每次訂閱都會執行
  return timer(500).pipe(map(() => Math.floor(Math.random() * 50)));
});

stock$.subscribe((n) => console.log('A 看到庫存', n));
stock$.subscribe((n) => console.log('B 看到庫存', n));
```

預期輸出：「查詢庫存 API」**印兩次**（兩個訂閱各一次），0.5 秒後 A、B 各收到一個數字，兩個數字通常不同。這正是 HTTP 篇看到的現象：模板裡兩個 `async` pipe，Network 面板兩筆請求，標題與列表的數字還可能對不上。

## 解析：cold 為什麼是預設

RxJS 把 cold 當預設，是因為「每次訂閱＝一次獨立工作」最安全：

- 客服 A 打開訂單詳情、客服 B 打開另一張，兩邊的 `get(id)` 本來就不該共用。
- 重試（`retry`）的語意是「再訂閱一次＝再做一次」；若預設就多播，重試會變得很難推理。
- 洩漏邊界清楚：你退訂，你這一次執行就該停；不會因為別的訂閱者還在而拖住資源。

代價是：同一個畫面兩個訂閱者讀「同一份」資料時，會重複執行。那不是 cold 的 bug，而是你還沒決定要不要共用。

## Hot：生產者在外面

**hot Observable**（熱的）的生產者在訂閱之外就已經存在，訂閱者只是「接上一條已經在流動的水管」：先到先聽、晚到的錯過。最典型的 hot 來源是 `Subject`，也包括 DOM 事件、WebSocket 訊息。

```ts placed-hot.ts
// placed-hot.ts —— hot：晚訂閱的人會錯過之前的值
import { Subject } from 'rxjs';

const placed$ = new Subject<string>(); // 新訂單通知

placed$.next('ORD-1000'); // 沒人訂閱，這筆直接消失

const a = placed$.subscribe((id) => console.log('A 收到', id));
placed$.next('ORD-1001');

const b = placed$.subscribe((id) => console.log('B 收到', id));
placed$.next('ORD-1002');

a.unsubscribe();
placed$.next('ORD-1003');
```

預期輸出，逐行解析：

```text
A 收到 ORD-1001   （A 已訂閱；ORD-1000 在 A 訂閱前，永遠收不到）
A 收到 ORD-1002   （A、B 都收到同一筆，同一次 next）
B 收到 ORD-1002
B 收到 ORD-1003   （A 已退訂，只剩 B）
```

兩點差異：值只有**一個生產者**（`placed$.next` 的呼叫端），訂閱者之間共用；訂閱的時間決定你能看到什麼。

## fromEvent：行為像 hot，實作仍可能各掛一個監聽

DOM 事件也是這個性質：`fromEvent(document, 'click')` 每次訂閱雖然會各自呼叫一次 `addEventListener`，但「點擊」這件事本身不管有沒有人訂閱都會發生，訂閱前的點擊收不到，所以對訂閱者來說行為是 hot 的。

```ts from-event-hot.ts
// from-event-hot.ts —— 訂閱前的點擊收不到
import { fromEvent } from 'rxjs';

const clicks$ = fromEvent<MouseEvent>(document, 'click');

// 假設使用者在這之前已經點過三次——那三次永遠進不了這個串流
clicks$.subscribe((e) => console.log('點在', e.clientX, e.clientY));
```

{% note warning %}
**不要用「有沒有 addEventListener」判斷 cold／hot**
有人看到每次訂閱都 `addEventListener`，就說 `fromEvent` 是 cold。對「生產者是否因訂閱才存在」來說，點擊事件的生產者是使用者與 DOM，不是訂閱；晚到的訂閱者錯過先前事件。實務上把它當 hot 行為來推理比較不容易踩雷。若多個訂閱者造成重複監聽變成效能問題，再用 `share()` 合併成一次監聽（見下一節與多播篇）。
{% endnote %}

{% mermaid graph LR %}
C1["cold：訂閱者 A"] --> P1["生產者 #1<br/>GET /stock"]
C2["cold：訂閱者 B"] --> P2["生產者 #2<br/>GET /stock"]
H1["hot：訂閱者 A"] --- S["同一個生產者<br/>Subject／事件"]
H2["hot：訂閱者 B"] --- S
classDef bad fill:#ffe0e0,stroke:#c62828,color:#b71c1c
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class P1,P2 bad
class S ok
{% endmermaid %}

紅色是 cold：每個訂閱者各自啟動一個生產者；綠色是 hot：訂閱者共用同一個。

cold 與 hot 沒有誰比較好：重複執行是好事還是壞事，要看生產者是「每個人要各自一份的工作」（各自查自己的搜尋結果）還是「應該只做一次的工作」（查同一份庫存、同一個即時連線）。

## 用 share 與 shareReplay 共用一次執行

要把 cold 變成「像 hot 一樣共用」，最常用的是 `share()`：第一個訂閱者出現時才連上來源，之後的訂閱者共用同一次執行；全部訂閱者退訂後，才釋放來源。

```ts stock-share.ts
// stock-share.ts —— 接續 stock-cold.ts 的 stock$
import { share } from 'rxjs';

const shared$ = stock$.pipe(share());

shared$.subscribe((n) => console.log('A', n)); // 這一個觸發查詢
shared$.subscribe((n) => console.log('B', n)); // 共用同一次，不會再查
setTimeout(() => shared$.subscribe((n) => console.log('C', n)), 1000); // 1 秒後才來
```

預期輸出：「查詢庫存 API」先印一次，0.5 秒後 A、B 收到**同一個**數字；1 秒後 C 訂閱時，「查詢庫存 API」**又印一次**，C 拿到新數字。原因是來源（`timer(500)`）在 0.5 秒時已經 complete，預設的 `share()` 在來源完成後會重置，下一個訂閱者會重新連線。

如果希望晚來的 C 也直接拿到快取，就要 `shareReplay`：

```ts stock-replay.ts
// stock-replay.ts —— 快取最近 1 個值（接續 stock-cold.ts 的 stock$）
import { shareReplay } from 'rxjs';

const cached$ = stock$.pipe(shareReplay({ bufferSize: 1, refCount: true }));
```

`shareReplay` 會把最近 `bufferSize` 個值存起來，晚到的訂閱者立刻收到快取，而且來源完成後也不重新連線，所以 C 會立刻拿到和 A、B 一樣的數字，不會再查一次。這個「方便」有三個代價，也是為什麼它不是預設：

- **快取永遠不過期。** 套在 HTTP 上，這一份庫存會一直是第一次查到的值，直到有人想出重置的辦法。要不要失效、何時失效，是商業決策，不是 RxJS 替你決定的。
- **refCount 要自己選。** 不傳等於 `refCount: false`，所有訂閱者都退訂後，上游仍然不會被退訂；如果上游是 `interval` 這種永遠不結束的來源，就是洩漏。實務上建議顯式寫 `refCount: true`；代價是來源還沒完成、訂閱者就全部退訂時，快取會跟著釋放，之後的訂閱者會重新執行來源（來源已經 complete 的話，快取仍然保留）。
- **錯誤會讓它重置。** 來源 `error` 之後，下一個訂閱者會重新訂閱來源（等於自動重試一次的效果），而不是拿到錯誤的快取。

對照整理：

- **單純要共用一次、不要快取** → `share()`。
- **晚到的訂閱者也要拿到最近值** → `shareReplay({ bufferSize: 1, refCount: true })`。
- **共用狀態是長期存在的** → 在 Angular 22 多半該用 signal 或 service 裡的 `BehaviorSubject`（見 Subject 章），不要用一條永遠不會被退訂的 `shareReplay` 假裝狀態管理。
- **OrderDesk 分類清單放 service 欄位、失效與錯誤** → 完整做法見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}，不要只看本篇最小範例就上線。

{% note warning %}
**舊 API 提醒**
`publish()`、`multicast()`、`refCount()` 在 RxJS 7 已棄用，要多播請用 `share()`，需要手動決定何時連線時用 `connectable()` 或 `connect()` 運算子；`shareReplay` 以物件設定檔寫法為準，位置參數 `shareReplay(1, 1000, scheduler)` 的寫法已不建議使用。
{% endnote %}

## 易混點：multicast 詞彙

文件與舊文會混用幾個詞，對照如下（本篇之後統一用左邊的說法）：

- **cold／hot**：生產者是否因訂閱才建立、晚到者是否錯過。
- **單播（unicast）／多播（multicast）**：一次執行服務一個訂閱者，或服務多個。cold 預設是單播；`share` 之後變多播。
- **connectable**：可以「先組好、稍後才連上來源」的 Observable；OrderDesk 日常較少需要，多播篇會點到。

# Creation 函式

手寫 `new Observable` 太底層，RxJS 7 內建的 Creation 函式各自把什麼包成 Observable，以及哪幾個容易寫錯。

## 同步來源：of、from、range

`of(...values)` 把你給的值**逐一**推送；`from(source)` 把可迭代物件、Promise、另一個 Observable 展開。最常見的混淆是 `of` 與 `from` 對陣列的差別：

```ts creation-sync.ts
// creation-sync.ts —— of 與 from 對陣列的差別
import { from, of, range } from 'rxjs';

const skus = ['TEA-001', 'TEA-002'];

of(skus).subscribe((v) => console.log('of', v));
// of ['TEA-001', 'TEA-002']  ← 只推送 1 次，值是整個陣列

from(skus).subscribe((v) => console.log('from', v));
// from TEA-001
// from TEA-002               ← 推送 2 次，一個元素一次

range(1, 3).subscribe((v) => console.log('range', v));
// range 1 → range 2 → range 3   （起始值 1，共 3 個）
```

選擇的方式：已經是現成的一個值就用 `of`（包括整個陣列）；要「把陣列拆成一連串事件」用 `from`。`of()` 不帶參數會立刻 complete，不推任何值。這三個都是同步、cold 的來源，訂閱時就在 `subscribe()` 裡同步推完。

### 觀念：什麼時候該拆陣列

OrderDesk 匯入 CSV 後，後端一次回 `Order[]`。若下游要「每一筆訂單觸發一次處理」（例如逐筆寫入稽核 log），用 `from(orders)`；若下游要「整份清單渲染一次」，保持 `of(orders)` 或直接讓 HTTP 的 `Observable<Order[]>` 不要拆。**拆不拆是資料形狀問題，不是品味問題。**

```ts creation-orders-shape.ts
// creation-orders-shape.ts —— 整包 vs 逐筆
import { from, of } from 'rxjs';
import type { Order } from './order-model';

const orders: Order[] = [
  { id: 'ORD-1', status: 'placed', items: [] },
  { id: 'ORD-2', status: 'placed', items: [] },
];

of(orders).subscribe((list) => console.log('整包筆數', list.length)); // 1 次 next
from(orders).subscribe((o) => console.log('逐筆', o.id)); // 2 次 next
```

## 時間來源：interval 與 timer

```ts creation-time.ts
// creation-time.ts —— interval 與 timer
import { interval, timer } from 'rxjs';

interval(1000).subscribe((n) => console.log('interval', n));
// 1 秒後印 0，之後每秒 +1，永不結束

timer(1000).subscribe({ next: (n) => console.log('timer', n), complete: () => console.log('timer 完成') });
// 1 秒後印 0，然後 complete（只推一次）

timer(0, 5000).subscribe((n) => console.log('poll', n));
// 立刻印 0，之後每 5 秒一次——看板的輪詢要用這個
```

`interval(period)` 第一次要等一個週期才推 0；看板「載入就查一次，之後每 5 秒再查」要用 `timer(0, 5000)`。兩個都是 cold：每個訂閱者各有一個計時器。`interval` 永遠不會 complete，所以訂閱它**一定**要有退訂的出口（上一章）。`timer(delay)` 單一參數時只推一次就完成，適合「3 秒後自動關閉提示」。

### Demo：看板輪詢該用哪個

```ts poll-choice.ts
// poll-choice.ts —— interval vs timer(0, period)
import { interval, timer } from 'rxjs';

// 錯／勉強：開頁後先空等 5 秒才第一次查
interval(5000).subscribe(() => console.log('查訂單'));

// 對：立刻一次，之後每 5 秒
timer(0, 5000).subscribe(() => console.log('查訂單'));
```

解析：客服打開看板時，若用 `interval(5000)`，畫面會空白五秒才有數字；產品通常不能接受。`timer(0, 5000)` 的第一個 `0` 是「延遲多久送第一個值」，第二個參數才是週期。

## Promise 與 defer

Promise 是**積極（eager）**的：`fetch(url)` 被呼叫的那一刻，請求就已經送出。`from(promise)` 只是把已經在跑的工作接進來：

```ts creation-promise.ts
// creation-promise.ts —— from(promise) 是積極的，defer 才是懶的
import { defer, from, retry } from 'rxjs';

// 錯：請求在這一行就送出，還沒有任何人訂閱
const eager$ = from(fetch('/api/orders'));

// 對：訂閱時才呼叫 fetch；每次訂閱（含 retry）都是一次新請求
const lazy$ = defer(() => fetch('/api/orders'));

// 兩者在 retry 的差別：
eager$.pipe(retry(2)); // 重試時重用「同一個」已經失敗的 Promise，不會真的重送
lazy$.pipe(retry(2)); // 重試時重新呼叫 fetch，真的重送
```

所以規則是：要包 Promise，且這個 Promise 的建立有副作用（送請求），就用 `defer` 包一層工廠函式。另一個限制：`from(promise)` 的退訂不會取消 Promise——Promise 沒有取消機制；要真的中止請求，必須自己用 `AbortController` 寫 teardown：

```ts fetch-orders.ts
// fetch-orders.ts —— 自己寫一個可取消的 fetch Observable（教學用，實務用 HttpClient）
import { Observable } from 'rxjs';
import type { Order } from './order-model';

export function fetchOrders$(url: string): Observable<Order[]> {
  return new Observable<Order[]>((subscriber) => {
    const ctrl = new AbortController();

    fetch(url, { signal: ctrl.signal })
      .then((res) => {
      if (!res.ok) throw new Error(`HTTP ${res.status}`); // fetch 對 404／500 不會 reject，要自己判斷
      return res.json() as Promise<Order[]>;
    })
      .then(
    (orders) => { subscriber.next(orders); subscriber.complete(); },
    (err) => subscriber.error(err),
    );

    return () => ctrl.abort(); // 退訂 → 中止請求
  });
}
```

退訂時 `ctrl.abort()` 會讓 `fetch` 以 `AbortError` reject，進到 `subscriber.error(err)`；但此時 subscriber 已經是關閉狀態，RxJS 會忽略這個多餘的通知，所以退訂不會引發未處理錯誤。這個函式做的事，就是 `HttpClient` 在 Fetch 後端內部做的事，所以實務上請直接用 `HttpClient`，這裡只是讓你看懂 teardown 與 cold 的關係。

### 解析：為什麼 HttpClient 比手寫 fetch 省事

- 非 2xx 自動走 error 通道（不必自己看 `res.ok`）。
- 退訂自動 abort。
- 攔截器、測試用 `HttpTestingController`、型別與 `observe` 選項都現成。
- 手寫 `fetchOrders$` 只適合理解機制，或極少數不能引入 `HttpClient` 的環境。

## EMPTY、NEVER 與 throwError

三個特殊的 Creation，用來表達「沒有值」的三種方式：

- `EMPTY`：不推值、立刻 `complete`。下一篇會用它在 `catchError` 裡「吞掉錯誤、安靜結束」。
- `NEVER`：不推值、也永遠不 complete。測試「還在等」的狀態、或當作永不觸發的結束條件。
- `throwError(() => err)`：不推值、立刻 `error`。傳「工廠函式」是 7.x 的建議寫法；直接傳錯誤物件 `throwError(err)` 在 7 已標為棄用。

```ts creation-special.ts
// creation-special.ts —— 三種「沒有值」
import { EMPTY, NEVER, throwError } from 'rxjs';

EMPTY.subscribe({ complete: () => console.log('EMPTY：直接完成') });
NEVER.subscribe({ complete: () => console.log('永遠不會印出') });
throwError(() => new Error('庫存不足')).subscribe({ error: (e) => console.log('throwError：', e.message) });
```

### Demo：EMPTY 與 of([]) 差在哪

```ts empty-vs-empty-array.ts
// empty-vs-empty-array.ts —— 「沒有事件」vs「有一個空陣列事件」
import { EMPTY, of } from 'rxjs';

EMPTY.subscribe({
  next: () => console.log('EMPTY next'), // 不會跑
  complete: () => console.log('EMPTY complete'),
});

of([] as string[]).subscribe({
  next: (v) => console.log('of([]) next，長度', v.length), // 會跑，長度 0
  complete: () => console.log('of([]) complete'),
});
```

解析：畫面若用「收到空陣列＝沒有訂單」來渲染，要回傳 `of([])`；若用「這次查詢取消、什麼都不要更新」，才用 `EMPTY`。兩者在 `toSignal`／`async` pipe 上的體感完全不同，運算子篇處理錯誤時會再碰到。

## Observable 與 Promise 互轉

要在 `async`／`await` 裡用 Observable 的結果，用 `firstValueFrom`（取第一個值就退訂）或 `lastValueFrom`（等 complete 後取最後一個值）；舊的 `toPromise()` 在 7 已棄用。

```ts first-order.ts
// first-order.ts —— Observable → Promise
import { firstValueFrom, lastValueFrom, EMPTY, EmptyError, take, timer } from 'rxjs';

// orders 是 HTTP 篇的 OrderService
const first = await firstValueFrom(orders.list('placed')); // 第一個值到了就 resolve，並自動退訂
const last = await lastValueFrom(timer(0, 1000).pipe(take(3))); // 等 complete；值是 2

try {
  await firstValueFrom(EMPTY); // 沒有值就 complete
} catch (e) {
  console.log(e instanceof EmptyError); // true：預設會 reject EmptyError
}
await firstValueFrom(EMPTY, { defaultValue: null }); // 給預設值就改成 resolve(null)
```

兩個邊界要記得：`lastValueFrom` 對**永不 complete** 的來源（`interval`、`NEVER`）永遠不會 settle，程式會卡住；來源沒有任何值就 complete 時，兩個函式預設都會以 `EmptyError` reject。Promise 只能代表「一個值」，所以只在「真的只要一個值」時才用；要持續接收的資料不要硬轉 Promise。DI 篇的 `firstValueFrom` 用法即為此意（見 {% post_link angular-22-di Angular 22.2.7 依賴注入 %}）。

## 其他常用 Creation：ajax、iif、generate（點到為止）

這幾個在 OrderDesk 日常較少當第一選擇，但讀舊碼會碰到：

- `ajax`／`ajax.getJSON`：RxJS 內建的 Ajax Observable。Angular 專案請用 `HttpClient`，不要混兩套 HTTP 棧。
- `iif(condition, true$, false$)`：訂閱時依條件選一條串流。條件是懶的（訂閱當下才算），適合「依設定走 mock 或真 API」的切換；條件若會變且要重新評估，通常還是用高階映射更清楚。
- `generate`：用迴圈狀態產生序列，類似 `for`。多數情況 `range`／`from` 就夠。

```ts creation-iif.ts
// creation-iif.ts —— 訂閱時才決定走哪一條
import { iif, of } from 'rxjs';

const useMock = true;
const orders$ = iif(
() => useMock,
of([{ id: 'MOCK-1', status: 'placed' as const, items: [] }]),
// 真 API 時改成 orders.list()；這裡用 of 示意
of([{ id: 'REAL-1', status: 'placed' as const, items: [] }]),
);

orders$.subscribe((list) => console.log(list[0].id));
```

## Creation 怎麼選

- 靜態幾個值 → `of`。
- 可迭代要拆開 → `from`。
- 數字序列 → `range`。
- 立刻＋週期 → `timer(0, ms)`；只要週期、可接受先等一次 → `interval`。
- 包有副作用的 Promise → `defer(() => …)`。
- 表達失敗 → `throwError(() => err)`。
- 表達「無事發生並結束」→ `EMPTY`；「永遠等」→ `NEVER`。
- Angular HTTP → 直接 `HttpClient`，不要自己 `new Observable` 包 fetch（除了學習）。

# Subject 家族

什麼時候需要自己手動 `next()` 推值，四種 Subject 差在哪裡，以及為什麼不應該把 Subject 直接公開出去。分類快取與 `shareReplay` 的完整落點仍以 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %} 為準；本篇是家族導讀與封裝規則。

## 四種 Subject

`Subject` 同時是 Observable（可以被訂閱）與 Observer（可以被 `next`／`error`／`complete`），也是 hot 的：多個訂閱者共用同一個推送來源。四種的差別只在「晚到的訂閱者能拿到什麼」：

- `Subject`：什麼都不存。晚到只能收到訂閱之後的值。
- `BehaviorSubject(initial)`：必須有初始值，永遠存著最新值；晚到的訂閱者立刻收到目前值，並且可以用 `.value` 同步讀取。
- `ReplaySubject(n)`：存最近 `n` 個值，晚到的訂閱者依序補收這 `n` 個。
- `AsyncSubject`：只在 `complete` 時推送最後一個值一次，之後訂閱的也會收到。

```ts subjects.ts
// subjects.ts —— 晚到的訂閱者各拿到什麼
import { AsyncSubject, BehaviorSubject, ReplaySubject, Subject } from 'rxjs';

const plain$ = new Subject<string>();
const status$ = new BehaviorSubject<string>('placed'); // 初始值：目前訂單狀態
const recent$ = new ReplaySubject<string>(2); // 記住最近 2 筆
const last$ = new AsyncSubject<string>();

for (const s of [plain$, status$, recent$, last$]) {
  s.next('draft');
  s.next('placed');
  s.next('shipped');
}
last$.complete();

plain$.subscribe((v) => console.log('Subject', v)); // 不印（晚到，什麼都沒有）
status$.subscribe((v) => console.log('Behavior', v)); // shipped（最新值）
recent$.subscribe((v) => console.log('Replay', v)); // placed、shipped（最近 2 筆）
last$.subscribe((v) => console.log('Async', v)); // shipped（complete 時的最後值）
console.log(status$.value); // shipped：BehaviorSubject 可以同步讀
```

Subject 的終止行為與一般 Observable 一致：`complete()` 或 `error()` 之後，Subject 關閉；之後才訂閱的人，會立刻收到那個終止通知（`BehaviorSubject` 例外：complete 之後不再重送目前值，只給 complete）。所以在 service 裡長期存在的 Subject，不要輕易呼叫 `complete()`。

## Demo：OrderDesk 新訂單通知

客服後台側欄要顯示「剛剛進來的訂單」。WebSocket（或輪詢服務）收到新單時呼叫 `announce`；側欄與吐司各自訂閱：

```ts src/app/order-events.ts
// order-events.ts —— 對：asObservable 只給訂閱權
import { Injectable } from '@angular/core';
import { Subject } from 'rxjs';
import type { Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderEvents {
  private readonly _placed = new Subject<Order>();
  readonly placed$ = this._placed.asObservable(); // 對外只能訂閱，不能 next

  announce(order: Order) { this._placed.next(order); } // 推送入口集中在這一個方法
}
```

```ts order-events.wrong.ts
// order-events.wrong.ts —— 錯：任何人都能 next／complete
import { Injectable } from '@angular/core';
import { Subject } from 'rxjs';
import type { Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderEventsWrong {
  readonly placed$ = new Subject<Order>(); // 外部可以 placed$.next(fake)、placed$.complete()
}
```

只要有一個元件（甚至是測試遺留的程式碼）呼叫了 `placed$.complete()`，全站所有訂閱者永遠收不到下一筆新訂單。修法就是上面的私有 Subject＋`asObservable()`。

## BehaviorSubject：狀態還是事件

```ts filter-status.ts
// filter-status.ts —— BehaviorSubject 當「目前篩選狀態」
import { BehaviorSubject } from 'rxjs';
import type { OrderStatus } from './order-model';

const status$ = new BehaviorSubject<OrderStatus>('placed');

status$.subscribe((s) => console.log('目前篩選', s)); // 立刻印 placed
status$.next('shipped');
console.log('同步讀', status$.value); // shipped
```

解析：

- 有「任何時刻都有目前值」的語意 → 才考慮 `BehaviorSubject`。
- Angular 22 新程式碼：同樣需求優先 signal；只有「這份狀態必須直接進 RxJS 管線（例如後面要 `debounceTime`、`combineLatest`）」時，才留在 RxJS 世界，或用 `toObservable(signal)` 橋接（見 Angular 應用篇）。

## ReplaySubject 與 AsyncSubject 的使用邊界

- **ReplaySubject(n)**：晚到者要補看最近 n 筆事件（例如剛打開的「最近通知」面板）。n 太大等於在記憶體裡存歷史；有時間窗需求時可用 `ReplaySubject(n, windowTime)`，但多數 UI 用 `scan` 累計最近 n 筆更清楚（運算子篇）。
- **AsyncSubject**：只在整段工作完成時給最終值，類似「把多次 next 收成一個 Promise」。真實專案較少直接用；常被 `lastValueFrom` 或自己存最後值取代。

## Subject 還是 signal

Angular 22 之後，「放在 service 裡、全站共用的狀態」已經有更合適的選擇，不用什麼都包成 `BehaviorSubject`：

- **有「目前值」的狀態**（登入使用者、篩選條件、購物車數量）→ signal。模板與 `computed` 可直接讀，見 {% post_link angular-22-signals Angular 22.2.7 Signals %}。
- **沒有「目前值」、只有「事件」**（有新訂單、儲存成功、使用者按下重新整理）→ `Subject`＋`asObservable()`。
- **狀態還要搭配時間類運算子**（防抖、輪詢、取消前一次）→ 用 `toObservable(signal)` 交給 RxJS，再 `toSignal` 轉回，邊界見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。
- `BehaviorSubject`：舊程式碼或跨框架函式庫仍然常見，需要同步讀值時用 `.value`；新程式碼先想 signal 是否足夠。

{% mermaid graph TB %}
Q["這份資料有目前值嗎？"] -->|"有"| S["signal 優先"]
Q -->|"沒有，是事件"| E["Subject + asObservable"]
S --> T["需要 debounce／switchMap？"]
T -->|"是"| B["toObservable → RxJS → toSignal"]
T -->|"否"| U["模板直接讀 signal"]
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef mid fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
class S,E,U ok
class B,T mid
{% endmermaid %}

# 選擇與限制

讀完這些 Creation、cold／hot 與退訂的規則，面對一個實際需求要怎麼選，以及哪些事 RxJS 不會替你做。

## 怎麼選

- **來源是 HTTP、一次性** → 直接用 `HttpClient` 回傳的 Observable，接 `toSignal` 或 `async` pipe，不需要自己建立。
- **要輪詢** → `timer(0, 週期)` 加上 `takeUntilDestroyed()`；`interval` 要多等一個週期。
- **包 Promise 且有副作用** → `defer(() => promise)`；單純的靜態值 → `of`。
- **把陣列拆成事件流** → `from`；整個陣列當一個值 → `of`。
- **多個訂閱者要共用同一次工作** → `share()`；要快取給晚到的人 → `shareReplay({ bufferSize: 1, refCount: true })`；service 欄位級快取見多播篇。
- **內部推事件、對外給訂閱** → 私有 `Subject`＋`asObservable()`。
- **全站狀態** → signal 優先，需要時間類處理再轉 Observable。
- **Observable 變 Promise** → `firstValueFrom`／`lastValueFrom`，且確認它真的會結束。
- **一律要有退訂的出口**：`async` pipe、`toSignal`、`takeUntilDestroyed`、`take(1)` 至少選一個；不要只是 `subscribe` 就算了。

## 不要期待什麼

- **RxJS 不會讓事情變成非同步。** 同步來源就是在 `subscribe()` 裡同步推完。
- **Observable 不會自動快取。** 沒有 `share`／`shareReplay`，訂閱幾次就執行幾次。
- **退訂不會取消 Promise**，也不會自動關掉你沒寫進 teardown 的資源。
- **垃圾回收不會替你退訂。** 只要來源還活著（計時器、事件、WebSocket），訂閱就一直持有你的回呼與其中引用的元件。
- **error 之後這條串流就結束了。** 想要「失敗後繼續」，要在失敗的**內層**處理，見運算子篇。
- **Subject 不是狀態管理。** 它沒有「目前值」的語意（除了 `BehaviorSubject`），也沒有時間旅行或不變性保證。
- **本篇不會教你把 map 寫漂亮。** 轉換、篩選、錯誤處理是下一篇的事。

## 回到看板：正確版骨架

把開場的錯版收成一條可退訂的流（仍刻意不做 `switchMap` 競態處理）：

```ts order-board.ts
// order-board.ts —— 基礎篇能寫到的正確骨架（競態留給高階映射篇）
import { ChangeDetectionStrategy, Component, ElementRef, inject, viewChild, signal } from '@angular/core';
import { takeUntilDestroyed, toObservable } from '@angular/core/rxjs-interop';
import { fromEvent, merge, switchMap, timer } from 'rxjs';
import { OrderService } from './order.service';

@Component({
  selector: 'app-order-board',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" #refreshBtn>立即更新</button>
    <p>待處理{{ pending() }}筆</p>
  `,
})
export class OrderBoard {
  private readonly refreshBtn = viewChild.required<ElementRef<HTMLButtonElement>>('refreshBtn');
  private readonly orders = inject(OrderService);
  protected readonly pending = signal(0);

  constructor() {
    // 按鈕在 view ready 後才存在：用 toObservable(viewChild) 是一種接法；
    // 這裡示意「merge(timer, click) → 查詢」的形狀。完整 switchMap 見高階映射篇。
    const clicks$ = toObservable(this.refreshBtn).pipe(
      switchMap((ref) => fromEvent(ref.nativeElement, 'click')),
    );

    merge(timer(0, 5000), clicks$)
      .pipe(
    switchMap(() => this.orders.list('placed')),
    takeUntilDestroyed(),
      )
      .subscribe({
      next: (list) => this.pending.set(list.length),
      error: (e) => console.error(e),
    });
  }
}
```

{% note warning %}
**這份骨架的誠實聲明**
這裡提前用了 `switchMap`，只為了讓看板「形狀正確」；機制解釋以 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %} 為準。若你還沒讀到那篇，先記住：`merge` 把觸發源合起來，`takeUntilDestroyed` 負責退訂，`HttpClient` 的 cold 特性讓每次觸發都是一次新請求。
{% endnote %}

# 機制深挖：訂閱鏈上實際發生什麼

你呼叫 `subscribe` 的那一刻，RxJS 內部大致走完哪些步驟；為什麼「運算子組成的新 Observable」仍然服從同一份合約；以及排程器（Scheduler）在 7.8.2 日常開發裡要不要碰。

## 訂閱時的呼叫順序

把 cold 來源加上一個最簡單的轉換（下一篇才正式講 `map`，這裡只為了看呼叫順序）：

```ts subscribe-chain.ts
// subscribe-chain.ts —— 訂閱當下誰先跑
import { Observable, map } from 'rxjs';

const source$ = new Observable<string>((s) => {
  console.log('1. 來源建構函式');
  s.next('ORD-1001');
  s.complete();
  return () => console.log('4. 來源 teardown');
});

const mapped$ = source$.pipe(
  map((id) => {
  console.log('2. map 收到', id);
  return id.toLowerCase();
}),
);

console.log('0. 準備訂閱');
mapped$.subscribe({
  next: (v) => console.log('3. 訂閱者收到', v),
  complete: () => console.log('3b. 訂閱者 complete'),
});
console.log('5. subscribe 呼叫返回');
```

預期輸出：

```text
0. 準備訂閱
1. 來源建構函式
2. map 收到 ORD-1001
3. 訂閱者收到 ord-1001
3b. 訂閱者 complete
4. 來源 teardown
5. subscribe 呼叫返回
```

解析：

- `pipe` 本身不執行。`mapped$` 只是另一個 Observable；副作用從 `subscribe` 才開始。
- **值從上游往下游推。** 來源 `next` → 運算子 → 你的 Observer。
- **complete 之後立刻 teardown。** 所以「5. subscribe 呼叫返回」之前，同步來源已經完整走完生命週期。

這也解釋了為什麼你可以在運算子裡安心假設「上游遵守合約」：每個運算子訂閱上游時，拿到的也是同一套 `next`／`error`／`complete`。

## 運算子是「回傳新 Observable 的函式」

用最小型別把這句話釘死（細節仍屬運算子篇，但基礎篇要先建立心智模型）：

```ts operator-shape.ts
// operator-shape.ts —— 運算子長什麼樣子
import { Observable, type OperatorFunction } from 'rxjs';

// 觀念形狀：OperatorFunction<T, R> = (source: Observable<T>) => Observable<R>
const tapLog: OperatorFunction<string, string> = (source) =>
new Observable<string>((subscriber) => {
  const inner = source.subscribe({
    next: (v) => {
      console.log('看到', v);
      subscriber.next(v);
    },
    error: (e) => subscriber.error(e),
    complete: () => subscriber.complete(),
  });
  return () => inner.unsubscribe();
});
```

觀念重點：

- 運算子**不修改**傳進來的 `source`，只包一層新的 Observable。
- 新 Observable 被訂閱時，才去訂閱上游；退訂時要退訂上游（上面的 `inner.unsubscribe()`）。
- 這就是 `pipe(op1, op2, op3)` 能由左到右組合的原因：每一段都是「舊 Observable → 新 Observable」。

## 排程器：多數時候不用碰

RxJS 7 仍有 `asyncScheduler`、`queueScheduler`、`asapScheduler` 等，以及 `observeOn`／`subscribeOn`。OrderDesk 日常幾乎用不到它們，原因是：

- 瀏覽器與 Angular 已經有自己的非同步邊界（`setTimeout`、HTTP、zone／zoneless 的變更偵測）。
- 你要用的「延遲、節流、輪詢」通常寫成 `timer`、`delay`、`debounceTime` 更可讀（時間類見 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}）。
- 亂加 `observeOn(asyncScheduler)` 只會讓同步來源突然變非同步，測試與除錯更難。

什麼時候才需要意識到排程器：讀舊程式碼看到 `observeOn`／`subscribeOn`、或寫測試要控制虛擬時間（`TestScheduler`）。本篇不展開 marble 測試；若你的團隊以 marble 為主，請以官方 testing 指南為準。

{% note info %}
**跟「同步 Observable」的關係**
前面強調 Observable 可以同步推送。若有人在同步的 `next` 回呼裡又訂閱同一條會同步推送的流，可能造成重入（reentrancy）問題。實務解法通常是避免在 `next` 裡同步訂閱會立刻完整推完的同一來源，而不是先上排程器硬轉非同步。
{% endnote %}

## 與 Iterable、Promise、ReadableStream 的位置

RxJS 7.8.2 的 `from` 能吃多種「類 Observable」輸入（官方稱 ObservableInput）。對 OrderDesk 有用的對照：

- **陣列／Iterable** → 同步逐元素推送後 complete。
- **Promise** → 積極；resolve 變 `next`＋`complete`，reject 變 `error`；退訂不取消。
- **另一個 Observable** → 直接訂閱它。
- **ReadableStream**（若環境支援）→ 可當推送來源；瀏覽器串流場景才需要，訂單列表用不到。

不要把「`from` 能包很多東西」理解成「全部都該包」：Angular 專案的 HTTP 請留在 `HttpClient`；檔案上傳進度、WebSocket 訊息再考慮是否包成 Observable。

# 常見錯誤與對照

把前面章節壓成「錯／對」清單，方便回查；每條都對回 OrderDesk 會出現的症狀。

## 建立了卻沒訂閱

```ts mistake-no-subscribe.ts
// mistake-no-subscribe.ts —— 錯：建立 Observable 就以為請求送出了
orders.create(draft); // 沒有 subscribe、也沒有 firstValueFrom
```

症狀：按鈕按了沒反應，Network 面板空白。修法：在事件處理裡 `subscribe`，或 `await firstValueFrom(...)`，或交給 `switchMap` 訂閱。見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}。

## 訂閱了卻沒退訂

```ts mistake-leak.ts
// mistake-leak.ts —— 錯：長壽命來源沒有出口
interval(5000).subscribe(() => this.refresh());
```

症狀：離開頁面後仍持續打 API；切頁越多次越慢。修法：`takeUntilDestroyed()`、`async` pipe、`toSignal`、或 `take(1)`。

## 用 from(fetch) 又套 retry

```ts mistake-eager-retry.ts
// mistake-eager-retry.ts —— 錯：重試同一個已失敗 Promise
from(fetch('/api/orders')).pipe(retry(2));
```

症狀：重試次數到了仍失敗，Network 可能只有一次請求。修法：`defer(() => fetch(...))`，或直接用 `HttpClient`。

## 把 Subject 公開成 API

```ts mistake-open-subject.ts
// mistake-open-subject.ts —— 錯：任何人都能 next／complete
readonly placed$ = new Subject<Order>();
```

```ts mistake-open-subject.ok.ts
// mistake-open-subject.ok.ts —— 對：私有 Subject，對外 asObservable
private readonly placedSubject = new Subject<Order>();
readonly placed$ = this.placedSubject.asObservable();
announcePlaced(order: Order): void {
  this.placedSubject.next(order);
}
```

症狀：某個地方 `complete()` 之後全站靜音。修法就是上面這組：私有 Subject＋`asObservable()`＋集中的 `announce` 方法。

## 用 BehaviorSubject 硬扛 UI 狀態

```ts mistake-behavior-as-store.ts
// mistake-behavior-as-store.ts —— 勉強：能跑，但 Angular 22 有更合適的工具
readonly cartCount$ = new BehaviorSubject(0);
```

症狀：模板要 `async` pipe、測試要訂閱、還要小心 `complete`。修法：`cartCount = signal(0)`；只有要進時間類管線時再 `toObservable`。

## 兩個 async pipe 當成「讀同一個值」

```html mistake-double-async.html
<!-- 錯：以為兩個 async 會共用一次 HTTP -->
<p>共{{ orders$ | async }}筆</p>
<li *ngFor="let o of orders$ | async">...</li>
```

症狀：Network 兩筆相同請求；偶發兩個區塊資料不一致。修法：`share()`／`shareReplay`（多播篇）、或先 `toSignal` 再給模板讀兩次 signal。

## 在 subscribe 裡再 subscribe

```ts mistake-nested-subscribe.ts
// mistake-nested-subscribe.ts —— 錯：巢狀訂閱，取消與錯誤都難處理
refresh$.subscribe(() => {
  orders.list().subscribe((list) => this.pending.set(list.length));
});
```

```ts mistake-nested-subscribe.ok.ts
// mistake-nested-subscribe.ok.ts —— 對：外層事件交給 switchMap 訂閱內層
refresh$.pipe(switchMap(() => orders.list())).subscribe((list) => {
  this.pending.set(list.length);
});
```

症狀：快速連點時舊請求覆蓋新資料；內層失敗不一定進外層 `error`；退訂外層不會退訂內層。`switchMap`／`exhaustMap` 等細節見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。

## 假設 error 之後還能繼續收 next

```ts mistake-error-continues.ts
// mistake-error-continues.ts —— 錯：以為 catch 完原串流會續傳
of(1, 2, 3).pipe(
  map((n) => {
  if (n === 2) throw new Error('boom');
  return n;
}),
// 下一篇的 catchError 也無法讓「3」再出現
).subscribe({ next: console.log, error: console.error });
```

症狀：一筆壞資料後面整段消失。修法：把錯誤變成資料（結果型別），或在內層串流做逐筆容錯（高階映射篇）。

# 瀏覽器支援

RxJS 是純 JavaScript 函式庫，本身沒有特別的瀏覽器 API 門檻；實際門檻取決於你的建置目標（Angular 22 預設輸出針對較新的瀏覽器）與你用到的 Web API。本篇 teardown 例子用到 `AbortController` 與 Promise，兩者都已被所有現行瀏覽器支援。若要上很舊的瀏覽器，以官方 package 說明與自己的建置產物為準。

{% caniuse abortcontroller %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/API/AbortController %}
AbortController 介面代表一個控制器物件，允許你在需要時中止一個或多個網頁請求。
{% endblockquote %}

## 版本鎖定與棄用提醒

- 本篇對照 **RxJS 7.8.2**；Angular 22.2.7 內建的 RxJS 亦為 7.x 線。
- 已棄用、本篇刻意避開的寫法：`subscribe(next, error, complete)` 位置參數、`toPromise()`、`throwError(err)` 非工廠形式、`publish`／`multicast`／`refCount` 舊多播鏈。
- RxJS 8／9 的 API 差異不在本篇範圍；升級請查官方遷移指南，不要只靠這篇判斷。

RxJS 官方文件：

{% blockquote RxJS https://rxjs.dev/guide/observable %}{% endblockquote %}

## 回查時優先看

- 訂閱前後的 log 順序、同步／非同步推送是否符合合約。
- Network 面板請求次數（cold 雙訂閱是否真的打兩次；加了 `share` 之後是否只打一次）。
- 離開路由後計時器是否停止；兩個 `async` pipe 是否變成兩筆請求。
- `defer` 與 `from(promise)` 套 `retry` 時，實際請求次數差在哪。

## 跟 Promise 心智模型的最後對照

若你習慣 Promise，可用這張對照表（清單，不是表格）收斂：

- Promise：一個值、積極、不可取消（除非外掛 Abort）、`then`／`catch`。
- Observable：零到多個值、懶、可退訂、`subscribe`／運算子。
- `firstValueFrom`：在「真的只要一個值」的邊界把 Observable 接回 `async`／`await`。
- 不要用 Promise 硬模擬無限事件流；也不要把每個 HTTP 都先轉 Promise 再轉回來。

## 系列閱讀順序

讀完本篇之後，建議順序如下（都是 OrderDesk 同一條線）：

1. {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}：`pipe`、`map`／`filter`／`tap`、錯誤處理。
2. {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}：`switchMap`、`exhaustMap`、`concatMap`、`mergeMap`。
3. {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}：`combineLatest`、`forkJoin`、`debounceTime`。
4. {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}：Subject 家族深挖、`share`／`shareReplay` 快取。
5. {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}：`toSignal`／`toObservable`、何時留 RxJS、何時用 signal。

上游 Angular HTTP 入門若還沒讀，先補 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}，本篇許多「為什麼 cold」「為什麼要訂閱」的症狀都從那裡來。

{% note default %}
**下一篇預告**
你現在有 Observable、能訂閱、能退訂、分得清 cold／hot、會選 Creation。下一篇要把「加工」拆出來：為什麼不要把判斷全寫進 `subscribe`，以及錯誤通知為什麼不是 `try`／`catch` 接得住的例外。
{% endnote %}

## 一份最小自測清單

把本篇收成可勾選的觀察點（在你自己的 `rxjs@7.8.2` 專案裡跑）：

1. 建立 `new Observable` 但不 `subscribe`：Console 應完全安靜。
2. 同一個 cold 來源訂閱兩次：建構函式 log 應出現兩次。
3. `Subject` 先 `next` 再訂閱：晚到者收不到先前值。
4. `timer(0, 1000)` 訂閱後於 2.5 秒 `unsubscribe`：不應再出現第 3 次 tick。
5. `from(fetch(...))` 與 `defer(() => fetch(...))` 各套 `retry(1)`：用 DevTools Network 對照實際請求次數。
6. Angular 路由進出看板頁：沒有 `takeUntilDestroyed` 時請求持續；加上之後應停止。
7. `of(['A','B'])` 與 `from(['A','B'])`：前者一次 next 拿到陣列，後者兩次 next 拿到元素。
8. `EMPTY` 與 `of([])`：前者只有 complete，後者有一次 next（空陣列）再 complete。

若第 2、5、6 項的實際行為與預期不符，先檢查是否不小心加了 `share`／`shareReplay`，或是否把 Promise 建在 `defer` 外面。第 7、8 項則用來確認你沒有把「資料形狀」和「流的結束方式」混在一起。

{% mermaid graph TB %}
F["rxjs-7-foundations<br/>本篇"] --> O["rxjs-7-operators"]
O --> H["rxjs-7-higher-order"]
H --> C["rxjs-7-combination-timing"]
C --> S["rxjs-7-subjects-share"]
S --> A["rxjs-7-angular"]
HTTP["angular-22-http"] --> F
classDef here fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef next fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
class F here
class O,H,C,S,A,HTTP next
{% endmermaid %}

# 專有名詞中英對照

## 為什麼需要 Observable

- 可觀察物件（Observable）：可以被訂閱、在一段時間內推送零到多個值的來源。
- 推送（push）：由來源主動把值送給訂閱者，而不是由使用者主動去拿。
- 訂閱（subscribe）：開始接收 Observable 的值。
- 無區域變更偵測（zoneless）：Angular 不依賴 `zone.js` 攔截非同步事件的模式，Angular 22 新專案預設。

## Observable 與 Observer

- 觀察者（Observer）：帶有 `next`、`error`、`complete` 三個處理函式的接收端。
- 訂閱者（Subscriber）：`new Observable` 回呼收到的參數，是推送值的出口。
- 可觀察物件合約（Observable Contract）：`next` 零到多次、至多一個 `error` 或 `complete`、終止後不再推送的規則。
- 懶惰（lazy）：沒有訂閱就不執行。
- 積極（eager）：建立時就開始執行，例如 Promise。

## Subscription 與退訂

- 訂閱（Subscription）：`subscribe()` 的回傳值，可以退訂。
- 退訂（unsubscribe）：通知來源不再需要接收。
- 清理函式（teardown）：退訂、完成或失敗時執行，用來釋放資源。
- 洩漏（leak）：訂閱沒被清理，來源與回呼持續占用資源。
- 注入環境（injection context）：可以呼叫 `inject()` 的位置，`takeUntilDestroyed()` 不帶參數時需要在此呼叫。
- 銷毀參考（DestroyRef）：Angular 提供的銷毀時機訊號。

## Cold 與 Hot

- 冷的可觀察物件（cold Observable）：每個訂閱者各自觸發一次獨立的執行。
- 熱的可觀察物件（hot Observable）：生產者在訂閱之外，多個訂閱者共用。
- 生產者（producer）：真正產生值的來源，例如計時器、事件、HTTP 請求。
- 共用（share）：讓多個訂閱者共用同一次執行。
- 重播共用（shareReplay）：共用，並把最近的值快取給晚到的訂閱者。
- 多播（multicast）：一次執行、多個訂閱者。
- 單播（unicast）：一次執行只服務一個訂閱者。

## Creation 函式

- 建立函式（Creation function）：`of`、`from`、`interval` 等把值或事件包成 Observable 的函式。
- 延遲建立（defer）：訂閱時才呼叫工廠函式來建立 Observable。
- 空串流（EMPTY）：立刻 `complete` 且沒有值的 Observable。
- 永不結束串流（NEVER）：沒有值也永不 `complete` 的 Observable。
- 中止控制器（AbortController）：用來中止 `fetch` 的瀏覽器 API。
- 空串流錯誤（EmptyError）：`firstValueFrom` 與 `lastValueFrom` 在沒有值就 complete 時丟出的錯誤。

## Subject 家族

- 主題（Subject）：同時是 Observable 與 Observer 的 hot 來源。
- 行為主題（BehaviorSubject）：存有最新值的 Subject，必須有初始值。
- 重播主題（ReplaySubject）：存最近 N 個值的 Subject。
- 非同步主題（AsyncSubject）：只在 `complete` 時推送最後一個值的 Subject。
- 唯讀化（asObservable）：把 Subject 轉成只能訂閱的 Observable。
- 信號（signal）：Angular 的響應式基本單位，有「目前值」的語意。

## 選擇與限制

- 高階映射（higher-order mapping）：外層事件對應內層 Observable 的攤平，例如 `switchMap`。
- 運算子（operator）：吃進 Observable、回傳新 Observable 的函式（下一篇主題）。

## 機制深挖：訂閱鏈上實際發生什麼

- 運算子函式（OperatorFunction）：`(source: Observable<T>) => Observable<R>` 的型別別名。
- 排程器（Scheduler）：決定工作何時執行的抽象；日常開發較少直接使用。
- 可觀察輸入（ObservableInput）：`from` 能接受的陣列、Promise、Iterable、Observable 等輸入。
- 重入（reentrancy）：在同步推送的回呼裡再次觸發同一條同步流，造成巢狀執行。

## 常見錯誤與對照

- 巢狀訂閱（nested subscribe）：在 `subscribe` 回呼裡再 `subscribe`，取消與錯誤難以統一。
- 結果型別（result type）：用 `{ ok, value }`／`{ ok, error }` 把失敗變成資料，避免串流 error。
