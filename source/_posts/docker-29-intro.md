---
title: 'Docker 29.10.2 與 Compose 5.8.1 入門：image、container、Dockerfile、volume、Compose'
categories:
  - 工具與其他
  - 開發工具
tag:
  - Docker
date: 2027-05-16 12:00:00
---

![](assets/images/banner/frontend-skill-tree.png)

專案在你的電腦上跑得好好的，同事 clone 下來卻跑不起來：Node 版本不同、原生模組的二進位檔不對、`zoo.db` 不在、連接埠被占用。Docker 把「程式、執行環境、啟動方式」打包成可以原樣搬走的 image，再用 container 執行。這篇把 {% post_link react-19-api-crud React 19：API 串接與 CRUD 操作 %} 的 Express + SQLite 後端與 Vite 前端裝進容器，用 Compose 一起跑起來。閱讀順序：為什麼需要容器 → image、container 與 registry → `docker run` 常用旗標 → image 分層 → Dockerfile 與快取 → volume 與 bind mount → 網路 → 多階段建置 → Compose → 除錯與清理 → 取捨 → 版本與名詞。

<!-- more -->

後端用到的 Node 內建功能（`--env-file`、`--watch`、`node:sqlite`）見 {% post_link nodejs-24-modern-cheatsheet Node.js 24 現代基礎速查 %}；前端 `VITE_` 變數什麼時候被寫進檔案，見 {% post_link vite-8-vitest-4-toolchain Vite 與 Vitest 工具鏈 %}；想在 VS Code 裡看容器，擴充套件見 {% post_link vscode-extension VSCode / Cursor：建議安裝的擴充套件 %}（Docker 那一項）。本篇不重講這些，只處理「裝進容器之後」才會遇到的事。

{% note info %}
**範例的跑法**
本篇鎖定 Docker Engine 29.10.2 與 Docker Compose 5.8.1（Docker Desktop 或 Linux 上的 Docker Engine 皆可，Compose 隨安裝附帶，指令是 `docker compose`，中間是空格）。所有指令寫成單行 bash，PowerShell 要把 `$(pwd)` 換成 `${PWD}`。範例專案放在 `zoo-docker/` 資料夾，檔案結構在第一章給出。文中只寫「由指令語意可以確定」的結果；容器 ID、hash、映像大小、時間戳每台機器都不同，請以你自己的輸出為準。指令與旗標以 docs.docker.com 為準，你的版本不同時請對照該版文件。
{% endnote %}

# 為什麼需要容器

先把要裝進去的東西寫清楚，再看它在別人的電腦上怎麼壞。這一章只做兩件事：完整列出動物園專案，以及指出「我的電腦可以跑」背後到底是哪幾個環境差異；後面每一章都回到這份專案驗證。

## 動物園專案：我的電腦可以跑，同事的電腦不行

專案是 {% post_link react-19-api-crud React 19：API 串接與 CRUD 操作 %} 的動物園資料管理系統：後端是 Node.js + Express + SQLite（連接埠 3000，資料存在 `zoo.db`），前端是 Vite + React（開發時在 5173）。本篇把兩者放在同一個資料夾，結構如下：

```text zoo-docker 目錄結構
zoo-docker/
├─ compose.yaml                 # 最後一章才會寫：一次啟動全部服務
├─ .env                         # Compose 用來取代 ${…} 的變數
├─ backend/
│  ├─ Dockerfile
│  ├─ .dockerignore
│  ├─ package.json
│  ├─ package-lock.json
│  ├─ server.js                 # Express 入口
│  ├─ database.js               # SQLite 連線、建表、種子資料
│  └─ routes/animals.js         # /api/animals 的 CRUD
└─ frontend/
   ├─ Dockerfile
   ├─ .dockerignore
   ├─ nginx.conf                # 容器內 nginx 的設定
   ├─ package.json
   ├─ package-lock.json
   ├─ index.html
   ├─ vite.config.js
   └─ src/                      # React 原始碼，含 services/api.js
```

後端與前端的程式碼沿用原文，只需要改幾個地方，讓程式「不要把環境寫死」。這些改動本身就是容器化的第一課，下面一次列完。

`backend/database.js` 把資料庫路徑改成可由環境變數指定（原文寫死 `./zoo.db`）：

```js backend/database.js（只列出變動的開頭）
import sqlite3 from 'sqlite3';
import { promisify } from 'util';

// 資料庫檔案路徑：容器裡由環境變數指定，本機開發沒設定時沿用 ./zoo.db
const DB_PATH = process.env.DB_PATH ?? './zoo.db';

const db = new sqlite3.Database(DB_PATH, (err) => {
  if (err) {
    console.error('無法開啟資料庫:', err.message);
  } else {
    console.log(`已連接到 SQLite 資料庫：${DB_PATH}`);
  }
});

// 其餘（promisify、initDatabase、export）與原文相同
```

`backend/server.js` 做三件事：連接埠可設定、多一個 `/health` 路由給健康檢查用、同時處理 SIGINT 與 SIGTERM（原文只處理 SIGINT，也就是 <kbd>Ctrl</kbd>+<kbd>C</kbd>；`docker stop` 送的是 SIGTERM，原因在 Dockerfile 一章解釋）：

```js backend/server.js
import express from 'express';
import cors from 'cors';
import { db, dbGet } from './database.js';
import animalRoutes from './routes/animals.js';

const app = express();
// 連接埠由環境變數決定，沒設定時是 3000
const PORT = Number(process.env.PORT ?? 3000);

app.use(cors());
app.use(express.json());
app.use('/api/animals', animalRoutes);

app.get('/', (req, res) => {
  res.json({ message: '動物園 API 伺服器運行中' });
});

// 健康檢查：能查詢資料庫才算健康，容器的 HEALTHCHECK 會呼叫它
app.get('/health', async (req, res) => {
  try {
    await dbGet('SELECT 1 AS ok');
    res.json({ status: 'ok' });
  } catch {
    res.status(503).json({ status: 'error' });
  }
});

const server = app.listen(PORT, () => {
  console.log(`伺服器運行在 http://localhost:${PORT}`);
});

// 優雅關閉：先停止收新連線，再關資料庫，最後結束行程
function shutdown(signal) {
  console.log(`收到 ${signal}，開始關閉`);
  server.close(() => {
    db.close(() => process.exit(0));
  });
}
process.on('SIGINT', () => shutdown('SIGINT'));
process.on('SIGTERM', () => shutdown('SIGTERM'));
```

前端只改一行：`src/services/api.js` 的 API 位址原本是 `http://localhost:3000/api`，換成「同源的相對路徑」，由前面的 nginx 把 `/api` 轉給後端：

```js frontend/src/services/api.js（只列出變動的一行）
// 預設用相對路徑 /api；要連別的後端時，建置時用 VITE_API_BASE_URL 覆蓋
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL ?? '/api';
```

`/api` 改成相對路徑之後，瀏覽器看到的前端與 API 是同一個來源（同協定、同主機、同連接埠），原本為了 5173 打 3000 而需要的 CORS 設定就不再被用到；`cors()` 留著無害，第二章之後不再提它。

現在想像把這個專案交給同事。他的電腦會在哪裡壞？

- Node 版本不同：你用 Node 24，他的系統裝的是 Node 18；`import … from 'node:…'`、內建 `fetch` 的行為與 `sqlite3` 的預編譯二進位檔，都有最低 Node 版本要求。
- 原生模組不能跨平台：`sqlite3` 含編譯過的 `.node` 二進位檔。你在 macOS（Apple Silicon）執行 `npm install`，`node_modules` 裡是 macOS 的二進位檔；他是 Windows 或 Linux，把整個資料夾壓縮寄過去（連同 `node_modules`）就載入失敗。
- 資料庫檔案是狀態，不是程式：`zoo.db` 在你的電腦上有三天累積的測試資料；他沒有這個檔案，啟動後只有種子資料，兩人看到的畫面不同卻不知道為什麼。
- 連接埠與背景服務衝突：他的 3000 已經被別的專案占用；你的 README 寫「先裝好 Node、再裝 nginx、再改設定」，他漏了一步。
- 部署時更糟：正式機器上的 Node 與 npm 版本，跟你的筆電是不同年份裝的。

每一項單獨看都有解法（`.nvmrc`、`engines`、README），但解法是「請人類照著做」。容器的做法是把這些全部寫成可執行的檔案，讓機器照著做。

## 容器要解決的是什麼

容器解決的是「環境不一致」：把應用程式連同它需要的作業系統使用者空間檔案（函式庫、Node 執行檔、你的程式碼、依賴套件）一起封裝成 image，再由 container runtime 在任何有 Docker 的主機上用同樣的檔案啟動。同事要做的事從五步縮成兩步：

```bash terminal
git clone <專案網址> zoo-docker && cd zoo-docker
docker compose up -d --build
```

兩步的前提是你已經把 Dockerfile 與 `compose.yaml` 寫好並放進版本控制。這篇的其餘部分就是在講那兩個檔案怎麼寫、為什麼這樣寫、哪些地方是新手會踩的坑。

先釐清容器「不是」什麼，避免後面的誤解：

- 不是虛擬機：虛擬機各自帶一份完整作業系統與核心；容器共用主機的 Linux 核心，所以啟動以秒計、映像以 MB 計。
- 不是打包工具：Docker 不會替你「編譯並壓縮」程式；它只是把一組檔案與啟動設定存成層。
- 不是資料保險箱：容器預設是用完即丟的，寫在容器裡的檔案在容器被刪除時一起消失（下一章會親手重現）。

{% note info %}
**Windows 與 macOS 上的 Docker**
Docker 官方文件說明：容器共用主機的核心，而 macOS 與 Windows 上的 Docker Desktop 是在它管理的一台小型 Linux 虛擬機裡執行 Linux 容器。所以在這兩個系統上，容器看到的是那台 Linux VM，「主機的檔案」要經過檔案分享才看得到，這會影響 bind mount 的行為與效能（volume 一章會再提）。
{% endnote %}

# Image、Container 與 Registry

「image」「container」「registry」是 Docker 對話裡最先會混淆的三個詞。這一章先把關係講清楚，再拆解映像名稱的結構，說明容器與一般行程到底差在哪裡，最後親手重現「容器刪除後資料消失」。

## 三個名詞的關係

Image（映像）是唯讀的封裝：它含有作業系統檔案、執行環境、依賴、你的程式碼與預設的啟動指令。Image 是不可變的（immutable），建好之後不會被改動。Container（容器）是 image 的一個執行實例：Docker 在 image 的唯讀層上面加一層可寫層，再啟動 image 指定的指令。Registry（映像倉庫）是存放與分發 image 的伺服器，預設的是 Docker Hub（`docker.io`），也有 GitHub Container Registry、Amazon ECR、Azure Container Registry、Google Artifact Registry 等。

{% mermaid graph LR %}
D["Dockerfile<br/>＋建置情境"] -->|"docker build"| I["image<br/>唯讀、分層、不可變"]
I -->|"docker run / create"| C["container<br/>image 之上多一層可寫層"]
I -->|"docker push"| R["registry<br/>Docker Hub 或自架"]
R -->|"docker pull"| I2["另一台機器上的 image"]
I2 -->|"docker run"| C2["container"]
classDef img fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
classDef ctr fill:#dcfce7,stroke:#16a34a,color:#14532d
classDef reg fill:#fef9c3,stroke:#ca8a04,color:#713f12
class I,I2 img
class C,C2 ctr
class R reg
{% endmermaid %}

同一個 image 可以同時跑出很多個 container，彼此獨立：每個容器有自己的可寫層，改動不會互相看到，也不會改動 image。`docker run` 在本機找不到 image 時會自動從 registry 拉下來（`docker pull` 則只下載、不執行）。

用比喻記：image 像類別（class），container 像實例（instance）；registry 像 npm registry，只是存的是整個執行環境而不是一個套件。

## 映像名稱：registry、repository、tag 與 digest

一個映像名稱由三段組成，官方文件的例子是 `docker.io/library/node:22-slim`：

- registry：`docker.io`，省略時預設就是 Docker Hub。
- repository：`library/node`；Docker Hub 上的官方映像都放在 `library/` 底下，所以 `node` 是 `docker.io/library/node` 的簡寫。
- tag：`22-slim`，冒號後面的標籤，用來區分同一個 repository 裡的不同版本或變體。省略時預設是 `latest`。

