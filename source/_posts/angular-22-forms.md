---
title: 'Angular 22.2.7 表單：Signal Forms、Reactive Forms 與驗證'
categories:
 - 前端
 - Angular
tag:
 - Angular
 - Forms
date: 2027-02-05 12:00:00
updated: 2027-02-05 12:00:00
---

![](assets/images/banner/angular.png)

OrderDesk 後台至少有三張表單：登入、訂單明細裡的客服備註，以及品項數量不固定的手動建單。Angular 22 的 Signal Forms 已經是穩定 API（`@angular/forms/signals`），這篇把它當主線：先看手刻表單會在哪裡壞掉，再拆解 Signal Forms 的模型、欄位狀態、驗證規則與送出流程，接著用它做完三張表單，最後把 Reactive Forms 放到「複雜動態表單與既有程式碼」的位置，講清楚什麼時候選哪一套。閱讀順序：手刻痛點 → 三套表單的位置 → 模型與欄位狀態 → 驗證 → 送出 → 三張實戰表單 → Reactive Forms 與遷移 → 怎麼選 → 名詞。

<!-- more -->

本篇鎖定 Angular 22.2.7。路由與 `redirect` 查詢參數、`canDeactivate` 守衛來自 {% post_link angular-22-routing Angular 22 路由 %}；領域型別與 Forms 的型別觀點見 {% post_link typescript-7-angular-idioms TypeScript 7 Angular 應用 %}；`signal`、`computed`、`linkedSignal` 的基礎見 {% post_link angular-22-signals Angular 22 響應式狀態 %}；表單送出時打的 API 與錯誤分類，接在 {% post_link angular-22-http Angular 22 HTTP 入門 %}。如果你還沒讀過這幾篇，只需要知道：登入成功後要導回 `redirect`、明細頁要在有未存備註時攔住離開、API 失敗會丟 `HttpErrorResponse`。

{% note warning %}
**版本**
本篇鎖定 Angular 22.2.7，TypeScript 取 Angular 22 要求的 6.0.3。欄位狀態、驗證規則與 `submit()` 的輸出，來自 22.2.7 的 `@angular/forms/signals` 在 Node.js 24 直接執行的結果；模板相關錯誤訊息取自 `ngc`（`strictTemplates`）。焦點移動、IME 組字、瀏覽器原生驗證泡泡這類需要真實 DOM 的行為，以你本機瀏覽器為準。
{% endnote %}

{% note info %}
**範例的跑法**
有檔名的區塊可存成同名檔，路徑以 `src/app/` 為根；元件採官方新版風格（類別名稱不加 `Component` 後綴），服務沿用系列的 `OrderService`、`AuthSession`。Signal Forms 從 `@angular/forms/signals` 匯入，Reactive Forms 仍從 `@angular/forms` 匯入，兩個入口各自 import、互不取代。文中模板的雙花括號插值只出現在程式碼圍欄裡，避免 Hexo 的模板引擎在正文把它吃掉。
{% endnote %}

# 為什麼表單需要專門的系統

只用 signal 手刻登入表單，每個欄位都要自己管值、錯誤與顯示時機，補丁一加就膨脹。表單系統接手的是綁定、驗證、狀態、送出與重置這五件事；Angular 22 有三套穩定 API，差別在「資料真正存在哪裡」。

## 手刻登入表單的第一版

沒有用表單 API 時，每個欄位要自己維護值、自己算錯誤、自己決定何時顯示。登入表單只有兩個欄位，已經看得出樣板在膨脹：

```ts login/login.wrong.ts
// login/login.wrong.ts —— 錯：欄位、驗證、顯示時機全部自己維護
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-login-wrong',
  template: `
    <form (submit)="onSubmit($event)">
      <input type="email" [value]="email()" (input)="email.set($any($event.target).value)" (blur)="emailTouched.set(true)" />
      @if (emailTouched() && emailError()) {
        <p>{{ emailError() }}</p>
      }
      <input type="password" [value]="password()" (input)="password.set($any($event.target).value)" (blur)="passwordTouched.set(true)" />
      @if (passwordTouched() && passwordError()) {
        <p>{{ passwordError() }}</p>
      }
      <button type="submit">登入</button>
    </form>
  `,
})
export class LoginWrong {
  readonly email = signal('');
  readonly password = signal('');
  readonly emailTouched = signal(false);
  readonly passwordTouched = signal(false);

  readonly emailError = computed(() => (/^\S+@\S+\.\S+$/.test(this.email()) ? '' : 'Email 格式不正確'));
  readonly passwordError = computed(() => (this.password().length >= 8 ? '' : '密碼至少 8 個字元'));

  onSubmit(event: Event) {
    event.preventDefault();
    if (this.emailError() || this.passwordError()) return; // 沒有任何提示：使用者不知道為什麼沒反應
    // …呼叫登入 API
  }
}
```

**解析**

- 每個欄位固定要寫「值、touched、錯誤」三個 signal，再加 `(input)` 與 `(blur)` 兩個事件。兩個欄位已經是六個 signal 加四個事件；十個欄位的建單表單會是三十個 signal。
- Email 的正規表示式是自己寫的。系統裡另一張表單（客服備註的通知信箱、邀請同事的 Email）也會各寫一份，寫出來的規則一定會漸漸不一致：一張接受 `a@b`，另一張要求 `a@b.co`。
- 使用者什麼都沒填就按「登入」時，欄位從沒被 blur 過，`touched` 全是 `false`，錯誤訊息都不顯示，而 `onSubmit` 又默默 return。按鈕看起來壞掉了，這是手刻版最致命的一個問題，因為它沒有任何錯誤、也沒有任何提示。
- 伺服器回「帳密不正確」時，沒有地方放這個錯誤，只能再加一個 signal；再加上「登入中」的狀態、「按兩次會送兩次」的防護，欄位數沒變，狀態卻又多了好幾個。

## 補丁一路加上去會長成什麼樣子

把上面的問題逐一補上，第二版會是這樣。這份程式碼沒有任何邏輯錯誤，問題在於它的形狀：

```ts login/login.patched.ts
// login/login.patched.ts —— 勉強：把痛點一個個補上，樣板繼續長
import { Component, computed, inject, signal } from '@angular/core';
import { AuthSession } from '../auth/auth-session';

@Component({
  selector: 'app-login-patched',
  template: `…（同第一版，再加 submitting、serverError、submitted 的判斷）…`,
})
export class LoginPatched {
  private readonly auth = inject(AuthSession);

  readonly email = signal('');
  readonly password = signal('');
  readonly emailTouched = signal(false);
  readonly passwordTouched = signal(false);
  readonly submitted = signal(false); // 新增：空表單按送出時要顯示全部錯誤
  readonly submitting = signal(false); // 新增：防止重複送出
  readonly serverError = signal(''); // 新增：伺服器回傳的錯誤

  readonly emailError = computed(() => (/^\S+@\S+\.\S+$/.test(this.email()) ? '' : 'Email 格式不正確'));
  readonly passwordError = computed(() => (this.password().length >= 8 ? '' : '密碼至少 8 個字元'));
  readonly showEmailError = computed(() => (this.emailTouched() || this.submitted()) && !!this.emailError());
  readonly showPasswordError = computed(() => (this.passwordTouched() || this.submitted()) && !!this.passwordError());

  async onSubmit(event: Event) {
    event.preventDefault();
    this.submitted.set(true);
    this.serverError.set(''); // 使用者改了欄位，舊的伺服器錯誤要清掉：但現在是靠這裡手動清
    if (this.emailError() || this.passwordError() || this.submitting()) return;
    this.submitting.set(true);
    try {
      if (!(await this.auth.signIn(this.email(), this.password()))) this.serverError.set('Email 或密碼不正確');
    } finally {
      this.submitting.set(false);
    }
  }
}
```

這一版修好了「空表單沒反應」，代價是：

- 兩個欄位已經有九個 signal 與 computed；欄位狀態「值、touched、錯誤、是否顯示錯誤」每個欄位固定四個，再加上整張表單的三個。
- 「何時顯示錯誤」被寫成每個欄位各自一個 computed，邏輯相同卻複製貼上；改成「只在 blur 後顯示」要改每一個欄位。
- 伺服器錯誤只有一個字串，掛在整張表單；如果伺服器說「這個 Email 已被註冊」，它應該顯示在 Email 欄位旁邊，手刻版沒有這個位置。
- 沒有任何東西知道「這張表單整體有沒有改過」。後面的備註表單要在使用者有未存變更時攔住離開頁面，手刻版得再多寫一組「比對初始值與目前值」的邏輯。

這就是需要表單系統的原因：不是手刻寫不出來，而是每一張表單都在重寫同一套狀態機。本篇後面的「對」就是用 Signal Forms（必要時再用 Reactive Forms）接手這套狀態機——先看它要負責哪五件事，再進基礎章重寫登入表單。

## 表單系統要接手哪五件事

整理上面的兩個版本，一個表單系統要替你負責的是這五件事，缺一件就會在某張表單裡長出補丁：

- **欄位狀態的統一模型**：值、是否碰過（touched）、是否改過（dirty）、是否有效（valid）、是否送出中（submitting）、是否停用或隱藏，都用同一組名稱，不必每張表單自己取名。
- **驗證規則的集中位置**：規則與訊息放在同一處，一眼看完整張表單的限制；規則會隨值自動重算，不需要手動觸發。
- **送出的固定流程**：按下送出時，先把所有欄位標成 touched（讓錯誤浮現）、再檢查、通過才執行動作、動作中禁止重複觸發、動作失敗的錯誤放回對應欄位。
- **伺服器錯誤的落腳處**：伺服器說某個欄位有問題，要能掛在那個欄位上；使用者修改後要能自動清除。
- **型別**：欄位名稱打錯、把數字欄位綁到文字輸入，最好在編譯時就被擋下，而不是上線後才發現。

## 三套表單與資料存放位置

Angular 22 有三套表單。官方比較指南列出的狀態是：Signal Forms 穩定（v22 起）、Reactive Forms 穩定、Template-driven Forms 穩定。22.2.7 的型別宣告裡，`@angular/forms/signals` 匯出的 API 全部標註 `@publicApi 22.0`。三者的差別不是「新舊」，而是**資料真正存在哪裡**：

- **Signal Forms**：資料存在你自己建立的可寫 signal（模型），表單只是它的一層視圖。型別直接由模型推導，欄位狀態每一項都是 signal，可以直接進 `computed` 與模板。
- **Reactive Forms**：資料存在 `FormControl`／`FormGroup` 物件裡，狀態以 Observable（`valueChanges`、`statusChanges`）發出，型別要靠 typed forms 明確標註。
- **Template-driven Forms**：資料存在元件屬性，用 `ngModel` 在模板裡綁定，型別支援最少，適合很簡單的表單。

本篇的立場是：OrderDesk 新寫的表單（登入、訂單備註、手動建單）用 Signal Forms；Reactive Forms 留給既有程式碼、重度依賴 Observable 的欄位聯動，以及以 `FormArray` 為核心的老表單。Template-driven 這篇只在選型章點名，不展開。

Signal Forms 的資料流只有一條線，模型 signal 與畫面欄位雙向同步：

{% mermaid graph LR %}
A["模型 signal<br/>signal of LoginModel"] <-->|"自動雙向同步"| B["form() 建立的 FieldTree<br/>loginForm.email / .password"]
B <-->|"[formField] 綁定"| C["input 元素"]
B --> D["欄位狀態 signals<br/>value / valid / touched / errors"]
B --> E["送出流程<br/>submission.action"]
classDef model fill:#e3f2fd,stroke:#1565c0,color:#000;
classDef state fill:#e8f5e9,stroke:#2e7d32,color:#000;
class A model;
class D,E state;
{% endmermaid %}

「FieldTree」是官方的名詞：`form()` 回傳的物件結構與模型同形，`loginForm.email` 是欄位節點，`loginForm` 本身是根節點；每個節點「當函式呼叫」就取得它的狀態物件（`loginForm.email()`），裡面的 `value()`、`valid()`、`touched()` 都是 signal。這個設計有一個很實際的後果：模板裡的 `loginForm.email().errors()` 讀的是 signal，所以只要欄位值變了、規則重算了，用到它的畫面片段就會自己更新，不需要 `markForCheck`，也不需要訂閱任何東西。

# Signal Forms 基礎

用 Signal Forms 重寫登入表單時，模型 signal 是唯一資料來源，`form()` 在上面長出欄位樹與狀態。`touched`、`dirty`、`invalid` 的定義容易和瀏覽器原生驗證搞混；型別則由模型推導，寫錯欄位名會在編譯期被擋下。

## 模型與 form()：模型是唯一資料來源

最小的 Signal Form 只有三步：建立模型 signal、用 `form()` 包起來、在元件 `imports` 放 `FormField` 並在 input 上寫 `[formField]`。模型的型別先獨立成一個檔案，後面的元件與測試都會用：

```ts login/login-model.ts
// login/login-model.ts —— 登入表單的資料形狀
export interface LoginModel {
  email: string;
  password: string;
}
```

```ts login/login-model-demo.ts
// 片段：模型、FieldTree 與欄位狀態（需在注入環境內呼叫 form()，例如元件的欄位初始化）
import { signal } from '@angular/core';
import { form } from '@angular/forms/signals';
import type { LoginModel } from './login-model';

const model = signal<LoginModel>({ email: '', password: '' });
const loginForm = form(model);

loginForm.email().value(); // 讀值：目前的 Email
loginForm.email().value.set('a@b'); // 寫值：同時更新 FieldTree 與 model
model().email; // 'a@b'：模型 signal 也同步更新了
loginForm().value(); // 整份資料，與 model() 同值
```

