# 🏔️ Colorado Startups Website Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  HUB["10 Surfaces x 8 Live Sites (80/80)"] --> SITE["Colorado-Startups/website<br/>Astro + 7 Regional Workers (main 2d16c8f)"]
  SITE --> WEB["Static Site + Open Data (CC0 1.0)<br/>/leaderboards/ (5 dual-pillar boards, Karma N >= 5) · /resources/ (128/559 Pins) · /events/ (56/67 Pins) · /map/ (311 Pins)"]
  SITE --> VOL["30 Unified Volunteer Seats<br/>4 Free Courses · 8 hr 2 min · $0 · 0 mailto Seats"]
  SITE --> MCP["MCP + 8-Site Search<br/>/mcp + /mcp/leaderbeard (6 tools) + Pagefind"]
  SITE --> GEO["3D Command HUD + Webseidon Copy Engine<br/>@cs/webseidon (v1.0.0) · DEM 3D Buildings · Core/Nearby Loops"]
```

[![Map of Colorado with seven regions under 100 sq mi](https://coloradostartups.org/maps/colorado.svg?v=7-regions)](https://coloradostartups.org/regions/)

## 📊 KPIs & Architecture

| Metric | State |
| --- | --- |
| Live network | [`coloradostartups.org`](https://coloradostartups.org) + `7` regional `.co` Workers (`80/80` `sites:check` contract surfaces passing, `$0` extra spend) |
| Live data (`CC0 1.0`) | `115` Startups (`73` pins) · `42` Investors (`29` pins) · `14` Sponsors (`13` pins) · `14` Mentors (`12` pins) · `5` Contributors (`27` repos) · `559` active Resources (`128` pins, `18` FC anchors) across all `7` sites · `67` Events (`56` pins) -> **`311` total street pins** (`/data/*.json`) |
| 3D Map & Copy Engine | `@colorado-startups/webseidon@1.0.0` (`ws-buildings-3d`, RTS/Civ Command HUD `Strategic`/`3D Iso`/`Street`, Core/Nearby road-loop guide) + 8-site Pagefind search + `tightenCopy` / HTML5-safe `auditHtmlCopy` |
| Volunteer track | Option `1` (`4` free courses, `8 hr 2 min`, `$0`, `30/30` seats unified on `/get-involved/apply/`) |
| Seven regions | `< 100 sq mi` each (`MAX_AREA_SQ_MI = 100`, `0.91x` to `1.03x` Silicon Valley; `Therma Caldera` renamed from `Therma Mesa` and `Helios Mesa` added per Decision 140) |
| MCP & AI surface | `/mcp` umbrella + `6`-tool `/mcp/leaderbeard` (incl. `contributor_leaderboard`) + `9` keepers · `ai-catalog.json` · `server-card` (`SEP-2127`) |
| Zone hardening | `TLS 1.2` minimum on `coloradostartups.org` (`TLS 1.1` refused), `HSTS` `1` year `includeSubDomains` via Worker, Cloudflare `security.txt` active (expires `2027-11-30`) |
| Latest PRs | [`#371`](https://github.com/Colorado-Startups/website/pull/371) (`2d16c8f`, align Startup & Investor nominations to past-year submissions + link `Colorado-Startups/contributor-leaderboard` & Board `#52`; private runbooks synced in `website-private#940`) · [`#373`](https://github.com/Colorado-Startups/website/pull/373) (`d13cfc1`, sunlit panoramic hero & single-CTA cleanup) · [`#370`](https://github.com/Colorado-Startups/website/pull/370) (`d13095c`, Wave 3 follow-ups) · [`#368`](https://github.com/Colorado-Startups/website/pull/368) (`d2d55c6`, `11` Rive scenes, `10` LTX clips & lazy Rive runtime) · [`#367`](https://github.com/Colorado-Startups/website/pull/367) (`766989b`, Sunlit Olympus light-theme primitives & header/footer upgrade) · [`#365`](https://github.com/Colorado-Startups/website/pull/365) (`55e85c0`, unify website agent instructions & rules) · [`#366`](https://github.com/Colorado-Startups/website/pull/366) (`7767c29`, refreshed `80/80` live `observations.json` + synced eight-site `sites/README.md`) · [`#363`](https://github.com/Colorado-Startups/website/pull/363) (`7551985`, simplify copy rules to 4 hygiene checks) · [`#364`](https://github.com/Colorado-Startups/website/pull/364) (`040eb78`, full `coloradostartups.org` parity across all `7` regional `.co` sites, `80/80` live) · [`#362`](https://github.com/Colorado-Startups/website/pull/362) (`fbec672`, automated Slack onboarding `/join/slack/` + Resend single opt-in `/newsletter/`, live: `email.coloradostartups.org` verified, secrets in prod & staging, D1 migrations applied) · [`#361`](https://github.com/Colorado-Startups/website/pull/361) (`d2f858e`, separate Search from Connect your AI and remove Claude-only link) · [`#360`](https://github.com/Colorado-Startups/website/pull/360) (`1030866`, sitewide Colympus app & Founders Guild copy alignment) · [`#359`](https://github.com/Colorado-Startups/website/pull/359) (`306b3d6`, 5-slot centered header nav, flat desktop Search/Region Pin utilities with `8px` spacing, `404.astro` Colympus recovery link) · [`#358`](https://github.com/Colorado-Startups/website/pull/358) (`c060df1`, Colympus character quest guide banners across all 10 main hub pages, shared `Resources / Perks / Guides` top switcher + `$2.4M+` perks highlight on `/ecosystem-canvas/`, closed `#352` and `#353`) · [`#357`](https://github.com/Colorado-Startups/website/pull/357) (`cbf89b9`, README `/leaderboards/` row & keepers diagram sync) · [`#356`](https://github.com/Colorado-Startups/website/pull/356) (`b7a71ee`, Unified `/leaderboards/` hub, progressive live World Impact Karma sorting `N >= 5` on Startups/Investors/Sponsors/Mentors, 7-metric Region Games with opt-in `data/contributor-leaderboard/regions.yaml`) · [`#355`](https://github.com/Colorado-Startups/website/pull/355) (`be6bec0`, Colympus main CTA, purchase-ready Character Shop, Colorado Startups Founders Guild copy (Founder Game later removed in `#360`), 9 `*-app` unlock reconciliation, `10/10` portraits w/ Leaderbeard XMP provenance) · [`#354`](https://github.com/Colorado-Startups/website/pull/354) (`a685b45`, 7-slot nav, dual-pillar boards, Guild door, Contribute hub, Colympus portraits, tracking docs) · [`#344`](https://github.com/Colorado-Startups/website/pull/344) (`b95f26b`, Helios Mesa `86 sq mi` Mack/Whitewater/`CO-340` loop + MCP UI card) |

## Seven Regions (`< 100 sq mi`, Live Region Games)

| Rank | Region | Area / Span / Roads | Core Cities | Score & Counts (`S · I · Sp · M · C · E · R`) | Live Surface |
| :---: | --- | --- | --- | --- | --- |
| `#1` | Photon Mountain | `92 sq mi · 27.3 mi · 9 roads` | Boulder, Golden, Arvada, Denver (West) | `390` (`69S · 47I · 5Sp · 7M · 0C · 12E · 250R`) | [`photonmountain.co`](https://photonmountain.co) |
| `#2` | Genome Basin | `95 sq mi · 14.6 mi · 8 roads` | Aurora, Glendale, Cherry Hills Village, Denver (East/South) | `81` (`15S · 7I · 3Sp · 1M · 0C · 28E · 27R`) | [`genomebasin.co`](https://genomebasin.co) |
| `#3` | Space Peak | `93 sq mi · 22.7 mi · 5 roads` | Colorado Springs, Fountain | `63` (`7S · 2I · 1Sp · 3M · 0C · 12E · 38R`) | [`spacepeak.co`](https://spacepeak.co) |
| `#4` | Fusion Canyon | `98 sq mi · 24.9 mi · 8 roads` | Fort Collins, Loveland, Windsor, Greeley | `45` (`3S · 1I · 2Sp · 2M · 0C · 0E · 37R`) | [`fusioncanyon.co`](https://fusioncanyon.co) |
| `#5` | Aero Plateau | `98 sq mi · 15.5 mi · 4 roads` | Centennial, Lone Tree, Greenwood Village | `21` (`7S · 1I · 2Sp · 0M · 0C · 0E · 11R`) | [`aeroplateau.co`](https://aeroplateau.co) |
| `#6` | Therma Caldera | `98 sq mi · 21.8 mi · 8 roads` | Durango, Bayfield, Ignacio | `14` (`2S · 3I · 1Sp · 1M · 0C · 0E · 7R`) | [`thermacaldera.co`](https://thermacaldera.co) (`thermamesa.co` 301) |
| `#7` | Helios Mesa | `86 sq mi · 30.2 mi · 11 roads` | Grand Junction, Fruita, Palisade (`Mack`, `Whitewater` endpoints) | `2` (`2S · 0I · 0Sp · 0M · 0C · 0E · 0R`) | [`heliosmesa.co`](https://heliosmesa.co) |

## 🎓 Volunteer Track (`30/30` Seats) & Keepers

| Seat Group / Track | Details | Link |
| --- | --- | --- |
| Option `1` (`8 hr 2 min`, `$0`) | [MS/LinkedIn GenAI](https://www.linkedin.com/learning/paths/career-essentials-in-generative-ai-by-microsoft-and-linkedin) (`4 hr`) · [HF MCP Unit 1](https://huggingface.co/learn/mcp-course/unit1/introduction) (`3 hr`) · [MS MCP Server](https://learn.microsoft.com/en-us/training/modules/mcp-server/) (`35 min`) · [MS Contribute OSS](https://learn.microsoft.com/en-us/training/modules/contribute-open-source/) (`27 min`) | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Community Captains (`3`) | `LinkedIn Network Captain`, `Slack Basecamp Captain`, `Statewide Community Captain` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Regional Connectors (`7`) | `Photon Mountain`, `Space Peak`, `Fusion Canyon`, `Genome Basin`, `Aero Plateau`, `Therma Caldera`, `Helios Mesa` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| City Hosts (`15`) | `<= 2 words + Host`, `2-3`/region (Boulder, Denver, Golden, Springs x3, Fort Collins, Loveland, Windsor, Aurora, Glendale, Centennial, Lone Tree, Bayfield, Durango) | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Repo Maintainers (`6`) | `Events`, `Investors`, `Perks`, `Resources`, `Startups`, `Website` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |

| Keeper | Endpoint | Repo | Scope |
| --- | --- | --- | --- |
| Eventus (Calendriel alias) | `/mcp/eventus` | [`Colorado-Startups/events`](https://github.com/Colorado-Startups/events) | Compatibility alias for startup events & 3-calendar ICS feeds |
| Resourcus | `/mcp/resourcus` | [`Colorado-Startups/resources`](https://github.com/Colorado-Startups/resources) | 10-category resources & founder paths |
| Perkus | `/mcp/perkus` | [`Colorado-Startups/perks`](https://github.com/Colorado-Startups/perks) | Startup credits, perks & trap checks |
| Ascendus | `/mcp/ascendus` | [`Colorado-Startups/startup-leaderboard`](https://github.com/Colorado-Startups/startup-leaderboard) | Colorado startup profiles & Startup Karma |
| Venturus | `/mcp/venturus` | [`Colorado-Startups/investor-leaderboard`](https://github.com/Colorado-Startups/investor-leaderboard) | Colorado investors & Investor Karma |
| Sponsorus | `/mcp/sponsorus` | [`Colorado-Startups/sponsor-leaderboard`](https://github.com/Colorado-Startups/sponsor-leaderboard) | Colorado sponsors & World Impact Karma |
| Mentorus | `/mcp/mentorus` | [`Colorado-Startups/mentor-leaderboard`](https://github.com/Colorado-Startups/mentor-leaderboard) | Colorado mentors, past-year hours & World Impact Karma |
| Leaderbeard | `/mcp/leaderbeard` | [`Colorado-Startups/leaderbeard`](https://github.com/Colorado-Startups/leaderbeard) · [`contributor-leaderboard`](https://github.com/Colorado-Startups/contributor-leaderboard) (Board `#52`) | Unified Startup, Investor, Sponsor, Mentor & Contributor directory, Proof (`$` / `#` / `\|lines\|`) status & World Impact Karma |
| Calendriel | `/mcp/calendriel` | [`Colorado-Startups/events`](https://github.com/Colorado-Startups/events) | Synced Colorado ecosystem events calendar |

## 🔒 Locked Public Website Vision (`2026-12-21`)

| # | Area | Decision |
| ---: | --- | --- |
| `1` | Main CTA & Hero | Make **Download Colympus** (`/colympus/`, free `$0` download) the primary gold button in header and hero, beside **Founders Guild**, **Join the Slack**, and **Join the LinkedIn Group**, keeping the Colorado Region Games map above the fold. (Sunlit Olympus Wave 1 shipped via `#367`, `#368`, and `#373`: `5.8 KB` gzipped up-front JS, `color-scheme: only light`, `#001970` Navy Floor, WCAG 2.2.2 Pause toggle.) |
| `2` | Leaderboards | Keep existing URLs, add `/leaderboards/` comparing all `5` boards. Startups, Investors, Sponsors, and Mentors use year-by-year (`1`-year / past-year) submissions only (no `3`-year window). Contributors updates continuously via GitHub sync. World Impact Karma ratings are open in real time at any point, with live sorting once entries hit `N >= 5` ratings. |
| `3` | Region Games | Expand from `4` to all `7` public counts: `Startups + Investors + Sponsors + Mentors + Contributors + Events + Resources`. |
| `4` | Contributor Attribution | Measure `\|additions\| + \|deletions\|` (deletions count equally with additions); contributors explicitly identify their Colorado region. |
| `5` | Colympus & RPG Feel | Bring Colympus characters and RPG quest framing onto every main hub page in Colorado State Brand v5 light colors; finish `Leaderbeard` portrait (`10/10`) and wire store purchase slots ready to flip live on approval. (Shipped via `#355` and `#358`.) |
| `6` | Founders Guild | Keep on-site `/founders/` application form (re-labeled `Apply to join the Guild`, `#352`) beside `Enter Guild` to `guild.coloradostartups.org`. (Shipped via `#358`.) |
| `7` | Resources & Perks | Keep `/ecosystem-canvas/`, `/perks/`, and `/guides/` separate with a shared top switcher bar and compact Perks highlight (`#353`). (Shipped via `#358`.) |
| `8` | Slack & Resend | Replace Slack Google Form with `/join/slack/` (Turnstile + Code of Conduct/Terms/Privacy consent in D1 + Resend email invite). Switch `/newsletter/` off Squarespace/Kit to **Resend** single opt-in plus optional unchecked checkbox on `/join/slack/` and `/founders/`. (Live: `#362` deployed, `email.coloradostartups.org` verified, `RESEND_API_KEY`, `RESEND_AUDIENCE_ID`, and `SLACK_INVITE_URL` live in prod & staging, remote D1 migration `1300_slack_onboarding_consent.sql` applied on both.) |
| `9` | Regional `.co` Sites | Ship `coloradostartups.org` first, then roll out full parity to all `7` regional `.co` sites (`80/80`). (Shipped via `#364`, `80/80` live.) |

## 🧭 Work Routing

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  F["Features & Improvements"] --> B["Project #13<br/>Mini-Plan Cards (P0 to P3)<br/>1 Card per Conversation"]
  E["Bugs & Quick Fixes"] --> I["GitHub Issues<br/>1 Open Bug"]
```

## 🎯 [Project Board #13](https://github.com/orgs/Colorado-Startups/projects/13) (Active Queue, Most to Least Important)

| # | Priority | Lane | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Automate Resources -> Website sync, refresh `/ecosystem-canvas/` + 7 region sites, and verify live (`PVTI_lADOE8y6T84BuKh2zhTnCos`) | Pull canonical `Colorado-Startups/resources/data/resources/` into `data/resources/`, rebuild all 7 `.co` sites, verify live DOM & Region Games counts (`resources#31`, `website#369`) |
| `2` | `P1` | `Next` | Colympus Store Launch (`PVTI_lADOE8y6T84BuKh2zhTiPvA`) | Flip `/colympus/` `CHECKOUT.mode` live after Mac (`U9VQ794NK3`) & Microsoft Store approval; pin `leaderbeard` from `Colorado-Startups/brand`; `/assistwen-app/` 13+ AI clients; PR #355 polish follow-ups |
| `3` | `P1` | `Next` | Recruit Helios Mesa (Western Slope) seats (`PVTI_lADOE8y6T84BuKh2zhQqlbw`) | Grand Junction, Fruita, Palisade volunteer seats (`heliosmesa.co` live at `80/80`) |
| `4` | `P1` | `Ideas` | Cartographer's Colorado Atlas & Animated Region Games Stage (`PVTI_lADOE8y6T84BuKh2zhTmnVw`) | Interactive region atlas and animated Region Games presentation |
| `5` | `P2` | `Ideas` | Interactive Rive L0-L5 Mountain Ascent & Animated Keeper Showcase (`PVTI_lADOE8y6T84BuKh2zhTmnbY`) | Interactive ascent progression and lazy Rive keeper portraits |
| `6` | `P2` | `Ideas` | Lazy 3D Crest Viewers, Hub Polish & Visual/Lighthouse Audit (`PVTI_lADOE8y6T84BuKh2zhTmngE`) | Lazy `.glb` crest viewers on region and `/colympus/` pages + Lighthouse audit |
| `7` | `P3` | `Ideas` | SEO live IndexNow ping (`PVTI_lADOE8y6T84BuKh2zhQqloU`) | Commit public key & configure `INDEXNOW_KEY` (`#210`) |

*Completed cards on Board #13 (`Done`): `PVTI_lADOE8y6T84BuKh2zhTmnJ4` (PR `#367`, Sunlit Olympus Light-Theme Primitives & Header/Footer Upgrade), `PVTI_lADOE8y6T84BuKh2zhTmnNg` (PR `#368`, Shipped Brand Rive Scenes, LTX Clips & Lazy Rive Runtime), `PVTI_lADOE8y6T84BuKh2zhTmnRo` (PR `#373`, Sunlit Panoramic Homepage Hero & Single-CTA Cleanup), `PVTI_lADOE8y6T84BuKh2zhQqlXs` (PR `#371`, Align Startups & Investors Nominations to Past-Year Submissions + `contributor-leaderboard` Repo/Board `#52`), `PVTI_lADOE8y6T84BuKh2zhTgb1s` (PR `#355`, Colympus Main CTA & Character Shop), `PVTI_lADOE8y6T84BuKh2zhTgb4Y` (PR `#356`, Unified `/leaderboards/` Hub, Live Karma Sorting & 7-Metric Region Games), `PVTI_lADOE8y6T84BuKh2zhTgb6I` (PR `#358`, Colympus RPG Quest Framing Across 10 Hubs & Resources Switcher), `PVTI_lADOE8y6T84BuKh2zhTgb8U` (PR `#362`, Automated Slack Onboarding & Resend Email List), and `PVTI_lADOE8y6T84BuKh2zhTgb-g` (PR `#364`, 7 Regional `.co` Sites Full Parity Rollout at `80/80` live). The 4 `[Superseded]` DraftIssues (`PVTI_lADOE8y6T84BuKh2zhQ3j4Q`, `PVTI_lADOE8y6T84BuKh2zhQ3rdw`, `PVTI_lADOE8y6T84BuKh2zhQqliQ`, `PVTI_lADOE8y6T84BuKh2zhQvZrM`) are archived.*

## 🐛 [GitHub Issues](https://github.com/Colorado-Startups/website/issues) (`1` Open Bug)

| # | Priority | Issue | Kind | Status |
| ---: | :---: | --- | --- | --- |
| `369` | `P1` | [`#369`](https://github.com/Colorado-Startups/website/issues/369) Fix `west-slope-angels.yaml` mis-tagged as `genome-basin` instead of `helios-mesa` | Bug | Open |
| `Closed` | `Done` | [Closed issues](https://github.com/Colorado-Startups/website/issues?q=is%3Aissue+is%3Aclosed) | Done / Superseded | `#352`, `#353` (closed by `#358`), `#243`, `#272`, `#290` (consolidated into `PVTI_lADOE8y6T84BuKh2zhTiPvA`), plus `website#226`, `#288`, `#326`, `#57`, `#262`, `#263`, `#310`, `#313`, `#314` |

## ✅ Shipped Milestones

| Milestone | PRs / Issues | Outcome |
| --- | --- | --- |
| Past-Year (`1`-Year) Nominations Alignment & Contributor Leaderboard Repo | [`PR #371`](https://github.com/Colorado-Startups/website/pull/371) (`2d16c8f`) · [`website-private#940`](https://github.com/Colorado-Startups/website-private/pull/940) · [`contributor-leaderboard#1`](https://github.com/Colorado-Startups/contributor-leaderboard/pull/1) (`f707a6c`) | Aligned Startups (`/leaderboard/nominate/`) and Investors (`/investors/nominate/`) to single past-year submissions matching Sponsors & Mentors, refreshed `reporting_year` from UTC clock, kept financials out of `sessionStorage` (`NOMINATION_DRAFT.skip`), synced 11 startup / 8 investor D1 sweep & runbook keys, created public `Colorado-Startups/contributor-leaderboard` + [Board `#52`](https://github.com/orgs/Colorado-Startups/projects/52) + local folder, and linked both from `/contributors/` |
| `7` Regional `.co` Sites Full Parity Rollout & `80/80` Refresh | [`PR #364`](https://github.com/Colorado-Startups/website/pull/364) (`040eb78`) · [`PR #366`](https://github.com/Colorado-Startups/website/pull/366) (`7767c29`) | Rolled out `5`-slot centered nav (`#359`), `Download Colympus` CTA & Founders Guild copy (`#360`), separated `/` Search dialog & `10`-client AI-agnostic Connect AI (`#361`), `/join/slack/` onboarding (`#362`), and Colympus quest banners across all `9` hubs on all `7` `.co` sites; deployed all `7` regional Workers sequentially, verified `80/80` live with `--target`, and refreshed `sites/baseline/observations.json` + eight-site `sites/README.md` |
| Automated Slack Onboarding & Resend Newsletter | [`PR #362`](https://github.com/Colorado-Startups/website/pull/362) (`fbec672`) | Replaced Slack Google Form with `/join/slack/` (Turnstile + 3 mandatory consent checkboxes logged in D1 migration `1300_slack_onboarding_consent.sql` + Resend invite email); switched `/newsletter/` to Resend Contacts single opt-in; **live** (`email.coloradostartups.org` verified on `$0` free tier, `RESEND_API_KEY`, `RESEND_AUDIENCE_ID`, `SLACK_INVITE_URL` live on prod & staging via `paul-co-startups/compute#118`, remote D1 migrations applied on both) |
| Separate Search & AI-Agnostic Connect your AI | [`PR #361`](https://github.com/Colorado-Startups/website/pull/361) (`d2f858e`) | Renamed dialog heading from `Search or ask` to `Search`, removed embedded `AskAi` row in favor of a separated `/connect/` footer link, removed `Open in Claude` / `claude.ai/new?q=` and dead exports, added visual divider on home `Ask` band, updated unit/DOM/E2E tests |
| Colympus App & Founders Guild Copy Update | [`PR #360`](https://github.com/Colorado-Startups/website/pull/360) (`1030866`) | Replaced `Founder Game` copy sitewide (21 files) with `Connect with founders building companies in Colorado. Download the Colympus app and join the Colorado Startups Founders Guild to build with other founders in the state.` |
| `5`-Slot Streamlined Header Nav | [`PR #359`](https://github.com/Colorado-Startups/website/pull/359) (`306b3d6`) | Streamlined top nav to `5` centered slots (`Regions`, `Leaderboards`, `Resources`, `Events`, `Community` + `Download Colympus` CTA), fixed utility overlap (`8px` spacing), added `404.astro` Colympus recovery link |
| Colympus RPG Quest Banners & Resources Switcher | [`PR #358`](https://github.com/Colorado-Startups/website/pull/358) (`c060df1`) | Added disclosed Colympus quest banners across all `10` main hub pages, shared `Resources / Perks / Guides` top switcher + `$2.4M+` perks highlight on `/ecosystem-canvas/`, and closed Issues `#352` and `#353` |
| Unified `/leaderboards/` Hub & `7`-Metric Region Games | [`PR #356`](https://github.com/Colorado-Startups/website/pull/356) (`b7a71ee`) | Added `/leaderboards/` comparing all `5` dual-pillar boards (`Startups`, `Investors`, `Sponsors`, `Mentors`, `Contributors`); progressive live World Impact Karma sorting (`bayesian_score` desc, `N >= 5`) on Startups/Investors/Sponsors/Mentors with April lock copy; expanded Region Games across site, open data, Markdown twins, and MCP to all `7` public counts with opt-in `data/contributor-leaderboard/regions.yaml` (`\|additions\| + \|deletions\|`, omitted from polygon counts); Decision 17 isolation & home budget verified |
| Colympus Main CTA & Character Shop | [`PR #355`](https://github.com/Colorado-Startups/website/pull/355) (`be6bec0`) | Primary gold **Download Colympus** CTA in header (single-row across `1200`-`1440`px) & hero; free `$0` download for **Colorado Startups Founders Guild** (copy updated in `#360`, removing `Founder Game`; separate guild for founders anywhere); purchase-ready `/colympus/` slots (`CHECKOUT.mode = "closed"`, `$99.99` per teammate / `$499.99` Full Team Pack); zero `Sample Mode`; all 9 `*-app` pages reconciled to unlock inside Colympus; `10/10` portraits with Leaderbeard IPTC/XMP provenance & `/credits/` entry; README MCP topology fix |
| Public Site Unification | [`PR #354`](https://github.com/Colorado-Startups/website/pull/354) (`a685b45`) | `7`-slot single-row nav (`10/10` contract links), dual-pillar Startups & promoted Sponsors boards, live Founders Guild door, Contribute `24`-repo directory, Events subscribe bar, `10` Explore tiles, `4`-column footer, `/colympus/` portrait grid, tracking rules in `AGENTS.md`/`CLAUDE.md` |
| Tracks `9` to `12` & Direct Deploys | [`PR #327`](https://github.com/Colorado-Startups/website/pull/327) to [`PR #332`](https://github.com/Colorado-Startups/website/pull/332) | Live World Impact Karma (`ANON_ID_SALT`), `4`-board rolling `$/#` submissions, `website#300` unblocked, `resourzeus#24` (`1.0.1`), `559/621` Resources parity, Webseidon `#49` + `311` street pins, direct `main` Workers Builds deploys |
| Quality Page Credits Tab | [`PR #188`](https://github.com/Colorado-Startups/website/pull/188) | Added Pylon's **Credits (Consumption)** tab to `colorado-startups.github.io/website/` |
| Aero Plateau (`98 sq mi`) 4-Highway Loop | [`PR #257`](https://github.com/Colorado-Startups/website/pull/257) (`4ebea4e`) | Simplified Aero Plateau to `I-70 · E-470 · I-25 · I-225` (`98 sq mi`, `1.03x` SV, `4` roads) |
| Genome Basin (`95 sq mi`) Loop & `build.mjs` Fix | [`PR #256`](https://github.com/Colorado-Startups/website/pull/256) (`ad04009`, `#265`) | Expanded Genome Basin to `I-225`, `US-285`, `CO-95` & `W Colfax` (`95 sq mi`, `1.00x` SV, `8` roads) + S1630 ramps & `50 m` shared-border check |
| Space Peak (`93 sq mi`) Loop | [`PR #259`](https://github.com/Colorado-Startups/website/pull/259) (`a5dfeb7`, closes `#258`) | Smoothed Space Peak loop via Northgate Blvd, CO-83, CO-21 & CO-16 (`93 sq mi`, `0.98x` SV) |
| README Team & Guildalf Sync | [`PR #261`](https://github.com/Colorado-Startups/website/pull/261) (`7884776`) | Synced `README.md` Team row (`30` seats + `3` keepers) and Guildalf (`communitas`) Worker refs |
| Helios Mesa `86 sq mi` Loop | [`PR #344`](https://github.com/Colorado-Startups/website/pull/344) (`b95f26b`) | Expanded Helios Mesa to Mack, Whitewater, `CO-340`, `Ottley Ave/K Rd & 24 Rd`, and `Coffman Rd` (`86 sq mi`, `0.91x SV`, `30.2 mi`, `11` roads) with solar/energy/thermal copy and rebuilt MCP UI card |
| 7-Region Rollout (`Therma Caldera` + `Helios Mesa`) | [`PR #343`](https://github.com/Colorado-Startups/website/pull/343) (`0852e6a`) | Renamed `Therma Mesa` to `Therma Caldera` (`301` redirects from legacy paths) and launched 7th region `Helios Mesa` across `coloradostartups.org` |
| Therma Caldera (`98 sq mi`) & Ignacio | [`PR #260`](https://github.com/Colorado-Startups/website/pull/260) (`73c9f09`) | Expanded Durango loop east of Bayfield to Ignacio (`98 sq mi`, `1.03x` SV, `8` roads) |
| Photon Mountain I-70 Bus Loop | [`PR #255`](https://github.com/Colorado-Startups/website/pull/255) (`a1bd813`) | Adjusted Photon Mountain loop to North Broadway and W Colfax (`92 sq mi`, `9` roads) |
| Fusion Canyon (`98 sq mi`) & Greeley | [`PR #254`](https://github.com/Colorado-Startups/website/pull/254) (`f5a4ae8`) | Expanded Fusion Canyon via `US-34 Bus` and `US-85` to Greeley (`98 sq mi`, `8` roads) & `loadGeo()` sync |
| Brand `v5.4.0` & Live D1 Investor Tiers | [`PR #253`](https://github.com/Colorado-Startups/website/pull/253) (`d9d07ab`, `#167`) | Published `Assistwen` + `Perkules`, 5-tier VC rating rubric & `/mcp/venturus` D1 aggregation |
| Resourzeus `/resourzeus-app/` & `/mcp/resourcus` | [`PR #279`](https://github.com/Colorado-Startups/website/pull/279) & [`PR #286`](https://github.com/Colorado-Startups/website/pull/286) | Launched `/resourzeus-app/` (`CHECKOUT = closed`), wired `9NC58FVRGBF2` & Linux `v1.0.0`, added `annotations.title` on `/mcp/resourcus` |
| Perkules `/perks/` + `/perkules-app/` Store Wiring | [`PR #281`](https://github.com/Colorado-Startups/website/pull/281) & [`PR #284`](https://github.com/Colorado-Startups/website/pull/284) | Aligned 47 programs (`/mcp/perkus`), wired Microsoft Store `9N40BR42MJND` & Linux `desktop-v1.0.0` (kept `closed` pending `perkules-pro#3/#4`) |
| Zero-PAT Events Pages Sync & Calendriel `/agents/` | [`PR #285`](https://github.com/Colorado-Startups/website/pull/285), [`PR #280`](https://github.com/Colorado-Startups/website/pull/280) | Added `scripts/events/sync-hub.mjs` Pages sync to `prebuild`, live `/mcp/calendriel` (`/mcp/eventus` alias), and Calendriel card on `/agents/` |
| Linken App `/linken-app/` Alignment | [`PR #282`](https://github.com/Colorado-Startups/website/pull/282) · [`PR #289`](https://github.com/Colorado-Startups/website/pull/289) | Aligned `/linken-app/` to Store-only `$99` Mac & Microsoft Store (15% MoR), `$0` Linux OSS (`linken` `/releases/latest`), `14` AI hosts, `3`-Adventure HUD, and `4`-Step Quests |
| Leaderbeard `/leaderbeard-app/` & `/mcp/leaderbeard` | [`PR #283`](https://github.com/Colorado-Startups/website/pull/283) | Added `/leaderbeard-app/` preview (`9P7JGK30560N`), unified `5`-tool `/mcp/leaderbeard` (`1.0.1`), and investor slug/route fixes |
| Sponsor Leaderboard `/sponsor-leaderboard/` | [`PR #278`](https://github.com/Colorado-Startups/website/pull/278) (`#275`) | Published Core-Register Sponsor Hub, `14` verified Colorado sponsors, and dual-spec `/mcp/sponsorus` keeper |
| `CC0 1.0` Data, `30` Unified Seats & 5-Tab IA | `PR #229` to `PR #252` | Switched `/data/*.json` to `CC0 1.0`, unified `30` seats (`0` mailto), launched Guildalf forum & `5` keepers |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [`README.md`](https://github.com/Colorado-Startups/website#readme) · [`ROADMAP.md`](https://github.com/Colorado-Startups/website/blob/main/ROADMAP.md) |
| Project board & support | [`Project #13`](https://github.com/orgs/Colorado-Startups/projects/13) · [`SUPPORT.md`](https://github.com/Colorado-Startups/website/blob/main/SUPPORT.md) |
| Geo method & Quality | [`data/geo/README.md`](https://github.com/Colorado-Startups/website/blob/main/data/geo/README.md) · [`colorado-startups.github.io/website/`](https://colorado-startups.github.io/website/) |
