---
title: 'RxJS 7.8.2 高階映射：switchMap、mergeMap、concatMap 與 exhaustMap'
categories:
  - 前端
  - Angular
tag:
  - RxJS
  - Angular
date: 2027-02-25 12:00:00
updated: 2027-02-25 12:00:00
---

![](assets/images/banner/angular.png)

RxJS 7.8.2 系列的高階映射篇：OrderDesk 的搜尋框、下單按鈕、批次下載發票與連續改單，四個畫面都是「外層又來了一個值，但上一個內層 Observable 還沒做完」，差別只在你要怎麼處理它。閱讀順序：巢狀 subscribe 為什麼壞 → 高階 Observable 與 marble 圖怎麼讀 → switchMap（搜尋）→ exhaustMap（下單）→ mergeMap（批次並行）→ concatMap（循序寫入）→ 共通陷阱 → 怎麼選 → 版本與名詞。

<!-- more -->

本系列的起點是 {% post_link rxjs-7-foundations RxJS 7.8.2 基礎 %}（Observable、`pipe`、訂閱與退訂），這篇預設你已經會 `map`、`filter`、`catchError`（見 {% post_link rxjs-7-operators RxJS 7.8.2 運算子 %}）。Angular 這邊，{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 刻意把「訂閱兩次送兩次請求」與「取消」留到這裡，本篇就是那個落點。後面接 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}（`combineLatest`、`forkJoin`、`debounceTime`），再後面是 {% post_link rxjs-7-subjects-share RxJS 7.8.2 多播 %} 與 {% post_link rxjs-7-angular RxJS 7.8.2 Angular 應用 %}。領域模型沿用 TypeScript 7 與 Angular 22 系列的 OrderDesk。

