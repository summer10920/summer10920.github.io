---
title: 'RxJS 7.8.2 組合與時間：combineLatest、forkJoin、debounceTime 與 distinctUntilChanged'
categories:
  - 前端
  - Angular
tag:
  - RxJS
  - Angular
date: 2027-03-01 12:00:00
updated: 2027-03-01 12:00:00
---

![](assets/images/banner/angular.png)

RxJS 7.8.2 系列的組合與時間篇：OrderDesk 的訂單篩選表單要把狀態、排序、關鍵字三個來源合成一次查詢，訂單詳情頁要同時等四個請求都回來，搜尋框則要在使用者停手之後才送出請求。閱讀順序：combineLatest 與篩選表單 → withLatestFrom／zip／merge 對照 → forkJoin 與並行初始化 → debounceTime 與 distinctUntilChanged → 時間類兄弟運算子 → 怎麼選 → 版本與名詞。

<!-- more -->

上一篇 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %} 處理的是「一個外層事件對應一次非同步工作」；這篇處理的是「多個流之間的關係」與「事件在時間上的疏密」。範例沿用上一篇的 OrderDesk 領域與 `sim.ts`（`log`、`at`、`call` 三個工具函式），本篇不重貼完整檔；沒讀過的話先看那篇的「模擬用的工具函式」。系列起點是 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}，運算子與錯誤處理在 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}，多播在 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}，Angular 邊界在 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。

{% note info %}
**範例的跑法**
本篇鎖定 RxJS 7.8.2。依賴 `sim.ts` 的示範檔可存成同名檔用 `tsx` 或 `ts-node` 跑；毫秒數依時序標註，實跑會有幾 ms 誤差，先後順序不變。標了 Angular 的區塊假設 Angular 22 的 standalone 元件與 `inject()`。運算子行為對照 [rxjs.dev](https://rxjs.dev) 的 API 文件與 marble 測試指南；棄用項目以 7.x 的 deprecations 為準。
{% endnote %}

{% note info %}
**兩大類問題先分開**
組合類處理「多條流的值要怎麼對在一起」；時間類處理「同一條流的值要不要現在放行」。搜尋框常兩類都要：`debounceTime`／`distinctUntilChanged` 負責疏密，`switchMap`（上一篇）負責取消。先分清你卡的是哪一類，比較不會把 `combineLatest` 拿去當防抖用。
{% endnote %}

# 組合：combineLatest 與篩選表單

多個各自獨立變動的來源，怎麼合成「任何一個變了就用最新的一組值重算」；以及 `combineLatest` 兩個最常讓人卡住的地方——一開始不發值、同步連動時多發一次。

## OrderDesk 篩選表單的需求

OrderDesk 的訂單列表上方有三個篩選條件：訂單狀態（全部、草稿、待出貨、已出貨、已取消）、排序（最新、金額）、關鍵字。列表要「任何一個條件變動就重新查詢」，而且畫面一打開就要有第一次結果。

三個條件是三條各自獨立的流。最直覺也最容易寫壞的版本是各自訂閱、各自呼叫 `reload`：

```ts order-filter-manual.wrong.ts
// order-filter-manual.wrong.ts —— 錯：三個訂閱＋手動 reload
status.valueChanges.subscribe(() => reload());
sort.valueChanges.subscribe(() => reload());
keyword.valueChanges.subscribe(() => reload());
reload(); // 初始載入要另外手動呼叫

function reload() {
  // 回頭去讀三個欄位的目前值，再送請求
  orders
    .list({ status: status.value, sort: sort.value, keyword: keyword.value })
    .subscribe((list) => (results = list));
}
```

**解析**

- 三個訂閱沒人退訂；`reload` 裡又是一個沒人管的內層訂閱，舊請求不會取消（上一篇的競態）。
- 新增第四個條件要記得再加一行；整份條件從哪個流來、什麼時候該合併，全靠你手動維持。
- 要的是把三條流合成一條，值是「三個條件的最新組合」，再交給上一篇的 `switchMap` 去查詢。

{% mermaid graph LR %}
S["status$"] --> C["combineLatest"]
O["sort$"] --> C
K["keyword$"] --> C
C --> Q["最新一組條件"]
Q --> SM["switchMap<br/>查詢訂單"]
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class C,SM pick
{% endmermaid %}

## 觀念：湊齊之後，誰變就重算

`combineLatest` 吃一組來源，每個來源都至少發過一個值之後才開始輸出；之後任一來源發新值，就用「每個來源目前最新的值」組成一組新輸出。完成規則是「全部來源都完成才完成」；任一來源錯誤，整條出錯並退訂其他來源。

## Demo：三個條件在不同時間變動

```ts combine-latest.ts
// combine-latest.ts —— 三個來源湊齊後開始輸出
import { combineLatest } from 'rxjs';
import { at, log } from './sim';

const status$ = at<string>([0, '全部'], [300, '待出貨']);
const sort$ = at<string>([100, '最新'], [500, '金額']);
const keyword$ = at<string>([200, 'la']);

combineLatest([status$, sort$, keyword$]).subscribe({
  next: ([s, o, k]) => log(`查詢 ${s}／${o}／${k}`),
  complete: () => log('三個來源都完成'),
});
```

```text
  200ms  查詢 全部／最新／la
  300ms  查詢 待出貨／最新／la
  500ms  查詢 待出貨／金額／la
  500ms  三個來源都完成
```

**解析**

- 前 200 ms 沒有任何輸出：關鍵字在 200 ms 才第一次發值，三個來源湊齊的那一刻才有第一組。
- 之後 300 ms 狀態改成待出貨，排序與關鍵字沿用舊值，各自只發一次。
- marble 圖（frame 是 50 ms）：

```text
frame      0123456789A
status$    a-----(b|)
sort$      --c-------(d|)
keyword$   ----(e|)
result     ----X-Y---(Z|)
```

X、Y、Z 依序是 `[a,c,e]`、`[b,c,e]`、`[b,d,e]`（A 是 frame 10）。`result` 的結尾落在最慢的 `sort$` 完成那一格。

## 錯：valueChanges 沒有初始值

Angular 的 `FormControl.valueChanges` 只在值**改變**時發出，不會在訂閱當下送出目前值。三個條件直接 `combineLatest`，畫面載入後什麼都不會發生，直到使用者把三個欄位都動過一遍：

```ts combine-no-initial.wrong.ts
// combine-no-initial.wrong.ts —— 錯：沒動過的欄位卡住整組
combineLatest([
  status.valueChanges,
  sort.valueChanges,
  keyword.valueChanges,
]).subscribe(([s, o, k]) => reload(s, o, k)); // 打開頁面時不會執行
```

修法是每個來源前面補一個 `startWith(目前值)`，讓它訂閱時就先發一個值：

```ts combine-startwith.ts
// combine-startwith.ts —— 對：startWith 補目前值
import { combineLatest, startWith } from 'rxjs';

combineLatest([
  status.valueChanges.pipe(startWith(status.value)),
  sort.valueChanges.pipe(startWith(sort.value)),
  keyword.valueChanges.pipe(startWith(keyword.value)),
]).subscribe(([s, o, k]) => reload(s, o, k));
```

## 錯／對：glitch（暫時不一致）

第二個坑是「同一個原因造成兩個來源同步變動，會發出一組中間狀態」。以訂單明細為例：數量與小計，小計是由數量推導出來的：

```ts combine-glitch.ts
// combine-glitch.ts —— combineLatest 在同源連動時出現中間態
import { BehaviorSubject, combineLatest, map } from 'rxjs';
import { log } from './sim';

const quantity$ = new BehaviorSubject(1);
const subtotal$ = quantity$.pipe(map((q) => q * 120)); // 小計由數量推導（單價 120）

combineLatest([quantity$, subtotal$]).subscribe(([q, s]) =>
log(`數量 ${q}，小計 ${s}`),
);
quantity$.next(2);
```

```text
    0ms  數量 1，小計 120
    0ms  數量 2，小計 120
    0ms  數量 2，小計 240
```

**解析**

- 數量改成 2 時，`quantity$` 先通知它的第一個訂閱者（`combineLatest` 直接訂閱的那個），這時 `subtotal$` 還沒更新，於是出現「2 件、120 元」這組不存在的狀態（稱為 glitch）。
- 接著小計跟上才輸出正確的一組。這個現象不是 bug，是 push 模型的特性：每個來源各自通知，`combineLatest` 沒辦法知道兩次通知其實同源。

對策依情境挑一個：

- 推導關係不要拿來 `combineLatest`：改成 `quantity$.pipe(map(q => ({ q, s: q * 120 })))`，單一來源只發一次。
- 必須合併來自同一事件的多個來源：在後面接 `debounceTime(0)` 或 `auditTime(0)`，把同一個 tick 內的多次輸出收斂成最後一次。
- Angular 內部的推導用 `computed()`：signal 是 pull 模型，讀取時才計算，沒有 glitch；只有真的需要「時間」的來源才用 RxJS。

```ts combine-no-glitch.ts
// combine-no-glitch.ts —— 對：單一來源一次算出一組
import { BehaviorSubject, map } from 'rxjs';
import { log } from './sim';

const quantity$ = new BehaviorSubject(1);
quantity$
  .pipe(map((q) => ({ q, s: q * 120 })))
  .subscribe(({ q, s }) => log(`數量 ${q}，小計 ${s}`));
quantity$.next(2);
```

```text
    0ms  數量 1，小計 120
    0ms  數量 2，小計 240
```

## Angular：篩選表單完整寫法

補上初始值的完整寫法。三個條件各自 `startWith`，用物件形式的 `combineLatest` 讓輸出有欄位名稱（比 `[s, o, k]` 的位置更不容易接錯），再用上一篇的 `switchMap` 查詢，內層 `catchError` 讓單次失敗不會殺死篩選表單：

```ts order.ts
// order.ts —— 補上篩選條件型別（其餘欄位見上一篇）
export type OrderFilter = {
  status: '' | 'draft' | 'placed' | 'shipped' | 'cancelled';
  sort: 'newest' | 'total';
  keyword: string;
};
```

```ts order.service.ts
// order.service.ts —— 補上 list（其餘方法見上一篇）
list = (filter: OrderFilter): Observable<Order[]> =>
this.http.get<Order[]>('/api/orders', { params: filter as Record<string, string> });
```

```ts order-filter.component.ts
// order-filter.component.ts —— combineLatest 物件形式＋switchMap
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { catchError, combineLatest, of, startWith, switchMap } from 'rxjs';
import { Order, OrderFilter } from './order';
import { OrderService } from './order.service';

@Component({
  selector: 'app-order-filter',
  imports: [ReactiveFormsModule],
  template: `
    <select [formControl]="status">
      <option value="">全部</option>
      <option value="draft">草稿</option>
      <option value="placed">待出貨</option>
      <option value="shipped">已出貨</option>
      <option value="cancelled">已取消</option>
    </select>
    <select [formControl]="sort">
      <option value="newest">最新</option>
      <option value="total">金額</option>
    </select>
    <input [formControl]="keyword" placeholder="關鍵字" />
    <ul>
      @for (o of results(); track o.id) {
        <li>{{ o.id }}·{{ o.status }}</li>
      }
    </ul>
  `,
})
export class OrderFilterComponent {
  private orders = inject(OrderService);

  status = new FormControl<OrderFilter['status']>('', { nonNullable: true });
  sort = new FormControl<OrderFilter['sort']>('newest', { nonNullable: true });
  keyword = new FormControl('', { nonNullable: true });

  private value$ = <T>(c: FormControl<T>) =>
  c.valueChanges.pipe(startWith(c.value));

  results = toSignal(
  combineLatest({
    status: this.value$(this.status),
    sort: this.value$(this.sort),
    keyword: this.value$(this.keyword),
  }).pipe(
  switchMap((filter) =>
  this.orders.list(filter).pipe(catchError(() => of([] as Order[]))),
  ),
  ),
  { initialValue: [] as Order[] },
  );
}
```

**解析**

- 物件形式的好處：加一個來源不會動到既有解構位置；型別也保留每個欄位各自的型別。
- 什麼時候不需要 `combineLatest`：如果三個條件本來就在同一個 `FormGroup` 裡，`group.valueChanges` 已經是「整份最新值」，加上 `startWith(group.value)` 就夠了。
- `combineLatest` 的價值在於來源分散：路由的查詢參數、表單、某個 signal 轉來的 Observable，彼此不在同一個容器裡。

## 與路由查詢參數合成

客服希望篩選條件反映在 URL（可分享、可重整），狀態來自 `ActivatedRoute.queryParamMap`，關鍵字仍在表單：

```ts filter-with-route.ts
// filter-with-route.ts —— 路由與表單來源分散時才需要 combineLatest
import { combineLatest, map, startWith, switchMap } from 'rxjs';

combineLatest({
  status: route.queryParamMap.pipe(map((q) => q.get('status') ?? '')),
  sort: route.queryParamMap.pipe(map((q) => q.get('sort') ?? 'newest')),
  keyword: keyword.valueChanges.pipe(startWith(keyword.value)),
}).pipe(switchMap((filter) => orders.list(filter)));
```

路由參數通常一訂閱就有值（或空字串），表單仍要 `startWith`；兩邊規則不同，正是 `combineLatest` 的主場。



## 錯：用 zip 當篩選條件

客服把狀態與排序想成「成對出現」，誤用 `zip`：

```ts filter-zip.wrong.ts
// filter-zip.wrong.ts —— 錯：zip 要兩邊各再發一次才輸出
import { zip } from 'rxjs';
import { at, log } from './sim';

const status$ = at<string>([0, '全部'], [300, '待出貨']);
const sort$ = at<string>([100, '最新']); // 只改一次

zip(status$, sort$).subscribe(([s, o]) => log(`查詢 ${s}/${o}`));
```

```text
  100ms  查詢 全部/最新
```

300 ms 的「待出貨」沒有配對對象，永遠不會觸發新查詢。列表像壞掉一樣停在舊條件。篩選條件要的是「各自最新」，不是「成對計數」，必須用 `combineLatest`：

```ts filter-combine.ok.ts
// filter-combine.ok.ts —— 對：任一條件變就用最新一組重查
import { combineLatest } from 'rxjs';
import { at, log } from './sim';

const status$ = at<string>([0, '全部'], [300, '待出貨']);
const sort$ = at<string>([100, '最新']);

combineLatest([status$, sort$]).subscribe(([s, o]) => log(`查詢 ${s}/${o}`));
```

```text
  100ms  查詢 全部/最新
  300ms  查詢 待出貨/最新
```

## 錯：combineLatest 裡塞 HTTP

另一個常見誤用是把「查詢結果」也當成 `combineLatest` 的來源之一：

```ts combine-with-http.wrong.ts
// combine-with-http.wrong.ts —— 錯：HTTP 完成後不再發，條件變了也不重查
combineLatest({
  status: status$,
  sort: sort$,
  list: orders.list(initialFilter), // 只訂閱一次，不會隨條件重跑
}).subscribe();
```

`orders.list` 是 cold 且一次完成：它只反映訂閱當下的 `initialFilter`。條件後來怎麼變，列表都不會重打。組合負責條件，攤平負責請求：

```ts combine-with-http.ok.ts
// combine-with-http.ok.ts —— 對：條件合流後再 switchMap 重打 API
import { combineLatest, switchMap } from 'rxjs';

combineLatest({ status: status$, sort: sort$ }).pipe(
  switchMap((filter) => orders.list(filter)),
).subscribe();
```

## BehaviorSubject 當篩選來源

不是所有篩選都來自 `FormControl`。有時狀態在 service 裡用 `BehaviorSubject` 保存，好讓多個元件共用：

```ts filter-store.ts
// filter-store.ts —— BehaviorSubject 自帶目前值，可少寫 startWith
import { Injectable } from '@angular/core';
import { BehaviorSubject, combineLatest, map } from 'rxjs';
import { OrderFilter } from './order';

@Injectable({ providedIn: 'root' })
export class FilterStore {
  private status$ = new BehaviorSubject<OrderFilter['status']>('');
  private sort$ = new BehaviorSubject<OrderFilter['sort']>('newest');
  private keyword$ = new BehaviorSubject('');

  filter$ = combineLatest({
    status: this.status$,
    sort: this.sort$,
    keyword: this.keyword$,
  });

  setStatus = (v: OrderFilter['status']) => this.status$.next(v);
  setSort = (v: OrderFilter['sort']) => this.sort$.next(v);
  setKeyword = (v: string) => this.keyword$.next(v.trim());
}
```

**解析**

- `BehaviorSubject` 訂閱當下就會重播目前值，因此常常不必再 `startWith`。
- 仍要注意：若 keyword 從輸入框來，要在寫入 `setKeyword` 之前或之後做 `debounceTime`，否則每個字元仍會讓 `filter$` 發火。
- 多個訂閱者會共享同一組 subject：這是熱的；與 cold 的 `HttpClient` 不同。多播細節見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}。

