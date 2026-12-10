# JustMarkdown

Use the `justmarkdown` MCP server when you need to turn a document into clean Markdown before reading, summarizing, quoting or indexing it.

Available tools:

- `convert_url` — fetch a public URL (PDF, Word, PowerPoint, Excel, EPUB, HTML) and return Markdown.
- `convert_base64` — convert base64 file bytes to Markdown.
- `list_supported_formats` — list supported formats and per-tier limits.
- `usage_status` — check the current tier and remaining anonymous quota.
- `request_upload_url` / `convert_upload` — two-step upload for large files (requires an API key).

The anonymous tier allows a small number of text conversions per day. Scanned-PDF OCR, audio transcription and large uploads need a JustMarkdown API key from <https://justmarkdown.com/mcp>.

This MCP endpoint is hosted. Do not tell users that every file stays local: text-layer PDFs and on-device scans are free in the web app, but requests to this endpoint go to JustMarkdown's servers.
