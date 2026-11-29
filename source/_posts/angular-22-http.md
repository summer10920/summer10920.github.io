---
title: 'Angular 22.2.7 HTTP 入門：HttpClient、錯誤處理 與攔截器骨架'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - RxJS
date: 2027-02-09 12:00:00
updated: 2027-02-09 12:00:00
---

![](assets/images/banner/angular.png)

OrderDesk 的訂單列表與下單頁終於要接真的 API。這一篇從「為什麼不直接用 `fetch`」開始，走過 `HttpClient` 的設定、GET 與 POST、Observable 為什麼「訂閱兩次就送兩次請求」、錯誤到底該在哪一層處理，最後寫出一支帶登入標頭的攔截器骨架。閱讀順序：手刻 `fetch` 的痛點 → `provideHttpClient` 與設定 → `OrderService` 與畫面接法 → cold Observable → 錯誤處理 → 攔截器 → 怎麼選 → 名詞。

<!-- more -->

本篇鎖定 Angular 22.2.7，RxJS 7.8.2 只當 `HttpClient` 的回傳型別輕輕帶過：這裡把 Observable 當成「未來會送來一個值（或一個錯誤）的東西」，只用 `map`、`catchError`、`startWith` 幾個積木；`switchMap`、`shareReplay`、重試與 refresh token 這些需要真正懂流的做法，全部延後到 RxJS 系列，見 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}。領域型別沿用 TypeScript 7 系列的 `Order`，`http.get<Order>()` 為什麼不是驗證，見 {% post_link typescript-7-angular-idioms TypeScript 7.0.2 Angular 應用 %} 與 {% post_link typescript-7-production TypeScript 7.0.2 上線與驗證 %}。表單送出時怎麼把 `HttpErrorResponse` 掛回欄位，見 {% post_link angular-22-forms Angular 22 表單 %}；這些請求怎麼測、SSR 時請求怎麼不重複送，見 {% post_link angular-22-production Angular 22 專業實務 %}。

{% note warning %}
**版本**
本篇鎖定 Angular 22.2.7（TypeScript 6.0.3、RxJS 7.8.2、Node 24）。請求／回應與 `HttpErrorResponse` 的輸出，來自 22.2.7 的 `@angular/common/http` 對本機 Node HTTP 伺服器實際送出的結果；模板範例以 `ngc`（`strictTemplates`）編譯。引用型別宣告或原始碼處會標明來源。Network 面板、CORS 預檢、Cookie 這類瀏覽器專屬行為，以你本機 DevTools 為準。
{% endnote %}

{% note info %}
**22.2.7 容易誤判的三點**
「忘了 `provideHttpClient()` 會得到 `NullInjectorError`」在 22.2.7 不成立：`HttpClient` 預設就是 root 提供，沒註冊照樣可以送請求，真正會壞的是「攔截器靜默失效」，細節在下一章。另外兩點：`httpResource` 在錯誤狀態讀 `value()` 會丟例外；`withXhr()` 在伺服器端已被標示棄用——兩者都以 22.2.7 發佈檔的型別宣告為準。
{% endnote %}

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名檔，路徑以 `src/app/` 為根；元件採官方新版風格（類別名稱不加 `Component` 後綴），服務沿用系列的 `OrderService`。文中模板的雙花括號插值只出現在程式碼圍欄裡，避免 Hexo 的模板引擎在正文把它吃掉。
{% endnote %}

{% note info %}
**訂單編號**
入門與元件篇櫃檯示範常用 `A-1001` 這種簡寫；本篇起假後端／路由範例多用 `ORD-1001`、`ORD-1042`。兩者都是 OrderDesk 訂單 id，只是示範資料集不同，不是兩套系統。
{% endnote %}

# 為什麼要有 HttpClient

瀏覽器已經有 `fetch`，但手刻版訂單列表很快會在取消、錯誤分類、攔截器與測試替身上卡住。`HttpClient` 站在「元件／service 與網路之間」：統一回傳 Observable、接攔截器，並讓測試後端能攔下請求。

## 手刻 fetch 的第一版

OrderDesk 的客服後台要顯示訂單列表。先用 `fetch` 寫最直覺的版本，這是很多人的第一版：

```ts orders/order-list-fetch.ts
// orders/order-list-fetch.ts —— 第一版：直接用 fetch（有問題，請看下面的拆解）
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-order-list-fetch',
  template: `
    @if (loading) {
      <p>載入中…</p>
    }
    @for (o of orders; track o.id) {
      <p>{{ o.id }}：{{ o.status }}</p>
    }
  `,
})
export class OrderListFetch implements OnInit {
  orders: any[] = [];
  loading = true;

  async ngOnInit() {
    const res = await fetch('https://desk.example.com/api/orders?status=placed', {
      headers: { Authorization: 'Bearer ' + localStorage.getItem('token') },
    });
    this.orders = await res.json(); // 500 時這行才會丟 SyntaxError，而且 loading 永遠停在 true
    this.loading = false;
  }
}
```

這份通過 `ngc` 與 `strictTemplates` 編譯（編得過，這正是問題的一部分）。問題分兩種：一種是 `fetch` 本身的行為（下面輸出來自 Node 24 內建 `fetch` 對本機伺服器）；另一種是工程面的缺口。

先看行為。伺服器回 500 並附一頁 HTML、或回 200 但內容其實是登入頁 HTML 時：

```text
fetch 對 500 回應 res.ok = false，res.status = 500（fetch 沒有丟例外）
對 500 的 HTML 呼叫 json() SyntaxError：Unexpected token '<', "<html>Serv"... is not valid JSON
200 但內容是登入頁 HTML SyntaxError：Unexpected token '<', "<html>login</html>" is not valid JSON
```

這三行說明 `fetch` 的設計：它只在**網路層**失敗時才 reject；伺服器回 4xx／5xx，`fetch` 把它當成「成功拿到一個回應」，`res.ok` 是 `false` 但 Promise 是 resolved。新手最常見的連鎖反應就是：沒檢查 `res.ok` 就 `await res.json()`，結果使用者看到的錯誤不是「伺服器壞了」，而是 `Unexpected token '<'` 這種完全看不出原因的 `SyntaxError`；更糟的是這份程式碼一旦丟例外，`loading = false` 那一行根本沒執行，畫面永遠停在「載入中…」。

再看工程面。手刻版少了四樣東西：

- **沒有統一的錯誤通道。** 每個呼叫點都要自己寫 `if (!res.ok)`，漏一個就是上面的狀況。
- **標頭到處複製。** 每個請求都要自己加 `Authorization`；登入過期時要統一導回登入頁，只能改每一個呼叫點。
- **沒有型別。** `any[]` 一路傳進模板，欄位拼錯編譯不會警告。
- **很難測。** 元件直接呼叫全域 `fetch`，單元測試只能去替換全域物件。

## HttpClient 提供的四件事

`HttpClient` 是 `@angular/common/http` 提供的 service，剛好對應上面四個缺口：

- **非 2xx 走錯誤通道。** 回應狀態碼 4xx／5xx 會變成 Observable 的 error，丟出 `HttpErrorResponse`，不會「假裝成功」。
- **攔截器。** 所有請求都經過同一條函式鏈，加標頭、記錄、統一處理 401 只寫一次。
- **泛型回傳型別。** `http.get<Order[]>(url)` 讓下游有型別；但這只是型別斷言，不是執行期驗證（下一章細講）。
- **可抽換的後端。** 測試時換成 `provideHttpClientTesting()`，不必替換全域 `fetch`；SSR 時也由 Angular 處理傳輸。

整條路徑長這樣：

{% mermaid graph LR %}
A["元件<br/>OrderList"] --> B["OrderService<br/>inject(HttpClient)"]
B --> C["攔截器鏈<br/>authInterceptor …"]
C --> D["HttpBackend<br/>預設 FetchBackend"]
D --> E["OrderDesk API<br/>/api/orders"]
E -. "Observable 的值或錯誤" .-> A
classDef ours fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef net fill:#ffe9d6,stroke:#e65100,color:#bf360c
class A,B,C ours
class D,E net
{% endmermaid %}

綠色是你寫的程式，橘色是網路與伺服器。本篇處理綠色那三段，橘色的部分只在需要時帶到。

{% note info %}
**Angular 22 的預設後端已經是 fetch**
22.2.7 的型別宣告寫著：`withFetch()` 已標示 `@deprecated`，理由是「不再需要，`FetchBackend` 就是預設的 `HttpBackend`」。所以新專案不要再寫 `withFetch()`。代價是 Fetch API 沒有「上傳進度」事件；真的要做上傳進度條，才改用 `provideHttpClient(withXhr())` 換回 XHR 後端。Angular 13 時代的 `HttpClientModule` 寫法，歷史對照見 {% post_link angular-13-http-auth-dynamic Angular 13 HTTP 與驗證 %}；本系列不用 NgModule。
{% endnote %}

# 設定 provideHttpClient

Standalone 專案在 `app.config.ts` 用 `provideHttpClient(...)` 做配置（含攔截器）；22.2.7 裡就算沒寫也能 `inject(HttpClient)`，但攔截器會靜默失效。API 根網址做成 `InjectionToken`，換環境只改一處；預設走 fetch 後端，需要上傳進度再改 XHR。

## 在 app.config.ts 註冊

Standalone 專案沒有 `AppModule`，provider 全部放在 `app.config.ts` 的 `providers`。先把 API 根網址做成 `InjectionToken`，放在獨立檔案（不放進 `app.config.ts`，避免 `app.config.ts` 與攔截器互相 import 形成循環）。換環境、測試時只改這一處：

```ts http/api-base-url.ts
// http/api-base-url.ts —— API 根網址（DI 篇的同一個 token）
import { InjectionToken } from '@angular/core';

export const API_BASE_URL = new InjectionToken<string>('API_BASE_URL', {
  providedIn: 'root',
  factory: () => '/api', // 沒人另外提供時的預設值
});
```

```ts app.config.ts
// app.config.ts —— 應用層設定
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { authInterceptor } from './http/auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideHttpClient(withInterceptors([authInterceptor])), // 攔截器清單在這裡登記
  ],
};
```

`provideHttpClient()` 的參數是「功能（feature）」：`withInterceptors([...])` 登記函式型攔截器，`withXhr()` 換成 XHR 後端，`withInterceptorsFromDi()` 才是相容舊的 class 型攔截器（型別宣告建議優先用函式型，並說明 DI 提供的攔截器「可能在之後的版本被淘汰」）。沒有特別配置時，`provideHttpClient()` 不帶參數就夠用。另外型別宣告也寫著：預設會幫你設定 XSRF 防護，要關掉或調整用 `withNoXsrfProtection()`／`withXsrfConfiguration()`，這部分取決於後端的 Cookie 設計，本篇不展開。

## 忘了註冊會怎樣

最常見的第一個狀況：`OrderService` 寫好了、元件也用了，卻沒有在 `app.config.ts` 放 `provideHttpClient()`。直覺上可能以為會報 `NullInjectorError`，但在 22.2.7 建立一個**沒有任何 HTTP provider** 的注入器，直接 `inject(HttpClient)` 並送 GET，結果是：

```text
inject(HttpClient)（沒有 provideHttpClient） 成功，沒有丟任何錯誤
c.get('/orders') 成功送出，伺服器收到請求，回傳 []
```

為什麼？型別宣告對 `provideHttpClient` 的第一句說明就是：「`HttpClient` 服務預設就提供在 root」。也就是說，22.2.7 的 `HttpClient` 是 `providedIn: 'root'` 的服務，沒有人註冊也拿得到。那 `provideHttpClient()` 還要寫嗎？要，因為它做的是**配置**，不是「讓 HttpClient 存在」。差別用一個實驗看最清楚：同一支登入攔截器，一個注入器有 `provideHttpClient(withInterceptors([auth]))`、一個沒有，各送一次請求，看伺服器收到的 `Authorization`：

```text
沒有 provideHttpClient（攔截器沒登記） 伺服器收到的 Authorization：null
provideHttpClient(withInterceptors([auth])) 伺服器收到的 Authorization："Bearer T"
```

所以真正的陷阱不是「畫面直接壞掉」，而是**悄悄地少了功能**：忘了登記，請求照常送、也成功，但攔截器完全沒有執行，使用者看到的症狀是「明明登入了，每個 API 都 401」。排錯的第一步是看 `app.config.ts`（或測試的 provider 清單）有沒有 `provideHttpClient(withInterceptors([...]))`，而不是去翻攔截器的邏輯。

