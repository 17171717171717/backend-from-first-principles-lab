# GitHub 個人模擬協作流程（Feature Branch Workflow）

本 Repo 已對 `main` 分支開啟保護規則，禁止直接 `push` 到 `main`，所有改動一律透過 PR 合併。

## 🔁 每章節標準 7 步驟

### 1. 開 Issue（領任務）
- 在 GitHub **Issues → New issue** 建立該章節任務，記下編號（例如 `#2`）。

### 2. 同步 `main` 並開新分支
```powershell
git checkout main
git pull origin main
git checkout -b feat/ch02-js-fundamentals
```

### 3. 本機開發與 Commit
```powershell
git status
git add .
git commit -m "feat(ch02): add javascript fundamentals exercises"
```

常用 Commit 前綴（Conventional Commits）：

feat: 新增功能或章節實作

fix: 修正 Bug 或錯誤

docs: 僅修改文件、筆記、README

chore: 環境設定、雜項調整

### 4. 推上遠端分支
```
git push -u origin feat/ch02-js-fundamentals
```

### 5. 發起 Pull Request (PR)
到 GitHub 點擊 Compare & pull request（確認方向為 main <- feat/...）。

在 PR 內文加上 Closes #編號（合併時會自動關閉對應 Issue）。

### 6. Self-Review 並合併
點進 Files changed 逐行檢查 Diff（若有問題，本機修改後再 commit + push 即可更新 PR）。

確認無誤後點 Squash and merge → 合併完點 Delete branch 刪除遠端分支。

### 7. 清理本機分支
```powerShell
git checkout main
git pull origin main
git branch -d feat/ch02-js-fundamentals
```