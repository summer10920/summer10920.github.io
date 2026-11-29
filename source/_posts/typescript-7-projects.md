---
title: 'TypeScript 7.0.2 專案組織：Modules、.d.ts 與 Project References'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
  - JavaScript
date: 2026-12-27 12:00:00
updated: 2026-11-29 12:20:00
---

![](assets/images/banner/typescript.png)

TypeScript 7 系列的第三篇：程式碼一多，問題就不再是「這個型別怎麼寫」，而是「這些檔案怎麼擺、第三方套件沒型別怎麼辦、tsconfig 為什麼越抄越怪、舊的 JavaScript 怎麼一點一點搬過來」。這篇仍然用電商後台 OrderDesk 當主線，閱讀順序：模組怎麼切 → 宣告檔與第三方 → 路徑、根目錄與專案引用 → tsconfig 的決策故事（含 7.0 工具鏈）→ 漸進導入舊 JS → 名詞。

<!-- more -->

本系列共五篇：{% post_link typescript-7-foundations 基礎 %} 用 `Order`、`OrderItem`、`PaymentStatus` 講完型別、聯合、物件與函式；{% post_link typescript-7-typesystem 型別系統進階 %} 講泛型與型別運算；本篇講專案組織；{% post_link typescript-7-production 上線與驗證 %} 講資料邊界與建置；{% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %} 是設定查表。本篇不再重講型別語法，只假設你讀過基礎篇：知道 `strict` 是什麼、看得懂 `interface Order`、分得清 `any` 與 `unknown`。

閱讀節奏上，這篇有五個彼此獨立的主題，每章結尾都有「回到 OrderDesk」的收束，你可以一天讀兩章，中間停下來讓前一章的概念沉澱。第四章是全篇的軸心，其他章的設定決定都會在那裡被整理成一份 `tsconfig.json`。

本篇鎖定 TypeScript 7.0.2（2026-11 的 `latest`）。多數實驗我同時用 5.9.3 跑一遍，兩者不同時我會明說。7.0 的幾個預設值與移除項目，是這篇很多決策的起點，所以先把版本邊界說清楚：

- 7.0 採用 6.0 的新預設，並把 6.0 標示為「將在 7.0 停止運作」的選項改成硬錯誤（官方公告 2026-07-08〈Announcing TypeScript 7.0〉的說法）。
- 公告與 7.0.2 實測對得上的預設變動包含：`strict` 預設 `true`、`noUncheckedSideEffectImports` 預設 `true`、`rootDir` 預設為 `tsconfig.json` 所在資料夾、`types` 不再自動載入 `@types/*`。`module` 在 `tsc --help --all` 仍顯示預設 `undefined`（不是 `esnext`），要輸出就明寫；細節與查表見 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。
- 7.0 不附帶程式化 API；公告說預期 7.1 會提供新的（而且與舊的不同的）API。需要 API 的工具怎麼辦，是第四章的重點。

{% note info %}
**範例的跑法**
實驗環境：macOS、Node.js 24.21.0、npm 11.19.0；`tsc` 為 7.0.2，對照用的是 5.9.3。每個有檔名的區塊都能存成同名檔案重現。輸出裡的絕對路徑我把專案根目錄換成 `<root>`，行與欄的位置原樣保留。遇到「Node 直接執行 `.ts`」的實驗，用的是 Node 24 內建的「只刪型別、不檢查」模式，`node 檔名.ts` 即可。
{% endnote %}

# 模組怎麼切開 OrderDesk

OrderDesk 的程式碼要分成幾層、層與層之間的 `import` 該往哪個方向走，以及型別 import、barrel 與循環依賴，在 `tsc` 和 Node 實際執行時各自會出什麼事。

## 先決定箭頭方向，再決定檔案放哪

OrderDesk 長到幾十個檔案之後，大致會分出三類程式碼：

- `domain/`：訂單、付款狀態、金額計算。只有型別和純函式，沒有網路、沒有畫面。
- `api/`：把外部世界（HTTP、金流 webhook）轉成領域型別。會依賴 `domain/`。
- `ui/`：畫面與事件。會同時用到 `api/` 與 `domain/`。

規則只有一句：依賴的箭頭只能指向 `domain/`，不能從 `domain/` 指出去。

{% mermaid graph TB %}
UI["ui/<br/>畫面、事件"] --> API["api/<br/>fetch、驗證、轉換"]
UI --> DOM["domain/<br/>型別、純函式"]
API --> DOM
DOM -.->|禁止| API

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132

class UI,API base
class DOM hit
linkStyle 3 stroke:#842029,stroke-width:2px,stroke-dasharray:5 5
{% endmermaid %}

```text layout.txt
orderdesk/
├─ package.json            "type": "module"
├─ tsconfig.json
└─ src/
   ├─ domain/
   │  ├─ index.ts          只有這個檔案對外
   │  ├─ order.ts
   │  └─ pricing.ts
   ├─ api/
   │  └─ client.ts
   └─ ui/
      └─ order-page.ts
```

**解析**

- `domain/` 放在最底層，是因為它最容易測：沒有副作用、不需要瀏覽器或 Node 的全域，輸入輸出都是資料。
- 箭頭方向不是美學，是為了讓「改一個檔案會牽動誰」可以預測：改 `ui/` 不會影響 `domain/`，改 `domain/` 才需要檢查所有人。
- 第三章會把這三層真的拆成三個 TypeScript 專案，讓「`domain/` 偷偷 import `ui/`」變成編譯錯誤；這一章先看模組本身的行為。

## ESM、`.ts` 副檔名，以及「tsc 通過、Node 卻失敗」

OrderDesk 的 `package.json` 寫了 `"type": "module"`，所有 `.ts` 與 `.js` 檔都是 ESM。先從最小的兩個檔案開始：

```ts src/domain/order.ts
// src/domain/order.ts —— 領域層：只放型別與純函式
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface OrderItem {
  readonly sku: string;
  price: number;
  qty: number;
}

export interface Order {
  readonly id: string;
  status: OrderStatus;
  items: readonly OrderItem[];
}

export const subtotalOf = (order: Order): number =>
  order.items.reduce((sum, item) => sum + item.price * item.qty, 0);
```

```ts src/api/client.ts
// src/api/client.ts —— API 層：把外部資料變成領域型別
import { Order, subtotalOf } from '../domain/order.ts';

export async function loadOrder(id: string): Promise<Order> {
  const order: Order = { id, status: 'placed', items: [{ sku: 'KB-87', price: 2990, qty: 1 }] };
  console.log('小計', subtotalOf(order));
  return order;
}

loadOrder('A1001');
```

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "allowImportingTsExtensions": true,
    "types": [],
    "noEmit": true
  },
  "include": ["src"]
}
```

```bash terminal
tsc -p .
node src/api/client.ts
```

```text
（tsc 沒有任何輸出，結束碼 0）
file:///<root>/src/api/client.ts:2
import { Order, subtotalOf } from '../domain/order.ts';
         ^^^^^
SyntaxError: The requested module '../domain/order.ts' does not provide an export named 'Order'
```

**解析**

- `tsc` 認為這份程式沒有問題：`Order` 確實是 `order.ts` 的匯出，只是它是型別。
- Node 的「只刪型別」模式只會刪掉型別語法（`: Order`、`interface`），不會判斷某個 `import` 名稱是不是型別。`import { Order, subtotalOf }` 原封不動留了下來，ESM 載入器去 `order.ts` 找名為 `Order` 的執行期匯出，找不到，就丟 `SyntaxError`。
- 兩份輸出的差別，就是第一篇講過的那個差別：`tsc` 在檢查，Node 只是在剝型別。要讓兩邊的看法一致，需要一個旗標，讓 `tsc` 也用「只刪型別」的標準來要求你的 `import`。
- `allowImportingTsExtensions` 讓你在 `import` 路徑裡直接寫 `.ts`，Node 需要這個完整檔名才找得到檔案。這個旗標只能搭配 `noEmit`、`emitDeclarationOnly` 或 `rewriteRelativeImportExtensions` 之一，否則報 `TS5096`（我在第三章的專案引用實驗裡實際碰到）。

## type-only import：讓 tsc 用 Node 的標準檢查你

在 `tsconfig.json` 加一行 `"verbatimModuleSyntax": true`，同一份程式立刻得到明確的錯誤：

```text
src/api/client.ts(2,10): error TS1484: 'Order' is a type and must be imported using a type-only import when 'verbatimModuleSyntax' is enabled.
```

修法有兩種寫法，效果相同，都會被完整刪掉：

```ts src/api/client.ts
// 寫法一：整行 import 都是型別
import type { Order } from '../domain/order.ts';

// 寫法二：同一行混用，只有標了 type 的被刪
import { type Order, subtotalOf } from '../domain/order.ts';
```

改成寫法二之後，`tsc` 零錯誤，`node src/api/client.ts` 印出 `小計 2990`。

**解析**

- `verbatimModuleSyntax` 的意思是「你寫什麼，輸出就是什麼」：沒有 `type` 標記的 `import`，一定會留在輸出裡。所以編譯器要求你自己標清楚哪些是型別。
- 我另外只開 `isolatedModules`（不開 `verbatimModuleSyntax`）試過同一份 `client.ts`：零錯誤。`isolatedModules` 管的是「單一檔案能不能獨立轉譯」，不會逼你把型別 import 標出來，所以擋不住上面那個 Node 失敗。
- 開了 `verbatimModuleSyntax` 之後，用 `tsc --showConfig` 展開設定，會看到 `isolatedModules: true` 被一起帶出來，它是蘊含關係，不用另外寫。

**怎麼選：三種寫法**

- 新專案：開 `verbatimModuleSyntax`，型別一律用 `import type` 或行內 `type`。7.0.2 的 `tsc --init` 範本也預設開了它（第四章會貼出範本內容）。
- 只用打包器、完全不用 Node 直接跑 `.ts` 的舊專案：可以先不開，打包器多半自己會處理；但開了之後你的程式在 Node 直跑、轉譯器之間的行為才一致。
- 整行都是型別時用 `import type { ... }`；混用時用行內 `type`，不用拆成兩行 import。

## barrel 檔案：型別要用 export type 轉出去

`domain/` 想只露出一個入口，常見寫法是 barrel（桶檔，整理並轉出多個模組匯出的 `index.ts`）。最直覺的寫法如下：

```ts src/domain/index.ts
export { Order, OrderItem, subtotalOf } from './order.ts';
```

這份 barrel 在預設設定下 `tsc` 零錯誤。換成 `isolatedModules` 或 `verbatimModuleSyntax` 時：

```text
src/domain/index.ts(1,10): error TS1205: Re-exporting a type when 'verbatimModuleSyntax' is enabled requires using 'export type'.
src/domain/index.ts(1,17): error TS1205: Re-exporting a type when 'verbatimModuleSyntax' is enabled requires using 'export type'.
```

（用 `isolatedModules` 時訊息開頭是 `... when 'isolatedModules' is enabled ...`，位置相同。）

原因與上一節相同：轉譯器看單一檔案時，不知道 `Order` 是型別還是值，無法決定要不要保留這個轉出。修正方式是把型別明確標出來：

```ts src/domain/index.ts
// src/domain/index.ts —— barrel：型別一律 export type
export type { Order, OrderItem, OrderStatus } from './order.ts';
export { subtotalOf } from './order.ts';
```

**解析**

- 把 `src/api/client.ts` 改成 `import { type Order, subtotalOf } from '../domain/index.ts'`，在完整的最終設定（`verbatimModuleSyntax`、`strict`、`noUncheckedIndexedAccess`、`noEmit`）下 `tsc` 零錯誤，`node src/api/client.ts` 照樣印出 `小計 2990`。
- 規則：每一層只有一個 `index.ts` 對外，別層的程式一律從 `../domain/index.ts` 引入，不要伸手到 `domain/order.ts` 這種內部檔案。這樣你想重構 `domain/` 內部時，只要維持 `index.ts` 的匯出不變。
- barrel 讓依賴變「更粗」：只想用一個型別，卻等於依賴了整個 `domain/`。對型別來說沒有執行期成本；對執行期程式（值）來說，打包器是否能把沒用到的值丟掉，要看各打包器的設定，這部分我沒有在本篇驗證。

## 循環依賴：tsc 不報，Node 會炸

箭頭一旦反向，最先出事的不是型別，而是執行期。想像下面的情境：有人把「運費表」放在 `api/`（因為它是從後台載入的），`domain/` 的運費計算為了讀這個表，去 import 了 `api/`；而 `api/` 為了預先算一個示範運費，又 import 了 `domain/` 的 `calcShipping`。

```ts src/domain/pricing.ts
// src/domain/pricing.ts —— 領域層：運費計算
import { shippingTable } from '../api/shipping-rates.ts';