{% note warning %}
**不要讓兩個注入器各自配置**
這說明一件事：攔截器登記在哪個注入器，就只有那個注入器的 `HttpClient` 有。型別宣告對 `withRequestsMadeViaParent()` 的說明也印證這點：即使父層的 `HttpClient` 設了攔截器，子層另外配置的 `HttpClient` 不會自動套用。要讓整個應用共用同一條攔截器鏈，就只在 `app.config.ts` 放一次 `provideHttpClient(...)`；子環境真的需要沿用父層管線時，才用 `withRequestsMadeViaParent()`，本篇不用。
{% endnote %}

## 後端選擇：Fetch 與 XHR

`provideHttpClient()` 預設的後端是 `FetchBackend`，底層是瀏覽器（或 Node）的 `fetch`。什麼時候才要換回 XHR？只有一個理由：**你需要上傳進度**。對一個本機伺服器做 `observe: 'events'` 加 `reportProgress: true` 的下載，收到的事件類型依序是：

```text
Sent → ResponseHeader → DownloadProgress → Response
```

下載進度（`DownloadProgress`）在 fetch 後端是有的；`Sent`（請求送出）與最後的 `Response` 也都有。**沒有的是上傳進度**：型別宣告對 `withFetch` 的註解寫得很直接，「Fetch API 不支援上傳的進度回報」。所以做檔案上傳畫面、需要「已上傳 37%」進度條時，才改用 `provideHttpClient(withXhr())`。

{% note warning %}
**不要在 SSR 環境用 withXhr**
`withXhr()` 的型別宣告用「critical」等級的警告寫著：伺服器端的 XHR 支援已經 **deprecated**，預計在 Angular 23 移除，因為底層的 `xhr2` 函式庫處理轉址（redirect）不安全，例如可能在跨網域轉址時把 `Authorization` 標頭一起轉出去，也容易被轉址迴圈打成阻斷服務。如果你的專案要做 SSR，後端就留預設的 fetch；需要上傳進度的頁面若在伺服器端也會執行，請把上傳的功能限制在瀏覽器端。
{% endnote %}

還有一個取捨值得知道：被取消（`unsubscribe`）的請求怎麼處理？伺服器對一個請求要 400 毫秒才回應，在 100 毫秒時取消訂閱；對照組是同樣的請求但不取消。伺服器用回應物件的 `close` 事件加上「回應是否已完整送出」判斷連線是不是在回應完成前被中斷：

```text
100 毫秒時 unsubscribe 伺服器看到請求開始，且連線在回應完成前被中斷：true
不取消（對照組） 伺服器看到請求開始，連線沒有被中斷：false
```

也就是說，**取消訂閱 = 中止請求**：`FetchBackend` 的原始碼裡，訂閱的清理函式會在請求尚未完成時呼叫 `AbortController` 的 `abort()`。這個性質是後面「元件銷毀時，進行中的請求會怎樣」一節、以及 RxJS 系列 `switchMap` 取消前一個請求的基礎，這裡先記住就好。

## 型別是斷言，不是驗證

`http.get<Order[]>(url)` 的 `<Order[]>` 只讓編譯器相信「回來的就是 `Order[]`」。伺服器若少給欄位、多給欄位、甚至回了完全不同的東西（例如前面的登入頁 HTML），執行期都不會有任何檢查：

```ts http/order-model.ts
// http/order-model.ts —— OrderDesk 領域模型（本篇用到的最小子集）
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
  items: readonly OrderItem[];
  note?: string;
}

export interface CreateOrderRequest {
  items: readonly OrderItem[];
  note?: string;
}
```

後台版本日後會變，伺服器也會出事，所以真正的把關是在 service 的邊界用 schema 驗證（TypeScript 系列講過的 `safeParse`），這部分見 TypeScript 上線篇。本篇為了聚焦 HTTP 本身，直接用泛型，請把它當成「約定」而不是「保證」。後面「httpResource 與 HttpClient 怎麼選」一節會看到，`httpResource` 有 `parse` 選項，正是為了讓你把驗證放在這個位置。

# GET 與 POST

OrderDesk 的讀寫都集中在 `OrderService`：查詢參數與路徑參數要讓 `HttpParams`／網址編碼處理，不要自己拼字串。接到畫面有 `async` pipe、`toSignal`、`httpResource` 三條路；漏了 `subscribe`（或等效的訂閱），請求根本不會送出。

## OrderService

把所有跟 `/api/orders` 有關的呼叫收進一個 service，元件不碰 URL。它需要兩樣東西：`HttpClient` 與 API 根網址，各一行 `inject()`：

```ts http/order.service.ts
// http/order.service.ts —— 訂單 API 的唯一入口
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import type { Observable } from 'rxjs';
import { API_BASE_URL } from './api-base-url';
import type { CreateOrderRequest, Order, OrderStatus } from './order-model';

@Injectable({ providedIn: 'root' })
export class OrderService {
  private readonly http = inject(HttpClient);
  private readonly base = inject(API_BASE_URL);

  list(status?: OrderStatus): Observable<Order[]> {
    return this.http.get<Order[]>(`${this.base}/orders`, { params: status ? { status } : {} });
  }

  get(id: string): Observable<Order> {
    return this.http.get<Order>(`${this.base}/orders/${encodeURIComponent(id)}`);
  }

  create(draft: CreateOrderRequest): Observable<Order> {
    return this.http.post<Order>(`${this.base}/orders`, draft);
  }

  // 表單篇的訂單備註表單用的就是這個方法
  saveNote(id: string, body: { note: string; notifyCustomer: boolean }): Observable<Order> {
    return this.http.patch<Order>(`${this.base}/orders/${encodeURIComponent(id)}/note`, body);
  }
}
```

這份通過 `ngc` 編譯；同一份邏輯接上 Node 本機伺服器的結果：

```text
送 POST create({ items: [] }) 伺服器收到：POST，content-type = application/json，body = {"items":[]}
saveNote('ORD 1/2', {...}) 伺服器收到：PATCH /api/orders/ORD%201%2F2/note
list()（沒有 status） 伺服器收到：/api/orders（沒有多餘的 ?）
params: { status:'placed', q:'王 小明&x' } /api/orders?status=placed&q=%E7%8E%8B%20%E5%B0%8F%E6%98%8E%26x
HttpParams().append('tag','a').append('tag','b').set('page',2) /api/orders?tag=a&tag=b&page=2
```

**逐項解析**

- **JSON 是預設。** 物件 body 會自動 `JSON.stringify` 並設成 `application/json`，不用手動設標頭。讀取的預設也是 JSON，所以 `get<Order[]>` 會把回應文字 parse 成物件；回應不是 JSON 時會出錯（下一節錯誤章會看到）。
- 查詢參數用 `params`，不要自己拼字串。 值裡有空白、中文、`&` 時，`params` 會正確編碼（上面 `q` 的輸出）；手動寫 `` `?q=${keyword}` `` 遇到 `&` 就會把一個參數切成兩個，這是常見的查詢壞掉原因。想送同名多值（`tag=a&tag=b`），用 `HttpParams` 的 `append`。
- 路徑參數用 `encodeURIComponent`。訂單編號正常都是 `A-1001`／`ORD-1001` 這類字串，但只要有一次是含空白或斜線的字串（上面的 `ORD 1/2`），沒編碼的 `/` 會變成路徑的另一層。service 是唯一的拼接位置，所以在這裡統一處理。
- `HttpParams`、`HttpHeaders` 都是不可變的。 `new HttpParams().set('x', '1')` 回傳的是新物件，原物件不變，`p.set(...)` 沒接回傳值時 `toString()` 仍是空字串，標頭同理。這個性質會在攔截器章再出現一次，因為 `HttpRequest` 也是不可變的。
- 回傳型別是 `Observable<Order[]>`，不是 `Promise`。 請求要等有人 `subscribe` 才會送出，這是整篇最重要的觀念，下一章專門講。

漏了訂閱會怎樣？寫一個「送出」按鈕但忘了訂閱：

```ts http/order-form-wrong.ts
// http/order-form-wrong.ts —— 錯：呼叫了 create，但沒有人訂閱
import { Component, inject } from '@angular/core';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-form-wrong', template: `<button (click)="submit()">送出</button>` })
export class OrderFormWrong {
  private readonly orders = inject(OrderService);

  submit() {
    this.orders.create({ items: [] }); // 沒有 subscribe：什麼都不會發生
  }
}
```

這份會通過編譯，TypeScript 不會警告，因為「建立了一個 Observable 然後丟掉」是合法的程式。結果是：呼叫 `create()` 之後等 100 毫秒，伺服器收到的請求數是 0；補上訂閱（或 `firstValueFrom`）之後才變成 1。使用者的症狀是「按了送出沒反應，也沒有錯誤」，看 Network 面板會發現根本沒有請求。這是 `HttpClient` 與 `fetch` 最大的行為差異：`fetch(...)` 一呼叫就送，`http.post(...)` 要訂閱才送。

## 更新與刪除：方法語意與冪等

`OrderService` 目前有 GET 與 POST。HTTP 還有 PUT、PATCH、DELETE，在 `HttpClient` 裡都是同名方法：`put`、`patch`、`delete`，參數形狀與 `post` 相同（網址、body、選項）。真正要記的不是怎麼呼叫，而是各方法的**語意**，因為後面「重試」那一節會用到：

- **GET**：讀取，不改變資料，重複送結果相同。
- **PUT**：用整份資料取代，重複送結果相同（冪等）。
- **PATCH**：只改部分欄位；是否冪等取決於寫法（「把備註設成 X」冪等，「庫存減 1」不冪等）。
- **DELETE**：刪除，重複送結果相同（第二次通常是 404，但資料狀態相同）。
- **POST**：建立或觸發動作，**不冪等**，重複送可能重複建立。

```ts http/order.service.ts
// http/order.service.ts —— 在 OrderService 補上：刪除草稿
remove(id: string): Observable<void> {
  return this.http.delete<void>(`${this.base}/orders/${encodeURIComponent(id)}`);
}
```

這個方法放進完整的 `OrderService`，在 `strictTemplates` 開啟時可編譯通過；對本機伺服器，送出的是 `DELETE /api/orders/ORD-1`，伺服器回 `204 No Content`（沒有內容）時，`Observable` 發出的值是 `null`，不是 `undefined`，也不是空物件。所以 `Observable<void>` 的型別有一點「善意謊言」：值實際上是 `null`；訂閱時不要讀它的值，只在乎 `next` 被呼叫（成功）或 `error` 被呼叫（失敗）。

## 讀回應標頭：observe 與 responseType

`get<Order[]>()` 預設只給你「回應內容」。客服後台有個「匯出 CSV」按鈕，伺服器用回應標頭 `Content-Disposition` 告訴瀏覽器建議的檔名，這時只拿內容不夠，要連標頭、狀態碼一起拿。`HttpClient` 的第二個維度是兩個選項：

- `observe`：要看什麼。預設 `'body'` 只回內容；`'response'` 回完整的 `HttpResponse`（狀態碼、標頭、內容）；`'events'` 回事件流（有進度事件，下一章用）。
- `responseType`：怎麼解讀內容。預設 `'json'`；CSV 這類純文字用 `'text'`，下載檔案用 `'blob'`。

```ts http/order.service.ts
// http/order.service.ts —— 在 OrderService 補上：匯出 CSV
import { HttpResponse } from '@angular/common/http';

// 匯出 CSV：要讀回應標頭（檔名），所以用 observe: 'response'
exportCsv(status: OrderStatus): Observable<HttpResponse<string>> {
  return this.http.get(`${this.base}/orders/export`, { params: { status }, observe: 'response', responseType: 'text' });
}
```

這個方法放在完整的 `OrderService` 裡可通過 `ngc` 編譯，回傳型別 `HttpResponse<string>` 是由選項組合推導出來的：`responseType: 'text'` 讓內容型別變成 `string`，`observe: 'response'` 讓整個回傳被 `HttpResponse` 包起來。對本機伺服器（回 `text/csv` 與 `Content-Disposition: attachment; filename="orders-placed.csv"`）：

```text
exportCsv('placed') status 200
 headers.get('content-disposition') = attachment; filename="orders-placed.csv"
 body = "id,status\nORD-1,placed\n"（typeof 是 string，沒有被當成 JSON 解析）
```

兩個細節：第一，如果 `responseType` 沒改成 `'text'`，`HttpClient` 會拿 CSV 去做 JSON parse，結果就是前面看過的「Http failure during parsing」，`status` 是 200 的 `HttpErrorResponse`；第二，跨網域時（API 與前端不同 origin）瀏覽器預設只讓 JavaScript 讀到少數安全的標頭，`Content-Disposition` 需要伺服器用 `Access-Control-Expose-Headers` 明確放行，否則 `headers.get(...)` 會是 `null`。第二點是瀏覽器的 CORS 規則，Node 裡沒有這層限制；瀏覽器請自己用 Network 面板確認。

## 用 async pipe 接上畫面

最短的接法是不訂閱，把 Observable 直接交給模板的 `async` pipe：

