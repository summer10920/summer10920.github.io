---
title: 'RxJS 7.8.2 運算子：pipe、map／filter／tap 與 Error Handling'
categories:
  - 前端
  - Angular
tag:
  - RxJS
  - Angular
date: 2027-02-21 12:00:00
updated: 2027-02-21 12:00:00
---

![](assets/images/banner/angular.png)

本篇承接 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}：Observable 已經能建立、訂閱、退訂，接下來是把它「加工」。範例繼續走 OrderDesk 的即時訂單異動與列表載入，不另起玩具資料。

閱讀順序：把轉換邏輯全擠在 `subscribe` 裡的痛點 → `pipe` 與運算子怎麼運作 → `map`、`filter`、`tap` 與順序 → 錯誤為什麼不能用 `try`／`catch` → `catchError`、`retry`、`finalize` → 回到 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 的 OrderDesk 訂單列表，把錯誤處理升級成完整版本 → 怎麼選 → 名詞。

<!-- more -->

本篇鎖定 RxJS 7.8.2（不是 RxJS 8、9 的 API），Angular 22.2.7 出現在把運算子接回 OrderDesk 的章節。讀的時候請把每個運算子當成「可測試的小純片段」，不要當成神奇的黑盒子。`switchMap`、`concatMap` 這類攤平（flattening）見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}；`combineLatest`、`debounceTime` 見 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}；多播見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}。

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名 `.ts` 檔，在裝了 `rxjs@7.8.2` 的專案裡跑；Angular 相關區塊需要 Angular 22.2.7 專案。文中的「預期輸出」依 RxJS 7.x 運算子文件行為標註。`retry` 的 `count`／`delay` 設定物件是 7.x 寫法，對照 rxjs.dev 的 7.8 文件。
{% endnote %}

# 為什麼需要運算子

OrderDesk 的即時訂單異動串流，要「只留 status 為 placed 的訂單、轉成列表列、累計最近五筆」，把這些全寫進 `subscribe` 會出什麼問題，以及運算子與 `pipe` 怎麼拆解它。

## 全部塞在 subscribe 裡的版本

客服後台透過 WebSocket 收到每一筆訂單異動（建立、出貨、取消）。為了讓範例能直接跑，下面用 `Subject` 模擬這條來源；`Order` 沿用 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 的 `order-model.ts`。需求是：只留 `placed` 的訂單、轉成畫面用的列、保留最近 5 筆。最直覺的寫法是在 `subscribe` 的回呼裡全做完：

```ts order-feed.wrong.ts
// order-feed.wrong.ts —— 錯：判斷、轉換、累計全擠在 subscribe 裡
import { Subject } from 'rxjs';
import type { Order } from './order-model';

const changed$ = new Subject<Order>(); // 假裝是 WebSocket 推來的訂單異動
let recent: { id: string; total: number }[] = []; // 外面多一個可變狀態

changed$.subscribe({
  next: (o) => {
    if (o.status !== 'placed') return; // 篩選
    const total = o.items.reduce((sum, i) => sum + i.price * i.qty, 0); // 轉換
    recent = [{ id: o.id, total }, ...recent].slice(0, 5); // 累計
    console.log('最近訂單', recent);
  },
  error: (e) => console.error(e), // 錯誤處理也只能寫在這一個地方
});
```

它能跑，但有幾個之後會痛的點：

- **三件事綁死在一個函式裡。** 想單獨測「金額怎麼算」，必須餵整個 Observable；想把「篩選」拿去給另一個畫面用，只能複製貼上。
- **要在外面放可變狀態。** `recent` 是模組層級的變數，兩個地方訂閱就共用同一份，退訂又不會自動清掉。
- **沒有辦法再往下接。** 下游想再加「每 2 秒節流」或「重連」，只能繼續往 `next` 裡堆 `if`。
- **錯誤與資料混在一起。** `error` 只有一個出口，沒辦法在中間某一段處理完就讓後面繼續。

## 勉強修：抽出函式但仍在 subscribe 組裝

```ts order-feed.partial.ts
// order-feed.partial.ts —— 勉強：邏輯抽出了，組裝仍鎖在 subscribe
import { Subject } from 'rxjs';
import type { Order } from './order-model';

const changed$ = new Subject<Order>();
let recent: { id: string; total: number }[] = [];

const isPlaced = (o: Order) => o.status === 'placed';
const toTotal = (o: Order) => o.items.reduce((sum, i) => sum + i.price * i.qty, 0);
const pushRecent = (id: string, total: number) => {
  recent = [{ id, total }, ...recent].slice(0, 5);
};

changed$.subscribe({
  next: (o) => {
    if (!isPlaced(o)) return;
    pushRecent(o.id, toTotal(o));
    console.log(recent);
  },
});
```

函式可測了，但串流本身仍是「黑盒子」：你無法對「只含 placed 的訂單流」再訂閱一次，也無法在不碰 `recent` 的前提下把轉換接到另一個畫面。勉強版證明「抽出函式」不夠，還需要「抽出可組合的流」。

## 運算子與 pipe

**運算子（operator）**是一個函式：吃進一個 Observable，回傳另一個新的 Observable，不修改原本那個。`pipe` 把多個運算子串成一條由左到右的流水線。同樣的需求，拆成三個積木：

```ts order-feed.ts
// order-feed.ts —— 對：每個運算子只做一件事
import { Subject, filter, map, scan } from 'rxjs';
import type { Order } from './order-model';

export interface OrderRow { readonly id: string; readonly total: number; readonly itemCount: number }

const toRow = (o: Order): OrderRow => ({
  id: o.id,
  total: o.items.reduce((sum, i) => sum + i.price * i.qty, 0),
  itemCount: o.items.length,
});

export const changed$ = new Subject<Order>(); // 模擬來源

export const recentRows$ = changed$.pipe(
  filter((o) => o.status === 'placed'), // 只留待出貨
  map(toRow), // Order → OrderRow
  scan((rows, row) => [row, ...rows].slice(0, 5), [] as readonly OrderRow[]), // 只留最近 5 筆
);

recentRows$.subscribe((rows) => console.log('最近', rows.map((r) => r.id)));
```

假設依序呼叫 `changed$.next(...)` 送出三筆：`placed` 的 A-1、`cancelled` 的 A-2、`placed` 的 A-3。預期 Console 先印 `最近 ['A-1']`，A-2 被 `filter` 擋掉不印，最後印 `最近 ['A-3', 'A-1']`。每個運算子可以分開測、換位置、重用；`recent` 這個外部可變狀態也消失了，由 `scan` 在串流內部保管。

## 值怎麼穿過 pipe：一個一個，不是一批一批

`recentRows$` 是 **cold 的組合**：`pipe` 本身不執行任何事，只是組出一條新的 Observable；每個訂閱者都會讓整條鏈從頭啟動一次（回頭看基礎篇「懶惰」與「cold」）。值是怎麼流過去的，值得用 `tap` 看一次：

```ts pipe-order.ts
// pipe-order.ts —— 值一個一個穿過整條鏈，不是一關一關批次處理
import { of, map, tap } from 'rxjs';

of('ORD-1001', 'ORD-1002').pipe(
  tap((id) => console.log('進 map', id)),
  map((id) => id.toLowerCase()),
  tap((id) => console.log('出 map', id)),
).subscribe((id) => console.log('收到', id));
```

預期輸出：

```text
進 map ORD-1001
出 map ord-1001
收到 ord-1001
進 map ORD-1002
出 map ord-1002
收到 ord-1002
```

這和陣列的 `.map().filter()` 不同：陣列是第一個方法跑完整個陣列、產生一個中間陣列，再交給下一個；Observable 是第一個值穿過整條鏈、到訂閱者，才輪到第二個值。這個「一個一個推過去」的性質，是它能處理無限串流、也能被中途退訂的原因，同時也意味著**運算子的順序會改變誰被執行幾次**（下一章驗證）。

{% mermaid graph LR %}
A["changed$<br/>訂單異動 Subject"] --> B["filter<br/>status 為 placed"]
B --> C["map<br/>toRow"]
C --> D["scan<br/>最近 5 筆"]
D --> E["subscribe<br/>畫面"]
classDef src fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
classDef op fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef out fill:#fff3e0,stroke:#ef6c00,color:#e65100
class A src
class B,C,D op
class E out
{% endmermaid %}

藍色是來源、綠色是運算子、橘色是訂閱者；每一段箭頭都是一條新的 Observable。

{% note info %}
**從哪裡匯入運算子**
RxJS 7.2 起，運算子可以直接從 `'rxjs'` 匯入（`import { map, filter } from 'rxjs'`）；舊的 `'rxjs/operators'` 路徑在 7.2 標為棄用。本篇一律從 `'rxjs'` 匯入。舊的鏈式寫法 `source.map(...)`（RxJS 5 的補丁運算子）早已移除，只有 `pipe` 一種寫法。
{% endnote %}

## pipe 是什麼、不是什麼

觀念上把這幾句釘死：

- `pipe` 是組裝，不是執行。呼叫 `source$.pipe(map(...))` 只建立新的 Observable。
- **每個運算子回傳新的 Observable。** 上游不被修改；你可以同時訂閱 `source$` 與 `piped$`。
- `pipe()` 不帶參數會回傳與來源行為等價的新 Observable（少用，但型別上合法）。
- **自訂運算子**就是「回傳 `OperatorFunction` 的函式」，後面 `retryTransient` 會寫一個。

```ts pipe-is-lazy.ts
// pipe-is-lazy.ts —— 組裝當下沒有副作用
import { of, map, tap } from 'rxjs';

const source$ = of('ORD-1');
const piped$ = source$.pipe(
  tap(() => console.log('不會在組裝時印')),
  map((id) => id),
);
console.log('已 pipe，尚未訂閱');
piped$.subscribe(); // 這時才印
```

