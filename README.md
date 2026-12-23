# Agent X OSS

> Open-source social agents and automation for founders, operators, and comms teams.

## Status and risk — read before running the automation app

This project is **unmaintained** (last substantive work: March 2026) and the
automation app carries risks you should weigh before running it:

- **It logs into X with your username and password.** The app drives a real
  browser through X's login flow using credentials you place in a `.env` file.
  That file is gitignored, but a plaintext password on disk is still a
  plaintext password on disk. Prefer `X_STORAGE_STATE` (an exported session)
  over `X_USERNAME`/`X_PASSWORD` where you can.
- **It scrapes and posts through DOM automation, not the X API.** Automated
  access outside X's official API can violate the X Terms of Service and put
  your account at risk of rate limiting, lockout, or suspension. Read X's
  current terms and decide for yourself. Use a throwaway account first.
- **CI covers linting and unit tests only.** Browser automation, X
  authentication, and agent execution are not tested in CI.

The prompt agents under `agents/` have none of these concerns — they are plain
markdown system prompts you paste into a model.

## Two Ways To Use This Repo

**Not a developer?**
Use the [Prompt Agents](#prompt-agents) - paste a system prompt into Claude,
ChatGPT, or Codex. No coding required.

**Builder or developer?**
Run the [Automation App](#automation-app) - scrapes your X timeline, drafts
replies in your voice, learns from your engagement history. Requires Python
and X credentials.

---

Agent X OSS is a free, open-source repo for AI-assisted social workflows. It includes prompt-first agents for writing and review, plus a runnable Python automation app for authenticated X social listening and reply drafting.

The goal is simple: help people build stronger social presence and faster feedback loops without turning into full-time content operators.

## Prompt Agents

| Agent | What it does |
|---|---|
| Founder Post Agent | Turns messy thoughts into strong X or LinkedIn posts |
| Launch Comms Agent | Generates coordinated launch messaging from product notes |
| Technical-to-Human Agent | Translates dense updates into clear, shareable copy |
| Executive POV Agent | Surfaces your narrative angles and strongest takes |
| Risk Check Agent | Flags tone issues, timing risks, and posting mistakes before you publish |

## Automation App

`social_reply_crew/` is a modular Python app built with CrewAI, browser-use, Playwright, and SQLite. It can:

- read the authenticated X `For You` timeline
- analyze reply tone from inspirational accounts
- learn from historical engagement stored locally
- draft two reply options per post
- present a terminal digest for human selection
- post the selected reply through browser DOM automation

## Quick Start

### Clone The Repo

```bash
git clone https://github.com/ryanbiddy/agent-x-oss
cd agent-x-oss
```

### Use The Prompt Agents

Each agent folder includes:

- `system.md` for the system prompt
- `input-format.md` for the recommended task shape
- `example.md` for a real example

These can be used in Claude Code, Codex, ChatGPT projects, or directly through an API workflow.

### Run The X Automation App

```bash
cd social_reply_crew
python -m venv .venv

# Mac/Linux:
source .venv/bin/activate

# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1

# Windows (Command Prompt):
.venv\Scripts\activate.bat

pip install -e .
playwright install chromium
cp .env.example .env        # Mac/Linux
copy .env.example .env      # Windows
social-reply-crew run --refresh-first
```

The app README has the full setup and environment details.

## Repo Structure

```text
agent-x-oss/
  agents/
  docs/
  examples/
  social_reply_crew/
  templates/
```

## Who This Is For

- founders who have strong ideas but inconsistent output
- operators who want a tighter social research and engagement loop
- comms teams who want reusable prompt assets instead of generic copy tools
- builders experimenting with browser-native social automation without the official X API

## Roadmap

### Now

- 5 core prompt agents
- modular X reply automation app in `social_reply_crew`
- MIT licensed repo that works with standard LLM tooling

### Next

- stronger documentation for agent chaining and workflows
- more examples and contributed agents
- hardening the X automation flow with more selectors and test coverage

### Later

- richer analytics and feedback loops
- more reusable automation packages
- collaboration, guardrails, and approval workflows

## License

MIT License. Built by Ryan Biddy.
