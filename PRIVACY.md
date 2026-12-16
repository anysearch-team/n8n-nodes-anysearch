# Privacy notice for the AnySearch n8n node

This notice covers `@anysearch/n8n-nodes-anysearch` version `0.1.0`: general web search, vertical capability search, parallel batch search, capability discovery, and public page extraction. An n8n workflow or AI Agent chooses when to invoke the node and what inputs to provide. Queries, search filters, URLs, and returned content may contain personal or sensitive information. Only send information you are authorized to process.

## Data sent to AnySearch

The node connects over HTTPS only to `api.anysearch.com`:

| Operation                                           | Data sent                                                                                                                                        |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Search → Search**                                 | The `query`, optional `max_results`, `zone`, `language`, `format`, and optional vertical `tag` and `params` JSON object.                         |
| **Search → Batch Search**                           | Between 1 and 5 concurrent `POST /v1/search` requests, each carrying its own `query` and optional search fields.                                 |
| **Extract → Extract Content**                       | The supplied public `http://` or `https://` URL (up to 16 KiB UTF-8 request body).                                                               |
| **Capability → List All Domains / Get Sub-Domains** | Requests for public domain and capability tag definitions. These requests contain optional domain names, never user search queries or page URLs. |

If an **AnySearch API** credential with a non-blank API key is selected, the node sends it to `api.anysearch.com` as an `Authorization: Bearer <API_KEY>` header and disables automatic redirect following so credentials are never forwarded to another host. When no credential is selected or the API key is left blank, requests use AnySearch's anonymous quota. The node never sends your API key to search result sites or to the target URL selected for extraction.

AnySearch routes search requests through its data sources and fetches extraction URLs from its infrastructure. The node validates URL syntax locally and blocks embedded credentials, port `0`, `localhost` / `.local` hostnames, and non-public IPv4/IPv6/NAT64 literal addresses before sending an extraction request. DNS resolution, redirect validation, and network egress protections are enforced by the upstream AnySearch service. Do not embed secrets in search queries or URLs.

## Data returned to n8n and stored by the node

Search results, capability definitions, and extracted page `url`, `title`, and `content` are returned to the executing n8n workflow. The node itself is stateless and does not persist user queries, results, extracted text, or credentials to disk.

Diagnostic fields on errors retain only sanitized metadata (`request_id`, `http_status`, business `code`, and `error_code`). HTTP `402` error diagnostics retain only `http_status` and `request_id`, and upstream error texts that are unverified or could echo credentials are redacted before reaching n8n execution logs. Your n8n instance (Cloud or self-hosted) records workflow execution history according to your workspace settings; consult your n8n administrator or [n8n's execution data documentation](https://docs.n8n.io/executions/) for retention controls.

## Retention and requests about data

Review [AnySearch's Privacy Policy](https://www.anysearch.com/legal?type=privacy) and [Terms of Service](https://www.anysearch.com/legal?type=tos) for upstream API log retention and data handling terms. For AnySearch data inquiries or support, follow the instructions in the public privacy policy or contact `service@anysearch.com` / `support@anysearch.com`.
