---
title: 'Angular 22.2.7 元件與模板：Components、@if／@for 與 input／output'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - TypeScript
date: 2027-01-20 12:00:00
updated: 2027-01-20 12:00:00
---

![](assets/images/banner/angular.png)

Angular 22 系列的第二篇。沿用 OrderDesk 櫃檯頁，把「一個元件包辦全部」的訂單清單拆成清單頁、篩選列、訂單卡片與狀態徽章。本篇會講元件組成、模板四種綁定、控制流程 `@if`／`@for`／`@switch`／`@let`、內容投影，以及用 `input()`、`output()`、`model()` 做父子溝通。

閱讀順序：痛點 → 元件組成 → 模板綁定 → 控制流程 → 內容投影 → 輸入輸出 → 組裝 → 新舊對照與取捨 → 版本與名詞。

<!-- more -->

本系列共八篇：{% post_link angular-22-foundations 入門與專案 %} 已把專案、`bootstrapApplication` 與占位頁跑起來；本篇是元件與模板。{% post_link angular-22-signals 響應式狀態 %} 專講 `signal`、`computed`、`effect`（本篇只帶到最小用法）；{% post_link angular-22-di 依賴注入 %} 講服務共用；{% post_link angular-22-routing 路由 %}、{% post_link angular-22-forms 表單 %}、{% post_link angular-22-http HTTP 入門 %}、{% post_link angular-22-production 專業實務 %} 依序往後。型別細節見 {% post_link typescript-7-angular-idioms TypeScript 7 的 Angular 應用篇 %}；本篇假設你讀過 {% post_link typescript-7-foundations TypeScript 7 基礎 %}。

{% note warning %}
**版本鎖定**
本篇鎖定 Angular 22.2.7，TypeScript 用 Angular 22 要求的 6.0.3（不是 7.x，原因見入門篇），RxJS 只在對照舊寫法時出現。範例以 `strictTemplates` 開啟為前提；文中 NG／TS 錯誤碼與 Console 行為是編譯期／執行期原文。請在自己專案用 `ng serve` 對照畫面與節點是否被重建。
{% endnote %}

{% note info %}
**範例的跑法**
有檔名的程式碼區塊可存成同名檔案，放進 CLI workspace 的 `src/app/orders/`。領域型別 `Order`、`OrderItem`、`orderTotal` 沿用入門篇的 `order-model.ts`，這裡不重貼。模板的雙花括號插值只出現在程式碼圍欄裡，避免 Hexo 把它吃掉；正文一律寫「雙花括號」。
{% endnote %}

# 為什麼 OrderDesk 的清單頁要拆成元件

清單、篩選、卡片、徽章全塞進同一個元件也能跑，但每次改徽章顏色或篩選條件，都得把整份檔案讀一遍。拆元件不是「看到長就拆」，而是依「誰持有資料、誰只負責呈現、誰可以獨立測試」來切；下面先看全部寫在一起長什麼樣子，再定判斷標準。

## 一個元件包辦全部：能跑，但每次改動都要讀整份

入門篇最後留下一個占位的訂單頁。如果你照 Angular 的語法把需求直接寫進同一個元件：上面一個搜尋框，下面一排訂單，每張訂單有編號、客人、狀態徽章、品項、金額與出貨按鈕。第一版很自然會長這樣：

```ts src/app/orders/orders-page-mono.ts
// orders-page-mono.ts —— 還沒拆分的版本：清單、卡片、徽章、篩選全塞在同一個元件
import { Component, signal } from '@angular/core';
import { orderTotal, type Order } from './order-model';
import { demoOrders } from './orders-data';

@Component({
  selector: 'app-orders-page-mono',
  template: `
    <h2>待處理訂單</h2>
    <input placeholder="搜尋客戶" (input)="keyword.set($event.target.value)">
    @for (o of orders(); track o.id) {
      @if (o.customer.includes(keyword())) {
        <article class="card">
          <h3>{{ o.id }} {{ o.customer }}</h3>
          <span class="badge" [class.done]="o.status === 'shipped'">
            {{ o.status === 'placed' ? '待出貨' : o.status === 'shipped' ? '已出貨' : o.status === 'cancelled' ? '已取消' : '草稿' }}
          </span>
          <ul>
            @for (item of o.items; track item.sku) {
              <li>{{ item.name }}×{{ item.qty }}</li>
            }
          </ul>
          <strong>NT${{ total(o) }}</strong>
          @if (o.status === 'placed') {
            <button type="button" (click)="ship(o.id)">標記出貨</button>
          }
        </article>
      }
    }
  `,
})
export class OrdersPageMono {
  protected readonly orders = signal<readonly Order[]>(demoOrders);
  protected readonly keyword = signal('');
  protected readonly total = orderTotal;

  protected ship(id: string): void {
    this.orders.update((list) => list.map((o) => (o.id === id ? { ...o, status: 'shipped' as const } : o)));
  }
}
```

這份元件在 `strictTemplates` 開啟下可通過編譯，也能正常顯示。所以它不是「有 bug」，問題在後面的維護成本。

**解析**

- 狀態徽章的文字是三層巢狀三元運算：`placed` 轉「待出貨」、`shipped` 轉「已出貨」、`cancelled` 轉「已取消」，其餘是「草稿」。如果「訂單詳情頁」也要顯示同一個徽章，你只能把這段複製過去；改文字（例如「待出貨」改成「待處理」）就要在所有複製的地方各改一次，漏一處就是畫面不一致。
- 篩選、清單、卡片、徽章、出貨動作都在同一個模板與同一個類別裡。要改卡片的版面，你得在 40 行的模板裡找出哪一段是卡片；要單獨測「出貨按鈕只在 placed 顯示」，你得把整個頁面（包含搜尋框與資料來源）建起來。
- 兩層 `@for` 加一層 `@if` 讓模板的縮排已經很深；再加「已出貨的灰階樣式」「取消的刪除線」這類需求，模板會越來越像第一章手刻版的 `innerHTML` 字串，只是型別有檢查。
- 樣式沒有範圍：`.card`、`.badge` 是全域類名。另一個同事在別的頁面也寫了 `.badge`，兩邊會互相蓋。
- 兩個人同時改這個檔案，合併衝突是必然。

拆元件的目的不是「檔案變小」，而是讓每一塊畫面有一個明確的邊界：它收什麼資料、它對外說什麼事件、它的樣式只影響自己。

## 拆分的標準：資料誰擁有、誰只呈現、事件往哪走

拆元件有三個判斷問句，依序問：

- 這份資料的擁有者是誰？擁有者負責改它；其他元件只能讀，要改就通知擁有者。訂單陣列的擁有者是清單頁；卡片拿到的是「一張訂單」，自己不能改。
- 這塊畫面會在別處重用，或有自己明確的職責嗎？狀態徽章會出現在清單、詳情、對帳頁，值得獨立；清單外面那層邊框只出現一次，但它代表「版面容器」的職責，也可以獨立（下面的內容投影章）。
- 它有自己的互動狀態嗎？篩選列有「搜尋字串」與「狀態選單」兩個狀態；把它收進自己的元件，清單頁就不用知道輸入框怎麼運作。

{% mermaid graph TB %}
P["OrdersPage<br/>擁有 orders、keyword、status"] --> PN["OrderPanel<br/>版面容器（內容投影）"]
PN --> F["OrderFilter<br/>搜尋與狀態篩選"]
PN --> C["OrderCard × N<br/>呈現一張訂單"]
C --> B["OrderBadge<br/>顯示狀態文字與顏色"]
P -. "input：order" .-> C
C -. "output：ship" .-> P
P -. "model：keyword、status（雙向）" .-> F

classDef owner fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef view fill:#e8f4ff,stroke:#2b6cb0,color:#1a365d
classDef layout fill:#fff3cd,stroke:#664d03,color:#664d03
class P owner
class C,B,F view
class PN layout
{% endmermaid %}

圖中綠色是資料的擁有者，藍色是只呈現的元件，黃色是只提供版面的容器。實線是元件的包含關係，虛線是資料往下、事件往上的溝通。

**什麼時候不該拆**

- 一次性、不重用、而且很短的片段（三五行的模板）：留在原處，拆出去只是多一個檔案、多一個 `selector`、多一份輸入輸出契約。
- 兩塊畫面共享大量狀態、而且只會一起出現：先留在同一個元件，等第二個使用處真的出現再拆。過早拆分會逼你設計一堆輸入輸出，而且設計的依據只是猜測。
- 拆完之後每個元件都需要十個輸入：邊界切錯了，通常是把「一個職責」切成兩半。

## 本篇最後長出來的檔案

本篇會逐步寫出下面這組檔案（全部在 `src/app/orders/`，入門篇的 `order-model.ts` 是既有的）：

```text src/app/orders/
order-model.ts # 入門篇已有：Order、orderTotal
orders-data.ts # 示範資料（實務上來自 API）
order-badge.ts # 狀態徽章：input + computed
order-card.ts # 訂單卡片：input + output + 模板 + 樣式
order-card.html
order-card.css
order-filter.ts # 篩選列：model 雙向綁定
order-panel.ts # 版面容器：ng-content 內容投影
orders-page.ts # 清單頁：資料擁有者
orders-page.html
```

# 元件的組成：類別、模板、樣式與 metadata

Angular 元件由類別、模板、樣式與 `@Component` metadata 組成。metadata 決定 selector、匯入什麼、樣式怎麼封裝；編譯器再把模板與樣式變成指令與帶屬性的 CSS。下面從最小的 `OrderBadge` 看起，一路對到 DevTools 裡實際長什麼樣。

## 最小的元件：OrderBadge

先從最小的 `OrderBadge` 看起。它只做一件事：收一個訂單狀態，輸出對應的文字與顏色。

