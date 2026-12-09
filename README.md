# ClickFile MCP Server — Russian Company & Counterparty Verification

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://modelcontextprotocol.io/)
[![Endpoint](https://img.shields.io/badge/Endpoint-clickfile.ru%2Fapi%2Fmcp-green)](https://clickfile.ru/mcp-server)
[![OpenAPI](https://img.shields.io/badge/REST%20API-OpenAPI%203.0-orange)](https://clickfile.ru/api/v1/openapi.json)

Official remote **Model Context Protocol (MCP)** server by **[ClickFile.ru](https://clickfile.ru)** for verifying Russian legal entities (ООО, ПАО, АО) and sole proprietors (ИП) by INN, OGRN, or company name directly from **Claude, ChatGPT, Cursor, VS Code, Yandex AI Studio, and GigaChat / LangChain**.

Gives AI assistants live, structured access to **20+ official Russian state registries** — EGRUL/EGRIP, 15 years of financial statements (GIR BO), tax records, FSSP enforcement proceedings, bankruptcy (EFRSB), affiliation graphs, government procurement (44-FZ/223-FZ), licenses, inspections, certificates, SRO, and trademarks.

- **Remote Endpoint (Streamable HTTP):** `https://clickfile.ru/api/mcp`
- **Free Tier (No API Key Required):** `search_companies` and `get_company_basic` work out of the box (up to 20 req/min and 200 req/day per IP).
- **Full Tier (API Key):** 20 tools total; creating your first API key on [clickfile.ru/api](https://clickfile.ru/api) includes **100 free starter requests**.

---

## Quick Setup

### Claude (Web & Desktop Connectors — Free Tier, No Key)
Open **Settings → Connectors → Add custom connector** and enter:
```text
https://clickfile.ru/api/mcp
```

### Claude Code
```bash
# With API key (all 20 tools):
claude mcp add --transport http clickfile https://clickfile.ru/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"

# Free tier (no key):
claude mcp add --transport http clickfile https://clickfile.ru/api/mcp
```

### Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "clickfile": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://clickfile.ru/api/mcp",
        "--header",
        "Authorization:${CLICKFILE_AUTH}"
      ],
      "env": {
        "CLICKFILE_AUTH": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "clickfile": {
      "url": "https://clickfile.ru/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "clickfile-key",
      "description": "ClickFile API Key",
      "password": true
    }
  ],
  "servers": {
    "clickfile": {
      "type": "http",
      "url": "https://clickfile.ru/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:clickfile-key}"
      }
    }
  }
}
```

### Yandex AI Studio (Agent Atelier)
1. Go to **Agent Atelier → MCP Servers → Create external server**.
2. Set URL: `https://clickfile.ru/api/mcp`, Transport: `Streamable HTTP`.
3. Leave auth empty for free tools, or select Access Token with header `Authorization: Bearer YOUR_API_KEY`.

### ChatGPT
Add `https://clickfile.ru/api/mcp` as a custom MCP connector without authentication to enable free company search and basic company profiles.

### Python (LangChain + GigaChat / Any LLM)
```python
import asyncio
from langchain.agents import create_agent
from langchain_gigachat import GigaChat
from langchain_mcp_adapters.client import MultiServerMCPClient


async def main():
    client = MultiServerMCPClient({
        "clickfile": {
            "transport": "streamable_http",
            "url": "https://clickfile.ru/api/mcp",
            "headers": {"Authorization": "Bearer YOUR_API_KEY"},
        }
    })
    tools = await client.get_tools()
    agent = create_agent(GigaChat(model="GigaChat-2-Max"), tools)
    result = await agent.ainvoke({"messages": "Проверь компанию с ИНН 7707083893"})
    print(result["messages"][-1].content)


asyncio.run(main())
```

---

## Available Tools (20)

All tools are read-only (`readOnlyHint: true`, `destructiveHint: false`).

| Tool | Description | Auth / Cost |
|---|---|---|
| `search_companies` | Search Russian companies and sole proprietors by INN, OGRN, or name (up to 20 results) | **Free, no key** |
| `get_company_basic` | Basic profile: status, registration date, legal address, CEO, OKVED, invalidity flags | **Free, no key** |
| `get_account` | Check API request balance, method pricing, packages, and rate limits | Key required, **0 req** |
| `get_company` | Full company profile: founders, charter capital, headcount, SME status, tax regimes, branches | 1 req |
| `get_company_finance` | Annual financial statements (GIR BO) in RUB | 2 req |
| `get_company_taxes` | Paid taxes & contributions, tax arrears, penalties, headcount by year | 1 req |
| `get_company_risks` | Risk summary: sanctions, disqualification, RNP, invalid data, mass address, tax debt, FSSP, bankruptcy (EFRSB) | 3 req |
| `get_company_enforcement` | FSSP enforcement proceedings (paginated) | 1 req |
| `get_company_connections` | Related companies: common founders, subsidiaries, reorganization chains | 3 req |
| `get_company_history` | EGRUL/EGRIP change history | 2 req |
| `get_company_contacts` | Phone numbers, emails, and websites | 3 req |
| `get_company_procurement` | Government procurement (44-FZ, 223-FZ, 615-PP) as customer or supplier | 1 req |
| `get_company_procurement_counterparties` | Counterparties in government procurement | 1 req |
| `get_company_same_address` | Other legal entities registered at the same address | 1 req |
| `get_company_licenses` | Company licenses | 1 req |
| `get_company_inspections` | State inspections and results | 1 req |
| `get_company_certificates` | Conformity certificates and declarations | 1 req |
| `get_company_registries` | Industry registries: SRO, IT accreditation, Russian software registry, industrial products, media, Bank of Russia | 1 req |
| `get_company_trademarks` | Registered trademarks | 1 req |
| `get_company_gov_support` | State support: subsidies, grants, benefits | 1 req |

---

## Example Prompts

- *"Verify INN 7712040126: is the company active, who is the CEO, and are there any invalid address flags?"*
- *"Проверь контрагента с ИНН 7707083893 перед сделкой по ст. 54.1 НК РФ: статус, риски, долги ФССП, выручка за 3 года и связанные компании."*
- *"Compare revenue, headcount, and procurement history for INN X and INN Y."*

---

## О проекте (RU)

**ClickFile** ([clickfile.ru](https://clickfile.ru)) — российский сервис проверки контрагентов (ООО и ИП) по ИНН и ОГРН. Удалённый MCP-сервер `https://clickfile.ru/api/mcp` позволяет подключать живые данные из ЕГРЮЛ/ЕГРИП, ГИР БО, ФССП, ЕФРСБ и отраслевых реестров к Claude, ChatGPT, Cursor, VS Code, Яндекс AI Studio и GigaChat.

- Документация REST API и OpenAPI: https://clickfile.ru/api
- Подробная инструкция по MCP-серверу: https://clickfile.ru/mcp-server
- Сценарии проверки контрагентов через ИИ: https://clickfile.ru/mcp-proverka-kontragentov
- Поддержка: support@clickfile.ru
