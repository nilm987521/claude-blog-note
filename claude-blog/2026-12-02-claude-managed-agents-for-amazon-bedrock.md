---
title: "Claude Managed Agents for Amazon Bedrock is now available in public preview"
tags: ["AWS", "Amazon Bedrock", "Claude Managed Agents", "AgentCore", "企業", "公開預覽"]
createdAt: 2026-12-02
lastModified: 2026-12-03
---

# Claude Managed Agents for Amazon Bedrock 公開預覽上線

**文章網址：** https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

## 重點摘要

1. **Claude Managed Agents for Amazon Bedrock 公開預覽：** Bedrock 客戶現可建構並部署自主 Claude 代理，AWS 負責基礎架構與資料處理，提示、輸出、代理記憶體與工作階段歷程皆留在 AWS 環境中。

2. **完整治理整合：** 支援加密靜態資料、IAM 政策及 CloudTrail，代理工具與程式碼執行環境在客戶自有 AWS 帳戶的 AgentCore Runtime 沙箱中運行，每個工作階段一個容器。

3. **AWS 服務整合：** 代理可存取 Amazon S3 中的檔案，並透過 AgentCore Gateway 連接 MCP 工具與內部系統，Gateway 自動管理憑證並套用客戶 IAM 角色。

4. **代表性用戶成效：** Above Security 在相近準確率下降低 41% 模型成本；Ripple、Nomura Research Institute、KnowBe4 分別回報更快部署、支援人工審批步驟、封閉 VPC 運作等成效。

5. **無額外收費：** Claude Managed Agents 本身不額外收費，客戶僅需支付 Amazon Bedrock 現有模型使用定價，以及代理所使用的 AWS 資源費用。

## 重要公告

- **新功能：** Claude Managed Agents for Amazon Bedrock 正式進入公開預覽，成為 Claude Platform on AWS 之外的第二個 AWS 部署選項。
- **定價：** 不另行收費，使用現有 Bedrock 定價計算。
- **適用情境：** 遺留系統現代化、事件管理與漏洞修補、實驗迭代、稽核證據蒐集、公部門文件處理等。
