---
title: 'NgRx 22.0.1 非同步：rxMethod、withEntities 入門'
categories:
  - 前端
  - Angular
tag:
  - NgRx
  - Angular
  - RxJS
date: 2027-03-21 12:00:00
updated: 2027-03-21 12:00:00
---

![](assets/images/banner/angular.png)

OrderDesk 的訂單列表一旦要在多個頁面共用，載入、篩選、取消、下單這幾件事就會開始互相踩：舊請求蓋掉新結果、失敗後轉圈圈停不下來、取消一張單要整份清單重抓。這篇用 NgRx SignalStore 的 `rxMethod` 管非同步、`withEntities` 管訂單集合，並把「副作用該放在哪一層」的錯與對攤開來比。閱讀順序：手寫載入的三種壞法 → `rxMethod` 的輸入與生命週期 → 展平運算子與四種動作 → 錯誤處理與 `tapResponse` → `withEntities` 與更新函式 → 完整 OrdersStore → 副作用位置 → 元件與可觀察行為 → 測試 → 搜尋防抖與複合輸入 → 請求狀態模式 → 怎麼選 → 官方文件 → 名詞。

<!-- more -->

本篇鎖定 `@ngrx/signals` 22.0.1、Angular 22.2.7、RxJS 7.8.2，是 NgRx SignalStore 系列的第三篇；`signalStore`、`withState`、`withMethods`、`withComputed`、`withHooks` 的基本形狀見 {% post_link ngrx-22-signal-store-basics NgRx SignalStore 基礎 %}，本篇直接使用而不重講；下一篇 {% post_link ngrx-22-entities-relations 實體與關聯 %} 接著處理訂單與品項的正規化。RxJS 運算子的行為（`switchMap`、`exhaustMap` 的取消與丟棄）見 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}，與 Angular 的邊界見 {% post_link rxjs-7-angular RxJS 7.8.2 與 Angular 的邊界 %}。什麼時候該上 Store 見 {% post_link ngrx-22-why-signal-store 選型入門 %}。

{% note info %}
**範例怎麼讀**
有檔名的區塊可存成同名檔，假設 standalone 元件、`strict` 設定，路徑以 `src/app/` 為根；需安裝 `@ngrx/signals@22.0.1` 與 `@ngrx/operators`（`tapResponse` 在 `@ngrx/operators`，不在 `@ngrx/signals`）。API 對齊 ngrx.io 的 SignalStore／Entity Management／RxJS Integration。金額與競態時間線依 HTTP 取消語意與文件；在自己專案用 Network 面板看請求是否標示 canceled，並用單元測試斷言 `entityMap` 與旗標。領域模型與 API service 本篇開頭定義一次，後面不重複貼整份；命名用 OrderDesk 的訂單、品項、狀態分頁。模板的雙花括號只出現在程式碼圍欄內。
{% endnote %}

# 為什麼手寫 subscribe 會在 OrderDesk 踩雷

客服後台的狀態分頁與「取消／下單」一旦用 `withMethods` 裡直接 `subscribe` 或 `await`，會在哪三個結構性位置壞掉；先把痛點攤開，後面的 `rxMethod` 才有落點。

## OrderDesk 訂單列表的第一版情境

OrderDesk 櫃檯有一個訂單列表頁：上方一排狀態分頁（全部、已下單、已出貨、已取消），中間是清單，右側可點「取消」。客服一天會連續切分頁、連點重新整理、偶爾在慢網路上操作。第一版 store 把訂單放在陣列裡，載入寫成最直覺的 `subscribe`——單獨測每一個動作都正常，壞在「連續操作」與「失敗」。

領域型別與 API（後面各章共用）。`Order` 的 `items` 目前仍是巢狀陣列，下一篇才處理正規化：

```ts order-model.ts
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';
export type StatusFilter = OrderStatus | 'all';

export interface OrderItem {
  readonly lineId: string;
  readonly sku: string;
  readonly name: string;
  readonly price: number;
  readonly qty: number;
}

export interface Order {
  readonly id: string;
  readonly customer: string;
  readonly status: OrderStatus;
  readonly placedAt: string; // ISO 日期字串
  readonly items: readonly OrderItem[];
  readonly note?: string;
}

// 下單時送出的內容：id、status、placedAt 由伺服器決定
export interface CreateOrderRequest {
  readonly customer: string;
  readonly items: readonly OrderItem[];
  readonly note?: string;
}
```

```ts order-api.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import type { Observable } from 'rxjs';
import type { CreateOrderRequest, Order, StatusFilter } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderApi {
  readonly #http = inject(HttpClient);

  // 'all' 不帶 status 參數，其餘由伺服器篩選
  list = (status: StatusFilter): Observable<Order[]> =>
  this.#http.get<Order[]>('/api/orders', { params: status === 'all' ? {} : { status } });

  place = (request: CreateOrderRequest): Observable<Order> =>
  this.#http.post<Order>('/api/orders', request);

  cancel = (id: string): Observable<Order> =>
  this.#http.post<Order>(`/api/orders/${id}/cancel`, {});

  // 互不影響的標註（例如「已電話確認」）；mergeMap 章會用到
  annotate = (id: string, note: string): Observable<Order> =>
  this.#http.patch<Order>(`/api/orders/${id}`, { note });
}
```

錯寫法的 store：

```ts orders.store.wrong.ts
import { inject } from '@angular/core';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import { OrderApi } from './order-api';
import type { Order, StatusFilter } from './order-model';

interface OrdersState {
  orders: Order[];
  status: StatusFilter;
  isLoading: boolean;
  error: string | null;
}

export const OrdersStoreWrong = signalStore(
  { providedIn: 'root' },
  withState<OrdersState>({ orders: [], status: 'all', isLoading: false, error: null }),
  withMethods((store, api = inject(OrderApi)) => ({
  setStatus: (status: StatusFilter) => patchState(store, { status }),
  load(): void {
    patchState(store, { isLoading: true, error: null });
    api.list(store.status()).subscribe({
      next: (orders) => patchState(store, { orders, isLoading: false }),
      // 沒有 error 分支——失敗時 isLoading 永遠 true
    });
  },
  cancel(id: string): void {
    api.cancel(id).subscribe({
      next: (order) =>
      patchState(store, {
        orders: store.orders().map((o) => (o.id === order.id ? order : o)),
      }),
    });
  },
})),
);
```

元件的分頁點擊就是 `store.setStatus(s); store.load();`。看起來乾淨，三種壞法都藏在「連續操作」裡。

## 錯法一：競態——舊回應蓋掉新結果

客服先點「已下單」（伺服器忙，1.8 秒才回），0.5 秒後改點「已出貨」（0.4 秒回）。回應的順序跟請求相反，畫面最後停在已下單的資料，但分頁高亮的是「已出貨」。

{% mermaid graph LR %}
A["t=0s<br/>點已下單<br/>送出請求 A"] --> B["t=0.5s<br/>點已出貨<br/>送出請求 B"]
B --> C["t=0.9s<br/>B 回來<br/>顯示已出貨 OK"]
C --> D["t=1.8s<br/>A 才回來<br/>覆蓋成已下單 錯"]
classDef ok fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef fail fill:#f8d7da,stroke:#842029,color:#842029
class C ok
class D fail
{% endmermaid %}

機制很簡單：每一次 `load()` 都獨立 `subscribe`，兩個訂閱互不相識。後回來的那個一定贏，不管它是不是「目前選中的分頁」。TypeScript 不會警告，單元測試若只測「單次載入成功」也抓不到。

在 DevTools 的 Network 面板你會看到兩個 GET 都成功（200），沒有 canceled——因為根本沒人取消第一個請求。這就是和後面 `switchMap` 寫法最明顯的差異：錯法會讓兩個請求都跑完並寫入；對的寫法會讓第一個在第二個送出時被標成 canceled。

## 錯法二：失敗後狀態卡住

`subscribe` 只寫了 `next`。請求回 500 時，`isLoading` 永遠是 `true`，列表轉圈圈，使用者沒有任何訊息也沒有重試入口。RxJS 7 對未處理的錯誤會丟到全域（`reportUnhandledError`），Console 有紅字，但 store 的狀態沒有人去收尾。

勉強補上 `error` 分支可以關掉旗標，但仍是「每次呼叫一個新訂閱」：

```ts load-with-error.barely.ts
load(): void {
  patchState(store, { isLoading: true, error: null });
  api.list(store.status()).subscribe({
    next: (orders) => patchState(store, { orders, isLoading: false }),
    error: (e: HttpErrorResponse) => patchState(store, { isLoading: false, error: e.message }),
  });
}
```

這份修好了「卡住」，沒修好競態：兩個請求都可能寫入 `orders`，後到的仍會蓋掉。錯誤處理與競態是兩件事，不要以為寫了 `error` 就完整。

## 錯法三：重複觸發與 await 的假安全感

客服手快連點「重新整理」三下，三個請求同時在飛，三次 `patchState` 依序發生，中間 `isLoading` 被第一個回應提前設成 `false`，後面兩個還在跑。畫面短暫顯示「沒在載入」，接著又被後到的資料改寫一次。

