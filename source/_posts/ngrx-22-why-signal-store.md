---
title: 'NgRx 22.0.1 選型入門：區域 signal、signalState 與 SignalStore'
categories:
  - 前端
  - Angular
tag:
  - NgRx
  - Angular
date: 2027-03-13 12:00:00
updated: 2027-03-13 12:00:00
---

![](assets/images/banner/angular.png)

讀完 Angular 22 與 RxJS 7 兩個系列後，OrderDesk 的購物車與訂單列表已經能用 signal 與 `HttpClient` 跑起來。接下來要判斷的是：什麼時候「根層 service 加幾個 signal」不夠用，必須換成 NgRx SignalStore。

閱讀順序：區域 signal 與跨頁面狀態的分界 → 根層 service 撐得住與撐不住的地方（同一份購物車重現三道裂縫）→ SignalStore 補上的是什麼、不是什麼 → 什麼時候值得引入 → 版本與官方文件 → 名詞。

<!-- more -->

本篇鎖定 `@ngrx/signals` 22.0.1，搭配 Angular 22.2.7 與 RxJS 7.8.2。主線只談 SignalStore；經典的 NgRx Store／Effects（actions、reducers、selectors）不是這個系列的主線，只在決策章當對照。前置文章：{% post_link angular-22-signals 響應式狀態 %}（`signal`、`computed`、`effect`）、{% post_link angular-22-di 依賴注入 %}（service 作用域）、{% post_link angular-22-http HTTP 入門 %}（`OrderService`）、{% post_link rxjs-7-angular RxJS 與 Angular 應用 %}（Signals 與 RxJS 的邊界）。下一篇 {% post_link ngrx-22-signal-store-basics 基礎：signalStore、withState、withMethods 與 withComputed %} 才動手建 `OrderCartStore`；這篇只決定「要不要」。

{% note info %}
**範例怎麼讀**
有檔名的區塊可存成同名檔，假設 standalone 元件與 `strict` 設定，路徑以 `src/app/` 為根；`OrderService`、`CartLine` 等沿用前面系列。API 對齊 ngrx.io 的 SignalStore 指南與 `@ngrx/signals` 22.0.1（peer 依賴見 npm 套件頁）。文中的 Console 現象、畫面行為與金額數字依 Angular DI、Signals 語意與手算；請在自己的專案用 CLI／DevTools 核對細節。「該不該引入」的門檻是經驗法則，不是官方規定。模板的雙花括號只出現在程式碼圍欄內，避免 Hexo 吃掉插值。
{% endnote %}

本篇補充的型別，其餘（`Order`、`OrderItem`、`CreateOrderRequest`、`CartLine`）來自前面系列：

```ts order-model.ts
// 前面系列已有：OrderStatus、OrderItem、Order、CreateOrderRequest、CartLine
// 本篇新增：折價券（固定折抵金額）
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface CartLine {
  readonly sku: string;
  readonly name: string;
  readonly unitPrice: number;
  readonly qty: number;
}

export interface Coupon {
  readonly code: string;
  readonly amountOff: number; // 固定折抵，單位：元
}

export interface OrderItem {
  readonly sku: string;
  readonly name: string;
  readonly price: number;
  readonly qty: number;
}

export interface CreateOrderRequest {
  readonly items: readonly OrderItem[];
  readonly couponCode?: string;
}

export interface Order {
  readonly id: string;
  readonly status: OrderStatus;
  readonly items: readonly OrderItem[];
  readonly total: number;
  readonly placedAt: string; // ISO 字串
}
```

OrderDesk 客服後台的場景從頭貫穿全文：客服在商品頁幫客人加品項，頁首徽章要即時顯示件數，購物車頁要改數量、套折價券、送出訂單，下單成功後訂單列表要出現新單。四個畫面、同一份狀態——這份狀態要不要升級成 Store，就是接下來要決定的事。

# 區域 signal 與跨頁面狀態的分界

哪些狀態根本不需要 Store；狀態被第二個畫面讀到的那一刻，問題從哪裡開始變質；以及在「還沒跨頁面」之前，還有哪些比 Store 更輕的工具。

## 區域 signal 夠用的情境

訂單列表上方的篩選列有三個欄位：狀態、關鍵字、頁碼。它們只活在這個元件裡，離開列表頁就應該忘記，下次回來預設值重來。這種狀態用元件自己的 signal 就是最短的寫法：

```ts order-filter-bar.ts
import { ChangeDetectionStrategy, Component, computed, output, signal } from '@angular/core';
import type { OrderStatus } from './order-model';

export interface OrderQuery {
  status: OrderStatus | 'all';
  keyword: string;
  page: number;
}

@Component({
  selector: 'app-order-filter-bar',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label>
      關鍵字
      <input
    [value]="keyword()"
    (input)="setKeyword($any($event.target).value)"
    placeholder="例如：陳怡君"
    />
    </label>
    <label>
      狀態
      <select [value]="status()" (change)="setStatus($any($event.target).value)">
        <option value="all">全部</option>
        <option value="placed">已下單</option>
        <option value="shipped">已出貨</option>
        <option value="cancelled">已取消</option>
      </select>
    </label>
    <button type="button" (click)="nextPage()">下一頁（目前第{{ page() }}頁）</button>
    <p>目前查詢：{{ query().status }}／「{{ query().keyword }}」／第{{ query().page }}頁</p>
  `,
})
export class OrderFilterBar {
  protected readonly status = signal<OrderStatus | 'all'>('all');
  protected readonly keyword = signal('');
  protected readonly page = signal(1);

  // 讓父層訂閱：三個 signal 合成一個查詢物件
  readonly query = computed<OrderQuery>(() => ({
    status: this.status(),
    keyword: this.keyword(),
    page: this.page(),
  }));
  readonly queryChange = output<OrderQuery>();

  protected setKeyword(v: string): void {
    this.keyword.set(v);
    this.page.set(1); // 關鍵字變了，頁碼回到第一頁
    this.queryChange.emit(this.query());
  }

  protected setStatus(v: OrderStatus | 'all'): void {
    this.status.set(v);
    this.page.set(1);
    this.queryChange.emit(this.query());
  }

  protected nextPage(): void {
    this.page.update((p) => p + 1);
    this.queryChange.emit(this.query());
  }
}
```

**解析**

- 三個來源 signal 都是元件欄位；元件銷毀時它們一併消失，不需要任何「離開頁面清狀態」的程式。
- `query` 是 `computed`，不是另外存一份再同步。改 `keyword` 時順便把 `page` 設回 1，是業務規則寫在寫入方法裡，不是寫在 `computed` 裡。
- `queryChange` 用 `output` 把查詢丟給父層（列表頁）。父層負責拿查詢去呼叫 HTTP；篩選列自己不知道訂單長什麼樣子。這是「區域狀態」與「伺服器資料」的分界：篩選條件是前端擁有的，訂單清單是後端擁有的。

這份寫法沒有任何需要改進的地方。判斷標準是「誰會讀這份狀態」：

- 只有這個元件與它的子樹會讀 → 區域 signal，放在元件欄位。
- 離開畫面就該重置 → 區域 signal；元件銷毀，狀態自動消失。
- 另一個畫面也想知道（例如網址要能分享篩選條件）→ 先想能不能放進網址的 query params（{% post_link angular-22-routing 路由 %}），而不是先想 Store。
- 對話框開／關、表格某一列展開、輸入框暫存字串 → 全部都是區域 signal。

{% note success %}
**先問「離開這個畫面還需要它嗎」**
答案若是「不需要」，就不要把它放進任何 service 或 Store。把畫面細節提升到全域，之後每一個讀取者都要學會忽略那些與自己無關的欄位，成本遠大於在元件裡多宣告幾個 signal。
{% endnote %}

## 元件內多欄位：signalState 就夠了

元件內的 signal 變多、又想「一次更新多個欄位」時，還有一個比 Store 輕的工具：`signalState`。它同樣來自 `@ngrx/signals`，但只是把一個物件變成「每個欄位一個 signal」，加上 `patchState` 一次改多個欄位，沒有 service、沒有 DI、沒有方法封裝。

```ts order-filter-state.ts
import { patchState, signalState } from '@ngrx/signals';
import type { OrderQuery } from './order-filter-bar';

// 元件欄位：把三個獨立 signal 收成一份物件狀態
const state = signalState<OrderQuery>({ status: 'all', keyword: '', page: 1 });

// 每個欄位自己是一個 signal
state.status(); // 'all'
state.keyword(); // ''
state.page(); // 1

// 一次改兩個欄位：關鍵字變了，頁碼回到 1
patchState(state, { keyword: '陳', page: 1 });

// 函式形式：依賴目前狀態
patchState(state, (s) => ({ page: s.page + 1 }));
```

把它接進篩選列元件時，寫入方法變短，但元件邊界沒變：

```ts order-filter-bar-signal-state.ts
import { ChangeDetectionStrategy, Component, computed, output } from '@angular/core';
import { patchState, signalState } from '@ngrx/signals';
import type { OrderQuery } from './order-filter-bar';
import type { OrderStatus } from './order-model';

