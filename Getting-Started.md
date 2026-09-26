# Getting Started

Welcome to Labrador! This page takes you from "I just joined" to "my machine is
set up, I'm registered, and I've shipped something."

It assumes **zero prior software experience**. If a step is already done, skip
it. If a step breaks, that is normal and expected — there is a fix in
[Troubleshooting](#troubleshooting), and every one of us got stuck on this the
first time.

> ### Bootcamp 0
>
> This page **is** Bootcamp 0.
>
> **We're doing this together on Saturday, Sep 19, 3–4pm, in the Swartz Center.**
> Sam walks through the whole thing live and gets everyone onboarded. Come to
> that session and you will leave set up.
>
> **If you can, do steps 1–5 beforehand** — it'll take about 30 minutes, and it means we
> spend the hour on the interesting parts instead of clicking buttons and watching installations. But
> **if you haven't touched any of it, come anyway.** We'll do it live. Showing up
> unprepared is fine; not showing up and not doing anything is the only real problem.
>
> Just bring a laptop.
>
> | | |
> |---|---|
> | **Before Sat Sep 19** *(optional headstart)* | Steps 1–5 — accounts and installs |
> | **Sat Sep 19, 3–4pm, Swartz Center** | Everything — we go start to finish together |
> | **Sat Sep 26, EOD** | Hard deadline if you can't make the 19th |
>
> Can't make Saturday? Work through this page on your own and come to catch-up
> office hours Sep 26, 2:30–3pm with Haresh. Times are also on the
> [calendar](https://calendar.google.com/calendar/u/0/embed?src=admin@scottylabs.org).

**Budget about 90 minutes** if you're doing it solo.

## What you'll have when you're done

- Access to Slack, the GitHub org, the Google Drive, and the mailing list
- Git and an editor working on your machine
- A free AI coding agent, set up and tested
- Your first merged pull request
- A small app you built and published

---

## The order, and why it matters

```text
NICE TO HAVE BEFORE SATURDAY  (~30 min)
 1-3   Accounts — Slack, GitHub, Student Pack
 4-5   Your machine — Git, an editor

AT THE SESSION  (Sat Sep 19, 3-4pm)
  6    Link your accounts in Keycloak      <- must happen BEFORE step 7
  7    Open your Goldador PR               <- a reviewer merges these live
  8    Set up an AI coding agent
  9    Build a tiny todo app and push it   <- while your PR is being reviewed
 10    Confirm your Goldador PR merged
 11    Submit the Google Form
```

Two things drive this order.

**Steps 1–3 involve waiting on other people.** Your Slack invite arrives by
email, and Student Pack approval is usually same-day but not instant. Doing them
ahead means you're not waiting on an inbox during the session. If you don't get
to them, we'll sort it out in the room.

**Step 6 has to come before step 7.** Goldador can only grant you access to
accounts you've already linked in Keycloak.

---

## Words you'll see

You don't need to memorize these. Come back when one confuses you.

| Term | What it means |
|---|---|
| **Repository** ("repo") | A project folder that Git tracks. Lives on GitHub, and as a copy on your machine. |
| **Clone** | Download a repo to your machine so you can work on it. |
| **Fork** | Your own copy of someone else's repo, under your account. You can't edit theirs directly; you edit your fork. |
| **Commit** | A saved snapshot of your changes, with a message explaining them. |
| **Push** | Upload your commits to GitHub. |
| **Branch** | A parallel line of work, so you don't disturb the main version. |
| **Pull request** ("PR") | A request to merge your changes into the original repo. Where review happens. |
| **CI** | Automated checks that run on your PR — formatting, tests, validation. |
| **Merge** | Your changes get accepted into the main version. This is the finish line. |
| **OIDC / Keycloak** | How ScottyLabs knows who you are across Slack, GitHub, and our servers. |

---

## 1. Join Slack and TartanConnect

Everything downstream depends on this, including the Slack account you'll link
in step 6.

1. Join ScottyLabs on
   [TartanConnect](https://tartanconnect.cmu.edu/scottylabs/club_signup). This
   also adds you to the mailing list.
2. You'll get an email with an invite link to
   [ScottyLabs Slack](https://scottylabs.slack.com). Accept it.
3. Join **`#labrador`**. Ask any and all questions here! Questions are exactly what the channel is for,
   and nobody will think less of you for it.

> Slack is our primary platform. There's a Discord too, but that's mostly the
> Tech committee.

## 2. Create a GitHub account

GitHub is where all our code lives. If you already have an account, use it and
skip ahead.

1. Sign up at [github.com/signup](https://github.com/signup).
2. **Use a personal account, not a school-managed one.** Managed accounts are
   blocked from the Student Developer Pack in step 3.
3. Add your `@andrew.cmu.edu` address as a secondary email and verify it
   (**Settings → Emails**). Step 3 needs it.
4. Turn on two-factor authentication (**Settings → Password and authentication**).
   Required to join the org.

> ### Pick your username carefully
>
> It becomes the filename of your Goldador record
> (`members/<your-username>.toml`) and how the committee's entire permission
> system identifies you. `jsmith` ages better than `xX_coderboi_Xx`.

## 3. Claim the GitHub Student Developer Pack

Approval is usually same-day but can take longer — **start it now** and let it
process while you do steps 4–7.

Apply at [education.github.com/pack](https://education.github.com/pack) with
your verified Andrew email.

You get GitHub Copilot Student (unlimited completions + 300 premium
requests/month), free JetBrains IDEs, GitHub Pro, $100 Azure credit, $200
DigitalOcean credit, and free domains.

## 4. Install and configure Git

Git tracks changes to code. You'll use it constantly.

### Install

**macOS** — open Terminal and run `git --version`. If it isn't installed, macOS
offers to install the developer tools. Accept.

**Windows** — install [Git for Windows](https://git-scm.com/download/win) and
take the defaults. This gives you **Git Bash**, a terminal that understands the
commands in our docs. **Use Git Bash, not Command Prompt or PowerShell** —
almost every "command not found" problem on Windows is this.

**Linux** — `sudo apt install git`, or your distro's equivalent.

### Configure

Tell Git who you are. Run these in your terminal, substituting your details:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-andrew-id@andrew.cmu.edu"
```

### Sign in to GitHub from your terminal

Install the [GitHub CLI](https://cli.github.com/), then run:

```bash
gh auth login
```

Choose **GitHub.com** → **HTTPS** → **Login with a web browser**, and follow the
prompts.

> We recommend `gh auth login` over SSH keys. SSH keys are a classic place to
> lose an hour, and `gh` does the same job in about 60 seconds. Learn SSH later,
> when you want to.

### Ignore agent scratch files globally

AI agents leave session files behind. Keep them out of every repo you touch by
adding them to your **global** ignore file rather than each project's:

```bash
git config --global core.excludesfile ~/.gitignore_global
printf '.claude/\n.cursor/\n.aider*\n.agent-scratch/\n' >> ~/.gitignore_global
```

## 5. Install an editor

Install [Visual Studio Code](https://code.visualstudio.com/). It's our default
and what our documentation assumes.

[Cursor](https://cursor.com/) is an optional alternative — a VS Code fork with
AI built in.

> ### About Cursor's student discount
>
> Cursor **closed its free 12-month student Pro program to new sign-ups on 25
> June 2026** (they cited fraud). If you redeemed before that date you keep it
> until it expires. Otherwise you get the free Hobby tier only.
>
> Don't spend time hunting for a discount that no longer exists. Campus
> promotions are expected to return in fall 2026 — watch `#labrador`.

## 6. Link your accounts in Keycloak

Keycloak is our identity provider. Linking here is what lets Goldador actually
grant you access to things.

1. Go to
   [Keycloak account security](https://idp.scottylabs.org/realms/labrador/account/account-security/linked-accounts).
2. Create an account if you don't have one.
3. Link your **GitHub** account.
4. Link your **Slack** account. Be signed in to
   [ScottyLabs Slack](https://scottylabs.slack.com) in the same browser first,
   or the link fails.

> **Do this before step 7.** Registering in Goldador without linked accounts
> means the sync has nothing to connect you to.

## 7. Open your Goldador PR

[Goldador](https://goldador.scottylabs.org/) is our permission-as-code system.
Your membership, your team, and your access all live in it as plain text files,
reviewed like code.

**This is also your first real pull request** — deliberately, on a task where the
change is two lines.

### What registering gets you

As a **member**, you get:

- The [GitHub organization](https://github.com/scottylabs-labrador)
- The [Google Drive](https://drive.google.com/drive/folders/0AGTPPYnbmAAzUk9PVA)
- The [Google Group](https://groups.google.com/a/andrew.cmu.edu/g/sl-labrador)

> **You only need the member part right now.** Goldador also handles project
> team access (repos, secrets, team Slack channels) but that comes later, once
> teams are sorted. Ignore anything about teams for now.

### Steps

1. **Fork** the repo: 
   [one-click fork link](https://github.com/scottylabs-labrador/goldador/fork).

2. **Clone your fork** (replace `<your-username>`):

   ```bash
   git clone https://github.com/<your-username>/goldador.git
   cd goldador
   ```

3. **Open it in VS Code** and install the recommended extensions so TOML
   auto-formats on save — Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) →
   *Extensions: Show Recommended Extensions*. This prevents the most common CI
   failure. Details in
   [CONTRIBUTING.md](https://github.com/scottylabs-labrador/goldador/blob/main/.github/CONTRIBUTING.md#editor-setup).

4. **Create your member file** at `members/<your-github-username>.toml`. The
   filename must match your GitHub username **exactly**, including case:

   ```toml
   full-name = "Your Name"
   andrew-id = "your-andrew-id"
   ```

   That's the entire file — two lines, one new file, nothing else. Optional
   fields are in the
   [member schema](https://github.com/scottylabs-labrador/goldador/blob/main/docs/schemas/member.md).

   > **Don't touch anything in `teams/`.** That's for later.

5. **Commit and push:**

   ```bash
   git add members/<your-github-username>.toml
   git commit -m "feat(member): add <Your Name>"
   git push
   ```

6. **Open the PR** against
   [the base repository](https://github.com/scottylabs-labrador/goldador/compare).
   Base branch is `main`.

### What happens next

[CODEOWNERS](https://github.com/scottylabs-labrador/goldador/blob/main/.github/CODEOWNERS)
automatically requests reviewers. Then:

1. **A reviewer manually approves the CI run.** This is a safety check against
   malicious code in PRs from forks — CI sitting idle is expected, not broken.
2. All CI checks must pass. The
   [validator README](https://github.com/scottylabs-labrador/goldador/tree/main/meta/validator)
   explains what's checked.
3. A reviewer squash-merges it.

If a reviewer converts your PR to a draft and leaves comments, that's the normal
process, not a rejection. Fix them, then
[mark it ready for review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review)
again — that notifies reviewers automatically. No need to ping anyone unless
it's been a few days.

> **At the Sep 19 session** we'll have a reviewer approving and merging live, so
> most PRs should land in the room. Outside the session, expect it to take
> longer.

**Don't wait on the merge — go start steps 8 and 9.**

## 8. Set up an AI coding agent

You should not be paying for a coding agent as a CMU student. The full guide —
including local models, free API tiers, and the rules — is on
**[AI-Coding Agents](https://github.com/scottylabs-labrador/wiki/wiki/AI%E2%80%90Coding-Agents)**.
Read it before your first project PR. The short version:

### Claim these

| Offer | What you get | Eligibility |
|---|---|---|
| **[GitHub Student Pack](https://education.github.com/pack)** | Copilot Student — unlimited completions + 300 premium requests/mo | Anyone with a verified school email |
| **[Kiro Students](https://kiro.dev/students)** (AWS) | 1,000 credits/mo for 12 months — IDE, CLI, and Web | CMU is on the eligible list |
| **[Google AI Pro](https://blog.google/innovation-and-ai/products/gemini-app/student-offer-google-ai/)** | 12 months free — Antigravity, Jules, Gemini, NotebookLM, 2TB | **US only**, redeem by 31 Dec 2026 |
| **[Codex credits](https://chatgpt.com/codex/students)** | $100 toward Codex, works on the free ChatGPT plan | **US/Canada only** |
| **[ChatGPT Plus](https://chatgpt.com/students/2026)** | 4 free months | **US only**, by 31 Oct 2026 — auto-renews, set a cancel reminder |

> ### International students
>
> Codex, ChatGPT Plus, and Google AI Pro are US/Canada-only and verified through
> SheerID. **The Student Pack and Kiro work for everyone**, and either one is
> more than enough for Bootcamp 0. You are not missing a requirement.

A few notes: Kiro credits **don't roll over** month to month. Copilot Student is
auto-model-selection only since June 2026 — fine for completions and agent mode,
not for model-sensitive work. The Codex credits extend Codex inside ChatGPT;
they are **not** API credits.

**The strategy is stacking.** No single free tier carries a whole project. Several
accounts across several vendors, each with its own limit pool, does. When one
throttles, switch.

### For step 8, you just need one

Set up **at least one agent** and confirm it can read and edit files in your
editor. That's the whole requirement.

### Running agents safely

The full rules are on the AI-Coding Agents page, but three carry over into what
you're about to do:

- **You are the author of every line you submit.** "The agent wrote it" is never
  an answer to a review comment.
- **Never paste secrets into an agent** — no API keys, no `.env` contents, no
  database URLs.
- **Never let an agent run destructive Git commands unattended** —
  `git push --force`, `git reset --hard`, `git rebase`, branch deletion. Approve
  those yourself, every time.

## 9. Build a tiny todo app and push it

The point isn't the app. The point is proving your whole chain works: **agent →
editor → Git → GitHub**.

**Keep it small.** One page: add a task, check it off, delete it. Do not build a
product.

1. Make a new folder and open it in your editor.
2. Ask your agent to build it. This prompt works:

   > Build a minimal todo list web app in a single `index.html` file using plain
   > HTML, CSS, and JavaScript. I can add a task, mark it done, and delete it.
   > Tasks persist in localStorage. No frameworks, no build step. Then add one
   > button that sends the text of my todo list to an AI API and shows a
   > one-sentence summary of what my day looks like.

3. **Run it** — open `index.html` in your browser — and confirm it works.
4. **Take a screenshot** of it running. The form asks for this.

### The AI API call

Get a free API key from **[Google AI Studio](https://aistudio.google.com/apikey)**.
Alternatives: [Groq](https://console.groq.com/) (very fast, OpenAI-compatible) or
[OpenRouter](https://openrouter.ai/).

> ### NEVER commit an API key
>
> Committing an API key is the equivalent of putting your Google drive password on your LinkedIn 💀
> 
> Put it in a file called `.env`, and add `.env` to a file called `.gitignore`
> **before** you commit anything. Ask your agent to set both up, then check the
> result yourself.
>
> If you push a key by accident, **revoke it immediately** — assume it's
> compromised the second it reaches GitHub. Deleting the commit is not enough.
>
> For a static page with no backend, the key is visible in the browser anyway.
> Use a throwaway key with no billing attached and treat this as a toy. Real
> projects keep keys on a server — you'll cover that in Bootcamp 1.

Free tiers are generally funded by your prompts, so assume your data trains the
model. Never send private repos, unpublished research, or user data through one.

### Push it to a public repo

```bash
git init
git add .
git commit -m "feat: minimal todo app"
gh repo create my-todo-app --public --source=. --push
```

Then confirm on GitHub that the repo is **public** and that `.env` is **not** in
it.

## 10. Finish Goldador

Return to your PR from step 7. Address any review comments, mark it ready for
review, and get it merged.

**Bootcamp 0 isn't complete until your Goldador PR is merged** — that's the step
that actually grants your access. Everything else is practice; this one is real.

## 11. Submit the Google Form

**[Submit here →](https://forms.gle/LjWQmH3ZwRQYdhuG8)**

You'll need:

- Your **merged** Goldador PR link
- Your todo app repo link (public)
- Your screenshot of it running

That's Bootcamp 0 done.

---

## Troubleshooting

### Git and the terminal

**`git` is not recognized (Windows).** You're in Command Prompt or PowerShell.
Open **Git Bash** instead. If it still fails, reinstall Git for Windows and
restart your terminal.

**`gh: command not found`.** The GitHub CLI is a separate install from Git —
see [cli.github.com](https://cli.github.com/). Restart your terminal afterward.

**`gh auth login` fails or hangs.** Choose HTTPS, not SSH. If the browser flow
won't complete, use the one-time code option it offers.

**"Support for password authentication was removed."** You're on an old
credential. Run `gh auth login` and let it handle authentication.

### Goldador

**Permission denied when pushing.** You're pushing to the base repo instead of
your fork. Run `git remote -v` — the URL should contain *your* username. You
cannot push directly to the base repo, and that's by design.

**CI isn't running.** Expected. A reviewer approves the CI run manually before it
starts. At the Sep 19 session someone is doing this live; otherwise, wait.

**CI failed on my TOML.** Nearly always one of two things: the filename doesn't
match your GitHub username exactly (it's case-sensitive), or formatting. Install
the recommended VS Code extensions so it auto-formats, then commit again.

**My PR was converted to a draft.** That's the normal review cycle, not a
rejection. Address the comments and mark it ready for review again.

### Accounts

**Keycloak won't link my Slack.** Sign in to
[ScottyLabs Slack](https://scottylabs.slack.com) in the same browser first, then
retry.

**Student Pack was rejected.** Usually an unverified Andrew email or a
school-managed GitHub account. Fix both and reapply.

**I never got the Slack invite.** Check spam, then ask in TartanConnect or email
[ops@scottylabs.org](mailto:ops@scottylabs.org).

### Agents and the todo app

**My agent wrote code that doesn't work.** Normal. Paste the exact error back to
it. If it loops more than a few times, start a fresh conversation — long broken
conversations get worse, not better.

**The AI API call returns 401 or 403.** Your key is wrong, expired, or not being
read from `.env`. Print the variable to confirm it's loading before debugging
anything else.

**I committed my API key.** Revoke it at the provider immediately, generate a
new one, and make sure `.env` is in `.gitignore` before committing again.

### Still stuck?

Ask in **`#labrador`** and paste the **exact error message** — the two lines that
actually broke are far more useful than a screenshot of your whole screen.

In person (**Bootcamp 0.5**), also on the
[calendar](https://calendar.google.com/calendar/u/0/embed?src=admin@scottylabs.org):

- **Sat Sep 19, 3–4pm, Swartz Center — Sam.** The main onboarding session. We go
  through all of this together.
- **Sat Sep 26, 2:30–3pm — Haresh.** Catch-up office hours if you missed the
  19th or are still stuck.

Bring your laptop and the exact error.

---

## Resources

### Start here

| Resource | Link |
|---|---|
| **Bootcamp 0 submission form** | [forms.gle/LjWQmH3ZwRQYdhuG8](https://forms.gle/LjWQmH3ZwRQYdhuG8) |
| Labrador Wiki | [github.com/scottylabs-labrador/wiki/wiki](https://github.com/scottylabs-labrador/wiki/wiki) · [wiki.scottylabs.org](https://wiki.scottylabs.org) |
| FAQ | [FAQ](https://github.com/scottylabs-labrador/wiki/wiki/FAQ) |
| Calendar — events, work sessions, office hours | [Google Calendar](https://calendar.google.com/calendar/u/0/embed?src=admin@scottylabs.org) |
| Who's who | [scottylabs.org/team](https://www.scottylabs.org/team) |

### Communication and membership

| Resource | Link |
|---|---|
| TartanConnect signup | [tartanconnect.cmu.edu](https://tartanconnect.cmu.edu/scottylabs/club_signup) |
| ScottyLabs Slack | [scottylabs.slack.com](https://scottylabs.slack.com) |
| Google Group — announcements | [sl-labrador](https://groups.google.com/a/andrew.cmu.edu/g/sl-labrador) |
| Google Drive | [Shared drive](https://drive.google.com/drive/folders/0AGTPPYnbmAAzUk9PVA) |
| GitHub org | [scottylabs-labrador](https://github.com/scottylabs-labrador) |

### Goldador — registration and permissions

| Resource | Link |
|---|---|
| Public guide | [goldador.scottylabs.org](https://goldador.scottylabs.org/) |
| Repository | [scottylabs-labrador/goldador](https://github.com/scottylabs-labrador/goldador) |
| Fork link | [One-click fork](https://github.com/scottylabs-labrador/goldador/fork) |
| Member schema | [docs/schemas/member.md](https://github.com/scottylabs-labrador/goldador/blob/main/docs/schemas/member.md) |
| PR review process | [CONTRIBUTING.md](https://github.com/scottylabs-labrador/goldador/blob/main/.github/CONTRIBUTING.md) |
| Keycloak — link accounts | [Account security](https://idp.scottylabs.org/realms/labrador/account/account-security/linked-accounts) |

### Tools

| Tool | Link | Notes |
|---|---|---|
| Git for Windows | [git-scm.com](https://git-scm.com/download/win) | Includes Git Bash — use it |
| GitHub CLI | [cli.github.com](https://cli.github.com/) | `gh auth login` |
| VS Code | [code.visualstudio.com](https://code.visualstudio.com/) | Our default |
| Cursor | [cursor.com](https://cursor.com/) | Optional — free Hobby tier only |
| Docker Desktop | [docs.docker.com](https://docs.docker.com/get-docker/) | Bootcamp 1+, not needed here |

### AI

| Resource | Link |
|---|---|
| **AI-Coding Agents** — the full guide | [Wiki page](https://github.com/scottylabs-labrador/wiki/wiki/AI%E2%80%90Coding-Agents) |
| Google AI Studio — free API key | [aistudio.google.com](https://aistudio.google.com/apikey) |
| Groq | [console.groq.com](https://console.groq.com/) |
| OpenRouter | [openrouter.ai](https://openrouter.ai/) |
| Local agents | Ollama, llama.cpp, OpenCode, Cline, Aider — needs 24GB VRAM / 32GB unified memory |

### The tech stack — Bootcamp 1 and beyond

| Resource | Link |
|---|---|
| ScottyStack wiki | [Wiki](https://github.com/scottylabs-labrador/ScottyStack/wiki) |
| Repository | [scottylabs-labrador/ScottyStack](https://github.com/scottylabs-labrador/ScottyStack) |
| Quickstart | [Quickstart](https://github.com/scottylabs-labrador/ScottyStack/wiki/Quickstart) |
| Video tutorial | [youtu.be/lMqBaOAAArk](https://youtu.be/lMqBaOAAArk) |
| Style guides | [Style Guides](https://github.com/scottylabs-labrador/ScottyStack/wiki/Style-Guides) |
| Toolings | [Toolings](https://github.com/scottylabs-labrador/ScottyStack/wiki/Toolings) |
| Live demo | [stack.scottylabs.org](https://stack.scottylabs.org) · [API docs](https://api.stack.scottylabs.org/swagger) |

**At a glance:** Bun · Turborepo · React + Vite + Tailwind + shadcn/Corgi ·
TanStack Router/Query/Form · Express + TSOA · Drizzle + PostgreSQL · BetterAuth
+ OIDC/Keycloak · Railway · OxLint/Oxfmt · Husky + commitlint · Playwright.

### Contributing — read before your first project PR

| Resource | Link |
|---|---|
| Base Contributing Guide | [Tech wiki](https://github.com/ScottyLabs/wiki/wiki/Base-Contributing-Guide) |
| PR Process | [Tech wiki](https://github.com/ScottyLabs/wiki/wiki/PR-Process) |
| AI Code Reviewers — CodeRabbit | [Tech wiki](https://github.com/ScottyLabs/wiki/wiki/AI-Code-Reviewers) |

> These pages live on the **Tech** committee's wiki and reference Tech's
> governance repo. For Labrador, substitute **Goldador** wherever they say
> "Governance."

---

## Who to talk to

Leadership for 2026–2027 — photos and full list at
[scottylabs.org/team](https://www.scottylabs.org/team):

| Area | People |
|---|---|
| **Product & Strategy** — what we build | Laasya, Alan, Dhiren, Jonathan |
| **Engineering & Infrastructure** — how we build | Yuxiang, Haresh, Sam |
| **Mentorship & Operations** — how we function | Christina, Indu |
| **Design & External Presence** | Lan, Bryan, Jonathan |

Labrador is directed by **Hana**.

---

## What's next

Once you're through Bootcamp 0:

- **Bootcamp 1** (Sep 26) — end-to-end software engineering overview and
  architecture
- **Bootcamp 2** (Oct 3) — Git in depth
- **Bootcamp 3** (Oct 24) — databases, relational and non-relational

Between those, read
[AI-Coding Agents](https://github.com/scottylabs-labrador/wiki/wiki/AI%E2%80%90Coding-Agents)
and skim the [ScottyStack wiki](https://github.com/scottylabs-labrador/ScottyStack/wiki).
Come to work sessions — that's where projects actually get built.

> **Found something wrong on this page?** Let us know in the `#labrador` Slack channel, or DM `Haresh Muralidharan` or `Sam Mathew`