另一種常見寫法是把 `subscribe` 換成 `async`／`firstValueFrom`，以為就比較安全：

```ts orders.store.await.wrong.ts
import { firstValueFrom } from 'rxjs';

// 勉強：有 try/finally，仍是每次一個獨立 Promise，無法取消舊請求
async load(): Promise<void> {
  patchState(store, { isLoading: true, error: null });
  try {
    const orders = await firstValueFrom(api.list(store.status()));
    patchState(store, { orders, isLoading: false });
  } catch (e) {
    const msg = e instanceof HttpErrorResponse ? e.message : '未知錯誤';
    patchState(store, { isLoading: false, error: msg });
  }
}
```

`await` 讓錯誤收尾變好寫，但沒有給你「新條件來了舊請求怎麼辦」的語意。連續切分頁時，較慢的那個 Promise 仍會在較快的之後 resolve，一樣覆蓋。Promise 沒有內建的取消鏈接到 Angular `HttpClient` 的退訂；要自己傳 `AbortSignal` 或改回 Observable 管線。

三個問題的共同原因是：每次呼叫都把「這次請求」變成一個沒人管理的獨立生命。我們需要的是**一條長壽的管線**，請求是流過它的資料，管線決定「新的來了舊的怎麼辦」「失敗了怎麼辦」。這就是 `rxMethod`。

## 用時間線把三種壞法對到畫面

假設客服在慢網路（每個列表請求約 1～2 秒）做這組操作，手寫 `subscribe` 版與後面的 `rxMethod` 版對照：

1. t=0.0s：點「已下單」，轉圈開始。
2. t=0.4s：改點「已出貨」。手寫版會再開第二個請求，轉圈維持；正確版會 canceled 第一個。
3. t=0.9s：「已出貨」回來。兩版畫面都短暫正確。
4. t=1.8s：手寫版的「已下單」才回來，列表被蓋成已下單，分頁高亮卻是已出貨——客服會回報「篩選壞了」。正確版沒有這一步。
5. t=2.0s：點重新整理，伺服器回 500。手寫且沒寫 `error` 的版本轉圈永不停；有寫 `error` 但外層 `catchError` 的 `rxMethod` 會在下一次點擊時整條管線無反應。

把這條時間線寫進測試（用 `Subject` 控制完成順序）比口頭說「注意競態」有用。本篇測試章有最小範例。

## 陣列更新本身也在放大痛

第一章的 `cancel` 還用 `orders.map(...)` 換掉整份陣列。單筆取消會讓所有讀 `orders` 的 `computed` 與 `@for` 認為整份清單變了。列表 200 筆時，DOM 的 `track` 能保住節點，但每一列的綁定仍會走一輪比對。`withEntities` 把「單筆引用替換」變成預設，後面章節會接到同一條時間線的取消操作上。

{% note danger %}
**不要在 computed 裡 subscribe**
有人為了「status 一變就載入」，把 API 呼叫塞進 `withComputed`。`computed` 是純函式，會被惰性且重複求值；在裡面發請求，次數不可預期，也無法取消。這比手寫 `subscribe` 更糟，後面「副作用該放在哪裡」會再拆一次。
{% endnote %}

{% note info %}
**跟基礎篇的分工**
`withState`／`withMethods`／`patchState` 的同步寫法見 {% post_link ngrx-22-signal-store-basics Store 基礎 %}。本篇假設你已經會寫一個沒有 HTTP 的購物車 store；若還不熟受保護狀態與 `with*` 順序，先回基礎篇再往下。
{% endnote %}

# rxMethod 的輸入與生命週期

`rxMethod` 是什麼、能吃哪三種輸入、管線何時建立／何時退訂，以及 OrderDesk 為什麼要把 `status` signal 直接餵進去。

## rxMethod 是一條常駐的管線

`rxMethod<T>(pipe(...))` 從 `@ngrx/signals/rxjs-interop` 匯入。你給它一條 RxJS 運算子管線，它回傳一個普通函式；每次呼叫函式，就是把一個值丟進那條管線。管線只建立一次、一直活著，直到注入器（injector）被銷毀才自動退訂。

```ts rxmethod-basic.ts
import { pipe, tap, map } from 'rxjs';
import { rxMethod } from '@ngrx/signals/rxjs-interop';

// 必須在注入情境內建立（元件欄位、service 欄位、withMethods 工廠都算）
const logTotal = rxMethod<number>(
  pipe(
    map((price) => price * 1.05), // 含稅
    tap((v) => console.log('含稅', v)),
  ),
);

logTotal(100); // Console：含稅 105
logTotal(200); // Console：含稅 210
```

重點是「一條管線、多次餵值」。這跟 `subscribe` 每次建立一個新訂閱完全不同，也是能處理競態的原因：展平運算子活在同一條管線裡，才看得到前一個內層 Observable。

回傳的函式還有一個細節：呼叫時若傳的是靜態值，管線立刻收到；若傳的是 signal 或 Observable，會建立一條**輸入訂閱**，之後每個新值再推進管線。銷毀時兩層訂閱都會清掉。

## 三種輸入：值、signal、Observable

型別 `T` 的 `rxMethod`，函式簽章接受 `T`、`Signal<T>`（或回傳 `T` 的計算函式）、`Observable<T>` 三種。三種不是「哪個比較進階」，而是三種不同的事件來源；混用同一條管線卻不統一來源，是自己製造競態的常見方式。

```ts rxmethod-inputs.ts
import { signal } from '@angular/core';
import type { Observable } from 'rxjs';
import type { StatusFilter } from './order-model';

declare const loadOrders: (input: StatusFilter | (() => StatusFilter) | Observable<StatusFilter>) => void;
declare const status$: Observable<StatusFilter>;

const status = signal<StatusFilter>('all');

loadOrders('placed'); // 靜態值：管線跑一次
loadOrders(status); // signal：現在跑一次，之後 status 每變一次就再跑一次
loadOrders(() => status()); // 計算函式：可在裡面組合多個 signal
loadOrders(status$); // Observable：每發出一個值就跑一次
```

OrderDesk 最有用的是 signal 輸入：把 `status` signal 傳進去，分頁一換，管線自動收到新值，**元件不用再手動呼叫載入方法**，連「改完狀態記得再載入」這個容易漏的步驟都消失。客服只點分頁按鈕，按鈕只呼叫 `setStatus`；載入變成狀態的後果，而不是另一個要記得呼叫的命令。

靜態值仍有位置：單元測試、下拉重新整理按鈕、路由 resolver 拿到明確參數後呼叫一次。Observable 輸入適合「本來就是流」的來源（例如 WebSocket 推送的篩選條件），不要為了用 Observable 而把 signal 先轉成 `toObservable` 再餵進來——多一層轉換就多一層排程與退訂責任。

兩個邊界要記得：

- signal 輸入是靠 effect 追蹤的，變更會等到下一輪才推進管線。同一輪同步連改兩次，管線只會看到最後一個值（實作細節以官方文件為準）。這對「初始化時連續 `patchState` 兩個欄位」通常是好事，但如果你寫了測試預期同步連續兩次載入，會失敗。
- 在注入情境外用 signal 或 Observable 呼叫，需要明確傳入 `{ injector }`，否則沒有人能在銷毀時退訂；官方文件已標示這種用法是棄用狀態，優先在 `withHooks`／`withMethods`／元件建構時建立訂閱。
- 計算函式每次被讀都會建立依賴追蹤；函式內只讀與篩選有關的 signal，不要順便讀 `entities()` 或 `error()`，否則集合一更新又觸發載入，形成迴圈。

## 在 withHooks 綁定 signal 輸入

正確的綁法是 `onInit` 裡把 store 自己的 signal 交給 `rxMethod`，只綁一次：

```ts bind-status.ts
withHooks({
  onInit: (store) => {
    // store.status 是 withState 產生的 signal；之後 setStatus 一改，loadOrders 自動重跑
    store.loadOrders(store.status);
  },
}),
```

元件只負責改狀態，不再呼叫載入：

```ts set-status-only.ts
// 對：分頁按鈕只改 status
store.setStatus('shipped');

// 錯：又手動 load 一次——會跟 signal 輸入重複觸發
store.setStatus('shipped');
store.loadOrders('shipped');
```

若你同時用靜態值呼叫與 signal 綁定，管線會收到兩邊的值，等於自己製造競態。選一種輸入來源，貫穿整條功能。

## 手動清理與回傳的 Subscription

`rxMethod` 回傳的函式，每一次呼叫（無論傳值、signal 還是 Observable）都會回傳一個 `Subscription`。多數情況你不需要握住它：store 銷毀時注入器會清。需要「中途停掉這一次輸入訂閱」時才 unsubscribe，例如暫時停用自動載入：

```ts pause-autoload.ts
import type { Subscription } from 'rxjs';

let autoLoadSub: Subscription | undefined;

withHooks({
  onInit: (store) => {
    autoLoadSub = store.loadOrders(store.status);
  },
  onDestroy: () => {
    autoLoadSub?.unsubscribe();
  },
}),
```

`onDestroy` 裡再退訂一次通常是多餘的（注入器已會清），但在「同一頁生命週期內暫停／恢復自動載入」時，握住 `Subscription` 就有意義。

