---
title: "How to evaluate new models: four best practices from six teams"
tags: ["評測", "Evals", "最佳實務", "Opus 5.5", "Fable 5.2"]
createdAt: "2026-12-17"
lastModified: "2026-12-17"
---

## 文章資訊

**來源網址：** https://claude.com/resources/articles/how-teams-evaluate-new-models

## 重點摘要

- **背景：** 公開基準測試日趨飽和（SWE-bench Pro 子集上 Opus 5.5 解決 89.9%、Fable 5.2 為 93%），小差距可能只是基礎設施雜訊。文章整理 Optiver、Rogo、Deloitte、Walleye Capital、Factory、Box 六個團隊的做法。
- **一、以真實工作建立評測：** Rogo 的 BigFinance Bench 含 928 項金融研究任務、15,656 項加權準則，重視推理過程；Walleye 在真實程式碼與市場資料中測試代理人。
- **二、新模型出現時重測每個推理強度：** Optiver 發現 Opus 5.5 中等強度（75.7%）勝過 Opus 5 超高強度（75.0%），且輸出 token 少 53%；Deloitte 的程式碼審查中 Opus 5.5 最低強度抓到 72% 已知錯誤，Opus 5 高強度為 56%；Factory 將 Opus 5.5 中等強度設為預設。
- **三、不只看通過與否：** Box 以專家評分表追蹤 token、成本、時間與一致性（Opus 5.5 用量約為 Opus 5 的三分之一）；Deloitte 同時衡量漏報與誤報。
- **四、也要檢查評測本身：** Optiver 的奈秒時間戳浮點誤差案例；Rogo 淘汰所有模型都能通過的任務。

## 重要公告

- 無新模型或價格公告；附四點檢查清單：從真實工作出發、測試所有強度、量測多維指標、淘汰飽和任務。
