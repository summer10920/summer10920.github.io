---
title: 'Tailwind CSS 4.3.5 設計 token：@theme、@custom-variant、@utility 與 @source'
categories:
  - 前端
  - Tailwind
tag:
  - Tailwind
  - CSS
date: 2027-04-18 12:00:00
---

![](assets/images/banner/tailwind.png)

Tailwind CSS 4 把設計 token 從 `tailwind.config.js` 搬進 CSS：色票、字型、斷點寫在 `@theme`，深色模式、自訂工具類、內容偵測也都改用 CSS 指令。本篇用一個品牌後台要換主色、加深色模式、抽按鈕元件的情境，把這套 CSS-first 的客製化走一遍。閱讀順序：v3 設定檔的痛點 → `@theme` 與 token 命名空間 → `@theme inline`／`static` → 深色模式 → `@utility` 與 `@apply` → `@source` 與 Container Query → v3 到 v4 對照 → 瀏覽器支援 → 名詞。

<!-- more -->

安裝方式（Vite、CLI、PostCSS）與設計哲學請看 {% post_link tailwind-4-1-intro Tailwind CSS 4.1 安裝與介紹 %}，公式表請看 {% post_link lokiTech-15day-05-tailwind-cheatsheet Tailwind CSS v4 公式表 %}；本篇不重講這些，專心談「token 與客製化」。`@layer` 與 CSS 變數的底層觀念，可回頭看 {% post_link css-scope CSS 的 @scope %} 與 {% post_link css-variables CSS 變數 %}。容器查詢本身的原理與限制見 {% post_link css-container-queries CSS Container Queries %}，`@layer` 與權重見 {% post_link css-modern-selectors-cascade CSS 現代選擇器與層疊 %}。

本篇鎖定 Tailwind CSS 4.3.5（2026-11-06 發布，npm 的 `latest`）。v3 對照的部分以官方升級指南為準。

{% note info %}
**範例的跑法**
每個有檔名的 CSS 區塊都能存成同名檔，用安裝篇介紹的任一種方式（Vite、CLI、PostCSS）編譯。想最快看到結果，可以在 HTML 裡用官方的瀏覽器版 `@tailwindcss/browser@4` 腳本，並把 CSS 放進 `<style type="text/tailwindcss">`（官方標示它只供開發與試玩，不要上線）。文中「產出的 CSS」節錄自 4.3.5 的實際輸出，不同版本的細節（例如排序、`@supports` 包裝）可能略有不同，請以你專案產出的 CSS 為準。
{% endnote %}

# 從 tailwind.config.js 到 CSS-first

這一章先把情境擺出來：一個品牌後台要換主色、加深色模式、把重複的按鈕樣式收起來。你會先看到 v3 的做法（一份 `tailwind.config.js` 加滿頁的 class 字串）卡在哪裡，再看到 v4 對同一份需求的完整寫法；後面每一章都回到這份範例，拆開講每個指令。

## 焙日記後台的需求

焙日記是一間精品咖啡烘焙坊，後台有一個訂單頁：每張訂單一張卡片，有訂單編號、付款狀態、出貨按鈕。老闆這週提了三件事：

- 品牌主色從舊的藍色換成「焙度」系列的焦糖色，色票是一整排（50 到 950），不是單一顏色。
- 加上深色模式，使用者可以在頁首手動切換，不是只跟著作業系統。
- 「匯出出貨單」、「標記出貨」這些按鈕樣式現在是一長串 class，各頁手抄，已經出現三種略有不同的版本，要收斂成同一個元件。

另外，頁面上有一個第三方圖表小工具，它只吃 CSS 變數 `--chart-accent` 來決定線條顏色，前端希望它也能跟著品牌色走，不要在兩個地方各寫一次色碼。

## v3 的做法：設定檔加散落的 class

Tailwind CSS 3 的客製化集中在 `tailwind.config.js`。主色、字型、斷點、深色模式策略、要掃描哪些檔案，都在這份 JavaScript 物件裡：

```js tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  // 要掃描哪些檔案找 class，漏了就沒有樣式
  content: ['./src/**/*.{html,js}'],
  // 深色模式策略：'media'（系統設定）或 'class'（手動）
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        roast: {
          50: '#fbf4ec',
          100: '#f3e3d0',
          500: '#c2763a',
          700: '#8a4a1e',
          950: '#2a160a',
        },
      },
      fontFamily: {
        display: ['"Noto Serif TC"', 'serif'],
      },
      screens: {
        '3xl': '1920px',
      },
    },
  },
  plugins: [],
};
```

```css src/input.css
/* v3：三條 @tailwind 指令，由 Tailwind 的 PostCSS 外掛展開 */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

頁面這邊，每個需要深色模式的元素都得自己寫一份 `dark:` 版本，按鈕的樣式則整串複製：

```html src/orders.html
<body class="bg-white text-roast-950 dark:bg-roast-950 dark:text-roast-50">
  <header class="flex items-center justify-between border-b border-roast-100 bg-white px-6 py-4 dark:border-roast-700 dark:bg-roast-950">
    <h1 class="font-display text-2xl font-bold text-roast-700 dark:text-roast-100">焙日記後台</h1>
    <button id="theme-toggle" type="button"
      class="rounded-lg border border-roast-100 px-4 py-2 text-sm font-semibold text-roast-950 hover:bg-roast-100 dark:border-roast-700 dark:text-roast-50 dark:hover:bg-roast-700">
      切換主題
    </button>
  </header>

  <main class="grid gap-4 p-6 md:grid-cols-2">
    <article class="rounded-xl border border-roast-100 bg-white p-4 dark:border-roast-700 dark:bg-roast-950">
      <h2 class="font-display text-lg font-bold">訂單 A1001</h2>
      <p class="mt-1 text-sm text-roast-700 dark:text-roast-100">衣索比亞 耶加雪菲 ×2</p>
      <button type="button"
        class="mt-4 rounded-lg bg-roast-500 px-4 py-2 text-sm font-semibold text-white hover:bg-roast-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-roast-500">
        標記出貨
      </button>
    </article>

    <article class="rounded-xl border border-roast-100 bg-white p-4 dark:border-roast-700 dark:bg-roast-950">
      <h2 class="font-display text-lg font-bold">訂單 A1002</h2>
      <p class="mt-1 text-sm text-roast-700 dark:text-roast-100">哥倫比亞 薇拉 ×1</p>
      <button type="button"
        class="mt-4 rounded-lg bg-roast-500 px-4 py-2 text-sm font-semibold text-white hover:bg-roast-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-roast-500">
        標記出貨
      </button>
    </article>
  </main>
</body>
```

這個版本看起來還能管，真正的痛點要放大到「一百張訂單、三十個頁面、兩個人維護」才會出現：

- 色票有兩個家。`roast` 色票寫在 JavaScript 物件裡，瀏覽器看不到它。第三方圖表小工具要的 `--chart-accent` 只能再抄一次色碼，下次換色就有兩處要改，漏一處就是色差。
- 深色模式是「每個元素各寫一次」。`bg-white dark:bg-roast-950` 這一對在每張卡片、每個頁首都重複；新增元素忘了寫 `dark:` 版本，深色模式下就是一塊刺眼的白色，不會有任何錯誤訊息。
- 元件是複製貼上的 class 字串。兩張卡片的按鈕各有一長串 class；改一次 hover 顏色要全站搜尋取代，而且漏改的那一顆沒有任何工具會告訴你。
- 設定檔與 CSS 是兩個世界。`content` 的 glob 寫漏一個資料夾，那個資料夾裡的 class 全部不會生成；改了 `tailwind.config.js` 之後開發伺服器要重啟，因為它是 JavaScript 而不是樣式表。
- 斷點、字型、間距這些「設計 token」只存在於建置期的 JavaScript 物件裡，執行期的 CSS 與 JavaScript 讀不到。

## v4 的做法：同一份需求全部放進 CSS

Tailwind CSS 4 的方向是 CSS-first：設定檔的內容搬進你的樣式表，用 CSS 指令（`@theme`、`@custom-variant`、`@utility`、`@source`）取代 JavaScript 物件。同一份需求，v4 版的 `app.css` 長這樣，整份是完整可編譯的：

```css src/app.css
@import "tailwindcss";

/* dark 變體改成跟著 data-theme 屬性，不再看系統設定 */
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));

/* 品牌色票與字型：每個變數都會長出對應的 utility */
@theme {
  --color-roast-50: oklch(0.97 0.02 75);
  --color-roast-100: oklch(0.93 0.04 70);
  --color-roast-500: oklch(0.65 0.13 55);
  --color-roast-700: oklch(0.47 0.1 50);
  --color-roast-950: oklch(0.22 0.04 50);
  --font-display: "Noto Serif TC", ui-serif, serif;
  --breakpoint-3xl: 120rem;
}

/* 語意色票：真正的值放在一般 CSS 變數，隨主題切換 */
:root {
  --surface: white;
  --ink: var(--color-roast-950);
  --line: var(--color-roast-100);
  --chart-accent: var(--color-roast-500);
}
[data-theme="dark"] {
  --surface: var(--color-roast-950);
  --ink: var(--color-roast-50);
  --line: var(--color-roast-700);
}

/* 讓 bg-surface、text-ink、border-line 直接讀上面的變數 */
@theme inline {
  --color-surface: var(--surface);
  --color-ink: var(--ink);
  --color-line: var(--line);
}

