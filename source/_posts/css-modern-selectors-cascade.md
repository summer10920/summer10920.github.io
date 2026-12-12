---
title: 'CSS 現代選擇器與層疊：:is()、:where()、:has()、Nesting 與 @layer'
categories:
  - 前端
  - HTML/CSS
tag:
  - CSS
  - HTML
date: 2027-04-10 12:00:00
---

![](assets/images/banner/css.png)

設計系統的元件被頁面層的舊樣式蓋掉、想讓父層跟著子層的狀態變色卻只能靠 JavaScript 加 class、同一組選擇器在檔案裡寫了十幾遍——這三種痛，現在都有原生 CSS 的答案。閱讀順序：痛點 → `:is()`／`:where()`／Nesting（選擇器怎麼寫得短、權重怎麼算）→ `:has()`（用子孫選父層）→ `@layer`（優先序先於權重）→ 組合與怎麼選 → 瀏覽器支援 → 名詞。

<!-- more -->

權重 (id, class, type) 的基本算法、`@scope` 內的 proximity 判定，見 {% post_link css-scope @scope 那一篇的層疊章 %}；本篇不重講，只在它的基礎上加進 `:is()`、`:where()`、`:has()`、Nesting 與 `@layer` 這四個會改變決勝順序的東西。元件寫在容器裡、依容器寬度變化的部分，見 {% post_link css-container-queries CSS Container Queries %}；巢狀裡也能直接寫 `@container`。

{% note info %}
**範例的跑法**
每個有檔名的程式碼區塊都能存成同名檔案，放在同一個資料夾，用瀏覽器直接開 `order-center.html`；`@import` 載入的樣式表在 `file://` 下也能用。本篇的範例以 Chromium 系瀏覽器為準；各瀏覽器從哪個版本開始支援，放在文末的「瀏覽器支援」。
{% endnote %}

# 為什麼樣式會在訂單中心打架

一個設計系統提供元件，一個頁面又帶著好幾年累積下來的樣式，兩邊在同一個元素上相遇時，誰贏是由規則算出來的，而不是由「誰比較合理」決定。這一章先把一份完整的頁面放出來，看現有做法在哪四個地方出問題；後面每一章各解其中一個。

## 訂單中心：一份跑得起來的頁面

訂單中心是電商後台的一頁：上方有促銷橫幅，下方是訂單卡片清單。卡片來自設計系統（`ui-kit.css`，提供 `.btn`、`.order-card`、`.badge`），頁面自己另有一份多年前為舊版按鈕寫的 `page.css`。三張卡片分別是已付款、配送中、已取消；前兩張有「加購禮物包裝」的核取方塊與「收件人」必填欄位。

```html order-center.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>訂單中心</title>
    <link rel="stylesheet" href="ui-kit.css" />
    <link rel="stylesheet" href="page.css" />
  </head>
  <body>
    <main class="page-orders">
      <h1>我的訂單</h1>

      <aside class="promo-banner">
        <h2>本週滿額折扣</h2>
        <button class="btn btn--primary" type="button">領取優惠</button>
      </aside>

      <section class="order-list">
        <article class="order-card" data-status="paid">
          <header class="order-card__header">
            <h2 class="order-card__title">訂單 #20418</h2>
            <span class="badge badge--success">已付款</span>
          </header>
          <div class="order-card__body">
            <p>Keychron K2 機械鍵盤 × 1</p>
            <label class="order-card__option">
              <input type="checkbox" name="gift" /> 加購禮物包裝
            </label>
            <label class="field">
              收件人
              <input type="text" name="receiver" required />
            </label>
          </div>
          <footer class="order-card__actions">
            <button class="btn btn--primary" type="button">查看明細</button>
            <button class="btn btn--danger" type="button">申請退貨</button>
          </footer>
        </article>

        <article class="order-card" data-status="shipping">
          <header class="order-card__header">
            <h2 class="order-card__title">訂單 #20419</h2>
            <span class="badge badge--info">配送中</span>
          </header>
          <div class="order-card__body">
            <p>無線滑鼠 × 2</p>
            <label class="order-card__option">
              <input type="checkbox" name="gift" checked /> 加購禮物包裝
            </label>
            <label class="field">
              收件人
              <input type="text" name="receiver" value="王小明" required />
            </label>
          </div>
          <footer class="order-card__actions">
            <button class="btn btn--primary" type="button">追蹤物流</button>
          </footer>
        </article>

        <article class="order-card" data-status="cancelled">
          <header class="order-card__header">
            <h3 class="order-card__title">訂單 #20377</h3>
            <span class="badge badge--muted">已取消</span>
          </header>
          <div class="order-card__body">
            <p>USB-C 充電線 × 3</p>
          </div>
          <footer class="order-card__actions">
            <button class="btn" type="button">重新購買</button>
          </footer>
        </article>
      </section>
    </main>
  </body>
</html>
```

設計系統這一份是典型的「元件庫」寫法：按鈕與徽章的變體各一個 class，卡片裡有些規則為了不影響別處，寫成帶外層 class 的後代選擇器。

```css ui-kit.css
/* ui-kit.css —— 設計系統：按鈕、卡片、徽章 */
.btn {
  padding: 0.5rem 1rem;
  border: 0;
  border-radius: 6px;
  font: inherit;
  cursor: pointer;
  background: #e2e8f0;
  color: #0f172a;
}
.btn--primary {
  background: #2563eb;
  color: #fff;
}
.btn--danger {
  background: #dc2626;
  color: #fff;
}

.order-card {
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  padding: 1rem;
  margin-block: 1rem;
  background: #fff;
}
.order-card .order-card__title {
  font-size: 1.125rem;
  margin: 0;
}
.order-card .order-card__actions .btn {
  padding: 0.5rem 1rem;
  margin-inline-end: 0.5rem;
}

.badge {
  padding: 0.125rem 0.5rem;
  border-radius: 999px;
  font-size: 0.875rem;
}
.badge--success { background: #dcfce7; color: #166534; }
.badge--info { background: #dbeafe; color: #1e40af; }
.badge--muted { background: #e2e8f0; color: #475569; }
```

頁面層的 `page.css` 是更早以前寫的：那時候頁面上的按鈕都是沒有 class 的 `<button>`，所以選擇器直接掛在 `.order-list` 底下。

```css page.css
/* page.css —— 訂單中心頁面層樣式（多年前為舊版按鈕寫的） */
.page-orders h2 {
  font-size: 1.5rem;
  color: #111827;
}
.page-orders .order-list button {
  background: #64748b;
  color: #fff;
  border-radius: 0;
}
```

**解析：開起來會看到什麼**

- 促銷橫幅裡的「領取優惠」是藍色圓角：它不在 `.order-list` 裡，`page.css` 的按鈕規則碰不到它。
- 三張卡片裡的所有按鈕——包含「申請退貨」這顆應該是紅色的——全部變成灰色直角。設計系統寫的 `.btn--primary`、`.btn--danger`、`.btn` 都沒有生效。
- 在 DevTools 的 Elements 選一顆卡片裡的主按鈕，看 Styles 面板：`.btn--primary` 的 `background` 被劃掉，贏的是 `.page-orders .order-list button`。
- 卡片標題的字級是 1.125rem（設計系統的值），不是 `page.css` 的 1.5rem：這一組是設計系統贏了。同一個元素上，有的屬性是設計系統贏、有的是頁面層贏，沒有一個全域的「誰比較大」。

## 痛點一：頁面舊樣式蓋掉元件

先算權重（用 {% post_link css-scope @scope 那一篇 %} 的寫法 (id, class, type)）。`.btn--primary` 是 (0,1,0)；`.page-orders .order-list button` 是兩個 class 加一個元素，(0,2,1)。權重高的贏，跟檔案順序無關，所以即使 `ui-kit.css` 在 `page.css` 後面載入，結果也一樣。

團隊常見的反應有兩種：

```css attempts.css
/* 勉強一：把權重抬到比對方高 */
.order-card .btn.btn--primary {          /* (0,3,0) > (0,2,1) */
  background: #2563eb;
}

/* 勉強二：!important 一次解決 */
.btn--danger {
  background: #dc2626 !important;
}
```

兩種都「有效」，也都是在拉高軍備：下一個要在設計系統之上再覆寫的人，得寫出權重更高的選擇器，或者也上 `!important`；而 `!important` 一旦進了設計系統，頁面端就只剩 `!important` 可以對抗。問題的根源是「來源」（誰寫的、該不該蓋誰）被迫用「權重」這個無關的維度去表達。

## 痛點二：元件的選擇器太重，別人覆寫更重

設計系統自己也犯了同樣的毛病：為了「確保卡片裡的按鈕間距一致」，它把規則寫成 `.order-card .order-card__actions .btn`，權重 (0,3,0)。現在頁面要做一個緊湊版清單，把卡片裡的按鈕縮小：

