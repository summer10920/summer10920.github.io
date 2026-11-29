---
title: 'TypeScript 7.0.2 tsconfig 速查：compilerOptions 與預設差異'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
date: 2027-01-04 12:00:00
updated: 2026-11-29 13:00:00
---

![](assets/images/banner/typescript.png)

查 `tsconfig.json` 的 `compilerOptions`：哪個選項做什麼、什麼時候不要開，以及 TypeScript 7.0.2 與 5.9.3 預設值不同的地方。每一項都用 7.0.2 的 `tsc --help --all` 或實際編譯核對過。

<!-- more -->

選項為什麼這樣選、專案怎麼拆，放在 {% post_link typescript-7-projects 專案組織 %}；本篇只放查表。系列其他篇見 {% post_link typescript-7-foundations 基礎 %}。

# 常用 compilerOptions

先看結論：打包器專案（Vite、webpack、esbuild）的起手設定，7.0.2 上直接可用：

```json tsconfig.json
{
  "compilerOptions": {
    "target": "es2025",
    "module": "esnext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "types": [],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

下面每個選項一行：`選項`：做什麼；何時不要。

## 型別檢查

- `strict`：一次打開 `noImplicitAny`、`strictNullChecks` 等整組；7.0 預設 `true`。搬舊 JavaScript 時才暫時關，再逐旗標打開。
- `noUncheckedIndexedAccess`：索引取值（`arr[i]`、`record[key]`）多一個 `undefined`；不要用在大量以索引取值、又不想逐處處理 `undefined` 的舊碼。
- `exactOptionalPropertyTypes`：`note?: string` 不再接受明寫 `note: undefined`；既有程式大量寫 `x: undefined` 時不要開。
- `noImplicitReturns`：有些路徑沒 `return` 就報錯；函式刻意可回 `undefined` 時不要。
- `noImplicitOverride`：覆寫父類別成員必須寫 `override`；沒有 class 繼承的專案用不到。
- `noFallthroughCasesInSwitch`：`case` 沒 `break` 就落入下一個會報錯；刻意貫穿的 `switch` 不要。
- `noUnusedLocals`、`noUnusedParameters`：未使用的變數與參數報錯；已有 ESLint 同類規則時別重複，避免兩邊各報一次。
- `noPropertyAccessFromIndexSignature`：索引簽名的鍵一律要用 `obj['k']`；偏好 `obj.k` 寫法的團隊不要。

## 模組與解析

- `module`：輸出的模組格式。打包器用 `esnext`（或 `preserve`）；Node 用 `nodenext`（也有 `node20`）。
- `moduleResolution`：怎麼找 import。可選 `bundler`、`node16`、`nodenext`；7.0 預設：`module` 是 `nodenext` 就用 `nodenext`，是 `node16` 或 `node18` 就用 `node16`，其餘為 `bundler`。
- `moduleDetection`：`force` 讓每個檔案都是模組，沒有 `import`／`export` 的檔案不會撞全域名稱；預設 `auto`。
- `paths`：import 別名對應；7.0 不需要 `baseUrl`，路徑以 `tsconfig.json` 所在位置為準；別名還得由打包器或執行環境另外設定，`tsc` 不會替你改輸出。
- `resolveJsonModule`：允許 `import data from './x.json'`；不 import JSON 就不要開。
- `allowImportingTsExtensions`：允許 `import './b.ts'`；必須搭配 `noEmit` 或 `emitDeclarationOnly`。要輸出 JS 的專案改用 `rewriteRelativeImportExtensions`。
- `rewriteRelativeImportExtensions`：輸出時把相對路徑的 `.ts` 改寫成 `.js`；沒寫 `.ts` 副檔名的 import 用不到。
- `verbatimModuleSyntax`：沒標 `type` 的 import／export 原樣保留；`module` 是 `commonjs` 時不要開（頂層 `export` 會報 TS1287）。
- `isolatedModules`：禁止單檔無法轉譯的寫法（如 re-export 型別沒標 `type`）；Vite、esbuild、Babel 這類逐檔轉譯的工具必開。
- `erasableSyntaxOnly`：禁止 `enum`、namespace 這類需要產生程式碼的語法；要跑 Node 直接執行 `.ts`（只刪型別）時開，否則不必。
- `noUncheckedSideEffectImports`：`import './x.css'` 找不到宣告就報錯（TS2882）；7.0 預設 `true`。缺宣告時補 `*.css` 的 `declare module`（Vite 用 `vite/client`），不要為了消錯直接關掉。

## 環境

- `target`：輸出的 JavaScript 版本，同時決定預設 `lib`；7.0 預設 `es2025`。打包器專案多半 `es2025` 或 `esnext`，交給打包器再降級。
- `lib`：指定內建型別庫。省略時依 `target` 帶入並含 DOM；一旦寫了，就只剩你列的（只寫 `["es2025"]` 連 `console`、`document` 都找不到）。不寫 DOM 的 Node 專案才需要寫。
- `types`：要載入的全域型別套件；7.0 不再自動載入 `@types/*`。要用 `process`、`Buffer` 就寫 `"types": ["node"]`（並已裝 `@types/node`）。
- `jsx`：JSX 怎麼處理；React 17+ 用 `react-jsx`，預設不處理（`undefined`）。
- `useDefineForClassFields`：class 欄位用標準語意；`target` 為 ES2022 以上時預設 `true`，一般不用動。
- `skipLibCheck`：不檢查 `.d.ts`；省時間但會漏掉套件型別本身的衝突，要驗證 library 輸出的型別時不要開。

## 輸出

- `noEmit`：只檢查不輸出；輸出交給 Vite、esbuild 時開。
- `outDir`：輸出資料夾。
- `rootDir`：輸出的根；7.0 預設為 `tsconfig.json` 所在資料夾，不再從輸入檔推算（見「依據與例外」）。有 `outDir` 時一律明寫。
- `declaration`、`declarationMap`：產生 `.d.ts` 與對應原始碼的 map；只做應用程式、不發佈型別時不要開。
- `sourceMap`：輸出 source map；`noEmit` 專案無意義。
- `isolatedDeclarations`：要求匯出項目寫足夠的型別註記，讓別的工具能直接產生 `.d.ts`（缺註記報 TS9013）；不是 library 或沒有此需求時不要開。
- `composite`：專案參考所需的限制，同時帶出 `declaration`；沒用 `references` 時不要開。
- `incremental`：存 `.tsbuildinfo` 加速下次建置；預設 `false`，`composite` 開時自動開。
- `noEmitOnError`：有型別錯誤就不輸出；已用 `noEmit` 搭配別的工具輸出時用不到。

## JavaScript 互通

- `allowJs`：讓 `.js` 檔進入專案；預設 `false`，設了 `checkJs` 就自動開。
- `checkJs`：對 `.js` 也報型別錯誤；搬遷初期整批開會大量報錯，先用檔案上的 `// @ts-check` 逐檔開。

# 依情境組合

只列「與上面起手設定不同」的選項。

## 打包器前端（Vite、webpack）

- 就是上面的起手設定；再加 `"jsx": "react-jsx"`（React）、`"lib": ["es2025", "dom", "dom.iterable"]`（想明確控制環境時）。
- CSS、圖片的 import 宣告補在 `src/vite-env.d.ts` 一類的檔案，不要關 `noUncheckedSideEffectImports`。

## Node 服務（`tsc` 自己輸出）

```json tsconfig.json
{
  "compilerOptions": {
    "target": "es2025",
    "module": "nodenext",
    "types": ["node"],
    "strict": true,
    "rootDir": "src",
    "outDir": "dist",
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

- `module: nodenext` 會連帶決定 `moduleResolution: nodenext`；`package.json` 為 `"type": "module"` 時，相對 import 必須寫副檔名，沒寫報 TS2835。
- Node 直接執行 `.ts`：加 `erasableSyntaxOnly`；用 `allowImportingTsExtensions` 時搭配 `noEmit`，或改用 `rewriteRelativeImportExtensions` 輸出 JS。

## 發佈的 library

```json tsconfig.json
{
  "compilerOptions": {
    "target": "es2025",
    "module": "nodenext",
    "strict": true,
    "declaration": true,
    "declarationMap": true,
    "isolatedDeclarations": true,
    "rootDir": "src",
    "outDir": "dist"
  },
  "include": ["src"]
}
```

- 不要開 `skipLibCheck`，才看得到自己 `.d.ts` 的問題。
- `target` 取使用者最低支援的環境，不要為了保險往舊的選。7.0 已沒有 `es5`。

## 混有 JavaScript（逐步搬遷）

- `allowJs: true`，`checkJs` 先不開；要檢查的檔案頂端加 `// @ts-check`。
- `strict` 先關到專案能編譯，再依序打開 `noImplicitAny`、`strictNullChecks`，最後才回到 `strict: true`。
- 搬完再開 `noUncheckedIndexedAccess`。

## 多個專案（monorepo）

- 每個子專案自己的 `tsconfig.json`，共用部分放 `tsconfig.base.json` 用 `extends` 引入；`references`、`composite` 的取捨與目錄結構見 {% post_link typescript-7-projects 專案組織 %}。

# 不要亂開

- 不要為了「保險」把 `target` 往舊的設：產生多餘的降級程式碼，且 7.0 已經沒有 `es5`。
- 不要用 `skipLibCheck` 掩蓋自己 `.d.ts` 的錯：它跳過所有 `.d.ts`，包括你要發佈的。
- 不要因為 `noUncheckedSideEffectImports` 報錯就關掉：補 `declare module '*.css'` 才留得住檢查。
- 不要同時開 `noEmit` 與 `declaration`／`outDir` 期待有輸出：我實測 `noEmit` 優先，`dist` 不會產生。
- 不要在 `module: commonjs` 的專案開 `verbatimModuleSyntax`：ESM 的 `export` 會直接報 TS1287。
- 不要在 `lib` 只寫一個 `es2025`：DOM 與 `console` 一起消失，不是「加上」而是「取代」。
- 不要把 `types` 留空又直接用 `process`／`Buffer`：7.0 不會自動載入 `@types/node`。
- 不要加已移除的選項（見下一章），7.0 會直接報錯，不是警告。
- 不要一次打開所有 `no*` 風格旗標：每個旗標都對應一批現有錯誤，團隊會被錯誤淹沒；逐個開，每次修完再開下一個。
- 不要把 `esModuleInterop`、`alwaysStrict` 設成 `false`：7.0 不接受（TS5108）。

# 依據與例外（含 7.0 預設差異）

預設值差異（5.9.3 與 7.0.2 各用 `tsc --help --all` 核對）：

- `strict`：5.9.3 為 `false`；7.0.2 為 `true`
- `target`：5.9.3 為 `es5`；7.0.2 為 `es2025`（且 7.0 已沒有 `es5`）
- `types`：5.9.3 自動載入 `node_modules/@types/*`；7.0.2 不自動載入
- `rootDir`：5.9.3 由輸入檔計算；7.0.2 預設為 `tsconfig.json` 所在資料夾
- `moduleResolution`：5.9.3 依 `module` 可能是 `classic` 或 `node10`；7.0.2 依 `module` 為 `nodenext`、`node16` 或 `bundler`
- `noUncheckedSideEffectImports`：5.9.3 為 `false`；7.0.2 為 `true`
- `esModuleInterop`：5.9.3 為 `false`；7.0.2 為 `true`，且不可設成 `false`
- `alwaysStrict`：5.9.3 為 `false`（`strict` 時才為 `true`）；7.0.2 為 `true`，且不可設成 `false`

**7.0 已移除（設了就報錯）**

我在 7.0.2 逐一試過，以下設定都得到 TS5108 或 TS5102（`Option ... has been removed`）：

- `target: es5`
- `moduleResolution: node`（即 `node10`）、`classic`
- `module: amd`、`umd`
- `baseUrl`：改用 `paths`，例如 `"paths": { "*": ["./*"] }`
- `downlevelIteration`
- `outFile`
- `esModuleInterop: false`、`allowSyntheticDefaultImports: false`、`alwaysStrict: false`

舊選項 `charset`、`importsNotUsedAsValues` 在 7.0.2 是「未知選項」（TS5023）。

**例外與行為**

- `rootDir` 預設改成 `tsconfig.json` 所在資料夾：只有 `src/` 又設了 `outDir` 時，輸出多一層 `dist/src/...`，並報 TS5011。明寫 `"rootDir": "src"` 後輸出為 `dist/...`。
- `module` 沒有預設值（`tsc --help --all` 顯示 `undefined`）：我實測不寫也能編譯，輸出原樣保留 ESM 的 `import`／`export`。要輸出就明寫，別靠隱含行為。
- `lib` 省略時含 DOM：`console.log(document.title)` 在預設 `target` 下通過；`process` 不通過，因為它來自 `@types/node`。
- `tsc --init` 在 7.0.2 的範本：`module: nodenext`、`target: esnext`、`types: []`、`strict`、`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes`、`verbatimModuleSyntax`、`isolatedModules`、`moduleDetection: force`、`skipLibCheck`。範本比本篇起手設定更嚴（多了 `exactOptionalPropertyTypes`）；嫌太嚴就刪掉那一行。
- `noImplicitAny`、`strictNullChecks` 等個別旗標預設是「`true`，除非 `strict` 為 `false`」；所以 7.0 把 `strict` 關掉後，個別旗標仍可單獨打開。
- 各選項的預設值以 `tsc --help --all` 為準，不是文件頁面。

**未驗證**

- 各選項在其他 7.0.x 小版本的預設值是否相同，沒有逐版核對。
- `composite` 與 `references` 在大型 monorepo 的建置行為、輸出路徑細節，留給專案組織那篇。

# 專有名詞中英對照

## 設定與建置

- 編譯選項（compiler options）：`tsconfig.json` 的 `compilerOptions` 區塊
- 模組解析（module resolution）：`moduleResolution`，決定 import 怎麼找到檔案
- 專案參考（project references）：`references`，讓多個專案分別建置
- 宣告檔（declaration file）：`.d.ts`

## 檢查與語法

- 嚴格模式（strict mode）：`strict` 打開的一組檢查
- 可擦除語法（erasable syntax）：刪掉型別後仍是合法 JavaScript 的語法
- 副作用匯入（side-effect import）：`import './x.css'` 這種不取用值的匯入
- 全域腳本（global script）：沒有 `import` 或 `export` 的檔案

## 工具角色

- 打包器（bundler）：Vite、webpack、esbuild 這類工具
- 轉譯器（transpiler）：只刪型別、不做型別檢查的工具
