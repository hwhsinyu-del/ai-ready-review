# 維護與版本回復

本專案是無後臺的靜態網頁。教材、進度與草稿由操作人員的瀏覽器處理；GitHub 只保存公開程式、規格與示例。維護者不得將真實教材、進度檔、教師回覆、授權文件或 API 金鑰提交至專案。

## 可重建的來源與版本

`ai-ready-review.zip` 是發布版本的完整來源，內含 React／TypeScript 程式、V1.5 規格、課綱索引、固定依賴版本及測試。`index.html` 是產生的獨立網頁。`release.json` 記錄畫面版本；`release-manifest.json` 記錄發布檔案大小與 SHA-256，供比對誤植或損毀，不是簽章或身分驗證。

每次改版請解開目前版本來源，在新的工作目錄修正。使用 Node.js 24 與 Python 3，執行：

```bash
npm ci --ignore-scripts --no-audit --no-fund
npm run check
npm test
npm run build
node quality.mjs
npm run audit
python3 pack-release.py --output ../release-output
```

品質檢查會確認公開來源白名單、版本字串、鎖定依賴、14 表規格、禁止外連的網頁政策及不應出現的執行／儲存 API。這些檢查不能證明沒有所有漏洞，也不能取代檔案授權或教學內容審查。

`npm run audit` 另向 npm 公告資料庫查核目前 lockfile 的正式與開發依賴，低風險以上會回傳失敗；需連網執行。此指令同時納入 GitHub CI；公告掃描失敗或連線失敗時，當次發布不會繼續。每週排程也會檢查，但不會自行重新部署網站。

修改 `release.json` 的版本後再建置。不要只改 `index.html`，否則來源無法重建。發布前另外用瀏覽器走一次受影響流程：上傳示例、確認課綱、人工核對、草稿恢復、教師回覆匯入及交付下載。使用虛構資料，避免將真實教案帶入測試記錄。

## 更新官方課綱

課綱修訂時，由維護人員依原始碼的 `kb/README.md` 重新擷取官方 PDF，再更新 `lib/official-index.json`、`lib/official-kb.json` 與 `lib/curriculumCatalog.ts` 的指紋。條文若與登錄的指紋不同，`npm test` 會失敗。不要直接用文字編輯器修改條文。`knowledge-private.json` 含尚未確認可轉載的原文，不得提交到公開專案；發布檢查只允許該檔的筆數、文件名稱與指紋。

## 發布與自動檢查

將產生目錄中的 `index.html`、`ai-ready-review.zip`、`README.md`、`OPERATIONS.md`、`ACCEPTANCE.md`、`THIRD_PARTY_NOTICES.txt`、`release.json`、`release-manifest.json`，以及存在時的 `SECURITY.md`、`CHANGELOG.md` 一起更新到 GitHub。不要另外編輯 manifest。

`.github/workflows/verify.yml` 在更新來源／網頁／版本資料或手動觸發時，解開來源、安裝 lockfile 依賴、做型別檢查、測試、重建，最後逐位元比對已發布的網頁及 manifest。驗證工作只使用 `contents: read`，不讀取專案 secrets、不回寫程式。只有通過驗證的 main 推送或手動執行，才能進入相依的 deploy 工作；PR 與每日排程僅檢查，不部署。deploy 工作限定 `pages: write`、`id-token: write`，將白名單目錄的產物交給 GitHub Pages。

`browser` 工作以真正的 Chrome 開啟網頁，六領域各用一包合成教材，由上傳、內建比對、匯入 ChatGPT 回傳、逐欄確認、兩份自評做到下載結案，再將定稿 Excel、Word 與審查包逐格比對已知答案。本機執行：`npm run build` 後 `npm run e2e`，可加領域名稱只跑一科；找不到 Chrome 時用 `CHROME=路徑` 指定。

