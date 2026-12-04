---
title: 'TypeScript 7.0.2 React 應用：Props、Hooks、Events 與 Discriminated Unions'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
  - React
date: 2027-01-08 12:00:00
updated: 2026-11-29 18:00:00
---

![](assets/images/banner/typescript.png)

TypeScript 7 系列的 React 慣用語篇：把基礎篇的 `Order`／`PaymentStatus`，以及上線篇的 `safeParse`／`Result`／`OrderId`，接到 React 19 的 props、hooks、事件與條件渲染。閱讀順序：為什麼 Order 進 React 還會痛 → Props 與 readonly → Hooks 型別 → Events 與表單 → Discriminated Unions 在 JSX → 邊界組裝 → 名詞。

<!-- more -->

本系列主線：{% post_link typescript-7-foundations 基礎 %} → {% post_link typescript-7-typesystem 型別系統進階 %} → {% post_link typescript-7-projects 專案組織 %} → {% post_link typescript-7-production 上線與驗證 %} → {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。框架分支本篇是 React；同一份 schema 的另一入口見 {% post_link typescript-7-angular-idioms Angular 慣用語 %}。

本篇鎖定 TypeScript 7.0.2 與 React 19（`@types/react` 走 React 19 型別）。共用領域型別一律放在不依賴框架的檔案，元件端用 `import type { Order } from './order-model'` 引入。驗證與品牌建構仍在邊界完成，元件拿到的永遠是已經通過檢查的值。

{% note info %}
**範例怎麼讀**
有檔名的程式碼區塊可存成同名檔案，放進一個已安裝 `react`、`react-dom`、`@types/react`（19.x）與 TypeScript 的專案，用 `tsc --noEmit` 檢查。文中以註解標出的型別錯誤，錯誤代碼（如 TS2741）與措辭以你專案實際的 `tsc` 輸出為準。執行期行為用瀏覽器 DevTools 的 Console 與 Elements 對照。
{% endnote %}

# 為什麼 Order 進 React 還會痛

基礎篇的 `Order` 型別已經正確，為什麼一接到 React 元件、事件與 `fetch`，型別保證又會漏掉；以及漏掉的三個入口各該在哪一層補。

## OrderDesk 列表頁：型別對了、畫面卻鬆了

OrderDesk 後台要做訂單列表。領域層已經有 {% post_link typescript-7-foundations 基礎 %} 定好的模型：`Order`、`OrderItem`、`PaymentStatus`（判別聯合）、`OrderStatus`。上線篇又補了入口的 `safeParse`、失敗用 `Result`、路由用的品牌 `OrderId`。

把這些接到 React 時，常見的第一版會長成這樣：元件 props 寫成 `any`、表單欄位直接當狀態、API 回應用斷言當成 `Order[]`。編譯器幾乎不抱怨，畫面卻會在執行期炸掉。

```tsx OrderList-pain.tsx
// OrderList-pain.tsx —— 痛點版：型別在邊界消失
import { useEffect, useState } from 'react';

// 錯：props 用 any，呼叫端傳什麼都過
function OrderCard(props: any) {
  // 錯：在元件裡改 props（執行期真的改得到；型別也沒擋）
  props.order.status = 'shipped';
  return (
    <article>
      <h2>{props.order.id}</h2>
      <p>{props.order.payment.paidAt}</p>
    </article>
  );
}

export function OrderListPain() {
  const [orders, setOrders] = useState([]);
  const [note, setNote] = useState('');

  useEffect(() => {
    void (async () => {
      const res = await fetch('/api/orders');
      const json = await res.json();
      // 錯：json 實際是 unknown／any；斷言把髒資料整包放進 state
      setOrders(json as any);
    })();
  }, []);

  function onNoteChange(e: any) {
    // 錯：事件 value 永遠是 string；這裡連 e 都是 any
    setNote(e.target.value);
  }

  return (
    <section>
      <input value={note} onChange={onNoteChange} />
      {orders.map((order: any) => (
        <OrderCard key={order.id} order={order} />
      ))}
    </section>
  );
}
```

**解析**

- `OrderCard(props: any)`：基礎篇辛苦建好的 `Order` 在元件邊界被關掉。`payment.paidAt` 在 `kind: 'pending'` 時根本不存在，編譯器不會提醒，畫面卻可能印出 `undefined`。
- `props.order.status = 'shipped'`：React 慣例是 props 唯讀；TypeScript 若 props 型別沒標 `readonly`／沒把 `Order` 當不可變輸入，這行常常過得了編譯，卻破壞父層 state。
- `useState([])`：推斷成 `never[]`（或在寬鬆設定下變成鬆散陣列）。之後 `setOrders(json as any)` 用斷言把問題藏起來。
- `res.json()`：在嚴格的 DOM 型別下接近 `any`／`unknown`。沒有 {% post_link typescript-7-production 上線與驗證 %} 的 `parse`，型別名字叫 `Order` 也不代表內容是 `Order`。
- `e: any`／`e.target.value`：表單值是字串。你若把字串直接塞進 `OrderStatus` 或數字欄位，編譯期可能安靜，執行期才爆。

{% mermaid graph TB %}
API["fetch /api/orders<br/>json 是 unknown"] --> CAST["as Order[] 斷言"]
CAST --> STATE["useState 裡的 orders"]
STATE --> CARD["OrderCard props: any"]
FORM["input onChange<br/>value: string"] --> STATUS["直接當 OrderStatus？"]
CARD --> UI["畫面：paidAt 可能 undefined"]
STATUS --> UI

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class API,FORM base
class CAST,CARD,STATUS bad
class STATE limit
class UI hit
{% endmermaid %}

這張圖要看的是箭頭怎麼走：問題不是出在哪個元件寫得不好，而是 `unknown` 在 `fetch` 那一步就被 `as` 變成了「看起來是 `Order`」的東西，接著 `any` 的 props 又把後面所有檢查關掉。型別資訊一旦在某一層被抹掉，下游元件再嚴格也沒有用：編譯器只能檢查你告訴它的事。

這也解釋了為什麼 `any` 是「傳染」的：`props: any` 的元件，裡面任何屬性存取都是 `any`；把 `any` 值傳給下一個元件，下一個元件的 props 型別即使寫得很嚴格，這次呼叫也不會報錯，因為 `any` 可以賦值給任何型別。要堵住它，不是在每個元件加強檢查，而是在 `any` 進來的那個入口收口。

## 三個痛點對應三層邊界

Order 進 React 之後，型別保證不是「自動跟著 JSX 走」，而是要你在三個入口各補一次：

- props 邊界：元件輸入是物件型別。用明確的 props 型別（含 `readonly`、callback 簽名），不要 `any`。
- 事件／表單邊界：DOM 給你的是字串與事件物件。用 `ChangeEvent`／`FormEvent` 標事件；字串進領域型別前走 `safeParse` 或守衛，回傳 `Result`。
- 資料抓取邊界：`fetch` + `json()` 是 `unknown`。parse 放在抓取函式裡，元件 state 只收驗證過的 `Order`／`Order[]`。

基礎篇預告過：`order-model.ts` 不依賴框架。本篇所有元件都 `import type` 那份模型；驗證邏輯 `import` 上線篇的 schema／`Result`／`OrderId`。Angular 篇會吃同一份，只是邊界掛在 service 與路由，不是 hooks。

{% note warning %}
**不要用「元件裡再 as 一次」當解法**
斷言只是告訴編譯器「相信我」。React 列表多渲染幾次、多一個選填欄位漏寫，斷言不會幫你擋。邊界 parse 一次，往下用型別傳遞，比在每個 JSX 分支補 `as` 便宜且安全。
{% endnote %}

## TypeScript 怎麼檢查 JSX

JSX 不是字串模板。編譯後 `<OrderCard order={o} onMarkPaid={f} />` 就是對函式 `OrderCard` 的一次呼叫，屬性組成的物件是第一個參數。所以「props 型別」就是「元件函式第一個參數的型別」，檢查規則與一般函式呼叫相同：缺必填欄位、多餘欄位（過量屬性檢查，基礎篇講過）、型別不符，都會在呼叫端報錯。這個觀點能解釋本篇後面幾乎所有現象。

先把檢查所依賴的設定看清楚：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

- `jsx: react-jsx`：採用自動 JSX runtime，編譯結果呼叫 `react/jsx-runtime`，檔案裡不必再 `import React`。這個設定也決定 TypeScript 去哪裡找 JSX 的型別。
- `strict: true`：本篇所有「`useState([])` 推成 `never[]`」「`null` 初始值推成 `null`」的現象，前提都是 `strictNullChecks` 開著。關掉它，這些痛點會變安靜，問題卻還在。
- `noEmit: true`：實務上由 Vite 之類的建置工具負責轉譯，`tsc` 只當檢查器。

呼叫端的三種典型錯誤：

```tsx call-errors.tsx
// call-errors.tsx —— 同一個 OrderCard，三種錯誤的呼叫方式
import { OrderCard } from './OrderCard';
import type { Order } from './order-model';

declare const order: Order;

export function CallErrors() {
  return (
    <>
      {/* 缺必填屬性 onMarkPaid → TS2741 */}
      <OrderCard order={order} />

      {/* 型別不符：order 要的是 Order，不是 string → TS2322 */}
      <OrderCard order="A1001" onMarkPaid={() => {}} />

      {/* 多餘屬性 color → TS2322（過量屬性檢查，訊息提到 IntrinsicAttributes） */}
      <OrderCard order={order} onMarkPaid={() => {}} color="red" />

      {/* 正確；key 能傳是因為 key 屬於每個元件都接受的 IntrinsicAttributes */}
      <OrderCard key={order.id} order={order} onMarkPaid={() => {}} />
    </>
  );
}
```

**解析**

- 第三種錯誤的訊息裡會出現 `IntrinsicAttributes & OrderCardProps`。`IntrinsicAttributes` 是 JSX 型別裡「所有元件都額外接受」的屬性集合，目前只有 `key`。這解釋了為什麼 `key` 不用寫進你的 props 型別，卻能照樣傳。
- `@types/react` 19 移除了全域的 `JSX` 命名空間，改成 `React.JSX`。舊程式碼裡寫 `JSX.Element` 若報「找不到命名空間」，改成 `import type { JSX } from 'react'` 或直接用 `ReactNode`、`ReactElement`。
- 元件的回傳型別通常不必標。要標時用 `ReactNode`（TypeScript 5.1 起，函式元件可以回傳 `ReactNode`，不再限定 `JSX.Element | null`）。標成 `JSX.Element` 反而讓你寫不出 `return null` 以外的條件回傳。

## 本篇會用到的共用模型

後面各章重複引用同一組形狀。先定框架無關的 `order-model.ts`（對齊基礎篇完整模型，付款用判別聯合）：

```ts order-model.ts
// order-model.ts —— 框架無關；React / Angular 都 import type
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

export type PaymentStatus = PendingPayment | PaidPayment | RefundedPayment | FailedPayment;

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
  throw new Error(`未處理的值：${JSON.stringify(value)}`);
}

export function calcPayable(order: Order): number {
  const subtotal = order.items.reduce((sum, item) => sum + item.price * item.qty, 0);
  const shipping = subtotal >= 3000 ? 0 : 80;
  return subtotal + shipping - order.discount;
}
```

上線篇的 `Result` 與 `OrderId` 精簡版（元件與路由會用到）：

```ts result.ts
// result.ts —— 預期內失敗放進型別（上線篇同一套）
export type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

export const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });
```

```ts order-id.ts
// order-id.ts —— 品牌型別：裸字串不能直接當 OrderId
import { err, ok, type Result } from './result';

declare const brand: unique symbol;
export type Brand<T, B extends string> = T & { readonly [brand]: B };
export type OrderId = Brand<string, 'OrderId'>;

export function parseOrderId(raw: string): Result<OrderId, string> {
  return /^A\d{4,}$/.test(raw) ? ok(raw as OrderId) : err(`不是合法的訂單編號：${raw}`);
}
```

回到 OrderDesk：痛點已經定位。下一章先把 props 邊界收緊——這是列表元件每天都會碰到的第一層。

# Props 與 readonly

`OrderCard` 的 props 該怎麼寫，才會讓呼叫端傳錯欄位就失敗、callback 簽名清楚，以及 React 19 的 `ref` 當普通 prop 時型別怎麼標。

## 錯／勉強／正確：同一張 OrderCard

```tsx OrderCard-wrong.tsx
// OrderCard-wrong.tsx —— 錯：any；勉強：鬆散物件
import type { Order } from './order-model';

// 錯
export function OrderCardAny(props: any) {
  return <p>{props.order.payment.paidAt}</p>;
}

// 勉強：有物件形狀，但沒有 readonly、callback 也沒約束
type LooseProps = {
  order: Order;
  onMarkPaid: Function;
};

export function OrderCardLoose({ order, onMarkPaid }: LooseProps) {
  order.status = 'shipped';
  onMarkPaid(123);
  return <p>{order.id}</p>;
}
```

```tsx OrderCard.tsx
// OrderCard.tsx —— 正確：明確 props + readonly + callback 簽名
import type { Order } from './order-model';
import { calcPayable } from './order-model';

export type OrderCardProps = {
  readonly order: Order;
  readonly onMarkPaid: (orderId: string) => void;
};

export function OrderCard({ order, onMarkPaid }: OrderCardProps) {
  const payable = calcPayable(order);
  return (
    <article>
      <h2>{order.id}</h2>
      <p>應付 NT$ {payable}</p>
      <button type="button" onClick={() => onMarkPaid(order.id)}>
        標記已付款
      </button>
    </article>
  );
}
```

**解析**

- `any`：關掉檢查。`paidAt` 在 pending 訂單上不存在，錯用也不報。
- `Function`：接受任何函式。`onMarkPaid(123)` 編譯通過，執行期父層卻可能解構字串 id。
- 正確版把 callback 寫成 `(orderId: string) => void`：參數個數與型別成為合約。父層若寫成 `(order: Order) => ...`，參數位置對不上時會在呼叫端或定義端暴露。
- `readonly order`：阻止 `props.order = ...` 這種重指派。它不自動讓 `order` 內部所有欄位變唯讀；那是 `Order` 本身欄位有沒有標 `readonly` 的事。

## readonly props 擋什麼、不擋什麼

基礎篇說過：`readonly` 只存在編譯期，而且預設只管一層。接到 React 時，意圖是「這個元件不會改你傳進來的訂單」。

```tsx props-readonly.tsx
// props-readonly.tsx —— readonly 的邊界
import type { Order, OrderItem } from './order-model';

type Props = {
  readonly order: Order;
  readonly items: readonly OrderItem[];
};

export function MutateDemo(props: Props) {
  // 擋：Props.order 是 readonly，重指派整個屬性會報錯（TS2540）
  // props.order = props.order;

  // 擋：readonly 陣列型別沒有 push、splice 等會改動陣列的方法
  // props.items.push({ sku: 'KB-87', name: '機械鍵盤', price: 2990, qty: 1 });

  // 不一定擋：Order.status 在模型裡可寫時，下一行可能過編譯
  props.order.status = 'cancelled';

  // 不一定擋：OrderItem.qty 可寫時
  props.order.items[0].qty = 99;

  return <p>{props.order.status}</p>;
}
```

**怎麼選**

- 列表／卡片這類展示元件：props 全標 `readonly`，`Order.items` 用 `readonly OrderItem[]`（模型已如此）。狀態變更只透過 callback 往上傳，由持有 `useState` 的父層產生新物件。
- 需要「元件內可改的草稿」：不要改 props；把草稿放進自己的 `useState`，初始值從 props 拷貝（或受控／非受控模式二選一）。
- 不要期待：`readonly` 等於 `Object.freeze`。執行期仍改得動；它是給編譯器與同事的合約。

{% note info %}
**為什麼不在每個欄位都加 Readonly\<Order\>**
`Readonly<Order>` 只把第一層欄位變唯讀，巢狀物件不會深層凍結。真要深層，要用遞迴的 `DeepReadonly`（型別系統進階常見範式），成本是簽名變吵。OrderDesk 實務是：模型在關鍵欄位標 `readonly`，元件 props 再標一層 `readonly order`，狀態更新走不可變寫法。
{% endnote %}

## readonly 之後，父層怎麼更新

props 全標 `readonly` 等於宣告「展示元件不改訂單」。改訂單的責任落到持有 state 的父層，寫法必須是不可變更新：不改原物件，產生一份新的。這與 `readonly` 是互相成全的：型別禁止你原地改，逼你寫出 React 需要的寫法。

```tsx OrderBoard.tsx
// OrderBoard.tsx —— 持有 state 的父層：用不可變寫法更新
import { useState } from 'react';
import type { Order } from './order-model';
import { OrderCard } from './OrderCard';

export function OrderBoard({ initialOrders }: { readonly initialOrders: readonly Order[] }) {
  const [orders, setOrders] = useState<readonly Order[]>(initialOrders);

  function markPaid(orderId: string) {
    setOrders((prev) =>
      prev.map((order) =>
        order.id === orderId
          ? { ...order, payment: { kind: 'paid', paidAt: new Date().toISOString(), method: 'card' } }
          : order,
      ),
    );
  }

  return (
    <section>
      {orders.map((order) => (
        <OrderCard key={order.id} order={order} onMarkPaid={markPaid} />
      ))}
    </section>
  );
}
```

**解析**

- `useState<readonly Order[]>`：連 state 陣列本身也標成唯讀，`orders.push(...)` 會被型別擋下，只能走 `setOrders`。
- `setOrders((prev) => ...)`：用 updater 函式讀「最新的」state，連續兩次 `markPaid` 不會互相覆蓋。
- `{ ...order, payment: { kind: 'paid', ... } }`：物件展開產生新物件。`kind: 'paid'` 的字面量在這裡能對上 `PaidPayment`，是因為回傳值會被拿去對照 `Order` 型別做檢查；若漏了 `method`，這一行就會報錯。
- 淺層展開只複製第一層。若要改 `items` 裡某個品項，要連同 `items` 一起 `map` 出新陣列，不能只改 `order.items[0].qty`。

## children 與回呼的型別

```tsx OrderPanel.tsx
// OrderPanel.tsx —— children 與 callback props
import type { ReactNode } from 'react';
import type { Order } from './order-model';

export type OrderPanelProps = {
  readonly order: Order;
  readonly children?: ReactNode;
  readonly onSelect: (order: Order) => void;
  readonly renderBadge?: (order: Order) => ReactNode;
};

export function OrderPanel({ order, children, onSelect, renderBadge }: OrderPanelProps) {
  return (
    <section>
      <header>
        <button type="button" onClick={() => onSelect(order)}>
          {order.id}
        </button>
        {renderBadge?.(order)}
      </header>
      {children}
    </section>
  );
}
```

**解析**

- `ReactNode`：涵蓋元素、字串、數字、陣列、`null`／`undefined` 等可渲染節點。`children` 用它最常見。
- `renderBadge?: (order: Order) => ReactNode`：render props 就是「回傳 ReactNode 的函式型別」。可選時加 `?`，呼叫用 `?.`。
- 不要把 `children` 標成 `JSX.Element` 除非你真的只接受單一元素；那樣會拒絕字串與多個節點。

## 元件型別怎麼標：普通函式，不用 React.FC

元件就是函式，最直接的寫法是普通函式宣告，props 型別寫在參數上。`React.FC`（`FunctionComponent`）是另一條路，兩者差在哪，決定了你日後寫泛型元件、改簽名時會不會卡住。

```tsx component-styles.tsx
// component-styles.tsx —— 三種標法
import type { FC, ReactNode } from 'react';
import type { Order } from './order-model';

type BadgeProps = { readonly order: Order };

// 慣例：普通函式，props 型別寫在參數；回傳型別交給推斷
export function OrderBadge({ order }: BadgeProps) {
  return <span>{order.status}</span>;
}

// React.FC：多一層型別包裝。簽名寫在變數上，泛型元件寫不出來，
// 想用 function 宣告的提升（hoisting）也做不到
export const OrderBadgeFC: FC<BadgeProps> = ({ order }) => <span>{order.status}</span>;

// 需要標回傳型別時用 ReactNode：null、字串、陣列都能回
export function MaybeBadge({ order }: BadgeProps): ReactNode {
  return order.status === 'cancelled' ? null : <span>{order.status}</span>;
}
```

**怎麼選**

- 預設用普通函式。`React.FC` 在 React 18 之後已不再隱含 `children`，早期用它的最大理由消失了。
- 需要泛型元件（下面有範例）就一定是普通函式：`FC<T>` 不能把型別參數留到呼叫端才決定。
- 不要期待：標了 `React.FC` 就比較「正式」。型別檢查上兩者對呼叫端的約束相同。

## 包裝原生元素：ComponentPropsWithoutRef

後台常需要把 `<button>`、`<input>` 包一層設計系統元件。若自己把 `disabled`、`onClick`、`aria-label` 一個個抄進 props，新增屬性時就得跟著改。用 `ComponentPropsWithoutRef` 直接拿原生元素的全部屬性，再補上自己的欄位。

```tsx ActionButton.tsx
// ActionButton.tsx —— 包裝 <button>，保留所有原生屬性
import type { ComponentPropsWithoutRef } from 'react';

type ActionButtonProps = ComponentPropsWithoutRef<'button'> & {
  readonly variant?: 'primary' | 'danger';
};

export function ActionButton({ variant = 'primary', className, ...rest }: ActionButtonProps) {
  return <button type="button" className={`btn btn--${variant} ${className ?? ''}`} {...rest} />;
}

// 使用端：原生屬性與自訂屬性都有型別
export function CancelOrderButton({ onCancel }: { readonly onCancel: () => void }) {
  return (
    <ActionButton variant="danger" onClick={onCancel} aria-label="取消訂單">
      取消
    </ActionButton>
  );
}
```

**解析**

- `ComponentPropsWithoutRef<'button'>` 取得 `<button>` 能接受的全部屬性，並且排除 `ref`。React 19 的 `ref` 是普通 prop，想連 `ref` 一起往內層轉，改用 `ComponentProps<'button'>`，`...rest` 會把它帶到內層。
- `type="button"` 寫在 `{...rest}` 前面：呼叫端若明確傳 `type="submit"`，會覆蓋預設值；順序反過來，呼叫端的設定就被吃掉。
- 想改寫某個原生屬性的型別，例如讓 `onClick` 收訂單編號，不要用交集 `&` 硬覆蓋：兩邊型別會取交集，結果常是接近 `never` 的怪簽名。先用 `Omit<ComponentPropsWithoutRef<'button'>, 'onClick'>` 把它拿掉，再補自己的版本。

## 用判別聯合描述互斥的 props

同一個元件有兩種模式，每種模式需要的 props 不同：檢視模式只要 `order`，編輯模式還要 `onSave`、`onCancel`。若全部寫成選填，呼叫端可以傳出「檢視模式卻帶 `onSave`」或「編輯模式卻漏了 `onCancel`」，元件內部還得到處檢查。把 props 做成判別聯合，就和 `PaymentStatus` 同一招。

```tsx OrderRow.tsx
// OrderRow.tsx —— props 本身是判別聯合
import type { Order } from './order-model';

type ViewProps = {
  readonly mode: 'view';
  readonly order: Order;
};

type EditProps = {
  readonly mode: 'edit';
  readonly order: Order;
  readonly onSave: (order: Order) => void;
  readonly onCancel: () => void;
};

export type OrderRowProps = ViewProps | EditProps;

export function OrderRow(props: OrderRowProps) {
  // 不要在參數上解構：onSave 只存在於 EditProps，解構會直接報錯
  if (props.mode === 'view') {
    return <li>{props.order.id}</li>;
  }
  return (
    <li>
      {props.order.id}
      <button type="button" onClick={() => props.onSave(props.order)}>
        儲存
      </button>
      <button type="button" onClick={props.onCancel}>
        取消
      </button>
    </li>
  );
}

// 呼叫端：
// <OrderRow mode="view" order={order} />                         // OK
// <OrderRow mode="edit" order={order} onSave={save} onCancel={close} />  // OK
// <OrderRow mode="view" order={order} onSave={save} />           // 錯：view 模式沒有 onSave
// <OrderRow mode="edit" order={order} />                         // 錯：缺 onSave、onCancel
```

**解析**

- 呼叫端傳 `mode="edit"`，TypeScript 就用 `EditProps` 檢查其餘屬性；傳 `mode="view"` 時多帶 `onSave` 會被當成過量屬性報錯。錯誤在呼叫端出現，不是等到元件跑起來才發現。
- 元件內部 `props.mode === 'view'` 之後，`props` 被縮小成 `ViewProps`；剩下的分支自然是 `EditProps`，`onSave` 可以直接用。
- 什麼時候用：兩種以上模式、每種模式的必填屬性不同。只有一兩個選填屬性的元件不必這樣寫，反而增加閱讀成本。

## 泛型元件：由資料決定型別

列表、表格、下拉選單這類元件不在乎資料是訂單還是商品，只在乎「每一筆怎麼取 key、怎麼渲染」。這時把型別參數 `T` 留到呼叫端，由傳入的 `items` 推斷。

```tsx DataList.tsx
// DataList.tsx —— 泛型元件：T 由 items 推斷
import type { Key, ReactNode } from 'react';

type DataListProps<T> = {
  readonly items: readonly T[];
  readonly getKey: (item: T) => Key;
  readonly renderItem: (item: T) => ReactNode;
  readonly empty?: ReactNode;
};

export function DataList<T>({ items, getKey, renderItem, empty = <p>沒有資料</p> }: DataListProps<T>) {
  if (items.length === 0) return <>{empty}</>;
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// 使用端：orders 是 Order[]，所以 getKey、renderItem 的參數自動是 Order
// <DataList
//   items={orders}
//   getKey={(order) => order.id}
//   renderItem={(order) => <OrderCard order={order} onMarkPaid={markPaid} />}
// />
```

**解析**

- 呼叫端不必寫 `<DataList<Order> ...>`。TypeScript 從 `items={orders}` 推出 `T = Order`，兩個回呼的參數型別跟著確定；若 `getKey` 去讀 `order.sku`，會在這裡報錯。
- 在 `.tsx` 檔案裡，泛型的箭頭函式要寫成 `<T,>(...) =>`，否則 `<T>` 會被當成 JSX 標籤；用 `function` 宣告就沒有這個歧義，這也是上面選 `function` 的原因。
- `Key` 是 React 型別裡 `key` 可接受的值（字串、數字、bigint）。把 `getKey` 的回傳標成 `Key`，可以擋掉直接回傳物件的誤用。

## props 用 type 還是 interface

兩者對 props 都能用。判斷標準：

- 預設用 `type`。判別聯合、交集（`&`）、`ComponentPropsWithoutRef<'button'> & {...}` 這些本篇的寫法只有 `type` 做得到或比較自然。
- 純物件形狀、而且希望別的模組能用宣告合併（declaration merging）擴充時，才選 `interface`；元件 props 很少有這種需求。
- 專案內統一比哪個好重要。只要一致，型別檢查的結果沒有差別；`interface` 與 `type` 的完整比較在 {% post_link typescript-7-foundations 基礎 %}。

## React 19：ref 當普通 prop

React 19 起，函式元件可以直接收 `ref`，不必再包 `forwardRef`。型別用 `Ref<T>`（可接受物件 ref 與 callback ref），並標成可選：

```tsx OrderNoteInput.tsx
// OrderNoteInput.tsx —— React 19：ref 作為 prop
import { useRef } from 'react';
import type { Ref } from 'react';

export type OrderNoteInputProps = {
  readonly value: string;
  readonly onChange: (value: string) => void;
  readonly ref?: Ref<HTMLInputElement>;
};

export function OrderNoteInput({ value, onChange, ref }: OrderNoteInputProps) {
  return (
    <input
      ref={ref}
      value={value}
      onChange={(e) => onChange(e.target.value)}
      aria-label="訂單備註"
    />
  );
}

export function NoteEditor() {
  const inputRef = useRef<HTMLInputElement>(null);

  return (
    <OrderNoteInput
      ref={inputRef}
      value=""
      onChange={() => {
        /* 受控更新 */
      }}
    />
  );
}
```

**解析**

- `Ref<HTMLInputElement>`：比只寫 `RefObject<HTMLInputElement>` 寬，callback ref 也能過。
- `useRef<HTMLInputElement>(null)`：React 19 型別要求 `useRef` 一定要給初始值；`null` 是 DOM ref 的常態。
- ref callback 若寫成隱式回傳值（`(el) => (instance = el)`），在支援 cleanup 的型別下會被拒絕；改成區塊體 `{ instance = el; }`。
- 舊的 `forwardRef` 仍可用，新元件優先走 ref-as-prop，少一層包裝。

回到 OrderDesk：`OrderCard` 的輸入合約定好了。下一章處理元件內部狀態——`useState`／`useReducer`／`useRef` 的型別推斷與標註。

# Hooks 型別

`useState` 何時靠推斷、何時必須標註；如何用 `useReducer` 承接 `PaymentStatus` 的轉換；以及 `useRef` 在 React 19 型別下的寫法。

## useState：推斷夠用與不夠用

```tsx hooks-useState.tsx
// hooks-useState.tsx —— 推斷 vs 標註
import { useState } from 'react';
import type { Order, OrderStatus } from './order-model';

export function FilterBar() {
  // 推斷：boolean
  const [open, setOpen] = useState(false);

  // 不標註時 useState('draft') 會被放寬成 string，失去 OrderStatus 的約束 → 要標聯合
  const [status, setStatus] = useState<OrderStatus>('draft');

  // 推斷：null 初始時必須標 Order | null，否則永遠是 null
  const [selected, setSelected] = useState<Order | null>(null);

  // 錯／勉強：空陣列推斷成 never[]，之後 setOrders(orders) 會很痛
  // const [orders, setOrders] = useState([]);
  const [orders, setOrders] = useState<Order[]>([]);

  return (
    <div>
      <button type="button" onClick={() => setOpen(!open)}>
        {open ? '收合' : '展開'}
      </button>
      <button type="button" onClick={() => setStatus('placed')}>
        篩選已下單
      </button>
      <p>
        選中：{selected?.id ?? '無'}；共 {orders.length} 筆；狀態 {status}
      </p>
      <button type="button" onClick={() => setOrders([])}>
        清空
      </button>
    </div>
  );
}
```

**解析**

- 初始值能代表完整狀態空間時，讓推斷做事（`false` → `boolean`）。
- 字串字面量初始值在這裡會被放寬成 `string`（`useState('draft')` 得到 `string`），不是你想要的 `OrderStatus`。`setStatus('payed')` 這種錯字就擋不住，所以聯合型別要顯式標註。
- `null` 初始值同理：不標就會推成 `null`，`setSelected(order)` 會報錯。寫 `Order | null`。
- `useState([])` → `never[]`：是最常見的 hooks 型別坑。列表 state 一開始就寫 `useState<Order[]>([])`。

{% note danger %}
**不要用 as 把 never[] 撐過去**
`useState([] as Order[])` 能動，但不如泛型參數清楚，也容易在重構時漏改。優先 `useState<Order[]>([])`。
{% endnote %}

## 把相關狀態收成判別聯合

上線篇與 React 官方文件都建議：互斥的請求狀態不要拆成一堆 boolean。用判別聯合，無效組合會被型別擋下。

```tsx hooks-request-state.tsx
// hooks-request-state.tsx —— 請求狀態用判別聯合
import { useState } from 'react';
import type { Order } from './order-model';

type OrdersRequest =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; orders: Order[] }
  | { status: 'error'; message: string };

export function OrdersPanel() {
  const [req, setReq] = useState<OrdersRequest>({ status: 'idle' });

  async function load() {
    setReq({ status: 'loading' });
    try {
      // 真實專案：這裡呼叫下一章的 fetchOrders()，回傳 Order[]
      const orders: Order[] = [];
      setReq({ status: 'success', orders });
    } catch (e) {
      setReq({ status: 'error', message: e instanceof Error ? e.message : '載入失敗' });
    }
  }

  return (
    <section>
      <button type="button" onClick={() => void load()}>
        載入訂單
      </button>
      {req.status === 'loading' && <p>載入中…</p>}
      {req.status === 'error' && <p role="alert">{req.message}</p>}
      {req.status === 'success' && <p>共 {req.orders.length} 筆</p>}
      {/* req.status === 'success' 之外存取 req.orders 會被擋 */}
    </section>
  );
}
```

**對照**

- 錯：`const [loading, setLoading] = useState(false)` + `const [error, setError] = useState<string | null>(null)` + `const [orders, setOrders] = useState<Order[]>([])`。可以同時 `loading === true` 且 `orders.length > 0`，UI 分支要靠紀律。
- 正確：`OrdersRequest` 讓 `orders` 只在 `success` 存在、`message` 只在 `error` 存在。這與 `PaymentStatus` 是同一種模型。

## useReducer 與 PaymentStatus

付款狀態轉換有明確事件時，`useReducer` 比一堆 `setState` 清楚。action 也做成判別聯合，和 `PaymentStatus` 對打。

```tsx payment-reducer.ts
// payment-reducer.ts —— reducer：PaymentStatus × action
import type { PaymentStatus } from './order-model';
import { assertNever } from './order-model';

export type PaymentAction =
  | { type: 'pay'; paidAt: string; method: 'card' | 'transfer' }
  | { type: 'fail'; reason: string }
  | { type: 'refund'; refundedAt: string; amount: number }
  | { type: 'reset' };

export function paymentReducer(state: PaymentStatus, action: PaymentAction): PaymentStatus {
  switch (action.type) {
    case 'pay':
      return { kind: 'paid', paidAt: action.paidAt, method: action.method };
    case 'fail':
      return { kind: 'failed', reason: action.reason };
    case 'refund':
      return { kind: 'refunded', refundedAt: action.refundedAt, amount: action.amount };
    case 'reset':
      return { kind: 'pending' };
    default:
      return assertNever(action);
  }
}
```

```tsx PaymentToolbar.tsx
// PaymentToolbar.tsx —— useReducer 接到 UI
import { useReducer } from 'react';
import { paymentReducer } from './payment-reducer';

export function PaymentToolbar() {
  const [payment, dispatch] = useReducer(paymentReducer, { kind: 'pending' });

  return (
    <div>
      <p>目前：{payment.kind}</p>
      <button
        type="button"
        onClick={() => dispatch({ type: 'pay', paidAt: '2026-11-29', method: 'card' })}
      >
        付款
      </button>
      <button type="button" onClick={() => dispatch({ type: 'fail', reason: '餘額不足' })}>
        模擬失敗
      </button>
      <button type="button" onClick={() => dispatch({ type: 'reset' })}>
        重設
      </button>
      {payment.kind === 'paid' && <p>付款時間 {payment.paidAt}</p>}
      {payment.kind === 'failed' && <p>{payment.reason}</p>}
    </div>
  );
}
```

**解析**

- `useReducer(paymentReducer, { kind: 'pending' })`：state 與 dispatch 的型別從 reducer 簽名推出，通常不必再標。
- `dispatch({ type: 'pay' })` 漏 `paidAt`／`method` 會在編譯期失敗——action 聯合與 `PaidPayment` 欄位對齊。
- 新增 `PaymentAction` 成員卻忘了改 reducer 時，`assertNever(action)` 會報錯，與基礎篇 `describePayment` 同一招。

## useRef：DOM 與可變盒子

```tsx hooks-useRef.tsx
// hooks-useRef.tsx —— React 19：useRef 必填初始值
import { useEffect, useRef } from 'react';

export function FocusNote() {
  const inputRef = useRef<HTMLInputElement>(null);
  const renderCount = useRef(0);

  useEffect(() => {
    renderCount.current += 1;
    inputRef.current?.focus();
  }, []);

  // useRef() // React 19 型別：Expected 1 arguments
  // useRef<HTMLInputElement>() // 同樣缺初始值

  return <input ref={inputRef} aria-label="備註" />;
}
```

**解析**

- DOM ref：`useRef<HTMLInputElement>(null)`，讀取時用 `inputRef.current?.focus()`。
- 可變盒子（不觸發渲染的計數、計時器 id）：`useRef(0)` 或 `useRef<number | undefined>(undefined)`。
- React 19 起 ref 物件在型別上可寫 `current`；舊文常提的「`null` 初始導致 current 唯讀」在新類型定義裡已修正。
- 不要把會驅動 UI 的值只放在 ref 裡卻期待畫面更新——那是 `useState` 的工作。

## useEffect 與非同步

`useEffect` 的回呼只能回傳 `void` 或清理函式。很多人直覺把它寫成 `async`，型別會當場拒絕：`async` 函式回傳 `Promise`，React 型別不允許。正確的做法是在回呼內部另外定義並呼叫非同步函式，並用清理函式處理「元件已卸載或條件已變」的競態。

```tsx useEffect-async.tsx
// useEffect-async.tsx —— 非同步 effect 與取消
import { useEffect, useState } from 'react';
import type { Order } from './order-model';
import { fetchOrders } from './order-api';

export function useOrders(status: string) {
  const [orders, setOrders] = useState<readonly Order[]>([]);
  const [error, setError] = useState<string | null>(null);

  // 錯：async 回呼回傳 Promise，型別不接受（EffectCallback 要 void 或清理函式）
  // useEffect(async () => { ... }, [status]);

  useEffect(() => {
    let cancelled = false; // 清理時改成 true，晚到的回應就丟掉
    void (async () => {
      const result = await fetchOrders();
      if (cancelled) return;
      if (!result.ok) {
        setError(`載入失敗：${result.error.kind}`);
        return;
      }
      setError(null);
      setOrders(result.value.filter((order) => status === '' || order.status === status));
    })();
    return () => {
      cancelled = true;
    };
  }, [status]);

  return { orders, error } as const;
}
```

**解析**

- 外層回呼同步回傳清理函式；內部用立即執行的 `async` 函式處理等待。`void` 明講「這個 Promise 我不等」，也讓 `no-floating-promises` 這類規則放行。
- 使用者連續切換 `status` 時，前一次的請求可能比後一次更晚回來。沒有 `cancelled` 旗標，舊結果會蓋掉新結果；這和 {% post_link typescript-7-production 上線與驗證 %} 說的「型別管不到時序」是同一類問題，型別只能擋形狀，擋不了順序。
- 依賴陣列 `[status]` 型別上不受檢查，漏寫要靠 `eslint-plugin-react-hooks` 的 `exhaustive-deps` 規則提醒。這是 TypeScript 做不到的事，不要期待它幫你。

## Context 與自訂 Hook

選中的訂單要讓列表、側欄、工具列同時讀到，但中間隔了好幾層元件。Context 是常見做法，型別上的麻煩在「預設值」：`createContext` 一定要給預設值，可是真正的值要等 Provider 掛上才有。

```tsx OrderSelectionContext.tsx
// OrderSelectionContext.tsx —— 預設值用 null，讀取時由自訂 hook 窄化
import { createContext, useContext, useMemo, useState } from 'react';
import type { ReactNode } from 'react';
import type { Order } from './order-model';

type OrderSelection = {
  readonly selected: Order | null;
  readonly select: (order: Order | null) => void;
};

const OrderSelectionContext = createContext<OrderSelection | null>(null);

export function OrderSelectionProvider({ children }: { readonly children: ReactNode }) {
  const [selected, setSelected] = useState<Order | null>(null);
  const value = useMemo<OrderSelection>(() => ({ selected, select: setSelected }), [selected]);
  // React 19：Context 本身可以直接當 Provider 使用
  return <OrderSelectionContext value={value}>{children}</OrderSelectionContext>;
}

export function useOrderSelection(): OrderSelection {
  const ctx = useContext(OrderSelectionContext);
  if (ctx === null) {
    throw new Error('useOrderSelection 必須在 OrderSelectionProvider 內使用');
  }
  return ctx;
}
```

**對照**

- 錯：`createContext({} as OrderSelection)`。斷言讓編譯器放行，忘了掛 Provider 時拿到空物件，`select` 是 `undefined`，要到按下按鈕才爆。
- 勉強：預設值 `null`，每個元件自己 `if (ctx === null)`。型別對了，但檢查散落各處。
- 正確：預設值 `null`，只有 `useOrderSelection` 一個地方檢查並丟出明確訊息；元件拿到的永遠是 `OrderSelection`，不必再處理 `null`。

**解析**

- `useMemo<OrderSelection>(...)`：標上型別參數，物件字面量才會對照 `OrderSelection` 檢查，漏欄位或寫錯名字會當場報錯。
- `select: setSelected`：`setSelected` 接受 `SetStateAction<Order | null>`，比宣告的 `(order: Order | null) => void` 寬，所以可以賦值；對外只露出較窄的簽名，使用端不能傳 updater 函式。
- 自訂 Hook 若回傳陣列，要加 `as const`，否則推斷成「聯合的陣列」而不是 tuple：

```ts useToggle.ts
// useToggle.ts —— 回傳 tuple 要 as const
import { useCallback, useState } from 'react';

export function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((value) => !value), []);
  return [on, toggle] as const; // 型別：readonly [boolean, () => void]
}

// 沒有 as const 時型別是 (boolean | (() => void))[]：
// const [open, toggleOpen] = useToggle(); // toggleOpen 變成 boolean | (() => void)，不能直接呼叫
```

回傳物件（`{ on, toggle }`）不需要 `as const`，欄位名稱本身就是型別的一部分；回傳超過兩個值時，物件比 tuple 好讀。

回到 OrderDesk：狀態容器的型別有了。下一章處理表單——字串欄位如何安全變成 `Order`／`Result`。

# Events 與表單

`FormEvent`／`ChangeEvent` 怎麼標；為什麼 `e.target.value` 是 string；以及送出時如何接上線篇的 `safeParse`／`Result`，把失敗映射成畫面訊息。

## 事件型別：先標對，再取值

```tsx events-typed.tsx
// events-typed.tsx —— FormEvent / ChangeEvent
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';
import type { OrderStatus } from './order-model';

export function StatusFilter() {
  const [status, setStatus] = useState<OrderStatus | ''>('');

  function onStatusChange(e: ChangeEvent<HTMLSelectElement>) {
    const value = e.target.value;
    // value 是 string；不能直接當 OrderStatus
    if (value === '' || value === 'draft' || value === 'placed' || value === 'shipped' || value === 'cancelled') {
      setStatus(value);
      return;
    }
    setStatus('');
  }

  function onSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    // 送出時再驗證一次（見下一節）
  }

  return (
    <form onSubmit={onSubmit}>
      <label>
        訂單狀態
        <select value={status} onChange={onStatusChange}>
          <option value="">全部</option>
          <option value="draft">草稿</option>
          <option value="placed">已下單</option>
          <option value="shipped">已出貨</option>
          <option value="cancelled">已取消</option>
        </select>
      </label>
      <button type="submit">套用</button>
    </form>
  );
}
```

**解析**

- `ChangeEvent<HTMLSelectElement>`／`ChangeEvent<HTMLInputElement>`：`e.target` 才是對應的 DOM 型別，才有正確的 `value`。
- 直接寫在 JSX 屬性上的內聯處理函式（`onChange={(e) => ...}`）不必標註，TypeScript 會從屬性型別推出 `e` 的型別；一旦把處理函式抽成獨立函式，就要自己標，否則 `e` 是隱含的 `any`，在 `strict` 下直接報錯。
- `FormEvent<HTMLFormElement>`：`preventDefault` 有型別；搭配 `e.currentTarget` 可做 `FormData`。

{% note warning %}
**target 與 currentTarget**
在冒泡場景，`e.target` 可能是內部子節點；取表單值時優先 `e.currentTarget`（綁定 listener 的那顆）。受控 input 的 `onChange` 通常 `target` 就是該 input，實務上兩者常相同，但型別與語意上要分清。
{% endnote %}

## 數字欄位：value 還是 valueAsNumber

`<input type="number">` 的 `e.target.value` 仍然是字串，空欄位是空字串。想拿數字，DOM 提供 `valueAsNumber`，空欄位或不合法輸入會得到 `NaN`，不會悄悄變成 `0`。

```tsx QtyInput.tsx
// QtyInput.tsx —— 數字欄位的兩種取值
import { useState } from 'react';
import type { ChangeEvent } from 'react';

export function QtyInput({ onValid }: { readonly onValid: (qty: number) => void }) {
  const [text, setText] = useState('1');

  function onChange(e: ChangeEvent<HTMLInputElement>) {
    setText(e.target.value); // 受控欄位的 state 永遠保留使用者打的字串
    const qty = e.target.valueAsNumber; // 空欄位、'abc' → NaN
    if (Number.isInteger(qty) && qty >= 1) onValid(qty);
  }

  return <input type="number" min={1} value={text} onChange={onChange} aria-label="數量" />;
}
```

- state 留字串，是為了讓使用者可以暫時清空欄位再重打；若 state 直接存數字，清空時 `NaN` 會讓受控欄位出現警告或跳字。
- `Number.isInteger(NaN)` 為 `false`，一次擋掉 `NaN`、小數與無限大，比寫 `!isNaN(qty)` 完整。
- 驗證通過才往上傳。傳出去的 `qty` 是 `number`，但「它是正整數」這件事型別仍然沒記住，要嚴格可以用上線篇的品牌型別 `PositiveInt`。

## 事件處理函式型別：整個函式標或只標參數

處理函式抽出來之後，有兩種標法：只標參數 `(e: ChangeEvent<HTMLInputElement>) => void`，或是標整個變數 `ChangeEventHandler<HTMLInputElement>`。前者是函式宣告的慣例，後者在你用箭頭函式存成常數時比較短，參數型別由處理函式型別帶入。

```tsx SearchBox.tsx
// SearchBox.tsx —— 三種常見事件型別
import { useState } from 'react';
import type { ChangeEventHandler, KeyboardEvent, MouseEvent } from 'react';

export function SearchBox({ onSearch }: { readonly onSearch: (keyword: string) => void }) {
  const [keyword, setKeyword] = useState('');

  // 標整個處理函式型別：e 自動是 ChangeEvent<HTMLInputElement>
  const onChange: ChangeEventHandler<HTMLInputElement> = (e) => setKeyword(e.target.value);

  // 標參數：e.key 是 string，要自己比對
  function onKeyDown(e: KeyboardEvent<HTMLInputElement>) {
    if (e.key === 'Enter') onSearch(keyword);
  }

  // MouseEvent 的 currentTarget 是 button，target 只是 EventTarget
  function onClear(e: MouseEvent<HTMLButtonElement>) {
    e.preventDefault();
    setKeyword('');
  }

  return (
    <div>
      <input value={keyword} onChange={onChange} onKeyDown={onKeyDown} aria-label="搜尋訂單" />
      <button type="button" onClick={onClear}>
        清除
      </button>
    </div>
  );
}
```

**解析**

- React 的事件型別是「事件種類 ＋ 元素種類」的泛型：`ChangeEvent<HTMLSelectElement>`、`KeyboardEvent<HTMLInputElement>`、`MouseEvent<HTMLButtonElement>`。元素參數決定 `currentTarget` 的型別。
- `ChangeEvent` 特別一點：它的 `target` 也被型別定義成 `EventTarget & T`，所以 `e.target.value` 可以直接讀。`MouseEvent` 的 `target` 就只是 `EventTarget`，要取元素屬性請用 `currentTarget`。
- `e.key` 是 `string`，不是字面量聯合。要窮盡處理按鍵時，自己宣告 `type Shortcut = 'Enter' | 'Escape'` 再用守衛縮小，與前面 `OrderStatus` 同一做法。

## 錯：把字串直接塞進領域欄位

```tsx form-wrong.tsx
// form-wrong.tsx —— 字串直接當價錢／狀態
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';
import type { Order } from './order-model';

export function QuickPriceWrong() {
  const [priceText, setPriceText] = useState('2990');
  const [order, setOrder] = useState<Order | null>(null);

  function onChange(e: ChangeEvent<HTMLInputElement>) {
    setPriceText(e.target.value);
  }

  function onSubmit(e: FormEvent) {
    e.preventDefault();
    // 錯：priceText 是 string；用 as 或 Number 隱式信任
    const price = Number(priceText);
    // 空字串 → 0；'abc' → NaN；都可能進系統
    setOrder({
      id: 'A1001',
      status: 'draft',
      payment: { kind: 'pending' },
      discount: 0,
      items: [{ sku: 'KB-87', name: '機械鍵盤', price, qty: 1 }],
    });
  }

  return (
    <form onSubmit={onSubmit}>
      <input value={priceText} onChange={onChange} inputMode="numeric" />
      <button type="submit">寫入訂單</button>
      {order && <p>{order.items[0].price}</p>}
    </form>
  );
}
```

**解析**

- UI 狀態用字串是對的（input 本來就是字串）。錯在「送出當下沒有驗證就寫入 `Order`」。
- `Number('') === 0`、`Number('  ') === 0`、`Number('12x')` 是 `NaN`。型別上 `price: number` 接受 `NaN`，因為 `typeof NaN === 'number'`。這是基礎篇金額章的同一陷阱。

## 正確：送出走 parse，失敗變 Result

沿用上線篇的思路：表單草稿是字串結構；送出時 parse 成領域物件或回傳錯誤。這裡用輕量手寫 parse（不強制 zod），形狀與 `Result` 相同，之後可替換成 `OrderSchema.safeParse`。

```ts draft-parse.ts
// draft-parse.ts —— 表單草稿 → Result<Order, ...>
import type { Order, OrderStatus } from './order-model';
import { err, ok, type Result } from './result';

export type OrderDraft = {
  id: string;
  status: string;
  priceText: string;
  qtyText: string;
  note: string;
};

export type DraftError =
  | { kind: 'invalid_id'; message: string }
  | { kind: 'invalid_status'; message: string }
  | { kind: 'invalid_price'; message: string }
  | { kind: 'invalid_qty'; message: string };

const STATUSES: readonly OrderStatus[] = ['draft', 'placed', 'shipped', 'cancelled'];

function isOrderStatus(value: string): value is OrderStatus {
  return (STATUSES as readonly string[]).includes(value);
}

export function parseOrderDraft(draft: OrderDraft): Result<Order, DraftError> {
  if (!/^A\d{4,}$/.test(draft.id)) {
    return err({ kind: 'invalid_id', message: '訂單編號格式為 A 開頭加至少四位數字' });
  }
  if (!isOrderStatus(draft.status)) {
    return err({ kind: 'invalid_status', message: '狀態不在允許清單' });
  }
  const price = Number(draft.priceText);
  if (!Number.isInteger(price) || price < 0 || draft.priceText.trim() === '') {
    return err({ kind: 'invalid_price', message: '價格須為非負整數' });
  }
  const qty = Number(draft.qtyText);
  if (!Number.isInteger(qty) || qty < 1) {
    return err({ kind: 'invalid_qty', message: '數量須為正整數' });
  }

  return ok({
    id: draft.id,
    status: draft.status,
    payment: { kind: 'pending' },
    discount: 0,
    items: [{ sku: 'KB-87', name: '機械鍵盤', price, qty }],
    note: draft.note.trim() === '' ? undefined : draft.note.trim(),
  });
}
```

```tsx OrderDraftForm.tsx
// OrderDraftForm.tsx —— 畫面：Result 映射成錯誤訊息
import { useState } from 'react';
import type { ChangeEvent, FormEvent } from 'react';
import type { Order } from './order-model';
import { parseOrderDraft, type DraftError, type OrderDraft } from './draft-parse';
import { assertNever } from './order-model';

function errorMessage(error: DraftError): string {
  switch (error.kind) {
    case 'invalid_id':
    case 'invalid_status':
    case 'invalid_price':
    case 'invalid_qty':
      return error.message;
    default:
      return assertNever(error);
  }
}

const initialDraft: OrderDraft = {
  id: 'A1001',
  status: 'draft',
  priceText: '2990',
  qtyText: '1',
  note: '',
};

export function OrderDraftForm({ onCreated }: { readonly onCreated: (order: Order) => void }) {
  const [draft, setDraft] = useState<OrderDraft>(initialDraft);
  const [error, setError] = useState<string | null>(null);

  function patch<K extends keyof OrderDraft>(key: K, value: OrderDraft[K]) {
    setDraft((prev) => ({ ...prev, [key]: value }));
  }

  function onSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const result = parseOrderDraft(draft);
    if (!result.ok) {
      setError(errorMessage(result.error));
      return;
    }
    setError(null);
    onCreated(result.value);
  }

  return (
    <form onSubmit={onSubmit}>
      <label>
        編號
        <input value={draft.id} onChange={(e: ChangeEvent<HTMLInputElement>) => patch('id', e.target.value)} />
      </label>
      <label>
        狀態
        <select
          value={draft.status}
          onChange={(e: ChangeEvent<HTMLSelectElement>) => patch('status', e.target.value)}
        >
          <option value="draft">draft</option>
          <option value="placed">placed</option>
          <option value="shipped">shipped</option>
          <option value="cancelled">cancelled</option>
          <option value="payed">payed（故意的錯字）</option>
        </select>
      </label>
      <label>
        單價
        <input value={draft.priceText} onChange={(e) => patch('priceText', e.target.value)} />
      </label>
      <label>
        數量
        <input value={draft.qtyText} onChange={(e) => patch('qtyText', e.target.value)} />
      </label>
      <label>
        備註
        <input value={draft.note} onChange={(e) => patch('note', e.target.value)} />
      </label>
      <button type="submit">建立草稿訂單</button>
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

**解析**

- 輸入過程只改 `OrderDraft`（全是字串）。領域 `Order` 只在 `parseOrderDraft` 成功後出現。
- 選了 `payed`：`isOrderStatus` 失敗 → `invalid_status`。這與基礎篇字面量聯合擋 `'payed'` 是同一類錯誤，只是發生在執行期邊界。
- `Result` 沒檢查 `ok` 就不能拿 `value`（上線篇已示範）。UI 用 `if (!result.ok)` 提早 return。
- 換成 zod 時：`OrderSchema.safeParse(payload)`，把 `issues` 轉成欄位訊息即可；元件合約仍然是「成功拿到 `Order`，失敗拿到可渲染錯誤」。

{% mermaid graph LR %}
UI["OrderDraft<br/>全是 string"] --> PARSE["parseOrderDraft / safeParse"]
PARSE -->|"ok: true"| ORDER["Order 進父層 state"]
PARSE -->|"ok: false"| ERR["DraftError → role=alert"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef bad fill:#f8d7da,stroke:#842029,color:#842029

class UI base
class PARSE base
class ORDER hit
class ERR bad
{% endmermaid %}

## FormData 寫法（補充）

```tsx form-data-submit.tsx
// form-data-submit.tsx —— 非受控：FormData 取值仍是 FormDataEntryValue
import type { FormEvent } from 'react';
import { parseOrderDraft } from './draft-parse';

export function UncontrolledDraftForm() {
  function onSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const fd = new FormData(e.currentTarget);
    const id = String(fd.get('id') ?? '');
    const status = String(fd.get('status') ?? '');
    const priceText = String(fd.get('priceText') ?? '');
    const qtyText = String(fd.get('qtyText') ?? '');
    const note = String(fd.get('note') ?? '');
    const result = parseOrderDraft({ id, status, priceText, qtyText, note });
    if (!result.ok) {
      console.error(result.error);
      return;
    }
    console.log(result.value.id);
  }

  return (
    <form onSubmit={onSubmit}>
      <input name="id" defaultValue="A1001" />
      <input name="status" defaultValue="draft" />
      <input name="priceText" defaultValue="2990" />
      <input name="qtyText" defaultValue="1" />
      <input name="note" defaultValue="" />
      <button type="submit">送出</button>
    </form>
  );
}
```

**解析**

- `fd.get` 回傳 `FormDataEntryValue | null`（字串或 `File`）。進草稿前先 `String(...)`，再走同一套 parse。
- 受控與非受控都可以；型別安全的關鍵不在受控本身，而在「進入 `Order` 之前有沒有驗證」。

回到 OrderDesk：表單邊界會吐出真正的 `Order`。下一章看付款狀態在 JSX 裡怎麼分支，才不會把 narrowing 弄丟。

# Discriminated Unions 在 JSX

`PaymentStatus` 在元件裡如何用 `switch` + `assertNever` 渲染；哪些條件寫法會丟掉縮小；以及列表場景怎麼拆元件保住 narrowing。

## 正確：switch 窮盡渲染

```tsx PaymentBadge.tsx
// PaymentBadge.tsx —— switch + assertNever 保窮盡
import type { PaymentStatus } from './order-model';
import { assertNever } from './order-model';

