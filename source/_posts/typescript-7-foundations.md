---
title: 'TypeScript 7.0.2 基礎：Types、Unions 與 Narrowing'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
  - JavaScript
date: 2026-12-19 12:00:00
updated: 2026-11-29 12:00:00
---

![](assets/images/banner/typescript.png)

TypeScript 7 系列的第一篇：用電商後台 OrderDesk 的訂單流程，把基礎型別、聯合與縮小、物件型別、函式型別講到能直接寫進專案。閱讀順序：JavaScript 的痛點 → 誰在檢查型別（含 7.0 原生編譯器的日常影響）→ 型別與推斷 → 聯合與縮小 → 物件型別 → 函式型別 → 之後怎麼進 UI → 名詞。

<!-- more -->

本系列共五篇：本篇是基礎；{% post_link typescript-7-typesystem 型別系統進階 %} 講泛型與型別運算；{% post_link typescript-7-projects 專案組織 %} 講多專案與模組；{% post_link typescript-7-production 上線與驗證 %} 講資料邊界與建置；{% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %} 是設定查表。

本篇鎖定 TypeScript 7.0.2（2026-11 的 `latest`）。本篇範例我同時用 7.0.2 與 5.9.3 編譯：哪一行有錯、哪一行沒錯完全相同，只有少數錯誤訊息的措辭不同（聯合型別成員的排列順序、overload 的說明長度）。7.0 的差異集中在第二章的工具鏈與預設值。

{% note info %}
**範例的跑法**
每個有檔名的程式碼區塊都能存成同名檔案。型別檢查用 `tsc`；想直接執行 `.ts`，Node.js 24（我用 24.21.0）內建「只刪型別、不檢查」的執行方式，`node order.ts` 即可，但只支援不產生執行期程式碼的語法（第二章與第四章會碰到這個限制）。
{% endnote %}

# 為什麼 JavaScript 在訂單流程會痛

一份沒有任何錯誤訊息的 JavaScript 訂單程式，為什麼會悄悄算錯錢、漏出貨，而 TypeScript 補上的究竟是哪一層檢查。

## OrderDesk 後台：一份跑得起來的訂單程式

OrderDesk 是一個電商後台：訂單（Order）有明細（OrderItem）與付款狀態（PaymentStatus），後台要算應付金額、決定下一步動作。下面這份 `order.js` 是工作了幾個月會長成的樣子：三張訂單，來源各自不同。

```js order.js
// order.js —— OrderDesk 後台：算應付金額、決定下一步
const orders = [
  {
    id: 'A1001',
    payment: 'paid',
    discount: 100,
    items: [
      { sku: 'KB-87', name: '機械鍵盤', price: 2990, qty: 1 },
      { sku: 'MS-02', name: '無線滑鼠', price: 890, qty: 2 },
    ],
  },
  {
    id: 'A1002',
    payment: 'paid',
    // 金流 callback 把價格寫成字串
    items: [{ sku: 'HD-10', name: '耳機', price: '1290', qty: 1 }],
  },
  {
    id: 'A1003',
    payment: 'paid',
    discount: 0,
    // 前端改欄位名，後台沒跟上
    items: [{ sku: 'CB-01', name: '充電線', price: 290, quantity: 3 }],
  },
];

function calcSubtotal(order) {
  return order.items.reduce((sum, item) => sum + item.price * item.qty, 0);
}

function calcShipping(subtotal) {
  return subtotal >= 3000 ? 0 : 80;
}

function calcPayable(order) {
  const subtotal = calcSubtotal(order);
  return subtotal + calcShipping(subtotal) - order.discount;
}

function nextStep(order) {
  if (order.payment === 'payed') return '出貨';
  return '等待付款';
}

for (const order of orders) {
  console.log(order.id, '應付', calcPayable(order), '下一步', nextStep(order));
}

// 呼叫端傳錯參數：該傳 subtotal，傳成 order
console.log('運費', calcShipping(orders[0]));
```

```bash terminal
node order.js
```

```text
A1001 應付 4670 下一步 等待付款
A1002 應付 NaN 下一步 等待付款
A1003 應付 NaN 下一步 等待付款
運費 80
```

**解析**

- 沒有任何例外、沒有紅字。程式照跑，結果是錯的。
- A1001 的 4670 是對的：2990 + 1780 = 4770，滿 3000 免運，再扣折扣 100。
- 三張訂單的「下一步」都是等待付款，但三張都已付款。
- 最後一行的運費是 80，而 A1001 已滿 3000 該是 0。

## 四種「沒報錯」的錯

上面的四個錯，各自卡在 JavaScript 的一個行為上：

- 讀到不存在的屬性，得到 `undefined` 而不是錯誤。A1002 沒有 `discount`，`4770 - undefined` 變成 `NaN`；A1003 的欄位叫 `quantity`，`item.qty` 是 `undefined`，乘出來也是 `NaN`。
- 字串比對打錯字，結果只是 `false`。`'paid' === 'payed'` 是合法的比較，所以 `nextStep` 永遠走到最後一行。
- 型別不合的運算會被「自動轉換」。`subtotal >= 3000` 在 `subtotal` 是物件時，物件被轉成 `NaN`，`NaN >= 3000` 是 `false`，所以回 80。
- 隱式轉換剛好讓錯誤資料看起來正常。A1002 的價格是字串 `'1290'`，`'1290' * 1` 得到 1290，所以小計「剛好」算對；可是只要有人把運算改成 `price + shipping`，就會變成字串相接的 `'129080'`。

這四個錯有共通點：資料形狀和程式的假設不一致，但 JavaScript 沒有任何一個時間點檢查過這件事。你只能靠執行、靠測試、靠客服信件發現。

