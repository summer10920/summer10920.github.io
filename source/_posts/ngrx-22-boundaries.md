---
title: 'NgRx 22.0.1 邊界與對照：裸 service、SignalStore 與經典 Store'
categories:
  - 前端
  - Angular
tag:
  - NgRx
  - Angular
date: 2027-03-29 12:00:00
updated: 2027-03-29 12:00:00
---

![](assets/images/banner/angular.png)

SignalStore 不是 Angular 狀態管理的預設答案。一個 signal 加幾個方法的 service 能解決的事，不該為了形式引入 Store；需要跨 feature 事件廣播與完整動作日誌時，經典 `@ngrx/store` 仍有位置。這篇用同一份 OrderDesk 需求，把裸 signal service、`@ngrx/signals` 的 SignalStore、經典 Store 加 effects 並排，回答「什麼時候該換下一種」。閱讀順序：為什麼選型會卡住 → 同一份需求的三種寫法 → 裸 service 的夠用線與壞掉徵兆 → SignalStore 值得的條件與不值得的情況 → 經典 Store 對照（含歷史文）→ 決策指南與遷移 → 版本與名詞。

<!-- more -->

本篇鎖定 `@ngrx/signals` 22.0.1、Angular 22.2.7、RxJS 7.8.2，是 NgRx 系列的收尾篇。前四篇已把 SignalStore 講完：{% post_link ngrx-22-why-signal-store 選型入門 %}說明痛點，{% post_link ngrx-22-signal-store-basics SignalStore 基礎 %}講 `withState`／`withComputed`／`withMethods`，{% post_link ngrx-22-rxmethod-entities rxMethod 與 withEntities %}講非同步與集合，{% post_link ngrx-22-entities-relations 訂單與品項的實體關聯 %}講關聯資料。這篇不重講 API，只談取捨；本篇用到的 SignalStore 寫法與前四篇一致，看不懂時回去查。經典 Store 的舊時代寫法可對照 {% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %}（NgModule、類別式 effects、尚無 signal），本篇只給現代形狀與選型條件。

{% note info %}
**範例怎麼讀**
有檔名的區塊可存成同名檔，假設 standalone 元件與 `strict` 設定。`signalStore`、`withEntities`、`rxMethod`、`signalStoreFeature`、`createFeature`、`createActionGroup`、`createEffect`（`functional: true`）都是近幾個主版本的穩定面，精確簽章以 [ngrx.io](https://ngrx.io/) 對應版本為準。本篇鎖定 `@ngrx/signals` 22.0.1（2026-09-10 的 patch 含 entity id 字串／數字等價修正）。模板插值只出現在程式碼圍欄內，避免 Hexo 吃掉雙花括號。
{% endnote %}

{% note warning %}
**本篇在系列裡的位置**
前四篇教「怎麼寫」；本篇教「要不要寫、寫哪一種」。若你還沒碰過 `patchState` 與 `rxMethod`，先讀基礎與非同步兩篇再回來，否則對照會變成三份看不懂的骨架。
{% endnote %}

# 為什麼 OrderDesk 狀態選型會卡住

同一個 OrderDesk 後台，為什麼「全部塞進一個 service」與「一開始就上經典 Store」都會在成長期出事；選型卡住的真正原因不是工具不夠，而是沒有對齊「這份狀態要服務多大的範圍」。

## 客服後台三個月後的現場

OrderDesk 是電商客服後台。第一個月只有「訂單列表＋購物車湊單」兩個畫面：列表載入、依狀態篩選、取消訂單；購物車加品項、改數量、算總額。兩個月後多了詳情頁、通知鈴、報表摘要、庫存警示。第三個月又加了「多客服同帳並行」的樂觀更新與重試。狀態開始從「幾個 signal」長成「誰都能改、誰都不敢動」的共享物件。

典型的一天長這樣：

- 客服甲在列表按「取消」：列表那一列變成 `cancelled`，詳情頁還顯示可取消，鈴鐺沒響，報表的「今日已取消」數字沒動。
- 客服乙連續點兩次「重新載入」：先回來的舊請求蓋掉後回來的新資料，剛取消的那筆又出現成 `placed`。
- 新人把側欄的「目前選中訂單 id」寫進全域 `OrderDeskService`，結果路由離開列表再回來，選中狀態還黏著，點明細卻開到上一張。

這些不是單一 bug，而是三個不同層級的問題疊在一起：寫入口沒有邊界、非同步沒有取消語意、跨功能的「發生了什麼事」沒有共同語言。工具選錯會放大這三個問題；工具選對也不會自動修好狀態切分，但至少會把寫入口與形狀固定下來，讓 code review 有東西可對。

## 三條常見的錯路

**錯路一：全部塞進一個根層 service。** 訂單、購物車、通知、側欄開關、目前選中 id、載入旗標全部變成公開可寫的 `signal`。短期最快，三個月後每個元件都直接 `update`，grep「誰改了 `loading`」得到二十個命中，誰也不敢重構。

**錯路二：一開始就上經典 Store。** 也就是 `@ngrx/store`：為一個只有加購與總額的購物車準備 action、reducer、selector、effect、feature 註冊。樣板成本固定，狀態卻只有三個欄位；新人學的第一課變成「為什麼改數量要跨四個檔案」，而不是「不可變更新與派生金額」。

**錯路三：以為 SignalStore 是預設答案。** 側欄開關、對話框開合、單頁篩選條件也做成 store。概念正確但尺寸錯：元件內 `signal` 或 layout 層的小 service 就夠，多一層只會讓目錄變吵。

{% mermaid graph TB %}
P["OrderDesk 狀態需求"] --> S1["範圍：誰讀誰寫"]
P --> S2["形狀：欄位與集合"]
P --> S3["時間：同步或非同步"]
P --> S4["事件：要不要跨 feature 廣播"]
S1 --> C["選型條件"]
S2 --> C
S3 --> C
S4 --> C
C --> A["元件 signal"]
C --> B["裸 signal service"]
C --> D["SignalStore"]
C --> E["經典 Store + Effects"]
classDef pick fill:#d7f0dc,stroke:#2f7d4a,color:#102a18;
classDef ask fill:#e8f1fb,stroke:#3b6ea5,color:#102033;
classDef hub fill:#fff3cd,stroke:#997404,color:#332701;
class A,B,D,E pick;
class S1,S2,S3,S4 ask;
class C,P hub;
{% endmermaid %}

四個問題要分開問，不要一次用「要不要 Store」概括。範圍決定「要不要離開元件」；形狀與時間決定「裸 service 夠不夠」；事件決定「SignalStore 與經典 Store 誰勝出」。後面每一章都回到這四個問題。

## 痛點怎麼變成選型條件

把開頭的一天現場拆回第一章的四個問題，之後各章只是在填答案：

- **範圍**：取消後詳情頁沒更新 → 同一份訂單集合被兩個畫面讀，狀態必須離開單一元件。這排除「元件內 signal」作為列表主狀態的答案。
- **形狀**：取消只改一筆 → 需要實體集合的單筆更新，而不是每次整包重抓。這讓「整份陣列替換」的簡化假設開始動搖。
- **時間**：連續重載舊請求覆蓋新資料 → 需要取消或忽略過期回應的非同步語意。這讓「`subscribe` 一次就好」的假設失效。
- **事件**：鈴鐺與報表沒動 → 若產品要求它們必須動，而且實作分屬不同模組，才進入「要不要廣播」的討論；若產品只要求列表正確，先把列表做對，不要順便重構通知架構。

選型會議上最常見的失敗，是四個問題綁成一題：「我們要不要上 NgRx？」上了之後，四個問題各自的答案仍然模糊，只是多了一層資料夾。正確的開場白是：「這份狀態的範圍、形狀、時間、事件各是什麼？」答完再選工具。

## 本篇要對照的三種做法

後面會用同一份領域型別與同一份 `OrderApi`，並排三種寫法：

- **裸 signal service**：Angular 內建的 `signal`／`computed` 加 `@Injectable`，零 NgRx 依賴。
- **SignalStore**：`@ngrx/signals` 的 `signalStore` 組合 `withState`／`withComputed`／`withMethods`／`withEntities`／`rxMethod`。
- **經典 Store 加 effects**：`@ngrx/store` 的 action／reducer／selector，搭配 `@ngrx/effects` 的 functional effect。

購物車這類小狀態會落在第一種；訂單列表這類集合加非同步會落在第二種；「取消成功後通知、報表、庫存各自回應」這類跨團隊事件才認真考慮第三種。選型不是品味，是尺寸。

# 同一份 OrderDesk 需求，三種做法

同一個需求用三種工具各寫一次，差在哪裡；先看完整形狀與解析，後面的取捨才有依據。

## 需求與領域型別

OrderDesk 客服後台的訂單列表有這些行為：進頁面載入訂單；依狀態篩選；客服按「取消訂單」時只更新那一筆，不重載整份清單；載入失敗要顯示錯誤並可重試。另一個獨立的功能是購物車，客服幫客人湊單：加品項、改數量、移除、算總額。領域型別與前面幾篇相同，框架無關：

```ts order-model.ts
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface CartLine {
  sku: string;
  name: string;
  unitPrice: number;
  qty: number;
}

export interface OrderSummary {
  id: string;
  customer: string;
  status: OrderStatus;
  total: number;
  placedAt: string; // ISO 日期字串
}
```

後端存取層（只有簽章，內容由 `HttpClient` 實作，參見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}）三種做法共用：

```ts order-api.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import type { Observable } from 'rxjs';
import type { OrderSummary } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderApi {
  private readonly http = inject(HttpClient);

  list = (): Observable<OrderSummary[]> => this.http.get<OrderSummary[]>('/api/orders');
  cancel = (id: string): Observable<void> => this.http.post<void>(`/api/orders/${id}/cancel`, {});
}
```

{% note info %}
**為什麼 API 層三種做法共用**
狀態容器不該直接知道 URL。把 `HttpClient` 關在 `OrderApi`，三種寫法才能公平比較「狀態怎麼放」，而不是順便比較「誰比較會寫 HTTP」。測試時也只要替換這一個 provider。
{% endnote %}

## 做法一：裸 signal service

購物車只在客服面板用，狀態是一個品項陣列，派生出件數與總額。用 service 加 signal，這是 {% post_link angular-22-signals Angular 22.2.7 響應式狀態 %} 與 {% post_link angular-22-di Angular 22.2.7 依賴注入 %} 已經教過的寫法：

```ts cart.service.ts
import { Injectable, computed, signal } from '@angular/core';
import type { CartLine } from './order-model';

@Injectable({ providedIn: 'root' })
export class CartService {
  private readonly _lines = signal<CartLine[]>([]);

  readonly lines = this._lines.asReadonly();
  readonly count = computed(() => this._lines().reduce((n, l) => n + l.qty, 0));
  readonly total = computed(() => this._lines().reduce((sum, l) => sum + l.unitPrice * l.qty, 0));

  add(line: CartLine): void {
    this._lines.update((ls) =>
    ls.some((l) => l.sku === line.sku)
    ? ls.map((l) => (l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l))
    : [...ls, line],
    );
  }

  setQty(sku: string, qty: number): void {
    if (qty <= 0) {
      this.remove(sku);
      return;
    }
    this._lines.update((ls) => ls.map((l) => (l.sku === sku ? { ...l, qty } : l)));
  }

  remove(sku: string): void {
    this._lines.update((ls) => ls.filter((l) => l.sku !== sku));
  }

  clear(): void {
    this._lines.set([]);
  }
}
```

