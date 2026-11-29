---
title: 'TypeScript 7.0.2 型別系統進階：Generics、keyof、Conditional Types 與 satisfies'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
date: 2026-12-23 12:00:00
updated: 2026-11-29 12:15:00
---

![](assets/images/banner/typescript.png)

TypeScript 7 系列的第二篇：接著基礎篇的 OrderDesk 訂單模型，處理「同一個形狀只差一個型別」的重複，把泛型、`keyof`、條件型別與 `infer`、mapped 與 template literal、`satisfies` 與 `as const` 各自放到真正需要它的地方。閱讀順序：為什麼需要型別參數 → 泛型函式與泛型型別 → `keyof` 與查找型別 → 條件型別與 `infer` → mapped 與 template literal → `satisfies` 與 `as const` → 型別運算的停損線 → 名詞。

<!-- more -->

本系列共五篇：{% post_link typescript-7-foundations 基礎篇 %} 講基本型別、聯合與縮小、物件與函式型別；本篇講泛型與型別運算；{% post_link typescript-7-projects 專案組織 %} 講多專案與模組；{% post_link typescript-7-production 上線與驗證 %} 講資料邊界與建置；{% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %} 是設定查表。

本篇鎖定 TypeScript 7.0.2（2026-11 的 `latest`）。本篇每個範例我都用 7.0.2 編譯，並用 5.9.3 對照：哪一行有錯、哪一行沒錯，兩個版本完全相同；少數錯誤訊息的措辭與錯誤編號不同（例如同一個位置 7.0.2 報 TS2741 而 5.9.3 報 TS2345，以及聯合型別成員的排列順序），文中貼的訊息一律是 7.0.2 的。型別運算寫出來的型別，我另外用一份型別斷言檔逐條驗證過，註解裡寫的型別都是驗證後抄的，不是憑印象。

{% note info %}
**範例的跑法**
每個有檔名的程式碼區塊都能存成同名檔案，放在同一個資料夾。型別檢查用 `tsc --noEmit`，設定同基礎篇的 `tsconfig.json`（`strict`、`moduleDetection: "force"`）。想直接執行，Node.js 24 的 `node 檔名.ts` 只刪型別不檢查；本篇的範例只用可擦除的語法，需要看執行結果的我都附了 `node` 指令與輸出。範例之間用 `import type` 互相引用，編譯後整行消失，所以不會牽動執行。
{% endnote %}

本篇所有範例共用兩個檔案：資料模型 `domain.ts`，與第一章定稿的 `api-types.ts`。先看前者，它是基礎篇最後那份 `orderdesk.ts` 的模型，多了 `Coupon` 與兩個選填欄位：

```ts domain.ts
// domain.ts —— OrderDesk 的資料模型（接續基礎篇的 Order、OrderItem、PaymentStatus）
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface PendingPayment {
  kind: 'pending';
}
export interface PaidPayment {
  kind: 'paid';
  paidAt: string;
}
export interface FailedPayment {
  kind: 'failed';
  reason: string;
}
export type PaymentStatus = PendingPayment | PaidPayment | FailedPayment;

export interface OrderItem {
  readonly sku: string;
  name: string;
  price: number;
  qty: number;
}

export interface Coupon {
  code: string;
  percentOff: number;
}

export interface Order {
  readonly id: string;
  status: OrderStatus;
  payment: PaymentStatus;
  discount: number;
  items: readonly OrderItem[];
  coupon?: Coupon;
  note?: string;
}
```

之後的範例看到 `import type { Order } from './domain'`，指的就是這份。

# 為什麼 OrderDesk 需要型別參數

後台的 API 回應型別為什麼會越抄越多、抄錯了錯誤出在哪裡，以及型別參數（type parameter）把哪一部分的重複收成一份。

## 重複的回應型別

OrderDesk 後台前端要呼叫幾支 API：查單筆訂單、查訂單列表、套用優惠券、查優惠券列表。每支的回應都是同一種外型：成功時有 `data`，失敗時有 `error`，用 `ok` 當判別欄位（基礎篇的判別聯合）。列表型的回應再多 `items`、`total`、`page` 三個欄位，給共用的分頁元件用。

最直接的寫法，是每多一種資料就複製一份型別：

```ts api-duplication.ts
// api-duplication.ts —— 每多一種資料就複製一份回應型別
import type { Coupon, Order } from './domain';

interface ApiError {
  code: string;
  message: string;
}

type OrderResult = { ok: true; data: Order } | { ok: false; error: ApiError };
type CouponResult = { ok: true; data: Coupon } | { ok: false; error: ApiError };

type OrderListResult =
  | { ok: true; data: { items: Order[]; total: number; page: number } }
  | { ok: false; error: ApiError };

// 手抄時 page 寫成了 pages
type CouponListResult =
  | { ok: true; data: { items: Coupon[]; total: number; pages: number } }
  | { ok: false; error: ApiError };

function renderPager(data: { total: number; page: number }): string {
  return `第 ${data.page} 頁，共 ${data.total} 筆`;
}

declare const orders: OrderListResult;
declare const coupons: CouponListResult;

if (orders.ok) renderPager(orders.data);
if (coupons.ok) renderPager(coupons.data);
```

```bash terminal
tsc --noEmit
```

```text
api-duplication.ts(29,29): error TS2741: Property 'page' is missing in type '{ items: Coupon[]; total: number; pages: number; }' but required in type '{ total: number; page: number; }'.
```

**解析**

- 錯誤出在 `renderPager(coupons.data)` 這一行，不是出在寫錯的那一行。`CouponListResult` 的 `pages` 才是手誤，但它自己的宣告沒有任何問題：四個型別彼此獨立，編譯器沒有任何依據判斷 `pages` 該不該跟 `page` 一樣。
- 它被發現，只是因為你剛好把它餵進一個要求 `page` 的函式。如果沒有這個共用分頁元件，這個手誤會一路沉默到畫面顯示「第 undefined 頁」。
- 四個型別裡，`{ ok: false; error: ApiError }` 重複了四次，列表的 `items`、`total`、`page` 重複了兩次。想把錯誤形狀改成多一個 `requestId`，要改四處，漏改一處不會有任何錯誤。
- 現在才四個。OrderDesk 之後還有商品、會員、退款，每個再各自抄一次，每多一種資料就多抄一份，維護成本跟著線性往上加。

## 以 any 代替型別參數的代價

重複太煩，常見的第一個反應是把資料欄位標成 `any`：「反正都是 `ok` 與 `data`，data 先不管」。

```ts api-any.ts
// api-any.ts —— 用 any 省事的代價
import type { Order } from './domain';

interface ApiError {
  code: string;
  message: string;
}

type LooseResult = { ok: true; data: any } | { ok: false; error: ApiError };
type OrderResult = { ok: true; data: Order } | { ok: false; error: ApiError };

declare function fetchOrderLoose(id: string): Promise<LooseResult>;
declare function fetchOrder(id: string): Promise<OrderResult>;

async function noteLengthLoose(id: string): Promise<number> {
  const result = await fetchOrderLoose(id);
  if (!result.ok) return 0;
  return result.data.noet.length;
}

async function noteLength(id: string): Promise<number> {
  const result = await fetchOrder(id);
  if (!result.ok) return 0;
  return result.data.noet.length;
}
```

```text
api-any.ts(24,22): error TS2339: Property 'noet' does not exist on type 'Order'.
```

**解析**

- 只有第 24 行被擋：`noet` 不存在於 `Order`，編譯器還能告訴你。第 18 行用的是 `data: any`，同樣是拼錯的 `noet`，同樣沒有任何錯誤。
- `any` 的影響會往下游傳染：`result.data.noet.length` 整串都變成 `any`，不論後面接多少層，編譯器都不再替你檢查（{% post_link typescript-7-foundations 基礎篇 %}講過的 `any` 機制）。
- 所以真正要的，不是「少寫型別」，而是「資料型別當成參數傳進去」：外型寫一次，`data` 的型別由呼叫端決定，而且仍然被檢查。

## 型別參數與泛型型別別名

你已經熟悉值的參數：`calcSubtotal(order)` 的 `order` 是個洞，呼叫時才填。型別參數是同一個概念，只是填的是型別：`ApiResult<T>` 的 `T` 是個洞，用的時候寫 `ApiResult<Order>`，把 `Order` 填進去。

**觀念**

- 型別別名（`type`）與 `interface` 都能宣告型別參數，寫在名稱後面的角括號裡。
- 用的時候必須把型別填進去，填的稱為型別引數（type argument）。
- 每次填不同的型別，就得到一個不同的具體型別；這叫實例化（instantiation）。

OrderDesk 的共用回應型別就一份，存成 `api-types.ts`。後面的範例都從這裡 `import type`：

```ts api-types.ts
// api-types.ts —— 所有 API 共用的回應型別
export interface ApiError {
  code: string;
  message: string;
}

export type ApiResult<T> = { ok: true; data: T } | { ok: false; error: ApiError };

export interface Page<T> {
  items: readonly T[];
  total: number;
  page: number;
}
```

用法與兩種常見的錯：

```ts api-generic-use.ts
// api-generic-use.ts —— 型別參數怎麼用、怎麼錯
import type { Coupon, Order } from './domain';
import type { ApiResult, Page } from './api-types';

type OrderResult = ApiResult<Order>;
type CouponListResult = ApiResult<Page<Coupon>>;

function renderPager(data: { total: number; page: number }): string {
  return `第 ${data.page} 頁，共 ${data.total} 筆`;
}

declare const orders: ApiResult<Page<Order>>;
declare const coupons: CouponListResult;
if (orders.ok) renderPager(orders.data);
if (coupons.ok) renderPager(coupons.data);

// 少給型別參數
declare const noArg: ApiResult;

// 給錯型別參數：data 放的是 Coupon，宣告卻說是 Order
declare const coupon: Coupon;
const wrong: OrderResult = { ok: true, data: coupon };
```

```text
api-generic-use.ts(18,22): error TS2314: Generic type 'ApiResult' requires 1 type argument(s).
api-generic-use.ts(22,40): error TS2739: Type 'Coupon' is missing the following properties from type 'Order': id, status, payment, discount, items
```

**解析**

- `ApiResult<Page<Coupon>>` 與 `ApiResult<Page<Order>>` 共用同一份外型；第 14 行與第 15 行都能傳給 `renderPager`，因為 `Page<T>` 的 `page` 與 `total` 只定義了一次，不可能再有一份寫成 `pages`。
- 少給型別參數（第 18 行）會直接報錯，不會偷偷變成 `any`。這是 `type` 宣告型別參數與 `any` 最大的差別：洞一定要填。
- 填錯型別（第 22 行）也被擋：宣告說 `data` 是 `Order`，放進去的卻是 `Coupon`，訊息會列出缺少哪些欄位。
- 第 6 行的 `CouponListResult` 這樣的別名，仍然可以保留；它不是複製一份新的外型，只是替某個實例化取名字。

{% mermaid graph TB %}
G["ApiResult 型別參數 T：外型只寫一次"]
G --> A["T 填 Order<br/>單筆訂單"]
G --> B["T 填 Coupon<br/>套用優惠券"]
G --> C["T 填 Page 套 Order<br/>訂單列表"]
G --> D["T 填 Page 套 Coupon<br/>優惠券列表"]
P["Page 型別參數 T：items、total、page 只寫一次"]
P --> C
P --> D

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132

class G,P hit
class A,B,C,D base
{% endmermaid %}

**易混點：型別參數只存在編譯期**

型別參數跟值的參數長得像，但它在編譯後完全消失（基礎篇的型別擦除）。結果是：不能把 `T` 當成值來用。

```ts type-param-erased.ts
// type-param-erased.ts —— 型別參數只在編譯期存在
import type { Order } from './domain';

// T 編譯後就消失了，執行期沒有東西可以 new
function createEmpty<T>(): T {
  return new T();
}

// 也沒辦法用 T 去做執行期判斷
function isOfType<T>(value: unknown): value is T {
  return value instanceof T;
}

// 要在執行期判斷，得把「驗證函式」當成值傳進來
function pickValid<T>(values: readonly unknown[], isValid: (value: unknown) => value is T): T[] {
  return values.filter(isValid);
}

const isOrder = (value: unknown): value is Order =>
  typeof value === 'object' && value !== null && 'id' in value && 'items' in value;

console.log(pickValid([{ id: 'A1', items: [] }, 42, null], isOrder).length);
```

```text
type-param-erased.ts(6,14): error TS2693: 'T' only refers to a type, but is being used as a value here.
type-param-erased.ts(11,27): error TS2693: 'T' only refers to a type, but is being used as a value here.
```

```bash terminal
node type-param-erased.ts
```

```text
1
```

**解析**

- 第 6 行與第 11 行都是同一個錯：`T` 只是型別，沒有值可以 `new`、也沒有建構函式可以 `instanceof`。
- 要在執行期判斷資料是不是某個型別，得把「判斷的函式」當成值傳進來（第 15 行的 `isValid`）。`pickValid` 的 `T` 從 `isValid` 的型別守衛推斷出來，執行期靠的是你傳進去的那個函式。
- 範例裡的 `isOrder` 只檢查兩個欄位名稱，是最小版，不能證明它真的是 `Order`。完整的資料驗證放在 {% post_link typescript-7-production 上線與驗證 %}；本篇第二章會再碰到一次這個界線。

**怎麼選：什麼時候該抽型別參數**

- 同一個外型出現在兩處以上，而且差別只在其中一個型別：抽。API 回應、分頁、事件資料都是。
- 只有一處在用：不要抽。先寫成具體型別，等第二處出現再參數化，這時你才知道哪一部分真的是參數。
- 兩個「看起來像」的型別，其實會各自演化（例如訂單列表與優惠券列表，之後可能一個要游標分頁、一個不用）：先不要硬湊成同一個泛型，留成兩個具體型別比事後拆更便宜。
- 型別參數的名稱：只有一個、意義明顯時寫 `T`；兩個以上時用有意義的名字（`TData`、`TError`），或像第二章的 `K` 專門代表「鍵」。

# 泛型函式與泛型型別

型別參數放進函式與型別之後，編譯器從哪裡決定它是什麼、約束與預設值各解決什麼問題，以及什麼時候該手動標型別、什麼時候標了反而更糟。

## 泛型函式與型別推斷

函式也能宣告型別參數，寫在函式名稱後面。呼叫時你通常不必填：編譯器從引數推斷。

**觀念**

- `function first<T>(items: readonly T[]): T | undefined` 的意思：「給我一個任意型別的唯讀陣列，我還你同一個型別的元素或 `undefined`」。
- 引數是 `readonly OrderItem[]`，編譯器反推出 `T` 是 `OrderItem`，回傳型別就跟著變成 `OrderItem | undefined`。
- 你也可以手動填：`first<string>(...)`。填了就以你填的為準，引數對不上就報錯。

```ts generic-fn.ts
// generic-fn.ts —— 泛型函式：型別參數、約束與推斷
import type { Coupon, Order } from './domain';
import type { ApiError, ApiResult } from './api-types';

function ok<T>(data: T): ApiResult<T> {
  return { ok: true, data };
}

function fail(error: ApiError): ApiResult<never> {
  return { ok: false, error };
}

function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}

declare const order: Order;
declare const coupon: Coupon;

const firstItem = first(order.items); // OrderItem | undefined
const firstSku = firstItem?.sku; // string | undefined
const result = ok(order); // ApiResult<Order>
const failed: ApiResult<Order> = fail({ code: 'NOT_FOUND', message: '查無訂單' });

// 手動指定型別參數，跟實際傳入的值不一致
const mismatch = first<string>(order.items);
const wrongData = ok<Order>(coupon);

console.log(firstSku, result, failed, mismatch, wrongData);
```

