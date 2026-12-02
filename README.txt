FitLog V4 - GitHub Pages

部署方式：
1. 將 index.html 上傳到 GitHub Repository 根目錄。
2. Repository > Settings > Pages。
3. Build and deployment 選 Deploy from a branch。
4. Branch 選 main，資料夾選 /(root)，按 Save。
5. 等待 GitHub Pages 建置完成後，使用頁面顯示的網址開啟。

注意：本版資料使用瀏覽器 localStorage，僅保存在目前裝置與目前網站來源。從 file:// 改到 GitHub Pages 網址後，會是另一份獨立資料。請先在舊版匯出完整 JSON 備份，再在新網站匯入 JSON。網站原始碼是公開的，不要放入敏感資料或 API 金鑰。

AI 流程為零額外 API 費用的半自動方式：照片需另外上傳 ChatGPT，分析 JSON 再貼回 FitLog 匯入；網站不會直接讀取 ChatGPT 對話。