export const calcShipping = (subtotal: number): number =>
  subtotal >= shippingTable.freeFrom ? 0 : 80;
```

```ts src/api/shipping-rates.ts
// src/api/shipping-rates.ts —— API 層：載入運費表，並預先算一個示範值
import { calcShipping } from '../domain/pricing.ts';

export const shippingTable = {
  freeFrom: 3000,
  sampleFee: calcShipping(2000),
};
```

```ts src/main-a.ts
import { calcShipping } from './domain/pricing.ts';
console.log('A', calcShipping(2000));
```

```ts src/main-b.ts
import { shippingTable } from './api/shipping-rates.ts';
console.log('B', shippingTable.sampleFee);
```

```bash terminal
tsc -p .
node src/main-a.ts
node src/main-b.ts
```

```text
（tsc 7.0.2 與 5.9.3 都沒有任何輸出）
ReferenceError: Cannot access 'calcShipping' before initialization
    at file:///<root>/src/api/shipping-rates.ts:6:14
ReferenceError: Cannot access 'shippingTable' before initialization
    at calcShipping (file:///<root>/src/domain/pricing.ts:5:15)
    at file:///<root>/src/api/shipping-rates.ts:6:14
```

**解析**

- 兩個入口都炸，只是炸的位置不同。ESM 會先照 `import` 順序載入、再執行模組本體；遇到循環時，被「卡在半路」的那個模組，它的 `const` 匯出還沒初始化。有人在載入階段就去用它（這裡是 `sampleFee: calcShipping(2000)`），就會踩到暫時性死區（temporal dead zone），丟出 `Cannot access ... before initialization`。
- `tsc` 完全不管循環依賴，這是它的設計，不是漏洞。型別層面，兩個檔案彼此引用是合法的。
- 這類錯誤的麻煩是「只有載入順序特定時才爆」：這個例子兩個入口都爆，但只要 `shippingTable` 的內容不在載入階段被用到，兩個入口都會安靜地跑過去，直到某次有人加了一行頂層呼叫。
- 這個結果是 Node 的 ESM 載入行為，我沒有驗證打包器（Vite、webpack 等）在同樣的循環下是否表現一致；不要假設一致。

修法不是「調 import 順序」，而是讓箭頭回到單一方向：運費規則本身屬於領域，放回 `domain/`；`api/` 只負責把外部設定「餵進」領域層。

```ts src/domain/shipping-table.ts
// src/domain/shipping-table.ts —— 運費規則屬於領域，放回 domain
export const shippingTable = { freeFrom: 3000 };
```

```ts src/domain/pricing.ts
// src/domain/pricing.ts
import { shippingTable } from './shipping-table.ts';

export const calcShipping = (subtotal: number): number =>
  subtotal >= shippingTable.freeFrom ? 0 : 80;
```

```ts src/api/shipping-rates.ts
// src/api/shipping-rates.ts —— API 層依賴領域層：箭頭只往一個方向
import { calcShipping } from '../domain/pricing.ts';
import { shippingTable } from '../domain/shipping-table.ts';

export { shippingTable };
export const sampleFee = calcShipping(2000);
```

修完之後，`tsc` 零錯誤，`node src/main-a.ts` 印出 `A 80`，`node src/main-b.ts`（改成 import `sampleFee`）印出 `B 80`。

**易混點：只有型別的循環是無害的**

領域層偶爾真的需要「說出」一個 API 層才有的形狀，例如 `refresh(api, id)` 要接受一個有 `load` 方法的物件。這時用型別 import，循環在執行期不存在：

```ts src/domain/order.ts
// src/domain/order.ts
import type { OrderApi } from '../api/client.ts';

export interface Order {
  readonly id: string;
  total: number;
}

// 領域層只「說」自己需要什麼形狀的 API，不去 import 它的實作
export const refresh = async (api: OrderApi, id: string): Promise<Order> => api.load(id);
```

```ts src/api/client.ts
// src/api/client.ts
import type { Order } from '../domain/order.ts';
import { refresh } from '../domain/order.ts';

export interface OrderApi {
  load(id: string): Promise<Order>;
}

export const api: OrderApi = { load: async (id) => ({ id, total: 2990 }) };
console.log(await refresh(api, 'A1001'));
```

`tsc` 零錯誤（加開 `verbatimModuleSyntax` 也是），`node src/api/client.ts` 印出 `{ id: 'A1001', total: 2990 }`。因為 `import type` 整行被刪掉，執行期只剩 `api → domain` 一個方向。

更好的做法是連型別方向也理順：把 `OrderApi` 這個介面移到 `domain/`，由 `api/` 去實作它，這樣連型別層面都沒有反向依賴。上面是「真的一時改不動時」的退路。

**怎麼抓出循環與反向 import**

- `tsc`：抓不到。
- madge（8.0.0，檢查循環依賴的命令列工具）：我在上面兩組檔案上用 `npx madge --circular --extensions ts src` 跑過。第一組抓到 `api/shipping-rates.ts > domain/pricing.ts`；第二組（只有型別循環）預設也被當成循環回報，要在目錄放一個 `.madgerc` 內容為 `{ "detectiveOptions": { "ts": { "skipTypeImports": true } } }`，才會判定為「沒有循環」。另外它自己宣告的 peer 是 `typescript ^5.4.4`，我在已經裝了 TypeScript 7.0.2 的專案裡 `npm i madge` 會被 npm 擋下（ERESOLVE），所以我是用 `npx` 在獨立環境跑的。
- ESLint 內建的 `no-restricted-imports`：直接禁止「`domain/` 底下的檔案 import `api/` 或 `ui/`」。我用 typescript-eslint 8.74.0、ESLint 10.16.0 在同樣的檔案上試過，兩個反向 import 都被報出。這個組合怎麼和 TypeScript 7 並存，見第四章。
- 第三章的專案引用：直接讓反向 import 變成編譯錯誤，是最硬的一道牆。

```js eslint.config.js
// eslint.config.js —— 只擋 domain 反向依賴
import tseslint from 'typescript-eslint';

export default tseslint.config({
  files: ['src/domain/**/*.ts'],
  extends: [tseslint.configs.base],
  rules: {
    'no-restricted-imports': ['error', {
      patterns: [{ group: ['**/api/*', '**/ui/*'], message: 'domain 不可以依賴 api 或 ui' }],
    }],
  },
});
```

```text
src/domain/pricing.ts
  1:1  error  '../api/shipping-rates.ts' import is restricted from being used by a pattern. domain 不可以依賴 api 或 ui  no-restricted-imports
  2:1  error  '../api/types.ts' import is restricted from being used by a pattern. domain 不可以依賴 api 或 ui           no-restricted-imports
```

注意第二行是 `import type`：這個規則預設連型別 import 一起擋。要放行型別，用該規則的 `allowTypeImports` 選項（我沒有試這個選項，不下結論）。

**怎麼選：模組切法**

- 一個專案先用「資料夾 + 單向箭頭 + 每層一個 `index.ts`」就夠，不需要一開始就拆套件。
- 發現同一份領域程式要被兩個以上的獨立應用（後台、客戶端）共用時，才考慮拆成獨立專案或套件（第三章）。
- 型別 import 一律標 `type`，barrel 一律 `export type`，這兩件事在 `verbatimModuleSyntax` 之下會被工具強制。

回到 OrderDesk：現在 `domain/`、`api/`、`ui/` 的箭頭都只往下，型別 import 標清楚，Node 直接跑 `.ts` 與 `tsc` 的看法一致，循環依賴有了三道偵測（lint、madge、專案引用）。下一章處理的是另一個方向的問題：外面來的程式碼沒有型別。

# 宣告檔與第三方

第三方套件沒有型別時 `tsc` 會說什麼、`@types` 與自己寫的 `.d.ts` 各在什麼時候用，以及宣告檔怎麼寫才不會污染全域、不會悄悄失效。

## 沒有型別時，tsc 說了什麼

OrderDesk 用了一個老套件 `legacy-sku-parser` 來解析 SKU 編號（像 `KB-87`）。它只有 JavaScript，沒附型別。下面是專案裡使用它的檔案；`node_modules` 裡那個套件的 `package.json` 只有 `main`，沒有 `types`。

```ts src/sku.ts
// src/sku.ts —— 用一個沒附型別的舊套件解析 SKU
import { parse } from 'legacy-sku-parser';

const sku = parse('KB-87');
console.log(sku.family.toUpperCase(), sku.seqq);
```

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "types": [],
    "noEmit": true
  },
  "include": ["src"]
}
```

```bash terminal
tsc -p .
```

```text
src/sku.ts(2,23): error TS7016: Could not find a declaration file for module 'legacy-sku-parser'. '<root>/node_modules/legacy-sku-parser/index.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/legacy-sku-parser` if it exists or add a new declaration (.d.ts) file containing `declare module 'legacy-sku-parser';`
```

**解析**

- `TS7016` 是 `noImplicitAny` 的一環。7.0 預設 `strict`，所以預設就會看到它。我拿 5.9.3 對照：5.9.3 在沒開 `strict` 時零錯誤，加 `--strict` 後是一模一樣的 `TS7016`。
- 反過來，在 7.0.2 把 `strict` 關掉（`--strict false`），這份檔案也零錯誤，包括 `sku.seqq` 這個打錯的欄位：整個套件被當成 `any`，後面的所有使用都不受檢查。靜默的 `any` 是最貴的一種「沒型別」。
- 訊息本身已經把解法列出來：先找 `@types`，找不到就自己寫一個 `.d.ts`。

## 補型別的四個層級

由輕到重，每一級都用實驗確認過行為。

**第一級：裝 @types 套件**。社群維護的 DefinitelyTyped 型別。實驗用 `ms`（把 `'2h'` 轉成毫秒數的小套件，本身沒附型別）加上 `@types/ms`：

```ts src/a.ts
import ms from 'ms';
import { readFileSync } from 'node:fs';

const timeout: number = ms('2h');
const nope: string = ms('2h');
console.log(process.env.HOME, timeout, readFileSync, nope);
```

```text
src/a.ts(2,30): error TS2591: Cannot find name 'node:fs'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
src/a.ts(5,7): error TS2322: Type 'number' is not assignable to type 'string'.
src/a.ts(6,13): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
```

這個實驗的 `tsconfig.json` 寫了 `"types": []`，專案裡 `@types/ms` 與 `@types/node` 都裝了。

- `import ms from 'ms'` 沒有任何錯誤，而且第 5 行的型別錯誤（`number` 不能給 `string`）出現了：`@types/ms` 被找到了。
- `node:fs` 與 `process` 找不到：`@types/node` 沒被載入。
- 差別在於：`types` 只決定「哪些 `@types` 套件的全域宣告要自動載入」。`import 'ms'` 這種模組 import，解析時會自己去 `@types/ms` 找，與 `types` 無關。`process`、`Buffer` 這類沒有 import 的全域，才需要在 `types` 明寫。
- 7.0 的 `types` 預設是 `[]`；公告說要回到舊行為可以設成 `["*"]`。我試過，把 `types` 改成 `["*"]` 之後，`@types/node` 的全域立刻可用，只剩第 5 行的型別錯誤。要用哪個全域請明寫（例如 `"types": ["node"]`），比 `["*"]` 好，因為你的程式碼是否依賴 Node 全域，應該是看得見的決定。

**第二級：套件有型別，但 exports 擋住了**。現代套件的 `package.json` 用 `exports` 決定「別人能 import 到哪裡」。三個我自己做的假套件，各自的 `package.json` 差一點點：

```json node_modules/pkg-a/package.json
{
  "name": "pkg-a", "version": "1.0.0", "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/types/index.d.ts",
  "exports": { ".": "./dist/index.js" }
}
```

```json node_modules/pkg-b/package.json
{
  "name": "pkg-b", "version": "1.0.0", "type": "module",
  "exports": { ".": { "types": "./dist/types/index.d.ts", "default": "./dist/index.js" } }
}
```

```json node_modules/pkg-c/package.json
{
  "name": "pkg-c", "version": "1.0.0", "type": "module",
  "exports": { ".": "./dist/index.js" }
}
```

`pkg-c` 的 `dist/index.d.ts` 就放在 `dist/index.js` 旁邊。用 `moduleResolution: bundler` 檢查 `import { a } from 'pkg-a'`、`'pkg-b'`、`'pkg-c'`：

```text
src/p.ts(1,19): error TS7016: Could not find a declaration file for module 'pkg-a'. '<root>/node_modules/pkg-a/dist/index.js' implicitly has an 'any' type.
  There are types at '<root>/node_modules/pkg-a/dist/types/index.d.ts', but this result could not be resolved when respecting package.json "exports". The 'pkg-a' library may need to update its package.json or typings.
```

**解析**

- `pkg-a` 有型別檔、也有頂層的 `types` 欄位，但 `exports` 只列了 JS，解析器遵守 `exports`，就找不到型別。訊息很清楚：「有型別，但在尊重 exports 的前提下解析不到」。這個情況的正解是請套件作者補 `types` 條件，你自己的暫解是第三級或第四級。
- `pkg-b` 把 `types` 條件寫在 `exports` 裡，通過。`pkg-c` 靠「`.d.ts` 就在 `.js` 旁邊」也通過。
- 弄不清楚某個 import 最後解析到哪一個檔案時，用 `tsc --explainFiles`：它會列出每個檔案是「被誰、用哪個名稱」引入的。我用它確認了 `pkg-b` 與 `pkg-c` 實際吃到的檔案。

**第三級：declare module 簡寫**。一行放行，整個模組變 `any`：

```ts src/types/legacy.d.ts
declare module 'legacy-sku-parser';
```

`TS7016` 消失了，但 `sku.seqq` 的打字錯誤也沒有被抓到：整個模組是 `any`，這只是「把錯誤訊息關掉」，不是型別。它只適合「今天沒時間，明天補」，要寫上期限。

**第四級：自己寫 minimal 宣告檔**。只描述你真正用到的一小塊。

```ts src/types/legacy.d.ts
// src/types/legacy.d.ts —— 只描述你真的用到的那一小塊
declare module 'legacy-sku-parser' {
  export interface ParsedSku {
    family: string;
    seq: number;
  }
  export function parse(sku: string): ParsedSku;
}
```

```text
src/sku.ts(5,43): error TS2551: Property 'seqq' does not exist on type 'ParsedSku'. Did you mean 'seq'?
```

錯字立刻被抓到，而且 `parse` 的回傳有了型別。

**怎麼選：補型別的順序**

- 先找 `@types/套件名`。有的話用它，並用 `types` 明寫你要的全域。
- 套件自己有型別卻解析不到：先看訊息是不是 `exports` 造成；是的話，上游修；等不及就用第四級。
- 用第四級，只寫你用到的函式與欄位。以後多用到一個，再補一個。寫太完整的 `.d.ts` 很容易與套件的真實行為不一致，而且沒有人替你維護。
- 第三級只當暫時手段。

## 寫 minimal .d.ts 的位置與陷阱

`.d.ts` 要能被 `tsc` 看見，條件只有一個：它在專案的檔案集合裡。上面的實驗把它放在 `src/types/`，被 `"include": ["src"]` 涵蓋。不確定時，用 `tsc --listFilesOnly` 看檔案清單。

一個很容易踩到的陷阱：宣告檔的頂端只要出現 `import` 或 `export`，整份檔案就從「全域腳本」變成「模組」，裡面的 `declare module 'x'` 會從「宣告一個新模組」變成「擴充一個既有模組」。下面這份為了引用 `Order` 型別，在頂端加了一行 `import type`：

```ts src/types/legacy.d.ts
import type { Order } from '../order.ts';

declare module 'legacy-sku-parser' {
  export function parse(sku: string): { family: string; seq: number; order?: Order };
}
```

```text
src/sku.ts(2,23): error TS7016: Could not find a declaration file for module 'legacy-sku-parser'. '<root>/node_modules/legacy-sku-parser/index.js' implicitly has an 'any' type.
  Try `npm i --save-dev @types/legacy-sku-parser` if it exists or add a new declaration (.d.ts) file containing `declare module 'legacy-sku-parser';`
src/types/legacy.d.ts(3,16): error TS2665: Invalid module name in augmentation. Module 'legacy-sku-parser' resolves to an untyped module at '<root>/node_modules/legacy-sku-parser/index.js', which cannot be augmented.
```

**解析**

- 原本的 `TS7016` 還在，宣告檔自己又多一個錯：「擴充（augmentation）」只能用在有型別的模組上。
- 修法：不要在頂層 `import`，改在宣告內用行內的 `import('../order.ts').Order`：

```ts src/types/legacy.d.ts
declare module 'legacy-sku-parser' {
  export function parse(sku: string): { family: string; seq: number; order?: import('../order.ts').Order };
}
```

這樣宣告檔仍然是「全域腳本」，`declare module` 才是宣告而非擴充。這份修正後的檔案，`tsc` 只剩 `sku.seqq` 的錯字錯誤，型別是 `{ family: string; seq: number; order?: Order | undefined; }`。

- 反過來說，想擴充一個「已經有型別」的套件（例如替某個函式庫的介面加欄位），才是寫成模組檔案、用 `declare module 'x'` 做 augmentation 的時候。兩種用途用的是同一個關鍵字，行為卻依檔案是不是模組而不同。

## 全域污染：腳本式的 .d.ts

專案常有「建置時注入的全域」，例如 `__BUILD_ID__`，或要在 `window` 上掛 `orderDesk` 物件。最直覺的寫法是一份腳本式的宣告檔（沒有 `import` / `export`）：

```ts src/types/globals.d.ts
// src/types/globals.d.ts —— 沒有 import / export：這是全域腳本，裡面的一切都進全域
declare const __BUILD_ID__: string;

interface Order {
  id: string;
  total: number;
}

interface Window {
  orderDesk: { version: string };
}
```

```ts src/price.ts
// src/price.ts —— 忘了 import Order，卻沒有任何錯誤
export function show(order: Order): string {
  return `${order.id}: ${order.total}`;
}
console.log(window.orderDesk.version, __BUILD_ID__);
```

專案裡還有另一個 `src/order.ts`，匯出的才是領域的 `Order`（有 `items`、沒有 `total`）。`tsc` 檢查：零錯誤。

**解析**

- `price.ts` 沒有 `import` 任何 `Order`，卻通過了檢查：全域腳本裡的 `interface Order` 對所有檔案可見。更糟的是它的形狀（有 `total`）與領域的 `Order`（有 `items`）完全不同，`show` 是對著一個不存在於領域的形狀在寫程式。
- 我另外加一份 `src/types/other.d.ts`，寫 `declare const __BUILD_ID__: number;`，兩份宣告撞名：

```text
src/types/globals.d.ts(2,15): error TS2451: Cannot redeclare block-scoped variable '__BUILD_ID__'.
src/types/other.d.ts(1,15): error TS2451: Cannot redeclare block-scoped variable '__BUILD_ID__'.
```

- 然後我把 `skipLibCheck` 打開（foundations 篇的最小設定就有這個旗標）重跑：零錯誤。`skipLibCheck` 會跳過所有 `.d.ts` 的檢查，包含你自己寫的。你的宣告檔寫壞了，它不會告訴你。
- `moduleDetection: "force"` 只會把「非宣告檔」強制當模組；`.d.ts` 檔不受影響，沒有 `import` / `export` 的 `.d.ts` 仍然是全域腳本（上面的實驗就是在 `force` 下發生的）。

修法：把宣告檔變成模組，要進全域的東西明寫 `declare global`。

```ts src/types/globals.d.ts
// src/types/globals.d.ts —— 有 export：這是模組；要進全域必須明寫 declare global
export {};

declare global {
  const __BUILD_ID__: string;

  interface Window {
    orderDesk: { version: string };
  }
}
```

重跑後，`price.ts` 的第 2 行被正確擋下：

```text
src/price.ts(2,29): error TS2304: Cannot find name 'Order'.
```

補上 `import type { Order } from './order.ts'`（並改成用 `order.items.length`）後零錯誤。

**怎麼選：宣告檔的寫法**

- 只想補第三方模組：寫成 `declare module 'x' { ... }`，不要有頂層 `import` / `export`。
- 要進全域（建置注入的常數、`window` 擴充）：寫成模組檔（`export {}`），全域部分放進 `declare global`。
- 不要用全域去放自己的領域型別（`Order`）。領域型別必須靠 `import` 取得，這是「有人用了一個我沒給他的型別」會被發現的唯一機制。
- `skipLibCheck` 要不要開：整個專案開著是常見約定；但你的宣告檔因此不會被檢查，所以宣告檔盡量小、少、單純。想檢查它們時，可以另開一份只含 `src/types` 的設定、把 `skipLibCheck` 關掉跑一次。這個做法我只在上面的小實驗驗證過（關掉之後確實會報 `TS2451`），沒有在大型專案試過。

## 資源檔 import 與副作用 import

打包器常支援 `import logo from './logo.svg'` 與 `import './theme.css'`。`tsc` 不認得這些副檔名，要自己宣告：

```ts src/types/assets.d.ts
declare module '*.svg' {
  const url: string;
  export default url;
}
```

```ts src/logo.ts
import logo from './logo.svg';
import './theme.css';

const n: number = logo;
console.log(n);
```

```text
src/logo.ts(2,8): error TS2882: Cannot find module or type declarations for side-effect import of './theme.css'.
src/logo.ts(4,7): error TS2322: Type 'string' is not assignable to type 'number'.
```

**解析**

- `*.svg` 宣告了，`logo` 的型別是 `string`（第 4 行的錯誤是我故意寫的）。
- `import './theme.css'` 這種只為副作用而存在的 import，7.0 預設會檢查檔案是否解析得到（`noUncheckedSideEffectImports` 預設為 `true`）。我用 5.9.3 跑同一組檔案：沒有 `TS2882`。這是從舊專案升級到 7.0 時最容易遇到的新錯誤之一。
- 解法有兩種：補一行 `declare module '*.css';`（簡寫，不需要匯出任何東西），錯誤就消失了（我試過，只剩第 4 行故意寫的型別錯誤）；或是把 `noUncheckedSideEffectImports` 關掉，代價是副作用 import 打錯路徑也不會報錯。

回到 OrderDesk：現在第三方沒型別的時候，你知道有四個層級、按順序挑；宣告檔分清楚「全域腳本」與「模組」；領域型別一定要靠 `import` 取得；`.css`、`.svg` 這類資源也有宣告。下一章處理另一種「找不到」：不是模組找不到型別，而是專案怎麼知道要編譯哪些檔案、輸出放哪裡、各層怎麼彼此隔離。

# 路徑、根目錄與專案引用

`rootDir`、`outDir`、`paths` 在 TypeScript 7.0 之後各自管什麼、路徑別名為什麼騙得過 `tsc` 騙不過 Node，以及專案引用（project references）什麼時候值得為 OrderDesk 打開。

## rootDir 與 outDir：7.0 的新預設

只想用 `tsc` 輸出檔案時（例如給 Node 跑的伺服器），專案長這樣：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "types": [],
    "outDir": "dist"
  },
  "include": ["src"]
}
```

```text layout.txt
src/main.ts
src/domain/order.ts
```

同一份設定，分別用 5.9.3 與 7.0.2 跑 `tsc -p .`，看輸出的檔案：

```text
5.9.3：
  dist/domain/order.js
  dist/main.js

7.0.2：
  tsconfig.json(4,46): error TS5011: The common source directory of 'tsconfig.json' is './src'. The 'rootDir' setting must be explicitly set to this or another path to adjust your output's file layout.
    Visit https://aka.ms/ts6 for migration information.
  dist/src/domain/order.js
  dist/src/main.js
```

**解析**

- 以前 `tsc` 會從輸入檔推算「共同的根目錄」，所以 `src/` 被自動吃掉，輸出直接是 `dist/main.js`。7.0 把 `rootDir` 的預設改成設定檔所在的目錄（公告：`rootDir` now defaults to `./`），輸出變成 `dist/src/main.js`，並且給一個錯誤，要求你明寫。
- 這個錯誤沒有阻止輸出（`dist/src/...` 仍然產生了）。如果你的 CI 只看「有沒有檔案產生」，會悄悄部署到錯的路徑。
- 修法是明寫 `"rootDir": "src"`，輸出就回到 `dist/main.js`，我試過。公告給的建議也是同一個。
- 如果專案是 `noEmit`（只做型別檢查，輸出交給打包器），這件事與你無關；但只要有人在某處用了 `tsc` 輸出，就要明寫。

## paths 與 baseUrl：騙得過 tsc，騙不過 Node

很多專案用 `@domain/order` 取代 `../../domain/order`。傳統寫法是 `baseUrl` 加 `paths`：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext", "module": "esnext", "moduleResolution": "bundler",
    "moduleDetection": "force", "types": [], "noEmit": true,
    "allowImportingTsExtensions": true,
    "baseUrl": ".", "paths": { "@domain/*": ["src/domain/*"] }
  },
  "include": ["src"]
}
```

```text
7.0.2：
tsconfig.json(6,5): error TS5102: Option 'baseUrl' has been removed. Please remove it from your configuration.
  Use '"paths": {"*": ["./*"]}' instead.
