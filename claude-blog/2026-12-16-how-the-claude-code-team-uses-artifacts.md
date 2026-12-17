---
title: "How the Claude Code team uses Artifacts"
tags: ["Artifacts", "Claude Code", "工作流程", "最佳實踐"]
createdAt: "2026-12-16"
lastModified: "2026-12-17"
---

## 文章資訊

**來源網址：** https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts

## 重點摘要

- **兩種 Artifact 類型：** Claude Code 團隊將 Artifact 分為「短暫型」和「持久型」兩類，建立 Artifact 前應先問「這個 Artifact 的相關性能持續多久？」以決定要使用哪種類型。
- **短暫型 Artifact：** 用於支援單一時刻的需求，例如會議簡報、假設驗證或審查摘要，使用後即可丟棄。
- **持久型 Artifact：** 如專案追蹤器或常用儀表板，需要指定負責人或定期維護；可透過排程任務、即時連接器資料和儲存資料保持更新。
- **持久型 Artifact 的維護方式：** 持久型 Artifact 能跨更新保留同一個網址，排程任務可在雲端執行，即使負責人筆電關閉也能持續更新。
- **從短暫型保留價值：** 在丟棄短暫型 Artifact 前，若提示語或版面配置值得重複使用，可將其儲存下來，例如某工程師將設計決策格式儲存為可重複執行的技能（skill）。

## 重要公告

此篇為使用指南，說明 Claude Code 團隊內部如何有效管理和使用 Artifacts，提供實用的工作流程建議。