頁首徽章與湊單面板都只讀、只呼叫方法：

```ts cart-badge.component.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { CartService } from './cart.service';

@Component({
  selector: 'app-cart-badge',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<a routerLink="/cart">購物車（{{ cart.count() }}）· NT$ {{ cart.total() }}</a>`,
})
export class CartBadgeComponent {
  readonly cart = inject(CartService);
}
```

```ts cart-panel.component.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { CartService } from './cart.service';

@Component({
  selector: 'app-cart-panel',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <ul>
      @for (line of cart.lines(); track line.sku) {
        <li>
          {{ line.name }}×
          <input
            type="number"
            [value]="line.qty"
            (change)="cart.setQty(line.sku, +$any($event.target).value)"
          />
          <button type="button" (click)="cart.remove(line.sku)">移除</button>
        </li>
      }
    </ul>
    <p>合計 NT${{ cart.total() }}</p>
    <button type="button" (click)="cart.clear()">清空</button>
  `,
})
export class CartPanelComponent {
  readonly cart = inject(CartService);
}
```

**解析**

- 這個 service 做了三件事：私有可寫、公開唯讀（`asReadonly()`）、所有寫入都走方法。後面會看到，這三件事正是 SignalStore「預設就替你做」的部分，所以裸 service 要做到同樣的紀律，只是靠人記得。
- `count` 與 `total` 是 `computed`：`lines` 一變就重算，頁首與面板各自讀同一個派生值，不會出現「徽章顯示 3、面板加總卻是 4」的分裂——前提是兩邊都讀 `count`／`total`，而不是各自再算一遍。
- 沒有非同步、沒有實體 id 對照表、沒有跨 feature 廣播。這種尺寸上 SignalStore 不會讓程式變短，只會多一個套件與一組新詞。

## 做法二：SignalStore

訂單列表有集合實體、單筆更新、載入狀態與取消競態，用 SignalStore 寫：

```ts order-list.store.ts
import { computed, inject } from '@angular/core';
import { concatMap, pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';
import { setAllEntities, updateEntity, withEntities } from '@ngrx/signals/entities';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { OrderApi } from './order-api';
import type { OrderStatus, OrderSummary } from './order-model';

type OrderFilter = OrderStatus | 'all';

export const OrderListStore = signalStore(
  { providedIn: 'root' },
  withEntities<OrderSummary>(),
  withState({ filter: 'all' as OrderFilter, loading: false, error: null as string | null }),
  withComputed(({ entities, filter }) => ({
    visible: computed(() =>
      filter() === 'all' ? entities() : entities().filter((o) => o.status === filter()),
    ),
    placedCount: computed(() => entities().filter((o) => o.status === 'placed').length),
  })),
  withMethods((store, api = inject(OrderApi)) => ({
    setFilter: (filter: OrderFilter) => patchState(store, { filter }),
    load: rxMethod<void>(
      pipe(
        tap(() => patchState(store, { loading: true, error: null })),
        switchMap(() =>
          api.list().pipe(
            tapResponse({
              next: (orders) => patchState(store, setAllEntities(orders), { loading: false }),
              error: (e: Error) => patchState(store, { loading: false, error: e.message }),
            }),
          ),
        ),
      ),
    ),
    cancel: rxMethod<string>(
      pipe(
        concatMap((id) =>
          api.cancel(id).pipe(
            tapResponse({
              next: () =>
                patchState(store, updateEntity({ id, changes: { status: 'cancelled' } })),
              error: (e: Error) => patchState(store, { error: e.message }),
            }),
          ),
        ),
      ),
    ),
  })),
);

```

元件端只讀 signal、呼叫方法：

```ts order-list.component.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { OrderListStore } from './order-list.store';

@Component({
  selector: 'app-order-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>待處理{{ store.placedCount() }}筆</p>
    <select [value]="store.filter()" (change)="store.setFilter($any($event.target).value)">
      <option value="all">全部</option>
      <option value="placed">已下單</option>
      <option value="shipped">已出貨</option>
      <option value="cancelled">已取消</option>
    </select>
    @if (store.loading()) {
      <p>載入中…</p>
    }
    @if (store.error(); as msg) {
      <p role="alert">
        {{ msg }}
        <button type="button" (click)="store.load()">重試</button>
      </p>
    }
    <ul>
      @for (o of store.visible(); track o.id) {
        <li>
          {{ o.customer }}：{{ o.status }}
          @if (o.status === 'placed') {
            <button type="button" (click)="store.cancel(o.id)">取消</button>
          }
        </li>
      }
    </ul>
  `,
})
export class OrderListComponent {
  readonly store = inject(OrderListStore);
  constructor() {
    this.store.load();
  }
}
```

**解析**

- 訂單狀態是 `OrderSummary` 的欄位，取消時只改那一筆，所以用 `updateEntity`；`entities()` 回傳的陣列引用會換新，`visible` 隨之重算，畫面只更新變動的那一列（`@for` 的 `track o.id`）。
- `load` 用 `switchMap`：連續呼叫會取消前一次請求，避免舊結果覆蓋新結果。這正是裸 service 用 `subscribe` 時最常漏掉的一層，細節見 {% post_link ngrx-22-rxmethod-entities rxMethod 與 withEntities %} 與 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。
- `cancel` 用 `concatMap`：多張單要排隊送出，不要用 `switchMap` 中止在途的 POST（與非同步篇同一條規則）。
- `tapResponse` 把成功與失敗拆開，並避免錯誤讓整條 `rxMethod` 管線終結；錯誤沒接住時，後續輸入會靜音，這是最容易在正式環境才被發現的坑。
- 狀態預設受保護：元件不能 `patchState(store, …)`，只能呼叫 `setFilter`／`load`／`cancel`。這是 v18 起的預設（`protectedState` 預設為 true），22.0.1 延續同一契約。

詳情頁若也要讀同一份集合，直接注入同一個 `OrderListStore` 即可——前提是你接受「列表與詳情共用根層單例」。若希望「離開列表就丟狀態」，改成在路由 `providers` 提供 store，生命週期規則與 {% post_link angular-22-di Angular 22.2.7 依賴注入 %} 相同。

## 做法三：經典 Store 加 effects

同一個訂單列表用 `@ngrx/store` 寫，需要 action、reducer、selector、effect、註冊。這裡貼可對照的現代形狀（functional effect、`createFeature`），目的是看成本，不是完整教學：

```ts order-list.feature.ts
import { createActionGroup, createFeature, createReducer, emptyProps, on, props } from '@ngrx/store';
import type { OrderSummary } from './order-model';

export const OrderActions = createActionGroup({
  source: 'OrderList',
  events: {
    'Load Requested': emptyProps(),
    'Load Succeeded': props<{ orders: OrderSummary[] }>(),
    'Load Failed': props<{ message: string }>(),
    'Cancel Requested': props<{ id: string }>(),
    'Cancel Succeeded': props<{ id: string }>(),
    'Cancel Failed': props<{ message: string }>(),
    'Filter Changed': props<{ filter: 'all' | OrderSummary['status'] }>(),
  },
});

export const orderListFeature = createFeature({
  name: 'orderList',
  reducer: createReducer(
    {
      orders: [] as OrderSummary[],
      filter: 'all' as 'all' | OrderSummary['status'],
      loading: false,
      error: null as string | null,
    },
    on(OrderActions.loadRequested, (s) => ({ ...s, loading: true, error: null })),
    on(OrderActions.loadSucceeded, (s, { orders }) => ({ ...s, orders, loading: false })),
    on(OrderActions.loadFailed, (s, { message }) => ({ ...s, loading: false, error: message })),
    on(OrderActions.cancelSucceeded, (s, { id }) => ({
      ...s,
      orders: s.orders.map((o) => (o.id === id ? { ...o, status: 'cancelled' as const } : o)),
    })),
    on(OrderActions.cancelFailed, (s, { message }) => ({ ...s, error: message })),
    on(OrderActions.filterChanged, (s, { filter }) => ({ ...s, filter })),
  ),
});
```

```ts order-list.effects.ts
import { inject } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { catchError, concatMap, exhaustMap, map, of } from 'rxjs';
import { OrderApi } from './order-api';
import { OrderActions } from './order-list.feature';

export const loadOrders = createEffect(
  (actions$ = inject(Actions), api = inject(OrderApi)) =>
    actions$.pipe(
      ofType(OrderActions.loadRequested),
      // 列表重載：新請求來了舊的可丟；這裡用 exhaustMap 避免連點重載叠請求
      exhaustMap(() =>
        api.list().pipe(
          map((orders) => OrderActions.loadSucceeded({ orders })),
          catchError((e: Error) => of(OrderActions.loadFailed({ message: e.message }))),
        ),
      ),
    ),
  { functional: true },
);

export const cancelOrder = createEffect(
  (actions$ = inject(Actions), api = inject(OrderApi)) =>
    actions$.pipe(
      ofType(OrderActions.cancelRequested),
      // 取消多張單要排隊，與 SignalStore 篇的 concatMap 一致；不要用 switchMap 中止在途 POST
      concatMap(({ id }) =>
        api.cancel(id).pipe(
          map(() => OrderActions.cancelSucceeded({ id })),
          catchError((e: Error) => of(OrderActions.cancelFailed({ message: e.message }))),
        ),
      ),
    ),
  { functional: true },
);
```

```ts order-list-classic.component.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { Store } from '@ngrx/store';
import { OrderActions, orderListFeature } from './order-list.feature';

