# Browserless

**Author:** browserless
**Type:** tool
**Repository:** https://github.com/browserless/dify-plugin

Headless browser automation for AI agents, powered by [Browserless](https://www.browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=intro). This plugin proxies the official Browserless MCP server (`https://mcp.browserless.io/mcp`) and exposes its tools as native Dify tools.

Part of **[Browserless](https://www.browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=top-banner)**: real browsers for AI agents and automation, in our cloud or yours.

[Get a free API key](https://www.browserless.io/signup/email?plan=free&utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=cta-api-key) · [Docs](https://docs.browserless.io/ai-integrations/dify?utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=cta-docs) · [Set up](#setup)

## What you can do

- **Scrape** any web page and get markdown, HTML, screenshots, PDFs, or links
- **Search** the web and optionally scrape every result
- **Map** every URL on a website (sitemap + link discovery)
- **Crawl** a site and scrape every page
- **Export** a URL in its native content type
- **Run custom Puppeteer code** server-side and get the result back
- **Audit performance** with Lighthouse
- **Drive a stateful agent** (goto, click, type, snapshot, etc.) — full ReAct browser loop

File downloads go through `browserless_agent`: have it trigger the download, and it returns a single-use download link instead of the file contents. Fetch the link with your Browserless API token as a `Bearer` token in the `Authorization` header within 15 minutes.

## Setup

1. Get a Browserless API token by [signing up for free](https://www.browserless.io/signup/email?plan=free&utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=setup).
2. In Dify: **Tools → Browserless → Authorize**, paste the token, save.
3. Add any Browserless tool to an Agent or Workflow node.

## Tools

| Tool | Use case |
|---|---|
| `browserless_smartscraper` | Extract page content as markdown / HTML / screenshot / PDF / links |
| `browserless_search` | SearXNG-backed web/news/image search, optional inline scrape |
| `browserless_map` | Discover every URL on a site |
| `browserless_crawl` | Crawl + scrape a site up to a depth |
| `browserless_export` | Fetch a URL in its native content type (HTML, PDF, image…) |
| `browserless_function` | Run arbitrary Puppeteer JS, return a typed payload |
| `browserless_performance` | Run a Lighthouse audit |
| `browserless_agent` | Persistent multi-turn agent session (goto, click, type, snapshot, …) |

## Privacy

See [PRIVACY.md](./PRIVACY.md). Browserless privacy policy: [browserless.io/privacy](https://www.browserless.io/privacy?utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=privacy).

## Support

- Issues: https://github.com/browserless/dify-plugin/issues
- Email: support@browserless.io

## More from Browserless

- [`browserless`](https://github.com/browserless/browserless): headless browsers for Puppeteer and Playwright, in Docker or our cloud.
- [`browserless-mcp`](https://github.com/browserless/browserless-mcp): give any AI agent a real browser through the Model Context Protocol.
- [`browserless-cli`](https://github.com/browserless/browserless-cli): turn logins from your local browser into reusable cloud profiles, from your terminal.
- [`bap-py`](https://github.com/browserless/bap-py): Python client for the Browser Automation Protocol (BAP).
- Other plugins: [Claude Code](https://github.com/browserless/claude-plugin), [Cursor](https://github.com/browserless/cursor-mcp-plugin), [Gemini CLI](https://github.com/browserless/gemini-extension), [n8n](https://github.com/browserless/n8n-nodes-browserless-api).
- Framework examples: [LangChain](https://github.com/browserless/browserless-langchain), [LlamaIndex](https://github.com/browserless/browserless-llamaindex), [Agno](https://github.com/browserless/browserless-agno), [Mastra](https://github.com/browserless/mastra-cookbook).
- [All repositories](https://github.com/browserless)

[YouTube](https://www.youtube.com/@browserless) · [Blog](https://www.browserless.io/blog?utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=footer) · [Changelog](https://www.browserless.io/changelog?utm_source=github&utm_medium=referral&utm_campaign=dify-plugin&utm_content=footer) · [Status](https://status.browserless.io/) · [X](https://x.com/browserless) · [LinkedIn](https://www.linkedin.com/company/browserless)