/* 按鈕元件：基底加兩種變體，utility 之後仍然可以覆寫 */
@layer components {
  .btn {
    @apply inline-flex items-center gap-2 rounded-lg px-4 py-2 text-sm font-semibold transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-roast-500;
  }
  .btn-primary {
    @apply bg-roast-500 text-white hover:bg-roast-700;
  }
  .btn-ghost {
    @apply border border-line text-ink hover:bg-line;
  }
}
```

頁面也跟著變短，深色模式不再需要逐一寫 `dark:`：

```html src/orders.html
<!doctype html>
<html lang="zh-Hant" data-theme="light">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>焙日記後台</title>
  <link rel="stylesheet" href="/dist/app.css" />
</head>
<body class="bg-surface text-ink">
  <header class="flex items-center justify-between border-b border-line px-6 py-4">
    <h1 class="font-display text-2xl font-bold text-roast-700 dark:text-roast-100">焙日記後台</h1>
    <button id="theme-toggle" type="button" class="btn btn-ghost">切換主題</button>
  </header>

  <main class="grid gap-4 p-6 md:grid-cols-2">
    <article class="rounded-xl border border-line p-4">
      <h2 class="font-display text-lg font-bold">訂單 A1001</h2>
      <p class="mt-1 text-sm">衣索比亞 耶加雪菲 ×2</p>
      <button type="button" class="btn btn-primary mt-4">標記出貨</button>
    </article>

    <article class="rounded-xl border border-line p-4">
      <h2 class="font-display text-lg font-bold">訂單 A1002</h2>
      <p class="mt-1 text-sm">哥倫比亞 薇拉 ×1</p>
      <button type="button" class="btn btn-primary mt-4">標記出貨</button>
    </article>
  </main>

  <script>
    // 手動切換主題：改 data-theme，CSS 變數與 dark: 變體同時換
    document.getElementById('theme-toggle').addEventListener('click', () => {
      const root = document.documentElement;
      root.dataset.theme = root.dataset.theme === 'dark' ? 'light' : 'dark';
    });
  </script>
</body>
</html>
```

先看這份成品能被驗證的幾件事。把 `data-theme` 從 `light` 換成 `dark`：

- `body` 的背景從白色變成 `oklch(0.22 0.04 50)`，文字顏色從深焙色變成 `oklch(0.97 0.02 75)`，卡片的框線也一起換，頁面上沒有任何一個元素寫過 `dark:bg-…`。
- 唯一寫了 `dark:` 的是頁首標題 `dark:text-roast-100`；它之所以用 `dark:`，是因為這個顏色是「品牌色票裡的某一階」，而不是「語意色」。這個判斷準則會在深色模式那一章再講。
- `btn btn-primary rounded-none` 這種「元件加一個 utility」的寫法，計算後的 `border-radius` 是 `0px`：utility 蓋過了元件，不需要 `!important`。
- 第三方圖表小工具讀 `--chart-accent`，值是 `var(--color-roast-500)`；換主色只改 `--color-roast-500` 一處。

{% mermaid graph LR %}
A["@theme<br/>--color-roast-500"] --> B["CSS 變數<br/>:root 上的 --color-roast-500"]
A --> C["utility<br/>bg-roast-500 / text-roast-500…"]
B --> D["第三方小工具<br/>var(--color-roast-500)"]
B --> E["自訂 CSS 與 JS<br/>getComputedStyle"]
C --> F["瀏覽器套用的樣式"]

classDef src fill:#cfe2ff,stroke:#084298,color:#084298
classDef out fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef var fill:#fff3cd,stroke:#997404,color:#664d03
class A src
class B var
class C,D,E,F out
{% endmermaid %}

上圖是整篇的主線：你在 `@theme` 寫下一個 token，Tailwind 同時做兩件事，一件是產生對應的 utility（`bg-roast-500`），另一件是把它輸出成一個真正的 CSS 變數。utility、自訂 CSS、第三方小工具、JavaScript 都從同一個變數取值，色票只有一個家。

## v3 設定檔與 v4 CSS 指令的對照

在往下拆解之前，先把 v3 的每個設定欄位對到 v4 的寫法，後面各章會逐項展開：

- `content: [...]`：v4 預設自動偵測原始檔，不必寫；要補或排除時用 `@source`、`@source not`、`source(...)`。
- `theme.extend.colors`：寫成 `@theme` 裡的 `--color-*`。
- `theme.extend.fontFamily`：`--font-*`。
- `theme.extend.screens`：`--breakpoint-*`。
- `theme.colors`（不是 `extend`，整個取代）：`--color-*: initial;` 先清空再寫自己的。
- `darkMode: 'class'`：`@custom-variant dark (...)`。
- `plugins: [...]`：`@plugin "套件名"`，或直接用 `@utility`、`@custom-variant` 改寫。
- `@tailwind base; components; utilities;`：一行 `@import "tailwindcss";`。
- `@layer components { .btn {...} }`（Tailwind 專用的 `@layer`）：v4 改用原生 cascade layer，元件仍可放在 `@layer components`，單一用途的工具類改用 `@utility`。

接下來從 `@import "tailwindcss"` 展開了什麼開始講。

# @theme 與設計 token

這一章講 token 怎麼定義、怎麼變成 utility、怎麼覆寫與清空。`@theme` 是 v4 客製化的核心，其他所有指令（深色模式、元件、容器查詢）都建立在「token 是 CSS 變數」這個事實上。

## @import "tailwindcss" 展開了什麼

先理解那一行 `@import "tailwindcss";` 做了什麼，才知道 token 放在哪一層。它在官方的實作裡等於下面這四行：

```css tailwindcss.css（官方預設樣式表的結構）
@layer theme, base, components, utilities;
@import "./theme.css" layer(theme);
@import "./preflight.css" layer(base);
@import "./utilities.css" layer(utilities);
```

- 第一行宣告四個 cascade layer 的優先順序，越後面越高：`theme` 最低，`utilities` 最高。
- `theme.css` 是預設的設計 token（色票、字型、斷點、陰影…），放進 `theme` 層。
- `preflight.css` 是重置樣式（把 `margin`、`border` 歸零、替 `button` 設 `font: inherit` 等），放進 `base` 層。
- `utilities.css` 定義所有 utility，放進 `utilities` 層。

因為 `utilities` 層排在最後，任何 utility 都能蓋過你放在 `base` 或 `components` 層的規則，而不必靠選擇器權重或 `!important`。這是「元件加一個 utility 就能覆寫」的機制來源，後面談 `@apply` 時會用上。沒有放進任何 layer 的規則（例如上面成品裡的 `:root { --surface: … }`）優先於所有 layer，這點同樣會在深色模式章用到。

v3 的 `@tailwind base`、`@tailwind components`、`@tailwind utilities` 是 Tailwind 自己的 PostCSS 指令，不是 CSS 規格的一部分；v4 的 `@import` 是標準 CSS，所以 v4 不需要 `postcss-import`，官方升級指南也建議移除 `autoprefixer`。

## @theme 與 token 命名空間

`@theme` 區塊裡寫的是「設計 token」：一組有名字的值，名字的前綴（命名空間）決定它會長出哪種 utility。先看最小的例子：

```css theme-basic.css
@import "tailwindcss";

@theme {
  --color-mint-500: oklch(0.72 0.11 178);
}
```

這一行讓 `bg-mint-500`、`text-mint-500`、`border-mint-500`、`fill-mint-500` 等所有吃顏色的 utility 都可以使用，因為命名空間 `--color-*` 對應「顏色」這類 utility。變數名稱去掉前綴 `--color-` 之後就是 utility 的後綴：`--color-mint-500` → `mint-500`。

官方文件列出的主要命名空間如下，每一個都對應一類 utility 或變體：

- `--color-*`：顏色相關 utility，如 `bg-red-500`、`text-sky-300`。
- `--font-*`：字型家族，如 `font-sans`。
- `--text-*`：字級，如 `text-xl`；同名加 `--line-height` 後綴（`--text-xl--line-height`）可附帶行高。
- `--font-weight-*`：字重，如 `font-bold`。
- `--tracking-*`：字距，如 `tracking-wide`。
- `--leading-*`：行高，如 `leading-tight`。
- `--breakpoint-*`：響應式變體，如 `sm:*`、`md:*`。
- `--container-*`：容器查詢變體（`@sm:*`）與寬度 utility（`max-w-md`）。
- `--spacing`：間距基準，`px-4`、`gap-6`、`w-16` 等都以它的倍數計算。
- `--radius-*`：圓角，如 `rounded-lg`。
- `--shadow-*`、`--inset-shadow-*`、`--drop-shadow-*`：陰影類。
- `--blur-*`：模糊。
- `--aspect-*`：長寬比，如 `aspect-video`。
- `--ease-*`：緩動函式，如 `ease-out`。
- `--animate-*`：動畫，如 `animate-spin`。

注意兩個不在清單裡也很常用的事實：`flex-col`、`pointer-events-none` 這類沒有「值」的 utility 是寫死在框架裡的，不來自任何 token；而 `--spacing` 是單一基準值，沒有後綴（預設 `0.25rem`），所以 `px-4` 是 `calc(var(--spacing) * 4)`，間距尺度不是一份逐階列舉的表。

用焙日記的 token 實際走一遍，這是一份可以直接貼進 `app.css` 的小例子：

```css app.css（節錄：只放 token）
@import "tailwindcss";

