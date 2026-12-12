---
title: 'ESLint 10.17.0 與 Prettier 3.10.2 設定速查：flat config、typescript-eslint、分工、CI'
categories:
  - 工具與其他
  - 開發工具
tag:
  - ESLint
  - Prettier
date: 2027-05-08 12:00:00
---

![](assets/images/banner/typescript.png)

查專案端的 ESLint 與 Prettier 怎麼設：`eslint.config` 的欄位與合併順序、TypeScript／React／Angular 各自要加什麼、ESLint 與 Prettier 怎麼分工、提交前與 CI 的指令寫法，以及從舊的 eslintrc 搬過來的對照。版本與需求取自 eslint.org、prettier.io、typescript-eslint.io 與 npm registry。

<!-- more -->

編輯器那一端（安裝 ESLint、Prettier 擴充，儲存時修正與格式化）已寫在 {% post_link vscode-cursor-settings VS Code／Cursor 設定速查 %} 與 {% post_link vscode-extension VS Code／Cursor 擴充套件速查 %}，本篇不重複，只放專案內的設定檔與指令。

# 先看結論

## 最小可用：TypeScript 專案

安裝（pnpm；其他套件管理員把 `pnpm add --save-dev` 換成對應指令）：

```bash terminal
pnpm add --save-dev eslint @eslint/js typescript typescript-eslint globals
pnpm add --save-dev --save-exact prettier
pnpm add --save-dev eslint-config-prettier
```

```js eslint.config.mjs
// @ts-check
import js from '@eslint/js';
import { defineConfig, globalIgnores } from 'eslint/config';
import prettier from 'eslint-config-prettier/flat';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default defineConfig([
  // 整個資料夾都不檢查（全域忽略）
  globalIgnores(['dist/', 'coverage/']),

  {
    files: ['**/*.{js,mjs,cjs,ts,tsx}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.recommended,
      tseslint.configs.stylistic,
    ],
    languageOptions: {
      globals: { ...globals.browser },
    },
    rules: {
      // 你自己的規則放最後，會蓋過上面 extends 的同名規則
      '@typescript-eslint/no-explicit-any': 'warn',
    },
  },

  // 必須放在最後：關掉會和 Prettier 衝突的格式規則
  prettier,
]);
```

```json .prettierrc
{
  "singleQuote": true,
  "printWidth": 100
}
```

```bash terminal
pnpm eslint .
pnpm prettier --check .
```

## 一頁結論

- ESLint 管對錯（未使用變數、`await` 漏寫、Hooks 規則），Prettier 管排版（縮排、引號、斷行）；兩邊不要重疊。
- 兩者的橋是 `eslint-config-prettier`：只關掉衝突的規則，放在 `eslint.config` 陣列的最後。
- 不要把 Prettier 當 ESLint 規則跑（`eslint-plugin-prettier`）：Prettier 官方文件把它列為「通常不建議」，缺點是編輯器滿是紅線、比單跑 Prettier 慢、多一層會壞的地方。分開跑：`eslint` 一個指令、`prettier --check` 一個指令。
- 新專案直接用 flat config；ESLint 10 已不讀 `.eslintrc.*` 與 `.eslintignore`。
- `files` 與 `extends` 搭配寫：官方建議用到 `extends` 時一律寫 `files`，否則被延伸的設定可能套到所有檔案。
- 型別感知規則（`*TypeChecked`）要開 `projectService`，lint 時間約等於多做一次型別檢查；先從不含型別資訊的 `recommended` 起步。
- CI：`eslint . --max-warnings 0` 加 `prettier --check .`，兩個都是非零結束碼才算失敗。
- TypeScript 7 與 typescript-eslint 目前不直接相容，見「版本與需求」章的「TypeScript 版本相容」。

# 版本與需求

查證時間點的最新穩定版（npm registry `latest`）：

- ESLint 10.17.0：Node.js 需求 `^20.19.0 || ^22.13.0 || >=24`（Node 21、23 與 20.19 以前都不支援）；`jiti` 是選用的 peer dependency（只有寫 `eslint.config.ts` 才需要）。
- `@eslint/js` 10.0.1：提供 `js.configs.recommended`、`js.configs.all`。
- Prettier 3.10.2：npm 上標示 Node.js >=14；但 `prettier.config.ts` 這類 TypeScript 設定檔需要 Node 22.6.0 以上，Node 24.3.0 以前還要加 `--experimental-strip-types`。
- typescript-eslint 8.75.0：peer 為 ESLint `^8.57.0 || ^9.0.0 || ^10.0.0`、`typescript >=4.8.4 <6.1.0`；Node `^18.18.0 || ^20.9.0 || >=21.1.0`。
- eslint-config-prettier 10.2.0：peer 為 ESLint `>=7.0.0`；flat config 用 `eslint-config-prettier/flat`。
- eslint-plugin-prettier 5.5.7：peer 為 ESLint `>=8.0.0`、Prettier `>=3.0.0`（本篇不使用，見分工章節）。
- eslint-plugin-react-hooks 7.1.1、eslint-plugin-react-refresh 0.5.8（peer ESLint `^9 || ^10`）。
- angular-eslint 22.8.0：peer 為 ESLint `^9.0.0 || ^10.0.0`、`typescript-eslint ^8.0.0`；只支援 flat config。
- jiti 2.7.0；`globals` 17.15.0。
- lint-staged 17.7.0：Node `>=22.22.1`；husky 9.1.7。

