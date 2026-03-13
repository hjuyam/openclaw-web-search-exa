# openclaw-web-search-exa

A shareable OpenClaw skill bundle for **free web / code / company research** powered by **Exa** (via the Exa MCP server) and invoked through **mcporter**.

This repo contains:

- `exa-web-search-free/` — the skill folder
- `dist/exa-web-search-free.skill` — a packaged `.skill` file you can import/install

## What you get

Once installed, your OpenClaw agent can use Exa to:

- **Web search** (news, facts, current info)
- **Code search / context** (GitHub, StackOverflow-style queries)
- **Company research** (basic business intel)

No Exa API key is required for the default MCP endpoint.

## Prerequisites

- OpenClaw installed and running
- `mcporter` available on the machine running OpenClaw
- Outbound network access to `https://mcp.exa.ai/mcp`

## Install

Choose one of these options:

### Option A: Install from the packaged `.skill`

1. Download `dist/exa-web-search-free.skill`
2. Install/import it into OpenClaw (UI import if you have it), or use your usual OpenClaw skill installation flow.

> Note: OpenClaw installation commands can vary by deployment. If you’re unsure, follow your existing “install skill from file” method.

### Option B: Install from the folder

Clone this repo and install the skill directory `exa-web-search-free/` using your normal OpenClaw “install from folder” workflow.

## Quick start (mcporter)

Verify Exa is configured:

```bash
mcporter list exa
```

If it’s not listed, add it:

```bash
mcporter config add exa https://mcp.exa.ai/mcp
```

Then call tools directly:

```bash
mcporter call 'exa.web_search_exa(query: "latest AI news 2026", numResults: 5)'
mcporter call 'exa.get_code_context_exa(query: "React hooks examples", tokensNum: 3000)'
mcporter call 'exa.company_research_exa(companyName: "Anthropic", numResults: 3)'
```

## Using it inside OpenClaw

After installing the skill, just ask your agent things like:

- “Search the web for … and cite sources.”
- “Find code examples for …”
- “Do quick company research on …”

If your OpenClaw setup supports skill auto-selection, the agent should pick this skill when web/code/company research is needed.

## (Optional) Enable advanced Exa tools

Exa also exposes additional tools (domain/date filters, crawling, deep research). You can enable them by creating a separate mcporter config entry:

```bash
mcporter config add exa-full "https://mcp.exa.ai/mcp?tools=web_search_exa,web_search_advanced_exa,get_code_context_exa,deep_search_exa,crawling_exa,company_research_exa,people_search_exa,deep_researcher_start,deep_researcher_check"

mcporter call 'exa-full.deep_search_exa(query: "AI safety research")'
```

## Credits

- Exa MCP server: https://github.com/exa-labs/exa-mcp-server
- Exa docs: https://exa.ai/docs