@theme {
  --color-roast-500: oklch(0.65 0.13 55);
  --color-roast-700: oklch(0.47 0.1 50);
  --font-display: "Noto Serif TC", ui-serif, serif;
  --breakpoint-3xl: 120rem;
  --animate-pop: pop 0.2s ease-out;

  @keyframes pop {
    from { transform: scale(0.95); opacity: 0; }
    to   { transform: scale(1);    opacity: 1; }
  }
}
```

```html tokens-demo.html
<h1 class="font-display text-roast-700 3xl:text-5xl animate-pop">焙日記後台</h1>
<button class="bg-roast-500 hover:bg-roast-700 text-white px-4 py-2">匯出出貨單</button>
```

解析（產出的 CSS 節錄）：

```css 產出的 CSS（節錄）
@layer theme {
  :root, :host {
    --color-roast-500: oklch(0.65 0.13 55);
    --color-roast-700: oklch(0.47 0.1 50);
    --font-display: "Noto Serif TC", ui-serif, serif;
    --animate-pop: pop 0.2s ease-out;
  }
}
@layer utilities {
  .animate-pop    { animation: var(--animate-pop); }
  .bg-roast-500   { background-color: var(--color-roast-500); }
  .font-display   { font-family: var(--font-display); }
  .text-roast-700 { color: var(--color-roast-700); }
  @media (width >= 120rem) {
    .\33 xl\:text-5xl { font-size: var(--text-5xl); /* … */ }
  }
  @media (hover: hover) {
    .hover\:bg-roast-700:hover { background-color: var(--color-roast-700); }
  }
}
@keyframes pop { /* … */ }
```

從輸出可以讀到幾件事：

- token 被寫進 `@layer theme` 裡的 `:root, :host`，變成真正的 CSS 自訂屬性；utility 則是 `var(--…)` 的引用，不是寫死的色碼。
- `--breakpoint-3xl` 沒有被輸出成變數，而是被編譯成 `@media (width >= 120rem)`。「生成變體」的命名空間（`--breakpoint-*`、`--container-*`）本來就是給 Tailwind 編譯時用的。
- `hover:` 被包在 `@media (hover: hover)` 裡：4.0 起，v4 的 `hover` 只在裝置的主要輸入裝置支援 hover 時才生效，觸控裝置點一下不會留下 hover 狀態。這是官方升級指南列出的行為變更。
- 沒被用到的 token 不會輸出。上面的 CSS 只有被引用的變數；預設主題裡一大批變數（所有預設色票、字級…）在你沒有用到的時候，都不會出現在最後的 CSS 裡。官方文件的說法是：預設只輸出「有被用到」的 CSS 變數；要全部輸出，請用 `@theme static`（後面講）。
- `@keyframes` 寫在 `@theme` 裡，只有 `--animate-pop` 被用到時才會輸出；要無論如何都輸出，把 `@keyframes` 放在 `@theme` 外面。

易混點與邊界：

- `@theme` 必須在最上層，不能包在選擇器或 `@media` 裡面（官方文件的規定）。要依主題切換的「值」不能放在 `@theme` 裡，這是下一章深色模式要用「`@theme inline` 指向普通 CSS 變數」處理的原因。
- `@theme` 與 `:root` 的差別：`@theme` 裡的變數會長出 utility，`:root` 裡的只是普通變數。「要不要生成 utility」是選擇的準則。第三方小工具用的 `--chart-accent`、只在某個元件內部使用的值，放 `:root` 或元件選擇器即可，不要為了這種值污染 utility 名稱空間。
- 變數名稱要符合命名空間前綴才會長出 utility：`--roast-500` 不會有 `bg-roast-500`，因為前綴不是 `--color-`。
- 沒有叫做「token 檔案」的特殊格式：寫在哪個 CSS 檔案、被 `@import` 進來，行為都相同。

怎麼選與不要期待：

- 值是固定的設計決策（品牌色、字型、斷點）→ 寫進 `@theme`，讓它長出 utility。
- 值是元件內部的暫時變數、或給第三方小工具讀的 → 放 `:root` 或元件選擇器，不要增加 utility 名稱。
- 不要期待在 `@theme` 裡寫一個名稱就會自動有 utility：命名空間前綴對了才會。
- 不要期待沒被引用的 token 一定出現在輸出裡（下一節與 `@theme static` 會再談）。

## 預設主題裡有什麼

覆寫之前要先知道預設值是多少，否則不知道自己改了什麼。官方文件列出的幾個預設基準，是客製化最常碰到的：

- 間距：`--spacing` 是 `0.25rem`（4px）。`p-4` 是 `1rem`，`w-96` 是 `24rem`；把它改成 `4px` 就是改成以 px 為基準的尺度，所有間距與尺寸類 utility 一起跟著變。
- 斷點：`sm` 是 `40rem`、`md` 是 `48rem`、`lg` 是 `64rem`、`xl` 是 `80rem`、`2xl` 是 `96rem`。
- 容器：`--container-3xs`（`16rem`）到 `--container-7xl`（`80rem`）。
- 字級：`--text-xs` 到 `--text-9xl`，每一個都附帶一個 `--text-*--line-height` 的行高。
- 字重：`--font-weight-thin`（100）到 `--font-weight-black`（900）。
- 圓角：`--radius-xs` 到 `--radius-4xl`。
- 緩動：`--ease-in`、`--ease-out`、`--ease-in-out`。
- 動畫：`--animate-spin`、`--animate-ping`、`--animate-pulse`、`--animate-bounce`。

字級的「附帶行高」是很多人沒注意的細節。`text-2xl` 同時設定 `font-size` 與 `line-height`，後者來自 `--text-2xl--line-height`。自訂字級時，行高也跟著 token 一起定義：

```css app.css（節錄：自訂字級與行高）
@theme {
  /* 訂單金額用的大字：text-amount 同時設定字級與行高 */
  --text-amount: 2.25rem;
  --text-amount--line-height: 1.1;
}
```

```html amount.html
<p class="text-amount font-bold text-roast-700">NT$ 1,280</p>
```

在 1280px 寬的視窗量到 `text-amount` 的計算後 `font-size` 是 36px、`line-height` 是 39.6px（36 乘 1.1）。如果只寫 `--text-amount` 而沒有 `--text-amount--line-height`，這個 utility 就只有字級、沒有對應的行高，行高仍取決於繼承來的值，字級變大後行距可能和預期不同。內建字級也可以在使用處用斜線修飾字覆寫行高，例如官方文件的 `text-lg/7`。

## 把 tailwind.config.js 一對一搬進 @theme

實際搬家時，最安全的做法是一個欄位一個欄位對照。以開場 v3 設定的 `theme.extend` 為例：

```js tailwind.config.js（v3，節錄）
theme: {
  extend: {
    colors: { roast: { 500: '#c2763a', 700: '#8a4a1e' } },
    fontFamily: { display: ['"Noto Serif TC"', 'serif'] },
    screens: { '3xl': '1920px' },
  },
},
```

```css app.css（v4，對應的寫法）
@theme {
  --color-roast-500: #c2763a;
  --color-roast-700: #8a4a1e;
  --font-display: "Noto Serif TC", serif;
  --breakpoint-3xl: 120rem;
}
```

對照時有三個地方要留意：

- 巢狀物件變成「用連字號串起來的名稱」：`colors.roast.500` → `--color-roast-500`；多層就多串一層。
- 陣列變成逗號分隔的值：`fontFamily.display` 的 `['"Noto Serif TC"', 'serif']` → `"Noto Serif TC", serif`。含空白的字型名稱要自己加引號。
- 斷點建議從 `px` 改成 `rem`：`1920px` 對應預設的 `rem` 系列是 `120rem`（以 16px 為基準）。官方提醒斷點要統一單位，否則 utility 的排序會出錯。
- 色碼可以保留 `#c2763a`，不必立刻改成 `oklch()`。預設色票用 `oklch()` 是為了更鮮豔的色域，不是 token 的硬性要求；兩種寫法在 `@theme` 裡可以混用。

搬完之後，可以刪掉 `tailwind.config.js` 的這幾段；若還有 `plugins`，先用 `@plugin "套件名"` 載入，之後再逐一替換。

## token 就是 CSS 變數

`@theme` 的 token 不只是建置期的設定，它也是一個執行期可讀的 CSS 變數，這是 v4 和 v3 最本質的差異。v3 的 `theme.colors` 在建置後就消失了，你只能在 `class` 裡用它；v4 的 token 一直留在頁面上。用三個地方驗證。

第一個是 DevTools。開啟任何用到 `bg-roast-500` 的頁面，在 Elements 面板選取 `<html>`，Styles 面板的「`@layer theme`」區塊底下會有 `:root, :host { --color-roast-500: oklch(…) }`；Computed 面板切到「Show all」或在篩選欄輸入 `--color-roast`，可以看到整排 token 的計算值。選一個 `bg-roast-500` 的按鈕，Styles 面板會顯示 `background-color: var(--color-roast-500)`，點變數名稱可以直接跳到它的定義。

第二個是自己寫的 CSS，直接用 `var()`：

```css app.css（節錄：自訂 CSS 引用 token）
.order-total {
  font-size: var(--text-2xl);
  font-family: var(--font-display);
  border-bottom: 2px solid var(--color-roast-500);
  padding-block: --spacing(2);
}
```

這裡 `--spacing(2)` 是 Tailwind 提供的建置期函式，編譯後是 `calc(var(--spacing) * 2)`。因為 `--text-2xl`、`--font-display` 都被引用了，它們就會出現在輸出裡。

第三個是 JavaScript。要在執行期讀值，用標準的 `getComputedStyle`：

```js chart-theme.js
// 第三方圖表小工具要一個 JS 字串當顏色
const styles = getComputedStyle(document.documentElement);
const accent = styles.getPropertyValue('--color-roast-500').trim();

chart.setOptions({ lineColor: accent });
```

不用再寫 v3 時代的 `resolveConfig(tailwindConfig)`，官方升級指南指出 v4 已經移除 `resolveConfig`，建議直接讀 CSS 變數。如果是 React 的動畫程式庫，直接把 `"var(--color-roast-500)"` 當字串傳進去也可以，瀏覽器會自己解析。