{% note info %}
**範例的跑法**
本篇鎖定 RxJS 7.8.2。`sim.ts` 與其後示範檔只依賴 `rxjs`，可存成同名檔用 `tsx` 或 `ts-node` 直接跑；毫秒數依時序標註，實跑會有幾 ms 誤差，但**先後順序**不變。標了 Angular 的區塊假設 Angular 22 的 standalone 元件與 `inject()`。行為對照 [rxjs.dev](https://rxjs.dev/guide/higher-order-observables) 的高階 Observable 指南與各運算子頁，以及 Angular `HttpClient` 文件裡關於取消的說明。
{% endnote %}

{% note info %}
**本篇會反覆用到的三個問題**
外層新值抵達、內層還沒做完時，你只要問三件事就能選對運算子：（1）舊內層的結果還有價值嗎？（2）新值可以丟掉嗎？（3）如果都不能丟，順序要不要保證？這三題會貫穿搜尋、下單、批次、循序寫入四個場景，最後一章再收成決策清單。
{% endnote %}

# 為什麼需要高階映射

OrderDesk 有哪四種「上一件事還沒做完，下一件事又來了」的情境，為什麼最直覺的巢狀 `subscribe` 一個都處理不好，以及 `switchMap` 這一家子到底是在「攤平」什麼。

## OrderDesk 的四個時間問題

OrderDesk 是電商後台：客服在櫃檯查單、下單、匯出發票、連續改欄位。這四個畫面乍看互不相干，骨架卻一模一樣——外層是「事件」（鍵入、點擊、勾選、編輯），內層是「一次非同步工作」（一個 HTTP 請求）。

- 訂單搜尋框：每打一個字就查一次。快速打 `la`、`lat`、`latte` 三次，只有最後一次的結果有意義；舊請求回來若還能改畫面，就是過期資料。
- 下單按鈕：客服手滑連點三下，或鍵盤按住 Enter。伺服器端若沒有冪等鍵，三次點擊就是三張訂單。
- 批次下載發票：選 40 張訂單匯出 PDF。每張都要下載，但不能同時開 40 條連線，也不該因為其中一張失敗就整批消失。
- 連續改單：客服先改數量、再加備註、再標記已出貨。三個 PATCH 必須照順序到伺服器，否則最後狀態會是亂序覆蓋的結果。

四個情境的問題都是同一句：外層新值來時，進行中的內層怎麼辦？取消它、丟掉新值、並行跑、還是排隊——這就是 `switchMap`、`exhaustMap`、`mergeMap`、`concatMap` 的全部差別。

{% mermaid graph TB %}
A["OrderDesk 外層事件"] --> B{"內層還在跑時<br/>新值怎麼辦？"}
B --> C["搜尋關鍵字<br/>只要最新"]
B --> D["下單按鈕<br/>忙就忽略"]
B --> E["批次發票<br/>全部要、可並行"]
B --> F["連續 PATCH<br/>全部要、要順序"]
C --> G["switchMap"]
D --> H["exhaustMap"]
E --> I["mergeMap + concurrent"]
F --> J["concatMap"]
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class G,H,I,J pick
{% endmermaid %}

## 錯：巢狀 subscribe 的完整壞法

沒學過高階映射時，搜尋框第一版通常長這樣。下面這份刻意寫成「看起來能跑」的 Angular 元件，好對照後面正確版缺了什麼：

```ts order-search-nested.wrong.ts
// order-search-nested.wrong.ts —— 錯：在 subscribe 裡再 subscribe
import { Component, OnInit, inject } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { Order } from './order';
import { OrderService } from './order.service';

@Component({
  selector: 'app-order-search-nested',
  imports: [ReactiveFormsModule],
  template: `
    <input [formControl]="keyword" placeholder="搜尋訂單" />
    <ul>
      @for (o of results; track o.id) {
        <li>{{ o.id }}·{{ o.status }}</li>
      }
    </ul>
  `,
})
export class OrderSearchNestedWrong implements OnInit {
  private orders = inject(OrderService);
  keyword = new FormControl('', { nonNullable: true });
  results: Order[] = [];

  ngOnInit() {
    // 外層：每次鍵入；內層：每次搜尋。兩邊都沒有退訂策略
    this.keyword.valueChanges.subscribe((q) => {
      this.orders.search(q).subscribe((list) => {
        this.results = list; // 直接塞欄位；誰最後回來誰贏
      });
    });
  }
}
```

三個問題一次到位，而且每一個都會在真實 OrderDesk 上線後被客服回報：

- **沒有取消。** `la` 的請求慢、`latte` 的請求快，兩個都會回來；後回來的蓋掉先回來的，畫面可能停在過期結果。這叫競態條件（race condition）：完成順序影響最終狀態。
- **內層訂閱沒人管。** 元件銷毀後外層若還活著（或內層已送出），回應回來仍會寫入已銷毀元件的欄位；每打一個字就多一個沒人追蹤的訂閱。
- **錯誤無處安放。** 內層的錯誤不會傳到外層的 `subscribe`；外層一旦出錯（或你把 `catchError` 放錯位置），整個搜尋框就永遠死掉，之後再打字也沒反應。

勉強修法通常是「自己記一個請求序號」或「自己存 `Subscription` 再 `unsubscribe`」：

```ts order-search-seq.bad.ts
// order-search-seq.bad.ts —— 勉強：用序號擋過期回應，但仍是巢狀訂閱
let seq = 0;
keyword.valueChanges.subscribe((q) => {
  const my = ++seq;
  orders.search(q).subscribe((list) => {
    if (my === seq) results = list; // 只接受最新序號
  });
});
```

**解析**

- 序號擋得住「過期結果寫入畫面」，但擋不住「舊請求還在伺服器跑」：客戶端只是不採用回應，請求已經出門。
- 內層訂閱仍然沒人退訂；元件銷毀時 `seq` 還在遞增也沒有意義，因為沒有 teardown 去中止 `HttpClient`。
- 正確做法不是自己發明序號，而是把「訂閱內層」收進 pipe，讓外層的退訂自動連帶退掉內層，並且明確規定新值來時舊內層的命運。

## 高階 Observable 與攤平

先看只用 `map`、回傳 Observable 會怎樣：

```ts higher-order.ts
// higher-order.ts —— map 回傳 Observable 得到的是「流的流」
import { map, of } from 'rxjs';

const keyword$ = of('la', 'lat');

// map 的回呼回傳 Observable：得到的是 Observable 的 Observable
const nested$ = keyword$.pipe(map((q) => of(`搜尋 ${q} 的結果`)));
// 型別：Observable<Observable<string>>

nested$.subscribe((inner) => {
  // 這裡拿到的是內層流本身，不是字串
  console.log('收到一條內層', inner);
  inner.subscribe((text) => console.log(text));
});
```

```text
收到一條內層 Observable { … }
搜尋 la 的結果
收到一條內層 Observable { … }
搜尋 lat 的結果
```

`Observable<Observable<string>>` 稱為高階 Observable（higher-order Observable）：外層每發一個值，那個值本身又是一條會發值的流。訂閱 `nested$` 拿到的是一條條「內層流」，不是你要的字串。要的是把內層的值接出來、接成單一條 `Observable<string>`，這個動作叫攤平（flatten）。

攤平的難處在時間：內層可以很慢、可以不只發一個值，所以必須規定「同時有好幾條內層在跑時，結果怎麼交錯」。RxJS 給了四個答案，同時也提供對應的 `xxxAll` 版本；兩者的關係是 `map(fn)` 接 `xxxAll()` 等於 `xxxMap(fn)`：

- `switchMap` ＝ `map` ＋ `switchAll`：新內層來就退訂舊的。
- `exhaustMap` ＝ `map` ＋ `exhaustAll`：舊的還在跑，新的外層值直接丟掉。
- `mergeMap` ＝ `map` ＋ `mergeAll`：全部同時跑，誰先到誰先出（可加並行上限）。
- `concatMap` ＝ `map` ＋ `concatAll`：一個跑完才跑下一個，嚴格排隊。

{% mermaid graph LR %}
A["外層新值抵達<br/>內層還在跑"] --> B{"舊內層還有價值嗎？"}
B -- "沒有，只要最新" --> C["switchMap<br/>退訂舊的"]
B -- "有" --> D{"新值可以丟嗎？"}
D -- "可以，忙就忽略" --> E["exhaustMap<br/>丟掉新值"]
D -- "不行" --> F{"順序要保證嗎？"}
F -- "要" --> G["concatMap<br/>排隊"]
F -- "不用" --> H["mergeMap<br/>並行"]
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class C,E,G,H pick
{% endmermaid %}

官方指南把這組運算子統稱為 flattening operators（攤平運算子）；文件入口見 [Higher-order Observables](https://rxjs.dev/guide/higher-order-observables)。本篇後面不會再抽象講「高階」，而是用 OrderDesk 的四個畫面把每一個攤平策略跑一遍。

## 閱讀 marble 圖

marble diagram（彈珠圖）是 RxJS 文件表達時間的方式：一條橫線是一條流，往右是時間。本篇用 ASCII 畫，每格預設代表 50 ms（時間運算子章會改成 1 ms 一格），並約定：

- `-`：一格時間過去，沒有事件。
- `a`、`b`、`A` 等字母：一個值（小寫是外層的值，大寫是內層的結果）。
- `|`：正常完成（complete）。
- `#`：錯誤（error）。
- `!`：被退訂（unsubscribe）；這是 `TestScheduler` 的退訂標記，本篇借來表示「被取消」。
- `(A|)`：括號內的事件發生在同一格，這裡是「發出 A 並同時完成」。
- `^`：訂閱起點（測試裡才會用到）。

每條內層流畫在它被訂閱的那一格，所以你可以直接沿著欄位往下看，哪幾條同時活著。讀 marble 時先找「外層發值的那一格」，再往下看那一格啟動了哪條內層；`switchMap` 的 `!` 一定落在「下一個外層值」的同一格。

```text
# 本篇 marble 的共同圖例（frame 以 50 ms 為一格）
frame      0123456789
outer      a-b--(c|)     外層在 0、100、250 ms 發 a、b、c 後完成
inner a    ----(A|)      a 對應的內層在 200 ms 完成
```

## 模擬用的工具函式

為了不用真的開伺服器也能看到時序，先寫三個小工具。`at` 在指定毫秒送出指定的值（扮演外層事件），`call` 扮演一次 API 呼叫並且會在被退訂時印出取消，`log` 印出相對毫秒。後面所有純 RxJS 示範都 `import` 這份檔。

```ts sim.ts
// sim.ts —— OrderDesk 時序模擬：外層事件、內層請求、相對時間 log
import { Observable, map, merge, timer } from 'rxjs';

const t0 = Date.now();

/** 印出「相對毫秒＋訊息」 */
export const log = (msg: string) =>
console.log(`${String(Date.now() - t0).padStart(5)}ms  ${msg}`);

/** 在指定毫秒送出指定值，全部送完後 complete，扮演外層事件 */
export const at = <T>(...pairs: [ms: number, value: T][]) =>
merge(...pairs.map(([ms, v]) => timer(ms).pipe(map(() => v))));

/**
* 模擬一次 API 呼叫：ms 後回傳 label；被退訂時印出「取消」。
* 回傳 cold Observable：每次訂閱才送出一次「請求」，行為對齊 HttpClient.get()。
*/
export const call = (label: string, ms: number) =>
new Observable<string>((sub) => {
  let done = false;
  log(`→ 送出 ${label}`);
  const id = setTimeout(() => {
    done = true;
    log(`← 回來 ${label}`);
    sub.next(label);
    sub.complete();
  }, ms);
  // teardown：被退訂時清掉計時器（等同 HttpClient 取消請求）
  return () => {
    clearTimeout(id);
    if (!done) log(`✕ 取消 ${label}`);
  };
});
```

**解析**

- `call` 的 teardown 回傳函式，是 Observable 合約裡「退訂時清理」的位置；`switchMap` 退訂舊內層時，就是跑這一段。
- `at` 用多個 `timer` 合成外層事件，完成後會 `complete`；真實的 `valueChanges` 永不完成，後面示範若要貼近 UI，會再 `merge(..., NEVER)`。
- 下一篇 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %} 會沿用這三個函式，不再重貼。

## 領域型別與 OrderService

後面 Angular 元件會共用這份領域模型與 service。先放在這裡，各章只寫差異：

```ts order.ts
// order.ts —— 與 angular-22-http 的 order-model 對齊（本篇用到的精簡版）
export type OrderStatus = 'draft' | 'placed' | 'shipped' | 'cancelled';

export type Order = {
  id: string;
  status: OrderStatus;
  items: { sku: string; name?: string; price?: number; qty: number }[];
  note?: string;
};

export type OrderDraft = { items: { sku: string; qty: number }[] };

export type PlaceResult =
| { ok: true; order: Order }
| { ok: false; message: string };
```

```ts order.service.ts
// order.service.ts —— 搜尋／下單／改單／發票；每個方法回傳 cold Observable
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { Order, OrderDraft } from './order';

@Injectable({ providedIn: 'root' })
export class OrderService {
  private http = inject(HttpClient);

  search = (q: string): Observable<Order[]> =>
  this.http.get<Order[]>('/api/orders', { params: { q } });

  place = (draft: OrderDraft): Observable<Order> =>
  this.http.post<Order>('/api/orders', draft);

  patch = (id: string, change: Partial<Order>): Observable<Order> =>
  this.http.patch<Order>(`/api/orders/${id}`, change);

  invoice = (id: string): Observable<Blob> =>
  this.http.get(`/api/orders/${id}/invoice.pdf`, { responseType: 'blob' });
}
```

# switchMap：只要最新的

搜尋框為什麼要在「新字元來了」時取消舊請求，`switchMap` 的取消到底發生在哪一刻，它和「自己寫序號」差在哪，以及為什麼它不能拿來做寫入。

## 觀念：新值作廢舊工作

`switchMap` 的語意可以收成一句話：外層每來一個值，就**退訂目前的內層**（若有），再訂閱新的內層；輸出只會來自「目前這條」內層。適合的共同特徵是「新的出現就讓舊的作廢」——搜尋與自動完成、依路由參數載入詳情（`/orders/A-1001` 切到 `/orders/A-1002`）、依下拉選單載入關聯資料。

它不解的問題是「少送幾個請求」：每個字元仍然會出門一次，只是舊的回應被客戶端放棄。頻率控制是下一篇 `debounceTime` 的工作；本篇先把亂序與取消講清楚。

## 錯：用 mergeMap 做搜尋

先故意用 `mergeMap`（等於「全部並行、誰先到誰先出」）重現巢狀 subscribe 的亂序問題。三次鍵入，延遲刻意設成「越早送的越慢」，模擬真實網路裡舊請求被新請求超車：

```ts search-mergemap.ts
// search-mergemap.ts —— 錯：搜尋用 mergeMap，過期結果蓋掉畫面
import { mergeMap, tap } from 'rxjs';
import { at, call, log } from './sim';

// 每個關鍵字的伺服器延遲：la 最慢、latte 最快
const latency: Record<string, number> = { la: 350, lat: 200, latte: 50 };
const search = (q: string) => call(`搜尋 ${q}`, latency[q]);

at<string>([0, 'la'], [100, 'lat'], [200, 'latte']).pipe(
  tap((q) => log(`鍵入 ${q}`)),
  mergeMap(search),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

輸出：

```text
    0ms  鍵入 la
    0ms  → 送出 搜尋 la
  100ms  鍵入 lat
  100ms  → 送出 搜尋 lat
  200ms  鍵入 latte
  200ms  → 送出 搜尋 latte
  250ms  ← 回來 搜尋 latte
  250ms  畫面顯示 搜尋 latte
  300ms  ← 回來 搜尋 lat
  300ms  畫面顯示 搜尋 lat
  350ms  ← 回來 搜尋 la
  350ms  畫面顯示 搜尋 la
```

**解析**

- 使用者最後打的是 `latte`，畫面最後卻停在 `la`：三個請求都活著，誰最後回來誰贏。
- 250 ms 那一次其實已經顯示過正確結果，卻被後到的過期回應蓋掉——這種「先對後錯」比「一直錯」更難除錯。
- marble 圖（frame 是 50 ms）：

```text
frame      01234567
outer      a-b-(c|)
inner a    -------(A|)        la 在 350 ms 回來
inner b      ----(B|)         lat 在 300 ms 回來
inner c        -(C|)          latte 在 250 ms 回來
result     -----CB(A|)        畫面依序顯示 C、B、A：最後停在過期的 A
```

## 勉強：序號過濾，但不取消

把前面的序號寫法搬進 pipe，用 `filter` 擋過期：

```ts search-seq-filter.ts
// search-seq-filter.ts —— 勉強：擋得住畫面，擋不住請求
import { filter, map, mergeMap, tap } from 'rxjs';
import { at, call, log } from './sim';

const latency: Record<string, number> = { la: 350, lat: 200, latte: 50 };
let seq = 0;

at<string>([0, 'la'], [100, 'lat'], [200, 'latte']).pipe(
  map((q) => ({ q, my: ++seq })),
  mergeMap(({ q, my }) =>
  call(`搜尋 ${q}`, latency[q]).pipe(
  tap((r) => log(`回來(${my}) ${r}`)),
  filter(() => my === seq), // 只放行最新序號
),
),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  → 送出 搜尋 la
  100ms  → 送出 搜尋 lat
  200ms  → 送出 搜尋 latte
  250ms  回來(3) 搜尋 latte
  250ms  畫面顯示 搜尋 latte
  300ms  回來(2) 搜尋 lat
  350ms  回來(1) 搜尋 la
```

**解析**

- 畫面只更新一次，結果正確；序號確實擋掉了過期寫入。
- 但三次請求都完整跑完：沒有任何「✕ 取消」。伺服器仍處理三次，頻寬與配額照樣燒。
- 元件銷毀時，這三個內層若還沒回來，仍然沒有 teardown 去 `abort`。

## 對：switchMap

只換一個運算子：

```ts search-switchmap.ts
// search-switchmap.ts —— 對：新鍵入先取消舊請求
import { switchMap, tap } from 'rxjs';
import { at, call, log } from './sim';

const latency: Record<string, number> = { la: 350, lat: 200, latte: 50 };
const search = (q: string) => call(`搜尋 ${q}`, latency[q]);

at<string>([0, 'la'], [100, 'lat'], [200, 'latte']).pipe(
  tap((q) => log(`鍵入 ${q}`)),
  switchMap(search),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  鍵入 la
    0ms  → 送出 搜尋 la
  100ms  鍵入 lat
  100ms  ✕ 取消 搜尋 la
  100ms  → 送出 搜尋 lat
  200ms  鍵入 latte
  200ms  ✕ 取消 搜尋 lat
  200ms  → 送出 搜尋 latte
  250ms  ← 回來 搜尋 latte
  250ms  畫面顯示 搜尋 latte
```

**解析**

- 畫面只顯示過一次結果，而且是對的。
- 注意第 100 ms 那兩行的順序：先「取消 la」，再「送出 lat」。這不是巧合，是機制。
- marble 圖：

```text
frame      01234567
outer      a-b-(c|)
inner a    --!                frame 2 被退訂
inner b      --!              frame 4 被退訂
inner c        -(C|)
result     -----(C|)          外層在 frame 4 完成，但要等最後一條內層做完才完成
```

## 機制：先退訂，再訂閱新的

`switchMap` 在外層每收到一個值時依序做三件事：

1. 退訂目前的內層（如果有）。
2. 呼叫你的 `project` 函式取得新的內層。
3. 訂閱新的內層。

這個順序保證了舊內層的 teardown 一定先於新內層的訂閱，所以上面輸出裡「取消」排在「送出」之前。對 `HttpClient` 來說，退訂內層就是中止請求：Angular 的後端（XHR 或 Fetch）在訂閱被取消時會呼叫 `abort`，瀏覽器端的連線就此關閉。{% post_link angular-22-http Angular 22.2.7 HTTP 入門 %} 提過 Angular 22 預設走 Fetch，取消靠的就是 `AbortController`。

完成規則也要記：攤平後的流要「外層已完成」且「目前內層已完成」才會完成。所以 marble 裡 `result` 的 `|` 落在最後一條內層結束那一格，而不是外層發完 `c` 的那一格。

{% note warning %}
**取消只保證「客戶端不再等」**
`abort` 之後瀏覽器不再處理回應，但伺服器可能已經收到、甚至已經處理完。對讀取（GET）這無妨；對寫入（POST／PATCH）就會出事：你以為取消了，其實訂單已經建立。所以 `switchMap` 的主場是「可以重複、可以丟棄」的讀取，寫入請用後面的 `exhaustMap` 或 `concatMap`。
{% endnote %}

## Angular：搜尋框

OrderDesk 搜尋框的完整寫法如下。`FormControl.valueChanges` 當外層，`OrderService.search` 當內層，`toSignal` 負責訂閱與元件銷毀時退訂。

```ts order-search.component.ts
// order-search.component.ts —— switchMap 搜尋；catchError 放內層
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { catchError, of, switchMap } from 'rxjs';
import { Order } from './order';
import { OrderService } from './order.service';

@Component({
  selector: 'app-order-search',
  imports: [ReactiveFormsModule],
  template: `
    <input [formControl]="keyword" placeholder="搜尋訂單" />
    <ul>
      @for (o of results(); track o.id) {
        <li>{{ o.id }}·{{ o.status }}</li>
      }
    </ul>
  `,
})
export class OrderSearchComponent {
  private orders = inject(OrderService);

  keyword = new FormControl('', { nonNullable: true });

  results = toSignal(
  this.keyword.valueChanges.pipe(
  // catchError 放在內層：單次失敗只讓這一次回空陣列，外層還活著
    switchMap((q) =>
    this.orders.search(q).pipe(catchError(() => of([] as Order[]))),
  ),
  ),
  { initialValue: [] as Order[] },
  );
}
```

**解析**

- 這個版本每個鍵入都會送出請求，只是舊的會被取消；「少送幾個請求」交給下一篇的 `debounceTime`。
- `catchError` 為什麼一定要放在內層，見後面「共通陷阱」；放外層會讓一次 500 之後搜尋框永久停擺。
- `toSignal` 在元件銷毀時退訂整條 pipe，連帶退訂目前的內層 HTTP。

## 路由詳情也是 switchMap

同一個運算子，換成「路由參數變了就換資料」：

```ts order-route-detail.ts
// order-route-detail.ts —— 路由 :id 變動時取消上一張訂單的載入
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { ActivatedRoute } from '@angular/router';
import { catchError, map, of, switchMap } from 'rxjs';
import { Order } from './order';
import { OrderService } from './order.service';

@Component({
  selector: 'app-order-route-detail',
  template: `
    @if (order(); as o) {
      <h2>{{ o.id }}·{{ o.status }}</h2>
    } @else {
      <p>載入中或找不到</p>
    }
  `,
})
export class OrderRouteDetailComponent {
  private route = inject(ActivatedRoute);
  private orders = inject(OrderService);

  order = toSignal(
  this.route.paramMap.pipe(
    map((p) => p.get('id') ?? ''),
    switchMap((id) =>
    id
    ? this.orders.search(id).pipe(
    map((list) => list[0] ?? null),
    catchError(() => of(null)),
  )
    : of(null),
  ),
  ),
  { initialValue: null as Order | null },
  );
}
```

客服從 `A-1001` 點到 `A-1002` 時，上一張還沒回來的詳情請求會被取消，不會用舊訂單資料蓋新頁面——這和搜尋框是同一種「只要最新」的問題。

## 易混點：switchMap 不是 debounceTime

- `switchMap`：已經送出的舊請求，在客戶端作廢。
- `debounceTime`：根本先不要送那麼多請求。

兩者常一起出現在搜尋管線，但各解一半問題。只用 `switchMap`，伺服器仍可能收到每個字元一次查詢；只用 `debounceTime` 卻接 `mergeMap`，停手後若連打兩次 Enter，仍可能亂序。標準管線在下一篇 {% post_link rxjs-7-combination-timing RxJS 7.8.2 組合與時間 %}。


# exhaustMap：忙碌時忽略新的

下單按鈕被連點時，為什麼不是「取消舊的」也不是「全部送」，而是「舊的做完前，新的點擊都當沒發生」；以及客戶端防連點與伺服器冪等各自負責哪一層。

## 觀念：保護進行中的寫入

`exhaustMap` 的語意：若目前已有內層在跑，外層新值直接丟掉；內層完成後，下一個外層值才會被接受。適合「這件事正在做，重複觸發沒有意義」——下單、登入、儲存、重新整理按鈕。

它和 `switchMap` 方向相反：一個保護舊的、丟新的；一個丟舊的、要新的。選反了，畫面看起來就是「完全沒反應」或「一直閃」。

## 錯：用 mergeMap 下單

客服在 0、50、100 ms 連點三次，400 ms 時等結果回來後又點一次。下單需要 200 ms：

```ts place-mergemap.ts
// place-mergemap.ts —— 錯：連點三次建立三張訂單
import { mergeMap, tap } from 'rxjs';
import { at, call, log } from './sim';

at<string>([0, '點1'], [50, '點2'], [100, '點3'], [400, '點4']).pipe(
  tap((c) => log(`收到 ${c}`)),
  mergeMap((c) => call(`下單(${c})`, 200)),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  收到 點1
    0ms  → 送出 下單(點1)
   50ms  收到 點2
   50ms  → 送出 下單(點2)
  100ms  收到 點3
  100ms  → 送出 下單(點3)
  200ms  ← 回來 下單(點1)
  200ms  畫面顯示 下單(點1)
  250ms  ← 回來 下單(點2)
  250ms  畫面顯示 下單(點2)
  300ms  ← 回來 下單(點3)
  300ms  畫面顯示 下單(點3)
  400ms  收到 點4
  400ms  → 送出 下單(點4)
  600ms  ← 回來 下單(點4)
  600ms  畫面顯示 下單(點4)
```

**解析**

- 一次手滑，伺服器建立三張一模一樣的訂單，加上後來的點4 共四張。
- 這是把 `mergeMap` 當預設選項最貴的一課：寫入一旦並行，後果在資料層，不在畫面層。

## 錯：用 switchMap 下單

直覺「連點就取消舊的」看起來合理，對寫入卻是陷阱：

```ts place-switchmap.ts
// place-switchmap.ts —— 錯：取消舊下單，伺服器可能已建立
import { switchMap, tap } from 'rxjs';
import { at, call, log } from './sim';

at<string>([0, '點1'], [50, '點2'], [100, '點3']).pipe(
  tap((c) => log(`收到 ${c}`)),
  switchMap((c) => call(`下單(${c})`, 200)),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  收到 點1
    0ms  → 送出 下單(點1)
   50ms  收到 點2
   50ms  ✕ 取消 下單(點1)
   50ms  → 送出 下單(點2)
  100ms  收到 點3
  100ms  ✕ 取消 下單(點2)
  100ms  → 送出 下單(點3)
  300ms  ← 回來 下單(點3)
  300ms  畫面顯示 下單(點3)
```

**解析**

- 客戶端只看到一張訂單成功；但點1、點2 的請求可能早已抵達伺服器並寫入資料庫。
- 取消只保證「客戶端不再等」，不保證「伺服器沒做事」。寫入場景不要用 `switchMap`。

## 對：exhaustMap

```ts place-exhaustmap.ts
// place-exhaustmap.ts —— 對：忙碌期間的點擊直接丟掉
import { exhaustMap, tap } from 'rxjs';
import { at, call, log } from './sim';

at<string>([0, '點1'], [50, '點2'], [100, '點3'], [400, '點4']).pipe(
  tap((c) => log(`收到 ${c}`)),
  exhaustMap((c) => call(`下單(${c})`, 200)),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  收到 點1
    0ms  → 送出 下單(點1)
   50ms  收到 點2
  100ms  收到 點3
  200ms  ← 回來 下單(點1)
  200ms  畫面顯示 下單(點1)
  400ms  收到 點4
  400ms  → 送出 下單(點4)
  600ms  ← 回來 下單(點4)
  600ms  畫面顯示 下單(點4)
```

**解析**

- 「收到點2」「收到點3」之後沒有任何「送出」：它們在 `exhaustMap` 內部被忽略。
- 點1 完成後，內層閒下來，400 ms 的點4 才又被接受。
- marble 圖（frame 是 50 ms）：

```text
frame      0123456789012
outer      abc-----(d|)
inner a    ----(A|)           忙碌期間 b、c 被丟掉
inner d            ----(A|)   閒下來之後的 d 才被接受
result     ----A-------(A|)
```

## Angular：下單按鈕

按鈕事件用 `Subject` 轉成流，`exhaustMap` 把下單包起來。錯誤用 `catchError` 轉成 `PlaceResult` 這種「成功或失敗都是值」的結果，外層才不會死掉；`submitting` 這個 signal 同時讓模板能停用按鈕。

```ts checkout.component.ts
// checkout.component.ts —— exhaustMap 防連點；結果型別吞錯
import { Component, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { Subject, catchError, exhaustMap, finalize, map, of } from 'rxjs';
import { OrderDraft, PlaceResult } from './order';
import { OrderService } from './order.service';

@Component({
  selector: 'app-checkout',
  template: `
    <button type="button" (click)="place(draft)" [disabled]="submitting()">送出訂單</button>
    @if (result(); as r) {
      @if (r.ok) {
        <p>已建立{{ r.order.id }}</p>
      } @else {
        <p>失敗：{{ r.message }}</p>
      }
    }
  `,
})
export class CheckoutComponent {
  private orders = inject(OrderService);
  private submit$ = new Subject<OrderDraft>();

  draft: OrderDraft = { items: [{ sku: 'latte-m', qty: 2 }] };
  submitting = signal(false);
  result = signal<PlaceResult | null>(null);

  constructor() {
    this.submit$.pipe(
      exhaustMap((draft) => {
      this.submitting.set(true);
      return this.orders.place(draft).pipe(
      map((order): PlaceResult => ({ ok: true, order })),
      catchError((e) => of<PlaceResult>({ ok: false, message: e.message })),
      finalize(() => this.submitting.set(false)),
      );
    }),
      takeUntilDestroyed(), // 在建構子（注入環境）裡呼叫，元件銷毀時自動退訂外層
    ).subscribe((r) => this.result.set(r));
  }

  place = (draft: OrderDraft) => this.submit$.next(draft);
}
```

**解析**

- `[disabled]` 與 `exhaustMap` 是兩道防線，不是二選一：按鈕停用只擋得住一般點擊，擋不住鍵盤連按 Enter 或程式重送；`exhaustMap` 則在資料流層保證同時只有一筆。
- `finalize` 不論成功、失敗、被退訂都會跑，用來關 `submitting`。
- `takeUntilDestroyed` 放在 pipe 最後，確保元件銷毀時外層與內層一併收乾淨。

## 邊界：被丟掉的值不會補

`exhaustMap` 沒有緩衝：被忽略的值就是消失了。這正是下單想要的，但如果你的情境是「忙的時候來的事件之後還要處理」，要換 `concatMap`（排隊）。

另一個常見誤用是拿它做搜尋框：打字很快時，後面的字元全被丟掉，畫面會停在第一個字的結果，剛好和 `switchMap` 相反。

```ts search-exhaustmap.wrong.ts
// search-exhaustmap.wrong.ts —— 錯：搜尋用 exhaustMap，後面的字被吃掉
import { exhaustMap, tap } from 'rxjs';
import { at, call, log } from './sim';

at<string>([0, 'l'], [80, 'la'], [160, 'lat']).pipe(
  tap((q) => log(`鍵入 ${q}`)),
  exhaustMap((q) => call(`搜尋 ${q}`, 200)),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  鍵入 l
    0ms  → 送出 搜尋 l
   80ms  鍵入 la
  160ms  鍵入 lat
  200ms  ← 回來 搜尋 l
  200ms  畫面顯示 搜尋 l
```

使用者最後打的是 `lat`，畫面卻停在 `l`——因為 `la`、`lat` 在忙碌期間全被丟掉，而且不會在空閒後補跑。搜尋框的正確選擇是開頭那章的 `switchMap`（新鍵入取消舊請求），不是 `exhaustMap`。

## 客戶端防連點 ≠ 伺服器冪等

使用者重新整理頁面、或兩個分頁各點一次，`exhaustMap` 擋不到。真正的防重複下單要由伺服器收 idempotency key（冪等鍵），前端的 `exhaustMap` 只是第一道：

```ts place-with-key.ts
// place-with-key.ts —— 示意：前端仍用 exhaustMap，請求帶冪等鍵
import { HttpClient } from '@angular/common/http';
import { inject } from '@angular/core';
import { Order, OrderDraft } from './order';

const http = inject(HttpClient);

export const placeOnce = (draft: OrderDraft, key: string) =>
http.post<Order>('/api/orders', draft, {
  headers: { 'Idempotency-Key': key },
});
```

客服連點時 key 相同，伺服器回同一張訂單；換一個分頁若產生新 key，仍可能建立第二張——那是產品流程要決定「key 存在哪裡、何時換新」，不是 RxJS 能單獨解的。

# mergeMap：批次下載與並行上限

每個內層都不能丟、也不能取消時，「並行」適合什麼情境，以及 `mergeMap` 的第二個參數為什麼比運算子本身更重要。

## 觀念：全部都要，誰先到誰先出

`mergeMap`（舊別名 `flatMap`，7.x 已棄用）對每個外層值都訂閱一條內層，結果按完成時間交錯輸出。完整簽章是 `mergeMap(project, concurrent = Infinity)`：第二個參數是同時訂閱內層的上限。

- 沒上限：適合「本來就該並行、數量不大」的工作。
- 有上限：批次下載、大量獨立上報的預設寫法。
- `concurrent = 1`：語意等於 `concatMap`。

官方文件明確寫：`concatMap` equivalent to `mergeMap` with concurrency `1`（見 [concatMap](https://rxjs.dev/api/index/function/concatMap)）。

## Demo：五張發票，三種上限

客服選了五張訂單要匯出發票，下載時間不同：

```ts bulk-download.ts
// bulk-download.ts —— mergeMap 並行上限 2 的批次下載
import { from, mergeMap, tap } from 'rxjs';
import { call, log } from './sim';

const duration: Record<string, number> = {
  'A-1001': 300,
  'A-1002': 100,
  'A-1003': 250,
  'A-1004': 100,
  'A-1005': 100,
};

const download = (id: string) => call(`發票 ${id}`, duration[id]);

from(Object.keys(duration)).pipe(
  mergeMap(download, 2), // 同時最多 2 條；省略第二參數就是 Infinity
  tap((r) => log(`完成 ${r}`)),
).subscribe({ complete: () => log('全部完成') });
```

`concurrent` 分別是 `Infinity`、`2`、`1` 時的結果（`from` 一次同步送出五個 id）：

- `Infinity`：五個請求同時送出，最慢的 A-1001 在 300 ms 回來，總耗時約 300 ms。完成順序：A-1002、A-1004、A-1005（100 ms）、A-1003（250 ms）、A-1001（300 ms）。
- `2`：同時最多兩條，總耗時約 450 ms，輸出如下。
- `1`：等於 `concatMap`，總耗時約 850 ms（300＋100＋250＋100＋100），完成順序與輸入完全相同。

並行上限為 2 的輸出：

```text
    0ms  → 送出 發票 A-1001
    0ms  → 送出 發票 A-1002
  100ms  ← 回來 發票 A-1002
  100ms  完成 發票 A-1002
  100ms  → 送出 發票 A-1003
  300ms  ← 回來 發票 A-1001
  300ms  完成 發票 A-1001
  300ms  → 送出 發票 A-1004
  350ms  ← 回來 發票 A-1003
  350ms  完成 發票 A-1003
  350ms  → 送出 發票 A-1005
  400ms  ← 回來 發票 A-1004
  400ms  完成 發票 A-1004
  450ms  ← 回來 發票 A-1005
  450ms  完成 發票 A-1005
  450ms  全部完成
```

marble 圖（frame 是 50 ms；上限 2）：

```text
frame      0123456789
outer      (12345|)
a1         ------1
a2         --2
a3           -----3
a4               --4
a5                --5
result     --2---134(5|)
```

**解析**

- 任何時刻最多兩條內層活著：a3 要等 a2 讓出名額才開始、a4 等 a1、a5 等 a3。
- 完成順序不等於輸入順序，2 先於 1。需要照輸入順序時，要在 `toArray()` 之後自己依 id 排序，或乾脆改 `concatMap`。
- 沒有上限的 `mergeMap` 在真實批次是危險的：40 張發票就是 40 條同時連線。瀏覽器對同一個來源的連線數有限制（HTTP/1.1 下通常每個主機約 6 條；HTTP/2 多工但伺服器端一樣有限流），超過的請求會在瀏覽器裡排隊，反而讓取消、逾時與進度判斷變得不準。批次工作的預設寫法：`mergeMap(fn, 3)` 這類有限上限。

## 錯／對：無上限 vs 有上限

```ts bulk-unlimited.wrong.ts
// bulk-unlimited.wrong.ts —— 錯：40 張同時送
from(ids).pipe(mergeMap((id) => orders.invoice(id)));
```

```ts bulk-limited.ts
// bulk-limited.ts —— 對：同時最多 3 張
from(ids).pipe(mergeMap((id) => orders.invoice(id), 3));
```

條件 → 選擇：

- 數量小、彼此獨立、要最快完成 → `mergeMap(fn)` 或較大的 concurrent。
- 批次下載、匯出、大量獨立 POST → `mergeMap(fn, 2~5)`，依後端限流調整。
- 必須維持輸入順序 → `concatMap`（或 `mergeMap(fn, 1)`）。

## Angular：收集結果並容許單張失敗

```ts order-export.service.ts
// order-export.service.ts —— 單張失敗標記 null，不拖垮整批
import { Injectable, inject } from '@angular/core';
import { catchError, from, map, mergeMap, of, toArray } from 'rxjs';
import { OrderService } from './order.service';

export type InvoiceItem = { id: string; blob: Blob | null };

@Injectable({ providedIn: 'root' })
export class OrderExportService {
  private orders = inject(OrderService);

  exportInvoices = (ids: string[]) =>
  from(ids).pipe(
    mergeMap(
    (id) =>
    this.orders.invoice(id).pipe(
    map((blob): InvoiceItem => ({ id, blob })),
    catchError(() => of<InvoiceItem>({ id, blob: null })),
  ),
    3,
  ),
    toArray(),
  );
}
```

**解析**

- `catchError` 放在每張發票自己的 pipe：一張 404 不會讓整批 `error`。
- `toArray()` 要等外層完成且所有內層完成，才發出一次陣列；外層是 `from(ids)` 這種會完成的來源才適用。
- UI 可以依 `blob === null` 顯示「A-1003 下載失敗」，其餘照常打包。

## 進度回報：scan 累計完成數

客服要看到「已完成 12 / 40」。在 `mergeMap` 後面用 `scan` 累加，不要等 `toArray`：

```ts bulk-progress.ts
// bulk-progress.ts —— 每完成一張就更新進度
import { from, map, mergeMap, scan } from 'rxjs';
import { call, log } from './sim';

const ids = ['A-1001', 'A-1002', 'A-1003', 'A-1004', 'A-1005'];
const total = ids.length;

from(ids).pipe(
  mergeMap((id) => call(`發票 ${id}`, 100).pipe(map(() => id)), 2),
  scan(
  (acc, id) => ({ done: acc.done + 1, last: id }),
  { done: 0, last: '' },
),
).subscribe(({ done, last }) =>
  log(`進度 ${done}/${total}，剛完成 ${last}`),
);
```

```text
  100ms  進度 1/5，剛完成 A-1001
  100ms  進度 2/5，剛完成 A-1002
  200ms  進度 3/5，剛完成 A-1003
  200ms  進度 4/5，剛完成 A-1004
  300ms  進度 5/5，剛完成 A-1005
```

（實際完成順序取決於並行排程；重點是每完成一張就有一次進度，而不是最後才跳 5/5。）

# concatMap：循序寫入

連續改單為什麼必須排隊、`concatMap` 的緩衝會不會爆、以及它和 `mergeMap(fn, 1)` 的關係。

## 觀念：全部都要，而且要照順序

`concatMap` 一次只訂閱一條內層；外層新值在內層忙碌時進入內部佇列，前一個完成後再取出下一個。適合連續寫入、需要照順序的上傳、離線同步佇列。

官方文件警告：若外層比內層快得多，緩衝會無上限成長，造成記憶體與延遲問題。這不是理論——客服狂改備註時，若每次按鍵都 `concatMap` 一次 PATCH，佇列會越積越長。

## Demo：三次編輯嚴格排隊

客服先把數量改成 3，再加備註，再標記已出貨；每個寫入 200 ms，三次編輯分別在 0、50、100 ms：

```ts edit-concatmap.ts
// edit-concatmap.ts —— 對：PATCH 嚴格一個接一個
import { concatMap, tap } from 'rxjs';
import { at, call, log } from './sim';

at<string>([0, '改數量'], [50, '加備註'], [100, '標記已出貨']).pipe(
  tap((e) => log(`編輯 ${e}`)),
  concatMap((e) => call(`儲存(${e})`, 200)),
).subscribe((r) => log(`已儲存 ${r}`));
```

```text
    0ms  編輯 改數量
    0ms  → 送出 儲存(改數量)
   50ms  編輯 加備註
  100ms  編輯 標記已出貨
  200ms  ← 回來 儲存(改數量)
  200ms  已儲存 儲存(改數量)
  200ms  → 送出 儲存(加備註)
  400ms  ← 回來 儲存(加備註)
  400ms  已儲存 儲存(加備註)
  400ms  → 送出 儲存(標記已出貨)
  600ms  ← 回來 儲存(標記已出貨)
  600ms  已儲存 儲存(標記已出貨)
```

marble 圖：

```text
frame      0123456789012
outer      ab(c|)
inner a    ----(A|)
inner b        ----(B|)       a 完成才開始
inner c            ----(C|)   b 完成才開始
result     ----A---B---(C|)
```

**解析**

- 編輯事件在 0～100 ms 全部到齊，但請求嚴格一個接一個送。
- 伺服器端看到的最後一筆一定是「標記已出貨」，不會被亂序覆蓋。

## 錯：用 mergeMap 連續寫入

```ts edit-mergemap.wrong.ts
// edit-mergemap.wrong.ts —— 錯：三個 PATCH 並行，最後狀態不確定
import { mergeMap, tap } from 'rxjs';
import { at, call, log } from './sim';

at<string>([0, '改數量'], [50, '加備註'], [100, '標記已出貨']).pipe(
  tap((e) => log(`編輯 ${e}`)),
  mergeMap((e) => call(`儲存(${e})`, 200)),
).subscribe((r) => log(`已儲存 ${r}`));
```

```text
    0ms  編輯 改數量
    0ms  → 送出 儲存(改數量)
   50ms  編輯 加備註
   50ms  → 送出 儲存(加備註)
  100ms  編輯 標記已出貨
  100ms  → 送出 儲存(標記已出貨)
  200ms  ← 回來 儲存(改數量)
  250ms  ← 回來 儲存(加備註)
  300ms  ← 回來 儲存(標記已出貨)
```

三個 PATCH 同時出發，各自完成時間取決於網路與伺服器；伺服器端的最後一筆不一定是「標記已出貨」。這是 lost update（更新遺失）最常見的來源之一。

## Angular：編輯佇列

```ts order-edit.service.ts
// order-edit.service.ts —— concatMap 佇列；單筆失敗不卡死後續
import { Injectable, inject } from '@angular/core';
import { Subject, catchError, concatMap, map, of } from 'rxjs';
import { Order, PlaceResult } from './order';
import { OrderService } from './order.service';

@Injectable({ providedIn: 'root' })
export class OrderEditService {
  private orders = inject(OrderService);
  private edits$ = new Subject<{ id: string; change: Partial<Order> }>();

  saved$ = this.edits$.pipe(
    concatMap(({ id, change }) =>
    this.orders.patch(id, change).pipe(
    map((order): PlaceResult => ({ ok: true, order })),
    catchError((e) => of<PlaceResult>({ ok: false, message: e.message })),
  ),
  ),
  );

  edit = (id: string, change: Partial<Order>) =>
  this.edits$.next({ id, change });
}
```

**解析**

- 單筆失敗以結果回報，佇列繼續處理下一筆；若讓錯誤冒到外層，`concatMap` 整條會終結，後面的編輯永遠不會送出。
- `concatMap` 不會合併：連續改了十次備註，就會送十次 PATCH。若只在乎最終值，先用下一篇的 `debounceTime` 減量，或把狀態整份送出。

## 緩衝上限與減量策略

```ts edit-debounce-then-concat.ts
// edit-debounce-then-concat.ts —— 先防抖減量，再循序寫入（示意）
import { Subject, concatMap, debounceTime } from 'rxjs';
import { Order } from './order';

const edits$ = new Subject<{ id: string; change: Partial<Order> }>();

edits$.pipe(
  debounceTime(300), // 下一篇會細講；這裡只標出「減量再排隊」的位置
  concatMap(({ id, change }) => /* orders.patch(id, change) */ Promise.resolve({ id, change })),
);
```

條件 → 選擇：

- 每次編輯都是獨立命令、必須全部生效 → 純 `concatMap`。
- 只在乎最終欄位值（自動儲存）→ `debounceTime` 再 `switchMap` 或 `concatMap`。
- 外層極快、內層極慢且不能丟 → 考慮在應用層合併狀態（只送最新整份），不要無限緩衝。

## concatMap 與 mergeMap(fn, 1)

兩者語意相同：一次一條內層。選哪個是可讀性問題——意圖是「排隊」就寫 `concatMap`，意圖是「並行上限剛好是 1」可以寫 `mergeMap(fn, 1)`。本篇示範統一用 `concatMap` 表達循序寫入。


# 共通陷阱：內層錯誤、完成與退訂

四個運算子共同的三個坑——錯誤如何殺死外層、什麼時候才算完成、退訂會連帶退掉誰；以及 `project` 回傳 Promise 時取消為什麼失效。

## 內層錯誤會殺死整條流

RxJS 的錯誤是終結事件：一條流只要 `error`，就不會再發任何值。內層 Observable 的錯誤會被攤平後傳到外層，結果外層被拆掉。這個陷阱在搜尋框特別痛：使用者打到某個字剛好伺服器回 500，之後再打什麼都沒反應。

```ts error-outer.ts
// error-outer.ts —— 錯：內層錯誤冒到外層，後續鍵入全停
import { defer, switchMap, throwError } from 'rxjs';
import { at, call, log } from './sim';

const search = (q: string) =>
defer(() =>
q === 'boom'
? throwError(() => new Error('500 伺服器錯誤'))
: call(`搜尋 ${q}`, 80),
);

at<string>([0, 'la'], [100, 'boom'], [400, 'latte']).pipe(
  switchMap(search),
).subscribe({
  next: (r) => log(`畫面顯示 ${r}`),
  error: (e) => log(`錯誤：${e.message}`),
});
```

```text
    0ms  → 送出 搜尋 la
   80ms  ← 回來 搜尋 la
   80ms  畫面顯示 搜尋 la
  100ms  錯誤：500 伺服器錯誤
```

400 ms 的 `latte` 根本沒有被送出：外層在 100 ms 就被錯誤拆掉了。

修法是 `catchError` 放進內層，讓錯誤在那一次請求內就被消化成一個值：

```ts error-inner.ts
// error-inner.ts —— 對：catchError 在 switchMap 回呼裡
import { catchError, defer, of, switchMap, throwError } from 'rxjs';
import { at, call, log } from './sim';

const search = (q: string) =>
defer(() =>
q === 'boom'
? throwError(() => new Error('500 伺服器錯誤'))
: call(`搜尋 ${q}`, 80),
);

at<string>([0, 'la'], [100, 'boom'], [400, 'latte']).pipe(
  switchMap((q) =>
  search(q).pipe(catchError(() => of('（搜尋失敗）'))),
),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  → 送出 搜尋 la
   80ms  ← 回來 搜尋 la
   80ms  畫面顯示 搜尋 la
  100ms  畫面顯示 （搜尋失敗）
  400ms  → 送出 搜尋 latte
  480ms  ← 回來 搜尋 latte
  480ms  畫面顯示 搜尋 latte
```

**解析**

- 這條規則對四個運算子一模一樣：長壽命的外層（事件、`valueChanges`、`Subject`）永遠要把 `catchError` 放在內層。
- 只有整條流本來就是一次性（例如路由 resolver）才可以放在最外面。
- 下單場景更常見的寫法是把錯誤轉成 `PlaceResult`，讓 UI 顯示訊息而不是讓流死掉。

{% note danger %}
**catchError 放外層＝一次失敗、功能永久停擺**
`source$.pipe(switchMap(load), catchError(() => of([])))` 看起來「有處理錯誤」，其實外層在第一次失敗後就被換成「發一個空陣列就完成」的流，之後的鍵入或點擊都不會再進來。正確位置是 `switchMap(q => load(q).pipe(catchError(...)))`。
{% endnote %}

## 什麼時候才算完成

攤平後的流，要「外層已完成」且「所有內層都已完成」（對 `switchMap`／`exhaustMap` 是「目前那條」）才會完成。前面的 marble 圖裡 `result` 的結尾 `|` 總是落在最後一條內層結束的那一格，就是這條規則。

這對一次性來源很重要：

```ts complete-toarray.ts
// complete-toarray.ts —— from 會完成，toArray 才發得出整批
import { from, mergeMap, toArray } from 'rxjs';
import { call, log } from './sim';

from(['A-1001', 'A-1002']).pipe(
  mergeMap((id) => call(`發票 ${id}`, 50), 2),
  toArray(),
).subscribe((all) => log(`整批 ${all.join(', ')}`));
```

```text
    0ms  → 送出 發票 A-1001
    0ms  → 送出 發票 A-1002
   50ms  ← 回來 發票 A-1001
   50ms  ← 回來 發票 A-1002
   50ms  整批 發票 A-1001, 發票 A-1002
```

反過來，外層是永不完成的事件（點擊、`valueChanges`），整條流也永遠不會完成，所以像 `toArray()`、`forkJoin` 這類要等完成的運算子在這種流上永遠不會發值——那是下一篇會再撞到的坑。

## 退訂會連帶退到哪裡

對整條流 `unsubscribe`（或 `takeUntilDestroyed` 觸發）時，外層與目前活著的所有內層一併退訂，進行中的 HTTP 請求會被中止。這是它優於巢狀 `subscribe` 的第二個理由：不需要為每個內層各自保存訂閱。

```ts takeuntil-order.ts
// takeuntil-order.ts —— takeUntil 家族要放在運算子鏈的最後
import { switchMap, takeUntil } from 'rxjs';

// 示意：destroy$ 在 ngOnDestroy 時 next＋complete
source$.pipe(
  switchMap(load),
  takeUntil(destroy$), // 最後一個：確保之後不會再有新的內層被訂閱
);
```

**解析**

- `takeUntil` 放在 `switchMap` 之前，只會停掉外層，已經啟動的內層還是會跑完。
- 放在最後才一次收乾淨。eslint-plugin-rxjs 的 `no-unsafe-takeuntil` 規則檢查的就是這件事；Angular 的 `takeUntilDestroyed` 同理。

## project 回傳 Promise：取消失效

每個攤平運算子都可以回傳任何 `ObservableInput`：Promise、陣列、可迭代物件都行。`switchMap(id => fetch(...))` 合法，但 `fetch` 的 Promise **不會**因退訂而中止，除非你自己接 `AbortController`：

```ts switchmap-fetch.wrong.ts
// switchmap-fetch.wrong.ts —— 錯：Promise 沒有 teardown，取消無效
import { fromEvent, switchMap } from 'rxjs';

// 示意：input$ 是搜尋框事件
input$.pipe(
  switchMap((q) => fetch(`/api/orders?q=${encodeURIComponent(q)}`).then((r) => r.json())),
);
// 新字元來時，舊的 fetch 仍會跑完；只是結果被丟掉
```

```ts switchmap-fetch.abort.ts
// switchmap-fetch.abort.ts —— 對：自己接 AbortController，或改用 HttpClient
import { Observable, switchMap } from 'rxjs';

const searchWithAbort = (q: string) =>
new Observable<unknown>((sub) => {
  const ac = new AbortController();
  fetch(`/api/orders?q=${encodeURIComponent(q)}`, { signal: ac.signal })
    .then((r) => r.json())
    .then((data) => {
    sub.next(data);
    sub.complete();
  })
    .catch((err) => {
    if (err.name !== 'AbortError') sub.error(err);
  });
  return () => ac.abort();
});

keyword$.pipe(switchMap(searchWithAbort));
```

這也是 Angular 偏好 `HttpClient` 的原因之一：訂閱被取消時，框架已經把 abort 接好了。

## 空內層與 never

```ts empty-inner.ts
// empty-inner.ts —— 內層立刻完成且沒發值：輸出安靜一段
import { EMPTY, switchMap, tap } from 'rxjs';
import { at, call, log } from './sim';

at<string>([0, 'la'], [100, '']).pipe(
  tap((q) => log(`鍵入「${q}」`)),
  switchMap((q) => (q ? call(`搜尋 ${q}`, 80) : EMPTY)),
).subscribe((r) => log(`畫面顯示 ${r}`));
```

```text
    0ms  鍵入「la」
    0ms  → 送出 搜尋 la
   80ms  ← 回來 搜尋 la
   80ms  畫面顯示 搜尋 la
  100ms  鍵入「」
```

空白關鍵字用 `EMPTY`：不發值、立刻完成，畫面維持上一次結果（若要清空，改 `of([])`）。不要回傳 `NEVER`——那會讓內層永遠不完成，後續外層值在 `concatMap` 裡永遠排不到，在 `exhaustMap` 裡永遠忙碌。


## 用 TestScheduler 鎖定攤平時序

真實的 `setTimeout` 不適合當測試：幾 ms 的抖動會讓斷言閃爍。RxJS 的 `TestScheduler` 在 run 模式下把時間運算子與排程改成虛擬時鐘，marble 字串每個字元預設 1 ms。下面這份測試直接描述「外層 a、b 來時，內層被切換」：

```ts switchmap.spec.ts
// switchmap.spec.ts —— 虛擬時間驗證 switchMap 取消舊內層
import { switchMap } from 'rxjs';
import { TestScheduler } from 'rxjs/testing';

const scheduler = () =>
new TestScheduler((actual, expected) => {
  expect(actual).toEqual(expected); // Vitest／Jest／Jasmine 皆可
});

it('switchMap 在新外層值抵達時退訂舊內層', () => {
  scheduler().run(({ cold, expectObservable, expectSubscriptions }) => {
    const outer = cold('a--b---|');
    const innerA = cold('----A|'); // 若不被取消，會在 frame 4 發 A
    const innerB = cold('-B--|');
    const result = outer.pipe(switchMap((v) => (v === 'a' ? innerA : innerB)));

    expectObservable(result).toBe('----B--|');
    expectSubscriptions(innerA.subscriptions).toBe('^--!'); // frame 0 訂閱、frame 3 被退訂
    expectSubscriptions(innerB.subscriptions).toBe('---^--!');
  });
});
```

**解析**

- `expectSubscriptions` 的 `^--!` 證明舊內層在 b 抵達那一格被退訂——這比只断言輸出值更能鎖住「取消」行為。
- `exhaustMap`、`concatMap`、`mergeMap` 同樣可以寫 marble 測試；批次場景記得把 concurrent 寫進規格說明，否則之後有人改成 `Infinity` 測試仍可能綠燈（若你的 marble 剛好沒涵蓋並行）。
- 下一篇會再用 `TestScheduler` 測 `debounceTime`；兩篇的測試風格保持一致即可。

## 和 Promise.all、手動佇列怎麼比

還沒學 RxJS 時，批次下載常寫 `Promise.all`，連續寫入常寫 `for await`。對照有助於決定「哪一段該留在 RxJS」：

```ts bulk-promise.ts
// bulk-promise.ts —— Promise.all：一次全送，沒有並行上限，也沒有進度事件
const blobs = await Promise.all(ids.map((id) => fetch(`/api/orders/${id}/invoice.pdf`).then((r) => r.blob())));
```

```ts seq-for-await.ts
// seq-for-await.ts —— for await：嚴格循序，但外層事件流不易接
for (const edit of edits) {
  await fetch(`/api/orders/${edit.id}`, { method: 'PATCH', body: JSON.stringify(edit.change) });
}
```

條件 → 選擇：

- 一次性陣列、不需要取消、不需要進度 → `Promise.all`／`Promise.allSettled` 夠用。
- 外層是事件流、需要取消、需要並行上限或與 UI 生命週期綁定 → 留在 RxJS（`mergeMap`／`concatMap`）。
- 已經在 `async` 函式裡、只是要循序 await 幾次 → `for await` 更直；硬包成 Observable 不會比較好讀。

OrderDesk 的搜尋框與下單按鈕是事件流，批次匯出常由按鈕觸發後進入 `from(ids)`——前者幾乎一定用攤平運算子，後者可以 RxJS 或 Promise，看你要不要進度與取消。

## 並行上限怎麼選數字

沒有萬能數字，但有可操作的起點：

- 瀏覽器對同一來源的 HTTP/1.1 連線通常約 6 條；你的 `concurrent` 不應長期大於這個量級，否則多出來的只是在瀏覽器佇列裡等。
- 後端若有速率限制（例如每秒 20 次），`concurrent` 還要再看單次請求耗時：平均 200 ms 的請求，`concurrent = 4` 大約是每秒 20 次。
- 先從 `3` 開始，看 DevTools Network 是否出現大量 pending、後端是否 429；再上下調。
- 不要用 `Infinity` 當「我不知道所以全開」；那是「我確定數量很小」才用的預設。


## 客服現場：四個運算子各解一次客訴

把抽象決策講完之後，用 OrderDesk 真實會出現的客訴把選擇再釘一次。每一則都假設後端與網路都「偶爾很慢」，因為慢才會讓錯誤策略曝光。

- **客訴：「搜尋 latte 卻出現 la 的結果。」** 原因是舊請求後到蓋畫面。修法是 `switchMap`，不是加大 loading 轉圈。若還伴隨「每打一字伺服器就抖一次」，再加下一篇的 `debounceTime`。
- **客訴：「我只按一次下單，怎麼出了三張？」** 先查前端有沒有用 `mergeMap`／巢狀 `subscribe`；改 `exhaustMap` 並停用按鈕。若仍有雙分頁重複，補冪等鍵。
- **客訴：「匯出 40 張發票時瀏覽器卡死、有的一直 pending。」** 無上限 `mergeMap` 把連線打滿。改 `mergeMap(fn, 3)`，並用 `scan` 顯示進度，讓客服知道還在動。
- **客訴：「我先改數量再標已出貨，結果數量又跳回去。」** 典型 lost update：並行 PATCH。改 `concatMap`；若自動儲存太頻繁，先防抖再寫入。

這四則客訴對應的不是「記得 API 名字」，而是「外層新值來時舊內層的命運」——把命運選錯，症狀永遠在資料或畫面上，而不是在 TypeScript 紅字裡。

## 內層回傳多值時的差異

前面示範的內層都是「一個值就 complete」（對齊 `HttpClient`）。若內層會發多個值——例如 `interval` 或 WebSocket——四個運算子的差異會更明顯：

```ts multi-inner.ts
// multi-inner.ts —— 內層發多值：觀察 switch／merge／concat／exhaust 的交錯
import { concatMap, exhaustMap, interval, map, mergeMap, switchMap, take, tap } from 'rxjs';
import { at, log } from './sim';

const outer$ = at<string>([0, 'A'], [250, 'B']);
const inner = (label: string) =>
interval(100).pipe(
  take(3),
  map((n) => `${label}-${n}`),
  tap((v) => log(`內層 ${v}`)),
);

// 任選一個攤平運算子觀察交錯；其餘註解掉
outer$.pipe(switchMap(inner)).subscribe((v) => log(`輸出 ${v}`));
// outer$.pipe(mergeMap(inner)).subscribe(...)
// outer$.pipe(concatMap(inner)).subscribe(...)
// outer$.pipe(exhaustMap(inner)).subscribe(...)
```

**解析（switchMap）**

- A 啟動後會開始發 `A-0`、`A-1`…；250 ms 時 B 抵達，A 的 interval 被退訂，之後只會看到 `B-0`、`B-1`、`B-2`。
- `mergeMap` 會讓 A、B 的序號交錯出現；`concatMap` 會等 A 的三個值全部結束才開始 B；`exhaustMap` 若在 A 仍活躍時丟掉 B，就永遠看不到 B。

HTTP 場景較少碰到「內層多值」，但長連接、輪詢、上傳進度流會碰到。選運算子前先問：內層是一次性還是持續性？持續性內層被 `switchMap` 取消，等於整條連線拆掉。

# 選型與易混點

遇到新情境時該用哪一個、四個名字最容易被搞混的地方，以及這組運算子不能替你做什麼。

## 決策樹（再走一次）

{% mermaid graph TB %}
Q1{"舊結果還有價值？"}
Q1 -- "沒有，只要最新" --> SM["switchMap<br/>搜尋／路由詳情／下拉連動"]
Q1 -- "有" --> Q2{"新值可以丟？"}
Q2 -- "可以" --> EM["exhaustMap<br/>下單／登入／儲存按鈕"]
Q2 -- "不行" --> Q3{"順序要保證？"}
Q3 -- "要" --> CM["concatMap<br/>連續 PATCH／上傳佇列"]
Q3 -- "不用" --> MM["mergeMap + concurrent<br/>批次下載／獨立上報"]
classDef pick fill:#dff6dd,stroke:#2e7d32,color:#1b5e20
class SM,EM,CM,MM pick
{% endmermaid %}

用不確定時的保守預設：

- 讀取 → `switchMap`
- 寫入且可能連點 → `exhaustMap`
- 寫入且每筆都要、要順序 → `concatMap`
- 明確想並行 → `mergeMap(fn, n)`，一定給上限

## 四個場景對照表（清單版）

- **搜尋框鍵入**：只要最新、舊請求作廢 → `switchMap`；再加下一篇的 `debounceTime` 減量。
- **下單／登入按鈕**：忙就忽略 → `exhaustMap`；外加伺服器冪等鍵。
- **批次下載發票**：全部要、可亂序、要限流 → `mergeMap(fn, 3)`。
- **連續 PATCH／離線同步**：全部要、要順序 → `concatMap`。
- **路由 id 換詳情**：只要最新 → `switchMap`（與搜尋同型；外層是 `:id` 參數）。
- **WebSocket 每個訊息觸發一次寫入**：看業務——可丟用 `exhaustMap`，不可丟用 `concatMap`。

## 易混點

- `flatMap` 是 `mergeMap` 的別名，在 7.x 已棄用，文件與 lint 都建議直接寫 `mergeMap`。
- 第二個參數的語意不一樣：`mergeMap(fn, 3)` 的 3 是並行上限；舊版第二個參數曾是 resultSelector（結果選擇器），在 7.x 已棄用、8 會移除。需要「同時保留外層值與內層結果」時，在內層用 `map(inner => ({ outer, inner }))`。
- `switchMap` 不是 `debounceTime`：前者讓舊請求作廢，後者讓請求少送。
- `exhaustMap` 和 `switchMap` 方向相反：一個保護舊的、丟新的；一個丟舊的、要新的。
- `concatMap` ≡ `mergeMap(fn, 1)`：可讀性選前者表達「排隊」。
- `switchMap` 取消的是客戶端等待，不是伺服器副作用——寫入場景不要用。

## 不要期待什麼

- 它們不會替你「少送請求」：`switchMap` 取消的是回應，請求已經出門；頻率控制靠 {% post_link rxjs-7-combination-timing debounceTime %}。
- 它們不保證伺服器端一致：`concatMap` 讓請求依序送出，不代表伺服器不會失敗後留下半套狀態；重試、冪等與樂觀鎖是另一層。
- 它們不會自動處理錯誤：錯誤的位置與是否重試，永遠是你要明確寫在內層的決定。
- 它們不解「多個訂閱者共用同一次請求」：那是 {% post_link rxjs-7-subjects-share shareReplay %} 的主題。

## 回到 OrderDesk：一條管線怎麼組

真實搜尋框通常不是單一運算子，而是一條管線。本篇負責中後段的「攤平」，下一篇負責前段的「時間」：

```ts order-search-pipeline.sketch.ts
// order-search-pipeline.sketch.ts —— 完整搜尋管線的位置（debounce 細節見下一篇）
import { debounceTime, distinctUntilChanged, map, switchMap } from 'rxjs';

keyword.valueChanges.pipe(
  map((q) => q.trim()),
  debounceTime(300), // 下一篇
  distinctUntilChanged(), // 下一篇
  switchMap((q) => orders.search(q).pipe(/* catchError 在內層 */)),
);
```

先把本篇的四個攤平策略選對，再往前後加時間與去重，比一開始就把整條管線背起來不容易選錯。


## Angular zoneless 下的注意點

Angular 22 預設可以走 zoneless：計時器與 `addEventListener` 不會自動觸發變更偵測。本篇元件範例用 `toSignal`／`signal` 接結果，畫面更新不依賴 zone。若你仍在 `subscribe` 裡改普通欄位，zoneless 下畫面可能不刷新——那不是 `switchMap` 壞了，是變更偵測沒被通知。

```ts subscribe-field.wrong.ts
// subscribe-field.wrong.ts —— zoneless 下改普通欄位可能不刷新
keyword.valueChanges.pipe(switchMap((q) => orders.search(q))).subscribe((list) => {
  this.results = list; // 普通欄位；zoneless 時模板不一定更新
});
```

改成 `toSignal`（本篇搜尋框）或把結果寫進 `signal`，與 {% post_link angular-22-signals Angular 22 Signals %} 的方向一致。

# 版本與環境

RxJS 7.8.2 對這組運算子有哪些棄用、取消 HTTP 依賴什麼瀏覽器能力，以及回查時要鎖定的行為合約。

## RxJS 7.8.2 與棄用

這四個運算子是 RxJS 的核心，7.8.2 要留意的主要是棄用項目：

- `flatMap` 別名 → 改寫 `mergeMap`。
- resultSelector 參數（`mergeMap(project, resultSelector, concurrent)`）→ 改在內層 `map`；8 會移除。
- 行為合約與 [Higher-order Observables](https://rxjs.dev/guide/higher-order-observables) 指南一致；本篇 marble 與輸出順序對齊該指南。

{% blockquote RxJS https://rxjs.dev/api/index/function/switchMap %}
switchMap：Projects each source value to an Observable which is merged in the output Observable, emitting values only from the most recently projected Observable.
{% endblockquote %}

另外三個運算子的官方頁：

- [mergeMap](https://rxjs.dev/api/index/function/mergeMap)
- [concatMap](https://rxjs.dev/api/index/function/concatMap)
- [exhaustMap](https://rxjs.dev/api/index/function/exhaustMap)

## 取消請求與 AbortController

Angular `HttpClient`（Fetch 後端）取消靠 `AbortController`。目前主流瀏覽器皆支援；若你自己包 `fetch`，要在 Observable 的 teardown 裡呼叫 `abort()`，否則 `switchMap` 只丟掉結果、不中止連線。

{% caniuse abortcontroller %}

{% blockquote MDN https://developer.mozilla.org/zh-TW/docs/Web/API/AbortController %}
AbortController 介面代表一個控制器物件，能允許你根據需要中止一個或多個 Web 請求。
{% endblockquote %}

## 行為合約重點

- `mergeMap` 的 `concurrent` 預設 `Infinity`；`concatMap` ≡ `mergeMap(project, 1)`。
- 四種攤平語意與高階 Observable 指南一致；示範的毫秒輸出允許實跑數 ms 誤差，先後順序應不變。
- 瀏覽器連線數上限隨瀏覽器與 HTTP 版本而變；後端冪等鍵實作依專案而定，本篇不給單一魔法數字。

# 專有名詞中英對照

## 為什麼需要高階映射

- 競態條件（race condition）：多個非同步工作的完成順序影響結果，後送的先回來、舊結果蓋掉新結果。
- 巢狀訂閱（nested subscribe）：在 `subscribe` 回呼裡再 `subscribe`，沒有取消與錯誤傳遞，應避免。
- 高階可觀察物件（higher-order Observable）：發出的每個值本身又是 Observable 的 Observable。
- 攤平（flatten）：把內層 Observable 的值接出來，合成單一條輸出流。
- 攤平運算子（flattening operator）：`switchMap`、`mergeMap`、`concatMap`、`exhaustMap` 這一組。
- 內層／外層（inner／outer Observable）：被攤平的 Observable 稱內層，發出它們的稱外層。
- 彈珠圖（marble diagram）：用字元表示事件在時間軸上位置的圖。
- 退訂（unsubscribe）：停止接收值並觸發來源的 teardown 清理。
- 投影函式（project）：攤平運算子的第一個參數，把外層值映射成內層 Observable。

## switchMap

- 切換映射（switchMap）：新外層值抵達時退訂舊內層，只保留最新的內層。
- 清理函式（teardown）：Observable 建立時回傳、被退訂時執行的清理邏輯，例如取消請求。
- 中止控制器（AbortController）：瀏覽器用來中止 `fetch` 等非同步操作的原生 API。
- 中止訊號（AbortSignal）：傳給 `fetch` 等 API、與 AbortController 綁定的訊號物件。

## exhaustMap

- 耗盡映射（exhaustMap）：內層未完成時忽略所有新外層值。
- 結果型別（result type）：把成功與失敗都包成值（例如 `PlaceResult`），避免用錯誤事件終結資料流。
- 冪等（idempotent）：同一個請求重複執行多次，結果與執行一次相同。
- 冪等鍵（idempotency key）：客戶端隨請求附上的唯一識別，伺服器用它辨識並忽略重複請求。

## mergeMap 與 concatMap

- 合併映射（mergeMap）：每個外層值各自啟動內層並行執行，結果按完成順序輸出。
- 串接映射（concatMap）：內層依序執行，前一個完成才訂閱下一個。
- 並行上限（concurrent）：`mergeMap` 的第二個參數，限制同時訂閱的內層數量。
- 緩衝（buffer）：`concatMap` 為等待中的外層值保留的佇列。
- 更新遺失（lost update）：兩次寫入以不確定的順序抵達，後到的覆蓋掉本應生效的結果。
- 結果選擇器（resultSelector）：舊版映射運算子的第二個參數，7.x 已棄用。
- 可觀察輸入（ObservableInput）：Observable、Promise、陣列等可被攤平運算子接受的來源型別。

## 共通陷阱

- 錯誤傳遞（error propagation）：內層錯誤會經攤平傳給外層並終結整條流。
- 終結事件（terminal notification）：`error` 與 `complete`，送出後不會再有任何值。
- 銷毀時退訂（takeUntilDestroyed）：Angular 提供的運算子，在元件或服務銷毀時自動完成流。
- 空可觀察物件（EMPTY）：不發任何值、立刻完成的 Observable。
- 永不發值（NEVER）：訂閱後既不發值也不完成的 Observable。
