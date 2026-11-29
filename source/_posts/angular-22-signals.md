---
title: 'Angular 22.2.7 響應式狀態：signal、computed 與 effect'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - TypeScript
date: 2027-01-24 12:00:00
updated: 2027-01-24 12:00:00
---

![](assets/images/banner/angular.png)

Angular 22 系列的第三篇。沿用 OrderDesk 後台，這次蓋購物車：商品清單、數量、優惠碼、運費與應付金額。重點是拆清 `signal`、`computed`、`effect`、`linkedSignal` 各自負責什麼、什麼時候該用、什麼時候用錯。

閱讀順序：一般欄位為什麼不夠 → signal → computed → effect → linkedSignal → 與 RxJS 的接點 → 組裝購物車頁 → 取捨與驗證。

<!-- more -->

本系列共八篇：{% post_link angular-22-foundations 入門與專案 %} 已讓專案跑起來，也簡短對照過 signal 與一般欄位；{% post_link angular-22-components 元件與模板 %} 含 `input()`、`output()`、`model()` 這些「本身就是 signal」的介面，本篇不重複。本篇專講狀態本身；{% post_link angular-22-di 依賴注入 %} 才談服務怎麼共用——這裡的 `CartState` 只是普通類別，由元件自己持有。{% post_link angular-22-routing 路由 %}、{% post_link angular-22-forms 表單 %}、{% post_link angular-22-http HTTP 入門 %}、{% post_link angular-22-production 專業實務 %} 依序往後。RxJS 見 {% post_link rxjs-7-angular RxJS 7 在 Angular 的用法 %}；型別細節見 {% post_link typescript-7-angular-idioms TypeScript 7 的 Angular 應用篇 %}。本篇假設你讀過 {% post_link typescript-7-foundations TypeScript 7 基礎 %}。

{% note warning %}
**版本鎖定**
本篇鎖定 Angular 22.2.7，TypeScript 用 Angular 22 要求的 6.0.3（不是 7.x，原因見入門篇），Node 24.21.0。純 signal 邏輯（`signal`、`computed`、`linkedSignal`、`untracked`）可在 Node 直接跑 `@angular/core` 對照輸出；需要變更偵測與注入器的部分（`effect`、元件、`toSignal`、`debounced`）請放進 CLI 專案用瀏覽器對照。文中錯誤碼與 Console 行為是編譯期／執行期原文。
{% endnote %}

{% note info %}
**範例的跑法**
有檔名的程式碼區塊可存成同名檔案，放進 CLI workspace 的 `src/app/cart/`。標成 `.mjs` 的是 Node 腳本：在裝好 `@angular/core` 的專案根目錄執行 `node 檔名.mjs`，不需要瀏覽器。模板的雙花括號插值只出現在程式碼圍欄裡；正文一律寫「雙花括號」。範例裡若有 `window.__demo` 這類探針，只方便在 DevTools 讀內部計數，與功能無關，可自行拿掉。
{% endnote %}

# 為什麼購物車需要 signal

OrderDesk 的下一個畫面是購物車：選商品、改數量、輸入優惠碼，畫面上要即時顯示小計、折扣、運費與應付金額。第一版最直覺的寫法，是在元件類別裡放幾個一般欄位，再寫幾個 getter 算金額。在 Angular 22 的新專案裡，這會出兩種問題：該更新的時候畫面沒更新，不該重算的時候卻一直重算。下面先把這兩個問題量出來，再看同一份邏輯改成 signal 與 computed 之後有什麼不同。

## 一般欄位與 getter 的版本

下面是一個最小的購物車小計：單價 450、數量 1，模板顯示小計、是否免運（折扣前滿 1000）與運費。為了模擬「報價 API 回來了」，建構子用 `setTimeout` 在 100 毫秒後把數量改成 5；`calls` 計數器記錄 getter 被呼叫了幾次。

```ts src/app/cart/plain-total.ts
import { Component } from '@angular/core';

declare const window: any;

@Component({
  selector: 'app-cart-qty-plain-demo',
  template: `
    <p id="a">小計{{ subtotal }}</p>
    <p id="b">免運？{{ subtotal >= 1000 }}</p>
    <p id="c">運費{{ subtotal >= 1000 ? 0 : 80 }}</p>
    <button id="bump" (click)="bump()">數量 +1</button>
  `,
})
export class CartQtyPlainDemo {
  qty = 1;
  unit = 450;
  calls = 0;

  constructor() {
    window.__demo = this;
    // 模擬「報價 API 回來」：在 setTimeout 裡改欄位
    setTimeout(() => (this.qty = 5), 100);
  }

  // 每次模板讀到 subtotal，這段就重算一次
  get subtotal(): number {
    this.calls++;
    return this.qty * this.unit;
  }

  bump(): void {
    this.qty++;
  }
}
```

編譯後載入瀏覽器，畫面與內部狀態如下：

```text 瀏覽器輸出
30ms：小計 450 / 免運？false / 運費 80 calls=3 qty=5
330ms：小計 450 / 免運？false / 運費 80 calls=3 qty=5
按下「數量 +1」：小計 2700 / 免運？true / 運費 0 calls=6 qty=6
Console：沒有錯誤、沒有警告
```

**解析**

- 100 毫秒後 `qty` 的內部值已經是 5（最後一欄），但 330 毫秒時畫面仍是「小計 450」。沒有報錯，也沒有警告，畫面只是停在舊值，這是這種寫法最麻煩的地方：它**靜悄悄地失敗**。
- 為什麼不更新：22 的新專案預設沒有 zone.js，`setTimeout` 裡改欄位不會有人通知框架；而且 22 的元件預設是 OnPush，框架只會重新檢查「被標髒」的元件。這兩個前提在入門篇的「OnPush 預設」一節講過，這裡再對照一次：一般欄位被改了，沒有任何東西把元件標髒。
- 按下按鈕之後畫面追上了，而且直接跳到 6（小計 2700），不是 5。因為模板裡的事件監聽器被觸發時會把元件標髒，這一輪檢查時順便讀到 `qty` 的最新值。這種「有時候更新、有時候不更新」取決於碰巧發生了別的事件，是最難除錯的情況，也是不能依賴它的原因。
- 另一個問題在 `calls`：三個模板綁定各讀一次 `subtotal`，所以一輪渲染 getter 就跑三次（3 → 6 剛好是又一輪三次）。getter 沒有記憶，被讀幾次就算幾次；小計只是一個乘法，沒差，但如果這是要掃過上千筆明細的計算，這就是浪費。
- 舊世界的解法是在每個會改欄位的地方手動叫 `ChangeDetectorRef.markForCheck()`，入門篇示範過；它能解決第一個問題，但你得記得每一處都要叫，而且仍然解決不了 getter 重複計算。

## 同一份邏輯改成 signal 與 computed

下面把 `qty` 與 `unit` 換成 `signal`，`subtotal` 換成 `computed`，模板讀它們時加上括號，其餘完全相同：

```ts src/app/cart/signal-total.ts
import { Component, computed, signal } from '@angular/core';

declare const window: any;

@Component({
  selector: 'app-cart-qty-signal-demo',
  template: `
    <p id="a">小計{{ subtotal() }}</p>
    <p id="b">免運？{{ subtotal() >= 1000 }}</p>
    <p id="c">運費{{ subtotal() >= 1000 ? 0 : 80 }}</p>
    <button id="bump" (click)="bump()">數量 +1</button>
  `,
})
export class CartQtySignalDemo {
  readonly qty = signal(1);
  readonly unit = signal(450);
  calls = 0;

  readonly subtotal = computed(() => {
    this.calls++;
    return this.qty() * this.unit();
  });

  constructor() {
    window.__demo = this;
    setTimeout(() => this.qty.set(5), 100);
  }

  bump(): void {
    this.qty.update((n) => n + 1);
  }
}
```

```text 瀏覽器輸出
30ms：小計 2250 / 免運？true / 運費 0 calls=2 qty=5
330ms：小計 2250 / 免運？true / 運費 0 calls=2 qty=5
按下「數量 +1」：小計 2700 / 免運？true / 運費 0 calls=3 qty=6
Console：沒有錯誤、沒有警告
```

**解析**

- 100 毫秒後 `qty.set(5)` 一執行，畫面就變成 2250，不需要任何人叫 `markForCheck()`。原因是：模板讀了 `subtotal()`，`subtotal` 讀了 `qty()`，框架在讀取的當下就記下了這條依賴；`qty` 一改，框架知道「讀過它的那個元件需要更新」，自己排程。
- `calls=2`：第一次是初次渲染計算，第二次是 `qty` 從 1 變成 5 之後重算。三個模板綁定（小計、免運、運費）讀的都是同一個快取值，沒有重複計算。按按鈕後 `calls` 只增加 1。
- 這裡沒有寫任何「依賴清單」。對比 React 的 `useMemo(…, [qty, unit])` 或 RxJS 的 `combineLatest([qty$, unit$])`，signal 的依賴是**執行時自動追蹤**的：`computed` 的函式裡讀了哪些 signal，哪些就是依賴。
- 一次完整的對照：getter 版有「該更新沒更新」與「重複計算」兩個問題，signal 加 computed 版兩個都解了，代價是模板與程式碼裡每次讀取都要加括號。這個代價在下一章會看到：忘記括號的時候，編譯器怎麼提醒你。

## OrderDesk 購物車要做的事

接下來用購物車這一個完整例子貫穿整篇。需求列清楚，後面每一章才知道在解決哪一塊：

- 商品清單：四種商品（烏龍茶葉 450、紅茶包 280、陶壺 480、茶杯組 560），可以用關鍵字篩選，並選取其中一項。
- 加入購物車：數量預設 1，使用者可改；換選別的商品時，數量要歸回 1。
- 購物車明細：同一商品再加入就累加數量；可以加減數量，減到 0 就移除。
- 優惠碼：`TEA10` 打九折（四捨五入），`OFF100` 折 100 元但小計要滿 500。
- 運費：80 元，折扣後滿 1000 免運；空購物車不收運費。
- 應付金額：小計 − 折扣 + 運費。
- 重新整理頁面後保留購物車內容（`localStorage`），分頁標題顯示件數。

這些狀態有明確的因果：明細與優惠碼是「來源」，其他全部是從來源算出來的「衍生值」；而存到 `localStorage`、改分頁標題則是「離開畫面的副作用」。下圖把整個依賴關係畫出來，也是這篇的地圖：

{% mermaid graph LR %}
L["lines<br/>明細（signal）"] --> IC["itemCount"]
L --> IE["isEmpty"]
L --> ST["subtotal"]
CC["couponCode<br/>優惠碼（signal）"] --> DC["discount"]
ST --> DC
IE --> SH["shipping"]
ST --> SH
DC --> SH
ST --> TT["total"]
DC --> TT
SH --> TT
L -.->|"effect"| LS["localStorage"]
IC -.->|"effect"| TI["document.title"]
classDef src fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef drv fill:#cfe2ff,stroke:#084298,color:#084298
classDef eff fill:#fff3cd,stroke:#664d03,color:#664d03
class L,CC src
class IC,IE,ST,DC,SH,TT drv
class LS,TI eff
{% endmermaid %}

- 綠色是**來源**（signal）：使用者操作會直接改它們。
- 藍色是**衍生值**（computed）：全部由來源算出，沒有任何一個需要「另外存一份再同步」。
- 黃色是**副作用**（effect）：框架之外的世界（儲存空間、分頁標題），不能用 `computed` 表達，因為它們不是「值」，而是「做一件事」。
- 虛線與實線的區別就是整篇的主軸：能算出來的用 `computed`，必須做事的才用 `effect`。

另外還有一條沒畫在圖上的線：商品清單的篩選與選取，涉及「來源一變就要重設、但使用者仍可手動覆寫」的狀態，這是 `linkedSignal` 的位置，後面獨立一章。

# signal：可寫的響應式狀態

signal 是一個「裝著值的盒子」：讀取它時，框架會記下「誰讀了我」；寫入它時，框架會通知「那些讀過我的人」。這兩件事合起來，就是前一章對照到的行為差異的來源。下面從最小用法開始，接著講兩個初學者最常踩的洞：就地修改陣列與物件（`push`）造成的「改了但沒反應」，以及忘記加括號；最後談怎麼把可寫的狀態包起來，只對外開放唯讀。

## 建立、讀取、set 與 update

signal 用 `signal(初始值)` 建立。讀取是呼叫它（加括號），寫入有兩個方法：`set(新值)` 直接取代，`update(舊值 => 新值)` 依舊值算新值。以下是 Node 腳本，直接用 22.2.7 的 `@angular/core` 跑，不需要瀏覽器：

```js signal-basics.mjs 頂端的 import
import { signal, computed, linkedSignal, untracked } from '@angular/core';
```

```js signal-basics.mjs
console.log('--- 1 signal 基本');
const qty = signal(2);
console.log('read', qty());
qty.set(3); console.log('set', qty());
qty.update(n => n + 1); console.log('update', qty());
console.log('typeof', typeof qty, 'hasSet', typeof qty.set, 'asReadonly hasSet', typeof qty.asReadonly().set);
```

```text Node 輸出
--- 1 signal 基本
read 2
set 3
update 4
typeof function hasSet function asReadonly hasSet undefined
```

**解析**

- `signal(2)` 回傳的是一個函式：呼叫它得到目前的值，所以 `qty()` 是 2。函式身上還掛了 `set`、`update`、`asReadonly` 等方法，這就是為什麼 `typeof qty` 是 `function`，而 `typeof qty.set` 也是 `function`。
- `qty.set(3)` 是「直接換成 3」；`qty.update(n => n + 1)` 是「拿現在的值算出新值」。需要依舊值算新值時一律用 `update`，不要寫成 `qty.set(qty() + 1)`：兩者在單一同步流程裡結果相同，但 `update` 的意圖更清楚，在函式式的更新（陣列、物件）時也不用重複讀取。
- 為什麼讀取要加括號？因為框架必須在你讀取的**當下**介入，才能記錄依賴。屬性存取（`qty.value`）也能辦到，但 Angular 選了函式呼叫，讓「這是一個響應式的讀取」在原始碼裡一眼就能看出來；你會在模板裡看到 `cart.total()` 而不是 `cart.total`。
- 最後一行：`qty.asReadonly()` 回傳的版本沒有 `set`（`typeof` 是 `undefined`），這個等一下在「對外只暴露唯讀」會用到。

TypeScript 這邊，`signal(2)` 的型別是 `WritableSignal<number>`；只能讀的版本叫 `Signal<number>`。兩者差在有沒有 `set`、`update`。故意寫錯時，編譯期會報如下錯誤：

```text 編譯錯誤（節錄）
this.total.set(5); // total 的型別是 Signal<number>
→ error TS2339: Property 'set' does not exist on type 'Signal<number>'.

this.qty.set('3'); // qty 是 WritableSignal<number>
→ error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
```

