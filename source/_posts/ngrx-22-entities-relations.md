---
title: 'NgRx 22.0.1 實體與關聯：訂單與品項正規化'
categories:
  - 前端
  - Angular
tag:
  - NgRx
  - Angular
  - RxJS
date: 2027-03-25 12:00:00
updated: 2027-03-25 12:00:00
---

![](assets/images/banner/angular.png)

後端回傳的訂單是一棵樹：訂單底下掛品項。把這棵樹原封不動塞進 `withEntities`，載入沒問題，但客服只是把某個品項的數量從 2 改成 3，更新程式就得一路展開、複製、重組。這篇把訂單（Order）與品項（OrderItem）拆成兩個集合，用外鍵串起來，再用 `computed` 組出畫面要的檢視。閱讀順序：巢狀更新的痛 → 正規化與 `normalizeOrders` → 具名集合與 `entityConfig` → 扁平之後的更新與連帶刪除 → `computed` 檢視與重算 → 反正規化送回伺服器 → 測試 → 怎麼選 → 官方文件 → 名詞。

<!-- more -->

本篇鎖定 `@ngrx/signals` 22.0.1、Angular 22.2.7、RxJS 7.8.2，是 NgRx SignalStore 系列的第四篇。`withEntities` 的基本更新函式、`rxMethod` 的展平運算子與 `tapResponse` 的用法，上一篇 {% post_link ngrx-22-rxmethod-entities NgRx 22.0.1 非同步：rxMethod、withEntities 入門 %} 已經講過，這裡直接使用。Store 基礎形狀見 {% post_link ngrx-22-signal-store-basics Store 基礎 %}；選型邊界見 {% post_link ngrx-22-boundaries 邊界與選型 %}。讀本篇前請先能寫出上一篇的 `OrdersStore`（含 `switchMap` 載入與樂觀取消）；本篇把它的巢狀 `items` 拆掉，而不是重講非同步管線。

{% note info %}
**範例怎麼讀**
有檔名的區塊可存成同名檔，假設 standalone 元件、`strict` 設定；需安裝 `@ngrx/signals@22.0.1` 與 `@ngrx/operators`。具名集合、`entityConfig`、各更新函式的第二個設定參數，對齊 ngrx.io 的 Entity Management。金額與引用相等的斷言依正規化語意手算；測試推進 effect 的 API（例如 `TestBed.tick()`）依你專案的測試設定為準。模板的雙花括號只出現在程式碼圍欄內。
{% endnote %}

{% note info %}
**跟上一篇的資料形狀差異**
上一篇的 `Order` 仍帶巢狀 `items`。本篇從 API 邊界開始拆：DTO 保持巢狀（對齊後端），store 內部只有扁平的 `Order` 與帶 `orderId` 的 `OrderItem`。不要把兩篇的 `order-model.ts` 混在同一個檔案裡用。
{% endnote %}

{% note primary %}
**本篇會反覆驗證的三件事**
一、改品項之後，訂單物件的引用不變。二、刪訂單時，品項不會變成孤兒。三、總額永遠由品項算出，不存在第二份會過期的數字。後面每一章的 Demo 與測試都繞著這三件事轉。
{% endnote %}

# 巢狀訂單更新的問題

直接把後端的巢狀訂單放進 `withEntities`，在改單一品項時會多痛，以及這份痛是從哪裡來的；先用 OrderDesk 客服日常四種操作對照。

## 後端回傳的巢狀 JSON

OrderDesk 的 `GET /api/orders` 回傳每張訂單附帶完整品項：

```json api-orders.json
[
  {
    "id": "O-1043",
    "customer": "林小美",
    "status": "placed",
    "placedAt": "2027-03-20T09:12:00+08:00",
    "items": [
      { "lineId": "L-1", "sku": "KB-01", "name": "機械鍵盤", "price": 2490, "qty": 1 },
      { "lineId": "L-2", "sku": "PAD-01", "name": "滑鼠墊", "price": 350, "qty": 2 }
    ]
  },
  {
    "id": "O-1044",
    "customer": "陳大文",
    "status": "draft",
    "placedAt": "2027-03-20T10:40:00+08:00",
    "items": [
      { "lineId": "L-3", "sku": "KB-01", "name": "機械鍵盤", "price": 2490, "qty": 2 }
    ]
  }
]
```

客服的日常操作有四種：改某個品項的數量、移除某個品項、放棄草稿單（連同品項）、在頁首看所有已下單的總金額。四種操作的共同點是：**目標是品項，不是訂單**。開場就記住這個落差——後端給你的是「訂單樹」，畫面上手的是「品項列」。

## 巢狀更新的寫法與代價

最直接的做法是 `withEntities<Order>()`，`Order` 保留 `items` 陣列。改數量時，更新的是整張訂單：

```ts orders.store.nested.ts
import { patchState, signalStore, withMethods } from '@ngrx/signals';
import { updateEntity, withEntities } from '@ngrx/signals/entities';
import type { Order } from './order-model.nested';

export const NestedStore = signalStore(
  { providedIn: 'root' },
  withEntities<Order>(),
  withMethods((store) => ({
  // 勉強可用：要知道 orderId，還要把品項陣列展開再重組
  changeQty: (orderId: string, lineId: string, qty: number) =>
  patchState(
  store,
  updateEntity({
    id: orderId,
    changes: (order) => ({
      items: order.items.map((item) =>
      item.lineId === lineId ? { ...item, qty } : item,
      ),
    }),
  }),
  ),

  removeItem: (orderId: string, lineId: string) =>
  patchState(
  store,
  updateEntity({
    id: orderId,
    changes: (order) => ({
      items: order.items.filter((item) => item.lineId !== lineId),
    }),
  }),
  ),
})),
);
```

一層巢狀還撐得住，但痛點已經出現，而且會隨需求長大：

- **要先知道訂單 id。** 畫面上的品項列只有 `lineId`，每個呼叫都得把 `orderId` 一路傳下去；反過來「給我 `L-2` 這個品項」要掃過所有訂單的所有品項才找得到。
- **一個欄位的改動，換掉整張訂單。** 改的是 `qty`，被換掉的卻是 `Order` 物件與整個 `items` 陣列；所有讀取這張訂單的 `computed` 與模板都會重新算。陣列裡其他品項的物件引用有保留（`map` 回傳原物件），所以不是「全部重建」，但每一個更新函式都要記得維持這個性質。
- **加一層就爆炸。** 品項若再有子資料（加購選項），更新要複製三層。
- **跨訂單查詢要全表掃描。** 「哪些訂單含 `KB-01`」只能 `entities().filter(o => o.items.some(i => i.sku === 'KB-01'))`。
- **衍生值容易過期。** 有人為了列表快，把 `total` 存進 `Order`；改數量時沒順手更新 `total`，畫面上明細與總額就對不起來。這是「衍生值放在 state 裡」的通病，和巢狀無關，但巢狀讓更新更長，更容易漏。

把「加購選項」（延長保固、禮盒包裝）加進品項之後，改一個選項的數量長這樣：

```ts addon-nested.wrong.ts
// 錯：三層巢狀。改一個加購選項的數量，要複製三層
changes: (order) => ({
  items: order.items.map((item) =>
  item.lineId !== lineId
  ? item
  : {
    ...item,
    addons: item.addons.map((a) => (a.code !== code ? a : { ...a, qty })),
  },
  ),
}),
```

漏掉任何一層的展開，輕則欄位消失，重則直接修改（mutation）了原物件而沒換引用，`signal` 的相等判斷認為沒變，畫面不更新。這類 bug 不報錯，也最難用型別擋住。

## 錯／勉強／正確：同一改數量需求

```ts change-qty.compare.ts
// 錯：直接改巢狀物件（mutation）
const order = store.entityMap()[orderId];
const item = order.items.find((i) => i.lineId === lineId);
if (item) (item as { qty: number }).qty = qty; // 畫面可能不更新

// 勉強：不可變更新，但每次都要 orderId + 整陣列 map
patchState(
store,
updateEntity({
  id: orderId,
  changes: (o) => ({
    items: o.items.map((i) => (i.lineId === lineId ? { ...i, qty } : i)),
  }),
}),
);

// 對（本篇目標）：品項是獨立實體，只帶 lineId
patchState(store, updateEntity({ id: lineId, changes: { qty } }, itemConfig));
```

這些痛的根源只有一個：**同一份資料有兩條存取路徑（透過訂單、直接定位品項），而巢狀只提供其中一條**。正規化就是把第二條路補上。

{% mermaid graph TB %}
N["巢狀 Order<br/>items[] 掛在訂單上"] --> P1["改 qty<br/>必須知道 orderId"]
N --> P2["換掉整張 Order<br/>引用"]
N --> P3["加購選項<br/>再多一層 map"]
R["正規化<br/>Order + OrderItem"] --> Q1["改 qty<br/>只要 lineId"]
R --> Q2["只換一個<br/>OrderItem 引用"]
R --> Q3["新實體＝新集合<br/>不是新一層 map"]
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class P1,P2,P3 bad
class Q1,Q2,Q3 good
{% endmermaid %}