## 陣列形式與物件形式的型別

```ts combine-tuple.ts
// combine-tuple.ts —— 陣列形式：位置型別，加欄位易錯位
combineLatest([status$, sort$, keyword$]).subscribe(([s, o, k]) => {
  // s/o/k 靠位置；插入新來源要改所有解構
});
```

```ts combine-dict.ts
// combine-dict.ts —— 物件形式：欄位名即型別鍵
combineLatest({ status: status$, sort: sort$, keyword: keyword$ }).subscribe(
(filter) => {
  // filter.status / filter.sort / filter.keyword
},
);
```

本篇示範一律偏物件形式。陣列形式在「固定兩條、不會再加」時仍可讀；一超過三個來源，物件形式比較不容易在重構時對錯位。

# 組合兄弟：withLatestFrom、zip 與 merge

不是每次「多個來源」都該用 `combineLatest`；`withLatestFrom`、`zip`、`merge` 各自解的是哪一種對齊關係。

## withLatestFrom：主事件才取樣

OrderDesk 列表有時不想「條件一變就查」，而是客服按「套用篩選」才查。此時篩選條件仍在變，但不該觸發請求；點擊才是主事件。

```ts with-latest-from.ts
// with-latest-from.ts —— 點擊時才取目前篩選條件
import { withLatestFrom } from 'rxjs';
import { at, log } from './sim';

const filter$ = at<[string, string]>([0, ['全部', '最新']], [200, ['待出貨', '金額']]);
const click$ = at<string>([100, '套用'], [400, '套用']);

click$.pipe(withLatestFrom(filter$)).subscribe(([click, filter]) =>
log(`${click} → ${filter.join('/')}`),
);
```