- 第一個錯誤告訴你：宣告成 `Signal<T>` 的東西不能寫。`computed` 回傳的就是 `Signal<T>`，所以衍生值天生唯讀，你不會不小心去改它。
- 第二個錯誤是 `set` 的參數型別跟著 signal 的型別走：`signal(1)` 推導成 `number`，塞字串進去編譯就擋下來。需要更寬的型別時要明寫，例如 `signal<number | null>(null)`。

## 相等判斷與不可變更新

signal 在 `set` 的時候會比較新舊值：如果認為「沒變」，就不通知任何人。預設的比較是 `Object.is`（原始型別比值，物件與陣列比參照）。這個設計讓「改了同一個值」不會觸發多餘的更新，但也帶來一個必須記住的規則：**陣列與物件要換成新的，不要就地修改**。

用一個只有一個元素的購物車明細示範兩種寫法，下面這段 Node 腳本的重點在最後三行：

```js signal-equality.mjs
console.log('--- 3 相等判斷：Object.is');
const cart = signal([{ sku: 'TEA-01', qty: 1 }]);
let n = 0;
const count = computed(() => { n++; return cart().length; });
count(); console.log('初次 n =', n);
cart().push({ sku: 'POT-02', qty: 1 });
console.log('就地 push 後讀', count(), 'n =', n, '（沒有重算，仍是 1）');
cart.set([...cart(), { sku: 'CUP-05', qty: 1 }]);
console.log('不可變更新後讀', count(), 'n =', n);
```

```text Node 輸出
--- 3 相等判斷：Object.is
初次 n = 1
就地 push 後讀 1 n = 1 （沒有重算，仍是 1）
不可變更新後讀 3 n = 2
```

**解析**

- `count` 是依賴 `cart` 的衍生值（它的細節下一章講），`n` 記錄它重算了幾次。第一次讀取算了一次，`n = 1`。
- `cart().push(...)` 直接在原本的陣列上塞一個元素。陣列的內容已經有兩筆了，但 signal 裡裝的還是同一個陣列物件，`Object.is` 認為沒變，所以沒有通知；`count()` 仍然讀到快取的 1，`n` 沒增加。**資料已經改了，畫面與衍生值卻是舊的**：這就是「就地修改」的後果。
- `cart.set([...cart(), 新項目])` 先展開舊陣列、再接上新項目，得到一個全新的陣列物件；`Object.is` 判斷不同，通知了依賴方，`count()` 重算得 3（前面就地 push 進去的那一筆這時也一併算進去了，所以是 3 不是 2），`n = 2`。
- 這就是為什麼 `CartState` 的所有寫入都用 `update(list => list.map(...))`、`list.filter(...)`、`[...list, 新項目]` 這類回傳新陣列的寫法：下一章會看到完整的類別。
- TypeScript 可以幫你擋掉大部分的就地修改：把 signal 宣告成 `signal<readonly CartLine[]>([])`，讀出來的型別是 `readonly CartLine[]`，呼叫 `push` 時編譯器就報錯：

```text 編譯錯誤（節錄）
this.lines().push({ sku: 'x', qty: 1 });
→ error TS2339: Property 'push' does not exist on type 'readonly { sku: string; qty: number; }[]'.
```

- 但要記得：`readonly` 只存在於型別層。用 `(cart.lines() as any).push({})` 繞過型別時，執行期仍會成功、沒有任何錯誤（輸出是「push 成功（readonly 只是型別層）」）。所以這是靠型別幫你守的紀律，不是執行期的保護。

如果你的資料結構本來就是值語意（例如座標 `{ x, y }`），每次都換成新物件又希望「內容相同就不通知」，可以自訂比較函式。`signal` 的第二個參數 `equal` 就是做這件事：

```js signal-custom-equal.mjs
console.log('--- 5 自訂 equal');
const pos = signal({ x: 1, y: 1 }, { equal: (a, b) => a.x === b.x && a.y === b.y });
let pn = 0;
const px = computed(() => { pn++; return pos().x; });
px(); pos.set({ x: 1, y: 1 }); px(); console.log('equal 認為相同，pn =', pn);
pos.set({ x: 2, y: 1 }); px(); console.log('改 x，pn =', pn);
```

```text Node 輸出
--- 5 自訂 equal
equal 認為相同，pn = 1
改 x，pn = 2
```

- `equal: (a, b) => a.x === b.x && a.y === b.y` 讓內容相同的新物件被視為「沒變」。`pos.set({ x: 1, y: 1 })` 之後讀 `px()`，`pn` 仍是 1（沒有重算）；把 `x` 改成 2，才重算，`pn = 2`。
- 什麼時候用：值很小、更新很頻繁、而且內容相同的更新很常見（例如滑鼠位置、輪詢回來的資料）。
- 什麼時候不要用：資料很大時，深度比較本身就是成本；預設的 `Object.is` 加不可變更新通常更便宜、更容易推理。購物車的 `lines` 因此也不用自訂 `equal`。

## 對外只暴露唯讀

一個類別裡的狀態，通常只有它自己的方法可以改；外面的人應該只能讀。signal 的做法是：內部持有可寫的 `WritableSignal`，對外給 `asReadonly()` 的版本，型別是 `Signal<T>`：

```ts src/app/cart/qty-box.ts
import { computed, signal } from '@angular/core';

// 外部只能讀、不能寫：內部用可寫的 signal，對外給 asReadonly 的版本
export class QtyBox {
  private readonly _qty = signal(1);
  readonly qty = this._qty.asReadonly();
  readonly doubled = computed(() => this._qty() * 2);

  inc(): void {
    this._qty.update((n) => n + 1);
  }
}

const box = new QtyBox();
box.inc();
console.log('qty =', box.qty(), 'doubled =', box.doubled());
console.log('對外沒有 set：', typeof (box.qty as any).set);
// box.qty.set(9); // TS2339: Property 'set' does not exist on type 'Signal<number>'.
```

```text Node 輸出
qty = 2 doubled = 4
對外沒有 set： undefined
```

**解析**

- `_qty` 是私有的可寫 signal；`qty` 是它的唯讀視圖，兩者背後是同一份值：`inc()` 改了 `_qty`，外面讀 `box.qty()` 立刻得到 2。
- 外面想寫會被編譯器擋下：最後那行被註解掉的 `box.qty.set(9)` 取消註解後的錯誤是 `TS2339: Property 'set' does not exist on type 'Signal<number>'`（和前面是同一種錯誤）。
- 執行時也一樣：`qty` 的 `typeof set` 是 `undefined`，沒有後門。
- `doubled` 直接讀 `_qty()`，不用繞一圈讀唯讀視圖；兩者都能被追蹤。
- 這個寫法讓「誰能改狀態」變成型別可檢查的事：想知道購物車的數量被哪些程式碼改過，只需要找 `QtyBox` 的方法，不用搜遍整個專案。
- 本篇的 `CartState` 沒有這樣包，是因為它的 `lines` 與 `couponCode` 刻意設計成「元件可以直接設值」（優惠碼輸入框直接寫入）；如果你的類別要避免外部直接寫入，就用這個模式。取捨在最後一章討論。

## 忘記加括號：編譯器怎麼提醒你

signal 的讀取一定要加括號。初學者最常見的錯是在模板或程式碼裡漏掉。這類錯誤在 22.2.7 有好幾道防線，故意寫錯時，編譯期會回報：

```ts src/app/sneg/sneg.ts（故意寫錯的版本）
@Component({
  selector: 'app-sneg',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>{{ total }}</p>
    @if (isEmpty) {
      <p>空的</p>
    }
    <button [disabled]="isEmpty">送出</button>
    <p>{{ qty > 1 ? '多件' : '單件' }}</p>
    <p>{{ total() }}</p>
  `,
})
export class Sneg {
  readonly qty = signal(1);
  readonly lines = signal<readonly string[]>([]);
  readonly isEmpty = computed(() => this.lines().length === 0);
  readonly total = computed(() => this.qty() * 450);
}
```

```text 編譯輸出（節錄）
src/app/sneg/sneg.ts:8:10 - error TS2774: This condition will always return true since this function is always defined. Did you mean to call it instead?
 @if (isEmpty) { <p>空的</p> }

src/app/sneg/sneg.ts:10:11 - error TS2365: Operator '>' cannot be applied to types 'WritableSignal<number>' and 'number'.
 <p>{{ qty > 1 ? '多件' : '單件' }}</p>

src/app/sneg/sneg.ts:7:11 - warning NG8109: NG8109: total is a function and should be invoked: total()}.
 <p>{{ total }}</p>

src/app/sneg/sneg.ts:8:10 - warning NG8109: NG8109: isEmpty is a function and should be invoked: isEmpty()}.
 @if (isEmpty) { <p>空的</p> }

src/app/sneg/sneg.ts:9:25 - warning NG8109: NG8109: isEmpty is a function and should be invoked: isEmpty()}.
 <button [disabled]="isEmpty">送出</button>

src/app/sneg/sneg.ts:7:11 - warning NG8117: NG8117: Function in text interpolation should be invoked: total().
 <p>{{ total }}</p>
