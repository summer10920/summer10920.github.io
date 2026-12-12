---
title: 'Hexo 8.1.2 與 NexT 8.23.2 維護速查：pnpm、_config.next.yml、patch-package 與 GitHub Actions'
categories:
  - 工具與其他
  - 開發工具
tag:
  - Hexo
date: 2027-04-02 12:00:00
---

![](assets/images/banner/hexo.png)

查這個站台現在怎麼維護：版本鎖在哪、本機怎麼預覽、套件與 NexT 怎麼升級、客製放在哪、補丁怎麼重做、CI 怎麼每天上架新文。每一項都以本站 repo 的設定檔為準，外部行為附官方文件連結。

<!-- more -->

2021 年 Hexo 5／Node 16 時期的做法見 {% post_link hexo-5-upgrade Hexo 4.2 → 5.4 升級與維護紀錄 %}。那篇的 `npm-upgrade`、手動升級 `nib`、另名 clone 新版 NexT 再逐項比對設定，現在都不用了，差異放在文末「舊版做法的現況」。

{% note warning %}
**範例的跑法**
文中的指令是「該怎麼做」的備忘，請在自己的專案目錄執行。升級與重做補丁會改動 `package.json`、`pnpm-lock.yaml`、`patches/`，建議先確認工作區乾淨再動手。
{% endnote %}

# 現行版本與鎖定位置

先看結論：每個項目寫在哪個檔案、由誰決定實際版本。

- Hexo 8.1.2：`package.json` 寫範圍 `^8.1.2`，實際版本由 `pnpm-lock.yaml` 鎖定。
- hexo-cli 4.3.2：同上，範圍 `^4.3.2`。
- NexT 8.23.2：不是套件，是直接放在 `themes/next` 的原始碼，版本看 `themes/next/package.json` 的 `version`，由 git 追蹤（見「NexT 客製策略」）。
- pnpm 12.10.1：`package.json` 的 `packageManager` 欄位，同一個版本也寫在 `.github/workflows/pages.yml`，兩處要一起改。
- Node.js：`.nvmrc` 之類的檔案沒有；CI 寫死 Node 24（`pages.yml`），本機要符合 Hexo 8 的最低需求 20.19.0（`node_modules/hexo/package.json` 的 `engines`，官方安裝頁也寫 Hexo 8.0 起需要 20.19.0）。

其他主要套件的鎖定版本（以 `pnpm-lock.yaml` 為準）：

- hexo-renderer-marked 6.3.0（`package.json` 用 `~6.3.0`，只吃修補版）
- hexo-renderer-stylus 3.0.1，底下是 stylus 0.62.0 與 nib 1.2.0
- hexo-generator-searchdb 1.5.0
- hexo-hide-posts 0.4.3
- hexo-word-counter 0.2.2，上面套了補丁（見「patch-package」）
- patch-package 8.0.1

```json package.json
{
  "packageManager": "pnpm@12.10.1",
  "hexo": { "version": "8.1.2" }
}
```

- `packageManager`：pnpm 依官方文件，在不同版本下執行時會切到這個欄位釘選的版本；pnpm 12 還會把解析結果寫進 `pnpm-lock.yaml` 最上面的 `packageManagerDependencies`。
- `hexo.version`：`hexo init` 留下的欄位，不是鎖版本用；實際版本以 `dependencies` 加 lockfile 為準。
- `readme.md` 的依賴與版本段落（Hexo 7.3.0、`npm install`）是舊資訊，以 `package.json` 為準。