**解析**

- `form(model)` 不會複製一份資料：官方型別註解寫得很明白，「`form` uses the given model as the source of truth and does not maintain its own copy」。所以不管是使用者打字還是程式呼叫 `value.set()`，`model()` 永遠是最新的整份資料，送出時直接 `model()` 或 `loginForm().value()` 就拿到可送給 API 的物件，不必再從表單物件拼裝。
- 這與 Reactive Forms 的根本差異在這裡：Reactive 的資料在 `FormGroup` 裡，要取值得 `getRawValue()`，要把後端資料灌進來得 `patchValue()`；Signal Forms 的資料在你的 signal 裡，把資料灌進來就是 `model.set(order)`，表單自動跟上。
- `form()` 必須在注入環境（injection context）裡呼叫，因為它內部要取得 `Injector`，並建立一個把 UI 綁定關係整理起來的 effect。元件的欄位初始化、建構子、`runInInjectionContext` 都可以；放進一般事件處理函式裡會丟 `NG0203`。

同一段邏輯在 Node.js 24 裡直接跑（不需要 DOM，看的是欄位狀態與驗證規則本身，不是畫面）。規則用的是下一章的登入規則，輸出如下：

```text
空表單的 Email 錯誤 [["required","請輸入 Email"]]
根節點 valid/invalid/touched/dirty [false,true,false,false]
改成 a@ 之後的 Email 錯誤 [["email","Email 格式不正確"]]
密碼只有 3 字元的錯誤 [["minLength","密碼至少 8 個字元"]]
model() {"email":"a@b.co","password":"123"}
程式 set 值之後 touched() false
欄位名稱 od.form0.email（根節點是 od.form0）
程式 set 值之後 dirty() [false,false]
呼叫 markAsDirty() 之後 true
```

這份輸出有三個值得停下來看的地方：

- 空表單的 Email 只有一條 `required` 錯誤，沒有 `email` 格式錯誤。內建的格式與長度規則對**空字串視為通過**，「空」這件事只由 `required` 負責。這個設計讓「必填」與「格式」兩件事不會同時對同一個空欄位報錯；下一章會再整理。
- 用程式 `value.set()` 改值之後，`touched()` 與 `dirty()` 都還是 `false`。這兩個狀態描述的是「使用者對這個控制項做了什麼」：touched 由 blur 事件觸發、dirty 由使用者輸入觸發，程式寫值不算。這個行為對後面的「離開前提醒未存變更」很重要：你不會因為程式從 API 載入了資料就被判成「使用者改過」。需要程式主動標記時，用 `markAsDirty()`、`markAsTouched()`。
- 欄位有一個自動產生的名稱（`name` signal），由根表單名稱與路徑組成，前面的 `od.form0` 是 `APP_ID` 加上流水號。你可以在 `form()` 的選項裡用 `name` 指定根表單的名稱，這個名稱會被用來產生 input 的 `name` 屬性。

## 欄位樹與欄位狀態一覽

`form()` 回傳的 FieldTree 與模型同形：模型是陣列，欄位樹就可以用索引存取與迭代；模型是物件，欄位樹就有同名的屬性。每個節點「當函式呼叫」就取得狀態物件，下面是 22.2.7 型別宣告裡 `FieldState` 的成員，按用途分組（對照 `ReadonlyFieldState` 與 `FieldState` 的宣告）：

- **值**：`value`（可寫 signal，更新它就更新模型）、`controlValue`（綁定控制項上目前的值；與 `value` 的差別是它不受 debounce 延遲，下面「debounce」一節會用到）。
- **驗證結果**：`errors`（這個欄位自己的錯誤）、`errorSummary`（這個欄位加上所有子孫的錯誤）、`valid`、`invalid`、`pending`。
- **互動狀態**：`touched`、`dirty`，以及 `markAsTouched()`、`markAsDirty()`、`reset()`。
- **可用性**：`disabled`（加上 `disabledReasons`）、`readonly`、`hidden`。
- **送出**：`submitting`。
- **規格資訊**：`required`、`min`、`max`、`minLength`、`maxLength`、`pattern`，是 `required()`、`min()` 這些規則同時發布的「欄位屬性」，自訂控制項會用到（本篇「自訂控制項」一節）。
- **其他**：`name`、`keyInParent`、`formFieldBindings`、`focusBoundControl()`、`reloadValidation()`、`getError(kind)`、`metadata()`。

這些狀態裡最容易讀錯的是 `valid`、`invalid`、`pending` 三者的關係。官方型別註解特別提醒「`valid()` 不等於 `!invalid()`」：`valid()` 為 `true` 的條件是**沒有錯誤而且沒有進行中的非同步驗證**；`invalid()` 為 `true` 的條件是**有錯誤**，不管有沒有進行中的驗證。所以一個欄位有三條規則、其中兩條通過、一條還在非同步檢查時，`valid()` 與 `invalid()` 會同時是 `false`，`pending()` 是 `true`。

{% mermaid graph TB %}
S["欄位狀態"] --> E{"errors() 有內容？"}
E -->|"有"| I["invalid() = true<br/>valid() = false"]
E -->|"沒有"| P{"有非同步驗證進行中？"}
P -->|"是"| PE["pending() = true<br/>valid() = false<br/>invalid() = false"]
P -->|"否"| V["valid() = true<br/>invalid() = false"]
classDef bad fill:#fdecea,stroke:#c62828,color:#000;
classDef wait fill:#fff8e1,stroke:#f9a825,color:#000;
classDef ok fill:#e8f5e9,stroke:#2e7d32,color:#000;
class I bad;
class PE wait;
class V ok;
{% endmermaid %}

這張圖的實務結論有兩個：

- 判斷「能不能顯示成功勾勾」要用 `valid()`，不能用 `!invalid()`：後者在非同步檢查期間會誤報成功。
- 判斷「要不要顯示錯誤文字」用 `invalid()` 搭配 `touched()`，不要用 `!valid()`：後者在檢查中也會是 `true`，會讓使用者在「檢查中…」的瞬間看到一個空的錯誤區塊。

根節點（`loginForm()`）有同一組 signal，且是整份子欄位的彙總，例如 `loginForm().invalid()` 代表任何一欄無效、`loginForm().touched()` 代表任何一欄被碰過。停用（`disabled`）、隱藏（`hidden`）、唯讀的欄位不貢獻彙總狀態，這一點在「驗證」章會用輸出驗證。

## 用 FormField 綁定原生控制項

模板端只做兩件事：`<form>` 綁 `[formRoot]`（下一章講送出時才需要）、每個控制項綁 `[formField]`。`FormField` 是 directive，要放進元件的 `imports`：

```ts shared/field-kinds.ts
// shared/field-kinds.ts —— 一次看各種原生控制項怎麼對應模型欄位的型別
import { Component, signal } from '@angular/core';
import { form, FormField } from '@angular/forms/signals';

@Component({
  selector: 'app-field-kinds',
  imports: [FormField],
  template: `
    <input type="text" [formField]="f.name" />
    <input type="number" [formField]="f.qty" />
    <input type="checkbox" [formField]="f.notify" />
    <select [formField]="f.status">
      <option value="placed">已下單</option>
      <option value="shipped">已出貨</option>
    </select>
    <textarea [formField]="f.note"></textarea>
    <input type="date" [formField]="f.shipDate" />
  `,
})
export class FieldKinds {
  protected readonly f = form(signal({ name: '', qty: 1, notify: false, status: 'placed', note: '', shipDate: '' }));
}
```

**解析**

- 綁定是雙向的：`FormField` 把欄位的值寫進控制項，再把控制項的輸入事件寫回欄位，同時把 `disabled`、`required`、`min`、`max`、`minLength`、`maxLength` 這些欄位屬性反映到原生元素上，並在 blur 時把欄位標成 touched。這是它「責任清單」的一部分（`FormField` 類別的官方說明列了四件事：雙向綁值、綁定欄位屬性、轉送事件、提供相容的 `NgControl`）。
- **模型欄位的型別要與控制項相容**。上面的範例通過 `ngc` 編譯：文字欄位是 `string`、`type="number"` 是 `number`、checkbox 是 `boolean`、`select` 的選項值是 `string`、`type="date"` 的值是 `string`（`yyyy-MM-dd`）。型別不相容時，編譯器會直接指出，下一節給實際訊息。
- 範例裡的 `<select>` 單選有通過編譯。官方指南目前註明原生的 `<select multiple>` 不支援 `[formField]`；多選要改成多個 checkbox（每個選項一個布林欄位）。以官方指南現況為準。
- 如果漏了 `imports: [FormField]`，Angular 不會把 `[formField]` 當成 directive，而是當成「對 `input` 元素設定名為 formField 的屬性」，編譯器會報錯，輸出如下：

```text
src/missing-import.ts:6:21 - error NG8002: Can't bind to 'formField' since it isn't a known property of 'input'.
```

這個錯誤是 Angular 模板裡最常見的一類（和忘了 import `NgOptimizedImage`、`AsyncPipe` 一樣），看到 `Can't bind to 'xxx' since it isn't a known property` 的第一個反應應該是「我是不是少 import 了一個 directive」，而不是去查 `xxx` 的拼字。

## 型別由模型推導：編譯期擋錯

Signal Forms 的一個賣點是型別從模型一次推導，不需要另外維護控制項的型別。下面三種常見失誤，用 22.2.7 的 `ngc`（`strictTemplates` 開啟）編譯，錯誤訊息如下：

**失誤一：欄位名稱打錯。**

```ts login/login.typo.ts
// 錯：模型只有 email 與 password
@Component({
  selector: 'app-login-typo',
  imports: [FormField],
  template: `<input [formField]="loginForm.username" />`,
})
export class LoginTypo {
  protected readonly loginForm = form(signal({ email: '', password: '' }));
}
```

```text
error TS2339: Property 'username' does not exist on type 'FieldTree<{ email: string; password: string; }, string | number, "writable">'.
```

**失誤二：控制項型別與欄位型別不符。** 數字欄位綁到文字輸入、字串欄位綁到 checkbox：

```text
error TS2322: Type 'WritableSignal<number>' is not assignable to type '{ (): string; set: (v: string) => void; } | { (): number | null; set: (v: number | null) => void; }'.
 Type 'WritableSignal<number>' is not assignable to type '{ (): string; set: (v: string) => void; }'.
 ...
8 <input type="text" [formField]="f.qty" />

error TS2322: Type 'string' is not assignable to type 'boolean'.
9 <input type="checkbox" [formField]="f.name" />
```

第一個訊息很長，但讀法很簡單：`type="text"` 的輸入需要 `string`，你給了 `number`；同一份編譯中，`type="number"` 綁 `number` 的那一行沒有任何錯誤。數字欄位請用 `type="number"`（模型型別 `number`，或允許清空時用 `number | null`），不要想用文字輸入再自己轉型。

**失誤三：規則與欄位型別不符。** `min()`、`max()` 只能用在 `number | null` 欄位，對字串欄位用會編譯失敗：

```text
error TS2345: Argument of type 'SchemaPath<string, 1, Child>' is not assignable to parameter of type 'SchemaPath<number | null, 1, Child>'.
 Type 'string' is not assignable to type 'number'.
```

這三種失誤，在 Reactive Forms 裡的對應狀況是：`this.form.get('usernmae')` 回傳 `AbstractControl | null`，打錯名稱要到執行期才發現；typed forms 之後 `form.controls.username` 會報錯，但那需要你用 `NonNullableFormBuilder` 或明確標註 `FormControl<string>`，否則型別會是 `any` 或 `string | null`。Signal Forms 的做法是讓型別來自模型，省掉這個「型別要標」的步驟。

## 狀態樣式：用欄位狀態，不用 :invalid

Signal Forms 不使用瀏覽器的 constraint validation：規則完全在 Angular 內執行，原因是任何元件都可以當表單控制項，不限於原生 input。因此 CSS 的 `:invalid` 偽類、元素的 `validity`、`validationMessage` 都不是支援的觀察方式，行為會因規則與 input 類型而異。`FormRoot` 會替 `<form>` 加上 `novalidate`，避免瀏覽器自己擋掉送出。

要依狀態改樣式，有兩條路。第一條是自己在模板綁 class：

```html shared/field-class.html
<!-- 自己綁：觸碰過而且無效才顯示錯誤樣式 -->
<input [formField]="f.email" [class.is-invalid]="f.email().touched() && f.email().invalid()" />
```

第二條是在應用層一次設定，讓所有 `[formField]` 自動加上 class。`provideSignalFormsConfig` 的 `classes` 是「class 名稱 → 判斷函式」的對照，判斷函式拿到的是 `FormFieldBinding`，從 `state()` 取欄位狀態：

```ts app.config.ts
// app.config.ts（節錄）—— 全站統一的欄位狀態 class
import { ApplicationConfig } from '@angular/core';
import { provideSignalFormsConfig } from '@angular/forms/signals';

export const appConfig: ApplicationConfig = {
  providers: [
    provideSignalFormsConfig({
      classes: {
        'is-invalid': (field) => field.state().touched() && field.state().invalid(),
        'is-pending': (field) => field.state().pending(),
      },
    }),
  ],
};
```

這份設定通過 `ngc` 編譯（型別正確）。它取代的是 Reactive Forms 時代自動加上的 `ng-invalid`、`ng-touched` 等 class：在 Signal Forms 裡這些 class 不是預設行為，要用 `classes` 自己宣告；好處是 class 名稱與條件完全由你決定，可以直接對應 Bootstrap 的 `is-invalid` 或自家的設計系統。

# 驗證