export function PaymentBadge({ payment }: { readonly payment: PaymentStatus }) {
  switch (payment.kind) {
    case 'pending':
      return <span className="badge badge--pending">等待付款</span>;
    case 'paid':
      return (
        <span className="badge badge--paid">
          已付款（{payment.method}）{payment.paidAt}
        </span>
      );
    case 'refunded':
      return (
        <span className="badge badge--refunded">
          已退款 NT$ {payment.amount}
        </span>
      );
    case 'failed':
      return <span className="badge badge--failed">失敗：{payment.reason}</span>;
    default:
      return assertNever(payment);
  }
}
```

若之後在 `order-model.ts` 為 `PaymentStatus` 加上 `kind: 'disputed'`，這個元件的 `default` 會立刻變成型別錯誤，逼你補 UI——與基礎篇 `describePayment` 相同的回報路徑。

## 縮小什麼時候會斷掉

縮小（narrowing）是依「程式流程」追蹤的：TypeScript 看到 `payment.kind === 'paid'` 的 `if`，就把那個分支裡「同一個 `payment`」的型別收窄。換句話說，它追蹤的是條件與物件之間的關聯；任何寫法一旦切斷這條關聯，縮小就失效。下面同一個 `PaymentStatus` 用四種寫法對照。

```tsx narrowing-ways.tsx
// narrowing-ways.tsx —— 同一個判斷的四種寫法
import type { PaymentStatus } from './order-model';

