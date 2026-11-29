---
title: 'Angular 22.2.7 路由：Routes、懶載入、守衛 與 resolve'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - Router
date: 2027-02-01 12:00:00
updated: 2027-02-01 12:00:00
---

![](assets/images/banner/angular.png)

OrderDesk 後台有訂單列表、訂單明細、登入三個畫面；這一篇用 Angular 22.2.7 的 Router 把它們變成「有網址、能上一頁、能分享連結」的路由，再補上懶載入、守衛與 resolve。閱讀順序：為什麼不能用 signal 切畫面 → Routes 與比對規則 → 路由參數與 `withComponentInputBinding` → 巢狀路由 → `loadComponent` 懶載入 → 函式型守衛 → `ResolveFn` → 一次導覽的完整流程 → 怎麼選與常見錯誤 → 版本與名詞。

<!-- more -->

本系列共八篇：{% post_link angular-22-foundations 入門與專案 %} 把框架跑起來；{% post_link angular-22-components 元件與模板 %}、{% post_link angular-22-signals 響應式狀態 %}、{% post_link angular-22-di 依賴注入 %} 是元件、狀態與 DI；本篇是路由；{% post_link angular-22-forms 表單 %}、{% post_link angular-22-http HTTP 入門 %} 各自一篇，{% post_link angular-22-production 專業實務 %} 收尾。本篇寫法全部是函式型 API：`CanActivateFn`、`CanDeactivateFn`、`ResolveFn`，加上 `inject()`、`input()` 與 `@if`／`@for` 控制流程，不寫 `NgModule` 與 `RouterModule.forRoot`；類別守衛只在對照時出現一次。路由上的 `providers` 與守衛裡的 `inject()` 的細節，見 DI 篇；領域型別 `Order` 沿用 {% post_link typescript-7-angular-idioms TypeScript 7 的 Angular 應用篇 %} 的 OrderDesk 模型，這裡只用到其中的欄位。登入頁的表單細節留給表單篇。

{% note warning %}
**版本**
本篇鎖定 Angular 22.2.7，TypeScript 6.0.3（Angular 22 要求的範圍，不是 7.x），RxJS 7.8.2。範例以 22.2.7 的 `ngc` 編譯；文中的網址、DOM、Router 事件與錯誤訊息，對應同一套以 `bootstrapApplication` + `provideRouter` 啟動後讀到的行為。API 是否 deprecated／開發者預覽，以 22.2.7 的 `.d.ts` 為準。chunk 檔名、體積與開發伺服器輸出，以你本機的 `ng build`／`ng serve` 為準。
{% endnote %}

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名檔，路徑以 `src/app/` 為根。元件檔名與類別名採 2025 風格指南，不加 `Component` 後綴（`order-list.ts` 裡是 `OrderList`）。文中的請求紀錄與畫面文字，來自攔截器假後端（三筆固定訂單、每請求延遲 15 毫秒、`ORD-404` 回 404）；訂單 id 用 `ORD-1042` 這類編號（入門／元件篇櫃檯示範的 `A-1001` 是同一產品線的另一份示範資料，不是另一套系統）。`HttpClient` 與攔截器細節見 HTTP 篇。錯誤訊息裡的類別名稱若帶底線前綴，認類別名稱即可。模板的雙花括號插值只出現在程式碼圍欄裡，避免 Hexo 把它吃掉。
{% endnote %}

# 為什麼後台不能用 signal 切畫面

不用 Router、只靠一個 `page` signal 決定顯示哪個畫面，網址不會變、上一頁失效、刷新後狀態消失，連結也無法分享。Router 把「目前網址」當成畫面的唯一來源；下面先看壞掉的寫法，再定 OrderDesk 的目標網址，並把 `provideRouter` 掛進專案骨架。

## 用 signal 切畫面的第一版

後台第一版很常見的寫法，是在根元件放一個 `page` signal，按鈕改 signal，模板用 `@switch` 決定顯示誰。三個畫面都能顯示，功能看起來是對的：

```ts app.wrong.ts
// app.wrong.ts —— 錯：用 signal 模擬路由
import { Component, signal } from '@angular/core';
import { OrderList } from './orders/order-list';
import { OrderDetail } from './orders/order-detail';
import { Login } from './login/login';

@Component({
  selector: 'app-root',
  imports: [OrderList, OrderDetail, Login],
  template: `
    <nav>
      <button (click)="page.set('list')">訂單列表</button>
      <button (click)="page.set('login')">登入</button>
    </nav>
    @switch (page()) {
      @case ('list') {
        <app-order-list (open)="openDetail($event)" />
      }
      @case ('detail') {
        <app-order-detail [orderId]="selectedId()" />
      }
      @case ('login') {
        <app-login />
      }
    }
  `,
})
export class App {
  readonly page = signal<'list' | 'detail' | 'login'>('list');
  readonly selectedId = signal('');

  openDetail(id: string) {
    this.selectedId.set(id);
    this.page.set('detail');
  }
}
```

用一份同構造的最小版本（三個頁面換成一個 `page` signal 與一顆按鈕），分別看啟動後、點「明細」之後、以及模擬 <kbd>F5</kbd>（銷毀應用再重新啟動）之後的網址與畫面：

```text 輸出
初始 網址 / | 明細 目前:list
點「明細」後 網址 / | 明細 目前:detail
模擬 F5（重新啟動）後 網址 / | 明細 目前:list
```

**解析**

- 畫面從 `list` 變成 `detail`，網址卻一直是 `/`。畫面狀態只存在 signal 裡，瀏覽器的網址列完全不知道。
- 模擬 <kbd>F5</kbd> 之後，`page` 回到初始值 `list`：客服正在看的 `ORD-1042` 不見了。畫面狀態是記憶體裡的，重新載入就歸零。

問題都出在「畫面狀態不在網址上」，具體是五件事：

- 瀏覽器網址永遠是 `/`。客服想把 `ORD-1042` 的明細貼給同事，貼不出連結。
- 在明細頁按瀏覽器的上一頁，會直接離開整個後台，不是回到列表，因為整段操作過程沒有新增任何一筆瀏覽歷史。
- 在明細頁按 <kbd>F5</kbd> 重新整理，回到列表，`ORD-1042` 不見了（上面的輸出）。
- 要擋「沒登入不能看明細」，得在每個 `@case` 裡手寫判斷，漏一處就漏一個洞。
- 三個元件全部在 `imports` 裡，打包時全部進同一包，沒有辦法分批載入。

Router 的核心想法是把「現在在哪個畫面」交給網址當唯一來源：網址決定畫面，不是畫面決定網址。元件只負責在網址對應到自己時顯示，所有「分享、上一頁、重新整理、書籤」的行為，因為網址本來就由瀏覽器管理，全部自動成立。

## OrderDesk 的目標網址

最後要得到的路由表長這樣：

{% mermaid graph LR %}
A["/"] -->|"redirectTo"| B["/orders<br/>訂單列表"]
B --> C["/orders/:id<br/>訂單明細"]
D["/login<br/>登入"]
E["任何其他網址 **<br/>找不到頁面"]
classDef guarded fill:#fff4e5,stroke:#e08a00,color:#000;
classDef open fill:#e8f5e9,stroke:#2e7d32,color:#000;
class B,C guarded;
class D,E open;
{% endmermaid %}

橘色是要登入才能進的頁面（`/orders`、`/orders/:id`），綠色是公開頁。後面幾章依序把這張圖變成程式：先把網址對到元件，再決定哪些元件延後載入，再加上守衛與 resolve。

## 專案骨架與 provideRouter

後面所有範例共用的領域型別只取用到的欄位（完整的 `Order` 在 TypeScript 篇）：

```ts orders/order-model.ts
// orders/order-model.ts —— 本篇用到的 OrderDesk 型別（節錄）
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface OrderItem {
  readonly sku: string;
  name: string;
  price: number;
  qty: number;
}

export interface Order {
  readonly id: string;
  status: OrderStatus;
  discount: number;
  items: readonly OrderItem[];
  note?: string;
}
```

訂單 API 與登入狀態各是一個 root service。登入狀態的示範版直接把使用者名稱放在 signal，只存在記憶體：

```ts orders/order.service.ts
// orders/order.service.ts —— OrderDesk 的訂單 API
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import type { Order, OrderStatus } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderService {
  private readonly http = inject(HttpClient);

  list(status?: OrderStatus) {
    return this.http.get<Order[]>('/api/orders', { params: status ? { status } : {} });
  }

  get(id: string) {
    return this.http.get<Order>(`/api/orders/${id}`);
  }
}
```

```ts auth/auth-session.ts
// auth/auth-session.ts —— 示範版：登入狀態只存在記憶體
import { Injectable, computed, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class AuthSession {
  private readonly _user = signal<string | null>(null);

  readonly user = this._user.asReadonly();
  readonly isSignedIn = computed(() => this._user() !== null);

  signIn(email: string) {
    this._user.set(email);
  }

  signOut() {
    this._user.set(null);
  }
}
```

Router 是從 `app.config.ts` 掛進應用程式的，不是 `NgModule`。`withComponentInputBinding()` 讓路由參數、查詢參數與 resolve 資料可以直接綁到元件的 `input()`，後面第二章會細講它的規則：

```ts app.config.ts
// app.config.ts —— 把 Router 與 HttpClient 掛進應用程式
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient } from '@angular/common/http';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    // withComponentInputBinding：讓路由參數、查詢參數、resolve 資料直接變成元件的 input()
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(),
  ],
};
```

根元件只留導覽列與 `<router-outlet />`；`NotFound` 只是一個顯示「找不到頁面」與回列表連結的簡單元件：

```ts app.ts
// app.ts —— 根元件：導覽列 + 出口
import { Component, inject } from '@angular/core';
import { Router, RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';
import { AuthSession } from './auth/auth-session';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  template: `
    <nav>
      <a routerLink="/orders" routerLinkActive="active" ariaCurrentWhenActive="page">訂單列表</a>
      @if (auth.isSignedIn()) {
        <button type="button" (click)="signOut()">登出（{{ auth.user() }}）</button>
      } @else {
        <a routerLink="/login" routerLinkActive="active" ariaCurrentWhenActive="page">登入</a>
      }
    </nav>
    <router-outlet />
  `,
})
export class App {
  protected readonly auth = inject(AuthSession);
  private readonly router = inject(Router);

  signOut() {
    this.auth.signOut();
    this.router.navigateByUrl('/login');
  }
}
```

```ts not-found/not-found.ts
// not-found/not-found.ts —— 找不到頁面
import { Component } from '@angular/core';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-not-found',
  imports: [RouterLink],
  template: `
    <h1>找不到頁面</h1>
    <a routerLink="/orders">回訂單列表</a>
  `,
})
export class NotFound {}
```

**解析**