# 轉換與篩選：map、filter、tap

最常用的三個運算子各自負責什麼，怎麼寫才不會偷偷改到資料，以及排列順序為什麼會影響結果。

## map：一對一轉換

`map(project)` 對每個值呼叫 `project(value, index)`，把回傳值往下推。它對應陣列的 `map`，一個進、一個出，所以**不改變推送的次數**。最常見的用途是把後端的形狀轉成畫面需要的形狀：

```ts order-view.ts
// order-view.ts —— 後端 Order → 畫面用的 OrderView
import { map } from 'rxjs';
import type { Order } from './order-model';

// 本篇為了「逾期」判斷，假設後端多給一個 placedAt（HTTP 篇的 Order 沒有）
type DatedOrder = Order & { readonly placedAt?: string };

export interface OrderView { readonly id: string; readonly label: string; readonly overdue: boolean }

const STATUS_LABEL = { draft: '草稿', placed: '待出貨', shipped: '已出貨', cancelled: '已取消' } as const;

export const toView = (o: DatedOrder, now = Date.now()): OrderView => ({
  id: o.id,
  label: `${o.id}（${STATUS_LABEL[o.status]}）`,
  overdue: o.status === 'placed' && now > Date.parse(o.placedAt ?? '') + 3 * 86_400_000, // 缺日期時 NaN，視為未逾期
});
```

這裡把轉換寫成獨立的純函式 `toView`，然後在 `pipe` 裡 `map((o) => toView(o))`。兩個原則：

- **map 的回呼要是純函式。** 同樣輸入同樣輸出，不寫外部變數、不打 API、不改傳進來的物件。需要副作用請用下面的 `tap`；需要打 API 要用攤平運算子，不是 `map`。
- **不要原地修改來源值。** `map((o) => { o.status = 'placed'; return o; })` 會改到所有訂閱者共用的同一個物件，這是 hot 串流與 `shareReplay` 之下很難追的 bug；要產生新物件，用展開 `{ ...o, status: 'placed' }`。

`placedAt` 是本篇為了「逾期」判斷假設的可選欄位；實際專案請依你的後端回應調整，這裡的重點是 `map` 只負責形狀轉換。

### Demo：map 裡打 API 為什麼錯

```ts map-http.wrong.ts
// map-http.wrong.ts —— 錯：map 回傳 Observable，下游拿到的是「流」不是「訂單」
import { Subject, map } from 'rxjs';
import type { OrderStatus } from './order-model';
import { OrderService } from './order.service';

const statusChanges$ = new Subject<OrderStatus>(); // 示意：篩選列變更
const orders = inject(OrderService); // 示意；真實元件用 inject
const bad$ = statusChanges$.pipe(
  map((status) => orders.list(status)), // 型別變成 Observable<Observable<Order[]>>
);
```

症狀：訂閱後 `next` 收到的是 Observable，模板無法直接渲染。修法：改用 `switchMap`／`concatMap` 等（高階映射篇）。記住：`map` 只做同步、一對一的值轉換。

## filter：決定誰能通過

`filter(predicate)` 只放行讓 `predicate` 回傳 `true` 的值，**可能讓推送次數變少**，不會改變值本身。它有一個常被忽略的型別重載：predicate 寫成**型別守衛（type predicate）**，下游的型別就會縮窄。

```ts order-filter.ts
// order-filter.ts —— 用型別守衛讓 filter 縮窄型別
import { filter } from 'rxjs';
import type { Order } from './order-model';

type PlacedOrder = Order & { readonly status: 'placed' };

// 錯：回傳 boolean，下游的 o 仍然是 Order，status 沒有縮窄
const loose = filter((o: Order) => o.status === 'placed');

// 對：型別守衛，下游拿到 PlacedOrder
const strict = filter((o: Order): o is PlacedOrder => o.status === 'placed');
```

`strict` 之後接 `map`，編譯器知道 `o.status` 一定是 `'placed'`，不必再寫一次判斷。是否值得這麼寫看團隊：只在「後面真的依賴這個縮窄」時才用。

### 解析：filter 不會把「沒通過」變成 error

被 `filter` 丟掉的值，對下游來說像是「這次沒有 next」。串流不會因此 `error` 或 `complete`。若你需要「沒資料也要給個空狀態」，那是 `defaultIfEmpty`／`startWith` 的工作，不是 `filter`。

## tap：看一眼，不改變

`tap` 對每個通知執行副作用函式，**值原樣往下傳**。用途是除錯、記錄、同步到外部（例如送分析事件）。7.x 的 `tap` 也可以傳完整的 Observer 物件，觀察 `next`、`error`、`complete`：

```ts tap-debug.ts
// tap-debug.ts —— 用 tap 觀察，不改變資料
import { map, tap } from 'rxjs';

const rows$ = changed$.pipe(
  tap({ next: (o) => console.debug('收到異動', o.id), error: (e) => console.warn('串流失敗', e) }),
  map(toRow),
);
```

`tap` 的邊界很重要：

- **不要在 tap 裡改共用狀態。** 它是除錯與外送的出口，不是資料流的一部分；用它改 signal、改 `recent` 陣列，之後沒有人看得出狀態從哪裡變的。要把值累計成狀態，用 `scan`，或者在 `subscribe` 裡寫入 signal。
- **tap 裡丟出的例外會變成 error 通知。** 它不會「靜靜失敗」，這點和其他運算子的回呼一致（下一章會展開）。
- **tap 的 error 回呼只能「看」錯誤，不能處理它。** 錯誤看完仍然往下流。

### Demo：tap 誤當狀態寫入

```ts tap-state.wrong.ts
// tap-state.wrong.ts —— 錯：在 tap 裡寫 signal，資料流與副作用纏在一起
import { tap } from 'rxjs';

recentRows$.pipe(
  tap((rows) => this.recent.set(rows)), // 看起來能跑
).subscribe(); // 還要再訂閱一次？或忘記訂閱？
```

問題：若有人再對 `recentRows$` 加一個 `async` pipe，`tap` 會跑兩次；若有人只訂閱加工後的流卻期待 signal 更新，又會漏。對：讓 `toSignal(recentRows$)` 或在單一 `subscribe` 裡寫入，副作用出口只有一個。

## 順序會改變結果

運算子的順序不是風格問題。用 `tap` 計算 `toRow` 被呼叫幾次，對照兩種排法：

```ts operator-order.ts
// operator-order.ts —— filter 與 map 的順序
import { from, filter, map } from 'rxjs';
import type { Order } from './order-model';

let calls = 0;
const toRowCounted = (o: Order) => { calls++; return { id: o.id }; };

const orders: Order[] = [
  { id: 'A-1', status: 'placed', items: [] },
  { id: 'A-2', status: 'cancelled', items: [] },
  { id: 'A-3', status: 'placed', items: [] },
];

// 先 filter 再 map：先丟掉不要的，再轉換
from(orders).pipe(filter((o) => o.status === 'placed'), map(toRowCounted)).subscribe();
console.log('filter → map：toRow 呼叫', calls); // 2

calls = 0;
// 先 map 再 filter：每一筆都先轉換，再丟掉
from(orders).pipe(map(toRowCounted), filter((r) => r.id !== 'A-2')).subscribe();
console.log('map → filter：toRow 呼叫', calls); // 3
```

結果是 2 對 3。轉換很便宜時這沒差；`map` 裡是昂貴的計算、或者 `map` 之後的型別已經不含 `status` 時，**盡早 filter** 是預設原則。反過來，需要先轉換才能判斷時（例如先算出 `total` 再留下金額大於 1000 的），就一定是 `map` 在前。

{% mermaid graph TB %}
A["三筆訂單<br/>placed / cancelled / placed"] --> B["filter→map<br/>轉換 2 次"]
A --> C["map→filter<br/>轉換 3 次"]
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef bad fill:#ffe0e0,stroke:#c62828,color:#b71c1c
class B ok
class C bad
{% endmermaid %}

## 其他常用的小積木

下面幾個運算子不需要新概念，但每個都給最小 Demo；每一個都是「一個值進、零到一個值出」的同步轉換，同樣不攤平。

### take、first、takeLast

```ts take-first.ts
// take-first.ts —— 取有限個值後 complete 並退訂上游
import { interval, take, first } from 'rxjs';

interval(1000).pipe(take(3)).subscribe({
  next: (n) => console.log('take', n),
  complete: () => console.log('take complete'),
});
// 約 1s/2s/3s 印 0、1、2，然後 complete，計時器被清掉

interval(1000).pipe(first()).subscribe((n) => console.log('first', n));
// 約 1s 印 0 後結束；first() 在「空串流」時會 error（EmptyError）
```

解析：`take(1)` 與 `first()` 在「有值」時很像；差別在來源若直接 complete 且沒有值，`first()` 會 `error`，`take(1)` 只是 `complete`。基礎篇的「長壽命來源要有出口」，`take(n)` 就是出口之一。

### distinctUntilChanged

```ts distinct-status.ts
// distinct-status.ts —— 篩選條件沒變就不要重查
import { of, distinctUntilChanged } from 'rxjs';

of('placed', 'placed', 'shipped', 'shipped', 'placed')
  .pipe(distinctUntilChanged())
  .subscribe((s) => console.log(s));
// placed → shipped → placed（連續重複被去掉）
```

預設用 `===` 比較。物件要自己傳 comparator，例如 `distinctUntilChanged((a, b) => a.id === b.id)`；只比某個鍵也可用 `distinctUntilKeyChanged('id')`。

### startWith 與 defaultIfEmpty