```css compact.css
/* 錯：(0,2,0) 輸給元件的 (0,3,0)，按鈕完全不變 */
.order-list--compact .btn {
  padding: 0.25rem 0.5rem;
}

/* 勉強：寫得比元件更重，才蓋得過去 */
.order-list--compact .order-card .order-card__actions .btn {
  padding: 0.25rem 0.5rem;
}
```

把 `<section class="order-list">` 改成 `<section class="order-list order-list--compact">` 之後，第一種寫法完全看不到差異；第二種得照著設計系統的 DOM 結構一路抄下去，設計系統改了結構，頁面端就壞。

## 痛點三：父層依子層狀態變化，只能靠 JavaScript

需求：勾選「加購禮物包裝」時，整張卡片換成琥珀色底與邊框；收件人欄位還沒填（`required` 驗證失敗）時，卡片左側出現紅色警示條。CSS 的選擇器一向只能由外往內選，沒有「這張卡片裡有一個被勾選的 checkbox」這種寫法，所以做法是 JavaScript 替卡片加 class：

```js order-center.js
// 勾選狀態 → 卡片 class
document.querySelectorAll('.order-card').forEach((card) => {
  const gift = card.querySelector('input[name="gift"]');
  const receiver = card.querySelector('input[name="receiver"]');

  const sync = () => {
    card.classList.toggle('is-gift', Boolean(gift?.checked));
    card.classList.toggle('has-invalid', Boolean(receiver && !receiver.validity.valid));
  };

  gift?.addEventListener('change', sync);
  receiver?.addEventListener('input', sync);
  sync(); // 初始狀態也要同步一次
});
```

這段不難，但每一處都是成本：事件要掛對、初始狀態要補一次、動態插入的卡片要再掛一次、框架重新渲染把 class 洗掉要處理，而且樣式的真相分散在兩個地方——CSS 寫 `.is-gift`，JavaScript 決定何時有。

## 痛點四：重複的選擇器與巢狀

卡片裡標題可能是 `h2`、`h3`、`h4`，hover 與鍵盤 focus 要同樣的外觀，結果檔案裡是這樣：

```css repeated.css
.order-card h2,
.order-card h3,
.order-card h4 {
  margin: 0;
  line-height: 1.3;
}

.order-card .btn:hover,
.order-card .btn:focus-visible {
  outline: 2px solid #1d4ed8;
  outline-offset: 2px;
}
```

前綴 `.order-card` 重複、列舉重複。團隊要嘛接受，要嘛引入 Sass 之類的預處理器用巢狀整理——也就是說，為了「少寫幾個字」多了一個建置步驟。

## 命名約定與 !important 能解到哪裡

最常見的緩解是命名約定：BEM（Block Element Modifier，區塊／元素／修飾）把每個元件的 class 取成 `order-card__title` 這種全站唯一的名字，選擇器就不必再靠後代關係定位，權重也都落在單一 class 的 (0,1,0)。這確實讓痛點二大幅減少——元件內部不再有 `.order-card .order-card__actions .btn` 這種重選擇器。但它處理不了：

- 來源之間的衝突。舊頁面的 `.page-orders .order-list button` 是元素選擇器配上後代關係，根本不在 BEM 的規則之內；命名約定只約束「自己人」。
- 第三方樣式。客服小工具附帶的 `button { … }` 不會因為你的元件叫 `.btn` 就讓步。
- 父層依子層變化。BEM 的修飾符（`order-card--gift`）仍然要有人在 JavaScript 裡加上。

`!important` 是另一條常走的路，它的問題在前面「勉強二」已經說過：一旦有人用了，下一個人也只能用。這四個痛點需要的是工具層級的回答，而不是更嚴格的紀律。

## 四個痛點各對到哪個功能

{% mermaid graph LR %}
P1["痛點一<br/>頁面舊樣式蓋掉元件"] --> L["@layer<br/>先比來源，再比權重"]
P2["痛點二<br/>元件選擇器太重"] --> W[":where()<br/>權重歸零"]
P3["痛點三<br/>父層依子層狀態變化"] --> H[":has()<br/>用子孫選父層"]
P4["痛點四<br/>重複與巢狀"] --> I[":is() 與 Nesting<br/>清單與巢狀"]

classDef pain fill:#f8d7da,stroke:#842029,color:#842029
classDef fix fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class P1,P2,P3,P4 pain
class L,W,H,I fix
{% endmermaid %}

四個功能放在一起講，是因為它們都動到「誰選中、誰決勝」這條線：`:is()`、`:where()`、`:has()` 與 Nesting 的 `&` 都有自己的權重規則，`@layer` 則在權重之前先插入一道關卡。下一章先從選擇器層級的兩個清單偽類與巢狀開始。

# 縮短選擇器：:is()、:where() 與原生 Nesting

這一章處理痛點四與痛點二：`:is()` 把重複的部分收成一份清單，`:where()` 做同一件事但把權重歸零，Nesting 讓整份規則不必重寫外層。三者共通的核心是「權重怎麼算」，這是全篇最容易算錯、也最影響設計決策的地方，所以放在最前面講清楚。

## :is()：把重複的部分收成一個清單

`:is()` 接受一個選擇器清單，元素只要符合其中任何一個就匹配。它在選擇器裡只做一件事：把「前綴相同、後綴不同」的幾條規則合併。

```css order-card.css
/* 痛點四的兩組重複，改寫後 */
.order-card :is(h2, h3, h4) {
  margin: 0;
  line-height: 1.3;
}

.btn:is(:hover, :focus-visible) {
  outline: 2px solid #1d4ed8;
  outline-offset: 2px;
}
```

**解析**

- `.order-card :is(h2, h3, h4)` 展開後等同三條規則：`.order-card h2`、`.order-card h3`、`.order-card h4`。開場那份頁面裡，前兩張卡片標題是 `h2`、第三張是 `h3`，三個都吃得到。
- `.btn:is(:hover, :focus-visible)`：滑鼠移上去與鍵盤 Tab 到都套同一組外觀。不用 `:is()` 要寫兩次完整選擇器，改名時還要同步改兩處。
- `:is()` 可以出現在選擇器的任何位置：前綴、後綴、中間都行，甚至一層套一層（`:is(.order-card, .order-panel) :is(h2, h3)`）。
- 清單用逗號分隔，每一項本身是一個完整的複合或複雜選擇器（`.btn:hover`、`.field input`），不只限於單一 class。

## 寬容清單：與一般逗號清單的差別

`:is()` 與 `:where()` 另一個比「少打幾個字」更實際的差別，是出錯時的行為。一般的選擇器逗號清單只要有一項解析失敗，整條規則就被瀏覽器丟掉；`:is()`／`:where()` 則只丟掉有問題的那一項。對照三種寫法：

```css forgiving.css
/* 錯：逗號清單，只要有一項瀏覽器不認得，整條規則連同其他項一起被丟掉 */
.badge,
.badge:made-up-state {
  color: crimson;
}

/* 勉強：拆成兩條規則，各自獨立，但又回到重複 */
.badge {
  color: crimson;
}
.badge:made-up-state {
  color: crimson;
}

/* 正確：:is() 寬容，不認得的那一項被略過，.badge 仍然生效 */
.badge:is(.badge, :made-up-state) {
  color: crimson;
}
```

**解析**

- `:made-up-state` 是一個不存在的偽類，代表「未來才有、舊瀏覽器不認得」的語法。第一種寫法裡，整條規則作廢，連 `.badge` 本身都沒有被上色。
- 第三種寫法裡，`.badge` 照常變紅，只有 `:made-up-state` 那一項被忽略。把它換成新瀏覽器才認得的真實偽類，舊瀏覽器就保有基本外觀，新瀏覽器再多一項匹配。
- 這個行為也讓 `:is()`、`:where()` 成為「寫新語法時的保險殼」：`:is(.card:has(.badge))` 在不支援 `:has()` 的瀏覽器上只是被略過，整份樣式表不會因為一條規則而壞掉。反過來，`:has()` 本身不是寬容的，這在後面一章還會用到。
- 寬容的是「清單裡的每一項」，不是整條選擇器：`.badge:is(.ok):made-up-state` 這種把無效部分放在 `:is()` 外面的寫法，整條仍然無效。

## 權重：:is() 取最高、:where() 歸零

先把規則寫下來。權重用 (id, class, type) 三欄比較，從左到右逐欄比大小：

- 普通選擇器：id 算一欄、class／屬性選擇器／偽類算一欄、元素與偽元素算一欄。
- `:is()`、`:not()`、`:has()`：權重等於「清單參數裡權重最高的那一個」，跟實際匹配到哪一項無關。
- `:where()`：權重永遠是 (0,0,0)，不管裡面寫了什麼。
- Nesting 的 `&`：同 `:is()`，取父選擇器清單中最高者（下一節詳述）。

「跟實際匹配到哪一項無關」是最容易誤解的一句。下面的探針頁把四個函式各放一個案例；每組都是「A：以普通寫法寫的、權重剛好比 B 高」，用來判斷 B 的權重究竟是多少。

