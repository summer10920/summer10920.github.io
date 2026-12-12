---
title: 'Git 2.50 進階：rebase、reflog、worktree、bisect、stash'
categories:
  - 工具與其他
  - 開發工具
tag:
  - Git
date: 2027-04-30 12:00:00
---

![](assets/images/banner/vscode-cursor.png)

基礎操作會了之後，真正讓人卡住的是「已經 commit 之後」的事：一支分支的歷史亂七八糟要整理、推錯東西要救回來、手上的工作做到一半又要去修別的分支、幾十個 commit 裡不知道誰把功能弄壞。這篇用同一個購物車專案，把這些情境從機制講到可以安全操作。閱讀順序：Git 怎麼存歷史 → rebase 與互動式 rebase → cherry-pick → reset、reflog 與 revert 的復原 → restore 與 switch → stash 與 worktree → bisect → 版本與名詞。

<!-- more -->

基礎指令（init、clone、add、commit、branch、remote、push、pull）在 {% post_link git-2-github-vscode Git 2.28：GitHub 版本管理（VSCode 操作） %} 已經講過，本篇不重複，直接從「歷史是怎麼被存起來的」開始。圖形化看分支可以用 VSCode 的 Git Graph 擴充套件，安裝方式見 {% post_link vscode-extension VSCode / Cursor：建議安裝的擴充套件 %}；但本篇所有範例都用指令操作，因為只有看到指令與輸出，才看得出 Git 實際做了什麼。

本篇鎖定 Git 2.50.1。文中的 commit hash 都來自實際執行的結果，你的環境一定會跑出不同的值（hash 包含時間與作者），照著做時請以自己的輸出為準；路徑一律簡寫成 `~/lab/…`。

{% note info %}
**範例的跑法**
所有指令都在終端機執行（Windows 用 Git Bash）。多數章節會從乾淨的 clone 開始，不同章節的分支互不影響。需要先設定好提交者身分：`git config --global user.name "你的名字"`、`git config --global user.email "你的信箱"`。範例裡改檔案的 `sed -i.bak '…' 檔案 && rm 檔案.bak` 寫法，在 macOS 與 Linux 都能執行；`.bak` 只是讓兩邊的 `sed` 行為一致。需要改多行內容的地方用 `python3` 的字串取代，沒有 Python 的話，直接用編輯器改檔案即可；範例用到的 `node` 是 Node.js（本篇為 24.x），只用來跑小小的檢查腳本。
{% endnote %}

# Git 如何存歷史：Commit、Ref 與 HEAD

rebase 會產生新 hash、reflog 能救回已刪的 commit、stash 其實是一個特殊的 commit：這些行為都來自同一個資料模型。這一章先把模型拆開看，後面每一章的操作都能用它推理。

## 準備範例專案

範例是一個小型購物車專案 `shop`，有購物車（`cart.js`）與運費（`shipping.js`）兩個檔案。為了練習推送與協作，同時準備一個遠端儲存庫 `shop.git`（用 bare repository 模擬 GitHub），以及兩份 clone：`shop` 是你自己，`shop-bob` 是同事 Bob。

```bash terminal
mkdir -p ~/lab && cd ~/lab

# 先做一份有三個 commit 的種子專案
mkdir shop-seed && cd shop-seed
git init -b main

cat > README.md <<'EOF'
# shop

購物車小專案。
EOF
git add README.md && git commit -m "docs: 新增 README"

cat > cart.js <<'EOF'
// cart.js —— 購物車
const items = [];

function addItem(sku, price, qty = 1) {
  items.push({ sku, price, qty });
}

function subtotal() {
  return items.reduce((sum, i) => sum + i.price * i.qty, 0);
}

module.exports = { addItem, subtotal };
EOF
git add cart.js && git commit -m "feat(cart): 新增 addItem 與 subtotal"

cat > shipping.js <<'EOF'
// shipping.js —— 運費
function shipping(subtotal) {
  return subtotal >= 3000 ? 0 : 80;
}

module.exports = { shipping };
EOF
git add shipping.js && git commit -m "feat(shipping): 滿 3000 免運"

# 變成「遠端」與兩份工作用的 clone
cd ..
git clone --bare shop-seed shop.git
git clone shop.git shop
git clone shop.git shop-bob
```

```bash terminal
cd ~/lab/shop
git log --oneline --decorate
```

```text
5bdb886 (HEAD -> main, origin/main, origin/HEAD) feat(shipping): 滿 3000 免運
b15571e feat(cart): 新增 addItem 與 subtotal
5136df4 docs: 新增 README
```

`HEAD -> main` 表示目前站在 `main` 分支；`origin/main` 是你上次與遠端同步時，遠端 `main` 的位置。這兩個東西本質上是同一種東西，下面會說明。

## Commit 是一個物件

`git cat-file -p` 可以把任何一個 Git 物件印出來。先看最新的 commit：

```bash terminal
git cat-file -p HEAD
```

```text
tree 9c1dfc991eae14628896db03a2109e5321df92a9
parent b15571e6b074526effd75e141e69fd4f8a47c050
author Loki <loki@example.com> 1797060340 +0800
committer Loki <loki@example.com> 1797060340 +0800

feat(shipping): 滿 3000 免運
```

一個 commit 物件只有五個欄位：

- `tree`：這個 commit 當下整個專案的快照，指向一個目錄物件。
- `parent`：上一個 commit 的完整 hash。第一個 commit 沒有 parent；merge commit 有兩個。
- `author` 與 `committer`：原作者與實際寫入這個 commit 的人，各自帶時間戳。兩者通常相同，但 rebase、cherry-pick、`git commit --amend` 之後會分開，committer 時間會更新，author 時間保留（rebase 那一章會看到）。
- 空一行之後是 commit 訊息。

tree 再往下看：

```bash terminal
git cat-file -p HEAD^{tree}
```

```text
100644 blob 95daafcc875590ad3395638a3d2c553ccb75094b	README.md
100644 blob ac36f052cff8ee4fabdb2735129f1ca923d3c39e	cart.js
100644 blob 845955ac26969afe167690f5e0b146565cf241d4	shipping.js
```

tree 列出每個檔名與對應的 blob（檔案內容）。`git cat-file -p 845955a` 印出來就是 `shipping.js` 的全文。所以 Git 存的不是「每次的差異」，而是「每次的完整快照」；之所以不浪費空間，是因為內容相同的檔案是同一個 blob（hash 相同），只是被多個 tree 指到。你在 `git diff`、`git show` 看到的差異，是 Git 讀兩個快照後現算出來的。

這個專案目前只有 3 個 commit、3 個 tree、3 個 blob，總共 9 個物件：

```bash terminal
git count-objects -v | head -2
```

```text
count: 9
size: 36
```

### hash 是內容的指紋

這三種物件的名字（那一串 40 個十六進位字元）都是「物件內容的 SHA-1」。可以親手驗證：把 commit 的原始內容餵給 `git hash-object`，算出來的結果就是 `git rev-parse HEAD` 給的 hash。

```bash terminal
git cat-file commit HEAD | git hash-object -t commit --stdin
git rev-parse HEAD
```

```text
5bdb886e0815d2f4aeb456df3fb8cea0a10a7159
5bdb886e0815d2f4aeb456df3fb8cea0a10a7159
```

這個事實推出三個後面一直用到的結論：

- commit 的 hash 包含 `parent` 欄位。只要 parent 不同，hash 就不同。所以「改一個舊 commit」一定會讓它之後的每一個 commit 都換 hash，這就是 rebase 會產生一整串新 commit 的原因。
- 物件寫進去就不再改變。Git 沒有「修改一個 commit」這回事，只有「再做一個新的 commit，然後讓指標改指它」。
- commit 的 hash 在整個歷史裡是全域唯一的名字；平常只打前 7 碼，只要在專案內不重複就夠用。

## Ref 與 HEAD：分支只是一個指標

分支（branch）、標籤（tag）、遠端追蹤分支（remote-tracking branch）都叫 ref（reference，引用）：一個名字對應一個 commit hash。看 `.git` 裡的實體檔案最清楚：

```bash terminal
cat .git/HEAD
cat .git/refs/heads/main
find .git/refs -type f
```

```text
ref: refs/heads/main
5bdb886e0815d2f4aeb456df3fb8cea0a10a7159
.git/refs/heads/main
.git/refs/remotes/origin/HEAD
```

- `HEAD` 是一個檔案，內容是 `ref: refs/heads/main`，意思是「我現在站在 main 這個分支上」。它通常指向一個分支，再由分支指向 commit。
- `refs/heads/main` 是一個只有 41 個位元組的文字檔：hash 加換行。所謂「分支」就是這個檔案。
- `origin/main` 沒出現在 `find` 的結果裡，是因為 Git 會把許多 ref 合併收進 `.git/packed-refs` 一個檔案；看不到單獨的檔案不代表它不存在。

建立分支只是多寫一個 41 位元組的檔案，所以分支極便宜：

```bash terminal
git branch feature/coupon
cat .git/refs/heads/feature/coupon
git switch feature/coupon
cat .git/HEAD
```

```text
5bdb886e0815d2f4aeb456df3fb8cea0a10a7159
Switched to branch 'feature/coupon'
ref: refs/heads/feature/coupon
```

在這個分支上 commit，Git 做的事是：寫入新的 commit 物件（parent 指向目前的 commit），然後把 `refs/heads/feature/coupon` 這個檔案的內容換成新 commit 的 hash。別的分支完全沒被動到。

{% mermaid graph LR %}
C1["5136df4<br/>README"] --> C2["b15571e<br/>cart"] --> C3["5bdb886<br/>shipping"] --> C4["新 commit"]
M["main"] -.-> C3
F["feature/coupon"] -.-> C4
H["HEAD"] -.-> F

classDef commit fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef ref fill:#cfe2ff,stroke:#084298,color:#084298
classDef head fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class C1,C2,C3,C4 commit
class M,F ref
class H head
{% endmermaid %}

實線是 commit 之間的 parent 關係（圖中箭頭由舊指向新，方便從左讀到右；實際上 parent 是由新指向舊）。虛線是 ref 的指標。你在做任何「移動分支」的操作時，其實就是在改虛線的終點。

### 分離 HEAD

`HEAD` 也可以不指向分支，直接指向某個 commit，這叫分離 HEAD（detached HEAD）。切到一個舊 commit 時會發生：

```bash terminal
git switch --detach HEAD~1
cat .git/HEAD
```

```text
HEAD is now at b15571e feat(cart): 新增 addItem 與 subtotal
b15571e6b074526effd75e141e69fd4f8a47c050
```

這時 `.git/HEAD` 裡是一個 hash，不是 `ref:`。在這個狀態下 commit 是安全的，但這些新 commit 沒有任何分支指著它。切回其他分支時 Git 會警告：

```bash terminal
echo "// 實驗" >> cart.js && git commit -qam "wip: 實驗"
git switch feature/coupon
```

```text
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  aba298b wip: 實驗

If you want to keep it by creating a new branch, this may be a good time
to do so with:

 git branch <new-branch-name> aba298b

Switched to branch 'feature/coupon'
```

那個 commit 還在，只是沒有 ref 指著它了。怎麼把它救回來，是 reflog 那一章的主題；在那之前先記住：**commit 本身不會因為「沒人指著」而立刻消失。**

## 位置語法：用相對位置指到 commit

後面會大量使用 hash 以外的指法。下面都是真的可以餵給 `git log`、`git reset`、`git cherry-pick` 的位置寫法：

```bash terminal
git log --oneline -1 HEAD     # 目前位置
git log --oneline -1 HEAD^    # 第一個 parent（往前一步）
git log --oneline -1 HEAD~2   # 往前兩步（沿著第一個 parent）
git log --oneline -1 main~1   # 任何 ref 都能加 ~N
```

```text
5bdb886 feat(shipping): 滿 3000 免運
b15571e feat(cart): 新增 addItem 與 subtotal
5136df4 docs: 新增 README
b15571e feat(cart): 新增 addItem 與 subtotal
```

- `HEAD^` 與 `HEAD~1` 相同；差別只在 merge commit：`^2` 是第二個 parent（被合併進來的那條線），`~2` 是沿著第一個 parent 走兩步。
- `A..B`：從 B 能到、但從 A 到不了的 commit，也就是「B 比 A 多出來的」。`git log main..feature/coupon` 看 feature 相對 main 多了什麼，rebase、cherry-pick 的範圍都用這個寫法。
- `A...B`（三個點）：兩邊各自獨有的 commit，不含共同祖先。`git range-diff`、`git log --left-right` 常用。
- `HEAD@{n}`、`分支名@{n}`：不是歷史上的位置，而是「這個 ref 在你這台電腦上的第 n 次前的位置」，也就是 reflog 的索引，復原那一章細講。

## 改歷史其實是新增物件

最後用一個很小的實驗，把「Git 沒有修改 commit」這件事看清楚：commit 完再 `--amend`，舊的 commit 去哪了？

```bash terminal
echo "x" > a.txt && git add a.txt && git commit -q -m "chore: tmp"
git reflog -3
git commit --amend -q -m "chore: tmp 改名"
git reflog -4
```

```text
98578b6 HEAD@{0}: commit: chore: tmp
5bdb886 HEAD@{1}: checkout: moving from aba298b61966702bb3829dee181b6d30918c6771 to feature/coupon
aba298b HEAD@{2}: commit: wip: 實驗
56df7cb HEAD@{0}: commit (amend): chore: tmp 改名
98578b6 HEAD@{1}: commit: chore: tmp
5bdb886 HEAD@{2}: checkout: moving from aba298b61966702bb3829dee181b6d30918c6771 to feature/coupon
aba298b HEAD@{3}: commit: wip: 實驗
```

`--amend` 之後出現了新的 hash `56df7cb`，而舊的 `98578b6` 並沒有消失，仍然能用 `git cat-file -p 98578b6` 讀出來；只是 `feature/coupon` 這個分支改指向 `56df7cb`，原本的 commit 沒有任何 ref 指著，只剩 reflog 記得它。另外注意倒數第二行：前面分離 HEAD 那次的 `wip: 實驗`（`aba298b`）也在這份紀錄裡，這就是它之後能被救回來的原因。接下來的 rebase、reset、`commit --amend` 都是這個模式：**建新物件、移動 ref，舊物件留在原地等著被回收。**

# Rebase：重播 commit

rebase 是把一串 commit 「在另一個起點上重做一遍」，用來讓分支保持線性、讓歷史乾淨。這一章先看它做了什麼、為什麼會有衝突、怎麼搬動分支的起點；接下來一章再講互動式整理與推送改寫過的歷史。

## merge 與 rebase 的歷史形狀

情境：你從 `main` 開了 `feature/coupon` 做折扣碼，三個 commit（一個像樣的、一個 wip、一個補註解）。在你做的時候，同事 Bob 往 `main` 推了一個 `removeItem`。現在你要把 `main` 的新東西帶進你的分支。

先建立你的分支：

```bash terminal
cd ~/lab/shop
git switch -c feature/coupon

cat > coupon.js <<'EOF'
// coupon.js —— 折扣碼
const coupons = { WELCOME100: 100, SPRING200: 200 };

function discount(code) {
  return coupons[code] || 0;
}

module.exports = { discount };
EOF
git add coupon.js && git commit -m "feat(coupon): 新增折扣碼"

sed -i.bak 's/SPRING200: 200/SPRING200: 200, VIP500: 500/' coupon.js && rm coupon.js.bak
git commit -am "wip"

sed -i.bak 's/折扣碼$/折扣碼（Coupon）/' coupon.js && rm coupon.js.bak
git commit -am "fix: 補註解"
```

接著切到 Bob 的 clone，推一個 commit 到 `main`：

```bash terminal
cd ~/lab/shop-bob && git pull

cat > cart.js <<'EOF'
// cart.js —— 購物車
const items = [];

function addItem(sku, price, qty = 1) {
  items.push({ sku, price, qty });
}

function removeItem(sku) {
  const i = items.findIndex((x) => x.sku === sku);
  if (i >= 0) items.splice(i, 1);
}

function subtotal() {
  return items.reduce((sum, i) => sum + i.price * i.qty, 0);
}

module.exports = { addItem, removeItem, subtotal };
EOF
git commit -am "feat(cart): 新增 removeItem" && git push origin main
```

回到你的 clone，抓下來看看兩條線分開的樣子：

```bash terminal
cd ~/lab/shop
git fetch
git log --oneline --graph --decorate --all
```

```text
* a719cf8 (HEAD -> feature/coupon) fix: 補註解
* 1899041 wip
* 4dcc0a9 feat(coupon): 新增折扣碼
| * 268bba0 (origin/main, origin/HEAD) feat(cart): 新增 removeItem
|/  
* 5bdb886 (main) feat(shipping): 滿 3000 免運
* b15571e feat(cart): 新增 addItem 與 subtotal
* 5136df4 docs: 新增 README
```

注意 `git fetch` 只更新 `origin/main`，你本機的 `main` 還停在 `5bdb886`。歷史從 `5bdb886` 開始分叉成兩條。

### 做法一：merge

把 `origin/main` 合併進來。先在一個拋棄式的分支上試，看結果的形狀：

```bash terminal
git switch -c try-merge
git merge origin/main -m "Merge origin/main into try-merge"
git log --oneline --graph --decorate -8
```

```text
Merge made by the 'ort' strategy.
 cart.js | 7 ++++++-
 1 file changed, 6 insertions(+), 1 deletion(-)
*   d7557b7 (HEAD -> try-merge) Merge origin/main into try-merge
|\  
| * 268bba0 (origin/main, origin/HEAD) feat(cart): 新增 removeItem
* | a719cf8 (feature/coupon) fix: 補註解
* | 1899041 wip
* | 4dcc0a9 feat(coupon): 新增折扣碼
|/  
* 5bdb886 (main) feat(shipping): 滿 3000 免運
* b15571e feat(cart): 新增 addItem 與 subtotal
* 5136df4 docs: 新增 README
```

merge 沒有改動任何既有 commit，而是新增一個有兩個 parent 的 merge commit（`d7557b7`）把兩條線接起來。歷史忠實記錄了「兩條線平行發生、後來合併」這件事。

### 做法二：rebase

用完就丟掉試驗分支，改在真正的分支上 rebase：

```bash terminal
git switch feature/coupon
git branch -D try-merge
git rebase origin/main
git log --oneline --graph --decorate --all
```

```text
Rebasing (1/3)
Rebasing (2/3)
Rebasing (3/3)
Successfully rebased and updated refs/heads/feature/coupon.
* 6076ece (HEAD -> feature/coupon) fix: 補註解
* 943f863 wip
* 83787a5 feat(coupon): 新增折扣碼
* 268bba0 (origin/main, origin/HEAD) feat(cart): 新增 removeItem
* 5bdb886 (main) feat(shipping): 滿 3000 免運
* b15571e feat(cart): 新增 addItem 與 subtotal
* 5136df4 docs: 新增 README
```