```ts start-default.ts
// start-default.ts —— 訂閱當下先給初始值；或空串流時補一個值
import { of, EMPTY, startWith, defaultIfEmpty } from 'rxjs';

of('ORD-1').pipe(startWith('載入中')).subscribe(console.log);
// 載入中 → ORD-1

EMPTY.pipe(defaultIfEmpty('沒有訂單')).subscribe(console.log);
// 沒有訂單
```

`startWith` 每次（重新）訂閱都會先推初始值，HTTP 三態的「載入中」常用它。`defaultIfEmpty` 只在「上游直接 complete 且沒有任何 next」時補一個值。

### scan 與 reduce

```ts scan-reduce.ts
// scan-reduce.ts —— 每次累計都推 vs 只推最終值
import { of, scan, reduce } from 'rxjs';

of(1, 2, 3).pipe(scan((acc, n) => acc + n, 0)).subscribe((v) => console.log('scan', v));
// scan 1 → scan 3 → scan 6

of(1, 2, 3).pipe(reduce((acc, n) => acc + n, 0)).subscribe((v) => console.log('reduce', v));
// reduce 6（等 complete）
```

開場的「最近 5 筆」用 `scan`，因為畫面要每次更新。`reduce` 適合「整段結束後只要總和」；對永不 complete 的來源，`reduce` 永遠不會 next。

### mapTo、pluck 的棄用提醒

舊文常見 `mapTo(value)`、`pluck('a', 'b')`。在 7.x：`mapTo` 仍可用但較建議 `map(() => value)`；`pluck` 已棄用，改 `map(o => o.a.b)` 或可選鏈。本篇範例不使用它們。

# Error Handling

串流裡出錯時，錯誤到底往哪裡走，`try`／`catch` 為什麼接不到，以及 `catchError`、`retry`、`finalize` 各自處理哪一段。

## 錯誤是通知，不是例外

基礎篇說過：`error` 是一種終止通知，之後這條串流就結束了。這帶來兩個行為，先看第一個：**運算子回呼裡丟出的例外，會被 RxJS 接住並轉成 error 通知。**

```ts error-in-map.ts
// error-in-map.ts —— 回呼裡丟例外 = 串流 error
import { of, map } from 'rxjs';

of('{"id":"A-1"}', '{壞掉的 JSON', '{"id":"A-3"}')
  .pipe(map((raw) => JSON.parse(raw) as { id: string }))
  .subscribe({
  next: (o) => console.log('next', o.id),
  error: (e) => console.log('error', (e as Error).name),
  complete: () => console.log('complete'),
});
```

預期輸出：`next A-1`、`error SyntaxError`，沒有 `complete`，**第三筆（A-3）永遠不會被處理**。第二筆讓 `JSON.parse` 丟了例外，`map` 把它轉成 `error` 通知，整條串流隨之結束，後面的資料就算是正常的也進不來。這是 RxJS 初學最痛的點：一筆壞資料，毀掉整條串流。

## try／catch 接不到非同步的 error 通知

```ts try-catch.wrong.ts
// try-catch.wrong.ts —— 錯：try/catch 管不到非同步的 error 通知
try {
  orders.list().subscribe((os) => console.log(os.length)); // list() 的 HTTP 失敗
} catch (e) {
  console.log('接不到'); // 不會執行
}
```

`subscribe` 本身只是「開始訂閱」，函式立刻回傳；HTTP 失敗發生在**之後**，是以 `error` 通知的形式送達，不是從 `subscribe()` 這一行丟出來。要處理它，只有兩個位置：`subscribe` 的 `error` 處理函式，或串流裡的 `catchError`。

下面的圖是錯誤的走法：從發生的那一段往下游走，**跳過**中間所有只處理 `next` 的運算子，直到遇到 `catchError` 或 `subscribe` 的 `error`：

{% mermaid graph LR %}
A["HttpClient.get<br/>失敗"] --> B["map<br/>跳過"]
B --> C["retry<br/>先試著重送"]
C --> D["catchError<br/>轉成替代值"]
D --> E["subscribe<br/>收到 next"]
A -. "error" .-> C
C -. "error（重試失敗後）" .-> D
classDef bad fill:#ffe0e0,stroke:#c62828,color:#b71c1c
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class A bad
class C,D ok
{% endmermaid %}

## catchError：把錯誤換成另一條串流

`catchError((err, caught) => ObservableInput)` 接住上游的 `error`，**回傳一個新的 Observable 取代原本那條**。回傳什麼，決定了錯誤之後的世界。三種最常見的寫法：

```ts catch-error.ts
// catch-error.ts —— catchError 的三種出口
import { catchError, of, EMPTY, throwError } from 'rxjs';
import type { Order } from './order-model';

// 1. 換成備援值：串流以這個值收尾
orders.list().pipe(catchError(() => of([] as Order[])));

// 2. 安靜結束：不給值、直接 complete（呼叫端會看到 complete，沒有 next）
orders.list().pipe(catchError(() => EMPTY));

// 3. 轉換後重新丟出：把底層錯誤包成領域錯誤，讓下游決定
orders.list().pipe(
  catchError((err: unknown) => throwError(() => new Error('載入訂單失敗', { cause: err }))),
);
```

三種的後果不同：

- **備援值**：下游會當作一次成功。用在「失敗也能顯示合理預設」的場合；用錯了，就是 HTTP 篇警告過的「伺服器掛了，畫面卻顯示沒有訂單」。
- **EMPTY**：下游只會看到 `complete`，什麼資料都沒有；`toSignal` 搭配 `initialValue` 時，畫面會停在初始值，同樣分不出「沒資料」與「失敗」。
- **throwError**：錯誤繼續流向下游，像是在中途加上註解；最後仍然要有人（`subscribe` 的 `error` 或更下游的 `catchError`）處理。

## catchError 不能讓原串流「繼續」

這裡有一個必知的機制：**catchError 之後，原本那條串流就結束了。** 回傳的替代 Observable 是新的串流，原本上游已經死亡。用一組會壞掉的資料驗證：

```ts catch-error-position.ts
// catch-error-position.ts —— catchError 不會讓原串流「繼續」
import { of, map, catchError } from 'rxjs';

of('{"id":"A-1"}', '{壞掉', '{"id":"A-3"}')
  .pipe(
    map((raw) => (JSON.parse(raw) as { id: string }).id),
    catchError(() => of('（解析失敗）')),
  )
  .subscribe({ next: (v) => console.log(v), complete: () => console.log('complete') });
```

預期輸出：`A-1`、`（解析失敗）`、`complete`；`A-3` 仍然沒有出現。`catchError` 把「失敗」換成一個值，但上游已經在第二筆結束，不會再往下讀。所以「逐筆容錯」（壞一筆跳過、其餘照處理）不能靠這種寫法；兩條路：

- **讓錯誤變成資料。** 在 `map` 裡自己 `try`／`catch`，回傳 `{ ok: true, value }` 或 `{ ok: false, error }`（就是 HTTP 篇的三態狀態那種做法），串流本身就不會 error。
- **為每一筆開一條獨立的內層串流。** 在內層 `catchError`，外層不死。這需要攤平運算子，見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。

### Demo：把錯誤變成資料

```ts error-as-data.ts
// error-as-data.ts —— 逐筆容錯：壞 JSON 不拆掉整條流
import { from, map } from 'rxjs';

type ParseResult =
| { ok: true; id: string }
| { ok: false; raw: string; message: string };

from(['{"id":"A-1"}', '{壞掉', '{"id":"A-3"}']).pipe(
  map((raw): ParseResult => {
  try {
    return { ok: true, id: (JSON.parse(raw) as { id: string }).id };
  } catch (e) {
    return { ok: false, raw, message: e instanceof Error ? e.message : 'parse error' };
  }
}),
).subscribe((r) => console.log(r));
```

預期三筆 next 都會到：兩筆 `ok: true`，中間一筆 `ok: false`。之後可用 `filter((r) => r.ok)` 或在 UI 顯示錯誤列。

`catchError` 的第二個參數 `caught` 是「上游那條 Observable 本身」，回傳它等於**重新訂閱上游**，行為像無限重試，一旦上游持續失敗就是死迴圈。需要重試時，請用下一節的 `retry`，有次數上限也有延遲。

## retry：失敗後重新訂閱

`retry` 在上游 `error` 時重新訂閱上游。這是 cold 的價值所在：每次重新訂閱，就是重新執行一次生產者（再送一次請求）。用一個前兩次失敗的來源驗證：

```ts retry.ts
// retry.ts —— retry(2) = 最多重試 2 次，共 3 次嘗試
import { defer, of, retry, throwError } from 'rxjs';

let attempts = 0;
const flaky$ = defer(() => {
  attempts++;
  console.log('第', attempts, '次嘗試');
  return attempts < 3 ? throwError(() => new Error('503')) : of('OK');
});

flaky$.pipe(retry(2)).subscribe({ next: (v) => console.log('成功', v), error: (e) => console.log('放棄', e.message) });
// 第 1 次嘗試 → 第 2 次嘗試 → 第 3 次嘗試 → 成功 OK
// 如果改成 retry(1)，只會嘗試 2 次，最後印「放棄 503」
```

兩個關鍵點：

- **來源必須是「重新訂閱就會重新執行」的 cold。** 這就是基礎篇強調 `defer(() => fetch(...))` 的原因：`from(fetch(...))` 包的是同一個已經失敗的 Promise，重試永遠失敗。`HttpClient` 的 Observable 本身是 cold，可以直接 `retry`。
- **retry 的次數 n 是重試次數，不含第一次。**

## retry 設定物件：延遲與條件

