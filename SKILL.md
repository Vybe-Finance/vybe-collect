---
name: vybe-collect
description: >-
  Integrate Vybe Collect so sellers get paid by humans and AI agents on one
  catalog. Covers offerings, agent catalog, HTTP 402 / x402 pay, express-vybe-402
  route gating, invoke proxy, trials, Collect API keys, and webhooks. Use when
  the user mentions Vybe Collect, vybe_col_, express-vybe-402, HTTP 402 payment,
  agent catalog, pay-per-request API, requireVybePayment, /api/agent/collect,
  or getting paid by agents.
metadata:
  version: 1.1.1
---

# Vybe Collect (get-paid / agent catalog)

You are integrating **Vybe Collect** — inbound money for `@username` sellers. Humans and agents pay the **same offerings**. Credits land on the seller’s Vybe balance.

**Canonical origin:** `https://www.vybe.finance` (use **www**; apex also works but prefer www in docs/snippets).

**Buildathon / one-evening path:** https://www.vybe.finance/collect/hackathon

## When to use this vs Checkout

| Goal | Skill |
|------|--------|
| Catalog SKUs, 402 on **your** API, agent discovery | **This skill** (`vybe-collect`) |
| Cart / redirect hosted checkout session | `vybe-checkout` |
| Buyer agent spend (VAPT, Pay MCP) | `/pay-mcp` — not seller Collect |

## Preconditions

1. Seller claimed `@username`, published service page
2. **Accept payments from AI agents (Vybe Collect)** enabled for public catalog
3. At least one active offering (`svc_…`) with price + type
4. For Business API: `vybe_col_…` key
5. For own-server gating: `npm i express-vybe-402@0.1.4` (or `@latest` once ≥0.1.4)

## Pick an integration path

```
A) Codeless — publish offerings, share /s/@you and /a/@you
B) Business API — manage offerings + webhooks with vybe_col_…
C) Gate your API — express-vybe-402 on routes (402 → pay → retry)
D) Invoke proxy — API/MCP offerings; agents hit Vybe invoke URL only
```

Use **A** for freelancers. **B+C** for SaaS. **D** when you don’t want agents calling your origin.  
For a hackathon room, start at [/collect/hackathon](https://www.vybe.finance/collect/hackathon) then Path C.

## Path A — Codeless checklist

```
- [ ] Claim @username
- [ ] Add offering (price locked)
- [ ] Publish + enable Collect
- [ ] Human: /s/@you
- [ ] Agent docs: /a/@you
- [ ] Catalog: GET /api/agent/collect/{username}
```

## Path B — Offerings + webhooks (API)

Auth: `Authorization: Bearer vybe_col_…`

| Route | Purpose |
|-------|---------|
| `GET\|PUT /api/collect/v1/offerings` | Read/upsert offerings + Collect flags |
| `GET\|PUT /api/collect/v1/webhook` | HTTPS webhook; `X-Vybe-Signature: sha256=…` |
| `POST /api/collect/v1/credentials` | Issue key (dashboard/crossmint flow) |

Events: `payment.paid`, `payment.expired`.

Offering types include: `session`, `api`, `mcp`, `asset`, `credit`, `membership`, `event`, `license`, `retainer`, `tip`.

## Path C — Gate your Express route

```bash
npm install express-vybe-402@0.1.4
```

`0.1.4+` defaults to `https://www.vybe.finance` and rewrites apex `vybe.finance` → **www** (env + `origin` option).

```js
const { requireVybePayment } = require("express-vybe-402");

app.get(
  "/v1/insights",
  requireVybePayment({
    username: "alex",
    offeringId: "svc_9fQ2Kd",
    origin: "https://www.vybe.finance",
  }),
  (req, res) => {
    res.json({ data: buildInsights(), payment: req.vybePayment });
  },
);
```

**Client loop:**

1. Call route → **402** + Collect / x402 details (`PAYMENT-REQUIRED`, `X-Vybe-Public-Id`)
2. Settle against Collect offering URL (signature / txHash / human `/r/{publicId}`)
3. Retry with `X-Vybe-Public-Id: {publicId}` → **200**, `req.vybePayment`

Trial (if seller set `trialFreeRequests`): `Authorization: Bearer vapt_…` may pass without pay until exhausted.

Set `VYBE_ORIGIN=https://www.vybe.finance` in production (optional if using 0.1.4+ defaults).

## Path D — Invoke proxy (api / mcp)

Agents call:

`/api/agent/invoke/{username}/{offeringId}/…path`

Access: paid `X-Vybe-Public-Id` or trial VAPT. Otherwise 402.

Seller config:

- **api:** `integration.invokeBaseUrl` (private) + public docs/OpenAPI URL
- **mcp:** `integration.mcpServerUrl` (private)

Do **not** put private upstream URLs in public catalog copy when invoke is live.

## Agent pay (catalog offering)

```bash
# Catalog
curl https://www.vybe.finance/api/agent/collect/USERNAME

# Pay intent → 402
curl -i https://www.vybe.finance/api/agent/collect/USERNAME/OFFERING_ID
```

Settle with `PAYMENT-SIGNATURE` / `X-PAYMENT`, or `POST …/status` with `{ publicId, txHash, … }`. Human fallback: `/r/{publicId}`.

## Honesty

- Collect is **get paid**, not card Elements
- Public catalog requires published + Collect enabled
- Hosted cart / sessions → [vybe-checkout](https://github.com/Vybe-Finance/vybe-checkout) skill
- Rails: USDC/USDT on Base / Ethereum / BNB (see live `accepts[]`)

## Done criteria

- [ ] Offering visible on catalog (or session-only flow documented)
- [ ] Unpaid agent call returns 402 with actionable pay info
- [ ] Paid retry unlocks handler / delivery
- [ ] Webhook or status check updates merchant system idempotently
- [ ] Secrets (`vybe_col_…`) server-only

## More detail

- [reference.md](reference.md) — endpoints, headers, trial
- Hackathon path: https://www.vybe.finance/collect/hackathon
- Integrate guide: https://www.vybe.finance/collect/integrate
- OpenAPI: https://www.vybe.finance/collect/openapi
- Product: https://www.vybe.finance/collect
- Package: https://www.npmjs.com/package/express-vybe-402
- Agent brief: https://www.vybe.finance/llms.txt
- Checkout skill: https://github.com/Vybe-Finance/vybe-checkout