```

全部加上呼叫括號之後，同一份模板會通過編譯：

```ts src/app/sneg/sneg.ok.ts（對：每個 signal 都加括號）
@Component({
  selector: 'app-sneg',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>{{ total() }}</p>
    @if (isEmpty()) {
      <p>空的</p>
    }
    <button [disabled]="isEmpty()">送出</button>
    <p>{{ qty() > 1 ? '多件' : '單件' }}</p>
  `,
})
export class SnegOk {
  readonly qty = signal(1);
  readonly lines = signal<readonly string[]>([]);
  readonly isEmpty = computed(() => this.lines().length === 0);
  readonly total = computed(() => this.qty() * 450);
}
```

**解析**

- 這四種錯誤是因為「signal 就是函式」：`isEmpty` 沒加括號就是「一個函式值」，函式永遠是真值，所以 `@if (isEmpty)` 條件恆為真（`strictTemplates` 開啟時是 `TS2774` 錯誤）；`qty > 1` 是在比較函式與數字，型別不合（`TS2365`）。正確寫法一律呼叫：`isEmpty()`、`qty()`、`total()`。
- `NG8109` 與 `NG8117` 是 Angular 的擴充診斷（Extended Diagnostics），在 22.2.7 預設是**警告**，不是錯誤。這點很重要：只加括號與否的漏失，如果值剛好能通過型別檢查（例如把整個 signal 直接插值顯示，或傳給接受任何型別的屬性），建置會過關，畫面上卻會顯示函式的原始碼文字，或屬性被設成一個函式。所以這兩個警告看到就要處理，不要放著。
- `[disabled]="isEmpty"` 那一行只有警告沒有錯誤，NG8109 對 `[disabled]` 這種接受任意值的屬性特別危險：編譯能過，但傳進去的是函式（真值），按鈕多半會被當成停用（依 JavaScript 真值規則）。改成 `[disabled]="isEmpty()"` 才會依布林結果停用。
- 同一個類別在**程式碼**裡漏括號也會被型別系統抓到：`this.qty * 2` 是 `TS2362: The left-hand side of an arithmetic operation must be of type 'any', 'number', 'bigint' or an enum type.`。
- 小結：型別系統加擴充診斷，把「忘記括號」大部分攔了下來；但只有警告的那一類要靠你在建置輸出裡看。

## 模板怎麼讀 signal：反應式的讀取

signal 有「在哪裡讀取才會被追蹤」的概念，後面的 `computed` 與 `effect` 也依同一套規則，先在模板這一端建立直覺。模板在這裡是一個反應式環境：模板表達式裡讀了哪些 signal，框架就記下「這個元件的這一段模板依賴它們」，它們變動時才重新檢查這個元件。開頭的 `sigcart.ts` 就是這樣：`subtotal()` 一變，畫面自動更新，不需要訂閱、取消訂閱。

- 反過來說，**模板沒有讀的 signal，改了也不會刷新畫面**。例如你在類別裡多宣告一個 `note = signal('')`，但模板與任何 computed 都沒讀它，`note.set('x')` 就不會讓畫面做任何事。間接的依賴也算：模板讀 `visible()`，`visible` 是讀了 `keyword()` 的 computed，所以 `keyword` 一變，`visible` 重算，`visible` 的值變了，模板才更新。
- 條件分支裡的讀取是動態的：`@if (cart.isEmpty()) {…} @else {…}`，只有被執行到的那個分支裡讀的 signal 會被追蹤。
- 元件類別的方法（例如事件處理器 `addPicked()`）不是反應式環境：在裡面讀 signal 只是拿到目前的值，不會建立任何依賴。事件處理器要的是「現在的值」，所以這正是你要的行為。
- 這個「在反應式環境裡讀才追蹤」的規則，是 `computed`、`effect`、`linkedSignal` 共同的運作基礎，下一章開始逐個看它們怎麼用。

# computed：衍生狀態

購物車的小計、折扣、運費與應付金額，都是從明細與優惠碼「算出來」的。`computed` 就是為這種值而設計：你寫一個函式描述「怎麼算」，框架負責「什麼時候算」。它有四個性質，決定了怎麼用才對：惰性、有記憶、依賴動態追蹤、唯讀。下面逐一對照，再把這些性質用在 `CartState` 上。

## 惰性與記憶

`computed(() => …)` 在建立的時候**不會**執行那個函式；第一次有人讀它時才算，算完把結果記起來；只要它依賴的 signal 沒變，之後再讀都直接回傳記住的值。依賴一變，它只是被標成「過期」，等到下一次有人讀才重算。下面這段 Node 腳本用 `calls` 計數器把這幾個階段量出來：

```js computed-lazy.mjs
console.log('--- 2 computed 惰性與記憶');
let calls = 0;
const price = signal(450);
const amount = signal(2);
const subtotal = computed(() => { calls++; return price() * amount(); });
console.log('建立後 calls =', calls);
console.log('第一次讀', subtotal(), 'calls =', calls);
console.log('再讀兩次', subtotal(), subtotal(), 'calls =', calls);
amount.set(3);
console.log('改依賴後 calls =', calls, '（還沒讀）');
console.log('讀取', subtotal(), 'calls =', calls);
amount.set(3);
console.log('set 同值後讀取', subtotal(), 'calls =', calls);
```

```text Node 輸出
--- 2 computed 惰性與記憶
建立後 calls = 0
第一次讀 900 calls = 1
再讀兩次 900 900 calls = 1
改依賴後 calls = 1 （還沒讀）
讀取 1350 calls = 2
set 同值後讀取 1350 calls = 2
```

**解析**

- 建立後 `calls = 0`：沒人讀，就不算。這就是**惰性**（lazy）。對比 getter：getter 每次被讀都算；`computed` 只有在被需要時才算一次。
- 第一次讀得到 900（450 × 2），`calls = 1`；接著再讀兩次，`calls` 仍是 1，這就是**記憶**（memoization）。三個模板綁定讀同一個 `subtotal()`，只會算一次，本章開頭 `signal-total.ts` 的 `calls=2` 就是這個行為。
- `amount.set(3)` 之後 `calls` 還是 1：改依賴的當下沒有立刻重算，只是讓快取失效。等到下一行 `subtotal()` 讀取，才重算（得到 450 × 3 = 1350，`calls = 2`）。這表示：如果一個 computed 依賴的東西改了十次、期間沒人讀，它只會在最後被讀的時候算一次。
- 最後一行 `amount.set(3)` 設了「相同的值」：signal 用 `Object.is` 判斷沒變，不通知依賴方，所以再讀 `subtotal()` 仍是 `calls = 2`。這與上一章「相等判斷」是同一個機制。
- 實務含意：`computed` 裡放的計算可以放心地被多個地方讀取；不需要自己再包一層快取。反過來說，**不要在 computed 裡放有副作用的事**（發請求、寫 `localStorage`、計數），因為你無法預測它什麼時候被執行、被執行幾次。

## 動態依賴

`computed` 的依賴是每次執行時重新收集的：函式這一次實際讀到哪些 signal，哪些就是這一次的依賴。因此，沒有被執行到的分支裡的 signal 不算依賴，改它不會觸發重算。這叫**動態依賴**（dynamic dependencies）：

```js computed-dynamic.mjs
console.log('--- 6 動態依賴');
const useCoupon = signal(false);
const coupon = signal(100);
let dc = 0;
const discount = computed(() => { dc++; return useCoupon() ? coupon() : 0; });
discount(); console.log('初次 dc =', dc);
coupon.set(200); discount(); console.log('useCoupon=false 時改 coupon，dc =', dc, '（不重算）');
useCoupon.set(true); console.log('開啟後', discount(), 'dc =', dc);
coupon.set(300); console.log('開啟後改 coupon', discount(), 'dc =', dc);
```

```text Node 輸出
--- 6 動態依賴
初次 dc = 1
useCoupon=false 時改 coupon，dc = 1 （不重算）
開啟後 200 dc = 2
開啟後改 coupon 300 dc = 3
```

**解析**

- `discount` 的內容是 `useCoupon() ? coupon() : 0`。`useCoupon` 一開始是 `false`，所以第一次執行只讀了 `useCoupon`，沒讀到 `coupon`，這一次的依賴只有 `useCoupon` 一個。
- 在這個狀態下 `coupon.set(200)`：`discount` 沒有依賴它，所以不會被標成過期，`dc` 仍是 1。這就是第三行的「不重算」。
- `useCoupon.set(true)` 之後再讀，三元運算式走到另一邊、讀了 `coupon()`（已是 200），結果 200，`dc = 2`。這一次執行的依賴變成 `useCoupon` 與 `coupon` 兩個。
- 接著改 `coupon` 就會觸發重算（`dc = 3`，值 300）。
- 實務含意：你不用手動管理依賴。`CartState.shipping` 裡的 `this.isEmpty() || this.subtotal() - this.discount() >= …`，空購物車時 `||` 短路，`subtotal` 與 `discount` 根本沒被讀；購物車一旦非空，它們才成為依賴。
- 對比 React 的 `useMemo` 依賴陣列：你要自己列出依賴，漏列就會拿到過期的值，多列就多重算；signal 的依賴由實際執行結果決定，不會漏也不會多。

## 結果沒變就不往下傳，以及菱形依賴

`computed` 重算之後，如果新結果和舊結果「相等」（預設也是 `Object.is`），依賴它的下游**不會**被通知。這讓長長的依賴鏈在某一段結果沒變時提前停下來：

```js computed-cutoff.mjs
console.log('--- 4 computed 結果相同則下游不重算');
let down = 0;
const keyword = signal('王');
const trimmed = computed(() => keyword().trim());
const heavy = computed(() => { down++; return trimmed().toUpperCase(); });
heavy(); console.log('down =', down);
keyword.set('王 ');
console.log('trim 後相同，heavy =', heavy(), 'down =', down);
keyword.set('陳');
console.log('改成陳，heavy =', heavy(), 'down =', down);
```

```text Node 輸出
--- 4 computed 結果相同則下游不重算
down = 1
trim 後相同，heavy = 王 down = 1
改成陳，heavy = 陳 down = 2
```

**解析**

- `trimmed` 把關鍵字前後空白去掉，`heavy` 再依賴 `trimmed` 做一個假裝很重的運算（`down` 計數）。
- 關鍵字從 `'王'` 變成 `'王 '`（多一個空白），`keyword` 確實變了，所以 `trimmed` 會重算；但 `trim()` 之後還是 `'王'`，結果與上次相等，所以 `heavy` 不被通知，`down` 保持 1。
- 把關鍵字改成 `'陳'`，`trimmed` 的結果變了，`heavy` 才重算，`down = 2`。
- 這是把「中間的整理步驟」拆成獨立的 `computed` 的好處：搜尋框打了空白、大小寫不同，只要整理後的結果沒變，後面昂貴的篩選就不會重跑。

再看一種容易讓人擔心的結構，**菱形依賴**（diamond dependency）：`d` 同時依賴 `b` 與 `c`，而 `b`、`c` 又都依賴 `a`。傳統的事件式寫法在 `a` 變動時，可能先讓 `d` 看到「`b` 已更新、`c` 還是舊的」這種中間狀態，也就是 glitch。

```js computed-diamond.mjs
console.log('--- 7 菱形依賴：沒有 glitch');
const a = signal(1);
const b = computed(() => a() * 2);
const c = computed(() => a() * 3);
const log = [];
const d = computed(() => { const v = `${b()}-${c()}`; log.push(v); return v; });
d(); a.set(2); d();
console.log(log);
```

```text Node 輸出
--- 7 菱形依賴：沒有 glitch
[ '2-3', '4-6' ]
```

**解析**

- `log` 記錄 `d` 每次重算看到的 `b` 與 `c`：第一次是 `a = 1` 的 `2-3`；`a.set(2)` 之後是 `4-6`，兩個值**同時**更新。沒有出現 `4-3` 或 `2-6` 這樣只更新一半的中間狀態。
- 原因：signal 的設計是在讀取時才確認依賴是否過期、再算出最新值（pull），而不是在寫入時一路推播給下游（push）；所以 `d` 讀到的 `b` 與 `c` 一定是同一個 `a` 版本算出來的。結論以上面的輸出為準。
- 實務含意：購物車的 `total` 同時依賴 `subtotal`、`discount`、`shipping`，而這三個又互相依賴；你不需要擔心某一瞬間 `total` 讀到不一致的值，這個保證是 signal 提供的。

## computed 的限制：不能寫入、不能循環、例外會被快取

`computed` 的函式必須是「純的」：只讀、只算、回傳值。框架用幾個執行期的檢查強制這一點。以下三個執行時都會觸發。

**限制一：不能在 computed 裡寫入 signal**

```js computed-write.mjs
console.log('--- 8 computed 內寫入 signal');
const cartFlag = signal(0);
const bad = computed(() => { cartFlag.set(1); return 1; });
try { bad(); } catch (e) { console.log(e.name, '|', e.message); }
```

```text 瀏覽器輸出（開發模式）
NG0600: Writing to signals is not allowed in a `computed`. Signal: 'cartFlag'. Find more at https://v22.angular.dev/errors/NG0600
```

- 在 `computed` 裡呼叫 `cartFlag.set(1)`，讀取時就拋 `NG0600`；瀏覽器開發模式會顯示上面的完整訊息。
- 若只在 Node 單獨載入 `@angular/core`，同一個錯誤可能只有 `Error`、訊息是空字串（見上面 `computed-write.mjs` 的 `Error | `）。要看到 `NG0600` 的完整說明，以瀏覽器的開發模式為準。
- 原因：`computed` 的結果要由依賴「推導」出來；如果計算過程還能改別的 signal，依賴圖就會出現「算的過程中改了自己的上游」，整個一致性保證就垮了。

**限制二：不能有循環依賴**

```js computed-cycle.mjs
console.log('--- 9 循環');
const x = signal(1);
const ping = computed(() => pong() + x());
const pong = computed(() => ping() + 1);
try { ping(); } catch (e) { console.log(e.name, '|', e.message); }
```

```text Node 輸出
--- 9 循環
Error | Detected cycle in computations.
```

- `ping` 依賴 `pong`、`pong` 又依賴 `ping`，一讀就拋 `Detected cycle in computations.`，不會無限遞迴把頁面卡死。
- 這個錯誤訊息在 Node 執行時會直接拋出；它沒有 `NG0xxx` 錯誤碼。

**限制三：例外會被快取**

```js computed-error.mjs
console.log('--- 10 例外會被快取');
const boom = signal(0);
let bc = 0;
const risky = computed(() => { bc++; if (boom() === 0) throw new Error('除以零'); return 10 / boom(); });
for (let i = 0; i < 2; i++) { try { risky(); } catch (e) { console.log('第', i + 1, '次', e.message, 'bc =', bc); } }
boom.set(5); console.log('修好後', risky(), 'bc =', bc);
```

```text Node 輸出
--- 10 例外會被快取
第 1 次 除以零 bc = 1
第 2 次 除以零 bc = 1
修好後 2 bc = 2
```

- `risky` 在 `boom() === 0` 時拋例外。第一次讀拋出，`bc = 1`；第二次讀**再次拋出同一個例外，但函式沒有重新執行**（`bc` 仍是 1）：例外和一般的值一樣被快取了。
- 依賴 `boom` 改成 5 之後才會重算（`bc = 2`），得到 2。
- 實務含意：不要拿 `computed` 當「每次都重試」的工具，它的行為是「依賴沒變，結果（包含例外）就不變」。也不要期待在 `try/catch` 外面多讀幾次就能讓它恢復。

## 不追蹤的讀取：untracked

有時 `computed`（或後面的 `effect`）裡需要讀一個 signal 的**當下值**，但不希望它成為依賴。`untracked(() => …)` 在這個函式裡讀取，不會被記錄為依賴：

```js computed-untracked.mjs
console.log('--- 11 untracked');
const priceU = signal(100); const fee = signal(10);
let uc = 0;
const total = computed(() => { uc++; return priceU() + untracked(fee); });
total(); fee.set(20); console.log('改 fee（untracked）後', total(), 'uc =', uc);
priceU.set(200); console.log('改 price 後', total(), 'uc =', uc);
```

```text Node 輸出
--- 11 untracked
改 fee（untracked）後 110 uc = 1
改 price 後 220 uc = 2
```

**解析**

- `total` 讀 `priceU()`（會追蹤）與 `untracked(fee)`（不追蹤）。把 `fee` 改成 20 之後，`total` 沒有被標過期，再讀仍是舊的 110，`uc = 1`。
- 改 `price` 才觸發重算，這時才拿到 `fee` 的最新值 20，所以是 200 + 20 = 220，`uc = 2`。這個結果說明了代價：被 `untracked` 讀的值**可能在畫面上是舊的**，直到別的依賴觸發重算。
- 什麼時候用：你確定那個值不該觸發重算（例如 effect 裡只想在「某個條件變」時記錄一次當下的使用者編號）。
- 什麼時候不要用：只是為了「讓警告消失」。如果你發現自己常需要 `untracked`，多半是狀態的切分有問題。

## 組裝購物車的狀態：CartState

前面的零件可以組成購物車的狀態類別了。先看領域模型：商品、明細的型別，以及優惠碼與運費的規則。這個檔案是純資料與純函式，完全不依賴 Angular：

```ts src/app/cart/cart-model.ts
// cart-model.ts —— 購物車的領域模型：純資料與純函式，不依賴 Angular
export interface Product {
  readonly sku: string;
  readonly name: string;
  readonly price: number;
}

export interface CartLine {
  readonly sku: string;
  readonly name: string;
  readonly price: number;
  readonly qty: number;
}

export const catalog: readonly Product[] = [
  { sku: 'TEA-01', name: '烏龍茶葉', price: 450 },
  { sku: 'TEA-03', name: '紅茶包', price: 280 },
  { sku: 'POT-02', name: '陶壺', price: 480 },
  { sku: 'CUP-05', name: '茶杯組', price: 560 },
];

export const FREE_SHIPPING_FROM = 1000; // 折扣後滿 1000 免運
export const SHIPPING_FEE = 80;

// 優惠碼：TEA10 打九折（四捨五入）；OFF100 折 100 元，但小計要滿 500
export const couponDiscount = (code: string, subtotal: number): number => {
  switch (code.trim().toUpperCase()) {
    case 'TEA10':
    return Math.round(subtotal * 0.1);
    case 'OFF100':
    return subtotal >= 500 ? 100 : 0;
    default:
    return 0;
  }
};
```

- `Product` 與 `CartLine` 的欄位全部 `readonly`：明細的一筆資料不會被就地修改，要改就換一筆新的。
- `couponDiscount` 是純函式：輸入優惠碼與小計，輸出折扣金額；`trim().toUpperCase()` 讓 `' off100 '` 與 `'OFF100'` 視為同一個碼。把規則放在這裡而不是 `computed` 裡，是為了讓它能單獨被測試（不需要建立 signal）。
- 運費門檻與費用是具名常數，而不是散在三處的 `1000` 與 `80`。

接著是狀態類別。它只是一個普通的類別（沒有 `@Injectable`，沒有裝飾器），裡面放 signal 與 computed：

```ts src/app/cart/cart-state.ts
// cart-state.ts —— 購物車狀態：一個普通類別，裡面放 signal 與 computed
import { computed, signal } from '@angular/core';
import { FREE_SHIPPING_FROM, SHIPPING_FEE, couponDiscount, type CartLine, type Product } from './cart-model';

export class CartState {
  // 唯一的真實來源：整份明細，每次都換成新陣列
  readonly lines = signal<readonly CartLine[]>([]);
  readonly couponCode = signal('');

  // 以下全部是衍生值，沒有任何一個是「另外存一份再同步」
  readonly isEmpty = computed(() => this.lines().length === 0);
  readonly itemCount = computed(() => this.lines().reduce((n, l) => n + l.qty, 0));
  readonly subtotal = computed(() => this.lines().reduce((sum, l) => sum + l.price * l.qty, 0));
  readonly discount = computed(() => couponDiscount(this.couponCode(), this.subtotal()));
  readonly shipping = computed(() =>
  this.isEmpty() || this.subtotal() - this.discount() >= FREE_SHIPPING_FROM ? 0 : SHIPPING_FEE,
  );
  readonly total = computed(() => this.subtotal() - this.discount() + this.shipping());

  add(product: Product, qty = 1): void {
    this.lines.update((list) =>
    list.some((l) => l.sku === product.sku)
    ? list.map((l) => (l.sku === product.sku ? { ...l, qty: l.qty + qty } : l))
    : [...list, { ...product, qty }],
    );
  }

  setQty(sku: string, qty: number): void {
    this.lines.update((list) =>
    qty <= 0 ? list.filter((l) => l.sku !== sku) : list.map((l) => (l.sku === sku ? { ...l, qty } : l)),
    );
  }

  remove(sku: string): void {
    this.setQty(sku, 0);
  }

  clear(): void {
    this.lines.set([]);
    this.couponCode.set('');
  }
}
```

**解析**

- 只有兩個來源 signal：`lines`（整份明細）與 `couponCode`。其餘六個（`isEmpty`、`itemCount`、`subtotal`、`discount`、`shipping`、`total`）全是 `computed`，沒有任何一個是「另外存一份」的欄位。這就是「單一真實來源」：不會出現「明細改了但小計忘了同步」這種錯誤，因為根本沒有可以忘記同步的東西。
- 衍生值的依賴順序是由讀取決定的，你不用手動排序：`total` 讀 `subtotal`、`discount`、`shipping`；`shipping` 讀 `isEmpty`、`subtotal`、`discount`；宣告順序也沒有關係，只是我按依賴順序寫起來比較好讀。
- 寫入集中在四個方法：`add`、`setQty`、`remove`、`clear`。每個都是 `update(list => 回傳新陣列)`：`add` 在已有同商品時用 `map` 累加數量，沒有時用 `[...list, { ...product, qty }]` 接上新項目；`setQty` 在數量 ≤ 0 時用 `filter` 移除，否則 `map` 替換；`remove` 只是 `setQty(sku, 0)`。這就是上一章「不可變更新」的實際應用。
- `shipping` 的條件是「空購物車免運，否則折扣後的小計滿門檻才免運」；注意是**折扣後**。這個細節會產生一個有趣的結果，下面的邊界測試會看到。

`CartState` 不依賴元件，可直接在 Node 跑，不需要瀏覽器。以下腳本模擬一連串的使用者操作，每一步印出六個衍生值中的五個：

```ts cart-test.ts
import { CartState } from '../src/app/cart/cart-state';
import { catalog, couponDiscount } from '../src/app/cart/cart-model';
import { effect } from '@angular/core';

const cart = new CartState();
const [oolong, black, pot] = catalog;
const show = (label: string) =>
console.log(label.padEnd(18), JSON.stringify({ n: cart.itemCount(), sub: cart.subtotal(), disc: cart.discount(), ship: cart.shipping(), total: cart.total() }));

show('空購物車');
cart.add(black!, 2); show('紅茶包 ×2');
cart.add(oolong!); show('+烏龍 ×1');
cart.add(oolong!); show('+烏龍 再 ×1');
cart.couponCode.set('tea10'); show('優惠碼 tea10');
cart.couponCode.set('OFF100'); show('優惠碼 OFF100');
cart.add(pot!); show('+陶壺');
cart.setQty('TEA-03', 0); show('移除紅茶包');
cart.couponCode.set('');
cart.setQty('TEA-01', 1); show('烏龍 ×1');
cart.clear(); show('清空');
console.log('couponDiscount OFF100 @499 =', couponDiscount('OFF100', 499));
const before = cart.lines();
cart.add(oolong!);
console.log('lines 換成新陣列？', before !== cart.lines());
try { (cart.lines() as any).push({}); console.log('push 成功（readonly 只是型別層）'); } catch (e: any) { console.log('push 錯誤', e.message); }
```

```text Node 輸出
空購物車 {"n":0,"sub":0,"disc":0,"ship":0,"total":0}
紅茶包 ×2 {"n":2,"sub":560,"disc":0,"ship":80,"total":640}
+烏龍 ×1 {"n":3,"sub":1010,"disc":0,"ship":0,"total":1010}
+烏龍 再 ×1 {"n":4,"sub":1460,"disc":0,"ship":0,"total":1460}
優惠碼 tea10 {"n":4,"sub":1460,"disc":146,"ship":0,"total":1314}
優惠碼 OFF100 {"n":4,"sub":1460,"disc":100,"ship":0,"total":1360}
+陶壺 {"n":5,"sub":1940,"disc":100,"ship":0,"total":1840}
移除紅茶包 {"n":3,"sub":1380,"disc":100,"ship":0,"total":1280}
烏龍 ×1 {"n":2,"sub":930,"disc":0,"ship":80,"total":1010}
清空 {"n":0,"sub":0,"disc":0,"ship":0,"total":0}
couponDiscount OFF100 @499 = 0
lines 換成新陣列？ true
push 成功（readonly 只是型別層）
```

**解析**

- 空購物車：全是 0，運費也是 0（`isEmpty` 為真時不收運費）。
- 紅茶包 ×2：小計 560，滿不了 1000，收運費 80，應付 640。
- 加一個烏龍：小計 1010，折扣後 ≥ 1000，運費變 0，應付 1010。**同樣是運費這個衍生值，因為它依賴的小計變了，自動從 80 變 0**，沒有任何一行程式碼去「更新運費」。
- `tea10`：1460 的九折，折扣 146，應付 1314。接著換成 `OFF100`：折扣 100，應付 1360。優惠碼的兩個規則由 `couponDiscount` 處理，`discount` 只負責讀來源、呼叫它。
- 加陶壺（`n = 5`）、移除紅茶包（`n = 3`）：優惠碼 `OFF100` 在移除後仍有效（折扣 100），小計 1380，折扣後 1280 仍 ≥ 1000，運費 0。
- 優惠碼清空、烏龍剩 1：小計 930（烏龍 450 加陶壺 480），收運費 80，應付 1010。
- 清空：`clear()` 同時清掉明細與優惠碼，全部歸零。
- `OFF100 @499 = 0`：小計未滿 500，優惠碼不生效。
- 最後兩行驗證上一章的內容：`add` 之後 `lines()` 是新陣列（`true`）；用 `as any` 繞過 `readonly` 去 `push`，執行時成功，說明保護只在型別層。

「折扣後才判斷免運」的邊界值得單獨看一下。小計剛好 1010（剛過門檻）時，再套 `OFF100`：

```ts cart-edge.ts
import { CartState } from '../src/app/cart/cart-state';
import { catalog } from '../src/app/cart/cart-model';

const cart = new CartState();
const [oolong, black] = catalog;
cart.add(black!, 2);
cart.add(oolong!);
const show = (l: string) => console.log(l.padEnd(14), JSON.stringify({ sub: cart.subtotal(), disc: cart.discount(), ship: cart.shipping(), total: cart.total() }));
show('小計 1010');
cart.couponCode.set('OFF100');
show('+ OFF100');
cart.couponCode.set(' off100 ');
show('空白與大小寫');
cart.couponCode.set('NOPE');
show('無效碼');
```

```text Node 輸出
小計 1010 {"sub":1010,"disc":0,"ship":0,"total":1010}
+ OFF100 {"sub":1010,"disc":100,"ship":80,"total":990}
空白與大小寫 {"sub":1010,"disc":100,"ship":80,"total":990}
無效碼 {"sub":1010,"disc":0,"ship":0,"total":1010}
```

- 小計 1010 時本來免運；套用 `OFF100` 之後折扣後只剩 910，跌破門檻，運費 80 又出現，應付 990：折扣只省了 20 元（1010 到 990），不是 100。這是**業務規則**的結果，不是 signal 的問題；但它說明了為什麼衍生值要用 `computed` 而不是手動維護：一個優惠碼的輸入，同時改變了 `discount` 與 `shipping` 兩個值，手動同步很容易漏掉其中一個。
- `' off100 '`（前後空白、小寫）與 `'OFF100'` 結果相同，驗證 `trim().toUpperCase()` 有效；`NOPE` 這種無效碼折扣為 0，運費恢復免運。
- 這些腳本沒有碰 DOM、沒有元件、沒有注入器，單純是「signal 的值」。這是 signal 加純類別的好處：**狀態的邏輯可以脫離畫面單獨測試**。

# effect：副作用，不是衍生

`effect` 是 signal 家族裡最容易被誤用的一個。它的用途很窄：當某些 signal 變動時，「做一件事」，而那件事發生在框架之外，例如寫入 `localStorage`、改 `document.title`、呼叫第三方函式庫、寫 log。它不是用來「算出另一個值」的，那是 `computed` 的工作。下面先看執行時機與壽命，再看它對 signal 的讀與寫有哪些規則，最後用反例說明為什麼「用 effect 同步衍生值」是錯的。

## effect 做什麼、什麼時候跑

下面是用來觀察 effect 行為的元件骨架。它有一個 `qty` signal，建構子裡建立一個 effect 讀它並記錄；模板也會記錄自己被檢查了一次。後面所有 effect 實驗都從這個元件的 `run()` 方法裡進行：

```ts src/app/cart/effect-lab.ts（骨架）
import { Component, Injector, computed, effect, inject, linkedSignal, signal, untracked, ChangeDetectionStrategy, debounced } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { Subject, BehaviorSubject } from 'rxjs';

declare const window: any;
const tick = (ms = 60) => new Promise((r) => setTimeout(r, ms));

@Component({
  selector: 'app-effect-timing-demo',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>{{ trace('template') }}數量 {{ qty() }}</p>`,
})
export class EffectTimingDemo {
  readonly log: string[] = (window.__lifecycleLog = []);
  readonly qty = signal(1);
  readonly other = signal('a');
  private readonly injector = inject(Injector);

