# GoBots plugins para o Claude

Plugins do Claude para lojistas do Mercado Livre que usam a GoBots.

| Plugin | O que faz |
|---|---|
| [`gobots`](plugins/gobots) | Conecta o Claude à sua conta GoBots: lojas, Product Ads, catálogo, promoções, recomendações e atendimento. |

## Instalação no Claude Code

```sh
/plugin marketplace add gobots-ai/claude-merchant-plugins
/plugin install gobots@gobots
```

## Outros clientes

O mesmo plugin (MCP GoBots + skills) também tem manifesto para outros clientes de agentes:

| Cliente | Manifesto | Instalação local |
|---|---|---|
| OpenAI Codex / ChatGPT | `plugins/gobots/.codex-plugin/plugin.json` + `.mcp.json` | `codex plugin marketplace add gobots-ai/claude-merchant-plugins` e `codex plugin add gobots@gobots` |
| Google Antigravity | `plugins/gobots/.antigravity-plugin/plugin.json` + `mcp_config.json` | `git clone https://github.com/gobots-ai/claude-merchant-plugins` e `agy plugin install ./claude-merchant-plugins/plugins/gobots` |
| Gemini CLI | `gemini-extension.json` na raiz (só o MCP, sem as skills) | `gemini extensions install https://github.com/gobots-ai/claude-merchant-plugins` |
| Cursor | `.cursor-plugin/marketplace.json` + `plugins/gobots/.cursor-plugin/plugin.json` + `mcp.json` | Cursor > Marketplace > adicionar este repositório |

Nenhuma dessas listagens foi publicada. O passo a passo de submissão de cada loja fica em `gobots-ai/open-api`, pasta `integrations/`.

O diretório da Anthropic recusa campos de outros clientes no `plugins/gobots/.mcp.json`. Por isso o bloco `extensions.com.openai`, exigido só no envio público à OpenAI, fica em `openai/.mcp.json`, que entra no ZIP no lugar do `.mcp.json` do plugin:

```sh
rm -f gobots-openai.zip
(cd plugins/gobots && zip -r ../../gobots-openai.zip . -x '.claude-plugin/*' '.antigravity-plugin/*' '.cursor-plugin/*' '.mcp.json' 'mcp.json' 'mcp_config.json' '.DS_Store')
(cd openai && zip ../gobots-openai.zip .mcp.json)
```

No Gemini CLI a extensão traz só o MCP: o Gemini CLI lê skills da pasta `skills/` na raiz do repositório, e um link simbólico para `plugins/gobots/skills` quebra na instalação e no Windows. O login é pela chave de API (configuração `GOBOTS_API_KEY`), porque o Gemini CLI só faz OAuth com registro dinâmico de clientes, que o servidor da GoBots não oferece.