```text
  100ms  套用 → 全部/最新
  400ms  套用 → 待出貨/金額
```

**解析**

- 200 ms 篩選條件變了，沒有輸出——因為沒有主事件。
- `withLatestFrom` 要求附屬流至少發過一個值；否則主事件會被丟掉直到附屬流有值。實務上附屬流常接 `startWith`。
- 和 `combineLatest` 的差別：誰有權「開火」。`combineLatest` 是任一來源開火；`withLatestFrom` 只有主流開火。

## zip：一一配對

`zip` 把各來源的第 n 個值配成一組。一邊比另一邊快，會在記憶體裡累積等待配對。適合「兩邊有明確對應關係」的流，不適合持續的 UI 事件。

```ts zip-demo.ts
// zip-demo.ts —— 第 n 個與第 n 個配對
import { zip } from 'rxjs';
import { at, log } from './sim';

const left$ = at<string>([0, 'L1'], [100, 'L2'], [200, 'L3']);
const right$ = at<string>([50, 'R1'], [250, 'R2']);

zip(left$, right$).subscribe(([l, r]) => log(`${l}+${r}`));
```

```text
   50ms  L1+R1
  250ms  L2+R2
```

**解析**

- `L3` 沒有配對對象，會留在緩衝裡；若 `right$` 完成且再也沒有值，`L3` 就永遠發不出（zip 在任一來源完成且無法再配對時結束）。
- 不要用 `zip` 合併篩選條件：狀態改一次、排序改一次，會變成「等兩邊都再各改一次才輸出」，體感像壞掉。

## merge：只合流、不配對

`merge` 把多個來源的值依到達順序混進同一條流，不做「一組」。型別是聯集；常接 `map` 打上標籤區分來源。

```ts merge-refresh.ts
// merge-refresh.ts —— 輪詢與手動重新整理合流
import { map, merge } from 'rxjs';
import { at, log } from './sim';

const poll$ = at<string>([0, 'poll'], [500, 'poll']);
const manual$ = at<string>([200, 'manual']);

merge(
poll$.pipe(map((x) => ({ type: x }))),
manual$.pipe(map((x) => ({ type: x }))),
).subscribe((e) => log(`觸發 ${e.type}`));
```

```text
    0ms  觸發 poll
  200ms  觸發 manual
  500ms  觸發 poll
```

條件 → 選擇：

- 要「最新一組欄位」→ `combineLatest`
- 要「某事件發生時讀其他欄位」→ `withLatestFrom`
- 要「第 n 對第 n」→ `zip`
- 只要「誰到誰處理」、不組裝 → `merge`

# forkJoin：並行初始化，等全部完成

一個畫面開啟時要同時抓好幾份互不依賴的資料，怎麼讓它們並行、等全部到齊再渲染，以及 `forkJoin` 的三個行為（要等完成、空來源會讓整組消失、一條失敗全部取消）什麼時候會咬人。

## 觀念：Promise.all 的 Observable 版

`forkJoin` 的語意：同時訂閱所有來源，等**每一個都完成**之後，把各自**最後一個值**組成一組輸出一次，然後完成。對 `HttpClient` 這種「發一個值就完成」的來源剛剛好；對永不完成的 `valueChanges` 則永遠等不到。

可以把它想成 `Promise.all`：全部成功才給你一組結果；任一失敗就整組失敗。差異是 RxJS 還能在失敗時選擇性降級（每個來源自己 `catchError`）。

## Demo：訂單詳情四個請求

OrderDesk 的訂單詳情頁開啟時，要拿四份資料：訂單本身（300 ms）、客戶資料（200 ms）、可用的運送選項（250 ms）、付款方式（120 ms）。巢狀 `subscribe` 或逐個 `await` 會把它們串成瀑布，總時間約 870 ms。四個請求彼此不依賴，其實可以同時送。

```ts fork-join.ts
// fork-join.ts —— 四個請求並行，總時間取最慢者
import { forkJoin } from 'rxjs';
import { call, log } from './sim';

forkJoin({
  order: call('訂單', 300),
  customer: call('客戶', 200),
  shipping: call('運送選項', 250),
  payment: call('付款方式', 120),
}).subscribe((v) => log(`全部到齊 ${JSON.stringify(v)}`));
```

```text
    0ms  → 送出 訂單
    0ms  → 送出 客戶
    0ms  → 送出 運送選項
    0ms  → 送出 付款方式
  120ms  ← 回來 付款方式
  200ms  ← 回來 客戶
  250ms  ← 回來 運送選項
  300ms  ← 回來 訂單
  300ms  全部到齊 {"order":"訂單","customer":"客戶","shipping":"運送選項","payment":"付款方式"}
```

**解析**

- 總時間是最慢那一個（300 ms），不是加總。
- 輸出是物件形式，欄位名稱就是你傳進去的 key；也可以傳陣列得到元組。
- marble（簡化）：四條內層並行，結果在最慢者完成那一格一次輸出並完成。

## 有依賴時：switchMap 接 forkJoin

若要先拿到訂單才知道客戶編號，就把 `forkJoin` 接在 `switchMap` 後面：

```ts fork-join-dependent.ts
// fork-join-dependent.ts —— 先訂單，再並行其餘
import { forkJoin, switchMap } from 'rxjs';
import { call, log } from './sim';

call('訂單', 300).pipe(
  switchMap(() =>
  forkJoin({
  customer: call('客戶', 200),
  shipping: call('運送選項', 250),
  payment: call('付款方式', 120),
}),
),
).subscribe(() => log('全部到齊'));
```

時序是：0 ms 送訂單、300 ms 回來，同時送出其餘三個，全部到齊落在約 550 ms（300＋250），比四個串行的 870 ms 少一大截，但比全部並行多了「等訂單」的 300 ms。這個差距是依賴本身造成的，不是 `forkJoin` 的問題。

{% mermaid graph TB %}
A["載入訂單 id"] --> B["訂單請求"]
B --> C["forkJoin"]
C --> D["客戶"]
C --> E["運送選項"]
C --> F["付款方式"]
D --> G["畫面 ready"]
E --> G
F --> G
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class C,G pick
{% endmermaid %}

## 三個規則與三個坑

```ts fork-join-pitfalls.ts
// fork-join-pitfalls.ts —— 永不完成／EMPTY／錯誤
import { EMPTY, forkJoin, mergeMap, throwError, timer } from 'rxjs';
import { call, log } from './sim';

// 坑 1：其中一條永不完成 → 永遠不發值
forkJoin([call('訂單', 100), timer(0, 100)]).subscribe((v) => log(`到齊 ${v}`));

// 坑 2：其中一條完成卻沒發過任何值 → 整組直接完成，沒有輸出
forkJoin([call('訂單', 100), EMPTY]).subscribe({
  next: (v) => log(`到齊 ${v}`),
  complete: () => log('完成但沒有值'),
});

// 坑 3：其中一條出錯 → 整組出錯，其他來源被退訂
forkJoin({
  order: call('訂單', 300),
  shipping: timer(100).pipe(mergeMap(() => throwError(() => new Error('運送服務 503')))),
}).subscribe({ error: (e) => log(`錯誤：${e.message}`) });
```

**解析**

- 坑 1：永不完成的來源，典型是 `valueChanges`、`Subject`、WebSocket。用在 `forkJoin` 裡，輸出永遠不會來。這類來源要改用 `combineLatest`，或在前面接 `take(1)`／`first()` 取第一個值。
- 坑 2：`EMPTY`（或任何沒發值就完成的來源）一旦完成，`forkJoin` 立刻完成並退訂其他，所以會看到「送出 訂單」、「取消 訂單」、「完成但沒有值」。
- 坑 3：一個無關緊要的運送選項失敗，卻讓整個詳情頁拿不到資料。

## 部分降級：每個來源各自 catchError

```ts safe.ts
// safe.ts —— 失敗時改發預設值，讓 forkJoin 照常到齊
import { Observable, catchError, of } from 'rxjs';

export const safe = <T>(source$: Observable<T>, fallback: T) =>
source$.pipe(catchError(() => of(fallback)));
```

`safe(shipping$, [])` 失敗時變成「沒有運送選項」，頁面其餘部分照常渲染；訂單沒包 `safe`，它失敗就整個 `forkJoin` 失敗，由最外層處理。哪些來源是「必要的」，是業務決定，不是 RxJS 決定。

## Angular：訂單詳情頁

路由參數 `id` 當輸入（需要在路由設定加 `withComponentInputBinding()`），`toObservable` 把它轉成流，每次換訂單就取消舊的、重新並行載入：

