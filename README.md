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

## 啟用 GitHub Pages（只需做一次）

1. 進入 repo 的 **Settings**，左側欄「Code and automation」點 **Pages**。
2. 「Build and deployment」的 **Source** 選 **Deploy from a branch**。
3. **Branch** 選 `main`，資料夾選 `/ (root)`，按 **Save**。
4. 等一到兩分鐘，Pages 設定頁上方會出現網站網址。

## 之後新增第二份調研時

1. 把現在的首頁移進資料夾：`index.html` → `changhua-ckm/index.html`，彰化頁面的網址變成 `https://kent6682.github.io/data-collection/changhua-ckm/`。
2. 首頁換成目錄頁。版型已經做好，保留在 commit `0c30967`，取回指令：`git show 0c30967:index.html > index.html`。
3. 新調研建一個英文小寫資料夾（例如 `topic-name/`），頁面存成裡面的 `index.html`，再到首頁目錄複製一個 `<li>` 區塊、改成新頁面的資訊（新的放最上面）。
4. 更新上方表格，推上 `main`。

改完之後，原本的首頁網址會顯示目錄，彰化頁面在目錄裡點一下就能打開。