tag 只是貼在映像上的可移動標籤，不是版本鎖：發布者隨時可以把 `node:24-slim` 這個標籤改指向新建的映像（例如換成新的 patch 版本）。要「釘死」到某一份確切內容，要用 digest，也就是 `名稱@sha256:…` 的形式。這個差別是「`:latest` 漂移」事故的根源，映像分層那一章會展開。

自己的映像要推到 registry，名稱要符合 `[registry/]repository[:tag]`，用 `docker build -t` 指定或 `docker tag` 改名，再 `docker push`。本篇的範例都留在本機，不需要 registry。

## 容器與一般行程的差別：namespaces 與 cgroups

容器在主機上看起來就是行程：它由 container runtime 啟動，吃 CPU 與記憶體，結束時回傳結束碼。官方文件的說法是「容器是一個被隔離執行的普通行程」，它有自己的檔案系統，以及對系統的另一種視角：自己的行程列表、網路介面與主機名稱。讓一般行程變成容器的是 Linux 核心的兩組機制，概念層級的說明如下。

Namespaces（命名空間）決定「行程看得到什麼」。核心的 namespace 把一種全域資源包起來，讓 namespace 裡的行程以為自己獨占那項資源。Linux 手冊列出的種類包含：

- PID：行程編號。容器裡的第一個行程是 PID 1，看不到主機或其他容器的行程。
- Network：網路裝置、協定堆疊與連接埠。容器有自己的網卡與 IP，所以每個容器都可以聽自己的 3000 而不衝突。
- Mount：掛載點。容器有自己的檔案系統視圖，由 image 層與可寫層組成。
- UTS：主機名稱。
- IPC：System V IPC 與 POSIX 訊息佇列。
- User：使用者與群組 ID。
- Cgroup 與 Time：cgroup 根目錄的視圖，以及開機與單調時鐘。

Control groups（cgroups，控制群組）決定「行程能用多少」。Docker 官方安全文件的說法是：cgroups 提供資源計量與限制，確保每個容器得到公平份額的記憶體、CPU 與磁碟 I/O，讓單一容器無法用盡資源拖垮整台機器。你在 `docker run` 用 `--memory`（記憶體上限）與 `--cpus`（CPU 數量）設定的限制，最終就是寫進 cgroup。

把這兩點合起來，容器與一般行程的差別是：

- 同樣是主機核心上的行程，沒有另一個作業系統在跑。
- 視圖被 namespaces 切開：容器內的 `ps` 看不到外面，容器外則看得到容器的行程。
- 資源被 cgroups 限制：超過記憶體上限會被核心結束（out-of-memory kill），而不是把整台機器吃掉。
- 檔案系統是 image 疊起來的：這是一般行程沒有的。
- 預設「用完即丟」：容器的生命週期綁著它的主行程，主行程結束，容器就停了。

隔離不等於絕對安全。Docker 官方安全文件提醒：Docker 守護行程（daemon）預設需要 root 權限，除非使用 rootless 模式，而且只有受信任的使用者應該被允許控制它。能執行 `docker run` 的人，實際上等於主機上的高權限使用者，這是「以 root 執行容器內程式」與「誰能用 docker 指令」兩個問題要分開思考的原因。

## 容器檔案系統是可寫層：刪除容器，資料就沒了

每個容器在 image 的唯讀層上方有一層「容器層」（也叫可寫層），容器執行期間所有檔案的新增、修改、刪除都寫在這層；image 本身不變。容器停止時這一層保留（再 `docker start` 還在），容器被移除（`docker rm`）時這一層一起被刪除。這是第一個、也是最貴的陷阱，用最小的例子先重現一次：

```bash terminal
# 啟動一個長時間存活的容器，名稱固定為 notes
docker run -d --name notes alpine:3.21 sleep 3600

# 在容器裡寫一個檔案
docker exec notes sh -c "echo 水獺 > /note.txt"

# 停止再啟動：同一個容器，可寫層還在
docker stop notes
docker start notes
docker exec notes cat /note.txt

# 看這個容器相對於 image 改了什麼
docker diff notes

# 移除容器，再用同樣的 image 建一個新的
docker rm -f notes
docker run -d --name notes alpine:3.21 sleep 3600
docker exec notes cat /note.txt
```

預期看到的行為，每一步都由前面說明的機制決定：

- 第一次 `cat` 印出「水獺」：`stop` 與 `start` 對同一個容器操作，可寫層沒有被刪。
- `docker diff` 會列出這個容器相對 image 新增或修改的路徑，其中有 `/note.txt`。
- 最後一次 `cat` 會失敗，訊息是找不到檔案（措辭依 `cat` 的實作而定）：`rm -f` 刪掉了舊容器連同它的可寫層，新容器從乾淨的 image 開始。

把 `alpine` 換成動物園的後端、把 `/note.txt` 換成 `/data/zoo.db`，就是「SQLite 檔寫在容器內被刪光」事故。更常見的觸發點不是手動 `docker rm`，而是升級：你重新建置 image 並重建容器（`docker compose up -d --build` 會因 image 改變而重建容器）時，舊容器被取代，寫在舊可寫層的資料全部不見。解法是 volume，Volume 與 Bind Mount 一章會處理。

{% note warning %}
**停止不等於刪除，但重建等於刪除**
`docker stop`／`docker start` 與重新開機都保留可寫層；`docker rm`、`docker compose down`、換新 image 後的重建，都會丟掉它。判斷資料會不會留下來，問自己「這個容器之後會不會被重建」，答案幾乎永遠是會。
{% endnote %}

# docker run：第一個容器

`docker run` 是「建立並啟動一個容器」的單一指令，也是旗標最多的指令。這一章用一個現成的 nginx image 把最常用的旗標走過一遍，再說明容器的生命週期。這些旗標後面寫 Dockerfile 與 Compose 時全部會再出現（Compose 的欄位是它們的設定檔版本）。

## 最小示範：用 nginx 看到網頁

```bash terminal
docker run --rm --name web-demo -p 127.0.0.1:8080:80 nginx:stable-alpine
```

這一行同時用了四個旗標與一個 image 名稱：

- `--rm`：容器結束時自動移除它（官方描述還包含它關聯的匿名 volume）。試驗用的容器幾乎都應該加，避免留下一堆 `Exited` 的容器。
- `--name web-demo`：替容器取名。沒有指定時 Docker 會隨機產生名稱；名稱在同一台主機上必須唯一，已被使用時 `docker run` 會直接回報名稱衝突。
- `-p 127.0.0.1:8080:80`：把容器的 80 連接埠發布到主機的 8080，並且只綁在 127.0.0.1（本機迴路）。格式是 `[主機位址:]主機埠:容器埠`。
- `nginx:stable-alpine`：映像名稱與標籤；本機沒有就自動 pull。

啟動後用瀏覽器開 `http://127.0.0.1:8080`，會看到 nginx 的預設歡迎頁。這一行在前景執行，終端機會被占住並印出 nginx 的存取記錄；按 <kbd>Ctrl</kbd>+<kbd>C</kbd>，或在另一個終端機執行 `docker stop web-demo`，容器結束後因為有 `--rm` 而自動消失。

## 常用旗標

- `-d`（`--detach`）：在背景執行並印出容器 ID。長駐的服務（後端、資料庫）用它；`docker logs -f` 看輸出。
- `-p`（`--publish`）：發布連接埠。沒有 `-p`，容器的連接埠只在容器網路內可達，主機的瀏覽器連不到。`-P`（大寫）則是把 image 以 `EXPOSE` 宣告的埠發布到隨機的主機埠。
- `-e`（`--env`）：設定環境變數；`--env-file` 從檔案讀入。
- `--rm`：結束時自動移除。
- `-v`（`--volume`）與 `--mount`：掛載 volume 或 bind mount，下一個大章專門處理。
- `--name`：指定容器名稱。
- `-it`：合併 `-i`（保持標準輸入開啟）與 `-t`（配置虛擬終端機），要在容器裡開互動式 shell 時用。
- `--restart`：結束時的重啟策略，預設 `no`。
- `-u`（`--user`）：以指定使用者執行，格式 `<名稱或 uid>[:<群組或 gid>]`。
- `--read-only`：把容器根檔案系統掛成唯讀。
- `--init`：在容器裡放一個 init 行程，負責轉發訊號與回收子行程。
- `-m`（`--memory`）與 `--cpus`：記憶體與 CPU 上限。
- `--network`：指定要加入的網路，網路一章使用。

環境變數是最容易驗證的一項：

```bash terminal
docker run --rm -e GREETING=你好 node:24-slim node -e "console.log(process.env.GREETING)"
```

`docker run` 的格式是 `docker run [旗標] 映像 [指令 [參數…]]`：映像名稱後面的 `node -e "…"` 是在容器裡執行的指令，它會取代 image 預設的指令（Dockerfile 一章的 CMD）。這一行會印出「你好」，然後容器因主行程結束而停止、被 `--rm` 移除。

## 容器的生命週期

`docker run` 其實是兩個動作的合併：`docker create`（建立容器）加 `docker start`（啟動）。容器的狀態大致是：

- Created：已建立、尚未啟動。
- Running：主行程執行中。
- Exited：主行程結束了，容器停止但沒有被刪除，可寫層還在，可以 `docker start` 再啟動、或 `docker logs` 看最後的輸出。
- 被移除：`docker rm`，可寫層一併刪除。

`docker ps` 只列出執行中的容器，`docker ps -a` 才包含已停止的。

`docker stop` 的機制要懂，因為它跟 Dockerfile 的 CMD 寫法直接相關：它先對容器的主行程送 SIGTERM，等一段寬限時間，仍未結束再送 SIGKILL。官方文件指出這段預設寬限在 Linux 容器是 10 秒，可用 `docker stop -t` 或建立時的 `--stop-timeout` 調整；初始訊號預設是 SIGTERM，可由 Dockerfile 的 `STOPSIGNAL` 或 `--stop-signal` 改。所以「`docker stop` 很慢，每次都剛好等 10 秒」是個有名的症狀，意思是主行程沒有處理 SIGTERM，最後被 SIGKILL 強制結束；成因與解法在 CMD 與 ENTRYPOINT 一節。

# Image 怎麼分層

Dockerfile 一章的快取、體積與機密事故，都來自同一個資料模型：image 是一疊唯讀的層。這一章先把模型講清楚，再看 `docker history` 怎麼讀，以及 tag 與 digest 的差別。

## 分層與 copy-on-write

官方文件對 image 的描述是：映像由層（layer）組成，每一層只是相對前一層的差異（一組檔案變更）。會修改檔案系統的 Dockerfile 指令（`FROM`、`COPY`、`RUN` 等）會產生層；只寫設定的指令（`LABEL`、`CMD`、`ENV`、`EXPOSE` 等）只改變 image 的中繼資料，不新增有內容的層。除了最上面的容器層，每一層都是唯讀的。

{% mermaid graph LR %}
subgraph IMG["zoo-api image（全部唯讀）"]
  L1["FROM node:24-slim<br/>基底層（含作業系統與 Node）"] --> L2["COPY package*.json<br/>依賴清單"]
  L2 --> L3["RUN npm ci<br/>node_modules"]
  L3 --> L4["COPY . .<br/>應用程式碼"]
end
L4 --> RW["容器層（可寫）<br/>/data/zoo.db 寫在這裡"]
classDef ro fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
classDef rw fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
class L1,L2,L3,L4 ro
class RW rw
{% endmermaid %}

這個模型帶來四個實際後果：

- 共用與傳輸：多個 image 共用相同的層時，這些層在主機上只存一份，推送與拉取時也只傳輸對方沒有的層。你的前後端 image 若都以同一個 `node:24-slim` 為基底，這個基底只下載一次。
- 快取：某一層的輸入（指令本身與它依賴的檔案）沒變，建置時就直接重用快取的層（Dockerfile 一章展開）。
- Copy-on-write（寫入時複製）：容器要修改某個來自 image 的檔案時，這個檔案先被複製到可寫層再修改，原來的唯讀層不動。所以多個容器可以共享同一個 image，各自的改動互不影響。
- 刪除不會變小：在新的一層刪掉檔案，只是在那一層標記「這個檔案被刪了」，舊層裡的內容仍然存在、仍然占空間、仍然可以被取出。這一點與機密外洩直接相關：先 `COPY` 一個含密碼的檔案、後面再 `RUN rm`，密碼仍在前一層。

