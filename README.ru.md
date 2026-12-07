<p align="right">[English](./README.md) · <strong>Русский</strong></p>

<div align="center">
  <a href="https://normahub.cc">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/hero-dark.png" />
      <img src="./docs/assets/hero-light.png" alt="Norma — Единый AI API и инструменты для разработчиков" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://normahub.cc"><img src="https://img.shields.io/badge/Сайт-normahub.cc-7B48E8?style=flat-square" alt="Сайт Norma" /></a>
  <a href="https://normahub.cc/docs"><img src="https://img.shields.io/badge/API-Документация-52525B?style=flat-square" alt="Документация API" /></a>
  <a href="https://normahub.cc/models"><img src="https://img.shields.io/badge/Модели-30%2B_LLM-18181B?style=flat-square" alt="Каталог моделей" /></a>
  <a href="https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor"><img src="https://img.shields.io/badge/Marketplace-mcpsheriff%20v2-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="mcpsheriff Marketplace" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot"><img src="https://vsmarketplacebadges.dev/version-short/normahub.1c-copilot.svg" alt="1C Copilot VS Marketplace" /></a>
  <a href="https://github.com/marketplace/actions/normahub-ai-code-review"><img src="https://img.shields.io/badge/Marketplace-Code_Review-27272A?style=flat-square&logo=github" alt="GitHub Marketplace" /></a>
</p>

## Флагманские инструменты

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/normahubcc/install_scripts">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-install-dark.png" />
          <img src="./docs/assets/card-install-light.png" alt="install_scripts — Настройка 7 AI-редакторов и диагностика" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/normahubcc/normahub-vscode-extension">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-vscode-dark.png" />
          <img src="./docs/assets/card-vscode-light.png" alt="normahub-vscode-extension — Нативный BYOK-провайдер для VS Code и Cursor" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/normahubcc/mcp-server-normahub">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-mcp-dark.png" />
          <img src="./docs/assets/card-mcp-light.png" alt="mcp-server-normahub — Официальный MCP-сервер 2025-11" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/normahubcc/mcpsheriff">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/card-sheriff-dark.png" />
          <img src="./docs/assets/card-sheriff-light.png" alt="mcpsheriff — Zero-LLM аудит безопасности и дрейфа MCP-серверов" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
</table>

## Дополнительные публичные репозитории

| Репозиторий | Назначение | Статус |
| --- | --- | --- |
| [**`mcpsheriff`**](https://github.com/normahubcc/mcpsheriff) | Zero-LLM сканер безопасности MCP-серверов, IDE-конфигов, AI Skills и Hooks, OAuth 2.1 RFC 9728 (`40` правил) | Production (`v2.0.5` · [Marketplace](https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor)) |
| [**`1c-bsl-ai-copilot`**](https://github.com/normahubcc/1c-bsl-ai-copilot) | AI-ассистент и `18` локальных MCP-инструментов для 1С:Предприятие 8 (`BSL`, ИТС, СКД, CFE, YAxUnit, ТЖ, DLP) — [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot) · [Open VSX](https://open-vsx.org/extension/normahub/1c-copilot) · [Glama](https://glama.ai/mcp/servers/normahubcc/1c-bsl-ai-copilot) | Production (`v2.0.0`) |
| [**`code-review-action`**](https://github.com/normahubcc/code-review-action) | GitHub Action для автоматического AI-ревью Pull Request (`uses: normahubcc/code-review-action@v1`) | [Marketplace](https://github.com/marketplace/actions/normahub-ai-code-review) `v1` |
| [**`awesome-mcp-servers`**](https://github.com/normahubcc/awesome-mcp-servers) | Подборка и трекинг экосистемы MCP-серверов для разработчиков | Active |
| [**`fastapi-ai-enterprise-starter`**](https://github.com/normahubcc/fastapi-ai-enterprise-starter) | High-Load AI Gateway на FastAPI с SQLite RAG и семантическим кэшем | Archived |

## Архитектура подключения

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/architecture-dark.png" />
    <img src="./docs/assets/architecture-light.png" alt="Архитектура подключения инструментов Norma" width="100%" />
  </picture>
</div>

## Быстрый старт за 30 секунд

Унифицированный установщик настраивает `Claude Code`, `Codex CLI`, `OpenCode`, `Continue`, `Roo Code`, `Cline` и `Cursor` с проверкой прав `0600` и без запуска без подтверждения:

```sh
curl -fsSL https://raw.githubusercontent.com/normahubcc/install_scripts/master/install.sh -o install.sh
sh install.sh --tool claude --dry-run
```

> [!TIP]
> Не храните ключ API в открытом виде в коде или репозитории. Выпустите ключ в [личном кабинете](https://normahub.cc/dashboard) и передавайте его через переменную среды `NORMAHUB_API_KEY`.

**Python (`openai` SDK, без VPN):**

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.normahub.cc/v1",
    api_key=os.environ["NORMAHUB_API_KEY"],
)

response = client.chat.completions.create(
    model="deepseek-v4.1-flash-1017",
    messages=[{"role": "user", "content": "Привет!"}],
)
print(response.choices[0].message.content)
```

<details>
<summary>TypeScript / Node.js и безопасный cURL</summary>

```ts
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.normahub.cc/v1",
  apiKey: process.env.NORMAHUB_API_KEY,
});

const completion = await client.chat.completions.create({
  model: "deepseek-v4.1-flash-1017",
  messages: [{ role: "user", content: "Привет!" }],
});
console.log(completion.choices[0]?.message?.content);
```

```sh
# Передача токена через stdin, чтобы ключ не попал в ps/argv
printf 'header = "Authorization: Bearer %s"\n' "$NORMAHUB_API_KEY" | \
  curl --config - https://api.normahub.cc/v1/models
```

</details>

---

<p align="center">
  <a href="https://normahub.cc">normahub.cc</a> ·
  <a href="https://normahub.cc/docs">Документация API</a> ·
  <a href="https://normahub.cc/models">Каталог моделей</a> ·
  <a href="https://github.com/normahubcc/.github/blob/main/SECURITY.md">Безопасность</a> ·
  <a href="https://github.com/normahubcc/.github/blob/main/CONTRIBUTING.md">Участие</a> ·
  <a href="mailto:manager@normahub.cc">Поддержка</a>
</p>
