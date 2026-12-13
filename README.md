# 大盤象棋 xiangqi

可以直接在瀏覽器玩的中國象棋（xiangqi）網頁遊戲。單一 HTML 檔，不需建置、不需伺服器。

## 功能

- 完整規則：馬拐腳、塞象眼、象不過河、炮隔子吃、將帥不照面、不能送將；判定將死與困斃
- 雙人對弈，或執紅對電腦（入門／普通／進階）
- 悔棋、翻轉棋盤、重新開始
- 中文棋譜記錄（例：炮二平五、馬８進７）

## 執行

用瀏覽器打開 `index.html` 即可。發布到 GitHub Pages 時，選擇此 repo 的根目錄為來源。

## 支援的瀏覽器

頁面用到較新的瀏覽器功能（例如 CSS `light-dark()`），舊版瀏覽器不支援，遊戲可能無法正常顯示或遊玩。

| 平台 | 需求 | 實測結果 |
| --- | --- | --- |
| iPhone / iPad | iOS 17.5 以上 | iOS 27：可正常遊玩 |
| iPhone / iPad | iOS 16 以下 | iPhone X（iOS 16）：**無法遊玩** |
| 電腦 | 新版 Chrome、Edge、Firefox、Safari | 可正常遊玩 |

- iPhone 上的 Chrome、Edge 等瀏覽器底層也是 Safari 的引擎，所以 iOS 16 換用 Chrome **一樣不能玩**，需要更新 iOS。
- iPhone X 最高只能更新到 iOS 16，因此無法遊玩。
- iOS 17.5 是頁面已知功能所需的最低版本；17.5 到 26 之間尚未實測。

## 技術

- HTML + CSS + 原生 JavaScript，無框架
- 棋盤與棋子以 SVG 繪製
- 電腦對手：Alpha-Beta 剪枝搜尋（深度 2／3／4），評分為子力加位置分，無資料庫、無開局庫
- 字型：Google Fonts 的 Noto Serif TC、Noto Sans TC；離線時退回系統字型
