---
title: 'Angular 22.2.7 專業實務：測試、SSR、效能 與無障礙'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - TypeScript
date: 2027-02-13 12:00:00
updated: 2027-02-13 12:00:00
---

![](assets/images/banner/angular.png)

Angular 22 系列的專業實務篇：OrderDesk 的功能已經能跑，上線前還差四件事——有人改壞會不會被擋下來（測試）、公開的訂單查詢頁能不能被搜尋與分享預覽讀到（SSR 與 hydration）、頁面載入快不快（效能）、用鍵盤與螢幕閱讀器的人能不能用（無障礙）。閱讀順序：上線前痛點 → TestBed 與 Vitest（zoneless）→ 測 `HttpClient` 與攔截器 → 元件加 HTTP → SSR 與 hydration 陷阱 → `NgOptimizedImage`、`@defer`、budgets → 無障礙 → 取捨 → 版本與名詞。

<!-- more -->

本篇鎖定 Angular 22.2.7，是 {% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 的延續：用到的 `OrderService`、`authInterceptor`、`OrderListState`、`API_BASE_URL`、`AuthSession` 都來自那一篇；表單錯誤的 `aria-*` 寫法與 {% post_link angular-22-forms Angular 22.2.7 表單 %} 互相對照。這篇刻意**不依賴深度的 RxJS**；與 Observable 有關的兩個主題——元件銷毀時怎麼自動取消訂閱（`takeUntilDestroyed`）、Signals 與 RxJS 的邊界（`toSignal`／`toObservable`）——這裡只給最小用法與「為什麼會漏」，完整機制見 {% post_link rxjs-7-angular RxJS 7.8.2 與 Angular 的邊界 %}。系列前篇：{% post_link angular-22-foundations 入門與專案 %}、{% post_link angular-22-components 元件與模板 %}、{% post_link angular-22-signals 響應式狀態 %}、{% post_link angular-22-di 依賴注入 %}、{% post_link angular-22-routing 路由 %}。

{% note warning %}
**版本**
本篇鎖定 Angular 22.2.7。測試、SSR、hydration 的 API 名稱與預設行為，對照 angular.dev 22 版文件與 v22 release notes：Vitest 為 CLI 預設測試框架、zoneless 為新專案與 `TestBed` 預設、`provideClientHydration()` 預設含增量 hydration 與 event replay、`@angular/aria` 轉穩定。標示「觀察點」的地方，請在自己專案的 DevTools、終端機或 Vitest 輸出確認。
{% endnote %}

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名檔，路徑以 `src/app/` 為根。`ng test`／`ng build`／SSR 伺服器請在你自己的 workspace 執行；本篇示範寫法與觀察點，建置與測試輸出以你本機為準。
{% endnote %}

{% note info %}
**OrderDesk 在本篇扮演的角色**
後台（`/orders/**`）要登入、要測 HTTP 與攔截器、要鍵盤可操作；公開查詢頁（`/track/:id`）要 SSR、要分享預覽、要首屏圖與延遲區塊。後面每一章都回到這兩條產品線，不會換一套玩具專案。
{% endnote %}

# 上線前：功能能跑還不夠

OrderDesk 已經有列表、下單、攔截器與表單，但功能能跑仍不夠上線。改壞沒人擋、公開頁搜尋引擎讀不到、首屏圖拖慢 LCP、鍵盤進不去按鈕——這四類事故各自需要測試、SSR、效能與無障礙來擋。

## 一週後的真實事故

假設你把 {% post_link angular-22-http HTTP 篇 %} 的程式直接部署。一週內，客服與工程師會陸續回報這四種事故——每一種都不是「功能寫不出來」，而是「寫得出來、卻沒有機制保證它一直正確」：

- **攔截器被「好心」改壞。** 有人把 `authInterceptor` 的 `startsWith(base)` 拿掉，想讓「所有請求都帶 token」。兩天後，整合天氣 API 的請求把 Bearer token 送到第三方，資安稽核擋下整次發布。沒有測試時，這種改動在 code review 裡看起來像「簡化」。
- **查詢頁分享沒有預覽。** 客服把 `/track/ORD-1001` 貼到通訊軟體，預覽卡是空白或只顯示網站名。原因是 CSR：爬蟲與預覽服務拿到的 HTML 幾乎是空的 `<app-root>`，標題與描述都在 JavaScript 跑完之後才出現。
- **首屏圖把下面內容推開。** 查詢頁主圖沒有寬高，Lighthouse 的 CLS 變紅；行銷說「頁面一直在跳」。
- **鍵盤下單卡死。** 送出按鈕是 `<div class="btn">`，Tab 到不了；螢幕閱讀器使用者下單成功後聽不到「已建立訂單」。

{% mermaid graph TB %}
A["功能能跑<br/>列表／下單／攔截器"] --> B["測試：改壞會被擋"]
A --> C["SSR：公開頁可被讀到"]
A --> D["效能：首屏可量"]
A --> E["無障礙：鍵盤與 SR 可用"]
B --> F["可上線的 OrderDesk"]
C --> F
D --> F
E --> F
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef base fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
class A base
class B,C,D,E,F ok
{% endmermaid %}

## 本篇刻意不講什麼

- **端對端測試框架細節**（Playwright／Cypress 的選型與設定）：只講「E2E 留主流程」的取捨，不展開工具鏈。
- **深度 RxJS**（`switchMap`、重試、競態）：只給 `takeUntilDestroyed` 的最小規則，其餘見 {% post_link rxjs-7-angular RxJS 與 Angular 邊界 %}。
- CDN 圖片 loader 細節、完整 Lighthouse 調參、完整 `@angular/aria` 元件教學：點到機制與何時用，細節留給官方指南。

## 錯／勉強／正確：上線心態

```text production-mindset.wrong.txt
錯：功能演示通過 → 直接上線
勉強：上線前手動點一遍主流程 → 一週後仍有人改壞攔截器
正確：把「曾經會出事」的規則寫成測試；公開頁開 SSR；首屏圖與預算有守門；鍵盤走完下單
```

**解析**

- 「勉強」看起來負責任，但手動點一遍擋不住下一個人的重構。測試的價值不在覆蓋率數字，而在把已知事故變成自動回歸。
- SSR、效能、無障礙各自有「不要期待什麼」——後面各章會寫清楚，避免為了清單打勾而做沒用的工。

# TestBed 與 Vitest：zoneless 下怎麼測

Angular 22 新專案預設用 Vitest；`TestBed` 負責搭注入器與建立元件。zoneless 下不要再依賴 `fakeAsync` 自動推進時間，讀 DOM 前用 `whenStable`。signal `input()` 也不能直接指定，要用 `setInput` 或 Host 元件餵。

## 測什麼、在哪一層測

OrderDesk 的測試分三層，由便宜到貴：

- **純函式與 service。** 不需要畫面，例如 `nextStep(order)` 這種回傳字串的函式，或把錯誤碼轉成中文訊息的 `describeHttpError`，直接 `expect`。
- **service ＋ HTTP。** 用 `HttpTestingController` 攔住請求、自己決定回應，驗證「打對網址、帶對參數、錯誤正確傳遞」。
- **元件。** 用 `TestBed` 建出元件，驗證模板在不同輸入與狀態下顯示什麼；需要時再接上測試用 HTTP 後端。

{% mermaid graph LR %}
A["純函式<br/>最快"] --> B["Service + HTTP<br/>中等"]
B --> C["元件行為<br/>較慢"]
C --> D["E2E 主流程<br/>最貴／最少"]
classDef cheap fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef mid fill:#fff3d6,stroke:#e65100,color:#bf360c
classDef dear fill:#ffcdd2,stroke:#c62828,color:#b71c1c
class A cheap
class B mid
class C,D dear
{% endmermaid %}

不建議一開始就寫端對端測試（開瀏覽器跑整個流程）：它慢、貴、失敗時很難看出是哪一層壞了。先把上面三層寫好，端對端只留幾條最關鍵的主流程（例如「登入 → 建立訂單 → 查詢頁看得到」）。

## Vitest 是預設、TestBed 是舞台

Angular 21 起，新專案的預設測試框架是 Vitest（取代 Karma），22 沿用；CLI 會裝 `vitest` 與 `jsdom`。用 `ng test` 執行（指令僅供參考）。同時新專案預設 zoneless，`TestBed` 也是 zoneless。

觀念上把兩層分開：

- **Vitest**：負責 `describe`／`it`／`expect`、蒐集檔案、在 Node（jsdom）裡跑。
- **TestBed**：負責在測試裡建出 Angular 的注入器與元件外殼（fixture），讓你能 `inject` service、`createComponent`、讀 DOM。

```ts src/app/order-status-label.spec.ts
// order-status-label.spec.ts —— 純函式：不需要 TestBed
import { describe, expect, it } from 'vitest';
import { orderStatusLabel } from './order-status-label';

describe('orderStatusLabel', () => {
  it('shipped → 已出貨', () => {
    expect(orderStatusLabel('shipped')).toBe('已出貨');
  });

  it('未知狀態回傳原文，不丟例外', () => {
    // 防禦：後端若多出新狀態，畫面至少顯示 raw 字串
    expect(orderStatusLabel('refunded' as never)).toBe('refunded');
  });
});
```

```ts src/app/order-status-label.ts
// order-status-label.ts —— 狀態 → 中文標籤（可被元件與測試共用）
import type { OrderStatus } from './order-model';

const LABELS: Record<OrderStatus, string> = {
  draft: '草稿',
  placed: '已下單',
  shipped: '已出貨',
  cancelled: '已取消',
};

export function orderStatusLabel(status: OrderStatus | string): string {
  return (LABELS as Record<string, string>)[status] ?? status;
}
```

**解析**

- 純函式測試零啟動成本，適合放「領域規則」：狀態標籤、金額格式、查詢參數是否合法。
- 一碰到 `inject()`、模板、DI，就要進 `TestBed`；不要為了測一個字串對照去 `createComponent`。

## zoneless 測試：不要依賴 fakeAsync

Zone.js 時代，測試常用 `fakeAsync`／`tick`／`waitForAsync` 假裝時間流逝、等非同步。zoneless 專案**沒有** zone 去追蹤那些非同步任務，這兩個工具在有 zone.js 的舊專案可以再用，但 Angular 22 新專案預設不能靠它們。

取代規則很短：

- 需要等 Angular 把已排程的更新做完 → `await fixture.whenStable()`。
- 需要「立刻同步跑一次檢查」→ `fixture.detectChanges()`（第一次渲染常用）。
- HTTP 測試用 `HttpTestingController.flush` 是同步的，通常不必 `fakeAsync`。

{% note warning %}
**autoDetect 在 zoneless 預設為 true**
官方 utility API：zoneless 下 fixture 的 `autoDetect` 預設 `true`，signal 或模板事件變了會自動排程更新；但排程是非同步的。你在 `click()` 之後立刻讀 DOM，常常還是舊值——一定要 `await fixture.whenStable()` 再 assert。
{% endnote %}

## 觀念：signal input 不能直接指定

元件是訂單狀態徽章，狀態來自 signal input（系列元件篇的寫法）：

```ts src/app/order-badge.ts
// order-badge.ts —— 訂單狀態徽章（signal input）
import { ChangeDetectionStrategy, Component, computed, input } from '@angular/core';
import type { OrderStatus } from './order-model';
import { orderStatusLabel } from './order-status-label';

@Component({
  selector: 'app-order-badge',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <span class="badge" [class.badge-done]="status() === 'shipped'">{{ label() }}</span>
  `,
})
export class OrderBadge {
  readonly status = input.required<OrderStatus>();
  protected readonly label = computed(() => orderStatusLabel(this.status()));
}
```

### 錯：當成一般屬性指定

```ts order-badge.wrong.spec.ts
// order-badge.wrong.spec.ts —— 錯：直接指定 signal input
import { TestBed } from '@angular/core/testing';
import { OrderBadge } from './order-badge';

