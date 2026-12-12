---
title: 'Vite 8.4.2 與 Vitest 4.1.12 工具鏈：dev server、build、環境變數、jsdom、Testing Library'
categories:
  - 工具與其他
  - 開發工具
tag:
  - Vite
  - Vitest
  - JavaScript
  - React
date: 2027-04-26 12:00:00
---

![](assets/images/banner/react.png)

用 `pnpm create vite` 建出 React 專案之後，你會很快碰到四個問題：為什麼 `pnpm dev` 秒開、`pnpm build` 卻是另一套流程？`.env` 裡的值哪些會被印進給客人的檔案？`@/components/...` 的別名要設在幾個地方？測試要用什麼環境、怎麼查元件？本篇用一個 React 19 + TypeScript 的訂單後台，把 Vite 8 的 dev server 與 build、環境變數與模式、路徑別名，再接到 Vitest 4 的共用設定、jsdom、Testing Library、覆蓋率與 Browser Mode 走一遍。閱讀順序：專案起點與兩條管線 → 環境變數與模式 → 路徑別名 → Vitest 與 Vite 共用設定 → DOM 環境與 Testing Library → 覆蓋率與 Browser Mode → 測試層級與版本 → 瀏覽器支援 → 名詞。

<!-- more -->

Node.js、pnpm 與 Vite 專案怎麼建，可先看 {% post_link react-19-install React 19 安裝與開發環境 %}；`tsconfig.json` 每個選項的意思見 {% post_link typescript-7-tsconfig-cheatsheet TypeScript 7 tsconfig 速查 %}（本篇只談跟 Vite 打包器情境相關的幾行）。Angular 專案的 Vitest 用法（`TestBed`、zoneless）已寫在 {% post_link angular-22-production Angular 22 上線前的測試、SSR 與效能 %}，本篇不重講，專心談 React 與純 Vite 專案。

本篇鎖定 Vite 8.4.2（npm 的 `latest`；2026 年 3 月 12 日發布 8.0 穩定版）與 Vitest 4.1.12（npm 的 `V4` dist-tag；4.0 於 2025 年 10 月 22 日發布）。設定項目與預設值對照 vite.dev 與 v4.vitest.dev 的文件。要注意：撰寫時 npm 上的 Vitest `latest` 已經是 5.x，v4 與 v5 的差異放在「版本與相容」那一章，裝套件時請明確指定大版本。

{% note info %}
**範例的跑法**
文中每個有檔名的區塊，都是同一個專案 OrderDesk 的檔案。用 `pnpm create vite orderdesk --template react-ts` 建好專案後，照檔名放進去即可。指令與輸出細節（例如 create-vite 產生的檔案、各套件的次版本）會隨版本變動，請以你專案實際產出與終端機輸出為準。測試範例只依賴本篇列出的設定與檔案，不需要後端：呼叫 API 的地方都用 `fetch` 的替身。
{% endnote %}

# 專案起點：create-vite 與 Vite 的兩條管線

這一章先建立專案，再回答一個最常被問的問題：同一份原始碼，為什麼開發時 Vite 不打包、上線時卻要打包？弄懂這兩條管線各自做什麼，後面環境變數、別名、測試為什麼要分別在「dev」「build」「test」三個地方確認，才有脈絡。

## OrderDesk 專案與 create-vite 的產出

OrderDesk 是一間網路商店的訂單後台：一頁訂單列表，可以用客戶名稱搜尋，付款完成的訂單有「標記出貨」按鈕，資料來自後端 API。開發時前端跑在 `localhost:5173`，後端跑在 `localhost:3000`；測試站與正式站的 API 網址各不相同。這份需求會一路用到文末，每一章都回來驗證。

用 pnpm 建立專案：

```bash
pnpm create vite orderdesk --template react-ts
cd orderdesk
pnpm install
```

`pnpm create vite` 是執行 create-vite 這個腳手架套件。官方文件列出的 React 模板有 `react`、`react-ts`、`react-compiler`、`react-compiler-ts`；少了 `--template` 就會進入互動式選單。Vite 8 要求 Node.js 20.19 以上或 22.12 以上（有些模板要求更新的版本，套件管理器會警告）。

以 create-vite 目前主線的 `react-ts` 模板為例，產出的 `package.json` 長這樣（版本號會隨時間變動，下面是撰寫時的樣子）：

```json package.json
{
  "name": "orderdesk",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "oxlint",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^19.3.1",
    "react-dom": "^19.3.1"
  },
  "devDependencies": {
    "@types/node": "^26.6.11",
    "@types/react": "^19.3.3",
    "@types/react-dom": "^19.3.0",
    "@vitejs/plugin-react": "^6.3.1",
    "oxlint": "^1.96.0",
    "typescript": "~7.0.2",
    "vite": "^8.4.1"
  }
}
```

有三件事值得先注意：

- `"type": "module"`：整個專案是 ESM，`vite.config.ts` 也是 ESM。
- `"build": "tsc -b && vite build"`：build 是兩個指令接在一起。`tsc -b` 負責型別檢查，`vite build` 負責打包。為什麼要分開，下一節的「Vite 只轉譯、不檢查」會說明。
- 三個指令各管一件事：`vite`（等同 `vite dev`、`vite serve`）啟動開發伺服器，`vite build` 產出正式檔，`vite preview` 在本機用靜態伺服器看 build 的結果。

專案根目錄的 TypeScript 設定被拆成三份。`tsconfig.json` 本身只有 `files: []` 與兩個 `references`，真正的設定在另外兩份：

- `tsconfig.app.json`：管 `src/` 底下跑在瀏覽器的程式。模板設定 `"types": ["vite/client"]`、`"moduleResolution": "bundler"`、`"verbatimModuleSyntax": true`、`"noEmit": true`、`"jsx": "react-jsx"`。
- `tsconfig.node.json`：只管 `vite.config.ts`，跑在 Node，所以 `types` 是 `["node"]`。

`vite/client` 這個型別來源值得記住：它替 `import.meta.env`、`import.meta.hot`、以及 `import logo from './logo.svg'` 這類資源匯入提供型別；`"noEmit": true` 表示 `tsc` 只檢查、不輸出，輸出交給 Vite。這些選項的細節在 {% post_link typescript-7-tsconfig-cheatsheet TypeScript 7 tsconfig 速查 %} 的「打包器前端」一節。

## dev server：原生 ESM 與依賴預打包

執行 `pnpm dev`，終端機幾乎立刻印出 `Local: http://localhost:5173/`。它快，是因為 dev server 做的事少：它不打包你的程式。

瀏覽器本來就能讀 ES Modules：HTML 裡的 `<script type="module" src="/src/main.tsx">` 會讓瀏覽器去要 `/src/main.tsx`，讀到裡面的 `import`，再逐個去要。Vite 在中間當一個「按需轉換」的伺服器：瀏覽器要哪個檔案，Vite 才把那一個檔案轉成瀏覽器看得懂的 JavaScript（把 TypeScript 型別拿掉、把 JSX 轉成函式呼叫）再回傳。沒被請求的檔案，一個都不處理。

打開 DevTools 的 Network 面板，篩選 JS，你會看到這些現象：

- 每個原始檔各自是一個請求：`main.tsx`、`App.tsx`、`OrderBoard.tsx`…，回應內容是已經轉譯過的 JavaScript，但檔名仍是 `.tsx`。
- `react`、`react-dom` 這類套件不是從 `node_modules` 原檔載入，而是來自 `node_modules/.vite/deps/` 下的檔案，網址帶著 `?v=` 開頭的雜湊查詢字串。

第二點就是依賴預打包（dependency pre-bundling）。套件很少改，所以 Vite 啟動時用快速的原生工具把它們先打包一次、快取起來，之後直接用。官方文件的理由是：套件通常有大量內部模組，若逐檔載入，網路往返次數會暴增；預打包把一個套件收斂成少數幾個檔。你只需要把「自己寫的程式按需載入、別人的套件預先打包」記成一組分工。

改檔案時，Vite 用 HMR（Hot Module Replacement，熱模組替換）只更新被改的那個模組。React 專案裡，這件事由 `@vitejs/plugin-react` 負責：它提供 Fast Refresh，元件改動後狀態可以保留。官方 README 對 Fast Refresh 的提醒是：檔案最好只匯出 React 元件，否則模組會被判定為無法局部更新而往上傳遞，退化成較大範圍的更新。

{% note warning %}
**dev server 不做型別檢查**
Vite 只負責轉譯 TypeScript，官方文件寫得很明白：它不做型別檢查。你可以故意把 `OrderCard` 的 `order.total` 改成 `order.totl`，存檔後瀏覽器照樣更新，只是頁面上的金額變成 `$非數值`（Intl 把 NaN 本地化後的樣子），因為 `undefined` 被丟進了金額格式化。型別錯誤只會出現在編輯器的紅線與 `tsc` 的輸出。所以 build 才寫成 `tsc -b && vite build`：型別錯了，連打包都不會開始。
{% endnote %}

## build：Rolldown 打包成 dist

`pnpm build` 做的事和 dev 完全不同：它把整個專案從入口開始，把所有 `import` 沿著依賴圖收進來，打包成少數幾個檔案，輸出到 `dist/`。

為什麼上線不能沿用 dev 那種逐檔載入？官方文件的說法是：未打包的 ESM 不夠有效率，巢狀的 `import` 會造成層層往返的網路請求。所以正式環境要打包，順便得到這些好處：

- tree-shaking：沒被用到的匯出（含被 `import.meta.env.DEV` 包起來的分支）會被剔除。
- 檔案名稱帶內容雜湊（例如 `assets/index-3f9a1c2b.js`），內容改了檔名才變，方便長期快取。
- 壓縮（minify）與依 `build.target` 降級語法。

```bash
pnpm build
```

這時 `dist/` 裡會有 `index.html`（引用雜湊檔名的 script）與 `assets/` 資料夾。`pnpm preview` 會用本機的靜態伺服器提供 `dist/` 的內容，讓你確認「打包後的版本」真的能跑；它只是檢查用，不是用來當正式伺服器。

```bash
pnpm preview
```

把兩條管線畫在一起，差別就一目了然：

{% mermaid graph LR %}
SRC["原始碼<br/>main.tsx、App.tsx…"]
SRC --> DEV["dev：瀏覽器要什麼<br/>Vite 當下轉什麼"]
SRC --> BLD["build：Rolldown<br/>整張依賴圖打包"]
DEV --> D1["逐檔 ESM 請求<br/>HMR 局部更新"]
DEV --> D2["不型別檢查"]
BLD --> B1["tree-shaking<br/>雜湊檔名、壓縮"]
BLD --> B2["輸出 dist/<br/>用 preview 驗證"]

classDef dev fill:#cfe2ff,stroke:#084298,color:#084298
classDef bld fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
class DEV,D1,D2 dev
class BLD,B1,B2 bld
class SRC base
{% endmermaid %}

build 用的瀏覽器目標也有預設值。Vite 8 的預設是 Baseline Widely Available 的最低版本：Chrome 與 Edge 111 以上、Firefox 114 以上、Safari 16.4 以上（Vite 7 的對應值是 Chrome／Edge 107、Firefox 104、Safari 16.0）。可以用 `build.target` 調低，最低值是 `es2015`；就算調到最低，Vite 仍然要求瀏覽器支援原生 ESM 動態匯入與 `import.meta`（Chrome 64、Firefox 67、Safari 11.1、Edge 79 以上）。Vite 預設只轉換語法、不放 polyfill；需要更舊的瀏覽器，官方建議用 `@vitejs/plugin-legacy`。

## Vite 8 的換代：Rolldown、Oxc 與相容層

Vite 7 以前，開發時用 esbuild（預打包、轉譯 TypeScript），上線時用 Rollup（打包）。兩套工具的轉換行為與外掛系統不完全一致，常出現「dev 正常、build 壞掉」。Vite 8 把兩邊換成同一個 Rust 寫的打包器 Rolldown，並用同一個團隊的 Oxc 來解析、轉換與壓縮。官方公告的說法是：Rolldown 是單一、統一的打包器，基準測試比 Rollup 快 10 到 30 倍；公告列出的實際案例有 Linear 的 build 從 46 秒降到 6 秒。這些是官方與使用者回報的數字，你的專案實際差多少要自己量。