@Component({
  selector: 'app-order-filter-bar-ss',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input [value]="state.keyword()" (input)="setKeyword($any($event.target).value)" />
    <select [value]="state.status()" (change)="setStatus($any($event.target).value)">
      <option value="all">全部</option>
      <option value="placed">已下單</option>
    </select>
    <button type="button" (click)="nextPage()">第{{ state.page() }}頁</button>
  `,
})
export class OrderFilterBarSignalState {
  protected readonly state = signalState<OrderQuery>({ status: 'all', keyword: '', page: 1 });
  readonly query = computed(() => ({
    status: this.state.status(),
    keyword: this.state.keyword(),
    page: this.state.page(),
  }));
  readonly queryChange = output<OrderQuery>();

  protected setKeyword(v: string): void {
    patchState(this.state, { keyword: v, page: 1 });
    this.queryChange.emit(this.query());
  }

  protected setStatus(v: OrderStatus | 'all'): void {
    patchState(this.state, { status: v, page: 1 });
    this.queryChange.emit(this.query());
  }

  protected nextPage(): void {
    patchState(this.state, (s) => ({ page: s.page + 1 }));
    this.queryChange.emit(this.query());
  }
}
```

**解析**

- `signalState` 解決的是「元件裡欄位太多、想一次改兩個」的樣板問題，不是「跨畫面共用」的問題。
- 它沒有 `withMethods`、沒有受保護狀態、沒有生命週期掛鉤。誰拿到 `state` 誰就能 `patchState`。
- 到這裡為止，都還不需要 Store。把篩選列換成 SignalStore 是淨損失：多學一套 API、多一個依賴，沒有解決任何你遇過的問題。

## 錯：為了「以後可能跨頁面」先做成 Store

下面這種寫法在程式碼審查裡很常見——「反正以後頁首也要顯示目前篩選條件，先做成 Store 比較好」：

```ts order-filter.store.ts
// 錯：篩選條件只活在列表頁，卻做成全站單例 Store
import { signalStore, withState } from '@ngrx/signals';
import type { OrderQuery } from './order-filter-bar';

export const OrderFilterStore = signalStore(
  { providedIn: 'root' },
  withState<OrderQuery>({ status: 'all', keyword: '', page: 1 }),
);
```

**解析：為什麼這是錯的**

- 客服從列表頁打了關鍵字「陳」、翻到第 3 頁，再去商品頁幫客人加品項，再回到列表頁——若篩選在 root Store，關鍵字與頁碼還在；若篩選是區域 signal，會回到預設。兩種行為哪一種「對」取決於產品，但預設做成 root Store 等於**預設選擇了跨頁面記得**，而且沒有人明確做過這個決定。
- 頁首若真的要顯示「目前篩選」，那是新需求，到時候再決定：放進網址、放進列表路由的 `providers`、或真的升級成 Store。提前抽象沒有降低成本，只是把「忘記重置」變成預設行為。
- 勉強版：不寫 `providedIn: 'root'`，把 Store 放在列表路由的 `providers`。離開路由就銷毀，行為接近區域狀態，但你仍多付了一套 Store API 的認知成本。正確版仍是元件內 signal 或 `signalState`。

## 狀態被第二個畫面讀到之後

OrderDesk 的購物車不是篩選列。客服在商品頁按「加入」、頁首的徽章要即時顯示件數、購物車頁要列明細與運費、下單成功後訂單列表要多出一筆。四個畫面、同一份狀態：

{% mermaid graph LR %}
P1["商品頁<br/>加入購物車"] --> S["購物車狀態<br/>明細、折價券、<br/>送出中、錯誤"]
P2["頁首徽章<br/>顯示件數"] --> S
P3["購物車頁<br/>改數量、套券、送出"] --> S
P4["訂單列表<br/>下單後要出現新單"] --> S
classDef shared fill:#fff3cd,stroke:#664d03,color:#664d03
class S shared
{% endmermaid %}

這張圖沒有指出任何錯誤，只指出一件事：現在有四個讀寫者，而且它們不在同一個元件樹裡，沒辦法用 `input`／`output` 傳遞。狀態必須住在元件之外。

## 錯：用 input／output 硬傳跨路由

有人會想「父層 App 握住購物車，往下傳」：

```ts app-shell-wrong.ts
// 錯：想用 input／output 把購物車穿過路由出口
import { Component, signal } from '@angular/core';
import type { CartLine } from './order-model';

@Component({
  selector: 'app-root-wrong',
  template: `
    <app-header [itemCount]="itemCount()" />
    <!-- RouterOutlet 裡的商品頁、購物車頁怎麼拿到 add／setQty？ -->
    <router-outlet />
  `,
})
export class AppShellWrong {
  readonly lines = signal<readonly CartLine[]>([]);
  readonly itemCount = () => this.lines().reduce((n, l) => n + l.qty, 0);
}
```

**解析**

- `RouterOutlet` 啟動的是路由設定的元件，不是你在模板裡寫死的子元件。你沒辦法在 `app-root` 模板上對「目前路由元件」寫 `[lines]="lines()"`，除非額外做一套「路由資料／服務定位」機制。
- 即使硬用一個「中介元件」包住某個子路由，頁首徽章與購物車頁仍可能在樹的不同分支。跨路由共用本來就不是 `input`／`output` 的工作。
- 正確方向在 {% post_link angular-22-di 依賴注入 %}：放進 `providedIn: 'root'` 的 service。到這一步，區域 signal 的規則不變，只是寫入口從「元件欄位」變成「單例 service 欄位」。

下一章先把這個做法的第一版跑起來，再看它在哪裡開始出問題。

# 根層 service 加 signal 能撐到哪裡

{% post_link angular-22-signals signals 篇 %} 的 `CartStore` 風格在什麼規模下運作良好；加入「送出中、錯誤、折價券、下單後通知列表」之後，三道裂縫各自長什麼樣子；以及這三道裂縫為什麼是同一件事的不同表面。

## 第一版：只有明細與金額

第一版就是 signals 篇的精神：私有可寫 signal、對外唯讀、金額全是 `computed`，寫入只有具名方法。下面用 OrderDesk 的命名重寫一版，方便後面對照：

```ts order-cart.service.v1.ts
import { Injectable, computed, signal } from '@angular/core';
import type { CartLine, Coupon } from './order-model';

const FREE_SHIPPING_THRESHOLD = 1000;
const SHIPPING_FEE = 80;

@Injectable({ providedIn: 'root' })
export class OrderCartServiceV1 {
  private readonly _lines = signal<readonly CartLine[]>([]);
  private readonly _coupon = signal<Coupon | null>(null);

  readonly lines = this._lines.asReadonly();
  readonly coupon = this._coupon.asReadonly();

  readonly itemCount = computed(() => this._lines().reduce((n, l) => n + l.qty, 0));
  readonly subtotal = computed(() =>
  this._lines().reduce((s, l) => s + l.unitPrice * l.qty, 0),
  );
  readonly discount = computed(() =>
  Math.min(this._coupon()?.amountOff ?? 0, this.subtotal()),
  );
  readonly shipping = computed(() => {
    const after = this.subtotal() - this.discount();
    return this.subtotal() === 0 || after >= FREE_SHIPPING_THRESHOLD ? 0 : SHIPPING_FEE;
  });
  readonly total = computed(() => this.subtotal() - this.discount() + this.shipping());
  readonly isEmpty = computed(() => this._lines().length === 0);

  add(line: CartLine): void {
    this._lines.update((lines) =>
    lines.some((l) => l.sku === line.sku)
    ? lines.map((l) => (l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l))
    : [...lines, line],
    );
  }

  setQty(sku: string, qty: number): void {
    this._lines.update((lines) =>
    qty <= 0
    ? lines.filter((l) => l.sku !== sku)
    : lines.map((l) => (l.sku === sku ? { ...l, qty } : l)),
    );
  }

  remove(sku: string): void {
    this.setQty(sku, 0);
  }

  applyCoupon(coupon: Coupon): boolean {
    if (this.isEmpty()) return false;
    this._coupon.set(coupon);
    return true;
  }

  clear(): void {
    this._lines.set([]);
    this._coupon.set(null);
  }
}
```

頁首徽章與商品頁怎麼用：

```ts cart-badge.v1.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { OrderCartServiceV1 } from './order-cart.service.v1';

@Component({
  selector: 'app-cart-badge',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<a routerLink="/cart">購物車（{{ cart.itemCount() }}）</a>`,
})
export class CartBadgeV1 {
  protected readonly cart = inject(OrderCartServiceV1);
}
```

```ts product-card.v1.ts
import { ChangeDetectionStrategy, Component, inject, input } from '@angular/core';
import { OrderCartServiceV1 } from './order-cart.service.v1';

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
export class ProductCardV1 {
  readonly sku = input.required<string>();
  readonly name = input.required<string>();
  readonly unitPrice = input.required<number>();
  private readonly cart = inject(OrderCartServiceV1);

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

**解析：這個階段為什麼夠用**

- 一個（其實是兩個）來源 signal 加一組 `computed`，狀態只有一份真相，沒有可變欄位，也沒有手動同步。
- 頁首徽章讀 `cart.itemCount()`、購物車頁讀 `cart.total()`，兩邊永遠一致，因為讀的是同一份單例。
- 寫入口收斂在具名方法；`asReadonly()` 擋掉元件直接 `set`。
- 測試只要 `TestBed.inject(OrderCartServiceV1)`，不需要建立元件。

用一組手算驗證金額規則（與下一篇 Store 版會對同一組數字）：

- 加入機械鍵盤（`KB-01`，2490）× 1、滑鼠墊（`PAD-01`，350）× 2 → 件數 3、小計 3190、折抵 0、運費 0、總額 3190（滿 1000 免運）。
- 套用 `WELCOME100`（折 100）→ 總額 3090。
- 移除鍵盤 → 小計 700、折抵 100、運費 80、總額 680（折抵後 600 未達免運）。

只要需求停在這裡，換成 SignalStore 是淨損失：多學一套 API、多一個依賴，沒有解決任何你遇過的問題。第一版的結論不是「永遠不要 Store」，而是「還沒痛就不要換」。

## 加上送出流程之後：第二版長出來

兩週後需求來了：購物車要能顯示「送出中」、失敗要顯示錯誤、成功後要清空購物車並通知訂單列表重新載入。第二版很自然地長成這樣——注意它仍是「根層 service 加 signal」，沒有引入任何 NgRx：

```ts order-cart.service.ts
import { Injectable, computed, inject, signal } from '@angular/core';
import type { CartLine, Coupon, CreateOrderRequest, Order, OrderItem } from './order-model';
import { OrderListService } from './order-list.service';
import { OrderService } from './order.service';

const FREE_SHIPPING_THRESHOLD = 1000;
const SHIPPING_FEE = 80;

const toOrderItem = (l: CartLine): OrderItem => ({
  sku: l.sku,
  name: l.name,
  price: l.unitPrice,
  qty: l.qty,
});

@Injectable({ providedIn: 'root' })
export class OrderCartService {
  private readonly orders = inject(OrderService);
  private readonly orderList = inject(OrderListService); // 下單成功後要通知列表重載

  readonly lines = signal<readonly CartLine[]>([]);
  readonly coupon = signal<Coupon | null>(null);
  readonly submitting = signal(false);
  readonly error = signal<string | null>(null);
  readonly lastOrderId = signal<string | null>(null);

  readonly itemCount = computed(() => this.lines().reduce((n, l) => n + l.qty, 0));
  readonly subtotal = computed(() =>
  this.lines().reduce((s, l) => s + l.unitPrice * l.qty, 0),
  );
  readonly discount = computed(() =>
  Math.min(this.coupon()?.amountOff ?? 0, this.subtotal()),
  );
  readonly shipping = computed(() => {
    const after = this.subtotal() - this.discount();
    return this.subtotal() === 0 || after >= FREE_SHIPPING_THRESHOLD ? 0 : SHIPPING_FEE;
  });
  readonly total = computed(() => this.subtotal() - this.discount() + this.shipping());
  readonly isEmpty = computed(() => this.lines().length === 0);

  add(line: CartLine): void {
    this.lines.update((lines) =>
    lines.some((l) => l.sku === line.sku)
    ? lines.map((l) => (l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l))
    : [...lines, line],
    );
  }

  setQty(sku: string, qty: number): void {
    this.lines.update((lines) =>
    qty <= 0
    ? lines.filter((l) => l.sku !== sku)
    : lines.map((l) => (l.sku === sku ? { ...l, qty } : l)),
    );
  }

  remove(sku: string): void {
    this.setQty(sku, 0);
  }

  applyCoupon(coupon: Coupon): boolean {
    if (this.isEmpty()) return false;
    this.coupon.set(coupon);
    return true;
  }

  removeCoupon(): void {
    this.coupon.set(null);
  }

  clear(): void {
    this.lines.set([]);
    this.coupon.set(null);
  }

  submit(): void {
    if (this.isEmpty() || this.submitting()) return;
    this.submitting.set(true);
    // 注意：這裡刻意沒有清 error——裂縫一會用到
    const body: CreateOrderRequest = {
      items: this.lines().map(toOrderItem),
      couponCode: this.coupon()?.code,
    };
    this.orders.create(body).subscribe({
      next: (o: Order) => {
        this.submitting.set(false);
        this.lastOrderId.set(o.id);
        this.lines.set([]);
        // 注意：這裡刻意沒有清 coupon——裂縫一會用到
        this.orderList.reload();
      },
      error: () => {
        this.submitting.set(false);
        this.error.set('下單失敗，請稍後再試');
      },
    });
  }
}
```

對應的 HTTP 與列表 service 骨架（後面裂縫二會改它）：

```ts order.service.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import type { Observable } from 'rxjs';
import type { CreateOrderRequest, Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderService {
  private readonly http = inject(HttpClient);
  create(body: CreateOrderRequest): Observable<Order> {
    return this.http.post<Order>('/api/orders', body);
  }
}
```

```ts order-list.service.ts
import { Injectable, signal } from '@angular/core';
import type { Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderListService {
  readonly orders = signal<readonly Order[]>([]);
  readonly loading = signal(false);

  reload(): void {
    // 真實專案會呼叫 OrderService.list()；這裡只保留形狀
    this.loading.set(true);
    // …訂閱後 set(orders)、loading.set(false)
  }
}
```

購物車頁模板怎麼讀這些新欄位：

```ts cart-page.v2.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { OrderCartService } from './order-cart.service';

@Component({
  selector: 'app-cart-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @for (l of cart.lines(); track l.sku) {
      <p>{{ l.name }}×{{ l.qty }}</p>
    }
    <p>總額{{ cart.total() }}</p>
    @if (cart.submitting()) {
      <p>送出中…</p>
    }
    @if (cart.error(); as err) {
      <p role="alert">{{ err }}</p>
    }
    <button type="button" [disabled]="cart.submitting() || cart.isEmpty()" (click)="cart.submit()">送出訂單</button>
  `,
})
export class CartPageV2 {
  protected readonly cart = inject(OrderCartService);
}
```

乍看沒有問題：每個 signal 都是單一職責、`computed` 都是純的，也沒有違反前面學過的任何規則。第一次手動測，成功路徑也會通過。問題出現在「不照劇本走」的時候。

## 裂縫一：更新不是一個動作

成功與失敗路徑各自要更新三、四個 signal，你得「記得」每條路徑上每個欄位的處理。下面用客服實際操作還原：

**劇本 A：失敗後重試，舊錯誤還掛著**

1. 加入機械鍵盤、套用 `WELCOME100`，按送出。
2. 伺服器回 500。畫面出現紅字「下單失敗，請稍後再試」，`submitting` 回到 `false`——目前都正確。
3. 按「重試」。`submit()` 一開始只有 `submitting.set(true)`，沒有 `error.set(null)`。
4. 畫面同時顯示「送出中…」與上一次的紅字。客服不知道這是新的嘗試還是舊的失敗還掛著。

```text console-observation
// 送出失敗後，四個欄位的值
lines: [{ sku: 'KB-01', … }]
coupon: { code: 'WELCOME100', amountOff: 100 }
submitting: false
error: '下單失敗，請稍後再試'