直接 `retry(3)` 有兩個問題：伺服器正在崩潰時，馬上連打三次只會雪上加霜；4xx（404、422）重試也不會成功。7.x 的 `retry` 接受設定物件，`delay` 可以是函式，回傳要等多久（`timer`）或直接丟出錯誤：

```ts src/app/retry-transient.ts
// retry-transient.ts —— 只重試暫時性錯誤，並加上遞增延遲
import { HttpErrorResponse } from '@angular/common/http';
import { retry, throwError, timer, type MonoTypeOperatorFunction } from 'rxjs';

const isTransient = (err: unknown) =>
err instanceof HttpErrorResponse && (err.status === 0 || err.status >= 500);

// 自訂運算子：型別是「進出同型別」的 MonoTypeOperatorFunction
export const retryTransient = <T>(count = 2): MonoTypeOperatorFunction<T> =>
retry<T>({
  count,
  delay: (err, retryCount) => (isTransient(err) ? timer(retryCount * 500) : throwError(() => err)),
});
```

`delay` 的第二個參數 `retryCount` 從 1 開始（第 1 次重試 500ms、第 2 次 1000ms）。非暫時性錯誤時回傳 `throwError(() => err)`，`retry` 會立刻以那個錯誤結束，不再重試。

{% note danger %}
**不要對寫入請求重試**
`retry` 重新訂閱時會重新送出 POST。下單請求若逾時但伺服器其實已經建立訂單，重試就會重複下單。只對冪等（重複執行結果相同）的 GET 套用 `retry`；寫入要靠伺服器端的冪等鍵（idempotency key）或讓客服手動確認。
{% endnote %}

`retryWhen` 在 7 已棄用，改用 `retry` 的設定物件；舊文章裡看到 `retryWhen(errors => errors.pipe(delay(1000)))` 時，對應寫法是 `retry({ delay: 1000 })`。

### 解析：retry 與 catchError 的先後

```ts retry-then-catch.ts
// retry-then-catch.ts —— 先重試，最後才變成畫面狀態
import { catchError, of, retry } from 'rxjs';

orders.list().pipe(
  retry({ count: 2, delay: 500 }),
  catchError(() => of([])),
);
```

若顛倒成先 `catchError` 再 `retry`：錯誤已被換成 `of([])` 的成功值，`retry` 什麼都看不到。這也是後面 OrderDesk 完整載入狀態把 `retryTransient` 放最前面的原因。

## finalize：不論結果都要做的收尾

HTTP 篇的下單按鈕，成功與失敗兩個分支都要寫 `submitting.set(false)`，漏一個就卡在「送出中…」。`finalize(fn)` 在串流**結束時**（complete、error，或被退訂）都會執行 `fn`：

```ts order-form-finalize.ts
// order-form-finalize.ts（節錄）—— 用 finalize 收尾
import { finalize } from 'rxjs';

protected submit() {
  this.submitting.set(true);
  this.error.set(null);
  this.orders.create(draft).pipe(
    finalize(() => this.submitting.set(false)), // 成功、失敗、退訂都會執行一次
  ).subscribe({
    next: (o) => this.createdId.set(o.id),
    error: (e) => this.error.set(describeHttpError(e)),
  });
}
```

`finalize` 的回呼在訂閱收尾時才執行，順序上晚於 `next`／`error`／`complete` 的回呼；它沒有參數、不改變串流，也不處理錯誤，錯誤仍然會送到 `subscribe` 的 `error`。它是「清理」，對應基礎篇 teardown 的「結束時一定要做的事」。要放的位置通常貼近 `subscribe`；放在 `retry` 之前，則每次重試都會執行一次，通常不是你要的。

### Demo：finalize 與 retry 的位置

```ts finalize-position.ts
// finalize-position.ts —— finalize 放錯位置會被重試打多次
import { defer, finalize, of, retry, throwError } from 'rxjs';

let fins = 0;
let attempts = 0;
defer(() => {
  attempts++;
  return attempts < 3 ? throwError(() => new Error('x')) : of('ok');
}).pipe(
finalize(() => { fins++; console.log('finalize', fins); }), // 放在 retry 前：每次失敗／成功都算
retry(2),
).subscribe(console.log);
```

預期：`finalize` 會印多次（每次內層結束一次）。若把 `finalize` 移到 `retry` 之後，整段重試結束才印一次——解鎖按鈕通常要後者。

## throwError、EMPTY 在錯誤處理中的角色

基礎篇介紹過這兩個 Creation；在錯誤處理裡它們是 `catchError` 的回傳素材：

- `catchError(() => EMPTY)`：吞錯並安靜結束。
- `catchError(() => throwError(() => new DomainError(...)))`：換皮後繼續丟。
- `catchError(() => of(fallback))`：換成成功值。

選擇哪一種，是產品問題（使用者要不要知道失敗），不是語法問題。

# 接回 OrderDesk：完整的載入狀態

把 `retry`、`map`、`catchError`、`startWith` 組在一起時，順序怎麼排，才能把 HTTP 篇的三態載入狀態升級成「暫時性錯誤自動重試，其餘錯誤顯示給使用者」。

## 順序決定誰先處理

HTTP 篇的 `OrderListState` 只有 `map`、`catchError`、`startWith`。升級版加上 `retryTransient`（上一章）與一個 `tap` 做錯誤記錄：

```ts src/app/order-list-state.ts
// order-list-state.ts —— HTTP 篇版本的升級：重試、記錄、轉成三態
import { ChangeDetectionStrategy, Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, startWith, tap } from 'rxjs';
import { describeHttpError } from './http-error';
import type { Order } from './order-model';
import { OrderService } from './order.service';
import { retryTransient } from './retry-transient';

type LoadState =
| { kind: 'loading' }
| { kind: 'ok'; orders: readonly Order[] }
| { kind: 'error'; message: string };

@Component({
  selector: 'app-order-list-state',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @switch (state().kind) {
      @case ('loading') {
        <p>載入中…</p>
      }
      @case ('error') {
        <p role="alert">載入失敗</p>
      }
      @default {
        @for (o of ok(); track o.id) {
          <p>{{ o.id }}：{{ o.status }}</p>
        } @empty {
          <p>目前沒有訂單</p>
        }
      }
    }
  `,
})
export class OrderListState {
  readonly state = toSignal(
  inject(OrderService).list('placed').pipe(
    retryTransient(2), // 1. 先重試暫時性錯誤
    map((orders): LoadState => ({ kind: 'ok', orders: orders.filter((o) => o.status !== 'cancelled') })), // 2. 成功：濾掉已取消
    tap({ error: (e) => console.error('[OrderDesk] 載入訂單失敗', e) }), // 3. 記錄錯誤，但不處理
    catchError((err) => of({ kind: 'error', message: describeHttpError(err) } as LoadState)), // 4. 最後防線：錯誤變成資料
    startWith({ kind: 'loading' } as LoadState), // 5. 訂閱當下先送出載入中
  ),
  { initialValue: { kind: 'loading' } as LoadState },
  );

  protected readonly ok = computed(() => {
    const s = this.state();
    return s.kind === 'ok' ? s.orders : [];
  });
}
```

五個運算子的順序各有理由：

- **retryTransient 在最前面。** 它要拿到「原始的 HTTP 錯誤」才能判斷是不是暫時性；如果放在 `catchError` 之後，錯誤已被換成 `{ kind: 'error' }` 的值，`retry` 就看不到任何錯誤了。
- **tap 的 error 回呼在 catchError 之前。** 錯誤只經過 `tap` 看一眼並繼續往下，由 `catchError` 接手；放在 `catchError` 之後，就永遠看不到錯誤了。
- **catchError 靠後，當最後防線。** 它把所有殘留的錯誤變成 `{ kind: 'error' }`，所以 `toSignal` 讀值不會丟例外。
- **startWith 放在 retry 之後。** `startWith` 是重新訂閱時會再送一次的：如果它排在 `retry` 之前，每次重試都會再送一次「載入中」；放在後面，整條鏈對外只送一次。

這份寫法與 HTTP 篇的差異，在於暫時性錯誤（斷線、5xx）會重試兩次再放棄，使用者看到「載入失敗」前其實已經嘗試過三次；404、422 這類 4xx 則第一次就直接失敗。

{% mermaid graph TB %}
S["OrderService.list"] --> R["retryTransient"]
R --> M["map → kind ok"]
M --> T["tap error 記錄"]
T --> C["catchError → kind error"]
C --> W["startWith loading"]
W --> UI["toSignal → 模板"]
classDef op fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class R,M,T,C,W op
{% endmermaid %}

## 不要為了「畫面不壞」吞掉錯誤

最常見的反模式，是看到紅色錯誤就想用 `catchError(() => EMPTY)` 或 `of([])` 讓它消失：

```ts swallow.wrong.ts
// swallow.wrong.ts —— 錯：吞錯
orders.list().pipe(catchError(() => EMPTY)).subscribe((os) => render(os));
// 伺服器 500 → 不呼叫 render，畫面維持舊內容，沒有任何訊息；Sentry 也看不到
```

```ts swallow.ok.ts
// swallow.ok.ts —— 對：錯誤變成可顯示的狀態（與上一節 toLoadState 同一思路）
orders.list().pipe(
  map((data) => ({ kind: 'ok' as const, data })),
  catchError((err) => of({ kind: 'error' as const, message: describeHttpError(err) })),
  startWith({ kind: 'loading' as const }),
).subscribe((state) => render(state));
```

吞錯的代價是：**使用者看不到發生什麼事、你自己也看不到**。正確做法是三選一：變成明確的狀態資料（上面與上一節）、轉成領域錯誤丟下去讓更上層處理、或至少用 `tap({ error })` 先記錄再決定。需要全站一致的處理（例如 401 導回登入）放攔截器，不要散落在每條串流裡。

## 抽成可重用的 loadState 運算子

HTTP 篇曾把三態收成函式；本篇加上重試後，也可以收成自訂運算子：

```ts src/app/load-state.ts
// load-state.ts —— 把「重試 + 三態」收成運算子
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, startWith, tap, type Observable, type OperatorFunction } from 'rxjs';
import { retryTransient } from './retry-transient';

