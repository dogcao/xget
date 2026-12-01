# 部署说明

本仓库是 [`xixu-me/xget`](https://github.com/xixu-me/xget) 的个人 fork（`dogcao/xget`），用于把 xget 自动部署到 Cloudflare Workers。

| 项 | 值 |
| --- | --- |
| 生产地址 | <https://xget.amazonian.work> |
| Worker 名称 | `xget` |
| Cloudflare 账号 | `b20d81c7cb6d3d302991e736eba0feb0` |
| Zone | `amazonian.work` |
| 部署方式 | GitHub Actions → `wrangler deploy`（无构建步骤） |
| 本地目录 | `C:\Users\jinge\Documents\xget` |
| 部署记录 | 见 [DEPLOY-LOG.md](DEPLOY-LOG.md) |

所有更新与部署操作都在本目录执行。

## 1. 已完成的配置

### GitHub Secrets

| 名称 | 说明 |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | 账户 API Token `xget-github-actions`（`cfat…b331`，ID `3a74414d9942ec079c8fda395f919702`） |
| `CLOUDFLARE_ACCOUNT_ID` | `b20d81c7cb6d3d302991e736eba0feb0` |

Token 权限只有两项，足够部署、不能改 DNS 或读日志：

- Account → Workers Scripts → Edit
- Account → Account Settings → Read

有效期到 2027-12-01。轮换：

```powershell
cf accounts tokens roll 3a74414d9942ec079c8fda395f919702
gh secret set CLOUDFLARE_API_TOKEN --repo dogcao/xget
```

### fork 专属补丁（重要）

上游 CI 在 push 到 `main` 时强制上传覆盖率到 Codecov（`fail_ci_if_error: true`）。fork 没有 `CODECOV_TOKEN`，上传会返回 `HTTP 400 Token required - not valid tokenless upload`，导致 CI 永远失败，而 `workers.yml` 要求 CI 成功才部署。

因此 `.github/workflows/ci.yml` 的 Codecov 步骤加了一行：

```yaml
      - name: Upload coverage to Codecov
        if: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
        continue-on-error: true      # fork 专属，勿删
        uses: codecov/codecov-action@v7
```

测试、Lint、类型检查仍然严格卡关，只是覆盖率上传失败不再判死。同步上游时如果这附近冲突，保留 `continue-on-error: true`。

### 已禁用的无关工作流

为了只保留「CI + 部署」链路，以下工作流在 fork 上已禁用（仍可随时在 Actions 页面重新启用）：

- Deploy to Netlify (`functions-ntl.yml`)
- Deploy to Vercel (`functions-vc.yml`)
- Build and Push Image (`image.yml`)
- Deploy to Cloudflare Pages (`pages-cf.yml`)
- Deploy to EdgeOne Pages (`pages-eo.yml`)
- Sync to Pages and Functions (`sync.yml`)

## 2. 日常更新（推荐）

在本目录执行：

```powershell
cd C:\Users\jinge\Documents\xget
gh repo sync dogcao/xget --branch main
gh run list --repo dogcao/xget --limit 5
```

流程：同步 = push 到 `main` → `CI`（Lint / Test / TypeCheck）→ 成功后 `Deploy to Cloudflare Workers` 自动 `wrangler deploy`。全程约 1–2 分钟。

观察进度：

```powershell
gh run watch --repo dogcao/xget
```

## 3. 手动触发部署

不等 CI，直接发版：

```powershell
gh workflow run "Deploy to Cloudflare Workers" --repo dogcao/xget --ref main
```

## 4. 本地部署（断网/应急）

```powershell
cd C:\Users\jinge\Documents\xget
npx wrangler login      # 只需一次
npx wrangler deploy
```

也可以临时借用 cf 的 OAuth 凭据（约 1 小时有效，cf 会自动刷新）：

```powershell
cf auth whoami > $null
$cfg = Get-Content "$env:APPDATA\xdg.config\cloudflare\config\default.json" -Raw | ConvertFrom-Json
$env:CLOUDFLARE_API_TOKEN = $cfg.oauth_token
$env:CLOUDFLARE_ACCOUNT_ID = "b20d81c7cb6d3d302991e736eba0feb0"
cd C:\Users\jinge\Documents\xget
npx wrangler deploy
```

## 5. 部署后验证

```powershell
# 版本与部署记录
cf workers versions list --worker xget
cf workers deployments list --worker xget

# 冒烟测试
curl.exe -sS -o NUL -w "HTTP %{http_code}`n" https://xget.amazonian.work/
curl.exe -sS -o NUL -w "HTTP %{http_code}`n" https://xget.amazonian.work/npm/lodash/latest
curl.exe -sS -o NUL -w "HTTP %{http_code}`n" https://xget.amazonian.work/gh/xixu-me/xget

# 确认流量打到新版本（日志里的 scriptVersion.id）
cf observability tail --worker xget
```

部署日志里的 `No targets deployed for xget` 是**正常**的：没有 workers.dev/路由这类新目标，版本本身已按 100% 发布。

## 6. 回滚

```powershell
cf workers versions list --worker xget
cf workers deployments create --worker xget --strategy percentage `
  --versions '[{"version_id":"<旧版本ID>","percentage":100}]'
```

或本地 `npx wrangler rollback`。回滚记录也要补进 [DEPLOY-LOG.md](DEPLOY-LOG.md)。

## 7. 注意事项

- `workers_dev` 保持 `false`（上游约定），服务只走自定义域 `xget.amazonian.work`
- 不要用 `cf deploy` 部署本项目：它要求 Build Output，而本仓库没有构建步骤、配置源是 `wrangler.toml`
- `backup/fork-custom-2026-04-19` 分支保存了同步前 fork 上的两个自定义提交，勿删
- 无共同祖先的强推会让 GitHub 算不出变更文件，带 `paths-ignore` 的 CI 会被跳过；正常快进同步不受影响
