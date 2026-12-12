---
title: 'Node.js 24 現代基礎速查：ESM、node:test、--watch、--env-file、type stripping'
categories:
  - 後端與資料庫
  - Node.js
tag:
  - Node.js
  - JavaScript
date: 2027-04-22 12:00:00
---

![](assets/images/banner/js.png)

回查 Node.js 近幾年內建的新能力：以前要裝套件（dotenv、nodemon、jest、ts-node、node-fetch）才做得到的事，現在加一個旗標或直接用內建模組就能做，以及各項最低要從哪個 Node 版本開始。範例在 Node 24.21.0 上跑過，版本邊界取自 Node.js 官方 v24 文件的版本記錄（History 表）；Node.js 的基本觀念與 npm 見舊文 {% post_link nodejs-14-intro Node.js 14.15 入門教學 %}，JavaScript 語法面的新東西見 {% post_link javascript-es2022-es2025-syntax-cheatsheet ES2022–ES2025 新語法速查 %}。

<!-- more -->

範例存成同名檔，用 `node 檔名` 執行即可。TypeScript 直接執行的部分搭配 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %} 的設定一起看。

# 先看結論

每項寫法為「舊寫法 → 新寫法（最低 Node 版本）」。同一個功能若有不同階段（可用、不再警告、標為穩定），分開標；標了「實驗」「早期開發」的，官方文件上還沒穩定。

## Node 20 起可以直接用

- `__dirname`、`__filename` → `import.meta.dirname`、`import.meta.filename`：Node 20.11、21.2（24.0 起不再是實驗）
- `node-fetch`、`axios` 做簡單請求 → 全域 `fetch`：Node 18 起不需旗標，21.0 起不再是實驗
- `setTimeout` 包 `Promise.race` 做逾時 → `AbortSignal.timeout(ms)`：Node 17.3；合併多個訊號用 `AbortSignal.any()`：Node 20.3
- `lodash.cloneDeep`、`JSON.parse(JSON.stringify())` → `structuredClone`：Node 17.0
- `jest`、`mocha` 跑簡單單元測試 → `node --test`（`node:test`）：Node 20.0 起標為穩定
- `nodemon` → `node --watch`：Node 18.11 加入，20.13、22.0 起標為穩定
- `dotenv` → `node --env-file=.env`：Node 20.6.0
- `minimist`、`yargs` 做簡單參數解析 → `util.parseArgs`：Node 18.3，20.0 起不再是實驗
- `require('http')` → `require('node:http')`、`import fs from 'node:fs'`：Node 14.18、16.0（`require` 端）
- `.mjs` 之外讓 `import` 讀 JSON → `import data from './d.json' with { type: 'json' }`：Node 20.10 加入，20.18.3、22.12、23.1 起不再是實驗

## Node 22 起

- 在 CommonJS 用 `require()` 載入 ESM：預設開啟自 Node 20.19、22.12、23.0（24.15 起穩定）
- `.env` 檔不存在也不要報錯 → `--env-file-if-exists`：Node 22.9.0
- `fast-glob`、`glob` 套件 → `fs.glob`、`fs/promises` 的 `glob`：Node 22.0 加入，24.0 起穩定
- 測試輸出快照 → `t.assert.snapshot()` 與 `--test-update-snapshots`：Node 22.3 加入，23.4 起不再是實驗
- `npm run` 只為了跑一個 script → `node --run <script>`：Node 22.0
- 不用 `ts-node`、`tsx` 直接跑 `.ts`：Node 22.6 起要旗標，23.6、22.18 起預設開啟，24.12 起穩定

## Node 24 起或更新

- 型別剝除不再印實驗警告：Node 24.3.0
- `import.meta.main`（判斷檔案是不是入口）：Node 24.2.0，仍是早期開發階段
- `URLPattern` 全域：Node 24.0.0，仍是實驗
- `node --test` 隨機順序 `--test-randomize`：Node 24.16.0，早期開發階段
- `node:sqlite`：Node 22.5 加入，22.13、23.4 起不需旗標，24.15 起標為 Release Candidate

下面按主題逐項展開。

# ESM 與 CommonJS 互通

Node 同時存在兩套模組系統：CommonJS（`require`、`module.exports`，副檔名 `.cjs`）與 ES Modules（`import`、`export`，副檔名 `.mjs`）。`.js` 要看最近一層 `package.json` 的 `"type"` 欄位決定是哪一種，沒寫就是 CommonJS，但 Node 有語法偵測（見下方）。

## package.json 與副檔名

- `"type": "module"`：該目錄底下的 `.js`、`.ts` 都當 ESM
- `"type": "commonjs"`（或沒寫）：`.js`、`.ts` 當 CommonJS
- `.mjs`、`.mts`：永遠是 ESM；`.cjs`、`.cts`：永遠是 CommonJS
- ESM 的 `import` 相對路徑一定要寫副檔名：`import './util.mjs'` 不能寫成 `./util`
- ESM 與 CommonJS 的差異只在載入語法，API 一樣：`node:fs`、`node:path` 兩邊都能用

```json package.json
{
  "type": "module",
  "imports": {
    "#lib/*": "./lib/*.mjs"
  }
}
```

`imports` 欄位是別名（subpath imports），必須以 `#` 開頭，用法是 `import { q } from '#lib/q'`，在 Node 與 TypeScript 型別檢查兩邊都看得懂。

## 語法偵測

沒寫 `"type"` 的 `.js` 檔，只要內容含 `import`／`export` 或 `import.meta`、頂層 `await`，Node 會改當 ESM 重新解析（`--experimental-detect-module` 是這個行為的旗標，預設開啟自 Node 22.7、20.19）。這時會印一則警告：

