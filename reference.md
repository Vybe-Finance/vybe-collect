# Vybe Collect — API reference

Base: `https://www.vybe.finance`

## Catalog (public)

`GET /api/agent/collect/{username}`

Requires page `published` + `agentCollectEnabled`. Returns offerings with `payUrl`, pricing, optional `invoke`, optional `trial`.

## Pay offering (402)

`GET|POST /api/agent/collect/{username}/{offeringId}`

Without payment → **402**:

- JSON body with `accepts[]`, `vybe.publicId`, human request URL
- `PAYMENT-REQUIRED` (x402)

With `PAYMENT-SIGNATURE` or `X-PAYMENT` → settle → **200** + `PAYMENT-RESPONSE`.

### Status / manual settle

- `GET …/status?publicId=…`
- `POST …/status` body `{ publicId, txHash, chain?, token?, payerNote? }`

## Invoke proxy

`/api/agent/invoke/{username}/{offeringId}/…`

Headers on success: `X-Vybe-Invoke`, `X-Vybe-Invoke-Access: trial|paid`.

Access:

1. `Authorization: Bearer vapt_…` (trial when configured)
2. `X-Vybe-Public-Id` after pay
3. Else 402

On successful proxy, Vybe forwards to your upstream:

- `X-Vybe-Public-Id` — paid/trial payment id (verify via status API or webhook ledger)
- `X-Vybe-Invoke-Access: trial|paid`

Use these instead of customer API keys for agent traffic. Human buyers keep your existing key signup.

## Trial (api / mcp)

Offering field `trialFreeRequests` (0–100).

- Claim: `POST /api/agent/collect/{username}/{offeringId}/access` with Bearer VAPT
- Peek: `GET …/access`
- Tracked per VAPT × offering

## Business API

| Route | Auth | Purpose |
|-------|------|---------|
| `POST /api/collect/v1/credentials` | body `crossmintId` | Create `vybe_col_…` |
| `GET /api/collect/v1/credentials` | query | List prefixes |
| `DELETE /api/collect/v1/credentials` | body | Revoke |
| `GET\|PUT /api/collect/v1/offerings` | Bearer | Offerings + flags |
| `GET\|PUT /api/collect/v1/webhook` | Bearer | Webhook URL + secret |

Webhook: `X-Vybe-Signature: sha256=…`  
Events: `payment.paid`, `payment.expired`.

## express-vybe-402

```bash
npm i express-vybe-402@0.1.4
```

Prefer **≥0.1.4** — defaults to `https://www.vybe.finance` and rewrites apex → www.

```js
requireVybePayment({ username, offeringId, origin? })
```

Default origin: `process.env.VYBE_ORIGIN` || `https://www.vybe.finance`.

On pass: `req.vybePayment`; on trial: `req.vybeTrial`.

Hackathon starter: https://www.vybe.finance/collect/hackathon · Integrate: https://www.vybe.finance/collect/integrate · OpenAPI: https://www.vybe.finance/collect/openapi

## Env (seller infra)

```bash
VYBE_ORIGIN=https://www.vybe.finance
VYBE_COLLECT_API_KEY=vybe_col_…   # if using Business API from your server
```

Vybe platform envs (facilitator, RPCs) are on Vybe’s side — merchants don’t set those for basic Collect.

## Human URLs

| URL | Role |
|-----|------|
| `/s/@you` | Storefront |
| `/a/@you` | Agent docs |
| `/r/{publicId}` | Hosted pay for a payment request |
| `/collect/hackathon` | One-evening build path |
| `/collect/integrate` | Full integrate docs |
| `/checkout` | Merchant Checkout product door |

For **Native Checkout** sessions, see **vybe-checkout**.