層的識別是用內容的 sha256 雜湊，所以「內容相同的層就是同一層」，這就是共用能成立的原因；這也是為什麼 digest 能作為「這份內容」的指紋。

## 用 docker history 讀懂一個 image

```bash terminal
docker image history zoo-api:1.0
docker image history --no-trunc zoo-api:1.0
```

`docker image history`（舊寫法 `docker history`）會列出建置這個 image 的每一步：`CREATED BY` 是產生該層的指令、`SIZE` 是該層大小，大小為 0B 的是只改中繼資料的指令。`--no-trunc` 不截斷長指令，`-H` 預設開啟的人類可讀格式，`-q` 只印 ID。你會用它做兩件事：找出哪一步把 image 撐大，以及——更重要的——確認 image 裡有沒有不該留下的東西。後面的機密事故會看到：任何寫進 `ENV`、`ARG` 或 `RUN` 命令列的值，都會原文出現在 `CREATED BY` 欄位。

## 標籤漂移：latest、浮動標籤與 digest

tag 是可以被重新指向的標籤。`FROM node:latest` 的意思是「建置當下 latest 指到的那個 image」，今天與半年後是不同的東西：撰寫本文時，Docker Hub 上 `node` 的 `latest`、`current`、`lts` 這幾個標籤都指向 Node.js 26，而動物園專案的教學與同站的 Node 速查是 Node 24。同一份 Dockerfile 在不同時間建置，可能得到不同的 Node 主版本、不同的 npm、甚至不同的 Debian 版本，這就是「漂移」。

標籤的穩定程度有層次，從最不穩到最穩：

- `node:latest`：隨時會跨主版本，應避免。
- `node:24-slim`：固定在 24 這個主版本與 slim 變體，次要與修補版本會移動；一般應用建議的起點，會自動吃到安全修補，也可能偶爾帶來行為變動。
- `node:24.24.0-slim`（寫到完整版本）：只有該版本的重新發布會改變它，漂移幅度很小。
- `node:24-slim@sha256:…`（digest）：完全固定內容。官方建議指南指出，釘到 digest 可以保證即使發布者替換了標籤，你拿到的仍是同一份映像；代價是你不再自動得到安全修補，所以官方也建議配合 Dependabot（`package-ecosystem: "docker"`）以 PR 的方式更新標籤與 digest。

選擇原則：開發用主版本標籤、要可重現的 CI 與正式環境用 digest 加自動更新。無論哪一種，都不要用 `latest`。

另一個容易被忽略的漂移：本機已經有一個 `node:24-slim`，`docker run` 與 `docker build` 不會自動檢查 registry 有沒有新版本（本機找不到才會 pull）。需要強制取新時用 `docker build --pull`，或 Compose 的 `docker compose up --pull always`。「我這邊建置出來的跟 CI 不一樣」常常是本機基底映像太舊。

# Dockerfile：打包後端

Dockerfile 是一份文字檔，一行一個指令，告訴 Docker 怎麼從基底 image 一層一層做出你的 image。這一章先把後端的 Dockerfile 從錯的寫到對的，再逐個指令說明，最後處理 CMD 的寫法、建置情境、快取與機密。

## 先看三種寫法：錯、勉強、正確

最容易寫出來的版本，也是網路上很多範例的樣子：

```dockerfile backend/Dockerfile（錯誤示範）
FROM node:latest
COPY . .
RUN npm install
CMD npm start
```

這四行在你的電腦上建得起來、也跑得起來，但每一行都藏著問題：

- `node:latest` 是漂移的標籤，哪一天建置就是哪一版 Node，不能重現。
- 沒有 `WORKDIR`，檔案直接倒進根目錄 `/`，與系統目錄混在一起。
- `COPY . .` 把整個資料夾放進 image，包含你的 `node_modules`（macOS 的 `sqlite3` 二進位檔）、`zoo.db`（你的測試資料，若放過真資料就等於把資料打包出去）、`.git` 與 `.env`。接著 `npm install` 看到 `node_modules` 已經在，不會重新下載對應 Linux 的二進位檔，執行時 `sqlite3` 載入失敗，錯誤訊息類似 invalid ELF header（措辭以你的環境為準）。
- 依賴安裝放在 `COPY . .` 之後：只要改一行程式碼，`npm install` 這一層的快取就失效，每次建置都重新下載套件。
- `npm install` 會裝 `devDependencies`（`nodemon` 等），正式 image 用不到。
- 以 root 執行：容器內的 Node 行程是 root，一旦應用程式有漏洞，攻擊者在容器內就是 root。
- `CMD npm start` 是 shell 形式：容器的主行程變成 `/bin/sh -c "npm start"`，`docker stop` 送出的 SIGTERM 到不了 Node。
- 資料庫沒有放在 volume 上，容器一刪資料就沒了。

改一輪之後的「勉強」版本，解掉了前面一半的問題：

```dockerfile backend/Dockerfile（勉強）
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["npm", "start"]
```

釘到 `node:24-slim`、有 `WORKDIR`、依賴放在原始碼之前、用 `npm ci --omit=dev` 照 lockfile 精準安裝並略過開發依賴。但還有三個洞：

- 沒有 `.dockerignore`：`COPY . .` 仍會把本機的 `node_modules` 蓋掉剛裝好的那份。順序是先 `npm ci` 後 `COPY . .`，後者會覆寫前者。
- 仍然是 root，也沒有健康檢查。
- `["npm", "start"]` 是 exec 形式，但主行程變成 npm、Node 是它的子行程；官方的 Node 容器最佳實踐明確建議直接用 `CMD` 啟動 Node，避免訊號被 npm 吞掉。

正確的版本：

```dockerfile backend/Dockerfile
# syntax=docker/dockerfile:1

# 釘在主版本與 slim 變體；需要完全可重現時再加上 @sha256: digest
FROM node:24-slim

# 這些預設值寫在 image 裡；Compose 或 docker run -e 都能覆蓋
ENV NODE_ENV=production \
    PORT=3000 \
    DB_PATH=/data/zoo.db

WORKDIR /app

# 1) 先只複製依賴清單，依賴沒變時這兩層與 npm ci 都吃快取
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# 2) 再複製原始碼（.dockerignore 擋掉 node_modules、*.db、.env 等）
COPY --chown=node:node . .

# 3) 資料目錄與 /app 交給 node 使用者；named volume 第一次掛上時會沿用 /data 的擁有者
RUN mkdir -p /data && chown node:node /app /data

# 4) 以非 root 的 node 使用者（uid 1000）執行
USER node

# 文件用途：這個容器聽 3000，實際發布要靠 -p 或 Compose 的 ports
EXPOSE 3000

# 健康檢查：用 node 自己打 /health，不必額外安裝 curl
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:' + process.env.PORT + '/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]

# exec 形式：node 本身就是 PID 1，能直接收到 docker stop 送的 SIGTERM
CMD ["node", "server.js"]
```

`backend/.dockerignore` 與它配套，缺了它，上面的 `COPY . .` 就會把問題帶回來：

```text backend/.dockerignore
# 依賴要在 image 裡重新安裝，不能帶主機的
**/node_modules
npm-debug.log*

# 資料與機密不進 image
**/*.db
**/*.db-journal
.env
.env.*
!.env.example

# 版本控制與文件
.git
*.md
```

## 指令逐一說明

每個指令都回答一個問題。以下對照上面那份正確版本。

`FROM node:24-slim` 決定基底。每個 Dockerfile 必須以 `FROM` 開頭（前面只能有解析器指令、註解與全域 `ARG`）。`slim` 變體是去掉大部分用不到的套件的 Debian 版本，體積比預設的完整版小很多，又不像 Alpine 換了 C 函式庫（musl）。`sqlite3` 的預編譯二進位檔同時支援 glibc 與 musl 的 Linux x64／arm64，所以 slim 與 alpine 都能直接裝，不必在 image 裡安裝編譯器；但原生模組一般來說在 glibc 的 Debian 上最少意外，這是選 slim 的理由。

`# syntax=docker/dockerfile:1` 是解析器指令，必須放在檔案最前面。它讓 BuildKit 在建置前拉取最新的穩定 Dockerfile 前端，確保 `RUN --mount` 等新語法可用。

`ENV` 設定環境變數，同時存在於建置階段與執行階段的容器行程；它會寫進 image 的中繼資料，任何拿到 image 的人用 `docker image inspect` 都看得到。因此 `ENV` 只放設定預設值，不放機密。`NODE_ENV=production` 是 Node 生態的慣例，Express 與許多套件在這個值下會關掉除錯行為。

`WORKDIR /app` 設定後續 `RUN`、`CMD`、`COPY` 等指令的工作目錄，目錄不存在會自動建立，相對路徑接在前一個 `WORKDIR` 之後。不寫就是 `/`。

`COPY 來源 目的` 從建置情境複製檔案進 image。沒有 `--chown` 時，複製進去的檔案擁有者是 UID 0（root）。`--chown=node:node` 會讓檔案屬於 node 使用者，名稱要能在 image 的 `/etc/passwd` 與 `/etc/group` 解析，解不出來建置會失敗。官方 Node 映像提供 uid 為 1000 的 `node` 使用者，專門給這個用途。

`RUN` 在建置時執行指令並把結果存成新層。`npm ci` 與 `npm install` 的差別：`ci` 完全依照 `package-lock.json` 安裝、鎖定檔與 `package.json` 不一致時直接失敗、會先清掉既有的 `node_modules`，適合建置與 CI；`--omit=dev` 略過 `devDependencies`。

`USER node` 讓之後的 `RUN`、`CMD` 與容器啟動的主行程都以這個使用者執行。官方建議指南說：服務可以不用特權執行時，就用 `USER` 切到非 root 使用者，並建議使用明確的 UID／GID，因為自動分配的 ID 可能隨重新建置而改變。

`EXPOSE 3000` 只是文件：它宣告容器預期聽哪個連接埠，並不會發布。要讓主機連得到，仍然要 `-p`（或 `-P` 發布所有 `EXPOSE` 的埠到隨機主機埠）。預設通訊協定是 TCP，UDP 要寫 `EXPOSE 5353/udp`。

`HEALTHCHECK` 定義「怎麼判斷這個容器是健康的」。官方文件列出的選項與預設值：`--interval`（預設 30 秒）、`--timeout`（預設 30 秒）、`--start-period`（預設 0 秒）、`--start-interval`（預設 5 秒，需要 Engine 25.0 以上）、`--retries`（預設 3）。指令的結束碼 0 代表健康、1 代表不健康、2 保留不要用。超過 `--timeout` 的檢查視為失敗；`--start-period` 內的失敗不計入 `--retries`。檢查指令輸出的前 4096 位元組存在 `docker inspect` 看得到的狀態裡，狀態變化會產生 `health_status` 事件。一個 Dockerfile 只有最後一個 `HEALTHCHECK` 生效，`HEALTHCHECK NONE` 可以關掉基底 image 帶來的檢查。

上面用 `node -e` 當檢查指令，是因為 slim 映像沒有 `curl` 之類的工具，而 Node 24 內建 `fetch`。這個一行腳本的邏輯是：打 `/health`，HTTP 狀態 2xx 就以 0 結束，其餘（含連線失敗）以 1 結束。

`CMD` 設定容器的預設啟動指令，下一節專門講。

## CMD 與 ENTRYPOINT：exec 形式與 shell 形式

`CMD`、`ENTRYPOINT` 與 `RUN` 都有兩種寫法：

- exec 形式：`CMD ["node", "server.js"]`，JSON 陣列（一定用雙引號）。Docker 直接執行這個程式，沒有 shell，所以 `$VAR` 不會被 shell 展開。
- shell 形式：`CMD node server.js`。Docker 實際執行的是 `/bin/sh -c "node server.js"`，shell 是容器的主行程，你的程式是它的子行程。

