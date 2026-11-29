---
title: 'Angular 22.2.7 入門與專案：CLI、Standalone 與 bootstrapApplication'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - TypeScript
date: 2027-01-16 12:00:00
updated: 2027-01-16 12:00:00
---

![](assets/images/banner/angular.png)

Angular 22 系列的第一篇。沿用 TypeScript 7 系列的電商後台 OrderDesk，先看櫃檯頁用手刻 DOM 會在哪裡壞掉，再說明 Angular 22 的組成與選型、CLI 專案長什麼樣子，以及 Standalone 與 NgModule 的差異。接著把 `main.ts` → `bootstrapApplication` → `ApplicationConfig` → `provideRouter` 這條啟動鏈拆開，做出第一個能跑的殼層，並對上常見錯誤。

閱讀順序：痛點 → 框架與選型 → CLI 專案 → Standalone → 啟動鏈（含無 zone.js 預設） → 殼層 → 錯誤與取捨 → 版本與名詞。

<!-- more -->

本系列共八篇：本篇是入門與專案；{% post_link angular-22-components 元件與模板 %} 講 Components 與模板控制流程；{% post_link angular-22-signals 響應式狀態 %} 講 Signals；{% post_link angular-22-di 依賴注入 %} 講 DI；{% post_link angular-22-routing 路由 %}、{% post_link angular-22-forms 表單 %}、{% post_link angular-22-http HTTP 入門 %} 各一篇；{% post_link angular-22-production 專業實務 %} 收測試、SSR 與效能。型別面的 Angular 用法（Signals、模板縮小、Forms）在 {% post_link typescript-7-angular-idioms TypeScript 7 的 Angular 應用篇 %}。本篇假設你讀過 {% post_link typescript-7-foundations TypeScript 7 基礎 %}，會 HTML、CSS 與 JavaScript。

{% note warning %}
**版本鎖定**
本篇鎖定 Angular 22.2.7；TypeScript 取 Angular 22 要求的 6.0.x（不是 7.x，原因在第二章與第八章），RxJS 7.8.2 只在背景出現。套件的 `engines`、`peerDependencies` 與 CLI 範本預設值依 22.2.7；文中 NG／TS 錯誤碼與 Console 行為是編譯期／執行期原文。請在自己專案用 `ng serve`／`ng build` 對照畫面與建置輸出。
{% endnote %}

{% note info %}
**範例的跑法**
有檔名的程式碼區塊都能存成同名檔案。領域模型 `order-model.ts` 不依賴框架，Node.js 24 可以直接 `node` 執行；Angular 檔案與 `.html` 模板請放進 CLI 產生的 workspace，在終端機用 CLI 驗證。模板的雙花括號插值只出現在程式碼圍欄裡，避免 Hexo 的模板引擎在正文把它吃掉。
{% endnote %}

# 為什麼 OrderDesk 後台用手刻 DOM 會痛

一個只有「搜尋、清單、明細、出貨」的櫃檯頁，用純 TypeScript 加 DOM API 手刻，會在哪四個地方開始失控；而框架具體接手的是哪一段。

## OrderDesk 櫃檯頁：一份跑得起來的手刻版本

OrderDesk 櫃檯有一個小畫面：上方搜尋框、中間待處理訂單清單，點一張看出明細，按「標記出貨」後狀態要更新。會 DOM 與 TypeScript 的人，第一版很自然會這樣寫——清單與明細各一個重畫函式，搜尋框一輸入就重畫清單。先用 `tsc` 編譯，再拿靜態伺服器在瀏覽器操作即可。第三張訂單的客戶姓名刻意放了一段 HTML，模擬公開結帳頁「姓名欄客人可以填任何字」。

```html desk-vanilla.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8">
    <title>OrderDesk 櫃檯（手刻版）</title>
  </head>
  <body>
    <h1>OrderDesk 櫃檯</h1>
    <input id="keyword" placeholder="搜尋客戶">
    <ul id="order-list"></ul>
    <div id="order-detail"></div>
    <script src="desk-vanilla.js"></script>
  </body>
</html>
```

```ts desk-vanilla.ts
// desk-vanilla.ts —— OrderDesk 櫃檯頁，純 DOM 手刻版（版本一：清單與明細各自重畫）
interface Order {
  id: string;
  customer: string;
  status: 'placed' | 'shipped';
  total: number;
}

const orders: Order[] = [
  { id: 'A-1001', customer: '王小明', status: 'placed', total: 1280 },
  { id: 'A-1002', customer: '陳怡君', status: 'placed', total: 560 },
  // 公開結帳頁的「姓名」欄位，客人可以填任何字
  { id: 'A-1003', customer: '<img src=x onerror="document.title=\'被注入了\'">', status: 'placed', total: 320 },
];

const list = document.querySelector<HTMLUListElement>('#order-list')!;
const detail = document.querySelector<HTMLDivElement>('#order-detail')!;
const keyword = document.querySelector<HTMLInputElement>('#keyword')!;

function renderList(): void {
  // 整份清單重畫，每個 li 的 click 都要重新綁
  list.innerHTML = orders
    .filter((o) => o.customer.includes(keyword.value))
    .map((o) => `<li data-id="${o.id}">${o.id} ${o.customer}（${o.status}）</li>`)
    .join('');
  list.querySelectorAll('li').forEach((li) =>
    li.addEventListener('click', () => renderDetail(li.dataset['id']!)),
  );
}

function renderDetail(id: string): void {
  const order = orders.find((o) => o.id === id);
  if (!order) return;
  detail.innerHTML = `
    <h2>訂單 ${order.id}</h2>
    <p>${order.customer}，NT$ ${order.total}（${order.status}）</p>
    <button id="ship">標記出貨</button>`;
  detail.querySelector('#ship')!.addEventListener('click', () => {
    order.status = 'shipped';
    renderDetail(id);
    // 忘了呼叫 renderList()：清單那一行還是 placed
  });
}

keyword.addEventListener('input', renderList);
renderList();
```

```bash terminal
tsc desk-vanilla.ts --target es2022 --lib es2022,dom
```

編譯沒有任何型別錯誤（TypeScript 6.0.3，`strict` 預設開啟）。再用任何靜態伺服器把資料夾開在瀏覽器即可。

**解析**

- 頁面一載入，分頁標題就從「OrderDesk 櫃檯（手刻版）」變成「被注入了」。第三筆客戶姓名被 `innerHTML` 當成真的 `<img>` 元素，圖片載入失敗觸發 `onerror`，裡面的程式被執行。清單第三行只剩 `A-1003 （placed）`，客戶姓名整段消失，因為它根本不是文字，是一個空的圖片元素。
- 點第一筆再按「標記出貨」：明細區變成 `王小明，NT$ 1280（shipped）`，可是清單那一行仍然是 `A-1001 王小明（placed）`。狀態只改了一份資料，畫面兩塊各自重畫，其中一塊被漏掉，TypeScript 完全不會警告。
- 接著在搜尋框輸入「王」：清單被過濾成一筆，而且這一筆突然變成 `（shipped）`。畫面是在「剛好又重畫一次」的時候才趕上資料，這種不一致最難在測試時重現。
- 這份檔案的頂層沒有 `import`／`export`，所以它是「腳本」而不是「模組」：兩個這樣的檔案放進同一次 `tsc` 編譯，頂層的 `orders`、`keyword` 會被視為同一個全域範圍，報 `TS2451: Cannot redeclare block-scoped variable`。兩個腳本檔同一次編譯就會撞到這個錯。框架專案的檔案一律是模組，沒有這個問題。

## 四種痛：同步、注入、重畫、結構

上面一份只有六十行的程式，已經踩到手刻方式的四個結構性問題。它們不是「寫得不夠小心」，而是做法本身沒有任何機制保證正確，所以隨功能長大只會更多。

### 同步：同一份事實存在兩處

`orders` 是資料，`#order-list` 與 `#order-detail` 是它的兩份「投影」。每一個會改資料的地方，都要由人記得呼叫所有相關的重畫。出貨按鈕漏掉 `renderList()` 就是這個問題；再多一塊「今日統計」的區塊，所有改資料的地方又都要加一行。要補救通常有兩條路，各有代價：

- 每次都整頁重畫：不會漏，但會碰到下一小節的重畫問題。
- 自己寫一個「訂閱／通知」小機制：本質上是重新發明框架的變更偵測，而且沒有人替你維護。

### 注入：innerHTML 拼字串

只要資料裡有使用者能控制的字串，用範本字串拼 HTML 再塞給 `innerHTML`，就是把「資料」當成「程式」。這裡用 `onerror` 示範的是無害的改標題，真實的攻擊會是讀取登入憑證或呼叫後台 API。這個問題有三種處理層次，順序就是「錯／勉強／正確」：

- 錯：就是上面的寫法，每一個 `${...}` 都是一個洞。
- 勉強：自己寫一個 `escapeHtml`，把 `&`、`<`、`>`、`"`、`'` 換成實體，每個插值都要記得包。

```ts escape-html.ts
// escape-html.ts —— 手刻防線：每個插值都要記得包一次
const escapeHtml = (s: string): string =>
  s.replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' })[c]!);

console.log(escapeHtml('<img src=x onerror="document.title=\'被注入了\'">'));
```

```bash terminal
node escape-html.ts
```

```text
&lt;img src=x onerror=&quot;document.title=&#39;被注入了&#39;&quot;&gt;
```

- 解析：這份輸出是對的，貼進 `innerHTML` 會顯示成文字。但它的弱點是「靠人記得」：下一位同事新增一個欄位、忘了包，洞就回來了；而且 `data-id="${o.id}"` 這種放在屬性裡的位置，跟放在元素內容裡的轉義需求不完全相同。
- 正確：讓模板系統預設就把插值當成文字。Angular 的模板插值（雙花括號）輸出的是文字節點，不是 HTML；要輸出 HTML 必須明確用 `[innerHTML]` 綁定，而且仍會經過內建的清理（sanitization）。這一點本篇最後用同一筆資料驗證過：同樣的 `<img onerror>` 字串，在 Angular 版的畫面上就是一行普通文字，分頁標題不變（第六章會看到）。

### 重畫：整頁重畫把輸入框換掉

要避開「漏同步」，最直覺的修法是版本二：資料改了就整頁重畫，連搜尋框也在 `render()` 裡一起產生。同步問題消失了，換成另一個：

```ts desk-vanilla-v2.ts
// desk-vanilla-v2.ts —— 版本二：為了不漏同步，改成每次都整頁重畫
interface Order {
  id: string;
  customer: string;
  status: 'placed' | 'shipped';
  total: number;
}

const orders: Order[] = [
  { id: 'A-1001', customer: '王小明', status: 'placed', total: 1280 },
  { id: 'A-1002', customer: '陳怡君', status: 'placed', total: 560 },
];

const app = document.querySelector<HTMLDivElement>('#app')!;
let keyword = '';
let selectedId: string | null = null;

function render(): void {
  const rows = orders
    .filter((o) => o.customer.includes(keyword))
    .map((o) => `<li data-id="${o.id}">${o.id} ${o.customer}（${o.status}）</li>`)
    .join('');
  const picked = orders.find((o) => o.id === selectedId);
  app.innerHTML = `
  <input id="keyword" placeholder="搜尋客戶" value="${keyword}">
  <ul id="order-list">${rows}</ul>
  <div id="order-detail">${
    picked
    ? `<h2>訂單 ${picked.id}</h2><p>${picked.customer}（${picked.status}）</p><button id="ship">標記出貨</button>`
    : '<p>請選一張訂單</p>'
  }</div>`;
  // 整頁都是新節點：三種事件全部重綁
  app.querySelector('#keyword')!.addEventListener('input', (e) => {
    keyword = (e.target as HTMLInputElement).value;
    render();
  });
  app.querySelectorAll('li').forEach((li) =>
    li.addEventListener('click', () => {
      selectedId = li.getAttribute('data-id');
      render();
    }),
  );
  app.querySelector('#ship')?.addEventListener('click', () => {
    picked!.status = 'shipped';
    render();
  });
}

render();
```

對應的 `desk-vanilla-v2.html` 只需要把 `#keyword`、`#order-list`、`#order-detail` 三個元素換成一個 `<div id="app"></div>`，script 改成 `desk-vanilla-v2.js`。對版本二做「聚焦搜尋框 → 輸入『王』」：