{% note warning %}
只有「被用到」的 token 才會出現在 :root
如果你的 JavaScript 讀 `--color-roast-500`，但整個專案沒有任何 class 或 CSS 引用它，它不會被輸出，`getPropertyValue` 會回傳空字串。有兩個解法：在 CSS 裡至少引用一次，或改用 `@theme static`（見後面「`@theme inline` 與 `@theme static`」）。
{% endnote %}

## 覆寫預設、擴充與清空命名空間

預設主題已經帶了一整套色票、斷點與字級。客製化有三種力道，從輕到重：擴充（加新的）、覆寫（改某一個）、清空（把某個命名空間整個拿掉再自己定義）。

擴充與覆寫的寫法一樣，都是在 `@theme` 寫變數；名稱沒有衝突就是新增，名稱相同就是覆寫：

```css app.css（節錄：擴充與覆寫）
@import "tailwindcss";

@theme {
  /* 擴充：預設沒有 roast 色票，新增 */
  --color-roast-500: oklch(0.65 0.13 55);

  /* 覆寫：預設 sm 是 40rem，改成 30rem */
  --breakpoint-sm: 30rem;

  /* 擴充：新增一個 3xl 斷點與一個 xs 斷點 */
  --breakpoint-xs: 22rem;
  --breakpoint-3xl: 120rem;
}
```

官方提醒：所有斷點使用同一個單位。預設都是 `rem`，混進 `px` 會讓產生的 utility 排序出現意外。

清空是重點。v3 的 `theme: { colors: {...} }`（不經 `extend`）會整個取代預設色票；v4 的對應寫法是先把整個命名空間設成 `initial`：

```css app.css（節錄：只留品牌色）
@import "tailwindcss";

@theme {
  --color-*: initial;
  --color-white: #fff;
  --color-roast-50: oklch(0.97 0.02 75);
  --color-roast-500: oklch(0.65 0.13 55);
  --color-roast-950: oklch(0.22 0.04 50);
}
```

解析：`--color-*: initial;` 這一行把 `red-500`、`sky-300` 等預設色票全部移除，之後 `bg-red-500` 不再有任何輸出；只剩下你自己宣告的 `white`、`roast-*`。這對設計系統很有用：設計師給的色票只有七種顏色，就不應該讓工程師意外用到 `bg-fuchsia-400`。要連整個預設主題都清掉，用全域的 `--*: initial;`，再自行宣告需要的所有命名空間（包括 `--spacing`）：

```css brand-theme.css
@theme {
  --*: initial;
  --spacing: 4px;
  --font-body: Inter, sans-serif;
  --color-lagoon: oklch(0.72 0.11 221.19);
  --color-coral: oklch(0.74 0.17 40.24);
}
```

清空後可用的 utility 只剩你宣告過的：`font-body`、`text-coral`、`p-4`（= 16px，因為 `--spacing` 是 4px）都有，但 `text-xl`、`rounded-lg` 都會消失，因為 `--text-*`、`--radius-*` 一併被清掉了。

錯、勉強、正確對照，以「要把預設色票換成品牌色」為例：

```css 三種寫法對照
/* 錯：以為這樣會取代預設色票。實際上只是「新增」roast，
   bg-red-500 與一整排預設色票仍然存在，團隊裡還是有人會用到 */
@theme {
  --color-roast-500: oklch(0.65 0.13 55);
}

/* 勉強：每個預設顏色逐一設成 initial，漏一個就留一個，也很難維護 */
@theme {
  --color-red-500: initial;
  --color-blue-500: initial;
  /* … 還有幾百個 */
}

/* 正確：整個命名空間先清空，再宣告自己的 */
@theme {
  --color-*: initial;
  --color-roast-500: oklch(0.65 0.13 55);
}
```

差別在「你要的是新增還是取代」。對沒有設計規範的專案，擴充就夠了；對有設計系統、要限制可用顏色的專案，清空命名空間才是目標。順序也重要：`--color-*: initial;` 要寫在你自己的 `--color-…` 宣告之前，因為它會移除之前所有該命名空間的值。

在共用層面，因為 `@theme` 就是普通 CSS，token 可以抽到共用檔，在每個專案 `@import`：

```css packages/admin/app.css
@import "tailwindcss";
@import "../brand/theme.css";
```

`brand/theme.css` 放上面那份 `--*: initial;` 的品牌主題即可；這在 monorepo 或把檔案發布成 npm 套件的情境都可行。v3 時代的 `presets` 機制，在 v4 就是「共用一個 CSS 檔」。

## @theme inline 與 @theme static

`@theme` 預設只負責「把值定義成變數，utility 引用這個變數」。但有兩種情況會出問題，各有一個修飾字：`inline` 處理「token 的值是另一個變數」，`static` 處理「變數被輸出的時機」。

### 引用其他變數時用 inline

焙日記的深色模式要用「語意色」：`--surface`、`--ink`，在 `[data-theme="dark"]` 底下被換成別的值。想讓 `bg-surface` 吃這些變數，直覺的寫法是把它們寫進 `@theme`：

```css app.css（節錄：錯誤寫法）
@theme {
  --color-surface: var(--surface);
}
:root { --surface: white; }
.theme-dark { --surface: black; }
```

```html inline-gotcha.html
<div class="theme-dark">
  <div class="bg-surface">這塊是什麼顏色？</div>
</div>
```

結果是白色，不是黑色。原因是 CSS 自訂屬性的解析時機：`--color-surface: var(--surface)` 是被 Tailwind 寫在 `:root` 上的，`var(--surface)` 在 `:root` 就解析了（當時是 `white`），計算後的值 `white` 再被子孫元素繼承；後面 `.theme-dark` 把 `--surface` 改成黑色，但 `--color-surface` 已經是定案的 `white`，不會重新計算。

修飾字 `inline` 改變的是 utility 的輸出方式：不再是 `background-color: var(--color-surface)`，而是直接把右邊的值內嵌進去。

```css app.css（節錄：正確寫法）
@theme inline {
  --color-surface: var(--surface);
}
```

產出的 CSS：

```css 產出的 CSS（節錄）
.bg-surface {
  background-color: var(--surface);
}
```

`var(--surface)` 現在出現在元素自己身上才解析，會讀到最近的祖先設定的 `--surface`，所以 `.theme-dark` 裡是黑色。官方文件用字型舉了同樣的例子：`--font-sans: var(--font-inter)` 在沒有 `inline` 時，`#parent` 與 `#child` 各自設定 `--font-inter` 就會得到意外的 fallback。

規則可以這樣記：

- token 的值是固定常數（`oklch(…)`、`120rem`、字串）→ 一般 `@theme`，utility 引用的是 token 變數，DevTools 可觀察。
- token 的值是 `var(--別的變數)`，而那個別的變數會在子樹被覆寫（深色模式、區塊主題、next/font 那種把字型放在 `--font-inter` 的情形）→ `@theme inline`。
- `@theme inline` 的 token 不會出現在輸出的 `:root` 裡（它只是「utility 的別名」），所以 JavaScript 讀不到 `--color-surface`，要讀就讀 `--surface`。

差異用最小的測試頁可以直接看到（同一個頁面、兩個 token）：

```html inline-vs-normal.html
<style type="text/tailwindcss">
  @import "tailwindcss";
  @theme        { --color-panel: var(--panel-bg); }
  @theme inline { --color-card:  var(--panel-bg); }
  :root        { --panel-bg: white; }
  .theme-dark  { --panel-bg: black; }
</style>

<div class="theme-dark">
  <div class="bg-panel">不用 inline：白色</div>
  <div class="bg-card">用 inline：黑色</div>
</div>
```

在 Chromium 開啟，`bg-panel` 的計算後背景是 `rgb(255, 255, 255)`，`bg-card` 是 `rgb(0, 0, 0)`。

### 想讓 token 一定被輸出時用 static

前面說過，沒被用到的 token 不會輸出。如果某個變數只給 JavaScript 或第三方程式讀，就需要 `static`：

```css app.css（節錄）
@theme static {
  --color-status-paid: var(--color-roast-500);
  --color-status-late: var(--color-roast-700);
}
```

`static` 的 token 無論有沒有 class 在用，都會完整輸出在 `:root`。實測：整份頁面沒有任何地方用到 `text-status-late`，`--color-status-late` 仍然出現在輸出的 `@layer theme` 裡。代價是這些變數一定佔 CSS 體積，所以只留給確實需要在執行期被讀的少數 token。

怎麼選：

- 預設用 `@theme`。
- 值指向會被子樹覆寫的變數 → 加 `inline`。
- 要在 JavaScript 或第三方腳本讀 → 加 `static`，或在 CSS 裡刻意引用一次。
- 不要期待 `@theme inline` 的 token 可以在 DevTools 的 `:root` 看到——它們不存在於輸出的變數裡。

## 在 theme 之外取用 token

token 定義好之後，使用它的地方不只是 class。常見的取用方式有四種，各有適用情境：

```css app.css（節錄）
.order-card {
  /* 1. 直接用 var()：最單純，也是官方建議的方式 */
  border-radius: var(--radius-xl);
  background: var(--color-surface);

  /* 2. --spacing()：依 --spacing 基準算出倍數 */
  padding: --spacing(4);

  /* 3. --alpha()：調整透明度，等於 color-mix */
  box-shadow: 0 1px 0 --alpha(var(--color-roast-950) / 10%);
}
```

編譯後 `--spacing(4)` 是 `calc(var(--spacing) * 4)`，`--alpha(var(--color-roast-950) / 10%)` 是 `color-mix(in oklab, var(--color-roast-950) 10%, transparent)`，並且外面包了 `@supports (color: color-mix(in lab, red, red))`，不支援的瀏覽器會退回一個以 `srgb` 計算的版本。

