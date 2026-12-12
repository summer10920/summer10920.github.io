---
title: '無障礙 WCAG 2.2 入門：語意化 HTML、ARIA、鍵盤與焦點、對比度、測試'
categories:
  - 前端
  - HTML/CSS
tag:
  - HTML
  - CSS
date: 2027-05-12 12:00:00
---

![](assets/images/banner/html5.png)

一個只能用滑鼠點開的自製下拉選單，Lighthouse 照樣給 93 分；一顆 `aria-label` 寫錯的按鈕，視覺上完全正常，螢幕閱讀器卻唸出另一個名字。無障礙的問題大多藏在「看起來沒事」的地方。閱讀順序：自製下拉選單的痛點 → WCAG 2.2 的結構與新增準則 → 無障礙樹與 accessible name → 語意化 HTML 與地標 → ARIA 的原則 → 表單 → 鍵盤與焦點 → 對比度 → 動態內容與動畫 → 測試 → 瀏覽器支援 → 名詞。

<!-- more -->

站內其他文章已經各自碰過一部分：Angular 專案的無障礙做法與測試見 {% post_link angular-22-production Angular 專業實務篇 %}，Signal Forms 不會自動處理 `aria-invalid` 的細節見 {% post_link angular-22-forms Angular 表單篇 %}，HTML 標籤本身的入門見 {% post_link html-basics HTML 基礎 %}，選擇器與焦點樣式會用到的偽類見 {% post_link css-selectors CSS 選擇器 %}。本篇不重講框架，只講框架底下那一層：瀏覽器怎麼把 HTML 變成輔助科技看得懂的東西，以及你要在標記、樣式與腳本裡負責哪幾件事。

{% note info %}
**範例的跑法與版本**
每個有檔名的程式碼區塊都能存成同名檔案，用 Chrome 直接開檔即可（`file://` 就能跑）。本篇以 W3C 在 2024-12-12 發布為 Recommendation 的 WCAG 2.2 為準；文中「Chrome 的無障礙樹」指 DevTools 的 Accessibility 面板（或自動化工具的無障礙樹快照）看到的內容。其他瀏覽器與螢幕閱讀器的行為以各家文件為準。
{% endnote %}

# 為什麼自製下拉選單會擋住使用者

一個元件「看起來能用」，只代表滑鼠使用者能用。鍵盤使用者、螢幕閱讀器使用者、語音控制使用者看到的是同一份 DOM 轉成的另一種表示，而自製元件最常在這一層整個消失。這一章先寫一個只能用滑鼠的排序選單，再用鍵盤與無障礙樹各走一遍，看它到底卡在哪。

## OrderDesk 的排序選單：一份只能用滑鼠的實作

OrderDesk 是電商後台，訂單列表上方有一個「排序方式」選單。前端為了統一外觀，沒有用 `<select>`，自己用 `div` 與 `ul` 組了一個：點標籤就展開選項，點選項就換字並收起來。

```html sort-menu.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <title>訂單列表 - OrderDesk</title>
    <style>
      .dropdown { position: relative; display: inline-block; }
      .dropdown .label { border: 1px solid #888; padding: 0.4rem 0.8rem; cursor: pointer; }
      .dropdown ul {
        display: none; position: absolute; margin: 0; padding: 0;
        list-style: none; border: 1px solid #888; background: #fff;
      }
      .dropdown.open ul { display: block; }
      .dropdown li { padding: 0.4rem 0.8rem; cursor: pointer; }
      .dropdown li:hover { background: #eef; }
    </style>
  </head>
  <body>
    <h1>訂單篩選</h1>

    <div class="dropdown" id="dd">
      <div class="label" id="lbl">排序方式</div>
      <ul>
        <li data-v="new">最新訂單</li>
        <li data-v="amount">金額高到低</li>
        <li data-v="status">付款狀態</li>
      </ul>
    </div>

    <script>
      const dd = document.getElementById('dd');
      // 點標籤：切換展開
      dd.querySelector('.label').addEventListener('click', () => dd.classList.toggle('open'));
      // 點選項：換字並收起
      dd.querySelectorAll('li').forEach((li) =>
        li.addEventListener('click', () => {
          dd.querySelector('.label').textContent = li.textContent;
          dd.classList.remove('open');
        })
      );
    </script>
  </body>
</html>
```

用滑鼠操作一切正常：點一下展開、點選項換字。這份程式碼沒有任何語法錯誤，也沒有 Console 警告。

## 用鍵盤與螢幕閱讀器走一遍

把滑鼠放開，只用鍵盤。

- 按 <kbd>Tab</kbd>：焦點跳過整個選單，`document.activeElement` 仍然是 `body`。`div` 不是可聚焦的元素，瀏覽器的 Tab 順序裡根本沒有它。
- 就算用其他方式把焦點弄進去，<kbd>Enter</kbd>、<kbd>Space</kbd>、方向鍵也都沒有反應，因為事件監聽只綁了 `click`，而鍵盤要觸發 `click` 是原生 `button` 與連結才有的行為。

再看螢幕閱讀器「看見」什麼。Chrome DevTools 的 Accessibility 面板（或無障礙樹快照）對這個選單的描述只有：

```text
heading "訂單篩選" level=1
generic
  generic
    StaticText "排序方式"
```

整個元件沒有角色（role）、沒有名稱以外的資訊、沒有「可展開」的狀態，三個選項更是完全不存在於樹裡（`display: none` 的內容不會進無障礙樹）。螢幕閱讀器使用者只會聽到一段文字「排序方式」，不知道它能操作，更不知道有三個選項。

最諷刺的是自動化工具的結果。對這份頁面跑 Chrome Lighthouse（snapshot 模式）的 Accessibility 類別，會看到約 93 分，而唯一的失敗項是 `landmark-one-main`：頁面沒有 `main` 地標。這個元件「完全不能用鍵盤與螢幕閱讀器操作」這件事，自動化工具一個字都沒抓到。這是本篇後面反覆出現的主題：自動化只能抓「看得出錯」的部分，抓不到「沒有被實作」的部分。

## 換成原生 select

同一個需求，用原生 `<select>`：

```html sort-native.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <title>訂單列表 - OrderDesk</title>
  </head>
  <body>
    <h1>訂單篩選</h1>

    <label for="sort">排序方式</label>
    <select id="sort">
      <option value="new">最新訂單</option>
      <option value="amount">金額高到低</option>
      <option value="status">付款狀態</option>
    </select>
  </body>
</html>
```

同樣走一遍：

- <kbd>Tab</kbd> 會停在選單上；<kbd>Space</kbd> 或方向鍵展開，上下鍵選、<kbd>Enter</kbd> 確認、<kbd>Esc</kbd> 取消，全部是瀏覽器內建。
- 無障礙樹變成 `combobox "排序方式" value="最新訂單"`，底下有三個 `option`，目前選中的那個標 `selected`。名稱來自 `<label for>`，值、角色、選項清單、可展開狀態都由瀏覽器代勞。

這一組對照是整篇的縮影：原生元素把「角色、名稱、狀態、鍵盤行為、焦點」五件事一次送給你；自製元件要自己一件一件補回去，而且少補任何一件都是缺陷。取捨是外觀的控制力：原生 `select` 的展開清單長期難以完全客製化，這正是團隊自己造輪子的原因。後面會看到，需要自訂外觀時，補齊的成本有多高，以及什麼時候該接受原生的樣子。

## 本篇的主軸

把後面所有章節收斂成一條線：瀏覽器把 DOM、CSS 與 ARIA 合成一棵無障礙樹，輔助科技讀這棵樹；你的工作是讓這棵樹上每個互動元件都有正確的角色、名稱、狀態，並且鍵盤能操作、焦點看得見。

{% mermaid graph LR %}
A["HTML 標記<br/>原生元素的隱含語意"] --> D["無障礙樹<br/>role、name、state、value"]
B["ARIA 屬性<br/>補充或覆寫語意"] --> D
C["CSS<br/>display、visibility<br/>決定誰進樹"] --> D
D --> E["螢幕閱讀器"]
D --> F["語音控制"]
D --> G["自動化測試<br/>getByRole"]
H["鍵盤與焦點<br/>tabindex、focus"] --> E
{% endmermaid %}

# WCAG 2.2 的結構與新增準則

WCAG（Web Content Accessibility Guidelines，網頁內容無障礙指引）是 W3C 的無障礙標準，也是多數法規與採購規範（歐盟 European Accessibility Act、美國 ADA 訴訟引用的技術準則、各國政府網站規範）引用的基準。這一章看它怎麼組織、2.2 新增了什麼、本篇會用到哪些成功準則，不逐條翻譯。

## POUR 四原則

WCAG 把所有成功準則（Success Criterion，簡稱 SC）歸在四個原則下，英文首字母合起來是 POUR：

- Perceivable（可感知）：資訊與介面元件必須以使用者能感知的方式呈現。圖片要有替代文字、影片要有字幕、文字與背景要有足夠對比。
- Operable（可操作）：介面元件與導覽必須能操作。所有功能都能用鍵盤完成、焦點看得見、使用者有足夠時間、不能有會引發癲癇的閃爍。
- Understandable（可理解）：資訊與介面的操作必須能理解。頁面語言標清楚、表單有標籤與明確的錯誤訊息、行為可預期。
- Robust（穩健）：內容必須夠穩健，能被各種使用者代理（user agent，含輔助科技）可靠地解讀。對應到實務就是角色、名稱、狀態要正確暴露。

四個原則不是章節而是思考框架：遇到一個問題，先問它卡在哪一層。下拉選單的例子，「看不到選項」是 Perceivable（沒進無障礙樹）、「Tab 不進去」是 Operable、「不知道它能做什麼」是 Robust（缺角色與狀態）。

## 一致性等級：A、AA、AAA

每個成功準則有一個等級：A（最低）、AA、AAA。多數法規與合約的要求是「WCAG 2.x Level AA」，意思是 A 與 AA 的所有準則都要符合。AAA 不要求整站符合，因為有些 AAA 準則與內容性質衝突（例如手語翻譯所有影片）；但單一項目仍可擇優採用，例如更大的點擊目標。

## 2.2 新增與移除了什麼

WCAG 2.2 新增 9 條成功準則，等級如下（名稱與等級對照 W3C 的 WCAG 2.2 Recommendation）：

- 2.4.11 Focus Not Obscured (Minimum)：AA。
- 2.4.12 Focus Not Obscured (Enhanced)：AAA。
- 2.4.13 Focus Appearance：AAA。
- 2.5.7 Dragging Movements：AA。
- 2.5.8 Target Size (Minimum)：AA。
- 3.2.6 Consistent Help：A。
- 3.3.7 Redundant Entry：A。
- 3.3.8 Accessible Authentication (Minimum)：AA。
- 3.3.9 Accessible Authentication (Enhanced)：AAA。

所以「要符合 2.2 AA」時，比 2.1 AA 多出來的是六條：A 級兩條（3.2.6、3.3.7）加上 AA 級四條（2.4.11、2.5.7、2.5.8、3.3.8）。2.2 同時移除了舊的 4.1.1 Parsing（解析）：現代瀏覽器的 HTML 解析規則已經固定，標記錯誤不再導致輔助科技拿到不同的樹；但仍受 WCAG 2.0 或 2.1 約束的合約，可能還需要照舊測它。

這六條新準則各自解決什麼，本篇會在對應的章節實作：