驗證規則寫在 `form()` 的 schema 函式裡，內建規則涵蓋必填、長度、pattern 等常見情況。同步規則會全部跑完，不會在第一個錯誤就停；條件、跨欄位、非同步與 zod 這類 Standard Schema 則另外接。錯誤物件用 `kind` 做邏輯判斷、用 `message` 給人看。

## schema 函式與內建規則

驗證寫在 `form()` 的第二個參數：一個 schema 函式，拿到「路徑樹」（path tree）後逐欄綁規則。登入表單的規則是：

```ts login/login-rules.ts
// login/login-rules.ts —— 所有規則集中在一處
import { email, form, minLength, required } from '@angular/forms/signals';

const loginForm = form(model, (path) => {
  required(path.email, { message: '請輸入 Email' });
  email(path.email, { message: 'Email 格式不正確' });

  required(path.password, { message: '請輸入密碼' });
  minLength(path.password, 8, { message: '密碼至少 8 個字元' });
});
```

跟手刻版比：Email 規則不再自己寫正規表示式，錯誤訊息和規則放在同一行，一眼看完整張表單的限制。schema 函式只在建立表單時執行一次，規則之後隨欄位值自動重跑；它的參數 `path` 不是值，而是「路徑」，所以你不能在裡面寫 `if (model().x)` 這類讀值的判斷（那是在建立當下讀一次，之後不會更新），要依值變化請用規則自己的 `when` 選項或 `applyWhen`，本章後面會示範。

內建規則共九個，每個都有固定的 `kind` 字串（對照 22.2.7 原始碼）：

- `required`：必填。`kind` 是 `required`。
- `email`：Email 格式。`kind` 是 `email`。
- `min`／`max`：數字上下限。`kind` 是 `min`／`max`，錯誤物件上多一個同名屬性放界線值。
- `minLength`／`maxLength`：字串或陣列長度。`kind` 是 `minLength`／`maxLength`。
- `pattern`：符合正規表示式。`kind` 是 `pattern`，錯誤物件有 `pattern` 屬性。
- `minDate`／`maxDate`：日期上下限（欄位型別是 `Date | null`）。`kind` 是 `minDate`／`maxDate`。

全部都接受 `message` 選項（字串，或拿到欄位內容後回傳字串的函式）；也可以改用 `error` 選項回傳自訂的錯誤物件，取代預設錯誤。`message` 與 `error` 同一條規則只能擇一，型別上互斥（宣告裡 `error` 那一支的 `message` 是 `never`）。

`kind` 是你在程式裡判斷「哪一種錯」的穩定依據：需要 i18n、需要依錯誤類型換圖示、需要在 `getError('required')` 取特定錯誤，都靠它。`message` 則是給人看的文字，可以改版、可以多語，不要拿來做邏輯判斷。

## 規則怎麼執行

三個常被問的行為，用 22.2.7 在 Node.js 直接執行的輸出對照如下。

行為一：所有同步規則都會跑，不會在第一個錯誤就停；但空字串只有 `required` 會報錯。密碼欄位掛了 `required`、`minLength(8)`、`pattern(/\d/)` 三條規則：

```text
空字串 ["required"]
輸入 abc ["minLength","pattern"]
```

空字串時只有 `required`，因為 `minLength` 與 `pattern` 對空值視為通過；輸入 `abc` 時，長度與格式兩條同時失敗，所以 `errors()` 有兩筆。模板要決定顯示全部還是只顯示第一個：顯示全部能一次告訴使用者所有問題，顯示第一個畫面比較乾淨，兩者都可以，但要有意識地選。

**行為二：非同步規則只在同步規則全部通過後才執行。** 這是官方行為（`validateAsync` 的宣告註解：「Async validation for a field only runs once all synchronous validation is passing」），用意是避免在使用者還打著「a@」的時候就送請求問伺服器這個 Email 有沒有被用過。非同步規則需要 `resource` 與 `HttpClient` 的完整環境；行為以型別宣告為準。

**行為三：隱藏與停用的欄位不貢獻驗證結果。** 配送方式選「自取」時，地址欄位被隱藏，即使它掛了 `required` 也不該擋住送出：

```ts orders/delivery-rules.ts
// orders/delivery-rules.ts —— 條件欄位：自取時地址不需要
import { disabled, form, hidden, required } from '@angular/forms/signals';

const deliveryForm = form(model, (path) => {
  required(path.address, { message: '請輸入地址' });
  hidden(path.address, ({ valueOf }) => valueOf(path.delivery) === 'pickup');

  // 已出貨的訂單不能再改備註；字串會成為「停用原因」
  disabled(path.note, { when: ({ valueOf }) => (valueOf(path.status) === 'shipped' ? '已出貨不可改備註' : false) });
});
```

輸出：

```text
配送 home、地址空白 address.hidden=false，整張表單 valid=false
改成 pickup 之後 address.hidden=true，整張表單 valid=true，address 的 errors 數量 0
訂單已出貨 note.disabled=true，disabledReasons=["已出貨不可改備註"]，整張表單 valid=true
```

這三行說明：隱藏之後規則還在，但錯誤不再計入（`errors` 長度為 0、整張表單 `valid`）；停用也一樣，而且停用規則可以回傳字串作為原因，`disabledReasons()` 可以拿來顯示「為什麼不能改」。**重要的一個提醒**：`hidden` 只是狀態，不會替你移除 DOM。官方型別註解直接寫了「This doesn't hide the field in the template, that must be done manually」，模板要自己配合 `@if (!deliveryForm.address().hidden())`：

```html orders/delivery-form.html
<select [formField]="deliveryForm.delivery">
  <option value="home">宅配</option>
  <option value="pickup">自取</option>
</select>
@if (!deliveryForm.address().hidden()) {
  <label>
    地址
    <input [formField]="deliveryForm.address" />
  </label>
}
<label>
  備註
  <textarea [formField]="deliveryForm.note"></textarea>
</label>
@for (reason of deliveryForm.note().disabledReasons(); track $index) {
  <p>{{ reason.message }}</p>
}
```

另外，停用欄位的**值仍然在模型裡**（結果是：`value()` 仍是 `{"a":"","b":"k"}`，停用的 `a` 沒有被移除）。這和某些表單函式庫「停用欄位不送出」的行為不同；如果 API 不該收到被隱藏欄位的值，要在送出的 action 裡自己整理。

## 錯誤物件的形狀與顯示策略

每筆錯誤是一個物件，至少有 `kind`、`fieldTree`（這筆錯誤屬於哪個欄位）與可選的 `message`；內建規則會再多帶規則參數。幾種錯誤的屬性名稱如下：

```text
required 錯誤的屬性 kind、fieldTree、message
pattern 錯誤的屬性 kind、fieldTree、message、pattern
min 錯誤 kind="min"，min=1（界線值）
max 錯誤 kind="max"，max=99
標準 schema 錯誤 kind="standardSchema"，多一個 issue 屬性（本章最後一節）
```

顯示錯誤的慣例是 `touched() && invalid()`：使用者碰過欄位、而且有錯，才顯示。用 `@let` 把欄位狀態取成區域變數，可以避免每行都重複 `loginForm.email()`。下面是一個完整的欄位區塊，包含 `aria` 屬性：

```html shared/field-block.html
@let emailState = loginForm.email();
<label for="email">Email</label>
<input
 id="email"
 type="email"
 [formField]="loginForm.email"
 [attr.aria-invalid]="emailState.touched() && emailState.invalid() ? 'true' : null"
 [attr.aria-describedby]="emailState.touched() && emailState.invalid() ? 'email-errors' : null"
/>
@if (emailState.touched() && emailState.invalid()) {
  <ul id="email-errors" role="alert">
    @for (error of emailState.errors(); track $index) {
      <li>{{ error.message }}</li>
    }
  </ul>
}
```

這裡有一個值得注意的細節：Signal Forms 在 22.2.7 不會自動替控制項加 `aria-invalid` 或 `aria-describedby`。在 `@angular/forms` 發佈的 `.mjs` 裡搜不到 `aria`；因此無障礙屬性要自己綁（上面的範例就是）。這與瀏覽器原生驗證不同：原生驗證在欄位無效時，瀏覽器本身就會向輔助科技暴露「無效」狀態，而 Signal Forms 關掉了原生驗證，這份責任就落到你的模板上。無障礙的整體做法見 {% post_link angular-22-production 專業實務篇 %} 的無障礙章。

另一個容易踩到的細節：上面的錯誤清單用 `track $index`，不是直覺的 `track error`。`errors()` 每次驗證重新執行，回傳的是新建的錯誤物件，用物件本身當 track 鍵，等於每次都被當成「整份清單換了」。舊寫法，在一張備註表單裡改字之後，Console 出現 `NG0956: The configured tracking expression (track by identity) caused re-creation of the entire collection of size 1.`；改成 `track $index` 之後同一個測試沒有任何警告。錯誤清單只是一串文字，用索引追蹤沒有副作用，而且最單純。

當表單很長，錯誤分散在各處時，可以在表單最上方放一個「錯誤摘要」：`errorSummary()` 會給出這個節點加上所有子孫的錯誤，每筆錯誤的 `fieldTree` 可以呼叫 `focusBoundControl()` 把游標移到那個欄位：

```ts shared/error-summary.ts
// shared/error-summary.ts —— 表單頂部的錯誤摘要，點擊跳到該欄位
import { Component, signal } from '@angular/core';
import { form, FormField, FormRoot, required } from '@angular/forms/signals';

@Component({
  selector: 'app-error-summary-demo',
  imports: [FormField, FormRoot],
  template: `
    <form [formRoot]="f">
      @if (f().touched() && f().invalid()) {
        <ul class="summary" role="alert">
          @for (e of f().errorSummary(); track $index) {
            <li>
              <button type="button" (click)="e.fieldTree().focusBoundControl()">{{ e.message }}</button>
            </li>
          }
        </ul>
      }
      <input [formField]="f.customer" />
      <input [formField]="f.sku" />
    </form>
  `,
})
export class ErrorSummaryDemo {
  protected readonly f = form(
  signal({ customer: '', sku: '' }),
  (p) => { required(p.customer, { message: '請輸入客戶' }); required(p.sku, { message: '請輸入 SKU' }); },
  { submission: { action: async () => undefined } },
  );
}
```

這份元件通過 `ngc`（`strictTemplates`）編譯。兩個必填欄位（Email、密碼）都空白、呼叫 `submit()` 之後，`errorSummary()` 是 `[["required","請輸入 Email","email"],["required","請輸入密碼","password"]]`，每筆錯誤都帶著對應欄位的路徑名稱（`fieldTree().name()` 去掉前綴後的部分）；摘要也會在 `submit()` 把所有欄位標成 touched 之後才符合 `f().touched() && f().invalid()`，所以上面的 `@if` 在使用者按送出之前不會顯示。`focusBoundControl()` 需要真實 DOM 才有效果；型別宣告寫的是「Focuses the first UI control in the DOM that is bound to this field state」。

## 條件規則、自訂規則與跨欄位規則

內建規則只管「單一欄位自己的值」。真實表單的限制多半有條件或跨欄位，Signal Forms 用三個機制接住：規則的 `when` 選項、`validate()` 自訂規則、以及在規則函式裡用 `valueOf()` 讀別的欄位。先用一張最典型的表單看：客服幫自己更換密碼，限制是新密碼至少 8 字元、不能只有空白、不能和目前密碼相同，而且「確認新密碼」必須等於新密碼。

```ts settings/change-password.ts
// settings/change-password.ts —— 自訂規則與跨欄位規則
import { Component, signal } from '@angular/core';
import { form, FormField, FormRoot, minLength, required, validate } from '@angular/forms/signals';

interface PasswordModel {
  current: string;
  next: string;
  confirm: string;
}

@Component({
  selector: 'app-change-password',
  imports: [FormField, FormRoot],
  template: `
    <form [formRoot]="pwForm">
      <label>
        目前密碼
        <input type="password" [formField]="pwForm.current" />
      </label>
      <label>
        新密碼
        <input type="password" [formField]="pwForm.next" />
      </label>
      <label>
        確認新密碼
        <input type="password" [formField]="pwForm.confirm" />
      </label>
      @for (e of pwForm.confirm().errors(); track $index) {
        <p role="alert">{{ e.message }}</p>
      }
      <button type="submit">更新密碼</button>
    </form>
  `,
})
export class ChangePassword {
  protected readonly pwForm = form(
  signal<PasswordModel>({ current: '', next: '', confirm: '' }),
  (path) => {
    required(path.current, { message: '請輸入目前密碼' });
    required(path.next, { message: '請輸入新密碼' });
    minLength(path.next, 8, { message: '新密碼至少 8 個字元' });

    // 自訂規則：回傳錯誤物件代表失敗，回傳 null 代表通過
    validate(path.next, ({ value, valueOf }) =>
    value() !== '' && value() === valueOf(path.current)
    ? { kind: 'same-as-current', message: '新密碼不能與目前密碼相同' }
    : null,
    );

    // 跨欄位規則：用 valueOf 讀另一個欄位的值
    validate(path.confirm, ({ value, valueOf }) =>
    value() !== valueOf(path.next) ? { kind: 'mismatch', message: '兩次輸入的新密碼不一致' } : null,
    );
  },
  { submission: { action: async () => undefined } },
  );
}
```

這份元件通過 `ngc`（`strictTemplates`）編譯。跨欄位規則的行為，Node 裡可以確認一個細節：**規則是響應式的，被讀取的「另一個欄位」改變時，這條規則會自己重算**。

