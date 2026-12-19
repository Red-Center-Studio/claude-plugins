---
name: rebuild-worker
description: Rebuild a Bubble® app's UI pages, API routes, privacy policy, and workflows on Cloudflare Workers using either the automated App Mover tools (nc_preview, nc_move) or manual Hono + Drizzle guidance from nc_ artifacts.
---

# Rebuild app UI and backend on Cloudflare Workers

Use this skill when the owner wants to turn an audited Bubble® app into a running Cloudflare Workers application (Hono backend + Drizzle ORM on D1 + R2 storage + React frontend). Supports both the automated App Mover pipeline on `nc.redcenterstudio.com/mcp` and Developer Mode / manual Worker architecture using exported `nc_*` outputs.

## Path 1: Automated App Mover (`nc_compile_plan` -> `nc_preview` -> `nc_move`)

Requires uploading the app's `.bubble` export via `nc_connect(purpose: "export")`. Never ask the owner to paste secrets or Cloudflare keys into chat.

1. **Plan & customise (free)**:
   - Call `nc_compile_plan` to review the move score, page list, and automatic vs manual features.
   - Optional `nc_changes`: queue pre-build modifications to data model fields, privacy rules, backend workflows, or pages (for example renaming fields, tightening rules, or adding routes).
   - Optional `nc_basket`: inspect or select modular add-ons (such as `admin_dashboard`, `web_analytics`, `ai_assistant`, `claude_connector`, `weekly_backup`, or micro UI add-ons like `speed_search`, `accessibility`, `dark_mode`, `cookie_banner`). Only list what `nc_basket` returns: add-ons that are off sale for now never appear and must not be offered or used as examples. An add-on that needs setup says so in its `needs` text, so pass that on to the owner. Only built add-ons can be charged.
2. **Free 5-page live preview (core routes first) (`nc_preview` + `nc_preview_status`)**:
   - Call `nc_preview` with `job_id` (and up to 5 page keys, or leave them out for the 5 core-route defaults) to rebuild and deploy a free interactive preview of up to 5 pages link before any purchase.
   - Poll with `nc_preview_status` until the build completes and share the signed preview URL with the owner.
3. **Quote & guided full move (`nc_finalise_quote` -> `nc_move`)**:
   - Call `nc_finalise_quote` to compute the exact itemized quote (the App Mover kit is free for apps up to 25 pages and $49.99 USD once for 26 to 100 pages; above that it is a free quote from the studio, and done-for-you work is from $199 USD after a free quote; plus selected built add-ons and any extra-app discount; includes the matching data migration pass and 2 rebuild rounds).
   - Show the exact USD breakdown and get **explicit owner consent** before advancing past any payment, deploy, or cutover prompt inside `nc_move`.
   - Call `nc_move` to orchestrate credentials (`nc_connect`), data migration, full backend/UI compilation in the Cloudflare build container, automated verification (`workerd` tests + checks; failed items refund automatically), and staging deployment into the owner's own Cloudflare account.
   - Never pass `confirm_price_usd`, `confirm_add_ons: true`, `confirm_go_live: true`, or `confirm_cutover: true` without explicit owner confirmation in chat.
4. **What to tell the owner about the build**:
   - Paid builds use Claude Sonnet for every page, and any page still under the pass mark gets a retry round from the stronger Claude Opus 5.5.
   - Paying starts the full build straight away. The Cloudflare and R2 details are asked right after payment and never block the build; only the data move, the deploy and the export wait for verified details.
   - Service keys (Stripe, Google sign-in, email and similar) are optional. They can be added any time after the build, even once the app is live in Cloudflare, and any service can be left off.
   - Sign-in email: when the app's domain is in the owner's own Cloudflare account and no other email key is saved, the moved app sends sign-in links and its other emails through Cloudflare Email Sending from the owner's domain, with no email key. A saved Brevo, SendGrid or similar key still wins. The Cloudflare token permission "Account, Email Sending, Edit" is optional; without it the app keeps the email provider it had. Say it in those words and never present an email key as required.
   - Some moved apps need small touch-ups, because translating visual workflows and plugins is never word for word. Say so honestly.
   - After the move the owner can keep improving the app with their own AI coding agent (Claude Code, Antigravity and similar). A paid build comes with a ready polish prompt, also in the delivered README.
   - Work is saved for 30 days from the last activity on a paid move (7 days for a free preview). The editor shows an estimate of when the build will be ready, and the owner is emailed when it is ready or when action is needed.
5. **Data hygiene (`nc_forget`)**:
   - Call `nc_forget` anytime the owner asks to delete their uploaded `.bubble` export and temporary build artifacts immediately.

## Path 2: Developer Mode or manual Worker rebuild

When building custom handlers manually around the outputs generated by `nc_schema`, `nc_access`, `nc_files`, `nc_users`, and `nc_redirects`:

1. **Core stack**: TypeScript on Cloudflare Workers with Hono (routing/middleware), Drizzle ORM over D1 (`DB` app binding using schemas generated by `nc_schema` under `nc/<job>/schema/`), and R2 (`FILES` binding) for uploaded media.
2. **Authentication (`nc_users`)**: Passwords are never migrated. Implement magic-link sign-in or password-reset tokens (sent through Cloudflare Email Sending by default when the domain is in the owner's Cloudflare account and no other email key is set) with HttpOnly/Secure/SameSite session cookies, constant-time token verification, and CSRF origin checks.
3. **Authorization (`policy.ts` from `nc_access`)**: Wire the generated default-deny guards before every query and mutation. Review every rule flagged `MANUAL` in `nc_access` and write explicit server-side checks + automated deny tests before opening access.
4. **Files & uploads (`file_map` from `nc_files`)**: Resolve migrated records by R2 content-hash key, serve downloads through authenticated Worker routes with `X-Content-Type-Options: nosniff` and `sandbox` CSP for active file types, and fall back to legacy URLs only during the 30-day transition window.
5. **Routing & SEO (`redirects.ts` from `nc_redirects`)**: Mount `redirects.ts` early in the Worker fetch handler (or `_redirects` on static assets) so legacy Bubble URLs return clean `301` responses before SSR/API routes run.
6. **Verification**: Run `tsc --noEmit`, automated Vitest + `workerd` integration tests (including deny tests for private resources), and the `nc_redirects` curl check script against staging before switching DNS.
