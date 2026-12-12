---
title: 'Playwright 1.66.0 端對端測試：Locator、Auto-wait、Fixtures、Trace Viewer 與 CI'
categories:
  - 工具與其他
  - 開發工具
tag:
  - Playwright
  - TypeScript
date: 2027-05-04 12:00:00
---

![](assets/images/banner/typescript.png)

結帳流程在你的電腦上每次都綠燈，推上 CI 卻三次失敗一次，重跑又過了。這種「偶發失敗」幾乎都出在測試怎麼等、怎麼選元素、資料怎麼準備，而不是瀏覽器有鬼。閱讀順序：偶發失敗的真實樣子 → Locator 的惰性與優先序 → auto-wait 與 web-first assertion 的機制 → fixtures 與 page object → 登入重用與測試資料 → 網路攔截 → 設定檔與平行 → GitHub Actions → 用 trace 排查 → 版本與名詞。

<!-- more -->

E2E（End-to-End，端對端）測試開真的瀏覽器、走真的使用者路徑，成本高、數量要少、只守關鍵旅程。邏輯與元件層級的驗證交給單元測試，工具鏈見 {% post_link vite-8-vitest-4-toolchain Vite 與 Vitest 工具鏈 %}；Angular 專案的 `TestBed` 與元件測試見 {% post_link angular-22-production Angular 22 專業實務 %}。本篇不重講那一層，只在「取捨」一章說兩者怎麼分工。

{% note info %}
**範例的跑法**
本篇用一個自給自足的小店「咖啡豆小舖」當被測對象：一個 Node 內建模組寫的 `server.mjs`、一頁 `public/index.html`，不依賴任何外部網站。所有檔案存成同名、放進同一個資料夾後，在該資料夾依序執行 `npm install`、`npx playwright install chromium firefox`、`npx playwright test` 即可。文中版本鎖定 `@playwright/test` 1.66.0；API 與設定名稱以 playwright.dev 為準，你的版本不同時請對照該版 release notes。
{% endnote %}

# 為什麼 E2E 測試會偶發失敗

偶發失敗（flaky test）是「程式碼沒變、結果卻不一樣」的測試。它比永遠失敗的測試更傷人：永遠失敗的會被修，偶發失敗的會被重跑，直到團隊習慣「紅燈先按 Re-run」，測試就失去擋下回歸的意義。這一章先把被測的小店完整寫出來，再看一份典型的舊式測試怎麼在變慢的 CI 上壞掉，最後把壞法分類。後面每一章都回到這份小店驗證。

## 咖啡豆小舖：一個可以直接跑的被測應用

小店有登入、商品列表（從 API 載入，有延遲）、購物車、結帳表單與訂單 API。商品列表裡有一項已售完；訂單成功後頁面用 `role="status"` 的段落顯示訂單編號，失敗則用 `role="alert"` 顯示錯誤。標記刻意用正確的語意元素，因為後面要靠 accessible role 與名稱選元素。

專案結構如下，後面章節會逐一補上測試檔：

```text shopdesk-e2e 目錄結構
shopdesk-e2e/
├─ package.json
├─ tsconfig.json
├─ server.mjs                 # 被測伺服器（靜態頁＋API）
├─ public/
│  └─ index.html              # 被測頁面
├─ playwright.config.ts
├─ tests/
│  ├─ auth.setup.ts           # 登入一次、存 storageState
│  ├─ fixtures.ts             # test.extend 的自訂 fixtures
│  ├─ pages/checkout-page.ts  # page object
│  ├─ checkout.spec.ts
│  ├─ login.spec.ts
│  ├─ network.spec.ts
│  └─ legacy-checkout.spec.ts # 舊式寫法（對照用）
└─ .github/workflows/e2e.yml
```

```json package.json
{
  "name": "shopdesk-e2e",
  "private": true,
  "scripts": {
    "start": "node server.mjs",
    "test": "playwright test",
    "typecheck": "tsc --noEmit"
  },
  "devDependencies": {
    "@playwright/test": "1.66.0",
    "@types/node": "^24.0.0",
    "typescript": "^7.0.2"
  }
}
```

```json tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "nodenext",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["tests", "playwright.config.ts"]
}
```

```gitignore .gitignore
node_modules/
playwright/.auth/
test-results/
playwright-report/
blob-report/
```

伺服器只用 Node 內建模組。登入成功會設一個 HttpOnly 的 `session` cookie；商品與訂單 API 都刻意加了延遲（預設 300 毫秒，可用環境變數 `API_DELAY` 調大），模擬真實網路。`DELETE /api/orders?name=` 是給測試清資料用的後門，只有登入者能刪自己名下、指定收件人的訂單。

```js server.mjs
import { createServer } from 'node:http';
import { readFile } from 'node:fs/promises';
import { randomUUID } from 'node:crypto';
import { fileURLToPath } from 'node:url';

const PORT = Number(process.env.PORT ?? 4173);
const API_DELAY = Number(process.env.API_DELAY ?? 300);
const INDEX_HTML = fileURLToPath(new URL('./public/index.html', import.meta.url));

const PRODUCTS = [
  { id: 'eth-light', name: '衣索比亞 淺焙', price: 450, soldOut: false },
  { id: 'col-medium', name: '哥倫比亞 中焙', price: 380, soldOut: false },
  { id: 'bra-dark', name: '巴西 深焙', price: 320, soldOut: false },
  { id: 'man-dark', name: '曼特寧 深焙', price: 410, soldOut: true },
];
const USERS = new Map([['amy@example.com', 'coffee-2027']]);
const sessions = new Map(); // token -> email
const orders = []; // { id, email, name, address, payment, items, total }
let sequence = 1000;

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

function sendJson(res, status, body, headers = {}) {
  res.writeHead(status, { 'content-type': 'application/json; charset=utf-8', ...headers });
  res.end(JSON.stringify(body));
}

function readJson(req) {
  return new Promise((resolve, reject) => {
    let raw = '';
    req.on('data', (chunk) => (raw += chunk));
    req.on('end', () => {
      try {
        resolve(raw ? JSON.parse(raw) : {});
      } catch (error) {
        reject(error);
      }
    });
  });
}

function currentUser(req) {
  const match = /(?:^|;\s*)session=([^;]+)/.exec(req.headers.cookie ?? '');
  return match ? sessions.get(match[1]) : undefined;
}

const server = createServer(async (req, res) => {
  const url = new URL(req.url, 'http://localhost');
  const route = `${req.method} ${url.pathname}`;

  try {
    if (route === 'GET /') {
      res.writeHead(200, { 'content-type': 'text/html; charset=utf-8' });
      return res.end(await readFile(INDEX_HTML));
    }

    if (route === 'POST /api/login') {
      const { email, password } = await readJson(req);
      if (USERS.get(email) !== password) return sendJson(res, 401, { error: 'invalid' });
      const token = randomUUID();
      sessions.set(token, email);
      return sendJson(res, 200, { email }, {
        'set-cookie': `session=${token}; HttpOnly; Path=/; SameSite=Lax`,
      });
    }

    if (route === 'GET /api/me') {
      const email = currentUser(req);
      return email ? sendJson(res, 200, { email }) : sendJson(res, 401, { error: 'login' });
    }

    if (route === 'GET /api/products') {
      await sleep(API_DELAY);
      return sendJson(res, 200, PRODUCTS);
    }

    const email = currentUser(req);
    if (url.pathname === '/api/orders' && !email) return sendJson(res, 401, { error: 'login' });

    if (route === 'GET /api/orders') {
      return sendJson(res, 200, orders.filter((order) => order.email === email));
    }

    if (route === 'DELETE /api/orders') {
      const name = url.searchParams.get('name');
      for (let i = orders.length - 1; i >= 0; i--) {
        if (orders[i].email === email && orders[i].name === name) orders.splice(i, 1);
      }
      res.writeHead(204);
      return res.end();
    }

    if (route === 'POST /api/orders') {
      await sleep(API_DELAY);
      const { items, name, address, payment } = await readJson(req);
      const lines = Array.isArray(items) ? items : [];
      let total = 0;
      for (const { id, qty } of lines) {
        const product = PRODUCTS.find((p) => p.id === id);
        if (!product || product.soldOut || !Number.isInteger(qty) || qty < 1 || qty > 10) {
          return sendJson(res, 400, { error: 'bad item' });
        }
        total += product.price * qty;
      }
      if (lines.length === 0 || !name || !address) return sendJson(res, 400, { error: 'bad form' });

      const order = { id: `A${++sequence}`, email, name, address, payment, items: lines, total };
      orders.push(order);
      return sendJson(res, 201, { id: order.id, total });
    }

    sendJson(res, 404, { error: 'not found' });
  } catch {
    sendJson(res, 400, { error: 'bad request' });
  }
});

server.listen(PORT, '127.0.0.1', () => {
  console.log(`ShopDesk listening on http://127.0.0.1:${PORT}`);
});
```

頁面本身是一份原生 HTML、CSS 與 JavaScript，沒有框架。它刻意保留幾個真實專案常見的特徵：商品列表非同步載入、按鈕送出後會暫時 `disabled`、錯誤訊息用 `role="alert"`、購物車數量與合計用 `data-testid`（沒有更好的語意可用時才這樣做，後面的優先序一節會解釋）。

```html public/index.html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>咖啡豆小舖</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 880px; margin: 0 auto; padding: 16px; }
    [hidden] { display: none !important; }
    .layout { display: grid; grid-template-columns: 1fr 320px; gap: 24px; }
    ul { padding-left: 0; list-style: none; }
    #product-list li { border: 1px solid #ccc; border-radius: 6px; padding: 8px 12px; margin-bottom: 8px; }
    label { display: block; margin: 8px 0; }
    fieldset { margin: 8px 0; }
    button { padding: 6px 12px; }
    #form-error { color: #b00020; }
  </style>
