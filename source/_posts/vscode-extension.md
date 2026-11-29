---
title: "VSCode / Cursor：建議安裝的擴充套件"
categories:
  - 工具與其他
  - 開發工具
tag:
  - VSCode
  - Cursor
date: 2026-11-29 12:00:00
updated: 2026-11-29 10:15:00
hidden: false
---

![](assets/images/banner/vscode-cursor.png)

依用途列出值得裝的擴充套件（含套件 ID）。先查是否已內建（見 {% post_link vscode-cursor-settings %}），再依技術條件加裝；設定與快捷鍵見同系列另兩篇。

<!-- more -->

# 建議安裝

格式：`名稱（ID）：做什麼；何時不要`。裝之前先想三件事：功能是否已內建（見 {% post_link vscode-cursor-settings %}）、套件是否仍有維護、你的編輯器市集找不找得到。

```bash install-extension.sh
cursor --install-extension esbenp.prettier-vscode
# VSCode 把 cursor 換成 code
```

## 通用底座

- Prettier（`esbenp.prettier-vscode`）：格式化 HTML／CSS／JS／TS／JSON 等；請指定 `editor.defaultFormatter`。Hexo 含 `{% %}` 的 Markdown 不要用它當預設，改 Markdown All in One
- ESLint（`dbaeumer.vscode-eslint`）：JS／TS 檢查；與 Biome 擇一，勿混用雙格式化
- EditorConfig（`EditorConfig.EditorConfig`）：讀 `.editorconfig` 統一縮排與換行
- Error Lens（`usernamehw.errorlens`）：診斷顯示在該行後方
- Code Spell Checker（`streetsidesoftware.code-spell-checker`）：變數／註解英文拼字
- Material Icon Theme（`PKief.material-icon-theme`）：檔案類型圖示
- Chinese (Traditional) Language Pack（`MS-CEINTL.vscode-language-pack-zh-hant`）：介面繁中

## 選用（有痛點再裝）

- Project Manager（`alefragnani.project-manager`）：多專案切換
- Better Comments（`aaron-bond.better-comments`）：`TODO`／`!`／`?` 註解上色
- WakaTime（`WakaTime.vscode-wakatime`）：統計寫碼時間
- YAML Sort（`PascalReitermann93.vscode-yaml-sort`）：YAML 依鍵排序（如 Hexo `_config.yml`）


# 依情境加裝

## 有 Tailwind／切版預覽

- Tailwind CSS IntelliSense（`bradlc.vscode-tailwindcss`）：class 補全與衝突提示；排序靠專案 npm `prettier-plugin-tailwindcss`。設定需開字串建議，見 {% post_link vscode-cursor-settings %}
- HTML CSS Support（`ecmel.vscode-html-css`）：依專案 CSS／CDN 補 class；Bootstrap 可把 CDN 寫進 `html-css-support.styleSheets`
- Stylelint（`stylelint.vscode-stylelint`）：CSS／SCSS 檢查；與 Tailwind 並用時忽略 `@apply`／`@theme`
- HTMLHint（`HTMLHint.vscode-htmlhint`）：HTML 結構檢查
- Live Server（`ritwickdey.LiveServer`）或 Live Preview（`ms-vscode.live-server`）：本機預覽；兩者擇一
- Live Sass Compiler（`glenn2223.live-sass`）：無建置工具時存檔編譯 SCSS；已有 Vite／`sass --watch` 則不要。勿裝 ritwickdey 舊版
- Image Preview（`kisstkondoros.vscode-gutter-preview`）：行號旁圖片縮圖
- Chinese Lorem（`kevinyang.ctlorem`）：`ctlorem`／`ctlorem120` 產繁中假文；Cursor 找不到可用 AI 代替

## 有 React／Vite／測試

- Pretty TypeScript Errors（`yoavbls.pretty-ts-errors`）：TS 錯誤較好讀
- Vitest（`vitest.explorer`）：側邊欄跑 Vitest
- Playwright Test（`ms-playwright.playwright`）：有 E2E 再裝
- DotENV（`mikestead.dotenv`）：`.env` 語法上色
- ES7+ React Snippets（`dsznajder.es7-react-js-snippets`）：選用；可用 AI 取代
- styled-components（`styled-components.vscode-styled-components`）：只用 CSS-in-JS 時才裝