export type LoadState<T> =
| { kind: 'loading' }
| { kind: 'ok'; data: T }
| { kind: 'error'; message: string };

export const toLoadState = <T>(
describe: (err: unknown) => string,
): OperatorFunction<T, LoadState<T>> => (source) =>
source.pipe(
  retryTransient(2),
  map((data): LoadState<T> => ({ kind: 'ok', data })),
  tap({ error: (e) => console.error('[OrderDesk]', e) }),
  catchError((err) => of({ kind: 'error', message: describe(err) } as LoadState<T>)),
  startWith({ kind: 'loading' } as LoadState<T>),
);

export const loadSignal = <T>(source: Observable<T>, describe: (err: unknown) => string) =>
toSignal(source.pipe(toLoadState(describe)), { initialValue: { kind: 'loading' } as LoadState<T> });
```

解析：元件變得很薄——`readonly state = loadSignal(inject(OrderService).list('placed'), describeHttpError)`——重試與三態策略集中在一處，改延遲或重試次數不必翻每個頁面。

## 寫入請求：finalize 搭配，不要 retry

下單、改備註這類 POST／PATCH，錯誤處理與 GET 不同：

```ts order-create-pipe.ts
// order-create-pipe.ts —— 寫入：不重試，錯誤變訊息，finalize 解鎖
import { catchError, finalize, of, tap } from 'rxjs';

this.orders.create(draft).pipe(
  tap({ next: (o) => this.createdId.set(o.id) }),
  catchError((err) => {
  this.error.set(describeHttpError(err));
  return of(null);
}),
  finalize(() => this.submitting.set(false)),
).subscribe();
```

這裡用 `catchError` 把錯誤變成 `null`，是為了讓 `finalize` 之後的流程單純；也可以不 catch、只在 `subscribe({ error })` 處理，兩種都行，重點是不要套 `retryTransient`。

# 選擇與限制

面對一個資料流需求，什麼時候用哪個運算子、錯誤處理放哪一層，以及哪些事這篇的運算子做不到。

## 怎麼選

- **一對一轉換形狀** → `map`，回呼是純函式。
- **丟掉不需要的值** → `filter`，要縮窄型別就寫型別守衛；盡量放在昂貴運算之前。
- **只想看、不想改（記錄、除錯）** → `tap`，不要在裡面改共用狀態。
- **累計成狀態** → `scan`；一次性取最終結果則是 `reduce`（等 complete）。
- **錯誤要變成畫面狀態** → 最後一層 `catchError` 回傳 `of(…)` 的狀態值，搭配 `startWith` 的載入中。
- **失敗要重試** → 只對冪等的 GET，用 `retry` 設定物件加延遲，並放在 `catchError` 之前。
- **錯誤只是要記錄** → `tap({ error })`，再讓錯誤繼續往下流。
- **不論成功失敗都要收尾（解鎖按鈕、關掉 spinner）** → `finalize`，放在 `retry` 之後。
- **逐筆容錯或「每個請求獨立失敗」** → 錯誤變資料，或高階映射內層 `catchError`。
- **條件沒變不要重查** → `distinctUntilChanged`（時間類節流見組合與時間篇）。

## 不要期待什麼

- **catchError 不能讓出錯的串流繼續。** 它只換成另一條串流，原串流已經結束。
- **tap 不是副作用的安全區。** 它的例外會讓整條串流 error，要用 `try`／`catch` 保護你的副作用。
- **retry 不保證成功，也不會幫你分辨該不該重試。** 分辨靠你寫的 `delay` 函式。
- **finalize 不處理錯誤。** 它只保證會被執行。
- **運算子順序不能憑感覺排。** 排錯順序不會報編譯錯誤，只會讓重試失效、錯誤消失，或讓成本變高。
- **本篇沒有處理非同步轉換。** 在 `map` 裡呼叫 API 會得到 Observable 的 Observable，這是攤平運算子（`switchMap`、`concatMap` 等）存在的理由，見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。

## 運算子分類心智圖（本篇範圍）

{% mermaid graph TB %}
P["pipe 組裝"] --> T["轉換<br/>map / scan"]
P --> F["篩選<br/>filter / take / distinct"]
P --> S["副作用<br/>tap / finalize"]
P --> E["錯誤<br/>catchError / retry"]
T --> X["不在本篇：switchMap 等"]
classDef here fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef later fill:#fff3e0,stroke:#ef6c00,color:#e65100
class T,F,S,E,P here
class X later
{% endmermaid %}

## 版本與棄用（7.8.2）

本篇範例對照 RxJS 7.8.2 與 rxjs.dev 7.8 的文件。以下是 7.x 內的幾個棄用項，舊文章與舊專案很常見，搬到 7.8.2 時要注意：

- `retryWhen`、`repeatWhen`：棄用，分別改用 `retry({ delay })`、`repeat({ delay })`。
- `throwError(err)`：棄用，改用 `throwError(() => err)`。
- `toPromise()`：棄用，改用 `firstValueFrom`／`lastValueFrom`（基礎篇）。
- `'rxjs/operators'` 匯入路徑：自 7.2 起棄用，運算子改由 `'rxjs'` 匯入。
- `subscribe(next, error, complete)` 位置參數：棄用，用物件形式。
- `pluck`：棄用，改 `map`。
- 補丁運算子鏈式呼叫（RxJS 5）：已移除，只有 `pipe`。

RxJS 8、9 的 API 差異不在本篇範圍；升級前請查官方的遷移指南，不要只靠這篇判斷。

{% blockquote RxJS https://rxjs.dev/deprecations/to-promise %}{% endblockquote %}

{% blockquote RxJS https://rxjs.dev/api/index/function/catchError %}{% endblockquote %}

RxJS 是純 JavaScript 函式庫，沒有特別的瀏覽器 API 門檻，所以本篇不附 caniuse；實際的支援範圍取決於你的建置目標。Angular 22.2.7 專案內建的 RxJS 為 7.x 線，與本篇鎖定版本一致。

## 回查時優先看

- `pipe` 懶組裝、值逐個穿越；`filter`→`map` 與 `map`→`filter` 的呼叫次數差。
- `catchError` 無法續傳上游後續值；`retry(n)` 次數語意；`finalize` 相對 `retry` 的觸發次數；`startWith` 放在 `retry` 前後的差異。
- 故意回 500／404 時的重試次數、按鈕解鎖是否只發生一次、吞掉錯誤後 Sentry／Console 是否真的安靜。

## 系列位置

- 上一篇：{% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}
- 下一篇：{% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}（`switchMap` 家族）
- 相關：{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}、{% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}、{% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}、{% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}

{% note default %}
**下一篇預告**
本篇的運算子都是「一個值進、零或一個值出」。一旦 `map` 裡要回傳另一個 Observable（再打一支 API），你就會得到「高階 Observable」。下一篇專門處理怎麼把它攤平，以及搜尋框、下單按鈕該選 `switchMap` 還是 `exhaustMap`。
{% endnote %}

# 機制深挖：pipe 內部與通知種類

`next`／`error`／`complete` 三種通知在運算子之間怎麼傳遞；為什麼有的運算子「只動 next」；以及自訂運算子最少要寫哪些樣板才不會漏退訂。

## 三種通知，三種責任

每個運算子訂閱上游時，本質上都在轉發三種通知。差別只在「碰到 next 要不要變形」：

- `map`／`filter`／`scan`：主要改寫 `next`；`error`／`complete` 原樣轉發（`filter` 可能少轉發某些 next）。
- `tap`：三種都可以「看」，但預設不改內容。
- `catchError`：攔截 `error`，改成另一條串流的通知；成功路徑的 next／complete 仍來自上游（直到 error 發生前）。
- `finalize`：不改通知內容，只在訂閱結束時跑副作用。
- `retry`：攔截 `error`，決定要不要重新訂閱上游；成功後的 next 來自新的那一次執行。

```ts notification-forward.ts
// notification-forward.ts —— 用 tap 看三種通知是否都被轉發
import { of, throwError, map, tap, catchError } from 'rxjs';

of(1, 2).pipe(
  tap({ next: (v) => console.log('A next', v), complete: () => console.log('A complete') }),
  map((n) => n * 10),
  tap({ next: (v) => console.log('B next', v), complete: () => console.log('B complete') }),
).subscribe();

throwError(() => new Error('boom')).pipe(
  tap({ error: (e) => console.log('C saw', (e as Error).message) }),
  catchError(() => of('備援')),
  tap({ next: (v) => console.log('D next', v), complete: () => console.log('D complete') }),
).subscribe();
```

預期：第一段 A／B 都看到 next 與 complete；第二段 C 看到 error，D 看到備援值與 complete（不再是 error）。這驗證了「`catchError` 之後下游活在新世界」。

## 自訂運算子的最小正確樣板

基礎篇給過觀念形狀；這裡寫一個「過濾已取消訂單」的可重用運算子，並強調退訂：

```ts src/app/operators/only-active-orders.ts
// only-active-orders.ts —— 自訂運算子：過濾 cancelled
import { filter, type MonoTypeOperatorFunction } from 'rxjs';
import type { Order } from '../order-model';

export const onlyActiveOrders = (): MonoTypeOperatorFunction<Order> =>
filter((o) => o.status !== 'cancelled');
```

若你要自己 `new Observable` 包一層（例如加 log），記得退訂上游：

```ts tap-once.ts
// tap-once.ts —— 手寫運算子時的退訂樣板
import { Observable, type MonoTypeOperatorFunction } from 'rxjs';