對日常開發，你看得到的改變集中在以下幾件事（對照官方遷移指南）：

- 選項改名：`build.rollupOptions` 改叫 `build.rolldownOptions`，舊名稱還能用，但已標記為棄用。`optimizeDeps.esbuildOptions` 也棄用，改用 `optimizeDeps.rolldownOptions`。Vite 8 內建相容層，會自動把舊的 `esbuild`、`rollupOptions` 設定轉成新的，所以很多專案不改設定也能升級。
- TypeScript 與 JSX 的轉譯由 Oxc 負責，設定鍵是 `oxc`（取代舊的 `esbuild` 選項）；dev 的預設目標 `oxc.target` 是 `esnext`。
- 壓縮：JavaScript 用 Oxc 的壓縮器，CSS 預設用 Lightning CSS。要退回 esbuild 的行為仍可設 `build.minify: 'esbuild'`、`build.cssMinify: 'esbuild'`，但都已棄用。
- esbuild 變成選用依賴：你的專案或外掛如果還需要它，要自己裝成 devDependency。
- 原生 decorators 目前 Oxc 還不會降級轉換；官方遷移指南建議這種情況用 Babel 或 SWC 處理。
- `manualChunks` 的物件形式被移除、函式形式棄用，改用 Rolldown 的 `codeSplitting`（設定在 `build.rolldownOptions.output.codeSplitting`）。

React 專案還有一個連帶變動：`@vitejs/plugin-react` 到了 v6，它的 peer dependency 是 `vite ^8.0.0`，Fast Refresh 的轉換改用 Oxc，不再依賴 Babel，安裝體積比較小。想用 React Compiler 的話有兩條路：`react({ compiler: true })`（走 Oxc，需另裝選用的 peer `oxc-transform-react`）或 Babel 路線（`@rolldown/plugin-babel` 搭配 `reactCompilerPreset`）。React Compiler 在 README 裡仍標示為實驗性，本篇不展開。

升級提醒：官方公告建議大型專案先在 Vite 7 換成 `rolldown-vite` 套件，確認沒問題再升到 Vite 8，這樣出問題時能區分是打包器造成的，還是 Vite 本體的改動。官方也坦承 Vite 8 的安裝體積比 7 大約多 15 MB，主要來自 Lightning CSS 與 Rolldown 的原生二進位檔。

另外官方也提到一個仍在探索的方向：Full Bundle Mode，讓 dev server 也像 build 一樣先打包。公告標示它是實驗性的，目前預設的 dev 仍然是上一節講的原生 ESM。

## dev 與 build 的行為差異

兩條管線共用同一份原始碼，但輸出不同，所以「dev 正常、build 壞掉」或反過來是有跡可循的。下面是四種，也是後面章節會反覆遇到的：

- 型別錯誤：只有 `tsc -b` 會擋，dev 與 `vite build` 都不管。解法就是 build 腳本裡先跑 `tsc -b`，並在 CI 單獨跑一次型別檢查。
- 環境判斷：`import.meta.env.DEV` 與 `PROD` 在 dev 是全域值，在 build 是被靜態替換成 `true`／`false` 的常數，所以 `if (import.meta.env.DEV) { ... }` 這整個分支會在正式檔裡被刪掉。這是好事，但也代表你不能指望這段程式碼在正式站上還存在。
- CommonJS 套件的預設匯入（default import）：Vite 8 把規則統一成一套，預設匯入會解析成 `module.exports`，條件是匯入者是 `.mjs`／`.mts`、最近的 `package.json` 有 `"type": "module"`、或該 CJS 模組的 `module.exports.__esModule` 不是 `true`；其餘情況解析成 `module.exports.default`。`"type": "module"` 正好是 create-vite 專案的預設，所以匯入舊的、用 `exports.default` 輸出的 CJS 套件時，你可能拿到整個 `module.exports` 物件而不是函式。遇到這種現象，先看套件有沒有提供 ESM 版本；要暫時退回舊行為，可以設 `legacy.inconsistentCjsInterop: true`（官方標示為過渡用）。
- `import.meta.url` 與其他模組格式相關的細節：在輸出格式是 UMD 或 IIFE 時，`import.meta.url` 會變成 `undefined`。一般 React SPA 輸出 ESM，碰不到。

用一句話概括：dev 驗證「改了程式馬上看得到」，`tsc` 驗證型別，`vite build` 加 `vite preview` 驗證「打包後真的能跑」。之後的測試章節，Vitest 會再加第三個驗證點。

# 環境變數與模式

這一章回答「同一份程式怎麼在本機、測試站、正式站連不同的 API」，以及「哪些值會被印進給使用者的檔案」。Vite 用 `.env` 檔與模式（mode）解決前者，用 `VITE_` 前綴這道門檻處理後者；但這道門檻只擋得住「沒加前綴的值」，擋不住「你自己加了前綴的機密」，下面會用一個錯誤示範說明。

## import.meta.env 與 VITE_ 前綴

先看 OrderDesk 取得 API 網址的做法。官方文件定義了五個內建常數，任何情況下都能用：

- `import.meta.env.MODE`：目前的模式字串。
- `import.meta.env.BASE_URL`：由 `base` 設定決定的基底路徑。
- `import.meta.env.PROD`：正式環境時為 `true`。
- `import.meta.env.DEV`：永遠與 `PROD` 相反。
- `import.meta.env.SSR`：在伺服器端執行時為 `true`。

你自己的變數要放進來，只有一個規則：名稱以 `VITE_` 開頭。專案根目錄建立 `.env`：

```ini .env
VITE_APP_TITLE=OrderDesk 訂單後台
VITE_API_BASE_URL=/api
VITE_ENABLE_EXPORT=false
```

程式碼讀取時，所有值都是字串：

```ts src/lib/env.ts
// 每次呼叫才讀 import.meta.env，測試時才能用 vi.stubEnv 替換
export function getApiBaseUrl(): string {
  const url = import.meta.env.VITE_API_BASE_URL;
  if (!url) {
    throw new Error('缺少 VITE_API_BASE_URL，請檢查 .env 檔');
  }
  // 去掉結尾斜線，之後組網址時不會出現 //orders
  return url.replace(/\/$/, '');
}

// 環境變數永遠是字串：'false' 是 truthy，必須明確比對
export function isExportEnabled(): boolean {
  return import.meta.env.VITE_ENABLE_EXPORT === 'true';
}
```

`isExportEnabled` 示範了第一個陷阱。官方文件明講：數字與布林都會以字串形式進來，要自己轉換。下面三種寫法對照：

```ts src/lib/env-pitfall.ts
const raw = import.meta.env.VITE_ENABLE_EXPORT; // 'false'

// 錯：非空字串都是 truthy，'false' 也會通過
if (raw) {
  console.log('匯出功能開啟');
}

// 錯：Boolean('false') 一樣是 true
const flag = Boolean(raw);

// 對：明確比對字串
const enabled = raw === 'true';
```

錯的寫法最麻煩的地方是它「看起來有作用」：`.env` 裡寫 `VITE_ENABLE_EXPORT=true` 時一切正常，等到有人把它改成 `false` 才發現功能沒關。

另外，`import.meta.env` 在 HTML 裡也能用：`index.html` 可以用 `%名稱%` 寫法替換，例如 `<title>%VITE_APP_TITLE%</title>`。若名稱不存在，HTML 裡的 `%NON_EXISTENT%` 會原樣保留，這跟 JavaScript 裡的 `import.meta.env.NON_EXISTENT` 會變成 `undefined` 不同。

## .env 檔的載入順序

模式決定要載入哪些 `.env` 檔。官方文件列出四種檔案，從 `envDir`（預設是專案根目錄）讀取：

- `.env`：所有情況都載入。
- `.env.local`：所有情況都載入，通常不進版控。
- `.env.[mode]`：只在指定模式載入，例如 `.env.staging`。
- `.env.[mode].local`：只在指定模式載入，不進版控。

OrderDesk 的測試站與正式站各用一個檔案，只放「與預設不同」的值：

```ini .env.staging
VITE_API_BASE_URL=https://staging-api.orderdesk.example/v1
```

```ini .env.production
VITE_API_BASE_URL=https://api.orderdesk.example/v1
VITE_ENABLE_EXPORT=true
```

優先順序有三條規則，官方文件逐條寫出：模式專屬的檔案優先於一般的 `.env`；`.env` 與 `.env.local` 永遠會載入，它們的變數會和模式專屬檔的變數並存；而在啟動 Vite 時 shell 裡已經存在的變數，優先權最高、不會被檔案覆蓋。

要看「同一個名稱在不同檔案出現時誰贏」，Vite 原始碼的 `loadEnv` 是依 `.env`、`.env.local`、`.env.[mode]`、`.env.[mode].local` 的順序讀取，後面的覆蓋前面的。用一個小例子推演：

```ini .env
VITE_API_BASE_URL=/api
VITE_APP_TITLE=OrderDesk 訂單後台
```

```ini .env.staging
VITE_API_BASE_URL=https://staging-api.orderdesk.example/v1
```

```ini .env.staging.local
VITE_APP_TITLE=OrderDesk 測試（我的筆電）
```

執行 `vite build --mode staging` 時：

- `VITE_API_BASE_URL` 是 `https://staging-api.orderdesk.example/v1`：`.env.staging` 蓋過 `.env`。
- `VITE_APP_TITLE` 是 `OrderDesk 測試（我的筆電）`：`.env.staging.local` 蓋過 `.env`。
- 如果執行 `VITE_API_BASE_URL=https://override.example pnpm build --mode staging`，API 網址就變成 `https://override.example`，因為 shell 的值優先權最高。這也是 CI 注入設定最常用的方式：不改檔案，用環境變數覆寫。

另外三個容易踩到的邊界：

- 環境檔只在 Vite 啟動時讀取，修改後要重啟 dev server。
- `.env.local` 與 `.env.[mode].local` 常被用來放個人設定與機密，要確認 `.gitignore` 含 `*.local`（官方安全提醒就是這樣寫）。
- 模式名稱不能叫 `local`，會跟 `.local` 後綴衝突，`loadEnv` 會直接丟出錯誤。

{% mermaid graph LR %}
F1[".env<br/>所有模式"] --> F2[".env.local<br/>所有模式、不進版控"]
F2 --> F3[".env.staging<br/>僅 staging"]
F3 --> F4[".env.staging.local<br/>僅 staging、不進版控"]
F4 --> SH["shell 的同名變數<br/>優先權最高"]

classDef low fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef high fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class F1,F2,F3,F4 low
class SH high
{% endmermaid %}

圖中箭頭方向是「後面的覆蓋前面的」。

## 模式與 NODE_ENV

`--mode` 常被誤認為就是 `NODE_ENV`，兩者其實是不同的東西。預設情況是：`vite`（dev）的模式是 `development`，`vite build` 的模式是 `production`。`--mode` 只改模式、決定載入哪個 `.env.[mode]`，並不改 `NODE_ENV`。

官方文件用這組對照說明：

- `vite build`：`NODE_ENV` 是 `production`，模式是 `production`。
- `vite build --mode development`：`NODE_ENV` 仍是 `production`，模式是 `development`。
- `NODE_ENV=development vite build`：`NODE_ENV` 是 `development`，模式是 `production`。
- 兩者都指定時，各自生效。

而 `import.meta.env.PROD` 與 `DEV` 跟著 `NODE_ENV` 走，`MODE` 跟著 `--mode` 走。結論是：`vite build --mode staging` 打出來的是一個壓縮、tree-shaking 過的正式建置（`PROD` 為 `true`），只是它讀 `.env.staging`，`import.meta.env.MODE` 是 `'staging'`。

OrderDesk 的 `package.json` 加一個測試站指令：

```json package.json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "build:staging": "tsc -b && vite build --mode staging",
    "preview": "vite preview"
  }
}
```

於是同一個 `getApiBaseUrl()`，在三個地方分別拿到不同的值：`pnpm dev` 得到 `/api`（走下面要設定的 dev proxy），`pnpm build:staging` 得到測試站網址，`pnpm build` 得到正式站網址。模式的名稱可以自訂，不限於 `development`、`production`，這是用 `.env.[mode]` 區分部署環境的關鍵。

