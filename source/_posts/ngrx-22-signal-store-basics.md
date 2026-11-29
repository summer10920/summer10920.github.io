---
title: 'NgRx 22.0.1 Store 基礎：signalStore、withState、withMethods 與 withComputed'
categories:
  - 前端
  - Angular
tag:
  - NgRx
  - Angular
date: 2027-03-17 12:00:00
updated: 2027-03-17 12:00:00
---

![](assets/images/banner/angular.png)

這篇把 OrderDesk 的購物車，從「根層 service 加 signal」逐步改寫成 `OrderCartStore`：先只有狀態，再加寫入方法、派生金額、持久化，最後放進元件、路由與測試。閱讀順序：目標與安裝 → `signalStore` 與 `withState` → `withMethods` 與 `patchState` → `withComputed` 與 `with*` 的順序 → `withHooks` → 元件與路由中使用 → 測試 → 常見錯誤 → 官方文件 → 名詞。

<!-- more -->

本篇鎖定 `@ngrx/signals` 22.0.1，搭配 Angular 22.2.7 與 RxJS 7.8.2。前置文章：{% post_link ngrx-22-why-signal-store 選型入門 %}（什麼時候該換）、{% post_link angular-22-signals 響應式狀態 %}（`signal`、`computed`、`effect`）、{% post_link angular-22-di 依賴注入 %}（`providedIn` 與作用域）。非同步送出（`rxMethod`）留到下一篇，所以這裡的 store 只管「同步的狀態與規則」。

{% note info %}
**範例怎麼讀**
有檔名的區塊可存成同名檔，假設 standalone 元件與 `strict` 設定，路徑以 `src/app/` 為根；元件檔名沿用路由篇的新版風格（不加 `Component` 後綴）。API 對齊 ngrx.io 的 SignalStore 指南與 `@ngrx/signals` 22.0.1。金額與文內測試案例手算一致；型別錯誤與 Console 現象依官方文件與 Angular／TypeScript 行為。遇到差異時，以你專案的編輯器提示與官方文件為準。模板雙花括號只出現在程式碼圍欄內。
{% endnote %}

領域型別與前一篇一致，方便直接接上：

```ts order-model.ts
export interface CartLine {
  readonly sku: string;
  readonly name: string;
  readonly unitPrice: number;
  readonly qty: number;
}

export interface Coupon {
  readonly code: string;
  readonly amountOff: number;
}
```

# 目標與安裝

最後的 `OrderCartStore` 要提供什麼行為、由哪幾個 `with*` 功能組成、從哪裡匯入——先把成品的契約釘住，後面每一章才知道自己在補哪一塊。

## OrderCartStore 要做到什麼

規則沿用 signals 篇與前一篇的購物車，再加上折價券與持久化：

- 狀態只有兩份真相：購物車明細（`lines`）與折價券（`coupon`）。本篇刻意不含 `submitting`／`error`——那兩個欄位要等 `rxMethod` 篇與非同步一起設計，避免同步章節被 HTTP 細節拖走。
- 加入同一個 sku 要合併數量；數量改成 0 以下等於移除；清空時連折價券一起重置。
- 派生值：件數、小計、折抵、運費、總額、是否為空車。運費規則：折抵後滿 1000 免運，否則 80 元；空車不收運費。折抵不會超過小計。
- 折價券只能在購物車有東西時套用；回傳 `boolean` 讓畫面決定要不要提示。
- 重新整理頁面後購物車還在（`localStorage`），而且壞掉的 JSON 不能讓應用崩潰。

由哪些功能組成、各自負責什麼：

{% mermaid graph LR %}
S["withState<br/>lines、coupon"] --> C["withComputed<br/>itemCount、subtotal、<br/>discount、shipping、total"]
C --> M["withMethods<br/>add、setQty、remove、<br/>applyCoupon、clear"]
M --> H["withHooks<br/>onInit 載入並寫回"]
classDef state fill:#cfe2ff,stroke:#084298,color:#084298
classDef derive fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef write fill:#fff3cd,stroke:#664d03,color:#664d03
class S state
class C derive
class M,H write
{% endmermaid %}

箭頭方向就是「誰讀得到誰」：後面的功能可以讀前面功能提供的成員，反過來不行。這就是為什麼 `withComputed` 要放在 `withMethods` 前面；`applyCoupon` 要判斷是否空車，需要讀 `isEmpty`。

## 成品契約：元件會怎麼呼叫

先看呼叫端，再看實作，比較不容易在 API 細節裡迷路：

```ts cart-usage-contract.ts
import { inject } from '@angular/core';
import { OrderCartStore } from './order-cart.store';

const cart = inject(OrderCartStore);

cart.add({ sku: 'KB-01', name: '機械鍵盤', unitPrice: 2490, qty: 1 });
cart.add({ sku: 'PAD-01', name: '滑鼠墊', unitPrice: 350, qty: 2 });
cart.applyCoupon({ code: 'WELCOME100', amountOff: 100 });

cart.itemCount(); // 3
cart.subtotal(); // 3190
cart.discount(); // 100
cart.shipping(); // 0
cart.total(); // 3090

cart.setQty('PAD-01', 3);
cart.remove('KB-01');
cart.removeCoupon();
cart.clear();
```

本篇結束時，上面每一行都要能跑（在你自己的專案裡注入後）。若某章只講到一半，契約裡對應的成員會標「尚未接上」。

## 安裝與匯入路徑

下面是建議指令，確認 Angular 版本與套件管理器後，在終端機執行：

```bash
ng add @ngrx/signals@22.0.1
pnpm add @ngrx/signals@22.0.1
npm install @ngrx/signals@22.0.1
```

版本請與 Angular 主版號對齊（本系列為 22）。匯入路徑要先認得，之後看官方範例才不會找不到：

- 核心：`@ngrx/signals`——本篇用到 `signalStore`、`withState`、`withComputed`、`withMethods`、`withHooks`、`patchState`、`getState`。
- 實體：`@ngrx/signals/entities`（`withEntities`，後續文章才用）。
- RxJS 互通：`@ngrx/signals/rxjs-interop`（`rxMethod`，下一篇才用）。
- 測試輔助：`@ngrx/signals/testing`（`unprotected`，本篇測試章會用）。

{% note warning %}
**不要裝錯套件名**
經典 Store 是 `@ngrx/store`；本系列主線是 `@ngrx/signals`。兩個可以並存，但本篇的 `signalStore` 不在 `@ngrx/store` 裡。文件也要進 SignalStore 章節，不要進 Actions／Reducers。
{% endnote %}

## 與前一篇骨架的差異

前一篇為了對照裂縫，骨架裡放了 `submitting`／`error`／`lastOrderId`。本篇同步契約把它們拿掉，原因有三：

- 沒有 `rxMethod` 之前，`submit` 很容易寫成「在 `withMethods` 裡直接 `subscribe`」，把競態原封搬進 Store。
- 教學上先把「狀態形狀 + 同步規則 + 派生 + 持久化」練熟，收益已經能修裂縫一與裂縫三。
- 等非同步篇再加欄位時，會用同一次 `patchState` 表達 `beginSubmit`，與前一篇的設計意圖對得上。

# signalStore 與 withState

最小的 store 長什麼樣子、狀態該怎麼設計、深層 signal 怎麼讀，以及這個 store 放在哪個作用域。

## 最小的 store

只有狀態、沒有任何方法的 store：

```ts order-cart.store.ts
import { signalStore, withState } from '@ngrx/signals';
import type { CartLine, Coupon } from './order-model';

export type OrderCartState = {
  lines: readonly CartLine[];
  coupon: Coupon | null;
};

export const initialState: OrderCartState = {
  lines: [],
  coupon: null,
};

export const OrderCartStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
);
```

`signalStore(...)` 回傳的是一個可注入的類別，所以用 `inject(OrderCartStore)` 取得實例，跟前面系列的 service 一樣。`withState(initialState)` 做了三件事：

- 把 `initialState` 裡的每個欄位變成 store 上的一個 signal：`store.lines()`、`store.coupon()`。
- 欄位名稱就是 signal 名稱，不需要自己宣告 `signal(...)`。
- 整份狀態在內部是一個物件；改狀態時（下一章）是用 `patchState` 對這個物件做部分更新。

在元件裡試讀：

```ts cart-peek.ts
import { inject } from '@angular/core';
import { OrderCartStore } from './order-cart.store';

const cart = inject(OrderCartStore);
cart.lines(); // []，型別是 readonly CartLine[]
cart.coupon(); // null
// cart.lines.set([]) // 編譯錯誤：這是唯讀 signal，沒有 set
```

注意，此時外部**沒有任何方法**能改它。這是受保護狀態（`protectedState`）的預設行為：狀態只能由 store 自己的方法改。下一章補上寫入口。

## 狀態的形狀規則

狀態的設計比 API 本身重要。下面是設計 `OrderCartState` 時遵守的規則，每條都配反例：

### 根一定是物件

```ts state-root-wrong.ts
// 錯：不能把陣列當成整份狀態傳給 withState
// withState([] as CartLine[])

// 對：陣列放在欄位裡
withState({ lines: [] as readonly CartLine[] })
```

### 只放可序列化的純資料

字串、數字、布林、`null`、純物件、陣列。不要放 `Map`、`Set`、`Date`、類別實例、函式。原因有三：

- 持久化時 `JSON.stringify` 會失真（`Map` 變 `{}`，`Date` 變字串但你讀回來不會自動變回 `Date`）。
- 用 `getState` 複製與比對時行為不可預期。
- 不可變更新時展開（`...`）對類別實例無效。

日期用 ISO 字串，與訂單的 `placedAt` 一致。

### 可有可無的欄位用 null，不要省略

```ts optional-field.ts
// 對：初始狀態就有 coupon 鍵
{ lines: [], coupon: null }

// 錯：省略 coupon——withState 不會為缺席的鍵建立 signal
{ lines: [] }
```