```ts src/app/orders/order-badge.ts
// order-badge.ts —— 最小的元件：訂單狀態標籤
import { ChangeDetectionStrategy, Component, computed, input } from '@angular/core';
import type { OrderStatus } from './order-model';

// 狀態代碼對應顯示文字；放在元件外，類別與模板共用
const LABELS: Record<OrderStatus, string> = {
  draft: '草稿',
  placed: '待出貨',
  shipped: '已出貨',
  cancelled: '已取消',
};

@Component({
  selector: 'app-order-badge',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<span class="badge" [class.done]="status() === 'shipped'">{{ label() }}</span>`,
  styles: `
    .badge { padding: 0.1rem 0.5rem; border-radius: 999px; background: #fefcbf; }
    .badge.done { background: #c6f6d5; }

  `,
})
export class OrderBadge {
  // 必填輸入：父元件沒給就是編譯錯誤
  readonly status = input.required<OrderStatus>();
  // 衍生值：status 變動才重算
  protected readonly label = computed(() => LABELS[this.status()]);
}
```

**解析**

- `@Component` 是裝飾器，參數物件就是元件的 metadata。`selector` 是模板裡的標籤名（`<app-order-badge>`）；前綴 `app-` 來自 CLI 的 `prefix` 設定，入門篇看過。
- 沒有 `standalone: true`、沒有 `imports`：Angular 22 的元件預設就是 standalone；這個元件的模板只用到原生 HTML，所以沒有東西要匯入。模板用到別的元件、指令或 pipe，就要列進 `imports`（下一節的 `OrderCard` 會看到）。
- `changeDetection: ChangeDetectionStrategy.OnPush`：在 22.2.7，不寫這一行也是 OnPush（入門篇用 CLI 的範本與型別驗證過），這裡明寫是為了讓讀者看得到這個選擇。意思是「只有輸入變了、事件發生了，或模板讀到的 signal 變了，才需要重新檢查這個元件」。
- `template` 是內嵌模板，`styles` 是內嵌樣式。短的模板適合內嵌；超過十來行就拆成 `templateUrl` 與 `styleUrl`，`OrderCard` 就是這樣。
- `input.required<OrderStatus>()` 宣告一個必填輸入，型別是 `OrderStatus`；讀取時要呼叫它：`status()`。它是 signal，所以可以放進 `computed`。
- `protected readonly label = computed(...)`：`computed` 是衍生值，只在依賴（`status()`）變了才重算，結果會被快取。`protected` 的意思是模板讀得到、但不是對外 API；`readonly` 保證欄位本身不會被重新指派（signal 裡面的值仍會變）。
- 這個元件沒有自己的資料，也沒有事件。它是純呈現元件：同樣的輸入永遠得到同樣的畫面，最容易測、最容易重用。

## 編譯後：元件是一份定義

模板不是在瀏覽器裡被解析的字串；`ngc` 在建置時就把它編成 JavaScript。看一眼 `OrderCard` 的編譯結果，可以知道每個 metadata 欄位最後去了哪裡（編譯輸出節錄，省略 `ɵsetClassMetadata` 那段與部分模板函式，排版稍微整理過）：

```js order-card.js（AOT 編譯輸出，節錄）
export class OrderCard {
  order = input.required(...(ngDevMode ? [{ debugName: "order" }] : []));
  compact = input(false, { ...(ngDevMode ? { debugName: "compact" } : {}), transform: booleanAttribute });
  ship = output();
  total = computed(() => orderTotal(this.order()), ...(ngDevMode ? [{ debugName: "total" }] : []));
  onShip() { this.ship.emit(this.order().id); }
  static ɵcmp = i0.ɵɵdefineComponent({
    type: OrderCard,
    selectors: [["app-order-card"]],
    hostVars: 2,
    hostBindings: function OrderCard_HostBindings(rf, ctx) {
      if (rf & 2) { i0.ɵɵclassProp("compact", ctx.compact()); }
    },
    inputs: { order: [1, "order"], compact: [1, "compact"] },
    outputs: { ship: "ship" },
    decls: 13, vars: 11,
    template: function OrderCard_Template(rf, ctx) {
      /* 建立階段（rf & 1）與更新階段（rf & 2） */
      if (rf & 2) {
        i0.ɵɵtextInterpolate2("", ctx.order().id, "　", ctx.order().customer);
        i0.ɵɵproperty("status", ctx.order().status);
        i0.ɵɵconditional(!ctx.compact() ? 5 : -1);
        i0.ɵɵtextInterpolate(i0.ɵɵpipeBind4(9, 6, ctx.total(), "TWD", "symbol", "1.0-0"));
        i0.ɵɵconditional((tmp_4_0 = ctx.order().status) === "placed" ? 10 : tmp_4_0 === "shipped" ? 11 : 12);
      }
    },
    dependencies: [OrderBadge, CurrencyPipe],
    styles: [".card[_ngcontent-%COMP%] { … }", ".compact[_nghost-%COMP%] .card[_ngcontent-%COMP%] { … }"]
  });
}
```

**解析**

- `inputs: { order: [1, "order"], compact: [1, "compact"] }`：每個輸入是一個「旗標加公開名稱」的陣列。查 22.2.7 的原始碼，旗標 1 是 `InputFlags.SignalBased`，0 是 `None`（舊式 `@Input()`），2 是 `HasDecoratorInputTransform`。所以 signal 輸入與舊式輸入在執行期走不同路徑；本篇後面的對照章會用到這個差異。
- `outputs: { ship: "ship" }`：輸出只是一張名稱表；事件怎麼發出去由 `output()` 回傳的物件負責。
- `hostBindings` 裡的 `classProp("compact", ctx.compact())`：那就是 `host: { '[class.compact]': 'compact()' }` 編出來的東西，宿主元素 `<app-order-card>` 上的 class 由它更新。
- 模板函式分成建立階段（`rf & 1`）與更新階段（`rf & 2`），入門篇已經看過；這裡看更新階段：每個綁定一行指令，`ɵɵproperty("status", …)` 就是 `[status]="order().status"`，`ɵɵconditional(…)` 就是 `@if` 與 `@switch`。
- `@if (!compact())` 變成 `ɵɵconditional(!ctx.compact() ? 5 : -1)`：條件成立就顯示編號 5 的區塊，不成立是 `-1`（不顯示）。`@switch` 變成一串用嚴格相等 `===` 比較的三元運算，選出區塊 10、11 或 12。也就是說 `@if`、`@switch` 是編譯期語法，不是執行期指令。
- `dependencies: [OrderBadge, CurrencyPipe]` 是元件 `imports` 被帶到執行期的樣子；樣式裡的 `%COMP%` 會在執行期換成元件的唯一識別字（下一節看實際的 DOM）。

## 樣式封裝：每個元件的 CSS 只作用在自己身上

編譯輸出裡的樣式有 `.card[_ngcontent-%COMP%]` 這種選擇器，這是樣式封裝（View Encapsulation）的預設模式 `Emulated`。`OrderCard` 渲染後的 DOM（節錄）：

```html DevTools Elements（節錄）
<app-order-card _nghost-ng-c944310296="">
  <article _ngcontent-ng-c944310296="" class="card">
    <header _ngcontent-ng-c944310296="">
      <h3 _ngcontent-ng-c944310296="">A-1001　王小明</h3>
      <app-order-badge _ngcontent-ng-c944310296="" _nghost-ng-c346627924="">
        <span _ngcontent-ng-c346627924="" class="badge">待出貨</span>
      </app-order-badge>
    </header>
    …
```

**解析**

- 宿主元素 `<app-order-card>` 有 `_nghost-ng-c944310296`，元件自己模板裡的每個元素有 `_ngcontent-ng-c944310296`。後面那串數字是每個元件各自一份的識別字：`OrderBadge` 的 `<span>` 帶的是它自己的 `c346627924`。
- 編譯後的 CSS 規則被改寫成 `.card[_ngcontent-ng-c944310296]`：只有帶這個屬性的元素才吃到。所以 `OrderCard` 的 `.card` 樣式不會漏到別的元件，別人的 `.badge` 也不會蓋到 `OrderBadge` 的 `<span>`，因為兩邊的屬性不同。
- 反過來，父元件的 CSS 預設也打不到子元件內部的元素：`OrdersPage` 的樣式寫 `.badge { color: red }`，選中的是帶 `OrdersPage` 識別字的元素，`OrderBadge` 裡的 `<span>` 不在其中。要調整子元件外觀，用 CSS 自訂屬性（`--badge-bg`）從外面傳進去，或讓子元件開一個輸入；不要用穿透選擇器硬打。
- `:host(.compact) .card` 是「宿主元素自己有 `compact` class 時」的選擇器，編譯成 `.compact[_nghost-%COMP%] .card[_ngcontent-%COMP%]`，與上一節的 `host: { '[class.compact]': 'compact()' }` 搭配：宿主上有沒有 class 由 TypeScript 決定，CSS 決定長什麼樣。
- `ViewEncapsulation` 的其他值是 `None`（樣式變全域）與 `ShadowDom`（用瀏覽器原生的 Shadow DOM）。預設的 `Emulated` 足夠 OrderDesk 用；`None` 與 `ShadowDom` 請在自己需求下再試，本篇不下結論。

## host 設定：在宿主元素上加 class 與事件

元件的模板決定「裡面」長什麼樣，但宿主元素本身（`<app-order-card>`）也需要綁定：例如依輸入加 class。`OrderCard` 用 `@Component` 的 `host` 欄位：

```ts src/app/orders/order-card.ts（節錄 host）
@Component({
  selector: 'app-order-card',
  // …
  host: { '[class.compact]': 'compact()' }, // 在宿主元素 <app-order-card> 上加 class
})
```

模板寫 `<app-order-card [order]="first" compact />` 時，宿主元素的 `className` 是 `compact`，卡片的內距從四邊各 12px 變成上下 4px、左右 12px（`getComputedStyle` 讀到 `4px 12px`）。`compact` 是 false 時宿主沒有任何 class。

**解析**

- `host` 欄位的 key 沿用模板的綁定語法：`'[class.compact]'` 是屬性綁定、`'(click)'` 是事件綁定，值是類別上的表達式。它是舊的 `@HostBinding()`、`@HostListener()` 裝飾器的替代；後者在 22.2.7 仍可編譯，但新程式碼用 `host`，因為所有綁定集中在 metadata，一眼看得完，編譯器也能對它做型別檢查。
- `host` 裡讀 signal 的方式與模板一樣：`compact()`。signal 變了，宿主的 class 會跟著更新（上面編譯輸出的 `hostBindings` 就是這段）。
- 為什麼不直接在 `<article class="card">` 上用 `[class.compact]`？因為 `compact` 需要影響宿主元素本身（例如讓外層 `@for` 的版面也知道這張卡是緊湊的）；只影響內部元素的樣式，放在模板裡就好。

## 生命週期：建構子、ngOnInit、afterNextRender 與清理

元件從建立到銷毀會依序經過幾個時間點，每個時間點能做的事不同。把事情放在錯的時間點，是「讀到空值」「找不到 DOM」「忘了清理」這幾類錯誤的共同來源。下面的 `Ticket` 元件在每個時間點印一行，掛在 `@if` 底下用按鈕切換：

```ts src/app/orders/lifecycle-demo.ts
import { Component, DestroyRef, OnDestroy, OnInit, afterNextRender, inject, input, signal } from '@angular/core';

declare const window: any;
const log = (s: string) => (window.__lifecycleLog ??= []).push(s);

@Component({
  selector: 'app-ticket',
  template: `<p>{{ order() }}</p>`,
})
export class Ticket implements OnInit, OnDestroy {
  readonly order = input.required<string>();

  constructor() {
    log('constructor：輸入還沒綁定');
    afterNextRender(() => log('afterNextRender：DOM 已經畫好，文字是 ' + document.querySelector('app-ticket p')?.textContent));
    inject(DestroyRef).onDestroy(() => log('DestroyRef.onDestroy：清理（和 ngOnDestroy 同一時機）'));
  }

  ngOnInit(): void {
    log('ngOnInit：order() = ' + this.order());
  }

  ngOnDestroy(): void {
    log('ngOnDestroy');
  }
}

@Component({
  selector: 'app-lifecycle-host',
  imports: [Ticket],
  template: `
    <button id="toggle" (click)="show.set(!show())">切換</button>
    @if (show()) {
      <app-ticket order="A-1001" />
    }
  `,
})
export class LifecycleHost {
  protected readonly show = signal(true);
  constructor() {
    window.__lifecycleLog = [];
  }
}
```

瀏覽器裡的執行順序：

```text 瀏覽器輸出
第一次載入：
 constructor：輸入還沒綁定
 ngOnInit：order() = A-1001
 afterNextRender：DOM 已經畫好，文字是 A-1001
按「切換」移除元件：
 ngOnDestroy
 DestroyRef.onDestroy：清理（和 ngOnDestroy 同一時機）
```

**解析**

- 建構子：類別剛被建立，輸入尚未綁定（上一節的 NG8118 與 NG0950 就是在這裡出事）。這裡適合做的事：宣告欄位、用 `inject()` 取得依賴、用 `computed()`、`effect()`、`afterNextRender()` 註冊之後才會執行的邏輯。不要在這裡讀輸入、不要碰 DOM。
- `ngOnInit`：第一次綁定完輸入之後執行一次，`order()` 已經有值。需要「用輸入決定一次性的初始化」（例如依訂單編號發第一個請求）放這裡。實作介面 `OnInit` 是為了讓編譯器檢查方法名稱沒拼錯。
- `afterNextRender`：下一次渲染完成後執行一次，此時 DOM 已經存在，可以量尺寸、聚焦、接第三方函式庫。它要在建構子裡註冊（需要注入內容），回呼在瀏覽器渲染後才跑；伺服器端渲染時不會執行，這正是「碰 DOM 的程式不要寫在建構子」的原因（SSR 見專業實務篇）。
- 清理：`ngOnDestroy` 與 `DestroyRef.onDestroy` 都在元件被銷毀時執行；順序是 `ngOnDestroy` 在前。`DestroyRef` 的好處是可以在任何有注入內容的地方註冊（不限於元件類別），包括寫成可重用的函式；清理計時器、取消訂閱、解除全域事件，都放這裡。
- 元件被 `@if` 移除時會真的銷毀；再切換回來是全新的實例，會重新走一遍建構子與 `ngOnInit`，本地狀態歸零。這與 `[hidden]` 只是隱藏不同。
- 其他生命週期方法（`ngOnChanges`、`ngDoCheck`、`ngAfterViewInit` 等）本篇不逐一展開；signal 輸入加 `computed`、`effect` 取代了 `ngOnChanges` 的大部分用途，`afterNextRender` 取代了 `ngAfterViewInit` 的大部分用途。舊程式碼裡看到它們，知道它們仍然存在即可。

## viewChild：從類別取得模板裡的元素

有些事只能用 DOM API 做：聚焦輸入框、捲動到某個位置、量尺寸。模板負責畫面，類別怎麼拿到模板裡的某個元素？答案是 `viewChild()`：以模板參考變數的名稱（或元件類別）查詢，回傳 signal。

```ts src/app/orders/search-box-demo.ts
import { Component, ElementRef, afterNextRender, signal, viewChild } from '@angular/core';