- Focus Not Obscured (Minimum)：焦點移到元件時，元件不能被作者建立的內容（黏性頁首、cookie 橫幅）完全蓋住。見「鍵盤操作與焦點管理」。
- Dragging Movements：用拖曳完成的功能，要有不需拖曳的單指標替代方案。見同一章的「指標操作」。
- Target Size (Minimum)：點擊目標至少 24 × 24 CSS 像素，或符合間距等例外。見同一章。
- Consistent Help：多個頁面都有的求助機制（聯絡方式、客服入口），位置順序要一致。
- Redundant Entry：同一個流程裡已經填過的資料，不要要求重填。見「表單」。
- Accessible Authentication (Minimum)：登入流程不能要求使用者通過認知功能測試（記密碼、解謎、抄寫），除非有替代方式。見「表單」。

## 本篇用到的成功準則一覽

下面依原則整理，後面各章會回頭對應。等級全部對照 WCAG 2.2 規格：

Perceivable：

- 1.1.1 Non-text Content（A）：非文字內容要有文字替代。
- 1.3.1 Info and Relationships（A）：結構與關係要能由程式判讀，也就是用對標記，而非只靠視覺排版。
- 1.3.5 Identify Input Purpose（AA）：蒐集使用者個人資料的欄位要標明用途，實務寫法就是 `autocomplete`。
- 1.4.1 Use of Color（A）：不能只靠顏色傳達資訊。
- 1.4.3 Contrast (Minimum)（AA）：文字對比至少 4.5:1，大字 3:1。
- 1.4.10 Reflow（AA）：縮放或窄視窗下內容要能重排，不必雙向捲動。
- 1.4.11 Non-text Contrast（AA）：UI 元件與必要的圖形至少 3:1。
- 1.4.12 Text Spacing（AA）：使用者調整行距與字距後內容不能被切掉。
- 1.4.13 Content on Hover or Focus（AA）：hover 或 focus 才出現的內容（tooltip）要可關閉、可停留、不會自己消失。

Operable：

- 2.1.1 Keyboard（A）：所有功能都能用鍵盤操作。
- 2.1.2 No Keyboard Trap（A）：焦點不能被卡在某個元件裡出不去。
- 2.2.2 Pause, Stop, Hide（A）：自動移動、閃爍、更新的內容要能暫停、停止或隱藏。
- 2.3.1 Three Flashes or Below Threshold（A）：每秒閃爍不超過三次。
- 2.4.1 Bypass Blocks（A）：要有跳過重複區塊的機制（skip link、地標）。
- 2.4.3 Focus Order（A）：焦點順序要有意義。
- 2.4.7 Focus Visible（AA）：鍵盤焦點要看得見。
- 2.4.11 Focus Not Obscured (Minimum)（AA）。
- 2.5.3 Label in Name（A）：可見標籤的文字要包含在 accessible name 裡。
- 2.5.7 Dragging Movements（AA）。
- 2.5.8 Target Size (Minimum)（AA）。

Understandable：

- 3.1.1 Language of Page（A）：頁面主要語言要標出來。
- 3.2.6 Consistent Help（A）。
- 3.3.1 Error Identification（A）：偵測到錯誤要用文字指出哪個欄位、什麼錯。
- 3.3.2 Labels or Instructions（A）：要有標籤或說明。
- 3.3.3 Error Suggestion（AA）：知道怎麼修正時要給建議。
- 3.3.7 Redundant Entry（A）。
- 3.3.8 Accessible Authentication (Minimum)（AA）。

Robust：

- 4.1.2 Name, Role, Value（A）：所有 UI 元件的名稱、角色、狀態與值都要能由程式判讀。
- 4.1.3 Status Messages（AA）：狀態訊息要能在不移動焦點的情況下被輔助科技通知。

整篇的核心其實壓在 4.1.2：它就是自製下拉選單失敗的那一條。

## 版本現況與 WCAG 3.0

WCAG 2.2 是 2024-12-12 的 W3C Recommendation，向下相容 2.1 與 2.0：符合 2.2 的內容必然也符合舊版（唯一的例外是移除的 4.1.1）。WCAG 3.0 目前仍是 Working Draft，結構與 2.x 不同（改用結果導向與分數式的一致性模型，而不是逐條通過或失敗），尚不能當法規與驗收的依據。實務上把 2.2 AA 當作目標，同時保留對 3.0 的觀望即可。

# 無障礙樹與 accessible name

無障礙樹（accessibility tree）是瀏覽器根據 DOM、CSS、ARIA 另外建出來的一棵樹，專門給輔助科技讀。理解這棵樹怎麼長出來，後面所有的「為什麼這樣寫」都會變成可以自己推理的事。

## 無障礙樹怎麼產生

瀏覽器不是把 DOM 原樣交給螢幕閱讀器，而是做三件事。

1. 過濾：決定哪些節點進樹。`display: none`、`visibility: hidden`、`hidden` 屬性、`inert`、`aria-hidden="true"` 的內容，會被拿掉（各自條件不同，下一節整理）。純裝飾、沒有語意的 `div`、`span` 變成 `generic`，通常被輔助科技略過。
2. 決定角色（role）：先看有沒有明確的 `role` 屬性，沒有就用元素的隱含角色，例如 `<button>` 是 `button`、`<a href>` 是 `link`、`<h1>` 是 `heading`、`<nav>` 是 `navigation`。
3. 計算名稱（name）、描述（description）、狀態與值（state、value）：名稱是這個元件「叫什麼」，描述是補充說明，狀態像 `expanded`、`checked`、`invalid`、`disabled`，值像輸入框裡的字。

輔助科技再把這棵樹轉成語音或點字，或提供「用標題跳」「列出所有連結」這類導覽。

用 Chrome 看這棵樹的方法：DevTools 的 Elements 面板，選取任一元素後，在右側的 Accessibility 子面板會顯示該節點的 Computed Properties（Name、Role、State）與它在樹裡的位置；面板上方也有切換「Full-page accessibility tree」的選項。後面的範例都用這個視角驗證。

## 角色、名稱、描述、狀態

一個互動元件要通過 4.1.2，這四樣都要齊：

- 角色：它是什麼。`button`、`link`、`checkbox`、`combobox`、`tab`、`dialog`。
- 名稱：它叫什麼，也是螢幕閱讀器唸出來、語音控制使用者要對著說的那個詞。
- 狀態與值：目前的情況。展開或收合、選中、必填、無效、停用，以及輸入框的值。
- 描述（選用）：補充提示，例如輸入格式、錯誤訊息。

原生元素內建前三樣：`<input type="checkbox" checked>` 自動是 `checkbox`、`checked`；`<button disabled>` 自動是 `disabled`。自製元件要自己用 ARIA 屬性宣告這些，並且自己維護它們隨互動改變。

## accessible name 的計算順序

名稱怎麼決定，有一份規格叫 Accessible Name and Description Computation（accname）。簡化後的來源優先順序如下，越前面越優先，前面有結果就不再往下看：

1. `aria-labelledby`：指向其他元素，用那些元素的文字當名稱（可指到隱藏的元素）。
2. `aria-label`：直接寫在元素上的字串。
3. 原生標籤機制：`<label for>` 或包住的 `<label>`、`<img alt>`、`<fieldset>` 的 `<legend>`、`<table>` 的 `<caption>`、SVG 的 `<title>`。
4. 內容名稱（name from content）：角色允許時，用元素裡的文字內容，`button`、`link`、`heading`、`tab` 都屬於這類。
5. 最後備援：`title` 屬性（tooltip）；輸入框的 `placeholder` 在 Chrome 也會被當備援。

這張優先順序有兩個必須記住的推論。第一，`aria-label` 會直接蓋掉可見的文字內容；第二，`aria-labelledby` 比 `aria-label` 還優先，而且可以引用被隱藏的元素。下面用一張實驗頁驗證：

```html name-lab.html
<!doctype html>
<html lang="zh-Hant">
  <head><meta charset="utf-8" /><title>Accessible name 實驗</title></head>
  <body>
    <h1>Accessible name 實驗</h1>

    <!-- 1. aria-label 蓋掉可見文字 -->
    <button>儲存訂單</button>
    <button aria-label="關閉">儲存訂單</button>

    <!-- 2. aria-labelledby 可串接多個元素，甚至包含 hidden 的 -->
    <button aria-labelledby="t1 t2">x</button>
    <span id="t1">送出</span>
    <span id="t2" hidden>隱藏的字</span>

    <!-- 3. label for 提供輸入框名稱；placeholder 只是備援 -->
    <label for="i1">收件人</label>
    <input id="i1" placeholder="請輸入姓名" />
    <input id="i2" placeholder="只有 placeholder" />

    <!-- 4. 只有圖示的按鈕：沒有名稱，與有名稱的兩種寫法 -->
    <button><svg width="16" height="16"></svg></button>
    <button><svg width="16" height="16"><title>刪除</title></svg></button>
    <button><img src="search.png" alt="搜尋" /></button>

    <!-- 5. fieldset 與 legend 給一組控制項名稱 -->
    <fieldset>
      <legend>付款方式</legend>
      <label><input type="radio" name="pay" />信用卡</label>
    </fieldset>

    <!-- 6. aria-describedby 給描述，aria-invalid 給狀態 -->
    <input aria-label="電話" aria-describedby="h1 h2" aria-invalid="true" />
    <span id="h1">格式：09xx</span>
    <span id="h2">必填</span>
  </body>
</html>
```

在 Chrome 的無障礙樹裡看到的結果：

- `<button aria-label="關閉">儲存訂單</button>` 的名稱是「關閉」，畫面上的「儲存訂單」被完全蓋掉。
- `aria-labelledby="t1 t2"` 的按鈕名稱是「送出 隱藏的字」：兩個元素的文字用空白串接，連 `hidden` 的 `t2` 都被讀進來，雖然畫面上看不到。
- `<label for="i1">` 讓輸入框的名稱是「收件人」；只有 `placeholder` 的輸入框，名稱是「只有 placeholder」（Chrome 把它當備援），但這是脆弱的做法，原因在「表單」一章。
- `<button><svg …></svg></button>` 沒有任何名稱，樹裡只有 `button`；放了 SVG `<title>` 才有名稱「刪除」；圖片用 `alt` 則名稱是「搜尋」。
- `fieldset` 與 `legend` 讓這組控制項成為 `group "付款方式"`，裡面的 radio 名稱是「信用卡」，螢幕閱讀器會唸「付款方式 群組，信用卡 單選」。
- `aria-describedby="h1 h2"` 讓輸入框的 description 變成「格式：09xx 必填」，`aria-invalid="true"` 讓狀態出現 `invalid`。

名稱與描述的差別：名稱回答「這是什麼」，輔助科技在焦點移到元件時一定會唸；描述回答「還有什麼要知道」，通常排在名稱之後，可被使用者關閉。所以輸入格式與錯誤訊息放描述，欄位標籤放名稱。

## 錯、勉強、正確：aria-label 蓋掉可見文字

沿用上面最容易出事的情況：按鈕畫面上寫「儲存訂單」，另一個人為了「給螢幕閱讀器更完整的描述」加了 `aria-label`。

錯：名稱與可見文字完全無關。

```html
<button aria-label="關閉">儲存訂單</button>
```

螢幕閱讀器唸「關閉 按鈕」，使用者以為點了會關掉東西。語音控制使用者（說「點選儲存訂單」）找不到這顆按鈕，因為指令比對的是名稱，而名稱是「關閉」。這違反 2.5.3 Label in Name。

