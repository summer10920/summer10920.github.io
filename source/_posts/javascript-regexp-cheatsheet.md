---
title: 'JavaScript 正規表達式速查：flags、named group、lookbehind、v flag、RegExp.escape'
categories:
  - 前端
  - JavaScript
tag:
  - JavaScript
date: 2027-05-20 12:00:00
---

![](assets/images/banner/js.png)

回查 JavaScript 正規表達式（Regular Expression，簡稱 RegExp）的語法與狀態陷阱：每個方法回傳什麼、每個 flag 改變什麼、具名群組與斷言怎麼寫、哪些寫法要多新的 Node 與瀏覽器，以及 Email、URL、日期這類常見 pattern 為什麼不該用正規表達式做完整驗證。可直接執行的範例都在 Node 24 上跑過，支援度取自 2026 年 12 月的 MDN browser-compat-data 8.1.13。

<!-- more -->

字串與陣列的基礎見 {% post_link javascript-modern-basics 現代基礎觀念 %} 與 {% post_link javascript-data-handling 資料處理 %}，本篇不重講。`v` flag 與 `RegExp.escape` 在 {% post_link javascript-es2022-es2025-syntax-cheatsheet ES2022–ES2025 新語法速查 %} 有短版，這裡補上集合運算的細節、與 `u` 的差異，並放進整體脈絡；Node 24 的其他現代功能見 {% post_link nodejs-24-modern-cheatsheet Node.js 24 現代基礎速查 %}。

{% note info %}
**範例的跑法**
每個區塊存成標題上的檔名，用 Node 24 執行，例如 `node regexp-demo.mjs`。輸出的註解是 Node 24.21 實測值；耗時只寫量級，你的機器會不同，但成長的趨勢一樣。支援度數字的來源與日期見「瀏覽器支援」一章。
{% endnote %}

# 先看結論

最低版本以 Node 與主流瀏覽器（Chrome、Edge、Firefox、Safari）的首次支援為準，來源是 MDN browser-compat-data。

## 直接用

- 具名群組 `(?<name>…)`、`\k<name>`、替換字串的 `$<name>`：Node 10、Chrome 64、Firefox 78、Safari 11.1
- Unicode 屬性 `\p{…}`（需 `u` 或 `v`）：Node 10、Chrome 64、Firefox 78、Safari 11.1
- 後行斷言 lookbehind `(?<=…)`、`(?<!…)`：Node 8.10、Chrome 62、Firefox 78、Safari 16.4
- `s` flag（dotAll）：Node 8.10、Chrome 62、Firefox 78、Safari 11.1
- `matchAll`：Node 12、Chrome 73、Firefox 67、Safari 13
- `replaceAll`：Node 15、Chrome 85、Firefox 77、Safari 13.1
- `d` flag（match indices）：Node 16、Chrome 90、Firefox 88、Safari 15
- `v` flag（unicodeSets）：Node 20、Chrome 112、Firefox 116、Safari 17

## 要確認目標版本

- 重複的具名群組（不同分支可同名）：Node 23、Chrome 125、Firefox 129、Safari 17
- Modifiers 行內旗標 `(?i:…)`：Node 23、Chrome 125、Firefox 132、Safari 26
- `RegExp.escape`：Node 24、Chrome 136、Firefox 134、Safari 18.2

## 沒有

- 佔有量詞 `a++`、原子群組 `(?>…)`：ECMAScript 沒有這兩種語法，Node 24 實測丟 `SyntaxError`；替代寫法見「量詞」章
- 行內全域旗標 `(?i)`（不帶冒號與括號範圍）：沒有，只有 `(?i:…)` 這種限定範圍的寫法
- 線性時間保證：標準的引擎是回溯式，巢狀量詞會指數爆炸，見「效能與災難性回溯」章

# 建立與基本方法

這一章是日常最常查的部分：兩種建立方式的差別、帶 `g` 或 `y` 的正規表達式會留下狀態、各個方法對同一個字串回傳的東西不一樣。

## 字面量與 new RegExp

字面量 `/…/flags` 在載入時就會檢查語法，pattern 寫死時用它；`new RegExp(字串, flags)` 在執行時才編譯，pattern 要由變數組出來時才用。用字串寫 pattern 時，反斜線要寫兩次。

```js regexp-create.mjs
const lit = /\d+/g;
const dyn = new RegExp('\\d+', 'g');
console.log(lit.source, dyn.source, lit.flags, String(dyn));
// \d+ \d+ g /\d+/g

// 傳入既有的 RegExp 可以沿用或覆寫 flags
console.log(new RegExp(/a/gi).flags, new RegExp(/a/gi, 'm').flags);
// gi m

// 每次求值字面量都得到新物件
const make = () => /a/g;
console.log(make() === make());
// false

// 字串裡少寫一個反斜線，\d 會變成字面量 d
console.log(new RegExp('\d+').source, new RegExp('\\d+').source, String.raw`\d+`);
// d+ \d+ \d+
```

- 想把使用者輸入放進 pattern，先用 `RegExp.escape` 轉義，見後面的章節
- `String.raw` 可以少寫一半反斜線
- `match`、`search`、`split`、`replace` 傳字串時，部分方法會把字串當 pattern 轉成 RegExp：`'a.b'.match('.')` 的 `.` 是萬用字元，`'a+b'.match('+')` 丟 `SyntaxError: Invalid regular expression: /+/: Nothing to repeat`；`replace`、`split` 傳字串則是字面量比對（`'a.b'.replace('.', '-')` 得到 `a-b`）

## lastIndex 與 g、y 的狀態陷阱

帶 `g`（global）或 `y`（sticky）的 RegExp 物件會記住 `lastIndex`，`test` 與 `exec` 每次都從這個位置開始找，成功後把它推進，失敗後歸零。同一個物件重複檢查不同字串，就會得到交錯的結果。

```js regexp-lastindex.mjs
const re = /a/g;
console.log(re.test('aaa'), re.lastIndex); // true 1
console.log(re.test('aaa'), re.lastIndex); // true 2
console.log(re.test('aaa'), re.lastIndex); // true 3
console.log(re.test('aaa'), re.lastIndex); // false 0

// 錯：模組層級放一個 /g 正規，拿來驗證多個值
const isDigit = /\d/g;
console.log(['1', '2', '3'].map(s => isDigit.test(s)));
// [ true, false, true ]

// 對 1：只是檢查，不需要 g
const isDigit2 = /\d/;
console.log(['1', '2', '3'].map(s => isDigit2.test(s)));
// [ true, true, true ]

// 對 2：真的需要 g 時，每次先歸零
console.log(['1', '2', '3'].map(s => { isDigit.lastIndex = 0; return isDigit.test(s); }));
// [ true, true, true ]

// y 只在 lastIndex 這個位置比對，不往後找
const y = /foo/y;
y.lastIndex = 3;
console.log(y.test('barfoo'), y.lastIndex); // true 6
y.lastIndex = 2;
console.log(y.test('barfoo'), y.lastIndex); // false 0
console.log(/foo/g.test('xfoo'), /foo/y.test('xfoo')); // true false
```

- 只做「有沒有」的判斷，一律不要加 `g`
- `String` 的 `match`、`replace`、`replaceAll`、`split`、`search` 與 `g` 搭配時不會留下狀態：實測 `'a1b2c3'.match(/\d/g)` 後 `lastIndex` 是 0
- `matchAll` 會複製傳入的 RegExp 再跑，原物件的 `lastIndex` 不變，但複製品從原物件目前的 `lastIndex` 起算：`lastIndex = 4` 的 `/\d/g` 對 `'a1b2c3'` 只找到 index 5
- `y` 最常見的用途是寫小型 tokenizer，下一個章節有範例

用 `y` 一個符號一個符號往下切字串，遇到不能比對的位置就停：

