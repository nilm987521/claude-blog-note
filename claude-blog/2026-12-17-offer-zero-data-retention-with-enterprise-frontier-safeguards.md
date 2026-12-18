---
title: "Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers"
tags: ["零資料保留", "Enterprise Frontier Safeguards", "安全", "企業", "公告"]
createdAt: "2026-12-17"
lastModified: "2026-12-17"
---

## 文章資訊

**來源網址：** https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## 重點摘要

- **ZDR 擴及客戶端：** 以 Claude 建構產品的公司，現在可透過 Enterprise Frontier Safeguards（EFS）向符合資格的客戶提供零資料保留（ZDR），並能使用 Claude Fable 5.2 等最強模型；此前 EFS ZDR 僅涵蓋公司內部使用。目前為公開 Beta。
- **自動化安全監控：** 傳統 ZDR 依賴逐筆請求的分類器；EFS 新增跨多個請求的模式監控，可發現分散式攻擊（如攻擊性網路行動）或超出使用者意圖的代理人行為，並產生 Safety Case 供審查。
- **三項保證：** 無資料保留（Anthropic 與雲端供應商皆不保留）、Anthropic 與雲端供應商不進行人工審查、輸入輸出不用於訓練。
- **運作方式：** 每位客戶有 User Profile ID；儲存可由客戶自管或公司代管，使用 Amazon S3 或 Google Cloud Storage；Anthropic 僅收到安全通訊與監控中繼資料，不接觸輸入、輸出或片段。
- **開發背景：** 與 100 多家客戶（含四分之一《財星》百大企業）共同開發，Blitzy、Grok Build、Harvey 參與私測。

## 重要公告

- 公開 Beta 支援 Claude Platform、Claude Platform on AWS、Amazon Bedrock、Claude on Google Cloud；Microsoft Foundry 即將支援。
- Accenture、KPMG、PwC 可協助部署。
- 公司與客戶皆須符合資格；未提及價格。
