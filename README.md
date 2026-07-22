# ToolOracle — Capability Router for Autonomous Agents

ToolOracle is the public capability router for the **OracleNet** mesh: a way for
autonomous agents to **discover, route to, verify, and call** MCP and A2A tools,
with **route-dependent x402 payment** where a specific tool requires it.

It is **not** a marketplace, **not** a static tool list, and **not** a single
product. It is a discovery-and-routing layer in front of many self-hosted MCP
servers.

`MCP` · `A2A` · `x402 v2` · `USDC on Base` · Built in Herford, Germany 🇩🇪

> **Numbers in this README are snapshots.** Every count below is copied from a
> machine-readable source with its own `generated_at` timestamp. The live source
> is always authoritative — fetch it and read the field. Snapshot as-of:
> **2026-07-22T10:25Z** (`/assets/catalog.json`).

---

## What ToolOracle is (and isn't)

| Question | Answer |
|----------|--------|
| What is it? | A capability **router / discovery layer** for the OracleNet mesh of MCP + A2A servers. |
| Router, registry, marketplace or gateway? | Primarily a **discovery + routing layer**, fronted by an **x402 payment gateway** for the subset of routes that are priced. Not a marketplace. |
| What is actually live? | Discovery artifacts, MCP/A2A endpoints, and the x402 v2 gateway (18 payment-enabled products). See [Status](#status-live--held--beta--planned). |
| What is deliberately held? | `/payments/mcp` (PaymentOracle) is on an intentional **security hold**. One identity (GPUOracle) is **quarantined**. Some routes (e.g. `asia_scan`) are **held**. |
| What does it *not* guarantee? | Not every response is signed; not every call is anchored; tool outputs are **evidence / indicators**, not legal verdicts or certifications. See [Trust model](#trust--verification-model). |

---

## Try it in 60 seconds (non-mutating)

Everything here is an anonymous `GET` — no key, no payment, no registration, no
state change.

```bash
# 1. Who is this agent? (A2A Agent Card)
curl -s https://tooloracle.io/.well-known/agent.json | head

# 2. What capabilities exist? (canonical catalog, regenerated every 5 min)
curl -s https://tooloracle.io/assets/catalog.json | head

# 3. What is the payment/x402 model? (v2 gateway manifest)
curl -s https://tooloracle.io/.well-known/x402 | head
```

Connect an MCP client:

```json
{
  "mcpServers": {
    "tooloracle": { "url": "https://tooloracle.io/mcp/" }
  }
}
```

---

## MCP & A2A quickstart

- **MCP gateway:** `https://tooloracle.io/mcp/`
- **A2A JSON-RPC endpoint:** `https://tooloracle.io/a2a/jsonrpc` (10 skills)
- **Agent Card:** [`/.well-known/agent.json`](https://tooloracle.io/.well-known/agent.json)
- **MCP descriptor:** [`/.well-known/mcp.json`](https://tooloracle.io/.well-known/mcp.json)
- **Discovery is free.** Listing, catalog, agent cards and MCP `tools/list` cost
  nothing. Only specific priced routes require payment (see [x402](#x402--access-model)).

### Minimal examples

`curl` — fetch the catalog (free):

```bash
curl -s https://tooloracle.io/assets/catalog.json
```

Python — read the catalog (free, standard library only):

```python
import json, urllib.request
with urllib.request.urlopen("https://tooloracle.io/assets/catalog.json") as r:
    catalog = json.load(r)
print(catalog["total_oracles"], "identities /", catalog["oracles_online"], "online")
```

Node — read the catalog (free):

```js
const res = await fetch("https://tooloracle.io/assets/catalog.json");
const catalog = await res.json();
console.log(catalog.total_oracles, "identities /", catalog.oracles_online, "online");
```

---

## Catalog & count semantics

Different numbers mean different things. They are **not** interchangeable. All
values below are from `/assets/catalog.json` (`generated_by: oraclenet/beacon.py`,
5-minute cron), as-of **2026-07-22T10:25Z**.

| Level | Value | Definition | Field |
|-------|-------|------------|-------|
| Canonical identities | **100** | Declared canonical oracle identities (incl. offline / held / quarantined) | `total_oracles` |
| Public online servers | **89** | Identities currently reachable by probe | `oracles_online` |
| Registered tools | **1096** | Tools catalogued for those identities | `total_tools` |
| Public categories | **7** | Public capability categories | `categories` |
| Payment-enabled products | **18** | Products with at least one priced x402 route | `/.well-known/x402` → `counts.paid_products` |

By category (identities / catalogued tools, from `/assets/catalog.json`):

| Category | Identities | Tools |
|----------|-----------:|------:|
| Compliance & Regulation | 34 | 423 |
| Blockchain & Crypto | 25 | 225 |
| Business Intelligence | 15 | 141 |
| Trust & Identity | 12 | 133 |
| Finance & Macro | 8 | 117 |
| Travel & Lifestyle | 4 | 38 |
| Sustainability | 1 | 12 |

> The 7 public categories cover **99 of the 100** identities and **1089 of the
> 1096** tools. The remaining identity (GPUOracle) is **quarantined** and is
> intentionally excluded from the public categories. "Identities" is the total
> per category — the **89** online figure is a mesh-wide subset, not a
> per-category count.

If you publish any of these numbers, cite the field and the `generated_at`
timestamp with them.

---

## Discovery architecture

```mermaid
flowchart LR
    A[Agent intent] --> B[ToolOracle discovery / router]
    B --> C[Selected MCP / A2A endpoint]
    C --> D{Route priced?}
    D -- no --> E[Result]
    D -- yes --> F[HTTP 402 challenge]
    F --> G[Pay: EIP-712 USDC on Base]
    G --> H[Retry with X-PAYMENT]
    H --> I[Result + endpoint-specific receipt]
```

Discovery entry points:

- Catalog: [`/assets/catalog.json`](https://tooloracle.io/assets/catalog.json)
- Agent Card (A2A): [`/.well-known/agent.json`](https://tooloracle.io/.well-known/agent.json)
- x402 gateway manifest: [`/.well-known/x402`](https://tooloracle.io/.well-known/x402)
- Coinbase CDP Bazaar: `search?query=tooloracle`

---

## Trust & verification model

ToolOracle publishes a machine-readable
[verification policy](https://tooloracle.io/.well-known/verification-policy.json).
Read it — it is authoritative. In short:

- **Signing and anchoring support is endpoint- and response-specific. Verify the
  fields and key identifiers returned with each result.** There is no global flag
  that forces signing on every tool, and not every response is signed.
- Where a signature is present, it uses **ES256K**; verify it against the
  published [`/.well-known/jwks.json`](https://tooloracle.io/.well-known/jwks.json)
  using the `kid` on the response.
- **Blockchain anchoring is applied only to defined evidence flows**, not to every
  call. When present, the anchor reference is declared in the response body. The
  policy currently references anchoring across polygon, base, xrpl, hedera and
  avalanche.
- **Key material is currently shared with the FeedOracle layer** (the DID document
  declares a controller relationship to `did:web:feedoracle.io`). A dedicated
  ToolOracle issuer key is **planned but not yet deployed** — treat the current
  state as legacy and check key identifiers per response.
- A signature attests to the **origin and integrity of the payload**. It does not
  attest to the truth of third-party data referenced inside the payload.

Tool outputs are **evidence, indicators and review support** — not legal decisions,
certifications, or guarantees of regulatory compliance.

---

## x402 / access model

- **Free:** discovery (catalog, agent cards, MCP `tools/list`) and a subset of
  tools. `/x402/catalog.json` currently lists 64 free tools.
- **Priced:** specific routes require payment via **x402 v2**. Calling a priced
  route without payment returns **HTTP 402 before any tool executes** (fail-closed)
  with a payment challenge.
- The 402 challenge declares **amount, asset, network and version**. Payment is
  **USDC on Base** (`eip155:8453`), settled through the **Coinbase CDP facilitator**;
  the `payTo` address, asset and amount are published in
  [`/.well-known/x402`](https://tooloracle.io/.well-known/x402) and echoed in each
  challenge. Retry with the `X-PAYMENT` header to complete the call.
- **Pricing is route-dependent.** The base unit is **$0.01/unit** and per-tool
  prices currently range roughly **$0.003–$0.30** (check `/x402/catalog.json` for
  the live figure). Prices may adjust; the catalog is the source of truth.

This README describes the **access mechanism**, not revenue. Whether any given
route has external paying callers is out of scope here — do not infer usage or
earnings from the existence of a priced route.

---

## Security & responsible use

- **`/payments/mcp` (PaymentOracle) is intentionally disabled** and returns
  `503 {"reason":"security_hold"}`. This is a deliberate fail-closed state, not an
  outage. Do not treat it as a bug.
- ToolOracle **receives** payments; it does **not** autonomously spend, transfer or
  sign on your behalf. Outbound spend-locks are operator-gated.
- Use tool outputs as inputs to your own decision process. Do not present them as
  certifications or legal advice.

---

## Status (live / held / beta / planned)

| Component | Status |
|-----------|--------|
| MCP gateway (`/mcp/`) | 🟢 Live |
| A2A Agent Card + JSON-RPC (10 skills) | 🟢 Live |
| Discovery artifacts (catalog, agent-pulse, x402 manifest) | 🟢 Live |
| x402 v2 payment gateway (18 payment-enabled products) | 🟢 Live |
| Dedicated ToolOracle issuer key (own JWKS/DID) | 🟡 Planned (currently shared with FeedOracle) |
| `/payments/mcp` (PaymentOracle) | 🔴 Held (security hold, `503`) |
| GPUOracle | 🔴 Quarantined |
| DealOracle / escrow flows | 🟡 Held / capability, not active business |

---

## Contributing

Issues and pull requests that **correct inaccurate public claims** — stale counts,
broken links, over-broad signing/anchoring statements, outdated pricing — are
especially welcome. Please cite the machine-readable source (with its
`generated_at`) for any number you add or change.

## License

No license file is currently published for this profile repository. Until one is
added, no open-source license is granted; treat the content as **all rights
reserved**. A license decision is tracked in the roadmap below.

## Roadmap

- [ ] Migrate to a **dedicated ToolOracle issuer key** (own JWKS + DID), replacing
      the shared FeedOracle key material.
- [ ] Resolve the `manifest.json` detail listing (summary is correct; the
      `servers[]` array is currently empty).
- [ ] Publish a license for this repository.
- [ ] Restore `/payments/mcp` from its security hold once review completes.

---

*Discovery: [tooloracle.io](https://tooloracle.io) · [Catalog](https://tooloracle.io/catalog) · [Blog](https://tooloracle.io/blog/) · [Agent Card](https://tooloracle.io/.well-known/agent.json)*