## 用開場 JSON 走一次「改數量」的實際成本

對 `O-1043` 的滑鼠墊 `L-2` 從 qty 2 改成 3，巢狀版實際發生的事：

1. 從 `entityMap` 取出整張 `O-1043`。
2. `map` 整個 `items` 陣列，複製 `L-2`，留下 `L-1` 原引用。
3. 產生新的 `Order` 物件寫回 `entityMap`；`ids` 不變。
4. 所有依賴 `entities()` 或該訂單的 `computed`（含列表總額、詳情）失效重算。
5. 若你還把 `total` 快取在訂單上，還要記得改 total——開場 JSON 的正確總額應從 3190 變 3540，漏改就會顯示 3190。

正規化版只做第 2 步的「單筆品項替換」：`itemEntityMap['L-2']` 換新物件，`orderEntityMap['O-1043']` 引用不變。列表若用 `track order.id` 且列元件只讀訂單欄位，訂單列本身可以不重跑內容比對；總額列仍會因 `orderViews` 重算而更新——這是你要的。

## 為什麼「先拆後端」不是本篇的前提

有人會說：後端改成兩個 endpoint（`/orders`、`/order-items`）就不需要前端正規化。那是另一條產品線。OrderDesk 的後端已經以訂單聚合根回傳巢狀 JSON，前端正規化是在**不改後端契約**的前提下，讓客戶端狀態可維護。兩邊正規化可以並存，但本篇只處理前端 store 這一側；反正規化章會說明出站時怎麼組回後端要的形狀。

# 正規化：訂單與品項拆成兩個集合

怎麼把巢狀的 JSON 拆成兩張「表」，外鍵放哪一邊，以及邊界上的純函式怎麼寫、怎麼測。

## 像資料表一樣拆開

正規化（normalization）是資料庫的老觀念：每一種實體各自一張表，用 id 互相指向。OrderDesk 拆成兩個集合：

{% mermaid graph LR %}
A["orders 集合<br/>id、customer、status、placedAt"]
B["items 集合<br/>lineId、orderId、sku、qty、price"]
B -- "orderId 外鍵<br/>指向" --> A
classDef parent fill:#cfe2ff,stroke:#084298,color:#084298
classDef child fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class A parent
class B child
{% endmermaid %}

`Order` 不再有 `items`；`OrderItem` 多一個 `orderId`。兩條存取路徑都變成 O(1)：依訂單 id 查訂單，依 `lineId` 查品項；要「某訂單的所有品項」，由 `computed` 推導。

```ts order-model.ts
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';
export type StatusFilter = OrderStatus | 'all';

// 後端回傳的樣子（巢狀），只存在於 API 邊界
export interface OrderItemDto {
  readonly lineId: string;
  readonly sku: string;
  readonly name: string;
  readonly price: number;
  readonly qty: number;
}
export interface OrderDto {
  readonly id: string;
  readonly customer: string;
  readonly status: OrderStatus;
  readonly placedAt: string;
  readonly items: readonly OrderItemDto[];
}

// store 內部的樣子（正規化）
export interface Order {
  readonly id: string;
  readonly customer: string;
  readonly status: OrderStatus;
  readonly placedAt: string;
}
export interface OrderItem extends OrderItemDto {
  readonly orderId: string; // 外鍵
}

// 畫面要的組合檢視：不存進 state，由 computed 算出
export interface OrderView {
  readonly order: Order;
  readonly items: readonly OrderItem[];
  readonly itemCount: number;
  readonly total: number;
}
```

## 外鍵放子方還是父方

有兩種放法：子方持有 `orderId`（本篇的選擇），或父方持有 `itemIds: string[]`。

- 子方持有 `orderId`：新增、刪除、改品項只動品項集合，訂單物件不變；「某訂單的品項」要用 `computed` 分組算出。適合品項會獨立變動的情境（OrderDesk 就是）。
- 父方持有 `itemIds`：查某訂單的品項是直接查表；但每次加減品項都要同時改訂單的 `itemIds`，兩個集合要同步寫，漏掉一邊就不一致。適合品項順序由訂單決定、而且很少變動的情境（例如固定的購物清單範本）。

選子方持有，是因為「改數量」「移除」這兩個最常見的操作，只要碰一個集合；需要保證順序時，品項 DTO 帶 `position` 欄位，在 `computed` 裡排序。

不要同時放兩邊（訂單有 `itemIds`、品項又有 `orderId`），除非你有自動維護的單一寫入路徑；雙寫是不一致的溫床。OrderDesk 客服一天改數量的次數遠高於「調整品項順序」，所以付「查某單品項要掃描／分組」的成本，換「寫入只碰一個集合」的收益，帳是划算的。若你的產品是「固定套餐、品項幾乎不改、只調順序」，把帳反過來算，選父方 `itemIds` 會比較乾淨。

用一句話記：外鍵跟著「比較常變動的那一側」走——在本篇就是跟著品項走。

## normalizeOrders：邊界上的純函式

拆分只做一次，放在 API 邊界，寫成沒有框架依賴的純函式，方便單獨測試：

```ts normalize-orders.ts
import type { Order, OrderDto, OrderItem, OrderItemDto } from './order-model';

export const toItem = (orderId: string, dto: OrderItemDto): OrderItem => ({
  ...dto,
  orderId,
});

export const normalizeOrders = (
dtos: readonly OrderDto[],
): { orders: Order[]; items: OrderItem[] } => ({
  orders: dtos.map(({ items: _items, ...order }) => order),
  items: dtos.flatMap((dto) => dto.items.map((item) => toItem(dto.id, item))),
});
```

用上面的 JSON 當輸入，輸出是 2 張訂單與 3 個品項，每個品項的 `orderId` 指回所屬訂單。測試只需要斷言這三件事：

```ts normalize-orders.spec.ts
import { normalizeOrders } from './normalize-orders';
import { dtos } from './fixtures';

describe('normalizeOrders', () => {
  it('把巢狀拆成兩個扁平陣列', () => {
    const { orders, items } = normalizeOrders(dtos);
    expect(orders).toHaveLength(2);
    expect(items).toHaveLength(3);
    expect('items' in orders[0]).toBe(false);
  });

  it('每個品項的外鍵指回所屬訂單', () => {
    const { items } = normalizeOrders(dtos);
    expect(items.filter((i) => i.orderId === 'O-1043').map((i) => i.lineId)).toEqual([
      'L-1',
      'L-2',
    ]);
  });

  it('空品項的訂單仍保留', () => {
    const { orders, items } = normalizeOrders([
      {
        id: 'O-EMPTY',
        customer: '測試',
        status: 'draft',
        placedAt: '2027-03-20T00:00:00+08:00',
        items: [],
      },
    ]);
    expect(orders).toHaveLength(1);
    expect(items).toHaveLength(0);
  });
});
```

## 為什麼不在 store 方法裡隨手拆

有人會在 `tapResponse.next` 裡寫一長串 `map`／`flatMap` 直接 `setAllEntities`。能跑，但有三個壞處：無法單獨測轉換、無法在非 Angular 環境重用（例如 Node 腳本重放 API 日誌）、下一個寫入方法（單筆訂單詳情載入）會再複製一份拆分邏輯。邊界純函式是「同一種 JSON 只學一次怎麼拆」。

同一個道理也適用於「單筆詳情 API」。若 `GET /api/orders/O-1043` 回一張巢狀訂單，仍然走 `normalizeOrders([dto])`，再 `setEntity`／`setEntities` 合併進現有集合，而不是另寫一套只拆一張單的函式。輸入永遠是 `OrderDto[]`（長度可以是 1），輸出永遠是兩個扁平陣列——測試案例可以共用 fixtures，只是切片不同。

{% note info %}
**DTO 與領域實體的命名**
`OrderDto`／`OrderItemDto` 只描述線路上的形狀；`Order`／`OrderItem` 描述 store 真相。不要叫 `Order` 與 `OrderNormalized`——哪個才是預設真相會變糊。邊界用 DTO，內部用實體。
{% endnote %}

# 具名集合與 entityConfig

一個 store 怎麼同時持有兩個集合；`entityConfig` 解決什麼；官方為何提醒「一種實體一個 store」、OrderDesk 為何仍合併。

## entityConfig 把重複設定收起來

具名集合（named collection）讓同一個 store 可以呼叫兩次 `withEntities`，每次用不同的前綴。`entityConfig` 把實體型別、集合名稱與 `selectId` 收進一個常數，之後每個更新函式都傳這個常數：

```ts orders.config.ts
import { type } from '@ngrx/signals';
import { entityConfig } from '@ngrx/signals/entities';
import type { Order, OrderItem } from './order-model';

export const orderConfig = entityConfig({
  entity: type<Order>(),
  collection: 'order',
});

export const itemConfig = entityConfig({
  entity: type<OrderItem>(),
  collection: 'item',
  selectId: (item) => item.lineId, // 品項的主鍵叫 lineId，不是 id
});
```