（`Rebasing (1/3)` 這幾行在終端機是同一行不斷覆寫，所以你只會看到最後一行。）

歷史變成一條直線，你的三個 commit 像是「從 Bob 那個 commit 之後才開始做」。最重要的細節：**三個 commit 的 hash 全變了**（`4dcc0a9` → `83787a5`、`1899041` → `943f863`、`a719cf8` → `6076ece`）。

{% mermaid graph LR %}
A["5bdb886<br/>shipping"] --> R["268bba0<br/>removeItem<br/>origin/main"]
A -.-> O1["4dcc0a9<br/>coupon（舊）"] -.-> O2["1899041<br/>wip（舊）"] -.-> O3["a719cf8<br/>fix（舊）"]
R --> N1["83787a5<br/>coupon（新）"] --> N2["943f863<br/>wip（新）"] --> N3["6076ece<br/>fix（新）"]

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef old fill:#f8d7da,stroke:#842029,color:#842029,stroke-dasharray:4 3
classDef fresh fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class A,R base
class O1,O2,O3 old
class N1,N2,N3 fresh
{% endmermaid %}

紅色虛線框是 rebase 之前的三個 commit，綠色是之後的。舊的並沒有被刪掉，只是沒有分支指著它們了（reflog 還記得，下一節會看到）。

## rebase 實際做了什麼

`git rebase origin/main` 做的事可以拆成四步，用 reflog 就能逐步看到：

```bash terminal
git reflog -6
```

```text
6076ece HEAD@{0}: rebase (finish): returning to refs/heads/feature/coupon
6076ece HEAD@{1}: rebase (pick): fix: 補註解
943f863 HEAD@{2}: rebase (pick): wip
83787a5 HEAD@{3}: rebase (pick): feat(coupon): 新增折扣碼
268bba0 HEAD@{4}: rebase (start): checkout origin/main
a719cf8 HEAD@{5}: checkout: moving from try-merge to feature/coupon
```

由下往上讀：

1. **算出要重播的 commit**：`origin/main..HEAD`，也就是「在我這邊、但不在 origin/main 那邊」的三個 commit。
2. **把 HEAD 切到新的起點**（`rebase (start): checkout origin/main`）。此時是分離 HEAD，`feature/coupon` 這個分支還停在舊位置。
3. **逐一重播**（`rebase (pick)`）：每個 commit 取出它「相對於自己 parent 的差異」，套在目前 HEAD 上，產生一個新 commit。這跟 `git cherry-pick` 做的事完全一樣，所以 rebase 常被說成「自動化的 cherry-pick 序列」。
4. **移動分支指標**（`rebase (finish)`）：全部成功後，才把 `feature/coupon` 改指向最後一個新 commit。

因為步驟 4 在最後，rebase 中途失敗（衝突、被中止）不會動到你原本的分支，這也是為什麼 `git rebase --abort` 能完全復原。

### 新 commit 與舊 commit 的差異

比較舊的 `4dcc0a9` 與新的 `83787a5`：

```bash terminal
git cat-file -p 4dcc0a9
echo "----"
git cat-file -p 83787a5
```

```text
tree 7c8d97d73f5445ecd60e38e49f59cdda9b1d8da9
parent 5bdb886e0815d2f4aeb456df3fb8cea0a10a7159
author Loki <loki@example.com> 1797060362 +0800
committer Loki <loki@example.com> 1797060362 +0800

feat(coupon): 新增折扣碼
----
tree 6511766250bcfc1b112e6c11d271ce66685fcb8a
parent 268bba0b8e20cb3161bf44f4ceaf64771f5f2f55
author Loki <loki@example.com> 1797060362 +0800
committer Loki <loki@example.com> 1797060367 +0800

feat(coupon): 新增折扣碼
```

三個地方不同：

- `parent` 從 `5bdb886` 換成 `268bba0`：這是 rebase 的目的。
- `tree` 不同：新 commit 的快照多了 Bob 的 `removeItem`，所以 tree 是另一個。
- `committer` 時間變了（`…362` → `…367`），`author` 時間沒變。作者還是你、時間還是當初寫它的時候，只有「最後一次寫入」的時間更新。

然而「這個 commit 想做的事」（它帶的差異）沒有變。用 `git patch-id` 為差異算一個指紋，兩個 commit 的指紋相同：

```bash terminal
git show 4dcc0a9 | git patch-id
git show 83787a5 | git patch-id
```

```text
ee12f451a1cddad3d88fcabd59bd682b814ef69a 4dcc0a98d94292e61055a841be81fa86fd4cd078
ee12f451a1cddad3d88fcabd59bd682b814ef69a 83787a500d2d044e4314bfeac30ec94bff4b2b6d
```

左邊那串是 patch-id，右邊是 commit hash。patch-id 相同代表「同一個修改」。Git 靠這個機制辨認「這個 commit 在另一邊已經有了」，`git cherry`、`git pull --rebase`、`git cherry-pick` 的「已經套用過」偵測都用它。

### 用 range-diff 看 rebase 前後

`ORIG_HEAD` 是 rebase（以及 merge、reset）在動手前記下的原本位置，拿它跟現在比，可以確認 rebase 有沒有「偷偷改到內容」：

```bash terminal
git range-diff ORIG_HEAD...HEAD
```

```text
-:  ------- > 1:  268bba0 feat(cart): 新增 removeItem
1:  4dcc0a9 = 2:  83787a5 feat(coupon): 新增折扣碼
2:  1899041 = 3:  943f863 wip
3:  a719cf8 = 4:  6076ece fix: 補註解
```

`=` 代表兩邊的差異完全相同。Bob 的 `removeItem` 出現在右邊，因為新的歷史多帶了這個 commit。如果 rebase 時你手動解過衝突，這裡會顯示 `!` 並且列出差異變了什麼，是 rebase 之後 code review 用的好工具。

## 重播時的衝突

merge 在最後一次把兩邊接起來，只會發生一次衝突；rebase 是「一個 commit 一個 commit 重播」，**每個 commit 都可能各自衝突**，要逐個解決。

情境：你另開 `feature/free-shipping`，把免運門檻降到 1500，同時 Bob 把 `main` 的門檻改成 2000。你的分支有兩個 commit：一個改 `shipping.js`、一個改 `README.md`。

```bash terminal
cd ~/lab/shop
git switch -c feature/free-shipping origin/main

sed -i.bak 's/3000/1500/' shipping.js && rm shipping.js.bak
git commit -am "feat(shipping): 免運門檻降為 1500"

printf '\n免運門檻：訂單小計滿 1500。\n' >> README.md
git commit -am "docs: 說明免運規則"
```

Bob 在同一行改成 2000 並推送：

```bash terminal
cd ~/lab/shop-bob && git pull
sed -i.bak 's/3000/2000/' shipping.js && rm shipping.js.bak
git commit -am "feat(shipping): 免運門檻調為 2000" && git push origin main
```

你抓下來並 rebase：

```bash terminal
cd ~/lab/shop
git fetch
git rebase origin/main
```

```text
Rebasing (1/2)
Auto-merging shipping.js
CONFLICT (content): Merge conflict in shipping.js
error: could not apply a50dade... feat(shipping): 免運門檻降為 1500
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
Could not apply a50dade... # feat(shipping): 免運門檻降為 1500
```

rebase 停在第一個 commit。`git status` 會告訴你確切位置：

```bash terminal
git status
```

```text
interactive rebase in progress; onto 9464713
Last command done (1 command done):
   pick a50dade # feat(shipping): 免運門檻降為 1500
Next command to do (1 remaining command):
   pick 4893648 # docs: 說明免運規則
  (use "git rebase --edit-todo" to view and edit)
You are currently rebasing branch 'feature/free-shipping' on '9464713'.
  (fix conflicts and then run "git rebase --continue")
  (use "git rebase --skip" to skip this patch)
  (use "git rebase --abort" to check out the original branch)

Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
	both modified:   shipping.js

no changes added to commit (use "git add" and/or "git commit -a")
```

第一行寫的是 `interactive rebase in progress`，即使你沒有加 `-i`：新版 Git 不論有沒有互動，rebase 內部都是同一套「待辦清單」機制，下一章會看到那份清單。

打開衝突檔案：

```bash terminal
cat shipping.js
```

```text
// shipping.js —— 運費
function shipping(subtotal) {
<<<<<<< HEAD
  return subtotal >= 2000 ? 0 : 80;
=======
  return subtotal >= 1500 ? 0 : 80;
>>>>>>> a50dade (feat(shipping): 免運門檻降為 1500)
}

module.exports = { shipping };
```

{% note warning %}
**rebase 時，HEAD 與你的 commit 的位置跟 merge 相反**
`<<<<<<< HEAD` 到 `=======` 之間是「已經在新起點上的內容」（Bob 的 2000），`=======` 到 `>>>>>>>` 之間才是「正在重播的你的 commit」（1500），標籤上還會寫出那個 commit 的 hash 與訊息。merge 時剛好相反（HEAD 是你自己）。所以 rebase 衝突時，`git checkout --ours` 是對方的版本、`--theirs` 才是你的；覺得混亂就直接看標籤上的 hash 與訊息。
{% endnote %}

這次決定採用你的 1500。編輯成想要的內容、`git add`、繼續：

```bash terminal
cat > shipping.js <<'EOF'
// shipping.js —— 運費
function shipping(subtotal) {
  return subtotal >= 1500 ? 0 : 80;
}

module.exports = { shipping };
EOF
git add shipping.js
git rebase --continue
git log --oneline --graph --decorate -5
```

```text
[detached HEAD bf25a76] feat(shipping): 免運門檻降為 1500
 1 file changed, 1 insertion(+), 1 deletion(-)
Rebasing (2/2)
Successfully rebased and updated refs/heads/feature/free-shipping.
* df40a44 (HEAD -> feature/free-shipping) docs: 說明免運規則
* bf25a76 feat(shipping): 免運門檻降為 1500
* 9464713 (origin/main, origin/HEAD) feat(shipping): 免運門檻調為 2000
* 268bba0 feat(cart): 新增 removeItem
* 5bdb886 (main) feat(shipping): 滿 3000 免運
```

第二個 commit（改 README）沒衝突，自動重播完。流程中有三個出口：

- `git rebase --continue`：衝突解完、`git add` 之後繼續。若 `git add` 後兩邊差異完全消失（這個 commit 變成空的），Git 會停下來提示你用 `--skip`。
- `git rebase --skip`：不要這個 commit（等於從歷史中拿掉）。
- `git rebase --abort`：全部放棄，回到 rebase 之前。因為分支指標在最後才移動，這是完全無損的：在衝突停住時執行它，`git status -sb` 會馬上回到 `## feature/free-shipping`，兩個 commit 的 hash 與內容都沒變；想繼續時再 `git rebase origin/main` 一次，會再停在同一個衝突。

如果同一類衝突要一再重解（長壽分支反覆 rebase），可以研究 `git config rerere.enabled true`：讓 Git 記住你怎麼解過某個衝突，下次遇到同樣的自動套用。細節見官方文件的 rerere 說明。

## 搬動分支的起點：--onto 與 --update-refs

一般的 `git rebase 新起點` 假設「你的分支從哪裡開始」由 Git 自己找（跟新起點的共同祖先）。但有些情境 Git 找出來的起點不是你要的。

### 疊在別人分支上的分支

情境：你開了 `feature/coupon` 做折扣碼後端，然後在它上面開了 `feature/coupon-ui` 做輸入框。後端那條在 GitHub 上用 squash merge 併進 `main`，**三個 commit 被壓成一個全新的 commit**。現在你的 UI 分支要接到新的 `main` 上。

重新 clone 一份乾淨的環境，準備兩條疊起來的分支：

```bash terminal
cd ~/lab && rm -rf shop shop-bob
git clone shop.git shop && git clone shop.git shop-bob
cd shop

git switch -c feature/coupon
cat > coupon.js <<'EOF'
// coupon.js —— 折扣碼
const coupons = { WELCOME100: 100, SPRING200: 200 };

function discount(code) {
  return coupons[code] || 0;
}

module.exports = { discount };
EOF
git add coupon.js && git commit -m "feat(coupon): 新增折扣碼"
sed -i.bak 's/SPRING200: 200/SPRING200: 200, VIP500: 500/' coupon.js && rm coupon.js.bak
git commit -am "wip"
sed -i.bak 's/折扣碼$/折扣碼（Coupon）/' coupon.js && rm coupon.js.bak
git commit -am "fix: 補註解"

git switch -c feature/coupon-ui
cat > coupon-ui.js <<'EOF'
// coupon-ui.js —— 折扣碼輸入框
function renderCouponBox(el) {
  el.innerHTML = '<input placeholder="輸入折扣碼"><button>套用</button>';
}

module.exports = { renderCouponBox };
EOF
git add coupon-ui.js && git commit -m "feat(coupon-ui): 新增折扣碼輸入框"
printf '\n// 套用後顯示折抵金額\n' >> coupon-ui.js
git commit -am "feat(coupon-ui): 顯示折抵金額"
```

同事把後端以「一個 commit」的方式併進 `main`（用複製檔案模擬 squash merge）：

```bash terminal
cd ~/lab/shop-bob
cp ../shop/coupon.js .
git add coupon.js && git commit -m "feat(coupon): 新增折扣碼 (#12)" && git push origin main

cd ~/lab/shop && git fetch
git log --oneline --graph --decorate --all
```

```text
* 699b3b7 (HEAD -> feature/coupon-ui) feat(coupon-ui): 顯示折抵金額
* ca5475f feat(coupon-ui): 新增折扣碼輸入框
* 8990407 (feature/coupon) fix: 補註解
* 8ebfeea wip
* 81c935b feat(coupon): 新增折扣碼
| * 30a66a4 (origin/main, origin/HEAD) feat(coupon): 新增折扣碼 (#12)
|/  
* 9464713 (main) feat(shipping): 免運門檻調為 2000
```

（為了版面只留下分叉附近的幾行，更早的歷史省略。）

先看「直覺的」錯誤寫法：

```bash terminal
git rebase origin/main
```

```text
Rebasing (1/5)
Auto-merging coupon.js
CONFLICT (add/add): Merge conflict in coupon.js
error: could not apply 81c935b... feat(coupon): 新增折扣碼
…
```

要重播的是 5 個 commit，不是 2 個。因為 `origin/main..feature/coupon-ui` 包含了舊版的三個折扣碼 commit，而這三個在 `origin/main` 上已經以另一個 commit（內容相同但 hash 與 patch-id 都不同）存在，於是 `coupon.js` 變成兩邊都新增（`add/add`）的衝突。先 `git rebase --abort` 退出。

Git 不知道「後端那三個 commit 已經被壓進 `main`」，因為 squash 後的 commit 與原本三個沒有任何血緣或 patch-id 的對應。你得明確告訴它：起點在 `feature/coupon`，**只搬它上面的東西。**

```bash terminal
git rebase --abort
git rebase --onto origin/main feature/coupon feature/coupon-ui
git log --oneline --graph --decorate --all
```

```text
Rebasing (1/2)
Rebasing (2/2)
Successfully rebased and updated refs/heads/feature/coupon-ui.
* cb49615 (HEAD -> feature/coupon-ui) feat(coupon-ui): 顯示折抵金額
* f1c38be feat(coupon-ui): 新增折扣碼輸入框
* 30a66a4 (origin/main, origin/HEAD) feat(coupon): 新增折扣碼 (#12)
| * 8990407 (feature/coupon) fix: 補註解
| * 8ebfeea wip
| * 81c935b feat(coupon): 新增折扣碼
|/  
* 9464713 (main) feat(shipping): 免運門檻調為 2000
```

`git rebase --onto <新起點> <舊起點> <要搬的分支>` 的三個參數：

- `--onto origin/main`：搬到這裡。
- `feature/coupon`（舊起點）：只搬「舊起點之後」的 commit，也就是 `feature/coupon..feature/coupon-ui`，這兩個 UI commit。
- `feature/coupon-ui`：要被搬動的分支；省略時是目前分支。

這個形式也用在「把某段 commit 整個切出來接到別處」、「刪掉歷史中間的一段」（`--onto A B` 把 B 之後接回 A，B 到 A 之間就被跳過）。

### 一次搬動一整疊分支：--update-refs

如果你有一串疊在一起的分支（`feature/coupon-ui-base` 上疊 `feature/coupon-ui`），對最上面那條做 rebase 時，下面那幾條不會跟著動，得一條一條再 rebase 一遍。加上 `--update-refs`，Git 會順便把中間那些指向被重播 commit 的分支也更新：

```bash terminal
# 讓一條中間分支停在第一個 UI commit
git branch feature/coupon-ui-base HEAD~1

# 同事再推一個 commit 到 main
cd ~/lab/shop-bob && git pull
printf '\n## 開發\n\n```bash\nnode cart.js\n```\n' >> README.md
git commit -am "docs: 補開發說明" && git push origin main

cd ~/lab/shop && git fetch
git rebase --update-refs origin/main
git log --oneline --graph --decorate -5
```

```text
Rebasing (1/3)
Rebasing (2/3)
Rebasing (3/3)
Successfully rebased and updated refs/heads/feature/coupon-ui.
Updated the following refs with --update-refs:
	refs/heads/feature/coupon-ui-base
* 3548156 (HEAD -> feature/coupon-ui) feat(coupon-ui): 顯示折抵金額
* e9f741a (feature/coupon-ui-base) feat(coupon-ui): 新增折扣碼輸入框
* 666e1e8 (origin/main, origin/HEAD) docs: 補開發說明
* 30a66a4 feat(coupon): 新增折扣碼 (#12)
* 9464713 (main) feat(shipping): 免運門檻調為 2000
```

進度顯示 `(1/3)` 到 `(3/3)`，但實際重播的 commit 只有兩個：待辦清單裡還有一行 `update-ref refs/heads/feature/coupon-ui-base`，標記「重播到這裡時，把這條分支指過來」，它也佔一格。結果是 `feature/coupon-ui-base` 與 `feature/coupon-ui` 一起接到最新的 `origin/main` 上，疊起來的形狀沒有變。想長期啟用，用 `git config --global rebase.updateRefs true`。

## 重播產生新 commit 的後果

到這裡，rebase 的本質已經看到：**它是在新起點上重播一串 commit，所有重播出來的 commit 都有新的 hash。** 舊的 commit 還在物件庫裡，只是沒有分支指著；新的是另一組物件。這個事實決定了它的使用規則：只要這串 commit 還沒有別人依賴，重播就是私人的事，怎麼整理都安全；一旦推送出去、別人以它為基礎做事，重播就會讓兩邊的歷史對不上。下一章先講怎麼用互動式 rebase 整理那串 commit，再講整理完推送時的風險。

# 整理歷史與推送

