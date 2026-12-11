# Arquivos de Registro de Agentes

Se o produto lança um servidor MCP, um plugin para agentes de código ou uma skill de agente, alguns arquivos no repositório público dele decidem onde agentes e seus usuários vão encontrá-lo. Alguns registros listam um repositório assim que o arquivo existe; a maioria ainda exige uma etapa de reivindicação ou submissão. Adicione os arquivos primeiro e depois faça as etapas manuais do Tier 4 em `directory-list.md`.

Conferido na documentação de cada registro em 2026-11-11. Isso muda com frequência, então reverifique a documentação linkada antes de confiar em qualquer detalhe.

| Arquivo | Registro | Listagem | O que fazer |
|---|---|---|---|
| `server.json` | Official MCP Registry | Publicação manual | `mcp-publisher publish` (passos em `directory-list.md`, Tier 4A). O campo `description` deve ter de 1 a 100 caracteres; use o `summary_100` do kit de listagem. |
| `glama.json` | Glama | Reivindicação manual | Arquivo na raiz com `"$schema": "https://glama.ai/mcp/schemas/server.json"` e `"maintainers": ["your-github-username"]`. Obrigatório para repositórios de organizações; repositórios pessoais podem ser reivindicados entrando com o GitHub. Refaça a reivindicação depois de alterar o arquivo. |
| `gemini-extension.json` | Galeria de extensões da Gemini CLI | Automática | Repositório público, o arquivo na raiz do repositório (ou na raiz do arquivo de release) e o tópico do GitHub `gemini-cli-extension`. A galeria varre os repositórios com a tag todos os dias. |
| `.cursor-plugin/plugin.json` | Cursor Marketplace | Submissão + revisão | Submeta em cursor.com/marketplace/publish; todo plugin é revisado manualmente. |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code | Auto-hospedado; diretório por revisão | Fazer commit do `marketplace.json` permite que qualquer pessoa instale com `/plugin marketplace add owner/repo`. O diretório de plugins da Anthropic é uma submissão separada, com revisão. |
| `SKILL.md` | skills.sh | Automática, a partir de instalações | As skills aparecem no ranking por telemetria anônima de instalação quando as pessoas rodam `npx skills add owner/repo`. Não há etapa de submissão nem arquivo que liste você. |
| `SKILL.md` | ClawHub | Publicação manual | `clawhub skill publish <path>`. Leia antes o alerta de segurança em `directory-list.md`. |
| URL do repositório | MCP Market | Submissão + revisão | Submeta o repositório do GitHub; a fila gratuita leva semanas, e o fast track pago é mais rápido. |

## O Que o Official MCP Registry Alimenta

A documentação do registro diz que agregadores puxam da API dele, então publicar lá primeiro pode poupar submissões separadas. Confira cada um em vez de presumir:

- O **PulseMCP** diz que pega automaticamente os servidores do registro, mas o diretório estava pausado quando isto foi conferido.
- O **GitHub MCP Registry** (github.com/mcp) foi anunciado como exibindo automaticamente os servidores do registro. Confirme que o seu servidor aparece antes de pular qualquer outra etapa.

## Verificações Antes de Publicar

- Todo manifesto usa o mesmo nome de exibição, descrição e URL do kit de listagem. Os identificadores de registro são separados: o `name` do `server.json` deve ser um ID com namespace, como `io.github.yourname/your-server`, e não o nome da marca.
- As descrições cabem exatamente em cada limite. Os registros rejeitam campos acima do tamanho no momento da publicação.
- Para registros que indexam um repositório do GitHub (Glama, a galeria do Gemini, MCP Market, marketplaces de plugins), o repositório é público e tem um arquivo de licença e um README que diz o que o projeto faz e como instalar. Um servidor MCP remoto de código fechado ainda pode ser publicado no Official MCP Registry apenas com metadados do endpoint.
- As versões coincidem entre os manifestos (`package.json`, `server.json`, manifestos de plugin) para o release que você está publicando. As versões do Official MCP Registry não podem ser alteradas depois de publicadas.

## Fontes

- [Schema do server.json do Official MCP Registry](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/draft/server.schema.json) e [visão geral do registro](https://modelcontextprotocol.io/registry/about.md)
- [O que é o glama.json](https://glama.ai/blog/2025-07-08-what-is-glamajson)
- [Lançando extensões da Gemini CLI](https://geminicli.com/docs/extensions/releasing/)
- [Plugins do Cursor](https://cursor.com/docs/plugins)
- [Publicando plugins do Claude Code](https://code.claude.com/docs/en/plugins/publish.md)
- [FAQ do skills.sh](https://skills.sh/docs/faq)
- [ClawHub](https://github.com/openclaw/clawhub) e [submissão no MCP Market](https://mcpmarket.com/submit)
