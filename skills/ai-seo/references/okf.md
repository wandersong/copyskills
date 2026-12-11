# Open Knowledge Format (OKF)

A especificação v0.1 do Google, em markdown, para representar o conteúdo de um site como um pacote legível por agentes. Apresentada no [blog do Google Cloud](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) em 12/06/2026 e entregue dentro do Knowledge Catalog.

## Conteúdo
- [O que é](#o-que-é)
- [Enquadramento honesto](#enquadramento-honesto)
- [O que faz pela busca por IA hoje](#o-que-faz-pela-busca-por-ia-hoje)
- [Onde o OKF se encaixa na pilha legível por agentes](#onde-o-okf-se-encaixa-na-pilha-legível-por-agentes)
- [Como entregar um](#como-entregar-um)
- [Hospedagem e descoberta](#hospedagem-e-descoberta)
- [Quando pular](#quando-pular)
- [O que observar](#o-que-observar)

## O que é

O OKF é um diretório de arquivos markdown interligados. Cada arquivo tem:

- Um bloco de frontmatter YAML (`type` obrigatório; `title`, `description`, `resource`, `tags`, `timestamp` recomendados)
- Um corpo em markdown padrão
- Links markdown padrão para outros arquivos do pacote (que a especificação trata como relações entre conceitos)

Um `index.md` opcional lista os arquivos para divulgação progressiva. O pacote pode ser distribuído como um repositório git (recomendado), um tarball/zip ou um subdiretório de um repositório maior.

A [especificação completa](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/HEAD/okf/SPEC.md) cabe em uma página. O repositório fica sob `GoogleCloudPlatform` (o aviso "não é um produto oficial do Google" é o texto padrão de código aberto do Google, não uma negação: aparece na maioria dos repositórios open source do Google, inclusive no principal de exemplos de IA).

### Um arquivo de conceito mínimo

```markdown
---
type: Article
title: Como conectar o servidor MCP da Ahrefs ao Manus
description: Os servidores MCP oficiais, por que não conectaram e a correção.
resource: https://yoursite.com/blog/ahrefs-mcp-manus/
tags: [mcp, ahrefs]
---

# Como conectar o servidor MCP da Ahrefs ao Manus

O corpo do post, em markdown limpo.
```

Adicione um `index.md` que liste todos os arquivos para que um agente veja o formato do pacote antes de abrir cada arquivo, e esse é o formato inteiro.

## Enquadramento honesto

**O Google criou o OKF para times de dados compartilharem metadados de catálogo**: tabelas do BigQuery, endpoints de API, métricas, playbooks. A maioria dos exemplos da especificação são artefatos de times de dados, não posts de blog. O enquadramento do post do blog do Google: "melhorar o compartilhamento de dados" e "documentação padronizada" para a colaboração entre times.

Apontar o OKF para um site de marketing é um **reaproveitamento esperto** popularizado por [Suganthan Mohanadasan](https://suganthan.com/blog/open-knowledge-format/). É um caso de uso legítimo do formato, mas não o principal do Google. Enquadre-o com precisão ao explicá-lo a fundadores ou times de marketing.

## O que faz pela busca por IA hoje

Nada imediato. Nada rastreia a web atrás de pacotes OKF ainda: a especificação tem semanas, nenhum mecanismo de IA anunciou integração e o Knowledge Catalog só ingere pacotes dos times de dados de clientes enterprise pagantes.

Trate o OKF como um **registro na camada de protocolo**: o mesmo tipo de aposta que foi a adoção antecipada do `schema.org` há uma década. O schema levou boa parte de dez anos para render; quem o entregou cedo continua feliz por isso.

Um benefício secundário que rende hoje de qualquer forma: **gerar o pacote é, por si só, uma auditoria de links internos**. A ferramenta do Suganthan desenha cada página como um nó e cada link interno como uma aresta, então ilhas e páginas órfãs ficam óbvias de relance.

## Onde o OKF se encaixa na pilha legível por agentes

| Camada | Finalidade |
|---|---|
| `sitemap.xml` | Diz a um crawler quais URLs existem |
| `robots.txt` (com regras para bots de IA) | Permite ou bloqueia crawlers de IA |
| `llms.txt` | Aponta um agente para as poucas páginas que você mais quer que sejam lidas |
| `/pricing.md` | Preços estruturados para comparações de agentes-compradores |
| **Pacote `/okf/`** | Entrega o próprio conteúdo como conceitos interligados |
| Schema markup | Dados estruturados por página (Article, FAQPage, Product etc.) |

Elas se somam em vez de competir. O `llms.txt` é uma placa de sinalização; o OKF é a biblioteca.

## Como entregar um

Três opções, ordenadas pelo esforço que exigem:

### 1. A ferramenta web gratuita do Suganthan (recomendada para a maioria dos sites)

[suganthan.com/okf-generator](https://suganthan.com/okf-generator/): cole uma URL ou sitemap, ela rastreia até 100 páginas e devolve um pacote para download. Também desenha o grafo de páginas resultante, para você achar páginas desconectadas antes de publicar.

### 2. Plugin de WordPress (aguardando aprovação no wp.org)

O plugin do Suganthan (gratuito, GPL, aguardando aprovação no wp.org no momento da escrita) instala em um minuto, serve o pacote em `/okf/` e se reconstrói a cada publicação ou edição para ficar sincronizado. O link direto de download está no [post dele](https://suganthan.com/blog/open-knowledge-format/). Exige WordPress 6.0+ e PHP 7.4+. Somente leitura: nunca edita posts nem configurações.

### 3. À mão

Só prático para um punhado de páginas. Cada post vira um arquivo markdown com frontmatter que você interliga manualmente. Um sofrimento para um site inteiro.

## Hospedagem e descoberta

Sirva o pacote em `yoursite.com/okf/`, começando por `yoursite.com/okf/index.md`:

- **Hosts estáticos / Cloudflare**: arrastar e soltar
- **WordPress**: o plugin do Suganthan cuida de servir
- **Sites estáticos com caminhos personalizados**: envie o diretório para `/okf/`
- **Plataformas fechadas (Wix, Squarespace, a maioria dos page-builders)**: em geral você não consegue servir arquivos em caminhos personalizados, então pule o OKF por completo

Depois que estiver no ar, adicione uma linha ao `llms.txt` apontando para o pacote, para que os agentes que leem o `llms.txt` (hoje) possam descobrir o pacote (depois).

## Quando pular

- O site tem menos de 10 páginas: o esforço supera o retorno
- O site está em uma plataforma fechada que não permite caminhos personalizados
- Você não mantém `llms.txt`, schema markup nem outros arquivos legíveis por máquina (o OKF se soma a eles; sozinho não faz nada)
- Você não consegue reservar os 30 minutos por trimestre para atualizar o pacote conforme o conteúdo muda

## O que observar

O OKF está na v0.1, com semanas de vida. Vale acompanhar, não vale obsessão:

- Se o Google anunciar suporte ao OKF nos AI Overviews / Knowledge Graph (hoje, nenhum sinal)
- Se mecanismos que não são do Google (ChatGPT, Perplexity, Claude) anunciarem a leitura do OKF
- Se a especificação passar para a v1.0 (mudanças que quebram compatibilidade são possíveis antes da 1.0)
- Se o Knowledge Catalog adicionar endpoints de ingestão públicos
- Sinais de adoção: busque no GitHub por `okf/index.md` para ver quem está entregando pacotes
