# Features

PureStrata's user-visible capabilities, one page each. Each capability starts with an ingest adapter that reads a source document and emits typed records, and every record carries provenance back to the file and position it came from. From that corpus, the same records serve search, LLM tools, an MCP server, the CLI, and fine-tuning exports.

## Pages

| Page | What it covers |
| --- | --- |
| [Manual ingestion](Feature-manual-ingestion) | Markdown and PDF manuals parsed into four record kinds (`manual_section`, `procedure`, `safety_notice`, `part_record`) |
| [CAD ingestion](Feature-CAD-Ingestion) | ASCII DXF and STEP (ISO 10303-21) drawings plus the shared geometry helpers, with per-format sub-pages for [DXF](Feature-CAD-Ingestion-dxf) and [STEP](Feature-CAD-Ingestion-step) |
| [Failure knowledge](Feature-failure-knowledge) | CSV and JSONL failure logs ingested as `failure_case` records through flexible English/Japanese column aliases |
| [Full-text search](Feature-full-text-search) | Dependency-free Okapi BM25 over records, with Latin word tokens and CJK character bigrams |
| [LLM tools](Feature-llm-tools) | The ten tools and the single `ToolExecutor` that implements all of them |
| [MCP server](Feature-mcp-server) | stdio MCP integration so Claude Desktop and other MCP clients can query a corpus |
| [CLI](Feature-cli) | The `purestrata` commands: ingest, search, inspect, tools, export, call, serve |
| [Fine-tune exports](Feature-fine-tune-exports) | chat, tool_trace, and CoT training datasets built from the same corpus |

## What every capability shares

Four properties hold across all of the pages above, because they come from the shared primitives rather than from individual features:

| Property | Where it comes from |
| --- | --- |
| Provenance on every record | `Chunk.provenance` in `src/purestrata/types.py`; see [Records and provenance](Primitive-records-and-provenance) |
| Plain-file storage | A directory of `*.strata.jsonl`; see [Corpus](Primitive-corpus) |
| One corpus per working set | `Corpus.load` over a directory, so ingestion and querying are decoupled |
| Zero required dependencies | Standard library only; `pypdf` and `mcp` are optional extras (see [Dependencies](Reference-dependencies)) |

The consequence is that adding a source format, a tool, or an output shape does not touch the other capabilities. The corpus is the only shared contract.

## How the pages relate

Ingestion is the entry point: [Manual ingestion](Feature-manual-ingestion), [CAD ingestion](Feature-CAD-Ingestion), and [Failure knowledge](Feature-failure-knowledge) each produce records through the shared data model. Records are stored as `*.strata.jsonl` files and loaded into memory.

[Full-text search](Feature-full-text-search) ranks records for a query. [LLM tools](Feature-llm-tools) wrap search and record access as ten callable tools behind one executor. [MCP server](Feature-mcp-server), the [CLI](Feature-cli), and the Python API all call that same executor, so an integration cannot behave differently from the others. [Fine-tune exports](Feature-fine-tune-exports) read the identical corpus, which is what keeps retrieval and training data consistent.

## Record kinds produced

Each ingestion capability emits a subset of the six record kinds defined in `src/purestrata/types.py`. A corpus directory mixes them freely, and tools filter on kind at query time.

| Capability | Kinds produced |
| --- | --- |
| [Manual ingestion](Feature-manual-ingestion) | `manual_section`, `procedure`, `safety_notice`, `part_record` |
| [CAD ingestion](Feature-CAD-Ingestion) | `drawing` |
| [Failure knowledge](Feature-failure-knowledge) | `failure_case` |
| Search, tools, exports | Consume all kinds; produce none |

## Common workflow

1. Ingest source documents with the CLI (`purestrata ingest-manual`, `ingest-dxf`, `ingest-step`, `ingest-failures`), writing `*.strata.jsonl` into a corpus directory.
2. Inspect the result with `purestrata inspect --corpus <dir>` to confirm counts per kind and per document.
3. Query it locally with `purestrata search`, or serve it to a model with `purestrata serve` for MCP clients.
4. Optionally export training data with `purestrata export` from the same directory.

Steps 1 through 4 are independent after ingestion: the corpus files are the handoff point, so no step needs the process that produced them to still be running.

## Choosing where to start

- Getting documents in: read [Manual ingestion](Feature-manual-ingestion) first, then the format page that matches your files.
- Looking something up by hand: [Full-text search](Feature-full-text-search) and the `search` command in the [CLI](Feature-cli).
- Wiring an assistant to a corpus: [MCP server](Feature-mcp-server) for hosted clients, [LLM tools](Feature-llm-tools) for direct tool calling.
- Building a training set: [Fine-tune exports](Feature-fine-tune-exports).

## Related wiki sections

- [Architecture](Overview-architecture) for the internal wiring behind these pages.
- [Glossary](Overview-glossary) for terminology used across them.
- [Primitives](Primitives) for the objects every capability shares.
- [Reference](Reference) for CLI flags, the record format, and dependencies.
- [Background](Background) for the design trade-offs behind the zero-dependency core.
