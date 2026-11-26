# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted KPI Depot MCP server. All three captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_kpis`, `get_kpi`, `get_benchmarks` — keyword search across 20,000+ corporate KPIs with corporate-function and industry filters, the full record for one KPI (definition, formula, pitfalls, improvement levers, related KPIs), and that KPI's benchmark values with industry, geography, period and sample metadata and full source attribution.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `kpiscout error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `KPIDEPOT_MCP_URL`. The registry record declares no headers on the remote, so no auth header is ever sent.