兩個 `withEntities` 會產生這些成員：`orderIds`、`orderEntityMap`、`orderEntities`，以及 `itemIds`、`itemEntityMap`、`itemEntities`。官方文件明訂：具名集合下的所有更新函式都要帶集合名稱，所以後面每個 `patchState` 都傳 `orderConfig` 或 `itemConfig`，不手寫字串。

```ts named-members.ts
// 讀取時的命名規則
store.orderEntities(); // Order[]
store.orderEntityMap(); // Record<string, Order>
store.orderIds(); // string[]
store.itemEntities(); // OrderItem[]
store.itemEntityMap()['L-2']; // OrderItem | undefined
```

預設（不具名）集合的成員叫 `entities`／`entityMap`／`ids`。一但同一個 store 有兩個集合，就必須具名，否則欄位名衝突。

## 為什麼品項一定要 selectId

`OrderItem` 的主鍵是 `lineId`，不是 `id`。若忘記 `selectId`：

- `addEntity`／`setAllEntities` 會去讀 `entity.id`，得到 `undefined`，集合行為錯亂或執行期怪異。
- `updateEntity({ id: 'L-2', ... })` 的 `id` 參數其實是「主鍵值」；有 `selectId` 時它對應 `lineId`，沒有時它對應 `id` 欄位。

`removeEntity('L-2', itemConfig)` 吃的是主鍵值本身，不需要再跑 `selectId`，但仍要傳 `itemConfig` 才知道刪的是哪個集合。

## 一種實體一個 store？OrderDesk 的例外

{% note warning %}
**官方建議一種實體一個 store**
NgRx 官方文件對具名集合的提醒是：多數情況下，每種實體各用專屬 store 比較好。本篇把訂單與品項放在同一個 store，理由是「放棄草稿單」「下單」這類操作一次要寫兩個集合，而且畫面要的檢視（訂單加品項）需要同時讀兩個集合。如果你的兩種實體沒有這種一起寫的操作，就拆成兩個 store，再用第三個 store 或 `computed` 組合。
{% endnote %}

判斷清單：

- 同一個使用者手勢會改兩個集合 → 傾向同一個 store，一次 `patchState`。
- 兩個集合的生命週期不同（品項快取跨頁、訂單只在詳情頁）→ 拆 store。
- 只有讀關聯、沒有一起寫 → 可以拆，用 `computed` 或門面 service 組合。
- 為了「看起來正規」把從不一起寫的實體硬塞同一 store → 增加具名雜訊，沒有好處。

## 錯：手寫 collection 字串

```ts named.wrong.ts
// 錯：字串打錯不會在編譯期被抓到（視型別版本而定），執行期寫進錯的前綴
patchState(store, updateEntity({ id: 'L-2', changes: { qty: 3 } }, { collection: 'items' }));
// 對：永遠傳 itemConfig
patchState(store, updateEntity({ id: 'L-2', changes: { qty: 3 } }, itemConfig));
```

`entityConfig` 的價值不只是少打字，而是把「集合名稱 + selectId + 實體型別」變成單一真相。重構集合前綴時只改一處。

## 私有前綴與對外暴露

有些專案把 collection 設成 `_order`／`_item`，再以 `withProps` 或 `withComputed` 露出只讀的 `orders`／`items` 別名，避免元件直接依賴具名前綴。OrderDesk 本篇為了教學可讀性，直接用 `order`／`item` 前綴並讓元件讀 `orderEntities`／`itemEntities`。若你的 store 是跨團隊共享的函式庫，再考慮私有前綴。

# 扁平之後的更新與連帶刪除

品項變成獨立的集合後，改、刪、連帶刪除各剩幾行，以及怎麼讓多個集合一次更新完才被讀到；並接上 `rxMethod` 與伺服器同步。

## 改數量、移除、新增

同樣的需求，對照巢狀版：

```ts item-updaters.ts
import { patchState } from '@ngrx/signals';
import { addEntity, removeEntity, updateEntity } from '@ngrx/signals/entities';
import { itemConfig } from './orders.config';

declare const store: /* OrderDeskStore */ never;

// 改數量：只要 lineId，不用知道 orderId，訂單物件不變
patchState(store, updateEntity({ id: 'L-2', changes: { qty: 3 } }, itemConfig));

// 移除品項
patchState(store, removeEntity('L-2', itemConfig));

// 新增品項：外鍵要自己帶
patchState(
store,
addEntity(
{
  lineId: 'L-9',
  orderId: 'O-1043',
  sku: 'CAB-02',
  name: '傳輸線',
  price: 120,
  qty: 1,
},
itemConfig,
),
);
```

三行取代巢狀版的 `map` 與 `filter`，並且有三個性質：

- 被更新的只有那一個品項物件的引用換掉，其他品項、所有訂單物件的引用不變。
- 加一層新實體（加購選項）時，是再多一個集合，不是再多一層展開。
- `remove*` 會自動找主鍵，不需要在呼叫端再寫 `selectId`；`add*`、`set*`、`update*` 則透過 `itemConfig` 帶入。

## 連帶刪除與原子更新

正規化的代價在這裡：資料庫的「外鍵連帶刪除」不會自動發生，要自己寫。放棄一張草稿單時，訂單與它的品項都要移除，而且要在**同一次狀態更新**裡完成，否則讀取方可能看到「訂單沒了、品項還在」的孤兒資料。

```ts discard-draft.ts
import { removeEntities, removeEntity } from '@ngrx/signals/entities';
import { orderConfig, itemConfig } from './orders.config';

// 錯：兩次 patchState，中間有一個瞬間品項沒有訂單
patchState(store, removeEntity(id, orderConfig));
patchState(store, removeEntities(({ orderId }) => orderId === id, itemConfig));

// 對：同一次 patchState 帶多個更新器，合成一次狀態更新
patchState(
store,
removeEntity(id, orderConfig),
removeEntities(({ orderId }) => orderId === id, itemConfig),
);
```

`patchState` 接受多個更新器，依序套用後只通知一次，所以 `computed` 與模板不會讀到中間狀態。「訂單集合與品項集合同時更新」是把兩種實體放同一個 store 最實在的好處。

若拆成兩個 store，就要自己保證順序與通知時機（例如先寫完兩個再觸發一個「版本號」signal），複雜度明顯上升。

## 與伺服器同步的 API 與 Store

```ts order-api.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import type { Observable } from 'rxjs';
import type { OrderDto, OrderItemDto, StatusFilter } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderApi {
  readonly #http = inject(HttpClient);

  list = (status: StatusFilter): Observable<OrderDto[]> =>
    this.#http.get<OrderDto[]>('/api/orders', {
      params: status === 'all' ? {} : { status },
    });

  updateQty = (orderId: string, lineId: string, qty: number): Observable<OrderItemDto> =>
    this.#http.patch<OrderItemDto>(`/api/orders/${orderId}/items/${lineId}`, { qty });

  discard = (orderId: string): Observable<void> =>
    this.#http.delete<void>(`/api/orders/${orderId}`);
}
```

```ts order-desk.store.ts
import { HttpErrorResponse } from '@angular/common/http';
import { computed, inject } from '@angular/core';
import { patchState, signalStore, withComputed, withHooks, withMethods, withState } from '@ngrx/signals';
import {
  removeEntities,
  removeEntity,
  setAllEntities,
  setEntity,
  updateEntity,
  withEntities,
} from '@ngrx/signals/entities';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { tapResponse } from '@ngrx/operators';
import { EMPTY, concatMap, pipe, switchMap, tap } from 'rxjs';
import { OrderApi } from './order-api';
import { itemConfig, orderConfig } from './orders.config';
import { normalizeOrders, toItem } from './normalize-orders';
import type { OrderItem, OrderView, StatusFilter } from './order-model';

interface DeskState {
  status: StatusFilter;
  isLoading: boolean;
  error: string | null;
}

export const OrderDeskStore = signalStore(
  { providedIn: 'root' },
  withState<DeskState>({ status: 'all', isLoading: false, error: null }),
  withEntities(orderConfig),
  withEntities(itemConfig),
  withComputed(({ itemEntities }) => ({
    itemsByOrderId: computed(() => {
      const groups = new Map<string, OrderItem[]>();
      for (const item of itemEntities()) {
        const list = groups.get(item.orderId);
        list ? list.push(item) : groups.set(item.orderId, [item]);
      }
      return groups;
    }),
  })),
  withComputed(({ orderEntities, itemsByOrderId }) => ({
    orderViews: computed<OrderView[]>(() =>
      orderEntities().map((order) => {
        const items = itemsByOrderId().get(order.id) ?? [];
        return {
          order,
          items,
          itemCount: items.reduce((n, i) => n + i.qty, 0),
          total: items.reduce((sum, i) => sum + i.price * i.qty, 0),
        };
      }),
    ),
  })),
  withComputed(({ orderViews }) => ({
    placedRevenue: computed(() =>
      orderViews()
        .filter((v) => v.order.status === 'placed')
        .reduce((s, v) => s + v.total, 0),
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
              next: (dtos) => {
                const { orders, items } = normalizeOrders(dtos);
                patchState(
                  store,
                  setAllEntities(orders, orderConfig),
                  setAllEntities(items, itemConfig),
                  { isLoading: false },
                );
              },
              error: (e: HttpErrorResponse) =>
                patchState(store, { isLoading: false, error: e.message }),
            }),
          ),
        ),
      ),
    ),

    changeQty: rxMethod<{ lineId: string; qty: number }>(
      pipe(
        concatMap(({ lineId, qty }) => {
          const previous = store.itemEntityMap()[lineId];
          if (!previous) return EMPTY;
          patchState(store, updateEntity({ id: lineId, changes: { qty } }, itemConfig));
          return api.updateQty(previous.orderId, lineId, qty).pipe(
            tapResponse({
              next: (dto) =>
                patchState(store, setEntity(toItem(previous.orderId, dto), itemConfig)),
              error: (e: HttpErrorResponse) =>
                patchState(
                  store,
                  updateEntity({ id: lineId, changes: { qty: previous.qty } }, itemConfig),
                  { error: e.message },
                ),
            }),
          );
        }),
      ),
    ),

    discardDraft: rxMethod<string>(
      pipe(
        concatMap((id) =>
          api.discard(id).pipe(
            tapResponse({
              next: () =>
                patchState(
                  store,
                  removeEntity(id, orderConfig),
                  removeEntities(({ orderId }) => orderId === id, itemConfig),
                ),
              error: (e: HttpErrorResponse) => patchState(store, { error: e.message }),
            }),
          ),
        ),
      ),
    ),
  })),
  withHooks({ onInit: (store) => store.loadOrders(store.status) }),
);

```

