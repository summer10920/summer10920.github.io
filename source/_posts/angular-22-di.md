---
title: 'Angular 22.2.7 依賴注入：inject、providers 與 Injection Context'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - TypeScript
date: 2027-01-28 12:00:00
updated: 2027-01-28 12:00:00
---

![](assets/images/banner/angular.png)

OrderDesk 的訂單列表、訂單詳情、購物車徽章都要用到同一批 service，但「全站同一個實例」與「每個畫面各自一個實例」會產生完全不同的 bug。這一篇從「不用 DI 手刻會在哪裡壞掉」講起，接著把 `inject()`、Provider 與 Token 拆開，再說明 Injector 階層（環境注入器與元素注入器）如何決定「找到哪一個」，落到 OrderDesk 四個 service 的作用域決策，最後處理 Injection Context 的踩坑、Angular 22 新增的 `@Service()` 與 `injectAsync()`。閱讀順序：痛點 → inject 與 Provider → Injector 階層 → 作用域決策 → Injection Context → 新 API → 怎麼選 → 版本與名詞。

<!-- more -->

本系列共八篇：{% post_link angular-22-foundations 入門與專案 %} 先把框架跑起來；{% post_link angular-22-components 元件與模板 %} 與 {% post_link angular-22-signals 響應式狀態 %} 是畫面與狀態；本篇是依賴注入；{% post_link angular-22-routing 路由 %}、{% post_link angular-22-forms 表單 %}、{% post_link angular-22-http HTTP 入門 %} 各自一篇，{% post_link angular-22-production 專業實務 %} 收尾。Signals 的 `signal`／`computed`／`linkedSignal` 在本篇只當工具使用，細節見前一篇；型別面（Zod 驗證接縫、模板縮小）放在 {% post_link typescript-7-angular-idioms TypeScript 7 的 Angular 應用篇 %}。本篇假設你讀過入門篇，知道 `bootstrapApplication`、`ApplicationConfig` 與 Standalone。

{% note warning %}
**版本鎖定**
本篇鎖定 Angular 22.2.7，TypeScript 取 Angular 22 要求的 6.0.3（不是 7.x，原因見入門篇），RxJS 7.8.2。範例以編譯期／執行期會看到的原文為準；不依賴瀏覽器的部分（`Injector.create`、`TestBed`）可在 Node.js 直接跑。請在自己專案用 CLI 對照。
{% endnote %}

{% note info %}
**範例的跑法與錯誤訊息裡的底線**
有檔名的程式碼區塊都能存成同名檔案，放進 CLI 產生的 workspace（檔名採 2025 風格指南：`order-list.ts` 裡是 `OrderList`，不加 `Component` 後綴）。文中錯誤訊息裡的類別名稱會長得像 `_SessionService`，那個底線常是打包工具改寫類別名稱時加上的，不是 Angular 加的；認類別名稱即可。模板的雙花括號插值只出現在程式碼圍欄裡，避免 Hexo 把它吃掉。
{% endnote %}

本篇共用的領域型別，後面所有範例都從這份 import：

```ts order-model.ts
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export interface CartLine {
  sku: string;
  name: string;
  unitPrice: number;
  qty: number;
}

export interface OrderSummary {
  id: string;
  customer: string;
  status: OrderStatus;
  total: number;
  placedAt: string;
}

export interface Order extends OrderSummary {
  note: string;
  lines: readonly CartLine[];
}
```

# 為什麼 OrderDesk 需要依賴注入

不用 DI、只用「模組層級物件加 `new`」手刻服務層，很快會在設定替換、測試替身、單例壽命與草稿隔離四個地方壞掉。DI 接手的不是商業邏輯本身，而是「誰建立依賴、活多久、能不能換成另一份實作」。

## 手刻版：服務是模組裡的全域物件

你已經會 TypeScript 與模組，所以第一版很自然會這樣寫：設定是一個匯出的物件，API 類別由使用方自己 `new`，購物車是模組層級的單例，訂單備註的草稿也是模組層級的物件，每個面板從那裡讀寫。這份可在 Node.js 24 直接執行 `.ts`（不需要編譯）：

```ts order-desk-manual.ts
// order-desk-manual.ts —— 第一版：沒有 DI，服務是模組層級的物件，元件直接 import 或 new
export interface CartLine { sku: string; name: string; unitPrice: number; qty: number }
export interface OrderSummary { id: string; customer: string; total: number }

// 痛點一：設定寫死在模組裡，上線要改檔案
export const config = { apiBase: '/api' };

// 痛點二：OrderApi 由使用方自己 new，測試時想換成假的，只能改原始碼或動全域
export class OrderApi {
  base: string;
  constructor(base: string) { this.base = base; }
  list = async (): Promise<OrderSummary[]> => {
    // 真實專案這裡是 fetch(`${this.base}/orders`)；示範用固定資料
    return [{ id: 'A101', customer: '王小明', total: 3190 }];
  };
}

// 痛點三：購物車是模組層級單例，誰 import 都是同一份，而且沒有「結束」的時機
export const cart = {
  lines: [] as CartLine[],
  add(line: CartLine) { this.lines.push(line); },
  count() { return this.lines.reduce((n, l) => n + l.qty, 0); },
};

// 痛點四：「每張訂單一份草稿」想要隔離，結果還是模組層級的同一個物件
export const draft = { note: '' };
export function openPanel(orderId: string) {
  return { orderId, read: () => draft.note, write: (v: string) => { draft.note = v; } };
}

// ---- 用起來的樣子 ----
const api = new OrderApi(config.apiBase); // 列表頁自己 new
console.log('API base =', api.base);

const a101 = openPanel('A101');
const a102 = openPanel('A102');
a101.write('客人改地址');
console.log(`A101 備註=${a101.read()} | A102 備註=${a102.read()}`);

cart.add({ sku: 'K-01', name: '機械鍵盤', unitPrice: 2400, qty: 1 }); // 客服 A 下單
console.log('客服 A 登出前，購物車件數 =', cart.count());
// 客服 A 登出、客服 B 登入同一個分頁：沒有任何地方負責清掉 cart
console.log('客服 B 登入後，購物車件數 =', cart.count());
```

```bash terminal
node order-desk-manual.ts
```

```text
API base = /api
A101 備註=客人改地址 | A102 備註=客人改地址
客服 A 登出前，購物車件數 = 1
客服 B 登入後，購物車件數 = 1
```

**解析**

- 第二行是這份程式的第一個 bug：只在 A101 的面板輸入備註，A102 的面板也讀到「客人改地址」。`openPanel` 看起來每次都回傳一個新物件，但物件裡讀寫的 `draft` 是模組層級的同一份，所謂「每個面板一份」只是命名上的錯覺。
- 最後兩行是第二個 bug：沒有任何東西「擁有」`cart`，所以沒有任何東西知道什麼時候該清掉它。客服 A 登出後，客服 B 登入同一個分頁，仍然看到 A 的購物車件數。
- 編譯與執行都沒有任何警告。型別系統只管「值的形狀對不對」，不管「這個值應該活多久、被誰共用」。

## 四種痛：替換、設定、作用域、生命週期

這四種痛不是「寫得不夠小心」，而是做法本身沒有表達「這個依賴是誰的、活多久」的語言，所以隨功能長大只會更多：

- 替換：`OrderApi` 由使用方 `new`，使用方就綁死了實作。要在開發環境換成記憶體版、在測試換成假資料，只能改使用方的原始碼，或用模組 mock 工具改寫 `import`。後者是繞過語言的做法，每個測試框架的寫法都不同。
- 設定：`config.apiBase` 寫在模組裡，開發、測試、正式環境要不同值就得改檔案，或在建置時用字串取代。設定值到底由誰決定、在哪一個時間點決定，沒有地方可以宣告。
- 作用域：同一個類別想要「全站一份」還是「每個畫面一份」，手刻版只有一種答案，就是模組層級單例。想要隔離，就要自己發明工廠函式、自己管理它們的存活，上面的 `openPanel` 就是一次失敗的嘗試。
- 生命週期：模組層級的物件從 import 的那一刻活到分頁關閉。登出清理、元件銷毀時取消訂閱、功能區離開時釋放資源，全部要靠使用方記得呼叫。

這四種痛有一個共同的根：依賴的取得方式被寫死在「使用的那一行」。`new OrderApi(config.apiBase)` 同時決定了用哪個類別、用哪個設定、建立幾個、什麼時候建立。DI 的做法是把這四個決定從使用方抽走：使用方只宣告「我需要什麼」，其餘由別處決定。

## DI 接手的是哪一段

依賴注入（Dependency Injection，DI）把一件事拆成兩邊：使用方宣告需要的東西（一個類別或一個 token），另一邊的 Injector 負責回答「這個東西現在是哪一個實例」。「怎麼建立、建立幾個、放在哪一層」由 provider 設定決定，使用方不參與。

{% mermaid graph LR %}
C["使用方<br/>OrderList 元件"] -->|"inject(OrderService)<br/>宣告我需要什麼"| I["Injector<br/>找得到就給，找不到就建立"]
P["Provider 設定<br/>providedIn、providers<br/>決定建立幾個、放哪一層"] --> I
I -->|"回傳實例"| C
I -.->|"找不到"| E["NG0201<br/>No provider found"]

classDef user fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef cfg fill:#fff3cd,stroke:#664d03,color:#664d03
classDef core fill:#cfe2ff,stroke:#084298,color:#084298
classDef fail fill:#f8d7da,stroke:#842029,color:#842029
class C user
class P cfg
class I core
class E fail
{% endmermaid %}

綠色是你寫在元件裡的那一行 `inject()`，黃色是「放在哪一層」的決定，藍色是 Angular 執行階段。手刻版的四種痛，對應到圖裡就是：替換與設定由 provider 設定回答，作用域由「provider 放在哪一層」回答，生命週期由「那一層什麼時候銷毀」回答。後面三章依序把這張圖拆開：先講 `inject()` 與 provider 本身，再講層級，最後講哪個 service 該放哪一層。

# inject() 與 Provider

新程式碼用 `inject()` 在欄位初始化時宣告依賴，不再靠建構子參數。Token 決定「要什麼」，Provider 決定「給什麼」；`optional`、`self`、`skipSelf`、`host` 則控制往哪一層查找。下面先寫第一個 `OrderService`，再把這幾種形式拆開。

## 第一個 service：OrderService

OrderDesk 的訂單列表要查 API、訂單詳情要讀同一份 API、全域攔截器要讀登入權杖。這些都是元件或函式自己不該 `new` 的依賴。最常見的 service 長這樣：

```ts order.service.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, InjectionToken, inject } from '@angular/core';
import type { Order, OrderSummary } from './order-model';

// 帶 factory 的 token：沒人另外提供時，root 用這個預設值
export const API_BASE_URL = new InjectionToken<string>('API_BASE_URL', {
  providedIn: 'root',
  factory: () => '/api',
});

@Injectable({ providedIn: 'root' })
export class OrderService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = inject(API_BASE_URL);

  list = (status: string, keyword: string) =>
  this.http.get<OrderSummary[]>(`${this.baseUrl}/orders`, { params: { status, keyword } });

  get = (id: string) => this.http.get<Order>(`${this.baseUrl}/orders/${id}`);

  updateNote = (id: string, note: string) => this.http.patch<Order>(`${this.baseUrl}/orders/${id}`, { note });
}
```

