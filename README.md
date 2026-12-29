# x402 Agent APIs Registry

This repository contains the listing files for 14 remote MCP servers in the [official MCP Registry](https://registry.modelcontextprotocol.io). It does not contain the servers' source code.

All servers use the Streamable HTTP transport. Paid calls use x402 and are priced in USDC on Base. The standard price is $0.005 USDC per paid call, with these exceptions:

- **Invoice Checks:** $0.002 USDC per paid call.
- **LabConsensus:** Introductory pricing applies. See its [pricing endpoint](https://labconsensus.apps.grok.bot/v1/pricing) for current prices.

Each service publishes its current payment terms at `/.well-known/x402` and its HTTP API specification at `/openapi.json`.

LabConsensus, LabInterference, PreOpConsensus and VaxConsensus return cited reference data. They do not provide medical advice.

| Server | Description | MCP endpoint | Price per paid call (Base USDC) |
| --- | --- | --- | --- |
| [LabConsensus](https://labconsensus.apps.grok.bot) | Cited reference data on laboratory reference intervals from published studies. Not medical advice. | https://labconsensus.apps.grok.bot/api/mcp | [See pricing](https://labconsensus.apps.grok.bot/v1/pricing) |
| [LabInterference](https://labinterference.apps.grok.bot) | Cited reference data on published laboratory assay interference reports. Not medical advice. | https://labinterference.apps.grok.bot/api/mcp | $0.005 |
| [PreOpConsensus](https://preopconsensus.apps.grok.bot) | Cited reference data on research about perioperative medication classes. Not medical advice. | https://preopconsensus.apps.grok.bot/api/mcp | $0.005 |
| [VaxConsensus](https://vaxconsensus.apps.grok.bot) | Cited reference data on U.S. federal immunization guidance and history. Not medical advice. | https://vaxconsensus.apps.grok.bot/api/mcp | $0.005 |
| [Invoice Checks](https://invoice-checks.apps.grok.bot) | Check USD invoice totals, find duplicate invoices, and match invoices to orders and receipts. | https://invoice-checks.apps.grok.bot/api/mcp | $0.002 |
| [SanctionsCheck](https://sanctions-check.apps.grok.bot) | Screen names and wallet addresses against OFAC, UK and EU sanctions lists. | https://sanctions-check.apps.grok.bot/api/mcp | $0.005 |
| [PaidAPIPreflight](https://paid-api-preflight.apps.grok.bot) | Compare x402 APIs across public directories and check their live payment terms. | https://paid-api-preflight.apps.grok.bot/api/mcp | $0.005 |
| [AgentAccess](https://agent-access.apps.grok.bot) | Look up website rules for AI agents, including robots.txt, shopping manifests and agent cards. | https://agent-access.apps.grok.bot/api/mcp | $0.005 |
| [RecordingConsent](https://recording-consent.apps.grok.bot) | Look up recording consent rules and cited statutes by location. Not legal advice. | https://recording-consent.apps.grok.bot/api/mcp | $0.005 |
| [DataRights](https://data-rights.apps.grok.bot) | Look up usage terms and licenses for websites, datasets, software packages and AI services. | https://data-rights.apps.grok.bot/api/mcp | $0.005 |
| [ReturnTerms](https://return-terms.apps.grok.bot) | Look up store return windows, deadlines, restocking fees and return conditions. | https://return-terms.apps.grok.bot/api/mcp | $0.005 |
| [CitedFactCheck](https://cited-fact-check.apps.grok.bot) | Check factual claims against multiple sources and return dated, linked citations. | https://cited-fact-check.apps.grok.bot/api/mcp | $0.005 |
| [TokenPriceCompare](https://token-price-compare.apps.grok.bot) | Compare on-chain token prices, slippage, liquidity and oracle prices across trading pools. | https://token-price-compare.apps.grok.bot/api/mcp | $0.005 |
| [TokenRiskCheck](https://token-risk-check.apps.grok.bot) | Check token contract permissions, trading taxes, liquidity locks and published audits. | https://token-risk-check.apps.grok.bot/api/mcp | $0.005 |

## Publishing

The workflow in `.github/workflows/publish.yml` publishes each `servers/<name>/server.json` to the MCP Registry using GitHub Actions OIDC. It skips versions that are already present in the registry.
