# data-collection

調研資料整理，透過 GitHub Pages 發布成網頁。

網站首頁：<https://kent6682.github.io/data-collection/>（調研資料彙整，列出所有頁面）

## 頁面清單

| 頁面 | 網址 | 整理日期 |
|---|---|---|
| 彰化 CKM 精準防治網 | <https://kent6682.github.io/data-collection/changhua-ckm/> | 2026-12-11 |

## 目錄結構

```
index.html             首頁：調研資料彙整，列出所有頁面
changhua-ckm/
  index.html           彰化 CKM 精準防治網
.nojekyll              讓 GitHub Pages 直接發布 HTML，不經 Jekyll 轉換
```

## 新增頁面

1. 建一個英文小寫的資料夾（例如 `topic-name/`），頁面存成裡面的 `index.html`。
2. 在首頁 `index.html` 的頁面清單複製一個 `<li>` 區塊，改日期、分類、標題、摘要、關鍵字與連結，新的放最上面。
3. 更新上方表格，推上 `main`，一兩分鐘後 `https://kent6682.github.io/data-collection/topic-name/` 就會生效。

## 版面與斷行

- **版面**：手機為單欄。寬螢幕左右留適當邊距；文章頁在 1280px 以上各段改為左標題、右內容，圖卡、延伸參考與來源清單改為多欄。
- **中文斷行**：兩個頁面頁尾都有同一段 script，用瀏覽器內建的斷詞（`Intl.Segmenter`）在詞與詞之間加上換行點，搭配 `body` 的 `word-break: keep-all`，句子只會在詞語之間、標點或空格處換行。
  - 數字與單位（211 家）、日期、12 字內的「引號詞」、短英文名稱（VeriSee DR）不會拆開。
  - 標題裡 14 字以內的短句不拆，優先在標點處換行。
  - 斷詞字典不認得的專有名詞（例如和美鎮、庚新診所），加進 script 裡的 `GLUE` 清單。
- **新頁面沿用**：複製頁尾的 `<script>`，在 `body` 加上 `word-break:keep-all;overflow-wrap:anywhere`，並加上 `x-nb{white-space:nowrap}`。

## GitHub Pages 設定

已啟用：Settings → Pages → Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`。推上 `main` 後約一兩分鐘網站就會更新。