- `<router-outlet />` 是「網址對到的元件要畫在這裡」的佔位。在 DOM 裡，`<router-outlet>` 是個空標籤，對到的元件（例如 `<app-order-list>`）會成為它的**兄弟節點**，而不是它的子節點；所以寫 CSS 時不要假設元件在 outlet 內。
- `routerLink` 會產生真正的 `<a href>`，所以可以按右鍵開新分頁；`routerLinkActive` 在網址符合時加上 class，`ariaCurrentWhenActive="page"` 讓螢幕閱讀器知道目前頁（只設 class 不會自動設 `aria-current`）。目前在 `/orders` 時，第一個連結的 DOM 是 `href="/orders" class="active" aria-current="page"`。
- 這份骨架第一次啟動（網址 `/`，尚未登入）時，Router 事件與最後的網址是：`/` 先被 `redirectTo` 轉成 `/orders`，守衛發現沒登入，再轉成 `/login?redirect=%2Forders`。一個網址經過兩次轉址，使用者只看到最後一次；這個鏈在守衛一章會再看一次。

# Routes 設定與路由參數

`Routes` 陣列把網址對到元件，順序決定誰先被比對；寫錯時編譯器或執行期會給明確訊息。明細頁用路徑參數拿訂單編號，列表篩選用查詢參數；兩者都建議綁成 `input()`，不要讀 snapshot。章末補巢狀路由與頁面標題。

## Routes 陣列與比對順序

`Routes` 是一個物件陣列，每個物件至少有 `path` 與要顯示的東西。這一版先全部用 `component`（急切載入），之後再改懶載入：

```ts app.routes.ts
// app.routes.ts —— 第一版：全部急切載入，先把網址對起來
import { Routes } from '@angular/router';
import { OrderList } from './orders/order-list';
import { OrderDetail } from './orders/order-detail';
import { Login } from './login/login';
import { NotFound } from './not-found/not-found';

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'orders' },
  { path: 'login', component: Login, title: '登入 | OrderDesk' },
  { path: 'orders', component: OrderList, title: '訂單列表 | OrderDesk' },
  { path: 'orders/:id', component: OrderDetail, title: '訂單明細 | OrderDesk' },
  { path: '**', component: NotFound, title: '找不到頁面 | OrderDesk' },
];
```

Router 的比對規則是「第一個符合的贏，後面不再看」（first-match wins）。這條規則帶出兩個固定該檢查的點：比較具體的路徑要寫在前面，萬用字元 `**` 一定放最後；空路徑 `''` 配 `redirectTo` 時，必須寫 `pathMatch: 'full'`。

把 `**` 擺錯位置的後果很直接：

```ts app.routes.wrong.ts
// app.routes.wrong.ts —— 錯：萬用字元放在中間
export const routes: Routes = [
  { path: 'login', component: Login },
  { path: '**', component: NotFound }, // 「orders」「orders/:id」永遠走不到這行以下
  { path: 'orders', component: OrderList },
  { path: 'orders/:id', component: OrderDetail },
];
```

```text 輸出（對應一份只有 ** 與 orders 兩條的最小路由表）
/orders 畫面: 找不到
```

開 `/orders` 看到的是「找不到」，因為 `**` 先符合了。Router 不會警告你後面還有路由，這類錯只能靠順序自己守。

兩種設定錯誤，Router 的反應不一樣。一種是設定本身不合法，在 Router 建立時（第一次注入 `Router` 的時候）就被驗證出來：

```text 輸出：空路徑 redirect 缺 pathMatch
NG04014: Invalid configuration of route '{path: "", redirectTo: "orders"}': please provide 'pathMatch'. The default value of 'pathMatch' is 'prefix', but often the intent is to use 'full'.
```

這一條的機制：空路徑預設是前綴比對，等於每個網址都「以空字串開頭」，加上 `redirectTo` 就會讓所有網址都被轉走；Router 在驗證設定時就報錯，要求你明確寫 `pathMatch`。錯誤的出口也值得注意：驗證發生在 `Router` 被建立的瞬間，所以整個應用在啟動階段就失敗，不會等到使用者點到那個連結。

另一種是設定合法、但網址對不到任何路由。用一份沒有 `**` 的路由表，導覽到 `/nowhere`：

```text 輸出：沒有萬用字元路由時
navigate rejects: 4002 NG04002: Cannot match any routes. URL Segment: 'nowhere'
事件：NavigationStart → NavigationError
```

沒有 `**` 時，無法比對是一個導覽錯誤（`NavigationError`），`router.navigate` 回傳的 Promise 被 reject，錯誤碼 `NG04002`。這也是為什麼正式專案幾乎都需要一條 `**` 兜底：它把「使用者手打壞網址」從一個未處理的 Promise rejection，變成一個正常的「找不到頁面」畫面。另外，對 `/nope/nowhere` 在有 `**` 的完整路由表下：網址維持 `/nope/nowhere`，畫面顯示 `NotFound`，`document.title` 是「找不到頁面 | OrderDesk」。

## 函式型 redirectTo

`redirectTo` 不只接受字串，也可以是函式，在 Injection Context 內執行，所以能 `inject()` 並讀目前的路由參數。兩個實用場景：舊網址改版後要帶著參數轉址、依登入狀態決定首頁去哪：

```ts app.routes.ts
// 節錄：函式型 redirectTo
const routes: Routes = [
  // 舊網址 /old-orders/ORD-9 帶著 id 轉到新網址
  { path: 'old-orders/:id', redirectTo: ({ params }) => `/orders/${params['id']}` },
  // 首頁依登入狀態決定去哪（函式內可 inject）
  { path: '', pathMatch: 'full', redirectTo: () => (inject(AuthSession).isSignedIn() ? '/orders' : '/login') },
  { path: 'orders/:id', component: OrderDetail },
  { path: 'login', component: Login },
];
```

```text 輸出（用 signal 模擬登入狀態）
/ (未登入) → /login
/old-orders/ORD-9 → /orders/ORD-9 input id=ORD-9
```

**解析**

- 函式回傳以斜線開頭的字串（或一個 `UrlTree`）時是絕對路徑，否則是相對於目前路徑；上面的範例都寫成絕對路徑，避免相對解析的歧義。
- 舊網址轉址是靜態字串做不到的事：字串版的 `redirectTo: 'orders/:id'` 可以把同名參數帶過去，但參數名稱不一樣、或要重組網址時，函式版最直接。
- 「依登入狀態轉址」這類邏輯放在 `redirectTo` 還是守衛，取捨是：只決定「首頁去哪」的放 `redirectTo`；決定「能不能進」的放守衛，因為守衛能回傳 `UrlTree` 帶著原網址（守衛一章），`redirectTo` 沒有這個能力。

## 路徑參數：snapshot 與 input

`orders/:id` 的 `:id` 是路徑參數。明細頁要知道目前是哪一張訂單，最直覺的寫法是注入 `ActivatedRoute` 讀 snapshot：

```ts order-detail.wrong.ts
// order-detail.wrong.ts —— 錯：在建構時讀一次 snapshot
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-order-detail-wrong',
  template: `<h1>訂單 {{ id }}</h1>`,
})
export class OrderDetailWrong {
  private readonly route = inject(ActivatedRoute);
  // 建構當下的網址參數；snapshot 是靜態快照，之後網址變了它不會跟著變
  readonly id = this.route.snapshot.paramMap.get('id');
}
```

這份程式第一次進 `/orders/ORD-1042` 時是對的。壞掉的情境是：明細頁加了「下一張訂單」連結，從 `/orders/ORD-1042` 走到 `/orders/ORD-1043`。因為路由設定是同一筆，Router 預設**重用同一個元件實例**，只更新參數；建構子不會再跑一次，畫面上的 `id` 仍是舊的。

勉強可行的做法是訂閱 `route.params` 再寫進 signal；這可行，但每個頁面都要寫一次訂閱樣板。有了 `withComponentInputBinding()`（前面 `app.config.ts` 已經開了），Router 會把路徑參數、查詢參數與 route data 依「同名」綁到元件的 `input()`：

```ts order-detail.ts
// order-detail.ts —— 對：id 就是 input，網址變它就變
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-order-detail',
  template: `<h1>訂單 {{ id() }}</h1>`,
})
export class OrderDetail {
  // 路由是 orders/:id，所以 input 名稱必須也叫 id
  readonly id = input.required<string>();
}
```

兩種寫法各接到一條路由（`snap/:id` 與 `inp/:id`），先進 `ORD-1042`，再導覽到 `ORD-1043`，畫面是：

```text 輸出
snapshot: snapshot id=ORD-1042
snapshot 換網址後: snapshot id=ORD-1042
input: input id=ORD-1042
input 換網址後: input id=ORD-1043
```

**解析**

- snapshot 版換了網址、畫面仍停在 `ORD-1042`：元件實例被重用，建構子只在第一次執行，欄位初始化時讀到的 snapshot 就此固定。
- input 版的 `id()` 是一個會被 Router 更新的 signal，換網址後變成 `ORD-1043`，模板與 `computed` 自然重算。
- 代價是命名綁定：input 名稱必須與參數名稱完全相同，改路由參數名就要同步改元件；漏了一邊不會有編譯錯誤，只是 input 收到 `undefined`。

### withComponentInputBinding 的規則與陷阱

這個 feature 的行為，整理自 22.2.7 的型別註解（下面的陷阱會用輸出對照）：

- 綁定來源有四種：查詢參數、路徑與矩陣參數、靜態 route data、resolver 提供的資料。同名衝突時優先順序由低到高就是這個順序，也就是 resolver 的值最大。
- 當元件有一個 input 在這四個來源裡都找不到對應的 key，Router 會把它設成 `undefined`（預設行為 `alwaysUndefined`，目的是避免舊資料殘留，例如查詢參數被移除時）。另一個選項 `unmatchedInputBehavior: 'undefinedIfStale'` 只在該 input 先前曾有值的情況下才設 `undefined`。
- `withComponentInputBinding({ queryParams: false })` 可以關掉查詢參數的綁定，只留路徑參數與 data。

第二點有一個很容易踩的坑：input 的預設值會被 `undefined` 蓋掉，而且是**靜默**的。登入頁想讓 `redirect` 查詢參數有預設值 `/orders`，最直覺的寫法是這樣：

```ts login/login.wrong.ts
// 錯：以為 input('/orders') 的預設值在沒有 redirect 參數時會生效
readonly redirect = input('/orders');

private safeRedirect() {
  const target = this.redirect(); // 直接開 /login（沒有 ?redirect=）時，實際是 undefined
  return target.startsWith('/') && !target.startsWith('//') ? target : '/orders';
}
```

直接開 `/login`（沒有任何查詢參數），按下登入按鈕：

```text 輸出
直接開 /login，網址 /login
按登入後 網址 /login | 錯誤: Cannot read properties of undefined (reading 'startsWith')
```

登入完全失敗，網址停在 `/login`，Console 出現 `TypeError`。原因就是上面第二點：沒有 `redirect` 這個 key，Router 明確把 input 設成 `undefined`，預設值 `'/orders'` 被蓋掉了。型別上它看起來是 `string`，但執行期是 `undefined`，TypeScript 完全不會提醒。

修法是承認這個 input 可能是 `undefined`，在讀取的地方給預設值：