// 正確一：直接判斷，並在同一作用域使用 payment
export function InlineCheck({ payment }: { readonly payment: PaymentStatus }) {
  if (payment.kind === 'paid') {
    return <p>{payment.paidAt}</p>;
  }
  return <p>{payment.kind}</p>;
}

// 錯：只解構出 kind，payment 與這個字串之間的關聯斷了
export function DestructureKindOnly({ payment }: { readonly payment: PaymentStatus }) {
  const { kind } = payment;
  if (kind === 'paid') {
    // return <p>{payment.paidAt}</p>; // 錯：PaymentStatus 上沒有 paidAt（TS2339）
    return <p>{kind}</p>;
  }
  return null;
}

// 正確二：把條件存成 const 布林。TypeScript 4.4 起會追蹤這種「別名條件」，
// 前提是被判斷的 payment 是 const、readonly 屬性，或是沒有被重新指派的參數
export function AliasedCondition({ payment }: { readonly payment: PaymentStatus }) {
  const isPaid = payment.kind === 'paid';
  if (isPaid) {
    return <p>{payment.paidAt}</p>;
  }
  return null;
}

// 錯：payment 是 let，之後可能被重新指派，別名條件不再可靠
export function AliasWithLet({ source }: { readonly source: PaymentStatus }) {
  let payment = source;
  const isPaid = payment.kind === 'paid';
  if (isPaid) {
    // return <p>{payment.paidAt}</p>; // 錯：預期會報 paidAt 不存在
    return <p>{payment.kind}</p>;
  }
  return null;
}
```

**解析**

- 解構只拿 `kind` 時，`kind` 變成一個獨立的字串變數，與原本的物件脫鉤。需要欄位時，在分支內直接讀 `payment.paidAt`，或把判斷寫在 `payment.kind` 上。
- 別名條件（aliased condition）是 TypeScript 4.4 加入的追蹤能力：`const isPaid = payment.kind === 'paid'` 之後 `if (isPaid)`，編譯器知道 `isPaid` 為真等於 `payment.kind === 'paid'`。它有前提：被判斷的值不能在兩次讀取之間被改動，所以只對 `const`、`readonly` 屬性和未重新指派的參數生效。把 `payment` 宣告成 `let`，這條保證就沒了。
- 判斷寫得很長時，別名條件能讓程式更好讀；但要注意只要你之後把 `const` 改成 `let`，縮小會無聲地失效，錯誤訊息出現在使用 `paidAt` 的那一行，而不是改 `let` 的那一行。

{% note info %}
**JSX 裡的 && 與三元**
`payment.kind === 'paid' && <p>{payment.paidAt}</p>` 在同一表達式內有效，`&&` 右邊就是「條件成立」的區域。三元運算子同理。條件拆成別的變數或解構之後是否還有效，取決於上面那幾條規則；不確定時，用 `switch` 或提前 `if` return，意圖最清楚。
{% endnote %}

## 列表：先過濾再渲染，或拆子元件

```tsx OrderList-narrow.tsx
// OrderList-narrow.tsx —— 列表中保住 PaymentStatus 縮小
import type { Order, PaidPayment } from './order-model';
import { PaymentBadge } from './PaymentBadge';