```ts orders/order-list-async.ts
// orders/order-list-async.ts —— async pipe 接上 Observable
import { AsyncPipe } from '@angular/common';
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { OrderService } from '../http/order.service';

@Component({
  selector: 'app-order-list-async',
  imports: [AsyncPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (orders$ | async; as orders) {
      @for (o of orders; track o.id) {
        <p>{{ o.id }}：{{ o.status }}</p>
      } @empty {
        <p>目前沒有訂單</p>
      }
    } @else {
      <p>載入中…</p>
    }
  `,
})
export class OrderListAsync {
  protected readonly orders$ = inject(OrderService).list('placed');
}
```

`async` pipe 替你做三件事（依官方文件）：訂閱、值到了就標記需要更新畫面、元件銷毀時自動取消訂閱；取消訂閱在 `HttpClient` 上等於中止還在飛的請求（上一章看過）。它的限制是：只有「值」，沒有錯誤處理。若請求失敗，Observable 以錯誤結束，`async` pipe 會把錯誤丟出去；畫面沒有地方可以顯示失敗。所以 `async` pipe 適合「資料一定會來」或你已經在 Observable 上自己 `catchError` 的簡單場景；要顯示載入中、失敗、空狀態三種畫面，用下一節的做法比較穩。

## 用 toSignal 接成 signal

Angular 22 的主線是 signal，所以更常見的接法是把 Observable 轉成 signal，並把「載入中、成功、失敗」做成資料。先看一個容易踩的坑，用 `toSignal` 直接接，不處理錯誤：

```text
toSignal(請求) 剛建立時 s() 回傳 undefined
請求以 500 失敗後再讀 s() 丟出例外，例外的類型是 HttpErrorResponse，status = 500
```

用 `HttpTestingController` 在 Node 裡可以看到：`toSignal` 會把 Observable 的錯誤「存起來」，**下一次讀 signal 時才丟出**。也就是說，在模板裡讀 `orders()`，整個畫面的渲染會在讀的那一刻炸掉。所以錯誤必須在 `toSignal` 之前就轉成資料：

```ts orders/order-list-state.ts
// orders/order-list-state.ts —— 載入狀態做成資料：loading / ok / error
import { ChangeDetectionStrategy, Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, startWith } from 'rxjs';
import { describeHttpError } from '../http/http-error';
import type { Order } from '../http/order-model';
import { OrderService } from '../http/order.service';

type LoadState =
| { kind: 'loading' }
| { kind: 'ok'; orders: readonly Order[] }
| { kind: 'error'; message: string };

@Component({
  selector: 'app-order-list-state',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @switch (state().kind) {
      @case ('loading') {
        <p>載入中…</p>
      }
      @case ('error') {
        <p role="alert">載入失敗</p>
      }
      @default {
        @for (o of ok(); track o.id) {
          <p>{{ o.id }}：{{ o.status }}</p>
        } @empty {
          <p>目前沒有訂單</p>
        }
      }
    }
  `,
})
export class OrderListState {
  readonly state = toSignal(
  inject(OrderService).list('placed').pipe(
  map((orders): LoadState => ({ kind: 'ok', orders })),
  catchError((err) => of<LoadState>({ kind: 'error', message: describeHttpError(err) })),
  startWith<LoadState>({ kind: 'loading' }),
  ),
  { initialValue: { kind: 'loading' } as LoadState },
  );

  protected readonly ok = computed(() => {
    const s = this.state();
    return s.kind === 'ok' ? s.orders : [];
  });
}
```

`describeHttpError` 放在下一章。管線對一個回 500 的伺服器，結果是：

```text
loading → error（status 500） 訂閱後依序收到 { kind: 'loading' }、{ kind: 'error', s: 500 }
```

**逐項解析**

- `map` 把成功的陣列包成 `{ kind: 'ok' }`；`catchError` 把失敗**變成一個正常的值** `{ kind: 'error' }`，所以 Observable 不會以錯誤結束，`toSignal` 也就不會在讀取時丟例外；`startWith` 在訂閱當下先送一個 `loading`。
- `startWith` 是同步發出的，所以「`toSignal(of(1), { initialValue: 0 })` 讀到的是 `1`」：同步發出的值會蓋過 `initialValue`。那為什麼還要給 `initialValue`？因為沒給的話，`toSignal` 的型別是 `LoadState | undefined`，模板每次都要處理 `undefined`；給了之後型別就乾淨。
- 三種狀態用 `@switch` 的 `kind` 分開，模板不需要 `loading`、`error`、`data` 三個互相可能矛盾的旗標（避免出現「載入中同時又有錯誤」這種不可能的組合）。這個「用 union 表達互斥狀態」的手法，來自 TypeScript 系列的可辨識聯集。
- `toSignal` 要在注入環境裡呼叫（欄位初始化就是），元件銷毀時它會自動取消訂閱；與 `takeUntilDestroyed` 的邊界、為什麼必須在注入環境，見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。

`catchError` 這個運算子的完整行為（它能怎麼回傳、什麼時候不該吞掉錯誤），在 RxJS 系列的錯誤處理章有展開；本篇只用它做一件事：把失敗轉成資料。

## 把載入狀態收成一個函式

`OrderListState` 那一段看起來不短：`map`、`catchError`、`startWith`、`toSignal`、一個 `LoadState` 型別。訂單詳情、客戶資料、商品清單……每個畫面都要一份，複製貼上第三次的時候就該抽出來。抽成泛型函式：

```ts http/load-state.ts
// http/load-state.ts —— 把 Observable 轉成 loading / ok / error 三態的 signal
import { Signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, type Observable, of, startWith } from 'rxjs';
import { describeHttpError } from './http-error';

export type LoadState<T> =
| { readonly kind: 'loading' }
| { readonly kind: 'ok'; readonly data: T }
| { readonly kind: 'error'; readonly message: string };

// 必須在注入環境呼叫（欄位初始化、建構子），因為 toSignal 需要
export function loadState<T>(source$: Observable<T>): Signal<LoadState<T>> {
  return toSignal(
  source$.pipe(
  map((data): LoadState<T> => ({ kind: 'ok', data })),
  catchError((err) => of<LoadState<T>>({ kind: 'error', message: describeHttpError(err) })),
  startWith<LoadState<T>>({ kind: 'loading' }),
  ),
  { requireSync: true }, // startWith 同步發出第一個值，所以保證一定有值，型別不含 undefined
  );
}
```

```ts orders/order-detail-state.ts
// orders/order-detail-state.ts —— 用 loadState 載入一張訂單
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { loadState } from '../http/load-state';
import { OrderService } from '../http/order.service';

@Component({
  selector: 'app-order-detail-state',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @let s = state();
    @switch (s.kind) {
      @case ('loading') {
        <p>載入中…</p>
      }
      @case ('error') {
        <p role="alert">{{ s.message }}</p>
      }
      @case ('ok') {
        <h2>{{ s.data.id }}：{{ s.data.status }}</h2>
      }
    }
  `,
})
export class OrderDetailState {
  // 一次性載入：編號固定的示範頁（編號會變的詳情頁，改用 httpResource）
  protected readonly state = loadState(inject(OrderService).get('ORD-1001'));
}
```

模板裡 `@switch (s.kind)` 的每個 `@case` 裡，`s.message`、`s.data` 都有正確的型別縮小（讀 `error` 分支的 `message`，或 `ok` 分支的 `data`，編譯器都沒有報錯）。行為對本機伺服器跑過，用同一個函式分別載入一張存在的訂單與一張伺服器會回 500 的訂單：

```text
載入存在的訂單 一開始 kind = loading；回應到了之後 kind = ok
載入會失敗的訂單 一開始 kind = loading；回應到了之後 kind = error，message = 伺服器忙碌中，請稍後再試
```

**解析**

- `requireSync: true` **取代** `initialValue`。 它是在對 `toSignal` 保證「這個 Observable 訂閱時會同步發出第一個值」，這樣 signal 的型別不會帶 `undefined`；如果來源其實不同步發值，會在執行期丟錯。這裡的保證來自 `startWith`，所以安全；用 `toSignal` 轉換其他來源時，不要隨便照抄 `requireSync`。
- 泛型 `T` 讓 `data` 保留型別。模板裡 `s.data.id` 的型別來自 `OrderService.get()` 的回傳，不是 `any`。
- **這個函式有兩個限制，得認清。** 第一，它必須在注入環境呼叫，因為 `toSignal` 需要；第二，來源 Observable 在函式呼叫的當下就建立並訂閱，所以**輸入若是 signal 就不適用**：如果你寫 `loadState(api.get(this.id()))`，在欄位初始化時 `this.id()` 還讀不到元件輸入的值（輸入是在初始化之後才設定）。載入的目標會隨 signal 改變時，就是 `httpResource` 的主場，它會自己追蹤網址函式裡讀到的 signal。
- **錯誤只留一句話。** 為了簡單，狀態裡只放了 `message`；如果畫面需要依狀態碼做不同處理（例如 404 顯示「找不到」按鈕、401 導回登入），把 `HttpErrorResponse` 或 `status` 也放進 `error` 狀態即可。

## 元件銷毀時，進行中的請求會怎樣

使用者點進訂單頁，請求還在飛，馬上又切到別頁，元件被銷毀了。這個請求該怎麼辦？答案取決於你**怎麼訂閱**。三種訂閱方式對照：請求要 300 毫秒才回應，80 毫秒時銷毀注入器（等同元件被銷毀，`DestroyRef` 觸發），伺服器端用回應物件的 `close` 事件判斷連線是否在回應完成前被中斷：

```text
toSignal 訂閱 銷毀後連線被中斷：true（請求被中止）
subscribe 加上 takeUntilDestroyed() 銷毀後連線被中斷：true（請求被中止）
單純 subscribe，沒有任何清理 銷毀後連線被中斷：false（請求繼續跑完）
```

**逐項解析**

- `toSignal` 與 `async` pipe 這類框架幫你管理的訂閱，銷毀時自動取消。 `toSignal` 這項可以從下面的輸出確認；`async` pipe 的行為依官方文件。用它們接畫面，你不需要寫任何清理。
- 手動 `subscribe` 沒有自動清理。 上面第三列：元件都不存在了，請求還是跑完，回呼還是會執行；如果回呼裡操作元件的 signal，雖然不一定報錯，但這是白費的工作與潛在的過期更新。需要手動訂閱（例如事件處理函式以外的場景）時，加 `takeUntilDestroyed()`，第二列證明它會中止請求；它的限制是必須在注入環境呼叫（前面的 `NG0203`）。
- **這個「不取消」有時反而是你要的。** 看前面 `OrderForm.submit()`：它是事件處理函式裡的一次性 POST。使用者按下送出、馬上離開頁面，你通常**希望這筆訂單還是送完**，而不是被中止。所以事件處理函式裡的單次寫入請求，不加 `takeUntilDestroyed()` 是合理的；加了，使用者離開頁面就等於取消送出，可能造成「以為送出了、其實沒有」的資料不一致。簡單的判斷原則：**讀取要跟著畫面走，寫入要跟著使用者的意圖走。**

`takeUntilDestroyed` 的完整用法（`DestroyRef` 版本、與 `switchMap` 搭配取消前一個請求），在 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %} 與 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。

## 用 httpResource 接成 signal

如果畫面只是「顯示一份跟著某個 signal 變的資料」，Angular 22 還有第三條路：`httpResource`。型別宣告把它標為 `@publicApi 22.0`（穩定）；它是讀取專用的 signal 版 HTTP，請求網址函式裡讀到的 signal 一變，就重新送請求：

```ts orders/order-list-resource.ts
// orders/order-list-resource.ts —— httpResource 版本（只適合讀取）
import { httpResource } from '@angular/common/http';
import { ChangeDetectionStrategy, Component, signal } from '@angular/core';
import type { Order, OrderStatus } from '../http/order-model';