```ts login/login.ts
// login/login.ts —— 最小版：示範按鈕登入，登入後導回 redirect
import { Component, inject, input } from '@angular/core';
import { Router } from '@angular/router';
import { AuthSession } from '../auth/auth-session';

@Component({
  selector: 'app-login',
  template: `
    <h1>登入 OrderDesk</h1>
    <button type="button" (click)="signInDemo()">以示範帳號登入</button>
  `,
})
export class Login {
  private readonly auth = inject(AuthSession);
  private readonly router = inject(Router);

  // /login?redirect=/orders/ORD-1042 → redirect() === '/orders/ORD-1042'
  // 沒有這個查詢參數時 Router 會綁 undefined，所以型別誠實寫成可為空
  readonly redirect = input<string | undefined>();

  signInDemo() {
    this.auth.signIn('demo@orderdesk.test');
    this.router.navigateByUrl(this.safeRedirect());
  }

  // 只接受站內路徑；擋掉 https://evil.example 與 //evil.example
  private safeRedirect() {
    const target = this.redirect() ?? '/orders';
    return target.startsWith('/') && !target.startsWith('//') ? target : '/orders';
  }
}
```

同樣的操作（直接開 `/login`、按登入）在修正版得到：登入後網址 `/orders`，沒有錯誤。如果你偏好在 input 宣告處處理，也可以用 `input.required` 之外的轉換：`input('/orders', { transform: (v: string | undefined) => v ?? '/orders' })`，效果一樣，只是預設值寫在 transform 裡；下面示範「可為空加 `??`」的版本。

### 同名時誰勝出：靜態 data 與 resolver

四種來源可能同名，用一個有 `v` 與 `section` 兩個 input 的元件看優先順序。路由 `a/:v` 同時有路徑參數 `v`、查詢參數 `v`、靜態 `data: { v }`；路由 `b/:v` 再多一個 `resolve: { v }`：

```ts app.routes.ts
// 節錄：同名來源的優先順序實驗
const routes: Routes = [
  { path: 'a/:v', component: P, data: { section: '靜態 data', v: 'data 的 v' } },
  { path: 'b/:v', component: P, data: { v: 'data 的 v' }, resolve: { v: () => 'resolver 的 v' } },
  { path: 'c', component: P, data: { section: '訂單區' } },
];
```

```text 輸出
/a/PATH?v=QUERY 路徑、查詢、data 同名 v → v=data 的 v | section=靜態 data
/b/PATH?v=QUERY 再加 resolver 同名 v → v=resolver 的 v | section=（空）
/c 只有靜態 data → v=（空） | section=訂單區
/c?section=URL覆蓋 同名查詢參數 vs 靜態 data → v=（空） | section=訂單區
```

- 路徑參數與查詢參數都被靜態 `data` 蓋過去，`data` 又被 resolver 蓋過去：優先順序（高到低）是 resolver、靜態 `data`、路徑參數、查詢參數（路徑與查詢誰高誰低，本篇沒有分開對照）。
- 最後一行最值得記住：網址上的查詢參數**不能**覆蓋路由設定裡寫死的 `data`。把會被使用者改網址影響的值放在 `data` 是安全的方向；反過來，想讓使用者能用網址改值的，就不要在 `data` 裡寫同名的鍵。
- `b` 路由的 `section` 是空的：它沒有任何來源，被綁成 `undefined`，模板輸出空字串，這再次印證前面「找不到來源就設成 `undefined`」。

靜態 `data` 的實際用途很單純：把「這條路由的固定屬性」交給元件，例如區域名稱（`section`）、麵包屑標籤、是否為全螢幕版型。這比元件自己讀 `ActivatedRoute.snapshot.data` 簡單，而且不必在元件裡寫死路由知識。

## 查詢參數：列表的狀態篩選

網址參數描述「這是哪一筆」，查詢參數（`?status=placed`）描述「怎麼看」。列表的狀態篩選是典型情境：同一個畫面、可分享、重新整理後還在。因為同樣有 `withComponentInputBinding()`，`status` 查詢參數也直接成為 input，而且正因為上一節的規則，型別要誠實寫成可為空：

```ts orders/order-list.ts
// orders/order-list.ts —— 查詢參數 status 綁成 input，換篩選就重打 API
import { Component, inject, input } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { RouterLink } from '@angular/router';
import { switchMap } from 'rxjs';
import { OrderService } from './order.service';
import type { Order, OrderStatus } from './order-model';

@Component({
  selector: 'app-order-list',
  imports: [RouterLink],
  template: `
    <h1>訂單列表</h1>
    <nav aria-label="狀態篩選">
      <a routerLink="/orders">全部</a>
      <a routerLink="/orders" [queryParams]="{ status: 'placed' }">已下單</a>
      <a routerLink="/orders" [queryParams]="{ status: 'shipped' }">已出貨</a>
    </nav>
    @for (order of orders(); track order.id) {
      <article>
        <a [routerLink]="['/orders', order.id]">{{ order.id }}</a>
        <span>{{ order.status }}</span>
      </article>
    } @empty {
      <p>目前沒有符合條件的訂單。</p>
    }
  `,
})
export class OrderList {
  private readonly api = inject(OrderService);

  // /orders?status=placed → status() === 'placed'；沒有這個參數時是 undefined
  readonly status = input<OrderStatus>();

  protected readonly orders = toSignal(
  toObservable(this.status).pipe(switchMap((status) => this.api.list(status))),
  { initialValue: [] as Order[] },
  );
}
```

登入後依序導覽到 `/orders`、`/orders?status=shipped`、回到 `/orders`，假後端收到的請求與畫面上的列數：

```text 輸出
列表（無 status） GET /api/orders | 列數 3
列表 status=shipped GET /api/orders?status=shipped | 列數 1
回到無 status GET /api/orders | 列數 3
routerLink href: /orders[aria-current=page].active | /orders | /orders?status=placed | /orders?status=shipped
```

**解析**

- 流程是：點「已出貨」→ 網址變 `/orders?status=shipped` → Router 更新同一個 `OrderList` 的 `status` input → `toObservable` 發出新值 → `switchMap` 取消前一個請求並重打。因為整件事只由網址驅動，使用者重新整理、複製連結、按上一頁，都會得到同一份篩選結果。
- 回到沒有 `status` 的 `/orders` 時，`status()` 變回 `undefined`（Router 的 `alwaysUndefined`），列表請求沒帶參數，列數回到 3。這正是該規則「避免舊資料殘留」的好處：沒有它，篩選條件會卡在上一次的值。
- `[queryParams]="{ status: 'placed' }"` 在 DOM 上實際產生的是 `href="/orders?status=placed"`，同樣是真正的連結。

識別「哪一筆資源」用路徑參數，描述「怎麼呈現」（篩選、排序、頁碼）用查詢參數。查詢參數是選填，沒帶時對應的 `input()` 是 `undefined`，型別要可為空，不要用 `input.required`。

## routerLink 與程式導覽

模板裡的導覽用 `routerLink`；程式裡的導覽用 `Router`。三個最常用的方法，各呼叫一次的結果：

```ts nav-demo.ts
// 節錄：程式導覽的三種寫法
const router = inject(Router);

// 一、命令陣列：每一段是陣列的一格，查詢參數放選項
await router.navigate(['/orders', 'ORD-1042'], { queryParams: { tab: 'items' } });

// 二、完整網址字串：你已經有一個完整字串時用
await router.navigateByUrl('/orders/ORD-1043?tab=pay#top');

// 三、只建立 UrlTree，不導覽：給守衛回傳、給 redirect 用
const tree = router.createUrlTree(['/orders', 'ORD-1044'], { queryParams: { a: 1 } });
```

```text 輸出
navigate(["/orders","ORD-1042"], {queryParams}) → true /orders/ORD-1042?tab=items
navigateByUrl("/orders/ORD-1043?tab=pay#top") → true /orders/ORD-1043?tab=pay #top
createUrlTree → /orders/ORD-1044?a=1 | parseUrl→ { y: '1' }
navigate 到不存在的路徑 → rejects:4002
導覽到「目前網址」（onSameUrlNavigation 預設 ignore）→ false 事件 NavigationSkipped? true
```

**解析**

- `navigate` 與 `navigateByUrl` 都回傳 `Promise<boolean>`：`true` 表示導覽完成，`false` 表示導覽被取消（守衛擋下、被新導覽取代、或網址與目前相同）。不存在的網址（且沒有 `**`）則是 reject，不是 `false`。
- 導覽到「目前所在的網址」，預設設定下不會做事：Promise 是 `false`，Router 事件是 `NavigationSkipped`。想要「同網址再導覽一次就重新載入」，要設定 `onSameUrlNavigation: 'reload'`（`withRouterConfig`）；這個選項本篇不展開。
- `createUrlTree` 不導覽，只產生 `UrlTree` 物件；守衛回傳它就是「改導向」，`serializeUrl` 能把它轉回字串。

## 巢狀路由與 layout

OrderDesk 的列表與明細共用一個側欄或工具列時，不要在兩個元件裡各寫一次，而是做一個「layout 元件」，把列表與明細變成它的子路由。layout 自己帶一個 `<router-outlet />`，子路由的元件畫在裡面：

```ts orders/orders-shell.ts
// orders/orders-shell.ts —— 訂單區的 layout：側欄 + 子路由出口
import { Component } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-orders-shell',
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  template: `
    <aside>
      <a routerLink="/orders" routerLinkActive="on" [routerLinkActiveOptions]="{ exact: true }">全部訂單</a>
    </aside>
    <router-outlet />
  `,
})
export class OrdersShell {}
```

```ts app.routes.ts
// 節錄：巢狀版本，子路由寫在 children
{
  path: 'orders',
  component: OrdersShell,
  canActivate: [authGuard], // 父層守衛：整個訂單區一次擋住
  children: [
    { path: '', component: OrderList, title: '訂單列表 | OrderDesk' },
    {
      path: ':id',
      canDeactivate: [unsavedChangesGuard],
      resolve: { order: orderResolver },
      title: orderTitle,
      loadComponent: () => import('./orders/order-detail').then((m) => m.OrderDetail),
    },
  ],
},
```

用這份巢狀路由可以看到：未登入時根網址仍轉到 `/login?redirect=%2Forders`；登入後在 `/orders`、`/orders/ORD-1042`、再回 `/orders` 之間切換，並在 `OrdersShell` 建構子裡印一行：

```text 輸出
 [OrdersShell #1] 建立
/orders → <app-orders-shell><aside>…</aside><router-outlet></router-outlet><app-order-list>…
/orders/ORD-1042 → h1: 訂單 ORD-1042（placed） | title 訂單 ORD-1042 | OrderDesk
連結 class： 訂單列表[active] 全部訂單[-] 回列表[-]
回 /orders，OrdersShell 建立次數 1
```

**解析**

