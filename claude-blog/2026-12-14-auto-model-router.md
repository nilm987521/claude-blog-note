---
title: "Introducing a model router for Claude Enterprise"
tags: ["Claude Enterprise", "模型路由", "Auto", "新功能", "企業"]
createdAt: "2026-12-14"
lastModified: "2026-12-15"
---

# Introducing a model router for Claude Enterprise

**文章網址：** https://claude.com/resources/articles/auto-model-router

**發布日期：** 2026-12-14
**分類：** 新功能 | **產品：** Claude Enterprise

---

## 重點摘要

1. **推出 Auto 模型路由器（Beta）**：Claude Enterprise 推出 Auto 功能，可自動根據對話內容選擇最適合的模型（Haiku 5.5、Sonnet 5.5 或 Opus 5.5）和推理力度，無需使用者手動切換模型。

2. **智慧分派邏輯**：Haiku 處理簡短的簡單任務；Sonnet 負責日常工作如起草文件和更新紀錄；Opus 則承接多步驟或高風險任務，如資料分析和策略規劃。

3. **成本中性設計**：路由器本身不收取額外費用，依所選模型以標準費率計費。Anthropic 測試結果顯示 Auto 模式整體成本大致持平，但原本偏好使用小型模型的組織可能略有增加。

4. **維持提示快取一致性**：選定模型通常保持整個對話不變，以保留提示快取；若中途切換模型，需重新處理整段對話，成本較高。

5. **管理員可見性強化**：新增 Analytics 頁面，顯示 Auto 使用情況、各模型分配比例，以及啟用前後的用量與費用變化。

---

## 重要公告

- **Auto 模型路由器（Beta）**：Claude Enterprise 新功能，管理員可針對整個組織或特定自訂角色啟用，屬選擇性加入（opt-in）。
- **限制條件**：不適用於 Efficient 模式的成員、採用零資料保留、HIPAA 就緒配置或客戶自管加密金鑰的組織；亦不影響 Fable 等其他模型的限制。
