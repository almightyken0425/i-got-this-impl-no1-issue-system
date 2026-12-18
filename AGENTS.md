# IGotThis 工單系統實作規則

- 本 repo 是 Module Impl git
- 產品為 IGotThis
- module id 為 `no1_issue_system`
- 本 repo 承載伺服器與 web 實作

## 多層配對

- Product git 承載上游決策
- Spec git 仲裁資料與邏輯
- Design git 仲裁視覺與互動
- 本 repo 跟進兩側定案
- 依公司 `company-impact` 核對模組配對，來源為 `~/Doc/ai-company/company_control/data/products/products_registry.md`。

---

## 實作邊界

- 根目錄管理 npm workspaces。工單系統使用 Node.js 與 TypeScript，資料庫為 PostgreSQL，認證使用自帶帳密。
- 工作流程、變更歷史及篩選的實作與測試位置見[功能對照](implementation_evidence.md)。
- `packages/server/` 承載單體伺服器
- `packages/server/src/domain/` 保持純函式
- `packages/server/src/db/` 是資料庫邊界
- `packages/web/` 承載 React 前端
- `packages/web/src/theme/` 對齊 Design token
- 環境變數只由組裝邊界讀取
- 開發庫與測試庫不得共用

---

## 原生工作規則

- 任何改動先使用 `product-scope`
- 行為改動先核對 Spec
- UI 改動先核對 Design
- 功能與缺陷修正採測試先行
- Markdown 改動使用 `doc-markdown`
- 跨層 branch 名稱必須一致
- 配對 commit 的 subject 與 body 必須一致
- 完成前執行適用驗證
    - `npm test`
    - `npm run typecheck`
    - `npm run lint`
- 整合測試需要 `TEST_DATABASE_URL`
- 缺少測試資料庫時不得誤報全綠

---

## 相容與漂移控制

- `AGENTS.md` 是本目錄的規則真相
- `CLAUDE.md` 只保留 Claude Code 入口
- 產品規則不得複製回相容入口
- 漂移檢查確認相容入口只含導向規則

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
