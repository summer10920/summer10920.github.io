---
title: 'TypeScript 7.0.2 Angular 應用：Signals、DI、Template Narrowing 與 Forms'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
  - Angular
date: 2027-01-12 12:00:00
updated: 2026-11-29 18:10:00
---

![](assets/images/banner/typescript.png)

TypeScript 7 系列的 Angular 慣用語篇：同一份 OrderDesk 的 `Order`／`OrderItem`／`PaymentStatus`，進後台元件之後會多出 service 邊界、模板縮小、響應式表單與路由參數四種痛。閱讀順序：為什麼 `get<Order>()` 不夠 → service 只 parse 一次 → `inject`／`input`／`output` → `@if`／`@switch` 的模板縮小 → Forms 送出時 `safeParse` → 路由與 `OrderId` 品牌 → 名詞。

<!-- more -->

本系列主線：{% post_link typescript-7-foundations 基礎 %}、{% post_link typescript-7-typesystem 型別系統進階 %}、{% post_link typescript-7-projects 專案組織 %}、{% post_link typescript-7-production 上線與驗證 %}、{% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。框架篇與本篇對照的是 {% post_link typescript-7-react-idioms React 慣用語 %}；兩邊共用的只有不依賴框架的 schema 與型別。

本篇鎖定 TypeScript 7.0.2 與 Angular 22（Signals-first：`input()`／`output()`／`model`、`inject()`、`@if`／`@for`／`@switch`／`@let`）。不把建構子 DI、`*ngIf`／`*ngFor` 當主線寫法；Angular 本身的寫法細節見 {% post_link angular-22-components Angular 22.2.7 元件與模板 %}、{% post_link angular-22-di Angular 22.2.7 依賴注入 %}、{% post_link angular-22-forms Angular 22.2.7 表單 %}，本篇只談「型別在哪一層守住」。驗證函式庫沿用上線篇的 zod 4.x 接縫；schema 與品牌型別來自 {% post_link typescript-7-production 上線與驗證 %}，領域形狀來自 {% post_link typescript-7-foundations 基礎 %}。

{% note warning %}
**編輯器與 CLI 可能不是同一個 TypeScript**
專案組織篇已提過：Vue、MDX、Astro、Svelte，以及 Angular 的模板檢查，多半還吃 TypeScript 的程式化 API。TypeScript 7 原生編譯器（Go）目前沒有那套 API，官方常見建議是 CLI 用 7.0 做專案層級檢查、編輯器維持 6.x。Angular 的模板型別檢查由 Angular 編譯器（`ngc`）負責，Language Service 負責編輯器內的提示；兩者能不能完整對上 TypeScript 7.0，取決於你鎖定的 Angular 版本與其 TypeScript peer 範圍。升級工具鏈時，先用一個最小的 `@switch` 模板當煙霧測試，確認模板內的縮小與錯誤訊息都正常。
{% endnote %}

{% note info %}
**範例怎麼讀**
`order-model.ts`、`order-schema.ts`、`order-id.ts`、`result.ts` 是框架無關的共用層，存成同名檔用 `tsc` 就能檢查。標了 `.ts` 的 Angular service、component，以及 `.html` 模板，假設 Angular 22 的 standalone 元件與 `strictTemplates`，需要放進一個 Angular workspace 才能編譯；文中標註的模板錯誤以你專案的 `ng build` 輸出為準。模板裡的雙花括號只出現在程式碼圍欄內。
{% endnote %}

# 為什麼後台 Order 進 Angular 還會痛

同一份在基礎篇已經收斂好的 `Order`，為什麼進 Angular 後台仍會在三個地方悄悄壞掉——HTTP 泛型、路由字串、模板縮小——以及這篇後面各章分別擋哪一段。

## OrderDesk 後台的真實接縫

OrderDesk 的管理後台用 Angular。畫面要顯示一張訂單的明細、依付款狀態決定按鈕、允許客服改備註後送出。資料形狀你已經在基礎篇看過：

```ts order-model.ts
// order-model.ts —— 框架無關：OrderDesk 領域模型（延續基礎篇）
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface PendingPayment {
  kind: 'pending';
}
export interface PaidPayment {
  kind: 'paid';
  paidAt: string;
  method: 'card' | 'transfer';
}
export interface RefundedPayment {
  kind: 'refunded';
  refundedAt: string;
  amount: number;
}
export interface FailedPayment {
  kind: 'failed';
  reason: string;
}

export type PaymentStatus =
  | PendingPayment
  | PaidPayment
  | RefundedPayment
  | FailedPayment;

export interface OrderItem {
  readonly sku: string;
  name: string;
  price: number;
  qty: number;
}

export interface Order {
  readonly id: string;
  status: OrderStatus;
  payment: PaymentStatus;
  discount: number;
  items: readonly OrderItem[];
  note?: string;
}

export function assertNever(value: never): never {
  throw new Error(`未處理的分支：${JSON.stringify(value)}`);
}

export function nextStep(order: Order): string {
  if (order.status === 'cancelled') return '已取消';
  switch (order.payment.kind) {
    case 'pending':
      return '等待付款';
    case 'paid':
      return order.status === 'shipped' ? '已出貨' : '準備出貨';
    case 'refunded':
      return `已退款 NT$ ${order.payment.amount}`;
    case 'failed':
      return `付款失敗：${order.payment.reason}`;
    default:
      return assertNever(order.payment);
  }
}
```

這份檔案不 import Angular、不 import React。React 篇與本篇都從這裡拿型別。執行期驗證與品牌化的 `OrderId` 則放在上線篇那一層（稍後章節會再 `import`）。

後台第一版常見寫法會長這樣：service 直接把 HTTP 回應斷言成 `Order`，元件模板用舊的結構指令分支，路由參數當字串往下傳。

```ts order.service.wrong.ts
// order.service.wrong.ts —— 錯：把 HttpClient 泛型當成驗證
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import type { Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderServiceWrong {
  private readonly http = inject(HttpClient);

  // 編譯器相信回傳是 Order；執行期可能是任何 JSON
  getOrder(id: string): Observable<Order> {
    return this.http.get<Order>(`/api/orders/${id}`);
  }
}
```

```ts order-detail.wrong.ts
// order-detail.wrong.ts —— 錯：路由參數當裸字串、模板用 *ngIf
import { Component, inject, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { CommonModule } from '@angular/common';
import { OrderServiceWrong } from './order.service.wrong';
import type { Order } from './order-model';

@Component({
  standalone: true,
  selector: 'app-order-detail-wrong',
  imports: [CommonModule],
  templateUrl: './order-detail.wrong.html',
})
export class OrderDetailWrongComponent implements OnInit {
  private readonly route = inject(ActivatedRoute);
  private readonly orders = inject(OrderServiceWrong);

  order: Order | null = null;

  ngOnInit(): void {
    const id = this.route.snapshot.paramMap.get('id') ?? '';
    this.orders.getOrder(id).subscribe((order) => {
      this.order = order;
    });
  }
}
```

```html order-detail.wrong.html
<!-- order-detail.wrong.html —— 錯：把 signal 呼叫當成「可縮小的變數」 -->
<section>
  @if (order().payment.kind === 'paid') {
    <!-- 條件成立了，但 order() 是函式呼叫；TypeScript 不縮小呼叫結果 -->
    <!-- 這裡讀 order().payment.paidAt 會被 strictTemplates 擋下：PaymentStatus 沒有 paidAt -->
    <p>已付款時間 {{ order().payment.paidAt }}</p>
  }
</section>
```

三個接縫各自壞一件事：

- `http.get<Order>(...)`：泛型只告訴編譯器「我保證這是 `Order`」。JSON 進來時型別早已擦除；髒資料、缺欄、字串價格，全部靜默通過。上線篇的結論在這裡同樣成立：邊界要 `parse`，不能 `as`。
- `paramMap.get('id')`：路由給的永遠是 `string | null`。上線篇的 `OrderId` 品牌在這裡被丟掉；`'亂寫'` 與 `'A1001'` 對 TypeScript 沒差。
- signal 讀取後的縮小：在 `.ts` 裡 `switch (payment.kind)` 會縮小，但 signal 要用 `order()` 讀，TypeScript 只縮小「變數與屬性路徑」，不縮小「函式呼叫的結果」。同樣的 `@if`／`@switch` 寫在 `order().payment.kind` 上，區塊內的 `paidAt` 還是被看成可能不存在。解法是先 `@let` 取一個名字，第四章會逐步展開。

{% mermaid graph TB %}
API["HTTP JSON<br/>unknown"] --> SVC["OrderService"]
ROUTE["路由 :id<br/>string"] --> CMP["OrderDetail"]
SVC -->|"錯：get&lt;Order&gt;"| LIE["編譯期叫 Order<br/>執行期仍是髒資料"]
SVC -->|"對：safeParse"| OK["Signal&lt;Order&gt;"]
ROUTE -->|"錯：裸字串"| BARE["id: string"]
ROUTE -->|"對：parseOrderId"| BRAND["OrderId"]
OK --> TPL["模板 @switch"]
BRAND --> CMP
TPL -->|"錯：對 order() 呼叫縮小"| LOST["縮小丟掉"]
TPL -->|"對：@let 取名再 @switch"| NARROW["PaidPayment 專屬欄位"]

classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class API,ROUTE,SVC,CMP,TPL base
class LIE,BARE,LOST bad
class OK,BRAND,NARROW good
{% endmermaid %}

## 為什麼「畫面型別檢查開了」仍不夠

Angular 可以開 `strictTemplates`，讓模板表達式也走型別檢查。這解決的是「模板寫錯屬性名」這一類問題，不是「HTTP 回應是不是真的 Order」。

- 模板檢查：元件類別上的欄位、`input()` 的型別、模板裡存取的屬性是否存在。
- 執行期驗證：JSON 進系統時，欄位型別、枚舉值、品牌格式是否成立。
- 兩者互補。只開 `strictTemplates`、service 仍寫 `get<Order>()`，等於門禁只檢查證件格式、不核對人臉。

{% note danger %}
**不要用泛型回傳假裝驗證過**
`HttpClient.get<Order>()` 的 `Order` 是斷言，不是 parse。上線篇用 zod 的 `safeParse` 擋髒 JSON；本篇把同一道門放在 Angular service 裡，對外只暴露已驗證的 `Order`。
{% endnote %}

## 本篇後面各章擋哪一段

- 第二章：service 邊界——`inject(HttpClient)`、parse once、Signal／Observable 只暴露 `Order`。
- 第三章：DI 與元件輸入——`inject()`、`InjectionToken`、`input()`／`output()`／`model`，把已驗證的 `Order` 當 input。
- 第四章：模板 narrowing——為什麼 signal 讀取不縮小、`@let` 與 `@if (…; as …)` 怎麼救、`*ngIf` 的位置。
- 第五章：Forms——響應式表單值型別、送出時 schema `safeParse`、逐欄錯誤對整單退回。
- 第六章：路由／Guard／`OrderId`——參數驗證位置；與 React 篇共用 schema。

回到 OrderDesk：痛點不在「會不會寫 Angular 語法」，而在「型別保證停在哪一層」。下一章先把 service 這一層釘死。

# Service 邊界：parse once，對外只暴露 Order

Angular service 該在哪裡呼叫 schema、為什麼 `get<Order>()` 不能當驗證，以及對外要用 Signal 還是 Observable 時，型別契約該長什麼樣子。

## 共用 schema（框架無關）

延續上線篇：檢查邏式與型別同源。後台與前台 React 都 import 同一份：

```ts result.ts
// result.ts —— 上線篇的 Result（精簡版）
export type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

export const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });
```

```ts order-schema.ts
// order-schema.ts —— 框架無關：zod schema（延續上線篇接縫）
import { z } from 'zod';

export const OrderItemSchema = z.object({
  sku: z.string().min(1),
  name: z.string().min(1),
  price: z.number().int().nonnegative(),
  qty: z.number().int().positive(),
});

export const PaymentSchema = z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('pending') }),
  z.object({
    kind: z.literal('paid'),
    paidAt: z.string().min(1),
    method: z.enum(['card', 'transfer']),
  }),
  z.object({
    kind: z.literal('refunded'),
    refundedAt: z.string().min(1),
    amount: z.number().int().nonnegative(),
  }),
  z.object({ kind: z.literal('failed'), reason: z.string().min(1) }),
]);

export const OrderSchema = z.object({
  id: z.string().regex(/^A\d{4,}$/),
  status: z.enum(['draft', 'placed', 'shipped', 'cancelled']),
  payment: PaymentSchema,
  discount: z.number().int().nonnegative(),
  items: z.array(OrderItemSchema).min(1),
  note: z.string().optional(),
});

export type OrderFromSchema = z.infer<typeof OrderSchema>;

export function parseOrder(raw: unknown): OrderFromSchema {
  return OrderSchema.parse(raw);
}

export function safeParseOrder(raw: unknown) {
  return OrderSchema.safeParse(raw);
}
```

`OrderFromSchema` 與 `order-model.ts` 的 `Order` 在欄位上應對齊。實務上選一條路：要嘛型別完全由 `z.infer` 推出（上線篇做法），要嘛手寫 `Order` 再用型別測試鎖住兩邊相等。本篇後續元件 import 的是 `Order`（領域名）與 `safeParseOrder`（邊界函式）；不要在元件裡直接碰 `z`。

## 錯：相信泛型回傳

```ts order.service.cast.ts
// order.service.cast.ts —— 錯：泛型 = 斷言
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { map, type Observable } from 'rxjs';
import type { Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderServiceCast {
  private readonly http = inject(HttpClient);

  load(id: string): Observable<Order> {
    return this.http.get<Order>(`/api/orders/${id}`);
  }

  // 看起來比較「嚴謹」，其實還是斷言
  loadMapped(id: string): Observable<Order> {
    return this.http.get(`/api/orders/${id}`).pipe(
      map((body) => body as Order),
    );
  }
}
```

這兩種寫法在編譯期都通過。把上線篇那包髒 JSON（`price` 是字串、`qty` 是負數、`status` 不在枚舉裡）丟進去，subscribe 之後拿到的仍是髒物件，只是變數名叫 `Order`。

## 對：在 service 內 parse 一次

```ts order.service.ts
// order.service.ts —— 對：邊界 parse，對外只暴露 Order
import { Injectable, inject, signal, computed, type Signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';
import { safeParseOrder } from './order-schema';
import type { Order } from './order-model';

export type OrderLoadState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'ready'; order: Order }
  | { status: 'invalid'; messages: string[] }
  | { status: 'http-error'; message: string };

@Injectable({ providedIn: 'root' })
export class OrderService {
  private readonly http = inject(HttpClient);

  private readonly state = signal<OrderLoadState>({ status: 'idle' });

  readonly loadState: Signal<OrderLoadState> = this.state.asReadonly();
  readonly order: Signal<Order | null> = computed(() => {
    const s = this.state();
    return s.status === 'ready' ? s.order : null;
  });
  readonly fieldErrors: Signal<string[]> = computed(() => {
    const s = this.state();
    return s.status === 'invalid' ? s.messages : [];
  });

  async loadById(id: string): Promise<void> {
    this.state.set({ status: 'loading' });
    try {
      const raw: unknown = await firstValueFrom(
        this.http.get(`/api/orders/${id}`),
      );
      const parsed = safeParseOrder(raw);
      if (!parsed.success) {
        this.state.set({
          status: 'invalid',
          messages: parsed.error.issues.map(
            (issue) => `${issue.path.join('.') || '(root)'} → ${issue.message}`,
          ),
        });
        return;
      }
      // parsed.data 的形狀與 Order 對齊；這裡當成 Order 交給畫面
      this.state.set({ status: 'ready', order: parsed.data });
    } catch (e) {
      const message = e instanceof Error ? e.message : '網路或伺服器錯誤';
      this.state.set({ status: 'http-error', message });
    }
  }
}
```

**解析**

- `inject(HttpClient)`：Angular 14 起可用；本篇全面用 `inject()`，不用建構子參數列表宣告依賴。
- `http.get` 不帶泛型：回應先當 `unknown`（透過 `raw: unknown` 收住）。這一步逼你走 schema。
- `safeParseOrder`：失敗時狀態是 `invalid`，訊息帶欄位路徑。成功才進 `ready`。畫面永遠拿不到「半套 Order」。
- 對外 Signal：`order` 是 `Order | null`，`fieldErrors` 是字串陣列。元件不必知道 zod 的 `ZodError` 長什麼樣子。
- `OrderLoadState` 用判別聯合：模板可以用 `@switch (loadState().status)` 窮盡處理，和基礎篇的 `PaymentStatus` 同一套思路。

## 若你仍需要 Observable

有些既有攔截器、resolver、或 RxJS 組合還活在 Observable 世界。可以 parse 後再發出，但契約不變——訂閱端拿到的仍是 `Order`，失敗走錯誤通道或自訂結果型別：

```ts order.service.observable.ts
// order.service.observable.ts —— Observable 版本：仍在 pipe 內 parse
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { map, type Observable } from 'rxjs';
import { safeParseOrder } from './order-schema';
import type { Order } from './order-model';

export type OrderFetchResult =
  | { ok: true; order: Order }
  | { ok: false; messages: string[] };

@Injectable({ providedIn: 'root' })
export class OrderObservableService {
  private readonly http = inject(HttpClient);

  fetch(id: string): Observable<OrderFetchResult> {
    return this.http.get(`/api/orders/${id}`).pipe(
      map((raw: unknown): OrderFetchResult => {
        const parsed = safeParseOrder(raw);
        if (!parsed.success) {
          return {
            ok: false,
            messages: parsed.error.issues.map(
              (issue) => `${issue.path.join('.')} → ${issue.message}`,
            ),
          };
        }
        return { ok: true, order: parsed.data };
      }),
    );
  }
}
```

不要回傳 `Observable<Order>` 卻在錯誤時讓訂閱端拿到殘缺物件。要嘛 `OrderFetchResult`，要嘛失敗時走 `throwError` 並在上層統一處理——但後者會把「驗證失敗」與「HTTP 500」混成同一條錯誤通道，後台通常比較不好拆訊息。

## 易混點：httpResource 的泛型也是斷言

Angular 22 的 `httpResource` 是穩定 API，把請求的 loading／error／value 都做成 signal，很適合列表與詳情頁。它管的是「請求生命週期」，不是「JSON 是否符合 Order」：`httpResource<Order>(...)` 的 `Order` 與 `http.get<Order>` 一樣只是斷言。差別是它提供 `parse` 選項，讓你把驗證放在邊界上。

```ts order.resource.ts
// order.resource.ts —— httpResource + parse：生命週期交給 resource，形狀交給 schema
import { Injectable, signal } from '@angular/core';
import { httpResource } from '@angular/common/http';
import { safeParseOrder } from './order-schema';
import type { Order } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderResourceService {
  readonly orderId = signal<string | null>(null);

  // 網址函式回傳 undefined 時不送請求；orderId 變了才重新請求
  readonly order = httpResource<Order>(
    () => {
      const id = this.orderId();
      return id === null ? undefined : `/api/orders/${id}`;
    },
    {
      // raw 是 HTTP 層拿到的 unknown；驗證失敗丟錯，resource 進入 error 狀態
      parse: (raw: unknown): Order => {
        const parsed = safeParseOrder(raw);
        if (!parsed.success) {
          throw new Error(parsed.error.issues.map((issue) => issue.message).join('; '));
        }
        return parsed.data;
      },
    },
  );
}
```

**解析**

- `parse` 之前，回應是 `unknown`；通過之後 `order.value()` 才是 `Order | undefined`（還沒有值時是 `undefined`）。
- 驗證失敗與 HTTP 失敗，resource 都會落在 `error` 狀態，兩者不易分開呈現。若後台需要「欄位錯誤」與「連線錯誤」不同的畫面，仍建議用本章主線的 `OrderLoadState`。
- 在 `error` 狀態直接讀 `value()` 會丟例外（見 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %}），模板裡先看 `hasValue()` 或 `status()`。

