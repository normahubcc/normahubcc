<p align="right"><strong>English</strong> · <a href="./README.ru.md">Русский</a></p>

<div align="center">
  <a href="https://github.com/normahubcc/mcpsheriff">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/hero-en-dark.png" />
      <img src="./docs/assets/hero-en-light.png" alt="Norma Open Source — AI Agent Security & MCP Tooling" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://pypi.org/project/mcpsheriff/"><img src="https://img.shields.io/pypi/v/mcpsheriff?style=flat-square&logo=pypi&logoColor=white&color=3B82F6" alt="mcpsheriff on PyPI" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.normahubcc/mcpsheriff"><img src="https://img.shields.io/badge/MCP_Registry-io.github.normahubcc%2Fmcpsheriff-10B981?style=flat-square" alt="Official MCP Registry" /></a>
  <a href="https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor"><img src="https://img.shields.io/badge/GitHub%20Marketplace-mcpsheriff%20v2-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="mcpsheriff on GitHub Marketplace" /></a>
  <a href="https://normahubcc.github.io/mcpsheriff/"><img src="https://img.shields.io/badge/Live_Audit_Hub-117_Servers-0F172A?style=flat-square" alt="Live 117-Server Audit Hub" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot"><img src="https://vsmarketplacebadges.dev/version-short/normahub.1c-copilot.svg" alt="1C Copilot VS Marketplace" /></a>
  <a href="https://github.com/normahubcc/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT Open Source" /></a>
</p>

## Flagship Open-Source Tools

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/normahubcc/mcpsheriff">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-sheriff-en-dark.png" />
          <img src="./docs/assets/card-sheriff-en-light.png" alt="mcpsheriff — Zero-LLM security auditor for MCP servers, IDE configs, skills, hooks & OAuth 2.1" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/normahubcc/mcp-server-normahub">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-mcp-en-dark.png" />
          <img src="./docs/assets/card-mcp-en-light.png" alt="mcp-server-normahub — Official MCP 2025-11 Server" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/normahubcc/normahub-vscode-extension">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-vscode-en-dark.png" />
          <img src="./docs/assets/card-vscode-en-light.png" alt="normahub-vscode-extension — Native VS Code & Cursor Language Model Provider (BYOK)" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/normahubcc/install_scripts">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-install-en-dark.png" />
          <img src="./docs/assets/card-install-en-light.png" alt="install_scripts — Zero-dependency installers & 0600 permission doctor for 7 AI CLIs" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
</table>

## Quick Start — Offline MCP & Skills Audit (`mcpsheriff`)

Audit local IDE MCP configs (`.mcp.json`, `claude_desktop_config.json`, `.cursor/mcp.json`), AI skills (`SKILL.md`, `.cursor/rules`), and lifecycle hooks (`.claude/settings.json`) in one offline command (`0` LLM calls, `0` code executed):

```bash
uvx mcpsheriff scan --compliance owasp-mcp
```

- **Interactive 117-Server Conformance Hub & PDF Whitepaper:** [normahubcc.github.io/mcpsheriff](https://normahubcc.github.io/mcpsheriff/)
- **Verified Packages:** `uvx mcpsheriff` · `brew install normahubcc/tap/mcpsheriff` · `ghcr.io/normahubcc/mcpsheriff:2.0.5` · `uses: normahubcc/mcpsheriff@v2` ([GitHub Marketplace](https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor)) · Official MCP Registry (`io.github.normahubcc/mcpsheriff`)

## Public Repositories

| Repository | Purpose | Status |
| :--- | :--- | :--- |
| [**`mcpsheriff`**](https://github.com/normahubcc/mcpsheriff) | Zero-LLM offline security auditor for MCP servers, AI skills, IDE configs, hooks & OAuth 2.1 RFC 9728 (`40` rules) | Production (`v2.0.5` · [Marketplace](https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor)) |
| [**`mcp-server-normahub`**](https://github.com/normahubcc/mcp-server-normahub) | Reference MCP (`2025-11`) server over stdio and Streamable HTTP (`100/100 A+` in `mcpsheriff` CI) | Active (`npm` / `GHCR`) |
| [**`normahub-vscode-extension`**](https://github.com/normahubcc/normahub-vscode-extension) | Native VS Code & Cursor Language Model Provider (BYOK) using OS `SecretStorage` | Active |
| [**`install_scripts`**](https://github.com/normahubcc/install_scripts) | POSIX `sh` & PowerShell installers + read-only doctor (`0600` checks) for 7 AI coding CLIs | Active |
| [**`code-review-action`**](https://github.com/normahubcc/code-review-action) | Automated PR code review GitHub Action (`uses: normahubcc/code-review-action@v1`) | [Marketplace](https://github.com/marketplace/actions/normahub-ai-code-review) `v1` |
| [**`1c-bsl-ai-copilot`**](https://github.com/normahubcc/1c-bsl-ai-copilot) | 1C:Enterprise 8 (`BSL`, `EDT`, OneScript) AI Copilot & `18` offline MCP tools (`ITS`, `SKD`, `CFE`, `YAxUnit`, `TechLog`, `DLP`) — [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot) · [Open VSX](https://open-vsx.org/extension/normahub/1c-copilot) · [Glama](https://glama.ai/mcp/servers/normahubcc/1c-bsl-ai-copilot) | Production (`v2.0.0`) |
| [**`homebrew-tap`**](https://github.com/normahubcc/homebrew-tap) | Official Homebrew formulae backed by `SHA256SUMS` & SLSA release assets | Active |
| [**`fastapi-ai-enterprise-starter`**](https://github.com/normahubcc/fastapi-ai-enterprise-starter) | Reference FastAPI AI gateway template | Archived |

---

<p align="center">
  <a href="https://normahubcc.github.io/mcpsheriff/">Live MCP Audit Hub</a> ·
  <a href="https://github.com/normahubcc/.github/blob/main/SECURITY.md">Security Policy</a> ·
  <a href="https://github.com/normahubcc/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="./README.ru.md">Русская версия</a>
</p>