- 輸入前 `document.activeElement` 是 `#keyword`；輸入後變成 `<body>`，焦點掉了。使用者每打一個字就要重新點一次搜尋框。
- 輸入後的 `#keyword` 與輸入前保存的那個節點不是同一個（嚴格比較為 `false`），舊節點被丟掉、換成新建的。輸入框裡的文字還在，只是因為範本裡把 `keyword` 變數重新塞回 `value="${keyword}"`；這一行同時是另一個注入口，搜尋字串含雙引號就會跳出屬性。
- 同步問題確實消失了：點選、按出貨之後，清單與明細都是 `shipped`。
- 對中文使用者還有一個從機制可推出的後果：輸入框在組字（IME composition）中途被新節點取代，組字狀態會被打斷。櫃檯人員打客戶姓名時，這是會被抱怨的。
- 捲動位置、文字選取範圍、尚未送出的表單輸入，同樣都綁在舊節點上，整頁重畫就一起消失。

這就是手刻的兩難：只重畫該重畫的一塊，會漏同步；整頁重畫，會弄丟狀態。要兩者兼得，你需要一套「只更新有變動的那幾個節點」的機制，也就是框架做的事。

### 結構：沒有人規定這一塊歸誰

最後一種痛通常不會在第一天爆開。兩位同事各寫一半：清單重畫一個叫 `renderList`、另一個叫 `refreshOrders`；事件有人用 `addEventListener`、有人寫 `onclick=`；請求有人用 `fetch`、有人用 `XMLHttpRequest`；路由要用 `location.hash` 還是 `history.pushState` 也沒約定。功能再長大，就變成沒人敢動的一團。這不是 TypeScript 能補的——型別只管「值的形狀」，不管「程式該怎麼組織」。

## 框架接手的是哪一段

把前面四種痛放在一張圖上，就能看出框架接手的位置：你只描述「資料長這樣，畫面就長這樣」（模板），並且在事件處理裡只改資料；從資料到 DOM 的那一段，由框架負責。

{% mermaid graph LR %}
S["狀態<br/>orders、keyword"] --> T["模板<br/>描述畫面"]
T --> F["Angular 執行階段<br/>偵測變動、只更新有差異的節點"]
F --> D["DOM<br/>使用者看到的畫面"]
D -->|"click、input 事件"| H["事件處理<br/>只改狀態，不碰 DOM"]
H --> S

classDef core fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef hand fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
class F core
class H hand
class S,T,D base
{% endmermaid %}

圖中綠色是框架負責的區段，紅色是你要寫的程式。手刻版的所有 bug 都出在「由人記得把資料投影到 DOM」這一格。對照四種痛，框架的答案是：

- 同步：模板是資料的函式，資料變了，框架負責更新相關節點。哪些資料在哪些畫面被讀到，由編譯器與執行階段追蹤（第二章看編譯後的程式）。
- 注入：插值預設輸出文字，輸出 HTML 要明確寫並經過清理。
- 重畫：更新是節點層級，輸入框不會被換掉，焦點與選取範圍都留在原節點。
- 結構：元件（component）是畫面的單位，路由、依賴注入、表單、HTTP 都有官方的一套約定。

這四項對應到本系列的後續各篇，本篇只負責「讓框架先跑起來」：

- 元件的邊界與模板控制流程：{% post_link angular-22-components 元件與模板 %}。
- 資料變動怎麼被追蹤（Signals）：{% post_link angular-22-signals 響應式狀態 %}。
- 服務怎麼共用、怎麼注入：{% post_link angular-22-di 依賴注入 %}。
- 多頁、表單、HTTP：{% post_link angular-22-routing 路由 %}、{% post_link angular-22-forms 表單 %}、{% post_link angular-22-http HTTP 入門 %}。

# Angular 22 是什麼、跑在哪、怎麼選

Angular 22.2.7 由哪些套件組成、瀏覽器裡實際跑的是什麼（不是你寫的模板原文），以及它與 React、純 TypeScript 相比，OrderDesk 為什麼選它。

## 套件地圖：22.2.7 由哪些套件組成

Angular 不是一個套件，而是一組同版本號的套件。下面的版本號與限制來自 22.2.7 各套件的 `package.json`。

- `@angular/core`：元件模型、依賴注入（DI）、Signals、變更偵測。`peerDependencies` 要 `rxjs`（`^6.5.3 || ^7.4.0`），`zone.js`（`~0.15.0 || ~0.16.0`）與 `@angular/compiler` 在 `peerDependenciesMeta` 裡標成可選。
- `@angular/common`：內建 pipe、通用指令，以及 `@angular/common/http` 這個子入口的 `HttpClient`。
- `@angular/platform-browser`：把應用程式放到瀏覽器上的那一層，`bootstrapApplication` 就在這裡。
- `@angular/router`、`@angular/forms`：路由與表單，各自獨立套件，要用才裝。
- `@angular/compiler`：模板編譯器；`@angular/compiler-cli`：包住 TypeScript 的 `ngc`，做建置期的 AOT 編譯，`peerDependencies` 的 TypeScript 範圍是 `>=6.0 <6.1`。
- `@angular/cli`：`ng` 指令與 schematics（產生程式碼的範本）。真正的建置在 `@angular/build`，它同樣要求 TypeScript `>=6.0 <6.1`，依賴裡可以看到 vite、esbuild、rolldown、sass 等；你不需要自己寫 webpack 或 Vite 設定。

Node.js 下限：`@angular/core`、`@angular/cli`、`@angular/build` 的 `engines.node` 都是 `^22.22.3 || ^24.15.0 || >=26.0.0`。Node 24.21.0 符合。

{% mermaid graph TB %}
APP["你的 OrderDesk 程式碼<br/>元件、模板、服務"] --> R["@angular/router<br/>@angular/forms<br/>@angular/common/http"]
R --> C["@angular/core<br/>元件模型、DI、Signals、變更偵測"]
C --> PB["@angular/platform-browser<br/>bootstrapApplication、DOM 渲染"]
PB --> DOM["瀏覽器 DOM"]
CLI["@angular/cli<br/>ng new、ng serve、ng generate"] --> B["@angular/build<br/>建置、開發伺服器、單元測試"]
B --> CC["@angular/compiler-cli<br/>ngc：把模板編成程式碼"]
CC --> TS["TypeScript 6.0.x"]

classDef runtime fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef tool fill:#fff3cd,stroke:#664d03,color:#664d03
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
class R,C,PB runtime
class CLI,B,CC,TS tool
class APP,DOM base
{% endmermaid %}

綠色是會被打包進瀏覽器的執行階段套件，黃色是只在你的電腦與 CI 上跑的工具。這個分界很重要：TypeScript 與編譯器是建置工具，不會出現在使用者的瀏覽器裡。

{% note info %}
**npm 上的 latest 與本系列鎖的版本**
2026-11-29 時`@angular/core` 的 `latest` dist-tag 已經是 22.3.0，本系列鎖的是 22.2.7。要得到與本篇一致的專案，用 `npx @angular/cli@22.2.7 new …`，CLI 的版本會決定它產出的 `package.json` 依賴版本；單純執行 `ng new` 看你裝的 CLI 是哪一版。
{% endnote %}

## 編譯：瀏覽器裡跑的是編譯後的指令

後面很多錯誤訊息，都跟「模板何時被編譯」有關。你寫的 `app.html` 是在瀏覽器裡解析，還是在建置時就被編譯掉？答案是後者。預設做法叫 AOT（Ahead-of-Time compilation，預先編譯）：瀏覽器拿到的不是 HTML 模板字串，而是編譯器產生的 JavaScript 函式。下面是第六章 `OrdersPage` 經 AOT 編譯後的輸出形態（只截元件部分，排版略整理）：

```html src/app/orders/orders-page.html
<h2>待處理訂單</h2>
<ul>
  @for (o of orders; track o.id) {
    <li>{{ o.id }}：{{ o.customer }}（{{ o.status }}），NT${{ total(o) }}</li>
  }
</ul>
```

```js orders-page.js（AOT 編譯輸出，節錄）
const _forTrack0 = ($index, $item) => $item.id;
function OrdersPage_For_4_Template(rf, ctx) {
  if (rf & 1) { // 建立階段：只在第一次建立這個 li 時執行
    i0.ɵɵdomElementStart(0, "li");
    i0.ɵɵtext(1);
    i0.ɵɵdomElementEnd();
  }
  if (rf & 2) { // 更新階段：資料變動時重新執行
    const o_r1 = ctx.$implicit;
    const ctx_r1 = i0.ɵɵnextContext();
    i0.ɵɵadvance();
    i0.ɵɵtextInterpolate4("", o_r1.id, "：", o_r1.customer, "（", o_r1.status, "），NT$ ", ctx_r1.total(o_r1));
  }
}
export class OrdersPage {
  static ɵcmp = i0.ɵɵdefineComponent({
    type: OrdersPage, selectors: [["app-orders-page"]], decls: 5, vars: 0,
    template: function OrdersPage_Template(rf, ctx) {
      if (rf & 1) {
        i0.ɵɵdomElementStart(0, "h2");
        i0.ɵɵtext(1, "待處理訂單");
        i0.ɵɵdomElementEnd();
        i0.ɵɵdomElementStart(2, "ul");
        i0.ɵɵrepeaterCreate(3, OrdersPage_For_4_Template, 2, 4, "li", null, _forTrack0);
        i0.ɵɵdomElementEnd();
      }
      if (rf & 2) {
        i0.ɵɵadvance(3);
        i0.ɵɵrepeater(ctx.orders);
      }
    },
  });
}
```

**解析**

- 模板被編成一個函式，帶一個 `rf`（render flag）參數：`rf & 1` 是建立階段，`rf & 2` 是更新階段。建立階段呼叫 `ɵɵdomElementStart`、`ɵɵtext` 去建立真實 DOM 節點；更新階段只呼叫 `ɵɵtextInterpolate4` 這類函式，把新值寫進已經存在的文字節點。這就是前一章「只更新有差異的節點、輸入框不會被換掉」的實作形態：輸出裡沒有建立一棵虛擬 DOM 再比對，而是直接對真實節點下指令。
- `@for` 變成 `ɵɵrepeaterCreate` 加一個 `_forTrack0` 函式：`track o.id` 就是這個函式回傳的鍵，框架用它判斷清單變動時哪一列是同一列（下一篇細講）。
- 元素帶有指令時（例如第六章 `App` 的 `<a routerLink>`），編譯結果用的是 `ɵɵelementStart`，沒有指令的才是 `ɵɵdomElementStart`；你不需要記，只要知道編譯器會依模板內容挑指令。
- 模板裡的錯誤在 `ngc` 這一步就被抓到：某個元素是不是已知的元件、綁定的屬性存不存在、型別對不對。第七章的 `NG8001`、`NG8002` 就是這一步的產物。這也是為什麼 Angular 的模板能享有型別檢查：模板被編成 TypeScript 可以檢查的形態。
- `strictTemplates` 在 22.2.7 的編譯器裡是「除非明寫 `false` 否則開啟」（`this.options.strictTemplates !== false`），CLI 產生的 `tsconfig.json` 也沒有把它關掉，所以新專案的模板檢查是嚴格模式。

若自訂建置略過 Angular Linker、只把編譯輸出直接打包進瀏覽器，畫面會是空的，Console 常出現下面這段（22.2.7 原文，節錄）：

```text 瀏覽器 Console（自訂建置未跑 Linker）
The injectable '_PlatformLocation' needs to be compiled using the JIT compiler, but '@angular/compiler' is not available.

The injectable is part of a library that has been partially compiled.
However, the Angular Linker has not processed the library such that JIT compilation is used as fallback.
```

換句話說，npm 上的 Angular 套件是「部分編譯」（partially compiled）格式，建置時還要用 Angular Linker 聯成最終形態；CLI 建置會做這一步。所以：用 CLI 建置通常看不到這個錯；若看到了，多半是某個套件沒經過 Linker——常見於自訂建置或第三方函式庫的打包方式。

## 與 React、純 TypeScript 怎麼選

選型要有立場，否則等於沒寫。三種做法放在 OrderDesk 的情境裡：

- 純 TypeScript 加 Vite：頁面少、互動少、沒有跨頁共用狀態的工具頁。例如只有一個「查訂單狀態」的單頁、或內部用的一次性小工具。好處是零框架成本、體積最小；代價是第一章那四種痛都要自己承擔，頁面一多就是在手刻一個框架。
- React：團隊已經熟 React、元件庫與生態系是重點、需要極大的自由度（路由、狀態、表單各選各的）。好處是選擇多、人才多；代價是「選擇多」本身就是成本：路由用哪個、表單用哪個、資料請求用哪個，每個專案都要決定一次，而且要自己維持一致。
- Angular：登入後的多頁後台、清單與明細、大量表單與驗證、API 串接、而且會有多人長期維護。好處是框架給了完整的一套官方約定，路由、DI、表單、HTTP、測試、建置都在同一個版本號底下一起升級；代價是學習曲線陡、初期概念多（模板語法、DI、Signals），而且約定是「強約定」：你不太能選別的做法。

