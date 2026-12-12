---
title: 'CSS Container Queries：container-type、@container 與 Style Queries'
categories:
  - 前端
  - HTML/CSS
tag:
  - CSS
date: 2027-04-14 12:00:00
---

![](assets/images/banner/css.png)

同一個元件被放進主欄、側欄、彈窗，寬度差了好幾倍，`@media` 只看得到視窗，沒辦法依「元件自己有多寬」換版面。容器查詢（Container Queries）把判斷依據從視窗換成最近的祖先容器。閱讀順序：媒體查詢的痛點 → `container-type` 與 containment 副作用 → `@container` 條件語法 → 容器的名稱與選擇規則 → 跟 `@media` 的分工 → Style Queries 與 scroll-state → 瀏覽器支援 → 名詞。

<!-- more -->

容器查詢單位（`cqw`、`cqi` 等）在 {% post_link css-advanced-units 進階單位筆記 %} 已經講過，本篇只談 `@container` 規則本身，需要用到單位時一句帶過，不重講。`@container` 可以直接寫進原生 Nesting，權重與 `@layer` 的優先序見 {% post_link css-modern-selectors-cascade CSS 現代選擇器與層疊 %}；Tailwind 的 `@container` 變體見 {% post_link tailwind-4-theme-tokens Tailwind CSS 4.3.5 設計 token %}。

{% note info %}
**範例的跑法**
本篇的完整範例是同一個資料夾裡的三個檔：`orders.html`、`layout.css`、`order-card.css`；後面章節會把 `order-card.css` 改寫成容器查詢版本。存成同名檔，用瀏覽器直接開 `orders.html`（不需要伺服器）。文中提到的畫面與數字是 Chrome 158 的結果，各瀏覽器的起始版本見「瀏覽器支援」一章與 MDN；你的瀏覽器版本不同、結果有出入時，請以你看到的為準。
{% endnote %}

# 為什麼 Media Query 管不到元件

元件的版面該由「它拿到多少空間」決定，但 `@media` 的條件只能問視窗（viewport）。這一章用一張真實的訂單卡片放進三個位置，看 `@media` 的判斷依據為什麼會和元件的實際寬度脫鉤，再看「依位置覆寫」這種常見補救為什麼會長成維護負擔。

## OrderDesk：同一張訂單卡片放進三個地方

OrderDesk 是電商後台，訂單卡片 `order-card` 有縮圖、訂單資訊與金額操作三塊。同一個卡片元件會出現在三個地方：左邊主欄的「全部訂單」、右邊側欄的「待處理」，以及點開某筆訂單時跳出的預覽彈窗（`<dialog>`）。三個位置的寬度差很多：主欄接近 900px，彈窗約 380px，側欄只有 288px。

```html orders.html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>OrderDesk 訂單</title>
  <link rel="stylesheet" href="layout.css" />
  <link rel="stylesheet" href="order-card.css" />
</head>
<body>
  <div class="desk">
    <main class="desk__main">
      <h1>全部訂單</h1>
      <div class="order-slot">
        <article class="order-card">
          <div class="order-card__thumb" aria-hidden="true">KB</div>
          <div class="order-card__info">
            <h2 class="order-card__title">訂單 A1001</h2>
            <p class="order-card__items">機械鍵盤 × 1、無線滑鼠 × 2</p>
            <p class="order-card__meta">收件人 王小明・台北市</p>
          </div>
          <div class="order-card__side">
            <span class="order-card__price">NT$ 4,670</span>
            <span class="order-card__status">已付款</span>
            <button type="button" class="order-card__action">查看明細</button>
            <button type="button" class="order-card__action">列印出貨單</button>
          </div>
        </article>
      </div>
    </main>

    <aside class="desk__aside">
      <h2>待處理</h2>
      <div class="order-slot">
        <article class="order-card">
          <div class="order-card__thumb" aria-hidden="true">HD</div>
          <div class="order-card__info">
            <h2 class="order-card__title">訂單 A1002</h2>
            <p class="order-card__items">耳機 × 1、充電線 × 2</p>
            <p class="order-card__meta">收件人 林小美・新竹市</p>
          </div>
          <div class="order-card__side">
            <span class="order-card__price">NT$ 1,290</span>
            <span class="order-card__status">待付款</span>
            <button type="button" class="order-card__action">查看明細</button>
            <button type="button" class="order-card__action">列印出貨單</button>
          </div>
        </article>
      </div>
    </aside>
  </div>

  <dialog class="order-dialog" open>
    <h2>訂單預覽</h2>
    <div class="order-slot">
      <article class="order-card">
        <div class="order-card__thumb" aria-hidden="true">CB</div>
        <div class="order-card__info">
          <h2 class="order-card__title">訂單 A1003</h2>
          <p class="order-card__items">充電線 × 3、滑鼠墊 × 1</p>
          <p class="order-card__meta">收件人 陳大文・高雄市</p>
        </div>
        <div class="order-card__side">
          <span class="order-card__price">NT$ 870</span>
          <span class="order-card__status">已出貨</span>
          <button type="button" class="order-card__action">查看明細</button>
          <button type="button" class="order-card__action">列印出貨單</button>
        </div>
      </article>
    </div>
  </dialog>
</body>
</html>
```

頁面骨架放在 `layout.css`：主欄吃剩下的空間，側欄固定 18rem，彈窗固定 26rem。這份檔案之後不會再動。

```css layout.css
/* 頁面骨架：主欄、側欄、彈窗各自決定自己的寬度 */
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; color: #1f2328; background: #f6f8fa; }
.desk { display: grid; grid-template-columns: 1fr 18rem; gap: 1.5rem; padding: 1.5rem; }
.desk__main, .desk__aside { min-width: 0; }
h1, h2 { margin: 0 0 .75rem; font-size: 1.1rem; }
.order-dialog {
  position: fixed; top: 14rem; left: 3rem; margin: 0;
  width: 26rem; padding: 1rem;
  border: 1px solid #8c959f; border-radius: .5rem;
}
```

卡片的設計是「窄的時候三塊直向堆疊，寬的時候縮圖、資訊、金額三欄並排」。直覺的寫法是用 `@media` 判斷視窗夠不夠寬：

```css order-card.css
/* 窄版預設：三塊直向堆疊 */
.order-card {
  display: grid;
  gap: .75rem;
  padding: 1rem;
  background: #fff;
  border: 1px solid #d0d7de;
  border-radius: .5rem;
}
.order-card__thumb {
  display: grid; place-items: center;
  width: 5rem; height: 5rem;
  background: #ddf4ff; border-radius: .25rem; font-weight: 700;
}
.order-card__title { margin: 0; font-size: 1rem; }
.order-card__items { margin: .25rem 0 0; color: #59636e; }
.order-card__meta { margin: .25rem 0 0; color: #59636e; font-size: .875rem; }
.order-card__side { display: grid; gap: .25rem; justify-items: start; }
.order-card__price { font-weight: 700; white-space: nowrap; }
.order-card__action { white-space: nowrap; }

/* 寬版：縮圖、資訊、金額三欄並排，判斷依據是「視窗」寬度 */
@media (min-width: 900px) {
  .order-card {
    grid-template-columns: 5rem 1fr auto;
    align-items: center;
  }
  .order-card__side { justify-items: end; }
}
```

## 解析：@media 只看得到視窗

在 1280px 寬的視窗開 `orders.html`，三張卡片都超過 900px 的視窗門檻，所以全部切成三欄，結果是：

- 主欄卡片（920px 寬）：資訊欄 699px，內容一行排得下，這是設計時腦中想的畫面。
- 彈窗卡片（382px 寬）：資訊欄只剩 161px，「充電線 × 3、滑鼠墊 × 1」折成兩行，已經開始吃力。
- 側欄卡片（288px 寬）：資訊欄只剩 67px，大約每行三、四個字，標題「訂單 A1002」被折成兩行，資訊區塊高度從主欄的 72px 長到 174px，縮圖和金額區被拉得很怪。

