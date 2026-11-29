# Dealport

[![Install in Cursor](https://img.shields.io/badge/Install_in-Cursor-000000?logo=cursor&logoColor=white)](https://cursor.com/install-mcp?name=dealport&config=eyJ1cmwiOiJodHRwczovL2FwcC5kZWFscG9ydC5jb20vYXBpL21jcCJ9)
[![Install in VS Code](https://img.shields.io/badge/Install_in-VS_Code-0098FF)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%7B%22name%22%3A%22dealport%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.dealport.com%2Fapi%2Fmcp%22%7D)
[![npm v0.1.10](https://img.shields.io/npm/v/dealport?color=0f766e&label=npm)](https://www.npmjs.com/package/dealport)
[![PyPI v0.1.10](https://img.shields.io/pypi/v/dealport?color=1d4ed8&label=pypi)](https://pypi.org/project/dealport/)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-com.dealport%2Fdealport-7c3aed)](https://registry.modelcontextprotocol.io/?q=com.dealport%2Fdealport)
[![Open Colab 03](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dealport-HQ/dealport-starters/blob/main/notebooks/03_founder_succession_and_facility_screening.ipynb)

**The SMB knowledge layer for agents and humans**: `28M+` US private companies, `50-state` commercial & property parcels, and the verified human principals behind them, backed by primary public-filing citations.

- **Website:** [dealport.com](https://dealport.com) · **Docs:** [dealport.com/docs](https://dealport.com/docs) · **Web App & API Keys:** [app.dealport.com](https://app.dealport.com/connect?tab=keys)
- **One-line AI setup:** `Set up Dealport: https://app.dealport.com/llms.txt`
- **Remote Streamable HTTP MCP (`~120ms`, `47` tools):** `https://app.dealport.com/api/mcp` (`com.dealport/dealport` `v0.1.10` on the Official MCP Registry)
- **A2A JSON-RPC 2.0:** `https://app.dealport.com/api/a2a` (`/.well-known/agent-card.json`)

---

## Official Repositories & Packages

| Repository | Package / Surface | Description |
| --- | --- | --- |
| [**`Dealport-HQ/dealport`**](https://github.com/Dealport-HQ/dealport) | [`dealport` `v0.1.10` on npm](https://www.npmjs.com/package/dealport) · [`dealport` `v0.1.10` on PyPI](https://pypi.org/project/dealport/) · [`com.dealport/dealport` MCP](https://registry.modelcontextprotocol.io/?q=com.dealport%2Fdealport) | Official CLI (`npx dealport`, `uvx dealport`), TypeScript & Python SDKs, AI framework tool adapters (`dealport/tools`, `dealport.tools`), 1-click Cursor & VS Code MCP install, Windsurf & Zed configs, and plugins for Claude Code, Cursor, Codex, and GitHub Copilot. |
| [**`Dealport-HQ/dealport-starters`**](https://github.com/Dealport-HQ/dealport-starters) | Node 20+ · Python 3.10+ · [Colab `03`](https://colab.research.google.com/github/Dealport-HQ/dealport-starters/blob/main/notebooks/03_founder_succession_and_facility_screening.ipynb) | 6 runnable open-source origination starter kits & 3 pre-executed Google Colab notebooks, including [**Starter Kit `06`: 20+ Year Founder Succession & Facility Site Screener**](https://github.com/Dealport-HQ/dealport-starters/tree/main/starters/06-founder-succession-and-site-screener), **PE & Search Fund Buy-Box Agent**, **CRE Loan-Maturity & 50-State Parcel Radar**, **LLC & LMM Filings Unmasker**, and **Zero-Waste CRM CSV Matcher & Enricher**. |
| [**`Dealport-HQ/dealport-revops`**](https://github.com/Dealport-HQ/dealport-revops) | Clay · Sheets · Airtable · Make · Zapier | Ready-to-import Clay HTTP recipes, Google Sheets `=DEALPORT_*()` custom functions, Airtable batch script, Make.com Custom App blueprint, and Zapier CLI app. |
| [**`Dealport-HQ/n8n-nodes-dealport`**](https://github.com/Dealport-HQ/n8n-nodes-dealport) | [`n8n-nodes-dealport` on npm](https://www.npmjs.com/package/n8n-nodes-dealport) | Official n8n community node and AI Agent tool (`usableAsTool: true`) covering 13 Dealport V4 operations. |

---

## 60-Second Quickstart

```bash
# Size a US private-company universe for $0.00
npx dealport preview --state OH --naics 238220 --min-employees 15 --independent --exclude-franchises --founded-before 2006 --json

# Connect Claude Code, Cursor, VS Code, Windsurf, Zed, or Codex
claude mcp add --transport http dealport https://app.dealport.com/api/mcp
npx skills add Dealport-HQ/dealport -s dealport
```

New accounts start with a **`$5.00` free balance** on API (Pro) pay-as-you-go (`$0.00` market sizing, CSV matching, Project annotations, `include_site=1` facility screening, and 30-day repeat reads; `$0.01` cited `Record`; `$0.03` 50-state parcel deed lookup; `$0.05` `Playbook` check, monthly `Project` watch, or NYC building owner; `$0.09` verified human owner hit / `$0.00` on miss; double-opt-in Warm Yes introductions via **Avery**, Dealport's AI outreach specialist, who always discloses she is an AI). Want Dealport's team to run origination end-to-end? [Talk to Dealport](https://dealport.com/contact).
