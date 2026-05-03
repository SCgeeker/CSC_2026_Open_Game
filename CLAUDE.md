# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案概述

**統計思維自我診斷工具 ——— 安鼠之亂**（慈濟大學人發系）

教師：陳紹慶副教授。以「台北安鼠之亂」為教學素材，讓學生自我診斷統計思維能力，並依答題結果生成個人化 AI 學習提示詞。

## 技術棧

純靜態單頁應用，**無任何建構工具或外部依賴**：

- 一個 HTML 文件（`index.html`）內含所有 CSS 與 JavaScript
- 一張圖片（`mopjfv9v.png`，教師照片）

## 開發與預覽

直接用瀏覽器開啟 `index.html` 即可。若需要本地 HTTP 伺服器（例如測試某些瀏覽器 API）：

```powershell
# Python（若已安裝）
python -m http.server 8080

# Node.js（若已安裝）
npx serve .
```

沒有測試框架、沒有 lint 工具、沒有建構步驟。

## 應用架構（全在 index.html 中）

### 頁面流程

四個 `<div class="screen">` 相互切換（`display:none` ↔ `display:flex`）：

```
s-land（首頁）→ s-quiz（6 題測驗）→ s-res（結果頁）→ s-prompt（AI 提示詞）
```

### 核心資料結構

- **`QS` 陣列**：6 道診斷題，每題含 `rule`（統計規則編號）、`stem`（題幹）、`opts`（選項陣列，索引 0 為正確答案）、`exp`（解說）
- **`PROMPTS` 物件**：依據答錯的題目組合（`q1`、`q2`、`q1q6`、`allWrong`、`allCorrect` 等）對應不同的 AI 學習提示詞
- **`BADGES` 物件**：依得分分成 bronze / silver / gold / platinum 四個等級

### 全域狀態

```javascript
cur          // 當前題號 (0–5)
ans          // Array(6)，記錄每題是否答對（true/false）
shuffled     // 當前題隨機打亂後的選項順序
activePromptKey  // 提示詞頁當前顯示的提示詞 key
```

### 提示詞邏輯（`buildPromptPage()`）

優先展示「組合提示詞」（`q1q6`、`q2q5`、`q3q4`），再展示「單題提示詞」；若 5 題以上答錯則用 `allWrong`，全對則用 `allCorrect`。側邊欄按鈕以 `activePromptKey` 驅動切換。

## 修改重點提醒

- **新增或修改題目**：編輯 `QS` 陣列，`opts[0]` 永遠是正確答案（顯示時會 `shuffled` 打亂）
- **新增提示詞**：在 `PROMPTS` 物件加入新 key，並在 `buildPromptPage()` 的邏輯中決定觸發條件
- **配色**：CSS 變數集中於 `:root` 區塊（`--bg`、`--text`、`--accent` 等）
- **分享功能**：`shareLinePrompt()` / `mailPrompt()` / `copyActivePrompt()` 三個函數，調整分享文字時一起確認
