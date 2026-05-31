# XHS Stock Sentiment Reports

Pure static HTML site with English as the default index language and a Chinese toggle.

The site includes three reports:

- `reports/en/reverse-indicator.html`: XHS retail bagholder contrarian signal
- `reports/en/earning-crowding.html`: XHS profit-effect crowding report
- `reports/en/x-timeline-us-stocks.html`: X timeline U.S. stocks and macro odds report

中文原版仍保留：

- `reports/reverse-indicator.html`：小红书散户被套反指报告
- `reports/earning-crowding.html`：小红书挣钱效应拥挤度报告
- `reports/x-timeline-us-stocks.html`：X 时间线美股与宏观赔率报告

## Vercel Deployment

Import this GitHub repository into Vercel:

- Framework Preset: Other
- Build Command: leave empty
- Output Directory: leave empty or use `.`

Or use Vercel CLI:

```bash
npx vercel --prod
```