it('錯示範：不能把 signal input 當一般屬性指定', () => {
  const fixture = TestBed.createComponent(OrderBadge);
  // 下一行在 TypeScript 會報錯：input() 是唯讀的 InputSignal，不能指定
  // fixture.componentInstance.status = 'shipped';
  // 就算強行 (fixture.componentInstance as any).status = 'shipped'，
  // OnPush + zoneless 也不會把它當成「輸入變了」去刷新畫面；
  // 查詢 .badge 仍會是空或初始狀態，測不到「已出貨」
  expect(fixture.nativeElement.querySelector('.badge')?.textContent ?? '').not.toContain('已出貨');
});
```

### 勉強：改內部 signal 或呼叫 detectChanges 卻沒通知

```ts order-badge.half.spec.ts
// order-badge.half.spec.ts —— 勉強：以為 detectChanges 能救任意賦值
it('勉強示範：只有 detectChanges、沒有 setInput', () => {
  const fixture = TestBed.createComponent(OrderBadge);
  // 沒有 setInput：Angular 不知道輸入變了
  fixture.detectChanges(); // zoneless 的 detectChanges 只 tick「已通知」的 view
  // DOM 仍是空或初始狀態；開發模式甚至可能碰到 NG0100
  expect(fixture.nativeElement.querySelector('.badge')?.textContent ?? '').not.toContain('已出貨');
});
```

### 正確：setInput ＋ whenStable

```ts src/app/order-badge.spec.ts
// order-badge.spec.ts —— 對：用 setInput，等 Angular 排好更新
import { TestBed } from '@angular/core/testing';
import { describe, expect, it } from 'vitest';
import { OrderBadge } from './order-badge';

describe('OrderBadge', () => {
  it('shipped 顯示「已出貨」並加上完成樣式', async () => {
    const fixture = TestBed.createComponent(OrderBadge);
    fixture.componentRef.setInput('status', 'shipped');
    await fixture.whenStable(); // zoneless：等 Angular 把排定的更新做完

    const badge: HTMLElement = fixture.nativeElement.querySelector('.badge');
    expect(badge.textContent).toContain('已出貨');
    expect(badge.classList).toContain('badge-done');
  });

  it('draft 沒有完成樣式', async () => {
    const fixture = TestBed.createComponent(OrderBadge);
    fixture.componentRef.setInput('status', 'draft');
    await fixture.whenStable();

    const badge: HTMLElement = fixture.nativeElement.querySelector('.badge');
    expect(badge.textContent).toContain('草稿');
    expect(badge.classList).not.toContain('badge-done');
  });
});
```

**解析**

- `TestBed.createComponent` 建出元件與它的測試外殼（fixture）。
- `setInput` 走跟父模板繫結同一條路：通知 Angular「這個 input 變了」，OnPush 元件才會被標成需要刷新。
- zoneless 沒有 zone.js 自動觸發整棵樹檢查，所以讀 DOM 前用 `await fixture.whenStable()`。你也可以在「要看第一次渲染」時先 `fixture.detectChanges()`；兩種可混用，只要別在讀 DOM 前兩者都忘了。
- Angular 22 預設 OnPush：直接改 `componentInstance` 上的欄位，既不是 input 通知、也不是模板事件、也不是 signal 寫入，畫面不會更新——這不是測試框架的 bug，是變更偵測規則。

## 測 output：訂閱後再觸發

徽章旁邊若有「取消」按鈕用 `output()` 往外丟事件，測試不要去 spy 私有方法，而是訂閱 output：

```ts src/app/order-cancel-chip.ts
// order-cancel-chip.ts —— 點擊後 output 訂單 id
import { ChangeDetectionStrategy, Component, input, output } from '@angular/core';