應用端在啟動設定提供 `HttpClient` 與攔截器。攔截器是一個純函式，沒有建構子可以寫，所以只能用 `inject()`：

```ts auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { SessionService } from './session.service';

// 每個請求被攔到時才 inject，拿到當下的權杖
export const authInterceptor: HttpInterceptorFn = (req, next) =>
next(req.clone({ setHeaders: { Authorization: `Bearer ${inject(SessionService).token()}` } }));
```

```ts session.service.ts
import { Injectable, computed, signal } from '@angular/core';

export interface SessionUser {
  name: string;
  role: 'agent' | 'admin';
  token: string;
}

@Injectable({ providedIn: 'root' })
export class SessionService {
  private readonly user = signal<SessionUser | null>(null);
  readonly token = computed(() => this.user()?.token ?? '');
  readonly isAdmin = computed(() => this.user()?.role === 'admin');

  signIn = (u: SessionUser) => this.user.set(u);
  signOut = () => this.user.set(null);
}
```

```ts app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { routes } from './app.routes';
import { authInterceptor } from './auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

加上假的後端攔截器（回傳固定資料）後，`SessionService` 登入再呼叫 `OrderService.list('placed', '王')`，攔截器收到的請求是：

```text
GET /api2/orders?status=placed&keyword=%E7%8E%8B auth=Bearer tok-123
```

**解析**

- `Authorization` 標頭帶著 `Bearer tok-123`：`authInterceptor` 在請求被攔到的那一刻呼叫 `inject(SessionService)`，拿到的是已經登入的那個全站單例。攔截器函式每個請求都會被呼叫一次，所以每次都讀到當下的權杖，而不是啟動時的舊值。
- 網址是 `/api2/...` 而不是 `/api/...`，是因為啟動設定另外提供了 `API_BASE_URL`，蓋過了 token 自帶的預設值 `'/api'`。這個「後提供的蓋過先提供的」是下一章會細講的規則，這裡只需要看到：`OrderService` 的程式碼一個字都沒改，行為就換了。
- `OrderService` 沒有出現任何 `new`。它需要 `HttpClient` 與 `API_BASE_URL` 兩樣東西，就在欄位初始化時各寫一行 `inject()`；這兩行同時回答了「我依賴什麼」與「依賴從哪來不關我的事」。

## inject 與建構子參數對照

建構子參數注入是 Angular 早期唯一的寫法；`inject()` 是同一個機制的函式介面。對照看最清楚：

```ts order-list.legacy.ts
// 舊寫法：只供讀舊碼對照，本站新程式不這樣寫
@Component({ selector: 'app-order-list', template: '...' })
export class OrderListLegacy {
  constructor(
  private readonly orders: OrderService,
  private readonly router: Router,
  ) {}
}

// 新寫法：欄位初始化
@Component({ selector: 'app-order-list', template: '...' })
export class OrderList {
  private readonly orders = inject(OrderService);
  private readonly router = inject(Router);
}
```

兩種寫法產生的是同一個東西：元件被建立時，Angular 的 Injector 把兩個依賴解析出來交給它。選 `inject()` 的理由，是下面四件在實務上會碰到的事：

- 繼承不必轉傳。基底類別有兩個建構子依賴時，子類別的建構子要把它們全部列出再 `super(a, b)`；基底多加一個依賴，所有子類別都要改。欄位式 `inject()` 沒有這個問題，子類別什麼都不用動。
- 能用在函式裡。功能型守衛、攔截器、resolver 都是純函式，沒有建構子可寫，只能 `inject()`。上面的 `authInterceptor` 與下面的 `adminGuard` 就是這樣。
- 依賴可以彼此取用。欄位由上而下初始化，後面的欄位可以讀前面的（`OrderService` 的 `baseUrl` 依賴 token 就是例子），不需要把所有依賴塞進同一個參數列。
- 不需要參數裝飾器。建構子注入非類別 token 時要寫 `@Inject(TOKEN)`，寫在參數前面很吵；`inject(TOKEN)` 把 token 直接放在表達式裡，型別也自然推導成 token 的泛型。

繼承的差異用程式碼看更直接。下面是建構子寫法的基底與子類別，再下面是 `inject()` 寫法；兩份都能通過編譯，所以這是風格與維護成本的差異，不是對錯：

```ts order-store.legacy.ts
// 舊寫法：子類別要把基底的建構子參數全部轉傳
import { HttpClient } from '@angular/common/http';
import { Inject, Injectable } from '@angular/core';
import { API_BASE_URL } from './order.service';
import { SessionService } from './session.service';

@Injectable()
export class BaseStoreLegacy {
  constructor(
  protected readonly http: HttpClient,
  @Inject(API_BASE_URL) protected readonly baseUrl: string,
  ) {}
}

@Injectable({ providedIn: 'root' })
export class OrderStoreLegacy extends BaseStoreLegacy {
  constructor(
  http: HttpClient,
  @Inject(API_BASE_URL) baseUrl: string,
  private readonly session: SessionService,
  ) {
    super(http, baseUrl); // 基底多一個依賴，這裡與所有子類別都要跟著改
  }
}
```

```ts order-store.ts
// 新寫法：基底與子類別各自宣告自己要的，沒有轉傳
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { API_BASE_URL } from './order.service';
import { SessionService } from './session.service';

@Injectable()
export class BaseStore {
  protected readonly http = inject(HttpClient);
  protected readonly baseUrl = inject(API_BASE_URL);
}

@Injectable({ providedIn: 'root' })
export class OrderStore extends BaseStore {
  private readonly session = inject(SessionService); // 只寫自己多出來的那一個
}
```

接下來是只能用 `inject()` 的例子。功能型守衛是普通函式，在路由的環境注入器裡被呼叫，所以直接 `inject()`；以下守衛讓管理員才能載入 `/admin`，不是就導回訂單列表：

```ts admin.guard.ts
import { inject } from '@angular/core';
import { CanMatchFn, Router } from '@angular/router';
import { SessionService } from './session.service';

// 管理員才能載入 /admin；不是就導回訂單列表
export const adminGuard: CanMatchFn = () => inject(SessionService).isAdmin() || inject(Router).parseUrl('/orders');
```

**解析**

- 守衛函式有兩次 `inject()`，都寫在函式主體的同步段落裡，所以都在 Injection Context 內。這個條件是第五章的主題，現在先記住：寫在「Angular 呼叫你的那一刻」的同步部分就沒問題。
- 回傳 `inject(Router).parseUrl('/orders')` 是回傳一個 `UrlTree`，路由會把它當成「改導向」。路由守衛的回傳值與其他細節在 {% post_link angular-22-routing 路由 %}。

## Token 的三種型：類別、InjectionToken、抽象類別

`inject(X)` 的 X 叫 token，是 Injector 查找的鍵。有三種常見的型：

- 類別本身：`inject(OrderService)`。類別在執行期存在，所以可以直接當鍵；絕大多數 service 都是這種。
- `InjectionToken`：給「不是類別」的值，例如字串（`API_BASE_URL`）、設定物件、函式。它是一個執行期物件，泛型參數 `<string>` 只給 TypeScript 看，用 `inject(API_BASE_URL)` 得到的型別就是 `string`。
- 抽象類別：給「想要替換實作」的契約。TypeScript 的 `interface` 在編譯後不存在，所以不能當鍵；抽象類別編譯後仍然是一個執行期的類別，既能當型別、也能當鍵。

為什麼 `interface` 不行？因為 `inject()` 要的是一個「值」，而 TypeScript 的 `interface` 只存在於編譯期，輸出的 JavaScript 裡完全沒有它；`inject(OrderRepository)` 如果 `OrderRepository` 是 interface，TypeScript 會直接報錯，說它只能當型別使用。想用介面描述契約的人，要另外準備一個 `InjectionToken<OrderRepository>` 當鍵，介面管型別、token 管查找，各管一邊。兩種做法的取捨：

- `abstract class OrderRepository`：型別與鍵合一，最短；缺點是實作要 `extends` 它，不能用結構相容的任意物件。
- `interface OrderRepository` 加 `InjectionToken<OrderRepository>`：實作只要結構相容、不必 `extends`；缺點是多一個 token 常數要維護。
- 本站選擇：有「可替換的服務契約」時用抽象類別；只有「設定值或函式」時用 `InjectionToken`。

## Provider 的四種形式與 multi

`providers: [OrderService]` 是 `{ provide: OrderService, useClass: OrderService }` 的縮寫。完整形式有四種，每一種回答的是「這個 token 要怎麼變成值」：

- `useClass`：用某個類別建立，可以是另一個類別（替換實作）。
- `useValue`：直接給現成的值，例如設定物件或測試用的假資料。
- `useFactory`：用函式建立；函式在 Injection Context 內執行，所以可以在裡面 `inject()` 其他依賴。
- `useExisting`：別名，指向另一個已提供的 token；取到的是同一個實例，不是新建一個。

把這四種與 `multi` 放在啟動設定，再從 root 環境注入器讀出來：

```ts app.config.ts（節錄）
const VALIDATOR = new InjectionToken<string[]>('VALIDATOR');
const ALIAS = new InjectionToken<OrderService>('ALIAS');

providers: [
  provideOrderDesk({ apiBaseUrl: 'https://orderdesk.example.com/api' }),
  { provide: VALIDATOR, useValue: 'noteLength', multi: true },
  { provide: VALIDATOR, useValue: 'noEmoji', multi: true },
  { provide: ALIAS, useExisting: OrderService },
  // 同一個 token 後面再提供一次：後面的蓋過前面的
  { provide: API_BASE_URL, useFactory: () => `${inject(SessionService).isAdmin() ? '/admin' : ''}/api2` },
];
```

```text
API_BASE_URL（同 token 後面的 provider 覆蓋 useValue） => /api2
multi VALIDATOR => ["noteLength","noEmoji"]
useExisting 別名同一個實例 => true
```

**解析**

- `API_BASE_URL` 先被 `provideOrderDesk` 以 `useValue` 提供成 `https://orderdesk.example.com/api`，後面又被 `useFactory` 提供一次，最後取到的是後者（`/api2`）。同一層的 `providers` 陣列，同一個 token 重複提供時，後面的贏。這是刻意的設計：讓應用端最後再覆蓋函式庫或預設值。
- `useFactory` 裡可以呼叫 `inject(SessionService)`，是因為工廠函式是在 Injection Context 內被呼叫的；它讀到的是建立當下的狀態（這裡未登入，所以不是 `/admin`）。要注意工廠函式只執行一次，之後 `SessionService` 變成管理員也不會重算；需要「隨狀態變動」的值，要提供一個 signal 或函式，不要提供算好的字串。
- `multi: true` 讓同一個 token 收集成陣列，順序就是提供的順序。Angular 自己的 `ENVIRONMENT_INITIALIZER`（22.2.7 的型別標為 deprecated，新寫法是下一章的 `provideEnvironmentInitializer`）就是這種型：每個 `provide…` 函式都能各自塞一筆初始化函式進去，互不覆蓋。你自己的外掛點（例如「備註驗證規則」清單）也適合這樣設計：新增規則就多提供一筆，不必改既有程式碼。
- `useExisting` 取回的實例與 `OrderService` 嚴格相等（`true`）。別名不會新建一份；對照 `useClass: OrderService`，那是用同一個類別再建立一個新實例。

## inject 的選項：optional、self、skipSelf、host