## 打進 bundle 的資安取捨

下面這件事要說清楚：用 `VITE_` 前綴的變數，會在 build 時被「直接寫死」進 JavaScript 檔案裡。Vite 的做法是把程式碼中的 `import.meta.env.VITE_API_BASE_URL` 靜態替換成該字串，所以任何人下載你的網站，在 `dist/assets/*.js` 或 DevTools 的 Sources 面板都看得到它。

前綴機制保護的是「沒有加前綴的值」：`DB_PASSWORD=foobar` 不加前綴，`import.meta.env.DB_PASSWORD` 在客戶端是 `undefined`。但它擋不住你自己把機密加上前綴：

```ini .env.local
# 錯：機密加了 VITE_ 前綴，會被寫進正式站的 JavaScript
VITE_PAYMENT_SECRET=pay_secret_do_not_do_this

# 對：沒有前綴，只存在於 Node 端（vite.config.ts 或後端）
PAYMENT_SECRET=pay_secret_do_not_do_this
```

驗證方式很直接：

```bash
pnpm build
grep -r "pay_secret_do_not_do_this" dist/
```

加了 `VITE_` 前綴的版本，這個指令會在 `dist/assets/` 的 `.js` 檔裡找到那串字；沒加前綴的版本找不到。官方安全提醒的結論是：不要把機密放在 `VITE_` 變數裡，正式環境需要機密的呼叫，應該走你自己的後端或 serverless／edge function。

判斷標準可以記成一句話：能放進 `VITE_` 的，是「就算公開也沒關係」的設定，例如 API 網址、功能旗標、公開的地圖金鑰（有網域限制的那種）；放不得的是私鑰、資料庫連線字串、第三方服務的 secret key。

另外兩個相關的設定值得知道：

- `envPrefix`：預設是 `'VITE_'`。官方文件明確警告不要設成空字串，因為那會把所有環境變數公開；Vite 偵測到 `''` 會直接丟出錯誤。
- 想把「沒有前綴的特定變數」交給客戶端，不要改 `envPrefix`，而是用 `define` 明確指定：

```ts vite.config.ts（節錄）
define: {
  // 只暴露這一個值；其他沒有前綴的變數仍然看不到
  'import.meta.env.ENV_VARIABLE': JSON.stringify(process.env.ENV_VARIABLE),
},
```

dev 與 build 在這件事上也有一個對稱：dev 時 `import.meta.env` 是全域物件（你可以在 Console 看到 `VITE_` 開頭的值）；build 時則被替換成常數。兩者看起來一樣，但「值在哪裡」不同。

## 型別宣告、define 與 loadEnv

`vite/client` 提供 `import.meta.env` 的內建型別，但你自己的 `VITE_` 變數預設會是 `any`。官方文件的做法是在 `src` 底下新增 `env.d.ts`（模板舊版叫 `vite-env.d.ts`，名稱不重要，要被 `tsconfig.app.json` 的 `include` 涵蓋就好），擴充 `ImportMetaEnv`：

```ts src/env.d.ts
// 注意：這個檔案不能有 import／export，否則它會變成模組，全域擴充就失效
interface ViteTypeOptions {
  // 打開後，ImportMetaEnv 不允許未宣告的鍵（寫錯變數名稱會在編輯器報錯）
  strictImportMetaEnv: unknown;
}

interface ImportMetaEnv {
  readonly VITE_APP_TITLE: string;
  readonly VITE_API_BASE_URL: string;
  readonly VITE_ENABLE_EXPORT: 'true' | 'false';
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

`VITE_ENABLE_EXPORT` 宣告成 `'true' | 'false'` 是為了讓「拼錯字串」也變成型別錯誤。但要誠實看待：型別只描述你期望 `.env` 長什麼樣，實際的值仍然是執行期才有的字串；`.env` 漏寫一個變數，型別系統不會知道，所以 `getApiBaseUrl()` 裡才要有 `if (!url) throw`。型別（編譯期）與檢查（執行期）是兩個層次，型別擋不住 `.env` 少寫一行。

最後一個問題：`vite.config.ts` 本身要讀 `.env`，怎麼辦？官方文件指出，設定檔被計算的當下，`.env` 檔還沒載入（因為要載入哪些檔案取決於設定裡的 `root`、`envDir` 與模式），所以此時只拿得到已經在 `process.env` 的值。需要的話，自己呼叫 `loadEnv`。OrderDesk 的 dev proxy 就是用途：

```ts vite.config.ts
import react from '@vitejs/plugin-react';
import { defineConfig, loadEnv } from 'vite';

export default defineConfig(({ mode }) => {
  // 第三個參數 '' 表示不限 VITE_ 前綴；這些值只在 Node 端的設定檔使用，不會進入瀏覽器
  const env = loadEnv(mode, process.cwd(), '');

  return {
    plugins: [react()],
    server: {
      proxy: {
        // 開發時，瀏覽器對 /api 的請求由 dev server 轉給後端，避開 CORS
        '/api': {
          target: env.API_PROXY_TARGET ?? 'http://localhost:3000',
          changeOrigin: true,
          rewrite: (path) => path.replace(/^\/api/, ''),
        },
      },
    },
  };
});
```

`.env.local` 裡放 `API_PROXY_TARGET=http://192.168.1.20:3000` 就能讓這一台電腦改連同事的後端，而且沒有 `VITE_` 前綴，不會被打進 bundle。注意兩個細節：這個函式形式的 `defineConfig` 會收到 `command`、`mode` 等參數，可以依 dev 或 build 分支；`server.proxy` 只存在於 dev server，`pnpm build` 之後的靜態檔沒有這層轉發，所以正式環境的 `VITE_API_BASE_URL` 必須是後端真正的網址（或由網站伺服器做反向代理）。

環境變數的結論，收成四條判斷：

- 要給客戶端的設定 → `VITE_` 前綴＋`.env` 檔，視為公開資訊。
- 只給設定檔或 Node 端的值 → 不加前綴，用 `loadEnv` 在 `vite.config.ts` 讀。
- 每個部署環境不同的值 → `.env.[mode]` 加 `--mode`，或 CI 注入 shell 變數。
- 機密 → 不放前端專案，放後端。

# 路徑別名

專案長大之後，`import { formatPrice } from '../../../lib/money'` 這種相對路徑會變成負擔：移動檔案就要改一串 `../`，閱讀時也看不出目的地在哪一層。路徑別名（path alias）用 `@/lib/money` 取代它。這一章要處理的重點是：別名要讓三個角色都認得，它們各自讀不同的設定檔。

## 先看問題：三個角色，三份設定

同一句 `import { formatPrice } from '@/lib/money'`，會被三個角色分別解讀：

- 編輯器與 `tsc`：讀 `tsconfig` 的 `paths`，決定有沒有紅線、能不能跳轉。
- Vite（dev 與 build）：讀 Vite 設定的別名，決定瀏覽器要的 `@/lib/money` 實際對應哪個檔案。
- Vitest：也走 Vite 的解析，所以跟著 Vite 設定。

只設其中一邊，會產生兩種不同的症狀。只在 `tsconfig` 設 `paths`：編輯器沒有紅線、`tsc` 通過，但 `pnpm dev` 時瀏覽器對 `@/lib/money` 的請求找不到對應，Vite 會在終端機與瀏覽器報出找不到該匯入的錯誤。反過來，只在 Vite 設別名：執行沒問題，但編輯器對每一行 `@/...` 都標紅，`tsc -b` 直接失敗，連 build 都過不去。官方的 TypeScript 說明講得很清楚：Vite 預設不讀 `tsconfig.json` 的 `paths`。

## resolve.alias

第一種做法是直接在 Vite 設定寫別名。官方文件的規則：值是檔案系統路徑時要用絕對路徑，因為相對的 alias 值會「原樣使用、不會被解析成檔案系統路徑」。

```ts vite.config.ts（節錄）
import { fileURLToPath } from 'node:url';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      // 必須是絕對路徑；用 new URL(…, import.meta.url) 組出 src 的位置
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
});
```

```json tsconfig.app.json（節錄）
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

TypeScript 7 的 `paths` 不需要 `baseUrl`，路徑以 `tsconfig` 所在位置為準（見 tsconfig 速查）。這樣一來「`@` 代表 `src`」要寫在兩個地方，兩邊不一致就是前面兩種症狀的來源。

`resolve.alias` 也接受陣列形式，用在比對需要正規表示式的時候：

```ts vite.config.ts（節錄）
const srcDir = fileURLToPath(new URL('./src', import.meta.url));

