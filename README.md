# MoonHyung Ko

**Founder, [SUNBURST VISUAL](https://sunburstvisual.com)** — an AI concept-image and visual studio based in Korea.
I build small, self-contained web tools and the multi-agent AI workflows behind them.

I like software that carries itself: no build step, no backend, no runtime dependencies — a page you can open, read end to end, and install.

---

## Featured Projects

### 🧭 [Agent War Room](https://github.com/MoonHyungKo/agent-war-room) · [Live Demo](https://moonhyungko.github.io/agent-war-room/)

A multi-agent AI war room in a single static web page: a lead agent plans the work, delegates to specialist agents, hands each result to the next, runs a review-and-revision round, and saves the synthesized artifact — streamed live in the browser.

- Plain HTML, CSS and native ES modules — no framework, no bundler, no server
- Bring your own key: OpenAI, Anthropic (Claude) and Google (Gemini), mixed agent by agent, with an optional self-hosted proxy
- Demo mode on by default, so the whole collaboration flow runs with no API key
- MIT licensed · installable PWA with an offline service worker
- CI on every push: **30 unit tests** (`node:test`) plus a **98-check Playwright browser verification** (mocked providers, axe-core accessibility)

### 🐾 [Turnletter](https://github.com/MoonHyungKo/turnletter) · [Live](https://moonhyungko.github.io/turnletter/)

The live page for Turnletter, a medication log a whole family shares for a pet that takes daily medicine — so the next person to give a dose first sees who gave the last one, and when.

### 🧾 [Year-end Tax Calculator](https://github.com/MoonHyungKo/yearend-tax-calculator) · [Live](https://moonhyungko.github.io/yearend-tax-calculator/)

A free Korean year-end tax deduction calculator — card spending, pension/IRP, monthly rent and child credits — showing the estimated saving per item against a no-deduction baseline. One HTML file, zero external dependencies, no tracking.

---

## AI skills I built for release reviews

These are three checks I use when shipping small projects. I packaged each workflow as a paid agent skill on Agensi ($9.99 each, one-time purchase).

| When I'm deciding… | A check you can try | What the skill gives you |
|---|---|---|
| Why is a button clipped on mobile? | Add both button widths and the gap, then compare that with the usable space inside the page padding. | [AI Website Rescue](https://www.agensi.io/skills/ai-website-rescue-for-mobile-calls-to-action) proposes a focused CSS fix and a client handoff. |
| Can this Android build go to review? | Match the saved Play draft to the tested build, then check whether a fresh reviewer reached the protected screen. | [Google Play Release Evidence Audit](https://www.agensi.io/skills/google-play-release-evidence-audit) maps missing proof to a fillable retest sheet. |
| Should we commit to this plan? | Write down the single fact that would reverse the decision. | [Agent War Room](https://www.agensi.io/skills/agent-war-room-for-plan-reviews-and-decision-logs) records the recommendation, dissent and when to revisit it. |

## Tech & Focus

`Multi-Agent Workflows` · `Vanilla JS / PWA` · `AI Concept & Visual Automation`

Node.js · TypeScript · Next.js (when a page needs it) · GitHub Actions · GitHub Pages

## Links

- Studio — <https://sunburstvisual.com>
- Email — <contact@sunburstvisual.com>