@Component({
  selector: 'app-order-list-resource',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (orders.isLoading()) {
      <p>載入中…</p>
    } @else if (orders.error()) {
      <p role="alert">載入失敗，請稍後再試。</p>
    } @else {
      @for (o of orders.value() ?? []; track o.id) {
        <p>{{ o.id }}：{{ o.status }}</p>
      }
    }
    <button type="button" (click)="orders.reload()">重新整理</button>
  `,
})
export class OrderListResource {
  readonly status = signal<OrderStatus>('placed');
  // status() 改變時，請求自動重送
  readonly orders = httpResource<Order[]>(() => ({ url: '/api/orders', params: { status: this.status() } }));
}
```

「參數變就重送」依官方文件；下面幾件事對照 22.2.7 的型別宣告與原始碼：

- **它真的走** `HttpClient`。 型別宣告說 `HttpResource` 是「以 `HttpClient` 為底」，包含攔截器與測試支援；原始碼裡 `httpResource` 的實作是 `injector.get(HttpClient)` 之後呼叫 `client.request(...)`。所以 `authInterceptor` 兩條路都會生效，`provideHttpClientTesting()` 也同樣能測。
- 錯誤狀態讀 `value()` 會丟例外。 `Resource.value` 的註解寫「目前的值，若資源處於錯誤狀態則丟出錯誤」。所以上面模板的判斷順序不能亂：先 `isLoading()`、再 `error()`，最後才讀 `value()`；寫成 `@if (orders.value())` 放在最前面，請求失敗時整個畫面會在渲染時丟錯。需要在任何狀態都能安全讀值時，用 `hasValue()`（會當作型別守衛，把值的型別從 `T | undefined` 縮成 `T`）。
- **狀態不只三種。** `status()` 的型別是 `'idle' | 'error' | 'loading' | 'reloading' | 'resolved' | 'local'`。`reloading` 是「已經有值、正在重新載入」，此時 `isLoading()` 也是 `true`，但舊值仍可讀；`local` 是你自己對 resource 呼叫 `set`／`update` 改過值的狀態（它是可寫的）。要做「重新整理時保留舊畫面」的體驗，用 `status()` 比 `isLoading()` 精準。
- `parse` **選項放驗證。** 前面「型別是斷言」一節說驗證要放在邊界，`httpResource` 的邊界就是 `parse`：型別宣告說它「收到 HTTP 層的原始值（JSON 是 `unknown`）、可以用來驗證或轉換型別，也很適合搭配 zod 這類執行期 schema 函式庫」：

```ts orders/order-parse.ts
// orders/order-parse.ts —— httpResource 的 parse：用 zod 驗證回應
import { httpResource } from '@angular/common/http';
import { Component, signal } from '@angular/core';
import { z } from 'zod';

const OrderSchema = z.object({
  id: z.string(),
  status: z.enum(['draft', 'placed', 'shipped', 'cancelled']),
  items: z.array(z.object({ sku: z.string(), name: z.string(), price: z.number(), qty: z.number() })),
  note: z.string().optional(),
});

@Component({
  selector: 'app-order-detail-resource',
  template: `
    @switch (order.status()) {
      @case ('loading') {
        <p>載入中…</p>
      }
      @case ('error') {
        <p role="alert">資料格式不符或載入失敗</p>
      }
      @default {
        @if (order.hasValue()) {
          <h2>{{ order.value().id }}</h2>
        }
      }
    }
  `,
})
export class OrderDetailResource {
  readonly id = signal('ORD-1001');
  // parse 收到的是 HTTP 層的原始值（unknown），驗證通過才變成有型別的 Order
  readonly order = httpResource(() => `/api/orders/${encodeURIComponent(this.id())}`, {
    parse: (raw) => OrderSchema.parse(raw),
  });
}
```

這份用 `ngc` 編譯過（zod 4）。`parse` 丟出例外時資源會進入錯誤狀態，模板的 `error` 分支就會接到，不需要另外寫 `catchError`；模板只依賴 `status()` 判斷，不依賴例外是否被包成 `HttpErrorResponse`。

選擇的條件很簡單：

- **畫面要顯示一份會跟著 signal 變的資料，且是 GET** → `httpResource`，省掉手動 loading／error 狀態與重送邏輯。
- **寫入（POST／PUT／PATCH／DELETE）、要讀回應標頭、要自己組合多個請求** → `HttpClient`。`httpResource` 的請求物件雖然能指定 `method` 與 `body`，但它的設計是「讀取」：網址一變就自動重送，用在寫入上會把「送出」變成「資料變了就送」，語意不對。
- **只想一次性載入、之後不再變** → `HttpClient` 加 `toSignal` 或 `async` pipe 也夠用，不必為了趕流行改成 `httpResource`。

本篇後面的章節，主角仍然是 `HttpClient`，因為 cold Observable、錯誤型別與攔截器都是它的範圍。

# Cold Observable：訂閱幾次，送幾次

`HttpClient` 回傳的是 cold Observable：每多一次訂閱就多送一次請求。模板裡寫兩次 `| async`，Network 面板會看到兩筆相同的 GET；修法是共用同一份訂閱（例如 `httpResource` 或先 `toSignal`）。有些場景「重複送」反而是你要的，例如手動重新整理。

## 兩個 async pipe，兩次請求

客服主管要求在列表標題顯示「待處理訂單（N 筆）」。最直覺的寫法是在標題與列表各用一次同一個 Observable：

```ts orders/order-list-wrong.ts
// orders/order-list-wrong.ts —— 錯：同一個 cold Observable 被訂閱兩次
import { AsyncPipe } from '@angular/common';
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { OrderService } from '../http/order.service';

@Component({
  selector: 'app-order-list-wrong',
  imports: [AsyncPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>待處理訂單（{{ (orders$ | async)?.length ?? 0 }}筆）</h2>
    @for (o of orders$ | async; track o.id) {
      <p>{{ o.id }}：{{ o.status }}</p>
    }
  `,
})
export class OrderListWrong {
  protected readonly orders$ = inject(OrderService).list('placed'); // cold：每個 async 都是一次訂閱
}
```

編譯通過，畫面看起來也正常，標題和列表都有資料，**你不會從畫面發現問題**。問題在 Network 面板：同一個 URL 出現兩筆請求。建立一次 `http.get(...)` 的 Observable，在訂閱前伺服器收到 0 個請求；對它訂閱兩次之後，伺服器收到 2 個請求：

```text
建立 Observable 之後、訂閱之前 伺服器收到的請求數：0
訂閱兩次之後 伺服器收到的請求數：2
```

這是 Observable 的基本性質：**cold（冷）Observable 是「做一件事的食譜」，不是「做完的結果」**。每個訂閱者都會把食譜從頭執行一次，所以兩個訂閱者就是兩次請求。對照 Promise：`fetch(...)` 一呼叫請求就送了，之後不管 `await` 幾次，拿到的都是同一個結果；Observable 剛好相反，呼叫 `http.get(...)` 什麼都沒送，**訂閱才送，訂閱幾次送幾次**。

{% mermaid graph LR %}
A["orders$<br/>http.get 的食譜"] --> B["標題的 async<br/>訂閱 1"]
A --> C["列表的 async<br/>訂閱 2"]
B --> D["請求 1<br/>GET /api/orders"]
C --> E["請求 2<br/>GET /api/orders"]
classDef cold fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
classDef req fill:#ffe9d6,stroke:#e65100,color:#bf360c
class A cold
class D,E req
{% endmermaid %}

同樣的現象在測試裡也看得到。用 `HttpTestingController` 對同一個 Observable 訂閱兩次，再問「有沒有恰好一個 `/api/orders` 請求」：

```text
ctl.expectOne('/api/orders') 丟出的訊息：
Expected one matching request for criteria "Match URL: /api/orders", found 2 requests.
```

這個訊息很值得認得：下次你在測試裡看到 `found 2 requests`，先想「是不是同一個 cold Observable 被訂閱了兩次」，再去查是不是程式在呼叫兩次。測試的完整寫法見 {% post_link angular-22-production Angular 22 專業實務 %}。

兩次請求看起來只是浪費，但實務上會更糟：兩次請求可能在不同時間點回來、資料不同，標題顯示 12 筆、列表卻有 13 筆；若這是 POST（例如用同一個 Observable 在兩處顯示「建立結果」），**就會建立兩張訂單**。

## 本篇的處理方式

最單純的修法：**只訂閱一次**，把結果放進 signal，其他地方讀 signal。用上一章的 `toSignal`：

```ts orders/order-list-fixed.ts
// orders/order-list-fixed.ts —— 只訂閱一次，標題與列表讀同一份 signal
import { ChangeDetectionStrategy, Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { OrderService } from '../http/order.service';

@Component({
  selector: 'app-order-list-fixed',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>待處理訂單（{{ count() }}筆）</h2>
    @for (o of orders(); track o.id) {
      <p>{{ o.id }}：{{ o.status }}</p>
    }
  `,
})
export class OrderListFixed {
  // 只訂閱一次，後面誰讀都是同一份 signal 的值
  protected readonly orders = toSignal(inject(OrderService).list('placed'), { initialValue: [] });
  protected readonly count = computed(() => this.orders().length);
}
```

這份用 `ngc` 編譯過。`orders` 是一個 signal，讀它一百次也只有最初那一次訂閱；`count` 是衍生值，讀 `orders()` 而不是再碰 `orders$`。若你想繼續用 `async` pipe，也有同樣的修法：在模板最外層用 `@if (orders$ | async; as orders) { … }` 只訂閱一次，裡面全部讀 `orders` 這個別名，前面 `OrderListAsync` 就是這個寫法。

{% note info %}
**多個元件共用同一份請求，不在本篇**
上面解決的是「同一個元件裡重複訂閱」。如果是**不同元件**要共用同一次請求（例如列表頁與頁首的未讀數都要訂單資料），做法是讓共用的資料放進一個 service 的 signal，由 service 負責載入一次；或者在 Observable 上用 `shareReplay` 之類的運算子分享。後者需要理解「何時開始、何時結束、錯誤要不要快取」，見 {% post_link rxjs-7-subjects-share RxJS 7.8.2 Subject 與共享 %}。本篇不用，也不建議新手一開始就加。
{% endnote %}

## 重複訂閱什麼時候是對的

「訂閱幾次送幾次」不是缺點，是你可以利用的性質：

- **「重新整理」按鈕**：保留 Observable，再訂閱一次就是重新送一次；`httpResource` 的 `reload()` 做的是同一件事。
- **進入頁面就要拿最新資料**：元件每次建立都訂閱一次，天然不快取。
- **重試**：失敗後重新訂閱同一個 Observable 就是重打一次請求，RxJS 的 `retry` 就是這個機制。但要注意冪等：重試 GET 通常沒問題，重試 POST 可能重複下單，這個取捨在 RxJS 系列處理。

要避免的只有一種情況：**同一份資料、同一個畫面，無意間訂閱了兩次**。判斷方法很簡單：打開 DevTools 的 Network 面板，載入頁面，同一個 URL 出現多次就查。模板裡看到同一個 `xxx$ | async` 出現第二次，就該停下來想想。

# 錯誤處理

失敗時你拿到的是 `HttpErrorResponse`：斷線、401、422、5xx、回了 HTML，判斷方式不同。錯誤要轉成畫面能顯示的資料，而不是吞成空陣列——後者會讓客服以為「沒有訂單」，其實是 API 掛了。

## HttpErrorResponse 的分類

不管是網路斷了、伺服器回 4xx／5xx、還是回應內容不是合法 JSON，`HttpClient` 都用同一種錯誤類型：`HttpErrorResponse`。對一個本機伺服器分別觸發五種失敗，錯誤物件的重要欄位（`status`、`statusText`、`ok`、`error`）如下：

```text
回 500，內容 {"message":"boom"} status 500，statusText "Internal Server Error"，ok false，error = {"message":"boom"}
回 422，內容 {"message":"數量不可為 0"} status 422，error = {"message":"數量不可為 0"}
回 404，沒有內容 status 404，statusText "Not Found"，error = null
回 200，但內容是 HTML 登入頁 status 200，ok false，message "Http failure during parsing for …/api/orders/html"
連不上伺服器（連線被拒） status 0，statusText "Unknown Error"，ok false
所有情況都是 err instanceof HttpErrorResponse → true
```

這五行就是錯誤分類的全部依據，重點如下：

- `status` **是第一個分類依據。** 4xx 是「請求有問題」（401 沒登入、403 沒權限、404 找不到、409 版本衝突、422 內容驗證失敗），5xx 是「伺服器有問題」，`0` 是「根本沒收到回應」。
- `status === 0` **代表沒有 HTTP 回應。** 連線被拒絕、斷網、DNS 失敗都是 `0`；瀏覽器的 CORS 被擋也會呈現成 `0`（這點是常見瀏覽器行為；CORS 請用 Network 面板確認）。使用者能做的事和伺服器壞掉不同：他該檢查網路，而不是等一下再試。
- `error` **是伺服器回傳的內容（已 parse）。** 422 時它是物件，你可以從 `message` 或欄位名取得錯誤原因，表單篇用的就是這個欄位；404 沒有內容時是 `null`，所以讀它時要寫 `err.error?.message`，不能直接 `err.error.message`。
- 200 加上 `ok: false` 是 parse 失敗。 狀態碼成功，但內容不是合法 JSON（典型是 session 過期時，伺服器對所有網址回一頁登入 HTML、狀態碼仍是 200），`HttpClient` 會用一個 `status` 為 200 的 `HttpErrorResponse` 來通知，訊息是「Http failure during parsing」。這是 `HttpClient` 比手刻 `fetch` 好的地方：上面 `fetch` 版丟的是莫名其妙的 `SyntaxError`，這裡至少是一個有型別、有 URL 的錯誤，而且與其他失敗走同一個通道。這時 `err.error` 是 parse 失敗的例外物件，不是伺服器的內容。

## 把分類寫成一個函式

畫面最後要的是「一句使用者看得懂的話」。把上面的分類收進一個純函式，所有畫面共用：

```ts http/http-error.ts
// http/http-error.ts —— 把 HttpErrorResponse 翻成使用者看得懂的一句話
import { HttpErrorResponse } from '@angular/common/http';

export function describeHttpError(err: unknown): string {
  if (!(err instanceof HttpErrorResponse)) return '發生未預期的錯誤';
  if (err.status >= 200 && err.status < 300) return '伺服器回傳的內容格式不正確'; // 狀態碼成功，但內容解析失敗
  if (err.status === 0) return '連不上伺服器，請檢查網路後重試';
  if (err.status === 401) return '登入已過期，請重新登入';
  if (err.status === 403) return '你沒有權限執行這個操作';
  if (err.status === 404) return '找不到這筆資料';
  if (err.status === 409) return '資料已被他人修改，請重新整理';
  if (err.status === 422) return (err.error as { message?: string } | null)?.message ?? '送出內容有誤';
  return err.status >= 500 ? '伺服器忙碌中，請稍後再試' : '請求失敗';
}
```

這份用 `ngc` 編譯過，並用 22.2.7 的 `HttpErrorResponse` 建構實例逐一呼叫，結果如下：

```text
status 0 連不上伺服器，請檢查網路後重試
status 401 登入已過期，請重新登入
status 403 你沒有權限執行這個操作
status 404 找不到這筆資料
status 409 資料已被他人修改，請重新整理
status 422（body 有 message） 直接顯示伺服器給的 message
status 422（body 沒有 message 或為 null） 送出內容有誤
status 500 伺服器忙碌中，請稍後再試
status 418 請求失敗（其他 4xx 的後備）
status 200 但 parse 失敗 伺服器回傳的內容格式不正確
非 HttpErrorResponse 發生未預期的錯誤
```

三個設計選擇：

- 第一行先擋掉「不是 `HttpErrorResponse`」。 錯誤通道理論上只會有這個類型，但程式碼自己丟的例外（例如 `parse` 裡丟的 `ZodError`，或你自己的 bug）也會走同一個管道，函式的參數型別是 `unknown`，因為 `catchError` 與 `subscribe` 的 error 參數本來就是 `unknown`／`any`，不要假設它一定是 `HttpErrorResponse`。
- **函式回傳文字，不回傳元件該怎麼畫。** 文字可以進 `toast`、`<p role="alert">`，也可以進表單的欄位錯誤；「怎麼畫」留給呼叫端。
- **訊息本身不放技術細節。** `err.message`（例如 `Http failure response for http://…: 500 Internal Server Error`）是給開發者看的，會暴露內部網址；使用者看的字串要自己寫。

## 錯誤要變成資料，而不是被吃掉

前面「用 toSignal 接成 signal」已經看過正確做法：`catchError` 把失敗變成 `{ kind: 'error', message }`，畫面三個分支各自顯示。對照一個常見的壞寫法：

```ts orders/swallow.ts
// 錯：為了「不要讓畫面壞掉」，把錯誤吞掉換成空陣列
orders = toSignal(
inject(OrderService).list('placed').pipe(catchError(() => of([]))),
{ initialValue: [] },
);
```

這種寫法：對一個回 500 的伺服器訂閱，它最後收到的值是 `[]`，也就是**畫面顯示「目前沒有訂單」**。客服看到這句話，合理的判斷是「今天沒有待處理的單」，然後下班；實際上是 API 壞了，三十張單沒人處理。這類 bug 最難抓，因為沒有任何錯誤訊息，Console 是乾淨的。

所以原則是：**可以處理錯誤，但不能讓「失敗」與「空結果」長得一樣。** 具體做法：

- 失敗要有自己的畫面狀態（上一章的 `error` 分支、`role="alert"`）。
- 吞掉錯誤之前先問：呼叫者還需要知道嗎？如果需要（絕大多數畫面都需要），就不要在 service 層 `catchError`；service 讓錯誤流出去，由使用資料的那一層決定怎麼顯示。
- 真的要用「備用值」的場景（例如統計數字抓不到時顯示 `--`），備用值要明確可辨識，不要用跟正常空值相同的 `[]` 或 `0`。

## POST 的錯誤：停在送出按鈕上

讀取失敗，使用者可以重新整理；寫入失敗，使用者**輸入的內容還在畫面上**，不能因為錯誤就清掉。所以送出的錯誤要停在送出的那一頁，讓使用者可以修正後重送，同時要避免連按造成重複送出：

```ts http/order-form.ts
// http/order-form.ts —— 送出：成功與失敗各有狀態，送出中不能再按
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { describeHttpError } from './http-error';
import type { CreateOrderRequest } from './order-model';
import { OrderService } from './order.service';

@Component({
  selector: 'app-order-form',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" (click)="submit()" [disabled]="submitting()">
      {{ submitting() ? '送出中…' : '送出訂單' }}
    </button>
    @if (error(); as msg) {
      <p role="alert">{{ msg }}</p>
    }
    @if (createdId(); as id) {
      <p>已建立訂單{{ id }}</p>
    }
  `,
})
export class OrderForm {
  private readonly orders = inject(OrderService);
  protected readonly submitting = signal(false);
  protected readonly error = signal<string | null>(null);
  protected readonly createdId = signal<string | null>(null);

  protected submit() {
    const draft: CreateOrderRequest = { items: [{ sku: 'TEA-001', name: '烏龍茶', price: 280, qty: 2 }] };
    this.submitting.set(true);
    this.error.set(null);
    this.orders.create(draft).subscribe({
      next: (o) => { this.createdId.set(o.id); this.submitting.set(false); },
      error: (e) => { this.error.set(describeHttpError(e)); this.submitting.set(false); },
    });
  }
}
```

這份用 `ngc` 編譯過。這裡**直接** `subscribe` 是合理的：它發生在事件處理函式裡，是「使用者按一下做一次」的一次性請求，請求回應之後 Observable 就完成，不會留下需要手動清理的訂閱；`next` 與 `error` 都有處理，兩條路都把 `submitting` 還原。前面說「不要手動 subscribe 後塞欄位」針對的是載入資料給畫面顯示的場景，那種情況應該用 `toSignal` 或 `async` pipe。

這份有三個值得注意的地方：

- `submitting` **同時是「按鈕停用」與「避免重複送出」的依據。** 沒有它，使用者在網路慢時連按兩下就會送出兩次 POST，伺服器若沒有冪等保護就是兩張訂單。真正的保護要在伺服器（冪等鍵），前端的 `submitting` 只是減少意外。
- 錯誤訊息在 `error` signal，錯誤時不清掉表單內容。 這個元件的內容沒有畫面表單欄位，但規則是通用的：送出失敗時，不重設任何使用者輸入。
- **422 與欄位錯誤的對應，是表單篇的主題。** 上面的 `describeHttpError` 對 422 只取整體的 `message`；若伺服器回的是「哪個欄位有什麼問題」，要把錯誤掛回對應欄位，才不會只在頁面頂端顯示一句話。{% post_link angular-22-forms Angular 22 表單 %} 的「送出」一章，用 Signal Forms 的 `submit()` 把 `HttpErrorResponse` 轉成欄位錯誤；Signal Forms 的送出動作裡呼叫 `OrderService.saveNote()` 時，用的就是這份 service。

## 把 409 轉成領域錯誤

`describeHttpError` 把狀態碼翻成通用的一句話，但有些錯誤對**特定操作**有特定意義。取消訂單時伺服器回 409，意思是「這張訂單的狀態已經不允許取消」（例如已經出貨）；同樣的 409 在編輯備註時意思是「別人剛改過」。通用函式只能說「資料已被他人修改」，對取消訂單的客服來說太含糊。這時可以在 service 這一側，把 `HttpErrorResponse` 轉成**具名的領域錯誤**：

```ts http/order-errors.ts
// http/order-errors.ts —— 把 409 轉成領域錯誤
import { HttpErrorResponse } from '@angular/common/http';
import { catchError, type Observable, throwError } from 'rxjs';

// 領域錯誤：訂單狀態已經不允許這個操作（伺服器回 409）
export class OrderConflictError extends Error {
  constructor(readonly orderId: string) {
    super(`訂單 ${orderId} 的狀態已變更`);
  }
}

// 自訂運算子：把 409 轉成領域錯誤，其他錯誤原樣丟出去
export const mapOrderErrors = <T>(orderId: string) => (source: Observable<T>): Observable<T> =>
source.pipe(
catchError((err: unknown) =>
throwError(() => (err instanceof HttpErrorResponse && err.status === 409 ? new OrderConflictError(orderId) : err)),
),
);
```

```ts orders/order-cancel.ts
// orders/order-cancel.ts —— 取消訂單：領域錯誤有專屬訊息，其他錯誤走通用訊息
import { ChangeDetectionStrategy, Component, inject, input, signal } from '@angular/core';
import { describeHttpError } from '../http/http-error';
import { mapOrderErrors, OrderConflictError } from '../http/order-errors';
import { OrderService } from '../http/order.service';

@Component({
  selector: 'app-order-cancel',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" (click)="cancel()">取消訂單</button>
    @if (message(); as msg) {
      <p role="alert">{{ msg }}</p>
    }
  `,
})
export class OrderCancel {
  private readonly api = inject(OrderService);
  readonly orderId = input.required<string>();
  protected readonly message = signal<string | null>(null);

  protected cancel() {
    this.api.cancel(this.orderId()).pipe(mapOrderErrors(this.orderId())).subscribe({
      next: () => this.message.set('訂單已取消'),
      error: (e: unknown) =>
      this.message.set(e instanceof OrderConflictError ? '這張訂單已經出貨，無法取消' : describeHttpError(e)),
    });
  }
}
```

對一個會回 409 的訂單：

```text
經過 mapOrderErrors 的 409 e instanceof OrderConflictError → true；message「訂單 ORD-409 的狀態已變更」；orderId = "ORD-409"
沒經過 mapOrderErrors 的 409 仍是 HttpErrorResponse；describeHttpError 回「資料已被他人修改，請重新整理」
成功的請求經過 mapOrderErrors 原樣通過（回傳的訂單 status = "cancelled"）
```

這是一種取捨，不是必須：

- **好處**：畫面用 `instanceof OrderConflictError` 判斷，比到處寫 `err.status === 409` 清楚，也不會把「409 在這個操作的意義」散落在每個元件。
- **代價**：每多一種領域錯誤就多一個類別與一個轉換點；小專案可能比直接在 `error` 回呼裡判斷 `status` 更重。
- **範圍要小**：只轉換「對這個操作有特殊意義」的少數狀態碼，其他維持 `HttpErrorResponse` 往外丟，通用函式照常接住。
- **自訂運算子的型別**：`mapOrderErrors` 是「回傳運算子的函式」，運算子本身是 `Observable<T>` 到 `Observable<T>` 的函式，所以放進 `pipe()` 就能用，泛型 `T` 保持不變。RxJS 系列對自訂運算子有完整介紹，本篇只用到這個最簡單的形狀。

## 重試：先別對 POST 做

網路抖動時，「失敗就再試一次」很誘人，RxJS 有 `retry` 運算子，用一行就能加上去。Observable 是 cold 的，重試就是重新訂閱，也就是重新送一次請求。用一個永遠回 503 的伺服器，分別對 GET 與 POST 加上 `retry(2)`（失敗後最多再試兩次），伺服器實際收到幾次：

```text
GET /flaky-get 加 retry(2) 最後仍失敗（status 503），伺服器收到 3 次請求
POST /flaky-post 加 retry(2) 最後仍失敗（status 503），伺服器收到 3 次請求
```

兩個都收到 3 次，這個數字就是重點：**對 GET 重試通常安全（讀取不改變資料），對 POST 重試卻可能「重複下單」。** 如果伺服器真的處理成功了、只是回應在路上遺失（網路抖動的典型情況），前端看到的是失敗，重試就會再建立一張一模一樣的訂單；這裡的 503 是伺服器明確拒絕，但真實世界裡「伺服器已處理、前端沒收到回應」的情況無法從前端區分。

所以本篇的立場是：

- **預設不自動重試。** 先讓使用者看到錯誤，由人決定要不要再按一次（`OrderForm` 的做法）。
- **GET 要重試，先限定次數與間隔。** 無限重試或立即重試，在伺服器過載時會讓情況更糟；需要「指數退避」（等待時間逐次加倍）這類策略，見 RxJS 系列。
- **POST 要重試，先確認伺服器有冪等保護。** 常見做法是前端為每次「使用者意圖」產生一個唯一的冪等鍵（放在請求標頭），伺服器依鍵去重；沒有這個保護就不要自動重試寫入。這是後端與前端要一起設計的事。

`retry` 的完整行為（延遲、條件重試、與 `catchError` 的順序）在 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %} 的錯誤處理章，本篇只用它證明「重複訂閱就是重複請求」這件事。

## 錯誤放在哪一層

整理成對照，避免「每個畫面都寫一份 `catchError`」，也避免「全部丟給攔截器處理」：

- **畫面自己處理**：這個畫面專屬的失敗顯示（列表載入失敗的 `role="alert"`、送出失敗留在表單上）。
- **service 層保持乾淨**：只負責組 URL、參數與回傳型別，讓錯誤原樣流出；除非要把低階錯誤轉成領域錯誤（例如把 409 轉成「訂單已被修改」），否則不要吞。
- **攔截器處理橫切關注點**：401 時統一登出、為每個請求加標頭、記錄失敗；它對**所有**請求生效，所以只放不分畫面的處理，不放畫面專屬的訊息。
- **全域錯誤處理器當最後防線**：沒人處理的錯誤，可以由 Angular 的全域錯誤處理收尾（`provideBrowserGlobalErrorListeners()` 是新專案預設放進 `app.config.ts` 的 provider）。它不是顯示錯誤給使用者的地方。

# 讀寫組合：OrderDesk 訂單頁

真正的訂單頁通常是讀寫分工：列表用 `httpResource` 讀，出貨／備註用 `HttpClient` 寫，成功後讓 resource 重新載入。若要顯示上傳進度，預設的 fetch 後端不會給你進度事件，得改走 XHR。

## 讀取用 httpResource，寫入用 HttpClient

客服要在同一頁看訂單、切換狀態篩選、並取消某張訂單。拆成兩半：「看」是依賴狀態篩選這個 signal 的讀取，用 `httpResource`；「取消」是使用者按一下才做的寫入，用 `HttpClient`，成功後呼叫 `reload()` 讓列表重新載入。

```ts orders/order-page.ts
// orders/order-page.ts —— 讀取用 httpResource，寫入用 HttpClient
import { httpResource } from '@angular/common/http';
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { describeHttpError } from '../http/http-error';
import type { Order, OrderStatus } from '../http/order-model';
import { OrderService } from '../http/order.service';

@Component({
  selector: 'app-order-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label>
      狀態
      <select (change)="status.set($any($event.target).value)">
        @for (s of statuses; track s) {
          <option [value]="s" [selected]="s === status()">{{ s }}</option>
        }
      </select>
    </label>
    <button type="button" (click)="orders.reload()" [disabled]="orders.isLoading()">重新整理</button>
    @if (actionError(); as msg) {
      <p role="alert">{{ msg }}</p>
    }
    @switch (orders.status()) {
      @case ('loading') {
        <p>載入中…</p>
      }
      @case ('error') {
        <p role="alert">載入失敗，請稍後再試。</p>
      }
      @default {
        @if (orders.hasValue()) {
          @for (o of orders.value(); track o.id) {
            <p>
              {{ o.id }}：{{ o.status }}
              <button type="button" (click)="cancel(o)" [disabled]="o.status === 'cancelled' || cancelling() === o.id">
                取消訂單
              </button>
            </p>
          } @empty {
            <p>目前沒有訂單</p>
          }
        }
      }
    }
  `,
})
export class OrderPage {
  private readonly api = inject(OrderService);