新專案可評估 Biome（`biomejs.biome`）或 Oxc（`oxc.oxc-vscode`）取代 ESLint+Prettier；勿與舊鏈混用。

## 有 Angular

- Angular Language Service（`Angular.ng-template`）：模板補全／錯誤／跳轉；必裝
- Nx Console（`nrwl.angular-console`）：Nx monorepo 圖形操作
- Angular Schematics（`cyrilletuzi.angular-schematics`）：右鍵產生檔案
- Angular Snippets（`johnpapa.Angular2`）：選用

## 有 PHP／資料庫

- PHP Intelephense（`bmewburn.vscode-intelephense-client`）：PHP 語言服務；只裝這一個
- SQLTools（`mtxr.sqltools`）＋驅動（如 `mtxr.sqltools-driver-mysql`）：編輯器內查詢；密碼勿明文寫進設定

## Git／遠端／AI

- GitLens（`eamodio.gitlens`）：blame、檔案歷史
- Git Graph（`mhutchie.git-graph`）：分支圖
- GitHub Pull Requests（`GitHub.vscode-pull-request-github`）：審 PR
- GitHub Actions（`GitHub.vscode-github-actions`）：編 workflow
- Claude Code（`anthropic.claude-code`）、Cline（`saoudrizwan.claude-dev`）、Continue（`Continue.continue`）：額外 AI 代理（VSCode 已有 Copilot、Cursor 已有內建 AI）
- Remote - SSH（`ms-vscode-remote.remote-ssh`，僅 VSCode）／Remote SSH（`anysphere.remote-ssh`，僅 Cursor）
- Docker（`ms-azuretools.vscode-docker`）：有用 Docker 再裝

## 寫 Hexo／Markdown／資料檔

- Markdown All in One（`yzhang.markdown-all-in-one`）：快捷鍵、目錄、表格；當 Markdown 格式化器
- Markdown Preview Mermaid Support（`bierner.markdown-mermaid`）：預覽 mermaid
- markdownlint（`DavidAnson.vscode-markdownlint`）：風格檢查
- Markdown PDF（`yzane.markdown-pdf`）：匯出 PDF／HTML
- Markdown Paste Image（`telesoho.vscode-markdown-paste-image`）：貼圖進專案
- Pangu2（`doggy8088.pangu2`）：中英文加空白
- Draw.io Integration（`hediet.vscode-drawio`）、Edit CSV（`janisdd.vscode-edit-csv`）、Rainbow CSV（`mechatroner.rainbow-csv`）：有需求再裝


# 不要裝

- Auto Close Tag、Auto Rename Tag、Bracket Pair Colorizer、indent-rainbow（只為看層級）、Path Intellisense、Auto Import：已內建或可設定開啟，見 {% post_link vscode-cursor-settings %}
- Live Server 與 Live Preview 同時裝：搶埠與自動重新整理
- 多個 PHP 語言套件並存：診斷會打架
- 手動 `.vsix` 硬裝 Marketplace 限定套件到 Cursor：授權與更新風險


# 依據與例外

- VSCode 走 Visual Studio Marketplace；Cursor 走以 Open VSX 為基礎的市集，內容與版本可能不同，**以編輯器內搜尋為準**。
- 微軟閉源遠端套件授權綁 VSCode；Cursor 請用 Anysphere 對應方案，不要用 `.vsix` 繞過。
- 把會影響共同產出的套件寫進專案 `.vscode/extensions.json`（只是建議，非強制）。不同技術棧用不同短清單，不要一份「前端萬能」塞 React＋Angular＋Tailwind。

※ 資訊檢視日期 2026-11-29；維護狀態以套件頁為準。


# 專有名詞中英對照

## 建議安裝

- 擴充套件（Extension）
- 套件 ID（Extension ID）
- 格式化器（Formatter）
- 程式碼檢查（Linter）

## 依情境加裝

- 語言服務（Language Service）
- 程式碼片段（Snippet）
- 遠端開發（Remote Development）

## 依據與例外

- 擴充套件市集（Extension Marketplace）
- 推薦套件（Extension Recommendations）