官方資料：[Hexo 安裝需求](https://hexo.io/docs/#Requirements)、[pnpm package.json 欄位](https://pnpm.io/package_json)。

Hexo 8 的變更：

- Hexo 8.0.0 的 release notes 列出的破壞性變更是移除 Node.js 16 與 18 支援；Hexo 8 要 Node 20.19.0 以上。官方：[Hexo v8.0.0 release](https://github.com/hexojs/hexo/releases/tag/v8.0.0)
- 外掛相容：Hexo 8 不會自動啟用 hexo-hide-posts 針對 Hexo 7 的相容修補（外掛預設值是 `hexo.version.startsWith('7')`），本站在 `_config.yml` 明寫 `hide_posts.hexo_7_compatibility_patch: true`，細節見「文章與上架機制」。

# 本機預覽與指令

`package.json` 的 scripts：

```json package.json
{
  "scripts": {
    "start": "hexo server --config _config.yml,_config.local.yml",
    "restart": "hexo clean && hexo generate",
    "build": "hexo generate",
    "clean": "hexo clean",
    "deploy": "hexo deploy",
    "postinstall": "patch-package"
  }
}
```

- `pnpm start`：啟動預覽伺服器，預設 `http://localhost:4000/`；同時載入 `_config.yml` 與 `_config.local.yml`，後者只有 `future: true`，所以未來日期的文章在本機看得到。
- `pnpm build`：`hexo generate`，輸出到 `public/`；只讀 `_config.yml`，所以 `future: false` 生效。
- `pnpm restart`：名字像重啟伺服器，實際是 `hexo clean && hexo generate`，清快取與 `public/` 後重新產生；畫面異常、改了主題或設定卻沒反映時用。
- `pnpm clean`：只做 `hexo clean`，刪掉 `db.json`（快取）與 `public/`。
- `pnpm run deploy`：`hexo deploy`；要寫 `run`，因為 `pnpm deploy` 是 pnpm 內建的別的指令。正式站實際走 CI（見「CI 每日重建」），這個 script 與 `_config.yml` 的 `deploy:`（hexo-deployer-git）是保留的舊路徑。
- `postinstall`：每次 `pnpm install` 後跑 `patch-package`，把 `patches/` 套進 `node_modules`。

官方文件：[Hexo 指令](https://hexo.io/docs/commands.html)

## 多份設定檔怎麼合併

- `--config a,b` 的清單中間不能有空白，後面的檔案優先；Hexo 會把合併結果寫成 `_multiconfig.yml`（官方文件：[Hexo 設定](https://hexo.io/docs/configuration.html)）。
- 本站的 `_multiconfig.yml` 在 repo 裡，是 `pnpm start` 產生的合併結果，內容含 `future: true`；不要手改。CI 與 `pnpm build` 不讀它，所以不會影響正式站。
- 為什麼不直接把 `_config.yml` 改成 `future: true`：正式建置會把還沒到期的文章也輸出。本機預覽的差異只放在 `_config.local.yml`。

## 為什麼預覽用自己開著的 localhost:4000

- 維持一個開著的伺服器，改檔後它會自己重新載入；再開第二個 `hexo server` 得換埠，也多一份行程要管。
- 改 `source/_data/loki-theme.styl`、`source/_data/languages.yml` 這類在伺服器啟動時才載入的檔案要重啟伺服器（`loki-theme.md` 的說明）。
- 不需要用 `pnpm clean` 當作日常動作；真的怪再用 `pnpm restart`。

# 套件升級流程

流程：看過時 → 升 → 驗證。pnpm 12 的指令語意以官方文件為準。

## 看哪些過時

```bash 檢查過時套件
pnpm outdated
```

- 預設表格輸出 Current（`node_modules` 裡的版本）與 Latest（範圍解析結果與 `latest` dist-tag 的較高者）；有任何過時項目時結束碼是 1，用在 CI 要注意。
- 只看範圍內可升的：`pnpm outdated --compatible`；要機器可讀：`--format json`。
- 官方：[pnpm outdated](https://pnpm.io/cli/outdated)

## 怎麼升

```bash 升級套件
# 範圍內升到最新（^8.1.2 這種範圍會保留符號）
pnpm update

# 互動式挑選要升哪些，可跨過 package.json 的範圍上限
pnpm update --interactive --latest

# 只升單一套件
pnpm update hexo-generator-searchdb
```

- `pnpm update`：在 `package.json` 宣告的範圍內升到最新，並把新版本寫回，運算子（`^`、`~`）保留。
- `--latest`（`-L`）：改看 `latest` tag，可以跨 major 版。
- `--interactive`（`-i`）：列出過時項目讓你挑。
- 官方：[pnpm update](https://pnpm.io/cli/update)
- `hexo-renderer-marked` 在 `package.json` 是 `~6.3.0`，`pnpm update` 不會升到 6.4；要升得手動放寬範圍，並先看渲染結果有沒有變。
- Hexo major 升級（例如 8 到 9）：先讀官方 release notes 與 Node 最低需求，再升 `hexo`，最後檢查外掛是否宣告支援新版。

## 升完驗證

1. `pnpm install`：確認 `postinstall` 的補丁有套上、沒有 build 腳本相關的錯誤。
2. `pnpm restart`：從乾淨狀態完整產生一次；看終端機有沒有 deprecated 設定、外掛警告。
3. `pnpm start` 開 `http://localhost:4000`：看首頁、一篇含程式碼區塊與 `note` 的文章、標籤與分類頁、搜尋。
4. 字數統計與閱讀時間有出現且格式對（受補丁影響，見「patch-package」）。
5. 隱藏文章（`hidden: true`）沒有出現在列表、標籤、分類裡。
6. `pnpm-lock.yaml` 與 `package.json` 一起 commit；CI 用 `--frozen-lockfile`，只改其中一個會在 CI 失敗。

# NexT 客製策略

結論：`themes/next` 保持跟官方一致，所有客製放在站台端；升級時整個資料夾換成官方新版，客製不會被蓋掉。

- 主題原始碼直接放在 `themes/next`，由本 repo 的 git 追蹤（不是 submodule，專案裡沒有 `.gitmodules`）；`_config.yml` 設 `theme: next`。資料夾不帶版本號，所以 `_config.next.yml` 的檔名不必隨版本改。
- 設定覆寫：根目錄 `_config.next.yml`。Hexo 官方的合併優先序是 `_config.yml` 裡的 `theme_config`（最高）、`_config.[theme].yml`（Hexo 5.0.0 起）、主題自己的 `_config.yml`（最低），巢狀物件逐鍵合併。官方：[Hexo 設定](https://hexo.io/docs/configuration.html)
- NexT 官方也建議用 `_config.next.yml`，因為直接改 `themes/next/_config.yml` 會在升級時被覆蓋。官方：[NexT 設定](https://theme-next.js.org/docs/getting-started/configuration)
- `_config.next.yml` 只寫與官方預設不同的項目；新增設定時從 `themes/next/_config.yml` 複製該區塊。

## 各檔案的角色

- `_config.next.yml`：主題設定；其中 `custom_file_path` 指向下面幾個注入點。
- `source/_data/head.njk`：載入 Google 字型與 `/assets/css/loki.css`（`custom_file_path.head`）。
- `source/_data/body-end.njk`：載入文字雲套件與 `/assets/js/loki-theme.js`（`custom_file_path.bodyEnd`）。
- `source/_data/loki-theme.styl`：覆蓋 NexT 的 Stylus 變數（品牌色、字級、行高、內容寬度、標籤雲色階），載入在官方變數之後（`custom_file_path.variable`）。
- `inject/loki-theme.njk`：頁尾版權列模板（`custom_file_path.footer`）；官方那一行用 `footer.copyright: false` 關掉。放在 `inject/` 而不是 `source/_data/`，因為 Hexo 會把 `source/_data/` 的檔案當資料處理，裡面有模板語法會報錯（`loki-theme.md`）。
- `source/_data/languages.yml`：覆蓋主題語言字串，只寫與官方不同的。
- `source/assets/css/loki.css`：CSS 入口，用 `@import` 列出 `base/`（與 NexT 結構無關）與 `loki-theme/`（依賴 NexT 的 class，依區塊分檔）；匯入順序就是層疊順序。
- `source/assets/js/loki-theme.js`：站台所有 JS（橫幅文字雲、計數千分位等）。
- `source/_data/styles.styl`：NexT 的 `style` 注入點，本站沒有啟用；`custom_file_path` 裡沒有列它。

樣式與驗收細節見 `loki-theme.md`（repo 內文件），本篇只講維護流程。

## 升級 NexT 時哪些會衝突

- 不會衝突：`themes/next` 整個換成新版，因為裡面沒有任何本站修改。
- 要檢查設定名稱：`_config.next.yml` 的每個鍵在新版 `themes/next/_config.yml` 是否還在、有沒有改名；留意 `google_analytics`（本站值是已停用的 Universal Analytics 代碼）與 `vendors.busuanzi`（本站改指向 vercount）。
- 要檢查 Stylus 變數：`loki-theme.styl` 用到的變數在新版 `themes/next/source/css/_variables/base.styl` 還在不在；新版若新增了用舊字級先算好的衍生變數，要補上。
- 要檢查結構依賴：`source/assets/css/loki-theme/` 與 `loki-theme.js` 依賴的 class 與標記（清單在 `loki-theme.md` 的「站台端依賴主題的哪些東西」）；`inject/loki-theme.njk` 依賴 `theme.footer.*` 與 `config.author`。
- 注意 v8 之後的搬移：NexT 官方升級頁記載 8.0.0 起 `next/source/lib` 的函式庫移到 `@next-theme/plugins`。官方：[NexT 升級](https://theme-next.js.org/docs/getting-started/upgrade)

升級的實際順序：

1. 先建置一份當基準，把 `public/` 複製到別處（例如 `pnpm restart` 後複製）。
2. 用官方新版內容取代 `themes/next`，再用 `git status`／`git diff` 確認沒有殘留的舊檔。
3. 逐項對照上面四個檢查點。
4. 再建置一次，與基準比對 `css/main.css` 與 `index.html`（`loki-theme.md` 的驗收方法）；連結顏色每次建置會隨機，差異屬正常。
5. `pnpm start` 到瀏覽器看一輪：頁首橫幅、側欄、程式碼區塊複製鈕、頁尾統計、搜尋、Mermaid、Fancybox、隱藏文章。

## 與舊文「另名 clone 新版再比對」的差異

- 舊做法：`git clone` 到 `themes/next-v8.7.0`，改 `theme:`，再比對兩份 `_config.yml` 把設定改回去。當時客製直接改在主題檔裡，所以必須人工比對。
- 現做法：客製全在站台端，主題檔等於官方；升級是「換資料夾內容、檢查名稱」，不用逐項搬設定。
- 取捨：現做法省掉比對，也不用每版改 `theme:` 與設定檔名；代價是主題更新不是用套件管理員，要自己取得官方原始碼，也要靠 git diff 確認替換乾淨。NexT 官方文件也提到可用 git 或 npm 取得主題；本站採 in-tree，好處是主題原始碼就在專案裡，可直接查閱與用 git 比對。
- 若回頭去改 `themes/next` 的檔案，升級就會衝突，回到舊做法的痛點；需要新的客製先找 `custom_file_path` 注入點或 CSS／JS。

# patch-package

結論：`hexo-word-counter` 0.2.2 靠補丁才在本站運作與顯示想要的格式；補丁檔是 `patches/hexo-word-counter+0.2.2.patch`，由 `postinstall` 的 `patch-package` 套用。

## 補丁在修什麼

補丁改了該套件的兩個檔案：

- `index.js`：原本 `require('./index.node')` 載入預先編譯的 Rust 原生模組。補丁改成用 JavaScript 的 `Intl.Segmenter`（單字粒度）統計，先濾掉 Markdown 連結 `](...)` 的網址部分，再計算「像單字」的片段數；補丁內的註解說明這是仿照 Rust 版的算法，因為預編譯檔下載不到、也沒有 Cargo。
- `lib/helper.js`：
  - `getSymbols`：`post.length` 不是數字時回傳 0。
  - 閱讀時間：原本是 `Math.round(符號數 / wpm)` 分鐘；改成 `Math.round(符號數 / (awl * wpm) * 60)` 秒，輸出 `HH:MM:SS`，其中 `awl`（平均字長）與 `wpm` 來自 `_config.yml` 的 `symbols_count_time`（本站 `awl: 2`、`wpm: 275`）。
  - 字數：原本超過 999 顯示成 `1.1k`、`11k`，改成 `toLocaleString()` 的千分位完整數字；全站總字數、總閱讀時間同理。
- 主題端在 `themes/next/layout/_partials/post/post-meta.njk` 與 `footer.njk` 呼叫 `symbolsTime`、`symbolsCountTotal`，並傳入 `awl` 與 `wpm`，所以補丁的公式會被用到。

## allowBuilds 的意義

```yaml pnpm-workspace.yaml
allowBuilds:
  hexo-util: false
  hexo-word-counter: false
```

- `allowBuilds` 是 pnpm 的設定：決定哪些相依套件的安裝腳本（`preinstall`、`install`、`postinstall`）可以執行，`true` 允許、`false` 封鎖；沒列出的套件預設視為未審核，`strictDepBuilds`（預設 `true`）下會讓安裝以非零碼結束。官方：[pnpm build 設定](https://pnpm.io/settings/build)
- 兩個套件都明寫 `false`，是「已審核、決定不執行」，所以安裝不會被未審核的腳本擋住，也不會真的跑它們。
- 對 `hexo-word-counter` 的實際效果：它的 `postinstall.js` 會嘗試下載預編譯的 `index.node`，失敗再用 Cargo 本地編譯；封鎖之後這個腳本不執行，`node_modules/hexo-word-counter` 裡不會有 `index.node`，所以補丁才必須把 `require('./index.node')` 換掉。
- 新增依賴出現 build 腳本時，pnpm 會把它以佔位值加進這個檔案，要自己決定 `true` 或 `false`。

## 升級該套件時怎麼重做補丁

補丁檔名帶版本（`+0.2.2`）。升到 0.2.3 之後，檔名與實際版本不一致，patch-package 會警告補丁可能不適用；官方說明是版本變動時會明顯提示你確認修正是否還成立。官方：[patch-package](https://github.com/ds300/patch-package)

```bash 重做補丁
# 1. 升級套件
pnpm update hexo-word-counter

# 2. 檢查新版 index.js、lib/helper.js 與舊補丁的差別
#    node_modules/hexo-word-counter/ 底下的檔案是「新版原始碼」

# 3. 把補丁的三件事重新改上去（Intl.Segmenter 計數、秒數時間格式、千分位字數）

# 4. 重新產生補丁
pnpm exec patch-package hexo-word-counter

# 5. 刪掉舊的 patches/hexo-word-counter+0.2.2.patch，commit 新檔
```

- 重做後執行 `pnpm install`，確認 `postinstall` 套得上，再用「升完驗證」的字數與閱讀時間項目檢查頁面。
- 新版若已內建 JS 計數、不再需要 `index.node`，就可以不做補丁，並移除 `allowBuilds` 的對應列與補丁檔。
- patch-package 的 README 提到 pnpm 與 Yarn v2 以上有原生補丁指令（`pnpm patch`），本站維持 patch-package 加 `postinstall`；`pnpm-lock.yaml` 沒有 `patchedDependencies`，補丁完全靠 `postinstall` 套用，所以不要用 `--ignore-scripts` 安裝。

# 文章與上架機制

結論：`future: false` 讓未來日期的文章不輸出；CI 每天重建一次，到期的文章自然上架。

- `_config.yml`：`future: false`（Hexo 官方預設是 `true`，本站明寫關掉）。
- `date` 設在未來的文章：`pnpm build` 與 CI 不會輸出，`pnpm start` 因 `_config.local.yml` 看得到。
- 時刻：建議寫 `12:00:00`（`timezone: "Asia/Taipei"`）。晚上 23:00 的重建當天就會收進去。
- 一批多篇：`date` 要錯開，預設每 4 天一篇；全設同一天會在同一次重建一起上架，列表頂端被洗版，也失去分批的意義。
- `updated`：內容最後修改時間，不影響上架，排程只看 `date`。

## 隱藏文章：hexo-hide-posts

```yaml 文章 front matter
hidden: true
```

- 隱藏的文章不會出現在首頁、封存、分類、標籤、搜尋等列表，並加上 `noindex` meta；知道網址的人仍看得到。外掛 README 的說明：[hexo-hide-posts](https://github.com/next-theme/hexo-hide-posts)
- 查有哪些被隱藏：`pnpm exec hexo hidden:list`。
- 要整篇不渲染就改用草稿，不是 `hidden`。

```yaml _config.yml
# Hexo 8 不會自動啟用 Hexo 7 的相容修補；沒開的話隱藏文章的標籤與分類會出現在清單
hide_posts:
  hexo_7_compatibility_patch: true
```

- 外掛這個旗標的預設值是 `hexo.version.startsWith('7')`，在 Hexo 8 就是 `false`；開啟後它會把 tags 與 categories 的本機變數還原成「略過零篇文章」的行為（外掛原始碼 `lib/applyPatch.js` 註明是回復 Hexo 7 的改動）。
- 驗收：升級 Hexo 或這個外掛後，確認只有隱藏文章才有的標籤，不會出現在標籤頁。

## CI 每日重建

`.github/workflows/pages.yml` 逐段：

```yaml .github/workflows/pages.yml
on:
  push:
    branches:
      - master
  schedule:
    - cron: "0 15 * * *"
  workflow_dispatch:
```

- 三種觸發：推送到 `master`、每天 UTC 15:00（台北時間 23:00，UTC+8）、在 Actions 頁手動重跑。
- 排程觸發的是預設分支上的 workflow；沒有 push 也會重建，所以到期文章不必手動處理。

```yaml .github/workflows/pages.yml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          submodules: recursive
      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 12.10.1
      - name: Use Node.js 24
        uses: actions/setup-node@v4
        with:
          node-version: "24"
          cache: pnpm
      - name: Install Dependencies
        run: pnpm install --frozen-lockfile
      - name: Build
        run: pnpm run build
      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public
```

- `actions/checkout@v4`：用內建的 `GITHUB_TOKEN` 取得原始碼；`submodules: recursive` 是通用設定，本站沒有 `.gitmodules`，目前不起作用。
- `pnpm/action-setup@v4`，`version: 12.10.1`：安裝 pnpm。這個步驟要排在 `setup-node` 之前，因為 `cache: pnpm` 需要 pnpm 已存在。官方 README 說 `version` 可省略，省略時改讀 `packageManager`；兩處都寫時誰優先文件沒有說，所以本站讓兩邊永遠相同（都是 12.10.1）。官方：[pnpm/action-setup](https://github.com/pnpm/action-setup)。README 範例用的是 v6，本站仍用 v4，要升時再單獨驗證。
- `actions/setup-node@v4`，Node 24：符合 Hexo 8 的 20.19.0 下限；`cache: pnpm` 快取 pnpm 的套件儲存庫。
- `pnpm install --frozen-lockfile`：lockfile 與 `package.json` 不同步就失敗，不會偷偷改 lockfile。官方文件說 CI 環境預設就是 `true`，明寫是為了不依賴環境偵測。官方：[pnpm install](https://pnpm.io/cli/install)
- `pnpm run build`：`hexo generate`，只讀 `_config.yml`，所以 `future: false` 生效。
- `actions/upload-pages-artifact@v3`：把 `./public` 打包成 Pages 要用的 artifact。

```yaml .github/workflows/pages.yml
  deploy:
    needs: build
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

- `needs: build`：等建置完成才部署。
- `permissions`：官方要求 `pages: write`（建立部署）與 `id-token: write`（OIDC 身分驗證）。
- `environment: github-pages`：官方建議的環境名稱；`url` 取部署輸出的網址。官方：[actions/deploy-pages](https://github.com/actions/deploy-pages)
- 倉庫的 Pages 來源要設成 GitHub Actions，這是 repo 設定頁的選項，不在檔案裡，部署失敗時先確認它。

# 常見故障與排查

只列從 repo 與官方文件能確認的項目。

## 安裝與版本

- CI 的 `pnpm install --frozen-lockfile` 失敗：`package.json` 與 `pnpm-lock.yaml` 不同步。本機執行 `pnpm install`，把更新後的 lockfile 一起 commit。
- 安裝以非零碼結束、訊息提到未審核的建置腳本：新依賴帶有 build 腳本，不在 `allowBuilds` 裡。看 pnpm 加進 `pnpm-workspace.yaml` 的佔位列，決定 `true` 或 `false`。
- `hexo` 指令在本機啟動失敗或語法錯誤：Node 版本低於 20.19.0。本站沒有鎖定 Node 的檔案，用 `node --version` 確認。
- pnpm 版本不一致：`package.json` 的 `packageManager` 與 workflow 的 `version` 要同值。
- 字數統計消失或格式變回 `11k`、`mins.`：補丁沒套上（用了 `--ignore-scripts`，或升級後補丁檔名版本不符），回「patch-package」。

## 內容與搜尋

- 隱藏文章的標籤、分類出現在清單：檢查 `_config.yml` 的 `hide_posts.hexo_7_compatibility_patch` 是否仍為 `true`。
- 新文章本機看得到、線上看不到：`date` 還在未來，或剛過 23:00 的重建；到 Actions 頁手動跑 `workflow_dispatch` 可以立即重建。
- 搜尋沒有結果：搜尋索引由 hexo-generator-searchdb 產生。本站沒有 `search:` 設定，用外掛預設值：輸出 `search.json`、只索引文章（`field: post`）、含全文（`content: true`）、移除 HTML 標籤（`format: striptags`）。NexT 的 `scripts/helpers/next-config.js` 讀 `config.search.path` 當搜尋頁的資料路徑，所以兩邊自動一致。檢查點：
  - `pnpm-lock.yaml` 與 `package.json` 都有 `hexo-generator-searchdb`；沒裝時瀏覽器 Console 會出現「`hexo-generator-searchdb` plugin is not installed!」（NexT 的 `local-search.js`）。
  - `_config.next.yml` 的 `local_search.enable` 是 `true`（NexT 預設 `false`）。
  - 建置後 `public/search.json` 存在。
  - 外掛設定選項見 [hexo-generator-searchdb](https://github.com/next-theme/hexo-generator-searchdb)
- 改了 `custom_file_path` 指向的 `.styl`、`languages.yml` 沒生效：重啟 `pnpm start`；仍異常再 `pnpm restart`。

## 舊版做法的現況

- Stylus 與 `circular dependency` 警告（`Accessing non-existent property 'lineno'…`）：已過時。那是 Hexo 5／Node 16 時期 `nib` 0.54.5 的問題；現在 lockfile 是 hexo-renderer-stylus 3.0.1、stylus 0.62.0、nib 1.2.0，不必再手動升級 `nib`。
- `use_date_for_updated` 改名 `updated_option`：舊文的升級提示；本站 `_config.yml` 早已使用 `updated_option: false`。
- `npm-upgrade`、`npm update`：改用 `pnpm outdated`、`pnpm update`。
- 另名 clone NexT 再比對設定：改為「`themes/next` 保持官方版，設定放 `_config.next.yml`」。
- 把自訂 JS 放進 `themes/next/source`、改 `layout/_layout.njk`：已不改主題檔；JS 放 `source/assets/js/`，由 `body-end.njk` 載入。
- `hide_posts` 的 `filter: lokihide`：舊文示範的是可改關鍵字；本站目前用預設的 `hidden`。

# 專有名詞中英對照

## 版本與鎖定

- 套件管理員（package manager）：pnpm
- 鎖定檔（lockfile）：`pnpm-lock.yaml`，固定每個套件的實際版本
- 版本範圍（version range）：`^8.1.2`（可升到下一個 major 之前）、`~6.3.0`（只升修補版）
- 發佈標籤（dist-tag）：npm 套件的 `latest` 這類指向某版本的標籤
- 引擎需求（engines）：套件宣告可用的 Node.js 版本

## 本機預覽與指令

- 設定合併（config merge）：`--config` 傳入多份設定檔，後者優先
- 未來文章（future posts）：`date` 在未來的文章，由 `future` 設定決定是否輸出
- 靜態網站產生（generate）：`hexo generate`，輸出 `public/`

## 套件升級

- 過時套件（outdated packages）：`pnpm outdated` 列出的、有更新版本的套件
- 互動式升級（interactive update）：`pnpm update --interactive`

## NexT 客製策略

- 備用主題設定（alternate theme config）：`_config.next.yml`，覆蓋主題預設設定
- 自訂檔案注入點（custom file injection point）：`custom_file_path` 底下的各項
- 模板（template）：`.njk`（Nunjucks）檔，輸出 HTML 片段
- 就地放置（in-tree）：主題原始碼直接放在專案 git 裡，不是 submodule 或 npm 套件

## patch-package

- 補丁（patch）：對 `node_modules` 內套件檔案的修改記錄
- 建置腳本（build script）：套件在安裝時執行的 `preinstall`、`install`、`postinstall`
- 允許建置清單（allowBuilds）：pnpm 設定，逐套件允許或封鎖建置腳本
- 原生模組（native addon）：`.node` 檔，預編譯的原生程式碼
- 單字切分（word segmentation）：`Intl.Segmenter` 依語言規則切出單字

## 文章與上架機制

- 隱藏文章（hidden post）：`hidden: true`，不進列表、標籤、分類、搜尋
- 排程觸發（scheduled workflow）：GitHub Actions 的 `schedule`（cron）
- 凍結鎖定檔安裝（frozen lockfile install）：`--frozen-lockfile`，lockfile 不同步就失敗
- 頁面構件（Pages artifact）：上傳給 GitHub Pages 部署用的 `public/` 打包檔
- 部署環境（environment）：GitHub Actions 的 `github-pages`

## 常見故障與排查

- 搜尋索引（search index）：hexo-generator-searchdb 產生的 `search.json`
- 本機搜尋（local search）：NexT 的 `local_search`，在瀏覽器端查索引