互動式 rebase 讓你在重播之前，先編輯「要重播哪些 commit、怎麼重播」：合併雜訊 commit、刪掉除錯用的、改訊息、調順序、把一個 commit 拆成兩個。整理完要推到遠端時，才是 rebase 最容易出事故的地方，這一章把兩件事都講完。

## 互動式 rebase 與待辦清單

這一章從乾淨的 clone 開始，做一個發票功能的分支 `feature/invoice`：三個 commit，內容是一個像樣的開頭、一個 `wip`、一個補註解。

```bash terminal
cd ~/lab && rm -rf shop shop-bob
git clone shop.git shop && git clone shop.git shop-bob
cd shop
git switch -c feature/invoice

cat > invoice.js <<'EOF'
// invoice.js —— 發票
const { subtotal } = require('./cart.js');
const { shipping } = require('./shipping.js');

function total() {
  return subtotal() + shipping(subtotal());
}

module.exports = { total };
EOF
git add invoice.js && git commit -m "feat(invoice): 新增訂單總額"

python3 - <<'EOF'
p='invoice.js'; s=open(p).read()
s=s.replace("module.exports = { total };","function format(amount) {\n  return `NT$ ${amount}`;\n}\n\nmodule.exports = { total, format };")
open(p,'w').write(s)
EOF
git commit -am "wip"

sed -i.bak 's/發票$/發票（Invoice）/' invoice.js && rm invoice.js.bak
git commit -am "fix: 補註解"
```

`git rebase -i`（`--interactive`）在重播之前先把待辦清單交給編輯器。為了看清楚這份清單長什麼樣子，用一個「只把清單印出來、不修改」的編輯器 `cat`：

```bash terminal
GIT_SEQUENCE_EDITOR=cat git rebase -i origin/main
```

```text
pick b79dc9b # feat(invoice): 新增訂單總額
pick 071c23a # wip
pick f1519bd # fix: 補註解

# Rebase 666e1e8..f1519bd onto 666e1e8 (3 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
#                    commit's log message, unless -C is used, in which case
#                    keep only this commit's message; -c is same as -C but
#                    opens the editor
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
#         create a merge commit using the original merge commit's
#         message (or the oneline, if no original merge commit was
#         specified); use -c <commit> to reword the commit message
# u, update-ref <ref> = track a placeholder for the <ref> to be updated
#                       to this position in the new commits. The <ref> is
#                       updated at the end of the rebase
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
```

這個示範因為 `cat` 沒有改任何東西，rebase 之後歷史原封不動地重播了一遍（因為起點沒變，產生的 commit 甚至與原本相同）。清單的規則只有幾條，卻是互動式 rebase 的全部：

- 每一行是 `指令 hash # 訊息`，**由上而下執行**，所以最舊的 commit 在最上面（跟 `git log` 相反）。
- 你可以改指令、改順序、刪掉一行。**刪掉一行等於丟掉那個 commit**；整份清單刪光則中止 rebase。
- 清單裡的 hash 是**舊**的 commit，rebase 完成後會是新的 hash。

常用的指令：

- `pick`：照用。
- `reword`：用這個 commit，但停下來讓你改訊息。
- `edit`：套用後停下來，讓你修改內容、拆 commit，再 `git rebase --continue`。
- `squash`：併進前一個 commit，兩個訊息接在一起再讓你編輯。
- `fixup`：併進前一個 commit，**丟掉**這個 commit 的訊息。
- `drop`：直接刪掉。
- `exec`：執行一條 shell 指令，失敗就停下來。
- `break`：在這裡暫停（之後 `git rebase --continue`）。

### 非互動式地改待辦清單：GIT_SEQUENCE_EDITOR

教學與自動化腳本裡不能手動開編輯器，Git 提供兩個環境變數控制「誰來編輯」：

- `GIT_SEQUENCE_EDITOR`：編輯**待辦清單**的程式。Git 會把待辦檔案的路徑當成最後一個參數傳給它。
- `GIT_EDITOR`：編輯 **commit 訊息**的程式（`reword`、`squash` 合併訊息時會用到）。

這兩個值可以是任何程式：`cat`（只看）、`true`（什麼都不改、直接通過）、`sed`（用指令改某幾行）、甚至一段 shell 函式。日常手動整理時，這兩個變數都不用設，Git 會開你設定的編輯器（`core.editor`），你在編輯器裡改完存檔就好；用變數是為了「一行指令做完整理」與可重現的示範。

下面的示範都以同樣的 4 個 commit 為起點（三個 commit 加上一個除錯用的），每個示範結束後用 `git reset --hard ORIG_HEAD` 退回原樣。先加那個除錯 commit：

```bash terminal
sed -i.bak 's|^function total() {|function total() {\n  console.log("debug");|' invoice.js && rm invoice.js.bak
git commit -am "debug: 印出除錯訊息"
git log --oneline -4
```

```text
c75ee84 debug: 印出除錯訊息
f1519bd fix: 補註解
071c23a wip
b79dc9b feat(invoice): 新增訂單總額
```

### 合併與丟棄：squash、fixup、drop

目標：把 `wip` 與 `fix: 補註解` 併進第一個 commit，並丟掉 `debug`。用 `sed` 把第 2、3 行的 `pick` 換成 `fixup`、第 4 行換成 `drop`：

```bash terminal
GIT_SEQUENCE_EDITOR="sed -i.bak -e '2s/^pick/fixup/' -e '3s/^pick/fixup/' -e '4s/^pick/drop/'" git rebase -i HEAD~4
git log --oneline --decorate -3
git show --stat --format='%h %s' HEAD
```

```text
Rebasing (3/4)
Rebasing (4/4)
Successfully rebased and updated refs/heads/feature/invoice.
2122880 (HEAD -> feature/invoice) feat(invoice): 新增訂單總額
666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
30a66a4 feat(coupon): 新增折扣碼 (#12)
2122880 feat(invoice): 新增訂單總額

 invoice.js | 13 +++++++++++++
 1 file changed, 13 insertions(+)
```

四個 commit 變成一個，歷史乾淨，檔案內容保留了 `format` 與註解（只有 debug 的 `console.log` 被丟掉）。如果用 `squash` 取代 `fixup`，Git 會把三則訊息接在一起讓你編輯：

```text
feat(invoice): 新增訂單總額

wip

fix: 補註解
```

這種 `wip`、`fix` 的垃圾訊息通常你不想留，所以多數時候用 `fixup`。

想反悔，用 `ORIG_HEAD` 退回去，四個 commit 原封不動（`ORIG_HEAD` 與 reflog 在復原那一章細講）：

```bash terminal
git reset --hard ORIG_HEAD
git log --oneline -4
```

```text
HEAD is now at c75ee84 debug: 印出除錯訊息
c75ee84 debug: 印出除錯訊息
f1519bd fix: 補註解
071c23a wip
b79dc9b feat(invoice): 新增訂單總額
```

### 改訊息：reword

把第一個 commit 的訊息改得更精確。`reword` 會呼叫 `GIT_EDITOR` 來改訊息，這裡用 `sed` 把訊息檔第一行整行換掉：

```bash terminal
GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/reword/'" \
GIT_EDITOR="sed -i.bak '1s/.*/feat(invoice): 新增訂單總額 total/'" \
git rebase -i HEAD~4
git log --oneline -4
```

```text
Successfully rebased and updated refs/heads/feature/invoice.
077f3c2 debug: 印出除錯訊息
a9a3624 fix: 補註解
a26dea5 wip
e53955d feat(invoice): 新增訂單總額 total
```

訊息改了之後，**後面三個 commit 的 hash 也全變了**（`c75ee84` → `077f3c2`、`f1519bd` → `a9a3624`、…）。為了一個錯字去改最舊的 commit 的訊息，代價是整串重寫。這是「Commit 是一個物件」那一節講的 hash 規則的具體例子，也是「不要隨便改已推送的歷史」的原因。確認完退回原樣：

```bash terminal
git reset --hard ORIG_HEAD
```

### 調整順序

順序調整是直接移動待辦清單的行。下面用一個 shell 函式當作 `GIT_SEQUENCE_EDITOR`，把兩行對調（`$1` 是 Git 傳進來的待辦檔路徑）。為了不碰剛才的 commit，另開一個分支，裡面有兩個改不同檔案的 commit：

```bash terminal
git switch -c feature/free-shipping origin/main

sed -i.bak 's/2000/1500/' shipping.js && rm shipping.js.bak
git commit -am "feat(shipping): 免運門檻降為 1500"

printf '\n免運門檻：訂單小計滿 1500。\n' >> README.md
git commit -am "docs: 說明免運規則"

git log --oneline -2
GIT_SEQUENCE_EDITOR='f(){ { sed -n 2p "$1"; sed -n 1p "$1"; } > "$1.new"; mv "$1.new" "$1"; }; f' \
git rebase -i HEAD~2
git log --oneline -3
```

```text
2769fa1 docs: 說明免運規則
c40e8d8 feat(shipping): 免運門檻降為 1500
Successfully rebased and updated refs/heads/feature/free-shipping.
7d0c0d7 feat(shipping): 免運門檻降為 1500
79a7739 docs: 說明免運規則
666e1e8 docs: 補開發說明
```

兩個 commit 改的是不同檔案（`shipping.js` 與 `README.md`），所以對調沒問題。**如果兩個 commit 改的是同一段程式碼，調換順序幾乎一定衝突**，因為每個 commit 的差異是以前一個 commit 的結果為基礎算出來的。確認完退回：

```bash terminal
git reset --hard ORIG_HEAD
```

### 在中途停下來：edit 與拆 commit

`edit` 讓 rebase 停在某個 commit，你可以修改任何東西再繼續。最常見的用途是**把一個做太多事的 commit 拆成兩個**。例如這個 commit 同時改了運費和 README：

```bash terminal
git switch -c feature/mixed origin/main
sed -i.bak 's/>= 2000/>= 1500/' shipping.js && rm shipping.js.bak
printf '\n免運門檻：1500。\n' >> README.md
git commit -am "feat: 調整免運與說明"
echo "// 之後的 commit" >> cart.js && git commit -am "chore(cart): 註解"

GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/edit/'" git rebase -i HEAD~2
```

```text
Rebasing (1/2)
Stopped at eedf08e...  # feat: 調整免運與說明
You can amend the commit now, with

  git commit --amend 

Once you are satisfied with your changes, run

  git rebase --continue
```

此時 HEAD 就停在要拆的 commit 上。用 `git reset HEAD^`（mixed，預設）把這個 commit 退回「工作目錄有修改」的狀態，再分兩次提交：

```bash terminal
git reset HEAD^
git status -sb
git add shipping.js && git commit -m "feat(shipping): 免運門檻降為 1500"
git add README.md && git commit -m "docs: 說明免運門檻"
git rebase --continue
git log --oneline -4
```

```text
## HEAD (no branch)
 M README.md
 M shipping.js
Successfully rebased and updated refs/heads/feature/mixed.
9cf3300 chore(cart): 註解
9831715 docs: 說明免運門檻
ce3ee1e feat(shipping): 免運門檻降為 1500
666e1e8 docs: 補開發說明
```

一個 commit 變兩個，後面的 commit 接在新的最後面。同一個檔案裡需要拆成不同的 commit 時，把 `git add shipping.js` 換成 `git add -p`（逐塊選擇要暫存的修改）。

### 事先標記：commit --fixup 與 --autosquash

很多時候「要併進哪個 commit」在寫 code 的當下就知道了：你正在修改前面某個 commit 的東西。與其事後回想，不如當下標記。回到 `feature/free-shipping`（兩個 commit：先運費、再 README）：

```bash terminal
git switch feature/free-shipping
printf '// 滿額後運費歸零\n' >> shipping.js
git add shipping.js
git commit --fixup HEAD~1
git log --oneline -4
```

```text
a4417ad fixup! feat(shipping): 免運門檻降為 1500
2769fa1 docs: 說明免運規則
c40e8d8 feat(shipping): 免運門檻降為 1500
666e1e8 docs: 補開發說明
```

`--fixup` 產生一個訊息以 `fixup! ` 開頭、後面接目標 commit 訊息的 commit。之後 `rebase -i --autosquash` 會自動把它移到目標 commit 的下方並標成 `fixup`：

```bash terminal
GIT_SEQUENCE_EDITOR=cat git rebase -i --autosquash origin/main
```

```text
pick c40e8d8 # feat(shipping): 免運門檻降為 1500
fixup a4417ad # fixup! feat(shipping): 免運門檻降為 1500
pick 2769fa1 # docs: 說明免運規則
```

清單不需要手動調整，直接存檔就行（這裡 `cat` 只是把它印出來，並原樣放行）。結果：

```bash terminal
git log --oneline -3
```

```text
5a21507 docs: 說明免運規則
1fdc07e feat(shipping): 免運門檻降為 1500
666e1e8 docs: 補開發說明
```

那個補丁已經併進 `feat(shipping): 免運門檻降為 1500`，整個歷史仍然只有兩個 commit。想讓每次互動式 rebase 都自動 autosquash，設定 `git config --global rebase.autoSquash true`。搭配 `git commit --fixup` 之後，「整理 PR 的歷史」就變成一行指令。

### 每個 commit 都要通過檢查：exec

`exec` 讓 rebase 在每個 commit 重播完之後執行一條指令，失敗就停下來。`git rebase -x "指令"` 是「在每個 commit 之後插入一行 `exec 指令`」的簡寫。這是**確認整串 commit 每一個都能單獨通過檢查**的方法，對之後用 bisect 找問題尤其重要：中間有壞掉的 commit，bisect 就會被誤導。

```bash terminal
git switch -c feature/coupon-ui origin/main
cat > coupon-ui.js <<'EOF'
// coupon-ui.js —— 折扣碼輸入框
function renderCouponBox(el) {
  el.innerHTML = '<input placeholder="輸入折扣碼"><button>套用</button>';
}

module.exports = { renderCouponBox };
EOF
git add coupon-ui.js && git commit -m "feat(coupon-ui): 新增折扣碼輸入框"
printf '\n// 套用後顯示折抵金額\n' >> coupon-ui.js
git commit -am "feat(coupon-ui): 顯示折抵金額"
printf 'function broken( {\n' >> coupon-ui.js
git commit -am "wip: 半途的實驗"
sed -i.bak '/function broken/d' coupon-ui.js && rm coupon-ui.js.bak
git commit -am "fix: 移除實驗程式"

git rebase -x "node --check coupon-ui.js" origin/main
```

```text
Rebasing (2/8)
Executing: node --check coupon-ui.js
Rebasing (3/8)
Rebasing (4/8)
Executing: node --check coupon-ui.js
Rebasing (5/8)
Rebasing (6/8)
Executing: node --check coupon-ui.js
~/lab/shop/coupon-ui.js:10

SyntaxError: Unexpected end of input
    at wrapSafe (node:internal/modules/cjs/loader:1861:18)
    at checkSyntax (node:internal/main/check_syntax:88:3)

Node.js v24.21.0
warning: execution failed: node --check coupon-ui.js
You can fix the problem, and then run

  git rebase --continue
```

四個 commit 裡，第三個（`wip: 半途的實驗`）語法不通過，rebase 在這裡停下。第四個 commit 雖然把它修好了，最後的結果能跑，但第三個 commit 單獨 checkout 出來仍然是壞的。你可以在這裡修好它（改檔案、`git commit --amend`、`git rebase --continue`），或把它併進下一個 commit。這次只是要看警示，所以：

```bash terminal
git rebase --abort
```

進度行的 `(6/8)` 是因為待辦清單有 8 行：4 個 `pick` 與 4 個 `exec`。

{% note info %}
**一組實用的整理順序**
整理一支要送 PR 的分支時，順序通常是：先 `git fetch`，再 `git rebase -i --autosquash origin/main` 整理（squash、reword、drop、拆 commit）；整理完用 `git rebase -x "你的測試指令" origin/main` 確認每個 commit 都過；最後 `git push --force-with-lease`。
{% endnote %}

## 推送改寫過的歷史：--force-with-lease

rebase 之後分支上的 commit 全是新的。如果這個分支**已經推送過**，遠端那份還是舊的，兩邊從某個點起分叉了，普通的 `git push` 會被拒絕。要讓遠端接受，你必須「強制推送」。強制推送有兩種，差別就是這一節的主題。

### 情境：你與 Bob 同時在 feature/invoice 上工作

準備環境：你做兩個 commit 推到遠端，Bob 抓下來在上面再加一個，也推上去。

```bash terminal
cd ~/lab && rm -rf shop shop-bob
git clone shop.git shop && git clone shop.git shop-bob

# 你：發票兩個 commit，推到遠端並設定追蹤
cd ~/lab/shop
git switch -c feature/invoice
cat > invoice.js <<'EOF'
// invoice.js —— 發票
const { subtotal } = require('./cart.js');
const { shipping } = require('./shipping.js');

function total() {
  return subtotal() + shipping(subtotal());
}

module.exports = { total };
EOF
git add invoice.js && git commit -m "feat(invoice): 新增訂單總額"

python3 - <<'EOF'
p='invoice.js'; s=open(p).read()
s=s.replace("module.exports = { total };","function format(amount) {\n  return `NT$ ${amount}`;\n}\n\nmodule.exports = { total, format };")
open(p,'w').write(s)
EOF
git commit -am "feat(invoice): 新增金額格式化"
git push -u origin feature/invoice

# Bob：抓下來，在上面加一個 commit，推上去
cd ~/lab/shop-bob
git fetch && git switch feature/invoice

python3 - <<'EOF'
p='invoice.js'; s=open(p).read()
s=s.replace("module.exports = { total, format };","function receiptLine(label, amount) {\n  return `${label}：${format(amount)}`;\n}\n\nmodule.exports = { total, format, receiptLine };")
open(p,'w').write(s)
EOF
git commit -am "feat(invoice): 新增收據明細行" && git push
git log --oneline --decorate -4
```

```text
9a32213 (HEAD -> feature/invoice, origin/feature/invoice) feat(invoice): 新增收據明細行
046e9fe feat(invoice): 新增金額格式化
a0fb41e feat(invoice): 新增訂單總額
666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
```

你完全不知道 Bob 推了東西。你覺得自己的兩個 commit 太碎，用互動式 rebase 把它們合成一個：

```bash terminal
cd ~/lab/shop
GIT_SEQUENCE_EDITOR="sed -i.bak '2s/^pick/fixup/'" git rebase -i origin/main
git log --oneline --decorate -3
```

```text
Successfully rebased and updated refs/heads/feature/invoice.
fb3a6bf (HEAD -> feature/invoice) feat(invoice): 新增訂單總額
666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
30a66a4 feat(coupon): 新增折扣碼 (#12)
```

### 普通 push 被擋

```bash terminal
git push
```