</head>
<body>
  <h1>咖啡豆小舖</h1>

  <section id="login-view" aria-labelledby="login-title" hidden>
    <h2 id="login-title">登入</h2>
    <form id="login-form">
      <label>電子郵件 <input name="email" type="email" autocomplete="username" /></label>
      <label>密碼 <input name="password" type="password" autocomplete="current-password" /></label>
      <button type="submit">登入</button>
      <p id="login-error" role="alert" hidden>帳號或密碼錯誤</p>
    </form>
  </section>

  <div id="shop-view" hidden>
    <p>登入身分：<span id="user"></span></p>
    <div class="layout">
      <section aria-labelledby="products-title">
        <h2 id="products-title">商品列表</h2>
        <p id="loading">商品載入中…</p>
        <ul id="product-list" aria-label="商品清單"></ul>
      </section>

      <aside aria-label="購物車">
        <h2>購物車（<span data-testid="cart-count">0</span>）</h2>
        <p id="cart-empty">購物車是空的</p>
        <ul id="cart-list" aria-label="購物車明細"></ul>
        <p>合計：<strong data-testid="cart-total">NT$ 0</strong></p>

        <form id="checkout-form" aria-label="結帳資料" novalidate>
          <label>收件人 <input name="name" autocomplete="name" /></label>
          <label>地址 <input name="address" autocomplete="street-address" /></label>
          <fieldset>
            <legend>付款方式</legend>
            <label><input type="radio" name="payment" value="card" checked /> 信用卡</label>
            <label><input type="radio" name="payment" value="cod" /> 貨到付款</label>
          </fieldset>
          <button type="submit">送出訂單</button>
          <p id="form-error" role="alert" hidden></p>
        </form>
        <p id="result" role="status"></p>
      </aside>
    </div>
  </div>

  <script>
    const $ = (selector) => document.querySelector(selector);
    const money = (n) => 'NT$ ' + n.toLocaleString('en-US');
    const cart = new Map(); // 商品 id -> 數量
    let products = [];

    function show(view) {
      $('#login-view').hidden = view !== 'login';
      $('#shop-view').hidden = view !== 'shop';
    }

    async function boot() {
      const res = await fetch('/api/me');
      if (!res.ok) return show('login');
      $('#user').textContent = (await res.json()).email;
      show('shop');
      await loadProducts();
    }

    async function loadProducts() {
      $('#loading').hidden = false;
      try {
        const res = await fetch('/api/products');
        if (!res.ok) throw new Error(String(res.status));
        products = await res.json();
        renderProducts();
        $('#loading').hidden = true;
      } catch {
        $('#loading').textContent = '商品載入失敗';
      }
    }

    function renderProducts() {
      $('#product-list').replaceChildren(...products.map((product) => {
        const item = document.createElement('li');
        const title = document.createElement('h3');
        title.textContent = product.name;
        const price = document.createElement('p');
        price.textContent = money(product.price);
        const button = document.createElement('button');
        button.type = 'button';
        button.textContent = product.soldOut ? '已售完' : '加入購物車';
        button.disabled = product.soldOut;
        button.addEventListener('click', () => {
          cart.set(product.id, (cart.get(product.id) ?? 0) + 1);
          renderCart();
        });
        item.append(title, price, button);
        return item;
      }));
    }

    function renderCart() {
      const find = (id) => products.find((p) => p.id === id);
      $('#cart-list').replaceChildren(...[...cart].map(([id, qty]) => {
        const item = document.createElement('li');
        item.textContent = `${find(id).name} × ${qty}`;
        return item;
      }));
      $('#cart-empty').hidden = cart.size > 0;
      const count = [...cart.values()].reduce((sum, qty) => sum + qty, 0);
      const total = [...cart].reduce((sum, [id, qty]) => sum + find(id).price * qty, 0);
      $('[data-testid="cart-count"]').textContent = String(count);
      $('[data-testid="cart-total"]').textContent = money(total);
    }

    function setError(message) {
      const el = $('#form-error');
      el.textContent = message;
      el.hidden = !message;
    }

    $('#login-form').addEventListener('submit', async (event) => {
      event.preventDefault();
      const res = await fetch('/api/login', {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify(Object.fromEntries(new FormData(event.target))),
      });
      $('#login-error').hidden = res.ok;
      if (res.ok) await boot();
    });

    $('#checkout-form').addEventListener('submit', async (event) => {
      event.preventDefault();
      const form = event.target;
      const data = Object.fromEntries(new FormData(form));
      const button = form.querySelector('button[type="submit"]');
      setError('');
      $('#result').textContent = '';

      if (cart.size === 0) return setError('購物車是空的');
      if (!data.name.trim()) return setError('請填寫收件人');
      if (!data.address.trim()) return setError('請填寫地址');

      button.disabled = true;
      button.textContent = '送出中…';
      try {
        const res = await fetch('/api/orders', {
          method: 'POST',
          headers: { 'content-type': 'application/json' },
          body: JSON.stringify({
            items: [...cart].map(([id, qty]) => ({ id, qty })),
            name: data.name,
            address: data.address,
            payment: data.payment,
          }),
        });
        if (!res.ok) throw new Error(String(res.status));
        const order = await res.json();
        cart.clear();
        renderCart();
        form.reset();
        $('#result').textContent = `訂單 ${order.id} 已建立，合計 ${money(order.total)}`;
      } catch {
        setError('訂單送出失敗，請稍後再試');
      } finally {
        button.disabled = false;
        button.textContent = '送出訂單';
      }
    });

    boot();
  </script>
</body>
</html>
```

## 一份舊式的結帳測試

下面這份測試是很多團隊的第一版：能跑、本機會過。它用字串選擇器（`page.click('...')`）、靠位置的 CSS 選擇器、固定時間的 `waitForTimeout`，並且把畫面上的值讀出來之後才用一般的 `expect` 判斷。

```ts tests/legacy-checkout.spec.ts
import { test, expect } from '@playwright/test';

test('結帳（舊式寫法）', async ({ page }) => {
  await page.goto('/');
  await page.waitForTimeout(1000); // 猜商品要多久載完

  // 靠「第幾個 li」選商品
  await page.click('#product-list > li:nth-child(1) > button');
  await page.click('#product-list > li:nth-child(2) > button');

  await page.fill('input[name="name"]', '王小明');
  await page.fill('input[name="address"]', '台北市中正區北平東路 1 號');
  await page.click('#checkout-form button');

  await page.waitForTimeout(500); // 猜訂單 API 多久回來
  const message = await page.textContent('#result'); // 只讀一次，不會重試
  expect(message).toContain('已建立');
});
```

在預設延遲 300 毫秒時，這份測試通常會過。把伺服器調慢，就能重現 CI 上的樣子：

```bash 用較慢的 API 重現
API_DELAY=800 npx playwright test legacy-checkout
```

這時訂單 API 要 800 毫秒才回，但測試只等 500 毫秒就去讀 `#result`，讀到的是空字串，失敗訊息大致是 `Expected substring: "已建立"`、`Received string: ""`。你再執行一次 `API_DELAY=300`，它又過了。這就是偶發失敗：時間差決定了結果，與功能是否正確無關。

## 偶發失敗的幾種形狀

把上面那份測試拆開，會看到四種最常見的成因。後面章節各自給出對策。

- 固定時間的等待：`waitForTimeout(500)` 是在猜一個「夠久」的數字。猜短了偶發失敗；猜長了每次都白等，測試越多越慢。第一個 `waitForTimeout(1000)` 其實多餘，因為接下來的 `click` 本來就會等元素出現。
- 只讀一次的檢查：`textContent()` 取回字串後，`expect(string)` 只是比較兩個普通值，不會重試。畫面還沒更新完就讀，結果就是空的。
- 脆弱的選擇器：`li:nth-child(1)` 把測試綁在「商品排第幾個」。行銷同事在最前面加一檔限量商品，測試不是失敗，而是默默買錯東西，更糟。
- 共用狀態與資料：這份測試每次都用同一個收件人建立訂單，卻從不清理。兩個測試平行跑、或前一次執行的殘留資料，都可能讓下一次的結果不同。

{% mermaid graph LR %}
A["使用者點擊<br/>送出訂單"] --> B["瀏覽器發出請求"]
B --> C["伺服器處理<br/>耗時不固定"]
C --> D["畫面更新<br/>#result 出現文字"]
T1["測試：等 500 ms<br/>後讀一次"] -.-> D
T2["測試：重試直到<br/>文字出現或逾時"] -.-> D
classDef bad fill:#fde2e2,stroke:#b00020,color:#000;
classDef good fill:#e0f2e9,stroke:#1b7f3b,color:#000;
class T1 bad;
class T2 good;
{% endmermaid %}

這張圖是整篇的主軸：伺服器與網路的耗時不固定，測試不該去猜時間，而是描述「我期待看到什麼」，讓工具重試到看見為止或明確逾時。Playwright 的設計就是把這件事做成預設行為，下面三章逐一拆解。

## 錯、勉強、正確：同一個檢查的三種寫法

最後那一行檢查「訂單建立了嗎」，可以有三種寫法，差異就是整篇文章的縮影。

```ts 錯：固定等待加上一次性讀取
await page.waitForTimeout(500);
const message = await page.textContent('#result');
expect(message).toContain('已建立');
```

```ts 勉強：等到回應，但沒等到畫面
const orderResponse = page.waitForResponse('**/api/orders');
await page.getByRole('button', { name: '送出訂單' }).click();
await orderResponse; // 回應到了，但頁面還沒執行完 res.json() 與渲染
const message = await page.getByRole('status').textContent();
expect(message).toContain('已建立');
```

```ts 正確：web-first assertion
await expect(page.getByRole('status')).toContainText('已建立');
```

「勉強」的寫法最危險，因為它看起來有等待：確實等到了網路回應，但回應抵達與畫面更新之間還隔著 `await res.json()` 與 DOM 更新，`textContent()` 又是只讀一次，仍然是個小小的競態（race condition），只是出錯機率從「常常」降到「偶爾」，更難抓。正確寫法把「要等什麼」直接交給斷言：`toContainText` 會一直重新查詢元素、重新比對文字，直到成立或逾時，不需要你猜是網路慢還是渲染慢。

# Locator：怎麼選到元素

測試的穩定度有一半取決於選元素的方式。Playwright 的 locator 不是「已經找到的元素」，而是「怎麼找元素的描述」；每次操作時才去找。這個惰性（laziness）是 auto-wait 與重試能成立的前提，這一章先講機制，再講該用哪種 locator、怎麼縮小範圍，最後用小店的商品卡片示範。

## Locator 是描述，不是元素

`page.getByRole('button', { name: '送出訂單' })` 這一行不會碰瀏覽器。它回傳的是一個 `Locator` 物件，裡面只記著「找 role 是 button、名稱含『送出訂單』的元素」。直到你對它呼叫動作（`click()`、`fill()`）或斷言（`toBeVisible()`）時，Playwright 才會在當下的 DOM 裡查詢。

這和 Selenium 或 `document.querySelector` 回傳「某個元素的參照」不同。差別在於 DOM 會變：框架重新渲染、列表重排，舊的元素可能已經被換掉。如果你手上抓著舊元素的參照，就會碰到「stale element」這類錯誤。locator 每次動作都重新查詢，所以天然避開這個問題。

```ts tests/locator-lazy.spec.ts
import { test, expect } from '@playwright/test';

test('locator 在動作當下才查詢', async ({ page }) => {
  await page.goto('/');

  // 此時商品還在載入，頁面上根本沒有這顆按鈕；建立 locator 不會失敗
  const addEthiopia = page
    .getByRole('listitem')
    .filter({ hasText: '衣索比亞 淺焙' })
    .getByRole('button', { name: '加入購物車' });

  // click() 才開始查詢；找不到就等，等到商品列表渲染完成
  await addEthiopia.click();

  await expect(page.getByTestId('cart-count')).toHaveText('1');
});
```

這段測試能跑，是因為 `click()` 會等元素出現。你也可以把 locator 存成變數重複使用：列表重新渲染後，同一個 locator 仍然找到新的元素。

## 優先序：從使用者看得到的資訊選起

官方文件列出的內建 locator 推薦順序是：`getByRole`、`getByText`、`getByLabel`、`getByPlaceholder`、`getByAltText`、`getByTitle`、`getByTestId`；CSS 與 XPath（`page.locator()`）放在最後，並被文件稱為會讓測試不穩定的做法。背後的邏輯是「依賴越接近使用者感知的資訊，越不容易因為內部實作改動而壞」。

- `getByRole`：用 ARIA role 加上 accessible name 選。按鈕、連結、標題、輸入框、清單都能用。它同時檢查了你的頁面對輔助科技是否有意義。官方文件建議「通常連 accessible name 一起給」，才能精準指到那一個元素。
- `getByLabel`：表單欄位用它，因為使用者是看著標籤找欄位的。
- `getByText`：適合沒有 role 的純文字內容，例如提示訊息。
- `getByPlaceholder`、`getByAltText`、`getByTitle`：在沒有標籤、沒有 role 的特殊情境才用。
- `getByTestId`：選 `data-testid` 屬性（屬性名稱可用 `testIdAttribute` 設定改掉）。它與使用者看到的畫面完全無關，是最後手段：當元素沒有語意、文字又會變（多國語系、行銷改文案），才幫它加上測試專用的識別。

在小店裡，這個優先序直接對應到實作：

