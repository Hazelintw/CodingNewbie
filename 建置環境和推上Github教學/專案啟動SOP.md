# 專案啟動 SOP
> 每次開新專案都照這份流程走，從頭到尾不遺漏。

---

## 事前準備（只需要做一次）

- [ ] 安裝 Node.js（官網下載）
- [ ] 安裝 VS Code
- [ ] 安裝 Claude Code（桌機版）
- [ ] 註冊 GitHub 帳號
- [ ] 註冊 Vercel 帳號（用 GitHub 登入）

---

## Phase 1：建立本地專案

### Step 1｜建立空資料夾
在你想放專案的地方，手動建一個新資料夾。
例如：`Desktop/專案名稱`

> 💡 資料夾名稱用英文，不要有空格（用 `-` 代替空格）

---

### Step 2｜用 Claude Code 初始化專案
打開 Claude Code，把工作目錄指向剛建的資料夾，貼上這段 prompt（依專案調整）：

```
請幫我建立一個 Next.js 專案，技術棧如下：
- Next.js 14（App Router）
- Tailwind CSS
- shadcn/ui
- Lucide Icons
- Framer Motion

並建立以下資料夾結構：（依專案需求填入）

請給我：
1. 初始化指令
2. 每個檔案的初始內容（placeholder 即可）
3. .gitignore 內容
4. .env.local 需要哪些變數（先空白）
```

Claude Code 會直接在你的資料夾裡建立所有檔案。

---

### Step 3｜確認專案可以跑（確認環境）
開一個新的 terminal 視窗，跑：

```bash
cd /你的資料夾路徑
npm run dev
```

**npm run dev 是什麼？**
在你的電腦上啟動本地伺服器，讓你用瀏覽器預覽網站。
只有你自己看得到，關掉 terminal 就停了。

打開瀏覽器，到 `http://localhost:3000`，看到畫面代表成功。

> ⚠️ 這個 terminal 視窗要一直開著，之後所有指令都在「新視窗」跑，不要在這個視窗操作。

---

## Phase 2：接上 GitHub

> **為什麼要接 GitHub？**
> GitHub 是你程式碼的雲端備份 + 版本記錄。
> 換裝置、出錯想復原、多人協作，都靠它。

### Step 4｜開新 terminal 視窗，確認在對的資料夾

```bash
cd /你的資料夾路徑
```

> 💡 每次開新 terminal，預設都在 home 目錄，要先 cd 到專案資料夾才能操作。

---

### Step 5｜初始化 Git

```bash
git init
```

**git init 是什麼？**
告訴 Git「開始追蹤這個資料夾的所有變化」。
就像開一本工作日誌，這步是在封面寫上日期，之後才能開始記錄。

> 一個專案只需要做一次。成功會顯示：
> `Initialized empty Git repository in .../你的資料夾/.git/`

---

### Step 6｜把所有檔案加入追蹤

```bash
git add .
```

告訴 Git「把所有檔案準備好，等一下要存檔」。
句點代表「這個資料夾裡的所有東西」。

---

### Step 7｜建立第一個存檔點

```bash
git commit -m "init: project setup"
```

正式存檔。引號裡是這次存檔的說明，之後在 GitHub 上看得到。

> 💡 之後每次改完程式碼，都要重複 Step 6 + Step 7，養成習慣。

---

### Step 8｜在 GitHub 建立新 repo

1. 打開 github.com，登入
2. 右上角點 **+** → **New repository**
3. Repository name 填專案名稱（英文）
4. 選 **Public**（作品集）或 **Private**（私人專案）
5. **不要勾選**任何額外選項（README、.gitignore、license 全部不勾）
   > 因為本地已經有了，勾了會衝突
6. 點 **Create repository**

---

### Step 9｜連接本地和 GitHub

把下面的帳號名稱和 repo 名稱換成你的：

```bash
git remote add origin https://github.com/你的帳號/專案名稱.git
git branch -M main
git push -u origin main
```

**這三行在做什麼？**
- `git remote add origin ...` → 告訴本地 Git，GitHub 上的倉庫在哪裡
- `git branch -M main` → 把主分支命名為 main
- `git push -u origin main` → 把本地存檔推上 GitHub，`-u` 設定預設推送目標，之後只需要打 `git push`

成功後去 GitHub 重新整理，會看到所有檔案出現。

---

## Phase 3：接上 Vercel（讓網站上線）

> **為什麼要接 Vercel？**
> GitHub 只是儲存程式碼，Vercel 才是讓網站真正上線、別人能看到的地方。
> 之後每次 `git push`，Vercel 自動重新部署，網站自動更新。

### Step 10｜部署到 Vercel

1. 打開 vercel.com，用 GitHub 帳號登入
2. 點 **Add New Project**
3. 找到你的 repo → 點 **Import**
4. Framework 選 **Next.js**（通常自動偵測）
5. 環境變數先不填（之後有 API key 再回來加）
6. 點 **Deploy**

部署完成後，你會得到一個網址：`你的專案名稱.vercel.app`

---

## Phase 4：之後的日常開發流程

每次修改程式碼後：

```bash
git add .
git commit -m "說明這次改了什麼"
git push
```

push 之後 Vercel 自動更新，約 1 分鐘後網站就是最新版本。

---

## 換裝置時怎麼辦

```bash
git clone https://github.com/你的帳號/專案名稱.git
cd 專案名稱
npm install
```

然後手動建立 `.env.local`，把 API key 填進去（這個檔案不在 GitHub 上，每台電腦都要自己建）。

---

## 哪些檔案不應該上傳 GitHub？

判斷問句：「別人 clone 我的專案，他們需要這個檔案嗎？還是會自動產生？」

| 檔案 | 原因 |
|---|---|
| `node_modules/` | npm install 會自動產生，不需要上傳 |
| `.next/` | Next.js 自動產生的編譯結果 |
| `.env.local` | 含有 API key 等機密資訊 |
| `.DS_Store` | Mac 系統自動產生，跟專案無關 |
| `AGENTS.md` / `CLAUDE.md` | Claude Code 產生的設定檔，不是專案內容 |

這些都應該寫在 `.gitignore` 裡，Git 就會自動忽略它們。

---

## 串接邏輯總覽

```
你的電腦（本地開發）
    ↕ Claude Code 直接操作檔案
本地資料夾
    ↕ git push / git pull
GitHub（雲端儲存＋版本記錄）
    ↕ 自動偵測新的 push
Vercel（自動部署，網站上線）
    ↓
yourname.vercel.app（別人看得到的網址）
```

---

*最後更新：2026年5月*