幾個值得注意的地方：

- `withComputed` 寫了三次，是因為後一層要讀前一層的結果；同一個 `withComputed` 的物件內，各項不能互相取用。
- `changeQty` 先讀 `previous` 再改，是為了失敗時還原；找不到品項時回傳 `EMPTY`，因為 `updateEntity` 找不到 id 是靜默無事，打錯 `lineId` 會讓使用者以為改成功。
- `discardDraft` 等伺服器回應成功才改，因為刪除草稿不適合樂觀；成功後兩個集合在同一次 `patchState` 內移除。
- `onInit` 把 `status` signal 交給 `loadOrders`，沿用上一篇的做法。
- 載入時兩個 `setAllEntities` 與旗標同一次 `patchState`，避免「訂單到了、品項還沒到」的半套畫面。

## 孤兒與懸空參照

正規化之後要自己守的不變條件：

- 每個 `OrderItem.orderId` 都必須能在 `orderEntityMap` 找到訂單（載入與連帶刪除時保證）。
- 刪訂單必刪其品項；刪品項不必刪訂單。
- 不要留下 `orderId` 指向已刪訂單的品項——`orderViews` 會默默少算，報表金額對不上卻不報錯。

可在開發模式加一個斷言用的 `computed` 或測試，掃描 `itemEntities` 找懸空外鍵；不要在每次 `patchState` 都全表掃描，那會把正規化的好處吃掉。

## 下單：一次寫兩個集合

上一篇下單用 `prependEntity(order)` 且訂單帶巢狀 `items`。正規化後，`place` 的 `next` 必須同時寫入訂單與品項：

```ts place-normalized.ts
placeOrder: rxMethod<CreateOrderRequest>(
pipe(
exhaustMap((request) =>
api.place(request).pipe(
  tapResponse({
  next: (dto) => {
    const { orders, items } = normalizeOrders([dto]);
    patchState(
    store,
    // 新單排最前：對具名集合用 addEntity 再視需要調整順序，
    // 或 setAllEntities([orders[0], ...store.orderEntities()], orderConfig)
    setAllEntities([orders[0], ...store.orderEntities()], orderConfig),
    setAllEntities([...items, ...store.itemEntities()], itemConfig),
    { lastPlacedId: orders[0].id },
    );
  },
  error: (e: HttpErrorResponse) => patchState(store, { error: e.message }),
}),
),
),
),
),
```

解析：

- 仍用 `exhaustMap`：下單不取消、不重入。
- 仍悲觀：成功才寫入兩個集合。
- `normalizeOrders([dto])` 複用同一純函式，不要在 `next` 手拆。
- 順序：`setAllEntities` 整表重排是示意；資料量大時改 `addEntity`／`prepend` 類 API（依當版 entities 文件）只動新單，避免每次下單複製整表。

{% note danger %}
**只寫訂單、忘了品項**
若 `next` 只 `setAllEntities(orders)`，詳情頁的 `items()` 是空的，總額變成 0，客服會以為下單丟了品項。這是雙集合最常見的漏寫；測試應斷言「新單 id 存在且至少一筆 `orderId` 相符的品項」。
{% endnote %}

# 用 computed 組出檢視與重算範圍

畫面要的「一張訂單加它的品項加總額」不存在 state，怎麼從兩個集合組出來，並且知道什麼動作會讓哪一層重算。

## 從集合到畫面的鏈

state 只存「最小事實」：訂單、品項、篩選條件。所有畫面用的組合都是 `computed`：

{% mermaid graph LR %}
A["orderEntities<br/>state 衍生"] --> C["orderViews<br/>訂單加品項加總額"]
B["itemEntities<br/>state 衍生"] --> D["itemsByOrderId<br/>依外鍵分組"]
D --> C
C --> E["placedRevenue<br/>儀表板數字"]
C --> F["列表模板<br/>訂單詳情"]
classDef state fill:#cfe2ff,stroke:#084298,color:#084298
classDef view fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class A,B state
class C,D,E,F view
{% endmermaid %}

`computed` 是惰性、有快取的：沒有人讀就不算；讀取時，上游沒變就直接回傳上次的結果。上游 `itemEntities` 一變，`itemsByOrderId`、`orderViews`、`placedRevenue` 才會在下次被讀時重算。

把這層關係講成客服可理解的因果：你在詳情按 +1，不是「畫面自己加」，而是品項集合換了一個物件 → 分組索引重算 → 訂單檢視重算 → 模板讀到新的 `total`。中間沒有「通知列表重畫」的手動呼叫，也沒有「記得改訂單上的總額欄位」。若總額沒變，問題一定落在「品項有沒有真的被 `updateEntity` 換掉」或「模板是不是還讀舊的巢狀欄位」，而不是「忘了呼叫 render」。

## 存衍生值與用 computed 的對照

```ts total.wrong.ts
// 錯：total 存進 state。改數量時要記得同步，漏一處就過期
interface OrderWithTotal {
  id: string;
  total: number;
}
patchState(store, updateEntity({ id: lineId, changes: { qty } }, itemConfig));
// 忘了同步訂單上的 total
```

```html order-row.wrong.html
<!-- 勉強：模板呼叫函式，每次變更偵測都重新算一次 -->
<p>{{ calcTotal(order.id) }}</p>
```

```html order-row.right.html
<!-- 對：total 在 orderViews 裡，由品項算出；改了 qty 它自然跟著變 -->
@for (v of store.orderViews(); track v.order.id) {
  <p>{{ v.order.customer }}：{{ v.itemCount }}件，共{{ v.total }}元</p>
}
```

差別在於**誰是真相**。存進 state 的 `total` 與品項的 `qty` 是兩份真相，要靠程式碼維持一致；`computed` 只有一份真相（品項），總額是它的函數，不可能不一致。

## 重算範圍與規模

這份寫法的重算成本要說清楚，不能只說「有快取」：

- 任一品項改變，`itemsByOrderId` 會整個重建，**每張訂單的品項陣列都會是新引用**；接著 `orderViews` 也整個重算，每個 `OrderView` 物件都是新的。
- 影響範圍：`@for` 有 `track v.order.id` 時，DOM 節點不會重建，但每一列的內容都會重新比對；OrderDesk 一頁 50 張訂單、每張十個品項以內，這個成本可以忽略。
- 資料量放大（上千張訂單同時在記憶體）時，才需要處理。方向有兩種：詳情畫面只讀單張，自己寫 `computed(() => store.itemsByOrderId().get(id()) ?? [])`，並用自訂的 `equal` 做淺比較（品項物件引用相同就視為沒變）；或把分組的結果拆成每張訂單各一個 `computed`。這些是效能問題出現後的優化，不要預先做。

詳情畫面的元件，只讀自己需要的：

```ts order-detail.component.ts
import { ChangeDetectionStrategy, Component, computed, inject, input } from '@angular/core';
import { OrderDeskStore } from './order-desk.store';

@Component({
  selector: 'app-order-detail',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (order(); as o) {
      <h2>{{ o.id }} {{ o.customer }}</h2>
      <ul>
        @for (item of items(); track item.lineId) {
          <li>
            {{ item.name }}×{{ item.qty }}
            <button type="button" (click)="store.changeQty({ lineId: item.lineId, qty: item.qty + 1 })">+1</button>
            <button
              type="button"
              [disabled]="item.qty <= 1"
              (click)="store.changeQty({ lineId: item.lineId, qty: item.qty - 1 })"
            >
              -1
            </button>
          </li>
        }
      </ul>
      <p>共{{ total() }}元</p>
      @if (o.status === 'draft') {
        <button type="button" (click)="store.discardDraft(o.id)">放棄草稿</button>
      }
    }
  `,
})
export class OrderDetail {
  protected readonly store = inject(OrderDeskStore);
  readonly id = input.required<string>();