第四種是 HTML 裡的任意值（arbitrary value），v4 在這裡有一個破壞性變更：

```html arbitrary-values.html
<!-- 錯：v3 的寫法。v4 會輸出 background-color: --brand，這不是合法的 CSS，整條宣告被丟掉 -->
<div class="bg-[--brand]"></div>

<!-- 正確：v4 用小括號表示「這是 CSS 變數」，輸出 var(--brand) -->
<div class="bg-(--brand)"></div>

<!-- 也正確，且適合需要 calc 的場合 -->
<div class="rounded-[calc(var(--radius-xl)-1px)]"></div>
```

這是 v3 → v4 最容易讓人踩到的一個點，因為它不會報錯：舊的 `bg-[--brand]` 仍然「看起來有生成」，但輸出的宣告無效，畫面上就是沒有背景色。

`theme()` 函式（`theme(colors.roast.500)`）在 v4 已經棄用，官方建議改用 CSS 變數；真的需要在媒體查詢使用時改成變數名稱：`@media (width >= theme(--breakpoint-xl))`。

# 深色模式與語意 token

深色模式有三種做法，各有適用的情境：用 `dark:` 變體跟著系統、用 `dark:` 變體跟著 class 或屬性、不寫 `dark:` 而是切換語意 token。這一章逐一展開，並用焙日記的後台比較它們。

## 預設行為：prefers-color-scheme

不需要任何設定，`dark:` 變體就能用。預設情況下，它編譯成 `prefers-color-scheme` 媒體查詢，跟著使用者的作業系統外觀：

```html dark-default.html
<article class="bg-white text-roast-950 dark:bg-roast-950 dark:text-roast-50">
  訂單 A1001
</article>
```

產出的 CSS：

```css 產出的 CSS（節錄）
@media (prefers-color-scheme: dark) {
  .dark\:bg-roast-950 {
    background-color: var(--color-roast-950);
  }
}
```

優點是零設定；缺點是使用者沒有地方手動切換，也看不到你的網站「現在是什麼模式」。後台類產品通常會有手動切換，所以預設行為只適合「完全跟隨系統就好」的頁面。

## 用 @custom-variant 改成 class 或屬性

`@custom-variant dark` 是覆寫 `dark` 這個變體的定義。官方給的兩個寫法，分別用 class 與 data 屬性：

```css app.css（class 策略）
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

```css app.css（data 屬性策略）
@import "tailwindcss";
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
```

寫法的意思：`&` 是「套用這個 `dark:` 的元素本身」，`:where(.dark, .dark *)` 的意思是「自己是 `.dark`，或自己在 `.dark` 的後代」。用 `:where()` 是因為它的選擇器權重為 0，不會讓 `dark:` 的規則變得比一般 utility 更難覆寫。縮寫形式只能用在不需要巢狀 `@slot` 的情況；需要巢狀時用區塊寫法：

```css app.css（區塊寫法，自訂變體）
@custom-variant theme-midnight {
  &:where([data-theme="midnight"] *) {
    @slot;
  }
}
```

這樣就多出一個 `theme-midnight:bg-black` 的變體。`@slot` 的位置就是 utility 的宣告被放進來的地方。

HTML 端：

```html orders.html（節錄）
<html lang="zh-Hant" data-theme="dark">
  <body>
    <div class="bg-white dark:bg-black"> … </div>
  </body>
</html>
```

解析：

- `data-theme="dark"` 在 `<html>` 上，`body` 與所有子孫都是「`[data-theme=dark]` 的後代」，所以 `dark:bg-black` 生效。
- 改成 `data-theme="light"` 或移除屬性，`dark:` 立刻失效，不需要重新建置，因為產生的 CSS 已經同時包含兩種狀態。
- 要用 `data-theme` 還是 `.dark`：看你有沒有其他程式庫已經定義了慣例。如果專案已有其他程式庫約定了 `.dark` class，就沿用 class；自己寫的後台用 `data-theme` 語意比較清楚，因為它可以有 `light`／`dark`／`midnight` 多個值，而 class 只有「有或沒有」。

### 記住使用者選擇、避免閃爍

只靠 `data-theme` 屬性會在重新整理後忘記選擇，並且在頁面載入、JavaScript 還沒執行時先閃一下預設主題。官方建議在 `<head>` 內放一段同步的行內腳本，在第一次繪製前設好屬性：

```html orders.html（<head> 內的腳本）
<script>
  // 在第一次繪製前執行，避免淺色畫面閃一下才變深色
  (function () {
    const saved = localStorage.theme; // 'light' | 'dark' | undefined（跟隨系統）
    const prefersDark = matchMedia('(prefers-color-scheme: dark)').matches;
    const dark = saved === 'dark' || (!saved && prefersDark);
    document.documentElement.dataset.theme = dark ? 'dark' : 'light';
  })();
</script>
```

```js theme-toggle.js
// 使用者明確選擇淺色 / 深色 / 跟隨系統
function setTheme(choice) {
  if (choice === 'system') localStorage.removeItem('theme');
  else localStorage.theme = choice;

  const dark =
    choice === 'dark' ||
    (choice === 'system' && matchMedia('(prefers-color-scheme: dark)').matches);
  document.documentElement.dataset.theme = dark ? 'dark' : 'light';
}
```

上面這段改寫自官方的 class 版本：邏輯相同，差別只是把 `classList.toggle('dark', …)` 換成設定 `data-theme`。官方也提到，這個偏好可以存在伺服器、由後端直接在 HTML 上輸出屬性，這樣連腳本都不需要。

易混點：

- `@custom-variant dark` 是「取代」不是「新增」：一旦覆寫，`dark:` 就不再看 `prefers-color-scheme`。想要「預設跟隨系統、使用者選擇後覆寫」，就像上面的腳本這樣，在腳本裡判斷系統偏好、再寫入屬性，而不是同時保留兩種 CSS。
- 變體裡的選擇器是 Tailwind 要產生 CSS 的「模板」，所以要把整個 `&:where(...)` 寫在括號裡，不要用不合法的選擇器。
- 要在自己的 CSS 裡使用同一個變體，用 `@variant`：

```css app.css（節錄）
.order-note {
  background: white;
  @variant dark {
    background: black;
  }
}
```

`@variant dark` 會套用目前 `dark` 變體的定義：預設編譯成 `@media (prefers-color-scheme: dark)`；你用 `@custom-variant` 覆寫之後，會跟著變成覆寫的條件。`@variant` 也能堆疊（`@variant hover:focus`）與並列（`@variant hover, focus`）；4.3.0 起支援這兩種寫法。

## 語意 token：不寫 dark: 的做法

用 `dark:` 的問題在開場已經看到：每個元素各寫兩套。另一種思路是把「顏色的意義」抽出來——頁面背景、文字、框線——各定義成語意變數，只有這幾個變數的值隨主題換，元素本身只寫一次：

```css app.css（節錄：語意 token）
:root {
  --surface: white;
  --ink: var(--color-roast-950);
  --line: var(--color-roast-100);
}
[data-theme="dark"] {
  --surface: var(--color-roast-950);
  --ink: var(--color-roast-50);
  --line: var(--color-roast-700);
}

@theme inline {
  --color-surface: var(--surface);
  --color-ink: var(--ink);
  --color-line: var(--line);
}
```

這就是上一章 `@theme inline` 的實戰。有了 `bg-surface`、`text-ink`、`border-line`，HTML 就不再需要 `dark:`：

```html semantic.html
<article class="rounded-xl border border-line bg-surface p-4 text-ink">
  <h2 class="font-display text-lg font-bold">訂單 A1001</h2>
  <p class="mt-1 text-sm">衣索比亞 耶加雪菲 ×2</p>
</article>
```

三種策略放在一起比較（用清單）：

- 策略一：預設 `dark:`＋`prefers-color-scheme`。零設定；使用者無法手動切換；每個元素寫兩套。
- 策略二：`@custom-variant dark`＋屬性或 class。可手動切換；仍是每個元素寫兩套，但 `dark:` 只在「語意不夠用」的少數地方用。
- 策略三：語意 token＋`@theme inline`。切換只動變數；元素只寫一次；新增元素不會忘記深色版本；代價是要先設計一組語意名稱，並且要懂 `inline` 的原因。

錯、勉強、正確對照：

```html 三種寫法對照
<!-- 錯：只寫淺色。深色模式下這張卡片仍是一塊白色 -->
<article class="bg-white text-roast-950">…</article>

<!-- 勉強：每個元素寫兩套。能用，但元素越多越容易漏，改色票要全站搜尋 -->
<article class="bg-white text-roast-950 dark:bg-roast-950 dark:text-roast-50">…</article>

