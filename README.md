# Agentic Engineering 101: AI Coding Tools for Students

A practical guide to AI coding agents for university students. Between student discounts, free trials, and heavily subsidized flat-rate plans, you can get a ridiculous amount of compute right now. Take advantage of it while you still have a `.edu` email.

> Last reviewed: December 17, 2026. Pricing, quotas, models, and student offers change constantly, so treat the numbers below as current snapshots and rough estimates rather than fixed guarantees.

## Quick Reference

| Tool | Plans & limits | Best for | Student perk |
|------|----------------|----------|--------------|
| **OpenAI Codex** | Free (limited) and Go ($8) for light use; **Plus ($20)** for regular work; **Pro 100 ($100)**, **Pro 200 ($200)**, and **Pro 500 ($500)** with shared weekly pools across ChatGPT and Codex. SemiAnalysis measured **Pro 200** at roughly **$2,084/mo** API-retail value on mid-tier models after OpenAI's limit cuts. | Multi-file tasks, repo-wide work, parallel agents, worktrees, and PRs. | [Eligible US and Canadian students get $100 in ChatGPT credits (2,500 credits) for Codex](https://developers.openai.com/community/students) |
| **Claude Code** | **Pro ($20/mo, or $17/mo annual)** has 5-hour and weekly limits. **Max ($100/mo)** gives 5x Pro usage + $100/mo in API credits. **Ultra ($200/mo)** gives 10x Pro weekly usage, no 5-hour limit for verified accounts, + $200/mo in API credits (~**$11,726/mo** API-retail value on Opus 5.5 per SemiAnalysis). | Best value per dollar on coding subscriptions, precise edits, planning, and front-end polish. | Mostly institution-wide through [Claude for Education](https://claude.com/solutions/education), no universal individual discount |
| **Google Antigravity** | **Free ($0)** with Gemini 4 Hydrogen and weekly caps; **Google AI Pro ($19.99/mo)** with Neon/Carbon; **Google AI Ultra** at $99.99 (5x) and $199.99 (20x, roughly **$10,400/mo** API-retail compute inside Antigravity per SemiAnalysis). Also supports BYO AI Studio API keys. | Planning, agent-first IDE workflows, and replacing the old personal Gemini CLI tier. | [Google AI Pro student promo](https://gemini.google/students/) (up to 1 year free in the US; AI Plus in other regions) carries over to Antigravity |
| **GitHub Copilot** | Free gives 2,000 completions/mo. Paid plans use AI credits ($0.01/credit): **Pro ($10)** includes $15, **Pro+ ($39)** includes $70, **Max ($100)** includes $200. | IDE integration, autocomplete, and reliable day-to-day completions. | [Copilot Student is free for verified students](https://github.com/education/students) (unlimited completions + 200 AI credits/mo) |
| **Grok Build (formerly Cursor)** | Rebranded after SpaceX acquired Cursor and rolled it into **The X Subscription**: Free ($0), **Plus ($8)** (Grok only), **Premium ($30)**, **Super ($100)**, **Ultra ($200)**. Claude/GPT/Gemini require Premium+ and are billed separately at API list prices. | Fast editor-first changes if you're already paying for X/Grok or want native Grok models. | The old free-year Cursor student deal is closed to new sign-ups; only occasional campus/event promos through [Cursor Students](https://cursor.com/students) |
| **OpenCode** | Free and open source. Plug in free models, local models, or whichever API provider makes sense for the task. | Flexible terminal UX with LSP support and great parallel sessions. | Free to install |
| **Google AI Studio** | Free API tier on lightweight models (around 250 requests/day on free keys); frontier reasoning models require paid billing. | Prompt testing, comparing models, and quick prototypes. | Free tier (note: free prompts can be used for training) |
| **Perplexity Education Pro** | **$10/month** (50% off standard Pro) for verified students and educators via SheerID. | Research, documentation lookup, and getting unstuck before writing code. | [Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro) |

### Subscription economics: what you actually get for $200/month

If you're wondering why almost everyone uses a flat-rate coding subscription instead of paying per token on the API, look at the **API-retail equivalent** (what the same token volume would cost at public API list prices).

In late 2026, [SemiAnalysis limit-tested the major AI coding subscriptions again](https://x.com/SemiAnalysis_/status/2128294233232585031), and the numbers flipped dramatically compared to mid-2026 (when OpenAI's old $200 Pro 20x tier hit ~$14,000/month and Anthropic's old Max 20x hit ~$8,000/month). OpenAI slashed limits on its $200 tier and added a $500 Pro tier to protect margins, while Anthropic and Google kept massive subsidies on the table:

| $200-tier subscription | Measured API-retail equivalent | Retail value / price | Key catch |
|------------------------|-------------------------------|----------------------|-----------|
| **Claude Ultra ($200/mo)** | ~$11,726/mo (on Opus 5.5) | ~58x | Flagship Fable is capped at 50% of your weekly limit; also includes $200/mo in API credits |
| **Google AI Ultra 20x ($199.99/mo) in Antigravity** | ~$10,400/mo (Gemini models) | ~52x | Subsidy only applies inside Antigravity; Gemini 4 Carbon's quota weight doubled in Dec 2026 |
| **ChatGPT Pro 200 ($200/mo)** | ~$2,084/mo (on GPT-6.1 Sol) | ~10x | Shared weekly pool across ChatGPT and Codex; Ultrafast burns quota much faster |

A few important caveats from the SemiAnalysis findings:
- **Flagship limits are closer than mid-tier limits.** The 5x+ gap between Anthropic and OpenAI is on daily-driver models (Opus 5.5 vs. GPT-6.1 Sol). On top flagship models (Fable vs. GPT-6 Astra), the raw subscription ceilings are much closer, and Anthropic caps Fable at half your weekly limit.
- **API-retail dollars aren't the same as work done.** Different models burn different token counts to finish the same task, and cache-heavy agent loops inflate list-price totals.
- **Limits are moving targets.** Labs actively A/B-test caps across identical accounts, and subscriptions consume a huge share of inference compute (40%+ at Anthropic) relative to revenue (~10%). Expect these numbers to keep shifting.

Even with all those caveats, flat-rate subscriptions still give you way more headroom per dollar than paying public API rates.

## Tier 1: Worth Paying For

### [Claude Code](https://claude.com/product/claude-code)

With the late-2026 tier overhaul and SemiAnalysis's numbers, Claude Code is now the best value per dollar in coding subscriptions by a wide margin. It's also still my favorite for planning, surgical edits, and front-end work where visual taste matters.

Anthropic's current individual tiers are straightforward:
- **Pro ($20/mo, or $17/mo billed annually):** Baseline access to Claude Code, subject to 5-hour and weekly usage limits.
- **Max ($100/mo):** 5x Pro's 5-hour and weekly limits, plus **$100/month in Claude Platform API credits**.
- **Ultra ($200/mo):** Replaced the old Max 20x tier. Gives 10x Pro's weekly usage, removes the 5-hour rolling limit for verified accounts, and includes **$200/month in Claude Platform API credits**.

**Claude Opus 5.5** is the default daily-driver workhorse in Claude Code and where the massive ~$11,726/month Ultra value comes from. **Claude Fable** (5.1/5.2) is the heavier flagship option for hard open-ended tasks, though it's capped at up to 50% of your weekly limit on Max and Ultra. On Pro, the 5-hour window can still feel tight during heavy coding sessions, so dropping the 5-hour cap on Ultra is a big quality-of-life upgrade.

There's still no universal individual student discount. Anthropic's education path is [Claude for Education](https://claude.com/solutions/education), which is licensed through universities.

### [OpenAI Codex](https://openai.com/codex/)

Codex is still one of the best overall coding agents for multi-file engineering work: reading an unfamiliar repo, planning a change, editing across modules, running tests, working in isolated worktrees, spawning subagents, and opening pull requests. **GPT-6.3 Astra** is very strong on large migrations and terminal-heavy tasks, with **GPT-6.2 Sol** as the everyday workhorse and **GPT-6 Luna** for light jobs.

The catch in late 2026 is the limits. Codex rides on regular ChatGPT plans: a limited Free tier, **Go ($8/mo)**, **Plus ($20/mo)**, and three Pro tiers: **Pro 100 ($100)**, **Pro 200 ($200)**, and **Pro 500 ($500)**. Pro tiers share a unified weekly pool across ChatGPT and Codex without 5-hour rolling caps, and Pro 200/500 add Ultrafast speed modes on select models (which eat through your weekly allowance much faster when turned on). Because OpenAI tightened limits on the $200 tier down to roughly $2,084/month in API-retail equivalent on Sol-class models, you don't get the practically unlimited headroom that Codex had in early 2026 unless you pay for Pro 500 or top up with pay-as-you-go ChatGPT credits.

Front-end visual polish is still a weak spot compared to Claude. Whenever UI details matter, I usually switch to Claude Code and verify the result in a real browser.

For students, the deal is still active: verified university students in the US and Canada can claim **$100 in ChatGPT credits (2,500 credits) for Codex** through [Codex for Students](https://developers.openai.com/community/students). They expire 12 months after the grant date and extend Codex usage inside ChatGPT rather than acting as raw API credits.

## Tier 2: Great Value Because It's Free or Subsidized

### [Google Antigravity](https://antigravity.google/) (and what happened to Gemini CLI)

A lot changed on Google's side in the second half of 2026. Google moved personal Google accounts (Free, Google AI Pro, and Google AI Ultra) off the legacy **Gemini CLI** and onto **Google Antigravity** (both the desktop IDE and the Antigravity CLI). The old 1,000-requests/day free personal login on `gemini-cli` is gone; the original `gemini-cli` is now aimed at enterprise Gemini Code Assist licenses or Vertex/AI Studio API keys.

Antigravity's quotas ride on your Google AI plan, powered by the **Gemini 4** lineup (**Hydrogen** for fast everyday execution, **Neon** as the paid default, and **Carbon** for heavyweight reasoning, plus **Orchestrator** routing that pairs Carbon/Neon planners with Hydrogen executors to stretch your quota):
- **Free ($0):** Gemini 4 Hydrogen with weekly caps.
- **Google AI Pro ($19.99/mo):** Unlocks Neon and Carbon with 5-hour rolling refreshes under a weekly cap.
- **Google AI Ultra 5x ($99.99/mo) & 20x ($199.99/mo):** Heavy-use tiers. SemiAnalysis measured roughly **$10,400/month** in Gemini compute inside Antigravity on the $199.99 plan, though Google doubled Carbon's quota weight in early December 2026 (cutting weekly Carbon allocations roughly in half while Neon and Hydrogen held steady).

You can also plug your own Google AI Studio API key directly into Antigravity if you want to bypass plan quotas. For students, Google's [student promotion](https://gemini.google/students/) (verified via SheerID: up to a free year of Google AI Pro in the US, or Google AI Plus in many other regions) carries straight over into Antigravity, making it one of the best subsidized options available right now.

### [GitHub Copilot](https://github.com/features/copilot)

Copilot is reliable, integrates cleanly into almost every IDE, and is free for verified students through [GitHub Education](https://github.com/education/students).

**Copilot Student ($0)** gives you unlimited code completions, automatic model selection, and 200 AI credits per month. On paid individual plans, GitHub uses a straightforward credit model where 1 credit = $0.01 (and standard completions/next-edit suggestions don't draw from your credits):
- **Free ($0):** 2,000 completions/month and a small credit allowance.
- **Pro ($10/mo):** 1,500 monthly AI credits ($15 value) plus access to third-party agents.
- **Pro+ ($39/mo):** 7,000 monthly AI credits ($70 value) and access to premium models.
- **Max ($100/mo):** 20,000 monthly AI credits ($200 value) for heavy agent workloads.

I wouldn't pick Copilot over Claude Code or Codex for big autonomous tasks, but as a student there's no reason not to claim it for free IDE completions and backup credits.

### [OpenCode](https://opencode.ai/)

OpenCode is still one of the best terminal coding interfaces around. It's free and open source, feels similar to Claude Code, supports LSP, handles parallel sessions cleanly from one terminal, and lets you connect whichever providers or local models you want instead of locking you into one vendor.

Because the app itself is free, your cost depends entirely on the models you plug in. It's great for using free or cheap models on disposable tasks and switching to a frontier provider when you hit something tricky.

## Tier 3: Useful Supporting Tools

### [Grok Build](https://cursor.com/) (formerly Cursor)

Cursor went through a huge change in late 2026: SpaceX acquired it, integrated it under xAI as **Grok Build**, and rolled billing into **The X Subscription** (sharing one weekly usage pool across Grok chat, image/voice, and Grok Build).

The new tiers for new sign-ups are:
- **Free ($0/mo):** Limited starter allowance on native models only.
- **Plus ($8/mo or $80/yr):** Grok models and Grok Build only; no Claude, GPT, or Gemini.
- **Premium ($30/mo or $300/yr):** 4x the Plus pool, bundling SuperGrok, X Premium+, and Grok Build (including Bugbot). Third-party models (Claude, GPT, Gemini) unlock here and above, **but are billed separately at API list prices** from prepaid credits.
- **Super ($100/mo)** and **Ultra ($200/mo):** 15x and 50x the Plus pool, respectively.

Legacy $20 Pro and $60 Pro+ plans only remain for existing subscribers, and the old free-year student deal is closed to new sign-ups (only occasional campus/event promos appear on [Cursor Students](https://cursor.com/students)). The editor UX is still fast, but if you want Claude or GPT models without paying $30/month plus raw API rates on top, you're much better off using Claude Code or Codex directly.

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
| Best subscription headroom, planning, precise edits, and front-end polish | **Claude Code** (verify UI in a real browser) |
| Repo-wide engineering tasks, migrations, and parallel worktrees | **OpenAI Codex** |
| Agent-first IDE / free Google AI Pro student promo | **Google Antigravity** |
| Free IDE autocomplete for students | **GitHub Copilot** |
| Open, provider-flexible terminal workflow | **OpenCode** |
| Fast editor-first edits (if already on X/Grok) | **Grok Build (formerly Cursor)** |
| Research and source discovery | **Perplexity** |
| Reusable instructions, skills, and workflows | **Compass** |

At the end of the day, the specific model matters less than the workflow around it: give the agent clear context, isolate tasks on separate branches or worktrees, require real verification, and read the diff before merging.

## Sources

### Usage economics

- [SemiAnalysis late-2026 subscription limit test (Anthropic 5x+ vs. OpenAI)](https://x.com/SemiAnalysis_/status/2128294233232585031)
- [SemiAnalysis mid-2026 subscription stress test (earlier baseline)](https://x.com/SemiAnalysis_/status/2064815044085318040)
- [Tom's Guide summary of the mid-2026 SemiAnalysis results](https://www.tomsguide.com/ai/the-math-doesnt-work-why-your-usd200-ai-subscription-is-secretly-worth-thousands)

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
- [Cursor / Grok Build pricing](https://cursor.com/pricing)
- [Cursor for Students](https://cursor.com/students)
- [OpenCode](https://opencode.ai/)
- [Perplexity Education Pro](https://www.perplexity.ai/help-center/en/articles/12590157-what-is-education-pro)

Happy coding!

## License

This guide is licensed under [Creative Commons Attribution 4.0 International](./LICENSE). Share and adapt it with attribution.
