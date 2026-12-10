# data-collection

調研資料整理，透過 GitHub Pages 發布成網頁。

網站網址：<https://kent6682.github.io/data-collection/>

## 目前內容

目前只有一份調研，網站首頁直接呈現這份頁面；累積到第二份時再改成首頁目錄（做法見下方）。

| 頁面 | 網址 | 整理日期 |
|---|---|---|
| 彰化 CKM 精準防治網重點圖解 | <https://kent6682.github.io/data-collection/> | 2026-12-11 |

## 目錄結構

```
index.html             彰化 CKM 精準防治網重點圖解（目前即首頁）
.nojekyll              讓 GitHub Pages 直接發布 HTML，不經 Jekyll 轉換
```

## 版面與斷行

- **版面**：手機為單欄。寬螢幕左右留適當邊距（最多 96px）；1280px 以上各段改為左標題、右內容，圖卡、延伸參考與來源清單改為多欄。
- **中文斷行**：頁尾有一小段 script，用瀏覽器內建的斷詞（`Intl.Segmenter`）在詞與詞之間加上換行點，搭配 `body` 的 `word-break: keep-all`，句子只會在詞語之間、標點或空格處換行。
  - 數字與單位（211 家）、日期、12 字內的「引號詞」、短英文名稱（VeriSee DR）不會拆開。
  - 標題裡 14 字以內的短句不拆，優先在標點處換行。
  - 斷詞字典不認得的專有名詞（例如和美鎮、庚新診所），加進 script 裡的 `GLUE` 清單。
- **新頁面沿用**：複製 `index.html` 頁尾的 `<script>`，在 `body` 加上 `word-break:keep-all;overflow-wrap:anywhere`，並加上 `x-nb{white-space:nowrap}`。

## GitHub Pages 設定

已啟用：Settings → Pages → Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`。推上 `main` 後約一兩分鐘網站就會更新。

## 之後新增第二份調研時

1. 把現在的首頁移進資料夾：`index.html` → `changhua-ckm/index.html`，彰化頁面的網址變成 `https://kent6682.github.io/data-collection/changhua-ckm/`。
2. 首頁換成目錄頁。版型已經做好，保留在 commit `0c30967`，取回指令：`git show 0c30967:index.html > index.html`。
3. 新調研建一個英文小寫資料夾（例如 `topic-name/`），頁面存成裡面的 `index.html`，再到首頁目錄複製一個 `<li>` 區塊、改成新頁面的資訊（新的放最上面）。
4. 更新上方表格，推上 `main`。

改完之後，原本的首頁網址會顯示目錄，彰化頁面在目錄裡點一下就能打開。