```html specificity-probe.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <title>權重探針</title>
    <style>
      .order-card {
        border: 4px solid gray;
      }

      /* 案例 where：A 先寫、(0,2,0)；B 後寫、:where() 讓它只剩 (0,1,0) */
      .order-card .badge {
        background: gold;
      }
      :where(.order-card) .badge {
        background: tomato;
      }

      /* 案例 is：清單裡有 #legacy-panel，頁面上根本沒有這個元素 */
      .order-card .badge--hot {
        color: crimson;
      }
      :is(.order-card, #legacy-panel) .badge {
        color: seagreen;
      }

      /* 案例 not：:not() 的參數一樣取最高 */
      .order-card .badge--info {
        outline: 3px solid crimson;
      }
      .badge:not(.badge--muted, #nope) {
        outline: 3px solid seagreen;
      }

      /* 案例 has：卡片本身被選中，權重卻帶上參數裡的 #nope */
      .order-card.is-featured {
        border-color: crimson;
      }
      .order-card:has(.badge, #nope) {
        border-color: seagreen;
      }
    </style>
  </head>
  <body>
    <article class="order-card is-featured">
      <span class="badge badge--hot badge--info">已付款</span>
    </article>
  </body>
</html>
```

**解析：誰贏、為什麼**

- 案例 where：徽章是金色，不是番茄紅。B 雖然寫在後面，但 `:where(.order-card) .badge` 只剩 (0,1,0)，輸給 A 的 (0,2,0)。如果沒有 `:where()`，兩條都是 (0,2,0)，後寫的 B 會贏，徽章會是番茄紅。
- 案例 is：文字是海綠色（`seagreen`），不是 `crimson`。清單裡的 `#legacy-panel` 在頁面上不存在，但 `:is()` 的權重取清單裡最高的 `#legacy-panel`，所以整條是 (1,1,0)，贏過 A 的 (0,2,0)。
- 案例 not：徽章的外框是海綠色。`.badge:not(.badge--muted, #nope)` 的權重是 (1,1,0)，同樣因為 `#nope`。
- 案例 has：卡片邊框是海綠色。`.order-card:has(.badge, #nope)` 是 (1,1,0)。
- 在 DevTools 的 Styles 面板，被劃掉的是輸掉的宣告；新版 Chrome 把游標停在選擇器上會顯示權重提示，可以對照上面的算法（提示的有無與格式以你的版本為準）。

{% note warning %}
**清單裡塞 id，整條選擇器的權重就被 id 綁架**
`:is(.order-card, #legacy-panel)` 為了相容舊頁面而保留一個 id，結果所有用到這個清單的規則都帶著 (1,0,0) 起跳，之後要蓋過它只能寫更重的選擇器。清單裡盡量只放 class 與元素；真的需要 id 時，改用不計權重的 `:where()` 包住它。
{% endnote %}

## :where()：讓元件預設樣式容易被覆寫

`:where()` 的語法與 `:is()` 完全相同，差別只有一個：它不貢獻任何權重。設計系統的預設樣式是「建議值」，使用者想蓋掉它時，應該只需要寫一個 class，不必先研究元件內部有幾層選擇器。痛點二就是這樣出現的，現在拿它來試。

```css ui-kit.css
/* ui-kit.css（節錄）—— 把「卡片裡的按鈕」這層關係交給 :where() */
.btn {
  padding: 0.5rem 1rem;
  border: 0;
  border-radius: 6px;
  font: inherit;
  cursor: pointer;
  background: #e2e8f0;
  color: #0f172a;
}

/* 原本是 .order-card .order-card__actions .btn，權重 (0,3,0) */
:where(.order-card__actions) .btn {
  padding: 0.5rem 1rem;
  margin-inline-end: 0.5rem;
}
```

```css page.css
/* page.css —— 緊湊版清單，只需要一個 class */
.order-list--compact .btn {
  padding: 0.25rem 0.5rem;
}
```

把 `order-center.html` 的 `<section>` 加上 `order-list--compact` 之後，卡片裡的按鈕 `padding` 是 `0.25rem 0.5rem`。對照舊寫法，「錯／勉強／正確」並排如下：

- 錯：元件寫成 `.order-card .order-card__actions .btn`（(0,3,0)），頁面寫 `.order-list--compact .btn`（(0,2,0)），輸了，畫面毫無變化。
- 勉強：頁面端抄出 `.order-list--compact .order-card .order-card__actions .btn`（(0,4,0)）才贏，或者上 `!important`。
- 正確：元件把「卡片裡的按鈕」這層關係用 `:where(.order-card__actions) .btn` 表達，整條只剩 (0,1,0)；頁面端寫任何一個 class 的選擇器都能蓋過，甚至一個 `.btn--compact`（同樣 (0,1,0)）只要寫在後面就贏。

**解析**

- 元件裡該有的上下文限制還在：`.btn` 只有在 `.order-card__actions` 底下才會多這個 margin，不會擴散到頁面其他地方的按鈕。只是這個限制不再「花權重」。
- 權重歸零的代價是：元件自己的規則之間若要分高下，也只剩檔案順序。在元件內部，同一個屬性只有一條規則時沒有影響；有變體（`.btn--primary` 與 `.btn`）要決勝時，應該讓變體的規則寫在基礎規則之後。
- `:where()` 解決的是「頁面該贏元件」這個方向。反方向，也就是頁面舊樣式蓋掉元件（痛點一），`:where()` 幫不上：元件的 (0,1,0) 再怎麼歸零也不會比舊頁面的 (0,2,1) 更高，那是 `@layer` 的工作，見後面一章。

## 易混點與邊界

- `:is()` 與 `:where()` 的清單是寬容清單（forgiving selector list）：清單裡某一項不合法或瀏覽器不認得，只會讓那一項被忽略，其他項照常運作。一般的逗號清單則是「一項不合法，整條規則作廢」。
- 偽元素（`::before`、`::after`）不能放進 `:is()`／`:where()`：寫在清單裡的那一項會被當成無效而忽略，不會匹配到偽元素本身，其餘項目照常運作。要同時選兩個偽元素，用一般的逗號清單：`.badge::before, .badge::after`。
- `:is()` 不改變匹配順序，也不是「條件或」的多層邏輯：`.a :is(.b, .c)` 與 `.a .b, .a .c` 等價，僅此而已。
- 權重是在解析選擇器時就算好的，不會因為頁面上實際匹配到清單的哪一項而變動：同一條規則對任何元素都是同一個權重。這就是前面案例 is 裡「不存在的 `#legacy-panel` 也算數」的原因。
- `:where()` 的權重為 0，並不是「優先序最低」：同樣是 (0,0,0) 的規則（例如單獨的 `*`）互相比較時，仍然看檔案順序。
- `:is()` 與 `:where()` 都可以和 `:has()`、`:not()` 互相巢狀；唯一例外是 `:has()` 裡不能再出現 `:has()`，這點在下一章。

## Nesting：原生巢狀與 &

CSS Nesting 讓一條規則的裡面可以直接寫另一條規則，內層的選擇器自動以外層為前提。痛點四裡「外層 class 重複」的問題，就由它解決。以下把設計系統的 `ui-kit.css` 用原生 Nesting 改寫，行為與前面的寫法一致：

```css ui-kit.css
/* ui-kit.css —— 用原生 Nesting 改寫 */
.btn {
  padding: 0.5rem 1rem;
  border: 0;
  border-radius: 6px;
  font: inherit;
  cursor: pointer;
  background: #e2e8f0;
  color: #0f172a;

  &:is(:hover, :focus-visible) {
    outline: 2px solid #1d4ed8;
    outline-offset: 2px;
  }
  &.btn--primary {
    background: #2563eb;
    color: #fff;
  }
  &.btn--danger {
    background: #dc2626;
    color: #fff;
  }
}

.order-card {
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  padding: 1rem;
  margin-block: 1rem;
  background: #fff;

  :is(h2, h3, h4) {
    margin: 0;
    font-size: 1.125rem;
    line-height: 1.3;
  }
  .order-card__actions .btn {
    margin-inline-end: 0.5rem;
  }
  &[data-status="cancelled"] {
    opacity: 0.7;
  }
  .order-list--compact & {
    padding: 0.5rem 0.75rem;
  }
  @media (width < 40rem) {
    padding: 0.75rem;
  }
}
```

**解析：每一種寫法展開成什麼**