```text
確認欄 abc1234、新密碼 abc12345 錯誤 ["mismatch"]
把確認欄改成 abc12345 錯誤 []
把「新密碼」改成 zzzzzzzz 確認欄的錯誤又出現 ["mismatch"]（改的是另一個欄位）
```

第三行就是機制：`valueOf(path.next)` 在規則函式裡被讀取，`next` 就成為這條規則的依賴；使用者回頭去改新密碼，不需要任何訂閱或 `valueChanges`，確認欄的錯誤就會自己回來。Reactive Forms 做同一件事需要寫 `valueChanges` 訂閱，或在群組層級加驗證器，並且手動 `updateValueAndValidity()`。

自訂規則的回傳值有三種：`null`／`undefined`／`void` 代表通過；單一錯誤物件；或一個錯誤物件陣列。錯誤物件的 `kind` 是你取的分類字串，`message` 可選。需要把錯誤掛到另一個欄位時，用 `validateTree`，它的回傳錯誤可以帶 `fieldTree` 指向目標欄位。兩種寫法的差別：

```ts shared/route-rules.ts
// 片段：整張表單層級的規則（起點與終點不能相同）與掛到特定欄位的規則
import { validate, validateTree } from '@angular/forms/signals';

validate(path, ({ value }) =>
value().from === value().to ? { kind: 'same-city', message: '起訖不能相同' } : null,
);

validateTree(path, ({ value, fieldTreeOf }) =>
value().from === '' ? { kind: 'from-empty', message: '請選擇起點', fieldTree: fieldTreeOf(path.from) } : null,
);
```

```text
起訖相同 根節點 errors：["same-city"]
起點空白、終點 KHH 根節點 errors：[]；from 欄位 errors：["from-empty"]；根節點 errorSummary：["from-empty"]
```

規則綁在根節點（`validate(path, …)`）的錯誤屬於根節點自己；`validateTree` 回傳的錯誤因為帶了 `fieldTree`，出現在目標欄位的 `errors()`，同時會出現在根節點的 `errorSummary()`。選哪一個的原則是「使用者該在哪裡看到這個錯誤」：整張表單的矛盾（起訖相同）放根節點，指得出是哪個欄位的錯放該欄位。

條件規則有兩層。單一規則的條件用該規則自己的 `when` 選項，下一章的備註表單會用 `required(..., { when })`；一整組規則的條件用 `applyWhen`，條件成立時才套用這組 schema。結果是：

```text
會員類型 normal，折扣碼空白 折扣碼 errors 數量 0
改成 vip 折扣碼 errors：["VIP 訂單必須填折扣碼"]
```

## 重用規則：函式與 schema

同一條規則出現第二次，就該抽出來。Signal Forms 有兩種抽法，各自適合不同形狀。**規則函式**適合「對一個欄位加一條或幾條規則」，它就是一個接受路徑的函式：

```ts rules/not-blank.ts
// rules/not-blank.ts —— 可重用的單欄位規則
import { validate, type SchemaPath } from '@angular/forms/signals';

export function notBlank(path: SchemaPath<string>, message = '不能只有空白') {
  validate(path, ({ value }) => (value().length > 0 && value().trim() === '' ? { kind: 'blank', message } : null));
}

// 使用：在任何 schema 函式裡
// notBlank(path.note, '備註不能只有空白');
// notBlank(path.next, '新密碼不能只有空白');
```

為什麼 `required` 擋不住空白？因為 `required` 把 `false`、`NaN`、`null`、`undefined`、空字串視為空，`0` 與空陣列視為有值，字串 `' '` 是有值。要求「去掉空白後有內容」是商業規則，自己寫一個 `notBlank`，整個專案共用。

`schema()` 適合「一組欄位的規則」。OrderDesk 的建單表單有帳單地址與收貨地址兩組同形狀的欄位，規則完全相同：

```ts rules/address-schema.ts
// rules/address-schema.ts —— 一組欄位的規則，用 schema() 建立後可套用到任何同形狀的子樹
import { apply, form, required, schema } from '@angular/forms/signals';
import { signal } from '@angular/core';

export interface Address {
  street: string;
  city: string;
}

export const addressSchema = schema<Address>((address) => {
  required(address.street, { message: '街道必填' });
  required(address.city, { message: '城市必填' });
});

// 使用：兩個子樹套同一份規則
const checkoutForm = form(signal({ billing: { street: '', city: '' }, shipping: { street: 'x', city: '' } }), (p) => {
  apply(p.billing, addressSchema);
  apply(p.shipping, addressSchema);
});
```

驗證結果：

```text
errorSummary：
 街道必填 billing.street
 城市必填 billing.city
 城市必填 shipping.city
```

兩組欄位各自獨立判斷（收貨地址的街道有填，所以只剩城市），錯誤的路徑名稱也各自正確。官方文件提醒 `schema()` 的函式是「**非響應式**」的：它只在套用當下執行一次，用來綁定規則，所以裡面不能依賴 signal 的值。要依值決定規則，用規則的 `when`、`hidden`、`applyWhen`，不要在 schema 函式裡寫 `if`。

陣列則用 `applyEach` 對每一個元素套規則，建單表單的品項列就是這樣，見「三張實戰表單」一章。

## 非同步驗證與 debounce

有些規則只有伺服器知道：邀請同事加入客服團隊時，Email 不能和既有帳號重複。這類規則用 `validateHttp`（底層是 `httpResource`）或更通用的 `validateAsync`（接任何 `resource`）。先看完整的元件：

```ts staff/invite-staff.ts
// staff/invite-staff.ts —— 非同步驗證：Email 是否已是客服帳號
import { Component, signal } from '@angular/core';
import { debounce, email, form, FormField, FormRoot, required, validateHttp } from '@angular/forms/signals';

interface InviteModel {
  email: string;
  displayName: string;
}

@Component({
  selector: 'app-invite-staff',
  imports: [FormField, FormRoot],
  template: `
    <form [formRoot]="inviteForm">
      <label>
        Email
        <input type="email" [formField]="inviteForm.email" />
      </label>
      @let emailState = inviteForm.email();
      @if (emailState.pending()) {
        <p>檢查中…</p>
      }
      @for (e of emailState.errors(); track $index) {
        <p role="alert">{{ e.message }}</p>
      }
      <label>
        顯示名稱
        <input [formField]="inviteForm.displayName" />
      </label>
      <button type="submit" [disabled]="inviteForm().pending() || inviteForm().submitting()">送出邀請</button>
    </form>
  `,
})
export class InviteStaff {
  private readonly model = signal<InviteModel>({ email: '', displayName: '' });

  protected readonly inviteForm = form(
  this.model,
  (path) => {
    required(path.email, { message: '請輸入 Email' });
    email(path.email, { message: 'Email 格式不正確' });
    required(path.displayName, { message: '請輸入顯示名稱' });

    debounce(path.email, 400); // 使用者停手 400ms 才把輸入寫進模型，非同步規則才會開始檢查
    validateHttp(path.email, {
      request: ({ value }) => `/api/staff/exists?email=${encodeURIComponent(value())}`,
      onSuccess: (result: { exists: boolean }) =>
      result.exists ? { kind: 'taken', message: '這個 Email 已經是客服帳號' } : undefined,
      onError: () => ({ kind: 'check-failed', message: '暫時無法檢查，送出時由伺服器再確認' }),
    });
  },
  { submission: { action: async () => undefined } },
  );
}
```

這份元件通過 `ngc` 編譯（`validateHttp` 的選項型別正確）。`validateHttp` 需要 `httpResource` 的完整執行環境；行為說明以 22.2.7 的型別宣告與官方指南為依據。逐項解析：

- `request` 是「由欄位內容算出網址或請求物件」的函式；回傳 `undefined` 代表「這次不需要檢查」，系統會把參數視為 `undefined` 而不發請求。這個設計讓你可以在值還不合格時略過檢查，例如 Email 是空的就不問伺服器。
- `onSuccess` 把回應轉成錯誤：回傳錯誤物件代表失敗，回傳 `undefined` 代表通過；錯誤物件可以帶 `fieldTree`，把錯誤掛到別的欄位。
- `onError` 處理「檢查本身失敗」（網路斷了、伺服器 500）：這裡回傳 `check-failed` 是一個**設計取捨**，不是預設行為。選擇是「檢查失敗時提示使用者，但不阻止送出，由伺服器在真正送出時再把關」；如果你的商業規則是「檢查不了就不能送」，就把 `onError` 的錯誤維持為阻擋。
- 非同步規則只在所有同步規則通過後才執行，並且會讓欄位進入 `pending()` 狀態。上面的模板分別用 `emailState.pending()` 顯示「檢查中…」、用整張表單的 `pending()` 停用送出按鈕。

**一個容易漏掉的設定：送出時 pending 預設不擋。** `submit()` 的 `ignoreValidators` 選項有三個值，宣告註解寫得很清楚：`'pending'`（預設）只要沒有 invalid 的驗證器就會送出，**進行中的驗證器不擋送出**；`'none'` 要所有驗證器都通過才送出，進行中也擋；`'all'` 無視一切。所以 Email 檢查還在跑的時候使用者按送出，預設行為是會送出的。如果你的規則不允許這樣，就要在 `submission` 選項設 `ignoreValidators: 'none'`，或像上面的範例一樣在按鈕上用 `pending()` 停用（兩者擇一，不衝突）。

`debounce` 要看清楚它延遲的是什麼。官方說明是：套用之後，「UI 對模型的更新會被延遲，直到欄位被 touched，或最近一次被 debounce 的更新完成」。所以 400 毫秒內的連續輸入只會把最後一次寫進模型，非同步規則看到的是穩定後的值；而欄位 blur 時（touched）會**立刻**把待寫入的值沖進模型，使用者離開欄位就馬上檢查，不必再等滿 400 毫秒。`debounce` 的第二個參數有三種形式：毫秒數、字串 `'blur'`（只在離開欄位時才寫入模型）、或自訂的 `Debouncer` 函式（回傳 Promise 就延遲，回傳 `void` 就立刻套用）。

延遲期間，「控制項上目前的值」與「模型裡的值」會不同：前者是 `controlValue`，後者是 `value`。顯示用的字數計數器要讀 `controlValue()`，否則使用者打字時數字會落後。需要重新檢查（例如使用者按了「重新檢查」按鈕）時，呼叫欄位狀態的 `reloadValidation()`。

## 與 Standard Schema 整合：zod

如果專案已經用 zod 之類的函式庫描述資料形狀（{% post_link typescript-7-production TypeScript 7 上線與驗證 %} 那一篇把它放在 API 邊界），可以讓同一份 schema 同時驗證表單。`@angular/forms` 22.2.7 的 `dependencies` 裡就有 `@standard-schema/spec`，`validateStandardSchema` 接受任何實作 Standard Schema 介面的函式庫（zod 4 是其中之一）。下面的建單表單，驗證規則完全由 zod 提供：

```ts orders/draft-order-schema.ts
// orders/draft-order-schema.ts —— 同一份 zod schema：API 邊界與表單共用
import { z } from 'zod';

export const DraftOrderSchema = z.object({
  customer: z.string().min(1, '請輸入客戶'),
  items: z
    .array(
  z.object({
    sku: z.string().regex(/^[A-Z]{3}-\d{3}$/, 'SKU 格式 AAA-123'),
    qty: z.number().int().min(1, '數量至少 1'),
  }),
  )
    .min(1, '至少一個品項'),
});
```

```ts orders/zod-form.ts
// orders/zod-form.ts —— 把 zod schema 接進 Signal Forms
import { signal } from '@angular/core';
import { form, validateStandardSchema } from '@angular/forms/signals';
import { DraftOrderSchema } from './draft-order-schema';

const orderForm = form(signal({ customer: '', items: [{ sku: 'tea', qty: 0 }] }), (path) => {
  validateStandardSchema(path, DraftOrderSchema);
});
```

用 22.2.7 加 zod 跑同一份規則，輸入是客戶空白、一個品項 `sku: 'tea'`、`qty: 0`，等一個微任務之後的 `errorSummary()`：

```text
standardSchema 請輸入客戶 customer
standardSchema SKU 格式 AAA-123 items.0.sku
standardSchema 數量至少 1 items.0.qty
```

三筆錯誤的 `kind` 都是 `standardSchema`，原始的 zod 錯誤放在 `issue` 屬性，路徑 `items.0.sku` 自動對應到陣列裡的欄位。這個做法的取捨很清楚：

- 好處：規則只寫一份。後端回傳資料的解析、前端表單的驗證用同一份 schema，不會出現前端放行、API 邊界卻拒收的落差。
- 代價：`kind` 全是 `standardSchema`，你失去了 `required`、`minLength` 這種可以依類型分流的錯誤；錯誤文字完全來自 zod 的 `message`，要多語就要在 zod 那一層處理；像「必填欄位標星號」這類依賴欄位屬性的畫面，要以明確呼叫的 `required()` 規則為準，或自己另外標（不要假設 zod 的 `min(1)` 會自動變成欄位的 `required` 屬性）。
- 可以混用：同一個 schema 函式裡，既可以呼叫 `validateStandardSchema`，也可以對個別欄位加 `required`、自訂的 `validate`，兩者的錯誤會合併。

# 送出

按下送出時，Signal Forms 會把欄位標成 touched、跑完驗證，再決定要不要呼叫你的動作。用 `invalid()` 停用按鈕、或在 `(submit)` 裡提早 return，都會讓使用者看不到錯誤。伺服器回傳的欄位錯誤可以放回欄位樹；成功後的 `reset()` 清的是 touched／dirty，不是模型資料本身。

## 送出流程與兩種常見的錯誤做法

Signal Forms 把送出整理成一個固定流程，`submit()` 依序做四件事：