若寫成 `coupon?: Coupon` 並在初始狀態省略，之後 `patchState(store, { coupon: … })` 即使能塞值，也沒有穩定的 `store.coupon()` 可讀。

### 不要存能算出來的值

`total`、`itemCount`、`isEmpty` 不進狀態，由 `withComputed` 負責。存進去就是兩份真相：明細改了、總額忘了改——這正是 Signals 篇一直在避免的事。

### 欄位粒度看「一起變不變」

永遠一起改的值可以放同一個物件；各改各的就拆成獨立欄位，因為 signal 是以欄位為單位通知讀取者。`lines` 與 `coupon` 分開，是因為改數量不該讓「只關心折價券代碼」的讀取者失效——反過來說，它們也常在 `clear` 時一起重置，那是寫入方法的事，不是合併成一個欄位的理由。

## 深層 signal

純物件欄位會被展開成「深層 signal」（`DeepSignal`），可以一路讀到葉節點。以收件資訊為例（結帳草稿會用到，購物車本體不一定要）：

```ts ship-to.store.ts
import { signalStore, withState } from '@ngrx/signals';

export const ShipToStore = signalStore(
  { providedIn: 'root' },
  withState({
  shipTo: { city: '台北市', zip: '100', address: '忠孝西路 1 號' },
  note: '',
}),
);

// store.shipTo()        → { city: '台北市', zip: '100', address: '…' }
// store.shipTo.city()   → '台北市'（巢狀欄位也是 signal）
// store.shipTo.zip()    → '100'
// store.note()          → ''
```

**解析**

- 模板讀 `store.shipTo.city()` 時，只有 `city` 變動才會通知這個讀取者；`zip` 改了不會。這是深層 signal 的細粒度好處。
- 陣列欄位不展開：`store.lines()` 讀到整個陣列；沒有 `store.lines[0].qty()` 這種東西。改某一列的數量，是用 `setQty` 產生新陣列，讓 `lines` 這個 signal 通知所有讀取者。
- 深層更新仍須不可變：改 `city` 時要 `patchState(store, { shipTo: { ...store.shipTo(), city: '新北市' } })` 一類寫法，或在方法裡組新物件；不要 `store.shipTo().city = '…'`。

## 錯：把 UI 暫存塞進 root 狀態

```ts state-pollution-wrong.ts
// 錯：couponMessage 只屬於購物車頁的提示文字
withState({
  lines: [] as readonly CartLine[],
  coupon: null as Coupon | null,
  couponMessage: null as string | null, // 離開頁面就該忘
  couponInput: '', // 輸入框字串
})
```

**解析**：這兩個欄位讓所有注入 `OrderCartStore` 的地方都看得到「某次輸入失敗的提示」。正確做法是畫面用區域 `signal`，Store 只回傳 `applyCoupon` 的 `boolean`（或之後的錯誤碼）。前一篇的分界原則在這裡直接落地。

## 提供範圍

store 的提供範圍與一般 service 完全相同，細節見 {% post_link angular-22-di 依賴注入 %}：

- `signalStore({ providedIn: 'root' }, …)`：全應用單例，用到才建立，沒用到可被 tree-shake。購物車屬於這種。
- 不寫 `providedIn`：必須自己放進 `providers`（元件或路由）；每個提供點各有一份，隨該元件或路由銷毀。

```ts checkout-draft.store.ts
import { signalStore, withState } from '@ngrx/signals';

export const CheckoutDraftStore = signalStore(
// 無 providedIn
  withState({
  shipTo: { city: '', zip: '', address: '' },
  note: '',
}),
);
```

`providedIn: 'root'` 加上路由層再提供一次，會造成「兩份 store」的陷阱，本篇「在元件與路由中使用」一章有現象說明。

## 私有狀態切片

若需要內部快取但不想暴露，用 `_` 前綴：

```ts private-slice.sketch.ts
export const OrderCartStore = signalStore(
  { providedIn: 'root' },
  withState({
  lines: [] as readonly CartLine[],
  coupon: null as Coupon | null,
  _hydrated: false, // 私有：是否已從 localStorage 載入
}),
);
```

外部讀 `cart._hydrated` 在型別上會失敗；`withHooks`／`withMethods` 內部仍可讀寫。本篇完整實作不一定需要 `_hydrated`，但你應知道這個工具，避免把內部旗標做成公開 API。

# withMethods 與 patchState

怎麼寫入、`patchState` 的三種呼叫方式、為什麼一定要不可變更新、為什麼外部不能直接改，以及完整的同步方法集。

## 第一個寫入方法

先寫「加入明細」，合併相同 sku 的規則放在方法裡：

```ts order-cart.store.ts
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import type { CartLine, Coupon } from './order-model';

export type OrderCartState = {
  lines: readonly CartLine[];
  coupon: Coupon | null;
};

export const initialState: OrderCartState = { lines: [], coupon: null };

export const OrderCartStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods((store) => ({
  add(line: CartLine): void {
    patchState(store, ({ lines }) => ({
      lines: lines.some((l) => l.sku === line.sku)
      ? lines.map((l) =>
      l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l,
      )
      : [...lines, line],
    }));
  },
})),
);
```

**解析**

- `withMethods` 的參數是一個函式，收到 `store`（目前為止所有成員）、回傳一個「方法物件」。
- 方法物件的每個函式，會成為 store 實例上的方法：`cart.add({...})`。
- 方法裡的 `patchState(store, …)` 是唯一的寫入口；這裡的 `store` 是可寫的狀態來源，與外部注入拿到的受保護實例不同。

## patchState 的三種寫法

`patchState(store, …updaters)` 做的是「部分更新」：只傳要改的欄位，其他欄位保持原值。updater 可以是物件，也可以是回傳物件的函式（收到目前狀態）：

```ts patch-state-forms.ts
// 一、直接給欄位：與目前狀態無關的設定
patchState(store, { coupon: null });

// 二、函式：依賴目前狀態的更新（讀最新值，避免用過期的閉包）
patchState(store, (state) => ({
  lines: state.lines.filter((l) => l.sku !== sku),
}));

// 三、可傳多個 updater，依序套用，只通知一次
patchState(
store,
{ coupon: null },
(state) => ({ lines: state.lines.slice(0, 10) }),
);
```

兩個行為要記住：

- **一次呼叫是一次狀態轉換。** 同一個 `patchState` 內改了 `lines` 與 `coupon`，讀取者不會看到「只改一半」的中間狀態；這是 {% post_link ngrx-22-why-signal-store 前一篇 %}裂縫一的解法，比連續兩次 `signal.set` 可靠。
- **只通知真的變了的欄位。** 每個欄位的 signal 是依引用（`Object.is`）判斷是否變動；`patchState(store, { coupon: null })` 在 `coupon` 本來就是 `null` 時，不會讓依賴 `coupon` 的 `computed` 重算。

## 錯：閉包抓到過期狀態

```ts stale-closure-wrong.ts
// 錯：在方法外先讀 lines，再於非同步回呼裡用那份舊陣列
addLater(line: CartLine): void {
  const snapshot = store.lines();
  setTimeout(() => {
    patchState(store, { lines: [...snapshot, line] }); // 可能蓋掉這 100ms 內的其他變更
  }, 100);
}

// 對：在 patchState 的函式 updater 裡讀「當下」狀態
addLater(line: CartLine): void {
  setTimeout(() => {
    patchState(store, ({ lines }) => ({ lines: [...lines, line] }));
  }, 100);
}
```

本篇主線是同步方法；這個反例是提醒你：函式 updater 的存在理由之一，就是避免自己存一份過期快照。真正的非同步送出請等 `rxMethod` 篇，不要用 `setTimeout` 假裝。

## 不可變更新

欄位若是陣列或物件，更新必須產生新引用。原地修改不會被偵測到：

```ts add-wrong.ts
// 錯：原地 push，引用沒變；畫面不更新，也繞過了受保護狀態的「精神」
add(line: CartLine): void {
  store.lines().push(line); // readonly 陣列：型別就會報錯
}

// 錯：先改後 patch 同一個引用，signal 判斷「沒變」
add(line: CartLine): void {
  const ls = store.lines() as CartLine[];
  ls.push(line);
  patchState(store, { lines: ls });
}

// 對：產生新陣列
add(line: CartLine): void {
  patchState(store, ({ lines }) => ({ lines: [...lines, line] }));
}
```

把欄位宣告成 `readonly CartLine[]` 的好處，是第一種寫法在編譯時就失敗。開發模式下，NgRx 近幾版會把狀態物件凍結（deep freeze），讓原地修改直接丟錯而不是靜默失效；這點請以你專案實際行為為準（嚴格模式下 `push` 到凍結陣列會是 `TypeError`）。不論有沒有凍結，寫法都只有一種：產生新引用。

## 其餘同步方法與重置

補齊 `setQty`、`remove`、`applyCoupon`、`removeCoupon`、`clear`：

```ts order-cart.methods.ts
withMethods((store) => ({
  add(line: CartLine): void {
    patchState(store, ({ lines }) => ({
      lines: lines.some((l) => l.sku === line.sku)
      ? lines.map((l) =>
      l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l,
      )
      : [...lines, line],
    }));
  },

  // 數量 <= 0 視為移除；其餘只改指定 sku
  setQty(sku: string, qty: number): void {
    patchState(store, ({ lines }) => ({
      lines:
      qty <= 0
      ? lines.filter((l) => l.sku !== sku)
      : lines.map((l) => (l.sku === sku ? { ...l, qty } : l)),
    }));
  },

  remove(sku: string): void {
    patchState(store, ({ lines }) => ({
      lines: lines.filter((l) => l.sku !== sku),
    }));
  },

  // 空車不能套券；回傳是否成功，讓呼叫端決定要不要顯示提示
  applyCoupon(coupon: Coupon): boolean {
    if (store.lines().length === 0) return false;
    patchState(store, { coupon });
    return true;
  },

  removeCoupon(): void {
    patchState(store, { coupon: null });
  },

  // 整份狀態回到初始值：新增欄位時不需要回頭改這裡
  clear(): void {
    patchState(store, initialState);
  },
})),
```