  constructor() {
    window.__demo = this;
    effect(() => this.log.push('effect 讀到 ' + this.qty()));
    this.log.push('建構子結束');
  }

  trace(name: string): string {
    this.log.push(name);
    return '';
  }
```

載入頁面之後，記錄是：

```text 瀏覽器輸出
["建構子結束", "effect 讀到 1", "template"]
```

**解析**

- effect 在建構子裡建立，但**建構子結束時它還沒有跑**：記錄裡「建構子結束」排在「effect 讀到 1」前面。effect 是在稍後的變更偵測階段執行的。
- 而且在**元件的模板被檢查之前**：「effect 讀到 1」排在「template」前面。放在元件裡的 effect，在這一次觀察裡先於同一個元件的模板執行。這是此元件的觀察結果；服務裡的 effect 與其他排程細節可能不同，不要把「effect 一定先於模板」當成保證。
- 為什麼不是同步？因為 effect 的設計是「批次、非同步」的：不要在你 `set` 的當下立刻執行，而是等框架的下一輪檢查再統一處理。接下來用實驗確認。

第一個實驗：連續 `set` 三次。

```ts effect-lab.ts（合併）
// A. 合併：連續 set 三次，effect 只跑一次
this.log.length = 0;
this.qty.set(2); this.qty.set(3); this.qty.set(4);
say('A set 完成後 log = ' + JSON.stringify(this.log));
await tick();
say('A 等一下後 log = ' + JSON.stringify(this.log));
```

```text 瀏覽器輸出
A set 完成後 log = []
A 等一下後 log = ["effect 讀到 4","template"]
```

**解析**

- 三次 `set(2)`、`set(3)`、`set(4)` 之後立刻看記錄：`[]`，effect 一次都沒有執行，驗證了「不是同步」。
- 等了 60 毫秒再看：只有一筆 `effect 讀到 4`，沒有 2 與 3。三次寫入被**合併**成一次執行，而且讀到的是最後的值。後面接著 `template`：模板也只被檢查了一次。
- 實務含意：不要在 effect 裡期待「看到每一次中間的變化」。effect 看到的是「穩定下來之後的狀態」。如果你需要處理每一次事件（例如記錄每一個按鍵），用事件處理器或 RxJS，不要用 effect。
- 另一個含意：在 `set` 之後立刻去讀 effect 的成果，會讀到舊的結果。這是下面「在 effect 裡寫 signal」那一節的反例的根源。

## effect 的壽命與清理

effect 會一直活著，直到它的「擁有者」被銷毀，或你手動停掉它。每次重新執行之前，以及被銷毀的時候，effect 可以先執行一個「清理函式」：把上一輪建立的計時器、監聽器收掉。這個清理函式透過 effect 的參數 `onCleanup` 註冊：

```ts effect-lab.ts（清理）
// G. cleanup
const keyword = signal('王');
const clog: string[] = [];
const ref2 = effect((onCleanup) => {
  const k = keyword();
  clog.push('start ' + k);
  onCleanup(() => clog.push('cleanup ' + k));
}, { injector: this.injector });
await tick(); keyword.set('陳'); await tick(); ref2.destroy();
say('G ' + JSON.stringify(clog));
```

```text 瀏覽器輸出
G ["start 王","cleanup 王","start 陳","cleanup 陳"]
```

**解析**

- `keyword` 一開始是 `'王'`：effect 跑了一輪，印 `start 王`，並註冊清理函式。
- 把 `keyword` 改成 `'陳'`：框架先執行上一輪註冊的清理函式（`cleanup 王`），再執行新的一輪（`start 陳`）。
- 最後呼叫 `ref2.destroy()` 停掉這個 effect：最後一輪的清理函式（`cleanup 陳`）也執行了。
- 所以清理函式有兩個時機：**下一輪執行之前**、**effect 被銷毀時**。凡是「建立了需要收掉的東西」，都放進 `onCleanup`：`setTimeout` 的 id、`addEventListener`、第三方元件的實例。
- `effect(...)` 的回傳值是 `EffectRef`，有 `destroy()` 可以手動停掉；一般情況不需要，因為 effect 預設會隨它的擁有者自動銷毀。

那麼「擁有者」是誰？下面再做一個實驗：一個元件裡放 effect，另一個放在 `providedIn: 'root'` 的服務裡，兩者讀同一個 signal；元件被 `@if` 移除之後，再改 signal，看誰還在跑：

```ts src/app/cart/effect-lifetime.ts
import { Component, Injectable, effect, inject, signal } from '@angular/core';

declare const window: any;

// 全域共用的 signal 與記錄
export const shared = signal(0);
const log = (window.__lifecycleLog = [] as string[]);

@Injectable({ providedIn: 'root' })
export class Auditor {
  // 服務裡的 effect：沒有元件可以掛，跟著根注入器
  constructor() {
    effect(() => log.push('服務 effect 讀到 ' + shared()));
  }
}

@Component({ selector: 'app-child', template: `<p>子元件</p>` })
export class Child {
  constructor() {
    effect((onCleanup) => {
      const v = shared();
      log.push('子元件 effect 讀到 ' + v);
      onCleanup(() => log.push('子元件 cleanup（上一輪是 ' + v + '）'));
    });
  }
}

@Component({
  selector: 'app-effect-child-host-demo',
  imports: [Child],
  template: `
    @if (show()) {
      <app-child />
    }
  `,
})
export class EffectChildHostDemo {
  readonly show = signal(true);
  private readonly auditor = inject(Auditor);
  constructor() {
    window.__demo = this;
    window.__shared = shared;
  }
}
```

```text 瀏覽器輸出
載入 ["服務 effect 讀到 0","子元件 effect 讀到 0"]
set(1) ["服務 effect 讀到 1","子元件 cleanup（上一輪是 0）","子元件 effect 讀到 1"]
移除子元件 ["子元件 cleanup（上一輪是 1）"]
set(2) ["服務 effect 讀到 2"]
Console：沒有錯誤
```

**解析**

- 元件裡的 effect：`set(1)` 時先清理上一輪（`cleanup 上一輪是 0`）再跑新一輪（`讀到 1`），和前一個實驗一樣；元件被 `@if` 移除的那一刻，執行了最後一次清理（`上一輪是 1`），之後 `set(2)` 就**不再**有「子元件」的記錄：effect 隨元件一起結束了，不需要手動 `destroy()`，也不會洩漏。
- 服務裡的 effect：`providedIn: 'root'` 的服務，建構子裡的 effect 沒有元件可以掛，壽命跟著根注入器，也就是整個應用程式的生命週期：即使子元件沒了，`set(2)` 它仍然記錄「服務 effect 讀到 2」。這是服務裡的 effect 需要特別小心的原因：它不會自己停，也不會因為使用它的畫面關閉而停。
- 服務是被 `Demo` 元件用 `inject(Auditor)` 取得之後才建立的（所以記錄裡服務的 effect 出現在載入的那一批裡）。如果沒有任何人注入它，服務根本不會被建立，effect 也就不存在。
- 型別裡有一個 `manualCleanup` 選項：預設 `false` 表示 effect 自動登記到目前的 `DestroyRef`，設成 `true` 才改成自己負責停止（依 22.2.7 型別說明）。
- 結論：把 effect 放在**使用它的元件**裡，壽命就和畫面一致；放在服務裡，等於宣告「這件事整個應用程式存活期間都要做」。

## 在注入內容之外建立 effect

`effect()` 建立時需要知道「擁有者」是誰（才能在銷毀時停止），這個資訊來自注入內容（Injection Context）。如果在沒有注入內容的地方呼叫，就會直接報錯：

```ts effect-lab.ts（NG0203）
// D. 在注入內容之外呼叫 effect
try { effect(() => {}); } catch (e: any) { say('D ' + e.name + ' | ' + e.message); }
const ref = effect(() => {}, { injector: this.injector });
say('D 帶 injector 就可以：' + typeof ref.destroy);
ref.destroy();
```

```text 瀏覽器輸出
D Error | NG0203: effect() can only be used within an injection context such as a constructor, a factory function, a field initializer, or a function used with `runInInjectionContext`. Find more at https://v22.angular.dev/errors/NG0203
D 帶 injector 就可以：function
```

**解析**

- `run()` 是一個普通的非同步方法，不在注入內容裡，所以 `effect(() => {})` 拋出 `NG0203`。錯誤訊息自己列出了合法的位置：建構子、工廠函式、欄位初始值、或透過 `runInInjectionContext` 呼叫的函式。
- 解法是明確傳入 `injector`：`effect(fn, { injector: this.injector })`，其中 `injector` 是在欄位初始值或建構子裡用 `inject(Injector)` 先存起來的。這次成功了，回傳值有 `destroy`（印出 `function`）。
- 實務含意：不要在事件處理器、`setTimeout` 回呼或 `ngOnInit` 裡臨時建立 effect。把 effect 放在建構子或欄位初始值；真要晚一點才建立，就用 `injector` 選項。
- 注入內容的規則（為什麼這幾個位置可以、哪些不行）在 {% post_link angular-22-di 依賴注入 %} 的「Injection Context」一章有完整說明，這裡只要記住 `NG0203` 的意思。

## 哪些讀取會被追蹤

和 `computed` 一樣，effect 只追蹤執行過程中**同步**讀到的 signal。兩個例外情況值得量一次。

**用 untracked 讀，不成為依賴**

```ts effect-lab.ts（untracked）
// H. untracked
const price = signal(100); const fee = signal(10);
const hlog: string[] = [];
effect(() => hlog.push(`總計 ${price() + untracked(fee)}`), { injector: this.injector });
await tick(); fee.set(20); await tick(); price.set(200); await tick();
say('H ' + JSON.stringify(hlog));
```

```text 瀏覽器輸出
H ["總計 110","總計 220"]
```

- effect 讀 `price()`（追蹤）與 `untracked(fee)`（不追蹤）。第一輪印出「總計 110」（100 + 10）。
- `fee.set(20)` 沒有觸發新的一輪（記錄裡沒有 `120`）；`price.set(200)` 觸發了，這時才讀到 `fee` 的最新值 20，印出「總計 220」。
- 這與前面 `computed` 的 `untracked` 行為一致。用在 effect 裡很合理：例如「訂單編號變了才記一筆 log，當時的使用者名稱只是附帶資訊」。

**在 await 之後讀，不會被追蹤**

```ts effect-lab.ts（async effect）
// I. await 之後讀的 signal 不會被追蹤
const ilog: string[] = [];
const first = signal(1); const late = signal(1);
effect(async () => { const f = first(); await Promise.resolve(); ilog.push(`first=${f} late=${late()}`); }, { injector: this.injector });
await tick(); late.set(2); await tick(); first.set(2); await tick();
say('I ' + JSON.stringify(ilog));
```

```text 瀏覽器輸出
I ["first=1 late=1","first=2 late=2"]
```

- effect 的函式是 `async`：先讀 `first()`，然後 `await`，再讀 `late()`。第一輪印出 `first=1 late=1`。
- `late.set(2)`：**沒有**觸發新的一輪（記錄只有兩筆，沒有 `first=1 late=2`）。因為 `late` 是在 `await` 之後才讀的，追蹤只涵蓋 `await` 之前的同步部分。
- `first.set(2)` 才觸發第二輪，這時讀到的 `late` 已經是 2，印出 `first=2 late=2`。
- 實務含意：需要追蹤的 signal，要在第一個 `await` 之前全部讀出來存成區域變數，再進入非同步流程。如果你在 effect 裡 `await fetch(...)` 之後才讀某個 signal，以為它會觸發重跑，那是錯覺。
- 反過來說，effect 裡的非同步工作如果依賴會變的 signal，又要在「值變了就取消舊的請求」，需要用 `onCleanup` 搭配 `AbortController`；更完整的非同步資料讀取，Angular 22 有 `resource` 與 `httpResource`（型別說明都標 `@publicApi 22.0`），HTTP 那一篇會用到 `httpResource`；本篇不展開，見 {% post_link angular-22-http HTTP 入門 %}。

## 在 effect 裡寫 signal

舊版的 effect 預設禁止寫入 signal，要加 `allowSignalWrites: true` 才行。22.2.7 的型別說明裡這個選項標了 `@deprecated no longer required, signal writes are allowed by default`。執行時：

```ts effect-lab.ts（effect 內寫入）
// J2. effect 內寫入（22.2.7 預設允許）
const src = signal(1); const mirror = signal(0);
effect(() => mirror.set(src() + 100), { injector: this.injector });
await tick();
say('J2 effect 內寫入 mirror = ' + mirror());
```

```text 瀏覽器輸出
J2 effect 內寫入 mirror = 101
```

- effect 讀 `src()`，把 `src() + 100` 寫進 `mirror`，沒有任何錯誤或警告；`mirror` 得到 101。
- 能寫，不代表該寫。下面這個實驗是整篇最重要的反例：分別用 `effect` 與 `computed` 去維護「數量的兩倍」。

```ts effect-vs-computed.ts（effect 同步衍生值）
// E／F. 用 effect 同步衍生值 vs computed
const viaEffect = signal(0);
const viaComputed = computed(() => this.qty() * 2);
effect(() => viaEffect.set(this.qty() * 2), { injector: this.injector });
await tick();
this.qty.set(10);
say(`F set 後立刻讀：effect 版=${viaEffect()}，computed 版=${viaComputed()}`);
await tick();
say(`F 等一下：effect 版=${viaEffect()}，computed 版=${viaComputed()}`);
```

```text 瀏覽器輸出
F set 後立刻讀：effect 版=8，computed 版=20
F 等一下：effect 版=20，computed 版=20
```

**解析**

- `qty` 從 4 改成 10。`set` 之後**立刻**讀：`computed` 版是 20（正確），effect 版還是 8（上一輪的 4 × 2，**過期的值**）。
- 過了一輪變更偵測之後，effect 版才追上 20。中間這段時間，任何讀 `viaEffect()` 的人（包含其他 `computed`、模板、事件處理器）都拿到一個和 `qty` 不一致的值。
- 這就是「用 effect 同步衍生值」的核心問題：它引入了**不一致的時間窗口**，而且讓依賴圖多繞一圈（`qty` → effect → `viaEffect` → 下游），多一輪檢查才穩定。`computed` 沒有這些問題：它被讀的時候才算，永遠和來源一致。
- 對購物車來說，錯誤的寫法大概長這樣（示意，不要這樣寫）：

```ts 錯誤示範（示意，不要這樣寫）
// 錯：把 total 做成另一個 signal，用 effect 去同步
readonly total = signal(0);
constructor() {
  effect(() => this.total.set(this.subtotal() - this.discount() + this.shipping()));
}
```

- 這個寫法的 `total` 在 `lines` 改變後，會有一段時間還是舊的，可能讓使用者看到「小計已更新但應付金額還是舊值」的畫面，上面的 `F` 實驗就是這個現象的縮影。正確寫法就是 `CartState` 的 `total = computed(...)`。
- 還有一個風險：effect 同時讀又寫同一個 signal，可能造成連鎖更新；你不需要冒這個險，因為這種寫法幾乎都能改成 `computed` 或 `linkedSignal`。

## 正當的用途：把狀態送到框架之外

什麼情況 effect 是對的？當你要做的事**不是產生值，而是影響框架之外的世界**，而且需要在 signal 變動時自動重做。購物車有兩個：

- 把明細寫進 `localStorage`，重新整理頁面後可以還原。
- 讓分頁標題顯示目前件數。

這兩個 effect 都放在 `CartPage` 的建構子（程式碼在後面「組裝」一章的完整檔案裡）：

```ts 取自 cart-page.ts 的建構子
constructor() {
  this.cart.lines.set(restore());
  // 副作用：把購物車寫到 localStorage、更新分頁標題；不改任何 signal
  effect(() => localStorage.setItem(STORAGE_KEY, JSON.stringify(this.cart.lines())));
  effect(() => (document.title = `OrderDesk 購物車（${this.cart.itemCount()}）`));
}
```

**解析**

- 第一個 effect 讀 `this.cart.lines()`（所以明細一變就重新儲存），寫到 `localStorage`；第二個讀 `itemCount()`，寫到 `document.title`。兩個都**不寫任何 signal**，只影響框架外部。這就是 effect 的典型形狀：讀 signal、做外部的事。
- 建構子的第一行 `this.cart.lines.set(restore())` 是在 effect 建立之前先還原資料：effect 第一次執行時就會把還原後的內容寫回去，不會先用空陣列蓋掉儲存的內容。
- 兩個 effect 分開寫，各自只依賴自己用到的 signal：改優惠碼不會觸發儲存（`lines` 沒變），只改數量也不會讓「寫入標題」之外的事重做。如果合併成一個，任何一個依賴改變都會讓兩件事都重做。
- 上面的程式碼在瀏覽器裡：件數變動時標題變成「OrderDesk 購物車（3）」，重新整理後明細還原；儲存的資料損毀時，退回空購物車。

## 什麼時候用 effect：決策流程

把前面的規則收成一張決策圖。碰到「signal 變了要做點什麼」時，從上往下問：

{% mermaid graph TB %}
Q["signal 變了，我想要……"] --> Q1{"能從別的 signal 算出來？"}
Q1 -->|"是"| C["computed<br/>衍生值，唯讀"]
Q1 -->|"否"| Q2{"是使用者操作的直接回應？"}
Q2 -->|"是"| E1["事件處理器裡直接做<br/>click、input"]
Q2 -->|"否"| Q3{"值要重設，但使用者仍可覆寫？"}
Q3 -->|"是"| L["linkedSignal"]
Q3 -->|"否"| Q4{"要影響框架之外？<br/>localStorage、title、第三方、log"}
Q4 -->|"是"| EF["effect<br/>只讀 signal，不寫 signal"]
Q4 -->|"否"| Q5{"要讀寫 DOM？"}
Q5 -->|"是"| AR["afterNextRender<br/>或 viewChild 搭配"]
Q5 -->|"否"| R["重新檢查狀態的切分"]
classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef warn fill:#fff3cd,stroke:#664d03,color:#664d03
class C,E1,L,AR good
class EF,R warn
{% endmermaid %}

- 第一個問題最重要：能算出來的，一律 `computed`。購物車裡六個衍生值都在這一關就解決了。
- 第二個問題攔下最常見的誤用：「使用者按了按鈕要做某事」是事件處理器的工作，不需要先改一個 signal、再靠 effect 觀察它去做事（那是繞遠路，而且因為 effect 是非同步合併的，行為也更難預期）。
- `linkedSignal` 管「來源一變就重設，但使用者仍然可以覆寫」的狀態，下一章。
- 只有走到 `effect` 這一關的，才是真正需要副作用的事；而且 effect 裡只讀 signal、不寫 signal，是自己給自己的紀律。
- `afterNextRender` 與 `viewChild` 負責 DOM，在 {% post_link angular-22-components 元件與模板 %} 的「viewChild」一節講過；effect 裡直接碰 DOM 不是不行，但 DOM 的讀寫時機要靠渲染後的回呼才可靠。`afterRenderEffect` 不在此展開。
- 一個簡單的自我檢查：如果你寫的 effect 裡出現了 `.set(` 或 `.update(`，先停下來問一次「這能不能改成 `computed` 或 `linkedSignal`」，九成以上可以。

# linkedSignal：可被覆寫的衍生狀態

購物車的選品區有兩個看起來很小、卻最容易寫壞的需求。其一：使用者在商品清單裡選了一項，之後用關鍵字篩選清單，原本選的商品若還在清單裡就保留，不在才改選第一項。其二：加入購物車的數量預設是 1，使用者可以改；但只要換選別的商品，數量就要歸回 1。這兩個狀態同時符合兩個特徵：它們是「從別的狀態推導出來的預設值」，同時又「允許使用者手動覆寫」。`computed` 不能寫、`effect` 同步又會產生不一致，`linkedSignal` 就是為這種狀態而生。

## 兩種寫法：簡寫與 source／computation

`linkedSignal` 回傳的是一個**可寫**的 signal（`WritableSignal`），它的值由一個計算函式決定：來源（它依賴的 signal）一變，就用計算函式重設它的值；在兩次重設之間，你可以隨時 `set` 或 `update` 去覆寫。它有兩種寫法：簡寫是只傳一個計算函式；完整寫法傳 `{ source, computation }`，計算函式能拿到來源的值，還能看到上一次的結果。先看兩種寫法的行為（Node 腳本）：

```js linked-basics.mjs
console.log('--- 12 linkedSignal');
const products = signal(['TEA-01', 'POT-02', 'CUP-05']);
const selected = signal('TEA-01');
const buyQty = linkedSignal({ source: selected, computation: () => 1 });
buyQty.set(5); console.log('改數量', buyQty());
selected.set('POT-02'); console.log('換商品後 數量重設', buyQty());
buyQty.update(n => n + 1); console.log('再改', buyQty());
const shortcut = linkedSignal(() => products()[0]);
shortcut.set('手動'); console.log(shortcut());
products.set(['X-1']); console.log('來源變動', shortcut());
```

```text Node 輸出
--- 12 linkedSignal
改數量 5
換商品後 數量重設 1
再改 2
手動
來源變動 X-1
```

**解析**

- `buyQty` 是完整寫法：`source` 是 `selected`，`computation: () => 1` 表示「來源每變一次，值就重設成 1」。
- `buyQty.set(5)` 之後讀得 5：使用者覆寫成功。`selected.set('POT-02')`（換了商品）之後讀回 1：來源一變，覆寫就被重設。`buyQty.update(n => n + 1)` 從 1 加成 2：重設之後仍然可以繼續覆寫。
- `shortcut` 是簡寫：`linkedSignal(() => products()[0])`，計算函式裡讀到的 signal（`products`）就是來源。`shortcut.set('手動')` 之後讀得 `手動`；`products.set(['X-1'])` 使來源改變，值重設成 `X-1`。
- 在型別上，完整寫法的 `computation` 簽名是 `(source, previous?) => D`，其中 `previous` 是 `{ source, value }`（上一次的來源與結果），第一次執行時是 `undefined`；兩種寫法都接受 `equal`、`debugName` 與 `set` 選項（依 22.2.7 型別宣告；`set` 選項見下）。
- 與 `computed` 的差別一句話：**computed 唯讀，linkedSignal 可寫；兩者都在來源變動時重新計算**。與 `signal` 的差別一句話：**signal 的值只由你寫入決定，linkedSignal 還受來源牽動**。

## 保留選取：previous 參數

第一個需求「原本選的還在就保留」需要知道「上一次選的是什麼」，這就是 `previous` 的用途。把邏輯抽出來在 Node 跑（`l` 是清單、`prev` 是上一次的來源與結果）：

```js linked-previous.mjs
console.log('--- linkedSignal 的 previous 參數');
const list = signal(['a', 'b']);
const sel = linkedSignal({ source: list, computation: (l, prev) => { console.log(' computation previous=', JSON.stringify(prev)); return l.includes(prev?.value) ? prev.value : l[0]; } });
console.log('首次', sel());
sel.set('b'); console.log('改 b', sel());
list.set(['b', 'c']); console.log('清單換成 b,c →', sel());
list.set([]); console.log('清單清空 →', sel());
list.set(['c', 'b']); console.log('清單回來（c,b）→', sel());
```

```text Node 輸出
--- linkedSignal 的 previous 參數
 computation previous= undefined
首次 a
改 b b
 computation previous= {"source":["a","b"],"value":"b"}
清單換成 b,c → b
 computation previous= {"source":["b","c"],"value":"b"}
清單清空 → undefined
 computation previous= {"source":[]}
清單回來（c,b）→ c
```

**解析**

- 第一次讀：`previous` 是 `undefined`，沒有可保留的，取清單第一項 `a`。
- 使用者選了 `b`（`sel.set('b')`）：這是覆寫，**沒有**呼叫計算函式（輸出裡沒有新的 `computation previous=` 行）。
- 清單換成 `['b', 'c']`：計算函式執行，`previous.value` 是 `b`，`previous.source` 是舊清單 `['a', 'b']`；`b` 還在新清單裡，所以保留 `b`。
- 清單清空 `[]`：`b` 不在了，也沒有第一項，結果是 `undefined`。
- 清單回來變成 `['c', 'b']`：這時 `previous.value` 是 `undefined`（上一次的**結果**是空的），所以退回第一項 `c`，而不是使用者原本選過的 `b`。
- 這是 `previous` 最容易被誤解的地方：它是「上一次計算的結果」，不是「使用者最後一次選了什麼」。中間若經過一次「結果為空」，記憶就斷了。如果你的需求是「即使清單暫時清空，也要記得使用者選過的商品」，就要另外用一個 `signal` 存使用者的最後選擇；`linkedSignal` 在這個需求上不夠。

把它放進 CartPage，就是下面兩行（取自 `cart-page.ts`）：

```ts 取自 cart-page.ts
// 選取的商品：清單變動後若原本選的還在就保留，不在才退回第一筆
protected readonly selectedSku = linkedSignal<typeof catalog, string | undefined>({
  source: this.visible,
  computation: (list, previous) =>
  list.some((p) => p.sku === previous?.value) ? previous?.value : list[0]?.sku,
});
// 加入購物車的數量：換商品就歸 1，使用者仍可手動改
protected readonly pickQty = linkedSignal({ source: this.selectedSku, computation: () => 1 });
```

- `selectedSku` 的來源是 `visible`（篩選後的清單，一個 `computed`）。型別參數寫成 `<typeof catalog, string | undefined>`：第一個是來源的型別，第二個是結果的型別，結果可能是 `undefined`（清單為空）。
- `pickQty` 的來源是 `selectedSku`：選取一變，數量就重設成 1。這是 `linkedSignal` 接在另一個 `linkedSignal` 後面：`visible` → `selectedSku` → `pickQty`，是一條連鎖。

{% mermaid graph LR %}
KW["keyword<br/>signal"] --> VIS["visible<br/>computed"]
VIS --> SEL["selectedSku<br/>linkedSignal"]
SEL --> QTY["pickQty<br/>linkedSignal"]
U1["使用者選商品"] -.->|"set"| SEL
U2["使用者改數量"] -.->|"set"| QTY
classDef src fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef drv fill:#cfe2ff,stroke:#084298,color:#084298
classDef lnk fill:#e2d9f3,stroke:#432874,color:#432874
classDef usr fill:#fff3cd,stroke:#664d03,color:#664d03
class KW src
class VIS drv
class SEL,QTY lnk
class U1,U2 usr
{% endmermaid %}

- 實線是來源牽動（來源一變，下游重設）；虛線是使用者的覆寫（在重設之前，下游可以被直接改寫）。
- 下面是搜尋與選取的結果（`*` 表示被選取的選項）：

```text 瀏覽器輸出
A 選紅茶包、數量改 3： 烏龍茶葉|紅茶包*|陶壺|茶杯組 qty=3
B 搜尋「茶」： 烏龍茶葉|紅茶包*|茶杯組 qty=3
C 搜尋「壺」： 陶壺* qty=1
D 搜尋「不存在」： 沒有符合的商品 按鈕 disabled=true
E 清空搜尋： 烏龍茶葉*|紅茶包|陶壺|茶杯組 qty=1 按鈕 disabled=false
```

**解析**

- A：選了紅茶包，數量手動改成 3；兩個狀態都是使用者覆寫的值。
- B：搜尋「茶」，清單剩三項，**紅茶包仍在其中，選取保留，數量也保留 3**：因為 `selectedSku` 的結果沒變，`pickQty` 的來源就沒變，不會重設。這就是「來源結果相同則下游不動」，和 `computed` 的行為一致。
- C：搜尋「壺」，清單只剩陶壺，紅茶包不在了，選取被迫移到陶壺，數量重設成 1。
- D：沒有符合的商品，清單空了。`selectedSku` 變成 `undefined`，`picked`（用 `find` 找商品的 computed）也是 `undefined`，「加入購物車」按鈕被停用（`[disabled]="!picked() || pickQty() < 1"`）。
- E：清空搜尋，清單回到四項，選取退回**第一項**烏龍茶葉，而不是原本的陶壺：正是上面 Node 實驗裡「清單清空後 `previous` 失憶」的現象。這在購物車這個場景是可以接受的行為，但如果產品要求更貼心，就得另存使用者的選擇。
- 整個過程沒有任何一行程式碼去「手動同步」選取或數量，也沒有 effect。

## set 選項：攔截寫入

`linkedSignal` 在 22.2.7 還有 `set` 選項：攔截寫入、決定真正存進去的值。簽名是 `set?: (value, rawSet) => void`，其中 `rawSet` 才是真正的寫入函式。下面用它做「數量不能超過庫存、不能小於 1、不能是小數」的限制（Node）：

```js linked-set.mjs
import { signal, linkedSignal, computed } from '@angular/core';

console.log('--- linkedSignal 的 set 選項');
const stock = signal(10);
const buyQty = linkedSignal(() => 1, {
  set: (value, rawSet) => rawSet(Math.max(1, Math.min(stock(), Math.floor(value)))),
});
buyQty.set(99); console.log('set(99) 後', buyQty());
buyQty.set(0); console.log('set(0) 後', buyQty());
buyQty.set(3.7); console.log('set(3.7) 後', buyQty());
buyQty.update((n) => n + 100); console.log('update(+100) 後', buyQty());
```

```text Node 輸出
--- linkedSignal 的 set 選項
set(99) 後 10
set(0) 後 1
set(3.7) 後 3
update(+100) 後 10
```

**解析**

- `set(99)` 超過庫存 10，結果是 10；`set(0)` 低於下限，結果是 1；`set(3.7)` 被 `Math.floor` 取整，結果是 3。
- `update((n) => n + 100)` 也走同一個攔截函式（目前的 3 加 100 是 103，被限制成 10）：`update` 最後仍然經過 `set` 的邏輯。
- 它和「在元件的 `(input)` 處理器裡先整理好再 `set`」是兩種放法：後者把規則放在呼叫端，每個會寫入的地方都要記得套用；`set` 選項把規則放在 signal 自己身上，任何人寫入都一樣。取捨是這個選項比較新、不熟悉的人看到時會多花一點時間理解；CartPage 沒有用它，而是在模板的 `(input)` 處理器裡用 `asNumber` 整理輸入。
- 本節只示範「攔截並限制」；`equal` 與 effect 互動不展開。

## linkedSignal、computed 與 effect 的差別

以「換商品時數量歸 1」這個需求為例，三種做法的差別：

- `computed`：算得出「預設值是 1」，但**不能被使用者覆寫**：它唯讀，沒有 `set`。
- `effect`（錯）：`effect(() => { this.selectedSku(); this.pickQty.set(1); })`。能達到「換商品就歸 1」，但有兩個問題：effect 是非同步合併的，換商品之後到 effect 執行之前，畫面上有一段時間數量還是舊的（依前一章合併排程的現象可推）；而且這個 effect 是為了「維持一個狀態的預設值」存在，不是為了影響框架外的世界，不符合 effect 的用途。
- `linkedSignal`：同時滿足「可覆寫」與「來源變就重設」，而且和 `computed` 一樣是在讀取時才算，不會出現過期的時間窗口。
- 什麼時候**不要**用 `linkedSignal`：值完全由別的 signal 算出來、不需要使用者覆寫，用 `computed`；值只由使用者寫入、不隨任何來源重設，用 `signal`。`linkedSignal` 專門處理中間那一塊：「有預設值、預設值跟著來源走、使用者又能改」。

# 與 RxJS 和資源的接點

signal 不是 Angular 唯一的非同步與響應式工具。HTTP 回應、路由參數、表單的值變化這些來源，傳統上都是 RxJS 的 `Observable`；Angular 提供了橋接函式，讓你把它們接進 signal 的世界。這裡只談三個與購物車直接相關的接點，其餘的在 RxJS 與 HTTP 那兩篇。

## toSignal：把 Observable 變成 signal

`toSignal(observable)` 訂閱一個 Observable，回傳一個 signal，裡面永遠是最新發出的值。它放在 `@angular/core/rxjs-interop`。下面用 `Subject` 與 `BehaviorSubject` 試了三種情況：

```ts effect-lab.ts（toSignal）
// N. toSignal
const subj = new Subject<number>();
const s2 = toSignal(subj, { injector: this.injector });
const bs = new BehaviorSubject(5);
const s3 = toSignal(bs, { injector: this.injector });
const s4 = toSignal(subj, { initialValue: 0, injector: this.injector });
say(`N Subject 尚未發出：${String(s2())}；BehaviorSubject：${s3()}；initialValue：${s4()}`);
subj.next(9);
say(`N 發出 9 之後：${s2()}、${s4()}`);
try { toSignal(new Subject<number>(), { requireSync: true, injector: this.injector }); } catch (e: any) { say('N ' + e.name + ' | ' + e.message); }
```

```text 瀏覽器輸出
N Subject 尚未發出：undefined；BehaviorSubject：5；initialValue：0
N 發出 9 之後：9、9
N Error | NG0601: `toSignal()` called with `requireSync` but `Observable` did not emit synchronously.
```

**解析**

- `Subject` 還沒發出任何值時，`s2()` 是 `undefined`：signal 一定要有值，沒發出就是 `undefined`，所以型別是 `Signal<number | undefined>`。
- `BehaviorSubject(5)` 建立時就同步發出 5，`s3()` 直接是 5。
- 給 `initialValue: 0`（`s4`），尚未發出時就是 0，型別是乾淨的 `Signal<number>`，不含 `undefined`。
- `subj.next(9)` 之後，`s2()` 與 `s4()` 都變成 9：訂閱在持續進行。
- `requireSync: true` 表示「我保證這個 Observable 會同步發出第一個值」；如果它沒有（這裡的 `Subject` 沒發），就拋 `NG0601`。這是把「undefined 的可能」從型別裡拿掉的另一條路，代價是違反保證時會當場報錯。
- 下面每次都傳了 `injector`，因為這些呼叫是在 `run()` 這個一般方法裡，不在注入內容。在元件的欄位初始值裡呼叫 `toSignal`，不需要傳。不傳 `injector` 又不在注入內容裡會失敗，細節見 DI 篇的 Injection Context。
- 實務含意：`toSignal` 是「Observable → signal」的單向橋，來源是 HTTP、路由參數或 `valueChanges` 時用得上；這些在 {% post_link rxjs-7-angular RxJS 7 在 Angular 的用法 %} 與 {% post_link angular-22-http HTTP 入門 %} 有完整的情境。購物車的狀態本身是純 signal，不需要它。

## debounced：延後更新搜尋關鍵字

使用者在搜尋框每打一個字，`keyword` 就會變一次，`visible` 跟著重算。清單只有四項沒關係；如果清單有上千筆，每個按鍵都重算就浪費了。想要的行為是「打完字、停頓一下，才更新」。Angular 22 有一個新函式 `debounced`，把一個 signal 包成延後更新的版本：

```ts effect-lab.ts（debounced）
// L. debounced
const q = signal('');
const d = debounced(q, 200, { injector: this.injector });
const v0 = d.value();
q.set('王'); q.set('王小'); q.set('王小明');
await tick(50);
const v1 = d.value(); const s1 = d.status();
await tick(300);
say(`L 建立時 value=${JSON.stringify(v0)}；50ms 後 value=${JSON.stringify(v1)} status=${s1}；350ms 後 value=${JSON.stringify(d.value())} status=${d.status()}`);
```

```text 瀏覽器輸出
L 建立時 value=""；50ms 後 value="" status=loading；350ms 後 value="王小明" status=resolved
```

**解析**

- `debounced(source, wait, options)`：第一個參數是來源（這裡是 `q`），第二個是等待毫秒數（也可以傳回傳 Promise 的函式），第三個是選項（`injector`、`equal`）。回傳的是一個 `Resource`：用 `.value()` 讀值，`.status()` 讀狀態。
- 建立時的值是 `""`：來源當下的值。接著連續 `set` 三次（`王`、`王小`、`王小明`），50 毫秒後，值**仍是舊的** `""`，狀態是 `loading`：還在等；等滿 200 毫秒後，值才變成最後的 `王小明`，狀態是 `resolved`。中間的 `王`、`王小` 被吃掉了。
- 在型別說明裡，它標示為 `@experimental 22.0`：實驗性 API，之後的小版本可能改。因此不放進 CartPage 主線，主線搜尋仍直接讀 `keyword`。要用的話，接在 `visible` 的來源前面、讀 `.value()` 即可。
- 它和 RxJS 的 `debounceTime` 是兩條路：前者留在 signal 世界、後者在 Observable 世界。兩條路的取捨在 RxJS 那一篇。

## input、model 與 resource 的位置

最後交代三個本篇沒展開、但屬於 signal 家族的東西，免得你以為漏了：

- `input()` 與 `model()`：元件的輸入本身就是 signal（唯讀的 `InputSignal`），`model()` 是可寫的版本，用於雙向綁定。它們放在元件那一篇，因為重點是父子元件怎麼溝通：{% post_link angular-22-components 元件與模板 %}。你在這一篇學的 `computed`、`effect`、`linkedSignal`，都能直接讀 `input()` 當來源。
- `resource` 與 `httpResource`：「依賴 signal 的非同步資料讀取」，來源 signal 一變就重新請求，回傳值有 `value()` 與 `status()`（前面 `debounced` 回傳的也是 `Resource`）。型別說明標示 `@publicApi 22.0`（穩定），細節在 {% post_link angular-22-http HTTP 入門 %}。
- 服務裡的狀態：本篇的 `CartState` 由元件自己 `new`；若要讓多個畫面共用同一份購物車，下一步是把它變成服務，放進注入器，那是 {% post_link angular-22-di 依賴注入 %} 的範圍。

# 組裝：OrderDesk 購物車頁

前面把零件一個一個量過了：`signal` 放來源、`computed` 放衍生值、`linkedSignal` 放可覆寫的預設值、`effect` 只負責框架之外的事。接下來把它們組成完整的購物車頁，看元件類別與模板怎麼分工，最後在瀏覽器裡實際操作一遍。

## CartPage 類別與模板

元件類別只做三件事：持有狀態（`CartState` 與選品相關的 signal）、把使用者操作轉成對狀態的寫入、宣告兩個副作用。

```ts src/app/cart/cart-page.ts
// cart-page.ts —— 購物車頁：選品、改數量、優惠碼、自動保存
import { ChangeDetectionStrategy, Component, computed, effect, linkedSignal, signal } from '@angular/core';
import { CurrencyPipe } from '@angular/common';
import { CartState } from './cart-state';
import { catalog, type CartLine } from './cart-model';

const STORAGE_KEY = 'orderdesk.cart';

// 從 localStorage 還原；資料壞掉就當作空購物車
const restore = (): readonly CartLine[] => {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? (JSON.parse(raw) as CartLine[]) : [];
  } catch {
    return [];
  }
};

@Component({
  selector: 'app-cart-page',
  imports: [CurrencyPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './cart-page.html',
})
export class CartPage {
  protected readonly cart = new CartState();

  // 商品清單的篩選與選取
  protected readonly keyword = signal('');
  protected readonly visible = computed(() => catalog.filter((p) => p.name.includes(this.keyword())));
  // 選取的商品：清單變動後若原本選的還在就保留，不在才退回第一筆
  protected readonly selectedSku = linkedSignal<typeof catalog, string | undefined>({
    source: this.visible,
    computation: (list, previous) =>
    list.some((p) => p.sku === previous?.value) ? previous?.value : list[0]?.sku,
  });
  // 加入購物車的數量：換商品就歸 1，使用者仍可手動改
  protected readonly pickQty = linkedSignal({ source: this.selectedSku, computation: () => 1 });
  protected readonly picked = computed(() => catalog.find((p) => p.sku === this.selectedSku()));

  constructor() {
    this.cart.lines.set(restore());
    // 副作用：把購物車寫到 localStorage、更新分頁標題；不改任何 signal
    effect(() => localStorage.setItem(STORAGE_KEY, JSON.stringify(this.cart.lines())));
    effect(() => (document.title = `OrderDesk 購物車（${this.cart.itemCount()}）`));
  }

  protected addPicked(): void {
    const product = this.picked();
    if (product) this.cart.add(product, this.pickQty());
  }

  protected asNumber(value: string): number {
    return Math.max(0, Math.floor(Number(value)) || 0);
  }
}
```

**解析**

- `protected readonly cart = new CartState()`：狀態類別由元件自己持有。`protected` 是讓模板能讀、外部不能碰；`readonly` 是欄位本身不被換掉（signal 的值仍然可以變）。
- 選品的三個 signal 沿用前面幾章的設計：`keyword` 是來源；`visible` 是 `computed`，把 `catalog` 依關鍵字篩選；`selectedSku` 與 `pickQty` 是連鎖的 `linkedSignal`；`picked` 是 `computed`，依選取的編號找出商品物件，找不到就是 `undefined`。
- `restore()` 放在類別外面，是個純函式：讀 `localStorage`、`JSON.parse`，任何一步出錯（沒有資料、格式壞掉、`localStorage` 不能用）都退回空陣列。**這裡沒有驗證資料的形狀**：`JSON.parse` 回來的東西被直接當成 `CartLine[]`，假如儲存空間裡被別人塞進 `[1, 2]`，型別是假的。正式的專案會在這個邊界用 schema 驗證（TypeScript 系列的 `safeParse`），本篇為了聚焦在 signal，直接用型別斷言。
- 建構子的兩個 effect 前一章已經分析過：只讀 signal、只做外部的事、不寫任何 signal。
- `addPicked()` 是事件處理器，不在反應式環境裡：它用 `this.picked()` 與 `this.pickQty()` 讀目前的值，呼叫 `cart.add`。沒有 effect，沒有訂閱。
- `asNumber()` 把輸入框的字串整理成非負整數：`Math.floor(Number(value)) || 0` 把 `NaN` 與空字串都變成 0，`Math.max(0, …)` 擋掉負數。數量 0 的時候「加入購物車」按鈕會被停用，所以不會把 0 件加進去。
- 元件用 `ChangeDetectionStrategy.OnPush`，這在 22 的新專案裡寫不寫都一樣（入門篇講過）；寫出來只是為了讓行為一目了然。`imports: [CurrencyPipe]` 是模板用到 `currency` pipe。

模板的部分：

```html src/app/cart/cart-page.html
<!-- cart-page.html —— 購物車頁模板 -->
<h2>購物車（{{ cart.itemCount() }}件）</h2>
<section>
  <input type="search" placeholder="搜尋商品" [value]="keyword()" (input)="keyword.set($event.target.value)">
  <select #sel [value]="selectedSku()" (change)="selectedSku.set(sel.value)">
    @for (p of visible(); track p.sku) {
      <option [value]="p.sku">{{ p.name }}（{{ p.price | currency: 'TWD' : 'symbol' : '1.0-0' }}）</option>
    } @empty {
      <option disabled>沒有符合的商品</option>
    }
  </select>
  <input #qty type="number" min="1" [value]="pickQty()" (input)="pickQty.set(asNumber(qty.value))">
  <button type="button" [disabled]="!picked() || pickQty() < 1" (click)="addPicked()">加入購物車</button>
</section>
@if (cart.isEmpty()) {
  <p>購物車是空的</p>
} @else {
  <ul>
    @for (line of cart.lines(); track line.sku) {
      <li>
        {{ line.name }}×{{ line.qty }}
        <button type="button" (click)="cart.setQty(line.sku, line.qty + 1)">＋</button>
        <button type="button" (click)="cart.setQty(line.sku, line.qty - 1)">－</button>
        <button type="button" (click)="cart.remove(line.sku)">移除</button>
      </li>
    }
  </ul>
  <label>
    優惠碼
    <input type="text" [value]="cart.couponCode()" (input)="cart.couponCode.set($event.target.value)">
  </label>
  <dl>
    <dt>小計</dt>
    <dd>{{ cart.subtotal() | currency: 'TWD' : 'symbol' : '1.0-0' }}</dd>
    <dt>折扣</dt>
    <dd>-{{ cart.discount() | currency: 'TWD' : 'symbol' : '1.0-0' }}</dd>
    <dt>運費</dt>
    <dd>{{ cart.shipping() | currency: 'TWD' : 'symbol' : '1.0-0' }}</dd>
    <dt>應付</dt>
    <dd>
      <strong>{{ cart.total() | currency: 'TWD' : 'symbol' : '1.0-0' }}</strong>
    </dd>
  </dl>
}
```

**解析**

- 所有讀取 signal 的地方都有括號：`cart.itemCount()`、`keyword()`、`visible()`、`pickQty()`、`cart.lines()`、`cart.isEmpty()` 等；`strictTemplates` 全開時編譯通過，沒有 NG8109 或 NG8117 的警告。
- 輸入框一律「單向讀、事件寫」：`[value]="keyword()"` 把 signal 的值灌進輸入框，`(input)="keyword.set($event.target.value)"` 把使用者的輸入寫回 signal。這是不用 `ngModel` 也不用表單的最簡單雙向做法，兩個方向各自明確。`$event` 在 `strictTemplates` 下的型別，在元件那一篇的「事件綁定：$event 的型別」一節驗證過，這裡 `.target.value` 能直接通過編譯。
- `<select>` 用 `#sel` 模板參考變數讀 `sel.value`，而不是 `$event.target.value`，只是兩種寫法並列示範；數字輸入框同理用 `#qty`。
- `@for (p of visible(); track p.sku)` 以商品編號當 `track` 鍵，並用 `@empty` 區塊處理「沒有符合的商品」；明細清單 `@for (line of cart.lines(); track line.sku)` 也一樣。這兩個控制流程的細節在 {% post_link angular-22-components 元件與模板 %}。
- `@if (cart.isEmpty()) {…} @else {…}`：購物車空時只顯示一行字，不空時才顯示明細、優惠碼與金額區塊。金額區的四個 `dd` 直接讀 `cart.subtotal()`、`cart.discount()`、`cart.shipping()`、`cart.total()`，沒有任何一個需要在類別裡另外「準備」一次。
- `currency: 'TWD' : 'symbol' : '1.0-0'` 把數字顯示成 `NT$1,350` 這種格式（畫面輸出見下一節）。

## 瀏覽器觀察點

把完整頁面載入瀏覽器、清空 `localStorage` 後，依序操作（改輸入框並送 `input`、按按鈕），每一步畫面如下：

```text 瀏覽器輸出：初始與選品
初始 標題「OrderDesk 購物車（0）」，畫面是「購物車是空的」，
 儲存空間的內容是 []（effect 第一次執行就寫入了空陣列）
A 選紅茶包、數量改 3
B 搜尋「茶」：清單三項，仍選紅茶包，數量 3
C 搜尋「壺」：只剩陶壺，選取與數量歸位（陶壺、1）
D 搜尋「不存在」：沒有符合的商品，「加入購物車」停用
E 清空搜尋：回到烏龍茶葉、數量 1，「加入購物車」啟用
```

```text 瀏覽器輸出：加入、改數量、優惠碼
F 加紅茶包 ×1 標題（1） 明細「紅茶包 × 1」 小計 280 / 折扣 0 / 運費 80 / 應付 360
G 加烏龍 ×1 標題（2） 明細「紅茶包 × 1、烏龍茶葉 × 1」 小計 730 / 0 / 80 / 應付 810
H 烏龍 ＋ 標題（3） 明細「紅茶包 × 1、烏龍茶葉 × 2」 小計 1,180 / 0 / 運費 0 / 應付 1,180
I 優惠碼 tea10 小計 1,180 / 折扣 118 / 運費 0 / 應付 1,062
J 優惠碼 OFF100 小計 1,180 / 折扣 100 / 運費 0 / 應付 1,080
K 移除紅茶包 標題（2） 明細「烏龍茶葉 × 2」 小計 900 / 折扣 100 / 運費 80 / 應付 880
儲存空間：[{"sku":"TEA-01","name":"烏龍茶葉","price":450,"qty":2}]
Console：沒有錯誤、沒有警告
```

**解析**

- 初始：分頁標題已經是「OrderDesk 購物車（0）」，儲存空間裡是 `[]`：兩個 effect 在第一輪變更偵測就執行了。所以 effect 的「第一次執行」不是等到 signal 第一次變動，而是**建立後的第一輪就跑**；同時代表一個小細節：如果沒有先 `restore()`，第一輪就會把儲存的資料蓋成空的。
- F 到 H：每一步標題與明細都同步更新，金額欄位的每個數字都是衍生值，沒有另外寫程式去「更新它們」。H 的運費從 80 變 0（小計跨過 1000 門檻），也是自動的。
- I 與 J：換優惠碼，折扣與應付立刻跟著變：`tea10` 是 1180 的九折（118），`OFF100` 是固定折 100。
- K：移除紅茶包後，小計 900，套了 `OFF100` 折後剩 800，低於 1000，運費又回到 80：應付 880。前面「折扣後才判斷免運」的規則，在畫面上驗證了一遍。
- 儲存空間的內容跟著明細走：K 之後只剩烏龍茶葉 × 2。`localStorage` 裡**沒有**優惠碼，因為只儲存 `lines`。這是設計選擇：優惠碼多半有時效，重新整理後讓使用者重新輸入是合理的；你的產品若要求保留，就把 `couponCode` 也納入 effect 的讀取與儲存的資料。
- 整段操作中，Console 沒有 `error` 或 `warn`（頁面若先攔截 `console.error`／`console.warn` 做紀錄，兩個陣列都會是空的）。

接著驗證還原與損毀資料：

```text 瀏覽器輸出：重新整理
重新整理頁面：標題「OrderDesk 購物車（2）」，明細「烏龍茶葉 × 2」，
 小計 900 / 折扣 0 / 運費 80 / 應付 980（優惠碼沒有保存，所以折扣是 0）
把儲存內容改成損毀的 "oops{" 後重新整理：標題「OrderDesk 購物車（0）」，畫面是「購物車是空的」，沒有例外
```

- 重新整理後，`restore()` 讀回烏龍 × 2，所有衍生值都在第一輪渲染時由 `lines` 算出：沒有「載入完成」的事件需要處理，也沒有「還原後記得更新總計」的程式碼。
- 損毀的資料被 `try/catch` 吃掉，退回空購物車，頁面正常。注意這個測試只涵蓋「不是合法的 JSON」；前面提過，「合法 JSON 但形狀不對」這種資料，這個版本沒有處理。

## 用了什麼、用了幾個

整頁的狀態，按種類數一遍，可以看出 signal 家族各自的比例：

- `signal`（來源）：`lines`、`couponCode`、`keyword`，共三個。
- `computed`（衍生值）：`isEmpty`、`itemCount`、`subtotal`、`discount`、`shipping`、`total`、`visible`、`picked`，共八個。
- `linkedSignal`（可覆寫的預設）：`selectedSku`、`pickQty`，共兩個。
- `effect`（副作用）：存 `localStorage`、改標題，共兩個，而且都不寫 signal。
- 比例本身就是設計是否健康的指標：衍生值遠多於來源，effect 最少且只做外部的事。如果你發現自己的專案裡 effect 比 computed 還多，多半是把衍生值寫成了「同步的副作用」。

# 取捨與不要期待

signal 解決了一部分的問題，也有它的邊界。下面把容易被過度期待的地方講清楚，並和你可能已經熟悉的寫法比較。

## 與可變欄位、RxJS 的取捨

- 可變欄位加 `markForCheck()`：入門篇與本篇開頭對照過，可行，但要在每個改欄位的地方記得叫；衍生值要靠 getter，而 getter 沒有記憶（三個綁定讀同一個 getter，一輪渲染會算三次）。signal 加 computed 把「通知」與「記憶」都交給框架。舊寫法在 22.2.7 仍可使用，遷移時可以逐個欄位換，不需要一次改完。
- `BehaviorSubject` 加 `async` pipe：模板裡訂閱 Observable 的傳統寫法。差別是：signal 的讀取是同步的、永遠有值；Observable 需要訂閱，而且初始值要自己處理（`toSignal` 的 `undefined` 問題就是這個差別的縮影）。對**狀態**（購物車目前有什麼）signal 更直接；對**事件流**（使用者打字的時間序列、重試、取消、合併多個來源）RxJS 仍然是正確的工具。
- 兩者不互斥：`toSignal` 把 Observable 接進 signal，`toObservable` 是反方向（本篇不展開）。實務上 HTTP 與路由事件留在 RxJS，畫面用到的狀態轉成 signal。
- `debounced` 這類新 API 還在實驗階段（`@experimental 22.0`），要用時先接受它可能改變。

## 不要期待的事

- effect 不是 `watch`：它沒有「舊值與新值」的參數，不保證每次變動都執行一次（連續寫入會被合併，前面量過）。需要處理每一次變化，用事件處理器或 RxJS。
- signal 沒有「深層響應」：就地修改陣列或物件的內容，signal 完全不知道（前面 `push` 的實驗）。要嘛換新物件，要嘛把物件拆成多個 signal。
- `computed` 不是帶過期時間的快取：它只依賴「依賴有沒有變」，不依賴時間；例外也會被快取。
- `computed` 裡不要有副作用，也不要寫入 signal（`NG0600`）；`effect` 裡不要同步衍生值（會有不一致的時間窗口）。
- `linkedSignal` 的 `previous` 是上一次的**計算結果**，不是使用者最後的選擇。
- `untracked` 是逃生口，不是常態工具。常常需要它，代表狀態的切分有問題。
- 本篇不列效能數字（signal 與傳統變更偵測的耗時、記憶體）。本篇只談行為的正確性與寫法的取捨，不談「快多少」。

## 測試

狀態邏輯可以脫離畫面測試，這是前面一直在利用的好處：`CartState` 是一個普通類別，在 Node 裡 `new` 出來就能呼叫方法、讀 computed，不需要 `TestBed`、不需要瀏覽器（前面 `cart-test.ts` 就是這樣跑的）。

- 純 signal 與 computed 的邏輯，直接用你熟悉的測試框架（Vitest、Jasmine 等）驗證輸入與輸出即可。
- 有 effect 的部分需要變更偵測與注入器，要放進 Angular 的測試環境（`TestBed`）；effect 是非同步合併的，測試要等框架的下一輪檢查之後再斷言。本篇不示範 `TestBed` 寫法；測試與建置見 {% post_link angular-22-production 專業實務 %}。
- 建議的切分：業務規則放在純函式（像 `couponDiscount`），狀態放在純類別（像 `CartState`），元件只負責組裝與副作用；這樣大部分的測試都不需要元件。

# 版本與支援說明

本篇鎖定的套件版本如下；自己跑範例時請對照文中的輸出與 Console 紀錄，並留意哪些主題本篇沒展開。

## 版本

換版本時行為與錯誤訊息可能不同，請以你自己的專案為準。

- Angular 22.2.7（`@angular/core`、`@angular/compiler-cli`、`@angular/platform-browser` 皆為此版）。
- TypeScript 6.0.3（Angular 22.2.7 要求 `>=6.0 <6.1`）。
- RxJS 7.8.2、Node 24.21.0。
- 本篇沒有用 `zone.js`：22 的新專案預設就是 zoneless，文中的瀏覽器觀察也假設沒有 zone.js。

## 自己驗證時請對照

- 把 `plain-total`、`signal-total`、`qty-box`、`effect-lifetime`、`cart-model`、`cart-state`、`cart-page`、觀察用 `effect-lab.ts` 放進 workspace，開 `strictTemplates` 編譯。
- `.mjs` 與 `cart-test.ts`：在專案根目錄 `node` 執行，對照文中輸出。
- 瀏覽器：一般欄位對 signal 的差異、effect 時機與合併／清理／壽命、`NG0203`／`NG0600`／`NG0601`、`toSignal`、`debounced`、購物車完整操作、還原與損毀資料。
- 故意寫錯時對照 `TS2339`、`TS2345`、`NG8109`、`NG8117` 等編譯診斷。
- 型別細節（`linkedSignal` 的 `set`、`manualCleanup`、`allowSignalWrites` 棄用、`resource` 的 `@publicApi 22.0`）以 22.2.7 型別宣告為準。

## 本篇沒展開的

- SSR 下的 effect、`TestBed` 寫法、`afterRenderEffect`、`toObservable`、`resource`／`httpResource`（後者見 HTTP 篇）。
- effect 同時讀寫同一 signal 的連鎖、`linkedSignal` 的 `equal`、服務／元件 effect 的完整排程順序、`manualCleanup` 實作細節。
- 效能數字、`debounced` 接進 `visible` 的完整頁面、Angular DevTools 對 signal 的顯示。

## 完整觀察用程式碼

前面每個 effect 實驗都是取自同一個元件的 `run()` 方法，這裡貼出完整檔案，方便你自己放進專案重現。它刻意把許多獨立的小實驗塞在同一個方法裡，並不是好的元件寫法，只是觀察用的工具：

```ts src/app/cart/effect-lab.ts
import { Component, Injector, computed, effect, inject, linkedSignal, signal, untracked, ChangeDetectionStrategy, debounced } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { Subject, BehaviorSubject } from 'rxjs';

declare const window: any;
const tick = (ms = 60) => new Promise((r) => setTimeout(r, ms));

@Component({
  selector: 'app-effect-timing-replay-demo',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>{{ trace('template') }}數量 {{ qty() }}</p>`,
})
export class EffectTimingReplayDemo {
  readonly log: string[] = (window.__lifecycleLog = []);
  readonly qty = signal(1);
  readonly other = signal('a');
  private readonly injector = inject(Injector);