{% note info %}
**跟 signalMethod 的差異**
NgRx 另有 `signalMethod`：輸入是 signal／值，管線是同步的 signal 世界，不走 RxJS。本篇處理 HTTP 與取消／排隊，所以用 `rxMethod`。只有同步派生、不需要展平運算子時，才考慮 `signalMethod`。
{% endnote %}

# 展平運算子與 OrderDesk 四種動作

`switchMap`、`exhaustMap`、`concatMap`、`mergeMap` 各解決什麼問題；OrderDesk 的載入、下單、取消、批次標註各該用哪一個；選錯會在伺服器與畫面上留下什麼痕跡。

## 展平運算子決定新值來的時候舊的怎麼辦

`rxMethod` 的管線裡，真正決定行為的是展平（flattening）運算子。它不是「語法糖」，而是競態策略本身。四個運算子的差異可以記成一張決策：

{% mermaid graph TB %}
Q["新的輸入來了<br/>舊的內層還在飛？"] --> S{"要取消舊的？"}
S -->|"要，舊結果已無意義"| SW["switchMap<br/>載入列表／搜尋"]
S -->|"不要"| K{"要丟掉新的？"}
K -->|"要，進行中不重入"| EX["exhaustMap<br/>下單／付款"]
K -->|"不要"| O{"要保順序？"}
O -->|"要排隊"| CC["concatMap<br/>取消多張單"]
O -->|"可並行"| MM["mergeMap<br/>互不影響的標註"]
classDef pick fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class SW,EX,CC,MM pick
{% endmermaid %}

## 載入列表：switchMap

新的條件來了，舊請求結果已經沒有意義，取消它。這就解掉第一章的競態；退訂時 HTTP 請求會被取消，Network 面板可看到前一個請求標示 canceled。

```ts load-switchmap.ts
import { pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { patchState } from '@ngrx/signals';

// 片段：放在 withMethods 內
loadOrders: rxMethod<StatusFilter>(
pipe(
tap(() => patchState(store, { isLoading: true, error: null })),
switchMap((status) =>
api.list(status).pipe(
  tapResponse({
  next: (orders) => patchState(store, { orders, isLoading: false }),
  error: (e: HttpErrorResponse) => patchState(store, { isLoading: false, error: e.message }),
}),
),
),
),
),
```

可觀察結果：連點「已下單」再點「已出貨」，Network 只留下最後一個成功回應寫入 store；第一個是 canceled，不會觸發 `next`。

## 下單：exhaustMap

送出中不接受第二次，連點「送出訂單」只會有一筆。新的點擊在內層還在飛時被丟棄，不會取消已送出的 POST——這點和 `switchMap` 完全相反。

```ts place-exhaustmap.ts
placeOrder: rxMethod<CreateOrderRequest>(
pipe(
exhaustMap((request) =>
api.place(request).pipe(
  tapResponse({
  next: (order) => patchState(store, { orders: [order, ...store.orders()], lastPlacedId: order.id }),
  error: (e: HttpErrorResponse) => patchState(store, { error: e.message }),
}),
),
),
),
),
```

選錯的後果很具體：下單用 `switchMap`，連點兩下會取消第一個請求，但伺服器可能已經收到並建單，畫面卻顯示失敗或只顯示第二筆——**會改變伺服器資料的動作，不要用會「取消在途請求」的運算子。**

## 取消訂單：concatMap

每一次取消都要送、且要照順序，排隊執行。客服連續取消三張單，三個 POST 依序完成，不會並行打亂樂觀更新的還原邏輯。

```ts cancel-concatmap.ts
cancelOrder: rxMethod<string>(
pipe(
concatMap((id) => {
  const previous = store.orders().find((o) => o.id === id)?.status;
  // 樂觀：先改畫面
  patchState(store, {
    orders: store.orders().map((o) => (o.id === id ? { ...o, status: 'cancelled' as const } : o)),
  });
  return api.cancel(id).pipe(
    tapResponse({
    next: (order) =>
    patchState(store, {
      orders: store.orders().map((o) => (o.id === order.id ? order : o)),
    }),
    error: (e: HttpErrorResponse) => {
      if (previous) {
        patchState(store, {
          orders: store.orders().map((o) => (o.id === id ? { ...o, status: previous } : o)),
        });
      }
      patchState(store, { error: e.message });
    },
  }),
  );
}),
),
),
```

若改用 `switchMap`：快速取消兩張單，第一張的請求被中止，伺服器那邊狀態不明，樂觀更新也可能被第二張的失敗還原邏輯帶歪。

## 互不影響的標註：mergeMap

對不同訂單的獨立操作（例如批次加上「已電話確認」標籤），A 單與 B 單互不影響，可並行；同一張單要小心，順序不保證。

```ts annotate-mergemap.ts
annotate: rxMethod<{ id: string; note: string }>(
pipe(
mergeMap(({ id, note }) =>
api.annotate(id, note).pipe(
  tapResponse({
  next: (order) =>
  patchState(store, {
    orders: store.orders().map((o) => (o.id === order.id ? order : o)),
  }),
  error: (e: HttpErrorResponse) => patchState(store, { error: e.message }),
}),
),
),
),
),
```

{% note warning %}
**同一資源不要混用 mergeMap 與樂觀更新**
若同一張訂單可能被連續點兩次，`mergeMap` 不保證完成順序，樂觀更新的「previous」還原會打架。同一資源的寫入用 `concatMap` 或 `exhaustMap`。
{% endnote %}

## 錯／勉強／正確：同一載入需求的三種寫法

把第一章的載入需求並排一次：

```ts load-compare.wrong.ts
// 錯：每次 subscribe，無取消
load(): void {
  api.list(store.status()).subscribe((orders) => patchState(store, { orders }));
}
```

```ts load-compare.barely.ts
// 勉強：手動保留上一個 Subscription，自己 unsubscribe
#sub?: Subscription;
load(): void {
  this.#sub?.unsubscribe();
  this.#sub = api.list(store.status()).subscribe({
    next: (orders) => patchState(store, { orders, isLoading: false }),
    error: (e: HttpErrorResponse) => patchState(store, { isLoading: false, error: e.message }),
  });
}
```

```ts load-compare.right.ts
// 對：rxMethod + switchMap，管線常駐，signal 輸入自動重跑
loadOrders: rxMethod<StatusFilter>(
pipe(
tap(() => patchState(store, { isLoading: true, error: null })),
switchMap((status) =>
api.list(status).pipe(
  tapResponse({
  next: (orders) => patchState(store, { orders, isLoading: false }),
  error: (e: HttpErrorResponse) => patchState(store, { isLoading: false, error: e.message }),
}),
),
),
),
),
```

勉強寫法在「單一方法」時能工作，但每個方法都要自己管 Subscription、自己決定取消策略、自己在銷毀時清——等於手刻了一個殘缺的 `rxMethod`。集合一多就漏。

# 錯誤處理與 tapResponse

為什麼錯誤必須接在展平運算子的內層；`tapResponse` 做了什麼；`finalize` 搭配 `switchMap` 為什麼會讓載入旗標閃一下。

## 錯誤若穿出外層，管線就死了

RxJS 的錯誤會讓整條管線結束；`rxMethod` 的管線也不例外。錯誤如果穿出外層，之後不論再呼叫幾次這個方法，都沒有任何反應——這是最難查的 bug 之一：第一次失敗後，分頁怎麼點都沒有 Network 請求。

```ts rxmethod-error.wrong.ts
// 錯：catchError 放在外層。第一次失敗後管線結束，之後 load(...) 永遠沒反應
load: rxMethod<StatusFilter>(
pipe(
switchMap((status) => api.list(status)),
tap((orders) => patchState(store, { orders, isLoading: false })),
catchError(() => EMPTY),
),
),
```

這份看起來有處理錯誤，但 `catchError` 回傳 `EMPTY` 會讓**整條外層管線**以完成收場。對的位置是展平運算子的內層，錯誤只殺掉「這一次請求」的內層 Observable，外層繼續活著。

## tapResponse：強制 error，且不殺死外層

`@ngrx/operators` 的 `tapResponse` 把「成功副作用 + 錯誤副作用 + 內層 catch 成 EMPTY」包成一個運算子，而且**強制你寫 error 分支**。NgRx 22 已移除舊的 callback 多參數簽名，只接受物件形式：

```ts tap-response-shape.ts
tapResponse({
  next: (orders: Order[]) => patchState(store, { orders, isLoading: false }),
  error: (e: HttpErrorResponse) => patchState(store, { isLoading: false, error: e.message }),
  // 可選
  complete: () => {},
  finalize: () => {},
});
```

對應的正確管線：

```ts rxmethod-error.right.ts
load: rxMethod<StatusFilter>(
pipe(
tap(() => patchState(store, { isLoading: true, error: null })),
switchMap((status) =>
api.list(status).pipe(
// 內層：每次請求自己一條
  tapResponse({
  next: (orders) => patchState(store, { orders, isLoading: false }),
  error: (e: HttpErrorResponse) => patchState(store, { isLoading: false, error: e.message }),
}),
),
),
),
),
```