每次執行的測試紀錄保留 90 天，在 GitHub Actions 該次執行頁面的 Artifacts 下載：`qa-record` 含版本、提交及各缺陷編號的結果，`e2e-record` 含六領域結果與定稿樣本。缺陷清單在原始碼的 `QA-LEDGER.json`，新增一項「已修正」缺陷時，`defects.test.mts` 必須有同編號的測試，否則檢查不通過。

GitHub Settings → Pages 的 Source 必須設為 GitHub Actions。部署依賴同次 verify 與 browser 成功，任一測試、依賴公告掃描或發布檔比對失敗，均不得更新正式站，前一版繼續提供服務。修改此設定前先完成並驗證工作流程；不要改回分支直接發布。這個門檻防止一般錯誤發布，不能阻止具管理權限的人自行修改工作流程或設定。

固定使用官方 Actions 的完整 commit；升級時核對官方儲存庫的 SHA 及發布說明。參考 [GitHub 的安全使用說明](https://docs.github.com/en/actions/reference/security/secure-use)。

## 故障處理與回復

1. 先讓操作人員下載當前進度檔並保留教材原檔。不要要求他們清除瀏覽器資料。
2. 從 GitHub 的提交紀錄選擇最後一次已驗證的功能版本，下載並解開該版來源 ZIP 至新工作目錄；同時保留目前已驗證的 `.github/workflows/verify.yml`。
3. 將現行發布工作流程放入回復來源，更新 `release.json` 為新的修訂版號並註明回復依據，依上方命令重新檢查、建置及打包。使用新提交同步更新發布檔與工作流程，不使用 force push、不刪除歷史、不只替換 HTML。2026.12.24-11 以前的工作流程沒有部署門檻，不能直接沿用來發布；也不要將 Pages 改回分支發布。若舊來源無法通過現行檢查，先處理相容性，不略過檢查。
4. 等待 verify 與 deploy 都成功。使用帶新提交短碼的網址開啟，例如 `?v=提交短碼`，確認實際功能與頁尾版本。請勿要求正在編輯的助理直接重新整理，先儲存或備份。
5. 用一份虛構進度檔測試恢復、下載與結案清除；成功後才通知使用者續作。回復舊版可能無法讀取新版新增的草稿種類，應保留新進度檔及原版程式備份。

GitHub 回復只改網站程式，不會回復或刪除各助理電腦中的教材。不要在正式使用者的瀏覽器上清除測試用以外的案件。

## 本機資料與操作例外

- 每 30 秒檢查暫存異動，已套用修訂立即儲存，編輯停頓約一秒會保存可恢復草稿。恢復欄位、共同資料或詢問草稿時仍須重新核對，不自動套用或確認。
- 原始附件不在暫存或進度檔內。恢復後下載完整交付包前，必須重新附上原檔；圖片與影音版本另由人員核對。
- 儲存空間不足、無痕模式關閉、清除網站資料、停用 IndexedDB 或多分頁同案衝突，都可能影響恢復。發生提示時先下載進度檔，勿連續覆蓋舊備份。
- 瀏覽器啟動下載不等於檔案已完成落地。下載後案件仍會暫存；操作人員確認 ZIP 已下載並可開啟，再按「已下載並開啟檢查，確認結案」，才標為已交付並清除暫存。未確認、下載取消或頁面重整均保留進度；恢復後需重新附原檔並重新下載再確認。使用者自行按下確認代表其人工確認，平台無法讀取下載資料夾判斷真實落地狀態。
- 有疑義的授權內容應維持待審查。填寫文字與人工勾選不構成法律授權或電子簽章；需保留真實授權及教師自評紀錄。

## 維護責任

由單位指定維護負責人與備援人員。每次發布記錄提交、變更、測試證據與回復版本。每月至少核對一次依賴套件官方公告；收到問題時先確認版本、瀏覽器、操作步驟與去識別的重現樣本。不要在公開 GitHub Issue 貼教材全文、學生資料或私人檔案。
