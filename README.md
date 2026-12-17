# Agentic Engineering 101: AI Coding Tools for Students

A guide to AI coding tools for university students. You get a lot of free credits and student promos with a `.edu` email, and the paid flat-rate plans give way more usage than paying API rates directly.

> Last reviewed: December 17, 2026.

## Quick Reference

| Tool | Pricing | What it's good for | Student perk |
|------|---------|--------------------|--------------|
| **Claude Code** | Pro $20/mo ($17 annual), Max $100/mo, Ultra $200/mo | Daily driver (Opus 5.5), best usage limits, front-end work | Mostly school-wide via [Claude for Education](https://claude.com/solutions/education) |
| **OpenAI Codex** | Free / Go $8 / Plus $20 / Pro 100, 200, 500 | Multi-file repos, Persistent Mode (`∞`), video/audio/3D with GPT-6.3 Astra | [$100 in Codex credits](https://developers.openai.com/community/students) (US/Canada) |
| **Google Antigravity** | Free ($0), AI Pro $19.99/mo, AI Ultra $99.99 / $199.99 | Gemini 4 models, high limits on Ultra, replaced personal Gemini CLI | [Up to 1 year free Google AI Pro (US) / AI Plus](https://gemini.google/students/) |
| **GitHub Copilot** | Free (2k completions/mo), Pro $10, Pro+ $39, Max $100 | IDE autocomplete and backup credits | [Free for verified students](https://github.com/education/students) (unlimited completions + 200 credits/mo) |
| **Grok Build (formerly Cursor)** | X Subscription: Free, Plus $8, Premium $30, Super $100, Ultra $200 | Fast editor if you already pay for X/Grok | Free-year deal ended; occasional events via [Cursor Students](https://cursor.com/students) |
| **OpenCode** | Free & open source (BYO keys or free models) | Terminal agent that isn't tied to one provider | Free |
| **Perplexity Education Pro** | $10/mo (50% off Pro via SheerID on web) | Looking up docs and sources | [Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro) |

## Subscription Value & Benchmarks

[SemiAnalysis limit-tested the $200 tiers in late 2026](https://x.com/SemiAnalysis_/status/2128294233232585031) and converted maxed-out monthly usage into API list prices. Compared to mid-2026, OpenAI cut limits on ChatGPT Pro 200 (and added a $500 tier), while Anthropic and Google kept huge allowances on their $200 plans.

![What $200/Month Actually Buys (API-Retail Equivalent)](./assets/subscription-value.svg)

*(That 5x+ gap is on daily-driver models like Opus 5.5 vs. GPT-6.1 Sol. Flagship limits for Fable vs. GPT-6 Astra are closer, Anthropic caps Fable at 50% of your weekly limit, and labs A/B-test limits all the time.)*

![Artificial Analysis Intelligence Index v5.0.2 (Dec 2026)](./assets/intelligence-index.svg)

## Notes on Each Tool

### [Claude Code](https://claude.com/product/claude-code)
What I use every day. **Opus 5.5** came out in September 2026 and has held up as the main workhorse since—fast, reliable, and much better at front-end UI than OpenAI's models. Max ($100) includes $100/mo in API credits, and Ultra ($200) drops the 5-hour rolling cap for verified accounts and includes $200/mo in API credits. Switch to **Fable 5.2** when Opus gets stuck on something hard.

### [OpenAI Codex](https://openai.com/codex/)
Still very strong on multi-file repos and long unattended runs with **Persistent Mode (`∞`)**. **GPT-6.3 Astra** is also crazy good at video, audio, and 3D work (writing code to generate 3D models, animations, and multi-pass renders). The downside now is the tighter limits on Pro 200 unless you pay for Pro 500 or buy extra ChatGPT credits. If you're a student in the US or Canada, definitely claim the [$100 in free Codex credits](https://developers.openai.com/community/students).

### [Google Antigravity](https://antigravity.google/)
Google moved personal accounts off the old **Gemini CLI** (the 1,000 req/day free personal login is gone; `gemini-cli` is enterprise/API-key only now) and into Antigravity. It runs **Gemini 4** (Hydrogen on Free, Neon as the paid default, Carbon for heavy tasks, plus Orchestrator routing to save quota). Google doubled Carbon's quota weight in early December, though Neon and Hydrogen stayed the same. You can also plug in an AI Studio API key, and Google's [student AI Pro promo](https://gemini.google/students/) works directly in Antigravity.

### [GitHub Copilot](https://github.com/features/copilot)
Free for verified students through [GitHub Education](https://github.com/education/students). Paid plans use $0.01 AI credits ($15 on Pro, $70 on Pro+, $200 on Max). Even if you do agent work in Claude Code or Codex, install Copilot for free IDE autocomplete.

### [OpenCode](https://opencode.ai/)
Free, open-source terminal agent with good parallel session support. Nice if you want to plug in free models, local models, or swap API providers freely.

### [Grok Build](https://cursor.com/) (formerly Cursor)
SpaceX acquired Cursor, renamed it Grok Build, and moved billing into **The X Subscription**. Plus ($8) only gives you Grok models; using Claude, GPT, or Gemini requires Premium ($30+) *plus* paying API list prices on top. Unless you already pay for X/Grok, just use Claude Code or Codex directly.

### [Google AI Studio](https://aistudio.google.com/) & [Perplexity Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro)
AI Studio is handy for quick prompt tests (free tier gives ~250 req/day on lightweight models, and free prompts can be used for training). Perplexity Education Pro is $10/mo via SheerID on desktop web for looking up docs ([referral link](https://plex.it/referrals/8N3ELADE)).

## Workflow & Setup

| Task | Tool |
|------|------|
| Everyday coding, planning, front-end | **Claude Code (Opus 5.5)** |
| Hard reasoning | **Claude Fable 5.2** or **GPT-6.3 Astra** |
| Video, audio, 3D models/animations, Persistent Mode | **OpenAI Codex (GPT-6.3 Astra)** |
| Free student AI Pro / Gemini 4 | **Google Antigravity** |
| Free IDE autocomplete | **GitHub Copilot** |
| Docs & research | **Perplexity** |

A few practical things worth doing:
- Keep an `AGENTS.md` in your repo with build/test commands and project rules so you don't repeat them every session.
- Use a separate git branch or worktree for each parallel agent, and an app like the [Codex app](https://developers.openai.com/codex/app) or [T3 Code](https://t3.codes/) if you run several sessions at once.
- Have the agent run your tests, build, and browser checks, then actually read the diff.
- Check privacy settings on free tiers before pasting private code or credentials.

If you want my actual agent instructions, skills, and workflows, they're in **[Compass](https://github.com/ariobarin/compass)**.

## Sources

- [SemiAnalysis late-2026 subscription limit test](https://x.com/SemiAnalysis_/status/2128294233232585031) · [Mid-2026 baseline](https://x.com/SemiAnalysis_/status/2064815044085318040)
- [Artificial Analysis Intelligence Index](https://artificialanalysis.ai/)
- [Claude pricing](https://claude.com/pricing) · [ChatGPT pricing](https://chatgpt.com/pricing/) · [Codex for Students](https://developers.openai.com/community/students)
- [Google Antigravity](https://antigravity.google/) · [Gemini for Students](https://gemini.google/students/)
- [GitHub Copilot plans](https://github.com/features/copilot/plans) · [GitHub Education](https://github.com/education/students)
- [Grok Build / Cursor pricing](https://cursor.com/pricing) · [OpenCode](https://opencode.ai/) · [Perplexity Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro)

## License

Licensed under [Creative Commons Attribution 4.0 International](./LICENSE).
