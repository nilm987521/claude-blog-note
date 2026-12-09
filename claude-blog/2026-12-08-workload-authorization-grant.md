---
title: "Workload Authorization Grant：AI 代理安全存取的開放標準"
tags: ["security", "agents", "authorization", "open-standard", "WAG", "oauth", "MCP"]
createdAt: "2026-12-08"
lastModified: "2026-12-08"
---

# Workload Authorization Grant：AI 代理安全存取的開放標準

**文章網址：** https://claude.com/resources/articles/workload-authorization-grant

## 重點摘要

1. **問題背景**：AI 代理通常共用 API 金鑰或服務帳號，造成無法追蹤是哪個代理發出請求、代理可能獲得超出需要的存取權限，以及撤銷一個代理存取權會影響所有共用金鑰的代理等問題。

2. **WAG 運作方式**：每個代理從所在平台（如 Claude Tag 或 Claude Managed Agents）取得獨立的短期憑證，向目標系統的授權伺服器出示後獲得存取令牌；不涉及共用金鑰，存取範圍僅限該代理被允許的操作，且每個代理在各系統中均可被追蹤。

3. **生態系支援**：
   - **代理平台**：Claude Managed Agents 使用憑證庫發放 WAG；Claude Tag 透過聯邦代理存取管控各頻道的系統存取
   - **MCP 伺服器**：Datadog、PostHog 已支援；CVS Health 用 WAG 連接 Managed Agents 與內部 MCP 伺服器
   - **身份提供者**：Defakto 已支援，Okta 正在開發中

4. **開放標準**：WAG 已作為 IETF 草案提交，共同作者包括來自 Anthropic、Defakto、Okta、OpenAI 和 Ping Identity 的工程師，程式碼和草案規格在 GitHub 上公開。

5. **目前可用狀態**：Claude Tag 中為公開 Beta；Claude Managed Agents（包括自架部署）為私有 Beta，需填表申請。

## 重要公告

- **新開放標準**：Anthropic 聯合 OpenAI、Okta 等業界夥伴共同提出 Workload Authorization Grant（WAG）標準，解決 AI 代理身份識別與授權問題
- **安全架構升級**：Claude Tag 和 Claude Managed Agents 開始支援 WAG，讓代理存取更安全、可追蹤
