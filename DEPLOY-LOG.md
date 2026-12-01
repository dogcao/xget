# 部署日志

记录每次部署：时间（UTC）、版本、触发方式、结果。最新在上。

| 时间 (UTC) | Worker 版本 | 触发方式 | 结果 | 备注 |
| --- | --- | --- | --- | --- |
| 2026-12-01 13:27:17 | v6 `58bedb19` | push → CI → Deploy（全自动） | ✅ 成功 | CI `46656301068`；Deploy `46656433850`；部署 `a34cb14d`。验证首条自动化链路 |
| 2026-12-01 13:13:04 | v5 `26ee9721` | `gh workflow run` 手动 | ✅ 成功 | Deploy run `46653972156`；部署 `db387c22`；首次由 GitHub Actions + API Token 完成 |
| 2026-12-01 12:55:39 | v4 `bb323cea` | 本地 `npx wrangler deploy` | ✅ 成功 | 部署 `bdf43c3c`；从上游 `1ce9645`（2026-11-05）更新，跨越 199 个提交 |
| 2026-04-19 02:36:27 | v3 `fde3eb0a` | 本地 wrangler（历史） | ✅ 成功 | 部署 `7178864e`；本次改造前的线上版本 |

## 变更与事件

| 时间 (UTC) | 事件 |
| --- | --- |
| 2026-12-01 13:29 | 部署文档与日志入库（提交 `df985d8`）；禁用 6 个无关工作流（Netlify/Vercel/Image/Pages/EdgeOne/Sync） |
| 2026-12-01 13:27 | 首次全自动部署成功（v6），push → CI → Deploy 链路验证通过 |
| 2026-12-01 13:26 | 给 fork 的 CI 加 `continue-on-error`（提交 `cca4cee`）。此前 Codecov 无 token 导致 CI 恒失败，自动部署从未生效 |
| 2026-12-01 13:15 | 尝试 push 验证；CI `46654509894` 因 Codecov `400 Token required` 失败，定位根因 |
| 2026-12-01 13:12 | fork `main` 从 `d3e601b`（2026-04 自定义提交）强制同步到上游 `1ce9645`；原提交备份到 `backup/fork-custom-2026-04-19` |
| 2026-12-01 13:10 | 创建 API Token `xget-github-actions` 并写入 GitHub Secrets |
| 2026-12-01 13:01 | 安装 gh CLI、登录 `dogcao`、配置 ed25519 SSH 密钥 |

## 回滚记录

（暂无）