// 按下重試的瞬間（請求尚在飛行）
submitting: true
error: '下單失敗，請稍後再試'  // ← 沒被清掉
```

**劇本 B：成功後折價券還在，下一單金額錯了**

1. 重試成功，`lines` 被清空、訂單列表更新。
2. 但 `coupon` 沒有被重置。
3. 客服接下一位客人，只加了一個滑鼠墊（350 元）。
4. 總額顯示 350 − 100 + 80 = 330。客人沒有出示券，折扣卻還在。這是實際的金額錯誤，不是顯示問題。

```text amount-bug
// 成功清空後的狀態（漏清 coupon）
lines: []
coupon: { code: 'WELCOME100', amountOff: 100 }  // ← 還在
submitting: false
error: null

// 新客人只加滑鼠墊 350
subtotal = 350
discount = min(100, 350) = 100
shipping = 80   // 折抵後 250 < 1000
total = 350 - 100 + 80 = 330   // 錯：應該是 350 + 80 = 430
```

這兩個 bug 都能用「多寫一行」修掉（`error.set(null)`、`coupon.set(null)`）。但問題不在漏了哪一行，在於結構：

- 狀態被拆成五個獨立欄位（`lines`、`coupon`、`submitting`、`error`、`lastOrderId`）。
- 一次業務動作（送出）要在成功／失敗兩條路徑上，分別記得改哪幾個。
- 每新增一個欄位（例如 `note`、`shippingAddress`），所有改狀態的路徑都得再檢查一遍。
- 沒有人強迫你，也沒有編譯器會提醒你。測試若只覆蓋「快樂路徑」，回歸測不到。

{% note warning %}
**「多寫一行就好」是假修法**
修掉這兩行之後，下一個欄位進來時，同一類漏改會再出現。真正要改的是「一次業務動作對應一次狀態轉換」的結構，而不是補丁清單。
{% endnote %}

勉強版：自己寫一個 `resetAfterSubmit()`，成功路徑呼叫它。這比散落的 `set` 好，但你仍在自己維護一份「哪些欄位算一次轉換」的清單；SignalStore 的 `patchState(store, initialState)` 把這份清單變成「整份狀態物件」本身。

## 裂縫二：service 之間互相呼叫

`OrderCartService` 為了通知列表重載，注入了 `OrderListService`。假設訂單列表頁也想在頁首顯示「你還有未送出的購物車」，列表 service 就會反過來讀購物車：

```ts order-list.service.circular.ts
import { Injectable, computed, inject, signal } from '@angular/core';
import type { Order } from './order-model';
import { OrderCartService } from './order-cart.service'; // 反向依賴

@Injectable({ providedIn: 'root' })
export class OrderListService {
  private readonly cart = inject(OrderCartService);

  readonly orders = signal<readonly Order[]>([]);
  readonly loading = signal(false);
  readonly hasDraft = computed(() => this.cart.lines().length > 0);

  reload(): void {
    this.loading.set(true);
    // …
  }
}
```

第一次有元件注入其中任何一個 service，Angular 的 DI 會在建立時走完建構依賴圖。兩邊互相 `inject`，Console 會出現 `NG0200`：

```text NG0200
NG0200: Circular dependency in DI detected for OrderCartService.
Path: OrderCartService -> OrderListService -> OrderCartService
```

（確切措辭依 Angular 小版號可能略有差異，關鍵是 `Circular dependency in DI` 與兩個類別名互相指回。）

**解析：症狀明顯，修法才是壞處的來源**

症狀很明顯，所以這個裂縫通常不會在正式環境默默錯很久。真正的成本是修法會把你推向「發明自己的狀態架構」：

- 把其中一邊改成「事件」或「回呼」：購物車送出成功時 `Subject.next`，列表去訂閱。你等於手刻了一條訊息匯流排，而且沒有統一的命名與追蹤。
- 抽出第三個 service 放「共用狀態」：例如 `CheckoutEventsService`。三個月後這種「事件服務」會變成什麼都能塞的口袋。
- 讓列表元件自己 `inject(OrderCartService)` 讀 `hasDraft`，不要讓 `OrderListService` 依賴購物車。這個修法是對的，但它暴露了一件事：當「狀態」與「載入行為」混在同一個 service 裡，依賴方向很容易被業務敘事帶歪（「列表要知道有沒有草稿」被寫進列表 service，而不是寫進讀取草稿的那個畫面）。

SignalStore 不會神奇地消除循環依賴——兩個 store 互相 `inject` 一樣會 `NG0200`。它改變的是預設形狀：狀態住在 store，行為（HTTP）住在 service 或 `rxMethod`，畫面各自注入自己需要的那一份，比較不容易為了「通知對方」而互相注入。

{% mermaid graph TB %}
subgraph bad["裂縫二：互相注入"]
C1["OrderCartService"] -->|"inject"| L1["OrderListService"]
L1 -->|"inject"| C1
end
subgraph better["狀態與載入分開"]
C2["OrderCartStore<br/>購物車狀態"] 
L2["OrderListStore<br/>或 ListService"]
UI["列表頁元件"] -->|"inject"| C2
UI -->|"inject"| L2
C2 -.->|"不注入"| L2
end
classDef risk fill:#f8d7da,stroke:#842029,color:#842029
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class C1,L1 risk
class C2,L2,UI good
{% endmermaid %}

## 裂縫三：寫入口擴散、形狀不統一

第二版為了趕時間，`lines`、`coupon` 都是公開的 `signal`，沒有用 `asReadonly()`。三個月後你會在專案裡看到這些：

```ts product-page-bypass.ts
// 錯：商品頁直接改 lines，繞過「同 sku 合併」的規則
import { Component, inject } from '@angular/core';
import { OrderCartService } from './order-cart.service';

