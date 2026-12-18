# 工單功能的實作依據

以下列出可回查的程式與測試定義。執行結果須另附受測版本、資料庫環境和實際判定。

| 功能 | 實作位置 | 已有證據與界線 |
| --- | --- | --- |
| 狀態轉換 | [工作區路由](packages/server/src/api/routes/workspace.ts)呼叫 [changeIssueStatus](packages/server/src/domain/workflow/changeIssueStatus.ts) | [單元測試](packages/server/src/domain/workflow/changeIssueStatus.test.ts)涵蓋不合法轉換、非終止狀態及結案原因。其他路徑仍須逐一查證。 |
| 變更歷史 | [工單路由](packages/server/src/api/routes/issues.ts)與工作區路由呼叫 [recordFieldChange](packages/server/src/domain/changelog/recordFieldChange.ts) | [欄位回推測試](packages/server/src/domain/changelog/rebuildFieldStateAt.test.ts)涵蓋指定時點及前後邊界。個別寫入路徑仍須核對。 |
| 檢視篩選 | [條件型別](packages/server/src/domain/view/types.ts)限定 `equals`。[套用條件](packages/server/src/domain/view/applyViewFilter.ts)以 `every` 實現多條件 AND。 | [清單面板](packages/web/src/screens/ListScreen/ListScreen.tsx)讀寫目前檢視的設定。空條件不篩除工單。形態依賴欄位不足的排除分支未在此函式處理。 |
