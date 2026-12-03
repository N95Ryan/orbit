<p align="center">
  <img alt="Orbit — A personal daily tech briefing, delivered as an iOS widget." src="./assets/orbit-readme-banner.png">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#topics">Topics</a> ·
  <a href="#briefing-format">Briefing format</a> ·
  <a href="#install-the-widget">Install</a> ·
  <a href="#design-decisions">Design decisions</a>
</p>

**Orbit** is a personal daily tech briefing, delivered as an iOS widget.

Every morning, an AI agent scans the news for the technologies I actually use, keeps only what matters, writes a ~10-minute briefing, and commits it to this repo. A [Scriptable](https://scriptable.app) widget on my iPhone reads it.

No server, no database, no hosting bill.

## How it works

```mermaid
flowchart TD
    A[Scheduled Claude task<br/>every morning] -->|tech watch + writing| B[briefings/latest.json]
    B -->|git commit| C[GitHub repo]
    C -->|raw.githubusercontent.com| D[Scriptable script]
    D --> E[Home screen widget<br/>3 headlines]
    D --> F[Full-screen reader<br/>on tap]
```

1. **Generation**: a scheduled Claude task runs every morning, researches the latest releases, breaking changes, security advisories and notable articles, then writes `briefings/latest.json`.
2. **Storage & delivery**: the JSON is committed to this public repo. GitHub serves it over HTTPS, so the raw file *is* the API.
3. **Display**: `widget/orbit.js` fetches the JSON, renders the widget, and opens a full reader when tapped. The last briefing is cached on-device for offline use.

## Topics

Based on my [skills](https://ryan-pina.dev/skills/).

| Category | Covers |
|---|---|
| `front` | React · TanStack · Next.js · Astro · TypeScript · Tailwind CSS · Zustand |
| `back` | Go · Rust · Gleam · PostgreSQL · Resend |
| `mobile` | Expo · React Native · NitroUI |
| `ia` | Claude / Anthropic · OpenAI · DeepSeek · Cursor |
| `cloud` | Cloudflare · Supabase · Neon · Render · Docker · Tailscale · GitHub Actions · GitLab CI/CD |
| `tools` | Bun · Node.js · Vite · Vitest · Playwright |
| `hardware` | NVIDIA · AMD · PC components · Storage · UGREEN · Keyboards (Royal Kludge, Keychron) |
| `system-design` | One in-depth article every day |
| `jobs` | IT job market in Canada & the US, weekly on Mondays |

A technology only appears when there is real news. No filler.

## Briefing format

Validated against [`schema/briefing.schema.json`](schema/briefing.schema.json).

| Field | Description |
|---|---|
| `version` | Format version, so the widget can evolve without breaking |
| `date` | Briefing date |
| `readingTime` | Estimated reading time, in minutes |
| `headlines` | Up to 3 short lines, ready for the widget |
| `items[].category` | One of the categories above |
| `items[].tech` | The technology or brand, e.g. `TanStack`, `Go`, `NVIDIA` |
| `items[].kind` | `release`, `breaking`, `security` or `article` |
| `items[].summary` | What changed, in a few sentences |
| `items[].whyItMatters` | The concrete impact on my projects |
| `items[].url` | Primary source |

## Repository structure

```
orbit/
├── assets/                      # README assets
├── briefings/latest.json        # Today's briefing (updated daily)
├── schema/briefing.schema.json  # JSON Schema contract
├── widget/orbit.js              # Scriptable script
└── docs/                        # System design
```

## Install the widget

1. Install [Scriptable](https://apps.apple.com/app/scriptable/id1405459188) on iOS.
2. Create a new script named **Orbit** and paste the content of [`widget/orbit.js`](widget/orbit.js).
3. Add a Scriptable widget to your home screen (small, medium or large).
4. Long-press the widget → **Edit Widget** → **Script: Orbit**.

Tap the widget to open the full briefing. Links open in Safari.

## Design decisions

- **Static file over API**: one consumer, one update per day. A versioned JSON file on GitHub covers it with zero infrastructure.
- **Scriptable over a native app**: a widget plus an in-app WebView reader, without Xcode or App Store review.
- **`whyItMatters` over raw links**: the value is curation and context, not aggregation.