<!-- 正確：用語意 token，切換主題時元素本身不變 -->
<article class="bg-surface text-ink">…</article>
```

怎麼選：

- 多數元素共用同一組背景、文字、框線 → 語意 token 為主，`dark:` 只處理例外。
- 品牌色票的某一階在深色模式需要換成另一階（例如頁首標題淺色用 `roast-700`、深色用 `roast-100`）→ 這種「換階」是特例，用 `dark:` 比為它多做一個語意名稱划算。
- 內容由 CMS 或使用者輸入、無法加 class → 只能用語意變數或選擇器，不能靠 `dark:`。
- 頁面簡單、只要跟隨系統 → 預設的 `dark:` 就夠，不要為了「架構」加複雜度。

不要期待：切換 `data-theme` 會自動改變圖片、SVG 內寫死的顏色、`<canvas>` 的內容或 `color-scheme`（原生表單控制項、捲軸）。這些要另外處理，例如對 `<html>` 設 `color-scheme: dark`，或用 `currentColor` 讓 SVG 跟著文字色。

# 自訂 utility 與元件抽取

重複的樣式有三種收斂方式：自己加一個 utility、用 CSS 寫元件、抽成框架元件。選哪一種，取決於重複發生在「樣式」還是「結構」。

## @utility：自訂工具類

`@utility` 讓你註冊一個真正的 utility：它會出現在 `utilities` 層，並且自動支援所有變體（`hover:`、`lg:`、`dark:`…）。最簡單的形式是固定值：

```css app.css（節錄）
@utility text-balance-title {
  text-wrap: balance;
  letter-spacing: -0.01em;
}
```

```html utility-demo.html
<h1 class="text-balance-title text-2xl lg:text-4xl">每週新烘焙的精品豆</h1>
```

解析：`text-balance-title` 可以直接用，也可以寫 `lg:text-balance-title`、`dark:text-balance-title`，Tailwind 會自己包好媒體查詢。沒有任何元素使用它時，它不會輸出（和內建 utility 一樣只生成用到的）；實測一個沒人用的 `@utility` 不會出現在輸出裡，用到的才會，連 `lg:` 版本都能生成。需要巢狀選擇器時直接寫在裡面：

```css app.css（節錄：巢狀）
@utility scrollbar-hidden {
  &::-webkit-scrollbar {
    display: none;
  }
}
```

### 功能型 utility

名稱後面加 `-*`，utility 就可以接收「值」。值從 token 或任意值取得，用 `--value()` 取用：

```css app.css（節錄）
@utility stack-* {
  display: flex;
  flex-direction: column;
  gap: --spacing(--value(integer));
}
```

```html stack-demo.html
<div class="stack-6">…</div>
```

編譯後：

```css 產出的 CSS（節錄）
.stack-6 {
  display: flex;
  flex-direction: column;
  gap: calc(var(--spacing) * 6);
}
```

`--value()` 可以接受幾種來源（官方文件）：

- 主題變數：`--value(--tab-size-*)`，從 `--tab-size-*` 命名空間找，如 `tab-github`。
- 內建型別：`--value(integer)`、`number`、`ratio`、`percentage`，對應 `tab-4` 這種裸值。
- 字面值：`--value("inherit", "initial")`。
- 任意值：`--value([integer])`，對應 `tab-[76]`。

可以在同一個 utility 裡並排寫多行，宣告不成立的那行會被省略；用 `--default()` 設預設值，用 `--modifier()` 接收斜線後面的修飾（如 `text-lg/7` 的 `/7`）。4.3 起 `--value()` 在功能型定義裡是必要的，沒有它的 `-*` 定義不再被接受。

怎麼選：

- 只是一組固定宣告、之後會一直重複 → 簡單的 `@utility`。
- 需要跟間距、顏色 token 連動 → 功能型 `@utility`，用 `--value(--color-*)` 或 `--spacing(--value(integer))`。
- 其實只是現有 utility 的組合 → 先想想是不是該用元件，不要硬做成 utility（見下一節）。

## @layer components 與 @apply

元件類（`.btn`、`.card`）是「一個名字代表一整組樣式」。Tailwind 的做法：把它放進 `components` 層，內容用 `@apply` 內嵌現成的 utility：

```css app.css（節錄）
@layer components {
  .btn {
    @apply inline-flex items-center gap-2 rounded-lg px-4 py-2 text-sm font-semibold transition-colors;
  }
  .btn-primary {
    @apply bg-roast-500 text-white hover:bg-roast-700;
  }
}
```

產出的 CSS：

```css 產出的 CSS（節錄）
@layer components {
  .btn-primary {
    border-radius: var(--radius-lg);
    background-color: var(--color-roast-500);
    padding-inline: calc(var(--spacing) * 4);
    padding-block: calc(var(--spacing) * 2);
    --tw-font-weight: var(--font-weight-semibold);
    font-weight: var(--font-weight-semibold);
    color: var(--color-white);
    &:hover {
      @media (hover: hover) {
        background-color: var(--color-roast-700);
      }
    }
  }
}
```

解析（這是輸出節錄，`.btn-primary` 與 `.btn` 都被展開成真正的宣告）：

- `@apply` 是把 utility 的宣告「複製」進你的規則，不是用 class 組合；每個元件都帶一份完整的宣告。
- `@apply` 裡可以用變體（`hover:bg-roast-700`），輸出時會包好對應的媒體查詢。
- 元件在 `components` 層，utility 在 `utilities` 層，後者較高。因此：

```html override.html
<button class="btn btn-primary rounded-none">方角按鈕</button>
```

這顆按鈕的 `border-radius` 計算後是 `0px`：`rounded-none` 在 `utilities` 層、`.btn` 在 `components` 層，層級較高的贏，與選擇器權重和順序無關。官方文件在 `@layer components` 一節就是這麼設計的：元件提供預設，個別使用處用 utility 覆寫。

### 同一件事的三種寫法

v3 與 v4 對「元件」的寫法不同：

```css 三種寫法對照
/* v3：Tailwind 自己攔截 @layer，只有用到的元件才會輸出 */
@layer components {
  .btn { border-radius: 0.5rem; padding: 0.5rem 1rem; }
}

/* v4 仍然可以這樣寫，但 @layer 現在是瀏覽器原生的 cascade layer，
   與 utility 的優先順序由原生 layer 決定 */
@layer components {
  .btn { border-radius: 0.5rem; padding: 0.5rem 1rem; }
}

/* v4：想要 hover:btn、lg:btn 這種「元件也能帶變體」→ 用 @utility */
@utility btn {
  border-radius: 0.5rem;
  padding: 0.5rem 1rem;
}
```

官方升級指南用 `@utility btn` 取代 v3 的 `@layer components { .btn }`，並說明「自訂 utility 會依它定義的屬性數量排序，所以像 `.btn` 這樣的元件仍然可以被一般的 utility 覆寫」。兩種寫法的差別：

- `@layer components { .btn {...} }`：原生 layer，永遠比 utility 低；不能加變體（`lg:btn` 不存在）；沒被用到也會輸出（它是普通 CSS，不經過「只生成用到的」流程；實測沒有任何元素使用 `.unused-comp`，它仍然出現在輸出裡）。
- `@utility btn {...}`：進 `utilities` 層，會依用到的 class 才輸出；可以 `hover:btn`、`lg:btn`；排序靠「屬性數量」讓它盡量低於單一屬性的 utility。

選擇：要變體或要 tree-shaking → `@utility`；純粹是「預設值＋可被覆寫」→ `@layer components`。

### 在 Vue、Svelte 與 CSS Modules 使用 @apply

被打包工具分開處理的樣式區塊（Vue 的 `<style>`、Svelte、CSS Modules）看不到你主樣式表裡的 token、自訂 utility 與變體。要用 `@apply` 或 `@variant`，需要用 `@reference` 引入主樣式表（只供參考，不會重複輸出 CSS）：

```vue OrderCard.vue
<template>
  <h2>訂單</h2>
</template>

<style>
  @reference "../../app.css";

  h2 {
    @apply font-display text-lg font-bold text-roast-700;
  }
</style>
```

官方的另一個建議更省事：在這些區塊直接寫 `var(--color-roast-700)`，不經 Tailwind 處理，也能加快建置。

## 抽成 CSS 元件還是框架元件

前面三種收斂方式要怎麼選？先把三種做法擺在同一個情境：焙日記有 30 個地方用到「標記出貨」按鈕。

錯：複製貼上 class 字串（開場 v3 的做法）。30 份拷貝，改一次要改 30 次，漏掉一份沒有人知道。

勉強：CSS 元件（`.btn .btn-primary`）。樣式只有一份，改一次全站生效，適合 CMS 輸出的 HTML、無法抽框架元件的靜態頁面、第三方元件的樣式覆寫。缺點是它把「結構」留在 HTML：按鈕內的圖示、載入中旋轉、`disabled` 的行為，仍然要每次手寫。

正確（有元件框架時）：抽成框架元件，樣式用 class 對照表：

```jsx ShipButton.jsx
// 按鈕的結構、狀態、樣式全部在一個地方
const styles = {
  primary: 'bg-roast-500 text-white hover:bg-roast-700',
  ghost: 'border border-line text-ink hover:bg-line',
};

export function ShipButton({ variant = 'primary', loading, children, ...props }) {
  return (
    <button
      type="button"
      className={`inline-flex items-center gap-2 rounded-lg px-4 py-2 text-sm font-semibold ${styles[variant]}`}
      disabled={loading}
      {...props}
    >
      {loading && <Spinner />}
      {children}
    </button>
  );
}
```

注意這份寫法裡 `styles` 的值都是「完整的 class 名稱」，這是下一章內容偵測的要求，不能寫成字串拼接。

怎麼選（條件 → 選擇）：

- 有 React、Vue 這類元件框架，而且重複的不只是樣式（還有結構、狀態、事件）→ 抽成框架元件；這也是官方文件在 `@layer components` 一節的建議（避免不必要的元件類別，回到「管理重複」的指南）。
- 重複只是樣式、沒有框架（伺服器渲染的模板、靜態頁、CMS）→ CSS 元件，放 `@layer components` 用 `@apply`。
- 要讓元件也能 `hover:`、`lg:` → `@utility`。
- 只有三五個地方、之後也不會增加 → 不用抽；為了「看起來乾淨」把兩個地方的 class 抽成元件，之後每次要微調都得先找到元件，反而增加成本。

不要期待：`@apply` 能讓 HTML 的 class 變短而不付代價。每個 `@apply` 的元件都在 CSS 輸出裡展開成完整宣告，用得越多，最後的 CSS 越大；而且 `@apply` 的元件在 `components` 層，與你在 HTML 加的 utility 疊在一起時，要從 layer 的角度理解誰贏誰輸，比單純看 class 字串更難除錯。

# 內容偵測、@source 與 Container Query

這一章講兩件互相獨立、但都在 v4 設定位置改變的事：Tailwind 怎麼找出你用了哪些 class（影響「為什麼樣式沒生成」），以及 v4 內建的容器查詢變體。

## Tailwind 怎麼找出你用了哪些 class

v4 不再需要 `content` 設定。它掃描專案裡的原始檔，但不把檔案當程式碼解析，只當純文字：找出所有「可能是 class 名稱」的字串，逐一嘗試生成 CSS，生成不出來的就丟掉。

這個機制直接導出一條規則：class 名稱必須以完整字串出現在原始碼裡。官方文件舉的例子：

```jsx 錯與對
// 錯：Tailwind 看不到 bg-red-600，只看到 `bg-${color}-600` 這串樣板
function Button({ color, children }) {
  return <button className={`bg-${color}-600 hover:bg-${color}-500`}>{children}</button>;
}

