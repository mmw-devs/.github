# FFXIV 高难首杀竞速网站

FFXIV 高难副本世界首杀竞速数据聚合平台。追踪队伍进度、赛事新闻、转播信息——一切尽在实时排名表。

→ **[ffxiv-race-stats.pages.dev](https://ffxiv-race-stats.pages.dev)**

## 技术栈

Astro 7 + Vue 3 静态站点，Cloudflare Pages 部署。OKLCH token 系统 + CRT 终端风格设计。

## 双轨协作

| | 开发轨 | 运营轨 |
|---|--------|--------|
| **分支** | `feature/*`、`fix/*` | `content/*` |
| **变更** | `src/`、`schema/`、CI | `public/data.json` |
| **操作者** | 开发者 | PI Agent（代表运营人员） |
| **流程** | PR → Code Review → merge | PR → 预览确认 → merge |

运营人员通过飞书指挥 PI Agent 修改数据，开发者通过 Git 维护代码，CI 硬阻断跨轨文件变更。

## 本地开发

```bash
npm install
npm run dev      # Astro + HMR
npm run build    # 生产构建
```