**解析**

- `clear()` 是前一篇裂縫一的對應解法：購物車清空與折價券重置不再是兩個要記得的動作，而是同一次回到 `initialState`。
- 因為 `initialState` 是 `const` 且 `lines` 是空陣列，下一次 `patchState` 產生的是新引用，不會互相污染。
- 這裡 `applyCoupon` 用 `store.lines().length === 0` 判斷空車；下一章引入 `isEmpty` 之後，這行改成讀 `store.isEmpty()`，順便示範功能順序。

## 受保護狀態

在元件裡直接對 store 呼叫 `patchState`，預設是型別錯誤，不是執行期錯誤：

```ts cart-page-wrong.ts
import { Component, inject } from '@angular/core';
import { patchState } from '@ngrx/signals';
import { OrderCartStore } from './order-cart.store';

export class CartPageWrong {
  private readonly cart = inject(OrderCartStore);

  reset(): void {
    // 編譯錯誤（TS2345 一類）：store 的狀態來源是受保護的
    patchState(this.cart, { coupon: null });
  }
}
```

所有寫入都經過 store 的具名方法（`removeCoupon()`），規則只在一處。可以用 `signalStore({ protectedState: false }, …)` 關掉保護，但關掉等於回到前一篇的裂縫三；除非你很清楚為什麼，否則不要。測試想直接設定狀態時，有專用的 `unprotected`，見「測試」一章。

## 方法裡讀 computed：先占位

若你現在就把 `applyCoupon` 寫成 `if (store.isEmpty())`，在還沒加 `withComputed` 之前會得到型別錯誤。兩種過渡寫法都可以：

- 暫時用 `store.lines().length === 0`（本節做法）。
- 先加 `withComputed`，再寫 `withMethods`（下一章的最終順序）。

不要為了「想先寫方法」去關 `strict` 或亂打型別斷言。

## 私有方法：正規化入口

若加入時要夾 qty 下限、trim 名稱，把細節放進私有方法，對外只留乾淨的 `add`：

```ts private-add.sketch.ts
withMethods((store) => ({
  add(line: CartLine): void {
    store._addNormalized({
      ...line,
      name: line.name.trim(),
      qty: Math.max(1, line.qty),
    });
  },
  _addNormalized(line: CartLine): void {
    patchState(store, ({ lines }) => ({
      lines: lines.some((l) => l.sku === line.sku)
      ? lines.map((l) =>
      l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l,
      )
      : [...lines, line],
    }));
  },
})),
```

外部呼叫 `cart._addNormalized` 會被型別擋下。本篇最終完整檔可以選擇用或不用私有方法；重點是知道 `_` 前綴的邊界。

# withComputed

怎麼寫派生金額，`with*` 的順序為什麼重要，以及哪些寫法會把響應式弄壞。

## 派生金額

`withComputed` 接收一個函式，參數是目前為止的 store 成員（狀態 signal 在其中），回傳一個「computed 物件」：

```ts order-cart.store.ts
import { computed } from '@angular/core';
import {
  patchState,
  signalStore,
  withComputed,
  withMethods,
  withState,
} from '@ngrx/signals';
import type { CartLine, Coupon } from './order-model';

export type OrderCartState = {
  lines: readonly CartLine[];
  coupon: Coupon | null;
};

export const initialState: OrderCartState = { lines: [], coupon: null };

const FREE_SHIPPING_THRESHOLD = 1000;
const SHIPPING_FEE = 80;

export const OrderCartStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),

  withComputed(({ lines, coupon }) => {
  const subtotal = computed(() =>
  lines().reduce((s, l) => s + l.unitPrice * l.qty, 0),
  );
  const discount = computed(() =>
  Math.min(coupon()?.amountOff ?? 0, subtotal()),
  );
  const shipping = computed(() =>
  subtotal() === 0 || subtotal() - discount() >= FREE_SHIPPING_THRESHOLD
  ? 0
  : SHIPPING_FEE,
  );
  return {
    subtotal,
    discount,
    shipping,
    itemCount: computed(() => lines().reduce((n, l) => n + l.qty, 0)),
    isEmpty: computed(() => lines().length === 0),
    total: computed(() => subtotal() - discount() + shipping()),
  };
}),

  withMethods((store) => ({
  add(line: CartLine): void {
    patchState(store, ({ lines }) => ({
      lines: lines.some((l) => l.sku === line.sku)
      ? lines.map((l) =>
      l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l,
      )
      : [...lines, line],
    }));
  },
  setQty(sku: string, qty: number): void {
    patchState(store, ({ lines }) => ({
      lines:
      qty <= 0
      ? lines.filter((l) => l.sku !== sku)
      : lines.map((l) => (l.sku === sku ? { ...l, qty } : l)),
    }));
  },
  remove(sku: string): void {
    patchState(store, ({ lines }) => ({
      lines: lines.filter((l) => l.sku !== sku),
    }));
  },
  applyCoupon(coupon: Coupon): boolean {
    if (store.isEmpty()) return false;
    patchState(store, { coupon });
    return true;
  },
  removeCoupon(): void {
    patchState(store, { coupon: null });
  },
  clear(): void {
    patchState(store, initialState);
  },
})),
);
```

幾個觀察：

- 回傳物件裡每個成員都是普通的 Angular `computed`，用法與 signals 篇完全相同：惰性、快取、動態依賴。只有 store 被讀取時才會算。
- 同一個 `withComputed` 內的 `subtotal`、`discount`、`shipping` 先用區域 `const` 宣告，後面的 computed 直接引用它們，不需要經過 `store`。這是普通 JavaScript，不是 SignalStore 的特殊語法。
- `total`、`itemCount` 不在 `withState`：這些值能由 `lines` 與 `coupon` 完全算出來，存進狀態就是兩份真相。
- `applyCoupon` 現在讀 `store.isEmpty()`——這要求 `withComputed` 在 `withMethods` 前面。

## 金額算一遍

用沿用的 OrderDesk 商品：機械鍵盤 2490、滑鼠墊 350，折價券 `WELCOME100`（折抵 100）。逐步操作與結果（件數／小計／折抵／運費／總額）：

- 加入機械鍵盤 × 1、滑鼠墊 × 2：3／3190／0／0／3190（滿 1000 免運）。
- `applyCoupon(WELCOME100)`：3／3190／100／0／3090。
- `remove('KB-01')`：2／700／100／80／680（折抵後 600 未達 1000，運費 80 出現）。
- `setQty('PAD-01', 3)`：3／1050／100／80／1030（折抵後 950，仍未免運）。
- `setQty('PAD-01', 0)`：0／0／0／0／0（空車；折抵被 `Math.min` 夾到 0，運費因 `subtotal() === 0` 為 0）。注意此時 `coupon` 仍在狀態裡，只是折抵為 0；`clear()` 才會讓它歸零。

最後一步是常被忽略的細節：移除最後一個品項並不會清掉折價券，若想要「空車即重置」的行為，要自己在 `setQty`／`remove` 裡判斷後 `patchState(store, initialState)`，這是業務規則，Store 不會替你決定。

```ts empty-resets-coupon.ts
// 若產品規定「最後一列移除時連券清掉」
setQty(sku: string, qty: number): void {
  patchState(store, ({ lines, coupon }) => {
    const next =
    qty <= 0
    ? lines.filter((l) => l.sku !== sku)
    : lines.map((l) => (l.sku === sku ? { ...l, qty } : l));
    return next.length === 0 ? initialState : { lines: next, coupon };
  });
}
```

OrderDesk 本篇預設**不**自動清券，好讓測試章能斷言「空車但券還在、折抵為 0」這個邊界；你的產品若不同，改方法即可，不必改 Store 機制。

## with* 的順序

SignalStore 的功能是由前到後依序組裝的，後面的功能才讀得到前面的成員。把順序寫反會得到型別錯誤，而不是執行期現象：

```ts order-cart-order-wrong.ts
export const Wrong = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods((store) => ({
  applyCoupon(coupon: Coupon): boolean {
    if (store.isEmpty()) return false; // 編譯錯誤：Property 'isEmpty' does not exist
    patchState(store, { coupon });
    return true;
  },
})),
  withComputed(({ lines }) => ({
  isEmpty: computed(() => lines().length === 0),
})), // 太晚了
);
```

修法是把 `withComputed` 移到 `withMethods` 前面。實務上建議固定成：`withState` → `withComputed` → `withMethods` → `withHooks`；如果某個 `withMethods` 提供的方法要被另一個 `withMethods` 使用，後者就放在後面。

{% mermaid graph TB %}
WS["1 withState"] --> WC["2 withComputed"]
WC --> WM["3 withMethods"]
WM --> WH["4 withHooks"]
WM2["另一個 withMethods<br/>可再接在後面"] --> WH
WM --> WM2
classDef step fill:#cfe2ff,stroke:#084298,color:#084298
class WS,WC,WM,WM2,WH step
{% endmermaid %}

## 反例：在 factory 頂層讀 signal

`withComputed` 的函式本身只在建立 store 時執行一次；在函式頂層直接讀 signal，只會讀到當下的值，不會被追蹤：

```ts computed-wrong.ts
// 錯：頂層呼叫 lines()，只讀一次，count 永遠是初始值
withComputed(({ lines }) => {
  const n = lines().length;
  return { count: computed(() => n) };
}),

// 對：讀取發生在 computed 的函式裡
withComputed(({ lines }) => ({
  count: computed(() => lines().length),
})),
```

規則與 signals 篇相同：讀取要發生在 `computed`、`effect` 或模板裡才會被追蹤。

## 反例：在 withComputed 裡做副作用

```ts computed-side-effect-wrong.ts
// 錯：computed 裡寫 localStorage／打 log／改其他狀態
withComputed(({ lines }) => ({
  itemCount: computed(() => {
    localStorage.setItem('debug', String(lines().length)); // 副作用
    return lines().reduce((n, l) => n + l.qty, 0);
  }),
})),
```