```text
[MODULE_TYPELESS_PACKAGE_JSON] Warning: Module type of file:///.../detect.js is not specified and it doesn't parse as CommonJS.
Reparsing as ES module because module syntax was detected. This incurs a performance overhead.
To eliminate this warning, add "type": "module" to .../package.json.
```

解法就是把 `"type": "module"` 寫進 `package.json`。要完全禁用偵測用 `--no-experimental-detect-module`。

## __dirname 的替代寫法

ESM 裡沒有 `__dirname`、`__filename`、`require`、`module`、`exports`，`typeof __dirname` 是 `undefined`。

```js paths.mjs
import path from 'node:path';
import { readFileSync } from 'node:fs';

// 舊寫法：用 import.meta.url 自己轉
import { fileURLToPath } from 'node:url';
const oldFile = fileURLToPath(import.meta.url);
const oldDir = path.dirname(oldFile);

// 新寫法：Node 20.11、21.2 起
console.log(import.meta.filename === oldFile); // true
console.log(import.meta.dirname === oldDir); // true

// 讀同資料夾的檔案
const text = readFileSync(path.join(import.meta.dirname, 'data.json'), 'utf8');

// 用 URL 也可以，不依賴 dirname
const data = JSON.parse(readFileSync(new URL('./data.json', import.meta.url), 'utf8'));

// 解析成 URL 字串（Node 20.0 起同步回傳字串）
console.log(import.meta.resolve('./data.json'));
```

注意事項：

- `import.meta.dirname`、`filename` 在 24.0.0 起不再是實驗
- CommonJS 裡 `__dirname`、`__filename` 照舊可用，不用改

## 判斷是不是入口檔

CommonJS 的 `if (require.main === module)` 在 ESM 沒有對應物，Node 24.2.0 起有 `import.meta.main`：

```js entry.mjs
// 被 import 時不執行，直接 node entry.mjs 才執行
export function run() { console.log('running'); }

if (import.meta.main) {
  run();
}
```

這個屬性官方文件標示為早期開發階段，要跨到 Node 22 以下的專案請改用 `process.argv[1]` 與 `import.meta.filename` 比對。

## ESM 載入 CommonJS

`import` 可以直接載入 `.cjs`（或 `"type": "commonjs"` 的 `.js`）。預設匯出是整個 `module.exports`，具名匯出由 Node 靜態分析（`exports.x = …`、`module.exports = { x }` 這種形狀）偵測，偵測不到就會報錯。

```js lib.cjs
// 偵測得到：用 exports.名稱 =
exports.hi = () => 'hi from cjs';
```

```js lib-fn.cjs
// 偵測不到具名匯出：值是箭頭函式，只能拿預設匯出
module.exports = { hi: () => 'hi from cjs' };
```

```js import-cjs.mjs
import { hi } from './lib.cjs'; // 可以
import cjs from './lib-fn.cjs'; // 一定可以：預設匯出是 module.exports
console.log(hi(), cjs.hi());

// import { hi } from './lib-fn.cjs';
// SyntaxError: Named export 'hi' not found. The requested module './lib-fn.cjs' is a CommonJS module,
// which may not support all module.exports as named exports.
```

具名匯出偵測是 Node 14.13、12.20 起的行為。不確定時一律用預設匯出再解構：`import pkg from './x.cjs'; const { hi } = pkg;`。

ESM 想用 `require`（例如載入 `.node` 原生模組）時，用 `createRequire`：

```js use-require.mjs
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
console.log(require('./lib.cjs').hi());
```

## CommonJS 載入 ESM（require(esm)）

以前 `require()` 只能載入 CommonJS，載入 `.mjs` 會丟 `ERR_REQUIRE_ESM`，一定要用非同步的 `import()`。現在可以同步 `require()`：

```js main.cjs
const m = require('./esm-lib.mjs');
console.log(m);            // [Module: null prototype] { __esModule: true, default: [Function: greet], name: 'esm-lib' }
console.log(m.default());  // 'hello'
console.log(m.name);       // 'esm-lib'
```

```js esm-lib.mjs
export const name = 'esm-lib';
export default function greet() { return 'hello'; }
```

版本與規則：

- 22.0.0、20.17.0 加入（要旗標）；預設開啟自 20.19.0、22.12.0、23.0.0
- 實驗警告在 20.19.0、22.13.0、23.5.0 起不再出現；24.15.0 起官方標為穩定
- 回傳的是模組命名空間物件，所以要用 `m.default`、`m.name`；有 `default` 匯出時多一個 `__esModule: true`，是給轉譯器用的，手寫程式不用依賴它
- 想讓 `require()` 直接回傳單一值（像 `module.exports = X`），ESM 寫 `export { Point as 'module.exports' }`（22.12.0、23.0.0 起），這時具名匯出對 CommonJS 呼叫端就拿不到了
- 被載入的模組（或它的相依圖）含頂層 `await` 時會丟 `ERR_REQUIRE_ASYNC_MODULE`，只能改用 `await import()`
- 關掉用 `--no-experimental-require-module`（24.15.0 起正式名稱是 `--no-require-module`，舊名保留為別名），關掉後 `require()` 載入 `.mjs` 回到 `ERR_REQUIRE_ESM`

```js tla-guard.cjs
try {
  require('./tla.mjs'); // tla.mjs 內容：await 1; export const x = 1;
} catch (e) {
  console.log(e.code); // ERR_REQUIRE_ASYNC_MODULE
}
```

## CommonJS 裡的動態 import

CommonJS 沒有頂層 `await`，要包在 async 函式裡（或 `.then`）：

```js dyn.cjs
(async () => {
  const m = await import('./esm-lib.mjs');
  console.log(Object.keys(m)); // [ 'default', 'name' ]
})();
```

