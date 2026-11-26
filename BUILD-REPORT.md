# BUILD REPORT — kpiscout

Clean-room rebuild of `com.kpidepot/kpi-depot` v1.0.0
(remote-only MCP server at `https://kpidepot.com/mcp`),
built 2026-10-28 as a forwarding client. Package: `@reneturcios/kpiscout`
0.1.0, registry name `io.github.CloudCorpRecords/kpiscout`.

## Surface built

**FULL surface: all 3 captured tools built**, none omitted.

| Tool | Required fields as served |
|------|---------------------------|
| `search_kpis` | `query` |
| `get_kpi` | `kpi_id` |
| `get_benchmarks` | `kpi_id` |

Each served tool carries exactly the keys `name`,
`title`, `description`, `inputSchema` — the capture
carries a `title` key per tool, so the fixture carries
it and it is served verbatim (`Search KPIs`,
`Get KPI Details`, `Get KPI Benchmarks`). No
`additionalProperties` key and no `$schema` marker
appear in any captured `inputSchema`, and none was
invented. Property shapes are served verbatim,
including `search_kpis`' optional `function` filter
(16-value corporate-function enum) and `industry`
filter (12-value sector enum), and `get_benchmarks`'
single-value-only `kpi_id`. The tool literals were
generated programmatically from
`harness/fixtures/kpidepot-tools-original.json` by the
script at `/tmp/laneb9-kpiscout-scratch/gen.py`
(parse + re-serialise, spliced into `src/forward.ts`
between the TOOL_DEFS_GENERATED markers) — never
retyped — and the generator's round-trip check
confirmed the spliced block parses back deep-equal to
the fixture's 3 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

The surface is search and read over the vendor's
published KPI library: keyword search across 20,000+
corporate KPIs with function/industry filters, the
full record for one KPI (definition, formula,
pitfalls, improvement levers, related KPIs), and that
KPI's benchmark values with industry/geography/
period/sample metadata and full source attribution.
A published dataset, read-only; benchmarks describe
industries, not entities the caller names for a
verdict. No judgment calls.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, titles, descriptions, the `required` arrays
(`query`; `kpi_id`; `kpi_id`), and the property
shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://kpidepot.com/mcp`.
- Env override `KPIDEPOT_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent, under any environment. Tests assert that no
  `Authorization` header (and no `X-API-Key` header) is sent with an
  empty environment, with a `KPIDEPOT_API_KEY`-style variable
  present, and with `AUTHORIZATION` / `API_KEY` /
  `KPIDEPOT_TOKEN` variables present.
- Error rendering `kpiscout error:` text for upstream failures
  — labelled reconstruction.
- Upstream results pass through verbatim, including `isError` and
  extra fields. tools/call is forwarded as streamable-HTTP JSON-RPC:
  initialize (protocolVersion `2025-03-26`) →
  notifications/initialized → tools/call, honouring `Mcp-Session-Id`
  when issued; plain-JSON and SSE replies are both parsed. The
  forwarding core takes an injectable fetch; tests stub the
  upstream — no live network calls in tests, and no live call is
  claimed beyond the coordinator's tools/list capture.

## Deviations

**None.** No write-guard workaround was needed in this session:
the lockfile, `npm ci`, `tsc` build and test suite all ran
through the normal routes (direct `node_modules/.bin/tsc` /
`tsx` binaries), and `dist/` is the direct output of
`tsc` on the validated sources.

## Lockfile

Generated clean from birth (Route 3, clean dir, no
`node_modules`, no pre-existing lockfile):
`npm install --package-lock-only --ignore-scripts --offline`
→ success. Parses as JSON; `name` == `@reneturcios/kpiscout`;
exactly **128** package entries; sha256
`4c0761bbeb24dcb5cbaccf1440284b0fe707935b9717521b1630b6d3962d12c5`.
`npm ci --ignore-scripts --offline` then succeeded and the
lockfile sha256 was re-verified **unchanged** afterwards.

## server.json

- Description exactly: "Search 20,000+ corporate KPIs and source-attributed industry benchmarks by keyword." — **83 characters** (measured from the written file).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/kpiscout:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio. Dockerfile
  (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/kpiscout"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/kpiscout`
  and its smoke test asserts the server name `kpiscout`.

## Verification (run 2026-10-28, builder session)

1. `npm install --package-lock-only --ignore-scripts --offline`
   → success; lockfile parses, name `@reneturcios/kpiscout`,
   128 package entries (see Lockfile).
2. `npm ci --ignore-scripts --offline` → success; lockfile
   sha256 unchanged.
3. `tsc --noEmit` (direct `node_modules/.bin/tsc`) → exit 0.
4. `tsc` build → exit 0; `node dist/cli.js --version` → `0.1.0`.
5. Full suite (`tsx --test test/*.test.ts`, direct
   `node_modules/.bin/tsx`) → **64 tests,
   64 pass, 0 fail** (registration-integrity suite deep-equals
   the served tools/list against the fixture's 3 tools, in
   order, at both the registry level and through an
   in-memory-transport MCP `tools/list`; plus per-tool schema
   detail assertions including the per-tool title check and
   the function/industry enum checks, session
   handling/reuse, env override, the no-Authorization-header
   assertions under every environment, verbatim argument
   forwarding for all 3 tools and result pass-through
   including upstream isError, SSE parsing, error rendering,
   MCP-layer validation, and CLI behaviour).
6. Parity (harness, tools-file mode):
   `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/kpidepot-tools-original.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/kpiscout/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/kpiscout/parity-out/`
   → **verdict PASS, parity 100.0** (3/3 identical, 0 missing,
   0 extra, no schema diffs). Output in `parity-out/`.
