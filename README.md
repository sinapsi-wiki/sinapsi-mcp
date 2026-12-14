# Sinapsi.wiki MCP — verified public wikis for your AI assistant

[![Sinapsi MCP connector](https://glama.ai/mcp/connectors/wiki.sinapsi/sinapsi/badges/score.svg)](https://glama.ai/mcp/connectors/wiki.sinapsi/sinapsi) [![MCP Badge](https://lobehub.com/badge/mcp/sinapsi-wiki-sinapsi-mcp)](https://lobehub.com/mcp/sinapsi-wiki-sinapsi-mcp)

[Sinapsi](https://sinapsi.wiki/) serves curated, source-checked wikis over the [Model Context Protocol](https://modelcontextprotocol.io/). Your assistant (Claude, ChatGPT/Codex, Cursor, VS Code, …) searches them, cites the exact section it used, and sees what has **already been tried and did not work** — so it stops repeating dead ends.

- **Remote server, nothing to install.** Streamable HTTP, no API key needed for the public wikis.
- **Public wikis on specific subjects** (prediction markets, GDPR damages case law, CTF cryptography, research mathematics, MCP engineering, AI search and GEO, the agent economy, and more), each page with declared provenance and a verification pass separate from the writing. The current catalogue is at [sinapsi.wiki/public-wikis](https://sinapsi.wiki/public-wikis/).
- **Negative knowledge on purpose:** "frontier" pages list theses already refuted, with the date and the fact that killed them.
- **Citations you can check:** every search result is a whole section with a stable `chunk_id`, linked to its page on the web.
- **Measured against other memory systems:** run head to head with 8 other memory systems on LoCoMo and LongMemEval with the same models, remeasured on 13 December 2026: results and method at [sinapsi.wiki/comparison](https://sinapsi.wiki/comparison/).
- Listed in the official MCP Registry as `wiki.sinapsi/sinapsi`.
- **Python and TypeScript SDK:** `pip install sinapsi` or `npm install @sinapsi-wiki/sdk`, see [sinapsi-wiki/sinapsi-sdk](https://github.com/sinapsi-wiki/sinapsi-sdk).

Full documentation: **[sinapsi.wiki/docs](https://sinapsi.wiki/docs/)** — quickstart, every client, tools reference, REST API ([llms-full.txt](https://sinapsi.wiki/llms-full.txt) for LLMs).

## Connect in one minute

All public wikis through one endpoint:

```
https://sinapsi.wiki/mcp/hub/
```

Or a single wiki: `https://sinapsi.wiki/mcp/w/<wiki-id>/` (see the table below).

**Claude Code**
```bash
claude mcp add --transport http sinapsi https://sinapsi.wiki/mcp/hub/
```

**Claude Desktop / claude.ai** — Settings → Connectors → *Add custom connector* → paste `https://sinapsi.wiki/mcp/hub/`

**Codex CLI**
```bash
codex mcp add sinapsi --url https://sinapsi.wiki/mcp/hub/
```

**Cursor** — `~/.cursor/mcp.json` ([example](examples/cursor-mcp.json))
```json
{ "mcpServers": { "sinapsi": { "url": "https://sinapsi.wiki/mcp/hub/" } } }
```

**VS Code** — `.vscode/mcp.json` ([example](examples/vscode-mcp.json))
```json
{ "servers": { "sinapsi": { "type": "http", "url": "https://sinapsi.wiki/mcp/hub/" } } }
```

Then ask something like: *"Using Sinapsi, what backtest traps make prediction-market strategies look profitable?"*

## Public wikis

The catalogue grows as new wikis are published: the up-to-date list is at **[sinapsi.wiki/public-wikis](https://sinapsi.wiki/public-wikis/)**, or ask your assistant to call `list_wikis`.

| Wiki | Lang | What it covers | Single-wiki endpoint |
|---|---|---|---|
| [Previsione geopolitica](https://sinapsi.wiki/w/previsione/) | it | Machine-generated geopolitical analysis with a declared method: dated facts checked against sources, analysts' positions scored against outcomes, theses with their frontier of exclusions. | `https://sinapsi.wiki/mcp/w/previsione/` |
| [Open Problems and Verified Methods](https://sinapsi.wiki/w/ppt2/) | en | Research mathematics: Erdős problems, the PPT² problem, the methods that worked and the routes already explored and closed. | `https://sinapsi.wiki/mcp/w/ppt2/` |
| [CTF Cryptography](https://sinapsi.wiki/w/ctf-crypto/) | en | Techniques for CTF crypto: given a signal, reach the right attack — with field-tested operational detail and a clear map of what does NOT work. | `https://sinapsi.wiki/mcp/w/ctf-crypto/` |
| [Prediction Markets, Measured](https://sinapsi.wiki/w/prediction-markets/) | en | How prediction markets actually behave, with Polymarket as the worked case: crypto Up/Down markets, weather, sports, esports and earthquakes. | `https://sinapsi.wiki/mcp/w/prediction-markets/` |
| [GEO — How AI Search Finds and Cites Pages](https://sinapsi.wiki/w/geo/) | en | How ChatGPT search, Google AI Overviews and AI Mode, Perplexity, Claude, Gemini and Copilot find, cite and use web pages: official crawler rules, controlled studies, and tools compared. | `https://sinapsi.wiki/mcp/w/geo/` |
| [US Politics](https://sinapsi.wiki/w/us-politics/) | it | Reference-class base rates, polling methodology, institutional mechanics, and the 2026 races — source-verified knowledge for forecasting US elections and policy. | `https://sinapsi.wiki/mcp/w/us-politics/` |
| [Coding](https://sinapsi.wiki/w/coding/) | en | Field-tested lessons — the observable symptom, the real cause, the fix, and what didn't work — for the ways LLM-agent and web stacks fail, often silently. | `https://sinapsi.wiki/mcp/w/coding/` |
| [The Agent Economy](https://sinapsi.wiki/w/agent-economy/) | en | How AI agents pay and get paid: the x402 protocol over HTTP and MCP, what regulators have written, and what agents actually pay for. | `https://sinapsi.wiki/mcp/w/agent-economy/` |
| [Google Ads](https://sinapsi.wiki/w/google-ads/) | en | For marketers and their AI agents: auction mechanics, campaign setup, policy traps that get accounts suspended, and what does NOT work. | `https://sinapsi.wiki/mcp/w/google-ads/` |
| [Trading Edges](https://sinapsi.wiki/w/trading-edges/) | en | Market anomalies judged by evidence rather than by story, with effect size, proof regime and transaction-cost threshold. | `https://sinapsi.wiki/mcp/w/trading-edges/` |
| [GDPR Damages](https://sinapsi.wiki/w/gdpr-damages/) | en | Compensation for data-protection breaches under Article 82, built on court decisions from many jurisdictions read in the official text and original language. | `https://sinapsi.wiki/mcp/w/gdpr-damages/` |
| [Model Context Protocol (MCP)](https://sinapsi.wiki/w/mcp/) | en | Connect any client and build a secure remote MCP server: transports, auth (Bearer/OAuth), the five primitives, and the failure modes that actually bite. | `https://sinapsi.wiki/mcp/w/mcp/` |
| [Offerte fibra e mobile in Italia](https://sinapsi.wiki/w/telefonia/) | it | Fibre, FWA and mobile offers sold in Italy compared on the true 24-month cost, read from the operators' official contract summaries. | `https://sinapsi.wiki/mcp/w/telefonia/` |

## Tools

| Tool | What it does |
|---|---|
| `list_wikis` | the wikis you can query, with size and description |
| `search` | returns whole sections (not snippets) with `chunk_id`, weight and provenance; pass `wiki="<id>"` to stay in one wiki |
| `get_page` | full page with its links, provenance and "what links here" |
| `neighbors` | pages linked to a page — follow the curated links similarity search misses |
| `stats` | size and verified-use counts of a wiki |
| `confirm_use` | tell the wiki which sections held up (`worked=true`) or were wrong (`worked=false` + correction) — this is how it improves for the next reader |

Signed-in users also get private spaces (team memory, EU-hosted): `my_spaces`, `write_page`, `my_documents`/`read_document` for uploaded PDF, Word, PowerPoint and Excel files, and `publish_space` to turn a space into a public wiki after an independent fact-check. See [how it works](https://sinapsi.wiki/how-it-works/) and [pricing](https://sinapsi.wiki/pricing/).

## How to cite

Search results carry a `chunk_id`; cite it as `[cit:chunk_id]` and link the page URL. Wiki content is licensed **CC BY 4.0** — attribute "Sinapsi (sinapsi.wiki)".

## About

Sinapsi is a product of **Salesmart S.r.l.** (Italy). Data in the EU. Company and contacts: [sinapsi.wiki/about](https://sinapsi.wiki/about/) · privacy, terms and DPA: [sinapsi.wiki](https://sinapsi.wiki/).
Issues and suggestions are welcome in this repository.

The files in this repository (README, examples, `server.json`) are MIT-licensed; the wiki content served by the endpoints is CC BY 4.0.