在 `.cjs` 檔直接寫頂層 `await` 會報錯；在沒有 `"type"` 的 `.js` 裡寫，Node 會因語法偵測改當 ESM 解析，行為不同。

## import 載入 JSON

```js json-import.mjs
import data from './data.json' with { type: 'json' };
console.log(data); // { a: 1 }
```

- `with { type: 'json' }` 一定要寫，省略會丟錯
- 舊寫法 `assert { type: 'json' }` 在 Node 22.0.0 起移除，不要再用
- 只提供預設匯出，沒有具名匯出
- 不再是實驗：22.12.0、20.18.3、23.1.0

# 內建 Web API

Node 內建了與瀏覽器同名的 API，程式碼可以在兩邊共用。下面的全域都不需要 `import`。

## fetch

```js fetch.mjs
const res = await fetch('https://example.com/api/orders', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ item: 'tea', qty: 2 }),
  signal: AbortSignal.timeout(5000), // 5 秒逾時
});

if (!res.ok) throw new Error(`HTTP ${res.status}`);
const order = await res.json();
```

- 全域 `fetch` 加入 17.5、16.15；18.0 起不需旗標；21.0 起不再是實驗。底層是 undici，版本在 `process.versions.undici`
- 跟瀏覽器一樣，`fetch` 遇到 404、500 不會丟錯，只有網路層失敗才丟；要自己檢查 `res.ok`
- 同時提供 `Headers`、`Request`、`Response`、`FormData`，可以不連網建立 `Response` 來測試：`await new Response('{"a":1}').json()`
- 連不到時丟的是 `TypeError: fetch failed`，真正的原因放在 `e.cause`
- 需要走代理：`NODE_USE_ENV_PROXY=1`（24.0.0）或 `--use-env-proxy`（24.5.0），兩者都是開發中階段，會讀 `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY`

## AbortSignal 與逾時

```js abort.mjs
// 逾時：Node 17.3、16.14 起
try {
  await fetch('http://127.0.0.1:9/', { signal: AbortSignal.timeout(500) });
} catch (e) {
  console.log(e.name); // 連不到時是 TypeError；逾時則是 TimeoutError
}

const s = AbortSignal.timeout(50);
await new Promise((r) => setTimeout(r, 100));
console.log(s.aborted, s.reason.name); // true TimeoutError

// 手動取消 + 逾時，任何一個先到就中止：Node 20.3、18.17 起
const ctrl = new AbortController();
const any = AbortSignal.any([ctrl.signal, AbortSignal.timeout(1000)]);
ctrl.abort();
console.log(any.aborted); // true
```

- `AbortSignal.abort(reason)` 的 `reason` 參數：17.2、16.14 起
- `AbortController` 穩定自 15.4
- 逾時中止的原因是 `TimeoutError`，手動 `abort()` 預設是 `AbortError`，可以用 `e.name` 區分
- `node:fs/promises`、`node:timers/promises`、`node:events`、`node:child_process` 等多數非同步 API 都接受 `signal` 選項

## Web Streams 與其他全域

- `ReadableStream`、`WritableStream`、`TransformStream` 等全域：Node 18.0；API 標為穩定自 22.15.0、23.11.0
- `Response.body` 是 `ReadableStream`，可以用 `for await` 逐塊讀：

```js stream.mjs
const body = new Response('a\nb').body;
for await (const chunk of body) {
  console.log(chunk); // Uint8Array(3) [ 97, 10, 98 ]
}
```

- `Blob`、`BroadcastChannel`：Node 18.0
- `crypto`（Web Crypto，`crypto.randomUUID()`、`crypto.subtle`）全域：17.6、16.15；23.0.0 起不再是實驗
- `WebSocket` 用戶端全域：21.0.0、20.10.0 加入；22.0.0 不需旗標；22.4.0 起不再是實驗
- `CustomEvent`：18.7.0、16.17.0；23.0.0 起不再是實驗
- `navigator`（`navigator.hardwareConcurrency`、`userAgent`、`language` 等）：21.0.0，開發中階段；停用用 `--no-experimental-global-navigator`
- `URLPattern`：24.0.0，實驗階段

# node:test

內建測試執行器：不用裝測試框架，`describe`／`it` 寫法與 Jest、Mocha 近似。`node:test` 加入於 18.0.0、16.17.0，20.0.0 起標為穩定。這個模組的名稱一定要寫 `node:` 前綴，`require('test')` 不能用。

## 最小範例

```js sum.mjs
export const sum = (a, b) => a + b;
export async function load(id) { return { id }; }
```

```js sum.test.mjs
import { describe, it, mock } from 'node:test';
import assert from 'node:assert/strict';
import { sum, load } from './sum.mjs';

describe('sum', () => {
  it('adds', () => {
    assert.equal(sum(1, 2), 3);
  });

  it('async 的物件比對', async () => {
    assert.deepEqual(await load(1), { id: 1 });
  });

  it('跳過', { skip: true }, () => {});
  it('標記為待辦', { todo: true }, () => {});

  it('例外與 Promise reject', async () => {
    assert.throws(() => { throw new TypeError('x'); }, TypeError);
    await assert.rejects(Promise.reject(new Error('no')), /no/);
  });
});
```

執行 `node --test`，輸出（非 TTY 與 TTY 都是 spec 格式，23.0.0 起）：

```text
▶ sum
  ✔ adds (1.0ms)
  ✔ async 的物件比對 (0.9ms)
  ﹣ 跳過 (0.2ms) # SKIP
  ⚠ 標記為待辦 (0.9ms) # TODO
  ✔ 例外與 Promise reject (0.4ms)
✔ sum (13ms)
ℹ tests 5
ℹ pass 3
ℹ fail 0
ℹ skipped 1
ℹ todo 1
```