@Component({
  selector: 'app-order-cancel-chip',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" class="chip" (click)="cancel.emit(orderId())">取消訂單</button>
  `,
})
export class OrderCancelChip {
  readonly orderId = input.required<string>();
  readonly cancel = output<string>();
}
```

```ts src/app/order-cancel-chip.spec.ts
// order-cancel-chip.spec.ts —— 訂閱 output，再 click
import { TestBed } from '@angular/core/testing';
import { describe, expect, it } from 'vitest';
import { OrderCancelChip } from './order-cancel-chip';

describe('OrderCancelChip', () => {
  it('點擊時 emit 訂單 id', async () => {
    const fixture = TestBed.createComponent(OrderCancelChip);
    fixture.componentRef.setInput('orderId', 'ORD-1001');
    await fixture.whenStable();

    const emitted: string[] = [];
    fixture.componentInstance.cancel.subscribe((id) => emitted.push(id));

    const button: HTMLButtonElement = fixture.nativeElement.querySelector('button');
    button.click();
    await fixture.whenStable();

    expect(emitted).toEqual(['ORD-1001']);
  });
});
```

**解析**

- 測的是「使用者點了之後，外面收得到什麼」，不是「某個 private 方法有沒有被呼叫」。
- `click()` 之後同樣要 `whenStable()`，因為 zoneless 下 DOM／後續更新可能是排程的。

## Host 元件：測投影與組合

當元件依賴內容投影（`ng-content`）或必須包在表單／路由出口裡才有意義時，寫一個只存在於 spec 檔的 host：

```ts src/app/order-panel.spec.ts
// order-panel.spec.ts —— host 包住被測元件（節錄）
import { Component } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { OrderBadge } from './order-badge';

@Component({
  imports: [OrderBadge],
  template: `<app-order-badge [status]="status" />`,
})
class Host {
  status: 'draft' | 'placed' | 'shipped' | 'cancelled' = 'placed';
}

describe('OrderBadge via host', () => {
  it('父層改 status 後徽章文字更新', async () => {
    const fixture = TestBed.createComponent(Host);
    await fixture.whenStable();
    expect(fixture.nativeElement.textContent).toContain('已下單');

    fixture.componentInstance.status = 'shipped';
    fixture.detectChanges(); // 父層一般欄位：要通知這次繫結
    await fixture.whenStable();
    expect(fixture.nativeElement.textContent).toContain('已出貨');
  });
});
```

父層若也改成 signal，就對 host 用 `setInput` 或在 host 內 `status.set(...)`，原則不變：讓 Angular 知道資料變了。

## 易混點：detectChanges 與 whenStable

- 第一次把元件掛到測試 DOM、想跑 `ngOnInit` 與初次繫結 → `fixture.detectChanges()`，或 zoneless 下直接 `await fixture.whenStable()`（autoDetect 可能已排程）。
- `setInput`、點擊、寫入 signal 之後要讀 DOM → 優先 `await fixture.whenStable()`。
- HTTP `flush` 之後畫面應更新 → `await fixture.whenStable()`；若仍舊，再補一次 `detectChanges()` 當除錯手段，並回頭檢查元件是否真的用 signal／async pipe 接到資料。
- 不要在 zoneless 專案把整份舊的 `fakeAsync` 測試原封不動搬過來、還預期行為不變。
- `detectChanges` 救不了「沒通知 Angular」的賦值。直接改 `componentInstance` 上的欄位，在 OnPush + zoneless 下常常 Dom 不動；改走 `setInput` 或寫入 signal。

{% note danger %}
**不要測框架本身**
`expect(fixture.componentInstance).toBeTruthy()` 這種「元件建得出來」的測試沒有保護價值，CLI 預設樣板常常有，可以刪。mock 的原則是只換掉邊界（HTTP 後端），不要把 service 與 signal 都換成假的——那樣測的是假的。
{% endnote %}

## 測 @defer 區塊（概念）

後台銷售面板用 `@defer (on viewport)` 包住圖表時，單元測試若直接 `createComponent`，子元件可能還沒載入。Angular 測試工具提供查詢 defer 區塊並手動觸發的 API（文件稱 `DeferBlockBehavior`／`getDeferBlocks` 一類；精確匯入路徑以你安裝的 22.2.7 型別為準）。實務取捨是：

- **單元測試**只測 placeholder 與「觸發後主內容有出現」兩態，不要在這裡重測圖表函式庫本身。
- **圖表的資料契約**（API URL、錯誤字串）仍用 `HttpTestingController` 在 service 層鎖住。
- **真正的「捲動才下載」**留給少量 E2E 或手動 Network 面板觀察；單元測試模擬 viewport 很容易變脆。

```ts defer-panel.spec.ts
// defer-panel.spec.ts —— 概念：先確認 placeholder，再（若 API 可用）觸發 defer
it('一開始顯示骨架，不立刻出現圖表標題', async () => {
  const fixture = TestBed.createComponent(SalesPanel);
  await fixture.whenStable();
  const text = fixture.nativeElement.textContent as string;
  expect(text).toContain('載入'); // 或骨架的可讀文字
  expect(text).not.toContain('本月營收'); // 圖表主標題尚未載入
});
```

若你的版本支援在測試裡把 defer 設成「立刻載入」以方便測主內容，用官方推薦的行為旗標；不要為了測 `@defer` 去改生產程式碼拿掉 defer。

## TestBed 提供者與覆寫

測單一 service 時，常要覆寫依賴。優先順序：

1. 真的 `provideHttpClient` + testing：測 HTTP 行為時最有價值。
2. 用 `providers: [{ provide: X, useValue: fake }]`：邊界在「非 HTTP 的外部系統」（例如解析地理位置的第三方 SDK）。
3. `TestBed.overrideComponent`／`overrideProvider`：舊測試或動態覆寫；新碼盡量在 `configureTestingModule` 一次設好，較好讀。

```ts src/app/order-badge.providers.spec.ts
// order-badge.providers.spec.ts —— 需要時覆寫 token（示意）
TestBed.configureTestingModule({
  providers: [
    { provide: API_BASE_URL, useValue: 'https://api.orderdesk.test' },
    provideHttpClient(),
    provideHttpClientTesting(),
  ],
});
```

**解析**

- 覆寫 `API_BASE_URL` 讓 `expectOne` 的絕對 URL 可預期，比在測試裡 hard-code 正式環境網址安全。
- 不要覆寫 `OrderService` 去回傳 `of([...])` 又同時宣稱「有測到 HTTP」——那只測了訂閱與畫面，網址與方法沒被鎖住。

# 測 HttpClient：HttpTestingController

測 service 時不要打真 API：`provideHttpClientTesting()` 把後端換成測試版，請求停在 `HttpTestingController`。`provideHttpClient` 與 testing 的順序不能反；404、斷線、多餘請求都要寫成會失敗的斷言，才擋得住回歸。

## 觀念：請求停在測試後端

測 service 時不送真的請求。`provideHttpClientTesting()` 會把後端換成測試版，請求停在 `HttpTestingController`，由你決定要不要回、回什麼。

{% mermaid graph LR %}
A["OrderService.list()"] --> B["HttpClient"]
B --> C["攔截器鏈"]
C --> D["HttpTestingController<br/>expectOne / flush"]
D --> E["訂閱者收到資料或錯誤"]
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef mid fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
class A,B,C mid
class D,E ok
{% endmermaid %}

注意順序：`provideHttpClient(...)` 在前、`provideHttpClientTesting()` 在後，攔截器才會照常執行。反過來或漏了 testing provider，請求可能真的打出去，或根本無法 `expectOne`。

## Demo：OrderService 的 HTTP 行為

沿用 HTTP 篇的領域模型與 service 形狀：

```ts src/app/order-model.ts
// order-model.ts —— 與 HTTP 篇一致的最小子集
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
```

```ts src/app/order.service.spec.ts
// order.service.spec.ts —— OrderService 的 HTTP 行為
import { HttpErrorResponse, provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { afterEach, beforeEach, describe, expect, it } from 'vitest';
import type { Order } from './order-model';
import { OrderService } from './order.service';

const ORDER: Order = {
  id: 'ORD-1001',
  status: 'placed',
  items: [{ sku: 'TEA-001', name: '烏龍茶', price: 280, qty: 2 }],
};

describe('OrderService', () => {
  let service: OrderService;
  let http: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting()],
    });
    service = TestBed.inject(OrderService);
    http = TestBed.inject(HttpTestingController);
  });

  afterEach(() => http.verify()); // 還有沒被處理的請求就讓測試失敗

  it('list 會帶上 status 查詢參數', () => {
    let result: Order[] | undefined;
    service.list('placed').subscribe((os) => (result = os));

    const req = http.expectOne((r) => r.url.endsWith('/orders') && r.params.get('status') === 'placed');
    expect(req.request.method).toBe('GET');
    req.flush([ORDER]); // 回 200 與 body

    expect(result).toEqual([ORDER]);
  });

  it('list 未帶 status 時不要多出空的查詢參數', () => {
    service.list().subscribe();
    const req = http.expectOne((r) => r.url.endsWith('/orders'));
    expect(req.request.params.keys().length).toBe(0);
    req.flush([]);
  });

  it('create 以 POST 送出 body', () => {
    const draft = { items: ORDER.items };
    service.create(draft).subscribe();

    const req = http.expectOne((r) => r.url.endsWith('/orders'));
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toEqual(draft);
    req.flush(ORDER);
  });

  it('get 會 encode 路徑參數', () => {
    service.get('ORD 1/2').subscribe();
    const req = http.expectOne((r) => r.url.includes('/orders/ORD%201%2F2'));
    expect(req.request.method).toBe('GET');
    req.flush(ORDER);
  });

  it('404 會變成 HttpErrorResponse，且 status 保留', () => {
    let error: unknown;
    service.get('NOPE').subscribe({ error: (e) => (error = e) });

    http.expectOne((r) => r.url.endsWith('/orders/NOPE'))
      .flush({ message: '找不到' }, { status: 404, statusText: 'Not Found' });

    expect(error).toBeInstanceOf(HttpErrorResponse);
    expect((error as HttpErrorResponse).status).toBe(404);
  });

  it('網路中斷時 status 為 0', () => {
    let error: unknown;
    service.list().subscribe({ error: (e) => (error = e) });

    http.expectOne((r) => r.url.endsWith('/orders')).error(new ProgressEvent('error')); // 模擬斷線

    expect((error as HttpErrorResponse).status).toBe(0);
  });
});
```

## 解析：三個機制

- **請求攔截與回應是同步的。** `expectOne` 加 `flush` 組合下，你呼叫 `flush` 的當下，訂閱者就收到值，所以不必 `await`，也不必 `fakeAsync`。這與元件測試「要等畫面」不同：這裡測的是 Observable 合約，不是 DOM。
- **驗證放在 afterEach。** `http.verify()` 確認「沒有漏掉的請求」；如果 service 多送了一個沒預期的請求，測試會失敗，比起只驗證「有某個請求」更嚴格。
- **404 與斷線是兩種測試。** 分別對應 HTTP 篇的 `status === 404` 與 `status === 0` 分支，`describeHttpError` 就是靠這兩個值分流。只測快樂路徑擋不住錯誤處理被刪掉。

## 錯／勉強／正確：expectOne 的寫法

```ts http-expect.wrong.ts
// http-expect.wrong.ts —— 錯：用完整字串卻忽略 base URL 與參數順序
http.expectOne('/api/orders?status=placed');
// 若 API_BASE_URL 是 https://api.orderdesk.test/v1，這行永遠匹配不到
```

```ts http-expect.half.ts
// http-expect.half.ts —— 勉強：expectOne(url) 但不檢查 method／body
const req = http.expectOne((r) => r.url.endsWith('/orders'));
req.flush([]); // 沒 assert method：哪天 list 被改成 POST 也不會失敗
```

```ts http-expect.ok.ts
// http-expect.ok.ts —— 對：比對穩定條件 + 明確 assert
const req = http.expectOne((r) => r.url.endsWith('/orders') && r.params.get('status') === 'placed');
expect(req.request.method).toBe('GET');
req.flush([ORDER]);
```

**解析**

- 用「結尾路徑 + 參數」比完整絕對 URL 穩，尤其 base URL 在測試與正式環境可能不同。
- `flush` 之前先 assert method／headers／body，失敗訊息才會指向「送錯了什麼」，而不是「後來畫面不對」。

## 多餘請求與 match 多筆

```ts src/app/order.service.extra.spec.ts
// order.service.extra.spec.ts —— verify 抓漏網之魚（概念示範）
it('若 service 誤送兩次，verify 會失敗', () => {
  service.list().subscribe();
  service.list().subscribe(); // 不小心雙重訂閱或雙重呼叫

  http.expectOne((r) => r.url.endsWith('/orders')).flush([]);
  // afterEach 的 http.verify()：還有一筆未處理 → 測試失敗
});
```

若同一支測試裡本來就預期兩筆，用 `http.match` 取出陣列，或連續兩次 `expectOne` 並各自 `flush`。重點是：每一筆離開 `HttpClient` 的請求都要有人收尾，否則 `verify` 會吵。

## 機制：為什麼 flush 當下就有值

`HttpClient` 回傳的是 cold Observable：有人 `subscribe` 才真正把請求推進後端管線。測試後端收到請求後把它排進佇列；`expectOne` 從佇列取出匹配的那一筆，回傳 `TestRequest`；呼叫 `flush`／`error` 時，測試後端同步對那條訂閱呼叫 `next`+`complete` 或 `error`。所以：

- 你在 `flush` 下一行就能讀 `result`，不需要 `await`。
- 若你**忘了 subscribe**，佇列裡不會有請求，`expectOne` 會失敗——這正好對上 HTTP 篇「沒訂閱就不會送出」的機制。
- 若你 subscribe 了兩次，就會有兩筆請求；只 `flush` 一筆會被 `verify` 抓到。

{% note info %}
**跟元件測試的節奏差在哪**
Service 規格：subscribe → expectOne → flush → 立刻 assert 變數。元件規格：detectChanges → expectOne → flush → `await whenStable()` → assert DOM。差在「資料進 signal／模板」還要再走一輪變更偵測排程。
{% endnote %}

## 測 httpResource 時（若你用了）

HTTP 篇提過 `httpResource` 同樣走 `HttpClient`，因此 `provideHttpClientTesting()` 一樣攔得住。測試節奏近似元件加 HTTP：先讓 resource 觸發請求（通常是第一次讀取或綁定），再 `flush`，再 `whenStable()` 讀畫面。不要以為 resource「比較神奇」就改去 mock 別的東西；邊界仍然是 HTTP。

# 測攔截器

攔截器雖然是函式，最有用的測法仍是走完整條 `HttpClient` 鏈，再檢查到達測試後端的 `HttpRequest`。這樣能抓到「沒登記就靜默失效」；token 外洩與 401 清 session 也適合做成回歸測試。

## 觀念：測的是整條鏈，不是函式簽名

攔截器登記在 `provideHttpClient(withInterceptors([authInterceptor]))`。最實用的測法是：真的走 `HttpClient`，讓請求經過攔截器，再看 `HttpTestingController` 收到的 `HttpRequest` 長什麼樣。這樣測到的是「登記順序、修改 headers、錯誤旁路」整條鏈，而不是單獨把攔截器當純函式呼叫（那種測法容易漏掉 provider 沒登記的問題）。

## Demo：authInterceptor

```ts src/app/auth.interceptor.spec.ts
// auth.interceptor.spec.ts —— 攔截器：只對自家 API 加標頭
import { HttpClient, provideHttpClient, withInterceptors } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { afterEach, beforeEach, describe, expect, it } from 'vitest';
import { API_BASE_URL } from './api-base-url';
import { AuthSession } from './auth-session';
import { authInterceptor } from './auth.interceptor';

describe('authInterceptor', () => {
  let client: HttpClient;
  let http: HttpTestingController;
  let base: string;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(withInterceptors([authInterceptor])),
        provideHttpClientTesting(),
      ],
    });
    client = TestBed.inject(HttpClient);
    http = TestBed.inject(HttpTestingController);
    base = TestBed.inject(API_BASE_URL);
  });

  afterEach(() => http.verify());

  it('已登入時，對自家 API 加上 Authorization', () => {
    TestBed.inject(AuthSession).signIn('abc-123');
    client.get(`${base}/orders`).subscribe();

    const req = http.expectOne(`${base}/orders`);
    expect(req.request.headers.get('Authorization')).toBe('Bearer abc-123');
    req.flush([]);
  });

  it('未登入時不加 Authorization', () => {
    client.get(`${base}/orders`).subscribe();
    const req = http.expectOne(`${base}/orders`);
    expect(req.request.headers.has('Authorization')).toBe(false);
    req.flush([]);
  });

  it('對第三方網址不加 Authorization（避免 token 外洩）', () => {
    TestBed.inject(AuthSession).signIn('abc-123');
    client.get('https://weather.example.com/today').subscribe();

    const req = http.expectOne('https://weather.example.com/today');
    expect(req.request.headers.has('Authorization')).toBe(false);
    req.flush({});
  });

  it('401 會清掉登入狀態，且錯誤仍傳給呼叫端', () => {
    const session = TestBed.inject(AuthSession);
    session.signIn('expired');
    let status = -1;
    client.get(`${base}/orders`).subscribe({ error: (e) => (status = e.status) });

    http.expectOne(`${base}/orders`).flush(null, { status: 401, statusText: 'Unauthorized' });

    expect(session.isSignedIn()).toBe(false);
    expect(status).toBe(401);
  });
});
```

## 解析

- **第二個與第三個測試**就是 HTTP 篇「錯誤示範：所有請求都加 token」的回歸：只要有人把 `startsWith(base)` 拿掉，第三方網址測試會失敗。這是寫測試最值得的時刻——把「曾經想過會出事」的事寫成會自動檢查的規則。
- **401 測試**同時守住兩邊：session 被清掉（副作用）、錯誤仍傳到訂閱者（不能在攔截器吞掉又不重拋）。
- `signIn` 若在真實 `AuthSession` 會寫 `localStorage`，單元測試在 jsdom 通常有假的 `localStorage`；若你的實作依賴瀏覽器專用 API，測試裡用可注入的儲存後端，或把還原邏輯留在 `afterNextRender`（SSR 章會再談）。

## 錯／勉強／正確：攔截器測試策略

```ts interceptor-test.wrong.ts
// interceptor-test.wrong.ts —— 錯：只 assert 攔截器函式被 import 到
expect(authInterceptor).toBeTypeOf('function'); // 沒有保護任何行為
```

```ts interceptor-test.half.ts
// interceptor-test.half.ts —— 勉強：mock 掉 HttpHandler，手動呼叫攔截器
// 測得到「函式怎麼改 request」，但測不到「有沒有在 provideHttpClient 登記」
```

```ts interceptor-test.ok.ts
// interceptor-test.ok.ts —— 對：經 HttpClient → 攔截器 → HttpTestingController
// 見上方 auth.interceptor.spec.ts
```

{% note info %}
**與 HTTP 篇的對照**
攔截器不可變請求、只改 clone、錯誤處理位置，機制在 {% post_link angular-22-http HTTP 入門 %}。本篇只補「怎麼鎖住那些規則」。
{% endnote %}

# 測元件與 HTTP

把 `TestBed`、畫面斷言與 `HttpTestingController` 合在同一支測試，守住「載入中／成功／失敗」三種使用者看得到的狀態。斷言綁畫面文字與 DOM，不要綁死內部 signal 名稱。

## 觀念：測可見行為，不測私有欄位

`OrderListState`（HTTP 篇）用 `toSignal` 把列表請求變成 `LoadState`。元件測試的目標是：

- 請求尚未回來 → 使用者看到「載入中」。
- 200 且有資料 → 看到訂單編號。
- 500 → 看到錯誤，**而不是**「目前沒有訂單」。

最後一條是產品規則：失敗不能偽裝成空列表。測試若去讀 `fixture.componentInstance['state']()` 的內部結構，重構 `LoadState` 時測試全碎；改讀文字或 `role`，重構內部仍安全。

## Demo

```ts src/app/order-list-state.spec.ts
// order-list-state.spec.ts —— 載入中、成功、失敗三種畫面
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { afterEach, describe, expect, it } from 'vitest';
import { OrderListState } from './order-list-state';

describe('OrderListState', () => {
  function setup() {
    TestBed.configureTestingModule({
      imports: [OrderListState],
      providers: [provideHttpClient(), provideHttpClientTesting()],
    });
    const fixture = TestBed.createComponent(OrderListState);
    const http = TestBed.inject(HttpTestingController);
    fixture.detectChanges(); // 第一次渲染：此時請求已送出、尚未回應
    return {
      fixture,
      http,
      text: () => (fixture.nativeElement as HTMLElement).textContent ?? '',
    };
  }

  afterEach(() => {
    TestBed.inject(HttpTestingController).verify();
  });

  it('先顯示「載入中」，回應後顯示訂單', async () => {
    const { fixture, http, text } = setup();
    expect(text()).toContain('載入中');

    http.expectOne((r) => r.url.endsWith('/orders')).flush([
      { id: 'ORD-1001', status: 'placed', items: [] },
    ]);
    await fixture.whenStable();

    expect(text()).toContain('ORD-1001');
    expect(text()).not.toContain('載入中');
  });

  it('空陣列顯示「目前沒有訂單」，不是錯誤', async () => {
    const { fixture, http, text } = setup();
    http.expectOne((r) => r.url.endsWith('/orders')).flush([]);
    await fixture.whenStable();

    expect(text()).toContain('目前沒有訂單');
    expect(text()).not.toContain('載入失敗');
  });

  it('伺服器 500 時顯示錯誤，而不是「目前沒有訂單」', async () => {
    const { fixture, http, text } = setup();

    http.expectOne((r) => r.url.endsWith('/orders'))
      .flush('boom', { status: 500, statusText: 'Server Error' });
    await fixture.whenStable();

    expect(text()).toContain('載入失敗');
    expect(text()).not.toContain('目前沒有訂單');
  });
});
```

## 解析

- **時間點。** `detectChanges()` 之後、`flush` 之前：請求已離開 `HttpClient`，畫面應是 loading。`flush` 之後要 `whenStable()`，等 `toSignal`／模板更新。
- **空陣列 ≠ 錯誤。** 兩個測試分開寫，避免有人把 `@if (error)` 與 `@else if (empty)` 寫反。
- **失敗偽裝。** 第三個測試守住 HTTP 篇最重要的取捨；這類測試只依賴可見文字，不依賴內部 signal 名稱。

## 錯／勉強／正確：元件加 HTTP

```ts list-http.wrong.spec.ts
// list-http.wrong.spec.ts —— 錯：mock 整個 OrderService 回假資料
// 測不到「URL、參數、攔截器」是否正確；service 改壞也不會紅
```

```ts list-http.half.spec.ts
// list-http.half.spec.ts —— 勉強：只 flush 成功路徑
// 快樂路徑綠燈；錯誤被刪成空列表時仍綠燈
```

```ts list-http.ok.spec.ts
// list-http.ok.spec.ts —— 對：真 HttpClient + TestingController + 三種可見狀態
// 見 order-list-state.spec.ts
```

## 搭配路由或表單時

- **路由。** 測依賴 `ActivatedRoute` 的查詢頁時，在 `TestBed` providers 放假的 `ActivatedRoute`（`paramMap` 用 `of(convertToParamMap({ id: 'ORD-1001' }))`），不要為了單元測試啟動整個路由器；路由整合留給較少的 E2E。細節與 `withComponentInputBinding` 見 {% post_link angular-22-routing 路由篇 %}。
- **表單。** 測 {% post_link angular-22-forms 表單篇 %} 的送出：填欄位 → click → `expectOne` POST body → 成功後文字或 `role="alert"`。同樣斷言可見結果。

{% note warning %}
**第一次渲染用 detectChanges 還是 whenStable**
取決於你想觀察的時間點。loading 斷言通常要緊接在第一次 `detectChanges()` 之後、`flush` 之前；成功／失敗斷言在 `flush` 之後用 `whenStable()`。若你的專案行為不同，以 `whenStable()` 多等一次為準——以你專案的 Vitest 輸出為準。
{% endnote %}

## 完整小劇本：查詢頁元件加 HTTP

把路由參數、service、畫面三態收成一支可讀的規格，方便之後對照 SSR 章的同一頁：

```ts src/app/track-page.spec.ts
// track-page.spec.ts —— 公開查詢頁的單元測試骨架
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { signal } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { convertToParamMap, ActivatedRoute } from '@angular/router';
import { afterEach, describe, expect, it } from 'vitest';
import { TrackPage } from './track-page';

describe('TrackPage', () => {
  function setup(id = 'ORD-1001') {
    TestBed.configureTestingModule({
      imports: [TrackPage],
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        {
          provide: ActivatedRoute,
          useValue: { paramMap: signal(convertToParamMap({ id })).asReadonly?.() ?? { subscribe: () => {} } },
        },
      ],
    });
    // 若 TrackPage 用 input 綁 id（withComponentInputBinding），改成 setInput('id', id)
    const fixture = TestBed.createComponent(TrackPage);
    const http = TestBed.inject(HttpTestingController);
    fixture.detectChanges();
    return { fixture, http, text: () => (fixture.nativeElement as HTMLElement).textContent ?? '' };
  }

  afterEach(() => TestBed.inject(HttpTestingController).verify());

  it('載入成功顯示訂單狀態徽章文字', async () => {
    const { fixture, http, text } = setup();
    http.expectOne((r) => r.url.includes('/orders/ORD-1001')).flush({
      id: 'ORD-1001',
      status: 'shipped',
      items: [{ sku: 'TEA-001', name: '烏龍茶', price: 280, qty: 1 }],
    });
    await fixture.whenStable();
    expect(text()).toContain('ORD-1001');
    expect(text()).toContain('已出貨');
  });
});
```

上面 `ActivatedRoute` 的假物件要依你實際讀參數的方式調整（Observable `paramMap`、signal input、或 `toSignal`）。重點不是這份假物件的完整度，而是：**單元測試用最小假路由 + 真 HTTP 測試後端**，把「打對哪張訂單、畫面顯示什麼」鎖住；SSR 能不能輸出同一段 HTML，是下一章的事。

# SSR 與 Hydration

公開的訂單查詢頁需要被搜尋與分享預覽讀到，這時 CSR 空殼不夠用，要上 SSR，再在瀏覽器做 hydration。啟用時要改 `angular.json` 與 `app.config`；`localStorage`、不合法 HTML、手動改 DOM 會讓伺服器與客戶端結構對不上，hydration 直接失敗。

## SSR 解決什麼，哪些頁面用

一般 Angular 應用（CSR，客戶端渲染）送出的 HTML 幾乎是空的，瀏覽器要下載、執行 JavaScript 後才長出畫面。SSR 是讓伺服器先把畫面算成 HTML 送出去，瀏覽器收到就能顯示；之後 JavaScript 載入完成，再把這份已經存在的 HTML「接管」成可互動的應用，這個接管過程叫 hydration（水合）。

{% mermaid graph LR %}
A["瀏覽器請求<br/>/track/ORD-1001"] --> B["Node 伺服器<br/>執行 Angular 算出 HTML"]
B --> C["瀏覽器立刻顯示<br/>(尚不能互動)"]
C --> D["JS 載入<br/>hydration 重用現有 DOM"]
D --> E["可互動<br/>並重播先前的點擊"]
classDef fast fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
classDef slow fill:#fff3d6,stroke:#e65100,color:#bf360c
class B,C fast
class D,E slow
{% endmermaid %}

OrderDesk 的取捨很明確：

- **公開訂單查詢頁**（`/track/:id`）→ SSR。客戶用連結查物流，分享到通訊軟體要有預覽（標題、描述），首屏要快，且不需要登入。
- **行銷首頁、說明頁** → 預先渲染（prerender，建置時就產生靜態 HTML）。
- **後台訂單管理**（`/orders/**`）→ 維持 CSR。這些頁面必須登入，搜尋引擎看不到、伺服器也沒有使用者的 token；為它開 SSR 只增加伺服器負擔。

「不是每頁都要 SSR」是實務上最容易做錯的判斷：SSR 讓首屏更快、更好被抓取，但代價是要維護伺服器、要小心瀏覽器 API 與 hydration 一致性。

## 啟用 SSR 與 hydration

用 CLI 加入 SSR（建議指令）：

```bash terminal
ng add @angular/ssr
```

它會加入伺服器入口、`app.config.server.ts`、`app.routes.server.ts`，並在應用設定放上 hydration。你只需要看懂三個檔案各管什麼。

### 應用層：provideClientHydration

```ts src/app/app.config.ts
// app.config.ts（節錄）—— 只列與 SSR 有關的差異
import { ApplicationConfig } from '@angular/core';
import { provideClientHydration } from '@angular/platform-browser';

export const appConfig: ApplicationConfig = {
  providers: [
    // …原本的 provideRouter、provideHttpClient(withInterceptors([...]))…
    provideClientHydration(), // Angular 22：預設就含增量 hydration 與 event replay
  ],
};
```

### 伺服器設定與每條路由的渲染模式

```ts src/app/app.config.server.ts
// app.config.server.ts —— 伺服器專用設定，與 appConfig 合併
import { ApplicationConfig, mergeApplicationConfig } from '@angular/core';
import { provideServerRendering, withRoutes } from '@angular/ssr';
import { appConfig } from './app.config';
import { serverRoutes } from './app.routes.server';

const serverConfig: ApplicationConfig = {
  providers: [provideServerRendering(withRoutes(serverRoutes))],
};

export const config = mergeApplicationConfig(appConfig, serverConfig);
```

```ts src/app/app.routes.server.ts
// app.routes.server.ts —— 每條路由選渲染模式
import { RenderMode, type ServerRoute } from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender }, // 首頁：建置時產生靜態 HTML
  { path: 'track/:id', renderMode: RenderMode.Server }, // 查詢頁：每次請求即時渲染
  { path: '**', renderMode: RenderMode.Client }, // 其餘（含後台）：照舊 CSR
];
```

## 解析：三種模式與預設 hydration

- **Prerender**：建置時產生靜態 HTML，適合很少變的行銷頁。
- **Server**：每次請求在 Node 上渲染，適合 `/track/:id` 這種「每個 id 內容不同」的公開頁。
- **Client**：不 SSR，適合必須登入的後台。
- 路由由上而下比對，最具體的放前面，`**` 放最後。
- Angular 22 的 `provideClientHydration()` 已預設啟用增量 hydration，且包含 event replay（在 JS 載入完成前使用者的點擊會被記下來、hydration 後重播）；只有你用 `withNoIncrementalHydration()` 選擇退出時，才需要自己加 `withEventReplay()`。舊文常見的 `withIncrementalHydration()` 在 22 已標示棄用。

## 瀏覽器 API 在伺服器不存在

SSR 的程式碼在 Node 上執行，沒有 `window`、`document`、`localStorage`。第一個會踩到的是 HTTP 篇的 `AuthSession`：如果你「為了開機就恢復登入」，在建構時直接讀 `localStorage`：

### 錯

```ts auth-session.wrong.ts
// auth-session.wrong.ts —— 錯：欄位初始化就讀 localStorage
import { Injectable, computed, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class AuthSessionWrong {
  // 伺服器渲染到這裡就 ReferenceError: localStorage is not defined → 整頁 500
  private readonly _token = signal<string | null>(localStorage.getItem('orderdesk-token'));
  readonly isSignedIn = computed(() => this._token() !== null);
}
```

### 勉強

```ts auth-session.half.ts
// auth-session.half.ts —— 勉強：用 typeof window 守衛，但仍在建構期分支
private readonly _token = signal<string | null>(
typeof localStorage !== 'undefined' ? localStorage.getItem('orderdesk-token') : null,
);
// 伺服器不會炸，但 SSR HTML 永遠是「未登入」視圖；若模板依登入態大幅分岐，
// 客戶端還原 token 後 DOM 可能與伺服器 HTML 不一致 → hydration 警告
```

### 正確

```ts src/app/auth-session.ts
// auth-session.ts —— 對：瀏覽器專用邏輯放 afterNextRender
import { Injectable, afterNextRender, computed, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class AuthSession {
  private readonly _token = signal<string | null>(null);
  readonly token = this._token.asReadonly();
  readonly isSignedIn = computed(() => this._token() !== null);

  // 欄位初始化屬於注入環境，可呼叫 afterNextRender；伺服器端不會執行這個回呼
  private readonly restore = afterNextRender(() => {
    this._token.set(localStorage.getItem('orderdesk-token'));
  });

  signIn(token: string) {
    this._token.set(token);
    localStorage.setItem('orderdesk-token', token);
  }

  signOut() {
    this._token.set(null);
    localStorage.removeItem('orderdesk-token');
  }
}
```

**解析**

- 伺服器渲染時永遠沒有 token，所以 SSR 頁面**只能呼叫公開 API**；需要登入的內容放在 CSR 路由。這也是把後台設成 `RenderMode.Client` 的原因。
- `signIn`／`signOut` 是使用者互動才會呼叫，只會在瀏覽器執行，所以可以直接用 `localStorage`。
- 「勉強」寫法避免了 500，卻可能造成 hydration 不一致：伺服器 HTML 是訪客版，客戶端還原 token 後立刻變成會員版。公開查詢頁應設計成**不依賴登入態**，後台根本不要 SSR。

## Hydration 失敗：HTML 結構不一致

hydration 的前提是「伺服器產生的 DOM」與「瀏覽器上 Angular 預期的 DOM」結構一致。

### 錯：不合法的 HTML 巢狀

```ts tracking-note.wrong.ts
// tracking-note.wrong.ts —— 錯：<p> 裡面放 <div>
import { Component } from '@angular/core';

@Component({
  selector: 'app-tracking-note-wrong',
  template: `
    <p>
      配送說明：
      <div class="eta">預計明天送達</div>
    </p>
  `,
})
export class TrackingNoteWrong {}
```

瀏覽器解析伺服器送來的 HTML 時，看到 `<p>` 裡面出現 `<div>`，會自動提前關掉 `<p>`，DOM 變成兄弟節點；Angular 在客戶端預期的是巢狀結構，兩者對不上，Console 會出現 hydration 不一致的錯誤（`NG05xx` 系列，例如 `NG0500`），訊息會指出預期與實際的節點。

### 正確

```ts src/app/tracking-note.ts
// tracking-note.ts —— 對：外層用 div，或內層用 span
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-tracking-note',
  template: `
    <div class="note">
      配送說明：
      <span class="eta">{{ eta() }}</span>
    </div>
  `,
})
export class TrackingNote {
  readonly eta = input('預計明天送達');
}
```

### 另一個常見破口：手動改 DOM

```ts tracking-hack.wrong.ts
// tracking-hack.wrong.ts —— 錯：innerHTML 手動改，Angular 不知情
document.querySelector('.eta')!.innerHTML = '改寫過的 ETA';
// hydration 對節點內容／結構時會失敗
```

正確做法是讓 Angular 自己更新 DOM：把 ETA 做成 `input()` 或 signal，模板寫 `{{ eta() }}`（見上一小節的 `TrackingNote`）。無法避免第三方小工具必須自己改節點時，才對該元件加上 `ngSkipHydration` 屬性讓它跳過 hydration，把它當最後手段——跳過的區塊等於放棄 SSR 帶來的那一段互動銜接，也失去增量 hydration 的好處。

## HTTP 傳輸快取

啟用 hydration 後，伺服器渲染時發出的 GET 請求結果會一起塞進 HTML；客戶端 hydration 後同一個請求直接用這份結果，不會再打一次 API。

**觀察點：** 在 Network 面板載入 `/track/ORD-1001`，不該看到頁面一載入就多出一筆重複的 `GET /api/orders/ORD-1001`。

預設帶有 `Authorization` 標頭的請求不會被快取（避免把使用者資料寫進公開 HTML），這與 HTTP 篇「只對自家 API 加標頭」互相呼應：公開查詢頁本來就不該帶使用者 token。

## 增量 hydration 與 @defer

搭配 `@defer` 的 `hydrate` 觸發條件，把不急的區塊留成「已渲染但尚未互動」，到需要時才下載與 hydration。

```html track-page.html
<!-- 查詢頁：主資訊先可用；歷史紀錄等使用者捲到才 hydration -->
<h1>訂單追蹤</h1>
<app-order-badge [status]="order().status" />
@defer (hydrate on viewport) {
  <app-order-timeline [orderId]="id()" />
} @placeholder {
  <p>載入配送紀錄…</p>
}
```

**解析**

- 伺服器端會把 `app-order-timeline` 完整渲染出來（搜尋引擎看得到），但客戶端要等它進入視窗才下載元件程式碼並接管。
- 這與「沒有增量 hydration 時，`@defer` 放首屏會先出 placeholder 再換成真內容、造成 CLS」不同：增量 hydration 讓主模板在 SSR 就出現，客戶端再延後接管。
- 其他觸發條件有 `hydrate on interaction`、`hydrate on idle`，以及永不 hydration 的 `hydrate never`（純展示內容）。
- 可與一般 `@defer (on viewport)` 並存；`hydrate` 觸發專管「何時接管已渲染 DOM」。

{% note warning %}
**不要期待 SSR 讓互動變快**
SSR 改善的是「多快看得到首屏 HTML」與「爬蟲／預覽讀不讀得到」。按鈕能點、表單能送，仍要等 JavaScript 下載、執行、hydration 完成（event replay 只是把等待期間的點擊補上，不是讓 JS 變少）。
{% endnote %}

## 易混點清單

- **SSR ≠ SEO 保證。** 還要有有意義的 `title`、meta、可讀正文；SSR 只是讓這些東西出現在第一份 HTML 裡。
- **Prerender 不適合每筆訂單頁。** `/track/:id` 的 id 是開放集合，用 Server 模式；Prerender 適合路徑固定的頁。
- **後台開 SSR 幾乎總是錯的。** 沒有 token、不能渲染私人資料、還要處理 `localStorage`，成本高、收益低。
- `ngSkipHydration` 是逃生艙，不是預設。先修 HTML 與資料來源，再考慮跳過。

## 除錯 Hydration：Console 與 DOM 對照

當 Console 出現 `NG05xx`（例如 `NG0500`）時，依這個順序查，比直接加 `ngSkipHydration` 快：

1. **看訊息指出的節點標籤。** 官方錯誤通常會說 expected／actual 的 tag 名稱；常見是 `p` 對 `div`、或多了一層文字節點。
2. **用「檢視原始碼」而不是 Elements。** Elements 面板是瀏覽器已經「修過」的 DOM；檢視原始碼才是伺服器送出的字串。兩者不一致時，先修模板的 HTML 合法性。
3. 搜尋模板裡的 `innerHTML`、直接操作 `document`、以及第三方小工具插入的節點。這些都會讓 Angular 的預期樹對不上。
4. **確認同一條路由在伺服器與瀏覽器讀到的資料一樣。** 若伺服器打公開 API 得到 `shipped`、客戶端因為誤帶 token 打到另一個端點得到不同狀態，徽章文字不同也會觸發內容不匹配。
5. **最後才**對單一元件加 `ngSkipHydration`，並在旁邊留註解說明原因與追蹤票號。

```html track-page.skip.html
<!-- 最後手段：第三方地圖元件無法保證 DOM 穩定時才跳過 -->
<app-delivery-map ngSkipHydration [orderId]="id()" />
```

**觀察點：** 開發模式開啟 hydration 相關警告時，第一次載入查詢頁就應在 Console 看到完整堆疊；修完後警告消失，且 Network 仍只有一筆訂單 GET（傳輸快取生效）。

## 錯／勉強／正確：公開頁要不要登入態

```text ssr-auth.wrong.txt
錯：SSR 查詢頁依 AuthSession 顯示「會員專屬備註」
→ 伺服器永遠沒 token，客戶端還原後 DOM 大變，hydration 失敗或閃爍
```

```text ssr-auth.half.txt
勉強：SSR 一律訪客版，客戶端再插入會員區塊
→ 不炸，但會員內容無法被預覽爬蟲讀到；且插入時可能 CLS
```

```text ssr-auth.ok.txt
正確：公開查詢頁只渲染公開欄位；會員專屬放到需登入的 CSR 路由
→ SSR HTML 穩定、可分享；私人資料不進公開 HTML
```

這三條與 HTTP 篇「預設帶 Authorization 的請求不進傳輸快取」是同一條安全界線：寫進第一份 HTML 的東西，就當成全世界都看得到。

# 效能：NgOptimizedImage、@defer、budgets

沒量測的優化是猜測。先看 LCP、CLS、INP，再動划算的內建工具：`NgOptimizedImage` 管首屏圖、`@defer` 延後非首屏區塊、`budgets` 在建置時擋包體膨脹。微優化與過早拆包，通常不是 OrderDesk 這種後台的優先項。

## 先量測：LCP、CLS、INP

沒量測的優化是猜測。上線前先用 Lighthouse（Chrome DevTools 的 Lighthouse 面板）跑一次，看三個指標：

- **LCP（Largest Contentful Paint）：** 最大內容出現的時間，通常是首屏大圖或標題。
- **CLS（Cumulative Layout Shift）：** 版面跳動，圖片沒預留空間就會拉高。
- **INP（Interaction to Next Paint）：** 互動後畫面多快更新。

Angular 22 的新專案預設 zoneless，change detection 由 signal 與事件通知驅動，已經少了一大類「到處觸發檢查」的成本；多數頁面卡的是**圖片**與**一次載入太多程式碼**，不是框架本身。

{% mermaid graph TB %}
A["先 Lighthouse 量測"] --> B["LCP 差？→ 圖片 priority／SSR"]
A --> C["CLS 差？→ 寬高／NgOptimizedImage"]
A --> D["INP 差？→ 減主執行緒／拆 @defer"]
A --> E["bundle 肥？→ 路由懶載／budgets"]
classDef ok fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class A,B,C,D,E ok
{% endmermaid %}

## NgOptimizedImage

OrderDesk 查詢頁有一張商品圖。

### 錯

```html product-image.wrong.html
<!-- 錯：沒有尺寸、沒有優先權 -->
<img src="/images/tea-001.jpg" alt="烏龍茶" />
```

圖片載入前瀏覽器不知道它多大，載入後把下面的內容推開，CLS 變差；若這張圖就是 LCP，瀏覽器也不知道要優先下載。

### 勉強

```html product-image.half.html
<!-- 勉強：手寫 width／height，但忘了 lazy／priority 策略 -->
<img src="/images/tea-001.jpg" alt="烏龍茶" width="800" height="600" />
<!-- 首屏圖可能被瀏覽器低優先下載；非首屏圖又可能 eagerly 搶頻寬 -->
```

### 正確：NgOptimizedImage

```ts src/app/product-image.ts
// product-image.ts —— 用 NgOptimizedImage
import { NgOptimizedImage } from '@angular/common';
import { ChangeDetectionStrategy, Component, input } from '@angular/core';

@Component({
  selector: 'app-product-image',
  imports: [NgOptimizedImage],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <!-- 首屏主圖：priority 提高下載優先權；width／height 是原圖的固有尺寸 -->
    <img
    [ngSrc]="src()"
    [alt]="alt()"
    width="800"
    height="600"
    priority
    sizes="(max-width: 600px) 100vw, 800px"
    />
  `,
})
export class ProductImage {
  readonly src = input.required<string>();
  readonly alt = input.required<string>();
}
```

**解析：directive 做了什麼**

- **用 ngSrc 取代 src。** 這樣才會啟用 directive。
- **必須給寬與高。** `width`／`height` 預留版面，避免 CLS；響應式圖片給「固有尺寸」，並搭配 `sizes`。不知道尺寸時，改用 `fill` 讓圖片填滿父容器（父元素要設定 `position: relative` 等定位）。
- **priority 只給首屏 LCP 圖。** `priority` 會設定 `fetchpriority="high"` 與 `loading="eager"`，SSR 時還會產生 preload 連結；非 `priority` 的圖片預設是 `loading="lazy"`。開發模式下，如果 LCP 元素是圖片卻沒標 `priority`，Angular 會在 Console 警告。
- **不要每張都標 priority。** 全部都優先等於都不優先。

使用 CDN 的圖片 loader 可以進一步自動產生 `srcset`，細節見官方 NgOptimizedImage 指南；這裡不展開。

## @defer 與路由懶載

第二類常見問題是「一進站就載入所有東西」。兩個內建手段分工：

```ts src/app/app.routes.ts
// app.routes.ts（節錄）—— 路由層級懶載：進到該路由才下載
import type { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: 'track/:id',
    title: '訂單查詢 | OrderDesk',
    loadComponent: () => import('./track-page').then((m) => m.TrackPage),
  },
  {
    path: 'orders',
    title: '訂單管理 | OrderDesk',
    loadChildren: () => import('./orders/orders.routes').then((m) => m.ORDER_ROUTES),
  },
];
```

```html sales-panel.html
<!-- 元件層級延遲載入：圖表進入視窗才下載程式碼 -->
@defer (on viewport) {
  <app-sales-chart />
} @placeholder (minimum 200ms) {
  <div class="chart-skeleton" aria-hidden="true"></div>
} @loading (after 100ms; minimum 200ms) {
  <p>載入圖表…</p>
} @error {
  <p role="alert">圖表載入失敗</p>
}
```

**解析**

- `loadComponent`／`loadChildren` 讓每個路由成為獨立的 chunk；進入 `/orders` 才下載後台程式。
- `@defer` 讓畫面中某一塊成為獨立 chunk，觸發時機有 `on viewport`、`on idle`、`on interaction`、`on timer(…)` 等。
- `minimum`／`after` 避免閃爍：資料瞬間回來時 placeholder 至少顯示一段時間，或 loading 延遲出現。
- 判斷標準是「首屏用不用得到」：用不到、又很大（圖表、編輯器、地圖）就延遲。
- 與上一章的 `hydrate on …` 搭配時：SSR 公開頁可以「先畫出來、稍後才下載互動程式碼」。

## 建置預算 budgets

再用建置預算把「變大」變成會失敗的檢查：

```json angular.json
{
  "budgets": [
    { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
    { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
  ]
}
```

這是 CLI 新專案常見的預設值（以你專案實際檔案為準）。`ng build` 時，初始 bundle 超過警告值會警告、超過錯誤值會失敗，CI 就能擋下「不小心把整個圖表函式庫放進首屏」的變更。

**觀察點：** 在 CI 日誌找 `Exceeded maximum budget`；本地請自己跑 `ng build` 看警告。

## 資源清理與 takeUntilDestroyed（極簡）

第三類是記憶體與背景工作：元件銷毀後，還在跑的訂閱仍會持續執行。OrderDesk 後台有個「每 30 秒自動刷新訂單」的需求。

### 錯

```ts order-dashboard.wrong.ts
// order-dashboard.wrong.ts —— 錯：沒有退訂
import { Component, inject, signal } from '@angular/core';
import { interval } from 'rxjs';
import type { Order } from './order-model';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-dashboard-wrong', template: `…` })
export class OrderDashboardWrong {
  private readonly orders = inject(OrderService);
  readonly list = signal<Order[]>([]);

  constructor() {
    interval(30_000).subscribe(() => {
      this.orders.list().subscribe((os) => this.list.set(os));
    });
  }
}
```

離開頁面之後，`interval` 還在跑：Network 面板會看到每 30 秒仍有 `GET /api/orders`，而且在更新一個已經不在畫面上的 signal。

### 勉強

```ts order-dashboard.half.ts
// order-dashboard.half.ts —— 勉強：有 takeUntilDestroyed，但仍巢狀 subscribe
interval(30_000)
  .pipe(takeUntilDestroyed())
  .subscribe(() => this.orders.list().subscribe((os) => this.list.set(os)));
// 外層會停，但內層 list() 若在銷毀當下已送出，仍可能晚到；且無法取消進行中的 HTTP
```

### 正確方向（細節見 RxJS 篇）

```ts src/app/order-dashboard.ts
// order-dashboard.ts（節錄）—— 對：元件銷毀時自動退訂；競態交給 RxJS 篇
import { Component, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { interval } from 'rxjs';
import type { Order } from './order-model';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-dashboard', template: `…` })
export class OrderDashboard {
  private readonly orders = inject(OrderService);
  readonly list = signal<Order[]>([]);

  constructor() {
    interval(30_000)
      .pipe(takeUntilDestroyed())
      .subscribe(() => this.reload());
  }

  private reload() {
    this.orders.list().subscribe((os) => this.list.set(os));
  }
}
```

這個版本還有改善空間——上一次請求還沒回來時，下一次又送出，回應順序可能亂掉——正確解法需要 `switchMap`，這屬於 RxJS 的主題。`takeUntilDestroyed` 的運作機制、必須在注入環境呼叫（或手動傳入 `DestroyRef`）的原因、以及 `toSignal`／`toObservable` 在 Signals 與 RxJS 之間的邊界與取捨，完整說明在 {% post_link rxjs-7-angular RxJS 7.8.2 與 Angular 的邊界 %}。

本篇只要記住規則：

- 能用 `async` pipe 或 `toSignal` 就不要手動訂閱。
- 非手動不可，就加上 `takeUntilDestroyed`。
- 請求取消、競態、重試 → 去 RxJS 篇，不要在這裡硬寫巢狀 `subscribe`。

## 不需要做的優化

Angular 官方預設已經夠好，這幾件事不必預先做：

- **到處加舊式 trackBy 函式。** 新控制流 `@for` 的 `track` 是必填，你本來就會寫；用有領域意義的 `o.id`，不要用 `$index` 除非列表不會重排。見 {% post_link angular-22-components 元件與模板 %}。
- **手動呼叫 detectChanges 當效能手段。** `ChangeDetectorRef.detectChanges()` 在 signal 與 zoneless 下，更新由 signal 變動通知，手動呼叫通常是在掩蓋別處的問題。
- **為了「省 bundle」把小元件都延遲載入。** 每個 `@defer` chunk 都是一次額外請求；太小的區塊延遲載入反而更慢。
- **沒量過就上 CDN 圖片轉換服務。** 先 `NgOptimizedImage` + 寬高 + priority，LCP 仍差再談 loader。

# 無障礙

用鍵盤與螢幕閱讀器操作 OrderDesk 時，最常卡在「用 `div` 當按鈕」、表單沒標籤、動態訊息沒宣告。優先用原生元素與正確的 label／錯誤關聯；Angular 的 `LiveAnnouncer` 與焦點管理可以在不重做樣式的前提下補上。

## 原生元素優先

最常見、成本最低的問題：用 `div` 當按鈕。

### 錯

```html order-actions.wrong.html
<!-- 錯：div 不能 Tab 聚焦、Enter／Space 沒反應、螢幕閱讀器不知道它是按鈕 -->
<div class="btn" (click)="submit()">送出訂單</div>
```

### 勉強

```html order-actions.half.html
<!-- 勉強：div + role + tabindex，但常漏 keydown 或 disabled 語意 -->
<div
 class="btn"
 role="button"
 tabindex="0"
 (click)="submit()"
 (keydown.enter)="submit()"
>送出訂單</div>
<!-- 還缺 Space、disabled 時的 aria-disabled、焦點樣式……漏一項壞一項 -->
```

### 正確

```html order-actions.html
<!-- 對：原生 button 免費得到聚焦、鍵盤啟動、按鈕語意 -->
<button type="button" class="btn" (click)="submit()" [disabled]="submitting()">送出訂單</button>
```

**解析**

- 原生 `button` 做到的事，用 `div` 要自己補 `tabindex="0"`、`role="button"`、`keydown` 處理 Enter 與 Space，漏一項就壞一項。
- 這是「用對元素」的機制問題，而不是樣式問題：連結用 `a`、按鈕用 `button`、標題用 `h1`–`h6`、清單用 `ul`／`ol`。
- `@angular-eslint/template` 提供 accessibility 規則集（例如 `click-events-have-key-events`、`interactive-supports-focus`、`label-has-associated-control`），把它加進 ESLint 設定，會在你寫出上面的錯誤時直接警告。

## 表單標籤與錯誤訊息

表單欄位要有「可讀的名稱」，錯誤要能被輔助科技讀到。與 {% post_link angular-22-forms 表單篇 %} 一致：Signal Forms 不會自動幫你加 `aria-invalid`／`aria-describedby`，要自己綁。

```html order-note-field.html
<label for="note">備註</label>
<textarea
 id="note"
 [value]="note()"
 (input)="note.set($any($event.target).value)"
 [attr.aria-invalid]="noteError() ? 'true' : null"
 [attr.aria-describedby]="noteError() ? 'note-error' : null"
>
</textarea>
@if (noteError(); as msg) {
  <p id="note-error" role="alert">{{ msg }}</p>
}
```

**三個關鍵**

- **標籤與欄位綁定。** `label` 與欄位用 `for`／`id` 對應，螢幕閱讀器聚焦到欄位時才會唸出「備註」；只用 `placeholder` 不算標籤，輸入後就消失。
- **描述指向錯誤訊息。** `aria-describedby` 指向錯誤文字，聚焦欄位時，錯誤文字會被一起唸出。
- **警示角色讓錯誤被主動唸出。** `role="alert"` 讓錯誤出現時立即被唸；下單失敗的提示也是同一個用途。

Angular 官方指南指出，ARIA 屬性可以像一般屬性直接繫結；用 `[attr.aria-…]` 則是最保險、在所有版本都成立的寫法，這裡採用後者。`null` 代表「移除這個屬性」，所以沒有錯誤時不會留下 `aria-invalid="false"`——有些輔助科技會把 `false` 也唸成「無效」。

## 動態內容要宣告：LiveAnnouncer

單頁應用的狀態變化沒有換頁，螢幕閱讀器不會自動知道。下單成功後，除了畫面出現「已建立訂單」，要讓輔助科技聽得到。`@angular/cdk/a11y` 的 `LiveAnnouncer` 就是做這件事（需要先安裝 `@angular/cdk`，建議指令 `ng add @angular/cdk`）：

```ts src/app/order-form.ts
// order-form.ts（節錄）—— 成功時宣告給螢幕閱讀器
import { LiveAnnouncer } from '@angular/cdk/a11y';
import { Component, inject, signal } from '@angular/core';
import { OrderService } from './order.service';

@Component({
  selector: 'app-order-form',
  template: `
    <button type="button" (click)="submit()" [disabled]="submitting()">送出訂單</button>
    @if (createdId(); as id) {
      <p role="status">已建立訂單{{ id }}</p>
    }
  `,
})
export class OrderForm {
  private readonly orders = inject(OrderService);
  private readonly announcer = inject(LiveAnnouncer);
  readonly submitting = signal(false);
  readonly createdId = signal<string | null>(null);

  submit() {
    this.submitting.set(true);
    this.orders.create({ items: [] }).subscribe({
      next: (o) => {
        this.createdId.set(o.id);
        this.submitting.set(false);
        // polite：等螢幕閱讀器唸完目前內容再唸
        void this.announcer.announce(`已建立訂單 ${o.id}`, 'polite');
      },
      error: () => {
        this.submitting.set(false);
        void this.announcer.announce('下單失敗，請稍後再試', 'assertive');
      },
    });
  }
}
```

**解析**

- `'polite'` 會等螢幕閱讀器唸完目前內容再唸；`'assertive'` 會打斷，只留給緊急錯誤。
- 畫面上的 `role="status"`／`role="alert"` 與 `LiveAnnouncer` 可並存：一個給 DOM 語意，一個保證宣告被排進 live region 機制。
- 路由切換也是同樣的問題：在路由設定加上 `title`（見上一章 `app.routes.ts`），讓每頁有獨立的 `document.title`，螢幕閱讀器切頁時會唸出新標題。

## 焦點樣式、對比與自製元件

- **不要整個拿掉焦點框。** `outline: none` 沒有替代方案時，鍵盤使用者就看不到自己在哪。要改樣式用 `:focus-visible`：只在鍵盤操作時顯示。
- **文字與背景對比。** 一般文字至少要 4.5:1（WCAG 2.2 AA）。用 DevTools 的 Elements 面板點色塊，會顯示對比值。
- **自製複雜元件（分頁籤、選單、下拉清單、combobox）。** 自己寫鍵盤與 ARIA 邏輯成本很高，容易漏。Angular 22 的 `@angular/aria` 已轉為穩定，提供 headless（只管行為、不帶樣式）的 directive，涵蓋 accordion、combobox、listbox、menu、tabs、toolbar 等模式，處理鍵盤互動、ARIA 屬性、焦點與螢幕閱讀器支援；你只負責結構與樣式。用法與元件清單見官方 Angular Aria 指南，本篇不逐一示範。

```css order-desk.css
/* 對：用 :focus-visible 提供清楚、只在鍵盤操作時出現的焦點框 */
.btn:focus-visible {
  outline: 3px solid #1a56db;
  outline-offset: 2px;
}

/* 錯：沒有替代就拿掉 outline —— 鍵盤使用者失落焦點 */
.btn-wrong:focus {
  outline: none;
}
```

## 怎麼驗證

自動檢查只能抓到一部分問題（缺 `alt`、對比不足、缺 label），抓不到「順序合不合理」「錯誤訊息有沒有用」。實務上三步一起做：

- **ESLint：** `@angular-eslint/template` 的 accessibility 規則集，寫的時候就擋。
- **Lighthouse 或 axe DevTools：** 跑一次整頁掃描，修掉機器能發現的。
- **手動：** 把滑鼠放一邊，只用 <kbd>Tab</kbd>、<kbd>Shift</kbd>＋<kbd>Tab</kbd>、<kbd>Enter</kbd>、<kbd>Space</kbd> 走完下單流程。焦點順序要合理、焦點框要看得見、錯誤要能找到。

{% note success %}
**最小手動檢查清單（OrderDesk）**
1. 從網址列 Tab 進「送出訂單」，不需滑鼠。
2. 故意留空必填，錯誤出現後，焦點或 `aria-describedby` 能對上訊息。
3. 送出成功後，螢幕閱讀器（或 LiveAnnouncer 的 DOM live region）能聽到訂單編號。
4. 查詢頁圖片有 `alt`，不是空的或檔名。
{% endnote %}

## 錯／勉強／正確：只靠顏色表達狀態

訂單列表若只用紅色／綠色底表示「失敗／成功」，色弱使用者與螢幕閱讀器都可能漏掉訊息。

```html status-color.wrong.html
<!-- 錯：只有背景色，沒有文字或圖示語意 -->
<tr class="row-error">
  <td>ORD-1001</td>
</tr>
```

```html status-color.half.html
<!-- 勉強：加了 title，但鍵盤與 SR 焦點時不一定會唸 title -->
<tr class="row-error" title="載入失敗">
  <td>ORD-1001</td>
</tr>
```

```html status-color.ok.html
<!-- 對：顏色只是加強；可見文字 + 必要時 role/alert -->
<tr>
  <td>ORD-1001</td>
  <td>
    <span class="badge badge-error">載入失敗</span>
  </td>
</tr>
```

**解析**

- WCAG 不禁止用顏色，但禁止「只靠顏色」傳達資訊。徽章上的文字才是主訊號，顏色是加強。
- 這與測試章「斷言可見文字」一致：自動化測試與輔助科技都靠文字，不靠 CSS class 名稱。

# 上線前的取捨

四個主題各自什麼時候該做、什麼時候不要做，讓「專業」變成有條件的決定，而不是一張越長越好的清單。

## 決策清單

- **測試：** 服務與攔截器先寫（便宜、回報高）；元件測試寫「使用者看得到的行為」；端對端只留主流程。**不要**追覆蓋率數字，不要寫「元件建得出來」的測試。
- **SSR：** 公開、需要 SEO 或分享預覽、不需要登入的頁面才用；後台維持 CSR；靜態內容用 prerender。**不要期待** SSR 讓互動變快——它只改善首屏顯示，互動仍要等 JavaScript。
- 效能：先量再改。圖片用 `NgOptimizedImage`、首屏大圖才 `priority`；不急的區塊用 `@defer`；用建置預算守住 bundle 大小。不要預先做沒量過的優化。
- **清理與 RxJS：** 預設 `async` pipe 或 `toSignal`；必須手動訂閱就 `takeUntilDestroyed()`；請求順序、取消、重試這類問題交給 {% post_link rxjs-7-angular RxJS 系列 %}。
- **無障礙：** 先用對元素，再補 label 與 ARIA，最後用鍵盤跑一次。**不要**用 ARIA 修補錯用的元素（`div role="button"` 是下策）。

## 何時可以先不上某項

- 內部 demo、只有工程師用的實驗頁：可暫緩 SSR 與完整 a11y 審計，但攔截器回歸測試仍建議留下（token 外洩不分內外部）。
- 純後台、VPN 內網：SSR 收益低，優先測試與 a11y。
- 公開行銷頁：prerender + 圖片 + 基本 a11y，比上複雜增量 hydration 更先做。

## 與系列其他篇的接線

- HTTP 契約與攔截器行為 → {% post_link angular-22-http HTTP 入門 %} 寫規則，本篇寫測試鎖住規則。
- 表單錯誤的 ARIA → {% post_link angular-22-forms 表單 %} 已示範欄位級寫法，本篇補 LiveAnnouncer 與全域原則。
- 路由 `title`、懶載 → {% post_link angular-22-routing 路由 %}。
- Signals 畫面狀態 → {% post_link angular-22-signals 響應式狀態 %}；本篇元件測試假設你用 signal／`toSignal` 更新畫面。
- DI 與 `InjectionToken`（`API_BASE_URL`）→ {% post_link angular-22-di 依賴注入 %}；測試裡用同一個 token 注入。

# 版本與支援說明

本篇鎖定 **Angular 22.2.7**。測試預設 Vitest + jsdom；變更偵測預設 zoneless；`TestBed` 在 zoneless 下 `autoDetect` 預設為 true，讀 DOM 前用 `whenStable`。SSR 使用 `@angular/ssr`；`provideClientHydration()` 預設含增量 hydration 與 event replay，退出用 `withNoIncrementalHydration()`。TypeScript 版本跟 CLI／框架 peer 依賴（Angular 22 線上文件與入門篇所述為 6.0.x 帶，不是 TypeScript 7），細節見 {% post_link angular-22-foundations 入門與專案 %}。

本篇依賴的瀏覽器能力很基礎：`NgOptimizedImage` 的延遲載入用原生 `loading="lazy"`，焦點樣式用 `:focus-visible`。SSR 與 hydration 發生在伺服器與 Angular 執行環境，不依賴特定瀏覽器 API 才能「啟用」，但使用者的瀏覽器仍要能跑 hydration 後的 JS。

{% caniuse loading-lazy-attr %}

{% caniuse css-focus-visible %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/CSS/:focus-visible %}
`:focus-visible` 偽類別會在元素獲得焦點，且瀏覽器判斷應顯示焦點指示時符合。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/testing %}
Angular CLI 新專案預設以 Vitest 與 jsdom 設定測試；詳見官方 Testing 指南。
{% endblockquote %}

{% blockquote Angular https://angular.dev/guide/incremental-hydration %}
`provideClientHydration()` 預設啟用增量 hydration；可用 `withNoIncrementalHydration()` 退出。
{% endblockquote %}

**自己驗證時請對照**

- API 名稱與測試節奏（`setInput`、`whenStable`、HttpTestingController 順序）、SSR 的 `RenderMode`／hydrate 觸發、`NgOptimizedImage` 的 `ngSrc`／`priority`、以及 LiveAnnouncer 用法，以本篇各章的觀察點與官方文件為準。
- 請在自己的 OrderDesk workspace 實際跑 `ng test`／`ng build`、必要時開 SSR 與螢幕閱讀器，核對文中的 Console、Network 與畫面行為；Lighthouse 分數以你本機量測為準。

# 專有名詞中英對照

## 上線前痛點

- 客戶端渲染（client-side rendering，CSR）
- 伺服器端渲染（server-side rendering，SSR）
- 回歸測試（regression test）

## TestBed 與 Vitest

- 測試台（TestBed）：Angular 建立測試用元件與注入環境的工具。
- 測試外殼（fixture／ComponentFixture）：包住元件實例與其 DOM 的測試物件。
- 無區域變更偵測（zoneless）：不靠 zone.js，改由 signal 與事件通知更新畫面；Angular 22 新專案預設。
- 穩定等待（whenStable）：等到 fixture 沒有未完成的非同步工作再繼續。
- 輸入設定（setInput）：經由 Angular 輸入繫結路徑更新 input，供測試使用。
- 端對端測試（end-to-end test，E2E）：開真實瀏覽器跑完整流程的測試。

## HttpClient 測試與攔截器

- 測試用 HTTP 後端（HttpTestingController）：攔住請求並由測試決定回應的工具。
- 刷新回應（flush）：讓測試後端回傳 body 與狀態碼。
- 攔截器（interceptor）：改寫請求／回應的中介層。
- 傳輸快取（transfer cache）：把伺服器端的 HTTP 結果傳給客戶端重用。

## SSR 與 Hydration

- 預先渲染（prerender）：建置時產生靜態 HTML。
- 水合（hydration）：讓伺服器產生的 HTML 在瀏覽器變成可互動的應用。
- 增量水合（incremental hydration）：搭配 `@defer` 分區塊、按需 hydration。
- 事件重播（event replay）：重播 hydration 完成前使用者觸發的事件。
- 跳過水合（ngSkipHydration）：讓某元件不做 hydration 的逃生手段。
- 渲染後回呼（afterNextRender）：只在瀏覽器、下一次渲染後執行的回呼。

## 效能

- 最大內容繪製（Largest Contentful Paint，LCP）：最大內容出現的時間。
- 累積版面位移（Cumulative Layout Shift，CLS）：版面跳動程度。
- 互動到下次繪製（Interaction to Next Paint，INP）：互動後畫面更新的延遲。
- 最佳化圖片指令（NgOptimizedImage）：強制寬高、priority、lazy 等最佳實務的 directive。
- 延遲載入（lazy loading）：用到時才下載程式碼或資源。
- 可延遲檢視（deferrable view／`@defer`）：Angular 的區塊級延遲載入語法。
- 建置預算（budget）：限制 bundle 大小的建置檢查。
- 自動退訂（`takeUntilDestroyed`）：注入環境銷毀時自動結束訂閱，詳見 RxJS 系列。

## 無障礙

- 無障礙（accessibility，a11y）：讓不同能力的人都能使用。
- 輔助科技（assistive technology）：例如螢幕閱讀器。
- 無障礙屬性（ARIA，Accessible Rich Internet Applications）：補充語意的屬性集。
- 即時宣告（live region／LiveAnnouncer）：主動讓螢幕閱讀器唸出動態變化。
- 無頭元件（headless component）：只提供行為與語意、不帶樣式的元件。
- 網頁內容無障礙指引（Web Content Accessibility Guidelines，WCAG）：無障礙的國際標準。
- 焦點可見（`:focus-visible`）：僅在應顯示焦點指示時套用的偽類別。