`tapResponse` 內部大致是 `tap({ next, complete })` + `catchError` 呼叫 `error` 後回傳 `EMPTY`，再加上可選的 `finalize`。它不是魔法，是把「容易放錯層」的模式固定下來。

## finalize 與 switchMap 的順序陷阱

`finalize` 不論成功、失敗、被取消都會執行，看起來最適合收尾載入旗標，但搭配 `switchMap` 有一個順序陷阱。

連點兩個分頁時，順序是：

1. 外層 `tap` 先把 `isLoading` 設為 `true`。
2. `switchMap` 收到新值，先退訂舊的內層，再訂閱新的內層。
3. 舊內層被退訂時 `finalize` 會執行，把 `isLoading` 設回 `false`。
4. 新請求還在飛，畫面短暫變成「沒在載入」。

{% note warning %}
**finalize 與 switchMap 的順序陷阱**
旗標只在 `next`／`error` 關閉，被取消的舊請求沒有這兩個事件，旗標就只會被最新請求關掉。需要同時有多個在途請求時（`mergeMap`），改用「在途請求數」計數器，而不是布林旗標。
{% endnote %}

```ts inflight-counter.ts
// 多請求並行時用計數，而不是 boolean
tap(() => patchState(store, { inflight: store.inflight() + 1 })),
mergeMap((id) =>
api.cancel(id).pipe(
  tapResponse({
  next: (order) => { /* ... */ },
  error: (e: HttpErrorResponse) => patchState(store, { error: e.message }),
  finalize: () => patchState(store, { inflight: Math.max(0, store.inflight() - 1) }),
}),
),
),
```

在 `mergeMap` 場景，`finalize` 是合適的，因為取消不會被「下一個輸入」自動觸發；每個內層的生命週期獨立。

## 錯誤訊息要不要進 state

OrderDesk 把 `error: string | null` 放進 state，模板用 `role="alert"` 顯示。另一種做法是只把錯誤打到監控、畫面顯示通用「載入失敗」。選擇條件：

- 使用者需要看到「為什麼失敗」並重試（權限、驗證）→ 進 state，給關閉與重試入口。
- 錯誤只給開發者（程式 bug）→ `ErrorHandler`／監控，不要用 state 塞堆疊字串。
- 不要把整個 `HttpErrorResponse` 物件放進 state：它不可序列化、測試難比對，也容易在模板洩漏內部 URL。

# 用 withEntities 管理訂單集合

訂單為什麼不該是一個陣列；`withEntities` 加了什麼進 store；載入、下單、取消各用哪個更新函式；找不到 id 時為什麼靜默無事。

## 為什麼不是陣列

`orders: Order[]` 在顯示時沒問題，在「更新單筆」時開始痛：

- 取消 `O-1043` 要寫 `orders.map(o => o.id === id ? {...o, status: 'cancelled'} : o)`。
- 找單筆要 `find`（線性掃描）。
- 收到伺服器回傳的新版訂單時，要自己判斷是新增還是取代。
- 重複的 id 沒人擋；同一個方法寫三遍就會有一遍不一致。

`withEntities` 的做法是把集合拆成**兩個 state 欄位加一個計算欄位**：

- `ids`：id 的陣列，保留順序。
- `entityMap`：id 對應實體的物件（可 O(1) 查找）。
- `entities`：由前兩者計算出的陣列，給列表顯示用。

{% mermaid graph LR %}
I["ids<br/>順序真相"] --> E["entities()<br/>computed 陣列"]
M["entityMap<br/>查找真相"] --> E
E --> U["模板 @for"]
classDef state fill:#cfe2ff,stroke:#084298,color:#084298
classDef view fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class I,M state
class E,U view
{% endmermaid %}

`ids` 與 `entityMap` 是真正的 state，`entities` 是 computed。預設實體必須有 `id` 欄位，型別是 `string` 或 `number`；`Order` 剛好符合。主鍵不叫 `id` 時用 `entityConfig` 的 `selectId`（下一篇兩個集合會大量用到）。

## 各更新函式的語意

換狀態分頁時，伺服器回的是「這個條件下的完整清單」，用 `setAllEntities` 整批替換。其他更新函式的差別：

- `setAllEntities(list)`：整個集合換成這份，沒在清單裡的就消失。換分頁用它。
- `setEntities(list)`：逐筆新增或取代，**不會**刪掉其他筆。載入「更多」（無限捲動）用它。
- `setEntity(order)`：單筆新增或整筆取代。
- `upsertEntities(list)`：有就合併欄位（沒給的欄位保留）、沒有就新增。伺服器只推送部分欄位時用它。
- `addEntities(list)`／`addEntity`：只新增；id 已存在就**略過且不報錯**，不會覆蓋。這個靜默略過容易被誤會成「寫進去了」。
- `prependEntity(order)`：新增到最前面；新下的單要排最上面時用它。
- `updateEntity`／`updateEntities`：依 id 或 predicate 改欄位；`changes` 可以是部分物件或函式。
- `removeEntity`／`removeEntities`：依 id 或 predicate 刪除。

```ts entity-updaters.ts
import { patchState } from '@ngrx/signals';
import {
  updateEntity,
  updateEntities,
  removeEntity,
  setAllEntities,
  prependEntity,
} from '@ngrx/signals/entities';
import type { Order } from './order-model';

declare const store: /* OrdersStore 實例 */ never;

// 整批替換
patchState(store, setAllEntities([] as Order[]));

// 單筆欄位
patchState(store, updateEntity({ id: 'O-1043', changes: { status: 'cancelled' } }));

// 需要舊值時用函式
patchState(
store,
updateEntity({
  id: 'O-1043',
  changes: (o) => ({ note: `${o.note ?? ''}（已電話確認）` }),
}),
);

// 依條件批次
patchState(
store,
updateEntities({
  predicate: (o) => o.status === 'draft',
  changes: { status: 'cancelled' },
}),
);

patchState(store, removeEntity('O-1043'));
```

這幾個函式找不到對應的 id 時**不會丟錯**。這是方便也是陷阱：打錯 id 時什麼事都不會發生，也沒有訊息。需要確認時，讀 `store.entityMap()[id]` 先判斷。

## setAllEntities 與 setEntities 的現場差別

假設目前集合有 `O-1043`（placed）、`O-1044`（draft）。伺服器在「已出貨」分頁回傳只有 `O-1099`：

- `setAllEntities([O-1099])` 之後：集合只剩 `O-1099`。正確，因為分頁結果就是完整集合。
- `setEntities([O-1099])` 之後：變成三筆，`O-1043`／`O-1044` 還在。畫面會混進其他狀態的單，客服會以為篩選壞了。

無限捲動「載入更多」才用 `setEntities`／`addEntities`；分頁篩選一律 `setAllEntities`。

## 自訂 selectId 與 entityConfig（預告）

要接的 API 若主鍵不叫 `id`（例如 `orderNo`），所有 `add*`、`set*`、`update*` 的第二個參數都要帶 `{ selectId }`，`remove*` 不用（它吃的是 id 值本身）。官方建議用 `entityConfig` 把實體型別、集合名稱與 `selectId` 收在一個常數，每次傳這個常數就好。下一篇訂單與品項兩個集合會完整示範；本篇訂單主鍵叫 `id`，先用預設 `withEntities<Order>()`。

## 派生值：count 與金額放 computed，不放 state

把 `count` 存進 state、每次 `setAllEntities` 再手算一次，是巢狀陣列時代的習慣，也是過期的來源。`withComputed` 讀 `entities` 即可：

```ts entities-computed.ts
withComputed(({ entities }) => ({
  count: computed(() => entities().length),
  cancelledCount: computed(
  () => entities().filter((o) => o.status === 'cancelled').length,
  ),
  placedAmount: computed(() =>
  entities()
    .filter((o) => o.status === 'placed')
    .reduce((sum, o) => sum + o.items.reduce((s, i) => s + i.price * i.qty, 0), 0),
  ),
})),
```

解析：

- `entities()` 一變（任何更新函式），這些值在下次被讀時重算；沒人讀就不算。
- `placedAmount` 依賴巢狀 `items`：單筆改品項數量若走「整張訂單 `setEntity`」，金額會對；若你只在記憶體改了巢狀陣列裡的某個物件卻沒換 `Order` 引用，signal 可能認為沒變——這正是下一篇要拆集合的理由之一。
- 不要在 `withComputed` 裡呼叫 API 或 `patchState`。

## 排序與篩選是檢視，不是集合真相

```ts sorted-entities.ts
withComputed(({ entities, status }) => ({
  // 客戶端再篩一次：例如伺服器回 all，畫面只要 placed
  visibleOrders: computed(() => {
    const list =
    status() === 'all' ? entities() : entities().filter((o) => o.status === status());
    return [...list].sort((a, b) => b.placedAt.localeCompare(a.placedAt));
  }),
})),
```

`ids` 的順序仍是「載入或 prepend 的順序」；排序後的陣列是新的派生值。模板改讀 `visibleOrders()`，不要對 `ids` 做原地排序（那是直接修改 state）。伺服器已按狀態篩選時，客戶端不必再篩；這裡示範的是「快取了 all、本地切分頁」的折衷，和本篇主線的「每次切分頁都重打 API」是不同策略，選一個貫徹。

