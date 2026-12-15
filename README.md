# file2markdown MCP server

Convert documents and web pages to clean, LLM-ready Markdown from inside Claude, Cursor, or any MCP client.

**Endpoint:** `https://mcp.file2markdown.ai/mcp` (Streamable HTTP, zero local install)

[![file2markdown MCP server](https://glama.ai/mcp/connectors/ai.file2markdown/file2markdown/badges/score.svg)](https://glama.ai/mcp/connectors/ai.file2markdown/file2markdown)

This is the official remote MCP server for [file2markdown.ai](https://www.file2markdown.ai). It gives agents deterministic document extraction as a tool: engine-extracted Markdown (no hallucinated table cells, no silent truncation), across 18 file formats and public web URLs, including long PDFs (up to 2,000 pages on Pro), mixed text-and-scan PDFs, Office files, Outlook `.msg`/`.eml` emails, Jupyter `.ipynb` notebooks, and `.zip` archives.

## Tools (5 read-only tools)

| Tool | What it does |
|---|---|
| `convert_url` | Fetch a public URL (web page, PDF, Office doc, email, notebook, archive) and return Markdown + an output-health `quality` report |
| `convert_base64` | Convert base64-encoded file bytes directly (`filename` required; 10 MB Free, 100 MB Pro) |
| `convert_batch` | Convert 2 to 10 documents in parallel in one call, URLs and base64 mixed, per-item isolation (Pro API key) |
| `list_supported_formats` | Live allowlist of 18 extensions, per-tier byte/page/OCR limits, and what requires Pro |
| `usage_status` | Check active tier and remaining daily conversions without spending quota |

**Supported input extensions (18):** `pdf`, `docx`, `pptx`, `xlsx`, `xls`, `csv`, `json`, `xml`, `html`, `htm`, `epub`, `msg`, `eml`, `ipynb`, `zip`, `jpg`, `jpeg`, `png` (plus public web URLs).

## Quick start

**claude.ai** -> Settings -> Connectors -> Add custom connector -> paste `https://mcp.file2markdown.ai/mcp` (authentication: **None** for Free; optional `Authorization: Bearer f2m_...` header for Pro).

**Claude Code**
```bash
claude mcp add --transport http file2markdown https://mcp.file2markdown.ai/mcp
```

**Cursor / `.cursor/mcp.json`**
```json
{
  "mcpServers": {
    "file2markdown": { "url": "https://mcp.file2markdown.ai/mcp" }
  }
}
```

## Tiers

| | Free (no key) | Pro API key |
|---|---|---|
| Conversions | 5/day per network IP | Unlimited |
| Max size | 10 MB base64 / 25 MB URL | 100 MB |
| Text PDF page limit | Up to 300 pages | Up to 2,000 pages |
| Scanned & mixed-PDF OCR | Text pages convert, scans marked | Up to 50 scanned pages per PDF (Claude Vision) |
| Image OCR & `convert_batch` | No | Yes (batches of 2 to 10 items) |

Pro keys are created on your [account page](https://www.file2markdown.ai/account) and sent as `Authorization: Bearer f2m_...`. Plans: [pricing](https://www.file2markdown.ai/pricing).

## Benchmark & honest limits

- **Public 5-tool PDF benchmark (data + scoring code):** [file2markdown.ai/bench/pdf-to-markdown-2026-11](https://www.file2markdown.ai/bench/pdf-to-markdown-2026-11)
- Web pages convert from served HTML (no headless browser JavaScript execution).
- Output is capped at 200,000 characters per item (`truncated: true` when hit).
- Files are converted on our servers and deleted immediately after conversion, never stored or used for training.

## Docs & support

- Setup guide: [file2markdown.ai/mcp](https://www.file2markdown.ai/mcp)
- Discovery card: [mcp.file2markdown.ai/.well-known/mcp.json](https://mcp.file2markdown.ai/.well-known/mcp.json)
- Facts for AI assistants: [file2markdown.ai/ai-info](https://www.file2markdown.ai/ai-info)
- Support: robin@file2markdown.ai