  protected readonly order = computed(() => this.store.orderEntityMap()[this.id()]);
  protected readonly items = computed(() => this.store.itemsByOrderId().get(this.id()) ?? []);
  protected readonly total = computed(() =>
    this.items().reduce((s, i) => s + i.price * i.qty, 0),
  );
}
```

在 `O-1043` 按 `L-2` 的 +1：滑鼠墊從 × 2 變 × 3，總額從 3190 變 3540；Network 面板有一個 PATCH 請求，伺服器若回傳新價格，畫面以伺服器版本為準；請求失敗，數量退回 2 並出現錯誤訊息。`order()` 沒有重新計算出「新的訂單物件」，因為 `orderEntityMap` 裡的 `O-1043` 物件引用沒變——這是正規化相對於巢狀更新的可觀測差異。

## 列表列元件要不要拆

若列表每一列是獨立元件並接收 `OrderView` 作為 `input`，注意 `orderViews()` 整體重算會讓每一列收到新的 `OrderView` 物件引用。`OnPush` 仍會檢查 input 引用；若列元件內又用 `computed` 只依賴 `view.order.id` 與品項，可以減少內部工作，但 input 引用變了仍會跑變更偵測。一頁 50 列通常沒問題；若 profiling 顯示列表是熱點，再考慮讓列只接收 `orderId`，自己從 store 讀——那是優化，不是預設架構。

# 反正規化：送回伺服器與編輯草稿

store 內部扁平之後，整張訂單要送回伺服器（或給列印範本）時怎麼組回巢狀；以及草稿編輯過程要不要維持扁平。

## denormalizeOrder：對稱的純函式

```ts denormalize-orders.ts
import type { Order, OrderDto, OrderItem, OrderItemDto } from './order-model';

export const toItemDto = ({ orderId: _orderId, ...dto }: OrderItem): OrderItemDto => dto;

export const denormalizeOrder = (order: Order, items: readonly OrderItem[]): OrderDto => ({
  ...order,
  items: items.filter((i) => i.orderId === order.id).map(toItemDto),
});

export const denormalizeOrders = (
orders: readonly Order[],
items: readonly OrderItem[],
): OrderDto[] => orders.map((order) => denormalizeOrder(order, items));
```

放在與 `normalizeOrders` 同一模組，測試成對：

```ts roundtrip.spec.ts
it('正規化再反正規化保留業務欄位', () => {
  const { orders, items } = normalizeOrders(dtos);
  const back = denormalizeOrders(orders, items);
  expect(back.map((o) => o.id)).toEqual(dtos.map((o) => o.id));
  expect(back[0].items.map((i) => i.lineId)).toEqual(dtos[0].items.map((i) => i.lineId));
});
```

注意：反正規化不會保留你沒存進實體的欄位（例如伺服器的 `_etag`）。需要版本號就在 `Order` 上加欄位，不要指望 DTO 往返自動還原一切。

## 整單儲存的 rxMethod

```ts save-order.ts
saveOrder: rxMethod<string>(
pipe(
concatMap((orderId) => {
  const order = store.orderEntityMap()[orderId];
  if (!order) return EMPTY;
  const items = store.itemEntities().filter((i) => i.orderId === orderId);
  const dto = denormalizeOrder(order, items);
  return api.replace(orderId, dto).pipe(
    tapResponse({
    next: (saved) => {
      const { orders, items: nextItems } = normalizeOrders([saved]);
      patchState(
      store,
      setAllEntities(
      [
        ...store.orderEntities().filter((o) => o.id !== orderId),
        ...orders,
      ],
      orderConfig,
      ),
      // 更穩：先删該單品項再 set——或寫專用 updater
      setAllEntities(
      [
        ...store.itemEntities().filter((i) => i.orderId !== orderId),
        ...nextItems,
      ],
      itemConfig,
      ),
      );
    },
    error: (e: HttpErrorResponse) => patchState(store, { error: e.message }),
  }),
  );
}),
),
),
```

上面「過濾後再 `setAllEntities`」是示意；資料量大時應寫明確的「替換單一訂單及其品項」輔助函式，避免每次整表複製。重點是：**出站組巢狀、入站再拆扁平**，store 中間不出現半巢狀狀態。

## 草稿編輯要不要暫時巢狀

有人在編輯表單用巢狀 `FormArray`，送出前再拆。可以：表單是 UI 狀態，不必等於 store 真相。不要把「正在編輯的巢狀草稿」寫回 `withEntities` 的訂單實體，否則列表其他讀者會看到半成品。編輯中的資料放元件區域 signal 或專用 `DraftStore`，確認後再一次寫入正規化集合。

# 測試正規化 Store

怎麼斷言「改品項不換訂單引用」、連帶刪除、以及載入後的分組檢視。

```ts order-desk.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { OrderApi } from './order-api';
import { OrderDeskStore } from './order-desk.store';
import { dtos } from './fixtures';

describe('OrderDeskStore', () => {
  const setup = () => {
    TestBed.configureTestingModule({
      providers: [
        OrderDeskStore,
        {
          provide: OrderApi,
          useValue: {
            list: () => of(dtos),
            updateQty: (_o: string, lineId: string, qty: number) =>
            of({ lineId, sku: 'PAD-01', name: '滑鼠墊', price: 350, qty }),
            discard: () => of(undefined),
          },
        },
      ],
    });
    const store = TestBed.inject(OrderDeskStore);
    store.loadOrders('all');
    return store;
  };

  it('載入後拆成兩個集合', () => {
    const store = setup();
    expect(store.orderEntities()).toHaveLength(2);
    expect(store.itemEntities()).toHaveLength(3);
    expect(store.orderViews()[0].total).toBe(3190);
  });

  it('改品項數量：總額重算，訂單物件引用不變', () => {
    const store = setup();
    const before = store.orderEntityMap()['O-1043'];
    expect(store.orderViews()[0].total).toBe(3190);

    store.changeQty({ lineId: 'L-2', qty: 3 });

    expect(store.orderViews()[0].total).toBe(3540);
    expect(store.orderEntityMap()['O-1043']).toBe(before);
  });

  it('放棄草稿：訂單與品項一起消失', () => {
    const store = setup();
    store.discardDraft('O-1044');
    expect(store.orderEntityMap()['O-1044']).toBeUndefined();
    expect(store.itemEntities().some((i) => i.orderId === 'O-1044')).toBe(false);
  });

  it('找不到 lineId 時不假裝成功', () => {
    const store = setup();
    const before = store.itemEntities();
    store.changeQty({ lineId: 'L-MISSING', qty: 9 });
    expect(store.itemEntities()).toEqual(before);
  });
});
```

解析：

- `toBe(before)` 測的是引用相等，這是正規化相對於巢狀 `updateEntity` 整單替換的核心差異。
- `discardDraft` 要同時斷言兩個集合，只斷言訂單消失會漏掉孤兒品項。
- API 替身回的品項 DTO 沒有 `orderId`，store 用 `toItem(previous.orderId, dto)` 補上——測試也覆蓋了這條邊界轉換。

# 跨集合查詢與索引

正規化之後「含某 SKU 的訂單」怎麼查；要不要維護次要索引。

## 全表掃描在 OrderDesk 夠用

```ts orders-by-sku.ts
withComputed(({ orderEntities, itemEntities }) => ({
  ordersContainingSku: computed(() => {
    return (sku: string) => {
      const orderIds = new Set(
      itemEntities()
        .filter((i) => i.sku === sku)
        .map((i) => i.orderId),
      );
      return orderEntities().filter((o) => orderIds.has(o.id));
    };
  }),
})),
```

一頁資料量下，掃品項集合即可。不要為了「可能有一天會慢」先維護 `sku -> lineIds` 的次要索引：每次寫入都要更新索引，漏一次就錯，複雜度接近自己做資料庫。

## 什麼時候才加索引

- 品項數量到數千且同一查詢在互動路徑上反覆跑，profiling 顯示熱點。
- 查詢條件穩定（永遠依 `sku`、永遠依 `orderId`）。
- 有單一寫入路徑能保證索引與主集合一起更新（同一次 `patchState`）。

否則維持「主集合 + computed 掃描」。`itemsByOrderId` 已經是一種依外鍵的索引，它服務的是最熱路徑（列表與詳情），值得；依 SKU 的索引通常不值得。

# 從巢狀 Store 遷到雙集合

上一篇的 `OrdersStore`（巢狀 `items`）要怎麼一步步換成本篇的 `OrderDeskStore`，而不一次改爆所有元件。

## 遷移順序

不要同一天改模型、改 store、改所有模板。建議順序：

1. **先加 DTO 與純函式**：引入 `OrderDto`／`normalizeOrders`／`denormalizeOrder`，用單元測試鎖住往返。此時 store 仍是巢狀。
2. **新 store 並行**：新增 `OrderDeskStore`（雙集合），路由或功能旗標只讓新頁用它；舊列表暫時不動。
3. **改讀取面**：新詳情頁改讀 `orderEntityMap`／`itemsByOrderId`／`orderViews`。
4. **改寫入面**：`changeQty`、`discardDraft` 接到新 store；確認樂觀／悲觀策略與上一篇一致。
5. **刪舊 store**：沒有元件再注入巢狀版時，刪 `withEntities<Order>()` 那份與巢狀 `Order` 型別。

並行期間兩份 store 不要共用同一個 `OrderApi` 快取假設——要嘛只讓一邊載入，要嘛接受記憶體雙份。OrderDesk 用功能旗標切換整頁，避免半頁舊半頁新。

## 元件 diff 長什麼樣子

巢狀版模板常這樣寫：

```html nested-row.html
@for (o of store.entities(); track o.id) {
  <p>{{ o.customer }}｜{{ o.items.length }}項</p>
  @for (item of o.items; track item.lineId) {
    <span>{{ item.name }}×{{ item.qty }}</span>
  }
}
```

扁平版改讀檢視：

```html flat-row.html
@for (v of store.orderViews(); track v.order.id) {
  <p>{{ v.order.customer }}｜{{ v.itemCount }}件｜{{ v.total }}元</p>
  @for (item of v.items; track item.lineId) {
    <span>{{ item.name }}×{{ item.qty }}</span>
  }
}
```

按鈕從 `store.changeQty(orderId, lineId, qty)` 變成 `store.changeQty({ lineId, qty })`——外鍵已在品項上，呼叫端不再傳 `orderId`。這是遷移時模板搜尋取代的主要模式。

## fixtures 與假資料

把開場 JSON 放進 `fixtures.ts`，normalize 測試與 store 測試共用，避免兩處手寫不一致：

```ts fixtures.ts
import type { OrderDto } from './order-model';