@Component({
  selector: 'app-search-focus-demo',
  template: `
    <input #kw type="search" placeholder="搜尋客戶" (input)="keyword.set($event.target.value)">
    <button id="reset" type="button" (click)="reset()">清除並回到搜尋框</button>
    <p id="kwout">關鍵字：{{ keyword() }}</p>
  `,
})
export class SearchFocusDemo {
  protected readonly keyword = signal('');
  // 以模板參考變數名稱 'kw' 取得 <input>；找不到時 .required 會在讀取時拋錯
  private readonly box = viewChild.required<ElementRef<HTMLInputElement>>('kw');

  constructor() {
    // 畫面第一次畫好後，自動聚焦搜尋框
    afterNextRender(() => this.box().nativeElement.focus());
  }

  protected reset(): void {
    this.keyword.set('');
    this.box().nativeElement.value = '';
    this.box().nativeElement.focus();
  }
}
```

瀏覽器裡可見的行為：

```text 瀏覽器輸出
載入後：document.activeElement 是 INPUT（type=search），afterNextRender 聚焦成功
輸入「王」：畫面顯示「關鍵字：王」
把焦點移到按鈕後按「清除並回到搜尋框」：「關鍵字：」、input.value 是空字串、activeElement 是 INPUT
```

**解析**

- `viewChild.required<ElementRef<HTMLInputElement>>('kw')` 以模板裡的 `#kw` 查詢，回傳 `Signal<ElementRef<HTMLInputElement>>`；`.required` 版本找不到時讀取會拋錯，不用處理 `undefined`；沒有 `.required` 的版本型別是 `ElementRef | undefined`。
- `ElementRef.nativeElement` 才是真正的 DOM 元素。因為只有第一次渲染之後查詢結果才有值，所以聚焦放在 `afterNextRender` 裡，不是建構子（建構子裡讀會拿不到）。
- 兩件事容易搞混：能用綁定做的事（顯示文字、設屬性）不要用 `viewChild` 去改 DOM，那會繞過 Angular 的更新機制。`viewChild` 留給「命令式」的 DOM 操作：聚焦、捲動、量測、呼叫某個子元件的方法。
- `reset()` 同時做了兩件事：清掉 signal，並且把輸入框的 `value` 清空。因為這個輸入框沒有用 `[value]` 綁定（它是單向：輸入框改 signal，signal 不回頭寫輸入框），所以需要手動清；`OrderFilter` 的搜尋框用的是 `[value]="keyword()"` 加 `(input)`，兩個方向都接上，就不用手動清。
- 與舊寫法的對照：舊的 `@ViewChild('kw') box!: ElementRef` 是裝飾器、型別要自己用 `!` 或 `?` 處理、值在 `ngAfterViewInit` 之後才有。signal 版本回傳 signal，可以放進 `computed` 與 `effect`；舊的 `@ViewChild`、`@HostBinding`、`@HostListener` 在 22.2.7 仍可編譯通過。
- `viewChildren()`（複數）回傳符合條件的所有元素或元件組成的陣列 signal，`contentChild()` 與 `contentChildren()` 查的是「投影進來的內容」；它們在 22.2.7 的型別宣告裡存在；細節本篇不逐一展開。


# 模板綁定：插值、屬性、事件、pipe 與 @let

模板綁定決定資料怎麼流向畫面、畫面事件怎麼流回類別。插值與屬性綁定往下傳，事件綁定往上回；`pipe` 負責顯示層轉換，`@let` 則讓同一個表達式不必寫兩遍。寫錯的地方，多數會在 `strictTemplates` 建置時就被擋下。

## 插值：輸出的是文字

雙花括號插值是最常用的綁定：它把表達式的結果轉成文字，放進文字節點。下面用一個展示各種值的元件，把每一行的輸出貼在後面：

```ts src/app/orders/interpolation-demo.ts
import { Component, signal } from '@angular/core';
import { DatePipe, DecimalPipe, UpperCasePipe } from '@angular/common';
import { orderTotal, type Order } from './order-model';
import { demoOrders } from './orders-data';

@Component({
  selector: 'app-interpolation-demo',
  imports: [DatePipe, DecimalPipe, UpperCasePipe],
  template: `
    <pre id="out">
      null：[{{ nothing }}] undefined：[{{ missing }}] 物件：[{{ obj }}] 陣列：[{{ list }}] 布林：[{{ flag }}] 數字運算：[{{ 450 * 2 + 480 }}] 三元：[{{ flag ? '是' : '否' }}] 空值合併：[{{ missing ?? '預設' }}] 可選鏈：[{{ order()?.customer }}] 日期：[{{ when | date: 'yyyy/MM/dd HH:mm' }}] 數字：[{{ 1234567.891 | number: '1.0-1' }}] 大寫：[{{ 'ship' | uppercase }}]
    </pre>
    <pre id="vars">
      @for (o of ordersList; track o.id; let i = $index, c = $count, f = $first, l = $last, e = $even) {
        {{ i }}/{{ c }}first={{ f }}last={{ l }}even={{ e }} {{ o.id }}
      }
    </pre>
    <pre id="set">
      @for (tag of tags; track tag) {
        tag：{{ tag }}
      }
    </pre>
    <pre id="let">
      @let total = orderTotal(first);
      @let big = total >= 1000; total= {{ total }} big= {{ big }}
    </pre>
  `,
})
export class InterpolationDemo {
  protected readonly nothing = null;
  protected readonly missing = undefined;
  protected readonly obj = { a: 1 };
  protected readonly list = ['a', 'b'];
  protected readonly flag = true;
  protected readonly order = signal<Order | undefined>(undefined);
  protected readonly when = new Date(2027, 0, 20, 12, 30);
  protected readonly ordersList = demoOrders.slice(0, 3);
  protected readonly tags = new Set(['新客', '回頭客', '新客']);
  protected readonly first = demoOrders[0]!;
  protected readonly orderTotal = orderTotal;
}
```

渲染後 `#out` 的文字是（逐行對應上面的模板）：

```text 瀏覽器輸出（#out 的 textContent）
null：[]
undefined：[]
物件：[[object Object]]
陣列：[a,b]
布林：[true]
數字運算：[1380]
三元：[是]
空值合併：[預設]
可選鏈：[]
日期：[2027/01/20 12:30]
數字：[1,234,567.9]
大寫：[SHIP]
```

**解析**

- `null` 與 `undefined` 輸出空字串，不是 `"null"`；物件輸出 `[object Object]`（呼叫了 `toString()`）；陣列輸出以逗號串接的字串。模板不會替你格式化物件，要顯示資料的某個欄位就寫 `order().customer`。
- 表達式支援算術、三元運算、`??`（空值合併）與 `?.`（可選鏈），但它不是完整的 JavaScript。三個不合法寫法的編譯期訊息如下：

```text 編譯輸出（節錄）
error NG5002: Parser Error: Unexpected token 'Date' at column 6 in [ new Date() ]
error NG5002: Parser Error: Binding expression cannot contain chained expression at column 5 in [ a; b ]
error NG5002: Parser Error: Unexpected end of expression: order().items.length++ at the end of the expression [ order().items.length++ ]
```

- 這三個依序是：不能用 `new`、插值裡不能用分號串多個表達式、不能用 `++`／`--`（模板表達式不該有副作用）。事件綁定（下一節）的規則比較寬，可以用分號串多個陳述式與賦值。
- 箭頭函式在 22.2.7 可用：模板寫 `orders().filter(o => o.status === 'placed').length` 可通過編譯，畫面顯示「待出貨 2 張」。舊教學「模板不能寫箭頭函式」已過時；但可用不代表該用：統計、過濾這類邏輯放進類別的 `computed()`，模板只讀結果，才有快取、也才好測。
- 安全性：插值輸出文字節點，不是 HTML。入門篇手刻版踩到的注入字串 `<img src=x onerror=…>`，放進 `demoOrders` 的 A-1005 後，渲染後 `<h3>` 的文字就是那一整串字，分頁標題維持「OrderDesk 櫃檯」沒有被改掉。要輸出 HTML 必須明確寫 `[innerHTML]`，並且仍會經過 Angular 內建的清理（sanitization）；入門篇有同一個觀察，這裡不重複。

## 屬性綁定：綁的是 DOM 屬性，不是 HTML 屬性

方括號語法把表達式的結果設給「DOM 元素的屬性（property）」或子元件的輸入。HTML 標記上寫的叫「屬性（attribute）」，兩者在多數情況對得上，但不是同一個東西：attribute 是標記上的初始值，property 是 DOM 物件上的目前狀態。下面把兩種寫法並排，對照實際的 DOM：

```ts src/app/orders/disabled-demo.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-disabled-binding-demo',
  template: `
    <button id="wrong" disabled="status() !== 'placed'">沒加方括號</button>
    <button id="right" [disabled]="status() !== 'placed'">有加方括號</button>
  `,
})
export class DisabledBindingDemo {
  protected readonly status = signal<'placed' | 'shipped'>('placed');
}
```

狀態是 `placed`，所以「有加方括號」的按鈕理當可以按、「沒加方括號」的按鈕理當也要可以按。實際在瀏覽器裡讀到：

```text 瀏覽器輸出
沒加方括號：button.disabled = true ，getAttribute('disabled') = "status() !== 'placed'"
有加方括號：button.disabled = false，getAttribute('disabled') = null
```

**解析**

- 錯：`disabled="status() !== 'placed'"` 沒有方括號，那就是一個普通的 HTML 屬性，值是那串字面文字。HTML 的布林屬性只看「有沒有出現」，不看值，所以按鈕永遠被停用。這個寫法不會有編譯錯誤，也沒有警告，因為它是合法的 HTML。
- 對：`[disabled]="status() !== 'placed'"` 把 `false` 設給按鈕的 `disabled` 屬性，屬性是 false，標記上也沒有 `disabled` 這個 attribute。
- 判斷原則：要「計算」就一定要方括號。看到「值是字面文字」的行為，先檢查有沒有漏掉括號。

方括號左邊不只是 DOM 屬性名稱，還有幾種前綴。放在同一個元件裡，渲染結果的 `outerHTML` 如下：

```ts src/app/orders/binding-demo.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-fulfillment-binding-demo',
  template: `
    <div id="fulfillment"
    [class.done]="done()"
    [style.width.px]="width()"
    [attr.aria-label]="'完成度 ' + width() + ' 像素'"
    [attr.data-sku]="sku()"
    [hidden]="!done()">
      進度
    </div>
    <input id="kw" [value]="kw()">
    <img id="pic" [src]="url()" [alt]="'商品圖'">
  `,
})
export class FulfillmentBindingDemo {
  protected readonly done = signal(true);
  protected readonly width = signal(120);
  protected readonly sku = signal('TEA-01');
  protected readonly kw = signal('烏龍');
  protected readonly url = signal('data:image/gif;base64,R0lGODlhAQABAAAAACw=');
}
```

```html 瀏覽器輸出
<div id="fulfillment" class="done" aria-label="完成度 120 像素" data-sku="TEA-01" style="width: 120px;">進度</div>
<input id="kw">
<!-- input.value === "烏龍"，getAttribute('value') === null -->
<img id="pic" src="data:image/gif;base64,R0lGODlhAQABAAAAACw=" alt="商品圖">
```