// 對：把屬性對應到完整的 class 名稱
function Button({ color, children }) {
  const colorVariants = {
    blue: 'bg-blue-600 hover:bg-blue-500',
    red: 'bg-red-600 hover:bg-red-500',
  };
  return <button className={colorVariants[color]}>{children}</button>;
}
```

預設掃描範圍：專案裡所有檔案，除了 `.gitignore` 列出的、`node_modules`、二進位檔、CSS 檔與常見的 lock 檔。

易混點：

- 「`.gitignore` 裡的檔案不掃」是最常見的意外來源。例如放在 `node_modules` 的 UI 套件使用了 Tailwind class，預設不會被掃到，樣式會「缺一塊」。
- 掃描是純文字比對，所以 class 寫在註解、Markdown、JSON 裡也會被當成「用到了」。
- 不要把 class 寫在 CSS 檔裡期待它被掃到：CSS 檔不被掃描。

## @source 系列指令

當自動偵測不夠用，用 `@source` 系列指令調整，路徑都相對於這份樣式表。以下依官方文件整理：

```css app.css（節錄）
@import "tailwindcss";

/* 補掃：UI 套件在 node_modules，預設被忽略 */
@source "../node_modules/@acmecorp/ui-lib";

/* 排除：舊版元件完全沒用 Tailwind，別浪費時間掃 */
@source not "../src/components/legacy";
```

另外三種進階用法：

```css app.css（節錄）
/* 設定掃描基準路徑（monorepo 從根目錄執行建置指令時） */
@import "tailwindcss" source("../src");

/* 完全關閉自動偵測，改成明確列出（多份樣式表各管各的） */
@import "tailwindcss" source(none);
@source "../admin";
@source "../shared";

/* 安全清單：class 沒出現在原始碼，也要強制生成 */
@source inline("{hover:,focus:,}underline");
@source inline("{hover:,}bg-roast-{50,{100..900..100},950}");
```

`@source inline()` 是 v3 `safelist` 的替代品：官方升級指南明說 v4 不支援 `safelist`、`corePlugins` 與 `separator` 這三個 JavaScript 設定選項，要安全清單請用 `@source inline()`。大括號展開可以一次列出變體與色階：`{hover:,focus:,}underline` 同時生成 `underline`、`hover:underline`、`focus:underline`；`{100..900..100}` 是從 100 到 900、間隔 100。`@source not inline()` 則是反過來「不要生成」。

實際用途：後端 CMS 讓編輯者輸入 class 名稱、顏色清單來自資料庫，這種「原始碼裡不會出現完整字串」的情況，要用 `@source inline()` 把可能出現的值列出來。

怎麼選：

- 樣式沒出現，先檢查 class 是不是以完整字串寫在被掃描的檔案裡（動態拼接最常見）。
- 套件在 `node_modules` → `@source` 指過去。
- 動態值有有限集合 → 優先用完整 class 的對照表（上一節），其次 `@source inline()`。
- 不要期待 `@source` 讓 Tailwind「執行」你的程式碼找出動態 class；它永遠是文字掃描。

## 內建的 Container Query 變體

v4 把 container query 內建進核心，不再需要 v3 的 `@tailwindcss/container-queries` 外掛。用法是兩步：在父層標記一個容器，在子層用 `@sm:`、`@md:` 等變體：

```html container-demo.html
<section class="@container rounded-xl border border-line p-4">
  <div class="flex flex-col gap-3 @md:flex-row @md:items-center @md:justify-between">
    <p>本週訂單 128 筆</p>
    <button type="button" class="btn btn-primary">匯出出貨單</button>
  </div>
</section>
```

產出的 CSS：

```css 產出的 CSS（節錄）
.\@container {
  container-type: inline-size;
}
@container (width >= 28rem) {
  .\@md\:flex-row {
    flex-direction: row;
  }
}
```

解析：

- `@container` 這個 class 給元素 `container-type: inline-size`，讓它成為「寬度查詢的容器」。
- `@md:` 的斷點來自 `--container-md`（預設 `28rem`，即 448px），和視窗斷點 `--breakpoint-md`（`48rem`）是兩套不同的命名空間，也是不同的值。
- 規則看的是「最近的祖先容器」的寬度，不是視窗寬度。所以同一張訂單卡片放進側欄（窄）與主欄（寬），會各自選擇直排或橫排。這是容器查詢存在的理由：元件不需要知道自己被放在哪裡。

其他寫法（官方文件）：

```html container-variants.html
<!-- 最大寬度：容器小於 md 時直排 -->
<div class="@container"><div class="flex flex-row @max-md:flex-col">…</div></div>

<!-- 範圍：sm 到 md 之間 -->
<div class="@container"><div class="flex flex-row @sm:@max-md:flex-col">…</div></div>

<!-- 具名容器：避免多層容器時查詢到錯的那一個 -->
<div class="@container/main">
  <div class="flex flex-row @sm/main:flex-col">…</div>
</div>

<!-- 任意值 -->
<div class="@container"><div class="flex flex-col @min-[475px]:flex-row">…</div></div>
```

自訂容器斷點用 `--container-*`：

```css app.css（節錄）
@theme {
  --container-8xl: 96rem;
}
```

新增 `@8xl:` 變體。注意 `--container-*` 同時也是 `max-w-md` 這類寬度 utility 的來源，改了它也會連動寬度 utility。

4.3.0 新增 `@container-size`，給需要「區塊方向」容器單位（如 `cqb`）的情況，因為 `@container` 預設只監看行內方向（寬度）：

```html container-size.html
<div class="@container-size h-96">
  <div class="h-[50cqb]">高度是容器的一半</div>
</div>
```

### 同一張訂單卡片放進兩種寬度

容器查詢的好處要放進真正的版面才看得到。下面是焙日記的訂單頁：左邊是窄的側欄「待出貨」，右邊是主欄「所有訂單」，兩處使用同一個 `OrderCard`：

```html orders-layout.html
<div class="grid gap-6 lg:grid-cols-[18rem_1fr]">
  <aside class="@container">
    <!-- 側欄寬度約 18rem（288px），小於 @md 的 28rem -->
    <article class="flex flex-col gap-2 @md:flex-row @md:items-center rounded-xl border border-line p-4">
      <h3 class="font-bold">訂單 A1001</h3>
      <button type="button" class="btn btn-primary">標記出貨</button>
    </article>
  </aside>

  <main class="@container">
    <!-- 主欄寬度遠大於 28rem -->
    <article class="flex flex-col gap-2 @md:flex-row @md:items-center rounded-xl border border-line p-4">
      <h3 class="font-bold">訂單 A1002</h3>
      <button type="button" class="btn btn-primary">標記出貨</button>
    </article>
  </main>
