# AGENTS.md

给 agent 看的指南。面向人的概述见 [README.md](README.md)。

## 仓库是什么

paperflow-org 组织的 `.github` 仓库。GitHub 在组织页面上显示 `profile/README.md`。没有应用代码。

## 约定

- `profile/README.md` 是组织主页,英文。根目录 `README.md` 只说明本仓库。
- 只链接公开仓库。主页里的每个说法都要能在被链接的仓库 README 或网站上查到。
- 改完主页后,用 `github-profile` skill(`newbe:pas-if` Kit,已在 `.hagicode/project.yaml` 的 `skillKits` 里声明)的 `scripts/check-local.sh profile` 检查本地引用和中英文结构。外链用 `gh api repos/<owner>/<repo>` 确认仓库存在且公开。
- 工作流形态是 `local-hub-source`:在 `main` 上提交,`git push origin main`(NAS),不要直接推送 `github`,不要强制推送。
- `.gitea/workflows/sync-main.yml` 每 30 分钟和每次推送 `main` 时把 GitHub 的 `main` 快进到 NAS 的 `main`。不要改成强制推送或镜像推送,否则会覆盖 GitHub 上只存在于那边的分支、标签和发布。