條件 → 選擇：

- 需要把驗證錯誤與 HTTP 錯誤分開呈現 → 自管 `OrderLoadState`（本章主線）。
- 只需 loading／error／value，且網址會跟著 signal 變 → `httpResource` 加 `parse`。
- 不要期待：`get<Order>`、`httpResource<Order>`、`as Order` 任一者能擋髒 JSON；擋的是 `parse` 裡那道 `safeParse`。

{% note info %}
**parse once 的意思**
同一筆 HTTP 回應只驗證一次，結果放進 Signal 或快取。子元件用 `input()` 收 `Order`，不要每個子樹再 parse 一次，也不要為了「保險」在模板裡重複斷言。
{% endnote %}

回到 OrderDesk：service 現在要嘛給你真的 `Order`，要嘛給你可顯示的欄位錯誤。下一章處理元件怎麼把這份 `Order` 接進來。

# DI 與元件輸入：inject、input、output、model

Angular 22 元件如何用 `inject()` 取依賴、用 `input()`／`output()`／`model` 傳遞已驗證的 `Order`，以及為什麼不要再用建構子 DI 當預設寫法。

## inject()：依賴從欄位來，不從建構子參數來

```ts order-detail.component.ts
// order-detail.component.ts —— inject + 把 Order 當 input
import {
  Component,
  computed,
  inject,
  input,
  output,
  model,
} from '@angular/core';
import { OrderService } from './order.service';
import { nextStep, type Order, type OrderStatus } from './order-model';

@Component({
  standalone: true,
  selector: 'app-order-detail',
  templateUrl: './order-detail.html',
})
export class OrderDetailComponent {
  private readonly orders = inject(OrderService);

  // 父層傳入已驗證的 Order；required 避免「忘了綁」變成 undefined
  readonly order = input.required<Order>();

  // 雙向：客服編輯中的備註草稿（尚未送出）
  readonly noteDraft = model<string>('');

  // 通知父層：使用者按下「標記已出貨」
  readonly statusChange = output<OrderStatus>();

  readonly stepLabel = computed(() => nextStep(this.order()));
  readonly itemCount = computed(() =>
    this.order().items.reduce((sum, item) => sum + item.qty, 0),
  );

  markShipped(): void {
    if (this.order().payment.kind !== 'paid') return;
    this.statusChange.emit('shipped');
  }

  reloadFromService(id: string): void {
    void this.orders.loadById(id);
  }
}
```