</div>
```

解析：兩張卡片的 class 一字不差，側欄那張因為所在容器只有約 288px，沒達到 `@md` 的 448px，按鈕在標題下方（直排）；主欄那張容器夠寬，標題與按鈕並排（橫排）。如果改用視窗斷點 `md:`，兩張卡片會「同時」切換，無法在同一個畫面裡各自適應。

在 1280px 寬的視窗實測：`lg:grid-cols-[18rem_1fr]` 生效，側欄 `aside` 寬 288px、主欄 `main` 寬 888px；側欄卡片的 `flex-direction` 是 `column`，主欄卡片是 `row`。觀察方式：在 DevTools 的 Styles 面板選取卡片，可以看到 `@container (width >= 28rem)` 的規則在主欄那張是有效的、在側欄那張是被劃掉或未命中的。注意視窗小於 `lg`（64rem）時，兩欄會疊成單欄、各自變成整個視窗寬，只要這個寬度達到 448px，側欄的卡片也會變成橫排。

視窗斷點與容器斷點怎麼選：

- 整個頁面的版面（側欄收合、導覽列換形態）→ 視窗斷點 `md:`。
- 一個可重複使用的元件（訂單卡片、統計方塊）會放在不同寬度的區域 → 容器查詢 `@md:`。
- 不要期待容器查詢能查「高度」：預設的 `@container` 只有寬度；需要高度用 `@container-size`。
- 容器本身不能查詢自己：`@md:` 寫在標了 `@container` 的同一個元素上不會生效，必須寫在後代元素。

# 從 v3 搬到 v4 的對照

這一章把 v3 到 v4 與「token 與客製化」有關的差異逐項列出。內容整理自官方升級指南（tailwindcss.com/docs/upgrade-guide）；官方提供自動遷移工具 `@tailwindcss/upgrade`（需要 Node.js 20 以上），建議在新分支上跑，再逐項檢查差異。

## 設定與指令

- 瀏覽器需求：v4.0 的最低版本是 Safari 16.4、Chrome 111、Firefox 128。需要更舊的瀏覽器就留在 v3.4。
- `@tailwind base/components/utilities` 移除，改成 `@import "tailwindcss";`。
- `tailwind.config.js` 不再自動偵測。要沿用，在 CSS 加 `@config "../../tailwind.config.js";`；`@config` 與 `@plugin` 可以和 `@theme`、`@utility` 並存，CSS 裡的定義優先，因此可以逐步搬家。
- 不支援的 JS 設定：`corePlugins`、`safelist`、`separator`。官方沒有提供 `corePlugins` 的替代方案。
- `theme()` 函式棄用，改用 CSS 變數。
- `resolveConfig` 移除，用 `getComputedStyle` 讀 CSS 變數。
- PostCSS 外掛搬到 `@tailwindcss/postcss`；Vite 用 `@tailwindcss/vite`；CLI 搬到 `@tailwindcss/cli`。
- Sass、Less、Stylus 不支援。官方的說法是把 Tailwind 本身當預處理器；巢狀、變數、`@import` 都已內建。
- 前綴改成變體風格：`tw:flex tw:hover:bg-red-600`；`@import "tailwindcss" prefix(tw);`，`@theme` 裡仍不寫前綴，但產生的 CSS 變數會帶前綴。

## 寫法與語意

- 自訂 utility：v3 的 `@layer utilities { .tab-4 {...} }` 改成 `@utility tab-4 {...}`。
- 容器 `container` 的 `center`、`padding` 設定移除，改用 `@utility container { margin-inline: auto; padding-inline: 2rem; }` 擴充。
- 任意值的 CSS 變數：`bg-[--brand]` 改成 `bg-(--brand)`。
- `!` 重要性修飾字移到最後：`flex!`、`hover:bg-red-600/50!`；舊的前置寫法仍可用，但已棄用。
- 變體堆疊順序改成由左到右，如 `first:*:pt-0` 要改成 `*:first:pt-0`。
- 網格逗號：`grid-cols-[max-content,auto]` 改成底線 `grid-cols-[max-content_auto]`。
- 漸層：覆寫其中一個色標不會再重設整條漸層；要移除中間色標用 `via-none`。
- `hover:` 只在支援 hover 的裝置生效；想恢復 v3 行為，用 `@custom-variant hover (&:hover);`。

## 預設值與重命名

- 移除的 utility 與替代：`bg-opacity-*` 等 `*-opacity-*` 改用斜線修飾（`bg-black/50`）；`flex-shrink-*`、`flex-grow-*` 改成 `shrink-*`、`grow-*`；`overflow-ellipsis` 改成 `text-ellipsis`；`decoration-slice`／`decoration-clone` 改成 `box-decoration-*`。
- 陰影、圓角、模糊的尺度整體往下移一階：`shadow-sm` → `shadow-xs`、`shadow` → `shadow-sm`；`rounded-sm` → `rounded-xs`、`rounded` → `rounded-sm`；`blur-sm` → `blur-xs`、`blur` → `blur-sm`；`drop-shadow` 與 `backdrop-blur` 同理。`outline-none` → `outline-hidden`（新的 `outline-none` 真的設 `outline-style: none`）；`ring` 的預設寬度從 3px 變成 1px，要保留舊外觀用 `ring-3`。
- 預設邊框與分隔線顏色從 `gray-200` 變成 `currentColor`；`ring` 預設顏色從 `blue-500` 變成 `currentColor`。要恢復 v3 行為，用 `@layer base` 重設邊框顏色，或在 `@theme` 設 `--default-ring-width: 3px;` 與 `--default-ring-color: var(--color-blue-500);`。
- Preflight 的差異：placeholder 顏色改成目前文字色的 50% 不透明度；按鈕預設游標是 `default` 而不是 `pointer`；`<dialog>` 的 margin 被重設。
- `hidden` 屬性：`block`、`flex` 這類 display utility 不再覆蓋 `hidden` 屬性（`hidden="until-found"` 除外）。
- 過渡：`transition` 與 `transition-colors` 包含 `outline-color`；`rotate-*`、`scale-*`、`translate-*` 改用獨立的 CSS 屬性，`transform-none` 不再重設它們。
- `space-x-*`、`space-y-*`、`divide-*` 的選擇器改成 `:not(:last-child)` 為基礎，行內元素或子元素各有 margin 時結果可能不同，建議改用 `flex` 或 `grid` 搭配 `gap`。

對焙日記這份後台，實際影響最大的是三件：`bg-[--chart-accent]` 這類寫法會靜默失效、元件上的 `shadow-sm` 看起來比之前輕（因為整體往下移一階）、以及按鈕游標不再自動變成手指。其中游標若要恢復，官方給的做法是：

```css app.css（節錄）
@layer base {
  button:not(:disabled),
  [role="button"]:not(:disabled) {
    cursor: pointer;
  }
}
```

漸進式搬家的建議順序：先換成 `@import "tailwindcss"` 並用 `@config` 載入舊設定，讓專案先跑起來；再把 `colors`、`fontFamily`、`screens` 逐項改寫成 `@theme`；最後刪掉 `tailwind.config.js` 與 `content`，並以 `@source` 補回偵測不到的路徑。每一步都對照上面的預設值清單檢查畫面。

# 瀏覽器支援

Tailwind CSS 4 是「只支援現代瀏覽器」的版本。官方文件的相容性頁面與升級指南寫明，v4.0 的核心功能依賴下列最低版本：

- Chrome 111（2023 年 3 月）
- Safari 16.4（2023 年 3 月）
- Firefox 128（2024 年 7 月）

官方說明理由是 v4 依賴 `@property`、`color-mix()` 等特性；需要更舊瀏覽器就留在 v3.4。要分清楚每個最低版本是由哪個特性決定的，可以對照 MDN 的相容性資料：

- `@property`（自訂屬性註冊）：Chrome 85、Safari 16.4、Firefox 128。Firefox 128 與 Safari 16.4 的下限由它決定。
- `color-mix()`：Chrome 111、Safari 16.2、Firefox 113。Chrome 111 的下限由它決定。
- 色彩 `oklch()`（預設色票使用的色彩空間）：Chrome 111、Safari 15.4、Firefox 113。
- Cascade layers（`@layer`）：Chrome 99、Safari 15.4、Firefox 97。
- 媒體查詢範圍語法（`@media (width >= 40rem)`，斷點使用）：Chrome 104、Safari 16.4、Firefox 63。
- 容器查詢（`@container`）：Chrome 105、Safari 16、Firefox 110。
- `prefers-color-scheme`（預設的深色模式）：Chrome 76、Safari 12.1、Firefox 67。

換句話說，三個下限各由不同特性把關：Safari 16.4 與 Firefox 128 因為 `@property`，Chrome 111 因為 `color-mix()`。Tailwind 在輸出裡替部分特性放了退路：透明度修飾（`bg-roast-500/50`）與 `--alpha()` 會先輸出一個用 `srgb` 計算的版本，再用 `@supports (color: color-mix(in lab, red, red))` 包一個 `oklab` 版本；`@property` 與其對應的初始值則放在 `@layer properties` 裡，用 `@supports` 處理較舊的 WebKit 與 Gecko。這些退路只是降低落差，並不代表低於官方最低版本也能使用。

{% caniuse css-cascade-layers %}

{% caniuse css-container-queries %}

{% caniuse css-media-range-syntax %}

{% caniuse prefers-color-scheme %}

`@property` 與 `color-mix()` 請直接看 MDN 頁面的相容性表格。另外，官方也提醒：Tailwind 有一些針對新特性的 utility 與變體，例如 `field-sizing: content`、`@starting-style`、`text-wrap: balance`，支援度比核心更有限，目標瀏覽器若不支援就不要用。

{% blockquote Tailwind CSS 相容性文件 https://tailwindcss.com/docs/compatibility %}{% endblockquote %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/CSS/@property %}{% endblockquote %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/CSS/color_value/color-mix %}{% endblockquote %}

{% blockquote Tailwind CSS 升級指南 https://tailwindcss.com/docs/upgrade-guide %}{% endblockquote %}

# 專有名詞中英對照

## 從 tailwind.config.js 到 CSS-first

- 設計 token（design token）
- 優先採用 CSS 的設定方式（CSS-first configuration）
- 設定檔（configuration file）
- 預處理器（preprocessor）
- 深色模式（dark mode）
- 元件（component）

## @theme 與設計 token

- 疊層（cascade layer）
- 重置樣式（preflight）
- 命名空間（namespace）
- 主題變數（theme variable）
- 工具類（utility class）
- 變體（variant）
- 斷點（breakpoint）
- 自訂屬性（custom property）
- 靜態內嵌（`@theme inline`／`@theme static`）
- 任意值（arbitrary value）

## 深色模式與語意 token

- 自訂變體（custom variant）
- 系統偏好（system preference）
- 語意 token（semantic token）
- 閃爍（flash of unstyled content, FOUC）

## 自訂 utility 與元件抽取

- 功能型工具類（functional utility）
- 修飾字（modifier）
- 元件類（component class）
- 引用（reference）

## 內容偵測、@source 與 Container Query

- 內容偵測（content detection）
- 安全清單（safelist）
- 容器查詢（container query）
- 具名容器（named container）

## 從 v3 搬到 v4 的對照

- 升級指南（upgrade guide）
- 遷移工具（upgrade tool）
- 相容性（compatibility）
