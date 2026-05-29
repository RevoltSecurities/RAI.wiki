# RAI — Complete Documentation Wiki

> **revolt-rai** · v2.0.0 · MIT License  
> The open-source AI security operator for penetration testing, red team, SAST, bug bounty, VAPT, and SOC operations.

![rai-logo](https://raw.githubusercontent.com/RevoltSecurities/RAI/v2.0.0-pr/static/rai-logo.png)

---

## Table of Contents

1. [What is RAI?](#1-what-is-rai)
2. [Installation](#2-installation)
3. [Quick Start](#3-quick-start)
4. [Configuration](#4-configuration)
5. [CLI Reference](#5-cli-reference)
6. [TUI Guide](#6-tui-guide)
7. [Agents](#7-agents)
8. [Skills](#8-skills)
9. [MCP Integration](#9-mcp-integration)
10. [RTK — Token Efficiency](#10-rtk--token-efficiency)
11. [Plan Mode](#11-plan-mode)
12. [Human-in-the-Loop (HITL)](#12-human-in-the-loop-hitl)
13. [Memory System](#13-memory-system)
14. [Findings Panel](#14-findings-panel)
15. [Prompt History](#15-prompt-history)
16. [Copy Features](#16-copy-features)
17. [Context Compaction](#17-context-compaction)
18. [HTTP Server & SDK](#18-http-server--sdk)
19. [Multi-Provider Models](#19-multi-provider-models)
20. [Security Tools Reference](#20-security-tools-reference)
21. [Environment Variables](#21-environment-variables)
22. [File & Directory Reference](#22-file--directory-reference)
23. [Troubleshooting](#23-troubleshooting)
24. [FAQ](#24-faq)

---

## 1. What is RAI?

RAI is a terminal-native AI security assistant and autonomous operator. It is **not a chatbot** — it is an operator that executes across the full cybersecurity spectrum:

- **Penetration Testing** — web, API, cloud, network, Active Directory
- **Red Team Operations** — multi-stage kill chains, lateral movement, persistence
- **SAST / Code Analysis** — semgrep, bandit, gosec, secret scanning, dependency audits
- **Bug Bounty** — automated recon, vulnerability probing, report generation
- **VAPT** — structured assessments with findings export
- **SOC / Threat Hunting** — CVE research, IOC correlation, threat intelligence
- **Reverse Engineering** — binary analysis, ROP gadgets, disassembly
- **Android Security** — APK decompilation, manifest audit, Frida injection
- **Cloud Security** — AWS, GCP, Azure, Kubernetes, Docker, Terraform

RAI coordinates a team of specialized subagents in parallel, maintains persistent memory across sessions, writes and executes structured plans, and documents findings — all autonomously in your terminal.

---

## 2. Installation

### Recommended — uv (fastest)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install revolt-rai
```

### pip / pipx

```bash
pip install revolt-rai
pipx install revolt-rai
```

### With extra providers

```bash
uv tool install "revolt-rai[bedrock]"        # AWS Bedrock
uv tool install "revolt-rai[groq]"           # Groq
uv tool install "revolt-rai[openrouter]"     # OpenRouter
uv tool install "revolt-rai[all-providers]"  # All of the above
```

### From source

```bash
git clone https://github.com/RevoltSecurities/RAI
cd RAI
uv tool install .
```

### Docker

```bash
docker pull ghcr.io/revoltsecurities/rai:latest
docker run -it --rm \
  -e ANTHROPIC_API_KEY=sk-ant-... \
  -p 8000:8000 \
  ghcr.io/revoltsecurities/rai:latest
```

### Requirements

- Python 3.11+
- An API key for any supported model provider (or Ollama for local/free)

> **Note:** RAI requires an Anthropic **API key** from [console.anthropic.com](https://console.anthropic.com), which is **separate** from a Claude Pro subscription. If you don't have one, you can use OpenAI, Gemini, Groq, or a local Ollama model — all are fully supported.

---

## 3. Quick Start

### Step 1 — Set your model and API key

```bash
# Anthropic Claude (recommended)
rai agents config-set rai --model anthropic:claude-sonnet-4-6 --api-key sk-ant-...

# OpenAI
rai agents config-set rai --model openai/gpt-4o --api-key sk-...

# Google Gemini
rai agents config-set rai --model gemini/gemini-2.0-flash --api-key AIza...

# Groq (free tier available)
rai agents config-set rai --model groq/llama-3.3-70b-versatile --api-key gsk_...

# Ollama (local, completely free — no key needed)
rai agents config-set rai --model ollama/qwen2.5:latest
```

Alternatively, use environment variables:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export RAI_MODEL=anthropic:claude-sonnet-4-6
```

### Step 2 — Launch

```bash
rai
```

This opens the interactive TUI. You're ready to operate.

### Step 3 — First task

Type in the input bar and press Enter:

```
scan example.com for open ports and web technologies
```

RAI will plan, execute, and report. Use `ctrl+p` to watch the plan panel, `ctrl+f` to see findings accumulate.

### Headless mode (no TUI)

```bash
rai run "find OWASP Top 10 issues on https://example.com"
rai run "review this Go codebase for vulnerabilities" --model openai/gpt-4o
```

---

## 4. Configuration

### Per-agent config (`~/.rai/agents/<name>/config.toml`)

Each agent has its own config file:

```toml
model = "anthropic:claude-sonnet-4-6"
api_key = "sk-ant-..."       # or "" to use ANTHROPIC_API_KEY env var
base_url = ""                # for custom endpoints / LiteLLM proxies
temperature = 0.7
max_tokens = 8192
rate_limit_profile = "normal"  # aggressive | normal | stealth
```

**Manage via CLI:**

```bash
rai agents config-set rai --model claude-sonnet-4-6 --api-key sk-ant-...
rai agents config-set coder --model openai/gpt-4o     # give coder a different model
rai agents config rai                                  # show current config
rai agents config-init pentest                         # scaffold a new agent config
```

### Rate limit profiles

| Profile | Behaviour | Use case |
|---------|-----------|----------|
| `aggressive` | No delays between tool calls | Fast CI/CD, trusted environments |
| `normal` | Small delays (default) | Standard interactive use |
| `stealth` | Longer delays, randomised | Avoid WAF/IDS detection during engagements |

```bash
rai --rate-limit stealth          # session override
rai agents config-set rai --rate-limit stealth  # permanent
```

### Global config

```bash
rai config show    # show all paths and current settings
rai config init    # initialise directory structure
```

### Custom base URL (LiteLLM proxy / custom endpoints)

```bash
rai agents config-set rai --base-url https://my-litellm-proxy.internal/v1
```

Useful for routing through LiteLLM to access AWS Bedrock, Azure OpenAI, or any OpenAI-compatible endpoint.

---

## 5. CLI Reference

### Top-level commands

```
rai                          # Launch interactive TUI (default)
rai run "<prompt>"           # Headless single-task execution
rai chat                     # Explicit TUI launch
rai serve                    # LangGraph API server (port 2024, Studio integration)
rai version                  # Print version
rai update                   # Check and install updates
```

### `rai chat` options

```bash
rai chat --model claude-sonnet-4-6    # model override
rai chat --agent pentest              # use specific agent
rai chat --resume <thread-id>         # resume a specific session
rai chat --continue                   # resume most recent session
rai chat --remote-url https://...     # connect to remote RAI HTTP server
rai chat --server-key sk-...          # API key for remote server
rai chat --hitl                       # enable human-in-the-loop approval
rai chat --port 9000                  # custom port for local HTTP server
```

### `rai agents`

```bash
rai agents list                        # list all agents
rai agents show <name>                 # show agent details and prompt
rai agents config <name>               # show per-agent config
rai agents config-set <name> [opts]    # set config values
rai agents config-init <name>          # scaffold config template
rai agents reset <name>                # reset memory files
rai agents memory-clear <name>         # clear memory (all or by type)
```

### `rai skills`

```bash
rai skills list                        # list all available skills
rai skills create <name>               # create a new skill scaffold
rai skills add <git-url-or-path>       # install from git repo or local dir
rai skills info <name>                 # show skill details
rai skills delete <name>               # delete a skill
```

### `rai mcp`

```bash
rai mcp add <name> <cmd-or-url>        # add MCP server
rai mcp remove <name>                  # remove MCP server
rai mcp list                           # list configured servers
rai mcp get <name>                     # show server details
```

### `rai threads`

```bash
rai threads list                       # list recent threads
rai threads list --agent rai --limit 50
rai threads delete <thread-id>         # delete thread and checkpoints
```

### `rai http`

```bash
rai http serve                         # start HTTP server
rai http run <agent> "<prompt>"        # run via HTTP
rai http agents                        # list agents on server
rai http threads                       # list threads on server
rai http status                        # server health
```

### `rai refs`

Manage offline reference repositories (CVE databases, payload libraries, methodology docs):

```bash
rai refs list
rai refs add <url>
rai refs update
```

### Global flags (apply to most commands)

```
--model/-m      Model string
--agent/-a      Agent name
--target/-t     Target name (loads target-scoped memory)
--api-key       API key override
--base-url      Custom endpoint URL
--yes/-y        Auto-approve all prompts
--rate-limit    Rate limit profile
--no-mcp        Disable MCP tool loading
--no-rtk        Disable RTK command rewriting
--verbose/-v    Enable debug logging
```

---

## 6. TUI Guide

### Layout

```
┌─────────────────────────────────────────────────┐
│  Header: agent · server · model · run status    │
├─────────────────────────────────────────────────┤
│                                                 │
│   Messages area (scrollable)                    │
│   - User messages                               │
│   - AI responses (Markdown rendered)            │
│   - Tool call cards (expandable)                │
│   - Subagent activity                           │
│                                                 │
├─────────────────────────────────────────────────┤
│  ❯ Input bar                                    │
├─────────────────────────────────────────────────┤
│  Status bar: tokens · model · run status        │
└─────────────────────────────────────────────────┘
```

### Keyboard shortcuts

| Key | Action |
|-----|--------|
| `ctrl+b` | Toggle background runs panel |
| `ctrl+n` | New thread |
| `ctrl+t` | Cycle themes |
| `ctrl+p` | Toggle plan panel |
| `ctrl+a` | Toggle auto-approve (no HITL) |
| `ctrl+k` | Clear messages |
| `ctrl+r` | Resume thread (browser) |
| `ctrl+o` | Open runs browser |
| `ctrl+l` | Toggle subagents panel |
| `ctrl+x` | Open prompt in `$EDITOR` |
| `ctrl+q` | Quit |
| `ctrl+shift+c` | Copy mouse-selected text to clipboard |
| `ctrl+y` | Copy last AI response to clipboard |
| `escape` | Cancel active run / close modal |
| `↑` / `↓` | Navigate prompt history (when input is empty) |

### Slash commands

| Command | Description |
|---------|-------------|
| `/help` | Show all commands |
| `/new` | Start a new thread |
| `/threads` | Browse conversation history |
| `/runs` | Browse active and past runs |
| `/agents` | List available agents |
| `/model [name]` | Show or switch model |
| `/theme` | Cycle themes |
| `/compact` | Compact conversation context |
| `/compact status` | Show token usage and context size |
| `/bg` | Toggle background runs panel |
| `/findings` | Toggle security findings panel |
| `/tokens` | Show token usage for this session |
| `/auto` | Toggle auto-approve |
| `/mcp` | Show connected MCP servers |
| `/skills` | List available skills |
| `/skill:<name>` | Activate a specific skill |
| `/editor` | Open prompt in `$EDITOR` |
| `/create-agent` | Launch guided wizard to create a new subagent |
| `/clear` | Clear messages |
| `/debug` | Show live TUI state |
| `/changelog` | Open changelog in browser |
| `/issue` | Open GitHub issues |
| `/quit` | Quit RAI |

### Themes

Switch with `ctrl+t` or `/theme`:

| Theme | Description |
|-------|-------------|
| `rai` | Tokyo Night — deep dark with electric blue accents |
| `github-dark` | GitHub's iconic dark palette |
| `glass` | Glassmorphism deep navy |
| `claude` | Burnt orange on warm dark |

### Prompt history

Press `↑` while the input is empty (no slash completion popup open) to recall the previous prompt. Press `↑` again for older prompts. Press `↓` to move forward. Your current typed text is saved and restored when you press `↓` back to the current position.

History is persisted across sessions in `~/.rai/history.jsonl`. Slash commands are not saved to history — only real prompts sent to the agent are.

### Copying text

- **`ctrl+y`** — copies the last AI response as raw text to clipboard. Works reliably regardless of what is visible on screen.
- **`ctrl+shift+c`** — copies whatever text you have mouse-selected in the terminal. Click and drag to select, then press this.

> Both use OSC 52 escape sequences. Supported in: iTerm2, Kitty, WezTerm, VS Code terminal. Not supported in macOS Terminal.app.

---

## 7. Agents

### Default agents

| Agent | Purpose | Default model |
|-------|---------|---------------|
| `rai` | Main security operator — full toolkit, 14,500-token system prompt | from config |
| `recon` | Network/asset reconnaissance, subdomain enumeration, port scanning | inherit |
| `researcher` | CVE research, OSINT, HackerOne prior art, threat intelligence | inherit |
| `coder` | Exploit scripts, PoC builders, Nuclei templates, secure code analysis | inherit |
| `sast-analyzer` | Static analysis — semgrep, bandit, gosec, dependency audits | inherit |
| `agent-creator` | Designs and registers new specialized subagents interactively | inherit |

`inherit` = uses the main `rai` agent's model and API key automatically.

### Creating a custom agent

**Option 1 — Guided wizard (in TUI)**

```
/create-agent
```

A step-by-step wizard walks you through naming, describing, and configuring the agent. The `agent-creator` subagent writes the system prompt and registers it.

**Option 2 — Manual scaffold**

```bash
rai agents config-init mobile-tester
# Edit ~/.rai/agents/mobile-tester/AGENTS.md — write your system prompt
rai agents config-set mobile-tester --model anthropic:claude-sonnet-4-6

# Use it
rai --agent mobile-tester
```

### AGENTS.md format

Both `~/.rai/agents/<name>/AGENTS.md` and per-project `AGENTS.md` use the same format:

```markdown
---
name: mobile-tester
description: Mobile application security specialist for iOS and Android
model: anthropic:claude-sonnet-4-6
api_key: inherit
base_url: inherit
---

You are a mobile application security specialist. Your expertise covers...

(this body becomes the agent's system prompt)
```

Frontmatter fields:

| Field | Required | Notes |
|-------|----------|-------|
| `name` | Yes | Agent identifier |
| `description` | Yes | Shown in `rai agents list` |
| `model` | No | `"inherit"` uses parent's model |
| `api_key` | No | `"inherit"` uses parent's key |
| `base_url` | No | `"inherit"` uses parent's URL |

### Giving an agent a different model

```bash
# Give the coder agent GPT-4o instead of Claude
rai agents config-set coder --model openai/gpt-4o --api-key sk-...

# Give sast-analyzer a faster/cheaper model
rai agents config-set sast-analyzer --model groq/llama-3.3-70b-versatile --api-key gsk_...
```

---

## 8. Skills

Skills are plain Markdown files that inject custom instructions and tool access into any agent without modifying the system prompt permanently.

### SKILL.md format

```markdown
---
name: web-recon
description: Web reconnaissance and endpoint discovery skill
allowed_tools:
  - bash
  - http_request
  - web_fetch
  - web_search
---

You have been activated with the web-recon skill.

When performing web reconnaissance:
1. Start with passive enumeration (DNS, certificate transparency, Shodan)
2. Map the attack surface: endpoints, parameters, technologies
3. Identify authentication boundaries
4. Note any non-standard ports or services

Preferred tools: subfinder, httpx, katana, waybackurls
```

### Activating a skill

In the TUI input bar:

```
/skill:web-recon Enumerate all endpoints on https://example.com
```

Or list available skills first:

```
/skills
```

### Creating a skill

```bash
rai skills create web-recon                    # creates in ~/.rai/skills/
rai skills create web-recon --project          # creates in .rai/skills/ (project-local)

# Edit the scaffold
nano ~/.rai/skills/web-recon/SKILL.md
```

### Installing community skills

```bash
rai skills add https://github.com/RevoltSecurities/rai-skills
rai skills add https://github.com/RevoltSecurities/rai-skills --skill web-recon  # specific skill only
rai skills add ./my-local-skills-dir
```

### Skill discovery order (priority)

1. Bundled (`src/rai/data/skills/`) — `skill-creator` included by default
2. Global user (`~/.rai/skills/`)
3. Per-agent (`~/.rai/agents/<name>/skills/`)
4. Project (`.rai/skills/` in current directory)
5. Claude user skills (`~/.claude/skills/`)
6. Claude project skills (`.claude/skills/`)

---

## 9. MCP Integration

RAI speaks Model Context Protocol. Connect any MCP-compatible tool to extend agent capabilities.

### Adding MCP servers

```bash
# stdio transport (default)
rai mcp add burp "npx @burpsuite/mcp-server"
rai mcp add filesystem "npx @modelcontextprotocol/server-filesystem" \
    --arg /home/user/targets

# SSE transport
rai mcp add nuclei-server https://nuclei-mcp.internal --transport sse

# HTTP transport with auth headers
rai mcp add vulndb https://vulndb.company.com/mcp --transport http \
    --header "Authorization:Bearer mytoken"

# Per-agent MCP (only available to that agent)
rai mcp add burp "npx @burpsuite/mcp-server" --agent recon

# Global MCP (available to all agents)
rai mcp add shodan "python -m shodan_mcp" --scope global
```

### MCP config file format

`~/.rai/.mcp.json` (global) or `~/.rai/agents/<name>/mcp.json` (per-agent):

```json
{
  "mcpServers": {
    "burp": {
      "command": "npx",
      "args": ["@burpsuite/mcp-server"],
      "transport": "stdio",
      "env": {
        "BURP_API_KEY": "your-key"
      }
    },
    "nuclei-remote": {
      "url": "https://nuclei-mcp.internal",
      "transport": "sse"
    },
    "vulndb": {
      "url": "https://vulndb.company.com/mcp",
      "transport": "http",
      "headers": {
        "Authorization": "Bearer mytoken"
      }
    }
  }
}
```

### Project-local MCP

Place `.mcp.json` in your project root — RAI auto-discovers it:

```json
{
  "mcpServers": {
    "local-scanner": {
      "command": "python",
      "args": ["-m", "my_scanner_mcp"],
      "transport": "stdio"
    }
  }
}
```

### Disabling MCP

```bash
rai --no-mcp          # disable for this session
```

---

## 10. RTK — Token Efficiency

RAI ships with native [RTK (Rust Token Killer)](https://github.com/reachingforthejack/rtk) integration. RTK rewrites verbose shell commands into token-efficient equivalents before execution — reducing token consumption on bash tool calls by 60–90%.

### Installing RTK

```bash
cargo install rtk
# or
brew install rtk
```

### How it works

RTK is implemented as a native middleware (`RTKToolMiddleware`) that intercepts every bash command before execution and rewrites it:

```
git status           →  rtk git status
cat file.txt         →  rtk cat file.txt
ls -la /etc          →  rtk ls -la /etc
```

The agent sees the original intent; RAI runs the efficient version. The rewrite is transparent in the HITL approval panel — you see what was intended.

### RTK is optional

RAI falls back silently if RTK is not installed. No errors, no warnings to the user.

```bash
rai --no-rtk          # disable RTK for this session
```

---

## 11. Plan Mode

Plan Mode is RAI's structured execution system. Before running a complex engagement, RAI writes a multi-step plan for your review and approval.

### How it works

1. RAI writes a structured plan with title, description, and execution approach per step
2. The plan appears in the **Plan Panel** (`ctrl+p`)
3. You **approve**, **reject**, or send **guidance** to modify it
4. After approval, RAI executes step by step — each step tracked live
5. Blocked steps are flagged with reasons
6. On completion, a **self-learning phase** runs (see Memory System)

### Example plan output

```
About the Plan: Web application penetration test for api.example.com

1. Enumerate API Endpoints  ⬜
   Map all exposed routes using OpenAPI spec and live probing.
   Tools: load spec, verify with GET requests, gobuster for undocumented routes.

2. Test Authentication  ⬜
   Verify each endpoint enforces proper authentication.
   Tools: auth profiles (admin/user/unauth), compare 401/403 vs 200 responses.

3. Test for IDOR  ⬜
   Probe object references across all user-scoped endpoints.
   Tools: enumerate IDs, swap tokens, record access control differences.
```

### Plan panel controls (TUI)

- `ctrl+p` — toggle plan panel
- **Approve** button — start execution
- **Reject** button — cancel plan, start over
- Type in input and press Enter — send guidance, RAI revises the plan

### OPPLAN (CLI mode)

In headless CLI mode (`rai run`), RAI uses OPPLAN — a structured engagement objective tracker that persists across sessions:

```
opplan_init    — initialise operation plan
opplan_add     — add objective
opplan_list    — list current objectives
opplan_update  — update objective status
opplan_save    — save plan to disk
opplan_load    — load saved plan
```

---

## 12. Human-in-the-Loop (HITL)

Every tool call RAI makes can be reviewed before execution. An approval panel shows exactly what is about to run — tool name, arguments, target — and asks you to approve, edit, or reject.

### Approval decisions

| Decision | Effect |
|----------|--------|
| **Approve** | Execute the tool call as-is |
| **Edit** | Modify the arguments before execution |
| **Reject** | Skip this tool call entirely |
| **Approve for session** | Auto-approve this tool for the rest of the session |

### Auto-approve mode

```bash
rai --yes / rai -y           # auto-approve all tool calls (no HITL)
rai run "..."                # rai run always auto-approves by default
```

In TUI: `/auto` or `ctrl+a` to toggle.

### HITL-gated tools

All tools are gated by default in interactive mode. Key categories:

- **Shell/file ops** — `bash`, `execute`, `write_file`, `edit_file`
- **Network** — `http_request`, `nuclei_scan`, `nmap_scan`
- **Security** — all AD, cloud, container, Android, reversing tools
- **Subagents** — `task`, `create_subagent`
- **Memory writes** — `memory_write`, `memory_update`

Read-only operations (`read_file`, `web_search`, `findings_list`) show approve/reject only — no edit textarea.

---

## 13. Memory System

RAI maintains structured, persistent memory across sessions. Memory is plain Markdown — human-readable, editable, version-controllable.

### Memory scopes

**Global user profile** (`~/.rai/user/`) — shared across ALL agents:

| File | Purpose |
|------|---------|
| `profile.md` | Who you are: role, expertise, background |
| `preferences.md` | How you like to work: output style, tool choices |
| `context.md` | Rolling context: active projects, current focus |

**Per-agent memory** (`~/.rai/agents/<name>/memory/`):

| File | Purpose |
|------|---------|
| `user.md` | Agent's notes about you |
| `feedback.md` | What worked, what didn't |
| `engagement.md` | Active engagement scope and RoE |
| `target.md` | Discovered assets: subdomains, IPs, services |
| `findings.md` | Confirmed vulnerabilities from past sessions |
| `methodology.md` | General attack chains and tool combinations |

**Per-target memory** (`~/.rai/targets/<target>/memory/`):

| File | Purpose |
|------|---------|
| `engagement.md` | Scope and RoE for this specific target |
| `recon.md` | Discovered assets specific to this target |
| `findings.md` | Confirmed vulnerabilities for this target |
| `notes.md` | WAF notes, auth details, misc observations |
| `methodology.md` | Techniques specific to this target |

### Target-scoped sessions

```bash
rai --target example.com          # loads target memory alongside agent memory
rai run "..." --target 10.0.0.1  # headless with target scope
```

### Self-learning loop

After every completed plan, RAI enters a **self-learning phase**:
- Reviews what happened during the engagement
- Extracts key facts, methodology notes, blockers, lessons learned
- Writes them into persistent memory automatically
- On the next session, those memories are loaded — RAI gets smarter over time

### Memory tools (agent-accessible)

```
memory_read          — read a named memory file
memory_write         — write/append to memory file
memory_update        — find-and-replace within a memory file
memory_files_list    — list all memory files for agent/target
memory_path          — resolve absolute path of a memory file
```

### Managing memory via CLI

```bash
rai agents reset rai               # reset all memory files to empty templates
rai agents memory-clear rai        # clear memory (--type short_term|long_term|all)
```

---

## 14. Findings Panel

As RAI works through an engagement, vulnerabilities are collected in a structured findings store accessible via `/findings` or `ctrl+f`.

### Findings format

Each finding contains:
- **Severity** — critical, high, medium, low, info
- **Title** — short vulnerability name
- **Description** — full description with context
- **Location** — affected endpoint, file, or component
- **Reproduction** — steps to reproduce
- **Recommendation** — remediation advice

### Export formats

```bash
# Within the agent — RAI calls findings_export automatically at end of plan
# Or instruct it manually:
"export all findings to a pentest report in markdown format"
"export findings as bugcrowd CSV"
"generate an executive summary of all findings"
```

### Findings tools

```
findings_add      — add a finding (severity, title, description, location)
findings_list     — list all findings for current session
findings_export   — export to markdown, JSON, or CSV (Bugcrowd format)
```

---

## 15. Prompt History

RAI maintains a persistent prompt history across TUI sessions, stored in `~/.rai/history.jsonl`.

### Navigation

- Press `↑` (Up arrow) in the input bar when no slash completion popup is open — recalls the most recent prompt
- Press `↑` again — goes to older prompts
- Press `↓` — moves forward to newer prompts
- Press `↓` past the most recent — restores whatever you were typing before navigating

### What gets saved

- Only real prompts sent to the agent are saved
- Slash commands (`/clear`, `/compact`, etc.) are **not** saved
- Consecutive duplicates are **not** saved (same prompt twice in a row = one entry)

### History file format

```jsonl
{"ts": "2026-05-29T10:00:00+00:00", "agent": "rai", "text": "scan example.com for open ports"}
{"ts": "2026-05-29T10:15:00+00:00", "agent": "rai", "text": "check for SSRF on /api/fetch"}
```

- Location: `~/.rai/history.jsonl`
- Format: one JSON object per line
- Cap: last 1,000 entries loaded per session
- Scoped per agent name

---

## 16. Copy Features

Two keybindings for copying content from the TUI:

### `ctrl+y` — Copy last AI response

Copies the full text of the last AI response directly from memory. Works reliably after every completed run, regardless of what is visible on screen or terminal capabilities.

### `ctrl+shift+c` — Copy screen selection

Copies whatever text you have mouse-selected via Textual's selection mechanism. Click and drag within a message widget, then press `ctrl+shift+c`.

Works for:
- User messages
- Tool call output cards
- Status messages

Does **not** work for AI response text (Markdown rendering limitation) — use `ctrl+y` for that.

### Terminal compatibility

Both copy methods use OSC 52 escape sequences:

| Terminal | Supported |
|----------|-----------|
| iTerm2 | ✅ |
| Kitty | ✅ |
| WezTerm | ✅ |
| VS Code terminal | ✅ |
| Windows Terminal | ✅ |
| macOS Terminal.app | ❌ (OSC 52 not supported) |
| tmux | ✅ (requires `set -g allow-passthrough on`) |

---

## 17. Context Compaction

Long engagements accumulate thousands of tokens. RAI automatically compacts conversation history when approaching model limits.

### Auto-compaction

Triggers automatically at:
- **40 messages** in history (default)
- **100,000 tokens** of context (default)

After compaction: keeps the last 20 messages, summarises the rest.

### Manual compaction

```bash
/compact               # compact now
/compact status        # show current token usage and estimate
```

### Tune compaction thresholds

```bash
export RAI_COMPACT_MSG_TRIGGER=60      # trigger after 60 messages (default: 40)
export RAI_COMPACT_TOKEN_TRIGGER=80000 # trigger at 80k tokens (default: 100000)
export RAI_COMPACT_KEEP=30             # keep 30 messages after compact (default: 20)
```

### Prompt caching

RAI automatically applies Anthropic prompt caching when using Claude models:
- Static system prompt prefix (~14,500 tokens) is cached — reused across turns
- Cache hits cost **10x less** than regular input tokens
- Caching is automatic — no configuration needed
- Only applies to Anthropic (Claude) models; silently ignored for others

---

## 18. HTTP Server & SDK

### HTTP server

```bash
rai chat                           # starts HTTP server on :8000 + TUI
rai http serve                     # server only, no TUI
rai http serve --port 9000 --host 0.0.0.0
```

### Key API endpoints

```
GET  /ok                                    Health check
GET  /agents                                List agents
POST /runs/{agent}                          Start a run
GET  /runs/{agent}/{run_id}/stream          SSE event stream
POST /runs/{agent}/{run_id}/cancel          Cancel run
GET  /threads                               List threads
GET  /threads/{id}/state                    Thread state
DELETE /threads/{id}                        Delete thread
POST /threads/{id}/compact                  Compact thread
GET  /threads/{id}/interrupt                Check HITL status
POST /threads/{id}/interrupt                Submit HITL decision
```

### Remote TUI

```bash
rai chat --remote-url https://rai.example.com --server-key sk-...
```

Connects the local TUI to an already-running RAI HTTP server.

### Python SDK

```python
from rai.sdk import RAIAgent

async def main():
    async with RAIAgent.builder() \
            .model("anthropic:claude-sonnet-4-6") \
            .agent_name("pentest") \
            .target("example.com") \
            .build() as agent:
        result = await agent.run("Find OWASP Top 10 issues on the login endpoint")
        print(agent.thread_id)
```

### Custom agent with SDK

```python
from rai.sdk import RAIAgentBuilder, get_security_tools

agent = (
    RAIAgentBuilder()
    .model("anthropic:claude-sonnet-4-6")
    .agent_name("webapp-tester")
    .system_prompt("You are a web application security specialist.")
    .add_tools(get_security_tools())
    .auto_approve()
    .build_sync()
)
```

---

## 19. Multi-Provider Models

RAI supports 6+ model providers via LangChain and LiteLLM.

### Provider model strings

```bash
# Anthropic (recommended)
anthropic:claude-sonnet-4-6
anthropic:claude-opus-4-6
anthropic:claude-haiku-4-5

# OpenAI
openai/gpt-4o
openai/gpt-4o-mini

# Google
gemini/gemini-2.0-flash
gemini/gemini-1.5-pro

# Groq (fast, free tier)
groq/llama-3.3-70b-versatile
groq/mixtral-8x7b-32768

# Ollama (local, free)
ollama/qwen2.5:latest
ollama/llama3.3:latest
ollama/deepseek-r1:latest

# AWS Bedrock (install: revolt-rai[bedrock])
bedrock/us.anthropic.claude-sonnet-4-5-20251001-v1:0

# OpenRouter (install: revolt-rai[openrouter])
openrouter/anthropic/claude-sonnet-4-5
```

### Per-subagent model override

```bash
# Give each subagent a different model
rai agents config-set recon --model groq/llama-3.3-70b-versatile  # fast recon
rai agents config-set coder --model openai/gpt-4o                 # code quality
rai agents config-set rai --model anthropic:claude-sonnet-4-6     # main operator
```

---

## 20. Security Tools Reference

### Core tools

| Tool | Description |
|------|-------------|
| `bash` | Execute shell commands with full env access |
| `findings_add` | Add a vulnerability finding |
| `findings_list` | List all findings |
| `findings_export` | Export report (markdown, JSON, CSV) |
| `memory_read/write` | Read/write persistent memory |
| `opplan_*` | OPPLAN objective management |

### Security tools

| Tool | Description |
|------|-------------|
| `http_request` | Send HTTP requests to targets |
| `nuclei_scan` | Run Nuclei scanner against target |
| `nmap_scan` | Run Nmap against host/range |
| `web_search` | Search the web (DuckDuckGo) |
| `web_fetch` | Fetch and extract webpage content |
| `create_subagent` | Spawn a specialized subagent |

### Web security tools

| Tool | Description |
|------|-------------|
| `jwt_decode` | Decode a JWT token |
| `jwt_forge` | Forge a JWT with custom claims |
| `jwt_crack` | Crack JWT signing secret |
| `oauth_audit` | Audit OAuth flow |
| `graphql_introspect` | Introspect GraphQL schema |

### Cloud tools

| Tool | Description |
|------|-------------|
| `aws_cli` | Run AWS CLI commands |
| `aws_imds` | Query AWS instance metadata |
| `gcp_cli` | Run GCP CLI commands |
| `az_cli` | Run Azure CLI commands |
| `kubectl` | Run kubectl commands |
| `k8s_audit` | Audit Kubernetes cluster |
| `k8s_secrets_dump` | Dump Kubernetes secrets |
| `terraform_scan` | Scan Terraform for misconfigurations |

### Container tools

| Tool | Description |
|------|-------------|
| `docker_audit` | Audit Docker daemon/config |
| `docker_escape_check` | Check for container escape vectors |
| `docker_image_scan` | Scan Docker image for vulnerabilities |
| `docker_history` | Show Docker image layer history |
| `k8s_pod_escape` | Attempt Kubernetes pod escape |
| `container_runtime_audit` | Audit container runtime security |

### Active Directory tools

| Tool | Description |
|------|-------------|
| `bloodhound_collect` | Collect AD data via BloodHound |
| `kerberoast` | Run Kerberoasting attack |
| `asreproast` | Run AS-REP roasting attack |
| `dcsync` | DCSync credential dump |
| `adcs_audit` | Audit AD Certificate Services |
| `ldap_enum` | Enumerate LDAP directory |

### Android tools

| Tool | Description |
|------|-------------|
| `apk_info` | Extract APK metadata |
| `apk_decompile` | Decompile APK to smali |
| `apk_decompile_java` | Decompile APK to Java |
| `android_manifest_audit` | Audit Android manifest |
| `adb_shell` | Run command via ADB shell |
| `frida_inject` | Inject Frida script into process |

### Reversing tools

| Tool | Description |
|------|-------------|
| `binary_info` | Extract binary metadata |
| `strings_extract` | Extract strings from binary |
| `symbols_extract` | Extract symbols from binary |
| `packer_detect` | Detect binary packer/protector |
| `rop_gadgets` | Find ROP gadgets |
| `disassemble` | Disassemble binary section |

### Reference tools

| Tool | Description |
|------|-------------|
| `payload_search` | Search payload library |
| `killchain_lookup` | Look up MITRE ATT&CK technique |
| `killchain_suggest` | Suggest next kill-chain step |
| `methodology_fetch` | Fetch methodology steps |
| `oneliner_search` | Search one-liner commands |
| `h1_search` | Search HackerOne corpus |
| `cve_poc_lookup` | Look up CVE PoC |
| `cve_intel` | Fetch CVE intelligence |

---

## 21. Environment Variables

### Core

| Variable | Description |
|----------|-------------|
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `GOOGLE_API_KEY` | Google / Gemini API key |
| `GROQ_API_KEY` | Groq API key |
| `AWS_ACCESS_KEY_ID` | AWS credentials |
| `AWS_SECRET_ACCESS_KEY` | AWS credentials |
| `AWS_DEFAULT_REGION` | AWS region |
| `RAI_MODEL` | Default model string |
| `RAI_API_KEY` | API key override (all providers) |
| `RAI_BASE_URL` | Custom API base URL |
| `RAI_RATE_LIMIT_PROFILE` | `aggressive` / `normal` / `stealth` |
| `RAI_SERVER_KEY` | HTTP server API key |

### Context compaction

| Variable | Default | Description |
|----------|---------|-------------|
| `RAI_COMPACT_MSG_TRIGGER` | `40` | Compact after N messages |
| `RAI_COMPACT_TOKEN_TRIGGER` | `100000` | Compact after N tokens |
| `RAI_COMPACT_KEEP` | `20` | Messages kept after compaction |
| `RAI_COMPACT_TRUNCATE_AT` | `30` | Truncate tool args at N messages |
| `RAI_COMPACT_TRUNCATE_MAX` | `2000` | Max chars per truncated arg |

### HTTP server

| Variable | Description |
|----------|-------------|
| `RAI_SERVE_MODEL` | Model for HTTP server agent |
| `RAI_SERVE_AGENT` | Agent name (default: `rai`) |
| `RAI_SERVE_API_KEY` | Anthropic API key for server |
| `RAI_SERVE_BASE_URL` | Custom base URL for server |
| `RAI_SERVE_TARGET` | Default engagement target |
| `RAI_SERVE_HITL` | `1` to enable HITL |
| `RAI_SERVE_NO_MCP` | `1` to disable MCP |
| `RAI_SERVE_DISABLE_SUBAGENTS` | `1` to disable subagents |
| `RAI_SERVE_ENABLE_MEMORY` | `0` to disable memory |
| `RAI_SERVE_ENABLE_SHELL` | `0` to disable shell |
| `RAI_SERVE_ENABLE_AUDIT` | `0` to disable audit log |
| `RAI_SERVE_SYSTEM_PROMPT` | Override system prompt |
| `RAI_SERVE_SYSTEM_PROMPT_EXTRA` | Append to system prompt |

### Storage paths

| Variable | Default | Description |
|----------|---------|-------------|
| `RAI_DB_PATH` | `~/.rai/sessions.db` | SQLite sessions database |
| `RAI_AUDIT_LOG` | `~/.rai/audit.log` | Tool call audit log |

### Debug

| Variable | Description |
|----------|-------------|
| `DEV` | `1` for verbose startup logs |
| `RAI_DEBUG_LOG_CALLS` | `1` to log all LLM calls to file |
| `RAI_DISABLE_PROMPT_CACHE` | `1` to disable Anthropic prompt caching |

---

## 22. File & Directory Reference

```
~/.rai/
├── agents/
│   └── <name>/
│       ├── config.toml          # Model, API key, temperature, rate limit
│       ├── AGENTS.md            # Agent persona / subagent definitions
│       ├── prompt.md            # System prompt override (highest priority)
│       ├── mcp.json             # Agent-specific MCP servers
│       ├── memory/
│       │   ├── user.md          # Notes about the user
│       │   ├── feedback.md      # What worked / didn't
│       │   ├── engagement.md    # Active engagement context
│       │   ├── target.md        # Discovered assets
│       │   ├── findings.md      # Confirmed vulnerabilities
│       │   └── methodology.md   # Attack chains and tools
│       └── skills/              # Agent-local skills
├── user/
│   ├── profile.md               # Global user profile
│   ├── preferences.md           # Global user preferences
│   └── context.md               # Rolling context
├── targets/
│   └── <target>/
│       └── memory/              # Per-target memory (same files as agent memory)
├── skills/                      # Global user skills
├── .mcp.json                    # Global MCP servers (all agents)
├── hooks.json                   # Claude Code–compatible hooks
├── history.jsonl                # TUI prompt history (Up/Down navigation)
├── audit.log                    # All tool calls (JSON lines)
└── sessions.db                  # LangGraph SQLite checkpointer
```

---

## 23. Troubleshooting

### RAI won't start

**Symptom:** `rai` command not found after installation.

```bash
# Check if installed
uv tool list | grep revolt-rai

# Add uv tools to PATH
export PATH="$HOME/.local/bin:$PATH"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

### API key errors

**Symptom:** `AuthenticationError` or `Invalid API key`.

```bash
# Check what key is configured
rai agents config rai

# Set/update the key
rai agents config-set rai --api-key sk-ant-...

# Or use env var
export ANTHROPIC_API_KEY=sk-ant-...
```

> **Remember:** Claude Pro subscribers need a **separate** Anthropic API key from [console.anthropic.com](https://console.anthropic.com).

### TUI doesn't render correctly

**Symptom:** Garbled output, missing colours, broken layout.

```bash
# Ensure terminal supports 256 colours
export TERM=xterm-256color

# Ensure terminal is wide enough (minimum 120 columns recommended)
stty cols 140

# Try a different theme
rai chat  # then press ctrl+t to cycle themes
```

### Copy (ctrl+y / ctrl+shift+c) doesn't work

**Symptom:** Clipboard is empty after pressing copy keys.

Cause: Your terminal does not support OSC 52 escape sequences.

Workaround: Use your terminal's native selection (Shift+drag in most terminals) and the terminal's own copy shortcut.

Terminals with OSC 52 support: iTerm2, Kitty, WezTerm, VS Code terminal. macOS Terminal.app does **not** support it.

### MCP servers not loading

**Symptom:** MCP tools not available, server connection errors.

```bash
# Check config
rai mcp list

# Test server manually
npx @modelcontextprotocol/server-filesystem /tmp

# Run with verbose to see errors
rai --verbose chat

# Skip MCP for this session
rai --no-mcp chat
```

**SSL errors on remote MCP servers:** RAI auto-retries with `verify=False` for self-signed certs and logs a warning. Check server logs if connection still fails.

### Context window errors

**Symptom:** `ContextWindowExceededError` or model stops mid-engagement.

```bash
# Force compact now
# In TUI: /compact

# Lower compaction thresholds
export RAI_COMPACT_MSG_TRIGGER=30
export RAI_COMPACT_TOKEN_TRIGGER=60000

# Check current usage
# In TUI: /tokens or /compact status
```

### Subagents not working

**Symptom:** `start_agent_task` tool not found or subagents never complete.

```bash
# Check agents are seeded
rai agents list

# Reset to defaults
rai agents reset rai

# Check AGENTS.md exists
ls ~/.rai/agents/rai/AGENTS.md
```

### Rate limit / 429 errors

**Symptom:** `RateLimitError` from the API.

```bash
# Switch to stealth mode (slower, avoids rate limits)
rai --rate-limit stealth

# Or reduce parallelism
rai agents config-set rai --rate-limit normal
```

### Audit log growing too large

```bash
# View audit log
tail -f ~/.rai/audit.log | python -m json.tool

# Rotate/clear
> ~/.rai/audit.log

# Change location
export RAI_AUDIT_LOG=/tmp/rai-audit.log
```

### Sessions database issues

**Symptom:** Old sessions not loading, checkpoint errors.

```bash
# Check database
sqlite3 ~/.rai/sessions.db ".tables"

# Start fresh (deletes all sessions)
rm ~/.rai/sessions.db

# Use custom path
export RAI_DB_PATH=/tmp/rai-sessions.db
```

### RTK not working

```bash
# Check if RTK is installed
which rtk

# Test RTK directly
rtk git status

# Disable RTK if causing issues
rai --no-rtk chat
```

### Debug mode

```bash
# Full verbose logging
rai --verbose chat

# Log all LLM calls to file
RAI_DEBUG_LOG_CALLS=1 rai chat

# Dev mode (errors to /tmp/rai-errors.json)
DEV=1 rai chat
```

---

## 24. FAQ

**Q: Do I need a Claude Pro subscription to use RAI?**

No. RAI requires an Anthropic **API key** from [console.anthropic.com](https://console.anthropic.com), which is a separate product from Claude Pro. You can also use OpenAI, Gemini, Groq (free tier), or Ollama (completely free, local).

---

**Q: Can RAI run on a remote server and be accessed from my laptop?**

Yes. Deploy RAI on a server:

```bash
RAI_SERVE_API_KEY=sk-ant-... RAI_SERVER_KEY=mykey rai http serve --host 0.0.0.0 --port 8000
```

Then connect your TUI:

```bash
rai chat --remote-url https://your-server:8000 --server-key mykey
```

---

**Q: How do I make RAI remember my preferences permanently?**

Tell RAI in plain language — it will write to its memory files:

```
"Remember: always include PoC code in findings"
"Remember: I prefer concise output, no verbose explanations"
"Remember: I'm working on a bug bounty program for example.com, scope is *.example.com"
```

These persist across sessions in `~/.rai/agents/rai/memory/`.

---

**Q: Can I use RAI without an internet connection?**

Yes, with Ollama:

```bash
ollama pull qwen2.5:latest
rai agents config-set rai --model ollama/qwen2.5:latest
rai --no-mcp chat   # disable MCP if servers require internet
```

---

**Q: How do I give different subagents different models?**

```bash
rai agents config-set recon --model groq/llama-3.3-70b-versatile --api-key gsk_...
rai agents config-set coder --model openai/gpt-4o --api-key sk-...
```

Each agent config is independent. Subagents that don't have a config inherit the main agent's model.

---

**Q: Where are my conversation sessions stored?**

In `~/.rai/sessions.db` — a SQLite database managed by LangGraph. Each thread (conversation) has its own checkpoint history. List and manage via:

```bash
rai threads list
rai threads delete <thread-id>
```

---

**Q: How do I connect Burp Suite to RAI?**

```bash
rai mcp add burp "npx @burpsuite/mcp-server" --agent recon
# or globally
rai mcp add burp "npx @burpsuite/mcp-server" --scope global
```

Then in your session, Burp's tools appear alongside RAI's built-in tools automatically.

---

**Q: Can I embed RAI in my own Python application?**

Yes, via the SDK:

```python
from rai.sdk import RAIAgent, RAIHTTPServer, HTTPConfig

# Programmatic agent
async with RAIAgent.builder().model("anthropic:claude-sonnet-4-6").build() as agent:
    result = await agent.run("scan this codebase for vulnerabilities")

# Embedded HTTP server
server = RAIHTTPServer(config=HTTPConfig(host="0.0.0.0", port=8000))
server.add_agent(RAIAgent.builder().model("anthropic:claude-sonnet-4-6"))
server.serve()
```

---

**Q: How do I update RAI?**

```bash
rai update          # check and prompt to upgrade
rai update --yes    # auto-upgrade without prompt
rai update --check  # check only, don't upgrade
```

---

*For issues, bug reports, and feature requests: [github.com/RevoltSecurities/RAI/issues](https://github.com/RevoltSecurities/RAI/issues)*