- 全部通過時結束碼是 0；有測試失敗時是 1；`todo` 標記的測試即使失敗也不計入 `fail`
- `it` 等於 `test`（18.16、19.8 起）；`describe` 是 `suite` 的別名（`suite`：22.0.0、20.13.0）
- `skip`、`todo`、`only` 可直接寫在選項物件（20.2、18.17 起）
- 也可以直接 `node sum.test.mjs` 單檔執行，輸出格式相同
- 斷言用 `node:assert/strict`；測試 `t` 參數上也有 `t.assert`（22.2.0、20.15.0 起），內含 `t.assert.snapshot`

## Hooks 與子測試

```js hooks.test.mjs
import { test, describe, before, after, beforeEach, afterEach } from 'node:test';

describe('hooks', () => {
  const log = [];
  before(() => log.push('before'));           // 整組開始前一次
  beforeEach(() => log.push('beforeEach'));   // 每個 test 前
  afterEach(() => log.push('afterEach'));     // 每個 test 後
  after(() => console.log(log.join(',')));    // 整組結束後一次
  test('one', () => {});
  test('two', () => {});
});
// before,beforeEach,afterEach,beforeEach,afterEach

test('子測試要 await', async (t) => {
  await t.test('child', () => {});
});
```

`before`：18.8.0、16.18.0；`t.before`：20.1.0、18.17.0。

## 自動搜尋哪些檔案

不帶參數的 `node --test` 會遞迴找這些檔名：

- `**/*.test.{cjs,mjs,js}`、`**/*-test.{cjs,mjs,js}`、`**/*_test.{cjs,mjs,js}`
- `**/test-*.{cjs,mjs,js}`、`**/test.{cjs,mjs,js}`
- `**/test/**/*.{cjs,mjs,js}`（`test` 資料夾底下任何檔案）
- 沒加 `--no-strip-types` 時，上面每一條的副檔名再加上 `cts`、`mts`、`ts`，所以 `calc.test.ts` 也會被找到

也可以在最後一個參數直接給 glob：`node --test "src/**/*.test.js"`（記得加引號，避免 shell 先展開）。

## Mock

```js mock.test.mjs
import { it, mock } from 'node:test';
import assert from 'node:assert/strict';

it('mock.fn：記錄呼叫', () => {
  const fn = mock.fn((x) => x * 2);
  assert.equal(fn(2), 4);
  assert.equal(fn.mock.callCount(), 1);
  assert.deepEqual(fn.mock.calls[0].arguments, [2]);
});

it('mock.method：暫時換掉物件的方法', () => {
  const api = { f: () => 'real' };
  mock.method(api, 'f', () => 'fake');
  assert.equal(api.f(), 'fake');
  mock.restoreAll();
  assert.equal(api.f(), 'real');
});

it('mock timers：不用真的等 1 秒', (t) => {
  t.mock.timers.enable({ apis: ['setTimeout'] });
  let n = 0;
  setTimeout(() => n++, 1000);
  t.mock.timers.tick(1000);
  assert.equal(n, 1);
});
```

- `mock.fn`、`mock.method`：19.1.0、18.13.0
- Mock timers：20.4.0、18.19.0 加入；23.1.0 起標為穩定
- 在 `t.mock` 底下建立的 mock，測試結束時自動還原；用全域 `mock` 建立的要自己呼叫 `mock.restoreAll()`

### 模組 mock

要把被測模組的相依整個換掉，用 `mock.module()`：22.3.0、20.18.0 加入，官方標為實驗階段，需要加 `--experimental-test-module-mocks`。

```js price.mjs
import { rate } from './rate.mjs';
export const toTwd = (usd) => Math.round(usd * rate());
```

```js price.test.mjs
import { test } from 'node:test';
import assert from 'node:assert/strict';

test('換掉 rate.mjs', async (t) => {
  t.mock.module('./rate.mjs', { namedExports: { rate: () => 30 } });
  // 被 mock 的模組必須在 mock 之後才載入，所以改用動態 import
  const { toTwd } = await import('./price.mjs');
  assert.equal(toTwd(2), 60);
});
```

```bash run.sh
node --test --experimental-test-module-mocks
```

沒加旗標時 `t.mock.module` 不存在，測試會直接失敗。

## 快照

`t.assert.snapshot(value)` 把值序列化存進 `測試檔名.snapshot`，之後比對；加入於 22.3.0，23.4.0 起不再是實驗。

```js snapshot.test.mjs
import { test } from 'node:test';

test('snapshot', (t) => {
  t.assert.snapshot({ a: 1, b: [1, 2] });
});
```

第一次要產生快照檔：

```bash snapshot.sh
node --test --test-update-snapshots
```

產生的 `snapshot.test.mjs.snapshot` 內容：

```text snapshot.test.mjs.snapshot
exports[`snapshot 1`] = `
{
  "a": 1,
  "b": [
    1,
    2
  ]
}
`;
```

之後不加旗標執行就是比對；快照檔沒有時單純執行會失敗，輸出不同時也會失敗，更新就要再加 `--test-update-snapshots`。

## 常用旗標