# 完整的 OrdersStore：載入、下單、取消

把 `rxMethod`、`withEntities`、樂觀取消與 `onInit` 綁定合成一份可跑的 store，以及元件端只剩多薄。

## OrdersStore 全文

```ts orders.store.ts
import { HttpErrorResponse } from '@angular/common/http';
import { computed, inject } from '@angular/core';
import { patchState, signalStore, withComputed, withHooks, withMethods, withState } from '@ngrx/signals';
import { prependEntity, setAllEntities, setEntity, updateEntity, withEntities } from '@ngrx/signals/entities';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { tapResponse } from '@ngrx/operators';
import { exhaustMap, concatMap, pipe, switchMap, tap } from 'rxjs';
import { OrderApi } from './order-api';
import type { CreateOrderRequest, Order, StatusFilter } from './order-model';

interface OrdersState {
  status: StatusFilter;
  isLoading: boolean;
  error: string | null;
  lastPlacedId: string | null;
}

const initialState: OrdersState = {
  status: 'all',
  isLoading: false,
  error: null,
  lastPlacedId: null,
};

export const OrdersStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withEntities<Order>(),
  withComputed(({ entities }) => ({
    count: computed(() => entities().length),
    placedAmount: computed(() =>
      entities()
        .filter((o) => o.status === 'placed')
        .reduce((sum, o) => sum + o.items.reduce((s, i) => s + i.price * i.qty, 0), 0),
    ),
  })),
  withMethods((store, api = inject(OrderApi)) => ({
    setStatus: (status: StatusFilter) => patchState(store, { status }),

    loadOrders: rxMethod<StatusFilter>(
      pipe(
        tap(() => patchState(store, { isLoading: true, error: null })),
        switchMap((status) =>
          api.list(status).pipe(
            tapResponse({
              next: (orders) => patchState(store, setAllEntities(orders), { isLoading: false }),
              error: (e: HttpErrorResponse) =>
                patchState(store, { isLoading: false, error: e.message }),
            }),
          ),
        ),
      ),
    ),

    placeOrder: rxMethod<CreateOrderRequest>(
      pipe(
        exhaustMap((request) =>
          api.place(request).pipe(
            tapResponse({
              next: (order) =>
                patchState(store, prependEntity(order), { lastPlacedId: order.id }),
              error: (e: HttpErrorResponse) => patchState(store, { error: e.message }),
            }),
          ),
        ),
      ),
    ),

    cancelOrder: rxMethod<string>(
      pipe(
        concatMap((id) => {
          const previous = store.entityMap()[id]?.status;
          if (!previous) {
            patchState(store, { error: `找不到訂單 ${id}` });
            return [];
          }
          patchState(store, updateEntity({ id, changes: { status: 'cancelled' } }));
          return api.cancel(id).pipe(
            tapResponse({
              next: (order) => patchState(store, setEntity(order)),
              error: (e: HttpErrorResponse) => {
                patchState(store, updateEntity({ id, changes: { status: previous } }), {
                  error: e.message,
                });
              },
            }),
          );
        }),
      ),
    ),

    dismissError: () => patchState(store, { error: null }),
  })),
  withHooks({
    onInit: (store) => store.loadOrders(store.status),
  }),
);
```

## 解析：這份為什麼這樣寫

- `patchState` 可以一次吃多個更新器：`patchState(store, setAllEntities(orders), { isLoading: false })`。它們合成一次狀態更新，讀取方不會看到「集合換了但 `isLoading` 還是 `true`」的中間狀態。
- 載入的旗標關閉放在 `next` 與 `error`，不放 `finalize`，避開 `switchMap` 取消順序陷阱。
- `onInit` 在注入情境內執行，所以 `store.loadOrders(store.status)` 不需要傳 injector；`status` 是 signal，之後 `setStatus` 一改，管線就收到新值。
- store 的 state 預設是受保護的：元件拿到 `store` 無法直接 `patchState(store, ...)`，只能呼叫 `withMethods` 裡定義的方法。
- `cancelOrder` 先讀 `entityMap()[id]`：找不到就設錯誤並回傳空陣列（在 `concatMap` 裡等於這次不發請求），避免 `updateEntity` 靜默無事讓使用者以為取消成功。
- `placedAmount` 仍從巢狀 `items` 加總；下一篇正規化後，總額會改由品項集合的 `computed` 算出。

## 元件端只剩薄薄一層

```ts order-list.component.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { OrdersStore } from './orders.store';
import type { StatusFilter } from './order-model';

@Component({
  selector: 'app-order-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <nav>
      @for (s of statuses; track s) {
        <button
          type="button"
          [class.active]="store.status() === s"
          (click)="store.setStatus(s)"
        >
          {{ s }}
        </button>
      }
    </nav>
    @if (store.error(); as msg) {
      <p role="alert">
        {{ msg }}
        <button type="button" (click)="store.dismissError()">關閉</button>
      </p>
    }
    @if (store.isLoading()) {
      <p>載入中…</p>
    }
    <ul>
      @for (o of store.entities(); track o.id) {
        <li>
          {{ o.id }} {{ o.customer }} {{ o.status }}
          @if (o.status !== 'cancelled') {
            <button type="button" (click)="store.cancelOrder(o.id)">取消</button>
          }
        </li>
      }
    </ul>
    <p>共{{ store.count() }}筆，已下單金額{{ store.placedAmount() }}</p>
  `,
})
export class OrderList {
  protected readonly store = inject(OrdersStore);
  protected readonly statuses: readonly StatusFilter[] = [
    'all',
    'placed',
    'shipped',
    'cancelled',
  ];
}
```

可觀察行為：

- 連點兩個分頁：Network 面板看到第一個請求是 canceled，只有最後一個請求的結果進入集合；`isLoading` 只在最新請求回來後關閉。
- 連點「取消」：同一張單會先立刻變成已取消（樂觀更新），伺服器若回錯，列表會回到原狀態並顯示錯誤。
- 連點「送出訂單」（在下單頁）：第二次點擊在第一次完成前被 `exhaustMap` 丟棄，Network 只有一個 POST。

# 副作用該放在哪裡

HTTP、通知、導頁、`patchState` 這些「做事」的程式，放在元件、`computed`、`effect`、還是 store 的 `rxMethod`，每個位置會壞在哪裡。

## 四個常見的錯位

**錯位一：寫在元件的生命週期。** 元件自己 `subscribe` 再呼叫 store 的 setter：

```ts order-list.wrong.ts
// 錯：載入邏輯散在元件，換一個頁面要抄一遍，也沒有取消與錯誤處理
ngOnInit() {
  this.api.list('all').subscribe((orders) => this.store.replaceAll(orders));
}
```

store 變成被動的容器，所有決定（展平、錯誤、旗標）都在元件。另一個頁面也要載入訂單時，只能複製。

**錯位二：寫在計算訊號裡。**

```ts store-computed.wrong.ts
// 錯：computed 裡呼叫 API。何時執行、執行幾次都不由你決定
withComputed((store, api = inject(OrderApi)) => ({
  loaded: computed(() => {
    api.list(store.status()).subscribe();
    return true;
  }),
})),
```

**錯位三：用元件的 effect 監看 signal 再呼叫 store 方法。**

```ts order-list.effect.wrong.ts
// 錯：effect 追蹤 status，再轉頭呼叫 load。多了一層排程，也沒有取消舊請求
constructor() {
  effect(() => {
    this.store.status(); // 只為了讓 effect 追蹤它
    this.store.load(); // load 是一般方法，裡面 subscribe
  });
}
```

`effect` 本身不是問題，問題是它把「資料流」寫成「事件」；`rxMethod` 的 signal 輸入已經內建這件事，而且有展平運算子處理競態。

**錯位四：先做副作用、再等結果。** 例如在 `tap` 裡，下單送出後立刻 `patchState` 加進列表、立刻導頁，但請求其實還沒成功。失敗時，列表有一筆不存在的單，使用者已經在不存在的訂單詳情頁。

## 對的位置

判斷依據只有兩條：

- 跟資料本身有關的副作用（呼叫 API、更新集合、收尾旗標、失敗還原）：放在 store 的 `rxMethod` 內層 `tapResponse` 裡。成功的 `patchState` 寫在 `next`，不是在送出當下的外層 `tap`（樂觀更新是有條件的例外）。
- 跟畫面呈現有關的副作用（導頁、對話框、焦點）：放在元件，且由 **store 的狀態**觸發，不是由 store 去呼叫 `Router`。

下單成功後要導向訂單詳情，示範做法是 store 只記下 `lastPlacedId`，元件在模板裡給出連結：

```ts place-order.component.ts
@if (store.lastPlacedId(); as id) {
  <p>已下單：<a [routerLink]="['/orders', id]">查看訂單 {{ id }}</a></p>
}
```

這樣 store 不依賴 `Router`，測試時不必替身；元件也沒有「請求還沒成功就導頁」的可能。真的需要自動導頁，用路由層的 resolver 或元件裡讀 `lastPlacedId` 的單次處理，不要在 `tap` 裡做。

{% mermaid graph LR %}
A["元件<br/>store.placeOrder(request)"] --> B["rxMethod 管線<br/>exhaustMap"]
B --> C["OrderApi.place<br/>HTTP POST"]
C --> D["tapResponse.next<br/>patchState"]
D --> E["entities / lastPlacedId<br/>signal 更新"]
E --> F["模板重新讀取<br/>顯示連結"]
C -.失敗.-> G["tapResponse.error<br/>patchState error"]
classDef side fill:#fff3cd,stroke:#997404,color:#664d03
classDef pure fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class C,D,G side
class E,F pure
{% endmermaid %}

黃色是副作用，全部集中在 store 的管線內；綠色是純讀取，元件只負責畫。

## 樂觀更新是例外也要有規矩

`cancelOrder` 刻意先 `patchState` 再送請求，看起來違反「成功才改」。它的條件是：

- 先記下 `previous`。
- 失敗時還原。
- 用 `concatMap` 排隊避免還原錯亂。
- 找不到實體時不假裝成功。

**可以樂觀的**是低風險、幾乎都會成功、使用者想立刻看到結果的操作（取消、標記已讀）；**不能樂觀的**是下單、付款這類失敗會牽動別的資料的操作。

把「能不能樂觀」寫成產品規則，而不是工程師當下的感覺。OrderDesk 內部約定是：任何會產生新伺服器資源 id 的操作（下單、開立發票）一律悲觀——等 `next` 再寫入；任何只改既有資源狀態、且失敗可還原的操作（取消、加註記）可以樂觀。團隊新人若只看到 `cancelOrder` 的寫法就照抄到 `placeOrder`，會把「伺服器沒建單、畫面卻有單」的幽靈資料帶上線。

樂觀更新還有一個隱藏成本：伺服器回傳的最終實體可能與本地假設不同（價格被改、狀態被風控擋下）。所以 `next` 裡用 `setEntity(order)` 以伺服器為準，而不是假設樂觀後的本地物件已經正確。還原時只還你改過的欄位（例如 `status`），不要整筆蓋成過期快照，以免擦掉別人在同一時間寫入的備註。

## 導頁、Toast、焦點：誰讀 state

副作用分層可以用三句話記：

- store 負責「資料變對」。
- 元件負責「使用者感覺到回饋」。
- 路由負責「網址與資料的對齊」。

因此 `Router.navigate`、`ToastService.success`、`element.focus()` 都不進 `rxMethod`。元件可以這樣讀：

```ts after-place.effects.ts
// 示意：元件內一次性處理，不要寫進 store
constructor() {
  effect(() => {
    const id = this.store.lastPlacedId();
    if (!id) return;
    // 顯示 Toast 或把焦點移到「查看訂單」連結
    this.toast.success(`訂單 ${id} 已建立`);
  });
}
```

注意：`effect` 裡做 Toast 可以，但不要在同一個 `effect` 裡再呼叫會改 `lastPlacedId` 的 store 方法，否則成迴圈。若 Toast 只該彈一次，讀完後呼叫 `store.clearLastPlacedId()`，或把「已提示過的 id」記在元件區域狀態。這層複雜度留在元件，是刻意的：store 測試不必模擬 Toast。

# 元件整合與可觀察行為

列表頁、下單頁怎麼接 store；路由提供者怎麼選；在 DevTools 要看哪些訊號才算驗過。

## 根層提供 vs 路由提供

`OrdersStore` 若 `{ providedIn: 'root' }`，整個應用共用一份集合——適合櫃檯與報表頁都要看同一份訂單快取。若列表是懶載入功能模組、離開就要丟掉快取，改在路由 `providers` 提供，讓注入器隨路由銷毀、`rxMethod` 自動退訂：

```ts orders.routes.ts
import { Routes } from '@angular/router';
import { OrdersStore } from './orders.store';
import { OrderList } from './order-list.component';

