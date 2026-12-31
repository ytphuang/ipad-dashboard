# iPad Air 1 家庭資訊看板

## 內容
- `index.html`：看板主頁，採用較保守的 HTML/CSS/JavaScript 寫法，目標相容 iOS 12 Safari。
- 即時時鐘、日期。
- 新北市天氣：Open-Meteo，約每 30 分鐘更新。
- 市場行情：提供台股與美股行情入口連結；此初版不抓取即時報價數字。
- 家庭記事：存在目前 iPad 的瀏覽器 localStorage，不會上傳到網站。
- 新聞入口。

## 免費發布到 GitHub Pages
1. 登入 https://github.com/
2. 建立一個 **Public** repository，例如 `ipad-dashboard`。
3. 在 repository 選 `Add file` → `Upload files`。
4. 將 `index.html` 與 `.nojekyll` 上傳並 Commit changes。
5. 開啟 repository 的 `Settings` → `Pages`。
6. 在 `Build and deployment` 選 `Deploy from a branch`；Branch 選 `main`，資料夾選 `/(root)`，按 Save。
7. 等待發布完成，網址通常是 `https://你的GitHub帳號.github.io/ipad-dashboard/`。

GitHub Pages 免費方案的公開網站會公開在網路上。不要在此網站放密碼、家庭個資或私人行程。

## 在 iPad Air 1 使用
1. 用 iPad Safari 開啟發布後網址。
2. 點 Safari 分享按鈕 →「加入主畫面」。
3. 橫向擺放 iPad；到「設定」→「螢幕顯示與亮度」確認自動鎖定時間，展示時可調整。
4. 若天氣無法載入，先確認日期時間正確、Wi-Fi 可連線，再重新整理。

## 重要限制
- 此版先完成可運作的第一階段。股票報價以連結方式開啟 Yahoo Finance，尚未嵌入自動報價數字，避免依賴不穩定或需要金鑰的免費行情 API。
- 新聞以入口連結呈現，不在看板內抓取新聞摘要。
- 農曆與行事曆同步尚未加入；記事目前只保存在該台 iPad 的瀏覽器。