`inject(Token, options)` 的第二個參數決定「怎麼找」：

- `optional: true`：找不到不丟錯，回傳 `null`。
- `self: true`：只看目前這個節點自己的 Injector，不往上找。
- `skipSelf: true`：跳過自己，從父層開始找。
- `host: true`：找到宿主元件的邊界為止；在環境注入器上沒有作用。

先看 `optional`。OrderDesk 的「儲存備註」工具列，在訂單詳情裡有草稿 store 可用，在列表裡沒有。工具列用 `optional` 同時支援兩種位置：

```ts note-toolbar.ts
import { Component, inject } from '@angular/core';
import { OrderDraftStore } from './order-draft.store';

@Component({
  selector: 'app-note-toolbar',
  template: `
    @if (draft) {
      <button type="button" [disabled]="!draft.dirty()" (click)="draft.save()">儲存備註</button>
    }
  `,
})
export class NoteToolbar {
  // 沒有任何上層提供草稿 store 時是 null，不報錯
  protected readonly draft = inject(OrderDraftStore, { optional: true });
}
```

`self`、`skipSelf`、`host` 要看「元件樹上的注入器」才看得出差別。下面用三層對照：`Top` 提供 `LEVEL = 'top'`，裡面放 `Mid`（提供 `'mid'`）與 `LeafOwn`（提供 `'own'`），`Mid` 裡面放 `Leaf`（自己沒提供）。每個元件把四種查法的結果印在畫面上：

```ts flags.ts
import { Component, InjectionToken, inject } from '@angular/core';

const LEVEL = new InjectionToken<string>('LEVEL');

@Component({ selector: 'app-leaf', template: `default={{ d }} | self={{ s }} | skipSelf={{ k }} | host={{ h }}` })
class Leaf {
  d = inject(LEVEL);
  s = inject(LEVEL, { self: true, optional: true }) ?? 'null';
  k = inject(LEVEL, { skipSelf: true });
  h = inject(LEVEL, { host: true, optional: true }) ?? 'null';
}

@Component({ selector: 'app-mid', imports: [Leaf], providers: [{ provide: LEVEL, useValue: 'mid' }], template: `<app-leaf />` })
class Mid {}

@Component({ selector: 'app-leaf-own', providers: [{ provide: LEVEL, useValue: 'own' }], template: `default={{ d }} | self={{ s }} | skipSelf={{ k }}` })
class LeafOwn {
  d = inject(LEVEL);
  s = inject(LEVEL, { self: true, optional: true }) ?? 'null';
  k = inject(LEVEL, { skipSelf: true });
}

@Component({ selector: 'app-flags', imports: [Mid, LeafOwn], providers: [{ provide: LEVEL, useValue: 'top' }], template: `<app-mid /><app-leaf-own />` })
class Flags {}
```

```text 畫面
default=mid | self=null | skipSelf=mid | host=null
default=own | self=own | skipSelf=top
```

**解析**

- 第一行是 `Leaf`（在 `Mid` 底下，自己沒提供）。預設查法往上找，找到 `Mid` 提供的 `mid`；`self` 只看自己，自己沒提供，所以 `optional` 回 `null`；`skipSelf` 從父層開始，同樣是 `mid`（因為它自己本來就沒有，跳過自己等於沒跳）。
- `host=null` 是這組實驗裡最容易誤會的一格：`host: true` 的邊界是「這個元件的宿主元素」。`Leaf` 是元件，它的邊界就在自己的宿主元素上，`Mid` 在邊界之外，所以找不到。`host` 的設計對象是 directive：directive 附在某個元素上，往上最多找到「放這個元素的宿主元件」為止。
- 第二行是 `LeafOwn`（自己提供了 `own`）。預設與 `self` 都是 `own`；`skipSelf` 跳過自己，往上拿到 `Top` 的 `top`，不是 `mid`，因為 `LeafOwn` 與 `Mid` 是兄弟，不在彼此的祖先鏈上。這是 `skipSelf` 的典型用途：元件想以「父層的同款服務」為基礎，再包一層自己的版本。
- 為了看清楚 `host`，再用一個 directive 對照。`HostComp` 用 `viewProviders` 提供 `LV`，它的模板裡有 `<span probe>`；`probe` directive 有兩個查詢：`LV`（提供在宿主元件上）與 `OUTER`（只提供在更外層的 `Outer` 元件）：

```text directive 執行結果
LV（host 的 viewProviders）host:true → viewProviders of host | 一般 → viewProviders of host
OUTER（更外層 providers）host:true → null | 一般 → providers of outer
```

- `host: true` 找得到宿主元件自己的 provider（包含 `viewProviders`），找不到再外一層的 `Outer`；一般查法兩個都找得到。所以 `host` 的意義是「限制只在宿主元件之內找」，用在 directive 要求「必須由使用它的元件提供」的依賴時，避免不小心吃到更外層同名的東西。
- 這四個選項在實務上的頻率：`optional` 最常用；`skipSelf` 偶爾（包裝父層服務）；`self` 與 `host` 很少，主要出現在寫函式庫或 directive 時。看不懂不必硬記，遇到「為什麼拿到的不是我想要的那一個」時回來查這一節。

# Injector 階層：環境注入器與元素注入器

依賴不是憑空出現的，而是沿著 Injector 階層往上找。`providedIn: 'root'`、路由 `providers`、元件 `providers` 落在不同層，壽命也不同；同一個 token 在多層都有提供時，離使用方最近的那一份會贏。

## 兩棵樹與解析順序

Angular 有兩棵 Injector 樹，它們同時存在，各有不同的設定入口：

- 元素注入器（Element Injector）：跟著元件與 directive 的樹走，用元件或 directive 的 `providers` 與 `viewProviders` 設定。畫面上每個元件實例都有自己的元素注入器位置。
- 環境注入器（Environment Injector）：跟著應用與路由走，用 `app.config.ts` 的 `providers`、`providedIn: 'root'`、路由設定的 `providers` 設定。

元件要找依賴時，先沿元件樹往上看每一層的元素注入器；找不到，再看它所屬的環境注入器（路由層 → root → 平台層）；全部沒有，丟 `NG0201`（No provider found）。這個順序是理解所有作用域規則的關鍵：

{% mermaid graph LR %}
A["元件自己<br/>providers／viewProviders"] --> B["父元件<br/>providers"]
B --> C["路由環境<br/>Route.providers"]
C --> D["Root 環境<br/>providedIn root、app.config"]
D --> E["平台層"]
E --> F["沒有 provider<br/>NG0201"]

classDef near fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef mid fill:#fff3cd,stroke:#664d03,color:#664d03
classDef far fill:#cfe2ff,stroke:#084298,color:#084298
classDef fail fill:#f8d7da,stroke:#842029,color:#842029
class A,B near
class C mid
class D,E far
class F fail
{% endmermaid %}

綠色是元素注入器那一側（越靠近元件越優先），黃色與藍色是環境注入器那一側。同一個類別如果在元件與 root 都提供，元件拿到的是自己那一份，因為先找到的先贏。「越靠近元件的提供者，優先度越高，也越窄」這句話，下面三節會各用一個實驗確認。

找不到時，不同注入器的 `Source` 欄位會這樣說：

```text 執行結果訊息
元件缺 provider（類別 token）：
NG0201: No provider found for `NoProv`. Source: Environment Injector. Find more at https://v22.angular.dev/errors/NG0201

元件缺 provider（InjectionToken）：
NG0201: No provider found for `InjectionToken SECRET`. Source: Environment Injector. Find more at https://v22.angular.dev/errors/NG0201

單純 Injector.create 建出的注入器：
NG0201: No provider found for `NoProv`. Find more at https://v22.angular.dev/errors/NG0201
```

**解析**

- 類別 token 顯示類別名稱，`InjectionToken` 則顯示 `InjectionToken` 加上你建立時給的描述字串（`new InjectionToken<string>('SECRET')` 的 `'SECRET'`）。這就是為什麼建立 token 時一定要寫描述：沒寫描述，錯誤訊息只會告訴你缺的是一個 `InjectionToken`，要自己去翻是哪一個。
- `Source: Environment Injector` 告訴你最後一層找的是環境注入器；用 `Injector.create` 建出來的簡單注入器沒有這個欄位。入門篇看到的訊息也是同一個格式。
- 22.2.7 的錯誤物件，`name` 是 `ɵNotFound`、`code` 是 `-201`。舊教學常見的字串 `NullInjectorError: No provider for X!` 在這個版本裡已經不是訊息格式，搜尋時用 `NG0201` 比較準。
- 這是**執行期**錯誤，不是編譯期：`ngc` 看不出某個 `inject(X)` 有沒有 provider，只有真的建立到那個元件才會炸。新增 `inject(X)` 時要立刻確認 `X` 有自動提供（`providedIn: 'root'`），或在某處 `providers` 列出。

## 應用層：providedIn root、app.config 與 provide 函式

`@Injectable({ providedIn: 'root' })` 是預設選擇，意思是「這個類別自動提供在 root 環境注入器」：

- 整個應用共用一個實例（單例），而且是第一次被注入時才建立，不是啟動時。
- 可搖樹優化（tree-shaking）：沒有任何地方 `inject` 它，建置時整個類別會被丟掉。
- 不必在 `app.config.ts` 手動登記。

「第一次被注入才建立」用會印出建構訊息的 `LazyOne` 可見：啟動之後它還沒出現；再用 `runInInjectionContext` 連續兩次 `inject(LazyOne)`：

```text 執行結果
 [LazyOne] 建立（有人 inject 才會到這）
```

只有一行，而且是在第一次 `inject` 時才出現；第二次拿到同一個實例，沒有再建立。這個「用到才建立」同時是優點（不用的不花成本）與陷阱：如果一個 service 的建構子裡有副作用（例如 `effect`、訂閱、寫 `localStorage`），而整個應用都沒有人注入它，那些副作用永遠不會發生。

### 需要啟動時就建立：provideAppInitializer

OrderDesk 的 `CartPersistence` 就是這樣：它在建構時建立一個 `effect`，把購物車寫進 `localStorage`。沒有任何畫面直接 `inject` 它，所以如果不特別處理，它永遠不會被建立：

```ts cart.store.ts
import { Injectable, computed, effect, inject, signal } from '@angular/core';
import type { CartLine } from './order-model';

@Injectable({ providedIn: 'root' })
export class CartStore {
  readonly lines = signal<readonly CartLine[]>([]);
  readonly count = computed(() => this.lines().reduce((n, l) => n + l.qty, 0));

  add = (line: CartLine) => this.lines.update((ls) => [...ls, line]);
  clear = () => this.lines.set([]);
}

// 把購物車寫進 localStorage；這個 effect 在建構時建立，所以「有人 inject 它」才會開始運作
@Injectable({ providedIn: 'root' })
export class CartPersistence {
  private readonly cart = inject(CartStore);

  constructor() {
    effect(() => localStorage.setItem('orderdesk.cart', JSON.stringify(this.cart.lines())));
  }
}
```

要讓它在啟動時就被建立，用 `provideAppInitializer`，函式裡 `inject` 它一次，只為了讓它被建立：

```ts app.config.ts
import { ApplicationConfig, inject, provideAppInitializer } from '@angular/core';
import { CartPersistence } from './cart.store';

export const appConfig: ApplicationConfig = {
  providers: [
    provideAppInitializer(() => {
      inject(CartPersistence); // 只為了讓它被建立
    }),
  ],
};
```