```ts order-detail.component.ts
// order-detail.component.ts —— switchMap＋forkJoin＋loading／error vm
import { Component, inject, input } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { catchError, forkJoin, map, of, startWith, switchMap } from 'rxjs';
import { Order } from './order';
import { OrderDeskApi } from './order-desk-api';
import { safe } from './safe';

type Vm =
| { status: 'loading' }
| { status: 'error' }
| { status: 'ready'; order: Order; shipping: string[]; payment: string[] };

@Component({
  selector: 'app-order-detail',
  template: `
    @if (vm(); as v) {
      @if (v.status === 'ready') {
        <h2>{{ v.order.id }}·{{ v.order.status }}</h2>
      } @else if (v.status === 'error') {
        <p>讀取失敗</p>
      } @else {
        <p>載入中…</p>
      }
    }
  `,
})
export class OrderDetailComponent {
  private api = inject(OrderDeskApi);

  id = input.required<string>();

  vm = toSignal(
  toObservable(this.id).pipe(
    switchMap((id) =>
    forkJoin({
    order: this.api.order(id),
    shipping: safe(this.api.shippingOptions(), [] as string[]),
    payment: safe(this.api.paymentMethods(), [] as string[]),
  }).pipe(
    map((d): Vm => ({ status: 'ready', ...d })),
    catchError(() => of<Vm>({ status: 'error' })),
    startWith<Vm>({ status: 'loading' }),
  ),
  ),
  ),
  { initialValue: { status: 'loading' } as Vm },
  );
}
```

```ts order-desk-api.ts
// order-desk-api.ts —— 詳情頁用的四個 GET
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { Order } from './order';

@Injectable({ providedIn: 'root' })
export class OrderDeskApi {
  private http = inject(HttpClient);
  order = (id: string): Observable<Order> => this.http.get<Order>(`/api/orders/${id}`);
  shippingOptions = (): Observable<string[]> => this.http.get<string[]>('/api/shipping-options');
  paymentMethods = (): Observable<string[]> => this.http.get<string[]>('/api/payment-methods');
}
```

**解析**

- `catchError` 與 `startWith` 都放在 `switchMap` 的內層，所以錯誤只影響這一次載入，切換到下一張訂單時畫面會恢復。
- 換 `id` 時，上一篇的 `switchMap` 會取消上一輪 `forkJoin` 裡還沒完成的請求。


## 進度與部分完成：為何不用 forkJoin

客服匯出時想看「4 個請求各自完成了沒」。`forkJoin` 只在全部完成時發一次，沒有中間事件。若需要進度，改上一篇的 `mergeMap`＋`scan`，或把每個來源映射成帶標籤的事件再 `merge`：

```ts init-progress.ts
// init-progress.ts —— 要進度就不要用 forkJoin
import { map, merge } from 'rxjs';
import { call, log } from './sim';

merge(
call('訂單', 300).pipe(map(() => 'order')),
call('客戶', 200).pipe(map(() => 'customer')),
call('運送選項', 250).pipe(map(() => 'shipping')),
).subscribe((key) => log(`完成 ${key}`));
```

```text
  200ms  完成 customer
  250ms  完成 shipping
  300ms  完成 order
```

條件 → 選擇：

- 必須全部到齊才渲染、不需進度 → `forkJoin`
- 誰先到誰先顯示、或要進度條 → `merge`／`mergeMap`＋狀態彙總
- 全部到齊但允許部分失敗 → `forkJoin`＋各來源 `safe`

## 空陣列來源

`forkJoin([])` 或 `forkJoin({})` 在 RxJS 7 會立即完成且不發值（或依版本發空陣列／空物件——寫程式時不要依賴「一定有 next」）。詳情頁若 `id` 無效就不要進 `forkJoin`，在 `switchMap` 裡先分支：

```ts fork-join-guard.ts
// fork-join-guard.ts —— 無效 id 直接給錯誤 vm，不進 forkJoin
switchMap((id) => {
  if (!id) return of<Vm>({ status: 'error' });
  return forkJoin({ order: api.order(id), /* ... */ }).pipe(/* map / catchError / startWith */);
}),
```

## forkJoin 與 combineLatest 怎麼分

- 來源會不會「發了還會再發」？會 → `combineLatest`；一次就完成 → `forkJoin`。
- 需要持續更新的儀表板數字 → `combineLatest`。
- 進頁一次抓齊再渲染 → `forkJoin`。
- 把 `valueChanges` 塞進 `forkJoin` 是最常見的誤用：它永不完成，頁面會一直 loading。

## 和 Promise.all 對照

```ts detail-promise.ts
// detail-promise.ts —— 同等語意的 Promise 版；沒有取消
const [order, shipping, payment] = await Promise.all([
  fetch(`/api/orders/${id}`).then((r) => r.json()),
  fetch('/api/shipping-options').then((r) => r.json()),
  fetch('/api/payment-methods').then((r) => r.json()),
]);
```

條件 → 選擇：

- 已在 `async` 函式、不需取消、不需與路由流串 → `Promise.all` 直觀。
- 路由 `id` 會變、要取消上一輪、要和 `toSignal` 接 → `forkJoin` 放在 `switchMap` 裡。


# 時間：debounceTime 與 distinctUntilChanged

搜尋框打字時，怎麼讓請求只在使用者停手之後送出、而且「沒有真的改變」的輸入不重複查；`debounceTime`、`distinctUntilChanged` 和上一篇的 `switchMap` 各自負責哪一半問題。

## 打字風暴：只靠 switchMap 不夠

上一篇的搜尋框用 `switchMap` 解了亂序，但每個字元仍然會送出一次請求，只是舊的會被取消。取消的是「客戶端不再等」，請求已經出門，伺服器照樣要處理。五個字就是五次查詢；打錯字刪掉重打，又是五次。

設定一段更接近真實的輸入：使用者在 0～320 ms 打完 `latte`，停下來看結果，900 ms 時退格成 `latt`，100 ms 後又打回 `latte`。假設每次請求要 150 ms，在不做任何節流的情況下，這段輸入會送出 7 次請求、取消 5 次（`l`、`la`、`lat`、`latt` 各被下一個字取消，退格的 `latt` 被打回的 `latte` 取消），最後只有 2 次完成，而且 2 次的關鍵字是一樣的。要把 7 次降到 1 次，需要兩個運算子：`debounceTime` 負責「等使用者停手」，`distinctUntilChanged` 負責「結果沒變就不送」。

{% mermaid graph LR %}
A["鍵入事件"] --> B["map trim"]
B --> C["debounceTime"]
C --> D["distinctUntilChanged"]
D --> E["switchMap 搜尋"]
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class C,D,E pick
{% endmermaid %}

## 觀念：安靜夠久才放行

`debounceTime(n)` 每收到一個值就重設一個 n 毫秒的計時器；計時器走完之前沒有新值，才把最後一個值放行，中間被取代的值全部丟掉。

```text
source     a-bc------d|
debounceTime(3)
result     ------c----(d|)
```

每格 1 ms，防抖 3 ms：a 在 frame 0 發出，frame 2 就被 b 取代（間隔 2 小於 3）；b 在 frame 3 被 c 取代；c 之後安靜 3 格，於 frame 6 放行。最後的 d 本來要等到 frame 13，但來源在 frame 11 完成，`debounceTime` 在完成時會把「還在等待的值」立刻放行再完成，所以 d 與完成同在 frame 11。

這個完成時放行的行為，在搜尋框幾乎遇不到（`valueChanges` 不會完成），但在示範腳本與測試裡常常讓人誤判時序。

## Demo：完整搜尋管線

```ts search-pipeline.ts
// search-pipeline.ts —— trim → debounce → distinct → switchMap
import {
  NEVER,
  debounceTime,
  distinctUntilChanged,
  map,
  merge,
  switchMap,
  takeUntil,
  tap,
  timer,
} from 'rxjs';
import { at, call, log } from './sim';

const typing$ = merge(
at<string>(
[0, 'l'],
[80, 'la'],
[160, 'lat'],
[240, 'latt'],
[320, 'latte'],
[900, 'latt'],
[1000, 'latte'],
),
NEVER,
);

typing$.pipe(
  tap((q) => log(`鍵入 ${q}`)),
  map((q) => q.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  switchMap((q) => call(`搜尋 ${q}`, 100)),
  takeUntil(timer(1500)),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  鍵入 l
   80ms  鍵入 la
  160ms  鍵入 lat
  240ms  鍵入 latt
  320ms  鍵入 latte
  620ms  → 送出 搜尋 latte
  720ms  ← 回來 搜尋 latte
  720ms  畫面顯示 搜尋 latte
  900ms  鍵入 latt
 1000ms  鍵入 latte
```

**解析**

- 七次鍵入只送出一次請求。
- 第二次 `latte` 在 1300 ms 通過 `debounceTime`，但和上一個放行的值相同，被 `distinctUntilChanged` 擋下，所以 1300 ms 之後沒有任何輸出。
- 把 `distinctUntilChanged()` 那一行拿掉，1300 ms 會多一次「送出 搜尋 latte」與一次畫面更新，內容和先前一模一樣——那就是它省下的請求。

## distinctUntilChanged：相鄰重複就擋掉

`distinctUntilChanged` 只比較**相鄰**的兩個值，與上一個放行的值相同就丟掉；預設用 `===` 比較。

```text
source     a-a-b-b-a-|
distinct   a---b---a-|
```

第三個 `a` 沒有被擋，因為它的前一個是 `b`：只比相鄰，不是整條流去重（要整條去重是 `distinct()`，會持續累積記憶體，搜尋框不該用）。

兩個常見的坑：

- 比較的是物件時，`===` 比的是參考，每次都是新物件，永遠不會被擋。要傳比較函式：`distinctUntilChanged((a, b) => a.status === b.status && a.sort === b.sort && a.keyword === b.keyword)`，或只在乎某個欄位時用 `distinctUntilKeyChanged('keyword')`。
- 使用者多打了一個空白（`la` 變成 `la `）算新值。要先 `map(q => q.trim())` 再 `distinctUntilChanged()`，順序反了就擋不掉。