問題不在三欄版面本身，而是 `min-width: 900px` 問的是「視窗有沒有 900px」，視窗是 1280px 就一律回答是。元件所在的位置有多窄，這個條件完全看不到。

反方向也會壞：把視窗縮到 800px，條件變成否，主欄卡片雖然仍有 440px 寬，也一樣被堆疊成直向。視窗寬度和元件寬度是兩件事，它們只在「元件佔滿整個視窗」的簡單頁面上才碰巧同步。

{% mermaid graph TB %}
V["視窗 1280px<br/>@media (min-width: 900px) 成立"]
V --> M[".desk__main 卡片 920px<br/>三欄：剛好"]
V --> D[".order-dialog 卡片 382px<br/>三欄：資訊欄 161px"]
V --> S[".desk__aside 卡片 288px<br/>三欄：資訊欄 67px"]

classDef ok fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef warn fill:#fff3cd,stroke:#997404,color:#664d03
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40

class V base
class M ok
class D warn
class S bad
{% endmermaid %}

打開 DevTools 的 Elements，選側欄裡的 `.order-card`，Styles 面板會看到規則來自 `@media (min-width: 900px)`，Computed 裡的 `grid-template-columns` 是三段。拖動視窗寬度時，會看到三張卡片在同一個門檻同時切換，彼此毫無關係，這就是症狀。

## 勉強的做法：依位置覆寫

在容器查詢出現之前，常見的補救是讓每個「放置位置」各自覆寫卡片，把窄位置的規則寫死：

```css order-card.css
/* 勉強：每個位置各寫一份覆寫 */
.desk__aside .order-card,
.order-dialog .order-card {
  grid-template-columns: 1fr;
  align-items: start;
}
.desk__aside .order-card__side,
.order-dialog .order-card__side {
  justify-items: start;
}
```

這個做法在這份頁面上有效，代價是：

- 元件知道自己放在哪些位置。新增第四個位置（例如首頁的「最近訂單」小工具）就要回來改卡片的樣式表，元件並沒有真的獨立。
- 位置和寬度綁死。側欄哪天改成 24rem 寬，覆寫仍然把它強制成單欄，要改的是卡片規則，不是側欄規則。
- 選擇器權重變高（`.desk__aside .order-card` 比 `.order-card` 多一個類別），後續想再微調元件時會被這層覆寫擋住，要靠更長的選擇器或 `!important` 打回去。

## 容器查詢換了什麼參照

容器查詢要做的事，是讓元件問「我所在的那一格有多寬」，而不是「整個視窗有多寬」。卡片自己不需要知道旁邊是側欄還是彈窗：只要它外面有一個被標記成查詢容器的祖先，卡片的條件就以那個祖先的尺寸為準。下一章先讓這件事發生，再拆開它背後的機制。

# container-type：讓元素成為查詢容器

要讓 `@container` 有東西可問，必須先有一個元素被宣告為查詢容器（query container），宣告的方法是設定 `container-type`。這一章先用最小範例把三個位置各自適配，接著對照三種寫法的優劣，再拆開 `container-type` 的三個值，以及它為了「可以只用容器尺寸判斷」而要付出的 containment 代價。

## 最小示範：把插槽變成容器

開場 HTML 裡每張卡片外面都包著一層 `.order-slot`，這層就是宣告容器的位置。`order-card.css` 的改動集中在兩處：新增容器宣告，並把原本的 `@media` 換成兩段 `@container`（順便多出一個中間版型給彈窗使用）。

```css order-card.css
/* 外層插槽才是查詢容器；卡片是它的後代 */
.order-slot { container: order-slot / inline-size; }

/* 窄版預設：三塊直向堆疊 */
.order-card {
  display: grid;
  gap: .75rem;
  padding: 1rem;
  background: #fff;
  border: 1px solid #d0d7de;
  border-radius: .5rem;
}
.order-card__thumb {
  display: grid; place-items: center;
  width: 5rem; height: 5rem;
  background: #ddf4ff; border-radius: .25rem; font-weight: 700;
}
.order-card__title { margin: 0; font-size: 1rem; }
.order-card__items { margin: .25rem 0 0; color: #59636e; }
.order-card__meta { margin: .25rem 0 0; color: #59636e; font-size: .875rem; }
.order-card__side { display: grid; gap: .25rem; justify-items: start; }
.order-card__price { font-weight: 700; white-space: nowrap; }
.order-card__action { white-space: nowrap; }

/* 插槽寬 22rem 以上：縮圖與資訊並排，金額在下方 */
@container order-slot (width >= 22rem) {
  .order-card {
    grid-template-columns: 5rem 1fr;
  }
  .order-card__side {
    grid-column: 1 / -1;
  }
}

/* 插槽寬 36rem 以上：縮圖、資訊、金額三欄 */
@container order-slot (width >= 36rem) {
  .order-card {
    grid-template-columns: 5rem 1fr auto;
    align-items: center;
  }
  .order-card__side {
    grid-column: auto;
    justify-items: end;
  }
}
```

`orders.html` 與 `layout.css` 一個字都不用改。重新整理後，同樣的視窗寬度，三個位置各有各的版型：

- 主欄的插槽約 920px 寬，超過 36rem（576px），卡片是縮圖、資訊、金額三欄。
- 彈窗的插槽約 382px 寬，超過 22rem（352px）但不到 36rem，卡片是縮圖加資訊兩欄，金額與按鈕掉到下一列。
- 側欄的插槽 288px 寬，不到 22rem，卡片維持直向堆疊。

## 解析：三個位置各用各的寬度

這段 CSS 有三個值得拆開看的地方。

第一是 `container: order-slot / inline-size` 這行簡寫，等於同時設了 `container-name: order-slot` 與 `container-type: inline-size`。斜線前是名稱，斜線後是類型。名稱讓後面的 `@container order-slot (...)` 能指定「我只問叫這個名字的容器」。

第二是 `@container` 的條件 `(width >= 22rem)` 比的是容器的寬度，單位 `rem` 照常相對根元素字級，所以 22rem 在預設字級下就是 352px。這裡比的「寬度」指容器的內容框（content box）寬，也就是扣掉 padding 與 border 之後可放內容的寬度。`.order-slot` 沒有 padding 和 border，所以數值就是它的 CSS 寬度。

第三是被改版面的是 `.order-card` 和它的子孫，也就是容器的後代，不是 `.order-slot` 自己。容器查詢的規則裡，選擇器只能選到容器底下的元素，這個限制後面有一整節專談。

在 Chrome DevTools 觀察：

- Elements 面板裡，`.order-slot` 這個元素旁邊會出現一個「container」徽章。點它會在頁面上畫出容器與其後代的虛線輪廓，方便確認容器的邊界到底在哪裡。
- 選到側欄裡的 `.order-card`，Styles 面板不會出現 `@container` 規則，因為兩個查詢都沒成立；選到主欄的 `.order-card`，會看到兩段 `@container order-slot (...)` 都列在 Styles 面板，規則上方的容器名稱可以 hover 讓容器在頁面上高亮、點一下就跳去選取容器元素。
- 把視窗橫向拖動，卡片只在「它所在的插槽」跨過 22rem、36rem 的瞬間才換版，三個位置不再同步。

## 錯、勉強、正確：容器放在哪裡

新手最容易踩的第一個坑，是把 `container-type` 直接設在要被改版面的元素上。把三種寫法並排看：

```css order-card-wrong.css
/* 錯：容器就是卡片本身，查詢影響的也是卡片本身 */
.order-card { container-type: inline-size; }

@container (width >= 36rem) {
  .order-card {
    grid-template-columns: 5rem 1fr auto;
    align-items: center;
  }
}
```

