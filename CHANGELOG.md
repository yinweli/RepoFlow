# Changelog

版號格式為 `vYYYY.MM.DD.N`：發布的年、月、日，加上當天第幾次發布。

## v2026.12.23.1 — 2026-12-23

- 新增 `agents/openai.yaml`，供 Codex 介面顯示名稱、簡短說明與預設提示。
- `description` 加入排除條件：不負責撰寫要提交的程式、文件或規格。
- 版號改為日期式 `vYYYY.MM.DD.N`；原 `v0.1.0` 改記為 `v2026.11.13.1`。
- README 的「與其他 Skill 的分工」改列五個 Skill，移除不存在的 CodeReview；刪除過時的壓縮檔說明。
- README 的「與其他 Skill 的分工」加入 GameCraft。

- 新增 `Refactor`（不改變外部行為的結構調整）與 `Test`（只改測試）兩種 Type；`Feature` 不再涵蓋重構與測試。混合變更以主要目的決定 Type，並列出 `Docs`、`Feat`、`Chore`、`Style`、`UI` 等常見錯誤寫法。
- 分支命名為 `<Type 前綴>/<英文主題>`，前綴與 Commit Type 對應。
- Commit 第一行的說明控制在約 50 字，細節寫在內文。
- PR 標題沿用 `Type | 說明`；merge commit 標題設為「PR 標題 (#編號)」。
- 同意合併 PR 即包含刪除該 PR 的分支，消除與「刪除分支須同意」的矛盾。
- 新增發布模型 A／B／C 與 `references/release-flow.md`：發布指標 `main`／`preview`、穩定分支 `qa/<YYYYMMDD>`、修正先進主幹再以 `cherry-pick -x` 經 `pick/*` PR 挑入、日期式版號 `vYYYY.MM.DD.N` 在第一次對外交付時產生；預設 AI 不移動發布指標、不推送 tag。

- 新增預設分支流程：從最新 `origin/<主幹>` 開功能分支、不疊分支、保持線性、合併前檢查無 merge commit、以 merge commit 合併、合併後清理並 `git fetch --prune`；沒有 CI 的儲存庫改用專案指定的驗證。
- 新增預設授權：開始工作即可在自己的功能分支 commit、push、開 PR，並 rebase 後以 `--force-with-lease` 推送；合併、改寫主幹與刪除分支仍須同意。專案規範可覆寫上述預設。

- `Tool` 類型涵蓋開發流程設定（CI、任務執行器、`CLAUDE.md` 等 AI 指示檔）；只使用已定義的類型，不自創。
- 合併後清理分支時，若專案要求只剩主幹與目前分支但仍有其他分支，先列出並詢問使用者。
- 定義各 Commit Type 的用途；重構、測試、相依套件升級歸類為 `Feature`。
- Commit 訊息允許多行內文，並保留 `Co-Authored-By`。
- `git fetch` 等唯讀指令不需授權；區分「提交」與「準備／草擬」Commit。
- 減少每次使用的工具呼叫：合併狀態檢查、不重跑已完成的驗證、依任務大小調整回報。
- 移除參考文件中與 `SKILL.md` 重複的規則。
- README 的「維護」新增規則：每個 PR 直接在 CHANGELOG 寫入新版號，不使用 Unreleased。

## v2026.11.13.1 — 2026-11-13

- 建立通用 Git／Commit／PR Skill：`repo-flow`。
- 整合 Git 安全授權、工作樹保護與 `Type | 說明` Commit 格式。
- 納入使用者的「前一分支合併完成後，下一分支 Rebase 到最新整合主幹再合併」流程。
- 將多分支依序整合的詳細程序拆至按需載入的 `references/sequential-rebase.md`。
- 處理 Rebase 改寫歷史、遠端 `--force-with-lease`、PR／CI 與分支保護的風險。
- 提供繁體中文 README 與安裝說明。
