# Agentic Engineering 101: AI Coding Tools for Students

A short, practical guide to AI coding agents for university students. Between `.edu` promos and heavily subsidized flat-rate plans, you can get an absurd amount of compute right now. Use it while you have it.

> Last reviewed: December 17, 2026. Pricing, quotas, and student deals shift constantly.

## Quick Reference

| Tool | Plans & limits | Best for | Student perk |
|------|----------------|----------|--------------|
| **Claude Code** | **Pro ($20, or $17/mo annual)**; **Max ($100, 5x + $100 API credits)**; **Ultra ($200, 10x weekly, no 5-hr cap, + $200 API credits)**. | Daily-driver workhorse (Opus 5.5), best subscription headroom, front-end polish. | Mostly university-wide via [Claude for Education](https://claude.com/solutions/education) |
| **OpenAI Codex** | Free / Go ($8) / **Plus ($20)** / **Pro 100, 200, 500** with shared weekly pools across ChatGPT & Codex. | Multi-file repos, Persistent Mode (`∞`), and GPT-6.3 Astra's crazy video, audio, and 3D capabilities. | [Eligible US/Canada students get $100 in Codex credits](https://developers.openai.com/community/students) |
| **Google Antigravity** | **Free ($0, Hydrogen)**; **AI Pro ($19.99, Neon/Carbon)**; **AI Ultra 5x ($99.99) & 20x ($199.99)**. Also accepts BYO AI Studio keys. | Replacing the old personal Gemini CLI tier; huge subsidized quotas inside Antigravity. | [Up to 1 year free Google AI Pro (US) / AI Plus (other regions)](https://gemini.google/students/) |
| **GitHub Copilot** | Free (2k completions/mo); paid uses $0.01 AI credits: **Pro ($10 → $15)**, **Pro+ ($39 → $70)**, **Max ($100 → $200)**. | Reliable IDE autocomplete and free backup credits. | [Copilot Student is free](https://github.com/education/students) (unlimited completions + 200 credits/mo) |
| **Grok Build (formerly Cursor)** | Rolled into **The X Subscription**: Free, **Plus ($8, Grok only)**, **Premium ($30)**, **Super ($100)**, **Ultra ($200)**. Claude/GPT/Gemini cost extra at API list prices. | Fast editor UX if you're already paying for X/Grok. | Free-year deal is closed; occasional campus promos via [Cursor Students](https://cursor.com/students) |
| **OpenCode** | Free and open source; bring your own keys, local models, or free models. | Provider-flexible terminal UX with clean parallel sessions. | Free |
| **Perplexity Education Pro** | **$10/month** (50% off Pro) via SheerID on desktop web. | Fast research and doc lookup before coding. | [Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro) |

## The Numbers: Subscription Value & Benchmarks

Flat-rate subscriptions still crush pay-as-you-go API pricing, though the gap between providers flipped in late 2026. [SemiAnalysis limit-tested the $200 tiers again](https://x.com/SemiAnalysis_/status/2128294233232585031): OpenAI slashed limits on ChatGPT Pro 200 (adding a $500 tier), while Anthropic and Google kept massive subsidies on the table.

![What $200/Month Actually Buys (API-Retail Equivalent)](./assets/subscription-value.svg)

*Keep in mind: that 5x+ Anthropic advantage is on daily-driver models (Opus 5.5 vs. GPT-6.1 Sol). Flagship ceilings (Fable vs. GPT-6 Astra) are much closer, Anthropic caps Fable at 50% of your weekly limit, and labs A/B-test quotas constantly.*

![Artificial Analysis Intelligence Index v5.0.2 (Dec 2026)](./assets/intelligence-index.svg)

## The Tools Worth Knowing

### Tier 1: Worth Paying For

- **[Claude Code](https://claude.com/product/claude-code):** My everyday workhorse. **Claude Opus 5.5** dropped in September 2026 and has been the GOAT for months: fast, reliable, great taste on front-end work, and backed by the best subscription headroom right now (~$11,726/mo API-equivalent on Ultra, plus no 5-hour cap and $200/mo in API credits). Use **Fable 5.2** when you hit something genuinely hard.
- **[OpenAI Codex](https://openai.com/codex/):** Still awesome for repo-wide work and long autonomous runs via **Persistent Mode (`∞`)**. **GPT-6.3 Astra** is also nuts at native video, audio, and 3D work (generating 3D models, animations, and multi-pass renders via code). The catch is limits: after OpenAI's cuts, Pro 200 (~$2,084/mo API-equivalent on Sol) runs out way faster than it used to unless you pay for Pro 500 or top up with credits. Still, if you're a US/Canadian student, grab the [$100 in free Codex credits](https://developers.openai.com/community/students).

### Tier 2: Great Because They're Free or Subsidized

- **[Google Antigravity](https://antigravity.google/):** Google moved personal accounts off the old **Gemini CLI** (the 1,000-requests/day free personal login is dead; `gemini-cli` is enterprise/API-key only now) and onto Antigravity. Powered by **Gemini 4** (Hydrogen on Free, Neon as the paid default, Carbon for heavy reasoning, plus Orchestrator routing). Ultra 20x gives ~$10,400/mo of compute inside Antigravity (though Google doubled Carbon's quota weight in early December). Best part: Google's [free student AI Pro promo](https://gemini.google/students/) carries straight into Antigravity.
- **[GitHub Copilot](https://github.com/features/copilot):** Free for verified students via [GitHub Education](https://github.com/education/students) (unlimited completions + 200 AI credits/mo). Install it for IDE autocomplete even if you do real agent work elsewhere.
- **[OpenCode](https://opencode.ai/):** Free, open-source terminal agent with clean parallel sessions. Plug in whatever free, local, or paid provider you want.

### Tier 3: Situational

- **[Grok Build](https://cursor.com/) (formerly Cursor):** SpaceX acquired Cursor, rebranded it to Grok Build, and rolled it into **The X Subscription**. Plus ($8) is Grok-only; using Claude, GPT, or Gemini requires Premium ($30+) *plus* paying API list prices on top. Unless you're already paying for X/Grok, Claude Code or Codex directly is a much better deal.
- **[Google AI Studio](https://aistudio.google.com/):** Still a good scratchpad for testing prompts and prototypes (free tier covers lightweight models up to ~250 req/day, and free prompts can be used for training).
- **[Perplexity Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro):** $10/mo (50% off) for verified students via SheerID on desktop web. Great for quick doc lookups and source discovery. Here's my [referral link](https://plex.it/referrals/8N3ELADE) if you want to help me out.

## What Actually Matters

A lot of the old advice (like configuring LSPs or micromanaging prompts) barely moves the needle anymore. Stick to the four things that do:

- **Put an `AGENTS.md` in the repo:** List your build/test commands, style rules, and gotchas once so you aren't repeating them every session.
- **One branch or worktree per task:** If you run agents in parallel, isolate them so they don't overwrite each other's files. Use an app like the [Codex app](https://developers.openai.com/codex/app) or [T3 Code](https://t3.codes/) if you're juggling multiple sessions.
- **Verify for real:** Make the agent run tests, type checks, builds, and browser checks, then read the diff yourself.
- **Watch data policies on free tiers:** Don't paste credentials, private work code, or unpublished research into free tools that train on your prompts.

*(Bonus: [Wispr Flow](https://wisprflow.ai) is still great for dictating specs and code context instead of typing—[referral link](https://wisprflow.ai/r?ARIO16). If you want my actual reusable instructions, skills, and workflows, check out **[Compass](https://github.com/ariobarin/compass)**.)*

## My Workflow

| Situation | Tool |
|-----------|------|
| Everyday coding, planning, and front-end polish | **Claude Code (Opus 5.5)** |
| Hardest open-ended reasoning | **Claude Fable 5.2** or **GPT-6.3 Astra** |
| Video, audio, 3D models/animations, or long Persistent Mode runs | **OpenAI Codex (GPT-6.3 Astra)** |
| Free student AI Pro / Gemini 4 backup | **Google Antigravity** |
| Free IDE autocomplete | **GitHub Copilot** |
| Quick research and docs | **Perplexity** |
| Reusable agent setup | **Compass** |

## Sources

- [SemiAnalysis late-2026 subscription limit test](https://x.com/SemiAnalysis_/status/2128294233232585031) · [Earlier mid-2026 baseline](https://x.com/SemiAnalysis_/status/2064815044085318040)
- [Artificial Analysis Intelligence Index](https://artificialanalysis.ai/)
- [Claude pricing](https://claude.com/pricing) · [ChatGPT pricing](https://chatgpt.com/pricing/) · [Codex for Students](https://developers.openai.com/community/students)
- [Google Antigravity](https://antigravity.google/) · [Gemini for Students](https://gemini.google/students/)
- [GitHub Copilot plans](https://github.com/features/copilot/plans) · [GitHub Education](https://github.com/education/students)
- [Grok Build / Cursor pricing](https://cursor.com/pricing) · [OpenCode](https://opencode.ai/) · [Perplexity Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro)

Happy coding!

## License

Licensed under [Creative Commons Attribution 4.0 International](./LICENSE). Share and adapt with attribution.