tsconfig.json(6,46): error TS5090: Non-relative paths are not allowed. Did you forget a leading './'?

5.9.3：零錯誤
```

**解析**

- 7.0 移除了 `baseUrl`。`paths` 的目標改成相對於 `tsconfig.json` 所在的位置，所以要寫成 `["./src/domain/*"]`（有前導 `./`）。
- 改好之後 `tsc` 零錯誤。但是 `import { n } from '@domain/order.ts'` 的檔案，用 Node 直接跑：

```text
Error [ERR_MODULE_NOT_FOUND]: Cannot find package '@domain/order.ts' imported from <root>/src/api/client.ts
  code: 'ERR_MODULE_NOT_FOUND'
```

- `paths` 只存在於 `tsc` 的世界。它告訴型別檢查器「這個名字去哪找」，卻不會改寫 `import` 字串。真正執行時，要有人負責把 `@domain/...` 翻成路徑：打包器通常設定另一份別名；Node 則什麼都不會做。
- 這是 `paths` 最常見的坑：型別檢查全綠，執行期才爆；或者打包器與 `tsc` 各設一份別名，兩份漸漸不同步。

Node 與 TypeScript 都認得的做法是 `package.json` 的 `imports` 欄位，名稱以 `#` 開頭：

```json package.json
{
  "name": "orderdesk",
  "private": true,
  "type": "module",
  "imports": { "#domain/*": "./src/domain/*" }
}
```