```ts distinct-object.ts
// distinct-object.ts —— 物件要自訂比較，否則永遠不同
import { distinctUntilChanged, of } from 'rxjs';
import { log } from './sim';

of(
{ keyword: 'la' },
{ keyword: 'la' },
{ keyword: 'latte' },
).pipe(
distinctUntilChanged((a, b) => a.keyword === b.keyword),
).subscribe((v) => log(v.keyword));
```

```text
    0ms  la
    0ms  latte
```

## 管線順序為什麼不能亂

搜尋框的標準管線是 `map(trim)` → `debounceTime` → `distinctUntilChanged` → `switchMap`。順序有道理：

- `trim` 在最前：後面比的、送的都是清理後的字串。
- `debounceTime` 在 `distinctUntilChanged` 之前：要比對的應該是「真的會被送出去的值」。放到 `debounceTime` 前面，就會拿每個鍵入去比，`la`、`lat`、`la` 三個相鄰值都不同，一個也擋不掉。
- `switchMap` 在最後：只對放行後的值發請求，並取消過期請求。

```ts order-wrong-pipeline.ts
// order-wrong-pipeline.ts —— 錯：distinct 放在 debounce 前，擋不住中間態
keyword.valueChanges.pipe(
  distinctUntilChanged(), // 每個鍵入都不同，形同虛設
  debounceTime(300),
  switchMap(search),
);
```

## Angular：篩選表單加上防抖

接續上一章的篩選表單，關鍵字改成「`debounceTime` 之後才 `startWith`」，初始值就不會被延遲 300 ms；`distinctUntilChanged` 放在 `startWith` 之後，初始值也納入比對：

```ts order-filter-debounce.ts
// order-filter-debounce.ts —— keyword 專用管線
keyword: this.keyword.valueChanges.pipe(
  map((q) => q.trim()),
  debounceTime(300),
  startWith(this.keyword.value),
  distinctUntilChanged(),
),
```

**解析**

- 若 `startWith` 放在 `debounceTime` 前面，初始值也會被延遲 300 ms，首屏空白多等半拍。
- 狀態與排序通常不需要防抖（下拉一次一個值）；只對「連續事件」的關鍵字防抖。

如果希望使用者按下 <kbd>Enter</kbd> 時立刻查、不必等 300 ms，把打字流與 Enter 流 `merge` 起來即可：

```ts search-enter.ts
// search-enter.ts —— Enter 立即查，仍擋重複
import { debounceTime, distinctUntilChanged, merge, switchMap } from 'rxjs';

const typed$ = keyword.valueChanges.pipe(debounceTime(300));
// enter$ 由模板 (keydown.enter) 呼叫 next(keyword.value)
merge(typed$, enter$).pipe(distinctUntilChanged(), switchMap(search));
```

等待時間是取捨：太短擋不住請求，太長讓人覺得遲鈍。常見做法是 200～400 ms 起跳，再依後端負載與使用者感受調整。自動儲存場景可以更長（500～1000 ms），因為目標是「停手後存」，不是「即時建議」。

## 自動儲存：debounce 加 concatMap

OrderDesk 訂單備註欄要自動儲存：停手後送 PATCH，且連續修改要排隊避免 lost update：

```ts autosave-note.ts
// autosave-note.ts —— 防抖減量後再循序寫入
import { Subject, concatMap, debounceTime, distinctUntilChanged, map } from 'rxjs';
import { call, log } from './sim';

const note$ = new Subject<string>();

note$.pipe(
  map((t) => t.trim()),
  debounceTime(500),
  distinctUntilChanged(),
  concatMap((text) => call(`儲存備註:${text}`, 200)),
).subscribe((r) => log(r));

note$.next('急');
note$.next('急件');
note$.next('急件配送');
```

這裡用上一篇的 `concatMap` 而不是 `switchMap`：備註是寫入，取消舊請求可能讓伺服器狀態停在半份文字。若產品允許「只要最後一份」，寫入也可 `switchMap`，但要接受伺服器可能已寫入中間稿——通常仍建議 `concatMap` 或帶版本號的 PUT。


## 首屏與防抖的折衷

首屏若 keyword 為空字串也要立刻查「全部訂單」，`startWith('')` 必須在 `debounceTime` 之後（或與防抖流 `merge`），否則使用者會先盯 300 ms 空白。另一種折衷是「首查不防抖、之後才防抖」：

```ts keyword-first-immediate.ts
// keyword-first-immediate.ts —— 第一次立刻，其後防抖
import { debounceTime, distinctUntilChanged, map, skip, startWith } from 'rxjs';
import { merge } from 'rxjs';

const raw$ = keyword.valueChanges.pipe(map((q) => q.trim()));
const first$ = raw$.pipe(startWith(keyword.value.trim()));
const rest$ = raw$.pipe(skip(1), debounceTime(300));

merge(first$, rest$).pipe(distinctUntilChanged());
```

這條管線較長，只在「空關鍵字首查很重、又不能等防抖」時值得；一般列表用「`debounce` 後再 `startWith`」就夠。

## 比較函式要穩定

`distinctUntilChanged` 的比較函式必須是純函式，且對同一語意回傳穩定結果。下面這種寫法會讓去重失效或誤殺：

```ts distinct-unstable.wrong.ts
// distinct-unstable.wrong.ts —— 錯：比較時順便打 log／改狀態
distinctUntilChanged((a, b) => {
  console.log(a, b); // 副作用
  metrics.bump(); // 更糟
  return a.keyword === b.keyword;
});
```

只比你在乎的欄位；不要在比較函式裡觸發請求或改 signal。

## 與 auditTime(0) 消 glitch

同源連動若暫時無法改成單一來源，可用 `auditTime(0)` 或 `debounceTime(0)` 把同一輪同步通知收成最後一次：

```ts glitch-audit.ts
// glitch-audit.ts —— 同一 tick 內多次 combineLatest 輸出，只留最後一次
import { BehaviorSubject, auditTime, combineLatest, map } from 'rxjs';
import { log } from './sim';

const quantity$ = new BehaviorSubject(1);
const subtotal$ = quantity$.pipe(map((q) => q * 120));

combineLatest([quantity$, subtotal$])
  .pipe(auditTime(0))
  .subscribe(([q, s]) => log(`數量 ${q}，小計 ${s}`));

quantity$.next(2);
```

```text
    0ms  數量 1，小計 120
    0ms  數量 2，小計 240
```

中間態「2 件、120 元」被收掉。這是權宜之計；能改單一 `map` 或 `computed` 仍優先。

# 時間類兄弟：throttleTime、auditTime、sampleTime

名字像 `debounceTime` 的幾個運算子差在哪，搜尋框為什麼不能用 `throttleTime` 頂替。

## 四種疏密策略

- `debounceTime(n)`：每次新值都重設計時；安靜 n ms 後放行**最後一個**。適合搜尋、自動儲存。
- `throttleTime(n)`：放行第一個後，n ms 內的值丟棄（預設 leading；可設定 trailing）。適合捲動、拖曳、resize。
- `auditTime(n)`：收到值後等 n ms，放行這段期間的**最後一個**，再開下一輪。適合「定期更新但只要最新」。
- `sampleTime(n)`：每 n ms 取樣一次「目前最新值」（沒有新值就不發）。適合儀表板定頻刷新顯示。

```ts throttle-vs-debounce.ts
// throttle-vs-debounce.ts —— 同一串輸入，兩種疏密結果不同
import { auditTime, debounceTime, throttleTime } from 'rxjs';
import { at, log } from './sim';

const source$ = at<string>([0, 'a'], [50, 'b'], [100, 'c'], [400, 'd']);

source$.pipe(debounceTime(150)).subscribe((v) => log(`debounce ${v}`));
// 另開行程觀察：
// source$.pipe(throttleTime(150)).subscribe(v => log(`throttle ${v}`));
// source$.pipe(auditTime(150)).subscribe(v => log(`audit ${v}`));
```

**解析（搜尋框）**

- `debounceTime`：使用者停手後才送最後的 `latte`。
- `throttleTime`：會在還沒打完時就先送出第一個字 `l`，然後一段時間內忽略後面的字——自動完成會閃出錯誤建議。
- `auditTime`：定期吐出「這段期間最後一字」，仍可能在使用者繼續打字時送出中間態。

條件 → 選擇：

- 停手才送 → `debounceTime`
- 持續發生、固定頻率取樣（偏第一個）→ `throttleTime`
- 持續發生、固定頻率取樣（偏最後一個）→ `auditTime`
- 不管事件疏密、只想定頻看最新值 → `sampleTime`

## debounce 動態等待

`debounce(() => timer(n))` 的等待時間由函式決定，可以依值動態調整：

```ts debounce-dynamic.ts
// debounce-dynamic.ts —— 輸入越長，等待越短（示意）
import { debounce, timer } from 'rxjs';

keyword.valueChanges.pipe(
  debounce((q) => timer(q.length >= 5 ? 150 : 300)),
);
```

短關鍵字多等一會兒（結果集合大、較不急）；夠長之後加快回應。這是體驗調校，不是必備。


## 捲動載入：throttle 加 exhaustMap

