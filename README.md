# 調研資料彙整

市場、政策與技術調研的公開資料整理，透過 GitHub Pages 發布成網頁。

網站首頁：<https://kent6682.github.io/data-collection/>（啟用 GitHub Pages 後生效）

## 頁面清單

| 頁面 | 網址 | 整理日期 |
|---|---|---|
| 彰化 CKM 精準防治網重點圖解 | <https://kent6682.github.io/data-collection/changhua-ckm/> | 2026-12-11 |

## 目錄結構

```
index.html             首頁：列出所有頁面
changhua-ckm/
  index.html           彰化 CKM 精準防治網重點圖解
.nojekyll              讓 GitHub Pages 直接發布 HTML，不經 Jekyll 轉換
```

## 啟用 GitHub Pages（只需做一次）

1. 進入 repo 的 **Settings**，左側欄「Code and automation」點 **Pages**。
2. 「Build and deployment」的 **Source** 選 **Deploy from a branch**。
3. **Branch** 選 `main`，資料夾選 `/ (root)`，按 **Save**。
4. 等一到兩分鐘，Pages 設定頁上方會出現網站網址。

## 新增頁面

1. 建一個英文小寫的資料夾（例如 `topic-name/`），把頁面存成裡面的 `index.html`。
2. 在根目錄 `index.html` 的頁面清單複製一個 `<li>` 區塊，改日期、分類、標題、摘要、關鍵字與連結，新的放最上面。
3. 更新上方「頁面清單」表格。
4. 推上 `main`，一兩分鐘後 `https://kent6682.github.io/data-collection/topic-name/` 就會生效。