- `:is(h2, h3, h4) { … }`：沒有 `&` 也沒有組合符號，視為後代選擇器，等於 `.order-card :is(h2, h3, h4)`。
- `.order-card__actions .btn { … }`：同樣是後代，展開為 `.order-card .order-card__actions .btn`。
- `&:is(:hover, :focus-visible)`、`&.btn--primary`、`&[data-status="cancelled"]`：`&` 代表外層選擇器本身，接在後面不加空白，表示「同一個元素同時符合」。`&.btn--primary` 就是 `.btn.btn--primary`，不是後代。
- `.order-list--compact & { … }`：`&` 放在後面，表示「在 `.order-list--compact` 底下的 `.order-card`」，展開為 `.order-list--compact .order-card`，這是「依上下文改變元件」的標準寫法，不必回到外面另開一條規則。
- `@media (width < 40rem) { padding: … }`：`@media`、`@supports`、`@container` 這類條件式 at 規則可以直接寫在規則裡面，裡面的宣告會套用在外層選擇器上；不需要再把 `.order-card` 抄一遍。
- 展開結果與前面扁平寫法的行為一致；在 DevTools 的 Styles 面板看到的是展開後的完整選擇器（例如 `.order-card .order-card__actions .btn`），不是巢狀的原樣。

**& 的權重**

`&` 的行為與 `:is()` 相同：取外層選擇器清單裡權重最高者。MDN 的例子是外層寫成 `#a, b`，內層 `& i` 的權重就是 (1,0,1)，即使頁面上匹配到的是 `b`。

```css nesting-specificity.css
#shell,
.z {
  & i {
    color: blue; /* & 取 #shell 的 (1,0,0)，整條是 (1,0,1) */
  }
}
.foo i {
  color: red; /* (0,1,1) —— 輸 */
}
```

對 `<b class="foo" id="shell"><i>…</i></b>`，文字是藍色。這一點與 Sass 的巢狀不同：Sass 在編譯時就把巢狀展開成多條獨立規則，每條規則的權重由它自己決定；原生 Nesting 保留「外層是一個清單」的語意，用 `:is()` 的規則取最高者。

**做不到的事與邊界**

- 不能用 `&` 拼接字串。Sass／BEM 風格的 `&__title`、`&--active` 在原生 Nesting 是無效選擇器：

```css nesting-invalid.css
.order-card {
  &__title {
    color: crimson; /* 無效：整條被丟掉，標題顏色完全不變 */
  }
}
```

  `&` 代表「外層選擇器所選到的元素」，不是一段文字，沒有辦法在後面接字元。要寫 BEM 的子元素，就直接寫完整的類別名稱：在 `.order-card` 裡當後代規則寫 `.order-card__title { … }`（展開為 `.order-card .order-card__title`），或乾脆寫在巢狀之外。

- 無效的巢狀規則只會讓那一條作廢，不影響外層與其他內層規則；父選擇器本身無效時，整個區塊連同裡面的規則都不會生效。
- 以元素名稱開頭的內層規則（例如在 `.order-card` 裡寫 `h2 { … }`）在 Chrome 112 到 119 無法解析，需要 `& h2` 或 `:is(h2)`；Chrome 120、Firefox 117、Safari 17.2 起可直接寫。如果要支援更舊的環境，一律在內層寫 `&` 或用非元素名稱開頭的形式。
- 內層宣告（`color: …`）與內層規則可以交錯寫：宣告寫在巢狀規則之後也是合法的，瀏覽器以 `CSSNestedDeclarations`（Chrome 130、Firefox 132、Safari 18.2 起支援）處理順序。更舊的版本可能把後寫的宣告解析到錯誤的位置，穩妥的做法是宣告都寫在巢狀規則之前。

## 巢狀、:where() 與權重的互動

巢狀很容易重新製造痛點二。這份設計系統的卡片規則如果寫成：

```css deep-nesting.css
.order-card {
  .order-card__actions {
    .btn {
      padding: 0.5rem 1rem; /* 展開為 .order-card .order-card__actions .btn，(0,3,0) */
    }
  }
}
```

看起來整齊，權重卻是 (0,3,0)：每多一層，外層的 class 就多一份累加。而前一節的 `:where()` 搬進巢狀裡也有一個地方會失效：`&` 本身帶權重。

```css nest-where.css
.order-card {
  /* 展開為 .order-card :where(.order-card__actions) .btn，(0,2,0)：.order-card 的權重還在 */
  :where(.order-card__actions) .btn {
    margin-inline-end: 0.5rem;
  }

  /* 想讓 .order-card 本身也歸零：用 :where(&)，整條只剩 .btn 的 (0,1,0) */
  :where(&) .btn {
    margin-inline-end: 0.5rem;
  }
}
```

**解析**

- 第一種寫法裡 `:where()` 只讓 `.order-card__actions` 歸零；外層的 `.order-card` 透過隱含的 `&` 仍然貢獻 (0,1,0)，整條規則是 (0,2,0)。
- `:where(&) .btn`：`&` 被包進 `:where()` 之後歸零，整條規則只剩 `.btn` 的 (0,1,0)，與前面「元件預設樣式容易被覆寫」的目標一致。
- 因此設計系統裡要刻意壓低權重的規則，要不就寫在巢狀之外（單獨的 `:where(.order-card__actions) .btn`），要不就用 `:where(&)`。
- 巢狀的深度跟權重一起長：兩層以內、有必要才加 `&`，是比較安全的習慣。

## 從 Sass 搬到原生 Nesting 會踩到的差異

如果手上有 Sass／SCSS 的巢狀寫法，直接搬進 `.css` 檔會遇到下面幾個差別。每一項都是原生 Nesting 的規格行為，不是瀏覽器沒做完：

- 名稱拼接：Sass 的 `&__title`、`&--active`、`&-suffix` 在原生是無效的（前面已看過）。搬移時要把拼接的名稱寫完整，或改成後代／複合選擇器。
- 權重不同：Sass 展開成獨立的規則，外層清單裡的每一項各自成為一條規則，權重各自計算；原生把外層當成 `:is()`，取最高者（前面 `#shell, .z` 的例子）。從 Sass 搬過來的程式，若外層用了逗號清單，要重新檢查權重。
- 變數與計算：Sass 的 `$變數`、`@mixin`、`@if`、`@each` 沒有對應的 CSS 語法；原生有 CSS 自訂屬性（`--color-primary`）與 `calc()`，但沒有迴圈與條件式編譯。
- 巢狀的 at 規則：原生支援 `@media`、`@supports`、`@container` 巢狀在規則裡；Sass 會把 `@media` 提到最外層，行為上等價，輸出結構不同。
- 選擇器必須完整合法：Sass 在編譯時已經把巢狀全部展開，原生的瀏覽器則在執行期解析；裡面任何一條規則的選擇器無效，只有那一條被丟掉，外層與其他規則不受影響。

遷移時最穩妥的順序是：先把只有後代與 `&:hover` 這類簡單巢狀的檔案改為原生寫法，再處理名稱拼接與外層清單，最後才決定要不要把 Sass 整個拿掉。

## 取捨：:is()、逗號清單、Nesting 與 Sass

- 只是列舉幾個後綴或前綴：`:is()`，檔案小、不增加建置步驟。
- 需要壓低權重（元件預設值、reset）：`:where()`。
- 需要「在某個上下文裡改外層元件」：`.context &` 的 Nesting 寫法，不要為了改一個值另開一份規則。
- 整份樣式已經是 Sass／PostCSS 流程、內有大量變數與 mixin：保留原本的工具，不必為了 Nesting 拆掉；原生 Nesting 取代的是「巢狀這個語法」，不是 Sass 的變數、函式與 mixin。
- 不要期待：Nesting 不是為了讓權重變小——恰好相反，它讓你容易寫出權重更高的選擇器。也不要期待 `&` 能像 Sass 一樣拼接名字。

# :has()：用子孫與後續兄弟選取父層

這一章解決痛點三：不靠 JavaScript，讓卡片依自己內部的狀態改變外觀。`:has()` 的名字常被說成「父層選擇器」，但更準確的描述是「關係選擇器」——它先找到一個定位元素，再看這個元素底下（或後面）有沒有符合條件的東西。

## 相對選擇器：定位元素與條件

`:has()` 的參數是相對選擇器清單（relative selector list）：每一項可以用組合符號開頭，表示條件相對於定位元素的關係。

- `.order-card:has(input:checked)`：定位元素是 `.order-card`，條件是「裡面某處（任何深度）有一個被勾選的 input」。省略組合符號時等同後代。
- `.order-card:has(> footer)`：條件是「直屬子元素裡有 `footer`」。
- `.order-card__option:has(+ .field)`：條件是「緊接在後面的兄弟是 `.field`」；`~` 則是「後面任何位置的兄弟」。這就是長久以來要不到的「選前一個兄弟」。
- `:has()` 本身不產生新的 DOM 位置：被設樣式的永遠是定位元素，不是條件裡的元素。

## Demo：卡片依內容改變外觀

用開場的 `order-center.html` 與 `ui-kit.css`（扁平寫法的版本也行），把 `page.css` 換成下面這份，不需要任何 JavaScript：

