---
title: "Giving defenders the advantage in the AI transition"
tags: ["cybersecurity", "Claude Mythos", "enterprise", "AI safety", "defense"]
createdAt: "2026-12-11"
lastModified: "2026-12-12"
---

# Giving defenders the advantage in the AI transition

**文章網址：** https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

**作者：** Michael Moore，Anthropic 網路安全主管
**發布日期：** 2026-12-11
**分類：** 最佳實踐 | **產品：** Claude Enterprise | **閱讀時間：** 13 分鐘

---

## 重點摘要

1. **AI 加速攻防雙方，但防禦者仍有優勢**：AI 同時強化了攻擊者與防禦者的能力，防禦者的優勢在於熟知自身系統，並能在攻擊者利用漏洞之前，透過 AI 主動找出並修補安全缺口。

2. **Claude Mythos Preview 展現強大的漏洞挖掘能力**：在預發布測試中，Mythos Preview 成功在所有主流作業系統和瀏覽器中發現並利用零日漏洞；在 Firefox JavaScript 引擎測試中，其漏洞利用成功率高達 72.4%，遠超 Claude Opus 4.6 的不到 1%。由於能力太強，Anthropic 透過 Project Glasswing 限制存取，優先讓防禦者搶先部署。

3. **六大防禦建議**：文章提出具體的防禦步驟，包括：縮減網路曝露面（盤點並下線不必要的公開系統）、加快修補速度（關鍵漏洞須在 24 小時內修補）、要求防網路釣魚的認證方式（如 Passkey）、削減第三方應用程式的常設存取權限、在所有端點部署 EDR，以及建立充足的日誌供 AI 代理程式分析。

4. **長期展望利於防禦**：Anthropic 預測未來 AI 將有利於防禦方，AI 代理程式可在程式碼上線前進行紅隊演練，並即時回應攻擊；正式驗證（Formal Verification）也被視為消除整類漏洞的可能路徑。

5. **實際應用案例**：資安公司 eSentire 的 AI 代理程式在 12 個月內執行了超過 12 萬次調查，平均每次僅需 6 分鐘，重大發現由資深分析師審查，大幅提升調查效率。

---

## 重要公告

- **Claude Mythos Preview（Project Glasswing）**：具備高階網路攻防能力的新模型，透過 Project Glasswing 計畫限制存取，優先開放給防禦者使用。
- **網路驗證計畫（Cyber Verification Program）**：資安專業人員可申請「Defense Access」，以獲得更少限制、更多存取權限的高能力網路安全模型。
- **Claude Security plugin for Claude Code**：新增攻擊面分析（Attack-Surface Analysis）技能。
- **Claude Fable 5**：已於今年夏天發布，內建安全防護機制，能阻擋大多數攻擊性的網路操作請求。
- 本文為系列文章的第一篇，後續將持續探討 AI 在網路防禦上的應用。
