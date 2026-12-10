# 🏔️ Colorado Startups Website Wiki

```mermaid
flowchart LR
  H["5 Public Hubs\nevents · resources · credits\nstartups · investors"] --> S["Colorado-Startups/website\nAstro + Single Worker"]
  S --> WEB["780+ Static Pages\n/event-calendar/ · /ecosystem-canvas/\n/perks/ · /leaderboard/ · /investors/"]
  S --> MCP["6 MCP Endpoints\n/mcp + 5 Named Keepers\nSEP-2127 + AI Catalog v0.9"]
  S --> GEO["GEO + SEO\nMarkdown for Agents · /llms.txt\n/llms-full.txt · JSON-LD"]
  classDef hub fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef core fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef ai fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class H hub
  class S,WEB core
  class MCP,GEO ai
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Live host | `https://coloradostartups.org` |
| Static surface | `780+` HTML pages + `8` CC-BY-4.0 `/data/*.json` feeds |
| MCP surface | `/mcp` umbrella + `5` named keepers (`/mcp/{eventus,resourcus,perkus,ascendus,venturus}`) |
| Discovery | `/.well-known/ai-catalog.json` (`0.9`) + `/mcp/*/server-card` (SEP-2127) |
| Edge AI | Cloudflare Markdown for Agents (`Content-Signal: search=yes, ai-input=yes, ai-train=yes`) |
| Latest release | `PR #204` merged (`d8973c59`), live Worker `coloradostartups-site` (`40f2e093`) |
| Infrastructure spend | `$0` extra cloud cost |

## 🔌 Named MCP Keepers

| Keeper | Endpoint | Repo | Core Scope |
| --- | --- | --- | --- |
| Eventus | `/mcp/eventus` | `Colorado-Startups/events` | Startup events & 3-calendar ICS subscribe links |
| Resourcus | `/mcp/resourcus` | `Colorado-Startups/resources` | 10-category Startup Resources & founder paths |
| Perkus | `/mcp/perkus` | `Colorado-Startups/startup-credits` | Startup credits, perks & trap checks |
| Ascendus | `/mcp/ascendus` | `Colorado-Startups/startup-leaderboard` | Colorado startup profiles & Fan Favorites |
| Venturus | `/mcp/venturus` | `Colorado-Startups/investor-leaderboard` | Colorado investors & Fan Favorites |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [README](https://github.com/Colorado-Startups/website#readme) |
| Contribute | [CONTRIBUTING](https://github.com/Colorado-Startups/website/blob/main/CONTRIBUTING.md) |
| Support & ideas | [SUPPORT](https://github.com/Colorado-Startups/website/blob/main/SUPPORT.md) |
| Quality & Speed | [Quality, Speed and Consumption](https://colorado-startups.github.io/website/) |
| Process maps | [Process maps](https://colorado-startups.github.io/website/process.html) |

## 🎯 Project Board & Open Trackers

| Item | Link |
| --- | --- |
| Project board `#13` | https://github.com/orgs/Colorado-Startups/projects/13 |
| Closed this lane | `#203`, `#205`, `#206`, `#207`, `#208`, `#214`, `#215` (`PR #204`) |
| Open trackers | `#209` (`feat/six-places` handoff) · `#210` (future live IndexNow) · [All issues](https://github.com/Colorado-Startups/website/issues) |