兩份啟動設定各跑一次：根元件加兩筆購物車明細（鍵盤 1、滑鼠 2），等應用穩定後讀 `localStorage`：

```text 執行結果
沒有 initializer：徽章 3 | localStorage = null
有 provideAppInitializer：徽章 3 | localStorage = [{"sku":"K-01","name":"機械鍵盤","unitPrice"…
```

**解析**

- 兩種設定下畫面徽章都是 3，因為根元件自己 `inject(CartStore)`；差別只在 `CartPersistence`。沒有 initializer 時，`localStorage` 是 `null`，持久化的 `effect` 從來沒被建立，使用者重新整理後購物車就是空的，而且沒有任何錯誤訊息。
- 有 initializer 時，啟動階段就 `inject(CartPersistence)`，effect 隨之建立，加明細後 `localStorage` 就有內容。
- 這個 bug 的難纏之處：開發時你通常在別的畫面也 `inject` 了 `CartPersistence`（例如寫在某個元件裡測試），所以看不出來；上線後換了畫面組合才爆。凡是「靠建構時副作用運作」的 root service，都要有一個明確負責建立它的地方。

`provideAppInitializer` 的初始化函式在 Injection Context 內執行，函式可以是非同步的，Angular 會等它完成才完成啟動。用 `await sleep(60)` 的初始化函式可見：`bootstrapApplication` 回傳的 Promise 在至少 60 毫秒後才 resolve。這適合「必須先拿到設定檔或登入狀態，才能顯示畫面」的需求；代價是啟動變慢，所以只放真的卡畫面的工作。與它長得很像的 `provideEnvironmentInitializer` 只執行函式，不等待，適合「單純建立某個服務」。啟動順序是環境初始化器先、應用初始化器後：

```text 執行結果
 [envInitializer] 執行
 [initializer] 執行，inject(CartPersistence)：
 [CartPersistence] 建立
```

### 設定型提供者：provideXxx 函式

需要在應用層放「設定型」的提供者時，把它包成函式，這是 Angular 內建 `provideRouter`、`provideHttpClient` 的同一種模式：

```ts order-desk.provider.ts
import { EnvironmentProviders, makeEnvironmentProviders } from '@angular/core';
import { API_BASE_URL } from './order.service';

export interface OrderDeskConfig {
  apiBaseUrl: string;
}

export const provideOrderDesk = (config: OrderDeskConfig): EnvironmentProviders =>
makeEnvironmentProviders([{ provide: API_BASE_URL, useValue: config.apiBaseUrl }]);
```

```ts app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideOrderDesk({ apiBaseUrl: 'https://orderdesk.example.com/api' }),
    // ...
  ],
};
```

為什麼回傳型別是 `EnvironmentProviders` 而不是普通的 `Provider[]`：`makeEnvironmentProviders` 把提供者「標記」成只能放在環境注入器的設定裡。故意放進元件的 `providers` 時有兩道結果：編譯期直接報 `TS2322: Type 'EnvironmentProviders' is not assignable to type 'Provider'`；用 `as any` 硬繞過型別，執行期會得到 `NG0207: Invalid providers present in a non-environment injector. 'EnvironmentProviders' can't be used for component providers.`。這是兩道防呆，確保「只該在應用層設定一次」的東西不會被誤放到元件層。

## 路由 providers：壽命與可見範圍

路由設定的 `providers` 會替該路由（與它的子路由）建立一個環境注入器。適合「只有這個功能區要用」的 service，例如管理區的稽核紀錄：

```ts admin.routes.ts
import { Routes } from '@angular/router';
import { AuditLogService } from './audit-log.service';

export const adminRoutes: Routes = [
  {
    path: '',
    providers: [AuditLogService],
    children: [
      { path: 'audit', loadComponent: () => import('./audit-page').then((m) => m.AuditPage) },
      { path: 'prices', loadComponent: () => import('./price-page').then((m) => m.PricePage) },
    ],
  },
];
```

```ts app.routes.ts
import { Routes } from '@angular/router';
import { adminGuard } from './admin.guard';

export const routes: Routes = [
  { path: 'orders', loadComponent: () => import('./order-list').then((m) => m.OrderList) },
  { path: 'admin', canMatch: [adminGuard], loadChildren: () => import('./admin/admin.routes').then((m) => m.adminRoutes) },
];
```

這個設計的好處是：`AuditLogService` 屬於 `/admin` 區，一般客服根本不會載入它，也不會汙染 root。接下來要確認壽命：使用者離開 `/admin` 之後，這個 service 會被銷毀嗎？再回來是同一個實例還是新的？下面讓 `AuditLog` 在建構與 `ngOnDestroy` 時各印一行，`/admin` 底下有 `audit` 與 `prices` 兩頁，各自 `inject(AuditLog)` 並把實例編號印在畫面上；另外路由上也提供了一個 `Greeter` 的覆蓋版：

```ts rt3.ts（節錄）
let seq = 0;
@Injectable()
class AuditLog implements OnDestroy {
  id = ++seq;
  constructor() { console.log(`[AuditLog #${this.id}] 建立`); }
  ngOnDestroy() { console.log(`[AuditLog #${this.id}] ngOnDestroy`); }
}

@Injectable({ providedIn: 'root' })
class Greeter { who() { return 'root 版'; } }
@Injectable()
class FakeGreeter extends Greeter { override who() { return '路由覆蓋版'; } }