`computed` 必須是純的。要把狀態同步到外界，用下一章的 `withHooks` + `effect`。

## 命名衝突

狀態欄位、computed、方法共用同一個成員命名空間。不要讓 `withComputed` 回傳一個叫 `lines` 的成員去蓋掉狀態；開發模式會對覆寫提出警告。需要「過濾後的 lines」時，命名成 `visibleLines`／`discountedLines` 一類。

# withHooks 與持久化

重新整理頁面後購物車為什麼會消失、怎麼用 `withHooks` 在 store 建立時載入，並在每次變動後寫回；以及 SSR／測試環境要怎麼避開 `localStorage` 陷阱。

## onInit 載入與寫回

`withHooks` 讓你在 store 建立（`onInit`）與銷毀（`onDestroy`）時執行邏輯。`onInit` 在 Injection Context 內執行，所以可以建立 `effect`（見 {% post_link angular-22-signals 響應式狀態 %}）：

```ts order-cart.store.ts
import { computed, effect } from '@angular/core';
import {
  getState,
  patchState,
  signalStore,
  withComputed,
  withHooks,
  withMethods,
  withState,
} from '@ngrx/signals';
import type { CartLine, Coupon } from './order-model';

export type OrderCartState = {
  lines: readonly CartLine[];
  coupon: Coupon | null;
};

export const initialState: OrderCartState = { lines: [], coupon: null };

const STORAGE_KEY = 'orderdesk.cart.v1';
const FREE_SHIPPING_THRESHOLD = 1000;
const SHIPPING_FEE = 80;

function loadSaved(): OrderCartState | null {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return null;
    const parsed = JSON.parse(raw) as Partial<OrderCartState>;
    if (!Array.isArray(parsed.lines)) return null;
    // 最小形狀檢查：每一列都要有 sku／qty／unitPrice
    const lines = parsed.lines.filter(
      (l): l is CartLine =>
        !!l &&
        typeof l === 'object' &&
        typeof (l as CartLine).sku === 'string' &&
        typeof (l as CartLine).unitPrice === 'number' &&
        typeof (l as CartLine).qty === 'number',
    );
    const coupon =
      parsed.coupon &&
      typeof parsed.coupon === 'object' &&
      typeof parsed.coupon.code === 'string' &&
      typeof parsed.coupon.amountOff === 'number'
        ? parsed.coupon
        : null;
    return { lines, coupon };
  } catch {
    return null; // JSON 壞掉或沒有 localStorage：當作沒存過
  }
}

export const OrderCartStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withComputed(({ lines, coupon }) => {
    const subtotal = computed(() =>
      lines().reduce((s, l) => s + l.unitPrice * l.qty, 0),
    );
    const discount = computed(() =>
      Math.min(coupon()?.amountOff ?? 0, subtotal()),
    );
    const shipping = computed(() =>
      subtotal() === 0 || subtotal() - discount() >= FREE_SHIPPING_THRESHOLD
        ? 0
        : SHIPPING_FEE,
    );
    return {
      subtotal,
      discount,
      shipping,
      itemCount: computed(() => lines().reduce((n, l) => n + l.qty, 0)),
      isEmpty: computed(() => lines().length === 0),
      total: computed(() => subtotal() - discount() + shipping()),
    };
  }),
  withMethods((store) => ({
    add(line: CartLine): void {
      patchState(store, ({ lines }) => ({
        lines: lines.some((l) => l.sku === line.sku)
          ? lines.map((l) =>
              l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l,
            )
          : [...lines, line],
      }));
    },
    setQty(sku: string, qty: number): void {
      patchState(store, ({ lines }) => ({
        lines:
          qty <= 0
            ? lines.filter((l) => l.sku !== sku)
            : lines.map((l) => (l.sku === sku ? { ...l, qty } : l)),
      }));
    },
    remove(sku: string): void {
      patchState(store, ({ lines }) => ({
        lines: lines.filter((l) => l.sku !== sku),
      }));
    },
    applyCoupon(coupon: Coupon): boolean {
      if (store.isEmpty()) return false;
      patchState(store, { coupon });
      return true;
    },
    removeCoupon(): void {
      patchState(store, { coupon: null });
    },
    clear(): void {
      patchState(store, initialState);
    },
  })),
  withHooks({
    onInit(store) {
      const saved = loadSaved();
      if (saved) patchState(store, saved);
      // 讀 getState(store) 就會追蹤整份狀態；任何欄位變動後寫回
      effect(() => {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(getState(store)));
      });
    },
  }),
);
```

**解析**

- store 第一次被注入時（例如頁首徽章渲染），`onInit` 跑一次：讀 `localStorage`、通過檢查才 `patchState`。
- `getState(store)` 回傳目前整份狀態的快照；放進 `effect` 讀取，就追蹤了所有欄位。連續改幾次，`effect` 只看到最後一次合併後的通知節奏（見 signals 篇的 `effect` 執行時機）。
- 儲存的鍵帶 `v1`：日後狀態形狀改了，換 `v2` 就不會把舊資料硬套到新型別。
- 這是 `effect` 該出現的正當位置：把 Angular 之外的世界（`localStorage`）與狀態同步。不要把同樣的 `effect` 寫在三個元件裡。

## 為什麼要驗證

`JSON.parse` 的結果型別是我們用 `as` 斷言出來的，沒有任何檢查。使用者清過一半儲存空間、舊版本留下的資料、或另一個分頁寫了別的格式，都會讓 `lines` 變成非陣列、`unitPrice` 變成字串，然後 `computed` 在算 `reduce` 時炸掉。所以上面做了最小的形狀檢查；欄位更多時，用執行期驗證（TypeScript 系列提過的 `safeParse`）放在這個邊界，而不是散在 store 各處。

{% note warning %}
**SSR 與測試環境沒有 localStorage**
`onInit` 在伺服器端渲染時會丟 `ReferenceError`。要做 SSR 時，把這段包在只在瀏覽器執行的條件（例如 `isPlatformBrowser`）裡，或把儲存抽成可替換的 token。單元測試時，jsdom／瀏覽器模式通常有 `localStorage`，但要記得在每個測試前清空，否則上一個測試存的狀態會被下一個載入。
{% endnote %}

## 錯：在方法裡手動寫 localStorage

```ts persist-in-method-wrong.ts
add(line: CartLine): void {
  patchState(store, ({ lines }) => ({ lines: [...lines, line] }));
  localStorage.setItem(STORAGE_KEY, JSON.stringify(getState(store))); // 每個方法都要記得
}
```

漏改一個方法就會讓磁碟與記憶體不一致。`effect` 的好處是「狀態變了就寫」，與哪個方法觸發無關。

## onDestroy 什麼時候用

購物車是 `providedIn: 'root'`，通常活到應用結束，`onDestroy` 較少用到。路由作用域的草稿 Store 比較常需要：

```ts draft-hooks.sketch.ts
withHooks({
  onInit(store) {
    // 載入草稿…
  },
  onDestroy(store) {
    // 可選：離開路由時清掉 sessionStorage，或留下給下次
  },
}),
```

OrderDesk 的結帳草稿若選擇「離開就丟」，可以在 `onDestroy` 清儲存；若選擇「離開仍保留到送出」，就什麼都不做，讓路由銷毀記憶體狀態即可。

# 在元件與路由中使用

怎麼在模板讀 store、為什麼頁首徽章與購物車頁看到同一份、以及路由層再提供一次會發生什麼事。

## 頁首徽章與購物車頁

四個畫面、同一個 store。先寫兩個最典型的消費者：

```ts cart-badge.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { OrderCartStore } from './order-cart.store';

@Component({
  selector: 'app-cart-badge',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<a routerLink="/cart">購物車（{{ cart.itemCount() }}）</a>`,
})
export class CartBadge {
  protected readonly cart = inject(OrderCartStore);
}
```

```ts cart-page.ts
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { OrderCartStore } from './order-cart.store';

@Component({
  selector: 'app-cart-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @for (l of cart.lines(); track l.sku) {
      <p>
        {{ l.name }}×{{ l.qty }}={{ l.unitPrice * l.qty }}
        <button type="button" (click)="cart.setQty(l.sku, l.qty + 1)">＋</button>
        <button type="button" (click)="cart.setQty(l.sku, l.qty - 1)">－</button>
        <button type="button" (click)="cart.remove(l.sku)">移除</button>
      </p>
    } @empty {
      <p>購物車是空的</p>
    }
    <p>小計{{ cart.subtotal() }}｜折抵{{ cart.discount() }}｜運費{{ cart.shipping() }} </p>
    <strong>總額{{ cart.total() }}</strong>
    <input #code placeholder="折價券代碼" />
    <button type="button" (click)="tryCoupon(code.value)">套用</button>
    @if (couponMessage(); as msg) {
      <p role="alert">{{ msg }}</p>
    }
    <button type="button" (click)="cart.clear()">清空</button>
  `,
})
export class CartPage {
  protected readonly cart = inject(OrderCartStore);
  protected readonly couponMessage = signal<string | null>(null); // 區域 signal

  protected tryCoupon(code: string): void {
    const ok =
    code.trim().toUpperCase() === 'WELCOME100' &&
    this.cart.applyCoupon({ code: 'WELCOME100', amountOff: 100 });
    this.couponMessage.set(ok ? null : '折價券無效，或購物車是空的');
  }
}
```

兩個值得注意的地方：

- 模板讀的是 `cart.itemCount()`、`cart.total()`，與 signals 篇的 `CartStore` 一模一樣。這就是遷移成本低的原因：元件幾乎不用改。
- `couponMessage` 沒有放進 store。它只屬於購物車頁，頁面離開就該忘記；放進 store 會讓全域狀態被畫面細節污染。

商品頁的加入按鈕：

```ts product-card.ts
import { ChangeDetectionStrategy, Component, inject, input } from '@angular/core';
import { OrderCartStore } from './order-cart.store';

@Component({
  selector: 'app-product-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article>
      <h3>{{ name() }}</h3>
      <p>NT${{ unitPrice() }}</p>
      <button type="button" (click)="addToCart()">加入購物車</button>
    </article>
  `,
})
export class ProductCard {
  readonly sku = input.required<string>();
  readonly name = input.required<string>();
  readonly unitPrice = input.required<number>();
  private readonly cart = inject(OrderCartStore);

