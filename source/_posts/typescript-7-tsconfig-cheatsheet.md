---
title: 'TypeScript 7.0.2 tsconfig 速查：compilerOptions 與預設差異'
categories:
  - 前端
  - TypeScript
tag:
  - TypeScript
date: 2027-01-04 12:00:00
updated: 2026-12-12 12:00:00
---

![](assets/images/banner/typescript.png)

查 `tsconfig.json` 的 `compilerOptions`：哪個選項做什麼、什麼時候不要開，以及 TypeScript 7.0.2 與 5.9.3 預設值不同的地方。預設值與行為以 7.0.2 為準；其他小版本請用 `tsc --help --all` 核對。官方說明見 [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)。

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
- `allowUnreachableCode`、`allowUnusedLabels`：預設 `undefined`，只在編輯器顯示建議；設 `false` 才會報錯。團隊要擋死碼時再開。

`strict` 展開後的旗標。需要時可單獨覆寫其中一個，其餘維持開啟：

- `noImplicitAny`：推不出型別又沒標註時報錯，不再默默變成 `any`。
- `strictNullChecks`：`null`、`undefined` 不能賦值給其他型別。
- `strictFunctionTypes`：函式參數用更嚴格的方向檢查。
- `strictBindCallApply`：檢查 `call`、`bind`、`apply` 傳入的參數。
- `strictPropertyInitialization`：class 欄位宣告了卻沒在建構子賦值就報錯。
- `noImplicitThis`：`this` 隱含為 `any` 時報錯。
- `useUnknownInCatchVariables`：`catch (e)` 的 `e` 是 `unknown`，不是 `any`。
- `strictBuiltinIteratorReturn`：內建迭代器的 `TReturn` 是 `undefined`，不是 `any`。
- `alwaysStrict`：輸出加 `"use strict"`；7.0 起固定為 `true`，不可設成 `false`。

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
- `customConditions`：解析 `package.json` 的 `exports`／`imports` 時額外接受的條件名；只在 `node16`、`nodenext`、`bundler` 下有效。monorepo 內用自訂條件指向原始碼時才需要。
- `resolvePackageJsonExports`、`resolvePackageJsonImports`：是否查 `package.json` 的 `exports` 與 `#` 開頭的 `imports`；在 `node16`、`nodenext`、`bundler` 下預設 `true`，其他情況 `false`。
- `allowArbitraryExtensions`：import 未知副檔名時，改去找 `檔名.d.副檔名.ts`；搭配 CSS Modules 或資源檔的宣告用。
- `moduleSuffixes`：覆寫解析時嘗試的檔名後綴清單（如 `.ios`、`.native`）；原生行動專案才會用到。
- `rootDirs`：把多個資料夾當成同一個虛擬根來解析相對 import；多數專案不需要。

## 環境

- `target`：輸出的 JavaScript 版本，同時決定預設 `lib`；7.0 預設 `es2025`。打包器專案多半 `es2025` 或 `esnext`，交給打包器再降級。
- `lib`：指定內建型別庫。省略時依 `target` 帶入並含 DOM；一旦寫了，就只剩你列的（只寫 `["es2025"]` 連 `console`、`document` 都找不到）。不寫 DOM 的 Node 專案才需要寫。
- `types`：要載入的全域型別套件；7.0 不再自動載入 `@types/*`。要用 `process`、`Buffer` 就寫 `"types": ["node"]`（並已裝 `@types/node`）。
- `jsx`：JSX 怎麼處理；React 17+ 用 `react-jsx`，預設不處理（`undefined`）。
- `useDefineForClassFields`：class 欄位用標準語意；`target` 為 ES2022 以上時預設 `true`，一般不用動。
- `skipLibCheck`：不檢查 `.d.ts`；省時間但會漏掉套件型別本身的衝突，要驗證 library 輸出的型別時不要開。
- `typeRoots`：指定放全域型別套件的資料夾；一旦寫了，只有這些資料夾下的套件會被考慮。通常用 `types` 就夠，不必動它。
- `jsxImportSource`：自動 JSX runtime 從哪個套件引入 `jsx` 函式；預設 `react`，用 Preact、Emotion 等才要改。
- `libReplacement`：是否允許用 `@typescript/lib-*` 套件替換內建 `lib`；7.0 預設 `false`，沒有這種需求就不要動。
- `stableTypeOrdering`：型別順序穩定化，讓 6.0 與 7.0 的輸出一致；7.0 固定為 `true`，無法關閉。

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
- `declarationDir`：`.d.ts` 輸出到另一個資料夾；沒寫時跟著 `outDir`。
- `emitDeclarationOnly`：只輸出 `.d.ts`、不輸出 `.js`；JS 由別的工具產生時用。
- `stripInternal`：不輸出 JSDoc 標了 `@internal` 的宣告；library 想隱藏內部 API 時用。
- `removeComments`：輸出的 JavaScript 去掉註解；預設 `false`。
- `importHelpers`：降級用的輔助函式改從 `tslib` 引入；`target` 夠新時幾乎用不到。
- `tsBuildInfoFile`：指定 `.tsbuildinfo` 的位置；沒寫時依 `outDir` 與設定檔名決定。
- `forceConsistentCasingInFileNames`：import 路徑大小寫與磁碟不一致就報錯；預設 `true`，在大小寫不敏感的系統上可避免 CI 才爆。
- `noErrorTruncation`：不截斷長錯誤訊息；排查複雜型別時暫時開。