const routes: Routes = [
  { path: 'home', component: Home },
  {
    path: 'admin',
    providers: [AuditLog, { provide: Greeter, useClass: FakeGreeter }],
    canActivate: [g1], resolve: { r: r1 }, canActivateChild: [gc],
    children: [{ path: 'audit', component: AuditPage }, { path: 'prices', component: PricesPage }],
  },
];
```

```text 執行結果（依序操作）
 [AuditLog #1] 建立
 /admin/audit → audit log#1 / 路由覆蓋版
 /admin/prices → prices log#1
 離開 /admin 前往 /home
 /home → home / root 版 （路由外拿到 root 版）
 再進 /admin/audit
 → audit log#1 / 路由覆蓋版
 守衛／resolver 看到： canActivate 看到 AuditLog#1 ; canActivateChild /admin/audit ; resolve 看到 AuditLog#1 ; ...
```

**解析**

- `AuditLog` 只建立了一次（`#1`），在 `audit` 與 `prices` 兩頁之間共用。`providers` 掛在父路由上，子路由共用同一個環境注入器。
- 離開 `/admin` 之後，**沒有**印出 `ngOnDestroy`；再回來仍然是 `#1`，沒有新的建構。結論：路由的環境注入器預設不會在離開時銷毀，它跟著路由設定（Route 物件）活著，下次進入重用同一份。要「每次進畫面都是全新狀態」不能靠路由 `providers`，要用下一節的元件 `providers`。
- `Greeter` 在路由 providers 裡被 `FakeGreeter` 覆蓋：`/admin` 底下拿到「路由覆蓋版」，路由外的 `/home` 仍然是 root 版。這是「越近越優先」的環境注入器版本。
- 守衛與 resolver 也在這個路由的環境注入器裡被呼叫：`canActivate` 與 `resolve` 的函式裡 `inject(AuditLog)` 都拿到 `#1`，也就是路由自己提供的那個。所以路由 `providers` 不只服務元件，也服務這條路由上的守衛與 resolver。`canActivateChild` 則對每個子路由各被呼叫一次（依序出現 `/admin/audit`、`/admin/prices`）。
- 要注意這是路由設定上直接寫 `providers` 的行為；用 `loadChildren` 載入的子路由檔案也一樣，用 `loadChildren` 回傳 `[{ path: '', providers: [AuditLog], children }]` 時，同樣是第一次進入建立 `#1`，切到 `/home` 再回來仍是同一份。

### 選用：withAutoCleanupInjectors

預設不銷毀，對有狀態的 service 就是潛在的洩漏：管理員離開 `/admin` 後，稽核紀錄留在記憶體裡。Angular 22.2 在型別裡標為公開 API 的 `withAutoCleanupInjectors()` 讓路由在離開時銷毀不再需要的環境注入器：

```ts app.config.ts
import { provideRouter, withAutoCleanupInjectors } from '@angular/router';

providers: [provideRouter(routes, withAutoCleanupInjectors())];
```

同一組路由加上這個 feature（不另外覆寫重用策略）：

```text 執行結果
 [AuditLog #1] 建立
 → audit log#1
 離開
 [AuditLog #1] ngOnDestroy
 → home
 再進
 [AuditLog #2] 建立
 → audit log#2
```

離開時 `AuditLog #1` 收到 `ngOnDestroy`，再進入是全新的 `#2`。細節：22.2.7 的 `RouteReuseStrategy` 有選用方法 `shouldDestroyInjector(route)`，內建 `BaseRouteReuseStrategy` 永遠回傳 `true`，所以只開 feature 就生效；要「只銷毀某些路由的 injector」時，繼承並覆寫（例如 `!!route.providers`）。這個 API 在 `withExperimentalAutoCleanupInjectors` 這個舊名稱上標為 deprecated，新程式只用 `withAutoCleanupInjectors`。

取捨：預設行為（不銷毀）對無狀態或願意跨進入共用的 service 完全沒問題，而且少了重建成本；需要「離開就釋放」的有狀態 service（持有大型資料、WebSocket、計時器）才開這個 feature，並在 service 的 `ngOnDestroy` 或 `DestroyRef.onDestroy` 裡清理。

## 元件 providers 與 viewProviders

元件的 `providers` 讓「每個元件實例一份」：同一個元件在畫面上放兩個，就有兩份 service，各自隨元件建立與銷毀。

```ts order-detail-panel.ts
import { Component, OnInit, inject, input } from '@angular/core';
import type { Order } from './order-model';
import { OrderDraftStore } from './order-draft.store';
import { NoteToolbar } from './note-toolbar';

@Component({
  selector: 'app-order-detail-panel',
  imports: [NoteToolbar],
  providers: [OrderDraftStore], // 每個面板一份草稿
  template: `
    <h3>{{ order().id }}｜{{ order().customer }}</h3>
    <textarea [value]="draft.note()" (input)="draft.note.set($any($event.target).value)"></textarea>
    <app-note-toolbar />
  `,
})
export class OrderDetailPanel implements OnInit {
  readonly order = input.required<Order>();
  protected readonly draft = inject(OrderDraftStore);

  // input.required 在建構子裡還讀不到，所以在 ngOnInit 初始化草稿
  ngOnInit() {
    this.draft.load(this.order());
  }
}
```

`providers` 與 `viewProviders` 的差別在於可見範圍：`providers` 讓元件自己、模板裡的子元件，以及以 `<ng-content>` 投影進來的內容都看得到；`viewProviders` 只讓元件自己的模板（view）看得到，投影進來的內容看不到。用一個探針元件 `Probe` 把「注入到什麼」印在畫面上，最直接：

```ts probe.ts
const TAG = new InjectionToken<string>('TAG');

@Component({ selector: 'app-probe', template: `{{ v }}` })
class Probe { v = inject(TAG, { optional: true }) ?? 'null'; }

@Component({
  selector: 'app-host-p', imports: [Probe],
  providers: [{ provide: TAG, useValue: 'providers' }],
  template: `view=<app-probe /> content=<ng-content />`,
})
class HostP {}

@Component({
  selector: 'app-host-vp', imports: [Probe],
  viewProviders: [{ provide: TAG, useValue: 'viewProviders' }],
  template: `view=<app-probe /> content=<ng-content />`,
})
class HostVp {}

// 使用方：把另一個 <app-probe /> 投影進宿主
@Component({ selector: 'app-proj-p', imports: [HostP, Probe], template: `
  <app-host-p>
    <app-probe />
  </app-host-p>
  ` })
  class ProjP {}
  @Component({ selector: 'app-proj-vp', imports: [HostVp, Probe], template: `
    <app-host-vp>
      <app-probe />
    </app-host-vp>
    ` })
    class ProjVp {}
```

```text 執行結果畫面文字
providers : view=providers content=providers
viewProviders: view=viewProviders content=null
```

**解析**

- 兩種宿主的 `view=` 部分都找得到，因為模板裡直接寫的 `<app-probe />` 屬於宿主的 view。
- `content=` 是使用方投影進來的探針。`providers` 版找得到（`providers`），`viewProviders` 版找不到（`null`）。投影內容在元件樹上雖然被畫在宿主裡面，但它宣告的位置在使用方的模板，所以它的父層是使用方；`providers` 會「對內容也可見」是 Angular 特別的規則，`viewProviders` 則刻意把這個規則關掉。
- 什麼時候用 `viewProviders`：你想把 service 藏起來，不讓使用方投影進來的內容誤用，例如一個 `Tabs` 元件的內部協調 service。絕大多數情況用 `providers` 就夠，不需要刻意區分。

## 覆蓋與就近原則

把三種層級放在一起，完整的規則可以用兩句話收斂：同一層內，同一個 token 重複提供，後者蓋過前者（前面 `API_BASE_URL` 的 `useValue` 與 `useFactory`）；不同層之間，離使用方近的層先被找到。實驗結果整理成對照，能看出為什麼作用域一旦搞錯，「不會有任何警告」：

- 元件 `providers` 蓋過路由 `providers`，路由 `providers` 蓋過 root，都是靜默的。你以為在用全站那份，其實拿到的是某一層的另一份，畫面上只會看到「兩個面板互相影響」或「兩個面板互不影響」其中一種，錯放時 Angular 不會警告。
- 反過來，想在測試裡蓋掉某個服務，也是利用這個規則：在 `TestBed` 的 providers 提供假的，比 `providedIn: 'root'` 的真實作更優先（第五章的測試一節會跑）。
- 要確認「現在拿到的是哪一份」，最直接的辦法是在 service 裡放一個遞增的編號（本章實驗都這樣做），開發時印出來或顯示在畫面角落，一眼就能看出兩個畫面是不是同一個實例。

# OrderService 與相關 service 的作用域

OrderDesk 的四個 service 要依「有沒有狀態、誰要共用、離開畫面後還要不要留著」決定放哪一層。放錯時通常不會編譯失敗，只會在畫面上看到兩個面板互相影響、或登出後狀態還在。下面先做決策，再看單例代價、銷毀時機與可替換實作。

## 四個 service 的決策

OrderDesk 目前有這四個 service，各自的特性決定放哪一層：

- `OrderService`：只包 HTTP，沒有狀態，所有地方行為一致 → `providedIn: 'root'`。
- `CartStore`：購物車徽章與側邊面板要看同一份 → `providedIn: 'root'`。同一個客服的整個工作階段共用一份；登出要主動清空，見下面的單例一節。
- `OrderDraftStore`：每張訂單的備註草稿，同時開兩張就要兩份 → 元件 `providers`。
- `AuditLogService`：只有 `/admin` 區用 → 路由 `providers`。

判斷用三個問題，依序問：

1. 它有沒有「會因為使用者操作而改變」的狀態？沒有 → `providedIn: 'root'`（無狀態 service 全站共用最省）。
2. 有狀態的話，這份狀態要不要「所有畫面共用」？是 → `providedIn: 'root'`。
3. 否的話，是「每個功能區一份」還是「每個元件實例一份」？前者路由 `providers`，後者元件 `providers`。

這三個問題對照第一章的手刻版，正好是那四種痛的解法：第一個問題把「替換與設定」留給 provider，第二與第三個問題把「作用域」變成一個可以宣告的決定，下一節的銷毀行為則回答「生命週期」。

## 草稿 store：放錯層的後果

`OrderDraftStore` 是這章要看的核心。先看正確版：

```ts order-draft.store.ts
import { Service, computed, inject, linkedSignal, signal } from '@angular/core';
import type { Order } from './order-model';
import { OrderService } from './order.service';

// autoProvided: false —— 刻意不自動提供：必須由元件或路由的 providers 列出
@Service({ autoProvided: false })
export class OrderDraftStore {
  private readonly orders = inject(OrderService);

  private readonly original = signal<Order | null>(null);
  readonly note = linkedSignal(() => this.original()?.note ?? ''); // 預設跟著原單，使用者可改
  readonly dirty = computed(() => this.note() !== (this.original()?.note ?? ''));

  load = (order: Order) => this.original.set(order);

  save() {
    const o = this.original();
    if (o) this.orders.updateNote(o.id, this.note()).subscribe((saved) => this.original.set(saved));
  }
}
```

這裡用的是 Angular 22 新增的 `@Service()` 裝飾器，`autoProvided: false` 的意思是「不要自動提供在 root」，等於舊寫法的 `@Injectable()`（不寫 `providedIn`），但意圖更明確；它的完整說明在後面「@Service 與 injectAsync」一章，這裡先當成「必須由使用方提供」的標記看待。

錯的版本只差在「提供的位置」：

```ts order-draft.store.ts
// 錯：放在 root，全站只有一個草稿
@Injectable({ providedIn: 'root' })
export class OrderDraftStore { /* 內容相同 */ }
```

兩個版本各做成面板元件（模板與 `ngOnInit` 的 `load` 完全相同，只差「誰提供 store」），同一畫面放兩個面板（A101 與 A102），等於客服同時打開兩張訂單；在第一個面板輸入「客人改地址」：

```text 執行結果畫面
=== 元件 providers：兩個面板各一份 ===
 初始
 A101 note="原備註" dirty=false store#1
 A102 note="另一張" dirty=false store#2
 在 A101 輸入後
 A101 note="客人改地址" dirty=true store#1
 A102 note="另一張" dirty=false store#2

=== root 提供：全站一份 ===
 初始
 A101 note="另一張" dirty=false store#3
 A102 note="另一張" dirty=false store#3
 在 A101 輸入後
 A101 note="客人改地址" dirty=true store#3
 A102 note="客人改地址" dirty=true store#3
```

**解析**

- 元件 `providers` 版：兩個面板各有自己的 store（`#1`、`#2`），在 A101 輸入後只有 A101 的備註與 `dirty` 變了，A102 完全不受影響；面板被關掉時，草稿跟著銷毀，下次打開是新的。
- root 版第一個壞掉的時間點在「初始」：A101 的備註欄一開始就顯示「另一張」。兩個面板共用 `store#3`，各自在 `ngOnInit` 呼叫 `load`，後建立的 A102 把 A101 剛載入的 `original` 覆蓋了。也就是說，連「還沒開始編輯」就已經錯了。
- 輸入之後兩個面板同時變成「客人改地址」，`dirty` 也一起亮起。這時按下 A102 的儲存，會把 A101 的備註寫進 A102：兩個面板讀寫同一個 `note`，而 `save()` 取的是同一個 `original`。
- 這個 bug 的來源不是 Angular 的規則，是「放錯層」：`providedIn: 'root'` 回答的是「全站共用一份」，而草稿的語意是「每個畫面一份」。型別完全正確、編譯完全通過，而且在只開一個面板測試時看不出任何問題。

{% note danger %}
**「service 預設就是單例」是有條件的**
單例的條件是「只在 root 提供一次」。同一個類別在元件 `providers` 提供，就是每個元件實例各一份；在不同路由提供，就是各路由各一份。DI 管的是「找得到哪一個」，不是「全站只有一個」。
{% endnote %}

## 單例的代價：登出之後

root 的 `CartStore` 在應用存活期間一直在。客服 A 登出、客服 B 登入同一個分頁，如果沒有清理，B 會看到 A 留下的購物車與 `localStorage` 的持久化內容。這是 root 單例的代價，不是 bug，要自己處理登出。做法是讓 `SessionService` 在登出時主動清空所有「跟著使用者」的 root 狀態：

```ts session.service.ts
import { Injectable, computed, inject, signal } from '@angular/core';
import { CartStore } from './cart.store';

export interface SessionUser {
  name: string;
  role: 'agent' | 'admin';
  token: string;
}

@Injectable({ providedIn: 'root' })
export class SessionService {
  private readonly cart = inject(CartStore);
  private readonly user = signal<SessionUser | null>(null);
  readonly token = computed(() => this.user()?.token ?? '');
  readonly isAdmin = computed(() => this.user()?.role === 'admin');

  signIn = (u: SessionUser) => this.user.set(u);

  signOut() {
    this.user.set(null);
    this.cart.clear(); // 全站共用的狀態，登出要主動清
  }
}
```

在有 `provideAppInitializer` 的設定裡接著呼叫 `signOut()`，徽章從 3 變成 0，`localStorage` 裡的內容變成空陣列 `[]`：登出清掉了 signal，持久化的 effect 又把空陣列寫了回去。

**解析**

- 這裡 `SessionService` 注入 `CartStore`，是單向依賴（Session → Cart）。如果 `CartStore` 也要反過來問 `SessionService`（例如「登入的人是誰」），就會遇到循環依賴，見下一章。
- 比這個寫法更能擴充的做法，是讓每個需要「登出重置」的 store 自己訂閱登出事件（或在 `SessionService` 暴露一個 signal，store 用 `effect` 或 `linkedSignal` 響應它），這樣 `SessionService` 不必認識每一個 store。OrderDesk 現在只有一個購物車，直接呼叫 `clear()` 最直白；store 超過三個時再抽。
- 更嚴格的做法是登出後整頁重新載入，整個 root 注入器跟著重建，什麼都不會殘留。代價是失去單頁應用的流暢；對於權限敏感的後台，這常常是正確的取捨。

## 服務的銷毀：誰負責清理

單例的另一面是「誰負責在結束時清理」。Angular 的規則是：Injector 被銷毀時，它建立的 service 若有 `ngOnDestroy` 方法就會被呼叫；service 也可以注入 `DestroyRef` 註冊清理函式。兩個會印出生命週期的 service 可見：`ScopedWatcher` 提供在元件 `providers`，`RootWatcher` 是 `providedIn: 'root'`；元件被 `@if` 開關兩次，最後整個應用被銷毀：

```ts life.ts
@Injectable()
class ScopedWatcher {
  constructor() {
    console.log('[ScopedWatcher] 建立');
    inject(DestroyRef).onDestroy(() => console.log('[ScopedWatcher] DestroyRef.onDestroy'));
  }
  ngOnDestroy() { console.log('[ScopedWatcher] ngOnDestroy'); }
}

@Injectable({ providedIn: 'root' })
class RootWatcher {
  constructor() { console.log('[RootWatcher] 建立'); }
  ngOnDestroy() { console.log('[RootWatcher] ngOnDestroy'); }
}

@Component({ selector: 'app-w', providers: [ScopedWatcher], template: `w` })
class W {
  w = inject(ScopedWatcher);
  r = inject(RootWatcher);
}

@Component({ selector: 'app-life', imports: [W], template: `
  @if (show()) {
    <app-w />
  }
  ` })
  class Life { show = signal(true); }
```

```text 執行結果（依序操作：開 → 關 → 再開 → 銷毀應用）
 [ScopedWatcher] 建立（第 1 個）
 [RootWatcher] 建立
 關掉元件
 [ScopedWatcher] ngOnDestroy
 [ScopedWatcher] DestroyRef.onDestroy
 再開元件
 [ScopedWatcher] 建立（第 2 個）
 destroy app
 [ScopedWatcher] ngOnDestroy
 [ScopedWatcher] DestroyRef.onDestroy
 [RootWatcher] ngOnDestroy
```

**解析**

- 元件關掉時，元件層的 `ScopedWatcher` 先收到 `ngOnDestroy`、接著是 `DestroyRef` 註冊的回呼；再開一次是全新的第 2 個。這就是「每個元件實例一份，隨元件建立與銷毀」的具體證據，不需要任何手動清理程式碼。
- `RootWatcher` 在整個過程只建立一次，而且只在應用被銷毀時（`appRef.destroy()`）才收到 `ngOnDestroy`；在瀏覽器裡，這幾乎等於分頁關閉，所以 root service 的 `ngOnDestroy` 在正式環境很少有機會執行。測試時才常見（每個測試結束就銷毀 `TestBed`）。
- 兩種清理寫法的區別：`ngOnDestroy` 是 service 類別自己的方法，適合清理「這個類別自己建立的資源」；`DestroyRef.onDestroy` 可以註冊多個、寫在任何地方，適合「在欄位或工具函式裡註冊」，例如 `takeUntilDestroyed()` 底層就是用它。同時有兩者時，順序是 `ngOnDestroy` 先、`DestroyRef` 後。
- 這解釋了為什麼元件層 service 適合放有資源的東西（WebSocket、計時器、全域事件監聽）：隨元件銷毀，不會洩漏；放在 root 反而要自己想清楚什麼時候該關。

## 抽象 token 加可替換實作

第一章的手刻版痛點之一是「替換」。DI 解決它的標準做法是「抽象 token 加可替換的實作」。OrderDesk 開發時沒有後端，用記憶體版；上線用 HTTP 版：

```ts order-repository.ts
import { Injectable, inject } from '@angular/core';
import { Observable, of } from 'rxjs';
import type { OrderSummary } from './order-model';
import { OrderService } from './order.service';

export abstract class OrderRepository {
  abstract list(status: string, keyword: string): Observable<OrderSummary[]>;
}

@Injectable({ providedIn: 'root' })
export class HttpOrderRepository extends OrderRepository {
  private readonly orders = inject(OrderService);
  list = (status: string, keyword: string) => this.orders.list(status, keyword);
}

@Injectable()
export class InMemoryOrderRepository extends OrderRepository {
  private readonly rows: OrderSummary[] = [
    { id: 'A101', customer: '王小明', status: 'placed', total: 3190, placedAt: '2026-11-27' },
    { id: 'A102', customer: '陳美玲', status: 'shipped', total: 780, placedAt: '2026-11-28' },
  ];
  list = (status: string, keyword: string) =>
  of(this.rows.filter((r) => (status === 'all' || r.status === status) && r.customer.includes(keyword)));
}
```

```ts app.config.ts
import { isDevMode } from '@angular/core';

providers: [
  { provide: OrderRepository, useClass: isDevMode() ? InMemoryOrderRepository : HttpOrderRepository },
];
```

元件只寫 `inject(OrderRepository)`，不知道也不在乎背後是哪一個實作。同一個元件、兩份不同的 `useClass` 啟動時，畫面讀出的 `name()`：

```text 執行結果
isDevMode()=模擬 true → 記憶體版
isDevMode()=模擬 false → HTTP 版
實際 isDevMode() = true
```

**解析**

- 同一個元件、一行 `inject(OrderRepository)`，換 provider 就換行為。抽象類別 `OrderRepository` 同時是型別（元件讀到的方法簽名）與鍵（Injector 查找）。
- `isDevMode()` 開發模式通常回傳 `true`；上面第二行把條件寫死為 `false` 是模擬生產，不是真的跑生產建置。正式專案要在不同環境用不同實作，更常見的是用 `fileReplacements`（建置時換檔案）或環境設定檔決定，而不是在執行期判斷 `isDevMode()`；本篇只用它示範「條件由 provider 一處決定」。
- 抽象類別當 token 的限制：實作必須 `extends` 它。如果想讓任意結構相容的物件都能當實作，就改成 `interface` 搭配 `InjectionToken<OrderRepository>`（前一章的取捨）。

# Injection Context

`inject()` 不是全域查詢函式，只能在 Angular 正在建立元件、directive、service 或執行工廠的同步上下文裡呼叫；否則會得到 `NG0203`。下面拆機制、六種常見踩坑、如何補 context、循環依賴，以及測試時怎麼換掉依賴。

## 什麼是 Injection Context

`inject()` 不是一個「到處都能呼叫的全域查詢函式」，它依賴「Angular 現在正在建立某個東西」這個同步的上下文。22.2.7 裡機制很單純：核心有一個模組層級的變數，存「目前的 Injector」。`inject()` 被呼叫時去讀這個變數，如果是 `undefined`，就丟出 `NG0203`；如果有值，就向那個 Injector 查找。這個變數只在兩種情況下被設定：Angular 建立元件、directive、service、執行工廠函式與初始化函式的那一刻；以及你自己用 `runInInjectionContext(injector, fn)`，它的實作是「設定變數 → 同步執行 `fn()` → 在 `finally` 裡還原」。

{% mermaid graph LR %}
A["Angular 準備建立<br/>OrderList"] -->|"設定 current injector"| B["執行建構子與欄位初始化<br/>inject 可用"]
B -->|"同步結束，還原"| C["current injector = undefined"]
C --> D["之後的事件處理、ngOnInit、<br/>setTimeout、await 之後<br/>inject 會丟 NG0203"]

classDef ok fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
class A,B ok
class C base
class D bad
{% endmermaid %}

這張圖解釋了這章所有踩坑：context 只存在於「那段同步程式碼執行的當下」，離開就還原，不會跟著你的 `await` 或回呼走。以下位置是 Injection Context：

- 元件、directive、pipe、service 的建構子與欄位初始化。
- `useFactory` 提供者與 `InjectionToken` 的 `factory`。
- 功能型守衛、resolver、攔截器被框架呼叫的那一刻（同步的部分）。
- `provideAppInitializer` 與 `provideEnvironmentInitializer` 的初始化函式。
- 用 `runInInjectionContext` 包起來的函式。

特別提醒一個容易漏看的：生命週期方法（`ngOnInit`、`ngAfterViewInit` 等）**不是** Injection Context。它們是 Angular 在元件建立之後、另一個時間點呼叫的普通方法。下面第二種踩坑會示範。

## 六種常見的踩坑

下面每一種執行時都會觸發，錯誤訊息是原文。先講共通的讀法：`NG0203` 有兩種訊息，`inject()` 直接報的（`The ... token injection failed. inject() function must be called from an injection context ...`），以及依賴 `inject()` 的 API 報的（`effect() can only be used within an injection context ...`）。兩者是同一個問題。

### 一、在事件處理或回呼裡 inject

方法是使用者點擊之後才被呼叫的，那時已經沒有 context：

```ts order-list.ts
// 錯：onExport 是使用者點擊時才執行
onExport() {
  const orders = inject(OrderService); // NG0203
  orders.list('all', '').subscribe(/* ... */);
}

// 對：在欄位初始化時取得
private readonly orders = inject(OrderService);
onExport() {
  this.orders.list('all', '').subscribe(/* ... */);
}
```

```text 執行結果
click handler 內 inject THROWS -203 | NG0203: The `_OrderService` token injection failed. `inject()` function must be called from an injection context such as a constructor, a factory function, a field initializer, or a function used with `runInInjectionContext`.
```

訊息裡面點名了失敗的 token（`OrderService`）與四種合法位置，是 Angular 內建最清楚的錯誤訊息之一。

### 二、在生命週期方法裡 inject

```ts order-detail.ts
@Component({ selector: 'app-order-detail', template: '...' })
export class OrderDetail implements OnInit {
  ngOnInit() {
    const session = inject(SessionService); // NG0203
  }
}
```

```text 執行結果
ngOnInit 內 inject THROWS -203 | NG0203: The `_SessionService` token injection failed. `inject()` function must be called from an injection context ...
```

即使 `ngOnInit` 是 Angular 呼叫的，它也不是在「建立」階段呼叫的。修法一律是「把 `inject()` 提到欄位」，欄位在建構階段初始化，`ngOnInit` 再使用它。

### 三、await 之後 inject

非同步守衛的 `await` 讓函式暫停，恢復時 context 已經還原了（回頭看上面的機制：`runInInjectionContext` 在同步部分結束就還原，`await` 之後的程式是以後的 microtask 執行）：

```ts order-exists.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { firstValueFrom } from 'rxjs';
import { OrderService } from './order.service';

// 錯：第一個 await 之後才 inject
export const badGuard: CanActivateFn = async (route) => {
  await firstValueFrom(inject(OrderService).get(route.paramMap.get('id')!));
  return inject(Router).parseUrl('/orders'); // NG0203：已經過了 await
};

// 對：所有 inject 放在第一個 await 之前
export const orderExistsGuard: CanActivateFn = async (route) => {
  const orders = inject(OrderService);
  const router = inject(Router);
  try {
    await firstValueFrom(orders.get(route.paramMap.get('id')!));
    return true;
  } catch {
    return router.parseUrl('/orders');
  }
};
```

路由呼叫守衛的方式類似 `runInInjectionContext(env, async () => { inject(OrderService); await Promise.resolve(); inject(SessionService); })`，第二個 `inject` 會得到：

```text 執行結果
await 之後 inject THROWS -203 | NG0203: The `_SessionService` token injection failed. ...
```

還有一個更隱蔽的版本：守衛回傳的是 Observable，若在 `map` 的回呼裡呼叫 `inject(Router).createUrlTree(...)`，同樣得到 `NG0203`。規則不變：守衛函式主體的同步段落之外，一律沒有 context，不管是 `await` 之後、`.then` 回呼、還是 RxJS 運算子的回呼。

### 四、自己 new 一個 service

```ts new-service.ts
const orders = new OrderService(); // NG0203，而且訊息點名的是 HttpClient，不是 OrderService
```

```text 執行結果
new OrderService() THROWS -203 | NG0203: The `_HttpClient` token injection failed. ...
```

`new OrderService()` 會執行它的欄位初始化，第一行 `inject(HttpClient)` 就失敗了，所以訊息裡的 token 是 `HttpClient`，要往呼叫堆疊找到你的 `new`。修法：用 DI 取得，或在測試裡用 `TestBed.inject`／`runInInjectionContext`。

### 五、需要 context 的 API 在回呼裡呼叫

`effect`、`toSignal`、`toObservable`、不帶參數的 `takeUntilDestroyed()` 內部都用了 `inject` 或 `DestroyRef`，行為與上面相同。在一個普通方法裡各呼叫一次，執行期會看到：

```text 執行結果
method 內 effect() THROWS -203 | NG0203: effect() can only be used within an injection context such as a constructor, a factory function, a field initializer, or a function used with `runInInjectionContext`.
method 內 toSignal() THROWS -203 | NG0203: toSignal() can only be used within an injection context ...
method 內 takeUntilDestroyed() THROWS -203 | NG0203: takeUntilDestroyed() can only be used within an injection context ...
```

要在 context 之外使用，把 `destroyRef` 明確傳進去（`takeUntilDestroyed(destroyRef)`），或用下一節的 `runInInjectionContext`：

```ts order-watch.ts
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-watch', template: '<button type="button" (click)="onWatch()">監看</button>' })
export class OrderWatch {
  private readonly orders = inject(OrderService);
  private readonly destroyRef = inject(DestroyRef);

  onWatch() {
    // 在方法裡沒有 context，把 destroyRef 明確傳進去
    this.orders.list('all', '').pipe(takeUntilDestroyed(this.destroyRef)).subscribe();
  }
}
```

### 六、在 computed 或 effect 的回呼裡 inject

這兩個的回呼是「之後才執行」的，也沒有 context：

```text 執行結果
computed 內 inject THROWS -203 | NG0203: The `_SessionService` token injection failed. ...
effect 內 inject THROWS -203
```

建立 `effect` 本身需要 context（欄位初始化即可），但 `effect` 的回呼在變更偵測時才執行，回呼裡不能 `inject`。要用的依賴一律在建立 `effect` 之前，先 `inject` 成欄位或區域變數，回呼只讀變數。

## runInInjectionContext 與自訂 inject 函式

有時你必須在 context 之外執行會用到 `inject()` 的程式碼。做法是先在欄位取得 `Injector`，需要時用 `runInInjectionContext` 補回 context：

```ts order-toolbar.ts
import { Component, Injector, inject, runInInjectionContext } from '@angular/core';
import { CartStore } from './cart.store';

@Component({ selector: 'app-order-toolbar', template: '<button type="button" (click)="reorder()">重新下單</button>' })
export class OrderToolbar {
  private readonly injector = inject(Injector);

  reorder() {
    // 現在才需要的依賴：臨時補一個 context
    runInInjectionContext(this.injector, () => inject(CartStore).clear());
  }
}
```

```text 執行結果
runInInjectionContext 補回 context => tok-123
```

（用元件的 `Injector` 呼叫 `inject(SessionService).token()` 可取到先前登入的權杖，證明補回 context 後仍是同一個 root 單例。）這是備案；如果能在欄位初始化就取得依賴，優先那樣寫，因為欄位版一眼就看出類別需要什麼。

想把「讀路由參數成 signal」這類重複邏輯抽成函式，慣例是命名成 `injectXxx`，提醒呼叫者只能在 context 內使用，並在函式開頭用 `assertInInjectionContext` 把違規變成明確的錯誤：

```ts inject-order-id.ts
import { assertInInjectionContext, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { ActivatedRoute } from '@angular/router';
import { map } from 'rxjs';

// 只能在 Injection Context 呼叫：元件欄位、建構子、守衛等
export const injectOrderId = () => {
  assertInInjectionContext(injectOrderId); // 違規時得到明確的錯誤，不是更後面才冒出的 NG0203
  return toSignal(inject(ActivatedRoute).paramMap.pipe(map((p) => p.get('id') ?? '')), { initialValue: '' });
};
```

```ts order-page.ts
export class OrderPage {
  protected readonly orderId = injectOrderId(); // 欄位初始化：合法
}
```

```text 執行結果：在 context 外呼叫
assertInInjectionContext(fn) THROWS -203 | NG0203: injectX() can only be used within an injection context such as a constructor, a factory function, a field initializer, or a function used with `runInInjectionContext`.
```

**解析**

- `assertInInjectionContext(injectOrderId)` 的參數是函式本身，訊息裡就會出現函式名稱（上面的 `injectX()`）。沒有這一行，違規的呼叫者會在更深處的 `inject(ActivatedRoute)` 才看到一個點名 `ActivatedRoute` 的 `NG0203`，要多找一層。自訂的 `injectXxx` 函式一律在開頭加這行，是成本最低的防呆。
- 命名成 `injectXxx` 是社群與 Angular 內部共同的慣例（`injectAsync` 自己也這樣命名），讀程式的人看到名字就知道「只能在欄位或建構階段呼叫」。
- 把重複邏輯抽成函式而不是抽成基底類別，是 `inject()` 帶來的組合方式：多個 `injectXxx` 可以自由組合在同一個元件，不需要多重繼承。

## 循環依賴

`SessionService` 與 `CartStore` 若互相 `inject` 對方，建立第一個時就會需要第二個，第二個又需要第一個。最小的 `A` 與 `B` 兩個 root service 互相注入時：

```ts circular.ts
@Injectable({ providedIn: 'root' })
class A { b = inject(B); }

@Injectable({ providedIn: 'root' })
class B { a = inject(A); }
```

```text 執行結果
circular A→B→A THROWS -200 | NG0200: Circular dependency detected for `_A`. Source: Environment Injector. Path: _A -> _B -> _A. Find more at https://v22.angular.dev/errors/NG0200
```

訊息直接附了循環的路徑（`A -> B -> A`），是這類錯誤裡少數一眼就能定位的。最好的解法是重構：把共同需要的部分抽到第三個 service，讓依賴變成單向。

暫時無法重構時，可以把「立刻取得」改成「用到才取得」，打斷建立時的環：

```ts cart-checkout.ts
import { Injectable, Injector, inject } from '@angular/core';
import { OrderService } from './order.service';

@Injectable({ providedIn: 'root' })
export class CartCheckout {
  private readonly injector = inject(Injector);

  checkout() {
    // 建立 CartCheckout 時不需要 OrderService；結帳那刻才向 Injector 要
    return this.injector.get(OrderService).list('all', '');
  }
}
```

這是治標：`injector.get` 在方法裡呼叫，不需要 Injection Context（因為它直接問 Injector 物件，不是透過全域的 current injector），但代價是依賴從欄位消失了，讀程式的人看不出 `CartCheckout` 需要 `OrderService`。環通常代表兩個類別的責任劃分有問題，延遲取得只是把問題藏起來。

## 測試時替換依賴

DI 最大的收益之一是測試。不需要真的打 API，只要在 `TestBed` 提供假的實作。以下測試驗證草稿 store 的 `dirty` 邏輯：

```ts order-draft.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { OrderDraftStore } from './order-draft.store';
import { OrderService } from './order.service';
import type { Order } from './order-model';

describe('OrderDraftStore', () => {
  it('備註改了才算 dirty，儲存後歸零', () => {
    const saved: Order = { id: 'A101', customer: '王小明', status: 'placed', total: 3190, placedAt: '2026-11-27', note: '改地址', lines: [] };
    TestBed.configureTestingModule({
      providers: [OrderDraftStore, { provide: OrderService, useValue: { updateNote: () => of(saved) } }],
    });
    const draft = TestBed.inject(OrderDraftStore);
    draft.load({ ...saved, note: '' });

    expect(draft.dirty()).toBe(false);
    draft.note.set('改地址');
    expect(draft.dirty()).toBe(true);

    draft.save();
    expect(draft.dirty()).toBe(false);
  });
});
```

用測試框架或最小斷言墊片，在 Node 以 `@angular/core/testing` 與 `@angular/platform-browser/testing` 跑同一段即可：

```text 執行結果
 ✓ false
 ✓ true
 ✓ false
 沒提供就 inject → -201 NG0201: No provider found for `_OrderDraftStore`. Find more at https://v22.angular.dev/errors/NG0201
```

**解析**

- 三個斷言依序為 `false`、`true`、`false`，符合預期：備註原為空、改成「改地址」變 dirty、儲存後 `original` 被更新成伺服器回傳值，`dirty` 歸零。
- `OrderDraftStore` 用 `@Service({ autoProvided: false })`，所以測試要像元件那樣自己 `providers` 它；把 `TestBed` 重置後直接 `inject(OrderDraftStore)` 會得到 `NG0201`，也說明「它必須由使用方提供」：忘了提供時，錯誤是立刻且明確的，不會悄悄變成全站單例。
- 測試裡 `{ provide: OrderService, useValue: { updateNote: () => of(saved) } }` 只提供了用到的那一個方法，不是完整的 `OrderService`。這在 TypeScript 的 `useValue` 位置是允許的（provider 的值沒有型別檢查），但代價是假物件與真物件脫節時編譯器不會提醒；需要時可以用 `Pick<OrderService, 'updateNote'>` 先宣告型別。

# @Service 與 injectAsync

Angular 22 新增 `@Service()` 與 `injectAsync()`：前者讓 service 預設可注入、並擋掉建構子參數注入；後者把「很大、很少用」的依賴延到真正需要時再動態載入。兩者在 22.2.7 型別裡都標為公開 API（`@publicApi`，`injectAsync` 標註 22.0）；下面的輸出是編譯期／執行期原文。

## @Service()：沒有建構子注入的 service

`@Service()` 是為 service 設計的裝飾器。依 22.2.7 的型別與實作，規則是：

- 預設 `@Service()` 等於自動提供在 root（原始碼裡 `autoProvided` 不是 `false` 時，`providedIn` 就是 `'root'`），行為與 `@Injectable({ providedIn: 'root' })` 相同。
- `@Service({ autoProvided: false })`：不自動提供，必須在某處 `providers` 列出，等於舊寫法的 `@Injectable()`（不寫 `providedIn`），但把「刻意不自動提供」寫成明確的選項。
- `@Service({ factory: () => ... })`：用工廠函式建立值；型別上也允許。本篇沒用到，不展開。
- 不能用建構子注入。這條是編譯期的規則，帶建構子參數的 `@Service()` 會在編譯期報錯：

```ts bad-service.ts
import { Service, Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Service()
export class A {
  constructor(private http: HttpClient) {}
}

@Injectable({ providedIn: 'root' })
export class B {
  constructor(private http: HttpClient) {}
}
```

```text 編譯輸出
neg/bad-service.ts:5:14 - error NG2028: @Service class cannot use constructor dependency injection. Use the `inject` function instead.

5 export class A {
 ~
```

只有 `A`（`@Service`）被報錯，`B`（`@Injectable`）照常編譯。也就是說，`@Service` 把本篇一路主張的「一律 `inject()`」變成了編譯器強制的規則，不用靠 code review 守。

作用域行為如下。`PriceBook` 用預設 `@Service()`，`DraftStore` 用 `autoProvided: false`，後者只在元件的 `providers` 提供：

```text 執行結果
root 單例？ true | PriceBook.rate = 1.05
@Service({autoProvided:false}) 沒提供 THROWS -201 | NG0201: No provider found for `_DraftStore`. Source: Environment Injector.
元件 providers 提供之後 => d#2
元件沒提供 THROWS -201 | NG0201: No provider found for `_DraftStore`. Source: Environment Injector.
```

**解析**

- 預設的 `@Service()` 取到的是 root 單例（`true`），與 `@Injectable({ providedIn: 'root' })` 無異。
- `autoProvided: false` 的 service 在 root 取不到，得到 `NG0201`；在元件 `providers` 提供後正常，在沒提供的元件裡取則一樣 `NG0201`。這正是 `OrderDraftStore` 要的語意，所以本篇的草稿 store 已經改用它。
- 取捨：新寫的 service 優先用 `@Service()`；既有專案的 `@Injectable` 不需要為了風格全部改掉，兩者在 DI 行為上等價（唯一的規則差異是 `@Service` 禁止建構子注入）。需要把 `@Injectable` 用在非 service 的情況（例如 `@Injectable` 搭配 `providedIn: 'platform'`，或 `useClass` 替換用的基底類別）時，保守維持 `@Injectable`。

## injectAsync()：宣告時 inject，使用時才下載

`inject()` 是「現在就要」。但有些 service 很大（例如連帶拉進整個 CSV 或圖表函式庫），多數使用者根本不會用到它：OrderDesk 的「匯出 CSV」就是這樣。`injectAsync()` 讓你在 Injection Context 內「宣告」要懶載入的服務，真正需要時才動態下載並建立：

```ts export.service.ts
import { Service } from '@angular/core';
import type { OrderSummary } from './order-model';

// 假設這個類別會連帶拉進一個很大的 CSV 函式庫
@Service()
export class ExportService {
  csv = (rows: readonly OrderSummary[]) =>
  ['id,customer,total', ...rows.map((r) => `${r.id},${r.customer},${r.total}`)].join('\n');
}
```

```ts order-export.ts
import { Component, injectAsync, input } from '@angular/core';
import type { OrderSummary } from './order-model';

@Component({
  selector: 'app-order-export',
  template: `<button type="button" (click)="exportCsv()">匯出 CSV</button>`,
})
export class OrderExport {
  readonly rows = input.required<readonly OrderSummary[]>();

  // 在欄位初始化（Injection Context 內）「宣告」要懶載入的服務；此時還沒下載任何東西
  private readonly exporter = injectAsync(() => import('./export.service').then((m) => m.ExportService));

  async exportCsv() {
    // 第一次呼叫才下載 chunk 並建立實例；之後直接拿同一個
    const csv = (await this.exporter()).csv(this.rows());
    console.log(csv);
  }
}
```

用計數的 loader 可見（`loader` 裡累加計數並印一行，載入的是會印出建構訊息的 `ExportService`）：

```text 執行結果
loader 呼叫次數（尚未使用） 0
 [loader] 被呼叫
 [ExportService] 建立（動態載入後才會到這）
第一次 onExport → "id,customer\nA101,王小明" | loader 1
第二次 onExport → "id,customer\nA101,王小明" | loader 1
方法內呼叫 injectAsync THROWS -203 | NG0203: injectAsync() can only be used within an injection context ...
```

**解析**

- 宣告之後、使用之前，loader 一次都沒被呼叫（計數 0）。第一次 `await this.exporter()` 才呼叫 loader、建立 `ExportService`；第二次 loader 次數仍是 1，拿到同一個實例。
- `injectAsync()` 本身需要 Injection Context（在方法裡呼叫得到 `NG0203`），但它回傳的函式可以在任何時候呼叫，不需要 context。這是它對第五章困境的一個乾淨解答：「一個延後才需要、又在 context 外使用的依賴」，原本得先存 `Injector` 再 `runInInjectionContext`，現在宣告時一行 `injectAsync`，使用時一行 `await`。
- 型別文件註明：被懶載入的 service 必須是自動提供的（`@Injectable({ providedIn: 'root' })` 或預設的 `@Service()`），因為 loader 載入後是向 root 要實例，不是你另外 `providers` 的。本節示範 root 提供的版本。
- 選項 `prefetch`：型別是一個回傳 Promise 的觸發函式，內建的 `onIdle` 可以在瀏覽器閒置時預先下載。要用 `prefetch`／`onIdle` 時請在真實瀏覽器驗證。
- 取捨：只有「大、少用、而且依賴多半在使用者操作之後才需要」的服務值得懶載入。小服務懶載入反而多一次請求；而一旦頁面大半使用者都會點匯出，就該直接 `inject()`。懶載入的單位是動態 `import()` 的 chunk，所以 service 檔案要盡量獨立，不要被別的急切載入檔案 import 回去，否則 chunk 切不出來。

# 怎麼選

前面各章的判斷可以收成一套可套用的順序；同時也要講清楚：DI 不管資料壽命、不會替你選實作，也不解決循環依賴。

## 選擇順序

- 取得依賴：一律 `inject()`；讀到建構子參數注入的舊碼，看得懂即可，不新增。新 service 用 `@Service()` 讓編譯器擋住建構子注入。
- 有沒有狀態：沒有 → root（`@Service()` 或 `providedIn: 'root'`）；有 → 看誰要共用。
- 共用範圍：全站 → root；功能區 → 路由 `providers`（需要離開就釋放時加 `withAutoCleanupInjectors()`）；元件實例 → 元件 `providers`。
- 要可替換（開發、測試、不同環境）：抽象類別或 `InjectionToken` 加 `useClass`／`useValue`／`useFactory`。
- 要在啟動時建立（有 `effect` 或需要預先載入）：`provideAppInitializer`。
- 在 context 外要用依賴：先改成欄位初始化；延後且很大的服務用 `injectAsync`；真的不行再傳 `Injector` 加 `runInInjectionContext`。
- 狀態複雜到需要實體集合與統一方法：評估 NgRx SignalStore（`signalStore({ providedIn: 'root' })`），它本質上也是一個有 provider 的 service，上面的作用域規則照樣適用。

## 不要期待什麼

- DI 不管資料的生命週期：root 單例會一直活到應用結束，登出清理要自己做；路由 providers 預設不會在離開時銷毀。
- DI 不會替你選實作：同一個 token 在更近的層提供，就會覆蓋遠處的提供，錯放位置時不會有警告，只會在畫面上看到「兩個面板互相影響」。
- `providedIn: 'root'` 不是萬用答案：有狀態又需要隔離的 service 放 root，是最常見的設計錯誤（上面的草稿 store，初始畫面就已經錯了）。
- `inject()` 不是 service locator：不要在方法裡臨時 `inject` 任意東西（也做不到，會得到 `NG0203`）；依賴宣告在欄位，才能一眼看出一個類別需要什麼。
- DI 解決不了循環依賴，它只會把環變成一個明確的 `NG0200`；環要靠重構拆掉。
- `injectAsync` 不會替你把大服務切小：chunk 的大小由你的程式碼組織決定。

# 版本與支援說明

本篇鎖定的套件版本如下。DI 不是瀏覽器功能，沒有 caniuse 資料，支援度看的是 Angular 版本；自己驗證時請對照文中的 NG 錯誤碼與畫面上的實例編號。

## 版本鎖定

- Angular：22.2.7（`@angular/core`、`@angular/common`、`@angular/router`、`@angular/platform-browser`、`@angular/compiler`、`@angular/compiler-cli` 本篇鎖定 22.2.7；npm 的 `latest` 在 2026-11-29 已是 22.3.0）。
- TypeScript：6.0.3（Angular 22.2.7 的 peer 範圍是 `>=6.0 <6.1`）；RxJS 7.8.2；Node.js 24.21.0。
- `inject()`、`providedIn`、環境注入器、`provideAppInitializer`、`makeEnvironmentProviders` 是近幾個主版本的穩定面。`@Service()`（公開 API）與 `injectAsync()`（公開 API，標註 22.0）是 22 系列才有的新增；如果你的專案低於 22，這兩個不存在。
- `withAutoCleanupInjectors()` 在 22.2.7 的型別裡標為公開 API（22.2）；舊名稱 `withExperimentalAutoCleanupInjectors` 已標為 deprecated。
- `ENVIRONMENT_INITIALIZER` 在型別裡標註「deprecated from v19」，新寫法用 `provideEnvironmentInitializer`。
- `providedIn: 'any'` 與 `providedIn: NgModule` 在 `InjectionToken` 的型別裡標為 deprecated；本篇不使用。

## 自己驗證時請對照

- 手刻版 `order-desk-manual.ts`：Node 24 直接執行，對照輸出。
- 把 `order.service`、`session.service`、`auth.interceptor`、`cart.store`、`order-draft.store`、守衛與 `inject-order-id` 等放進 workspace 編譯；故意寫 `@Service` 建構子參數、把 `EnvironmentProviders` 放進元件，對照文中訊息。
- 啟動後對照：元件／root 草稿 store、`providers` 對 `viewProviders`、四個 inject 選項、銷毀順序、路由 `providers` 壽命、`withAutoCleanupInjectors`、initializer 時機、`localStorage` 持久化、`NG0200`／`NG0201`／`NG0203`／`NG0207`、`@Service()` 與 `injectAsync()`。
- `Injector.create`、`TestBed` 斷言可在 Node 直接跑。

## 本篇沒展開的

- 真實瀏覽器的版面／事件細節——請以你自己的 `ng serve` 為準；錯誤訊息裡的類別名稱若帶底線，多半是打包工具改名。
- `injectAsync` 的 `prefetch`／`onIdle`、`@Service({ factory })`、動態 `import()` 是否切出 chunk（取決於建置工具）。
- API 穩定度標記以 22.2.7 的 `.d.ts` 註解為準。

官方入口，方便日後回查：

{% blockquote Angular https://angular.dev/guide/di %}
依賴注入總覽、`inject()` 與 provider 設定。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/di/hierarchical-dependency-injection %}
元素注入器與環境注入器的階層、`providers` 與 `viewProviders`。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/di/dependency-injection-context %}
Injection Context 的範圍、`runInInjectionContext` 與 `assertInInjectionContext`。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/di/lazy-loading-services %}
`injectAsync` 與預先載入（prefetch）。
{% endblockquote %}

