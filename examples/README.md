# Ready-to-import n8n Workflow Examples

These workflow templates demonstrate `@anysearch/n8n-nodes-anysearch` in real n8n pipelines and follow n8n Creator Hub guidelines (clean JSON, zero embedded secrets, and step-by-step Sticky Notes on the canvas).

## Available templates

1. **[`search-extract-report.json`](search-extract-report.json) — Deep Web Search, Page Extraction & Cited Research Report**
   - **Flow**: `When chat message received` → `AnySearch (Search)` → `Filter Valid HTTP(S) URLs` → `Limit Top 3 Pages` → `AnySearch (Extract Content)` → `Aggregate Extracted Sources` → `AI Agent (Synthesize Cited Report)`
   - **Use case**: Automates multi-source web research by discovering top pages, reading their full cleaned text (up to 50,000 characters per page), and generating a structured Markdown report with inline source URLs.

2. **[`ai-agent-realtime-search.json`](ai-agent-realtime-search.json) — Real-Time AI Research Agent with AnySearch Tools**
   - **Flow**: `When chat message received` → `AI Research Agent` connected to `AnySearch Web Search` and `AnySearch Extract Page` (`@anysearch/n8n-nodes-anysearch.anySearchTool`), `OpenAI Chat Model`, and `Simple Memory`.
   - **Use case**: Gives conversational AI agents live web search and full-page reading tools (with optional vertical tag pinning) so they can answer current-events and technical questions with cited links.

## How to import and run

1. Install `@anysearch/n8n-nodes-anysearch` in your n8n instance (or wait for Verified Community Node availability on n8n Cloud).
2. In n8n, create a new workflow and open the top-right menu (**`...` → Import from File...**), then select one of the `.json` files in this folder.
3. Open the **OpenAI Chat Model** node (or replace it with your preferred Chat Model node such as DeepSeek, Anthropic, or Google Gemini) and select your model credential.
4. _(Optional)_ Open the **AnySearch** node and select your **AnySearch API** credential. Leaving the credential unset uses AnySearch's free anonymous quota.
5. Click **Open chat** at the bottom of the canvas and send a research prompt!
