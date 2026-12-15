# 當沖工具箱：部署說明

三個檔案：

| 檔案 | 放哪裡 |
|---|---|
| `index.html` | GitHub Pages（網頁本體） |
| `worker.js` | Cloudflare Worker（藏金鑰、轉接報價） |
| `README.md` | 這份說明，可以不上傳 |

架構：手機瀏覽器 → GitHub Pages → Cloudflare Worker → 富果行情 API

> 各網站的選單名稱可能小幅調整，找不到時請找意思相近的項目。

---

## 步驟 1：取得富果 API 金鑰
1. 到 https://developer.fugle.tw 用富果帳號登入。
2. 進入「金鑰申請及管理」，新增一組行情 API 金鑰，複製保存。
3. 免費的「基本用戶」日內行情是每分鐘 60 次，付費方案請看官網「方案及價格」。

## 步驟 2：部署 Worker（Cloudflare）
1. 註冊並登入 https://dash.cloudflare.com ，進入 Workers & Pages，建立新的 Worker。
2. 部署後按「Edit code」，把 `worker.js` 的內容整份貼上取代原本的程式，按 Deploy。
3. 到該 Worker 的 Settings → Variables and Secrets，新增三個變數：
   - `FUGLE_API_KEY`：類型選 **Secret**，值是步驟 1 的金鑰。
   - `ALLOWED_ORIGIN`：類型選 Text，值填你的 GitHub Pages 網域，**只要網域、不要路徑**，例如 `https://yourname.github.io`。
   - `ACCESS_TOKEN`：類型選 **Secret**，值自己取一組密碼（建議設，避免別人用你的額度）。
4. 記下 Worker 網址，格式像 `https://xxx.yourname.workers.dev`。

## 步驟 3：部署網頁（GitHub Pages）
1. 在 GitHub 建立新的 repository（建議 Public，免費方案的 Pages 需要公開 repo）。
2. 上傳 `index.html` 到 repo 根目錄。
3. Settings → Pages → Source 選 Deploy from a branch，Branch 選 main，資料夾選 / (root)，儲存。
4. 等一兩分鐘，網址是 `https://yourname.github.io/repo名稱/`。
5. 回到步驟 2-3，確認 `ALLOWED_ORIGIN` 的網域和這裡一致。

## 步驟 4：開始使用
1. 手機打開網頁，進入「盤中」分頁。
2. 在「即時報價」填入 Worker 網址、存取密碼，來源選「富果」。
3. 在「關鍵價位」填股票代號，前日高低可手動填（自動帶入目前沒做）。
4. 按「開始自動更新」。交易時段（週一至週五約 8:55～13:35）才會更新，其他時間會暫停。
5. 想先測試，可按「立即更新一次」，狀態列會顯示結果或錯誤原因。
6. 「K 線圖」可切換 5 分、15 分、30 分、60 分和日 K，一律向富果取得（證交所來源沒有 K 線）。
   每次更新會用到 2 次請求（報價＋K 線），5 秒一次約每分鐘 24 次；日 K 每分鐘才更新一次。

## 搬家：把舊資料帶過來
舊頁面（Claude 內的版本）和新網址的資料不通。
舊頁面「統計」→「複製備份資料」，到新網址「統計」→ 貼上 →「匯入」。

## 常見問題
- **Failed to fetch**：Worker 網址打錯，或 `ALLOWED_ORIGIN` 和網頁網域不一致（多了路徑、結尾斜線或 http）。
- **bad token**：存取密碼和 `ACCESS_TOKEN` 不一致。
- **429**：超過富果每分鐘次數，把更新間隔拉長或減少盯盤檔數。
- **現價一直沒變**：可能尚無成交，或不是交易時段。
- **證交所來源**：非官方介面，可能隨時失效，只當備用，也不要太頻繁查詢。

## 安全與使用提醒
- 金鑰只存在 Worker 的 Secret，不要寫進 `index.html`。
- `ALLOWED_ORIGIN` 只能擋瀏覽器，加上 `ACCESS_TOKEN` 才比較安全。網頁裡填的密碼會存在你手機的瀏覽器中。
- 行情資料請自己使用，不要公開轉發。
- 所有研判皆為機械式推算，不構成投資建議。
