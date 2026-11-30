# Abelfeed

[![PyPI Packages](https://img.shields.io/badge/PyPI-4%20packages-3775A9?logo=pypi&logoColor=white)](https://pypi.org/user/abelfeed/)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-4%20servers-0F766E)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.abelfeed)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/abelfeed/coinglass-derivatives-api/blob/main/LICENSE)

Open-source Python SDKs, CLIs, and Model Context Protocol (MCP) connectors for structured crypto derivatives, US government procurement, affiliate marketplace, and tech job data.

All client repositories are MIT-licensed, verified with automated `pytest` CI workflows, and released to PyPI via GitHub Actions OIDC Trusted Publishing.

## Packages & MCP Servers

| Repository | Domain | PyPI | MCP Registry |
| --- | --- | --- | --- |
| [coinglass-derivatives-api](https://github.com/abelfeed/coinglass-derivatives-api) | Crypto derivatives & Bitcoin ETFs | [`abelfeed-coinglass`](https://pypi.org/project/abelfeed-coinglass/) | `io.github.abelfeed/coinglass-derivatives` |
| [bidnetdirect-solicitations-api](https://github.com/abelfeed/bidnetdirect-solicitations-api) | US government RFPs & solicitations | [`abelfeed-bidnetdirect`](https://pypi.org/project/abelfeed-bidnetdirect/) | `io.github.abelfeed/bidnetdirect-solicitations` |
| [clickbank-marketplace-api](https://github.com/abelfeed/clickbank-marketplace-api) | ClickBank affiliate offers & EPC | [`abelfeed-clickbank`](https://pypi.org/project/abelfeed-clickbank/) | `io.github.abelfeed/clickbank-marketplace` |
| [jobright-jobs-api](https://github.com/abelfeed/jobright-jobs-api) | US & remote tech jobs (H1B, salary) | [`abelfeed-jobright`](https://pypi.org/project/abelfeed-jobright/) | `io.github.abelfeed/jobright-jobs` |

## Quickstart

Install any client package from PyPI:

```bash
pip install abelfeed-coinglass
export APIFY_TOKEN="your_token"
coinglass-fetch --dataset funding_rates --max-results 25
```

Or connect any tool directly from Claude Desktop, Cursor, or VS Code using Apify's hosted MCP endpoint:

```json
{
  "mcpServers": {
    "abelfeed-coinglass": {
      "url": "https://mcp.apify.com/?tools=abelfeed/coinglass-derivatives-fast-api",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Engineering Practices

- **Tested open-source clients**: Unit test suites (`pytest`) and wheel/sdist build checks run on Python 3.10 and 3.12 on every push.
- **Verifiable releases**: PyPI packages are published exclusively via GitHub Actions OIDC Trusted Publishing.
- **Strict public-data scope**: Extractors operate on public market, procurement, and listing data only (zero personal PII).

[Apify Store](https://apify.com/abelfeed) · [PyPI Profile](https://pypi.org/user/abelfeed/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.abelfeed)