差別在於訊號。容器的主行程是 PID 1，`docker stop` 把 SIGTERM 送給它。shell 形式下 PID 1 是 `sh`，而 `sh` 不會把訊號轉給子行程，Node 永遠收不到 SIGTERM，等滿寬限時間（Linux 預設 10 秒）後被 SIGKILL 強制結束，連資料庫的 `db.close()` 都來不及跑。官方文件對 shell 形式的 `ENTRYPOINT` 也寫得很直接：行程不是 PID 1，不會收到 `docker stop` 送的 SIGTERM。

exec 形式把 Node 本身放在 PID 1，訊號到得了；但 PID 1 還有第二個陷阱。Linux 對 PID 1 有特殊規則：核心不會對 PID 1 套用「預設的終止動作」，行程必須自己註冊訊號處理函式才會被 SIGTERM 結束。這就是前面 `server.js` 要補 `process.on('SIGTERM', …)` 的原因：原文只處理了 SIGINT，部署成容器後等於收不到停止訊號。Node 官方的 Docker 最佳實踐也提醒：Node.js 並非為了當 PID 1 而設計，可以用 `docker run --init`（Compose 是 `init: true`）在容器裡放一個很小的 init 行程，負責轉發訊號與回收殭屍子行程。本篇的 Compose 檔兩個都做：程式處理 SIGTERM，並開 `init: true`。

至於為什麼不用 `CMD ["npm", "start"]`：npm 變成主行程，Node 變成子行程，訊號先到 npm，官方最佳實踐說的是「避免訊號被 npm 吞掉」，所以直接寫 `["node", "server.js"]`。開發時想要自動重啟，不要用 `nodemon`，Node 24 內建 `node --watch`（見 {% post_link nodejs-24-modern-cheatsheet Node.js 24 現代基礎速查 %}），也可以用 Compose 的 `develop.watch`（Compose 一章）。

`ENTRYPOINT` 與 `CMD` 搭配時的規則，官方文件整理如下：

- 兩個都沒寫：容器沒有東西可以跑，`docker run` 會出錯。
- 只有 `CMD`（exec 形式）：就是預設指令，`docker run 映像 其他指令` 會整個取代它。
- `ENTRYPOINT` exec 形式加 `CMD` exec 形式：`CMD` 變成 `ENTRYPOINT` 的預設參數，`docker run 映像 參數…` 只取代參數。
- `ENTRYPOINT` shell 形式：一律包在 `/bin/sh -c` 裡，`CMD` 與 `docker run` 的參數都被忽略。
- 只有最後一個 `ENTRYPOINT` 與最後一個 `CMD` 生效；`docker run --entrypoint` 可以覆蓋 `ENTRYPOINT`；設定 `ENTRYPOINT` 會把從基底 image 繼承來的 `CMD` 清空。

實務上的分工：`ENTRYPOINT` 放「這個 image 是什麼程式」，`CMD` 放「預設參數」。例如讓 image 像一個指令：

```dockerfile Dockerfile.cli（示意）
ENTRYPOINT ["node", "scripts/seed.js"]
CMD ["--count", "5"]
```

`docker run 映像` 執行 `node scripts/seed.js --count 5`，`docker run 映像 --count 100` 只換參數。如果入口是一支你自己寫的啟動腳本（先做資料庫遷移再啟動服務），官方建議腳本最後用 `exec "$@"`，讓真正的服務取代腳本成為 PID 1，才能收到訊號。

## .dockerignore 與建置情境

`docker build -t zoo-api:1.0 backend` 最後那個 `backend` 是建置情境（build context）：Docker 把這個資料夾的內容交給建置器，`COPY` 與 `ADD` 只能參考情境裡的檔案。情境的根目錄若有 `.dockerignore`，符合規則的檔案會在送給建置器前被移除，這同時帶來兩個好處：不該進 image 的東西進不去，以及情境變小、建置更快（遠端建置器尤其明顯）。

語法跟 `.gitignore` 相近但有幾個差異，上面那份檔案同時示範了：

- 每行一個模式，`#` 開頭是註解，採 Go 的 `filepath.Match` 規則。
- 模式預設只比對情境根目錄這一層：`node_modules` 只擋根目錄的，子資料夾裡的 `node_modules` 要寫 `**/node_modules`。`**` 可比對任意層（包含零層）。
- 開頭的 `!` 是例外，重新納入，而且最後一條符合的規則勝出，順序會影響結果：上面先擋 `.env.*` 再 `!.env.example`，範例檔才會留下來。
- 一個專案有多個 Dockerfile 時，可以放 `Dockerfile 名稱.dockerignore`（例如 `build.Dockerfile.dockerignore`），它的優先權高於根目錄的 `.dockerignore`。
- `Dockerfile` 與 `.dockerignore` 本身永遠會送給建置器（建置需要它們），只是不能用 `COPY` 複製進 image。

`.dockerignore` 還有一個容易忽略的功能：它是快取的守門員。`COPY . .` 的快取是否失效，取決於被複製進來的檔案內容；若 `.git`、log、暫存檔沒被擋掉，這些檔案一變，這一層與之後所有層的快取就失效。

## 快取失效機制：為什麼 COPY package.json 要放前面

建置時 Docker 從上往下逐指令判斷：這一層的輸入（指令文字，加上 `COPY` 進來的檔案內容）跟上次一樣，就直接重用上次的結果；不一樣就重新執行，而且「一層失效，之後所有的層都必須重建」，即使後面的指令本身沒變。所以排列的原則是：變動少的放上面，變動頻繁的放下面。

動物園後端的改動頻率差很多：程式碼一天改幾十次，`package.json` 與 `package-lock.json` 一週才改一次。比較兩種順序，假設只改了 `routes/animals.js` 一行：

```dockerfile backend/Dockerfile（錯誤順序）
COPY . .
RUN npm ci --omit=dev
```

`COPY . .` 的輸入包含那個被改動的檔案，這一層失效，後面的 `npm ci` 跟著重跑，每次改一行都重新下載全部套件。

```dockerfile backend/Dockerfile（正確順序）
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
```

第一個 `COPY` 的輸入只有兩個清單檔，沒變就命中快取；`npm ci` 的輸入是前一層加上指令本身，同樣命中；只有最後的 `COPY . .` 失效並重跑。結果是改程式碼的建置從「重裝依賴」縮成「複製檔案」。反過來，只要改了 `package.json` 或 `package-lock.json`，第一個 `COPY` 就失效，後面全部重跑，這是預期行為。

{% mermaid graph LR %}
A["FROM node:24-slim<br/>快取命中"] --> B["COPY package*.json<br/>快取命中"]
B --> C["RUN npm ci<br/>快取命中"]
C --> D["COPY . .<br/>內容變了：重建"]
D --> E["之後的層<br/>一律重建"]
classDef hit fill:#dcfce7,stroke:#16a34a,color:#14532d
classDef miss fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
class A,B,C hit
class D,E miss
{% endmermaid %}

這張圖畫的是「只改程式碼」的情況。要看建置過程每一步有沒有命中，用 `docker build --progress=plain`（輸出完整的逐步記錄，`auto` 在有終端機時是 `tty` 形式）；要故意跳過快取用 `--no-cache`。

## BuildKit 快取掛載與建置機密

即使依賴層失效（例如你加了一個套件），多數套件其實已經在上次下載過。`RUN --mount=type=cache` 把一個資料夾掛成跨建置持久的快取，讓套件管理器不必重新下載。BuildKit 是現行 Docker Engine 與 Docker Desktop 的預設建置器，所以不必另外啟用。

```dockerfile backend/Dockerfile（相關兩行）
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
```

`/root/.npm` 是 npm 預設的快取位置（建置時以 root 執行）。官方文件給出的選項：

- `target`（別名 `dst`、`destination`）：掛載路徑。
- `id`：快取的識別名稱，預設等於 `target`；兩個不同專案若要共用同一份快取，用相同的 `id`。
- `sharing`：`shared`（預設，多個建置可同時使用）、`private`、`locked`（一次只讓一個建置使用，`apt` 這類不支援併發的套件管理器用它）。
- `ro`、`from`、`mode`、`uid`／`gid`：唯讀、以某個階段或映像當來源、新建目錄的權限與擁有者（預設 `0755`、`0`）。

要記住的邊界有兩個：快取掛載的內容不會進 image，所以 image 不會變大；建置也不應該依賴它裡面有東西（它可能被清掉，也不會被包含在匯出的建置快取裡），所以它只加速、不影響結果。其他語言的寫法由官方文件給出，例如 pip 是 `--mount=type=cache,target=/root/.cache/pip`、Go 是 `/go/pkg/mod` 與 `/root/.cache/go-build`、apt 是 `/var/cache/apt` 與 `/var/lib/apt`（兩者都用 `sharing=locked`）；每種工具的快取路徑要看該工具的文件。

另一種 `--mount` 是 `type=secret`，處理的是「建置時需要機密、但機密不能留在 image」。例如公司的私有 npm registry 需要一個 `.npmrc` 憑證：

```dockerfile backend/Dockerfile（私有 registry 的 npm ci）
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
```

```bash terminal
docker build --secret id=npmrc,src=$HOME/.npmrc -t zoo-api:1.0 backend
```

機密只在這個 `RUN` 執行的那一刻以檔案的形式出現在 `target`，指令結束後掛載消失，既不在任何一層，也不會出現在 `docker history`。若不指定 `target`，預設掛在 `/run/secrets/<id>`；`env=` 可以改成以環境變數提供。官方文件對 `ARG` 與 `ENV` 的態度很明確：建置參數與環境變數不適合傳遞機密，因為它們的值會留在最終的 image 裡。

## 建置並執行後端

```bash terminal
cd zoo-docker
docker build -t zoo-api:1.0 backend
docker run -d --name zoo-api -p 127.0.0.1:3000:3000 zoo-api:1.0
docker ps
```

`docker build -t zoo-api:1.0 backend` 把 `backend/` 當情境，用其中的 `Dockerfile` 建出名為 `zoo-api`、標籤 `1.0` 的 image（`-f` 可以指定別的 Dockerfile 檔名，`--build-arg` 傳建置參數）。`docker build` 是 `docker buildx build` 的別名。

啟動後，容器的健康狀態會先是 starting，通過第一次檢查後變成 healthy：

```bash terminal
# 看健康狀態（starting → healthy）
docker inspect --format '{{.State.Health.Status}}' zoo-api

curl -s http://127.0.0.1:3000/health
curl -s http://127.0.0.1:3000/api/animals
```

`/health` 回傳 `{"status":"ok"}`。`/api/animals` 在第一次啟動、資料庫是空的時候，由 `database.js` 的 `initDatabase` 插入五筆種子資料，回應是 JSON 陣列，依 `ORDER BY id DESC` 排序，所以第一筆是 id 5 的熊貓。`docker logs zoo-api` 會看到「已連接到 SQLite 資料庫：/data/zoo.db」與「已插入初始資料」。

這個狀態有一個問題，下一章直接面對：`/data/zoo.db` 現在在這個容器的可寫層裡。

# Volume 與 Bind Mount

容器層「用完即丟」的特性對程式碼是好事、對資料是災難。Docker 提供三種把資料放在容器之外的方式：volume、bind mount 與 tmpfs。這一章先重現事故，再依序處理 named volume、bind mount，最後給選擇原則。

## SQLite 檔寫在容器內被刪光

接續上一章的容器，新增一筆資料，然後把容器砍掉重建，這是你每次升級 image 都會做的動作：

```bash terminal
curl -s -X POST http://127.0.0.1:3000/api/animals -H "Content-Type: application/json" -d '{"name":"水獺","weight":8.5,"description":"愛玩石頭"}'

# 模擬升級：移除舊容器、用同一個 image 建新容器
docker rm -f zoo-api
docker run -d --name zoo-api -p 127.0.0.1:3000:3000 zoo-api:1.0

curl -s http://127.0.0.1:3000/api/animals
```

新增時 API 回 201 並帶回新資料（`id` 為 6）。重建之後，`GET /api/animals` 只剩五筆種子資料，水獺不見了：舊容器的可寫層連同 `/data/zoo.db` 一起被刪掉，新容器從 image 開始，`initDatabase` 發現資料表是空的，重新種了一次。

