---
title: "Keep agents working while they wait for tools"
tags: [agents, api, tool-use, async, managed-agents, product-update]
createdAt: 2026-12-09
lastModified: 2026-12-09
---

## 文章資訊

**網址：** https://claude.com/resources/articles/async-tools
**發布日期：** 2026-12-09
**分類：** 產品更新

## 重點摘要

1. **非同步工具（Async Tools）正式上線**：在 Messages API 中正式推出（GA），並在 Claude Managed Agents 中進入公開測試（beta）。允許 Claude 在等待工具回傳結果的同時繼續執行其他任務。

2. **解決等待問題**：過去 Claude 必須等待每個工具呼叫完成才能繼續。有了非同步工具，應用程式可告知 Claude 結果稍後傳回，Claude 在等待期間可處理其他工作。

3. **實際應用場景**：例如在執行需要 20 分鐘的測試套件時，Claude 同步撰寫發佈說明；測試完成後才接收結果並處理失敗案例。適合測試執行、大型資料集分析、多文件搜尋等耗時工作。

4. **相容現有工具定義**：開發者無需修改現有工具定義，可在每次呼叫時選擇是否延遲傳回結果。

5. **Managed Agents 整合**：在 Managed Agents 中啟用後，Claude 與其子代理在工具執行期間仍可保持運作並回應使用者訊息。

## 重要公告

- **新功能：Async Tools（非同步工具）正式發布**
- **模型需求**：需使用 Claude Opus 4.8 或更新版本
- **支援平台**：
  - **完整支援**（Messages API + Managed Agents）：Claude Platform、AWS 上的 Claude Platform、Anthropic 管理的 Google Cloud Claude 模型
  - **僅支援 Messages API**：Amazon Bedrock、Google 管理的 Google Cloud Claude 模型、Microsoft Foundry
- **文件連結**：platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
