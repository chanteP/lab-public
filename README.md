# lab-public

`lab` 的公开静态产物仓库，线上地址 <https://lab.neetproject.com/>。

- `dist/`：由私仓 `lab` 构建并同步的完整站点产物，纳入 Git，不在本仓库手工修改。
- `CNAME`：GitHub Pages 自定义域名配置，由 `lab` 根目录同步。
- `.github/workflows/pages.yml`：将 `dist/` 发布到 GitHub Pages。

## 更新站点

在 `../lab` 中构建并发布：

```bash
yarn build <page>

# 先提交 lab 源码
git add -A
git commit -m "更新页面"

# 同步产物，并 push lab 与 lab-public
yarn publish-site
```

`publish-site` 会完整替换本仓库的 `dist/`、同步 `CNAME`、自动创建产物提交，然后 push `lab` 与本仓库。如果 `lab` 有未提交源码，发布会中止。

本仓库只接收可公开的静态产物。不要在 `dist/`、`CNAME`、提交信息或其他公开文件中写入敏感数据，也不要同步 `lab` 源码。

首次启用时，在 GitHub 仓库的 **Settings → Pages** 中将 Source 设为 **GitHub Actions**，再按需要配置自定义域名。

## Changelog

- 2026-12-03：从 `lab/docs/` 迁入初始静态产物，建立 `dist/` 发布结构、GitHub Pages Actions 工作流和双仓库推送流程。