**解析**

- `inject(OrderService)`：在欄位初始化時解析 DI。測試時用 `TestBed.overrideProvider` 或 `runInInjectionContext`；不必為了注入把建構子寫成參數清單。
- `input.required<Order>()`：回傳的是 Signal。模板與 `computed` 都透過 `order()` 讀取。型別是 `Order`，不是 `Order | undefined`。
- `model<string>('')`：給需要雙向綁定的草稿狀態。父層可用雙向綁定語法同步；送出前仍要走第五章的 schema。
- `output<OrderStatus>()`：事件值型別明確。父層 handler 的參數就是 `OrderStatus`，不會退回 `any`。
- `computed`：從 `order()` 派生 UI 字串與加總；訂單 input 變了自動重算。

## InjectionToken：沒有類別的依賴也要有型別

`inject()` 的參數通常是 service 類別，類別本身就是型別。但 API 位址、功能開關、分頁大小這類設定沒有類別可用，若只用字串當 key，`inject('API_BASE')` 的回傳是 `unknown` 或需要斷言。`InjectionToken<T>` 把型別綁在 token 上。

```ts app-config.ts
// app-config.ts —— 型別化的設定 token
import { InjectionToken } from '@angular/core';

export interface OrderDeskConfig {
  readonly apiBase: string;
  readonly pageSize: number;
  readonly enableRefund: boolean;
}

export const ORDER_DESK_CONFIG = new InjectionToken<OrderDeskConfig>('ORDER_DESK_CONFIG');

// app.config.ts 裡提供：
// providers: [{ provide: ORDER_DESK_CONFIG, useValue: { apiBase: '/api', pageSize: 20, enableRefund: false } }]

// 使用端（在注入環境，例如欄位初始化）：
// private readonly config = inject(ORDER_DESK_CONFIG); // 型別是 OrderDeskConfig
```

**解析**

- `new InjectionToken<OrderDeskConfig>(...)`：型別參數決定 `inject(ORDER_DESK_CONFIG)` 的回傳型別，使用端不需要斷言。
- `provide` 那邊的 `useValue` 會對照 `OrderDeskConfig` 檢查嗎？不會完整檢查：`providers` 陣列的型別很寬，漏欄位的 `useValue` 可能通過編譯。要擋，就把提供包成函式：`provideOrderDeskConfig(config: OrderDeskConfig): Provider`，由函式簽名把關。
- 還有一個執行期邊界：設定若來自 `window.__CONFIG__` 或 `fetch('/config.json')`，同樣是 `unknown`，要先 `safeParse` 再交給 token，與 HTTP 回應同一道理。

## input 的 transform：模板屬性是字串

在模板裡寫 `<app-qty qty="3" />`（沒有方括號）時，傳進去的是字串 `'3'`，不是數字。`input()` 的 `transform` 選項負責在邊界轉型，並且讓 input 的「寫入型別」與「讀出型別」分開。

