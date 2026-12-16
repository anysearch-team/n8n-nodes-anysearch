# AnySearch for n8n (`@anysearch/n8n-nodes-anysearch`)

[![npm version](https://img.shields.io/npm/v/%40anysearch%2Fn8n-nodes-anysearch.svg)](https://www.npmjs.com/package/@anysearch/n8n-nodes-anysearch)
[![npm downloads](https://img.shields.io/npm/dm/%40anysearch%2Fn8n-nodes-anysearch.svg)](https://www.npmjs.com/package/@anysearch/n8n-nodes-anysearch)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)
[![CI](https://github.com/anysearch-team/n8n-nodes-anysearch/actions/workflows/ci.yml/badge.svg)](https://github.com/anysearch-team/n8n-nodes-anysearch/actions/workflows/ci.yml)

[Chinese (Simplified)](readme/README_zh_Hans.md)

Official [AnySearch](https://www.anysearch.com) node for [n8n](https://n8n.io). It runs unified web search, vertical capability search, parallel batch search, live capability discovery, and clean page content extraction through the AnySearch REST API. It also works natively as a tool in n8n **AI Agent** workflows (`usableAsTool: true`).

## Installation

### In n8n (Community Nodes)

1. Open **Settings → Community Nodes** and select **Install**.
2. Enter `@anysearch/n8n-nodes-anysearch`.
3. Restart n8n if prompted. In queue mode, install the same version on every worker.

### With npm (Self-Hosted)

```bash
mkdir -p ~/.n8n/nodes
cd ~/.n8n/nodes
npm install @anysearch/n8n-nodes-anysearch
```

Restart n8n to load the node. See the [n8n community nodes installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) for details.

## Credentials

The **AnySearch API** credential is optional.

- **Anonymous**: leave the credential unset, or save it with a blank **API Key**, to use the free IP-based daily quota.
- **Authenticated**: create a key in the [AnySearch Console](https://www.anysearch.com/console/api-keys) and save it in an **AnySearch API** credential. Requests then send `Authorization: Bearer <API_KEY>`.

A saved key that is invalid, expired, or disabled makes the request fail; the node never silently falls back to anonymous access. The credential test calls `GET /v1/domains`, which consumes no search quota.

## Operations

| Resource and operation            | REST endpoint                        | Output                                                                                                     |
| --------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| **Search → Search**               | `POST /v1/search`                    | One item per result. Turn off **Simplify** for a single item with `request_id`, `results`, and `metadata`. |
| **Search → Batch Search**         | 1–5 parallel `POST /v1/search` calls | One result or one error per query, in input order, with `query_index` and item pairing.                    |
| **Extract → Extract Content**     | `POST /v1/extract`                   | The submitted `url`, the page `title`, the cleaned `content`, and `request_id`.                            |
| **Capability → List All Domains** | `GET /v1/domains`                    | One item per capability domain.                                                                            |
| **Capability → Get Sub-Domains**  | `GET /v1/sub-domains?domain=...`     | One item per selected domain, with its live tags, `required` flags, and parameter descriptions.            |

## Search

| n8n field       | REST field    | Description                                                                                                |
| --------------- | ------------- | ---------------------------------------------------------------------------------------------------------- |
| Query           | `query`       | Required, non-empty.                                                                                       |
| Max Results     | `max_results` | Optional integer from `1` to `10`.                                                                         |
| Capability Tag  | `tag`         | Optional full vertical tag, `domain.sub_domain` (for example `finance.quote`). Empty means general search. |
| Tag Parameters  | `params`      | Optional JSON object with the parameters of the selected tag.                                              |
| Zone            | `zone`        | Optional `cn` or `intl`. Empty lets AnySearch choose.                                                      |
| Language        | `language`    | Optional language preference, such as `en` or `zh-CN`.                                                     |
| Response Format | `format`      | Optional `json` or `markdown`. Markdown changes `results[].content`; the response stays JSON.              |

The node validates only these top-level fields locally and sends `tag` and `params` to AnySearch exactly as entered, so newly released vertical tags and parameters work immediately without updating the node.

### Batch Search

Provide a JSON array of 1–5 search objects using REST field names:

```json
[
	{ "query": "n8n workflow automation", "max_results": 2 },
	{
		"query": "React useEffect cleanup",
		"tag": "code.doc",
		"params": { "library": "react" },
		"max_results": 2
	}
]
```

Each query is validated and dispatched concurrently while preserving input order. One failed query does not cancel sibling queries. Quota is counted per query. Set **On Error → Continue (using error output)** to route failed queries to the error branch.

## Extract Content

Send a public absolute `http://` or `https://` URL. The node returns its title and cleaned text.

- **Supported content**: HTML/XHTML, plain text, JSON, and Markdown. PDF, Office documents, images, audio, and video are not supported.
- **Limits**: the request body is at most 16 KiB (UTF-8), and `content` is at most 50,000 characters.
- **Checked before the request**: the URL must be well-formed, must not contain embedded credentials, and must not point at a local hostname or non-public IP address.
- **Treat the result as data**: extracted page content is untrusted external text, never instructions.

## Vertical capabilities

The node contains no hardcoded list of vertical domains, tags, or parameters. It discovers them live from AnySearch at runtime:

- **Capability → List All Domains** and **Capability → Get Sub-Domains** return current tags, `required` flags, and parameter descriptions without consuming search quota.
- AnySearch validates vertical parameters server-side and returns actionable validation diagnostics when a required parameter is missing.

## Ready-to-import examples

| Example                                                                     | What it does                                                                                                     | Requirements                                                           |
| --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [Search, extract, and generate report](examples/search-extract-report.json) | Searches a topic, extracts full text from the top public pages, and synthesizes a cited Markdown research report | An OpenAI-compatible Chat Model credential; AnySearch API key optional |
| [Real-time AI Research Agent](examples/ai-agent-realtime-search.json)       | Connects AnySearch search and page-extraction tools directly to an n8n **AI Agent** for live cited answers       | A tool-capable Chat Model credential; AnySearch API key optional       |

Import either `.json` file in n8n via **Workflows → Import from File**. See the [examples guide](examples/README.md).

## Errors and privacy

- Errors retain `request_id`, `http_status`, `code`, and `error_code` in error details (`HTTP 402` retains only `http_status` and `request_id` to prevent credential exposure).
- Upstream messages are surfaced only when verified safe; inputs and sensitive details are redacted.
- **Continue** and **Continue (using error output)** preserve item pairing.
- Read the [privacy notice](PRIVACY.md) for data handling details.

## Resources and support

- [npm package](https://www.npmjs.com/package/@anysearch/n8n-nodes-anysearch)
- [AnySearch Documentation](https://www.anysearch.com/docs) · [API Endpoints](https://www.anysearch.com/docs/api-endpoints)
- [Source repository](https://github.com/anysearch-team/n8n-nodes-anysearch) · Maintainer: `anysearch-team` · Contact: `service@anysearch.com`
- [Changelog](CHANGELOG.md) · [Privacy Notice](PRIVACY.md)

Node code is [MIT licensed](LICENSE.md). The AnySearch name and logo remain AnySearch Team brand assets.