{% mermaid graph TB %}
W["寫程式<br/>改欄位名、打字"] --> S["存檔"]
S --> E["編輯器 / tsc 檢查<br/>JavaScript：沒有這一步"]
E --> T["自己跑一遍<br/>只覆蓋你想到的資料"]
T --> D["上線"]
D --> C["客人的訂單<br/>NaN、永遠等待付款"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef miss fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class W,S,D base
class E hit
class T,C miss
{% endmermaid %}

TypeScript 的價值就是把「發現錯誤」的位置，從最右邊的客人，拉到最左邊的存檔當下。

## TypeScript 補上哪一層，補不到哪一層

把 `order.js` 改成 `order.ts`，只加上型別宣告，邏輯一行不動。型別怎麼寫是後面幾章的事，這裡先看效果：

```ts order.ts
// order.ts —— 同一份程式，只多了型別宣告
type PaymentStatus = 'pending' | 'paid' | 'refunded';

interface OrderItem {
  sku: string;
  name: string;
  price: number;
  qty: number;
}

interface Order {
  id: string;
  payment: PaymentStatus;
  discount: number;
  items: OrderItem[];
}

const orders: Order[] = [
  {
    id: 'A1001',
    payment: 'paid',
    discount: 100,
    items: [
      { sku: 'KB-87', name: '機械鍵盤', price: 2990, qty: 1 },
      { sku: 'MS-02', name: '無線滑鼠', price: 890, qty: 2 },
    ],
  },
  {
    id: 'A1002',
    payment: 'paid',
    items: [{ sku: 'HD-10', name: '耳機', price: '1290', qty: 1 }],
  },
  {
    id: 'A1003',
    payment: 'paid',
    discount: 0,
    items: [{ sku: 'CB-01', name: '充電線', price: 290, quantity: 3 }],
  },
];

function calcSubtotal(order: Order): number {
  return order.items.reduce((sum, item) => sum + item.price * item.qty, 0);
}

function calcShipping(subtotal: number): number {
  return subtotal >= 3000 ? 0 : 80;
}

function calcPayable(order: Order): number {
  const subtotal = calcSubtotal(order);
  return subtotal + calcShipping(subtotal) - order.discount;
}

function nextStep(order: Order): string {
  if (order.payment === 'payed') return '出貨';
  return '等待付款';
}

for (const order of orders) {
  console.log(order.id, '應付', calcPayable(order), '下一步', nextStep(order));
}

console.log('運費', calcShipping(orders[0]));
```

```bash terminal
tsc --noEmit
```

```text
order.ts(31,41): error TS2322: Type 'string' is not assignable to type 'number'.
order.ts(37,54): error TS2353: Object literal may only specify known properties, and 'quantity' does not exist in type 'OrderItem'.
order.ts(55,7): error TS2367: This comparison appears to be unintentional because the types 'PaymentStatus' and '"payed"' have no overlap.
order.ts(63,32): error TS2345: Argument of type 'Order' is not assignable to parameter of type 'number'.
```

**解析**

- 四個錯各對應一行：字串價格、`quantity` 欄位、`'payed'` 拼錯、傳錯參數。編輯器裡這四處會直接出現紅色波浪線，不必等到執行。
- `tsc` 在同一個物件裡只先報最深的那個錯。A1002 其實還缺 `discount`；把價格修成數字後再跑，才會冒出 `Property 'discount' is missing`。所以「一次修完」常常是修幾輪。
- `.ts` 檔的訊息格式是「檔名(行,欄): error TS編號: 說明」。TS 後面的編號可以直接拿去搜尋。
- `strict` 在 7.0.2 預設就是開的，上面沒有另外設定（第二章會講）。

{% note warning %}
**TypeScript 檢查的是程式碼裡的型別，不是執行時進來的資料**
型別宣告在編譯後會被完全刪掉。金流 callback 真的送來字串價格時，`price: number` 這個宣告擋不住它，執行時照樣得到 `'1290'`。要擋住「外面進來的資料」，需要在邊界做驗證（第三章 `unknown` 會做最小版，完整做法在 {% post_link typescript-7-production 上線與驗證 %}）。
{% endnote %}

**怎麼選：什麼時候值得上 TypeScript**

- 會被多人改、會活過幾個月的程式（後台、API 層、共用元件）：值得。欄位改名時，所有用到的地方會一起報錯。
- 資料形狀會一直變、而且你是唯一使用者的一次性腳本：用 JavaScript 就好，省下設定成本。
- 只想要編輯器提示：JavaScript 檔案加 `// @ts-check` 或 JSDoc 也能得到一部分檢查，但複雜型別會寫得很痛苦。

回到 OrderDesk：接下來每一章都用同一組概念（Order、OrderItem、PaymentStatus）往前推。第一章的 `order.ts` 是起點，第六章會把它改成零錯誤的版本。

# 工具鏈：誰在檢查你的型別

型別錯誤到底是誰報的、為什麼程式有型別錯誤還能跑，以及 TypeScript 7.0 的原生編譯器在日常使用上改變了什麼。

## 三個角色：語言服務、tsc、轉譯器

「TypeScript 檢查」其實是三個不同的東西，混在一起是最常見的困惑來源：

- 編輯器的語言服務（language service）：你打字時即時算出紅線與提示。它載入哪一份 TypeScript，結果就照那份的規則。
- `tsc`（TypeScript compiler，編譯器）：讀 `tsconfig.json`，檢查整個專案，必要時輸出 JavaScript。CI 與提交前用它把關。
- 轉譯器（transpiler）：Vite、esbuild 這類工具，只把型別語法刪掉，變成 JavaScript，不做型別檢查。

{% mermaid graph TB %}
SRC["order.ts"]
SRC --> LS["編輯器語言服務<br/>即時紅線、hover 提示"]
SRC --> TSC["tsc --noEmit<br/>全專案檢查，CI 擋合併"]
SRC --> BUNDLER["Vite / esbuild / Node 24<br/>只刪掉型別語法"]
LS --> R1["回報型別錯誤"]
TSC --> R2["回報型別錯誤，非 0 結束碼"]
BUNDLER --> R3["不檢查，照樣產出 JavaScript"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef miss fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class SRC base
class LS,TSC,R1,R2 hit
class BUNDLER,R3 miss
{% endmermaid %}

用第一章那份有四個型別錯誤的 `order.ts` 直接用 Node 24 執行，可以看到第三個角色在做什麼：

```bash terminal
node order.ts
```

```text
A1001 應付 4670 下一步 等待付款
A1002 應付 NaN 下一步 等待付款
A1003 應付 NaN 下一步 等待付款
運費 80
```

**解析**

- 輸出和 `order.js` 一模一樣，四個型別錯誤沒有擋住任何事。Node 只是把型別語法當註解剝掉再執行。
- 所以「專案能跑」不代表「型別沒問題」。把 `tsc --noEmit` 放進 CI 與提交前檢查，型別檢查才算真的存在。
- 這也是為什麼很多專案的建置腳本是 `tsc --noEmit && vite build`：前者檢查，後者轉譯。

**易混點**

- 編輯器沒紅線、`tsc` 卻報錯：多半是編輯器載入的 TypeScript 版本與專案 `node_modules` 的不同。在專案裡固定版本（下面 `-E` 寫死 7.0.2），並讓編輯器使用專案版本。
- 把 `.ts` 直接丟給 Node 或轉譯器，遇到 `enum` 這類會產生執行期程式碼的語法會失敗或需要額外設定。第四章會實際碰到。

## TypeScript 7.0 對日常的影響

7.0 把編譯器用 Go 重寫成原生程式（native）。語言本身（型別、語法）在本篇涵蓋的範圍沒有改，改的是工具的實作與幾個預設值。下面每一項都是我在 7.0.2 實際查過或跑過的，不是官方宣傳摘要。

**檢查變快**

同一個 3 檔的小專案（`tsc -p .` 各連跑三次，macOS 本機），5.9.3 約 0.65 到 1.1 秒，7.0.2 約 0.15 到 0.3 秒。小專案的時間大部分花在載入內建型別庫，差距沒有大專案有意義，但方向很明確：每次存檔後的檢查、CI 的型別步驟都會變短。`tsc` 本身也多了控制平行度的旗標：

- `--checkers`：每個專案用幾個 checker（檢查執行緒）。
- `--builders`：`tsc -b` 時同時建置幾個專案。
- `--singleThreaded`：關掉平行，除錯或小機器用。

**安裝出來的東西不一樣**

- `tsc` 是依平台安裝的原生執行檔，透過 `optionalDependencies` 裝進來（我這台是 `@typescript/typescript-darwin-x64`）。CI 若關掉 optional 套件的安裝，會裝不到。
- `require('typescript')` 現在只匯出 `version` 與 `versionMajorMinor`；`ts.createProgram` 是 `undefined`。程式化 API 搬到了 `typescript/unstable/*` 之下，名稱就標明不穩定。依賴舊 JavaScript API 的工具（lint、框架 CLI、打包外掛）能不能跑 7.0，要逐一看它們自己的相容說明，本篇不替它們判斷；專案面的處理放在 {% post_link typescript-7-projects 專案組織 %}。
- 原生 `tsc` 帶有 `--lsp` 模式（語言伺服器），編輯器整合走這條路。你的編輯器實際用哪一份，取決於編輯器設定。

**預設值改了**

- `strict` 預設是 `true`。拿一份空的 `{}` 當 `tsconfig.json`，跑下面第二節的 `strict-demo.ts`，會直接得到 strict 才有的三個錯。
- `target` 預設 `es2025`。
- `@types/*` 不再自動載入。我在同一個資料夾裝了 `@types/node`、沒寫 `types`，結果如下：

```text
c.ts(1,18): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
```

要用 Node 的全域（`process`、`Buffer`），要在 `tsconfig.json` 明寫 `"types": ["node"]`。`tsc --init` 產生的範本是 `"types": []`，意思是「一個都不自動載入」。

**怎麼選：升級 7.0 的順序**

- 新專案：直接用 7.0.2，照下一節的最小設定。
- 既有專案：先確認所依賴的工具鏈（lint、框架 CLI、打包外掛）支援 7.0，再升；需要的話，檢查與建置可以分開升。完整的決策與回退留給 {% post_link typescript-7-production 上線與驗證 %}。
- 「語言行為」不是升級的風險點：本篇所有範例在 5.9.3 與 7.0.2 之間，有錯與沒錯的位置一致（訊息措辭有少數差異）；風險在工具與預設值。

## 最小設定：三個檔案

OrderDesk 的專案只需要三個東西：版本釘死的 TypeScript、一份 `tsconfig.json`、程式碼放在 `src/`。

```bash terminal
npm init -y
npm i -D -E typescript@7.0.2
```

```json package.json
{
  "name": "orderdesk",
  "private": true,
  "type": "module",
  "scripts": {
    "typecheck": "tsc",
    "dev": "node src/orderdesk.ts"
  },
  "devDependencies": {
    "typescript": "7.0.2"
  }
}
```

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "types": [],
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

```bash terminal
npx tsc -v
```

```text
Version 7.0.2
```

**解析**

- `-E` 讓 `package.json` 寫死 `7.0.2`，不是 `^7.0.2`。編輯器、CI、同事的機器才會用同一份。
- `noEmit: true`：這個專案只用 `tsc` 做檢查，輸出交給 Vite 或 Node。
- `strict: true` 在 7.0 是預設，這裡寫出來是讓設定檔自己說明意圖；不想依賴預設值時，寫出來比較安全。
- `moduleDetection: "force"`：每個檔案都當成模組。下面的邊界說明為什麼要設。
- `moduleResolution: "bundler"`：給 Vite 這類打包器的專案；純 Node 專案的選擇在 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。

**邊界：沒有 import / export 的檔案是全域腳本**

預設的 `moduleDetection` 下，一個檔案若沒有 `import` 或 `export`，TypeScript 把它當成「全域腳本」，所有這類檔案共用同一個全域範圍。OrderDesk 的兩個 demo 檔都寫了 `const orders`，就會互相撞名：

```text
a.ts(1,7): error TS2451: Cannot redeclare block-scoped variable 'orders'.
b.ts(1,7): error TS2451: Cannot redeclare block-scoped variable 'orders'.
```

`moduleDetection: "force"` 讓每個檔案都是自己的範圍，這個錯就不會出現。

## strict 家族逐一看效果

`strict` 是一個總開關，打開後底下一組旗標一起生效。下面這份 `strict-demo.ts` 為每個旗標設計一處會被擋的程式：

```ts strict-demo.ts
// strict-demo.ts —— strict 家族各自擋下什麼
const orders = [
  { id: 'A1001', total: 4670 },
  { id: 'A1002', total: 1370 },
];

// noImplicitAny：參數沒標型別、也沒有上下文可以推
function formatMoney(amount) {
  return `NT$ ${amount.toLocaleString()}`;
}

// strictNullChecks：find 找不到會回傳 undefined
const found = orders.find((o) => o.id === 'A9999');
console.log(found.total);

// useUnknownInCatchVariables：catch 的 e 是 unknown
try {
  JSON.parse('{壞掉的 JSON');
} catch (e) {
  console.error(e.message);
}

// noUncheckedIndexedAccess（不在 strict 內，要另外開）
console.log(orders[5].id);
```

```text
strict-demo.ts(8,22): error TS7006: Parameter 'amount' implicitly has an 'any' type.
strict-demo.ts(14,13): error TS18048: 'found' is possibly 'undefined'.
strict-demo.ts(20,17): error TS18046: 'e' is of type 'unknown'.
```

**解析**

- 三個錯各是一個旗標：`noImplicitAny`（TS7006）、`strictNullChecks`（TS18048）、`useUnknownInCatchVariables`（TS18046）。
- 第四處 `orders[5].id` 沒被擋。陣列用索引取值，預設型別是「一定有值」，即使索引超出範圍。
- 把 `strict` 關掉（`--strict false`）重跑，整份檔案零錯誤。這個檔案在 JavaScript 世界裡就是這樣被放過的。

要擋下第四處，要另外打開 `noUncheckedIndexedAccess`，它會讓索引取值多一個 `undefined`：

```text
strict-demo.ts(24,13): error TS2532: Object is possibly 'undefined'.
```

**怎麼選：strict 與額外旗標**

- 新專案：`strict: true` 不討論，7.0 已是預設。
- 舊的 JavaScript 搬過來：先把 `strict` 關掉讓專案編譯過，再一個旗標一個旗標打開（先 `noImplicitAny`，再 `strictNullChecks`）。不要一次全開，數百個錯誤只會讓人放棄。
- `noUncheckedIndexedAccess`：訂單明細、分頁清單這類「用索引取值」多的程式碼建議開，代價是每次取值都要處理 `undefined`。`exactOptionalPropertyTypes` 的效果留到第五章。
- 每個旗標的完整清單與搭配，查 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。

回到 OrderDesk：現在專案有了最小設定，存檔時有編輯器檢查，CI 有 `npm run typecheck`，而且你知道「能跑」與「型別正確」是兩件事。下一章開始談型別本身。

# 基本型別、推斷與註記

訂單資料裡的每個值，編譯器怎麼決定它的型別、什麼時候要自己標、`any`、`unknown`、`never` 各自在哪裡出現。

## 推斷：先看編輯器替你猜了什麼

型別不需要處處手寫。宣告時有初始值，編譯器就從值推斷（type inference）。滑鼠移到變數上，編輯器顯示的就是推斷結果。下面每一行的註解，是我讓編譯器把推斷結果報出來之後抄下來的：

```ts infer.ts
// infer.ts —— 滑鼠移上去會看到的型別
const orderId = 'A1001'; // 型別：'A1001'
let note = '請放管理室'; // 型別：string
const qty = 3; // 型別：3
let total = 0; // 型別：number
const tags = ['gift', 'fragile']; // 型別：string[]
const item = { sku: 'KB-87', price: 2990, qty: 1 }; // 型別：{ sku: string; price: number; qty: number }
const coupon = null; // 型別：null
const found = [1, 2].find((n) => n > 1); // 型別：number | undefined
```

**解析**

- `const` 的字串或數字，型別是「那個值本身」（`'A1001'`、`3`），稱為字面量型別（literal type）。因為 `const` 之後不會變。
- `let` 的值之後可能被改，所以型別放寬成 `string`、`number`，這叫拓寬（widening）。
- 物件的屬性即使寫在 `const` 裡也會拓寬，因為屬性本身可以被改。`item.sku` 是 `string`，不是 `'KB-87'`。第四章會看到這件事造成的錯。
- `find` 的回傳是 `number | undefined`，因為找不到時真的會回 `undefined`。這個 `|` 叫聯合型別（union type），第四章專講。

金額在這份程式裡一律用「新台幣整數元」的 `number`。型別只知道它是 `number`，不知道單位是元還是分；把兩種單位混在一起，編譯器不會提醒。要讓型別區分單位，要靠品牌型別（branded type）這類技巧，放在 {% post_link typescript-7-typesystem 型別系統進階 %}。

## 註記：什麼時候要自己寫

註記（annotation）是你親手寫的 `: 型別`。多數時候不用，但有些位置推斷不出你的意圖。

先看一個推斷失敗的例子：用空物件當索引表。

```ts order-index.ts
// order-index.ts —— 用訂單編號查訂單
interface Order {
  id: string;
  total: number;
}

const orderById = {};
orderById['A1001'] = { id: 'A1001', total: 4670 };
```

```text
order-index.ts(8,1): error TS7053: Element implicitly has an 'any' type because expression of type '"A1001"' can't be used to index type '{}'.
  Property 'A1001' does not exist on type '{}'.
```

**解析**

- `{}` 的推斷結果是「沒有任何屬性的物件」，之後塞 `'A1001'` 這個鍵，編譯器認為型別裡沒有這個鍵。
- 它不知道你想要的是「鍵是任意訂單編號、值是 Order」。這是意圖，只有你能寫：

```ts order-index.ts
const orderByIdFixed: Record<string, Order> = {};
orderByIdFixed['A1001'] = { id: 'A1001', total: 4670 };
```

接著看回傳型別。下面兩個版本的 `calcShipping` 都有同一個手誤：

```ts shipping.ts
// shipping.ts —— 回傳型別有標與沒標的差別
// 沒標：編譯器推斷回傳 string | number，錯誤要到呼叫端才發現
function calcShippingLoose(subtotal: number) {
  if (subtotal >= 3000) return '免運';
  return 80;
}
const fee: number = calcShippingLoose(2000);

// 有標：錯誤停在寫錯的那一行
function calcShipping(subtotal: number): number {
  if (subtotal >= 3000) return '免運';
  return 80;
}
```

```text
shipping.ts(7,7): error TS2322: Type 'string | number' is not assignable to type 'number'.
  Type 'string' is not assignable to type 'number'.
shipping.ts(11,25): error TS2322: Type 'string' is not assignable to type 'number'.
```

**解析**

- 沒標回傳型別時，錯誤出在 `const fee` 那一行。函式越被到處呼叫，離真正原因越遠。
- 標了之後，錯誤直接指在 `return '免運'`。

**怎麼選：標與不標**

- 函式參數：一律標。沒有上下文時，推斷不出（TS7006）。
- 對外公開、會被別的檔案呼叫的函式：標回傳型別，錯誤停在函式內，也讓回傳型別成為你主動承諾的合約，不會因為內部改寫而悄悄改變。
- 檔案內部的小函式、區域變數：交給推斷。
- 空物件、空陣列，以及之後才賦值的變數：標，因為推斷看不到你的意圖。
- 要比初始值更寬的型別時：標。`let status: OrderStatus = 'draft'`。
- callback 的參數：不標，讓上下文推斷（第六章）。

## any、unknown 與 never

這三個是「不是一般型別」的型別，各自出現在不同的場合。用 OrderDesk 的金流 webhook 來看：金流商用 HTTP 把付款結果送進來，內容是 JSON 字串。

### any：關掉檢查，錯誤躲到上線後

```ts webhook-any.ts
// webhook-any.ts —— 金流 webhook：any 讓錯誤躲到上線後
function parseWebhook(raw: string) {
  return JSON.parse(raw); // 回傳型別是 any
}

const payload = parseWebhook('{"orderId":"A1001","amount":"2990"}');
console.log(payload.amount.toFixed(0)); // 編譯通過，執行時才爆
console.log(payload.ammount); // 打錯欄位名也通過
```

```bash terminal
node webhook-any.ts
```

```text
TypeError: payload.amount.toFixed is not a function
```

**解析**

- `JSON.parse` 的回傳型別是 `any`。`any` 的意思是「不要檢查我」，對它做任何事編譯器都放行。
- 上面兩行 `tsc` 零錯誤，包括拼錯的 `ammount`。`any` 還會傳染：由 `any` 算出來的值也是 `any`。
- 實際上金流商送的 `amount` 是字串 `"2990"`，字串沒有 `toFixed`，執行時才爆。

### unknown：先不信，驗過才用

`unknown` 是「我不知道這是什麼」。它和 `any` 的差別：對 `unknown` 做事之前，必須先縮小型別。下面把同一個 webhook 用三種方式處理，對照差異：

```ts webhook.ts
// webhook.ts —— 同一個 webhook，三種處理
interface PaymentWebhook {
  orderId: string;
  amount: number;
}

function parseWebhook(raw: string): unknown {
  return JSON.parse(raw);
}

// 錯：直接使用 unknown
const bad = parseWebhook('{"orderId":"A1001","amount":2990}');
console.log(bad.orderId);

// 勉強：斷言，編譯器相信你
const risky = parseWebhook('{"orderId":"A1001","amount":"2990"}') as PaymentWebhook;
console.log(typeof risky.amount); // 型別說 number，執行期是什麼？

// 正確：型別守衛，驗過才縮小
function isPaymentWebhook(value: unknown): value is PaymentWebhook {
  return (
    typeof value === 'object' &&
    value !== null &&
    'orderId' in value &&
    typeof value.orderId === 'string' &&
    'amount' in value &&
    typeof value.amount === 'number'
  );
}

const incoming = parseWebhook('{"orderId":"A1001","amount":"2990"}');
if (isPaymentWebhook(incoming)) console.log(incoming.amount.toFixed(0));
else console.warn('webhook 格式不符，丟棄');
```

```text
webhook.ts(13,13): error TS18046: 'bad' is of type 'unknown'.
```

```bash terminal
node webhook.ts
```

```text
A1001
string
webhook 格式不符，丟棄
```

**解析**

- 錯：`unknown` 不能直接取屬性，編譯器在這一行擋下（`tsc` 只報這一個錯）。這正是 `any` 缺少的那個停頓。執行時它其實印得出 `A1001`，可見型別錯誤不等於執行期失敗，只是不能保證。
- 勉強：`as PaymentWebhook`（型別斷言，type assertion）是你向編譯器保證「我知道它是什麼」。編譯器照單全收，這一行 `tsc` 零錯誤，`risky.amount` 的型別是 `number`。但輸出第二行是 `string`：執行期它是字串，後面任何 `toFixed` 都會爆。斷言不驗證任何東西，只是改寫編譯器的看法。
- 正確：`isPaymentWebhook` 是型別守衛（type guard）。回傳型別 `value is PaymentWebhook` 的意思是「回傳 `true` 時，請當作 `PaymentWebhook`」。函式內真的檢查了：是不是物件、不是 `null`（因為 `typeof null === 'object'`）、有沒有 `orderId` 與 `amount`、型別對不對。
- 這份資料的 `amount` 是字串，守衛回 `false`，走到 `console.warn`（輸出第三行）。不合格的資料在入口被丟掉，而不是爆在後面某個運算裡。

**易混點**

- 型別守衛的內容是你寫的，編譯器不檢查守衛本身寫得對不對。守衛少檢查一個欄位，就等於斷言。欄位多、巢狀深時，手寫會很累，那是 {% post_link typescript-7-production 上線與驗證 %} 用驗證函式庫解決的問題。
- `any` 唯一合理的位置：你正在把一份舊 JavaScript 逐步搬過來，暫時需要一個出口。用它時搭配 `// TODO` 與計畫，不要讓它留下來。

### never：不可能有值

`never` 代表「這裡不會有值」。最直接的出現位置，是一定會丟例外、不會正常回來的函式：

```ts find-order.ts
// find-order.ts —— never：永遠不會正常回來的函式
interface Order {
  id: string;
  coupon: string | null;
  note?: string;
}

const orders: Order[] = [
  { id: 'A1001', coupon: 'WELCOME10' },
  { id: 'A1002', coupon: null, note: '請放管理室' },
];

function fail(message: string): never {
  throw new Error(message);
}

const order = orders.find((o) => o.id === 'A1002') ?? fail('找不到訂單 A1002');

console.log(order.coupon?.toLowerCase() ?? '未使用優惠券');
console.log(order.note?.trim() ?? '無備註');
const sure = orders[0].coupon.toLowerCase();
```

```bash terminal
node find-order.ts
```

```text
未使用優惠券
請放管理室
```

```text
find-order.ts(21,14): error TS2531: Object is possibly 'null'.
```

**解析**

- `orders.find(...)` 的型別是 `Order | undefined`。`?? fail(...)` 的意思是「找不到就丟例外」。`fail` 的回傳型別是 `never`，編譯器知道那條路不會回來，所以 `order` 的型別是乾淨的 `Order`，沒有 `undefined`。
- `order.coupon?.toLowerCase()` 的 `?.`（可選串接，optional chaining）：左邊是 `null` 或 `undefined` 就整串停止並得到 `undefined`；`?? '未使用優惠券'`（空值合併，nullish coalescing）只在左邊是 `null` 或 `undefined` 時才用右邊。
- 最後一行 `orders[0].coupon.toLowerCase()` 被擋：`coupon` 的型別是 `string | null`，沒處理 `null` 就呼叫方法。
- `null` 與 `undefined` 在這份資料裡有不同的意思：API 明確回 `null` 表示「這張單沒有優惠券」；`note?` 不存在表示「沒填」。第五章會把這兩種「沒有」的寫法比較清楚。

`never` 另一個重要位置是「窮盡檢查」，第四章用付款狀態示範。

**易混點**

- `never` 和 `void` 不同：`void` 是「函式正常結束但沒有有意義的值」，`never` 是「函式根本不會結束」。
- 型別層面，`never` 可以指派給任何型別，但沒有任何型別（除了 `never` 自己）可以指派給它。第五章的交集型別會碰到這個行為造成的靜默錯誤。

回到 OrderDesk：現在你有了四個判斷。有初始值就讓推斷處理；參數、公開函式的回傳型別、空容器要標；不確定的外部資料用 `unknown`，驗過再用；`any` 不用。下一章把「狀態」這個最容易打錯字的資料換成型別。

# 聯合、字面量與縮小

訂單狀態與付款狀態怎麼用型別表達，讓拼錯字與漏處理的情況在存檔時就被擋下，以及編譯器怎麼讀懂你的 `if` 與 `switch`。

## 用 string 表示狀態的代價

第一章的 `'payed'` 已經看過這個問題的症狀。先看最直覺的寫法：訂單狀態用 `string`。

```ts status-string.ts
// status-string.ts —— 用 string 表示狀態
interface Order {
  id: string;
  status: string;
}

function canCancel(order: Order): boolean {
  return order.status === 'placed' || order.status === 'draft';
}

const order: Order = { id: 'A1001', status: 'shiped' }; // 打錯字，沒人發現
console.log(canCancel(order));
```

```bash terminal
tsc --noEmit
```

```text
（沒有任何輸出）
```

**解析**

- `string` 能放任何字串，包括 `'shiped'`。編譯器沒有理由反對。
- `canCancel` 裡的 `'placed'`、`'draft'` 也是任意字串。把 `'draft'` 寫成 `'drft'` 一樣沒有錯誤。
- 狀態是有限集合：草稿、已下單、已出貨、已取消。這個「有限」在 `string` 裡完全沒有被表達。

## 字面量型別與聯合

字面量型別（literal type）把「型別」縮到一個具體的值；聯合型別（union type）用 `|` 列出所有允許的選項：

```ts status-union.ts
// status-union.ts —— 字面量聯合
type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

interface Order {
  id: string;
  status: OrderStatus;
}

// 比對一個不存在的狀態
function isCanceled(order: Order): boolean {
  return order.status === 'canceled';
}

const order: Order = { id: 'A1001', status: 'shiped' };
```

```text
status-union.ts(11,10): error TS2367: This comparison appears to be unintentional because the types 'OrderStatus' and '"canceled"' have no overlap.
status-union.ts(14,37): error TS2820: Type '"shiped"' is not assignable to type 'OrderStatus'. Did you mean '"shipped"'?
```

**解析**

- 兩個拼錯的地方都在存檔時被抓到：一個是比對（`canceled` 與 `cancelled` 的英美拼法差一個 l），一個是賦值。
- 第二個訊息還幫你猜了正確拼法：`Did you mean '"shipped"'?`。
- `type OrderStatus = ...` 是型別別名（type alias），給一個型別取名字，之後各處引用同一個。

**易混點：拓寬讓字面量變回 string**

字面量型別最常見的坑，是它在某些位置被拓寬（第三章推斷看過）：

```ts status-widen.ts
// status-widen.ts —— 字面量被拓寬成 string
type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

interface Order {
  id: string;
  status: OrderStatus;
}

let next = 'shipped';
const a: Order = { id: 'A1001', status: next };

const patch = { status: 'shipped' };
const b: Order = { id: 'A1002', ...patch };

// 修法一：標註 let 的型別
let nextFixed: OrderStatus = 'shipped';
const c: Order = { id: 'A1003', status: nextFixed };

// 修法二：標註物件的型別
const patchFixed: { status: OrderStatus } = { status: 'shipped' };
const d: Order = { id: 'A1004', ...patchFixed };

// 修法三：as const，讓整個物件變成唯讀字面量
const patchConst = { status: 'shipped' } as const;
const e: Order = { id: 'A1005', ...patchConst };
```

```text
status-widen.ts(10,33): error TS2322: Type 'string' is not assignable to type 'OrderStatus'.
status-widen.ts(13,7): error TS2322: Type '{ status: string; id: string; }' is not assignable to type 'Order'.
  Types of property 'status' are incompatible.
    Type 'string' is not assignable to type 'OrderStatus'.
```

**解析**

- `let next = 'shipped'`：`let` 可以被重新指派，型別拓寬成 `string`，不能放進 `status`。
- `{ status: 'shipped' }`：物件的屬性可以被改，所以屬性型別是 `string`。即使整個物件是 `const`，屬性依然拓寬。
- 修法的選擇：變數少用標註；物件跨處共用時，標型別，表達意圖；`as const` 適合固定的設定物件（它把屬性變成 `readonly` 的字面量，改不了）。

**把常數與型別放在同一處**

選項要同時給下拉選單用（執行期）與型別用（編譯期）時，寫兩份很容易不同步。用 `as const` 的陣列當唯一來源：

```ts order-status.ts
// order-status.ts —— 一份常數同時給執行期與型別
export const ORDER_STATUSES = ['draft', 'placed', 'shipped', 'cancelled'] as const;
export type OrderStatus = (typeof ORDER_STATUSES)[number];

export function isOrderStatus(value: unknown): value is OrderStatus {
  return ORDER_STATUSES.some((s) => s === value);
}

// 下拉選單選項與型別同源
for (const status of ORDER_STATUSES) console.log(`<option value="${status}">`);

const raw: string = 'shipped';
const nope: OrderStatus = raw;
if (isOrderStatus(raw)) {
  const ok: OrderStatus = raw;
  console.log(ok);
}
```

```text
order-status.ts(13,7): error TS2322: Type 'string' is not assignable to type '"cancelled" | "draft" | "placed" | "shipped"'.
```

**解析**

- `as const` 讓陣列變成唯讀的元組，每個元素是字面量。
- `(typeof ORDER_STATUSES)[number]`：`typeof` 取出常數的型別，`[number]` 表示「用任意數字索引取到的元素型別」，結果就是那四個字面量的聯合。
- 新增一個狀態只要改陣列一處，下拉選單與型別都跟著變。
- `isOrderStatus` 是用在邊界的守衛：URL 參數、表單、API 回來的字串，用它驗證後才能放進 `OrderStatus`。`raw` 驗過之後才能指派。
- 錯誤訊息裡聯合的順序不是你宣告的順序，只是編譯器內部的排序。

## 縮小：編譯器怎麼讀你的 if

縮小（narrowing）是編譯器在 `if`、`switch` 等分支裡，依條件把一個聯合型別「收窄」成其中幾個成員。你不用下指令，它自己讀程式。

```ts narrowing.ts
// narrowing.ts —— 縮小的常見手法
interface Order {
  id: string;
  discount?: number;
}

// typeof：表單來的是 string，API 來的是 number
function parseQty(input: string | number): number {
  if (typeof input === 'string') return Number.parseInt(input, 10); // 這裡 input: string
  return input; // 這裡 input: number
}

// 真值判斷的陷阱：discount 是 0 也算「沒折扣」
function discountLabelBad(order: Order): string {
  if (order.discount) return `折 ${order.discount}`;
  return '無折扣資料';
}

// 正確：明確比對 undefined
function discountLabel(order: Order): string {
  if (order.discount !== undefined) return `折 ${order.discount}`;
  return '無折扣資料';
}

// in：兩種 webhook 事件，用有沒有欄位區分
interface Paid {
  paidAt: string;
}
interface Failed {
  reason: string;
}
function describe(event: Paid | Failed): string {
  if ('paidAt' in event) return `已付款 ${event.paidAt}`;
  return `失敗 ${event.reason}`;
}

console.log(parseQty('3'), parseQty(2));
console.log(discountLabelBad({ id: 'A1', discount: 0 }), '|', discountLabel({ id: 'A1', discount: 0 }));
console.log(describe({ paidAt: '2026-11-29' }), describe({ reason: '卡片餘額不足' }));
```

```bash terminal
node narrowing.ts
```

```text
3 2
無折扣資料 | 折 0
已付款 2026-11-29 失敗 卡片餘額不足
```

**解析**

- `typeof`：在 `if` 內 `input` 是 `string`，離開 `if` 後剩下 `number`。編譯器連「剩下的那一半」也算得出來。
- 真值判斷（`if (order.discount)`）：`0` 與 `''` 都是 falsy。`discount` 是 `0` 時，`discountLabelBad` 回「無折扣資料」，和 `undefined` 混為一談。輸出第二行可以看到差別。
- 要表達「有沒有」，比對 `undefined`；要表達「有沒有值」，才用真值判斷。
- `in`：用欄位是否存在區分兩種形狀。它能用在聯合成員的欄位彼此不重疊時；如果成員有共同欄位，改用下一節的判別欄位。

**可以縮小的條件**

- `typeof x === 'string'` 等：原始型別。
- `x === 'placed'`、`x !== undefined`：相等比對，字面量與 `null`／`undefined` 都適用。
- `'paidAt' in x`：欄位是否存在。
- `x instanceof Date`：類別實例。
- 型別守衛函式（`value is T`）：上一章的 `isPaymentWebhook`。
- 判別欄位（`x.kind === 'paid'`）：下一節。

## 判別聯合：PaymentStatus

只靠字面量聯合，付款狀態只能表達「是哪一種」，不能攜帶各狀態專屬的資料。實際的付款有各自的資訊：已付款有付款時間與方式、已退款有退款金額、失敗有原因。把它們都做成選填欄位，就會得到一個什麼欄位都可能存在的物件。

判別聯合（discriminated union）用一個共同的字面量欄位（判別欄位，這裡叫 `kind`）區分各成員，每個成員帶自己的資料：

```ts payment-status.ts
// payment-status.ts —— 判別聯合：kind 決定其餘欄位
interface PendingPayment {
  kind: 'pending';
}
interface PaidPayment {
  kind: 'paid';
  paidAt: string;
  method: 'card' | 'transfer';
}
interface RefundedPayment {
  kind: 'refunded';
  refundedAt: string;
  amount: number;
}
interface FailedPayment {
  kind: 'failed';
  reason: string;
}

export type PaymentStatus = PendingPayment | PaidPayment | RefundedPayment | FailedPayment;

function assertNever(value: never): never {
  throw new Error(`未處理的付款狀態：${JSON.stringify(value)}`);
}

export function describePayment(payment: PaymentStatus): string {
  switch (payment.kind) {
    case 'pending':
      return '等待付款';
    case 'paid':
      return `已付款（${payment.method}）${payment.paidAt}`;
    case 'refunded':
      return `已退款 NT$ ${payment.amount}，${payment.refundedAt}`;
    case 'failed':
      return `付款失敗：${payment.reason}`;
    default:
      return assertNever(payment);
  }
}

// 縮小之前存取專屬欄位
export function paidTime(payment: PaymentStatus): string {
  return payment.paidAt;
}

console.log(describePayment({ kind: 'paid', paidAt: '2026-11-29', method: 'card' }));
console.log(describePayment({ kind: 'failed', reason: '卡片餘額不足' }));
console.log(describePayment({ kind: 'refunded', refundedAt: '2026-11-30', amount: 2990 }));
console.log(describePayment({ kind: 'paid', paidAt: '2026-11-29' }));
```

```text
payment-status.ts(43,18): error TS2339: Property 'paidAt' does not exist on type 'PaymentStatus'.
  Property 'paidAt' does not exist on type 'FailedPayment'.
payment-status.ts(49,29): error TS2345: Argument of type '{ kind: "paid"; paidAt: string; }' is not assignable to parameter of type 'PaymentStatus'.
  Property 'method' is missing in type '{ kind: "paid"; paidAt: string; }' but required in type 'PaidPayment'.
```

**解析**

- 每個 `case` 裡，`payment` 被縮小成對應的成員：`case 'paid'` 裡可以用 `paidAt` 與 `method`，`case 'refunded'` 裡可以用 `amount`。
- `paidTime` 在縮小之前存取 `paidAt` 被擋：不是每個狀態都有付款時間。訊息還列出缺這個欄位的成員。
- 最後一行建立 `paid` 卻漏了 `method`：判別欄位寫 `'paid'` 後，編譯器就知道這個物件必須符合 `PaidPayment` 的全部欄位。
- 「不可能的組合」直接做不出來：沒有「已付款但沒有付款時間」或「失敗但有退款金額」的物件。

{% mermaid graph TB %}
P["payment: PaymentStatus"] --> SW{"switch payment.kind"}
SW -->|"pending"| A["PendingPayment<br/>沒有額外欄位"]
SW -->|"paid"| B["PaidPayment<br/>paidAt, method"]
SW -->|"refunded"| C["RefundedPayment<br/>refundedAt, amount"]
SW -->|"failed"| D["FailedPayment<br/>reason"]
SW -->|"default"| N["never<br/>全部處理完才會是 never"]

classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class P base
class A,B,C,D hit
class N limit
{% endmermaid %}

**窮盡檢查：新增狀態時，漏處理的地方會報錯**

`default` 裡的 `assertNever(payment)` 要求參數是 `never`。四個 `case` 都處理完之後，`payment` 剩下的型別就是 `never`，這一行通過。現在金流多了一個「爭議中」狀態：

```ts payment-status.ts
// 新增（其餘不變）
interface DisputedPayment {
  kind: 'disputed';
  caseId: string;
}

export type PaymentStatus =
  | PendingPayment
  | PaidPayment
  | RefundedPayment
  | FailedPayment
  | DisputedPayment;
```

```text
payment-status.ts(42,26): error TS2345: Argument of type 'DisputedPayment' is not assignable to parameter of type 'never'.
```

**解析**

- 新增成員之後，`describePayment` 的 `switch` 沒有 `disputed` 的 `case`，落到 `default`，此時 `payment` 的型別是 `DisputedPayment`，不是 `never`，所以 `assertNever` 報錯。
- 錯誤出現在「該處理卻沒處理」的位置。所有用 `switch` 對付款狀態分流的函式，都會一起報錯，逐個補。
- 這就是第三章提到的 `never` 的第二個用途：用「剩下的型別是 `never`」證明分支窮盡。
- `assertNever` 在執行期也有用：如果資料真的帶來一個編譯器不知道的狀態（例如 API 比前端先上線），它會丟出明確的錯誤訊息，而不是悄悄回 `undefined`。

## 縮小失敗的幾種形狀

縮小是編譯器的推論，有些寫法會讓它失效。下面一份檔案集中這幾種情況，也包含 `filter` 的最近改進：

```ts narrowing-fail.ts
// narrowing-fail.ts —— 縮小失敗與成功
interface PaidPayment {
  kind: 'paid';
  paidAt: string;
}
interface FailedPayment {
  kind: 'failed';
  reason: string;
}
type PaymentStatus = PaidPayment | FailedPayment;

// 失敗 1：判別欄位寫成 string，縮小失效
interface LoosePaid {
  kind: string;
  paidAt: string;
}
interface LooseFailed {
  kind: string;
  reason: string;
}
function looseDescribe(p: LoosePaid | LooseFailed): string {
  if (p.kind === 'paid') return p.paidAt;
  return 'x';
}

// 失敗 2：let 在之後被重新指派，callback 裡縮小消失
function scheduleNotice(initial: PaymentStatus): void {
  let current = initial;
  if (current.kind === 'paid') {
    setTimeout(() => console.log(current.paidAt), 10);
  }
  current = { kind: 'failed', reason: '重試失敗' };
}

// 同樣的寫法，不再重新指派：縮小保留
function scheduleNoticeOk(initial: PaymentStatus): void {
  const current = initial;
  if (current.kind === 'paid') {
    setTimeout(() => console.log(current.paidAt), 10);
  }
}

// 失敗 3：switch 沒寫完，函式少一條回傳路徑
function describe(p: PaymentStatus): string {
  switch (p.kind) {
    case 'paid':
      return p.paidAt;
  }
}

// 成功：filter 的型別守衛可自動推論
const maybeIds: (string | undefined)[] = ['A1001', undefined, 'A1003'];
const ids = maybeIds.filter((id) => id !== undefined);
const probe: never = ids;

// 成功：用 const 解構判別欄位，也能縮小
function fromDestructure(p: PaymentStatus): string {
  const { kind } = p;
  if (kind === 'paid') return p.paidAt;
  return p.reason;
}
```

```text
narrowing-fail.ts(22,35): error TS2339: Property 'paidAt' does not exist on type 'LooseFailed | LoosePaid'.
  Property 'paidAt' does not exist on type 'LooseFailed'.
narrowing-fail.ts(30,42): error TS2339: Property 'paidAt' does not exist on type 'PaymentStatus'.
  Property 'paidAt' does not exist on type 'FailedPayment'.
narrowing-fail.ts(44,38): error TS2366: Function lacks ending return statement and return type does not include 'undefined'.
narrowing-fail.ts(54,7): error TS2322: Type 'string[]' is not assignable to type 'never'.
```

**解析**

- 失敗 1：判別欄位的型別必須是字面量。`kind: string` 讓 `p.kind === 'paid'` 無法排除另一個成員。修法是把 `kind` 寫成字面量。
- 失敗 2：`let current` 之後又被重新指派，編譯器不能保證 `setTimeout` 的 callback 執行時 `current` 還是 `paid`，縮小在 callback 裡消失。`scheduleNoticeOk` 改成 `const`，同樣的 `if` 縮小就留得住。
- 失敗 3：沒寫 `default`，也沒覆蓋全部 `case`，函式有一條沒有回傳的路徑。這是不用 `assertNever` 時，編譯器給的最低限度保護。
- 成功的 `filter`：`maybeIds.filter((id) => id !== undefined)` 的結果是 `string[]`（最後一個錯是我用 `never` 逼出的型別，訊息裡的 `string[]` 就是推斷結果）。這個推論是 TypeScript 5.5 之後才有的；更早的版本要自己寫 `(id): id is string =>`。
- 成功的解構：用 `const { kind } = p` 取出判別欄位後比對，`p` 同樣被縮小。

## 聯合與 enum 怎麼選

TypeScript 還有 `enum`，也能表達「有限選項」。用同樣的 `OrderStatus` 看它的代價：

```ts status-enum.ts
// status-enum.ts —— enum 會產生執行期物件
enum OrderStatusEnum {
  Draft = 'draft',
  Placed = 'placed',
}

console.log(OrderStatusEnum.Placed);

// 字串 literal 不能直接給 enum 型別
function ship(status: OrderStatusEnum): void {
  console.log(status);
}
ship('placed');
```

```text
status-enum.ts(13,6): error TS2345: Argument of type '"placed"' is not assignable to parameter of type 'OrderStatusEnum'.
```

```bash terminal
node status-enum.ts
```

```text
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

```bash terminal
tsc --noEmit --erasableSyntaxOnly
```

```text
status-enum.ts(2,6): error TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.
```

**解析**

- `enum` 編譯後會變成一個真實的 JavaScript 物件。聯合型別編譯後什麼都不留（純型別）。
- 外部傳進來的字串 `'placed'` 不能直接給 `enum` 型別的參數，要寫成 `OrderStatusEnum.Placed`。對 API 回來的字串、URL 參數很不方便。
- Node 的「只刪型別」模式、其他轉譯器，遇到 `enum` 這類需要產生程式碼的語法會失敗或要求額外設定。`erasableSyntaxOnly` 旗標可以在專案裡提早禁止這類語法。

**怎麼選**

- 預設用字面量聯合（本篇的 `OrderStatus`、`PaymentStatus`）：純型別、不用多一層轉換、轉譯器零設定。
- 需要把選項列出來（下拉選單）：`as const` 陣列加 `(typeof X)[number]`，仍然是聯合。
- `enum`：只在既有專案已經大量使用、或必須和外部程式碼以 `enum` 形式互通時才保留，新程式不要加。
- 要不要 `erasableSyntaxOnly`：專案會被 Node 直接執行或由多種轉譯器處理時，開；否則是團隊約定。

聯合還能和泛型、對映型別、條件型別組合出更多衍生型別，那是 {% post_link typescript-7-typesystem 型別系統進階 %} 的內容。

回到 OrderDesk：訂單狀態是四個字面量的聯合，付款狀態是以 `kind` 判別的聯合，每個狀態帶自己的資料；新增狀態時，漏處理的地方由 `assertNever` 一一報出。下一章把 `Order` 本身的形狀定下來。

# 物件型別：type 與 interface

Order 這種有很多欄位的資料怎麼用型別描述、選填與唯讀各自擋什麼，以及 `type` 與 `interface` 在 OrderDesk 該怎麼選。

## Order 的完整模型

前兩章零碎地宣告過 `Order` 與 `OrderItem`。這一節把它定下來，也加上第一章沒有的兩種修飾：`readonly`（唯讀）與 `?`（選填）：

```ts order-model.ts
// order-model.ts —— OrderDesk 的資料模型
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface Coupon {
  code: string;
  percentOff: number;
}

export interface OrderItem {
  readonly sku: string;
  name: string;
  price: number;
  qty: number;
}

export interface Order {
  readonly id: string;
  status: OrderStatus;
  items: readonly OrderItem[];
  coupon?: Coupon;
  note?: string;
}

const order: Order = {
  id: 'A1001',
  status: 'placed',
  items: [{ sku: 'KB-87', name: '機械鍵盤', price: 2990, qty: 1 }],
};

// readonly 擋下的
order.id = 'A9999';
order.items.push({ sku: 'MS-02', name: '無線滑鼠', price: 890, qty: 1 });
order.items[0].sku = 'KB-88';

// readonly 沒擋的（只有一層）
order.items[0].qty = 5;
const mutableView: { id: string } = order;
mutableView.id = 'A8888';
console.log(order.id, order.items[0].qty);
```

```text
order-model.ts(31,7): error TS2540: Cannot assign to 'id' because it is a read-only property.
order-model.ts(32,13): error TS2339: Property 'push' does not exist on type 'readonly OrderItem[]'.
order-model.ts(33,16): error TS2540: Cannot assign to 'sku' because it is a read-only property.
```

```bash terminal
node order-model.ts
```

```text
A8888 5
```

**解析**

- 訂單編號、商品 SKU 建立後不該改，標 `readonly`，賦值時編譯器擋下。
- `items: readonly OrderItem[]` 是唯讀陣列：沒有 `push`、`pop` 等會改陣列的方法。要新增明細，產生新陣列（`[...order.items, newItem]`）。
- `readonly` 只管一層。`order.items[0].qty = 5` 沒有被擋，因為 `OrderItem.qty` 沒標 `readonly`。
- 唯讀可以被繞過：`const mutableView: { id: string } = order` 合法（結構相容就能指派），透過 `mutableView` 改掉 `id`。最後輸出的 `A8888` 就是證據。
- `readonly` 只存在編譯期，執行期完全不阻止修改。要真的凍結物件，需要 `Object.freeze`（那是執行期的另一件事）。

**易混點：readonly 的用途**

- 它是意圖的聲明加上錯誤提示，擋的是「經由這個型別」的修改。
- 價值最大的位置是函式參數：收 `readonly OrderItem[]` 的函式，等於向呼叫端保證「我不會改你的陣列」。
- `Order` 的 `status` 沒標 `readonly`，因為訂單狀態本來就要變；標與不標是業務決定。

## 選填、null 與 undefined

OrderDesk 的資料有三種「沒有」，意思不同，型別要區分：

```ts optional.ts
// optional.ts —— 三種「沒有」的寫法
interface Coupon {
  code: string;
}

interface OrderDraft {
  note?: string; // 欄位可以不存在
  coupon: Coupon | null; // 欄位一定在，值可以是 null（API 明確回 null）
  giftMessage: string | undefined; // 欄位一定在，值可以是 undefined
}

const a: OrderDraft = { coupon: null }; // giftMessage 漏寫
const b: OrderDraft = { coupon: null, giftMessage: undefined };
const c: OrderDraft = { coupon: null, giftMessage: undefined, note: undefined };

function noteLength(draft: OrderDraft): number {
  return draft.note.length;
}
console.log(a, b, c, noteLength);
```

```text
optional.ts(12,7): error TS2741: Property 'giftMessage' is missing in type '{ coupon: null; }' but required in type 'OrderDraft'.
optional.ts(17,10): error TS18048: 'draft.note' is possibly 'undefined'.
```

**解析**

- `note?: string`：這個欄位可以不寫。讀的時候型別是 `string | undefined`，所以 `draft.note.length` 被擋。
- `coupon: Coupon | null`：欄位一定要有，值可以是 `null`。對應 API 明確回傳 `null` 的語意。
- `giftMessage: string | undefined`：欄位一定要有，值可以是 `undefined`。漏寫不行（第 12 行），明確寫 `undefined` 才行。這和 `?` 不同：`?` 允許整個欄位不存在。
- 預設情況下，`note?: string` 也允許寫成 `note: undefined`（第 14 行沒報錯）。

打開 `exactOptionalPropertyTypes` 後，`?` 的語意變得更嚴格：欄位可以不存在，但存在時不能是 `undefined`：

```bash terminal
tsc --noEmit --exactOptionalPropertyTypes
```

```text
optional.ts(14,7): error TS2375: Type '{ coupon: null; giftMessage: undefined; note: undefined; }' is not assignable to type 'OrderDraft' with 'exactOptionalPropertyTypes: true'. Consider adding 'undefined' to the types of the target's properties.
  Types of property 'note' are incompatible.
    Type 'undefined' is not assignable to type 'string'.
```

**怎麼選：三種寫法**

- 「使用者可能沒填」「PATCH 只送有改的欄位」：用 `?`，並讀的時候處理 `undefined`。
- 「API 有這個欄位，值明確是『沒有』」：`T | null`，與 JSON 的 `null` 對齊。
- `T | undefined` 且欄位必填：用在「呼叫端必須明確表態」的函式或元件參數。
- `exactOptionalPropertyTypes`：想區分「沒有這個鍵」與「鍵是 `undefined`」時開。代價是既有程式裡寫 `note: undefined` 的地方都要改。

## 結構型別與過量屬性檢查

TypeScript 的物件相容是看「形狀」，不是看名字（結構型別，structural typing）：只要有需要的欄位就能用，多餘的欄位不影響。但寫成物件字面量直接傳時，會有額外檢查：

```ts shape.ts
// shape.ts —— 結構型別與過量屬性檢查
interface OrderItem {
  sku: string;
  qty: number;
}

function totalQty(items: OrderItem[]): number {
  return items.reduce((sum, item) => sum + item.qty, 0);
}

// 物件字面量直接傳：多出來的欄位被擋（過量屬性檢查）
totalQty([{ sku: 'KB-87', qty: 1, price: 2990 }]);

// 先放進變數再傳：形狀相容就過
const fromApi = { sku: 'KB-87', qty: 1, price: 2990 };
console.log(totalQty([fromApi]));

// 全部欄位都選填的型別：打錯字也要擋
interface ShippingOptions {
  express?: boolean;
  giftWrap?: boolean;
}
function ship(options: ShippingOptions): void {
  console.log(options);
}
ship({ expres: true });
const typo = { expres: true };
ship(typo);
```

```text
shape.ts(12,35): error TS2353: Object literal may only specify known properties, and 'price' does not exist in type 'OrderItem'.
shape.ts(26,8): error TS2561: Object literal may only specify known properties, but 'expres' does not exist in type 'ShippingOptions'. Did you mean to write 'express'?
shape.ts(28,6): error TS2559: Type '{ expres: boolean; }' has no properties in common with type 'ShippingOptions'.
```

**解析**

- `fromApi` 多了 `price`，但先放進變數再傳就沒事：編譯器只要求「有 `sku` 與 `qty`」。
- 直接寫字面量時多餘的欄位會報錯（過量屬性檢查，excess property check）。這是為了抓拼錯字：你在這個位置寫的每一個欄位，幾乎都是故意的。
- 第三組：`ShippingOptions` 全部欄位都選填，任何物件的形狀都「相容」，打錯字的 `{ expres: true }` 也可以通過。編譯器對這種全選填的型別（弱型別，weak type）多一道檢查：如果給的物件跟它完全沒有共同欄位就報錯（第 28 行）。
- 所以：不要以為「通過型別檢查」就代表「欄位名正確」。能抓到錯字的前提是目標型別有至少一個必填欄位或是用字面量直接傳。

## interface 與 type 怎麼選

兩者都能描述物件形狀，日常重疊度很高。差別在這幾個行為：

```ts extend.ts
// extend.ts —— interface extends 與 type 交集
interface OrderItem {
  sku: string;
  price: number;
  qty: number;
}

// interface extends：衝突當場報錯
interface BadDigitalItem extends OrderItem {
  qty: string;
}

// type 交集：衝突不報錯，qty 變成 never
type SilentDigitalItem = OrderItem & { qty: string };
declare const d: SilentDigitalItem;
const asNumber: number = d.qty;
const asText: string = d.qty;

// 正確：extends 加欄位
interface DigitalItem extends OrderItem {
  downloadUrl: string;
}

// 宣告合併：同名 interface 會合併；同名 type 直接報錯
interface Coupon {
  code: string;
}
interface Coupon {
  percentOff: number;
}
const coupon: Coupon = { code: 'WELCOME10' };

type Carrier = { name: string };
type Carrier = { trackingUrl: string };
console.log(coupon, asNumber, asText);
```

```text
extend.ts(9,11): error TS2430: Interface 'BadDigitalItem' incorrectly extends interface 'OrderItem'.
  Types of property 'qty' are incompatible.
    Type 'string' is not assignable to type 'number'.
extend.ts(31,7): error TS2741: Property 'percentOff' is missing in type '{ code: string; }' but required in type 'Coupon'.
extend.ts(33,6): error TS2300: Duplicate identifier 'Carrier'.
extend.ts(34,6): error TS2300: Duplicate identifier 'Carrier'.
```

**解析**

- 錯（interface extends 衝突）：`qty` 在父型別是 `number`，子型別寫 `string`，宣告當下報錯。這是 `extends` 的保護。
- 勉強（type 交集衝突）：`OrderItem & { qty: string }` 沒有任何錯誤。`qty` 同時要是 `number` 與 `string`，不可能的值，型別變成 `never`；`never` 可以指派給任何型別，所以 `asNumber` 與 `asText` 兩行都不報錯。靜默的矛盾比明確的錯誤更危險。
- 正確：用 `extends` 加欄位，衝突會被擋。
- 宣告合併（declaration merging）：同名的 `interface` 會合併成一個。第二個 `Coupon` 與第一個合併了，所以 `{ code: 'WELCOME10' }` 缺 `percentOff`。同名的 `type` 則直接報重複。
- 合併是 `interface` 獨有的能力，也是它的風險：同一個範圍內不小心重名，錯誤訊息只會說「缺欄位」，不是「重複宣告」。它的合理用途是擴充全域型別或第三方套件的型別。

**怎麼選**

- 描述物件形狀（`Order`、`OrderItem`、`Coupon`）：用 `interface`。`extends` 遇到欄位衝突會當場報錯，不會像交集型別那樣靜默。
- 聯合、函式型別、元組、`typeof` 衍生出來的型別：只能用 `type`（`interface` 做不到）。
- 需要組合兩個物件型別時：優先 `interface X extends A, B`；用 `A & B` 時要自己確認欄位沒有衝突。
- 全專案統一一個約定比選哪邊重要。這份 OrderDesk 的約定是「物件形狀用 `interface`，其他用 `type`」。要用 lint 規則強制，放到 {% post_link typescript-7-production 上線與驗證 %}。
- 不要期待 `interface` 與 `type` 在執行期有任何不同：兩者編譯後都不留痕跡。

回到 OrderDesk：`Order` 有了 `readonly` 的編號、選填的備註與優惠券、唯讀的明細陣列；你也知道哪些修飾能擋、哪些只是意圖；`interface` 用在物件形狀，`type` 用在聯合與別名。下一章是函式。

# 函式型別

運費與折扣這類「可替換的計算」怎麼用函式型別描述、參數與回傳型別怎麼定，以及 overload（函式多載）什麼時候值得寫。

## 參數與回傳型別

函式的型別由參數與回傳決定。參數有三種變化：預設值、選填、剩餘參數；回傳有 `void`：

```ts format.ts
// format.ts —— 參數的三種變化與 void callback
interface OrderItem {
  name: string;
  price: number;
  qty: number;
}

// 預設值＝選填：呼叫端可省略，型別自動是 string
function formatLine(item: OrderItem, currency = 'NT$'): string {
  return `${item.name} × ${item.qty}　${currency} ${item.price * item.qty}`;
}

// 選填參數：型別是 T | undefined，要自己處理
function formatNote(note?: string): string {
  return note === undefined ? '（無備註）' : `備註：${note}`;
}

// 剩餘參數：收成陣列
function joinNames(separator: string, ...names: string[]): string {
  return names.join(separator);
}

const item: OrderItem = { name: '機械鍵盤', price: 2990, qty: 1 };
console.log(formatLine(item));
console.log(formatLine(item, 'USD'));
console.log(formatNote());
console.log(joinNames('、', '鍵盤', '滑鼠', '耳機'));

// 選填參數放前面：不合法
function bad(note?: string, id: string): void {}

// void callback：回傳值被忽略，但宣告 void 的函式本身不能 return 值
type OnPaid = (orderId: string) => void;
const logs: string[] = [];
const onPaid: OnPaid = (id) => logs.push(id); // push 回傳 number，仍可指派
console.log(onPaid('A1001'), logs);

function notify(): void {
  return 1;
}
```

```text
format.ts(30,29): error TS1016: A required parameter cannot follow an optional parameter.
format.ts(39,3): error TS2322: Type 'number' is not assignable to type 'void'.
```

```bash terminal
node format.ts
```

```text
機械鍵盤 × 1　NT$ 2990
機械鍵盤 × 1　USD 2990
（無備註）
鍵盤、滑鼠、耳機
1 [ 'A1001' ]
```

**解析**

- `currency = 'NT$'`：有預設值的參數自動變成選填，型別從預設值推斷成 `string`，不用另外寫。
- `note?: string`：選填，函式內讀到的型別是 `string | undefined`，要自己處理。
- `...names: string[]`：剩餘參數，收成陣列。
- 選填參數不能排在必填參數前面（TS1016），否則呼叫端沒辦法省略它。
- `void` 的兩個面向：宣告為 `void` 的函式本身不能 `return 1`（第 39 行被擋）；但一個函式型別的回傳是 `void` 時，傳進來的函式可以回傳值，回傳值會被忽略。輸出的 `1` 是 `logs.push(id)` 的結果，型別說它是 `void`，執行期它是數字 1。所以不要拿 `void` 回傳值做任何事。
- 後者是刻意的：`array.forEach((x) => list.push(x))` 這種寫法，callback 的箭頭函式有回傳值，仍然可以傳。

## 把函式當值：PricingRule 與 callback

運費與折扣是「訂單進、金額出」的計算，而且規則會常換。把規則的形狀定成一個函式型別，就能把規則當資料傳來傳去：

```ts pricing.ts
// pricing.ts —— 運費與折扣：函式型別與 callback
export interface OrderItem {
  sku: string;
  price: number;
  qty: number;
}
export interface Order {
  id: string;
  items: readonly OrderItem[];
  region: 'tw-main' | 'tw-island';
}

// 函式型別別名：規則的「形狀」
export type PricingRule = (order: Order) => number;

const subtotalOf = (order: Order): number =>
  order.items.reduce((sum, item) => sum + item.price * item.qty, 0);

// 運費規則：未滿 3000 付運費，離島加價
export const shippingRule: PricingRule = (order) => {
  const base = subtotalOf(order) >= 3000 ? 0 : 80;
  return order.region === 'tw-island' ? base + 120 : base;
};

// 折扣規則：滿 5000 折 200
export const bulkDiscountRule: PricingRule = (order) => (subtotalOf(order) >= 5000 ? -200 : 0);

// 收一組規則，加總
export function applyRules(order: Order, rules: readonly PricingRule[]): number {
  return rules.reduce((sum, rule) => sum + rule(order), subtotalOf(order));
}

const order: Order = {
  id: 'A1001',
  region: 'tw-island',
  items: [{ sku: 'KB-87', price: 2990, qty: 1 }],
};
console.log(applyRules(order, [shippingRule, bulkDiscountRule]));

// callback 參數由上下文推斷，不用自己標
console.log(applyRules(order, [(o) => o.items.length * 10]));
```

```bash terminal
node pricing.ts
```

```text
3190
3000
```

**解析**

- `type PricingRule = (order: Order) => number`：函式型別的寫法是「參數列表 `=>` 回傳型別」。
- `shippingRule` 標了 `PricingRule` 之後，箭頭函式的參數 `order` 不用再標：型別從 `PricingRule` 來（上下文型別，contextual typing）。
- 3190 = 小計 2990 + 運費 80 + 離島加價 120；折扣規則未滿 5000，是 0。
- 最後一行的 `(o) => o.items.length * 10`，`o` 也沒標，但編譯器知道它是 `Order`，因為 `rules` 的元素型別是 `PricingRule`。

接著看傳進來的函式型別不合時會發生什麼。下面是刻意寫錯的例子，接在同一個 `pricing.ts` 後面，只用來看 `tsc` 的訊息；加進去之後，`node` 會在最後一行丟 `TypeError`（`coupon` 是 `undefined`），所以看完就拿掉：

```ts pricing.ts
// 錯：參數型別不符
applyRules(order, [(o: string) => o.length]);

// 錯：回傳型別不符
applyRules(order, [(o) => `運費 ${o.id}`]);

// 可以：少收參數（呼叫端多給的會被忽略）
applyRules(order, [() => 0]);

// 錯：多要參數（呼叫端不會給）
applyRules(order, [(o: Order, coupon: string) => coupon.length]);
```

```text
pricing.ts(44,20): error TS2322: Type '(o: string) => number' is not assignable to type 'PricingRule'.
  Types of parameters 'o' and 'order' are incompatible.
    Type 'Order' is not assignable to type 'string'.
pricing.ts(47,27): error TS2322: Type 'string' is not assignable to type 'number'.
pricing.ts(53,20): error TS2322: Type '(o: Order, coupon: string) => number' is not assignable to type 'PricingRule'.
  Target signature provides too few arguments. Expected 2 or more, but got 1.
```

**解析**

- 參數型別不符：`PricingRule` 會傳 `Order` 進來，你的函式卻說只收 `string`。
- 回傳型別不符：回傳字串，但規則要的是 `number`。
- 少收參數可以：`() => 0` 完全忽略參數，是合法的。JavaScript 本來就允許呼叫端多傳。
- 多要參數不行：呼叫端只會給一個 `Order`，函式卻要第二個 `coupon`。

**怎麼選：函式型別怎麼寫**

- 要重複使用、或是有名字有意義的形狀（`PricingRule`）：`type` 別名。
- 只用一次的 callback 參數：直接寫在參數上（`(order: Order) => number`）。
- callback 的參數：交給上下文推斷，不標；要標時，標的型別必須能接住呼叫端傳來的值。
- 比起「規則是一個類別或介面」，函式型別更輕：規則只需要一個動作時，用函式；規則需要多個方法與內部狀態時，才考慮物件。

## async 與 Promise

訂單通常從遠端查，函式回傳的是 `Promise<T>`，也就是「承諾未來給你一個 `T`」。最常見的錯是忘了 `await`：

```ts repository.ts
// repository.ts —— 非同步查訂單：忘了 await
interface Order {
  id: string;
  total: number;
}

const store: Order[] = [{ id: 'A1001', total: 4670 }];

async function loadOrder(id: string): Promise<Order | undefined> {
  await new Promise((resolve) => setTimeout(resolve, 5));
  return store.find((o) => o.id === id);
}

async function main(): Promise<void> {
  const forgot = loadOrder('A1001');
  console.log(forgot.total); // 忘了 await

  const order = await loadOrder('A1001');
  if (order === undefined) return;
  console.log(order.total);
}
main();
```

```text
repository.ts(16,22): error TS2339: Property 'total' does not exist on type 'Promise<Order | undefined>'.
```

```bash terminal
node repository.ts
```

```text
undefined
4670
```

**解析**

- `async` 函式的回傳型別一定是 `Promise<...>`。函式內 `return` 的是 `Order | undefined`，外面看到的是 `Promise<Order | undefined>`。
- `forgot.total`：型別是 `Promise`，沒有 `total`，編譯期就擋下。在 JavaScript 裡這行不報錯，印出 `undefined`，輸出第一行就是證據。
- `await` 之後才拿到 `Order | undefined`。`find` 可能找不到，所以要先 `if (order === undefined) return` 縮小，才能用 `order.total`。
- 這和第一章的故事是同一件事：JavaScript 的錯默默地變成 `undefined`，TypeScript 在編譯期把它變成錯誤。

## overload：值得與不值得

overload 是替同一個函式寫多個「呼叫簽名」（overload signature），每個簽名可以有不同的參數與回傳型別，最後再寫一個實作簽名（implementation signature）。

適合的情況：回傳型別隨參數的形狀而變。OrderDesk 要同時支援「算一張單」與「算一批單」：

```ts totals.ts
// totals.ts —— overload：回傳型別跟著參數形狀走
interface Order {
  id: string;
  total: number;
}

// 前兩行是 overload signatures，第三行是 implementation signature
function totalsOf(order: Order): number;
function totalsOf(orders: readonly Order[]): number[];
function totalsOf(input: Order | readonly Order[]): number | number[] {
  return 'id' in input ? input.total : input.map((o) => o.total);
}

const one = totalsOf({ id: 'A1001', total: 4670 });
const many = totalsOf([
  { id: 'A1001', total: 4670 },
  { id: 'A1002', total: 1370 },
]);
console.log(one.toFixed(0), many.map((n) => n.toFixed(0)));

// 實作簽名對外不可見：參數是聯合時沒有任何簽名吻合
totalsOf(Math.random() > 0.5 ? { id: 'A1', total: 1 } : [{ id: 'A2', total: 2 }]);
```

```text
totals.ts(22,34): error TS2769: No overload matches this call.
  The last overload gave the following error.
    Object literal may only specify known properties, and 'id' does not exist in type 'readonly Order[]'.
```

**解析**

- 傳單張，`one` 是 `number`；傳陣列，`many` 是 `number[]`。呼叫端不用自己縮小。
- 實作簽名只服務函式內部，呼叫端看不見它：參數型別是聯合（可能單張或陣列）時，沒有一個簽名吻合，會報 `No overload matches this call`。
- 沒有 overload 的話，只能寫成 `(input: Order | readonly Order[]) => number | number[]`，每次呼叫都要自己縮小回傳。

**易混點：順序決定誰勝出**

編譯器由上往下找第一個吻合的簽名。把「範圍窄」的放在後面，它永遠輪不到：

```ts summary.ts
// summary.ts —— overload：第一個吻合的簽名勝出
interface Order {
  id: string;
  total: number;
}
interface DraftOrder extends Order {
  draftedAt: string;
}
interface OrderSummary {
  label: string;
}
interface DraftSummary {
  label: string;
  expiresAt: string;
}

// 錯：寬的在前，DraftOrder 也先吻合 Order
function summarizeWrong(order: Order): OrderSummary;
function summarizeWrong(order: DraftOrder): DraftSummary;
function summarizeWrong(order: Order | DraftOrder): OrderSummary | DraftSummary {
  return 'draftedAt' in order
    ? { label: `草稿 ${order.id}`, expiresAt: order.draftedAt }
    : { label: order.id };
}

// 正確：窄的在前
function summarizeRight(order: DraftOrder): DraftSummary;
function summarizeRight(order: Order): OrderSummary;
function summarizeRight(order: Order | DraftOrder): OrderSummary | DraftSummary {
  return 'draftedAt' in order
    ? { label: `草稿 ${order.id}`, expiresAt: order.draftedAt }
    : { label: order.id };
}

const draft: DraftOrder = { id: 'D2001', total: 990, draftedAt: '2026-11-29' };
const w = summarizeWrong(draft); // 型別：OrderSummary（拿不到 expiresAt）
const r = summarizeRight(draft); // 型別：DraftSummary
const r2 = summarizeRight({ id: 'A1001', total: 4670 }); // 型別：OrderSummary
console.log(w.label, r.expiresAt, r2.label);
```

**解析**

- `DraftOrder` 是 `Order` 的子型別，傳給 `summarizeWrong` 時第一個簽名就吻合，回傳 `OrderSummary`，取不到 `expiresAt`。
- 順序改成窄的在前，同一個 `draft` 才會得到 `DraftSummary`。
- 字串字面量參數是例外：我在 7.0.2 試過 `labelOf(status: 'shipped')` 與 `labelOf(status: OrderStatus)` 不論先後，都會挑到 `'shipped'` 那個。物件型別就沒有這個例外，順序要自己管。

**怎麼選：什麼時候寫 overload**

- 寫：回傳型別真的隨參數形狀而變，而且你不想讓呼叫端自己縮小（`totalsOf` 單張／多張）。
- 不寫：參數不同但回傳相同，用聯合型別 `(x: A | B) => R` 就夠。
- 不寫：兩種用法差很多，拆成兩個函式（`totalOf`、`totalsOf`）更直白，名稱本身就是文件。
- 寫之前先想泛型能不能表達：「回傳型別依參數型別而定」常常是泛型的工作，見 {% post_link typescript-7-typesystem 型別系統進階 %}。
- 窄的簽名放前面；實作簽名不會對外露出。

## 回到 OrderDesk：把前面接成一份

把第一章的 `order.ts` 改成零錯誤：付款狀態換成判別聯合、規則換成函式型別、字串價格在邊界轉成數字。

```ts orderdesk.ts
// orderdesk.ts —— 前五章接成一份
type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

interface PendingPayment {
  kind: 'pending';
}
interface PaidPayment {
  kind: 'paid';
  paidAt: string;
}
interface FailedPayment {
  kind: 'failed';
  reason: string;
}
type PaymentStatus = PendingPayment | PaidPayment | FailedPayment;

interface OrderItem {
  readonly sku: string;
  name: string;
  price: number;
  qty: number;
}

interface Order {
  readonly id: string;
  status: OrderStatus;
  payment: PaymentStatus;
  discount: number;
  items: readonly OrderItem[];
}

type PricingRule = (order: Order) => number;

const subtotalOf: PricingRule = (order) =>
  order.items.reduce((sum, item) => sum + item.price * item.qty, 0);

const shippingRule: PricingRule = (order) => (subtotalOf(order) >= 3000 ? 0 : 80);
const discountRule: PricingRule = (order) => -order.discount;

function calcPayable(order: Order, rules: readonly PricingRule[] = [shippingRule, discountRule]): number {
  return rules.reduce((sum, rule) => sum + rule(order), subtotalOf(order));
}

function assertNever(value: never): never {
  throw new Error(`未處理的付款狀態：${JSON.stringify(value)}`);
}

function nextStep(order: Order): string {
  if (order.status === 'cancelled') return '已取消';
  switch (order.payment.kind) {
    case 'pending':
      return '等待付款';
    case 'paid':
      return order.status === 'shipped' ? '已出貨' : '準備出貨';
    case 'failed':
      return `付款失敗：${order.payment.reason}`;
    default:
      return assertNever(order.payment);
  }
}

// 邊界：金流回傳的價格可能是字串，進系統前轉成 number
function toPrice(raw: unknown): number {
  if (typeof raw === 'number') return raw;
  if (typeof raw === 'string' && raw.trim() !== '' && !Number.isNaN(Number(raw))) return Number(raw);
  throw new Error(`無法解析價格：${JSON.stringify(raw)}`);
}

const orders: Order[] = [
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
    items: [{ sku: 'HD-10', name: '耳機', price: toPrice('1290'), qty: 1 }],
  },
  {
    id: 'A1003',
    status: 'draft',
    payment: { kind: 'pending' },
    discount: 0,
    items: [{ sku: 'CB-01', name: '充電線', price: 290, qty: 3 }],
  },
];

for (const order of orders) {
  console.log(order.id, '應付', calcPayable(order), '下一步', nextStep(order));
}
```

```bash terminal
npm run typecheck
npm run dev
```

```text
A1001 應付 4670 下一步 準備出貨
A1002 應付 1370 下一步 付款失敗：卡片餘額不足
A1003 應付 950 下一步 等待付款
```

**解析**

- `npm run typecheck` 零錯誤輸出（檔案放在 `src/orderdesk.ts`）。第一章 `order.js` 悄悄算錯的三張訂單，這裡算對了：4670、1370、950。
- A1002 的 1370 = 1290 + 運費 80。第一章是 `NaN`，因為缺 `discount`；現在 `Order.discount` 是必填，漏寫在編譯期就擋下。
- A1003 的 950 = 870 + 80。欄位 `quantity` 打錯在現在的型別下做不出來。
- `nextStep` 靠付款狀態判別聯合分流：已付款、失敗、等待付款各有各的下一步；新增狀態時，`assertNever` 逼你補。
- `toPrice` 是第三章 `unknown` 的最小版：金流給的字串價格在進系統前就轉成數字，不依賴隱式轉換。
- 整份程式的金額單位一律是新台幣整數元。型別只保證它是 `number`，單位仍是約定，不是型別擋得住的。

# 半頁預告：同一個 Order 之後怎麼進 UI

這份型別模型接到畫面之後，會多出哪兩種不同的問題，以及各自放在哪一篇講。

## React 的 props

React 元件的輸入是 props，型別就是一個物件型別：`OrderRow` 收一個 `Order`、一個「付款完成」的 callback（也就是第六章的函式型別）。第四章的判別聯合會直接決定畫面怎麼分支；第五章的 `readonly` 就是「不要在元件裡改 props」的型別版本。事件型別、`useState` 的型別推斷、泛型元件，放在之後的 {% post_link typescript-7-react-idioms React 慣用語 %}。

## Angular 的 service 與 template

Angular 把同一個 `Order` 放進 service，回傳的是可觀察的資料流或 signal；畫面端是 template，型別檢查的範圍包含模板裡的表達式。第四章的縮小在模板裡要用 Angular 自己的控制流程語法才有效。這些屬於框架慣用法，放在之後的 {% post_link typescript-7-angular-idioms Angular 慣用語 %}。

兩者共通的地方只有一件事：本篇的 `order-model.ts` 不依賴任何框架，是純 TypeScript 型別。共用型別放在獨立的檔案，用 `import type { Order } from './order-model'` 引入，React 與 Angular 兩邊都吃同一份。專案怎麼組織多個這樣的檔案與套件，見 {% post_link typescript-7-projects 專案組織 %}。

# 專有名詞中英對照

前面各章出現的英文術語，中文怎麼說。

## 為什麼 JavaScript 在訂單流程會痛

- 靜態型別檢查（static type checking）
- 執行期（runtime）
- 編譯期（compile time）
- 隱式轉換（implicit coercion）
- 型別宣告（type declaration）
- 型別擦除（type erasure）：編譯後型別語法全部被移除

## 工具鏈：誰在檢查你的型別

- 語言服務（language service）
- 編譯器（compiler）：`tsc`
- 轉譯器（transpiler）
- 原生編譯器（native compiler）：7.0 以 Go 重寫的版本
- 檢查器（checker）：`--checkers` 控制的平行檢查執行緒
- 全域腳本（global script）：沒有 `import` 或 `export` 的檔案
- 嚴格模式（strict mode）
- 隱式 any（implicit any）
- 空值檢查（strict null checks）

## 基本型別、推斷與註記

- 型別推斷（type inference）
- 型別註記（type annotation）
- 字面量型別（literal type）
- 拓寬（widening）
- 上下文型別（contextual typing）
- 型別斷言（type assertion）
- 型別守衛（type guard）
- 可選串接（optional chaining）
- 空值合併（nullish coalescing）
- `any`、`unknown`、`never`

## 聯合、字面量與縮小

- 聯合型別（union type）
- 型別別名（type alias）
- 縮小（narrowing）
- 判別聯合（discriminated union）
- 判別欄位（discriminant）
- 窮盡檢查（exhaustiveness checking）
- 列舉（enum）
- 可擦除語法（erasable syntax）

## 物件型別：type 與 interface

- 介面（interface）
- 唯讀（readonly）
- 選填屬性（optional property）
- 結構型別（structural typing）
- 過量屬性檢查（excess property check）
- 弱型別（weak type）
- 交集型別（intersection type）
- 宣告合併（declaration merging）
- 索引簽名（index signature）、`Record`

## 函式型別

- 函式型別（function type）
- 預設參數（default parameter）
- 選填參數（optional parameter）
- 剩餘參數（rest parameter）
- 函式多載（function overload）
- 呼叫簽名（overload signature）
- 實作簽名（implementation signature）
- 承諾（`Promise`）

## 半頁預告：同一個 Order 之後怎麼進 UI

- 屬性（props）
- 服務（service）
- 模板（template）
- 僅型別引入（type-only import）：`import type`