```ts tests/locator-priority.spec.ts
import { test, expect } from '@playwright/test';

test('各種 locator 的優先序示範', async ({ page }) => {
  await page.goto('/');

  // 1. role＋名稱：商品標題
  await expect(page.getByRole('heading', { name: '衣索比亞 淺焙' })).toBeVisible();

  // 2. role＋狀態：售完的按鈕是 disabled
  const soldOut = page
    .getByRole('listitem')
    .filter({ has: page.getByRole('heading', { name: '曼特寧 深焙' }) })
    .getByRole('button');
  await expect(soldOut).toBeDisabled();

  // 3. label：表單欄位
  await page.getByLabel('收件人').fill('王小明');
  await page.getByLabel('地址').fill('台北市中正區北平東路 1 號');

  // 4. role：radio 以名稱選
  await page.getByRole('radio', { name: '貨到付款' }).check();

  // 5. testid：購物車數量沒有語意，只有 data-testid 可選
  await expect(page.getByTestId('cart-count')).toHaveText('0');
});
```

最後一行是 `getByTestId` 唯一合理的使用場合：數字旁邊沒有任何 role 或標籤。你可以改頁面讓它變成 `<output>` 並加上 `aria-label`，但為了測試改標記並不總是值得；加一個 `data-testid` 是便宜且穩定的折衷。

## 嚴格模式：一個 locator 只能指到一個元素

Playwright 的動作預設是嚴格的（strict）：如果 locator 同時符合多個元素，`click()`、`fill()` 這類單一元素動作會直接丟出 strict mode violation，而不是默默挑第一個。這個行為是刻意的，因為「默默點到第一個」正是舊式 `nth-child` 測試的問題。

```ts tests/strict.spec.ts
import { test, expect } from '@playwright/test';

test('嚴格模式', async ({ page }) => {
  await page.goto('/');
  await expect(page.getByRole('heading', { level: 3 }).first()).toBeVisible();

  // 錯：頁面上有好幾顆「加入購物車」，click() 會因 strict mode violation 失敗
  // await page.getByRole('button', { name: '加入購物車' }).click();

  // 勉強：first() 讓測試通過了，但「第一顆」是誰取決於商品排序
  await page.getByRole('button', { name: '加入購物車' }).first().click();

  // 正確：用商品名稱縮小到唯一一顆
  await page
    .getByRole('listitem')
    .filter({ has: page.getByRole('heading', { name: '巴西 深焙' }) })
    .getByRole('button', { name: '加入購物車' })
    .click();

  // 多元素的操作不受嚴格模式限制
  expect(await page.getByRole('button', { name: '加入購物車' }).count()).toBeGreaterThan(1);
});
```

官方文件對 `first()`、`last()`、`nth()` 的態度是「小心使用」，理由和上面一樣：頁面一改，同一個索引就指到別的元素。實務上的準則：先試著用名稱、文字、父層範圍讓 locator 自己唯一；真的是「列表裡任一項皆可」的場景，才用 `first()` 並在註解寫明原因。

## 縮小範圍：filter 與串接

Locator 可以串接，後一個只在前一個符合的元素裡找。常見的組合是「先定位一個區塊或一列，再在裡面找控制項」。

- `filter({ hasText })`：保留文字含指定內容的元素，字串比對不分大小寫，也可以給正規表示式。
- `filter({ hasNotText })`：排除含指定文字的元素。
- `filter({ has })`：保留裡面有指定子 locator 的元素。子 locator 是相對於外層元素去找的，所以文件的範例仍然寫成從 `page` 開頭，而不是從外層 locator 開頭。
- `filter({ hasNot })`：排除裡面有指定子 locator 的元素。

```ts tests/pages/checkout-page.ts
import { expect, type Locator, type Page } from '@playwright/test';

// 結帳頁的 page object：只放「怎麼找元素」與「使用者動作」，不放斷言邏輯。
export class CheckoutPage {
  readonly products: Locator;
  readonly cart: Locator;
  readonly cartCount: Locator;
  readonly cartTotal: Locator;
  readonly form: Locator;
  readonly submit: Locator;
  readonly result: Locator;
  readonly error: Locator;

  constructor(readonly page: Page) {
    this.products = page.getByRole('region', { name: '商品列表' });
    this.cart = page.getByRole('complementary', { name: '購物車' });
    this.cartCount = page.getByTestId('cart-count');
    this.cartTotal = page.getByTestId('cart-total');
    this.form = page.getByRole('form', { name: '結帳資料' });
    this.submit = this.form.getByRole('button', { name: '送出訂單' });
    this.result = page.getByRole('status');
    this.error = this.form.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/');
    // 等到至少一個商品標題出現，代表商品 API 已回來並渲染
    await expect(this.products.getByRole('heading', { level: 3 }).first()).toBeVisible();
  }

  // 用商品名稱定位到唯一一張商品卡片
  productCard(name: string): Locator {
    return this.products
      .getByRole('listitem')
      .filter({ has: this.page.getByRole('heading', { name }) });
  }

  async addToCart(name: string, times = 1) {
    const button = this.productCard(name).getByRole('button', { name: '加入購物車' });
    for (let i = 0; i < times; i++) await button.click();
  }

  async fillShipping(
    recipient: string,
    address: string,
    payment: '信用卡' | '貨到付款' = '信用卡',
  ) {
    await this.form.getByLabel('收件人').fill(recipient);
    await this.form.getByLabel('地址').fill(address);
    await this.form.getByRole('radio', { name: payment }).check();
  }

  async placeOrder() {
    await this.submit.click();
  }
}
```

這支 page object 在後面的章節會被反覆使用。它回答了前面「舊式測試」的第三個問題：商品用名稱定位，行銷同事在最前面加一檔新商品，測試完全不受影響。

## 易混點：locator 的邊界

- `getByRole` 的 `name` 預設是子字串、不分大小寫的比對；要完整相符要加 `exact: true`。小店的「巴西 深焙」與「曼特寧 深焙」若只寫 `name: '深焙'` 會同時符合，嚴格模式會擋下。
- `getByRole` 看的是 accessible role，不是標籤名稱。`<div role="button">` 與 `<button>` 都能被 `getByRole('button')` 選到；`<button disabled>` 也能被選到，只是動作會因為不可操作而等待。隱藏的元素預設不在 role 查詢範圍內。
- 區塊要有名稱才好選：`<section>` 只有加上 `aria-labelledby` 或 `aria-label` 才是 `region`；`<aside>` 對應 `complementary`；`<form>` 有名稱時才適合用 `getByRole('form')`。這些語意是 HTML 與 ARIA 的規則，不是 Playwright 的規則，因此替頁面加上名稱同時也改善了無障礙，是雙贏。
- 1.66 的 release notes 另有 `testOptions.locateOnlyVisible` 這類新選項，可以讓 locator 與 `first()`、`last()`、`nth()` 只考慮可見元素；是否適合你的專案，請以該版官方文件為準，本篇範例不依賴它。

{% note warning %}
**不要用 nth 或 first 逃避嚴格模式**
嚴格模式的錯誤訊息是在告訴你「你的 locator 還不夠精準」。用 `first()` 讓它閉嘴，等於把「商品排序」變成測試的隱性前提。先問自己：這個元素有沒有可以用來區分的名稱、文字或父層？
{% endnote %}

# Auto-wait 與 Web-first Assertion

前一章的 locator 只負責「怎麼找」，這一章講「什麼時候才動手」與「什麼時候算通過」。Playwright 在動作之前先做一輪可操作性檢查（actionability），在斷言時重試到條件成立或逾時。兩者合起來，取代了舊式測試裡大部分的 `sleep`。

## 動作前的可操作性檢查

呼叫 `click()` 時，Playwright 並不是找到元素就點。它會等到一組檢查全部通過，才送出滑鼠事件；任何一項不通過就繼續等，直到動作逾時才丟出 `TimeoutError`。官方文件定義的檢查有六項：

- Visible（可見）：元素有非空的外框，且計算樣式不是 `visibility:hidden`。`display:none` 與零尺寸元素不算可見；`opacity:0` 的元素仍算可見。
- Stable（穩定）：元素的外框在至少連續兩個動畫影格內保持不變，用來避開還在動畫中的元素。
- Receives Events（接得到事件）：動作座標上最上層的元素就是目標元素，沒有遮罩或浮層蓋住它。
- Enabled（可用）：不是 `disabled` 的表單控制項、不在 disabled 的 `<fieldset>` 內、也不在 `aria-disabled=true` 的祖先之下。
- Editable（可編輯）：已啟用，且不是唯讀。
- Not Inert（非 inert）：元素不在帶有 `inert` 屬性的子樹中。官方文件的可操作性頁面已列入這項；1.65 的 release notes 也提到動作會等待元素變成非 inert。

不同動作要通過的項目不同。官方文件的對照如下：

- `click`、`dblclick`、`check`、`uncheck`、`setChecked`、`tap`：Visible、Stable、Receives Events、Enabled、Not Inert。
- `hover`、`dragTo`：Visible、Stable、Receives Events。
- `fill`、`clear`：Visible、Enabled、Editable、Not Inert。
- `selectOption`：Visible、Enabled、Not Inert。
- `screenshot`：Visible、Stable。
- `focus`、`press`、`dispatchEvent`、`setInputFiles` 等：不做這些檢查。

{% mermaid graph LR %}
A["locator.click()"] --> B["在目前 DOM<br/>查詢元素"]
B --> C{"找到唯一元素？"}
C -- "否" --> R["等待並重試"]
C -- "是" --> D{"Visible／Stable／<br/>Receives Events／<br/>Enabled／Not Inert"}
D -- "有項目未通過" --> R
D -- "全部通過" --> E["送出點擊事件"]
R --> F{"超過<br/>動作逾時？"}
F -- "否" --> B
F -- "是" --> X["TimeoutError"]
classDef ok fill:#e0f2e9,stroke:#1b7f3b,color:#000;
classDef bad fill:#fde2e2,stroke:#b00020,color:#000;
class E ok;
class X bad;
{% endmermaid %}

這張圖的重點是：「元素還沒出現」「按鈕還是 disabled」「動畫還沒停」「被浮層蓋住」都走同一條路，就是等待並重試。這解釋了為什麼前面那份舊式測試的 `waitForTimeout(1000)` 是多餘的：`click()` 自己會等商品渲染完成。

用小店可以直接觀察「Enabled」這項檢查：訂單送出期間按鈕會變成 `disabled` 並顯示「送出中…」，這段時間內對它再點一次，不會重複送出，而是等到它恢復可用。

```ts tests/actionability.spec.ts
import { test, expect } from '@playwright/test';
import { CheckoutPage } from './pages/checkout-page';

test('送出期間按鈕是 disabled，動作會等待', async ({ page }) => {
  const shop = new CheckoutPage(page);
  await shop.goto();
  await shop.addToCart('巴西 深焙');
  await shop.fillShipping('動作測試', '台北市中正區北平東路 1 號');

  await shop.placeOrder();

  // 送出中：按鈕文字改變、狀態是 disabled。
  // 以名稱「送出中」重新定位，因為原本名稱「送出訂單」的 locator 此刻已找不到它
  await expect(shop.form.getByRole('button', { name: '送出中' })).toBeDisabled();

  // 訂單完成後，按鈕回到可用；斷言會重試到這一刻
  await expect(shop.submit).toBeEnabled();
  await expect(shop.result).toContainText('已建立');

  // 清理這個測試建立的訂單（後面的 fixtures 章節會把這段收進 fixture）
  await page.request.delete(`/api/orders?name=${encodeURIComponent('動作測試')}`);
});
```

這個範例同時示範了 locator 惰性的另一面：`shop.submit` 用名稱「送出訂單」找按鈕，按鈕送出中時名稱變成「送出中…」，原本的 locator 暫時找不到元素。斷言 `toBeEnabled()` 會一直重新查詢，直到名稱改回來且按鈕可用。