- `[class.done]="done()"`：條件成立才有這個 class，其他 class 不受影響。
- `[style.width.px]="width()"`：設單一樣式屬性，`.px` 是單位後綴，輸出 `width: 120px`。
- `[attr.aria-label]` 與 `[attr.data-sku]`：沒有對應 DOM 屬性的才用 `attr.` 前綴，直接設標記上的 attribute；無障礙的 `aria-*` 與自訂的 `data-*` 是最常見的情況。
- `[hidden]="!done()"`：`done()` 是 true，所以 `hidden` 屬性是 false，標記上沒有 `hidden`。
- `[value]="kw()"`：輸入框顯示「烏龍」，但標記上沒有 `value` attribute（`getAttribute('value')` 是 `null`）。這就是 property 與 attribute 的差別：Angular 設的是 DOM 屬性，所以輸入框的目前值會對，而 HTML 標記上看不到。

綁定子元件的輸入也是同一個語法：`<app-order-badge [status]="order().status" />`。型別會被檢查：

```text 編譯輸出
src/app/orders/n2.ts:10:23 - error TS2322: Type '"oops"' is not assignable to type 'OrderStatus'.
10 <app-order-badge [status]="'oops'" />
```

## 事件綁定：$event 的型別

圓括號語法監聽事件：`(click)="onShip()"`。事件綁定的右邊是「陳述式」，所以可以賦值與串接多個：`(click)="x = 1; y = 2"` 編譯通過（編譯期可通過）；同樣的寫法放進插值就是上一節的 `NG5002`。

事件物件用 `$event` 取得。它的型別要看事件與元素的組合，故意寫成型別不符時，編譯期錯誤會帶出 `$event` 的型別：

```text 編譯輸出（把 $event 傳給只收 number 的函式，節錄）
<input (input)="f($event)"> Argument of type 'InputEvent' is not assignable to parameter of type 'number'.
<input (input)="f($event.target)"> Argument of type 'HTMLInputElement' is not assignable to parameter of type 'number'.
<input (input)="f($event.target.value)"> Argument of type 'string' is not assignable to parameter of type 'number'.
<input (input)="f($event.currentTarget)"> Argument of type 'EventTarget | null' is not assignable to parameter of type 'number'.
<div (click)="f($event.target)"> Argument of type 'EventTarget | null' is not assignable to parameter of type 'number'.
<select (change)="f($event.target)"> Argument of type 'EventTarget | null' is not assignable to parameter of type 'number'.
<button (click)="f($event)"> Argument of type 'PointerEvent' is not assignable to parameter of type 'number'.
<button (keydown)="f($event)"> Argument of type 'KeyboardEvent' is not assignable to parameter of type 'number'.
<button (keyup.enter)="f($event)"> Argument of type 'Event' is not assignable to parameter of type 'number'.
```

**解析**

- 在 `<input>` 上監聽 `(input)`，`$event.target` 的型別是 `HTMLInputElement`，所以 `$event.target.value` 可以直接用，不需要斷言。`OrderFilter` 的搜尋框就是這樣寫的：`(input)="keyword.set($event.target.value)"`。這是編譯器對 input 事件的特別處理（約自 20.2 起）。舊教學常見的 `($event.target as HTMLInputElement).value` 在模板裡寫不出來：編譯期報 `NG5002: Parser Error: Missing closing parentheses`，模板表達式不支援 `as`；現在對 input 事件也不再需要。
- 但這個斷言不是處處成立：`<div (click)>` 與 `<select (change)>` 的 `target` 仍然是 `EventTarget | null`，`currentTarget` 也是。結論是「只有 input 元素的 input 事件被特別處理」；其他元素／事件組合不要假設同樣型別。
- 沒有被特別處理時，標準做法是模板參考變數（template reference variable）：`<select #st (change)="onStatus(st.value)">`，`#st` 指向那個 `<select>` 元素，型別是 `HTMLSelectElement`，`st.value` 是 `string`。`OrderFilter` 的狀態選單就是這樣。
- `(keyup.enter)` 是「按鍵過濾」的語法：只在放開 <kbd>Enter</kbd> 時觸發，但 `$event` 的型別是 `Event`，不是 `KeyboardEvent`。需要 `$event.key` 時改用 `(keyup)` 再自己判斷。
- `$any($event.target.value)` 這類逃生口也存在，但會關掉型別檢查；`OrderFilter` 選擇另一條路：把 `string` 傳進方法，在方法裡用 `FILTERS.find((f) => f === value)` 確認它真的是合法的篩選值才寫回，不用任何型別斷言。

## Pipe：模板內的格式轉換

Pipe 用直線符號接在表達式後面，把值轉成適合顯示的樣子。`OrderCard` 用 `currency`：

```html order-card.html（節錄）
<strong>{{ total() | currency: 'TWD' : 'symbol' : '1.0-0' }}</strong>
```

內建 pipe 要先匯入才能用。若把 `CurrencyPipe` 從 `imports` 拿掉，編譯期訊息是：

```text 編譯輸出
error NG8004: No pipe found with name 'currency'.
To fix this, import the "CurrencyPipe" class from "@angular/common" and add it to the "imports" array of the component.
15 <p>{{ 1280 | currency }}</p>
```

匯入後，五張卡片的金額會是 `NT$1,280`、`NT$560`、`NT$560`、`NT$450`、`NT$320`。前一節的 `interpolation-demo` 還有 `date`、`number`、`uppercase` 三個 pipe：`'yyyy/MM/dd HH:mm'` 輸出 `2027/01/20 12:30`、`'1.0-1'` 把 1234567.891 輸出 `1,234,567.9`、`uppercase` 把 `ship` 輸出 `SHIP`。

**解析**

- 參數用冒號串接：`currency: 'TWD' : 'symbol' : '1.0-0'` 依序是貨幣代碼、顯示方式、數字格式（最少整數位、最少小數位到最多小數位，`1.0-0` 是不要小數）。`'symbol'` 在預設的 en-US 地區設定下，TWD 顯示成 `NT$`。要顯示成 `$` 或「元」，換顯示方式或改地區設定，後者屬於應用層設定，這裡不展開。
- pipe 與 `computed` 的分工：只改變「顯示」而不影響邏輯的格式化（金額、日期、大小寫）放 pipe；牽涉判斷與統計的放 `computed`。同一個值需要在類別裡也用到時，不要用 pipe。
- 自訂 pipe 是 `@Pipe` 裝飾的類別，同樣要加進使用者的 `imports`。官方文件說 pipe 預設是「純」的（pure），輸入沒變就不重算；細節不展開。

## @let：模板內的區域變數

同一個運算在模板裡要用兩次以上時，可以用 `@let` 宣告區域變數。上面 `interpolation-demo` 的 `#let` 區塊：

```html interpolation-demo.ts（節錄 #let）
@let total = orderTotal(first);
@let big = total >= 1000; total= {{ total }} big= {{ big }}
```

渲染結果是 `total=1280 big=true`。`@let` 也會隨依賴更新。它有兩條護欄，故意各違反一次時編譯器會回報：

```text 編譯輸出
src/app/orders/n4.ts:12:22 - error NG8015: Cannot assign to @let declaration 'n'.
12 <button (click)="n = 5">x</button>

src/app/orders/n4.ts:11:5 - warning NG8112: NG8112: @let doubled is declared but its value is never read.
11 @let doubled = n * 2;
```

**解析**

- `@let` 是唯讀的：在事件綁定裡指派會得到 `NG8015`（錯誤，建置失敗）。要改狀態就改 signal，`@let` 只負責「讀」。
- 宣告了卻沒讀到會得到 `NG8112`，注意它是 `warning`，不會讓建置失敗，但終端機會有黃字；這種「擴充診斷」預設都是警告。
- 作用範圍只在宣告它的那一份模板（以及往下的子區塊），類別裡讀不到；要在 TypeScript 裡用同一個值，就寫成 `computed()`。
- 取捨：運算很短、只在這份模板用 → `@let`；要在類別裡測、要在多個模板共用 → `computed()`。`@let` 的另一個好用處是把 signal 呼叫的結果取一個名字（`@let s = status();`），後面的 `@switch` 小節會看到它有型別上的好處。

## 嚴格模板檢查：錯在建置時被抓到

上面的錯誤都不是執行到才發現的：模板被編譯成 TypeScript 能檢查的形態，`ngc` 在建置時就把型別不符、拼錯、漏匯入的地方指出來。整理成「看到什麼 → 通常的原因」，回查用：

- `NG8001`／`NG8002`：模板用了沒有匯入的元件、或綁了元件沒有的輸入（入門篇有完整訊息）。
- `NG8004`：用了沒匯入的 pipe。
- `NG8008`：必填輸入沒有被提供（輸入輸出章）。
- `NG8015`：對 `@let` 指派。
- `NG5002`：模板語法錯誤（`@for` 沒有 `track`、插值裡寫了 `new`）。
- `TS2322`、`TS2345`、`TS2339`：型別不符、參數不符、屬性不存在；訊息來自 TypeScript，行與欄對的是模板檔。
- 只有警告、不會失敗建置的：`NG8112`（`@let` 沒用到）、`NG8113`（`imports` 裡有沒用到的）、`NG8109` 與 `NG8117`（signal 沒加括號）。

最後一類值得多看一眼，因為警告最容易被忽略。把 signal 忘了加括號的幾種寫法並排編譯（`order` 是 `input.required<Order>()`）：

```text 編譯輸出（節錄）
<h3>{{ order.id }}</h3>
 error TS2339: Property 'id' does not exist on type 'InputSignal<Order>'.
<h4>{{ order }}</h4>
 warning NG8109: order is a function and should be invoked: order()
 warning NG8117: Function in text interpolation should be invoked: order().
```

- 讀欄位（`order.id`）是錯誤：signal 本身沒有 `id`。
- 直接插值整個 signal（只寫 `order`、不加括號）只是警告：因為「把函式轉成文字」在語法上是合法的，畫面上會出現函式的原始碼文字。
- `@if (cart.isEmpty)`（缺括號）在 22.2.7 是 `TS2774`（錯誤：這個條件永遠為真），`[disabled]="cart.isEmpty"` 則只是 `NG8109` 警告，而且從語意推得畫面行為是錯的（函式本身永遠是真值，按鈕會永遠被停用；依編譯診斷與 JavaScript 真值規則）。

所以專案的 CI 不要忽略警告：`tsconfig.json` 的 `angularCompilerOptions` 底下有 `extendedDiagnostics` 設定可以調整類別；設成 `error` 的細節以官方文件為準。

# 控制流程：@if、@for 與 @switch

模板裡的條件、列表與多選一，現在用內建的 `@if`、`@for`、`@switch` 寫，不再依賴 `CommonModule` 的 `*ngIf`／`*ngFor`。`@for` 的 `track` 必填；選錯鍵時，畫面上會出現「狀態黏在錯的列上」這類難抓的 bug。

## @if：條件、else 與 as 別名

控制流程是 Angular 模板語言內建的區塊語法，不需要匯入任何東西。`OrderCard` 用 `@if (!compact())` 決定要不要顯示品項清單：

```html order-card.html（節錄 @if）
@if (!compact()) {
  <ul>
    @for (item of order().items; track item.sku) {
      <li>{{ item.name }}×{{ item.qty }}</li>
    }
  </ul>
}
```

`@if` 可以接 `@else if` 與 `@else`；條件是一般的表達式，使用 JavaScript 的真值規則，所以 `@if (count())` 在 `count()` 是 0 時不顯示，這是容易誤判的地方：要判斷「有值」就寫 `count() !== undefined`。

`@if` 最實用的是 `as` 別名：判斷與取值合在一起，並且在區塊內縮小型別。先看沒有它會怎樣。清單頁有一個「目前選取的訂單」，型別是 `Order | undefined`：

```html selected-demo.html（@if as 別名）
@if (selected(); as o) {
  <p id="alias">{{ o.id }}</p>
} @else {
  <p id="alias">尚未選取</p>
}
```

在 `OrderCard` 的 `[order]` 輸入（必填、型別 `Order`）上直接傳 `selected()`：

```text 編譯輸出
src/app/orders/p1.ts:9:22 - error TS2322: Type 'Order | undefined' is not assignable to type 'Order'.
 Type 'undefined' is not assignable to type 'Order'.
9 <app-order-card [order]="selected()" />
```