```js regexp-sticky-tokenizer.mjs
const tokenRe = /\s*(?:(?<num>\d+)|(?<op>[+\-*/])|(?<paren>[()]))/y;
const src = '12 + (3*4)';
const tokens = [];
let m;
while (tokenRe.lastIndex < src.length && (m = tokenRe.exec(src))) {
  const [type, value] = Object.entries(m.groups).find(([, v]) => v !== undefined);
  tokens.push(`${type}:${value}`);
}
console.log(tokens.join(' '));
// num:12 op:+ paren:( num:3 op:* num:4 paren:)

// 遇到 ? 這個不認得的字元，exec 回傳 null，lastIndex 歸零
const bad = '12 + ?';
tokenRe.lastIndex = 0;
let n = 0;
while (tokenRe.exec(bad)) n++;
console.log(n, tokenRe.lastIndex); // 2 0
```

## 方法一覽與回傳值

同一個字串 `a1b22c333` 與 `/\d+/` 家族的結果：

```js regexp-methods.mjs
const s = 'a1b22c333';
const re = /\d+/g;
const reN = /\d+/;

console.log(re.test(s));
// true

console.log(reN.exec(s));
// [ '1', index: 1, input: 'a1b22c333', groups: undefined ]

console.log(s.match(re), s.match(reN));
// [ '1', '22', '333' ]
// [ '1', index: 1, input: 'a1b22c333', groups: undefined ]

console.log(s.match(/x/), s.match(/x/g));
// null null

console.log([...s.matchAll(re)].map(m => [m[0], m.index]));
// [ [ '1', 1 ], [ '22', 3 ], [ '333', 6 ] ]

console.log(s.replace(re, '#'), s.replace(reN, '#'), s.replaceAll(re, '#'));
// a#b#c# a#b22c333 a#b#c#

console.log(s.split(/\d+/), 'a1b2'.split(/(\d)/));
// [ 'a', 'b', 'c', '' ] [ 'a', '1', 'b', '2', '' ]

console.log(s.search(re), s.search(/x/));
// 1 -1

// matchAll、replaceAll 傳沒有 g 的正規會丟 TypeError
try { s.matchAll(reN); } catch (e) { console.log(e.constructor.name + ': ' + e.message); }
// TypeError: String.prototype.matchAll called with a non-global RegExp argument
try { s.replaceAll(reN, '#'); } catch (e) { console.log(e.constructor.name + ': ' + e.message); }
// TypeError: String.prototype.replaceAll called with a non-global RegExp argument
```

各方法一行摘要：

- `re.test(str)`：回傳 `true` 或 `false`；受 `lastIndex` 影響
- `re.exec(str)`：回傳第一個符合（或從 `lastIndex` 起算）的陣列，附 `index`、`input`、`groups`；沒有符合回傳 `null`
- `str.match(re)`：沒有 `g` 時等於 `exec`；有 `g` 時回傳所有符合文字的陣列，沒有 `index` 與群組；沒有符合一律 `null`
- `str.matchAll(re)`：必須有 `g`，回傳迭代器，每一項都是完整的 `exec` 結果
- `str.replace(re, 替換)`：沒有 `g` 只換第一個；替換可以是字串或函式
- `str.replaceAll(re, 替換)`：必須有 `g`，否則丟 `TypeError`
- `str.split(re)`：把 pattern 當分隔；pattern 裡有捕獲群組時，群組內容也會穿插在結果裡
- `str.search(re)`：回傳第一個符合的位置，找不到是 `-1`；忽略 `g` 與 `lastIndex`

迴圈用 `exec` 的寫法與空匹配的行為：

```js regexp-exec-loop.mjs
const s = 'a1b22c333';
const re = /\d+/g;
let m;
while ((m = re.exec(s)) !== null) console.log(m[0], m.index, re.lastIndex);
// 1 1 2
// 22 3 5
// 333 6 9

// 可以比對到空字串的 pattern，每個位置都會符合一次，包含結尾
console.log('abc'.match(/x*/g));
// [ '', '', '', '' ]
console.log('abc'.replace(/x*/g, '-'));
// -a-b-c-

// 替換回呼的參數：整段、各群組、offset、原字串；有具名群組時最後多一個 groups 物件
console.log('a-b'.replace(/(\w)-(\w)/, (all, p1, p2, offset, str) => [all, p1, p2, offset, str].join('|')));
// a-b|a|b|0|a-b

// 替換字串的特殊樣式：$& 整段、$` 前面、$' 後面、$$ 字面量 $
console.log('abc'.replace(/b/, "[$&][$`][$'][$$]"));
// a[b][a][c][$]c
```

要逐筆處理所有符合時，優先用 `matchAll`，不要手寫 `exec` 迴圈：沒有 `lastIndex` 要管，也沒有忘記加 `g` 造成的無窮迴圈。

# 旗標

旗標寫在字面量結尾（`/…/gi`）或 `new RegExp` 的第二個參數，順序不影響結果；`flags` 屬性會依固定順序回傳。

## 一覽

- `d`（hasIndices）：`exec` 結果多一個 `indices`，記錄每個群組的起訖位置（Node 16、Chrome 90、Firefox 88、Safari 15）
- `g`（global）：找全部符合，並讓 `lastIndex` 生效
- `i`（ignoreCase）：不分大小寫
- `m`（multiline）：`^` 與 `$` 比對每一行的開頭與結尾，不只是整個字串
- `s`（dotAll）：`.` 也能比對換行（Node 8.10、Chrome 62、Firefox 78、Safari 11.1）
- `u`（unicode）：以碼位（code point）而不是 UTF-16 碼元為單位，啟用 `\p{…}`、`\u{…}`，語法更嚴格（Node 6、Chrome 50、Firefox 46、Safari 10）
- `v`（unicodeSets）：`u` 的升級版，加入集合運算與字串屬性（Node 20、Chrome 112、Firefox 116、Safari 17）
- `y`（sticky）：只在 `lastIndex` 這一個位置比對（Node 6、Chrome 49、Firefox 3、Safari 10）

```js regexp-flags.mjs
// d：取得位置
const m = /(?<year>\d{4})-(?<mon>\d{2})/d.exec('on 2027-05-20');
console.log(m.indices[0], m.indices.groups.year, m.indices.groups.mon);
// [ 3, 10 ] [ 3, 7 ] [ 8, 10 ]

// i：u 與否，大小寫摺疊（case folding）的範圍不同
console.log(/abc/i.test('ABC'), /K/i.test('k'), /K/iu.test('k'));
// true false true

// m：^ $ 對每一行有效
console.log('a\nb'.match(/^\w$/g), 'a\nb'.match(/^\w$/gm));
// null [ 'a', 'b' ]

// s：. 比對換行
console.log(/a.b/.test('a\nb'), /a.b/s.test('a\nb'));
// false true

// u：. 以碼位計算，emoji 不會被切成兩半
console.log('😀'.match(/./)[0].length, '😀'.match(/./u)[0].length);
// 1 2
console.log(/^.$/.test('😀'), /^.$/u.test('😀'));
// false true

