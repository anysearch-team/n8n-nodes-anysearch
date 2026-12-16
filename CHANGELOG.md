# Changelog

All notable changes to `@anysearch/n8n-nodes-anysearch` are documented in this file.

## 0.1.0 (2026-12-16)

- Initial official release under `@anysearch/n8n-nodes-anysearch` (`anysearch-team/n8n-nodes-anysearch`).
- Unified AnySearch node (`usableAsTool: true`) supporting general web search, dynamic vertical capability discovery (`GET /v1/domains`, `GET /v1/sub-domains`), vertical tag search (`POST /v1/search`), 1–5 parallel Batch Search, and public URL content extraction (`POST /v1/extract`).
- Optional `AnySearch API` credential supporting both anonymous quota access and `Bearer` authentication with non-quota connectivity checks (`GET /v1/domains`).
- Safe error mapping and diagnostic retention (`request_id`, `http_status`, `code`, `error_code`) with HTTP 402 credential redaction and SSRF non-public host guards.
- Added privacy notice (`PRIVACY.md`) and ready-to-import workflow templates (`examples/`).