**解析**

- 錯：把 `Order | undefined` 傳給只收 `Order` 的輸入，編譯錯誤；這正是必填輸入的價值，「還沒選」這個狀態不能偷偷流進卡片。
- 勉強：在類別或模板用非空斷言 `selected()!`，把錯誤壓下去。選取狀態一旦真的是 `undefined`，卡片裡的 `order().id` 會在執行期炸掉。
- 對：`@if (selected(); as o) { <app-order-card [order]="o" /> }`。在區塊內 `o` 的型別是 `Order`，區塊外根本讀不到它；`@else` 區塊可以放「尚未選取」的提示。兩種寫法放在同一個模板時，只有沒包 `@if` 的那一行報錯。
- 機制：`@if` 編成 `ɵɵconditional(條件 ? 區塊編號 : -1)`（本章開頭的編譯輸出）；條件為真才建立區塊的 DOM，變成假就銷毀。這與 `[hidden]` 不同：`[hidden]` 是一直存在、只是看不見的節點。區塊裡有元件時，條件變假元件會被銷毀，再變真會重新建立（本地狀態歸零）。

## @for：track、$index 與 @empty

重複顯示用 `@for`。`track` 是必填的：

```html order-card.html（節錄 @for）
@for (item of order().items; track item.sku) {
  <li>{{ item.name }}×{{ item.qty }}</li>
}
```

沒寫 `track` 的後果：

```text 編譯輸出
src/app/orders/n1.ts:7:5 - error NG5002: @for loop must have a "track" expression
7 @for (o of orders()) {
```

`track` 是這一項的「身分」。資料更新時，Angular 用它判斷哪一列是原來那一列：身分沒變的列，DOM 節點重用、只更新內容；身分不在新資料裡的列，銷毀；新出現的身分，建立。選什麼當身分，直接決定畫面上有沒有狀態錯位。用三列做對照：每列有一個輸入框（使用者打的字存在 DOM 上，不在資料裡）。在第二列（A-1002）輸入「備註-給1002」，然後移除第一列（A-1001），分別用 `track $index` 與 `track o.id` 各跑一次：

```ts src/app/orders/track-demo.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-track-identity-demo',
  template: `
    <button id="drop" (click)="drop()">移除第一筆</button>
    <h2>track $index</h2>
    <ul id="by-index">
      @for (o of rows(); track $index) {
        <li>
          <label>
            {{ o.id }}
            <input>
          </label>
        </li>
      }
    </ul>
    <h2>track o.id</h2>
    <ul id="by-id">
      @for (o of rows(); track o.id) {
        <li>
          <label>
            {{ o.id }}
            <input>
          </label>
        </li>
      }
    </ul>
  `,
})
export class TrackIdentityDemo {
  protected readonly rows = signal([{ id: 'A-1001' }, { id: 'A-1002' }, { id: 'A-1003' }]);
  protected drop(): void {
    this.rows.update((list) => list.slice(1));
  }
}
```

```text 瀏覽器輸出（label 文字｜輸入框內容）
移除前 track $index：A-1001｜ A-1002｜備註-給1002 A-1003｜
移除前 track o.id ：A-1001｜ A-1002｜備註-給1002 A-1003｜
移除第一列之後
 track $index：A-1002｜ A-1003｜備註-給1002
 track o.id ：A-1002｜備註-給1002 A-1003｜
```

**解析**

- 錯：`track $index`。移除第一列後，資料變成 `[A-1002, A-1003]`，索引 0 還是索引 0、索引 1 還是索引 1，所以 Angular 認為「兩列都還在，只是內容變了」，節點全部重用。結果輸入框裡的「備註-給1002」留在第二個節點上，而第二個節點現在顯示的是 A-1003：使用者寫給 A-1002 的備註，出現在 A-1003 旁邊。這個錯誤很安靜：沒有警告、資料沒有錯，畫面只是對錯了人。
- 勉強：`track o`（以物件的參考當身分）。不可變更新時只要某筆資料換成新物件，那一列就被當成「新的一列」。對照：三筆資料，只把 A-1002 換成新物件（`{ ...o, note: '已更新' }`），`track o` 的結果是 A-1001 與 A-1003 的 `<li>` 節點保留，A-1002 的 `<li>` 是「新節點」，`track o.id` 則三個節點都保留。也就是說 `track o` 在不可變更新下，被改的那一列會整列銷毀重建，輸入框與焦點會跟著消失。物件本身是穩定參考（例如從不被取代的清單）時才適合。
- 對：`track o.id`，用資料自己的穩定唯一識別。移除第一列後，A-1002 的節點被保留並移到第一位，輸入框裡的字跟著 A-1002 走。
- 機制：`track` 編成一個函式 `($index, $item) => $item.sku`，傳給 `ɵɵrepeaterCreate` 當第六個參數（本章開頭的輸出有它）。Angular 對新舊兩份集合用這個函式算出的鍵做比對，鍵相同的重用節點。
- `track $index` 並非完全不能用：清單永遠只在尾端增減、而且每一列沒有本地狀態時，它不會出錯；但你得確定這兩個前提永遠成立，通常不值得。

資料本身有重複的鍵會怎樣？兩筆品項共用同一個 `sku`、用 `track item.sku` 渲染時：第一次渲染沒有任何警告；觸發一次更新（把陣列複製成新陣列）之後，瀏覽器 Console 出現：

```text 瀏覽器 Console
NG0955: The provided track expression resulted in duplicated keys for a given collection. Adjust the tracking expression such that it uniquely identifies all the items in the collection. Duplicated keys were: 
key "TEA-01" at index "0" and "1". Find more at https://v22.angular.dev/errors/NG0955
```

這是 `console.warn`，只在開發模式出現，而且常見情況是「第一次渲染不報、後續更新才報」（原因是比對邏輯只在新舊集合都有內容時才走，從 `@angular/core` 原始碼看到的）。所以不要把「Console 乾淨」當成「鍵沒重複」的證據；真正的保證是資料層就確保 id 唯一。

`@for` 區塊內的隱含變數與 `@empty`：

```text 瀏覽器輸出（#vars，@for (o of ordersList; track o.id; let i = $index, c = $count, f = $first, l = $last, e = $even)）
0/3 first=true last=false even=true A-1001
1/3 first=false last=false even=false A-1002
2/3 first=false last=true even=true A-1003
```

- 可用的變數：`$index`、`$count`、`$first`、`$last`、`$even`、`$odd`，用 `let 別名 = $變數` 取名，多個用逗號分隔。
- `@empty` 區塊在集合為空時顯示，取代舊寫法 `*ngIf="list.length > 0; else empty"` 那一整套。`OrdersPage` 的「沒有符合條件的訂單」就是它。
- `@for` 可以迭代任何可迭代物件：用 `new Set(['新客', '回頭客', '新客'])` 迭代，輸出兩列（Set 本來就去重）。但一般物件不可以：`@for (x of config(); track x)`（`config()` 是 `{ a: number }`）得到 `TS2488: Type '{ a: number; }' must have a '[Symbol.iterator]()' method that returns an iterator`。要迭代物件的鍵值，先在類別用 `Object.entries` 轉成陣列。

## @switch：多選一與完整性檢查

條件是對同一個值逐一比對時，用 `@switch`。`OrderCard` 用它決定右下角的動作：

```html order-card.html（節錄 @switch）
@switch (order().status) {
  @case ('placed') {
    <button type="button" (click)="onShip()">標記出貨</button>
  }
  @case ('shipped') {
    <span class="muted">已出貨</span>
  }
  @default {
    <span class="muted">無可用動作</span>
  }
}
```

編譯輸出裡它是 `(tmp = status) === "placed" ? 10 : tmp === "shipped" ? 11 : 12`：用嚴格相等比較，沒有「貫穿」（fall through）；每個 `@case` 一個區塊，不用 `break`。

`@switch` 還有一個 `*ngSwitch` 沒有的能力：把 `@default` 寫成 `@default never;`，要求編譯器檢查「聯合型別的每個成員都有對應的 `@case`」。以後 `OrderStatus` 多一個狀態、模板漏寫 `@case`，建置會直接失敗，而不是靜默掉進「其他」。

要讓這道檢查生效，必須同時滿足兩件事：（1）`@switch` 的對象是變數或屬性路徑，不能直接寫 `status()` 這種呼叫；（2）每個可能的值都有 `@case`。下面依序看「呼叫形式」「漏 case」「寫對」三種結果。

先看直覺寫法——四個狀態都列了，卻直接 `@switch (status())`：

```html s1.ts（錯：對函式呼叫做 @default never）
@switch (status()) {
  @case ('draft') {
    <p>草稿</p>
  }
  @case ('placed') {
    <p>待出貨</p>
  }
  @case ('shipped') {
    <p>已出貨</p>
  }
  @case ('cancelled') {
    <p>已取消</p>
  }
  @default never;
}
```

```text 編譯輸出
src/app/orders/s1.ts:7:14 - error TS2322: Type 'OrderStatus' is not assignable to type 'never'.
 Type '"draft"' is not assignable to type 'never'.
```

四個都列了仍失敗，不是漏 case，而是縮小規則不吃函式呼叫：TypeScript 只對「變數與屬性路徑」做型別縮小，`status()` 在每個 `@case` 之後仍被看成完整的 `OrderStatus`，進到 `@default never` 時永遠對不上 `never`。

改成先 `@let` 取名之後，縮小才會生效。若此時故意少寫一個 `@case`，錯誤會換成「指出漏了哪個值」：

```html s2.ts（錯：有 @let，但漏掉 cancelled）
@let s = status();
@switch (s) {
  @case ('draft') {
    <p>草稿</p>
  }
  @case ('placed') {
    <p>待出貨</p>
  }
  @case ('shipped') {
    <p>已出貨</p>
  }
  @default never;
}
```

```text 編譯輸出
src/app/orders/s2.ts:8:14 - error TS2322: Type '"cancelled"' is not assignable to type 'never'.
8 @switch (s) {
```

訊息裡的 `"cancelled"` 就是聯合型別裡還沒被 `@case` 消掉的那個成員。把漏的 case 補上，四個狀態寫齊，建置才會通過：

```html s3.ts（對：@let + 每個狀態一個 @case + @default never）
@let s = status();
@switch (s) {
  @case ('draft') {
    <p>草稿</p>
  }
  @case ('placed') {
    <p>待出貨</p>
  }
  @case ('shipped') {
    <p>已出貨</p>
  }
  @case ('cancelled') {
    <p>已取消</p>
  }
  @default never;
}
```

**解析**

- 對照三份模板：`s1` 失敗是因為對 `status()` 呼叫做縮小；`s2` 失敗是因為漏了 `cancelled`，錯誤會點名那個值；`s3` 是正確寫法，編譯通過、沒有診斷。
- 實務上：狀態是會成長的聯合型別（`OrderStatus`）時，用 `@let` 加 `@default never;`，讓編譯器替你守「每個狀態都有畫面」。上面 `OrderCard` 刻意用普通的 `@default`，語意是「其他狀態沒有動作」，不是「聯合型別必須窮盡」，兩種不要混用。
- 這就是入門篇「模板被編成 TypeScript 檢查」的具體好處：型別縮小規則直接作用在模板上，也包含「呼叫結果不會被縮小」這條限制。

## 與 *ngIf、*ngFor 的對照

- 結構指令 `*ngIf`、`*ngFor`、`*ngSwitch` 其實是語法糖，展開成 `<ng-template>` 加指令；`@if`、`@for`、`@switch` 是編譯器直接認得的區塊，編成上面看到的 `ɵɵconditional`、`ɵɵrepeaterCreate`。
- 在 22.2.7 的 `@angular/common` 型別宣告裡：`NgIf`、`NgForOf`、`NgSwitch` 都標了 `@deprecated 20.0`，`NgIf` 的訊息是「Use the `@if` block instead. Intent to remove in a future major release」，也就是說它們沒有被移除，但官方的方向是移除。
- 不匯入的後果在入門篇看過：`*ngIf` 沒匯入 `NgIf` 或 `CommonModule`，只有 `NG8103` 警告而沒有錯誤，畫面行為卻是錯的。
- 新的控制流程在 `else` 分支、`track`、型別縮小三方面都比較省事：`@else` 直接接在後面不用另寫 `<ng-template #x>`；`track` 必填；`as` 別名縮小型別。
- 官方公布過內建 `@for` 在特定基準下比 `*ngFor` 快的數字，那是特定案例，本篇不列具體數字，選新語法的理由是可讀性、型別與防呆，效能是附帶。