```ts qty-badge.component.ts
// qty-badge.component.ts —— input transform：寫入型別與讀出型別不同
import { Component, booleanAttribute, input, numberAttribute } from '@angular/core';

@Component({
  standalone: true,
  selector: 'app-qty-badge',
  template: `<span [class.low]="low()">{{ qty() }}</span>`,
})
export class QtyBadgeComponent {
  // 讀出是 number；模板可以寫 qty="3"（字串）或 [qty]="3"（數字）
  readonly qty = input(0, { transform: numberAttribute });
  // 讀出是 boolean；模板可以寫 low（空屬性）或 low="false"
  readonly low = input(false, { transform: booleanAttribute });
}
```

**解析**

- `input(0, { transform: numberAttribute })` 的型別是「寫入 `unknown`、讀出 `number`」。`numberAttribute` 遇到無法轉成數字的字串會回傳 `NaN`（或你給的 fallback），不會報錯：型別只保證是 `number`，不保證是合法數量。
- 不要期待：`transform` 能取代驗證。它只負責把屬性語法轉成型別，業務規則（數量要正整數）仍在邊界 `safeParse`。
- 路由參數也是這個形狀：啟用 `withComponentInputBinding()` 後，路由參數可以直接綁到元件的 `input()`，拿到的是字串，仍需 `parseOrderId`（第六章）。

## Observable 接進 Signal：undefined 從哪來

既有 RxJS 管線要交給模板時，`toSignal` 是橋。它的型別有一個容易忽略的細節：訂閱到第一個值之前 signal 要有值，預設就是 `undefined`，所以型別是 `Signal<T | undefined>`。

```ts order-feed.component.ts
// order-feed.component.ts —— toSignal 的三種型別結果
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { OrderObservableService, type OrderFetchResult } from './order.service.observable';
import type { OrderId } from './order-id';

@Component({ standalone: true, selector: 'app-order-feed', template: '' })
export class OrderFeedComponent {
  private readonly orders = inject(OrderObservableService);

  // 預設：Signal<OrderFetchResult | undefined>；模板要處理「還沒有值」
  readonly maybe = toSignal(this.orders.fetch('A1001' as OrderId));

  // 給初始值：Signal<OrderFetchResult | { ok: false; messages: string[] }>；undefined 消失
  readonly withInitial = toSignal(this.orders.fetch('A1001' as OrderId), {
    initialValue: { ok: false, messages: ['尚未載入'] } as const,
  });
}
```

- `toSignal(source)`：型別含 `undefined`，模板裡每次讀都要先擋；這是它誠實的地方，不是缺點。
- `initialValue`：給了就沒有 `undefined`，但要自己決定「尚未載入」在領域上長什麼樣子。上面的 `as const` 只是示意；實務上會用 `OrderLoadState` 的 `idle`／`loading` 當初始值。
- `requireSync: true`：只適合同步發值的來源（例如 `BehaviorSubject`、帶 `startWith` 的管線）；來源沒有同步發值時會丟執行期錯誤，不是型別錯誤。
- 上面範例為了簡短用了 `as OrderId`；正式程式碼這個值只能來自 `parseOrderId`（第六章）。

## 錯：用 @Input 可選屬性 + 建構子 DI 混寫

```ts order-detail.legacy.ts
// order-detail.legacy.ts —— 錯／過時混寫：可選 Input + 建構子 DI
import { Component, EventEmitter, Input, Output } from '@angular/core';
import { OrderService } from './order.service';
import type { Order, OrderStatus } from './order-model';

@Component({
  standalone: true,
  selector: 'app-order-detail-legacy',
  templateUrl: './order-detail.html',
})
export class OrderDetailLegacyComponent {
  @Input() order?: Order;
  @Output() statusChange = new EventEmitter<OrderStatus>();

  constructor(private readonly orders: OrderService) {}

  get stepLabel(): string {
    // order 可能是 undefined；每個方法都要防守，或執行期爆掉
    return this.order ? '…' : '尚無訂單';
  }
}
```

問題不只是「舊 API」：

- `@Input() order?: Order` 讓「沒傳入」與「傳入了」在型別上混在一起；子樹到處寫 `this.order!` 或可選鏈，錯誤被推到執行期。
- 建構子 DI 與 `inject()` 混用時，測試與閱讀成本上升；本篇統一 `inject()`。
- getter 不會像 `computed` 那樣清楚表達依賴；在 Signals 為主的樹裡，派生值優先用 `computed`。

## 父層怎麼組

```ts order-page.component.ts
// order-page.component.ts —— 父層：service 狀態 → 子層 input
import { Component, inject, effect } from '@angular/core';
import { OrderService } from './order.service';
import { OrderDetailComponent } from './order-detail.component';
import type { OrderStatus } from './order-model';

@Component({
  standalone: true,
  selector: 'app-order-page',
  imports: [OrderDetailComponent],
  templateUrl: './order-page.html',
})
export class OrderPageComponent {
  readonly orders = inject(OrderService);
  noteDraft = '';

  constructor() {
    // 示範：進入頁面時載入。實際專案可改路由 resolver／guard（第六章）
    void this.orders.loadById('A1001');
  }

  onStatusChange(next: OrderStatus): void {
    // 真正改狀態應打 API，並在回應後再 parse 一次
    console.log('status →', next);
  }
}
```

```html order-page.html
<!-- order-page.html —— 依 loadState 分支，成功才把 Order 丟給子元件 -->
@switch (orders.loadState().status) {
  @case ('loading') {
    <p>載入中…</p>
  }
  @case ('invalid') {
    <ul>
      @for (msg of orders.fieldErrors(); track msg) {
        <li>{{ msg }}</li>
      }
    </ul>
  }
  @case ('http-error') {
    <p>無法載入訂單</p>
  }
  @case ('ready') {
    @if (orders.order(); as order) {
      <app-order-detail
        [order]="order"
        [(noteDraft)]="noteDraft"
        (statusChange)="onStatusChange($event)"
      />
    }
  }
  @default {
    <p>尚未載入</p>
  }
}
```

**解析**

- 父層負責「載入狀態機」；子層 `OrderDetailComponent` 假設自己一定拿得到 `Order`。職責切開之後，子層模板不必到處 `@if (order)`。
- `[(noteDraft)]` 對應子層的 `model`。這是草稿，不是伺服器上的 `order.note`；送出時再合併進 payload。
- `@for (...; track msg)`：Angular 控制流程的 trace 表達式；不要退回 `*ngFor`。

## input 傳 Order，不要傳 raw JSON

```ts order-summary.wrong.ts
// order-summary.wrong.ts —— 錯：input 收 unknown / Record，把驗證推給每個子元件
import { Component, input } from '@angular/core';

@Component({
  standalone: true,
  selector: 'app-order-summary-wrong',
  template: `<p>訂單摘要</p>`,
})
export class OrderSummaryWrongComponent {
  readonly payload = input.required<Record<string, unknown>>();
}
```

條件 → 選擇：

- 資料已過 service 邊界 → `input.required<Order>()`。
- 資料來自表單草稿 → 用表單型別或 `model`，送出前 `safeParse`（第五章）。
- 資料來自路由 → 先變成 `OrderId`，再交給 service（第六章）。
- 不要期待：在十個子元件各自 `as Order` 能取代一次邊界驗證。

{% note warning %}
**Signals 讀值要加括號**
`order` 是 `InputSignal<Order>`，在 `.ts` 裡讀 `this.order()`，在模板裡也是函式呼叫。漏括號時，型別常常變成 Signal 本身，後續屬性存取會整段錯位。
{% endnote %}

回到 OrderDesk：元件樹現在傳遞的是「已經是 Order 的物件」。下一章處理模板裡對 `payment.kind` 的縮小。

# Template narrowing：@if、@switch 與 PaymentStatus

為什麼在 `.ts` 裡有效的判別聯合縮小，進到 Angular 模板後可能失效；`@if`／`@switch` 要怎麼寫才留得住 `PaidPayment` 的專屬欄位；以及舊的 `*ngIf` 為什麼不該當主線。

## 先在 .ts 裡複習一次縮小

```ts payment-label.ts
// payment-label.ts —— 純 TS：switch 縮小（與基礎篇相同機制）
import {
  assertNever,
  type PaymentStatus,
} from './order-model';

export function paymentLabel(payment: PaymentStatus): string {
  switch (payment.kind) {
    case 'pending':
      return '等待付款';
    case 'paid':
      return `已付款（${payment.method}）＠${payment.paidAt}`;
    case 'refunded':
      return `已退款 NT$ ${payment.amount}`;
    case 'failed':
      return `失敗：${payment.reason}`;
    default:
      return assertNever(payment);
  }
}
```

