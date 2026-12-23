# RepoFlow

**RepoFlow** 是面向 Claude Code 與 Codex 的通用 Git／Commit／PR 工作流程 Skill。其核心是**保護工作樹、逐項授權、單一目的 Commit、依最新主幹安全整合功能分支**。

## 核心能力

- 操作前檢查工作樹、目標分支及專案規範，避免覆蓋無關變更。
- Commit 訊息第一行使用 `Type | 說明` 格式，說明控制在約 50 字，細節寫在多行內文，並保留 `Co-Authored-By`。預設 Type 與分支前綴：

  | Type | 分支前綴 | 用途 |
  | --- | --- | --- |
  | `Feature` | `feature/` | 新功能、行為變更、相依套件升級 |
  | `Fix` | `fix/` | 修正錯誤 |
  | `Refactor` | `refactor/` | 不改變外部行為的程式結構調整，例如拆檔、改名、搬移、刪除無用程式 |
  | `Test` | `test/` | 只改測試，例如單元測試、E2E 腳本、測試資料，不動產品程式碼 |
  | `Design` | `design/` | 設計文件 |
  | `Doc` | `doc/` | 其他文件（README、說明、筆記） |
  | `Sheet` | `sheet/` | 表格文件，例如遊戲技能表、升級表 |
  | `Tool` | `tool/` | 工具腳本、專案專屬的小工具，以及 CI、任務執行器、`CLAUDE.md` 等開發流程設定 |

  混合多種變更時以主要目的決定 Type；不使用 `Docs`、`Feat`、`Chore`、`Style`、`UI` 等未定義的寫法。