{% mermaid graph LR %}
A["使用者按送出"] --> B["1 把可互動欄位<br/>標成 touched"]
B --> C["2 檢查驗證"]
C -->|"有任一規則失敗"| D["停止<br/>action 不執行<br/>呼叫 onInvalid<br/>錯誤已顯示"]
C -->|"全部通過"| E["3 執行 action<br/>submitting 為 true"]
E -->|"回傳錯誤"| F["4 錯誤送到對應欄位"]
E -->|"沒有回傳"| G["視為成功"]
classDef stop fill:#fdecea,stroke:#c62828,color:#000;
classDef ok fill:#e8f5e9,stroke:#2e7d32,color:#000;
class D,F stop;
class G ok;
{% endmermaid %}

第 1 步就是「空表單按送出會顯示所有錯誤」的原因：它替所有欄位標上 `touched`，原本被 `touched() && invalid()` 擋掉的訊息就出現了。兩個必填欄位都空白時，送出前 `touched` 是 `[false, false]`，呼叫 `submit()` 之後：

```text
送出前 touched [false, false]
submit() 的回傳值 false
action 被呼叫的次數 0
onInvalid 被呼叫的次數 1
送出後 touched [true, true]
```

欄位被標成 touched、`action` 沒有執行、`onInvalid` 被呼叫一次、回傳 `false`。

常見的錯誤做法有兩種，都是在繞過這條流程：

```ts login/login-submit.wrong.ts
// 錯誤一：用 invalid() 停用按鈕
// <button type="submit" [disabled]="loginForm().invalid()">登入</button>
// 問題：空表單時按鈕就是灰的，使用者按不下去，永遠看不到「請輸入 Email」。
// Signal Forms 把「按下去才揭露錯誤」當成設計的一部分，停用按鈕等於拿掉這個機制。

// 錯誤二：自己寫 (submit) 並提早 return
onSubmit(event: Event) {
  event.preventDefault();
  if (this.loginForm().invalid()) return; // 沒有標 touched，沒有任何提示
  // …
}
```

兩種做法的共同缺陷和手刻版完全一樣：沒有任何東西把欄位標成 touched，錯誤訊息不會出現，使用者看到的是「按鈕壞了」。對的做法是把送出交給 `submission` 選項，並在 `<form>` 上綁 `[formRoot]`。

按鈕只在**送出進行中**停用（`submitting()`），不依 `invalid()` 停用。唯一合理的 `invalid()` 停用情境是你已經用別的方式揭露了錯誤（例如即時顯示的字數上限），而且「按了沒反應」不會造成困惑；就登入這類表單，建議不要。

## FormRoot 與 submission：完整的登入元件

`FormRoot` 是綁在 `<form>` 上的 directive（選擇器是 `form[formRoot]`），做三件事：加 `novalidate`、阻止瀏覽器的預設送出（不會整頁跳轉）、監聽 `submit` 事件並呼叫 `submit()`——前提是這個欄位樹在 `form()` 的選項裡定義了 `submission`。完整的登入元件如下：

```ts login/login.ts
// login/login.ts —— Signal Forms 版登入：驗證 + 送出 + 伺服器錯誤
import { Component, inject, input, signal } from '@angular/core';
import { Router } from '@angular/router';
import { email, form, FormField, FormRoot, minLength, required } from '@angular/forms/signals';
import { AuthSession } from '../auth/auth-session';
import type { LoginModel } from './login-model';

@Component({
  selector: 'app-login',
  imports: [FormField, FormRoot],
  templateUrl: './login.html',
})
export class Login {
  private readonly auth = inject(AuthSession);
  private readonly router = inject(Router);

  // 來自路由的 ?redirect=...（需要 withComponentInputBinding）
  readonly redirect = input('/orders');

  private readonly model = signal<LoginModel>({ email: '', password: '' });

  protected readonly loginForm = form(
  this.model,
  (path) => {
    required(path.email, { message: '請輸入 Email' });
    email(path.email, { message: 'Email 格式不正確' });
    required(path.password, { message: '請輸入密碼' });
    minLength(path.password, 8, { message: '密碼至少 8 個字元' });
  },
  {
    submission: {
      action: async (field) => {
        const { email: address, password } = field().value();
        if (await this.auth.signIn(address, password)) {
          await this.router.navigateByUrl(this.safeRedirect());
          return; // 沒有回傳錯誤 = 成功
        }
        // 沒指定 fieldTree，錯誤掛在被送出的節點（整張表單）
        return { kind: 'credentials', message: 'Email 或密碼不正確' };
      },
      // 驗證失敗時：把游標移到第一個有錯的欄位
      onInvalid: (field) => field().errorSummary()[0]?.fieldTree().focusBoundControl(),
    },
  },
  );

  private safeRedirect() {
    const target = this.redirect();
    return target.startsWith('/') && !target.startsWith('//') ? target : '/orders';
  }
}
```

```html login/login.html
<form [formRoot]="loginForm">
  <h1>登入 OrderDesk</h1>
  <label>
    Email
    <input type="email" [formField]="loginForm.email" autocomplete="username" />
  </label>
  @let emailState = loginForm.email();
  @if (emailState.touched() && emailState.invalid()) {
    <ul role="alert">
      @for (e of emailState.errors(); track $index) {
        <li>{{ e.message }}</li>
      }
    </ul>
  }
  <label>
    密碼
    <input type="password" [formField]="loginForm.password" autocomplete="current-password" />
  </label>
  @let passwordState = loginForm.password();
  @if (passwordState.touched() && passwordState.invalid()) {
    <ul role="alert">
      @for (e of passwordState.errors(); track $index) {
        <li>{{ e.message }}</li>
      }
    </ul>
  }
  <!-- 伺服器回傳的錯誤，掛在根節點 -->
  @for (e of loginForm().errors(); track $index) {
    <p role="alert">{{ e.message }}</p>
  }
  <button type="submit" [disabled]="loginForm().submitting()">
    {{ loginForm().submitting() ? '登入中…' : '登入' }}
  </button>
</form>
```

```ts auth/auth-session.ts
// auth/auth-session.ts —— 路由篇的示範版升級：改成真的呼叫 API
import { Injectable, computed, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class AuthSession {
  private readonly http = inject(HttpClient);
  private readonly _user = signal<string | null>(null);

  readonly user = this._user.asReadonly();
  readonly isSignedIn = computed(() => this._user() !== null);

  async signIn(email: string, password: string): Promise<boolean> {
    try {
      await firstValueFrom(this.http.post('/api/login', { email, password }));
      this._user.set(email);
      return true;
    } catch {
      return false;
    }
  }

  signOut() {
    this._user.set(null);
  }
}
```

**逐段解析**

- `action` 的參數是被送出的欄位樹（這裡是根節點）；回傳值決定結果：`undefined`（沒有回傳）代表成功，回傳錯誤物件或錯誤陣列代表失敗。`action` 必須是 async 函式，型別是 `Promise<TreeValidationResult>`。
- 錯誤物件的 `kind` 是自己取的分類字串，`message` 是顯示文字。沒寫 `fieldTree` 時，錯誤會放在「被送出的節點」，也就是根節點，所以模板用 `loginForm().errors()` 顯示。
- `safeRedirect` 擋住開放式重新導向：只接受以單一斜線開頭的站內路徑，`//evil.example` 這種協定相對網址會被拒絕。這個細節來自路由篇的登入導回，登入表單是它的使用端。
- 這個登入元件沒有任何一個 `(click)`、`(submit)` 事件處理，也沒有自己的 `submitting`、`serverError` signal；手刻補丁版裡的九個 signal 全部由 `loginForm` 提供。

送出結果與錯誤的生命週期：模擬一個永遠回傳「帳密不正確」的 `action`，表單資料本身合法：

```text
submit() 的回傳值 false（action 回傳了錯誤）
根節點 errors [["credentials","Email 或密碼不正確"]]
送出後 touched [true, true]
action 被呼叫次數 1
使用者修改 Email 之後 errors []（送出錯誤被自動清除）
```

重點有兩個。第一，`submit()` 回傳 `false` 不只代表驗證沒過：`action` 回傳了錯誤時也是 `false`。要區分「驗證沒過」與「伺服器拒絕」，看 `onInvalid` 有沒有被呼叫，或看錯誤的 `kind`。第二，送出錯誤是「一次性結果」：使用者修改欄位的值，這筆錯誤就自動清除，不像驗證錯誤會隨值重新計算。這就是為什麼 `credentials` 錯誤不需要手動清理，而手刻版得在 `onSubmit` 開頭手動 `serverError.set('')`。

登入的完整使用體驗是這樣的（依機制推出的預期行為）：空表單按「登入」，兩個欄位同時出現「請輸入…」、游標跳到 Email；輸入 `a@` 與三個字元的密碼再送出，欄位上仍有錯誤、API 沒有被呼叫（Network 面板沒有 `/api/login`）；輸入合法值但密碼錯，出現一條「Email 或密碼不正確」；修改 Email 的任一個字，這條訊息就消失。

## 伺服器錯誤回填：掛到對的欄位

伺服器經常明確指出是哪個欄位有問題（422 的 body 帶欄位名稱）。錯誤物件的 `fieldTree` 屬性就是用來指定位置的：回傳 `{ kind, message, fieldTree: field.email }` 就會掛到 Email 欄位上。「掛到欄位」與「掛到根節點」的差別：

```text
action 回傳 { kind:'server', message:'帳號已被使用', fieldTree: f.username }
submit() 的回傳值 false
username 欄位 errors ["帳號已被使用"]
根節點 errors 數量 0
根節點 errorSummary 數量 1
```

指定 `fieldTree` 的錯誤出現在目標欄位的 `errors()`，根節點自己的 `errors()` 是空的，但根節點的 `errorSummary()`（含子孫）看得到。這個差別決定了你的模板怎麼顯示：欄位旁邊的錯誤區塊讀 `欄位().errors()`，表單最上方的摘要讀 `根節點().errorSummary()`，兩邊各自正確，不會重複也不會漏。

實務上伺服器的錯誤格式要先轉成錯誤物件。下面是備註表單用的轉換函式，假設後端回 422 時 body 是 `{ errors: { note: '…' } }`，對不上欄位名稱的錯誤掛到根節點：

```ts orders/server-errors.ts
// orders/server-errors.ts —— 把 HttpErrorResponse 轉成表單錯誤
import { HttpErrorResponse } from '@angular/common/http';
import type { FieldTree, TreeValidationResult } from '@angular/forms/signals';

interface NoteFormModel {
  note: string;
  notifyCustomer: boolean;
}

export function toNoteErrors(err: unknown, form: FieldTree<NoteFormModel>): TreeValidationResult {
  if (err instanceof HttpErrorResponse && err.status === 422) {
    const fieldErrors = (err.error as { errors?: Record<string, string> } | null)?.errors ?? {};
    return Object.entries(fieldErrors).map(([field, message]) => ({
      kind: 'server',
      message,
      fieldTree: field === 'note' ? form.note : form, // 認得的欄位掛欄位，其餘掛根節點
    }));
  }
  return {
    kind: 'server',
    message: err instanceof HttpErrorResponse && err.status === 0 ? '連不上伺服器' : '儲存失敗，請稍後再試',
    fieldTree: form,
  };
}
```

這個函式依賴 {% post_link angular-22-http HTTP 入門 %} 講的 `HttpErrorResponse` 分類：`status === 0` 是連不上伺服器、422 是欄位驗證失敗、其餘當成通用失敗。注意它把「認得的欄位」與「其餘」分開處理：伺服器可能新增了前端還不認得的欄位錯誤，這種錯誤不該被丟掉，掛到根節點至少使用者看得到。

## 在 action 之外送出、ignoreValidators 與例外

`FormRoot` 是最常見的入口。多步驟精靈、自動儲存、表單元素外的按鈕，可以直接呼叫 `submit(form, ...)`，它有兩種呼叫形式：第二個參數給一個 action 函式，或給完整的選項物件（`action`、`onInvalid`、`ignoreValidators`）。回傳 `Promise<boolean>`。幾個邊界行為：

```text
預設（驗證失敗）             submit 回傳 false，action 沒有執行
ignoreValidators: 'all' submit 回傳 true，action 執行了一次（無視驗證）
驗證全部通過、action 不回傳錯誤 submit 回傳 true
同一個表單兩次 submit 並行 第一次 true、第二次 false，action 只執行一次；進行中 submitting() 是 true
action 擲出例外 submit 的 Promise reject（訊息取自例外）；之後 submitting() 回到 false
```

- **並行送出被擋**：官方型別註解明說「Concurrent submissions are prohibited」，進行中再次呼叫會立刻回傳 `false`，不會重複執行 `action`。使用者雙擊按鈕送出兩次，第二次不會再打一次 API。這道防護只涵蓋同一個前端表單物件；使用者開兩個分頁各送一次，要靠伺服器的冪等設計。
- **例外與錯誤是兩回事**：`action` 回傳錯誤物件是「預期內的失敗」，`submit()` 會 resolve 成 `false`；`action` 擲出例外是「非預期」，`submit()` 會 reject。reject 之後 `submitting()` 會回到 `false`，所以不會卡在「送出中」；但這個 reject 需要有人處理，否則會變成未處理的 Promise 錯誤。`FormRoot` 觸發的送出遇到例外時，請在 `action` 裡自己 `try/catch` 並轉成錯誤物件，上面備註表單的 `toNoteErrors` 就是這個用途。
- `ignoreValidators: 'all'` 的用途是「儲存草稿」：草稿不需要通過所有必填，但仍想用同一套送出流程（`submitting`、錯誤回填）。這是少數合理的情境，不要拿它繞過驗證。

