---
title: "Run Claude on premises via AWS AI Factories"
tags: ["AWS", "AI Factories", "本地部署", "資料主權", "企業", "Amazon Bedrock"]
createdAt: 2026-12-02
lastModified: 2026-12-03
---

# 透過 AWS AI Factories 在本地環境執行 Claude

**文章網址：** https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

## 重點摘要

1. **本地部署新選項：** Claude via AWS AI Factories 讓企業在自有資料中心執行 Claude，AWS 建置並運營這套基礎架構，並套用與 AWS 區域相同的安全與運營標準，現已在已核准地理區域上線。

2. **完全本地推論：** Claude 透過資料中心內的 Amazon Bedrock 提供服務，推論完全在客戶的本地基礎架構上執行，輸入與輸出預設留在本地環境，確保資料不離境。

3. **目標客群：** 受嚴格監管的產業（半導體 IP 保護、金融交易、國家網路防禦）、有資料主權要求的組織，以及需要專用運算資源的企業；Akbank（土耳其）與 Forlex（巴西）已回報可滿足當地資料在地化法規。

4. **部署與運營模式：** 客戶提供資料中心空間、電力與冷卻，AWS 部署並運營設備；客戶與 AWS 共同決定運維人員的國籍與安全許可，確保符合主權要求。

5. **Enterprise Frontier Safeguards：** 目前公開測試中的 EFS 將整合至 AI Factories，可在零資料保留環境下提供自動化濫用偵測。

## 重要公告

- **新功能：** Claude via AWS AI Factories 正式上線，為 Claude 首個支援客戶自有資料中心的本地部署選項。
- **支援模型：** Claude Opus、Sonnet、Haiku；Claude Fable 依地理區域提供，新模型於 AWS 區域上線時同步推送至 AI Factories。
- 有意採用的客戶請聯繫 Anthropic 客戶團隊。