export const logIds = <T extends { id: string }>(): MonoTypeOperatorFunction<T> =>
(source) =>
new Observable<T>((subscriber) => {
  const sub = source.subscribe({
    next: (v) => {
      console.debug('[OrderDesk]', v.id);
      subscriber.next(v);
    },
    error: (e) => subscriber.error(e),
    complete: () => subscriber.complete(),
  });
  return () => sub.unsubscribe();
});
```

解析：漏了 `return () => sub.unsubscribe()`，外層退訂時上游（例如 `interval`）不會停——這和基礎篇洩漏是同一類 bug，只是藏在運算子裡更難查。

## 高階 Observable 預告（本篇停在邊界）

```ts higher-order-preview.ts
// higher-order-preview.ts —— map 回傳 Observable 會變成「流的流」
import { Subject, map } from 'rxjs';
import { OrderService } from './order.service';

const refresh$ = new Subject<void>(); // 示意：重新整理按鈕
const orders = inject(OrderService); // 示意
const nested$ = refresh$.pipe(
  map(() => orders.list('placed')), // Observable<Observable<Order[]>>
);
```

訂閱 `nested$` 時，`next` 收到的是內層 Observable，不會自動訂閱它。要把內層攤平，需要 `switchMap` 等——那是下一篇的主題。本篇所有運算子都保證：**輸出仍然是「值的流」，不是「流的流」。**

# 更多轉換與聚合 Demo

開場用過的 `scan` 之外，OrderDesk 還常碰到哪些「同步轉換」場景；每個場景走完觀念 → Demo → 解析。

## 金額加總：scan 做即時小計

客服在「快速加購」面板勾選商品，每次勾選都要更新小計。來源是 `skuToggle$`（每次推一個 `{ sku, price, selected }`）：

```ts cart-subtotal.ts
// cart-subtotal.ts —— scan 維護 Map，再 map 成小計
import { Subject, map, scan } from 'rxjs';

type Toggle = { readonly sku: string; readonly price: number; readonly selected: boolean };

const skuToggle$ = new Subject<Toggle>();

const subtotal$ = skuToggle$.pipe(
  scan((cart, t) => {
  const next = new Map(cart);
  if (t.selected) next.set(t.sku, t.price);
  else next.delete(t.sku);
  return next;
  }, new Map<string, number>()),
  map((cart) => [...cart.values()].reduce((s, p) => s + p, 0)),
);

subtotal$.subscribe((n) => console.log('小計', n));
skuToggle$.next({ sku: 'TEA-001', price: 120, selected: true });
skuToggle$.next({ sku: 'TEA-002', price: 80, selected: true });
skuToggle$.next({ sku: 'TEA-001', price: 120, selected: false });
```

預期：`小計 120` → `小計 200` → `小計 80`。解析：`scan` 的 seed 是空 `Map`；每次推送都回傳**新的** Map，避免 mutation 害其他訂閱者看到半改狀態。最後的 `map` 才把結構收成數字給 UI。

## 狀態機：用 scan 表達訂單列操作

```ts order-list-reducer.ts
// order-list-reducer.ts —— 事件進、列表出（仍是同步 scan）
import { Subject, scan } from 'rxjs';
import type { Order } from './order-model';

type ListEvent =
| { type: 'reset'; orders: readonly Order[] }
| { type: 'upsert'; order: Order }
| { type: 'remove'; id: string };

const events$ = new Subject<ListEvent>();

const list$ = events$.pipe(
  scan((orders, ev) => {
  switch (ev.type) {
    case 'reset':
    return ev.orders;
    case 'upsert': {
      const i = orders.findIndex((o) => o.id === ev.order.id);
      if (i < 0) return [...orders, ev.order];
      const copy = orders.slice();
      copy[i] = ev.order;
      return copy;
    }
    case 'remove':
    return orders.filter((o) => o.id !== ev.id);
  }
  }, [] as readonly Order[]),
);
```

觀念：這已經接近「小型 reducer」。Angular 22 若狀態只給模板用，signal＋方法可能更直接；一旦事件源是 WebSocket／多個元件合流，把事件推進 `Subject` 再 `scan` 很合適。完整狀態庫見後續 NgRx 路線，本篇只示範運算子能撐到哪。

## pairwise：比較「上一筆與這一筆」

客服修改運費時，要提示「從多少改到多少」：

```ts pairwise-shipping.ts
// pairwise-shipping.ts —— pairwise 需要先有兩個值
import { of, pairwise, map } from 'rxjs';

of(80, 0, 0, 60).pipe(
  pairwise(),
  map(([prev, curr]) => ({ prev, curr, changed: prev !== curr })),
).subscribe((x) => console.log(x));
```

預期三筆：`80→0`、`0→0`、`0→60`。解析：第一個 `80` 單獨出現時不會 next；這和 `distinctUntilChanged` 不同——`pairwise` 保留連續配對，即使值相同也推送。若只關心變化，可再 `filter((x) => x.changed)`。

## bufferCount：每 N 筆成批

匯出稽核 log 時，希望每 3 筆訂單編號打一次批次 API（真正打 API 仍要高階映射；這裡只做組批）：

```ts buffer-order-ids.ts
// buffer-order-ids.ts —— 每 3 個 id 成一批
import { from, bufferCount } from 'rxjs';

from(['A', 'B', 'C', 'D', 'E']).pipe(bufferCount(3)).subscribe((batch) => console.log(batch));
// ['A','B','C'] → ['D','E']（最後不足也會在 complete 時送出）
```

解析：`bufferCount` 會改變「推送次數與值的形狀」（陣列），但仍是同步轉換家族；不要和 `bufferTime`（時間窗，屬時間類）搞混。

## withIndex：map 的第二參數

```ts map-index.ts
// map-index.ts —— project 的 index 從 0 起算
import { of, map } from 'rxjs';

of('ORD-1', 'ORD-2', 'ORD-3').pipe(
  map((id, index) => `${index + 1}. ${id}`),
).subscribe(console.log);
```

用途：列表加序號、略過第一筆（搭配 `filter((_, i) => i > 0)`）。注意：cold 來源每次訂閱 index 都從 0 重算。

# 錯誤處理進階場景

除了「換成備援／重試／收尾」，OrderDesk 還會碰到哪些錯誤形狀，以及不該用本篇運算子硬解的邊界。

## 部分失敗：列表 200、其中一筆欄位壞掉

HTTP 層回 200，但某一筆缺 `items`。這不是 `HttpErrorResponse`，`retry` 也救不了。

```ts partial-bad-item.ts
// partial-bad-item.ts —— 在 map 裡防禦，不要讓一筆壞資料拆掉整表
import { map } from 'rxjs';
import type { Order } from './order-model';

const safeTotal = (o: Order): number => {
  if (!Array.isArray(o.items)) return 0;
  return o.items.reduce((s, i) => s + (Number(i.price) || 0) * (Number(i.qty) || 0), 0);
};

orders.list().pipe(
  map((list) => list.map((o) => ({ id: o.id, total: safeTotal(o) }))),
);
```

解析：執行期資料品質要用邊界驗證（TypeScript 上線篇的 schema）；運算子層能做的是「壞欄位不要 throw」。一旦 `map` throw，整次列表載入就進 `catchError`，使用者看到整頁失敗，而不是「一筆顯示 0」。

## 超時：timeout 運算子

```ts timeout-list.ts
// timeout-list.ts —— 超過 5 秒當失敗（可再接 retry／catchError）
import { timeout, catchError, of } from 'rxjs';

orders.list().pipe(
  timeout({ first: 5000 }),
  catchError((err) => of({ kind: 'error' as const, message: '載入逾時' })),
);
```

觀念：`timeout` 把「太慢」變成 error 通知，之後才能進本篇的錯誤工具。細節參數（`each`／`with`）請查 7.8 文件；這裡只建立「超時也是 error」的位置。

## 重複訂閱與錯誤：cold 讓 retry 有意義

再對一次基礎篇的結論，用運算子語言重講：

```ts retry-needs-cold.ts
// retry-needs-cold.ts —— 積極 Promise 讓 retry 失效
import { defer, from, retry } from 'rxjs';

const boom = Promise.reject(new Error('fail'));

from(boom).pipe(retry(2)); // 錯：重試同一個 rejected Promise
defer(() => Promise.reject(new Error('fail'))).pipe(retry(2)); // 對：每次新的 Promise
```

OrderDesk 實務：永遠優先 `HttpClient`（已是 cold）。自己包 `fetch` 時用 `defer` 或基礎篇的 `AbortController` 版。

## 多個 catchError 串接

```ts multi-catch.ts
// multi-catch.ts —— 內層處理特定錯誤，外層當保底
import { catchError, throwError, of, map } from 'rxjs';
import { HttpErrorResponse } from '@angular/common/http';