## 送出後的 reset 與未存變更

送出成功後，通常要讓表單回到「乾淨」狀態：`touched` 與 `dirty` 清掉，這樣儲存完再離開頁面不會被「有未存變更」的守衛攔住。欄位狀態的 `reset()` 做的是這件事，它的型別註解寫得很精確：「Resets the touched and dirty state of the field and its descendants. Note this does not change the data model, which can be reset directly if desired.」也就是說，**預設不動資料，只清狀態**；傳入參數才會連資料一起設。驗證結果：

```text
markAsDirty + markAsTouched 之後 dirty=true、touched=true、根節點 dirty=true
reset({ note: 'b' }) 之後 dirty=false、touched=false、model() 是 {"note":"b"}
編輯後（'orig' → 'edited'）reset({ note: 'orig' }) model() 回到 {"note":"orig"}、dirty=false
```

兩個常見用法：「儲存成功，目前的值就是新的基準」→ `reset(目前值)`；「使用者按取消，丟掉修改」→ `reset(原始值)`（原始值要自己存著，表單不替你記）。`dirty` 一旦被標記就不會因為值改回原樣而自動消失（官方文件的說法：值改回原值，`dirty` 仍然是 `true`），要消除就得 `reset()`。

# 三張實戰表單

前面的機制可以組成 OrderDesk 的三張實戰表單：訂單備註要接離開守衛，手動建單的品項數量不固定，數量步進器則示範自訂控制項。登入表單已經在「送出」一章完整給過，這裡不重複。

## 訂單備註：條件必填、dirty 與離開守衛

第二張表單在訂單明細頁：客服可以寫一段備註，並勾選「通知客戶」。商業規則有三條：備註最多 200 字；只要勾了通知客戶，備註就必填；備註不能只有空白。把前面做好的零件組起來：`required` 加 `when`、前面抽出的 `notBlank`、以及轉換伺服器錯誤的 `toNoteErrors`。

```ts orders/order-note-form.ts
// orders/order-note-form.ts —— 訂單備註：條件必填 + 重用規則 + dirty 追蹤 + 伺服器錯誤
import { Component, inject, input, linkedSignal } from '@angular/core';
import { form, FormField, FormRoot, maxLength, required } from '@angular/forms/signals';
import { firstValueFrom } from 'rxjs';
import { notBlank } from '../rules/not-blank';
import type { HasUnsavedChanges } from '../shared/unsaved-changes-guard';
import { OrderService } from './order.service';
import { toNoteErrors } from './server-errors';

interface OrderNoteModel {
  note: string;
  notifyCustomer: boolean;
}

@Component({
  selector: 'app-order-note-form',
  imports: [FormField, FormRoot],
  templateUrl: './order-note-form.html',
})
export class OrderNoteForm implements HasUnsavedChanges {
  private readonly api = inject(OrderService);

  readonly orderId = input.required<string>();
  readonly savedNote = input('');

  // linkedSignal：savedNote 變了（例如換到下一張訂單）模型就重設，同時它仍是可寫的
  private readonly model = linkedSignal<OrderNoteModel>(() => ({
    note: this.savedNote(),
    notifyCustomer: false,
  }));

  protected readonly noteForm = form(
  this.model,
  (path) => {
    maxLength(path.note, 200, { message: '備註最多 200 字' });

    // 條件規則：只有勾選「通知客戶」才必填
    required(path.note, {
      message: '通知客戶時必須填寫備註',
      when: ({ valueOf }) => valueOf(path.notifyCustomer),
    });

    notBlank(path.note, '備註不能只有空白');
  },
  {
    submission: {
      action: async (field) => {
        const saved = field().value();
        try {
          await firstValueFrom(this.api.saveNote(this.orderId(), saved));
          field().reset({ note: saved.note, notifyCustomer: false }); // 清掉 dirty / touched，並把目前值當成新基準
        } catch (err) {
          return toNoteErrors(err, field);
        }
        return;
      },
    },
  },
  );

  // 給路由的 canDeactivate 守衛使用
  hasUnsavedChanges() {
    return this.noteForm().dirty();
  }
}
```

```html orders/order-note-form.html
<form [formRoot]="noteForm">
  <label>
    客服備註
    <textarea [formField]="noteForm.note" rows="4"></textarea>
  </label>
  @let noteState = noteForm.note();
  @if (noteState.touched() && noteState.invalid()) {
    <ul role="alert">
      @for (e of noteState.errors(); track $index) {
        <li>{{ e.message }}</li>
      }
    </ul>
  }
  <label>
    <input type="checkbox" [formField]="noteForm.notifyCustomer" />
    通知客戶
  </label>
  <button type="submit" [disabled]="noteForm().submitting() || !noteForm().dirty()">儲存備註</button>
</form>
```

```ts orders/order.service.ts
// orders/order.service.ts —— 在 OrderService 補上一個方法
saveNote(id: string, body: { note: string; notifyCustomer: boolean }) {
  return this.http.patch<Order>(`/api/orders/${id}/note`, body);
}
```

這三份都通過 `ngc` 與 `strictTemplates` 編譯。條件必填與空白規則的完整場景：

```text
沒勾通知、備註空白 整張表單 valid=true
勾了通知、備註空白 備註 errors：["required"]
備註只有三個空白 備註 errors：["blank"]
備註 201 個字 備註 errors：[["maxLength","備註最多 200 字"]]
備註「出貨延遲」 valid=true，根節點 errors 數量 0
```

**逐項解析**

- `when` 讓 `required` 變成條件規則，`valueOf(path.notifyCustomer)` 讀的是另一個欄位的值；規則是響應式的，使用者勾選或取消勾選時，備註欄的必填狀態立刻重算，不需要手動觸發（和密碼確認的重算是同一個機制）。
- 備註只有三個空白時，`required` 不報錯（它把 `' '` 視為有值），是 `notBlank` 擋下來的；而這時如果同時勾了通知客戶，`required` 也不報錯，只有 `blank` 一個錯誤，使用者看到的訊息是「備註不能只有空白」，剛好符合直覺。
- `linkedSignal` 作為模型：`savedNote` 這個 input 一變（客服切換到另一張訂單），模型就重設成新訂單的備註，而且模型仍然可寫（使用者打字時寫入的是這個 linked signal）。如果改用一般 `signal(this.savedNote())`，只會在元件建立時讀一次，切換訂單後備註不會更新。這個選擇的機制見 {% post_link angular-22-signals 響應式狀態 %}。
- `dirty()` 在使用者修改之後為 `true`；送出成功後 `field().reset({ ... })` 同時清除 `touched`／`dirty` 並把目前值當成新基準，這樣儲存完再離開頁面就不會被攔住。
- 儲存按鈕用 `!dirty()` 停用，與登入表單「不依 `invalid()` 停用」並不衝突：沒有改過的備註沒有送出的意義，使用者不會因此看不到錯誤；錯誤的揭露仍然由「按送出」觸發。
- 動作失敗時，`toNoteErrors` 依 `HttpErrorResponse` 的狀態碼決定錯誤放哪：422 且指出 `note` 欄位的，掛在備註欄位旁邊；斷線與其他失敗掛在根節點。模板裡只讀了備註欄位的錯誤，根節點的錯誤（`noteForm().errors()`）要不要顯示，要在畫面加一個區塊，這個範例為了聚焦沒有加；加法和登入表單最後那一行相同。

明細頁把它接進路由篇的 `canDeactivate`：

```ts orders/order-detail.ts
// orders/order-detail.ts —— 片段：把備註表單的 dirty 轉成離開守衛的答案
import { viewChild } from '@angular/core';
import { OrderNoteForm } from './order-note-form';

// imports: [RouterLink, OrderNoteForm]，模板加 <app-order-note-form [orderId]="order().id" [savedNote]="order().note ?? ''" />
private readonly noteForm = viewChild(OrderNoteForm);

hasUnsavedChanges() {
  return this.noteForm()?.hasUnsavedChanges() ?? false;
}
```

這樣客服改了備註沒儲存就按「回列表」，Router 會先跑 `unsavedChangesGuard`，彈出確認；儲存成功之後再離開，就不會再問。這也是「模型在 signal、守衛在 Router」兩套機制接在一起的完整範例：表單不知道有守衛，守衛不知道表單長什麼樣子，兩者只透過 `hasUnsavedChanges()` 這個一行的契約溝通。

## 手動建單：陣列品項與 applyEach

第三張表單是「手動建單」：客戶名稱加上數量不固定的品項列，客服可以一直按「新增品項」。這是 Reactive Forms 最經典的 `FormArray` 場景；在 Signal Forms 裡，陣列就是模型裡的一個陣列，新增與移除品項就是更新這個陣列。

```ts orders/new-order.ts
// orders/new-order.ts —— Signal Forms：品項數量不固定的建單表單
import { Component, inject, signal } from '@angular/core';
import { applyEach, form, FormField, FormRoot, min, minLength, required } from '@angular/forms/signals';
import { firstValueFrom } from 'rxjs';
import { OrderService } from './order.service';

interface DraftLine {
  sku: string;
  qty: number;
}

interface DraftOrder {
  customer: string;
  items: DraftLine[];
}

@Component({
  selector: 'app-new-order',
  imports: [FormField, FormRoot],
  templateUrl: './new-order.html',
})
export class NewOrder {
  private readonly api = inject(OrderService);

  protected readonly model = signal<DraftOrder>({
    customer: '',
    items: [{ sku: '', qty: 1 }], // 至少一列
  });

  protected readonly orderForm = form(
  this.model,
  (path) => {
    required(path.customer, { message: '請輸入客戶名稱' });
    minLength(path.items, 1, { message: '至少要有一個品項' });
    // 對陣列的每一項套同一份規則
    applyEach(path.items, (line) => {
      required(line.sku, { message: '請輸入 SKU' });
      min(line.qty, 1, { message: '數量至少 1' });
    });
  },
  {
    submission: {
      action: async (field) => {
        const created = await firstValueFrom(this.api.create(field().value()));
        this.createdId.set(created.id);
        return;
      },
    },
  },
  );

  protected readonly createdId = signal<string | null>(null);

  protected addLine() {
    this.model.update((m) => ({ ...m, items: [...m.items, { sku: '', qty: 1 }] }));
  }

  protected removeLine(index: number) {
    this.model.update((m) => ({ ...m, items: m.items.filter((_, i) => i !== index) }));
  }
}
```

```html orders/new-order.html
<form [formRoot]="orderForm">
  <label>
    客戶
    <input [formField]="orderForm.customer" />
  </label>
  <fieldset>
    <legend>品項</legend>
    @for (line of orderForm.items; track line; let i = $index) {
      <div class="line">
        <input [formField]="line.sku" placeholder="SKU" />
        <input type="number" [formField]="line.qty" />
        <button type="button" (click)="removeLine(i)" [disabled]="orderForm.items.length === 1">移除</button>
        @for (e of line.sku().errors(); track $index) {
          <p role="alert">{{ e.message }}</p>
        }
        @for (e of line.qty().errors(); track $index) {
          <p role="alert">{{ e.message }}</p>
        }
      </div>
    }
    <button type="button" (click)="addLine()">新增品項</button>
  </fieldset>
  <button type="submit" [disabled]="orderForm().submitting()">建立訂單</button>
  @if (createdId(); as id) {
    <p>已建立訂單{{ id }}</p>
  }
</form>
```

這兩份通過 `ngc` 與 `strictTemplates` 編譯，模板的 `@for` 可以直接迭代 `orderForm.items`（陣列欄位樹有 `length` 與迭代器，型別是 `ReadonlyArrayLike`），每一項 `line` 就是一個欄位樹，`line.sku`、`line.qty` 可以直接綁。陣列在 Node 裡的行為：

```text
初始（客戶空白、第一列 sku 空白） errorSummary：請輸入客戶（customer）、請輸入 SKU（items.0.sku）
新增一列 { sku:'TEA-001', qty:0 } items.length = 2；items[1].qty 的 errors：["數量至少 1"]
移除第一列之後 items.length = 1；errorSummary：請輸入客戶（customer）、數量至少 1（items.0.qty）
用迭代器展開 [...orderForm.items] 長度 1
```

這份輸出說明三件事。第一，`applyEach` 對**每個元素**套規則，新增的一列自動就有規則，不需要在新增時額外註冊。第二，更新模型要用**不可變**的方式（展開成新陣列、`filter` 回傳新陣列），`model.update` 回傳新物件，欄位樹才會跟著重建；原地 `push` 不會通知任何人。第三，移除第一列之後，原來的第二列變成 `items.0`，它的錯誤（數量至少 1）路徑也跟著變成 `items.0.qty`：**欄位路徑由目前的陣列位置決定**，不是列的身分。所以顯示錯誤時用欄位狀態本身（`line.qty().errors()`），不要自己存「第幾列有錯」。

關於 `track line`：模板裡用欄位樹節點本身當 track 的鍵。對照做法是在第一列與第二列的 SKU 輸入框 DOM 節點上各自掛一個記號屬性（`row-A`、`row-B`），再依序操作：

```text
新增一列之後 第一列的輸入框仍是同一個 DOM 節點（記號 row-A 還在）
移除第一列之後 剩下的那一列輸入框是原本的第二列節點（記號 row-B 還在），值為 TEA-002
整個過程的 Console 警告 沒有（沒有 NG0956）
改成 track $index 重做同樣步驟 移除第一列後，剩下那一列用的是第一列的節點（記號 row-A），值為 TEA-002
```