## TypeScript 版本相容

- typescript-eslint 8.x 的 TypeScript 範圍到 `<6.1.0`；官方政策是盡快支援最新穩定版，但範圍外「可能能跑，但不受理問題」。TypeScript 7.0 專案要讓 lint 繼續跑，官方公告的做法是並排安裝，讓 `typescript` 這個名字指向 6.0 的 API，細節見 [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)；tsconfig 端的差異見 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}。
- 判斷依據：打開 typescript-eslint 的 [Dependency Versions](https://typescript-eslint.io/users/dependency-versions) 頁，看 TypeScript 範圍與「New TypeScript Version」追蹤 issue 是否已關閉。

## ESLint 10 的重點變動

來自官方 [Migrate to v10.0.0](https://eslint.org/docs/latest/use/migrate-to-10.0.0)：

- Node.js：20.19.0 以上、22.13.0 以上、24 以上。
- eslintrc 完全移除：`.eslintrc.*` 不再讀取，`ESLINT_USE_FLAT_CONFIG=false` 無效；`FlatESLint`、`LegacyESLint` 移除，用 `ESLint`；`Linter` 的 `configType` 不能再是 `"eslintrc"`。
- 設定檔查找：從「每個被檢查檔案所在的資料夾」往上找 `eslint.config.*`，不再是從目前工作目錄找（monorepo 的子套件各放一份設定會被各自套用）；要用舊行為就加 `--config`。實驗旗標 `v10_config_lookup_from_file` 已移除，傳入會報錯。
- JSX 識別字算變數參照：`<Card />` 會讓 `Card` 被視為已使用，`no-unused-vars`、`no-undef` 的結果可能改變；以前補丁用的 `@eslint-react/jsx-uses-vars` 之類規則不再需要。
- `/* eslint-env */` 註解會被當成錯誤回報；改用 `/* global ... */` 或設定裡的 `globals`。
- `jiti` 低於 2.2.0 不再支援 TypeScript 設定檔。
- `eslint:recommended` 新增三條：`no-unassigned-vars`、`no-useless-assignment`、`preserve-caught-error`；升級後可能冒出新警告。
- `no-shadow-restricted-names` 的 `reportGlobalThis` 預設變 `true`；`radix` 規則的 `"always"`、`"as-needed"` 字串選項已無作用（一律要求寫 radix）。
- 自動搬移：`npx codemod @eslint/v9-to-v10`；官方提醒要檢查它改的內容，並對照上面清單看有沒有漏掉。
- 寫自訂規則或外掛的人另有一批移除（`context.getFilename()` 改 `context.filename`、`SourceCode` 的幾個方法等），見官方遷移頁。

# eslint.config 結構

## 檔案名稱與位置

- 檔名：`eslint.config.js`、`.mjs`、`.cjs`、`.ts`、`.mts`、`.cts`；同一資料夾有多個時，依這個順序取第一個。
- `package.json` 是 `"type": "commonjs"`（或沒寫）時，`eslint.config.js` 要用 `require`／`module.exports`；想用 `import` 就改名 `eslint.config.mjs`，或把 `type` 設成 `module`。
- 指定路徑：`eslint --config eslint.config.ts`；此時 `files`、`ignores` 的相對基準是目前工作目錄，不是設定檔位置。
- 沒有 `root`：flat config 沒有 `root`，一律當作 `root: true`，不會再往上層合併別的設定檔。

## defineConfig 與設定物件欄位

`defineConfig`、`globalIgnores` 都從 `eslint/config` 匯入。`defineConfig` 提供型別提示並支援設定物件的 `extends`；`globalIgnores` 產生全域忽略物件。

```js eslint.config.mjs
import { defineConfig, globalIgnores } from 'eslint/config';

export default defineConfig([
  globalIgnores(['dist/']),
  {
    name: 'app/ts',            // 顯示在錯誤訊息與 config inspector，建議 scope/name 格式
    files: ['src/**/*.ts'],    // 只套用在符合的檔案
    ignores: ['**/*.d.ts'],    // 非全域忽略：只對這個物件生效，且只能比對檔案，不能比對資料夾
    extends: [],               // 先套這些，再套本物件自己的其他欄位
    languageOptions: {
      ecmaVersion: 'latest',   // 預設 latest
      sourceType: 'module',    // .js、.mjs 預設 module；.cjs 預設 commonjs
      globals: {},             // 全域變數；多個物件的 globals 會合併
      parser: undefined,       // 預設 espree
      parserOptions: {},
    },
    linterOptions: {
      noInlineConfig: false,
      reportUnusedDisableDirectives: 'warn',  // 預設 warn
      reportUnusedInlineConfigs: 'off',       // 預設 off
    },
    plugins: {},               // { 名稱: 外掛物件 }
    rules: {},
    settings: {},              // 所有規則共用的資料
  },
]);
```

- `files`：沒寫 `files` 也沒寫 `ignores` 的物件，套用到「其他物件已比對到的所有檔案」。預設只檢查 `**/*.js`、`**/*.cjs`、`**/*.mjs`；`.ts`、`.tsx`、`.vue` 一律要自己加進某個物件的 `files`。
- `files` 裡放陣列（如 `[['src/*', '**/*.js']]`）表示檔案要同時符合陣列內所有樣式。
- `basePath`：把物件限定在某個子資料夾，`files`、`ignores` 相對於它。
- `language`：預設 `js/js`；要檢查 JSON、Markdown 這類非 JS 語言時才會改，見各外掛文件。
- `reportUnusedDisableDirectives` 預設 `warn`：寫了卻沒作用的 `// eslint-disable` 會出警告，搭配 CI 的 `--max-warnings 0` 會讓它擋住合併。

## 合併順序

- 符合同一個檔案的多個物件依陣列順序疊加，後面的覆蓋前面的同名設定；`languageOptions.globals` 是合併而不是覆蓋。
- `extends` 的內容先套，再套該物件自己的欄位；所以同一個物件裡的 `rules` 會蓋過 `extends` 帶進來的同名規則（typescript-eslint 官方文件也這樣寫）。
- `extends` 可放：字串（外掛設定名，如 `'js/recommended'`，該外掛要先在同一物件的 `plugins` 宣告）、設定物件、設定陣列。用匯入的物件或陣列最省事，不用字串形式。
- 需要的規則「某些檔案不要」：另開一個物件，寫更窄的 `files`，放在後面。

```js eslint.config.mjs
import js from '@eslint/js';
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export default defineConfig([
  {
    files: ['**/*.{js,ts}'],
    extends: [js.configs.recommended, tseslint.configs.recommended],
  },
  {
    // 測試檔放寬：放在後面，蓋過上面的規則
    files: ['**/*.test.ts', '**/*.spec.ts'],
    rules: {
      '@typescript-eslint/no-explicit-any': 'off',
    },
  },
]);
```

## globalIgnores 與忽略

- 只有 `ignores` 的物件是全域忽略，可以比對資料夾；有其他欄位時是物件內忽略，只能比對檔案。`globalIgnores([...])` 把意圖寫明白。
- 預設已忽略 `**/node_modules/` 與 `.git/`；你寫的樣式接在後面。
- 樣式相對於設定檔位置：`dist/` 只比對設定檔旁邊那個 `dist`；任何層級都要忽略寫 `**/dist/`。
- `dir/**` 整個資料夾連同內容跳過、無法再用 `!` 取消忽略；`dir/**/*` 只忽略內容，才能再 `!dir/保留.js`。
- 沿用 `.gitignore`：用 `includeIgnoreFile`（從 `eslint/config` 匯入；官方遷移頁說 `@eslint/compat` 裡那個已棄用）。

```js eslint.config.mjs
import { defineConfig, includeIgnoreFile } from 'eslint/config';
import { fileURLToPath } from 'node:url';

const gitignorePath = fileURLToPath(new URL('.gitignore', import.meta.url));

export default defineConfig([
  // gitignoreResolution：樣式以 .gitignore 所在位置為基準
  includeIgnoreFile(gitignorePath, { gitignoreResolution: true }),
]);
```

- 命令列單次忽略：`--ignore-pattern '.config/*'`（相對於目前工作目錄）；`--no-ignore` 整個停用忽略。
- 直接把被忽略的檔案當參數傳給 ESLint 會警告 `File ignored because of a matching ignore pattern`；用 `--no-warn-ignored` 消掉（lint-staged 會遇到，見提交前一章）。

## eslint.config.ts

- 需要自己安裝 `jiti`，版本 2.2.0 以上（ESLint 不會替你裝）；Deno、Bun 原生支援，不用 jiti。
- ESLint 不會替設定檔做型別檢查，也不讀 `tsconfig.json`。
- Node 22.13.0 以上也可以不裝 jiti，用 Node 內建的型別剝除加實驗旗標：

```bash terminal
npx --node-options='--experimental-strip-types' eslint --flag unstable_native_nodejs_ts_config
```

```ts eslint.config.ts
import js from '@eslint/js';
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export default defineConfig({
  files: ['**/*.{js,ts}'],
  extends: [js.configs.recommended, tseslint.configs.recommended],
});
```

- 設定檔本身若被 typed linting 掃到，會出現「不在 tsconfig 內」的解析錯誤，解法見下章「設定檔與 JS 檔的型別資訊」。

# typescript-eslint

## 規則集階梯

官方 [Shared configs](https://typescript-eslint.io/users/configs) 的關係（匯入名稱用小駝峰，例如 `tseslint.configs.strictTypeChecked`）：

- `recommended`：程式正確性的起手組；同時關掉與它衝突的核心規則。不需要型別資訊，最快。
- `recommendedTypeChecked`：`recommended` 加上需要型別資訊的推薦規則（如 `no-floating-promises`）。
- `strict`：`recommended` 再加更嚴格、更有主見的規則，部分 recommended 規則會變更嚴格；官方標示「語意化版本下不保證穩定」，升級次要版本可能新增報錯。
- `strictTypeChecked`：`strict` 加 `recommendedTypeChecked` 再加嚴格的型別感知規則；同樣不保證穩定。
- `stylistic`、`stylisticTypeChecked`：一致性的風格規則（不影響邏輯）；是「加在 recommended 或 strict 旁邊」用，不取代它們。
- `recommendedTypeCheckedOnly`、`strictTypeCheckedOnly`、`stylisticTypeCheckedOnly`：只含型別感知的那部分，用於和非型別感知版本組合：`recommendedTypeCheckedOnly` 加 `recommended` 等於 `recommendedTypeChecked`。
- `all`：全開，官方不建議用在 TypeScript 專案。
- `base`、`eslintRecommended`：前者只設解析器與外掛，後者在核心 recommended 之後關掉 TypeScript 編譯器已經檢查的核心規則；兩者已自動包含在各 `recommended*` 裡，不用另外加。
- `disableTypeChecked`：關掉型別感知規則與型別資訊，用在特定檔案（如 `.js` 設定檔）。

選擇順序：

- 想先擋住明顯錯誤、不想等：`recommended` 加 `stylistic`。
- 願意接受較慢的 lint 換更多抓蟲：`recommendedTypeChecked` 加 `stylisticTypeChecked`；再嚴格才上 `strictTypeChecked`。
- 官方 extends 順序：`js.configs.recommended` → typescript-eslint 的 recommended／strict → stylistic → 你自己的 `rules`。

## 型別感知與 projectService

```js eslint.config.mjs
import js from '@eslint/js';
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export default defineConfig([
  {
    files: ['**/*.{js,ts}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.recommendedTypeChecked,
      tseslint.configs.stylisticTypeChecked,
    ],
    languageOptions: {
      parserOptions: {
        projectService: true,
        // 預設就是設定檔所在資料夾；偵測錯誤時才明寫
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
]);
```

- `projectService: true`：用 TypeScript 的專案服務，替每個檔案找「最近的 `tsconfig.json`」取得型別；官方稱它是 v8 推薦的選項。它也能替 `.js` 檔算型別，不需要 `allowJs`。舊選項是 `parserOptions.project`，只在需要更細緻控制用哪些 tsconfig 時才用；`project` 若寫 `./**/tsconfig.json` 這種雙星號會讀很多磁碟。
- `tsconfigRootDir`：相對 tsconfig 路徑的基準，預設是 ESLint 設定檔所在資料夾；官方建議在偵測可能出錯時明寫 `import.meta.dirname`（CommonJS 用 `__dirname`）。
- 只讀名為 `tsconfig.json` 或 `jsconfig.json` 的檔，不會讀 `tsconfig.eslint.json` 之類的名稱。
- 只想多開一條需要型別的規則、不想上整組：在 `recommended` 基礎上單開，如 `'@typescript-eslint/no-floating-promises': 'error'`，並同樣加 `projectService: true`。

## 設定檔與 JS 檔的型別資訊

型別感知規則遇到不在最近 `tsconfig.json` 內的檔案（常見是 `eslint.config.*`、`vite.config.js`、腳本）會報解析錯誤。官方的三種處理：

- 不檢查：放進 `ignores`。
- 檢查但不要型別：另開物件，`extends: [tseslint.configs.disableTypeChecked]`。
- 要型別：加進 tsconfig 的 `include`（`.js` 另需 `allowJs` 或 `checkJs`），或用 `projectService.allowDefaultProject`（只該放少數檔案，預設最多 8 個，每多一個就增加 lint 成本；樣式不能用 `**`）。

```js eslint.config.mjs
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export default defineConfig([
  {
    files: ['**/*.{js,ts}'],
    extends: [tseslint.configs.recommendedTypeChecked],
    languageOptions: { parserOptions: { projectService: true } },
  },
  {
    // 根目錄的 JS 設定檔：不要型別資訊
    files: ['**/*.js', '**/*.mjs'],
    extends: [tseslint.configs.disableTypeChecked],
  },
]);
```

## 效能代價

- 官方的說法：typed lint 的時間大約等於你的建置時間；第一條型別感知規則通常看起來最慢（TypeScript 內部快取），比較規則速度時要一條一條單獨跑。
- 診斷：`TIMING=1 eslint .` 看每條規則耗時；或加 `eslint --debug`。
- 記憶體不足：先簡化過大的型別；最後手段才是 `NODE_OPTIONS=--max-old-space-size=8192`，官方明說這「不會減少實際工作量」。
- tsconfig 的 `include` 範圍太寬（`**/*` 或沒寫）會把建置產物拉進來；用 `projectService` 則官方說這個問題已替你處理。
- 官方點名拖慢的外掛：`@stylistic/indent`、`eslint-plugin-prettier`（後者多一次解析）；建議改跑 `prettier --check`。
- 部分檔案不需要型別：用上一節的 `disableTypeChecked`，不要整個專案降級。

# React 與 Angular 專案

## React（Vite）

React 官方文件把 `eslint-plugin-react-hooks` 的 `recommended` 預設列為起手，預設含 `rules-of-hooks`、`exhaustive-deps`，以及一批以 React Compiler 分析為基礎的規則（`purity`、`refs`、`set-state-in-effect`、`immutability` 等）；沒導入 React Compiler 也可以用這些診斷。

```bash terminal
pnpm add --save-dev eslint-plugin-react-hooks eslint-plugin-react-refresh
```

```js eslint.config.js
import js from '@eslint/js';
import { defineConfig, globalIgnores } from 'eslint/config';
import prettier from 'eslint-config-prettier/flat';
import reactHooks from 'eslint-plugin-react-hooks';
import { reactRefresh } from 'eslint-plugin-react-refresh';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.recommended,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite(),
    ],
    languageOptions: {
      ecmaVersion: 'latest',
      globals: globals.browser,
    },
  },
  prettier,
]);
```

- `reactHooks.configs.flat.recommended`：flat config 用的 recommended。另有 `flat['recommended-latest']`（外掛 README 說明為 recommended 加實驗性的 React Compiler 規則；兩者的實際差別以 react.dev 的外掛頁為準）。
- `reactRefresh.configs.vite()`：註冊 `react-refresh/only-export-components`，並開啟 `allowConstantExport` 與 `allowCompoundComponents`（Vite 的 React 外掛支援）。其他預設：`recommended()`、`next()`。
- `only-export-components` 預設只檢查 `.tsx`、`.jsx`；會抱怨 `export *`、匿名預設匯出、class 元件，以及元件檔裡匯出非元件的東西。
- 這份設定是依上述外掛的官方說明組出來的；`create-vite` 的範本檔實際寫法以你新建專案產生的 `eslint.config.js` 為準，兩者的差別通常只是匯入細節。
- ESLint 10 起 JSX 識別字算變數參照，不再需要任何 `jsx-uses-vars` 類補丁。
- 專案本身的建立與目錄見 {% post_link react-19-install React 19 安裝與專案結構 %}。

## Angular

`angular-eslint` 22.8.0 只支援 flat config，peer 要 ESLint 9 或 10、`typescript-eslint ^8`。建議用 CLI 加入：

```bash terminal
ng add angular-eslint
ng add angular-eslint --tseslint-preset=strictTypeChecked
```

第二行指定 typescript-eslint 預設組（型別感知版較強但較慢）。`ng add` 會在 `angular.json` 補上 `"cli": { "schematicCollections": ["angular-eslint"] }`。

官方設定說明的兩個物件：`.ts` 一個、`.html`（含內嵌模板）一個，內嵌模板靠 processor 抽出：

```js eslint.config.js
// Angular CLI 專案預設是 CommonJS，所以用 require
const { defineConfig } = require('eslint/config');
const eslint = require('@eslint/js');
const tseslint = require('typescript-eslint');
const angular = require('angular-eslint');

module.exports = defineConfig([
  {
    files: ['**/*.ts'],
    extends: [
      eslint.configs.recommended,
      tseslint.configs.recommended,
      tseslint.configs.stylistic,
      angular.configs.tsRecommended,
    ],
    // 內嵌在 @Component 的 template 也會用 .html 的規則檢查
    processor: angular.createProcessor(),
    rules: {
      '@angular-eslint/directive-selector': [
        'error',
        { type: 'attribute', prefix: 'app', style: 'camelCase' },
      ],
      '@angular-eslint/component-selector': [
        'error',
        { type: 'element', prefix: 'app', style: 'kebab-case' },
      ],
    },
  },
  {
    files: ['**/*.html'],
    extends: [
      angular.configs.templateRecommended,
      angular.configs.templateAccessibility,
    ],
  },
]);
```

- 官方文件（CONFIGURING_ESLINT）的範例用的是 `tseslint.config(...)` 並展開 `...tseslint.configs.recommended`；`processInlineTemplates` 是 `createProcessor()` 的過時別名。上面改用 `defineConfig`（typescript-eslint 已標示 `config()` 棄用，改用核心的 `defineConfig`），`extends` 直接放陣列不必展開；實際寫法請以你專案裡 `ng add` 產生的 `eslint.config.js` 為準。
- 選擇器前綴（`prefix: 'app'`）要和 `angular.json` 的專案前綴一致。
- 專案結構與 `.prettierrc` 的 Angular 範例見 {% post_link angular-22-foundations Angular 22 基礎 %}。

# ESLint 與 Prettier 分工

## 做法

- ESLint 不管排版，Prettier 不管對錯。
- 用 `eslint-config-prettier` 關掉 ESLint 與 typescript-eslint 的排版類規則，放在陣列最後：

```js eslint.config.mjs
import js from '@eslint/js';
import { defineConfig } from 'eslint/config';
import prettier from 'eslint-config-prettier/flat';

export default defineConfig([
  js.configs.recommended,
  // 放最後；你之後自己寫的規則若放在它後面，會覆蓋它
  prettier,
]);
```

- `/flat` 匯入路徑會附上 `name` 欄位，方便在 config inspector 辨認。
- 只會處理官方外掛名稱：若把 `@typescript-eslint` 註冊成別名（如 `ts`），`ts/indent` 這類規則不會被關。
- 檢查衝突：`npx eslint-config-prettier path/to/main.js`；結束碼 0 沒問題、1 非預期錯誤、2 有衝突規則。
- 特殊規則：`curly`、`max-len`、`quotes`、`no-confusing-arrow`、`no-mixed-operators`、`no-tabs`、`lines-around-comment` 預設被關掉；若自己打開，要按 README 的選項寫（例如 `curly` 不要用 `multi-line`、`quotes` 的引號風格要和 Prettier 的 `singleQuote` 一致）。
- `no-unexpected-multiline`：ESLint 與 Prettier 要分開跑、ESLint 先跑，否則 Prettier 先重排，ESLint 就看不到問題。

## 為什麼不用 eslint-plugin-prettier

- Prettier 官方文件：「generally not recommended」，理由是紅線滿天飛、比單跑 Prettier 慢、多一層出錯。
- typescript-eslint 效能文件也點名它會加重型別 lint 的負擔。
- 取代方式：Prettier 單獨跑（`prettier --check .`、`prettier --write .`），編輯器靠儲存時格式化。
- 仍想在 `eslint --fix` 時一起格式化的舊專案，才用 `eslint-plugin-prettier`（5.5.7 peer：Prettier `>=3.0.0`）；它的 flat config 寫法請以套件 README 為準。

## 取捨

- 格式化規則改放 `@stylistic` 之類外掛，與 Prettier 擇一：不要兩邊都管排版。
- Hexo 這類含 `{% %}` 的 Markdown 不要交給 Prettier，細節見 {% post_link vscode-cursor-settings VS Code／Cursor 設定速查 %}。

# Prettier 設定

## 設定檔與優先順序

支援的檔案，依官方列出的優先順序（前面的贏）：

- `package.json`（或 `package.yaml`）的 `"prettier"` 鍵
- `.prettierrc`（JSON 或 YAML）
- `.prettierrc.json`、`.yml`、`.yaml`、`.json5`
- `.prettierrc.js`、`prettier.config.js`、`.prettierrc.ts`、`prettier.config.ts`（依 `package.json` 的 `type` 用 `export default` 或 `module.exports`）
- `.prettierrc.mjs`、`prettier.config.mjs`、`.mts`
- `.prettierrc.cjs`、`prettier.config.cjs`、`.cts`
- `.prettierrc.toml`

- 從被格式化的檔案所在位置往上找；沒有全域設定檔。
- TypeScript 設定檔需要 Node 22.6.0 以上；Node 24.3.0 以前要加 `--experimental-strip-types`。
- `overrides` 的 `files` 相對於設定檔所在資料夾；沒有斜線的樣式（如 `*.html`）比對任何層級的檔名；`parser` 只能放在 `overrides` 裡，放最上層會停用依副檔名自動判斷。

```json .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "printWidth": 100,
  "overrides": [
    {
      "files": "*.html",
      "options": { "printWidth": 120 }
    }
  ]
}
```

## .editorconfig 與 .prettierrc

- Prettier 會讀專案的 `.editorconfig` 並對應成自己的選項；`.prettierrc` 有寫的選項會蓋過 `.editorconfig`。
- 會對應的屬性：`end_of_line`→`endOfLine`、`indent_style`→`useTabs`、`indent_size` 或 `tab_width`→`tabWidth`、`max_line_length`→`printWidth`；`charset`、`insert_final_newline` 不會讀。
- 編輯器的 `editor.tabSize` 與儲存時格式化的關係見 {% post_link vscode-cursor-settings VS Code／Cursor 設定速查 %}。

```ini .editorconfig
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
max_line_length = 100
```

## 常用選項與預設

選項（3.x 官方預設值）：

- `printWidth`：80
- `tabWidth`：2
- `useTabs`：`false`
- `semi`：`true`
- `singleQuote`：`false`
- `quoteProps`：`"as-needed"`
- `jsxSingleQuote`：`false`
- `trailingComma`：`"all"`（3.0.0 起；2.x 是 `"es5"`）
- `bracketSpacing`：`true`
- `bracketSameLine`：`false`
- `arrowParens`：`"always"`
- `proseWrap`：`"preserve"`
- `htmlWhitespaceSensitivity`：`"css"`
- `endOfLine`：`"lf"`
- `embeddedLanguageFormatting`：`"auto"`
- `singleAttributePerLine`：`false`
- `objectWrap`：`"preserve"`（3.5.0 加入）
- `experimentalTernaries`：`false`
- `experimentalOperatorPosition`：`"end"`
- `vueIndentScriptAndStyle`：`false`

- 團隊能不動就不動，預設值就是共識；最常改的是 `singleQuote`、`printWidth`、`semi`。
- `endOfLine` 預設 `lf`：在 Windows 的 Git 若把換行轉成 CRLF，要統一在 `.gitattributes`，否則 `prettier --check` 會整批報錯。

## .prettierignore

- 放專案根目錄，語法同 `.gitignore`。
- 預設已忽略 `.git`、`.jj`、`.sl`、`.svn`、`.hg` 與 `node_modules`；`--with-node-modules` 可解除 `node_modules`。
- 預設會讀目前資料夾的 `.gitignore` 與 `.prettierignore`；傳了 `--ignore-path` 就「取代」預設，不是追加，可重複傳多個。

```gitignore .prettierignore
dist
coverage
pnpm-lock.yaml
*.min.js
```

- 單處略過：JS 用 `// prettier-ignore`（略過下一個節點）；HTML 用 `<!-- prettier-ignore -->`；Markdown 用 `<!-- prettier-ignore -->`，範圍用 `<!-- prettier-ignore-start -->`／`<!-- prettier-ignore-end -->`（前面各要空一行）；YAML 用 `# prettier-ignore`。

## CLI

- `prettier --check .`：只檢查；0 全部已格式化、1 有檔案沒格式化、2 Prettier 本身出錯。
- `prettier --write .`：直接改寫檔案。
- `prettier --list-different`（`-l`）：只列出會被改的檔名，有差異時結束碼非零。
- `--ignore-unknown`（`-u`）：樣式比到沒有解析器的檔案時略過，不報錯（lint-staged 常用）。
- `--no-error-on-unmatched-pattern`：樣式沒比到任何檔案也不報錯。
- `--cache`：只重新處理有變動的檔案，預設快取檔在 `./node_modules/.cache/prettier/.prettier-cache`；外掛版本不在快取鍵裡，更新外掛要自己刪快取。`--cache-strategy` 可選 `metadata`（較快）或 `content`（預設；clone 後時間戳變了也不會誤判）。
- `--config-precedence`：`cli-override`（預設，命令列選項贏）、`file-override`、`prefer-file`。
- `--log-level`：`error`、`warn`、`log`（預設）、`debug`、`silent`。

# 提交前與 CI

## package.json scripts

```json package.json
{
  "scripts": {
    "lint": "eslint . --max-warnings 0",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "check": "pnpm lint && pnpm format:check"
  }
}
```

## 命令列指令（ESLint）

- `--max-warnings <n>`：預設 `-1`（不檢查警告數）；警告數超過 n 就以非零結束；CI 寫 `0`，等於警告也要處理。
- 結束碼：0 通過；1 有錯誤或警告超過上限；2 設定或內部錯誤。
- `--fix`：直接改檔，只回報修不掉的問題。
- `--cache`：只檢查有變動的檔案，預設寫到目前資料夾的 `.eslintcache`；`--cache-location` 可改位置；`--cache-strategy` 預設 `metadata`，CI 剛 clone 的環境用 `content`。
- `--no-warn-ignored`：被明確傳入的忽略檔不要警告；與 `--max-warnings 0` 並用可避免這類警告造成結束碼 1。
- `--report-unused-disable-directives`：顯示沒作用的 `eslint-disable` 註解（設定檔的 `linterOptions` 預設已是 `warn`）。
- `--concurrency`：多執行緒檢查，數字、`auto`，預設 `off`（主執行緒）。
- `--stats`：把耗時統計傳給 formatter；`--format`（`-f`）預設 `stylish`。
- `--pass-on-no-patterns`：沒給任何檔案樣式時結束碼 0；沒加這個旗標時預設檢查 `.`。
- `--exit-on-fatal-error`：解析失敗時結束碼 2，預設是當作規則違規回報。

## lint-staged 與 husky

做法：只對「這次提交的檔案」跑，不要在 pre-commit 跑整個專案的型別感知 lint。

```bash terminal
pnpm add --save-dev husky lint-staged
pnpm exec husky init
```

`husky init` 會建立 `.husky/pre-commit` 並寫入 `package.json` 的 `prepare`；把 `pre-commit` 內容改成跑 lint-staged（以 init 產生的檔案為準）：

```bash .husky/pre-commit
pnpm exec lint-staged
```

```json package.json
{
  "lint-staged": {
    "*.{js,mjs,cjs,ts,tsx}": [
      "eslint --fix --max-warnings 0 --no-warn-ignored",
      "prettier --write"
    ],
    "*.{json,md,css,html,yml}": "prettier --write --ignore-unknown"
  }
}
```

- 同一個樣式的陣列依序執行，前面成功才跑後面：先 `eslint --fix`，再 `prettier --write`。
- 不同樣式預設同時跑；樣式重疊又都會改檔時會互相搶。官方建議的寫法是用否定樣式避開重疊，例如 `"!(*.ts)": "prettier --write"` 與 `"*.ts": ["eslint --fix", "prettier --write"]`。
- lint-staged 預設先做一份 `git stash` 備份，失敗就還原；任務修改的檔案會自動加回暫存區（`--fail-on-changes` 可改成不自動加）；`--no-stash` 停用備份。
- lint-staged 17.7.0 的 Node 需求是 `>=22.22.1`；Node 版本較舊的專案要鎖舊版 lint-staged。
- `HUSKY=0` 可在特定環境（例如 CI）停用 hooks。

取捨：

- 小團隊、檔案不多：不上 husky，編輯器儲存時修正加 CI 把關就夠，pre-commit 慢反而被人 `--no-verify` 跳過。
- 想在本機擋下：只在 pre-commit 放 lint-staged（只處理暫存檔），CI 才跑全專案。
- 型別感知規則很慢的專案：pre-commit 只跑格式與不含型別資訊的規則，型別感知留給 CI。

## CI 指令

CI 只做「檢查」，不做「改寫」：

```bash terminal
pnpm install --frozen-lockfile
pnpm eslint . --max-warnings 0
pnpm prettier --check .
```

- `eslint` 與 `prettier --check` 分兩個步驟，錯誤訊息才分得清楚；順序無所謂，兩個都要過。
- CI 的 TypeScript 版本與型別檢查另跑 `tsc --noEmit`，不要指望 ESLint 取代它。
- 需要快取：ESLint 加 `--cache --cache-strategy content`、Prettier 加 `--cache`，並把 `.eslintcache` 與 `node_modules/.cache/prettier` 存進 CI 快取。

# 從 eslintrc 搬到 flat config

來自官方 [Migrate to flat config](https://eslint.org/docs/latest/use/configure/migration-guide)：

- `env` → `languageOptions.globals`：匯入 `globals` 套件並展開，如 `{ ...globals.browser, ...globals.node }`；沒有 `env` 屬性。
- `extends` 字串 → 匯入設定再放進陣列（或物件的 `extends`）：核心用 `@eslint/js` 的 `js.configs.recommended`；沒轉換的舊式共享設定才用 `FlatCompat`（`@eslint/eslintrc`）。ESLint 10 的遷移頁特別提醒：使用 `FlatCompat` 的人要升級 `@eslint/eslintrc`。
- `overrides` → 每個物件各自的 `files`：`files` 一定要是陣列；沒寫 `files` 的物件預設套到 `**/*.{js,mjs,cjs}`。
- `.eslintignore`、`ignorePatterns` → 只含 `ignores` 的物件（用 `globalIgnores`）：樣式要加 `**/` 才會比對子資料夾（如 `**/temp.js`）；點開頭的檔案不再預設被忽略。
- `parser` → `languageOptions.parser`（匯入解析器模組）。
- `plugins` → 物件：匯入外掛並指定名稱 `plugins: { jsdoc }`。
- `root` → 沒有對應；flat config 等同永遠 `root: true`。
- `noInlineConfig`、`reportUnusedDisableDirectives` → 搬到 `linterOptions`。
- `/* eslint-env */` 註解 → `/* global describe, it */` 註解，或設定裡的 `globals`；ESLint 10 會把 `eslint-env` 註解當錯誤。
- `--ignore-path` 已移除 → `includeIgnoreFile()`。
- 要檢查哪些副檔名：由 `files` 決定，預設只有 `.js`、`.cjs`、`.mjs`；不再靠命令列選項指定副檔名。
- 起手：`npx @eslint/migrate-config .eslintrc.json` 會產生起始的 `eslint.config.js`；官方說對 `.eslintrc.js` 效果不好。

對照範例：

```js .eslintrc.cjs
// 舊：eslintrc（ESLint 10 已不讀）
module.exports = {
  root: true,
  env: { browser: true, node: true },
  extends: ['eslint:recommended', 'plugin:@typescript-eslint/recommended'],
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  ignorePatterns: ['dist/'],
  overrides: [
    { files: ['*.test.ts'], rules: { '@typescript-eslint/no-explicit-any': 'off' } },
  ],
};
```

```js eslint.config.mjs
// 新：flat config，同樣的意思
import js from '@eslint/js';
import { defineConfig, globalIgnores } from 'eslint/config';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default defineConfig([
  globalIgnores(['dist/']),
  {
    files: ['**/*.{js,ts}'],
    extends: [js.configs.recommended, tseslint.configs.recommended],
    languageOptions: { globals: { ...globals.browser, ...globals.node } },
  },
  {
    files: ['**/*.test.ts'],
    rules: { '@typescript-eslint/no-explicit-any': 'off' },
  },
]);
```

- `parser`、`plugins` 不用自己寫：`tseslint.configs.recommended` 已經內含 `base`，設好了解析器與外掛。

# Biome 與 Oxc 的取捨

- 本站另一篇 {% post_link vscode-extension VS Code／Cursor 擴充套件速查 %} 已提到：新專案可評估 Biome（`biomejs.biome`）或 Oxc（`oxc.oxc-vscode`）取代 ESLint 加 Prettier，不要和舊鏈混用。
- 查證時的最新版：`@biomejs/biome` 2.6.10、`oxlint` 1.97.0、`oxfmt`（Oxc 的格式化工具）0.82.0。
- 取捨：這兩者把 lint 與格式化放進同一個工具、設定較少；代價是外掛與規則生態沒有 ESLint 完整，沒有 typescript-eslint 的型別感知規則與 `angular-eslint`、`eslint-plugin-react-hooks` 這類框架規則時，要看它們各自的對應規則是否足夠。
- 選 ESLint 10 加 Prettier 3 的情況：需要 typescript-eslint 的型別感知規則、Angular 或 React 的專用規則、既有專案已有大量自訂規則或外掛。
- 規則覆蓋率與格式化輸出與 Prettier 的相容程度，以各專案的官方文件為準，本篇沒有逐項比對。

# 專有名詞中英對照

## 版本與需求

- 設定檔格式（flat config）：ESLint 9 起預設、10 起唯一支援的 `eslint.config.*` 格式
- 舊式設定（eslintrc）：`.eslintrc.*` 與 `.eslintignore`，ESLint 10 已移除
- 型別剝除（type stripping）：Node 直接執行 `.ts` 時移除型別註記
- 對等依賴（peer dependency）：套件宣告「需要你另外安裝」的相容版本範圍

## eslint.config 結構

- 設定物件（configuration object）：設定陣列裡的一個物件
- 全域忽略（global ignores）：只含 `ignores` 的物件，可忽略整個資料夾
- 延伸（extends）：把其他設定併入目前物件
- 解析器（parser）：把原始碼轉成語法樹，預設 espree
- 內嵌設定註解（inline config comment）：`/* eslint-disable */` 這類註解

## typescript-eslint

- 型別感知規則（type-aware rules）：需要 TypeScript 型別資訊才能判斷的規則
- 專案服務（project service）：TypeScript 的語言服務，用 `projectService` 啟用
- 共享設定（shared config）：套件提供的現成規則組，如 `recommended`

## React 與 Angular

- Hooks 規則（Rules of Hooks）：React 對 Hooks 呼叫位置的限制
- 快速重新整理（Fast Refresh）：修改元件後保留狀態的熱更新
- 處理器（processor）：把檔案內嵌片段（如內嵌模板）抽出來另行檢查

## Prettier 與提交前

- 程式碼格式化工具（code formatter）：Prettier，只管排版
- 衝突規則關閉設定（eslint-config-prettier）：關掉與 Prettier 衝突的 ESLint 規則
- 提交前掛鉤（pre-commit hook）：`git commit` 前自動執行的腳本
- 暫存檔檢查（lint-staged）：只對已加入暫存區的檔案執行指令
