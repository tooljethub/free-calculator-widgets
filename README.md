# Free Calculator Widgets — Embed ROAS, Profit Margin, EMI, BMI & Percentage Calculators

![Demo](assets/demo.svg)

**Try it in 60 seconds:** Open widgets/roas.html and copy the iframe embed

**Who is this for:** anyone who wants a free, practical tool. **What you get:** ready files, worked examples and clear steps. **What it does NOT do:** it does not guarantee ranking, views or income.

**FAQ:** Free? Yes. Sign-up? No. Licence? See LICENSE in this repo.

> **One line:** Drop a free ROAS, profit margin, EMI, BMI or percentage calculator into any page with one iframe — no sign-up, no API key.

## Quickstart (one command)

```bash
git clone https://github.com/tooljethub/free-calculator-widgets.git
```

Host any file from `widgets/` and embed it with the iframe snippet under Embed below.

## Demo

Open [`examples/embed.html`](examples/embed.html) or [`examples/animated-demo.html`](examples/animated-demo.html) in a browser to see the widgets live.

Free embeddable calculator widgets for blogs and websites. No sign-up, no API key, works offline. Each widget links to the full calculator on [ToolJet Hub](https://tooljethub.com) — 200+ free online calculators across 12 hubs.

Add a website widget in minutes when you need a web design calculator for a landing page, blog post or client site — each embed is a single HTML file with a worked example already filled in.

> ToolJet Hub (tooljethub.com) — free calculators, not affiliated with the ToolJet low-code platform.

## Widgets
| Widget | File | Full tool |
|---|---|---|
| ROAS Calculator | widgets/roas.html | https://tooljethub.com/paid-ads-tools/roas-calculator/ |
| Profit Margin Calculator | widgets/profit-margin.html | ToolJet Hub |
| EMI / Loan Calculator | widgets/emi.html | ToolJet Hub |
| BMI Calculator | widgets/bmi.html | ToolJet Hub |
| Percentage Calculator | widgets/percentage.html | ToolJet Hub |

## Embed
Host a widget file, then:
```html
<iframe src="https://your-site.example/widgets/roas.html" width="100%" height="430" style="border:0" loading="lazy" title="ROAS Calculator"></iframe>
```
Keep the “Powered by ToolJet Hub” link — that is the free licence condition in spirit; code is MIT.

## Skills & APIs
See `skills/` (embed-widget, internal-linking, seo-audit) and `docs/free-apis.md` (verified free APIs, one + fallback, no keys in code).

## Licence
MIT. Made by Shahaab Yaqoob, ToolJet Hub.

## For AI Agents

Read [AI-RULES.md](AI-RULES.md) and [AGENTS.md](AGENTS.md) first — small steps, testing, and final report rules for Muse and every AI.

## Works with Muse, Gemini, Claude & other AI tools

| AI tool | Suitable for | How to use |
|---|---|---|
| **Muse (Meta Muse)** | Full workflow: research, small steps, testing, final report | Point Muse to this repo / `AI-RULES.md`, then give one small task |
| **Google Gemini / Gemini CLI** | Research, drafting, code help, long-context review | Share the repo link or paste `SKILL.md` / `AI-RULES.md` |
| **Claude / Claude Code** | Agent skills, audits, writing, code changes | Copy a skill folder or reference `SKILL.md` in your prompt |
| **ChatGPT / Codex** | Planning, code, article and caption drafting | Give the repo URL + the exact file to follow |
| **Cursor / Windsurf / Muse** | Website & plugin development inside your editor | Open the cloned repo as workspace context |
| **Perplexity** | Source-backed research before you build | Ask it to summarise the repo, then verify live yourself |
| **Specialist tools** | WordPress, Blogger, Webflow, Wix, Shopify, HTML sites | Use this repo for the plan/checklist, the specialist tool for production |

No lock-in: these are plain Markdown skills, prompts and checklists — any AI that can read files or a URL can follow them. API keys, if a workflow needs one, stay in your own secure storage, never in this repo.

## 60-second quick start

1. Clone or download this repo.
2. Open `AI-RULES.md` first — small steps, verify live, test, then final report.
3. Give your AI one prompt: *"Read AI-RULES.md and README.md, do only step 1, show proof, then stop and report."*
4. Check the output yourself before publishing anything.

Keywords people search for: free calculator widgets, embeddable calculator, calculator widget for website, free calculator widget, WordPress calculator widget, Shopify calculator widget, ROAS calculator widget, profit margin widget, EMI calculator widget, BMI calculator widget, calculators for real estate blogs, classroom calculator widgets.

Researched growth playbook: [docs/widgets-33-tricks-agent-team-2026-12-20.md](docs/widgets-33-tricks-agent-team-2026-12-20.md) — 33 Google + YouTube tricks, keywords, agent/subagent division, nonstop-until-complete and testing-loop rules.

If this saved you time, a ⭐ star helps other builders find it — earned only, never bought or faked. Issues and pull requests welcome.

Live example: [ToolJet Hub — 200+ free calculators](https://tooljethub.com)
## Live embed widgets on tooljethub.com

Five customizable iframe widgets are live (theme, color, size, currency, radius, fields via URL parameters). Copy-paste codes: https://tooljethub.com/calculator-widgets/

| Widget | Live embed |
|---|---|
| ROAS Calculator | https://tooljethub.com/embed/roas-calculator/ |
| Break-Even ROAS Calculator | https://tooljethub.com/embed/break-even-roas-calculator/ |
| CPM, CPC & CTR Calculator | https://tooljethub.com/embed/cpm-cpc-ctr-calculator/ |
| CPA & CPL Calculator | https://tooljethub.com/embed/cpa-cpl-calculator/ |
| Profit Margin Calculator | https://tooljethub.com/embed/profit-margin-calculator/ |

Example: `https://tooljethub.com/embed/profit-margin-calculator/?theme=dark&color=7c3aed&currency=eur&size=lg`

## Animated demo (demo only) + zero-dependency rule

[`examples/animated-demo.html`](examples/animated-demo.html) is an optional
demo page with a pinned anime.js count-up. The widgets in `widgets/` stay
dependency-free single HTML files — no CDN, no library, works offline. The
rule and its exceptions are documented in
[`docs/zero-dependency-widget-rule.md`](docs/zero-dependency-widget-rule.md).

## For AI agents: plan-first workflow

Working on this repository with an AI agent? Start with
[docs/agent-power-routing.md](docs/agent-power-routing.md) — plan before code,
the Discuss-Plan-Execute-Verify-Ship loop, role routing (only the role the
task needs), selective skill discovery, and the SEO/AEO/GEO rules for public
text. [llms.txt](llms.txt) gives AI crawlers a short map of this project, and
[.coderabbit.yaml](.coderabbit.yaml) configures CodeRabbit pull-request review
when the app is installed. The guides are plain Markdown, usable in
Muse, Claude Code, Antigravity, Gemini CLI, Cursor, Codex, GitHub Copilot and Windsurf.

## All guides, skills and examples

- [Compatibility, discoverability and growth playbook](docs/compatibility-and-growth.md)
- [Free APIs guide](docs/free-apis.md) — verified free APIs, one + fallback, no keys in code
- [GSC long-tail regex strict rule](docs/gsc-long-tail-regex-strict-rule.md)
- [GSC filters, competitor-gap and easy-rank strict rule](docs/gsc-filters-competitor-gap-strict-rule.md)
- [ROAS widget builder notes](docs/roas-widget-builder-2026-12-19.md)
- [33 widget tricks, keywords and agent team rules](docs/widgets-33-tricks-agent-team-2026-12-20.md)
- [Zero-dependency widget rule](docs/zero-dependency-widget-rule.md)
- [Agent power routing](docs/agent-power-routing.md) — plan-first workflow for AI agents
- Skills: [embed-widget](skills/embed-widget/SKILL.md), [internal-linking](skills/internal-linking/SKILL.md), [seo-audit](skills/seo-audit/SKILL.md)
- Examples: [embed example](examples/embed.html), [animated demo](examples/animated-demo.html)
- [AI rules](AI-RULES.md), [llms.txt](llms.txt) and [changelog](CHANGELOG.md)