// 以下放在 defineConfig 的回傳物件裡
resolve: {
  alias: [
    // find 可以是正規表示式，replacement 可以用 $1 引用捕獲群組
    { find: /^@\/(.*)$/, replacement: `${srcDir}/$1` },
  ],
},
```

這個寫法裡 `${srcDir}/$1` 的 `$1` 是留給別名比對時替換的捕獲群組，而 `${srcDir}` 是在設定檔計算時就先展開的絕對路徑，兩者要分清楚。

物件形式的 `'@'` 在大多數專案已經夠用，不必為了「看起來更靈活」換成陣列。官方遷移指南還提到 `resolve.alias[].customResolver` 在 Vite 8 棄用，需要自訂解析時改寫成帶 `enforce: 'pre'` 的外掛 `resolveId`。

## tsconfig paths 與 resolve.tsconfigPaths

第二種做法，是讓 Vite 直接讀 `tsconfig` 的 `paths`，別名只寫一次。Vite 8 內建這個功能，預設關閉：

```ts vite.config.ts（節錄）
export default defineConfig({
  plugins: [react()],
  resolve: {
    // 讓 Vite 依 tsconfig 的 paths 解析匯入；官方說明有小幅效能成本，所以預設為 false
    tsconfigPaths: true,
  },
});
```

在 Vite 8 以前，這件事靠社群外掛 `vite-tsconfig-paths`；Vitest 4 文件的「常見錯誤」一節至今仍提到這個外掛，看到舊文章這樣寫不必意外，在 Vite 8 上直接用內建選項即可。

啟用之後，`tsconfig.app.json` 的 `paths` 成為唯一來源：

```json tsconfig.app.json（節錄）
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@test/*": ["./src/test/*"]
    }
  },
  "include": ["src"]
}
```

官方文件列出兩個限制，都值得記住：

- `paths` 只對「被某份 `tsconfig.json` 的 `files` 或 `include` 涵蓋的檔案」生效。create-vite 的 `tsconfig.app.json` 是 `include: ["src"]`，所以 `src` 底下的程式、測試都沒問題；但放在 `src` 外面的檔案（例如專案根目錄的腳本）不會套用別名。非 JavaScript 的檔案（例如 CSS）要明確列入 `include`。
- 它不作用在 `.less` 檔案裡面；Less 的 `@import` 要改用相對路徑或 `resolve.alias`。

## 怎麼選

兩種做法的取捨，用 OrderDesk 的情境逐條檢查：

- 只要別名是 `@/*` 對應 `src/*` 這種直白的對應，而且專案用 Vite 8 → 用 `resolve.tsconfigPaths: true`。優點是「單一來源」，不會出現 tsconfig 與 Vite 不一致；代價是別名規則只能表達成 `paths` 能表達的形式。
- 別名要指到 `tsconfig` 沒涵蓋的位置、需要正規表示式比對，或是你正在維護一個還沒升級到 Vite 8 的專案 → 用 `resolve.alias`，並在 `tsconfig` 裡手動保持同步。
- 不要期待：別名不會改變輸出。`tsc` 在 `noEmit` 的專案裡只做檢查；別名真正的解析永遠發生在打包器（或 Vitest）那一層。
- 不要期待：別名不是越多越好。像 `@components`、`@hooks`、`@utils` 各一個，每個新資料夾都要改兩份設定；單一的 `@` 加資料夾名稱（`@/components/...`）更容易維護。

另一個和 Vitest 共用的細節，Vitest 文件特別提醒過：Vite 解析「相對路徑的 alias」時，是以「匯入的那個檔案」為基準，不是專案根目錄；所以不論用哪一種做法，只要是檔案系統路徑，就用絕對路徑。

OrderDesk 到這裡，所有 `@/...` 的匯入在編輯器、`tsc`、`pnpm dev`、`pnpm build` 都一致了；接下來的 Vitest 會直接沿用同一份 Vite 設定，不必再設第二次。

# Vitest 4 與 Vite 共用設定

前三章讓 OrderDesk 的 dev、build、環境變數與別名都在同一份 `vite.config.ts` 裡。這一章接上測試：Vitest 的賣點是它直接重用 Vite 的設定與外掛，你不需要為測試再維護一套轉譯與別名規則。要看清楚的是「重用」的邊界：什麼會自動跟著 Vite，什麼要在 `test` 欄位另外設，以及哪些預設值會讓你誤判「測試有跑」。

## 安裝與第一支測試

在 OrderDesk 專案裡安裝 Vitest（指定大版本 4，因為撰寫時 npm 的 `latest` 已是 5.x），以及後面章節會用到的 DOM 環境與 Testing Library：

```bash
pnpm add -D vitest@4 jsdom @testing-library/react @testing-library/dom @testing-library/user-event @testing-library/jest-dom
```

Vitest 4 要求 Vite 6 以上、Node.js 20 以上。`@testing-library/react` 把 `@testing-library/dom` 列為 peer dependency，所以也一併裝；jsdom 這類較新的版本可能要求更新的 Node（撰寫時 jsdom 最新版要求 Node 22.22.2 以上），裝不起來時先看套件管理器的 engines 警告。

先寫一支不需要 DOM 的測試，確認 Vitest 與別名都通。被測的是金額格式化：

```ts src/lib/money.ts
// 後台所有金額都用新台幣、不顯示小數
const twd = new Intl.NumberFormat('zh-TW', {
  style: 'currency',
  currency: 'TWD',
  maximumFractionDigits: 0,
});

export function formatPrice(amount: number): string {
  return twd.format(amount);
}
```

```ts src/lib/money.test.ts
import { describe, expect, it } from 'vitest';
import { formatPrice } from '@/lib/money';

describe('formatPrice', () => {
  it('加上貨幣符號與千分位', () => {
    expect(formatPrice(1280)).toBe('$1,280');
    expect(formatPrice(1234567)).toBe('$1,234,567');
  });

  it('小數捨入到整數元', () => {
    expect(formatPrice(99.5)).toBe('$100');
  });
});
```

斷言裡的字串（尤其是貨幣符號）來自執行環境的 ICU 資料，Node 與瀏覽器版本不同時可能略有差異；在你的 Node 上以實際輸出為準。

`package.json` 加上兩個指令：

```json package.json（節錄）
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

`vitest`（不加子指令）進入 watch 模式：改檔案就只重跑相關的測試；在 CI 或沒有 TTY 的環境，它會自動退化成單次執行。`vitest run` 一律只跑一次就結束，適合放進 CI 與 pre-commit。預設會被當成測試檔的，是檔名含 `.test.` 或 `.spec.` 的檔案。

這支測試之所以能 `import ... from '@/lib/money'`，是因為 Vitest 讀的是同一份 `vite.config.ts`：`resolve.tsconfigPaths: true` 對測試同樣生效。把它想成「Vitest 是 Vite 的另一個使用者」：`vite dev` 把轉換過的模組送給瀏覽器，Vitest 則是把同一條轉換管線（外掛、別名、`define`）的輸出，交給 Node 的 worker 去執行。Vitest 4 內部用 Vite 的 module runner 執行模組（取代了舊版的 vite-node），預設的 worker 池是 `forks`（子行程）。

## test 欄位：vite.config.ts 或 vitest.config.ts

測試專屬的選項寫在設定檔的 `test` 欄位；Vite 自己的選項（`plugins`、`resolve`、`define`）寫在最上層，不能放進 `test`。有兩種放法，行為差很多。

官方文件對優先順序的描述是：如果專案裡有 `vitest.config.*`，它的優先權高於 `vite.config.*`，Vitest 之後會完全忽略 `vite.config.*`。這句話是下面這個常見錯誤的原因：

```ts vitest.config.ts
// 錯：新建的 vitest.config.ts 取代了 vite.config.ts，
// react() 外掛與 resolve.tsconfigPaths 都不見了
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
  },
});
```

用這份設定跑元件測試，你會看到兩種失敗：`@/...` 的匯入找不到模組，或 `.tsx` 的 JSX 沒被 React 外掛處理；而 `pnpm dev` 完全正常，因為 dev 讀的仍是 `vite.config.ts`。這種「dev 好的、測試壞的」就是設定檔被取代的徵兆。

要拆成兩份檔案，官方的做法是 `mergeConfig`，把 Vite 設定合併進來。OrderDesk 的 `vite.config.ts` 是函式形式（為了 `loadEnv`），所以要連函式一起包：

```ts vitest.config.ts
import { defineConfig, mergeConfig } from 'vitest/config';
import viteConfig from './vite.config';

// vite.config.ts 是函式，所以用 configEnv 取回後再合併
export default defineConfig((configEnv) =>
  mergeConfig(
    viteConfig(configEnv),
    defineConfig({
      test: {
        environment: 'jsdom',
      },
    }),
  ),
);
```

這能運作，但比較繞。哪個選擇比較好，看你的專案：

- 測試跟 build 用同一套外掛與別名（大多數 React 應用）→ 一份 `vite.config.ts`，把 `test` 欄位寫進去。
- 正式建置有一堆只該在 build 出現的外掛（分析、PWA、壓縮），不想在測試時載入 → 拆成 `vitest.config.ts`，用 `mergeConfig` 只合併需要的部分，或乾脆不合併、在測試設定裡自己列外掛。
- 只想在測試時多做一點事 → 在 `vite.config.ts` 用 `process.env.VITEST` 或 `mode`（Vitest 的預設模式是 `test`）判斷，官方文件有說明 `VITEST` 這個變數。

OrderDesk 屬於第一種。改寫 `vite.config.ts`：`defineConfig` 改從 `vitest/config` 匯入（它是 Vite `defineConfig` 加上 `test` 欄位的型別），其他部分沿用：

```ts vite.config.ts
import react from '@vitejs/plugin-react';
import { loadEnv } from 'vite';
import { defineConfig } from 'vitest/config';

export default defineConfig(({ mode }) => {
  // Vitest 執行時 mode 預設是 'test'，所以會讀 .env.test 而不是 .env.production
  const env = loadEnv(mode, process.cwd(), '');

  return {
    plugins: [react()],
    resolve: {
      // 別名只維護 tsconfig 的 paths 這一份
      tsconfigPaths: true,
    },
    server: {
      proxy: {
        '/api': {
          target: env.API_PROXY_TARGET ?? 'http://localhost:3000',
          changeOrigin: true,
          rewrite: (path) => path.replace(/^\/api/, ''),
        },
      },
    },
    // Vitest 專用的選項都在這裡
    test: {
      environment: 'jsdom',
      setupFiles: ['./src/test/setup.ts'],
      include: ['src/**/*.test.{ts,tsx}'],
    },
  };
});
```

如果你的 `vite.config.ts` 維持從 `vite` 匯入 `defineConfig`，官方的另一種做法是在檔案最上面加 `/// <reference types="vitest/config" />`，讓 `test` 欄位的型別載入。兩者效果相同，差別在於前者少一行。

模式的連帶影響值得記一筆：Vitest 的 `mode` 預設是 `test`，Vite 的 `.env.[mode]` 規則於是會去讀 `.env.test` 與 `.env.test.local`。你可以在 `.env.test` 放測試共用的預設值；但依賴特定值的測試，仍建議用下一節的 `vi.stubEnv` 明確設定，讓測試自己交代前提，不要偷偷依賴某個 `.env` 檔的內容。

## 預設 include 與 exclude

`include: ['src/**/*.test.{ts,tsx}']` 不是多餘的。Vitest 4 的預設 `exclude` 只剩 `['**/node_modules/**', '**/.git/**']`（Vitest 3 時代還排除 `dist`、各種設定檔等一長串，遷移指南明列這是 4.0 的破壞性變更）。結果是：只要專案裡其他地方出現檔名符合 `.test.` 或 `.spec.` 的檔案，例如別的工具產生的 `*.spec.ts`，Vitest 預設都會把它撿起來當測試跑，而且常常因為那是另一套框架的 API 而整批報錯。

解法有兩種，擇一：

- 用 `include` 明確寫出你的測試在哪（上面的做法）。
- 用 `test.dir` 限定搜尋的根目錄，例如 `dir: 'src'`。

如果你自己改寫 `exclude`，要注意它是「取代」而不是「附加」預設值；想保留預設再加新的，用 `configDefaults.exclude` 展開：

```ts vite.config.ts（節錄）
import { configDefaults, defineConfig } from 'vitest/config';

// 在 test 欄位裡
exclude: [...configDefaults.exclude, 'src/legacy/**'],
```

另外，`exclude` 只管「哪些檔案是測試」，不影響覆蓋率要不要計入哪些檔案；覆蓋率有自己的 `coverage.exclude`，後面會談。

## globals 與 types

上面的測試檔開頭有 `import { describe, expect, it } from 'vitest'`。Jest 時代你不必寫這行，因為 `describe`、`it`、`expect` 是全域的。Vitest 預設不開全域，官方文件的理由是明確（explicitness）。可以用 `test.globals: true` 打開：

```ts vite.config.ts（節錄）
test: {
  globals: true,
},
```

但打開只是執行期有了全域變數，TypeScript 還不認得。要在 `tsconfig` 的 `types` 加上 `vitest/globals`：

```json tsconfig.app.json（節錄）
{
  "compilerOptions": {
    "types": ["vite/client", "vitest/globals"]
  }
}
```

這裡要留意 `types` 的意義：只要你寫了 `types`，TypeScript 就只自動載入列出來的型別套件；create-vite 模板原本只有 `["vite/client"]`，所以要連同原有的一起寫。官方文件還提到：如果你自訂過 `typeRoots`，要把 `./node_modules` 加回去，才找得到 `vitest/globals`。

兩種風格怎麼選：

- 明確匯入（預設）→ 每個測試檔看得出 `describe`、`expect` 從哪來，不必改 `tsconfig`，也不會和別的工具的全域型別（例如同專案另有 Cypress、Jest 型別）打架。代價是每個檔案多一行匯入。
- `globals: true` → 少一行匯入，貼近 Jest 習慣；代價是全域型別與 `tsconfig` 設定。如果專案是從 Jest 搬過來，大量測試檔不想改，打開它是合理的過渡。

OrderDesk 選明確匯入。這個選擇有一個連帶影響，下一節會用到：Testing Library 的「自動清理」只在測試框架有全域的 `afterEach` 時才會自己註冊。

## setupFiles 與 jest-dom

元件測試有兩件事每個檔案都要做：每個測試結束後清掉 DOM，以及讓 `expect` 認得 `toBeInTheDocument()` 這類 DOM 斷言。這種每個測試檔都要先跑的程式碼，放進 `setupFiles`。官方文件的說明是：setup 檔案會在「每個測試檔」之前、於同一個行程執行；它的匯出會被忽略；修改 setup 檔案會讓所有測試重跑。

```ts src/test/setup.ts
// 註冊 toBeInTheDocument、toHaveTextContent 等 DOM 斷言，並擴充 expect 的型別
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach } from 'vitest';

// React Testing Library 只有在偵測到全域 afterEach 時才會自動清理 DOM。
// 我們沒開 globals，所以手動註冊，否則上一個測試 render 的元件會留在 document 裡
afterEach(() => {
  cleanup();
});
```

少了 `cleanup()` 的症狀非常有辨識度：單獨跑每個測試都通過，整個檔案一起跑就失敗，錯誤是 `getByRole` 找到「多個」符合的元素（前面測試 render 的元件還在）。官方 Testing Library 文件針對 Vitest 給的兩條路就是：開 `globals: true`，或者像這樣在 setup 檔案手動呼叫 `cleanup`。