```bash terminal
tsc --noEmit
```

```text
generic-fn.ts(26,32): error TS2345: Argument of type 'readonly OrderItem[]' is not assignable to parameter of type 'readonly string[]'.
  Type 'OrderItem' is not assignable to type 'string'.
generic-fn.ts(27,29): error TS2739: Type 'Coupon' is missing the following properties from type 'Order': id, status, payment, discount, items
```

**解析**

- 第 20 到 22 行都沒有寫任何型別參數，`firstItem` 是 `OrderItem | undefined`、`firstSku` 是 `string | undefined`、`result` 是 `ApiResult<Order>`：全部由引數推斷。
- 第 23 行的 `fail` 回傳 `ApiResult<never>`。`never` 沒有值，所以 `{ ok: true; data: never }` 這個分支永遠造不出來，剩下的只有失敗分支；而它能指派給 `ApiResult<Order>`，因為「不可能存在的 `data`」放到任何型別都相容（基礎篇的 `never`）。這是讓失敗結果能出現在任何成功型別位置的標準寫法。
- 第 26 行手動填了 `string`，引數卻是 `OrderItem` 的陣列，錯誤直接指在引數上。
- 第 27 行手動填 `Order`，傳進去的卻是 `Coupon`，訊息列出缺少的欄位。手動填型別參數的好處就在這裡：它變成一道檢查，你寫的和傳的對不上就擋。

型別參數的來源有一個固定的順序：