function PaidRow({ order, payment }: { readonly order: Order; readonly payment: PaidPayment }) {
  return (
    <li>
      {order.id} · {payment.paidAt} · {payment.method}
    </li>
  );
}

export function PaidOrders({ orders }: { readonly orders: readonly Order[] }) {
  const paid = orders.filter(
    (order): order is Order & { payment: PaidPayment } => order.payment.kind === 'paid',
  );

  return (
    <ul>
      {paid.map((order) => (
        <PaidRow key={order.id} order={order} payment={order.payment} />
      ))}
    </ul>
  );
}

export function AllOrders({ orders }: { readonly orders: readonly Order[] }) {
  return (
    <ul>
      {orders.map((order) => (
        <li key={order.id}>
          {order.id} <PaymentBadge payment={order.payment} />
        </li>
      ))}
    </ul>
  );
}
```

**解析**

- 型別謂詞 `(order): order is Order & { payment: PaidPayment }` 讓 `paid` 陣列裡的 `payment` 都是 `PaidPayment`。
- 或者不在列表裡分支，統一丟給 `PaymentBadge`：窮盡檢查集中在一處，列表只負責排版。
- 錯法：在 `map` 裡寫很長的 IIFE `switch`，又在外層解構——可讀性差，也容易不小心把 `payment` 存進失去縮小的變數。

{% mermaid graph TB %}
PS["payment: PaymentStatus"] --> SW{"switch payment.kind"}
SW -->|"pending"| A["等待付款 badge"]
SW -->|"paid"| B["paidAt + method"]
SW -->|"refunded"| C["amount"]
SW -->|"failed"| D["reason"]
SW -->|"default"| N["assertNever"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class PS base
class A,B,C,D hit
class N limit
{% endmermaid %}

## 條件渲染與可選欄位

`Order.note?` 是選填，不是判別聯合。寫法不同：

```tsx OrderNote.tsx
// OrderNote.tsx —— 選填欄位 vs 判別聯合
import type { Order } from './order-model';