也就是說，`track line` 讓每一列的 DOM 節點跟著**欄位樹節點的身分**走，而不是跟著位置走：移除第一列時，被移除的是第一列自己的節點，第二列保留自己的節點、值與焦點。所以列裡有「展開／收合」之類不在模型裡的元件狀態，也會跟著正確的列走。對比之下，`track $index` 會讓節點跟著位置走，移除第一列時是第二列的值被塞進第一列的節點。這個差別在簡單的文字輸入看不出來，列裡有輸入中的游標位置、IME 組字、子元件內部狀態時才會露出來；陣列欄位請用 `track line`。

建立訂單的 `action` 這裡只示範成功路徑；失敗路徑同備註表單，用一個轉換函式把 `HttpErrorResponse` 變成錯誤物件即可。與 Reactive Forms 的 `FormArray` 版對照放在下一章。

## 自訂控制項：數量步進器與 transformedValue

建單表單的數量欄位用原生 `type="number"` 勉強夠用，但客服人員更習慣「減號、數字、加號」的步進器。在 Signal Forms 裡，任何元件只要實作 `FormValueControl` 的契約，就能直接掛 `[formField]`，不需要 `ControlValueAccessor`。契約的核心只有一條：提供一個名為 `value` 的 `model()`；其他輸入（`disabled`、`min`、`max`、`invalid`、`touched`……）都是選擇性的，宣告了，欄位狀態就會自動同步進來。

```ts shared/qty-stepper.ts
// shared/qty-stepper.ts —— 實作 FormValueControl 的數量步進器
import { Component, computed, input, model } from '@angular/core';
import type { FormValueControl } from '@angular/forms/signals';

@Component({
  selector: 'app-qty-stepper',
  template: `
    <button type="button" (click)="step(-1)" [disabled]="disabled() || value() <= lower()" aria-label="減少數量">
      −
    </button>
    <output>{{ value() }}</output>
    <button type="button" (click)="step(1)" [disabled]="disabled() || value() >
      = upper()" aria-label="增加數量">＋
    </button>
  `,
})
export class QtyStepper implements FormValueControl<number> {
  readonly value = model.required<number>(); // 契約的唯一必要成員：與欄位值雙向同步
  readonly disabled = input(false); // 選擇性：欄位被停用時自動為 true
  readonly min = input<number | undefined>(undefined); // 選擇性：欄位上的 min() 規則會灌進來
  readonly max = input<number | undefined>(undefined);

  protected readonly lower = computed(() => this.min() ?? Number.NEGATIVE_INFINITY);
  protected readonly upper = computed(() => this.max() ?? Number.POSITIVE_INFINITY);

  protected step(delta: number) {
    this.value.update((v) => Math.min(this.upper(), Math.max(this.lower(), v + delta)));
  }
}
```

使用的時候和原生控制項一模一樣，規則照常掛在欄位上，`min`、`max` 規則會同時反映到控制項的 `min`、`max` 輸入：

```ts orders/qty-use.ts
// orders/qty-use.ts —— 步進器與價格輸入掛上欄位
import { Component, signal } from '@angular/core';
import { form, FormField, max, min, required } from '@angular/forms/signals';
import { PriceInput } from '../shared/price-input';
import { QtyStepper } from '../shared/qty-stepper';

@Component({
  selector: 'app-qty-use',
  imports: [FormField, QtyStepper, PriceInput],
  template: `<app-qty-stepper [formField]="f.qty" /><app-price-input [formField]="f.price" />`,
})
export class QtyUse {
  protected readonly f = form(signal<{ qty: number; price: number | null }>({ qty: 1, price: null }), (p) => {
    min(p.qty, 1);
    max(p.qty, 99);
    required(p.price);
  });
}
```

文字輸入轉數字的情境更常見：使用者在價格欄打 `1,280`，模型要的是數字 `1280`，打到一半是 `12.`，不能直接報錯。`transformedValue` 就是為這種「畫面上的原始字串」與「模型裡的值」之間的轉換設計的：你給它 `parse` 與 `format`，它回傳一個可寫的「原始值」signal，並把解析失敗的錯誤自動回報給所在的欄位。

```ts shared/price-input.ts
// shared/price-input.ts —— 畫面是字串，模型是 number | null
import { Component, input, model, output } from '@angular/core';
import { transformedValue, type FormValueControl } from '@angular/forms/signals';

@Component({
  selector: 'app-price-input',
  template: `
    <input inputmode="decimal" [value]="raw()" (input)="raw.set($any($event.target).value)" (blur)="touch.emit()" />
  `,
})
export class PriceInput implements FormValueControl<number | null> {
  readonly value = model.required<number | null>();
  readonly disabled = input(false);
  readonly touch = output<void>(); // 契約的選擇性輸出：離開控制項時通知欄位「已碰過」

  // 明確標註泛型：parse 的參數是原始字串，否則會推成 unknown
  protected readonly raw = transformedValue<number | null, string>(this.value, {
    parse: (text) => {
      if (text.trim() === '') return { value: null };
      const n = Number(text.replaceAll(',', ''));
      return Number.isNaN(n) ? { error: { kind: 'parse', message: `「${text}」不是數字` } } : { value: n };
    },
    format: (n) => (n === null ? '' : String(n)),
  });
}
```

這三份通過 `ngc` 編譯。有一個型別問題值得記：第一次若沒有標註泛型，`transformedValue(this.value, { parse: (text) => … })` 的 `text` 被推成 `unknown`，編譯報 `TS18046: 'text' is of type 'unknown'`，因為 `TRaw` 沒有任何推導來源。解法是明確寫 `transformedValue<number | null, string>(...)`。

**解析**

- `parse` 回傳的結果有兩個可選成員：`value` 有值才更新模型，沒有就保持原樣；`error` 是解析錯誤。型別上兩者都是選擇性的，`value` 的註解寫明「省略時不更新模型」。照這個語意，使用者打 `abc` 時模型保持上一個合法值，欄位出現一筆 `kind: 'parse'` 的錯誤；畫面上的原始文字是否如預期保留給使用者修改，以瀏覽器為準。
- 解析錯誤在欄位的 `errors()` 裡與其他驗證錯誤並列，所以前面的錯誤顯示模板不用改。
- `touch` 輸出是契約的一部分：官方註解特別強調要在 `blur` 時發出（不是 `focus`），因為 `debounce('blur')` 這類依賴 touched 的規則靠它運作。自訂控制項忘了發出 `touch`，欄位就永遠不會變成 touched，「`touched() && invalid()` 才顯示錯誤」的模板會永遠不顯示錯誤，這是自訂控制項最常見的坑。
- 如果你手上有既有的 `ControlValueAccessor` 元件（第三方元件庫），`FormField` 的說明列出三種可以綁的控制項：原生 input 與 textarea、實作 `FormValueControl`／`FormCheckboxControl` 的元件、以及提供 `ControlValueAccessor` 的元件，並註明第三種「只應該用於向後相容」。新寫的元件用契約，不要再寫 CVA。

# Reactive Forms 作為替代

同一張登入表單改用 Reactive Forms，差別會落在「資料存在哪裡」與「狀態怎麼讀」。動態列（`FormArray`）是它真正擅長的地方；若專案已有大批 Reactive 表單，不必一次搬完，可以依畫面漸進改到 Signal Forms。

## 同一張登入表單

Reactive Forms 把資料放進 `FormControl`／`FormGroup`，驗證器是掛在控制項上的函式陣列。用 `NonNullableFormBuilder` 讓值型別是 `string` 而不是 `string | null`：

```ts login/login-reactive.ts
// login/login-reactive.ts —— Reactive Forms 版登入（作對照用）
import { Component, inject } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { AuthSession } from '../auth/auth-session';

@Component({
  selector: 'app-login-reactive',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
      <input type="email" formControlName="email" />
      @if (loginForm.controls.email.touched && loginForm.controls.email.invalid) {
        @if (loginForm.controls.email.hasError('required')) {
          <p>請輸入 Email</p>
        }
        @if (loginForm.controls.email.hasError('email')) {
          <p>Email 格式不正確</p>
        }
      }
      <input type="password" formControlName="password" />
      @if (loginForm.controls.password.touched && loginForm.controls.password.invalid) {
        @if (loginForm.controls.password.hasError('required')) {
          <p>請輸入密碼</p>
        }
        @if (loginForm.controls.password.hasError('minlength')) {
          <p>密碼至少 8 個字元</p>
        }
      }
      <button type="submit">登入</button>
    </form>
  `,
})
export class LoginReactive {
  private readonly auth = inject(AuthSession);

  protected readonly loginForm = inject(NonNullableFormBuilder).group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  async onSubmit() {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched(); // 自己負責「送出時顯示全部錯誤」
      return;
    }
    const { email, password } = this.loginForm.getRawValue();
    await this.auth.signIn(email, password);
  }
}
```

對照 Signal Forms 版，差異集中在五處：

- **驗證與訊息的位置**：Reactive 的驗證器掛在控制項上，錯誤訊息通常寫在模板裡，用 `hasError('minlength')` 這類字串 key 對應（注意 Reactive 的鍵是小寫的 `minlength`，Signal Forms 的 `kind` 是駝峰的 `minLength`，搬遷時要逐一改）；Signal Forms 把規則和訊息放在同一個 schema。
- **送出時顯示錯誤**：Reactive 要自己 `markAllAsTouched()`；Signal Forms 的 `submit()` 內建這一步。
- **型別**：Reactive 靠 typed forms（`NonNullableFormBuilder` 或明確的 `FormControl<string>`）；Signal Forms 直接從模型推導，存取不存在的欄位會在編譯時報錯（上一章驗證過）。
- **資料位置**：Reactive 取值是 `getRawValue()`（或會略過停用欄位的 `value`）；Signal Forms 取值是模型 signal 本身，值天然是 signal，可以直接進 `computed`。
- **伺服器錯誤與送出狀態**：Reactive 沒有內建的位置，通常自己加 `submitting`、`serverError` signal 或用 `setErrors()` 把錯誤塞進控制項；Signal Forms 有固定的 `submission` 流程。

## 動態表單：FormArray

同一張建單表單，Reactive 版用 `FormArray` 專門管理數量不定的控制項，並提供 `push`、`removeAt`：

```ts orders/new-order-reactive.ts
// orders/new-order-reactive.ts —— Reactive Forms：品項數量不固定的建單表單
import { Component, inject } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-new-order-reactive',
  imports: [ReactiveFormsModule],
  templateUrl: './new-order-reactive.html',
})
export class NewOrderReactive {
  private readonly fb = inject(NonNullableFormBuilder);

  protected readonly orderForm = this.fb.group({
    customer: ['', Validators.required],
    items: this.fb.array([this.newLine()]), // 至少一列
  });

  protected get items() {
    return this.orderForm.controls.items;
  }

  private newLine() {
    return this.fb.group({
      sku: ['', Validators.required],
      qty: [1, [Validators.required, Validators.min(1)]],
    });
  }

  addLine() {
    this.items.push(this.newLine());
  }

  removeLine(index: number) {
    this.items.removeAt(index);
  }

  submit() {
    if (this.orderForm.invalid) return this.orderForm.markAllAsTouched();
    const value = this.orderForm.getRawValue(); // { customer, items: [{ sku, qty }, ...] }
    console.log(value.items[0]?.qty);
    return;
  }
}
```

```html orders/new-order-reactive.html
<form [formGroup]="orderForm" (ngSubmit)="submit()">
  <input formControlName="customer" placeholder="客戶名稱" />
  <div formArrayName="items">
    @for (line of items.controls; track line; let i = $index) {
      <div [formGroupName]="i">
        <input formControlName="sku" placeholder="SKU" />
        <input type="number" formControlName="qty" />
        <button type="button" (click)="removeLine(i)">移除</button>
      </div>
    }
  </div>
  <button type="button" (click)="addLine()">新增品項</button>
  <button type="submit">建立訂單</button>
</form>
```

這兩份的 `items` 型別是 `FormArray<FormGroup<{ sku: FormControl<string>; qty: FormControl<number> }>>`，所以 `getRawValue()` 回傳的 `items` 元素有確切型別；在 `submit()` 裡讀 `value.items[0]?.qty` 也通過型別檢查。兩個版本放在一起看，真正的差別是：

- **新增與移除**：Reactive 是對 `FormArray` 呼叫 `push`／`removeAt`，狀態（touched、dirty、錯誤）跟著控制項物件走，移除第一列時，第二列的控制項物件原封不動，**身分穩定**；Signal Forms 是更新模型陣列，欄位路徑由陣列位置決定。需要「每一列各自保有一份非模型的狀態」時，Reactive 的物件身分比較省事。
- **驗證**：Reactive 每次 `newLine()` 都要重新附上驗證器；Signal Forms 用 `applyEach` 一次宣告，新列自動有規則。
- **模板**：Reactive 要多寫 `formArrayName`、`[formGroupName]="i"`；Signal Forms 的 `line.sku` 直接綁。
- **樣板量**：兩者的行數相近，真正的差別在於「資料在哪」：Reactive 版的資料在 `orderForm` 裡，要送出得 `getRawValue()`；Signal Forms 版的資料就是 `model`，不需要拼裝。

官方指南另外提醒一點：在不依賴 Zone.js 的應用程式裡，直接改 Reactive 表單的結構（例如 `FormArray.push()`）**不會自動排程變更偵測**；如果模板依賴 `items.controls` 這類結構變化，要自己讓元件知道要重新檢查，例如把表單的 Observable 接到 `ChangeDetectorRef.markForCheck()`。這是官方指南的說法；它指出的是 Reactive Forms 在 signal-first 應用裡的一個摩擦點：它的變更通知基於 Observable 與 zone，而不是 signal。

## Reactive 的強項：Observable 驅動的欄位聯動

Reactive Forms 還有幾個場景至今是它最順手的：

- 欄位聯動靠 `valueChanges`：使用者在 Email 欄停止輸入 300 毫秒後才去做某件事。`valueChanges` 本身就是 Observable，直接接 `debounceTime`、`distinctUntilChanged`、`switchMap`。
- `updateOn`：建立控制項時指定 `updateOn: 'blur'` 或 `'submit'`，讓值只在離開欄位或送出時才更新，是 Reactive 的內建選項（Signal Forms 對應的是 `debounce('blur')`）。
- `FormRecord`、動態加減的控制項、`disable()`／`enable()` 的程式化操作，以及一大批專為 `FormControl` 寫的元件庫與驗證器工廠。

```ts login/login-reactive-changes.ts
// login/login-reactive-changes.ts —— 片段：valueChanges 串 RxJS 運算子
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged } from 'rxjs';

