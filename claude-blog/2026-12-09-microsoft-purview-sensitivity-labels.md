---
title: "Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)"
tags: [enterprise, security, microsoft, compliance, purview, product-update]
createdAt: 2026-12-09
lastModified: 2026-12-09
---

## 文章資訊

**網址：** https://claude.com/resources/articles/microsoft-purview-sensitivity-labels
**發布日期：** 2026-12-09
**分類：** 產品更新

## 重點摘要

1. **標籤封鎖功能（正式推出 GA）**：Enterprise 擁有者可在組織設定中連接 Microsoft Entra 租戶，選擇封鎖特定 Microsoft Purview 敏感度標籤，適用於 Microsoft 365 連接器及 Excel、PowerPoint、Word、Outlook 的 Claude 附加元件。

2. **推論鉤子檔案檢查（beta）**：組織可根據敏感度標籤或內容，允許或拒絕附加到對話與專案的檔案。被拒絕的檔案不會儲存，也不會傳送給 Claude；現有推論鉤子客戶預設關閉此功能。

3. **合規 API 中的標籤資訊（beta）**：活動記錄（Activity Feed）的上傳事件可包含 Word、Excel、PowerPoint 及 PDF 檔案的敏感度標籤 ID，供 SIEM 工具讀取。

4. **安全中心（正式推出 GA）**：Claude Enterprise 客戶可對照 Anthropic 建議的最佳設定進行比較，記錄 Claude 無法自動驗證的控制項，並下載 PDF 報告；支援自訂角色（如安全稽核員）在不需 Owner 權限的情況下查看安全中心。

5. **連接器可視性（beta）**：管理員可透過 Admin API 與 Compliance API 查看每個連接器的設定及建立/更新者，HIPAA 合規組織除外。

## 重要公告

- **新功能：Microsoft Purview 敏感度標籤整合**，強化企業資料安全與合規能力
- **安全中心正式上線**，提供設定最佳化建議與 PDF 合規報告下載
- 多項功能目前處於 beta 測試階段，包括推論鉤子檔案檢查、合規 API 標籤支援及連接器可視性