在 `.ts` 裡，`case 'paid'` 之後 `payment.method` 合法。模板若無法同等縮小，你會被迫把顯示邏輯全部搬回 `.ts`，或在模板裡用可選鏈吞掉錯誤——後台畫面就會出現空白的「已付款時間」。下面先看哪種模板寫法會失去縮小，再看怎麼寫。

## 錯：對 signal 的讀取結果做縮小

`order` 是 `InputSignal<Order>`，要讀值必須呼叫 `order()`。直覺會把 `@switch (order().payment.kind)` 寫下去，然後在 `@case ('paid')` 裡讀 `order().payment.paidAt`。這份模板編譯不過：

```html order-detail.wrong-narrow.html
<!-- order-detail.wrong-narrow.html —— 錯：呼叫結果不會被縮小 -->
@switch (order().payment.kind) {
  @case ('paid') {
    <!-- 預期錯誤：Property 'paidAt' does not exist on type 'PaymentStatus'（PendingPayment 等成員沒有） -->
    <p>{{ order().payment.paidAt }}</p>
  }
}
```

**機制**

- TypeScript 的縮小只追蹤「參照」：變數、參數、屬性存取路徑，例如 `payment.kind`。`order()` 是函式呼叫，每次呼叫理論上都可能回傳不同的值，所以編譯器不會假設「上一行的 `order()` 與這一行的 `order()` 是同一個物件」。
- 模板會被編譯成 TypeScript 來檢查，所以這條規則直接作用在模板上。`.ts` 裡你不會踩到，是因為你本來就會寫 `const payment = this.order().payment`，先取名字。
- 這同時是 signal 的缺點與優點：缺點是不能直接縮小；優點是型別系統誠實地告訴你「這個值可能在兩次讀取之間變了」。

## 對：@let 取名，再 @switch

解法是把 signal 的讀取結果先存成一個名字。Angular 18.1 起的 `@let` 宣告的是唯讀區域變數，名字背後是固定的值，縮小就能生效。

```html order-detail.html
<!-- order-detail.html —— 對：@let 取名後，@switch 的縮小生效 -->
<article>
  <h1>訂單詳情</h1>

  <section>
    <h2>付款</h2>
    @let payment = order().payment;
    @switch (payment.kind) {
      @case ('pending') {
        <p>等待買家付款</p>
      }
      @case ('paid') {
        <p>已付款（{{ payment.method }}）時間 {{ payment.paidAt }}</p>
        <button type="button" (click)="markShipped()">標記出貨</button>
      }
      @case ('refunded') {
        <p>退款金額 {{ payment.amount }}，時間 {{ payment.refundedAt }}</p>
      }
      @case ('failed') {
        <p>失敗原因：{{ payment.reason }}</p>
      }
      @default never;
    }
  </section>

  <section>
    <h2>明細</h2>
    <ul>
      @for (item of order().items; track item.sku) {
        <li>{{ item.name }} × {{ item.qty }}（{{ item.price }}）</li>
      }
    </ul>
  </section>

  <section>
    <h2>客服備註草稿</h2>
    <label>
      備註
      <input [value]="noteDraft()" (input)="onNoteInput($event)" />
    </label>
  </section>
</article>
```

**解析**

- `@let payment = order().payment;`：只讀一次，`payment` 在整個區塊內是同一個值。`@case ('paid')` 內 `payment.method`、`payment.paidAt` 被看成 `PaidPayment` 的欄位。
- `@default never;`：Angular 的窮盡檢查語法，等同 `.ts` 裡的 `assertNever`。之後在 `PaymentStatus` 加一個 `disputed`，這份模板會編譯失敗並點名漏掉的值；上面少寫任何一個 `@case` 同樣會失敗。
- 輸入事件不要寫 `$any($event.target).value`：`$any` 等於關掉檢查。把處理邏輯放回元件，用有型別的函式接事件（下一節）。

```ts order-detail.note.ts
// order-detail.note.ts —— 元件裡有型別的事件處理（補在 OrderDetailComponent 內）
onNoteInput(event: Event): void {
  const target = event.target;
  if (target instanceof HTMLInputElement) {
    this.noteDraft.set(target.value);
  }
}
```

`instanceof HTMLInputElement` 是一個真正的守衛：`event.target` 的型別只是 `EventTarget | null`，守衛之後才有 `value`，不需要斷言。

{% mermaid graph TB %}
CALL["order().payment.kind<br/>函式呼叫"] -->|"不縮小"| BAD["paidAt 讀不到"]
LET["@let payment = order().payment"] --> SW{"@switch payment.kind"}
SW -->|"paid"| OKP["PaidPayment<br/>method, paidAt"]
SW -->|"default never"| EX["漏 case 就編譯失敗"]

classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class CALL base
class BAD bad
class LET,SW,OKP,EX good
{% endmermaid %}

## @if 的 as 別名：只關心單一狀態時

只在乎「已付款」這一種狀態時，用 `@if` 加別名，區塊內同樣是固定的名字：

```html order-paid-banner.html
<!-- order-paid-banner.html —— @if 別名：區塊內縮成 PaidPayment -->
@let payment = order().payment;
@if (payment.kind === 'paid') {
  <aside>付款方式 {{ payment.method }}｜{{ payment.paidAt }}</aside>
}
```

`@if (order().note; as note)` 這種「可選值取出」的寫法也一樣：`as` 之後的 `note` 是 `string`，區塊內不需要再判斷 `undefined`。

## 與 *ngIf 的關係

舊的 `*ngIf` 並不是「不會縮小」：`NgIf` 指令宣告了型別守衛（template guard），`*ngIf="payment.kind === 'paid'"` 在變數上同樣能縮小。同樣的 signal 呼叫限制也適用，所以 `order().payment.kind` 不管用 `*ngIf` 還是 `@if` 都會踩到。它被淘汰的理由在別處：

- 官方已把 `NgIf`、`NgForOf`、`NgSwitch` 標為棄用，方向是移除，新程式碼應該用內建控制流程。
- 多個並列的 `*ngIf` 沒有窮盡檢查：新增 `disputed` 狀態時，不會有任何編譯錯誤逼你補畫面；`@switch` 加 `@default never;` 才有。
- 使用 `*ngIf` 必須匯入 `NgIf` 或 `CommonModule`；漏了只會得到警告，畫面行為卻是錯的（細節在 {% post_link angular-22-components Angular 22.2.7 元件與模板 %}）。

舊碼遷移中可以暫時保留，新畫面不要新增。

## 列表：@for 與 track

```html order-items.html
<!-- order-items.html —— @for：track 用穩定鍵 -->
@for (item of order().items; track item.sku) {
  <div>
    <span>{{ item.sku }}</span>
    <span>{{ item.name }}</span>
  </div>
} @empty {
  <p>沒有明細（通過 schema 的訂單不該走到這裡）</p>
}
```

- `track item.sku`：SKU 在 OrderDesk 明細內應唯一；不要 `track $index` 除非列表真的沒有穩定 id。
- `@empty`：處理空陣列 UI。若 schema 要求 `items.min(1)`，成功 parse 的訂單理論上不會進 `@empty`；若進了，代表有人略過 service 邊界直接塞物件。

## 易混點：模板檢查與 tsc 檔案檢查

`.ts` 檔案的縮小由 TypeScript 編譯器負責；模板表達式由 Angular 編譯器轉成可檢查的 TypeScript，再交給型別系統。兩者規則相同（所以才會有「呼叫結果不縮小」這種共通限制），但跑在不同的流程裡。

- CLI：用 TypeScript 7.0.2 的 `tsc` 做專案層級檢查，模板檢查走 `ng build` 的 `ngc`；是否支援 7.0 看你鎖定的 Angular 版本的 TypeScript peer 範圍。
- 編輯器：Angular Language Service 依賴 TypeScript 的程式化 API；在 7.0 原生編譯器尚未提供同等 API 前，編輯器端常需並排保留 6.x，提示與 CLI 結果偶爾不一致時，以 CLI 為準。
- 升級工具鏈時，用一個最小的 `@let payment = …; @switch (payment.kind)` 案例當煙霧測試，確認 `@case` 內的縮小與 `@default never;` 的錯誤都還在。