`@testing-library/jest-dom/vitest` 是 jest-dom 專門給 Vitest 的入口（套件的 `exports` 有 `./vitest`）；這個 `import` 會同時註冊匯出的斷言與型別。因為 setup 檔放在 `src/test/` 底下，已在 `tsconfig.app.json` 的 `include: ["src"]` 範圍內，型別擴充就會被整個專案看到。

## vi.stubEnv：測試依賴環境變數的程式

回到第二章的 `getApiBaseUrl` 與 `isExportEnabled`。它們讀 `import.meta.env`，測試要能指定「這次的值是什麼」：

```ts src/lib/env.test.ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import { getApiBaseUrl, isExportEnabled } from '@/lib/env';

afterEach(() => {
  // 還原所有用 vi.stubEnv 改過的值，避免影響下一個測試
  vi.unstubAllEnvs();
});

describe('getApiBaseUrl', () => {
  it('去掉結尾斜線', () => {
    vi.stubEnv('VITE_API_BASE_URL', 'https://api.orderdesk.test/v1/');
    expect(getApiBaseUrl()).toBe('https://api.orderdesk.test/v1');
  });

  it('沒有設定時丟出可讀的錯誤', () => {
    // 傳 undefined 會把變數從 process.env 與 import.meta.env 移除
    vi.stubEnv('VITE_API_BASE_URL', undefined);
    expect(() => getApiBaseUrl()).toThrow('缺少 VITE_API_BASE_URL');
  });
});

describe('isExportEnabled', () => {
  it('只有字串 true 才算開啟', () => {
    vi.stubEnv('VITE_ENABLE_EXPORT', 'true');
    expect(isExportEnabled()).toBe(true);

    vi.stubEnv('VITE_ENABLE_EXPORT', 'false');
    expect(isExportEnabled()).toBe(false);
  });
});
```

`vi.stubEnv(name, value)` 同時改 `process.env` 與 `import.meta.env`；`vi.unstubAllEnvs()` 把所有用 `stubEnv` 改過的值還原成第一次 stub 之前的樣子。官方文件特別提醒：直接指定 `import.meta.env.MODE = 'test'` 雖然也能改，但 `unstubAllEnvs` 還原不了它，所以改環境變數一律走 `stubEnv`。

想省掉每個檔案的 `afterEach`，可以在設定裡打開 `unstubEnvs: true`（預設 `false`），Vitest 會在每個測試前自動還原。但文件也警告：搭配並行（concurrent）的非同步測試時，一個測試結束的還原可能蓋掉另一個還在跑的測試的值。OrderDesk 的測試不並行，兩種都可以；養成明確 `afterEach` 的習慣最不容易出事。

這一節也順便驗證了一件事：`getApiBaseUrl` 刻意「每次呼叫才讀 `import.meta.env`」，而不是在模組載入時把值存進常數。若寫成模組頂層的 `const BASE = import.meta.env.VITE_API_BASE_URL`，值在第一次 `import` 就固定了，之後 `stubEnv` 改不到它，除非用 `vi.resetModules()` 重新載入模組。「測試容易嗎」常常能反過來指出程式該怎麼寫。

# jsdom、happy-dom 與 Testing Library

這一章測 React 元件。重點有三個：測試環境（jsdom 或 happy-dom）提供了什麼、沒提供什麼；Testing Library 的查詢為什麼有優先序；以及非同步畫面要怎麼等。範例沿用 OrderDesk，先把元件的完整程式碼列出來，因為後面每個測試都要對照它。

## OrderDesk 的元件與資料層

訂單的型別與標籤文字：

```ts src/types/order.ts
export type PaymentStatus = 'pending' | 'paid' | 'shipped';

export interface Order {
  id: string;
  customer: string;
  total: number;
  status: PaymentStatus;
}
```

單張訂單卡片：付款完成（`paid`）才有「標記出貨」按鈕，按鈕的無障礙名稱含訂單編號，讓同一頁的多顆按鈕可以被區分。

```tsx src/components/OrderCard.tsx
import { formatPrice } from '@/lib/money';
import type { Order, PaymentStatus } from '@/types/order';

const STATUS_LABEL: Record<PaymentStatus, string> = {
  pending: '待付款',
  paid: '待出貨',
  shipped: '已出貨',
};

interface OrderCardProps {
  order: Order;
  onMarkShipped: (id: string) => void;
}

export function OrderCard({ order, onMarkShipped }: OrderCardProps) {
  return (
    <article aria-label={`訂單 ${order.id}`}>
      <h3>{order.customer}</h3>
      <p>{formatPrice(order.total)}</p>
      <p>{STATUS_LABEL[order.status]}</p>
      {order.status === 'paid' && (
        <button
          type="button"
          aria-label={`標記訂單 ${order.id} 出貨`}
          onClick={() => onMarkShipped(order.id)}
        >
          標記出貨
        </button>
      )}
    </article>
  );
}
```

訂單列表：用客戶名稱搜尋，找不到時顯示提示。

```tsx src/components/OrderList.tsx
import { useState } from 'react';
import { OrderCard } from '@/components/OrderCard';
import type { Order } from '@/types/order';

interface OrderListProps {
  orders: Order[];
  onMarkShipped: (id: string) => void;
}

export function OrderList({ orders, onMarkShipped }: OrderListProps) {
  const [keyword, setKeyword] = useState('');
  const visible = orders.filter((order) => order.customer.includes(keyword.trim()));

  return (
    <section aria-labelledby="order-heading">
      <h2 id="order-heading">訂單列表</h2>
      <label htmlFor="order-keyword">搜尋客戶</label>
      <input
        id="order-keyword"
        type="search"
        value={keyword}
        onChange={(event) => setKeyword(event.target.value)}
      />
      {visible.length === 0 ? (
        <p role="status">找不到符合的訂單</p>
      ) : (
        <ul>
          {visible.map((order) => (
            <li key={order.id}>
              <OrderCard order={order} onMarkShipped={onMarkShipped} />
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

資料層與容器元件：`fetchOrders` 讀第二章的環境變數；`OrderBoard` 負責載入、錯誤與標記出貨後的狀態更新。

```ts src/api/orders.ts
import { getApiBaseUrl } from '@/lib/env';
import type { Order } from '@/types/order';

export async function fetchOrders(signal?: AbortSignal): Promise<Order[]> {
  const response = await fetch(`${getApiBaseUrl()}/orders`, { signal });
  if (!response.ok) {
    throw new Error(`訂單 API 回應 ${response.status}`);
  }
  return (await response.json()) as Order[];
}
```

```tsx src/components/OrderBoard.tsx
import { useEffect, useState } from 'react';
import { fetchOrders } from '@/api/orders';
import { OrderList } from '@/components/OrderList';
import type { Order } from '@/types/order';

export function OrderBoard() {
  const [orders, setOrders] = useState<Order[] | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    fetchOrders(controller.signal)
      .then(setOrders)
      .catch((cause: unknown) => {
        // 元件卸載時取消的請求不算錯誤
        if (controller.signal.aborted) return;
        setError(cause instanceof Error ? cause.message : '載入失敗');
      });
    return () => controller.abort();
  }, []);

  function markShipped(id: string) {
    setOrders((current) =>
      current
        ? current.map((order) =>
            order.id === id ? { ...order, status: 'shipped' as const } : order,
          )
        : current,
    );
  }

  if (error) return <p role="alert">{error}</p>;
  if (!orders) return <p role="status">載入中…</p>;
  return <OrderList orders={orders} onMarkShipped={markShipped} />;
}
```

入口檔把標題交給環境變數：

```tsx src/App.tsx
import { OrderBoard } from '@/components/OrderBoard';

export function App() {
  return (
    <main>
      <h1>{import.meta.env.VITE_APP_TITLE}</h1>
      <OrderBoard />
    </main>
  );
}
```

```tsx src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { App } from '@/App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

## jsdom 與 happy-dom：測試環境是什麼

Vitest 預設的 `environment` 是 `node`，沒有 `document`、`window`。元件測試要有 DOM，就得指定環境。官方文件列出四個值：`node`、`jsdom`、`happy-dom`、`edge-runtime`，網頁應用用 jsdom 或 happy-dom。

它們的本質是「用 JavaScript 在 Node 裡模擬一個瀏覽器的 DOM 與一部分 Web API」。你的測試與元件程式碼跑在 Node 行程，`document.createElement` 建出來的是模擬物件，不是真正的瀏覽器 DOM。兩者的取捨：

- jsdom：歷史最久、功能較完整，是 Testing Library 生態預設假設的環境。
- happy-dom：官方文件的說法是「被認為比 jsdom 快」，但「缺少一些 API」。
- 兩者都沒有排版引擎：沒有真正的版面計算，所以 `getBoundingClientRect()` 這類依賴版面的值多半是 0；`IntersectionObserver`、`ResizeObserver`、`matchMedia` 這類偏瀏覽器的 API，在 jsdom 裡也需要你自己提供替身（以各套件文件為準）。

指定的方式有三種，層級不同：

```ts vite.config.ts（節錄）
// 一、全域：所有測試檔都用 jsdom
test: {
  environment: 'jsdom',
},
```

```tsx src/components/OrderList.happy.test.tsx（節錄）
// 二、單檔：在檔案最上方用註解覆寫，其他檔案不受影響
// @vitest-environment happy-dom
```

三、用 `projects` 依檔案類型分組，第六章會用到。

選哪一個？條件式的結論是：預設用 jsdom；如果測試套件很大、啟動與執行時間成為負擔，而你確認測試用到的 API happy-dom 都有，才換 happy-dom，換之前先拿一組代表性的測試兩邊都跑一次。不要期待它們任何一個等同瀏覽器：樣式、版面、焦點、真實事件模型的差異，jsdom 與 happy-dom 都會有落差，這正是第六章 Browser Mode 的存在理由。

還有一個預設行為影響樣式相關的測試：官方的 `css` 設定預設不處理 CSS（`css.include` 預設為空陣列），被排除的 CSS 檔案會被換成空字串，CSS Modules 則回傳一個 proxy，執行期不會壞但拿不到真正的類別規則。所以用 `toBeVisible()` 這類依賴樣式的斷言時，要留意 jsdom 看不到來自樣式表的 `display: none`；需要真實樣式的測試，改用 Browser Mode。

## 查詢優先序：getByRole 為什麼排第一

Testing Library 的核心主張是：測試應該長得像使用者操作畫面的方式。所以它的查詢有官方訂出的優先序，從上往下，越上面越該優先使用：

- `getByRole`：查詢無障礙樹（accessibility tree）裡的元素，官方說這是「幾乎所有情況的首選」。
- `getByLabelText`：表單欄位，對應使用者靠標籤文字找輸入框。
- `getByPlaceholderText`：只有在沒有 label 時才用，因為 placeholder 不能取代 label。
- `getByText`：不可互動的元素（`div`、`span`、`p`）。
- `getByDisplayValue`：目前有值的表單欄位。
- `getByAltText`：有 `alt` 的元素，例如圖片。
- `getByTitle`：最不可靠的語意查詢，螢幕閱讀器不一定會念 `title`。
- `getByTestId`：最後手段，只在 role 與文字都不適用時才用。

用 OrderDesk 的「標記訂單 A-1001 出貨」按鈕對照三種寫法：

```tsx src/components/OrderList.query-demo.test.tsx
import { render, screen } from '@testing-library/react';
import { expect, it } from 'vitest';
import { OrderList } from '@/components/OrderList';

const orders = [{ id: 'A-1001', customer: '林小雅', total: 1280, status: 'paid' as const }];

it('用角色加無障礙名稱查到出貨按鈕', () => {
  render(<OrderList orders={orders} onMarkShipped={() => undefined} />);

  // 錯：綁在標籤名稱與巢狀位置，重構結構就壞，也看不出這顆按鈕是什麼
  // container.querySelector('ul li article button')

  // 勉強：要先在元件上加 data-testid 才查得到。使用者與螢幕閱讀器看不到它，
  // 就算按鈕的無障礙名稱被改壞，這種查法的測試仍然會通過
  // screen.getByTestId('ship-A-1001')

  // 對：用角色加無障礙名稱查。查得到，代表螢幕閱讀器使用者也找得到這顆按鈕
  expect(screen.getByRole('button', { name: '標記訂單 A-1001 出貨' })).toBeInTheDocument();
});
```