  protected addToCart(): void {
    this.cart.add({
      sku: this.sku(),
      name: this.name(),
      unitPrice: this.unitPrice(),
      qty: 1,
    });
  }
}
```

## 跨頁面共用的觀察

`providedIn: 'root'` 讓兩個元件拿到同一個實例。用 DevTools 驗證：

- 在商品頁按「加入機械鍵盤」，右上角徽章立即顯示「購物車（1）」，不需要任何事件傳遞。
- 切到購物車頁，明細已有機械鍵盤；按「＋」，徽章同步變成 2（徽章在 app shell 裡，沒有重新渲染頁面，只是它讀的 signal 變了）。
- 重新整理頁面：因為 `withHooks` 載入了 `localStorage`，徽章仍是 2。
- Application 面板（或 Storage）可見 `orderdesk.cart.v1` 的 JSON；手動改壞它再重新整理，應用應回到空車而不是白屏（形狀檢查生效）。

## 路由層再提供一次的陷阱

假設有人為了「購物車頁離開就重置」，在路由上又提供了一次：

```ts app.routes.ts
import type { Routes } from '@angular/router';
import { CartPage } from './cart-page';
import { OrderCartStore } from './order-cart.store';

export const routes: Routes = [
  // 錯：OrderCartStore 已經是 providedIn root，這裡再提供一份
  { path: 'cart', component: CartPage, providers: [OrderCartStore] },
];
```

現象：商品頁（用根層實例）加入的商品，徽章顯示 1，但進到購物車頁看到的是**空的**，因為購物車頁拿到的是路由層新建的第二份；在購物車頁改的數量也不會回到徽章。這跟前面系列提過的 `providers` 優先順序一致（較近的 Injector 先被找到）。修法有兩種，擇一：

- 要全站共用：不要在路由再提供，保持只有 `providedIn: 'root'`。
- 要「離開就重置」的草稿：另外做一個不寫 `providedIn` 的 store（例如 `CheckoutDraftStore`），只在路由的 `providers` 提供；購物車本身維持全域單例。

{% mermaid graph TB %}
ROOT["Root Injector<br/>OrderCartStore 單例"] --> SHELL["App Shell<br/>CartBadge"]
ROOT --> PROD["商品頁"]
ROOT --> CART["購物車頁<br/>（正確：注入 root）"]
ROUTE["Route Injector<br/>又提供一份 OrderCartStore"] -.->|"錯誤路徑"| CART2["購物車頁<br/>看到空的第二份"]
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
class ROOT,SHELL,PROD,CART good
class ROUTE,CART2 bad
{% endmermaid %}

## 模板裡的括號

Signal 在模板裡一定要呼叫。寫成 `{{ cart.total }}` 會把函式本身印出來（或顯示空白／奇怪字串），嚴格模板檢查不一定會擋。統一寫 `{{ cart.total() }}`。

# 測試

怎麼不建元件就測 store 的規則與金額，以及怎麼直接設定狀態。

## 測試設定

store 就是一般可注入類別，用 `TestBed.inject` 取得。`TestBed` 在每個測試之間會重建，所以 `providedIn: 'root'` 的 store 不會跨測試殘留狀態；但 `localStorage` 不屬於 `TestBed`，要自己清：

```ts order-cart.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { getState, patchState } from '@ngrx/signals';
import { unprotected } from '@ngrx/signals/testing';
import { OrderCartStore } from './order-cart.store';

const keyboard = {
  sku: 'KB-01',
  name: '機械鍵盤',
  unitPrice: 2490,
  qty: 1,
};
const pad = {
  sku: 'PAD-01',
  name: '滑鼠墊',
  unitPrice: 350,
  qty: 2,
};
const welcome = { code: 'WELCOME100', amountOff: 100 };

describe('OrderCartStore', () => {
  beforeEach(() => {
    localStorage.clear();
    TestBed.configureTestingModule({});
  });

  it('相同 sku 合併數量，不同 sku 新增一列', () => {
    const cart = TestBed.inject(OrderCartStore);
    cart.add(pad);
    cart.add({ ...pad, qty: 1 });
    cart.add(keyboard);
    expect(cart.lines()).toHaveLength(2);
    expect(cart.itemCount()).toBe(4); // 滑鼠墊 3 + 鍵盤 1
  });

  it('滿 1000 免運、折抵後跌破門檻才收 80', () => {
    const cart = TestBed.inject(OrderCartStore);
    cart.add(keyboard);
    cart.add(pad);
    expect(cart.total()).toBe(3190);

    expect(cart.applyCoupon(welcome)).toBe(true);
    expect(cart.total()).toBe(3090);

    cart.remove('KB-01');
    expect(cart.shipping()).toBe(80);
    expect(cart.total()).toBe(680); // 700 - 100 + 80
  });

  it('空車不能套券；clear 會連券一起重置', () => {
    const cart = TestBed.inject(OrderCartStore);
    expect(cart.applyCoupon(welcome)).toBe(false);

    cart.add(keyboard);
    cart.applyCoupon(welcome);
    cart.clear();
    expect(getState(cart)).toEqual({ lines: [], coupon: null });
  });

  it('移除最後一列後 coupon 仍在，但折抵為 0', () => {
    const cart = TestBed.inject(OrderCartStore);
    cart.add(keyboard);
    cart.applyCoupon(welcome);
    cart.remove('KB-01');
    expect(cart.coupon()?.code).toBe('WELCOME100');
    expect(cart.discount()).toBe(0);
    expect(cart.total()).toBe(0);
  });
});
```

第三個案例是前一篇裂縫一那個「清空後折價券還在」的回歸測試：它斷言整份狀態回到初始值，之後新增欄位時同樣會被涵蓋。第四個案例把「空車不清券」的產品決定釘住，避免之後有人「順手」改成自動清券卻沒更新文件。

## 直接設定狀態

測試金額規則時，不想每次都先呼叫一串方法才走到某個狀態。受保護狀態會擋下 `patchState(store)`，但 `@ngrx/signals/testing` 提供 `unprotected`：

```ts order-cart.store.spec.ts
it('折抵不會超過小計', () => {
  const cart = TestBed.inject(OrderCartStore);
  patchState(unprotected(cart), {
    lines: [{ sku: 'TEA-01', name: '烏龍茶', unitPrice: 50, qty: 1 }],
    coupon: welcome,
  });
  expect(cart.discount()).toBe(50);
  expect(cart.total()).toBe(80); // 50 - 50 + 80
});
```

`unprotected` 只應該出現在測試。正式程式碼需要繞過保護時，應該回頭問：缺的是不是一個具名方法。

## 持久化相關測試

```ts order-cart.persist.spec.ts
it('onInit 會載入合法的 localStorage 快照', () => {
  localStorage.setItem(
  'orderdesk.cart.v1',
  JSON.stringify({
    lines: [keyboard],
    coupon: null,
  }),
  );
  const cart = TestBed.inject(OrderCartStore);
  expect(cart.lines()).toEqual([keyboard]);
  expect(cart.itemCount()).toBe(1);
});

it('壞掉的 JSON 不會讓 store 崩潰', () => {
  localStorage.setItem('orderdesk.cart.v1', '{not-json');
  const cart = TestBed.inject(OrderCartStore);
  expect(getState(cart)).toEqual({ lines: [], coupon: null });
});
```

注意：`providedIn: 'root'` 的 store 在第一次 `inject` 時才跑 `onInit`。若同一個 `TestBed` 裡先 inject 過一次，再改 `localStorage` 不會重跑。上面兩個案例應分開在不同 `it`，並依賴 `beforeEach` 的 `TestBed` 重建（或顯式 `TestBed.resetTestingModule()`）。

# 常見錯誤

寫 store 時最容易踩的幾個坑，以及各自的症狀與修法；前面章節出現過的，這裡只列症狀速查，並補上遷移期特有的問題。

## 讀取與寫入

- **模板忘了括號。** 模板插值寫成 `cart.total` 而漏了括號，畫面顯示的是函式本身而不是金額；嚴格模板檢查不一定會擋。讀 signal 一律要呼叫。
- **原地修改狀態。** `push`、直接給物件屬性賦值：畫面不更新，或在開發模式因凍結而丟錯。更新一律產生新引用。
- **在元件裡直接寫入狀態。** 對 store 呼叫 `patchState` 在受保護狀態下是型別錯誤；不要用 `protectedState: false` 逃避，改成加一個具名方法。
- **欄位只給初始值的一半。** 初始狀態省略的欄位不會有 signal，之後 `patchState` 加進去也追蹤不到；可有可無的欄位用 `null`。
- **用過期快照組新狀態。** 非同步回呼裡用先前讀出的陣列覆蓋；改用函式 updater。

## 組裝與作用域

- **功能順序顛倒。** 症狀是 `Property 'isEmpty' does not exist` 一類的型別錯誤；把要被讀的功能移到前面。
- **根層提供之後又在路由提供一次。** 症狀是畫面間資料不同步、新進頁面看起來是空的；全域狀態只提供一次。
- **把畫面細節塞進全域 store。** `couponMessage`、對話框開關、輸入框字串不要進 store；先問「離開這個畫面還需要它嗎」。
- **成員同名覆寫。** `withComputed` 或 `withMethods` 用了與狀態欄位相同的名字；開發模式會警告，改名。

## 非同步與邊界

- **在方法裡直接訂閱 HTTP 並到處寫入狀態。** 能跑，但取消、重試、競態又回到前面系列的老問題；下一篇用 `rxMethod` 處理。
- **持久化沒有驗證。** `JSON.parse` 的結果要檢查；形狀改了要換儲存鍵版本。
- **讓 store 變成什麼都能放的口袋。** 一個 store 的欄位超過十來個、而且各自有獨立的生命週期，通常是該拆成兩個 store 的訊號。
- **SSR 未守衛 localStorage。** 伺服器渲染白屏或 `ReferenceError`；用平台檢查或抽象儲存。

{% note danger %}
**不要為了省事，把整個應用的狀態放進一個巨大的 store**
SignalStore 的設計是按功能切分、各有各的作用域與生命週期。購物車、結帳草稿、使用者偏好各自一個 store，彼此依賴時用注入，不需要一個「全域根 store」。
{% endnote %}

## 遷移期特有錯誤

- **半套 facade、半套直接改 store。** 有人仍 `inject(OrderCartService)` 且 service 內部又繞過 store 自己持有一份 signal。挑選一個真相來源。
- **測試仍在打舊 service，正式碼已打 store。** 回歸測不到新規則。遷移步驟四完成的記號是測試與模板都改完。
- 把 `unprotected` 複製進正式模組。搜尋 `from '@ngrx/signals/testing'` 應只出現在 `*.spec.ts`。

## 除錯順序建議

當畫面「加了商品但徽章不變」時，依序查：

1. 兩個元件是否注入同一個 token（有沒有路由又提供一次）。
2. 寫入是否走 `cart.add`，而不是某個舊 service。
3. 模板是否寫了 `itemCount()`。
4. `OnPush` 下是否讀的是 signal（是的話應自動更新；若讀的是普通欄位快照就不會）。
5. 開發模式 Console 有沒有深層凍結或成員覆寫警告。

# 完整檔一次對照

散落各節的最終 `OrderCartStore` 再列一次（與 `withHooks` 章相同），方便你一次複製。若與前文有出入，以這份為準。

```ts order-cart.store.ts
import { computed, effect } from '@angular/core';
import {
  getState,
  patchState,
  signalStore,
  withComputed,
  withHooks,
  withMethods,
  withState,
} from '@ngrx/signals';
import type { CartLine, Coupon } from './order-model';