## JavaScript 互通

- `allowJs`：讓 `.js` 檔進入專案；預設 `false`，設了 `checkJs` 就自動開。
- `checkJs`：對 `.js` 也報型別錯誤；搬遷初期整批開會大量報錯，先用檔案上的 `// @ts-check` 逐檔開。

# 檔案層級欄位

`compilerOptions` 之外的欄位，決定哪些檔案進專案、設定怎麼繼承：

- `files`：明確列出要編譯的檔案；找不到任何一個就報錯。有寫 `files` 時，`include` 預設變成空陣列。
- `include`：要納入的路徑與 glob；沒寫 `files` 時預設是 `**/*`，相對於 `tsconfig.json` 所在資料夾。預設只收 `.ts`、`.tsx`、`.d.ts`，開了 `allowJs` 才收 `.js`、`.jsx`。
- `exclude`：從 `include` 的結果裡排除；預設排除 `node_modules`、`bower_components`、`jspm_packages` 與 `outDir`。它只影響 `include`，被 import、`types`、`/// <reference` 或 `files` 拉進來的檔案不受影響。
- `extends`：繼承另一份設定；基底先載入，繼承它的檔案後蓋前。相對路徑以「寫這個欄位的那份檔案」為基準。不允許循環繼承。
- `references`：專案參考；是唯一不會被 `extends` 繼承的欄位。

```json tsconfig.json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "dist"
  },
  "include": ["src"],
  "exclude": ["src/**/*.test.ts"]
}
```

- `files`、`include`、`exclude` 在繼承時是整個覆蓋，不是合併：子設定只要寫了 `include`，基底的 `include` 就全部失效。
- 想看最後實際生效的結果，不要靠推理，直接用下一章的 `--showConfig` 與 `--listFiles`。

# tsc 指令與排查

常用指令，一行一項：

- `tsc --noEmit`：只檢查，不輸出；CI 的型別檢查步驟。
- `tsc -p tsconfig.app.json`：指定設定檔。
- `tsc -b`：依 `references` 建置整組專案（build mode）。
- `tsc -w`：監看模式；7.0 的 `--watch` 已重寫成 Go 版的檔案監看器。
- `tsc --init`：產生起手的 `tsconfig.json`（範本內容見「依據與例外」）。
- `tsc --showConfig`：印出合併 `extends` 之後的最終設定。
- `tsc --listFiles`：列出進入專案的所有檔案。
- `tsc --explainFiles`：列出每個檔案「為什麼」被納入，排查檔案莫名其妙進來時用。
- `tsc --traceResolution`：印出每個 import 的解析過程，`moduleResolution` 設定不對時用。
- `tsc --ignoreConfig 檔案.ts`：目錄裡有 `tsconfig.json` 時，7.0 不允許在命令列直接給檔案路徑；要單檔檢查就加這個旗標，代價是整份設定被忽略。

7.0 新增的並行相關旗標，皆為命令列旗標，官方標示為實驗性：

- `--checkers 數字`：型別檢查的工作執行緒數，預設 4。極少數情況下改變數量可能讓結果的先後順序不同，團隊可固定一個值。
- `--builders 數字`：`-b` 建置時並行的專案數；與 `--checkers` 相乘，兩個都調高會吃很多記憶體。
- `--singleThreaded`：型別檢查、解析與輸出都改單執行緒；除錯或資源很少的 CI 用。