- `--test-name-pattern="adds"`：只跑名稱符合的測試（18.11.0，20.0.0 起穩定）；可重複給多個
- `--test-skip-pattern="adds"`：跳過名稱符合的測試（22.1.0）
- `--test-only`：只跑有 `{ only: true }` 的測試（20.0.0 起穩定）
- `--test-reporter=spec|tap|dot|junit|lcov`：換輸出格式；搭配 `--test-reporter-destination=檔名` 寫進檔案（18.15.0、19.6.0 起；20.0.0 穩定）。`lcov` 需要同時開覆蓋率
- `--test-timeout=5000`：每個測試的逾時毫秒（21.2.0、20.11.0）
- `--test-concurrency=N`：同時跑的測試檔數量
- `--test-shard=1/3`：CI 分片，跑三分之一（20.5.0、18.19.0）
- `--test-force-exit`：測試結束後強制離開，不等還開著的 handle（22.0.0、20.14.0）
- `--test-isolation=none`：不為每個測試檔另開子行程（`--experimental-test-isolation` 加入於 22.8.0，23.6.0 改名）
- `--test-randomize`、`--test-random-seed=N`：隨機順序跑，找出測試彼此相依；24.16.0 加入，早期開發階段
- `--test-rerun-failures=檔名`：把失敗狀態存進檔案，下次只重跑失敗的測試；`run()` 的對應選項 `rerunFailuresFilePath` 在 24.7.0 加入，CLI 旗標的版本以官方文件為準

## 覆蓋率

```bash coverage.sh
node --test --experimental-test-coverage
```

輸出（`sum.test.mjs` 本身預設不計入）：

```text
ℹ start of coverage report
ℹ ----------------------------------------------------------
ℹ file      | line % | branch % | funcs % | uncovered lines
ℹ ----------------------------------------------------------
ℹ sum.mjs   | 100.00 |   100.00 |  100.00 |
ℹ ----------------------------------------------------------
ℹ all files | 100.00 |   100.00 |  100.00 |
ℹ ----------------------------------------------------------
ℹ end of coverage report
```

- `--experimental-test-coverage`：加入於 18.15.0、19.7.0；`node --test` 搭配使用自 18.17.0、20.1.0。官方文件到 Node 24 仍標為實驗階段，旗標名稱帶 `experimental` 就是這個原因
- `--test-coverage-lines=90`、`--test-coverage-branches=90`、`--test-coverage-functions=90`：低於門檻就以結束碼 1 失敗（22.8.0，實驗階段）。訊息形如 `66.67% branch coverage does not meet threshold of 90%.`
- `--test-coverage-include="src/**"`、`--test-coverage-exclude="**/*.test.ts"`：用 glob 指定納入或排除的檔案（22.5.0，實驗階段）
- 覆蓋率底層是 V8 的覆蓋率；要輸出給 Codecov、Coveralls 之類的服務時用 `--test-reporter=lcov --test-reporter-destination=lcov.info`

## 測試執行器的 watch 模式

`node --test --watch`：測試檔或相依檔改變就重跑（`--test` 搭配 `--watch` 加入於 19.2.0、18.13.0）。把斷言改錯存檔後，Node 會印 `Restarted at …` 並重跑，結果出現 `✖`。

# --watch

`node --watch app.mjs`：程式與它 `import`／`require` 進來的檔案有變動就自動重啟，取代 nodemon。

```js app2.mjs
import './dep.mjs';
console.log('app2');
```

改 `dep.mjs` 內容並存檔後，輸出：

```text
app2
Completed running 'app2.mjs'. Waiting for file changes before restarting...
Change detected in '/.../dep.mjs'
Restarting 'app2.mjs'
app2
Completed running 'app2.mjs'. Waiting for file changes before restarting...
```

- `--watch`：18.11.0、16.19.0 加入；20.13.0、22.0.0 起標為穩定
- 自動監看入口檔與它 `import`／`require` 進來的模組
- `--watch-path=./src`：改成只監看指定路徑，可重複給多個；官方文件標明只在 macOS 與 Windows 可用。建議給目錄：給單一檔案路徑時，變更訊息會出現重複的路徑片段（`dep.mjs/dep.mjs`），行為不如預期
- `--watch-preserve-output`：重啟時不清掉先前輸出（19.3.0、18.13.0）
- `--watch-kill-signal=SIGINT`：重啟時送給舊行程的訊號，預設 `SIGTERM`（24.4.0，開發中階段）
- 搭配環境變數檔：`node --watch --env-file=.env app.mjs`；重啟時會重新讀取 `.env`，但改 `.env` 本身不會觸發重啟，要手動存一次程式檔
- `node --watch --test` 同時監看測試（見上一章）

# 環境變數檔

取代 dotenv：不用安裝套件、不用 `import 'dotenv/config'`，由 Node 啟動時直接把檔案內容塞進 `process.env`。

## --env-file 與 --env-file-if-exists

```text .env
GREETING=hello
# 註解
Q="quoted value"
MULTI="a\nb"
EMPTY=
export EXPORTED=yes
INLINE=x # 行尾註解
```

```bash env.sh
node --env-file=.env app.mjs
```

```js show-env.mjs
console.log(JSON.stringify({
  G: process.env.GREETING,
  Q: process.env.Q,
  M: process.env.MULTI,
  E: process.env.EMPTY,
  X: process.env.EXPORTED,
  I: process.env.INLINE,
}));
// {"G":"hello","Q":"quoted value","M":"a\nb","E":"","X":"yes","I":"x"}
```

- `--env-file=檔名`：Node 20.6.0 加入；多行值（引號內的換行）21.7.0、20.12.0 起支援；24.10.0 起不再是實驗
- `--env-file-if-exists=檔名`：檔案不存在時不報錯（22.9.0；24.10.0 起不再是實驗）
- 檔案不存在時：`--env-file` 印 `node: .env.nope: not found` 並以結束碼 9 結束；`--env-file-if-exists` 只在 stderr 印 `.env.nope not found. Continuing without it.` 然後繼續跑
- 可重複給多個，後面的覆蓋前面的：`node --env-file=.env --env-file=.env.local app.mjs`（`.env.local` 的 `GREETING=prod` 會贏）
- 已經存在於行程環境的變數優先，檔案不會蓋掉它：`GREETING=shell node --env-file=.env app.mjs` 得到 `shell`
- 支援 `#` 註解（含行尾註解）、引號包住的值、`export ` 前綴、空值
- 旗標要放在 `node` 之後、檔名之前；放在檔名之後會被當成程式自己的參數