這段在 Chrome 158 的結果是：主欄卡片寬 920px，明明超過 36rem，Computed 的 `grid-template-columns` 還是單欄的 `886px`，規則完全沒有生效，也不會有任何錯誤訊息。原因是查詢的規則裡，被選中的元素必須是容器的後代；`.order-card` 自己是容器，它的選擇器就不可能被自己的查詢影響。

- 錯：`container-type` 與被改版的元素是同一個。查詢永遠不成立，樣式不生效。
- 勉強：維持 `@media`，每個位置再各自覆寫（上一章的做法）。有效，但元件知道自己放在哪裡，新位置要改元件。
- 正確：在卡片外面多包一層（或用卡片已有的外層元素）當容器，卡片當後代。元件不知道也不在乎外層是側欄還是彈窗。

「外面多包一層」聽起來多出一個元素，實務上多半不用另外加：頁面骨架本來就有欄位容器（`.desk__main`、`.desk__aside`、`dialog` 的內容區）可以直接宣告成容器。這份範例特別用 `.order-slot` 是因為它的寬度恰好等於欄位寬度、不帶 padding，數字好對。要宣告在哪一層，取決於「哪一個祖先的寬度才是元件該參考的尺寸」。

{% note warning %}
**容器放太外層，量到的就不是元件的可用寬度**
如果把容器宣告在 `.desk`（整個頁面骨架）上，量到的是整頁寬度，三個位置又會一起切換。容器要放在「元件的可用空間」那一層，也就是直接決定元件寬度的那個祖先。
{% endnote %}

## 容器宣告要放在哪一層

前面用 `.order-slot` 這個專用包裝層，是為了讓數字好對。實務上有三種放法，各有取捨：

- 放在專用包裝層（`.order-slot`）：容器沒有 padding 與 border，寬度剛好等於元件可用的寬度，行為最好預測；代價是多一個 DOM 元素。元件庫要保證「不論放哪都行」時，最穩的做法就是把這層包裝跟元件一起交付，或在文件裡明講「請放在一個寬度由外部決定的元素裡」。
- 放在既有的欄位元素（`.desk__main`、`.desk__aside`）：不用多一層元素，但容器的 padding 與 border 不算進查詢的寬度（內容框才算），欄位又可能放其他東西，宣告容器就連帶讓欄位吃到 inline-size containment 與獨立格式化脈絡，欄位若是 flex 或 inline-block 的子項目，還要小心塌縮。
- 放在元件自己內部的一層（例如卡片內的 `.order-card__body`）：容器只會量到卡片內部的寬度，適合「元件內部的某一塊要依元件寬度換版型」，不適合「元件本身要依所在位置換版型」。

判斷準則只有一個：容器的內容框寬度，是不是你要的那個「元件可用寬度」。如果量到的是整頁或一整排，就換更內層；如果量到的比元件實際能用的小，就換更外層。

## 三種 container-type

`container-type` 有三個和尺寸相關的值，差別在「容器放棄哪些軸的內容尺寸，換取可被查詢」。

- `normal`：預設值。這個元素不是尺寸查詢容器，不套用任何 containment。它仍然可以是樣式查詢（style query）與只寫名稱的查詢的對象，後面章節會談。
- `inline-size`：行內軸（inline axis）可被查詢。橫排文字的頁面裡，行內軸就是水平方向，所以等於查詢寬度。套用 style containment 與 inline-size containment，並建立獨立格式化脈絡。
- `size`：行內軸與區塊軸（block axis）都可被查詢，也就是寬與高。套用 style containment 與 size containment，並建立獨立格式化脈絡。

絕大多數元件情境都該用 `inline-size`。`size` 要求容器在兩個軸上都不能被內容撐開，高度必須由外部給定，否則會塌成 0。

```html size-container.html
<style>
  .panel-demo { container-type: size; background: #ddf4ff; }
  .panel-demo__fill { height: 50cqh; background: seagreen; }
</style>

<!-- 沒設高度：block 容器寬度吃滿，高度由內容決定，但 size containment 讓內容不再撐高 -->
<div class="panel-demo">
  <p>沒有指定高度的 size 容器</p>
</div>

<!-- 指定高度之後，後代才有東西可以百分比 -->
<div class="panel-demo" style="height: 120px">
  <div class="panel-demo__fill"></div>
</div>
```

在 Chrome 158 開這段，第一個 `.panel-demo` 的高度是 0：容器的寬度吃滿父層（block 元素本來就會），高度卻不再受內容影響，而自己又沒有高度，所以消失。第二個有明確的 120px 高，`50cqh`（容器高的 50%）就算出 60px。換言之，`size` 容器等於向瀏覽器承諾「我的寬高都不看內容」，承諾兌現不了就是 0。

`inline-size` 則只承諾行內軸：寬度不看內容，高度仍然由內容撐開，所以訂單卡片的容器 `.order-slot` 的高度還是跟著卡片長高。這是它在元件場景成為預設選擇的原因。

兩個值的取捨：

- 只依寬度換版面（絕大多數元件）：用 `inline-size`。
- 真的需要依容器高度判斷，例如固定高度的 dashboard 方塊：才用 `size`，並且一定要給容器明確的高度。
- 不確定時先用 `inline-size`，等到需要查高度才升級。

## Containment 的副作用

`container-type: inline-size` 不是單純「貼個標籤」。瀏覽器要能在還沒排好版之前，就用容器的寬度判斷後代該套哪組規則，否則會陷入循環：後代的樣式改變了容器尺寸，容器尺寸又決定後代的樣式。為了避免循環，瀏覽器要求容器接受 containment（包含）：承諾某些屬性不依賴後代內容。這個承諾就是副作用的來源。

規格（CSS Conditional Level 5 的 container-type 一節）對兩個值的描述是：

- `size`：套用 style containment 與 size containment 到主要盒（principal box），並建立獨立格式化脈絡。
- `inline-size`：套用 style containment 與 inline-size containment，並建立獨立格式化脈絡。

不再有 layout containment：較早的 CSS Containment Level 3 快照把 layout containment 也列入，現行草案已移除，瀏覽器端稱這個調整為 weak containment（弱化的 containment），Chrome 129、Firefox 133、Safari 18.4 起落實。下面分三個副作用看。

### 不能被內容撐寬（inline-size containment）

inline-size containment 的意思是：計算行內軸的固有尺寸（intrinsic size）時，把元素當成沒有內容。容器的寬度只能來自外部：block 元素吃滿父層、明確的 `width`、grid 或 flex 的軌道分配。如果元素的寬度原本要靠內容決定，就會塌成 0。

```html collapse-demo.html
<style>
  .toolbar { display: flex; gap: 1rem; }
  .toolbar__cell--plain { }
  .toolbar__cell--query { container-type: inline-size; }
</style>

<div class="toolbar">
  <div class="toolbar__cell--query"><p>寬度靠內容決定的格子</p></div>
  <div class="toolbar__cell--plain"><p>寬度靠內容決定的格子</p></div>
</div>
```

兩個格子內容一樣，但 Chrome 158 量到的寬度是：沒設容器的 160px，設了 `inline-size` 的 0px。`display: flex` 的子項目預設寬度由內容決定，而容器被要求「行內尺寸不看內容」，寬度只剩 0。同樣的塌縮會出現在 `inline-block`、`float`、`position: absolute` 且沒有 `left`／`right` 的盒、`width: fit-content`，以及 `grid-template-columns: auto` 的欄位。

DevTools 的線索：Elements 選到那個塌掉的容器，Computed 面板的 `width` 是 0，旁邊的 container 徽章仍在，頁面上卻看不到內容。解法都是給容器一個「不靠內容」的寬度來源：