## 動作逾時與強制動作

動作可以用 `timeout` 選項單獨設定；設定檔的 `use.actionTimeout` 預設是 0，代表動作本身沒有獨立上限，只受整個測試的逾時（預設 30 秒）約束。這是新手容易誤解的地方：一個 `click()` 卡住時，你要等整個測試逾時才看到錯誤，錯誤訊息又會落在那個測試的最後一步。

- 想要「動作卡住就快點失敗」，在設定檔設 `use: { actionTimeout: 10_000 }`，讓錯誤訊息直接指向卡住的那一步。
- `click({ force: true })` 會跳過非必要的檢查（例如 Receives Events），讓動作在被遮住時照樣送出。它能讓測試變綠，但也等於放棄「使用者真的點得到」這件事，只有測試遮罩本身的行為、或第三方元件確實有已知問題時才用。
- `dispatchEvent` 與 `press`、`focus` 不做可操作性檢查，適合模擬鍵盤與底層事件；但別拿它們來繞過「按鈕其實被蓋住」的真問題。

## Web-first assertion：斷言會重試

`expect(locator).toHaveText(...)` 這一類斷言叫 web-first assertion。呼叫一次，Playwright 會反覆「重新查詢 locator、取目前狀態、比對」，直到比對成立或斷言逾時。斷言的預設逾時是 5 秒，可以在設定檔用 `expect: { timeout }` 調整，也能對單一斷言傳 `timeout`。

官方文件列出的常用會重試的斷言：

- 元素狀態：`toBeVisible()`、`toBeHidden()`、`toBeAttached()`、`toBeEnabled()`、`toBeDisabled()`、`toBeEditable()`、`toBeChecked()`、`toBeFocused()`、`toBeInViewport()`、`toBeEmpty()`。
- 內容：`toHaveText()`、`toContainText()`、`toHaveValue()`、`toHaveValues()`、`toHaveAttribute()`、`toHaveClass()`、`toContainClass()`、`toHaveCSS()`、`toHaveId()`、`toHaveCount()`。
- 無障礙：`toHaveRole()`、`toHaveAccessibleName()`、`toHaveAccessibleDescription()`、`toMatchAriaSnapshot()`。
- 頁面與回應：`expect(page).toHaveURL()`、`expect(page).toHaveTitle()`、`expect(response).toBeOK()`、`toHaveScreenshot()`。

與它們相對的是一般的 `expect(value).toBe(...)`、`toEqual(...)`、`toContain(...)` 等：它們只比較手上的值一次，不重試。官方文件的建議很直接：優先用會重試的斷言；條件複雜時才用 `expect.poll` 或 `expect.toPass`。

```ts tests/web-first.spec.ts
import { test, expect } from '@playwright/test';
import { CheckoutPage } from './pages/checkout-page';

test('購物車的內容會等到成立', async ({ page }) => {
  const shop = new CheckoutPage(page);
  await shop.goto();

  await shop.addToCart('衣索比亞 淺焙');
  await shop.addToCart('哥倫比亞 中焙');

  // 會重試：文字更新有延遲也沒關係
  await expect(shop.cartCount).toHaveText('2');
  await expect(shop.cartTotal).toHaveText('NT$ 830');

  // 對多元素 locator 傳陣列：逐項比對完整文字與順序
  await expect(shop.cart.getByRole('listitem')).toHaveText([
    '衣索比亞 淺焙 × 1',
    '哥倫比亞 中焙 × 1',
  ]);

  // 數量斷言
  await expect(shop.cart.getByRole('listitem')).toHaveCount(2);

  // 否定也會重試：等到「購物車是空的」提示消失
  await expect(page.getByText('購物車是空的')).toBeHidden();
});
```

## 機制：重試什麼、不重試什麼

web-first 斷言重試的是「從 locator 取值並比對」這個完整過程，而不是只重複比對。每次重試都會重新查詢 DOM，所以即使元素在等待期間被重新渲染，斷言也能抓到新的元素。反過來，一旦你先把值取出來，就脫離了重試：

```ts 重試與不重試的分界
// 會重試：locator 與比對都交給 expect
await expect(page.getByTestId('cart-total')).toHaveText('NT$ 830');

// 不重試：先 await 取出字串，之後只是普通值的比對
const total = await page.getByTestId('cart-total').textContent();
expect(total).toBe('NT$ 830');

// 不重試：isVisible() 立刻回傳當下的 true／false
expect(await page.getByRole('alert').isVisible()).toBe(true);
```

`locator.textContent()`、`isVisible()`、`count()`、`allTextContents()` 這類方法都是「現在是什麼」的一次性快照；它們適合用在流程控制（例如「如果有 cookie 提示就關掉」），不適合當斷言。官方的 best practices 也明確建議避免用 `isVisible()` 包 `expect` 這種寫法。

## expect.poll、toPass 與 soft assertion

有些條件不是「某個元素的狀態」，而是「某件事最終會成立」，例如呼叫 API 查詢、等背景工作完成。官方文件提供兩個工具。

`expect.poll` 把任何非同步取值包成會重試的斷言，預設輪詢間隔是 `[100, 250, 500, 1000]` 毫秒，預設逾時 5 秒：

```ts tests/poll.spec.ts
import { test, expect } from '@playwright/test';

test('用 expect.poll 等 API 的結果最終一致', async ({ page }) => {
  const recipient = '輪詢測試';
  await page.goto('/');

  // 這裡用 page.request，才會帶著登入 cookie
  await expect
    .poll(
      async () => {
        const response = await page.request.get('/api/orders');
        const orders: { name: string }[] = await response.json();
        return orders.filter((order) => order.name === recipient).length;
      },
      { message: '應該還沒有這個收件人的訂單', timeout: 3_000, intervals: [250, 500] },
    )
    .toBe(0);
});
```

`expect.toPass` 則是把一段含多個斷言的程式碼整段重試，預設逾時是 0（不重試），而且不會沿用全域的 expect 逾時，所以要自己給 `timeout`：

```ts tests/to-pass.spec.ts
import { test, expect } from '@playwright/test';

test('用 toPass 重試一段多步驟的檢查', async ({ page }) => {
  await page.goto('/');
  await expect(async () => {
    const response = await page.request.get('/api/me');
    expect(response.status()).toBe(200);
    expect((await response.json()).email).toBe('amy@example.com');
  }).toPass({ timeout: 10_000, intervals: [500, 1_000] });
});
```

這兩者是「不得已」的選項：能用 locator 加 web-first 斷言表達的，就不要寫成輪詢。因為輪詢檢查的是 API 或內部狀態，繞過了使用者實際看到的畫面。

`expect.soft` 記錄失敗但不中斷測試，最後才把測試標成失敗，適合一次檢查一組互不相關的欄位，失敗時能一次看到全部問題：

```ts 軟斷言
await expect.soft(shop.cartCount).toHaveText('2');
await expect.soft(shop.cartTotal).toHaveText('NT$ 830');
// 若上面任何一個失敗，就不要繼續往下操作
expect(test.info().errors).toHaveLength(0);
```

另外，`expect(locator, '說明文字')` 的第二個參數是自訂訊息，會出現在報告裡；`expect.configure({ timeout: 10_000 })` 可以產生一個帶有自己預設逾時的 `expect`，給少數已知很慢的步驟用，不必動全域設定。

## 三層逾時

偶發的逾時，常常是因為搞不清楚是哪一層在計時。Playwright Test 同時有三層：

- 測試逾時（`timeout`）：整個測試，包含測試本體、fixtures 與 `beforeEach`，預設 30 秒。
- 斷言逾時（`expect.timeout`）：單一 web-first 斷言，預設 5 秒。
- 動作逾時（`use.actionTimeout`）：單一動作；預設 0，也就是只受測試逾時限制。

排查時先看錯誤訊息屬於哪一層：「Test timeout of 30000ms exceeded」是整個測試跑太久；「Timed out 5000ms waiting for expect(...)」是某個斷言在 5 秒內沒成立。後者通常是真的條件不成立（選錯元素、資料不對），而不是 5 秒太短，所以不要看到斷言逾時就把全域改成 30 秒，那只會把問題藏起來、讓失敗變慢。

## 錯、勉強、正確：等待資料載入

舊式測試用 `waitForTimeout(1000)` 等商品列表。下面三種寫法比較「確定商品已載入」：

```ts 錯：固定時間
await page.goto('/');
await page.waitForTimeout(1000);
```

```ts 勉強：等網路閒置
await page.goto('/');
await page.waitForLoadState('networkidle'); // 官方文件不建議用於測試的就緒判斷（以官方 API 文件為準）
```

```ts 正確：等使用者看得到的結果
await page.goto('/');
await expect(page.getByRole('heading', { level: 3 }).first()).toBeVisible();
```

固定時間不必多說。`networkidle` 的語意是「一段時間內沒有網路連線」，單頁應用常有輪詢或長連線，等不到或過早判定，官方 API 文件對它有保留態度，建議改等具體的畫面條件。正確寫法描述的是「使用者要看到什麼才算就緒」，快就快過、慢就等，逾時則報出到底少了什麼。

{% note warning %}
**固定時間的等待只應該出現在除錯時**
官方 API 文件對 `page.waitForTimeout()` 的立場是不要在正式測試使用，因為依賴時間的測試本質上就不穩。需要暫停來觀察畫面時用 `page.pause()`，不要留一個睡眠在程式碼裡。
{% endnote %}

# Fixtures 與 Page Object

測試愈寫愈多之後，重複的準備與清理會滲進每一個測試。Playwright Test 的答案是 fixtures：用依賴注入的方式提供「這個測試需要的環境」。內建的 `page`、`request`、`context` 就是 fixtures。這一章講怎麼用 `test.extend` 自訂 fixture、它與 page object 的關係，以及哪些事情該放進 fixture、哪些不該。

## test.extend：把準備與清理放在一起

fixture 是一個函式，接收它依賴的其他 fixture 與一個 `use` 回呼。`use` 之前的程式碼是 setup，`use` 之後是 teardown；測試本體就在 `await use(...)` 這一刻執行。

小店的訂單測試有個實際需求：每個測試要用獨一無二的收件人建立訂單，結束後把自己建立的訂單刪掉，避免平行的測試互相污染。這正好是 fixture 的標準用途：

```ts tests/fixtures.ts
import { randomUUID } from 'node:crypto';
import { test as base, expect } from '@playwright/test';
import { CheckoutPage } from './pages/checkout-page';

type Fixtures = {
  shop: CheckoutPage;
  recipient: string;
  pageErrors: string[];
};

export const test = base.extend<Fixtures>({
  // page object：只建立物件、不導覽，由測試決定何時 goto
  shop: async ({ page }, use) => {
    await use(new CheckoutPage(page));
  },

  // 每個測試專用的收件人名稱；結束時刪掉該名稱底下的訂單
  recipient: async ({ page }, use) => {
    const name = `測試收件人-${randomUUID().slice(0, 8)}`;
    await use(name);

    const response = await page.request.delete(`/api/orders?name=${encodeURIComponent(name)}`);
    expect(response.status()).toBe(204);
  },

  // 自動 fixture：每個測試都會跑，不必寫在參數裡
  pageErrors: [
    async ({ page }, use) => {
      const errors: string[] = [];
      page.on('pageerror', (error) => errors.push(error.message));
      await use(errors);
      expect(errors, '頁面不應出現未捕捉的例外').toEqual([]);
    },
    { auto: true },
  ],
});

export { expect };
```

使用的測試只要在參數列出需要的名字：