```text
To ~/lab/shop.git
 ! [rejected]        feature/invoice -> feature/invoice (fetch first)
error: failed to push some refs to '~/lab/shop.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

遠端這個分支比你知道的多了東西（`fetch first`）。如果你照提示做 `git pull`，會把舊的歷史與你 rebase 過的歷史合併，兩份幾乎一樣的 commit 同時存在。你想做的是「用我的新歷史取代遠端的」，這需要 force。

### --force：不看就蓋掉

`git push --force` 的意思是「不管遠端現在是什麼，把它設成我的」。如果你執行了它，遠端的 `feature/invoice` 會被改成你的 `fb3a6bf`，Bob 的 `9a32213` 被蓋掉，而且 Git 不會提醒你有一個你沒看過的 commit 被丟掉。

### --force-with-lease：有條件地蓋

`--force-with-lease` 是「只有在遠端仍然是我上次看到的樣子時，才覆蓋」。「上次看到的樣子」指的是你本機的 `origin/feature/invoice`（遠端追蹤分支）記錄的位置。你上次推送後，遠端在 `046e9fe`；現在遠端在 `9a32213`，兩者不同，推送被擋：

```bash terminal
git push --force-with-lease
```

```text
To ~/lab/shop.git
 ! [rejected]        feature/invoice -> feature/invoice (stale info)
error: failed to push some refs to '~/lab/shop.git'
```

`stale info`（資訊已過期）就是租約被打破：有人在你不知道的時候動過遠端。你得先 `git fetch` 看看發生什麼事，再決定怎麼處理。這比 `--force` 安全得多。

### 租約的盲點：fetch 之後再推

但如果你先 `git fetch`，`origin/feature/invoice` 就更新成 Bob 的 `9a32213`；這時「我上次看到的樣子」＝「遠端現在的樣子」，租約條件成立，推送就會通過，Bob 的 commit 還是被蓋掉：

```bash terminal
git fetch
git log --oneline --graph --decorate --all -5
```

```text
From ~/lab/shop
   046e9fe..9a32213  feature/invoice -> origin/feature/invoice
* fb3a6bf (HEAD -> feature/invoice) feat(invoice): 新增訂單總額
| * 9a32213 (origin/feature/invoice) feat(invoice): 新增收據明細行
| * 046e9fe feat(invoice): 新增金額格式化
| * a0fb41e feat(invoice): 新增訂單總額
|/  
* 666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
```

你「能看到」Bob 的 commit，但如果你只是習慣性執行 `git fetch && git push --force-with-lease`（或編輯器每隔幾分鐘自動 fetch），租約會悄悄跟著更新，從頭到尾沒人真的讀過那個 commit。要補上這個洞，加上 `--force-if-includes`：它要求「遠端追蹤分支現在指到的 commit，必須已經被你本機這個分支整合過（出現在它的 reflog 裡）」：

```bash terminal
git push --force-with-lease --force-if-includes
```

```text
To ~/lab/shop.git
 ! [rejected]        feature/invoice -> feature/invoice (remote ref updated since checkout)
error: failed to push some refs to '~/lab/shop.git'
hint: Updates were rejected because the tip of the remote-tracking branch has
hint: been updated since the last checkout. If you want to integrate the
hint: remote changes, use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

`9a32213` 從來沒進過你本機分支的歷史，所以被擋下。這兩個旗標合起來才是安全的做法。想變成習慣，可以設一個別名：`git config --global alias.pushf "push --force-with-lease --force-if-includes"`。

### 事故：真的蓋掉之後

為了看「蓋掉之後」會發生什麼事，假設你只用了 `--force-with-lease`（沒有 `--force-if-includes`）：

```bash terminal
git push --force-with-lease
```

```text
To ~/lab/shop.git
 + 9a32213...fb3a6bf feature/invoice -> feature/invoice (forced update)
```

`+` 與 `forced update` 表示遠端被強制改寫。接著 Bob 照平常習慣 `git fetch`，看到狀態：

```bash terminal
cd ~/lab/shop-bob
git fetch
git status -sb | head -1
git log --oneline --graph --decorate --all -5
```

```text
From ~/lab/shop
 + 9a32213...fb3a6bf feature/invoice -> origin/feature/invoice  (forced update)
## feature/invoice...origin/feature/invoice [ahead 3, behind 1]
* 9a32213 (HEAD -> feature/invoice) feat(invoice): 新增收據明細行
* 046e9fe feat(invoice): 新增金額格式化
* a0fb41e feat(invoice): 新增訂單總額
| * fb3a6bf (origin/feature/invoice) feat(invoice): 新增訂單總額
|/  
* 666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
```

Bob 看到 `ahead 3, behind 1`：他有 3 個遠端沒有的 commit，遠端有 1 個他沒有的。其中前兩個（`a0fb41e`、`046e9fe`）其實是你那兩個 commit 的舊版本，只是 hash 不同，Git 不認為它們是同一個。如果 Bob 順手執行 `git pull --rebase`，更糟：

```bash terminal
git pull --rebase
git log --oneline --graph --decorate -3
```

```text
Successfully rebased and updated refs/heads/feature/invoice.
* fb3a6bf (HEAD -> feature/invoice, origin/feature/invoice) feat(invoice): 新增訂單總額
* 666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
* 30a66a4 feat(coupon): 新增折扣碼 (#12)
```

Bob 的 `新增收據明細行` 消失了，連他自己的分支上也沒有了，而且 Git 回報「成功」。原因是 `git pull --rebase` 預設會找出「你本機這個分支，是從遠端追蹤分支的哪個舊位置長出來的」（用遠端追蹤分支的 reflog 找 fork point），然後只重播那個位置之後的 commit。Bob 的三個 commit 都不在 fork point 之後（`9a32213` 就是舊的遠端 tip），被判定為「早就在遠端了，不需重播」。

這個 commit 並沒有真的消失，Bob 的本機 reflog 還記得，復原那一章會從這個狀態接下去把它救回來。

### 這件事帶出的規則

- 只改寫「還沒有別人依賴」的歷史。自己的 feature 分支、沒推送過的 commit，隨便 rebase；已經 push 且有其他人抓走、或其他分支疊在它上面的歷史，改寫前先溝通。
- `main`、`develop`、`release/*` 這類共用分支永遠不改寫，通常也在遠端設定保護規則（GitHub 的 branch protection）擋住 force push。
- 必須強制推送時，用 `--force-with-lease`（最好再加 `--force-if-includes`），永遠不要裸用 `--force`。
- 改寫之前先 `git fetch`，並且**看一眼** `git log HEAD..origin/分支名`，確認遠端沒有你不知道的東西。

## merge 與 rebase 怎麼選

兩者不是對立：同一個工作流程常常兩者並用。決策規則：

- 要整合的是「我自己的分支，還沒被別人依賴」，想讓歷史乾淨 → 用 rebase（整理自己的歷史、接上最新的 main）。
- 要整合的是「共用分支」，或歷史已經被別人依賴 → 用 merge，歷史會保留真實的分叉；它不改任何既有 commit，所以也最安全。
- 要把 feature 分支併進 `main` 時：團隊偏好線性歷史就用 squash merge 或 rebase merge（GitHub 的選項）；想完整保留分支輪廓就用 merge commit（`--no-ff`）。這是團隊約定，不是技術優劣。
- 日常同步遠端：`git pull --rebase` 讓你本機尚未推送的 commit 疊在最新的遠端上，避免產生一堆沒意義的 `Merge branch 'main' of …`。想預設如此：`git config --global pull.rebase true`。

不要期待的事：

- rebase 不會讓歷史變「正確」，它只是讓歷史變「乾淨」；merge 的歷史雜亂但真實，兩者都是合法的記錄。
- rebase 不能讓衝突消失。它只是把衝突攤在每個 commit 上逐個解，所以 commit 越多、解的次數越多；有大量衝突的長壽分支，用一次 merge 反而最省事。
- 不能「rebase 完再 force push 就沒事」。force push 是把風險轉嫁給所有抓過這個分支的人。

# cherry-pick：只撿某個 commit

merge 與 rebase 都是整條分支的搬運；cherry-pick 是**複製單一 commit 的修改**到目前分支，產生一個內容相同、hash 不同的新 commit。

## 撿一個修正到 release 分支

情境：你在 `feature/cart-tools` 一口氣做了三件事：新增 `clear`、修正「數量為 0 時仍能加入」的 bug、新增 `itemCount`。其中修正 bug 那個 commit，正式環境的 `release/1.0` 現在就需要，但另外兩個功能還沒準備好上線。

```bash terminal
cd ~/lab && rm -rf shop && git clone shop.git shop && cd shop
git branch release/1.0                 # release/1.0 此時與 main 同一點
git switch -c feature/cart-tools

python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("module.exports = { addItem, removeItem, subtotal };","function clear() {\n  items.length = 0;\n}\n\nmodule.exports = { addItem, removeItem, subtotal, clear };")
open(p,'w').write(s)
EOF
git commit -am "feat(cart): 新增 clear 清空購物車"

python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("function addItem(sku, price, qty = 1) {\n  items.push","function addItem(sku, price, qty = 1) {\n  if (qty <= 0) return;\n  items.push")
open(p,'w').write(s)
EOF
git commit -am "fix(cart): 數量小於等於 0 時不加入"

python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("module.exports = { addItem, removeItem, subtotal, clear };","function itemCount() {\n  return items.reduce((n, i) => n + i.qty, 0);\n}\n\nmodule.exports = { addItem, removeItem, subtotal, clear, itemCount };")
open(p,'w').write(s)
EOF
git commit -am "feat(cart): 新增 itemCount"

git log --oneline --graph --decorate --all -5
```

```text
* 23e2a5b (HEAD -> feature/cart-tools) feat(cart): 新增 itemCount
* 10556e5 fix(cart): 數量小於等於 0 時不加入
* aa8d21c feat(cart): 新增 clear 清空購物車
* 666e1e8 (origin/main, origin/HEAD, release/1.0, main) docs: 補開發說明
* 30a66a4 feat(coupon): 新增折扣碼 (#12)
```

（改檔案這裡用 Python 的字串取代，是因為要改的是多行；你也可以直接用編輯器改。）

切到 `release/1.0`，撿那個修正：

```bash terminal
git switch release/1.0
git cherry-pick 10556e5
git log --oneline --graph --decorate --all -5
```

```text
Auto-merging cart.js
[release/1.0 4f370fe] fix(cart): 數量小於等於 0 時不加入
 Date: Sat Dec 12 15:29:23 2026 +0800
 1 file changed, 1 insertion(+)
* 4f370fe (HEAD -> release/1.0) fix(cart): 數量小於等於 0 時不加入
| * 23e2a5b (feature/cart-tools) feat(cart): 新增 itemCount
| * 10556e5 fix(cart): 數量小於等於 0 時不加入
| * aa8d21c feat(cart): 新增 clear 清空購物車
|/  
* 666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
```

`release/1.0` 多了一個新 commit `4f370fe`，訊息與修改跟 `10556e5` 相同，但它是另一個物件。看它的原始內容：

```bash terminal
git cat-file -p HEAD
```

```text
tree 78c097e7985fcaab574eb005dde2058dcbd302b4
parent 666e1e872de6c8507bb74af8e16d9c2f6b9bc921
author Loki <loki@example.com> 1797060563 +0800
committer Loki <loki@example.com> 1797060567 +0800

fix(cart): 數量小於等於 0 時不加入
```

`parent` 是 `release/1.0` 原本的 tip，`author` 時間是原 commit 的時間、`committer` 是現在。這跟 rebase 重播出來的 commit 一模一樣：cherry-pick 就是 rebase 每一步做的事。

## 依賴與衝突

cherry-pick 取的是「這個 commit 相對於它自己 parent 的差異」。如果這個差異依賴它 parent 才有的東西，單獨套用就會衝突。現在試著把 `itemCount` 那個 commit 撿到 `release/1.0`：

```bash terminal
git cherry-pick 23e2a5b
git status -sb
cat cart.js
```

```text
Auto-merging cart.js
CONFLICT (content): Merge conflict in cart.js
error: could not apply 23e2a5b... feat(cart): 新增 itemCount
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
## release/1.0
UU cart.js
// cart.js —— 購物車
const items = [];

function addItem(sku, price, qty = 1) {
  if (qty <= 0) return;
  items.push({ sku, price, qty });
}

function removeItem(sku) {
  const i = items.findIndex((x) => x.sku === sku);
  if (i >= 0) items.splice(i, 1);
}

function subtotal() {
  return items.reduce((sum, i) => sum + i.price * i.qty, 0);
}

<<<<<<< HEAD
module.exports = { addItem, removeItem, subtotal };
=======
function clear() {
  items.length = 0;
}

function itemCount() {
  return items.reduce((n, i) => n + i.qty, 0);
}

module.exports = { addItem, removeItem, subtotal, clear, itemCount };
>>>>>>> 23e2a5b (feat(cart): 新增 itemCount)
```

衝突的原因一眼就看得到：`itemCount` 的修改把 `module.exports` 那行從「帶 `clear`」改成「帶 `clear, itemCount`」，而 `release/1.0` 根本沒有 `clear`。cherry-pick 把這個衝突交給你解決，解法有三種：

- 放棄這個 commit：`git cherry-pick --abort`，回到撿之前的狀態。
- 先撿它所依賴的 commit（`clear`）再撿這個：`git cherry-pick aa8d21c 23e2a5b`，等於把兩個 commit 都搬過去。
- 手動編輯成想要的樣子，`git add cart.js`，`git cherry-pick --continue`。

這裡 `itemCount` 其實屬於還沒準備好的功能，所以選擇放棄：

```bash terminal
git cherry-pick --abort
git status -sb
```

```text
## release/1.0
```

{% note warning %}
**cherry-pick 不保證結果正確，只保證沒有文字衝突**
即使 cherry-pick 順利沒有衝突，撿過來的修改也可能因為依賴缺少的東西而語意上壞掉（例如撿到呼叫了尚未存在的函式）。撿完之後仍然要跑測試。這也是「小而獨立的 commit」重要的原因：每個 commit 只做一件事，才能被單獨撿走。
{% endnote %}

## 範圍、-x 與 --no-commit

幾個常用的變化：

- 撿一個範圍：`git cherry-pick A..B`，按順序撿 A 之後到 B（含 B，不含 A）。只有一個 commit 時省略範圍符號。
- 撿的時候留下來源記錄：`git cherry-pick -x 某hash` 會在訊息最後加上 `(cherry picked from commit …)`，日後追查「這個 commit 從哪來」時很有用。
- 先不要 commit：`git cherry-pick --no-commit A B`（簡寫 `-n`）把修改套用到工作目錄並暫存，不產生 commit，讓你把多個 commit 合併成一個提交，或進一步修改。
- 撿 merge commit：要用 `-m 1` 指定以第幾個 parent 為基準（通常是 1，代表主線）。

先看 `-x`：

```bash terminal
git cherry-pick -x aa8d21c
git log -1 --format=%B
```

```text
feat(cart): 新增 clear 清空購物車

(cherry picked from commit aa8d21ca2e7b944c7d4362f57e8313dee3635b0e)
```

訊息最後多了一行來源記錄。（`git cherry-pick` 本身的輸出與前面相同，省略。）

下面是 `--no-commit` 一次撿兩個，結果合成一份暫存的修改，沒有新 commit：

```bash terminal
git reset --hard 4f370fe     # 退回只撿過修正的狀態（reset 在復原那一章細講）
git cherry-pick --no-commit aa8d21c 23e2a5b
git status -sb
```

```text
Auto-merging cart.js
## release/1.0
M  cart.js
```

最後看「已經撿過的會怎樣」。撿一整個範圍，其中的修正已經在 `release/1.0` 上了：

```bash terminal
git reset --hard 4f370fe
git cherry-pick 666e1e8..feature/cart-tools
```

```text
Auto-merging cart.js
[release/1.0 d2b61a3] feat(cart): 新增 clear 清空購物車
 Date: Sat Dec 12 15:29:23 2026 +0800
 1 file changed, 5 insertions(+), 1 deletion(-)
The previous cherry-pick is now empty, possibly due to conflict resolution.
If you wish to commit it anyway, use:

    git commit --allow-empty

Otherwise, please use 'git cherry-pick --skip'
On branch release/1.0
You are currently cherry-picking commit 10556e5.
  (all conflicts fixed: run "git cherry-pick --continue")
  (use "git cherry-pick --skip" to skip this patch)
  (use "git cherry-pick --abort" to cancel the cherry-pick operation)

nothing to commit, working tree clean
```

第二個 commit（`10556e5` 的修正）在 `release/1.0` 已經有了，套用之後沒有任何差異，Git 停下來告訴你「這個 commit 變成空的」。選 `git cherry-pick --skip`，剩下的會繼續撿完。

## 撿過之後再 merge 會怎樣

一個擔心：同樣的修正在 `release/1.0` 是 `4f370fe`、在 `feature/cart-tools` 是 `10556e5`，之後把 feature merge 回 release 時會不會重複套用或衝突？可以先看 Git 怎麼比對：

```bash terminal
git reset --hard 4f370fe
git log --left-right --cherry-mark --oneline release/1.0...feature/cart-tools
```

```text
= 4f370fe fix(cart): 數量小於等於 0 時不加入
> 23e2a5b feat(cart): 新增 itemCount
= 10556e5 fix(cart): 數量小於等於 0 時不加入
> aa8d21c feat(cart): 新增 clear 清空購物車
```

`=` 標在 patch-id 相同的 commit（兩邊都有、只是 hash 不同），`>` 是只存在於右邊的。更簡單的版本是 `git cherry -v 目標分支 來源分支`，只問「來源分支上哪些 commit 在目標分支還沒有等價的」：

```bash terminal
git cherry -v release/1.0 feature/cart-tools
```

```text
+ aa8d21ca2e7b944c7d4362f57e8313dee3635b0e feat(cart): 新增 clear 清空購物車
- 10556e552a8ea7f6e6e8f179c716692d165d1739 fix(cart): 數量小於等於 0 時不加入
+ 23e2a5b3a806f76f125e649c4e77a6a6869f0806 feat(cart): 新增 itemCount
```

`+` 是還沒有、`-` 是已經有等價 commit。接著 merge：

```bash terminal
git merge feature/cart-tools -m "Merge feature/cart-tools into release/1.0"
git log --oneline --graph -5
```

```text
Merge made by the 'ort' strategy.
 cart.js | 10 +++++++++-
 1 file changed, 9 insertions(+), 1 deletion(-)
*   a1e0850 Merge feature/cart-tools into release/1.0
|\  
| * 23e2a5b feat(cart): 新增 itemCount
| * 10556e5 fix(cart): 數量小於等於 0 時不加入
| * aa8d21c feat(cart): 新增 clear 清空購物車
* | 4f370fe fix(cart): 數量小於等於 0 時不加入
|/  
* 666e1e8 docs: 補開發說明
```