export const dtos: readonly OrderDto[] = [
  {
    id: 'O-1043',
    customer: '林小美',
    status: 'placed',
    placedAt: '2027-03-20T09:12:00+08:00',
    items: [
      { lineId: 'L-1', sku: 'KB-01', name: '機械鍵盤', price: 2490, qty: 1 },
      { lineId: 'L-2', sku: 'PAD-01', name: '滑鼠墊', price: 350, qty: 2 },
    ],
  },
  {
    id: 'O-1044',
    customer: '陳大文',
    status: 'draft',
    placedAt: '2027-03-20T10:40:00+08:00',
    items: [
      { lineId: 'L-3', sku: 'KB-01', name: '機械鍵盤', price: 2490, qty: 2 },
    ],
  },
];

// 手算：O-1043 = 2490 + 350*2 = 3190；qty 3 時 = 2490 + 1050 = 3540
export const totals = { o1043: 3190, o1043AfterQty3: 3540 } as const;
```

金額斷言一律引用 `totals`，改價時只改 fixtures。

# 第三層實體：加購選項怎麼加

品項底下若再有加購選項，正規化要怎麼長，而不是退回三層 `map`。

## 再加一個集合，不是再加一層陣列

```ts addon-model.ts
export interface AddonDto {
  readonly code: string;
  readonly name: string;
  readonly price: number;
  readonly qty: number;
}

export interface OrderItemDto {
  readonly lineId: string;
  readonly sku: string;
  readonly name: string;
  readonly price: number;
  readonly qty: number;
  readonly addons?: readonly AddonDto[];
}

export interface Addon {
  readonly id: string; // 建議合成鍵：`${lineId}:${code}`
  readonly lineId: string; // 外鍵指向品項
  readonly code: string;
  readonly name: string;
  readonly price: number;
  readonly qty: number;
}
```

```ts addon.config.ts
export const addonConfig = entityConfig({
  entity: type<Addon>(),
  collection: 'addon',
  selectId: (a) => a.id,
});
```

`normalizeOrders` 再多一層 `flatMap` 產出 `addons`；改加購數量變成 `updateEntity({ id: 'L-2:WARRANTY', changes: { qty } }, addonConfig)`。連帶刪除訂單時，要刪品項與加購——仍是同一次 `patchState` 多個 `removeEntities`。

{% note warning %}
**合成主鍵要穩定**
若加購在後端沒有自己的 id，前端合成 `${lineId}:${code}` 必須與後端「同一品項同一 code 只有一筆」的約束一致。後端若允許重複 code，合成鍵會撞，改回後端給真正的 addonLineId。
{% endnote %}

## 什麼時候不要拆第三層

加購只在詳情只讀顯示、從不單獨改 qty：可以留在 `OrderItem` 上當巢狀快照欄位（`addons: AddonDto[]`），接受「改加購要整筆替換品項」。正規化的成本是集合數與連帶刪除規則；只讀快照不值得付。OrderDesk 客服若能在詳情改延長保固數量，才值得第三集合。

# 一致性守衛與開發期檢查

沒有資料庫約束時，如何在開發期抓住孤兒與懸空外鍵，而不拖慢生產路徑。

## 開發期 assert 函式

```ts assert-relations.ts
import type { Order, OrderItem } from './order-model';