```ts src/api/client.ts
import { n } from '#domain/order.ts';
console.log(n);
```

這次 `tsconfig.json` 不需要任何 `paths`。`tsc -p .` 零錯誤；`node src/api/client.ts` 印出 `1`。把檔名故意打錯成 `#domain/orderr.ts`，`tsc` 回：

```text
src/api/client.ts(1,19): error TS2307: Cannot find module '#domain/orderr.ts' or its corresponding type declarations.
```

**怎麼選：別名**

- 能不用就不用：三層以內用相對路徑加 `index.ts` 就夠了。
- 要用：優先 `package.json` 的 `imports`（`#` 開頭）。`tsc`、Node 與多數打包器吃同一份設定，沒有「兩份設定」的問題。我只驗證了 `tsc` 與 Node，沒有驗證各個打包器。
- 繼續用 `paths`：只在打包器完全接管、並且有第二份別名設定與它同步時；請把那份設定視為你的責任。
- 現在的 7.0：`baseUrl` 沒了；`paths` 要寫相對路徑。

## 看 tsc 到底吃了哪些檔

專案大了之後，「為什麼這個檔案被編譯」或「為什麼那個檔案沒被檢查」常常需要看證據。三個命令都不會真的輸出檔案：

```bash terminal
tsc -p . --showConfig
tsc -p . --listFilesOnly
tsc -p . --explainFiles
```

- `--showConfig`：把「展開後」的設定印出來，包含 `extends`、預設值與蘊含的旗標。第一章我就是用它看到 `verbatimModuleSyntax` 帶出 `isolatedModules`。
- `--listFilesOnly`：檔案清單。看到一堆 `lib.*.d.ts` 是正常的。我在一個沒設 `lib` 的專案裡看到了 `lib.dom.d.ts`：預設的 `lib` 會包含 DOM，所以即使寫的是 Node 伺服器程式，`document` 也不會報錯。下一節會用到這個事實。
- `--explainFiles`：每個檔案「為什麼在裡面」（被 `include` 比對到、被誰 import）。

另一個 7.0 的行為變更：專案裡有 `tsconfig.json` 時，`tsc src/a.ts` 這種「把檔名放在命令列」的用法會被擋下：

```text
error TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline. Use '--ignoreConfig' to skip this error.
```

要忽略設定檔就明確加 `--ignoreConfig`，並自己把需要的旗標都帶上。檢查舊 CI 腳本裡有沒有 `tsc some-file.ts`，這是升級 7.0 時會斷的地方。

## 一個專案放三層，擋不住什麼

假設 OrderDesk 把三層放在同一個 `tsconfig.json`：`types: ["node"]`（伺服器要用）、預設的 `lib`（含 DOM）。下面兩件事都應該是錯的：伺服器端的 `api/src/server.ts` 最後一行碰了 `document`，畫面端的 `ui/src/page.ts` 最後一行碰了 `process`。兩個檔案各藏一個違規：

```ts api/src/server.ts
import { readFileSync } from 'node:fs';
import { format, type Order } from '../../domain/src/order.ts';
const order: Order = JSON.parse(readFileSync('order.json', 'utf8'));
console.log(process.env.PORT, format(order));
document.title = 'x';
```

```ts ui/src/page.ts
import { format, type Order } from '../../domain/src/order.ts';
export const render = (order: Order): void => {
  document.title = format(order);
};
console.log(process.env.PORT);
```

單一專案設定如下，`tsc -p tsconfig.single.json`：

```json tsconfig.single.json
{
  "compilerOptions": {
    "target": "esnext", "module": "esnext", "moduleResolution": "bundler",
    "moduleDetection": "force", "allowImportingTsExtensions": true,
    "types": ["node"], "noEmit": true
  },
  "include": ["domain/src", "api/src", "ui/src"]
}
```

結果：零錯誤。伺服器的 `document` 與畫面的 `process` 都被放行了，因為「一個專案」只有「一套全域」。這不是 `tsc` 的失誤，而是單一專案無法表達「這幾個檔案的執行環境不一樣」。

## 專案引用：把三層拆成三個專案

專案引用（project references）讓每一層有自己的 `tsconfig.json`、自己的 `lib` 與 `types`，並明寫它依賴誰。先看共同的基底：

```json tsconfig.base.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "allowImportingTsExtensions": true,
    "composite": true,
    "emitDeclarationOnly": true,
    "types": []
  }
}
```

三個子專案：

```json domain/tsconfig.json
{
  "extends": "../tsconfig.base.json",
  "compilerOptions": { "lib": ["esnext"], "rootDir": "src", "outDir": "dist" },
  "include": ["src"]
}
```

```json api/tsconfig.json
{
  "extends": "../tsconfig.base.json",
  "compilerOptions": { "lib": ["esnext"], "types": ["node"], "rootDir": "src", "outDir": "dist" },
  "include": ["src"],
  "references": [{ "path": "../domain" }]
}
```

```json ui/tsconfig.json
{
  "extends": "../tsconfig.base.json",
  "compilerOptions": { "lib": ["esnext", "dom"], "rootDir": "src", "outDir": "dist" },
  "include": ["src"],
  "references": [{ "path": "../domain" }]
}
```

最上層放一份只有 `references` 的總設定，`files` 設空陣列，讓它自己不編譯任何檔案：

```json tsconfig.json
{
  "files": [],
  "references": [{ "path": "./domain" }, { "path": "./api" }, { "path": "./ui" }]
}
```

```bash terminal
tsc -b
```

先把上面兩個檔案各自最後那行違規拿掉，變成乾淨版本，`tsc -b` 零錯誤，三個專案各產生 `dist/*.d.ts` 與 `tsconfig.tsbuildinfo`。

{% mermaid graph TB %}
ROOT["tsconfig.json<br/>files: []，只有 references"] --> D["domain<br/>lib: esnext<br/>types: []"]
ROOT --> A["api<br/>lib: esnext<br/>types: node"]
ROOT --> U["ui<br/>lib: esnext + dom<br/>types: []"]
A -->|references| D
U -->|references| D

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132

class ROOT base
class D,A,U hit
{% endmermaid %}

現在用四種違規逐一測試，每次只加一個，每次都跑 `tsc -b`。

違規一：在 `api/src/server.ts` 最後加一行 `document.title = 'x';`

```text
api/src/server.ts(5,1): error TS2584: Cannot find name 'document'. Do you need to change your target library? Try changing the 'lib' compiler option to include 'dom'.
```

違規二：在 `ui/src/page.ts` 最後加一行 `console.log(process.env.PORT);`

```text
ui/src/page.ts(5,13): error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
```

違規三：新增 `domain/src/leak.ts`，裡面 `import { render } from '../../ui/src/page.ts'`（反向依賴）

```text
domain/src/leak.ts(1,24): error TS6059: File '<root>/ui/src/page.ts' is not under 'rootDir' '<root>/domain/src'. 'rootDir' is expected to contain all source files.
domain/src/leak.ts(1,24): error TS6307: File '<root>/ui/src/page.ts' is not listed within the file list of project '<root>/domain/tsconfig.json'. Projects must list all files or use an 'include' pattern.
ui/src/page.ts(3,3): error TS2584: Cannot find name 'document'. Do you need to change your target library? Try changing the 'lib' compiler option to include 'dom'.
```