- 放在 block 層級的父層裡讓它吃滿。
- 在 flex 子項目上寫 `flex: 1` 或 `flex-basis`。
- 在 grid 軌道上用 `1fr` 或 `minmax(0, 1fr)`，不要 `auto`。
- 明確寫 `width` 或 `max-width`。

還有一個容易忽略的細節：inline-size containment 只阻止「內容撐寬容器」，不阻止內容溢出。如果後代比容器寬，它照樣畫出來、不被裁切，只是容器的寬度不會因此變大。實測一個 100px 寬的容器放 300px 寬的後代，容器的 `scrollWidth` 是 300，內容超出邊界、版面照常，要裁切還是要自己寫 `overflow`。

### 獨立格式化脈絡與計數器（style containment）

容器會建立獨立格式化脈絡（independent formatting context），行為像 `display: flow-root`：容器裡面的 margin 不會和外面的 margin 合併，浮動也不會溢出容器之外。實測一個容器裡的 `h2` 設 `margin-top: 30px`：放進容器時，30px 留在容器內，容器自己的頂端和外面的距離不變；拿掉容器後，這個 margin 會穿過父層、把父層一起推下去。如果你把容器宣告加在一個既有元件的外層，才發現上下間距變了，原因通常就是這個。

style containment 則限制兩件事：CSS 計數器（counter）與引號（quotes）的作用範圍被關在容器內。下面這個編號例子可以看到：

```css counter-demo.css
body { counter-reset: row; }
.order-row { counter-increment: row; }
.order-row::after { content: " #" counter(row); }
.order-group { container-type: inline-size; }
```

當若干 `.order-row` 排在頁面上，其中兩列放進 `.order-group`：群組外的列依序是 1、2、3…，群組內的兩列卻是各自新建一組 1、2，而且群組內的遞增不會洩漏出去，外面的列接續自己的編號。把 `.order-group` 的 `container-type` 拿掉，編號就會連續。

要注意，style containment 不會把自訂屬性（custom property）關進容器，`--tone` 這類變數照樣往下繼承。

### 不再是包含塊，也不建立 stacking context

過去 layout containment 帶有兩個副作用：容器會變成 `position: absolute`／`fixed` 後代的包含塊（containing block），並建立堆疊脈絡（stacking context）。這是在容器查詢剛問世時最常被抱怨的陷阱：把 `container-type` 加到一個包住 `position: fixed` 彈窗的元素上，彈窗就莫名其妙跟著容器移動、被容器裁切。

現行規格已經去掉 layout containment，所以在現代瀏覽器上，`container-type: inline-size` 本身不會讓元素成為 `absolute`／`fixed` 後代的包含塊，也不會建立堆疊脈絡。Chrome 158 實測：

- 一個 `position: absolute` 且沒有 `top`／`left` 偏移的後代，位置是頁面左上角附近（相對於初始包含塊），沒有跟著容器走。
- 一個 `position: fixed` 的後代仍然相對視窗，不受容器影響。
- 一個 `z-index: -1` 的後代，仍然落在容器背景「後面」，也就是沒有被關進容器自己的堆疊脈絡。

MDN 的相容性資料把這個調整記為 `weak_containment`：Chrome／Edge 129、Firefox 133、Safari 18.4 起。如果專案還要支援更舊的瀏覽器，這三個行為在舊版上會不同（舊版會有包含塊與堆疊脈絡的副作用），本篇沒有在舊版實測，請以你的目標瀏覽器為準。若網站需要涵蓋舊版，保守做法是：不要把容器宣告加在包住 `fixed`／`absolute` 子孫的元素上，改加在它的外面或內部的專用包裝層。

{% note info %}
**這些副作用的共同原因**
容器必須「不被後代決定自己的尺寸」才能讓查詢結果穩定。inline-size containment 切斷後代到容器寬度的依賴；style containment 把計數器與引號的作用範圍關起來，避免查詢結果被這些會跨元素傳遞的狀態影響。讀到「某些行為在加了 container-type 之後變了」，先對照這兩條。
{% endnote %}

## 易混點與邊界

- `container-type` 不繼承。它只作用在宣告的那個元素，子孫不會自動變成容器；要讓內層元件也能被查詢，內層要自己宣告。
- 簡寫 `container` 會把沒寫的部分重設為初始值。`.slot { container: order-slot; }` 只寫了名稱，`container-type` 會被重設成 `normal`，容器因此失效，不會有錯誤訊息。Chrome 158 實測：同一個元素先寫 `container-type: inline-size` 再寫 `container: card`，Computed 的 `container-type` 變回 `normal`。要保留類型就寫完整的 `container: card / inline-size`。
- `display: inline` 的元素不能當尺寸容器。行內盒沒有可以套用尺寸 containment 的區塊，Chrome 158 裡即使 `container-type: inline-size` 寫在 `<span>` 上，`@container (width >= 1px)` 也不會成立。需要時加上 `display: inline-block` 或 `block`，同時留意上面的塌縮。
- 容器的「寬度」是內容框寬，padding 與 border 不算進去。容器若有 `padding: 1rem`，查詢看到的寬度比它的外觀小 2rem。

# @container 條件語法

宣告了容器，接下來是條件怎麼寫。這一章拆 `@container` 的結構、能問的特徵、範圍語法與邏輯運算符，以及相對單位與巢狀。條件表達能力大致等同 `@media` 的尺寸類特徵，只是問的對象換成容器。

## 查詢的結構

一條 `@container` 規則由兩個可選部分組成：容器名稱，以及括號包起來的條件。

```css container-syntax.css
/* 沒有名稱：問最近、而且夠資格回答這個特徵的容器 */
@container (width >= 36rem) { /* … */ }

/* 有名稱：只問叫這個名字的容器 */
@container order-slot (width >= 36rem) { /* … */ }

/* 只有名稱、沒有條件：只要祖先有叫這個名字的容器就成立 */
@container order-slot { /* … */ }
```

最後一種寫法（name-only query，只寫名稱的查詢）可以當作「這個元件被放進某種脈絡」的標記，例如 `@container order-slot { .order-card { … } }` 表示只在 `.order-slot` 裡面才套用的樣式。這個寫法在 Chrome／Edge 148、Firefox 149、Safari 26.4 才開始支援，更早的版本不認得沒有條件的 `@container`，整段會被丟掉。

查詢整體成立時，區塊裡的規則才生效，規則裡的選擇器只對容器的後代起作用。

## 可查的特徵與容器類型的對應

尺寸查詢可以問的特徵，和 `@media` 的尺寸類特徵同名：

- `width`、`height`：物理方向的寬與高。
- `inline-size`、`block-size`：邏輯方向的尺寸，隨書寫模式（writing mode）轉向；橫排文字時 `inline-size` 就是寬、`block-size` 就是高。
- `aspect-ratio`：寬高比。
- `orientation`：容器是 `landscape`（寬大於等於高）還是 `portrait`。

特徵能不能被回答，取決於容器的類型：

- `inline-size` 容器只能回答行內軸的特徵，也就是橫排時的 `width` 與 `inline-size`。
- `size` 容器可以回答全部。

Chrome 158 實測：在 `inline-size` 容器底下，`(width >= 400px)` 與 `(inline-size >= 400px)` 都成立，但 `(height >= 0px)`、`(orientation: landscape)`、`(aspect-ratio > 0)` 全部不成立，即使條件的數學在這個容器上明顯為真。這是因為容器沒有承諾區塊軸尺寸，查詢結果是「未知」，而未知會被當成不成立，不會報錯。

寫了沒反應時，先確認特徵和容器類型是否對得上。

## 範圍語法與傳統 min-width

條件有兩種寫法。傳統的 `min-width`／`max-width` 前綴寫法，和 `@media` 一樣可以用；現代的範圍語法（range syntax）直接用比較運算子，可讀性高很多：

