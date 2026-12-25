# 總祿境遶境隨行

台南下土地總祿境廟「恭送廣信府張府天師回鑾遶境」的隨行網頁（2026年12月26日，06:40 啟行）。

## 功能

- 路線地圖：內嵌 Google「我的地圖」，49站、全程約15.6公里，可搜尋站名並放大到該站
- 隊伍次序：17個神輿序位
- 注意事項

## 檔案

- `index.html`：網頁本體，含路關表、隊伍次序與各站座標
- `route.kmz`：匯入「我的地圖」用的路線與站點

純靜態網頁，不需要建置，也不使用 Google Maps API 金鑰。路線內容要在「我的地圖」裡修改，網頁會自動顯示新版。

## 資料說明

路線依廟方路關表的轉彎順序，沿 OpenStreetMap 道路畫出，不是廟方公布的軌跡。聖海宮、文和宮、神佛壇、南廠保玉宮與四處行臺為約略位置。實際路線與交通管制請以現場指揮為準。

路線與座標資料 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，依 ODbL 授權。底圖由 Google 地圖提供。

## 主視覺

`hero.webp` 為原創繪製，其中水墨山景以 [shan-shui-inf](https://github.com/LingDong-/shan-shui-inf)（MIT License，Copyright (c) 2018 Lingdong Huang）生成。

神轎中的天師像改繪自「張天師畫像掛軸」：

- 創作者不詳，清代，登錄號 2005.004.0003，國立臺灣歷史博物館典藏
- 授權人：文化部典藏網，取自[國家文化記憶庫](https://tcmb.culture.tw/zh-tw/detail?indexCode=MOCCOLLECTIONS&id=11000026236)（[原始典藏資料](https://collections.culture.tw/Object.aspx?SYSUID=11&RNO=MjAwNS4wMDQuMDAwMw==)）
- 授權：[創用CC 姓名標示 3.0 台灣（CC BY 3.0 TW）](https://creativecommons.org/licenses/by/3.0/tw/)
- 修改：參考造型重新繪製為向量圖，簡化線條、更改配色與比例；不代表典藏單位或授權人認可本專案

## 背景音樂

`bgm.mp3` 為原創南管風格樂曲（洞簫、二弦、琵琶、三弦、拍板），以程式作曲與合成，64 秒（45 BPM、12 小節）無縫循環；檔案頭尾各多留 0.5 秒重疊，由網頁以 Web Audio 的 loopStart／loopEnd 播放，按開時 4 秒漸入、按關時 3 秒淡出。