OrderDesk 訂單列表捲到底部要載入下一頁。scroll 事件極頻，必須先疏密，再避免重入：

```ts scroll-next-page.ts
// scroll-next-page.ts —— throttle 疏密＋exhaustMap 防重入
import { exhaustMap, fromEvent, map, throttleTime } from 'rxjs';

fromEvent(listEl, 'scroll').pipe(
  throttleTime(200, undefined, { leading: true, trailing: true }),
  map(() => listEl.scrollTop + listEl.clientHeight >= listEl.scrollHeight - 40),
// filter(Boolean) 後：
  exhaustMap(() => orders.nextPage()),
);
```

**解析**

- `throttleTime` 讓 scroll 不要每一幀都進管線；`trailing: true` 避免使用者停在底部時最後一次距離判斷被丟棄。
- 載入中用 `exhaustMap`：上一頁還沒回來前，忽略新的「到底」事件，避免同一頁被要兩次。
- 若改 `switchMap`，快速抖動可能取消上一頁請求，列表會缺段。

## resize 與畫面寬度

側欄寬度影響列表欄數時，常用 `fromEvent(window, 'resize')`：

```ts resize-audit.ts
// resize-audit.ts —— resize 用 auditTime 取一段期間最後寬度
import { auditTime, fromEvent, map } from 'rxjs';

fromEvent(window, 'resize').pipe(
  auditTime(100),
  map(() => window.innerWidth),
  distinctUntilChanged(),
);
```

`auditTime` 比 `debounceTime` 更適合「持續拖曳視窗」：它會定期吐出最新寬度，而不是非等到完全停手。若只在停手後重算昂貴版面，才用 `debounceTime`。

# 用 TestScheduler 驗證時間

時間相關行為如何用不閃爍的測試鎖住，以及 marble 字串怎麼對應 `debounceTime`／`distinctUntilChanged`。

時間相關的行為不要靠 `setTimeout` 與真實等待來測。RxJS 內建的 `TestScheduler` 提供 run 模式：在 `run()` 回呼裡，所有時間運算子（`debounceTime`、`delay`、`timer`）都改用虛擬時間，每個字元代表 1 ms，馬上跑完。

```ts debounce.spec.ts
// debounce.spec.ts —— marble 即文件、即測試
import { debounceTime, distinctUntilChanged } from 'rxjs';
import { TestScheduler } from 'rxjs/testing';

const scheduler = () =>
new TestScheduler((actual, expected) => expect(actual).toEqual(expected));

it('debounceTime(3) 只放行安靜之後的最後一個值', () => {
  scheduler().run(({ cold, expectObservable }) => {
    const source$ = cold('a-bc------d|');
    expectObservable(source$.pipe(debounceTime(3))).toBe('------c----(d|)');
  });
});

it('distinctUntilChanged 只擋相鄰重複', () => {
  scheduler().run(({ cold, expectObservable }) => {
    const source$ = cold('a-a-b-b-a-|');
    expectObservable(source$.pipe(distinctUntilChanged())).toBe('a---b---a-|');
  });
});
```

**解析**

- 第一則測試同時是文件：看得出 `a`、`b` 被取代、`d` 在來源完成時被放行。
- 第二則鎖住「只比相鄰」——有人誤改成 `distinct()` 時會紅燈。
- 與上一篇的 `switchMap` 測試同一套風格，搜尋管線可以再寫一則整合 marble：外層鍵入 → 防抖 → 去重 → 內層冷流。

```ts search-pipeline.spec.ts
// search-pipeline.spec.ts —— 整合：防抖後才訂閱內層
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs';
import { TestScheduler } from 'rxjs/testing';

it('停手後才搜尋，且重複值不送', () => {
  const scheduler = new TestScheduler((a, e) => expect(a).toEqual(e));
  scheduler.run(({ cold, expectObservable, expectSubscriptions }) => {
    const typing = cold('a-b-c---|', { a: 'l', b: 'la', c: 'la' });
    const inner = cold('  --R|');
    const result = typing.pipe(
      debounceTime(2),
      distinctUntilChanged(),
      switchMap(() => inner),
    );
    expectObservable(result).toBe('------R|');
  });
});
```

（實際 frame 依你的 marble 對齊微調；重點是「測試描述意圖」，不要為了綠燈硬湊看不懂的字串。）


# 把組合與時間接回高階映射

本篇運算子與上一篇攤平運算子如何組成 OrderDesk 的兩條標準管線，以及哪裡不該再疊加。

## 列表頁標準管線

```ts order-list-pipeline.ts
// order-list-pipeline.ts —— 組合＋時間＋攤平的完整列表查詢
import {
  catchError,
  combineLatest,
  debounceTime,
  distinctUntilChanged,
  map,
  of,
  startWith,
  switchMap,
} from 'rxjs';

const status$ = statusCtrl.valueChanges.pipe(startWith(statusCtrl.value));
const sort$ = sortCtrl.valueChanges.pipe(startWith(sortCtrl.value));
const keyword$ = keywordCtrl.valueChanges.pipe(
  map((q) => q.trim()),
  debounceTime(300),
  startWith(keywordCtrl.value.trim()),
  distinctUntilChanged(),
);

combineLatest({ status: status$, sort: sort$, keyword: keyword$ }).pipe(
  distinctUntilChanged(
  (a, b) =>
  a.status === b.status && a.sort === b.sort && a.keyword === b.keyword,
),
  switchMap((filter) =>
  orders.list(filter).pipe(catchError(() => of([]))),
),
);
```

**解析**

- 關鍵字自己防抖；狀態／排序通常不防抖。
- 外層再做一次物件版 `distinctUntilChanged`：避免「關鍵字 startWith 與其他欄位同時湊齊」造成的重複首查（視表單初始時序而定，有則加、無則可省略）。
- 查詢本身用 `switchMap`：條件連變時取消舊列表請求。

## 詳情頁標準管線

```ts order-detail-pipeline.ts
// order-detail-pipeline.ts —— 路由 id → forkJoin；換 id 取消上一輪
toObservable(id).pipe(
  switchMap((orderId) =>
  forkJoin({
  order: api.order(orderId),
  shipping: safe(api.shippingOptions(), []),
  payment: safe(api.paymentMethods(), []),
}).pipe(
  map((d) => ({ status: 'ready' as const, ...d })),
  catchError(() => of({ status: 'error' as const })),
  startWith({ status: 'loading' as const }),
),
),
);
```

這裡沒有 `debounceTime`：路由 id 不是打字風暴。若 id 來自搜尋建議的連續預覽，才考慮對 id 流防抖。

## 不該疊的組合

- `forkJoin` 外面再包 `combineLatest` 等同一批來源：多半是把「一次性」和「持續性」搞混了。
- `debounceTime` 後面接 `mergeMap` 做搜尋：防抖減量了，但仍可能亂序；搜尋應 `switchMap`。
- `distinctUntilChanged` 用在 `forkJoin` 結果上卻每次 `map` 出新物件、比較函式又用預設 `===`：永遠去不了重，空耗渲染。

## 與 Signals 的分工

Angular 22 的列表篩選，若三個條件都是 signal、查詢結果也用 `resource`／`computed` 思路，可以少寫 `combineLatest`。但只要來源跨越「表單 valueChanges＋路由＋WebSocket」這類異質流，RxJS 組合運算子仍是接縫。實務分工：

- 同步衍生狀態 → `computed`
- 異質非同步來源、要取消與時間 → RxJS，再在邊界 `toSignal`

詳見 {% post_link angular-22-signals Angular 22 Signals %} 與 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。


# 選型與易混點

組合類與時間類各有一群長得像的運算子，什麼情境選哪一個，以及這些運算子不能替你做什麼。

## 組合類怎麼選

{% mermaid graph TB %}
Q1{"來源還會再發嗎？"}
Q1 -- "會，持續變動" --> Q2{"誰有權開火？"}
Q1 -- "不會，一次完成" --> FJ["forkJoin<br/>進頁初始化"]
Q2 -- "任一來源" --> CL["combineLatest<br/>篩選條件"]
Q2 -- "只有主事件" --> WL["withLatestFrom<br/>套用按鈕"]
Q2 -- "第 n 對第 n" --> ZP["zip"]
Q2 -- "不組裝只合流" --> MG["merge"]
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class FJ,CL,WL,ZP,MG pick
{% endmermaid %}

清單版：

- 每個來源的最新值都要，任何一個變就重算 → `combineLatest`（篩選條件、多欄位連動）。
- 只在**某個事件**發生時，順便讀其他來源的最新值 → `withLatestFrom`。
- 兩邊一一配對、按順序對齊 → `zip`；一邊快會累積緩衝，不適合 UI 事件。
- 不合成，只是把多個來源的值混進同一條流 → `merge`。
- 一次性、各取最後一個值、等全部完成 → `forkJoin`；持續變動、永不完成的來源改用 `combineLatest` 或先 `take(1)`。

選 `combineLatest` 還是 `forkJoin`，一個簡單判斷：來源會不會「發了還會再發」。會，就是 `combineLatest`；一次就完成，才是 `forkJoin`。

## 時間類怎麼選