- `OrdersShell` 在整段切換中只建立一次：從列表換到明細再換回來，layout 元件被重用，只有 outlet 裡的子元件換掉。這是巢狀路由最大的好處：layout 的狀態（側欄的展開、捲動位置）不會因為切換子頁面而重置。
- DOM 結構上，子元件 `<app-order-list>` 是 layout 裡那個 `<router-outlet>` 的兄弟；整個 layout 本身又是根 outlet 的兄弟。多層 outlet 就是多層兄弟。
- 父層的 `canActivate: [authGuard]` 一次涵蓋所有子路由，所以不必在每個子路由重複寫。`canDeactivate`、`resolve`、`title` 仍寫在各自的子路由上。標題取最深的子路由：在明細頁，`document.title` 是 resolver 產生的「訂單 ORD-1042 | OrderDesk」。
- 「全部訂單」連結用了 `[routerLinkActiveOptions]="{ exact: true }"`，所以在 `/orders/ORD-1042` 時**不是**作用中（`class` 為 `-`）；根導覽列的「訂單列表」沒有 `exact`，預設是前綴比對，在 `/orders/ORD-1042` 時仍是 `active`。選哪一種看語意：導覽列的「區塊」連結用前綴比對，列表自己的「回到第一頁」連結用 `exact`。
- 另外，父層路徑帶參數的情況：`orders/:pid` 作為父路由、`:id` 在子路由，子元件有 `id` 與 `pid` 兩個 input，開 `/orders/P1/ORD-7` 時兩個 input 都收到值（`id=ORD-7`、`pid=P1`）。這是 22.2.7 上可以看到的 `withComponentInputBinding` 行為；父層參數是否在所有設定下都能綁進子元件，真要依賴時，請在你的路由結構上再確認一次。

取捨：兩個頁面真的有共用的外框（側欄、頁籤、麵包屑）才用巢狀；只是網址前綴一樣（`orders`、`orders/:id`），沒有共用外框時，平行的兩條路由比多一層元件更好讀。OrderDesk 後面的範例維持平行版本，巢狀版是需要共用外框時的演進方向。

## 頁面標題

`title` 是路由上的字串，路由啟用時 Router 自動更新 `document.title`。這是無障礙與書籤的基本款，比在元件裡手動 `Title.setTitle` 更集中。結果是：未登入被導到登入頁後，`document.title` 是「登入 | OrderDesk」；登入並導回明細頁後是「訂單 ORD-1042 | OrderDesk」；開一個不存在的網址是「找不到頁面 | OrderDesk」。

`title` 也可以是 `ResolveFn`，讓標題帶資料。下面第五章的 `orderTitle` 就是這樣：函式讀路由參數組出標題，路由一啟用就生效，不必等元件載入完成。

# 懶載入

登入、明細、管理區這類不一定每次都進的畫面，適合用 `loadComponent`／`loadChildren` 延後下載。載入發生在守衛通過之後；同一個 chunk 只會載一次。下面再談預載、loader 內的 `inject`，以及路由 `providers` 搭配 `loadChildren` 要注意什麼。

## loadComponent 與 chunk

第一版的 `app.routes.ts` 用 `component: Login`，所以 `Login` 的程式碼在最上方 `import` 時就進了主包。換成 `loadComponent`，把 `import()` 寫成動態載入，打包器會把那個檔案切成獨立的 chunk（獨立檔案），只有路由被啟用時才下載：

```ts app.routes.ts
// app.routes.ts —— 第二版：登入、明細、找不到頁面改成懶載入
import { Routes } from '@angular/router';
import { OrderList } from './orders/order-list';

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'orders' },
  {
    path: 'login',
    title: '登入 | OrderDesk',
    // import() 回傳 Promise<模組>；路由要的是 Promise<元件類別>，所以用 then 取出
    loadComponent: () => import('./login/login').then((m) => m.Login),
  },
  { path: 'orders', component: OrderList, title: '訂單列表 | OrderDesk' },
  {
    path: 'orders/:id',
    title: '訂單明細 | OrderDesk',
    loadComponent: () => import('./orders/order-detail').then((m) => m.OrderDetail),
  },
  {
    path: '**',
    title: '找不到頁面 | OrderDesk',
    loadComponent: () => import('./not-found/not-found').then((m) => m.NotFound),
  },
];
```

這份路由表用 esbuild 的 splitting 模式打包（不是 `ng build`，也沒有壓縮）時：主入口以外多出三個很小的 chunk，開頭的 `selector` 分別是 `app-login`、`app-order-detail`、`app-not-found`，入口檔裡出現三行 `import("./chunk-….js")`，一個畫面一行。`OrderList` 沒有被切開，留在入口，因為它是 `component: OrderList`。三個 chunk 約 2.4 KB、3.6 KB、1.5 KB（未壓縮），這個數字只是示意：真實專案的 chunk 大小由 Angular CLI 的建置決定，用你自己的 `ng build` 輸出為準。

**解析**

- 動態 `import()` 是 JavaScript 標準語法，不是 Angular 專屬；Angular 路由只是在「路由被啟用的時候」才呼叫你給的函式。
- 要拿的是具名匯出，所以 `.then((m) => m.Login)`。如果元件檔是 `export default class`，可以直接寫 `loadComponent: () => import('./login/login')`，Router 會自動取 `default`；本篇一律用具名匯出，所以不用這種寫法（本篇不示範 default 匯出）。
- 用瀏覽器 DevTools 的 Network 面板驗證最直接：重新整理後確認只載入主包；點進登入頁的瞬間才出現新的 chunk 請求。這一步要在你自己的瀏覽器 Network 面板確認。

## 載入時機：守衛之後

`loadComponent` 並不是「路由比對到就載入」，而是導覽流程中的一個階段。用兩個對照確認順序。第一個，把 `canActivate` 回傳 `false`，同時在 `loadComponent` 的 loader 函式裡累加計數：

```text 輸出
啟動後 loader 次數 0
守衛擋下時 loader 次數 0
```

守衛不放行，元件的 chunk 完全不會被下載。第二個，看一次成功導覽到明細頁的 Router 事件（含守衛與 resolver）：

```text 輸出：登入後進 /orders/ORD-1042 的事件順序
NavigationStart → RoutesRecognized → GuardsCheckStart → ChildActivationStart → ActivationStart
→ GuardsCheckEnd → ResolveStart → ResolveEnd → RouteConfigLoadStart → RouteConfigLoadEnd
→ ActivationEnd → ChildActivationEnd → NavigationEnd
```

`RouteConfigLoadStart` 與 `RouteConfigLoadEnd` 排在 `ResolveEnd` 之後。所以時間軸是：

{% mermaid graph LR %}
A["網址比對<br/>RoutesRecognized"] --> B["守衛<br/>GuardsCheck"]
B -->|"放行"| C["resolve<br/>ResolveStart~End"]
C --> D["載入元件 chunk<br/>RouteConfigLoad"]
D --> E["啟用元件<br/>ActivationEnd"]
B -->|"擋下"| X["不載入 chunk"]
classDef stop fill:#fdecea,stroke:#c62828,color:#000;
class X stop;
{% endmermaid %}

**解析**

- 守衛會先擋，所以沒權限的人不會白白下載一包他看不到的程式碼，這是「懶載入加守衛」最實用的組合效果。
- 代價是首次進入有兩段等待：先等 resolver 的 API，再等 chunk 下載。下面只對事件順序，沒有量真實網路下的總時間；如果明細頁的 chunk 對你的使用者很大，可以考慮預載（下一節）把第二段提前。
- 守衛與 resolver 本身是你寫在主包裡的函式，不是懶載入的；只有元件（與它的 import 依賴）被切出去。

## chunk 只載入一次

loader 函式被呼叫的次數，用三條懶載入路由 `a`、`b`、`c` 與同一個計數器看：

```text 輸出
啟動後 loader 次數 0
進 /a → 1
進 /b 再回 /a → 2
```

進 `/a` 計數是 1，進 `/b` 變 2，再回 `/a` 仍是 2，這是**快取**的結果：同一條路由的 loader 結果會被快取，不會因為回訪而重新載入。快取是以該路由設定為單位，不是跨路由共用。換句話說，使用者在登入頁與列表之間來回幾次，瀏覽器都只會為登入頁下載一次。

## 預載

預設的 Router 只在需要時才載入，所以「第一次點進去」會有等待。`withPreloading(PreloadAllModules)` 讓 Router 在第一個導覽完成之後，到背景把所有尚未載入的懶載入路由都抓好：

```ts app.config.ts
// app.config.ts —— 啟動後在背景預載所有懶載入路由
import { PreloadAllModules, provideRouter, withComponentInputBinding, withPreloading } from '@angular/router';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding(), withPreloading(PreloadAllModules)),
    provideHttpClient(),
  ],
};
```

```text 輸出：三條懶載入路由，只導覽到 /a
withPreloading(PreloadAllModules)：進 /a 後 loader 次數 3
```

只進了 `/a`，三條路由的 loader 都被呼叫了，`/b`、`/c` 是背景預載的。對 OrderDesk 這種內部後台，使用者量不大、網路穩定、公司內網，預載全部通常是對的取捨：整體 chunk 不大，換來點下去幾乎沒有等待。對行動網路的公開網站，則應該只預載使用者最可能去的路由。要自訂規則可以實作 `PreloadingStrategy`（例如依路由 `data` 旗標決定要不要預載），下面只示範內建的 `PreloadAllModules`。

## loader 內也能 inject

`loadComponent` 的函式本身是在 Injection Context 內執行的，所以可以用 `inject()` 讀 token、讀登入狀態，依條件載入不同的元件。用一個 `InjectionToken` 旗標可以看到：

```ts app.routes.ts
// 節錄：依旗標載入不同版本的元件（載入器可 inject）
{
  path: 'dashboard',
  loadComponent: () =>
  inject(FEATURE_NEW_DASHBOARD)
  ? import('./dashboard/new-dashboard').then((m) => m.NewDashboard)
  : import('./dashboard/dashboard').then((m) => m.Dashboard),
},
```

```text 輸出（旗標回 true 的版本，畫面顯示對應的元件）
loadComponent 內 inject 旗標 → A页
```

要注意的是 `inject()` 只能在 loader 函式的**同步**部分呼叫：`await` 之後 Injection Context 就結束了，跟 DI 篇講的規則一樣。需要在非同步流程後使用服務，先在函式開頭 `const flag = inject(...)` 再往下走。

## loadChildren 與路由 providers

一整組路由（例如整個「管理」區域）要一起懶載入時，用 `loadChildren` 載入另一個 `Routes` 陣列。這個陣列自己的頂層路由可以帶 `providers`，建立一個只在該區域存在的環境注入器：

```ts admin/admin.routes.ts
// admin/admin.routes.ts —— 整個管理區域懶載入
import { Routes } from '@angular/router';
import { AuditLog } from './audit-log';

export const ADMIN_ROUTES: Routes = [
  {
    path: '',
    providers: [AuditLog], // 只有走進 /admin 才建立；DI 篇的「路由 providers」
    children: [
      { path: 'audit', loadComponent: () => import('./audit-page').then((m) => m.AuditPage) },
      { path: 'prices', loadComponent: () => import('./prices-page').then((m) => m.PricesPage) },
    ],
  },
];
```

```ts app.routes.ts
// 節錄：主路由表只寫一行，整組路由延後載入
{ path: 'admin', canMatch: [adminGuard], loadChildren: () => import('./admin/admin.routes').then((m) => m.ADMIN_ROUTES) },
```

路由 `providers` 的壽命了三件事：