違規四：新增 `ui/src/bad.ts`，`import '../../api/src/server.ts'`，而 `ui` 並沒有 `references` 到 `api`。同樣得到 `TS6059` 與 `TS6307`，另外因為 `api/src/server.ts` 被拉進 `ui` 的檔案集合，用 `node:fs`、`process` 的地方也在 `ui` 的環境下報錯。

**解析**

- 四種違規都被擋下，單一專案卻全部放行。這是專案引用在 OrderDesk 的主要價值：層與層的依賴與執行環境，從「約定」變成「編譯錯誤」。
- `domain` 的 `lib` 只有 `esnext`、`types: []`，所以它連 `console` 都沒有；真的要在領域層印東西，會被迫注意這件事。（我在另一次實驗把 `console.log` 寫進 `domain/src/leak.ts`，得到 `Cannot find name 'console'`。）
- 反向依賴的錯誤訊息是「檔案不在這個專案的根目錄與檔案清單裡」，不是「循環依賴」。看到 `TS6059` / `TS6307`，就代表有人 import 了不屬於本專案、也沒被引用的程式。
- 違規三的最後一行很容易看錯：`ui/src/page.ts` 的 `document` 並沒有在 `ui` 專案裡出錯（`ui` 有 DOM）。是 `domain` 專案因為那條反向 import，把 `page.ts` 也拉進自己的檔案集合，用 `domain` 的環境（沒有 DOM）檢查它，才報出來。反向依賴會把錯誤連帶帶到無辜的檔案。
- 子專案可以直接用相對路徑 import 被引用專案的原始檔（例如 `../../domain/src/order.ts`），`tsc -b` 會改讀它的 `dist/*.d.ts`。

**增量建置與平行化**

```bash terminal
tsc -b --verbose
```

第一次輸出每個專案都是 `is out of date because output file '...tsbuildinfo' does not exist`；第二次直接是：

```text
Project 'domain/tsconfig.json' is up to date because newest input 'domain/src/order.ts' is older than output 'domain/tsconfig.tsbuildinfo'
Project 'api/tsconfig.json' is up to date because newest input 'api/src/server.ts' is older than output 'api/tsconfig.tsbuildinfo'
Project 'ui/tsconfig.json' is up to date because newest input 'ui/src/page.ts' is older than output 'ui/tsconfig.tsbuildinfo'
```

7.0 為專案引用多了平行化的控制，官方公告的說法如下，我只確認這些旗標存在於 `tsc --help --all`：

- `--builders`：`--build` 時同時建置幾個專案。
- `--checkers`：每個專案的型別檢查執行緒數；公告說預設是 4，與 `--builders` 相乘，所以兩個都調大要小心記憶體。
- `--singleThreaded`：關掉平行，除錯或資源很小的機器用。
- `--stopBuildOnErrors`：上游專案出錯時跳過下游專案。

我的實驗專案只有三個檔案，沒有任何有意義的時間數字，所以本篇不給「專案引用讓你快幾倍」的結論。公告給的數字是整個程式庫在大型開源專案上的測試，不是針對專案引用的比較。

**專案引用的代價（我實際碰到的）**

- 每個被引用的專案必須是 `composite`；這會要求輸出宣告檔，所以基底設定有 `emitDeclarationOnly: true`（只輸出 `.d.ts`，真正的 JS 交給打包器）。
- `rootDir` 要明寫，`include` 要完整。
- `allowImportingTsExtensions` 要搭配 `emitDeclarationOnly`（或 `noEmit`、`rewriteRelativeImportExtensions`）才合法。我在實驗裡一度把 `emitDeclarationOnly` 關掉想輸出 JS，馬上得到 `TS5096`。
- 打包器、測試工具要知道怎麼讀多個專案。這一塊我沒有驗證。

**怎麼選：值得拆專案的時機**

- 值得：同一份程式碼裡有不同的執行環境（Node 與瀏覽器、Worker），你需要各自的 `lib` 與 `types`；或者領域層要被兩個以上的應用共用，需要一道真正的牆。
- 值得：型別檢查的時間已經長到影響你的流程，而且專案可以乾淨地切成多個部分，讓增量建置略過沒變的部分。
- 不值得：單一環境、檔案不多的應用。一份 `tsconfig.json` 加上 `eslint` 的 `no-restricted-imports`（第一章）就夠了。
- 不值得：只是想「分類」檔案。用資料夾加 `index.ts` 就好。

回到 OrderDesk：現在你知道 7.0 之後 `rootDir` 要明寫、`baseUrl` 沒了、別名優先用 `imports`；你能用三個命令看見 `tsc` 的檔案集合；專案引用讓三層的環境與依賴變成編譯錯誤，但它有成本，不要提早買。下一章把這些決定整理進一份 `tsconfig.json`。

# tsconfig 決策故事

一份從網路上抄來的 `tsconfig.json` 在 7.0.2 為什麼會壞、它安靜留下的問題是什麼，以及 OrderDesk 該怎麼在 `strict`、`moduleResolution`、`noEmit`／輸出之間做決定；同時交代 7.0 的工具鏈在「工具要用 TypeScript API」時的處理方式。

## 事件：一份抄來的 tsconfig

新同事為了「讓專案先跑起來」，從幾年前的教學文章抄了一份 `tsconfig.json`。這種設定在網路上很常見：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "moduleResolution": "node",
    "lib": ["dom", "es6"],
    "baseUrl": ".",
    "outDir": "./dist",
    "strict": false,
    "noImplicitAny": false,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "downlevelIteration": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

用 7.0.2 跑 `tsc -p .`：

```text
tsconfig.json(3,15): error TS5108: Option 'target=ES5' has been removed. Please remove it from your configuration.
tsconfig.json(5,25): error TS5108: Option 'moduleResolution=node10' has been removed. Please remove it from your configuration.
tsconfig.json(7,5): error TS5102: Option 'baseUrl' has been removed. Please remove it from your configuration.
  Use '"paths": {"*": ["./*"]}' instead.
tsconfig.json(8,5): error TS5011: The common source directory of 'tsconfig.json' is './src'. The 'rootDir' setting must be explicitly set to this or another path to adjust your output's file layout.
  Visit https://aka.ms/ts6 for migration information.
tsconfig.json(17,5): error TS5102: Option 'downlevelIteration' has been removed. Please remove it from your configuration.
```

**解析**

- 五個錯誤，全部在設定本身，一行 `src` 程式碼都還沒被檢查。`target: es5`、`moduleResolution: node`（也就是 `node10`）、`baseUrl`、`downlevelIteration` 在 7.0 都不再支援，`rootDir` 也要明寫（上一章）。這幾項的移除清單與公告一致。
- 我另外用 6.0.3 的 `tsc`（由 `@typescript/typescript6` 帶來）跑同一份設定：同樣的選項報的是 `TS5107` / `TS5101`，訊息是「已棄用，將在 TypeScript 7.0 停止運作；可用 `ignoreDeprecations: "6.0"` 暫時消音」。也就是說，6.0 是給你一個緩衝、7.0 是不給緩衝。
- 5.9.3 對同一份設定的結果完全不同：設定裡的每個選項都接受。我當時的實驗專案 import 了 `fs` 與 `lodash` 卻沒裝 `@types`，它只報這兩個找不到型別宣告，並且照常輸出了 `dist/index.js` 與 source map。
- 7.0.2 在報了設定錯誤之後，仍然把輸出寫到 `dist/src/`：設定錯誤不等於「不輸出」。想讓錯誤擋住輸出，需要另外使用 `noEmitOnError`；這個旗標我沒有在這份實驗裡測試。

接著逐行判決。我把能確定的都標出理由，不能確定的就說不確定：

- `target: es5`：移除。要不要降級語法交給打包器。給舊瀏覽器的專案，用打包器的目標設定決定，不是 `tsc`。
- `module: commonjs`：仍然接受，但前提是你真的要輸出 CommonJS；現在新專案多半用 `esnext` 或 `nodenext`。
- `moduleResolution: node`：移除，換成 `bundler` 或 `nodenext`（本章後面）。
- `lib: ["dom", "es6"]`：下面實驗，它是安靜的問題。
- `baseUrl`：移除（上一章）。
- `strict: false` 與 `noImplicitAny: false`：下面實驗。
- `esModuleInterop: true`：7.0 不能設成 `false`（公告），所以寫 `true` 沒有害處，但也是多餘的。
- `skipLibCheck: true`：常見約定，保留（宣告檔的代價見第二章）。
- `forceConsistentCasingInFileNames`：我沒有單獨驗證這個旗標在 7.0 的預設值，不在此下判斷；查表請看 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。
- `experimentalDecorators` / `emitDecoratorMetadata`：與舊式裝飾器（某些框架依賴）有關，不在本篇範圍；沒用到就刪掉。
- `downlevelIteration`：移除。
- `sourceMap`：看輸出需求；`noEmit` 專案用不到。

## 拿掉被移除的選項後，剩下安靜的問題

把五個硬錯誤的選項拿掉（`target` 改 `es2015`、刪 `moduleResolution`、`baseUrl`、`downlevelIteration`，補上 `rootDir`），設定變成：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "es2015",
    "module": "commonjs",
    "lib": ["dom", "es6"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": false,
    "noImplicitAny": false,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "types": []
  },
  "include": ["src/**/*"]
}
```

再拿一段普通的訂單程式碼來檢查：

```ts src/index.ts
// src/index.ts —— 一段再普通不過的訂單程式碼
const orders = [{ id: 'A1001', total: 4670 }];

const byId = Object.fromEntries(orders.map((o) => [o.id, o]));
const ids = Object.keys(byId).filter((id) => id.includes('A'));

function find(id) {
  return orders.find((o) => o.id === id);
}