export function OrderNote({ order }: { readonly order: Order }) {
  if (order.note === undefined || order.note === '') {
    return <p className="muted">無備註</p>;
  }
  return <p>{order.note}</p>;
}
```

- 選填：用 `=== undefined`／空字串策略（產品決定空字串算不算有值）。
- 判別聯合：用 `kind`（或其它 discriminant），不要用「欄位在不在」假裝成狀態機——那會回到基礎篇「所有欄位都選填」的混亂模型。

回到 OrderDesk：畫面分支會窮盡。最後一章把 fetch、路由參數、列表組裝成一條邊界清楚的資料流，並提醒與 Angular 篇共用 schema。

# 邊界組裝

fetch 層如何 parse、路由字串如何變成 `OrderId`、列表元件為何永遠只看到驗證過的 `Order`，以及 React／Angular 如何共用同一份 schema。

## 資料流總覽

{% mermaid graph TB %}
RAW["HTTP JSON / 路由字串<br/>unknown / string"] --> EDGE["邊界層<br/>safeParse / parseOrderId"]
EDGE -->|"Result ok"| DOMAIN["Order / OrderId"]
EDGE -->|"Result err"| UIERR["錯誤 UI / 導向"]
DOMAIN --> STATE["React state / props"]
STATE --> VIEW["OrderCard / PaymentBadge"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class RAW base
class EDGE limit
class DOMAIN,STATE,VIEW hit
class UIERR bad
{% endmermaid %}

原則只有一句話：元件不負責相信網路。解析失敗時，元件可以顯示錯誤，但不該拿著半套資料繼續當 `Order` 用。

## fetch 層：parse 後再回傳

```ts order-api.ts
// order-api.ts —— 抓取邊界：unknown → Order[]
import type { Order, PaymentStatus, OrderStatus } from './order-model';
import { err, ok, type Result } from './result';

