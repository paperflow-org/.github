# AGENTS.md

给 agent 看的指南。面向人的概述见 [README.md](README.md)。

## 仓库是什么

paperflow-org 组织的 `.github` 仓库。GitHub 在组织页面上显示 `profile/README.md`。没有应用代码。

## 约定

- `profile/README.md` 是组织主页,英文。根目录 `README.md` 只说明本仓库。
- 只链接公开仓库。主页里的每个说法都要能在被链接的仓库 README 或网站上查到。
- 改完主页后用 `github-profile` skill(`.hagicode/project.yaml` 里声明的 Kit)的脚本检查链接。
- 工作流形态是 `local-hub-source`:在 `main` 上提交,`git push origin main`(NAS),不要直接推送 `github`,不要强制推送。