我對 OrderDesk 的判斷是 Angular，理由是這幾個條件同時成立：多頁、表單多、多人、要維護好幾年，這時候「不用每個專案重新討論架構」的價值大於「學習曲線」。如果換一個條件，結論會變：

- 只有一兩頁、一個人維護、不會長大：純 TypeScript。
- 團隊已經是 React 專案、元件庫已經建好：留在 React，不要為了 TypeScript 換框架。Angular 的優勢是約定一致，不是「對 TypeScript 比較友善」；React 加 TypeScript 一樣能寫得很好，見 {% post_link typescript-7-react-idioms TypeScript 7 的 React 應用篇 %}。
- 以內容網站、行銷頁為主、SEO 是核心：Angular 有 SSR（本系列最後一篇 {% post_link angular-22-production 專業實務 %} 談），但這類站台用以靜態輸出為主的工具通常更省事，不要因為「我會 Angular」就硬套。

**不要期待什麼**

- 不要期待 Angular 讓你少學 TypeScript：它的模板與 DI 都建立在 TypeScript 的型別上，型別沒學好只會更痛。
- 不要期待小專案用 Angular 會比較快做完：它的優勢是專案變大之後，不是第一天。
- 不要期待升級是零成本：Angular 有固定節奏的大版本，從 13 到 22 的差異就是這個系列要處理的重點之一；舊專案升級是一項工作，不是點一下按鈕。

**關於 TypeScript 7**

TypeScript 系列寫的是 7.0.2（npm 的 `latest`），但 Angular 22.2.7 的 `@angular/compiler-cli` 與 `@angular/build` 要求 TypeScript `>=6.0 <6.1`，CLI 範本裝的是 `~6.0.2`。原因是 Angular 編譯器要呼叫 TypeScript 的程式化 API，而 TypeScript 7 的原生編譯器把這套 API 搬到了 `typescript/unstable/*` 之下（見 {% post_link typescript-7-foundations TypeScript 7 基礎 %} 的工具鏈一章）。所以在 Angular 專案裡：型別系統的知識（聯合、縮小、泛型）全部通用，但專案實際安裝的 TypeScript 要聽 Angular 的，不要自己升到 7。這個限制是 22.2.7 的事實，之後 Angular 放寬範圍時要重新確認。

## 本系列的路線

本系列從「框架跑起來」到「可以上線」排成八篇，每一篇都沿用 OrderDesk 的同一組概念：

- 本篇：CLI、專案結構、Standalone、啟動鏈、第一個殼層。
- {% post_link angular-22-components 元件與模板 %}：元件、模板語法、`@if`／`@for`、`input()`／`output()`。
- {% post_link angular-22-signals 響應式狀態 %}：`signal`、`computed`、`effect`，以及為什麼它們與無 zone.js 的預設搭得好。
- {% post_link angular-22-di 依賴注入 %}：`inject()`、providers、Injection Context。
- {% post_link angular-22-routing 路由 %}：路由表、懶載入、守衛與 resolve。
- {% post_link angular-22-forms 表單 %}：Signal Forms、Reactive Forms 與驗證。
- {% post_link angular-22-http HTTP 入門 %}：`HttpClient`、錯誤處理與攔截器。
- {% post_link angular-22-production 專業實務 %}：測試、SSR、效能與無障礙。

# 用 CLI 建立 OrderDesk 專案

Angular 22 的專案幾乎都從 `ng new` 起手。下面依 22.2.7 的 `@schematics/angular` 範本，把預設旗標、產出的目錄、每個檔案的角色，以及 `ng serve` 起來後該看的畫面與 DevTools 點一次講清楚，之後各篇都假設你手上有這份 workspace。

## ng new：指令與旗標

CLI 的 `ng new` 本身是兩個 schematic 的組合：先跑 `workspace` 建出工作區（`angular.json`、`package.json`、`tsconfig.json` 與各種編輯器設定），再跑 `application` 建出第一個應用程式（`src/` 底下的東西）。它會問你幾個問題，也能全部用旗標預先回答。依 22.2.7 的 schema，`application` 範本內建的互動提問是：專案名稱、要用哪一種樣式系統（CSS、Tailwind CSS、Sass 兩種、Less）、是否啟用 SSR 與預先渲染。把答案寫進旗標，團隊每個人建出來的專案才會一樣：

```bash terminal
# 固定 CLI 版本，並用旗標回答所有問題（在終端機執行）
npx @angular/cli@22.2.7 new orderdesk-admin \
 --style=css \
 --routing \
 --ssr=false \
 --zoneless \
 --package-manager=npm \
 --skip-git \
 --ai-config=none

cd orderdesk-admin
npm start # 等同 ng serve
```

每個旗標與預設值依 22.2.7 的 schema：

- `--style`：預設 `css`；可選 `scss`、`sass`、`less`、`tailwind`。
- `--routing`：`application` schematic 預設 `true`，所以 `app.routes.ts` 與 `provideRouter` 預設都會有。
- `--ssr`：預設 `false`。本篇不談 SSR，保持關閉。
- `--zoneless`：預設 `true`。寫出來是為了讓指令自己說明，不寫結果一樣（第五章專談）。
- `--standalone`：預設 `true`，所以沒有人需要寫它；要退回 NgModule 專案得明寫 `--standalone=false`。
- `--test-runner`：預設 `vitest`；`karma` 仍可選。
- `--file-name-style-guide`：預設 `2025`，檔名是 `app.ts`；選 `2016` 會是 `app.component.ts`。
- `--skip-git`、`--commit`：預設會 `git init` 並做第一次 commit。本篇的 `--skip-git` 是因為你很可能把它建在已經有 git 的工作目錄底下，這時不想要巢狀的 repo。
- `--skip-install`：預設會自動安裝依賴。
- `--minimal`：產生沒有測試框架的最精簡專案，範本說明寫的是「for learning purposes」；OrderDesk 不用。
- `--strict`：預設 `true`；`ng new` 的 schema 說明是「更嚴格的型別檢查與更嚴格的 bundle budget」。前者會反映在下一節的 `tsconfig.json`（多了幾個嚴格旗標；關掉會寫成 `"strict": false` 並把 `strictTemplates` 設成 `false`），後者反映在 `angular.json` 的 `budgets`。
- `--ai-config`：選項有 `none`、`claude-code`、`cursor`、`gemini-cli`、`open-ai-codex`、`vscode`，會產生給 AI 工具讀的設定檔。指令寫明 `none`，避免互動提問自動帶入 AI 設定。

{% note warning %}
**不要把 Angular 專案建在這個部落格的 repo 裡**
`ng new` 會建立一整個 workspace（`node_modules` 動輒數百 MB）。請放在獨立的資料夾，例如 `~/work/orderdesk-admin`。這個部落格與 Angular 專案各有各的開發伺服器，本站預覽是 4000，Angular 的 `ng serve` 預設是 4200（CLI 範本的 `README` 與 `.vscode/launch.json` 都寫這個網址），兩者不衝突。
{% endnote %}

## 產生的目錄與每個檔案的角色

依範本，建出來的 workspace 如下（`node_modules` 與少數編輯器設定省略）。結構依範本檔名與路徑整理：

```text orderdesk-admin 專案結構
orderdesk-admin/
├─ angular.json          # CLI 的建置、開發伺服器、測試設定
├─ package.json          # 依賴與 npm scripts
├─ tsconfig.json         # 共用的 TypeScript 與 Angular 編譯器設定
├─ tsconfig.app.json     # 應用程式用：types 清空、排除 spec
├─ tsconfig.spec.json    # 測試用：載入 vitest 的全域型別
├─ .prettierrc           # printWidth 100、單引號、html 用 angular parser
├─ .editorconfig、.gitignore、.vscode/（extensions、launch、tasks）
├─ README.md             # CLI 產生的說明（含 ng serve 的 4200）
├─ public/               # 靜態資源（favicon 等），原樣複製到輸出
└─ src/
   ├─ index.html         # 唯一的 HTML：裡面只有 <app-root>
   ├─ main.ts            # 進入點：bootstrapApplication
   ├─ styles.css         # 全域樣式
   └─ app/
      ├─ app.ts          # 根元件 App
      ├─ app.html        # 根元件模板（CLI 預設歡迎頁，要整份換掉）
      ├─ app.css         # 根元件樣式（只作用在這個元件）
      ├─ app.spec.ts     # 根元件的單元測試
      ├─ app.config.ts   # ApplicationConfig：全域 providers
      └─ app.routes.ts   # 路由表（預設是空陣列）
```

**解析**

- 只有一個 HTML 檔，而且 `<body>` 裡只有 `<app-root></app-root>`。範本的 `index.html` 還有 `<base href="/">`（路由要靠它算相對網址）、`<meta name="viewport">`，但 `lang="en"` 與 `<title>` 是範本用專案名稱產生的（`orderdesk-admin` 會變成 `OrderdeskAdmin`），台灣的專案要記得改成 `lang="zh-Hant"` 與有意義的標題。
- 沒有 `app.module.ts`。`standalone` 預設為 `true`，所以只有 `main.ts` 與 `app.config.ts` 兩個小檔負責啟動，第五章拆開。
- `src/app/app.ts` 的類別叫 `App`，不是 `AppComponent`：這是 `fileNameStyleGuide` 預設 `2025` 的結果。舊教學與舊專案常見 `app.component.ts`、`AppComponent`，兩種都是合法的 Angular，只是命名風格不同；風格指南的差異在下面 `ng generate` 一節再看。
- `app.html` 預設是一大段 Angular 歡迎頁，內含 `<style>` 與 Angular 標誌的 SVG，頁尾有 `<router-outlet />`。第六章要把它整份換成 OrderDesk 的殼層。

範本產生的四個核心檔案，這裡先原樣列出來（22.2.7 範本在 `--routing --zoneless` 下的輸出；實際專案的名稱字串會是你取的專案名稱）：