```ts tests/checkout.spec.ts
import { test, expect } from './fixtures';

test.describe('結帳流程', () => {
  test('加入兩項商品並送出訂單', async ({ shop, recipient, page }) => {
    await shop.goto();
    await shop.addToCart('衣索比亞 淺焙');
    await shop.addToCart('哥倫比亞 中焙');

    await expect(shop.cartCount).toHaveText('2');
    await expect(shop.cartTotal).toHaveText('NT$ 830');
    await expect(shop.cart.getByRole('listitem')).toHaveText([
      '衣索比亞 淺焙 × 1',
      '哥倫比亞 中焙 × 1',
    ]);

    await shop.fillShipping(recipient, '台北市中正區北平東路 1 號');
    await shop.placeOrder();

    await expect(shop.result).toHaveText(/訂單 A\d+ 已建立，合計 NT\$ 830/);
    await expect(shop.cartCount).toHaveText('0');

    // 畫面之外，再用 API 確認伺服器端真的只有一筆
    const response = await page.request.get('/api/orders');
    const orders: { name: string }[] = await response.json();
    expect(orders.filter((order) => order.name === recipient)).toHaveLength(1);
  });

  test('未填收件人時顯示錯誤，且不送出請求', async ({ shop, page }) => {
    const orderRequests: string[] = [];
    page.on('request', (request) => {
      if (request.method() === 'POST' && request.url().endsWith('/api/orders')) {
        orderRequests.push(request.url());
      }
    });

    await shop.goto();
    await shop.addToCart('巴西 深焙');
    await shop.placeOrder();

    await expect(shop.error).toHaveText('請填寫收件人');
    expect(orderRequests).toHaveLength(0);
  });

  test('售完的商品不能加入購物車', async ({ shop }) => {
    await shop.goto();
    const button = shop.productCard('曼特寧 深焙').getByRole('button');
    await expect(button).toHaveText('已售完');
    await expect(button).toBeDisabled();
  });
});
```

## 解析：fixture 的幾個機制

- 惰性初始化：沒有被測試用到的非自動 fixture 不會被建立。上面第三個測試沒要求 `recipient`，所以不會產生名稱，也不會呼叫刪除 API。
- 依賴與順序：`recipient` 依賴 `page`，所以 `page` 先建立、後拆除；`recipient` 的 teardown 執行時頁面與 request 仍然可用。這是用 `beforeEach` 與 `afterEach` 不容易保證的。
- 自動 fixture：加上 `{ auto: true }` 的 fixture 對每個測試都會執行。`pageErrors` 在每個測試結束時確認頁面沒有未捕捉的例外，不必每個測試重寫。
- teardown 一定會執行：即使測試失敗，`use` 之後的程式碼仍會跑，所以清理不會因為測試紅燈而漏掉。
- fixture 的 setup 與 teardown 都算在測試逾時內；慢的 fixture 可以用 `{ timeout: 60_000 }` 給它自己的逾時。

fixture 還有幾種常用變化：`{ scope: 'worker' }` 讓 fixture 每個 worker 程序只建立一次（適合昂貴的帳號建立，下一章會用到）；`{ option: true }` 讓 fixture 變成可在設定檔每個 project 設定的選項；`mergeTests` 把來自不同檔案或套件的 `test` 合併；`{ box: true }` 在 UI 模式、trace 與報告中把這個 fixture 的步驟收合起來，降低雜訊。

## Page Object：封裝「怎麼操作」，不取代 fixture

Page Object Model（頁面物件模型）是把一頁的元素定位與操作包成類別，測試只呼叫「加入購物車」，而不直接寫 locator。前面的 `CheckoutPage` 就是。官方文件談 fixture 與 page object 的關係時說得很清楚：兩者不是競爭，fixture 負責把 page object 建好、注入測試並處理清理，page object 負責描述一頁能做什麼。

該不該用 page object，視頁面複雜度而定：

- 值得用：同一頁被很多測試操作（結帳頁、後台表格），元素定位與動作的組合重複出現；改版時你希望只改一處。
- 不必用：只有一兩個測試碰到的頁面。直接寫 locator 更直白，多一層封裝只是閱讀時多跳一次檔案。
- 不要把斷言藏在 page object 裡：像 `shop.verifyOrderSuccess()` 這種方法讓測試失敗時看不出期待是什麼。page object 可以回傳 locator（如 `shop.result`），讓測試自己 `expect(shop.result).toHaveText(...)`，斷言留在測試中。
- 避免巨大的 God Object：一個類別包整個網站，最後比選擇器還難維護。按頁面或元件拆。

和 `beforeEach` 比較，fixture 的好處有幾項：setup 與 teardown 寫在一起；可跨檔案重用；只有被用到時才會執行；彼此可以依賴；測試可以自由組合。`beforeEach` 仍然適合「這個檔案裡每個測試都要做、且只有這個檔案要做」的單純動作。

## 錯、勉強、正確：清理測試資料

```ts 錯：靠最後一行清理
test('訂單', async ({ page }) => {
  // ... 操作與斷言 ...
  await expect(page.getByRole('status')).toContainText('已建立');
  await page.request.delete('/api/orders?name=王小明'); // 前面任何一行失敗，這行就不會執行
});
```

```ts 勉強：afterEach 用共用變數
let recipient = '';
test.beforeEach(() => { recipient = `王小明-${Date.now()}`; }); // 平行時 Date.now() 可能重複
test.afterEach(async ({ page }) => {
  await page.request.delete(`/api/orders?name=${encodeURIComponent(recipient)}`);
});
```

```ts 正確：fixture 負責產生與清理
test('訂單', async ({ shop, recipient }) => {
  // 用 recipient 建立訂單；清理由 fixture 的 teardown 保證執行
});
```

第一種寫法在測試失敗時漏掉清理，殘留資料影響下一次執行。第二種依賴模組層級的可變變數，平行與重試時容易串用；`Date.now()` 在同一毫秒內可能重複。第三種的資料名稱獨一無二（隨機後綴），清理在 teardown，兩個問題一起解決。

# 登入重用與測試資料

幾乎每個測試都要先登入。每個測試都走一次登入畫面，既慢又讓登入流程的任何問題擴散成整份報告全紅。這一章講怎麼用 setup project 只登入一次，以及測試資料該怎麼準備、隔離與清理。

## storageState：登入一次，各測試重用

瀏覽器的登入狀態主要是 cookie 與 localStorage。Playwright 能把一個 browser context 的狀態存成 JSON 檔（`storageState`），之後建立新 context 時載入，就等同已登入。官方文件推薦的做法是設一個 setup project：它專門做登入並存檔，其他 project 用 `dependencies` 宣告要先等它跑完。

```ts tests/auth.setup.ts
import fs from 'node:fs';
import path from 'node:path';
import { test as setup, expect } from '@playwright/test';

const authFile = path.join(__dirname, '../playwright/.auth/amy.json');

setup('以 amy 登入並儲存登入狀態', async ({ page }) => {
  // 示範帳密；實際專案請放環境變數或 CI secrets，不要提交進版控
  const email = process.env.E2E_EMAIL ?? 'amy@example.com';
  const password = process.env.E2E_PASSWORD ?? 'coffee-2027';

  await page.goto('/');
  await page.getByLabel('電子郵件').fill(email);
  await page.getByLabel('密碼').fill(password);
  await page.getByRole('button', { name: '登入' }).click();

  // 等到登入完成的畫面證據，再存狀態；太早存會存到沒有 cookie 的狀態
  await expect(page.getByText(`登入身分：${email}`)).toBeVisible();

  fs.mkdirSync(path.dirname(authFile), { recursive: true });
  await page.context().storageState({ path: authFile });
});
```

設定檔裡，setup project 用 `testMatch` 只挑 `*.setup.ts`；瀏覽器 project 用 `storageState` 載入存好的檔案，並以 `dependencies: ['setup']` 確保登入先完成：

```ts playwright.config.ts（projects 片段，完整檔見設定檔一章）
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/amy.json' },
    dependencies: ['setup'],
  },
],
```

這樣一來，`checkout.spec.ts` 裡完全看不到登入步驟，測試一開始就是已登入的 context。`playwright/.auth` 必須加進 `.gitignore`，因為檔案內含 session cookie，等同登入憑證，不能提交。

## 解析：它存了什麼、不存什麼

- 存的是 cookie 與 localStorage。官方文件另指出，若應用把登入狀態放在 IndexedDB（例如 Firebase Authentication），要用 `storageState({ path, indexedDB: true })` 才會存。
- sessionStorage 沒有對應 API，需要時得自己用腳本存取並以 `context.addInitScript` 還原；官方文件有範例，這裡不重複。
- 狀態檔有時效。伺服器端 session 過期，這個檔案就失效；setup project 每次執行都重新登入，所以每次完整執行都是新的狀態。
- 登入畫面本身仍需要被測。把「登入流程」留給少數專門的測試，其餘測試用已登入狀態，才是合理的分工。

## 未登入、多角色與 API 登入

要測未登入的畫面，單一檔案或單一 `describe` 可以覆寫 `storageState`：

```ts tests/login.spec.ts
import { test, expect } from '@playwright/test';

// 這個檔案要從未登入開始，覆寫 project 層級的 storageState
test.use({ storageState: { cookies: [], origins: [] } });

test('未登入時顯示登入表單', async ({ page }) => {
  await page.goto('/');
  await expect(page.getByRole('heading', { name: '登入' })).toBeVisible();
  await expect(page.getByRole('button', { name: '加入購物車' })).toHaveCount(0);
});

test('密碼錯誤時顯示錯誤訊息', async ({ page }) => {
  await page.goto('/');
  await page.getByLabel('電子郵件').fill('amy@example.com');
  await page.getByLabel('密碼').fill('wrong-password');
  await page.getByRole('button', { name: '登入' }).click();

  await expect(page.getByRole('alert')).toHaveText('帳號或密碼錯誤');
});

test('登入成功後看到商品列表', async ({ page }) => {
  await page.goto('/');
  await page.getByLabel('電子郵件').fill('amy@example.com');
  await page.getByLabel('密碼').fill('coffee-2027');
  await page.getByRole('button', { name: '登入' }).click();

  await expect(page.getByText('登入身分：amy@example.com')).toBeVisible();
  await expect(page.getByRole('heading', { name: '衣索比亞 淺焙' })).toBeVisible();
});
```

多種角色（例如管理員與一般會員）的做法是在 setup 裡各存一個檔案（`admin.json`、`user.json`），再用 `test.use({ storageState: ... })` 依檔案或 `describe` 切換。要在同一個測試裡同時扮演兩種角色，就各自用 `browser.newContext({ storageState })` 建立獨立的 context，必要時包成 `adminPage`、`userPage` 這類 fixture。

如果你的應用有登入 API，setup 可以改用 `request.post(...)` 登入，再用 `request.storageState({ path })` 存檔，省掉走畫面的時間。登入畫面仍要有人測，所以通常是「UI 登入留給專門測試、其他走 API」。

## worker-scoped：每個 worker 一個帳號

共用一個帳號有個前提：測試不會改變彼此衝突的伺服器狀態。如果測試會改動帳號的設定、購物車、餘額，兩個平行 worker 就會互相干擾。官方文件的解法是用 worker-scoped fixture，每個 worker 程序各登入一個獨立帳號，並覆寫內建的 `storageState`。概念上的骨架是：