console.log(find('A9999').total, ids, [1, 2, 3].at(-1));
```

```text
src/index.ts(4,21): error TS2550: Property 'fromEntries' does not exist on type 'ObjectConstructor'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2019' or later.
src/index.ts(11,49): error TS2550: Property 'at' does not exist on type 'number[]'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2022' or later.
```

**解析**

- `lib: ["dom", "es6"]` 讓 `Object.fromEntries`（ES2019）、`Array.prototype.at`（ES2022）都「不存在」。這個 `lib` 的來源是 `target: es5` 時代的慣例。`lib` 與 `target` 是兩件事：`target` 決定輸出語法，`lib` 決定型別庫裡有哪些 API。
- 把 `lib` 改成 `["dom", "es2022"]` 後，這兩個錯誤消失，整份檔案零錯誤，包括 `find('A9999').total`（`find` 找不到時回傳 `undefined`）與沒有型別的參數 `id`。因為 `strict: false`。
- 把 `strict` 改成 `true`，但保留那一行 `"noImplicitAny": false`：

```text
src/index.ts(11,13): error TS2532: Object is possibly 'undefined'.
```

- `find('A9999').total` 被抓到了，但沒型別的參數 `id`（第 7 行）仍然沒被抓到：明寫的 `noImplicitAny: false` 優先於 `strict`。這是抄來的設定最典型的陷阱：你以為打開了 `strict`，實際上有一部分永遠關著。
- 刪掉 `"noImplicitAny": false`：

```text
src/index.ts(7,15): error TS7006: Parameter 'id' implicitly has an 'any' type.
src/index.ts(11,13): error TS2532: Object is possibly 'undefined'.
```

這才是 `strict` 該有的樣子。

**怎麼選：strict 家族的決定**

- 新專案：不寫 `strict: false`；寫 `strict: true` 也可以，讓設定檔自己說明意圖。
- 舊專案升級：一旦拿掉 `strict: false`，上面的錯誤就會冒出來。這時候要決定要一次修完，還是像第五章那樣分批。
- 不要同時寫 `strict: true` 又個別寫 `xxx: false`，除非那是有註解、有期限的暫時決定。
- `noUncheckedIndexedAccess`、`exactOptionalPropertyTypes` 等不屬於 `strict` 的額外旗標，7.0.2 的 `tsc --init` 範本預設都開（下面貼出範本）。每個旗標的完整清單與搭配，查 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}，這一篇只負責決策的順序。

## moduleResolution：bundler 還是 nodenext

接下來的決定不是「哪個比較新」，而是「誰負責把 `import` 字串變成檔案」。同一組檔案（`./domain/order`、`./lib`（資料夾 import）與 `./data.json`），`package.json` 是 `"type": "module"`，各種設定的結果如下（都是 `noEmit`）：

- `module: "esnext"` + `moduleResolution: "bundler"`：零錯誤，包括沒有副檔名的相對 import 與 JSON import。
- `module: "preserve"`：零錯誤（它蘊含 `bundler` 風格的解析）。
- `module: "nodenext"`（蘊含 `moduleResolution: "nodenext"`）：

```text
src/main.ts(1,19): error TS2835: Relative import paths need explicit file extensions in ECMAScript imports when '--moduleResolution' is 'node16' or 'nodenext'. Did you mean './domain/order.js'?
src/main.ts(2,19): error TS2834: Relative import paths need explicit file extensions in ECMAScript imports when '--moduleResolution' is 'node16' or 'nodenext'. Consider adding an extension to the import path.
src/main.ts(3,18): error TS1543: Importing a JSON file into an ECMAScript module requires a 'type: "json"' import attribute when 'module' is set to 'NodeNext'.
```

**解析**

- `bundler`：假設有一個打包器會接手，所以不要求副檔名、容忍資料夾 import。寫起來輕鬆，代價是「過了 `tsc` 不代表 Node 能直接跑」。第一章那個 `import './domain/order.ts'` 能被 Node 直接跑，是因為我明寫了副檔名。
- `nodenext`：照 Node 的真實規則檢查，要副檔名、JSON 要 import attribute。這些改成 `./domain/order.js`、`./lib/index.js`、`import data from './data.json' with { type: 'json' }` 後零錯誤。
- 注意 `nodenext` 要你在 `.ts` 檔裡寫 `.js` 副檔名（指向「編譯後」的檔案），這是 Node 生態很多人覺得彆扭的地方；改寫成 `.ts` 副檔名的話，要搭配 `rewriteRelativeImportExtensions`，由 `tsc` 在輸出時把 `.ts` 改成 `.js`。下一節會看到實際輸出。

**怎麼選：moduleResolution**

- 有打包器（Vite、webpack、esbuild）接手整個建置：`module: "esnext"`（或 `preserve`）加 `moduleResolution: "bundler"`。foundations 篇的最小設定就是這個選擇。
- 用 Node 直接跑，或發佈給別人用的函式庫：`nodenext`。設定檔會逼你寫出 Node 真的認得的 import。
- 不要用已移除的 `node` / `node10`。

## noEmit 還是輸出：看誰負責產生 JavaScript

OrderDesk 有兩種輸出需求，不是二選一：

{% mermaid graph TB %}
Q{"誰產生執行用的 JavaScript？"} -->|打包器 Vite、esbuild| N["noEmit: true<br/>tsc 只檢查"]
Q -->|Node 24 直接跑 .ts| N2["noEmit: true<br/>allowImportingTsExtensions<br/>verbatimModuleSyntax"]
Q -->|tsc 自己輸出 JS 給 Node| E["輸出 outDir<br/>nodenext + rewriteRelativeImportExtensions<br/>明寫 rootDir"]
Q -->|發佈函式庫| L["emitDeclarationOnly 加 declaration<br/>JS 交給打包器"]

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class Q base
class N,N2 hit
class E,L limit
{% endmermaid %}

「`tsc` 自己輸出給 Node」的版本，我驗證了它的完整路徑：

```json tsconfig.json
{
  "compilerOptions": {
    "module": "nodenext",
    "rewriteRelativeImportExtensions": true,
    "types": [],
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/main.ts", "src/domain", "src/lib"]
}
```

```ts src/main.ts
import { n } from './domain/order.ts';
import { m } from './lib/index.ts';
console.log(n, m);
```

`tsc -p .` 零錯誤；輸出的 `dist/main.js` 是：

```js dist/main.js
import { n } from './domain/order.js';
import { m } from './lib/index.js';
console.log(n, m);
```

`node dist/main.js` 印出 `1 2`。`tsc --showConfig` 還顯示這份設定隱含了 `moduleResolution: "nodenext"`、`moduleDetection: "force"` 與 `allowImportingTsExtensions: true`。

**解析**

- 原始碼裡寫 `.ts`（編輯器、Node 直跑、`tsc` 三方一致），輸出裡自動變成 `.js`（真正執行的檔案存在的名字）。這是比「在 `.ts` 裡寫 `.js`」更直覺的做法。
- 我沒有在這份實驗裡加入 `declaration`；要發佈函式庫的完整流程（`exports`、型別條件、雙格式輸出），放在 {% post_link typescript-7-production 上線與驗證 %}。

**怎麼選：noEmit 或輸出**

- 應用程式（有打包器）：`noEmit: true`，把 `tsc --noEmit` 放進 CI；JS 由打包器產生。
- 小型 Node 服務：先試 Node 24 直跑 `.ts`（`noEmit` + `verbatimModuleSyntax`，遇到 `enum` 這類需要產生程式碼的語法會失敗，見 foundations 篇）。需要輸出就用上面的 `rewriteRelativeImportExtensions`。
- 專案引用：用 `emitDeclarationOnly`（第三章）。

## OrderDesk 的 tsconfig

把前面三章的決定放在一起。這是帶打包器、`noEmit` 的單一應用版本，我用第一章的程式碼在 7.0.2 驗證過，零錯誤，而且 `node` 直接跑 `src/api/client.ts` 也成功：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "types": [],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

同時看 7.0.2 的 `tsc --init` 產生的範本（我只摘錄未註解的設定）：

```json tsconfig.json
{
  "compilerOptions": {
    "module": "nodenext",
    "target": "esnext",
    "types": [],
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "strict": true,
    "jsx": "react-jsx",
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "noUncheckedSideEffectImports": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  }
}
```

**解析**

- 範本的 `module: "nodenext"` 假設你輸出給 Node；有打包器就換成 `bundler` 那組。範本還預設了 `jsx: "react-jsx"`、`declaration` 與兩種 source map，不是每個專案都需要，不要原封不動帶走。
- 範本把 `noUncheckedIndexedAccess` 與 `exactOptionalPropertyTypes` 預設打開：這是「新專案從嚴格開始」的立場。我上面自己的版本只開了前者，因為後者會讓 `note: undefined` 這類寫法全部要改（基礎篇已講）。
- 每一個選項的詳細條目、搭配與衝突，查 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}；這一章只負責決策順序：先決定誰跑 JS、再決定模組解析、再決定嚴格度、最後才加細項。

## TS 7 工具鏈：誰還在要 TypeScript 6 的 API

升級 7.0 最容易卡住的地方，是「工具」而不是「你的程式碼」。基礎篇提過：`require('typescript')` 現在只匯出版本字串，`ts.createProgram` 是 `undefined`。我用 7.0.2 與 `@typescript/typescript6` 並排確認：

```bash terminal
node -e "const t=require('typescript');console.log(t.version, typeof t.createProgram)"
node -e "const t=require('@typescript/typescript6');console.log(t.version, typeof t.createProgram)"
```

```text
7.0.2 undefined
6.0.3 function
```

依賴 `typescript` 套件 API 的工具（lint、框架 CLI、文件產生器）因此需要 6.0 的 API。我用 typescript-eslint 8.74.0 實測，這是最容易遇到的真實例子。

**情境一：直接裝 7.0.2 與 typescript-eslint**

```bash terminal
npm i -D -E typescript@7.0.2 eslint typescript-eslint
```

```text
npm error code ERESOLVE
npm error ERESOLVE unable to resolve dependency tree
npm error
npm error While resolving: ts7-eslint@1.0.0
npm error Found: typescript@7.0.2
npm error Could not resolve dependency:
npm error peer typescript@">=4.8.4 <6.1.0" from typescript-eslint@8.74.0
```

用 `--legacy-peer-deps` 強行裝進去之後，執行 `npx eslint src`：

```text
typescript-eslint does not support TS 7.0.
Please see https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0 to run typescript-eslint using the TS 6 API.
See also https://github.com/typescript-eslint/typescript-eslint/issues/10940 for tracking typescript-eslint's support for TS >=7.1
```

套件自己就告訴你怎麼辦，而且支援狀態指向 7.1（官方公告說 7.1 預期帶來新的 API）。這個結果是 2026-11-29 的狀態，之後可能改變，裝之前請先看工具自己的相容說明。

**情境二：官方建議的並排安裝**

公告的做法是用 npm 別名（alias），讓 `typescript` 這個名字指向 6.0，而 7.0 換一個名字裝：

```json package.json
{
  "name": "ts7-eslint",
  "private": true,
  "type": "module",
  "devDependencies": {
    "@typescript/native": "npm:typescript@7.0.2",
    "typescript": "npm:@typescript/typescript6@6.0.2",
    "eslint": "10.16.0",
    "typescript-eslint": "8.74.0"
  }
}
```

這一組 `npm i` 沒有任何衝突。我檢查結果：

```bash terminal
npx tsc -v
npx tsc6 -v
```

```text
Version 7.0.2
Version 6.0.3
```

`node_modules/.bin/tsc` 指向 `@typescript/native` 的 7.0.2；`tsc6` 指向別名後的 `typescript`。`require('typescript')` 回傳 6.0.3 且有 `createProgram`。接著我跑需要型別資訊的規則（`recommendedTypeChecked`，也就是會真的建立 TypeScript 程式、讀型別的那一組），對一段含 `any` 的程式：

```text
src/a.ts
  2:22  error  Unexpected any. Specify a different type     @typescript-eslint/no-explicit-any
  2:30  error  Unsafe return of a value of type `any`       @typescript-eslint/no-unsafe-return
  2:32  error  Unsafe member access .foo on an `any` value  @typescript-eslint/no-unsafe-member-access
```

型別感知的 lint 正常運作，同時 `tsc` 是 7.0.2。

**情境三：兩個套件都裝，卻讓 tsc 變成 6.0**

很容易想到的做法是直接把 `typescript` 與 `@typescript/typescript6` 都列進 `devDependencies`：

```json package.json
{
  "devDependencies": {
    "@typescript/typescript6": "6.0.2",
    "typescript": "7.0.2"
  }
}
```

在我的環境（npm 11.19.0），不論 `npm i` 還是 `npm ci`，結果都是：

```text
node_modules/.bin/tsc    -> ../@typescript/old/bin/tsc
node_modules/.bin/tsc6   -> ../@typescript/typescript6/bin/tsc6
node_modules/.bin/tsserver -> ../@typescript/old/bin/tsserver
```

`npx tsc -v` 印出 `Version 6.0.3`，而不是 7.0.2。原因是 `@typescript/typescript6` 依賴 `@typescript/old`（實際裝的 `typescript@6`），`@typescript/old` 的 `tsc` 搶走了 `.bin/tsc` 這個名字。package.json 裡寫的是 `typescript: 7.0.2`，但 `npm run` 腳本裡的 `tsc` 跑的是 6.0.3。我只在 npm 11.19.0 驗證，其他套件管理員的行為我沒有試。

**解析**

- 上面三個情境的差別，只有 `npx tsc -v` 一眼看得出來。把 `tsc -v` 放進 CI 的第一步，印出來比對你期望的版本，是最便宜的保險。
- 並排安裝的代價：`node_modules/typescript` 現在是 6.0 的別名；編輯器若去找專案裡的 `typescript` 當語言服務，吃到的會是 6.0（`tsserver` 也指向 `@typescript/old`）。編輯器實際怎麼選，取決於各編輯器與其 TypeScript 7 擴充的設定；官方公告說 VS Code 有專用的 TypeScript 7 擴充可以自動接手，我沒有實測編輯器行為。
- 官方公告對「嵌入式語言」的說法：Vue、MDX、Astro、Svelte 這類工作流目前多半還不能用 TypeScript 7，因為它們靠程式化 API 嵌入 TypeScript；Angular 類的專用模板檢查同理。公告建議的組合是：CLI 用 7.0 `tsc` 做快速的專案層級檢查，編輯器用 6.0。這是公告在 2026-07-08 的說法；我沒有實際跑過這些框架，也不確定之後是否已經改變。

**怎麼選：升級順序**

- 單純的應用、沒有依賴 TypeScript API 的工具：直接用 7.0.2，在 CI 印出 `tsc -v`。
- 有 typescript-eslint 這類工具：照官方的別名安裝；確認工具自己的相容狀態，並在 CI 兩個版本都印出來（`tsc -v`、`tsc6 -v`）。
- 有 Vue、Svelte、Astro 或 Angular 模板：先閱讀它們各自的 TypeScript 7 說明；沒有確認前，編輯器維持 6.0、CLI 才用 7.0。
- 暫時不想動的：留在 5.9.3 或 6.0 都可以；但 6.0 會對上面那些將移除的選項發出「棄用」錯誤，所以你要先處理設定。

回到 OrderDesk：一份 tsconfig 不是設定的總集，而是決策的順序：誰跑 JS → 怎麼解析模組 → 嚴格度 → 細項。升級 7.0 時，設定與工具兩邊都要看；設定錯誤很明確，工具錯誤要靠 `tsc -v` 與工具自己的說明才看得出來。

# 漸進導入舊 JS

OrderDesk 已經有的 JavaScript 程式碼要怎麼一點一點納入型別檢查，`allowJs`、`checkJs`、JSDoc 與 `@ts-nocheck` 各自擋什麼，以及 7.0 對 JavaScript 檔案的處理有哪些不同。

## 起點：一份三年前的 pricing.js

OrderDesk 的運費與金額格式化，是三年前寫的 CommonJS，沒有型別，新的 TypeScript 程式想用它：

```js src/legacy/pricing.js
// src/legacy/pricing.js —— 三年前的 JavaScript：沒有型別、CommonJS
function calcSubtotal(order) {
  return order.items.reduce(function (sum, item) {
    return sum + item.price * item.qty;
  }, 0);
}

function calcShipping(subtotal, region) {
  if (region === 'island') return subtotal >= 3000 ? 120 : 200;
  return subtotal >= 3000 ? 0 : 80;
}

function formatMoney(amount, currency) {
  return (currency || 'NT$') + ' ' + amount.toLocaleString();
}

module.exports = { calcSubtotal, calcShipping, formatMoney };
```

```ts src/app.ts
// src/app.ts —— 新程式（TypeScript）使用舊的 pricing.js
import { calcSubtotal, calcShipping, formatMoney } from './legacy/pricing.js';

const order = { id: 'A1001', items: [{ sku: 'KB-87', price: 2990, qty: 1 }] };
const subtotal = calcSubtotal(order);
console.log(formatMoney(subtotal + calcShipping(subtotal)));
```

這個專案的 `tsconfig.json` 先用 `module: "nodenext"`（因為 `package.json` 的 `type` 是 `commonjs`），其他維持 `noEmit`。下面所有實驗只改 `allowJs` 與 `checkJs` 這兩個旗標。

## 策略一：allowJs，讓 TypeScript「看得見」JS

不開 `allowJs` 時：

```text
src/app.ts(2,57): error TS7016: Could not find a declaration file for module './legacy/pricing.js'. '<root>/src/legacy/pricing.js' implicitly has an 'any' type.
```

開了 `allowJs`：零錯誤。這時 TypeScript 會讀 `.js` 檔，並從程式碼推斷型別。推斷到什麼程度？我讓編譯器輸出這份 JS 的宣告檔（`allowJs` 加 `declaration` 加 `emitDeclarationOnly`）來看：

```ts out/legacy/pricing.d.ts
declare const _exports: {
    calcSubtotal: typeof calcSubtotal;
    calcShipping: typeof calcShipping;
    formatMoney: typeof formatMoney;
};
export = _exports;
declare function calcSubtotal(order: any): any;
declare function calcShipping(subtotal: any, region: any): 0 | 80 | 120 | 200;
declare function formatMoney(amount: any, currency: any): string;
```

**解析**

- 只開 `allowJs`，`app.ts` 的每個呼叫都通過，但參數是 `any`、`calcSubtotal` 回傳 `any`：`subtotal` 是 `any`，然後它又被傳進 `calcShipping`、`formatMoney`，錯誤傳染下去。`calcShipping` 的回傳型別倒是有被推斷出來（`0 | 80 | 120 | 200`），因為它只回傳常數。
- `allowJs` 的價值：打開之後，TypeScript 的檔案可以 `import` JS，而且編輯器會跳到 JS 的原始碼、提示函式簽名。它不提供檢查。
- 這是第一步，沒有成本、零錯誤，可以馬上做。

## 策略二：JSDoc 加 @ts-check，一次一個檔案

不改成 `.ts`，在 JS 檔頂端加 `// @ts-check` 並寫 JSDoc。型別可以直接引用 TypeScript 檔裡的型別：

```ts src/domain/order.ts
export interface OrderItem {
  readonly sku: string;
  price: number;
  qty: number;
}
export interface Order {
  readonly id: string;
  items: readonly OrderItem[];
}
export type Region = 'main' | 'island';
```

```js src/legacy/pricing.js
// @ts-check
// src/legacy/pricing.js —— 加上 JSDoc，不改任何邏輯

/** @typedef {import('../domain/order.ts').Order} Order */
/** @typedef {import('../domain/order.ts').Region} Region */

/** @param {Order} order */
function calcSubtotal(order) {
  return order.items.reduce(function (sum, item) {
    return sum + item.price * item.qty;
  }, 0);
}

/**
 * @param {number} subtotal
 * @param {Region} region
 * @returns {number}
 */
function calcShipping(subtotal, region) {
  if (region === 'island') return subtotal >= 3000 ? 120 : 200;
  return subtotal >= 3000 ? 0 : 80;
}

/**
 * @param {number} amount
 * @param {string} [currency]
 */
function formatMoney(amount, currency) {
  return (currency || 'NT$') + ' ' + amount.toLocaleString();
}

module.exports = { calcSubtotal, calcShipping, formatMoney };
```

```ts src/app.ts
import { calcSubtotal, calcShipping, formatMoney } from './legacy/pricing.js';
import type { Order } from './domain/order.ts';

const order: Order = { id: 'A1001', items: [{ sku: 'KB-87', price: 2990, qty: 1 }] };
const subtotal = calcSubtotal(order);
const shipping = calcShipping(subtotal, 'mainland');
const bad = calcSubtotal({ id: 'A1002' });
const wrong: string = subtotal;
console.log(formatMoney(subtotal + shipping), bad, wrong);
```

只開 `allowJs`（不開 `checkJs`，`strict: true`），`tsc` 的結果：

```text
src/app.ts(6,41): error TS2345: Argument of type '"mainland"' is not assignable to parameter of type 'Region'.
src/app.ts(7,26): error TS2741: Property 'items' is missing in type '{ id: string; }' but required in type 'Order'.
src/app.ts(8,7): error TS2322: Type 'number' is not assignable to type 'string'.
```

**解析**

- 三個錯誤都是 `app.ts` 這個「呼叫端」的：拼錯的區域、缺欄位的物件、`number` 給 `string`。JS 檔現在有型別了：JSDoc 的型別被 TypeScript 採用。
- `// @ts-check` 讓這份 JS 本身也被檢查；沒有它，只要沒開全域的 `checkJs`，JS 內部的錯不會被回報。這個「逐檔打開」的能力，是漸進導入的核心。
- 我用 5.9.3 跑同一組檔案，錯誤的位置一致，第 7 行的訊息措辭不同：5.9.3 說 `TS2345: Argument of type '{ id: string; }' is not assignable to parameter of type 'Order'.`，7.0.2 直接說缺哪個屬性（`TS2741`）。看到訊息有差別，不用緊張。
- JSDoc 裡的 `import('../domain/order.ts')` 寫 `.ts` 副檔名在 `nodenext` 之下可以通過，我在 `noEmit` 的情況下驗證過。

## 策略三：checkJs 全開，再用 nocheck 圈出未處理的區域

專案有三份 JS（`pricing.js`、`coupon.js`、`inventory.js`）與一個入口 `main.js`。一個個加 `@ts-check` 太慢，可以反過來：全部檢查，把還沒處理的檔案標記為略過。

```js src/legacy/coupon.js
// src/legacy/coupon.js
const coupons = {};

function register(code, percentOff) {
  coupons[code] = { code: code, percentOff: percentOff };
}

function apply(code, subtotal) {
  const coupon = coupons[code];
  if (!coupon) return subtotal;
  return Math.round(subtotal * (1 - coupon.percentOff / 100));
}

register('WELCOME10', 10);
module.exports = { register, apply };
```

```js src/legacy/inventory.js
// src/legacy/inventory.js
const stock = new Map();

function setStock(sku, qty) {
  stock.set(sku, qty);
}

function reserve(sku, qty) {
  const left = stock.get(sku) - qty;
  if (left < 0) throw new Error('庫存不足：' + sku);
  stock.set(sku, left);
  return left;
}

module.exports = { setStock, reserve };
```

`tsconfig.json` 是 `module: "nodenext"`、`allowJs: true`、`noEmit: true`、`types: ["node"]`，三份檔案的第一版 `pricing.js` 沒有 JSDoc。各設定下的錯誤數：

- 只有 `allowJs`：0 個錯誤。
- `allowJs` 加 `checkJs`（7.0 預設 `strict: true`）：15 個錯誤，全部是 `TS7006`（參數隱含 `any`）與 `TS7053`（用 `any` 去索引 `{}`）。
- `allowJs` 加 `checkJs`、`"strict": false`：0 個錯誤。
- `allowJs` 加 `checkJs`、`"strict": false`、`"noImplicitAny": true`：15 個錯誤，與 `strict: true` 相同：這份舊程式的問題幾乎全部是「參數沒型別」。
- 在 `coupon.js` 與 `inventory.js` 頂端各加一行 `// @ts-nocheck`，保持 `strict: true`：只剩 `pricing.js` 的 5 個錯誤。

```text
src/legacy/pricing.js(2,23): error TS7006: Parameter 'order' implicitly has an 'any' type.
src/legacy/pricing.js(3,39): error TS7006: Parameter 'sum' implicitly has an 'any' type.
src/legacy/pricing.js(3,44): error TS7006: Parameter 'item' implicitly has an 'any' type.
src/legacy/pricing.js(8,23): error TS7006: Parameter 'subtotal' implicitly has an 'any' type.
src/legacy/pricing.js(8,33): error TS7006: Parameter 'region' implicitly has an 'any' type.
```

**解析**

- 7.0 預設 `strict`，所以「打開 `checkJs`」在 7.0 一開始就是最嚴格的一檔。想慢慢來就要自己把嚴格度降下來。
- `// @ts-nocheck` 是「這個檔案暫時不檢查」；同樣的註解在 TypeScript 檔裡也有效，但在 `.ts` 檔裡使用它，通常代表你逃避了本該處理的問題；在漸進導入裡，它是記錄「還沒處理的範圍」的工具。把 `@ts-nocheck` 的檔案列表當作待辦清單，一次清掉一個。
- 把 `pricing.js` 補上 JSDoc 之後，錯誤歸零，剩下 `coupon.js` 與 `inventory.js` 有 `@ts-nocheck`。

## 策略四：嚴格度棘輪，只收緊已搬完的檔案

最麻煩的是「已經搬好的檔案要保證不退步，沒搬的檔案暫時寬鬆」。做法是兩份設定：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "esnext", "module": "nodenext", "types": ["node"], "noEmit": true,
    "lib": ["esnext"], "allowJs": true, "checkJs": true, "strict": false
  },
  "include": ["src"]
}
```

```json tsconfig.strict.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": { "strict": true },
  "include": ["src/legacy/pricing.js"]
}
```

`pricing.js` 現在是已搬好的版本，我故意在裡面藏了一個洞：

```js src/legacy/pricing.js
// src/legacy/pricing.js —— 已加 JSDoc，其中藏了一個 undefined 的洞