  protected readonly statuses: readonly OrderStatus[] = ['draft', 'placed', 'shipped', 'cancelled'];
  protected readonly status = signal<OrderStatus>('placed');
  protected readonly cancelling = signal<string | null>(null);
  protected readonly actionError = signal<string | null>(null);

  // 讀取：status 變就重送
  protected readonly orders = httpResource<Order[]>(() => ({ url: '/api/orders', params: { status: this.status() } }));

  // 寫入：用 HttpClient，成功後叫 resource 重新載入
  protected cancel(order: Order) {
    this.cancelling.set(order.id);
    this.actionError.set(null);
    this.api.cancel(order.id).subscribe({
      next: () => { this.cancelling.set(null); this.orders.reload(); },
      error: (e) => { this.cancelling.set(null); this.actionError.set(describeHttpError(e)); },
    });
  }
}
```

這份與下面 `cancel` 使用的 service 方法，在 `strictTemplates` 開啟時可編譯通過；`OrderService.cancel()` 對 `/orders/{id}/cancel` 送一個內容是空物件的 POST，它送出 `POST /api/orders/ORD-1/cancel`、內容類型 `application/json`、body 長度 2 個位元組（也就是空物件 `{}`）。`httpResource` 的「狀態一變就重送」與 `reload()` 依官方文件。

**逐項解析**

- 模板用 `orders.status()` 的 `@switch`，而不是 `isLoading()` 加 `error()` 兩個旗標。 前面已經說過，`value()` 在錯誤狀態讀取會丟例外；用 `status()` 分三個分支，只有「不是 loading 也不是 error」的分支才會碰 `value()`，`hasValue()` 再多一層型別與執行期的保護。
- **取消按鈕自己有「進行中」狀態。** `cancelling` 記錄正在取消哪一張，那一列的按鈕停用，避免連按兩次送出兩次取消；它與前面的 `submitting` 是同一個想法，只是粒度細到「每一列」。
- **寫入失敗不影響列表。** `actionError` 是獨立的 signal，取消失敗顯示在列表上方，列表資料不動；若把它塞進 `orders` 的錯誤狀態，一次寫入失敗就會讓整份列表消失。
- 寫入成功後呼叫 `reload()`，不是自己手動改陣列。 簡單、對得上伺服器真實狀態；代價是多一次請求與一次「重新載入」的短暫狀態。如果要「樂觀更新」（先改畫面、失敗再還原），資源是可寫的（`set`／`update`），但那要自己處理失敗回滾，屬於進階做法，本篇不展開。
- **下拉選單用原生事件，不用表單。** 這個篩選器只有一個 signal，不需要整套表單；若篩選條件變多（關鍵字、日期區間、狀態），再改成 Signal Forms 管理，見 {% post_link angular-22-forms Angular 22 表單 %}。

## 上傳附件與進度

訂單頁還有一個需求：客服要為訂單上傳附件（出貨單照片），並顯示進度條。這要用 `observe: 'events'` 加 `reportProgress: true` 取得事件流，每種事件用 `HttpEventType` 分辨：

```ts orders/attachment-upload.ts
// orders/attachment-upload.ts —— 上傳附件並顯示進度
import { HttpEventType } from '@angular/common/http';
import { ChangeDetectionStrategy, Component, inject, input, signal } from '@angular/core';
import { describeHttpError } from '../http/http-error';
import { OrderService } from '../http/order.service';