```ts tests/worker-auth.ts（骨架，帳號配置依你的後端而定）
import fs from 'node:fs';
import path from 'node:path';
import { test as baseTest, expect } from '@playwright/test';

export * from '@playwright/test';

export const test = baseTest.extend<{}, { workerStorageState: string }>({
  // 讓每個測試的 context 使用該 worker 專屬的登入狀態
  storageState: ({ workerStorageState }, use) => use(workerStorageState),

  workerStorageState: [
    async ({ browser }, use) => {
      const id = test.info().parallelIndex;
      const fileName = path.resolve(test.info().project.outputDir, `.auth/${id}.json`);

      if (fs.existsSync(fileName)) {
        await use(fileName); // 同一個 worker 已登入過，直接重用
        return;
      }

      // 在乾淨環境登入：不要帶入 project 層級的 storageState
      const page = await browser.newPage({ storageState: undefined });
      // ... 依 id 取得一個專屬帳號並登入（略，視你的後端而定）...
      fs.mkdirSync(path.dirname(fileName), { recursive: true });
      await page.context().storageState({ path: fileName });
      await page.close();
      await use(fileName);
    },
    { scope: 'worker' },
  ],
});
```

小店只有一個帳號，且測試用「每個測試唯一收件人」的方式隔離資料，所以不需要這一層；它是帳號級別狀態互相衝突時才要付出的複雜度。

## 測試資料策略

登入只解決「我是誰」，另一半是「頁面上有什麼資料」。E2E 的資料問題，可以用下面的順序思考：

- 先讓測試自己建立自己需要的資料，並用唯一識別（隨機後綴）避免撞名。小店的 `recipient` fixture 就是這個做法。
- 能用 API 準備的就用 API 準備。為了測「結帳」，不必先用畫面一步步建出商品、帳號、地址；呼叫 API 或直接寫入測試資料庫快得多，也讓失敗只指向真正想測的步驟。
- 測試之間不要有順序依賴：第二個測試不能假設第一個測試已經建立了某筆資料。Playwright 預設會平行跑不同檔案，順序依賴一定會在某天爆發。
- 清理放在 fixture 的 teardown，不放在測試最後一行（前面已示範原因）。
- 共用環境時，不要斷言「全域數量」，例如「訂單總數是 5」，因為別的測試或別的人也在寫入。斷言自己建立的那一筆。
- 外部第三方（金流、寄信）不要真的呼叫。下一章用網路攔截處理。

{% note warning %}
**E2E 的「隔離」不是免費的**
最徹底的隔離是每個測試一個全新的資料庫，代價是啟動時間。多數團隊折衷為：共用一個測試環境，用唯一資料名稱與 teardown 清理來隔離。選擇的依據是「資料互相衝突時失敗的代價」與「建立隔離環境的時間」。
{% endnote %}

# 網路攔截與外部依賴

E2E 要真的走前端與後端，但不是所有東西都該真的走：第三方金流、寄信服務、會讓測試變慢的外部 API，都不該在每次測試時真的呼叫。Playwright 的網路攔截（`page.route`）可以在瀏覽器發出請求時介入，決定要放行、改寫、替換還是直接中斷。這一章用小店示範三種介入方式，並討論什麼該 mock、什麼不該。

## route.fulfill：替換回應

最直接的用法是讓特定請求不要真的送出去，而是由測試回覆一個假的回應。下面測試模擬訂單 API 失敗，驗證前端會顯示錯誤、保留購物車、並讓按鈕恢復可用：

```ts tests/network.spec.ts
import { test, expect } from './fixtures';

test.describe('網路攔截', () => {
  test('訂單 API 回 500 時顯示錯誤並保留購物車', async ({ shop, page, recipient }) => {
    // route 一定要在觸發請求之前註冊
    await page.route('**/api/orders', (route) => {
      // 只攔 POST；其他方法（例如 GET 查詢）照常放行
      if (route.request().method() !== 'POST') return route.continue();
      return route.fulfill({ status: 500, json: { error: 'server down' } });
    });

    await shop.goto();
    await shop.addToCart('巴西 深焙');
    await shop.fillShipping(recipient, '高雄市前金區中正四路 211 號');
    await shop.placeOrder();

    await expect(shop.error).toHaveText('訂單送出失敗，請稍後再試');
    await expect(shop.cartCount).toHaveText('1'); // 購物車沒有被清掉
    await expect(shop.submit).toBeEnabled();      // 按鈕恢復可用
  });

  test('商品 API 失敗時顯示載入失敗', async ({ page }) => {
    await page.route('**/api/products', (route) => route.fulfill({ status: 500 }));

    await page.goto('/');
    await expect(page.getByText('商品載入失敗')).toBeVisible();
  });
});
```

URL 樣式預設是 glob：`**` 可以跨越路徑分隔，`*` 不行；glob 要比對完整的 URL。因此 `**/api/orders` 不會比對到帶查詢字串的 `/api/orders?name=...`；想要更複雜的比對，官方建議改用正規表示式。`route.fulfill` 的 `json` 選項會自動序列化並設定 content-type。

## route.fetch：取回真實回應再改寫

有時你不想整個替換，只想在真實資料上加一筆「邊角案例」。`route.fetch()` 會真的發出請求、取回回應，你改完再用 `route.fulfill({ response, json })` 交還給頁面。這很適合驗證「商品列表最前面多了一檔商品，結帳流程仍然買對東西」：

```ts tests/network.spec.ts（續）
test('商品列表前面多了一檔限量商品，結帳仍買到指定商品', async ({ shop, page, recipient }) => {
  await page.route('**/api/products', async (route) => {
    const response = await route.fetch();
    const products = await response.json();
    products.unshift({ id: 'gesha-limited', name: '限量 藝伎 極淺焙', price: 1200, soldOut: false });
    await route.fulfill({ response, json: products });
  });

  await shop.goto();
  await shop.addToCart('巴西 深焙');

  await expect(shop.cart.getByRole('listitem')).toHaveText(['巴西 深焙 × 1']);
  await expect(shop.cartTotal).toHaveText('NT$ 320');
});
```

這個測試的商品資料是改寫真實回應得來的，所以欄位結構與後端一致；憑空手寫的假資料則要自己確保欄位完整，否則前端會因為缺欄位而出現與真實環境無關的錯誤。

## route.abort 與 route.continue：中斷與微調

```ts 阻擋不需要的資源、移除標頭
// 不載入圖片，加快頁面
await page.route('**/*.{png,jpg,jpeg}', (route) => route.abort());

// 依資源型別決定
await page.route('**/*', (route) =>
  route.request().resourceType() === 'image' ? route.abort() : route.continue(),
);

// 放行請求，但改掉標頭
await page.route('**/api/**', async (route) => {
  const headers = { ...route.request().headers(), 'x-e2e': '1' };
  await route.continue({ headers });
});
```

`route.abort()` 讓請求失敗，用來測「離線」「圖片載入失敗」這類情境；`route.continue()` 放行並可以覆寫標頭或請求內容。`cookie` 標頭不能用這個方式覆寫，會以瀏覽器的 cookie 儲存為準（官方文件的說明）。

## 等待網路事件：先建立 Promise，再觸發動作

測試有時要驗證「某個請求確實送出了」或讀取回應內容。`page.waitForResponse` 與 `page.waitForRequest` 要在動作**之前**建立 Promise，之後才觸發動作，再 `await`；順序反過來，回應可能在你開始等之前就已經過去了：

```ts tests/network.spec.ts（續）
test('送出訂單的請求內容與回應狀態', async ({ shop, page, recipient }) => {
  await shop.goto();
  await shop.addToCart('衣索比亞 淺焙');
  await shop.addToCart('衣索比亞 淺焙');
  await shop.fillShipping(recipient, '台中市西區公益路 100 號', '貨到付款');

  // 先建立等待，再觸發動作
  const orderResponse = page.waitForResponse(
    (response) =>
      response.url().endsWith('/api/orders') && response.request().method() === 'POST',
  );
  await shop.placeOrder();
  const response = await orderResponse;

  expect(response.status()).toBe(201);
  expect(await response.json()).toMatchObject({ total: 900 });

  const body = response.request().postDataJSON();
  expect(body).toMatchObject({
    name: recipient,
    payment: 'cod',
    items: [{ id: 'eth-light', qty: 2 }],
  });
});
```

`waitForResponse` 的錯誤用法是：先 `await shop.placeOrder()`，再 `await page.waitForResponse(...)`。如果回應在兩行之間已經抵達，第二行會一直等到逾時。這是 E2E 裡最常見的競態之一，正確寫法就是上面的順序。

## 該 mock 什麼、不該 mock 什麼

- 該 mock：你不擁有、不穩定或昂貴的第三方（金流、地圖、寄信、分析追蹤）；很難製造的情境（伺服器 500、逾時、極端資料）。官方 best practices 的立場是不要測第三方依賴，只測你能控制的部分。
- 不該 mock：你自己的核心後端。如果每個 API 都被 mock，測的只是前端對假資料的反應，E2E 的價值（前後端整合是否真的通）就消失了。折衷是：關鍵旅程（結帳）走真實後端，邊角案例（失敗、空資料）用 mock。
- 錄製重播：`page.routeFromHAR()` 可以把真實流量錄成 HAR 檔後重播，適合依賴外部 API 又希望可重現的情境。比對是依 URL 與 HTTP 方法嚴格進行，POST 還要比對內容。HAR 會過期，要定期更新，並注意檔案內含的敏感資料。
- WebSocket：`page.routeWebSocket()` 可以攔截與改寫 WebSocket 訊息。
- Service Worker：如果 `route()` 看起來漏掉了請求，可能是 Service Worker 接手了。官方文件建議用 context 選項 `serviceWorkers: 'block'` 停用它；Mock Service Worker（MSW）自己就是一個 Service Worker，會讓 `route()` 看不到請求。

{% note warning %}
**mock 的回應會悄悄過期**
後端 API 改了欄位，被 mock 的測試仍然全綠，因為它只在跟自己的假資料對話。對策是把 mock 限縮在邊角案例，並讓關鍵旅程至少有一條走真實後端；或用契約測試（contract test）維護前後端的型別一致。
{% endnote %}

# 設定檔、平行與重試

單一測試寫得好，整體仍可能因為設定不當而不穩：worker 數太多拖垮 CI 機器、沒有重試、沒有 trace。這一章把 `playwright.config.ts` 完整寫出來，逐項說明，並討論重試與平行的取捨。

## 完整的 playwright.config.ts

```ts playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

const PORT = 4173;
const baseURL = `http://127.0.0.1:${PORT}`;