# 內容投影：ng-content 與元件組合

版面容器（外框、標題列、頁尾）不該把所有可選內容都做成 `input()`。用 `ng-content` 開插槽，呼叫端決定裡面放什麼，容器只負責結構與樣式；這也是把「版面」與「業務內容」拆開的標準做法。

## OrderPanel：用 ng-content 開插槽

`OrderPanel` 只負責一個有標題、有內容、有頁尾的外框。標題與頁尾要放什麼，由使用它的人決定：

```ts src/app/orders/order-panel.ts
// order-panel.ts —— 版面容器：用內容投影（ng-content）讓呼叫端決定裡面放什麼
import { ChangeDetectionStrategy, Component } from '@angular/core';

@Component({
  selector: 'app-order-panel',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <section class="panel">
      <header>
        <ng-content select="[panel-title]">訂單</ng-content>
      </header>
      <div class="body">
        <ng-content />
      </div>
      <footer>
        <ng-content select="[panel-footer]" />
      </footer>
    </section>
  `,
  styles: `
    .panel { border: 1px solid #a0aec0; border-radius: 10px; padding: 1rem; }
    header { font-weight: 700; margin-bottom: 0.5rem; }

  `,
})
export class OrderPanel {}
```

使用端（`OrdersPage` 模板）：

```html src/app/orders/orders-page.html
<!-- orders-page.html —— 清單頁模板 -->
<app-order-panel>
  <h2 panel-title>待處理訂單（{{ pendingCount() }}）</h2>
  <app-order-filter [(keyword)]="keyword" [(status)]="status" />
  @for (order of visible(); track order.id) {
    <app-order-card [order]="order" (ship)="onShip($event)" />
  } @empty {
    <p>沒有符合條件的訂單</p>
  }
  <small panel-footer>共{{ visible().length }}筆／全部{{ orders().length }}筆</small>
</app-order-panel>
```

**解析**

- `<ng-content />` 是「插槽」：呼叫端寫在 `<app-order-panel>…</app-order-panel>` 標籤之間的內容，會被搬到這個位置。沒有 `select` 的那一個是預設插槽，接收所有沒被其他插槽認領的內容（清單頁的篩選列與所有卡片）。
- `select="[panel-title]"` 用 CSS 選擇器認領：呼叫端寫 `<h2 panel-title>…</h2>`，這個元素就進標題插槽；`[panel-footer]` 同理。屬性名 `panel-title` 沒有任何特殊意義，只是約定的標記，用 class（`select=".title"`）或標籤名（`select="h2"`）也可以。渲染後 `<header>` 裡是 `<h2 panel-title>`、`.body` 裡是篩選列與卡片，位置與預期一致。
- 預設內容（fallback）：`<ng-content select="[panel-title]">訂單</ng-content>` 的標籤之間寫了「訂單」。呼叫端沒有提供 `panel-title` 時，顯示這個預設值。呼叫端寫 `<app-order-panel><p>只有內容，沒有 panel-title</p></app-order-panel>` 時，標題列文字是「訂單」；提供標題時（清單頁）則不出現預設值。
- 為什麼不做成輸入？`[title]="'待處理訂單'"` 只能傳字串；標題裡如果需要放徽章、連結、圖示，輸入就不夠用了。判斷標準：呼叫端要傳的是「資料」就用輸入，要傳的是「一塊畫面」就用投影。

## 投影內容什麼時候建立

投影有一個容易誤會的行為：把 `<ng-content />` 放進 `@if` 裡，是不是條件不成立時，投影的內容就不會被建立？下面用對照驗證：投影進去的元件在建構子印一行字：

```ts src/app/orders/folder-demo.ts
import { Component, signal } from '@angular/core';

@Component({ selector: 'app-note', template: `<i>備註元件</i>` })
export class Note {
  constructor() { console.log('Note 被建立'); }
}

@Component({
  selector: 'app-folder',
  template: `
    <button (click)="open.set(!open())">切換</button>
    @if (open()) {
      <div id="slot">
        <ng-content />
      </div>
    }
  `,
})
export class Folder {
  protected readonly open = signal(false);
}

@Component({
  selector: 'app-projection-timing-demo',
  imports: [Folder, Note],
  template: `
    <app-folder>
      <app-note />
    </app-folder>
  `,
})
export class ProjectionTimingDemo {}
```

```text 瀏覽器輸出
載入後（切換前）：Console 已印出「Note 被建立」；DOM 裡沒有 <app-note>，也沒有 #slot
按下「切換」之後：<app-note> 與 #slot 出現，畫面是「備註元件」；Console 沒有再印第二次
```

**解析**

- 投影的內容是由「寫它的地方」（呼叫端）建立的，不是由有 `<ng-content />` 的元件建立。所以 `Note` 在 `Folder` 還關著時就已經被建構了，只是還沒被放進 DOM；打開時只是把既有的節點搬進去，不會重新建構。
- 意思是：投影內容的建構子與 `ngOnInit` 不會因為「槽位現在看不見」而被延後。如果投影進來的是昂貴的元件（會發請求、會訂閱），把 `<ng-content />` 放進 `@if` 並不能拿來「延後載入」。要真正延後建立，用 `@defer`（專業實務篇談）或讓呼叫端自己用 `@if` 包住要投影的內容。
- 反過來也成立：投影進來的元素屬於「寫它的那一份模板」的樣式範圍。`<h2 panel-title>` 是 `OrdersPage` 模板裡的元素，如果 `OrdersPage` 有樣式，它帶的是 `OrdersPage` 的封裝屬性；`OrderPanel` 樣式表裡的 `header` 規則只選得到 `OrderPanel` 自己模板裡的 `<header>`，選不到那個投影進來的 `<h2>`。要調整投影內容的外觀，把樣式寫在使用端。

## 投影與輸入的取捨

- 傳資料（字串、數字、物件）：輸入。型別清楚、容易測。
- 傳一塊畫面、版面容器、可變內容：投影。呼叫端自由組合，容器不需要知道內容是什麼。
- 需要在容器裡「重複」或「條件」渲染呼叫端給的畫面：投影做不到（它只決定位置）；這時要用 `<ng-template>` 加 `ngTemplateOutlet`，屬於進階主題，這篇不展開。
- 投影多了之後，使用端模板會很長；超過三個插槽時，通常代表容器的職責太多，回頭考慮是不是該拆成兩個元件。

# input、output 與 model：父子元件溝通

父子溝通在 22 預設用 `input()`、`output()`、`model()`：資料往下、事件往上，要雙向時用 `model()`。必填、預設值、轉換函式與別名各自解一塊常見需求；行為上它們回傳的是 signal，和舊的 `@Input`／`@Output` 裝飾器不完全相同。

## input()：輸入就是唯讀的 signal

`OrderCard` 的三個輸入分別示範三種情況。先放完整的元件：

```ts src/app/orders/order-card.ts
// order-card.ts —— 訂單卡片：只負責呈現，事件往上報
import { ChangeDetectionStrategy, Component, booleanAttribute, computed, input, output } from '@angular/core';
import { CurrencyPipe } from '@angular/common';
import { OrderBadge } from './order-badge';
import { orderTotal, type Order } from './order-model';

@Component({
  selector: 'app-order-card',
  imports: [OrderBadge, CurrencyPipe], // 模板用到的元件與 pipe，都要列在這裡
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './order-card.html',
  styleUrl: './order-card.css',
  host: { '[class.compact]': 'compact()' }, // 在宿主元素 <app-order-card> 上加 class
})
export class OrderCard {
  // 必填輸入：型別是 Order，不是 Order | undefined；讀取用 order()
  readonly order = input.required<Order>();
  // 選填輸入：<app-order-card compact> 這種只寫屬性名的寫法也能開
  readonly compact = input(false, { transform: booleanAttribute });
  // 輸出：事件承載的是訂單編號
  readonly ship = output<string>();

  protected readonly total = computed(() => orderTotal(this.order()));

  protected onShip(): void {
    this.ship.emit(this.order().id);
  }
}
```

與它配對的模板與樣式：

```html src/app/orders/order-card.html
<!-- order-card.html —— 卡片模板：插值、屬性綁定、事件綁定與控制流程 -->
<article class="card">
  <header>
    <h3>{{ order().id }} {{ order().customer }}</h3>
    <app-order-badge [status]="order().status" />
  </header>
  @if (!compact()) {
    <ul>
      @for (item of order().items; track item.sku) {
        <li>{{ item.name }}×{{ item.qty }}</li>
      }
    </ul>
  }
  <footer>
    <strong>{{ total() | currency: 'TWD' : 'symbol' : '1.0-0' }}</strong>
    @switch (order().status) {
      @case ('placed') {
        <button type="button" (click)="onShip()">標記出貨</button>
      }
      @case ('shipped') {
        <span class="muted">已出貨</span>
      }
      @default {
        <span class="muted">無可用動作</span>
      }
    }
  </footer>