勉強：名稱包含可見文字，但前後加了料。

```html
<button aria-label="儲存訂單到伺服器並關閉視窗">儲存訂單</button>
```

可見文字「儲存訂單」是名稱的一部分，語音控制說「點選儲存訂單」會成功。2.5.3 的要求是名稱必須包含可見標籤的文字（Chrome Lighthouse 的 `label-content-name-mismatch` 規則檢查的就是這件事）。但名稱變長、與畫面不一致，螢幕閱讀器使用者與視覺使用者聽到的、看到的仍然是兩套說法，維護時也容易漂移。

正確：讓可見文字就是名稱，不寫 `aria-label`。

```html
<button type="button">儲存訂單</button>
```

需要補充資訊時，放進描述：

```html
<button type="button" aria-describedby="save-hint">儲存訂單</button>
<p id="save-hint" class="hint">儲存後會同步到伺服器。</p>
```

只有圖示、沒有可見文字的按鈕才需要 `aria-label`（或可見文字加 `.sr-only` 的隱藏文字）：

```html
<button type="button" aria-label="刪除訂單">
  <svg aria-hidden="true" width="16" height="16"><!-- 垃圾桶圖示 --></svg>
</button>
```

這裡 SVG 加 `aria-hidden="true"` 是因為名稱已由 `aria-label` 提供，避免圖示再被唸一次。

## display:none、visibility、aria-hidden 的差別

「看不見」與「聽不到」是兩個獨立的維度，各種隱藏方式落在不同位置。下面是在 Chrome 無障礙樹與 Tab 順序實測的結果：

- `display: none`（含 `hidden` 屬性）：不渲染、不進無障礙樹、不可聚焦。連 `aria-labelledby` 以外的路徑都找不到它。
- `visibility: hidden`：不顯示但保留版面空間；同樣不進無障礙樹、不可聚焦。
- `aria-hidden="true"`：畫面照常顯示，但從無障礙樹拿掉；元素仍然可聚焦。這是它的危險所在：鍵盤使用者 Tab 進一個「聽不到」的按鈕，螢幕閱讀器會沉默或唸出沒有意義的東西。
- `inert`：不可聚焦、不可點擊、不可被選取文字，同時從無障礙樹拿掉（實測把整個 `main` 設成 `inert` 後，樹裡只剩根節點；對 inert 元素呼叫 `focus()` 沒有效果）。
- `.sr-only`（以 `position: absolute; width: 1px; height: 1px; overflow: hidden; clip` 縮到看不見）：畫面看不到，但仍在樹裡、仍可被讀到。要給螢幕閱讀器專用的文字用這個。
- `opacity: 0` 或移到螢幕外：元素仍在樹裡、仍可聚焦，只是人眼看不到，通常是無意的 bug。

```css base.css
/* 只給輔助科技的文字：畫面看不到，仍在無障礙樹裡 */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
  border: 0;
}
```

`aria-labelledby` 能引用隱藏元素是有意設計：不想在畫面上顯示的標籤文字，可以放進 `hidden` 的 `span`，再用 `aria-labelledby` 引用。

{% note warning %}
**aria-hidden 不能用在可聚焦元素上**
`<button aria-hidden="true">` 畫面看得到、Tab 也停得到，但無障礙樹裡沒有這顆按鈕。Lighthouse 會回報 `aria-hidden-focus`。要把一塊互動內容從輔助科技藏起來，同時也要讓它不可聚焦，用 `inert` 或 `hidden`，而不是只靠 `aria-hidden`。
{% endnote %}

# 語意化 HTML 與地標

語意化 HTML 就是用對的元素，讓角色、名稱與鍵盤行為免費到手。這一章看頁面結構（地標、標題）與內容元素（清單、表格、按鈕與連結）各自該怎麼用，對應 1.3.1 Info and Relationships。

## 地標與標題結構

地標（landmark）是頁面的大區塊，螢幕閱讀器可以列出所有地標，讓使用者直接跳過去。對應關係如下：

- `<header>`（`body` 的直接子層）：`banner`。放在 `article`、`section` 裡的 `header` 不是地標。
- `<nav>`：`navigation`。有多個時各自用 `aria-label` 命名，例如「主選單」「頁尾連結」。
- `<main>`：`main`。每頁一個。
- `<aside>`：`complementary`。
- `<footer>`（`body` 的直接子層）：`contentinfo`。
- `<section>`：只有加上名稱（`aria-labelledby` 或 `aria-label`）才是 `region` 地標；沒名稱就只是 `generic`。
- `<form>`：有名稱時才適合當成表單地標。
- `<article>`、`<search>`：各自有 `article`、`search` 角色。

一份頁面骨架，包含 skip link（跳到主要內容）與有名稱的 `nav`：

```html layout.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>待出貨訂單 - OrderDesk</title>
  </head>
  <body>
    <a class="skip-link" href="#main">跳到主要內容</a>

    <header>
      <h1>OrderDesk</h1>
      <nav aria-label="主選單">
        <ul>
          <li><a href="/orders" aria-current="page">訂單</a></li>
          <li><a href="/stock">庫存</a></li>
        </ul>
      </nav>
    </header>

    <main id="main" tabindex="-1">
      <section aria-labelledby="pending-title">
        <h2 id="pending-title">待出貨</h2>
        <article>
          <h3>訂單 #20418</h3>
          <p>Keychron K2 機械鍵盤 × 1</p>
        </article>
      </section>

      <aside aria-label="客服">
        <p>有問題請聯絡客服。</p>
      </aside>

      <form aria-label="搜尋訂單">
        <input type="search" aria-label="關鍵字" />
      </form>
    </main>

    <footer>
      <p>© OrderDesk</p>
    </footer>
  </body>
</html>
```

Chrome 的無障礙樹把這份頁面讀成：`banner`、`navigation "主選單"`、`main`、`region "待出貨"`、`article`、`complementary "客服"`、`form "搜尋訂單"`、`contentinfo`；其中沒有名稱的 `section`（如果有的話）只是 `generic`，`<nav>` 裡的 `aria-current="page"` 讓「訂單」連結帶有「目前頁面」的狀態。

標題（heading）是另一條導覽路線：很多螢幕閱讀器使用者進頁面第一件事是列出標題或用 H 鍵跳標題。所以：

- 一頁一個 `h1`，描述這頁是什麼。
- 標題層級依內容結構遞增，不為了字型大小選 `h3` 或 `h5`。大小用 CSS 控制。
- 不要用 `<b>` 或 `<div class="title">` 假裝標題，否則使用者列標題時整頁是空的。

`aria-current="page"` 是原生元素沒有對應的狀態，是少數「需要 ARIA」的好例子：視覺上用顏色標出目前頁面，那資訊也要進樹。

## 清單、表格、按鈕與連結

每個原生元素都帶著一組預設語意與行為：

- 清單（`ul`、`ol`）：螢幕閱讀器會唸「清單，共 3 項」，讓使用者知道範圍。商品列表、導覽選單都該用清單。
- 表格（`table`）：資料才用表格。要有 `<caption>` 給表格名稱、`<th scope="col">` 或 `scope="row"` 標出標題格，螢幕閱讀器才能在讀每個儲存格時一併報出它的欄標題。版面排版不要用表格。
- 按鈕與連結的分工：會導向另一個 URL 的用 `<a href>`，會在當前頁觸發動作的（送出、開關、刪除）用 `<button type="button">`。兩者的鍵盤行為不同：按鈕 <kbd>Enter</kbd> 與 <kbd>Space</kbd> 都能觸發，連結只有 <kbd>Enter</kbd>。
- 連結的名稱要自己說得清楚：「點這裡」「更多」脫離上下文什麼都不是，螢幕閱讀器的「列出所有連結」功能就是把連結抽出來排在一起。

## lang 與頁面標題

`<html lang="zh-Hant">` 讓螢幕閱讀器選對語音引擎（3.1.1 Language of Page）；中英文混雜時，英文片段可以在元素上標 `lang="en"`。`<title>` 是頁面被載入時螢幕閱讀器第一個唸的東西，也是瀏覽器分頁、歷史紀錄的標題，格式固定為「頁面名稱 - 網站名稱」，不要整站都叫同一個名字。

# ARIA 的使用原則

ARIA（Accessible Rich Internet Applications）是一組可以加在 HTML 上的屬性，用來補充或覆寫無障礙樹裡的角色、名稱、狀態。它只改樹，不改行為：加了 `role="button"` 的 `div`，瀏覽器不會替它補上鍵盤操作與焦點。這個性質決定了它的使用原則。

## 第一條：能用原生就不要用 ARIA

W3C 的 Using ARIA 文件列出四條規則，第一條是優先使用原生 HTML 元素或屬性，原生已經內建你要的語意與行為時，就不要用 ARIA 重做一遍。其餘三條是：不要改變原生語意（除非真的必要）、所有互動式的 ARIA 控制項都必須能用鍵盤操作、不要在可聚焦元素上用 `role="presentation"` 或 `aria-hidden="true"`。W3C 也提到例外：原生元素做不到、設計上限制無法使用、或 HTML 還沒有對應功能時才用 ARIA。

為什麼這麼堅持，用一顆按鈕就能看清楚。

錯：`div` 加 `role="button"`。

```html
<div class="btn" role="button" onclick="deleteOrder()">刪除</div>
```

這行在無障礙樹裡是 `button`，名稱是「刪除」，看起來沒問題。但它還缺：

- 可聚焦：沒有 `tabindex`，Tab 到不了。
- <kbd>Enter</kbd> 與 <kbd>Space</kbd> 觸發：只綁了 `onclick`，鍵盤按下不會產生 click。
- 停用狀態：要自己維護 `aria-disabled` 並手動擋掉點擊。
- 表單行為：不能搭配 `form`、`type="submit"` 與 `disabled` 屬性的自動處理。

勉強：把缺的補回來。

```html
<div class="btn" role="button" tabindex="0"
     onclick="deleteOrder()"
     onkeydown="if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); deleteOrder(); }">
  刪除
</div>
```

現在鍵盤能用了，但你要自己負責：Space 在按下與放開時機（原生按鈕 Space 是在 keyup 觸發）、停用狀態、`:active` 樣式、選取行為、高對比模式下的邊框。而且一個元件就要寫這一大串。

正確：

```html
<button type="button" class="btn" onclick="deleteOrder()">刪除</button>
```

一行，所有行為都是瀏覽器已經測過的版本。外觀要客製化用 CSS：`button` 的 `border`、`background`、`font` 都能完全重置。

原生元素在無障礙上是免費的；ARIA 版本是你手寫的規格實作，每一個遺漏都是缺陷。這就是第一條規則的道理。

## 常見事故

- `aria-label` 蓋掉可見文字：前一章已經示範。
- `role` 亂用，把原生元素的語意改掉：`<h2 role="tab">` 這類做法讓標題從標題導覽中消失；要用 tab 就包一層：`<h2><button role="tab">…</button></h2>`。
- 在不需要的地方重複 role：`<button role="button">`、`<nav role="navigation">`、`<ul role="list">` 都是多餘的。唯一例外是 `<ul>` 的 `list-style: none` 在部分瀏覽器與螢幕閱讀器組合下會被取消清單語意，為保險才補 `role="list"`，這是特例而不是慣例。
- `aria-hidden="true"` 放在可聚焦元素或其祖先：焦點能進去，樹裡卻沒有它。
- 只加 `role`，不加對應的必要屬性與鍵盤行為：`role="tab"` 需要 `aria-selected`，`role="combobox"` 需要 `aria-expanded` 與 `aria-controls`、方向鍵與 <kbd>Esc</kbd> 的處理。
- 錯誤的屬性搭配：`aria-label` 加在沒有角色的 `div` 或 `span` 上，多半不會被讀出（這兩種是 `generic`，名稱被禁止）。
- 預設用 `aria-live` 做所有通知：見「動態內容」一章。