export default defineConfig({
  testDir: './tests',
  outputDir: 'test-results',

  // 所有檔案內的測試都可以平行；前提是測試彼此獨立
  fullyParallel: true,
  // CI 上若有人把 test.only 留在程式碼，直接讓流程失敗
  forbidOnly: !!process.env.CI,
  // 本機不重試（失敗就該立刻看到）；CI 重試兩次，用來偵測 flaky
  retries: process.env.CI ? 2 : 0,
  // CI 機器通常核心少，限制 worker 數；本機讓 Playwright 自行決定
  workers: process.env.CI ? 2 : undefined,

  timeout: 30_000, // 單一測試
  expect: { timeout: 5_000 }, // 單一斷言
  globalTimeout: process.env.CI ? 15 * 60_000 : undefined, // 整個執行

  reporter: process.env.CI
    ? [['github'], ['html', { open: 'never' }]]
    : [['list'], ['html', { open: 'never' }]],

  use: {
    baseURL,
    actionTimeout: 10_000, // 單一動作不要卡到整個測試逾時才報錯
    trace: 'on-first-retry', // 第一次重試時收 trace
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },

  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/amy.json' },
      dependencies: ['setup'],
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'], storageState: 'playwright/.auth/amy.json' },
      dependencies: ['setup'],
    },
  ],

  // 測試開始前啟動被測伺服器，結束後關閉
  webServer: {
    command: 'node server.mjs',
    url: baseURL,
    reuseExistingServer: !process.env.CI, // 本機可重用已開的伺服器；CI 一律自己啟動
    timeout: 30_000,
  },
});
```

逐項說明：

- `baseURL`：讓測試裡可以寫 `page.goto('/')` 與 `page.request.get('/api/me')`。相對網址會依 `baseURL` 解析，`goto`、`route`、`waitForURL`、`waitForRequest`、`waitForResponse` 都適用。
- `fullyParallel`：預設行為是檔案之間平行、單一檔案內依序執行；開了之後同一檔案的測試也能分給不同 worker。它的前提是測試之間完全獨立，這正是前一章資料策略的價值。
- `forbidOnly`：避免 `test.only` 被提交後 CI 只跑一個測試還顯示綠燈。
- `retries`、`workers`：下一節討論。
- 三層逾時：`timeout`、`expect.timeout`、`actionTimeout`，上一章說明過各自管什麼。`globalTimeout` 是整個執行的上限，超時整個流程失敗但報告仍會產生；官方 CI 文件建議用它而不是只靠 CI 的 job 逾時。
- `reporter`：`list` 在終端機逐行顯示進度；`html` 產生可瀏覽的報告（`open: 'never'` 避免在 CI 或腳本裡自動開瀏覽器）；`github` 在 GitHub Actions 上會把錯誤標在 PR 的對應位置。
- `use.trace`、`screenshot`、`video`：failure 時留下的證據，下一章講怎麼用。`trace` 的值可以是 `off`、`on`、`retain-on-failure`、`on-first-retry`、`on-all-retries` 等；`on-first-retry` 的意思是平常不錄，失敗後重試的那一次才錄，兼顧效能與證據。
- `projects`：同一份測試在多個設定下各跑一遍，常見用途是多瀏覽器、多裝置、不同登入角色；`dependencies` 定義執行順序。
- `webServer`：`command` 啟動伺服器、`url` 做就緒檢查（回應成功才開始測試）、`reuseExistingServer` 決定本機是否重用已開的伺服器、`timeout` 是等待啟動的上限。官方文件另有 `name`、`env`、`cwd`、`stdout`、`stderr`、`gracefulShutdown` 等選項，也支援以陣列同時啟動多個伺服器；1.66 的 release notes 提到 `testProject.webServer`，讓伺服器只在所屬 project 被選中時才啟動。

## 平行與 workers

Playwright Test 的每個 worker 是獨立的作業系統程序，各自有自己的瀏覽器。預設情況下不同檔案會分配給不同 worker 同時跑；開啟 `fullyParallel` 後，同一檔案的測試也會被分配出去。worker 數預設依機器 CPU 決定，具體公式以官方文件為準；可用 `--workers=4` 或設定檔的 `workers` 覆寫，`--workers=1` 則等於停用平行。

CI 上通常要限制 worker 數，因為 CI 機器核心少，worker 太多會讓每個測試都變慢，進而觸發逾時，這是 flaky 的一個常被忽略的來源：測試本身沒錯，只是機器被餓死了。

如果少數檔案之間確實有順序依賴，可以局部宣告：

```ts 局部控制平行與序列
import { test } from '@playwright/test';

// 這個檔案內的測試依序執行；前一個失敗，後面的略過；有重試時整組一起重試
test.describe.configure({ mode: 'serial' });
```

`serial` 是最後手段。它把獨立性的缺陷包起來但沒有解決，而且一個失敗會讓整組跳過，讓診斷更困難。更好的做法是把有依賴的步驟合併成一個測試，或讓每個測試自己準備資料。

要把整份測試分散到多台機器，用 `--shard`：

```bash 分片
npx playwright test --shard=1/3
npx playwright test --shard=2/3
npx playwright test --shard=3/3
```

分片之後各台機器產生各自的報告，如何合併報告以官方 sharding 文件為準。

## 重試：緩解，不是修復

重試（retries）預設關閉。開啟後，失敗的測試會被重跑，結果分三類：

- passed：第一次就通過。
- flaky：第一次失敗，重試後通過。
- failed：第一次與所有重試都失敗。

報告會把 flaky 單獨標出來，這是重試最重要的價值：不是讓綠燈變多，而是把「偶發失敗」從「通過」中分離出來，讓你有名單可以追。實務做法：

- CI 設定 `retries: 2` 讓流程不被偶發事件擋住，但把 flaky 數量當成指標追蹤；有 flaky 的測試要開票處理，不是放著。
- 本機設 0，讓你在開發時立刻看到失敗。
- 有狀態殘留的測試，可以用 `testInfo.retry` 判斷目前是第幾次重試，在重試前清理伺服器端狀態。
- 每次失敗，Playwright 會丟棄該 worker 與它的瀏覽器，啟動新的 worker 繼續；`beforeAll` 之類的 hook 會在新 worker 重新執行，所以不要在 `beforeAll` 裡存放會被重試弄亂的狀態。
- 重試的排程策略可以選：預設 `immediate`（重試排在剩下的測試之前）、`deferred`（重試排到佇列最後，可與其他測試並行）、`isolated`（所有測試跑完後，重試逐一執行）。1.66 的 release notes 提到 `retryStrategy: 'deferred'` 以及可依錯誤訊息比對的重試規則；實際欄位以該版官方文件為準。

{% note danger %}
**不要用重試掩蓋 flaky**
`retries: 5` 能讓報告全綠，但每個 flaky 測試的成本是 CI 時間，更大的成本是團隊逐漸不再相信紅燈。把重試次數控制在 1～2 次，把 flaky 當成 bug 追。
{% endnote %}

## flaky 的成因與對策

把前面各章的重點彙整成一份清單：

- 固定時間等待：改用 locator 動作的 auto-wait 與 web-first 斷言。
- 一次性讀取：改用會重試的斷言；真的要等 API，用 `expect.poll`。
- 脆弱的選擇器：改用 `getByRole`、`getByLabel` 與名稱縮小範圍。
- 競態：事件的等待要在動作之前建立（`waitForResponse`）。
- 共用資料與順序依賴：唯一資料名稱加 fixture teardown；不假設其他測試的執行順序。
- 機器資源不足：限制 CI 的 `workers`、不要在同一台機器開太多瀏覽器。
- 時間、隨機與地區相關的輸出：固定測試用的 `locale`、`timezoneId`，需要時 mock 隨機來源（兩個選項的名稱見官方的 test options 文件）。
- 動畫與過場：actionability 會等元素穩定；若有持續動畫，考慮在測試環境停用動畫（例如用 CSS 或 `prefers-reduced-motion` 讓應用降低動畫）。
- 第三方不穩：用 `route` 隔離。

# 在 GitHub Actions 執行

測試在本機能跑、在 CI 不能跑，等於沒有測試。這一章給一份完整的 workflow，逐段說明，並提醒 CI 與本機最常見的差異。

## 完整的 workflow

```yaml .github/workflows/e2e.yml
name: E2E

on:
  push:
    branches: [main]
  pull_request:

# 同一個分支有新的推送時，取消舊的執行
concurrency:
  group: e2e-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: lts/*
          cache: npm

      - name: 安裝相依套件
        run: npm ci

      - name: 型別檢查
        run: npm run typecheck

      - name: 安裝 Playwright 瀏覽器與系統相依套件
        run: npx playwright install --with-deps chromium firefox

      - name: 執行 E2E
        run: npx playwright test

      # 失敗時最需要證據，所以用 !cancelled() 而不是預設的 success()
      - name: 上傳 HTML 報告
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v5
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 14

      - name: 上傳測試結果（含 trace、截圖、影片）
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v5
        with:
          name: test-results
          path: test-results/
          retention-days: 7
```

這份 workflow 以官方 CI 介紹的範例為底，加上 `npm ci` 快取、型別檢查、只安裝需要的瀏覽器、並發控制與第二個 artifact。逐段說明：

- `npm ci` 依 lockfile 安裝，結果可重現；請把 `package-lock.json` 提交進版控。
- `npx playwright install --with-deps chromium firefox`：下載瀏覽器，`--with-deps` 同時安裝 Linux 上瀏覽器需要的系統套件。只列你的 projects 用到的瀏覽器，能縮短安裝時間；官方 best practices 也建議只安裝需要的瀏覽器，並優先在 Linux 上跑 CI。
- `if: ${{ !cancelled() }}`：預設的 step 在前一步失敗時會被略過，但測試失敗時正是最需要報告的時候。官方範例也是這個寫法。
- 兩個 artifact：`playwright-report` 是 HTML 報告；`test-results` 含 trace、截圖、影片等原始證據。
- `timeout-minutes` 是 GitHub 層級的保險；`globalTimeout` 是 Playwright 層級的上限，超過時報告仍會產生，兩者互補。
- 在 GitHub Actions 上，環境變數 `CI` 會被設為 `true`，所以設定檔裡的 `process.env.CI` 條件（重試、worker、`forbidOnly`、`reuseExistingServer`）自動生效。

## CI 與本機常見的差異

- 機器規格不同：CI 通常核心少、記憶體小，測試變慢；對策是限制 workers，並讓逾時留有餘裕。
- 沒有顯示器：CI 預設以 headless 模式跑，本機若用 `--headed` 看到的行為可能略有差異；排查時以 trace 為準。
- 時區與語系：CI 機器常是 UTC 與英文環境，與你的筆電不同。測試涉及日期、金額格式時，在設定檔固定 `locale` 與 `timezoneId`。
- 環境變數與機密：帳密放 GitHub 的 secrets，用 `env:` 傳給步驟，不要寫進 workflow 或版控。
- 瀏覽器版本：Playwright 的 `@playwright/test` 版本會決定它下載的瀏覽器版本，用固定版本加 lockfile，才不會某天瀏覽器被升級而測試行為變了。

## 分片與重用

測試變多後，可以用 matrix 把一份測試切成幾份並行：

```yaml 分片的 matrix 概念（片段）
    strategy:
      fail-fast: false
      matrix:
        shard: [1, 2, 3]
    steps:
      # ... 同前 ...
      - run: npx playwright test --shard=${{ matrix.shard }}/3
```

分片後每個 job 各有一份報告，artifact 名稱要帶上分片編號避免互相覆蓋；若要合併成單一報告，需要搭配 blob reporter，做法以官方 sharding 文件為準。對一個十分鐘內跑完的小專案，分片的複雜度不值得；當 E2E 超過十到十五分鐘，才開始考慮。

# E2E 與單元、元件測試的分工

前面八成都在講怎麼把 E2E 寫穩，這一章退一步問：哪些東西該用 E2E 測？答案決定你的測試集長什麼樣子，也決定 CI 要等多久。

## 各層各負責什麼

- 單元測試：純函式與商業邏輯，例如「購物車合計」「優惠計算」。速度是毫秒級、失敗時直接指到那個函式，數量最多。工具鏈與設定見 {% post_link vite-8-vitest-4-toolchain Vite 與 Vitest 工具鏈 %}。
- 元件測試：單一元件在隔離環境的渲染與互動，包含框架特有的行為。以 Angular 為例，`TestBed` 的寫法見 {% post_link angular-22-production Angular 22 專業實務 %}；React 等框架有各自的元件測試工具。
- E2E 測試：真實瀏覽器、真實前後端，驗證「整條路徑通了」，例如「登入、加購物車、結帳、看到訂單」。它擅長抓整合問題：API 欄位改名、cookie 設定、跨頁面的狀態、真實瀏覽器行為。

比例上通常是「很多單元、較少元件、很少 E2E」。原因不是 E2E 不重要，而是它的成本：慢（要啟動瀏覽器與伺服器）、失敗訊息遠離根因（一條紅燈背後可能是前端、後端、資料、環境任何一個）、維護成本高（畫面一改就要修）。每多一條 E2E，就是 CI 時間與維護負擔。

## 什麼該寫成 E2E

- 營收與信任關鍵的旅程：登入、結帳、付款、註冊。這些壞了，使用者直接受影響。
- 跨系統整合：前端、後端、資料庫與第三方（用 mock 隔離）之間的接縫。
- 瀏覽器相關的行為：cookie、導覽、檔案上傳下載、多分頁，單元測試無法覆蓋。
- 曾經上線事故的回歸：先寫一條重現事故的 E2E，修好後留著。

## 什麼不該寫成 E2E

- 每一種表單驗證訊息：用元件測試或單元測試，每個案例毫秒級。小店的「請填寫收件人」「請填寫地址」這類驗證，E2E 只需覆蓋一條代表性路徑。
- 純邏輯的邊界值：金額四捨五入、優惠疊加。單元測試更快、更精準。
- 視覺細節：除非有針對性的視覺回歸測試，否則不要用 E2E 斷言顏色與間距。
- 第三方服務本身的行為：你測不了也不該測。

一個實用的判斷式：如果這個行為壞掉時，用單元或元件測試就能抓到，就不需要 E2E；只有「接縫」與「整條旅程」才值得。

{% note info %}
**E2E 數量失控的徵兆**
CI 超過二十分鐘、每週都有人按 Re-run、改一個按鈕文案要修十個測試。這三個徵兆任一個出現，先檢查有多少 E2E 其實在驗證單元層就能覆蓋的東西，把它們下放。
{% endnote %}

# 失敗時怎麼排查

測試一定會失敗，差別在於能不能在五分鐘內找出原因。Playwright 的除錯工具設計成「失敗後也能還原現場」：trace viewer 把每一步的 DOM、網路、Console 都錄下來。這一章給出一條固定的排查路徑，從終端機的錯誤訊息，到 CI 的報告與 trace，再到本機重現。

## 先讀錯誤訊息

錯誤訊息通常已經告訴你屬於哪一類：

- strict mode violation：locator 同時符合多個元素，回到 locator 章，縮小範圍。
- Timeout waiting for `expect(...)`：斷言在期限內沒成立。看訊息裡的「Expected」與「Received」，判斷是選錯元素、資料不對、還是真的太慢。
- Test timeout of 30000ms exceeded：整個測試太久。看是卡在哪一步。
- locator 動作逾時並附帶 call log：log 會列出它在等什麼（元素不可見、不穩定、被遮住、未啟用）。這份 log 就是 actionability 檢查的實況紀錄。

## Trace Viewer：失敗現場的錄影

trace 把測試的每一個動作連同當時的 DOM 快照、網路請求、Console 訊息與原始碼位置錄下來。設定檔的 `use.trace` 決定何時錄：

- `on-first-retry`：失敗後第一次重試才錄，平時零成本。本篇設定檔採用它。
- `retain-on-failure`：每個測試都錄，但通過的會丟掉；適合想要「每次失敗都有 trace」，且能接受錄製成本的專案。
- `on`：每個測試都錄，官方文件指出對效能影響大，不建議長期使用。
- `off`：不錄。

另外還有 `on-all-retries`、`retain-on-first-failure` 等值，完整清單以官方 test options 文件為準。

本機想強制錄一次：

```bash 本機錄 trace 並開報告
npx playwright test --trace on
npx playwright show-report
```

在 HTML 報告裡點該測試，會看到 trace 的連結。也可以直接開 trace 檔：

```bash 開啟 trace 檔
npx playwright show-trace path/to/trace.zip
```

CI 的流程：從 GitHub Actions 的 Artifacts 下載 `test-results`（或報告），找到失敗測試資料夾裡的 `trace.zip`，用上面的指令開，或拖進 trace.playwright.dev。官方文件指出這個網站完全在你的瀏覽器裡執行，不會把檔案傳到外部伺服器。

trace viewer 主要看這幾個地方：

- Actions 清單：每個動作用了哪個 locator、花多久；滑過去時，DOM 快照會跟著變。
- Before、Action、After 快照：動作前、動作當下（會標出點擊位置）、動作後的畫面，可以直接在快照上用瀏覽器 DevTools 檢視元素。
- Call 與 Log：該動作的細節與內部步驟，例如它在等元素可見、穩定、可用的過程；「被什麼遮住」這類訊息出現在這裡。
- Errors：失敗訊息與在時間軸上的紅色標記。
- Console 與 Network：每一步前後瀏覽器 Console 的輸出，與請求的標頭、內容；很適合找「前端沒報錯但後端回 500」這類問題。
- Source：被選取的動作對應的程式碼行。

## 排查路徑

{% mermaid graph LR %}
A["CI 紅燈"] --> B["讀錯誤訊息<br/>判斷類別"]
B --> C["下載 artifact<br/>開 trace.zip"]
C --> D{"最後一個動作<br/>的快照是什麼？"}
D -- "元素不對／找不到" --> E["改 locator<br/>或補等待條件"]
D -- "畫面對、資料不對" --> F["看 Network 與<br/>Console"]
D -- "畫面載入不完整" --> G["看機器資源<br/>與逾時設定"]
E --> H["本機重現<br/>--repeat-each"]
F --> H
G --> H
classDef start fill:#fde2e2,stroke:#b00020,color:#000;
classDef end1 fill:#e0f2e9,stroke:#1b7f3b,color:#000;
class A start;
class H end1;
{% endmermaid %}

具體步驟：

1. 讀錯誤類別，決定先看哪裡。
2. 開 trace，找到出錯的那個動作，看它的 Before 與 After 快照。畫面上有沒有預期的元素？是不是被別的東西蓋住？
3. 看該步驟附近的 Network：請求有沒有送？回應是什麼？狀態碼、內容與預期一致嗎？
4. 看 Console：有沒有 JavaScript 例外或警告？
5. 判斷屬於哪種成因（選擇器、等待、資料、環境），套用前面章節的對策。
6. 回到本機重現，修好後連續跑多次確認穩定。

## Screenshots 與 video

`screenshot: 'only-on-failure'` 在測試失敗時留下最後畫面；`video: 'retain-on-failure'` 錄影但只保留失敗的測試。它們比 trace 輕量，也容易分享給不熟悉 Playwright 的人（直接看圖片或影片）；但 trace 能互動、能看網路與 Console，排查能力遠勝於單純的影片。官方 best practices 的建議是：本機用 VS Code 擴充或 `--debug`，CI 以 trace viewer 為主，不要只靠影片與截圖。

## 本機除錯與重現

```bash 常用的除錯指令
# 執行單一檔案、單一專案
npx playwright test tests/checkout.spec.ts --project=chromium

# 依測試標題篩選
npx playwright test -g "加入兩項商品"

# 開啟 Inspector，逐步執行（也會取消預設逾時）
npx playwright test tests/checkout.spec.ts:10 --debug

# UI 模式：可以看時間軸、挑選測試、重跑與查看 trace
npx playwright test --ui

# 顯示瀏覽器視窗
npx playwright test --headed

# 只重跑上次失敗的測試
npx playwright test --last-failed
```

要在某一行暫停觀察，可以在測試裡放 `await page.pause()`，搭配 `--debug` 執行；這是 `waitForTimeout` 的正確替代品：它是給人用的暫停，不是給機器用的睡眠。要判斷一個測試是否真的穩定，在本機重複執行多次（Playwright 提供 `--repeat-each` 這類選項，具體用法以官方 CLI 文件為準），在有負載的情況下跑，比跑一次綠燈更有說服力。

{% note success %}
**排查的原則**
先看證據、再下結論。很多「flaky」其實只是邏輯上的小問題在特定時序下顯現。如果 trace 的快照顯示畫面已經是預期的，但斷言仍失敗，通常是 locator 或預期值寫錯；如果快照顯示畫面還沒到達那一步，才是等待或機器效能的問題。
{% endnote %}

# 版本與瀏覽器支援

## 鎖定版本與內建瀏覽器

本篇鎖定 `@playwright/test` 1.66.0；Playwright 的 release notes（playwright.dev/docs/release-notes）列出的 1.66 內建瀏覽器為 Chromium 160.0.8195.19、Firefox 162.0、WebKit 27.2，並對 Google Chrome 159 與 Microsoft Edge 159 做過測試。Playwright 內建的 WebKit 並不等於使用者手上的 Safari，Safari 專屬的行為仍要視需求另做真機驗證。

## 近期版本變動

與本篇內容有關的近期版本變動，請以該版 release notes 為準：

- 1.65：動作會等待元素不處於 inert 狀態；`failures` reporter；cookie 比對依 RFC 6265；分片執行時若沒有符合的測試，預設視為失敗，除非加上 `--pass-with-no-tests`。
- 1.64：加入 `locator.within()`、`--shuffle`（隨機化測試順序，有助於找出順序依賴）、`testProject.default`。
- 1.63：測試鎖（test locks），讓共用同一鎖名稱的測試不同時執行；`locator.visible()`。
- 1.66：`retries` 可依錯誤訊息比對、`retryStrategy: 'deferred'`、`testProject.webServer`、`testOptions.locateOnlyVisible`；`locator.waitForFunction()` 會等待非同步判斷式、cookie 預設路徑變更。

升級 Playwright 時，先讀 release notes 的 Breaking changes，再升級套件與瀏覽器（`npx playwright install`），最後把整份測試在 CI 跑一次；用固定版本加 lockfile，避免不經意的升級讓測試行為改變。

# 專有名詞中英對照

## 為什麼 E2E 測試會偶發失敗

- 端對端測試（End-to-End testing，E2E）
- 偶發失敗的測試（flaky test）
- 競態條件（race condition）
- 固定時間等待（hard wait／sleep）
- 脆弱的選擇器（brittle selector）

## Locator

- 定位器（locator）
- 惰性求值（lazy evaluation）
- 無障礙名稱（accessible name）
- 角色（role）
- 嚴格模式（strict mode）
- 篩選（filter）
- 測試識別屬性（test id）

## Auto-wait 與 Web-first Assertion

- 可操作性檢查（actionability checks）
- 自動等待（auto-wait）
- 網頁優先斷言（web-first assertion）
- 重試（retry）
- 輪詢（polling）
- 軟斷言（soft assertion）
- 逾時（timeout）

## Fixtures 與 Page Object

- 測試夾具（fixture）
- 依賴注入（dependency injection）
- 頁面物件模型（Page Object Model）
- 設定與拆除（setup／teardown）
- 自動 fixture（automatic fixture）
- 工作程序（worker）

## 登入重用與測試資料

- 儲存狀態（storage state）
- 設定專案（setup project）
- 專案相依（project dependencies）
- 測試隔離（test isolation）
- 測試資料（test data）

## 網路攔截與外部依賴

- 網路攔截（network interception）
- 路由（route）
- 模擬（mock）
- 契約測試（contract test）
- HTTP 封存檔（HAR, HTTP Archive）
- 服務工作者（Service Worker）

## 設定檔、平行與重試

- 專案（project）
- 完全平行（fully parallel）
- 分片（sharding）
- 重試（retries）
- 報告器（reporter）
- 網頁伺服器（web server）

## 在 GitHub Actions 執行

- 持續整合（Continuous Integration，CI）
- 工作流程（workflow）
- 產出物（artifact）
- 矩陣（matrix）

## E2E 與單元、元件測試的分工

- 單元測試（unit test）
- 元件測試（component test）
- 測試金字塔（test pyramid）

## 失敗時怎麼排查

- 追蹤檢視器（Trace Viewer）
- 追蹤檔（trace）
- DOM 快照（DOM snapshot）
- 檢視器（Inspector）
- 螢幕截圖（screenshot）
- 影片錄製（video）