```text 輸出
/admin/audit → audit log#1 / 路由覆蓋版
/admin/prices → prices log#1 （同一個區域內換頁，實例沿用）
離開 /admin 前往 /home
/home → home / root 版 （路由外拿到 root 版）
再進 /admin/audit → audit log#1 / 路由覆蓋版 （實例沒有重建）
守衛與 resolver 看到： canActivate 看到 AuditLog#1 ; resolve 看到 AuditLog#1
```

- 區域內共用同一個實例（`#1`），路由外則拿到 root 版本，兩者互不影響。
- 離開 `/admin` 再回來，實例**沒有被重建**（還是 `#1`）。路由的環境注入器預設不會隨著離開而銷毀，只有在 22 的 `withAutoCleanupInjectors()` 搭配 `RouteReuseStrategy.shouldDestroyInjector` 時才會清理；了這個組合：離開時印出 `ngOnDestroy`、再進時變成 `#2`；只開 feature 而不覆寫 reuse strategy 時，行為並不會自動符合直覺，細節見 DI 篇 `withAutoCleanupInjectors` 的段落，這裡不重複。
- 守衛與 resolver 也看得到路由的 `providers`：它們在 Injection Context 內執行，這個 context 的注入器就是該路由所屬的環境注入器。

`loadChildren` 與 `loadComponent` 的選擇：只是換一個畫面用 `loadComponent`；一整個領域（多個畫面、共用 providers、共用守衛）用 `loadChildren`，並把子路由放在該領域自己的 `*.routes.ts`，主路由表就能保持精簡。

## 哪些該急切、哪些該懶

- 急切（`component`）：導覽列一定會到的首頁畫面、體積很小的頁面（例如這裡的 `OrderList`，因為使用者登入後第一個看到的就是它）。
- 懶載入：登入頁（登入後就不再需要）、明細頁、管理區域、報表、有大型第三方函式庫的畫面（圖表、富文本編輯器）。
- 判斷依據不是「都要懶」而是「使用者**不一定會走到**」。每多切一個 chunk，就多一個網路往返；切得太碎，反而比一整包更慢。

# 路由守衛

沒登入就進後台時，用 `CanActivateFn` 回傳 `UrlTree` 導去登入頁，並把原網址放進查詢參數；不要自己 `navigate` 再回 `false`。`canMatch`、`canActivateChild`、`canDeactivate` 擋的關卡不同；多個守衛並行啟動，但結果依陣列順序取第一個非 `true`。守衛只決定「能不能進這條路由」，不是授權系統本身。

## CanActivateFn 與 UrlTree

守衛是一個函式，回傳 `true`（放行）、`false`（取消導覽）或一個 `UrlTree`（取消並改導向）。它在 Injection Context 內執行，所以能直接 `inject()`：

```ts auth/auth-guard.ts
// auth/auth-guard.ts —— 回傳 UrlTree，並帶著使用者原本要去的網址
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthSession } from './auth-session';

export const authGuard: CanActivateFn = (_route, state) => {
  const auth = inject(AuthSession);
  const router = inject(Router);

  return (
  auth.isSignedIn() ||
  // state.url 是「正要前往」的網址，登入後再導回去
  router.createUrlTree(['/login'], { queryParams: { redirect: state.url } })
  );
};
```

路由上掛法：

```ts app.routes.ts
// 節錄：列表與明細都掛上 authGuard
{ path: 'orders', component: OrderList, canActivate: [authGuard], title: '訂單列表 | OrderDesk' },
{
  path: 'orders/:id',
  canActivate: [authGuard],
  title: '訂單明細 | OrderDesk',
  loadComponent: () => import('./orders/order-detail').then((m) => m.OrderDetail),
},
```

未登入、直接開明細頁時：

```text 輸出：未登入導覽到 /orders/ORD-1042
導覽結果 true | 網址 /login?redirect=%2Forders%2FORD-1042 | title 登入 | OrderDesk
事件: NavigationStart → RoutesRecognized → GuardsCheckStart → ChildActivationStart → ActivationStart
 → NavigationCancel → NavigationStart → RoutesRecognized → GuardsCheckStart → GuardsCheckEnd
 → ActivationEnd → ChildActivationEnd → NavigationEnd
```

**解析**

- 事件序列裡有兩段完整的導覽：第一段到守衛就被 `NavigationCancel` 取消；緊接著 `NavigationStart` 開始第二段，目標是 `/login?redirect=…`，並順利走到 `NavigationEnd`。`UrlTree` 不是「把使用者踢走」，而是 Router 內建的「取消這次，並以這個網址開新的一次」。
- 第一次導覽的 `router.navigateByUrl(...)` 回傳的 Promise 是 `true`：因為 Router 把重新導向視為「導覽成功（只是目的地換了）」，呼叫端的 `await` 不需要特別處理。
- `redirect` 查詢參數帶的是 `state.url`，所以未來登入頁（見第二章 `Login`）可以把使用者送回原本想去的明細頁。

## 為什麼不要 false 加 navigate

還有另一種常見寫法：守衛先回 `false` 取消導覽，並自己呼叫 `router.navigate(['/login'])` 導頁：

```ts auth/auth-guard.wrong.ts
// auth/auth-guard.wrong.ts —— 勉強：false + 手動導頁
export const authGuardWrong: CanActivateFn = () => {
  if (inject(AuthSession).isSignedIn()) return true;
  inject(Router).navigate(['/login']); // 又開一次導覽，而目前這次導覽被 false 取消
  return false;
};
```

兩種寫法各跑一遍，比較導覽結果、最後網址、瀏覽歷史新增筆數，以及取消事件的原因：

```text 輸出
false+navigate: 結果 false | 網址 /login | history +1 | code=1 reason=Navigation ID 2 is not equal to the current navigation id 3
UrlTree: 結果 true | 網址 /login | history +1 | code=0 reason=NavigationCancelingError: Redirecting to "/login"
```

**解析**

- 最後網址都是 `/login`，看起來一樣，但**語意不同**：`false + navigate` 的第一次導覽結果是 `false`，取消原因是「被新的導覽取代」（code 1，`SupersededByNewNavigation`）；`UrlTree` 的取消原因是明確的「重新導向」（code 0，`Redirect`）。
- 呼叫端 `await router.navigateByUrl(...)` 在 `false` 版本會拿到 `false`，需要自己判斷「是被擋了還是失敗了」；`UrlTree` 版本拿到 `true`，行為就像「正常走到了」。
- `false + navigate` 的時序依賴「守衛內部的 `navigate` 比守衛回傳 `false` 先或後」這種實作細節，不是一個你想仰賴的契約；`UrlTree` 是官方文件記載的守衛回傳值。
- 所以原則：守衛要「改去別的地方」就回傳 `UrlTree`，要「單純拒絕、停在原地」才回傳 `false`。

## 登入後導回原頁與 open redirect

守衛把使用者要去的網址放在 `?redirect=`，登入頁登入成功後讀它再導回去。這裡有一個安全問題：`redirect` 是**使用者可以任意編輯的字串**，如果直接 `navigateByUrl(redirect)`，惡意連結可以構造出 `/login?redirect=//evil.example/steal`，登入後把使用者送去別的網站（open redirect）。第二章的 `safeRedirect` 就是在擋這件事：只接受以單一斜線開頭的站內路徑。兩種惡意值：

```text 輸出
網址 /login?redirect=%2F%2Fevil.example%2Fsteal
登入後網址 /orders
https 版（redirect=https://…）登入後網址 /orders
```

兩種攻擊都被收斂回 `/orders`。判斷條件的邏輯是：`startsWith('/')` 排除 `https://…` 這種有協定的絕對網址；`!startsWith('//')` 排除協定相對網址（`//evil.example`，瀏覽器會把它解讀成同協定的外部網站）。這個檢查是你自己的程式碼責任，Router 不會替你過濾。

## 多個守衛：並行，但看陣列順序

一條路由可以掛多個守衛，例如 `canActivate: [authGuard, adminGuard]`。它們是**並行**啟動的，不是前一個結束才開始下一個；結果決定規則是「依陣列順序，第一個非 `true` 的結果勝出」。讓 `authGuard` 慢（60 毫秒、回 `UrlTree`）、`adminGuard` 快（20 毫秒、回 `false`）：

```text 輸出
authGuard 開始@10 | adminGuard 開始@10 | adminGuard 結束@30 | authGuard 結束@70 | 結果網址 /login
```

兩個同時開始（`@10`），`adminGuard` 先結束，但最後網址是 `/login`，也就是 `authGuard` 的結果。因為 `authGuard` 在陣列前面，Router 等它完成並採用它的結果，快的 `adminGuard` 回 `false` 沒有搶先。兩個實際意義：

- 守衛之間**不要互相依賴副作用**。你不能假設前一個守衛已經把某個狀態準備好才輪到下一個。需要先後關係，就把它們合成一個函式、或讓後一個自己判斷前提。
- 把「最想先處理的結果」放在陣列前面：通常是 `authGuard` 在 `adminGuard` 之前，這樣未登入的人會被導去登入，而不是被告知「沒有權限」。

## 守衛回傳 Observable 的陷阱

守衛可以回傳 `Observable<boolean | UrlTree>`。如果這個 Observable **完成了但一個值都沒發出**（常見於 `filter` 把值全部濾掉、或回傳 `EMPTY`），導覽不會「預設放行」，而是出錯：

```ts auth/auth-guard.empty.ts
// 錯：Observable 完成但沒發值
const bad: CanActivateFn = () => EMPTY;
```

```text 輸出
navigateByUrl REJECTS: EmptyError | no elements in sequence
```

Router 在等守衛結果時用的是「取第一個值」的語意，沒有值就是 `EmptyError`。在守衛裡用 RxJS 組合非同步判斷時，確認每一條分支都會發出 `true`、`false` 或 `UrlTree`；`filter` 之後要補預設值，或改用 `map` 把條件轉成布林。

## canMatch：同一路徑依條件換元件

`canActivate` 是「路由已經比對成功，現在問能不能進」；`canMatch` 是「這條路由**要不要參與比對**」。不通過時 Router 當作這條路由不存在，繼續找下一條。同一個路徑可以依角色對應到不同元件：

```ts app.routes.ts
// 節錄：同一個 /dash 依角色顯示不同畫面（假設 AuthSession 另有一個 role signal）
const isAdmin: CanMatchFn = () => inject(AuthSession).role() === 'admin';

export const routes: Routes = [
  { path: 'dash', canMatch: [isAdmin], loadComponent: () => import('./admin-dash').then((m) => m.AdminDash) },
  { path: 'dash', loadComponent: () => import('./agent-dash').then((m) => m.AgentDash) },
];
```

```text 輸出（用 signal 切換角色）
agent: B页
admin: A页
```

同一個 `/dash` 網址，`agent` 角色畫面是 B、`admin` 是 A。`canMatch` 還有一個 `canActivate` 做不到的好處：沒有通過比對的路由，它的 `loadComponent` 與 `loadChildren` **根本不會被載入**。另外用兩條帶計數器的路由驗證（一條 `loadComponent`、一條 `loadChildren`，`canMatch` 都回 `false`）：