建議寫法是 `.env` 一定存在、`.env.local` 選用：

```bash dev.sh
node --env-file=.env --env-file-if-exists=.env.local app.mjs
```

## process.loadEnvFile 與 util.parseEnv

不想改啟動指令、要在程式裡載入時用 `process.loadEnvFile`；只想解析字串、不寫入 `process.env` 時用 `util.parseEnv`。兩者都是 21.7.0、20.12.0 加入，24.10.0 起不再是實驗。

```js load-env.mjs
import { loadEnvFile } from 'node:process';
import { parseEnv } from 'node:util';

console.log(process.env.GREETING); // undefined
loadEnvFile('.env');               // 不帶參數時讀目前目錄的 .env
console.log(process.env.GREETING); // hello

console.log(parseEnv('A=1\nB="two"')); // { A: '1', B: 'two' }

try {
  process.loadEnvFile('.env.nope');
} catch (e) {
  console.log(e.code); // ENOENT（需要容錯就自己 try/catch）
}
```

- 讀出來的值一律是字串：`PORT=3000` 得到 `'3000'`，要自己 `Number()`
- 同樣不會覆蓋已存在的環境變數

# 直接執行 TypeScript

Node 把 `.ts` 檔案裡的型別標註直接刪掉（換成空白，行號與欄位不變，所以錯誤堆疊位置不會偏），再當 JavaScript 執行。這叫 type stripping（型別剝除）：不做型別檢查、不編譯、不讀 `tsconfig.json`。

## 版本

- 22.6.0：加入，要 `--experimental-strip-types`
- 22.7.0：加入 `--experimental-transform-types`
- 23.6.0、22.18.0：預設開啟
- 24.3.0：不再印實驗警告
- 24.12.0：官方標為穩定；停用旗標改名為 `--no-strip-types`
- 查目前狀態：`process.features.typescript` 是 `'strip'`（預設）、`'transform'`（開了 transform-types）或 `false`（`--no-strip-types`）；該屬性加入於 23.0.0、22.10.0

## 基本用法

```ts util.ts
export interface User { id: number; name: string }
export type Id = User['id'];
export function label(u: User): string { return `${u.id}:${u.name}`; }
```

```ts main.ts
import { label, type User } from './util.ts';
import type { Id } from './util.ts';

const u: User = { id: 1, name: 'Ann' };
const id = u.id as Id;
console.log(label(u), id);

const bad: number = 'not a number'; // 型別錯誤，但 Node 不會管
console.log(bad);
```

```bash run-ts.sh
node main.ts
# 1:Ann 1
# not a number
```

第 8 行的型別錯誤沒有任何提示，因為 Node 只刪掉 `: number` 就執行了。型別檢查要另外跑 `tsc`。

## 必守規則

- 只支援可擦除語法（erasable syntax）：刪掉型別後剩下的就是合法 JavaScript。會產生程式碼的 TypeScript 語法不支援，報 `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`
- 不支援的語法有：`enum`、含值的 `namespace`、建構子參數屬性（`constructor(private x: number)`）、`import x = require()` 這類 import 別名
- 下列沒問題：`interface`、`type`、泛型、`as`、`satisfies`、`!` 非空斷言、`abstract class`、`declare` 欄位、`?.`、只有型別的 `namespace`
- 裝飾器（decorators）不會被轉換，會變成語法錯誤
- 副檔名一定要寫：`import './util.ts'`，不能寫 `./util`；寫成 `./util` 會 `ERR_MODULE_NOT_FOUND`
- 只拿來當型別的 import 一定要加 `type`：`import { User, label } from './util.ts'` 會在執行時報 `The requested module './util.ts' does not provide an export named 'User'`，因為 Node 不知道 `User` 是型別。要寫 `import type { User }` 或 `import { label, type User }`
- 不支援 `.tsx`：`<div/>` 這類 JSX 直接是語法錯誤
- `.ts` 的模組系統規則與 `.js` 相同（看 `package.json` 的 `"type"`）；`.mts` 一定是 ESM、`.cts` 一定是 CommonJS
- 不能放在 `node_modules` 底下：丟 `ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`，官方立場是套件不該以 TypeScript 原始碼發布
- `tsconfig.json` 的 `paths` 別名不會被解析（會報錯）；官方建議的替代是 `package.json` 的 `imports`（`#` 開頭）
- 不會降級語法：設定 `target` 沒有作用，用了 Node 不認得的新語法就是語法錯誤

## enum 與 namespace 的替代

直接執行 `enum Color { Red, Green }` 會得到：

```text
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

兩種處理：

- 改用可擦除的寫法（建議）：

```ts color.ts
// 用 const 物件加聯集型別取代 enum
export const Color = { Red: 0, Green: 1 } as const;
export type Color = (typeof Color)[keyof typeof Color];

