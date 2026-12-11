# Valentin Fileni

**External advisor to the board of a B2B food-service company. I build AI systems for real businesses.** La Plata, Argentina · English (B2) · Spanish (native)

10 years in the commercial and operations side of a B2B food-service company (enterprise accounts like Techint, General Electric, Siemens and YPF), today as external advisor to its board. I also design and direct production software and AI agents for my own projects. I decide what gets built, how it is checked and when it ships; AI writes most of the code under rules I set.

## Case studies

Each one explains the problem, how the system is designed and how it is verified. The source code and business data stay private.

| Project | What it is | Stack |
|---|---|---|
| [B2B meal ordering & production](https://github.com/FileniValentin92/b2b-meal-ordering-case) | Corporate clients order meals; kitchen, drivers and owner work from the same data. Replaces paper delivery notes and spreadsheets. | Expo, TypeScript, Supabase (Postgres, RLS), Cloudflare Pages, Playwright |
| [Loyalty & training platform](https://github.com/FileniValentin92/loyalty-platform-case) | Points, rewards, routines and challenges for two sports-nutrition stores, connected to their online store. | Expo, Supabase, Tiendanube API, Vitest, Playwright |
| [WhatsApp sales agent](https://github.com/FileniValentin92/whatsapp-sales-agent-case) | An AI agent that sells over WhatsApp, builds payment links and hands off to a human when needed. | Python, FastAPI, Claude tool use, Meta Cloud API, SQLite |

## How I work with AI

- **Rules first.** Every repo has a written rulebook (what blocks a release, what the client must never see, how dates and money are handled) that both people and agents follow.
- **Tests that are tested.** After two tests passed while the code was wrong, I made it a rule: every new permission, date or money test is validated by breaking the code on purpose and checking that the test fails.
- **Separate reviewers.** Changes go through a reviewer agent, an independent senior check and a consultant pass before reaching `main`.
- **Agent operations.** Multi-agent setup with shared memory, 80+ reusable skills, reviewer agents and scheduled jobs, connected through MCP to Notion, Google Sheets, Tiendanube and Meta Ads.

## Now

Enrolled in Coderhouse's Forward Deployed Engineer program (Jan 2027). Earlier: Frontend Developer, Coderhouse 2023 (top 10).