/**
 * @typedef {object} Item
 * @property {number} price
 * @property {number} qty
 */

/**
 * @typedef {object} Order
 * @property {Item[]} items
 */

/** @param {Order} order */
function calcSubtotal(order) {
  return order.items.reduce((/** @type {number} */ sum, item) => sum + item.price * item.qty, 0);
}

/**
 * @param {number} subtotal
 * @param {'main' | 'island'} region
 */
function calcShipping(subtotal, region) {
  if (region === 'island') return subtotal >= 3000 ? 120 : 200;
  return subtotal >= 3000 ? 0 : 80;
}

/** @param {string | undefined} code */
function codeLength(code) {
  return code.length;
}

module.exports = { calcSubtotal, calcShipping, codeLength };
```

```bash terminal
tsc -p tsconfig.json
tsc -p tsconfig.strict.json
```

```text
（第一個命令：零錯誤）
src/legacy/pricing.js(30,10): error TS18048: 'code' is possibly 'undefined'.
```

**解析**

- 寬鬆的設定（整個專案、`strict: false`）通過，嚴格的設定（只含已搬好的 `pricing.js`、`strict: true`）抓到了 `code` 可能是 `undefined`。每搬完一個檔案，就把它加進 `tsconfig.strict.json` 的 `include`；全部搬完，兩份設定合併。
- CI 兩份都跑。這條「棘輪」的重點是：只會往嚴格的方向走，不會退回去。

另一個棘輪工具是 `// @ts-expect-error`：明確標記「這一行有已知的錯，期待它存在」。我在 JS 檔裡試過：

