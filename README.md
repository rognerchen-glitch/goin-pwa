# 工安一路通 B V0.1.0
以 A V1.11.136 Index.html 移植的獨立前端原型。原 A 版不變。

## GitHub Pages 部署
建立獨立 repository `goin-pwa`，將本 ZIP 解壓後的檔案全部上傳至 repository 根目錄。Settings → Pages → Deploy from a branch → main / (root) → Save。等待 GitHub 顯示實際網址，Android Chrome 開啟後點選進入測試控制台，選單可加入主畫面或安裝應用程式。

## 範圍
原版控制台、十個功能頁面（含工程進度、待辦事項）、原 CSS 與操作介面；本機模擬 API、人員 A/B、出勤進離場、日期與在場查詢、PWA manifest 與 service worker。其餘寫入功能尚未移植，會拒絕執行；多數清單為空白模擬資料。登入只是測試入口，不是真實驗證。僅單一測試工程。localStorage 只存模擬資料，不支援跨裝置同步或多人鎖定。不要輸入真實個資。不得作正式系統使用。

## 驗證
JavaScript 語法檢查通過。瀏覽器環境拒絕 localhost/file 導航，未完成畫面、PWA 安裝、離線及手機實測。未部署 GitHub。正式效能比較需同資料量與同後端安全條件；本機 API 計時不可直接當成正式後端效能。