## 真的需要 ARIA 的時候

原生 HTML 做不到的情況才輪到 ARIA。幾個最常用的：

- `aria-expanded`：告訴輔助科技某個按鈕控制的區塊目前展開或收合。`<details>` 與 `popovertarget` 的按鈕會自動帶；自製的展開按鈕要手動維護。
- `aria-current`：目前頁面、目前步驟。
- `aria-describedby`：把提示與錯誤訊息接到欄位上。
- `aria-labelledby`：用畫面上已有的標題當區塊或對話框的名稱。
- `aria-live` 與 `role="status"`、`role="alert"`：動態訊息通知。
- `aria-invalid`、`aria-required`（後者在有 `required` 屬性時多餘）。

自製複合元件（combobox、tabs、tree、menu）需要的屬性組合更多，這時不要自己發明，查 W3C 的 ARIA Authoring Practices Guide（APG）裡對應的 pattern，它給了每種 widget 的角色結構與完整的鍵盤互動規格。例如回到下拉選單：想要完全客製外觀、又要鍵盤與螢幕閱讀器可用，走的是 APG 的「Select-Only Combobox」模式，需要 `role="combobox"`、`aria-expanded`、`aria-controls`、`aria-activedescendant`、方向鍵 / Home / End / <kbd>Esc</kbd> / 字首搜尋的完整處理。這個工作量遠超過 `<select>`，所以取捨很直接：

- 外觀不是硬需求 → 用原生 `<select>`。
- 需要完全客製外觀 → 照 APG 實作並用真的螢幕閱讀器測試，或採用已經做完這些工作的元件庫（例如 Radix、React Aria、Angular CDK 這類 headless 元件）。
- 不要期待：加幾個 ARIA 屬性就會讓 `div` 變成可用的 select。

# 表單

表單是無障礙問題最密集的地方：名稱、說明、錯誤、焦點、自動填入、登入流程，每一項都有對應的成功準則。這一章用一份收件資料表單把它們串起來。

## 收件資料表單：一份完整可跑的範例

下面這份表單送出時做驗證，錯誤顯示三處：欄位旁的文字、欄位本身的狀態、頁首的錯誤摘要，並把焦點移到摘要。

```html checkout.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>填寫收件資料 - OrderDesk</title>
    <style>
      body { font: 1rem/1.6 system-ui, sans-serif; max-width: 32rem; margin: 2rem auto; padding: 0 1rem; color: #1f2937; }
      .field { margin-block: 1rem; }
      label { display: block; font-weight: 600; }
      .hint { color: #4b5563; font-size: 0.875rem; margin: 0; }
      input { width: 100%; box-sizing: border-box; padding: 0.5rem; border: 2px solid #6b7280; border-radius: 4px; font: inherit; }
      input[aria-invalid='true'] { border-color: #b42318; }
      .error { color: #b42318; margin: 0.25rem 0 0; }
      .error::before { content: '錯誤：'; font-weight: 700; }
      .summary { border: 2px solid #b42318; padding: 0.75rem 1rem; margin-block: 1rem; }
      :focus-visible { outline: 3px solid #1d4ed8; outline-offset: 2px; }
      button { min-height: 44px; padding: 0 1.25rem; font: inherit; }
    </style>
  </head>
  <body>
    <main>
      <h1>填寫收件資料</h1>

      <!-- 錯誤摘要：送出失敗時才顯示，並把焦點移進來 -->
      <div id="summary" class="summary" role="alert" tabindex="-1" hidden>
        <h2 id="summary-title">表單有 2 個欄位需要修正</h2>
        <ul id="summary-list"></ul>
      </div>

      <form id="checkout" novalidate>
        <div class="field">
          <label for="name">收件人姓名</label>
          <input id="name" name="name" type="text" autocomplete="name" required
                 aria-describedby="name-hint" />
          <p id="name-hint" class="hint">請填寫與身分證件相同的姓名。</p>
        </div>

        <div class="field">
          <label for="tel">手機號碼</label>
          <input id="tel" name="tel" type="tel" inputmode="numeric" autocomplete="tel" required
                 aria-describedby="tel-hint" />
          <p id="tel-hint" class="hint">格式：0912345678（10 碼，不含連字號）。</p>
        </div>

        <button type="submit">送出訂單</button>
      </form>
    </main>

    <script>
      const form = document.getElementById('checkout');
      const summary = document.getElementById('summary');
      const list = document.getElementById('summary-list');
      const title = document.getElementById('summary-title');

      const rules = {
        name: (v) => (v.trim() ? '' : '請填寫收件人姓名'),
        tel: (v) => (/^09\d{8}$/.test(v) ? '' : '手機號碼需為 09 開頭的 10 碼數字，例如 0912345678'),
      };

      // 設定或清除單一欄位的錯誤：文字、aria-invalid、aria-describedby 一起處理
      function setError(input, message) {
        const hintId = `${input.id}-hint`;
        const errId = `${input.id}-error`;
        let err = document.getElementById(errId);
        if (message) {
          if (!err) {
            err = document.createElement('p');
            err.id = errId;
            err.className = 'error';
            input.insertAdjacentElement('afterend', err);
          }
          err.textContent = message;
          input.setAttribute('aria-invalid', 'true');
          input.setAttribute('aria-describedby', `${hintId} ${errId}`);
        } else {
          err?.remove();
          input.removeAttribute('aria-invalid');
          input.setAttribute('aria-describedby', hintId);
        }
      }

      form.addEventListener('submit', (event) => {
        event.preventDefault();
        const failed = [];
        for (const [id, check] of Object.entries(rules)) {
          const input = form.elements[id];
          const message = check(input.value);
          setError(input, message);
          if (message) failed.push({ input, message });
        }
        if (failed.length === 0) {
          summary.hidden = true;
          alert('已送出');
          return;
        }
        title.textContent = `表單有 ${failed.length} 個欄位需要修正`;
        list.replaceChildren(
          ...failed.map(({ input, message }) => {
            const li = document.createElement('li');
            const a = document.createElement('a');
            a.href = `#${input.id}`;
            a.textContent = message;
            li.append(a);
            return li;
          })
        );
        summary.hidden = false;
        summary.focus();
      });
    </script>
  </body>
</html>
```

不填任何東西直接按「送出訂單」，會看到：

- 焦點移到頁首的錯誤摘要，無障礙樹裡它是 `alert`，帶著 `live="assertive"` 與 `atomic`，內容是標題「表單有 2 個欄位需要修正」與兩個連結。
- 兩個輸入框的狀態都帶 `invalid` 與 `required`，description 是「提示文字 + 錯誤：…」，例如「請填寫與身分證件相同的姓名。 錯誤：請填寫收件人姓名」。
- 按摘要裡的連結（`href="#name"`），焦點直接落到對應的輸入框。

這份範例在 Chrome 的實測結果與上面列的一致。接下來逐項拆開。

## label：名稱的來源

每個輸入控制項都要有名稱（3.3.2 Labels or Instructions；4.1.2 Name, Role, Value）。最穩的做法是可見的 `<label for="id">`，它同時帶來兩個好處：名稱被正確連結，點標籤文字也會聚焦輸入框，擴大點擊範圍。

錯：只用 `placeholder`。

```html
<input type="tel" placeholder="手機號碼" />
```

勉強：用 `aria-label`，視覺上沒有標籤。

```html
<input type="tel" aria-label="手機號碼" placeholder="0912345678" />
```

正確：可見的 `label`，`placeholder` 只當格式範例，甚至不用。

```html
<label for="tel">手機號碼</label>
<input id="tel" type="tel" placeholder="0912345678" />
```

`placeholder` 當標籤的問題：使用者一輸入文字它就消失，要回頭確認欄位是什麼就得清掉資料；預設顏色常常是淺灰，對比不足；部分輔助科技與翻譯工具處理 `placeholder` 的方式不一致。Chrome 把它當名稱的備援，只是備援。

## 錯誤提示：文字、狀態、描述、焦點

一個合格的錯誤處理要做四件事：

1. 指出錯誤並用文字說明（3.3.1 Error Identification）：範例用 `.error` 這段文字，而不只是把邊框變紅。顏色之外還要有文字或圖示（1.4.1 Use of Color）；範例的 `.error::before` 用「錯誤：」前綴補上。
2. 知道怎麼修時給建議（3.3.3 Error Suggestion）：範例是「手機號碼需為 09 開頭的 10 碼數字，例如 0912345678」，而不是「格式錯誤」。
3. 把狀態與文字接到欄位：`aria-invalid="true"` 讓欄位被標為無效，`aria-describedby` 指向錯誤文字，螢幕閱讀器聚焦到欄位時會一起讀出。這一步 Signal Forms 這類框架不會自動做，細節見 {% post_link angular-22-forms Angular 表單篇 %}。
4. 管理焦點：送出失敗後，使用者要知道有錯、並且快速抵達錯誤。常見兩種做法：把焦點移到第一個無效欄位；或像範例把焦點移到錯誤摘要，由摘要裡的連結跳到各欄位。欄位很多時後者更友善，因為使用者先聽到「共幾個錯」。

`role="alert"` 加上 `focus()` 理論上會讓同一段內容被唸兩次。實務上許多設計系統（例如 GOV.UK）仍採這個組合，因為不同的螢幕閱讀器對「只移焦點」與「只用 live region」各有不穩定的情況，兩者都做最保險；如果你測試後發現重複唸令人困擾，擇一即可：移焦點且摘要用 `tabindex="-1"`，是比較可預期的那個。

`aria-invalid` 要在「確實無效」時才出現；沒有錯誤時把屬性整個移除，而不是寫 `aria-invalid="false"`（範例的 `removeAttribute` 就是這個用意）。

## autocomplete、Redundant Entry 與 Accessible Authentication

2.2 在表單上有三條準則互相相關。

1.3.5 Identify Input Purpose（AA）：蒐集使用者個人資料的欄位，要標明用途，做法就是 `autocomplete` 屬性的標準 token。範例的 `autocomplete="name"`、`autocomplete="tel"` 就是；常用的還有 `email`、`street-address`、`postal-code`、`cc-number`、`current-password`、`new-password`、`one-time-code`。有了它，瀏覽器與密碼管理員能自動填入，有動作障礙或認知障礙的使用者不必再逐字輸入。

3.3.7 Redundant Entry（A）：同一個流程裡，已經輸入過或系統提供過的資訊，不要要求使用者再輸入一次。例如結帳時「帳單地址同收件地址」要提供一個勾選或預填，而不是讓使用者重打。例外包括：重填是必要的（例如確認新密碼的兩次輸入）、為了保護內容的安全、之前的資料已經失效。

3.3.8 Accessible Authentication (Minimum)（AA）：登入流程中的任何一個步驟，都不能要求使用者通過認知功能測試（例如記住密碼、解字謎、抄寫文字），除非符合以下之一：提供不依賴認知測試的替代方式、提供輔助機制、測試內容是辨識物件、或測試內容是辨識使用者自己提供的非文字內容。落到實作上最重要的兩條：

- 密碼欄位要允許貼上與密碼管理員自動填入：不要用 `onpaste="return false"`，要正確標 `autocomplete="username"`、`autocomplete="current-password"`。
- 一次性驗證碼欄位標 `autocomplete="one-time-code"`，讓手機可以從簡訊自動帶入。

```html login.html
<form action="/login" method="post">
  <label for="user">電子郵件</label>
  <input id="user" name="user" type="email" autocomplete="username" required />

  <label for="pass">密碼</label>
  <input id="pass" name="pass" type="password" autocomplete="current-password" required />

  <button type="submit">登入</button>