選項沒生效時的排查順序：

- 先跑 `tsc --showConfig`，確認讀到的是你以為的那份設定、`extends` 合併結果對。
- 檔案沒被檢查或多了不該有的檔案 → `--listFiles`，再用 `--explainFiles` 找原因（常見是 `include`／`exclude` 被繼承覆蓋，或有 import 把檔案拉進來）。
- 找不到模組或型別 → `--traceResolution`，同時核對 `module` 與 `moduleResolution` 是否搭配、`types` 有沒有列出需要的全域型別套件。
- 編輯器與命令列結果不同 → 編輯器可能還在用 6.x 的語言服務（見下一章）；以 `tsc` 的輸出為準。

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
- 不要同時開 `noEmit` 與 `declaration`／`outDir` 期待有輸出：`noEmit` 優先，`dist` 不會產生。
- 不要在 `module: commonjs` 的專案開 `verbatimModuleSyntax`：ESM 的 `export` 會直接報 TS1287。
- 不要在 `lib` 只寫一個 `es2025`：DOM 與 `console` 一起消失，不是「加上」而是「取代」。
- 不要把 `types` 留空又直接用 `process`／`Buffer`：7.0 不會自動載入 `@types/node`。
- 不要加已移除的選項（見下一章），7.0 會直接報錯，不是警告。
- 不要一次打開所有 `no*` 風格旗標：每個旗標都對應一批現有錯誤，團隊會被錯誤淹沒；逐個開，每次修完再開下一個。
- 不要把 `esModuleInterop`、`alwaysStrict` 設成 `false`：7.0 不接受（TS5108）。

# 搬到 7.0 的順序

從 5.x 或 6.0 搬過來時的作法，官方公告的建議順序：