這個差異的核心是「測試失敗時代表什麼」。`getByRole` 找不到，意味著對使用者來說這顆按鈕不存在或沒有名字（例如忘了寫文字、`aria-label` 寫錯、被 `hidden` 隱藏）；`querySelector` 與 `getByTestId` 找得到，只代表那串結構或屬性還在。前者的失敗是有意義的產品缺陷。

`name` 選項過濾的是「無障礙名稱」：`getByRole('button', { name: /出貨/ })` 會比對 `aria-label`、內文、`<label>` 等組合出來的名稱；可以用字串（預設要求整串相符）或正規表示式。

查詢還有三種前綴，行為不同，是新手最容易選錯的地方：

- `getBy...`：找不到或找到多個都丟錯，不會重試。用在「這個元素現在應該在」。
- `queryBy...`：找不到回傳 `null`，找到多個丟錯。用在斷言「不存在」。
- `findBy...`：回傳 Promise，會重試直到找到，預設逾時 1000 毫秒。用在「等它出現」。

另外有 `getAllBy`／`queryAllBy`／`findAllBy` 系列回傳陣列。斷言「不存在」一定要用 `queryBy`，因為 `getBy` 在找不到時會先丟錯，測試根本走不到你的斷言。

接著寫列表元件的測試，這是第一組完整的元件測試：

```tsx src/components/OrderList.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { OrderList } from '@/components/OrderList';
import type { Order } from '@/types/order';

const orders: Order[] = [
  { id: 'A-1001', customer: '林小雅', total: 1280, status: 'paid' },
  { id: 'A-1002', customer: '陳大文', total: 560, status: 'pending' },
  { id: 'A-1003', customer: '林志明', total: 3200, status: 'paid' },
];

describe('OrderList', () => {
  it('列出所有訂單，金額用新台幣格式', () => {
    render(<OrderList orders={orders} onMarkShipped={vi.fn()} />);

    expect(screen.getAllByRole('listitem')).toHaveLength(3);
    expect(screen.getByText('$1,280')).toBeInTheDocument();
  });

  it('只有付款完成的訂單有標記出貨按鈕', () => {
    render(<OrderList orders={orders} onMarkShipped={vi.fn()} />);

    expect(screen.getByRole('button', { name: '標記訂單 A-1001 出貨' })).toBeInTheDocument();
    // 斷言「不存在」要用 queryBy，getBy 會在找不到時先丟錯
    expect(screen.queryByRole('button', { name: /A-1002/ })).not.toBeInTheDocument();
  });

  it('點標記出貨會用訂單編號呼叫 onMarkShipped', async () => {
    const user = userEvent.setup();
    const onMarkShipped = vi.fn();
    render(<OrderList orders={orders} onMarkShipped={onMarkShipped} />);

    await user.click(screen.getByRole('button', { name: '標記訂單 A-1003 出貨' }));

    expect(onMarkShipped).toHaveBeenCalledTimes(1);
    expect(onMarkShipped).toHaveBeenCalledWith('A-1003');
  });

  it('依客戶名稱搜尋，過濾後剩兩張', async () => {
    const user = userEvent.setup();
    render(<OrderList orders={orders} onMarkShipped={vi.fn()} />);

    await user.type(screen.getByLabelText('搜尋客戶'), '林');

    expect(screen.getAllByRole('listitem')).toHaveLength(2);
  });

  it('找不到時顯示提示並隱藏列表', async () => {
    const user = userEvent.setup();
    render(<OrderList orders={orders} onMarkShipped={vi.fn()} />);

    await user.type(screen.getByLabelText('搜尋客戶'), '王');

    expect(screen.getByRole('status')).toHaveTextContent('找不到符合的訂單');
    expect(screen.queryByRole('list')).not.toBeInTheDocument();
  });
});
```

逐項解析，這五個測試涵蓋了查詢的主要用法：

- 第一個測試用 `getAllByRole('listitem')` 數有幾張卡片；`<li>` 的隱含角色就是 `listitem`。`getByText('$1,280')` 要求元素的文字內容整串相符，所以 `OrderCard` 才把金額單獨放在一個 `<p>` 裡。
- 第二個測試示範 `queryByRole` 配 `.not.toBeInTheDocument()`；`/A-1002/` 用正規表示式比對名稱，因為這顆按鈕根本不該存在，只要名稱含編號的按鈕都不該有。
- 第三個測試同時涉及 `userEvent` 與 mock 函式：`vi.fn()` 建立可被追蹤的替身函式，`toHaveBeenCalledWith('A-1003')` 斷言參數。
- 最後兩個用 `getByLabelText('搜尋客戶')` 查輸入框：這個查法同時驗證了 `<label htmlFor>` 與 `<input id>` 的關聯真的存在，標籤沒綁好就查不到，這是無障礙與測試的一舉兩得。
- 找不到訂單時，`getByRole('status')` 對應 `<p role="status">`，`toHaveTextContent` 來自 jest-dom。

## user-event 與 fireEvent

最後兩個搜尋測試用的是 `userEvent.type`，而不是直接改輸入框的值。`@testing-library/react` 也匯出 `fireEvent`，兩者的差別在於「發出多少事件」：

- `fireEvent.change(input, { target: { value: '林' } })`：只發出一個 `change` 事件，直接把值設成目標值。它沒有模擬「使用者按了鍵」這件事。
- `userEvent.type(input, '林')`：模擬真實的互動順序（`keydown`、`keypress`、`input`、`keyup`，以及焦點、游標），元件上的 `onKeyDown`、`onChange` 都會像真的一樣依序觸發。

```tsx src/components/OrderList.events.test.tsx（節錄）
// 勉強：能讓測試通過，但略過了焦點與按鍵事件
fireEvent.change(screen.getByLabelText('搜尋客戶'), { target: { value: '林' } });

// 對：從使用者的角度操作，也能抓到「按鍵事件處理壞掉」這類問題
await userEvent.type(screen.getByLabelText('搜尋客戶'), '林');
```

user-event 的使用規則有三條：

- 每個測試用 `userEvent.setup()` 建立一個實例，然後呼叫實例上的方法。官方文件說同一實例上的方法共享一個輸入裝置狀態（例如目前按住了哪些修飾鍵）；直接呼叫預設匯出的方法其實會在內部呼叫 `setup`，適合簡單情境，但官方推薦用實例。
- 所有互動方法都回傳 Promise，必須 `await`。忘了 `await`，斷言會在互動完成前就執行，測試時過時不過，是典型的不穩定測試。
- 使用 Vitest 的假計時器（`vi.useFakeTimers()`）時，user-event 內部的等待會被凍住，需要依 user-event 文件的 `advanceTimers` 選項把計時器推進方式交給它；細節以 user-event 官方文件為準。

## 非同步畫面：findBy 與 fetch 的替身

`OrderBoard` 載入資料後才顯示列表。測試的難點是：fetch 是非同步的，畫面更新不在你呼叫 `render` 的同一個瞬間。這裡有兩個決定：怎麼取代真實的網路請求，以及怎麼等畫面。

網路請求用 `vi.stubGlobal('fetch', ...)` 換成替身；測試完用 `vi.unstubAllGlobals()` 還原。環境變數則像上一章，用 `vi.stubEnv` 指定 API 網址：

```tsx src/components/OrderBoard.test.tsx
import { render, screen, within } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { OrderBoard } from '@/components/OrderBoard';
import type { Order } from '@/types/order';

const orders: Order[] = [
  { id: 'A-1001', customer: '林小雅', total: 1280, status: 'paid' },
  { id: 'A-1002', customer: '陳大文', total: 560, status: 'pending' },
];

const fetchMock = vi.fn<typeof fetch>();

beforeEach(() => {
  vi.stubEnv('VITE_API_BASE_URL', 'https://api.orderdesk.test/v1');
  vi.stubGlobal('fetch', fetchMock);
});

afterEach(() => {
  fetchMock.mockReset();
  vi.unstubAllEnvs();
  vi.unstubAllGlobals();
});

describe('OrderBoard', () => {
  it('先顯示載入中，資料回來後列出訂單', async () => {
    fetchMock.mockResolvedValue({
      ok: true,
      status: 200,
      json: async () => orders,
    } as Response);
    render(<OrderBoard />);

    // 載入中：同步查得到
    expect(screen.getByRole('status')).toHaveTextContent('載入中');

    // findBy 會重試到出現為止（預設最多 1000 毫秒）
    expect(await screen.findByRole('list')).toBeInTheDocument();
    expect(fetchMock).toHaveBeenCalledWith(
      'https://api.orderdesk.test/v1/orders',
      expect.objectContaining({ signal: expect.any(AbortSignal) }),
    );
  });

  it('API 失敗時顯示錯誤訊息', async () => {
    fetchMock.mockResolvedValue({ ok: false, status: 500 } as Response);
    render(<OrderBoard />);

    expect(await screen.findByRole('alert')).toHaveTextContent('訂單 API 回應 500');
  });

  it('標記出貨後，該張訂單變成已出貨且按鈕消失', async () => {
    const user = userEvent.setup();
    fetchMock.mockResolvedValue({
      ok: true,
      status: 200,
      json: async () => orders,
    } as Response);
    render(<OrderBoard />);

    await user.click(await screen.findByRole('button', { name: '標記訂單 A-1001 出貨' }));

    const card = screen.getByRole('article', { name: '訂單 A-1001' });
    expect(within(card).getByText('已出貨')).toBeInTheDocument();
    expect(screen.queryByRole('button', { name: '標記訂單 A-1001 出貨' })).not.toBeInTheDocument();
  });
});
```

解析：

- `vi.fn<typeof fetch>()` 讓替身帶著 `fetch` 的型別，`mockResolvedValue` 才會檢查你回傳的形狀；測試只需要 `ok`、`status`、`json`，所以用 `as Response` 斷言成完整型別。
- 第一個測試在 `render` 之後立刻用 `getByRole('status')` 查「載入中」，這是同步的，因為第一次渲染就是載入狀態；接著用 `await findByRole('list')` 等列表出現。`findBy` 是 `getBy` 加上輪詢，等的是「畫面上出現符合的元素」，不是固定的睡眠時間，所以比 `setTimeout` 穩定，也比較快。
- 第二個測試反過來驗證失敗路徑：`fetchOrders` 在 `response.ok` 為 `false` 時丟出錯誤，`OrderBoard` 把訊息放進 `role="alert"` 的元素。`getApiBaseUrl` 如果忘了在 `beforeEach` 做 `stubEnv`，這個錯誤訊息會變成「缺少 VITE_API_BASE_URL」，測試就會因為訊息對不上而失敗，這也是「讓測試自己交代前提」的好處。
- 第三個測試用 `within(card)` 把查詢限縮在某一張卡片內，驗證「已出貨」只出現在該卡片。`getByRole('article', { name })` 能查到是因為 `OrderCard` 的 `<article>` 有 `aria-label`。

React 元件在更新狀態時，Testing Library 會把渲染與互動包在 React 的 `act` 裡，保證狀態更新與 DOM 同步完成。常見的警告「not wrapped in act(...)」，通常來自你在測試之外觸發了非同步的狀態更新，而測試沒等它（例如沒有 `await findBy...`）就結束了。修正方向是等到畫面出現預期的結果，而不是加延遲。

小結這一章的規則，作為寫元件測試的檢查表：

- 先用 `getByRole` 加 `name`，不行再依序往 `getByLabelText`、`getByText`、`getByTestId` 退。
- 斷言存在用 `getBy`，斷言不存在用 `queryBy`，等待出現用 `findBy`。
- 互動用 `userEvent.setup()` 的實例，每個互動都 `await`。
- 網路與環境變數是測試的輸入：用 `vi.stubGlobal`、`vi.stubEnv` 明確指定，並在每個測試後還原。

# 覆蓋率與 Browser Mode

前兩章的測試都跑在 Node 裡，靠 jsdom 假裝成瀏覽器。這一章處理兩個互相有關的問題：怎麼知道測試碰到了多少程式碼（覆蓋率），以及模擬的環境不夠真的時候，怎麼改成在真正的瀏覽器裡跑（Browser Mode）。先談覆蓋率，是因為它既能指出沒被測到的地方，也最容易被誤用成目標。