@Component({
  selector: 'app-attachment-upload',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input type="file" (change)="pick($event)" />
    @if (percent() !== null) {
      <progress max="100" [value]="percent()"></progress>
    }
    @if (error(); as msg) {
      <p role="alert">{{ msg }}</p>
    }
  `,
})
export class AttachmentUpload {
  private readonly api = inject(OrderService);
  readonly orderId = input.required<string>();
  protected readonly percent = signal<number | null>(null);
  protected readonly error = signal<string | null>(null);

  protected pick(event: Event) {
    const file = (event.target as HTMLInputElement).files?.[0];
    if (!file) return;
    this.percent.set(0);
    this.error.set(null);
    this.api.uploadAttachment(this.orderId(), file).subscribe({
      next: (e) => {
        if (e.type === HttpEventType.UploadProgress && e.total) this.percent.set(Math.round((100 * e.loaded) / e.total));
        if (e.type === HttpEventType.Response) this.percent.set(null);
      },
      error: (e) => { this.percent.set(null); this.error.set(describeHttpError(e)); },
    });
  }
}
```

```ts http/order.service.ts
// http/order.service.ts —— 在 OrderService 補上：上傳附件
import { HttpEvent } from '@angular/common/http';

// 上傳附件：observe: 'events' 才看得到進度事件
uploadAttachment(id: string, file: File): Observable<HttpEvent<unknown>> {
  const body = new FormData();
  body.append('file', file);
  return this.http.post(`${this.base}/orders/${encodeURIComponent(id)}/attachments`, body, { reportProgress: true, observe: 'events' });
}
```

兩份都用 `ngc` 編譯過。把一個 11 位元組的檔案用 `FormData` 上傳到本機伺服器：

```text
伺服器收到 POST /api/orders/ORD-1/attachments，content-type = multipart/form-data，body 178 位元組
收到的事件類型 Sent → ResponseHeader → DownloadProgress → Response
```

這裡有個要認清的事實：預設的 fetch 後端，事件流裡沒有 `UploadProgress`。上面的事件序列沒有任何上傳進度事件；這與型別宣告對 `withFetch` 的註解（Fetch API 不支援上傳進度）一致。所以上面這個元件在預設設定下，進度條會停在 0%，直到回應回來才消失，使用者看到的是「卡住」而不是進度。真的要有上傳進度，要在 `app.config.ts` 改成 `provideHttpClient(withXhr(), withInterceptors([authInterceptor]))`，且記得前面的警告：XHR 後端不要用在 SSR。這是一個很好的例子，說明「換預設後端」不是免費的：你得先知道哪些功能依賴 XHR，才不會在上線後才發現進度條壞掉。

上傳的另一個細節：用 `FormData` 當 body 時，不要自己設 `Content-Type` 標頭。瀏覽器會自動產生帶有 `boundary` 的 `multipart/form-data`，手動指定會讓 boundary 對不上；伺服器收到的就是正確的 `multipart/form-data`（沒有手動設任何標頭）。

# 攔截器骨架

攔截器夾在 `HttpClient` 與後端之間，適合統一加登入標頭、處理 401。請求物件不可變，改 headers 要 `clone`；比對網址時要小心不要把 token 送到第三方。多支攔截器依登記順序執行；這支骨架刻意不含 refresh token 與重試，那些要另懂 RxJS 流。

## 函式型攔截器的形狀

函式型攔截器是一個普通函式，簽名是 `HttpInterceptorFn`：收到請求 `req` 與下一站 `next`，回傳一個 Observable。呼叫 `next(req)` 才會把請求交給下一支攔截器（最後一支之後才是 `HttpBackend`）；你可以在呼叫前修改請求、在回應流上串運算子處理回應與錯誤。

{% mermaid graph LR %}
A["OrderService<br/>http.get"] --> B["攔截器 A"]
B --> C["攔截器 B"]
C --> D["HttpBackend<br/>FetchBackend"]
D --> E["伺服器"]
E -. "回應或錯誤" .-> D
D -. "回應" .-> C
C -. "回應" .-> B
B -. "回應" .-> A
{% endmermaid %}

請求是 A → B → 後端；回應反方向 B → A。兩支攔截器 `a`、`b` 依序登記為 `withInterceptors([a, b])`，對兩個請求（第二個帶了「略過驗證」的標記）記下它們被呼叫的順序：

```text
請求 1 a-req → b-req auth
請求 2 a-req → b-req skip
```

也就是說，登記順序就是請求通過的順序：`[a, b]` 表示 `a` 先處理、`b` 後處理。攔截器是純函式，沒有建構子可以注入依賴，所以需要依賴時在函式最上層用 `inject()`。第二個請求的 `skip` 來自 `HttpContextToken`，後面會用到。

## 錯誤的第一版：兩個坑

先看新手最常寫的第一版，它同時踩了兩個坑，兩個都會編譯通過：

```ts http/auth.interceptor.wrong.ts
// http/auth.interceptor.wrong.ts —— 兩個錯誤示範
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthSession } from './auth-session';

// 錯 1：HttpRequest 是不可變的，set() 回傳新物件，原本的 req 沒變
export const wrongHeaders: HttpInterceptorFn = (req, next) => {
  req.headers.set('Authorization', `Bearer ${inject(AuthSession).token()}`);
  return next(req);
};

// 錯 2：不分網址一律附上 token
export const wrongEveryUrl: HttpInterceptorFn = (req, next) =>
next(req.clone({ setHeaders: { Authorization: `Bearer ${inject(AuthSession).token()}` } }));
```

兩個坑的結果：

```text
wrongHeaders：伺服器收到的 Authorization = null（根本沒送出去）
wrongEveryUrl：請求第三方網址 /third-party/avatar，第三方伺服器收到的 Authorization = "Bearer SECRET"
```

**坑 1：不可變。** `HttpRequest` 的 `headers` 是 `HttpHeaders`，它的 `set()` 不會改自己，而是回傳新物件（前面 `HttpParams` 同理）。上面第一版呼叫了 `set` 卻沒接回傳值，伺服器根本沒收到標頭，**也沒有任何錯誤**。正確做法是 `req.clone({ setHeaders: { ... } })`，用複製出來的新請求去 `next`。

**坑 2：token 外洩。** 攔截器對**所有**經過 `HttpClient` 的請求生效，包含你載入第三方頭像、呼叫別家 API。第二版把使用者的 token 附到每一個請求，上面的輸出就是第三方伺服器拿到了 `Bearer SECRET`。這是實務上真的會出事的安全問題：攔截器必須先判斷「這個請求是不是發給我自己的 API」，才加標頭。

## 加上 Authorization 標頭

先用一個簡化的 `AuthSession` 當 token 來源（只是為了讓攔截器有東西可以讀；真實登入流程在表單與路由篇）：

```ts http/auth-session.ts
// http/auth-session.ts —— 本篇用的簡化版：只負責 token
import { Injectable, computed, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class AuthSession {
  private readonly _token = signal<string | null>(null);
  readonly token = this._token.asReadonly();
  readonly isSignedIn = computed(() => this._token() !== null);

  signIn(token: string) { this._token.set(token); }
  signOut() { this._token.set(null); }
}
```

再寫攔截器。判斷「是不是自己的 API」有一個陷阱：

```text
'https://desk.example.com/api.evil.example/steal'.startsWith('https://desk.example.com/api') true
'https://desk.example.com.evil.example/api'.startsWith('https://desk.example.com/api') false
```

第一行就是陷阱：`startsWith('…/api')` 對 `…/api.evil.example/steal` 也是 `true`。只比對字串前綴，攻擊者（或一個不小心的設定）只要讓網址以你的 API 根網址開頭，就能把 token 騙出去。正確做法是用 `URL` 物件比對 origin 與路徑段：

```ts http/auth.interceptor.ts
// http/auth.interceptor.ts —— 只對自己的 API 加標頭，401 時統一登出
import { HttpContextToken, HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { DOCUMENT, inject } from '@angular/core';
import { catchError, throwError } from 'rxjs';
import { API_BASE_URL } from './api-base-url';
import { AuthSession } from './auth-session';

// 個別請求的逃生門：登入、取得 token 的請求不需要（也不能）帶 token
export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);

function isApiUrl(url: string, apiBase: string, baseUri: string): boolean {
  const target = new URL(url, baseUri);
  const api = new URL(apiBase, baseUri);
  return target.origin === api.origin && (target.pathname === api.pathname || target.pathname.startsWith(`${api.pathname}/`));
}

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const session = inject(AuthSession);
  const base = inject(API_BASE_URL);
  const baseUri = inject(DOCUMENT).baseURI; // 用注入的 DOCUMENT，不直接讀全域 document

  if (req.context.get(SKIP_AUTH) || !isApiUrl(req.url, base, baseUri)) return next(req);

  const token = session.token();
  const authed = token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req;

  return next(authed).pipe(
  catchError((err: unknown) => {
    if (err instanceof HttpErrorResponse && err.status === 401) session.signOut();
    return throwError(() => err);
  }),
  );
};
```

登記在前面的 `app.config.ts`。同一份邏輯接上 Node 本機伺服器，用兩個不同 origin 對照：

```text
自家 API，已登入 伺服器收到 Authorization = "Bearer T123"
不同 origin 的第三方網址 收到 Authorization = null
自家 API 但帶 SKIP_AUTH 收到 Authorization = null
自家 API 回 401 抓到 HttpErrorResponse（status 401），之後 session.isSignedIn() 從 true 變成 false
isApiUrl 的判斷 '…/api.evil.example/steal' → false；'…/api/orders' → true；'/api/orders'（相對）→ true；'…/apix' → false；'…/api/../admin' → false
```

**逐項解析**

- `isApiUrl` 把相對與絕對網址統一成 `URL`。先用文件的 `baseURI` 當基底解析，所以 `/api/orders` 這種相對網址與完整網址都能比。比對條件是「origin 相同」且「路徑等於 API 路徑，或以 `API 路徑 + /` 開頭」：最後那個 `/` 擋掉了 `/apix`；`URL` 解析也把 `/api/../admin` 正規化成 `/admin`，所以不會誤判。
- **未登入就不加標頭，不是報錯。** `token ? req.clone(...) : req`：登入頁的請求本來就沒有 token；是否擋住未登入的操作，是路由守衛與 API 的責任，不是攔截器的責任。
- **401 的處理刻意很小。** 攔截器只做「讓 session 登出」這一個橫切動作，然後把**同一個錯誤原樣丟回去**（`throwError(() => err)`），讓畫面照常顯示「登入已過期」。登出之後要不要導回登入頁，是路由與 session 的事（路由篇會讓守衛看 `isSignedIn()`）。
- `HttpContextToken` **是請求上的小便條。** 每個請求可以用 `context: new HttpContext().set(SKIP_AUTH, true)` 帶一個值，攔截器用 `req.context.get(SKIP_AUTH)` 讀；比起「在 URL 裡塞特殊字串」或「在標頭塞假欄位」乾淨。上面的 `SKIP_AUTH` 請求，伺服器收到的 `Authorization` 是 `null`。

{% note warning %}
**攔截器裡的 inject() 只能放在函式最上層**
攔截器函式本身是在注入環境裡被呼叫的，所以最上層的 `inject()` 可以用；但**回呼函式裡面**（例如 `catchError` 的回呼，這個回呼是請求失敗之後才執行）已經不在注入環境了。結果是：在 `catchError` 回呼裡呼叫 `inject(DestroyRef)`，丟出的是 `NG0203: The DestroyRef token injection failed. inject() function must be called from an injection context such as a constructor, a factory function, a field initializer, or a function used with runInInjectionContext.`。所以上面的攔截器把 `inject(AuthSession)` 放在最上層，`catchError` 回呼只用已經拿到的 `session` 變數。同樣的規則也適用於 `takeUntilDestroyed()`：在元件之外呼叫它，得到同一個 `NG0203`，所以它只能放在建構子或欄位初始化這類注入環境裡，細節見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。
{% endnote %}

## 第二支攔截器：記錄請求

攔截器的價值之一是「橫切」：想記錄每個請求花了多久、哪些失敗，不需要改任何一個 service。寫第二支攔截器，專門把請求與結果寫進 Console（實務上會換成送往監控系統）：

```ts http/logging.interceptor.ts
// http/logging.interceptor.ts —— 記錄請求結果與耗時
import { HttpErrorResponse, HttpEventType, HttpInterceptorFn } from '@angular/common/http';
import { tap } from 'rxjs';

export const loggingInterceptor: HttpInterceptorFn = (req, next) => {
  const startedAt = performance.now();
  const hasAuth = req.headers.has('Authorization'); // 這一站看到的請求，取決於登記順序
  return next(req).pipe(
  tap({
    next: (event) => {
      if (event.type === HttpEventType.Response) {
        console.info(`[http] ${req.method} ${req.urlWithParams} → ${event.status}（${Math.round(performance.now() - startedAt)} ms，Authorization：${hasAuth}）`);
      }
    },
    error: (err: unknown) => {
      const status = err instanceof HttpErrorResponse ? err.status : '未知';
      console.warn(`[http] ${req.method} ${req.urlWithParams} 失敗：${status}（${Math.round(performance.now() - startedAt)} ms）`);
    },
  }),
  );
};
```

它用 `tap` 只「看」事件、不改任何東西：`next` 只在最終回應（`HttpEventType.Response`）時記錄；`error` 記錄失敗。攔截器的回傳流裡不只有最後的回應，還有 `Sent` 之類的事件（前面的事件序列），所以要用 `event.type` 篩出你要的那一種。

**登記順序會影響這一站看到什麼。** 把它和 `authInterceptor` 以兩種順序登記，各對一張正常訂單與一張回 500 的訂單送請求，用 `hasAuth`（這一站看到的請求有沒有 `Authorization` 標頭）觀察：

```text
withInterceptors([logging, auth]) 成功請求：Authorization：false；失敗請求：500 的失敗記錄
withInterceptors([auth, logging]) 成功請求：Authorization：true；失敗請求：500 的失敗記錄
```

原因就是前面說的：請求依登記順序往後走，`auth` 用 `req.clone` 加上標頭之後，**後面的攔截器才看得到**；`logging` 排在 `auth` 前面時，它看到的還是原始請求。怎麼選要看你想記錄什麼：想記錄「實際送到後端的請求」，記錄放在最後面；想記錄「元件發出的原始請求」，放在最前面。回應反向走，所以排在最前面的攔截器，最後才看到回應與錯誤，量到的耗時也包含後面所有攔截器的時間。

一個安全提醒：上面的記錄只寫了方法、網址、狀態碼與「有沒有」授權標頭，**沒有把標頭的值印出來**。把 `Authorization` 的內容寫進日誌，等於把 token 存進了每一個能讀日誌的地方；寫記錄用的攔截器，第一原則就是不記敏感標頭與請求內容。

## 一起登記

兩支攔截器都寫好之後，登記在 `provideHttpClient(withInterceptors([...]))` 的陣列裡，**陣列順序就是請求經過的順序**：

```ts app.config.ts
// app.config.ts —— 最終版：記錄在最前面，認證在後面
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { authInterceptor } from './http/auth.interceptor';
import { loggingInterceptor } from './http/logging.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    // 順序就是請求經過的順序：記錄在最前面，記下元件發出的原始請求與最終結果
    provideHttpClient(withInterceptors([loggingInterceptor, authInterceptor])),
  ],
};
```

這份用 `ngc` 編譯過。如果之後要加 `withXhr()`（為了上傳進度）或其他功能，都放在同一個 `provideHttpClient(...)` 的參數裡，不要再寫第二個 `provideHttpClient`。

## 登記與 httpResource

攔截器要登記在 `provideHttpClient(withInterceptors([...]))` 才會生效（前面的 `app.config.ts`；沒登記是靜默失效，上一章看過）。`httpResource` 底層同樣走 `HttpClient.request(...)`，所以它的請求也會經過攔截器；讀取走 `httpResource`、寫入走 `HttpClient`，標頭與 401 處理都能共用同一支。

## 骨架之外：刻意不寫的部分

這支攔截器只是「骨架」。真實的登入流程還有幾件事，本篇刻意不寫，因為它們都不是「會 HTTP」就能寫對，而是要先懂流：

- **401 後自動 refresh token 並重送原請求。** 需要 `switchMap` 把「重新取得 token」與「重送請求」串起來；同時有三個請求都 401 時，只能刷新一次，需要共用機制（`shareReplay` 一類），否則會刷三次。
- **重試與退避（retry with backoff）。** 只對冪等請求（GET）重試，POST 重試可能重複下單。
- **請求取消與搜尋即打即查。** 使用者連續輸入，要取消前一個請求，需要 `switchMap`；取消在 `HttpClient` 上等於 `abort()`（上一章看過）。
- **逾時。** `FetchBackend` 的原始碼裡看得到對 `request.timeout` 的處理（時間到會用 `TimeoutError` 中止請求），型別宣告也能在 `httpResource` 的請求物件上看到 `timeout` 欄位；本篇不展開它在 `HttpClient` 的呼叫方式。
- **多個請求的合併。** 同時載入訂單與商品再一起顯示，需要 `forkJoin`、`combineLatest`。

這幾件事會在 RxJS 7.8.2 系列逐一用 OrderDesk 的情境處理，起點是 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}，重試與高階映射分別見 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %} 與 {% post_link rxjs-7-higher-order RxJS 7.8.2 高階映射 %}。攔截器與 `HttpClient` 在元件裡怎麼測（`provideHttpClientTesting` 與 `HttpTestingController`），放到下一篇 {% post_link angular-22-production Angular 22 專業實務 %}。