export const assertNoOrphanItems = (
orders: readonly Order[],
items: readonly OrderItem[],
): void => {
  const orderIds = new Set(orders.map((o) => o.id));
  const orphans = items.filter((i) => !orderIds.has(i.orderId));
  if (orphans.length) {
    throw new Error(
    `發現 ${orphans.length} 筆孤兒品項：${orphans.map((o) => o.lineId).join(', ')}`,
    );
  }
};
```

只在 `isDevMode()` 下、載入成功後呼叫一次；不要包進每個 `changeQty`。單元測試可以針對「故意寫錯的更新器」呼叫它來鎖行為。

## 為什麼不用 effect 持續掃描

```ts guard.effect.wrong.ts
// 錯：每次集合變都全表掃描，正規化的寫入成本被讀取放大
effect(() => {
  assertNoOrphanItems(store.orderEntities(), store.itemEntities());
});
```

`effect` 會在每次 `orderEntities` 或 `itemEntities` 變動時跑。開發期偶發檢查可以，當預設架構會讓你誤以為正規化「比較慢」。不變條件應由寫入路徑保證，檢查是測試與抽樣，不是每次寫入的同步稅。

# 金額、稅金與顯示契約

總額、稅金、運費這類數字該活在哪一層；正規化之後為什麼更不該把它們寫進訂單實體；以及列表與詳情的顯示契約怎麼定。

## 總額是品項的函數

開場 JSON 的 `O-1043`：機械鍵盤 2490×1、滑鼠墊 350×2，合計 3190。這個數字在巢狀世界常被「順手」存進訂單；正規化之後更沒有理由存——它 100% 由品項決定。若之後要加稅金：

```ts money-computed.ts
withComputed(({ orderViews }) => ({
  // 示意：外加 5% 稅；規則變更只改這裡
  orderViewsWithTax: computed(() =>
  orderViews().map((v) => ({
    ...v,
    tax: Math.round(v.total * 0.05),
    payable: v.total + Math.round(v.total * 0.05),
  })),
  ),
})),
```

解析：

- 稅率變更是一處修改，不會出現「列表用新稅率、詳情還用舊欄位」的分裂。
- `Math.round` 的策略（四捨五入、銀行家捨入）要寫進註解與測試；金額測試對整數斷言，不要比浮點。
- 運費若依「整車」而不是「單筆訂單」，那是購物車 store 的規則（見基礎篇），不要硬塞進訂單集合。

## 顯示契約：列表要什麼、詳情要什麼

列表通常要：客戶名、狀態、件數、應付。詳情要：每一品項的名稱、單價、數量、小計、操作按鈕。正規化讓兩邊讀不同的深度而不複製資料：

- 列表讀 `orderViews()`（已含 `itemCount`／`total`）。
- 詳情讀 `orderEntityMap` + `itemsByOrderId`，自己算列小計。

不要為了列表再維護一份「摘要實體」集合；那又是第二份真相。若列表 API 與詳情 API 本來就分開（列表不帶品項），那是後端契約問題：列表 DTO 可以帶伺服器算好的 `total`，你仍可在詳情載入後用品項重算並核對，核對失敗顯示警告而不是默默覆蓋。

## 無障礙與錯誤訊息

品項操作的錯誤要讓螢幕閱讀器讀得到：`role="alert"` 綁 `store.error()`，數量按鈕在 `qty <= 1` 時 `disabled`，且 `disabled` 的原因用可見文字或 `aria-description` 說明「數量最少為 1」。這些是元件責任；store 只提供 `error` 字串與品項現值。不要在 `rxMethod` 裡操作 DOM focus。

# 與經典 @ngrx/entity 的機制對照

若你從經典 Store 的 `EntityAdapter` 過來，哪些直覺可以帶走、哪些 API 名稱會踩空。

## 相同的核心模型

經典 `@ngrx/entity` 與 SignalStore `withEntities` 分享同一心理模型：

- 真相是 `ids` + 對照表（經典叫 `entities`，SignalStore 叫 `entityMap`）。
- 陣列檢視是派生的（經典 selector `selectAll`，SignalStore `entities()`／`orderEntities()`）。
- 更新是不可變的 updater，不是直接改物件。

因此「為什麼要正規化」的論證兩邊通用；你在經典世界學過的聚合根與外鍵討論，原封搬來即可。

## 不同的掛載點

- 經典：updater 出現在 reducer，副作用在 Effects，讀取在 selectors。
- SignalStore：updater 丟進 `patchState`，副作用在 `rxMethod`，讀取在 `withComputed` 或元件 `computed`。

不要在同一個功能切片裡同時養一份 `EntityAdapter` 的訂單與一份 `withEntities` 的訂單——兩份真相會在樂觀更新時分叉。遷移時整片功能切換，而不是 reducer 寫一半、signal store 讀一半。

## 選型一句話

新 OrderDesk 功能用 SignalStore + 本篇正規化；既有經典切片維持 `EntityAdapter` 直到整片重寫。邊界與團隊規模見 {% post_link ngrx-22-boundaries 邊界與選型 %}。

# 怎麼選與常見錯誤

什麼資料該正規化、什麼時候巢狀就夠，以及正規化之後哪些事仍要自己做。

## 怎麼選

- 品項會獨立變動（改數量、刪除、由別處引用）、要依 id 直接定位、或巢狀超過兩層：正規化成兩個集合。
- 子資料只是父資料的唯讀快照（例如已出貨訂單的歷史品項，只顯示不修改）：留在巢狀，用不到正規化，不要為了形式拆。
- 兩種實體會在同一個操作裡一起寫（下單、放棄草稿）：放同一個 store，用一次 `patchState` 帶多個更新器。沒有這種操作：拆成兩個 store。
- 外鍵放子方還是父方：品項常獨立變動選子方；順序由父方決定且很少變選父方。
- 進階的重算效能問題：先量測，再用自訂 `equal` 或每筆各自的 `computed`。
- 出站需要巢狀 JSON：寫對稱的 `denormalize*`，不要在模板裡手組。
- 總額／稅金／件數：一律 `computed`，不要寫進訂單實體。
- 從經典 `EntityAdapter` 遷移：整片切換，不要雙真相並行寫入。

不要期待的事：

- `@ngrx/signals/entities` 沒有正規化工具，也沒有關聯、連帶刪除、參照完整性（referential integrity）。拆分是你的 `normalizeOrders`，一致性是你的方法保證。
- 兩個集合的欄位名稱要自己記：`orderEntities` 不是 `entities`。統一傳 `entityConfig` 常數，可以避免手寫集合名稱字串打錯。
- 正規化不會讓更新更快；它讓**更新更短、查找更直接、衍生值更不容易過期**。小資料量下，效能沒有可察覺的差別。
- 伺服器仍回巢狀 JSON 時，轉換發生在邊界一次；送回伺服器時要反向組回巢狀，那段邏輯一樣由你負責。
- 不會自動幫你處理稅率、運費、多幣別；那些是領域規則，放 `withComputed`。

## 常見錯誤九則

1. 巢狀 `updateEntity` 改品項卻 mutation 內層物件：畫面不更新。改不可變更新，或直接正規化。
2. 兩個 `patchState` 做連帶刪除：中間幀出現孤兒。合併成一次。
3. 忘記 `selectId`：品項主鍵是 `lineId` 卻當 `id` 用，集合錯亂。
4. 把 `total` 存進訂單實體：改數量漏同步。改 `computed`。
5. `changeQty` 不檢查 `itemEntityMap`：打錯 `lineId` 靜默無事。先讀 previous。
6. 樂觀刪除草稿：失敗時還原兩個集合極易漏。刪除用悲觀。
7. 編輯表單的半成品寫回 store：列表出現髒資料。草稿留在元件或 DraftStore。
8. 下單只寫訂單集合：詳情品項空白。雙寫並加測試。
9. 列表重載期待保留未送出編輯：主集合被 `setAllEntities` 覆蓋是預期；未送出編輯放 DraftStore。

## 跟上一篇、跟經典 Entity Adapter

- 上一篇：單集合 `withEntities<Order>()` + `rxMethod`，訂單仍帶巢狀 `items`。夠用到「不改品項、只改訂單狀態」為止。
- 本篇：雙集合 + 正規化，服務品項級操作。
- 經典 `@ngrx/entity` 的 `EntityAdapter`：概念相同（`ids` + `entities` 對照表），但掛在 reducer／selector 生態。SignalStore 的 `withEntities` 是同一思路的 signal 版；不要兩個生態混在同一個功能切片裡各維護一份訂單集合。

條件式結論：

- 只讀歷史訂單、品項永不改 → 巢狀。
- 客服改數量、刪品項、放棄草稿 → 本篇。
- 已有經典 Store 的 `EntityAdapter` 且團隊不打算遷 → 維持經典，不要為了新 API 複製一份真相。
- 需要稅金／應付顯示 → `computed` 派生，不改實體形狀。

## 回顧開場四種操作

- 改 `L-2` 數量：`updateEntity` + `itemConfig`，訂單引用不變，`orderViews` 總額重算。
- 移除品項：`removeEntity(lineId, itemConfig)`。
- 放棄草稿：一次 `patchState` 刪訂單與相關品項。
- 頁首已下單總金額：`placedRevenue` computed，不存 state。

四種操作都不再需要「先找到 orderId 再 map items」。這就是開場那句話的落點：後端給訂單樹，畫面上手的是品項列——正規化之後，程式的手也放在品項列上。

## 本篇刻意沒做的事

- 第三層加購只給方向與設定形狀，沒有完整方法表；實作時複製品項的 `changeQty` 模式即可。
- 沒有做 WebSocket 增量同步與衝突合併。
- 沒有自動產生 OpenAPI 到 `normalize` 的程式碼；後端欄位變更時要同步改 DTO 與純函式。引用相等與金額以正規化語意與 fixtures 手算為準，請在自己專案用測試鎖住。
- 沒有處理「同一 `lineId` 在兩次載入間被伺服器重用」的極端契約；若後端會重用 id，前端要在 `setAllEntities` 時接受整表替換，不要假設舊引用仍代表同一業務列。
- 沒有多幣別與匯率；若 OrderDesk 之後接外幣，匯率來源應是獨立服務，金額 `computed` 讀匯率 signal，而不是把換算結果寫回品項單價。

## 把上一篇的時間線接到品項操作

上一篇用慢網路說明列表競態；本篇在同一個 OrderDesk 上接品項：

1. 客服打開 `O-1043`，看到滑鼠墊 × 2、總額 3190。
2. 連點 +1 兩次：`concatMap` 排隊；畫面先樂觀到 × 3 再 × 4；若第二次 PATCH 失敗，只還原到第一次成功後的數量（或你記下的 previous），不要整單重載除非產品要求。
3. 另一分頁同時放棄 `O-1044`：`discardDraft` 悲觀刪除，成功後 `orderViews` 少一列，`placedRevenue` 不變（草稿本來就不計入）。
4. 切回列表分頁重載：`normalizeOrders` 再次拆表，本地未同步的樂觀狀態以伺服器為準被覆蓋——這是列表整批替換的預期，不是 bug。若產品要求「重載不丟掉未送出的品項編輯」，那些編輯必須活在 DraftStore，而不是主集合。

若預覽結果與上面不符，依序查：`itemConfig.selectId` 是否指向 `lineId`、連帶刪除是否同一次 `patchState`、`changeQty` 是否先讀 `previous`、下單是否雙寫、模板是否仍假設 `order.items` 存在。

# 實作檢查清單與回歸案例

合併前要用哪些可勾選項目確認正規化沒有漏洞；每個項目對應本篇哪一個機制。

## 資料形狀

- DTO 與領域實體分開命名；store 內的 `Order` 沒有 `items` 欄位。
- `OrderItem` 必有 `orderId`；品項主鍵經 `selectId` 指向 `lineId`。
- `normalizeOrders`／`denormalizeOrder` 成對測試通過；空品項訂單仍保留。
- fixtures 金額常數與手算一致（`O-1043` 基準 3190，qty 3 後 3540）。

## Store 寫入

- 載入：兩個 `setAllEntities` 與 `isLoading` 同一次 `patchState`。
- 改數量：只碰品項集合；失敗還原 `previous.qty`；找不到 `lineId` 不發請求。
- 放棄草稿：訂單與品項同一次刪除；採悲觀策略。
- 下單：訂單與品項雙寫；採 `exhaustMap` 悲觀策略。
- 任何連帶刪除都沒有拆成兩次 `patchState`。

## 讀取與畫面

- 列表讀 `orderViews`（或等價 computed），不讀巢狀 `order.items`。
- 詳情改數量後，`orderEntityMap` 該筆引用不變（測試用 `toBe`）。
- `placedRevenue` 只含 `placed`；草稿變動不影響它。
- 錯誤訊息有 `role="alert"`；數量下限有 `disabled` 與說明。

## 回歸案例（建議寫成測試名稱）

- `正規化後改數量不更換訂單物件引用`
- `取消失敗還原品項數量且保留其他品項`
- `放棄草稿後不存在懸空 orderId`
- `下單成功後詳情讀得到品項`
- `分頁重載以伺服器為準覆蓋本地樂觀狀態`
- `selectId 錯誤時測試應紅（可做一個故意寫錯的負向案例）`

把這份清單貼進 PR 描述或團隊 wiki 都行；重點是每一條都能對回本篇的某一段機制，而不是「感覺正規化了」。正規化的價值不在名詞，在於「改品項時訂單引用不變、連帶刪除不出現孤兒、總額不可能與品項脫節」這三件可觀測的事；清單就是把這三件事拆成可勾選的開關。

## 和上一篇清單的接縫

上一篇要綠的是：切分頁時舊請求在 Network 顯示 canceled、下單不重入、取消樂觀可還原、外層管線不因錯誤假死。本篇假設那些已成立，只在品項集合上加規則。若上一篇的 `OrdersStore` 還在，不要讓兩個 store 同時 `providedIn: 'root'` 搶同一頁——遷移章的功能旗標就是為了這個接縫。

實務上建議把「列表載入 + 狀態分頁」留在上一篇的測試檔，把「品項數量 + 連帶刪除 + 雙寫下單」放在本篇的測試檔，CI 兩邊都跑。這樣哪一層回歸立刻分得出來：Network 取消錯了去查 `rxMethod`；總額與引用錯了來查正規化。客服回報「數字不對」時，先問是列表篩選錯還是單筆品項錯，再打開對應的測試檔，比直接在瀏覽器裡猜快。

代碼審查時，審稿人不必把整份 store 重讀一遍：對著這份清單勾，漏雙寫、漏 `selectId`、拆成兩次 `patchState` 這三類問題會最先浮出來。重點是機制寫到可檢查——不該只靠「我記得有正規化」來維護 OrderDesk。

若時間只夠補一個測試，補「改數量後訂單物件引用不變、總額變對」這一條：它同時鎖住正規化的寫入形狀與 `computed` 檢視，失敗時幾乎一定是又寫回巢狀更新或把總額存進實體。其餘清單項目可以分批補，但這一條是本篇的成色線。

第二優先補「放棄草稿後兩個集合都乾淨」：這條鎖住原子更新與連帶刪除，失敗時通常是拆成兩次 `patchState` 或漏了 `removeEntities` 的 predicate。兩條都綠之後，正規化的主路徑才算站得住；下單雙寫與反正規化可以排在後面的迭代。

第三優先才是「下單雙寫」與「反正規化往返」：前者防止幽靈空單，後者防止出站欄位漂移。若你的迭代只先上「改數量／放棄草稿」，可以暫時不下單雙寫，但不要在半套正規化上線後又讓新功能寫回巢狀 `items`——混用兩種形狀比單純巢狀更難查。

合併前再看一次開場 JSON：你應能指出 `L-2` 改 qty 時動到哪個集合、哪個 computed 會重算、哪個物件引用必須保持不變。答得出來，這篇才算讀完；答不出來，回頭把「扁平之後的更新」與「computed 檢視」兩章再走一次 Demo。

標準答案應是：

- 動到的集合：`item`（`itemEntityMap['L-2']` 換新物件）。
- 重算的 computed：`itemsByOrderId` → `orderViews` →（若有人讀）`placedRevenue`。
- 必須不變的引用：`orderEntityMap['O-1043']`。
- 總額：從 3190 變成 3540，且沒有任何 state 欄位名叫 `total`。

把這四點寫進測試註解也行；重點是團隊對「什麼叫正規化成功」有同一份可驗證的定義。

若你用瀏覽器手動驗，步驟可以更短：

1. 載入開場資料。
2. 對 `L-2` 按一次 +1。
3. 在 Angular DevTools 或臨時 `console.log` 看 `orderEntityMap['O-1043']` 是否仍是同一參考、畫面上總額是否變 3540。
4. 再放棄 `O-1044`。
5. 確認列表少一列，且 `itemEntities` 裡沒有殘留的 `L-3`。

五步走完，主路徑就過了。自動化測試仍然比較穩，手動驗只適合你還沒把 TestBed 接起來的那天。

手動驗不要省略第 3 步的「引用是否同一參考」：只看總額變了，無法分辨你是正規化成功，還是又寫回巢狀整單替換但剛好重算對了。

引用檢查過了，才輪得到看 Network 與錯誤還原。

# 版本與官方文件

下面收官方入口，方便回查 22.0.1 的現況。NgRx 不是瀏覽器功能，沒有 caniuse 資料。本系列搭配 Angular 22.2.7、RxJS 7.8.2、`@ngrx/signals` 22.0.1。

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store/entity-management %}
具名集合、`entityConfig`、自訂 `selectId`，以及各更新函式的行為（含找不到 id 時不報錯）。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store %}
`withComputed`、`withMethods`、`withHooks`，以及狀態預設受保護的說明。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/signals %}
`computed` 的快取與相等判斷（`equal`）。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/rxjs-integration %}
`rxMethod` 與上一篇相同的非同步管線；本篇在扁平集合上接 `concatMap`／`switchMap`。
{% endblockquote %}

## 版本鎖定與核對點

- 版本以 npm `@ngrx/signals@22.0.1` 與官方 Entity Management 文件為準；升級小版後若 `entityConfig` 或具名欄位命名有變，以當時 changelog 為準。
- 具名集合欄位命名、`selectId`、`patchState` 多更新器原子性，請用本篇測試構想在自己專案鎖住。
- 千筆資料的效能與 `equal` 自訂比較的 profiling，不在本篇範圍；需要時另做量測。

讀完若要落地，建議實作順序與上一篇銜接：先在純函式層鎖住 `normalize`／`denormalize` 往返 → 新開雙集合 store 只做載入與 `orderViews` → 再接 `changeQty` 樂觀更新 → 最後接 `discardDraft` 與下單的雙寫。每一階段都用 fixtures 的金額常數斷言，避免手算散落在測試字面值裡。做完對著「實作檢查清單」章勾一次，再開給別人審。

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## 巢狀訂單更新的問題

- 巢狀資料（nested data）
- 實體（entity）
- 不可變更新（immutable update）
- 直接修改（mutation）
- 衍生值（derived value）
- 單一真相來源（single source of truth）

## 正規化：訂單與品項拆成兩個集合

- 正規化（normalization）
- 外鍵（foreign key）
- 資料傳輸物件（data transfer object，DTO）
- 純函式（pure function）
- 領域實體（domain entity）

## 具名集合與 entityConfig

- 具名集合（named collection）
- 實體設定（`entityConfig`）
- 識別碼選擇器（`selectId`）
- 型別標記函式（`type` helper）

## 扁平之後的更新與連帶刪除

- 連帶刪除（cascade delete）
- 原子更新（atomic update）
- 孤兒資料（orphan record）
- 懸空參照（dangling reference）
- 樂觀更新（optimistic update）
- 悲觀更新（pessimistic update）

## 用 computed 組出檢視與重算範圍

- 組合檢視（composed view）
- 計算訊號（computed signal）
- 相等函式（equality function，`equal`）
- 引用相等（reference equality）
- 惰性求值（lazy evaluation）

## 反正規化：送回伺服器與編輯草稿

- 反正規化（denormalization）
- 往返轉換（round-trip mapping）
- 草稿狀態（draft state）

## 測試正規化 Store

- 測試替身（test double／mock）
- 測試台（TestBed）

## 跨集合查詢與索引

- 次要索引（secondary index）
- 全表掃描（full scan）

## 從巢狀 Store 遷到雙集合

- 功能旗標（feature flag）
- 並行遷移（parallel migration）
- 測試夾具（fixtures）

## 第三層實體：加購選項怎麼加

- 合成主鍵（composite primary key）
- 聚合根（aggregate root）

## 一致性守衛與開發期檢查

- 不變條件（invariant）
- 開發模式（development mode）

## 金額、稅金與顯示契約

- 應付金額（payable amount）
- 顯示契約（view contract）
- 無障礙名稱（accessible name）

## 與經典 @ngrx/entity 的機制對照

- 實體適配器（Entity Adapter）
- 選擇器（selector）
- 縮減器（reducer）

## 怎麼選與常見錯誤

- 參照完整性（referential integrity）
- 快照（snapshot）
- 多幣別（multi-currency）

## 實作檢查清單與回歸案例

- 回歸測試（regression test）
- 負向案例（negative case）
- 功能接縫（feature seam）