{% note warning %}
**不要為了通過模板檢查而把聯合拆成 any**
若某個巢狀表達式報錯，優先把分支搬到純函式（`paymentLabel`、`canShip(order)`），或先用 `@let` 取名，而不是 `$any(...)` 或 `order().payment as PaidPayment`。斷言會讓上線篇建好的邊界重新開一個洞。
{% endnote %}

條件 → 選擇：

- 聯合成員有專屬欄位或專屬按鈕 → `@let` 取名加 `@switch (….kind)`，並寫 `@default never;`。
- 單一可選值（`order | null`）→ `@if (order(); as order) { … }`。
- 舊碼遷移中 → 可暫時保留 `*ngIf`，但新畫面不要新增。
- 不要期待：關掉 `strictTemplates` 會讓舊模板「變正確」；它只是讓錯誤晚點爆炸。

回到 OrderDesk：付款狀態的畫面分支現在跟 `.ts` 的 `switch` 對齊。下一章處理客服改單時的表單值型別。

# Forms：響應式表單值型別與 safeParse

Angular 嚴格型別的響應式表單如何描述「編輯中的訂單欄位」、為什麼 `form.value` 仍然不是 `Order`，以及送出時要用 schema `safeParse` 做逐欄錯誤還是整單退回。

## 表單值 ≠ 領域 Order

客服在後台改的是「可編輯子集」：備註、折扣、或許還有數量。`Order.id`、`payment` 這類欄位往往不是這張表單該改的。因此表單型別應該是編輯模型，不是直接 `FormGroup<Order>`。

```ts order-edit.model.ts
// order-edit.model.ts —— 框架無關：表單要編輯的子集
export interface OrderEditInput {
  discount: number;
  note: string;
  items: readonly { sku: string; qty: number }[];
}
```

```ts order-edit.schema.ts
// order-edit.schema.ts —— 送出前驗證編輯子集
import { z } from 'zod';

export const OrderEditSchema = z.object({
  discount: z.number().int().nonnegative(),
  note: z.string(),
  items: z
    .array(
      z.object({
        sku: z.string().min(1),
        qty: z.number().int().positive(),
      }),
    )
    .min(1),
});

export type OrderEdit = z.infer<typeof OrderEditSchema>;
```

## 嚴格型別 FormGroup

```ts order-edit.form.ts
// order-edit.form.ts —— 對：非空控制、明確表單型別
import { FormArray, FormControl, FormGroup } from '@angular/forms';
import type { Order } from './order-model';

export type OrderEditForm = FormGroup<{
  discount: FormControl<number>;
  note: FormControl<string>;
  items: FormArray<
    FormGroup<{
      sku: FormControl<string>;
      qty: FormControl<number>;
    }>
  >;
}>;

export function createOrderEditForm(order: Order): OrderEditForm {
  return new FormGroup({
    discount: new FormControl(order.discount, { nonNullable: true }),
    note: new FormControl(order.note ?? '', { nonNullable: true }),
    items: new FormArray(
      order.items.map(
        (item) =>
          new FormGroup({
            sku: new FormControl(item.sku, { nonNullable: true }),
            qty: new FormControl(item.qty, { nonNullable: true }),
          }),
      ),
    ),
  });
}
```

**解析**

- `nonNullable: true`：`reset()` 回到初始值，而不是把控制變成 `null`。少掉到處 `| null` 的噪音。
- `FormControl<number>`：數量與折扣在表單層就是數字。若你用原生 `input type="text"` 又沒轉型，執行期仍可能是字串——這正是送出時還要 `safeParse` 的理由之一。
- 表單型別描述「控制樹的形狀」；它不保證使用者輸入通過業務規則（折扣可否大於小計、SKU 是否存在）。

## 錯：把 form.getRawValue() 直接當 Order

```ts order-edit.submit.wrong.ts
// order-edit.submit.wrong.ts —— 錯：表單值斷言成 Order
import type { Order } from './order-model';
import type { OrderEditForm } from './order-edit.form';

export function submitWrong(form: OrderEditForm, base: Order): Order {
  const value = form.getRawValue();
  // 編譯器若被 as 說服，會讓缺 payment／id 的物件混進去
  return {
    ...base,
    ...value,
  } as Order;
}
```

`value` 只有 `discount`／`note`／`items` 子集；展開後仍缺執行期保證。`as Order` 把「編輯草稿」偽裝成「完整訂單」。

## 對：送出時 safeParse，再合併

```ts order-edit.submit.ts
// order-edit.submit.ts —— 對：safeParse 編輯子集，再合成更新指令
import { OrderEditSchema } from './order-edit.schema';
import type { OrderEditForm } from './order-edit.form';
import type { Order } from './order-model';

export type SubmitEditResult =
  | { ok: true; patch: { discount: number; note: string; items: Order['items'] } }
  | { ok: false; fieldErrors: Record<string, string[]> };

export function submitOrderEdit(
  form: OrderEditForm,
  base: Order,
): SubmitEditResult {
  const raw = form.getRawValue();
  const parsed = OrderEditSchema.safeParse(raw);
  if (!parsed.success) {
    const fieldErrors: Record<string, string[]> = {};
    for (const issue of parsed.error.issues) {
      const key = issue.path.join('.') || '_form';
      fieldErrors[key] ??= [];
      fieldErrors[key].push(issue.message);
    }
    return { ok: false, fieldErrors };
  }

  // 用 base 的 name/price 填回；只允許表單改 qty
  const priceBySku = new Map(base.items.map((item) => [item.sku, item]));
  const items = parsed.data.items.map((row) => {
    const prev = priceBySku.get(row.sku);
    if (!prev) {
      throw new Error(`表單出現原單沒有的 SKU：${row.sku}`);
    }
    return { ...prev, qty: row.qty };
  });

  return {
    ok: true,
    patch: {
      discount: parsed.data.discount,
      note: parsed.data.note,
      items,
    },
  };
}
```

```ts order-edit.component.ts
// order-edit.component.ts —— 元件：顯示逐欄錯誤
import { Component, effect, inject, input, signal } from '@angular/core';
import { ReactiveFormsModule } from '@angular/forms';
import { createOrderEditForm, type OrderEditForm } from './order-edit.form';
import { submitOrderEdit } from './order-edit.submit';
import type { Order } from './order-model';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';
import { safeParseOrder } from './order-schema';

@Component({
  standalone: true,
  selector: 'app-order-edit',
  imports: [ReactiveFormsModule],
  templateUrl: './order-edit.html',
})
export class OrderEditComponent {
  private readonly http = inject(HttpClient);

  readonly order = input.required<Order>();
  // 不要在欄位初始化時讀 input()：時機依版本／綁定順序而不穩
  readonly form: OrderEditForm = createOrderEditForm({
    id: 'A0000',
    status: 'draft',
    payment: { kind: 'pending' },
    discount: 0,
    items: [{ sku: 'TMP-00', name: 'placeholder', price: 0, qty: 1 }],
  });
  readonly fieldErrors = signal<Record<string, string[]>>({});
  readonly formError = signal<string | null>(null);

  constructor() {
    effect(() => {
      const current = this.order();
      this.form.reset({
        discount: current.discount,
        note: current.note ?? '',
        items: current.items.map((item) => ({ sku: item.sku, qty: item.qty })),
      });
      // items FormArray 長度若與訂單不一致，實務要重建 array；此處略
    });
  }

  async save(): Promise<void> {
    this.fieldErrors.set({});
    this.formError.set(null);

    const result = submitOrderEdit(this.form, this.order());
    if (!result.ok) {
      this.fieldErrors.set(result.fieldErrors);
      return;
    }

    try {
      const raw: unknown = await firstValueFrom(
        this.http.patch(`/api/orders/${this.order().id}`, result.patch),
      );
      const parsed = safeParseOrder(raw);
      if (!parsed.success) {
        // 整單退回：伺服器回應不符合 Order
        this.formError.set('伺服器回應無法通過訂單驗證');
        return;
      }
      // 成功：把新 Order 交給父層（可用 output）或 service.signal
      console.log('saved', parsed.data.id);
    } catch {
      this.formError.set('儲存失敗（網路或伺服器）');
    }
  }
}
```