# 串起來：一次請求的一生

以「載入待處理訂單」為例，從元件建立到畫面更新會經過攔截器、後端與 map。把各站排成時間線，下次出問題時就能判斷該停在哪一站看。

## 成功的那一條路

以 `OrderListState` 為例（`loadState` 版本，兩支攔截器照最終版登記）。客服進入訂單頁：

{% mermaid graph TD %}
A["1. 元件建立<br/>欄位初始化呼叫 loadState"] --> B["2. toSignal 訂閱<br/>startWith 同步發出 loading"]
B --> C["3. 記錄攔截器<br/>記下起始時間與原始請求"]
C --> D["4. 認證攔截器<br/>URL 是自家 API 才 clone 加標頭"]
D --> E["5. FetchBackend<br/>呼叫 fetch 並接上 AbortController"]
E --> F["6. 伺服器回應<br/>HttpClient 依 responseType 解析"]
F --> G["7. 回應往回走<br/>認證 → 記錄"]
G --> H["8. map 包成 ok<br/>signal 更新，畫面重繪"]
classDef ours fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef net fill:#ffe9d6,stroke:#e65100,color:#bf360c
class A,B,C,D,H ours
class E,F,G net
{% endmermaid %}

每一站對應前面過的事：

- **第 1、2 站**：`toSignal` 在注入環境裡被呼叫，立刻訂閱；因為 `startWith`，signal 一開始就有值 `loading`（`requireSync` 的保證）。**請求就是在這一刻被送出的**，不是在模板讀 signal 的時候。這也是為什麼「建立了 Observable 卻沒人訂閱」不會送請求。
- **第 3、4 站**：請求依登記順序通過攔截器；因為記錄在前，它看到的是還沒加標頭的原始請求（`Authorization：false`），認證攔截器接著用 `req.clone` 加上標頭並判斷網址範圍。
- **第 5 站**：預設後端是 `FetchBackend`，用 `fetch` 送出，並把「取消訂閱時中止請求」的清理函式接好。
- **第 6 站**：回應狀態碼是 2xx 才會走成功通道；內容依 `responseType` 解析，解析失敗會變成 `status` 為 200 的 `HttpErrorResponse`。
- **第 7 站**：回應反向通過攔截器：認證攔截器的 `catchError` 在這裡才有機會看到 401，記錄攔截器的 `tap` 在這裡量耗時。
- **第 8 站**：`map` 把陣列包成 `{ kind: 'ok' }`，signal 的新值讓畫面重繪；`OnPush` 元件讀到 signal 變了，就會安排更新。

