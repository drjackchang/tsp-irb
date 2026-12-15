# TSP-IRB 網站

社團法人台灣醫療救護學會 人體研究倫理審查委員會（Taiwan Society of Paramedicine Institutional Review Board）公開網站。

單一靜態頁面，可直接用 GitHub Pages 發布（Settings → Pages → Branch: `main`，資料夾 `/ (root)`）。

## 檔案

- `index.html`：網站本體（樣式、內容、搜尋與互動腳本都在這一個檔案）
- `img/`：橫幅與卡片照片、學會會徽、分頁小圖示

## 常改的地方

- **線上送審系統網址**：`index.html` 底部 script 開頭的 `SYSTEM_URL`，全站「線上送審」按鈕都連到這裡
- **委員名單**：script 裡的 `M` 陣列
- **審查費**：script 裡的 `fees` 陣列
- **常見問題**：script 裡的 `faq` 陣列
- **規章全文**：script 裡的 `charter`（組織章程）、`appoint`（遴聘要點）與 `docs` 陣列

章程或收費標準經理事會修正後，記得同步更新網站上的全文。