export type ApiError =
  | { kind: 'http'; status: number }
  | { kind: 'invalid_json' }
  | { kind: 'invalid_shape'; message: string };

function isOrderStatus(value: unknown): value is OrderStatus {
  return value === 'draft' || value === 'placed' || value === 'shipped' || value === 'cancelled';
}

function parsePayment(raw: unknown): Result<PaymentStatus, string> {
  if (typeof raw !== 'object' || raw === null || !('kind' in raw)) {
    return err('payment 必須是物件');
  }
  const kind = (raw as { kind: unknown }).kind;
  if (kind === 'pending') return ok({ kind: 'pending' });
  if (kind === 'paid') {
    const paidAt = (raw as { paidAt?: unknown }).paidAt;
    const method = (raw as { method?: unknown }).method;
    if (typeof paidAt !== 'string') return err('paid.paidAt');
    if (method !== 'card' && method !== 'transfer') return err('paid.method');
    return ok({ kind: 'paid', paidAt, method });
  }
  if (kind === 'refunded') {
    const refundedAt = (raw as { refundedAt?: unknown }).refundedAt;
    const amount = (raw as { amount?: unknown }).amount;
    if (typeof refundedAt !== 'string') return err('refunded.refundedAt');
    if (typeof amount !== 'number') return err('refunded.amount');
    return ok({ kind: 'refunded', refundedAt, amount });
  }
  if (kind === 'failed') {
    const reason = (raw as { reason?: unknown }).reason;
    if (typeof reason !== 'string') return err('failed.reason');
    return ok({ kind: 'failed', reason });
  }
  return err('未知 payment.kind');
}