export type OrderCartState = {
  lines: readonly CartLine[];
  coupon: Coupon | null;
};

export const initialState: OrderCartState = { lines: [], coupon: null };

const STORAGE_KEY = 'orderdesk.cart.v1';
const FREE_SHIPPING_THRESHOLD = 1000;
const SHIPPING_FEE = 80;

function loadSaved(): OrderCartState | null {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return null;
    const parsed = JSON.parse(raw) as Partial<OrderCartState>;
    if (!Array.isArray(parsed.lines)) return null;
    const lines = parsed.lines.filter(
      (l): l is CartLine =>
        !!l &&
        typeof l === 'object' &&
        typeof (l as CartLine).sku === 'string' &&
        typeof (l as CartLine).unitPrice === 'number' &&
        typeof (l as CartLine).qty === 'number',
    );
    const coupon =
      parsed.coupon &&
      typeof parsed.coupon === 'object' &&
      typeof parsed.coupon.code === 'string' &&
      typeof parsed.coupon.amountOff === 'number'
        ? parsed.coupon
        : null;
    return { lines, coupon };
  } catch {
    return null;
  }
}

export const OrderCartStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withComputed(({ lines, coupon }) => {
    const subtotal = computed(() =>
      lines().reduce((s, l) => s + l.unitPrice * l.qty, 0),
    );
    const discount = computed(() =>
      Math.min(coupon()?.amountOff ?? 0, subtotal()),
    );
    const shipping = computed(() =>
      subtotal() === 0 || subtotal() - discount() >= FREE_SHIPPING_THRESHOLD
        ? 0
        : SHIPPING_FEE,
    );
    return {
      subtotal,
      discount,
      shipping,
      itemCount: computed(() => lines().reduce((n, l) => n + l.qty, 0)),
      isEmpty: computed(() => lines().length === 0),
      total: computed(() => subtotal() - discount() + shipping()),
    };
  }),
  withMethods((store) => ({
    add(line: CartLine): void {
      patchState(store, ({ lines }) => ({
        lines: lines.some((l) => l.sku === line.sku)
          ? lines.map((l) =>
              l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l,
            )
          : [...lines, line],
      }));
    },
    setQty(sku: string, qty: number): void {
      patchState(store, ({ lines }) => ({
        lines:
          qty <= 0
            ? lines.filter((l) => l.sku !== sku)
            : lines.map((l) => (l.sku === sku ? { ...l, qty } : l)),
      }));
    },
    remove(sku: string): void {
      patchState(store, ({ lines }) => ({
        lines: lines.filter((l) => l.sku !== sku),
      }));
    },
    applyCoupon(coupon: Coupon): boolean {
      if (store.isEmpty()) return false;
      patchState(store, { coupon });
      return true;
    },
    removeCoupon(): void {
      patchState(store, { coupon: null });
    },
    clear(): void {
      patchState(store, initialState);
    },
  })),
  withHooks({
    onInit(store) {
      const saved = loadSaved();
      if (saved) patchState(store, saved);
      effect(() => {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(getState(store)));
      });
    },
  }),
);
```

契約驗收（對第一章的呼叫清單）：

- `add`／`setQty`／`remove`／`applyCoupon`／`removeCoupon`／`clear` 皆存在。
- `itemCount`／`subtotal`／`discount`／`shipping`／`total`／`isEmpty` 皆存在。
- 外部無法 `patchState(cart, …)`。
- 重新整理後明細仍在（瀏覽器環境）。

# 從根層 service 對照搬遷

下面用並排清單，把前一篇第二版 service 的成員對到本篇 store，方便你做實際 PR。

## 狀態欄位

- `lines = signal(...)` → `withState` 的 `lines`；讀取仍 `cart.lines()`。
- `coupon = signal(...)` → `withState` 的 `coupon`。
- `submitting`／`error`／`lastOrderId` → 本篇不搬；下一篇再加。

## 派生

- `itemCount = computed(...)` → `withComputed` 回傳的 `itemCount`。
- `subtotal`／`discount`／`shipping`／`total`／`isEmpty` → 同上。
- 若 service 曾把 `total` 存成可寫 signal → 刪掉，改派生。

## 方法

- `add`／`setQty`／`remove`／`applyCoupon`／`clear` → `withMethods` 同名方法，內文改 `patchState`。
- `submit` → 暫留舊處或下一篇；不要在本篇的 `withMethods` 裡 `subscribe`。

## 建構邏輯

- service 建構子裡讀 `localStorage` → `withHooks.onInit`。
- 各方法末尾寫 `localStorage` → 刪掉，改 `effect` + `getState`。

## 注入點

- `inject(OrderCartService)` → `inject(OrderCartStore)`。
- 模板 `cart.total()` 通常不用改。

搬遷時建議一次只改一個呼叫端目錄（例如先改 `cart/`），跑測試，再改 `products/`，降低 PR 體積與回滾成本。


# 機制深挖：一次 patchState 時發生什麼事

你呼叫 `cart.add(...)` 之後，從方法進到欄位 signal、再到模板更新，中間經過哪些步驟；用來解釋為什麼「同一次 `patchState` 改兩欄」比連續兩次 `set` 安全，以及為什麼原地改陣列會靜默失敗。

## 呼叫鏈

以 `cart.add({ sku: 'KB-01', name: '機械鍵盤', unitPrice: 2490, qty: 1 })` 為例，假設購物車原本是空的：

1. 元件呼叫公開方法 `add`。這是唯一合法的寫入口；元件拿不到可寫的狀態來源。
2. `add` 內部呼叫 `patchState(store, updater)`。`updater` 是函式，收到目前狀態 `{ lines: [], coupon: null }`。
3. `updater` 回傳 `{ lines: [機械鍵盤那一列] }`。`coupon` 未出現在回傳物件裡，維持原值。
4. SignalStore 把回傳的部分狀態合併進內部狀態物件，得到新的整份狀態。
5. 對每個根欄位做 `Object.is` 比較：`lines` 從舊陣列引用變成新陣列引用 → 通知；`coupon` 仍是 `null` → 不通知。
6. 依賴 `lines` 的 `computed`（`itemCount`、`subtotal`、`isEmpty`、`shipping`、`total`…）被標成髒的，下次被讀取時重算。
7. 模板裡讀過這些 computed 的綁定，在下一輪變更偵測（或 signal 通知路徑）更新 DOM：徽章從 0 變成 1。
8. `withHooks` 裡那個讀 `getState(store)` 的 `effect` 也被通知，把新快照寫進 `localStorage`。

若同一次 `patchState` 寫成 `patchState(store, { lines: [], coupon: null })`（例如 `clear`），步驟 5 會對兩個欄位都通知；讀取者不會先看到「lines 空了但 coupon 還在」再看到「coupon 也空了」——因為中間態根本不對外公開。這就是前一篇裂縫一在機制層的解法。

## 對照：兩個獨立 signal.set

```ts two-sets.ts
// 舊 service 風格
this.lines.set([]);
this.coupon.set(null);
```

在 Angular Signals 裡，兩次 `set` 是兩次通知。若中間插入了別的讀取（少見但可能，例如某個 `effect` 很積極），理論上存在「只看到一半」的窗口。更常見的實際危害不是窗口，而是**人忘了寫第二次**——機制無法幫你，因為兩次 `set` 對執行環境來說是兩個合法操作。`patchState` 把「這兩個欄位屬於同一轉換」變成 API 形狀本身。

## 原地修改為什麼失敗

signal 的「有沒有變」看的是引用相等，不是深比較。`lines.push(x)` 之後，`lines` 這個欄位握著的仍是同一個陣列引用，`Object.is(old, new)` 為真，通知被跳過。畫面不更新，computed 不重算，`effect` 不寫盤——整個系統以為沒事。型別上的 `readonly` 與開發模式的深層凍結，都是在更早的階段擋下這條路；但就算兩者都關掉，正確寫法仍然只有「給新引用」。

## 深層 signal 的通知粒度

`shipTo.city` 與 `shipTo.zip` 是不同的深層 signal。只改 `city` 時，只讀 `zip` 的模板不會重繪。這在大表單很有價值，但代價是你必須用不可變方式產生新的 `shipTo` 物件；若你直接 mutate `shipTo` 物件的屬性，連深層 signal 也無法可靠偵測。購物車的 `lines` 是陣列，沒有深層展開，因此「改某一列 qty」一定是新陣列，所有讀 `lines` 的人都會被通知——這是刻意的取捨：明細列數通常不多，細到每一列一個 signal 反而讓 API 變複雜。

# 操作驗收：把契約跑成客服劇本

不靠測試跑綠，用手動操作把第一章的契約驗完；適合你在自己的 `ng serve` 裡對畫面。下列預期結果依本篇機制寫出，請在你的環境確認。

## 劇本一：合併與徽章

1. 開商品頁，連續兩次加入滑鼠墊、一次加入機械鍵盤。
2. 預期徽章顯示 3；進購物車應看到兩列（墊 qty=2、鍵盤 qty=1），不是三列。
3. 若看到三列同 sku，代表有人繞過 `add` 直接改陣列，或舊 service 與 store 各寫各的。

## 劇本二：折抵與運費門檻

1. 目前總額應為 3190（免運）。
2. 套用 `WELCOME100`，總額 3090。
3. 移除鍵盤後：小計 700、折抵 100、運費 80、總額 680。
4. 若移除鍵盤後運費仍是 0，檢查 `shipping` 是否誤用「折抵前小計」當門檻。

## 劇本三：空車與券

1. 繼續把滑鼠墊 qty 減到 0。
2. 預期：空車文案出現、總額 0、但若未按清空，儲存快照裡 `coupon` 可能仍在（本篇產品規則）。
3. 按「清空」後，Application 面板的 `orderdesk.cart.v1` 應為 `{"lines":[],"coupon":null}`（或等價）。

## 劇本四：重新整理

1. 再加入鍵盤，重新整理瀏覽器。
2. 預期徽章仍為 1，購物車頁仍有鍵盤。
3. 若重整後是空的：檢查 `onInit` 是否被 SSR／測試守衛誤關、鍵名是否一致、形狀檢查是否太嚴把合法資料丟光。

## 劇本五：雙實例陷阱

1. 暫時在路由加 `providers: [OrderCartStore]`（刻意做錯）。
2. 商品頁加入後徽章變 1，進 `/cart` 卻是空的。
3. 刪掉路由 `providers` 後恢復正常。這步用來建立「症狀記憶」，比只讀文件印象深。

# 設計決策紀錄

把本篇做過的產品／技術決策集中列出，避免之後重構時只看到程式碼猜意圖。

## 產品決策

- 折抵是固定金額，不是百分比；上限為小計（`Math.min`）。
- 運費以折抵後金額判斷是否滿 1000；空車運費為 0。
- 移除最後一列不清券；只有 `clear`／之後的成功送出會重置。
- 折價券代碼在示範裡寫死 `WELCOME100`；真實專案應打後端驗證券，Store 只存驗過的 `Coupon`。

## 技術決策

- 同步章節不包含 `submitting`／`error`，避免教壞 `subscribe` 寫法。
- `providedIn: 'root'` 給購物車；草稿另開路由作用域 store。
- 持久化放 `withHooks` + `effect`，不放各方法末尾。
- 儲存鍵帶版本號 `v1`。
- 測試用 `unprotected` 設初始態；正式碼保持 `protectedState` 預設。
- `applyCoupon` 回傳 `boolean`，提示文字留在元件。

## 刻意不做

- 不做時間旅行、不做 action 日誌。
- 不做伺服器訂單列表快取。
- 不把 Signal Forms 的輸入流塞進這個 store。
- 不在本篇引入 `signalStoreFeature` 抽共用功能——等你有第二個長得很像的 store 再抽，避免過早抽象。

# 與 signalState 的再對照

既然 `patchState` 都能用，為什麼購物車不留在 `signalState`？把前一篇的分界，用本篇已寫出的 API 再對一次。

`signalState` 適合元件內多欄位；它沒有：

- 可注入的類別與 `providedIn`
- `withMethods` 把規則收斂成 API
- `protectedState` 在型別上擋外部寫入
- `withHooks` 表達建立／銷毀期行為
- `withComputed` 的組裝式派生（你仍可在外面手寫 `computed`，但不會變成 store 成員）

購物車需要跨路由共用、需要受保護寫入口、需要建立時含水合——這三條任一成立，`signalState` 就不夠。反之，列表篩選三個欄位四條都不需要，用 `signalState` 就好。

```ts when-signal-state.ts
// 元件內：夠用
const filter = signalState({ status: 'all', keyword: '', page: 1 });
patchState(filter, { page: 2 });