```css range-syntax.css
/* 傳統：min-width 與 max-width */
@container order-slot (min-width: 22rem) { /* … */ }

/* 範圍語法：寬度在 22rem 以上、36rem 以下 */
@container order-slot (22rem <= width <= 36rem) { /* … */ }

/* 單邊比較 */
@container order-slot (width >= 22rem) { /* … */ }
@container order-slot (width < 36rem) { /* … */ }
```

兩種寫法在 Chrome 158 都實測成立。範圍語法支援 `<`、`<=`、`>`、`>=`、`=`，並且可以像 `22rem <= width < 36rem` 一次寫上下界，不用靠 `and` 串兩個條件。MDN 的 `@container` 條目把範圍語法列為尺寸條件的標準寫法。

用邊界值做分界時，要記住 `>=` 與 `<` 是互補的：`(width >= 36rem)` 與 `(width < 36rem)` 剛好把所有寬度切成兩半，不會有縫隙也不會重疊。想像成「斷點」就是一個數字，各自往兩邊延伸，比寫 `max-width: 35.99rem` 這類湊數字的寫法穩得多。

## and、or、not

條件之間用 `and`、`or`、`not` 連接，規則與 `@media` 很像，但有幾條邊界要注意：

```css logic-syntax.css
/* and：兩個條件都成立 */
@container order-slot (width >= 22rem) and (width < 36rem) { /* … */ }

/* or：任一成立 */
@container order-slot (width < 22rem) or (width >= 36rem) { /* … */ }

/* not：條件不成立 */
@container order-slot not (width >= 36rem) { /* … */ }

/* 逗號：條件清單，任一成立 */
@container order-slot (width < 22rem), (width >= 36rem) { /* … */ }

/* 混用要加括號，不能直接把 and 與 or 擺在同一層 */
@container order-slot ((width >= 22rem) and (width < 36rem)) or (width < 10rem) { /* … */ }
```

Chrome 158 實測的邊界：

- `and`、`or`、`not`、括號包起來的混合寫法、逗號清單都成立。
- 把 `and` 與 `or` 不加括號寫在同一層（`(a) and (b) or (c)`）整條規則無效，被當成語法錯誤丟掉，不會有警告。
- `not` 後面不能直接再接 `and`（`not (a) and (b)` 無效）；要先把 `not` 包進括號：`(not (a)) and (b)` 才成立。
- 一條 `@container` 可以同時放尺寸條件與樣式條件，例如 `style(--tone: warn) and (width >= 300px)`。

規格的精神是：一層條件裡只能用同一種連接詞，要混用就加括號指定優先順序。這條規則和 `@media` 一致，寫錯時瀏覽器是靜默忽略，所以要靠 DevTools 的 Styles 面板確認規則有沒有被列出來。

## 單位與巢狀

條件裡寫的相對長度單位，以容器的計算值為基準，不是頁面根字級。實測一個容器 `font-size: 10px`、寬 350px，條件 `(width >= 30em)`：`30em` 取容器自己的字級，等於 300px，350px 的容器成立。如果 `em` 改取 body 的 16px，30em 是 480px，不會成立。需要「跟頁面根字級走」就用 `rem`，需要「跟容器自己字級走」就用 `em`。

`@container` 可以巢狀，也可以寫在 CSS Nesting 的規則裡面：

```css nesting.css
.order-card {
  display: grid;

  /* 寫在選擇器裡面：& 就是 .order-card，仍然受「後代」規則限制 */
  @container order-slot (width >= 36rem) {
    grid-template-columns: 5rem 1fr auto;
  }
}
```

這個寫法在 Chrome 158 實測成立，一個放在 `.zc` 規則內的 `@container z (width >= 400px) { color: red }` 會對 `.zc` 生效。它的限制和一般寫法一樣：容器必須是 `.order-card` 的祖先，不是 `.order-card` 自己。

`@container` 也能放在 `@media`、`@layer`、`@supports` 裡面，或反過來巢狀；一條規則被兩層條件包住時，兩層都成立才生效。巢狀的 `@container` 各自獨立決定要問哪個容器，下一章談規則。

規則裡有 `cqi`、`cqw` 一類單位時，它們會以最近的符合容器計算；單位的細節請回頭看前言連到的那篇，這裡只提醒一點：沒有任何合格容器時，容器單位會退回小視窗單位（`svw`、`svh`），Chrome 158 實測 `10cqi` 在沒有容器時等於視窗寬的 10%，所以它不會因為忘了宣告容器而報錯，只是悄悄量到視窗。

# 容器的名稱與選擇規則

一個元件上方可能有好幾層容器，查詢到底問哪一個，是容器查詢最容易讓人困惑的地方。這一章從規則出發，說明未命名的查詢如何選「最近的合格容器」，名稱怎麼收斂範圍，簡寫有什麼陷阱，再談容器為什麼只能影響後代，最後給一份查詢沒生效時的排查順序。

## 最近的合格容器

一個沒有名稱的 `@container` 條件，會從被選中元素的父層開始，一路往祖先方向找，取第一個「對這個條件中所有特徵都有資格回答」的容器。「合格」有兩層意思：它必須是尺寸容器（`container-type` 不是 `normal`），而且它的類型要能回答條件裡寫的特徵。

用一個巢狀的情境看：頁面外層有一個 `size` 容器（`.dashboard-panel`，固定高度），裡面有一個 `inline-size` 容器（`.order-slot`），再往內是卡片和標題。

```css nearest-container.css
.dashboard-panel { container: dashboard / size; width: 500px; height: 300px; }
.order-slot { container: order-slot / inline-size; width: 300px; }

/* 問「高度 >= 200px」：order-slot 回答不了高度，往外找到 dashboard */
@container (height >= 200px) {
  .order-card__title { color: crimson; }
}

/* 問「寬度 >= 400px」：最近的是 order-slot（300px），不成立；不會再往外問 dashboard */
@container (width >= 400px) {
  .order-card__title { text-decoration: underline; }
}
```

Chrome 158 實測的結果：

- 高度條件成立：最近的 `inline-size` 容器對 `height` 沒有資格，被跳過；查詢繼續往外找到 `size` 容器，高度 300px 滿足 200px。
- 寬度條件不成立：最近的合格容器是 `order-slot`（300px），它回答「不成立」之後，查詢就此結束，不會因為更外層的 `dashboard` 有 500px 而再試一次。
- 寬度 `(width >= 250px)` 則成立，因為 300px 滿足。

規則的重點是兩步：先篩出合格的候選，再取其中最近的，被選中的容器答了就是答案。「往外找」只會發生在「不合格被跳過」的時候，不會發生在「答案是否」的時候。

{% mermaid graph TB %}
D[".dashboard-panel<br/>container: dashboard / size<br/>寬 500px、高 300px"]
S[".order-slot<br/>container: order-slot / inline-size<br/>寬 300px"]
C[".order-card<br/>container-type: normal<br/>不是尺寸容器，直接跳過"]
T[".order-card__title<br/>被查詢影響的元素"]
D --> S --> C --> T

H["@container (height >= 200px)<br/>order-slot 無資格 → 往外 → dashboard 成立"]
W["@container (width >= 400px)<br/>最近合格是 order-slot → 300px，不成立，結束"]
T -.-> H
T -.-> W

classDef pick fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef skip fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef limit fill:#fff3cd,stroke:#997404,color:#664d03
classDef query fill:#cfe2ff,stroke:#084298,color:#084298

class S pick
class D limit
class C skip
class T query
class H,W query
{% endmermaid %}

另一種被跳過的情形是容器類型是 `normal`。實測：外層 `.W` 是 350px 的 `inline-size` 容器，內層 `.N` 是 `container-type: normal` 並命名為 `nn`。未命名的 `(width >= 300px)` 成立，因為 `.N` 不是尺寸容器、被跳過，往外落到 `.W`；但寫成 `@container nn (width >= 300px)` 不成立，因為名稱把候選收斂到只剩 `.N`，而它不是尺寸容器，沒有人能回答。

