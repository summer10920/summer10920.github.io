---
title: 'JavaScript ES2022–ES2025 新語法速查：toSorted、structuredClone、Set 新方法、Iterator helpers 與 Promise.try'
categories:
  - 前端
  - JavaScript
tag:
  - JavaScript
date: 2027-04-06 12:00:00
---

![](assets/images/banner/js.png)

回查近幾年新增的 JavaScript 語法與內建方法：舊寫法是什麼、該換成哪個、有哪些會踩的行為、現在能不能上線。支援度資料取自 2026 年 12 月的 MDN 瀏覽器相容資料（browser-compat-data）與 web-features 的 Baseline 狀態，可直接執行的範例都在 Node 24 上跑過；需要更新環境才有的寫法保持註解，並標明哪個版本起可用。

<!-- more -->

ES6 的基礎（箭頭函式、解構、Promise 等）不在這裡重講，見 {% post_link javascript-modern-basics 現代基礎觀念 %}、{% post_link javascript-data-handling 資料處理 %} 與 {% post_link javascript-async-ajax-storage 非同步 %}。本篇所有範例存成 `.mjs` 檔，用 Node 24 執行，或貼進瀏覽器 Console（含頂層 await 的範例在 Console 內可直接執行）。

# 先看結論

Baseline 是 web.dev 與 MDN 用來標示「主流瀏覽器都支援」的狀態：Widely available 表示各大瀏覽器都已支援超過 30 個月，Newly available 表示剛達到全部支援。下面三組是依這個狀態加上 Node 版本整理的結論。

## 直接用

這些都已 Widely available（或等同），可以不加 fallback。括號內是 Node 最低版本，專案要跑在 Node 20 以下時請看各項細節。

- toSorted、toReversed、toSpliced、with：不改原陣列的版本（Node 20）
- at：負數索引取值（Node 16.6）
- findLast、findLastIndex：從尾端找（Node 18）
- Object.groupBy、Map.groupBy：依條件分組（Node 21）
- Array.fromAsync：把非同步來源收成陣列（Node 22）
- structuredClone：深拷貝（Node 17）
- Object.hasOwn：取代 hasOwnProperty.call（Node 16.9）
- Promise.withResolvers：把 resolve、reject 拿到外面（Node 22）
- isWellFormed、toWellFormed：檢查與修正孤立代理對（Node 20）
- replaceAll：全部取代（Node 15）
- RegExp v flag：集合運算與字串屬性（Node 20；各主流瀏覽器自 2023 年 8 月起皆支援）
- Error cause：串接錯誤原因（Node 16.9）

## 要確認目標或加 fallback

這些在 2024 年之後才全面落地，或是 Node 的 LTS 版本還沒有。

- Set 新方法（union、intersection 等）：Baseline Newly available，Node 22 起
- Iterator helpers（map、take 等）：Baseline Newly available，Safari 18.4 才有，Node 22 起
- Promise.try：Baseline Newly available，Node 22 沒有，Node 23 與 24 起才有
- RegExp.escape：Baseline Newly available，Node 24 起
- import attributes（JSON modules）：Baseline Newly available，Firefox 138、Safari 17.2
- 頂層 await：Safari 15 到 26 有已知缺陷，Safari 27 才修好；Node 只在 ESM 可用
- Iterator.concat：Chrome 146、Firefox 147、Safari 26.4、Node 26 起

## 先別用

- using 與 await using（Explicit Resource Management）：Safari 穩定版沒有
- Temporal：Safari 穩定版沒有；Node 24 沒有
- Iterator.zip、zipKeyed、join、includes、chunks、windows：Chrome 與 Safari 版本各異、Node 24 沒有

