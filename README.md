# 小红书股票情绪研报

纯静态 HTML 站点，包含三份报告：

- `reports/reverse-indicator.html`：小红书散户被套反指报告
- `reports/earning-crowding.html`：小红书挣钱效应拥挤度报告
- `reports/x-timeline-us-stocks.html`：X 时间线美股与宏观赔率报告

## Vercel 部署

在 Vercel 导入该 GitHub 仓库即可：

- Framework Preset: Other
- Build Command: 留空
- Output Directory: 留空或 `.`

也可以用 Vercel CLI：

```bash
npx vercel --prod
```