## container-name 與 container 簡寫

名稱的用途是在多層容器中指定「我要問誰」。有三個細節：

- 一個容器可以有多個名稱：`container-name: alpha beta`，查詢用任何一個都能找到它。Chrome 158 實測 `@container beta (width >= 400px)` 能查到 `container-name: alpha beta` 的容器。
- 名稱不繼承，也不是唯一識別碼：兩個不同元素可以用同一個名字，查詢仍然取「祖先方向最近的、名字符合的合格容器」。這使得同一個元件可以被多次嵌套而不用發明不同名字。
- 名稱不影響容器類型：`container-name` 單獨寫，不會讓元素變成容器，仍需要 `container-type`。

簡寫 `container` 的格式是 `<名稱> / <類型>`，斜線後可省略，省略時類型被重設成 `normal`（前一章已實測）。名稱和類型也可以分開寫：

```css container-longhand.css
/* 分開寫：可以只在別的規則裡調整其中一個 */
.order-slot {
  container-name: order-slot;
  container-type: inline-size;
}

/* 簡寫：兩者同時設定，沒寫的部分會被重設 */
.order-slot { container: order-slot / inline-size; }
```

選擇建議：

- 單一層容器、只有一種元件在用：名稱可有可無，未命名查詢就會找最近的。
- 容器之間會巢狀、或查詢可能跨層：一律命名，並讓名稱反映「這一格的角色」，例如 `order-slot`、`dashboard`，不要用 `card` 這種和元件同名、讀起來像在問卡片自己的名稱。
- 想要「換個容器就換行為」的元件：用未命名查詢，讓它自然被最近的合格容器決定。

## 實戰：卡片裡面再放一層容器

容器可以一層套一層，每一層各管各的後代。OrderDesk 的卡片還有一個需求：資訊欄太窄時，「收件人」那一行先藏起來，讓訂單編號與品項有喘息空間。判斷依據是資訊欄自己的寬度，不是整個插槽的寬度：同樣是三欄版面，資訊欄在主欄有 699px，在彈窗的兩欄版面卻只剩 256px。

這個需求要在 `.order-card__info` 上再宣告一個容器，並且用名稱區分兩層，免得查詢問錯對象：

```css order-card.css
/* 第二層容器：資訊欄自己也是容器 */
.order-card__info { container: order-info / inline-size; }

/* 資訊欄窄於 18rem：收件人那一行先藏起來 */
@container order-info (width < 18rem) {
  .order-card__meta { display: none; }
}
```

`.order-card__info` 是 grid 的 `1fr` 軌道，寬度由軌道分配、不看內容，所以不會因為 inline-size containment 塌成 0。Chrome 158 的結果：

- 主欄：資訊欄 699px，不小於 288px，收件人那一行顯示。
- 彈窗：資訊欄 256px，小於 288px，收件人那一行隱藏。
- 側欄：卡片是直向堆疊，資訊欄吃滿 254px，也小於 288px，所以一樣隱藏。

兩層容器同時存在時，`.order-card__meta` 的祖先鏈上有兩個尺寸容器：`order-info` 與更外層的 `order-slot`。`@container order-info (...)` 因為指定了名稱，只問 `order-info`；寫成不帶名稱的 `@container (width < 18rem)` 則會取最近的合格容器，這時最近的恰好也是 `order-info`，結果相同。但只要日後有人在中間再插一層容器，不帶名稱的查詢就會悄悄改問另一個。這就是巢狀容器建議全部命名的理由。

在 Elements 面板裡可以看到 `.order-slot` 與 `.order-card__info` 各自有一個 container 徽章，點選其中一個，頁面上的虛線輪廓只會畫出那一個容器的範圍，用來確認「這個查詢問的是誰」很有效。

## 只影響後代，不影響容器本身

容器查詢的限制，是被選中的元素必須在容器的子樹裡。再把理由說清楚：如果容器能被自己的查詢改變尺寸，查詢結果就會依賴自己的尺寸，形成循環（容器寬度決定樣式、樣式又改寫容器寬度）。containment 的存在就是為了在規則上切斷這個循環，而切法是限定查詢只能往下影響。

三個相關的邊界：

- 容器本身的樣式，不能由它自己的 `@container` 改變。實測 `#t4 { container-type: inline-size }`，在 `@container (width >= 200px)` 裡把 `#t4` 的背景改成紅色，背景沒有改；同一條規則裡改它的子元素 `#t4 p`，子元素的背景改了。要改容器本身，要用外層的容器或 `@media`。
- 偽元素（pseudo-element）是例外：`::before`、`::after`、`::marker`、`::backdrop` 去問的是它們的「原生元素」。實測 `.A { container-type: inline-size }` 加上 `@container (width >= 300px) { .A::before { content: "wide" } }`，容器自己的 `::before` 生效了，因為偽元素在容器的內容裡，不是容器本身。
- 兄弟元素不能互相查詢。規格的理由是：查詢兄弟的尺寸會造成版面循環。

所以規劃元件時，要預留「容器」與「被查詢者」兩層。常見模式是外層元素（欄位、插槽、區塊）當容器，內層元件當被改版面的對象，也就是開場範例的 `.order-slot` 與 `.order-card`。

## 查詢沒生效時的排查

查詢靜默失敗是常態，因為瀏覽器對「未知」不報錯。依下面順序檢查，通常能在 DevTools 裡三分鐘內找到原因：

- 祖先有沒有容器：Elements 面板往上找有 container 徽章的元素；沒有就是沒宣告，或簡寫把類型洗掉了。
- 容器是不是被查詢者的祖先，而不是它自己：選中被改版面的元素，確認 container 徽章在它的某一個祖先上，而不是同一個元素。
- 容器有沒有塌成 0 寬：選中容器看 Computed 的 `width`。是 0 就回頭看塌縮那一節。
- 特徵與類型是否對得上：`inline-size` 容器問 `height` 一定不成立。
- 名稱有沒有拼錯、或被別的元素遮住：`@container order-slot` 對不到名字，整段就沒有人回答。
- 條件語法有沒有被丟掉：Styles 面板看不到該 `@container` 區塊，通常是語法被瀏覽器丟了，例如 `and`／`or` 混用沒加括號。
- 瀏覽器版本：沒有條件的 name-only 查詢、範圍語法、非自訂屬性的 `style()` 查詢，各自有不同的起始版本。

DevTools 的小技巧：在 Styles 面板裡 hover `@container` 規則上的容器名稱，頁面會高亮該容器，點一下可以直接選取容器元素，確認查詢量到的是不是你以為的那個。

# Container Queries 與 Media Query 的分工

容器查詢出現之後，不是所有 `@media` 都該換掉。兩者問的是不同層級的問題。這一章先把分工講清楚，再給「何時用哪個」的決策條件，最後說明容器查詢不能做什麼，避免期待落空。

## 視窗級與元件級

`@media` 問的是環境：視窗寬高、裝置是否有 hover、使用者偏好（`prefers-color-scheme`、`prefers-reduced-motion`）、是否在列印。這些資訊對整個頁面一致，與元件放在哪無關。`@container` 問的是局部：元件所在那一格拿到多少空間。

- 頁面骨架要不要有側欄、導覽列要不要折成漢堡選單：視窗級，用 `@media`。
- 一張訂單卡片該排三欄還是堆疊：元件級，用 `@container`。
- 使用者要深色模式、要減少動態：環境偏好，只能用 `@media`，容器查詢沒有這類特徵。

把開場範例整合起來，兩者通常是分層搭配：`@media` 決定 `.desk` 在窄視窗時要不要把側欄擠到下方，`@container` 決定卡片在各自的那一格怎麼排。骨架一變，卡片拿到的寬度自然變了，元件自己跟著調整，不需要骨架通知。

