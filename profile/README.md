# Dealport

**The SMB knowledge layer for agents and humans**: `28M+` US private companies, the commercial buildings they own, and the verified human principals behind them, backed by primary public-filing citations.

- **Website:** [dealport.com](https://dealport.com) · **Docs:** [dealport.com/docs](https://dealport.com/docs) · **Web App & API Keys:** [app.dealport.com](https://app.dealport.com/connect?tab=keys)
- **One-line AI setup:** `Set up Dealport: https://app.dealport.com/llms.txt`
- **Remote Streamable HTTP MCP (`~120ms`):** `https://app.dealport.com/api/mcp` (`com.dealport/dealport` on the Official MCP Registry)
- **A2A JSON-RPC 2.0:** `https://app.dealport.com/api/a2a` (`/.well-known/agent-card.json`)

---

## Official Repositories & Packages

| Repository | Package / Surface | Description |
| --- | --- | --- |
| [**`Dealport-HQ/dealport`**](https://github.com/Dealport-HQ/dealport) | [`dealport` on npm](https://www.npmjs.com/package/dealport) | Official CLI (`npx dealport`), TypeScript & Python SDKs, AI framework tool adapters (`dealport/tools`, `dealport.tools`), MCP installer, and plugins for Claude, Claude Code, Cursor, Codex, and GitHub Copilot. |
| [**`Dealport-HQ/dealport-starters`**](https://github.com/Dealport-HQ/dealport-starters) | Node 20+ & Python 3.10+ | Runnable open-source origination agents: **PE & Search Fund Buy-Box Agent**, **CRE Loan-Maturity & 50-State Parcel Radar**, and **Zero-Waste CRM CSV Matcher & Enricher**. |
| [**`Dealport-HQ/dealport-revops`**](https://github.com/Dealport-HQ/dealport-revops) | Clay · Sheets · Airtable · Make · Zapier | Ready-to-import Clay HTTP recipes, Google Sheets `=DEALPORT_*()` custom functions, Airtable batch script, Make.com Custom App blueprint, and Zapier CLI app. |
| [**`Dealport-HQ/n8n-nodes-dealport`**](https://github.com/Dealport-HQ/n8n-nodes-dealport) | [`n8n-nodes-dealport` on npm](https://www.npmjs.com/package/n8n-nodes-dealport) | Official n8n community node and AI Agent tool (`usableAsTool: true`) covering 13 Dealport V4 operations. |

---

## 60-Second Quickstart

```bash
# Size a US private-company universe for $0.00
npx dealport preview --state OH --naics 238220 --min-employees 15 --independent --json

# Connect Claude Code, Cursor, or Codex
claude mcp add --transport http dealport https://app.dealport.com/api/mcp
npx skills add Dealport-HQ/dealport -s dealport
```

New accounts start with a **`$5.00` free balance** on API (Pro) pay-as-you-go (`$0.00` market sizing, CSV matching, Project annotations, and 30-day repeat reads; `$0.01` cited `Record`; `$0.05` `Playbook` check, monthly `Project` watch, or NYC building owner; `$0.09` verified human owner hit / `$0.00` on miss; double-opt-in Warm Yes introductions via **Avery**, Dealport's AI outreach specialist, who always discloses she is an AI). Want Dealport's team to run origination end-to-end? [Talk to Dealport](https://dealport.com/contact).
