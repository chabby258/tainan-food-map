# 台南吃吃喝喝地圖

蠟筆風的台南美食地圖，以手機使用為主。

- **地圖**：43 家店、景點、住宿、火車站都畫在真實道路上。點編號會跳出卡片，可以一鍵開 Google 導航。放大地圖時字會跟著稍微變大
- **我的位置**：打開網頁會問你要不要分享位置。允許後，地圖上會出現「你在這」，並告訴你在哪條路附近、最近還沒吃的店是哪一家；店家清單也可以切到「離我最近」排序
- **吃過了**：吃完按一下打勾，可以只看「還沒吃」的店
- **有開嗎**：照現在（或自己選）的星期和時間，列出營業中／快開了／休息中
- **分帳**：
  - 類別有吃喝、住宿、交通、門票、購物、其他，也可以自訂新類別
  - 會自動算出「最後誰要給誰多少」，結算可以一鍵複製貼到 LINE
- **即時同步**：同一個群組的朋友，打勾和分帳會即時同步到每個人的手機

`assets/tainan-food-map-4k.png` 是同一份地圖的 4K 圖片版。

---

## 一、放上 GitHub Pages

1. 在 GitHub 建一個新的 repository（例如 `tainan-food-map`），設成 **Public**。
2. 把這個資料夾裡的檔案**全部**上傳：`index.html`、`README.md`、`.nojekyll`、`database.rules.json`、`assets/`（裡面的字體檔 `chen-full.woff2` 一定要一起傳）。
3. 到 repository 的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等一兩分鐘，網址會是 `https://你的帳號.github.io/tainan-food-map/`。

> 定位功能只在 https 網址上才能用。GitHub Pages 本身就是 https，不用另外設定。

## 二、即時同步

已經設定好了：網頁連的是 Firebase 專案 `tainan-food-map-eac92` 的 Realtime Database（新加坡）。網頁畫面上不會顯示資料庫網址，邀請連結裡也不會帶。

資料庫規則要維持成 `database.rules.json` 的內容：資料只能放在 `rooms/群組代碼` 底下，沒有群組代碼的人讀不到、也改不了任何一本帳。

### 怎麼跟朋友一起用

1. 打開網頁 →「分帳」→ 按「**建立同步群組**」。
2. 按「**複製邀請連結**」，貼到 LINE 群組。
3. 朋友點開連結，就會進到同一個群組，之後大家的修改都會即時同步，標題列會顯示「● 同步中」。

---

## 資料來源與授權

- 店家與營業時間：自行整理的清單。只寫了週六、週日的店，其他天會顯示「時間未確定」
- 店家座標：Google 地圖、OpenStreetMap
- 道路：© OpenStreetMap contributors（ODbL）
- 字體：辰宇落雁體（ChenYuluoyan，<https://github.com/Chenyu-otf/chenyuluoyan_thin>），SIL Open Font License 1.1
