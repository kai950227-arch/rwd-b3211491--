# 北捷快查｜台北捷運票價與時間重新設計

互動前端與體驗設計 115-1　｜　v2　｜　2026-12-27

從中山出發，站在同一張路網圖上比較淡水、北投、士林的全票和旅程時間。以 Figma 原型呈現，無須建置網站。

- [評分總覽](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=45-3)
- [平板 Present](https://www.figma.com/proto/br3SaxHSKBPTd6bKTUd3Gr/RWD?page-id=1-6&node-id=13-208&starting-point-node-id=13%3A208&scaling=scale-down)
- [桌機 Present](https://www.figma.com/proto/br3SaxHSKBPTd6bKTUd3Gr/RWD?page-id=1-6&node-id=13-497&starting-point-node-id=13%3A497&scaling=scale-down)
- [手機 Present](https://www.figma.com/proto/br3SaxHSKBPTd6bKTUd3Gr/RWD?page-id=1-6&node-id=12-2&starting-point-node-id=12%3A2&scaling=scale-down)
- [交接紀錄](HANDOFF.md)
- [五分鐘 Pitch 講稿](PITCH.md)
- [Agent 測試報告 PDF](Agent-Review-v2.pdf)
- [Agent 審核摘要](AGENT-REVIEW.md)
- [介面設計](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=1-6)
- [原產品](https://www.metro.taipei/cp.aspx?n=73B51F32ED23C5E1)

| 版本 | 日期 | 封存 | 修訂依據與決定 |
|---|---|---|---|
| v1 | 2026-09-28 | [版本卡與 19 張快照](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=20-109) | 原站查價需在清單找目的站，先完成設計系統、原型與地圖疊加。快照含十月調整。 |
| v2 | 2026-12-27 | [版本卡與 45 張快照](https://www.figma.com/design/br3SaxHSKBPTd6bKTUd3Gr?node-id=75-1396) | 依 12 月檢核、官網與連線稽核，修正票價、方向、班表、時間切換及更正入口。 |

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

## v2 協作與設計決策

| 日期 | 工具 | 任務 | 產出 | 處理與理由 |
|---|---|---|---|---|
| 2026-12-27 | ChatGPT、瀏覽器 | 原站查核 | 官網與票價列截圖 | 修正原先示意價格，按去程 38 分鐘及回程 36 分鐘分開呈現。 |
| 2026-12-27 | ChatGPT、Figma | 重排介面 | 三種寬度各 13 頁 | 延續地圖上查價，320 px 使用文字選項以維持可讀性。 |
| 2026-12-27 | ChatGPT、Figma | 操作稽核 | 4 個任務、3 種寬度 | 修正時間按鈕、錯字入口與回程。只計連線，未推算真人成功率。 |
| 2026-12-27 | ChatGPT | 設計證據 | 報告及講稿 | 將可量測的設計指標與實測結果分開。 |