```js src/legacy/t.js
/** @param {number} n */
function dbl(n) { return n * 2; }
// @ts-expect-error 舊呼叫端還傳字串，等 #482 修
dbl('3');
// @ts-expect-error 這行其實沒有錯
dbl(3);
```

```text
src/legacy/t.js(5,1): error TS2578: Unused '@ts-expect-error' directive.
```

**解析**

- 第一個 `@ts-expect-error` 被消化了：那行確實有錯，所以被靜音。第二個因為那行沒有錯，編譯器反過來報「這個指示沒用到」。
- 這正是它比 `@ts-ignore` 好的地方：錯誤被修掉之後，不用的靜音會自己浮出來，逼你清理。在註解寫上 issue 編號，債務才有名字。

## 策略五：從葉子檔案開始改成 .ts

JSDoc 是「型別在註解裡」，終點還是改成 `.ts`。順序有一個原則：先改依賴最少的葉子，因為葉子的型別可以被所有人引用。

{% mermaid graph TB %}
S1["1 allowJs<br/>JS 可被 TS import"] --> S2["2 葉子檔案加 JSDoc + ts-check"]
S2 --> S3["3 checkJs 全開<br/>未處理的檔案加 ts-nocheck"]
S3 --> S4["4 嚴格棘輪<br/>搬完的檔案進 strict 設定"]
S4 --> S5["5 葉子先改 .ts<br/>從 domain 到 ui"]
S5 --> S6["6 沒有 .js 了<br/>關掉 allowJs / checkJs"]

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef hit fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03

class S1,S2,S3 base
class S4,S5 limit
class S6 hit
{% endmermaid %}

- OrderDesk 的葉子是 `domain/` 與純計算的函式（`pricing.js`），最外層是 `ui/` 與入口。由葉子往外改，每改一個，它的呼叫端就能拿到真實型別。
- 改成 `.ts` 時，CommonJS 的 `module.exports = { ... }` 要改成 `export`；`require` 改成 `import`。這是格式與模組系統的轉換，不只是型別。這一步我沒有在實驗裡完整驗證（因為 `package.json` 的 `type` 不同，Node 對 `.ts` 檔的行為不同）；先改葉子、一次一個、每一步都跑 `tsc` 與測試。
- 工具順序可以用第一章的 madge 輸出依賴圖來決定：被最多人依賴的葉子先改。

## 7.0 的 JavaScript 差異：舊 JSDoc 寫法會壞

7.0 重做了 JavaScript 的分析，讓它更接近 `.ts` 的行為（公告的說法）。公告列出的差異包括：`@enum` 不再被特別辨識、Closure 風格的函式型別 `function(string): void` 不再支援、`@class` 不會讓函式變成建構子、用到值當型別時要寫 `typeof`、型別名稱要放在 `@typedef`。我拿一份「舊式」JSDoc 檔，用 7.0.2 與 5.9.3 各跑一次：

```js src/old-style.js
// src/old-style.js —— 幾種「舊式」JSDoc 寫法

/** @enum {string} */
const Status = { Draft: 'draft', Placed: 'placed' };

/** @type {Status} */
const current = Status.Draft;

/** @type {function(string): void} */
const log = (msg) => console.log(msg);

/** @param {?string} note */
function show(note) {
  return note;
}

/** @class */
function Order(id) {
  this.id = id;
}
const o = new Order('A1001');

console.log(current, log, show('x'), o);
```

`tsconfig.json` 是 `strict`、`allowJs`、`checkJs`、`noEmit`、`types: ["node"]`：

```text
7.0.2：
src/old-style.js(6,12): error TS2749: 'Status' refers to a value, but is being used as a type here. Did you mean 'typeof Status'?
src/old-style.js(9,20): error TS1005: '}' expected.
src/old-style.js(10,14): error TS7006: Parameter 'msg' implicitly has an 'any' type.
src/old-style.js(18,16): error TS7006: Parameter 'id' implicitly has an 'any' type.
src/old-style.js(19,3): error TS2683: 'this' implicitly has type 'any' because it does not have a type annotation.
src/old-style.js(21,11): error TS7009: 'new' expression, whose target lacks a construct signature, implicitly has an 'any' type.

5.9.3：
src/old-style.js(18,16): error TS7006: Parameter 'id' implicitly has an 'any' type.
```

**解析**

- 同一份檔案，5.9.3 只有一個錯（第 18 行 `id` 沒型別），7.0.2 有六個：`@enum` 的 `Status` 變成「值當型別用」、Closure 風格的 `function(string): void` 語法錯誤、`msg` 因此變 `any`、`@class` 沒有讓 `Order` 變成建構子，所以 `this` 與 `new Order` 都出錯。
- `@param {?string}` 這一行在我的實驗裡沒有報錯。公告提到的是「單獨一個 `?` 當型別」不能再用；`?string` 這個寫法沒有被這份實驗影響，但我沒有測更多變體。
- 修法照公告的指引：`@enum` 改成 `@typedef` 搭配 `(typeof Status)[keyof typeof Status]`，Closure 函式型別改成 TypeScript 風格 `(s: string) => void`，`@class` 的函式改寫成 `class` 宣告。
- 你的舊 JS 如果大量使用這些寫法，升級到 7.0 且打開 `checkJs` 時，先預期一批新錯誤；沒打開 `checkJs` 就不會看到，但你也沒有享受到型別。

**怎麼選：漸進導入的路徑**

- 第一天：`allowJs: true`。零成本，讓 TS 能 import JS。
- 一週內：把最常被呼叫的葉子函式加 JSDoc 與 `// @ts-check`，用 TypeScript 型別引用 `domain/` 的 `Order`。
- 一個月：全專案 `checkJs`，未處理的加 `// @ts-nocheck`，當成待辦清單。
- 同步：開 `tsconfig.strict.json` 棘輪，搬完的檔案進去。
- 最後：葉子往外改成 `.ts`，沒有 `.js` 了就關掉 `allowJs` 與 `checkJs`。
- 不建議：一次打開 `strict` 與 `checkJs`，看到 15 個（或 1500 個）錯誤然後放棄；也不建議為了讓錯誤消失，在每一行都加 `any`。

回到 OrderDesk：舊的 JS 與新的 TS 可以在同一個專案裡共存，每一步都是可以停下來的穩定狀態；7.0 預設 `strict`，所以「要多嚴格」要你自己決定並寫進設定；7.0 對舊式 JSDoc 更挑剔，升級前先用 `checkJs` 跑一遍。

# 專有名詞中英對照

前面各章出現的英文術語，中文怎麼說。

## 模組怎麼切開 OrderDesk

- 模組（module）
- 依賴方向（dependency direction）
- 領域層（domain layer）
- 桶檔（barrel file）
- 僅型別引入（type-only import）：`import type`
- 僅型別轉出（type-only export）：`export type`
- 循環依賴（circular dependency）
- 暫時性死區（temporal dead zone）
- 只刪型別執行（type stripping）：Node 內建、不檢查的模式

## 宣告檔與第三方

- 宣告檔（declaration file）：`.d.ts`
- 環境宣告（ambient declaration）：`declare module`、`declare global`
- 擴充（module augmentation）
- 全域腳本（global script）
- 套件匯出對應（package exports）：`package.json` 的 `exports`
- 型別條件（`types` condition）
- 隱式 any（implicit any）
- 通配模組（wildcard module）：`declare module '*.svg'`
- 副作用 import（side-effect import）
- 型別套件（`@types`）：DefinitelyTyped

## 路徑、根目錄與專案引用

- 根目錄（`rootDir`）
- 輸出目錄（`outDir`）
- 路徑別名（path alias）：`paths`
- 子路徑匯入（subpath imports）：`package.json` 的 `imports`
- 專案引用（project references）
- 複合專案（composite project）
- 增量建置（incremental build）
- 建置資訊檔（`.tsbuildinfo`）
- 僅輸出宣告（`emitDeclarationOnly`）
- 檢查器（checker）：型別檢查執行緒；建置器（builder）：同時建置的專案數

## tsconfig 決策故事

- 嚴格模式（strict mode）
- 模組解析（module resolution）
- 打包器模式解析（`bundler` resolution）
- Node 模式解析（`nodenext` resolution）
- 匯入屬性（import attribute）：`with { type: 'json' }`
- 副檔名改寫（`rewriteRelativeImportExtensions`）
- 型別庫（`lib`）
- 棄用（deprecation）；移除（removal）
- 並排安裝（side-by-side installation）
- 套件別名（npm alias）
- 程式化 API（programmatic API）
- 對等相依（peer dependency）

## 漸進導入舊 JS

- 允許 JS（`allowJs`）
- 檢查 JS（`checkJs`）
- JSDoc 型別註解（JSDoc type annotation）
- 型別定義標籤（`@typedef`）
- 略過整個檔案（`// @ts-nocheck`）
- 預期錯誤（`// @ts-expect-error`）
- 嚴格度棘輪（strictness ratchet）
- 葉子模組（leaf module）