// 用一般欄位取代參數屬性
class Point {
  x: number;
  constructor(x: number) { this.x = x; }
}
```

- 或開 `--experimental-transform-types`（22.7.0；官方標為 Release Candidate），Node 會轉換 `enum`、`namespace`、參數屬性，並自動啟用 source map；會印實驗警告。`Color.Red` 會輸出 `0`

## 型別檢查

型別檢查交給 `tsc --noEmit`，執行交給 Node。官方文件建議 TypeScript 5.8 以上並用這組設定：

```json tsconfig.json
{
  "compilerOptions": {
    "noEmit": true,
    "target": "esnext",
    "module": "nodenext",
    "rewriteRelativeImportExtensions": true,
    "erasableSyntaxOnly": true,
    "verbatimModuleSyntax": true
  }
}
```

- `erasableSyntaxOnly`（TypeScript 5.8）：遇到 `enum`、`namespace`、參數屬性時型別檢查階段就報錯，在 Node 執行前先擋下
- `verbatimModuleSyntax`：沒標 `type` 的型別 import 會報錯，逼你寫成 Node 需要的樣子
- `allowImportingTsExtensions`：讓 `tsc` 接受 `import './util.ts'` 這種寫法；官方範例以 `noEmit` 搭配；`rewriteRelativeImportExtensions` 是要用 `tsc` 真的編譯輸出時，把 `.ts` 改寫成 `.js`
- 日常流程：`tsc --noEmit` 檢查，`node main.ts` 執行；`package.json` 可寫 `"scripts": { "check": "tsc --noEmit", "start": "node main.ts" }`
- 完整選項說明見 {% post_link typescript-7-tsconfig-cheatsheet tsconfig 速查 %}

## 執行情境

- 沒有 `package.json` 的 `"type"` 時 `.ts` 當 CommonJS 看待；若檔案寫了 `import`，會與 `.js` 一樣走語法偵測並出現 `MODULE_TYPELESS_PACKAGE_JSON` 警告。專案用 ESM 就設定 `"type": "module"`
- `node --test` 預設就會找 `*.test.ts`（見上方 node:test）
- `-e` 與標準輸入也能用，用 `--input-type=module-typescript`（23.6.0 起）決定模組系統：

```bash eval.sh
echo 'const x: number = 5; console.log(x)' | node --input-type=module-typescript
# 5
```

- REPL、`--check`、`inspect` 不支援 TypeScript 語法
- 想要完整 TypeScript 支援（`enum`、`paths`、`tsx`、JSX、裝飾器）改用 `tsx`：`node --import=tsx app.ts`；不需要時就別裝，內建的夠用

# 其他常用的新 API

## util.parseArgs

```js args.mjs
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  args: ['-v', '--port', '8080', '--name=a', 'file.txt', '--no-color'],
  options: {
    verbose: { type: 'boolean', short: 'v' },
    port: { type: 'string', default: '3000' },
    name: { type: 'string' },
    color: { type: 'boolean', default: true },
  },
  allowPositionals: true,
  allowNegative: true, // 讓 --no-color 把 color 設成 false
});

console.log(values);
// [Object: null prototype] { verbose: true, port: '8080', name: 'a', color: false }
console.log(positionals); // [ 'file.txt' ]
```

- 不給 `args` 時讀 `process.argv.slice(2)`
- 加入於 18.3.0、16.17.0；20.0.0 起不再是實驗；`default` 支援自 18.11.0；`allowNegative` 自 22.4.0、20.16.0
- 數字要自己轉：`Number(values.port)`
- 不認得的選項預設丟錯，`strict: false` 改成放行

## structuredClone

```js clone.mjs
const o = { d: new Date(0), m: new Map([[1, { a: 1 }]]), s: new Set([1]) };
o.self = o; // 循環參照

const c = structuredClone(o);
console.log(c.d instanceof Date); // true：Date 保持 Date
console.log(c.m.get(1));          // { a: 1 }：Map 也複製
console.log(c.self === c);        // true：循環參照保留

try {
  structuredClone({ f() {} });
} catch (e) {
  console.log(e.name); // DataCloneError：函式不能複製
}
```

- Node 17.0.0
- `JSON.parse(JSON.stringify(x))` 會把 `Date` 變字串、丟掉 `Map`、`Set`、`undefined`，循環參照直接丟錯
- 不複製原型與 class：class 實例複製出來是一般物件；函式、DOM 節點、Symbol 鍵不能複製
- 語法面的細節見 {% post_link javascript-es2022-es2025-syntax-cheatsheet ES2022–ES2025 新語法速查 %}

## node: 前綴

- 內建模組一律寫 `node:` 前綴：`import fs from 'node:fs'`、`require('node:path')`
- `require` 端支援自 14.18.0、16.0.0
- 有前綴就跳過 `require.cache`，也不會被 `node_modules` 裡同名的套件蓋掉
- 有些模組只能用前綴載入：`node:test`、`node:sqlite`
- 與 `node:fs/promises`：`import { readFile } from 'node:fs/promises'`，不用 `fs.promises`；Node 14.0.0 起可 `require('fs/promises')`

## fs.glob

```js glob.mjs
import { glob } from 'node:fs/promises';

