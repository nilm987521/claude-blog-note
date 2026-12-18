---
title: "The path to an AI-native SDLC: where and how to start"
tags: ["SDLC", "Claude Code", "軟體開發", "企業導入", "指南"]
createdAt: "2026-12-17"
lastModified: "2026-12-17"
---

## 文章資訊

**來源網址：** https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start

## 重點摘要

- **核心觀念：** 只加速單一階段不夠，工作會堆積在下一個瓶頸，應先修最慢的階段再往下。
- **前置條件：** 每週實際使用 Claude Code、代理人可讀程式碼庫與工單系統（共用 `CLAUDE.md`）、遙測匯出、限制代理人權限範圍（沙箱使內部權限提示減少 84%）、測試與建置可一鍵執行、明確負責人。
- **步驟一，設定目標：** 一項速度指標加一項品質指標，依風險分級（探索、例行、關鍵），以過往事故建立小型評測集（`/eval-builder`，Beta）。
- **步驟二，找出瓶頸：** 對 Plan、Design、Build/Test、Deploy、Maintain 取 1–3 個月資料，並判斷成熟度 Crawl／Walk／Run。
- **步驟三，修正瓶頸：** 4–6 人小組工作坊，依手動、影子模式、自動化逐步推進，約 30 天後對照基準；之後標準化並注意測試與 CI 常是下一個瓶頸。

## 重要公告

- 提及 **Claude Ship**（含 Code Review、PR Steward Beta、Claude Approvals Beta）已推出；Code Review 正式上線（需 GitHub 與 Team/Enterprise，不支援 ZDR、HIPAA 設定或客戶自管金鑰）。
- Claude Security 大幅更新；Claude Tag 可在 Slack 回應事故；Claude Duet 於 Pro、Max、Ultra、Team 開放，無需候補。