這個事故特別隱蔽，因為過程中沒有任何錯誤訊息，服務一直是健康的；它在 demo 環境不會被發現，在正式環境升級時才發生。

## Named volume

Volume 由 Docker 管理：資料存在主機檔案系統上由 Docker 管理的位置，生命週期獨立於容器，容器被刪除後仍在。官方文件的建議是：需要持久化、又不需要在主機上直接編輯的資料，預設用 volume。

```bash terminal
docker rm -f zoo-api
docker volume create zoo-data
docker run -d --name zoo-api -p 127.0.0.1:3000:3000 -v zoo-data:/data zoo-api:1.0
```

`-v zoo-data:/data` 的格式是 `-v 來源:容器內路徑[:選項]`：來源是 volume 名稱時就是 named volume。等價的 `--mount` 寫法比較囉嗦、但每個欄位都有名字，官方稱它為偏好寫法（volume 的子目錄掛載、驅動程式選項等進階功能只有它能用）：

```bash terminal
docker run -d --name zoo-api -p 127.0.0.1:3000:3000 --mount type=volume,src=zoo-data,dst=/data zoo-api:1.0
```

現在重做一次事故重現：新增水獺、`docker rm -f zoo-api`、用同一行 `docker run` 再建一個容器，`GET /api/animals` 會看到水獺還在。容器是用完即丟的，資料活在 `zoo-data` 這個 volume 裡。

幾個要懂的機制：

- 第一次掛載會「複製」：官方文件指出，若容器掛上一個全新的空 volume，而容器內的掛載路徑已經有檔案，Docker 會把那些檔案複製進 volume（`volume-nocopy` 可以關掉）。這就是 Dockerfile 裡先 `mkdir -p /data && chown node:node /data` 的作用：volume 第一次建立時，沿用這個目錄的內容與擁有者，node 使用者才有權限寫入。
- 掛載會遮蓋：掛一個非空 volume 到某個路徑，會蓋住 image 在該路徑原有的檔案；想再看到它們，要重建容器、不帶這個掛載。
- named 與 anonymous：`-v /data`（只寫容器路徑）會建立一個隨機名稱的匿名 volume，不會被自動重用，而且 `docker run --rm` 結束時會連它一起刪掉；named volume 不會被 `--rm` 刪。資料要保留就一律取名字。
- 查看：`docker volume ls` 列出、`docker volume inspect zoo-data` 顯示驅動程式與掛載點（`Mountpoint`）。官方文件的立場是：不要在主機上直接動 volume 裡的檔案，要存取就透過掛載它的容器。在 macOS 與 Windows 的 Docker Desktop 上，這個路徑在 Linux 虛擬機內，主機根本看不到。
- 清除：`docker volume rm zoo-data` 刪除一個、`docker volume prune` 刪除沒有被使用的。

備份一個 volume，官方文件的做法是起一個臨時容器掛載它，再把內容打包到主機資料夾：

```bash terminal
docker run --rm -v zoo-data:/data:ro -v "$(pwd)":/backup alpine:3.21 tar czf /backup/zoo-data.tgz -C /data .
```

有一個 SQLite 專屬的警告：資料庫正在寫入時直接複製檔案，可能得到不一致的備份。比較穩的做法是先停止容器再備份，或使用 SQLite 自己的備份機制（`sqlite3` 命令列的 `.backup`、SQL 的 `VACUUM INTO`），而不是檔案層級的複製。

## Bind mount

Bind mount 把主機上的一個路徑直接掛進容器，兩邊看到的是同一份檔案，可以同時讀寫。它適合「主機和容器都要編輯同一批檔案」的情境，最典型的是開發時掛原始碼，改了立刻在容器裡生效。

```bash terminal
# 把主機的 ./data 掛成容器的 /data（-v 在來源不存在時會自動建立成資料夾）
docker run -d --name zoo-api -p 127.0.0.1:3000:3000 -v "$(pwd)/data":/data zoo-api:1.0

# --mount 更嚴格：來源不存在直接報錯，不會偷偷建出一個資料夾
docker run -d --name zoo-api -p 127.0.0.1:3000:3000 --mount type=bind,src="$(pwd)/data",dst=/data zoo-api:1.0
```

`-v` 與 `--mount` 對 bind mount 的差別，官方文件列得很清楚：`-v` 遇到不存在的主機路徑會自動建立成資料夾（而且永遠是資料夾）；`--mount` 會報錯，除非加 `bind-create-src`。拼錯路徑時，`-v` 會悄悄建出一個新的空資料夾，你的程式寫進去，卻不是你以為的那一份。`readonly`（`ro`）可以讓容器只能讀，限制它對主機檔案的破壞。

Bind mount 的代價與風險：

- 它預設對主機有讀寫權限：容器裡的行程可以建立、修改、刪除主機上的檔案，包含系統檔案。掛原始碼時盡量用 `ro`，需要寫入的只掛特定資料夾。
- 它依賴主機的目錄結構與權限，沒有 Docker 的管理：在 Linux 主機上，容器以 uid 1000 寫入，主機資料夾若屬於別的使用者就會 permission denied；named volume 沒有這個問題，因為上面說的「複製擁有者」。
- 在 Docker Desktop 上，bind mount 要跨越到 Linux 虛擬機的檔案分享，效能比 named volume 差；遠端的 Docker daemon 則完全無法掛載你本機的路徑，因為 bind mount 是在 daemon 所在的主機上解析的。
- 掛在非空路徑會遮蓋 image 原有的內容，跟 volume 一樣。

## 怎麼選：volume、bind mount 與 tmpfs

- 要持久化、由 Docker 管理（資料庫檔、上傳檔、索引）→ named volume。動物園的 `zoo.db` 就是。
- 主機與容器要同時編輯同一批檔案（開發時掛原始碼、掛設定檔）→ bind mount，能唯讀就唯讀。
- 暫時、敏感、不能落地的資料（暫存快取、一次性的憑證檔）→ tmpfs，只存在記憶體，容器停止就消失。
- 不要期待：volume 不是備份。它只保證「容器被刪時資料不跟著刪」，不保證磁碟壞了或被 `docker compose down -v` 時資料還在。

另一條界線：SQLite 是單檔資料庫，同一時間只能有一個寫入者，所以這個 volume 只能被一個 `api` 容器使用；容器想水平擴充成多份，就要換成真正的資料庫伺服器（例如 PostgreSQL 的容器，資料放在它自己的 volume）。這是 SQLite 的取捨，不是 Docker 的。

# 網路：自訂 bridge 與服務名稱

後端有了、資料有了，下一個問題是前端容器怎麼找到後端容器。這一章講 Docker 預設的網路行為、為什麼要自建網路，以及「用名稱互相連線」是怎麼運作的；Compose 替你做的就是這一章手動做的事。

## 預設 bridge 與自訂 bridge

Docker 預設用 bridge（橋接）驅動程式建立網路，每個容器有自己的虛擬網卡與 IP。官方文件整理了預設 bridge 與使用者自訂 bridge 的差別：

- DNS：自訂 bridge 上的容器可以用名稱或別名互相解析；預設 bridge 上只能用 IP 位址（除非用已被視為過時的 `--link`）。容器的 IP 會隨重建而變，名稱才是穩定的。
- 隔離：沒指定 `--network` 的容器都進預設 bridge，彼此可以通訊，包含不相關的專案；自訂 bridge 只有成員之間能通。
- 動態調整：可以在容器執行中把它接上或拔離自訂網路；預設 bridge 則要停掉重建。
- 可個別設定：每個自訂 bridge 有自己的 MTU、iptables 規則等設定。

結論：只要有一個以上的容器需要互相連線，就自建網路，不要用預設 bridge。

## 手動連線兩個容器

```bash terminal
docker rm -f zoo-api
docker network create zoo-net

# 後端加入 zoo-net，這次不用 -p：它不需要被主機直接連到
docker run -d --name api --network zoo-net -v zoo-data:/data zoo-api:1.0

# 在同一個網路裡開一個臨時容器，用「容器名稱」連後端
docker run --rm --network zoo-net node:24-slim node -e "fetch('http://api:3000/health').then(r => r.text()).then(console.log)"
```

最後一行會印出 `{"status":"ok"}`。這裡主機沒有發布任何埠，連線完全發生在 `zoo-net` 裡：臨時容器對名稱 `api` 做 DNS 查詢，由 Docker 內建的 DNS 解析成後端容器目前的 IP，再連到後端容器的 3000 埠。幾個重點：

- 名稱就是 `--name`（以及 `--network-alias` 設定的別名）。換掉後端容器、IP 變了，只要名稱不變，連線端不必改。
- 同一個自訂網路裡的容器可以互相連到對方的所有埠，不必 `-p`。`-p` 只決定「網路之外（含主機）能不能連進來」。
- 容器之間用的是容器埠（`api:3000`），不是主機埠；主機埠只在從網路外部連進來時才有意義。這是新手常犯的錯：把 Compose 的 `"8080:80"` 的 8080 寫進另一個服務的連線字串，永遠連不通。
- 自訂網路用 `docker network create` 建立；移除網路前要先把接在上面的容器拔離，再 `docker network rm`。

## 發布連接埠與只綁 127.0.0.1

`-p 8080:80`（沒寫主機位址）會把埠發布在主機的所有網路介面（IPv4 與 IPv6）。官方文件對此有一則重要警告：這些埠會從外部直接連得到，即使你用 UFW 設了防火牆規則也一樣，因為 Docker 自己管理 iptables 規則，發布的埠不經過 UFW 的規則鏈。意思是：在一台有公網 IP 的主機上，`docker run -p 3000:3000` 等於把後端直接開在網際網路上。

預防方式是明確寫出主機位址：

- `-p 127.0.0.1:3000:3000`：只有本機能連。開發與「前面還有反向代理」的服務都用這個。
- `-p 3000:3000`：所有介面。只有確定要對外時才用，而且要知道防火牆擋不住。
- 不寫 `-p`：根本不發布，只有同網路的容器連得到。動物園的 `api` 就是這樣，它只被前端的 nginx 呼叫，不需要任何人從外面直連。

另一個對偶的錯誤發生在容器內部：如果你的程式在容器裡綁在 `127.0.0.1`（例如 `app.listen(3000, '127.0.0.1')`），這個「本機」是容器自己的網路命名空間的迴路介面，即使有 `-p`，從主機也連不進去，因為 Docker 轉發的流量是打到容器的對外網卡。容器裡的服務要聽 `0.0.0.0`（或不指定位址，Express 的 `app.listen(PORT)` 就是這樣）。主機端的 `127.0.0.1` 管的是「誰能連到發布的埠」，容器端的綁定位址管的是「容器內哪張網卡在聽」，兩件事不要混在一起。

# 多階段建置：前端

前端與後端不同：Vite 專案在開發時需要 Node 與整個 `node_modules`，但上線時只需要 `dist/` 裡的靜態檔，用 nginx 就能提供。多階段建置（multi-stage build）讓同一份 Dockerfile 先用完整的工具鏈建置，再把產出物複製到一個乾淨的執行 image，建置工具不會留在最終的 image 裡。

## 多階段 Dockerfile

```dockerfile frontend/Dockerfile
# syntax=docker/dockerfile:1

# ---------- 階段一：用 Node 建置前端 ----------
FROM node:24-slim AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .

# 建置時決定前端打哪個 API 位址；/api 配合 nginx 反向代理
ARG VITE_API_BASE_URL=/api
RUN npm run build

# ---------- 階段二：用 nginx 提供靜態檔 ----------
FROM nginx:stable-alpine AS runtime

# 自己的 nginx 設定取代預設的 default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf

# 只複製建置產出物；Node、node_modules、原始碼都不會進這個 image
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
```

```text frontend/.dockerignore
**/node_modules
dist
.env
.env.*
!.env.example
.git
*.md
```

每個 `FROM` 開啟一個新的階段，用 `AS 名稱` 取名（不取名只能用 0、1 的編號，日後改順序就壞）。`COPY --from=build` 從前一個階段取檔案；也可以從外部 image 取，例如 `COPY --from=nginx:stable-alpine /etc/nginx/nginx.conf /nginx.conf`。最後出貨的 image 只包含最後一個階段，所以：