```css page.css
/* page.css —— 用 :has() 讓卡片依內容改變外觀 */

/* 勾選「加購禮物包裝」→ 整張卡片換底色與框線 */
.order-card:has(input[name="gift"]:checked) {
  border-color: #f59e0b;
  background: #fffbeb;
}

/* 必填欄位尚未填好 → 卡片左側出現警示條 */
.order-card:has(.field input:invalid) {
  border-inline-start: 6px solid #dc2626;
}

/* 沒有任何表單欄位的卡片（例如已取消）→ 淡化 */
.order-card:not(:has(input)) {
  opacity: 0.7;
}

/* 已付款的卡片，標題改綠色 */
.order-card__header:has(.badge--success) .order-card__title {
  color: #166534;
}

/* 清單有第 3 張以上的卡片才切成多欄 */
.order-list:has(> .order-card:nth-child(3)) {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}
```

**解析：畫面與 DevTools 觀察點**

- 第一張卡片（收件人欄位是空的）左側有一條紅色警示條；第二張（已填「王小明」）沒有，但因為「加購禮物包裝」預設勾選，整張卡片是淡琥珀色。第三張沒有任何 input，被淡化成 70% 不透明度。
- 勾選第一張的「加購禮物包裝」，卡片立刻換成琥珀色；取消勾選，立刻恢復。在收件人欄位輸入文字，紅色警示條在欄位變成有效時消失——不需要任何事件監聽。
- 打開 Elements 面板選取卡片：勾選時卡片上沒有任何 class 或 attribute 變動。變的只有 Styles 面板裡「哪些規則匹配這個元素」：`.order-card:has(input[name="gift"]:checked)` 會在勾選時出現，取消時消失。這是與 JavaScript 加 class 的做法最大的差別：狀態只存在 DOM 本身（核取方塊的 `checked`），樣式直接由它推導。
- 清單有三張卡片，`.order-list:has(> .order-card:nth-child(3))` 成立，清單切成網格；刪掉第三張只剩兩張，網格規則就不匹配。這是數量查詢：用 `:nth-child` 當條件，讓容器依子元素個數改變排版。
- 標題在已付款的卡片變成綠色：`.badge--success` 在 header 裡，所以定位元素是 `.order-card__header`，再往下選標題。這展示了 `:has()` 之後還可以接後代選擇器。

## 錯／勉強／正確

要「依勾選狀態替卡片換色」，三種寫法並排：

```css has-compare.css
/* 錯：選到的是 input，不是卡片——CSS 無法由內往外 */
.order-card input[name="gift"]:checked {
  background: #fffbeb; /* 只會替核取方塊本身上色 */
}

/* 勉強：JavaScript 替卡片加 class（痛點三那份腳本）再用 class 決定樣式 */
.order-card.is-gift {
  border-color: #f59e0b;
  background: #fffbeb;
}

/* 正確：狀態來自 DOM，樣式直接推導 */
.order-card:has(input[name="gift"]:checked) {
  border-color: #f59e0b;
  background: #fffbeb;
}
```

- 錯：後代選擇器永遠由外往內，選到的是最右邊那個複合選擇器所指的元素。`.order-card input:checked` 選的是 input。
- 勉強：能跑，但狀態被複製成 class，每個會改變狀態的路徑都要記得同步；第三方元件或表單重設（`form.reset()`）改了 `checked` 卻不觸發 `change` 時，class 就跟實際狀態脫節。
- 正確：沒有第二份狀態。`form.reset()`、瀏覽器自動填入、程式碼直接設 `checked`，樣式都跟著 DOM 走。

另一個常被拿來比較的 `:focus-within` 是更窄的特例：它只回答「裡面有元素取得焦點嗎」，不能問「有沒有被勾選」「有沒有驗證失敗」「有沒有某個 class」。`:has()` 把這類問題一般化了。

## 前一個兄弟與其他關係

```css has-sibling.css
/* 緊接在前的兄弟：後面的欄位驗證失敗時，上方的選項標籤變色 */
.order-card__option:has(+ .field input:invalid) {
  color: #b45309;
}

/* 標題後面緊接著徽章的 header，加一條底線 */
.order-card__header:has(> .order-card__title + .badge) {
  border-bottom: 1px solid #e2e8f0;
  padding-block-end: 0.5rem;
}
```

- `:has(+ …)`、`:has(~ …)` 用來處理「前面的兄弟依後面的內容改變」。以前要用 JavaScript 或調整 DOM 順序才能做到。
- 條件可以是複雜選擇器：`:has(+ .field input:invalid)` 的意思是「緊接的下一個兄弟是 `.field`，且它裡面有 `input:invalid`」。

## 其他常見用法

```css has-more.css
/* 欄位被停用 → 同一個 .field 裡的標籤淡化 */
.field:has(input:disabled) label {
  opacity: 0.5;
}

/* 滑鼠移到「申請退貨」→ 整張卡片外框變紅，先提醒這是破壞性操作 */
.order-card:has(.btn--danger:hover) {
  outline: 2px solid #dc2626;
}

/* 卡片裡有任何元素取得鍵盤焦點 → 卡片浮起；比 :focus-within 多了「只在某種元素」的條件 */
.order-card:has(.btn:focus-visible) {
  box-shadow: 0 4px 12px rgb(15 23 42 / 0.2);
}
```

- 「滑鼠移到子元素，父層變色」以前完全做不到，因為 `:hover` 只作用在被指到的元素本身；`:has(:hover)` 讓祖先也跟著反應。
- 這幾條都沒有新增 class、沒有事件監聽；在 Elements 面板展開卡片，滑鼠移到「申請退貨」時看得到卡片出現外框，但 DOM 結構與屬性完全沒變。
- 條件盡量寫具體：`.order-card:has(.btn--danger:hover)` 只在那一種按鈕被指到時成立；寫成 `.order-card:has(:hover)` 則卡片裡任何東西被指到都成立，使用者通常會覺得「為什麼整張卡片一直在閃」。

## 限制：什麼不能放進 :has()

`:has()` 的限制有三個，都是規格明文規定，不是瀏覽器的缺陷：

- 不能巢狀 `:has()`：`:has(:has(a))` 無效，包在 `:is()` 裡（`:has(:is(:has(a)))`）也無效。
- 不能放偽元素：`:has(::before)` 無效，偽元素也不能當 `:has()` 的定位元素。MDN 說明的理由是許多偽元素是否存在取決於祖先的樣式，讓它們參與匹配會產生循環判定。
- `:has()` 不是寬容清單：清單中任何一項不合法，整條規則作廢。需要做容錯時，把它包在 `:is()` 或 `:where()` 裡，讓不支援的瀏覽器忽略該項，不要讓整條規則丟掉。

```css has-fallback.css
/* 不支援 :has() 的瀏覽器：整條丟掉，沒有後果 */
.order-card:has(input[name="gift"]:checked) {
  background: #fffbeb;
}

/* 需要區分有／無支援時，用 @supports selector() */
@supports selector(:has(a)) {
  .order-card:has(.field input:invalid) {
    border-inline-start: 6px solid #dc2626;
  }
}
```

權重上，`:has()` 取參數中最高者，同 `:is()`；`.order-card:has(.badge, #nope)` 是 (1,1,0)（見前面的探針）。

## 效能與設計習慣

瀏覽器在 DOM 變動時要重新判斷哪些元素的 `:has()` 條件改變了；定位元素的範圍越大、條件越寬鬆，要檢查的越多。MDN 給的建議是：

- 不要用 `body`、`:root`、`*` 當定位元素：任何一個子孫變動都可能要重新檢查整個頁面。`.order-card:has(…)` 比 `body:has(…)` 範圍小得多。
- 條件盡量用 `>` 或 `+` 限縮：`.order-list:has(> .order-card)` 只看直屬子元素；`.order-list:has(.order-card)` 要走過整棵子樹。
- 避免會讓瀏覽器往上走訪祖先的寫法，例如在 `:has()` 裡放 `.foo > *`：改成 `.ancestor:has(.foo > .specific-child)`，指明元素。
- 瀏覽器會持續最佳化這些情形，所以上面是「保守習慣」，不是「用了就會卡」的警告；在動態頻繁的元件（大型清單、拖曳、輸入即變）裡，用 DevTools 的 Performance 面板的 Recalculate Style 時間來判斷。

## 取捨與不要期待

- 狀態已經存在 DOM（`:checked`、`:invalid`、`:disabled`、`[aria-expanded="true"]`、元素是否存在）：用 `:has()`。
- 狀態只存在 JavaScript 變數、沒有對應到 DOM 屬性（例如「這筆訂單在伺服器端被標成 VIP」）：還是由程式碼輸出 `data-*` 屬性或 class，再用普通選擇器；`:has()` 看不到記憶體裡的資料。
- 要在樣式裡寫「邏輯」（如果 A 且 B 或 C）：`:has()` 能組合條件，但太複雜時可讀性下降，那時應回頭考慮是否由元件輸出一個語意屬性（`data-state="needs-attention"`）。
- 不要期待：`:has()` 只能依選擇器能表達的條件判斷，不能依「計算後的樣式值」（例如「裡面有元素的寬度超過 300px」）；一般選擇器也不會穿過 Shadow DOM 的邊界去看影子樹裡的元素。