const files = [];
for await (const f of glob('src/**/*.js')) files.push(f);
console.log(files);
```

- 加入於 22.0.0；`withFileTypes` 22.2.0；`exclude` 選項可傳 glob 23.7.0、22.14.0；`cwd` 可傳 URL 24.1.0；穩定自 24.0.0
- 同名的同步版 `fs.globSync`；回呼版 `fs.glob`
- `fs.rm(path, { recursive: true, force: true })`：14.14.0，取代 `rimraf`；`fs.cp(src, dest, { recursive: true })`：16.7.0 加入，22.3.0 起不再是實驗

## timers/promises

```js sleep.mjs
import { setTimeout as sleep } from 'node:timers/promises';
await sleep(500); // 不用再 new Promise(r => setTimeout(r, 500))
```

## util.styleText

終端機上色，不用 chalk：

```js color.mjs
import { styleText } from 'node:util';
console.log(styleText('red', '失敗'));
console.log(styleText(['bold', 'green'], '成功'));
```

- 加入於 21.7.0、20.12.0；穩定自 23.5.0、22.13.0
- 輸出不是 TTY 或設了 `NO_COLOR` 時自動不加色碼（22.8.0、20.18.0 起），所以導向檔案時是純文字
- 24.16.0 起支援十六進位顏色

## node --run

`package.json` 的 `scripts` 可以直接由 Node 執行，不經過 npm：

```json package.json
{ "scripts": { "hi": "echo hello-run" } }
```

```bash run-script.sh
node --run hi
# hello-run
```

- 22.0.0 加入；22.3.0 起可往上層目錄找 `package.json`，並支援環境變數；24.22.0 起不給指令時會列出可用的 scripts
- 啟動比 `npm run` 快，因為不載入 npm；需要完整 npm 行為時仍用 `npm run`

## 編譯快取

`module.enableCompileCache()`：把編譯後的程式碼快取到磁碟，加快下次啟動（CLI 工具特別有感）；22.8.0 加入，24.15.0 起不再是實驗；24.12.0 起可加 `portable` 選項讓快取可搬移。

## node:sqlite

內建 SQLite，不用裝 `better-sqlite3`：

```js db.mjs
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
db.exec('create table t(a)');
db.prepare('insert into t values (?)').run(1);
console.log(db.prepare('select * from t').all()); // [ [Object: null prototype] { a: 1 } ]
```

- 22.5.0 加入；22.13.0、23.4.0 起不用 `--experimental-sqlite`；24.15.0 起官方標為 Release Candidate
- 查詢結果的物件沒有原型（`[Object: null prototype]`），不能直接呼叫 `.hasOwnProperty`

## 權限模型

`--permission` 讓行程預設什麼都不能做，要用的資源逐項放行；用來限制不完全信任的腳本能碰哪些檔案。

```bash permission.sh
# 只允許讀目前目錄
node --permission --allow-fs-read="$PWD" app.mjs
```

```js perm.mjs
import { readFileSync } from 'node:fs';
try {
  readFileSync('/etc/hosts', 'utf8');
} catch (e) {
  console.log(e.code, e.permission, e.resource);
  // ERR_ACCESS_DENIED FileSystemRead /etc/hosts
}
```

- `--permission` 加入於 20.0.0；22.13.0、23.5.0 起穩定
- 可放行的項目：`--allow-fs-read`、`--allow-fs-write`、`--allow-child-process`、`--allow-worker`、`--allow-addons`、`--allow-wasi`
- 24.2.0 起，入口檔本身自動可讀（不必另外 `--allow-fs-read`）
- 路徑多個要重複旗標，不能用逗號串（20.7.0 起移除逗號寫法）
- 程式內用 `process.permission.has('fs.read', path)` 查詢（20.0.0）
- 這是防呆與縮小影響範圍的機制，不是沙箱；官方文件說明了它的限制，用在不受信任程式碼前請先讀完

# 版本與資料來源

版本邊界取自 Node.js v24 官方文件各 API 的 History 表，網址：

- [CLI 選項](https://nodejs.org/docs/latest-v24.x/api/cli.html)：`--env-file`、`--watch`、`--test*`、`--permission`、`--run`
- [TypeScript 支援](https://nodejs.org/docs/latest-v24.x/api/typescript.html)
- [Modules：CommonJS](https://nodejs.org/docs/latest-v24.x/api/modules.html)（`require(esm)`）與 [ECMAScript modules](https://nodejs.org/docs/latest-v24.x/api/esm.html)（`import.meta`、import attributes）
- [Test runner](https://nodejs.org/docs/latest-v24.x/api/test.html)
- [Globals](https://nodejs.org/docs/latest-v24.x/api/globals.html)：`fetch`、`AbortSignal`、`structuredClone` 等
- [util](https://nodejs.org/docs/latest-v24.x/api/util.html)、[process](https://nodejs.org/docs/latest-v24.x/api/process.html)、[fs](https://nodejs.org/docs/latest-v24.x/api/fs.html)

標為「實驗」「開發中」「Release Candidate」的項目會在後續版本改動，升級 Node 時請對照 [Node.js 的 changelog](https://github.com/nodejs/node/tree/main/doc/changelogs) 與官方文件為準。

# 專有名詞中英對照

## ESM 與 CommonJS 互通

- 模組系統（module system）
- ES 模組（ES Modules，ESM）
- CommonJS（CommonJS，CJS）
- 語法偵測（syntax detection）
- 子路徑匯入（subpath imports）
- 具名匯出（named export）
- 預設匯出（default export）
- 頂層 await（top-level await）
- 匯入屬性（import attributes）
- 命名空間物件（namespace object）

## 內建 Web API

- 中止訊號（AbortSignal）
- 中止控制器（AbortController）
- 網路串流（Web Streams）
- 逾時（timeout）
- 代理（proxy）

## node:test

- 測試執行器（test runner）
- 測試套件（suite）
- 掛鉤（hook）
- 模擬（mock）
- 模擬計時器（mock timers）
- 快照（snapshot）
- 覆蓋率（code coverage）
- 門檻（threshold）
- 報告器（reporter）
- 分片（shard）
- 隔離（isolation）

## --watch

- 監看模式（watch mode）
- 重新啟動（restart）

## 環境變數檔

- 環境變數（environment variable）
- 環境變數檔（env file）
- 解析（parse）

## 直接執行 TypeScript

- 型別剝除（type stripping）
- 可擦除語法（erasable syntax）
- 型別檢查（type checking）
- 列舉（enum）
- 命名空間（namespace）
- 參數屬性（parameter property）
- 裝飾器（decorator）
- 來源對應（source map）
- 路徑別名（path alias）

## 其他常用的新 API

- 深拷貝（deep clone）
- 循環參照（circular reference）
- 前綴（prefix）
- 萬用字元比對（glob）
- 編譯快取（compile cache）
- 權限模型（permission model）
- 沙箱（sandbox）
