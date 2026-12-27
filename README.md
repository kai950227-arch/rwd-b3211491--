# 北捷快查 — 台北捷運票價與時間重新設計

學號：b3211491｜互動前端與體驗設計 115-1｜設計版本 v2（2026-12-27）

## 專案與繳交索引
- [評分總覽](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=45-3)
- [介面設計](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=1-6)
- [Agent 報告](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=79-89)
- [Pitch 講稿](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=80-21)
- [v1 封存](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=20-109)
- [v2 封存](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=75-1396)
- [交接文件](HANDOFF.md)
- [Pitch](PITCH.md)
- [Agent 審核摘要](AGENT-REVIEW.md)

## 設計範圍
以地圖疊加票價與時間、去回程交換及文字選站改善查詢體驗。手機 390、平板 768、桌機 1440 各 13 個畫面，另有 320px 重排示例。原型為固定情境，非即時查詢服務。

## AI 協作紀錄

| 日期 | 使用工具 | 目的 | AI 產出摘要 | 採納／修改／否決與理由 |
|---|---|---|---|---|
| 2026-09-28 | Claude | 建立 Figma 檔案結構 | 建立 8 頁骨架、變數系統、文字樣式 | 採納，符合規範要求的頁面命名 |
| 2026-09-28 | Claude | 建立 CIS 設計規範 | 色彩變數、WCAG 對比計算表、字體階層 | 採納，對比值為實際色值計算非估計 |
| 2026-09-28 | Claude | 建立元件庫 | Button、Tag、Input 等 12 組元件 | 採納 |
| 2026-09-28 | Claude | 建立 M/T/D 三寬度介面 | 5 核心畫面 × 3 裝置，含互動原型連線 | 採納，但原本的查詢表單設計後來被我的新想法取代 |
| 2026-10-05 | Claude | 診斷原產品問題 | 依我提供的截圖重寫 3 個問題診斷 | 採納，內容改寫得比我原本的描述更精確具體 |
| 2026-10-05 | Claude | 重新設計核心互動 | 把文字輸入查詢改成地圖疊加顯示票價/時間 | 採納，這是我提出的構想，AI 協助落實到元件與畫面 |
| 2026-10-05 | Claude | 配色建議 | 建議疊加互動保留我們自己的品牌藍，不照抄參考圖的青綠色 | 採納，避免「沿用範例配色」被扣分 |
| 2026-10-05 | Claude | 教學 GitHub 操作 | 提供從註冊到建立 Release 的完整步驟 | 採納，依步驟完成 repository 建立 |

| 2026-12-27 | ChatGPT | v2 迭代與審核 | 修正起站、票價、回程方向、錯字恢復、窄版重排 | 依官方資料及原型結構檢查調整；不將結構測試視為真人測試 |