```css desk-layout.css
/* 視窗級：窄螢幕時側欄移到下方，主欄吃滿 */
@media (max-width: 800px) {
  .desk { grid-template-columns: 1fr; }
}
```

加了這一段後，在 760px 寬的視窗實測，主欄與側欄都變成一整排（712px），兩張卡片自動從直向變成縮圖、資訊、金額三欄；彈窗是固定 26rem，仍是兩欄。`order-card.css` 一個字都沒改。這就是「元件只關心自己那一格」的好處：布局任何調整都自動傳到元件。

## 怎麼選

按資訊來源決定，不按「哪個比較新」決定：

- 判斷依據是視窗、裝置能力或使用者偏好（寬高、`hover`、`pointer`、`prefers-*`、列印）→ `@media`。
- 判斷依據是「元件所在容器的尺寸」，而元件會被放進不同寬度的位置（卡片、表單群組、小工具、側欄元件）→ `@container`。
- 元件只會出現在一個寬度固定或與視窗同寬的位置（例如整頁 hero）→ `@media` 就夠，加容器是多餘的 DOM 與宣告。
- 版面可以靠內在尺寸機制自己適應（`flex-wrap`、`grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr))`、`clamp()`）→ 先用這些，完全不用寫查詢。查詢是「換版面結構」時才需要，不是「每個尺寸都換一次」的工具。
- 要跟容器等比縮放長度（標題字級跟卡片寬走）→ 容器查詢單位，不一定需要寫 `@container` 條件。

一個實用的順序：先試內在尺寸機制，不夠再用容器查詢換版型，最後才用 `@media` 處理環境級的差異。

## 容器單位與 clamp 的搭配

如果元件的變化是連續的（標題字級、間距跟著容器寬度平滑縮放），不需要用 `@container` 切斷點，直接把容器查詢單位放進 `clamp()` 就好。單位本身怎麼算、為什麼沒有容器時會退回視窗，前言連到的那篇已經講過，這裡只示範搭配方式：

```css order-card.css
.order-card__title {
  /* 字級跟插槽寬度連續變化，最小 1rem、最大 1.5rem */
  font-size: clamp(1rem, 3cqi + .5rem, 1.5rem);
}
.order-card__price {
  font-size: clamp(.9rem, 2cqi + .5rem, 1.25rem);
}
```

斷點式（`@container`）與連續式（`cqi` 加 `clamp()`）的分工是：換「版面結構」（欄數、順序、顯示或隱藏）用 `@container`；換「長度或字級」用單位。兩者可以同時存在，並共用同一個容器：`.order-slot` 只宣告一次，條件與單位都以它為準。

## 從 @media 遷移的步驟

手上已經有大量用 `@media` 寫的元件時，不需要一次換完。一個穩當的順序是：

- 先找出「條件其實是在問元件寬度」的 `@media`：它的斷點數字常常和元件的內容有關（卡片寬度、表格欄數），而不是和裝置有關（手機、平板）。
- 為每個元件確定「元件可用寬度」是哪一層元素，宣告成容器，必要時用專用包裝層。
- 把 `@media (min-width: …)` 的條件原樣換成 `@container 名稱 (width >= …)`，並且把斷點數字從視窗尺寸換算成容器尺寸，不要直接沿用。
- 保留基礎樣式（最窄版本）不動，讓沒有任何查詢成立的情況仍然可用。
- 頁面骨架、環境偏好的 `@media` 留著不動。

換算斷點是最容易忽略的一步：原來的 `min-width: 900px` 是為視窗設計的，元件實際會出現的寬度分布可能完全不同。比較可靠的做法是看元件的內容：資訊欄至少需要多寬才排得好，由內往外推出「三欄需要 36rem」，而不是從視窗寬度反推。

## 不要期待什麼

- 容器查詢不能改容器本身：想讓自己的容器依自己的寬度換樣式，要往外加一層容器。
- 不能依內容判斷：它量的是容器的盒子尺寸，不是「文字是否太多」「有沒有溢出」。要偵測溢出得用其他機制。
- 不能取代 `@media` 的環境特徵：沒有 `prefers-color-scheme`、`hover`、`print` 這類條件。
- `inline-size` 容器問不了高度與寬高比；真的要查，就要用 `size` 容器並給明確高度。
- 不是萬用的響應式解法：需要在多個斷點間連續變化的長度，用 `clamp()` 加容器查詢單位比寫很多 `@container` 更穩。
- 不保證在所有瀏覽器可用：舊瀏覽器完全沒有容器查詢，沒有備援時，元件會停在預設的窄版樣式。解法是讓「沒有任何查詢成立」的樣式就是可用的最窄版本，再用查詢往上加。開場範例正是這個寫法：基礎規則是堆疊的單欄，兩段 `@container` 往上擴充。

# Style Queries 與 scroll-state Queries

`@container` 後面能放的不只有尺寸。`style()` 讓你依容器上的樣式值（目前主要是 CSS 自訂屬性）換樣式，`scroll-state()` 讓你依容器的捲動狀態（例如 sticky 元素是否已經黏住）換樣式。這兩個比尺寸查詢新，支援度差異大，這一章分別講用法、邊界與支援現況。

## @container style()

樣式查詢（style query）問的是容器的計算樣式。任何元素都可以是樣式查詢的對象，不需要設定 `container-type`。目前所有瀏覽器都只支援對自訂屬性查詢。

情境：OrderDesk 的訂單有急件標記。外層插槽用自訂屬性 `--priority: urgent` 標記，卡片依這個值加上警示框，不必在卡片上多加一個 class。

```css priority.css
/* 外層標記：這一格放的是急件 */
.order-slot--urgent { --priority: urgent; }

/* 卡片依容器上的自訂屬性換樣式 */
@container style(--priority: urgent) {
  .order-card {
    border: 3px solid crimson;
  }
  .order-card__title::before {
    content: "急件 ";
    color: crimson;
  }
}
```

Chrome 158 實測：`.order-slot--urgent` 底下的 `.order-card` 邊框變成 3px。解析時有幾個要點：

- 自訂屬性本身會繼承，所以不一定要設在「容器的父層」，設在祖先鏈上的任何一層，卡片的最近祖先都拿得到值。
- 查詢問的是祖先，不是自己。實測 `.B { --tone: self }` 加上 `@container style(--tone: self) { .B { color: red } }`，`.B` 自己的顏色沒變，它的子元素 `.B > i` 變成紅色。要影響自己，必須把屬性設在更外層。
- 只寫屬性名稱（沒有值）的 `style(--priority)`，對沒有註冊的自訂屬性，只要有設定就成立；若屬性用 `@property` 註冊，則只在計算值和 `initial-value` 不同時成立。
- 比對值是以字串（token）為準：`style(--accent: blue)` 不會匹配 `#0000ff`，除非屬性用 `@property` 註冊了 `syntax: "<color>"`。數值的比較要用範圍語法，`style(--n = 3)` 會先計算再比較，`calc(6/2)` 就等於 3；用冒號的 `style(--n: 3)` 比的是原字串，`calc(6/2)` 不等於 3。
- `revert` 與 `revert-layer` 在 `style()` 裡無效，使查詢不成立。

非自訂屬性呢？Chrome 158 實測：`.S { display: grid }` 的子元素放在 `@container style(display: grid)` 裡，不成立。MDN 的說法是對一般 CSS 宣告的樣式查詢「尚未被任何瀏覽器支援」，規格已經有定義但各家還沒實作。目前只把它當自訂屬性用，不要把 `style(font-weight: bold)` 這類寫法放進正式專案。

樣式查詢和尺寸查詢可以放在同一條：`@container style(--priority: urgent) and (width >= 22rem)`（Chrome 158 實測成立）。