merge 是以「兩邊的最後狀態對共同祖先」算差異，所以兩邊都做了同樣的修改，不會衝突。歷史裡這個修正出現兩次（兩個 commit），內容只生效一次。這是 cherry-pick 的代價：歷史上有重複的 commit，只靠訊息或 `-x` 記錄追溯。

## cherry-pick 與其他做法怎麼選

- 只需要某一兩個獨立的修正（hotfix 到舊版、把誤放在錯誤分支的 commit 搬過來）→ cherry-pick。
- 需要一整條分支的內容 → merge 或 rebase，不要用 cherry-pick 一個個撿（容易漏、也留下重複歷史）。
- commit 在別人的 PR 或 fork 裡，想先拿來用 → `git fetch` 對方的遠端，再 cherry-pick 那個 commit。
- 想知道哪些 commit 還沒被撿過 → `git cherry -v 目標分支 來源分支`。

不要期待的事：cherry-pick 不是「搬移」，原分支的 commit 不會消失；它也不會自動處理依賴，缺少前置 commit 時只會衝突或悄悄壞掉。


# 復原：reset、reflog 與 revert

做錯事之後怎麼回去，取決於三件事：錯誤只在你本機、還是已經推送；你要保留修改、還是連修改一起丟掉；那些 commit 還有沒有任何東西指著。這一章從 reset 的三種模式開始，再看 reflog 為什麼能救回「看起來已經消失」的 commit，最後處理已推送的錯誤與「根本沒提交」的工作。

## reset 的三種模式

`git reset <commit>` 把目前分支（以及 HEAD）改指向另一個 commit。三種模式的差別，在於它**連帶動了多少東西**。Git 同時維護三個地方：

- 目前分支指向的 commit（`HEAD` 看到的快照）。
- 暫存區（index，`git add` 之後的內容）。
- 工作目錄（你在編輯器裡看到的檔案）。

{% mermaid graph LR %}
H["HEAD 與分支<br/>指向的 commit"] --> I["暫存區<br/>index"] --> W["工作目錄<br/>檔案"]
S["--soft<br/>只動這裡"] -.-> H
M["--mixed（預設）<br/>動到這裡"] -.-> I
D["--hard<br/>全部動到"] -.-> W

classDef area fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef mode fill:#cfe2ff,stroke:#084298,color:#084298
classDef danger fill:#f8d7da,stroke:#842029,color:#842029
class H,I,W area
class S,M mode
class D danger
{% endmermaid %}

- `--soft`：只移動分支。暫存區與工作目錄不動，所以被「退掉」的那些 commit 的修改，會以「已暫存」的狀態留下來。
- `--mixed`（沒指定時的預設）：移動分支並重設暫存區。工作目錄不動，修改以「未暫存」的狀態留下來。
- `--hard`：三個地方都重設。工作目錄的修改會被丟掉。

準備範例：從乾淨的 clone 做一個三個 commit 的 `feature/invoice`。

```bash terminal
cd ~/lab && rm -rf shop && git clone shop.git shop && cd shop
git switch -c feature/invoice

cat > invoice.js <<'EOF'
// invoice.js —— 發票
const { subtotal } = require('./cart.js');
const { shipping } = require('./shipping.js');

function total() {
  return subtotal() + shipping(subtotal());
}

module.exports = { total };
EOF
git add invoice.js && git commit -m "feat(invoice): 新增訂單總額"

cat >> invoice.js <<'EOF'

function format(amount) {
  return `NT$ ${amount}`;
}
EOF
git commit -am "feat(invoice): 新增金額格式化"

cat >> invoice.js <<'EOF'

function receiptLine(label, amount) {
  return `${label}：${format(amount)}`;
}
EOF
git commit -am "feat(invoice): 新增收據明細行"

git log --oneline --decorate -4
```

```text
8ab955b (HEAD -> feature/invoice) feat(invoice): 新增收據明細行
1bb1b9c feat(invoice): 新增金額格式化
6236cc0 feat(invoice): 新增訂單總額
666e1e8 (origin/main, origin/HEAD, main) docs: 補開發說明
```

依序用三種模式退掉最後一個 commit，每次看完用 `ORIG_HEAD` 回到原點（`ORIG_HEAD` 是 reset 動手之前 HEAD 的位置）：

```bash terminal
git reset --soft HEAD~1
git status -sb
git log --oneline -1
git reset -q --hard ORIG_HEAD
```

```text
## feature/invoice
M  invoice.js
1bb1b9c feat(invoice): 新增金額格式化
```

`M  invoice.js`：第一欄是 `M`，代表修改已經在暫存區，馬上可以再 `git commit`。常用來「把最後幾個 commit 壓成一個重新提交」。

```bash terminal
git reset --mixed HEAD~1
git status -sb
git log --oneline -1
git reset -q --hard ORIG_HEAD
```

```text
Unstaged changes after reset:
M	invoice.js
## feature/invoice
 M invoice.js
1bb1b9c feat(invoice): 新增金額格式化
```

` M invoice.js`：第二欄是 `M`，修改在工作目錄、還沒暫存。常用來「取消這個 commit，但我要重新決定哪些修改進哪個 commit」。

```bash terminal
git reset --hard HEAD~1
git status -sb
git log --oneline -1
grep -c receiptLine invoice.js
git reset -q --hard ORIG_HEAD
git log --oneline -1
```

```text
HEAD is now at 1bb1b9c feat(invoice): 新增金額格式化
## feature/invoice
1bb1b9c feat(invoice): 新增金額格式化
0
8ab955b feat(invoice): 新增收據明細行
```

工作目錄乾淨，`receiptLine` 連同那個 commit 一起從檔案裡消失了（`grep -c` 計數為 0）。`--hard` 是唯一會丟東西的模式，也是最常出事的指令；上面能用 `ORIG_HEAD` 回來，是因為 reset 動手之前先把原本的位置記了下來。如果之後又做了別的動作，`ORIG_HEAD` 會被覆蓋，那就要靠下一節的 reflog。

## reflog：HEAD 與分支的移動紀錄

reflog（reference log）是 Git 在你**這台電腦上**，為每個 ref 記的移動日誌：每次 commit、checkout、reset、rebase、merge、amend 讓 HEAD 或分支移動，就多一行「從哪移到哪、為什麼」。

```bash terminal
git reflog -3
git reflog show feature/invoice
```

```text
8ab955b HEAD@{0}: reset: moving to ORIG_HEAD
1bb1b9c HEAD@{1}: reset: moving to HEAD~1
8ab955b HEAD@{2}: reset: moving to ORIG_HEAD
8ab955b feature/invoice@{0}: reset: moving to ORIG_HEAD
1bb1b9c feature/invoice@{1}: reset: moving to HEAD~1
8ab955b feature/invoice@{2}: reset: moving to ORIG_HEAD
1bb1b9c feature/invoice@{3}: reset: moving to HEAD~1
8ab955b feature/invoice@{4}: reset: moving to ORIG_HEAD
1bb1b9c feature/invoice@{5}: reset: moving to HEAD~1
8ab955b feature/invoice@{6}: commit: feat(invoice): 新增收據明細行
1bb1b9c feature/invoice@{7}: commit: feat(invoice): 新增金額格式化
6236cc0 feature/invoice@{8}: commit: feat(invoice): 新增訂單總額
666e1e8 feature/invoice@{9}: branch: Created from HEAD
```

剛才三個 reset 實驗全都記在裡面：往下讀，最舊的是建立分支（`branch: Created from HEAD`）、三次 `commit`，之後是 `reset: moving to HEAD~1`（退一步）與 `reset: moving to ORIG_HEAD`（回來）成對出現。

- `git reflog` 等於 `git reflog show HEAD`，是 HEAD 的日誌。每一行格式是「移動後的位置　`HEAD@{序號}`：動作說明」。
- 每個分支有自己的日誌，用 `git reflog show 分支名` 查看（序號寫成 `分支名@{序號}`）。
- 序號 `@{0}` 是最新，數字越大越舊。它們可以當位置語法使用：`git reset --hard HEAD@{1}` 就是「回到 HEAD 上一次移動之前的位置」。
- 也支援時間：`HEAD@{yesterday}`、`HEAD@{2.hours.ago}`，意思是「HEAD 在那個時間點所在的位置」。時間是以你這台電腦的紀錄為準。
- reflog 只存在本機，**不會被 push**，也不會被 clone 帶過來。新 clone 的 reflog 只有一行 `clone: from …`。

### 救回被刪掉的分支

`git branch -D` 刪的是分支這個 ref，不是 commit。刪除時，Git 就把 hash 印在畫面上：

```bash terminal
git switch main
git branch -D feature/invoice
git reflog -4
```

```text
Deleted branch feature/invoice (was 8ab955b).
666e1e8 HEAD@{0}: checkout: moving from feature/invoice to main
8ab955b HEAD@{1}: reset: moving to ORIG_HEAD
1bb1b9c HEAD@{2}: reset: moving to HEAD~1
8ab955b HEAD@{3}: reset: moving to ORIG_HEAD
```

訊息裡 `was 8ab955b` 已經告訴你救回的位置；就算螢幕捲走了，HEAD 的 reflog 裡 `HEAD@{1}` 仍然是 `8ab955b`，也就是離開分支之前停留的最後位置。用那個 hash 建一個同名分支就回來了：

```bash terminal
git switch -c feature/invoice 8ab955b
git log --oneline -3
```

```text
Switched to a new branch 'feature/invoice'
8ab955b feat(invoice): 新增收據明細行
1bb1b9c feat(invoice): 新增金額格式化
6236cc0 feat(invoice): 新增訂單總額
```

注意 reflog 裡 `switch` 的動作說明寫的是 `checkout: moving from …`。`git switch` 與 `git restore` 是後來才加的指令，reflog 的文字沿用了舊稱，不影響行為。

### 救回手滑的 reset --hard

```bash terminal
git reset --hard HEAD~3
git reflog -3
```

```text
HEAD is now at 666e1e8 docs: 補開發說明
666e1e8 HEAD@{0}: reset: moving to HEAD~3
8ab955b HEAD@{1}: checkout: moving from main to feature/invoice
666e1e8 HEAD@{2}: checkout: moving from feature/invoice to main
```

三個 commit 與 `invoice.js` 都不見了。`HEAD@{1}` 是 `reset` 之前的位置（`8ab955b`），回去：

```bash terminal
git reset --hard HEAD@{1}
git log --oneline -3
```

```text
HEAD is now at 8ab955b feat(invoice): 新增收據明細行
8ab955b feat(invoice): 新增收據明細行
1bb1b9c feat(invoice): 新增金額格式化
6236cc0 feat(invoice): 新增訂單總額
```

### 救回被 amend 蓋掉的舊版本

`--amend`、`rebase`、`reset` 全都會留下 reflog 紀錄，所以「改壞了想拿回舊版」是同一招：

```bash terminal
git commit -q --amend -m "feat(invoice): 收據明細行（錯字版）"
git reflog -3
git reset --hard HEAD@{1}
git log --oneline -1
```

```text
c1374f9 HEAD@{0}: commit (amend): feat(invoice): 收據明細行（錯字版）
8ab955b HEAD@{1}: reset: moving to HEAD@{1}
666e1e8 HEAD@{2}: reset: moving to HEAD~3
HEAD is now at 8ab955b feat(invoice): 新增收據明細行
8ab955b feat(invoice): 新增收據明細行
```

{% note warning %}
**HEAD@{1} 是「上一次移動之前」，不是固定的 commit**
每次 reset、commit、switch 都會讓序號平移。連續做了好幾個動作之後再回去找，序號早就不是你以為的那個。穩當的做法：先 `git reflog` 看清楚整份清單，找到想回去的那一行，用那一行的 hash 操作，而不是憑記憶數序號。
{% endnote %}

### 救回被 force push 蓋掉的 commit

回到「整理歷史與推送」那一章的事故：Bob 的 `新增收據明細行` 被 `git pull --rebase` 吃掉。他的 reflog 還記得那個 commit：

```bash terminal
cd ~/lab/shop-bob
git reflog -5
```

```text
fb3a6bf HEAD@{0}: pull --rebase (finish): returning to refs/heads/feature/invoice
fb3a6bf HEAD@{1}: pull --rebase (start): checkout fb3a6bff31a11871b75ef507ab1d2a34c885077a
9a32213 HEAD@{2}: commit: feat(invoice): 新增收據明細行
046e9fe HEAD@{3}: checkout: moving from main to feature/invoice
666e1e8 HEAD@{4}: clone: from ~/lab/shop.git
```

`9a32213` 就是他的 commit。他並不需要整個回到舊歷史（舊歷史已經被你合成一個 commit 了），只要把這一個 commit 的修改接到新歷史上，這正是 cherry-pick 做的事：

```bash terminal
git cherry-pick 9a32213
git log --oneline -3
```

```text
[feature/invoice dd1a99b] feat(invoice): 新增收據明細行
 Date: Sat Dec 12 15:38:37 2026 +0800
 1 file changed, 5 insertions(+), 1 deletion(-)
dd1a99b feat(invoice): 新增收據明細行
fb3a6bf feat(invoice): 新增訂單總額
666e1e8 docs: 補開發說明
```

兩人的工作都在了：你的合併版訂單總額、Bob 的收據明細行。Bob 的分支現在只是在遠端的 `fb3a6bf` 之上多一個 commit，所以普通的 `git push` 就能推上去（快轉，不需要 force）：

```bash terminal
git push
```

```text
To ~/lab/shop.git
   fb3a6bf..dd1a99b  feature/invoice -> feature/invoice
```

這個事故的啟示是：**force push 之後，每個抓過舊分支的人都要先回報、再同步**；而 reflog 是 Bob 手上最後的安全網。收拾一下，把這個練習用的遠端分支刪掉，後面的章節從乾淨的遠端開始：

```bash terminal
git push origin --delete feature/invoice
```

```text
To ~/lab/shop.git
 - [deleted]         feature/invoice
```

## 為什麼救得回來：物件、可達性與垃圾回收

reflog 能救人，是因為「刪除」在 Git 裡不是立刻發生的事。把幾個前面學過的事實接起來：

- commit、tree、blob 寫進 `.git/objects` 之後不會被修改。
- 分支只是指標；移動或刪除指標，不會動到物件。
- 一個物件只要還能從某個 ref（分支、標籤、HEAD、stash、reflog 裡的紀錄）沿著 parent 與 tree 找到，就叫「可達」（reachable）。
- Git 只在執行垃圾回收（`git gc`，有時由 `git commit`、`git fetch` 等指令在背景自動觸發）時，才會把「不可達、而且夠舊」的物件實際刪掉。

{% mermaid graph LR %}
B["分支 feature/invoice"] --> C3["8ab955b"]
C3 --> C2["1bb1b9c"] --> C1["6236cc0"]
R["reflog 紀錄<br/>HEAD@{1}"] -.-> C3
X["分支被刪、reflog 過期"] --> G["不可達<br/>gc 才會清除"]
G -.-> C3

classDef live fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef saved fill:#fff3cd,stroke:#664d03,color:#664d03
classDef gone fill:#f8d7da,stroke:#842029,color:#842029
class B,C3,C2,C1 live
class R saved
class X,G gone
{% endmermaid %}

來做一個可以重現的實驗，證明「沒有 ref 指著」與「真的被刪掉」是兩回事。用一個全新的小專案：

```bash terminal
cd ~/lab && rm -rf gc-lab && git init -b main gc-lab && cd gc-lab
echo "v1" > note.txt && git add note.txt && git commit -m "docs: v1"
echo "v2" >> note.txt && git commit -am "docs: v2"

H=$(git rev-parse HEAD)          # 記下 v2 這個 commit 的 hash
git reset --hard HEAD~1          # 退掉 v2
git reflog
git cat-file -t $H               # v2 還在嗎？
```

```text
4c1554a HEAD@{0}: reset: moving to HEAD~1
dd0f274 HEAD@{1}: commit: docs: v2
4c1554a HEAD@{2}: commit (initial): docs: v1
commit
```

`v2` 不在任何分支上了，但物件還在（`cat-file -t` 印出 `commit`）。這時執行最激進的垃圾回收，v2 仍然活著，因為 reflog 還指著它：

```bash terminal
git gc --prune=now
git cat-file -t $H
```

```text
commit
```

把 reflog 也清掉之後，v2 才變成真正「不可達」：

```bash terminal
git reflog expire --expire=now --all
git fsck --unreachable
git gc --prune=now
git cat-file -t $H
```

```text
unreachable blob 2139d8be699ff388ab3ec85008a3906675ac67cb
unreachable tree 07a5b2021d1522b1cfc6854fe726ffc9f14d35ef
unreachable commit dd0f27406da227623c0e680914c6712878c7c4de
fatal: git cat-file: could not get object info
```

`git fsck --unreachable` 先列出「現在沒有任何東西指著」的物件（v2 的 commit、tree、blob），`gc --prune=now` 之後，物件真的被刪掉，`cat-file` 找不到它。

正常使用時你不會手動做這兩步。Git 有預設的保留期限（見官方的 `git config` 文件）：

- `gc.reflogExpire`：reflog 裡「還可達」的紀錄保留 90 天。
- `gc.reflogExpireUnreachable`：reflog 裡「已經不可達」的紀錄保留 30 天。
- `gc.pruneExpire`：不可達的物件在被回收前至少要放兩週。

所以「幾天前手滑」的事故，通常都救得回來。但這些是預設值，公司環境或手動設定可能不同；而且你的救援機會只存在於**那一台電腦**：換電腦、重新 clone、遠端伺服器上的 reflog，都沒有你要的紀錄。

## 沒有提交過的東西

reflog 救的是「曾經 commit 過」的東西。還沒進過 Git 的修改，要分成兩種看：

- 只存在工作目錄、從來沒 `git add` 過的修改：`git reset --hard`、`git restore`、`git checkout .` 丟掉之後，**沒有任何地方有備份**，救不回來。
- 曾經 `git add` 進暫存區、但還沒 commit 的修改：`git add` 的瞬間，檔案內容就已經以 blob 的形式寫進物件庫了。之後即使被 `reset --hard` 洗掉，blob 還在（只是不可達）。

```bash terminal
echo "草稿內容" > draft.txt
git add draft.txt
git reset --hard HEAD
ls
git fsck --lost-found
cat .git/lost-found/other/*
```

```text
note.txt
dangling blob 318739b0f58f2e048886b39f7d4b691144e00241
草稿內容
```

`git fsck --lost-found` 找出沒人指著的物件（`dangling`，懸空），並把 blob 的內容複製到 `.git/lost-found/other/` 底下，以 hash 當檔名。你得自己對照內容找回想要的那份。檔名與目錄結構都沒了，只剩內容，所以這是最後手段，不是常規流程。

結論：想要「可以後悔」，就先 `git add` 或 `git stash`，**不要讓重要的修改只留在工作目錄。**