orders.list().pipe(
  map((list) => list),
  catchError((err) => {
  if (err instanceof HttpErrorResponse && err.status === 404) {
    return of([]); // 404 當空列表
  }
  return throwError(() => err); // 其他錯誤繼續丟
}),
  catchError((err) => of({ kind: 'error' as const, message: String(err) })), // 保底
);
```

解析：第一個 `catchError` 可以選擇「處理或再丟」；再丟之後第二個才接得到。這比一個巨大的 `if/else` 更好測，但也不要疊太多層——通常「特定錯誤處理＋最終變狀態」兩層就夠。

# 常見錯誤與對照

把運算子篇最常踩的坑收成錯／對清單，方便回查。

## 在 map 裡改傳入物件

```ts mutate-in-map.wrong.ts
// mutate-in-map.wrong.ts —— 錯
map((o: Order) => { o.status = 'shipped'; return o; })
```

對：`map((o) => ({ ...o, status: 'shipped' as const }))`。

## 用 tap 取代 map

```ts tap-as-map.wrong.ts
// tap-as-map.wrong.ts —— 錯：tap 的回傳值被忽略
tap((o: Order) => ({ ...o, label: o.id }))
```

對：改 `map`。`tap` 再怎麼 return 都不會改變下游值。

## catchError 吞成空陣列當成功

```ts empty-as-success.wrong.ts
// empty-as-success.wrong.ts —— 錯：UI 顯示「沒有訂單」
catchError(() => of([]))
```

對：三態 `{ kind: 'error' }`，或至少 `tap({ error })` 記錄。

## retry 包住 POST

```ts retry-post.wrong.ts
// retry-post.wrong.ts —— 錯：可能重複下單
orders.create(draft).pipe(retry(2))
```

對：只對 GET／冪等請求重試；POST 用手動「再試一次」按鈕。

## startWith 放在 retry 前面

症狀：每次重試畫面閃回「載入中」。對：`startWith` 放在 `retry`／`catchError` 之後（見 OrderDesk 完整載入狀態章）。

## subscribe 裡寫完整業務管道

```ts business-in-subscribe.wrong.ts
// business-in-subscribe.wrong.ts —— 錯：又回到開場痛點
changed$.subscribe((o) => {
  if (o.status !== 'placed') return;
  const row = toRow(o);
  ...
});
```

對：`pipe(filter, map, scan)` 後再訂閱（或 `toSignal`）。

## 忽略 TypeScript 的 Observable\<Observable\<T\>\>

編譯器若推成巢狀 Observable，不要用 `as any` 消掉。那是在提醒你：該換高階映射了。

# 跟陣列方法、Promise 鏈怎麼選

什麼時候根本不該上 RxJS 運算子，什麼時候值得。

## 已經是陣列、只做一次同步轉換

```ts array-not-rxjs.ts
// array-not-rxjs.ts —— 對：普通陣列方法就好
const rows = orders
  .filter((o) => o.status === 'placed')
  .map(toRow)
  .slice(0, 5);
```

不要為了「統一風格」把已經在記憶體裡的陣列先 `from` 再 `pipe`，除非後續真的要接時間／取消／與其他流合併。

## 只要一次 HTTP 且呼叫端是 async 函式

```ts await-once.ts
// await-once.ts —— 可用 firstValueFrom；運算子仍可在轉之前 pipe
import { firstValueFrom } from 'rxjs';

const list = await firstValueFrom(
orders.list('placed').pipe(retryTransient(1), map((xs) => xs.filter((o) => o.status === 'placed'))),
);
```

觀念：運算子在 Observable 世界處理重試與轉換；邊界再用 `firstValueFrom` 進 `async`／`await`。不要先 `firstValueFrom` 再自己寫 for 迴圈重試。

## 事件流、要取消、要合併

這才是 RxJS 主場：搜尋框、輪詢、WebSocket、多個表單控件合流。運算子篇給你轉換與錯誤；時間與合併見後續篇章。

## 條件式結論

- 同步、有限、已在手邊的資料 → 陣列方法。
- 一次非同步＋要重試／三態 → Observable 運算子，畫面用 `toSignal`。
- 多次事件＋取消競態 → 高階映射（下一篇）。
- 多個來源對齊時間 → 組合與時間篇。
- 多個訂閱者共用一次 HTTP → 多播篇。

# 回到即時訂單列：完整可跑組合

本篇把開場的 `recentRows$` 與錯誤處理、除錯用 `tap` 收成一版「可上看板」的組合（仍用 Subject 模擬 WebSocket）。

```ts order-feed.full.ts
// order-feed.full.ts —— 篩選、轉換、累計、記錄、保底
import { Subject, catchError, filter, map, of, scan, tap } from 'rxjs';
import type { Order } from './order-model';

export interface OrderRow {
  readonly id: string;
  readonly total: number;
  readonly itemCount: number;
}

const toRow = (o: Order): OrderRow => ({
  id: o.id,
  total: o.items.reduce((sum, i) => sum + i.price * i.qty, 0),
  itemCount: o.items.length,
});

export const changed$ = new Subject<Order>();

export const recentRows$ = changed$.pipe(
  tap({ next: (o) => console.debug('[feed]', o.id, o.status) }),
  filter((o) => o.status === 'placed'),
  map(toRow),
  scan((rows, row) => [row, ...rows].slice(0, 5), [] as readonly OrderRow[]),
  tap({ error: (e) => console.error('[feed] stream error', e) }),
  catchError(() => of([] as readonly OrderRow[])), // 保底：壞掉時顯示空清單＋上面已 log
);

recentRows$.subscribe((rows) => console.log('UI rows', rows.map((r) => r.id)));
```

手動推送驗證：

```ts order-feed.full.drive.ts
// order-feed.full.drive.ts —— 驅動上面的 changed$
changed$.next({ id: 'A-1', status: 'placed', items: [{ sku: 'T', name: '茶', price: 100, qty: 2 }] });
changed$.next({ id: 'A-2', status: 'cancelled', items: [] });
changed$.next({ id: 'A-3', status: 'placed', items: [{ sku: 'C', name: '杯', price: 50, qty: 1 }] });
```

預期 UI rows：先 `['A-1']`，A-2 被濾掉，再 `['A-3','A-1']`。若在 `toRow` 故意 throw，會先看到 `[feed] stream error`，再收到空陣列——這是「記錄＋保底」策略；若你希望畫面顯示錯誤橫幅，改成三態而不是 `of([])`。

# 練習級對照：同一需求三種深度

同一句產品需求，用「subscribe 堆邏輯／運算子／再加錯誤策略」三種深度會長什麼樣，方便你對照重構。

## 需求

「WebSocket 推來的訂單異動，只顯示待出貨（placed），列出資訊，保留最近五筆；解析失敗時不要讓整條流死掉。」

## 深度一：全在 subscribe（錯）

見開場 `order-feed.wrong.ts`。無法重用、無法單測轉換、錯誤只能掛在最終 subscribe。

## 深度二：運算子但錯誤會致命（勉強）

```ts order-feed.fragile.ts
// order-feed.fragile.ts —— 勉強：pipe 了，但 map throw 會拆流
changed$.pipe(
  filter((o) => o.status === 'placed'),
  map(toRow), // toRow 若 throw，整條死
  scan((rows, row) => [row, ...rows].slice(0, 5), [] as readonly OrderRow[]),
);
```

## 深度三：運算子＋錯誤變資料或保底（對）

見 `order-feed.full.ts`，或把 `toRow` 包成安全版本回傳 `OrderRow | null` 再 `filter((r): r is OrderRow => r !== null)`。

條件：要給其他畫面重用「只含 placed 的流」→ 至少深度二；要上線給客服用 → 深度三。

# 閱讀路線與自測

## 本篇之後怎麼讀

1. {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}：搜尋框、下單、批次的攤平策略。
2. {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}：多個流對齊、防抖。
3. {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}：分類快取與 Subject 深挖。
4. {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}：跟 signal 的邊界。

上游若對 cold／訂閱／退訂不熟，先回 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}；HTTP 三態的起源見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}。

## 自測清單

1. `of(1,2).pipe(tap(...), map(...))` 組裝時不應有 tap 輸出；訂閱後才有。
2. 三筆訂單兩筆 placed：`filter→map` 與 `map→filter` 的轉換呼叫次數不同。
3. `JSON.parse` 中段失敗：無 `catchError` 時後續值消失；有 `catchError(() => of(x))` 時仍看不到後續上游值。
4. `retry(2)` 搭配前兩次失敗的 `defer`：共三次嘗試。
5. `finalize` 在 `retry` 前／後：觸發次數不同。
6. 寫入請求不要套 `retryTransient`。

{% mermaid graph LR %}
F["foundations"] --> O["operators<br/>本篇"]
O --> H["higher-order"]
H --> C["combination-timing"]
C --> S["subjects-share"]
S --> A["angular"]
classDef here fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class O here
{% endmermaid %}


# 把 HTTP 篇與本篇對齊的觀察點

你若已經讀過 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}，本篇哪些段落是在「升級」那裡留下的簡化版；對照看可以少走冤枉路。

## HTTP 篇寫過、本篇加深的點

- 三態 `loading`／`ok`／`error`：HTTP 篇用 `map`＋`catchError`＋`startWith`；本篇加上 `retryTransient` 與 `tap` 記錄，並強調順序。
- `catchError(() => of([]))` 的危險：HTTP 篇已警告「空列表假裝成功」；本篇用吞錯範例與三態對照再次釘死。
- **cold 與重試**：HTTP 篇證明訂閱兩次送兩次請求；本篇用它解釋為什麼 `retry` 必須搭配 cold／`defer`。
- 寫入與 `finalize`：HTTP 篇下單按鈕兩邊設 `submitting`；本篇收成 `finalize`，並示範它和 `retry` 的相對位置。

## HTTP 篇刻意沒寫、本篇仍不寫的點

- `switchMap` 取消前一次請求：搜尋框、連點重新整理 → {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。
- 兩個 `async` pipe 共用一次請求：→ {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}。
- **攔截器裡做 refresh token**：屬 HTTP／資安流程，不是運算子教學核心；錯誤仍是 error 通知，處理位置在攔截器或 `catchError`。

## 對照練習

打開 HTTP 篇的 `OrderListState`，依本篇順序改成：

1. 最前插入 `retryTransient(2)`。
2. `catchError` 前加 `tap({ error })`。
3. 確認 `startWith` 仍在最後。
4. 用 DevTools 把 API mock 成先 503 兩次再 200，看是否第三次成功且「載入中」不要閃三次。

若第 4 步「載入中」閃三次，回頭檢查 `startWith` 是否被挪到 `retry` 前面。

# 運算子測試怎麼想（不寫完整測試床）

沒有跑 marble 測試時，你至少可以用哪些觀察證明運算子行為；以及什麼時候才值得上 `TestScheduler`。

## 不用測試框架也能做的證明

- **呼叫次數**：像 `operator-order.ts` 用外層計數器，證明順序影響成本。
- **輸出序列**：把 `next` 收到的值推進陣列，最後比對期望序列。
- **完成與否**：訂閱物件同時記 `completed`／`errored` 旗標。
- **重試次數**：`defer` 裡累加 `attempts`，對 `retry(n)` 的語意。

```ts assert-pipe.ts
// assert-pipe.ts —— 最小手寫斷言（示意）
import { from, filter, map } from 'rxjs';