# @layer：層優先序先於權重

這一章解決痛點一：頁面舊樣式蓋掉設計系統。`@layer`（cascade layer，層疊層）讓你把樣式表分成有順序的幾個層，決勝時先比層的順序，再比權重。這樣「來源」就可以直接用層來表達，不必拉高選擇器權重。

## 觀念：決勝順序多了一關

瀏覽器決定一條宣告能不能生效，是依序過關：先比宣告的「重要性」與來源（`!important` 與否、作者／使用者／瀏覽器預設），然後比元素附帶樣式（行內 `style`），接著比**層的順序**，再比權重，再（在 `@scope` 裡）比 proximity，最後比檔案順序。層放在權重前面，所以：

- 較晚宣告的層，贏過較早宣告的層——不管兩邊選擇器的權重是多少。
- 在同一層裡，權重照舊運作。
- 沒有放進任何層的樣式（未分層）被視為最後一層，普通宣告時贏過所有層。

## Demo：不改舊檔案，把舊頁面樣式降級

痛點一的解法是：宣告層的優先序，然後把舊的 `page.css` 整份放進最低的層，設計系統放進較高的層。舊檔案一行都不用改。

```css layers.css
/* layers.css —— 唯一的入口：先宣告優先序（低 → 高），再把各份樣式表放進對應的 layer */
@layer legacy, ui-kit, page;

@import url("page.css") layer(legacy); /* 舊的頁面層樣式，一行都不改，降級 */
@import url("ui-kit.css") layer(ui-kit);

/* 這個頁面自己的新樣式：直接寫在 page layer */
@layer page {
  .promo-banner .btn--primary {
    background: #7c3aed;
  }
}
```

`order-center.html` 的兩個 `<link>` 換成一個：

```html order-center.html（節錄）
<link rel="stylesheet" href="layers.css" />
```

**解析**

- 「申請退貨」是紅色（`#dc2626`）、主按鈕是藍色（`#2563eb`）、圓角回來了：`legacy` 層排在 `ui-kit` 之前，舊頁面那條 (0,2,1) 的 `.page-orders .order-list button` 輸給了 (0,1,0) 的 `.btn--primary`——層的順序先決勝，權重根本沒被比。
- 促銷橫幅的「領取優惠」是紫色：`page` 層最高，寫一條簡單的 `.promo-banner .btn--primary` 就贏過設計系統。
- 橫幅裡的標題 `<h2>` 仍然是 `page.css` 的 1.5rem：設計系統沒有針對 `.promo-banner h2` 的規則，`legacy` 層的字級沒有對手，照常生效。層是「優先序」，不是「刪除」。
- 卡片裡的標題反過來是設計系統贏：`ui-kit` 層的 `.order-card .order-card__title` 贏過 `legacy` 層的 `.page-orders h2`，所以卡片標題是 1.125rem。
- DevTools 的 Styles 面板會在規則上方標出它所屬的層名稱，輸掉的宣告會被劃掉；實際顯示樣式請以你的 Chrome 版本為準。

{% note info %}
**@import 的位置**
`@import` 必須寫在所有規則之前，唯一可以排在它前面的是 `@charset` 與 `@layer` 的「宣告語句」（不含區塊）。所以 `@layer legacy, ui-kit, page;` 可以先寫、再接 `@import`，但 `@layer page { … }` 這種有區塊的要放在 `@import` 之後。
{% endnote %}

## 完整優先序

先把普通宣告與 `!important` 兩個方向畫出來。普通宣告：越晚宣告的層越強，未分層最強，行內樣式更在它們之上。

{% mermaid graph LR %}
A["reset<br/>最早宣告"] --> B["legacy"] --> C["ui-kit"] --> D["page<br/>最後宣告"] --> E["未分層樣式"] --> F["行內 style"]

classDef low fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef mid fill:#cfe2ff,stroke:#084298,color:#084298
classDef high fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class A,B low
class C,D mid
class E,F high
{% endmermaid %}

`!important` 的優先序整個反過來：越早宣告的層越強，未分層的 `!important` 反而最弱（只有行內 `style` 裡的 `!important` 在它們之上）；而所有的 `!important` 都贏過所有的普通宣告，包含行內 `style` 的普通宣告。

{% mermaid graph LR %}
A["未分層 !important<br/>最弱"] --> B["page !important"] --> C["ui-kit !important"] --> D["legacy !important"] --> E["reset !important"] --> F["行內 style 的 !important<br/>最強"]

classDef low fill:#f8d7da,stroke:#842029,color:#842029
classDef mid fill:#fff3cd,stroke:#997404,color:#664d03
classDef high fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class A low
class B,C,D mid
class E,F high
{% endmermaid %}

## Demo：優先序探針

下面的頁面把幾種決勝全部放在一起，看到結果就能對上圖。

```html layer-probe.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <title>@layer 優先序探針</title>
    <style>
      /* 第一次出現的順序就是優先序：reset 最低、utilities 最高 */
      @layer reset, components, utilities;

      @layer reset {
        .btn { background: gray; }
        .btn-important { color: gray !important; }
      }
      @layer components {
        #order-center .btn { background: royalblue; } /* (1,1,0)，權重高但 layer 低 */
        .btn-important { color: royalblue !important; }
      }
      @layer utilities {
        .btn { background: seagreen; }                 /* (0,1,0)，layer 最高 */
        .btn-important { color: seagreen !important; }
      }

      /* 沒放進任何 layer：普通宣告贏過所有 layer，!important 則輸給所有 layer */
      .btn--legacy { background: tomato; }
      .btn-important { color: tomato !important; }
    </style>
  </head>
  <body id="order-center">
    <button class="btn" id="a-layered">依 layer 順序</button>
    <button class="btn btn--legacy" id="b-unlayered">未分層</button>
    <button class="btn-important" id="c-important">!important 反轉</button>
    <button class="btn" id="d-inline" style="background: gold">行內樣式</button>
  </body>
</html>
```

**解析：四顆按鈕**

- 「依 layer 順序」是海綠色：`utilities` 層最晚宣告、最強。`components` 層裡那條 `#order-center .btn` 雖然有 id（(1,1,0)），輸給 `utilities` 的 (0,1,0)，因為層比權重先比。
- 「未分層」是番茄紅：未分層的普通宣告贏過 `utilities`，即使選擇器的權重都是 (0,1,0)，也是它贏。
- 「!important 反轉」的文字是灰色：同一個屬性有四條 `!important`，最早宣告的層 `reset` 贏；未分層的 `tomato` 是最弱的，三個層都比它強。
- 「行內樣式」是金色：行內 `style` 的普通宣告贏過所有層與未分層的普通宣告。行內 `style` 裡寫 `!important` 時，連最早那一層的 `!important` 也贏不了它，所以是最後一招。

## 陷阱：未分層的樣式贏過所有 layer

最常見的事故：團隊把自己的樣式都整理進層裡，卻引入了一份沒分層的第三方樣式，結果所有層都被蓋掉。設計系統的訂單中心頁面，現在引進第三方客服小工具，它附帶一份全域的按鈕樣式：

```css vendor-widgets.css
/* vendor-widgets.css —— 第三方客服小工具附帶的全域樣式 */
button {
  background: #f97316;
  color: #fff;
}
```

用普通的 `<link rel="stylesheet" href="vendor-widgets.css" />` 載入，它是未分層的，選擇器只有 (0,0,1)，卻贏過 `ui-kit` 與 `page` 層裡所有 `.btn` 的背景：整頁所有按鈕變成橘色。

```css layers.css
/* 錯：直接 <link> 進來，未分層，贏過所有 layer */

/* 正確：把第三方樣式收進最低的 layer */
@layer vendor, legacy, ui-kit, page;

@import url("vendor-widgets.css") layer(vendor);
@import url("page.css") layer(legacy);
@import url("ui-kit.css") layer(ui-kit);

@layer page {
  .promo-banner .btn--primary {
    background: #7c3aed;
  }
}
```

放進最低的 `vendor` 層之後，第三方樣式只在沒有其他層設定同一屬性時才會生效。

- 對於 reset 與第三方這類「最好別贏」的來源，一律用 `@import … layer(…)` 放到最前面。
- 反過來，需要「這一條一定贏」時才刻意不分層，它會贏過所有層。
- 目前 HTML 的 `<link>` 沒有指定層的標準屬性（相關提案仍在討論中，請以規格現況為準），所以要把外部樣式表放進層，只能靠 CSS 裡的 `@import url() layer()`，或在建置時把它包進 `@layer`。`@import` 會讓樣式表一個接一個載入，正式環境通常由打包工具合併，再用 `@layer vendor { … }` 包起來。

## 巢狀 layer、匿名 layer 與重開

層可以有子層，也可以在不同地方重開同一個層。下面是 `@layer` 的幾種寫法與結果：