- 分支命名為 `<前綴>/<英文主題>`，例如 `feature/order-query`；PR 標題沿用 `Type | 說明`，合併時把 merge commit 的標題設為「PR 標題 (#編號)」，`git log --first-parent` 即可當作變更清單。
- `status`、`diff`、`log`、`fetch` 等唯讀指令可直接執行；說「commit／提交」才會真的 Commit，說「準備／整理」只列出檔案與訊息草稿。
- 預設分支流程：每批工作從最新的 `origin/<主幹>` 開功能分支、不疊分支、保持線性，經 PR 以 merge commit 合併，合併後清理分支並 `git fetch --prune`。主幹名稱依專案而定，不強制叫 `dev`；專案另有規範時以專案為準。
- 預設授權：開始一項工作，即可在該工作的功能分支上 commit、push、開 PR，並把自己尚未合併的分支 rebase 到 `origin/<主幹>` 後以 `--force-with-lease` 推送；合併 PR、改寫主幹與刪除分支仍須使用者同意。同意合併某個 PR，即包含合併後刪除該 PR 的分支。
- 發布模型：專案在自己的 Git 規範宣告採用哪一種，未宣告時視為模型 A。詳見[發布模型](#發布模型)。
- 多個功能分支依序合併時，**每合併一個分支，下一個分支先 Rebase 到最新主幹，再重新驗證與合併**。
- 明確區分「載入 Skill」、「檢查 Git 狀態」與「授權修改歷史／遠端」。

## 你指定的整合習慣

以 `dev` 為主幹，A、B、C 都從原本的 `dev` 建立，合併順序為 A → B → C：

```text
dev <- A
git rebase B onto latest dev (包含 A)
dev <- B
git rebase C onto latest dev (包含 A、B)
dev <- C
```

每次 Rebase 後都需要重新檢查差異、解決衝突、執行必要驗證，並確保 PR／CI 符合儲存庫規範。完整細節見 [`sequential-rebase.md`](skills/repo-flow/references/sequential-rebase.md)。這是 **Rebase-before-merge 的分支整合方式**，不是要求所有合併都使用 Git 的 rebase merge 方法。

### 特別注意

Rebase 會重寫 Commit ID。若分支已經 Push，更新遠端需要 `git push --force-with-lease`；**預設授權只涵蓋自己建立、尚未合併的功能分支**，不會強制推送別人的分支或主幹，也絕不使用單純的 `--force`。RepoFlow 不會擅自合併、刪除分支或繞過 GitHub 的保護規則。

## 發布模型

| 模型 | 分支 | 適用 |
| --- | --- | --- |
| A. 只有主幹 | `dev` | 沒有發布需求的專案，例如只有設計文件 |
| B. 主幹 + 發布指標 | `dev`、`main` | 持續交付的服務；緊急修正時才臨時開穩定分支 |
| C. 主幹 + 穩定分支 + 發布指標 | `dev`、`qa/<YYYYMMDD>`、`preview`、`main` | 有 QA 週期或上架送審的遊戲 |

- **發布指標**（`main` 上線、`preview` 送審）只指向某個 commit，不開發、不接受 PR，由使用者移動。
- **穩定分支** `qa/<YYYYMMDD>` 以切出日期命名，只接受修正：修正先經 PR 合併進 `dev`，再從穩定分支開 `pick/<主題>`，以 `git cherry-pick -x` 挑入後開 PR 合併。穩定分支不合併回 `dev`，上線並打 tag 後刪除。
- **版號**採日期式 `vYYYY.MM.DD.N`（發布日當天第幾次，從 1 起算），在第一次對外交付時產生並打 tag：模型 C 在送審時，模型 B 在發布時。沒有 tag 的建置以「commit 日期-commit 前 7 碼」標示。
- **預設 AI 不移動 `main`／`preview`、不建立或推送版號 tag、不觸發正式部署**，只列出指令請使用者執行；建立穩定分支、合併到穩定分支、刪除穩定分支須使用者同意。

完整步驟與權限表見 [`release-flow.md`](skills/repo-flow/references/release-flow.md)。專案宣告範例：

```markdown
### 發布模型
* 模型 B：主幹 `dev`，發布指標 `main`，版號 `vYYYY.MM.DD.N`。
* 發布由開發者執行 `task release`；AI 不得推送 `main` 或 tag。
```

## Repository 結構

```text
RepoFlow/
├── README.md
├── CHANGELOG.md
└── skills/
    └── repo-flow/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── release-flow.md
            └── sequential-rebase.md
```

一般 Git 任務只需讀取主要 `SKILL.md`；涉及多分支依序整合，或模型 B、C 的發布與穩定分支時，才讀取對應的參考文件，減少不必要的 Token 使用。`agents/openai.yaml` 提供 Codex 介面使用的顯示名稱、簡短說明與預設提示。

## 安裝

將 `skills/repo-flow/` **整個資料夾（含 `references/`）**複製到使用工具的 Skill 目錄：

| 工具 | 個人 Skill 目錄 | 專案 Skill 目錄 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

安裝後應能找到 `~/.claude/skills/repo-flow/SKILL.md` 或 `~/.agents/skills/repo-flow/SKILL.md`。實際路徑依所使用工具的版本為準。

## 使用範例

- 「依 `Feature | 新增訂單查詢` 的格式準備 Commit，先列出將納入的檔案。」
- 「請依 A、B、C 順序合併回 dev，每次合併前都先 Rebase 到最新 dev 並完成驗證。」
- 「檢查目前分支能不能合併成 PR，先不要 Push 或 Merge。」
- 「把 dev 上的 fix/login-timeout 挑到 qa/20261210。」

## 與其他 Skill 的分工

- **GameCraft：** 提供遊戲設計原則，用來提出與審查玩法、系統設計。
- **SpecKeeper：** 建立與維護設計規格，管理定案狀態、權威來源與待決事項。
- **DocCraft：** 撰寫與改寫給人或 AI 代理讀的文件。
- **CodeCraft：** 依確認的規格實作程式，並執行相關驗證。
- **GameVerify：** 以情境試算與對照測試驗證遊戲規則與實作，回報反例與規則缺口。
- **RepoFlow：** 負責 Git 工作樹、Commit、分支、PR 與合併程序。

每個 Skill 都可以獨立安裝，不強制依賴其他 Skill。專案有更明確的規範時，以專案規範為準。

## 維護

- 版本紀錄見 [CHANGELOG.md](CHANGELOG.md)；尚未在 Claude Code 與 Codex 中實際功能測試。
- 每個 PR 直接在 CHANGELOG 寫入新版號，不使用 Unreleased。
- 建議測試：單一 Commit、已修改工作樹、多分支 A→B→C Rebase、PR 檢查失敗、Rebase 衝突、遠端分支需 force-with-lease、未授權禁止 Git 高影響操作。
- 未加入 `LICENSE`，公開授權方式由 Repository 擁有人決定。
