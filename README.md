# Agentic Engineering 101: AI Coding Tools for Students

A practical guide to AI coding agents for university students. Between student discounts, free trials, and heavily subsidized flat-rate plans, you can get a ridiculous amount of compute right now. Take advantage of it while you still have a `.edu` email.

> Last reviewed: December 17, 2026. Pricing, quotas, models, and student offers change constantly, so treat the numbers below as current snapshots and rough estimates rather than fixed guarantees.

## Quick Reference

| Tool | Plans & limits | Best for | Student perk |
|------|----------------|----------|--------------|
| **OpenAI Codex** | Free (limited) and Go ($8) for light use; **Plus ($20)** for regular work; **Pro 100 ($100)**, **Pro 200 ($200)**, and **Pro 500 ($500)** with shared weekly pools across ChatGPT and Codex. | Best overall. Multi-file tasks, repo-wide work, parallel agents, worktrees, and PRs. | [Eligible US and Canadian students can claim $100 in ChatGPT credits for Codex](https://developers.openai.com/community/students) |
| **Claude Code** | **Pro ($20/mo, or $17/mo annual)** has 5-hour and weekly limits. **Max ($100/mo)** gives 5x Pro usage + $100/mo in API credits. **Ultra ($200/mo)** gives 10x Pro weekly usage, no 5-hour limit for verified accounts, + $200/mo in API credits. | Precise edits, planning, and front-end work that needs visual polish. | Mostly institution-wide through [Claude for Education](https://claude.com/solutions/education), no universal individual discount |
| **GitHub Copilot** | Free gives 2,000 completions/mo. Paid plans use AI credits ($0.01/credit): **Pro ($10)** includes $15, **Pro+ ($39)** includes $70, **Max ($100)** includes $200. | IDE integration, autocomplete, and reliable day-to-day completions. | [Copilot Student is free for verified students](https://github.com/education/students) (unlimited completions + 200 AI credits/mo) |
| **Google Antigravity** | **Free ($0)** with lightweight models and weekly caps; **Google AI Pro ($19.99/mo)** with frontier models; **Google AI Ultra** at $99.99 (5x) and $199.99 (20x). Also supports BYO AI Studio API keys. | Planning, agent-first IDE workflows, and replacing the old personal Gemini CLI tier. | [Google AI Pro student promo](https://gemini.google/students/) (up to 1 year free in the US; AI Plus in other regions) carries over to Antigravity |
| **Cursor** | Free tier, then paid tiers (shifting from legacy Pro $20 / Pro+ $60 toward Plus $8, Premium $30, Super $100, and Ultra $200) with bundled usage pools and metered overage. | Fast editor-first changes, Tab completions, and quick experiments. | The free-year student deal is closed to new sign-ups; only occasional campus/event promos through [Cursor Students](https://cursor.com/students) |
| **OpenCode** | Free and open source. Plug in free models, local models, or whichever API provider makes sense for the task. | Flexible terminal UX with LSP support and great parallel sessions. | Free to install |
| **Google AI Studio** | Free API tier on lightweight models (around 250 requests/day on free keys); frontier reasoning models require paid billing. | Prompt testing, comparing models, and quick prototypes. | Free tier (note: free prompts can be used for training) |
| **Perplexity Education Pro** | **$10/month** (50% off standard Pro) for verified students and educators via SheerID. | Research, documentation lookup, and getting unstuck before writing code. | [Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro) |

### Why flat-rate subscriptions beat raw API pricing

If you're wondering why almost everyone uses a flat-rate coding subscription instead of paying per token on the API, look at the **API-retail equivalent** (what the same token volume would cost if you bought it through the public API).

In mid-2026, [SemiAnalysis stress-tested OpenAI and Anthropic's $200 subscriptions](https://x.com/SemiAnalysis_/status/2064815044085318040) by running long coding tasks until the weekly limits ran out, then priced the consumed tokens at public API rates. They measured roughly **$14,000/month** in API-retail value on OpenAI's $200 tier (then called Pro 20x) and roughly **$8,000/month** on Anthropic's $200 tier (then called Max 20x). Both [Tom's Guide](https://www.tomsguide.com/ai/the-math-doesnt-work-why-your-usd200-ai-subscription-is-secretly-worth-thousands) and [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-costs-spike-as-subscriptions-hit-pricing-wall-firms-turn-towards-chinese-llms-open-source-models-to-extend-budget) covered the breakdown.

Both companies have restructured their tiers since that test: OpenAI moved to Pro 100 / Pro 200 / Pro 500, and Anthropic replaced Max 20x with Ultra (10x weekly usage, no 5-hour rolling cap, plus bundled API credits). That doesn't mean the providers literally spent $14k serving one user, since API pricing includes margin, and real-world value depends heavily on model choice, prompt caching, and throttling. Still, the underlying economics haven't changed: if you use coding agents regularly, a flat-rate subscription gives you far more headroom per dollar than paying raw API rates.

## Tier 1: Worth Paying For

### [OpenAI Codex](https://openai.com/codex/)

If you're only going to pay for one coding agent, Codex is still my first pick.

It shines on tasks bigger than a single file: reading through an unfamiliar repo, planning a change, editing across multiple modules, running tests, working in isolated worktrees, spawning subagents, and opening pull requests. When I want to hand over a real engineering problem and get back a verified diff, Codex is the tool I trust most.

Codex is bundled into regular ChatGPT plans rather than sold separately. There's a limited Free tier and an $8 Go tier for light use, **Plus ($20/mo)** as the baseline for regular coding, and three Pro tiers: **Pro 100 ($100)**, **Pro 200 ($200)**, and **Pro 500 ($500)**. The Pro tiers share a single weekly usage pool across ChatGPT and Codex without 5-hour rolling lockouts, and Pro 200/500 add Ultrafast speed modes on select models (which burn your allowance faster when enabled). If you ever hit a cap, you can top up with pay-as-you-go ChatGPT credits instead of upgrading your whole plan.

Its main weak spot is still front-end taste. It can wire up a UI just fine, but the visual polish is often rough compared to Claude. Whenever looks matter, I usually switch to Claude and verify the result in a real browser.

For students, verified university students in the US and Canada can check [Codex for Students](https://developers.openai.com/community/students) for **$100 in ChatGPT credits for Codex** (these extend Codex usage inside ChatGPT rather than acting as raw API credits).

### [Claude Code](https://claude.com/product/claude-code)

Claude Code is still excellent, especially for planning, surgical edits, and front-end work where visual taste matters. Whenever I want careful, scoped changes rather than an agent rewriting half the repo, I reach for Claude Code.

Anthropic's current individual tiers are much cleaner than they used to be:
- **Pro ($20/mo, or $17/mo billed annually):** Baseline access to Claude Code, subject to 5-hour and weekly usage limits.
- **Max ($100/mo):** 5x Pro's 5-hour and weekly limits, plus **$100/month in Claude Platform API credits**.
- **Ultra ($200/mo):** Replaced the old Max 20x tier. Gives 10x Pro's weekly usage, drops the 5-hour rolling limit for verified accounts, and includes **$200/month in Claude Platform API credits**.

Keep in mind that coding sessions burn through context and tool calls much faster than normal chat, so Pro's 5-hour window can still feel tight if you're working hard. On Ultra, dropping the 5-hour cap makes a noticeable difference for long uninterrupted sessions.

There's still no universal individual student discount. Anthropic's education path is [Claude for Education](https://claude.com/solutions/education), which is licensed through universities.

### [Cursor](https://cursor.com/)

Cursor is still great when you want to stay inside a VS Code-style editor for quick changes, Tab completions, and casual experiments. The editor UX is hard to beat if you don't want to live in a terminal all day.

That said, it's no longer my main driver. The old free-year student promotion is closed to new sign-ups, and current student perks are limited to occasional campus events and ambassador promos on [Cursor Students](https://cursor.com/students). Pricing has also shifted away from the simple legacy Pro ($20) / Pro+ ($60) setup toward a wider tier lineup (including Plus at $8, Premium at $30, Super at $100, and Ultra at $200) with bundled usage pools and metered overage. Start on the free tier, see if the editor workflow clicks for you, and keep an eye on your usage before paying.

## Tier 2: Great Value Because It's Free or Subsidized

### [GitHub Copilot](https://github.com/features/copilot)

Copilot is reliable, integrates cleanly into almost every IDE, and is free for verified students through [GitHub Education](https://github.com/education/students).

**Copilot Student ($0)** gives you unlimited code completions, automatic model selection, and 200 AI credits per month. On paid individual plans, GitHub uses a straightforward credit model where 1 credit = $0.01 (and standard completions/next-edit suggestions don't draw from your credits):
- **Free ($0):** 2,000 completions/month and a small credit allowance.
- **Pro ($10/mo):** 1,500 monthly AI credits ($15 value) plus access to third-party agents.
- **Pro+ ($39/mo):** 7,000 monthly AI credits ($70 value) and access to premium models.
- **Max ($100/mo):** 20,000 monthly AI credits ($200 value) for heavy agent workloads.

I wouldn't pick Copilot over Codex for big autonomous tasks, but as a student there's no reason not to claim it for free IDE completions and backup credits.

### [Google Antigravity](https://antigravity.google/) (and what happened to Gemini CLI)

A lot changed on Google's side in the second half of 2026. Google moved personal Google accounts (Free, Google AI Pro, and Google AI Ultra) off the legacy **Gemini CLI** and onto **Google Antigravity** (both the desktop IDE and the Antigravity CLI). The old 1,000-requests/day free personal login on `gemini-cli` is gone; the original `gemini-cli` is now aimed at enterprise Gemini Code Assist licenses or Vertex/AI Studio API keys.

Antigravity doesn't have a standalone subscription; its quotas ride on your Google AI plan:
- **Free ($0):** Lightweight models (such as Gemini 4 Hydrogen) with weekly caps.
- **Google AI Pro ($19.99/mo):** Frontier models with 5-hour rolling refreshes under a weekly cap.
- **Google AI Ultra 5x ($99.99/mo) & 20x ($199.99/mo):** Higher-throughput tiers for heavy daily use.

You can also plug your own Google AI Studio API key directly into Antigravity if you want to bypass plan quotas. Best of all for students, Google's [student promotion](https://gemini.google/students/) (verified via SheerID: up to a free year of Google AI Pro in the US, or Google AI Plus in many other regions) carries over into Antigravity, making it a strong free or heavily discounted option for planning and multi-agent work.

### [OpenCode](https://opencode.ai/)

OpenCode is still one of the best terminal coding interfaces around. It's free and open source, feels similar to Claude Code, supports LSP, handles parallel sessions cleanly from one terminal, and lets you connect whichever providers or local models you want instead of locking you into one vendor.

Because the app itself is free, your cost depends entirely on the models you plug in. It's great for using free or cheap models on disposable tasks and switching to a frontier provider when you hit something tricky.

## Tier 3: Useful Supporting Tools

### [Google AI Studio](https://aistudio.google.com/)

AI Studio isn't a repo-aware coding agent, but it's great for testing prompts, comparing models, working with long context, and spinning up quick API prototypes.

The free API tier covers lightweight models (such as Flash and Hydrogen variants, typically capped around 250 requests/day on unpaid keys), while frontier reasoning models require paid billing. Just keep in mind that prompts on the free tier can be used by Google to train and improve its models.

### [Perplexity Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro)

Perplexity isn't a coding agent, but it's still my go-to for tracking down sources, comparing library docs, and getting unstuck before writing code.

The old free-year student promo is gone, replaced by **Education Pro** at **$10/month** (50% off standard Pro) for verified students and educators via SheerID. Make sure to sign up through a desktop browser rather than mobile app stores so the discount applies. Here's my [Perplexity referral link](https://plex.it/referrals/8N3ELADE) if you want to help me out.

## Pro Tips

### Put Instructions in the Repository

Don't paste the same long prompt into every new session. Add an `AGENTS.md` (or your tool's equivalent) to the root of your repo with setup commands, test commands, style conventions, architecture notes, and what "done" means. That way the agent has the right context from the first turn.

### Turn On LSP

LSP (Language Server Protocol) lets the coding agent see real-time editor diagnostics like type errors, missing imports, symbol definitions, and syntax issues while it edits. Turning it on saves a lot of wasted build-and-fix loops.

### Use Skills and Subagents

Skills are reusable workflows an agent can load on demand, and subagents are isolated workers for focused tasks like research, tests, reviews, or independent bug fixes. They're a huge upgrade once you get past single-prompt coding, as long as you don't point multiple editing agents at the same branch at the same time.

Good docs to start with:

- [Codex skills](https://learn.chatgpt.com/docs/build-skills)
- [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)

### Use One Branch or Worktree per Task

If you're running agents in parallel, give each independent task its own git branch or worktree. Keep scopes small, review changes through pull requests, and only merge once the checks pass. It's much easier than untangling overlapping edits in one working tree.

### Require Real Verification

Don't take an agent's word that a change works. Have it run the test suite, linter, type checker, build, and browser checks when relevant, inspect the actual command output, and read the diff yourself.

### Use an Agent App for Multi-Tasking

If you're juggling several agent sessions at once, a dedicated app like the [Codex app](https://developers.openai.com/codex/app) or [T3 Code](https://t3.codes/) is much easier to manage than a dozen terminal tabs. They're just cleaner interfaces for running the same agents in parallel, not separate model providers.

### Try Voice Dictation

[Wispr Flow](https://wisprflow.ai) is surprisingly good for dictating instructions, file names, and technical context without typing everything out. Here's my [referral link](https://wisprflow.ai/r?ARIO16) if you want to try it.

### Check the Data Policy

Before pasting private coursework, unpublished research, credentials, or work code into any tool (especially free tiers), check its data-retention and training settings. Turn on privacy mode where available, and never put real secrets or tokens in prompts.

## My Setup: [Compass](https://github.com/ariobarin/compass)

If you want to see the actual configuration I use day to day, check out **Compass**. It's my portable agent setup with the instructions, subagents, skills, workflows, and verification scripts I use across Codex and related tools.

## My Workflow

| Situation | Tool |
|-----------|------|
| Most coding tasks | **OpenAI Codex** |
| Starting from scratch and planning carefully | **Codex** or **Claude Code** |
| Quick, precise edits | **Claude Code** |
| Front-end work that needs to look good | **Claude Code**, verified in a real browser |
| Quick editor-first experiments | **Cursor** |
| Free IDE autocomplete for students | **GitHub Copilot** |
| Agent-first IDE / free Google AI Pro student promo | **Google Antigravity** |
| Open, provider-flexible terminal workflow | **OpenCode** |
| Research and source discovery | **Perplexity** |
| Reusable instructions, skills, and workflows | **Compass** |

At the end of the day, the specific model matters less than the workflow around it: give the agent clear context, isolate tasks on separate branches or worktrees, require real verification, and read the diff before merging.

## Sources

### Usage economics

- [SemiAnalysis subscription stress test](https://x.com/SemiAnalysis_/status/2064815044085318040)
- [Tom's Guide summary of the SemiAnalysis results](https://www.tomsguide.com/ai/the-math-doesnt-work-why-your-usd200-ai-subscription-is-secretly-worth-thousands)
- [Tom's Hardware summary of the SemiAnalysis results](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-costs-spike-as-subscriptions-hit-pricing-wall-firms-turn-towards-chinese-llms-open-source-models-to-extend-budget)

### Official pricing and limits

- [ChatGPT pricing](https://chatgpt.com/pricing/)
- [ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128)
- [Codex for Students](https://developers.openai.com/community/students)
- [Claude pricing](https://claude.com/pricing)
- [Claude Pro usage limits](https://support.claude.com/en/articles/8324991-about-claude-s-pro-plan-usage)
- [Claude Max & Ultra usage limits](https://support.claude.com/en/articles/11014257-about-claude-s-max-plan-usage)
- [GitHub Copilot pricing](https://github.com/features/copilot/plans)
- [GitHub Education for students](https://github.com/education/students)
- [Google Antigravity](https://antigravity.google/)
- [Gemini for Students](https://gemini.google/students/)
- [Cursor pricing](https://cursor.com/pricing)
- [Cursor for Students](https://cursor.com/students)
- [OpenCode](https://opencode.ai/)
- [Perplexity Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro)

Happy coding!

## License

This guide is licensed under [Creative Commons Attribution 4.0 International](./LICENSE). Share and adapt it with attribution.
