# Red Center Studio Claude plugins

A plugin marketplace for Claude Code and Claude with eight plugins:

| Plugin | What it does | Cost |
|---|---|---|
| `website-checks` | GEO audit (AI search readiness), domain health, AI crawler access, single point of failure DNS scan and Bubble® error decoder, as MCP tools | Free, no key |
| `webdesk-claude` | Build, preview and publish a small business website from Claude, with a quote form and an enquiry inbox | Free plan, paid plans optional |
| `site-watch` | Website monitoring: domain and certificate expiry, DNS and email records (SPF, DMARC, DKIM), AI crawler access and uptime, with plain alerts and fixes | Free plan, paid plans optional |
| `vaultsheet` | Fill security questionnaires and tender spreadsheets (.xlsx, .xlsm) from answers your team approved, copied word for word, with gaps flagged | Free plan, paid plans optional |
| `webdesk` | An agent builds a complete one-page small business website from a short brief and returns a ZIP the business owns | Prepaid credits from $29 USD per website |
| `nocode-migration-audit` | Read-only audit of a no-code app before porting it to code: a neutral app spec and a plain-language report | Free, MIT |
| `nocode-migrator` | Move a Bubble® app's data, files, and full UI and backend into your own Cloudflare account with checks at every step | Free audit, plan, 10-page preview and 1,000-record trial; passes from $39 USD |
| `sharehousehub` | Find share house rooms in Australia, check a room ad for scam signals, get tenancy rules with sources and split costs; members can manage a house | Free with no sign-in, membership optional |

## Install in Claude Code

```
/plugin marketplace add Red-Center-Studio/claude-plugins
/plugin install website-checks@red-center-studio
/plugin install webdesk-claude@red-center-studio
/plugin install site-watch@red-center-studio
/plugin install vaultsheet@red-center-studio
/plugin install webdesk@red-center-studio
/plugin install nocode-migration-audit@red-center-studio
/plugin install nocode-migrator@red-center-studio
```

`webdesk-claude`, `site-watch` and `vaultsheet` connect to remote MCP servers that ask you to sign in with your email address and a 6-digit code the first time you use them (run `/mcp` in Claude Code to sign in). `webdesk` asks for your WebDesk API key when you install it and stores it securely. Create one free at https://redcenterstudio.com/webdesk/agents/.

`nocode-migrator` asks for an optional key when you install it. Leave it empty for the free audit, plan, 10-page preview, and trial (up to 1,000 records, once per app). After you buy a pass or credits at https://redcenterstudio.com/app-mover/ add the key shown once after payment. Your Cloudflare and app tokens go on a one-time secure page the migrator links to, never in the chat.

### How it works / what it costs / what you own

- **App Mover (full rebuild on your Cloudflare account):** https://redcenterstudio.com/app-mover/ - Small `$159 USD` (up to 10 pages), Standard `$299 USD` (up to 30 pages), Large `$389 USD` (up to 80 pages; 81 to 250 add `$3 USD`/page; over 250 custom quote), Developer mode `$45 USD` (includes matching data pass, 2 rebuild rounds, 30-day fix window).
- **Data Migrator (schema, records, files, privacy rules, redirects):** https://redcenterstudio.com/app-mover/?tab=data#run - Free 1,000-record trial (7 days); 30-day passes `$39 USD` Starter (10k records, 1 GB), `$69 USD` Migration (100k records, 5 GB), `$199 USD` Large (500k records, 50 GB).
- **What you own:** 100% of the generated TypeScript, React, Hono, and Drizzle code running in your own Cloudflare account (Workers, D1, R2) with no ongoing platform fee.

## Use them as connectors in Claude

Every server here also works as a custom connector in Claude (Settings, Connectors, Add custom connector, then paste the URL):

| Connector | URL |
|---|---|
| Free website checks (no sign-in) | `https://redcenterstudio.com/api/tools/mcp` |
| WebDesk for Claude | `https://mcp.redcenterstudio.com/mcp` |
| Site Watch | `https://mcp.redcenterstudio.com/sitewatch/mcp` |
| VaultSheet | `https://mcp.redcenterstudio.com/vaultsheet/mcp` |
| Bubble to Cloudflare App & Data Migrator (free audit, plan, 10-page preview, and trial) | `https://nc.redcenterstudio.com/mcp` |

Setup steps for each connector are in https://github.com/Red-Center-Studio/claude-connectors.

## Links

- App Mover: https://redcenterstudio.com/app-mover/
- Data Migrator: https://redcenterstudio.com/app-mover/?tab=data#run
- All connectors: https://redcenterstudio.com/claude-connectors/
- Free tools in the browser: https://redcenterstudio.com/tools/
- WebDesk for AI agents: https://redcenterstudio.com/webdesk/agents/
- MCP server docs: https://redcenterstudio.com/webdesk/agents/docs/
- Privacy: https://redcenterstudio.com/privacy/
- License: MIT ([LICENSE](LICENSE))
- Security and support contact: hello@redcenterstudio.com
- Studio: https://redcenterstudio.com

## Other agents

This marketplace is for Claude Code. The same MCP servers work in other agents without a build step:

- **Google Antigravity**: install the plugin from `Red-Center-Studio/red-center-studio-plugin`, which bundles all eight servers with OAuth already wired.
- **OpenCode, Cursor and any MCP client**: point the client at the server URLs in that repository's README. There is no SDK and no local process.
- **Claude Desktop, mobile and web**: add a custom connector per server. The steps are on [redcenterstudio.com/claude-connectors](https://redcenterstudio.com/claude-connectors/).

Bubble® is a registered trademark of Bubble Group, Inc. Red Center Studio is not affiliated with, endorsed by or certified by Bubble or Anthropic.
