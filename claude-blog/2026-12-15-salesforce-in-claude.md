---
title: "Bringing Salesforce into Claude"
tags: ["salesforce", "plugin", "enterprise", "sales", "integration"]
createdAt: "2026-12-15"
lastModified: "2026-12-15"
---

# Bringing Salesforce into Claude

**文章網址：** https://claude.com/resources/articles/salesforce-in-claude

**發布日期：** 2026 年 12 月 15 日

## 重點摘要

1. **正式上線：** Salesforce in Claude 插件現已在 Team 與 Enterprise 方案正式推出，由 Anthropic 與 Salesforce 共同打造，提供 37 項銷售日常工作技能，將帳戶、商機與業務管線資料帶入 Claude。

2. **權限與資安：** Claude 只能存取各銷售員現有 Salesforce 權限允許的資料；管理員為組織完成一次性連線後，可選擇哪些群組可使用此插件。資料預設不用於訓練 Anthropic 模型。

3. **核心功能：** 每日早晨自動產生當日摘要（會議、即將成交交易、高風險商機、未回應討論串）；通話前準備（整合商機、近期討論、待解問題）；交易評分與差距分析；會後跟進（自動草擬後續郵件、Slack 摘要、CRM 更新建議）；互動式管線儀表板與預測報告。

4. **整合連接器：** Salesforce 連接器可讓 Claude 讀取並操作 CRM 資料（如記錄電話、建立任務）；Slack 連接器可處理交易頻道摘要與帳戶團隊討論串。

5. **部署規模：** GitLab、Siemens、Legora 已部署使用，目前有 14,000 名 Salesforce 銷售員在使用中。

## 重要公告

- **正式上線（GA）：** 此插件從測試版進入正式版，可透過 AgentExchange 申請存取權限。
- **預設人工審核：** Claude 在寫入 Salesforce 前預設會請銷售員確認，保留人工把關機制。