# 專有名詞中英對照

依本文出現順序，按大章分組，方便回查。

## 為什麼 OrderDesk 需要依賴注入

- 依賴注入（Dependency Injection，DI）
- 單例（Singleton）
- 注入器（Injector）
- 提供者（Provider）
- 錯誤編號（NG0201，No provider found）

## inject() 與 Provider

- 注入令牌（InjectionToken，DI 的查找鍵）
- 功能型守衛（Functional Guard）
- 攔截器（Interceptor）
- 抽象類別（Abstract Class）
- 類別提供者（`useClass`）
- 值提供者（`useValue`）
- 工廠提供者（`useFactory`）
- 別名提供者（`useExisting`）
- 多重提供者（`multi`）
- 宿主（Host）
- 元素注入器（Element Injector）

## Injector 階層：環境注入器與元素注入器

- 環境注入器（Environment Injector）
- 搖樹優化（Tree-shaking，建置時移除沒用到的程式碼）
- 應用初始化器（App Initializer，`provideAppInitializer`）
- 環境初始化器（Environment Initializer）
- 環境提供者（`EnvironmentProviders`）
- 路由重用策略（Route Reuse Strategy）
- 檢視提供者（`viewProviders`）
- 內容投影（Content Projection，`<ng-content>`）

## OrderService 與相關 service 的作用域

- 作用域（Scope）
- 草稿（Draft）
- 銷毀參考（`DestroyRef`）
- 生命週期（Lifecycle）
- 可替換實作（Swappable Implementation）

## Injection Context

- 注入情境（Injection Context）
- 目前注入器（Current Injector）
- 循環依賴（Circular Dependency）
- 服務定位器（Service Locator，反模式）
- 測試床（TestBed）
- 墊片（Shim）

## @Service 與 injectAsync

- 服務裝飾器（`@Service`）
- 自動提供（Auto-provided）
- 非同步注入（`injectAsync`）
- 預先載入（Prefetch）
- 程式碼區塊（Chunk）

