# payequity

Pay transparency: public page search, readiness checks, Egapro index lookup, demo-form link. payequity is a local forwarding client for the hosted MCP service at www.entangleeq.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search`** — Use this when a ChatGPT user asks about PariteCK, Egapro, Directive (UE) 2023/970, pay transparency, the Score Parité (IDS), or PariteCK public product information. Required: `query`.
- **`fetch`** — Use this when ChatGPT needs the full public text for a specific PariteCK page returned by search. Required: `id`.
- **`assess_readiness`** — Use this when a user wants a first-pass readiness check for French/EU pay transparency obligations before requesting an PariteCK demo. Required: `country`, `headcount`.
- **`simulate_index_2027`** — Use this when a French employer (or their advisor) asks what the reform of the French gender-equality index (Index Egapro) means for them, or wants to look up a company's current published index by SIREN or company name. Required: `query`.
- **`request_demo_lead`** — Use this when a user wants to be contacted by PariteCK, or asks for a demo, a quote or a meeting.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/payequity mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "payequity": {
      "command": "npx",
      "args": ["-y", "@reneturcios/payequity", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/payequity
docker run --rm ghcr.io/cloudcorprecords/payequity search '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
payequity search '{"query":"test query"}'
payequity fetch '{"id":"test id"}'
payequity --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `PAYEQUITY_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.entangleeq.com/api/mcp-public`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so payequity sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `payequity error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