## revert：已推送的錯誤用新 commit 抵銷

reset 是「讓分支倒退」，會讓你的歷史與遠端（或別人）不一致，已推送的 commit 不能這樣處理（原因見「整理歷史與推送」那一章的 force push）。`git revert` 的做法是**新增一個 commit，內容是原 commit 的反向修改**，歷史只往前、不改寫：

```bash terminal
cd ~/lab/shop
git revert --no-edit HEAD
git log --oneline -3
grep -c receiptLine invoice.js
```

```text
[feature/invoice 5451e92] Revert "feat(invoice): 新增收據明細行"
 Date: Sat Dec 12 15:29:06 2026 +0800
 1 file changed, 4 deletions(-)
5451e92 Revert "feat(invoice): 新增收據明細行"
8ab955b feat(invoice): 新增收據明細行
1bb1b9c feat(invoice): 新增金額格式化
0
```

`receiptLine` 的程式碼被移除了，但原本那個 commit 依然在歷史裡，而且新 commit 的訊息會自動寫成 `Revert "…"`。因為只是新增 commit，可以安全地 push，也不會影響別人。`--no-edit` 是直接採用預設訊息、不開編輯器。

### 還原 merge commit：-m

merge commit 有兩個 parent，Git 不知道「反向修改」是相對哪一邊，所以直接 revert 會被拒絕，你得用 `-m` 指定主線是第幾個 parent（通常是 1，也就是你當時站著 merge 的那一邊）：

```bash terminal
git switch main
git merge --no-ff -m "Merge branch 'feature/invoice'" feature/invoice
git revert --no-edit HEAD
git revert --no-edit -m 1 HEAD
git log --oneline -3
ls
```

```text
Merge made by the 'ort' strategy.
 invoice.js | 13 +++++++++++++
 1 file changed, 13 insertions(+)
 create mode 100644 invoice.js
error: commit 4372f3fe27566176543db57b9af17868eaccacf5 is a merge but no -m option was given.
fatal: revert failed
[main 6586e55] Revert "Merge branch 'feature/invoice'"
 Date: Sat Dec 12 15:42:29 2026 +0800
 1 file changed, 13 deletions(-)
 delete mode 100644 invoice.js
6586e55 Revert "Merge branch 'feature/invoice'"
4372f3f Merge branch 'feature/invoice'
5451e92 Revert "feat(invoice): 新增收據明細行"
README.md
cart.js
coupon.js
shipping.js
```

第一次不帶 `-m` 的 revert 失敗；帶了 `-m 1` 之後，整個 `invoice.js`（merge 帶進來的）被移除。

{% note danger %}
**revert 過的 merge，以後要重新 merge 同一支分支時要小心**
`revert -m 1` 之後，Git 仍然認為 `feature/invoice` 的歷史「已經合併過了」。之後再 merge 同一個分支，只會帶進你「revert 之後新增的」commit，原本被 revert 掉的那批不會回來。要把整支功能重新放回去，必須先 revert 那個 revert commit，再 merge。
{% endnote %}

把這次實驗退回乾淨狀態（本機練習，沒推送過）：`main` 回到跟遠端一致，`feature/invoice` 退到 revert 之前。

```bash terminal
git reset --hard origin/main
git status -sb
git switch feature/invoice
git reset --hard HEAD~1
git log --oneline -1
```

```text
HEAD is now at 666e1e8 docs: 補開發說明
## main...origin/main
Switched to branch 'feature/invoice'
HEAD is now at 8ab955b feat(invoice): 新增收據明細行
8ab955b feat(invoice): 新增收據明細行
```

## 該用哪一個

- 本機的 commit，還沒推送，想重寫 → reset（`--soft` 保留暫存、`--mixed` 保留修改、`--hard` 全丟）或 `commit --amend`。
- 已推送、別人可能抓走 → revert，用新 commit 抵銷。
- 只是想拿回舊版的某個檔案，不動歷史 → `git restore --source=某commit 檔案`（下一章）。
- 剛剛做的事（reset、rebase、amend、刪分支）做錯了 → reflog 找回去之前的位置。
- 修改從來沒有 `git add` 過就被丟了 → 救不回來；`git add` 過但沒 commit → `git fsck --lost-found` 有機會。

不要期待的事：reflog 不是版本控制，它不會同步、有期限、只在這台電腦；`git gc` 與 `git reflog expire` 這類指令能讓它歸零。重要的東西要 commit，而不是靠 reflog 保存。

# restore 與 switch：取代 checkout 的兩個指令

`git checkout` 同時負責切換分支、還原檔案、建立分支、進入分離 HEAD，意思隨參數而變，初學者常因此誤用而丟掉修改。Git 把它拆成兩個專用的指令：`git switch` 管分支，`git restore` 管檔案。這一章看兩者的行為，特別是 restore 的來源與目標，以及切換分支時髒工作目錄的處理。

## 舊的 checkout 做了哪些事

同一個 `git checkout` 對應到新指令的關係：

- `git checkout 分支名` → `git switch 分支名`
- `git checkout -b 新分支 [起點]` → `git switch -c 新分支 [起點]`
- `git checkout --detach 某commit`（或直接 `checkout 某commit`）→ `git switch --detach 某commit`
- `git checkout -- 檔案` → `git restore 檔案`（還原工作目錄）
- `git checkout 某commit -- 檔案` → `git restore --source=某commit 檔案`
- `git reset HEAD 檔案` → `git restore --staged 檔案`（取消暫存）

新指令的好處是「一個指令只做一類事」：`switch` 不會碰檔案、不會因為檔名與分支名相同而誤判；`restore` 不會切換分支。舊的 checkout 仍然能用，但官方文件已建議改用新指令。

## restore：工作目錄、暫存區與來源

`git restore` 有兩個軸：**從哪裡拿內容（來源）**、**放到哪裡（目標）**。

- 目標預設是工作目錄；加 `--staged` 是暫存區；`--staged --worktree`（簡寫 `-SW`）兩個都是。
- 來源預設是：目標為工作目錄時取自暫存區；目標為暫存區時取自 HEAD。可以用 `--source=某commit` 指定其他來源。

用前一章的 `feature/invoice` 練習。先丟掉工作目錄的修改：

```bash terminal
cd ~/lab/shop && git switch feature/invoice
echo "// 亂改" >> invoice.js
git status -sb
git diff --stat
git restore invoice.js
git status -sb
```

```text
## feature/invoice
 M invoice.js
 invoice.js | 1 +
 1 file changed, 1 insertion(+)
## feature/invoice
```

這是不可逆的動作：沒有 `git add` 過的修改被丟掉就沒有備份（見復原那一章的「沒有提交過的東西」）。

### 取消暫存

兩個檔案都改了、都加進暫存區，但你想把其中一個拆到下一個 commit：

```bash terminal
echo "// 想拆開提交" >> invoice.js
echo "// 另一件事" >> cart.js
git add -A
git status -sb
git restore --staged invoice.js
git status -sb
```

```text
## feature/invoice
M  cart.js
M  invoice.js
## feature/invoice
M  cart.js
 M invoice.js
```

`restore --staged` 只改暫存區，工作目錄的修改還在（`M` 從第一欄移到第二欄）。

### 陷阱：restore 預設來源是暫存區

這時你想把 `cart.js` 的修改整個丟掉，直覺是 `git restore cart.js`，但：

```bash terminal
git restore cart.js
git status -sb
```

```text
## feature/invoice
M  cart.js
 M invoice.js
```

`cart.js` 沒有被還原，狀態沒變。因為來源是暫存區，而 `cart.js` 的修改**就在暫存區裡**，把暫存區的內容放回工作目錄是什麼都沒改。要丟掉已暫存的修改，兩個目標都要指定：

```bash terminal
git restore --staged --worktree cart.js
git status -sb
```

```text
## feature/invoice
 M invoice.js
```

### 從歷史取回某個檔案

不動歷史，只把某個檔案換成舊版本。先丟掉 `invoice.js` 還沒提交的修改，再從上一個 commit 取回它的舊版：

```bash terminal
git restore invoice.js
git restore --source=HEAD~1 invoice.js
git status -sb
grep -c receiptLine invoice.js
git restore --staged --worktree --source=HEAD invoice.js
git status -sb
grep -c receiptLine invoice.js
```

```text
## feature/invoice
 M invoice.js
0
## feature/invoice
1
```

第一次把 `invoice.js` 換成上一個 commit 的版本（沒有 `receiptLine`，`grep -c` 計數為 0），只改工作目錄，所以狀態是 ` M`；第二次連暫存區與工作目錄一起還原回 `HEAD`，`receiptLine` 回來了，狀態乾淨。

`git restore -p` 可以逐塊（hunk）決定要還原哪些修改；`git restore --source=某branch --staged --worktree .` 可以把整個專案還原成另一個分支的樣子，而不動 HEAD。

## switch：切換、建立、回到上一個

```bash terminal
git restore --staged --worktree .
git switch main
git switch -
git switch -c hotfix/typo main
git switch -
```

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Switched to branch 'feature/invoice'
Switched to a new branch 'hotfix/typo'
Switched to branch 'feature/invoice'
```

- `git switch -` 回到「上一個」分支，兩個分支來回切換很方便。
- `git switch -c 新分支 起點` 建立並切換；省略起點時從目前 HEAD 建立。
- 切到一個只存在遠端的分支名，Git 會自動建立追蹤的本機分支（跟舊的 `checkout` 行為一樣）：例如遠端有 `feature/coupon`，`git switch feature/coupon` 會顯示 `Switched to a new branch 'feature/coupon'` 與 `branch 'feature/coupon' set up to track 'origin/feature/coupon'`。

### 髒工作目錄時切換

工作目錄有未提交的修改，切換分支會怎樣，取決於這個修改與目標分支有沒有衝突：

```bash terminal
echo "// 只在 feature 分支有的檔案被改" >> invoice.js
git switch main
```

```text
error: Your local changes to the following files would be overwritten by checkout:
	invoice.js
Please commit your changes or stash them before you switch branches.
Aborting
```

`invoice.js` 在 `main` 上不存在，切過去必須刪掉它，會洗掉你的修改，所以 Git 拒絕。你有三個選擇：commit 它、`git stash`（下一章）暫存起來、或確定不要了就丟掉：

```bash terminal
git switch --discard-changes main
git status -sb
ls
```

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
## main...origin/main
README.md
cart.js
coupon.js
shipping.js
```

反過來，如果修改的檔案在兩個分支都存在、而且那一段內容兩邊沒有差異，切換不會被擋，你的修改會「跟著你」到新分支：

```bash terminal
git switch feature/invoice
echo "// 髒" >> cart.js
git switch main
git status -sb
git restore cart.js
```

```text
Switched to branch 'main'
M	cart.js
Your branch is up to date with 'origin/main'.
## main...origin/main
 M cart.js
```

第二行的 `M	cart.js` 就是 Git 告訴你「這個未提交的修改跟過來了」。這是新手常見的意外：以為在 A 分支改的東西會留在 A，結果在 B 分支 commit 了。切分支前先 `git status`，是便宜的習慣。

### 怎麼選

- 日常切換分支與建立分支 → `git switch`。
- 丟掉某個檔案的修改 → `git restore 檔案`（先確認那個修改沒有已暫存）。
- 取消暫存 → `git restore --staged 檔案`。
- 檔案要從別的 commit 或分支取回 → `git restore --source=…`。
- 整條分支要倒退或前進 → 不是這兩個指令，是 `reset`（前一章）。

不要期待的事：`restore` 不會建立任何 commit，`switch` 不會保護你工作目錄的未提交修改（除非它擋下來），兩者都不是備份工具。

# stash：暫存做到一半的修改

做到一半的功能，突然要去處理別的分支，但半成品又不適合 commit。`git stash` 把工作目錄與暫存區的修改收進一個暫存堆疊，讓工作目錄回到乾淨狀態，等你回來再取出。這一章看 stash 存了什麼、未追蹤檔案怎麼處理、它在內部到底是什麼，以及衝突與誤刪時的處理。

## stash 與 pop 的基本流程

從乾淨的 clone 開始：你在 `feature/cart-tools` 上，改了 `cart.js`（新增 `clear` 函式但還沒做完），另外隨手寫了一個 `notes.txt`（還沒 `git add` 過）。

```bash terminal
cd ~/lab && rm -rf shop && git clone shop.git shop && cd shop
git switch -c feature/cart-tools

python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("module.exports = { addItem, removeItem, subtotal };","function clear() {\n  items.length = 0;\n}\n\nmodule.exports = { addItem, removeItem, subtotal, clear };")
open(p,'w').write(s)
EOF
echo "// 草稿：折扣上限" > notes.txt
git status -sb
```

```text
## feature/cart-tools
 M cart.js
?? notes.txt
```

```bash terminal
git stash
git status -sb
git stash list
```

```text
Saved working directory and index state WIP on feature/cart-tools: 666e1e8 docs: 補開發說明
## feature/cart-tools
?? notes.txt
stash@{0}: WIP on feature/cart-tools: 666e1e8 docs: 補開發說明
```

- `cart.js` 的修改被收進 stash，工作目錄裡的 `cart.js` 回到 `HEAD` 的樣子。
- `notes.txt` 還在：stash 預設只處理「Git 已經在追蹤的檔案」，未追蹤（untracked）的檔案不會被收走。
- `git stash list` 列出堆疊。`stash@{0}` 是最新的一筆；後進先出。
- 訊息 `WIP on 分支名: 起點 commit 的 hash 與訊息` 記錄了「這個 stash 是從哪個 commit 上收的」。

現在去處理別的事（切到 `main` 修東西、commit、回來），然後取出：

```bash terminal
git switch main
git switch feature/cart-tools
git stash pop
```

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Switched to branch 'feature/cart-tools'
On branch feature/cart-tools
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   cart.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	notes.txt

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (376036cdf720fd3de1b1688302900b2b48f68f3a)
```

`pop` 做兩件事：把 stash 的修改套回工作目錄、然後從堆疊刪掉那一筆（`Dropped refs/stash@{0}`，後面括號是被刪掉的 stash 的 hash，記著它有用，見「誤刪 stash」）。只想套用、不想刪掉時用 `git stash apply`。

## 未追蹤檔案：-u、-a 與 --keep-index

- `git stash -u`（`--include-untracked`）：連未追蹤的檔案一起收。
- `git stash -a`（`--all`）：連被 `.gitignore` 忽略的檔案也收（例如 `node_modules`，通常不要這樣做）。
- `git stash -k`（`--keep-index`）：已經 `git add` 的修改留在暫存區與工作目錄不動，只把其他的收進 stash；常用在「先測試準備提交的內容」。

```bash terminal
git stash -u
git status -sb
ls
git stash list
```

```text
Saved working directory and index state WIP on feature/cart-tools: 666e1e8 docs: 補開發說明
## feature/cart-tools
README.md
cart.js
coupon.js
shipping.js
stash@{0}: WIP on feature/cart-tools: 666e1e8 docs: 補開發說明
```

這次 `notes.txt` 也被收走了，工作目錄真的乾淨。看 stash 裡有什麼：

```bash terminal
git stash show --stat
git stash show --stat --include-untracked
```

```text
 cart.js | 6 +++++-
 1 file changed, 5 insertions(+), 1 deletion(-)
 cart.js   | 6 +++++-
 notes.txt | 1 +
 2 files changed, 6 insertions(+), 1 deletion(-)
```

注意：`git stash show` 預設**不顯示**未追蹤的檔案，要加 `--include-untracked` 才看得到。這是常見的誤解，以為「show 沒看到 `notes.txt`，所以它沒被存」。

{% note warning %}
**忘了 -u，未追蹤的新檔案不會被 stash**
開了一個新檔案、還沒 `git add`，然後 `git stash`：新檔案還躺在工作目錄裡，你以為都收好了，切到別的分支它又跟著過去，甚至被誤 commit。用 `git status` 確認 stash 之後工作目錄是乾淨的。
{% endnote %}

## stash 是一個特殊的 commit

`git stash` 不是 Git 的另一套儲存機制，它就是用你熟悉的物件實作的。看剛才那筆 stash：

```bash terminal
git cat-file -p 'stash@{0}'
```

```text
tree 29a2b965be4506ceaa1b09cdb73c052a38512b56
parent 666e1e872de6c8507bb74af8e16d9c2f6b9bc921
parent 2728c40da55da9987371cf2193d57cd594d56043
parent c67f1c72ea9daa8b5e1bc4a4dc2c5056a1099779
author Loki <loki@example.com> 1797061410 +0800
committer Loki <loki@example.com> 1797061410 +0800

WIP on feature/cart-tools: 666e1e8 docs: 補開發說明
```

這是一個有**三個 parent** 的 merge commit：

- 第一個 parent `666e1e8`：stash 當下 HEAD 的位置。
- 第二個 parent `2728c40`：一個記錄「當時暫存區內容」的 commit（訊息是 `index on …`）。
- 第三個 parent `c67f1c7`：只有用 `-u` 才有，記錄未追蹤檔案的 commit（訊息是 `untracked files on …`）。
- 這個 commit 本身的 `tree` 是「工作目錄的快照」。

```bash terminal
git log --graph --oneline 'stash@{0}' -4
git ls-tree 'stash@{0}^3'
git reflog show stash
```

```text
*-.   bc1b505 WIP on feature/cart-tools: 666e1e8 docs: 補開發說明
|\ \  
| | * c67f1c7 untracked files on feature/cart-tools: 666e1e8 docs: 補開發說明
| * 2728c40 index on feature/cart-tools: 666e1e8 docs: 補開發說明
|/  
* 666e1e8 docs: 補開發說明
100644 blob 38e31bac771fc5aaf635d2a64b1c8580e3fa1456	notes.txt
bc1b505 stash@{0}: WIP on feature/cart-tools: 666e1e8 docs: 補開發說明
```

{% mermaid graph LR %}
B["666e1e8<br/>stash 當下的 HEAD"]
I["2728c40<br/>index on …"]
U["c67f1c7<br/>untracked files on …"]
S["bc1b505<br/>WIP on …<br/>refs/stash"]
B --> S
B --> I --> S
B --> U --> S

classDef base fill:#f8f9fa,stroke:#6c757d,color:#343a40
classDef part fill:#cfe2ff,stroke:#084298,color:#084298
classDef stash fill:#fff3cd,stroke:#664d03,color:#664d03
class B base
class I,U part
class S stash
{% endmermaid %}

`stash@{0}`、`stash@{1}` 這些名字，其實是 `refs/stash` 這個 ref 的 reflog。「堆疊」就是 reflog：新的 stash 讓 `refs/stash` 指向新 commit，舊的那一筆被推到 `stash@{1}`。從這裡也推出兩件事：

- stash 存在**本機**，不會被 push，也不會被 clone 帶走。
- 被 `drop` 或 `pop` 掉的 stash，等於 `refs/stash` 的 reflog 少一行，commit 本身還在物件庫裡，直到垃圾回收（見下面「誤刪 stash」）。

## 指定訊息與檔案：push -m 與路徑

預設訊息 `WIP on 分支名…` 在堆疊有好幾筆時分不出誰是誰。`git stash push -m "訊息"` 可以自己寫訊息，在 `--` 後面可以限定只收某些檔案：

先把剛才那筆 stash 放到一條新分支並提交，作為接下來的起點（`git stash branch` 的用意在下一節說明）：

```bash terminal
git stash branch feature/cart-clear 'stash@{0}'
git add -A && git commit -q -m "feat(cart): 新增 clear"
```

```text
Switched to a new branch 'feature/cart-clear'
On branch feature/cart-clear
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   cart.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	notes.txt