```ts src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

```ts src/app/app.config.ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes)
  ]
};
```

```ts src/app/app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [];
```

```ts src/app/app.ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  imports: [RouterOutlet],
  selector: 'app-root',
  styleUrl: './app.css',
  templateUrl: './app.html',
})
export class App {
  protected readonly title = signal('orderdesk-admin');
}
```

這四個檔案合起來不到三十行。注意 `app.ts` 的 `@Component` 裡沒有 `standalone: true`（它是預設值）、沒有 `changeDetection`（22 的預設值就是 OnPush，第五章講）、沒有 `NgModule`。`app.routes.ts` 預設是空陣列，所以剛建好的專案沒有任何頁面，只有歡迎頁與一個空的 `<router-outlet />`。

## 設定檔：angular.json 與 tsconfig 三份

CLI 有兩種設定：給 CLI 自己的 `angular.json`，與給 TypeScript／Angular 編譯器的 `tsconfig` 系列。

### angular.json：誰負責建置、開發、測試

下面是我依 `application` schematic 的原始碼組出來的專案設定（key 名稱與值對得上原始碼；實際檔案另外還有 `$schema`、`cli`、`newProjectRoot`、`prefix`、`schematics` 等欄位，這裡省略）：

```json angular.json（依範本原始碼組出的示意，節錄）
{
  "projects": {
    "orderdesk-admin": {
      "architect": {
        "build": {
          "builder": "@angular/build:application",
          "options": {
            "browser": "src/main.ts",
            "tsConfig": "tsconfig.app.json",
            "assets": [{ "glob": "**/*", "input": "public" }],
            "styles": ["src/styles.css"]
          },
          "configurations": {
            "production": {
              "budgets": [
                { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
                { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
              ],
              "outputHashing": "all"
            },
            "development": { "optimization": false, "extractLicenses": false, "sourceMap": true }
          },
          "defaultConfiguration": "production"
        },
        "serve": {
          "builder": "@angular/build:dev-server",
          "configurations": {
            "production": { "buildTarget": "orderdesk-admin:build:production" },
            "development": { "buildTarget": "orderdesk-admin:build:development" }
          },
          "defaultConfiguration": "development"
        },
        "test": { "builder": "@angular/build:unit-test" }
      }
    }
  }
}
```

**解析**

- `build` 的 `builder` 是 `@angular/build:application`，入口 `browser` 指向 `src/main.ts`。換句話說 CLI 從 `main.ts` 開始追所有 import，連 `app.routes.ts` 裡 `import()` 的懶載入元件一起打包成獨立的 chunk。
- `polyfills` 這一欄**不存在**。只有在你選了非 zoneless 的專案，範本才會加 `"polyfills": ["zone.js"]`（原始碼寫的是 `options.zoneless ? undefined : ['zone.js']`）。零行 polyfills 就是 zoneless 預設在設定檔上的樣子。
- `production` 的 `budgets` 是 `--strict` 的效果：初始 bundle 超過 500 kB 警告、超過 1 MB 建置失敗；單一元件的樣式超過 4 kB 警告、8 kB 失敗。關掉 `strict` 則放寬為 2 MB／5 MB 與 6 kB／10 kB。建置失敗不是 bug，是預算在保護你。
- `serve` 的預設設定是 `development`，所以 `ng serve` 跑的是不最佳化、有 source map 的版本；`ng build` 沒指定設定時用 `production`。
- `test` 的 builder 是 `@angular/build:unit-test`，`testRunner` 為 `vitest` 時 options 是空物件；選 `karma` 才會多一個 `runner: 'karma'`。

### tsconfig：三份各管什麼

```json tsconfig.json（22.2.7 範本，註解省略）
{
  "compileOnSave": false,
  "compilerOptions": {
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "experimentalDecorators": true,
    "importHelpers": true,
    "target": "ES2022",
    "module": "preserve"
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true
  },
  "files": []
}
```

```json tsconfig.app.json（22.2.7 範本，註解省略）
{
  "extends": "./tsconfig.json",
  "compilerOptions": { "types": [] },
  "include": ["src/**/*.ts"],
  "exclude": ["src/**/*.spec.ts"]
}
```

**解析**

- 這份 `tsconfig.json` 沒有寫 `"strict": true`，卻不是不嚴格：TypeScript 6.0 起 `strict` 預設就是 `true`。在沒有明寫 `strict` 的 tsconfig 下，`function f(x) {…}` 與 `const y: string = null` 會分別得到 `TS7006`（隱含 `any`）與 `TS2322`（`null` 不能給 `string`），兩個都是 strict 才有的錯。範本只額外加了四個 strict 家族之外的嚴格旗標：`noImplicitOverride`、`noPropertyAccessFromIndexSignature`（索引簽名只能用方括號取值，所以第一章的程式寫成 `li.dataset['id']`）、`noImplicitReturns`、`noFallthroughCasesInSwitch`。關掉 `--strict` 才會變成 `"strict": false`。
- `"experimentalDecorators": true`：`@Component` 這類裝飾器在 Angular 的編譯流程裡仍然走舊版裝飾器語意，這個設定不要拿掉。
- `"module": "preserve"`、`"target": "ES2022"`：TypeScript 不負責轉成舊語法，輸出交給 `@angular/build` 處理；`isolatedModules` 保證每個檔案能被獨立轉譯，與 esbuild／Vite 系的工具相容。
- `angularCompilerOptions` 是給 `ngc` 的：`strictInjectionParameters` 讓 DI 找不到型別時在編譯期報錯；`strictInputAccessModifiers` 讓輸入綁定時也要遵守 `private`、`protected`、`readonly` 這些存取修飾詞。`strictTemplates` 沒寫，所以走預設的「開」。
- `tsconfig.app.json` 的 `"types": []` 表示不自動載入 `@types/*`，要用哪些全域型別必須明寫；`include` 只含 `src/**/*.ts`，並排除 `*.spec.ts`。測試設定另外放在 `tsconfig.spec.json`，`testRunner` 是 `vitest` 時它的 `types` 是 `["vitest/globals"]`。

## ng serve、ng build 與 ng generate

### 開發伺服器的觀察點

`npm start`（等於 `ng serve`）啟動後，依 CLI 範本，你在畫面與 DevTools 上該看到這些東西。請在自己專案用 `ng serve` 對照：

- 終端機：會印出建置的 chunk 清單與本機網址；預設網址是 `http://localhost:4200/`，改程式碼存檔後會自動重建；要換埠用 `--port` 指定。
- 瀏覽器：剛建好的專案顯示 Angular 歡迎頁；歡迎頁內容就是範本 `app.html`，標題是 `Hello, orderdesk-admin`（範本的 `<h1>` 是 `Hello, ` 接上 `title()` 的值），這個字串後面測試會用到。
- DevTools 的 Elements：`<app-root>` 帶有 `ng-version="22.2.7"`——確認載入版本最快的方法。
- DevTools 的 Network：開發伺服器預設不壓縮、不做 tree-shaking 的最佳化（`development` 設定 `optimization: false`），所以 chunk 會比 `ng build` 大很多；看 bundle 大小要用 `ng build`。
- 終端機的建置錯誤與瀏覽器的 overlay 會同時出現，兩邊內容相同；模板錯誤（第七章）會直接標到 `app.html` 的行與欄。

### ng generate 與 2025 命名風格

CLI 的另一個日常指令是 `ng generate`（縮寫 `ng g`），它跑 schematic 產生程式碼。例如：

```bash terminal
# 產生 OrdersPage 元件（目錄 src/app/orders/）
ng generate component orders/orders-page
```

依 22.2.7 的 `component` schematic 範本，預設會產生：

- `orders-page.ts`：類別名 `OrdersPage`，沒有 `.component` 後綴。
- `orders-page.html`、`orders-page.css`：模板與樣式（`--inline-template`、`--inline-style` 可改成內嵌在 `.ts` 裡）。
- `orders-page.spec.ts`：測試，`--skip-tests` 可略過。

產生的 `@Component` 長這樣：

```ts src/app/orders/orders-page.ts（component schematic 的範本，--standalone 預設為 true）
import { Component } from '@angular/core';

@Component({
  imports: [],
  selector: 'app-orders-page',
  styleUrl: './orders-page.css',
  templateUrl: './orders-page.html',
})
export class OrdersPage {
}
```

**解析**

- 沒有 `standalone: true`（預設值）、`imports: []` 是空陣列等你填、沒有 `changeDetection`。`component` schematic 有 `--change-detection` 選項，可選 `Eager` 或 `OnPush`，預設是 `OnPush`；範本的邏輯是「只有選的不是 OnPush 才寫出 `changeDetection: ChangeDetectionStrategy.…`」，所以預設產生的元件沒有這一行。
- `selector` 前綴是 `app-`，來自 `angular.json` 的 `prefix`，建專案時可用 `--prefix` 改；OrderDesk 之後若有多個應用，用 `od-` 之類的前綴能避免撞名。
- 檔名風格：`2025` 是 `orders-page.ts`／`OrdersPage`，`2016` 是 `orders-page.component.ts`／`OrdersPageComponent`。舊專案升級過來時，兩種風格會並存；不要為了統一而大規模改名，除非團隊有理由。
- `--skip-import`、`--module`、`--export`、`--standalone=false` 這些選項是給 NgModule 專案用的：`standalone` 是 `false` 時，範本會在元件裡寫出 `standalone: false`，並把它加進最近的 NgModule 的 `declarations`。對新專案你用不到。

# Standalone 預設與 NgModule 對照

模板裡寫了一個自訂標籤，Angular 的編譯器憑什麼知道它是哪個元件；NgModule 與 Standalone 是兩種不同的答案，差在「範圍（scope）」由誰宣告，以及全域服務、延遲載入、啟動方式各自怎麼對應。

## 編譯器要回答的問題：模板裡的標籤是誰

模板裡寫 `<app-order-badge>`，在瀏覽器眼中只是一個不認識的自訂元素。Angular 的編譯器（上一章的 `ngc`）在建置時必須回答兩件事：這個標籤是不是某個元件的 `selector`、而那個元件在「這個模板所在的元件」看得到的範圍內嗎。看不到就報 `NG8001`（第七章）。這個「看得到的範圍」就是 scope，Angular 有兩種決定它的方式：

- NgModule：範圍由「模組」決定。元件被宣告（`declarations`）在某個模組裡，同一個模組裡的所有元件共用這個模組匯入（`imports`）的東西。
- Standalone：範圍由「元件自己」決定。元件在自己的 `imports` 陣列裡列出模板會用到的元件、指令與 pipe，不屬於任何模組。

先看 Standalone 的寫法，因為它是 Angular 22 新專案的預設。下面兩個元件編譯期可通過（`strictTemplates` 在預設值下是開的）：`OrderBadge` 是一個顯示訂單狀態的小標籤，`OrdersSummary` 用它。`input.required<…>()` 是「從父層接資料」的新寫法，下一篇細講，這裡只要知道 `status="placed"` 會把字串傳進去，而且型別會被檢查。

```ts src/app/orders/order-badge.ts
import { Component, input } from '@angular/core';
import type { OrderStatus } from './order-model';

@Component({
  selector: 'app-order-badge',
  template: `<span class="badge">{{ status() }}</span>`,
})
export class OrderBadge {
  readonly status = input.required<OrderStatus>();
}
```

```ts src/app/orders/orders-summary.ts
import { Component } from '@angular/core';
import { OrderBadge } from './order-badge';

@Component({
  selector: 'app-orders-summary',
  imports: [OrderBadge], // 模板會用到 <app-order-badge>，所以列在這裡
  template: `
    <p>
      A-1001
      <app-order-badge status="placed" />
    </p>
  `,
})
export class OrdersSummary {}
```

**解析**

- `OrderBadge` 沒有 `standalone: true`，也沒有任何地方宣告它屬於誰：元件預設就是 standalone。它要被別人用，只需要 `export` 這個類別。
- `OrdersSummary` 的 `imports: [OrderBadge]` 就是它的範圍清單：模板用得到什麼，這裡就有什麼。想知道一個元件的模板「能用哪些東西」，看它檔頭的 `imports` 就夠了，不必去翻某個模組。
- 這份範圍清單是編譯期的：`ngc` 檢查模板裡每個標籤、指令、pipe 是否在 `imports` 裡；`ɵɵdefineComponent` 的輸出裡也會看到 `dependencies: [RouterOutlet, RouterLink, RouterLinkActive]` 這種欄位（上一章 `App` 的編譯結果），那就是這份清單被帶到執行階段的樣子。
- `import type { OrderStatus }` 只引入型別，編譯後會被完全刪掉；這是 TypeScript 的 `isolatedModules` 設定要求的寫法。

## NgModule 的寫法：範圍由模組決定

Angular 2 到 14 之間，所有元件都得用 NgModule 組織。同一個 `OrderBadge` 在舊制下是這樣：元件要標 `standalone: false`，宣告進某個模組，要給別的模組用還得 `exports`。以下四個檔案是我為了對照寫的，同樣可通過編譯：

```ts src/legacy/legacy-order-badge.ts
import { Component, input } from '@angular/core';
import type { OrderStatus } from '../app/orders/order-model';

@Component({
  selector: 'app-legacy-badge',
  standalone: false, // 22 的預設是 standalone，要走舊制得明寫
  template: `<span class="badge">{{ status() }}</span>`,
})
export class LegacyOrderBadge {
  readonly status = input.required<OrderStatus>();
}
```

```ts src/legacy/orders.module.ts
import { NgModule } from '@angular/core';
import { LegacyOrderBadge } from './legacy-order-badge';

@NgModule({
  declarations: [LegacyOrderBadge], // 這個元件「屬於」這個模組
  exports: [LegacyOrderBadge], // 別的模組匯入 OrdersModule 時，才看得到它
})
export class OrdersModule {}
```

```ts src/legacy/legacy-root.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-legacy-root',
  standalone: false,
  template: `<app-legacy-badge status="placed" />`,
})
export class LegacyRoot {}
```

```ts src/legacy/app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule, platformBrowser } from '@angular/platform-browser';
import { LegacyRoot } from './legacy-root';
import { OrdersModule } from './orders.module';

@NgModule({
  declarations: [LegacyRoot],
  imports: [BrowserModule, OrdersModule], // LegacyRoot 的範圍 = AppModule 匯入的東西
  bootstrap: [LegacyRoot],
})
export class AppModule {}

// 舊制的啟動：啟動的是「模組」，不是元件
platformBrowser().bootstrapModule(AppModule).catch((err) => console.error(err));
```

**解析**

- 舊制有三份清單，缺一不可：`declarations`（我屬於哪個模組）、`imports`（我匯入誰的 `exports`）、`exports`（我讓誰看得到）。`LegacyRoot` 的模板能用 `<app-legacy-badge>`，是因為 `AppModule` 匯入了 `OrdersModule`，而 `OrdersModule` 有 `exports` 它。範圍是「模組」，不是「元件」。
- 一個非 standalone 的元件只能被宣告在**一個**模組。若把 `LegacyOrderBadge` 同時宣告進第二個模組，編譯期報 `NG6007: The Component 'LegacyOrderBadge' is declared by more than one NgModule`，並指出兩個宣告的位置。
- 全域服務的來源也在模組：`imports: [RouterModule.forRoot(routes)]` 這種 `forRoot()` 靜態方法，是用模組當載體把服務塞進注入器。Standalone 版把同一件事換成 `providers: [provideRouter(routes)]`（下一章）。
- 啟動的入口是 `platformBrowser().bootstrapModule(AppModule)`（`@angular/platform-browser` 的匯出）。`@angular/platform-browser-dynamic` 這個套件在 22.2.7 仍可從 npm 取得，舊教學的 `platformBrowserDynamic()` 還能找到，但新專案不需要它。
- 舊制並沒有被移除：`NgModule`、`standalone: false` 在 22.2.7 都還能正常編譯，CLI 的 `component` schematic 也還保留 `--standalone=false`、`--module`、`--export` 這些選項。

## 兩邊並排：宣告、匯入、providers 各由誰管

把兩邊放在同一張圖上，最大的差異是「範圍的單位」：舊制的單位是模組（一群元件共用同一份範圍），新制的單位是元件（每個元件有自己的範圍）。

{% mermaid graph LR %}
subgraph OLD["舊：NgModule 主線"]
M["AppModule<br/>declarations、imports、bootstrap"] --> C1["LegacyRoot"]
M --> OM["OrdersModule<br/>declarations、exports"]
OM --> C2["LegacyOrderBadge"]
end
subgraph NEW["新：Standalone 主線"]
S1["OrdersSummary<br/>imports: OrderBadge"] --> S2["OrderBadge"]
end

classDef old fill:#f8d7da,stroke:#842029,color:#842029
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class M,C1,OM,C2 old
class S1,S2 good
{% endmermaid %}

並排整理成六點，每一點都是「舊制怎麼做 → 新制怎麼做」：

- 元件登記：`declarations` 陣列 → 元件自己的 `imports`。
- 讓別人用我：`exports` 陣列 → 直接 `export` 類別，由使用方 `imports` 它。
- 全域服務：`RouterModule.forRoot()`、`HttpClientModule` 這類模組 → `provideRouter()`、`provideHttpClient()` 這類函式，放在 `ApplicationConfig.providers`。
- 延遲載入：`loadChildren` 載入一個 NgModule → `loadComponent` 載入一個元件（或 `loadChildren` 載入一個路由陣列）。
- 啟動：`platformBrowser().bootstrapModule(AppModule)` → `bootstrapApplication(App, appConfig)`。
- 心智模型：元件加模組兩層概念 → 只有元件一層。

**錯／勉強／正確**：同一個需求「`OrdersSummary` 要用 `OrderBadge`」，在 Standalone 底下三種做法。

- 錯：模板用了 `<app-order-badge>`，`imports` 卻是空陣列。編譯期報 `NG8001: 'app-order-badge' is not a known element`，錯誤訊息的第一條提示就是「verify that it is included in the '@Component.imports' of this component」。
- 勉強：把所有元件塞進一個巨大的共用匯入清單（常見做法是仿舊制的 `SharedModule`，做一個 `shared.ts` 匯出一個陣列，每個元件都 `imports: [...SHARED]`）。編譯能過，但範圍被放大成「全部」，你看不出某個元件實際用了什麼，也失去 tree-shaking 的機會，等於把舊制的缺點搬進新制。
- 正確：每個元件只 `imports` 自己模板用到的，像 `OrdersSummary` 那樣。

## 混用：兩個方向都合法

升級舊專案或接第三方函式庫時，兩制會同時存在。兩個方向都能編譯：

```ts src/legacy/legacy-page.ts
import { Component } from '@angular/core';
import { OrdersModule } from './orders.module';

// 方向一：standalone 元件把舊 NgModule 直接放進 imports，就能用它 export 的元件
@Component({
  selector: 'app-legacy-page',
  imports: [OrdersModule],
  template: `<app-legacy-badge status="shipped" />`,
})
export class LegacyPage {}
```

```ts src/legacy/mixed.module.ts
import { NgModule } from '@angular/core';
import { OrderBadge } from '../app/orders/order-badge';

// 方向二：NgModule 的 imports（不是 declarations）可以放 standalone 元件，並再 export 出去
@NgModule({
  imports: [OrderBadge],
  exports: [OrderBadge],
})
export class MixedModule {}
```

**解析**

- 方向一就是第三方函式庫「還是 NgModule 發佈」時的常態：你不需要把自己的專案改回模組，只要在需要它的 standalone 元件的 `imports` 裡放那個模組。
- 方向二是漸進遷移的用法：舊模組可以先匯入新的 standalone 元件，兩邊一起活著。
- 但有兩條界線不能越過，編譯期訊息分別是：把 standalone 元件放進 `declarations`，會得到 `NG6008: Component OrderBadge is standalone, and cannot be declared in an NgModule. Did you mean to import it instead?`；把非 standalone 的 `LegacyOrderBadge` 直接放進元件的 `imports`，會得到 `NG2011: The component 'LegacyOrderBadge' appears in 'imports', but is not standalone and cannot be imported directly.`，並附一行提示「It can be imported using its 'OrdersModule' NgModule instead」，也就是改成匯入它所屬的模組。
- 全域服務的接法：舊模組如果提供了你需要的 providers，用 `importProvidersFrom(ThatModule)`（`@angular/core` 的匯出，22.2.7 的型別說明也示範了它可以放在 `providers`、也可以放在某個 route 的 `providers`）放進 `ApplicationConfig.providers`。

# 啟動鏈：main.ts、ApplicationConfig 與 provideRouter

瀏覽器載入打包後的程式之後，Angular 從 `main.ts` 的 `bootstrapApplication` 走到畫面上。這條鏈上的 `providers` 決定全域能注入什麼；新專案預設不載入 zone.js，又搭配 OnPush 預設，舊教學裡「改欄位畫面就會動」的直覺會失效。

## main.ts 與 bootstrapApplication

`main.ts` 是整個應用程式的進入點，上一章已經貼過範本原文：它只做一件事，把根元件 `App` 與全域設定 `appConfig` 交給 `bootstrapApplication`。依 22.2.7 的型別宣告，這個函式的簽名是：

- `bootstrapApplication(rootComponent: Type<unknown>, options?: ApplicationConfig, context?: BootstrapContext): Promise<ApplicationRef>`。
- 第一個參數必須是 standalone 元件（NgModule 的啟動是另一條路，見上一章）。
- 回傳的是 `Promise<ApplicationRef>`，所以 `.catch()` 接的是「啟動失敗」。

想看啟動完成的證據，可以把 `.then()` 補上，印出 `ApplicationRef` 管理的根元件：

```ts src/main.ts（加上 then 觀察啟動完成）
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .then((appRef) => console.log('啟動完成：', appRef.componentTypes.map((t) => t.name)))
  .catch((err) => console.error(err));
```

執行後 Console 會出現：

```text 瀏覽器 Console
Angular is running in development mode.
啟動完成： ["_App"]
```

**解析**

- 第一行是 Angular 在開發模式（`ngDevMode` 開啟）的提示；`ng build` 的 `production` 設定不會有。
- 第二行的名字可能是 `_App` 或 `App`（建置工具有時會改名）；看到哪一種都屬正常。重點是 `componentTypes` 只有一個：根元件，路由頁面不在這裡，它們是之後由 `<router-outlet>` 動態建立的。
- `bootstrapApplication` 做了四件事：建立平台、用 `options.providers` 建立應用程式層級的注入器（environment injector）、在文件裡找 `selector` 對得上的元素（`app-root`）、在那裡建立根元件。第三件事失敗時：把 `index.html` 裡的 `<app-root>` 換成別的元素，Console 出現 `ERROR NG05104: The selector "app-root" did not match any elements`，而且同樣的訊息出現兩次，一次來自 Angular 自己的錯誤處理（有 `ERROR` 前綴），一次來自 `.catch(console.error)`。以後看到重複訊息不用懷疑是不是跑了兩次。
- 啟動失敗的另一個形態在第七章：根元件在建立時注入了沒有 provider 的東西，一樣是 Promise reject 加上錯誤處理器同時印出。

## ApplicationConfig 與 provideXxx

`appConfig` 是一個只有一個欄位的物件：`providers: Array<Provider | EnvironmentProviders>`（22.2.7 的 `ApplicationConfig` 型別）。它描述「整個應用程式範圍」能被注入的東西。範本預設只有兩項：

- `provideBrowserGlobalErrorListeners()`：把瀏覽器 `window` 上的 `error` 與 `unhandledrejection` 事件轉給 Angular 的 `ErrorHandler`（22.2.7 型別說明的描述）。有了它，沒被任何地方接住的錯誤也會走同一個出口，而不是只留在瀏覽器預設的紅字裡。
- `provideRouter(routes)`：啟用路由並登記路由表（本章最後一節）。

名字都是 `provideXxx()`：它們是函式，回傳 `EnvironmentProviders`，你想要什麼功能就在陣列裡加一行。型別是 `EnvironmentProviders` 的東西只能放在環境層級（`appConfig`、路由的 `providers`），不能放進元件的 `providers`；22.2.7 的原始碼裡有對應的執行期錯誤（`Invalid providers from 'importProvidersFrom' present in a non-environment injector`）。

OrderDesk 馬上會用到的一種 provider 是「設定值」：後端 API 的根網址。它不是類別，所以用 `InjectionToken` 當鑰匙，放進 `providers`。下面兩個檔案可通過編譯；DI 的完整機制留給 {% post_link angular-22-di 依賴注入 %}。

```ts src/app/tokens.ts
import { InjectionToken } from '@angular/core';

// OrderDesk 後端 API 的根網址：只是一個「要由 providers 提供」的設定值
export const API_BASE = new InjectionToken<string>('API_BASE');
```

```ts src/app/app.config.ts（加入設定值與路由功能）
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { routes } from './app.routes';
import { API_BASE } from './tokens';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes, withComponentInputBinding()),
    { provide: API_BASE, useValue: 'https://api.orderdesk.test' },
  ],
};
```

**解析**

- `provideRouter(routes, withComponentInputBinding())` 的第二個以後的參數是「功能」（router feature）。22.2.7 的型別裡，`with…` 系列包括 `withComponentInputBinding`、`withInMemoryScrolling`、`withRouterConfig`、`withPreloading`、`withHashLocation`、`withViewTransitions`、`withNavigationErrorHandler`、`withDebugTracing` 等；每一個都是「在 `provideRouter` 後面加一個函式」的形式，這就是 `provideXxx(…, withYyy())` 的組合風格。
- `{ provide: API_BASE, useValue: '…' }` 是最基本的 provider 物件：鑰匙是 `API_BASE`，值是字串。有了這一行，應用程式裡任何地方 `inject(API_BASE)` 都能拿到網址；沒有這一行，就是第七章的 `NG0201`。
- 想把 provider 分成「基本」與「開發用」兩份再合併，22.2.7 提供 `mergeApplicationConfig(...configs)`（由左到右合併），不需要自己用展開運算子拼陣列。
- 另外 `provideAppInitializer()` 也是同一個風格：在啟動時先跑一段非同步初始化再讓應用程式開始，例如先載入權限設定。本系列到 {% post_link angular-22-production 專業實務 %} 才用得到，這裡只要知道它放在同一個 `providers` 陣列。

## 預設無 zone.js：變更偵測由誰觸發

舊教學最容易在這裡把人帶偏。以前（約 Angular 20 以前）所有專案都載入 zone.js，它會「修補」瀏覽器的 `setTimeout`、事件監聽與 Promise，每次非同步工作結束就通知 Angular「可能有東西變了，請檢查一輪」。於是你可以直接改一個欄位，畫面就跟著更新，不用想誰通知了框架。Angular 22 的新專案預設不載入 zone.js，這個保險就沒有了。

這個結論可拆成四個來源：

- CLI 範本：`application` schematic 的 `zoneless` 預設 `true`。`app.config.ts` 範本裡 `provideZoneChangeDetection({ eventCoalescing: true })` 與 `angular.json` 的 `polyfills: ['zone.js']`、`package.json` 的 `zone.js` 依賴，全都包在 `if (!zoneless)` 裡，也就是只有你選擇「不要 zoneless」才會出現。
- 框架型別說明：`provideZonelessChangeDetection()` 的文件寫「NOTE: Zoneless is enabled by default in Angular v21+. Ensure `provideZoneChangeDetection` is not used to override this default」。所以新專案不需要手動加 `provideZonelessChangeDetection()`；你看到的舊教學若有這一行，可以留著，但是不是必要的。
- 套件設定：`@angular/core` 的 `peerDependenciesMeta` 把 `zone.js` 標成 `optional`，沒裝也能運作。
- 瀏覽器觀察：我載入編譯後的應用程式後，在 Console 查 `typeof Zone`，結果是 `"undefined"`，頁面上的 signal 與路由都正常運作。

沒有 zone.js 之後，是誰通知框架「該更新了」？22.2.7 的型別說明列出的來源，翻成人話是：

- 模板或 host 上綁定的事件監聽被觸發（例如 `(click)`）。
- 模板裡讀取的 signal 的值變了。
- `ChangeDetectorRef.markForCheck()` 被呼叫。
- `ComponentRef.setInput()` 被呼叫。
- 被標記為髒的 view 被掛上去，或有 view 被移除。
- 登記的 render hook 做了上述動作之一。

反過來說：**單純改一個一般欄位，不在清單裡**。下面這個元件用同一個頁面做三個對照，用查詢字串 `?mode=` 切換。把它掛進路由後在瀏覽器各跑一次：

```ts src/app/orders/zone-probe.ts
import { ChangeDetectorRef, Component, inject, signal } from '@angular/core';

@Component({
  selector: 'app-zone-probe',
  template: `<p id="out">一般欄位：{{ count }}，signal：{{ total() }}</p>`,
})
export class ZoneProbe {
  private readonly cdr = inject(ChangeDetectorRef);
  protected count = 0;
  protected readonly total = signal(0);

  constructor() {
    const mode = new URLSearchParams(location.search).get('mode');
    setTimeout(() => {
      if (mode === 'plain') this.count = 1; // 錯：只改一般欄位
      if (mode === 'mark') { this.count = 1; this.cdr.markForCheck(); } // 勉強：手動通知
      if (mode === 'signal') this.total.set(1); // 正確：改 signal
    }, 300);
    setTimeout(
    () => console.log(`mode=${mode} 欄位=${this.count} 畫面=${document.querySelector('#out')!.textContent}`),
    1000,
    );
  }
}
```

```text 瀏覽器 Console（三次載入，各等 1 秒）
mode=plain 欄位=1 畫面=一般欄位：0，signal：0
mode=mark 欄位=1 畫面=一般欄位：1，signal：0
mode=signal 欄位=0 畫面=一般欄位：0，signal：1
```

**解析**

- `plain`：欄位在 300 毫秒時已經是 1，過了一秒畫面仍然是 0。沒有任何通知，框架不知道要更新。這是從有 zone.js 的專案搬過來最常見的症狀：程式邏輯看起來沒錯，畫面卻「不動」。
- `mark`：`markForCheck()` 勉強能用：它主動通知框架「這個元件髒了」，畫面更新為 1。但它把「記得通知」這件事又交回給人，等於第一章手刻版的 `renderList()`。
- `signal`：`total.set(1)` 被模板讀取的 signal 改了，框架自動排程更新，畫面變成 `signal：1`。注意這一行的 `欄位=0` 是因為這一次沒有改一般欄位。Signals 是無 zone.js 時代預設的資料通知機制，細節在 {% post_link angular-22-signals 響應式狀態 %}。
- 還有一個現象：`plain` 的欄位若稍後被別的 signal 變動「順便帶出」，畫面會跟著一起更新。例如先改一般欄位、一秒半之後才改 signal，在 signal 變動時，一般欄位的新值也會出現在畫面上。這會製造出「有時候正常有時候不更新」的錯覺，也是為什麼不要依賴它。

{% mermaid graph LR %}
E1["click 事件<br/>模板監聽"] --> N["通知框架<br/>排程一次更新"]
E2["signal 值改變<br/>且模板讀取它"] --> N
E3["markForCheck()<br/>setInput()"] --> N
E4["setTimeout 裡改一般欄位<br/>Promise 結束"] -.->|"沒有 zone.js：不會通知"| X["畫面不更新"]
N --> R["只重新檢查被標髒的元件<br/>其餘略過"]

classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
class E1,E2,E3,N,R good
class E4,X bad
{% endmermaid %}

**如果你的專案要帶 zone.js**

升級舊專案或相依的函式庫還要 zone.js 時，22.2.7 範本在非 zoneless 的情況下會做三件事（依 CLI 範本原始碼）：`package.json` 加 `zone.js`（範本版本 `~0.16.0`，與 `@angular/core` peer 的 `~0.15.0 || ~0.16.0` 相容）；`angular.json` 的 `build.options.polyfills` 加 `["zone.js"]`；`app.config.ts` 的 `providers` 加 `provideZoneChangeDetection({ eventCoalescing: true })`。`eventCoalescing` 的意思是同一個事件冒泡經過多個監聽器時，只觸發一次變更偵測。不過這只是退路，新專案不要主動選它。

## OnPush 預設：哪些元件會被檢查

zoneless 管的是「誰通知框架」；OnPush 管的是「通知之後，哪些元件要被重新檢查」。兩個概念常被混在一起，22 之後它們是同時預設的。

22.2.7 的型別說明裡，`ChangeDetectionStrategy` 有兩個值：`OnPush` 與 `Eager`（`Default` 被標為 deprecated，意思等於 `Eager`），而且 `@Component` 的 `changeDetection` 欄位說明寫「NOTE: OnPush is enabled by default」。`component` schematic 也配合：選項預設 `OnPush`，產生的元件就不再寫 `changeDetection` 那一行。也就是說，你在 Angular 22 寫的元件，沒有特別寫就是 OnPush。

- OnPush 的意思：只有「這個元件被標髒」時才重新檢查它的模板，而不是每次更新都全樹檢查。標髒的來源就是上一節的通知清單。
- Eager 的意思：每次框架做一輪檢查，只要走訪到這個元件就檢查（型別說明的描述是「checked eagerly when the change detection traversal reaches it」）。
- 兩者合起來的實際效果：在 22 的新專案裡，一般欄位被改了，既沒有 zone.js 通知，元件也不是 Eager，所以畫面不更新；改 signal 才有，而且只更新讀取那個 signal 的元件。這就是上一節 `plain` 為什麼「靜悄悄地失敗」。
- 後續篇章（例如 {% post_link angular-22-components 元件與模板 %}）的範例有些會明寫 `changeDetection: ChangeDetectionStrategy.OnPush`，那是為了讓讀者看得見這個行為；在 22 的新專案裡，寫與不寫的結果相同。

## provideRouter 與路由表骨架

`provideRouter(routes, ...features)` 的簽名在 22.2.7 的型別裡是 `provideRouter(routes: Routes, ...features: RouterFeatures[]): EnvironmentProviders`。第一個參數是路由表，下面是 OrderDesk 的最小版本（可通過編譯）：

```ts src/app/app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  // 預設路徑導向訂單清單
  { path: '', pathMatch: 'full', redirectTo: 'orders' },
  {
    path: 'orders',
    // 延遲載入：進到 /orders 才下載這個元件的程式碼
    loadComponent: () => import('./orders/orders-page').then((m) => m.OrdersPage),
  },
  // 找不到的路徑
  { path: '**', redirectTo: 'orders' },
];
```

**解析**

- `{ path: '', pathMatch: 'full', redirectTo: 'orders' }`：只有「完整等於空字串」才轉址。少了 `pathMatch: 'full'`，空路徑會被當成每個網址的前綴，所有網址都被導走。第六章載入頁面時，網址確實從 `/` 變成 `/orders`。
- `loadComponent` 搭配動態 `import()` 是 Standalone 時代的延遲載入，不需要為了切 bundle 另外包一個路由模組。Network 可見載入的資源通常是 `main.js`、一個共用 chunk，以及獨立的 `orders-page-….js`：進入 `/orders` 才載入它。
- 路由表的順序有意義：由上而下第一個符合的生效，所以萬用字元 `**` 一定放最後。
- 路由的深入（參數、守衛、resolve、預先載入策略）在 {% post_link angular-22-routing 路由 %}；本篇只用來證明啟動鏈接得起來。

## 一次看完啟動時序

把前面所有東西串成一條線。瀏覽器每一步各做什麼，括號是執行時可觀察到的證據：

{% mermaid graph TB %}
H["index.html<br/>base href、app-root、script main.js"] --> M["main.js 載入<br/>執行 bootstrapApplication(App, appConfig)"]
M --> P["建立平台與環境注入器<br/>登記 appConfig.providers"]
P --> A["找到 app-root，建立 App<br/>ng-version 屬性出現"]
A --> RT["Router 啟動初始導覽<br/>比對 URL 與 routes"]
RT --> OUT["router-outlet 旁邊掛上 app-orders-page<br/>懶載入的 chunk 此時才下載"]
P -.->|"providers 缺漏<br/>NG0201"| ERR["Promise reject<br/>畫面空白"]
M -.->|"app-root 找不到<br/>NG05104"| ERR

classDef step fill:#e7f1ff,stroke:#0a58ca,color:#0a3678
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
class H,M,P,A,RT,OUT step
class ERR bad
{% endmermaid %}

- 全部發生在瀏覽器：沒有伺服器渲染（SSR 預設關閉），HTML 只是個殼。
- 兩條失敗路徑都是 `bootstrapApplication` 的 Promise reject，並且 Angular 的錯誤處理器同時印一次。看到空白頁，第一個動作是打開 Console 讀 `NG` 開頭的編號，再到 `angular.dev/errors` 查。
- 這條鏈上沒有任何東西是「模組」：沒有 `AppModule`，根元件與全域設定是兩個明確的參數。

# 第一個殼層：App、RouterOutlet 與訂單列表占位頁

啟動鏈接上畫面之後，根元件 `App` 負責版面與導覽，路由掛上訂單列表占位頁。下面的範例在 `strictTemplates` 下可通過編譯；跑起來後，請在自己的專案用 `ng serve` 對照畫面、Elements、Network、Console 的觀察點。

## 領域模型：order-model.ts

先放一份最小的 OrderDesk 領域型別，沿用 TypeScript 系列的形狀，只留這一篇需要的欄位。第三筆資料就是第一章手刻版的 `A-1003`：客戶姓名欄位含 HTML 字串，用來驗證框架的插值不會把它當成 HTML。

```ts src/app/orders/order-model.ts
// src/app/orders/order-model.ts —— 框架無關的領域模型
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface OrderItem {
  readonly sku: string;
  name: string;
  price: number;
  qty: number;
}

export interface Order {
  readonly id: string;
  customer: string;
  status: OrderStatus;
  discount: number;
  items: readonly OrderItem[];
  note?: string;
}

// 訂單金額：品項小計加總後扣掉折扣
export const orderTotal = (order: Order): number =>
  order.items.reduce((sum, i) => sum + i.price * i.qty, 0) - order.discount;

// 示範資料：三張訂單
export const sampleOrders: readonly Order[] = [
  {
    id: 'A-1001',
    customer: '王小明',
    status: 'placed',
    discount: 100,
    items: [
      { sku: 'TEA-01', name: '烏龍茶葉', price: 450, qty: 2 },
      { sku: 'POT-02', name: '陶壺', price: 480, qty: 1 },
    ],
  },
  {
    id: 'A-1002',
    customer: '陳怡君',
    status: 'shipped',
    discount: 0,
    items: [{ sku: 'CUP-05', name: '茶杯組', price: 560, qty: 1 }],
  },
  {
    id: 'A-1003',
    // 公開結帳頁的「姓名」欄位，客人可以填任何字（和手刻版同一筆）
    customer: '<img src=x onerror="document.title=\'被注入了\'">',
    status: 'placed',
    discount: 0,
    items: [{ sku: 'CUP-05', name: '茶杯組', price: 320, qty: 1 }],
  },
];
```

```bash terminal
node run-model.ts
```

```text
A-1001 王小明 placed 1280
A-1002 陳怡君 shipped 560
A-1003 <img src=x onerror="document.title='被注入了'"> placed 320
```

**解析**

- 第一筆的算式是 (450 × 2 + 480 × 1) − 100 = 1280，和輸出一致。`run-model.ts` 只是一個迴圈，把 `sampleOrders` 逐筆 `console.log` 出 `id`、`customer`、`status` 與 `orderTotal(o)`；這份檔案不依賴 Angular，Node.js 24 直接執行 `.ts`（只刪型別）就能驗證。
- 這個檔案放在元件旁邊，但不 import 任何 `@angular/*`：領域規則（金額怎麼算）和畫面框架分開，之後換框架或寫單元測試都不受影響。

## 根元件 App：版面、導覽與路由出口

把 CLI 產生的歡迎頁換掉。根元件負責版面：頁首加導覽，主區域放 `<router-outlet />`。

```ts src/app/app.ts
import { Component, signal } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  // standalone 元件：模板用到的指令與元件，自己列在 imports
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  templateUrl: './app.html',
  styleUrl: './app.css',
})
export class App {
  // signal：會被模板讀取的狀態；下一篇會詳細講
  protected readonly title = signal('OrderDesk 櫃檯');
}
```

```html src/app/app.html
<!-- src/app/app.html —— 根模板：頁首 + 導覽 + 路由出口 -->
<header class="desk-header">
  <h1>{{ title() }}</h1>
  <nav>
    <a routerLink="/orders" routerLinkActive="active">訂單</a>
  </nav>
</header>
<main>
  <!-- 目前 URL 對應的頁面元件會被掛在這裡 -->
  <router-outlet />
</main>
```

```css src/app/app.css
/* src/app/app.css —— 只作用在 App 元件（預設會做樣式封裝） */
.desk-header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  padding: 0.75rem 1rem;
  background: #1a365d;
  color: #fff;
}
.desk-header h1 {
  margin: 0;
  font-size: 1.25rem;
}
.desk-header a {
  color: #bee3f8;
  text-decoration: none;
}
.desk-header a.active {
  color: #fff;
  border-bottom: 2px solid #fff;
}
main {
  padding: 1rem;
}
```

**解析**

- `selector: 'app-root'` 對上 `index.html` 的 `<app-root>`，這是 `bootstrapApplication(App, …)` 找到掛載位置的方式；改了其中一邊沒改另一邊，就是上一章的 `NG05104`。
- `imports` 裡有三樣：`<router-outlet />` 是 `RouterOutlet`，`routerLink` 是 `RouterLink`，`routerLinkActive` 是 `RouterLinkActive`。模板用到什麼就得列什麼，少一個就是第七章的 `NG8001` 或 `NG8002`。
- `title` 是 `signal`：模板用 `title()` 讀取，像呼叫函式一樣。為什麼是函式、什麼時候重畫，是 {% post_link angular-22-signals 響應式狀態 %} 的主題。這裡只要看到：模板讀它，值改了畫面就跟著改，而且不需要 zone.js。
- `styleUrl`（單數字串）是現行寫法；舊版是 `styleUrls: ['…']` 陣列，在較舊的教學很常見。
- `<router-outlet />` 可以自閉合，是新版模板語法接受的寫法。

## 訂單頁：先放占位

訂單頁是路由掛上的頁面元件。這裡刻意用寫死的資料，因為本篇要驗證的是啟動鏈，不是資料流；`@for` 與 `track` 的細節在 {% post_link angular-22-components 元件與模板 %}。

```ts src/app/orders/orders-page.ts
import { Component } from '@angular/core';
import { orderTotal, sampleOrders } from './order-model';

@Component({
  selector: 'app-orders-page',
  templateUrl: './orders-page.html',
})
export class OrdersPage {
  protected readonly orders = sampleOrders;
  protected readonly total = orderTotal;
}
```

```html src/app/orders/orders-page.html
<h2>待處理訂單</h2>
<ul>
  @for (o of orders; track o.id) {
    <li>{{ o.id }}：{{ o.customer }}（{{ o.status }}），NT${{ total(o) }}</li>
  }
</ul>
```

**解析**

- 元件沒有寫 `standalone: true`、沒有寫 `changeDetection`：兩個都是 22 的預設值（standalone、OnPush）。
- `total = orderTotal` 把模型檔案的函式掛成元件欄位，模板就能呼叫 `total(o)`。純函式、輸入不變輸出不變，所以放在模板裡呼叫是安全的；若是昂貴的計算，會改用 `computed()`（下一篇之後）。
- `@for (o of orders; track o.id)` 的 `track` 是必填：它告訴框架「列的身分是什麼」，清單變動時才能重複使用 DOM 節點（上一章編譯輸出裡的 `_forTrack0`）。

## 跑起來之後應該看到什麼

把這些檔案放進一個完整的專案、用瀏覽器開起來，你應該觀察到下面這些。把檔案放進 CLI 專案用 `ng serve` 開啟後，頁面、DOM 與 Console 應大致如下：

- 網址：從 `/` 自動變成 `/orders`（路由表的 `redirectTo` 生效）。
- 版面：深藍底的頁首，左邊標題「OrderDesk 櫃檯」，右邊「訂單」連結帶底線（`routerLinkActive` 加上了 `active` 這個 class）。
- 主區域三行：
 - `A-1001：王小明（placed），NT$ 1280`
 - `A-1002：陳怡君（shipped），NT$ 560`
 - `A-1003：<img src=x onerror="document.title='被注入了'">（placed），NT$ 320`
- 第三行就是第一章那個注入字串：它被當成純文字原樣顯示出來，頁面中沒有任何 `<img>` 元素（`app-orders-page` 底下查 `img` 的結果是 0 個），分頁標題維持 `index.html` 的 `<title>`，沒有變成「被注入了」。同一筆資料，手刻版會執行程式，框架版只是文字。
- Elements：`<app-root>` 有 `ng-version="22.2.7"` 屬性。`<header>`、`<main>`、`<h1>` 都帶有 `_ngcontent-ng-c…` 這種屬性，那是樣式封裝（預設 `Emulated`）用來讓 `app.css` 只作用在 `App`。
- Elements 裡 `<main>` 的子節點是 `<router-outlet>` 與 `<app-orders-page>`，**兩者是兄弟，不是父子**。這個細節常讓人以為 outlet 是容器；它其實是一個錨點，頁面元件被插在它的後面。`<ul>` 裡還會看到 `<!--container-->` 這類註解節點，是 `@for` 留的錨點，不是 bug。
- Network：頁面載入時依序出現 `main.js`、一個共用 chunk、以及獨立的 `orders-page-….js`（`loadComponent` 切出來的，進到 `/orders` 才下載）。從 `/` 轉到 `/orders` 不會整頁重新載入，因為這是 SPA 內部導覽。
- Console：只有一行 `Angular is running in development mode.`。如果看到紅字，先看下一章。

## 把 CLI 預設的測試與 index.html 一起改掉

換掉 `app.html` 之後，有兩個檔案一定要跟著改，否則一個會失敗，一個會留著英文預設。

第一個是 `app.spec.ts`。依範本，CLI 預設的測試做的是：建立 `App`，等它穩定，然後斷言 `h1` 的文字包含 `Hello, <專案名稱>`（zoneless 專案用 `await fixture.whenStable()`，非 zoneless 才是 `fixture.detectChanges()`）。你把 `app.html` 換成 OrderDesk 版之後，`h1` 變成 `OrderDesk 櫃檯`，這個斷言就會失敗。修正版如下（依範本結構改寫；請在自己專案跑 `ng test` 確認）：

```ts src/app/app.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { App } from './app';

describe('App', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [App],
      providers: [provideRouter([])], // 模板用到 routerLink，測試也要提供路由
    }).compileComponents();
  });

  it('should create the app', () => {
    const fixture = TestBed.createComponent(App);
    expect(fixture.componentInstance).toBeTruthy();
  });

  it('should render title', async () => {
    const fixture = TestBed.createComponent(App);
    await fixture.whenStable(); // zoneless：等 Angular 把排定的更新做完
    const compiled = fixture.nativeElement as HTMLElement;
    expect(compiled.querySelector('h1')?.textContent).toContain('OrderDesk 櫃檯');
  });
});
```

第二個是 `index.html`。範本的 `<html lang="en">` 與 `<title>OrderdeskAdmin</title>` 是用專案名稱產生的：

```html src/index.html
<!doctype html>
<html lang="zh-Hant">
  <head>
    <meta charset="utf-8">
    <title>OrderDesk 櫃檯</title>
    <base href="/">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="icon" type="image/x-icon" href="favicon.ico">
  </head>
  <body>
    <app-root>
    </app-root>
  </body>
</html>
```

**解析**

- `lang="zh-Hant"` 影響螢幕閱讀器選語音、瀏覽器選字體；`<title>` 是你在 DevTools 確認「分頁標題沒有被改掉」的基準。
- `<base href="/">` 要留著：路由算相對網址靠它。部署到子路徑（例如 `/admin/`）時要改這一行，部署是 {% post_link angular-22-production 專業實務 %} 的內容。
- 測試的細節（`TestBed`、`fixture`、Vitest 的設定）同樣在 {% post_link angular-22-production 專業實務 %}。這裡只提醒一件事：CLI 預設的測試是「綁著歡迎頁」寫的，改了頁面就要跟著改。

# 常見錯誤與取捨

剛開始用 standalone 加 zoneless，最常撞到的是模板少 `import`、屬性綁定寫錯、沒有 provider，以及 NgModule 與 Standalone 搭錯。下面的錯誤訊息（除特別註明）是 22.2.7 編譯期或執行期會看到的原文；章末再整理什麼時候還會碰到 NgModule，以及貼舊範例時該先檢查什麼。

## NG8001：模板用了沒有 import 的元件

假設你把 `RouterOutlet` 從 `app.ts` 的 `imports` 拿掉，卻仍在 `app.html` 寫 `<router-outlet />`：

```ts src/app/app.ts（錯：少了 RouterOutlet）
import { Component, signal } from '@angular/core';
import { RouterLink, RouterLinkActive } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterLink, RouterLinkActive], // 少了 RouterOutlet
  templateUrl: './app.html',
  styleUrl: './app.css',
})
export class App {
  protected readonly title = signal('OrderDesk 櫃檯');
}
```

```text 編譯輸出
src/app/app.html:9:3 - error NG8001: 'router-outlet' is not a known element:
1. If 'router-outlet' is an Angular component, then verify that it is included in the '@Component.imports' of this component.
2. If 'router-outlet' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@Component.schemas' of this component to suppress this message. Find more at https://next.angular.dev/errors/NG8001

9 <router-outlet />
 ~~~~~~~~~~~~~~~~~

 src/app/app.ts:7:16
 7 templateUrl: './app.html',
 ~~~~~~~~~~~~
 Error occurs in the template of component App.
```

**解析**

- 訊息定位到模板檔的行與欄（`app.html` 第 9 行第 3 欄），再補一段指出是哪個元件的模板。`ng serve` 的終端機與瀏覽器 overlay 用的是同一套診斷，只是顏色不同。
- 訊息給了兩條路：它是 Angular 元件（補 `imports`），或是原生 Web Component（加 `CUSTOM_ELEMENTS_SCHEMA`）。判斷的線索是標籤名：`router-outlet` 是 Angular 的，補 `imports`；如果是別人用原生寫的 `<video-player>`，才用 schema。
- 如果標籤名**沒有連字號**，第二條提示會變成「To allow any element add 'NO_ERRORS_SCHEMA'」，因為沒有連字號的名字連自訂元素都不是，通常是拼錯了 HTML 標籤。
- 同一個元件放在 NgModule 裡時，第一條提示的措辭會變成「verify that it is part of this module」，這是判斷你在看哪一制的快速線索。

## NG8002 與 NG8103：屬性綁定與 `*ngIf` 的警告

模板綁定了目標元件不存在的屬性，會得到另一個診斷碼：

```html src/app/orders/orders-page.html（錯：綁了不存在的輸入）
<h2>待處理訂單</h2>
<ul>
  <li *ngIf="orders.length">{{ orders.length }}</li>
</ul>
<app-orders-page [order]="orders[0]" />
```

```text 編譯輸出（節錄）
src/app/orders/orders-page.html:5:18 - error NG8002: Can't bind to 'order' since it isn't a known property of 'app-orders-page'.
1. If 'app-orders-page' is an Angular component and it has 'order' input, then verify that it is included in the '@Component.imports' of this component.
2. If 'app-orders-page' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@Component.schemas' of this component to suppress this message.
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@Component.schemas' of this component.

src/app/orders/orders-page.html:3:8 - warning NG8103: NG8103: The `*ngIf` directive was used in the template, but neither the `NgIf` directive nor the `CommonModule` was imported. Use Angular's built-in control flow @if or make sure that either the `NgIf` directive or the `CommonModule` is included in the `@Component.imports` array of this component.
```

**解析**

- `NG8002`：綁定 `[order]` 時，編譯器在 `app-orders-page` 的輸入清單裡找不到 `order`。兩種原因都會得到這個訊息：元件沒被 `imports`（編譯器根本不認識這個標籤，所以只能當作普通元素），或元件有這個標籤但沒有這個輸入。第一條提示涵蓋這兩種情況，所以讀訊息時先確認 `imports`，再確認元件的輸入。
- `NG8103` 的重點在後面那個詞：`warning`，不是 `error`。`*ngIf` 沒匯入 `NgIf` 或 `CommonModule`，編譯**不會失敗**，只會警告；但執行時這個指令沒有生效，條件不成立也會顯示。這是貼舊範例時最容易漏看的陷阱：終端機只有黃色警告，畫面卻不對。
- 修法有兩條：新寫法改用 `@if`／`@for`（不需要匯入任何東西，22 的方向），或維持舊寫法並在 `imports` 補 `NgIf`。本系列從頭到尾用 `@if`、`@for`。

## NG0201：沒有 provider

上一章的 `API_BASE` 是個很適合的實驗：讓根元件注入它，但 `appConfig.providers` 沒有登記：

```ts src/app/app.ts（錯：注入了沒有 provider 的 API_BASE）
import { Component, inject, signal } from '@angular/core';
import { API_BASE } from './tokens';

export class App {
  protected readonly title = signal('OrderDesk 櫃檯');
  private readonly apiBase = inject(API_BASE); // appConfig 沒有提供 API_BASE
}
```

```text 瀏覽器 Console
ERROR NG0201: No provider found for `InjectionToken API_BASE`. Source: Environment Injector. Find more at https://v22.angular.dev/errors/NG0201
NG0201: No provider found for `InjectionToken API_BASE`. Source: Environment Injector. Find more at https://v22.angular.dev/errors/NG0201
```

頁面是空白的（`<app-root>` 裡沒有任何內容）。第一行有 `ERROR` 前綴，是 Angular 的錯誤處理器印的；第二行來自 `main.ts` 的 `.catch(console.error)`，兩者是同一個錯誤。修法是在 `appConfig.providers` 補上 `{ provide: API_BASE, useValue: '…' }`（上一章的 `app.config.ts`）。在 Node.js 載入 `@angular/core`、建立沒有 provider 的 `Injector` 再 `get(API_BASE)`，也會拿到同樣訊息；錯誤物件的 `name` 是 `ɵNotFound`、`code` 是 `-201`；加上 provider 之後取回 `https://api.orderdesk.test`。

**解析**

- 訊息裡的 `Source: Environment Injector` 指出是哪一層注入器找不到：這次是應用程式層級的環境注入器。注入器之間怎麼「往上找」，是 DI 篇的內容。
- 舊教學常見的字串 `NullInjectorError: No provider for X!`，在 22.2.7 的執行期程式碼裡已經找不到了（只剩 API 文件的註解提到名稱）；現在用 `NG0201` 這個編號搜尋比較準。
- 這個錯是**執行期**的，不是編譯期的：`ngc` 看不出「某處沒有提供」，只有真的建立到那個元件時才會炸。所以要養成習慣：新加 `inject(X)` 時，立刻確認 `X` 有 `providedIn: 'root'`，或有在某處 `providers`。
- 舊文章常用 `HttpClient` 當範例（「忘了 `provideHttpClient()` 就會 NullInjectorError」）。在 22.2.7，`HttpClient` 本身是 `providedIn: 'root'`，所以單純 `inject(HttpClient)` 不會觸發 `NG0201`。`provideHttpClient()` 的用途是設定它（攔截器、`fetch` 後端等），細節在 {% post_link angular-22-http HTTP 入門 %}，不要把它當成「沒有就會炸」的範例。

## NgModule 與 Standalone 搭錯時的訊息

上一章已經用實驗各看過一次，這裡整理成「看到什麼訊息 → 通常是什麼原因 → 怎麼改」，方便之後回查：

- `NG6008: Component X is standalone, and cannot be declared in an NgModule`：把 standalone 元件放進 `declarations`。改成放進模組的 `imports`。
- `NG2011: The component 'X' appears in 'imports', but is not standalone and cannot be imported directly`：把非 standalone 元件直接放進元件的 `imports`。改成匯入它所屬的 NgModule（訊息本身就提示了模組名稱）。
- `NG6007: The Component 'X' is declared by more than one NgModule`：同一個非 standalone 元件被宣告進兩個模組。一個元件只能屬於一個模組；要共用就用 `exports`。
- `NG6002: This import contains errors…`：不是根因，是連帶訊息，表示你匯入的某個 NgModule 自己有錯，要往上看第一個錯誤。
- `NG8001` 但措辭是「part of this module」：元件宣告了、但沒有被 `exports`，或匯入端沒有匯入那個模組。

## 何時還會碰 NgModule

NgModule 在 22.2.7 並沒有被移除，所以「完全不用」不是現實。取捨（條件 → 做法）：

- 新專案、新寫的元件：一律 Standalone。這個決定沒有例外。
- 舊專案升級：不必一次改光。新寫的檔案先全部 standalone，舊模組留著，兩者可以共存。Angular 提供 standalone 的遷移 schematic 可逐步轉，細節以官方文件為準。
- 第三方函式庫還是 NgModule 發佈：在需要它的 standalone 元件 `imports` 放那個模組，或用 `importProvidersFrom(ThatModule)` 放進 providers。兩種都合法。
- 團隊既有的模組分層規範：改的成本要算進去；但這屬於維護舊專案的取捨，不是新專案該學的起點。

{% note danger %}
**不要為了「看起來熟悉」把新專案改回 NgModule**
網路上大量舊教學與舊 AI 產生的範例仍是 `app.module.ts` 加 `AppComponent`。把它們直接貼進 22 的專案，會同時撞到 `standalone` 預設值衝突、`declarations` 報錯、`*ngIf` 只有警告卻不生效。遇到時先判斷範例的年代，再轉成 Standalone 寫法，而不是退回舊主線。
{% endnote %}

## 貼舊範例時的檢查清單

很多範例（包含本站的 {% post_link angular-13-modules-deploy-standalone Angular 13.2／14：模組、部署、獨立元件 %} 這類舊文）是 NgModule 時代寫的。貼進 22 專案前，逐項換成現行寫法：

- `app.module.ts`、`AppComponent`、`platformBrowserDynamic().bootstrapModule(AppModule)` → `app.ts`、`App`、`bootstrapApplication(App, appConfig)`。
- `RouterModule.forRoot(routes)`、`HttpClientModule` → `provideRouter(routes)`、`provideHttpClient()`。
- 元件的 `declarations` → 元件自己的 `imports`。
- `*ngIf`、`*ngFor` → `@if`、`@for`（`@for` 一定要有 `track`）。
- 建構式注入 `constructor(private http: HttpClient)` → `private readonly http = inject(HttpClient)`。
- `@Input()` 與 `@Output()` 裝飾器 → `input()` 與 `output()`（下一篇）。
- `ChangeDetectionStrategy.Default` → 它在 22.2.7 的型別裡標為 deprecated，意思等於 `Eager`；新元件不寫就是 OnPush。
- 依賴 zone.js 的行為（改欄位畫面就更新）→ 改成 signal。
- 錯誤字串 `NullInjectorError: No provider for X!` → 用 `NG0201` 搜尋。

# 版本與支援說明

本篇鎖定的套件版本如下；自己驗證時請對照文中的 NG／TS 錯誤碼、畫面與 DevTools 觀察點。

## 版本鎖定

下面依 22.2.7 的 `package.json` 與 CLI 範本：

- Angular：22.2.7。`@angular/core`、`@angular/common`、`@angular/compiler`、`@angular/platform-browser`、`@angular/router`、`@angular/forms`、`@angular/compiler-cli`、`@angular/cli`、`@angular/build` 本篇鎖定 22.2.7。npm 的 `latest` 在 2026-11-29 已是 22.3.0。
- Node.js：`^22.22.3 || ^24.15.0 || >=26.0.0`（`@angular/core`、`@angular/cli`、`@angular/build` 的 `engines.node`）。
- TypeScript：6.0.x。`@angular/compiler-cli` 與 `@angular/build` 的 peer 範圍是 `>=6.0 <6.1`，CLI 範本寫的是 `~6.0.2`，範例以 6.0.3 為準。TypeScript 7.0.2 是 npm 的 `latest`，但不在 Angular 22.2.7 允許的範圍內，所以 Angular 專案的 TypeScript 版本要聽 Angular 的。
- RxJS：範本寫 `~7.8.0`，最新的 7.8.2；`@angular/core` 的 peer 是 `^6.5.3 || ^7.4.0`。本篇只在 Router 內部出現。
- zone.js：`@angular/core` 的 peer 是 `~0.15.0 || ~0.16.0` 且標為可選；非 zoneless 專案範本寫 `~0.16.0`。
- 建置：`@angular/build` 的 builder 名稱是 `@angular/build:application`（`build`）、`@angular/build:dev-server`（`serve`）、`@angular/build:unit-test`（`test`）。單元測試預設 `vitest`，範本寫 `^5.0.0`；`karma` 仍可選。
- 檔名風格：`fileNameStyleGuide` 預設 `2025`（`app.ts`、類別 `App`）。

## 瀏覽器與執行環境

Angular 對瀏覽器的支援下限由官方文件維護，會隨版本變；這裡不寫會過期的數字。決定支援範圍時以官方版本相容頁面為準：

{% blockquote Angular 官方文件 https://angular.dev/reference/versions %}
各 Angular 版本對應的 Node.js、TypeScript 與 RxJS 範圍，請以官方 version compatibility 頁面為準；升級前先查再裝。
{% endblockquote %}

執行期觀察以 Chromium 系為主；Firefox／Safari 請在自己環境再對一次。

## 自己驗證時請對照

- 手刻版兩份：用 `tsc`（strict）編譯後開在瀏覽器，對照分頁標題被改、清單與明細不同步、整頁重畫後焦點掉到 `<body>`。
- `ng new`：用文中的旗標建專案，對照目錄、`angular.json`、`tsconfig` 與範本預設（`--zoneless`、`--standalone`、Vitest）。
- Angular 範例：把 `main.ts`、`app.config.ts`、`app.routes.ts`、殼層與 `orders-page` 放進 workspace，故意寫錯缺 `imports`、混用 NgModule／standalone 等，對照文中的 NG／TS 訊息。
- 執行期：`ng serve` 後看網址轉址、`<router-outlet>` 與頁面是兄弟、`routerLinkActive`、懶載入 chunk、`ng-version`、`typeof Zone`、zoneless 三種更新模式、插值把 HTML 當文字，以及 `NG0201`／`NG05104`。

## 本篇沒展開的

- CLI 終端機的精確建置輸出、bundle 檔名與體積——以你自己的 `ng serve`／`ng build` 為準。
- `--zoneless=false`（帶 zone.js）變體、Vitest 實際跑過的 `app.spec.ts`。
- 中文輸入法組字被整頁重畫打斷：由「節點被取代」推論，請在自己環境用輸入法確認。
- SSR、standalone 遷移 schematic 的逐步操作——見官方文件與 {% post_link angular-22-production 專業實務 %}。

# 專有名詞中英對照

## 為什麼 OrderDesk 後台用手刻 DOM 會痛

- 單頁應用（Single Page Application，SPA）
- 跨站腳本攻擊（Cross-Site Scripting，XSS）
- 逸出／轉義（Escape）
- 輸入法組字（IME composition）
- 變更偵測（Change Detection）
- 元件（Component）
- 依賴注入（Dependency Injection，DI）
- 清理（Sanitization）

## Angular 22 是什麼、跑在哪、怎麼選

- 預先編譯（Ahead-of-Time compilation，AOT）
- 部分編譯（Partially compiled）
- 連結器（Linker）
- 即時編譯（Just-in-Time compilation，JIT）
- 對等依賴（Peer Dependency）
- 模板（Template）
- 綱要／結構描述（Schematic）
- 建置器（Builder）
- 虛擬 DOM（Virtual DOM）

## 用 CLI 建立 OrderDesk 專案

- Angular 命令列工具（Angular CLI）
- 工作區（Workspace）
- 預算（Budgets）
- 樣式封裝（View Encapsulation）
- 檔名風格指南（File Name Style Guide）
- 單元測試（Unit Test）
- 開發伺服器（Development Server）
- 選擇器（Selector）

## Standalone 預設與 NgModule 對照

- 獨立元件（Standalone Component）
- 模組（NgModule）
- 宣告（declarations）
- 匯入（imports）
- 匯出（exports）
- 範圍（Scope）
- 環境提供者（Environment Providers）
- 根模組設定方法（forRoot）

## 啟動鏈：main.ts、ApplicationConfig 與 provideRouter

- 啟動應用程式（bootstrapApplication）
- 應用程式設定（ApplicationConfig）
- 提供者（Provider）
- 環境注入器（Environment Injector）
- 注入鑰匙（InjectionToken）
- 路由表（Routes）
- 路由功能（Router Feature）
- 無區域變更偵測（Zoneless Change Detection）
- 區域函式庫（zone.js）
- 訊號（Signal）
- OnPush 變更偵測策略（OnPush Change Detection Strategy）
- 延遲載入（Lazy Loading）
- 路由出口（RouterOutlet）

## 第一個殼層：App、RouterOutlet 與訂單列表占位頁

- 根元件（Root Component）
- 領域模型（Domain Model）
- 追蹤鍵（track）
- 控制流程（Control Flow）
- 測試台（TestBed）
- 測試替身容器（Fixture）

## 常見錯誤與取捨

- 診斷訊息（Diagnostic）
- 無提供者錯誤（No Provider Error，NG0201）
- 自訂元素（Custom Element）
- 網頁元件（Web Component）
- 錯誤處理器（ErrorHandler）
- 遷移（Migration）

## 版本與支援說明

- 版本相容表（Version Compatibility）
- 套件管理員（Package Manager）
- 型別嚴格模式（Strict Mode）
- 開發模式（Development Mode）

