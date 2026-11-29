---
title: 'TypeScript 7.0.2 上線與驗證：Runtime Validation、Branded Types 與 CI'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
  - JavaScript
  - Zod
date: 2026-12-31 12:00:00
updated: 2026-11-29 12:45:00
---

![](assets/images/banner/typescript.png)

TypeScript 7 系列的第四篇：OrderDesk 的訂單 API 要上線了。前三篇的型別都活在「編譯期」，這一篇處理的是型別擋不住的那一半：從外面進來的資料。閱讀順序：型別編譯後消失（髒 JSON 打進 Order）→ 執行期驗證與型別的接縫 → 錯誤模型（throw 還是 Result）→ 品牌型別 → 測試與 CI → 大型 repo 與 7.0 升級 → 框架邊界預告 → 名詞。

<!-- more -->

本系列共五篇：{% post_link typescript-7-foundations 基礎 %} 是型別與函式；{% post_link typescript-7-typesystem 型別系統進階 %} 講泛型與型別運算；{% post_link typescript-7-projects 專案組織 %} 講多專案與模組；本篇是上線與驗證；{% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %} 是設定查表。

本篇鎖定 TypeScript 7.0.2。範例我用 7.0.2 逐檔編譯，並用 5.9.3 再編一次對照：有錯與沒錯的位置完全一致，只有兩處訊息措辭不同（第二章 zod 型別錯誤的字樣、第六章 isolatedDeclarations 的錯誤編號）。真正的差異在第六章：7.0 移除了一批舊設定，而 5.9.3 對它們完全沉默。

驗證函式庫用 zod 4.6.7。它只是示範「接縫」的工具，不是本篇的主角；換成別的函式庫，接縫的位置不會變。

{% note info %}
**範例的跑法**
每個有檔名的程式碼區塊都能存成同名檔案，放在 `src/`。環境是 Node.js 24.21.0 與 TypeScript 7.0.2，`.ts` 直接用 `node src/xxx.ts` 執行（只刪型別、不檢查，見基礎篇）。專案設定比基礎篇多兩行，見下方的 `tsconfig.json`。
{% endnote %}

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "types": ["node"],
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

多出來的兩行：`types: ["node"]`（測試要用 `node:test`；7.0 不再自動載入 `@types/*`），與 `allowImportingTsExtensions`（Node 直接跑 `.ts` 時，相對路徑的 import 必須寫 `.ts`）。後者只能搭配 `noEmit` 或 `emitDeclarationOnly`，否則 `tsc` 報 `TS5096`；需要產出 JavaScript 的專案怎麼處理 import 的副檔名，留給 {% post_link typescript-7-projects 專案組織 %}。

# 型別編譯後消失：髒 JSON 打進 Order

型別宣告在執行期到底剩下什麼、OrderDesk 的 `POST /orders` 實際上會收到哪些不符合 `Order` 的資料，以及為什麼「型別都對」不等於「資料是對的」。

## 一包通過編譯的髒資料

OrderDesk 現在有一個 HTTP 入口：客戶端送 JSON，伺服器 `JSON.parse` 之後交給後面一整串用 `Order` 型別寫好的函式。下面這份 `dirty.ts` 用一個字串模擬請求的 body，每一個欄位都和型別宣告對不上：

```ts dirty.ts
// dirty.ts —— 型別宣告在編譯後消失，髒 JSON 照樣進得來
interface OrderItem {
  sku: string;
  price: number;
  qty: number;
}

interface Order {
  id: string;
  status: 'draft' | 'placed';
  items: OrderItem[];
  payment: { kind: 'pending' } | { kind: 'paid'; paidAt: string };
}

// 模擬 POST /orders 收到的 body：每一欄都和型別宣告對不上
const body = `{
  "id": "A1001",
  "status": "shipped",
  "items": [{ "sku": "KB-87", "price": "2990", "qty": -3 }],
  "payment": { "kind": "paid", "paidAt": "2026-11-29" },
  "isAdmin": true
}`;

const order = JSON.parse(body) as Order; // 編譯器：好的

function calcTotal(o: Order): number {
  return o.items.reduce((sum, item) => sum + item.price * item.qty, 0);
}

console.log('型別只允許 draft | placed，執行期 status 是', order.status);
console.log('價格執行期型別', typeof order.items[0].price);
console.log('應付', calcTotal(order));
console.log('客戶端自稱已付款', order.payment.kind === 'paid');
console.log('存回資料庫的 JSON', JSON.stringify(order));
```

```bash terminal
tsc
node src/dirty.ts
```

```text
型別只允許 draft | placed，執行期 status 是 shipped
價格執行期型別 string
應付 -8970
客戶端自稱已付款 true
存回資料庫的 JSON {"id":"A1001","status":"shipped","items":[{"sku":"KB-87","price":"2990","qty":-3}],"payment":{"kind":"paid","paidAt":"2026-11-29"},"isAdmin":true}
```

**解析**

- `tsc` 零錯誤、零警告。問題全部在執行期。
- 狀態：型別只允許 `draft | placed`，執行期是 `shipped`。後面任何 `switch (order.status)` 都會走到沒有人預期的分支。
- 價格：宣告是 `number`，執行期是字串 `"2990"`。`"2990" * -3` 被隱式轉換成數字，所以 `calcTotal` 不報錯，算出 -8970：應付金額是負的，這就是「用負數量換退款」的攻擊形狀。
- 付款：客戶端自己寫了 `payment.kind: 'paid'`。如果後面的程式相信 `Order` 型別，就會把一張沒付錢的單當成已付款。
- 多餘欄位：`isAdmin` 沒有出現在任何型別裡，卻原封不動留在物件上，`JSON.stringify` 之後又寫回資料庫。
- 第一個斷言是整件事的起點：`JSON.parse` 回傳 `any`，`as Order` 是你對編譯器說「相信我」，編譯器就相信了（基礎篇第三章已經看過它的最小版）。

## 型別在編譯後剩下什麼

把同一個檔案編譯成 JavaScript，看看哪些東西還活著：

```bash terminal
tsc src/dirty.ts --ignoreConfig --outDir out --target esnext --module esnext --moduleDetection force --strict
```

```js out/dirty.js
// 模擬 POST /orders 收到的 body：每一欄都和型別宣告對不上
const body = `{
  "id": "A1001",
  "status": "shipped",
  "items": [{ "sku": "KB-87", "price": "2990", "qty": -3 }],
  "payment": { "kind": "paid", "paidAt": "2026-11-29" },
  "isAdmin": true
}`;
const order = JSON.parse(body); // 編譯器：好的
function calcTotal(o) {
    return o.items.reduce((sum, item) => sum + item.price * item.qty, 0);
}
console.log('型別只允許 draft | placed，執行期 status 是', order.status);
console.log('價格執行期型別', typeof order.items[0].price);
console.log('應付', calcTotal(order));
console.log('客戶端自稱已付款', order.payment.kind === 'paid');
console.log('存回資料庫的 JSON', JSON.stringify(order));
export {};
```

**解析**

- `interface OrderItem`、`interface Order` 整段消失，`: Order` 與 `as Order` 也都被刪掉。型別擦除（type erasure）之後，執行期的程式不知道 `Order` 這個東西存在過。
- 輸出只剩 JavaScript 本來就有的檢查：`typeof`、`===`、`in`。要在執行期檢查資料，只能自己寫這些，或用別人寫好的。
- 命令列多了 `--ignoreConfig`。這是 7.0.2 的行為：目錄裡有 `tsconfig.json`、命令列又指定檔案時，`tsc` 會報 `error TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline. Use '--ignoreConfig' to skip this error.`。我對 5.9.3 跑同樣的命令（不加旗標），它不報這個錯，而是默默忽略 `tsconfig.json`，連 `types: ["node"]` 都沒生效，反而自動載入了 `@types/node`。如果你的腳本有「`tsc 某檔案`」這種寫法，升級時會在這裡第一個撞到。

## 邊界清單：哪些資料「不是這個編譯器產生的」

只要資料不是在同一次編譯、同一個型別系統裡產生的，它進來時的型別就是 `unknown`，不管 API 簽名上怎麼寫。OrderDesk 有這幾個邊界：

- HTTP 請求的 body、query、header、路由參數：客戶端想送什麼就送什麼。
- 金流 webhook：對方的程式、對方的版本，欄位可能改名、數字可能變字串（基礎篇的 `amount: "2990"`）。
- 資料庫的 JSON 欄位、快取、訊息佇列：寫入時是舊版程式，讀出時是新版型別。
- 前端的 `localStorage`、URL 參數、表單值：使用者隨時可以手動改。
- 第三方 API 的回應與環境變數：版本會變，環境變數永遠是字串或 `undefined`。