## 失敗的那幾條路

同一條線上，不同位置的失敗，症狀完全不同。照站別對照：

- **第 2 站之前沒有訂閱**：沒有請求，沒有錯誤（`create()` 沒訂閱的輸出）。
- **第 4 站標頭沒加上**：伺服器看到沒有 `Authorization`，回 401；原因是攔截器沒登記，或 `req.headers.set` 沒有 `clone`。
- **第 5 站之前就失敗**：斷網、DNS 失敗、CORS 被擋，`status` 是 0。
- **第 6 站內容不對**：HTML 當 JSON，`status` 200 的解析錯誤；500 之類是 `status` 500，`error` 裡是伺服器的內容。
- **第 7 站的 401**：被認證攔截器看到、順手讓 `session` 登出，然後原樣丟給畫面。
- **第 8 站畫面讀錯誤**：`catchError` 在 `map` 之後，所以錯誤轉成 `{ kind: 'error' }` 而不是丟出例外；如果沒有這一站，`toSignal` 會在讀值時丟出。
- **元件在第 5 到 6 站之間被銷毀**：`toSignal` 的訂閱被清掉，請求被中止；手動 `subscribe` 沒清理的，請求會跑完。

這張對照的用法是：遇到症狀，先判斷它屬於「哪一站之前」，再去那一站的程式與設定找原因。「沒有請求」與「請求失敗」是兩類完全不同的問題，Network 面板是分辨它們最快的工具。

# 排錯清單：症狀對照

HTTP 出問題時，多半先看症狀：沒請求、請求兩次、全站 401、畫面卡在載入中。下面依症狀列出第一個該查的地方；不開瀏覽器時，也可用 `HttpTestingController` 確認「這段程式到底送了幾個請求」。

## 症狀與第一個要查的地方

- **按了按鈕沒反應，Network 面板沒有請求，也沒有錯誤。** 先查有沒有 `subscribe`（或 `toSignal`、`async` pipe、`firstValueFrom`）。`http.post(...)` 單獨呼叫不會送出請求，伺服器收到的請求數是 0。
- **同一個 URL 在 Network 出現兩次。** 同一個 `xxx$` 被訂閱了兩次，通常是模板裡出現兩個 `| async`，或元件建構子與模板各訂閱一次；改成 `toSignal` 或只訂閱一次。
- **登入了，每個 API 都 401。** 先查 `app.config.ts` 有沒有 `provideHttpClient(withInterceptors([authInterceptor]))`；沒登記時攔截器完全不會執行（標頭是 `null`）。其次查攔截器是不是用了 `req.headers.set(...)` 而沒有 `req.clone(...)`（同樣是 `null`）。
- **第三方服務收到我們的 token。** 攔截器沒有判斷網址範圍；用 `URL` 比對 origin 與路徑段，不要用 `startsWith`。
- **畫面一直停在「載入中…」。** 看請求是否根本沒送出（同第一條）；或請求失敗但程式碼沒有處理錯誤通道（手刻 `fetch` 版的 `loading` 卡住就是這個原因）。
- **畫面顯示「目前沒有訂單」，但資料庫有資料。** 先查是不是 `catchError(() => of([]))` 把失敗吞成了空陣列；然後看 Network 是否真的回 200。
- 畫面整個白掉，Console 出現 `HttpErrorResponse`。 在錯誤狀態讀了 `toSignal` 的值（讀取時才丟出）或 `httpResource` 的 `value()`（型別宣告：錯誤狀態讀值會丟出錯誤）。先把錯誤轉成資料，或在讀值前判斷 `status()`、`hasValue()`。
- 錯誤訊息是 `Http failure during parsing`，狀態碼卻是 200。 伺服器回的內容不是 JSON（常見是登入頁或維護頁 HTML），或 `responseType` 設錯。看 Network 的回應內容。
- `status` 是 0。 沒收到 HTTP 回應：斷網、伺服器沒開、DNS、或 CORS 被擋。先看 Console 有沒有 CORS 的紅字；這不是 Angular 能修的問題，是伺服器的標頭設定。
- **上傳進度條不動。** 預設的 fetch 後端沒有上傳進度（事件序列沒有 `UploadProgress`）。
- `NG0203`。 `inject()` 或 `takeUntilDestroyed()` 在注入環境之外被呼叫，例如在 `catchError` 回呼或 `setTimeout` 裡。

## 用 HttpTestingController 看請求

不開瀏覽器，也能驗證「這段程式送了幾個請求、送了什麼」。`provideHttpClientTesting()` 把真正的後端換成一個攔住所有請求的假後端，`HttpTestingController` 讓你檢查並手動回應它們。用 22.2.7 的這兩個提供者建注入器（與 `TestBed` 同一組 provider），可以看到：

```text
訂閱同一個 Observable 兩次後 expectOne 丟出「Expected one matching request … found 2 requests.」
訂閱後 flush([{ id: 1 }]) 訂閱者同步收到 [{"id":1}]（flush 之後立即收到，不需等待）
ctl.error(new ProgressEvent('error')) 訂閱者收到 HttpErrorResponse：status 0，statusText "Unknown Error"
還有未處理的請求時 ctl.verify() 丟出「Expected no open requests, found 1: GET /api/left」
```

換成測試檔大致會長這樣（示意；上面四個行為可在 Node 用同一組 provider 重現，完整 Vitest 檔見專業實務篇）：

```ts http/order.service.spec.ts
// http/order.service.spec.ts —— 示意：用 HttpTestingController 驗證請求
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { OrderService } from './order.service';

describe('OrderService', () => {
  it('送出 GET 並帶上 status 參數', () => {
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
    const ctl = TestBed.inject(HttpTestingController);
    let result: unknown;

    TestBed.inject(OrderService).list('placed').subscribe((orders) => (result = orders));

    ctl.expectOne((r) => r.url === '/api/orders' && r.params.get('status') === 'placed').flush([{ id: 'ORD-1001', status: 'placed', items: [] }]);
    expect(result).toEqual([{ id: 'ORD-1001', status: 'placed', items: [] }]);
    ctl.verify(); // 沒有遺漏的請求
  });
});
```

這個測試有三個值得學的地方：`provideHttpClient()` 與 `provideHttpClientTesting()` 要一起放，順序是前者在前（官方範例的慣例），測試用的假後端會取代真正的後端；`flush` 之後 `subscribe` 的回呼就同步執行了（所以 `expect` 可以緊接在 `flush` 後面，不需要 `await`）；最後的 `verify()` 抓出測試沒預期的請求，那個訊息「Expected no open requests, found 1: GET /api/left」會直接告訴你多送了哪一個。`TestBed` 的設定、zoneless 下的 `whenStable`、與元件一起測的寫法，全部放在 {% post_link angular-22-production Angular 22 專業實務 %} 的測試章。

# 怎麼選

畫面只顯示跟著 signal 走的 GET，優先 `httpResource`；寫入與精細控制用 `HttpClient`；加標頭、記 log、全域 401 放攔截器。`HttpClient` 不會替你做快取策略、也不會自動把錯誤變成友善文案——那些要你自己決定。

## 決策清單

- 畫面只是**顯示**一份跟著 signal 走的資料（GET）→ `httpResource`；否則用 `HttpClient`。
- **寫入或需要精細控制**（POST／PUT／PATCH／DELETE、讀回應標頭、上傳進度、`observe: 'response'`）→ `HttpClient`。
- **橫切關注點**（加標頭、記錄、全域 401）→ 攔截器；單一畫面專屬的錯誤顯示 → 畫面自己處理。
- **Observable 接畫面** → 預設 `toSignal`（要先把錯誤轉成資料）；簡單模板或只顯示一次 → `async` pipe；兩者都不要手動 `subscribe` 後塞欄位（事件處理函式裡的一次性寫入除外）。
- **需要上傳進度** → `provideHttpClient(withXhr())`，而且不要在 SSR 環境用。
- **回應要驗證** → service 邊界用 schema（或 `httpResource` 的 `parse`），不要只靠泛型。
- **多個訂閱者共用同一次請求、快取、取消、重試、合併** → 不在這一篇解決，留給 RxJS 系列。

## 不要期待什麼

- 不要期待 `HttpClient` 自帶快取、自動重試、或自動驗證回應內容。 這三樣都要你自己加（快取與重試靠 RxJS 或 service 層，驗證靠 schema）。
- **不要期待忘了訂閱會有錯誤訊息。** 沒訂閱就沒有請求，也沒有錯誤；「按了沒反應」先查有沒有 `subscribe`。
- **不要期待泛型是驗證。** `get<Order>()` 只是型別斷言。
- 不要期待 `provideHttpClient()` 沒寫會直接壞掉。 沒寫仍可用，壞的是攔截器與其他配置悄悄沒有生效。
- **不要期待錯誤處理能只靠攔截器。** 攔截器適合統一的動作（登出、記錄），畫面要顯示什麼，只有畫面知道。
- 不要期待 `toSignal` 會替你處理失敗。 錯誤會在讀值時丟出，要在它之前轉成資料。
- **不要期待在 Node 跑過的行為就等於瀏覽器。** CORS、Cookie、瀏覽器快取這類只在瀏覽器出現的問題，要用 Network 面板確認。

# 瀏覽器支援

Angular 22 的 `HttpClient` 預設用 Fetch API 送請求，所以實際的瀏覽器門檻就是 `fetch` 本身；取消請求用的 `AbortController`（`FetchBackend` 原始碼使用）也已被所有現行瀏覽器支援。需要上傳進度才改用 XHR 後端。

{% caniuse fetch %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/API/Fetch_API %}
Fetch API 提供了擷取（fetch）資源的介面，包含跨網路的請求。
{% endblockquote %}

# 專有名詞中英對照

## 為什麼要有 HttpClient

- 擷取 API（Fetch API）
- HTTP 用戶端（HttpClient）
- 錯誤通道（error channel）
- 後端處理器（HttpBackend）
- 取回後端（FetchBackend）

## 設定 provideHttpClient

- 注入權杖（InjectionToken）
- 提供者（provider）
- 功能函式（feature function，如 withInterceptors）
- XHR 後端（XMLHttpRequest backend）
- 上傳進度（upload progress）
- 中止控制器（AbortController）
- 型別斷言（type assertion）
- 執行期驗證（runtime validation）

## GET 與 POST

- 查詢參數（query parameter）
- 不可變（immutable）
- 非同步管道（async pipe）
- 載入狀態（load state）
- 可辨識聯集（discriminated union）
- 資源（resource）
- HTTP 資源（httpResource）

## Cold Observable：訂閱幾次，送幾次

- 冷 Observable（cold Observable）
- 訂閱（subscription）
- 冪等（idempotent）
- 重複請求（duplicate request）

## 錯誤處理

- HTTP 錯誤回應（HttpErrorResponse）
- 狀態碼（status code）
- 解析失敗（parsing failure）
- 吞掉錯誤（swallowing errors）
- 送出中（submitting）

## 攔截器骨架

- 攔截器（interceptor）
- 函式型攔截器（HttpInterceptorFn）
- 請求內容（HttpContext）
- 請求內容權杖（HttpContextToken）
- 注入環境（injection context）
- 權杖外洩（token leakage）
- 重新整理權杖（refresh token）
- 退避重試（retry with backoff）