export class ProductPageBypass {
  private readonly cart = inject(OrderCartService);

  addKeyboard(): void {
    this.cart.lines.update((ls) => [
      ...ls,
      { sku: 'KB-01', name: '機械鍵盤', unitPrice: 2490, qty: 1 },
    ]);
    // 再按一次又多一列 KB-01，不會合併
  }
}
```

```ts test-helper-leak.ts
// 錯：測試輔助函式為了方便，在正式模組也被 import
import { inject } from '@angular/core';
import { OrderCartService } from './order-cart.service';

export const forceCoupon = (code: string, amountOff: number): void => {
  inject(OrderCartService).coupon.set({ code, amountOff });
};
```

同時，載入中的命名開始分裂：

- 訂單列表 service：`loading`
- 購物車：`submitting`
- 新寫的商品目錄 service：`isBusy`
- 另一位同事：`status = signal<'idle' | 'loading' | 'error'>`

四種表示法，四種處理錯誤的寫法。模板裡有的寫 `@if (loading())`，有的寫 `@if (status() === 'loading')`，有的寫 `@if (submitting())`。

**解析**

- signals 篇教的 `asReadonly()` 加私有 `_lines` 可以解決「直接改欄位」——代價是每個欄位多寫兩行樣板。第二版為了趕送出流程，把這層拿掉了，於是裂縫三出現。
- 「形狀不統一」沒有任何語言層級的機制能管，只能靠 code review 與團隊約定。當寫入路徑散落在元件、測試輔助、甚至其他 service 時，review 也看不完。
- 這不是「同事不乖」，是結構允許繞過。允許繞過的結構，長期一定會被繞過。

## 三道裂縫的共同原因

三個現象看起來不同，來源是同一件事：**狀態被拆成互相獨立的欄位，而「合法的狀態變化」只存在於人的腦袋裡。**

- 欄位分散 → 一次業務動作要改好幾個 signal，漏改不會報錯（裂縫一）。
- 沒有統一的狀態形狀 → 跨 service 取用時只能互相注入，或發明事件匯流排（裂縫二）。
- 寫入口沒有約束 → 規則寫在 service 方法裡，但繞過方法也能改（裂縫三）。

下圖左側是第二版的資料流，右側是 SignalStore 想要的形狀；差別是「寫入口收斂成方法、狀態收斂成一個物件」：

{% mermaid graph LR %}
subgraph before["根層 service 加 signal"]
A1["元件 A"] --> F1["lines"]
A1 --> F2["coupon"]
A2["元件 B"] --> F3["submitting"]
A2 --> F4["error"]
A3["另一個 service"] --> F1
A3 --> F4
end
subgraph after["SignalStore"]
B1["元件 A、B、C"] --> M["方法<br/>add、applyCoupon、submit…"]
M --> PS["patchState<br/>單一寫入口"]
PS --> ST["一個狀態物件"]
ST --> CP["computed 派生"]
end
classDef risk fill:#f8d7da,stroke:#842029,color:#842029
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class F1,F2,F3,F4 risk
class PS,ST good
{% endmermaid %}

## 什麼時候第一版仍然該留下

在把第二版判死刑之前，先把「還不該換」的條件寫清楚，避免讀完三道裂縫就急著全面遷移：

- 狀態欄位 ≤ 2，而且沒有「送出中／錯誤」這類組合轉換 → 留在 V1。
- 只有一個寫入者（例如只有購物車頁會改，徽章只讀）→ 留在 V1；裂縫三的風險低很多。
- 團隊只有一人、狀態形狀穩定半年沒變 → 留在 V1；Store 的一致性收益主要在多人與多路徑。
- 你正在學 Signals，還沒把 `computed`／`asReadonly` 用熟 → 先留在 V1；Store 不會替你補 Signals 的觀念。

下一章看 SignalStore 對三道裂縫各自做了什麼，以及它明確不做什麼。

# SignalStore 補上的是什麼

SignalStore 對上面三道裂縫各自做了什麼；它的機制是什麼（不只是 API 長相）；以及它沒有做什麼，免得你期待它處理不屬於它的問題。

## 一個狀態物件與單一寫入口

SignalStore 是 `@ngrx/signals` 提供的一組 `with*` 函式，用 `signalStore(...)` 組成一個可注入的類別。下面這份是對應三道裂縫的骨架；完整的逐步建構、金額規則與測試留到 {% post_link ngrx-22-signal-store-basics 下一篇 %}，非同步送出（`rxMethod`）再留到更後面：

```ts order-cart.store.skeleton.ts
import { computed } from '@angular/core';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';
import type { CartLine, Coupon } from './order-model';

type OrderCartState = {
  lines: readonly CartLine[];
  coupon: Coupon | null;
  submitting: boolean;
  error: string | null;
  lastOrderId: string | null;
};

const initialState: OrderCartState = {
  lines: [],
  coupon: null,
  submitting: false,
  error: null,
  lastOrderId: null,
};

