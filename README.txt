V6 靜態展示版（非正式系統）
1. 解壓縮後開啟 index.html，需網路載入 SheetJS 與 QRCodeJS。
2. 行政管理按載入虛構名冊，切換教師及學生入口測試。角色切換不是真正登入。
3. 匯入功能對應校方名冊欄位，但僅接受 DEMO 開頭的虛構學號；禁止真實資料。資料僅存在同一瀏覽器 localStorage。
4. GitHub Pages：將 index.html、style.css、app.js、template.js 上傳至儲存庫，Settings > Pages 選 Deploy from a branch、main、root。取得網址後 QR 可指向網站，但不同裝置資料不共享。
5. CodePen：HTML、CSS、JS 分別貼入對應區域，JS 須先貼 template.js 再貼 app.js；外部 JS 加入 HTML 中的兩個 CDN。建議 GitHub Pages。
6. 匯出為欄位示範，無真實證號，工作表名稱及原始格式未完整保留，不可直接上傳官方平台。
7. 正式版須另接校方核准的後端、資料庫、驗證及權限；不得把真實名冊放在公開儲存庫。身分證不應作為長期密碼。
