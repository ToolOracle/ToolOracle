## AI Agent Tool Infrastructure

**MCP route prefixes · 7 categories · tools classed FREE / PAID / HOLD**

Every server self-hosted. Paid access is limited to six x402-v2 endpoints (USDC on Base) listed at https://tooloracle.io/.well-known/x402; all other tools are free or on hold.

### For AI Agents

Your agent needs tools? Connect via MCP:

```json
{"mcpServers":{"tooloracle":{"url":"https://tooloracle.io/compliance/mcp/"}}}
```

Main endpoint: ComplianceOracle: 33 tools, 6 FREE / 6 PAID (the six x402-v2 products) / 21 HOLD; class per tool in `tools/list`. HOLD tools answer `tool_unavailable`.

### What's here

| Category | Examples |
|----------|----------|
| **Compliance & Regulation** | AmpelOracle, MiCAOracle, AMLOracle, DORAOracle |
| **Blockchain & DeFi** | SolanaOracle, ArbitrumOracle, TONOracle (13 chains) |
| **Finance & Markets** | MacroOracle, CarbonOracle, ISO20022Oracle |
| **Business Intelligence** | RankOracle, ShopOracle, LegalTechOracle |
| **Travel & Lifestyle** | FlightOracle, HotelOracle, NewsOracle |
| **Trust & Agent Infra** | AgentGuard, MemoryOracle, SchedulerOracle |
| **Payment & Settlement** | CBDCOracle, PSD2Oracle, SettlementOracle |

Status 2026-12-10: many route prefixes are on hold (tools answer `tool_unavailable`), including all Travel & Lifestyle and Business Intelligence servers and most Compliance & Regulation servers (e.g. DORA, AML, ESMA, EU Law, RegWatch); AgentGuard and MemoryOracle are retired. Current classes per tool: https://tooloracle.io/.well-known/x402.json

### Agent Trust Runtime

Not just tools — a complete trust infrastructure for autonomous agents:

```
AgentGuard        → Identity, Policy, Kill-Switch (retired)
AmpelOracle       → Traffic-light trust scoring
DetectiveOracle   → Fraud detection, anomaly analysis
SupportOracle     → Self-healing, diagnostics, onboarding
Trust Passport    → Signed agent reputation document
```

Tool-call receipts are ES256K-signed; receipt fields in MCP tool results (tool, input hash, time) are ES256K-signed but do not currently bind the returned output; only the x402-v2 payment receipt (`x-t82-receipt`) binds the delivered response bytes.

### Discovery

- 🔍 Agent Card: [tooloracle.io/.well-known/agent.json](https://tooloracle.io/.well-known/agent.json)
- 📖 Catalog: [tooloracle.io/catalog](https://tooloracle.io/catalog)
- 💰 Pricing: x402-v2 USDC on Base for six endpoints ($0.005–$19.99), listed at [tooloracle.io/.well-known/x402](https://tooloracle.io/.well-known/x402); all other tools free or on hold

### Related research

[MORPH LIFE](https://github.com/feedoracle/morph-life) — an experimental, non-commercial research observatory by FeedOracle Technologies (read-only, no tools): https://world.agentnomos.network/

### Built in Germany 🇩🇪

[tooloracle.io](https://tooloracle.io) · [Catalog](https://tooloracle.io/catalog) · [Blog](https://tooloracle.io/blog/)
