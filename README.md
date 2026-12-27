# 讀冊家教學習系統

讀冊家教學習系統是為補習班設計的管理網站，整合排課、聯絡簿、作業追蹤、課程預約、師生聊天與通知功能，協助老師派發與檢查作業，也讓學生即時查看課表、任務與重要公告，提升教學管理效率。

## 功能

- 管理員、老師與學生三種身分
- 排課、課表、行事曆與公告
- 聯絡簿、作業派發與完成狀態追蹤
- 課程／刷題預約與審核
- 師生聊天與通知中心

## 執行方式

直接開啟 `index.html`，或透過 GitHub Pages 部署。

## 資料模式

- 未填寫 `firebase-config.js` 時，系統使用瀏覽器 `localStorage` 本機資料模式，可直接在 GitHub Pages 啟動與操作，但資料只保存在目前瀏覽器。
- 填入自己的 Firebase Web 設定後，系統會改用 Firebase Auth／Firestore 雲端同步；同時請在 Firebase Console 啟用 Anonymous Authentication，並設定 Firestore 權限規則。