export const ordersRoutes: Routes = [
  {
    path: 'orders',
    providers: [OrdersStore], // 離開 /orders 就銷毀 store 與 rxMethod 訂閱
    children: [{ path: '', component: OrderList }],
  },
];
```

注意：`signalStore({ providedIn: 'root' }, ...)` 與路由 `providers: [OrdersStore]` 不要混用同一份定義；要路由作用域就拿掉 `providedIn`。

## 下單頁：只呼叫 placeOrder

```ts place-order.page.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { OrdersStore } from './orders.store';

@Component({
  selector: 'app-place-order',
  imports: [ReactiveFormsModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <label>
        客戶
        <input formControlName="customer" />
      </label>
      <button type="submit" [disabled]="form.invalid">送出訂單</button>
    </form>
    @if (store.lastPlacedId(); as id) {
      <p>
        已下單：
        <a [routerLink]="['/orders', id]">查看{{ id }}</a>
      </p>
    }
    @if (store.error(); as msg) {
      <p role="alert">{{ msg }}</p>
    }
  `,
})
export class PlaceOrderPage {
  protected readonly store = inject(OrdersStore);
  readonly #fb = inject(FormBuilder);
  protected readonly form = this.#fb.nonNullable.group({
    customer: ['', Validators.required],
  });

  protected submit(): void {
    if (this.form.invalid) return;
    this.store.placeOrder({
      customer: this.form.controls.customer.value,
      items: [{ lineId: 'tmp', sku: 'KB-01', name: '機械鍵盤', price: 2490, qty: 1 }],
    });
  }
}
```

連點送出：第二次在第一次完成前被丟棄；成功後 `lastPlacedId` 有值，模板出現連結；失敗則 `error` 有訊息，列表不會出現幽靈訂單。

## DevTools 檢查清單

實機或本機預覽時，依序確認：

- Network：快速切分頁，舊 GET 應為 canceled；下單連點只應有一個 POST。
- Console：失敗時不應再出現未處理的 RxJS 錯誤（`tapResponse` 已接住）。
- 畫面：`isLoading` 不應在切分頁瞬間閃成 false 再 true（若有，檢查是否誤用 `finalize`）。
- 取消失敗：狀態應回到 previous，且 `role="alert"` 出現訊息。

# 測試 rxMethod 與 withEntities

怎麼替身 `OrderApi`、怎麼推進 `rxMethod`、要斷言哪些狀態性質。

## 測試替身與載入

```ts orders.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { of, throwError } from 'rxjs';
import { OrdersStore } from './orders.store';
import { OrderApi } from './order-api';
import type { Order } from './order-model';

const sample: Order[] = [
  {
    id: 'O-1043',
    customer: '林小美',
    status: 'placed',
    placedAt: '2027-03-20T09:12:00+08:00',
    items: [{ lineId: 'L-1', sku: 'KB-01', name: '機械鍵盤', price: 2490, qty: 1 }],
  },
];

describe('OrdersStore', () => {
  const setup = (api: Partial<OrderApi> = {}) => {
    TestBed.configureTestingModule({
      providers: [
        OrdersStore,
        {
          provide: OrderApi,
          useValue: {
            list: () => of(sample),
            place: () => of(sample[0]),
            cancel: (id: string) =>
            of({ ...sample[0], id, status: 'cancelled' as const }),
            ...api,
          },
        },
      ],
    });
    return TestBed.inject(OrdersStore);
  };

  it('loadOrders 用 setAllEntities 寫入集合', () => {
    const store = setup();
    store.loadOrders('placed');
    expect(store.entities()).toEqual(sample);
    expect(store.isLoading()).toBe(false);
    expect(store.count()).toBe(1);
  });

  it('載入失敗時收尾旗標與錯誤', () => {
    const store = setup({
      list: () => throwError(() => ({ message: 'boom' }) as never),
    });
    store.loadOrders('all');
    expect(store.isLoading()).toBe(false);
    expect(store.error()).toBe('boom');
    expect(store.entities()).toEqual([]);
  });

  it('cancelOrder 樂觀更新後以伺服器為準', () => {
    const store = setup();
    store.loadOrders('all');
    store.cancelOrder('O-1043');
    expect(store.entityMap()['O-1043']?.status).toBe('cancelled');
  });
});
```

重點：

- `rxMethod` 在測試裡用靜態值呼叫即可，不必綁 signal。
- 非同步若改成真實延遲，需要 `fakeAsync`／`flush` 或把 API 替身改成同步 `of(...)`。
- 斷言優先讀 `entityMap`／`entities`／旗標，不要只 snapshot 整個 store 物件。

{% note info %}
**測試推進 effect 的 API**
若你綁的是 signal 輸入（`onInit` 裡 `loadOrders(store.status)`），`setStatus` 之後可能要等 effect 排程。請依專案測試設定使用 `TestBed.tick()`、`flushEffects` 或官方當版測試工具；本篇範例改測靜態值呼叫，避開這層排程差異。
{% endnote %}

## 競態的測試構想

要鎖住「舊回應不得覆蓋新結果」，可用 `Subject` 手動控制哪個請求先完成：

```ts race.spec.ts
import { Subject } from 'rxjs';

it('較慢的舊請求不得覆蓋較新的結果', () => {
  const first = new Subject<Order[]>();
  const second = new Subject<Order[]>();
  let call = 0;
  const store = setup({
    list: () => {
      call += 1;
      return call === 1 ? first : second;
    },
  });

  store.loadOrders('placed');
  store.loadOrders('shipped');
  second.next([{ ...sample[0], id: 'O-2000', status: 'shipped' }]);
  second.complete();
  first.next(sample); // 舊請求晚到
  first.complete();

  // switchMap 已退訂 first，late next 不應寫入
  expect(store.entities()[0]?.id).toBe('O-2000');
});
```

若實作誤用 `mergeMap` 或手寫雙重 subscribe，這個測試會紅。

# 搜尋防抖與複合輸入

訂單列表上方的關鍵字搜尋，怎麼用同一條 `rxMethod` 管線接防抖、去重與狀態分頁；以及複合條件該不該合成一個輸入型別。

## 只有關鍵字時的管線

客服在搜尋框打字，每個字都打 API 會打爆伺服器。正確位置是管線前端加 `debounceTime` 與 `distinctUntilChanged`，展平仍用 `switchMap`：

```ts search-orders.ts
import { debounceTime, distinctUntilChanged, pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { patchState } from '@ngrx/signals';
import { setAllEntities } from '@ngrx/signals/entities';

searchOrders: rxMethod<string>(
pipe(
debounceTime(300),
distinctUntilChanged(),
tap(() => patchState(store, { isLoading: true, error: null })),
switchMap((keyword) =>
api.search(keyword).pipe(
  tapResponse({
  next: (orders) => patchState(store, setAllEntities(orders), { isLoading: false }),
  error: (e: HttpErrorResponse) =>
  patchState(store, { isLoading: false, error: e.message }),
}),
),
),
),
),
```

元件把輸入框的 signal 綁一次即可：

```ts bind-keyword.ts
withHooks({
  onInit: (store) => store.searchOrders(store.keyword),
}),
```

可觀察結果：連續輸入「林小美」五個字，Network 在停手約 300ms 後只出現一次請求；中途改字會 canceled 前一次。若漏掉 `distinctUntilChanged`，用方向鍵在輸入框移動焦點卻沒改字，也可能重打（視你怎麼更新 `keyword`）。

## 分頁加關鍵字：合成一個輸入

兩個 signal 各綁一條 `rxMethod` 會打架：分頁載入與搜尋載入互相 `setAllEntities`。合成一個輸入型別，讓管線只剩一條：

```ts filter-input.ts
export interface OrdersFilter {
  readonly status: StatusFilter;
  readonly keyword: string;
}

loadByFilter: rxMethod<OrdersFilter>(
pipe(
debounceTime(300),
distinctUntilChanged(
(a, b) => a.status === b.status && a.keyword === b.keyword,
),
tap(() => patchState(store, { isLoading: true, error: null })),
switchMap(({ status, keyword }) =>
api.listWithKeyword(status, keyword).pipe(
  tapResponse({
  next: (orders) => patchState(store, setAllEntities(orders), { isLoading: false }),
  error: (e: HttpErrorResponse) =>
  patchState(store, { isLoading: false, error: e.message }),
}),
),
),
),
),
```

綁定時用計算函式組合兩個 signal：

```ts bind-filter.ts
withHooks({
  onInit: (store) =>
  store.loadByFilter(() => ({
    status: store.status(),
    keyword: store.keyword(),
  })),
}),
```

解析：

- 任一欄位變，計算函式重跑，管線收到新的 `OrdersFilter`。
- `distinctUntilChanged` 要自己寫比較器；預設是 `===`，物件每次都是新引用，防抖後仍會每次都打 API。
- 分頁切換通常希望立刻載入、不要等 300ms。若體感差，可把 `debounceTime` 只套在 keyword 變更：拆成兩條管線、或先 `status` 用另一個立即的 `rxMethod`、搜尋用防抖——但兩條都寫入同一集合時，要接受短暫互相覆蓋，或合併成「以最新一次輸入為準」的單一管線並接受分頁也被防抖。OrderDesk 櫃檯採用單一管線加 300ms，分頁點擊的延遲可接受；報表頁若不能接受，就拆開並在文件裡寫清。

{% note warning %}
**不要對 POST 加 debounceTime**
防抖是給「讀取／查詢」的。下單、取消加防抖會讓使用者以為沒按到，或在防抖視窗內連點後只送出最後一次——和 `exhaustMap` 的語意不同，也更難對使用者解釋。
{% endnote %}

# 請求狀態模式與可重用特徵

`isLoading`／`error` 布林加字串夠不夠；什麼時候抽成可重用的 `withRequestStatus`；以及和 `rxMethod` 怎麼接。

## 布林旗標的極限

本篇 `OrdersStore` 用 `isLoading: boolean` 與 `error: string | null`，對「同一時間最多一個列表請求」夠用。一旦同頁有列表載入、單筆取消、下單三條 `rxMethod` 共用同一個 `isLoading`，就會互踩：取消完成把旗標設 false，列表其實還在載。

三種升級方向：

- **分旗標**：`listLoading`、`placeLoading`、`cancelInflight`。清楚，但 state 變肥。
- **在途計數**：一個數字，`mergeMap` 場景好用；UI 只關心 `inflight > 0`。
- **區分狀態機**：`'idle' | 'pending' | 'fulfilled' | 'error'`，必要時再帶 `error`。社群常見的 `withRequestStatus` 自訂 feature 就是這條路。

```ts request-status.ts
// 示意：自訂 feature 的狀態形狀（非正式套件 API）
export type RequestStatus = 'idle' | 'pending' | 'fulfilled' | 'error';

export interface RequestStatusState {
  requestStatus: RequestStatus;
  requestError: string | null;
}

export const setPending = (): Partial<RequestStatusState> => ({
  requestStatus: 'pending',
  requestError: null,
});

export const setFulfilled = (): Partial<RequestStatusState> => ({
  requestStatus: 'fulfilled',
  requestError: null,
});

export const setError = (message: string): Partial<RequestStatusState> => ({
  requestStatus: 'error',
  requestError: message,
});
```

接到 `tapResponse`：

```ts tap-with-status.ts
tapResponse({
  next: (orders) => patchState(store, setAllEntities(orders), setFulfilled()),
  error: (e: HttpErrorResponse) => patchState(store, setError(e.message)),
}),
```

OrderDesk 列表頁在只有一條主要載入管線時，布林就夠；同一頁要並發多種寫入時，先分旗標，不要過早抽 feature。抽 feature 的時機是：三個以上 store 複製同一套 `setPending`／`setError`。

## 錯：用全域 UI service 代替 state

```ts toast.wrong.ts
// 錯：rxMethod 成功後直接呼叫 ToastService
tapResponse({
  next: (order) => {
    patchState(store, prependEntity(order));
    inject(ToastService).success('下單成功'); // 測試要替身 UI，store 綁死呈現層
  },
  error: () => inject(ToastService).error('失敗'),
}),
```

資料副作用留在 store；Toast／Dialog 由元件讀 `lastPlacedId` 或 `error` 再決定。否則 store 單元測試會拖進一整棵 UI 依賴。

# 怎麼選與常見錯誤

什麼情況用 `rxMethod`、什麼情況用更簡單的東西；`withEntities` 的邊界；以及本篇最常踩的錯。

## 怎麼選

- 只有一次性的呼叫、不需要取消、也不會被連點：`withMethods` 裡寫 `async` 方法（`firstValueFrom` 或 `await`）就夠。不要為了形式用 `rxMethod`。
- 要取消舊請求、防抖、排隊、避免重複送出，或輸入來自 signal：`rxMethod`。
- 唯讀、由 signal 驅動的載入（沒有寫入、不需要集合更新）：Angular 的 `httpResource`／`resource` 比 store 輕。需要「載入加增刪改」一起管時，才進 store。
- 清單只顯示、整批替換、不會更新單筆：陣列放 `withState` 就夠。要更新單筆、依 id 查找、合併伺服器回傳：`withEntities`。
- 搜尋框要防抖：在 `rxMethod` 管線前端加 `debounceTime` + `distinctUntilChanged`，展平仍用 `switchMap`；與分頁合成一個 filter 輸入，避免兩條管線互蓋。
- 多條 `rxMethod` 共用載入旗標會互踩：改分旗標或在途計數，再考慮自訂 `withRequestStatus`。

不要期待 `withEntities` 做的事：

- 不排序、不分頁。`entities` 照 `ids` 的順序（加入順序）；要排序在 `withComputed` 裡處理。
- 不同步伺服器，也不知道哪些筆已過期。何時整批重載、何時局部更新，仍是你的方法決定。
- 不處理巢狀。訂單的品項仍是 `Order.items`，改某個品項的數量要整張訂單替換；這就是下一篇的主題。
- `update*`、`remove*` 找不到 id 時不丟錯。
- 不幫你做權限或快取失效；`providedIn: 'root'` 的集合會一直留到重新整理，離開頁面要清快取就改路由 `providers`。

## 常見錯誤七則

1. 外層 `catchError`：第一次失敗後 `rxMethod` 假死。改放內層或改用 `tapResponse`。
2. 下單用 `switchMap`：可能取消已送出的 POST，伺服器與畫面不一致。改 `exhaustMap`。
3. 分頁載入用 `setEntities`：舊狀態的單不會消失。改 `setAllEntities`。
4. `finalize` 關 `isLoading` 又搭配 `switchMap`：切分頁時旗標閃爍。改在 `next`／`error` 關閉。
5. 元件 `effect` 轉呼叫 load：重複發明 signal 輸入，且沒有展平。改 `onInit` 綁 `store.loadOrders(store.status)`。
6. 對物件 filter 用預設 `distinctUntilChanged`：每次新引用都視為不同，防抖形同虛設。自己寫比較器。
7. 樂觀更新卻用 `mergeMap`：同一資源的還原順序混亂。同一資源寫入用 `concatMap` 或 `exhaustMap`。

## 跟 httpResource、經典 Effects 怎麼選

- `httpResource`／`resource`：讀多寫少、參數來自 signal、不需要實體集合更新 → 元件或小 service 就夠。
- SignalStore + `rxMethod` + `withEntities`：同一份集合要被多頁讀寫、要樂觀更新、要統一錯誤與旗標 → 本篇。
- 經典 `@ngrx/store` + Effects：超大型團隊、要時間旅行除錯、已有完整 Action 生態 → 見 {% post_link ngrx-22-boundaries 邊界與選型 %}；新專案的 OrderDesk 規模不需要從經典 Store 起步。

條件式結論（照這個選，不要憑感覺）：

- 畫面只有一個讀取參數、沒有實體寫入 → `httpResource`。
- 有實體集合、有取消／下單、要樂觀更新 → 本篇的 store。
- 已經有上百個 Action／Effect、團隊規範綁死經典 Store → 維持經典，新功能再評估 SignalStore 並存。
- 不要期待：SignalStore 會自動產生 Action 日誌；要還原除錯軌跡得自己打監控或暫時 `tap`。

## 回顧開場時間線：換成 OrdersStore 之後

把第一章的慢網路操作再走一次，對照現在這份 store 的預期：

- 點「已下單」再點「已出貨」：第一個 GET 在 Network 標成 canceled；`entityMap` 只會被第二個回應的 `setAllEntities` 寫入；分頁高亮與列表內容一致。
- 重新整理遇到 500：`isLoading` 回到 false，`error` 有訊息，列表維持上一次成功的集合（或初次載入時的空集合），使用者可以關訊息再點一次分頁重試。外層管線仍活著，不會「點了沒反應」。
- 連點取消兩張不同的單：`concatMap` 排隊，每張先樂觀變 cancelled；若第二張失敗，只還原第二張的 `previous`，第一張不受影響。
- 連點送出訂單：`exhaustMap` 丟棄第二次，伺服器只建一筆；`lastPlacedId` 在成功後才出現，元件不會導向幽靈 id。

若你在預覽時看到與上面不符的現象，依序查：展平運算子是否選錯、`tapResponse` 是否在內層、旗標是否誤放 `finalize`、元件是否又手動呼叫了一次 `loadOrders` 靜態值而與 signal 輸入重複。

這條回顧也是給「以為接上 rxMethod 就自動正確」的提醒：`rxMethod` 只提供長壽管線與輸入訂閱，**策略是你選的展平運算子與更新函式**。選錯運算子的 store，表面上仍是「現代寫法」，行為卻跟手寫雙重 subscribe 一樣壞，只是壞得比較好看。

## 本篇刻意沒做的事

把範圍講清楚，避免讀完以為 SignalStore 已經涵蓋下一層問題：

- 訂單底下的品項仍是巢狀陣列；改數量要整張訂單替換。正規化、具名集合、外鍵與連帶刪除留給 {% post_link ngrx-22-entities-relations 實體與關聯 %}。
- 沒有做離線佇列、請求重試指數退避、或樂觀更新與版本號（ETag／`updatedAt`）衝突合併。那些是後端契約與產品決策，不是 `rxMethod` 內建能力。
- 沒有把 `OrdersStore` 持久化到 `localStorage`。列表是伺服器真相，快取失效靠重載；購物車那種本地真相的持久化見基礎篇的 `withHooks`。

# 版本與官方文件

下面收官方入口，方便回查 22.0.1 的現況。NgRx 不是瀏覽器功能，沒有 caniuse 資料；支援度看 Angular 與 RxJS 的版本相容，以官方的 compatibility 說明為準。本系列搭配 Angular 22.2.7、RxJS 7.8.2、`@ngrx/signals` 22.0.1、`@ngrx/operators` 同主版。

## 版本鎖定與核對點

- `@ngrx/signals` 22.0.1 的匯出路徑：`rxjs-interop`、`entities`；`tapResponse` 物件簽名見 `@ngrx/operators`。
- Entity 更新函式「找不到 id 不丟錯」、RxJS 展平運算子的取消／丟棄／排隊語意，以 ngrx.io 與 RxJS 文件為準。
- 升級前先看 peer dependency 與 changelog（`tapResponse` 簽名、entities 匯入路徑）；不要假設任何 Angular 22 小版都能無痛升級 NgRx。
- 測試章的 `Subject` 競態範例需接到你的 TestBed 才會綠；Network 面板與單元測試斷言請在自己專案核對。

讀完本篇若要實作，建議順序是：先把列表載入改成 `rxMethod` + `switchMap` + `setAllEntities`，用 Network 面板確認 canceled；再改取消為 `concatMap` 樂觀更新；最後才接下單的 `exhaustMap`。一次改三條管線，出事時不知道哪一條選錯運算子。每一階段都先寫一個會失敗的測試（競態覆蓋、取消失敗還原、連點下單只建一筆），再改實作，比「全部寫完再手動點」容易定位。把這三個測試留在專案裡當回歸套件，之後改展平運算子或更新函式時，紅燈會比客服回報「篩選壞了」更早出現。


{% blockquote NgRx https://ngrx.io/guide/signals/rxjs-integration %}
`rxMethod` 的輸入型別、注入情境、手動清理，以及與 RxJS 管線的整合方式。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store/entity-management %}
`withEntities`、所有更新函式、`entityConfig`、具名集合。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/operators/operators %}
`@ngrx/operators` 的 `tapResponse` 與 `mapResponse`；22 起僅物件簽名。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store %}
`signalStore`、`withState`、`withMethods`、`withComputed`、`withHooks`、受保護狀態。
{% endblockquote %}

安裝建議（在專案根目錄擇一執行）：

```bash
# 版本與 Angular 主版號對齊
ng add @ngrx/signals@22.0.1
pnpm add @ngrx/signals@22.0.1 @ngrx/operators@22.0.1
```

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## 為什麼手寫 subscribe 會在 OrderDesk 踩雷

- 競態條件（race condition）
- 樂觀更新（optimistic update）
- 未處理的錯誤（unhandled error）
- 訂閱（subscription）
- 第一個值轉 Promise（`firstValueFrom`）

## rxMethod 的輸入與生命週期

- 反應式方法（reactive method，`rxMethod`）
- 管線（pipeline，`pipe`）
- 注入情境（Injection Context）
- 注入器（injector）
- 生命週期掛鉤（lifecycle hook，`withHooks`）
- 訊號方法（`signalMethod`）

## 展平運算子與 OrderDesk 四種動作

- 展平運算子（flattening operator）
- 切換對應（`switchMap`）
- 耗盡對應（`exhaustMap`）
- 串接對應（`concatMap`）
- 合併對應（`mergeMap`）
- 防抖（`debounceTime`）
- 去重（`distinctUntilChanged`）

## 錯誤處理與 tapResponse

- 回應處理運算子（`tapResponse`）
- 終結回呼（`finalize`）
- 在途請求數（in-flight request count）
- 空流（`EMPTY`）

## 用 withEntities 管理訂單集合

- 實體（entity）
- 實體對照表（`entityMap`）
- 實體更新函式（entity updater）
- 實體設定（`entityConfig`）
- 識別碼選擇器（ID selector，`selectId`）
- 整批替換（`setAllEntities`）
- 前置新增（`prependEntity`）

## 完整的 OrdersStore：載入、下單、取消

- 受保護的狀態（`protectedState`）
- 部分更新（`patchState`）
- 派生值（derived value／`withComputed`）

## 副作用該放在哪裡

- 副作用（side effect）
- 純函式（pure function）
- 惰性求值（lazy evaluation）

## 元件整合與可觀察行為

- 路由提供者（route-level providers）
- 懶載入（lazy loading）

## 測試 rxMethod 與 withEntities

- 測試替身（test double／mock）
- 測試台（TestBed）
- 冷／熱可觀察物件（cold／hot Observable）

## 搜尋防抖與複合輸入

- 防抖（debounce）
- 複合篩選條件（composite filter）
- 值相等比較器（equality comparer）

## 請求狀態模式與可重用特徵

- 請求狀態（request status）
- 自訂 Store 特徵（custom store feature）
- 狀態機（state machine）

## 怎麼選與常見錯誤

- 資源載入（`httpResource`／`resource`）
- 經典效應（`@ngrx/effects`）
- 時間旅行除錯（time-travel debugging）