</article>
```

```css src/app/orders/order-card.css
/* order-card.css —— 只作用在 OrderCard 自己的模板 */
.card { border: 1px solid #cbd5e0; border-radius: 8px; padding: 0.75rem; margin-bottom: 0.75rem; }
header, footer { display: flex; justify-content: space-between; align-items: center; }
.muted { color: #4a5568; }
/* 宿主元素有 compact class 時，卡片縮小內距 */
:host(.compact) .card { padding: 0.25rem 0.75rem; }
```

**解析**

- `input.required<Order>()`：必填輸入。父元件沒綁就是編譯錯誤；類別與模板裡讀它的值，型別是 `Order`，不是 `Order | undefined`，所以不需要 `*ngIf="order"` 或 `!`。
- `input(false, { transform: booleanAttribute })`：選填輸入，預設值 `false`，型別由預設值推出（`boolean`）。HTML 屬性寫出來的值永遠是字串（`<app-order-card compact>` 的 `compact` 是空字串），`booleanAttribute` 負責轉：空字串與 `"true"` 變 `true`，`"false"` 變 `false`，所以這個寫法可行。
- 輸入是唯讀的。在元件裡寫 `this.order.set(...)` 時：

```text 編譯輸出
src/app/orders/n3.ts:15:25 - error TS2339: Property 'set' does not exist on type 'InputSignal<Order>'.
```

- 這就是單向資料流的保證：資料的擁有者在父元件，子元件只能讀；想改資料就 `output` 通知擁有者。
- 必填輸入沒綁會得到：

```text 編譯輸出
src/app/orders/n2.ts:9:6 - error NG8008: Required input 'order' from component OrderCard must be specified.
9 <app-order-card />
```

- 與舊寫法的差別：舊的 `@Input() order?: Order` 型別永遠含 `undefined`，模板得靠 `*ngIf` 擋；而且沒有必填保證。`input.required` 把「必填」變成編譯期的事。

### 選項：transform 與 alias

三種選項放進同一個小元件時，渲染結果如下：

```ts src/app/orders/input-options-demo.ts（節錄 Opts）
@Component({
  selector: 'app-opts',
  template: `<p id="opts">{{ id() }}／{{ limit() }}／{{ urgent() }}</p>`,
})
export class Opts {
  readonly id = input.required<string>({ alias: 'orderId' });
  readonly limit = input(10, { transform: numberAttribute });
  readonly urgent = input(false, { transform: booleanAttribute });
}
```

使用端寫 `<app-opts orderId="A-1001" limit="5" urgent />` 與 `<app-opts orderId="A-1002" />`，兩個元件渲染的文字依序是 `A-1001／5／true` 與 `A-1002／10／false`。

- `transform: numberAttribute`：把 `limit="5"` 這個字串轉成數字 5；沒綁時是預設值 10。轉換函式在綁定時執行，輸入進到元件之後已經是轉過的型別。
- `transform: booleanAttribute`：`urgent` 只寫屬性名就是 `true`；沒寫是預設值 `false`。
- `alias: 'orderId'`：外部用 `orderId` 綁，類別內部欄位叫 `id`。盡量不要用：多一層名字就多一層讀者要記，只在沿用既有 API 名稱或避開保留字時使用。
- transform 函式的限制：官方文件要求它是純函式、而且能在建置時靜態分析（所以不能依賴元件的其他狀態）；違反時的行為本篇不展開；取捨是不在 transform 裡做驗證與拋錯，驗證放在 `computed` 或服務。

### 讀取的時機：輸入在建構子裡還沒有值

輸入的值是父元件綁定之後才進來的，建構子執行時還沒有。這個錯誤，22.2.7 的編譯器會直接抓到。在建構子裡讀必填輸入：

```text 編譯輸出
src/demos/early.ts:8:25 - error NG8118: `id` is a required `input` and does not have a value in this context.

8 console.log('id =', this.id());
 ~~~~~~~
```

如果繞一圈（建構子呼叫一個方法，方法再去讀輸入），編譯器看不出來，錯誤延後到執行期，頁面變空白，Console 是：

```text 瀏覽器 Console
ERROR NG0950: Input "id" is required but no value is available yet. Find more at https://v22.angular.dev/errors/NG0950
```

- 結論：要用輸入的值衍生別的東西，放進 `computed()`（它在第一次被讀取時才算，那時輸入已經有值）；需要副作用才用 `effect()`，詳見 {% post_link angular-22-signals 響應式狀態 %}。需要「初始化後做一次」的邏輯，用 `ngOnInit`（此時輸入已綁定）。
- 編譯器擋得住直接讀、擋不住間接讀，所以 NG0950 還是要認得。

## output()：往上報事件

`OrderCard` 的 `ship = output<string>()` 宣告一個輸出，型別 `string` 是事件承載的資料。子元件用 `emit` 發出，父元件用圓括號監聽：

```html orders-page.html（節錄）
<app-order-card [order]="order" (ship)="onShip($event)" />
```

事件綁定裡的 `$event` 就是 `emit` 的參數，型別是 `string`。故意寫錯兩處時：

```text 編譯輸出
src/app/orders/n3.ts:8:32 - error TS2345: Argument of type 'number' is not assignable to parameter of type 'string'.
8 <button (click)="done.emit(42)">x</button>

src/app/orders/n4.ts:14:60 - error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
14 <app-order-card [order]="selected().id" (ship)="onShip($event)" />
```

第一個是 `emit` 的參數型別不符；第二個是父元件的處理函式 `onShip(id: number)` 收的型別，與輸出承載的 `string` 不符。兩個方向都有型別檢查。

**解析**

- `output()` 回傳的是 `OutputEmitterRef`。在 22.2.7 的型別宣告裡，它有 `emit()` 與 `subscribe()` 兩個方法，所以「`output()` 不能 `subscribe`」的說法是錯的；只是在模板裡你用的是 `(ship)="…"` 語法，類別內極少需要自己訂閱。
- 舊的 `@Output() ship = new EventEmitter<string>()` 的 `EventEmitter` 是 RxJS `Subject` 的子類；新的 `output()` 不是 Observable，初學者不必先學 RxJS 才能寫事件。需要與 Observable 互通時，`@angular/core/rxjs-interop` 提供 `outputFromObservable()` 與 `outputToObservable()`（我確認了前者在 22.2.7 的型別宣告裡存在，沒有跑過）。
- 命名：輸出名稱用名詞或過去式（`ship`、`shipped`），不要寫 `onShip`；`on` 前綴留給父元件的處理函式（`onShip`）。原生事件名稱（`click`、`input`）盡量避開，因為輸出事件不會冒泡，與原生事件混用時讀者很難分辨。
- 輸出事件只往上一層：不冒泡，父元件沒有監聽就沒有人收到。跨多層的溝通用共用服務，屬於 {% post_link angular-22-di 依賴注入 %} 的範圍。

## model()：需要雙向綁定的時候

「搜尋字串」這種值，父元件擁有、子元件（篩選列）需要改。用 `input()` 加 `output()` 要寫兩個欄位；`model()` 把兩者合成一個可讀可寫的 signal：

```ts src/app/orders/order-filter.ts
// order-filter.ts —— 篩選列：用 model() 讓父元件雙向綁定
import { ChangeDetectionStrategy, Component, model } from '@angular/core';
import type { OrderStatus } from './order-model';

export type StatusFilter = OrderStatus | 'all';

const FILTERS: readonly StatusFilter[] = ['all', 'placed', 'shipped', 'cancelled'];

@Component({
  selector: 'app-order-filter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label>
      搜尋客戶
      <input type="search" [value]="keyword()" (input)="keyword.set($event.target.value)">
    </label>
    <label>
      狀態
      <select #st [value]="status()" (change)="onStatus(st.value)">
        <option value="all">全部</option>
        <option value="placed">待出貨</option>
        <option value="shipped">已出貨</option>
        <option value="cancelled">已取消</option>
      </select>
    </label>
  `,
})
export class OrderFilter {
  // model() 是可讀可寫的 signal；父元件用 [(keyword)] 綁定
  readonly keyword = model('');
  readonly status = model<StatusFilter>('all');

  // select 的 value 是 string；先確認它真的是合法的篩選值，再寫回 model
  protected onStatus(value: string): void {
    const picked = FILTERS.find((f) => f === value);
    if (picked) this.status.set(picked);
  }
}
```

清單頁用香蕉盒語法 `[(keyword)]="keyword"` 綁定（見前面的 `orders-page.html`）。它與下面兩行等價，兩種寫法行為一樣：

```html input-options-demo.ts（節錄）
<app-order-filter [keyword]="kw()" (keywordChange)="kw.set($event)" />
<app-order-filter [(keyword)]="plain" />
```

第二個 `plain` 是普通的類別欄位（不是 signal），在輸入框打字後，`plain` 的值也會同步更新。

**解析**

- `model('')` 在父元件看起來是一個輸入加一個叫 `keywordChange` 的輸出；在子元件裡它是可以 `set` 的 signal。`[(keyword)]` 是 `[keyword]` 加 `(keywordChange)` 的縮寫（香蕉在盒子裡）。
- 父元件綁定的目標可以是 signal 或普通欄位，但不能是唯讀的 signal。若把 `computed` 的結果綁進去：

```text 編譯輸出
src/app/orders/n4.ts:13:23 - error TS2322: Type 'Signal<string>' is not assignable to type 'string'.
13 <app-order-filter [(keyword)]="shown" />
```

- `OrderFilter` 在瀏覽器裡：搜尋框輸入「陳」，清單剩下 A-1002 一筆；該卡片的 DOM 節點與輸入前相同，搜尋框焦點不丟（`document.activeElement` 仍是 `INPUT`）。對照入門篇手刻版「整頁重畫焦點掉到 body」，這是框架做節點層級更新的差別。
- 取捨：`model()` 適用「值的擁有者仍是父元件，但子元件需要改它」的表單類元件（篩選列、選取器、開關）。其他情況優先用單向的 `input()` 加 `output()`：雙向綁定讓資料流向變得難追，出了問題你得同時看兩個元件。
- 狀態篩選用 `<select>`，`status` 是 `model<StatusFilter>('all')`；`select` 的 `value` 是 `string`，所以 `onStatus` 先確認它是合法的篩選值再寫回，不用型別斷言。

## 單向資料流小結

{% mermaid graph LR %}
subgraph PARENT["父元件 OrdersPage"]
D["orders signal<br/>擁有者"]
H["onShip(id)<br/>改資料"]
end
subgraph CHILD["子元件 OrderCard"]
I["order input<br/>只讀"]
O["ship output<br/>只通知"]
end
D -->|"[order]"| I
I --> O
O -->|"(ship)"| H
H --> D

classDef own fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef view fill:#e8f4ff,stroke:#2b6cb0,color:#1a365d
class D,H own
class I,O view
{% endmermaid %}

資料永遠往下流、事件永遠往上報；子元件從不直接改父元件的資料。讀程式時，只要追「這份資料是誰擁有的」，就能找到唯一會改它的地方。

# 組裝：OrderDesk 清單頁

前面的徽章、卡片、篩選列與面板可以組成真正的清單頁：頁面元件持有資料與篩選條件，子元件只負責呈現與回報事件。這樣改徽章不必動清單頁，也對上第一章手刻版與本篇開頭「一個元件包辦」的痛點。

## 清單頁的類別與模板

```ts src/app/orders/orders-page.ts
// orders-page.ts —— 清單頁：持有資料與篩選條件，處理子元件回報的事件
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';
import { OrderCard } from './order-card';
import { OrderFilter, type StatusFilter } from './order-filter';
import { OrderPanel } from './order-panel';
import { demoOrders } from './orders-data';
import type { Order } from './order-model';

@Component({
  selector: 'app-orders-page',
  imports: [OrderCard, OrderFilter, OrderPanel],
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './orders-page.html',
})
export class OrdersPage {
  // 資料的擁有者在這一層（signal 的細節見響應式狀態那一篇）
  protected readonly orders = signal<readonly Order[]>(demoOrders);
  protected readonly keyword = signal('');
  protected readonly status = signal<StatusFilter>('all');

  // 依篩選條件算出要顯示的清單
  protected readonly visible = computed(() =>
  this.orders().filter(
  (o) =>
  o.customer.includes(this.keyword()) &&
  (this.status() === 'all' || o.status === this.status()),
  ),
  );

  protected readonly pendingCount = computed(
  () => this.orders().filter((o) => o.status === 'placed').length,
  );

  // 子元件 emit 的編號會傳到這裡；不可變更新，產生新陣列
  protected onShip(id: string): void {
    this.orders.update((list) =>
    list.map((o) => (o.id === id ? { ...o, status: 'shipped' as const } : o)),
    );
  }
}
```

模板就是前面「OrderPanel」那一節貼的 `orders-page.html`。補一份示範資料（`orders-data.ts`），裡面刻意放了狀態為 `placed`、`shipped`、`cancelled` 各種訂單，以及入門篇那筆含 HTML 的客人姓名：

```ts src/app/orders/orders-data.ts
// orders-data.ts —— 櫃檯頁的示範資料（實務上來自服務與 API）
import type { Order } from './order-model';

export const demoOrders: readonly Order[] = [
  {
    id: 'A-1001', customer: '王小明', status: 'placed', discount: 100,
    items: [
      { sku: 'TEA-01', name: '烏龍茶葉', price: 450, qty: 2 },
      { sku: 'POT-02', name: '陶壺', price: 480, qty: 1 },
    ],
  },
  {
    id: 'A-1002', customer: '陳怡君', status: 'placed', discount: 0,
    items: [{ sku: 'TEA-03', name: '紅茶包', price: 280, qty: 2 }],
  },
  {
    id: 'A-1003', customer: '林家豪', status: 'shipped', discount: 0,
    items: [{ sku: 'CUP-05', name: '茶杯組', price: 560, qty: 1 }],
  },
  {
    id: 'A-1004', customer: '張雅婷', status: 'cancelled', discount: 0,
    items: [{ sku: 'TEA-01', name: '烏龍茶葉', price: 450, qty: 1 }],
  },
  {
    // 公開結帳頁的「姓名」欄位，客人可以填任何字（與入門篇同一種注入字串；清單擴成五筆後編號為 A-1005）
    id: 'A-1005', customer: '<img src=x onerror="document.title=\'被注入了\'">', status: 'placed', discount: 0,
    items: [{ sku: 'CUP-05', name: '茶杯組', price: 320, qty: 1 }],
  },
];
```

**解析**

- 資料的擁有者是 `OrdersPage`：`orders`、`keyword`、`status` 三個 signal 都在這裡。`visible` 與 `pendingCount` 是 `computed`，從這三個衍生，沒有任何一份「另外存的副本」。signal 的細節留給 {% post_link angular-22-signals 響應式狀態 %}，這裡只用最小的語法。
- `onShip(id)` 是整個頁面唯一會改 `orders` 的地方，而且用 `map` 回傳新陣列（不可變更新）：只有被出貨的那一筆變成新物件，其他筆維持同一個參考。
- `imports: [OrderCard, OrderFilter, OrderPanel]` 就是這個頁面的「範圍清單」：模板用到的元件都列在這裡。`OrderBadge` 不在這裡，因為清單頁沒有直接用到它，它列在 `OrderCard` 的 `imports`。

## 瀏覽器裡的實際行為

編譯並在瀏覽器載入後，可見如下結果：

- 初始：畫面上有五張卡片，標題「待處理訂單（3）」（A-1001、A-1002、A-1005 是 `placed`）。五張卡片的金額依序是 `NT$1,280`、`NT$560`、`NT$560`、`NT$450`、`NT$320`；右下角的動作依序是「標記出貨」「標記出貨」「已出貨」「無可用動作」「標記出貨」，對應 `placed`、`placed`、`shipped`、`cancelled`、`placed`。
- A-1005 的客人姓名那一筆：`<h3>` 的文字是 `A-1005 <img src=x onerror="document.title='被注入了'">` 這整串字，分頁標題仍是「OrderDesk 櫃檯」。第一章手刻版被注入的問題，在這裡不存在。
- 對每張卡片的 DOM 做標記後，點第一張的「標記出貨」：標題從（3）變成（2）；第一張的徽章變成綠色「已出貨」（`class="badge done"`），右下角變成「已出貨」文字；五張卡片的節點標記全都還在，也就是沒有任何一張被重建。
- 輸入關鍵字「陳」：清單剩下 A-1002，頁尾顯示「共 1 筆／全部 5 筆」，搜尋框仍是焦點。再把關鍵字清空並選「已出貨」：剩下 A-1001（剛剛出貨的）與 A-1003 兩筆。因為前一步把清單縮到一筆時，其他卡片已被銷毀，這一步的卡片是新建的，所以節點標記是 `null`；這是 `@for` 對「不在新集合裡的列就銷毀」的預期行為。
- Console 沒有任何錯誤或警告。

**解析**

- 對照第一章：同步問題（出貨後清單與明細不一致）不存在，因為整個畫面只有一份 `orders`；焦點不會掉，因為更新是節點層級；注入問題不存在，因為插值是文字。
- 對照本篇開頭的「一個元件包辦」：狀態文字的對照只存在 `order-badge.ts` 一處，改「待出貨」只改一個檔案；`OrderCard` 可以單獨測：給它一個 `Order`，看有沒有 `ship` 事件；樣式範圍各自獨立。
- 組裝後的清單頁沒有任何手動操作 DOM 的程式碼，也沒有「記得呼叫某個重畫函式」的地方。

# 新舊對照、遷移與取捨

舊專案裡的 `*ngIf`、`@Input`、`@Output` 在 22.2.7 大多還能編譯，但新程式碼應改走 `@if`／`input()`／`output()`。CLI 提供一組 schematics 可以批次遷移；下面先對照新舊寫法，再列工具與「什麼時候先不要搬」的判斷。

## 對照清單

- `*ngIf="cond; else tpl"` 對應 `@if (cond) { } @else { }`，不需要 `<ng-template #tpl>`。
- `*ngFor="let o of list; trackBy: fn"` 對應 `@for (o of list; track o.id) { } @empty { }`。
- `[ngSwitch]` 加 `*ngSwitchCase` 對應 `@switch` 加 `@case`／`@default`。
- `@Input() order?: Order` 對應 `order = input.required<Order>()`；讀取由 `this.order` 改成 `this.order()`。
- `@Input() compact = false` 對應 `compact = input(false)`。
- `@Output() ship = new EventEmitter<string>()` 對應 `ship = output<string>()`；`.emit()` 照舊。
- `@HostBinding('class.compact')` 對應 `host: { '[class.compact]': 'compact()' }`。
- `ngOnChanges` 偵測輸入變動對應 `computed()`（衍生值）或 `effect()`（副作用），不需要 `SimpleChanges`。
- `imports: [CommonModule]` 為了結構指令：新控制流程不需要；仍用 `NgClass`、`NgStyle`、`AsyncPipe` 的元件，單獨匯入它們即可。

## 舊寫法在 22.2.7 還能編譯嗎

舊式寫法原樣放進 22.2.7 編譯：

```ts p2.ts（舊寫法）
@Component({
  selector: 'app-p2',
  imports: [NgIf, NgFor],
  template: `
    <article *ngIf="order">
      <h3>{{ order.id }}</h3>
      <button (click)="ship.emit(order.id)">x</button>
    </article>
  `,
})
export class P2 {
  @Input() order?: Order;
  @Output() ship = new EventEmitter<string>();
}
```

```text 編譯輸出
src/app/orders/p2.ts:7:19 - warning NG8113: NgForOf is not used within the template of P2
7 imports: [NgIf, NgFor],
```

**解析**

- 舊寫法仍然能編譯，只有一個警告：`imports` 裡匯入了模板沒用到的 `NgFor`。也就是說 22.2.7 並沒有強迫你改，「棄用」是標示與方向，不是行為改變。
- `@Input() order?: Order` 在模板裡讀 `order.id`，型別是 `Order | undefined`，所以必須靠外面的 `*ngIf="order"` 擋住；而 signal 版靠 `input.required` 與 `@if … as` 在型別上就解決了。
- 兩種寫法可以共存在同一個專案，也可以共存在同一個元件的不同模板；但不要在同一份模板混用 `*ngIf` 與 `@if`，讀者會被迫切換兩套心智模型。

## 自動遷移 schematic

Angular 提供 schematic 做批次轉換。22.2.7 的 `@angular/core` `schematics/collection.json` 裡的名稱與別名如下；請在自己的 workspace 執行：

```bash terminal
# 控制流程：*ngIf / *ngFor / *ngSwitch → @if / @for / @switch（別名 control-flow）
ng generate @angular/core:control-flow

# @Input → input()（別名 signal-input）
ng generate @angular/core:signal-input

# @Output → output()（別名 outputs）
ng generate @angular/core:outputs

# 一次做完 signal 相關的遷移（輸入、輸出、查詢）
ng generate @angular/core:signals

# 清掉 imports 裡沒用到的項目、把 CommonModule 換成個別匯入
ng generate @angular/core:cleanup-unused-imports
ng generate @angular/core:common-to-standalone
```

- schematic collection 裡相關項目還有：`self-closing-tag`（把 `<app-x></app-x>` 改成 `<app-x />`）、`signal-queries`、`standalone`、`inject`（建構子注入改 `inject()`）。
- 轉完請看一遍 diff，尤其是 `trackBy` 函式：自動轉換推不出身分時，結果需要你人工確認；不要假設它一定會留下註解提醒你。
- 建議每一種遷移各自一個 PR，不要和功能開發混在一起；先在有測試的專案跑，再看畫面是否一致。

## 怎麼選

- 新專案、新元件：一律控制流程加 `input()`、`output()`、`model()`、`host`。
- 舊元件：不急著改，等要動它的時候順手轉；轉換用 schematic，一次一種。
- 元件很小又不會重用：不要拆；有第二個使用處或有獨立的測試需求，才拆。
- 版面容器用 `ng-content`；傳資料用 `input()`。
- 要雙向的值（篩選、選取）用 `model()`；其他情況單向。
- 需要統計、過濾、格式化的邏輯：`computed()` 或 pipe，不要放在模板表達式裡，雖然 22.2.7 允許箭頭函式。

**不要期待什麼**

- 不要期待拆元件會自動讓效能變好：它的價值是邊界與可測性。
- 不要期待 `@if` 包住 `<ng-content />` 能延後投影內容的建立（見前面的實驗）。
- 不要期待 Console 沒有 NG0955 就代表 `track` 鍵沒重複。
- 不要期待自動遷移不需要人看：它是工具，不是保證。

# 版本與支援說明

本篇鎖定的套件版本如下；自己驗證時請對照文中的 NG／TS 錯誤碼與 DevTools 觀察點。

## 版本

- Angular：22.2.7（`@angular/core`、`common`、`compiler`、`compiler-cli`、`platform-browser`）。npm 的 `latest` 在 2026-11-29 已是 22.3.0，本系列鎖 22.2.7。
- TypeScript：6.0.3（Angular 22.2.7 的編譯器要求 `>=6.0 <6.1`）。
- Node.js：24.21.0。
- 建置請用專案自己的 Angular CLI；本篇不依賴特定打包器版本。
- 穩定度標記（依 22.2.7 型別宣告）：`input()`、`model()`、`output()` 為 `@publicApi 19.0`；`NgIf`、`NgForOf`、`NgSwitch` 等標 `@deprecated 20.0`。內建控制流程 17 預覽、18 穩定；`@let` 18.1 預覽、19 穩定（依官方發版說明）。

## 自己驗證時請對照

- 把 `orders-page-mono`、`order-badge`、`order-card`、`order-filter`、`order-panel`、`orders-page` 等範例放進 workspace，開 `strictTemplates` 編譯；故意寫錯時對照文中的 NG5002、NG8004、NG8109、NG8117、TS2322 等訊息。
- 瀏覽器：插值與 pipe 輸出、`[disabled]` 有無方括號、`track $index`／`track o.id`／`track o` 的節點重用、`NG0955`／`NG0950`、`ng-content` 預設內容、樣式封裝屬性、`host` class、`model()` 雙向、出貨與篩選流程、生命週期順序、`viewChild` 聚焦搜尋框。
- AOT 編譯輸出的 `ɵcmp` 結構、`InputFlags`、`OutputEmitterRef` 方法，以及 `ng generate` 的 schematic 名稱，可對照 22.2.7 型別與 `collection.json`。

## 本篇沒展開的

- 遷移 schematic 的實際 diff、`ViewEncapsulation.None`／`ShadowDom`、pipe 純度細節、`extendedDiagnostics` 設為 `error`、`outputFromObservable`。
- `$event` 型別只涵蓋文中列出的元素／事件組合；`<textarea>`、`(blur)` 等請自行對照。
- Firefox／Safari、螢幕閱讀器、中文輸入法組字——請在自己環境確認。

# 專有名詞中英對照

## 為什麼 OrderDesk 的清單頁要拆成元件

- 元件（Component）
- 資料擁有者（Data Owner）
- 內容投影（Content Projection）

## 元件的組成：類別、模板、樣式與 metadata

- 元件中繼資料（Component Metadata）
- 選擇器（Selector）
- 變更偵測策略（Change Detection Strategy）
- 樣式封裝（View Encapsulation）
- 宿主元素（Host Element）
- 宿主綁定（Host Binding）
- 編譯後的元件定義（Component Definition，ɵcmp）
- 生命週期掛鉤（Lifecycle Hook）
- 渲染後回呼（afterNextRender）
- 銷毀參考（DestroyRef）
- 視圖查詢（View Query，viewChild）
- 原生元素參考（ElementRef）

## 模板綁定：插值、屬性、事件、pipe 與 @let

- 插值（Interpolation）
- 屬性綁定（Property Binding）
- 事件綁定（Event Binding）
- 屬性與特性（Property 與 Attribute）
- 模板參考變數（Template Reference Variable）
- 管道（Pipe）
- 區域變數（@let）
- 嚴格模板檢查（strictTemplates）
- 擴充診斷（Extended Diagnostics）
- 清理（Sanitization）

## 控制流程：@if、@for 與 @switch

- 內建控制流程（Built-in Control Flow）
- 結構指令（Structural Directive）
- 追蹤表達式（track expression）
- 空狀態區塊（@empty）
- 隱含變數（Implicit Variable）
- 型別縮小（Type Narrowing）
- 窮盡檢查（Exhaustiveness Check）
- 棄用（Deprecation）

## 內容投影：ng-content 與元件組合

- 插槽（Slot）
- 預設內容（Fallback Content）

## input、output 與 model：父子元件溝通

- 訊號輸入（Signal Input）
- 必填輸入（Required Input）
- 輸入轉換（Input Transform）
- 輸入別名（Input Alias）
- 輸出（Output）
- 事件發射器（EventEmitter）
- 雙向綁定（Two-way Binding）
- 單向資料流（Unidirectional Data Flow）

## 新舊對照、遷移與取捨

- 遷移指令碼（Migration Schematic）
- 衍生訊號（Computed Signal）