export const OrderCartStore = signalStore(
  { providedIn: 'root' },
  withState(initialState), // 狀態形狀：一個物件；每個欄位變成 signal
  withComputed(({ lines, coupon }) => {
  const subtotal = computed(() =>
  lines().reduce((s, l) => s + l.unitPrice * l.qty, 0),
  );
  const discount = computed(() =>
  Math.min(coupon()?.amountOff ?? 0, subtotal()),
  );
  return {
    subtotal,
    discount,
    itemCount: computed(() => lines().reduce((n, l) => n + l.qty, 0)),
    isEmpty: computed(() => lines().length === 0),
  };
}),
  withMethods((store) => ({
  // 裂縫一：兩個欄位同一次轉換，不存在「只改一半」
  beginSubmit(): void {
    patchState(store, { submitting: true, error: null });
  },
  // 裂縫一：整份狀態回到初始值，含 coupon
  submitSucceeded(orderId: string): void {
    patchState(store, { ...initialState, lastOrderId: orderId });
  },
  submitFailed(message: string): void {
    patchState(store, { submitting: false, error: message });
  },
  // 裂縫三：寫入口只有具名方法
  add(line: CartLine): void {
    patchState(store, ({ lines }) => ({
      lines: lines.some((l) => l.sku === line.sku)
      ? lines.map((l) => (l.sku === line.sku ? { ...l, qty: l.qty + line.qty } : l))
      : [...lines, line],
    }));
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

對照三道裂縫：

- **裂縫一**：`beginSubmit` 在同一次 `patchState` 裡把 `submitting` 與 `error` 一起改，讀取者不會看到「送出中但舊錯誤還在」的中間狀態；成功時回到接近 `initialState` 的形狀，`coupon` 一併清空。這不是 Store 自動幫你防呆，而是「整份狀態是一個物件」讓重置可以寫成一次轉換。
- **裂縫二**：狀態在 store 裡，列表頁要讀「有沒有草稿」時，元件直接 `inject(OrderCartStore)` 即可；store 與負責載入列表的 service 不需要彼此回呼。要不要拆成兩個 store、誰依賴誰，仍是你的設計，只是不用再靠發明事件機制。
- **裂縫三**：預設狀態是受保護的（`protectedState: true`，自 NgRx Signals v18 起為預設），元件對 store 呼叫 `patchState` 在型別上是錯的，只有 `withMethods` 裡收到的 `store` 能寫。所有改動都經過具名方法，規則只在一處。

要注意：`with*` 的順序是有意義的，後面的功能才讀得到前面的成員；這個規則與「放進 `withComputed` 還是 `withMethods`」的細節，下一篇逐項示範。

## 機制：signalStore 組出來的是什麼

把 `signalStore` 想成「用功能函式組裝一個 `@Injectable` 類別」比較貼近實作，而不是「另一種元件」：

{% mermaid graph TB %}
CFG["設定物件<br/>providedIn、protectedState"] --> SS["signalStore(...)"]
WS["withState<br/>欄位 → signal"] --> SS
WC["withComputed<br/>派生 signal"] --> SS
WM["withMethods<br/>具名寫入"] --> SS
WH["withHooks<br/>onInit／onDestroy"] --> SS
SS --> CLS["可注入的類別"]
CLS --> INJ["inject(OrderCartStore)"]
INJ --> MEM["實例成員<br/>lines()、add()、total()…"]
classDef core fill:#cfe2ff,stroke:#084298,color:#084298
classDef out fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class CFG,WS,WC,WM,WH,SS core
class CLS,INJ,MEM out
{% endmermaid %}

幾個機制層面的事實（對照 `@ngrx/signals` 原始碼與官方指南，22.0.1 語意）：

- `withState(initialState)` 把初始物件的每個**自己的**可列舉欄位變成 store 上的一個 signal。巢狀純物件會再展開成深層 signal（`DeepSignal`）；陣列欄位不展開。
- `patchState` 做的是對內部狀態物件的部分更新，並依 `Object.is` 決定哪些欄位 signal 要通知讀取者。同一呼叫裡的多個 updater 依序套用，對外是一次轉換。
- `protectedState`（預設 `true`）在型別系統把「可寫的狀態來源」與「對外暴露的 store」分開；外面拿到的實例不能當 `patchState` 的第一參數通過編譯。測試可用 `@ngrx/signals/testing` 的 `unprotected` 暫時打開。
- 名稱以 `_` 開頭的成員是私有成員：狀態欄位、computed、方法都可以私有，外部讀寫在型別上會失敗。這讓「內部快取／內部步驟」不必暴露成 API。
- `withHooks` 的 `onInit` 在建構時、Injection Context 內執行，所以可以 `inject(...)` 或建立 `effect`；`onDestroy` 掛在 `DestroyRef` 上。

這些機制加在一起，對應的是上一章的共同原因：狀態變成一個物件、合法轉換變成具名方法、寫入口在型別上收斂。

## 受保護狀態：錯與對

```ts cart-page-patch-wrong.ts
import { Component, inject } from '@angular/core';
import { patchState } from '@ngrx/signals';
import { OrderCartStore } from './order-cart.store.skeleton';

@Component({ /* … */ })
export class CartPagePatchWrong {
  private readonly cart = inject(OrderCartStore);

  resetCoupon(): void {
    // 編譯錯誤：受保護狀態下，外部 store 不能傳給 patchState
    patchState(this.cart, { coupon: null });
  }
}
```

```ts cart-page-patch-right.ts
import { Component, inject } from '@angular/core';
import { OrderCartStore } from './order-cart.store.skeleton';

@Component({ /* … */ })
export class CartPagePatchRight {
  private readonly cart = inject(OrderCartStore);

  resetCoupon(): void {
    // 對：同一意圖，走具名方法（骨架已提供 removeCoupon）
    this.cart.removeCoupon();
  }
}
```

{% note danger %}
**不要用受保護狀態開關逃避**
把 `protectedState` 設成 `false` 等於回到裂縫三。唯一常見的例外是測試裡用 `unprotected`；正式程式碼缺寫入口時，缺的是一個方法，不是一個開關。
{% endnote %}

## 它不是什麼

SignalStore 有幾個常見的誤會，先拆掉。每一條都配一個「不要這樣用」的最小例子。

### 它不是 Redux 的縮小版

沒有 action 物件、沒有 reducer 純函式、沒有 effect 管線；方法直接呼叫 `patchState`。你不需要先學一套訊息分派的詞彙。

```ts not-redux.ts
// SignalStore：方法裡直接改
add(line: CartLine): void {
  patchState(store, ({ lines }) => ({ lines: [...lines, line] }));
}

// 經典 Store（對照，不是本系列主線）：先派 action，再進 reducer
// store.dispatch(cartActions.add({ line }));
// export const cartReducer = createReducer(initial, on(cartActions.add, (s, { line }) => …));
```

需要「每個改動都是可記錄的訊息」時，那是經典 Store 的設計目標，不是 SignalStore 的。系列最後一篇會並排比較；現在不要混著查文件。

### 它不是伺服器資料的快取

訂單列表若只是「畫面上顯示 GET 回來的資料」，`httpResource`／`toSignal` 就夠了（見 {% post_link angular-22-http HTTP 入門 %}）。Store 管的是「前端自己擁有、會被多處修改」的狀態，例如購物車、勾選的列、草稿。

```ts server-state-wrong.ts
// 錯：只為了把 GET 結果塞進 Store 而引入 SignalStore
withState({ orders: [] as Order[], loading: false }),
withMethods((store) => ({
  load(): void {
    // 沒有多處修改、沒有複雜轉換——這是 httpResource 的工作
  },
}));
```

若列表還要「取消單筆、樂觀更新、多頁共用同一份正規化資料」，那才進入 Store + `withEntities` 的範圍（後續篇章）。

### 它不是表單狀態

表單用 Signal Forms 或 Reactive Forms（見 {% post_link angular-22-forms 表單 %}）。表單送出後的結果可以進 Store，輸入中的欄位不必。

```ts form-in-store-wrong.ts
// 錯：把收件人表單的每個 keyup 都 patch 進全域 Store
withState({
  shipName: '',
  shipPhone: '',
  shipAddress: '',
}),
```

收件資訊若要在「結帳路由」多步驟之間共用，可以做一個**路由作用域**的草稿 Store；那是作用域問題，不是「表單等於 Store」。

### 它不會自動持久化，也沒有內建時間旅行

與經典 Store 搭配 Redux DevTools 的體驗不同。購物車要存 `localStorage`，下一篇用 `withHooks` + `effect` 自己接；不要假設 SignalStore 內建。時間旅行、action 日誌若是硬需求，先確認是不是其實更適合經典 Store。

### 它不是強制，也不要求一次遷完

寫在 service 裡的 signal 與 SignalStore 都是 signal，彼此能共存。遷移期間可以讓舊 service 委派給新 store，元件逐個改 `inject` 目標。

## 提供範圍與 DI 規則不變

SignalStore 產生的是一般的可注入類別，作用域規則跟 {% post_link angular-22-di 依賴注入 %} 一模一樣：

- `signalStore({ providedIn: 'root' }, …)`：全應用單例，用到才建立，沒用到可被 tree-shake。購物車屬於這種，因為頁首徽章、商品頁、購物車頁要共用同一份。
- 不寫 `providedIn`：要自己放進 `providers`，例如路由的 `providers` 或元件的 `providers`，每個作用域各有一份，離開路由或元件銷毀時一併銷毀。

```ts checkout-draft.store.ts
import { signalStore, withState } from '@ngrx/signals';

// 不寫 providedIn：只有結帳路由提供時才存在
export const CheckoutDraftStore = signalStore(
  withState({
  shipTo: { city: '', zip: '', address: '' },
  note: '',
}),
);
```

```ts app.routes.draft.ts
import type { Routes } from '@angular/router';
import { CheckoutDraftStore } from './checkout-draft.store';

export const routes: Routes = [
  {
    path: 'checkout',
    providers: [CheckoutDraftStore], // 離開 /checkout 就銷毀草稿
    loadChildren: () => import('./checkout.routes'),
  },
];
```

這使得「結帳流程的草稿」可以只活在結帳路由裡，「購物車」則是全站單例。兩者用同一種結構寫，只差在放在哪裡提供。

{% note warning %}
**根層提供之後又在路由提供一次**
會得到兩份實例：徽章讀到的是 root 那份，路由頁讀到的是路由那份，看起來像「加了商品但購物車是空的」。全域狀態只提供一次；要「離開就重置」就另做一個不寫 `providedIn` 的 store。
{% endnote %}

## 從第二版對應到 Store

把第二版的 `OrderCartService` 搬進 SignalStore，不是重寫，而是逐項改名搬家：

- 每個可寫的 `signal(...)` 欄位 → `withState` 物件裡的一個欄位；讀取仍是 `cart.lines()`。
- 每個 `computed(...)` → `withComputed` 回傳物件裡的一個成員；模板與元件讀法不變。
- 每個會改狀態的方法 → `withMethods` 裡的一個方法，內部用 `patchState` 取代 `signal.set`／`update`。
- 建構時要做的事（例如從 `localStorage` 還原）→ `withHooks` 的 `onInit`。
- 被其他地方當成依賴注入的 → 繼續 `inject(OrderCartStore)`，不必改呼叫端以外的資料流。

比較需要重想的只有 `submit()`：它在 service 裡自己訂閱 `OrderService.create()` 並手動維護 `submitting`／`error`。直接搬進 `withMethods` 也能跑，但會把老問題（競態、取消、重複送出）原封不動搬過去。那一段留給後續的 `rxMethod` 篇；下一篇先只處理「同步的狀態與規則」，因為這一半的收益最大、風險最小。

遷移期間兩者可以並存：

```ts order-cart.service.facade.ts
// 遷移期：舊 service 變成薄薄一層，內部委派給 store
import { Injectable, inject } from '@angular/core';
import { OrderCartStore } from './order-cart.store.skeleton';
import type { CartLine } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderCartService {
  private readonly store = inject(OrderCartStore);

  readonly lines = this.store.lines;
  readonly itemCount = this.store.itemCount;
  readonly total = this.store.total; // 下一篇補齊後才有

  add(line: CartLine): void {
    this.store.add(line);
  }

  clear(): void {
    this.store.clear();
  }
}
```

等所有元件改成直接注入 store 之後再刪掉 facade。不需要一次改完整個應用。

## 私有成員：把內部步驟藏起來

22.x 延續 v18 起的私有成員規則：以 `_` 開頭的狀態、computed、方法，外部在型別上不可見。骨架若需要「先正規化再寫入」的內部步驟，可以這樣切：

```ts private-member.sketch.ts
withMethods((store) => ({
  add(line: CartLine): void {
    store._addNormalized({ ...line, qty: Math.max(1, line.qty) });
  },
  _addNormalized(line: CartLine): void {
    patchState(store, ({ lines }) => ({ lines: [...lines, line] }));
  },
})),
```

外部只能呼叫 `add`；測試若要直接碰 `_addNormalized`，型別會擋——這通常是好事。下一篇實作完整 `OrderCartStore` 時會再看到這個區分。

# 什麼時候值得引入

用什麼條件決定要不要換、換之後要付出什麼、跟經典 NgRx Store 怎麼一眼區分，以及這個系列接下來的順序。

## 判斷條件：由輕到重

判斷順序由輕到重，每一級都先問「上一級是不是已經夠了」：

- **只有一個元件樹讀寫 → 區域 signal。** 篩選列、對話框開關、展開收合、輸入框暫存。多個欄位要一起改時，用 `signalState`。
- **跨畫面，但只有一兩個欄位、一個主要寫入者、沒有「送出中、錯誤」這類狀態組合 → 根層 service 加 signal。** 第一版 `OrderCartServiceV1` 就是這種，維持原樣。
- **跨畫面，且符合下面兩項以上 → SignalStore。**
  - 一次業務動作要同時改三個以上欄位（送出中、錯誤、清空、重置券）。
  - 有非同步狀態組合（載入中、成功、失敗）而且不只一處使用。
  - 有實體集合：清單裡要新增、修改、刪除單筆，而不是每次重載整份。
  - 兩個以上的人維護，想讓狀態的寫法一致。
  - 需要「每個路由一份」的狀態，但想保持和全域狀態同一種結構。
  - 想在測試中直接檢視與設定整份狀態（`getState`／`unprotected`）。

{% mermaid graph TD %}
Q1{"只有一個元件樹<br/>讀寫這份狀態？"} -->|"是"| A["區域 signal<br/>多欄位可用 signalState"]
Q1 -->|"否"| Q2{"符合兩項以上：<br/>多欄位同時更新、<br/>非同步狀態組合、<br/>實體集合、多人維護？"}
Q2 -->|"否"| B["根層 service 加 signal<br/>asReadonly 加具名方法"]
Q2 -->|"是"| C["SignalStore"]
classDef light fill:#cfe2ff,stroke:#084298,color:#084298
classDef mid fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef heavy fill:#fff3cd,stroke:#664d03,color:#664d03
class A light
class B mid
class C heavy
{% endmermaid %}

順序也決定遷移的風險：從 B 遷到 C 時，原本的 signal 欄位直接變成 `withState` 的欄位，原本的 `computed` 變成 `withComputed`，原本的方法變成 `withMethods`，元件裡讀取的寫法（`cart.total()`）幾乎不變。這條路徑便宜，所以不必一開始就用 Store 起手。

## 三個 OrderDesk 情境對號入座

把抽象條件帶回真實畫面，避免「兩項以上」變成口號。

### 情境一：列表篩選——停在區域 signal

客服在訂單列表改狀態、關鍵字、頁碼。沒有其他畫面要讀這份查詢；離開列表就該忘。即使之後「頁首要顯示目前篩選」，也先評估網址 query，而不是 Store。選擇：區域 signal，或多欄位時用 `signalState`。

### 情境二：購物車 V1——停在根層 service

只有明細與折價券，徽章與購物車頁共用，寫入都走 `add`／`setQty`／`clear`。沒有送出中、沒有跨 service 通知。**選擇：根層 service 加 signal。** 這是本篇第一版；signals 篇的 `CartStore` 也是這一級。

### 情境三：購物車 V2——升級 SignalStore

送出中、錯誤、成功後清空、通知列表、多人改同一份程式。三道裂縫都出現過，或你預見它們會出現（例如已經在設計「送出」API）。**選擇：SignalStore。** 同步規則先遷（下一篇），非同步送出再遷（`rxMethod` 篇）。

## 引入成本

換成 SignalStore 要付的代價，寫清楚才不會在遷移到一半才驚訝：

- **版本綁定**：`@ngrx/signals` 的主版號跟 Angular 對齊（本篇是 22 對 22）。升級 Angular 時要一起升；peer 依賴範圍以套件的 `package.json` 為準。npm 上 22.0.1 與 Angular 22 是對得上的組合。
- **新詞彙**：`signalStore`、`withState`、`withComputed`、`withMethods`、`withHooks`、`patchState`、`getState` 約七個，外加後續才會碰的 `rxMethod`、`withEntities`、`signalStoreFeature`。
- **多一層間接**：原本 `cart.lines.update(...)` 一行，現在是 `cart.add(...)` 加 store 內的 `patchState`。換來的是寫入口只有一個，代價是樣板。
- **型別推論較複雜**：`with*` 鏈很長時，錯誤訊息會變得難讀；把 `withState` 的型別獨立寫成 `type`／`interface`，錯誤訊息會友善很多。
- **套件體積與依賴**：相對「自己寫幾個 signal」多一個依賴。對 OrderDesk 這種已有 Angular 的專案通常可接受；若你在寫極小工具頁，仍可能過重。

## 不要期待的事

- 不會自動讓狀態「對」。`patchState(store, { lines: [] })` 照樣可以寫出 bug；Store 只是讓 bug 的位置集中、讓一次轉換可以改多欄位。
- 不取代 RxJS。非同步管線仍是 RxJS（後續的 `rxMethod` 就是接受一條 RxJS 管線），本系列也不會把 RxJS 的取消與組合規則改寫。
- 不處理 server state 的快取、失效、重新驗證；那是另一類問題（HTTP 快取層、或專門的 server-state 函式庫）。
- 不取代元件內的區域狀態。把對話框開關塞進 root Store，是用錯作用域。
- 不提供經典 Store 那種「每個 action 一筆日誌」的時間旅行體驗；若這是硬需求，先讀最後一篇對照再決定。

## 與經典 NgRx Store 的差別（只作對照）

NgRx 家族另有一套經典的 Store／Effects／Entity／Selectors，核心是 action、reducer、selector 與 effect 分檔、單一全域 store。這套的優勢是可追溯性強（每個改動都是一個可記錄的 action）與生態成熟；代價是樣板多、跨檔案跳轉多。

同一件「加入購物車」在兩種模型裡的形狀：

```ts classic-shape.ts
// 經典 Store（示意）：action → reducer → selector
// cart.actions.ts
export const cartActions = createActionGroup({
  source: 'Cart',
  events: {
    add: props<{ line: CartLine }>(),
    clear: emptyProps(),
  },
});

// cart.reducer.ts
export const cartReducer = createReducer(
initialState,
on(cartActions.add, (state, { line }) => ({
  ...state,
  lines: /* 合併同 sku … */ state.lines,
})),
);

// 元件
this.store.dispatch(cartActions.add({ line }));
const itemCount = this.store.selectSignal(selectItemCount);
```

```ts signal-store-shape.ts
// SignalStore：方法 → patchState；派生是 withComputed
cart.add(line);
cart.itemCount(); // 已是 signal
```

本系列不教經典這套，也不假設你要用；系列最後一篇 {% post_link ngrx-22-boundaries 邊界與對照 %} 會把「裸 service、SignalStore、經典 Store」放在同一個 OrderDesk 情境下比較。現階段只需要知道：你在這個系列看到的 `withState`／`withMethods` 與經典 Store 的 `createReducer`／`createAction` 是兩條不同的路，不要混著查文件，也不要在同一個功能裡各用一半。

## 何時不該引入：幾條明確的否決

- 你還沒寫過「漏改一個 signal」或「被直接 `set`」的 bug，只是聽說 Store 比較專業 → 不該引入。
- 唯一的痛是 HTTP 載入與取消 → 先把 RxJS 與 `httpResource` 用熟，痛點不在狀態形狀。
- 團隊沒有人讀過 Signals → 先讀 {% post_link angular-22-signals 響應式狀態 %}；Store 是 Signals 的結構化用法，不是替代課。
- 想靠 Store「以後比較好擴充」但目前只有一個讀取者 → 不該引入；擴充的想像不是條件。

## 本系列接下來

預定五篇：

1. 本篇（選型入門）——只決定「要不要」。
2. {% post_link ngrx-22-signal-store-basics 基礎 %}——`OrderCartStore` 逐步建構：`withState`、`withMethods`、`withComputed`、`withHooks`、測試。
3. {% post_link ngrx-22-rxmethod-entities 非同步與實體入門 %}——`rxMethod` 管送出與載入、`withEntities` 管集合。
4. {% post_link ngrx-22-entities-relations 實體與關聯 %}——訂單與品項的正規化。
5. {% post_link ngrx-22-boundaries 邊界與對照 %}——裸 service、SignalStore、經典 Store 怎麼選。

想先看結果的讀者，可直接跳到下一篇：它把本篇裂縫一與裂縫三所用的 `OrderCartStore` 完整寫出，並附測試與持久化。

# 用一天的 OrderDesk 操作驗收分界

把前面的條件放回「客服從早上開站到下午出貨」的時間線，逐段標出該用區域 signal、根層 service，還是已經該上 SignalStore；用來檢查你自己的專案有沒有把工具用過頭或用太晚。

## 09:00 開站：列表篩選還是區域的

客服開啟訂單列表，預設看「已下單」。她輸入客戶姓氏「王」、翻到第 2 頁，點進一張明細。這個過程裡：

- `status`／`keyword`／`page` 只有列表頁在讀。
- 進入明細頁後，列表元件若被銷毀，篩選應否保留取決於產品；OrderDesk 的預設是「返回列表時重來」，所以區域 signal 剛好。
- 若你把篩選做成 root Store，開站兩小時後頁首還顯示「王／第 2 頁」，但列表其實已經被別的操作重置過——這種「全域記得、區域以為忘了」的不一致，是作用域選錯的典型味道。

**驗收句：離開列表不需要的狀態，就不進 service，更不進 Store。**

## 10:30 代客加購：徽章與商品頁共用

客人電話裡要加機械鍵盤與兩塊滑鼠墊。客服在商品頁按兩次「加入滑鼠墊」、一次「加入鍵盤」。頁首徽章從 0 → 1 → 2 → 3。

- 讀寫者已經跨元件樹（商品頁與頁首），但狀態仍只有明細。
- 第一版根層 service 完全夠用；`itemCount` 是 `computed`，徽章不會和明細脫節。
- 此時引入 SignalStore 可以，但收益幾乎只有「以後比較像」——不是條件。

**驗收句：跨畫面但欄位少、轉換單純，根層 service 加 signal 是正確答案，不是過渡答案。**

## 11:00 套券與改數量：仍然可以留在 service

客服進購物車頁，把滑鼠墊改成 3、套上 `WELCOME100`。總額從 3190 變成 3090（鍵盤 2490 + 墊 1050 − 100，免運）。

- 多了一個 `coupon` 欄位，但寫入仍是同步、具名方法就能表達完整規則。
- 空車不能套券、折抵不超過小計，都寫在方法與 `computed` 裡。
- 裂縫一尚未出現，因為還沒有「送出中／錯誤／成功清空」這條多欄位轉換。

**驗收句：多一個欄位 ≠ 該上 Store；要看一次業務動作要動幾個欄位、有沒有失敗路徑。**

## 14:00 送出失敗又重試：裂縫一浮現

伺服器短暫 500。客服看到紅字，按重試——「送出中」與舊紅字同時出現；成功後下一單還吃到舊券。這一段就是本篇第二章的劇本 A／B。

到這裡，條件清單已滿足至少兩項：多欄位同時更新、非同步狀態組合、而且金額錯誤會進正式訂單。**驗收句：同一天內已經靠 code review 補了兩次「漏 set」，就該把結構升到 SignalStore，而不是再加兩個 helper。**

## 15:30 列表要顯示「購物車還有草稿」：裂縫二的誘惑

有人提議在 `OrderListService` 注入購物車，做 `hasDraft`。這會直接撞 `NG0200`，或把你推向手刻事件匯流排。

正確切法：

- 列表**頁**（元件）需要時自己 `inject(OrderCartStore)`（或 V1 service）讀 `itemCount()`／`isEmpty()`。
- 列表**service** 只負責訂單集合的載入與快取，不負責知道購物車。

**驗收句：畫面組合狀態，service 不要互相代表對方的狀態。**

## 17:00 下班前的回歸清單

用這五條快速掃自己的 PR，比背 API 有用：

- 有沒有把對話框開關、輸入暫存放進 root Store？有 → 拿回去元件。
- 有沒有一次 `subscribe` 成功路徑裡連續改三個以上 signal，且失敗路徑是另一組？有 → 考慮 `patchState` 一次轉換（Store）或至少收成一個私有方法。
- 有沒有 service 為了「通知」而互相注入？有 → 先改依賴方向，再決定要不要 Store。
- 有沒有元件直接 `lines.update`／`coupon.set`？有 → 先恢復 `asReadonly`；若團隊仍一直繞過，再升 Store 用型別擋。
- 有沒有「以後頁首可能要用」當唯一理由新建 Store？有 → 刪掉，等理由變成現在式。

# 遷移時的最小可逆步驟

決定要換之後，怎麼搬才搬得回去；避免「半套 Store、半套直接 set」的中間態拖上一個月。

## 步驟一：先凍結寫入口

在仍是 service 的時候，把所有公開 `signal` 改回私有 + `asReadonly()`，外部只留具名方法。這一刀不引入 `@ngrx/signals`，但先消除裂縫三。若這一刀都推不動，Store 的 `protectedState` 也推不動——問題在流程，不在工具。

## 步驟二：抽出狀態型別與初始值

```ts order-cart.state.ts
import type { CartLine, Coupon } from './order-model';

export type OrderCartState = {
  lines: readonly CartLine[];
  coupon: Coupon | null;
  submitting: boolean;
  error: string | null;
  lastOrderId: string | null;
};

export const orderCartInitialState: OrderCartState = {
  lines: [],
  coupon: null,
  submitting: false,
  error: null,
  lastOrderId: null,
};
```

service 與未來的 store 共用同一份型別與初始值，遷移期兩邊的 `clear`／成功重置才不會各寫各的。

## 步驟三：新建 Store，只搬同步規則

先搬 `lines`／`coupon`／金額 `computed`／`add`／`setQty`／`applyCoupon`／`clear`。`submit` 暫時留在舊 service，成功／失敗時呼叫 store 的 `beginSubmit`／`submitSucceeded`／`submitFailed`。這樣第一個 PR 就可以合併，而且可以整份回滾（刪 store、還原 service）。

## 步驟四：元件改 inject，刪 facade

元件分批改 `inject(OrderCartStore)`。舊 service 若還有外部呼叫，做成上一章的 facade 委派。當 `rg OrderCartService` 只剩測試與刪除清單時，刪掉 service。

## 步驟五：再碰非同步

`submit` 改 `rxMethod` 是下一個篇章的事。不要在第一個遷移 PR 同時改狀態形狀與 RxJS 管線；出 bug 時你分不清是哪一層的。

{% note info %}
**可逆比完美重要**
每個步驟結束時，主分支都應該能跑。SignalStore 的收益來自「寫入口與狀態形狀」，不是來自一次改完所有檔案的儀式感。
{% endnote %}

## 步驟對照表（清單）

- 步驟一完成的記號：專案裡沒有 `cart.lines.set`／`cart.lines.update` 的外部呼叫。
- 步驟二完成的記號：`OrderCartState` 與 `orderCartInitialState` 有獨立檔，service 從該檔匯入。
- 步驟三完成的記號：金額與同步方法的單元測試改打 store；`submit` 仍可打 service。
- 步驟四完成的記號：模板與元件不再匯入舊 service。
- 步驟五完成的記號：`submit` 的競態測試（快速連點、失敗重試）改打 `rxMethod` 行為。


# 常見誤解速查

把全文散落的誤解收成可掃讀的清單；每條都指向前面章節的機制，不重複長範例。

## 關於「要不要」

- **誤解：跨元件就要 Store。** 正解：跨元件但同樹，用 `input`／`output` 或父層握住狀態；跨路由才需要元件外的狀態，而且先考慮根層 service。
- **誤解：用了 Angular 就該配 NgRx。** 正解：NgRx SignalStore 是可選依賴；Angular 22 的 Signals 本身已能表達多數本機狀態。
- **誤解：SignalStore 取代 RxJS。** 正解：兩者疊加；非同步仍是 RxJS，Store 管的是狀態形狀與寫入口。
- **誤解：先做 Store 以後比較好擴。** 正解：錯誤的作用域比缺少抽象更貴；擴充理由要變成現在式再搬。

## 關於「怎麼算痛」

- **誤解：程式碼行數變多就是該換。** 正解：看的是漏改欄位、循環依賴、寫入口被繞過，不是行數。
- **誤解：有 HTTP 就是該換。** 正解：單純顯示 GET 結果用 `httpResource`／`toSignal`；多處修改、樂觀更新、正規化集合才進 Store。
- **誤解：測試不好寫就是該換。** 正解：根層 service 一樣用 `TestBed.inject`；Store 的優勢是 `getState` 整份斷言與 `unprotected` 設初始態，不是「才能測」。

## 關於「換了之後」

- **誤解：一個應用一個大 Store。** 正解：按功能切分，購物車、結帳草稿、使用者偏好各管各的作用域。
- **誤解：所有 signal 都要搬進 Store。** 正解：區域 UI 狀態留在元件；搬進去只會污染全域。
- **誤解：關掉受保護狀態比較彈性。** 正解：把 `protectedState` 設成 `false` 是回到裂縫三；彈性用在測試的 `unprotected`，不用在正式 API。

讀完這份清單仍決定要換，下一篇就從安裝 `@ngrx/signals` 22.0.1 開始，把 `OrderCartStore` 的同步規則一次寫完。


# 把三道裂縫寫成可回歸的測試意圖

還沒換工具之前，怎麼用測試把裂縫「釘住」；換了之後，同一組意圖要如何改寫成對 Store 的斷言。重點是意圖，不是測試框架細節。

## 裂縫一的測試意圖

你要鎖定的不是「某個私有方法有沒有被呼叫」，而是**狀態轉換的可觀察結果**：

```ts cart-submit.intent.spec.ts
// 意圖：開始送出時，舊錯誤必須消失
it('begin submit clears previous error while marking submitting', () => {
  // Arrange：先讓服務處於「剛失敗」的狀態
  // Act：呼叫 submit／beginSubmit
  // Assert：submitting === true 且 error === null（同一個觀察點）
});

// 意圖：成功後折價券不得殘留
it('success resets coupon together with lines', () => {
  // Arrange：有 lines、有 coupon
  // Act：成功路徑
  // Assert：getState 等價於初始狀態（或 lines 空且 coupon null）
});
```

在根層 service 階段，你可能要用多次 `signal()` 讀取拼出 Assert；升到 Store 之後，同一意圖改成 `getState(cart)` 一次比對，這就是結構變好的可觀測證據，不是「測試比較潮」。

## 裂縫二的測試意圖

循環依賴通常在「第一個元件注入」時就爆，不一定要用單元測試抓。比較有價值的意圖是**依賴方向**：

- `OrderListService` 的規格檔不得 `import` 購物車狀態類型以外的「購物車服務實作」。
- 列表頁元件可以讀購物車；列表 service 不行。

用架構測試或單純 `rg` 約定也可以；重點是把「誰准依賴誰」寫成團隊能執行的規則。

## 裂縫三的測試意圖

```ts cart-write-surface.intent.spec.ts
// 意圖：外部不能直接改 lines
it('consumers cannot call patchState or lines.set', () => {
  // 對 Store：patchState(cart, …) 應是編譯期錯誤（型別測試／dtslint 一類）
  // 對 service：lines 應是 ReadonlySignal，沒有 set／update
});
```

型別層的測試不一定每隊都有工具鏈；退而求其次，code review 檢查清單要包含「有沒有新增公開可寫 signal」。Store 的價值是把這條清單變成編譯器的工作。

## 從意圖反推要不要換

若你寫得出上面三組意圖，而且現有程式讓它們很難寫（要先把五個 signal 設成特定組合、又無法一次 Assert），這就是「結構在反抗你」的訊號。反過來說：若意圖很好寫、也很穩，就不要為了系列文章而搬家。



# 決策卡：給程式碼審查用

把「要不要 Store」收成審查時可直接貼進 PR 的幾張卡片。重點是強迫寫出證據，而不是寫出形容詞。

## 卡片 A：維持區域 signal

適用證據（至少兩項）：

- 只有單一元件樹讀寫。
- 離開畫面後狀態必須重置，且產品確認不需要分享連結還原。
- 沒有非同步狀態組合。
- 沒有其他 service 需要讀它。

駁回藉口：「以後頁首可能要顯示」——除非 PR 裡已經有頁首讀取的程式，否則不算證據。

## 卡片 B：維持根層 service 加 signal

適用證據（至少兩項）：

- 已跨路由或跨殼層元件。
- 來源 signal ≤ 2，或雖較多但每次寫入只動一個欄位。
- 已用 `asReadonly` + 具名方法，專案內搜尋不到外部 `set`／`update`。
- 過去兩個迭代沒有「漏改欄位」的 bug 紀錄。

駁回藉口：「service 看起來不夠正式」——正式度不是條件。

## 卡片 C：升級 SignalStore

適用證據（至少兩項）：

- 單一業務動作要改三個以上欄位，且有失敗路徑。
- 出現過循環依賴，或為了通知而手刻事件匯流排。
- 多人修改同一份狀態程式，寫入口風格已分裂。
- 需要與全域單例同構的路由作用域狀態。
- 測試難以一次斷言整份狀態，或無法在型別層擋外部寫入。

駁回藉口：「下一篇教學有教」——教學進度不是產品條件；你的購物車若仍停在卡片 B，就停在 B。

## 怎麼在 PR 裡使用

在描述裡貼一張卡片名稱，並列你的證據清單。審查者只檢查證據是否為真，不辯論品味。若證據不足，PR 應改回更輕的工具，而不是補上更多 Store 樣板讓它「看起來完整」。這套做法讓前面的決策圖從示意變成團隊機制。



# 與 Angular 其他狀態手段的快速定位

把 SignalStore 放回 Angular 22 工具箱裡，避免「學會 Store 就把什麼都塞進去」。每條只寫定位，細節回連結文章。

## 元件欄位上的 signal

最小單位。任何只活在一個元件樹的 UI 狀態，從這裡開始，也常常在這裡結束。見 {% post_link angular-22-signals 響應式狀態 %}。

## signalState

元件內多欄位、想一次 `patchState` 時的便利包裝。仍不是跨路由方案。本篇開頭的篩選列已示範。

## 根層 service 加 signal

跨路由的最小升級。適合欄位少、轉換單純、一人維護。本系列不貶低它；本篇第一版購物車就是它。

## SignalStore（本系列主線）

跨路由且需要「狀態物件 + 受保護寫入口 + 組裝式功能」時使用。本篇講為什麼，下一篇講怎麼組。

## rxMethod 與 withEntities

非同步管線與實體集合。它們是 SignalStore 的功能插件，不是另一套狀態庫。後面篇章才展開。

## 經典 @ngrx/store

訊息分派模型，適合強稽核、超大團隊、已有深度 Redux 經驗的程式碼庫。不是 SignalStore 的進階版，是另一條路。最後一篇對照。

## HTTP Resource／toSignal

伺服器狀態進畫面的捷徑。不要為了「統一」把純查詢結果搬進 Store。見 {% post_link angular-22-http HTTP 入門 %}。

## 表單模型

Signal Forms／Reactive Forms。輸入中的欄位不是 Store 的工作；送出後的結果才可能是。見 {% post_link angular-22-forms 表單 %}。

把上面八格當成擱架：新狀態出現時，先從上往下找第一個夠用的格子，而不是從最華麗的格子找起。OrderDesk 的購物車停在「根層 service」很久是健康的；它升級到 SignalStore，是因為送出流程讓格子不夠用了，不是因為日曆翻到了 NgRx 篇。



# 再走一遍：從痛點句回推工具

用「客服／工程師會說出口的痛點句」反推該停在哪一層。句式比決策圖更接近真實對話。

## 「徽章跟購物車頁件數不一樣」

先別想 Store。先查是不是兩份狀態（路由又提供一次、或舊 service 與新 store 並存）。同一份根層 service 的 signal 不會自己分叉；分叉幾乎總是 Injector 或遷移殘留。

## 「重試的時候舊紅字還在」

這是裂縫一。若仍在 service，至少把開始送出收成一個私有方法，同時清 error、設 submitting。若這種漏改已發生兩次以上，升級 SignalStore，讓一次 `patchState` 成為預設寫法。

## 「下單成功後下一單還有折扣」

同樣是裂縫一，而且是金額錯誤。回歸測試必須斷言整份狀態或至少 `coupon === null`。Store 的 `initialState` 重置是結構解，不是加一行 `coupon.set(null)` 的人肉解。

## 「列表 service 跟購物車互相 inject 爆 NG0200」

裂縫二。先改依賴方向：畫面組合、service 不互相代表。Store 不是循環依賴的特效藥，但預設形狀比較不容易把你推向事件匯流排。

## 「有人在元件裡直接 lines.update」

裂縫三。先恢復 `asReadonly`；若團隊仍繞過，用 Store 的受保護狀態把繞過變成編譯錯誤。

## 「我們想先做 Store 以免以後重構」

不是痛點句，是恐懼句。恐懼句不升級工具；等痛點句出現再升。


# 結語：這篇決定什麼、不決定什麼

本篇只決定一件事：OrderDesk 的購物車，在「送出流程讓多欄位轉換變日常」之後，值不值得付 SignalStore 的認知成本。答案在多數真實後台是「值得」，但值得的理由必須是裂縫與證據，不是系列目錄的下一格。

本篇不決定：

- `with*` 怎麼組——那是下一篇的逐步建構。
- `submit` 怎麼取消與重試——那是 `rxMethod` 篇。
- 訂單列表怎麼正規化——那是實體關聯篇。
- 要不要上經典 Store——那是最後一篇，而且預設答案常常是「不必」。

若你只帶走一句話，帶走這句：**先讓狀態的合法轉換變得可寫、可測、可擋；工具是為了這件事服務，不是反過來。** 區域 signal、根層 service、SignalStore 都只是這句話在不同規模下的實作。選對規模，比選對品牌重要。



# 版本與官方文件

下面收官方入口，方便回查 22.0.1 各 API 的現況。SignalStore 不是瀏覽器功能，沒有 caniuse 資料；可用與否取決於 Angular 與 `@ngrx/signals` 的版本。

## 本篇鎖定的版本

- `@ngrx/signals`：22.0.1（npm 發布頁可查 peer 依賴；主版號與 Angular 22 對齊）。
- Angular：22.2.7（本系列與前一系列一致）。
- RxJS：7.8.2（本篇幾乎不直接寫運算子；送出流程的 Observable 訂閱只出現在第二版反例裡）。

本篇出現的 API（`signalStore`、`withState`、`withComputed`、`withMethods`、`patchState`、`signalState`、`protectedState`、私有成員 `_` 前綴）都屬於 SignalStore 的核心或穩定行為；`withEntities` 與 `rxMethod` 放在子路徑（`@ngrx/signals/entities`、`@ngrx/signals/rxjs-interop`），後續篇章才用。`withHooks`、`getState`、`unprotected` 在下一篇才展開。

## 官方文件入口

官方文件的網址與章節名稱可能隨版本調整，找不到時從 ngrx.io 的 SignalStore 目錄進入。

{% blockquote NgRx https://ngrx.io/guide/signals/signal-store %}
`signalStore` 的整體介紹、與 `with*` 功能的組合方式。
{% endblockquote %}

{% blockquote NgRx https://ngrx.io/guide/signals/signal-state %}
`signalState` 與 `patchState`：輕量、不需要 store 類別的狀態。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/di %}
依賴注入與提供範圍，SignalStore 的 `providedIn` 與 `providers` 都遵守同一套規則。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/signals %}
Signals 的讀寫、`computed` 與 `effect`；SignalStore 建立在這些語意之上。
{% endblockquote %}

{% blockquote npm https://www.npmjs.com/package/@ngrx/signals %}
`@ngrx/signals` 的發布版本與 peer 依賴範圍。
{% endblockquote %}

## 自己專案怎麼核對

範例貼進專案後，建議對這幾點：循環依賴時的 `NG0200`、開發模式對原地 `push` 的凍結錯誤措辭、以及金額是否與手算一致。精確訊息字串以你的編譯器與執行期為準。

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## 區域 signal 與跨頁面狀態的分界

- 區域狀態（local state）
- 訊號狀態（signal state，`signalState`）
- 部分更新（partial update，`patchState`）
- 單例（singleton）
- 提供範圍（provider scope）
- 查詢參數（query params）
- 屬性向下傳遞（prop drilling；此處指跨路由硬傳）

## 根層 service 加 signal 能撐到哪裡

- 根層服務（root-provided service）
- 唯讀視圖（read-only view，`asReadonly`）
- 派生狀態（derived state，`computed`）
- 業務動作（business action）
- 狀態轉換（state transition）
- 循環依賴（circular dependency，`NG0200`）
- 依賴注入（dependency injection，DI）
- 快樂路徑（happy path）
- 門面（facade；遷移期的薄委派層）

## SignalStore 補上的是什麼

- 訊號儲存庫（SignalStore，`signalStore`）
- 初始狀態（initial state，`withState`）
- 計算屬性功能（`withComputed`）
- 方法功能（`withMethods`）
- 生命週期掛鉤功能（`withHooks`）
- 受保護狀態（protected state，`protectedState`）
- 私有成員（private store members，`_` 前綴）
- 深層訊號（deep signal，`DeepSignal`）
- 單一寫入口（single write entry）
- 伺服器狀態（server state）
- 樹搖（tree-shaking）

## 什麼時候值得引入

- 實體集合（entity collection，`withEntities`）
- 響應式方法（`rxMethod`）
- 可重用商店功能（`signalStoreFeature`）
- 經典儲存庫（classic NgRx Store）
- 動作（action）
- 歸約器（reducer）
- 選擇器（selector）
- 效果（effect）
- 動作群組（action group，`createActionGroup`）

## 用一天的 OrderDesk 操作驗收分界

- 作用域（scope）
- 驗收句（acceptance check）
- 現在式需求（present-tense requirement）

## 遷移時的最小可逆步驟

- 可逆遷移（reversible migration）
- 狀態型別抽出（state type extraction）
- 委派門面（delegating facade）

## 常見誤解速查

- 工具過早抽象（premature abstraction）
- 伺服器狀態快取（server-state caching）

## 把三道裂縫寫成可回歸的測試意圖

- 測試意圖（test intent）
- 狀態快照斷言（state snapshot assertion，`getState`）
- 寫入面（write surface）
- 架構約定（architecture convention）

## 決策卡：給程式碼審查用

- 決策卡（decision card）
- 審查證據（review evidence）
- 駁回藉口（rejected rationale）

## 與 Angular 其他狀態手段的快速定位

- 工具箱定位（toolbox positioning）
- HTTP 資源（HTTP resource）
- 表單模型（form model）

## 結語：這篇決定什麼、不決定什麼

- 認知成本（cognitive cost）
- 合法轉換（legal state transition）

## 再走一遍：從痛點句回推工具

- 痛點句（pain sentence）
- 恐懼句（fear sentence）