constructor() {
  this.loginForm.controls.email.valueChanges
    .pipe(debounceTime(300), distinctUntilChanged(), takeUntilDestroyed())
    .subscribe((value) => console.log('Email 輸入穩定後才檢查', value));
}
```

這個片段放在 `LoginReactive` 的建構子裡。`debounceTime`、`distinctUntilChanged` 的運作與取捨見 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}；`takeUntilDestroyed()` 為什麼必須在注入環境（建構子）呼叫、元件銷毀時怎麼自動退訂，見 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。同樣的需求在 Signal Forms 裡，如果只是「停手之後才檢查」，用 `debounce` 規則就夠；如果是需要 `switchMap` 取消前一次請求這類串流邏輯，才是 Reactive Forms 加 RxJS 的主場。

## 漸進遷移：compatForm 與 SignalFormControl

不需要一次重寫。官方遷移指南提供兩條互補的路，都從 `@angular/forms/signals/compat` 匯入。

**由上而下：**`compatForm`。 一份 Signal Form 內嵌既有的 `FormControl` 或 `FormGroup`。用在「新的外層表單，裡面有一塊舊的共用元件（例如地址區塊）」：

```ts orders/compat-use.ts
// orders/compat-use.ts —— Signal Form 裡保留既有的 Reactive 地址群組
import { Component, signal } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
import { FormField, required } from '@angular/forms/signals';
import { compatForm } from '@angular/forms/signals/compat';

@Component({
  selector: 'app-compat-use',
  imports: [FormField, ReactiveFormsModule],
  template: `
    <input [formField]="checkoutForm.customerName" />
    <div [formGroup]="addressGroup">
      <input formControlName="street" />
      <input formControlName="city" />
    </div>
  `,
})
export class CompatUse {
  protected readonly addressGroup = new FormGroup({
    street: new FormControl('', Validators.required),
    city: new FormControl('', Validators.required),
  });
  private readonly model = signal({ customerName: '', shippingAddress: this.addressGroup });
  protected readonly checkoutForm = compatForm(this.model, (path) => required(path.customerName));
}
```

**由下而上：**`SignalFormControl`。 反過來，一個以 Signal Forms 規則驅動的控制項，可以放進既有的 `FormGroup`，並把狀態（有效、touched、dirty）往上傳遞。用在「大的舊表單，我想先把其中一個欄位換成新機制」：

```ts orders/bottom-up.ts
// orders/bottom-up.ts —— 舊的 FormGroup 裡放一個 Signal Forms 規則驅動的控制項
import { Component } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
import { FormField, minLength, required } from '@angular/forms/signals';
import { SignalFormControl } from '@angular/forms/signals/compat';

@Component({
  selector: 'app-bottom-up',
  imports: [FormField, ReactiveFormsModule],
  template: `
    <form [formGroup]="profileForm">
      <input [formField]="displayName.fieldTree" />
      <input formControlName="phone" />
    </form>
  `,
})
export class BottomUp {
  protected readonly displayName = new SignalFormControl('', (p) => {
    required(p, { message: '請輸入顯示名稱' });
    minLength(p, 2);
  });
  protected readonly profileForm = new FormGroup({
    displayName: this.displayName,
    phone: new FormControl('', Validators.required),
  });
}
```

幾個搬遷時會用到的細節，都來自 22.2.7 的型別宣告：

- 內嵌的舊控制項，在欄位樹裡是一個分支，裡面的欄位用原本的 `formControlName`／`[formControl]` 綁定；`SignalFormControl` 暴露 `fieldTree`，模板用 `[formField]="displayName.fieldTree"` 綁。**同一個 input 不能同時用兩套綁定**：`[formField]` 屬於 Signal Forms，`formControlName`／`[formControl]` 屬於 Reactive Forms。
- 既有驗證器產生的錯誤會變成 `CompatValidationError`：它有 `kind`、`control`、`fieldTree`，但**沒有** `message`，原驗證器回傳的物件放在 `context` 屬性。顯示這類錯誤時要自己從 `context` 取內容；這是搬遷期間最常見的「訊息顯示空白」的原因。
- `extractValue(欄位樹)` 把欄位樹遞迴展開成原始值（內嵌的 `FormControl` 會被換成它的值），還可以傳 `{ dirty, touched, enabled }` 過濾條件，只取符合狀態的欄位：送出「只送有改過的欄位」的 PATCH 請求時很好用。
- 想在搬遷期間保留 Reactive Forms 的 `ng-invalid`、`ng-touched` 等 class（既有 CSS 依賴它們），不必逐一改樣式：`provideSignalFormsConfig({ classes: NG_STATUS_CLASSES })`，`NG_STATUS_CLASSES` 也從 compat 入口匯出，這個寫法通過 `ngc` 型別檢查。

建議的搬遷順序：新表單一律 Signal Forms；舊表單沒有需求就不碰；要動的舊表單，先用 `SignalFormControl` 替換「規則最麻煩的一個欄位」，或用 `compatForm` 把整張表單的外殼換成 Signal Form，而保留「搬不動的內嵌塊」。最後才把內嵌塊逐一換掉，並一路保持 `NG_STATUS_CLASSES`，讓樣式不用同時改。

## Template-driven Forms：只留一句

Template-driven Forms（`ngModel`）把資料放在元件屬性、驗證寫在模板屬性（`required`、`minlength`），型別支援最少。它在極簡單的表單（一個搜尋框、單欄位訂閱）仍然有意義，但與其新寫 `ngModel`，不如用只有一兩個欄位的 Signal Form：同樣短，型別好得多。

# 怎麼選

新表單預設走 Signal Forms；既有 Reactive 表單可以留著，動態列多的畫面也不必硬搬。Signal Forms 不依賴瀏覽器原生驗證泡泡，也不會自動把伺服器錯誤映回欄位——那些要你自己接。若決定遷移，一次只改一張表單，避免同時動路由與 HTTP。

## 決策條件

決策順序是：先看有沒有既有 Reactive Forms 程式碼或只支援 `FormControl` 的元件庫，有就沿用；沒有再看狀態是否以 signal 為主，是就用 Signal Forms，遇到複雜 RxJS 邏輯再局部用 `SignalFormControl` 或 `compatForm`。條件如下：

選 Signal Forms 的條件：

- 新寫的表單，專案的狀態管理已經是 signal 為主（OrderDesk 的 `AuthSession`、`OrderList` 都是）。
- 想讓型別由資料模型一次推導，不想另外維護一份控制項型別。
- 想把規則與訊息集中在一個 schema，並使用內建的送出流程（touched、gating、伺服器錯誤回填、並行防護）。
- 規則之間有跨欄位依賴：Signal Forms 的規則是響應式的，被讀取的欄位一變就重算，比 `valueChanges` 訂閱簡單。

選 Reactive Forms 的條件：

- 既有程式碼庫已是 Reactive Forms，沒有重寫的預算；或使用的元件庫仍只提供 `ControlValueAccessor`／`FormControl` 整合（採用前請先到該元件庫的文件確認是否已支援 `[formField]`）。
- 表單邏輯重度依賴 Observable：例如用 `valueChanges` 串 `debounceTime`、`switchMap` 做欄位聯動。
- 需要對表單結構做細粒度的程式化操作，且團隊已熟悉 `FormArray`／`FormRecord` 的模式；每個控制項物件需要穩定身分（例如每列各自維護展開狀態）。
- 需要 `updateOn: 'submit'` 這類 Reactive 內建的更新時機（也可以用 `debounce('blur')` 近似，但語意不完全相同）。

Template-driven Forms 只在極簡單的表單有意義，見上一章最後一節。

## 不要期待什麼

- **不要期待它沿用瀏覽器原生驗證**：`:invalid`、`validity`、`validationMessage` 都不是觀察途徑，樣式要依欄位狀態 signal 綁，或用 `provideSignalFormsConfig` 的 `classes`。
- 不要期待框架自動處理 `aria-invalid`：22.2.7 的 `@angular/forms` 發佈程式檔（`fesm2022/*.mjs`）裡搜不到 `aria`，所以無障礙屬性要自己綁（上一章的欄位區塊範例已經示範）。
- **不要期待所有控制項都已經開箱即用**：文字輸入、checkbox 與自訂控制項可直接用；`<select multiple>`、日期選擇器等較特殊的原生控制項，採用前請先查官方指南的支援清單，不支援的就走自訂控制項（`FormValueControl`）。
- **不要期待 Signal Forms 自動處理伺服器錯誤的呈現**：`submit()` 只是把你回傳的錯誤送到對應欄位；怎麼顯示、要不要用 `role="alert"` 仍是你的模板責任。
- **不要期待兩套系統可以隨意疊加**：同一欄位只能選一個綁定指令，混用要走 `compatForm` 或 `SignalFormControl` 這兩條官方路線。
- **不要期待送出時的重複請求防護能取代伺服器端的冪等設計**：`submit()` 擋的是同一個前端表單物件的並行觸發，不是使用者開兩個分頁，也不是網路重送。
- 不要期待 `dirty()` 會因為值改回原樣而消失：它是「使用者操作過」的標記，要歸零就 `reset()`。
- 不要期待 schema 函式裡能寫「讀值再分支」的 `if`：它只在建立時執行一次；依值變化的行為用規則的 `when`、`hidden`、`applyWhen`。

一句話收斂：新表單從 Signal Forms 開始；已經在 Reactive Forms 裡跑得好好的，不為了追新而重寫；兩者要並存時用 `compatForm` 或 `SignalFormControl`，不要自己想辦法把控制項塞進 signal。

## 表單的測試與無障礙在哪一篇

表單邏輯（規則、`submit()`、`reset()`）不需要 DOM 就能測：本篇「驗證」與「送出」兩章的所有輸出，都是在注入環境裡直接建 `form()`、改值、讀欄位狀態得來的，這正是 `TestBed.runInInjectionContext` 的用途；測試的寫法、`HttpTestingController` 搭配 `submit()` 的測法，放在 {% post_link angular-22-production 專業實務 %} 的測試章。標籤、錯誤宣告、焦點管理這些無障礙議題，同樣在該篇的無障礙章。

# 瀏覽器支援

Signal Forms 的規則在 Angular 執行階段內運作，**刻意不依賴**瀏覽器的 constraint validation（`checkValidity`、`:invalid`、原生驗證泡泡）；`FormRoot` 還會替 `<form>` 加上 `novalidate`，把原生驗證關掉。所以它的支援度由 Angular 22 本身決定，不需要為驗證邏輯查 caniuse。下面的資料只對「你自己額外用到原生表單驗證 API」時有意義，例如在 Signal Forms 之外的簡單原生表單。

{% caniuse form-validation %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/HTML/Constraint_validation %}
HTML 表單的限制驗證（constraint validation）：瀏覽器在送出表單前，依元素的屬性檢查使用者輸入是否合乎規則。
{% endblockquote %}

# 專有名詞中英對照

## 表單系統概觀

- 表單模型（form model）
- 欄位樹（FieldTree）
- 欄位狀態（field state）
- 響應式表單（Reactive Forms）
- 範本驅動表單（Template-driven Forms）
- 型別化表單（typed forms）
- 非空值表單建構器（NonNullableFormBuilder）

## 欄位狀態與綁定

- 已觸碰（touched）
- 已修改（dirty）
- 等待中（pending）
- 有效（valid）與無效（invalid）
- 欄位綁定指令（FormField）
- 狀態樣式設定（provideSignalFormsConfig）
- 受控值（controlValue）

## 驗證

- 驗證規則（validation rule）
- 綱要函式（schema function）
- 路徑樹（schema path tree）
- 錯誤種類（error kind）
- 條件式規則（conditional rule）
- 自訂驗證（custom validation）
- 跨欄位驗證（cross-field validation）
- 可重用綱要（schema）
- 條件套用（applyWhen）
- 非同步驗證（async validation）
- 防抖動（debounce）
- 標準綱要（Standard Schema）
- 原生驗證（native constraint validation）
- 錯誤摘要（error summary）

## 送出

- 送出流程（submission）
- 表單根指令（FormRoot）
- 送出動作（action）
- 送出中（submitting）
- 忽略驗證器（ignoreValidators）
- 伺服器錯誤（server error）
- 重設（reset）
- 未存變更（unsaved changes）

## 陣列、自訂控制項與遷移

- 逐項套用（applyEach）
- 表單陣列（FormArray）
- 表單控制項契約（FormValueControl）
- 值轉換（transformedValue）
- 控制值存取器（ControlValueAccessor）
- 相容層表單（compatForm）
- 以訊號為底的表單控制項（SignalFormControl）
- 相容驗證錯誤（CompatValidationError）
- 漸進遷移（incremental migration）