- 最終 image 只有 nginx 與 `dist/`，沒有 Node、沒有 `node_modules`、沒有原始碼，體積與攻擊面都小很多。
- 階段之間的快取各自獨立：只改了 `nginx.conf`，階段一完全命中快取。
- `docker build --target build` 可以停在某個階段，用來除錯或做出專門的開發 image；BuildKit 只會建置目標階段實際依賴的階段，沒用到的會被略過。

`ARG VITE_API_BASE_URL=/api` 是建置參數：只在建置期間存在，Vite 在 `npm run build` 時讀到它，把 `import.meta.env.VITE_API_BASE_URL` 靜態替換成字面值寫進 `dist/` 的 JavaScript。這跟 {% post_link vite-8-vitest-4-toolchain Vite 與 Vitest 工具鏈 %} 說的是同一件事：`VITE_` 變數在建置時就固定了，不是執行時讀取。所以「同一個 image 要在不同環境連不同 API」做不到；本篇的解法是讓前端永遠打 `/api`，由 nginx 決定轉給誰，換環境時改 nginx 的設定，而不是重新建置前端。

## nginx.conf：靜態檔、SPA 回退與 API 轉發

```nginx frontend/nginx.conf
server {
  listen 80;
  server_name _;

  root /usr/share/nginx/html;
  index index.html;

  # /api 開頭的請求轉給後端容器；api 是 Compose 服務名稱（Docker 網路內的 DNS 名稱）
  location /api/ {
    proxy_pass http://api:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  # Vite 輸出的 assets/ 檔名帶內容雜湊，可以放心長期快取
  location /assets/ {
    expires 1y;
  }

  # React Router 的前端路由：找不到實體檔案就回 index.html
  location / {
    try_files $uri $uri/ /index.html;
  }
}
```

三個 `location` 各管一件事：

- `/api/`：`proxy_pass` 後面沒有路徑，請求的路徑原樣轉給後端，所以瀏覽器打 `/api/animals` 到後端就是 `/api/animals`，與後端路由吻合。`api` 這個名稱靠 Docker 網路的 DNS 解析，所以這個 nginx 容器必須與 `api` 在同一個網路裡。
- `/assets/`：檔名帶雜湊，內容變了檔名就變，可以快取一年。
- `/`：單頁應用的路由（例如 `/animals/3`）在伺服器上沒有對應檔案；`try_files` 找不到就回 `index.html`，讓前端路由接手。沒有這行，使用者在子路徑按重新整理就會得到 404。

這份設定有一個與容器有關的行為要知道：nginx 在啟動時解析 `proxy_pass` 裡的主機名稱，並快取結果。兩個後果：

- 啟動時 `api` 還不存在或解析不到，nginx 會啟動失敗（錯誤訊息類似 host not found in upstream）。所以 `web` 必須等 `api` 啟動後才啟動，Compose 的 `depends_on` 就是在處理這件事。
- `api` 之後被重建、拿到新的 IP，nginx 仍然連舊的 IP，請求會得到 502。Compose 的 `depends_on` 長語法有 `restart: true`，讓 Compose 在更新 `api` 之後連帶重啟 `web`，下一章會用上它。

## 建置時與執行時：設定與機密該放哪裡

多階段建置容易讓人誤以為「前面的階段不會出貨，所以放什麼都沒關係」。事實是：最終 image 只含最後一階段的層，但建置參數與環境變數若寫在最終階段，就會留下。用一個最常見的錯誤示範：

```dockerfile backend/Dockerfile（錯誤示範：機密寫進 image）
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
ENV ADMIN_TOKEN=zoo-prod-9f3a7c1e
CMD ["node", "server.js"]
```

建置後，任何拿到這個 image 的人（推到 registry 之後，是所有有拉取權限的人）都可以：

```bash terminal
docker image history --no-trunc zoo-api:bad
docker image inspect --format '{{json .Config.Env}}' zoo-api:bad
```

兩個指令都會原文印出 `ADMIN_TOKEN=zoo-prod-9f3a7c1e`：`docker history` 的 `CREATED BY` 欄位列出了那個 `ENV` 指令，`inspect` 的 `Config.Env` 列出環境變數。`ARG` 也一樣：官方文件明說，傳給建置的參數與環境變數都不適合放機密，因為值會留在最終的 image 裡。先 `COPY` 一個含機密的檔案、之後再 `RUN rm` 也沒用，前面提過，刪除只是在新一層標記，舊層裡的檔案還在。

處理原則：

- 建置時才需要的機密（私有 registry 的憑證）→ `RUN --mount=type=secret`，不進任何一層。
- 執行時才需要的設定與機密（API 金鑰、資料庫密碼）→ 不放進 image，在啟動容器時才注入：`docker run -e` 或 `--env-file`，Compose 的 `environment` 與 `env_file`。image 保持「沒有任何環境特定的內容」，才能在測試與正式環境用同一個。
- 注入的環境變數也不是絕對保密：能執行 `docker inspect` 的人看得到容器的環境變數。需要更強保護的場景用編排平台的 secrets 機制，那已超出本篇範圍。
- 機密一旦寫進過 image 並推出去，就當它已經外洩：輪替它，而不是只重建 image。

## 取捨：nginx、Node 或 CDN 提供前端

這份 Dockerfile 選了「nginx 提供靜態檔並轉發 API」，其他做法也合理：

- 讓後端的 Express 順便提供 `dist/`（`express.static`）→ 只有一個容器、不需要 nginx 設定，也不會有 CORS 與反向代理的問題；代價是前端與 API 一起部署、一起擴充，靜態檔的快取與壓縮要自己處理。小專案很合理。
- nginx 或其他反向代理在前面（本篇做法）→ 靜態檔交給專門的伺服器，API 位址集中在一個設定檔，後端不必開放給外部；代價是多一個容器與一份 nginx 設定，且要處理名稱解析的行為。
- 靜態檔放 CDN 或靜態託管服務 → 不需要自己維運前端容器，前端與後端各自獨立部署；代價是 API 要處理跨來源（CORS）與位址設定。
- 官方 `nginx` 映像預設以 root 啟動 master 行程（worker 用 `nginx` 使用者）；要整個以非 root 執行，官方文件建議改用 `nginxinc/nginx-unprivileged`（它聽的是非特權埠，需要同步調整 `listen` 與發布的埠）。學習階段用官方映像即可，正式環境再評估。

# Compose：一份檔案管理整個應用

前面的 `docker build` 與 `docker run` 指令加起來已經十幾行，而且順序、網路、volume 名稱都靠人記。Docker Compose 把這些寫成 `compose.yaml`，用 `docker compose` 一個指令啟動、停止與重建整個應用，檔案放進版本控制，同事得到的就是同一個環境。

## compose.yaml 全貌

Compose 預設在目前資料夾找 `compose.yaml`（官方偏好的名稱），也接受 `compose.yml`，以及向下相容的 `docker-compose.yaml` 與 `docker-compose.yml`；同時存在時優先用 `compose.yaml`。檔案最上面不需要寫 `version`：官方規格說頂層的 `version` 只是資訊性的，寫了會收到「已過時」的警告，Compose 一律用最新的 schema 驗證，不看這個欄位。頂層的 `name` 則是專案名稱，沒用指令列覆蓋時，它就是專案名稱。

`.env` 與 `compose.yaml` 放在同一層，Compose 會自動讀它來做變數替換：

```text .env
# 發布到主機的連接埠，compose.yaml 以 ${WEB_PORT:-8080} 引用
WEB_PORT=8080
```

```yaml compose.yaml
name: zoo

services:
  api:
    build:
      context: ./backend
    image: zoo-api:1.0
    init: true
    restart: unless-stopped
    environment:
      DB_PATH: /data/zoo.db
    env_file:
      - path: ./backend/.env.local
        required: false
    volumes:
      - data:/data
    # 沒有 ports：api 不對外，只有 web 透過 Compose 網路呼叫它
    develop:
      watch:
        - action: sync+restart
          path: ./backend/server.js
          target: /app/server.js
        - action: sync+restart
          path: ./backend/database.js
          target: /app/database.js
        - action: sync+restart
          path: ./backend/routes
          target: /app/routes
        - action: rebuild
          path: ./backend/package.json
        - action: rebuild
          path: ./backend/package-lock.json

  web:
    build:
      context: ./frontend
      args:
        VITE_API_BASE_URL: /api
    image: zoo-web:1.0
    restart: unless-stopped
    ports:
      - "127.0.0.1:${WEB_PORT:-8080}:80"
    depends_on:
      api:
        condition: service_healthy
        restart: true
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/"]
      interval: 15s
      timeout: 3s
      retries: 3
      start_period: 5s

  # 只有指定 ops 這個 profile 或明確 run 它時才會執行
  backup:
    profiles: ["ops"]
    image: alpine:3.21
    volumes:
      - data:/data:ro
      - ./backups:/backup
    command: ["tar", "czf", "/backup/zoo-data.tgz", "-C", "/data", "."]

volumes:
  data:
```

{% mermaid graph LR %}
B["瀏覽器<br/>http://127.0.0.1:8080"] -->|"發布埠<br/>127.0.0.1:8080 → 80"| W["web<br/>nginx：靜態檔與 /api 轉發"]
W -->|"zoo_default 網路<br/>http://api:3000"| A["api<br/>Express + SQLite"]
A -->|"掛載到 /data"| V["volume：data<br/>zoo.db"]
BK["backup（profile ops）<br/>tar 打包"] -.->|"唯讀掛載"| V
classDef pub fill:#fef9c3,stroke:#ca8a04,color:#713f12
classDef svc fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
classDef vol fill:#dcfce7,stroke:#16a34a,color:#14532d
classDef opt fill:#f3f4f6,stroke:#6b7280,color:#374151
class W pub
class A svc
class V vol
class BK opt
{% endmermaid %}

啟動整個應用：

```bash terminal
docker compose up -d --build
docker compose ps
```

`up` 建立網路與 volume、建置 image、依相依順序啟動容器；`-d` 在背景執行、`--build` 在啟動前先建置。瀏覽器開 `http://127.0.0.1:8080` 就是動物園的前端，列表由 nginx 轉給 `api` 取得。

## 逐段解析

- `services`：每個鍵是一個服務（service），一個服務對應一個 image 加它的執行設定，可以有多個容器。服務名稱同時是網路上的主機名稱，所以 nginx 設定裡寫 `http://api:3000`。
- `build` 與 `image` 同時出現：`build` 說明怎麼建，`image` 指定建出來的 image 叫什麼名字；不寫 `image` 時 Compose 會自己取名。`build.args` 對應 Dockerfile 的 `ARG`，`build.context` 是建置情境。`build.target` 可指定多階段的目標階段。
- `restart: unless-stopped`：容器結束時自動重啟，除非你手動停止它。可用值是 `no`（預設）、`always`、`on-failure[:最大次數]` 與 `unless-stopped`。
- `init: true`：等於 `docker run --init`。
- `volumes`（服務內）：短語法 `名稱:容器路徑[:ro]`，來源若是頂層 `volumes` 宣告的名稱就是 named volume，若是路徑（`./backups`）就是 bind mount。頂層的 `volumes: data:` 宣告這個 named volume。
- `ports`：短語法 `[主機位址:]主機埠:容器埠[/協定]`。字串要加引號，否則 YAML 可能把 `HOST:CONTAINER` 當成六十進位數字。主機位址省略就是綁所有介面，這一點跟 `docker run -p` 一樣，所以範例明確寫 `127.0.0.1`。`web` 有 `ports`，`api` 沒有，就是上一章的「只發布需要對外的」。
- 網路：Compose 預設為整個應用建立一個網路，名稱是 `<專案名稱>_default`（這裡是 `zoo_default`），所有服務都接上去，不必寫 `networks`。每個服務可以用服務名稱互相連線；連線用的是容器埠，不是發布到主機的埠。
- 容器名稱：不要用 `container_name`，固定名稱的服務沒辦法 scale 成多個容器；讓 Compose 以 `專案-服務-序號` 自動命名。