## 覆蓋率：v8 與 istanbul

覆蓋率（coverage）回答的是「測試執行時，哪些程式碼被執行到」。Vitest 提供兩種提供者（provider），用 `test.coverage.provider` 選擇：

- `v8`（預設）：直接使用 V8 引擎原生的覆蓋率資料，不需要事先對原始碼插樁，速度較快、記憶體較少。官方文件的限制是它不支援 Firefox、Bun 與 Cloudflare Workers 這類非 V8 的執行環境；也提到當載入大量不同模組時，V8 無法限定只收集特定模組，可能反而比 istanbul 慢。官方文件寫明，v8 的準確度自 Vitest 3.2.0 起與 istanbul 對齊。
- `istanbul`：在測試執行前先對原始碼插樁（instrument）來計數，能在任何 JavaScript 執行環境運作，代價是較慢、較耗記憶體。

多數 Vite 專案用預設的 v8 就好。安裝對應套件時，版本必須與 `vitest` 完全一致（peer dependency 就是釘死同一個版本）：

```bash
pnpm add -D @vitest/coverage-v8@4.1.12
```

在設定檔加上 `coverage` 欄位。`coverage` 屬於只能寫在最上層（根設定）的選項，不能寫在 `projects` 的單一專案裡：

```ts vite.config.ts（節錄）
test: {
  coverage: {
    provider: 'v8',
    // 要明確列出「應該被涵蓋的程式」，沒被任何測試載入的檔案才會出現在報告裡
    include: ['src/**/*.{ts,tsx}'],
    exclude: [
      'src/main.tsx',
      'src/env.d.ts',
      'src/test/**',
      'src/**/*.test.{ts,tsx}',
    ],
    reporter: ['text', 'html'],
  },
},
```

```json package.json（節錄）
{
  "scripts": {
    "coverage": "vitest run --coverage"
  }
}
```

跑完之後，終端機會印出文字報告，並在 `coverage/`（預設的 `reportsDirectory`）產生 HTML 報告；用瀏覽器打開 `coverage/index.html`，可以逐檔看到哪幾行沒被執行。文字報告的欄位是：

- Stmts（statements，陳述式）：被執行到的陳述式比例。
- Branch（分支）：`if`／三元運算子／`&&` 等分支的哪一邊被走過。
- Funcs（函式）：有被呼叫過的函式比例。
- Lines（行數）：有被執行到的行數比例。
- Uncovered Line #s：沒被執行的行號。

其中分支覆蓋率最有資訊量。例如 `OrderCard` 裡 `order.status === 'paid' && (<button …>)` 這一個運算式有兩個分支：付款完成（顯示按鈕）、其他狀態（不顯示）。只測「paid」的資料，行數覆蓋率可能已經是 100%，分支卻只有一半。

`include` 那一行為什麼重要，要回到 Vitest 4 的變更：舊版有一個 `coverage.all`，預設會把所有符合的原始檔都列入報告（即使沒被載入），4.0 把它移除了。現在預設只有「測試執行期間被載入的檔案」才會出現在報告裡。後果是：

```ts src/lib/csv.ts
// 還沒有任何測試，也沒被任何已測試的檔案匯入
export function toCsv(rows: string[][]): string {
  return rows.map((row) => row.join(',')).join('\n');
}
```

如果沒設 `include`，`csv.ts` 根本不會出現在報告裡，整體覆蓋率看起來很漂亮，但那是因為這個檔案「不存在於分母」。設了 `include`，它就會以 0% 現身。結論：用 v4 看覆蓋率，一定要自己寫 `coverage.include`。

`exclude` 與測試檔案的 `exclude` 是兩個獨立的設定：官方文件特別說測試檔的 `exclude` 不影響覆蓋率，要排除覆蓋率的檔案用 `coverage.exclude`。

## 門檻與覆蓋率的限制

可以設門檻（thresholds），低於門檻時 `vitest run --coverage` 以非 0 結束碼失敗，CI 就會擋下來：

```ts vite.config.ts（節錄）
coverage: {
  provider: 'v8',
  include: ['src/**/*.{ts,tsx}'],
  thresholds: {
    lines: 80,
    functions: 80,
    branches: 70,
    statements: 80,
  },
},
```

門檻的用途是「防止倒退」，不是「證明品質」。覆蓋率只量得到程式有沒有被執行，量不到有沒有被驗證。下面這個測試讓 `formatPrice` 的覆蓋率達到 100%，卻什麼都沒驗證：

```ts src/lib/money.weak.test.ts
import { it } from 'vitest';
import { formatPrice } from '@/lib/money';

// 錯：呼叫了，但沒有斷言。把 formatPrice 改成回傳空字串，這個測試依然通過
it('呼叫 formatPrice', () => {
  formatPrice(1280);
});
```

這就是為什麼第四章的測試都用具體的期望值寫斷言。實務上的用法是：把門檻設在目前的水準附近（例如 80%），避免新程式沒人測；然後看 HTML 報告中紅色的分支，問自己「這個分支壞了，哪個測試會失敗？」答不出來的地方才補測試。

還有兩個細節：

- 忽略提示（ignore hints）：不想計入的程式碼可以用註解標記，v8 的寫法是 `/* v8 ignore next -- @preserve */`、`/* v8 ignore file -- @preserve */`；istanbul 的是 `/* istanbul ignore if -- @preserve */`。`@preserve` 的用意是，轉譯器通常會移除一般註解，要加上它提示留下。官方也警告這類註解可能被帶進正式建置的輸出，不要濫用。
- 讓覆蓋率只量單元層級的測試：覆蓋率計算和 Browser Mode 搭配時有額外限制（以官方文件為準），所以本篇的 `coverage` 指令在後面會限定只跑 `unit` 這個專案。

## Browser Mode：在真正的瀏覽器裡跑測試

jsdom 與 happy-dom 的共同限制，在前一章已經列過：沒有真正的版面、樣式不處理、事件由函式庫「模擬」而不是瀏覽器產生。官方 Browser Mode 文件的動機說明是：模擬環境可能出現「與真實環境不一致」的誤判，要最高信心就該在真實瀏覽器裡測。

Vitest 4.0 把 Browser Mode 的 `experimental` 標籤移除，官方發布說明的用語是穩定（stable），並因此調整了公開 API。對你最重要的改變有三個：

- 提供者（provider）是獨立套件：`@vitest/browser-playwright`、`@vitest/browser-webdriverio`、`@vitest/browser-preview`。設定時 `provider` 不再是字串，而是呼叫套件匯出的函式，例如 `playwright()`。
- `preview` 不再是預設提供者。官方說明 `preview` 用模擬事件、只適合看看測試長什麼樣，CI 與正式使用請用 Playwright 或 WebdriverIO。
- 舊的 `@vitest/browser` 套件不必另外裝；原本從 `@vitest/browser/context` 匯入的東西改成從 `vitest/browser` 匯入。

安裝（提供者是 Playwright 的話）：

```bash
pnpm add -D @vitest/browser-playwright vitest-browser-react
pnpm exec vitest init browser
```

`vitest init browser` 是官方文件列出的互動式初始化，它會安裝缺少的相依套件並產生瀏覽器設定；瀏覽器執行檔本身的安裝，以 Playwright 官方文件與初始化的提示為準。`vitest-browser-react` 是官方提供的 React 渲染輔助，需要 Vitest 4.0 以上。

要同時保留 jsdom 的單元測試與 Browser Mode 的測試，用 `projects` 把它們分成兩組。官方文件特別提醒 Vitest 4 的預設：專案不會繼承根設定的任何選項，必須寫 `extends: true` 才會繼承外層的 `plugins`、`resolve` 這些，所以這裡每個專案都要寫。下面是 OrderDesk 最終的 `vite.config.ts`：

```ts vite.config.ts
import react from '@vitejs/plugin-react';
import { playwright } from '@vitest/browser-playwright';
import { loadEnv } from 'vite';
import { configDefaults, defineConfig } from 'vitest/config';

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '');

  return {
    plugins: [react()],
    resolve: {
      tsconfigPaths: true,
    },
    server: {
      proxy: {
        '/api': {
          target: env.API_PROXY_TARGET ?? 'http://localhost:3000',
          changeOrigin: true,
          rewrite: (path) => path.replace(/^\/api/, ''),
        },
      },
    },
    test: {
      // 覆蓋率只能設在根設定
      coverage: {
        provider: 'v8',
        include: ['src/**/*.{ts,tsx}'],
        exclude: [
          'src/main.tsx',
          'src/env.d.ts',
          'src/test/**',
          'src/**/*.test.{ts,tsx}',
        ],
        reporter: ['text', 'html'],
      },
      projects: [
        {
          // 單元與元件測試：Node + jsdom
          extends: true,
          test: {
            name: 'unit',
            environment: 'jsdom',
            setupFiles: ['./src/test/setup.ts'],
            include: ['src/**/*.test.{ts,tsx}'],
            exclude: [...configDefaults.exclude, 'src/**/*.browser.test.tsx'],
          },
        },
        {
          // 需要真實瀏覽器的測試：Chromium
          extends: true,
          test: {
            name: 'browser',
            include: ['src/**/*.browser.test.tsx'],
            browser: {
              enabled: true,
              provider: playwright(),
              instances: [{ browser: 'chromium' }],
            },
          },
        },
      ],
    },
  };
});
```

兩個檔名規則是重點：`*.browser.test.tsx` 同時符合 `*.test.tsx`，所以 `unit` 專案要用 `exclude` 把它排除；不然同一支測試會被兩個專案各跑一次，其中一個因為沒有瀏覽器而失敗。`browser` 專案沒有 `setupFiles`，因為 `cleanup` 與 jest-dom 都屬於 jsdom 那一套，Browser Mode 有自己的渲染與斷言。

`headless`（無頭）在 CI 中預設啟用（預設值是 `process.env.CI`），本機沒設的話會開出一個瀏覽器視窗，可用 `--browser.headless` 切換。

現在寫一支同樣情境的 Browser Mode 測試。API 與 Testing Library 類似，但有兩個關鍵不同：查詢與互動都是對「locator」做的非同步操作，斷言用 `expect.element`。

```tsx src/components/OrderList.browser.test.tsx
import { expect, it, vi } from 'vitest';
import { render } from 'vitest-browser-react';
import { OrderList } from '@/components/OrderList';
import type { Order } from '@/types/order';

const orders: Order[] = [
  { id: 'A-1001', customer: '林小雅', total: 1280, status: 'paid' },
  { id: 'A-1002', customer: '陳大文', total: 560, status: 'pending' },
];

it('在真實瀏覽器裡搜尋與標記出貨', async () => {
  const onMarkShipped = vi.fn();
  // render 是非同步的，要 await；回傳的 screen 綁在這次渲染的容器上
  const screen = await render(<OrderList orders={orders} onMarkShipped={onMarkShipped} />);

  // 互動由瀏覽器真的產生事件（透過 Chrome DevTools Protocol 或 WebDriver）
  await screen.getByRole('button', { name: '標記訂單 A-1001 出貨' }).click();
  expect(onMarkShipped).toHaveBeenCalledWith('A-1001');

  await screen.getByLabelText('搜尋客戶').fill('王');
  // expect.element 會重試到條件成立（類似 findBy）
  await expect.element(screen.getByRole('status')).toHaveTextContent('找不到符合的訂單');
});
```

與前一章 jsdom 版的差別，逐條看：

- 渲染：`render` 來自 `vitest-browser-react`，不是 `@testing-library/react`；回傳的物件有 `getByRole`、`getByLabelText` 等 locator 方法，查詢語意（角色加名稱）一致，可以把前一章的查詢優先序直接帶過來。
- 互動：不用 `@testing-library/user-event`。官方文件的警告是，user-event 以模擬方式產生事件，而 Vitest 瀏覽器版本的互動透過 Chrome DevTools Protocol 或 WebDriver 讓瀏覽器真的產生事件。
- 斷言：`expect.element(locator)` 搭配 DOM 斷言，官方說明它背後是分叉自 `@testing-library/jest-dom` 的實作，所以斷言名稱（`toHaveTextContent`、`toBeVisible`…）你已經熟悉；而且它會自動重試，不必另外寫 `await findBy...`。
- 沒有 `cleanup`：每個測試的渲染會被 `vitest-browser-react` 管理。