@Component({
  selector: 'app-order-list-classic',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (loading()) {
      <p>載入中…</p>
    }
    @if (error(); as msg) {
      <p role="alert">{{ msg }}</p>
    }
    <ul>
      @for (o of orders(); track o.id) {
        <li>
          {{ o.customer }}：{{ o.status }}
          <button type="button" (click)="cancel(o.id)">取消</button>
        </li>
      }
    </ul>
  `,
})
export class OrderListClassicComponent {
  private readonly store = inject(Store);
  readonly orders = this.store.selectSignal(orderListFeature.selectOrders);
  readonly loading = this.store.selectSignal(orderListFeature.selectLoading);
  readonly error = this.store.selectSignal(orderListFeature.selectError);

  constructor() {
    this.store.dispatch(OrderActions.loadRequested());
  }

  cancel(id: string): void {
    this.store.dispatch(OrderActions.cancelRequested({ id }));
  }
}
```

註冊在路由的 `providers`（`provideState(orderListFeature)`、`provideEffects(loadOrders, cancelOrder)`），或在 `appConfig` 一次提供。篩選若要派生 `visible`，還要再加一個 selector；SignalStore 裡那一行 `withComputed` 在這裡通常是另一個 `createSelector`。

**解析**

- 同一個需求，經典 Store 的產出是兩個檔案加路由註冊加元件的 `dispatch`／`selectSignal`；SignalStore 是一個檔案。多出來的檔案不是浪費：每個 action 是一筆有名字、可記錄、可被多個 feature 同時回應的事件。
- 載入用 `exhaustMap`：載入中的重複點擊會被忽略；取消用 `concatMap`：多張單排隊送出，不中止在途 POST。展平運算子的選擇與 SignalStore 的 `rxMethod` 是同一套 RxJS 知識，只是掛載點不同。
- 元件不知道 `OrderApi`：它只 `dispatch`。這讓「誰能改狀態」的答案變成「只有 reducer」，對大型團隊是強制力；對三人小專案則是間接性。

{% note warning %}
**不要把這個對照讀成「經典 Store 比較差」**
多出來的檔案換成的是跨 feature 廣播與動作日誌。第五章會講這份成本換到了什麼，以及什麼時候你真的需要它。歷史寫法（NgModule、`EffectsModule`、類別式 `createEffect`）見 {% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %}，不要把舊文的模組註冊貼進 Angular 22 專案。
{% endnote %}

## 三種做法並排時差在哪

{% mermaid graph LR %}
UI["元件"] --> M1["方法呼叫"]
UI --> M2["方法呼叫"]
UI --> M3["dispatch action"]
M1 --> S1["裸 service<br/>私有 signal"]
M2 --> S2["SignalStore<br/>patchState"]
M3 --> R["reducer"]
M3 --> E["effect"]
E --> M3
R --> ST["Store state"]
S1 --> UI
S2 --> UI
ST --> UI
classDef bare fill:#cfe2ff,stroke:#084298,color:#084298;
classDef sig fill:#d1e7dd,stroke:#0f5132,color:#0f5132;
classDef classic fill:#fff3cd,stroke:#664d03,color:#664d03;
class S1 bare;
class S2 sig;
class R,E,ST classic;
{% endmermaid %}

- **寫入口**：裸 service 靠命名紀律；SignalStore 靠型別把外部 `patchState` 擋下；經典 Store 靠「只能 dispatch」。
- **非同步**：裸 service 自己管訂閱；SignalStore 把管線收進 `rxMethod`；經典 Store 把管線收進 effect，成功／失敗再變成 action。
- **跨功能通知**：前兩者是點對點（元件或另一個 service 呼叫方法）；經典 Store 是廣播（任何 feature 訂閱同一種 action）。
- **學習成本**：裸 service 最低（你已經會 signal）；SignalStore 中等（約一打關鍵詞）；經典 Store 最高（action 生命週期、selector 記憶化、effect 測試）。

購物車對應圖左側的短路徑；訂單列表對應中間；「取消成功後三個團隊各自反應」才需要右側的長路徑。


# 裸 signal service 什麼時候夠用

不引入任何 NgRx 套件，用 service 加 signal 能走多遠；它從哪一個徵兆開始吃力；以及換 Store 之前有哪些更便宜的修法。

## 夠用的訊號

下面幾個條件同時成立時，裸 service 是正確答案，加 Store 只會多一層概念：

- 狀態只有一個主題（購物車、篩選條件、側欄開關），欄位不超過五、六個，彼此有明確的派生關係。
- 寫入集中在 service 自己的方法；外部只讀，不直接 `set`。
- 非同步只有「載入一次、顯示結果」，可以用 `httpResource`、`toSignal` 或單次訂閱表達；沒有取消、重試與競態的組合。
- 集合要嘛不大、整份替換可接受，要嘛不需要對單筆做增刪改。
- 只有一兩個畫面使用，沒有跨功能區共用同一份載入狀態的需求。

上一章的 `CartService` 就是這種情況：沒有非同步，沒有實體，改成 SignalStore 也只是把同樣的東西換個語法。把它改寫出來看，你會發現成本與收益都幾乎沒變：

```ts cart.store.ts
import { computed } from '@angular/core';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';
import type { CartLine } from './order-model';

export const CartStore = signalStore(
  { providedIn: 'root' },
  withState({ lines: [] as CartLine[] }),
  withComputed(({ lines }) => ({
  count: computed(() => lines().reduce((n, l) => n + l.qty, 0)),
  total: computed(() => lines().reduce((sum, l) => sum + l.unitPrice * l.qty, 0)),
})),
  withMethods((store) => ({
  add: (line: CartLine) =>
  patchState(store, ({ lines }) => ({
    lines: lines.some((l) => l.sku === line.sku)
    ? lines.map((l) => (l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l))
    : [...lines, line],
  })),
  remove: (sku: string) =>
  patchState(store, ({ lines }) => ({ lines: lines.filter((l) => l.sku !== sku) })),
  clear: () => patchState(store, { lines: [] }),
})),
);
```

行數相近、邏輯一樣、可讀性也差不多。唯一多的是一個外部套件依賴，以及「這個專案為什麼這裡用 Store、那裡用 service」的風格分歧。沒有收益時，就不要為統一而統一。

{% note info %}
**統一風格不是選型理由**
「全專案都用 SignalStore 比較整齊」聽起來合理，實務上會逼你把對話框開關也做成 store。整齊的代價是目錄噪音與學習曲線拉長。真正該統一的是「寫入口紀律」與「不可變更新」，不是套件名稱。
{% endnote %}

## 對照：錯、勉強、正確

裸 service 的問題通常不在 signal 本身，而在**沒有邊界**。下面三份是同一份 OrderDesk 訂單狀態，從失控到守住：

### 錯：公開可寫、旗標散落

```ts order-desk.service.wrong.ts
import { Injectable, signal } from '@angular/core';
import type { OrderSummary } from './order-model';

// 錯：每個欄位都公開可寫，元件直接 set／update
@Injectable({ providedIn: 'root' })
export class OrderDeskService {
  orders = signal<OrderSummary[]>([]);
  loading = signal(false);
  error = signal<string | null>(null);
  filter = signal<'all' | 'placed' | 'shipped' | 'cancelled'>('all');
  selectedId = signal<string | null>(null);
  cancelling = signal<string[]>([]);
}
```

元件 A 在模板事件裡 `desk.orders.update(...)`，元件 B 在 `effect` 裡 `desk.loading.set(false)`，元件 C 載入失敗後忘了清 `error`。每個寫入點都「看起來合理」，但沒有一個地方能回答「`loading` 到底是誰在什麼時候改的」。`cancelling` 又是另一個平行旗標，和 `loading` 語意重疊，之後會有人只清其中一個。

### 勉強：收回私有，但非同步仍裸訂閱

```ts order-desk.service.okish.ts
import { Injectable, computed, inject, signal } from '@angular/core';
import { OrderApi } from './order-api';
import type { OrderSummary } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderDeskService {
  private readonly api = inject(OrderApi);
  private readonly _orders = signal<OrderSummary[]>([]);
  private readonly _loading = signal(false);
  private readonly _error = signal<string | null>(null);
  private readonly _filter = signal<'all' | OrderSummary['status']>('all');

  readonly orders = this._orders.asReadonly();
  readonly loading = this._loading.asReadonly();
  readonly error = this._error.asReadonly();
  readonly filter = this._filter.asReadonly();
  readonly visible = computed(() => {
    const f = this._filter();
    return f === 'all' ? this._orders() : this._orders().filter((o) => o.status === f);
  });

  setFilter(filter: 'all' | OrderSummary['status']): void {
    this._filter.set(filter);
  }

  load(): void {
    this._loading.set(true);
    this._error.set(null);
    this.api.list().subscribe({
      next: (orders) => {
        this._orders.set(orders);
        this._loading.set(false);
      },
      error: (e: Error) => {
        this._error.set(e.message);
        this._loading.set(false);
      },
    });
  }

  cancel(id: string): void {
    this.api.cancel(id).subscribe({
      next: () =>
      this._orders.update((list) =>
      list.map((o) => (o.id === id ? { ...o, status: 'cancelled' as const } : o)),
      ),
      error: (e: Error) => this._error.set(e.message),
    });
  }
}
```

這個版本已經好很多：可寫 signal 收回私有、只暴露方法、有 `visible` 派生。它證明了一件事——**裸 service 守住邊界的做法，和 SignalStore 的默認行為是同一件事**。但它仍有兩道裂縫：

- `load()` 被連續呼叫兩次時，兩個請求都會跑，後到的結果覆蓋先到的，沒有取消。
- 單筆更新手寫 `map` 加展開；集合一大、欄位一多，漏 `...o` 或直接 `push` 的機率上升。

要修第一道，就得自己引入 `switchMap` 與訂閱管理（{% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}、{% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}）；要修第二道，就得自己寫 entity helper。這兩件事正是 `rxMethod` 與 `withEntities` 收進框架的理由。

### 正確（此尺寸）：維持裸 service，或在痛點出現後再換

對購物車與「載入一次就顯示」的小列表，勉強版再補上「不要連續狂點」的 UI 禁用就夠用。對訂單列表這種會重試、會單筆更新、會跨頁共用的狀態，正確答案通常是下一章的 SignalStore，而不是把勉強版再堆三個 Subject。

差別在於：

- 裸 service 的邊界靠命名慣例與 code review；SignalStore 的 `state` 對外本來就是唯讀，要改只能經過 `patchState`，而且 `patchState` 預設只能在 store 內部呼叫（外部要用必須明確宣告 `protectedState: false`；測試可用官方的 unprotected 路徑，不要為了圖方便在正式程式關掉保護）。
- 勉強版的非同步一複雜，你其實是在手刻一個迷你 `rxMethod`；那時換 Store 的成本通常低於繼續手刻。

## 區域 signal、httpResource 與裸 service 的分界

選裸 service 之前，先確認狀態是否根本不該離開元件：

```ts order-filter.component.ts
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';
import type { OrderSummary } from './order-model';

@Component({
  selector: 'app-order-filter-local',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input [value]="keyword()" (input)="keyword.set($any($event.target).value)" placeholder="搜尋客戶" />
    <p>{{ visible().length }}筆</p>
  `,
})
export class OrderFilterLocalComponent {
  /** 假設父層或 resolver 傳入目前頁的訂單快照 */
  readonly source = signal<OrderSummary[]>([]);
  readonly keyword = signal('');
  readonly visible = computed(() => {
    const q = this.keyword().trim();
    return q ? this.source().filter((o) => o.customer.includes(q)) : this.source();
  });
}
```

- 關鍵字只影響這一個元件樹 → 元件內 `signal`，不要 service，更不要 Store。
- 分類下拉的選項來自伺服器、沒有本地寫入規則 → `httpResource` 或 service 欄位的 `toSignal`，不要為了「有狀態」硬包 Store。
- 跨頁面、有寫入規則、但仍小而同步 → 裸 signal service。

{% mermaid graph TD %}
Q1{"只有一個元件樹<br/>讀寫？"} -->|"是"| L["元件 signal<br/>或 linkedSignal"]
Q1 -->|"否"| Q2{"主要是讀伺服器<br/>幾乎無本地規則？"}
Q2 -->|"是"| R["httpResource<br/>或 toSignal"]
Q2 -->|"否"| Q3{"集合單筆更新、<br/>取消競態、<br/>可重用模式？"}
Q3 -->|"否"| B["裸 signal service"]
Q3 -->|"是"| S["評估 SignalStore"]
classDef pick fill:#d7f0dc,stroke:#2f7d4a,color:#102a18;
classDef ask fill:#f3f3f3,stroke:#999,color:#333;
class L,R,B,S pick;
class Q1,Q2,Q3 ask;
{% endmermaid %}

這張圖到「評估 SignalStore」就停；要不要經典 Store，留給第五章。順序刻意從便宜到貴。

## 壞掉的徵兆

下面五個徵兆出現兩個以上，再評估換成 SignalStore；只出現一個，先在 service 內修。

- 同一套載入／錯誤／重試旗標在三個以上的 service 各寫一遍，而且寫法略有不同（有的叫 `isLoading`、有的叫 `pending`、有的忘了清錯誤）。
- 對集合的單筆增刪改手寫 `map`／`filter`／展開運算，到處都是，而且有人寫錯過（漏了 `...o`、用 `push` 直接改原陣列）。
- 兩三個 service 互相寫對方的 signal（A 呼叫 B 的內部 `set`，或更糟：直接改公開 signal），資料流向要靠 grep 才查得出來。
- 非同步邏輯需要取消、去抖或重試，且在多處重複。
- 新人加入後，每個人把同一類狀態寫成不同結構，code review 變成在爭論風格而不是邏輯。

{% note info %}
**先試的便宜解法**
在換 Store 之前，先試兩個便宜的：把重複的旗標抽成一個可辨識聯集（`{ kind: 'loading' } | { kind: 'ok'; data } | { kind: 'error'; message }`，見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}），以及把單筆更新抽成小函式（例如 `cancelInList(orders, id)`）。這兩個修完還痛，才是 Store 的訊號。{% post_link ngrx-22-why-signal-store 選型入門 %} 裡的三道裂縫（更新不是一個動作、service 互叫、寫入口擴散）是同一組訊號的另一種說法。
{% endnote %}

## 測試角度：裸 service 並不比較難測

```ts cart.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { CartService } from './cart.service';