- 停手才送、只要最後一個 → `debounceTime`（搜尋、自動儲存）。
- 持續發生、每隔一段時間取一個（偏先頭）→ `throttleTime`（捲動、resize）。
- 持續發生、每隔一段時間取一個（偏最後）→ `auditTime`。
- 定頻取樣目前值 → `sampleTime`。
- 相鄰相同就不送 → `distinctUntilChanged`；它只管相等，不管時間，所以常常和 `debounceTime` 並用。
- 防抖之後，請求本身的取消與競態 → 上一篇的 `switchMap`。三者一起：`debounceTime` 少送、`distinctUntilChanged` 不重複送、`switchMap` 送了還能取消。

## OrderDesk 場景速查

- **列表篩選三條件即時查詢** → `combineLatest`＋`startWith`＋`switchMap`；關鍵字再加 `debounceTime`／`distinctUntilChanged`。
- **按「套用」才查** → `click$.pipe(withLatestFrom(filter$))`。
- **詳情頁一次抓齊** → `forkJoin`；非關鍵來源包 `safe`。
- **路由 id 變更重抓** → `toObservable(id).pipe(switchMap(id => forkJoin(...)))`。
- **搜尋建議** → `trim`→`debounceTime`→`distinctUntilChanged`→`switchMap`。
- **備註自動儲存** → `debounceTime`→`distinctUntilChanged`→`concatMap`（寫入排隊）。
- **看板滾動載入更多** → `throttleTime` 或 `auditTime` 處理 scroll，再 `exhaustMap`／`concatMap` 載入。

## 不要期待什麼

- `combineLatest` 不保證「一致的一組」：同源連動會有 glitch，需要一致性時改單一來源或 `computed()`。
- `forkJoin` 不替你處理部分失敗：一條失敗就是整組失敗，容錯要自己包在每個來源。
- `debounceTime` 不會讓請求更快，只會讓請求更少；它還會加上固定延遲，不適合「每個值都要處理」的場合（例如記錄使用者行為）。
- `distinctUntilChanged` 不是全域去重：只比相鄰；物件預設比參考。
- 這些運算子都只管資料流的形狀；請求的重試、快取與多播（讓多個訂閱者共用同一次請求）見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}，不在本篇。

## 易混對照（再釘一次）

- `combineLatest` vs `forkJoin`：持續 vs 一次性完成。
- `combineLatest` vs `withLatestFrom`：誰開火。
- `combineLatest` vs `zip`：最新組 vs 第 n 對第 n。
- `debounceTime` vs `throttleTime`：停手最後一個 vs 領先取樣。
- `debounceTime` vs `switchMap`：少送 vs 取消已送。
- `distinctUntilChanged` vs `distinct`：相鄰 vs 全域（記憶體）。

## 客服現場：組合與時間的客訴

- **「打開列表是空白，動一下下拉才有資料。」** 忘了 `startWith`；`valueChanges` 沒有初始值。
- **「篩選時畫面閃一下錯誤的件數。」** glitch：同源欄位被 `combineLatest`；改單一 `map` 或 signal `computed`。
- **「詳情一直轉圈。」** 把 `valueChanges` 或 WebSocket 塞進 `forkJoin`；改 `take(1)` 或換 `combineLatest`。
- **「運送選項 503，整頁掛掉。」** `forkJoin` 任一錯誤就整組失敗；非關鍵來源包 `safe`。
- **「搜尋還是打爆伺服器。」** 只有 `switchMap` 沒有 `debounceTime`；取消≠少送。
- **「我改回同一個字還是又查一次。」** 缺 `distinctUntilChanged`，或物件比較用了 `===`。


## 再往下：和多播、Angular 篇的接縫

本篇把「多個來源怎麼對在一起」與「事件太密怎麼疏」講完。接下來兩個常見問題不在本篇：