const seen: string[] = [];
from([
  { id: 'A-1', status: 'placed' as const, items: [] },
  { id: 'A-2', status: 'cancelled' as const, items: [] },
]).pipe(
filter((o) => o.status === 'placed'),
map((o) => o.id),
).subscribe({
  next: (id) => seen.push(id),
  complete: () => {
    if (seen.join(',') !== 'A-1') throw new Error('unexpected ' + seen);
    console.log('ok');
  },
});
```

## 什麼時候上 TestScheduler／marble

- 行為依賴時間（`debounceTime`、`delay`、`timeout`）且要用虛擬時間穩定斷言。
- 要測高階映射的訂閱／退訂時序。

本篇的 `map`／`filter`／`catchError` 多數可同步測完，不必先學 marble。時間類測試留到 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}。

{% note info %}
**本站政策提醒**
我不會替你執行 `pnpm`／測試指令；把上面的 `assert-pipe.ts` 貼進你的專案自行跑即可。
{% endnote %}

# 決策表：看到需求就選運算子

本篇把「怎麼選」再壓成更短的條件句，方便你回查。每條都假設你已在 `pipe` 裡、且來源是 Observable。

## 轉換與篩選

- 要改形狀、次數不變 → `map`
- 要丟棄某些值 → `filter`
- 要累積成新狀態且每次更新 UI → `scan`
- 只要最終彙總且來源會 complete → `reduce`
- 只要前 N 個 → `take(N)`；只要第一個 → `first()` 或 `take(1)`（注意空流差異）
- 連續重複值不要 → `distinctUntilChanged`
- 訂閱立刻要佔位值 → `startWith`
- 空完成要補值 → `defaultIfEmpty`
- 只想記錄 → `tap`

## 錯誤與收尾

- 暫時性失敗、冪等讀取 → `retry({ count, delay })` 在前
- 最終要讓 UI 可渲染 → `catchError` 變成狀態資料
- 解鎖按鈕／關 spinner → `finalize` 在 `retry` 後
- 一筆壞資料不要拆整流 → 錯誤變資料（結果型別），不要依賴外層 `catchError` 續傳
- 寫入失敗 → 不要 `retry`；`catchError` 或 `subscribe.error`＋`finalize`

## 明確不選本篇運算子的訊號

- 需求句裡出現「取消上一筆請求」「排隊執行」「同時多筆 in-flight」→ 高階映射
- 「三個表單控件任一變動就重查」→ `combineLatest`（組合篇）
- 「輸入停 300ms 再查」→ `debounceTime`（組合篇）
- 「多個畫面共用一次 GET」→ `shareReplay`（多播篇）


# 收束：一條訂單列表管線的閱讀方式

當你在專案裡看到一長串 `pipe(...)`，要怎麼由左到右讀，才不會被運算子名稱嚇到；以及如何判斷「這條管線缺了什麼」。

## 由左到右問四個問題

1. **來源是誰？** `HttpClient`、`Subject`、`timer`、還是 `combineLatest`？來源決定 cold／hot 與能不能 `retry`。
2. **成功路徑做了哪些變形？** `filter`／`map`／`scan` 通常屬成功路徑；它們預設不處理錯誤。
3. **失敗時誰先接手？** 有沒有 `retry`？`catchError` 在哪一層？有沒有 `tap({ error })` 留紀錄？
4. **結束時要清理什麼？** `finalize`、自動 complete 的 `take`、或 Angular 的 `toSignal`／`takeUntilDestroyed`。

用本篇的 `order-list-state.ts` 對答：來源是 `OrderService.list`（cold HTTP）；成功路徑 `map` 成 `kind: 'ok'`；失敗先 `retryTransient` 再 `tap` 記錄，最後 `catchError` 成 `kind: 'error'`；`startWith` 提供載入中；訂閱交給 `toSignal` 管理。

## 管線過長時怎麼拆

當 `pipe` 超過五、六個運算子，閱讀成本會上升。拆法有三種，優先由上到下：

- **抽純函式**：`map(toView)` 的 `toView` 獨立可測。
- **抽自訂運算子**：`retryTransient`、`toLoadState` 這種「帶策略」的片段。
- **拆成中間具名流**：`const placed$ = changed$.pipe(filter(...))`，再對 `placed$` 做後續，讓其他畫面也能訂閱 `placed$`。

不要為了「看起來比較短」而把邏輯塞回 `subscribe`；那是開場已經否定的方向。

## 與基礎篇的分工再講一次

基礎篇負責「流如何存在與結束」：合約、退訂、cold／hot、Creation、Subject 封裝。本篇負責「流如何被加工與如何失敗」：`pipe`、同步轉換、錯誤通知、重試與收尾。兩邊交界處是 `defer`／cold 讓 `retry` 有意義，以及 `finalize` 對應 teardown 的「結束一定做」。

若你讀完本篇仍會在 `subscribe` 裡寫 `if` 篩選，請把開場的錯／勉強／正確再對一次：運算子不是語法糖，是為了讓「篩選後的流」成為可以傳遞的值。

## 上線前的三條紅線

- **不要對非冪等寫入自動重試。** 客服重複下單的成本高於多按一次按鈕。
- **不要用空陣列或 EMPTY 默默吞掉失敗。** 看板會讓客服在「看似正常」的空白狀態下做出錯誤決策。
- 不要在 `tap`／`map` 裡偷偷改共用物件。hot 串流與多個訂閱者會把狀態污染放大成「只有某條路徑才出現」的鬼打牆。

這三條紅線與 Angular、RxJS 版本無關；換到 8／9 也一樣成立。版本升級可以改 API 形狀，但改不了訂單領域的業務後果。

若 Console 出現毫秒級時序差異，以自己的實測為準；相對順序（誰先 complete、retry 幾次）不應翻盤。

# 專有名詞中英對照

## 機制深挖：pipe 內部與通知種類

- 通知（notification）：`next`／`error`／`complete` 三種訊息。
- 轉發（forwarding）：運算子把上游通知往下游送。

## 更多轉換與聚合 Demo

- 成對（pairwise）：把連續兩個值配成元組。
- 緩衝計數（bufferCount）：每 N 個值收成一陣列。

## 錯誤處理進階場景

- 逾時（timeout）：超過時限就把串流變成 error。
- 部分失敗（partial failure）：整體成功但單筆資料損壞。

## 跟陣列方法、Promise 鏈怎麼選

- 邊界轉換（boundary conversion）：在 Observable 與 Promise／陣列世界之間切換的時機。



## 為什麼需要運算子

- 運算子（operator）：吃進一個 Observable、回傳新 Observable 的函式，不修改原本那個。
- 管線（pipe）：把多個運算子由左到右串起來的方法。
- 純函式（pure function）：相同輸入必得相同輸出，且不產生副作用的函式。
- 累計（scan）：像 `reduce`，但每次累計都推送一次中間結果。
- 攤平（flattening）：把「回傳 Observable 的 Observable」展開成單一串流，例如 `switchMap`。

## 轉換與篩選

- 對應（map）：一對一轉換每個值。
- 篩選（filter）：只放行符合條件的值。
- 型別守衛（type predicate）：形如 `o is PlacedOrder` 的回傳型別，讓編譯器縮窄型別。
- 觀察（tap）：對每個通知執行副作用，值原樣往下傳。
- 副作用（side effect）：影響函式以外世界的行為，例如寫入、記錄、請求。
- 不重複（distinctUntilChanged）：與上一個值相同就不往下推。
- 起始值（startWith）：訂閱時先推送的初始值。
- 預設值（defaultIfEmpty）：上游空完成時補上的值。

## Error Handling

- 錯誤通知（error notification）：終止串流的通知，不是從 `subscribe` 呼叫丟出的例外。
- 錯誤接手（catchError）：接住上游錯誤，回傳另一條串流取代它。
- 備援值（fallback value）：失敗時用來取代結果的預設值。
- 重試（retry）：上游失敗後重新訂閱。
- 退避（backoff）：重試之間的延遲逐次拉長。
- 暫時性錯誤（transient error）：斷線、5xx 這類稍後重試可能成功的錯誤。
- 冪等（idempotent）：重複執行與只執行一次，結果相同。
- 收尾（finalize）：串流結束（完成、失敗、退訂）時一定會執行的回呼。
- 自訂運算子（custom operator）：自己寫的 `OperatorFunction`，用 `pipe` 組進串流。
- 單型運算子（MonoTypeOperatorFunction）：進出型別相同的運算子，例如 `retry`。

## 接回 OrderDesk：完整的載入狀態

- 載入狀態（load state）：用 `loading`／`ok`／`error` 表達非同步結果的資料形狀。
- 結果型別（result type）：把成功與失敗都放進同一種值裡，避免串流 error。