- 先升到 6.0：6.0 引入了這批新預設，並把要移除的選項標為棄用；在 6.0 修掉棄用警告，比直接面對 7.0 的硬錯誤好除錯。
- 暫時還清不掉的棄用選項，在 6.0 用 `"ignoreDeprecations": "6.0"` 壓住警告；7.0 不支援這些選項，到 7.0 前一定要換掉。
- 預設值變了的地方要明寫：`types`（加上 `["node"]` 之類，想恢復舊行為可寫 `["*"]`）、`rootDir`（只有 `src/` 時寫 `"rootDir": "src"`）。
- 6.0 的程式碼若在不設 `ignoreDeprecations` 的情況下乾淨編譯，官方說在 7.0 應該編譯出相同結果。
- 需要並存兩個版本時：`@typescript/typescript6` 這個相容套件提供 `tsc6` 與 6.0 的 API，可用別名安裝（`"typescript": "npm:@typescript/typescript6@^6.0.2"`），再另外安裝 `typescript@^7` 作為原生編譯器。
- 7.0 沒有程式化 API；依賴 API 的工具（Vue、MDX、Astro、Svelte 的編輯器支援，以及 Angular 的模板型別檢查）可能還停在 6.0。官方建議的組合是：命令列用 7.0 檢查，編輯器維持 6.0。
- JavaScript 檔案的 JSDoc 解析也收緊了：Closure 風格型別、`@enum`、獨立的 `?` 型別、`@class` 等不再特殊處理，完整清單見官方的 [CHANGES.md](https://github.com/microsoft/typescript-go/blob/main/CHANGES.md)。

# 依據與例外（含 7.0 預設差異）

預設值差異（5.9.3 與 7.0.2 各用 `tsc --help --all` 核對）：

- `strict`：5.9.3 為 `false`；7.0.2 為 `true`
- `target`：5.9.3 為 `es5`；7.0.2 為 `es2025`（且 7.0 已沒有 `es5`）
- `types`：5.9.3 自動載入 `node_modules/@types/*`；7.0.2 預設空陣列，要恢復舊行為寫 `"types": ["*"]`
- `rootDir`：5.9.3 由輸入檔計算；7.0.2 預設為 `tsconfig.json` 所在資料夾
- `moduleResolution`：5.9.3 依 `module` 可能是 `classic` 或 `node10`；7.0.2 依 `module` 為 `nodenext`、`node16` 或 `bundler`
- `module`：官方公告寫預設 `esnext`（見下方「例外與行為」）
- `noUncheckedSideEffectImports`：5.9.3 為 `false`；7.0.2 為 `true`
- `esModuleInterop`：5.9.3 為 `false`；7.0.2 為 `true`，且不可設成 `false`
- `alwaysStrict`：5.9.3 為 `false`（`strict` 時才為 `true`）；7.0.2 為 `true`，且不可設成 `false`
- `libReplacement`：5.9.3 為 `true`；7.0.2 為 `false`
- `stableTypeOrdering`：7.0.2 固定為 `true`，無法關閉

**7.0 已移除（設了就報錯）**

官方公告把它們歸為「已變成硬錯誤、不再生效的棄用」；在 7.0.2 設了以下選項，會得到 TS5108 或 TS5102（`Option ... has been removed`）：

- `target: es5`
- `moduleResolution: node`（即 `node10`）、`classic`
- `module: amd`、`umd`、`systemjs`、`none`（改用 `esnext` 或 `preserve`）
- `baseUrl`：改用 `paths`，例如 `"paths": { "*": ["./*"] }`
- `downlevelIteration`
- `outFile`
- `esModuleInterop: false`、`allowSyntheticDefaultImports: false`、`alwaysStrict: false`

舊選項 `charset`、`importsNotUsedAsValues` 在 7.0.2 是「未知選項」（TS5023）。

**例外與行為**

- `rootDir` 預設改成 `tsconfig.json` 所在資料夾：只有 `src/` 又設了 `outDir` 時，輸出多一層 `dist/src/...`，並報 TS5011。明寫 `"rootDir": "src"` 後輸出為 `dist/...`。
- `module` 預設：官方公告寫 6.0 起預設 `esnext`；`tsc --help --all` 的預設值欄位卻顯示 `undefined`，不寫時輸出原樣保留 ESM 的 `import`／`export`，行為等同 `esnext`。要輸出就明寫，別靠隱含行為。
- `lib` 省略時含 DOM：`console.log(document.title)` 在預設 `target` 下通過；`process` 不通過，因為它來自 `@types/node`。
- `tsc --init` 在 7.0.2 的範本：`module: nodenext`、`target: esnext`、`types: []`、`strict`、`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes`、`verbatimModuleSyntax`、`isolatedModules`、`moduleDetection: force`、`skipLibCheck`。範本比本篇起手設定更嚴（多了 `exactOptionalPropertyTypes`）；嫌太嚴就刪掉那一行。
- `noImplicitAny`、`strictNullChecks` 等個別旗標預設是「`true`，除非 `strict` 為 `false`」；所以 7.0 把 `strict` 關掉後，個別旗標仍可單獨打開。
- 各選項的預設值以 `tsc --help --all` 為準，不是文件頁面。

**版本範圍**

- 本篇鎖定 7.0.2；其他 7.0.x 與之後的次版（官方公告提到預計在 7.1 提供新的程式化 API）請以 `tsc --help --all` 與官方 release notes 為準。
- `composite` 與 `references` 在大型 monorepo 的建置行為、輸出路徑細節，見 {% post_link typescript-7-projects 專案組織 %}。

# 專有名詞中英對照

## 設定與建置

- 編譯選項（compiler options）：`tsconfig.json` 的 `compilerOptions` 區塊
- 模組解析（module resolution）：`moduleResolution`，決定 import 怎麼找到檔案
- 專案參考（project references）：`references`，讓多個專案分別建置
- 宣告檔（declaration file）：`.d.ts`
- 繼承（extends）：`tsconfig.json` 載入另一份設定，後者覆蓋前者
- 建置模式（build mode）：`tsc -b`，依專案參考建置
- 棄用（deprecation）：6.0 起警告、7.0 變成硬錯誤的選項

## 檢查與語法

- 嚴格模式（strict mode）：`strict` 打開的一組檢查
- 可擦除語法（erasable syntax）：刪掉型別後仍是合法 JavaScript 的語法
- 副作用匯入（side-effect import）：`import './x.css'` 這種不取用值的匯入
- 全域腳本（global script）：沒有 `import` 或 `export` 的檔案

## 工具角色

- 打包器（bundler）：Vite、webpack、esbuild 這類工具
- 轉譯器（transpiler）：只刪型別、不做型別檢查的工具
- 型別檢查工作執行緒（checker worker）：`--checkers` 控制的並行型別檢查單位
- 相容套件（compatibility package）：`@typescript/typescript6`，提供 `tsc6` 與 6.0 的程式化 API