{% mermaid graph TB %}
EXT["外部資料<br/>HTTP body、webhook、DB JSON、環境變數"] --> RAW["unknown<br/>JSON.parse 的結果"]
RAW --> GATE{"邊界：驗證<br/>通過才往下"}
GATE -->|"通過"| TYPED["Order<br/>內部函式全部信任這個型別"]
GATE -->|"不通過"| REJ["拒絕：422<br/>附上哪一欄錯"]
RAW -.->|"as Order"| BYPASS["同樣叫 Order<br/>但沒有任何人檢查過"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef miss fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class EXT,RAW base
class GATE limit
class TYPED,REJ hit
class BYPASS miss
{% endmermaid %}

**怎麼選：驗在哪裡、驗幾次**

- 邊界驗一次，內部信任型別。內部函式之間不要重複驗證，那只是在掩飾邊界沒做好。
- 「資料從哪裡來」比「型別叫什麼」重要：凡是跨過程序、跨過網路、跨過儲存的資料，都當作 `unknown`。
- 型別宣告是你和編譯器的約定，驗證是你和外部世界的約定。兩者缺一，整串型別安全只是樓上的空中樓閣。

{% note warning %}
**型別是文件加上編譯期檢查，不是防線**
`as Order` 這種斷言在邊界上等於沒有邊界。Code review 看到 `JSON.parse(...) as X`、`await res.json() as X`，就該當成「這裡沒有驗證」來處理。第六章會看到怎麼讓 lint 自動抓。
{% endnote %}

回到 OrderDesk：現在你知道問題的形狀了：一個叫 `Order` 的型別，背後可能是任何東西。下一章把驗證接上去，並看清楚「驗證」與「型別」之間那條縫。

# 執行期驗證與型別接縫

驗證函式與型別宣告怎麼接在一起、斷言與驗證的差別在哪裡、以及用手寫或函式庫兩種方式時，編譯器各自管得到什麼、管不到什麼。

## 接縫的最小版：一個 unknown 進、T 出的函式

驗證的本質只有一件事：一個函式，吃 `unknown`，要嘛回傳 `T`，要嘛告訴你哪裡錯。下面不靠任何套件，用不到 50 行寫出最小版，順便把「接縫」看清楚：

```ts mini-parse.ts
// mini-parse.ts —— 不靠套件：驗證函式就是「unknown 進、T 出」的一個函式
export type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };
export type Parse<T> = (input: unknown) => Result<T, string>;

export const str: Parse<string> = (x) =>
  typeof x === 'string' ? { ok: true, value: x } : { ok: false, error: `預期 string，收到 ${typeof x}` };

export const int: Parse<number> = (x) =>
  Number.isInteger(x) ? { ok: true, value: x as number } : { ok: false, error: `預期整數，收到 ${JSON.stringify(x)}` };

export const oneOf =
  <const T extends readonly string[]>(...options: T): Parse<T[number]> =>
  (x) =>
    options.some((o) => o === x)
      ? { ok: true, value: x as T[number] }
      : { ok: false, error: `預期 ${options.join(' | ')}，收到 ${JSON.stringify(x)}` };

export const obj =
  <S extends Record<string, Parse<unknown>>>(shape: S): Parse<{ [K in keyof S]: S[K] extends Parse<infer T> ? T : never }> =>
  (x) => {
    if (typeof x !== 'object' || x === null) return { ok: false, error: '預期物件' };
    const out: Record<string, unknown> = {};
    for (const [key, parse] of Object.entries(shape)) {
      const r = parse((x as Record<string, unknown>)[key]);
      if (!r.ok) return { ok: false, error: `${key}：${r.error}` };
      out[key] = r.value;
    }
    return { ok: true, value: out as { [K in keyof S]: S[K] extends Parse<infer T> ? T : never } };
  };

// 型別從檢查「長」出來：不用另外寫 interface
const parseItem = obj({ sku: str, qty: int });
type Item = typeof parseItem extends Parse<infer T> ? T : never;
const sample: Item = { sku: 'KB-87', qty: 1 };
console.log(sample, parseItem({ sku: 'KB-87', qty: '1' }), parseItem({ sku: 'KB-87', qty: 1, extra: true }));

// 縫隙：驗證函式的內容 tsc 管不到。這個函式簽名漂亮，但什麼都沒驗
export const parseItemLying: Parse<Item> = (x) => ({ ok: true, value: x as Item });
console.log(parseItemLying('隨便什麼'));
```

```bash terminal
node src/mini-parse.ts
```

```text
{ sku: 'KB-87', qty: 1 } { ok: false, error: 'qty：預期整數，收到 "1"' } { ok: true, value: { sku: 'KB-87', qty: 1 } }
{ ok: true, value: '隨便什麼' }
```

**解析**

- `Parse<T>` 是整個接縫的形狀：函式簽名承諾「成功時你會拿到 `T`」。承諾的內容是型別，兌現承諾的是函式本體裡那些 `typeof`、`Number.isInteger`。
- `int`、`oneOf` 裡的 `as` 是整份檔案裡少數該存在的斷言：前一行才檢查過，斷言只是把檢查結果告訴編譯器（`Number.isInteger` 不是型別守衛，編譯器自己看不出來）。斷言與檢查必須長在一起。
- `obj` 把每個欄位的 `Parse<T>` 組成物件的 `Parse<...>`，`Item` 型別是從檢查推出來的，不是另外手寫的。型別與檢查同源，是下一節函式庫的核心賣點。
- 倒數第二行：多餘的 `extra` 被丟掉了（`out` 只收 `shape` 裡有的鍵），輸出 `{ sku: 'KB-87', qty: 1 }`。
- 最後兩行是接縫的真相：`parseItemLying` 的簽名是 `Parse<Item>`，編譯器完全接受，函式本體卻是「全部放行」，輸出 `{ ok: true, value: '隨便什麼' }`。`tsc` 檢查的是「簽名和使用方式一致」，從不檢查「函式本體是否真的兌現簽名」。這就是型別與驗證之間的縫。

## 用 zod：宣告一次，檢查與型別同源

手寫的缺點是你要自己維護檢查、錯誤路徑、巢狀、陣列、聯合。函式庫把這些做完，並把型別從 schema 推出來。下面是 OrderDesk 的 `Order` 用 zod 重寫：

```ts order-schema.ts
// order-schema.ts —— 以 zod 宣告一次：檢查邏輯與型別同源
import { z } from 'zod';

export const OrderItemSchema = z.object({
  sku: z.string().min(1),
  price: z.number().int().nonnegative(),
  qty: z.number().int().positive(),
});

export const PaymentSchema = z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('pending') }),
  z.object({ kind: z.literal('paid'), paidAt: z.string() }),
]);

export const OrderSchema = z.object({
  id: z.string().regex(/^A\d{4,}$/),
  status: z.enum(['draft', 'placed']),
  items: z.array(OrderItemSchema).min(1),
  payment: PaymentSchema,
});

// 型別不再手寫，從 schema 推出來
export type Order = z.infer<typeof OrderSchema>;
```

用上一章的同一包髒資料，並排比較斷言與驗證：

```ts parse-vs-cast.ts
// parse-vs-cast.ts —— 同一包髒 JSON：斷言 vs 驗證
import { OrderSchema, type Order } from './order-schema.ts';

const body = `{
  "id": "A1001",
  "status": "shipped",
  "items": [{ "sku": "KB-87", "price": "2990", "qty": -3 }],
  "payment": { "kind": "paid", "paidAt": "2026-11-29" },
  "isAdmin": true
}`;
const raw: unknown = JSON.parse(body);

// 斷言：編譯器零意見，髒資料整包進系統
const casted = raw as Order;
console.log('斷言後 status =', casted.status, '| isAdmin =', 'isAdmin' in casted);

// 驗證：失敗就停在入口，並說明哪一欄錯
const result = OrderSchema.safeParse(raw);
if (!result.success) {
  for (const issue of result.error.issues) console.log(issue.path.join('.'), '→', issue.message);
} else {
  const order = result.data; // 型別：Order，而且是真的
  console.log(order.id);
}

// 好資料：多餘欄位（isAdmin）預設被丟掉
const good = OrderSchema.parse({
  id: 'A1002',
  status: 'draft',
  items: [{ sku: 'MS-02', price: 890, qty: 2 }],
  payment: { kind: 'pending' },
  isAdmin: true,
});
console.log(JSON.stringify(good));
```

```bash terminal
node src/parse-vs-cast.ts
```

```text
斷言後 status = shipped | isAdmin = true
status → Invalid option: expected one of "draft"|"placed"
items.0.price → Invalid input: expected number, received string
items.0.qty → Too small: expected number to be >0
{"id":"A1002","status":"draft","items":[{"sku":"MS-02","price":890,"qty":2}],"payment":{"kind":"pending"}}
```

**解析**

- `raw: unknown`：`JSON.parse` 的 `any` 一進來就被收窄成 `unknown`，之後非驗證不能用。這一行本身就是邊界的起點。
- `raw as Order`：編譯器沒意見，執行期 `status` 是 `shipped`、`isAdmin` 還在。型別叫 `Order`，內容是髒的。
- `safeParse`：失敗時不丟例外，回傳 `{ success: false, error }`，`issues` 帶著欄位路徑（`items.0.price`）與原因。三個錯一次回報，你可以原樣整理成 422 的內容。
- 通過時 `result.data` 的型別是 `Order`，而且這次是真的：它是 zod 檢查過、重新組裝出來的物件。
- 預設行為是丟掉多餘欄位：`isAdmin` 在最後一行的輸出裡不見了。這同時解決「多餘欄位被寫回資料庫」的問題。
- 錯誤訊息的英文是函式庫產生的，欄位路徑與原因可以給開發者看，要不要原樣回給最終使用者，是你的產品決定。

**易混點：strip 與 strict**

預設的 `z.object` 把不認識的欄位丟掉（strip）。如果你要的是「多了就拒絕」，用 `z.strictObject`：

```ts strict-object.ts
// strict-object.ts —— 多餘欄位：靜默丟掉，或直接拒絕
import { z } from 'zod';

const Loose = z.object({ id: z.string() });
const Strict = z.strictObject({ id: z.string() });
const body = { id: 'A1001', isAdmin: true };

console.log(Loose.safeParse(body).data);
console.log(Strict.safeParse(body).error?.issues[0]?.message);
```

```text
{ id: 'A1001' }
Unrecognized key: "isAdmin"
```

- 對外公開的 API，客戶端送了不認識的欄位多半是版本落差，丟掉比較寬容；對內部服務之間的合約，拒絕能更早發現雙方不一致。兩者是策略選擇，不是對錯。

## 縫隙還剩下什麼：三種你仍然要自己顧的地方

型別和 schema 同源之後，縫變小了，但沒有消失。下面這份 `schema-seam.ts` 集中三種情況。前兩種發生在「手寫 interface 與 schema 並存」的專案（例如 interface 是歷史包袱、schema 是新加的），第三種發生在任何用了 `transform` 的專案：

```ts schema-seam.ts
// schema-seam.ts —— 手寫型別與 schema 並存時，縫在哪裡
import { z } from 'zod';

interface Order {
  id: string;
  status: 'draft' | 'placed' | 'shipped';
}

// 縫隙一：schema 的輸出比 interface 寬 → 編譯器擋下
const tooWide: z.ZodType<Order> = z.object({
  id: z.string(),
  status: z.enum(['draft', 'placed', 'shipped', 'archived']),
});

// 縫隙二：schema 的輸出比 interface 窄 → 編譯器放行，shipped 的訂單卻永遠驗證失敗
const tooNarrow: z.ZodType<Order> = z.object({
  id: z.string(),
  status: z.enum(['draft', 'placed']),
});
console.log(tooNarrow.safeParse({ id: 'A1001', status: 'shipped' }).success);

// 縫隙三：入口形狀與出口形狀不同（金流送字串，系統內用數字）
const WebhookSchema = z.object({
  orderId: z.string(),
  amount: z.string().regex(/^\d+$/).transform(Number),
});
type WebhookIn = z.input<typeof WebhookSchema>;
type WebhookOut = z.output<typeof WebhookSchema>;

const wire: WebhookIn = { orderId: 'A1001', amount: '2990' };
const inside: WebhookOut = WebhookSchema.parse(wire);
console.log(typeof wire.amount, typeof inside.amount);
```

```text
src/schema-seam.ts(10,7): error TS2322: Type 'ZodObject<{ id: ZodString; status: ZodEnum<{ archived: "archived"; draft: "draft"; placed: "placed"; shipped: "shipped"; }>; }, $strip>' is not assignable to type 'ZodType<Order, unknown, $ZodTypeInternals<Order, unknown>>'.
  The types of '_zod.output.status' are incompatible between these types.
    Type '"archived" | "draft" | "placed" | "shipped"' is not assignable to type '"draft" | "placed" | "shipped"'.
      Type '"archived"' is not assignable to type '"draft" | "placed" | "shipped"'.
```

```bash terminal
node src/schema-seam.ts
```

```text
false
string number
```

**解析**

- 縫隙一：把註記 `z.ZodType<Order>` 加在 schema 上，是讓編譯器核對兩邊的辦法。schema 比 interface 寬（多了 `archived`），`tsc` 當場擋下。這個訊息的字樣在 5.9.3 略有不同（我對照時看到的是 `_output.status`，且聯合順序不同），但同樣的行同樣被擋。
- 縫隙二：反過來，schema 比 interface 窄，編譯器放行。結果是 `shipped` 的訂單在邊界永遠被拒絕，輸出 `false`。這個方向 `tsc` 看不出來，要靠測試（第五章）。
- 縫隙三：`transform` 讓入口與出口形狀不同。`z.input` 是 `wire` 的型別（`amount: string`），`z.output` 才是進系統後的型別（`amount: number`），輸出 `string number` 證實兩邊真的不一樣。把「進來的型別」與「出來的型別」搞混，是 schema 用久了最常見的 bug。
- 「手寫 interface 加 schema」是過渡形態。能選的話，新專案直接以 schema 為唯一來源，型別用 `z.infer` 推，縫隙一與縫隙二就不會出現。

**怎麼選：手寫、函式庫、還是兩者並存**

- 一兩個欄位的簡單驗證：手寫守衛（基礎篇的 `isPaymentWebhook`）夠用，零依賴。
- 巢狀的物件、陣列、聯合，而且要回報欄位路徑：用函式庫。手寫守衛少檢查一個欄位等於斷言，物件一深就失控。
- 已有大量手寫 interface 的舊專案：保留 interface，在 schema 上加 `z.ZodType<T>` 註記，讓編譯器核對寬的那個方向；窄的方向用測試補。
- 新專案：schema 是唯一來源，`type X = z.infer<typeof XSchema>`。
- 要不要換別的驗證函式庫：概念完全相同（一個 `unknown -> T` 的函式，加上從宣告推出型別）。本篇只驗證了 zod 4.6.7，其餘函式庫的 API 與行為我沒有實測，不替它們背書。

{% note info %}
**驗證放在哪裡**
放在邊界：路由處理函式的第一行、webhook 入口、讀資料庫的 repository 內側。不要放在領域函式裡（`calcPayable` 不該懂 JSON），也不要在每一層重複 parse。`parse` 之後，剩下的程式只看到 `Order`。
{% endnote %}

回到 OrderDesk：現在入口有了驗證，`Order` 這個型別終於有人替它負責。不過 `safeParse` 只是處理「資料格式不合」這一種失敗。下單還有庫存不足、金流拒刷，這些失敗該怎麼放進型別，是下一章。

# 錯誤模型：throw 還是 Result

下單流程裡的各種失敗，哪些該用例外（throw）、哪些該放進回傳型別，以及怎麼讓「漏處理一種失敗」變成編譯錯誤。

## 全用 throw：簽名不說實話

先看多數人的第一版：所有失敗都 `throw`。

```ts place-order-throw.ts
// place-order-throw.ts —— 全用 throw：簽名沒說會失敗，catch 拿到 unknown
import { z } from 'zod';

const PlaceOrderSchema = z.object({
  items: z.array(z.object({ sku: z.string().min(1), qty: z.number().int().positive() })).min(1),
});

const stock = new Map([['KB-87', 5]]);

export class PlaceOrderFailure extends Error {
  code: 'invalid_input' | 'unknown_sku' | 'out_of_stock';
  constructor(code: PlaceOrderFailure['code'], message: string) {
    super(message);
    this.code = code;
  }
}

// 簽名只有 Promise<string>，看不出會失敗、也看不出怎麼失敗
export async function placeOrder(input: unknown): Promise<string> {
  const parsed = PlaceOrderSchema.safeParse(input);
  if (!parsed.success) throw new PlaceOrderFailure('invalid_input', parsed.error.message);
  for (const { sku, qty } of parsed.data.items) {
    const available = stock.get(sku);
    if (available === undefined) throw new PlaceOrderFailure('unknown_sku', sku);
    if (available < qty) throw new PlaceOrderFailure('out_of_stock', sku);
  }
  return 'A1001';
}

// 呼叫端：忘了 try/catch，tsc 不會提醒；寫了 catch，e 是 unknown
export async function handler(body: unknown): Promise<number> {
  try {
    await placeOrder(body);
    return 201;
  } catch (e) {
    console.log(e.code);
    if (e instanceof PlaceOrderFailure) return e.code === 'out_of_stock' ? 409 : 422;
    throw e;
  }
}

console.log(await handler({ items: [{ sku: 'KB-87', qty: 99 }] }));
```

```text
src/place-order-throw.ts(36,17): error TS18046: 'e' is of type 'unknown'.
```

```bash terminal
node src/place-order-throw.ts
```

```text
out_of_stock
409
```

**解析**

- `placeOrder` 的簽名是 `Promise<string>`。從簽名看不出它會失敗、會用哪幾種方式失敗。想知道有哪些失敗，只能讀函式本體。
- 呼叫端忘了寫 `try/catch`，`tsc` 完全不會提醒。TypeScript 沒有「受檢例外」（checked exception），丟出什麼從來不在型別裡。
- 寫了 `catch (e)`，`e` 是 `unknown`（基礎篇的 `useUnknownInCatchVariables`）。第 36 行直接取 `e.code` 被擋；要先 `instanceof PlaceOrderFailure` 縮小。
- 執行期輸出 `out_of_stock`、`409`：這份檔案 `tsc` 有錯，Node 照樣剝掉型別執行，再次證明「能跑」與「型別正確」是兩回事。
- 你新增第四種失敗時，呼叫端的 `code === 'out_of_stock' ? 409 : 422` 不會有任何提示：新的失敗默默落進「else」。
- 這個類別用「欄位加建構子賦值」的寫法，而不是參數屬性（`constructor(readonly code: ...)`）。後者會產生執行期程式碼，Node 的只刪型別模式跑不了（基礎篇的 `erasableSyntaxOnly`）。

## Result：把預期內的失敗放進型別

換個角度：「庫存不足」、「金流拒刷」不是意外，是下單這件事本來就會有的結果，應該和成功一樣出現在函式簽名上。做法是回傳一個聯合型別，成功與失敗各一邊，失敗的種類用 `kind` 判別（基礎篇第四章的判別聯合）：

```ts result.ts
// result.ts —— 「預期內的失敗」用回傳值表達
export type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

export const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });
```

```ts place-order.ts
// place-order.ts —— 預期內的失敗進型別；非預期的故障仍然 throw
import { z } from 'zod';
import { err, ok, type Result } from './result.ts';

const PlaceOrderSchema = z.object({
  items: z.array(z.object({ sku: z.string().min(1), qty: z.number().int().positive() })).min(1),
});

export type PlaceOrderError =
  | { kind: 'invalid_input'; issues: string[] }
  | { kind: 'unknown_sku'; sku: string }
  | { kind: 'out_of_stock'; sku: string; available: number }
  | { kind: 'payment_declined'; reason: string };

export interface PlacedOrder {
  id: string;
  total: number;
}

// 金流：拒刷是業務結果（Result）；連線逾時是故障（throw，由最外層記錄並回 500）
export interface Gateway {
  charge(amount: number): Promise<Result<{ chargeId: string }, string>>;
}

const catalog = new Map([
  ['KB-87', { price: 2990, stock: 5 }],
  ['MS-02', { price: 890, stock: 0 }],
]);

export async function placeOrder(input: unknown, gateway: Gateway): Promise<Result<PlacedOrder, PlaceOrderError>> {
  const parsed = PlaceOrderSchema.safeParse(input);
  if (!parsed.success) {
    return err({ kind: 'invalid_input', issues: parsed.error.issues.map((i) => `${i.path.join('.')}：${i.message}`) });
  }
  let total = 0;
  for (const { sku, qty } of parsed.data.items) {
    const product = catalog.get(sku);
    if (product === undefined) return err({ kind: 'unknown_sku', sku });
    if (product.stock < qty) return err({ kind: 'out_of_stock', sku, available: product.stock });
    total += product.price * qty;
  }
  const paid = await gateway.charge(total);
  if (!paid.ok) return err({ kind: 'payment_declined', reason: paid.error });
  return ok({ id: 'A1001', total });
}

function assertNever(value: never): never {
  throw new Error(`未處理的錯誤種類：${JSON.stringify(value)}`);
}

// 錯誤種類 → HTTP：新增 kind 時，這裡會編譯失敗
export function toHttp(error: PlaceOrderError): { status: number; message: string } {
  switch (error.kind) {
    case 'invalid_input':
      return { status: 422, message: error.issues.join('；') };
    case 'unknown_sku':
      return { status: 422, message: `沒有這個商品：${error.sku}` };
    case 'out_of_stock':
      return { status: 409, message: `${error.sku} 只剩 ${error.available} 件` };
    case 'payment_declined':
      return { status: 402, message: error.reason };
    default:
      return assertNever(error);
  }
}
```

跑五種情境：

```ts place-order-run.ts
// place-order-run.ts —— 四種失敗與一種成功
import { err, ok } from './result.ts';
import { placeOrder, toHttp, type Gateway } from './place-order.ts';

const approve: Gateway = { charge: async () => ok({ chargeId: 'ch_1' }) };
const decline: Gateway = { charge: async () => err('卡片餘額不足') };

const cases: [string, unknown, Gateway][] = [
  ['髒資料', { items: [{ sku: 'KB-87', qty: '2' }] }, approve],
  ['沒這個商品', { items: [{ sku: 'XX-00', qty: 1 }] }, approve],
  ['庫存不足', { items: [{ sku: 'KB-87', qty: 9 }] }, approve],
  ['拒刷', { items: [{ sku: 'KB-87', qty: 1 }] }, decline],
  ['成功', { items: [{ sku: 'KB-87', qty: 2 }] }, approve],
];

for (const [label, input, gateway] of cases) {
  const result = await placeOrder(input, gateway);
  console.log(label, '→', result.ok ? result.value : toHttp(result.error));
}
```

```bash terminal
node src/place-order-run.ts
```

```text
髒資料 → {
  status: 422,
  message: 'items.0.qty：Invalid input: expected number, received string'
}
沒這個商品 → { status: 422, message: '沒有這個商品：XX-00' }
庫存不足 → { status: 409, message: 'KB-87 只剩 5 件' }
拒刷 → { status: 402, message: '卡片餘額不足' }
成功 → { id: 'A1001', total: 5980 }
```

**解析**

- 簽名 `Promise<Result<PlacedOrder, PlaceOrderError>>` 把所有預期內的結果寫在外面：你不用讀函式本體，就知道會成功、或是四種失敗之一。
- `placeOrder` 的第二個參數是 `Gateway`（金流介面），測試時換成假的就行。第五章的測試用到。
- 客戶端傳的是 `sku` 與 `qty`，沒有 `price`、沒有 `payment`。總額 5980 = 2990 × 2，來自伺服器的 `catalog`。第一章那種「客戶端自己寫價格、自己宣告付款」的攻擊，在入口的合約設計上就沒有位置。這是「驗證」之外更重要的一層：該由伺服器決定的欄位，不要放進輸入型別。
- `toHttp` 是錯誤種類到 HTTP 狀態的唯一對映。每個 `kind` 帶自己的資料：`out_of_stock` 有 `available`，`payment_declined` 有 `reason`。
- `err({ kind: 'invalid_input', ... })` 的字面量 `'invalid_input'` 不會被拓寬成 `string`，因為回傳型別提供了上下文（基礎篇第四章的拓寬）。

不檢查 `ok` 就拿值，會被擋下：

```ts place-order-misuse.ts
// place-order-misuse.ts —— Result 的呼叫端：不檢查 ok 就拿不到 value
import { ok } from './result.ts';
import { placeOrder } from './place-order.ts';

const result = await placeOrder({ items: [{ sku: 'KB-87', qty: 1 }] }, { charge: async () => ok({ chargeId: 'x' }) });

console.log(result.value.total);

if (!result.ok) {
  console.log(result.error.kind);
} else {
  console.log(result.value.total);
}
```

```text
src/place-order-misuse.ts(7,20): error TS2339: Property 'value' does not exist on type 'Result<PlacedOrder, PlaceOrderError>'.
  Property 'value' does not exist on type '{ ok: false; error: PlaceOrderError; }'.
```

然後新增第五種失敗，看編譯器怎麼逼你補洞（只改 `PlaceOrderError` 這一處）：

```ts place-order.ts
// 變更（其餘不變）：多一種錯誤
export type PlaceOrderError =
  | { kind: 'invalid_input'; issues: string[] }
  | { kind: 'unknown_sku'; sku: string }
  | { kind: 'out_of_stock'; sku: string; available: number }
  | { kind: 'payment_declined'; reason: string }
  | { kind: 'coupon_expired'; code: string };
```

```text
src/place-order.ts(64,26): error TS2345: Argument of type '{ kind: "coupon_expired"; code: string; }' is not assignable to parameter of type 'never'.
```

**解析**

- 沒檢查 `ok` 的 `result.value` 被擋，編譯器還說明「失敗那一邊沒有 `value`」。你只能走 `if (!result.ok)` 或 `if (result.ok)`，這個縮小對 `boolean` 字面量欄位同樣有效。
- 新增 `coupon_expired` 之後，`toHttp` 的 `default` 分支收到的不再是 `never`，`assertNever` 在第 64 行報錯。所有用 `switch (error.kind)` 分流的地方一起報錯，逐一補。這就是用判別聯合表達錯誤的實際回報：失敗種類的清單從文件變成編譯期合約。
- 比較上面兩個版本：throw 版新增失敗不會有任何提示，Result 版逼你處理。

**怎麼選：什麼時候 throw、什麼時候 Result**

- 預期內的業務結果（庫存不足、金流拒刷、輸入不合法、優惠券過期）：Result。呼叫端必須處理，而且你希望它處理。
- 程式本身的錯誤與不可能發生的狀態（`assertNever`、不變量被破壞）：throw。它不該被呼叫端「處理」，只該被最外層記錄、回 500。
- 基礎設施故障（連線逾時、資料庫斷線）：throw，除非呼叫端真的有不同的復原路徑。把每個網路錯誤都包進 Result，只會讓每個呼叫端都寫一遍相同的「轉丟回去」。
- 一個函式內兩種都有也很正常：`placeOrder` 對「拒刷」回 Result，對「連線逾時」讓例外穿出去，由最外層的錯誤處理接。
- 第三方函式庫用 throw 時，在邊界一次包成 Result，不要讓例外滲進你的領域層。

**易混點：Result 的代價**

- 每個呼叫端都要檢查，早退的 `if (!r.ok) return r` 會重複出現。這是你用「在型別上看見失敗」換來的成本；失敗路徑少、呼叫端少的函式，用 throw 更直白。
- `Result` 裡的 `E` 放資料（`kind` 加欄位），不放 `Error` 物件：要被序列化、被測試比對的東西，用純物件最好。
- 型別只描述預期內的失敗。它不保證不會有例外，所以最外層仍要有一個兜底的 `try/catch` 或框架的錯誤處理。

回到 OrderDesk：入口驗證、業務失敗、基礎設施故障現在各有位置：資料格式用 `safeParse`，業務結果用 `Result`，故障用例外。下一章處理另一種錯誤：兩個都是 `string` 的 id 被傳反了。

# 品牌型別：OrderId 不是任意字串

兩個都是 `string` 的 id 怎麼讓編譯器分得出來、品牌型別擋得住什麼擋不住什麼，以及它怎麼和驗證接在一起。

## 品牌型別的最小寫法

`OrderId` 與 `Sku` 在執行期都是字串。型別上也都是 `string` 的話，`loadOrder(sku)` 這種傳錯參數的呼叫完全沒有提醒。品牌型別（branded type 或 opaque type）在 `string` 上黏一個只存在於編譯期的標記，讓兩者不能互相指派：

```ts order-id.ts
// order-id.ts —— 品牌型別：編譯期不同、執行期還是 string
import { err, ok, type Result } from './result.ts';

declare const brand: unique symbol;
export type Brand<T, B extends string> = T & { readonly [brand]: B };

export type OrderId = Brand<string, 'OrderId'>;
export type Sku = Brand<string, 'Sku'>;

// 唯一允許 as 的地方：前一行剛驗證過
export function parseOrderId(raw: string): Result<OrderId, string> {
  return /^A\d{4,}$/.test(raw) ? ok(raw as OrderId) : err(`不是合法的訂單編號：${raw}`);
}

export function parseSku(raw: string): Result<Sku, string> {
  return /^[A-Z]{2}-\d{2}$/.test(raw) ? ok(raw as Sku) : err(`不是合法的 SKU：${raw}`);
}
```

```ts order-id-demo.ts
// order-id-demo.ts —— 品牌型別擋下什麼、擋不下什麼
import { parseOrderId, parseSku, type OrderId, type Sku } from './order-id.ts';

function loadOrder(id: OrderId): string {
  return `載入訂單 ${id}`;
}
function findProduct(sku: Sku): string {
  return `查商品 ${sku}`;
}

const idResult = parseOrderId('A1001');
const skuResult = parseSku('KB-87');
if (!idResult.ok || !skuResult.ok) throw new Error('範例資料不該失敗');
const id = idResult.value;
const sku = skuResult.value;

console.log(loadOrder(id), '|', findProduct(sku));

// 擋下 1：沒驗證的 string
loadOrder('A1001');

// 擋下 2：兩種 id 搞混（兩個都是 string，沒有品牌就擋不了）
loadOrder(sku);
findProduct(id);

// 擋不下：as 直接蓋章
loadOrder('亂寫' as OrderId);

// 執行期什麼都沒有：品牌只存在編譯期
console.log(typeof id, JSON.stringify({ id }), id.toLowerCase());
const lower: OrderId = id.toLowerCase();
```

```text
src/order-id-demo.ts(20,11): error TS2345: Argument of type 'string' is not assignable to parameter of type 'OrderId'.
  Type 'string' is not assignable to type '{ readonly [brand]: "OrderId"; }'.
src/order-id-demo.ts(23,11): error TS2345: Argument of type 'Sku' is not assignable to parameter of type 'OrderId'.
  Type 'Sku' is not assignable to type '{ readonly [brand]: "OrderId"; }'.
    Types of property '[brand]' are incompatible.
      Type '"Sku"' is not assignable to type '"OrderId"'.
src/order-id-demo.ts(24,13): error TS2345: Argument of type 'OrderId' is not assignable to parameter of type 'Sku'.
  Type 'OrderId' is not assignable to type '{ readonly [brand]: "Sku"; }'.
    Types of property '[brand]' are incompatible.
      Type '"OrderId"' is not assignable to type '"Sku"'.
src/order-id-demo.ts(31,7): error TS2322: Type 'string' is not assignable to type 'OrderId'.
  Type 'string' is not assignable to type '{ readonly [brand]: "OrderId"; }'.
```

```bash terminal
node src/order-id-demo.ts
```

```text
載入訂單 A1001 | 查商品 KB-87
string {"id":"A1001"} a1001
```

**解析**

- `Brand<string, 'OrderId'>` 是 `string & { readonly [brand]: 'OrderId' }`：它仍然是字串（字串方法都能用），但多了一個「標記欄位」。`declare const brand: unique symbol` 只是宣告，不產生任何執行期程式碼，所以在 Node 的只刪型別模式下可以直接跑。
- 第 20 行：直接給字面量 `'A1001'` 被擋。要拿到 `OrderId`，只能走 `parseOrderId`。這迫使每個「憑空變出 id」的地方經過驗證函式。
- 第 23、24 行：`loadOrder(sku)` 與 `findProduct(id)` 都被擋，訊息點明標記不同（`"Sku"` 對 `"OrderId"`）。兩個都是字串，沒有品牌就一個都擋不了。
- 第 31 行：`id.toLowerCase()` 回傳的是一般 `string`，品牌不會自動傳染。對品牌值做字串運算之後，想繼續當 `OrderId` 要重新驗證。
- 擋不下的：`'亂寫' as OrderId` 編譯通過。品牌型別的安全上限就是「沒有人亂用 `as`」，所以建構函式（`parseOrderId`）是整個專案唯一該有 `as OrderId` 的地方，其他地方用 lint 擋（第六章）。
- 執行期輸出第二行：`typeof id` 是 `string`，`JSON.stringify` 出來就是普通字串。品牌在編譯後完全消失。這也代表品牌跨不過網路與資料庫：一個 `OrderId` 序列化再讀回來，又是裸字串，要重新 parse。

## 品牌與 schema 接在一起

第二章的 schema 可以直接產出品牌型別，不用另外寫建構函式：

```ts order-schema-branded.ts
// order-schema-branded.ts —— 讓 schema 直接產出品牌型別
import { z } from 'zod';
import { OrderSchema } from './order-schema.ts';

export const OrderIdSchema = z.string().regex(/^A\d{4,}$/).brand<'OrderId'>();
export type OrderId = z.infer<typeof OrderIdSchema>;

export const BrandedOrderSchema = OrderSchema.extend({ id: OrderIdSchema });
export type BrandedOrder = z.infer<typeof BrandedOrderSchema>;

declare const plain: string;
const bad: OrderId = plain;
const parsed: OrderId = OrderIdSchema.parse('A1001');
console.log(parsed);
```

```text
src/order-schema-branded.ts(12,7): error TS2322: Type 'string' is not assignable to type 'string & $brand<"OrderId">'.
  Type 'string' is not assignable to type '$brand<"OrderId">'.
```

**解析**

- `.brand<'OrderId'>()` 讓 `z.infer` 的結果是 `string & $brand<"OrderId">`：驗證通過才拿得到，裸字串被擋（第 12 行）。
- 這個 `OrderId` 與上一節手寫的 `OrderId` 是兩個不同的型別（標記的形狀不同），不能混用。一個專案選一種：用了 zod 的 schema 作為唯一來源，就一路用 `z.infer` 的品牌，不要再手寫一份。

## 樣板字面量型別：格式簡單時的輕量替代

如果編號的格式夠單純，樣板字面量型別（template literal type）不用建構函式也能擋掉一部分錯：

```ts template-id.ts
// template-id.ts —— 樣板字面量型別：格式簡單時的輕量替代
type OrderId = `A${number}`;

const a: OrderId = 'A1001';
const b: OrderId = 'B1001';
const c: OrderId = 'A-1';
const d: OrderId = 'A1e3';
const e: OrderId = 'A';
console.log(a, b, c, d, e);
```

```text
src/template-id.ts(5,7): error TS2322: Type '"B1001"' is not assignable to type '`A${number}`'.
src/template-id.ts(8,7): error TS2322: Type '"A"' is not assignable to type '`A${number}`'.
```

**解析**

- `B1001` 與 `A` 被擋，但 `'A-1'` 與 `'A1e3'` 都通過：`${number}` 的意思是「能被解析成數字的字串」，負數與科學記號都算。它擋的是形狀的大方向，不是格式。
- 它也不分「兩種 id」：`Sku` 若也是 `A${number}` 形狀，兩者仍可互換。要區分語意，還是要品牌。

**怎麼選：要不要品牌**

- 值得：id、金額單位（元與分）、已驗證的 email、已消毒的 HTML。這些都是「型別一樣，但搞混了會出事」的值。
- 不值得：用一次就丟的區域變數、沒有搞混風險的欄位（`note`、`name`）。每個品牌都要一個建構點與一次 parse，濫用只會讓程式碼變重。
- 品牌的真正價值在簽名：函式要求 `OrderId`，就等於向呼叫端宣告「我只收驗證過的」。所以值得品牌的，通常是「流過很多函式的 id」。
- 品牌與 `readonly`、`as const` 的邏輯相同：都是編譯期的意圖聲明。它擋的是誤用，不是惡意；惡意的資料要靠第二章的邊界驗證。

回到 OrderDesk：入口經過 schema，`OrderId` 與 `Sku` 在簽名上就分得開了。這些保證要怎麼保持不被改壞，是下一章。

# 測試與 CI

型別本身怎麼測、驗證邏輯的測試要寫什麼、以及 `tsc` 與測試怎麼接進 CI，讓「型別被悄悄改壞」變成會失敗的 build。

## 型別測試：不執行，只要 tsc 通過

型別也有行為：`Order['status']` 應該是哪些字串、`PlaceOrderError` 該有幾種 `kind`、`OrderId` 該不該接受裸字串。這些行為改壞時，沒有任何執行期的測試會失敗。型別測試的做法很樸素：寫一些「必須通過」與「必須報錯」的型別宣告，交給 `tsc` 檢查。

```ts order-types.type-test.ts
// order-types.type-test.ts —— 型別測試：不執行，只要 tsc 通過就是測試通過
import type { OrderId, Sku } from './order-id.ts';
import type { Order } from './order-schema.ts';
import type { PlaceOrderError } from './place-order.ts';

type Equal<X, Y> = (<T>() => T extends X ? 1 : 2) extends <T>() => T extends Y ? 1 : 2 ? true : false;
type Expect<T extends true> = T;

type Cases = [
  Expect<Equal<Order['status'], 'draft' | 'placed'>>,
  Expect<Equal<PlaceOrderError['kind'], 'invalid_input' | 'unknown_sku' | 'out_of_stock' | 'payment_declined'>>,
  Expect<Equal<Order['payment']['kind'], 'pending' | 'paid'>>,
  Expect<Equal<OrderId extends Sku ? 'same' : 'different', 'different'>>,
];

// 負向測試：這幾行「必須」報錯；一旦不報錯，tsc 反過來報 TS2578
// @ts-expect-error 一般 string 不能直接當 OrderId
const fromString: OrderId = 'A1001';
// @ts-expect-error Sku 不能當 OrderId
const fromSku: OrderId = {} as Sku;

export type { Cases };
export { fromString, fromSku };
```

**解析**

- `Equal<X, Y>` 是一個慣用的型別等式判斷：兩邊「完全相同」才是 `true`。`Expect<T extends true>` 要求參數是 `true`，不然就是編譯錯誤。把它們放在一個元組型別 `Cases` 裡，每個元素是一條斷言，檔案本身不執行。
- 正向測試：驗證 `status` 的聯合成員、錯誤種類的清單、付款的 `kind`。這些都是第二到第四章承諾過的合約。
- 負向測試：`// @ts-expect-error` 標記的那一行必須有錯。`@ts-expect-error` 與 `@ts-ignore` 的差別就在這裡：前者在「底下那行沒有錯」時自己報錯，所以不會留下過期的壓抑。
- 檔名取 `.type-test.ts`，不是 `.test.ts`：下一節的執行期測試用 `*.test.ts` 的 glob 去找檔案，型別測試不該被 Node 當成要執行的測試。它只要在 `tsconfig.json` 的 `include` 裡，`tsc` 就會檢查它。

現在刻意弄壞兩處，看看測試會不會抓到。第一處：schema 的 `status` 多加一個 `shipped`。

```ts order-schema.ts
// 變更（其餘不變）：status 多一個選項
status: z.enum(['draft', 'placed', 'shipped']),
```

```text
src/order-types.type-test.ts(10,10): error TS2344: Type 'false' does not satisfy the constraint 'true'.
```

第二處：把 `OrderId` 的品牌拿掉，改成 `string`。

```ts order-id.ts
// 變更（其餘不變）：品牌被不小心拿掉
export type OrderId = string;
```

```text
src/order-types.type-test.ts(17,1): error TS2578: Unused '@ts-expect-error' directive.
src/order-types.type-test.ts(19,1): error TS2578: Unused '@ts-expect-error' directive.
```

**解析**

- 第一處：`Order['status']` 不再等於 `'draft' | 'placed'`，第 10 行的斷言失敗。誰改了 schema，誰就在 `tsc` 看到這個錯，並被迫決定「這是有意的合約變更」。
- 第二處：品牌拿掉後，`const fromString: OrderId = 'A1001'` 不再有錯，所以 `@ts-expect-error` 變成「多餘」，被 `tsc` 報成 TS2578。負向測試的價值就在這裡：它抓得到「保護被拿掉」，而不只是「出現新錯誤」。

**易混點：Equal 的邊界**

`Equal` 與寬鬆的單向寫法行為不同，用 `equal-pitfall.ts` 看三種情況：

```ts equal-pitfall.ts
// equal-pitfall.ts —— Equal 的邊界
type Equal<X, Y> = (<T>() => T extends X ? 1 : 2) extends <T>() => T extends Y ? 1 : 2 ? true : false;
type Expect<T extends true> = T;

declare function legacy(): any;

// any 不會蒙混過關：回傳 any 的函式，不能通過「回傳 string」的測試
type Case1 = Expect<Equal<ReturnType<typeof legacy>, string>>;

// 結構相同但寫法不同的交集型別，Equal 判為不同
type Case2 = Expect<Equal<{ a: 1 } & { b: 2 }, { a: 1; b: 2 }>>;

// 寬鬆的單向寫法會放過「比預期窄」的型別
type Loose<X, Y> = X extends Y ? true : false;
type Case3 = Expect<Loose<'draft', 'draft' | 'placed'>>;
```

```text
src/equal-pitfall.ts(8,21): error TS2344: Type 'false' does not satisfy the constraint 'true'.
src/equal-pitfall.ts(11,21): error TS2344: Type 'false' does not satisfy the constraint 'true'.
```

- Case1：回傳 `any` 的函式不會被誤判為 `string`，`Equal` 對 `any` 是嚴格的，這是用它而不是 `extends` 的原因。
- Case2：`{ a: 1 } & { b: 2 }` 與 `{ a: 1; b: 2 }` 在結構上相同，`Equal` 卻判為不同。測試交集型別的結果時，要把期望值也寫成同樣的形狀，或改用單一欄位檢查。
- Case3：寬鬆的 `Loose` 沒報錯：`'draft'` 是 `'draft' | 'placed'` 的子集就通過。它只能證明「夠窄」，不能證明「完全相同」，用來測聯合的完整成員會漏。
- 專用的測試工具（Vitest 的 `expectTypeOf`、`tsd`、`expect-type`）包裝了類似的功能。我沒有安裝也沒有測過它們，所以這裡只用不依賴任何套件的寫法，它們的細節請以各自的文件為準。

## 執行期測試：驗證與錯誤模型

第二章的 schema 能擋掉哪些髒資料、第三章的每種失敗是否真的出現，要靠執行期測試。Node 24 內建 `node:test`，不用另外裝測試框架，而且可以直接跑 `.ts`：

```ts order-schema.test.ts
// order-schema.test.ts —— 執行期測試：node:test，不加任何測試框架
import assert from 'node:assert/strict';
import { test } from 'node:test';
import { OrderSchema } from './order-schema.ts';

const valid = {
  id: 'A1001',
  status: 'placed',
  items: [{ sku: 'KB-87', price: 2990, qty: 1 }],
  payment: { kind: 'paid', paidAt: '2026-11-29' },
};

const dirty: [name: string, patch: Record<string, unknown>, path: string][] = [
  ['價格是字串', { items: [{ sku: 'KB-87', price: '2990', qty: 1 }] }, 'items.0.price'],
  ['數量是負數', { items: [{ sku: 'KB-87', price: 2990, qty: -3 }] }, 'items.0.qty'],
  ['沒有明細', { items: [] }, 'items'],
  ['狀態不存在', { status: 'shipped' }, 'status'],
  ['付款種類不存在', { payment: { kind: 'refunded' } }, 'payment.kind'],
  ['編號格式錯', { id: 'a1001' }, 'id'],
];

test('合法資料通過，多餘欄位被丟掉', () => {
  const result = OrderSchema.safeParse({ ...valid, isAdmin: true });
  assert.ok(result.success);
  assert.deepEqual(result.data, valid);
});

for (const [name, patch, path] of dirty) {
  test(`髒資料被擋：${name}`, () => {
    const result = OrderSchema.safeParse({ ...valid, ...patch });
    assert.ok(!result.success);
    assert.ok(result.error.issues.some((i) => i.path.join('.') === path), `應該指到 ${path}`);
  });
}
```

```ts place-order.test.ts
// place-order.test.ts —— 每一種失敗各有一個測試；失敗的種類就是合約
import assert from 'node:assert/strict';
import { test } from 'node:test';
import { placeOrder, toHttp, type Gateway } from './place-order.ts';
import { err, ok } from './result.ts';

const approve: Gateway = { charge: async () => ok({ chargeId: 'ch_1' }) };
const decline: Gateway = { charge: async () => err('卡片餘額不足') };
const one = (sku: string, qty: number) => ({ items: [{ sku, qty }] });

test('成功：總額來自伺服器價目表，不是客戶端', async () => {
  const r = await placeOrder(one('KB-87', 2), approve);
  assert.deepEqual(r, { ok: true, value: { id: 'A1001', total: 5980 } });
});

test('各種失敗的 kind 與 HTTP 狀態', async () => {
  const cases = [
    [one('KB-87', 99), approve, 'out_of_stock', 409],
    [one('XX-00', 1), approve, 'unknown_sku', 422],
    [{ items: [{ sku: 'KB-87', qty: '1' }] }, approve, 'invalid_input', 422],
    [one('KB-87', 1), decline, 'payment_declined', 402],
  ] as const;
  for (const [input, gateway, kind, status] of cases) {
    const r = await placeOrder(input, gateway);
    assert.ok(!r.ok);
    assert.equal(r.error.kind, kind);
    assert.equal(toHttp(r.error).status, status);
  }
});
```

```bash terminal
npm test
```

```text
> test
> node --test "src/**/*.test.ts"

✔ 合法資料通過，多餘欄位被丟掉 (5.77779ms)
✔ 髒資料被擋：價格是字串 (1.098562ms)
✔ 髒資料被擋：數量是負數 (0.412877ms)
✔ 髒資料被擋：沒有明細 (0.448711ms)
✔ 髒資料被擋：狀態不存在 (0.332877ms)
✔ 髒資料被擋：付款種類不存在 (0.267654ms)
✔ 髒資料被擋：編號格式錯 (0.227165ms)
✔ 成功：總額來自伺服器價目表，不是客戶端 (3.64209ms)
✔ 各種失敗的 kind 與 HTTP 狀態 (1.460816ms)
ℹ tests 9
ℹ suites 0
ℹ pass 9
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 259.895529
```

**解析**

- 測試檔本身也是 TypeScript，在 `include` 裡，所以它們也被 `tsc` 檢查。`assert.ok(result.success)` 之後 `result.data` 才存在：`node:assert` 的 `ok` 帶著斷言簽名，縮小在測試裡同樣有效。
- 髒資料的測試是資料驅動的：一個「要打壞哪一欄」的清單，加一個「錯誤應該指到哪個路徑」。新增一種攻擊形狀只要加一行。
- 第一個測試印證前一章：`isAdmin` 在輸出裡不見了，`deepEqual(result.data, valid)` 通過。
- 第二個測試把第三章的每一種失敗各做一次，並檢查 `kind` 與對應的 HTTP 狀態。新增 `kind` 之後，除了 `toHttp` 編譯失敗，這個測試也會提醒你補一個案例。
- 前面「縫隙二」（schema 比 interface 窄，編譯器放行）要靠這類測試補：如果 `shipped` 的訂單應該能通過，就寫一個「合法的 `shipped` 資料通過」的測試。
- 我弄壞第一處（schema 加 `shipped`）之後重跑，`npm test` 有一個失敗：`髒資料被擋：狀態不存在`，因為 `shipped` 現在是合法的。型別測試與執行期測試在同一處同時亮紅燈，這是你希望的訊號。
- `node --test` 的檔案 glob 加了雙引號，讓 Node 自己展開，不同的 shell 行為就一致了。

## 接進 CI

CI 要做的事情很少：安裝、型別檢查、測試。把它們收進同一個腳本，本機與 CI 跑的是同一件事：

```json package.json
{
  "name": "orderdesk",
  "private": true,
  "type": "module",
  "scripts": {
    "typecheck": "tsc",
    "test": "node --test \"src/**/*.test.ts\"",
    "ci": "npm run typecheck && npm test"
  },
  "devDependencies": {
    "@types/node": "^24.19.4",
    "typescript": "7.0.2",
    "zod": "^4.6.7"
  }
}
```

```yaml ci.yml
# .github/workflows/ci.yml
name: ci
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run ci
```

我在乾淨的資料夾裡跑 `npm ci` 加 `npm run ci`，結果 `typecheck` 無輸出、9 個測試全過，結束碼是 0。把第一處刻意的破壞放回去之後再跑一次：

```text
> ci
> npm run typecheck && npm test

> typecheck
> tsc

src/order-types.type-test.ts(10,10): error TS2344: Type 'false' does not satisfy the constraint 'true'.
```

這次 `npm run ci` 的結束碼是 1，而且 `&&` 讓 `typecheck` 失敗後 `npm test` 根本沒有跑。

{% mermaid graph TB %}
PR["Pull request"] --> INST["npm ci<br/>版本鎖定 7.0.2"]
INST --> TC["tsc<br/>型別 + 型別測試（@ts-expect-error）"]
TC -->|"失敗"| STOP1["擋下合併<br/>不用等執行期測試"]
TC -->|"通過"| RT["node --test<br/>驗證與錯誤模型"]
RT -->|"失敗"| STOP2["擋下合併"]
RT -->|"通過"| MERGE["可以合併"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef miss fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class PR,INST base
class TC,RT,MERGE hit
class STOP1,STOP2 miss
{% endmermaid %}

**解析**

- `npm ci`（不是 `npm install`）依 lockfile 安裝，且 `typescript` 在 `package.json` 寫死 `7.0.2`，CI 與本機用同一份編譯器。
- 基礎篇提過 7.0 的 `tsc` 是依平台的原生執行檔，透過 `optionalDependencies` 安裝。CI 若關掉 optional 套件，會裝不到；用 `npm ci` 時別加 `--omit=optional`。
- `ci.yml` 我沒有在 GitHub 上實際執行，只確認了它呼叫的 `npm ci` 與 `npm run ci` 在本機是通的。`actions/checkout`、`actions/setup-node` 的版本號請以你當下的最新穩定版為準。
- `typecheck` 先於 `test`：型別錯誤通常比執行期錯誤便宜、也快得多，先失敗先省時間。

**怎麼選：測什麼**

- 型別測試：只測「合約」，例如聯合的完整成員、公開函式的簽名、品牌是否擋得住。不要測 TypeScript 自己（不用證明 `string` 不是 `number`）。
- 執行期測試：邊界驗證（每種髒資料一行）、錯誤模型（每種 `kind` 一個案例）。純運算的領域函式用一般的單元測試。
- 兩者重疊的地方（例如 `status` 的成員）不用擔心重複：一個保護型別，一個保護行為，改壞時兩者各自亮燈。
- 測試要先在你關心的邊界上，再往內部擴張。邊界的測試最少、價值最高。

回到 OrderDesk：現在有一個每次提交都會跑的檢查，會抓「型別合約被改壞」與「驗證與錯誤模型被改壞」。下一章把視角拉遠：程式碼變多、被別的套件使用、編譯器要升到 7.0 時，要顧哪些事。

# 大型 repo 策略：公開 API 與 7.0 升級

當 OrderDesk 的程式碼被拆成多個套件、被別人使用時，哪些型別是你承諾的 API、怎麼讓變更被看見，以及把編譯器升到 7.0.2 時有哪些事要先查。

## 公開 API 的型別就是合約

假設 OrderDesk 把「計價」拆成一個內部套件 `@orderdesk/pricing`，其他套件（後台、結帳、報表）都會引用它。它的使用者只看得到兩樣東西：執行期的 JavaScript，與 `.d.ts` 型別宣告。後者就是你的 API 合約。套件的設定與入口檔如下：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "types": [],
    "strict": true,
    "declaration": true,
    "emitDeclarationOnly": true,
    "isolatedDeclarations": true,
    "stripInternal": true,
    "rootDir": "src",
    "outDir": "api",
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

```ts pricing.ts
// src/pricing.ts —— 公開 API 的實作檔
export interface PriceLine {
  sku: string;
  amount: number;
}

interface Discount {
  code: string;
  percentOff: number;
}

export function sumLines(lines: readonly PriceLine[]): number {
  return lines.reduce((sum, l) => sum + l.amount, 0);
}

export function applyDiscount(total: number, discount: Discount): number {
  return Math.round(total * (1 - discount.percentOff / 100));
}

/** @internal 只給同套件使用 */
export function debugDump(lines: readonly PriceLine[]): string {
  return JSON.stringify(lines);
}

export const DEFAULT_CURRENCY = 'TWD';
export const FREE_SHIPPING_FROM = 3000;
```

```ts index.ts
// src/index.ts —— 套件唯一入口：只列出你願意承諾的名字
export { applyDiscount, sumLines, DEFAULT_CURRENCY } from './pricing.js';
export type { PriceLine } from './pricing.js';
```

```bash terminal
tsc -p .
```

```ts api/pricing.d.ts
export interface PriceLine {
    sku: string;
    amount: number;
}
interface Discount {
    code: string;
    percentOff: number;
}
export declare function sumLines(lines: readonly PriceLine[]): number;
export declare function applyDiscount(total: number, discount: Discount): number;
export declare const DEFAULT_CURRENCY = "TWD";
export declare const FREE_SHIPPING_FROM = 3000;
export {};
```

**解析**

- 旗標的分工：`declaration` 加 `emitDeclarationOnly` 只輸出 `.d.ts`（JavaScript 交給打包器）；`isolatedDeclarations` 要求每個匯出都有明確的型別，不能靠推斷（下面實測）；`stripInternal` 把標了 `@internal` 的宣告從 `.d.ts` 拿掉（`debugDump` 在輸出裡不見了）。
- `index.ts` 是唯一入口，只列你願意承諾的名字。`FREE_SHIPPING_FROM` 沒有從 `index.ts` 匯出，使用者拿不到它。入口檔的 import 路徑寫 `.js`：這個設定沒開 `allowImportingTsExtensions`，寫 `.ts` 路徑會得到 `TS5097`；而且輸出的 `index.d.ts` 會原樣保留 import 路徑，寫 `.js` 對使用端比較穩。`bundler` 解析會把 `.js` 對回 `.ts`。
- `DEFAULT_CURRENCY` 在 `.d.ts` 裡是 `"TWD"` 這個字面量型別，不是 `string`。改成 `'USD'` 是型別的破壞性變更，不只是值的改變。
- `Discount` 沒有匯出，卻出現在 `applyDiscount` 的簽名裡。使用者匯入不到名字，但可以用 `Parameters<typeof applyDiscount>[1]` 取得它（我在使用端驗證過，沒有錯誤）。它事實上已經是公開 API 的一部分，你只是沒給它名字。
- 我用 5.9.3 編同一個套件，輸出的 `.d.ts` 與 7.0.2 逐檔一致（`diff -r` 無差異）。

先讓 `isolatedDeclarations` 抓一個沒標回傳型別的匯出函式：

```ts pricing.ts
// 變更（其餘不變）：拿掉 sumLines 的回傳型別
export function sumLines(lines: readonly PriceLine[]) {
  return lines.reduce((sum, l) => sum + l.amount, 0);
}
```

```text
src/pricing.ts(13,10): error TS9013: Expression type can't be inferred with --isolatedDeclarations.
```

**解析**

- 7.0.2 的錯誤指在 `return` 的表達式（`TS9013`）。5.9.3 對同一份檔案報的是 `src/pricing.ts(12,17): error TS9007: Function must have an explicit return type annotation with --isolatedDeclarations.`，指在函式名稱、編號也不同。兩邊都擋，但「錯誤編號與位置」不能拿來做腳本比對。
- 這個旗標的價值在大型 repo：每個檔案可以獨立產出 `.d.ts`，不必先載入整個型別圖。代價是匯出的地方都要手寫型別，這其實也是你想要的：公開 API 的型別是你主動寫下的承諾，不是編譯器推出來的副產品。

## 用 d.ts 快照讓 API 變更被看見

最便宜的 API 變更偵測：把輸出的 `.d.ts` 提交進版本控制（或存成基準），每次 CI 重新產出再 `diff`。把 `percentOff` 改成 `string`、把 `DEFAULT_CURRENCY` 改成 `'USD'`，兩者都是破壞性變更，diff 長這樣：

```text
diff -ru api-baseline/pricing.d.ts api/pricing.d.ts
@@ -4,10 +4,10 @@
 }
 interface Discount {
     code: string;
-    percentOff: number;
+    percentOff: string;
 }
 export declare function sumLines(lines: readonly PriceLine[]): number;
 export declare function applyDiscount(total: number, discount: Discount): number;
-export declare const DEFAULT_CURRENCY = "TWD";
+export declare const DEFAULT_CURRENCY = "USD";
 export declare const FREE_SHIPPING_FROM = 3000;
 export {};
```

**解析**

- 這個 diff 抓到了兩件 `tsc` 本身不會報錯的事：套件自己編譯成功，破壞的是使用者。`Discount` 沒匯出也沒關係，它在 `.d.ts` 裡看得到。
- 快照放在 Pull request 裡，審查者看到的是「這次對外的型別差了什麼」，不是一大堆實作檔。
- 它是 diff，不是判斷。要不要算破壞性變更（major 版本），仍然是人決定。

## 使用端看見的邊界：exports 與入口

使用端的視角用一個最小的套件驗證。`package.json` 的 `exports` 只開放入口檔：

```json package.json
{
  "name": "@orderdesk/pricing",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": { "types": "./api/index.d.ts" }
  }
}
```

```ts use.ts
// use.ts —— 套件使用端
import { applyDiscount, sumLines, type PriceLine } from '@orderdesk/pricing';
import { debugDump } from '@orderdesk/pricing';
import type { Discount } from '@orderdesk/pricing';
import { FREE_SHIPPING_FROM } from '@orderdesk/pricing/api/pricing.js';

const lines: PriceLine[] = [{ sku: 'KB-87', amount: 2990 }];
console.log(applyDiscount(sumLines(lines), { code: 'WELCOME10', percentOff: 10 }), debugDump, FREE_SHIPPING_FROM);

type Hidden = Parameters<typeof applyDiscount>[1];
const h: Hidden = { code: 'X', percentOff: 5 };
console.log(h);
```

```text
src/use.ts(3,10): error TS2305: Module '"@orderdesk/pricing"' has no exported member 'debugDump'.
src/use.ts(4,15): error TS2305: Module '"@orderdesk/pricing"' has no exported member 'Discount'.
src/use.ts(5,36): error TS2307: Cannot find module '@orderdesk/pricing/api/pricing.js' or its corresponding type declarations.
```

**解析**

- 第 2 行（`applyDiscount`、`sumLines`、`PriceLine`）沒有錯：這些是承諾的 API。
- 第 3、4 行：`debugDump` 與 `Discount` 沒從入口匯出，使用者拿不到名字。
- 第 5 行：`exports` 沒開放的深層路徑被擋（`TS2307`）。如果沒有 `exports`，使用者可以直接 import 你的內部檔案，之後你改檔名就成了破壞性變更。
- 第 10、11 行沒有錯：`Parameters<typeof applyDiscount>[1]` 仍然拿得到 `Discount` 的形狀，這就是前面說的「沒給名字的公開 API」。要嘛把它匯出、給它名字，要嘛把簽名改成匯出型別；別假設「沒匯出」就等於「不是 API」。

## 升到 7.0.2 的檢查清單

7.0 的差異不在型別系統，而在工具鏈與設定。下面每一項我都在 7.0.2 實測過，並與 5.9.3 對照。

先做一件事：在分支上直接用 7.0.2 跑一次 `tsc`，看它報什麼。不能靠「5.9.3 沒警告」判斷安全，因為 5.9.3 對下面這些設定一概沉默，7.0.2 則直接報錯。我對同一個只有一行程式的專案，逐一加入下列選項，結果是：

- `"baseUrl": "."`：7.0.2 報 `TS5102: Option 'baseUrl' has been removed.`，並提示改用 `"paths": {"*": ["./*"]}`；5.9.3 通過。
- `"moduleResolution": "node10"` 與 `"classic"`：7.0.2 報 `TS5108`，說明該值已移除；5.9.3 通過。
- `"target": "es5"`：7.0.2 報 `TS5108: Option 'target=ES5' has been removed.`；5.9.3 通過。`es3` 則是 7.0.2 報 `TS6046`（只接受 `es6` 到 `esnext`），5.9.3 報 `TS5108`。
- `"downlevelIteration": true`：7.0.2 報 `TS5102`；5.9.3 通過。
- `"esModuleInterop": false` 與 `"allowSyntheticDefaultImports": false`：7.0.2 都報 `TS5108`；5.9.3 通過。
- `"module": "amd"`、`"umd"`、`"system"`：7.0.2 報 `TS5108`；5.9.3 通過。
- `"alwaysStrict": false`：7.0.2 報 `TS5108`；5.9.3 通過。
- `"outFile": "o.js"`：7.0.2 報 `TS5102`；5.9.3 報 `TS6131`（要求 `module` 是 `amd` 或 `system`）。
- `"importsNotUsedAsValues": "remove"`：7.0.2 報 `TS5023: Unknown compiler option`；5.9.3 通過。
- `"experimentalDecorators": true`：兩邊都通過，但這只代表設定被接受。


**解析**

- 重點只有一個：5.9.3 幾乎全部通過，7.0.2 大半報錯。"5.9.3 沒警告"不能當成升級安全的證據。
- 其中 `baseUrl`、`node10` 這類設定在老專案裡非常常見，要先處理。`baseUrl` 的替代方式（`paths` 寫相對路徑）訊息已經告訴你。
- `experimentalDecorators` 只是設定被接受，我沒有實測裝飾器的編譯行為，所以不替它背書。用了它的專案請自己跑過。
- 還有一個行為變更：有 `outDir` 但沒寫 `rootDir` 時，7.0.2 會報 `TS5011: The common source directory of 'tsconfig.json' is './src'. The 'rootDir' setting must be explicitly set to this or another path to adjust your output's file layout.`，而且輸出變成 `api/src/index.d.ts`；5.9.3 沒有報錯，輸出是 `api/index.d.ts`。結論：只要會輸出檔案，就明確寫 `rootDir`。上面的套件設定已經寫了。
- 命令列指定檔案、同時目錄裡有 `tsconfig.json`，7.0.2 報 `TS5112`，要加 `--ignoreConfig`（第一章）。
- 預設值改動（`strict`、`target`、`@types` 不再自動載入）在基礎篇第二章，不重複。

**編譯器與工具鏈：誰還吃舊 API**

- typescript-eslint 8.74.0 的 `peerDependencies` 是 `typescript >=4.8.4 <6.1.0`。我在同一個專案裡裝 `typescript@7.0.2` 加 `typescript-eslint`，`npm i` 直接報 `ERESOLVE`，說找到的是 `typescript@7.0.2`。
- 加上 `--legacy-peer-deps` 強行裝起來後執行 `eslint`，得到：

```text
typescript-eslint does not support TS 7.0.
Please see https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0 to run typescript-eslint using the TS 6 API.
See also https://github.com/typescript-eslint/typescript-eslint/issues/10940 for tracking typescript-eslint's support for TS >=7.1

Oops! Something went wrong! :(

ESLint: 10.16.0

Error: typescript-eslint does not support TS 7.0.
```

- 這和基礎篇講的一致：7.0 的 JavaScript API 搬到 `typescript/unstable/*`，依賴舊 API 的工具（lint、框架 CLI、打包外掛）得各自跟上。你的專案用了哪些、它們支援到哪個版本，要逐一查，我只實測了 typescript-eslint 8.74.0。

那麼「檢查用 7、工具用舊版」可以並存嗎？我實測了一種做法：用 npm 別名同時裝兩份，`typescript` 這個名字留給工具用的 5.9.3，7.0.2 另取別名：

```json package.json
{
  "name": "ts7lint",
  "private": true,
  "type": "module",
  "scripts": {
    "typecheck": "node node_modules/typescript7/bin/tsc",
    "lint": "eslint src",
    "ci": "npm run typecheck && npm run lint"
  },
  "devDependencies": {
    "eslint": "10.16.0",
    "typescript": "5.9.3",
    "typescript-eslint": "8.74.0",
    "typescript7": "npm:typescript@7.0.2"
  }
}
```

```js eslint.config.js
// eslint.config.js —— 用 ESLint 補上 tsc 管不到的「as 蓋章」
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export default defineConfig(
  {
    files: ['src/**/*.ts'],
    languageOptions: {
      parser: tseslint.parser,
      parserOptions: { projectService: true },
    },
    plugins: { '@typescript-eslint': tseslint.plugin },
    rules: {
      '@typescript-eslint/no-unsafe-type-assertion': 'error',
      '@typescript-eslint/no-unsafe-assignment': 'error',
      '@typescript-eslint/consistent-type-definitions': ['error', 'interface'],
    },
  },
  {
    // 品牌型別的建構函式是唯一允許蓋章的檔案
    files: ['src/order-id.ts'],
    rules: { '@typescript-eslint/no-unsafe-type-assertion': 'off' },
  },
);
```

```bash terminal
npm run typecheck
npm run lint
```

```text
> ts7lint@1.0.0 typecheck
> node node_modules/typescript7/bin/tsc

> eslint src

/private/tmp/ts7lint/src/dirty.ts
  24:15  error  Unsafe assertion from `any` detected: consider using type guards or a safer assertion  @typescript-eslint/no-unsafe-type-assertion

✖ 1 problem (1 error, 0 warnings)
```

**解析**

- `typecheck` 走 7.0.2（版本我另外用 `-v` 確認過是 `7.0.2`），零錯誤；`lint` 走 5.9.3 的 API，運作正常。這就是基礎篇提到的「檢查與建置可以分開升」的實際樣子。
- 為什麼腳本寫 `node node_modules/typescript7/bin/tsc`，不寫 `tsc`：兩個套件都宣告了名叫 `tsc` 的可執行檔，`node_modules/.bin/tsc` 只會指向其中一個。我在兩個不同的安裝裡分別看到它指向 5.9.3 與 7.0.2，也就是結果取決於安裝順序。同時裝兩份時，用明確的路徑呼叫，不要信 `.bin`。
- lint 規則補上了第一章與第四章留下的洞：`no-unsafe-type-assertion` 抓到 `JSON.parse(body) as Order`（輸出的 24:15）；品牌型別的建構檔 `order-id.ts` 在設定裡特別關掉這條規則，成為唯一允許蓋章的地方。
- `consistent-type-definitions: ['error', 'interface']` 是基礎篇約定「物件形狀用 `interface`」的自動化版本。我另外放了一個 `export type Coupon = { code: string };` 實測，會報 `Use an interface instead of a type`。
- 這個做法只是「能並存」的一種，不是官方建議；官方的並存做法請看上面訊息裡的那篇公告。

{% mermaid graph TB %}
BASE["現況<br/>5.9.3 + 現有 CI"] --> BR["分支：只換 tsc<br/>7.0.2 跑 typecheck"]
BR --> FIX["處理設定<br/>baseUrl、node10、rootDir…"]
FIX --> SIDE["並存<br/>tsc 用 7.0.2，lint 留 5.9.3"]
SIDE --> CHK{"工具鏈全部<br/>支援 7.0？"}
CHK -->|"是"| ALL["全面換成 7.0.2<br/>移除舊版別名"]
CHK -->|"否"| KEEP["維持並存<br/>等工具跟上"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class BASE,BR,FIX base
class SIDE,ALL hit
class CHK,KEEP limit
{% endmermaid %}

**怎麼選：升級順序與回退**

- 先換 `typecheck`，後換工具：7.0.2 把 `tsc` 的檢查時間大幅縮短（基礎篇測過小專案），風險最低；最後才處理 lint、打包外掛這些依賴 API 的東西。
- 版本寫死（`7.0.2`，不是 `^7.0.2`）：升降級是一行 `package.json` 的差異，回退就是把那一行改回去。
- 先修設定，再談程式碼：從上面的清單看，風險在設定，不在語言行為。我這篇所有範例在兩個版本之間，有錯與沒錯的位置一致。
- 不要信任錯誤訊息的文字或編號：兩個版本之間有措辭、編號、位置的差異（`TS9007` 對 `TS9013`、zod 的 `_output` 對 `_zod.output`）。CI 只判斷結束碼，不要 `grep` 錯誤訊息。
- 要不要用 `isolatedDeclarations`、`erasableSyntaxOnly`、`verbatimModuleSyntax`：公開套件建議開前兩個（輸出可預期）；後者影響 `import type` 的寫法。我在本篇的乾淨專案上同時開這三個旗標編譯，零錯誤。完整的旗標查表放在 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。

## 大型 repo 的幾條原則

- 邊界即套件：把「外部資料進來」集中在少數幾個套件（API 層、金流 webhook、資料庫存取），每個套件內部做驗證，產出的型別以品牌與判別聯合表達。其他套件只依賴產出的型別，不碰 `unknown`。
- 公開型別越少越好：入口檔列出名字、套件 `exports` 鎖住路徑、`.d.ts` 快照放進 PR。任何「沒給名字的公開 API」（像 `Discount`）都是未來的破壞性變更。
- 型別與驗證放在同一個位置：schema 與它推出的型別放在同一個檔案，使用者 import 的是 schema 與型別兩者。這比「型別在一個套件、驗證在另一個」少很多漂移的機會。
- 多專案的組織（專案參考、`composite`、`tsc -b`）請看 {% post_link typescript-7-projects 專案組織 %}。我在本篇沒有測 `tsc -b` 與 `--builders`，不在這裡談它們的行為。
- 升級與回退要有「一行就能退」的做法：寫死版本、保留別名、`typecheck` 與 `lint` 各自用各自的編譯器。這比任何文件都有用。

回到 OrderDesk：公開 API 用 `.d.ts` 快照與 `exports` 管住，升到 7.0.2 的風險被拆成設定、工具鏈、輸出位置三件可以逐一確認的事。最後預告同一份型別怎麼進框架。

# 框架邊界預告

這份「邊界驗證加錯誤模型加品牌型別」的做法，進到 React 與 Angular 之後，各自的邊界在哪裡，以及詳細做法放在哪一篇。

這一章只做預告，列出會碰到的問題，不實測、不示範 API。React 與 Angular 的慣用寫法分別放在 {% post_link typescript-7-react-idioms React 慣用語 %} 與 {% post_link typescript-7-angular-idioms Angular 慣用語 %}。

## React：前端的邊界在哪裡

- 資料抓取層：`fetch` 的回應與 `response.json()` 也是 `unknown`。schema 的 `parse` 放在抓取函式裡，元件拿到的永遠是驗證過的 `Order`。
- 表單與事件：表單欄位的值是字串。送出時走一次 `safeParse`，再把 `Result` 的失敗種類映射成畫面上的錯誤訊息。
- props 與狀態：`Order` 以 `readonly` 當 props 傳下去；`useState` 的型別與初始值的推斷關係，留給慣用語篇。
- 判別聯合與渲染：付款狀態的 `switch` 加 `assertNever`，在 JSX 裡怎麼寫才不丟掉縮小，留給慣用語篇。
- 品牌型別：`OrderId` 從路由參數進來，是裸字串，要在路由層驗證一次。

## Angular 後台：同一份型別的另一個入口

- 服務層（service）：HTTP 回應在 service 內 `parse` 一次，對外只暴露 `Order`，不讓 `HttpClient` 的泛型回傳（`get<Order>()`）當作驗證。
- 路由與 guard：路由參數是字串，`OrderId` 的建構放在路由解析的位置。
- 響應式表單：表單值與型別的關係，送出時的驗證，與錯誤訊息的呈現。
- 模板裡的縮小：判別聯合在模板中要用 Angular 的控制流程語法才有效（基礎篇已提過）。
- 管理後台的特殊處：許多後台的資料量大、欄位多，驗證成本與錯誤回報的顆粒度（整張單退回，還是逐欄標紅）值得單獨討論。

**共通的一件事**

兩個框架共用的是 schema 與型別，不是框架程式碼。把 `order-schema.ts`、`order-id.ts` 這類檔案放在不依賴框架的套件，React 與 Angular 兩邊都 import 同一份，驗證邏輯只寫一次。這也是上一章「邊界即套件」的實際用途。

# 專有名詞中英對照

前面各章出現的英文術語，中文怎麼說。

## 型別編譯後消失：髒 JSON 打進 Order

- 型別擦除（type erasure）：編譯後型別語法全部被移除
- 執行期（runtime）
- 編譯期（compile time）
- 邊界（boundary）：外部資料進入系統的位置
- 髒資料（untrusted data）
- 型別斷言（type assertion）：`as`
- 多餘欄位（excess property）：此處指執行期的未知欄位
- `unknown` 與 `any`
- 隱式轉換（implicit coercion）

## 執行期驗證與型別接縫

- 驗證（validation）
- 解析（parse）：此處指「驗證並產出型別正確的值」
- 接縫（seam）：驗證函式與型別宣告之間的落差
- 型別守衛（type guard）
- 綱要（schema）：此處指驗證用的宣告
- 輸入型別與輸出型別（input type、output type）
- 轉換（transform）
- 剝除與嚴格（strip、strict）：處理多餘欄位的兩種策略
- 型別推斷（type inference）

## 錯誤模型：throw 還是 Result

- 例外（exception）
- 受檢例外（checked exception）
- 結果型別（Result type）
- 判別聯合（discriminated union）
- 判別欄位（discriminant）
- 窮盡檢查（exhaustiveness checking）
- 縮小（narrowing）
- 預期內的失敗（expected failure）
- 故障（fault）：基礎設施層的非預期失敗

## 品牌型別：OrderId 不是任意字串

- 品牌型別（branded type）
- 不透明型別（opaque type）
- 唯一符號（unique symbol）
- 交集型別（intersection type）
- 樣板字面量型別（template literal type）
- 建構函式（constructor function）：此處指產出品牌值的驗證函式

## 測試與 CI

- 型別測試（type test）
- 負向測試（negative test）
- `@ts-expect-error`
- 執行期測試（runtime test）
- 持續整合（continuous integration，CI）
- 鎖定檔（lockfile）
- 型別等式（type equality）

## 大型 repo 策略：公開 API 與 7.0 升級

- 公開 API（public API）
- 宣告檔（declaration file，`.d.ts`）
- 隔離宣告（isolated declarations）
- 內部標記（`@internal`、`stripInternal`）
- API 快照（API snapshot）
- 匯出對映（package `exports`）
- 破壞性變更（breaking change）
- 對等相依（peer dependency）
- 並存（side by side）
- 原生編譯器（native compiler）：7.0 以 Go 重寫的版本
- 移除（removed）：此處指 7.0 不再接受的設定

## 框架邊界預告

- 屬性（props）
- 服務（service）
- 守衛（guard）
- 響應式表單（reactive forms）
- 模板（template）
- 控制流程（control flow）