no changes added to commit (use "git add" and/or "git commit -a")
Dropped stash@{0} (bc1b505037f0b741ab97d01b574014c7545ad120)
```

然後同時改兩個檔案，只 stash 其中一個：

```bash terminal
echo "// 試驗" >> shipping.js
echo "// 另一件事" >> README.md
git stash push -m "試驗運費" -- shipping.js
git stash list
git status -sb
```

```text
Saved working directory and index state On feature/cart-clear: 試驗運費
stash@{0}: On feature/cart-clear: 試驗運費
## feature/cart-clear
 M README.md
```

只有 `shipping.js` 被收進 stash，`README.md` 的修改留在工作目錄。`git stash push -p` 還可以逐塊挑選要收的修改。注意舊式的 `git stash save "訊息"` 已被 `git stash push` 取代，不建議再用。

## pop 的衝突與 stash branch

stash 套回去時，如果你在那之後又改了同一處，會衝突。先模擬：另一個 commit 動了 `shipping.js` 同一個位置：

```bash terminal
git restore README.md
echo "// 運費政策見 README" >> shipping.js
git commit -am "docs(shipping): 補註解"
git stash pop
git status -sb
git stash list
```

```text
Auto-merging shipping.js
CONFLICT (content): Merge conflict in shipping.js
On branch feature/cart-clear
Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
	both modified:   shipping.js

no changes added to commit (use "git add" and/or "git commit -a")
The stash entry is kept in case you need it again.
## feature/cart-clear
UU shipping.js
stash@{0}: On feature/cart-clear: 試驗運費
```

衝突時 `pop` **不會刪掉**那筆 stash（`The stash entry is kept in case you need it again.`），你不會因此丟掉東西。你可以手動解衝突，但更乾淨的做法是 `git stash branch`：

```bash terminal
git restore --staged --worktree shipping.js
git stash branch experiment/shipping 'stash@{0}'
git log --oneline -3
git stash list
git diff --stat
```

```text
Switched to a new branch 'experiment/shipping'
On branch experiment/shipping
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   shipping.js