{% mermaid graph TB %}
Q1["呼叫端有寫型別引數嗎？"]
Q1 -->|"有"| R1["用你寫的，引數對不上就報錯"]
Q1 -->|"沒有"| Q2["引數或回傳位置有推斷來源嗎？"]
Q2 -->|"有"| R2["從來源推斷"]
Q2 -->|"沒有"| Q3["型別參數宣告了預設值嗎？"]
Q3 -->|"有"| R3["用預設值"]
Q3 -->|"沒有"| R4["退回約束；沒有約束就是 unknown"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef warn fill:#fff3cd,stroke:#997404,color:#664d03
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class R1,R2,R3 hit
class R4 warn
class Q1,Q2,Q3 base
{% endmermaid %}

後面三節依序看這張圖的後半：約束、預設值、沒有推斷來源時發生什麼事。

## 型別參數約束

型別參數預設可以是任何型別，所以函式裡面你不能對它做任何假設。要讀 `id`，就得告訴編譯器「`T` 至少要有 `id`」，用 `extends` 寫出來，稱為約束（constraint）。

三種寫法放在一起看：

```ts generic-constraint.ts
// generic-constraint.ts —— 約束：extends 與「型別資訊掉了」
import type { Coupon, Order } from './domain';

interface HasId {
  readonly id: string;
}

declare const orders: readonly Order[];
declare const coupons: readonly Coupon[];

// 錯：沒有約束，編譯器不知道 T 有 id
function findByIdBare<T>(items: readonly T[], id: string): T | undefined {
  return items.find((item) => item.id === id);
}

// 勉強：參數寫成 HasId，能用，但回傳也變成 HasId，Order 的欄位全掉了
function findByIdLoose(items: readonly HasId[], id: string): HasId | undefined {
  return items.find((item) => item.id === id);
}

// 對：T 受 HasId 約束，回傳仍是呼叫端傳進來的 T
function findById<T extends HasId>(items: readonly T[], id: string): T | undefined {
  return items.find((item) => item.id === id);
}

const loose = findByIdLoose(orders, 'A1001');
console.log(loose?.status);

const exact = findById(orders, 'A1001');
console.log(exact?.status);

// 約束擋下沒有 id 的資料
findById(coupons, 'WELCOME10');
```

```text
generic-constraint.ts(13,36): error TS2339: Property 'id' does not exist on type 'T'.
generic-constraint.ts(27,20): error TS2339: Property 'status' does not exist on type 'HasId'.
generic-constraint.ts(33,10): error TS2345: Argument of type 'readonly Coupon[]' is not assignable to parameter of type 'readonly HasId[]'.
  Property 'id' is missing in type 'Coupon' but required in type 'HasId'.
```

**解析**

- 錯（第 13 行）：沒有約束，`T` 什麼都可能是，讀 `item.id` 被擋。
- 勉強（第 26、27 行）：參數寫成 `HasId`，函式本身沒問題，但回傳型別也是 `HasId`，`Order` 的 `status`、`items` 全部看不到，第 27 行被擋。呼叫端傳進去的是 `Order`，拿回來的卻是「只剩 id 的東西」。
- 對（第 29、30 行）：`T extends HasId` 只要求 `T` 至少有 `id`，但 `T` 本身仍是呼叫端傳的 `Order`，回傳也是 `Order | undefined`，第 30 行讀 `status` 沒問題。
- 約束同時是檢查：第 33 行傳 `Coupon` 的陣列，`Coupon` 沒有 `id`，被擋在呼叫的位置。

用一句話記：參數想「接受很多種」，回傳想「還原成原來那一種」，就是該用型別參數加約束的時候；只想「接受很多種」而不需要還原，直接寫成約束的型別（`HasId`）就夠了，不需要泛型。

{% note info %}
**約束只決定「最少要有什麼」，不是「就是什麼」**
`T extends HasId` 並不會把 `T` 變成 `HasId`。函式內部只能用到 `HasId` 保證的欄位（這裡只有 `id`）；呼叫端拿到的才是完整的 `T`。如果函式內部想用別的欄位，就要把約束寫進去，例如 `T extends HasId & { status: OrderStatus }`。
{% endnote %}

## 預設型別參數

型別參數可以有預設值，寫法跟函式參數的預設值一樣用 `=`。OrderDesk 的例子：多數 API 失敗時回 `ApiError`，只有表單提交類的 API 會多帶每個欄位的錯誤訊息：

```ts generic-defaults.ts
// generic-defaults.ts —— 預設型別參數
import type { Order, Coupon } from './domain';
import type { ApiError, Page } from './api-types';

interface ValidationError extends ApiError {
  fieldErrors: Record<string, string>;
}

// E 有預設值：多數 API 用 ApiError，少數表單 API 才指定
type Result<T = unknown, E = ApiError> = { ok: true; data: T } | { ok: false; error: E };

declare const raw: Result;
declare const orderResult: Result<Order>;
declare const formResult: Result<Order, ValidationError>;

if (raw.ok) console.log(raw.data.id);
if (orderResult.ok) console.log(orderResult.data.id);
if (!formResult.ok) console.log(formResult.error.fieldErrors);

// 有預設值的型別參數，後面不能再接必填的
type Bad<A = string, B> = [A, B];

// 函式的預設：只在「沒有任何推斷來源」時才用
function emptyPage<T = Order>(): Page<T> {
  return { items: [], total: 0, page: 1 };
}

function wrap<T = string>(value?: T): { value: T | undefined } {
  return { value };
}

const p1 = emptyPage(); // Page<Order>
const p2 = emptyPage<Coupon>(); // Page<Coupon>
const w1 = wrap(); // { value: string | undefined }
const w2 = wrap(42); // { value: number | undefined }

console.log(p1, p2, w1, w2);
```

```text
generic-defaults.ts(16,25): error TS18046: 'raw.data' is of type 'unknown'.
generic-defaults.ts(21,22): error TS2706: Required type parameters may not follow optional type parameters.
```

**解析**

- `Result` 沒填任何型別引數時，`T` 是 `unknown`，所以第 16 行 `raw.data.id` 被擋：`unknown` 要先縮小才能用（基礎篇的 `unknown`）。這就是預設值選 `unknown` 而不是 `any` 的理由。
- `Result<Order>` 只填第一個，`E` 用預設的 `ApiError`；`Result<Order, ValidationError>` 兩個都填。第 18 行讀 `formResult.error.fieldErrors` 沒問題。
- 有預設值的型別參數後面不能再接沒有預設值的（第 21 行）。排列順序是：必填的在前，有預設的在後。
- 函式的預設值只在「沒有任何推斷來源」時才生效。`emptyPage()` 沒有引數可推斷，用預設的 `Order`，得到 `Page<Order>`；`wrap(42)` 有引數可推斷，推斷出 `number`，預設的 `string` 根本沒被看。
- 前面圖裡的順序也可以由這個例子看到：`wrap()`（沒有來源）得到 `string`，`wrap(42)`（有來源）得到 `number`。

## 推斷來源與 NoInfer

型別參數有個值得注意的位置分類：出現在「參數」的是推斷來源，編譯器能從你傳進去的值反推；只出現在「回傳」的，編譯器沒有任何東西可以看。

**T 只出現在回傳位置：型別斷言換個寫法**

`JSON.parse` 回傳 `any`，包一層泛型函式似乎很自然：

```ts inference-site.ts
// inference-site.ts —— 推斷來源：T 只出現在回傳位置，就是型別斷言
import type { Order } from './domain';

// T 只出現在回傳型別：編譯器沒有任何資料可以推斷或檢查
function parseJson<T>(raw: string): T {
  return JSON.parse(raw);
}

const order = parseJson<Order>('{"id":42}');
console.log(order.items.length);
```

```bash terminal
tsc --noEmit
node inference-site.ts
```

`tsc` 沒有輸出：第 9 行通過檢查。

```text
TypeError: Cannot read properties of undefined (reading 'length')
```

**解析**

- 第 5 行的 `T` 只出現在回傳型別。函式說「我回傳 `T`」，可是它沒有任何依據確認這件事，實作回傳的是 `any`，`any` 能指派給任何型別，所以編譯通過。
- 第 9 行的 `<Order>` 沒有檢查資料，它只是你「宣稱」資料是 `Order`。這跟寫 `JSON.parse(raw) as Order` 沒有差別，只是看起來比較像「型別安全」。
- 執行時 `items` 不存在，錯誤躲到使用的那一行才炸出來。基礎篇說過：型別宣告在編譯後消失，擋不住外面進來的資料。
- 判斷標準：看到 `<T>` 只出現在回傳型別的函式，就要意識到這是「斷言」。如果內部沒有任何執行期驗證，不要把它命名成像 `parse` 或 `fetch` 這類暗示「已經確認過」的名字。更穩的做法是回傳 `unknown`，讓呼叫端用驗證函式縮小，做法在 {% post_link typescript-7-production 上線與驗證 %}。

**多個來源互相撐大：NoInfer**

另一個常見的狀況是兩個參數同時是推斷來源。篩選元件的選項與預設值：

```ts inference-noinfer.ts
// inference-noinfer.ts —— 預設篩選值：多個來源一起推斷 T
import type { OrderStatus } from './domain';

// 錯：options 與 initial 都是推斷來源，T 被撐大成兩者的聯合
function createFilter<T extends string>(options: readonly T[], initial: T) {
  return { options, selected: initial };
}

const f1 = createFilter(['placed', 'shipped'], 'cancelled');

// 對：NoInfer 讓 initial 只負責檢查，不參與推斷
function createFilterSafe<T extends string>(options: readonly T[], initial: NoInfer<T>) {
  return { options, selected: initial };
}

const f2 = createFilterSafe(['placed', 'shipped'], 'cancelled');
const f3 = createFilterSafe(['placed', 'shipped'] as OrderStatus[], 'cancelled');
console.log(f1, f2, f3);
```

```text
inference-noinfer.ts(16,52): error TS2345: Argument of type '"cancelled"' is not assignable to parameter of type '"placed" | "shipped"'.
```

**解析**

- 第 9 行沒有任何錯誤：`options` 說 `T` 是 `'placed' | 'shipped'`，`initial` 說 `T` 是 `'cancelled'`，編譯器把兩邊聯合起來，`T` 就成了 `'placed' | 'shipped' | 'cancelled'`，預設值 `cancelled` 變成「選項裡本來就有」。可是 `options` 裡其實沒有它。
- `NoInfer<T>`（TypeScript 5.4 起內建）告訴編譯器：這個位置只負責檢查，不要拿來推斷。第 16 行 `T` 只從 `options` 推斷成 `'placed' | 'shipped'`，`'cancelled'` 不在其中，被擋下。
- 第 17 行是另一種做法：你明確把 `options` 標成 `OrderStatus[]`，`T` 就是 `OrderStatus`，`'cancelled'` 合法。哪種是對的，看你的意圖：「預設值必須是這份選項裡的一個」用 `NoInfer`；「選項本來就是所有狀態」用明確型別。

**沒有推斷來源：工廠函式的 T**

最後一種是有些位置本來就沒有資料可以推斷。記憶體版的資料倉庫（repository）是個好例子，它也順便示範泛型 `interface`：

```ts repository.ts
// repository.ts —— 泛型介面與工廠：有些位置一定要手動指定 T
import type { Coupon, Order } from './domain';

interface HasId {
  readonly id: string;
}

interface Repository<T extends HasId> {
  get(id: string): T | undefined;
  list(): readonly T[];
  save(item: T): void;
}

function createMemoryRepository<T extends HasId>(seed: readonly T[] = []): Repository<T> {
  const map = new Map<string, T>(seed.map((item) => [item.id, item]));
  return {
    get: (id) => map.get(id),
    list: () => [...map.values()],
    save: (item) => void map.set(item.id, item),
  };
}

const a1001: Order = {
  id: 'A1001',
  status: 'placed',
  payment: { kind: 'paid', paidAt: '2026-11-29' },
  discount: 100,
  items: [{ sku: 'KB-87', name: '機械鍵盤', price: 2990, qty: 1 }],
};

// 有 seed：T 從資料推斷
const seeded = createMemoryRepository([a1001]);
console.log(seeded.get('A1001')?.status);

// 沒有 seed：沒有推斷來源，T 退回約束 HasId，之後存 Order 反而被限制
const guessed = createMemoryRepository();
console.log(guessed.list()[0]?.status);

// 該手動指定的位置：沒有資料可推斷，而你知道要放什麼
const orderRepo = createMemoryRepository<Order>();
orderRepo.save(a1001);
console.log(orderRepo.list().map((o) => `${o.id}:${o.status}`));

// 約束擋下沒有 id 的型別
const couponRepo = createMemoryRepository<Coupon>();
console.log(couponRepo.list().length);
```

```text
repository.ts(37,32): error TS2339: Property 'status' does not exist on type 'HasId'.
repository.ts(45,43): error TS2741: Property 'id' is missing in type 'Coupon' but required in type 'HasId'.
```

```bash terminal
node repository.ts
```

```text
placed
undefined
[ 'A1001:placed' ]
0
```

**解析**

- `Repository<T extends HasId>` 是泛型 `interface`：宣告、約束寫法跟泛型函式一致。
- 第 32 行有 seed：`T` 從 `[a1001]` 推斷成 `Order`，後面讀 `.status` 沒問題。
- 第 36 行沒有 seed、也沒有手動填：沒有任何來源，`T` 退回約束 `HasId`，第 37 行讀 `.status` 被擋。這就是前面圖裡「退回約束」那條路。
- 第 40 行手動填 `Order`：這是「該手動填」的位置。沒有資料可推斷，只有你知道要放什麼，不填就得到一個只認識 `id` 的倉庫。
- 第 45 行手動填 `Coupon`：約束仍然發揮作用，`Coupon` 沒有 `id`，被擋下。
- 這幾行的執行結果跟型別錯誤無關：錯誤的 `status` 讀取在執行期只是 `undefined`，仍然印出來。

## 手動標註與過度標註

學完手動指定型別參數之後，很容易變成每個地方都標。標得多不等於更安全，這一節看標的位置對不對。

```ts annotation.ts
// annotation.ts —— 過度標註 vs 該標的位置
import type { Order } from './domain';
import type { ApiResult } from './api-types';

function ok<T>(data: T): ApiResult<T> {
  return { ok: true, data };
}

declare const order: Order;

// 噪音：型別參數、變數註記、callback 註記，三處都在重複推斷已經知道的事
const noisy: ApiResult<Order> = ok<Order>(order);
const names: Array<string> = order.items.map<string>((item: { name: string }): string => item.name);

// 對：交給推斷
const quiet = ok(order);
const quietNames = order.items.map((item) => item.name);

// 錯：標得比推斷更寬，ok 分支拿到的 data 失去 Order 的資訊
const widened: ApiResult<Order | string> = ok(order);
if (widened.ok) console.log(widened.data.items);

// 沒標：物件字面量推斷成 string，傳不進要求 OrderStatus 的地方
const draftOrder = {
  id: 'A2001',
  status: 'draft',
  payment: { kind: 'pending' },
  discount: 0,
  items: [],
};
function save(result: ApiResult<Order>): void {
  console.log(result.ok);
}
save(ok(draftOrder));

// 對：在邊界標目標型別，字面量由 ApiResult<Order> 的回傳位置反推
const draftResult: ApiResult<Order> = ok({
  id: 'A2002',
  status: 'draft',
  payment: { kind: 'pending' },
  discount: 0,
  items: [],
});
save(draftResult);

console.log(noisy, names, quiet, quietNames);
```

```text
annotation.ts(21,42): error TS2339: Property 'items' does not exist on type 'string | Order'.
  Property 'items' does not exist on type 'string'.
annotation.ts(34,6): error TS2345: Argument of type 'ApiResult<{ id: string; status: string; payment: { kind: string; }; discount: number; items: never[]; }>' is not assignable to parameter of type 'ApiResult<Order>'.
  Type '{ ok: true; data: { id: string; status: string; payment: { kind: string; }; discount: number; items: never[]; }; }' is not assignable to type 'ApiResult<Order>'.
    Type '{ ok: true; data: { id: string; status: string; payment: { kind: string; }; discount: number; items: never[]; }; }' is not assignable to type '{ ok: true; data: Order; }'.
      The types of 'data.status' are incompatible between these types.
        Type 'string' is not assignable to type 'OrderStatus'.
```

**解析**

- 噪音（第 12、13 行）：`ok<Order>(order)` 的 `<Order>`、變數的 `ApiResult<Order>` 註記、`map<string>`、callback 參數與回傳的註記，同一件事講了三次。編譯器本來就知道，你多寫的每一處都是日後改型別時要多改的地方，而且不帶來任何檢查。
- 對（第 16、17 行）：交給推斷，型別就是 `ApiResult<Order>` 與 `string[]`。
- 錯（第 20、21 行）：標成 `ApiResult<Order | string>`，比推斷的 `ApiResult<Order>` 還寬，編譯器就照你的標註走，`data` 變成 `Order | string`，第 21 行讀 `items` 被擋。標註是你在跟編譯器說「忘了你知道的」。
- 第 24 到 34 行是反過來的狀況：沒標，物件字面量裡的 `'draft'` 與 `'pending'` 被推斷成 `string`（基礎篇的拓寬），傳進要求 `OrderStatus` 的地方被擋。
- 第 37 行是對的處理：把標註放在「邊界」上，也就是你要給別人的合約 `ApiResult<Order>`。編譯器把這個目標型別反推回 `ok(...)`，字面量 `'draft'` 與 `'pending'` 就被當成 `OrderStatus` 與 `PaymentStatus` 的成員，不需要在物件字面量裡逐個標。

**怎麼選：標在哪裡**

- 型別參數：能推斷就不填。要填的時候，是「沒有推斷來源」（工廠函式、空陣列）、或「想用型別參數當檢查」（第 27 行那種）。
- 變數：區域變數不標；對外給別人的邊界（函式回傳、匯出的常數、參數）才標。
- 標得比推斷更寬之前先問自己：後面還需要這個更精確的型別嗎？需要就別標。
- 錯誤訊息長得離譜時（第 34 行的訊息有五層），通常代表目標型別與推斷型別差在很深的地方；先把目標型別標在邊界上，訊息會跟著收斂。

## 泛型型別與品牌型別

前面看過泛型型別別名（`ApiResult<T>`）、泛型 `interface`（`Repository<T>`）。泛型型別有一個很實用的用法，是替「同一種值、不同單位」做出彼此不相容的型別。

{% post_link typescript-7-foundations 基礎篇 %}提過金額在 OrderDesk 一律是「新台幣整數元」的 `number`，型別只知道它是 `number`。有些金流回傳的卻是「分」；兩種單位混在一起，編譯器不會提醒。品牌型別（branded type）就是用型別參數解這件事：

```ts brand.ts
// brand.ts —— 品牌型別：讓「元」與「分」不能互相代替
declare const brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [brand]: B };

type Twd = Brand<number, 'Twd'>; // 新台幣元
type Cents = Brand<number, 'Cents'>; // 金流回傳的「分」

// 唯一能產生品牌值的地方：邊界轉換
const twd = (value: number): Twd => value as Twd;
const cents = (value: number): Cents => value as Cents;
const centsToTwd = (value: Cents): Twd => Math.round(value / 100) as Twd;

function calcShipping(subtotal: Twd): Twd {
  return subtotal >= 3000 ? twd(0) : twd(80);
}

const gatewayAmount = cents(299000); // 金流回報 299000 分
console.log(calcShipping(twd(2990)));
console.log(calcShipping(centsToTwd(gatewayAmount)));

// 直接傳數字、或把「分」當成「元」傳，都被擋下
console.log(calcShipping(2990));
console.log(calcShipping(gatewayAmount));
```

```text
brand.ts(22,26): error TS2345: Argument of type 'number' is not assignable to parameter of type 'Twd'.
  Type 'number' is not assignable to type '{ readonly [brand]: "Twd"; }'.
brand.ts(23,26): error TS2345: Argument of type 'Cents' is not assignable to parameter of type 'Twd'.
  Type 'Cents' is not assignable to type '{ readonly [brand]: "Twd"; }'.
    Types of property '[brand]' are incompatible.
      Type '"Cents"' is not assignable to type '"Twd"'.
```

```bash terminal
node brand.ts
```

```text
80
80
80
0
```

**解析**

- `Brand<T, B>` 把原本的型別 `T` 與一個只存在於型別的標記屬性相交。`B extends string` 是約束：標記必須是字串；`'Twd'` 與 `'Cents'` 是兩個不同的字面量型別，所以兩個品牌彼此不相容。
- `Twd` 與 `Cents` 底層都是 `number`，可以做比較與運算（第 14 行的 `subtotal >= 3000` 沒問題），但彼此不能互相指派。
- 第 22 行傳純數字被擋、第 23 行傳 `Cents` 也被擋，訊息都指出「標記不相容」。
- 標記屬性的 `unique symbol` 在執行期不存在：`declare const brand` 整行編譯後消失，所以品牌型別沒有任何執行期成本，`node` 也能直接跑。
- 看執行結果：第四行輸出 `0`，這是第 23 行那個被型別擋下的呼叫。`299000` 分當成 `299000` 元，超過免運門檻，運費變成 0。這個錯誤沒有被 `node` 擋下，但在 `tsc` 階段就會被擋。
- 品牌值只能由邊界函式（`twd`、`cents`、`centsToTwd`）產生。這幾個函式裡的 `as` 是刻意的：那是「我保證這個數字是元」的宣告，把風險集中在三個地方，而不是散在每個呼叫端。

**易混點**

- 品牌型別擋的是「不小心」，不是「故意」。有人寫 `2990 as Twd`，編譯器仍然放行；所以斷言要集中在邊界、搭配程式碼審查，而不是到處都能產生品牌值。
- 品牌只存在編譯期。資料經過 `JSON.stringify` 再 `JSON.parse` 回來，是一般的 `number`，要再經過邊界函式變回 `Twd`。

**怎麼選：泛型型別**

- 外型相同、只差一個型別：型別別名或 `interface` 加型別參數。
- 值的單位或來源不同、底層型別一樣（元與分、已驗證與未驗證的 ID）：品牌型別，而且品牌值只從邊界函式產生。
- 品牌型別的代價：每個邊界都得寫轉換函式，這是刻意的成本。只有一兩個地方碰到金額、單位也不容易混淆時，不值得加。
- 泛型函式的型別參數只出現一次（只在回傳、或只在一個參數且沒有被使用到）：多半不需要泛型，直接寫具體型別比較清楚。

# keyof、索引存取、查找型別

已經有一個 `Order` 的時候，怎麼從它衍生出列表用、修改用、建立用的型別而不重寫欄位，以及哪些情況手寫比衍生更清楚。

## keyof 與索引存取型別

`Order` 是你的單一事實來源。很多時候你需要的不是新型別，而是「`Order` 裡某個東西的型別」。三個語法就夠用：

- `keyof T`：`T` 所有屬性名稱組成的聯合。
- `T['status']`：索引存取型別（indexed access type），查某個屬性的型別。
- `typeof 值`：從一個值反推型別。

```ts keyof-lookup.ts
// keyof-lookup.ts —— keyof、索引存取、typeof：從 Order 往外查型別
import type { Order, PaymentStatus } from './domain';

type OrderKey = keyof Order; // 'id' | 'status' | 'payment' | 'discount' | 'items' | 'coupon' | 'note'
type OrderStatusOf = Order['status']; // OrderStatus，也就是 'draft' | 'placed' | 'shipped' | 'cancelled'
type ItemOf = Order['items'][number]; // OrderItem
type SkuOf = Order['items'][number]['sku']; // string
type CouponCode = NonNullable<Order['coupon']>['code']; // string
type PaymentKind = PaymentStatus['kind']; // 'pending' | 'paid' | 'failed'
type FieldOf = Order['id' | 'discount']; // string | number

// typeof：從值反推型別
const emptyOrderDraft = {
  items: [] as Order['items'],
  discount: 0,
  note: undefined as string | undefined,
};
type OrderDraft = typeof emptyOrderDraft; // { items: readonly OrderItem[]; discount: number; note: string | undefined }

// 查不存在的鍵會報錯
type Missing = Order['total'];
```

```text
keyof-lookup.ts(21,22): error TS2339: Property 'total' does not exist on type 'Order'.
```

**解析**

- `keyof Order` 是七個屬性名稱的聯合。`Order['status']` 就是 `OrderStatus`：之後 `OrderStatus` 新增一個狀態，`Order['status']` 會跟著變，不需要你另外同步。
- `Order['items'][number]` 取出陣列的元素型別。`items` 是 `readonly OrderItem[]`，用 `number` 當索引代表「任何位置的元素」，結果是 `OrderItem`；再接 `['sku']` 取到 `string`。
- `Order['coupon']` 是 `Coupon | undefined`，要先用 `NonNullable` 拿掉 `undefined` 才能繼續往下查；這是選填欄位的代價。
- 用聯合當索引（`Order['id' | 'discount']`）得到各自型別的聯合：`string | number`。
- `typeof emptyOrderDraft` 讓你從一個值反推型別。注意第 14 與 16 行用 `as` 補上的型別是必要的：空陣列 `[]` 與 `undefined` 單獨寫，推斷會不夠精確（基礎篇的拓寬）。
- 查不存在的鍵被擋（第 21 行）。這是個很重要的性質：衍生型別依賴 `Order` 的欄位名稱，欄位改名時所有衍生處一起報錯，而不是無聲地變成 `any`。

## 以 keyof 約束鍵的型別參數

`keyof` 最常見的搭配，是把「鍵」做成型別參數：

```ts keyof-generic.ts
// keyof-generic.ts —— K extends keyof T：讓「鍵」與「值」一起被檢查
import type { Order } from './domain';

declare const order: Order;

// 錯：key 寫成 string，編譯器不知道它一定存在
function getFieldLoose(obj: Order, key: string): unknown {
  return obj[key];
}

// 對：K 只能是 T 的鍵，回傳 T[K]
function getField<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const status = getField(order, 'status'); // OrderStatus
const items = getField(order, 'items'); // readonly OrderItem[]
const typo = getField(order, 'statuss');

// 值的型別跟著鍵走
function setField<K extends keyof Order>(target: Order, key: K, value: Order[K]): void {
  target[key] = value;
}

setField(order, 'status', 'shipped');
setField(order, 'id', 'A9999');
setField(order, 'status', 'delivered');
setField(order, 'discount', 'free');

// 依欄位排序：keyof T 限定可排序的鍵
function sortBy<T, K extends keyof T>(items: readonly T[], key: K): T[] {
  return [...items].sort((a, b) => (a[key] < b[key] ? -1 : a[key] > b[key] ? 1 : 0));
}
console.log(status, items, typo, sortBy([order], 'id'));
```

```text
keyof-generic.ts(8,10): error TS7053: Element implicitly has an 'any' type because expression of type 'string' can't be used to index type 'Order'.
  No index signature with a parameter of type 'string' was found on type 'Order'.
keyof-generic.ts(18,30): error TS2345: Argument of type '"statuss"' is not assignable to parameter of type 'keyof Order'.
keyof-generic.ts(27,27): error TS2345: Argument of type '"delivered"' is not assignable to parameter of type 'OrderStatus'.
keyof-generic.ts(28,29): error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
```

**解析**

- 錯（第 8 行）：`key: string` 的版本，編譯器不知道這個字串是不是 `Order` 的鍵，用它索引被擋。
- 對（第 12 行）：`K extends keyof T` 讓 `key` 只能是 `T` 的鍵，回傳型別 `T[K]` 跟著鍵走。第 16 行是 `OrderStatus`、第 17 行是 `readonly OrderItem[]`，都是推斷出來的。
- 打錯鍵（第 18 行）被擋；`setField` 的值也跟著鍵走：`'status'` 只接受 `OrderStatus`（第 27 行擋下 `'delivered'`），`'discount'` 只接受 `number`（第 28 行擋下 `'free'`）。

**易混點：泛型的鍵繞過了 readonly**

第 26 行 `setField(order, 'id', 'A9999')` 沒有任何錯誤，而 `Order.id` 是 `readonly`。直接寫 `order.id = 'A9999'` 會被擋（基礎篇），但經過 `K extends keyof Order` 的寫入，編譯器把 `K` 當成「某個鍵」，不再逐一檢查哪些鍵唯讀。

- 這不是 `readonly` 壞掉：泛型的鍵在寫入時，編譯器不會逐一檢查哪個鍵唯讀（我在 7.0.2 與 5.9.3 都確認過行為相同）；基礎篇也說過 `readonly` 只是意圖的聲明。
- 如果你要寫「依鍵寫入」的函式，並且希望唯讀鍵不能被寫，把參數限定在可寫的鍵：用 `Exclude<keyof Order, 'id'>` 之類的明確清單，不要直接用 `keyof Order`。
- 讀取沒有這個問題：`getField` 回傳什麼都不會改到資料。

## 內建工具型別套在 Order 上

TypeScript 內建的工具型別（utility types）本質上就是用 `keyof`、索引存取與 mapped type 寫成的，第五章會看到它們的做法。先看它們在 OrderDesk 裡各自負責什麼：

- `Pick<T, K>`：只留下 `K` 列的欄位。列表只要幾個欄位。
- `Omit<T, K>`：拿掉 `K` 列的欄位。
- `Partial<T>`：每個欄位都變選填。修改用的資料（PATCH）。
- `Record<K, V>`：鍵是 `K` 的每個成員、值是 `V` 的物件。
- `Required<T>`、`Readonly<T>`：相反與唯讀版本。

```ts utility.ts
// utility.ts —— 內建工具型別怎麼套在 Order 上
import type { Order, OrderStatus } from './domain';

// 列表只要三個欄位
type OrderSummary = Pick<Order, 'id' | 'status' | 'discount'>;

// 修改訂單：只允許改這三個欄位，而且每個都可以不送
type OrderPatch = Partial<Pick<Order, 'status' | 'note' | 'coupon'>>;

// 建立訂單：id、狀態、付款由系統產生
type CreateOrderInput = Omit<Order, 'id' | 'status' | 'payment'>;

// 每個狀態都要有一句顯示文字
type StatusLabels = Record<OrderStatus, string>;

// Pick 會檢查鍵存在；Omit 不會
type PickTypo = Pick<Order, 'id' | 'stauts'>;
type OmitTypo = Omit<Order, 'id' | 'stauts'>; // 沒有任何錯誤，id 拿掉了，status 還在

const patch: OrderPatch = { status: 'shipped' };
const emptyPatch: OrderPatch = {};
const wrongPatch: OrderPatch = { status: 'paid' };

const labels: StatusLabels = {
  draft: '草稿',
  placed: '已下單',
  shipped: '已出貨',
};

const looseLabels: Record<string, string> = {
  draft: '草稿',
  placed: '已下單',
};
console.log(looseLabels.cancelld.length);

console.log(patch, emptyPatch, wrongPatch, labels);
```

```text
utility.ts(17,29): error TS2344: Type '"id" | "stauts"' does not satisfy the constraint 'keyof Order'.
  Type '"stauts"' is not assignable to type 'keyof Order'. Did you mean '"status"'?
utility.ts(22,34): error TS2322: Type '"paid"' is not assignable to type 'OrderStatus | undefined'.
utility.ts(24,7): error TS2741: Property 'cancelled' is missing in type '{ draft: string; placed: string; shipped: string; }' but required in type 'StatusLabels'.
```

**解析**

- `Pick`（第 17 行）會檢查鍵存在：`'stauts'` 打錯，錯誤訊息還提示你「是不是 `'status'`」。
- `Omit`（第 18 行）不會。它對鍵沒有約束，打錯字不報錯，只是沒拿掉那個欄位。`OmitTypo` 實際上拿掉了 `id`，但 `status` 還留著，而你原本想拿掉它。後面一節會看這個差別造成的後果。
- `OrderPatch`（第 20 到 22 行）：`{ status: 'shipped' }` 可以、`{}` 也可以。`Partial` 讓每個欄位變選填，所以空的修改也合法；是否要擋掉空修改，是執行期的判斷。第 22 行的 `'paid'` 是 `PaymentStatus` 的概念，不是 `OrderStatus`，兩種狀態混用的錯會被擋下。
- `StatusLabels = Record<OrderStatus, string>` 要求每個狀態都有一句文字（第 24 行少了 `cancelled`，被擋）。以後 `OrderStatus` 新增狀態，所有用到這個 `Record` 的地方都會報錯：這是基礎篇窮盡檢查的另一種寫法，以物件代替 `switch`。
- 第 30 到 34 行是對照：`Record<string, string>` 把鍵放寬成任意字串，`looseLabels.cancelld`（打錯字）沒有被擋。

預設的 `strict` 並不包含 `noUncheckedIndexedAccess`。把它打開，用字串索引讀值時，結果會多一個 `undefined`：

```bash terminal
tsc --noEmit --noUncheckedIndexedAccess
```

打開之後，除了前面三個錯，多出一個：

```text
utility.ts(34,13): error TS18048: 'looseLabels.cancelld' is possibly 'undefined'.
```

- 這個旗標讓「任意字串索引」的結果誠實承認可能是 `undefined`，代價是寫 `labels[status]` 這類查表時要多處理一次。
- `Record<OrderStatus, string>` 的鍵是固定的聯合，不受影響：只有索引簽名（`Record<string, ...>`）會被它改變。
- 要不要開，由專案決定；選項說明在 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。

## Pick 與 Omit：白名單與黑名單

選 `Pick` 還是 `Omit`，不只是寫哪個比較短。看一個三個月後會發生的事：有人替 `Order` 加了內部欄位。

```ts omit-leak.ts
// omit-leak.ts —— Omit 是黑名單，新增欄位會自動進到公開輸入
import type { Order } from './domain';

// 三個月後，有人替 Order 加了內部欄位
interface InternalOrder extends Order {
  internalCost: number;
}

// 黑名單：除了這三個以外全部收，internalCost 也進來了
type CreateByOmit = Omit<InternalOrder, 'id' | 'status' | 'payment'>;

// 白名單：只收明確列出的欄位
type CreateByPick = Pick<InternalOrder, 'items' | 'discount' | 'coupon' | 'note'>;

const formA: CreateByOmit = { items: [], discount: 0 };
const formB: CreateByPick = { items: [], discount: 0 };
const hijack: CreateByPick = { items: [], discount: 0, internalCost: 0 };

console.log(formA, formB, hijack);
```

```text
omit-leak.ts(15,7): error TS2741: Property 'internalCost' is missing in type '{ items: never[]; discount: number; }' but required in type 'CreateByOmit'.
omit-leak.ts(17,56): error TS2353: Object literal may only specify known properties, and 'internalCost' does not exist in type 'CreateByPick'.
```

**解析**

- `CreateByOmit` 是黑名單：「除了 `id`、`status`、`payment` 以外全部收」。新增的 `internalCost` 自動進到「建立訂單」的公開輸入。第 15 行的表單因此多出一個必填欄位，而且是客人不該填的內部成本。
- `CreateByPick` 是白名單：只收明確列出的欄位。新增欄位不會自動進來；第 16 行照舊成立，第 17 行有人嘗試塞 `internalCost` 還會被過量屬性檢查擋下（基礎篇）。
- 這兩種寫法在「今天」的 `Order` 上結果完全一樣，差別出現在 `Order` 成長之後。

**怎麼選：Pick 還是 Omit**

- 這個型別會被當成對外的輸入（API 請求、表單送出）：用 `Pick`。對外的輸入應該是「明確同意收的」，不是「沒禁止的」。
- 這個型別只是內部的視圖，想「大部分欄位都要」：`Omit` 可以，但要接受它對打錯字沉默。換成 `Pick<Order, Exclude<keyof Order, 'id'>>` 也沒有用，`Exclude` 同樣不檢查你寫的鍵存在與否。想要黑名單又要檢查鍵，自己包一層：`type StrictOmit<T, K extends keyof T> = Omit<T, K>`，打錯的鍵會在約束處被擋下（我驗證過 `StrictOmit<Order, 'id' | 'stauts'>` 報錯）。
- 同一份欄位名單出現兩次以上，抽成型別別名，不要在各處複製字串清單。

## 衍生型別與手寫型別

衍生型別的賣點是「跟 `Order` 同步」。但同步並不總是你要的。看一個列表的資料列：要 `id`、`status`，再加一個 `Order` 沒有的 `itemCount`。

```ts hand-write.ts
// hand-write.ts —— 衍生型別 vs 手寫：什麼時候哪個比較清楚
import type { Order } from './domain';

// 衍生到看不懂：要拆掉 items 再補 itemCount
type OrderRowDerived = Omit<Pick<Order, 'id' | 'status' | 'items'>, 'items'> & {
  itemCount: number;
};

// 手寫：一眼看懂這個列表 API 回什麼
interface OrderRowHand {
  id: string;
  status: Order['status'];
  itemCount: number;
}

// 折衷：共用的欄位跟 Order 同步，新增的欄位手寫
interface OrderRow extends Pick<Order, 'id' | 'status'> {
  itemCount: number;
}

// 手寫的列表型別跟 Order 脫鉤；兩者的接點是轉換函式，欄位對不上會在這裡報錯
function toRow(order: Order): OrderRowHand {
  return { id: order.id, status: order.status, itemCount: order.items.length };
}

declare const derived: OrderRowDerived;
declare const row: OrderRow;
console.log(toRow, derived.id, row.id);
```

**解析**

- `OrderRowDerived`：把 `items` 挑進來再拿掉，再補 `itemCount`。這三步在做的事，只是要一個三欄位的型別；讀的人得在腦中執行 `Pick`、`Omit`、`&` 才知道結果。
- `OrderRowHand`：一眼看懂這個列表 API 回什麼。代價是它跟 `Order` 脫鉤：`Order.id` 之後如果改成 `number`，這個型別不會自己改。但兩者的接點是 `toRow` 轉換函式，欄位對不上時會在那裡報錯（我把 `Order.id` 改成 `number` 試過，錯誤出現在 `toRow` 的回傳那行）。
- `OrderRow`：折衷。共用的欄位（`id`、`status`）從 `Order` 衍生，新增的欄位手寫。它是 `interface` 加 `extends`，讀起來是「`Order` 的 `id` 與 `status`，加上 `itemCount`」。

**怎麼選：衍生還是手寫**

- 「必須跟 `Order` 一起變」：衍生。例如 `StatusLabels` 要涵蓋所有 `OrderStatus`、修改用的資料只能改 `Order` 裡存在的欄位。
- 「刻意脫鉤」：手寫。對外公開的 API 回應、要寫進文件給別的團隊看的合約，欄位不該因為內部型別改名而悄悄跟著變；脫鉤之後，改動由轉換函式把關。
- 衍生超過兩層（`Omit<Pick<…>, …> & …`）就停下來：手寫一個 `interface`，讀得懂比同步重要；如果還要同步，用上面 `OrderRow` 的折衷寫法。
- 衍生型別只被用一次、而且欄位少於三個：手寫通常更短。
- 不要為了「看起來很 TypeScript」而衍生。遇到錯誤訊息時，團隊讀得懂手寫的 `interface`，讀不懂 `Omit<Pick<…>>` 展開後的長串。

# 條件型別與 infer

怎麼從已經寫好的 API 函式取出它回傳的資料型別，聯合型別丟進條件型別時為什麼會被拆開處理，以及條件型別放在函式的回傳位置為什麼不好用。

## 條件型別與 infer 語法

條件型別（conditional type）長得像三元運算：`T extends U ? X : Y`。意思是：如果 `T` 可以指派給 `U`，結果是 `X`，否則是 `Y`。它的差別在於跑在編譯期，結果是一個型別。

最常見的搭配是 `infer`：在條件的 `U` 位置宣告一個「待推斷」的型別變數，條件成立時，編譯器把對應位置的型別填進去，你就能在 `X` 裡用它。

**觀念**

- `R extends { ok: true; data: infer D } ? D : never`：「如果 `R` 長得像成功的回應，把它的 `data` 型別叫作 `D` 並取出來，否則是 `never`」。
- `infer` 只能出現在 `extends` 右邊，只能在 `?` 後面的分支裡使用。
- 找不到就回 `never`，是最常見的「這不適用」的表達。

## 從 API 函式取出資料型別

OrderDesk 的前端有三支 API 函式，回傳型別就是對外合約。接下來，畫面端需要「訂單資料的型別」「列表一頁的型別」，不想再手寫一次：

```ts api-functions.ts
// api-functions.ts —— 從 API 函式取出資料型別
import type { Coupon, Order } from './domain';
import type { ApiResult, Page } from './api-types';

declare function fetchOrder(id: string): Promise<ApiResult<Order>>;
declare function listOrders(page: number): Promise<ApiResult<Page<Order>>>;
declare function applyCoupon(orderId: string, code: string): Promise<ApiResult<Coupon>>;

// 成功分支的資料：R 若是 { ok: true; data: D } 就取出 D
type DataOf<R> = R extends { ok: true; data: infer D } ? D : never;

// 任一個回傳 Promise 的函式，取出 resolve 後成功分支的資料
type ApiData<F extends (...args: never[]) => Promise<unknown>> = DataOf<Awaited<ReturnType<F>>>;

type OrderData = ApiData<typeof fetchOrder>; // Order
type OrderPageData = ApiData<typeof listOrders>; // Page<Order>
type CouponData = ApiData<typeof applyCoupon>; // Coupon

// 再往內取一層：Page<I> 的 I
type ItemOfPage<P> = P extends Page<infer I> ? I : never;
type ListedOrder = ItemOfPage<OrderPageData>; // Order

// 內建的 Parameters 也是同一招
type ListArgs = Parameters<typeof listOrders>; // [page: number]

// 沒有 Promise 的函式不能餵給 ApiData
declare function calcPayable(order: Order): number;
type Bad = ApiData<typeof calcPayable>;
```

```text
api-functions.ts(28,20): error TS2344: Type '(order: Order) => number' does not satisfy the constraint '(...args: never[]) => Promise<unknown>'.
  Type 'number' is not assignable to type 'Promise<unknown>'.
```

**解析**

- `DataOf<R>`：`R` 是 `ApiResult<Order>` 時，成功分支符合 `{ ok: true; data: infer D }`，取出 `D = Order`；失敗分支不符合，丟掉。結果只剩 `Order`。
- `ApiData<F>` 把三步接起來：`ReturnType<F>` 取函式回傳 `Promise<ApiResult<Order>>`，`Awaited` 剝掉 `Promise`，`DataOf` 取出成功分支的資料。`OrderData` 是 `Order`，`OrderPageData` 是 `Page<Order>`，`CouponData` 是 `Coupon`；這些型別我用型別斷言逐條驗證過。
- `ItemOfPage<P>` 再往內取一層：`P extends Page<infer I> ? I : never`，從 `Page<Order>` 拿到 `Order`。
- `Parameters<typeof listOrders>` 取函式的參數列，結果是具名元組 `[page: number]`。`ReturnType`、`Parameters`、`Awaited` 都是內建的條件型別，寫法就是上面這樣。
- 第 28 行把沒有 `Promise` 的函式餵給 `ApiData`，在約束處被擋下。`F extends (...args: never[]) => Promise<unknown>` 的 `never[]` 是讓「任何參數列」都符合的標準寫法：函式的參數是逆變的，所以 `(...args: never[]) => …` 是所有「回傳型別相符的函式」的共同上層，不管它收幾個什麼參數都能通過。

**易混點：從誰衍生到誰**

這一招有方向。上面的做法是「函式簽名是合約，資料型別由它推出來」。反過來也是合理的：先寫 `Order`、`ApiResult<T>`，函式簽名用它們組。判斷標準：

- 函式是你自己寫的、回傳型別有明確標註（像上面的 `Promise<ApiResult<Order>>`）：兩個方向都行，優先用「資料型別 → 函式簽名」，這樣 `Order` 才是源頭，不需要型別運算。
- 函式來自別人的套件或自動產生的客戶端，你拿不到資料型別：用 `ReturnType` 與 `infer` 取出來。這是條件型別最正當的用途。
- 回傳型別沒有標註、靠實作推斷出來的函式：不要用它當源頭。實作的小改動會悄悄改變下游所有衍生的型別，基礎篇說的「回傳型別是你主動承諾的合約」在這裡直接派上用場。

## 分配式條件型別

條件型別有個很重要的行為：當被檢查的型別是「裸的型別參數」，而你傳進去的是聯合型別，條件型別會把聯合的每個成員分別代入，再把結果合併起來。這叫分配式條件型別（distributive conditional type）。

```ts distributive.ts
// distributive.ts —— 分配式條件型別：聯合會被一個一個拆開處理
import type { PaidPayment, PaymentStatus } from './domain';

// 裸的 T：聯合每個成員各算一次，再合起來
type ToList<T> = T extends unknown ? T[] : never;
type A = ToList<string | number>; // string[] | number[]

// 用 [T] 包起來：整個聯合一起比較
type ToListWhole<T> = [T] extends [unknown] ? T[] : never;
type B = ToListWhole<string | number>; // (string | number)[]

// OrderDesk 版：這筆付款是不是已付款？
type IsPaid<P extends PaymentStatus> = P extends { kind: 'paid' } ? true : false;
type C = IsPaid<PaymentStatus>; // boolean，因為 true | false

// 「全部都是已付款嗎」要用包起來的寫法
type AllPaid<P extends PaymentStatus> = [P] extends [{ kind: 'paid' }] ? true : false;
type D = AllPaid<PaymentStatus>; // false
type E = AllPaid<PaidPayment>; // true

// 內建的 Extract / Exclude 就是分配式條件型別
type PaymentOf<K extends PaymentStatus['kind']> = Extract<PaymentStatus, { kind: K }>;
type F = PaymentOf<'paid'>; // PaidPayment
type Settled = Exclude<PaymentStatus, { kind: 'pending' }>; // PaidPayment | FailedPayment

// 陷阱：never 是「空聯合」，分配後什麼都沒剩
type IsNeverWrong<T> = T extends never ? true : false;
type IsNever<T> = [T] extends [never] ? true : false;
type G = IsNeverWrong<never>; // never
type H = IsNever<never>; // true
```

```bash terminal
tsc --noEmit
```

沒有任何輸出：整份檔案零錯誤，註解裡的結果是我用型別斷言驗證過的。

**解析**

- `ToList<string | number>`（第 6 行）：`T` 是裸的型別參數，聯合被拆開，`string` 與 `number` 各自算一次，結果合併成 `string[] | number[]`。
- 把 `T` 用 `[T]` 包起來（第 9、10 行），它就不再是裸的型別參數，聯合不拆，整個一起比較，結果是 `(string | number)[]`。
- OrderDesk 版：`IsPaid<PaymentStatus>`（第 14 行）。三種付款狀態各自問「你是已付款嗎」：`false`、`true`、`false`，合併成 `boolean`。這通常不是你想問的問題。
- 想問「整個聯合是不是全部都已付款」，要用 `[P] extends [...]` 的包起來寫法（第 17 到 19 行）：整個 `PaymentStatus` 不全是已付款，得到 `false`；只有 `PaidPayment` 時得到 `true`。

{% mermaid graph TB %}
U["IsPaid 套上 PaymentStatus<br/>PendingPayment、PaidPayment、FailedPayment"]
U --> A["PendingPayment 是已付款嗎？<br/>否，得到 false"]
U --> B["PaidPayment 是已付款嗎？<br/>是，得到 true"]
U --> C["FailedPayment 是已付款嗎？<br/>否，得到 false"]
A --> R["三個結果合併：false、true、false<br/>合起來是 boolean"]
B --> R
C --> R

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef warn fill:#fff3cd,stroke:#997404,color:#664d03

class U base
class A,B,C hit
class R warn
{% endmermaid %}

- 內建的 `Extract<T, U>` 與 `Exclude<T, U>`（第 22 到 24 行）就是分配式條件型別：`Extract` 留下符合的成員，`Exclude` 丟掉符合的成員。`PaymentOf<'paid'>` 是 `PaidPayment`，`Exclude<PaymentStatus, { kind: 'pending' }>` 是 `PaidPayment | FailedPayment`。
- 陷阱（第 27 到 30 行）：`never` 是「空聯合」，沒有任何成員可以分配，結果是什麼都沒剩，也就是 `never`。所以 `IsNeverWrong<never>` 得到 `never`，不是 `true`；要判斷「是不是 `never`」，只能用 `[T] extends [never]` 的包起來寫法。

**怎麼選：要不要分配**

- 想對聯合的每個成員各做一次（過濾、轉換）：裸的型別參數，讓它分配。
- 想把整個聯合當成一個整體問問題（「全部都是」「有沒有」）：用 `[T]` 包起來。
- 看到條件型別結果出現意外的 `boolean`、`never`，先檢查是不是分配造成的。

## Extract 與函式實作中的斷言

有了 `PaymentOf<K>`，可以寫一個「依種類取出付款狀態」的函式，回傳型別精確到那一種：

```ts payment-of.ts
// payment-of.ts —— 用 Extract 取出某一種付款狀態
import type { Order, PaymentStatus } from './domain';

type PaymentOf<K extends PaymentStatus['kind']> = Extract<PaymentStatus, { kind: K }>;

function paymentOf<K extends PaymentStatus['kind']>(
  payment: PaymentStatus,
  kind: K,
): PaymentOf<K> | undefined {
  return payment.kind === kind ? payment : undefined;
}

function paymentOfCast<K extends PaymentStatus['kind']>(
  payment: PaymentStatus,
  kind: K,
): PaymentOf<K> | undefined {
  return payment.kind === kind ? (payment as PaymentOf<K>) : undefined;
}

const order: Order = {
  id: 'A1001',
  status: 'placed',
  payment: { kind: 'paid', paidAt: '2026-11-29' },
  discount: 0,
  items: [],
};

const paid = paymentOfCast(order.payment, 'paid');
console.log(paid?.paidAt);
console.log(paymentOfCast(order.payment, 'failed')?.reason);
console.log(paid?.reason);
```

```text
payment-of.ts(10,34): error TS2322: Type 'PaymentStatus' is not assignable to type 'PaymentOf<K> | undefined'.
  Type 'FailedPayment' is not assignable to type 'PaymentOf<K> | undefined'.
    Type 'FailedPayment' is not assignable to type 'Extract<PendingPayment, { kind: K; }>'.
payment-of.ts(31,19): error TS2339: Property 'reason' does not exist on type 'PaidPayment'.
```

```bash terminal
node payment-of.ts
```

```text
2026-11-29
undefined
undefined
```

**解析**

- 沒有 `as` 的版本（第 10 行）過不了。`payment.kind === kind` 只告訴編譯器「兩個值相等」，它不會因此把 `payment` 縮小成 `PaymentOf<K>`：`K` 是型別參數，編譯器沒辦法從值相等推出型別。
- 有 `as` 的版本（第 17 行）通過，呼叫端卻拿到精確的型別：`paymentOfCast(order.payment, 'paid')` 回 `PaidPayment | undefined`，第 29 行讀 `paidAt` 沒問題；第 31 行讀 `paid?.reason` 被擋，因為 `PaidPayment` 沒有 `reason`。
- 第 30 行的 `'failed'` 版本是 `FailedPayment | undefined`，能讀 `reason`。執行時付款是已付款，所以它是 `undefined`，輸出第二行。
- 這是一個通則：型別運算決定「簽名長什麼樣」，函式裡面的實作卻要你自己證明它對。那一個 `as` 是你對編譯器的保證；保證寫錯了，編譯器不會發現。所以像這樣的函式，簽名漂亮、`as` 只在一處、而且被呼叫很多次，才划算。

## 條件型別作為回傳型別

上面的例子裡，函式的回傳型別是「`PaymentOf<K>` 或 `undefined`」，只靠一個 `as` 解掉。更激進的是把整個回傳型別寫成條件型別，讓回傳依輸入而變：

```ts conditional-return.ts
// conditional-return.ts —— 條件型別當回傳型別：函式裡面無法替你證明
import type { PaymentStatus } from './domain';

type PaidAtOf<P extends PaymentStatus> = P extends { kind: 'paid' } ? string : null;

// 呼叫端看起來很精準，實作裡卻過不了
function paidAtOf<P extends PaymentStatus>(payment: P): PaidAtOf<P> {
  return payment.kind === 'paid' ? payment.paidAt : null;
}

// 停損：用 overload 或直接回聯合，簽名一樣清楚，實作不用硬轉
function paidAtOrNull(payment: PaymentStatus): string | null {
  return payment.kind === 'paid' ? payment.paidAt : null;
}

console.log(paidAtOf, paidAtOrNull);
```

```text
conditional-return.ts(8,36): error TS2322: Type 'string' is not assignable to type 'PaidAtOf<P>'.
conditional-return.ts(8,53): error TS2322: Type 'null' is not assignable to type 'PaidAtOf<P>'.
```

**解析**

- 簽名看起來很精準：傳入 `PaidPayment`，保證回 `string`；傳入 `PendingPayment`，保證回 `null`。
- 實作卻通不過：兩個分支都報錯。條件型別 `PaidAtOf<P>` 在 `P` 還沒決定之前是「懸而未決」的，編譯器無法確認實作回傳的 `string` 屬於哪個分支，所以兩個分支都不放行。
- 解法有兩個。一是 `as`，但這就跟上一節一樣變成你的保證；二是像第 12 行那樣把回傳型別寫成 `string | null`：簽名一樣清楚，實作不用任何斷言。呼叫端用 `payment.kind === 'paid'` 縮小就能拿到 `string`，這也是基礎篇判別聯合的用法。
- 另一個選擇是函式多載（overload），每個輸入各寫一個簽名；基礎篇說過 overload 值得與不值得的判斷。

**怎麼選：條件型別放哪裡**

- 條件型別用來「算出型別」（取出資料、過濾聯合、衍生欄位）：很適合，因為它跑在型別層，不需要函式實作配合。
- 條件型別當函式回傳型別：實作必須自己用 `as` 證明，風險由你負責；先想能不能用判別聯合、`string | null`、或 overload 取代。
- 巢狀超過兩層的條件型別：停。拆成命名的小型別，或直接手寫一個 `interface`；最後一章會專談停損線。

# Mapped 與 Template Literal

訂單狀態每變一次要發的事件，怎麼讓事件資料、事件名稱、處理函式都跟著 `OrderStatus` 同步，以及 mapped type 與 template literal type 各自負責哪一段。

## 狀態事件的需求

OrderDesk 的訂單從 `placed` 變成 `shipped`，要通知客人、更新庫存、寫入稽核紀錄。每個狀態帶的資料不同：已下單要知道時間，已出貨要有物流商與追蹤碼，已取消要有原因。

這一章的型別都從這個需求長出來，三個需求：

- 每個狀態對應一種事件資料，而且都帶 `orderId` 與 `status`。
- 事件名稱是 `order.placed`、`order.shipped` 這種點分字串，寫錯一個字就該被擋。
- `OrderStatus` 新增一個狀態時，沒處理的地方要報錯，不能沉默。

這三件事用手寫的聯合型別也做得到，但每個狀態各寫一份，新增狀態時要同時改三個地方，漏一處不報錯。要讓它們跟著 `OrderStatus` 走，就是 mapped type 與 template literal type 的工作。

## Mapped type 與狀態事件

Mapped type 的語法是 `{ [K in 聯合]: 值 }`：對聯合的每個成員 `K` 產生一個屬性，屬性的值可以用 `K` 來算。

**觀念**

- `[S in EventStatus]` 是迴圈：`S` 依序是 `'placed'`、`'shipped'`、`'cancelled'`。
- 值的位置可以用 `S` 查別的型別：`EventExtras[S]` 是「這個狀態額外帶的欄位」。
- 如果 `EventExtras` 缺少某個狀態，查不到，編譯器當場報錯。這是同步的關鍵。

```ts status-events.ts
// status-events.ts —— 訂單狀態事件：mapped type 與 template literal type
import type { OrderStatus } from './domain';

// draft 還沒送出，不會發事件
type EventStatus = Exclude<OrderStatus, 'draft'>; // 'placed' | 'shipped' | 'cancelled'

// 每個狀態額外帶的欄位；少一個狀態，下面的 mapped type 就會報錯
interface EventExtras {
  placed: { at: string };
  shipped: { carrier: string; trackingNo: string };
  cancelled: { reason: string };
}

// mapped type：每個狀態一種事件，共用 orderId 與 status
type OrderEvents = { [S in EventStatus]: { orderId: string; status: S } & EventExtras[S] };

// template literal type：事件名稱 'order.placed' | 'order.shipped' | 'order.cancelled'
type EventName = `order.${EventStatus}`;

// 從事件名稱反推 payload：條件型別 + infer + template literal
type PayloadOf<N extends EventName> = N extends `order.${infer S extends EventStatus}`
  ? OrderEvents[S]
  : never;

// 實作用寬鬆的內部儲存，簽名保持嚴格：斷言只出現在這一處
const listeners = new Map<EventName, ((payload: never) => void)[]>();

function on<N extends EventName>(name: N, listener: (payload: PayloadOf<N>) => void): void {
  listeners.set(name, [...(listeners.get(name) ?? []), listener]);
}

function emit<N extends EventName>(name: N, payload: PayloadOf<N>): void {
  listeners.get(name)?.forEach((listener) => (listener as (payload: PayloadOf<N>) => void)(payload));
}

on('order.shipped', (e) => console.log('已出貨', e.orderId, e.carrier, e.trackingNo));
on('order.cancelled', (e) => console.log('已取消', e.orderId, e.reason));

emit('order.shipped', { orderId: 'A1001', status: 'shipped', carrier: '黑貓', trackingNo: 'T123' });
emit('order.cancelled', { orderId: 'A1002', status: 'cancelled', reason: '付款逾期' });

// 事件名稱寫錯、payload 跟事件對不上，都會被擋
emit('order.shiped', { orderId: 'A1001', status: 'shipped', carrier: '黑貓', trackingNo: 'T123' });
emit('order.cancelled', { orderId: 'A1001', status: 'cancelled', carrier: '黑貓' });
emit('order.draft', { orderId: 'A1001' });
```

```bash terminal
tsc --noEmit
node status-events.ts
```

```text
status-events.ts(43,6): error TS2345: Argument of type '"order.shiped"' is not assignable to parameter of type '"order.cancelled" | "order.placed" | "order.shipped"'.
status-events.ts(44,66): error TS2353: Object literal may only specify known properties, and 'carrier' does not exist in type '{ orderId: string; status: "cancelled"; } & { reason: string; }'.
status-events.ts(45,6): error TS2345: Argument of type '"order.draft"' is not assignable to parameter of type '"order.cancelled" | "order.placed" | "order.shipped"'.
```

```text
已出貨 A1001 黑貓 T123
已取消 A1002 付款逾期
已取消 A1001 undefined
```

**解析**

- 第 5 行：`Exclude<OrderStatus, 'draft'>` 排除還沒送出的草稿，得到三個會發事件的狀態。這是上一章的 `Exclude`。
- 第 15 行的 `OrderEvents` 把三個狀態各產生一個事件型別：`{ orderId: string; status: S } & EventExtras[S]`。`'shipped'` 的事件就是 `{ orderId; status: 'shipped' } & { carrier; trackingNo }`，我用型別斷言驗證過。
- 第 18 行是 template literal type：把字串模板用在型別層，`` `order.${EventStatus}` `` 對聯合的每個成員代入，產生 `'order.placed' | 'order.shipped' | 'order.cancelled'`。
- 第 21 到 23 行把事件名稱反推回資料：`` N extends `order.${infer S extends EventStatus}` `` 用 `infer` 從字串模板裡把狀態部分取出來，再去 `OrderEvents` 查。`infer S extends EventStatus` 讓取出的 `S` 直接帶著約束，這樣下面才能用它索引 `OrderEvents`。
- 第 26 到 34 行是一個最小的事件匯流排：`on` 登記處理函式、`emit` 發出事件。簽名保持嚴格，內部用寬鬆的儲存（`(payload: never) => void`），斷言只出現在 `emit` 的那一處。我試過不用斷言、把儲存寫成對應每個事件名稱的 mapped type，`on` 裡面的寫入會被擋（編譯器無法證明泛型 `N` 的 `listener` 與儲存格匹配）。這是上一章「簽名要精確、實作自己證明」的另一個例子。
- 第 43 到 45 行三個錯：事件名稱拼錯 `'order.shiped'`（第 43 行）、`cancelled` 事件帶了不屬於它的 `carrier`（第 44 行）、`'order.draft'` 不是事件（第 45 行）。
- 執行結果的第三行是這份檔案最誠實的提醒：第 44 行有型別錯誤，`node` 照樣執行，印出 `已取消 A1001 undefined`。型別錯誤沒有被擋下，是因為 `node` 不檢查型別；`tsc --noEmit` 擋的是進入主分支之前。

{% note info %}
**多個型別參數互相依賴時，內部的斷言很難避免**
`emit` 的簽名裡 `name` 與 `payload` 是綁在一起的：`name` 決定 `payload` 的型別。簽名用型別參數 `N` 表達這件事，呼叫端因此得到精準的檢查。實作內部用 `N` 去查一個儲存結構時，編譯器很難確認「這個 `N` 對應這個儲存格」，常常需要一個斷言。原則是：斷言收斂在一兩個函式內、簽名保持嚴格，而不是讓斷言流到呼叫端。
{% endnote %}

## 內建工具型別的 mapped type 寫法

上一章你用過的工具型別，用 mapped type 寫出來是這樣：

```ts mapped-builtin.ts
// mapped-builtin.ts —— 內建工具型別就是 mapped type
import type { Order } from './domain';

type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyPartial<T> = { [P in keyof T]?: T[P] };
type MyRecord<K extends PropertyKey, V> = { [P in K]: V };
type MyOmit<T, K extends PropertyKey> = MyPick<T, Exclude<keyof T, K>>;

// 型別測試：兩邊完全相同才會是 true，Expect 要求必須是 true
type Equal<A, B> = (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;
type Expect<T extends true> = T;

type Checks = [
  Expect<Equal<MyPick<Order, 'id' | 'status'>, Pick<Order, 'id' | 'status'>>>,
  Expect<Equal<MyPartial<Order>, Partial<Order>>>,
  Expect<Equal<MyRecord<'a' | 'b', number>, Record<'a' | 'b', number>>>,
  Expect<Equal<MyOmit<Order, 'id'>, Omit<Order, 'id'>>>,
];

// 故意寫錯：用 | undefined 代替 ?，欄位仍然必填，就不再相等
type MyPartialWrong<T> = { [P in keyof T]: T[P] | undefined };
type Wrong = Expect<Equal<MyPartialWrong<Order>, Partial<Order>>>;
```

```text
mapped-builtin.ts(22,21): error TS2344: Type 'false' does not satisfy the constraint 'true'.
```

**解析**

- `MyPick`、`MyPartial`、`MyRecord`、`MyOmit` 是自己寫的版本，跟內建的行為相同。第 14 到 17 行的四個斷言都過了，只有故意寫錯的第 22 行報錯。
- `Equal` 與 `Expect` 是型別測試的小工具：`Equal<A, B>` 只有 `A` 與 `B` 完全相同才是 `true`，`Expect<T extends true>` 要求傳入 `true`；不相等時報「`false` 不符合 `true` 的約束」。本篇註解裡寫的型別，我都是這樣驗證的。
- `{ [P in keyof T]?: T[P] }`（`MyPartial`）裡的 `keyof T` 是「同形」（homomorphic）寫法：編譯器知道這是在複製 `T` 的形狀，因此保留原本的 `readonly` 與 `?`；`MyPick` 的 `K extends keyof T` 也是。
- 用 `| undefined` 取代 `?`（第 21 行）看起來差不多，其實不同：欄位仍然必填，只是值可以是 `undefined`。所以 `Equal` 判定不同。這與基礎篇講的「欄位可以不存在」與「值可以是 `undefined`」的差別是同一件事。

## Key remapping 與修飾符

Mapped type 可以在 `in` 後面加 `as`，把鍵改名（key remapping）。OrderDesk 的處理函式按狀態命名成 `onPlaced`、`onShipped`：

```ts status-handlers.ts
// status-handlers.ts —— key remapping、修飾符，以及「新增狀態時會被逼著補」
import type { Order, OrderItem } from './domain';

// 假設有人在 OrderStatus 加了 refunded
type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled' | 'refunded';
type EventStatus = Exclude<OrderStatus, 'draft'>;

interface EventExtras {
  placed: { at: string };
  shipped: { carrier: string; trackingNo: string };
  cancelled: { reason: string };
}

// EventExtras 沒有 refunded，編譯器在 mapped type 這一行就停下來
type OrderEvents = { [S in EventStatus]: { orderId: string; status: S } & EventExtras[S] };

// key remapping：從狀態產生 onPlaced、onShipped……
type HandlerName<S extends string> = `on${Capitalize<S>}`;
type Handlers = { [S in EventStatus as HandlerName<S>]: (orderId: string) => void };
// { onPlaced; onShipped; onCancelled; onRefunded }，每個都是 (orderId: string) => void

const handlers: Handlers = {
  onPlaced: (id) => console.log('placed', id),
  onShipped: (id) => console.log('shipped', id),
  onCancelled: (id) => console.log('cancelled', id),
};

// 修飾符：同形 mapped type 會保留 readonly 與 ?，用 - 拿掉
type Editable<T> = { -readonly [K in keyof T]: T[K] };
type Complete<T> = { [K in keyof T]-?: T[K] };

type ItemForm = Editable<OrderItem>; // sku 可以改了
type FilledOrder = Complete<Order>; // coupon 與 note 變成必填

declare const item: OrderItem;
declare const form: ItemForm;
declare const filled: FilledOrder;
item.sku = 'KB-88';
form.sku = 'KB-88';
console.log(handlers, filled.note.length);
```

```text
status-handlers.ts(15,75): error TS2536: Type 'S' cannot be used to index type 'EventExtras'.
status-handlers.ts(22,7): error TS2741: Property 'onRefunded' is missing in type '{ onPlaced: (id: string) => void; onShipped: (id: string) => void; onCancelled: (id: string) => void; }' but required in type 'Handlers'.
status-handlers.ts(38,6): error TS2540: Cannot assign to 'sku' because it is a read-only property.
```

**解析**

- 第 5 行假設有人替 `OrderStatus` 加了 `refunded`。這份檔案裡有兩個錯是它造成的，都是你想要的提醒：
  - 第 15 行：`EventExtras` 沒有 `refunded` 的欄位，`EventExtras[S]` 查不到，錯誤直接指在 mapped type 的定義上。
  - 第 22 行：`Handlers` 現在要求 `onRefunded`，既有的 `handlers` 物件缺一個，被擋。
- 第 18、19 行：`` `on${Capitalize<S>}` `` 把狀態首字母大寫再接上 `on`。`Capitalize` 是內建的字串型別工具，同類還有 `Uppercase`、`Lowercase`、`Uncapitalize`。`as HandlerName<S>` 把鍵從 `'placed'` 改成 `'onPlaced'`；我驗證過 `Handlers` 的鍵是四個 `onXxx`。
- 第 29、30 行：`-readonly` 把 `readonly` 拿掉，`-?` 把「選填」拿掉。`Editable<OrderItem>` 是後台表單用的版本：編輯畫面要改 `sku`，資料模型本身還是唯讀。`Complete<Order>` 讓 `coupon` 與 `note` 變成必填，用在「已經補齊資料」的階段。
- 第 38、39 行對照：原本的 `OrderItem` 改 `sku` 被擋（第 38 行），`Editable` 版本可以（第 39 行沒錯）。

**易混點**

- 這裡的 `as` 是 mapped type 專用的鍵重新映射語法，跟型別斷言的 `as` 無關。
- `Editable` 只拿掉一層的 `readonly`。`items` 是 `readonly OrderItem[]`，它的 `readonly` 屬於陣列型別，不屬於屬性，所以 `Editable<Order>` 的 `items` 仍然是唯讀陣列。要處理深層，得自己寫遞迴型別；遞迴型別值不值得寫，最後一章會用另一個例子判斷。

## Template literal 的聯合相乘

Template literal type 對聯合是「相乘」：每個位置的聯合各取一個成員組合。事件名稱再加上通知管道：

- `` `${EventName}.${'email' | 'sms' | 'line'}` `` 是 3 乘 3，九個字串，我驗證過。這個數量很合理，編譯器給的提示也看得懂。
- 聯合的成員數是各位置相乘。每個位置各有十個成員，三個位置是一千個、四個位置一萬個，編譯變慢、提示列表長到沒人讀。六個位置就是一百萬個：我實測 7.0.2 與 5.9.3 都會直接報 `TS2590: Expression produces a union type that is too complex to represent`。

**怎麼選：什麼時候用 mapped 與 template literal**

- 用：型別必須跟著另一個聯合（`OrderStatus`）一起增減，而且漏掉要報錯。這一章的三個需求正是。
- 用：字串有固定格式、格式裡有一段是聯合（`order.${狀態}`），你想擋掉拼錯。
- 不用：只是想少打幾個字。手寫三個屬性比寫一個 mapped type 讀起來快。
- 不用：把整個物件的路徑展開成字串聯合，靠遞迴的 template literal 做出點分字串的路徑提示。最後一章會把這個例子拿來，完整看它值不值得。

# satisfies 與 as const

運費表這種「一張設定表」怎麼同時做到值被檢查、鍵與字面量被保留，`satisfies`、型別註記、`as`、`as const` 各自擋什麼、放掉什麼。

## 運費表：型別註記與推斷

OrderDesk 的運費由運送方式決定：標準、快速、超商取貨，每種有名稱、運費、免運門檻。這是一張靜態設定表，日後會加列。你的需求有三個：

- 每一格的欄位都要齊、型別要對。
- 「有哪些運送方式」要能從表本身取出來，不要另外手寫第二份清單。
- 讀取表格時打錯運送方式的名字，要被擋下。

先試兩種常見的寫法，看各自缺了哪一塊：

```ts shipping-v1.ts
// shipping-v1.ts —— 運費表：先試兩種「看起來合理」的寫法
interface ShippingRule {
  label: string;
  fee: number;
  freeOver: number;
}

// 寫法一：用 Record<string, ...> 註記。值有被檢查，但鍵全丟了
const tableA: Record<string, ShippingRule> = {
  standard: { label: '標準', fee: 80, freeOver: 3000 },
  express: { label: '快速', fee: 150, freeOver: 5000 },
  pickup: { label: '超商取貨', fee: 60, freeOver: 1500 },
};
console.log(tableA.exprss.fee);

// 寫法二：不註記。鍵留住了，但值寫錯沒人管
const tableB = {
  standard: { label: '標準', fee: '80', freeOver: 3000 },
  express: { label: '快速', fee: 150, freeOver: 5000 },
};

function feeOf(rule: ShippingRule, subtotal: number): number {
  return subtotal >= rule.freeOver ? 0 : rule.fee;
}
console.log(feeOf(tableB.standard, 1000));
```

```text
shipping-v1.ts(25,19): error TS2345: Argument of type '{ label: string; fee: string; freeOver: number; }' is not assignable to parameter of type 'ShippingRule'.
  Types of property 'fee' are incompatible.
    Type 'string' is not assignable to type 'number'.
```

**解析**

- 寫法一（第 9 行）：`Record<string, ShippingRule>` 註記，每一格的值被檢查了。但鍵被放寬成任意字串：第 14 行的 `tableA.exprss.fee` 沒有任何錯誤。執行時 `exprss` 不存在，會在讀到 `.fee` 時丟 `TypeError`。你要的第三項失守。
- 寫法二（第 17 行）：不註記，編譯器保留了精確的鍵。但值寫錯（第 18 行 `fee: '80'`）也沒人管，一直到第 25 行把它傳給要求 `ShippingRule` 的函式才報錯。錯誤離真正的原因很遠，離表格越遠、越難找。這是第一章 JavaScript 痛點的縮小版。
- 兩種寫法各缺一塊：註記能檢查但丟掉精確資訊，不註記保留精確資訊但不檢查。

## satisfies

`satisfies` 把兩件事分開：檢查「這個值符合某個型別嗎」，但不替值換型別。值的型別仍然是編譯器推斷出來的精確版本。

```ts shipping-v2.ts
// shipping-v2.ts —— satisfies：檢查值，但保留推斷出來的型別
interface ShippingRule {
  label: string;
  fee: number;
  freeOver: number;
}

const shippingTable = {
  standard: { label: '標準', fee: 80, freeOver: 3000 },
  express: { label: '快速', fee: 150, freeOver: 5000 },
  pickup: { label: '超商取貨', fee: 60, freeOver: 1500 },
} satisfies Record<string, ShippingRule>;

// 鍵留住了：從表格本身長出「有哪些運送方式」
type ShippingMethod = keyof typeof shippingTable; // 'standard' | 'express' | 'pickup'

console.log(shippingTable.exprss.fee);

// 值寫錯，錯誤停在寫錯的那一格
const broken = {
  standard: { label: '標準', fee: '80', freeOver: 3000 },
  express: { label: '快速', fee: 150 },
} satisfies Record<string, ShippingRule>;

// 對照：as 斷言只要型別有重疊就放行，缺欄位不會被抓
const asserted = { label: '標準' } as ShippingRule;
console.log(asserted.fee, broken);
```

```text
shipping-v2.ts(17,27): error TS2551: Property 'exprss' does not exist on type '{ standard: { label: string; fee: number; freeOver: number; }; express: { label: string; fee: number; freeOver: number; }; pickup: { label: string; fee: number; freeOver: number; }; }'. Did you mean 'express'?
shipping-v2.ts(21,28): error TS2322: Type 'string' is not assignable to type 'number'.
shipping-v2.ts(22,3): error TS2741: Property 'freeOver' is missing in type '{ label: string; fee: number; }' but required in type 'ShippingRule'.
```

**解析**

- 第 8 到 12 行：加了 `satisfies Record<string, ShippingRule>`，每一格被檢查、鍵也保留。第 15 行的 `ShippingMethod` 是 `'standard' | 'express' | 'pickup'`，由表格本身長出來，我用型別斷言驗證過。
- 第 17 行：打錯運送方式 `exprss` 被擋，而且編譯器還提示「是不是 `express`」。對照寫法一，這正是失守的那一項。
- 第 21、22 行：值寫錯，錯誤直接停在寫錯的那一格：`fee` 是字串（第 21 行）、`express` 缺 `freeOver`（第 22 行）。對照寫法二，錯誤不再等到使用的地方。
- 第 26 行的 `as ShippingRule` 沒有任何錯誤：`{ label: '標準' }` 缺 `fee` 與 `freeOver`，卻被放行，因為斷言只要求兩個型別「有重疊」，不要求完整。`asserted.fee` 的型別是 `number`，實際是 `undefined`。

**易混點：註記、as、satisfies 三者**

- `const x: T = 值`（註記）：檢查值符合 `T`，之後 `x` 的型別就是 `T`，推斷出來的精確資訊丟掉。
- `值 as T`（斷言）：不是檢查，是「我保證它是 `T`」。重疊的就放行，缺欄位也放行；編譯器不再替你把關。
- `值 satisfies T`：檢查值符合 `T`，值的型別保持推斷的精確結果。
- 簡單的判斷：「我要的是檢查，而且之後還想用精確型別」就用 `satisfies`；「我需要把它當成別的型別看」才用註記（寬化）；斷言留給你比編譯器知道得多的邊界，並且集中在少數位置。

## as const

`as const` 是另一件事：叫編譯器把整個字面量當成「常數」推斷。結果是三件事同時發生：屬性變成 `readonly`、字串與數字變成字面量型別（`80` 而不是 `number`）、陣列變成唯讀元組。

```ts shipping-const.ts
// shipping-const.ts —— as const：值變成字面量，陣列變成唯讀
interface MutableRule {
  fee: number;
  carriers: string[];
}

interface ShippingRule {
  label: string;
  fee: number;
  freeOver: number;
  carriers: readonly string[];
}

// 單獨 as const：整張表唯讀，carriers 變成 readonly ['black-cat', 'hct']
const rawTable = {
  standard: { label: '標準', fee: 80, freeOver: 3000, carriers: ['black-cat', 'hct'] },
} as const;

function pickCarrier(rule: MutableRule): string {
  return rule.carriers[0];
}
pickCarrier(rawTable.standard);

// as const satisfies：先確認每格符合 ShippingRule，同時保留字面量
const shippingTable = {
  standard: { label: '標準', fee: 80, freeOver: 3000, carriers: ['black-cat', 'hct'] },
  pickup: { label: '超商取貨', fee: 60, freeOver: 1500, carriers: ['seven'] },
} as const satisfies Record<string, ShippingRule>;

type StandardFee = (typeof shippingTable)['standard']['fee']; // 80
type Carrier = (typeof shippingTable)[keyof typeof shippingTable]['carriers'][number]; // 'black-cat' | 'hct' | 'seven'

shippingTable.standard.fee = 90;

// 只需要「鍵」時不用 as const：物件的鍵本來就是字面量
const looseTable = {
  standard: { fee: 80 },
  express: { fee: 150 },
};
type LooseMethod = keyof typeof looseTable; // 'standard' | 'express'
type LooseFee = (typeof looseTable)['standard']['fee']; // number，不是 80

console.log(shippingTable, looseTable);
```

```text
shipping-const.ts(22,13): error TS2345: Argument of type '{ readonly label: '標準'; readonly fee: 80; readonly freeOver: 3000; readonly carriers: readonly ['black-cat', 'hct']; }' is not assignable to parameter of type 'MutableRule'.
  Types of property 'carriers' are incompatible.
    The type 'readonly ["black-cat", "hct"]' is 'readonly' and cannot be assigned to the mutable type 'string[]'.
shipping-const.ts(33,24): error TS2540: Cannot assign to 'fee' because it is a read-only property.
```

**解析**

- 第 15 到 17 行：單獨 `as const`。`rawTable.standard.carriers` 的型別是 `readonly ['black-cat', 'hct']`。第 22 行把它傳給要求可變陣列 `string[]` 的函式，被擋：唯讀陣列不能指派給可變陣列。
- 第 7 到 12 行的 `ShippingRule` 把 `carriers` 寫成 `readonly string[]`。設定表本來就不該被改，規則型別寫成唯讀才與 `as const` 一致。
- 第 25 到 28 行：`as const satisfies Record<string, ShippingRule>`，同時要「釘死」跟「檢查」，寫法是 `as const satisfies 型別`。
- 第 30、31 行：`as const` 保留了字面量，所以 `StandardFee` 是 `80`，`Carrier` 是 `'black-cat' | 'hct' | 'seven'`。這樣的型別可以拿來做後續衍生，例如只允許填入合法的物流商名稱。
- 第 33 行：表格被 `as const` 變成唯讀，改 `fee` 被擋。
- 第 36 到 41 行：不加 `as const` 的對照。鍵本來就是字面量（`'standard' | 'express'`），不需要 `as const`；值才會被放寬：`fee` 是 `number`，不是 `80`。

所以 `as const` 什麼時候需要：你要「值」是字面量（要把 `80`、`'seven'` 這類值變成型別的一部分）、或要讓陣列變成元組；只需要「鍵」就不需要。

**易混點：as const satisfies 與可變陣列**

如果 `ShippingRule` 把 `carriers` 寫成可變的 `string[]`，`as const satisfies` 並不會報錯，而且推斷結果是可變元組 `['black-cat', 'hct']`，不是 `readonly`。（我用 7.0.2 與 5.9.3 都驗證過，行為相同。）換句話說，在這種寫法下，`as const` 的唯讀效果被 `satisfies` 的目標型別蓋過去了。

- 這是難察覺的不一致：同一個 `as const`，單獨用是 `readonly`，搭配 `satisfies` 目標是可變陣列時又不是。
- 預防：設定表的規則型別一律用 `readonly` 陣列，讓「唯讀」寫在型別裡，而不是仰賴 `as const` 與 `satisfies` 的互動。

## 運費表完整版

把前面接起來，運費計算函式的參數 `ShippingMethod` 完全來自表格。表格多一列，合法的方法就多一個，不需要改別的地方：

```ts shipping.ts
// shipping.ts —— 運費表：satisfies 檢查每一格，型別從表長出來
interface ShippingRule {
  label: string;
  fee: number;
  freeOver: number;
}

const shippingTable = {
  standard: { label: '標準', fee: 80, freeOver: 3000 },
  express: { label: '快速', fee: 150, freeOver: 5000 },
  pickup: { label: '超商取貨', fee: 60, freeOver: 1500 },
} as const satisfies Record<string, ShippingRule>;

type ShippingMethod = keyof typeof shippingTable;

// 執行期也要用到的鍵清單：從表取，不另外手寫第二份
const shippingMethods = Object.keys(shippingTable) as ShippingMethod[];

function calcShipping(method: ShippingMethod, subtotal: number): number {
  const rule = shippingTable[method];
  return subtotal >= rule.freeOver ? 0 : rule.fee;
}

for (const method of shippingMethods) {
  console.log(method, shippingTable[method].label, calcShipping(method, 2990), calcShipping(method, 5200));
}

calcShipping('home', 100);
```

```text
shipping.ts(28,14): error TS2345: Argument of type '"home"' is not assignable to parameter of type '"express" | "pickup" | "standard"'.
```

```bash terminal
node shipping.ts
```

```text
standard 標準 80 0
express 快速 150 0
pickup 超商取貨 0 0
TypeError: Cannot read properties of undefined (reading 'freeOver')
```

**解析**

- 第 12 行用 `as const satisfies`：每格被檢查、鍵與值字面量都保留。第 14 行 `ShippingMethod` 由表格長出來。
- 第 17 行 `Object.keys` 回傳 `string[]`，所以要用 `as ShippingMethod[]` 斷言。這是少數合理的斷言：`Object.keys` 在型別層沒辦法保證回傳的就是這些鍵（物件可能有額外的屬性）；斷言的來源是你剛宣告的表格本身，風險可控。比起另外手寫一份清單、與表格各管各的，從表格取更不容易不同步。
- 第 28 行傳 `'home'` 被擋，訊息列出三個合法的值。
- 執行結果的前三行是各種運送方式在小計 2990 與 5200 時的運費。最後一行的 `TypeError` 是第 28 行：型別錯誤沒有阻止 `node`，執行時 `shippingTable['home']` 是 `undefined`，讀 `.freeOver` 時炸。

## 以清單決定鍵

上面是「表格在前，鍵從表格長出來」。如果鍵本來就由別處決定，例如運送方式清單同時要給下拉選單、API 驗證用，就換成「清單在前，表格要補齊」：

```ts shipping-keys.ts
// shipping-keys.ts —— 鍵由別處決定時：清單在前，表格要補齊
interface ShippingRule {
  label: string;
  fee: number;
  freeOver: number;
}

// 運送方式清單同時要給下拉選單、API 驗證使用
const shippingMethods = ['standard', 'express', 'pickup'] as const;
type ShippingMethod = (typeof shippingMethods)[number]; // 'standard' | 'express' | 'pickup'

// 表格必須涵蓋清單裡的每一種；少一個就報錯，多一個也報錯
const shippingTable = {
  standard: { label: '標準', fee: 80, freeOver: 3000 },
  express: { label: '快速', fee: 150, freeOver: 5000 },
} as const satisfies Record<ShippingMethod, ShippingRule>;

const extraTable = {
  standard: { label: '標準', fee: 80, freeOver: 3000 },
  express: { label: '快速', fee: 150, freeOver: 5000 },
  pickup: { label: '超商取貨', fee: 60, freeOver: 1500 },
  home: { label: '宅配', fee: 120, freeOver: 4000 },
} as const satisfies Record<ShippingMethod, ShippingRule>;

console.log(shippingTable, extraTable);
```

```text
shipping-keys.ts(16,12): error TS2741: Property 'pickup' is missing in type '{ readonly standard: { readonly label: '標準'; readonly fee: 80; readonly freeOver: 3000; }; readonly express: { readonly label: '快速'; readonly fee: 150; readonly freeOver: 5000; }; }' but required in type 'Record<"express" | "pickup" | "standard", ShippingRule>'.
shipping-keys.ts(22,3): error TS2353: Object literal may only specify known properties, and 'home' does not exist in type 'Record<"express" | "pickup" | "standard", ShippingRule>'.
```

**解析**

- 第 9 到 10 行：用 `as const` 的陣列當作清單，`(typeof shippingMethods)[number]` 取出元素聯合。這是基礎篇「把常數與型別放在同一處」的做法。
- `satisfies Record<ShippingMethod, ShippingRule>` 要求鍵剛好是清單的每一個：少一個（第 16 行缺 `pickup`）報錯；多一個（第 22 行多 `home`）也報錯。
- 兩個方向保護的是不同的事：表格在前，保證「函式只能收表格有的方法」；清單在前，保證「表格涵蓋清單的全部」。

**怎麼選：satisfies 與 as const**

- 設定表、查表資料、路由表、狀態與文字的對照：`as const satisfies`。你要「欄位對」跟「鍵與字面量被保留」。
- 只有「鍵」需要被保留：單獨 `satisfies` 就夠，不要加 `as const` 把值也變成唯讀字面量。
- 鍵由別的來源決定（API 的列舉、下拉選單的清單）：清單 `as const`，表格 `satisfies Record<那個聯合, 規則>`。
- 需要 `Object.keys` 的鍵清單：從表格取，加一個局部的 `as`，不要另外維護一份。
- 資料來自外部（API、使用者輸入）：`satisfies` 只是編譯期的檢查，不會驗證執行期資料；那是 {% post_link typescript-7-production 上線與驗證 %} 的工作。

# 怎麼選：型別運算停損線

前六章的工具在什麼情況下該停手、型別運算的結果什麼時候不能當成資料是否正確的保證，以及這些工具接回 OrderDesk 之後長什麼樣。

## 型別運算的判斷流程

前面幾章每個工具都有它正當的位置，也都有被過度使用的樣子。寫任何一個比 `Pick` 更複雜的型別之前，依序問五個問題：

{% mermaid graph TB %}
S["想寫一個型別運算"]
S --> Q1["這個型別必須跟別的型別一起變嗎？"]
Q1 -->|"不必"| H1["手寫具體型別或 interface"]
Q1 -->|"必須"| Q2["一個內建工具型別或一個型別參數能解嗎？"]
Q2 -->|"能"| U1["用最簡單的那個<br/>Pick、keyof、泛型"]
Q2 -->|"不能"| Q3["隊友讀得懂 hover 與錯誤訊息嗎？"]
Q3 -->|"讀不懂"| H2["拆成有名字的小型別，或手寫"]
Q3 -->|"讀得懂"| Q4["它是在替執行期驗證做事嗎？"]
Q4 -->|"是"| P["停：資料驗證在執行期做<br/>見上線與驗證"]
Q4 -->|"否"| U2["可以用<br/>旁邊放一個型別測試"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef miss fill:#f8d7da,stroke:#842029,color:#842029
classDef warn fill:#fff3cd,stroke:#997404,color:#664d03
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class S,Q1,Q2,Q3,Q4 base
class U1,U2 hit
class H1,H2 warn
class P miss
{% endmermaid %}

**解析**

- 第一個問題擋掉最多：前面三章的例子裡，「必須一起變」的只有 `StatusLabels`、事件資料、`Order` 的欄位對照；其餘手寫反而更清楚。
- 第二個問題的意思是：能用 `Pick`、`keyof`、一個型別參數解決的，不要上條件型別。越往後的工具越強，也越難讀。
- 第三個問題的標準是具體的：在編輯器裡把滑鼠移到型別上，展開出來的結果你能不能一眼看懂；出錯時訊息有沒有指到你寫的那一行。
- 第四個問題是整章的核心，下面兩節專講。

## 遞迴路徑型別的取捨

「用字串路徑取值，而且打字時有提示」聽起來很實用：`getByPath(order, 'items.0.sku')`。它可以用遞迴的 template literal type 寫出來：

```ts stop-paths.ts
// stop-paths.ts —— 想做到「用字串路徑取值，而且有提示」的遞迴型別
import type { Order } from './domain';

type Paths<T> = T extends readonly (infer U)[]
  ? `${number}` | `${number}.${Paths<U>}`
  : T extends object
    ? { [K in keyof T & string]: K | `${K}.${Paths<T[K]>}` }[keyof T & string]
    : never;

type OrderPath = Paths<Order>;

declare function getByPath<P extends OrderPath>(order: Order, path: P): unknown;

declare const order: Order;
getByPath(order, 'items.0.sku');

// 看看這個型別長什麼樣
const probe: OrderPath = 'items.0.skuu';

// 替代：一個 selector 函式，提示與回傳型別都是現成的
function pluck<R>(order: Order, select: (order: Order) => R): R {
  return select(order);
}
const sku = pluck(order, (o) => o.items[0].sku);
const typoSku = pluck(order, (o) => o.items[0].skuu);
console.log(probe, sku, typoSku);
```

```text
stop-paths.ts(18,7): error TS2322: Type '"items.0.skuu"' is not assignable to type '"coupon" | "coupon.code" | "coupon.percentOff" | "discount" | "id" | "items" | "note" | "payment" | "payment.kind" | "payment.paidAt" | "payment.reason" | "status" | `items.${number}` | `items.${number}.name` | `items.${number}.price` | `items.${number}.qty` | `items.${number}.sku`'.
stop-paths.ts(25,48): error TS2551: Property 'skuu' does not exist on type 'OrderItem'. Did you mean 'sku'?
```

**解析**

- 第 4 到 8 行的 `Paths` 做得到：遞迴走訪物件與陣列，產生所有點分路徑。第 15 行 `getByPath(order, 'items.0.sku')` 通過。
- 錯誤訊息是它的代價。第 18 行故意拼錯，訊息把整個聯合攤開，是十七個字串。物件再深、欄位再多，這串只會更長；你要在這串裡找到 `skuu` 哪裡錯，反而更累。
- `getByPath` 的回傳型別是 `unknown`。提示做出來了，取到的值還是沒有型別；要讓它回傳 `sku` 的型別，還得再寫一個遞迴型別，沿著路徑一層一層往下查。工作量繼續往上加。
- 路徑裡的 `${number}` 讓 `items.99.sku` 也合法，不管陣列真正有幾筆；型別沒有辦法替你數資料。
- 替代方案是第 21 到 25 行的 `pluck`：傳一個 selector 函式 `(o) => o.items[0].sku`。提示、跳到定義、重新命名、回傳型別全是編輯器現成的功能，而且拼錯 `skuu`（第 25 行）會得到一般的錯誤訊息，還會提示「是不是 `sku`」。這份程式一行型別運算都沒有。

我也量了這個遞迴型別的成本，用 `--extendedDiagnostics` 看型別實例化次數：

```bash terminal
tsc --noEmit --extendedDiagnostics
```

```text
--- stop-light.ts
Instantiations:  34592
Check time:     0.357s
--- stop-heavy.ts
Instantiations:  35253
Check time:     0.290s
```

- 第一組是只有 `pluck` 的版本、第二組是加了 `Paths` 與 `getByPath` 的版本。差不到七百次實例化，檢查時間在我的機器上差距小於量測的雜訊（兩次連跑，次序還會反過來）。
- 所以對 `Order` 這個大小的型別，編譯效能不是問題。停損的理由是可讀性、錯誤訊息、與維護成本，不是速度。型別深度一旦大很多，或者再加上聯合相乘，成本才會變成問題；那時要重新量，不要憑感覺。

## 停損規則

把上面的判斷收成幾條可以在審查時直接引用的規則：

- 條件型別的巢狀最多兩層。第三層就停：拆成有名字的小型別，每一個單獨看得懂。
- 遞迴型別預設不寫。要寫的時候，要有「手寫的方案明顯更糟」的具體理由，而不是「這樣很酷」。
- 衍生型別超過兩層（`Omit<Pick<…>, …> & …`）：手寫一個 `interface`，需要同步的部分用 `Pick` 加 `extends`。
- 凡是不是一眼看懂的型別運算，旁邊放一個型別測試（第五章的 `Equal`、`Expect`）。型別測試不會讓型別變簡單，但會讓下一個改它的人知道有沒有改壞。
- 簽名嚴格、實作可以有斷言：斷言要收斂在一兩個函式裡，不要流到呼叫端，也不要散在各處。
- 對外的公開邊界（匯出的函式、API 合約）的型別，寧可手寫、標明，不要靠推斷。型別運算用在內部組裝，不是用在對外的第一線。
- 錯誤訊息超過一頁、或隊友看不懂就要問：問題通常在型別設計，不在隊友。

## 型別不是驗證

這一篇所有型別運算，共同的前提是：型別只存在於編譯期。它能保證「你寫的程式彼此一致」，不能保證「進來的資料是對的」。

回頭看前面看過的幾個位置：

- `parseJson<Order>(raw)`（第二章）：`<Order>` 是宣稱，不是檢查。執行時資料不對，型別一點反應都沒有。
- `ApiResult<Order>`（第一章）：型別說 `data` 是 `Order`；伺服器真的回了什麼，型別管不到。
- `as const satisfies`（第六章）：檢查的是你寫在程式裡的字面量，不是執行時從資料庫讀進來的設定。
- 品牌型別 `Twd`（第二章）：保證你不會「寫成」把分當元傳；金流的回應數字本身有沒有錯，品牌型別不知道。
- 衍生型別（第三章）：`Pick`、`Partial` 讓程式碼彼此同步；使用者表單送出時是否真的只有那幾個欄位，是伺服器要驗證的事。

所以處理外部資料的順序是：先在邊界做執行期驗證（把 `unknown` 變成你認得的資料），驗證通過之後，才讓前面這些型別接手。驗證函式怎麼寫、怎麼讓它產生型別、錯誤怎麼回報，放在 {% post_link typescript-7-production 上線與驗證 %}。

{% note warning %}
**型別運算越精準，越容易讓人誤以為資料已經被檢查過**
條件型別、泛型約束、字面量型別看起來「嚴謹」，但它們都不會在執行時跑。看到一個精準的型別，不要推論出「這份資料是對的」；要問的是「這份資料進來時有沒有經過驗證」。
{% endnote %}

## 回到 OrderDesk：把前面接成一份

把第二篇的工具接成一份能跑的 `orderdesk-api.ts`：共用的回應型別、泛型的 `ok` 與 `fail`、衍生的修改型別與狀態文字、`satisfies` 的運費表、從 API 函式取出型別。資料模型與回應型別用本篇開頭的 `domain.ts` 與 `api-types.ts`。

```ts orderdesk-api.ts
// orderdesk-api.ts —— 第二篇接成一份：泛型回應、衍生型別、運費表
import type { Order, OrderStatus } from './domain';
import type { ApiResult, Page } from './api-types';

// 泛型回應：ok / fail 各一個，T 由資料推斷
const ok = <T>(data: T): ApiResult<T> => ({ ok: true, data });
const fail = (code: string, message: string): ApiResult<never> => ({ ok: false, error: { code, message } });

function paginate<T>(items: readonly T[], page: number, size: number): Page<T> {
  return { items: items.slice((page - 1) * size, page * size), total: items.length, page };
}

// 運費表：satisfies 檢查每一格，型別從表長出來
interface ShippingRule {
  label: string;
  fee: number;
  freeOver: number;
}
const shippingTable = {
  standard: { label: '標準', fee: 80, freeOver: 3000 },
  express: { label: '快速', fee: 150, freeOver: 5000 },
} as const satisfies Record<string, ShippingRule>;
type ShippingMethod = keyof typeof shippingTable;

// 衍生型別：修改訂單只開放三個欄位；狀態文字每個狀態都要有
type OrderPatch = Partial<Pick<Order, 'status' | 'note' | 'coupon'>>;
const statusLabels: Record<OrderStatus, string> = {
  draft: '草稿',
  placed: '已下單',
  shipped: '已出貨',
  cancelled: '已取消',
};

const orders: readonly Order[] = [
  {
    id: 'A1001',
    status: 'placed',
    payment: { kind: 'paid', paidAt: '2026-11-29' },
    discount: 100,
    items: [
      { sku: 'KB-87', name: '機械鍵盤', price: 2990, qty: 1 },
      { sku: 'MS-02', name: '無線滑鼠', price: 890, qty: 2 },
    ],
  },
  {
    id: 'A1002',
    status: 'placed',
    payment: { kind: 'failed', reason: '卡片餘額不足' },
    discount: 0,
    items: [{ sku: 'HD-10', name: '耳機', price: 1290, qty: 1 }],
  },
  {
    id: 'A1003',
    status: 'draft',
    payment: { kind: 'pending' },
    discount: 0,
    items: [{ sku: 'CB-01', name: '充電線', price: 290, qty: 3 }],
  },
];

// 三支「API」：回傳型別是對外的合約
async function fetchOrder(id: string): Promise<ApiResult<Order>> {
  const found = orders.find((order) => order.id === id);
  return found ? ok(found) : fail('NOT_FOUND', `查無訂單 ${id}`);
}

async function listOrders(page: number): Promise<ApiResult<Page<Order>>> {
  return ok(paginate(orders, page, 2));
}

async function patchOrder(id: string, patch: OrderPatch): Promise<ApiResult<Order>> {
  const found = orders.find((order) => order.id === id);
  return found ? ok({ ...found, ...patch }) : fail('NOT_FOUND', `查無訂單 ${id}`);
}

// 從函式型別取出成功分支的資料型別
type DataOf<R> = R extends { ok: true; data: infer D } ? D : never;
type ApiData<F extends (...args: never[]) => Promise<unknown>> = DataOf<Awaited<ReturnType<F>>>;
type OrderListData = ApiData<typeof listOrders>; // Page<Order>

// 泛型：失敗就丟錯，成功回 T；T 從 Promise<ApiResult<T>> 推斷
async function expectData<T>(pending: Promise<ApiResult<T>>): Promise<T> {
  const result = await pending;
  if (!result.ok) throw new Error(`${result.error.code}: ${result.error.message}`);
  return result.data;
}

function subtotalOf(order: Order): number {
  return order.items.reduce((sum, item) => sum + item.price * item.qty, 0);
}

function calcShipping(method: ShippingMethod, subtotal: number): number {
  const rule = shippingTable[method];
  return subtotal >= rule.freeOver ? 0 : rule.fee;
}

const firstPage: OrderListData = await expectData(listOrders(1));
for (const order of firstPage.items) {
  const subtotal = subtotalOf(order);
  console.log(order.id, statusLabels[order.status], '應付', subtotal + calcShipping('standard', subtotal) - order.discount);
}
console.log('共', firstPage.total, '筆，第', firstPage.page, '頁');

const shipped = await expectData(patchOrder('A1001', { status: 'shipped', note: '請放管理室' }));
console.log(shipped.id, statusLabels[shipped.status], shipped.note);

try {
  await expectData(fetchOrder('A9999'));
} catch (error) {
  console.log(error instanceof Error ? error.message : error);
}
```

```bash terminal
tsc --noEmit
node orderdesk-api.ts
```

`tsc` 零錯誤輸出，`node` 的結果：

```text
A1001 已下單 應付 4670
A1002 已下單 應付 1370
共 3 筆，第 1 頁
A1001 已出貨 請放管理室
NOT_FOUND: 查無訂單 A9999
```

**解析**

- 回應型別（第一章、第二章）：`ApiResult<T>` 與 `Page<T>` 各寫一次，`ok` 的 `T` 由資料推斷，`fail` 回 `ApiResult<never>` 可以放進任何成功型別的位置。
- 衍生型別（第三章）：`OrderPatch` 是 `Partial<Pick<Order, ...>>`，只開放三個欄位可改，而且是白名單；`statusLabels` 的型別是 `Record<OrderStatus, string>`，新增狀態時這裡會報錯。
- 運費表（第六章）：`as const satisfies` 檢查每一格，`ShippingMethod` 由表格長出來，`calcShipping` 的第一個參數只能是表裡有的方法。
- 從函式取型別（第四章）：`OrderListData` 是 `ApiData<typeof listOrders>`，也就是 `Page<Order>`；`firstPage` 的標註直接引用它，之後 `listOrders` 的合約改了，這裡跟著變。
- 泛型的推斷（第二章）：`expectData<T>` 的 `T` 從 `Promise<ApiResult<T>>` 推斷，呼叫端不用寫型別參數，三次呼叫各得到 `Page<Order>`、`Order`、`Order`。
- 輸出的前兩行是 A1001 與 A1002（第一頁兩筆）的應付金額，與基礎篇 `orderdesk.ts` 的 4670 與 1370 一致；A1002 的付款狀態仍是 `failed`，這份程式沒有用到付款狀態，那是基礎篇 `nextStep` 的工作。
- 這份檔案裡沒有出現巢狀條件型別、遞迴型別、也沒有 template literal；狀態事件（第五章）因為篇幅分開放在 `status-events.ts`。工具是一個一個放在它該放的位置，而不是全部都用上。

這一篇 OrderDesk 的型別都還在同一個資料夾裡。當檔案變多、要拆成共用型別套件與多個應用，涉及 `import type`、多專案與宣告輸出，放在 {% post_link typescript-7-projects 專案組織 %}。本篇用到的 `strict`、`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes` 這些旗標，以及 7.0 的預設值，在 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %} 查。

# 專有名詞中英對照

前面各章出現的英文術語，中文怎麼說。

## 為什麼 OrderDesk 需要型別參數

- 型別參數（type parameter）：`ApiResult<T>` 裡的 `T`，一個等著被填的型別
- 型別引數（type argument）：填進型別參數的實際型別，`ApiResult<Order>` 裡的 `Order`
- 泛型（generics）：帶有型別參數的函式與型別的總稱
- 實例化（instantiation）：把型別引數填進泛型，得到一個具體型別
- 型別別名（type alias）：用 `type` 替型別取名字
- 判別聯合（discriminated union）：用同一個欄位區分成員的聯合，例如 `ok`

## 泛型函式與泛型型別

- 推斷（inference）：編譯器從引數或回傳位置反推型別參數
- 推斷來源（inference site）：參數裡能讓編譯器反推型別參數的位置
- 約束（constraint）：用 `extends` 限制型別參數至少要有的形狀
- 預設型別參數（default type parameter）：`T = unknown` 這種寫法
- `NoInfer`：內建型別，讓某個位置只負責檢查、不參與推斷
- 過度標註（over-annotation）：手寫了編譯器本來就知道的型別
- 型別擦除（type erasure）：編譯後型別全部消失，執行期沒有型別參數
- 品牌型別（branded type）：用標記屬性讓底層相同的型別彼此不相容
- 型別斷言（type assertion）：`as` 寫法，由你保證而非編譯器檢查
- 型別守衛（type guard）：`value is T` 形式的回傳型別
- 倉庫（repository）：集中存取某種資料的物件，本篇用記憶體版示範

## keyof、索引存取、查找型別

- 鍵聯合（`keyof`）：物件型別所有屬性名稱組成的聯合
- 索引存取型別（indexed access type）：`Order['status']`，查某個屬性的型別
- 查找型別（lookup type）：索引存取型別的另一個常見說法
- 工具型別（utility types）：`Pick`、`Omit`、`Partial`、`Record` 等內建型別
- 白名單與黑名單：`Pick` 列出要留的、`Omit` 列出要丟的
- 索引簽名（index signature）：`Record<string, V>` 這種任意鍵的物件型別
- 唯讀（readonly）：屬性或陣列不能被改的修飾

## 條件型別與 infer

- 條件型別（conditional type）：`T extends U ? X : Y`
- 推斷變數（`infer`）：在條件型別的 `extends` 右邊宣告待推斷的型別
- 分配式條件型別（distributive conditional type）：裸型別參數遇到聯合時，逐一成員運算再合併
- 裸型別參數（naked type parameter）：沒有被 `[]` 或其他型別包住的 `T`
- `Extract`、`Exclude`、`ReturnType`、`Parameters`、`Awaited`：內建的條件型別
- 懸而未決的條件型別（deferred conditional type）：型別參數未定、無法決定走哪個分支
- 逆變（contravariance）：函式參數位置的型別方向，`never[]` 能涵蓋所有參數列的原因

## Mapped 與 Template Literal

- 映射型別（mapped type）：`{ [K in 聯合]: 值 }`，對每個成員產生一個屬性
- 同形映射（homomorphic mapped type）：以 `keyof T` 走訪，保留原有的 `readonly` 與 `?`
- 鍵重新映射（key remapping）：`as` 後接新鍵名
- 修飾符（modifier）：`readonly`、`?`，以及 `-readonly`、`-?` 拿掉它們
- 模板字面量型別（template literal type）：在型別層使用字串模板
- 字串工具型別（string manipulation types）：`Capitalize`、`Uppercase`、`Lowercase`、`Uncapitalize`
- 型別測試（type test）：用 `Equal` 與 `Expect` 在編譯期斷言兩個型別相同
- 事件匯流排（event bus）：登記處理函式、發出事件的最小機制

## satisfies 與 as const

- `satisfies`：檢查值符合某個型別，但不改變值的推斷型別
- 常數斷言（const assertion）：`as const`，屬性唯讀、值為字面量、陣列為元組
- 字面量型別（literal type）：型別就是那個值本身，例如 `80`、`'seven'`
- 元組（tuple）：長度與每個位置型別都固定的陣列型別
- 型別註記（type annotation）：手寫的 `: 型別`，會取代推斷結果
- 拓寬（widening）：推斷時把字面量放寬成 `string`、`number`

## 怎麼選：型別運算停損線

- 停損線（stop line）：決定型別運算做到哪裡停手的判斷標準
- 遞迴型別（recursive type）：型別定義裡引用自己
- 型別實例化次數（instantiations）：`--extendedDiagnostics` 回報的型別運算量
- 執行期驗證（runtime validation）：資料進來時真正檢查它的形狀
- 資料邊界（data boundary）：外部資料進入程式的位置，如 API 回應與表單輸入