function parseOrder(raw: unknown): Result<Order, string> {
  if (typeof raw !== 'object' || raw === null) return err('order 不是物件');
  const rec = raw as Record<string, unknown>;
  if (typeof rec.id !== 'string') return err('id');
  if (!isOrderStatus(rec.status)) return err('status');
  if (typeof rec.discount !== 'number') return err('discount');
  if (!Array.isArray(rec.items) || rec.items.length < 1) return err('items');

  const items: { readonly sku: string; name: string; price: number; qty: number }[] = [];
  for (const item of rec.items) {
    if (typeof item !== 'object' || item === null) return err('item');
    const it = item as Record<string, unknown>;
    if (typeof it.sku !== 'string' || typeof it.name !== 'string') return err('item fields');
    if (typeof it.price !== 'number' || typeof it.qty !== 'number') return err('item number');
    items.push({ sku: it.sku, name: it.name, price: it.price, qty: it.qty });
  }

  const payment = parsePayment(rec.payment);
  if (!payment.ok) return err(payment.error);

  const note = rec.note;
  return ok({
    id: rec.id,
    status: rec.status,
    payment: payment.value,
    discount: rec.discount,
    items,
    note: typeof note === 'string' ? note : undefined,
  });
}

export async function fetchOrders(): Promise<Result<Order[], ApiError>> {
  const res = await fetch('/api/orders');
  if (!res.ok) return err({ kind: 'http', status: res.status });

  let raw: unknown;
  try {
    raw = await res.json();
  } catch {
    return err({ kind: 'invalid_json' });
  }

  if (!Array.isArray(raw)) return err({ kind: 'invalid_shape', message: '根節點不是陣列' });

  const orders: Order[] = [];
  for (const row of raw) {
    const parsed = parseOrder(row);
    if (!parsed.ok) return err({ kind: 'invalid_shape', message: parsed.error });
    orders.push(parsed.value);
  }
  return ok(orders);
}
```

真實專案可把 `parseOrder` 換成上線篇的 `OrderSchema.safeParse`；函式簽名保持 `Promise<Result<Order[], ApiError>>`，元件不需要知道底層是 zod 還是手寫。

## 列表頁：只消費 Result

```tsx OrderListPage.tsx
// OrderListPage.tsx —— 元件：永遠拿驗證過的 Order
import { useEffect, useState } from 'react';
import type { Order } from './order-model';
import { assertNever } from './order-model';
import { fetchOrders, type ApiError } from './order-api';
import { OrderCard } from './OrderCard';
import { PaymentBadge } from './PaymentBadge';

type PageState =
  | { status: 'loading' }
  | { status: 'error'; error: ApiError }
  | { status: 'ready'; orders: Order[] };

function apiErrorText(error: ApiError): string {
  switch (error.kind) {
    case 'http':
      return `HTTP ${error.status}`;
    case 'invalid_json':
      return '回應不是 JSON';
    case 'invalid_shape':
      return error.message;
    default:
      return assertNever(error);
  }
}

