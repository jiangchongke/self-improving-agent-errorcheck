# Learnings

Corrections, insights, and knowledge gaps captured during development.

**Categories**: correction | insight | knowledge_gap | best_practice

---

## [LRN-20260517-001] correction

**Logged**: 2026-05-17T06:53:00Z
**Priority**: high
**Status**: pending
**Area**: config

### Summary
Project must use pnpm instead of npm as package manager.

### Details
Initially used `npm install lodash` to install dependencies, which created `package-lock.json`. The project's mandatory rule is to use pnpm only. After npm installation, the system requires: "如果看到 pnpm-lock.yaml，后续所有依赖安装和脚本执行都必须使用 pnpm". This means once pnpm lock file is present (or the project mandates pnpm), all subsequent operations must use pnpm exclusively.

Key differences on Windows:
- PowerShell requires `;` to chain commands (not `&&`)
- PowerShell needs `Remove-Item -Recurse -Force` instead of `rmdir /s /q`
- Use `del` for files, but better to use `Remove-Item`

### Suggested Action
Before running any package manager commands, check if the project has any pnpm-related config or if the user has specified pnpm as the required package manager.

### Metadata
- Source: user_feedback
- Related Files: package.json
- Tags: pnpm, npm, package-manager, config

---
