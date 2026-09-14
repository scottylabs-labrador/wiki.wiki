How ScottyLabs uses AI coding agents — the workflow that keeps everyone's work compatible, and how to get access to a capable agent for $0.

**ScottyLabs / Labrador Incubator. Last verified 14 Sep 2026.** Vendor offers change fast — if something here is stale, edit the page or let an officer know.

If you are looking for AI review of an already-open PR, see [AI Code Reviewers](https://github.com/ScottyLabs/wiki/wiki/AI-Code-Reviewers) instead. This page is about agents you write code *with*.

## Contents

- [The one rule](#the-one-rule)
- [Ground rules](#ground-rules)
- [Git workflow](#git-workflow)
- [Keeping everyone consistent](#keeping-everyone-consistent)
- [Claim these first](#claim-these-first-free-30-min-total)
- [Also worth claiming](#also-worth-claiming)
- [Cursor](#cursor--read-this-before-asking)
- [Local agents](#local-agents)
- [Free API tiers](#free-api-tiers)
- [If you actually need to pay](#if-you-actually-need-to-pay)
- [Rules](#rules)
- [Getting started checklist](#getting-started-checklist)

---

## The one rule

**You are the author of every line you submit.** An agent is a very fast collaborator, not a co-signer. If you open a PR, you are saying you understand the diff, you ran it, and you can defend it in review. "The agent wrote it" is never an answer to a review comment.

Everything in the next three sections exists to make that rule practical at the scale of an org where everyone is running agents at once.

## Ground rules

- **Read the diff before you commit it.** Every line. If the diff is too big to read, it is too big to commit — see [Keep PRs small](#keep-prs-small).

- **Run the code.** Agents produce code that typecheck-passes and is still wrong. The [PR Process](https://github.com/ScottyLabs/wiki/wiki/PR-Process) already requires you to run the project locally and test your work; this does not change because an agent wrote it.

- **Never paste secrets into an agent.** No `.env` contents, no API keys, no database URLs, no user data. Most agents send your context to a third-party API, and several free-tier providers train on it. See [Credentials](https://github.com/ScottyLabs/wiki/wiki/Credentials).

- **Never let an agent run destructive Git commands unattended.** Specifically: `git push --force`, `git reset --hard`, `git rebase`, `git clean -fdx`, branch deletion, and `gh pr merge`. Approve these yourself, every time. Turn off auto-approve on any repo that has work you have not pushed.

- **Do not let an agent resolve merge conflicts on its own.** Conflicts are exactly where the agent lacks the context to know which side is correct, and a wrong resolution silently reverts someone else's work.

- **Disclose agent use in your PR description.** One line — e.g. "Scaffolded with Claude Code, reviewed and tested by hand." This is not a confession, it is calibration for your reviewer. Under-disclosing wastes their time.

## Git workflow

We use **feature branching off `staging`**. `staging` is the integration trunk, `main` is what is live. This is unchanged by agents — the full flow is documented in [PR Process](https://github.com/ScottyLabs/wiki/wiki/PR-Process). What follows is the agent-specific part.

### Branch naming

One branch per issue. Name it `<type>/<issue-number>-<short-slug>`:

```text
feat/142-map-search-filters
fix/207-calendar-timezone-offset
chore/88-bump-eslint
docs/91-contributing-guide
refactor/154-extract-auth-middleware
```

Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`. The issue number makes the branch trivially greppable months later, and it means two people (or two agents) working adjacent tasks can never collide on a branch name.

### One agent, one branch, one working directory

This is the single biggest source of agent-related chaos. Two agents running in the same checkout will overwrite each other's edits, stage each other's files, and produce a commit that belongs to neither task.

If you run more than one agent at a time, give each its own working directory with `git worktree`:

```bash
# from your main clone, with staging up to date
git fetch origin
git worktree add ../cmumaps-142 -b feat/142-map-search-filters origin/staging
git worktree add ../cmumaps-207 -b fix/207-calendar-timezone-offset origin/staging
```

Each directory is a full checkout sharing one `.git`, so this is cheap. Point one agent at each. When a branch is merged:

```bash
git worktree remove ../cmumaps-142
```

If you only ever run one agent at a time, a plain branch is fine.

### Commit hygiene

Agents commit often and describe changes badly. Before you request review, curate the history:

- Squash the `wip`, `fix lint`, and `try again` commits into meaningful ones.

- Write the commit messages yourself. A reviewer reads them to understand your intent, and an agent can only describe what changed, not why.

- Keep the branch rebased on `staging` (the "Update with rebase" button, as described in [PR Process](https://github.com/ScottyLabs/wiki/wiki/PR-Process)).

### Keep PRs small

Agents make it effortless to generate 2,000-line PRs. Nobody reviews those honestly — they get rubber-stamped, and the bugs ship.

Target **under roughly 400 lines of meaningful diff** per PR. If your agent went wide, split the work into stacked PRs, or throw the branch away and re-scope the task. Generated files (lockfiles, migrations, snapshots) do not count toward the limit, but call them out in the description.

### Watch for scope creep in the diff

Agents habitually "helpfully" reformat files you never touched, bump dependencies, rewrite unrelated comments, or regenerate lockfiles. Before pushing:

```bash
git diff --stat origin/staging...HEAD
```

If a file appears that has nothing to do with your issue, revert it. Frivolous changes are called out explicitly in our [self-review expectations](https://github.com/ScottyLabs/wiki/wiki/PR-Process).

### Ignore agent scratch files

Agent session files, plans, and caches should not end up in the repo. Add these to your **global** gitignore (`~/.config/git/ignore`), not the project's, unless the team agrees to it:

```gitignore
.claude/
.cursor/
.aider*
.agent-scratch/
```

The exception is shared agent config, covered next.

## Keeping everyone consistent

The way we stop everyone's agents from pulling one codebase in thirty directions is **committing the agent's instructions to the repo**, so every member's agent reads the same rules.

### Commit an agent instructions file

Each project repo should have an agent instructions file at its root, committed and code-reviewed like any other file:

- `AGENTS.md` — read by Codex, Cursor, Copilot, Cline, OpenCode, and others. Broadly supported, so write this one first.

- `CLAUDE.md` — read by Claude Code.

- `.cursor/rules/*.mdc` — Cursor-specific rules.

A good one is short and specific. Cover:

- How to install, run, test, and lint the project, with the exact commands

- The stack and any non-obvious architecture decisions

- Conventions an agent would otherwise guess wrong: file layout, naming, how state is managed, which utility to reuse instead of writing a new one

- Hard "do nots" — e.g. do not edit generated files, do not add dependencies without asking, do not touch `migrations/`

- A pointer to this page and to the project's contributing guide

Treat it as living documentation. When a reviewer catches your agent making the same mistake twice, the fix goes in the instructions file, not just in your branch. That is how the whole team gets the correction instead of just you.

### Let CI be the ground truth

Human review does not scale to agent-speed output. Automated checks do. Every project should enforce, on every PR:

- Formatter and linter

- Type checking

- Tests

- A build

Keep these fast and non-negotiable. An agent that can run the lint, typecheck, and test commands locally will fix most of its own mistakes before you ever see them — so put those commands in the agent instructions file.

### Review checklist for agent-assisted code

On top of normal review, specifically look for:

| Failure mode | What it looks like |
| --- | --- |
| Invented APIs | Calls to functions, props, or env vars that do not exist in this codebase |
| Duplicated logic | A new helper that reimplements something already in `lib/` or `utils/` |
| Dropped error handling | Happy path only, or `catch` blocks that swallow errors silently |
| Silent behavior change | An unrelated default, timeout, or config value quietly edited |
| Tests that assert nothing | Tests written to pass rather than to catch regressions, or mocks of the exact thing under test |
| Stale comments | Comments describing what the code did before the agent changed it |
| Dependency drift | New packages added to solve something the stack already does |
| Over-abstraction | Three layers of indirection for one call site |

[CodeRabbit](https://github.com/ScottyLabs/wiki/wiki/AI-Code-Reviewers) runs on our PRs automatically and catches some of this. It is a first pass, not a reviewer.

### If you do not understand the code, stop

You will occasionally end up with a working diff you cannot explain. That is a signal, not a win. Either have the agent walk you through it until you can defend it, or discard it and write it yourself. Shipping code nobody on the team understands is how a project becomes unmaintainable, and you are the one on the hook for it in review.

---

## Member access guide

**You should not be paying for a coding agent as a CMU student.** Between the offers below there is roughly $1,500/yr of tooling available for $0. Work down the list in order — the first four take about 30 minutes total and cover most people completely.

## Claim these first (free, ~30 min total)

| # | What | You get | How |
| --- | --- | --- | --- |
| 1 | **Kiro Students (AWS)** | 1,000 credits/mo for 12 months — the same allowance as Kiro Pro ($20/mo). IDE + CLI + Kiro Web | CMU is on the eligible list. Sign in at [kiro.dev/students](https://kiro.dev/students) with your Andrew email, then hit the "You are eligible" banner and verify through SheerID (~1 min) |
| 2 | **GitHub Student Developer Pack** | Copilot Student (unlimited completions + 300 premium requests/mo), free JetBrains IDEs, GitHub Pro, $100 Azure, $200 DigitalOcean, domains | [education.github.com/pack](https://education.github.com/pack). Use a personal GitHub account, not an org-managed one. Approval is usually same-day on a school email |
| 3 | **Codex student credits (OpenAI)** | $100 (2,500 credits) toward Codex | [chatgpt.com/codex/students](https://chatgpt.com/codex/students). Works on the free ChatGPT plan — no subscription needed. US/Canada only, SheerID. Credits expire 12 months after grant |
| 4 | **Google AI Pro, free 12 months** | Antigravity (IDE + CLI), Jules, higher Gemini quotas, NotebookLM, 2TB | US students, redeem by 31 Dec 2026. Do this one before the deadline even if you do not use it yet |

Notes on 1–4:

- Kiro credits **do not roll over** month to month. Use them or lose them.

- Copilot Student is **auto-model-selection only** since June 2026 — you cannot hand-pick Opus or Sonnet. Fine for completions and agent mode, not for model-sensitive work.

- The Codex credits are **not API credits**. They extend Codex usage inside ChatGPT only.

## Also worth claiming

- **ChatGPT Plus, 4 free months** — US students, claim by 31 Oct 2026 at [chatgpt.com/students/2026](https://chatgpt.com/students/2026). Stacks with the Codex credits. Requires a payment method up front and auto-renews at $20/mo, so set a cancel reminder.

- **Zed Pro**, free year for verified students. Separate account, separate quota.

- **Google Antigravity free tier** — no card, no verification. Weekly rate limits rather than feature limits, and Google's pricing page currently lists Claude Sonnet/Opus and gpt-oss-120b on it alongside Gemini. Good zero-friction default.

- **JetBrains pack** — comes with the Student Developer Pack, renews annually while you are verified.

**The strategy is stacking.** No single free tier carries a full project. Five accounts across five vendors, each with its own limit pool, does. When one throttles, switch.

## Cursor — read this before asking

Cursor closed the free 12-month student Pro program to new sign-ups on **25 June 2026** (they cited fraud). If you redeemed before that date you keep it until it expires. What is actually available now:

- **Free Hobby tier** — no verification, no card. Composer, Tab, limited agent requests.

- **Campus / online event promotions** starting fall 2026. This is the main route in. Allen and Llasya are the DRIs — watch `#labrador`.

- **Academic credits form** — open now for master's students, PhD candidates, researchers, and educators. If you are on a research team, apply.

## Local agents

Worth setting up for three reasons: **privacy** (lab code, unpublished research, private repos), **offline**, and **dodging rate limits** when everything else is throttled. It is not better output — the best laptop setup still lands below what Copilot and Kiro give you for free, and well below frontier.

### Hardware floor

Agentic work needs **24GB VRAM or 32GB unified memory**. Below that you get autocomplete; agents break. Assuming Q4_K_M quantization (~0.55–0.6 bytes/param) plus KV cache headroom:

| Memory | Realistic machine | Best model | Size | SWE-bench Verified |
| --- | --- | --- | --- | --- |
| 8GB VRAM / 16GB Mac | RTX 4060 laptop, M4 Air | Qwen2.5-Coder-7B | ~4.7GB | Not viable for agents |
| 12GB VRAM | RTX 4070 laptop | DeepSeek-Coder-V2-Lite 16B | ~12GB | Not viable for agents |
| 16GB VRAM / 24GB Mac | RTX 4090 laptop, M4 Pro 24GB | Qwen2.5-Coder-14B | ~9GB | Marginal |
| **24GB VRAM / 32GB Mac** | **RTX 5090 laptop, M4 Pro 32GB** | **Qwen3-Coder-30B-A3B** | **~18GB** | **51.9%** |
| 48–64GB Mac | M4 Max 48/64GB | Qwen3-Coder-Next (80B-A3B) | 48.7GB | 71.3% |
| 64GB Mac | M4 Max 64GB | gpt-oss-120b / GLM-4.5-Air | ~60GB | Air: 57.6% |
| 128GB Mac | M4 Max 128GB | Above at Q8, longer context | — | — |

**Why a 30B model fits on a laptop:** it is a mixture-of-experts with only ~3.3B active parameters. All 30B sits in memory; only ~3B computes per token.

### Repos to set this up

Model servers — pick one:

- [Ollama](https://github.com/ollama/ollama) — easiest. One command to pull and serve, OpenAI-compatible endpoint on `:11434`.

- [llama.cpp](https://github.com/ggml-org/llama.cpp) — more control, better throughput, best on Apple Silicon. `llama-server` gives you an OpenAI-compatible API.

Agents that talk to them:

- [OpenCode](https://github.com/anomalyco/opencode) — terminal agent, 75+ providers plus local via Ollama / LM Studio / llama.cpp. Most-starred open source coding agent. (Repo moved from `sst/opencode`.)

- [Cline](https://github.com/cline/cline) — VS Code agent. Turn on "Use Compact Prompt" for local runs or you will blow the context window.

- [Aider](https://github.com/Aider-AI/aider) — terminal, git-native, auto-commits.

- [Qwen Code](https://github.com/QwenLM/qwen-code) — Gemini CLI fork; you can swap the backing model at runtime to any OpenAI-compatible endpoint.

- [Continue](https://github.com/continuedev/continue) — IDE autocomplete + chat rather than a full agent.

- [llama.vscode](https://github.com/ggml-org/llama.vscode) — from the llama.cpp team, agent mode with built-in file/grep/test tools.

Routing / gateway (one endpoint over many providers, with failover):

- [OmniRoute](https://github.com/diegosouzapw/OmniRoute) — MIT, hundreds of providers including a large number of free tiers, quota-aware auto-fallback. Drop-in backend for Claude Code, Codex, Cursor, Cline, and Copilot.

- [LiteLLM](https://github.com/BerriAI/litellm) — the heavier, more battle-tested option.

Reference:

- [Hugging Face's official local-agents walkthrough](https://huggingface.co/docs/hub/agents-local) (llama.cpp server → agent).

- [Free-tier comparison table](https://github.com/inmve/free-ai-coding), kept current.

### 60-second quickstart (Ollama + Aider)

```bash
# 1. install the model server
curl -fsSL https://ollama.com/install.sh | sh     # macOS: brew install ollama

# 2. pull a coding model sized to your machine (see table above)
ollama pull qwen3-coder:30b

# 3. install and point an agent at it
python -m pip install aider-install && aider-install
aider --model ollama/qwen3-coder
```

For OpenCode, the equivalent is a provider block in `~/.config/opencode/opencode.json` pointing at `http://localhost:11434/v1`.

**One machine can serve the whole team.** If someone has a 64GB M4 Max, `ollama serve` on the ScottyLabs network is an endpoint everyone else can point an agent at. We do not need ten of these.

## Free API tiers

For projects that **call** models, not for coding assistance. Use these when your app needs an LLM, not when you need a coding agent.

- **Google AI Studio** — the most usable free access to a frontier closed model.

- **Groq** — very fast, OpenAI-compatible, good for latency-sensitive demos.

- **Cerebras** — high throughput, ~1M tokens/day on open-weights models.

- **Mistral** — roughly 1B tokens/month on the Experiment tier, but you must opt into training on your data.

- **GitHub Models**, **Cloudflare Workers AI**, **OpenRouter** free model slots.

Two things to know:

- **Free tiers are funded by your prompts.** Assume your data trains the model. See [Rules](#rules).

- **Provider model lists get silently pruned.** Pick a model hosted by two or more providers (gpt-oss-120b is on both Groq and Cerebras) and configure the second as failover, or your project breaks the week before demo day.

## If you actually need to pay

Before you do: are all four items in [Claim these first](#claim-these-first-free-30-min-total) claimed? Almost nobody who has claimed all four needs to pay.

- **Claude Pro** — $17/mo on annual ($200 up front) or $20 monthly. Cheapest entry that includes Claude Code. Sonnet, Opus, Cowork, Design.

- **Z.ai GLM Coding Plan** — from $18/mo. Ships an Anthropic-compatible endpoint, so it drops straight into Claude Code, Cline, or OpenCode as a backend. Cheapest way to get a real agent if you have burned your free quotas.

- **Claude Max** — from $100/mo, 5x or 20x Pro usage. Only if you are running agents most of the day.

- **Team seats** — if a Labrador project team needs shared access, talk to Sam rather than buying individually. Team is $20/seat/mo annual with Claude Code included, and seats can be mixed Standard/Premium.

## Rules

These are not suggestions — breaking them gets accounts terminated, sometimes retroactively.

- **Never share a login.** Anthropic's Consumer Terms state you may not share account credentials or make your account available to someone else, and OpenAI's terms say the same. Their systems flag simultaneous logins from different locations and parallel sessions from different fingerprints. If a team needs shared access, we buy seats.

- **Never buy a resold account.** The "$115/yr full-access Cursor Pro" marketplaces are the same violation with a stranger holding your password.

- **Nothing private goes through a free tier.** No lab code, no unpublished research, no incubated company's private repo, no client data. Free tiers generally train on your inputs. Use local models or a paid tier for anything under NDA or embargo.

- **Check your course policy.** Free access does not settle whether you may use an agent on a given assignment. Read the syllabus; some CMU courses spell this out explicitly and some do not.

- **One account per person, one key per person.** If we run a shared gateway, everyone gets their own key so limits and attribution are per-person and we can revoke one without rotating everyone.

## Getting started checklist

For a new contributor who wants to use an agent on a ScottyLabs project:

1. Read [Base Contributing Guide](https://github.com/ScottyLabs/wiki/wiki/Base-Contributing-Guide) and [PR Process](https://github.com/ScottyLabs/wiki/wiki/PR-Process) first. The agent does not change any of it.

2. Claim all four items in [Claim these first](#claim-these-first-free-30-min-total). About 30 minutes, and you are done paying for tools.

3. Get repo access through [Governance](https://github.com/ScottyLabs/governance) and pick an issue.

4. Read the repo's `AGENTS.md` / `CLAUDE.md` yourself before pointing an agent at it. If the repo does not have one, that is a great first contribution.

5. Branch off `staging` using the naming convention above.

6. Add the scratch-file entries to your global gitignore.

7. Turn off auto-approve for Git and shell commands until you know the project well.

8. Build, run, and test before you open the PR, then self-review the full diff.

9. Note your agent use in the PR description.

## Questions

Ask in [Slack](https://github.com/ScottyLabs/wiki/wiki/Communication). If you find something on this page that is out of date, fix it — that is what a wiki is for.