```css layer-forms.css
/* 一次宣告順序（沒有區塊） */
@layer reset, base, components, utilities;

/* 重開：往既有的層追加規則，順序不變 */
@layer components {
  .badge { padding: 0.125rem 0.5rem; }
}

/* 巢狀：外層 components 裡有 variants 子層，最後的順序是 components.base < components.variants < components 自己的規則 */
@layer components {
  @layer base, variants;
  @layer base { .btn { background: #e2e8f0; } }
  @layer variants { .btn--primary { background: #2563eb; } }
  .btn--ghost { background: transparent; } /* components 層自己的規則，贏過它的子層 */
}

/* 之後要追加子層，用點號 */
@layer components.variants {
  .btn--danger { background: #dc2626; }
}

/* 匿名 layer：沒有名字，之後無法追加，順序依出現位置而定 */
@layer {
  .page-title { letter-spacing: 0.02em; }
}
```

- 層的順序由「名字第一次出現」決定，之後重開不會改順序。這就是為什麼要在檔案最前面用一行 `@layer a, b, c;` 把順序釘死。
- 巢狀層在父層內部排序：同一個父層下，子層之間按宣告順序；父層自己（沒有子層名稱的規則）比所有子層都強。
- 匿名層可以用，但無法被其他檔案引用；大多數情況，給它名字比較好維護。
- `@import url("ui-kit.css") layer(ui-kit)` 會把整份樣式表放進 `ui-kit` 層；若那份檔案裡也有 `@layer base, components;`，它們會成為 `ui-kit.base`、`ui-kit.components`。不給名字的 `layer` 會建立匿名層。

## 設計系統內部：用子層取代權重競賽

層不只拿來分「來源」，設計系統自己也能用子層表達「基礎 → 元件 → 變體」。元件庫裡常見的毛病是：變體（`.btn--primary`）要贏過基礎（`.btn`），於是有人把它寫成 `.btn.btn--primary` 或 `.order-card .btn--primary` 去拉高權重；而一旦元件之間有交疊（徽章在按鈕裡、按鈕在卡片裡），誰該贏就變成一場選擇器長度的比賽。

```css ui-kit-layers.css
@layer base, components, variants;

@layer base {
  .btn { background: #e2e8f0; color: #0f172a; }
}
@layer components {
  .order-card .btn { border-radius: 6px; }
}
@layer variants {
  .btn--primary { background: #2563eb; color: #fff; }  /* (0,1,0)，但 variants 層最晚宣告 */
}
```

- `.btn--primary` 只有 (0,1,0)，卻贏過 `components` 層裡 (0,2,0) 的 `.order-card .btn`——凡是兩條規則設定同一個屬性，後一層就贏，不必在選擇器上做文章。
- 變體寫成單一 class，頁面端要再覆寫（例如在 `page` 層）只要再寫一個 class，不必比誰的選擇器更長。
- 這也是為什麼最終整合的版本把 `ui-kit.css` 內部拆成 `base`、`components`、`variants` 三層：變體放最後，使用者永遠能預期它會贏過基礎。
- 代價是：層的順序要記住，且新增一個「該介於 components 與 variants 之間」的類別時，要先決定它放哪一層，而不是隨手加一條規則。

## 既有專案的導入順序

不用一次改完。從風險最小、收益最大的地方開始：

- 第一步：新增一份 `layers.css`，只做一件事——宣告層的順序，並用 `@import … layer(…)` 把現有的舊樣式表原封不動收進最低的層。這一步不改任何選擇器，效果是「新寫的樣式不用再跟舊樣式拚權重」。
- 第二步：把第三方的全域樣式（客服小工具、舊版外掛）收進 `vendor` 層，讓它們永遠不贏過自己的元件。
- 第三步：新寫的元件放進設計系統的層，舊頁面慢慢整理；整理完一頁，就把該頁的樣式從 `legacy` 層搬到 `page` 層。
- 檢查點：每一步之後在頁面上用 DevTools 檢查幾顆代表性的元素，確認它們的樣式來自你預期的層。如果有元素突然「看起來變了」，通常是舊樣式原本依賴高權重壓過元件，現在被降級了——這正是要找的問題，不是副作用。

## 易混點與邊界

- 層不是範圍（scope）。`@layer` 只調整優先序，不限制選擇器能選到什麼，也不阻擋繼承；要限制「選到的範圍」是 `@scope`（見 {% post_link css-scope @scope 那一篇 %}）。
- 層內仍然照權重決勝：同一個層裡的兩條規則，還是先比權重、再比檔案順序。`@layer` 不替你解決層內的衝突。
- 順序以第一次出現為準，之後無法重排。想改優先序只能改最前面那一行宣告。
- 行內 `style` 的普通宣告贏過所有層與未分層的普通宣告；任何 `!important` 宣告都贏過行內的普通宣告；行內 `style` 裡的 `!important` 則贏過所有樣式表裡的 `!important`（包含最早那一層的）。
- 層裡的 `!important` 要特別小心：在較早的層裡寫了 `!important`，會贏過後面所有層。設計系統通常不應該在層裡使用 `!important`，除非意圖就是「這一條不許被覆寫」。
- 動畫（`@keyframes`）與 transition 的優先序在層之外另有規則；本篇不展開，遇到衝突請對照規格的 Cascade 章節。

## 取捨

- 有舊樣式、第三方樣式、設計系統、頁面樣式混在一起：用 `@layer` 把它們分來源排序，這是它最大的價值。
- 只是同一個元件裡兩條規則要排先後：不需要 `@layer`，檔案順序或單純權重就夠了。
- 頁面完全自己控制、沒有第三方與舊樣式：層不是必需，`:where()` 壓低元件預設樣式就能解決多數覆寫問題。
- 不要期待：`@layer` 不會讓 `!important` 消失，而是反轉它；也不會讓層內的選擇器權重變成無關。把一切塞進層、然後用 `!important` 當逃生口，會讓優先序更難預測。

# 組合運用與怎麼選

前面四個功能各自單獨看起來都很直觀，放在一起才會看到真實的問題：在 `@layer` 裡寫 Nesting、用 `:where()` 壓權重、用 `:has()` 取代 JavaScript 的 class——各自的規則仍然成立，只是疊在一起時要有一張清楚的分工表。

## 把訂單中心的樣式重新整理一遍

先看最終的檔案配置：一個入口 `layers.css` 決定優先序，設計系統在 `ui-kit.css`，頁面樣式在 `page.css`，舊的頁面樣式在 `legacy-page.css`（內容就是開場那份 `page.css`，一行不改），第三方樣式在 `vendor-widgets.css`。

```css layers.css
/* layers.css —— 優先序（低 → 高）只在這裡決定一次 */
@layer vendor, legacy, ui-kit, page;

@import url("vendor-widgets.css") layer(vendor);
@import url("legacy-page.css") layer(legacy);
@import url("ui-kit.css") layer(ui-kit);
@import url("page.css") layer(page);
```

```css ui-kit.css
/* ui-kit.css —— 被匯入 layer(ui-kit) 後，下面三個 layer 會是 ui-kit.base、ui-kit.components、ui-kit.variants */
@layer base, components, variants;

@layer base {
  .btn {
    padding: 0.5rem 1rem;
    border: 0;
    border-radius: 6px;
    font: inherit;
    cursor: pointer;
    background: #e2e8f0;
    color: #0f172a;

    &:is(:hover, :focus-visible) {
      outline: 2px solid #1d4ed8;
      outline-offset: 2px;
    }
  }
  .badge {
    padding: 0.125rem 0.5rem;
    border-radius: 999px;
    font-size: 0.875rem;
  }

  /* 要壓低權重的關係規則，寫在巢狀之外：整條只有 .btn 的 (0,1,0) */
  :where(.order-card__actions) .btn {
    margin-inline-end: 0.5rem;
  }
}

@layer components {
  .order-card {
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    padding: 1rem;
    margin-block: 1rem;
    background: #fff;

    :is(h2, h3, h4) {
      margin: 0;
      font-size: 1.125rem;
      line-height: 1.3;
    }
    &[data-status="cancelled"] {
      opacity: 0.7;
    }
    &:has(input[name="gift"]:checked) {
      border-color: #f59e0b;
      background: #fffbeb;
    }
    &:has(.field input:invalid) {
      border-inline-start: 6px solid #dc2626;
    }
  }
}

@layer variants {
  .btn--primary {
    background: #2563eb;
    color: #fff;
  }
  .btn--danger {
    background: #dc2626;
    color: #fff;
  }
  .badge--success { background: #dcfce7; color: #166534; }
  .badge--info { background: #dbeafe; color: #1e40af; }
  .badge--muted { background: #e2e8f0; color: #475569; }
}
```

```css page.css
/* page.css —— 訂單中心自己的樣式（在 page layer，贏過 ui-kit） */
.order-list--compact .btn {
  padding: 0.25rem 0.5rem;
}
.promo-banner .btn--primary {
  background: #7c3aed;
}
```