支援現況：自訂屬性的樣式查詢，MDN 資料為 Chrome／Edge 111、Safari 18、Firefox 151。web.dev 的 2026 年 5 月 Baseline 月報把 container style queries 列入「Baseline newly available」（新可用）。caniuse 的 `css-container-queries-style` 條目把 Chrome 與 Safari 標為「部分支援」，原因正是只支援自訂屬性。

## @container scroll-state()

scroll-state 查詢讓元件依「容器的捲動狀態」換樣式，這類需求過去要靠 JavaScript 的 IntersectionObserver 或 scroll 事件，現在可以純 CSS。要使用它必須在容器上宣告 `container-type: scroll-state`，可以寫成 `container-type: scroll-state`，也可以和尺寸查詢組合，如 `container-type: inline-size scroll-state`。

情境：訂單列表的工具列（篩選、排序）用 `position: sticky` 固定在列表頂端，當它真的黏在頂端時，想幫它加上陰影，沒黏住時保持平面。

```html sticky-toolbar.html
<style>
  .order-toolbar {
    position: sticky;
    top: 0;
    container-type: scroll-state;  /* 工具列自己是 scroll-state 容器 */
    background: #fff;
  }
  .order-toolbar__inner {
    padding: .75rem 1rem;
    transition: box-shadow .2s;
  }
  /* 工具列黏在頂端時，內層加陰影 */
  @container scroll-state(stuck: top) {
    .order-toolbar__inner {
      box-shadow: 0 2px 8px rgb(0 0 0 / .15);
    }
  }
</style>

<div class="order-list" style="height: 12rem; overflow: auto">
  <div class="order-toolbar">
    <div class="order-toolbar__inner">篩選：全部　排序：最新</div>
  </div>
  <div style="height: 40rem">（很長的訂單列表）</div>
</div>
```

Chrome 158 實測：把捲動區往下捲之後，內層元素的 `@container scroll-state(stuck: top)` 成立。解析要點：

- 容器本身必須是被查詢狀態的那個元素。`stuck` 問的是容器自己有沒有黏住，所以容器要是 sticky 元素；樣式要作用在它的後代（`.order-toolbar__inner`），同樣遵守「不能改容器本身」的規則。
- 可查的狀態有四類：`stuck`（sticky 是否黏在某個邊）、`snapped`（scroll snap 是否吸附）、`scrollable`（容器是否還能往某方向捲）、`scrolled`（最近是否有捲動方向）。MDN 的列表還有方向關鍵字，例如 `top`、`bottom`、`inline`、`block`。
- `@container not scroll-state(scrollable: none)` 可以表達「在任何方向可以捲動」。

支援現況：MDN 資料顯示 scroll-state 查詢只有 Chrome／Edge 133 起支援，Firefox 與 Safari 沒有，目前不是 Baseline，不建議當成必要功能。用法上要做成「進階加強」，沒有它時頁面仍可用：工具列沒有陰影只是少一個視覺提示，不影響功能。

還有第三種 `anchored()` 查詢，用於錨點定位（anchor positioning）的後備位置狀態，MDN 資料只有 Chrome／Edge 143 支援，Firefox 與 Safari 沒有。這屬於較冷門的需求，這裡只列名稱備查。

# 瀏覽器支援

容器查詢的核心（尺寸查詢與容器單位）已經是跨瀏覽器的穩定功能，可以放心進正式專案；樣式查詢是新近才成為 Baseline；scroll-state 與 anchored 仍然是 Chromium 專屬。

{% caniuse css-container-queries %}

尺寸查詢（`container-type`、`container-name`、`@container` 的尺寸條件）：Chrome／Edge 105、Safari／iOS Safari 16.0、Firefox 110，2023 年 2 月起所有主流引擎都支援，MDN 標示 Baseline 為 Widely available。

{% caniuse css-container-query-units %}

容器查詢單位（`cqw`、`cqi` 等）與尺寸查詢同一批：Chrome／Edge 105、Safari 16.0、Firefox 110。

{% caniuse css-container-queries-style %}

樣式查詢（對自訂屬性）：Chrome／Edge 111、Safari 18、Firefox 151。caniuse 因為「只支援自訂屬性」把 Chrome 與 Safari 標為部分支援；web.dev 2026 年 5 月 Baseline 月報將它列為 Baseline newly available。對一般 CSS 屬性的 `style()` 查詢，MDN 寫「尚未被任何瀏覽器支援」。

進階條目的起始版本（依 MDN 的 browser-compat-data）：

- 只寫名稱的查詢（name-only query）：Chrome／Edge 148、Firefox 149、Safari 26.4。
- weak containment（`container-type` 不再套用 layout containment）：Chrome／Edge 129、Firefox 133、Safari 18.4。
- scroll-state 查詢與 `container-type: scroll-state`：Chrome／Edge 133；Firefox、Safari 未支援。
- anchored 查詢：Chrome／Edge 143；Firefox、Safari 未支援。

備援策略：讓「沒有任何 `@container` 成立」的基礎樣式就是最窄、最保守的可用版面，查詢只負責往寬處擴充，舊瀏覽器會停在基礎樣式，不會壞掉。需要判斷瀏覽器是否支援時，可以用 `@supports (container-type: inline-size)`。本篇沒有在舊版瀏覽器實測，版本資訊請以官方文件與你專案的瀏覽器清單為準。

{% blockquote MDN @container https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@container %}
語法、條件、樣式查詢與 scroll-state 查詢的完整說明與相容性表格見此頁。
{% endblockquote %}

{% blockquote MDN container-type https://developer.mozilla.org/en-US/docs/Web/CSS/container-type %}
各個值套用的 containment 與瀏覽器相容性見此頁。
{% endblockquote %}

{% blockquote CSS Conditional Level 5 https://drafts.csswg.org/css-conditional-5/ %}
container-type 與容器查詢的現行規格草案。
{% endblockquote %}

{% blockquote Chrome DevTools https://developer.chrome.com/docs/devtools/css/container-queries %}
容器徽章、容器高亮與 Styles 面板中 @container 規則的除錯方式。
{% endblockquote %}

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## Media Query 管不到元件

- 媒體查詢（media query）
- 視窗（viewport）
- 容器查詢（container queries）
- 查詢容器（query container）

## container-type

- 容器類型（container-type）
- 行內軸（inline axis）
- 區塊軸（block axis）
- 包含／封閉（containment）
- 樣式包含（style containment）
- 行內尺寸包含（inline-size containment）
- 尺寸包含（size containment）
- 版面包含（layout containment）
- 弱化包含（weak containment）
- 主要盒（principal box）
- 固有尺寸（intrinsic size）
- 獨立格式化脈絡（independent formatting context）
- 計數器（counter）
- 包含塊（containing block）
- 堆疊脈絡（stacking context）

## @container 條件語法

- 只寫名稱的查詢（name-only query）
- 範圍語法（range syntax）
- 書寫模式（writing mode）
- CSS 巢狀（CSS Nesting）

## 容器的名稱與選擇規則

- 容器名稱（container-name）
- 巢狀容器（nested containers）
- 簡寫屬性（shorthand property）
- 偽元素（pseudo-element）

## Container Queries 與 Media Query 的分工

- 斷點（breakpoint）
- 內在尺寸（intrinsic sizing）
- 連續式縮放（fluid sizing，`clamp()` 搭配容器單位）

## Style Queries 與 scroll-state Queries

- 樣式查詢（style query）
- 自訂屬性（custom property）
- 註冊自訂屬性（`@property`）
- 捲動狀態查詢（scroll-state query）
- 黏性定位（sticky positioning）
- 捲動吸附（scroll snap）
- 錨點定位（anchor positioning）

## 瀏覽器支援

- 基準線（Baseline）
- 漸進增強（progressive enhancement）