```html order-edit.html
<!-- order-edit.html —— 逐欄錯誤與整單錯誤分開呈現 -->
<form [formGroup]="form" (ngSubmit)="save()">
  <label>
    折扣
    <input type="number" formControlName="discount" />
  </label>
  @if (fieldErrors()['discount']; as errs) {
    <ul>
      @for (e of errs; track e) {
        <li>{{ e }}</li>
      }
    </ul>
  }

  <label>
    備註
    <textarea formControlName="note"></textarea>
  </label>
  @if (fieldErrors()['note']; as errs) {
    <ul>
      @for (e of errs; track e) {
        <li>{{ e }}</li>
      }
    </ul>
  }

  <div formArrayName="items">
    @for (item of form.controls.items.controls; track item; let i = $index) {
      <div [formGroupName]="i">
        <span>{{ item.controls.sku.value }}</span>
        <input type="number" formControlName="qty" />
        @if (fieldErrors()['items.' + i + '.qty']; as errs) {
          <ul>
            @for (e of errs; track e) {
              <li>{{ e }}</li>
            }
          </ul>
        }
      </div>
    }
  </div>

  @if (formError(); as msg) {
    <p role="alert">{{ msg }}</p>
  }

  <button type="submit">儲存</button>
</form>
```

## 逐欄錯誤 vs 整單退回

後台欄位多，錯誤回報的顆粒度值得刻意選：

- 逐欄（field-level）：`safeParse` 的 `issues.path` 映射到控制名稱，客服只改紅框欄位。適合折扣、數量、備註長度這類本地規則。
- 整單（form-level）：庫存不足、金流狀態不允許改單、伺服器回傳無法 parse。這類錯誤沒有單一欄位可標，用 `formError`／toast。
- 兩者同時存在：先本地 `OrderEditSchema`，通過後打 API；API 業務失敗回 `Result`（上線篇），API 回應形狀失敗再 `safeParseOrder`。

{% mermaid graph LR %}
UI["表單 getRawValue"] --> LOCAL["OrderEditSchema.safeParse"]
LOCAL -->|"失敗"| FE["fieldErrors 逐欄"]
LOCAL -->|"成功"| API["PATCH /api/orders/:id"]
API -->|"業務失敗"| FL["formError 整單"]
API -->|"JSON 回應"| PARSE["OrderSchema.safeParse"]
PARSE -->|"失敗"| FL
PARSE -->|"成功"| OK["更新 Signal／畫面"]

classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class UI,LOCAL,API,PARSE base
class FE,FL bad
class OK good
{% endmermaid %}

## 易混點：Angular Validators 與 zod 怎麼分工

- `Validators.min(1)`：即時 UI 回饋，擋明顯空值。
- `OrderEditSchema`：送出當下的資料契約，含巢狀陣列與後續可加的 refine。
- 不要雙寫到飄掉：複雜規則（「折扣不得大於小計」）放在 zod `refine`／`superRefine`，Angular validator 只留最便宜的必填與型別。上線篇強調「宣告一次、檢查與型別同源」——表單層盡量消費同一份 schema，而不是維護兩套規則。

條件 → 選擇：

- 編輯子集欄位少、規則簡單 → 嚴格 `FormGroup` 型別 + 送出 `safeParse`。
- 欄位極多的後台大表 → 同樣結構，但錯誤 UI 一定要 path → 訊息的對照表，避免只彈一個「驗證失敗」。
- 不要期待：`form.valid === true` 等於通過 `OrderSchema`。Angular 的 valid 只反映你掛上去的 validators。

{% note info %}
**Signal Forms**
Angular 22 另有 Signal Forms，Angular 系列的 {% post_link angular-22-forms Angular 22.2.7 表單 %} 有完整介紹。本篇主線仍用型別化的響應式表單，因為多數既有後台程式在這條路上。不論用哪一種，原則不變：表單狀態是草稿，領域 `Order` 仍須在邊界 parse。
{% endnote %}

回到 OrderDesk：表單送出後，要嘛得到可 PATCH 的 patch，要嘛得到可標紅的欄位錯誤。下一章處理網址列上的 id。

# 路由、Guard 與 OrderId 品牌

路由參數為什麼永遠是字串、`OrderId` 品牌該在哪一層建構，以及 Angular 的 guard／resolver 如何與 React 篇共用同一份 `parseOrderId`。

## 品牌型別（與 React 篇共用）

```ts order-id.ts
// order-id.ts —— 框架無關：品牌 OrderId（延續上線篇）
import { err, ok, type Result } from './result';

declare const brand: unique symbol;
export type Brand<T, B extends string> = T & { readonly [brand]: B };

export type OrderId = Brand<string, 'OrderId'>;

export function parseOrderId(raw: string): Result<OrderId, string> {
  return /^A\d{4,}$/.test(raw)
    ? ok(raw as OrderId)
    : err(`不是合法的訂單編號：${raw}`);
}
```

執行期仍是字串；編譯期不能把裸 `string` 或 `Sku` 傳進要求 `OrderId` 的函式。唯一該出現 `as OrderId` 的地方就是 `parseOrderId`（或 zod 的 `.brand`）。

若你採用 zod 品牌（上線篇第二種寫法），與 React 篇約好只用一種，不要手寫 `Brand<>` 與 `z.brand` 並存：

```ts order-id.zod.ts
// order-id.zod.ts —— 替代：zod brand（與手寫 Brand 二選一）
import { z } from 'zod';

export const OrderIdSchema = z.string().regex(/^A\d{4,}$/).brand<'OrderId'>();
export type OrderId = z.infer<typeof OrderIdSchema>;
```

## 錯：在元件裡直接拿 param 字串打 API

```ts order-route.wrong.ts
// order-route.wrong.ts —— 錯：paramMap 字串直接當 OrderId
import { Component, inject, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { OrderService } from './order.service';

@Component({
  standalone: true,
  selector: 'app-order-route-wrong',
  template: `<p>載入中</p>`,
})
export class OrderRouteWrongComponent implements OnInit {
  private readonly route = inject(ActivatedRoute);
  private readonly orders = inject(OrderService);

  ngOnInit(): void {
    const id = this.route.snapshot.paramMap.get('id') ?? '';
    // id 是 string；『abc』也會送進 API
    void this.orders.loadById(id);
  }
}
```

問題：

- 非法 id 浪費一次 HTTP，錯誤訊息來自伺服器 404，而不是「編號格式不對」。
- service 若之後改成 `loadById(id: OrderId)`，這裡會編不過——這其實是好事，但你該在更外層就 parse。

## 對：CanActivate 先驗證參數

```ts order-id.guard.ts
// order-id.guard.ts —— 對：Guard 只負責「能不能變成 OrderId」，失敗導向錯誤頁
import { inject } from '@angular/core';
import { Router, type CanActivateFn } from '@angular/router';
import { parseOrderId } from './order-id';

export const orderIdGuard: CanActivateFn = (route) => {
  const router = inject(Router);
  const parsed = parseOrderId(route.paramMap.get('id') ?? '');
  if (!parsed.ok) {
    return router.createUrlTree(['/orders', 'invalid'], {
      queryParams: { reason: parsed.error },
    });
  }
  return true;
};
```

```ts order.resolver.ts
// order.resolver.ts —— Resolver：自己再 parse 一次 OrderId，載入並驗證 Order
import { inject } from '@angular/core';
import { RedirectCommand, Router, type ResolveFn } from '@angular/router';
import { OrderBrandedService } from './order.service.branded';
import { parseOrderId } from './order-id';
import type { Order } from './order-model';

export const orderResolver: ResolveFn<Order | RedirectCommand> = async (route) => {
  const router = inject(Router);
  const orders = inject(OrderBrandedService);

  // parse 是純函式、成本很低；不要靠 guard 把結果「傳」過來
  const parsed = parseOrderId(route.paramMap.get('id') ?? '');
  if (!parsed.ok) return new RedirectCommand(router.parseUrl('/orders/invalid'));

  await orders.loadById(parsed.value);
  const state = orders.loadState();
  return state.status === 'ready'
    ? state.order
    : new RedirectCommand(router.parseUrl('/orders/invalid'));
};
```

```ts orders.routes.ts
// orders.routes.ts —— 路由表：guard → resolver → 元件
import type { Routes } from '@angular/router';
import { orderIdGuard } from './order-id.guard';
import { orderResolver } from './order.resolver';
import { OrderPageComponent } from './order-page.component';

export const ORDER_ROUTES: Routes = [
  {
    path: 'orders/:id',
    canActivate: [orderIdGuard],
    resolve: { order: orderResolver },
    component: OrderPageComponent,
  },
];
```

**解析**

- Guard 的責任是「這個字串能不能變成 `OrderId`」，失敗時不要進頁面。它回傳 `UrlTree` 就是導向，回傳 `true` 是放行。
- Resolver 的責任是「這個 `OrderId` 能不能變成驗證過的 `Order`」。它自己再呼叫一次 `parseOrderId`：Guard 與 Resolver 之間沒有型別化的通道可以傳 `OrderId`，若硬把結果塞進 `route.data` 再用 `as OrderId` 讀出，等於用斷言重建了一個洞。parse 是純函式，多呼叫一次幾乎沒有成本。
- `loadById` 參數改成 `OrderId` 之後，裸字串呼叫會在編譯期被擋（下一節）。