describe('CartService', () => {
  it('加購同 sku 時合併數量', () => {
    const cart = TestBed.inject(CartService);
    cart.add({ sku: 'SKU-1', name: '貼紙', unitPrice: 30, qty: 1 });
    cart.add({ sku: 'SKU-1', name: '貼紙', unitPrice: 30, qty: 2 });
    expect(cart.lines()).toEqual([
      { sku: 'SKU-1', name: '貼紙', unitPrice: 30, qty: 3 },
    ]);
    expect(cart.count()).toBe(3);
    expect(cart.total()).toBe(90);
  });
});
```

SignalStore 的測試也是 `TestBed.inject`，差別只在非同步時要替換 `OrderApi`。不要因為「比較好測」就選 Store——兩者在這個尺寸上測試成本接近；選 Store 的理由應來自複雜度，不是測試口號。

## 取捨

- 條件：單一主題、寫入集中、非同步單純、無頻繁單筆實體更新 → 裸 signal service。
- 條件：只在一個元件樹 → 連 service 都不要，用元件 signal。
- 條件：主要是伺服器資料快取 → 先看 `httpResource`／資料抓取方案，不要假裝成客戶端 Store 問題。
- 不要期待：裸 service 會自動給你取消競態、entity 更新器、可組合的狀態 feature；那些要嘛手刻，要嘛換工具。

# SignalStore 什麼時候值得

換成 SignalStore 到底多得到什麼，哪些情況它不划算，以及最常見的反模式。

## 值得的條件

SignalStore 的價值不在「能存狀態」，而在把狀態、派生、方法收進一個固定形狀，並讓重複的模式能被抽成可重用的 feature。符合下面任一項就有理由：

- 集合實體，且單筆操作頻繁：`withEntities` 提供 `setAllEntities`、`addEntity`、`updateEntity`、`removeEntity` 等更新器，不必再手寫 `map`／`filter`。訂單與品項的關聯怎麼拆，見 {% post_link ngrx-22-entities-relations 訂單與品項的實體關聯 %}。
- 同一種非同步模式在多處重複：`rxMethod` 把 `switchMap`／`exhaustMap` 的取消語意放進方法裡，呼叫端只要給輸入（值、signal 或 Observable 都可以），見 {% post_link ngrx-22-rxmethod-entities rxMethod 與 withEntities %}。
- 需要抽出可重用的狀態模式：`signalStoreFeature` 讓「載入狀態」「分頁」「選取」變成可組合的積木，三個 store 共用同一份寫法。
- 要強制對外唯讀、單一寫入口：不需要靠命名紀律，型別與預設行為就擋住直接修改。
- 同一份狀態要跨路由與多個元件共用，且有明確的生命週期（根層單例，或路由層 `providers` 隨路由建立與銷毀，作用域規則同 {% post_link angular-22-di Angular 22.2.7 依賴注入 %}）。

## 可重用 feature：相對裸 service 的真正優勢

「可重用的狀態模式」是 SignalStore 相對裸 service 最大的優勢。把載入狀態抽成 feature，三個 store 共用：

```ts with-request-status.ts
import { computed } from '@angular/core';
import { signalStoreFeature, withComputed, withState } from '@ngrx/signals';

export type RequestStatus = 'idle' | 'pending' | 'fulfilled' | { error: string };

export const withRequestStatus = () =>
signalStoreFeature(
withState<{ requestStatus: RequestStatus }>({ requestStatus: 'idle' }),
withComputed(({ requestStatus }) => ({
  isPending: computed(() => requestStatus() === 'pending'),
  error: computed(() => {
    const s = requestStatus();
    return typeof s === 'object' ? s.error : null;
  }),
})),
);