export function OrderListPage() {
  const [page, setPage] = useState<PageState>({ status: 'loading' });

  useEffect(() => {
    let cancelled = false;
    void (async () => {
      const result = await fetchOrders();
      if (cancelled) return;
      if (!result.ok) {
        setPage({ status: 'error', error: result.error });
        return;
      }
      setPage({ status: 'ready', orders: result.value });
    })();
    return () => {
      cancelled = true;
    };
  }, []);

  if (page.status === 'loading') return <p>載入中…</p>;
  if (page.status === 'error') return <p role="alert">{apiErrorText(page.error)}</p>;

  return (
    <section>
      {page.orders.map((order) => (
        <div key={order.id}>
          <OrderCard
            order={order}
            onMarkPaid={(id) => {
              console.log('mark paid', id);
            }}
          />
          <PaymentBadge payment={order.payment} />
        </div>
      ))}
    </section>
  );
}
```

**解析**

- `PageState` 是請求狀態聯合：`orders` 只在 `ready` 出現。第一章痛點版的 `useState([])` + `as any` 在這裡消失。
- `fetchOrders` 失敗時元件顯示錯誤，不把髒資料塞進列表。
- `OrderCard` 的 props 是驗證過的 `Order`；旁邊的 `PaymentBadge` 對 `payment` 做窮盡 `switch`，兩者都不再對網路資料做第二次斷言。

## 路由參數 → OrderId

```tsx OrderDetailRoute.tsx
// OrderDetailRoute.tsx —— 路由字串先 parseOrderId
import { useEffect, useState } from 'react';
import type { Order } from './order-model';
import { parseOrderId, type OrderId } from './order-id';
import { err, ok, type Result } from './result';
import { fetchOrders } from './order-api';

async function fetchOrderById(id: OrderId): Promise<Result<Order, string>> {
  const list = await fetchOrders();
  if (!list.ok) return err('列表載入失敗');
  const found = list.value.find((order) => order.id === id);
  return found ? ok(found) : err('找不到訂單');
}

export function OrderDetailRoute({ orderIdParam }: { readonly orderIdParam: string }) {
  const parsedId = parseOrderId(orderIdParam);
  const [order, setOrder] = useState<Order | null>(null);
  const [message, setMessage] = useState<string | null>(null);

  useEffect(() => {
    if (!parsedId.ok) {
      setMessage(parsedId.error);
      setOrder(null);
      return;
    }
    let cancelled = false;
    void (async () => {
      const result = await fetchOrderById(parsedId.value);
      if (cancelled) return;
      if (!result.ok) {
        setMessage(result.error);
        setOrder(null);
        return;
      }
      setMessage(null);
      setOrder(result.value);
    })();
    return () => {
      cancelled = true;
    };
  }, [orderIdParam]);

  if (message) return <p role="alert">{message}</p>;
  if (!order) return <p>載入中…</p>;
  return (
    <article>
      <h1>{order.id}</h1>
      <p>狀態 {order.status}</p>
    </article>
  );
}
```

**解析**

- 路由給的是裸 `string`（例如 React Router 的 `params.orderId`）。不能直接當 `OrderId` 傳進 `fetchOrderById`。
- `parseOrderId` 是上線篇品牌建構的唯一入口；通過後函式簽名才接受。
- `order.id === id` 比較時，一邊是 `string`（模型裡的 id）、一邊是 `OrderId`（字串品牌）。品牌仍是字串，比較合法；若模型也改成 `id: OrderId`，兩邊就完全對齊（上線篇 branded schema 的方向）。

{% note warning %}
**不要 loadOrder(params.id as OrderId)**
`as OrderId` 讓非法編號進到 API 層。品牌的價值是強迫走 `parseOrderId`；斷言等於拆掉大門。
{% endnote %}

## 跟 Angular 篇共用 schema

兩個框架只共用「純 TypeScript」的那一層：

- `order-model.ts`：型別與純函式（`calcPayable`、`assertNever`）。
- `order-id.ts`／`result.ts`：品牌與 Result。
- `order-schema.ts`（zod）或本篇的 `parseOrder`：執行期驗證。

React 邊界掛在：`order-api.ts`、表單 `parseOrderDraft`、路由 `parseOrderId`、hooks state。  
Angular 邊界掛在：service 的 HTTP 回應、route guard／resolver、reactive forms 送出。細節見 {% post_link typescript-7-angular-idioms Angular 慣用語 %}。

專案組織上，把這些檔案放進不依賴 `react`／`@angular/*` 的套件或資料夾，兩邊 `import type`／`import` 同一份。這也是 {% post_link typescript-7-projects 專案組織 %} 與上線篇「邊界即套件」的用途。

## 怎麼選：元件內驗證還是 API 層驗證

- 網路進來的資料 → API／loader 層驗證一次。元件只收 `Order`。
- 使用者正在打字的草稿 → 元件（或 form helper）持有字串草稿；送出當下驗證。
- 兩邊都驗證「同一份物件」→ 可以，但要用同一份 schema，避免兩套規則漂移。
- 不要期待：標了 `useState<Order[]>` 卻用 `as Order[]` 塞入未驗證 JSON，會得到「編譯期安心、執行期驚魂」的最壞組合。

## 常見型別錯誤與修法

回查用。列出本篇會遇到的訊息，一行一個，對應到前面哪一章的原因：

- TS2741，`Property 'onMarkPaid' is missing in type ...`：元件呼叫缺了必填 prop。補上，或確認該 prop 是否該標成選填（props 一章）。
- TS2322，`Type 'string' is not assignable to type 'OrderStatus'`：把 `e.target.value` 直接當領域型別。先走守衛或 parse（Events 一章）。
- TS2345，`Argument of type 'Order[]' is not assignable to parameter of type 'SetStateAction<never[]>'`：`useState([])` 被推成 `never[]`。改成 `useState<Order[]>([])`（Hooks 一章）。
- TS2339，`Property 'paidAt' does not exist on type 'PaymentStatus'`：沒有縮小到 `paid`。檢查是不是只解構了 `kind`，或把物件改成 `let`（Discriminated Unions 一章）。
- TS2554，`Expected 1 arguments, but got 0`：React 19 型別下 `useRef()` 一定要給初始值，DOM 參照寫 `useRef<HTMLInputElement>(null)`。
- 「找不到命名空間 JSX」：`@types/react` 19 移除了全域 `JSX`，改用 `React.JSX` 或 `ReactNode`（本篇開頭的 JSX 檢查一節）。

## 版本與相容

本篇鎖定 TypeScript 7.0.2、React 19 與 `@types/react` 19。從 `@types/react` 18 升上來，最常碰到的型別差異有四個：`useRef` 必須帶初始值、ref callback 不能隱式回傳值、全域 `JSX` 命名空間移除、`ReactElement` 的 props 預設型別由 `any` 改成 `unknown`。官方升級指南列有完整清單與 codemod，請以 [React 19 Upgrade Guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide) 與你專案的 `tsc` 輸出為準。

## 回到系列地圖

- 型別本體與 narrowing：{% post_link typescript-7-foundations 基礎 %}
- 泛型與型別運算：{% post_link typescript-7-typesystem 型別系統進階 %}
- 多套件與 `import type`：{% post_link typescript-7-projects 專案組織 %}
- `safeParse`／`Result`／`OrderId`／CI：{% post_link typescript-7-production 上線與驗證 %}
- 編譯設定：{% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}
- Angular 同一份模型：{% post_link typescript-7-angular-idioms Angular 慣用語 %}

OrderDesk 的 React 列表現在有一條完整鏈：未知 JSON → Result → `Order[]` state → readonly props → `PaymentBadge` 窮盡渲染；表單字串 → `parseOrderDraft` → `Order`；路由字串 → `OrderId` → 詳情載入。

# 專有名詞中英對照

前面各章出現的英文術語，中文怎麼說。

## 為什麼 Order 進 React 還會痛

- 屬性（props）
- 斷言（type assertion）：`as`
- 自動 JSX 轉換（automatic JSX runtime）：`jsx: react-jsx`
- 內建屬性（IntrinsicAttributes）：`key` 屬於此類
- 未知（unknown）
- 任意（any）
- 邊界（boundary）
- 執行期（runtime）
- 編譯期（compile time）

## Props 與 readonly

- 唯讀（readonly）
- 回呼（callback）
- 子節點（children）
- 可渲染節點（ReactNode）
- 參照（ref）
- 轉發參照（forwardRef）
- 參照型別（Ref／RefObject）
- 函式元件型別（FunctionComponent／FC）
- 元件屬性型別（ComponentProps／ComponentPropsWithoutRef）
- 泛型元件（generic component）
- 互斥屬性（mutually exclusive props）

## Hooks 型別

- 狀態鉤子（useState）
- 型別推斷（type inference）
- 型別註記（type annotation）
- 降階器／歸約器（useReducer）
- 動作（action）
- 參照鉤子（useRef）
- 判別聯合（discriminated union）
- 情境（Context）與提供者（Provider）
- 自訂鉤子（custom hook）
- 常數斷言（const assertion）：`as const`
- 元組（tuple）

## Events 與表單

- 表單事件（FormEvent）
- 變更事件（ChangeEvent）
- 受控元件（controlled component）
- 非受控元件（uncontrolled component）
- 表單資料（FormData）
- 安全解析（safeParse）
- 結果型別（Result）
- 草稿（draft）
- 事件處理函式型別（EventHandler）

## Discriminated Unions 在 JSX

- 縮小／窄化（narrowing）
- 判別欄位（discriminant）
- 窮盡檢查（exhaustiveness checking）
- 不可能值（never）
- 型別謂詞（type predicate）：`value is T`
- 條件渲染（conditional rendering）
- 別名條件（aliased condition）

## 邊界組裝

- 資料抓取（fetch）
- 品牌型別（branded type）
- 訂單編號品牌（OrderId）
- 應用程式介面錯誤（ApiError）
- 路由參數（route parameter）
- 綱要／架構（schema）
- 框架無關（framework-agnostic）
`}