</form>
```

## 原生驗證與自訂驗證的取捨

原生驗證（`required`、`type="email"`、`pattern`）有一個優點：欄位無效時，瀏覽器本身就會把「無效」狀態暴露給輔助科技，不用自己維護 `aria-invalid`。缺點是錯誤氣泡的外觀與措辭難以控制，不同瀏覽器的氣泡對螢幕閱讀器的朗讀行為也不一致。範例採 `novalidate` 關掉原生驗證、自己處理，是因為要做錯誤摘要與一致的訊息；這代表原本瀏覽器替你做的那一份，現在要自己做完整：文字、`aria-invalid`、`aria-describedby`、焦點，四樣缺一不可。

不需要自訂外觀與訊息的小表單，直接用原生驗證是合理的選擇。

# 鍵盤操作與焦點管理

不使用滑鼠的人不只是視障者：行動不便、手腕受傷、使用語音控制或開關裝置（switch device）的人，操作路徑都是以鍵盤為基礎。2.1.1 Keyboard（A）要求所有功能都能用鍵盤操作。這一章講鍵盤的基本契約、焦點樣式、跳過重複區塊、對話框的焦點處理，以及 2.2 新增的指標操作準則。

## 鍵盤的基本契約

使用者對鍵盤有固定的預期，自製元件必須對齊：

- <kbd>Tab</kbd> 與 <kbd>Shift</kbd>+<kbd>Tab</kbd>：在可聚焦元素之間往前、往後移動，順序應該跟視覺閱讀順序一致（2.4.3 Focus Order）。
- <kbd>Enter</kbd>：觸發連結與按鈕；<kbd>Space</kbd>：觸發按鈕、勾選核取方塊。
- 方向鍵：在一組相關控制項（單選按鈕、tab、選單、清單選項）內部移動，這一組在 Tab 順序裡只佔一個停靠點。
- <kbd>Esc</kbd>：關閉對話框、彈出內容、取消選單。

原生元素遵守這些契約，自製元件要用 JavaScript 補。

## tabindex 與焦點順序

`tabindex` 只有三種有意義的用法：

- `tabindex="0"`：讓原本不可聚焦的元素加入 Tab 順序，位置依 DOM 順序。應該只給真的有互動、而且沒有原生元素可用的自訂元件。
- `tabindex="-1"`：元素不在 Tab 順序，但可以用 `element.focus()` 或錨點連結把焦點送進去。範例的 `main id="main" tabindex="-1"`、錯誤摘要 `tabindex="-1"` 就是這種：用來「接住焦點」而不是讓人用 Tab 到。
- 正值（`tabindex="1"`、`2`…）：會改寫整頁的 Tab 順序，使有 `tabindex` 的元素優先。維護成本高、跟視覺順序難以一致，不要用。

焦點順序問題通常來自 DOM 順序與視覺順序脫鉤：用 CSS 的 `order`、`flex-direction: row-reverse`、`grid-area`、絕對定位把視覺順序重排，而 DOM 與 Tab 順序仍是原來的，焦點會「跳來跳去」。解法是讓 DOM 順序就是閱讀順序，視覺重排時用最小限度。

## focus-visible 與焦點樣式

2.4.7 Focus Visible（AA）：鍵盤焦點要看得見。最常見的反模式是為了「好看」把外框拿掉：

```css
/* 錯：把所有焦點指示拿掉，鍵盤使用者不知道自己在哪 */
* { outline: none; }
```

早期的折衷是只在滑鼠點擊時不顯示 outline，需要靠 JavaScript；現在用 `:focus-visible`，瀏覽器依啟發式判斷是否顯示：鍵盤操作造成的焦點會顯示，滑鼠點按鈕通常不顯示，而文字輸入框無論怎麼聚焦都顯示。

```css focus.css
/* 勉強：只用 :focus，滑鼠點擊按鈕也會出現外框 */
button:focus { outline: 3px solid #1d4ed8; }

/* 正確：鍵盤焦點才顯示，並確保對比 */
:focus-visible {
  outline: 3px solid #1d4ed8;
  outline-offset: 2px;
}
```

焦點外框本身也受 1.4.11 Non-text Contrast（3:1）約束：它與相鄰顏色要有至少 3:1 的對比。2.2 還有 AAA 的 2.4.13 Focus Appearance，對焦點指示的面積與對比有更精確的要求；AA 目標下不強制，但「寬度 2px 以上、對比 3:1 以上」是個好起點。

## Focus Not Obscured：黏性頁首不要蓋住焦點

2.4.11 Focus Not Obscured (Minimum)（AA）：當元件取得鍵盤焦點時，不能被「作者建立的內容」完全蓋住。典型的肇因是黏性頁首（`position: sticky` 或 `fixed`）、黏性頁尾、cookie 橫幅：使用者用 Tab 往下走，焦點跑到被頁首遮住的區域，畫面不會捲動到讓焦點露出來。W3C 的 Understanding 文件指出 AA 層級允許「部分被蓋住」，只要不是整個蓋住；AAA 的 2.4.12 Enhanced 則要求完全不被蓋住。

最簡單的修法是 `scroll-padding`：告訴瀏覽器「捲動到目標時，要在邊緣留出這麼多空間」，讓焦點捲動時避開黏性區塊。

```css sticky.css
/* 黏性頁首高約 4rem，焦點與錨點捲動時要預留空間 */
header.site-header {
  position: sticky;
  top: 0;
  height: 4rem;
}

html {
  scroll-padding-top: 5rem;   /* 頁首高度 + 一點空隙 */
  scroll-padding-bottom: 4rem; /* 若有黏性頁尾 */
}
```

使用者自己打開的內容（例如點了才出現的浮層）可以蓋住焦點，只要使用者能在不移動焦點的情況下把它關掉（例如按 <kbd>Esc</kbd>）。會自己彈出的 cookie 橫幅則不行，要改成 modal（使用者必須先處理它）或讓頁面預留空間。

## Skip link：跳過重複區塊

2.4.1 Bypass Blocks（A）：頁首導覽每頁都一樣，鍵盤使用者不該每換一頁就 Tab 二十次才到內容。做法是在 DOM 最前面放一個「跳到主要內容」的連結，平常看不見，取得焦點時才顯示。

```css skip-link.css
.skip-link {
  position: absolute;
  left: 1rem;
  top: 0;
  transform: translateY(-200%); /* 平常移到畫面外 */
  background: #1d4ed8;
  color: #fff;
  padding: 0.5rem 1rem;
  z-index: 100;
}

.skip-link:focus {
  transform: translateY(0.5rem); /* 取得焦點時滑進來 */
}
```

搭配前面 `layout.html` 的 `<a class="skip-link" href="#main">` 與 `<main id="main" tabindex="-1">`。`tabindex="-1"` 的用途是讓 `main` 能真的接住焦點，後續的 Tab 才會從內容區開始，而不是從頁面最上方重來。地標（`main`、`nav`）本身也算一種繞過機制，但不是所有使用者都用螢幕閱讀器的地標導覽，所以 skip link 仍值得做。

## 對話框：showModal、inert 與焦點歸還

對話框是焦點管理的重頭戲。一個合格的 modal 對話框要做到：

1. 打開時，焦點移進對話框內。
2. 對話框外的內容不能被操作（鍵盤、滑鼠、輔助科技都不行）。
3. Tab 在對話框內循環，不會跑到背景頁（但使用者可以離開瀏覽器 UI，所以不算違反 2.1.2）。
4. <kbd>Esc</kbd> 能關閉。
5. 關閉時，焦點回到打開它的那個按鈕。

自己用 `div` 實作要寫一堆 JavaScript，而原生 `<dialog>` 的 `showModal()` 把這五件事全做了：

```html confirm-dialog.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8" />
    <title>訂單列表 - OrderDesk</title>
    <style>
      :focus-visible { outline: 3px solid #1d4ed8; outline-offset: 2px; }
      dialog { border: 1px solid #6b7280; border-radius: 8px; padding: 1.25rem; max-width: 24rem; }
      dialog::backdrop { background: rgb(0 0 0 / 0.5); }
    </style>
  </head>
  <body>
    <main id="app">
      <h1>訂單 #20418</h1>
      <button id="open" type="button">刪除訂單</button>
      <a href="#x">取消訂單說明</a>
    </main>

    <dialog id="dlg" aria-labelledby="dt" aria-describedby="dd">
      <h2 id="dt">確認刪除訂單 #20418？</h2>
      <p id="dd">刪除後無法復原。</p>
      <form method="dialog">
        <!-- 破壞性操作：預設焦點放在較安全的「取消」 -->
        <button value="cancel" autofocus>取消</button>
        <button value="ok">刪除</button>
      </form>
    </dialog>

    <script>
      const dlg = document.getElementById('dlg');
      document.getElementById('open').addEventListener('click', () => dlg.showModal());

      // 關閉時可以從 returnValue 知道使用者按了哪個鈕（按 Esc 關閉時為空字串）
      dlg.addEventListener('close', () => {
        if (dlg.returnValue === 'ok') {
          console.log('執行刪除');
        }
      });
    </script>
  </body>
</html>
```

點「刪除訂單」之後：

- 焦點移到 `autofocus` 的「取消」按鈕；`dlg.matches(':modal')` 為 `true`。
- 無障礙樹變成一個 `dialog`，名稱「確認刪除訂單 #20418？」（來自 `aria-labelledby`）、description 是「刪除後無法復原。」，並標為 `modal`；背景的 `main` 不在樹裡，因為 `showModal()` 讓對話框之外的內容變成 inert。
- 按 <kbd>Esc</kbd>，對話框關閉，`returnValue` 是空字串，`document.activeElement` 回到「刪除訂單」按鈕，這是瀏覽器自動做的焦點歸還。
- `<form method="dialog">` 裡的按鈕按下時，對話框會自己關閉並把按鈕的 `value` 當成 `returnValue`，不用另外寫關閉的程式碼。

### 焦點陷阱事故

「焦點陷阱」（focus trap）有兩種完全相反的事故，都違反 2.1.2 No Keyboard Trap：

- 該擋沒擋：用 `div` 做的 modal，只改了外觀，背景的連結與按鈕仍然可以 Tab 到，鍵盤使用者在不知情下跑到被半透明遮罩蓋住的頁面。
- 不該困卻困住：焦點管理的腳本寫得太死，例如每次 Tab 都 `preventDefault()` 強制回到第一個元素，卻沒有給關閉的鍵盤路徑，使用者永遠出不來。

用 `showModal()` 就是用瀏覽器實作過的版本，不要自己重寫焦點循環。

### 不是對話框，但要讓背景失效：inert

當你不能用 `<dialog>`（例如側邊抽屜、框架給你的浮層元件）又要讓背景失效時，用全域屬性 `inert`：

```js drawer.js
// 打開抽屜：背景設為 inert，焦點移進抽屜
function openDrawer(drawer, pageRoot) {
  pageRoot.inert = true;       // 背景無法聚焦、點擊，也不進無障礙樹
  drawer.hidden = false;
  drawer.querySelector('h2').focus(); // 標題要有 tabindex="-1" 才能接焦點
}

// 關閉：還原背景並把焦點還給觸發按鈕
function closeDrawer(drawer, pageRoot, trigger) {
  pageRoot.inert = false;
  drawer.hidden = true;
  trigger.focus();
}
```

對 `inert` 元素呼叫 `focus()` 沒有效果，實測是這樣；這也是它比「手動給每個元素加 `tabindex="-1"` 再加 `aria-hidden`」可靠的原因。順帶一提，只在 `div role="dialog"` 上寫 `aria-modal="true"` 不會讓背景失效：它只是告訴輔助科技「對話框外的內容是次要的」，對鍵盤與滑鼠沒有阻擋作用，而且各輔助科技對它的處理不一致。

## popover 屬性

Popover API 用 HTML 屬性做非 modal 的彈出內容：下拉選單、tooltip 式說明、通知。

```html popover.html
<button popovertarget="tip">運費說明</button>
<div id="tip" popover>運費依重量計算：5 公斤以下一律 80 元。</div>
```

- `popovertarget` 的按鈕會自動連到 `popover` 元素，按下切換顯示。無障礙樹裡這顆按鈕是 `expandable`，展開時是 `expanded`，不用自己維護 `aria-expanded`。
- 預設 `popover`（等於 `popover="auto"`）有「輕關閉」（light dismiss）：按 <kbd>Esc</kbd> 或點外面會關閉；實測按 <kbd>Esc</kbd> 後 `:popover-open` 不再成立。`popover="manual"` 則不會自動關閉。
- popover 在頂層（top layer）顯示，不受 `z-index` 與 `overflow` 影響。

popover 與 `<dialog>` 的分工：popover 不會讓背景 inert，也不做焦點循環，不是 modal；要使用者非處理不可的確認、錯誤，用 `showModal()`；輔助說明、選單、不需阻擋流程的浮層，用 popover。popover 本身沒有角色（它只是個 `generic` 容器），要當選單、對話框用，仍需要自己加合適的 role 與鍵盤行為（方向鍵、Home、End 等）。

## 指標操作：Dragging Movements 與 Target Size

2.2 新增兩條針對指標（滑鼠、觸控）使用者的準則。

2.5.7 Dragging Movements（AA）：任何用拖曳完成的功能，都必須有可以用單一指標完成、且不需拖曳的替代方式，除非拖曳是必要的。典型例子是列表排序、看板拖卡片、滑桿。解法是額外提供按鈕：

```html reorder.html
<ul id="list">
  <li>
    Keychron K2 機械鍵盤
    <button type="button" aria-label="上移 Keychron K2 機械鍵盤">上移</button>
    <button type="button" aria-label="下移 Keychron K2 機械鍵盤">下移</button>
  </li>
  <li>
    Logitech MX Master 3S
    <button type="button" aria-label="上移 Logitech MX Master 3S">上移</button>
    <button type="button" aria-label="下移 Logitech MX Master 3S">下移</button>
  </li>
</ul>
```

這裡的 `aria-label` 包含可見文字「上移」，同時補足上下文（哪一項），符合 2.5.3 Label in Name。（注意：名稱以可見文字開頭最穩，這裡把「上移」放在最前面。）

2.5.8 Target Size (Minimum)（AA）：指標操作的目標至少 24 × 24 CSS 像素，例外有：

- 間距（Spacing）：目標小於 24px，但以每個目標的中心畫 24px 直徑的圓，圓與其他目標不相交。W3C 的例子是 20 × 20 的按鈕之間留 4px 空隙就可以。
- 等價（Equivalent）：同一頁有另一個符合尺寸的控制項可達成同一功能。
- 行內（Inline）：目標在句子裡、或尺寸受周圍文字行高限制（例如段落中的連結）。
- 使用者代理控制（User agent control）：尺寸由瀏覽器決定、作者沒有修改（例如原生核取方塊的預設大小）。
- 必要（Essential）：特定呈現是必要或法律要求的（例如地圖上密集的圖釘）。

```css target.css
/* 圖示按鈕：視覺可以小，但可點擊範圍至少 24 × 24 */
.icon-btn {
  min-width: 24px;
  min-height: 24px;
  /* 觸控為主的介面建議更大；2.5.5 Enhanced（AAA）的門檻是 44 × 44 */
}
```

範例表單的送出按鈕用了 `min-height: 44px`，那是 AAA 的 2.5.5 Target Size (Enhanced) 的數字，AA 並不要求；但手機上 24px 其實很小，重要的按鈕值得往 44 靠。

# 對比度與視覺呈現

對比度是最容易「用工具直接量」的無障礙需求，也最容易靠直覺猜錯：兩個看起來差不多的灰色，一個過、一個不過。這一章寫出 WCAG 的公式，用 Node 算幾組顏色，再把相關的視覺準則串起來。

## 相對亮度與對比值公式

WCAG 的對比度分兩步算。

第一步：相對亮度（relative luminance）。把 sRGB 的每個 8 位元通道值除以 255 得到 `s`，先做線性化：

- 若 `s ≤ 0.04045`，線性值 = `s / 12.92`
- 否則線性值 = `((s + 0.055) / 1.055) ^ 2.4`

再加權加總：`L = 0.2126 × R + 0.7152 × G + 0.0722 × B`（R、G、B 是線性化之後的值）。綠色權重最大，因為人眼對綠光最敏感。純白 `L = 1`，純黑 `L = 0`。（WCAG 在 2021 年 5 月前把門檻寫成 `0.03928`，兩個數字對結果沒有實際影響。）

第二步：對比值。較亮的那個顏色亮度 `L1`、較暗的 `L2`：

```text
對比值 = (L1 + 0.05) / (L2 + 0.05)
```

`0.05` 代表典型觀看環境的眩光補償。範圍是 1:1（相同顏色）到 21:1（黑白）。

門檻：

- 1.4.3 Contrast (Minimum)（AA）：一般文字至少 4.5:1；大字至少 3:1。大字的定義是 18pt（約 24px）以上，或粗體 14pt（約 18.5px）以上。
- 1.4.11 Non-text Contrast（AA）：UI 元件（輸入框邊框、按鈕邊界、焦點指示）與必要的圖形，與相鄰顏色至少 3:1。
- 計算值不四捨五入：W3C 的說明指出 4.499:1 不符合 4.5:1。
- 例外：停用的元件、純裝飾、logo 與品牌名稱不要求。

手算一個：`#767676` 灰字配白底。`0x76 = 118`，`s = 118/255 ≈ 0.4627`，線性值 `((0.4627 + 0.055)/1.055)^2.4 ≈ 0.1812`；三通道相同，所以 `L ≈ 0.1812`。白底 `L = 1`。對比值 `(1 + 0.05) / (0.1812 + 0.05) ≈ 4.54`。這個灰是「剛好過 4.5:1」的經典色。

## 用 Node 驗證

把上面的公式寫成程式，對幾組常見的顏色驗證：

```js contrast.mjs
// contrast.mjs —— 依 WCAG 2.2 的定義計算相對亮度與對比值
function channel(c8) {
  const s = c8 / 255;
  return s <= 0.04045 ? s / 12.92 : ((s + 0.055) / 1.055) ** 2.4;
}

function luminance(hex) {
  const [r, g, b] = hex
    .replace('#', '')
    .match(/../g)
    .map((h) => channel(parseInt(h, 16)));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}

function ratio(fg, bg) {
  const [l1, l2] = [luminance(fg), luminance(bg)].sort((a, b) => b - a);
  return (l1 + 0.05) / (l2 + 0.05);
}

const pairs = [
  ['#767676', '#ffffff', '內文：經典的「剛好過」灰'],
  ['#777777', '#ffffff', '內文：只差一階的灰'],
  ['#999999', '#ffffff', '常見的淺灰說明文字'],
  ['#ffffff', '#3b82f6', '白字 + 藍底按鈕'],
  ['#ffffff', '#1d4ed8', '白字 + 深藍底按鈕'],
  ['#0b5fff', '#ffffff', '藍色連結'],
  ['#d0d5dd', '#ffffff', '輸入框淺灰邊框（UI 元件）'],
  ['#8a94a6', '#ffffff', '輸入框中灰邊框（UI 元件）'],
  ['#e11d48', '#ffffff', '錯誤紅字'],
  ['#b42318', '#ffffff', '深紅錯誤字'],
];

for (const [fg, bg, label] of pairs) {
  const r = ratio(fg, bg);
  const mark = (t) => (r >= t ? '過' : '不過');
  console.log(
    `${fg} on ${bg}  ${r.toFixed(3)}:1  文字4.5 ${mark(4.5)}  大字/UI 3 ${mark(3)}  ${label}`
  );
}
```

用 `node contrast.mjs` 執行（Node.js 24 實測）會印出：

```text
#767676 on #ffffff  4.542:1  文字4.5 過  大字/UI 3 過  內文：經典的「剛好過」灰
#777777 on #ffffff  4.478:1  文字4.5 不過  大字/UI 3 過  內文：只差一階的灰
#999999 on #ffffff  2.849:1  文字4.5 不過  大字/UI 3 不過  常見的淺灰說明文字
#ffffff on #3b82f6  3.678:1  文字4.5 不過  大字/UI 3 過  白字 + 藍底按鈕
#ffffff on #1d4ed8  6.702:1  文字4.5 過  大字/UI 3 過  白字 + 深藍底按鈕
#0b5fff on #ffffff  5.128:1  文字4.5 過  大字/UI 3 過  藍色連結
#d0d5dd on #ffffff  1.474:1  文字4.5 不過  大字/UI 3 不過  輸入框淺灰邊框（UI 元件）
#8a94a6 on #ffffff  3.058:1  文字4.5 不過  大字/UI 3 過  輸入框中灰邊框（UI 元件）
#e11d48 on #ffffff  4.697:1  文字4.5 過  大字/UI 3 過  錯誤紅字
#b42318 on #ffffff  6.574:1  文字4.5 過  大字/UI 3 過  深紅錯誤字
```

解析：

- `#767676` 是 4.542:1，過；只差一階的 `#777777` 是 4.478:1，不過。肉眼完全分不出差別，門檻卻在它們之間。這就是為什麼要用工具量，不能靠眼睛。
- `#999999` 配白底只有 2.849:1，是設計稿裡最常見的「輔助說明用淺灰」，連大字的 3:1 都沒過。
- 常見的 Tailwind 藍 `#3b82f6` 配白字是 3.678:1：當成大字（至少 18pt）或當成 UI 元件的邊框（3:1）可以，當成一般大小的按鈕文字就不及格；改用 `#1d4ed8`（6.702:1）就過。
- 輸入框淺灰邊框 `#d0d5dd` 只有 1.474:1，使用者在白底上幾乎看不見輸入框的範圍，不符合 1.4.11；改成 `#8a94a6`（3.058:1）才過。純白底的輸入框、沒有邊框的設計，在白底卡片上都有這個風險。
- 錯誤文字 `#e11d48` 4.697:1 剛好過；`#b42318` 6.574:1 餘裕更多，而本篇範例表單用的就是後者。
- 這份腳本只算「兩個不透明顏色」。半透明的文字或背景要先合成成不透明色再算；漸層或圖片上的文字，要取最差的區域。

上線前不必每個顏色都手算：DevTools 的 Elements 面板點色票時會顯示對比值，也有 WebAIM Contrast Checker 這類工具；本篇的腳本是讓你看懂數字從哪來。

## 與顏色、版面相關的準則

1.4.1 Use of Color（A）：不能只靠顏色傳達資訊。表單錯誤只把邊框變紅、圖表只靠色差區分類別、連結只靠顏色與內文區分，都不及格。補救：錯誤加上文字與圖示（範例的「錯誤：」前綴）；連結加底線；圖表加形狀或直接標示。

1.4.10 Reflow（AA）：內容縮放到 400%（等同 320 CSS px 寬的視窗）時，不需要雙向捲動就能閱讀。做法是響應式版面，不鎖死寬度，避免固定寬度的容器與 `overflow-x` 的裁切；資料表與程式碼這類本質上需要二維的內容有例外。

1.4.12 Text Spacing（AA）：使用者用自己的樣式表或擴充功能調大行距（1.5 倍字級）、段落間距（2 倍）、字距（0.12 倍）、詞距（0.16 倍）時，內容不能被切掉或重疊。做法是不要用固定高度的文字容器：

```css text-spacing.css
/* 錯：固定高度，行距變大後文字被切掉 */
.card__title { height: 2.5rem; overflow: hidden; }

/* 正確：用 min-height 與 line-height 讓容器隨內容長高 */
.card__title { min-height: 2.5rem; line-height: 1.5; }
```

1.4.13 Content on Hover or Focus（AA）：只在 hover 或 focus 才出現的內容（tooltip、子選單）要同時符合三件事：可以在不移動焦點的情況下關閉（例如 <kbd>Esc</kbd>）、指標可以移進這塊內容而不會消失（hoverable）、內容會保持顯示直到使用者關閉或失去 hover／focus（persistent）。用 CSS `:hover` 做的小 tooltip 經常違反第二條：滑鼠一往 tooltip 上移就消失了。

# 動態內容、動畫與 aria-live

單頁應用與非同步更新的頁面，有一類問題是「畫面變了，輔助科技不知道」。這一章講怎麼讓狀態訊息被通知到（4.1.3 Status Messages）、路由切換時焦點怎麼處理，以及動畫要尊重使用者的減少動態偏好。

## 狀態訊息與 live region

使用者按下「加入購物車」，畫面角落出現「已加入 1 件」。視覺使用者看到了；螢幕閱讀器使用者的焦點還停在按鈕上，根本不知道發生了什麼。Live region 是解決辦法：告訴輔助科技「這個區域的內容變動時，請通知使用者」。

三個常用寫法：

- `role="status"`：隱含 `aria-live="polite"` 與 `aria-atomic="true"`。有禮貌地等當前朗讀完再通知，用於成功訊息、載入結果、數量更新。
- `role="alert"`：隱含 `aria-live="assertive"` 與 `aria-atomic="true"`。立刻打斷朗讀，只用於緊急的錯誤與警告。（範例表單的錯誤摘要在無障礙樹裡就是 `live="assertive"` 與 `atomic`。）
- `aria-live="polite"` 或 `"assertive"`：直接標在一般元素上，自訂更新行為；`aria-atomic` 決定更新時是整個區域重讀還是只讀變動的部分。

```html cart-status.html
<button id="add" type="button">加入購物車</button>

<!-- live region 必須先存在於 DOM，內容才被當成「變動」通知 -->
<p id="cart-status" role="status"></p>

<script>
  let count = 0;
  document.getElementById('add').addEventListener('click', () => {
    count += 1;
    // 只改文字，不要整個換掉元素
    document.getElementById('cart-status').textContent = `購物車已有 ${count} 件商品`;
  });
</script>
```

幾個容易出事的地方：

- live region 要先在頁面上、通常是空的，之後才寫入文字。如果把整個 `role="status"` 元素連同內容一起新增，不少螢幕閱讀器的組合不會朗讀。
- 不要把整個頁面區塊或會頻繁更新的內容（即時股價、計時器）設成 `aria-live`，使用者會被不斷打斷。
- `assertive` 與 `role="alert"` 會打斷使用者，只留給必須立即處理的狀況；一般成功訊息用 `status`。
- 訊息要夠短、自成一句話；toast 若會在幾秒後自動消失，要考慮讀得完，或提供其他方式再取得該訊息。
- 不同螢幕閱讀器與瀏覽器組合對 live region 的實作並不一致，重要的流程用真的螢幕閱讀器測。

Angular 專案可以用 CDK 的 `LiveAnnouncer` 封裝這件事，見 {% post_link angular-22-production Angular 專業實務篇 %} 的無障礙章。

## 單頁應用的路由切換

傳統多頁網站換頁時，瀏覽器會重新載入、唸出新的 `<title>`、焦點回到頁面頂端。SPA 切換路由時，這些都沒發生：焦點可能還停在已消失的連結上，或留在頁面最上方；螢幕閱讀器完全不知道「換頁了」。常見的補救：

- 路由切換後更新 `document.title`。
- 把焦點移到新頁面的 `h1`（給它 `tabindex="-1"`），或移到 `main`。
- 或用一個 `role="status"` 的 live region 通知「已前往：訂單列表」。

三者做一個就比什麼都不做好；做法與框架整合見前述 Angular 的文章。

## prefers-reduced-motion 與動畫準則

有些使用者因為前庭障礙（vestibular disorder）、偏頭痛或癲癇，大幅度的動畫會讓人暈眩或不適。作業系統有「減少動態效果」的設定，瀏覽器透過 `prefers-reduced-motion` 媒體查詢讓網頁讀取。

```css motion.css
/* 預設：有動畫 */
.hero {
  animation: slide-in 600ms ease-out;
}

/* 使用者要求減少動態：關掉位移與縮放，必要時保留淡入淡出 */
@media (prefers-reduced-motion: reduce) {
  .hero {
    animation: none;
  }
  html {
    scroll-behavior: auto;
  }
}
```

```js motion.js
// 腳本驅動的動畫也要檢查同一個偏好
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)');

function startCarousel() {
  if (reduceMotion.matches) return; // 不自動輪播
  // ... 自動輪播邏輯
}
```

跟動畫相關的準則：

- 2.2.2 Pause, Stop, Hide（A）：自動開始、持續超過 5 秒、而且與其他內容並列呈現的移動、閃爍、捲動內容，使用者必須能暫停、停止或隱藏。自動輪播的橫幅一定要有暫停鈕。
- 2.3.1 Three Flashes or Below Threshold（A）：任何一秒內不得閃爍超過三次，除非低於一般與紅光閃爍的門檻。這條是安全底線，違反可能誘發癲癇。
- 2.3.3 Animation from Interactions（AAA）：由使用者操作觸發的動態動畫，使用者要能關閉，除非動畫對功能是必要的。AAA 不強制，但 `prefers-reduced-motion` 就是它的標準實作方式。

`prefers-reduced-motion: reduce` 不等於「所有動畫都要關」：關的是位移、縮放、視差這類大範圍動態；淡入淡出、顏色漸變多半仍可保留。

# 測試

無障礙測試有三層，缺一層都會漏東西：自動化掃描抓機械可判斷的錯誤、手動的鍵盤檢查抓操作與焦點、真實的螢幕閱讀器抓語意與朗讀體驗。這一章依序走一遍，並把前面學的無障礙樹接到 Playwright 的 `getByRole`。

## 鍵盤走一遍

最便宜、最有效的測試：把滑鼠移開，只用鍵盤把頁面的每個功能做一遍。檢查清單：

- <kbd>Tab</kbd> 從頁首開始往下走，每個互動元素（連結、按鈕、輸入框）都停得到嗎？有沒有該停卻跳過的？有沒有不該停卻停到的（隱藏的元素、`aria-hidden` 的按鈕）？
- 焦點順序與視覺閱讀順序一致嗎？
- 每個停靠點都看得到焦點指示嗎？對比足夠嗎？
- 黏性頁首會不會蓋住焦點？
- skip link 能用嗎？
- <kbd>Enter</kbd>、<kbd>Space</kbd>、方向鍵、<kbd>Esc</kbd> 在自訂元件上都有該有的行為嗎？
- 打開對話框後焦點在裡面嗎？背景 Tab 得到嗎？關閉後焦點回到觸發按鈕嗎？
- 有沒有任何地方焦點進去就出不來（2.1.2）？
- 送出表單出錯時，焦點被帶到錯誤嗎？

本篇開場的 `sort-menu.html` 走到第一步就失敗了：Tab 根本不會停在選單上。

## axe DevTools 與 Lighthouse 的限制

自動化工具是檢查規則，不是檢查體驗。Lighthouse 的 Accessibility 類別與 axe DevTools（瀏覽器擴充套件）背後都是同一個規則引擎 axe-core。它們能可靠抓到：

- 沒有 `alt` 的圖片、沒有名稱的按鈕（`button-name`）與連結。
- 對比度不足（大多數情況）。
- 沒有 `lang`、沒有 `title`。
- 表單控制項沒有 label。
- ARIA 屬性寫錯、必要屬性缺失、`aria-hidden` 元素包含可聚焦內容（`aria-hidden-focus`）。
- 名稱與可見文字不一致（`label-content-name-mismatch`）。
- 重複的 id、缺少地標等結構問題。

把本篇的兩個範例拿來跑 Lighthouse（snapshot 模式）：

- 含有 `name-lab.html` 這些寫法的頁面，會被標出 `button-name`（只有 `<svg>` 的按鈕沒有名稱）與 `label-content-name-mismatch`（`aria-label="關閉"` 的按鈕）；再加一顆 `<button aria-hidden="true">` 還會出現 `aria-hidden-focus`。這是自動化的強項：單一元素上能判定對錯的規則。
- 開場的 `sort-menu.html` 約 93 分（分數會隨 Lighthouse 版本略有差異），唯一的失敗項是沒有 `main` 地標。完全不能用鍵盤與螢幕閱讀器操作的元件，工具看不出來，因為從規則的角度看，一個沒有角色的 `div` 並沒有違反任何東西。

自動化抓不到的，才是無障礙問題的大宗：

- 替代文字寫得對不對（有 `alt` 但內容是「image123」，工具照樣通過）。
- 焦點順序是否合理、焦點是不是被黏性頁首蓋住。
- 自訂元件的鍵盤行為是否完整。
- 標題層級是否傳達內容結構、連結文字是否足夠說明用途。
- 錯誤訊息是否清楚、是否真的被朗讀。
- 動態內容有沒有通知、通知得好不好。
- 整體流程是否可理解。

所以分工是：自動化跑在 CI 上擋回歸（新的 PR 不能引入機械性錯誤）、手動鍵盤檢查跑在每個新元件、螢幕閱讀器測試跑在關鍵流程（登入、結帳）。Playwright 官方文件也寫得很直接：自動化的無障礙測試只能偵測部分常見問題，要搭配手動評估。

## VoiceOver 的基本操作

macOS 內建的螢幕閱讀器是 VoiceOver，用它測 Safari 是 macOS 上最接近真實使用情境的組合（Windows 上常用的是免費的 NVDA 搭配 Chrome 或 Firefox，以及商用的 JAWS）。幾個最小的操作：

- 開關：<kbd>Cmd</kbd>+<kbd>F5</kbd>（有觸控列的機型是連按三次 Touch ID）。
- VO 鍵：預設是 <kbd>Control</kbd>+<kbd>Option</kbd> 同按，下面寫成 VO。
- 下一個項目：VO+<kbd>→</kbd>；上一個：VO+<kbd>←</kbd>；啟動（點擊）：VO+<kbd>Space</kbd>。
- 轉盤（Rotor）：VO+<kbd>U</kbd>，可以列出標題、連結、地標、表單控制項，用左右鍵切換類別，上下鍵選擇——用它就能檢查「只靠標題導覽能不能理解頁面」。
- 跳到下一個標題：VO+<kbd>Cmd</kbd>+<kbd>H</kbd>；下一個連結：VO+<kbd>Cmd</kbd>+<kbd>L</kbd>；下一個表單控制項：VO+<kbd>Cmd</kbd>+<kbd>J</kbd>。
- Safari 預設的 <kbd>Tab</kbd> 只停在表單欄位，要讓它也停在連結與按鈕，需要在 Safari 設定的 Advanced 打開「Press Tab to highlight each item on a webpage」，或用 <kbd>Option</kbd>+<kbd>Tab</kbd>。

測試時關注：每個控制項唸出的名稱、角色、狀態對不對（「刪除，按鈕」「手機號碼，編輯文字，必填，無效資料」）；動態訊息有沒有被唸；對話框打開後是否被朗讀「對話框」與其名稱；轉盤列出的標題與地標是否足以理解頁面結構。各螢幕閱讀器的實際朗讀措辭與行為以其官方文件與你的實測為準。

## Playwright 的 getByRole 就是在查無障礙樹

前面一路用 DevTools 檢查無障礙樹，Playwright 的 `getByRole` 做的是同一件事：它不是用 CSS selector 去比對標籤，而是依角色與 accessible name 在無障礙樹裡查詢，所以能選到什麼，就等於輔助科技看到什麼。這也是為什麼 {% post_link playwright-1-66-e2e Playwright 端對端測試 %} 這篇建議的 locator 優先序把 `getByRole` 排第一：同樣一行定位，既選到元素，也順便驗證了語意。

對本篇的範例，能直接寫成這樣的測試：

```ts tests/a11y.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('checkout 沒有可自動偵測的 WCAG A/AA 違規', async ({ page }) => {
  await page.goto('/checkout.html');
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'])
    .analyze();
  expect(results.violations).toEqual([]);
});

test('送出空白表單後，錯誤摘要取得焦點，欄位有 invalid 與描述', async ({ page }) => {
  await page.goto('/checkout.html');
  await page.getByRole('button', { name: '送出訂單' }).click();

  // role=alert 的錯誤摘要要拿到焦點
  await expect(page.getByRole('alert')).toBeFocused();

  // 欄位用 label 的名稱選取；狀態與描述都是無障礙樹的一部分
  const name = page.getByRole('textbox', { name: '收件人姓名' });
  await expect(name).toHaveAttribute('aria-invalid', 'true');
  await expect(name).toHaveAccessibleDescription(/請填寫收件人姓名/);
});

test('鍵盤可以用 Tab 走到送出按鈕', async ({ page }) => {
  await page.goto('/checkout.html');
  await page.keyboard.press('Tab'); // 姓名
  await page.keyboard.press('Tab'); // 手機
  await page.keyboard.press('Tab'); // 送出
  await expect(page.getByRole('button', { name: '送出訂單' })).toBeFocused();
});
```

- `AxeBuilder` 來自 `@axe-core/playwright`，把 axe-core 掃描整合進 Playwright；`withTags` 限定規則範圍，axe-core 的標籤包含 `wcag2a`、`wcag2aa`、`wcag21a`、`wcag21aa`、`wcag22aa` 等。
- `getByRole('button', { name: '送出訂單' })` 找得到，就代表無障礙樹裡有一個名稱是「送出訂單」的 `button`。如果你把按鈕改成沒有 `role` 的 `div`，這行會直接找不到，測試失敗，這是用語意定位的附帶好處。
- `toHaveAccessibleName()`、`toHaveAccessibleDescription()`、`toHaveRole()`、`toMatchAriaSnapshot()` 是 Playwright 提供的無障礙斷言；`toMatchAriaSnapshot` 以 YAML 描述無障礙樹的片段並比對。
- 鍵盤測試用 `page.keyboard.press('Tab')` 模擬，再用 `toBeFocused()` 驗證焦點。

限制也要知道：`getByRole('button')` 同時選得到 `<button>` 與 `<div role="button">`，所以它能驗證「樹裡是什麼」，卻驗證不了「鍵盤能不能操作」。要抓出 `div role="button"` 缺鍵盤行為的問題，必須再加一段 `Tab` 與 `Enter` 的鍵盤互動測試。這與 axe 不謀而合：機械檢查驗樹的形狀，行為要另外測。

## 怎麼選與不要期待什麼

- 開發時：每做完一個新元件，先用鍵盤走一遍，再看 Elements 面板的 Accessibility 子面板確認角色與名稱。
- 提交前或 CI：Lighthouse CI 或 `@axe-core/playwright` 擋機械性回歸。
- 發版前的關鍵流程：用 VoiceOver 或 NVDA 實際走一遍。
- 條件：預算有限 → 先做鍵盤走一遍與自動化掃描；法規要求 AA、有採購稽核 → 加上專業的無障礙稽核與真人使用者測試。
- 不要期待：Lighthouse 100 分等於無障礙；通過 axe 掃描等於符合 WCAG；加幾個 ARIA 屬性就能讓自製元件可用；`prefers-reduced-motion` 一行 CSS 就能讓動畫全部合格。

# 瀏覽器支援

本篇用到的原生功能，主流瀏覽器的現況如下（版本依 caniuse 資料，細節以 MDN 的相容表為準）。無障礙樹的角色與狀態對應，以及螢幕閱讀器的朗讀行為，是各瀏覽器與輔助科技組合的實作問題，沒有單一的「支援度」可查，請以實測為準。

{% caniuse dialog %}

`<dialog>` 元素：Chrome 37、Edge 79、Firefox 98、Safari 15.4 起完整支援（Chrome 32 至 36、Firefox 53 至 97 曾以旗標預設關閉，不算支援）。`showModal()` 與 `::backdrop`、`form method="dialog"` 都隨元素一起提供。

{% caniuse mdn-html_global_attributes_inert %}

`inert` 全域屬性：Chrome／Edge 102、Firefox 112、Safari 15.5。

{% caniuse mdn-html_global_attributes_popover %}

`popover` 屬性與 `popovertarget`：Chrome／Edge 114、Firefox 125、Safari 17.0。

{% caniuse css-focus-visible %}

`:focus-visible`：Chrome／Edge 86、Safari 15.4；caniuse 的條目標示 Firefox 4（早期以 `-moz-focusring` 形式提供），標準寫法的實際起始版本請以 MDN 相容表為準。Chrome 與 Edge 在 86 之前（67 至 85）曾以旗標預設關閉。

{% caniuse prefers-reduced-motion %}

`prefers-reduced-motion`：Chrome 74、Edge 79、Firefox 63、Safari 10.1；是否生效還取決於作業系統的「減少動態效果」設定。

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/Accessibility %}{% endblockquote %}

{% blockquote W3C WCAG 2.2 https://www.w3.org/TR/WCAG22/ %}{% endblockquote %}

{% blockquote W3C ARIA Authoring Practices Guide https://www.w3.org/WAI/ARIA/apg/ %}{% endblockquote %}

舊瀏覽器的備援：沒有 `inert` 的環境可用 polyfill 或手動對背景設 `aria-hidden` 搭配移除 `tabindex`（較脆弱）；沒有 `<dialog>` 的環境改用 polyfill。目前所有主流瀏覽器的現行版本都已支援上述功能，新專案不需為它們另做備援。

# 專有名詞中英對照

## 為什麼自製下拉選單會擋住使用者

- 無障礙（accessibility，簡寫 a11y）
- 輔助科技（assistive technology，AT）
- 螢幕閱讀器（screen reader）
- 無障礙樹（accessibility tree）
- 角色（role）
- 名稱（name）
- 狀態（state）
- 地標（landmark）

## WCAG 2.2 的結構與新增準則

- 網頁內容無障礙指引（Web Content Accessibility Guidelines，WCAG）
- 成功準則（Success Criterion，SC）
- 可感知（Perceivable）
- 可操作（Operable）
- 可理解（Understandable）
- 穩健（Robust）
- 一致性等級（conformance level）
- 焦點不被遮蔽（Focus Not Obscured）
- 拖曳動作（Dragging Movements）
- 目標尺寸（Target Size）
- 一致的求助（Consistent Help）
- 重複輸入（Redundant Entry）
- 無障礙驗證（Accessible Authentication）
- 解析（Parsing）

## 無障礙樹與 accessible name

- 可存取名稱（accessible name）
- 可存取描述（accessible description）
- 名稱計算（accessible name computation，accname）
- 內容名稱（name from content）
- 可見標籤（Label in Name）
- 螢幕閱讀器專用文字（screen-reader-only text，sr-only）
- 通用容器（generic）
- 不可操作（inert）

## 語意化 HTML 與地標

- 語意化 HTML（semantic HTML）
- 橫幅（banner）
- 導覽（navigation）
- 主要內容（main）
- 補充內容（complementary）
- 內容資訊（contentinfo）
- 區域（region）
- 標題（heading）
- 目前頁面（aria-current）

## ARIA 的使用原則

- 無障礙豐富網際網路應用（Accessible Rich Internet Applications，ARIA）
- ARIA 撰寫實務指引（ARIA Authoring Practices Guide，APG）
- 組合框（combobox）
- 已展開（aria-expanded）
- 無外觀元件庫（headless component library）

## 表單

- 標籤（label）
- 說明（aria-describedby）
- 無效（aria-invalid）
- 輸入用途識別（Identify Input Purpose）
- 自動填入（autocomplete）
- 錯誤識別（Error Identification）
- 錯誤建議（Error Suggestion）
- 認知功能測試（cognitive function test）
- 一次性驗證碼（one-time code）
- 原生驗證（native validation）

## 鍵盤操作與焦點管理

- 鍵盤陷阱（keyboard trap）
- 焦點順序（focus order）
- 焦點可見（Focus Visible）
- 跳過連結（skip link）
- 焦點陷阱（focus trap）
- 彈出內容（popover）
- 輕關閉（light dismiss）
- 頂層（top layer）
- 指標輸入（pointer input）
- 點擊目標（target）

## 對比度與視覺呈現

- 相對亮度（relative luminance）
- 對比值（contrast ratio）
- 大字（large-scale text）
- 非文字對比（Non-text Contrast）
- 不只靠顏色（Use of Color）
- 重排（Reflow）
- 文字間距（Text Spacing）
- 懸停或焦點時的內容（Content on Hover or Focus）

## 動態內容、動畫與 aria-live

- 即時區域（live region）
- 狀態訊息（Status Messages）
- 減少動態效果（reduced motion）
- 前庭障礙（vestibular disorder）
- 暫停、停止、隱藏（Pause, Stop, Hide）

## 測試

- 自動化掃描（automated scanning）
- 規則引擎（rule engine，axe-core）
- 轉盤（Rotor）
- 端對端測試（end-to-end testing）
- 無障礙樹快照（ARIA snapshot）