// flags 屬性依固定順序輸出
const r = /x/ysmdgiu;
console.log(r.flags);
// dgimsuy
console.log(r.global, r.ignoreCase, r.multiline, r.dotAll, r.unicode, r.unicodeSets, r.sticky, r.hasIndices);
// true true true true true false true true
```

- `.` 預設不比對 `\n`、`\r`、` `、` `；實測 `/^.$/.test(' ')` 與 `/^.$/.test('\r')` 都是 `false`，加了 `s` 才是 `true`
- 重複的 flag、未知的 flag 與 `u` 加 `v` 同時出現，`new RegExp` 都會丟 `SyntaxError: Invalid flags supplied to RegExp constructor 'gg'`（訊息裡是你傳的字串）

## u 與 v 的差異

`v` 是 `u` 的嚴格超集，不能同時使用。先決定要不要 Unicode 模式：只要 pattern 裡有 `\p{…}`、`\u{…}`，或要正確處理 emoji 與增補字元（碼位大於 `U+FFFF`），就加 `u`；需要集合運算或字串屬性時改用 `v`。

- `u` 下無效的跳脫與孤立的括號是語法錯誤：`new RegExp('\\-', 'u')` 丟 `Invalid escape`，`new RegExp('{', 'u')` 丟 `Lone quantifier brackets`；不加 `u` 時兩者都合法（舊版相容行為）
- `v` 在字元集合 `[…]` 裡更嚴格：`(`、`)`、`[`、`]`、`{`、`}`、`/`、`-`、`\`、`|` 以及重複的符號組合都要跳脫。實測 `[(]`、`[-]`、`[a|b]`、`[a&&&b]` 在 `v` 都丟 `Invalid character in character class`，同樣的 `[(]`、`[a|b]` 在 `u` 下合法
- 字串屬性（`\p{RGI_Emoji}` 等）與 `\q{…}` 只有 `v` 有；實測 `new RegExp('\\p{RGI_Emoji}', 'u')` 丟 `Invalid property name`
- 加 `i` 之後，否定寫法的語意不同：`u` 的 `\P{Lowercase_Letter}` 會先摺疊大小寫再取補集，結果反而比對到小寫字母 `a`；`v` 先取補集再摺疊，行為符合直覺

```js regexp-u-vs-v.mjs
// i 下的補集：u 與 v 不同
console.log(/\P{Lowercase_Letter}/iu.test('a'), /\P{Lowercase_Letter}/iv.test('a'));
// true false
console.log(/[^\P{Lowercase_Letter}]/iu.test('A'), /[^\P{Lowercase_Letter}]/iv.test('A'));
// false true

// 同時指定 u 與 v
try { new RegExp('a', 'uv'); } catch (e) { console.log(e.constructor.name + ': ' + e.message); }
// SyntaxError: Invalid flags supplied to RegExp constructor 'uv'

// v 的集合裡，這些字元要跳脫
for (const p of ['[(]', '[\\(]', '[-]', '[\\-]', '[a|b]']) {
  try { new RegExp(p, 'v'); console.log(p, 'ok'); } catch (e) { console.log(p, e.message); }
}
// [(] Invalid regular expression: /[(]/v: Invalid character in character class
// [\(] ok
// [-] Invalid regular expression: /[-]/v: Invalid character in character class
// [\-] ok
// [a|b] Invalid regular expression: /[a|b]/v: Invalid character in character class
```

## v flag 的集合運算與字串屬性

`v` 的字元集合支援三種運算：差集 `--`、交集 `&&`、巢狀集合；另外 `\q{…}` 可以放多字元字串，`\p{RGI_Emoji}` 這類字串屬性可以比對由多個碼位組成的 emoji。

```js regexp-v-flag.mjs
// 差集 --：字母但不含小寫 a-z
console.log(/[\p{L}--[a-z]]/v.test('a'), /[\p{L}--[a-z]]/v.test('A'));
// false true

// 交集 &&：字母且是 ASCII
console.log(/[\p{L}&&\p{ASCII}]/v.test('é'), /[\p{L}&&\p{ASCII}]/v.test('e'));
// false true

// 巢狀集合：子音（a-z 去掉母音）
console.log(/[[a-z]--[aeiou]]/v.test('e'), /[[a-z]--[aeiou]]/v.test('b'));
// false true

// 十進位數字，但只要 ASCII 的 0-9（\d 本來就是這樣，這裡用來示範交集）
console.log(/^\p{Nd}+$/v.test('٣٤'), /^[\p{Nd}&&\p{ASCII}]+$/v.test('٣٤'), /^[\p{Nd}&&\p{ASCII}]+$/v.test('34'));
// true false true

// 字串屬性：家庭、旗幟、按鍵序列都是多碼位
console.log(/^\p{RGI_Emoji}$/v.test('👨‍👩‍👧‍👦'), /^\p{RGI_Emoji}$/v.test('🇹🇼'), /^\p{Emoji_Keycap_Sequence}$/v.test('1️⃣'));
// true true true
console.log('👨‍👩‍👧‍👦🇹🇼'.match(/\p{RGI_Emoji}/gv));
// [ '👨‍👩‍👧‍👦', '🇹🇼' ]

// 取補集（\P）不能用在字串屬性
try { new RegExp('\\P{RGI_Emoji}', 'v'); } catch (e) { console.log(e.constructor.name + ': ' + e.message); }
// SyntaxError: Invalid regular expression: /\P{RGI_Emoji}/v: Invalid property name

// \q{}：集合裡放多字元字串
console.log(/^[\q{abc|d}]$/v.test('abc'), /^[\q{abc|d}]$/v.test('d'), /^[\q{abc|d}]$/v.test('a'));
// true true false
```

- 集合運算的兩邊必須是「集合」；`[a-z&&]` 這種缺一邊的寫法丟 `Invalid set operation in character class`
- 屬性存取是 `regex.unicodeSets`
- 單一碼位的 `\p{Emoji}` 連阿拉伯數字都會符合（上面實測 `1|2|3`，它們是 emoji 按鍵序列的組成字元）；要找圖形化的 emoji，用 `\p{Extended_Pictographic}` 或 `v` 下的 `\p{RGI_Emoji}`

# 字元類別與 Unicode 屬性

`\w`、`\d`、`\s`、`\b` 這幾個縮寫的定義比名字看起來窄，處理非英文文字時很快就會踩到；要處理多語言，改用 `\p{…}`。

## \w、\d、\s、\b 的邊界

- `\w` 只等於 `[A-Za-z0-9_]`；`\d` 只等於 `[0-9]`；加 `u` 或 `v` 也不會擴大它們的範圍
- `\s` 包含全形空白 `U+3000`、`U+00A0`、`U+FEFF`，但不含零寬空白 `U+200B`
- `\b` 以 `\w` 為準：中文字不算「字」，所以 `\b` 不會落在中文詞的邊界

```js regexp-classes.mjs
console.log(/^\w+$/.test('café'), /^\p{L}+$/u.test('café'), /^[\p{L}\p{N}_]+$/u.test('café_1'));
// false true true

console.log('世界'.match(/\w+/), 'x世界'.match(/\b\w+\b/)[0]);
// null x

console.log('naïve'.match(/\b\w+\b/g));
// [ 'na', 've' ]

console.log(/\d/.test('٣'), /\d/u.test('٣'), /\p{Nd}/u.test('٣'));
// false false true

console.log(/\s/.test('　'), /\s/.test(' '), /\s/.test('﻿'), /\s/.test('​'));
// true true true false
```

## \p{…} 與 \P{…}

`\p{屬性}` 比對具有該屬性的字元，`\P{屬性}` 是補集；必須搭配 `u` 或 `v`，否則 `\p` 只是字面量 `p`。屬性名稱要寫完整名稱或官方縮寫，名稱寫錯會丟 `SyntaxError: Invalid property name`。

- General_Category：`\p{L}`（字母）、`\p{Lu}`（大寫）、`\p{Nd}`（十進位數字）、`\p{N}`（所有數字）、`\p{P}`（標點）、`\p{Z}`（分隔符）；完整寫法是 `\p{General_Category=Lu}` 或 `\p{gc=Lu}`，也可以寫 `\p{Uppercase_Letter}`
- Script：`\p{Script=Han}`、`\p{sc=Cyrillic}`；腳本的別名也可以：`\p{Script=Hani}` 等同 `Han`
- Script_Extensions：`\p{Script_Extensions=Han}`、`\p{scx=Han}`；含「主要屬於其他腳本、但也用在這個腳本」的字元
- 二元屬性：`\p{Emoji}`、`\p{Emoji_Presentation}`、`\p{Extended_Pictographic}`、`\p{Lowercase}`、`\p{ASCII}` 等
- 只寫腳本名會丟錯：`\p{Han}` 是 `Invalid property name`，要寫 `\p{Script=Han}`

```js regexp-unicode-property.mjs
const s = 'Hello 世界 こんにちは 안녕 Привет ٣٤ 123 💖';
const grab = (re) => s.match(re)?.join('|');

console.log(grab(/\p{L}+/gu));
// Hello|世界|こんにちは|안녕|Привет
console.log(grab(/\p{Lu}/gu));
// H|П
console.log(grab(/\p{Nd}+/gu));
// ٣٤|123
console.log(grab(/\p{Script=Han}+/gu));
// 世界
console.log(grab(/\p{Script=Hiragana}+/gu));
// こんにちは
console.log(grab(/\p{Script=Hangul}+/gu));
// 안녕
console.log(grab(/\p{sc=Cyrillic}+/gu));
// Привет
console.log(grab(/\p{Emoji_Presentation}/gu));
// 💖
console.log(grab(/\p{Emoji}/gu));
// 1|2|3|💖

console.log('a,b。c！d'.match(/\p{P}/gu));
// [ ',', '。', '！' ]
console.log('ab12'.match(/\P{L}/gu));
// [ '1', '2' ]
```

## 中文：\p{Script=Han} 與範圍寫法的取捨

比對中文字，有三種寫法，覆蓋的範圍不同。

- `[一-鿿]`：只含基本區的常用漢字；增補平面的字（例如「𠮷」`U+20BB7`）不在範圍內
- `\p{Script=Han}`：所有漢字，含擴充區的「㐀」、增補字「𠮷」，以及「〇」「々」這類屬於 Han 的符號
- `\p{Script_Extensions=Han}`：再加上被借用在 CJK 文字裡的標點，例如「。」「、」「「」「・」「〜」

全形標點的 Script 屬性大多是 Common，不屬於 Han：`，`（`U+FF0C`）與 `！`（`U+FF01`）兩者在 `Script=Han` 與 `Script_Extensions=Han` 都不符合，但「。」「、」「「」在 `Script_Extensions=Han` 符合。要判斷「純中文」或「含中文」時要先決定標點算不算。

```js regexp-han.mjs
const t = '你好，世界！「台灣」〇、々、㐀、𠮷、一';
console.log(t.match(/\p{Script=Han}/gu).join(''));
// 你好世界台灣〇々㐀𠮷一
console.log(t.match(/[一-鿿]/g).join(''));
// 你好世界台灣一

console.log(/[一-鿿]/u.test('𠮷'), /\p{Script=Han}/u.test('𠮷'));
// false true

for (const c of ['，', '。', '！', '「', '〇', 'ー']) {
  console.log(c, 'sc=Han', /\p{sc=Han}/u.test(c), 'scx=Han', /\p{scx=Han}/u.test(c));
}
// ， sc=Han false scx=Han false
// 。 sc=Han false scx=Han true
// ！ sc=Han false scx=Han false
// 「 sc=Han false scx=Han true
// 〇 sc=Han true scx=Han true
// ー sc=Han false scx=Han false

const hasHan = (s) => /\p{Script=Han}/u.test(s);
const onlyHan = (s) => /^\p{Script=Han}+$/u.test(s);
console.log(hasHan('abc'), hasHan('a中'), onlyHan('台灣'), onlyHan('台灣，'));
// false true true false

// 中文文字加標點：Han 加上 P（標點）
console.log('你好，世界！'.match(/[\p{Script=Han}\p{P}]+/gu));
// [ '你好，世界！' ]
```

- 日文長音符號 `ー`（`U+30FC`）不在 Han，也不在 Hiragana 的 `Script` 裡；它的 `Script_Extensions` 同時含 Hiragana 與 Katakana
- 注音符號用 `\p{Script=Bopomofo}`，`ㄅ` 符合
- 字數不要用 `.length`：`'𠮷野家'.length` 是 4，`[...'𠮷野家'].length` 是 3；包含 ZWJ 的 emoji 要用 `Intl.Segmenter` 的 grapheme 切分，`'👨‍👩‍👧‍👦a'` 的 `.length` 是 12，展開成陣列是 8，`Intl.Segmenter` 算 2

# 群組與反向參照

群組決定三件事：哪段文字被收進結果、這段文字之後能不能被引用、量詞作用在誰身上。

## 捕獲群組與非捕獲群組

`(…)` 會把符合的內容存進結果的 `[1]`、`[2]`…；`(?:…)` 只用來分組，不存結果。只想套量詞或分支時用 `(?:…)`，結果的編號才不會亂。

```js regexp-groups.mjs
const date = '2027-05-20';
console.log(date.match(/(\d{4})-(\d{2})-(\d{2})/).slice(1));
// [ '2027', '05', '20' ]
console.log(date.match(/(?:\d{4})-(\d{2})-(\d{2})/).slice(1));
// [ '05', '20' ]

// split 會把捕獲組穿插進結果
console.log('a1b2c'.split(/\d/), 'a1b2c'.split(/(\d)/), 'a1b2c'.split(/(?:\d)/));
// [ 'a', 'b', 'c' ] [ 'a', '1', 'b', '2', 'c' ] [ 'a', 'b', 'c' ]

// 沒有參與比對的群組是 undefined，不是空字串
console.log('b'.match(/(a)?b/));
// [ 'b', undefined, index: 0, input: 'b', groups: undefined ]
```

## 具名群組

`(?<name>…)` 給群組名字，結果存在 `match.groups.name`；`groups` 是沒有原型的物件，名稱要符合識別字規則。

```js regexp-named-group.mjs
const m = '2027-05-20'.match(/(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/);
console.log(m.groups);
// [Object: null prototype] { year: '2027', month: '05', day: '20' }
const { year, month } = m.groups;
console.log(year, month);
// 2027 05

// 沒參與比對的具名群組，鍵還在、值是 undefined
console.log('b'.match(/(?<x>a)?b/).groups);
// [Object: null prototype] { x: undefined }

// matchAll 搭配具名群組：轉成物件
console.log(Object.fromEntries([...'k1=v1;k2=v2'.matchAll(/(?<k>\w+)=(?<v>\w+)/g)].map(x => [x.groups.k, x.groups.v])));
// { k1: 'v1', k2: 'v2' }

// 同一個 pattern 裡，名稱不能重複（同一個分支內）
try { new RegExp('(?<a>x)(?<a>y)'); } catch (e) { console.log(e.constructor.name + ': ' + e.message); }
// SyntaxError: Invalid regular expression: /(?<a>x)(?<a>y)/: Duplicate capture group name
```

## 重複的具名群組

不同分支（`|` 的兩側）可以使用同一個群組名稱，讓「兩種格式、取同一個值」只用一個名字（Node 23、Chrome 125、Firefox 129、Safari 17）。同一個分支內重複仍然是 `SyntaxError`。

```js regexp-duplicate-named.mjs
// 兩種日期格式都叫 year
const re = /(?<year>\d{4})-\d{2}|\d{2}\/(?<year>\d{4})/;
console.log('2027-05'.match(re).groups.year, '05/2027'.match(re).groups.year);
// 2027 2027

// 比對到哪個分支，值就來自哪個分支
console.log('05/2027'.match(re).groups);
// [Object: null prototype] { year: '2027' }

// \k<name> 可以引用重複的名稱：成對的引號
console.log(/(?:(?<q>")|(?<q>'))\w+\k<q>/.test(`'abc'`));
// true

// 同一個分支內重複：仍然錯誤
try { new RegExp('(?<a>x)|(?<a>y)(?<a>z)'); } catch (e) { console.log(e.constructor.name + ': ' + e.message); }
// SyntaxError: Invalid regular expression: /(?<a>x)|(?<a>y)(?<a>z)/: Duplicate capture group name
```

支援度不到 Node 23 或 Safari 17 時，改成兩個不同名字，再用 `??` 合併：`m.groups.y1 ?? m.groups.y2`。

## 反向參照與替換字串

`\1`、`\2` 引用前面第 n 個捕獲群組的內容；有具名群組時用 `\k<name>`。替換字串裡用 `$1`、`$2` 或 `$<name>`。

```js regexp-backreference.mjs
console.log('hello'.match(/(\w)\1/)[0]);
// ll
console.log(/(?<ch>\w)\k<ch>/.test('hello'));
// true

// 成對的引號：引號種類要一致
console.log(`"a" 'b' "c'`.match(/(["']).*?\1/g));
// [ '"a"', "'b'" ]

// 替換：換位置
console.log('2027-05-20'.replace(/(?<y>\d+)-(?<m>\d+)-(?<d>\d+)/, '$<d>/$<m>/$<y>'));
// 20/05/2027
console.log('2027-05-20'.replace(/(\d+)-(\d+)-(\d+)/, '$3/$2/$1'));
// 20/05/2027

// 替換函式：最後一個參數是 groups 物件
console.log('2027-05-20'.replace(/(?<y>\d+)-(?<m>\d+)-(?<d>\d+)/, (...args) => {
  const g = args.at(-1);
  return `${g.d}/${g.m}/${g.y}`;
}));
// 20/05/2027

// 沒有具名群組時，$<x> 原樣保留；有具名群組但名稱不存在時，換成空字串
console.log('a'.replace(/a/, '$<x>'), '|', 'a'.replace(/(?<x>a)/, '$<y>|$<x>'));
// $<x> | |a

// 引用還沒出現的群組：比對到空字串
console.log(/\1(a)/.exec('a'));
// [ 'a', 'a', index: 0, input: 'a', groups: undefined ]
```

- 在不加 `u` 的 pattern 裡，若整個 pattern 沒有任何具名群組，`\k<a>` 是字面量 `k<a>`（舊版相容行為）；加了 `u`，或 pattern 裡有任何具名群組時，引用不存在的名稱會丟 `SyntaxError: Invalid named capture referenced`

# 斷言

斷言（assertion）只檢查位置，不消耗字元：`^`、`$`、`\b`、`\B` 之外，還有四種環視（lookaround）。

- `(?=…)` 先行斷言（lookahead）：後面接著…
- `(?!…)` 負向先行斷言：後面不接著…
- `(?<=…)` 後行斷言（lookbehind）：前面是…（Node 8.10、Chrome 62、Firefox 78、Safari 16.4）
- `(?<!…)` 負向後行斷言：前面不是…

```js regexp-lookaround.mjs
const price = 'USD 1200, EUR 350, 99';

// 先行：USD 後面要接數字
console.log('USD1 EUR2 USD3'.match(/USD(?=\d)/g));
// [ 'USD', 'USD' ]
console.log('foobar foobaz'.match(/foo(?=bar)/g), 'foobar foobaz'.match(/foo(?!bar)/g));
// [ 'foo' ] [ 'foo' ]

// 後行：只取「USD 」後面的數字
console.log(price.match(/(?<=USD )\d+/g));
// [ '1200' ]
// 負向後行：沒有幣別的純數字
console.log(price.match(/(?<!USD |EUR )\b\d+/g));
// [ '99' ]

console.log('$10 €20 ¥30'.match(/(?<=\$)\d+/g), '$10 €20 ¥30'.match(/(?<![$€])\b\d+/g));
// [ '10' ] [ '30' ]

// 後行的內容可以是變長的
console.log('ab abc'.match(/(?<=a|ab)c/g));
// [ 'c' ]
console.log('xxabc'.match(/(?<=\w+)c/).index);
// 4

// 千分位
console.log('1234567.891'.replace(/\B(?=(\d{3})+(?!\d))/g, ','));
// 1,234,567.891
console.log('1234567'.replace(/\B(?=(\d{3})+$)/g, ','));
// 1,234,567

// 密碼規則：多個先行斷言各自檢查，最後才真正比對長度
const pwd = /^(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}$/;
console.log(pwd.test('Abcdefg1'), pwd.test('abcdefg1'), pwd.test('Ab1'));
// true false false
```

- 千分位在實務上用 `Intl.NumberFormat` 或 `toLocaleString`：`(1234567.891).toLocaleString('en-US')` 是 `1,234,567.891`，會處理小數與各地區的分隔符號
- 後行斷言是從右往左比對：`/(?<=(\d+)(\d+))$/.exec('1053')` 的捕獲是 `['1', '053']`，不是直覺的 `['105', '3']`；斷言內放捕獲群組又依賴順序時要小心
- 斷言內的捕獲群組在負向斷言失敗時是 `undefined`：`'ab'.match(/(?!(b))a/)` 是 `[ 'a', undefined ]`
- 後行斷言不能加量詞（`(?<=a)*` 丟 `Invalid quantifier`）；先行斷言加量詞只在沒有 `u` 時合法，加 `u` 丟 `Invalid quantifier`
- 寫給不支援後行斷言的環境（Safari 16.3 以下）：改用捕獲群組，取 `match[1]`

# 量詞

量詞決定前面的元素重複幾次，預設貪婪（盡量多比對），後面加 `?` 變成惰性（盡量少）。

- `*`、`+`、`?`、`{n}`、`{n,}`、`{n,m}`：貪婪
- `*?`、`+?`、`??`、`{n,m}?`：惰性
- 佔有量詞（`a++`、`a*+`、`a?+`、`a{1,2}+`）與原子群組 `(?>…)`：ECMAScript 沒有；Node 24 實測丟 `Nothing to repeat` 或 `Invalid group`

```js regexp-quantifier.mjs
const html = '<b>one</b><b>two</b>';
console.log(html.match(/<b>.*<\/b>/)[0]);
// <b>one</b><b>two</b>
console.log(html.match(/<b>.*?<\/b>/g));
// [ '<b>one</b>', '<b>two</b>' ]
// 更明確的寫法：排除結束字元，不依賴惰性
console.log(html.match(/<b>[^<]*<\/b>/g));
// [ '<b>one</b>', '<b>two</b>' ]

console.log('aaa'.match(/a{2}/)[0], 'aaa'.match(/a{2,}/)[0], 'aaa'.match(/a{1,2}?/)[0], 'aaa'.match(/a+?/)[0]);
// aa aaa a a

// 佔有量詞與原子群組：沒有
for (const p of ['a++', '(?>a+)b']) {
  try { new RegExp(p); } catch (e) { console.log(p, '->', e.message); }
}
// a++ -> Invalid regular expression: /a++/: Nothing to repeat
// (?>a+)b -> Invalid regular expression: /(?>a+)b/: Invalid group

// 用「先行斷言＋反向參照」模擬原子群組：a+ 一旦比對就不再讓出
console.log(/^(?=(a+))\1b/.test('aaab'), /^(?=(a+))\1b/.test('aaa'));
// true false

// {,n} 不是量詞：不加 u 時是字面量，加 u 丟錯
console.log(/a{,2}/.test('a{,2}'));
// true
try { new RegExp('a{,2}', 'u'); } catch (e) { console.log(e.message); }
// Invalid regular expression: /a{,2}/u: Incomplete quantifier
```

- 解析 HTML 不要用正規表達式，改用 DOM 或 HTML parser；上面只是示範貪婪與惰性的差別
- 「模擬原子群組」寫法在「效能與災難性回溯」章會用來止血

# Modifiers

Modifiers 讓你只在一段子 pattern 裡開關 `i`、`m`、`s` 三個旗標，語法是 `(?旗標:…)` 與 `(?旗標-旗標:…)`。Node 23、Chrome 與 Edge 125、Firefox 132、Safari 26。

```js regexp-modifiers.mjs
// 只有 hello 不分大小寫，World 仍然分
console.log(/(?i:hello) World/.test('HELLO World'), /(?i:hello) World/.test('HELLO world'));
// true false

// 整體不分大小寫，但 hello 這一段要分
console.log(/(?-i:hello) World/i.test('hello world'), /(?-i:hello) World/i.test('HELLO world'));
// true false

// s 與 m 也可以
console.log(/(?s:.)b/.test('\nb'), /(?m:^b)/.test('a\nb'));
// true true

// 同時開 s、關 i
console.log(new RegExp('(?s-i:a)').source);
// (?s-i:a)

// 不合法的寫法：只有 i、m、s 能用，重複、空的關閉都不行
for (const p of ['(?i)abc', '(?g:a)', '(?u:a)', '(?ii:a)', '(?i-i:a)', '(?-:a)']) {
  try { new RegExp(p); console.log(p, 'ok'); } catch (e) { console.log(p, '->', e.message); }
}
// (?i)abc -> Invalid regular expression: /(?i)abc/: Invalid group
// (?g:a) -> Invalid regular expression: /(?g:a)/: Invalid group
// (?u:a) -> Invalid regular expression: /(?u:a)/: Invalid group
// (?ii:a) -> Invalid regular expression: /(?ii:a)/: Repeated flag in flag group
// (?i-i:a) -> Invalid regular expression: /(?i-i:a)/: Repeated flag in flag group
// (?-:a) -> Invalid regular expression: /(?-:a)/: Invalid flag group

// 偵測環境是否支援
const supportsModifiers = (() => { try { new RegExp('(?i:a)'); return true; } catch { return false; } })();
console.log(supportsModifiers);
// true
```

- 不支援的環境裡，字面量 `/(?i:a)/` 是整份腳本的語法錯誤，載入就失敗，不能用 `try` 包住；需要相容時改用 `new RegExp` 搭配偵測，或把 pattern 拆開
- `g`、`u`、`v`、`y`、`d` 不能放進群組旗標

# RegExp.escape

把任意字串轉成可以放進正規表達式、而且只比對這段字面文字的 pattern（Node 24、Chrome 與 Edge 136、Firefox 134、Safari 18.2）。取代自己維護的轉義函式。

```js regexp-escape.mjs
const userInput = 'price (USD) [new]?';
console.log(RegExp.escape(userInput));
// \x70rice\x20\(USD\)\x20\[new\]\?

console.log(new RegExp(RegExp.escape('1+1'), 'g')[Symbol.replace]('1+1=2 1+1', 'X'));
// X=2 X

// 輸出的細節
console.log(RegExp.escape('a.b*c'), RegExp.escape('1+1=2'), RegExp.escape('_ok'));
// \x61\.b\*c \x31\+1\x3d2 _ok
console.log(RegExp.escape('-'), RegExp.escape(','), RegExp.escape('/'), RegExp.escape('\n'));
// \x2d \x2c \/ \n
console.log(RegExp.escape('中文'), RegExp.escape('😀'));
// 中文 😀

// 只收字串
try { RegExp.escape(123); } catch (e) { console.log(e.constructor.name + ': ' + e.message); }
// TypeError: input argument must be a string

// 舊寫法不處理 - ，放進字元集合會變成範圍；RegExp.escape 會處理
const oldEscape = (s) => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
const old = new RegExp(`^[${oldEscape('a-z')}]+$`, 'u');
const now = new RegExp(`^[${RegExp.escape('a-z')}]+$`, 'u');
console.log(old.test('-'), old.test('m'), now.test('-'), now.test('m'));
// false true true false
```

- 開頭的字母或數字、空白與部分標點（`,`、`-`、`=` 等）被轉成 `\x..` 十六進位跳脫，是刻意的：轉義結果可能被接在前面的 `\0`、`\c` 後面或放在字元集合裡，這樣不會被誤判成別的意思；比對行為與原字串一致
- 不要拿輸出當顯示文字
- 只有要把字串放進 RegExp 時才需要它；單純字串換字串，用 `replaceAll('字串', …)` 就不用轉義，而且不要兩邊都做：`'1+1'.replaceAll(RegExp.escape('1+1'), 'X')` 傳的是字串，被轉義過的 `\x31\+1` 不會被當成 pattern，實測什麼都沒換掉（輸出仍是 `1+1`）
- 不支援的環境（Node 22 以下、Safari 18.1 以下）：自己寫轉義函式時，字元集合內要多處理 `-`

# 效能與災難性回溯

V8 的 RegExp 引擎是回溯式（backtracking）：量詞比對失敗時退回上一個選擇再試。當 pattern 裡有「巢狀量詞」或「重疊的分支」，且整體最後比對失敗時，可能的切分方式會隨輸入長度指數成長，這就是災難性回溯（catastrophic backtracking），在伺服器上就是 ReDoS（Regular expression Denial of Service）。

```js regexp-backtracking.mjs
const time = (label, fn) => {
  const t = performance.now();
  const r = fn();
  const ms = performance.now() - t;
  console.log(label.padEnd(30), String(r).padEnd(6), ms < 1 ? '<1 ms' : `${ms.toFixed(0)} ms`);
};

// 壞：(a+)+ 把一串 a 切成多少段都合法，最後遇到 b 失敗，全部切法都要試一遍
const bad = /^(a+)+$/;
for (const n of [20, 24, 28]) {
  time(`/^(a+)+$/ n=${n}`, () => bad.test('a'.repeat(n) + 'b'));
}
// n=20：約數十毫秒；n 每加 4 大約慢十幾倍；n=28：秒級

// 好：沒有巢狀，同樣的輸入大小到十萬都不到 1 ms
time('/^a+$/ n=100000', () => /^a+$/.test('a'.repeat(100000) + 'b'));
// <1 ms

// 另外兩種常見形狀：重疊分支、(單字 空白?)+
for (const n of [20, 24]) time(`/^(a|a)+$/ n=${n}`, () => /^(a|a)+$/.test('a'.repeat(n) + 'b'));
// n=20：百毫秒內；n=26 起接近秒級
time('/^(\\w+\\s?)+$/ n=24', () => /^(\w+\s?)+$/.test('a'.repeat(24) + '!'));
// 秒級
```

實務上它長這樣：用巢狀量詞驗證「名稱用點分隔」的字串，輸入結尾不符合時卡住：

```js regexp-redos-fix.mjs
const time = (label, fn) => {
  const t = performance.now();
  const r = fn();
  const ms = performance.now() - t;
  console.log(label.padEnd(34), String(r).padEnd(6), ms < 1 ? '<1 ms' : `${ms.toFixed(0)} ms`);
};

// 壞：([a-z0-9]+\.?)+ 的 + 與 \.? 讓同一串字母有許多切法
const bad = /^([a-z0-9]+\.?)+@example\.com$/;
time('bad  n=26 結尾不符', () => bad.test('a'.repeat(26) + '@example.org'));
// 秒級，隨 n 指數成長（不同次執行差距很大）

// 改寫 1：消除歧義，每個位置只有一種解讀
const good = /^[a-z0-9]+(?:\.[a-z0-9]+)*@example\.com$/;
time('good n=100000 結尾不符', () => good.test('a'.repeat(100000) + '@example.org'));
// <1 ms
console.log(good.test('a.b@example.com'), good.test('a..b@example.com'));
// true false

// 改寫 2：用「先行斷言＋反向參照」模擬原子群組
const atomic = /^(?:(?=(a+))\1)+$/;
time('atomic n=5000', () => atomic.test('a'.repeat(5000) + 'b'));
// <1 ms

// 改寫 3：先限制長度，再比對
const guard = (s) => s.length <= 254 && good.test(s);
time('guard 長度 100000', () => guard('a'.repeat(100000) + '@example.org'));
// <1 ms
```

判斷與改寫的順序：

- 看到 `(…+)+`、`(…*)*`、`(a|a)+`、`(\w+\s?)+` 這類巢狀量詞或重疊分支，先懷疑
- 第一選擇：消除歧義，讓每一個字元只有一種被誰比對的方式（例如把 `\.?` 改成「點加字母群」的 `(?:\.[a-z0-9]+)*`）
- 第二選擇：用 `(?=(…))\1` 模擬原子群組，不讓內層退讓
- 輸入來自使用者時，一律限制長度；不要把使用者能控制的字串餵給別人寫的、你沒檢查過的 pattern
- V8 有實驗性的線性時間引擎，需要啟動參數 `--enable-experimental-regexp-engine` 後才認得 `l` flag（實測 `new RegExp('^(a+)+$', 'l')` 對 30 個 `a` 加 `b` 不到 1 ms）；這不是標準，瀏覽器也不能用，不要當成解法

# 常見 pattern 的取捨

結論先給：Email、URL、日期、統一編號這些格式，正規表達式只適合做粗篩，真正的驗證要交給有規格的工具。

- Email：`<input type="email">` 先擋明顯的錯，伺服器寄驗證信確認「這個信箱收得到」；正規表達式最多做 `^[^\s@]+@[^\s@]+$` 這種粗篩
- URL：用 `URL` 類別（`new URL`、`URL.canParse`、`URL.parse`）解析，再檢查 `protocol`、`hostname`
- 日期：用 `Date` 或 Temporal 解析並檢查是否合法，正規表達式只能擋格式
- 台灣手機：先正規化（去掉空白、橫線、`+886`），再用 `^09\d{8}$`
- 統一編號：正規表達式只能擋「8 位數字」，檢查碼要用演算法

## Email

寬鬆的 `^[^\s@]+@[^\s@]+\.[^\s@]+$` 會放過許多明顯的錯，嚴格的長 pattern 又會擋掉合法的信箱，也容易出現前一章的回溯問題。實測：

```js regexp-email.mjs
const emailRe = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
for (const s of ['a@b.co', 'a@b..co', '.a@b.co', 'a@-b.co', 'a b@b.co', 'user@localhost', '用戶@例子.測試', 'a@@b.co'])
  console.log(s.padEnd(16), emailRe.test(s));
// a@b.co           true
// a@b..co          true    ← 網域不能有連續的點
// .a@b.co          true    ← 本地部分不能以點開頭（一般規則）
// a@-b.co          true    ← 網域標籤不能以連字號開頭
// a b@b.co         false
// user@localhost   false   ← 合法，但在內部網路有人會用
// 用戶@例子.測試    true
// a@@b.co          false
```

- 瀏覽器的 `<input type="email">`：用 HTML 規範定義的簡化規則（WHATWG 的 valid email address），提供 `validity.typeMismatch`、`:invalid` 樣式與行動裝置的專用鍵盤；MDN 資料為 Chrome 5、Edge 12、Firefox 1、Safari 5，見「瀏覽器支援」
- 寄驗證信（含確認連結）才能真正確認信箱存在、而且是本人的；這一步沒有任何 pattern 能取代
- 前端驗證可以被繞過：前端用 `type="email"`，後端仍要重新檢查，再加寄信驗證

## URL

```js regexp-url.mjs
const urlRe = /^https?:\/\/\S+$/;
for (const s of ['https://example.com/a?b=1#c', 'http://', 'https://exa mple.com', 'https://[::1]:3000/x', 'javascript:alert(1)', 'http://999.999.999.999', 'https://例子.測試/路徑', 'ftp://x.com'])
  console.log(s.padEnd(30), 'regex', urlRe.test(s), 'canParse', URL.canParse(s));
// https://example.com/a?b=1#c    regex true canParse true
// http://                        regex false canParse false
// https://exa mple.com           regex false canParse false
// https://[::1]:3000/x           regex true canParse true
// javascript:alert(1)            regex false canParse true
// http://999.999.999.999         regex true canParse false
// https://例子.測試/路徑               regex true canParse true
// ftp://x.com                    regex false canParse true

// 解析：國際化網域名稱自動轉成 punycode
const u = new URL('https://user:pw@例子.測試:8443/a/b.html?x=1&y=2#top');
console.log(u.protocol, u.hostname, u.port, u.pathname, u.search, u.hash);
// https: xn--fsqu00a.xn--g6w251d 8443 /a/b.html ?x=1&y=2 #top

// 相對路徑要給 base
console.log(URL.canParse('/path'), URL.canParse('/path', 'https://example.com'));
// false true

// 解析失敗回傳 null，不丟錯
console.log(URL.parse('nope'));
// null
```

- `URL.canParse` 與 `URL.parse` 是檢查與解析的主要入口；`URL` 建構式本身失敗時會丟 `TypeError`
- 「能解析」不等於「安全」：`javascript:alert(1)` 能被 `canParse` 接受，所以還要檢查 `u.protocol` 在你允許的清單內（`['http:', 'https:']`）
- 用 `URL` 的 `hostname`、`pathname` 做判斷，不要用正規表達式從整串 URL 裡切，會漏掉 `@`、`#`、埠號、IPv6 等情況

## 日期

```js regexp-date.mjs
const dateRe = /^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$/;
for (const s of ['2027-05-20', '2027-02-31', '2027-13-01', '2028-02-29', '2027-02-29'])
  console.log(s, 'regex', dateRe.test(s), 'Date', String(new Date(s)));
// （Date 輸出的時區字樣依你的機器而異）
// 2027-05-20 regex true Date Thu May 20 2027 08:00:00 GMT+0800 (Taiwan Standard Time)
// 2027-02-31 regex true Date Wed Mar 03 2027 08:00:00 GMT+0800 (Taiwan Standard Time)
// 2027-13-01 regex false Date Invalid Date
// 2028-02-29 regex true Date Tue Feb 29 2028 08:00:00 GMT+0800 (Taiwan Standard Time)
// 2027-02-29 regex true Date Mon Mar 01 2027 08:00:00 GMT+0800 (Taiwan Standard Time)

// 正規擋格式，再用「轉回去比對」確認日期真的存在
const isRealDate = (s) => {
  const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(s);
  if (!m) return false;
  const [y, mo, d] = m.slice(1).map(Number);
  const dt = new Date(Date.UTC(y, mo - 1, d));
  return dt.getUTCFullYear() === y && dt.getUTCMonth() === mo - 1 && dt.getUTCDate() === d;
};
console.log(['2027-05-20', '2027-02-31', '2028-02-29', '2027-02-29', '2027-13-01'].map(isRealDate));
// [ true, false, true, false, false ]

console.log(typeof Temporal);
// undefined
```

- 閏年與每月天數是規則，不是 pattern；`2027-02-31` 通過正規，也被 `new Date` 接受並悄悄換成 3 月 3 日，兩邊都擋不住
- 用 `Date.UTC` 轉回去比對（上面的 `isRealDate`）是 `Date` 的備援寫法
- Temporal 解析字串時會拒絕不存在的日期（依 MDN 與規格，`Temporal.PlainDate.from('2027-02-31')` 丟 `RangeError`；Node 24 沒有 Temporal，上面實測 `typeof Temporal` 是 `undefined`，Node 26、Chrome 與 Edge 144、Firefox 139 起有；Safari 穩定版沒有，見 {% post_link javascript-es2022-es2025-syntax-cheatsheet ES2022–ES2025 新語法速查 %} 的 Temporal 一節）
- 日期輸入欄位用 `<input type="date">`，拿到的值已經是 `YYYY-MM-DD`

## 台灣手機與統一編號

手機號碼的輸入格式太多（空白、橫線、`+886`），先正規化成一種，再用最簡單的 pattern 驗證。

```js regexp-tw-mobile.mjs
// 直接寫一個容納各種格式的 pattern，很快變長、也難測試
const mobile = /^09\d{2}-?\d{3}-?\d{3}$/;
for (const s of ['0912345678', '0912-345-678', '0912 345 678', '+886912345678', '0812345678'])
  console.log(s.padEnd(16), mobile.test(s));
// 0912345678       true
// 0912-345-678     true
// 0912 345 678     false
// +886912345678    false
// 0812345678       false

// 先正規化，再驗證
const normalize = (s) => s.replace(/[\s-]/g, '').replace(/^\+886/, '0');
const mobile2 = /^09\d{8}$/;
console.log(['0912345678', '0912-345-678', '0912 345 678', '+886912345678', '0812345678'].map(s => mobile2.test(normalize(s))));
// [ true, true, true, true, false ]
```

- 正規表達式只能確認「長得像手機」，不能確認「這個號碼是你的使用者的」；要確認要發簡訊驗證碼
- 前綴 `09` 與 8 位數是目前台灣行動電話的格式；號段是否真的被核配用不到 pattern 檢查

統一編號是 8 位數字，另有檢查碼規則：每一位乘以權重 `1, 2, 1, 2, 1, 2, 4, 1`，乘積的十位數與個位數相加，全部加總後要能被 5 整除；第 7 位是 7 時，那一位乘積 28 的位數和 10 也可以當作 1 計算，兩種加總只要有一種通過就算合格。依財政部財政資訊中心的說明，這個除數已從 10 改為 5（舊號碼仍然合格，新號碼才能容納），細節請以官方說明為準。

```js regexp-tw-tax-id.mjs
const checkTaxId = (id) => {
  if (!/^\d{8}$/.test(id)) return false;
  const w = [1, 2, 1, 2, 1, 2, 4, 1];
  const total = [...id].reduce((sum, c, i) => {
    const p = Number(c) * w[i];
    return sum + Math.floor(p / 10) + (p % 10);
  }, 0);
  // 第 7 位是 7：位數和 10 也可以當成 1，所以多一個檢查
  return total % 5 === 0 || (id[6] === '7' && (total - 9) % 5 === 0);
};

for (const id of ['22099131', '22099132', '10458575', '12345678'])
  console.log(id, '8 位數字', /^\d{8}$/.test(id), '檢查碼', checkTaxId(id));
// 22099131 8 位數字 true 檢查碼 true
// 22099132 8 位數字 true 檢查碼 false
// 10458575 8 位數字 true 檢查碼 true
// 12345678 8 位數字 true 檢查碼 false
```

- 檢查碼只能擋輸入錯誤；某個統一編號是否真的存在、公司是否營業，要查財政部的商工登記資料
- 身分證字號、銀行帳號也同理：正規表達式擋長度與字元，檢查碼用演算法，是否存在要查詢

# 瀏覽器支援

本篇數字取自 2026 年 12 月的 MDN browser-compat-data 8.1.13；Node 版本欄是同一份資料的 nodejs 欄。caniuse 只有少數幾個 RegExp 相關條目，下面能嵌入的列出來，其餘只列文字。

後行斷言（Safari 16.4 才支援，是這幾個功能裡最晚的）：

{% caniuse js-regexp-lookbehind %}

URL 類別：

{% caniuse url %}

Email、tel、url 輸入類型：

{% caniuse input-email-tel-url %}

Temporal：

{% caniuse temporal %}

其餘功能（Chrome 與 Edge 版本相同時合併寫）：

- 具名群組、`\k<name>`、`\p{…}`：Chrome 與 Edge 64（Edge 79）、Firefox 78、Safari 11.1、Node 10
- `s` flag：Chrome 62、Edge 79、Firefox 78、Safari 11.1、Node 8.10
- `u` flag：Chrome 50、Edge 12、Firefox 46、Safari 10、Node 6
- `y` flag：Chrome 49、Edge 13、Firefox 3、Safari 10、Node 6
- `d` flag：Chrome 與 Edge 90、Firefox 88、Safari 15、Node 16
- `matchAll`：Chrome 73、Edge 79、Firefox 67、Safari 13、Node 12
- `replaceAll`：Chrome 與 Edge 85、Firefox 77、Safari 13.1、Node 15
- `v` flag：Chrome 與 Edge 112、Firefox 116、Safari 17、Node 20
- 重複的具名群組：Chrome 與 Edge 125、Firefox 129、Safari 17、Node 23
- Modifiers：Chrome 與 Edge 125、Firefox 132、Safari 26、Node 23
- `RegExp.escape`：Chrome 與 Edge 136、Firefox 134、Safari 18.2、Node 24
- `URL.canParse`：Chrome 與 Edge 120、Firefox 115、Safari 17、Node 19.9；`URL.parse`：Chrome 與 Edge 126、Firefox 126、Safari 18、Node 22.1
- Temporal：Chrome 與 Edge 144、Firefox 139、Node 26；Safari 以 caniuse 條目為準

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Guide/Regular_expressions %}
正規表達式是用來比對字串中字元組合的模式。
{% endblockquote %}

- 各功能 MDN 頁面最下方的 Browser compatibility 表有 Node.js 欄：<https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Regular_expressions>
- 規格：ECMAScript 的 RegExp 章節 <https://tc39.es/ecma262/#sec-regexp-regular-expression-objects>
- `RegExp.escape` 提案 <https://github.com/tc39/proposal-regex-escaping>；Modifiers 提案 <https://github.com/tc39/proposal-regexp-modifiers>；重複具名群組提案 <https://github.com/tc39/proposal-duplicate-named-capturing-groups>
- 各功能的 Baseline 狀態：<https://web.dev/baseline>

# 專有名詞中英對照

## 建立與基本方法

- 正規表達式（Regular Expression，RegExp）
- 字面量（literal）
- 最後索引（lastIndex）
- 全域旗標（global flag）
- 黏著旗標（sticky flag）
- 迭代器（iterator）
- 詞法分析器（tokenizer）

## 旗標

- 比對索引（match indices，`d` flag）
- 點號全匹配（dotAll，`s` flag）
- Unicode 模式（unicode mode，`u` flag）
- Unicode 集合模式（unicodeSets mode，`v` flag）
- 碼位（code point）
- 碼元（code unit）
- 大小寫摺疊（case folding）
- 集合運算（set operation）
- 字串屬性（property of strings）

## 字元類別與 Unicode 屬性

- 字元類別（character class）
- 通用類別（General_Category）
- 腳本（Script）
- 腳本擴充（Script_Extensions）
- 字素（grapheme）
- 零寬連接符（zero width joiner，ZWJ）

## 群組與反向參照

- 捕獲群組（capturing group）
- 非捕獲群組（non-capturing group）
- 具名群組（named capturing group）
- 反向參照（backreference）

## 斷言與量詞

- 斷言（assertion）
- 先行斷言（lookahead）
- 後行斷言（lookbehind）
- 貪婪（greedy）
- 惰性（lazy）
- 佔有量詞（possessive quantifier）
- 原子群組（atomic group）

## Modifiers 與 RegExp.escape

- 旗標修飾（modifiers）
- 轉義（escape）

## 效能與災難性回溯

- 回溯（backtracking）
- 災難性回溯（catastrophic backtracking）
- 正規表達式阻斷服務（Regular expression Denial of Service，ReDoS）
- 歧義（ambiguity）

## 常見 pattern 的取捨

- 國際化網域名稱（Internationalized Domain Name，IDN）
- 國際化網域編碼（punycode）
- 檢查碼（check digit）
- 統一編號（Business Administration Number）