## service 簽名升級成 OrderId

```ts order.service.branded.ts
// order.service.branded.ts —— loadById 只收 OrderId
import { Injectable, inject, signal, computed, type Signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';
import { safeParseOrder } from './order-schema';
import type { Order } from './order-model';
import type { OrderId } from './order-id';
import type { OrderLoadState } from './order.service';

@Injectable({ providedIn: 'root' })
export class OrderBrandedService {
  private readonly http = inject(HttpClient);
  private readonly state = signal<OrderLoadState>({ status: 'idle' });

  readonly loadState: Signal<OrderLoadState> = this.state.asReadonly();
  readonly order: Signal<Order | null> = computed(() => {
    const s = this.state();
    return s.status === 'ready' ? s.order : null;
  });

  async loadById(id: OrderId): Promise<void> {
    this.state.set({ status: 'loading' });
    try {
      // 品牌在編譯期；拼進 URL 時仍是字串
      const raw: unknown = await firstValueFrom(
        this.http.get(`/api/orders/${id}`),
      );
      const parsed = safeParseOrder(raw);
      if (!parsed.success) {
        this.state.set({
          status: 'invalid',
          messages: parsed.error.issues.map(
            (issue) => `${issue.path.join('.')} → ${issue.message}`,
          ),
        });
        return;
      }
      this.state.set({ status: 'ready', order: parsed.data });
    } catch (e) {
      const message = e instanceof Error ? e.message : '網路或伺服器錯誤';
      this.state.set({ status: 'http-error', message });
    }
  }
}
```

```ts order-id-call-sites.ts
// order-id-call-sites.ts —— 編譯期：裸字串進不了 loadById
import { parseOrderId, type OrderId } from './order-id';

declare function loadById(id: OrderId): void;

const bad = 'A1001';
loadById(bad);

const parsed = parseOrderId('A1001');
if (parsed.ok) loadById(parsed.value);
```

對上述「錯呼叫」跑 `tsc` 時，預期看到類似：

```text
order-id-call-sites.ts(6,10): error TS2345: Argument of type 'string' is not assignable to parameter of type 'OrderId'.
```

合法路徑只有 `parseOrderId` 成功之後的 `parsed.value`。

## 與 React 篇共用什麼、不共用什麼

共用（放在不含框架依賴的套件／資料夾）：

- `order-model.ts`、`order-schema.ts`、`order-id.ts`、`result.ts`、`order-edit.schema.ts`
- 純函式：`nextStep`、`paymentLabel`、`submitOrderEdit` 的核心合併邏輯

不共用：

- Angular 的 `inject`、`input`、`CanActivateFn`、`FormGroup`
- React 的 props、hooks、路由器 loader

{% mermaid graph TB %}
SHARED["共用套件<br/>schema / OrderId / Order"] --> ANG["Angular 後台<br/>service / guard / forms"]
SHARED --> REACT["React 前台<br/>fetch / props / loaders"]
ANG --> UI1["模板 @switch"]
REACT --> UI2["JSX switch"]

classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class SHARED good
class ANG,REACT,UI1,UI2 base
{% endmermaid %}

這就是上線篇「邊界即套件」在兩個框架上的落地：驗證邏輯寫一次，UI 各自用慣用語接線。React 側的對應寫法見 {% post_link typescript-7-react-idioms React 慣用語 %}。

## 路由參數綁到 input()

啟用 `withComponentInputBinding()` 之後，路由參數與 resolver 的資料可以直接綁到元件的 `input()`，不必再注入 `ActivatedRoute`。型別上要注意：路由給的永遠是字串，而 resolver 回傳的資料型別完全由你自己對齊。

```ts order-page.inputs.ts
// order-page.inputs.ts —— 路由資料綁到 input：型別要自己對齊
import { Component, computed, input } from '@angular/core';
import { parseOrderId } from './order-id';
import type { Order } from './order-model';

@Component({ standalone: true, selector: 'app-order-page-inputs', template: '' })
export class OrderPageInputsComponent {
  // resolve: { order: orderResolver } 的結果；名稱必須與 resolve 的鍵一致
  readonly order = input.required<Order>();

  // 路徑參數 :id 的原始字串
  readonly id = input.required<string>();

  readonly idState = computed(() => parseOrderId(this.id()));
}
```

- `input.required<Order>()` 的 `Order` 只是你對 resolver 回傳值的宣告，路由器不會替你檢查兩邊是否一致。名稱寫錯、型別對不上，會在執行期變成 `undefined` 或錯誤，而不是編譯錯誤。
- 因此上一節的原則照舊：resolver 的回傳型別要標明（`ResolveFn<Order | RedirectCommand>`），並且只在 resolver 內把資料變成 `Order`。
- 路徑參數的 `id` 永遠是 `string`，不要把它直接當 `OrderId`；用 `computed` 包 `parseOrderId`，讓失敗成為可顯示的狀態。

## 易混點：snapshot 對 observable 參數

- `route.snapshot.paramMap`：適合 Guard／Resolver 這種「進入當下決定一次」的路徑。
- 同一元件實例複用、只改 `:id` 時，要訂閱 `paramMap` 或使用 `toSignal(route.paramMap)`，並在 id 變更時重新 `parseOrderId` + `loadById`。
- 不要把第一次 snapshot 的字串存成欄位就以為後續導航都安全。

條件 → 選擇：

- 格式錯誤應擋在路由外 → Guard + `parseOrderId`。
- 需要 SSR／預取資料 → Resolver 回傳 `Order` 或 `RedirectCommand`。
- 頁內切換 id 頻繁 → 元件訂閱參數，复用同一套 parse／load。
- 不要期待：後端 404 能取代品牌型別；404 太晚，而且訊息顆粒度不同。

{% note danger %}
**品牌不會過網路線**
`OrderId` 序列化進 URL 再讀回，又是裸字串。每一次從 `paramMap`、`queryParam`、`localStorage` 取出來，都要重新 `parseOrderId`。這與上線篇「品牌跨不過網路與資料庫」是同一句話。
{% endnote %}

回到 OrderDesk：非法 id 進不了頁、非法 JSON 進不了 Signal、非法表單進不了 PATCH。型別與驗證各自守自己的門。

# 專有名詞中英對照

前面各章出現的英文術語，中文怎麼說。

## 為什麼後台 Order 進 Angular 還會痛

- 型別擦除（type erasure）
- 嚴格模板檢查（strictTemplates）
- 語言服務（language service）
- 原生編譯器（native compiler）
- 斷言（type assertion）

## Service 邊界

- 依賴注入（dependency injection, DI）
- 可注入服務（injectable service）
- 訊號（signal）
- 計算訊號（computed signal）
- 可觀察物件（Observable）
- 執行期驗證（runtime validation）
- 安全解析（safeParse）

## DI 與元件輸入

- 輸入訊號（input signal）
- 輸出（output）
- 雙向模型（model）
- 獨立元件（standalone component）
- 必填輸入（required input）
- 注入權杖（InjectionToken）
- 輸入轉換（input transform）
- 訊號轉換橋（toSignal）

## Template narrowing

- 控制流程語法（control flow syntax）：`@if`／`@for`／`@switch`
- 結構指令（structural directive）：`*ngIf`／`*ngFor`
- 縮小（narrowing）
- 判別聯合（discriminated union）
- 可辨識欄位（discriminant）：例如 `kind`
- 區域變數宣告（@let）
- 型別守衛（type guard／template guard）
- 窮盡檢查（exhaustiveness checking）：`@default never;`

## Forms

- 響應式表單（reactive forms）
- 嚴格型別表單（typed forms）
- 表單群組（FormGroup）
- 表單控制（FormControl）
- 表單陣列（FormArray）
- 非空控制（nonNullable control）
- 逐欄錯誤（field-level errors）
- 整單錯誤（form-level errors）

## 路由、Guard 與 OrderId

- 品牌型別（branded type）
- 路由守衛（route guard）
- 路由解析器（resolver）
- 資源（resource）：`httpResource`
- 啟用守衛（CanActivate）
- 路由參數（route params）
- 並排安裝（side-by-side installation）：CLI 用 TypeScript 7、編輯器／嵌入式工具保留 6.x
