# Vybe Collect — one catalog, humans and agents get paid

[![skills.sh](https://skills.sh/b/Vybe-Finance/vybe-collect)](https://skills.sh/Vybe-Finance/vybe-collect)

**Agent Skill for [Vybe Collect](https://www.vybe.finance/collect)** — the inbound rail where **people and AI agents pay the same offerings**. Publish a price list once. Humans book on your storefront. Agents discover your catalog, hit HTTP 402, settle USDC/USDT, and retry. Money lands on **one Vybe balance**.

Collect is how sellers **get paid** in agentic commerce. Pair with [vybe-checkout](https://github.com/Vybe-Finance/vybe-checkout) for hosted cart sessions; use **this skill** when you gate APIs, ship `express-vybe-402@0.1.4+`, or wire the agent catalog.

**One-evening path:** [vybe.finance/collect/hackathon](https://www.vybe.finance/collect/hackathon)

---

## Install via skills.sh (recommended)

[skills.sh](https://skills.sh) is the open Agent Skills directory (Vercel). **No submission form** — public GitHub + valid `SKILL.md` + installs via the CLI.

```bash
npx skills add Vybe-Finance/vybe-collect -g -y
```

Installs to Cursor, Claude Code, Codex, Copilot, and [70+ agents](https://skills.sh/docs). Add `-a cursor` to target one agent. Leaderboard rank comes from anonymous install counts.

---

## Why this matters

| Old world | Vybe Collect |
|-----------|----------------|
| Human checkout page + separate “agent API billing” | One `@username` catalog |
| Paste wallet addresses into prompts | Machine-readable offerings + 402 pay intents |
| Agents can’t complete card checkout | x402 / HTTP 402 settle, then retry with proof |
| Free tier = honor-system API keys | Optional **trial requests** per VAPT on api/mcp offerings |

**The innovation:** same SKU, same price, same balance — whether the buyer is a person or software.

---

## What you get

- **Service page** `/s/@you` for humans
- **Agent catalog** `GET /api/agent/collect/{username}`
- **HTTP 402 / x402** pay on offerings and gated routes
- **`express-vybe-402`** — `npm i express-vybe-402@0.1.4` middleware for your Express API
- **Invoke proxy** — agents call Vybe; your upstream stays private (api/mcp)
- **Business API** — offerings, webhooks, `vybe_col_…` keys
- **This skill** — teaches your AI IDE how to integrate without guessing endpoints
- **Hackathon path** — https://www.vybe.finance/collect/hackathon
- **Integrate docs** — https://www.vybe.finance/collect/integrate

Offering types: session, api, mcp, asset, credit, membership, event, license, retainer, tip.

---

## Works in these AI tools (Agent Skills standard)

This repo is a portable **`SKILL.md`** package ([Agent Skills open standard](https://agentskills.io)). Same files, multiple agents — install once per tool:

| AI tool | Project install | Global install |
|---------|-----------------|----------------|
| **[Cursor](https://cursor.com)** | `.cursor/skills/vybe-collect/` | `~/.cursor/skills/vybe-collect/` |
| **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)** | `.claude/skills/vybe-collect/` | `~/.claude/skills/vybe-collect/` |
| **[OpenAI Codex CLI](https://developers.openai.com/codex)** | `.codex/skills/vybe-collect/` | `~/.codex/skills/vybe-collect/` |
| **Cross-client convention** | `.agents/skills/vybe-collect/` | `~/.agents/skills/vybe-collect/` |

**Also reported to support Agent Skills `SKILL.md`** (install path varies — check each product’s docs):

- **GitHub Copilot** (Agent mode in VS Code)
- **Google Gemini CLI**
- **Goose** (Block)
- **Roo Code**
- **Cline**
- **Amp** (Sourcegraph)
- **Windsurf** and other editors on the [agentskills.io](https://agentskills.io) showcase

> **Tip:** Cursor also discovers skills in `.claude/skills/` and `.codex/skills/`, so one clone often covers Cursor + Claude + Codex in the same repo.

---

## Install (manual / git clone)

```bash
# Pick ONE path for your primary IDE, or clone to several (see table above)

# Cursor (project)
mkdir -p .cursor/skills
git clone https://github.com/Vybe-Finance/vybe-collect.git .cursor/skills/vybe-collect

# Claude Code (global)
mkdir -p ~/.claude/skills
git clone https://github.com/Vybe-Finance/vybe-collect.git ~/.claude/skills/vybe-collect

# Codex CLI (global)
mkdir -p ~/.codex/skills
git clone https://github.com/Vybe-Finance/vybe-collect.git ~/.codex/skills/vybe-collect
```

**Cursor remote rule:** Customize → Rules → Add Rule → Remote Rule (Github) →  
`https://github.com/Vybe-Finance/vybe-collect`

---

## Invoke

| Tool | How |
|------|-----|
| **Cursor** | `/vybe-collect` in Agent chat |
| **Claude Code** | Ask to use **vybe-collect**, or `@` attach the skill |
| **Codex CLI** | Reference skill by name; Codex loads from `.codex/skills/` |
| **Others** | Follow that tool’s Agent Skills docs; same `SKILL.md` body |

Example prompt: *“Use vybe-collect to gate `/v1/insights` with express-vybe-402.”*

---

## 60-second API sketch

```bash
# Agent discovers catalog
curl https://www.vybe.finance/api/agent/collect/YOUR_USERNAME

# Unpaid call → 402 + pay instructions
curl -i https://www.vybe.finance/api/agent/collect/YOUR_USERNAME/svc_OFFERING_ID

# After settle → retry your route with X-Vybe-Public-Id
```

**Express (your server):**

```js
const { requireVybePayment } = require("express-vybe-402");

app.get("/v1/insights", requireVybePayment({
  username: "alex",
  offeringId: "svc_9fQ2Kd",
  origin: "https://www.vybe.finance",
}), handler);
```

Full detail: [`reference.md`](reference.md) · [`SKILL.md`](SKILL.md) · [OpenAPI](https://www.vybe.finance/collect/openapi) · [Hackathon](https://www.vybe.finance/collect/hackathon)

---

## Who this is for

- **API / MCP sellers** — meter routes, hide origin behind invoke proxy  
- **Freelancers** — codeless catalog at `/s/@you` + agent docs at `/a/@you`  
- **SaaS with agent traffic** — 402 before handler runs; webhooks on paid  
- **Teams on Cursor, Claude, Codex, Copilot** — one skill repo, no rewrite per IDE  

---

## Honesty

- Collect is **get paid** (inbound), not buyer VAPT / Pay MCP  
- Settlement is **USDC/USDT**, not card acquiring  
- Hosted cart redirects → use [vybe-checkout](https://github.com/Vybe-Finance/vybe-checkout)  
- Public catalog requires published page + Collect enabled  

---

## Links

| | |
|--|--|
| Product | [vybe.finance/collect](https://www.vybe.finance/collect) |
| Native Checkout skill | [vybe-checkout](https://github.com/Vybe-Finance/vybe-checkout) |
| npm middleware | [express-vybe-402](https://www.npmjs.com/package/express-vybe-402) |
| Agent brief | [llms.txt](https://www.vybe.finance/llms.txt) |

Built by [Vybe](https://www.vybe.finance) — one catalog. Humans and agents. One balance.
