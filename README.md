# naximov-collab

I build software I use every day, with a team of AI agents I direct: a home-battery planner that started on Grok and has controlled my inverter daily since August, a household finance system on Cloudflare (1,100 tests, 223 releases, Grok as one of its AI providers), and the websites for a resort and a holiday let. I set the rules in AGENTS.md, agents write and test the code, and I approve every deploy.

**Sites:** [barnochata.com](https://barnochata.com) · [caterhamannexe.co.uk](https://caterhamannexe.co.uk) · [noticepack.co.uk](https://noticepack.co.uk)

A UK builder of household tools, home-energy automation, finance software and small-business websites. A small team of AI agents (Grok Bot agents, Grok CLI, Cursor cloud agents and Claude) does most of the coding. I decide what gets built, set the rules the agents work under, review the result and approve every deploy. Everything below is in daily use.

## Projects

| Project | What it is | In use since | Evidence |
|---|---|---|---|
| [**AI Solar**](https://github.com/naximov-collab/ai-solar) | A Home Assistant planner that runs a 32 kWh home battery against Octopus Agile, Flux and Cosy prices. It began as a Grok-powered planner. It also includes a plain-English dashboard card, a stored-energy cost tracker and a tariff comparison. | Controlling the inverter daily since 17 Aug 2026 | 705 tests; spec at revision 80; safety rails and a watchdog |
| [**Household Wealth OS**](https://github.com/naximov-collab/household-wealth-os) | A household finance app covering net worth, ISA/SIPP cost basis, property, bank cashflow, tax and planning. It runs on Cloudflare Workers + D1 behind SSO. There is an AI coach with a choice of provider, including xAI Grok, and AI document reading that the code checks line by line. | Daily since mid-Aug 2026 | 356 commits; 223 releases; 1,106 tests |
| [**Barnochata resort site**](https://github.com/naximov-collab/barnochata-resort-site) | The website for a seven-cottage garden resort near Dhaka. Rebuilt off Shopify to Astro on Cloudflare Workers. It is in English and Bangla and uses its own privacy-friendly analytics. Live at [barnochata.com](https://barnochata.com). | Live since 9 Nov 2026 | 13 PRs; Playwright tests in 4 browsers; CI |
| [**Garden Annexe booking**](https://github.com/naximov-collab/garden-annexe-booking) | A direct-booking site for a short-let annexe: live iCal availability, one pricing engine shared by browser and server, and an owner dashboard. Live at [caterhamannexe.co.uk](https://caterhamannexe.co.uk). | Live since 20 Nov 2026 | Cloudflare Pages + D1 |

## Websites
- **[barnochata.com](https://barnochata.com):** a resort website (Bangladesh).
- **[caterhamannexe.co.uk](https://caterhamannexe.co.uk):** a holiday-let direct booking site.
- **[noticepack.co.uk](https://noticepack.co.uk):** a Form 4A rent-increase notice pack for landlords in England. An agent team builds, monitors and promotes it, and I approve the decisions.
- **Household Wealth OS:** private and access-controlled. It is a family's finance system, so there is no public link; the repo above uses demo data.

## How I build
- **Agents write most of the code, under written rules.** Every repo has an `AGENTS.md` or handover file that says what agents may touch, how to test and what must never break.
- **Tests and changelogs are not optional.** Each change ships with tests and a changelog entry, and test baselines are written down.
- **Safety before cleverness.** On AI Solar, the language model was taken off the money path once a deterministic, testable policy beat it. Grok stays where it adds value.
- **Stack:** TypeScript, React, Astro, Python, Home Assistant/AppDaemon, Cloudflare (Workers, Pages, D1, Workers AI, Analytics Engine), Playwright, Vitest and pytest.

## Feedback for the Grok team
From heavy daily use of Grok Build and Grok Bot, three changes would help a lot:

1. **Keep browser logins across computer updates.** After an update, connector and browser sessions are wiped, so everything has to be signed in again before work can continue. Surviving those updates would save a lot of setup time.
2. **Make scheduled routines more dependable.** They occasionally don't fire. A retry, or a clear notice that a run was missed, would make them reliable enough to depend on.
3. **Show and cap token use on long agent runs.** Long runs can burn a large number of tokens. A running count, and a way to cap or pause a run, would make those jobs easier to budget.

📍 United Kingdom · X: [@happy_seeker14](https://x.com/happy_seeker14)
