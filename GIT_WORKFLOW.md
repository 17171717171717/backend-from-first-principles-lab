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