```text 輸出
canMatch=false：畫面 N（落到 ** 的找不到頁面） | loadComponent 次數 0 | loadChildren 次數 0
canMatch=true：畫面 A | loadComponent 次數 1
```

所以一般使用者連管理區域的 chunk 都不會下載。這就是上一章 `/admin` 路由要用 `canMatch` 而非 `canActivate` 的原因。

選擇原則：

- 「沒有權限就換一個目的地」（導去登入）：`canActivate` 回傳 `UrlTree`。
- 「同一個網址在不同條件下對應不同畫面」，或「沒有權限就假裝這條路由不存在、也不載入程式碼」：`canMatch`。
- 要注意 `canMatch` 全部不通過時，會落到後面的路由（最後是 `**`），使用者看到的是「找不到頁面」，不是「沒有權限」。是否要讓使用者知道有這個頁面但沒權限，是產品決策，不是技術問題。

## canActivateChild 與 canDeactivate

父路由可以用 `canActivateChild` 一次檢查所有子路由，每個子路由啟用前都會呼叫（也就是說在同一個父路由下切換子路由時，每次都會跑）；對照之下，父層的 `canActivate` 只在進入父層時執行一次。在 `/admin` 區域可以看到：從 `/admin/audit` 切到 `/admin/prices`，`canActivateChild` 都會被呼叫，而父層 `canActivate` 在區域內換頁時沒有再跑：

```ts admin/admin.routes.ts
// 節錄：父路由 canActivate 只在進入時執行；canActivateChild 每換一次子頁就執行
{
  path: 'admin',
  canActivate: [authGuard],
  canActivateChild: [adminOnlyGuard],
  loadChildren: () => import('./admin/admin.routes').then((m) => m.ADMIN_ROUTES),
}
```

`canDeactivate` 則是**離開前**問：表單填到一半、使用者按了上一頁或點了別的連結，要不要確認。它的第一個參數是目前顯示的元件實例，所以通常搭配一個小介面，讓守衛不必知道具體是哪個元件：

```ts shared/unsaved-changes-guard.ts
// shared/unsaved-changes-guard.ts —— 任何實作 hasUnsavedChanges 的頁面都能共用
import { CanDeactivateFn } from '@angular/router';

export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (component) =>
!component.hasUnsavedChanges() || confirm('備註尚未儲存，確定要離開嗎？');
```

```ts orders/order-detail.ts
// 節錄：明細頁實作介面；備註表單接上後改成讀表單的 dirty
export class OrderDetail implements HasUnsavedChanges {
  hasUnsavedChanges() {
    return false;
  }
}
```

```text 輸出（元件宣告有未儲存變更、`confirm` 回覆「取消」）
dirty:離開結果 false | 網址 /ed | confirm 次數 1
 NavigationStart → RoutesRecognized → GuardsCheckStart → GuardsCheckEnd → NavigationCancel
clean:離開結果 true | 網址 /a
```

髒狀態時，離開被取消、使用者留在 `/ed`，`confirm` 被問了一次；乾淨時直接離開。守衛回傳 `false` 就代表取消導覽，事件是 `NavigationCancel`。

**解析**

- `confirm` 是瀏覽器內建對話框，使用上最簡單但體驗最陽春；實務上常把 `canDeactivate` 回傳 `Observable<boolean>` 或 `Promise<boolean>`，改用自己的對話框元件（Material Dialog 之類）回傳使用者的選擇。守衛接受非同步結果，導覽會等它完成。
- `canDeactivate` 擋得住 Router 內的導覽（點連結、上一頁），**擋不住**關閉分頁或重新整理：那要靠 `beforeunload` 事件，是另一個機制，不在本篇範圍。
- 對話框的實際外觀依瀏覽器為準；下面的輸出假設 `confirm` 回覆「取消」。

## 類別守衛的過渡

舊版 Angular 的守衛是 `@Injectable` 類別、實作 `CanActivate`，路由設定裡寫 `canActivate: [AuthGuard]`。Angular 22 的型別標註了：「守衛使用 `InjectionToken` 或 `@Injectable` 類別的做法已被棄用，改用純函式」（22.2.7 的型別註解把 `DeprecatedGuard` 標為 `@deprecated`；`CanLoad` 與 `canLoad` 也已被標註棄用，改用 `canMatch`）。舊寫法在 22.2.7 的行為如下：

```text 輸出（類別守衛回傳 UrlTree 導去 /login）
類別守衛（直接放進 canActivate）：網址 /login 畫面 登入頁
類別守衛搭 mapToCanActivate：網址 /login 畫面 登入頁
函式包類別（inject(LegacyGuard).canActivate()）：網址 /login 畫面 登入頁
```

三種都還能運作，所以舊專案不是升級後就壞，而是有一個漸進的遷移空間。遷移順序建議：

- 新寫的守衛一律是函式。
- 舊專案先用 `mapToCanActivate([AuthGuard])` 包起來（編譯時沒有棄用型別的警告），一個一個改成函式。
- 守衛類別裡如果有很多共用的邏輯，不必馬上拆：函式裡 `inject(LegacyGuard).canActivate()` 是官方註解建議的過渡寫法。

## 守衛不是授權

{% note danger %}
**守衛只是使用者體驗，不是安全機制**
Angular 在瀏覽器執行，所有路由設定、守衛函式、甚至懶載入的 chunk 都在使用者手上，改掉前端程式碼或直接呼叫 API 都能繞過任何守衛。真正的授權（這個人能不能看這張訂單、能不能改價格）**必須在後端 API 檢查**；前端守衛的任務是「不要把使用者帶去一個一定會被後端拒絕的畫面」，以及讓導覽順暢。換句話說：`authGuard` 擋住的是「沒登入還點進明細」造成的 401 錯誤畫面，不是在保護資料。
{% endnote %}

這也決定了守衛裡**不要**放重量級的權限邏輯：它只需要回答「看起來能進嗎」，例如本地登入狀態或角色旗標；真正的權限由 API 回 401／403，再由攔截器統一導去登入頁（HTTP 篇）。

# resolve 與資料載入

明細頁若等元件建好才打 API，使用者會先看到空殼，歷史紀錄也已多一筆。`resolve` 把順序反過來：資料備好才啟用元件，找不到或失敗就改導向。下面寫 `ResolveFn`、錯誤處理、導覽中的回饋，以及什麼時候不該用 resolve。

## 為什麼不在元件裡載資料

明細頁最直覺的做法是元件建好之後再呼叫 API，資料回來之前先顯示「載入中」。這樣做可行，但有一個結構性的問題：**路由已經切換了，元件已經顯示了，卻沒有資料**。如果這張訂單不存在（`ORD-404`），使用者先看到一個空殼頁面，才變成錯誤訊息；上一頁的瀏覽歷史也已經多了一筆指向空殼頁的記錄；`document.title` 與頁面內容也要自己協調。

`resolve` 反轉了順序：導覽流程中，**先**把資料備好，成功才啟用元件；失敗就留在原頁或導去別處。元件被建立的當下，資料已經在它的 input 裡了，不需要處理「還沒到」這個狀態。

## ResolveFn

resolver 是一個函式，回傳資料本身、`Promise` 或 `Observable`（取第一個值），同樣在 Injection Context 內執行。OrderDesk 的 resolver 抓訂單；訂單不存在或 API 失敗就導回列表：

```ts orders/order-resolver.ts
// orders/order-resolver.ts —— 進明細頁前先取得 Order；找不到就導回列表
import { inject } from '@angular/core';
import { RedirectCommand, ResolveFn, Router } from '@angular/router';
import { catchError, of } from 'rxjs';
import { OrderService } from './order.service';
import type { Order } from './order-model';

export const orderResolver: ResolveFn<Order | RedirectCommand> = (route) => {
  const router = inject(Router);

  return inject(OrderService)
    .get(route.paramMap.get('id')!)
    .pipe(catchError(() => of(new RedirectCommand(router.parseUrl('/orders')))));
};

// title 也可以是 ResolveFn：標題直接帶訂單編號
export const orderTitle: ResolveFn<string> = (route) =>
`訂單 ${route.paramMap.get('id')} | OrderDesk`;
```

路由上用 `resolve: { order: orderResolver }`，鍵名 `order` 就是資料在路由資料裡的名稱。因為已啟用 `withComponentInputBinding()`，元件只要有同名的 `order` input，資料就直接綁進去，不必讀 `ActivatedRoute.data`：

```ts orders/order-detail.ts
// orders/order-detail.ts —— order 由 resolver 提供
import { Component, computed, input } from '@angular/core';
import { RouterLink } from '@angular/router';
import type { Order } from './order-model';
import type { HasUnsavedChanges } from '../shared/unsaved-changes-guard';

@Component({
  selector: 'app-order-detail',
  imports: [RouterLink],
  template: `
    <a routerLink="/orders">回列表</a>
    <h1>訂單{{ order().id }}（{{ order().status }}）</h1>
    <ul>
      @for (item of order().items; track item.sku) {
        <li>{{ item.name }}×{{ item.qty }}：NT${{ item.price * item.qty }}</li>
      }
    </ul>
    <p>折扣 NT${{ order().discount }}，應付 NT${{ total() }}</p>
  `,
})
export class OrderDetail implements HasUnsavedChanges {
  // 與 resolve: { order: ... } 同名；由 withComponentInputBinding() 綁入
  readonly order = input.required<Order>();

  protected readonly total = computed(
  () => this.order().items.reduce((sum, i) => sum + i.price * i.qty, 0) - this.order().discount,
  );

  // 備註表單接上之後改成讀表單的 dirty()，見表單篇
  hasUnsavedChanges() {
    return false;
  }
}
```

到這裡，OrderDesk 的最終路由表是這樣（對照第一章的目標網址圖）：

```ts app.routes.ts
// app.routes.ts —— 最終版：守衛、resolve、懶載入、標題都在一份表裡
import { Routes } from '@angular/router';
import { OrderList } from './orders/order-list';
import { authGuard } from './auth/auth-guard';
import { orderResolver, orderTitle } from './orders/order-resolver';
import { unsavedChangesGuard } from './shared/unsaved-changes-guard';

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'orders' },
  {
    path: 'login',
    title: '登入 | OrderDesk',
    loadComponent: () => import('./login/login').then((m) => m.Login),
  },
  { path: 'orders', component: OrderList, canActivate: [authGuard], title: '訂單列表 | OrderDesk' },
  {
    path: 'orders/:id',
    canActivate: [authGuard],
    canDeactivate: [unsavedChangesGuard],
    resolve: { order: orderResolver },
    title: orderTitle,
    loadComponent: () => import('./orders/order-detail').then((m) => m.OrderDetail),
  },
  {
    path: '**',
    title: '找不到頁面 | OrderDesk',
    loadComponent: () => import('./not-found/not-found').then((m) => m.NotFound),
  },
];
```

用這份路由表跑「未登入開明細 → 被導去登入 → 按登入 → 回到明細」整條流程：