`legacy-page.css` 與 `vendor-widgets.css` 沿用前面的內容。把 `<section class="order-list">` 加上 `order-list--compact`，存檔開頁面：

- 所有按鈕都回到設計系統的外觀：主按鈕藍色、退貨紅色、第三方的橘色與舊頁面的灰色直角都被降級。
- 橫幅的主按鈕是紫色、卡片裡的按鈕是緊湊的（`padding: 0.25rem 0.5rem`）：`page` 層最高，一個 class 就能覆寫，不需要抄出元件內部的結構。
- 第一張卡片左側有警示條、第二張是琥珀色；勾選與輸入時即時更新，沒有任何 JavaScript。
- 第三張（已取消）淡化，由設計系統的 `[data-status="cancelled"]` 提供，頁面不用重寫。

## 每個功能解哪一類問題

- `@layer`：處理「來源之間」的優先序（舊樣式、第三方、設計系統、頁面）。這是跨檔案、跨團隊的決勝順序。
- `:where()`：處理「同一層裡」元件預設樣式與使用者覆寫之間的權重落差，把元件裡的關係規則壓到最低。
- `:is()`：處理選擇器重複，不處理優先序。需要時記得它取最高權重。
- Nesting：處理語法上的重複與上下文寫法；它不解決任何優先序的問題，還需要留意權重隨深度累加。
- `:has()`：處理「父層依子層狀態改變」，用 DOM 本身的狀態取代 JavaScript 加 class。

層與 `:where()` 有重疊：在 `page` 層裡寫的規則本來就贏過 `ui-kit` 層，所以頁面端的緊湊版覆寫，在這份最終配置裡就算元件寫成 `.order-card .order-card__actions .btn`（(0,3,0)）也照樣贏。留下它的理由是設計系統可能被拿去別的專案，在沒有 `@layer` 的環境裡也一樣好覆寫。

## 樣式沒生效時的檢查順序

四個功能放進同一份樣式表之後，「為什麼這條沒生效」要照決勝順序一關一關排除，才不會亂猜。順序就是規格的決勝順序：

{% mermaid graph TB %}
Q1["宣告有沒有被 !important 或行內 style 蓋掉？"] --> Q2["同一個重要性下，兩邊在不同 layer 嗎？<br/>後宣告的層贏；!important 反過來"]
Q2 --> Q3["在同一層（或都未分層）：權重誰高？<br/>:is() :not() :has() 取最高，:where() 為 0，巢狀規則取外層最高"]
Q3 --> Q4["權重相同：誰寫在後面？<br/>（@scope 內先比 proximity）"]
Q4 --> Q5["選擇器本身有沒有解析失敗？<br/>逗號清單、:has() 裡的非法項、&__名稱"]

classDef step fill:#cfe2ff,stroke:#084298,color:#084298
class Q1,Q2,Q3,Q4,Q5 step
{% endmermaid %}

- 最後一關是最容易漏掉的：選擇器若解析失敗，規則整條不存在，DevTools 的 Styles 面板裡根本看不到它，不會出現被劃掉的那種提示。看到「規則怎麼都找不到」，先檢查語法。
- Styles 面板裡，把游標停在被劃掉的宣告上，通常會說明是被哪一條規則蓋掉；有 layer 的專案，面板會標出規則所屬的層，對照層的宣告順序就能判斷是不是 layer 造成的。
- 在 Elements 面板選取元素，切到 Computed 分頁，展開某個屬性，可以看到最後勝出的是哪一條規則，這是由結果倒推的最快方法。

## 怎麼選

- 有多個樣式來源會互相衝突（舊頁面、第三方、設計系統）：先 `@layer`，把來源與優先序明確寫出來。
- 沒有層可用（需要支援 2022 年 3 月之前的瀏覽器）：元件預設樣式用 `:where()` 壓低、第三方樣式靠檔案順序與較低權重，不要硬上 `!important`。
- 想「父層依子層狀態變化」：先檢查那個狀態是否已經在 DOM（核取、驗證、屬性、元素存在）；有就用 `:has()`，沒有就由程式輸出 `data-*`。
- 單純減少重複的選擇器：`:is()`；需要被輕鬆覆寫：`:where()`。
- 已經在用 Sass／PostCSS：先保留，等要簡化工具鏈時再把巢狀改為原生；原生 Nesting 取代的是巢狀語法，不是整個預處理器。
- 不要期待：這四個功能都不會自動消除衝突，只是給你更精準的工具表達「誰該贏」；寫 `@layer` 之前，仍然要先決定誰該贏。
- 不要期待：`:has()` 讓所有 JavaScript 狀態都消失；`:where()` 讓所有選擇器都變得好覆寫（元件之外的規則仍然有自己的權重）；Nesting 讓權重變小。

# 瀏覽器支援

這一章整理五個功能各自從哪個版本開始支援、是不是 Baseline、舊環境怎麼辦。四個主角的 Baseline 與版本，來自 MDN 與 web-features 的資料；請以你專案的目標瀏覽器清單與 caniuse 即時資料為準。

{% caniuse css-matches-pseudo %}

{% caniuse css-has %}

{% caniuse css-nesting %}

{% caniuse css-cascade-layers %}

- `:is()`、`:where()`：Chrome 88、Edge 88、Firefox 82、Safari 14；2021-01 起是 Baseline（Widely available）。更早的版本有 `:matches()`、`:-webkit-any()`、`:-moz-any()` 等前綴寫法，不必再管。
- `:has()`：Chrome 105、Edge 105、Safari 15.4、Firefox 121；2023-12 起是 Baseline（Newly available），到 2026 年已經是 Widely available。Firefox 是最後一個加入的，121 之前沒有。舊環境（Firefox 120 以下）整條規則不匹配，要預設有可用的樣式（不依賴 `:has()` 的基本外觀）。
- 原生 Nesting：Chrome 120、Edge 120、Firefox 117、Safari 17.2；2023-12 起是 Baseline，2026-06 起是 Widely available。更早的版本（Chrome 112、Safari 16.5）支援的是需要 `&` 的早期版本，以元素名稱開頭的巢狀規則不被接受；`CSSNestedDeclarations`（宣告與巢狀規則交錯）是 Chrome 130、Firefox 132、Safari 18.2 之後。
- `@layer`：Chrome 99、Edge 99、Firefox 97、Safari 15.4；2022-03 起是 Baseline，目前是 Widely available。`@import url() layer()` 與 `@layer` 同步。
- 不支援 `@layer` 的瀏覽器會忽略整個 `@layer { … }` 區塊——裡面的規則一條都不生效。要保留舊瀏覽器的基本外觀，要嘛把關鍵規則另外放一份不分層的版本，要嘛交給建置工具處理（有 PostCSS 外掛可以把層展開成較高的權重）；是否值得，取決於你的使用者還有多少人停在 2022 年以前的瀏覽器。

{% blockquote MDN :has() https://developer.mozilla.org/en-US/docs/Web/CSS/:has %}
語法、限制（不能巢狀、不能放偽元素）、權重與效能建議以 MDN 為準。
{% endblockquote %}

{% blockquote MDN @layer https://developer.mozilla.org/en-US/docs/Web/CSS/@layer %}
層的優先序、`!important` 反轉、巢狀層與匿名層的細節見此頁。
{% endblockquote %}

{% blockquote MDN :is() https://developer.mozilla.org/en-US/docs/Web/CSS/:is %}
寬容選擇器清單與權重規則見此頁；`:where()` 的頁面在同一個目錄下。
{% endblockquote %}

{% blockquote MDN CSS Nesting https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Using %}
`&`、巢狀 at 規則與權重的細節見此頁。
{% endblockquote %}

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## 為什麼樣式會在訂單中心打架

- 設計系統（design system）
- 權重／特定性（specificity）
- 層疊（cascade）
- 後代選擇器（descendant selector）
- 預處理器（preprocessor）

## 縮短選擇器：:is()、:where() 與原生 Nesting

- 選擇器清單（selector list）
- 偽類（pseudo-class）
- 寬容選擇器清單（forgiving selector list）
- 偽元素（pseudo-element）
- 巢狀（nesting）
- 巢狀選擇器（nesting selector，`&`）
- 相對選擇器清單（relative selector list）

## :has()：用子孫與後續兄弟選取父層

- 定位元素（anchor element）
- 數量查詢（quantity query）

## @layer：層優先序先於權重

- 層疊層（cascade layer）
- 未分層樣式（unlayered styles）
- 匿名層（anonymous layer）
- 巢狀層（nested layer）
- 來源（origin）
- 作者樣式（author styles）
- 重要性（importance，`!important`）
- 行內樣式（inline style）
- 單一入口樣式表（entry stylesheet，本文指 `layers.css`）

## 瀏覽器支援

- 基線（Baseline）
- 新近可用（Newly available）
- 廣泛可用（Widely available）
- 前綴寫法（vendor prefix）