// 跨路由購物車：不夠用，改 signalStore
const cart = inject(OrderCartStore);
cart.add(line);
```

把「會不會注入」「會不會被別人寫入」「會不會在建立時跟外界同步」三個問題問完，工具就選完了，不需要用「正不正式」當標準。

# 下一步預告

本篇結束後，`OrderCartStore` 已能支撐商品頁、徽章、購物車頁的同步規則與持久化。下一篇會把「送出訂單」接回來：用 `@ngrx/signals/rxjs-interop` 的 `rxMethod` 管理請求生命週期，並用 `withEntities` 處理訂單列表那種集合狀態。讀下一篇前，請確認你能：

- 不看文件寫出 `withState` → `withComputed` → `withMethods` 的順序理由。
- 解釋為什麼 `clear` 要 `patchState(store, initialState)` 而不是連續兩個 `set`。
- 指出路由重複提供 store 的畫面症狀。
- 在測試裡用 `unprotected` 設「一件 50 元 + 折 100」並斷言折抵為 50。

若這四條還要翻本篇目錄才答得出，建議先在自己的專案把完整檔跑起來，再進非同步。

# 教室外的常見問題

實作本篇時最常被問的幾題都不是 API 清單，而是決策與機制的交界。

## 問題一：computed 要寫在 store 裡還是元件裡？

能由 `lines` 與 `coupon` 完全決定、而且不只一個畫面會讀的值，放進 `withComputed`。只服務單一畫面的派生，留在元件。

例子：

- `total`／`itemCount`／`shipping`：徽章與購物車頁都要 → store。
- 「折價券輸入框是否顯示紅框」：只在購物車頁、而且依賴該頁的 `couponMessage` → 元件。
- 「總額是否超過客人預算」：若預算是該頁輸入的區域 signal，派生也留在元件；若預算來自使用者偏好的另一個 store，可以在頁面用兩個 store 的 signal 組 `computed`，不必硬塞進購物車 store。

判斷句：**這個派生值的輸入，是否都已在這個 store 的狀態裡？** 是 → 考慮放進來；否 → 留在組合它的那一層。

把無關的派生塞進 store，會讓 store 的公開表面變髒，也會讓測試為了無關規則而建立一堆狀態。反過來，把 `total` 留在每個元件各自算，會讓運費規則複製出三份——那才是該收進 store 的訊號。

## 問題二：要不要為每個欄位都寫 getter 方法？

不要。SignalStore 已經把狀態欄位暴露成 signal，再包一層 `getLines()` 只是把 `cart.lines()` 改成 `cart.getLines()`，沒有增加封裝。封裝的界線在「能不能寫」，不在「能不能讀」。

該變成方法的是**帶規則的寫入**與**帶步驟的用例**（`add`、`applyCoupon`、`clear`）。純讀取保持 `cart.subtotal()` 即可。若你發現自己在方法裡只寫 `return store.lines()`，刪掉它。

例外是：你想把「讀取＋格式化」組成穩定 API 給非 Angular 呼叫端（極少見）。OrderDesk 沒有這個需求。

## 問題三：initialState 要不要 deep freeze？

NgRx 在開發模式可能已凍結狀態。你自己對 `initialState` 再 `Object.freeze` 可以，但不是必須；更重要的是不要在執行期改 `initialState.lines.push(...)`。把 `initialState` 宣告成 `as const` 滿足的欄位，或保持 `readonly` 陣列型別，通常夠用。`clear` 時傳 `initialState` 進來，依賴的是「這份物件的欄位值是空車」，不是依賴它永遠是同一個引用——`patchState` 會合併值；之後若你改成傳 `{ ...initialState }` 也一樣正確。

## 問題四：為什麼 applyCoupon 不丟錯而回傳 boolean？

因為「空車套券」在 OrderDesk 是可預期的使用者操作，不是程式員犯錯。用例外會逼呼叫端寫 `try/catch`，模板事件處理變醜。回傳 `boolean` 讓頁面決定提示文案，也讓測試可以 `expect(cart.applyCoupon(welcome)).toBe(false)` 不用斷言例外型別。

若你的領域把「重複套用不同券」視為嚴重不變量破壞，可以改丟錯；那是領域選擇。本篇選 boolean，是因為客服後台的券輸入是探索性的，失敗是常態。



# 金額規則的邊界表（清單）

用清單固定運費與折抵的邊界，作為測試與客服說明的共同依據。不用表格，改成「條件 → 結果」清單。

## 折抵

- 無券 → 折抵 0。
- 有券、小計 0 → 折抵 0（`Math.min` 把金額夾住）。
- 有券、小計 50、券面 100 → 折抵 50。
- 有券、小計 3190、券面 100 → 折抵 100。
- 券物件仍在但小計變 0 → 折抵 0，券物件可仍在（本篇產品規則）。

## 運費

- 小計 0 → 運費 0（空車）。
- 折抵後 ≥ 1000 → 運費 0。
- 折抵後 < 1000 且小計 > 0 → 運費 80。
- 注意：門檻看的是「小計 − 折抵」，不是折抵前小計。

## 總額

- 總額 = 小計 − 折抵 + 運費。
- 不會出現負總額：因為折抵被小計夾住，運費在空車時為 0。
- 若未來加入「運費券」或「百分比券」，先改純函式再接 `withComputed`，不要在模板裡算。

## 與手算案例對照

- 鍵盤 2490 + 墊 700 = 3190；無券；運費 0；總額 3190。
- 同上 + 券 100；總額 3090。
- 僅墊 700 + 券 100；運費 80；總額 680。
- 僅墊 1050 + 券 100；折抵後 950；運費 80；總額 1030。
- 茶 50 + 券 100；折抵 50；運費 80；總額 80。

把這份清單貼進 PR 或客服 FAQ 都可以；Store 只是把同一份規則編成 `computed`，不是另一套數學。

# 水合失敗時的使用者可見行為

`localStorage` 壞掉時，畫面應該長什麼樣子？為什麼「安靜地回到空車」比「丟錯讓應用崩潰」更適合 OrderDesk？

客服的瀏覽器可能被擴充功能清過儲存、可能有舊版 `v0` 鍵殘留、也可能手動改過 Application 面板。`loadSaved` 回傳 `null` 時，store 保持 `initialState`：

- 徽章顯示 0。
- 購物車頁顯示空車文案。
- Console 不應出現未捕捉例外（`try/catch` 吃掉 `JSON.parse` 錯誤）。
- 下一次成功的 `add` 會寫出合法的 `v1` 快照，覆蓋壞資料。

若你選擇在壞資料時 `console.warn`，可以，但不要 `throw` 到模板層。後台工具的原則是：資料壞了就回到安全預設，並讓生意繼續進行；把損壞細節留給遙測，而不是留給客服看白屏。

相對地，**型別錯誤與受保護狀態違規**應該在開發期盡早爆——那是程式員路徑，不是資料路徑。兩種失敗的處理溫度不同：資料失敗要溫柔，程式失敗要嚴厲。



# 寫給未來的自己：改運費規則時改哪裡

半年後產品說「折抵後滿 1500 才免運，運費改 100」。你應該只動兩處常數，測試案例的期望值，以及客服 FAQ——不該動元件。

```ts shipping-constants.ts
const FREE_SHIPPING_THRESHOLD = 1500;
const SHIPPING_FEE = 100;
```

若你發現自己還要改三個元件模板裡的魔術數字，代表規則當時沒有收進 `withComputed`，或有人在模板重算總額。本篇把常數放在 store 檔頂層，就是為了讓「改規則」有單一入口。

同樣地，若未來折價券改成百分比，請先抽出純函式（例如 `couponDiscount(coupon, subtotal)`），在 `withComputed` 裡呼叫它，並為純函式單寫測試。不要在 `computed` 裡堆 `switch` 到看不清；也不要讓元件知道百分比怎麼算。

Store 的長期價值，有一半是「規則有地方住」；另一半才是受保護寫入口。兩半都在，購物車才不會在第三個需求進來時散掉。

# 與 DevTools 對照的觀察清單

下面列出你在瀏覽器裡可以親自核對的觀察點，對齊本篇各章的機制說明。

## Elements／畫面上

- 徽章文字是否隨 `add`／`setQty` 即時變。
- 空車時 `@empty` 區塊是否出現。
- 套券失敗時，`role="alert"` 的提示是否出現且不進 store。

## Console

- 受保護狀態下，若你暫時寫出 `patchState(cart, …)`，應是編譯期錯誤，通常還跑不到 Console。
- 開發模式若原地 `push`，可能看到凍結相關的 `TypeError`（依版本與設定）。
- 不應看到未捕捉的 `JSON.parse` 錯誤（水合失敗被吃掉）。

## Application／Storage

- 鍵名 `orderdesk.cart.v1`。
- 值為可 `JSON.parse` 的物件，含 `lines` 陣列與 `coupon`。
- 手動改成非法 JSON 後重整，應用回到空車。

## Angular DevTools（若有安裝）

- 注入樹中 `OrderCartStore` 應只有一份（root）。
- 若路由錯誤提供，會看到第二份實例——與畫面「徽章有、購物車空」對得上。

把這份清單當驗收，不當作玄學；每一條都能對回本篇某一章的機制說明。


# 結語：同步契約交出去之後

到這裡，`OrderCartStore` 的同步契約已經可以交進主分支：狀態形狀穩定、寫入口受保護、金額可測、重整後可還原。元件讀法與 signals 篇幾乎相同，遷移成本被壓在「改 inject 目標」而不是「重寫畫面」。

你刻意還沒做的事同樣重要：

- 還沒在 store 方法裡 `subscribe` HTTP。
- 還沒把 `submitting`／`error` 塞進狀態。
- 還沒把列表實體化。

這三件留給下一篇，是為了讓第一個 PR 的 diff 好審、出 bug 時好定位。同步規則若在這一層就寫歪，非同步只會把歪的規則放大。先讓 `add`／`clear`／`total` 無懈可擊，再讓 `submit` 進場。

若你現在就急著把送出接上，至少遵守一條臨時紀律：成功與失敗路徑都只呼叫 store 的一次性轉換方法，不要在訂閱回呼裡連續改三個 signal——即使那些 signal 還活在舊 service 裡。這條紀律是前一篇裂縫一的消毒，也是本篇 `patchState` 教完之後最小的實踐。



# 版本與官方文件

下面收官方入口，方便回查 22.0.1 各 API 的現況。

SignalStore 不是瀏覽器功能，沒有 caniuse 資料；可用與否取決於 Angular 與 `@ngrx/signals` 的版本。本篇用到的 API 中，`signalStore`、`withState`、`withComputed`、`withMethods`、`withHooks`、`patchState`、`getState` 屬於核心；`protectedState` 預設行為與 `unprotected`（測試）自 v18 起是穩定方向，細節以 22.0.1 的官方文件為準。網址與章節名稱可能隨版本調整，找不到時從 ngrx.io 的 SignalStore 目錄進入。

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store %}
`signalStore` 的整體介紹，以及 `withState`、`withComputed`、`withMethods` 的用法。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store/lifecycle-hooks %}
`withHooks` 的 `onInit`／`onDestroy`。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-state %}
`signalState` 與 `patchState`、`getState`。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store/testing %}
測試輔助（含 `unprotected`）的說明入口；若目錄調整，從 SignalStore 指南側欄找 Testing。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/di %}
提供範圍與 Injector 階層，store 的 `providedIn` 與 `providers` 遵守同一套規則。
{% endblockquote %}

{% blockquote npm https://www.npmjs.com/package/@ngrx/signals %}
`@ngrx/signals` 22.0.1 的發布與 peer 依賴。
{% endblockquote %}

## 自己專案怎麼核對

範例貼進專案後，建議對這幾點：`TestBed` 是否綠燈、開發模式對原地修改的凍結錯誤措辭、以及 SSR 下讀寫 `localStorage` 的行為。精確訊息與堆疊以你的專案為準。

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## 目標與安裝

- 訊號儲存庫（SignalStore，`signalStore`）
- 初始狀態（initial state，`withState`）
- 計算屬性功能（`withComputed`）
- 方法功能（`withMethods`）
- 生命週期掛鉤功能（`withHooks`）
- 套件子路徑（secondary entry point）
- 契約（contract；呼叫端可依賴的成員清單）

## signalStore 與 withState

- 受保護狀態（protected state，`protectedState`）
- 可序列化（serializable）
- 深層訊號（deep signal，`DeepSignal`）
- 提供範圍（provider scope）
- 單例（singleton）
- 私有狀態切片（private state slice）
- 樹搖（tree-shaking）

## withMethods 與 patchState

- 部分更新（partial update，`patchState`）
- 更新函式（updater）
- 狀態轉換（state transition）
- 不可變更新（immutable update）
- 引用（reference）
- 深層凍結（deep freeze）
- 過期閉包（stale closure）
- 私有方法（private method）

## withComputed

- 派生狀態（derived state）
- 惰性求值（lazy evaluation）
- 功能順序（feature order）
- 副作用（side effect）
- 成員命名空間（member namespace）

## withHooks 與持久化

- 初始化掛鉤（`onInit`）
- 銷毀掛鉤（`onDestroy`）
- 狀態快照（state snapshot，`getState`）
- 執行期驗證（runtime validation）
- 伺服端渲染（server-side rendering，SSR）
- 儲存鍵版本（storage key versioning）

## 在元件與路由中使用

- 注入（injection，`inject`）
- 路由層提供者（route-level providers）
- 區域狀態（local state）
- 變更偵測策略（change detection strategy，`OnPush`）

## 測試

- 測試床（`TestBed`）
- 回歸測試（regression test）
- 解除保護（`unprotected`）
- 狀態快照斷言（state snapshot assertion）

## 常見錯誤

- 寫入面（write surface）
- 門面（facade）

## 從根層 service 對照搬遷

- 遷移（migration）
- 單一真相來源（single source of truth）

## 完整檔一次對照

- 契約驗收（contract acceptance）

## 機制深挖：一次 patchState 時發生什麼事

- 通知（notification）
- 引用相等（reference equality，`Object.is`）
- 髒標記（dirty marking）

## 操作驗收：把契約跑成客服劇本

- 手動驗收劇本（manual acceptance script）
- 雙實例（duplicate instance）

## 設計決策紀錄

- 產品決策（product decision）
- 技術決策（technical decision）
- 過早抽象（premature abstraction）

## 與 signalState 的再對照

- 訊號狀態（`signalState`）
- 可注入性（injectability）

## 下一步預告

- 響應式方法（`rxMethod`）
- 實體功能（`withEntities`）

## 教室外的常見問題

- 派生放置層（derived-value placement）
- 讀取封裝（read encapsulation）
- 領域失敗（domain failure vs programmer error）

## 金額規則的邊界表（清單）

- 折抵上限（discount cap）
- 運費門檻（shipping threshold）

## 水合失敗時的使用者可見行為

- 水合（hydration；此處指從 localStorage 還原）
- 安全預設（safe default）
- 遙測（telemetry）

## 結語：同步契約交出去之後

- 同步契約（synchronous contract）
- 臨時紀律（interim discipline）

## 寫給未來的自己：改運費規則時改哪裡

- 規則單一入口（single rule entry）

## 與 DevTools 對照的觀察清單

- 觀察點（observation point）
