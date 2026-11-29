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
有檔名的程式碼區塊可存成同名檔案。型別檢查用 `tsc`（本篇關鍵片段在 TypeScript 7.0.2 + React 19 型別下驗證過）。執行期行為以瀏覽器 DevTools 的 Console／Elements 對照；本篇不另開建置伺服器。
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
  // order.status = 'shipped'; // 若 Order.status 未標 readonly，這行仍可能過；見下文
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

export function MutateDemo({ order, items }: Props) {
  // 擋：重指派 props 綁定的識別名（視解構寫法；此處示範對參數物件）
  // 下列以未解構的 props 說明更清楚：
  return null;
}

export function MutateDemoProps(props: Props) {
  // props.order = props.order; // 若 Props.order 是 readonly，重指派 props.order 會被擋
  // props.items.push(...): readonly 陣列沒有 push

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

  // 推斷過窄：字面量 'draft'，setStatus('placed') 會失敗 → 要標聯合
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
- 字串字面量初始值會推成該字面量型別，不是整個聯合。`OrderStatus` 這種聯合要顯式標註。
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
- 標成 `any` 或省略標註時，嚴格設定下常推成較寬的事件；一但存取 `e.target.value` 就可能碰到 `EventTarget` 沒有 `value` 的錯誤。
- `FormEvent<HTMLFormElement>`：`preventDefault` 有型別；搭配 `e.currentTarget` 可做 `FormData`。

{% note warning %}
**target 與 currentTarget**
在冒泡場景，`e.target` 可能是內部子節點；取表單值時優先 `e.currentTarget`（綁定 listener 的那顆）。受控 input 的 `onChange` 通常 `target` 就是該 input，實務上兩者常相同，但型別與語意上要分清。
{% endnote %}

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

## 錯：提早解構、錯用布林組合

```tsx PaymentBadge-narrow-fail.tsx
// PaymentBadge-narrow-fail.tsx —— 會丟掉縮小的寫法
import type { PaymentStatus } from './order-model';

export function BadDestructure(payment: PaymentStatus) {
  const { kind } = payment;
  // 只解構 kind 時，payment 其餘欄位不會一起被縮小
  if (kind === 'paid') {
    // return <p>{payment.paidAt}</p>; // 常仍報：PaymentStatus 上沒有 paidAt
    return <p>{kind}</p>;
  }
  return null;
}

export function BadBoolean({ payment }: { payment: PaymentStatus }) {
  const isPaid = payment.kind === 'paid';
  if (isPaid) {
    // 布林變數通常不保留 narrowing
    // return <p>{payment.paidAt}</p>;
    return <p>paid?</p>;
  }
  return null;
}

export function OkInline({ payment }: { payment: PaymentStatus }) {
  if (payment.kind === 'paid') {
    return <p>{payment.paidAt}</p>;
  }
  if (payment.kind === 'failed') {
    return <p>{payment.reason}</p>;
  }
  return <p>{payment.kind}</p>;
}
```

**解析**

- 直接對 `payment.kind === 'paid'` 判斷，並在同一作用域使用 `payment`：縮小有效，`paidAt` 可讀。
- 先 `const isPaid = ...` 再 `if (isPaid)`：TypeScript 一般不會把布林變數反推回判別欄位（除非用可分析的型別謂詞）。
- 只解構 `kind`：判別資訊脫離了原物件，`payment` 往往保持聯合全形。需要欄位時，解構整個物件或在分支內再取。

{% note info %}
**JSX 裡的 && 與三元**
`payment.kind === 'paid' && <p>{payment.paidAt}</p>` 在同一表達式內通常有效。拆成中間變數就可能失效。不確定時，用 `switch` 或提前 `if` return，意圖最清楚。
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

## Hooks 型別

- 狀態鉤子（useState）
- 型別推斷（type inference）
- 型別註記（type annotation）
- 降階器／歸約器（useReducer）
- 動作（action）
- 參照鉤子（useRef）
- 判別聯合（discriminated union）

## Events 與表單

- 表單事件（FormEvent）
- 變更事件（ChangeEvent）
- 受控元件（controlled component）
- 非受控元件（uncontrolled component）
- 表單資料（FormData）
- 安全解析（safeParse）
- 結果型別（Result）
- 草稿（draft）

## Discriminated Unions 在 JSX

- 縮小／窄化（narrowing）
- 判別欄位（discriminant）
- 窮盡檢查（exhaustiveness checking）
- 不可能值（never）
- 型別謂詞（type predicate）：`value is T`
- 條件渲染（conditional rendering）

## 邊界組裝

- 資料抓取（fetch）
- 品牌型別（branded type）
- 訂單編號品牌（OrderId）
- 應用程式介面錯誤（ApiError）
- 路由參數（route parameter）
- 綱要／架構（schema）
- 框架無關（framework-agnostic）
`}