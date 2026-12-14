# RECIPE LAB v1.1.0｜SIMPLE KITCHEN

沿用 KIROKU 的 GitHub Pages + Cloudflare Worker + Gemini 架構，但使用獨立 Worker、存取密碼、用量資料、IndexedDB 與快取。不是 KIROKU Worker 的直接替換，不能將 KIROKU 的 Worker 網址填入。v1.1.0 改善首頁、設定、資料保護、待確認草稿、換算及實作歷史。Worker 程式、模型設定及請求協定維持 v1.0.1；若已部署相容 Worker，僅更新前端即可。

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
5. 開啟 Pages 的 RECIPE LAB → 設定 → AI 解析設定 → 連線與診斷 → 貼上 Worker 網址及 ACCESS_TOKEN → 儲存並測試連線。應顯示 Worker 已連線、模型、今日／本月次數。測試 `/status` 只讀 Worker 配置與計數，不驗證 Google 金鑰、也不呼叫 Gemini。網址保留於本機，密碼僅存頁面記憶體，重新載入需再輸入並測試；兩者不進備份。
6. 匯入一份小型文字／圖片測試；成功後測公開 YouTube Shorts。iPhone 使用 Safari → 分享 → 加入主畫面。不是把 Worker 網址加入主畫面。

### 進階替代部署
若你已有 Wrangler 環境，可以在 `worker/` 目錄執行 `npx wrangler deploy`，並分別 `npx wrangler secret put GEMINI_API_KEY`、`npx wrangler secret put ACCESS_TOKEN`。只需部署時使用 CLI，日常不需本機伺服器。若同一 Google 專案，兩款 APP 共用供應商額度；不能以不同 Worker 保證免費或增加 Google 額度。

## C. 用量、安全及限制
- Worker 驗證 Bearer token（至少 24 字元）；CORS 僅允許指定 HTTPS origin，GitHub Pages 同一使用者下的不同 repo 仍屬同 origin，因此另設密碼。未授權請求不送 Gemini。Worker 專供個人使用，並非多人公開服務或安全稽核完成品。
- 後端以單一 SQLite Durable Object 儲存日／月計數，以台北時間切換期間，事前交易保留嘗試次數，避免併發超限。已送出的失敗解析也計一次；Token 若 Google 有回傳才計入，完成跨日只計仍相符的期間。不是供應商帳單或硬性金額上限。Worker 用量與本機成功紀錄分開；本機限制只計成功回傳。新版前端日／月統計採台北時區。
- AI 僅主動送出，無自動重試。每次確認後傳送選定文字、圖片、影片或 YouTube URL 至 Cloudflare 及 Google；不傳送整個食譜資料庫。Worker 不持久保存食譜或媒體，只保存計數。Gemini 免費方案可能使用傳入內容改善產品，勿傳敏感資訊。API Key 保存在 Cloudflare Secret；瀏覽器持有 ACCESS_TOKEN 並非完全無外洩風險，勿使用陌生 Worker。
- 12 檔、原始媒體總大小 12 MiB、JSON 17 MiB 是程式上限，不代表 Cloudflare 免費 CPU／記憶體或 Gemini 支援所有大小。大檔及長影片可能失敗，先測小圖，必要時改用截圖／文字或公開 YouTube URL。IG 網址只保存來源，不能直接抓影片。影片與模型相容性須實測。
- 既有食譜的換算、收藏、改良、料理模式、匯出都不消耗 Gemini。原本資料庫 `recipe-lab-v1`、備份 schema/version 保留；PWA cache 升為 `recipe-lab-1.1.0`。不同 origin 需備份遷移，不會自動同步。不要清除瀏覽器資料或移除舊 PWA 才升級。
- Cloudflare 免費方案支援 SQLite Durable Objects，但有用量及 CPU 限制：https://developers.cloudflare.com/workers/platform/pricing/ 。Google 官方文件：https://ai.google.dev/gemini-api/docs/video-understanding 、https://ai.google.dev/gemini-api/docs/pricing 。

## D. 由 v1.0.1 更新（已部署者）
1. 先由現行 APP 匯出完整 JSON 並確認保存，保留原 PWA 與瀏覽器網站資料。
2. 使用 UPDATE ZIP 內三檔覆蓋原 GitHub Pages 根目錄，`USER_GUIDE.html` 是新增檔。若尚未部署，直接使用完整 GitHub 部署包。
3. Worker 三檔與 v1.0.1 位元一致，已部署且正常者不必重建 Worker、Durable Object、Secret。若你的部署版本不同，先核對實際來源。
4. 開啟正式 Pages 確認標頭 v1.1.0，必要時關閉再開啟 PWA 或刷新；不要清除網站資料。舊版備份 schema/version 保留，食材及實作紀錄 ID 於讀取時補齊。新版新增欄位舊程式不會完整保留，不建議降版後再覆寫新版資料。
5. 備份與還原：匯出、使用者確認保存、只讀檢查與還原分開。指紋不是加密／防篡改；HTTPS 使用 SHA-256，非安全環境可能使用本機快速指紋，跨環境請以 HTTPS 版為準。完整取代包括草稿、用量與正式設定；合併只匯入較新食譜，若關聯衝突拒絕。連線秘密、收合、搜尋及瀏覽歷史不入備份。備份內有來源截圖／成品，請妥善保管。
6. 配方快照：舊紀錄無快照不反推；食材關聯由使用者勾選，料理顯示整項食材用量，而非分段用量，原步驟文字不自行改數字。單一計時器與料理進度在同次開啟保留，非背景常駐或關閉後恢復。隱私模式只遮摘要中的成本與 API 估費，不是密碼保護或加密。

## 測試及尚待驗證
Node `npm test` 22/22（含原 11 項），Chromium HTML 注入＋模擬儲存及 mock API 22/22，378 個版面樣本無頁面水平溢出（3 寬度×7主題×3字體×6頁；不是所有展開狀態或色彩對比測試）。正式 HTTPS 導覽遭環境管理政策阻擋，尚未部署或呼叫 Gemini，真實 IndexedDB、Cloudflare、PWA、iPhone、照片選取及鍵盤需依實機清單驗收。參考 TEST-CHECKLIST.md、CHANGELOG.md、tests/browser-results.json；非 85 項逐項全部驗收的穩定版。