```text 輸出：登入後回到明細
按「以示範帳號登入」後 網址 /orders/ORD-1042 | title 訂單 ORD-1042 | OrderDesk
畫面: 訂單 ORD-1042（placed）／ 無線滑鼠 × 2：NT$ 1780／ 桌墊 × 1：NT$ 320／ 折扣 NT$ 100，應付 NT$ 2000
API 呼叫: GET /api/orders/ORD-1042
事件: NavigationStart → RoutesRecognized → GuardsCheckStart → ChildActivationStart → ActivationStart
 → GuardsCheckEnd → ResolveStart → ResolveEnd → RouteConfigLoadStart → RouteConfigLoadEnd
 → ActivationEnd → ChildActivationEnd → NavigationEnd
```

**解析**

- 事件順序證明了 resolve 在守衛之後、元件載入與啟用之前：`GuardsCheckEnd` → `ResolveStart` → `ResolveEnd` → 才是 `RouteConfigLoad`、`ActivationEnd`。
- 只打了一次 `GET /api/orders/ORD-1042`，而且是在畫面出現之前。元件拿到的 `order()` 是真實的 `Order`，不需要 `@if (order())` 守護，也不用處理 `undefined`。
- 登入後回到的網址正是守衛當初記下的 `state.url`，標題也由 `orderTitle` 這個 `ResolveFn` 在啟用前產生：資料與標題都來自同一個機制。
- 一個容易忽略的地方是 resolver 的泛型：回傳型別是 `Order | RedirectCommand`，因為失敗時它回傳的是一個「導覽指令」，不是 `Order`；`input.required<Order>()` 在實際成功導覽時一定收到 `Order`（`RedirectCommand` 會讓導覽被取代，不會綁進元件），所以元件那邊的型別只寫 `Order`。

## 錯誤處理：RedirectCommand 與 NavigationError

resolver 失敗有兩種處理策略。**第一種**，resolver 自己 `catchError`，回傳一個 `RedirectCommand`：Router 會取消目前導覽，改導向你指定的 `UrlTree`。用不存在的訂單 `ORD-404`（假後端回 404）：

```text 輸出：開 /orders/ORD-404
網址 /orders | 畫面: 訂單列表 / 全部 已下單 已出貨 / ORD-1041 placed / ORD-1042 placed / ORD-1043 shipped
事件: NavigationStart → RoutesRecognized → GuardsCheckStart → ChildActivationStart → ActivationStart
 → GuardsCheckEnd → ResolveStart → NavigationCancel
 → NavigationStart → RoutesRecognized → GuardsCheckStart → ChildActivationStart → ActivationStart
 → GuardsCheckEnd → ResolveStart → ResolveEnd → ActivationEnd → ChildActivationEnd → NavigationEnd
```

使用者最後停在 `/orders`，明細頁的元件完全沒有被建立。`RedirectCommand` 與守衛的 `UrlTree` 是同一類概念：從 resolver 裡導向，而不是丟錯誤。它比 `UrlTree` 多一個能力：第二個參數可以放 `NavigationBehaviorOptions`（例如 `{ replaceUrl: true }` 讓導向不在歷史留下一筆）；下面只用預設選項。

**第二種**，resolver 沒有處理錯誤，讓它自然拋出。這是最容易漏掉的情況：

```ts orders/order-resolver.wrong.ts
// 錯：沒處理失敗，API 掛掉時整個導覽失敗
export const orderResolverWrong: ResolveFn<Order> = (route) =>
inject(OrderService).get(route.paramMap.get('id')!);
```

把 resolver 換成一個直接 `error(new Error('API 掛了'))` 的版本，在 `/a` 頁面上導覽到 `/r`：

```text 輸出
navigate REJECTS: API 掛了
網址 /a | 畫面 B页
事件（最後一次導覽）：NavigationStart → RoutesRecognized → GuardsCheckStart → CAStart → AStart → GuardsCheckEnd
 → ResolveStart → NavigationError
```

- 導覽事件終止於 `NavigationError`，`router.navigateByUrl` 的 Promise 被 **reject**，丟出的就是 resolver 的錯誤。
- 使用者畫面沒變，網址也沒變，停在原頁；如果這個導覽是 `routerLink` 觸發的，沒有人 `await` 它，錯誤變成 console 裡的「未處理的 Promise 拒絕」。使用者看到的是「按了沒反應」。

全域的補救是 `withNavigationErrorHandler`：它在任何導覽出錯時被呼叫（Injection Context 內，可 `inject`），可以回傳一個 `RedirectCommand` 來改導向：

```ts app.config.ts
// 節錄：所有未處理的導覽錯誤，統一導到錯誤頁
provideRouter(
routes,
withComponentInputBinding(),
withNavigationErrorHandler(() => new RedirectCommand(inject(Router).parseUrl('/oops'))),
)
```

```text 輸出
withNavigationErrorHandler → 網址 /oops 畫面 找不到 ok= true
```

導覽錯誤被收斂成一個「正常的導向」，Promise 也不再 reject（`ok = true`）。實務分工：

- 預期內的失敗（找不到訂單、沒權限）：resolver 內 `catchError` 回傳 `RedirectCommand`，導去有意義的地方。
- 預期外的失敗（網路斷線、伺服器 500）：交給 `withNavigationErrorHandler` 統一導去錯誤頁、並記錄。
- 不要兩者都不做：那是最糟的使用者體驗。

## 導覽進行中的回饋：currentNavigation

resolver 與懶載入都會讓導覽花時間，使用者按下連結後，畫面沒有任何反應，會以為壞了。Router 的 `currentNavigation` 是一個 signal：導覽進行中是非 `null` 的 `Navigation` 物件，結束後是 `null`，可以直接拿來做全域的載入指示：

```ts app.ts
// 節錄：根元件加上全域進度提示
export class App {
  private readonly router = inject(Router);
  protected readonly navigating = computed(() => this.router.currentNavigation() !== null);
}
```

```html app.html
<!-- 節錄：aria-busy 讓輔助科技知道內容正在更新 -->
<main [attr.aria-busy]="navigating()">
  <router-outlet />
</main>
@if (navigating()) {
  <p role="status">載入中…</p>
}
```

```text 輸出：把網址導向 /login（含 chunk 載入）的過程中
導覽中 currentNavigation() 非 null? true
導覽後 currentNavigation() = null
```

舊的 `router.getCurrentNavigation()` 方法在 22.2.7 的型別註解是 `@deprecated 20.2`，建議改用 `currentNavigation` signal；舊程式碼裡在守衛或服務中呼叫 `getCurrentNavigation()` 的地方，現在都能用 signal 取代，並且可以直接放進 `computed`。

## 什麼時候重新執行 resolver

明細頁從 `ORD-1042` 換到 `ORD-1043` 時，元件被重用，但 resolver 會重新執行：訂單的 `order` input 也隨之更新。對照：

```text 輸出：同一個明細元件，換參數
h1: 訂單 ORD-1042（placed）
同一元件 換網址後 h1: 訂單 ORD-1043（shipped） | calls: GET /api/orders/ORD-1042 ; GET /api/orders/ORD-1043
```

兩次 API 請求，h1 跟著更新，沒有任何訂閱或手動刷新。這背後是路由設定的 `runGuardsAndResolvers`：它決定「在什麼變化下重新執行守衛與 resolver」。用一個會計數的 resolver，在三種設定下依序導覽到 `/o/1`、`/o/2`、`/o/2?s=x`：

```text 輸出（resolver 累計執行次數）
runGuardsAndResolvers=(預設 paramsChange)：/o/1→1 次，/o/2→2 次，加查詢參數→2 次
runGuardsAndResolvers=always：/o/1→1 次，/o/2→2 次，加查詢參數→3 次
runGuardsAndResolvers=paramsOrQueryParamsChange：/o/1→1 次，/o/2→2 次，加查詢參數→3 次
```

- 預設只在路徑參數改變時重跑：`/o/2` 換成 `/o/2?s=x`（只有查詢參數變了）時**不重跑**，計數維持 2。
- 如果 resolver 依賴查詢參數（例如列表頁的分頁、篩選），必須設成 `paramsOrQueryParamsChange` 或 `always`，否則換了篩選資料卻沒更新。
- `always` 連同一個網址的重複導覽也會重跑，通常只在你真的需要時才用；多數情況 `paramsOrQueryParamsChange` 就夠。

## resolve、元件內載入與路由資源

- **resolve**：資料是「這個畫面的必要條件」，沒資料就沒有意義（明細頁的訂單）。優點是元件不用處理空狀態、標題與錯誤導向集中；缺點是畫面在資料回來前不會出現，慢 API 會讓使用者面對一段空白。
- **元件內載入**：畫面本身有意義（列表有篩選列、標題、空狀態），資料晚點到沒關係，或者資料會因為使用者操作而一直改變（篩選、分頁、無限捲動）。元件用 `toSignal` 加 `switchMap`（本篇第二章列表的做法），畫面立刻出現，資料用骨架畫面或載入中狀態補上。
- 判斷法：問「沒有這份資料，這個頁面還有東西可以給使用者看嗎？」沒有就 resolve，有就元件內載入。OrderDesk 的明細頁是 resolve，列表頁是元件內載入。

22.2 的型別裡還有一組**開發者預覽**（`@developerPreview 22.2`）的新 API：`Route.resources`、`withRouterResources()`、`nonBlocking()`。它們把 `resource()`（signal 世代的資料載入）放進路由，並且可以標成「不阻塞導覽」，也就是讓一部分資料不必等。它們仍標在 `.d.ts` 的開發者預覽，API 也可能在後續版本調整，所以本篇不拿它們寫範例；等它脫離預覽、行為穩定再補一篇。

# 一次導覽的完整流程

守衛、懶載入、resolve 在一次導覽裡有固定先後順序，而且每一階段都會發出對應的 Router 事件。把事件序列對上真實情境，出問題時就能判斷該停在哪一站除錯。

## 事件序列

把前面所有事件串起來，一次成功的導覽（含守衛、resolve 與懶載入）依序是：

{% mermaid graph LR %}
A["NavigationStart<br/>開始導覽"] --> B["RoutesRecognized<br/>比對路由、套用 redirectTo"]
B --> C["GuardsCheckStart ~ End<br/>canMatch 之後的 canActivate 等守衛"]
C -->|"任一守衛回 false 或 UrlTree"| X["NavigationCancel<br/>UrlTree 則再開一次導覽"]
C -->|"全部放行"| D["ResolveStart ~ End<br/>resolve 與 title"]
D -->|"resolver 拋錯"| E["NavigationError"]
D --> F["RouteConfigLoadStart ~ End<br/>首次進入才載入 chunk"]
F --> G["ActivationStart ~ End<br/>建立或重用元件、綁定 input"]
G --> H["NavigationEnd<br/>更新網址與 title"]
classDef bad fill:#fdecea,stroke:#c62828,color:#000;
classDef good fill:#e8f5e9,stroke:#2e7d32,color:#000;
class X,E bad;
class H good;
{% endmermaid %}

圖上方沒有畫出的是 `canMatch` 與 `canDeactivate`：`canMatch` 在比對（`RoutesRecognized`）階段決定路由是否存在；`canDeactivate` 在 `GuardsCheck` 階段，問「離開的那一頁」同不同意。整段的結果只有四種：