{% note info %}
**volume 名稱有專案前綴**
Compose 的頂層 volume `data` 實際建出來的名稱是 `zoo_data`（專案名稱加底線），跟前一章手動建的 `zoo-data` 是兩個不同的 volume；舊的資料不會自動出現。要沿用舊 volume，在頂層寫 `data:` 底下加 `name: zoo-data`（以 `name` 指定實際名稱），或把舊資料複製過去。用 `docker volume ls` 看實際名稱。
{% endnote %}

### depends_on 與 healthcheck

`depends_on` 的短語法只是一串服務名稱：Compose 先建立被依賴的、後建立依賴它的，移除時順序相反，但不會等被依賴的服務「準備好」。官方文件特別強調這一點：短語法不等待健康。要等到真的可用，用長語法的 `condition`：

- `service_started`：只等容器啟動（等同短語法）。
- `service_healthy`：等被依賴服務的健康檢查通過。
- `service_completed_successfully`：等被依賴服務成功結束，適合資料庫遷移這種一次性的工作。

`restart: true`（長語法）讓 Compose 在更新被依賴的服務之後，重啟依賴它的服務；官方文件註明它指的是 Compose 驅動的重啟，不是容器 runtime 的自動重啟。這正好處理前面 nginx 快取舊 IP 的問題。`required: false` 則讓依賴不存在時只警告（預設 `true`）。

`condition: service_healthy` 的前提是被依賴的服務「有」健康檢查。`api` 的健康檢查來自 Dockerfile 的 `HEALTHCHECK`，容器啟動時自動繼承；Compose 的 `healthcheck` 欄位（上面的 `web` 示範）可以新增或覆蓋，屬性是 `test`、`interval`、`timeout`、`retries`、`start_period`、`start_interval`，預設值與 Dockerfile 的 `HEALTHCHECK` 相同。`test` 的陣列形式第一個元素必須是 `NONE`、`CMD` 或 `CMD-SHELL`：`CMD` 直接執行程式、`CMD-SHELL` 交給容器的預設 shell，字串形式等同 `CMD-SHELL`；`disable: true` 可以關掉繼承來的檢查。

用 `docker compose up -d --wait` 可以讓指令等到所有服務都在執行中（有健康檢查的等到 healthy）才返回，CI 裡很好用。

### networks：預設網路與分網

只有兩個服務時，預設網路就夠了。服務變多時，可以用頂層 `networks` 分網，讓「不該互相連線的服務」在網路層就連不到：官方文件的範例是 proxy 與 db 不共用任何網路所以無法通訊，app 同時加入兩個網路，所以兩邊都連得到。套到動物園，之後加入資料庫時可以這樣分（示意，資料庫映像的標籤請自行釘版本）：

```yaml compose.yaml（分網示意，非本篇範例的一部分）
services:
  web:
    networks: [frontend]
  api:
    networks: [frontend, backend]
  db:
    image: postgres:17
    networks: [backend]

networks:
  frontend:
  backend:
```

`web` 只在 `frontend`，連不到 `db`；`db` 只在 `backend`，只有 `api` 連得到它。頂層只寫名稱、後面留空，就足以定義這個網路；需要自訂驅動程式或接到外部既有的網路時，才在底下加設定。

## 環境變數、env_file 與變數替換

Compose 裡有兩種完全不同的「環境變數」，混淆它們是常見的困惑來源：

- 變數替換（interpolation）：發生在 Compose 讀 `compose.yaml` 的時候，把檔案裡的 `${…}` 換成值，來源是你的 shell 環境與專案資料夾的 `.env`。上面的 `${WEB_PORT:-8080}` 就是：`WEB_PORT` 有設定且非空就用它，否則用 `8080`。
- 容器的環境變數：`environment` 與 `env_file` 決定的，是容器裡行程看到的環境變數。

替換語法支援：`${VAR}`、`${VAR:-預設}`（未設定或空字串時用預設）、`${VAR-預設}`（只有未設定時用預設）、`${VAR:?錯誤訊息}`（未設定或空字串時中止並顯示訊息，適合「這個變數一定要給」）、`${VAR:+替代值}`，以及 `$$` 跳脫成字面的 `$`。不支援 Bash 的 `${VAR/舊/新}` 等進階語法。

`environment` 可以寫成對應表（`DB_PATH: /data/zoo.db`）或清單（`- DB_PATH=/data/zoo.db`）；只寫名稱（`- DEBUG`）表示從你的 shell 直接傳入，shell 裡沒設定時不會有警告。`env_file` 從檔案載入，路徑相對於 `compose.yaml`；長語法的 `required: false` 讓檔案不存在時靜默略過（Compose 2.24.0 起支援），範例用它讓每個人可以自己放一份不進版控的 `backend/.env.local`。多個檔案依序載入，後面的覆蓋前面的。

同一個變數出現在多處時的優先順序（高到低）：`docker compose run -e`、替換後的 `environment` 或 `env_file` 值、只寫在 `environment` 的值、只寫在 `env_file` 的值、Dockerfile 的 `ENV`。意思是：Dockerfile 的 `ENV` 是預設值、`env_file` 蓋過它、`environment` 再蓋過 `env_file`。

重點提醒：`.env`（替換用）與 `env_file`（進容器）是兩個機制；`.env` 裡的變數不會自動進容器，要進容器必須透過 `environment` 或 `env_file`。要檢查最後的結果，用：

```bash terminal
# 印出變數替換、合併之後 Compose 實際看到的設定
docker compose config
```

## profiles：選擇性的服務

有些服務不該每次 `up` 都啟動：備份、資料遷移、除錯工具。給它們 `profiles`，只有該 profile 被啟用時才會啟動；沒有 `profiles` 的服務永遠啟動（範例的 `backup` 屬於 `ops`）。

```bash terminal
# 一般啟動：只有 api 與 web，不會跑 backup
docker compose up -d

# 明確執行備份：指名要跑的服務會自動啟用它的 profile
docker compose run --rm backup

# 或啟用整個 ops profile
docker compose --profile ops up
```

官方規格的細節：服務只有在至少一個 profile 被啟用時才會啟用；用 `docker compose run` 指名某個服務時，Compose 會自動啟用它的 profile；profile 名稱要符合 `[a-zA-Z0-9][a-zA-Z0-9_.-]+`。備份服務對 `data` 用 `:ro` 唯讀掛載，而 `./backups` 是 bind mount，要先在專案資料夾 `mkdir backups`；在 Linux 主機上，容器以 root 寫入，備份檔的擁有者會是 root。前一章關於 SQLite 備份一致性的提醒仍然適用：正式環境要先停 `api` 或改用 SQLite 的備份機制。

## develop.watch：開發時的檔案同步

開發時不想每改一行就手動重建 image。`develop.watch` 讓 Compose 監看主機上的檔案，依規則自動處理：

- `sync`：把變動的檔案複製進容器的對應路徑，適合有熱更新的框架。
- `rebuild`：重新建置 image 並取代容器，等同 `docker compose up --build 服務`，適合改了依賴清單。
- `sync+restart`：同步檔案後重啟服務容器，適合沒有熱更新的後端與設定檔。

每條規則的 `path` 是主機上要監看的位置（相對於專案資料夾，資料夾遞迴監看）、`target` 是容器內的對應路徑、`ignore` 是排除項（相對於該規則的 `path`）、`initial_sync` 讓監看開始前先對齊一次。範例中的後端：程式碼變動時同步並重啟 Node，`package.json` 與 `package-lock.json` 變動時重建 image（因為依賴要重新安裝）。

```bash terminal
# 啟動並開始監看
docker compose up --watch

# 或把監看獨立成指令（應用程式日誌與建置、同步事件分開顯示）
docker compose watch
```

使用前提，官方文件有兩點：服務的 image 必須有 `stat`、`mkdir`、`rmdir` 這幾個二進位檔（Debian 的 slim 映像有）；容器的 `USER` 必須能寫入 `target`。這就是 Dockerfile 裡 `COPY --chown=node:node` 與 `chown node:node /app /data` 的另一個用途：node 使用者擁有這些檔案與目錄，同步進來的檔案才寫得進去。

`watch` 與 bind mount 都能做到「改了馬上生效」，取捨是：`watch` 以複製為主，不依賴主機檔案系統共享，在 Docker Desktop 上效能與行為比較可預期，且可以搭配 `rebuild` 處理依賴變動；bind mount 是同一份檔案、即時雙向，但有前述的權限與效能問題。

## 常用指令與 down 的差別

```bash terminal
docker compose up -d --build     # 建置並在背景啟動
docker compose ps                # 服務狀態，含健康檢查
docker compose logs -f --tail 100 api   # 追蹤 api 的最後 100 行日誌
docker compose exec api sh       # 進入執行中的 api 容器
docker compose restart api       # 重啟單一服務
docker compose down              # 停止並移除容器與網路
docker compose down -v           # 連同 volume 一起移除（會刪資料！）
```

`up` 的常用選項（官方文件）：`--build`（先建置）、`--no-build`、`--pull always|missing|never`（何時拉 image）、`--force-recreate`（即使設定沒變也重建容器）、`--remove-orphans`（移除 Compose 檔裡已不存在的服務的容器）、`--wait`、`--watch`、`--scale 服務=數量`、`--abort-on-container-exit`（任一容器停止就全部停止，不能與 `-d` 並用）、`--no-deps`（不啟動相依服務）。

`down` 預設移除這個專案的容器、`networks` 裡定義的網路與預設網路；外部（external）的網路與 volume 永遠不會被移除；named volume 與匿名 volume 預設都保留。`-v`（`--volumes`）才會移除 `volumes` 區塊宣告的 named volume 與容器附帶的匿名 volume；`--rmi local|all` 移除服務使用的 image。

{% note danger %}
**down -v 會刪光資料庫**
`docker compose down` 是安全的日常指令，資料還在 `zoo_data` 裡；`docker compose down -v` 則連 volume 一起刪，等於清掉整個 SQLite 檔，而且沒有確認提示、無法復原。養成習慣：看到 `-v` 先想一下裡面有沒有不能丟的資料。
{% endnote %}

# 除錯與清理

容器跑起來之後，最常見的狀況是「它啟動了但行為不對」，或「磁碟被 Docker 吃滿了」。這一章整理看狀態、進入容器、查設定與資源的指令，以及清理的指令與它們的邊界，最後把前面各章的事故整理成一份清單。

## 看狀態：ps、logs、exec、inspect 與 stats

- `docker ps`：列出執行中的容器；`-a` 包含已停止的。看狀態欄的 `Up`、`Exited (碼)`，有健康檢查的會顯示 `(healthy)` 或 `(unhealthy)`。容器一啟動就退出，先看 `Exited` 的結束碼，再看日誌。
- `docker logs 容器`：讀容器的標準輸出與標準錯誤（所以日誌應該寫到 stdout，不要寫到容器內的檔案）。`-f` 持續追蹤、`-n`（`--tail`）只看最後幾行（預設全部）、`--since 10m` 只看最近十分鐘（可用時間戳或相對時間）、`-t` 加時間戳。Compose 對應的是 `docker compose logs`。
- `docker exec -it 容器 sh`：在執行中的容器裡開一個 shell。`-u root` 以 root 進入（動物園的容器預設是 node 使用者，要裝除錯工具時用得到）、`-w` 指定工作目錄、`-e` 臨時加環境變數。exec 的指令只在容器主行程存活時有效，容器重啟後不會自動重跑。進得去的是「容器內的檔案系統與行程視圖」，不是主機；`docker exec` 做的任何寫入也都只寫在可寫層。
- `docker inspect 容器`：輸出容器的完整設定（JSON）：環境變數、掛載、網路、健康檢查結果、重啟策略。用 `--format`（Go 範本）取單一欄位，例如：

```bash terminal
docker inspect --format '{{.State.Health.Status}}' zoo-api-1
docker inspect --format '{{json .Mounts}}' zoo-api-1
```

  在 Compose 專案裡容器名稱是 `專案-服務-序號`，用 `docker compose ps` 取得實際名稱。`inspect` 的 `--size` 另外顯示檔案大小。
- `docker stats`：即時顯示每個容器的 CPU %、記憶體使用量與上限、網路 I/O、磁碟 I/O 與行程數。`--no-stream` 只取一次結果，`-a` 包含已停止的。懷疑容器被 OOM 結束時，看記憶體欄；不確定的話對照 `docker inspect` 的 `State`。
- `docker top 容器`：列出容器內的行程，確認 PID 1 是 `node` 而不是 `sh -c` 或 `npm`。
- `docker diff 容器`：列出容器相對 image 改了哪些檔案，檢查「資料寫到哪了」很好用。