真實瀏覽器多給了什麼？這些都是 jsdom 做不到的：

- 版面與樣式：真的載入 CSS，`toBeVisible()` 看的是瀏覽器計算後的結果；Vitest 4 還新增了 `toBeInViewport` 匹配器，檢查元素是否在可視範圍內。`test.css` 這個設定（預設不處理 CSS）只作用於 Node 環境的測試，Browser Mode 不受影響。
- 真實事件模型：焦點、捲動、指標事件由瀏覽器產生。
- 瀏覽器 API：`IntersectionObserver`、`ResizeObserver`、`matchMedia` 都是真的，不必寫替身。
- 視覺回歸：Vitest 4 新增 `toMatchScreenshot`，可以用截圖比對；也支援產生 Playwright trace（`--browser.trace=on`）。

Browser Mode 的限制也要知道：

- 阻塞式對話框（`alert`、`confirm`）會讓頁面卡住，所以 Vitest 預設替它們提供假實作；建議你在測試裡自己 mock。
- 瀏覽器裡的 ES 模組命名空間物件是唯讀的，`vi.spyOn(module, 'method')` 會丟錯；要改用 `vi.mock('./module', { spy: true })` 的形式。
- 每次要啟動瀏覽器，初始化比 jsdom 慢，CI 也要有瀏覽器執行檔。

## jsdom 與 Browser Mode 的取捨

兩者不是新舊關係，而是成本與可信度的交換。用 OrderDesk 的情境逐項判斷：

- 純函式（`formatPrice`、`getApiBaseUrl`）→ 用 Node 環境就夠，不需要 DOM，也最快。
- 元件邏輯（搜尋過濾、依狀態顯示按鈕、載入與錯誤狀態）→ jsdom 加 Testing Library。這些行為不依賴版面，跑起來快、不必準備瀏覽器，是測試金字塔的主體。
- 行為依賴真實瀏覽器（用 CSS 決定可見性、焦點管理、拖曳、`IntersectionObserver` 觸發的無限捲動、列印樣式）→ Browser Mode。
- 想在多個瀏覽器引擎各跑一次（Chromium、Firefox、WebKit）→ Browser Mode 的 `instances` 可以列多個；用 WebdriverIO 提供者則可用 Safari、Edge。
- 不要期待：Browser Mode 不是「把 jsdom 換成真的」就能直接替換。查詢方式雖類似，但互動是非同步 locator、渲染函式也不同，現有的 Testing Library 測試要改寫。
- 不要期待：Browser Mode 也不能取代整條使用者流程的測試；它仍是在一個測試頁面裡渲染單一元件。

實務上的比例是：絕大多數測試放在 jsdom，只有「jsdom 說謊」的少數元件放進 Browser Mode。判斷方式很簡單：當你發現測試需要大量替身來假裝瀏覽器 API（假的 `matchMedia`、假的 `ResizeObserver`），或者想斷言的是「畫面上看得到」而不是「DOM 裡存在」，就是該把那個測試搬過去的時候。

指令分開跑兩個專案，也可以一起跑：

```json package.json（節錄）
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:unit": "vitest run --project unit",
    "test:browser": "vitest run --project browser",
    "coverage": "vitest run --project unit --coverage"
  }
}
```

`--project <名稱>` 可以重複，也支援萬用字元與排除（`!pattern`）。

# 測試層級與版本

最後一章收尾兩件事：這些測試各自放在哪個層級、為什麼不是越多越好，以及本篇鎖定的版本在升級時會遇到什麼。

## 測什麼層級

把 OrderDesk 的測試依「速度、真實度、維護成本」排成一條線，就是選工具的依據：

{% mermaid graph LR %}
U["純函式與 hooks<br/>Node 環境<br/>最快、最不像真的"]
C["元件與互動<br/>jsdom + Testing Library<br/>快、貼近使用者操作"]
B["需要真實瀏覽器的元件<br/>Browser Mode<br/>較慢、版面與樣式真實"]
E["整條使用者流程<br/>跨頁面、跨服務<br/>最慢、最接近真實"]

U --> C --> B --> E

classDef fast fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef mid fill:#fff3cd,stroke:#664d03,color:#664d03
classDef slow fill:#f8d7da,stroke:#842029,color:#842029
class U,C fast
class B mid
class E slow
{% endmermaid %}

每一層的原則：

- 越往左越快、越穩定，數量應該越多；越往右越貼近真實，但越慢、越容易因環境而不穩，數量應該越少。
- 同一個行為只在最便宜且足以抓到問題的那一層測一次。搜尋過濾在 jsdom 測了，就不必再開瀏覽器測一遍。
- 測「使用者看得到與做得到的行為」，不測實作細節。這也是 Testing Library 查詢優先序的出發點：重構元件內部結構，測試不該壞。
- 每一層的失敗訊息要能指向原因：純函式測試失敗是邏輯錯，元件測試失敗是互動或畫面錯，Browser Mode 失敗多半是版面或真實瀏覽器的差異。

這些都是「元件與模組」層級；從使用者的角度走完登入、下單、付款整條流程的端對端測試，屬於另一套工具與取捨，請見 {% post_link playwright-1-66-e2e Playwright 端對端測試 %}。

## 版本與相容

本篇範例使用的版本與相容範圍，來自各套件在 npm 上的資料（撰寫時；請以你專案實際安裝的版本為準）：

- Vite 8.4.2：Node.js `^20.19.0 || >=22.12.0`；打包器是 Rolldown（相依 `~1.4.0`）。
- Vitest 4.1.12：peer 的 Vite 範圍是 `^6.0.0 || ^7.0.0 || ^8.0.0`；Node.js `^20.0.0 || ^22.0.0 || >=24.0.0`。
- `@vitejs/plugin-react` 6.3.1：peer 要求 `vite ^8.0.0`；Vite 7 以前的專案繼續用 v5（官方公告說 v5 在 Vite 8 上仍可運作）。
- `@testing-library/react` 16.3.3：支援 React 18 與 19，peer 需要 `@testing-library/dom ^10.0.0`；`@testing-library/user-event` 14.6.15；`@testing-library/jest-dom` 8.0.0（有 `./vitest` 入口）。
- jsdom 與 happy-dom：撰寫時 jsdom 最新版要求 Node 22.22.2 以上，happy-dom 最新版要求 Node 20 以上；裝不起來時，先確認 Node 版本。

從舊版升到這一組的專案，有兩批改變要對照。Vitest 3 升 4（官方遷移指南）：

- `coverage.all` 與 `coverage.extensions` 移除，要看到未被載入的檔案，必須寫 `coverage.include`（本篇已示範）。
- 預設 `exclude` 縮成只剩 `node_modules` 與 `.git`。
- `vi.restoreAllMocks` 只還原用 `vi.spyOn` 建立的 spy，不再重設 mock 的狀態；對 `new` 呼叫的 mock，實作必須是 `function` 或 `class`，用箭頭函式會丟 `is not a constructor`。
- Browser Mode 的提供者改成函式、`workspace` 改為 `projects`、`poolOptions` 移除（選項上移到最上層，`maxThreads` 與 `maxForks` 合併成 `maxWorkers`）。

Vite 7 升 8：選項改名與棄用（`rollupOptions` 到 `rolldownOptions`、`esbuild` 到 `oxc`）、CommonJS 預設匯入規則、預設瀏覽器目標提高，細節在第一章。

另外一個版本現況要提：撰寫時 npm 上的 Vitest `latest` 已是 5.x，`vitest.dev` 預設顯示的是 5.x 文件，而 4.x 文件在 `v4.vitest.dev`。如果你照著本篇的版本裝（`vitest@4`），查文件時要選對版本。5.x 的官方遷移指南列出的主要變動（本篇沒有用到，僅供你日後升級時對照）：

- 需要 Vite 6.4 以上與 Node.js 22.12 以上，Vite 成為 peer dependency，Yarn 使用者要自己加上 `vite`。
- `clearMocks` 預設改為 `true`（每個測試前清除 mock 的呼叫紀錄）。
- 沒放在檔案最上層的 `vi.mock`、`vi.unmock`、`vi.hoisted` 會丟錯。
- 沒有 `await` 的非同步斷言，會讓測試失敗，而不是只印警告。
- 瀏覽器端的 `locators.exact` 預設為 `true`；WebdriverIO 提供者移到社群組織維護。

升級到 5.x 時，把官方遷移指南從頭讀一遍，比逐項猜測更省時間。

# 瀏覽器支援

這篇的主題多數發生在 Node 與建置階段，但有兩處與瀏覽器直接相關：dev server 依賴瀏覽器的原生 ES Modules，build 輸出則依 `build.target` 決定要不要降級語法。

## dev server 與 build 的瀏覽器要求

dev server 把原始檔逐一用 `<script type="module">` 與動態匯入交給瀏覽器，所以瀏覽器必須支援原生 ES Modules 與動態 `import()`：

{% caniuse es6-module %}

{% caniuse es6-module-dynamic-import %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Guide/Modules %}{% endblockquote %}

build 的預設目標（Vite 8，Baseline Widely Available）是 Chrome 與 Edge 111、Firefox 114、Safari 16.4 以上。把 `build.target` 調到最低的 `es2015`，Vite 仍然要求瀏覽器支援原生 ESM 動態匯入與 `import.meta`（Chrome 64、Firefox 67、Safari 11.1、Edge 79 以上）。Vite 只轉換語法、不加 polyfill；要支援更舊的瀏覽器，用官方的 `@vitejs/plugin-legacy`。

{% blockquote Vite https://vite.dev/guide/build %}{% endblockquote %}

## Browser Mode 的瀏覽器要求

Browser Mode 自己也有瀏覽器要求：官方文件列出的測試頁面支援範圍是 Chrome 87、Firefox 78、Safari 15.4、Edge 88 以上，因為它用 `BroadcastChannel` 在 iframe 之間溝通；實際跑測試時用的瀏覽器版本，則由 Playwright 或 WebdriverIO 提供者決定。

# 專有名詞中英對照

## 專案起點：create-vite 與 Vite 的兩條管線

- 腳手架（scaffolding）
- 開發伺服器（dev server）
- 原生 ES 模組（native ES Modules, ESM）
- 依賴預打包（dependency pre-bundling）
- 熱模組替換（Hot Module Replacement, HMR）
- 快速重新整理（Fast Refresh）
- 打包（bundling）
- 搖樹優化（tree-shaking）
- 壓縮（minify）
- 建置目標（build target）
- 打包器（bundler）
- Rolldown（以 Rust 撰寫的打包器）
- Oxc（以 Rust 撰寫的 JavaScript 工具鏈）
- 相容層（compatibility layer）
- CommonJS 互通（CJS interop）

## 環境變數與模式

- 環境變數（environment variable）
- 模式（mode）
- 前綴（prefix）
- 靜態替換（static replacement）
- 環境檔（.env file）
- 型別擴充（type augmentation）
- 代理（proxy）

## 路徑別名

- 路徑別名（path alias）
- 路徑對應（paths mapping）
- 解析（resolve）

## Vitest 4 與 Vite 共用設定

- 測試執行器（test runner）
- 監看模式（watch mode）
- 模組執行器（module runner）
- 設定合併（mergeConfig）
- 全域 API（globals）
- 設定檔案（setup files）
- 替身（stub／mock）
- 專案（project）

## jsdom、happy-dom 與 Testing Library

- 測試環境（test environment）
- 無障礙樹（accessibility tree）
- 無障礙名稱（accessible name）
- 查詢（query）
- 使用者事件（user event）
- 假計時器（fake timers）
- 清理（cleanup）

## 覆蓋率與 Browser Mode

- 覆蓋率（coverage）
- 插樁（instrumentation）
- 提供者（provider）
- 分支覆蓋率（branch coverage）
- 門檻（threshold）
- 無頭模式（headless mode）
- 定位器（locator）
- 視覺回歸（visual regression）

## 測試層級與版本

- 測試金字塔（test pyramid）
- 端對端測試（end-to-end testing）
- 遷移指南（migration guide）