no changes added to commit (use "git add" and/or "git commit -a")
Dropped stash@{0} (48f0e21feea18e867bbd479cc1a4114853c04538)
792d191 feat(cart): 新增 clear
666e1e8 docs: 補開發說明
30a66a4 feat(coupon): 新增折扣碼 (#12)
 shipping.js | 1 +
 1 file changed, 1 insertion(+)
```

`git stash branch 新分支名 stash@{n}` 做了三件事：**從「當時收 stash 的那個 commit」建立新分支**、切過去、把 stash 套用上去並刪掉。因為新分支的起點就是 stash 當初的基礎，套用必然不會衝突。這裡新分支從 `792d191`（stash 當時的 HEAD）長出來，不包含之後新增的 `docs(shipping): 補註解`，所以沒有衝突。之後你可以在這條分支繼續做，想合併回去時再用 merge 或 rebase 處理衝突，這時有完整的歷史與工具可用，比衝突的 `stash pop` 容易得多。

## 誤刪 stash：用 hash 救回

`git stash drop`（或 `pop` 之後才後悔）會印出被刪掉的 stash 的 hash。拿它就能救回來：

```bash terminal
cd ~/lab && rm -rf stash-lab && git init -b main stash-lab && cd stash-lab
echo "v1" > note.txt && git add note.txt && git commit -m "docs: v1"
echo "未完成的想法" >> note.txt

git stash
git stash drop
cat note.txt
```

```text
Dropped refs/stash@{0} (9f62243300c8e6e580036354d1cd72dcb026a919)
v1
```

「未完成的想法」不見了，堆疊是空的。但物件還在，用剛才印出來的 hash 套用：

```bash terminal
git stash apply 9f62243
cat note.txt
git status -sb
```

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   note.txt

no changes added to commit (use "git add" and/or "git commit -a")
v1
未完成的想法
## main
 M note.txt
```

如果訊息已經捲走了，可以找不可達的 commit：

```bash terminal
git fsck --no-reflogs --unreachable | grep commit
```

```text
unreachable commit b01dca8ad1d88b38b40365f29995c659052aa044
unreachable commit 9f62243300c8e6e580036354d1cd72dcb026a919
```

兩個 commit：一個是 stash 的主體（訊息 `WIP on main: …`），一個是 `index on main: …` 的子 commit。用 `git show --stat <hash>` 看哪個是你要的，再 `git stash apply <hash>`。要把它放回堆疊裡可以用 `git stash store -m "訊息" <hash>`。這個機會同樣有期限：垃圾回收之後就沒了（見復原那一章）。

## stash、WIP commit 與 worktree 怎麼選

- 馬上要去處理別的事，一兩小時內會回來、修改不大 → `git stash`（記得 `-u` 與 `-m`）。
- 要擱置很久，或這個修改本身有價值 → 在自己的分支上做一個 `wip:` commit，之後用 `git reset --soft HEAD~1` 或互動式 rebase 整理掉；commit 有 reflog 與分支名保護，比 stash 更不容易弄丟，也可以 push 備份。
- 套回去會衝突，或想把 stash 當成新的起點繼續做 → `git stash branch`。
- 需要「同時」看到兩個分支的工作目錄，不想來回切換 → worktree（下一章）。

不要期待的事：stash 不是長期儲存。它沒有名字（只有序號與訊息）、堆疊越長越難管理、只存在這台電腦；放了超過幾天的東西，建議改成分支。

# worktree：同時開多個分支

`git worktree` 讓同一個儲存庫同時擁有多個工作目錄，每個目錄停在不同的分支上。你不用 stash、不用 clone 第二份，就能在兩個分支間各自工作、各自跑測試。這一章看它的用法與原理，以及該怎麼管理。

## 為什麼不是 stash 或再 clone 一份

情境：你在 `feature/cart-tools` 做到一半，專案還要跑一個要十分鐘的完整建置；這時候要緊急修 `main` 的一個說明文件。

- 用 stash：把修改收起來、切分支、修、切回來、pop。可行，但每次切換都會讓建置產物（`node_modules`、編譯輸出）在兩個分支間互相覆蓋，需要重新安裝或重建；而且你看不到「兩個分支同時」的狀態。
- 再 clone 一份：完全獨立，但整個歷史再下載一遍、佔用雙倍空間，兩份之間的分支、stash、設定都不互通。
- 用 worktree：只多一個工作目錄，物件庫共用，不重複下載，分支與 stash 互通；兩個目錄各自有自己的 `node_modules` 與編譯產物。

## 建立與使用

從乾淨的 clone 開始，模擬「做到一半」：

```bash terminal
cd ~/lab && rm -rf shop && git clone shop.git shop && cd shop
git switch -c feature/cart-tools
echo "// 進行到一半的修改" >> cart.js

git worktree add ../shop-hotfix -b hotfix/readme main
git worktree list
```

```text
Preparing worktree (new branch 'hotfix/readme')
HEAD is now at 666e1e8 docs: 補開發說明
~/lab/shop         666e1e8 [feature/cart-tools]
~/lab/shop-hotfix  666e1e8 [hotfix/readme]
```

`git worktree add 路徑 -b 新分支 起點` 做了兩件事：建立新分支 `hotfix/readme`（從 `main` 長出來），並把它檢出到 `../shop-hotfix` 這個新目錄。原本的 `shop` 目錄完全沒動，那份「做到一半的修改」還在。

進到新目錄修東西，commit：

```bash terminal
cd ../shop-hotfix
sed -i.bak 's/購物車小專案。/購物車小專案（Node.js 範例）。/' README.md && rm README.md.bak
git commit -am "docs: 補充 README 說明"
git log --oneline --decorate -2

cd ../shop
git log --oneline --decorate --all -3
git status -sb
```

```text
c4d94b2 (HEAD -> hotfix/readme) docs: 補充 README 說明
666e1e8 (origin/main, origin/HEAD, main, feature/cart-tools) docs: 補開發說明
c4d94b2 (hotfix/readme) docs: 補充 README 說明
666e1e8 (HEAD -> feature/cart-tools, origin/main, origin/HEAD, main) docs: 補開發說明
30a66a4 feat(coupon): 新增折扣碼 (#12)
## feature/cart-tools
 M cart.js
```

在 `shop-hotfix` 做的 commit，在 `shop` 裡馬上就看得到（`hotfix/readme` 這個分支）：兩個目錄共用同一個物件庫與同一組分支。而 `shop` 的工作目錄仍然停在原本做到一半的狀態（`M cart.js`）。兩邊的 `git push`、`git merge`、`git status` 都互不干擾。要把修正推上去，就在 `shop-hotfix` 裡照常 `git push -u origin hotfix/readme`。

## 運作原理：共用什麼、各自有什麼

```bash terminal
cat ../shop-hotfix/.git
ls .git/worktrees
cat .git/worktrees/shop-hotfix/HEAD
cat .git/worktrees/shop-hotfix/gitdir
```

```text
gitdir: ~/lab/shop/.git/worktrees/shop-hotfix
shop-hotfix
ref: refs/heads/hotfix/readme
~/lab/shop-hotfix/.git
```

- 新目錄裡的 `.git` 不是目錄，是一個只有一行的**文字檔**，指回主儲存庫 `.git/worktrees/shop-hotfix`。
- 主儲存庫的 `.git/worktrees/<名稱>/` 存放這個 worktree 專屬的狀態：自己的 `HEAD`（上面看到它指向 `hotfix/readme`）、自己的暫存區（index）、`gitdir` 反指回工作目錄。
- 物件庫（`.git/objects`）、分支與標籤（`.git/refs`）、遠端設定、stash、reflog 的大部分都是共用的。

{% mermaid graph LR %}
G[".git（共用）<br/>物件庫、分支、遠端、stash"]
W1["shop<br/>HEAD → feature/cart-tools<br/>自己的 index"]
W2["shop-hotfix<br/>HEAD → hotfix/readme<br/>自己的 index"]
W1 --> G
W2 --> G

classDef shared fill:#fff3cd,stroke:#664d03,color:#664d03
classDef tree fill:#d1e7dd,stroke:#0f5132,color:#0f5132
class G shared
class W1,W2 tree
{% endmermaid %}

這也解釋了限制：**同一個分支不能同時被兩個 worktree 檢出**。如果兩邊同時在同一個分支上 commit，分支指標會被互相蓋掉。

```bash terminal
git worktree add ../shop-hotfix2 hotfix/readme
git switch hotfix/readme
git branch -vv
```

```text
Preparing worktree (checking out 'hotfix/readme')
fatal: 'hotfix/readme' is already used by worktree at '~/lab/shop-hotfix'
fatal: 'hotfix/readme' is already used by worktree at '~/lab/shop-hotfix'
* feature/cart-tools 666e1e8 docs: 補開發說明
+ hotfix/readme      c4d94b2 (~/lab/shop-hotfix) docs: 補充 README 說明
  main               666e1e8 [origin/main] docs: 補開發說明
```

建立與切換都被拒絕。`git branch -vv` 裡行首的 `+` 表示「這個分支正被另一個 worktree 檢出」，括號裡是那個 worktree 的路徑。

## 移除、清理、鎖定與搬移

用完要移除。有未提交的修改時 Git 會擋：

```bash terminal
echo "// 髒" >> ../shop-hotfix/README.md
git worktree remove ../shop-hotfix
git -C ../shop-hotfix restore README.md
git worktree remove ../shop-hotfix
git worktree list
git branch
```

```text
fatal: '../shop-hotfix' contains modified or untracked files, use --force to delete it
~/lab/shop  666e1e8 [feature/cart-tools]
* feature/cart-tools
  hotfix/readme
  main
```

移除的是**工作目錄**，分支 `hotfix/readme` 與它上面的 commit 還在。（`-C 路徑` 是讓 Git 在指定目錄下執行指令。）

如果你是直接用檔案總管或 `rm -rf` 把資料夾刪掉，Git 的登記資料還在，會被標成 `prunable`，用 `prune` 清掉：

```bash terminal
git worktree add ../shop-hotfix hotfix/readme
rm -rf ../shop-hotfix
git worktree list
git worktree prune -v
git worktree list
```

```text
~/lab/shop         666e1e8 [feature/cart-tools]
~/lab/shop-hotfix  c4d94b2 [hotfix/readme] prunable
Removing worktrees/shop-hotfix: gitdir file points to non-existent location
~/lab/shop  666e1e8 [feature/cart-tools]
```

用完即丟的 worktree（只是看一下別人的 PR、跑一次測試）可以不建分支，直接檢出某個 commit 的分離 HEAD：`git worktree add --detach 路徑 起點`。如果 worktree 放在外接硬碟或網路磁碟，可能因為暫時卸載被誤清，用 `lock` 保護，`move` 搬移位置：

```bash terminal
git worktree add --detach ../shop-bisect main
git worktree lock --reason "外接硬碟" ../shop-bisect
git worktree list
git worktree remove ../shop-bisect
git worktree unlock ../shop-bisect
git worktree move ../shop-bisect ../shop-scratch
git worktree list
git worktree remove ../shop-scratch
```

```text
Preparing worktree (detached HEAD 666e1e8)
HEAD is now at 666e1e8 docs: 補開發說明
~/lab/shop         666e1e8 [feature/cart-tools]
~/lab/shop-bisect  666e1e8 (detached HEAD) locked
fatal: cannot remove a locked working tree, lock reason: 外接硬碟
use 'remove -f -f' to override or unlock first
~/lab/shop          666e1e8 [feature/cart-tools]
~/lab/shop-scratch  666e1e8 (detached HEAD)
```

（第一個 `list` 輸出 `locked`，被鎖定的 worktree 無法被 `remove`；解鎖、搬移後再清掉。）

## worktree 的使用時機

- 同時要看、要跑兩個分支（對照舊版行為、在 code review 時跑對方的分支）→ worktree。
- 長時間的建置或測試正在某個目錄跑，不想被中斷 → 另開 worktree 做別的事。
- 搭配 bisect（下一章）：另開一個 worktree 專門跑 bisect，自己的工作目錄不用動。
- 需要的只是「暫時擱置未完成修改」→ stash 更輕量，不用多管一個目錄。

不要期待的事：worktree 之間不共用未追蹤的檔案與建置產物（`node_modules`、`.env` 要自己再準備一份）；子模組（submodule）在多個 worktree 下的支援仍有限制，用到時先看官方文件。

# bisect：用二分搜尋找出誰弄壞的

功能壞了，上週還好好的。中間有幾十個 commit，一個個看太慢。`git bisect` 用二分搜尋（binary search）：你告訴它「這個 commit 是好的」與「這個 commit 是壞的」，它每次檢出中間的一個 commit 讓你測，N 個 commit 只要大約 log2(N) 次測試就能找到第一個壞掉的。這一章用一個可以重現的專案走完手動與全自動兩種做法。

## 準備情境與檢查腳本

專案同樣是購物車，但這次用一個獨立的 repo，一共 13 個 commit。`check.js` 是一支檢查腳本，驗證「小計 3000 要免運」；歷史中藏著兩個陷阱：第 7 個 commit 有語法錯誤（下一個 commit 才補上），第 10 個 commit 把 `>=` 改成了 `>`，才是真正的 bug。

```bash terminal
cd ~/lab && rm -rf bisect-lab && mkdir bisect-lab && cd bisect-lab
git init -b main

cat > cart.js <<'EOF'
// cart.js —— 購物車
const items = [];

function addItem(sku, price, qty = 1) {
  items.push({ sku, price, qty });
}

function subtotal() {
  return items.reduce((sum, i) => sum + i.price * i.qty, 0);
}

module.exports = { addItem, subtotal };
EOF
cat > shipping.js <<'EOF'
// shipping.js —— 運費
function shipping(subtotal) {
  return subtotal >= 3000 ? 0 : 80;
}

module.exports = { shipping };
EOF
cat > check.js <<'EOF'
// check.js —— 檢查購物車與運費規則
const assert = require('node:assert');
const { addItem, subtotal } = require('./cart.js');
const { shipping } = require('./shipping.js');

addItem('KB-87', 2990, 1);
addItem('CB-01', 10, 1);
assert.strictEqual(subtotal(), 3000, '小計應為 3000');
assert.strictEqual(shipping(3000), 0, '滿 3000 應免運');
assert.strictEqual(shipping(2999), 80, '未滿 3000 運費 80');
console.log('PASS');
EOF
git add . && git commit -m "chore: 初始化購物車、運費與檢查腳本"

printf '# shop\n\n購物車小專案。\n' > README.md
git add . && git commit -m "docs: 新增 README"

python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("module.exports = { addItem, subtotal };","function removeItem(sku) {\n  const i = items.findIndex((x) => x.sku === sku);\n  if (i >= 0) items.splice(i, 1);\n}\n\nmodule.exports = { addItem, removeItem, subtotal };")
open(p,'w').write(s)
EOF
git commit -am "feat(cart): 新增 removeItem"
git tag v1.0

printf '\n## 開發\n\n執行 node check.js 檢查。\n' >> README.md
git commit -am "docs: 補開發說明"

cat > coupon.js <<'EOF'
// coupon.js —— 折扣碼
const coupons = { WELCOME100: 100, SPRING200: 200 };

function discount(code) {
  return coupons[code] || 0;
}

module.exports = { discount };
EOF
git add . && git commit -m "feat(coupon): 新增折扣碼"

printf 'node_modules/\n' > .gitignore
git add . && git commit -m "chore: 新增 .gitignore"

# 語法錯誤：clear 少了一個右大括號（下一個 commit 才補上）
python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("module.exports = { addItem, removeItem, subtotal };","function clear() {\n  items.length = 0;\n\nmodule.exports = { addItem, removeItem, subtotal, clear };")
open(p,'w').write(s)
EOF
git commit -am "feat(cart): 新增 clear"

python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("  items.length = 0;\n\n","  items.length = 0;\n}\n\n")
open(p,'w').write(s)
EOF
git commit -am "fix(cart): 補上 clear 漏掉的括號"

printf '\n免運門檻：小計滿 3000。\n' >> README.md
git commit -am "docs: 說明免運門檻"

# 真正的 bug：>= 被改成 >
cat > shipping.js <<'EOF'
// shipping.js —— 運費
const FREE_SHIPPING_MIN = 3000;
const SHIPPING_FEE = 80;

function shipping(subtotal) {
  return subtotal > FREE_SHIPPING_MIN ? 0 : SHIPPING_FEE;
}

module.exports = { shipping, FREE_SHIPPING_MIN };
EOF
git commit -am "refactor(shipping): 抽出免運門檻與運費常數"

python3 - <<'EOF'
p='cart.js'; s=open(p).read()
s=s.replace("module.exports = { addItem, removeItem, subtotal, clear };","function itemCount() {\n  return items.reduce((n, i) => n + i.qty, 0);\n}\n\nmodule.exports = { addItem, removeItem, subtotal, clear, itemCount };")
open(p,'w').write(s)
EOF
git commit -am "feat(cart): 新增 itemCount"
git tag v1.1-rc

sed -i.bak 's/SPRING200: 200/SPRING200: 200, VIP500: 500/' coupon.js && rm coupon.js.bak
git commit -am "feat(coupon): 加入 VIP500"
printf '\n折扣碼：WELCOME100、SPRING200、VIP500。\n' >> README.md
git commit -am "docs: 補充折扣碼清單"

git log --oneline --decorate
```

```text
4763a96 (HEAD -> main) docs: 補充折扣碼清單
4a6cdfa feat(coupon): 加入 VIP500
23c355b (tag: v1.1-rc) feat(cart): 新增 itemCount
a3d5853 refactor(shipping): 抽出免運門檻與運費常數
7fc1251 docs: 說明免運門檻
8c9966b fix(cart): 補上 clear 漏掉的括號
160c9d6 feat(cart): 新增 clear
499b06b chore: 新增 .gitignore
ed7bbec feat(coupon): 新增折扣碼
65f89d2 docs: 補開發說明
550882d (tag: v1.0) feat(cart): 新增 removeItem
c83cb15 docs: 新增 README
629406d chore: 初始化購物車、運費與檢查腳本
```

（`git commit -am` 的 `-a` 只會自動暫存已追蹤的檔案；新增的 `coupon.js`、`.gitignore` 所以用 `git add .`。）

兩個端點的狀態：已知 `v1.0` 是好的，`v1.1-rc` 是客服回報有問題的版本。

```bash terminal
git switch -q --detach v1.0 && node check.js
git switch -q --detach v1.1-rc && node check.js
git switch -q main
```

```text
PASS
node:assert:152
  throw new AssertionError(obj);
  ^

AssertionError [ERR_ASSERTION]: 滿 3000 應免運

80 !== 0
```

（省略 Node.js 印出的錯誤堆疊。）

## 二分搜尋怎麼運作

`v1.0`（好）到 `v1.1-rc`（壞）之間有 8 個 commit 要懷疑。

{% mermaid graph LR %}
A["550882d<br/>v1.0<br/>好"] --> B["65f89d2<br/>docs"] --> C["ed7bbec<br/>coupon"] --> D["499b06b<br/>.gitignore"] --> E["160c9d6<br/>clear<br/>語法錯誤"] --> F["8c9966b<br/>fix 括號"] --> G["7fc1251<br/>docs"] --> H["a3d5853<br/>refactor"] --> I["23c355b<br/>v1.1-rc<br/>壞"]

classDef good fill:#d1e7dd,stroke:#0f5132,color:#0f5132
classDef bad fill:#f8d7da,stroke:#842029,color:#842029
classDef skip fill:#fff3cd,stroke:#664d03,color:#664d03
classDef mid fill:#f8f9fa,stroke:#6c757d,color:#343a40
class A good
class I,H bad
class E skip
class B,C,D,F,G mid
{% endmermaid %}

每一輪取剩餘範圍的中間：測中間那個，好就把「好」的邊界往右推（左半都好），壞就把「壞」的邊界往左推。每輪剔除一半。8 個候選最多 3～4 次測試；1000 個 commit 也只需要約 10 次。

## 手動 bisect

```bash terminal
git bisect start v1.1-rc v1.0
```

```text
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[160c9d60fdeb45024acd728327d8358ad7c0d0ce] feat(cart): 新增 clear
```

`git bisect start 壞的 好的`：先把兩個端點告訴它。（也可以先 `git bisect start`，再分別 `git bisect bad`、`git bisect good v1.0`，不寫 commit 時預設是目前的 HEAD。）Git 檢出了中間的 `160c9d6`，這時工作目錄就是那個 commit 的樣子，用檢查腳本測：

```bash terminal
node check.js
```

```text
~/lab/bisect-lab/cart.js:21

SyntaxError: Unexpected end of input
```

失敗了，但**不是**我們要找的那個錯（`80 !== 0`）：這是語法錯誤，連測試都跑不到。把它標成 `good` 會誤導搜尋，標成 `bad` 更錯；這種「無法判斷」的 commit 要跳過：

```bash terminal
git bisect skip
```

```text
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[ed7bbec36bcc34fb12146c8872c64c8c21ce74ff] feat(coupon): 新增折扣碼
```

Git 換了另一個相鄰的 commit 來測。繼續：這個通過，標 `good`，往右搜：

```bash terminal
node check.js && git bisect good
```

```text
PASS
Bisecting: 2 revisions left to test after this (roughly 2 steps)
[8c9966bad0545a021db6aaccdc2a0a3b7cfbc082] fix(cart): 補上 clear 漏掉的括號
```

```bash terminal
node check.js && git bisect good
```

```text
PASS
Bisecting: 1 revision left to test after this (roughly 1 step)
[7fc1251d79a4b7fadf30e2f86eebc7f2ab81c59b] docs: 說明免運門檻
```

```bash terminal
node check.js && git bisect good
```

```text
PASS
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[a3d5853e80738e5ce9388dbb3550baf8e67daf99] refactor(shipping): 抽出免運門檻與運費常數
```

最後一個候選。這次測試失敗（`80 !== 0`），標 `bad`：

```bash terminal
node check.js; git bisect bad
```

```text
AssertionError [ERR_ASSERTION]: 滿 3000 應免運

80 !== 0
a3d5853e80738e5ce9388dbb3550baf8e67daf99 is the first bad commit
commit a3d5853e80738e5ce9388dbb3550baf8e67daf99
Author: Loki <loki@example.com>
Date:   Sat Dec 12 15:31:07 2026 +0800

    refactor(shipping): 抽出免運門檻與運費常數

 shipping.js | 7 +++++--
 1 file changed, 5 insertions(+), 2 deletions(-)
```

Git 找到了：`a3d5853`。看它改了什麼，一眼就是 `>=` 變成 `>`：

```bash terminal
git show a3d5853 -- shipping.js
```

```text
-  return subtotal >= 3000 ? 0 : 80;
+  return subtotal > FREE_SHIPPING_MIN ? 0 : SHIPPING_FEE;
```

（省略 diff 的標頭與其他行。）一個名為 `refactor`、聲稱不改行為的 commit，其實改了邊界條件。

做完一定要結束 bisect，回到原本的分支：

```bash terminal
git bisect log
git bisect reset
```

```text
# bad: [23c355b9be7f2b72a80b635c192342992379fa7d] feat(cart): 新增 itemCount
# good: [550882dc4caee625c7f6ce6bf1d8623e4d2b8325] feat(cart): 新增 removeItem
git bisect start 'v1.1-rc' 'v1.0'
# skip: [160c9d60fdeb45024acd728327d8358ad7c0d0ce] feat(cart): 新增 clear
git bisect skip 160c9d60fdeb45024acd728327d8358ad7c0d0ce
# good: [ed7bbec36bcc34fb12146c8872c64c8c21ce74ff] feat(coupon): 新增折扣碼
git bisect good ed7bbec36bcc34fb12146c8872c64c8c21ce74ff
# good: [8c9966bad0545a021db6aaccdc2a0a3b7cfbc082] fix(cart): 補上 clear 漏掉的括號
git bisect good 8c9966bad0545a021db6aaccdc2a0a3b7cfbc082
# good: [7fc1251d79a4b7fadf30e2f86eebc7f2ab81c59b] docs: 說明免運門檻
git bisect good 7fc1251d79a4b7fadf30e2f86eebc7f2ab81c59b
# bad: [a3d5853e80738e5ce9388dbb3550baf8e67daf99] refactor(shipping): 抽出免運門檻與運費常數
git bisect bad a3d5853e80738e5ce9388dbb3550baf8e67daf99
# first bad commit: [a3d5853e80738e5ce9388dbb3550baf8e67daf99] refactor(shipping): 抽出免運門檻與運費常數
Previous HEAD position was a3d5853 refactor(shipping): 抽出免運門檻與運費常數
Switched to branch 'main'
```

`git bisect log` 是整個過程的記錄，可以存成檔案、之後用 `git bisect replay 檔案` 重放；`git bisect reset` 結束搜尋，把 HEAD 放回原本的分支。bisect 進行中，工作目錄是分離 HEAD，不要在這時 commit。

{% note warning %}
**bisect 期間不要碰「已修改的檔案」**
bisect 會反覆切換 commit。如果工作目錄有未提交的修改，切換可能被擋下，或把修改一起帶過去影響測試結果。開始前先 commit 或 stash；更好的做法是在另一個 worktree 做（見下面）。
{% endnote %}

## bisect run：全自動

手動測試的每一步，都是「跑檢查、看結果、標 good 或 bad」。只要有一支能判斷好壞的指令，就能交給 `git bisect run`。它依這支指令的**結束碼（exit code）**決定標記：

- `0`：這個 commit 是好的。
- `1` 到 `127`，但不含 `125`：這個 commit 是壞的。
- `125`：這個 commit 無法測試，跳過（等於 `git bisect skip`）。
- `128` 以上：出現嚴重錯誤，中止整個 bisect（例如指令被系統訊號強制結束）。

先看最直覺、也是最常見的錯誤做法：直接把檢查腳本交給它。

```bash terminal
git bisect start v1.1-rc v1.0
git bisect run node check.js
```

```text
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[160c9d60fdeb45024acd728327d8358ad7c0d0ce] feat(cart): 新增 clear
running 'node' 'check.js'
SyntaxError: Unexpected end of input
Bisecting: 1 revision left to test after this (roughly 1 step)
[ed7bbec36bcc34fb12146c8872c64c8c21ce74ff] feat(coupon): 新增折扣碼
running 'node' 'check.js'
PASS
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[499b06bc917c965418b4d6b2aef18fb5a5154e8a] chore: 新增 .gitignore
running 'node' 'check.js'
PASS
160c9d60fdeb45024acd728327d8358ad7c0d0ce is the first bad commit
bisect found first bad commit
```

（省略 Node.js 印出的錯誤堆疊。）它指控的是 `160c9d6`，那個語法錯誤的 commit：**錯**。語法錯誤時 `node` 的結束碼是 1，跟「測試不通過」的 1 沒有區別，bisect 無從分辨。這是自動化 bisect 最大的陷阱：**腳本得區分「有 bug」與「沒辦法測」。**

```bash terminal
git bisect reset
```

修正做法：先檢查「這個 commit 能不能跑」，不能就結束碼 125：

```bash terminal
git bisect start v1.1-rc v1.0
git bisect run sh -c 'node --check cart.js || exit 125; node check.js'
```

```text
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[160c9d60fdeb45024acd728327d8358ad7c0d0ce] feat(cart): 新增 clear
running 'sh' '-c' 'node --check cart.js || exit 125; node check.js'
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[ed7bbec36bcc34fb12146c8872c64c8c21ce74ff] feat(coupon): 新增折扣碼
running 'sh' '-c' 'node --check cart.js || exit 125; node check.js'
PASS
Bisecting: 2 revisions left to test after this (roughly 2 steps)
[8c9966bad0545a021db6aaccdc2a0a3b7cfbc082] fix(cart): 補上 clear 漏掉的括號
running 'sh' '-c' 'node --check cart.js || exit 125; node check.js'
PASS
Bisecting: 1 revision left to test after this (roughly 1 step)
[7fc1251d79a4b7fadf30e2f86eebc7f2ab81c59b] docs: 說明免運門檻
running 'sh' '-c' 'node --check cart.js || exit 125; node check.js'
PASS
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[a3d5853e80738e5ce9388dbb3550baf8e67daf99] refactor(shipping): 抽出免運門檻與運費常數
running 'sh' '-c' 'node --check cart.js || exit 125; node check.js'
AssertionError [ERR_ASSERTION]: 滿 3000 應免運
a3d5853e80738e5ce9388dbb3550baf8e67daf99 is the first bad commit
bisect found first bad commit
```

流程與手動完全一樣（先遇到 `160c9d6`、因為 125 被跳過），這次答案是對的：`a3d5853`。整個過程不需要你介入。結束後記得 `git bisect reset`。

## 縮小範圍與其他選項

- **自訂名稱**：「好／壞」在別的情境不順口（例如找「什麼時候變快的」）。`git bisect start --term-old=works --term-new=broken` 之後改用 `git bisect works`、`git bisect broken`；`git bisect terms` 可以看目前使用的名稱。
- **只看某些路徑**：已經知道問題在某個檔案，可以只對動過那個檔案的 commit 搜尋，`git bisect start v1.1-rc v1.0 -- shipping.js`，這個專案裡就只剩 `a3d5853` 一個候選，一步到位。
- **在另一個 worktree 做**：bisect 會一直切換 commit。另開 `git worktree add --detach ../bisect-wt main`，在那個目錄裡 bisect，你自己的工作目錄不會被打擾，結束後 `git bisect reset` 並移除 worktree。在 worktree 裡的 bisect 狀態是各自獨立的。
- **只沿著第一個 parent 走**：歷史裡有很多 merge 時，`git bisect start --first-parent` 只看主線上的 merge commit，快速定位是哪次合併帶進問題，再深入那個分支搜尋。

## bisect 的前提與限制

- 需要一個「可判斷好壞」的標準：自動的測試腳本最好，沒有腳本就手動，但要有一致的判準。
- 「好」與「壞」必須是單調的：某個 commit 之後一直壞，不能時好時壞。如果 bug 間歇出現（flaky test），bisect 會被誤導。
- commit 越小、越獨立，結果越有用。巨大的 squash commit 會讓你「找到了第一個壞的 commit，裡面卻有 3000 行」。整理歷史時保持每個 commit 可編譯、可測試（前面的 `rebase -x` 就是做這個檢查）。
- 要有好的起點：不知道哪個 commit 是好的，可以多往回試幾個舊版本或 tag，直到遇到一個好的。

不要期待的事：bisect 只告訴你「哪個 commit 讓行為改變」，不會告訴你「該怎麼修」，也不保證那個 commit 是「錯的」（可能是原本的測試或需求改變）；它找到的是改變的起點。

# 版本與相容性

本篇所有範例用 Git 2.50.1（macOS 上為 Apple 打包的版本，`git --version` 會多出 `(Apple Git-155)` 之類的後綴）。指令的行為跨版本大致穩定，但有些輸出文字（例如 `git status` 的提示行）會隨版本微調，請以你機器上的輸出為準。

## 指令與旗標的起始版本

大多數指令在更舊的版本也能用，下面列出幾個「新指令與旗標」的起始版本，版本太舊時才需要查：

- `git switch`、`git restore`：Git 2.23 加入。更舊的版本只能用 `git checkout`。
- `git push --force-if-includes`：Git 2.30 加入。
- `git rebase --update-refs`：Git 2.38 加入。
- `git worktree`：Git 2.5 加入。

這些版本資訊來自官方 release notes；實際行為以你機器上的 `git help 指令` 與 `git --version` 為準。官方文件：

{% blockquote git-rebase https://git-scm.com/docs/git-rebase %}{% endblockquote %}
{% blockquote git-reflog https://git-scm.com/docs/git-reflog %}{% endblockquote %}
{% blockquote git-worktree https://git-scm.com/docs/git-worktree %}{% endblockquote %}
{% blockquote git-bisect https://git-scm.com/docs/git-bisect %}{% endblockquote %}
{% blockquote git-stash https://git-scm.com/docs/git-stash %}{% endblockquote %}

## 本篇用到的設定與別名

下面幾個設定都不是必須，但用過的人通常會固定開著：

```bash terminal
git config --global pull.rebase true             # pull 時用 rebase 而非 merge
git config --global rebase.autoSquash true       # 互動式 rebase 自動處理 fixup!
git config --global rebase.updateRefs true       # rebase 時順便更新疊在一起的分支
git config --global rerere.enabled true          # 記住衝突解法，重複衝突自動套用
git config --global alias.pushf "push --force-with-lease --force-if-includes"
```

`pull.rebase` 與 `rerere.enabled` 會改變指令的預設行為，團隊協作前先確認大家的習慣一致。

# 專有名詞中英對照

## Git 如何存歷史

- 提交（commit）
- 物件（object）
- 快照（snapshot）
- 樹狀物件（tree）
- 二進位大型物件（blob）
- 引用（ref，reference）
- 分支（branch）
- 遠端追蹤分支（remote-tracking branch）
- 分離 HEAD（detached HEAD）
- 內容雜湊（hash）
- 提交者與作者（committer、author）

## Rebase：重播 commit

- 重定基底（rebase）
- 合併（merge）
- 合併提交（merge commit）
- 重播（replay）
- 補丁指紋（patch-id）
- 快轉（fast-forward）
- 衝突（conflict）
- 範圍差異比較（range-diff）
- 搬移到指定起點（`--onto`）
- 更新引用（`--update-refs`）

## 整理歷史與推送

- 互動式重定基底（interactive rebase）
- 待辦清單（todo list）
- 壓縮提交（squash）
- 併入前一個提交並丟棄訊息（fixup）
- 改寫提交訊息（reword）
- 自動壓縮（autosquash）
- 強制推送（force push）
- 租約式強制推送（`--force-with-lease`）
- 保護分支（branch protection）

## cherry-pick

- 挑選提交（cherry-pick）
- 發行分支（release branch）
- 熱修補（hotfix）

## 復原

- 重設（reset）
- 暫存區（index、staging area）
- 工作目錄（working tree）
- 引用日誌（reflog）
- 還原提交（revert）
- 可達性（reachability）
- 垃圾回收（garbage collection、gc）
- 懸空物件（dangling object）
- 不可達物件（unreachable object）

## restore 與 switch

- 還原檔案（restore）
- 切換分支（switch）
- 髒工作目錄（dirty working tree）

## stash

- 暫存堆疊（stash）
- 未追蹤檔案（untracked file）
- 保留暫存區（`--keep-index`）

## worktree

- 工作樹（worktree）
- 主要工作樹（main worktree）
- 鎖定（lock）
- 清理（prune）

## bisect

- 二分搜尋（binary search、bisect）
- 第一個壞提交（first bad commit）
- 結束碼（exit code）
- 跳過（skip）