- 多個元件訂閱同一條 `filter$`，不想各自打一次 API → {% post_link rxjs-7-subjects-share shareReplay／多播 %}。
- 在 Angular 模板裡用 `async` pipe、或與 signal 雙向邊界 → {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。

讀完本篇，你應該能畫出列表頁與詳情頁兩條管線，並指出每一段是組合、時間還是攤平。若只能背運算子名字、畫不出管線，回頭把「OrderDesk 場景速查」對著現有程式標一次。

## 管線自查清單

寫完一條 OrderDesk 管線後，用這份清單對一下：

- 有沒有初始值？`valueChanges` 是否 `startWith`？
- 條件合成用的是 `combineLatest` 還是誤用 `zip`／`forkJoin`？
- 連續輸入有沒有 `debounceTime`？去重有沒有 `distinctUntilChanged`？順序對不對？
- 請求有沒有回到上一篇的正確攤平運算子（搜尋 `switchMap`、寫入 `concatMap`／`exhaustMap`）？
- 錯誤有沒有留在內層？`forkJoin` 的非關鍵來源有沒有 `safe`？
- 測試有沒有用 `TestScheduler` 鎖時間，而不是睡 300 ms？



## 表單群組何時可以少寫 combineLatest

若三個條件都在同一個 `FormGroup`，`group.valueChanges` 已經是整份最新值，不必再拆成三條流：

```ts filter-group.ts
// filter-group.ts —— 同一 FormGroup 時，valueChanges 已是組合結果
import { FormControl, FormGroup } from '@angular/forms';
import { debounceTime, distinctUntilChanged, map, startWith, switchMap } from 'rxjs';

const group = new FormGroup({
  status: new FormControl<'' | 'draft' | 'placed' | 'shipped' | 'cancelled'>('', { nonNullable: true }),
  sort: new FormControl<'newest' | 'total'>('newest', { nonNullable: true }),
  keyword: new FormControl('', { nonNullable: true }),
});

group.valueChanges.pipe(
  startWith(group.getRawValue()),
  map((v) => ({ ...v, keyword: v.keyword.trim() })),
  debounceTime(300), // 注意：連改排序也會被拖；若不能接受，只對 keyword 拆流
  distinctUntilChanged(
  (a, b) =>
  a.status === b.status && a.sort === b.sort && a.keyword === b.keyword,
),
  switchMap((filter) => orders.list(filter)),
);
```

**解析**

- 優點：少組裝、型別是一整份。
- 代價：`debounceTime` 會作用在整組；客服改排序也要等 300 ms。若不能接受，回到「keyword 單獨防抖、再 `combineLatest`」的寫法。
- `combineLatest` 真正不可替代的場合，是來源根本不在同一個群組：路由參數、service 裡的 `BehaviorSubject`、WebSocket 狀態。


## 開場情境的對照收束

回到文章開頭那份手動 `reload` 三訂閱：它缺的不是「再多寫幾個 if」，而是三層職責沒有分開——條件從哪來（組合）、要不要現在發火（時間）、發火後怎麼打 API（攤平）。`combineLatest`／`startWith` 解決第一層；`debounceTime`／`distinctUntilChanged` 解決第二層；上一篇的 `switchMap` 解決第三層。三層都接上之後，巢狀 `subscribe`、手動序號、忘了退訂這些暫時解法都可以拿掉。OrderDesk 之後若再加「倉儲據點」第四個篩選，你只多一條來源進 `combineLatest`，不必再複製第四個 `subscribe`。這就是組合運算子存在的理由：讓「來源變多」變成宣告式的加法，而不是控制流的乘法。

時間層同理：輸入裝置從鍵盤變成掃瞄槍（事件更密、更短促）時，你調的是毫秒與是否 `auditTime`，不是重寫查詢服務。把可變的部分留在管線前段，後段的 `OrderService.list` 可以保持愚蠢而穩定。這也是為什麼本篇堅持完整 Demo 與 marble：調參與除錯時，你要的是「哪一格多放行了一個值」，不是一段說不清的感覺。


若把這三層講成一句話給以後的自己：組合決定「用哪一組條件」，時間決定「這組條件現在該不該出門」，攤平決定「出門後舊請求怎麼辦」。OrderDesk 列表頁的 bug 幾乎總能歸到其中一層；先定位層級，再選運算子，比在四個名字之間猜來猜去有效得多。詳情頁則少了時間層、多了「一次齊步」的 `forkJoin`，但攤平層的取消仍然在——只是包在 `switchMap` 換 `id` 的那一瞬間。把這張地圖留在腦子裡，後面讀多播與 Angular 應用篇時，才知道哪些問題其實已經在本篇解完，哪些是新問題。寫管線時先標這三層，code review 也比較有共同語言。



## 為什麼本篇不談 shareReplay

列表頁若側欄與主列表都訂閱 `filter$.pipe(switchMap(list))`，沒有多播時會打兩次 API。有人會在本篇就引入 `shareReplay(1)`。本篇刻意不展開：多播有自己的訂閱時機、重播與結束後再訂閱問題，塞在組合章會變成第二個主題。先保證「一條管線選對運算子」，再在 {% post_link rxjs-7-subjects-share 多播篇 %} 處理「多條訂閱共用」。

## 毫秒數怎麼調，而不是怎麼背

`debounceTime(300)` 不是聖旨。調參時只看兩個訊號：

- Network：停手後是否仍出現一串僅差一個字元的請求。
- 體感：建議列表是否「慢半拍到令人煩躁」。

後端 P95 若已經 800 ms，前端再防抖 500 ms，客服會覺得搜尋壞了；此時應先優化查詢，而不是把防抖加長假裝保護伺服器。反之，自動完成後端很便宜時，200 ms 可能就夠。把毫秒寫進設計文件，並用 `TestScheduler` 鎖行為；不要只靠 code review 口頭約定。

# OrderDesk 一日：從打開列表到改完備註

把前面所有運算子放回一條「客服早上的操作路徑」，看每一段為什麼選這個而不是那個；這章是整合，不是新 API。

## 08:30 打開訂單列表

頁面載入，三個篩選控制項都有預設值。管線用 `combineLatest`＋各來源 `startWith`，立刻打出第一份「全部／最新／空關鍵字」列表。若漏了 `startWith`，客服會看到空白表，開始懷疑系統掛了——這是本篇第一個坑的現場版。

查詢本體是 `switchMap`：客服若立刻改排序，舊的首查要能取消。這裡還沒需要 `debounceTime`，因為下拉不是打字風暴。

## 08:31 在關鍵字框打「latte」

每個字元先 `trim`，再 `debounceTime(300)`，再 `distinctUntilChanged`，最後才 `switchMap` 搜尋。客服連續輸入時，Network 面板不該出現一串被取消的 `q=l`、`q=la`；理想上只有停手後的一次 `q=latte`。若你仍看到每個字元都出門，代表防抖沒接上，或接在錯誤的來源上（例如防抖了 `combineLatest` 整組，導致改排序也被拖 300 ms——應只防抖 keyword 那一條）。

## 08:32 點進 A-1003 詳情

路由 `id` 變更，`switchMap` 啟動 `forkJoin` 拉訂單、運送、付款。運送服務若 503，`safe` 讓頁面其餘部分仍可看；訂單本身失敗才整頁 error。客服連點下一張訂單時，上一輪還沒回來的請求要被取消——這是攤平，不是 `forkJoin` 自己的能力。

## 08:35 修改備註並自動儲存

備註欄的 `valueChanges` 走 `debounceTime(500)`→`distinctUntilChanged`→`concatMap(patch)`。停手後才寫入；寫入排隊避免 lost update。這裡不要用 `switchMap`：取消中的 PATCH 可能讓伺服器停在半句話。若產品經理堅持「只要最後一份文案」，要在 API 契約上接受覆寫語意，並最好帶版本號。

## 08:40 批次勾選匯出發票

回到上一篇的 `mergeMap(fn, 3)`：本篇的組合／時間運算子幫不上「並行上限」，不要硬用 `forkJoin` 塞 40 個來源——那會一次開 40 條連線，和無上限 `mergeMap` 一樣危險。`forkJoin` 適合「已知少數幾條、必須齊步」的初始化，不適合動態長列表。

## 一張心智圖

{% mermaid graph TB %}
L["列表頁"] --> CL["combineLatest 條件"]
CL --> DB["keyword debounce／distinct"]
DB --> SM1["switchMap 查列表"]
D["詳情頁"] --> SM2["switchMap 依 id"]
SM2 --> FJ["forkJoin 並行初始化"]
N["備註自動儲存"] --> DB2["debounce／distinct"]
DB2 --> CM["concatMap PATCH"]
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class CL,DB,SM1,FJ,CM pick
{% endmermaid %}

讀完若能不看文件畫出這張圖，本篇與上一篇的接縫就算接上了。接下來若要讓多個元件共享同一份 `filter$` 而不重複打 API，再進入多播篇。

## 常見錯誤訊息與對應

實作時 Console／畫面常見的「症狀 → 原因 → 修法」：

- 列表永遠不載入 → 某個 `valueChanges` 沒 `startWith`，`combineLatest` 未湊齊 → 補目前值。
- 首屏晚 300 ms → `startWith` 放在 `debounceTime` 前 → 調整順序或拆流。
- 詳情一直 loading → `forkJoin` 含永不完成來源 → `take(1)` 或換運算子。
- 搜尋結果閃回舊資料 → 防抖後仍用 `mergeMap` → 改 `switchMap`。
- 自動儲存偶發舊文案覆蓋新文案 → 寫入用了 `mergeMap`／`switchMap` → 改 `concatMap` 或帶版本號。
- 測試偶發失敗 → 真實 `setTimeout` 斷言防抖 → 改 `TestScheduler`。

這些症狀沒有一個是「RxJS 壞了」；全都是選錯組合／時間／攤平策略。把症狀對回本篇的心智圖，通常比再讀一次 API 文件快。

# 版本與棄用

RxJS 7.8.2 對組合／時間運算子的棄用寫法、文件入口，以及回查時要鎖定的行為合約。

## 7.x 棄用、8 會移除

這篇的運算子在 RxJS 7.8.2 都是現行 API，要留意的是 7.x 對舊寫法的棄用：

- 展開參數的 `combineLatest(a$, b$)` 與 `forkJoin(a$, b$)`：改傳陣列 `combineLatest([a$, b$])`，或物件形式 `combineLatest({ a: a$, b: b$ })`。
- pipe 裡的靜態寫法如 `source$.pipe(combineLatest(other$))`、`zip`、`merge`、`concat`：改用 `combineLatestWith`、`zipWith`、`mergeWith`、`concatWith`。
- 帶 resultSelector 或 scheduler 參數的舊簽章：改用 `map` 處理結果，改用 `observeOn`／`subscribeOn` 處理排程。

`forkJoin` 與 `combineLatest` 的物件（dictionary）形式在 7.x 可用，型別推導能保留每個欄位各自的型別。RxJS 7 官方文件列出的 TypeScript 最低版本是 4.2；你的專案實際用哪個 TypeScript，以自己的 `package.json` 為準。

{% blockquote RxJS https://rxjs.dev/api/index/function/combineLatest %}
combineLatest：Combines multiple Observables to create an Observable whose values are calculated from the latest values of each of its input Observables.
{% endblockquote %}

其餘運算子的官方頁：

- [forkJoin](https://rxjs.dev/api/index/function/forkJoin)
- [withLatestFrom](https://rxjs.dev/api/index/function/withLatestFrom)
- [debounceTime](https://rxjs.dev/api/index/function/debounceTime)
- [distinctUntilChanged](https://rxjs.dev/api/index/function/distinctUntilChanged)
- [TestScheduler 與 marble 測試](https://rxjs.dev/guide/testing/marble-testing)

## 執行環境

時間運算子依賴排程器（預設 async scheduler），在瀏覽器與 Node 皆可用。本篇沒有瀏覽器專屬 API 依賴；若與 Angular `HttpClient` 搭配，取消行為仍回到上一篇的 `AbortController`。

{% caniuse abortcontroller %}

## 行為合約重點

- `combineLatest`／`forkJoin`／`debounceTime`／`distinctUntilChanged` 的語意與 7.x 棄用說明見上方文件連結。
- 示範的毫秒輸出允許實跑數 ms 誤差，先後順序應不變。
- scroll／resize 的實際事件頻率、後端速率限制的最佳 `debounce` 毫秒，依瀏覽器與後端而定，本篇不給單一魔法數字。

# 專有名詞中英對照

## 組合：combineLatest 與篩選表單

- 組合最新值（combineLatest）：每個來源都發過值之後，任一來源有新值就輸出各來源最新值的一組。
- 初始值（initial value）：訂閱當下立即發出的值；`valueChanges` 沒有，要用 `startWith` 補。
- 起始值運算子（startWith）：在流的最前面插入指定的值。
- 暫時不一致狀態（glitch）：同源連動的多個來源逐一更新，輸出出現一組實際不存在的中間組合。
- 推送模型／拉取模型（push／pull model）：Observable 由來源主動通知，signal 則在讀取時才計算。

## 組合兄弟

- 帶最新值（withLatestFrom）：只在主流發值時，附上其他流目前最新的值。
- 配對合併（zip）：依序把各來源的第 n 個值配成一組。
- 合流（merge）：把多個來源的值依到達順序混進同一條流。
- 組合最新值（pipe 版）（combineLatestWith）：在 pipe 內與其他來源做 combineLatest 的運算子。

## forkJoin：並行初始化

- 併發合併（forkJoin）：等所有來源完成，輸出各來源最後一個值組成的一組結果。
- 瀑布式請求（request waterfall）：請求逐個串行，總時間為各請求之和。
- 空可觀察物件（EMPTY）：不發任何值、立刻完成的 Observable。
- 部分降級（graceful degradation）：非關鍵資料失敗時以預設值取代，其餘功能照常運作。
- 取第一個值（first／take）：取得來源的第一個（或前幾個）值之後就完成並退訂。

## 時間：debounceTime 與 distinctUntilChanged

- 防抖（debounceTime）：來源安靜滿指定毫秒後，才放行最後一個值。
- 節流（throttleTime）：放行第一個值，之後指定毫秒內的值丟棄。
- 稽核時間（auditTime）：等指定毫秒後放行這段期間的最後一個值。
- 取樣時間（sampleTime）：每隔指定毫秒取樣目前最新值。
- 相鄰去重（distinctUntilChanged）：與上一個放行的值相同就丟棄，預設以 `===` 比較。
- 依鍵相鄰去重（distinctUntilKeyChanged）：依物件某個鍵做相鄰去重。
- 比較函式（comparator）：自訂「兩個值是否相同」的判斷函式。
- 虛擬時間（virtual time）：`TestScheduler` 在 run 模式下以邏輯時鐘取代真實時間，一格為 1 ms。
- 彈珠測試（marble testing）：用 marble 字串描述輸入與預期輸出，驗證時間相關的運算子。
- 非同步排程器（asyncScheduler）：時間運算子預設使用的排程器。
