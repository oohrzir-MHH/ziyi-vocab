# 字憶：記憶曲線英文單字複習

用記憶曲線（FSRS）安排複習的英文單字 App，給不同程度的人使用：

- 程度前測：估計字彙量，建議從哪一級開始
- 字庫：學測 7000（1–6 級）、全民英檢初級／中級／中高級、雙語教師 B2（英檢中高級、多益、托福／雅思學術字、CEFR B2／C1）
- 字卡（← 不會／↓ 困難／→ 會／↑ 簡單）、考試（英選中、中選英、拼字、聽音選字）、統計、單字本、錯題本
- 自己加字：一次貼很多個，自動查中文、詞性、音標、例句
- 老師共用字表：老師加的字，所有學生都會看到
- 文法記憶卡：基礎 64 張（學測／英檢中級）＋英檢中高級 30 張，有文法前測；可以一次貼很多題考卷錯題，AI 整理成文法卡
- 文意選填：AI 用你學過的字寫短文（10 格 10 選項）；沒有 AI 金鑰時改用例句組成的句子組
- 老師帳號加的字和文法會自動分成初級／中級／中高級，派給前測程度相符的學生
- 用 Google 帳號登入，進度跨裝置同步（Firebase）

## 第一次設定（約 10 分鐘，用 oohrzir@gmail.com 登入操作）

### 1. 建立 Firebase 專案
1. 打開 https://console.firebase.google.com ，按「建立專案」，名稱隨意（例如 ziyi-vocab），Google Analytics 可以關掉。
2. 左邊選單「Build（建構）→ Authentication」→「開始使用」→「Sign-in method」→ 選 **Google** → 啟用 → 選你的信箱 → 儲存。
3. 左邊選單「Build → Firestore Database」→「建立資料庫」→ 位置選 `asia-east1`（台灣）→ 選「正式版模式」→ 建立。
4. 在 Firestore 頁面點「規則（Rules）」分頁，把本專案的 `firestore.rules` 全部內容貼上，按「發布」。

### 2. 取得網頁設定
1. 專案首頁按齒輪「專案設定」→ 往下到「你的應用程式」→ 按 `</>`（網頁）圖示 → 名稱隨意 → 註冊。
2. 畫面會出現 `const firebaseConfig = { apiKey: ..., ... }`，把裡面六個值複製到 `config.js` 對應位置。
   （這些值放在公開網頁是正常的，資料安全靠第 1 步的規則保護。）

### 3. 允許你的網址登入
Authentication →「設定（Settings）」→「已授權網域」→ 新增 `你的GitHub帳號.github.io`。

### 4. 開啟 GitHub Pages
GitHub 專案 → Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main`、資料夾 `/ (root)` → Save。
約 1 分鐘後網址是 `https://你的GitHub帳號.github.io/專案名稱/`。

### 5. （選用）AI 功能：Gemini 金鑰
1. 到 https://aistudio.google.com/apikey 用 Google 帳號申請免費金鑰。
2. 打開 App →「設定」→「Gemini API 金鑰」貼上 → 儲存。金鑰只存在那台裝置的瀏覽器，不會上傳到 GitHub 或 Firebase；每台裝置各貼一次。
3. 建議在 Google Cloud 主控台把這把金鑰「限制」為只能用 Generative Language API，並限制網站來源為你的 github.io 網址。
4. 沒有金鑰也能用：自動查字改用內建字典、文意選填改用句子組。

## 老師帳號
`config.js` 的 `teacherEmails` 和 `firestore.rules` 裡的信箱是可以編輯共用字表的帳號。要加別的老師，兩個地方都要加。

## 資料來源與授權
- 全民英檢字表：財團法人語言訓練測驗中心（LTTC）公布之參考字表
- 學測 7000 字表：github.com/c0xffee/Engnima；1–6 級為依英檢級別與詞頻排出的近似分級
- 多益 TOEIC Service List、Business Service List、New Academic Word List：Browne & Culligan 等（CC BY-SA 4.0），newgeneralservicelist.com
- CEFR B2／C1：依 Oxford 5000 分級（npm 套件 cefr-analyzer, MIT）
- 音標與自建單字字典：ECDICT（MIT），以 OpenCC 轉為台灣繁體
- 例句：Tatoeba（CC BY 2.0 FR），https://tatoeba.org
- 複習排程：FSRS 記憶模型（開源）