- `NavigationEnd`：成功，網址更新。
- `NavigationCancel`：守衛擋下、被 `UrlTree`／`RedirectCommand` 取代、或被新的導覽取代；取消原因有明確的 `code`，本篇看過 `Redirect`（0）與 `SupersededByNewNavigation`（1）。
- `NavigationError`：沒有處理的錯誤（比對不到路由且沒有 `**`、resolver 拋錯、loader 失敗）。
- `NavigationSkipped`：導覽到目前網址，預設忽略。

## 一個情境走一遍

把本篇所有零件串起來，OrderDesk 客服在新分頁貼上同事傳來的連結 `/orders/ORD-1042`，依實際順序會發生這些事：

1. 瀏覽器載入主包，Angular 啟動，Router 讀到目前網址 `/orders/ORD-1042`，開始第一次導覽（`NavigationStart`）。
2. 路由表由上往下比對，`''` 的 `pathMatch: 'full'` 不符合，`login` 不符合，`orders` 不符合（它不是前綴比對的路徑），`orders/:id` 符合並取出 `id = ORD-1042`（`RoutesRecognized`）。
3. 守衛階段：`authGuard` 發現還沒登入，回傳指向 `/login?redirect=%2Forders%2FORD-1042` 的 `UrlTree`；這次導覽以 `NavigationCancel` 結束。此時 `canDeactivate`、resolver 與明細頁的 chunk 都沒有被碰到。
4. Router 立刻開始第二次導覽，比對到 `login`；它沒有守衛也沒有 resolver，下載 `Login` 的 chunk 並啟用，`document.title` 變成「登入 | OrderDesk」（`NavigationEnd`）。
5. 客服按登入，`AuthSession` 變成已登入，`safeRedirect()` 驗證 `redirect` 是站內路徑後，呼叫 `navigateByUrl('/orders/ORD-1042')`。
6. 第三次導覽：`authGuard` 放行，`unsavedChangesGuard` 不適用（第一次進入沒有「離開的元件」要問），resolver 打一次 `GET /api/orders/ORD-1042` 並成功，接著下載 `OrderDetail` 的 chunk，把 `order` 綁進 input，最後 `NavigationEnd`，標題變成「訂單 ORD-1042 | OrderDesk」。
7. 客服接著點「回列表」，離開明細頁：這時 `canDeactivate` 才會問 `hasUnsavedChanges()`；備註沒改就直接放行，進入 `/orders`，列表元件依 `status` input 打 `GET /api/orders`。

前面各章分別走過這條路上的每一段，包含守衛取消後的重新導向、`redirect` 還原、resolver 與 chunk 的順序。串成一整條路徑的最終結果是：登入後網址是 `/orders/ORD-1042`，畫面上有訂單內容與應付金額，API 只被呼叫一次。

## 用事件除錯

「按了連結沒反應」或「莫名其妙被導走」這類問題，最快的方式是直接看事件序列。這是一個暫時用的除錯訂閱，找到問題就拿掉：

```ts app.ts
// 暫時：把每個 Router 事件印出來，看導覽卡在哪一段
constructor() {
  inject(Router).events.subscribe((e) => console.log(e.constructor.name));
}
```

也可以在 `provideRouter` 加上 `withDebugTracing()`，Router 會自己把事件印進 Console，不用手寫訂閱；兩者都只適合開發階段。讀序列的方法：

- 序列停在 `GuardsCheckStart` 之後就 `NavigationCancel`：是守衛擋的，看守衛的回傳值。
- 序列有兩段 `NavigationStart`：中間發生了重新導向（`redirectTo`、守衛的 `UrlTree`、resolver 的 `RedirectCommand`）。
- 序列停在 `ResolveStart` 之後直接 `NavigationError`：resolver 拋錯。
- 根本沒有 `NavigationStart`：連結根本沒觸發導覽，檢查是不是少了 `RouterLink` import，或模板用了 `href` 而不是 `routerLink`。

# 怎麼選與常見錯誤

手上出現「要可分享網址」「要擋未登入」「要先抓資料」這類需求時，對應到哪一個 Router 機制；章末再把前面看過的壞掉情境收成對照，並寫出不要期待 Router 做什麼。

## 需求到機制

- 網址決定畫面、可分享、可重新整理：`Routes` 加 `<router-outlet />`，不要用 signal 切畫面。
- 識別「哪一筆」：路徑參數（`:id`）；描述「怎麼看」：查詢參數；兩者都用 `withComponentInputBinding()` 綁成 `input()`。
- 不一定會走到的畫面：`loadComponent`；一整個領域：`loadChildren`；不想讓一般使用者下載到管理區域的程式碼：加上 `canMatch`。
- 沒登入就不能看：`canActivate` 回傳 `UrlTree`，並在 `redirect` 帶原網址；同一個網址換不同畫面：`canMatch`；離開前確認：`canDeactivate`；整個區域共用檢查：`canActivateChild` 或掛在父路由的 `canActivate`。
- 畫面的必要資料：`resolve`；有骨架畫面也有意義的資料：元件內載入。
- 失敗的導向：預期內的在 resolver／守衛內處理，預期外的交給 `withNavigationErrorHandler`。
- 頁面標題：路由 `title`（需要資料時用 `ResolveFn`）。

## 常見錯誤對照

- 設定 `{ path: '', redirectTo: 'orders' }` 沒寫 `pathMatch`：啟動就丟 `NG04014`。補 `pathMatch: 'full'`。
- `**` 放在路由表中間：後面的路由全部永遠比對不到，畫面是「找不到頁面」。把它放最後。
- 沒有 `**` 兜底：壞網址導覽 reject `NG04002`。加一條 `**`。
- 在元件建構時讀 `route.snapshot.paramMap`：換參數時畫面不更新。改成 `input()` 綁定。
- `input('/orders')` 當查詢參數預設值：沒帶參數時 Router 綁入 `undefined`，預設值被蓋掉。型別寫成可為空，在讀取處用 `??`。
- 守衛 `navigate()` 加回傳 `false`：取消原因變成「被取代」，呼叫端的 Promise 是 `false`。改回傳 `UrlTree`。
- 守衛回傳 Observable 卻可能沒發值：導覽 reject `EmptyError`。每條分支都要發出結果。
- 導回網址直接用查詢參數：open redirect。只接受以單一 `/` 開頭的站內路徑。
- resolver 沒有 `catchError`：導覽 reject，使用者看到「按了沒反應」。預期內失敗用 `RedirectCommand`，其餘靠 `withNavigationErrorHandler`。
- resolver 依賴查詢參數卻用預設設定：換篩選時資料沒重抓。設定 `runGuardsAndResolvers: 'paramsOrQueryParamsChange'`。
- 以為守衛能保護資料：只能影響畫面，授權在後端。

## 不要期待的事

- Router 不會替你管理「這一頁的資料快取」。resolver 每次導覽（符合重跑條件時）都重打 API，要快取請放在服務層。
- 路由 `providers` 的實例不會因為離開而自動銷毀（除非用 `withAutoCleanupInjectors()` 搭配 reuse strategy 的設定）。要做到「離開就重置」的狀態，不要靠路由 `providers`，用元件 `providers` 才是跟著元件生命週期。
- 路由轉場動畫、捲動位置還原（`withInMemoryScrolling`）、`withViewTransitions` 等功能這裡不展開。
- `canMatch` 沒通過會落到後面的路由，使用者看到的是「找不到頁面」而不是「沒有權限」；要顯示「沒有權限」要自己設計一條路由。
- 路由表的順序就是產品行為：新增路由時，先想它會不會被前面的萬用字元或較寬鬆的路徑吃掉。

# 版本與支援說明

## 版本

- Angular 22.2.7：npm 上目前 `latest` 已經是 22.3.0（查詢日 2026-11-29）。本篇用的是 22.2.7，與 22.3.0 的差異本篇不逐項比對；Router 的公開 API 在 22.2 到 22.3 之間通常不會破壞，但「開發者預覽」那一組（`resources`、`withRouterResources`、`nonBlocking`）例外。
- TypeScript 6.0.3：Angular 22.2.7 的 peer 依賴範圍是 `>=6.0 <6.1`。TypeScript 7 與 Angular 22 的相容性不屬於本篇範圍，見 {% post_link typescript-7-angular-idioms TypeScript 7 的 Angular 應用篇 %}。
- RxJS 7.8.2、Node 24.21.0。

## 延伸閱讀

- 路由的官方文件：[Define routes](https://angular.dev/guide/routing/define-routes)、[Route guards](https://angular.dev/guide/routing/route-guards)、[Data resolvers](https://angular.dev/guide/routing/data-resolvers)、[Lazy-loaded routes](https://angular.dev/guide/routing/loading-strategies)
- 守衛與 resolver 內的 `inject()` 與路由 `providers` 的注入器階層：{% post_link angular-22-di 依賴注入 %}
- 登入頁的表單、驗證與 dirty 狀態：{% post_link angular-22-forms 表單 %}；攔截器與 401 處理：{% post_link angular-22-http HTTP 入門 %}

# 專有名詞中英對照

## 為什麼後台不能用 signal 切畫面

- 路由（Routing）
- 路由器（Router）
- 路由設定（Route configuration）
- 路由出口（Router outlet）
- 單頁應用（Single Page Application，SPA）
- 瀏覽歷史（Browser history）

## Routes 設定與路由參數

- 比對順序（First-match wins）
- 萬用字元路由（Wildcard route）
- 路徑比對策略（Path match strategy，`pathMatch`）
- 轉址（Redirect）
- 路徑參數（Route parameter）
- 查詢參數（Query parameter）
- 快照（Snapshot）
- 元件輸入綁定（Component input binding）
- 開放式轉址弱點（Open redirect）
- 連結作用中狀態（Active link）
- 巢狀路由（Nested routes）
- 版面元件（Layout component）
- 頁面標題（Page title）
- 路由網址樹（`UrlTree`）

## 懶載入

- 懶載入（Lazy loading）
- 分塊（Chunk）
- 動態匯入（Dynamic import）
- 預載（Preloading）
- 預載策略（Preloading strategy）
- 路由層級提供者（Route-level providers）
- 環境注入器（Environment injector）

## 路由守衛

- 守衛（Guard）
- 啟用守衛（`CanActivateFn`）
- 比對守衛（`CanMatchFn`）
- 子路由啟用守衛（`CanActivateChildFn`）
- 離開守衛（`CanDeactivateFn`）
- 導向指令（`RedirectCommand`）
- 導覽取消（Navigation cancel）
- 授權（Authorization）
- 驗證／認證（Authentication）

## resolve 與資料載入

- 資料解析器（Resolver）
- 解析函式（`ResolveFn`）
- 導覽錯誤（Navigation error）
- 導覽錯誤處理器（Navigation error handler）
- 目前導覽（Current navigation）
- 重新執行條件（`runGuardsAndResolvers`）
- 路由資源（Route resources）
- 開發者預覽（Developer preview）

## 一次導覽的完整流程

- 導覽事件（Router event）
- 導覽（Navigation）
- 除錯追蹤（Debug tracing）