  constructor() {
    window.__demo = this;
    effect(() => this.log.push('effect 讀到 ' + this.qty()));
    this.log.push('建構子結束');
  }

  trace(name: string): string {
    this.log.push(name);
    return '';
  }

  async run(): Promise<string[]> {
    const out: string[] = [];
    const say = (s: string) => out.push(s);

    // A. 合併：連續 set 三次，effect 只跑一次
    this.log.length = 0;
    this.qty.set(2); this.qty.set(3); this.qty.set(4);
    say('A set 完成後 log = ' + JSON.stringify(this.log));
    await tick();
    say('A 等一下後 log = ' + JSON.stringify(this.log));

    // D. 在注入內容之外呼叫 effect
    try { effect(() => {}); } catch (e: any) { say('D ' + e.name + ' | ' + e.message); }
    const ref = effect(() => {}, { injector: this.injector });
    say('D 帶 injector 就可以：' + typeof ref.destroy);
    ref.destroy();

    // E／F. 用 effect 同步衍生值 vs computed
    const viaEffect = signal(0);
    const viaComputed = computed(() => this.qty() * 2);
    effect(() => viaEffect.set(this.qty() * 2), { injector: this.injector });
    await tick();
    this.qty.set(10);
    say(`F set 後立刻讀：effect 版=${viaEffect()}，computed 版=${viaComputed()}`);
    await tick();
    say(`F 等一下：effect 版=${viaEffect()}，computed 版=${viaComputed()}`);

    // G. cleanup
    const keyword = signal('王');
    const clog: string[] = [];
    const ref2 = effect((onCleanup) => {
      const k = keyword();
      clog.push('start ' + k);
      onCleanup(() => clog.push('cleanup ' + k));
    }, { injector: this.injector });
    await tick(); keyword.set('陳'); await tick(); ref2.destroy();
    say('G ' + JSON.stringify(clog));

    // H. untracked
    const price = signal(100); const fee = signal(10);
    const hlog: string[] = [];
    effect(() => hlog.push(`總計 ${price() + untracked(fee)}`), { injector: this.injector });
    await tick(); fee.set(20); await tick(); price.set(200); await tick();
    say('H ' + JSON.stringify(hlog));

    // I. await 之後讀的 signal 不會被追蹤
    const ilog: string[] = [];
    const first = signal(1); const late = signal(1);
    effect(async () => { const f = first(); await Promise.resolve(); ilog.push(`first=${f} late=${late()}`); }, { injector: this.injector });
    await tick(); late.set(2); await tick(); first.set(2); await tick();
    say('I ' + JSON.stringify(ilog));

    // J. computed 內寫入
    const cartFlag = signal(0);
    const bad = computed(() => { cartFlag.set(1); return 1; });
    try { bad(); } catch (e: any) { say('J ' + e.name + ' | ' + e.message); }

    // J2. effect 內寫入（22.2.7 預設允許）
    const src = signal(1); const mirror = signal(0);
    effect(() => mirror.set(src() + 100), { injector: this.injector });
    await tick();
    say('J2 effect 內寫入 mirror = ' + mirror());

    // L. debounced
    const q = signal('');
    const d = debounced(q, 200, { injector: this.injector });
    const v0 = d.value();
    q.set('王'); q.set('王小'); q.set('王小明');
    await tick(50);
    const v1 = d.value(); const s1 = d.status();
    await tick(300);
    say(`L 建立時 value=${JSON.stringify(v0)}；50ms 後 value=${JSON.stringify(v1)} status=${s1}；350ms 後 value=${JSON.stringify(d.value())} status=${d.status()}`);

    // M. linkedSignal 保留選取
    const list = signal(['A-1001', 'A-1002', 'A-1003']);
    const sel = linkedSignal<string[], string | undefined>({
      source: list,
      computation: (l, prev) => (prev && l.includes(prev.value ?? '') ? prev.value : l[0]),
    });
    sel.set('A-1002');
    list.set(['A-1002', 'A-1003']); const keep = sel();
    list.set(['A-1003']); const reset = sel();
    say(`M 選 A-1002 後清單仍含它 → ${keep}；清單不含它 → ${reset}`);

    // N. toSignal
    const subj = new Subject<number>();
    const s2 = toSignal(subj, { injector: this.injector });
    const bs = new BehaviorSubject(5);
    const s3 = toSignal(bs, { injector: this.injector });
    const s4 = toSignal(subj, { initialValue: 0, injector: this.injector });
    say(`N Subject 尚未發出：${String(s2())}；BehaviorSubject：${s3()}；initialValue：${s4()}`);
    subj.next(9);
    say(`N 發出 9 之後：${s2()}、${s4()}`);
    try { toSignal(new Subject<number>(), { requireSync: true, injector: this.injector }); } catch (e: any) { say('N ' + e.name + ' | ' + e.message); }

    return out;
  }
}
```

- 把它當成根元件啟動（`bootstrapApplication(Demo)`），開啟頁面後在 DevTools Console 執行 `await __demo.run()`，就會回傳前面各實驗的輸出列。
- `window.__lifecycleLog` 是元件記錄用的陣列；若要在 Console 操作元件實例，可另外把實例掛到一個明確命名的全域變數（教學用，正式碼不要留）。
- 實驗之間共用同一個 `qty` signal 與同一個 effect，所以某些輸出（例如 A 之後的 `qty` 值）會影響後面的讀數；文中數字是依檔案裡的順序一次跑完得到的結果。

# 專有名詞中英對照

## 為什麼購物車需要 signal

- 訊號（Signal）
- 變更偵測（Change Detection）
- 無 zone.js（Zoneless）
- 標髒（Mark Dirty）
- 衍生值（Derived Value）
- 單一真實來源（Single Source of Truth）

## signal

- 可寫訊號（Writable Signal）
- 唯讀訊號（Readonly Signal，Signal<T>）
- 相等判斷（Equality Check）
- 不可變更新（Immutable Update）
- 就地修改（In-place Mutation）
- 擴充診斷（Extended Diagnostics）
- 反應式環境（Reactive Context）

## computed

- 衍生訊號（Computed Signal）
- 惰性求值（Lazy Evaluation）
- 記憶化（Memoization）
- 動態依賴（Dynamic Dependency）
- 菱形依賴（Diamond Dependency）
- 瑕疵（Glitch）
- 不追蹤讀取（untracked）

## effect

- 副作用（Side Effect）
- 清理函式（Cleanup Function，onCleanup）
- 注入內容（Injection Context）
- 注入器（Injector）
- 銷毀參考（DestroyRef）
- 手動清理（manualCleanup）

## linkedSignal

- 連結訊號（Linked Signal）
- 來源（source）
- 計算函式（computation）
- 上一次的結果（previous）

## 與 RxJS 和資源的接點

- 互通（Interop，rxjs-interop）
- 可觀察物件（Observable）
- 主題（Subject）
- 延遲更新（Debounce）
- 資源（Resource）
- 實驗性 API（Experimental API）

## 組裝

- 單向資料流（Unidirectional Data Flow）
- 本機儲存（localStorage）
- 模板參考變數（Template Reference Variable）
- 預設變更偵測策略 OnPush（OnPush Change Detection）