除錯流程的順序建議：`ps` 確認狀態與健康 → `logs` 看輸出 → `exec` 進去驗證（容器內能不能解析 `api`、能不能連 3000）→ `inspect` 查環境變數、掛載與網路是否如預期 → `docker compose config` 檢查變數替換後的實際設定。VS Code 的 Docker 擴充套件（見 {% post_link vscode-extension VSCode / Cursor：建議安裝的擴充套件 %}）把這些操作做成側邊欄，背後呼叫的是同一批指令。

## 磁碟：system df 與 prune

Docker 會不斷累積舊 image、停止的容器、建置快取與沒人用的 volume。`docker system df` 顯示 Docker 用掉多少磁碟（映像、容器、本機 volume 三類，`-v` 逐項展開）；官方文件指出 SHARED SIZE 是與其他 image 共用的空間、UNIQUE SIZE 是這個 image 獨佔的空間，所以各 image 大小加起來會高估實際用量。

清理指令按破壞力由小到大：

- `docker container prune`：移除所有已停止的容器。
- `docker image prune`：移除 dangling（沒有標籤、沒有被引用）的映像；加 `-a` 移除所有沒被容器使用的映像。
- `docker builder prune`：清除建置快取。
- `docker system prune`：一次移除已停止的容器、沒被任何容器使用的網路、dangling 映像與沒用到的建置快取。預設不動 volume，官方文件說這是為了保護資料；`-a` 把「所有沒被使用的映像」也納入，`--volumes` 才會連匿名 volume 一起清。`--filter until=24h` 只清除早於某個時間的項目，執行前會列出清單並要求確認（`-f` 跳過確認）。

{% note warning %}
**prune 刪的是「目前沒被使用」的東西**
你停掉整個 Compose 專案（`docker compose down`）之後，所有容器都已停止，這時 `docker system prune -a --volumes` 會把你的 image 與 volume（包含沒被容器掛著的 `zoo_data`）都當成「沒被使用」而刪掉。volume 的資料只要沒容器在用，就可能被 prune；在動 `--volumes` 之前先 `docker volume ls` 看一遍。
{% endnote %}

## 常見事故清單

前面各章踩過的坑，濃縮成一份對照，遇到症狀可以直接回查：

- 資料在容器重建後消失 → 資料寫在可寫層。用 volume；`docker diff` 能看資料寫到哪。
- `docker history` 看得到密碼 → 機密寫進 `ENV`、`ARG` 或 `COPY`。建置機密用 `--mount=type=secret`，執行時機密用環境變數注入；已外洩的要輪替。
- 容器以 root 執行 → 加 `USER`，目錄與 volume 先 `chown`；用 `docker exec zoo-api-1 id` 確認身分。
- 同樣的 Dockerfile 這個月建得起來、下個月壞了 → 基底 image 用了 `latest` 或太寬的標籤。釘主版本或 digest，用 Dependabot 更新。
- 服務被外網連到，防火牆沒擋住 → `-p` 沒寫主機位址。明確寫 `127.0.0.1:主機埠:容器埠`，或根本不發布。
- 有 `-p` 卻連不上 → 容器內的服務綁在 `127.0.0.1`，要聽 `0.0.0.0`；或服務根本沒啟動，先看 `logs`。
- `docker stop` 每次都等 10 秒 → shell 形式的 `CMD`、或程式沒處理 SIGTERM。改 exec 形式、加訊號處理、`init: true`。
- 每次改程式碼都重新 `npm install` → `COPY package*.json` 放在 `COPY . .` 之前，並用 `.dockerignore` 擋掉雜訊。
- 容器裡的 `node_modules` 是主機的 → 沒寫 `.dockerignore`，或 bind mount 把主機的蓋了上去。
- `web` 啟動就崩潰，說找不到上游主機 → nginx 啟動時 `api` 解析不到。用 `depends_on` 的 `service_healthy`。
- `api` 更新後 `web` 一直 502 → nginx 快取了舊 IP。`depends_on` 加 `restart: true`。
- 重啟後資料庫變回種子資料 → 用了 `down -v`、換了 volume 名稱（專案名稱變了，前綴就變了）、或原本就沒掛 volume。`docker volume ls` 對照名稱。
- 磁碟被吃滿 → `docker system df` 看是誰，再依破壞力由小到大清理。

# 取捨與選型

學完機制之後，更重要的是知道什麼時候用、什麼時候不用。以下是條件式的結論，不是教條。

## 怎麼選

- 要在別人的電腦或伺服器上重現一模一樣的環境 → 容器。這是它的主場：依賴、版本、啟動方式寫成檔案，進版本控制。
- 專案只有一個 Node 程式、團隊都用同一版 Node → 容器的價值主要在部署，不在開發；本機直接 `node --watch` 反而更快。容器在開發時的價值在「周邊服務」：要資料庫、反向代理、訊息佇列時，一行 `docker compose up` 比逐個安裝輕鬆。
- 單機、少數服務 → Compose 就夠。它是「用宣告檔管理一台主機上的多個容器」，不處理跨主機排程、自動擴縮、滾動更新；那是 Kubernetes 等編排平台的領域，到那個規模才值得付複雜度。
- 基底映像：預設用 `-slim`（Debian，glibc，原生模組少意外）；在乎體積且確認依賴都支援 musl 時用 Alpine（Docker 建議指南推薦它，基底不到 6 MB）；需要完整的除錯工具才用完整版。
- 資料：SQLite 加 named volume 對單一容器的小專案很好；一旦需要多個寫入者、多個副本或較強的備份，改用資料庫伺服器容器（資料同樣放 volume），或託管的資料庫服務。
- 前端：靜態檔用 nginx（或 CDN）；只有一個容器、不想維運反向代理時，讓 Express 提供 `dist/`。

## 不要期待什麼

- 容器不是強隔離的安全邊界：它共用核心，而且能控制 Docker daemon 的人等於擁有主機的高權限。真正需要隔離不受信任的程式碼，考慮虛擬機或沙箱方案。
- 容器不會自動讓程式「更快」或「更省資源」：省的是環境不一致的人力，不是 CPU。
- 容器不保管資料：volume 不是備份，image 不是版本控制，兩者都要另外管理。
- Docker 不替你選版本：`latest`、浮動標籤與「我這台建得起來」都是漂移的來源，可重現靠你自己釘版本。

## 關於 sqlite3 套件本身

`sqlite3` 套件在撰寫本文時，GitHub 儲存庫標示為已棄用、不再維護並且封存。範例沿用 {% post_link react-19-api-crud React 19：API 串接與 CRUD 操作 %} 的寫法，讓容器化這件事本身是唯一的變數；新專案可以評估 Node 內建的 `node:sqlite`（Node 22.5 加入，24.15 起標為 Release Candidate，見 {% post_link nodejs-24-modern-cheatsheet Node.js 24 現代基礎速查 %}），它沒有原生模組的預編譯二進位檔問題，image 也少一個依賴。

# 版本與支援說明

本篇的版本鎖定與近期版本變動如下，旗標與預設值以官方文件為準。

## 鎖定的版本


- Docker Engine 29.10.2（2026 年 12 月 10 日發布），來源是 docs.docker.com 的 Engine 29 release notes。
- Docker Compose 5.8.1（GitHub 的 docker/compose releases，標示為 Latest），隨 Docker Desktop 與 Docker Engine 的 Compose 外掛附帶，指令是 `docker compose`。
- 範例用的映像：`node:24-slim`（Docker Hub 上 24 這條線的 slim 變體）、`nginx:stable-alpine`（nginx 的 stable 分支，Alpine 變體）、`alpine:3.21`。

## 與本篇相關的版本變動

依官方 release notes：

- Engine 29.0.0（2025 年 11 月 10 日）：全新安裝預設使用 containerd image store（有 `userns-remap` 的 daemon 例外），映像與層的儲存位置與舊版 overlay2 的細節不同，本篇講的分層概念不變；daemon 要求 API 版本 1.44 以上（對應 Docker 25.0 以上）；nftables 防火牆後端為實驗性、需手動以 `firewall-backend` 啟用；cgroup v1 被標為棄用，至少支援到 2029 年 5 月，建議盡早改用 cgroup v2。
- Engine 29.10.0（2026 年 11 月 16 日）：迴路位址（127.0.0.0/8 與 ::1/128）的 registry 在設定了 `insecure-registries` 時，不再自動被視為不安全；本機自架 registry 在升級後推拉失敗時，先檢查 `daemon.json` 的這個設定。Engine API 版本到 1.57。
- Engine 29.10.1 與 29.10.2：安全性修正（含 `docker cp` 與唯讀 bind mount 的問題），建議用 29.10.2 以上。
- Compose 5.0 起：版本號跳過 3 與 4，避免跟舊的 Compose 檔案格式版本 2.x、3.x 混淆；內部建置器被移除，建置交給 Docker Bake（與 `docker build` 同一套引擎）；Compose 也可作為 SDK 被其他軟體使用。`compose.yaml` 的頂層 `version` 仍是過時欄位，不需要寫。
- Dockerfile：`HEALTHCHECK --start-interval` 需要 Engine 25.0 以上；`env_file` 的 `required: false` 需要 Compose 2.24.0 以上，本篇鎖定的 5.8.1 都涵蓋。

## 查文件時的注意

docs.docker.com 的 Engine 與 Compose 文件是隨版本更新的，旗標與預設值以你安裝的版本為準；可用 `docker version` 與 `docker compose version` 確認，`docker run --help`、`docker compose up --help` 顯示的是你手上這一版的選項。

官方文件入口：

{% blockquote Docker https://docs.docker.com/ %}Docker 官方文件：Engine、Dockerfile 參考、Compose 規格與 CLI 參考都在這裡。{% endblockquote %}

# 專有名詞中英對照

## 為什麼需要容器

- 容器（container）
- 映像（image）
- 虛擬機（virtual machine，VM）
- 不可變（immutable）

## Image、Container 與 Registry

- 映像倉庫（registry）
- 儲存庫（repository）
- 標籤（tag）
- 摘要（digest）
- 命名空間（namespace）：Linux 核心用來切開行程視圖的機制
- 控制群組（control group，cgroup）
- 容器層／可寫層（container layer／writable layer）
- 行程（process）
- 守護行程（daemon）
- 無根模式（rootless mode）

## docker run：第一個容器

- 連接埠發布（port publishing）
- 背景執行（detached mode）
- 生命週期（lifecycle）
- 寬限時間（grace period）

## Image 怎麼分層

- 層（layer）
- 寫入時複製（copy-on-write）
- 中繼資料（metadata）
- 標籤漂移（tag drift）
- 釘選（pinning）

## Dockerfile：打包後端

- 建置情境（build context）
- 建置器（builder）
- 解析器指令（parser directive）
- 執行形式（exec form）
- 殼層形式（shell form）
- 入口點（ENTRYPOINT）
- 健康檢查（health check）
- 快取失效（cache invalidation）
- 快取掛載（cache mount）
- 建置機密（build secret）
- 建置參數（build argument，ARG）

## Volume 與 Bind Mount

- 卷（volume）
- 具名卷（named volume）
- 匿名卷（anonymous volume）
- 綁定掛載（bind mount）
- 記憶體檔案系統（tmpfs）

## 網路：自訂 bridge 與服務名稱

- 橋接網路（bridge network）
- 服務發現／名稱解析（service discovery／name resolution）
- 反向代理（reverse proxy）
- 迴路介面（loopback interface）

## 多階段建置：前端

- 多階段建置（multi-stage build）
- 建置階段（build stage）
- 靜態檔案伺服器（static file server）
- 單頁應用（single-page application，SPA）

## Compose：一份檔案管理整個應用

- 服務（service）
- 專案名稱（project name）
- 相依（dependency，depends_on）
- 變數替換（interpolation）
- 設定檔（profile）
- 檔案監看（file watch）
- 編排（orchestration）

## 除錯與清理

- 懸置映像（dangling image）
- 清理（prune）
- 結束碼（exit code）
