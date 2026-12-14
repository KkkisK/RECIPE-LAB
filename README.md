# RECIPE LAB v1.0.1｜Cloudflare Worker 版

沿用 KIROKU 的 GitHub Pages + Cloudflare Worker + Gemini 架構，但使用獨立 Worker、存取密碼、用量資料、IndexedDB 與快取。不是 KIROKU Worker 的直接替換，不能將 KIROKU 的 Worker 網址填入。v1.0.0 Node.js 後端已從本版移除；料理、食譜、版本及換算核心不變。

## A. GitHub Pages（不需安裝 Node.js）
1. 在舊版先匯出完整 JSON 備份。建立獨立新 repository，例如 `Recipe-Lab`，不要使用 Daily/KIROKU repo。
2. 解開「GitHub部署包」，將裡面所有檔案及 `worker` 資料夾上傳到新 repo 根目錄。`index.html` 應直接在根目錄，不要多一層資料夾。此包不含任何秘密。若使用完整原始碼包，等效做法是把 `public/` 內檔案與 `worker/` 資料夾放到 repo 根目錄。
3. GitHub Settings → Pages → Deploy from a branch → main / (root)。等待 GitHub 自己完成部署後開啟實際 Pages 網址，例如 `https://YOUR-GITHUB-USERNAME.github.io/Recipe-Lab/`。此時非 AI 功能即可使用。原本不同網域的食譜需手動還原備份。

## B. Cloudflare Worker（使用網頁介面，不需本機 Node.js）
1. 在新 repo 編輯 `worker/wrangler.toml`：將 `ALLOWED_ORIGIN` 改成上一步實際網址的 origin，例如 `https://YOUR-GITHUB-USERNAME.github.io`（不要 `/Recipe-Lab/`、不要尾斜線）。名稱 `recipe-lab-ai`，不能與現有 KIROKU Worker 同名。可先保留 `GEMINI_MODEL = "gemini-3.5-flash-lite"`，如帳號不支援此模型再依 AI Studio 修改。限制預設每日 30／每月 300 次。
2. 在 https://dash.cloudflare.com/ → Workers & Pages → Create application → GitHub，連接新 repo。Worker 名稱須與 toml 的 `name` 一致。Build root directory 設為 `worker`，Build command 留空，Deploy command `npx wrangler deploy`。若介面選項改版，請參考 https://developers.cloudflare.com/workers/ci-cd/builds/ 與 https://developers.cloudflare.com/workers/ci-cd/builds/configuration/ 。SQLite Durable Object `QUOTA` 綁定及 migration 已在 toml 中宣告，首次部署會建立；不要刪除 migration 或改綁 KIROKU 的物件。若預覽部署失敗，先關閉非 production branch 預覽，不影響正式部署。
3. Worker 部署完成後，在它自己的 Settings → Variables and Secrets 新增兩筆 **Secret（runtime，不是 Build secret）**：
   - `GEMINI_API_KEY`：你自己的 Gemini API 金鑰（可使用現有金鑰；Google 專案額度可能共用）。
   - `ACCESS_TOKEN`：你新產生的至少 24 字元高強度隨機密碼（建議密碼管理器產生 32 字元以上，與 KIROKU 不同）。
   不要把這兩個值寫進 GitHub、toml、備份或聊天中。確定設定已套用至正式 Worker。
4. 複製新 Worker 的 HTTPS 根網址（例如 `https://recipe-lab-ai.<你的子網域>.workers.dev`）。不要加入 `/status` 或 `/parse`。
5. 開啟 Pages 的 RECIPE LAB → 設定 → 貼上 Worker 網址及 ACCESS_TOKEN → 儲存並測試連線。應顯示 Worker 已連線、模型、今日／本月次數。測試 `/status` 只讀 Worker 配置與計數，不驗證 Google 金鑰、也不呼叫 Gemini。網址保留於本機，密碼僅存頁面記憶體，重新載入需再輸入並測試；兩者不進備份。
6. 匯入一份小型文字／圖片測試；成功後測公開 YouTube Shorts。iPhone 使用 Safari → 分享 → 加入主畫面。不是把 Worker 網址加入主畫面。

### 進階替代部署
若你已有 Wrangler 環境，可以在 `worker/` 目錄執行 `npx wrangler deploy`，並分別 `npx wrangler secret put GEMINI_API_KEY`、`npx wrangler secret put ACCESS_TOKEN`。只需部署時使用 CLI，日常不需本機伺服器。若同一 Google 專案，兩款 APP 共用供應商額度；不能以不同 Worker 保證免費或增加 Google 額度。

## C. 用量、安全及限制
- Worker 驗證 Bearer token（至少 24 字元）；CORS 僅允許指定 HTTPS origin，GitHub Pages 同一使用者下的不同 repo 仍屬同 origin，因此另設密碼。未授權請求不送 Gemini。Worker 專供個人使用，並非多人公開服務或安全稽核完成品。
- 後端以單一 SQLite Durable Object 儲存日／月計數，以台北時間切換期間，事前交易保留嘗試次數，避免併發超限。已送出的失敗解析也計一次；Token 若 Google 有回傳才計入，完成跨日只計仍相符的期間。不是供應商帳單或硬性金額上限。Worker 用量與本機成功紀錄分開；本機限制只計成功回傳。
- AI 僅主動送出，無自動重試。每次確認後傳送選定文字、圖片、影片或 YouTube URL 至 Cloudflare 及 Google；不傳送整個食譜資料庫。Worker 不持久保存食譜或媒體，只保存計數。Gemini 免費方案可能使用傳入內容改善產品，勿傳敏感資訊。API Key 保存在 Cloudflare Secret；瀏覽器持有 ACCESS_TOKEN 並非完全無外洩風險，勿使用陌生 Worker。
- 12 檔、原始媒體總大小 12 MiB、JSON 17 MiB 是程式上限，不代表 Cloudflare 免費 CPU／記憶體或 Gemini 支援所有大小。大檔及長影片可能失敗，先測小圖，必要時改用截圖／文字或公開 YouTube URL。IG 網址只保存來源，不能直接抓影片。影片與模型相容性須實測。
- 既有食譜的換算、收藏、改良、料理模式、匯出都不消耗 Gemini。原本資料庫 `recipe-lab-v1`、備份 schema/version 保留；PWA cache 升為 `recipe-lab-1.0.1`。不同 origin 需備份遷移，不會自動同步。不要清除瀏覽器資料或移除舊 PWA 才升級。
- Cloudflare 免費方案支援 SQLite Durable Objects，但有用量及 CPU 限制：https://developers.cloudflare.com/workers/platform/pricing/ 。Google 官方文件：https://ai.google.dev/gemini-api/docs/video-understanding 、https://ai.google.dev/gemini-api/docs/pricing 。

## 測試及尚待驗證
`npm test`（Node.js 20+ 僅用於開發測試）11/11 通過。Chromium 390px 注入 HTML、模擬 fetch 與 storage 的設定/解析草稿測試通過。真實 GitHub Pages HTTPS 導覽被開發環境管理政策阻擋；未部署 Worker、未取得 Gemini 金鑰、未驗證真實 DO、媒體傳輸、CORS、iPhone、IndexedDB、PWA。請依 TEST-CHECKLIST.md 實測。其餘 v1.0.0 未實作功能仍保留原狀。未修改 KIROKU 或 NUIGOTO，未上傳 GitHub 或 Cloudflare。