export const setPending = () => ({ requestStatus: 'pending' as const });
export const setFulfilled = () => ({ requestStatus: 'fulfilled' as const });
export const setError = (error: string) => ({ requestStatus: { error } });
```

在任何 store 加一行 `withRequestStatus()`，就得到 `isPending` 與 `error`；更新時 `patchState(store, setPending())`。訂單列表與庫存警示可以這樣組：

```ts inventory-alert.store.ts
import { inject } from '@angular/core';
import { pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';
import { patchState, signalStore, withMethods } from '@ngrx/signals';
import { setAllEntities, withEntities } from '@ngrx/signals/entities';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { OrderApi } from './order-api';
import type { OrderSummary } from './order-model';
import { setError, setFulfilled, setPending, withRequestStatus } from './with-request-status';

/** 示意：用同一套 request status feature 管另一個集合 */
export const InventoryAlertStore = signalStore(
  { providedIn: 'root' },
  withEntities<OrderSummary>(),
  withRequestStatus(),
  withMethods((store, api = inject(OrderApi)) => ({
  refresh: rxMethod<void>(
  pipe(
  tap(() => patchState(store, setPending())),
  switchMap(() =>
  api.list().pipe(
  tapResponse({
    next: (orders) =>
    patchState(
    store,
    setAllEntities(orders.filter((o) => o.status === 'placed')),
    setFulfilled(),
    ),
    error: (e: Error) => patchState(store, setError(e.message)),
  }),
  ),
  ),
  ),
  ),
})),
);
```

裸 service 當然也能抽一個基底類別，但繼承比組合脆弱，而且沒有型別層級的「這個 store 具備哪些欄位」保證。`signalStoreFeature` 的組合是 SignalStore 的核心賣點，而不是 `withState` 本身——`withState` 你用手寫 signal 也能做。

## 提供範圍：不是全域的同義詞

```ts orders.routes.ts
import { Route } from '@angular/router';
import { OrderListStore } from './order-list.store';

export const ORDERS_ROUTES: Route[] = [
  {
    path: 'orders',
    providers: [OrderListStore], // 進入路由才建立，離開可銷毀
    loadComponent: () => import('./order-list.component').then((m) => m.OrderListComponent),
  },
];
```

若 `OrderListStore` 同時寫了 `{ providedIn: 'root' }` 又在路由 `providers` 再提供一次，會得到兩個實例，列表與詳情各看各的——這是 {% post_link ngrx-22-signal-store-basics SignalStore 基礎 %} 提過的陷阱。選型時一併決定生命週期：

- 跨整個後台、離開頁面也要保留（例如購物車）→ `providedIn: 'root'`。
- 進入功能區才需要、離開就該丟（例如精靈式多步表單的草稿）→ 路由或元件 `providers`，且不要 `providedIn: 'root'`。

SignalStore **不是**全域單例的同義詞；加不加 `providedIn: 'root'` 由你決定。

## 不值得的情況

- 狀態是單一元件內的區域狀態：用元件的 `signal` 或 `linkedSignal`，不需要 service，更不需要 Store。
- 只是單純讀取伺服器資料：`httpResource` 或 `toSignal` 已經處理載入中、錯誤與重新載入，再包 Store 是多一層手動轉接。
- 狀態小、寫入點集中：上一章的購物車。
- 專案只有一兩個人，且沒有跨 feature 共用狀態：結構靠自己的紀律就能維持，引入 Store 的學習成本回收期很長。
- 你想要的是伺服器端資料的快取、失效、背景重抓：這不是 SignalStore 的職責，它是客戶端狀態容器；這類需求要看 `resource` 系列或專門的資料抓取方案，不要期待 `rxMethod` 自己有快取策略。

## 不要期待什麼

- SignalStore **不會**替你做 immutable 檢查以外的事：`patchState` 要求你傳新物件，但深層結構你傳了舊引用，它不會警告，行為如同直接改原物件。
- SignalStore **不會**自動有 Redux DevTools 的時間旅行；`watchState`、`getState` 可以做日誌，要接 DevTools 要靠社群擴充（例如 ngrx-toolkit 的 devtools feature），不屬於 `@ngrx/signals` 本體，版本相容性要自己查。
- `rxMethod` **不會**替你處理錯誤：管線裡的錯誤沒接住，整條管線終結，之後的輸入都不會再被處理（原理見 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}）；所以範例每個內層都有 `tapResponse`。
- 把 `withMethods` 寫成「什麼都往裡塞」的上帝 store，是最常見的反模式：一個 store 管一個領域，跨領域靠元件或更高層的協調。
- 換成 SignalStore **不會**自動讓狀態設計變好：狀態拆錯的 service，換成 store 還是拆錯。

## 兩種寫法的實際差距

把前面的對照收斂：購物車這類小狀態，裸 service 與 SignalStore 差距接近零，選簡單的。訂單列表這類集合加非同步加單筆更新，SignalStore 的差距開始出現：

- `load` 內建取消前一次請求（`switchMap`），裸 service 要自己加。
- `cancel` 用 `updateEntity` 一行完成，裸 service 要寫 `map` 加展開。
- `loading`／`error` 的更新順序由 store 內集中處理；裸 service 的每個方法都要記得做。
- `withRequestStatus` 這類 feature 可以跨 store 重用；裸 service 多半變成複製貼上或脆弱的繼承。
- 測試時，store 與裸 service 一樣是 `TestBed.inject`；差別只在要替換 `OrderApi` 的 provider，兩者做法相同。

所以不是「SignalStore 更強」，而是「樣板收進框架」：它的收益隨狀態複雜度成長，而成本（學習與依賴）是固定的。當固定成本已被複雜度攤平，才值得付。

## 與前四篇的對應

- 痛點與「要不要換」的直覺：{% post_link ngrx-22-why-signal-store 選型入門 %}。
- `signalStore`／`withState`／`withMethods`／`withComputed`／`withHooks`：{% post_link ngrx-22-signal-store-basics SignalStore 基礎 %}。
- `rxMethod`、`tapResponse`、`withEntities` 入門：{% post_link ngrx-22-rxmethod-entities rxMethod 與 withEntities %}。
- 訂單與品項正規化、雙集合、檢視組裝：{% post_link ngrx-22-entities-relations 訂單與品項的實體關聯 %}。

本篇假設這些 API 你已會用；若某個條件「集合實體」或「重複非同步」對你還是抽象名詞，先回對應篇看完整 Demo，再回來做選型。


# 經典 @ngrx/store 與 Effects：對照

經典 Store 多給了什麼、多收了什麼，什麼情況下還值得選，以及它與本站歷史文 {% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %} 的關係。這裡只做對照，不是教學；新專案若選定經典 Store，請以 ngrx.io 現行文件為準，不要整份複製 Angular 13 時代的模組註冊。

## 它多給了什麼

經典 Store 的核心是「所有狀態變化都是一個有名字的 action」。這個設計換來的東西，SignalStore 預設沒有：

- **action 是跨 feature 的廣播**：訂單取消後，通知、報表、庫存三個 feature 的 reducer 與 effect 都能各自回應同一個 `Cancel Succeeded`，彼此不需要互相認識。SignalStore 的方法呼叫是點對點，要廣播得自己接事件匯流排或讓元件串呼叫。
- **完整的動作日誌**：每一個變化都有名字、有 payload，配合 Redux DevTools 能逐步回放、時間旅行、匯出重現。對需要稽核或重現線上問題的大型系統，這是實質價值，不是裝飾。
- **單向資料流是強制的**：元件只能 `dispatch`，改狀態只有 reducer；團隊規模大時，這種「不能繞過」比慣例可靠。
- **成熟的周邊**：`@ngrx/entity` 的 adapter、`@ngrx/router-store`、`@ngrx/store-devtools`、`provideMockStore` 與 marble 測試都有多年累積。SignalStore 生態在成長，但歷史深度不同。

用 OrderDesk 的「取消訂單」把廣播畫出來：

{% mermaid graph TB %}
Btn["客服按取消"] --> D["dispatch<br/>Cancel Requested"]
D --> E["cancelOrder effect"]
E --> API["OrderApi.cancel"]
API --> S["dispatch<br/>Cancel Succeeded"]
S --> R1["orderList reducer<br/>更新該筆 status"]
S --> R2["通知 feature<br/>推一則訊息"]
S --> R3["報表 feature<br/>今日取消 +1"]
S --> R4["庫存 feature<br/>釋放預留"]
classDef act fill:#fff3cd,stroke:#997404,color:#332701;
classDef ok fill:#d7f0dc,stroke:#2f7d4a,color:#102a18;
class D,S act;
class R1,R2,R3,R4,E,API,Btn ok;
{% endmermaid %}

若這四個反應都在同一個團隊、同一個 repo、而且願意由列表頁的元件在 `cancel` 成功後依序呼叫四個方法，SignalStore 加協調層就夠。一旦四個反應分屬不同套件或不同團隊，action 廣播的「彼此不認識」才變成剛需。

## 它多收了什麼

- **樣板**：一個行為至少要 action、reducer 的 `on`、selector、effect 四處改動，第二章的訂單列表已經看到兩個檔案加註冊；篩選派生再加 selector，取消失敗再加 action。
- **間接性**：從畫面按鈕追到狀態變化，要經過 dispatch → reducer／effect → 新 action → reducer，除錯時要在多個檔案之間跳。DevTools 能緩解，但學習曲線仍在。
- **與 signal 的接面**：Store 以 Observable 為主，讀成 signal 要靠 `selectSignal`；它能工作，但新專案若 signal-first，等於在邊界上多一次轉換。
- **型別與命名維護**：action 名稱是字串契約，改名要全域搜尋；`createActionGroup` 緩解了命名問題，但沒有消除「事件目錄」這份認知負擔。

## 與 Angular 13 歷史文的差異

本站 {% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %} 是課程時代的完整教學：觀念、CRUD、多項 state，寫法建立在 NgModule、`StoreModule.forRoot`／`forFeature`、`EffectsModule`、類別裡的 `createEffect`，而且當時沒有 Angular Signals，也沒有 `@ngrx/signals`。讀那篇時請當**歷史對照**，不要當 Angular 22 的起手式。

現代形狀相對歷史文的具體差異：

- 註冊：`provideStore`／`provideState`／`provideEffects` 進 `ApplicationConfig` 或路由 `providers`，不再預設用根 `AppModule`。
- Effect：優先 functional `createEffect(() => …, { functional: true })`，用 `inject(Actions)`；類別式仍可用，但新碼沒必要。
- 讀取：元件用 `store.selectSignal(selector)` 接 signal 模板；不必再為每個欄位手寫 `async` pipe，除非你有意留在 Observable 世界。
- 並存：同一應用可以同時有經典 Store 與 SignalStore；官方並未要求二選一。

{% note danger %}
**不要把 13 文的模組片段貼進 22 專案**
`StoreModule.forRoot` 配 `platformBrowserDynamic().bootstrapModule` 的範例，會和 Standalone 預設、`bootstrapApplication` 衝突。要的是「action／reducer／effect 的概念」，不是那份註冊樣板。概念仍有效：action 描述事件、reducer 純函式算下一份 state、effect 處理副作用——這些在 22.0.1 沒變。
{% endnote %}

## 什麼時候還選經典 Store

- 既有的大型專案已經是經典 Store，團隊熟悉、DevTools 工作流成熟：不要為了新而新，搬遷成本通常高於收益；新功能可以在同一專案裡用 SignalStore，兩者可以並存（SignalStore 並不要求你先移除 `@ngrx/store`）。
- 需要 action 作為跨 feature 的事件匯流，且 feature 之間要刻意保持互相不認識。
- 需要完整動作日誌與時間旅行，作為稽核或重現問題的正式手段。
- 團隊規範要求「全部狀態變化可記錄」，且願意付樣板成本。

除此之外，新的 Angular 22 應用預設不從經典 Store 開始。NgRx 官方也把 SignalStore 定位為較輕量、以 signal 為基礎的選項，並持續擴充；較新的實驗性 API（若文件仍標 experimental）是否已穩定、簽章為何，以 22.0.1 的官方文件為準，本篇不依賴。

## 混用時的單一真相來源

兩者並存時，約定清楚誰擁有哪一份狀態：一份資料只能有一個「真相來源」。最容易出事的是把同一份訂單同時放在 Store 與 SignalStore，兩邊各自更新、互相漂移。

```ts bridge.wrong.ts
// 錯：雙向同步，最後誰贏看時序
store.select(orderListFeature.selectOrders).subscribe((orders) => {
  patchState(orderListStore, setAllEntities(orders)); // 假設關掉了 protectedState
});
orderListStore.load(); // 又從 API 灌一份進 SignalStore
```

```ts bridge.ok.ts
import { inject } from '@angular/core';
import { Store } from '@ngrx/store';
import { orderListFeature } from './order-list.feature';

/** 正確：SignalStore 或元件只讀經典 Store 的投影，不另存一份可寫副本 */
export function injectOrderSummariesFromStore() {
  const store = inject(Store);
  return store.selectSignal(orderListFeature.selectOrders);
}
```

要跨過去，用單向橋接（例如元件或薄 service 只 `selectSignal` 讀經典 Store；或相反，經典 feature 只消費 SignalStore 經由 action 轉發的結果），不要雙向同步。

{% note warning %}
**混用的邊界**
「可以並存」不等于「應該到處並存」。並存的合理單位是 feature：舊的結帳流程留在經典 Store，新的客服列表用 SignalStore。同一條使用者旅程裡反覆跨兩套，除錯成本會高於任選其一。
{% endnote %}

## 取捨

- 條件：跨 feature 廣播、稽核級動作日誌、既有經典 Store 資產 → 經典 Store 加 effects。
- 條件：新專案、signal-first、狀態複雜但事件不需廣播 → SignalStore。
- 不要期待：經典 Store 在小需求上「比較正統」或「比較快」；正統不解決尺寸問題，樣板成本卻固定存在。

# 決策指南與遷移路徑

拿到一個新的狀態需求，照什麼順序問問題，最後落在哪一種做法；以及已經寫歪時怎麼遷，而不必全專案翻新。

## 決策順序

{% mermaid graph TD %}
A["新的狀態需求"] --> B{"只在單一元件內使用?"}
B -- "是" --> C["元件內 signal<br/>或 linkedSignal"]
B -- "否" --> D{"只是讀取伺服器資料?"}
D -- "是" --> E["httpResource<br/>或 toSignal"]
D -- "否" --> F{"要跨功能區共用<br/>且有集合單筆更新<br/>或重複的非同步模式?"}
F -- "否" --> G["裸 signal service"]
F -- "是" --> H{"需要跨 feature 事件廣播<br/>或完整動作日誌?"}
H -- "否" --> I["SignalStore"]
H -- "是" --> J["經典 Store + Effects"]
classDef pick fill:#d7f0dc,stroke:#2f7d4a,color:#102a18;
classDef other fill:#f3f3f3,stroke:#999,color:#333;
class C,E,G,I,J pick;
class A,B,D,F,H other;
{% endmermaid %}

圖中綠色是「落地的選擇」，灰色是「判斷點」。判斷順序從便宜到貴：先問能不能不要共用，再問能不能不要自己管，最後才問要不要事件匯流。跳過前面的問題直接跳到 Store，是最常見的過度設計。

## 三種做法各自管什麼

- **裸 signal service**：管一個主題的狀態與派生。付出的是紀律（私有可寫、方法寫入）；得到的是零依賴、零新概念。不要期待它有取消競態、實體更新器或跨 store 的可重用模式。
- **SignalStore**：管一個領域的狀態、派生與方法，並讓狀態模式可組合。付出的是 `@ngrx/signals` 依賴與一套概念（feature、`patchState`、`rxMethod`）；得到的是固定結構、實體更新器、取消語意與可重用的 feature。不要期待它有 action 日誌、時間旅行或伺服器資料的快取。
- **經典 Store 加 effects**：管需要事件語義的應用狀態，且每個變化都是有名字的事件。付出的是樣板與間接性；得到的是廣播、日誌、DevTools 與成熟的周邊。不要期待它在小需求上「快」，也不要期待它與 signal 無縫。

## 用 OrderDesk 的功能實際對應

把決策樹落到具體功能，避免「理論上都對、實務上不知怎麼選」：

- **客服面板的購物車**：裸 signal service。小、單一主題、無非同步。若之後要跨裝置同步購物車，那是同步協定問題，不是先換成經典 Store 就能解決。
- **側邊欄是否收合、目前選中的分頁**：元件或 layout 層的 signal。
- **分類下拉選單資料**：`httpResource`，或 service 欄位的 `toSignal` 加 `shareReplay`（見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %}）。
- **訂單列表**（篩選、單筆取消、重試、與詳情頁共用）：SignalStore，搭配 `withEntities` 與 `rxMethod`。
- **訂單與品項的關聯、跨頁面共用、有多個方法互相協作**：SignalStore 加 `signalStoreFeature` 抽出共用的載入狀態；正規化手法見 {% post_link ngrx-22-entities-relations 實體與關聯 %}。
- **訂單取消後，通知、報表、庫存各自要有動作，而且三個團隊各自維護**：這是經典 Store 加 effects 的位置；如果這三個畫面其實都在同一個團隊與同一個 repo，用 SignalStore 加元件層協調或 `Subject` 事件就夠，不必為「將來可能分隊」預付樣板。
- **對話框開合、表格欄位排序的本地偏好**：元件 signal；若要持久化到 `localStorage`，小 service 加 `withHooks` 等級的邏輯即可，購物車基礎篇的持久化模式可參考 {% post_link ngrx-22-signal-store-basics SignalStore 基礎 %} 的 `withHooks` 章，但尺寸小的話裸 service 同樣能做。

## 決策時的反例：看起來像 Store、其實不是

```ts not-a-store-reason.ts
// 錯：為了「將來可能有取消競態」先上 SignalStore，目前卻只有一次載入
// 錯：為了讓新人「學 NgRx」把側欄開關做成 store
// 錯：因為經典 Store「比較完整」而從購物車起手
// 對：先寫紀律版裸 service；痛點出現兩個以上再遷
```

「將來可能」不是條件；「現在已經」才是。遷移路徑便宜（下一節），所以提前支付學習與樣板成本通常不划算。

## 遷移路徑

遷移是「在需要的位置換」，不是全專案一次翻新。

### 從裸 service 到 SignalStore

1. 挑一個痛點最大的 service（通常是訂單列表，不是購物車）。
2. 保持對外 API 不變：欄位名稱（`orders`／`loading`／`error`）、方法簽章（`load()`／`cancel(id)`）盡量一致。
3. 內部改成 `signalStore`：`signal` → `withState`／`withEntities`，`computed` → `withComputed`，方法 → `withMethods`，非同步 → `rxMethod`。
4. 元件繼續 `inject(XxxService)` 或改名為 `inject(XxxStore)`；若改名，一次只改一個功能區。
5. 測試先跑綠：同一組 `OrderApi` stub，斷言 signal 讀值。

這是最便宜、風險最低的一步，也是本篇推薦的預設遷移方向。{% post_link ngrx-22-why-signal-store 選型入門 %} 裡把舊 service 暫時變成委派層的手法，同樣適用。

### 從經典 Store 到 SignalStore

1. 新功能預設用 SignalStore；舊功能留著。
2. 等某個 feature 要大改（例如訂單列表重做 UI）時，才整包搬。
3. 對應關係：`selector` → `withComputed`；reducer 的 `on` → `patchState`；effect → `rxMethod`；entity adapter → `withEntities`。
4. action 日誌若仍需要，先不要搬那個 feature；或只把「不需要廣播」的局部狀態搬走。
5. 並存期間同一份資料只留一個真相來源，不雙向同步。

### 從元件 signal 誤升到 Store 的回退

若發現某個 store 只有兩個欄位、一個方法、單一元件使用，回退是合法的：把狀態搬回元件或 layout service，刪掉 store 檔。選型允許回頭，不允許面子。

## 遷移前檢查清單

- 現有測試能不能在對外 API 不變的前提下跑綠？
- 有沒有元件直接改公開 signal（遷移前先收斂成方法）？
- 有沒有兩個 service 互相寫入（先拆資料流，再換工具）？
- `providedIn` 與路由 `providers` 會不會造成雙實例？
- 團隊是否同意「這份狀態的真相來源」只有一個地方？

這五件事沒顧好，換套件只會把問題換個地方。

## 不要期待什麼

- 換成 SignalStore **不會**自動讓狀態設計變好。
- 選型**不是**一次定終身：用裸 service 起步、痛了再換，通常比一開始就上 Store 更便宜，因為你會有真實的痛點來指導 store 的切法。
- 同一個專案**不需要**全部用同一種：三種工具各有適合的尺寸，混用本身不是問題，問題是同一份資料有兩個來源。
- 版本號對齊是**必要**的：NgRx 的主版本跟隨 Angular 主版本，Angular 22 搭 `@ngrx/signals` 22.x；升級 Angular 時，一起檢查 NgRx 的 migration 說明與 changelog（22.0.1 為 22.0.0 之後的 patch）。

## 一句話總表（條件 → 選擇）

- 單一元件樹 → 元件 `signal`／`linkedSignal`
- 幾乎只讀伺服器 → `httpResource`／`toSignal`
- 跨頁、小、同步、寫入口少 → 裸 signal service
- 跨頁、集合／非同步／可重用模式 → SignalStore
- 跨 feature 廣播或稽核日誌 → 經典 Store + effects
- 既有經典 Store 大系統 → 保留；新功能可 SignalStore 並存

## 場景演練：五個需求怎麼問

把決策樹編成可口述的五題。面對新票時，依序問完再動手；跳題通常就是過度設計的起點。

### 場景一：列表頁的「進階篩選」面板開合

客服在訂單列表按「進階篩選」，面板滑出；條件尚未套用前，開合狀態只影響這一頁的排版。

- 只在單一元件樹？是。
- 結論：元件內 `signal`（例如 `panelOpen`），不要 service，不要 Store。
- 若篩選條件要記住到下次進來：仍先考慮路由 query（分享連結、重新整理可還原），再考慮 layout service；不要為了「記住」直接上 SignalStore。

### 場景二：客服備註草稿

詳情頁有一個「內部備註」文字框，打字中尚未存檔；存檔是一次 `POST`。

- 草稿文字：元件 `signal` 或表單控制項。
- 存檔中／成功／失敗：若只有這一頁用，元件內狀態或 `httpResource`／單次訂閱即可。
- 若「未存檔就離開要警告」跨子元件：把 `dirty` 放進詳情頁的父元件或該路由的小 service，仍不必 Store。

### 場景三：通知鈴的未讀數

頁首鈴鐺顯示未讀數；通知中心頁可以標記已讀；WebSocket 偶爾推新通知。

- 跨頁面？是。
- 主要是伺服器資料？是，但有本地「已讀」樂觀更新。
- 集合單筆更新？是（單則已讀）。
- 重複非同步模式？若還有訂單列表、庫存警示同一套載入旗標，開始偏向 SignalStore。
- 需要跨 feature 廣播？若「新通知到達」還要讓報表頁即時加一筆，而且報表團隊不依賴通知模組，才評估經典 Store 的 action。多數中小型後台：一個 `NotificationStore`（SignalStore）就夠。

### 場景四：出貨作業的掃描槍緩衝

出貨台連續掃條碼，緩衝區累積 SKU，按「確認出貨」一次送出；緩衝只活在這個工作站頁面。

- 單一路由生命週期？是 → 路由 `providers` 的裸 service 或 SignalStore 都可。
- 有沒有實體集合單筆刪改？有（掃錯要移除）。
- 有沒有複雜非同步？送出一次，用 `exhaustMap` 防重送即可。
- 建議：若只有這一個頁面用，路由級裸 service 足夠；若同一套「掃描緩衝」要在退貨台重用，再抽 `signalStoreFeature` 做成 SignalStore。

### 場景五：財務匯出的稽核軌跡

管理者匯出「本月取消訂單」CSV；合規要求能回答「誰在何時按下匯出、當時篩選條件是什麼」，並且要能在出問題時重放操作序列。

- 這不是「狀態複不複雜」的問題，而是「事件要不要成為一等公民」。
- 若稽核後端已記錄 API 呼叫，前端不一定需要經典 Store。
- 若合規要求前端動作日誌與時間旅行作為內部調查工具，經典 Store + DevTools（或等效的 action 紀錄管線）才對得上需求。
- 不要用「我們有匯出按鈕」當理由上經典 Store；要用「我們需要可重放的動作序列」當理由。

## 同一行為在三種做法的成本對照

以「取消一筆訂單」為單位，估算你要動到的概念數（不是絕對行數）：

- **裸 service**：`cancel` 方法內訂閱 API → 更新陣列 → 設錯誤。概念約三個。漏掉的是取消競態與統一旗標。
- **SignalStore**：`cancel: rxMethod` + `concatMap` + `tapResponse` + `updateEntity`。概念約四到五個，但形狀固定，下一個「標記出貨」幾乎複製貼上再改欄位。
- **經典 Store**：`Cancel Requested`／`Succeeded`／`Failed` 三個 action + reducer 兩到三個 `on` + 一個 effect + 元件 `dispatch`。概念約八到十個；換到的是其他 feature 能監聽 `Succeeded`。

成本對照要配「誰會聽這個成功事件」一起看。沒有第二個聽眾時，經典 Store 的八到十個概念是純overhead；有三個聽眾且不能互相 import 時，這筆成本才買到解耦。

## 除錯時你會看哪裡

選型也影響除錯路徑，這點常被忽略。

- **裸 service**：在方法斷點、或對 `asReadonly()` 的 signal 在 Angular DevTools／日誌裡觀察。資料流短，但寫入口一散，斷點要下很多處。
- **SignalStore**：斷點集中在 `withMethods`；`watchState` 可印每次 `patchState` 後的快照。外部無法亂改 state（預設），所以「狀態被改了但找不到呼叫端」的機率較低。
- **經典 Store**：Redux DevTools 看 action 序列；哪一個 reducer 回應了哪個 action 一目了然。代價是你要熟悉「先有哪一個 Requested，才有哪一個 Succeeded」。

若團隊已經靠 DevTools 活著，突然把核心流程改成 SignalStore，要補上替代的可觀測性（日誌、`watchState`、測試），否則短時間內除錯手感會變差——這是遷移成本的一部分，不是 SignalStore 的缺陷。

## 測試策略怎麼跟著選型變

三種做法都能測，但測試的「斷言對象」不同。

```ts order-list.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { of, throwError } from 'rxjs';
import { OrderApi } from './order-api';
import { OrderListStore } from './order-list.store';
import type { OrderSummary } from './order-model';

describe('OrderListStore', () => {
  const sample: OrderSummary[] = [
    {
      id: 'A-1',
      customer: '王小明',
      status: 'placed',
      total: 100,
      placedAt: '2026-11-01T00:00:00.000Z',
    },
  ];

  it('load 成功後 entities 有資料且 loading 結束', () => {
    TestBed.configureTestingModule({
      providers: [
        OrderListStore,
        { provide: OrderApi, useValue: { list: () => of(sample), cancel: () => of(void 0) } },
      ],
    });
    const store = TestBed.inject(OrderListStore);
    store.load();
    expect(store.entities()).toEqual(sample);
    expect(store.loading()).toBe(false);
    expect(store.error()).toBeNull();
  });

  it('load 失敗時寫入 error', () => {
    TestBed.configureTestingModule({
      providers: [
        OrderListStore,
        {
          provide: OrderApi,
          useValue: { list: () => throwError(() => new Error('網路中斷')), cancel: () => of(void 0) },
        },
      ],
    });
    const store = TestBed.inject(OrderListStore);
    store.load();
    expect(store.error()).toBe('網路中斷');
    expect(store.loading()).toBe(false);
  });
});
```

經典 Store 的對等測試通常斷言「dispatch 之後 state 經由 selector 變成什麼」，或對 effect 做 marble 測試。裸 service 則直接斷言方法後的 signal 值。選型時若「團隊只會寫其中一種測試」，遷移計畫要包含測試手法的轉換，否則 CI 會變成形式主義。

## 組織與程式碼擁有權

工具會逼出組織問題：

- **一人維護的小後台**：裸 service + 少量 SignalStore 通常是甜蜜點；經典 Store 的樣板會變成儀式。
- **多團隊、模組邊界清楚**：經典 Store 的 action 契約可以當跨團隊協定；也可以改用明確的應用事件匯流排，不一定非 NgRx 不可，但若已經在 NgRx 生態，經典 Store 最省事。
- **同一團隊但模組很多**：SignalStore 按領域切 store，搭配 `signalStoreFeature` 統一載入旗標，比一個巨型經典 Store 好維護。

選型文件裡寫「我們用 NgRx」卻不寫「哪一種 NgRx、什麼尺寸用什麼」，新人仍會把側欄開關做成 feature。本篇的決策樹就是要補那一句沒寫出來的規範。

## 常見爭論的裁定

- **「SignalStore 是不是比較不純的 Redux？」**——它本來就不是 Redux。用 Redux 純度當評分標準，會選錯尺寸。
- **「沒有 action 就無法追蹤。」**——可以追蹤，只是手法不同（方法名、`watchState`、後端稽核）。若追蹤必須是可重放的全域事件序列，那是經典 Store 的主場。
- **「先全部 SignalStore，以後再優化。」**——與「先全部經典 Store」一樣是提前付費。預設應是元件 signal → 裸 service → SignalStore → 經典 Store。
- **「歷史文教了經典 Store，所以新專案也該從那裡開始。」**——{% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %} 教的是當時主線；主線已變成 signal-first。概念可遷移，起手式不可照抄。

## 把系列五篇收成一張責任圖

{% mermaid graph TB %}
W["why-signal-store<br/>何時離開區域 signal"] --> B["signal-store-basics<br/>同步狀態形狀"]
B --> R["rxmethod-entities<br/>非同步與集合"]
R --> E["entities-relations<br/>正規化關聯"]
E --> X["boundaries<br/>三種做法怎麼選"]
X --> C1["裸 service"]
X --> C2["SignalStore"]
X --> C3["經典 Store"]
classDef done fill:#d7f0dc,stroke:#2f7d4a,color:#102a18;
classDef now fill:#fff3cd,stroke:#997404,color:#332701;
class W,B,R,E done;
class X,C1,C2,C3 now;
{% endmermaid %}

前四篇把「會寫」練完；本篇把「該不該寫、寫哪一種」釘死。若你只讀本篇卻不會 `rxMethod`，決策會停在口號；若你只讀前四篇卻不讀本篇，很容易把所有東西都做成 store。

## 機制：為什麼「固定形狀」比「能存狀態」重要

三種做法都能存狀態。差在「下一個進來的人要改狀態時，會撞到什麼約束」。

裸 service 的約束是社會性的：你約定 `_orders` 私有、只透過方法改。TypeScript 的 `private` 在編譯後不存在於執行期；同檔案或故意寫成公開欄位就能繞過。`asReadonly()` 擋住的是「拿到的那個參考不能 `set`」，不是「世界上不存在可寫參考」。

SignalStore 的約束是型別性的：對外暴露的是 `StateSource`，`patchState` 的第一參數在 `protectedState` 預設下不是 `WritableStateSource`，元件檔一寫就編譯失敗。這把 code review 從「拜託不要直接改」變成「編譯器先擋」。

經典 Store 的約束是架構性的：元件根本拿不到可寫 state，只能 `dispatch`。就算有人從 effect 裡做出奇怪的事，DevTools 仍會留下 action 名字，事後對帳比「某個 service 的私有欄位被反射改掉」容易。

所以選型其實是在選**約束的強度與成本**：

- 社會性約束：成本低、強度低，適合小狀態、小團隊。
- 型別性約束：成本中、強度中，適合中大型客戶端狀態。
- 架構性約束：成本高、強度高，適合要跨團隊協定或稽核的狀態。

把強度選得比問題大，會痛苦在樣板；把強度選得比問題小，會痛苦在除錯。本篇所有「條件 → 選擇」都是在對齊這兩種痛苦。

## 反模式清單：寫錯時長什麼樣子

### 反模式一：上帝 Store

一個 `AppStore` 同時擁有購物車、訂單、通知、使用者偏好、主題色。短期看起來「inject 一次就有全部」，長期每個功能改動都碰同一檔案、合併衝突變常態，測試也無法只開一塊。

修法：按領域拆 store／service；跨領域協調放在元件或明確的應用服務，而不是讓 store 互相 `inject` 對方再互寫。

### 反模式二：為了 DevTools 而上經典 Store

團隊其實沒有稽核需求，只是覺得 DevTools「很酷」，於是購物車也走 action。結果新人第一週都在背 action 命名，功能速度下降，最後 DevTools 也沒人開。

修法：DevTools 是經典 Store 的加分，不是起手理由。需要可觀測性時，SignalStore 可用 `watchState` 打日誌；真正要時間旅行再升級。

### 反模式三：SignalStore 裡直接訂閱卻不管退訂

把 `api.list().subscribe(...)` 寫進 `withMethods` 而不用 `rxMethod`，等於回到勉強版裸 service，還多付了 Store 的學習成本。store 銷毀時若沒退訂，路由級 store 反覆進出就漏記憶體。

修法：非同步一律 `rxMethod`（或 `withHooks` 裡可被 `DestroyRef` 清掉的管線）。這是 {% post_link ngrx-22-rxmethod-entities rxMethod 與 withEntities %} 的主線，本篇只點名。

### 反模式四：雙真相來源

經典 Store 有一份 `orders`，SignalStore 又有一份，中間用 `effect` 雙向同步。表面「兩邊都能用」，實際是競態產生器：誰先寫、誰覆蓋、失敗回滾改哪一邊，全無單一答案。

修法：選一個真相來源；另一邊只讀投影。遷移期間可用委派層，但委派層不可寫兩邊。

### 反模式五：把 server state 硬塞進客戶端 Store 當快取中心

用 SignalStore 手刻「過期時間、背景重抓、請求去重」，最後做出一個簡陋的資料抓取函式庫。Store 負責的是客戶端規則（篩選、樂觀更新、UI 工作流程），不是取代 HTTP 快取層。

修法：讀多寫少的資料優先 `httpResource`／既有資料抓取方案；只有「本地規則很多」的那一段才進 Store。

## 與 Angular 內建方案的邊界

選型時還有兩個常被漏掉的對手：

- `resource`／`httpResource`：宣告式抓資料，適合「參數 in、資料 out」。它不是 Store，沒有「取消訂單後只改一筆實體並廣播」的領域模型；硬用它管購物車規則會很彆扭。
- `linkedSignal`：適合「來源變了要重置本地狀態」的局部場景（例如選中的訂單變了，備註草稿要清空）。它解決的是局部派生與重置，不是跨頁共用。

這兩樣與裸 service／SignalStore 不是取代關係，是分層關係：外層抓資料，內層放規則。把分層做反（規則寫在模板、資料抓取寫在 store 的十個 `rxMethod` 卻沒有實體模型）會讓每一層都難測。

## 從 PR 審查角度看選型

審查 Pull Request 時，可以用三個具體問題代替「為什麼不用 Store／為什麼要用 Store」這種空戰：

1. **這份狀態的讀者有幾個路由或功能區？** 答案是一個，却出現了 `signalStore`，請作者說明痛點；答案是多個，却把可寫 signal 公開在 service 上，請作者先收斂寫入口。
2. **這次變更有沒有新增「第二個聽眾」？** 例如取消成功後第一次要通知其他模組。有，才討論廣播；沒有，不要預建 action 目錄。
3. **失敗時使用者怎麼恢復？** 重試按鈕接在哪裡、錯誤字串存在哪裡、會不會留下半更新的實體。三種做法都能做對，也能做錯；審查應看錯誤路徑是否完整，而不是只看快樂路徑的語法甜度。

這三個問題能把討論釘在行為與範圍，避免變成框架粉絲互刷。本篇的決策樹就是為了讓這三個問題有共同語言。

## 回顧：OrderDesk 建議配置（可當團隊預設）

下列配置不是唯一正解，但是一個「大多數中小型客服後台」的合理預設，拿來當 PR 檢查清單比空談架構有用：

- 頁首購物車徽章與湊單：`CartService`（裸 signal service，`providedIn: 'root'`）。
- 訂單列表與詳情共用集合：`OrderListStore`（SignalStore + `withEntities` + `rxMethod`）。
- 訂單與品項關聯編輯：獨立的關聯 store 或同一 store 雙集合（見 {% post_link ngrx-22-entities-relations 實體與關聯 %}），不要把品項巢狀回寫進列表 DTO 之後再到處深拷貝。
- 通知未讀：`NotificationStore`（SignalStore）；若未來通知必須驅動多個獨立套件，再抽 `NotificationActions` 進經典 Store。
- 側欄、主題、對話框：元件或 layout signal。
- 分類選項、系統設定：`httpResource` 或唯讀 service。
- 既有財務模組若已是經典 Store：保留；新客服模組不強制搬進去。

新票來時，作者在 PR 描述用一句話標明落點（例如「裸 service：無非同步、單主題」）。審查者對照本篇決策樹，不同意就討論條件，不要討論口味。

## 快速問答

**問：新 Angular 22 專案預設該裝哪一個？**  
答：先不裝 NgRx。有跨頁狀態再用裸 service；出現集合單筆更新或重複非同步模式再裝 `@ngrx/signals`。不要預設安裝 `@ngrx/store`，除非已確定有廣播或稽核需求。

**問：已經裝了 signals 套件，購物車要不要一起搬進去？**  
（指 `@ngrx/signals`。）  
答：不必。套件在專案裡不等於每個狀態都要用它。購物車繼續裸 service 完全合理。

**問：SignalStore 能不能完全取代經典 Store？**  
答：在「單一團隊、不需要 action 廣播與時間旅行」的前提下，大多數應用可以只靠 SignalStore。需要跨 feature 事件契約或稽核級日誌時，經典 Store 仍有位置；也可以兩者並存。

**問：經典 Store 是不是過時了？**  
答：沒有過時，而是不再是 signal-first 新專案的預設起手式。大型既有系統與特定事件需求仍然適合它。過時的是「不分尺寸一律 Redux 風格」的教條。

**問：要不要等 NgRx 某個事件外掛穩定再決定？**  
答：不要把產品進度掛在實驗性 API 上。用本篇的穩定面（service／SignalStore／Store+Effects）做決定；外掛穩定後是加分，不是前置條件。簽章以你鎖定的 22.0.1 文件為準。

**問：本篇與 why-signal-store 會不會重複？**  
答：有刻意重疊的「何時離開區域 signal」判斷，但那篇停在「要不要 SignalStore」；本篇把裸 service、SignalStore、經典 Store 三條路攤平，並加上遷移與歷史文對照。重複的是決策的上半段，不是整篇。

## 落地後三十天怎麼複盤

選型不是寫進 ADR 就結束。建議在功能上線後約三十天做一次短複盤，只問三件事：

1. **寫入口有沒有重新散掉？** 若 SignalStore 已經上線，卻又出現元件直接依賴內部實作、或測試為了圖方便把 `protectedState` 關掉到正式碼，代表約束被繞過，要修的是紀律而不是再換工具。
2. **有沒有第二個聽眾出現？** 產品若開始要求「取消成功必須同步驅動通知與庫存」，而目前是元件裡串三個方法，就要重估廣播成本；若三十天後仍然只有列表自己關心，經典 Store 的提案可以繼續擱置。
3. **新人第一次改狀態要多久？** 若答「找齊 action／reducer／effect 要半天」但功能本身只是改一個欄位，樣板成本可能選高了；若答「不知道該改哪個 service 的哪個公開 signal」，約束強度又選低了。

複盤結論應寫回團隊的選型清單（本篇「OrderDesk 建議配置」那一節），讓下一張票少辯一次。工具可以留，規範要活。

## 與 TypeScript／Angular 系列的銜接

狀態選型會碰到型別與框架邊界，相關文章可以這樣接：

- 領域型別、聯合型別、可辨識聯集：{% post_link typescript-7-foundations TypeScript 7 基礎 %}、{% post_link typescript-7-typesystem TypeScript 7 型別系統 %}。
- Angular 專案與 Standalone 起手：{% post_link angular-22-foundations Angular 22 入門與專案 %}。
- signal 與 DI 基本功：{% post_link angular-22-signals 響應式狀態 %}、{% post_link angular-22-di 依賴注入 %}。
- HTTP 與錯誤狀態形狀：{% post_link angular-22-http HTTP 入門 %}。
- RxJS 管線與 Angular 交接：{% post_link rxjs-7-angular RxJS 與 Angular 應用 %}。

本篇不重複那些基礎，但選型判斷預設你已具備。缺哪一塊，就先補哪一篇，再回來套決策樹。

# 版本與官方文件

下面收官方入口，方便回查本篇鎖定的版本，以及該讀哪些官方文件。

## 版本鎖定

- `@ngrx/signals`：22.0.1（npm 發布紀錄含 22.0.1 patch；peer 與 Angular 22 對齊）。
- `@ngrx/store`／`@ngrx/effects`／`@ngrx/operators`：與主版本 22 對齊時一併安裝；本篇經典 Store 範例假設同一主版本家族。
- Angular：22.2.7（與本站 Angular 22 系列一致）。
- RxJS：7.8.2。
- TypeScript：以 Angular 22 允許的 6.0.x 為準（不是 TypeScript 7.x）；細節見 {% post_link angular-22-foundations Angular 22 入門與專案 %}。

三種做法用到的 API（`signalStore`、`withState`、`withComputed`、`withMethods`、`withEntities`、`rxMethod`、`signalStoreFeature`、`tapResponse`、`createFeature`、`createActionGroup`、`createEffect`）自近幾個主版本起都屬穩定面；事件導向外掛與其他較新的 API，是否仍標示為實驗性，請以 22.0.1 的官方文件為準。

## 為什麼本篇不重教 API

讀者若期望在這裡學會 `withEntities` 的每一個更新器，會失望——那些內容在第三、四篇已經用完整 Demo 走過。這裡重複出現的程式碼，目的是並排形狀，讓「同一個取消按鈕」在三種世界裡各長什麼樣子，而不是再講一次 `updateEntity` 的參數。

若你發現自己在本篇一直回頭查「`rxMethod` 的第一個泛型是什麼」，請暫停選型，先把 {% post_link ngrx-22-rxmethod-entities 非同步篇 %} 的範例跑熟。選型建立在「寫得出兩種以上做法」之上；只會一種時，決策會退化成偏好。

同理，經典 Store 的完整 CRUD 教學也不在這裡。需要補齊歷史脈絡時讀 {% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %}；需要現行簽章時讀 ngrx.io。本篇只保留「夠你判斷成本」的骨架。

## 版本鎖定與核對點

- `@ngrx/signals` 22.0.1：changelog 含 entity id 字串／數字等價等 patch；`protectedState` 自 v18 起預設保護外部 `patchState`。
- 經典 Store 的 modern 註冊與 functional effects，以 ngrx.io 現行 Store／Effects 指南為準。
- {% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %} 僅作歷史對照，不必在 Angular 22 重跑。
- Redux DevTools／社群 devtools feature 的相容矩陣、混用經典 Store 與 SignalStore 的完整遷移案例碼，不在本篇範圍；選型原則見決策章。

## 官方文件

NgRx 不是瀏覽器功能，沒有 caniuse 資料；瀏覽器門檻看 Angular 22 的官方支援清單。

{% blockquote NgRx https://ngrx.io/guide/signals %}
SignalStore 的總覽、`patchState` 與 store 保護機制，以及自訂 feature 的寫法。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store %}
`signalStore` 與 `with*` 組合的詳細說明。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/store %}
經典 Store 的概念：action、reducer、selector，以及與 effects、entity 的搭配。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/effects %}
Effects 的現代寫法與 functional effects。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/signals %}
signal、computed、linkedSignal 的官方說明，是裸 service 寫法的基礎。
{% endblockquote %}

{% blockquote npm https://www.npmjs.com/package/@ngrx/signals %}
`@ngrx/signals` 的發布版本與 peer 依賴範圍。
{% endblockquote %}

## 系列閱讀順序

1. {% post_link ngrx-22-why-signal-store 選型入門 %}
2. {% post_link ngrx-22-signal-store-basics SignalStore 基礎 %}
3. {% post_link ngrx-22-rxmethod-entities rxMethod 與 withEntities %}
4. {% post_link ngrx-22-entities-relations 訂單與品項的實體關聯 %}
5. 本篇：邊界與對照

相關前置：{% post_link angular-22-signals 響應式狀態 %}、{% post_link angular-22-di 依賴注入 %}、{% post_link angular-22-http HTTP 入門 %}、{% post_link rxjs-7-angular RxJS 與 Angular 應用 %}。歷史對照：{% post_link angular-13-ngrx Angular 13.2：NgRx 狀態管理 %}。

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## 為什麼 OrderDesk 狀態選型會卡住

- 客戶端狀態（client state）
- 伺服器狀態（server state）
- 選型（technology choice／trade-off）
- 單一真相來源（single source of truth）
- 寫入口（write entry）
- 競態（race condition）

## 同一份 OrderDesk 需求，三種做法

- 信號（signal）：永遠有目前值、同步讀取、自動追蹤依賴的響應式狀態。
- 計算信號（computed）
- 唯讀信號（asReadonly）
- 信號儲存庫（SignalStore）：NgRx 以 signal 為基礎的狀態管理方案。
- 實體（entity）：有唯一識別、可正規化存放的資料，如訂單與品項。
- 更新狀態（patchState）：SignalStore 用來局部更新 state 的函式。
- 響應式方法（rxMethod）：SignalStore 中接受 RxJS 管線的方法工廠。
- 回應處理器（tapResponse）：`@ngrx/operators` 提供的運算子，把成功與失敗分開處理並避免管線終結。
- 經典儲存庫（`@ngrx/store`）：以 action、reducer、selector 為核心的 NgRx 全域狀態方案。
- 動作（action）：描述「發生了什麼事」的具名事件物件。
- 歸約器（reducer）：根據 action 與目前狀態算出新狀態的純函式。
- 選擇器（selector）：從 state 取出或派生資料的函式。
- 副作用（effect）：接收 action、執行非同步工作並派發新 action 的邏輯。
- 功能切片（feature／createFeature）：經典 Store 中一個領域的 state 加 reducer 加衍生 selector 的單位。
- 動作群組（createActionGroup）

## 裸 signal service 什麼時候夠用

- 裸服務（bare signal service）：不依賴 NgRx、以 `@Injectable` 加 signal 管理狀態的寫法。
- 區域狀態（local state）
- 可辨識聯集（discriminated union）：以共同欄位區分各狀態的聯集型別，用來表示載入中、成功、失敗。
- HTTP 資源（httpResource）：以 signal 驅動的宣告式 HTTP 載入 API。
- 依賴注入（dependency injection，DI）

## SignalStore 什麼時候值得

- 可重用功能（signalStoreFeature）：把一段狀態、派生與方法打包成可組合積木的函式。
- 受保護狀態（protectedState）：SignalStore 預設禁止外部直接修改 state 的機制。
- 實體功能（withEntities）
- 提供範圍（provider scope）
- 根層提供（providedIn: 'root'）
- 上帝物件（god object／god store）：把不相干領域塞進同一個 store 的反模式。

## 經典 @ngrx/store 與 Effects：對照

- 時間旅行除錯（time-travel debugging）：用 DevTools 回放每一個 action 以還原狀態的除錯方式。
- 動作日誌（action log）
- 事件廣播（event broadcasting）
- 功能型副作用（functional effect）
- 單向資料流（unidirectional data flow）
- 橋接（bridge）：兩套狀態方案並存時的單向資料接線。

## 決策指南與遷移路徑

- 遷移（migration）
- 委派層（facade／delegation layer）
- 固定成本（fixed cost）：學習與樣板成本不隨功能變小而消失。
- 攤平（amortization）：複雜度升高後固定成本相對變小。

## 場景演練與成本對照

- 樂觀更新（optimistic update）：先改本地狀態再等伺服器確認，失敗時回滾。
- 可觀測性（observability）：除錯時能否重建狀態變化序列的能力。
- 擁有權（ownership）：哪一個模組或團隊對某一份狀態負責。
- 固定成本與攤平（fixed cost／amortization）：學習與樣板成本如何被複雜度抵銷。
- 查詢參數（query params）：用路由記住篩選條件的做法。
- 大理石測試（marble testing）：用時間軸符號測試 Observable 行為的手法。

## 快速問答與複盤

- 架構決策紀錄（ADR，Architecture Decision Record）
- 複盤（retrospective）
- 約束強度（constraint strength）：社會性／型別性／架構性約束的相對硬度
- 快樂路徑（happy path）：未發生錯誤的主流程
- 錯誤路徑（error path）：失敗、重試與回滾的流程