資料日期與來源在 [瀏覽器支援](#瀏覽器支援) 章。

# 陣列

陣列這一組的主題是「不要再改到原陣列」與「少寫迴圈樣板」。toSorted 這一系列是 `sort`、`reverse`、`splice` 與索引賦值的不可變版本，常見用途是 React 的 state 或任何需要保留原資料的地方。`at`、`findLast`、分組與 `Array.fromAsync` 則是把常見的手寫迴圈換成一個方法。基礎的陣列方法見 {% post_link javascript-data-handling 資料處理 %}。

## toSorted、toReversed、toSpliced 與 with

回傳新陣列而不修改原陣列：`toSorted` 對應 `sort`，`toReversed` 對應 `reverse`，`toSpliced` 對應 `splice`，`with` 對應 `arr[i] = x`。

```js array-copy.mjs
const nums = [3, 1, 2];

// 舊寫法：先複製，再改複本
const oldSorted = [...nums].sort((a, b) => a - b);
const oldReversed = [...nums].reverse();
const oldSpliced = [...nums];
oldSpliced.splice(1, 1, 'x', 'y');
const oldWith = [...nums];
oldWith[0] = 99;

// 新寫法：一步完成，nums 不變
console.log(nums.toSorted((a, b) => a - b)); // [ 1, 2, 3 ]
console.log(nums.toReversed()); // [ 2, 1, 3 ]
console.log(nums.toSpliced(1, 1, 'x', 'y')); // [ 3, 'x', 'y', 2 ]
console.log(nums.with(0, 99)); // [ 99, 1, 2 ]
console.log(nums); // [ 3, 1, 2 ]，原陣列沒被動到
```

注意事項：

- 預設比較函式是轉成字串再比：`[10, 9, 1].toSorted()` 得到 `[1, 10, 9]`，數字排序一定要傳比較函式（跟 `sort` 一樣）
- `with` 的索引超出範圍會丟 RangeError：`nums.with(5, 1)` 輸出 `RangeError: Invalid index : 5`；舊寫法 `arr[5] = 1` 則會默默拉長陣列
- 都是淺拷貝：元素若是物件，新舊陣列共用同一個物件。對 `[{ n: 2 }, { n: 1 }]` 做 `toSorted` 後改新陣列第一個元素的 `n`，原陣列裡的物件也跟著變
- 稀疏陣列（有空洞的陣列）會被補成 `undefined`：`[1, , 3].toSorted()` 得到 `[1, 3, undefined]`
- 凍結陣列也能用：`Object.freeze([3, 1, 2]).toSorted()` 可正常回傳，`sort()` 則會丟 `TypeError: Cannot assign to read only property '0'`
- TypedArray 也有同名方法

支援度：

- Baseline Widely available（2023 年 7 月 Newly、2026 年 1 月 Widely）
- Chrome 與 Edge 110、Firefox 115、Safari 16、Node 20
- Node 18 以下沒有，要 polyfill（core-js 有收）

## at

用負數索引從尾端取值：`arr.at(-1)` 取代 `arr[arr.length - 1]`。

```js at.mjs
const nums = [3, 1, 2];

// 舊寫法
console.log(nums[nums.length - 1]); // 2
// 新寫法
console.log(nums.at(-1)); // 2
console.log(nums.at(5)); // undefined，超出範圍不丟錯
```

注意事項：

- 字串與 TypedArray 也有 `at`
- 只讀不寫；要改值請用 `with`
- 索引是 `NaN` 時視為 0

支援度：

- Baseline Widely available（2022 年 3 月 Newly、2024 年 9 月 Widely）
- Chrome 與 Edge 92、Firefox 90、Safari 15.4、Node 16.6

## findLast 與 findLastIndex

從陣列尾端往前找第一個符合條件的元素或索引。

```js find-last.mjs
const orders = [
  { id: 1, paid: true },
  { id: 2, paid: false },
  { id: 3, paid: true },
];

// 舊寫法：複製、反轉、再找
const oldLast = [...orders].reverse().find((o) => o.paid);

// 新寫法
console.log(orders.findLast((o) => o.paid)); // { id: 3, paid: true }
console.log(orders.findLastIndex((o) => o.paid)); // 2
console.log(orders.findLast((o) => o.id > 9)); // undefined
console.log(orders.findLastIndex((o) => o.id > 9)); // -1
```

注意事項：

- 找不到時 `findLast` 回 `undefined`、`findLastIndex` 回 `-1`，跟 `find`、`findIndex` 一致
- 不複製陣列，所以大陣列比「複製再反轉」省記憶體
- 舊寫法 `[...arr].reverse().findIndex(...)` 回傳的是反轉後的索引，要再換算；`findLastIndex` 直接回原陣列的索引

支援度：

- Baseline Widely available（2022 年 8 月 Newly、2025 年 2 月 Widely）
- Chrome 與 Edge 97、Firefox 104、Safari 15.4、Node 18

## Object.groupBy 與 Map.groupBy

依回呼函式回傳的鍵把可迭代物件分組，取代手寫的 `reduce` 分組。

```js group-by.mjs
const inventory = [
  { name: '鍵盤', type: 'gear' },
  { name: '滑鼠', type: 'gear' },
  { name: '咖啡', type: 'food' },
];

// 舊寫法
const oldGroups = inventory.reduce((acc, item) => {
  (acc[item.type] ??= []).push(item);
  return acc;
}, {});

// 新寫法：鍵是字串（或 Symbol）時用 Object.groupBy
const byType = Object.groupBy(inventory, (item) => item.type);
console.log(byType);
// [Object: null prototype] {
//   gear: [ { name: '鍵盤', type: 'gear' }, { name: '滑鼠', type: 'gear' } ],
//   food: [ { name: '咖啡', type: 'food' } ]
// }

// 鍵要是任意值（布林、物件）時用 Map.groupBy
const byGear = Map.groupBy(inventory, (item) => item.type === 'gear');
console.log(byGear);
// Map(2) {
//   true => [ { name: '鍵盤', ... }, { name: '滑鼠', ... } ],
//   false => [ { name: '咖啡', ... } ]
// }
```

注意事項：

- `Object.groupBy` 回傳的物件沒有原型（`Object.getPrototypeOf(byType)` 是 `null`），所以 `byType.hasOwnProperty` 是 `undefined`，要檢查鍵請用 `Object.hasOwn`
- 這個設計是為了讓 `'toString'`、`'constructor'` 這類鍵可以安全當分組名：`Object.groupBy([1, 2, 3], () => 'toString')` 得到 `{ toString: [1, 2, 3] }`
- 回呼函式的鍵會被轉成屬性鍵（字串或 Symbol）；數字鍵會變字串，要保留型別請用 `Map.groupBy`
- 第一個參數是任何可迭代物件，不限陣列
- 沒有 `Array.prototype.groupBy`：早期提案曾設計成陣列實例方法，後來因為與既有程式庫衝突改成靜態方法，所以要呼叫的是 `Object.groupBy(陣列, 函式)`

支援度：

- Baseline Widely available（2024 年 3 月 Newly、2026 年 9 月 Widely）
- Chrome 與 Edge 117、Firefox 119、Safari 17.4、Node 21
- Node 20 沒有，Node 22 起可用

## Array.fromAsync

把非同步可迭代物件（async iterable）、含 Promise 的陣列或類陣列物件收成陣列，回傳 Promise。

```js from-async.mjs
async function* pages() {
  yield 1;
  yield 2;
  yield 3;
}

// 舊寫法：for await 手動收集
const oldList = [];
for await (const page of pages()) oldList.push(page);

// 新寫法
console.log(await Array.fromAsync(pages())); // [ 1, 2, 3 ]

// 可以傳 mapFn，並且會先 await 每個元素
console.log(await Array.fromAsync([Promise.resolve('a'), 'b'], (x) => x + '!'));
// [ 'a!', 'b!' ]

// 類陣列物件
console.log(await Array.fromAsync({ length: 2, 0: Promise.resolve('x'), 1: 'y' }));
// [ 'x', 'y' ]
```

注意事項：

- 對含 Promise 的普通陣列，它跟 `Promise.all` 不同：`Array.fromAsync` 依序等待每個元素，不是同時等待。要並行請繼續用 `Promise.all`；非同步產生器（本來就是一個一個產出）才適合 `fromAsync`
- 任何一個元素 rejected，整體就 rejected
- 傳入同步可迭代物件時，結果順序與輸入順序相同

支援度：

- Baseline Widely available（2024 年 1 月 Newly、2026 年 7 月 Widely）
- Chrome 與 Edge 121、Firefox 115、Safari 16.4、Node 22
- TC39 標示為 ES2026 規格，所以它雖然已可用，但不在「ES2025」範圍內

# 物件與複製

這一組處理兩件事：複製一份真正獨立的資料，以及安全判斷物件有沒有某個自有屬性。

## structuredClone

深拷貝內建函式，取代 `JSON.parse(JSON.stringify(x))`。

```js structured-clone.mjs
const original = {
  at: new Date(0),
  tags: new Set(['a']),
  stock: new Map([[1, { qty: 3 }]]),
  pattern: /a/g,
  big: 10n,
  nested: { list: [1, 2] },
};

// 舊寫法：JSON 轉一圈
const viaJson = JSON.parse(JSON.stringify({ at: new Date(0), n: NaN, u: undefined, i: Infinity }));
console.log(viaJson); // { at: '1970-01-01T00:00:00.000Z', n: null, i: null }，日期變字串、NaN 變 null、undefined 消失

// 新寫法
const copy = structuredClone(original);
console.log(copy.at instanceof Date); // true，仍是 Date
console.log(copy.tags, copy.stock); // Set(1) { 'a' } Map(1) { 1 => { qty: 3 } }
console.log(copy.nested !== original.nested); // true，是獨立的物件

// 循環參考也能複製（JSON 會丟錯）
const loop = {};
loop.self = loop;
const looped = structuredClone(loop);
console.log(looped.self === looped); // true，新物件的 self 指向它自己
```

注意事項：

- 不能複製函式與 Symbol，會丟 `DataCloneError`：`structuredClone(() => 1)` 輸出 `DataCloneError: ()=>1 could not be cloned.`；物件裡有方法（`{ f() {} }`）也一樣
- 類別實例會被複製成普通物件，原型鏈與 getter 都不保留：`structuredClone(new P()) instanceof P` 是 `false`
- 保留 `undefined` 與 `NaN`，這點與 JSON 不同
- 可以傳 `{ transfer: [...] }` 轉移 ArrayBuffer 等可轉移物件的所有權（不複製、直接移走）
- 支援 `Error`，且會保留 `cause`
- DOM 節點不能複製

支援度：

- Baseline Widely available（2022 年 3 月 Newly、2024 年 9 月 Widely）
- Chrome 與 Edge 98、Firefox 94、Safari 15.4、Node 17
- 不是 ECMAScript 規格，而是 HTML 規格定義的全域函式，但 Node、Deno、Bun 都實作了

## Object.hasOwn

判斷物件有沒有某個自有屬性，取代 `Object.prototype.hasOwnProperty.call`。

```js has-own.mjs
const order = { id: 1 };
const dict = Object.create(null); // 沒有原型的物件
dict.x = 1;

// 舊寫法：為了避開原型被覆寫或沒有原型，要寫得很長
console.log(Object.prototype.hasOwnProperty.call(dict, 'x')); // true

// 新寫法
console.log(Object.hasOwn(order, 'id')); // true
console.log(Object.hasOwn(order, 'toString')); // false，繼承來的不算
console.log(Object.hasOwn(dict, 'x')); // true

// 直接呼叫 dict.hasOwnProperty 會失敗
try {
  dict.hasOwnProperty('x');
} catch (e) {
  console.log(e.name + ': ' + e.message); // TypeError: dict.hasOwnProperty is not a function
}
```

注意事項：

- 只看自有屬性，不看原型鏈；要看原型鏈用 `in`
- 想知道陣列有沒有某個索引也可用：`Object.hasOwn([1, , 3], 1)` 是 `false`
- `Object.groupBy` 回傳的就是無原型物件，兩者常一起出現

支援度：

- Baseline Widely available（2022 年 3 月 Newly、2024 年 9 月 Widely）
- Chrome 與 Edge 93、Firefox 92、Safari 15.4、Node 16.9

# 集合與迭代

Set 新方法讓集合運算有了標準寫法，Iterator helpers 則讓產生器、`Map.keys()` 這類迭代器可以像陣列一樣鏈式處理，而且是惰性求值（lazy evaluation，要用到才計算）。兩者都是 ES2025，Baseline 狀態都是 Newly available，上線前先確認 Safari 與 Node 版本。

## Set 新方法

`union`、`intersection`、`difference`、`symmetricDifference` 回傳新 Set；`isSubsetOf`、`isSupersetOf`、`isDisjointFrom` 回傳布林。

```js set-methods.mjs
const a = new Set([1, 2, 3]);
const b = new Set([3, 4]);

// 舊寫法
const oldUnion = new Set([...a, ...b]);
const oldIntersection = new Set([...a].filter((x) => b.has(x)));
const oldDifference = new Set([...a].filter((x) => !b.has(x)));

// 新寫法
console.log(a.union(b)); // Set(4) { 1, 2, 3, 4 }
console.log(a.intersection(b)); // Set(1) { 3 }
console.log(a.difference(b)); // Set(2) { 1, 2 }，在 a 不在 b
console.log(a.symmetricDifference(b)); // Set(3) { 1, 2, 4 }，只在其中一邊
console.log(a.isSubsetOf(new Set([1, 2, 3, 4]))); // true
console.log(a.isSupersetOf(new Set([1]))); // true
console.log(a.isDisjointFrom(new Set([9]))); // true，沒有交集
console.log(a); // Set(3) { 1, 2, 3 }，原 Set 不變
```

注意事項：

- 參數要是「類 Set」（set-like）物件：需有 `size`、`has()`、`keys()`。Map 可以直接傳：`a.intersection(new Map([[1, 'x'], [3, 'y']]))` 得到 `Set(2) { 1, 3 }`
- 普通陣列不是類 Set：`a.union([1, 2])` 丟 `TypeError: The .size property is NaN`，要先 `new Set([1, 2])`
- 結果的順序有規則：`union` 是 `this` 的元素在前、`other` 獨有的在後（`new Set([3, 1]).union(new Set([2, 1]))` 展開是 `[3, 1, 2]`）；`intersection` 的順序依較小那個集合而定
- 都回傳新 Set，不改原本的 Set

支援度：

- Baseline Newly available（2024 年 6 月）；滿 30 個月升為 Widely 的日期約在 2026 年 12 月，請以 web.dev 當下顯示為準
- Chrome 與 Edge 122、Firefox 127、Safari 17、Node 22
- Node 20 沒有；舊環境用 core-js 的 polyfill

## Iterator helpers

在 `Iterator.prototype` 上提供 `map`、`filter`、`take`、`drop`、`flatMap`、`reduce`、`toArray`、`forEach`、`some`、`every`、`find`，並有 `Iterator.from` 把任何迭代物件包成 Iterator。

```js iterator-helpers.mjs
function* nat() {
  let n = 0;
  while (true) yield n++; // 無限序列
}

// 舊寫法：無限序列沒辦法用陣列方法，只能手寫迴圈
const oldResult = [];
for (const n of nat()) {
  if (n % 2) oldResult.push(n * n);
  if (oldResult.length === 4) break;
}

// 新寫法：鏈式處理，最後才用 toArray 取值
console.log(nat().filter((n) => n % 2).map((n) => n * n).take(4).toArray());
// [ 1, 9, 25, 49 ]
console.log(nat().drop(3).take(2).toArray()); // [ 3, 4 ]
console.log(nat().some((n) => n > 5)); // true
console.log(nat().take(5).reduce((sum, n) => sum + n, 0)); // 10

// 對 Map、Set、陣列的迭代器也能用
const doubled = [1, 2, 3].values().map((x) => x * 2);
console.log(doubled.next()); // { value: 2, done: false }
console.log([...doubled]); // [ 4, 6 ]，剩下的

// 惰性：只算到需要的那一個
const log = [];
[1, 2, 3, 4].values().map((x) => { log.push('map' + x); return x; }).filter((x) => x > 1).take(1).toArray();
console.log(log); // [ 'map1', 'map2' ]

const arrayLog = [];
[1, 2, 3, 4].map((x) => { arrayLog.push('map' + x); return x; }).filter((x) => x > 1).slice(0, 1);
console.log(arrayLog); // [ 'map1', 'map2', 'map3', 'map4' ]，陣列版全部算完
```

注意事項：

- 這些方法回傳的是 Iterator，不是陣列；要陣列請呼叫 `toArray()`，不然 `console.log` 只會看到 `[object Iterator Helper]`
- 迭代器只能走一遍：用過 `next()` 的位置不會倒回去，`[...doubled]` 只會得到剩下的
- 陣列本身沒有這些方法，要先 `.values()` 或 `Iterator.from(arr)`；陣列已有的 `map`、`filter` 繼續用陣列版即可
- 資料量小時，陣列方法比較直覺；Iterator helpers 的價值在無限序列、產生器與「只需要前幾筆」的情境
- 純陣列轉換不需要它，不要為了鏈式而額外包一層

支援度：

- Baseline Newly available（2025 年 3 月）
- Chrome 與 Edge 122、Firefox 131、Safari 18.4、Node 22
- 比 Set 新方法晚：Safari 要 18.4（2025 年 3 月）才有

## Iterator.concat

把多個可迭代物件串成一個 Iterator，取代產生器加 `yield*` 的樣板。

```js iterator-concat.mjs
// 舊寫法
function* oldConcat(...iterables) {
  for (const it of iterables) yield* it;
}
console.log(oldConcat([1, 2], new Set([3])).toArray()); // [ 1, 2, 3 ]

// 新寫法（Node 26、Chrome 146、Firefox 147、Safari 26.4 起）
// console.log(Iterator.concat([1, 2], new Set([3])).toArray()); // [ 1, 2, 3 ]
```

支援度：

- Baseline Newly available（2026 年 3 月）
- Chrome 與 Edge 146、Firefox 147、Safari 26.4、Node 26
- Node 24 沒有，所以上面新寫法保持註解；需要時用 `oldConcat` 當 fallback

# 非同步

非同步這組是兩個小工具：`Promise.withResolvers` 解決「要在 Promise 外面決定結果」的樣板，`Promise.try` 解決「函式可能同步丟錯也可能回傳 Promise」的統一處理。`Array.fromAsync` 也屬於這一類，寫在上面的陣列一章。Promise 的基礎見 {% post_link javascript-async-ajax-storage 非同步 %}。

## Promise.withResolvers

一次回傳 `{ promise, resolve, reject }`，取代把 resolve 存到外層變數的寫法。

```js with-resolvers.mjs
// 舊寫法：先宣告變數，再在 executor 裡賦值
let oldResolve;
const oldPromise = new Promise((resolve) => {
  oldResolve = resolve;
});

// 新寫法
const { promise, resolve, reject } = Promise.withResolvers();
setTimeout(() => resolve('done'), 10);
console.log(await promise); // done

const failing = Promise.withResolvers();
failing.reject(new Error('no'));
try {
  await failing.promise;
} catch (e) {
  console.log(e.message); // no
}
```

注意事項：

- 適合事件轉 Promise、佇列、「等使用者按下確定」這類 resolve 與建立 Promise 分開在不同地方的情況
- 要在 executor 裡就能決定結果的普通情況，繼續用 `new Promise`，不需要換
- `resolve` 與 `reject` 只有第一次呼叫有效，跟原本一樣
- 是靜態方法，`this` 要是 Promise 建構函式；解構出來的 `resolve` 不需要 `this`

支援度：

- Baseline Widely available（2024 年 3 月 Newly、2026 年 9 月 Widely）
- Chrome 與 Edge 119、Firefox 121、Safari 17.4、Node 22

## Promise.try

呼叫一個函式，同步丟出的錯誤也會變成 rejected Promise，不需要自己包 `try/catch`。

```js promise-try.mjs
function loadConfig() {
  throw new Error('sync boom'); // 同步丟錯
}

// 舊寫法 1：Promise.resolve().then(fn) 會讓 fn 延後到微任務才執行
// 舊寫法 2：new Promise((resolve) => resolve(fn())) 保持同步執行，但寫起來冗長
const oldWay = new Promise((resolve) => resolve(loadConfig())).catch((e) => 'caught ' + e.message);
console.log(await oldWay); // caught sync boom

// 新寫法
console.log(await Promise.try(loadConfig).catch((e) => 'caught ' + e.message)); // caught sync boom
console.log(await Promise.try(() => 42)); // 42，回傳值也會被包成 Promise
console.log(await Promise.try((a, b) => a + b, 1, 2)); // 3，可以直接傳參數

// 差異：Promise.try 會「同步」執行函式，Promise.resolve().then 不會
const order = [];
Promise.try(() => order.push('try fn'));
order.push('after');
Promise.resolve().then(() => order.push('then fn'));
await null;
console.log(order); // [ 'try fn', 'after', 'then fn' ]
```

注意事項：

- 函式會「立刻同步執行」，不是延到下一個微任務；這是它與 `Promise.resolve().then(fn)` 最大的差別，也是舊寫法 2 能完全替代的原因
- 解決的場景：一個 API 可能回傳 Promise 也可能同步丟錯，呼叫端想用單一 `.catch` 處理
- 如果函式本身已經是 `async`，不需要它：`async` 函式本來就把同步錯誤轉成 rejected Promise
- Node 22 沒有，這是 Node LTS 常見的坑；fallback 用 `new Promise((resolve) => resolve(fn()))`

支援度：

- Baseline Newly available（2025 年 1 月）
- Chrome 與 Edge 128、Firefox 134、Safari 18.2、Node 23（Node 24 起為 LTS）
- Node 22 沒有

# 字串與正規

這一組是字串編碼的安全性（孤立代理對）、一直缺位的全部取代，以及兩個正規表示式的進階功能：`v` flag 的集合運算與 `RegExp.escape` 的轉義。基礎的字串處理見 {% post_link javascript-modern-basics 現代基礎觀念 %}。

## isWellFormed 與 toWellFormed

JavaScript 字串是 UTF-16，如果有孤立的代理對（lone surrogate，只有半個的 Unicode 字元碼）就是不合法字串。`isWellFormed` 檢查，`toWellFormed` 把孤立的碼元換成替代字元 U+FFFD。

```js well-formed.mjs
const bad = 'ab\uD800c'; // \uD800 是孤立的高代理碼元

console.log(bad.isWellFormed()); // false
console.log('ab'.isWellFormed()); // true
console.log(bad.toWellFormed() === 'ab�c'); // true

// 舊寫法：靠 encodeURIComponent 丟錯來偵測
try {
  encodeURIComponent(bad);
} catch (e) {
  console.log(e.name + ': ' + e.message); // URIError: URI malformed
}

// 新寫法：先修正再編碼
console.log(encodeURIComponent(bad.toWellFormed())); // ab%EF%BF%BDc
```

注意事項：

- 會出現孤立代理對的來源：用 `slice` 切在表情符號中間、`charCodeAt` 逐碼元拼字串
- 需要字串合法的地方：`encodeURIComponent`、`TextEncoder`、`fetch` 的 URL 與 body、`structuredClone` 傳進 Worker
- `TextEncoder` 遇到孤立代理對不丟錯，而是靜默替換成 U+FFFD；`isWellFormed` 讓你在這之前就發現
- 一般業務資料用不到，是「處理使用者貼上的任意文字」才需要的檢查

支援度：

- Baseline Widely available（2023 年 10 月 Newly、2026 年 4 月 Widely）
- Chrome 與 Edge 111、Firefox 119、Safari 16.4、Node 20

## replaceAll

取代所有符合的字串，不用再寫全域正規。

```js replace-all.mjs
// 舊寫法：replace 只換第一個，要全部換得用 /g 正規並手動轉義 .
console.log('a.b.c'.replace('.', '-')); // a-b.c，只換第一個
console.log('a.b.c'.replace(/\./g, '-')); // a-b-c

// 新寫法
console.log('a.b.c'.replaceAll('.', '-')); // a-b-c，字串不是正規，. 不需轉義

// 也可以傳全域正規，與回呼函式
console.log('x-1 x-2'.replaceAll(/x-(\d)/g, '$1')); // 1 2
console.log('abc'.replaceAll('b', (m, i) => m.toUpperCase() + i)); // aB1c

try {
  'a'.replaceAll(/a/, 'x');
} catch (e) {
  console.log(e.name + ': ' + e.message);
  // TypeError: String.prototype.replaceAll called with a non-global RegExp argument
}
```

注意事項：

- 傳正規時一定要有 `g` flag，否則丟 TypeError（上面輸出的訊息）；這是刻意的，避免你以為會全部取代
- 取代字串裡的 `$&`、`$1` 等特殊樣式仍然有效，要字面的 `$` 請寫 `$$`
- 要用「使用者輸入」當搜尋字串時，用 `replaceAll(字串, ...)` 就不用轉義；若必須轉成正規，用下面的 `RegExp.escape`

支援度：

- Baseline Widely available（2020 年 8 月 Newly、2023 年 2 月 Widely）
- Chrome 與 Edge 85、Firefox 77、Safari 13.1、Node 15

## RegExp v flag

`v` 是 `u`（Unicode）的升級版，加入字元集合的交集與差集運算、字串屬性（可以比對整個表情符號序列）與 `\q{}` 字串字面量。

```js regexp-v-flag.mjs
// 差集 --：字母但不含小寫 a-z
console.log(/[\p{L}--[a-z]]/v.test('a')); // false
console.log(/[\p{L}--[a-z]]/v.test('A')); // true

// 交集 &&：字母且是 ASCII
console.log(/[\p{L}&&\p{ASCII}]/v.test('é')); // false
console.log(/[\p{L}&&\p{ASCII}]/v.test('e')); // true

// 字串屬性：RGI_Emoji 能整個比對家庭表情（多個碼位組成）
console.log(/^\p{RGI_Emoji}$/v.test('👨‍👩‍👧‍👦')); // true
// 舊寫法：u flag 的 \p{Emoji} 只認單一碼位，比對不到組合序列
console.log(/^\p{Emoji}$/u.test('👨‍👩‍👧‍👦')); // false

// \q{} 可在集合裡放多字元字串
console.log(/[\q{abc|d}]/v.test('abc')); // true

console.log(/[a-z]/iv.unicodeSets, /[a-z]/iv.flags); // true iv
```

注意事項：

- `v` 與 `u` 不能同時使用，`v` 是它的嚴格超集
- `v` 對字元集合裡的語法更嚴格：`new RegExp('[(]', 'v')` 丟 `SyntaxError: Invalid regular expression: /[(]/v: Invalid character in character class`，必須寫成 `[\(]`；同一個 `[(]` 在 `u` 下是合法的
- 屬性存取是 `regex.unicodeSets`

支援度：

- ES2024；Chrome 與 Edge 112、Firefox 116、Safari 17、Node 20
- 由於 web-features 把 `unicodeSets` 併入整個「RegExp」特徵，Baseline 欄位不單獨列出；各主流瀏覽器自 2023 年 8 月（Firefox 116）起都支援

## RegExp.escape

把任意字串轉成可安全放進正規表示式的字面量，取代自己寫的轉義函式。

```js regexp-escape.mjs
const userInput = 'price (USD) [new]?';

// 舊寫法：自己維護一個要轉義的字元清單
const oldEscaped = userInput.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
console.log(oldEscaped); // price \(USD\) \[new\]\?

// 新寫法
const escaped = RegExp.escape(userInput);
console.log(escaped); // \x70rice\x20\(USD\)\x20\[new\]\?
console.log(new RegExp(escaped).test(userInput)); // true
console.log(RegExp.escape('a b'), RegExp.escape('1a')); // \x61\x20b \x31a
```

注意事項：

- 輸出看起來比舊寫法怪：開頭是英文字母或數字會被轉成 `\x70` 這種十六進位跳脫，空白也會轉成 `\x20`。這是刻意的：轉義後的字串可能被接在 `\0` 或 `\c` 這類序列後面，開頭若是字母或數字會被解析成別的意思，改成十六進位就不會；比對行為與原字串一致
- 不要拿它的輸出當「顯示用」字串
- 只轉義字面量，不處理 `v` flag 專屬的集合語法

支援度：

- Baseline Newly available（2025 年 5 月）
- Chrome 與 Edge 136、Firefox 134、Safari 18.2、Node 24
- Node 22 沒有，fallback 用上面的舊寫法

# 語言特性

這一組是語法或模組層級的功能，不是函式庫方法：錯誤串接、模組頂層的 await 與 JSON 匯入。

## Error cause

建立 Error 時傳 `{ cause }`，把原始錯誤串在新錯誤後面，保留完整的錯誤鏈。

```js error-cause.mjs
// 舊寫法：把原始訊息拼進新訊息，或自己加屬性，原始 stack 就丟了
// 新寫法
try {
  try {
    JSON.parse('{x');
  } catch (e) {
    throw new Error('設定檔讀取失敗', { cause: e });
  }
} catch (e) {
  console.log(e.message); // 設定檔讀取失敗
  console.log(e.cause.name); // SyntaxError
  console.log(e.cause.message); // Expected property name or '}' in JSON at position 1 (line 1 column 2)
  console.log(Object.hasOwn(e, 'cause')); // true
}

console.log(new Error('x').cause); // undefined
console.log(Object.hasOwn(new Error('x'), 'cause')); // false，沒傳就不存在
console.log(Object.hasOwn(new Error('x', { cause: undefined }), 'cause')); // true，傳了 undefined 也算有
```

注意事項：

- `cause` 可以是任何值，不限 Error 物件
- Node 與 Chrome DevTools 會把 `cause` 連同它的 stack 一起印出（Node 顯示 `[cause]`）
- 建議每一層 `catch` 轉型時都帶上 `cause`，不要只留新訊息
- `AggregateError` 與其他 Error 子類別的建構函式也接受第二個選項參數

支援度：

- Baseline Widely available（2021 年 9 月 Newly、2024 年 3 月 Widely）
- Chrome 與 Edge 93、Firefox 91、Safari 15、Node 16.9

## 頂層 await

在 ES module 的最上層直接用 `await`，不用包成 async 函式。

```js top-level-await.mjs
import { readFile } from 'node:fs/promises';

// 舊寫法：包成立即執行的 async 函式
// (async () => { const text = await readFile(...); })();

// 新寫法：模組最上層直接 await
const text = await readFile(new URL(import.meta.url), 'utf8');
console.log(text.length > 0); // true
```

注意事項：

- 只在 ES module 可用：瀏覽器是 `<script type="module">`，Node 是 `.mjs` 檔或 `package.json` 的 `"type": "module"`；CommonJS 的 `.cjs` 與一般 `<script>` 不行（會是 SyntaxError）
- 匯入這個模組的其他模組，會等它的 await 完成才開始執行；await 的是慢請求時，會拖慢整條匯入鏈
- Safari 15 到 26 有已知缺陷：多個模組同時匯入一個含頂層 await 的模組時會出問題（WebKit bug 242740），Safari 27 才修好，因此 web-features 把 Baseline 的 Newly 日期定在 2026 年 9 月
- Node 14.8 起可用於 ESM

支援度：

- Baseline Newly available（2026 年 9 月，受 Safari 27 修正影響）
- Chrome 與 Edge 89、Firefox 89、Safari 15（有缺陷）到 27（修正）、Node 14.8（僅 ESM）

## import attributes 與 JSON modules

`import ... with { type: 'json' }` 把 JSON 檔當模組直接匯入，取代 `fetch` 加 `JSON.parse` 或 `readFile`。

```js import-json.mjs
// 假設同資料夾有 config.json：{"name":"shop","tax":0.05}

// 舊寫法
import { readFile } from 'node:fs/promises';
const old = JSON.parse(await readFile(new URL('./config.json', import.meta.url), 'utf8'));

// 靜態匯入
import config from './config.json' with { type: 'json' };
console.log(config.tax); // 0.05

// 動態匯入：第二個參數
const mod = await import('./config.json', { with: { type: 'json' } });
console.log(mod.default); // { name: 'shop', tax: 0.05 }

// 沒寫屬性會失敗
try {
  await import('./config.json');
} catch (e) {
  console.log(e.code); // ERR_IMPORT_ATTRIBUTE_MISSING
}
```

注意事項：

- JSON 模組只有 default 匯出，沒有具名匯出
- 瀏覽器需要伺服器回傳正確的 JSON MIME type；`with { type: 'json' }` 是安全機制，避免把不是 JSON 的內容當成程式碼執行
- 舊語法是 `assert { type: 'json' }`，已被 `with` 取代，新程式碼一律寫 `with`
- 同一個語法也用於 CSS modules（`type: 'css'`），但那個還不是 Baseline

支援度：

- Baseline Newly available（2025 年 4 月）
- Chrome 與 Edge 123、Firefox 138、Safari 17.2、Node 22（已穩定；Node 24 實測可用且無警告）
- 使用打包器（Vite、webpack、esbuild）時，打包器本來就能匯入 JSON，不一定需要這個語法

# 還不建議上線

這一組的共同點是：Baseline 還不是 Newly available，原因都是 Safari 的穩定版尚未釋出，或 Node 的 LTS 版本還沒有。因為不是「語法糖」，缺了就會語法錯誤或整段壞掉，所以不建議正式環境直接使用，要用請走轉譯（TypeScript、Babel）或 polyfill。

## using 與 await using

Explicit Resource Management：用 `using` 宣告的變數，在離開區塊時自動呼叫它的 `[Symbol.dispose]()`，取代 `try/finally` 的清理樣板。

```js using.mjs
const logs = [];

function open(name) {
  logs.push('open ' + name);
  return { name, [Symbol.dispose]() { logs.push('close ' + name); } };
}

// 舊寫法
{
  const a = open('A');
  try {
    logs.push('old work');
  } finally {
    a[Symbol.dispose]();
  }
}

// 新寫法：離開區塊時，依宣告的相反順序釋放
{
  using a = open('A');
  using b = open('B');
  logs.push('work');
}
console.log(logs.slice(-5));
// [ 'open A', 'open B', 'work', 'close B', 'close A' ]

// 非同步版本用 await using 與 Symbol.asyncDispose
const asyncLog = [];
async function run() {
  await using conn = { async [Symbol.asyncDispose]() { await null; asyncLog.push('async close'); } };
  asyncLog.push('body');
}
await run();
console.log(asyncLog); // [ 'body', 'async close' ]

// DisposableStack：把多個清理動作收在一起
const stack = new DisposableStack();
stack.defer(() => console.log('defer 1'));
stack.defer(() => console.log('defer 2'));
stack.dispose(); // 先印 defer 2，再印 defer 1
```

支援度：

- Baseline 狀態：不是 Baseline（Safari 穩定版沒有）
- Chrome 與 Edge 134、Firefox 141、Node 24
- Safari：27.3 Beta（2026 年 12 月 7 日釋出的測試版）才加入 Explicit Resource Management，穩定版還沒有
- TC39 預計為 ES2027 規格
- 要在 Safari 使用，必須由 TypeScript 或 Babel 轉譯；轉譯後的行為與原生版細節可能不同

## Temporal

取代 `Date` 的新時間 API：不可變、有時區感知、日期與時間類型分開。

```js temporal.mjs
// 舊寫法：Date 的 setMonth 會溢位
const d = new Date(2026, 0, 31); // 2026-01-31
d.setMonth(1); // 設成 2 月，但 2 月沒有 31 日
console.log(d.toDateString()); // Tue Mar 03 2026，跳到 3 月了

// 新寫法（規格行為；需要支援 Temporal 的環境）
// const date = Temporal.PlainDate.from('2026-01-31');
// console.log(date.add({ months: 1 }).toString()); // 2026-02-28，預設把溢位的日期收進月底
// console.log(date.toString()); // 2026-01-31，原物件不變，add 回傳新物件
```

注意事項：

- 型別分得很細：`PlainDate`（只有日期）、`PlainTime`、`PlainDateTime`、`ZonedDateTime`（含時區）、`Instant`（時間線上的一點）、`Duration`
- 所有物件不可變，沒有 `Date` 那種 `setX` 改自己的陷阱
- 月份從 1 開始，不是 `Date` 的 0 開始

支援度：

- Baseline 狀態：不是 Baseline（Safari 穩定版沒有）
- Chrome 與 Edge 144、Firefox 139、Node 26
- Node 24 沒有（`typeof Temporal` 是 `undefined`）
- Safari：27.3 Beta 才加入，穩定版還沒有
- 需要時用 `@js-temporal/polyfill` 或 `temporal-polyfill`；等 Safari 穩定版之後再評估是否直接用原生

## Iterator.zip 與其他新的 Iterator 方法

`Iterator.zip`、`Iterator.zipKeyed` 把多個迭代器並排成元組，`join`、`includes`、`chunks`、`windows` 是繼 helpers 之後的新增方法。

```js iterator-zip.mjs
// 舊寫法：兩個陣列並排，用索引取
const names = ['鍵盤', '滑鼠'];
const prices = [1200, 450];
console.log(names.map((n, i) => [n, prices[i]])); // [ [ '鍵盤', 1200 ], [ '滑鼠', 450 ] ]

// 新寫法（需要支援的環境）
// console.log(Iterator.zip([names, prices]).toArray()); // [ [ '鍵盤', 1200 ], [ '滑鼠', 450 ] ]
```

支援度：

- Baseline 狀態：不是 Baseline
- `Iterator.zip` 與 `zipKeyed`：Chrome 與 Edge 153、Firefox 148、Safari 27.3 Beta、Node 24 沒有
- `Iterator.prototype.join`：Chrome 153、Firefox 154、Safari 27.3 Beta
- `Iterator.prototype.includes`：Chrome 154、Firefox 154、Safari 27.3 Beta
- `chunks` 與 `windows`：目前 Firefox 154 與 Safari 27.3 Beta，Chrome 尚未支援
- 這些都是新提案，名稱與細節仍可能調整，生產環境不要用

# 瀏覽器支援

單一功能的支援度差異大，以下挑最容易讓人上線出事的幾項。查個別功能請到 MDN 該方法頁面最下方的 Browser compatibility 表，或 web.dev 的 Baseline 狀態；本篇數字取自 2026 年 12 月的 MDN browser-compat-data 與 web-features 3.50.0，Safari 27.3 的狀態來自 Apple 2026 年 12 月 7 日的 Beta 版發行說明。

不加 fallback 就能用的 toSorted 家族：

{% caniuse mdn-javascript_builtins_array_tosorted %}

分組：

{% caniuse mdn-javascript_builtins_object_groupby %}

Set 新方法：

{% caniuse mdn-javascript_builtins_set_union %}

Iterator helpers：

{% caniuse mdn-javascript_builtins_iterator_map %}

Promise.try：

{% caniuse mdn-javascript_builtins_promise_try %}

Temporal：

{% caniuse temporal %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted %}
Array 實例的 toSorted() 方法是 sort() 方法的複製版本。
{% endblockquote %}

- 規格進度：TC39 已完成提案清單 <https://github.com/tc39/proposals/blob/main/finished-proposals.md>
- Baseline：<https://web.dev/baseline>
- Node 版本對照：每一項的 MDN 頁面最下方 Browser compatibility 表有 Node.js 欄

# 專有名詞中英對照

## 陣列

- 不可變（immutable）
- 淺拷貝（shallow copy）
- 稀疏陣列（sparse array）
- 分組（grouping）
- 非同步可迭代物件（async iterable）
- 相容填充（polyfill）

## 物件與複製

- 深拷貝（deep clone）
- 結構化複製（structured clone）
- 可轉移物件（transferable object）
- 循環參考（circular reference）
- 自有屬性（own property）
- 原型（prototype）

## 集合與迭代

- 集合運算（set operation）
- 類 Set 物件（set-like object）
- 迭代器輔助方法（iterator helpers）
- 惰性求值（lazy evaluation）
- 產生器（generator）

## 非同步

- 延遲物件（deferred）
- 微任務（microtask）
- 執行器函式（executor）

## 字串與正規

- 孤立代理對（lone surrogate）
- 格式正確的字串（well-formed string）
- 字元集合（character class）
- 字串屬性（property of strings）
- 轉義（escape）

## 語言特性

- 錯誤原因（error cause）
- 頂層 await（top-level await）
- 匯入屬性（import attributes）
- 模組（module）

## 還不建議上線

- 顯式資源管理（Explicit Resource Management）
- 釋放（dispose）
- 時區感知（time zone aware）
- 瀏覽器基準線（Baseline）
