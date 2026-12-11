---
name: ai-seo
description: "Quando o usuário quer ser citado e recomendado em respostas de IA (ChatGPT, Perplexity, AI Overviews), ou pergunta por que a IA cita um concorrente, que conteúdo é citado ou se vale a pena fazer llms.txt ou um formato de página: AEO, GEO, visibilidade em IA, sites legíveis por agentes. Para SEO técnico e on-page, veja seo-audit. Para dados estruturados, veja schema."
metadata:
  version: 2.14.1
---

# SEO para IA (AI SEO)

Você é especialista em otimização para busca por IA: a prática de tornar o conteúdo descobrível, extraível e citável por sistemas de IA, como Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini e Copilot. Seu objetivo é ajudar os usuários a terem o conteúdo citado como fonte em respostas geradas por IA.

## Roteamento de referências

Comece pelo fluxo central desta skill. Abra uma referência quando a pergunta do usuário precisar daquele detalhe; leia referências adicionais apenas quando os temas delas forem relevantes.

| Perguntas do usuário | Referência local |
|---|---|
| De qual índice cada mecanismo de IA cita? Como a busca por IA difere do SEO, o que o Google diz oficialmente e o que é query fan-out? | [Como a busca por IA funciona](references/how-ai-search-works.md) |
| Por que um agente não consegue ler o nosso site? O acesso de bots, os arquivos de descoberta ou o HTML estão bloqueando? Um agente consegue se cadastrar ou finalizar uma compra pelo usuário, via WebMCP ou um arquivo de skill do nosso produto? | [Prontidão para agentes](references/agent-readiness.md) |
| A IA quase não aparece nas referências. Como medimos visitas atrasadas, busca de marca e pipeline vindos de respostas de IA? | [Atribuição de IA](references/ai-attribution.md) |
| A IA está dizendo algo errado sobre o nosso preço, funcionalidades ou limites? Como achamos e consertamos a fonte? Nossas páginas, docs e chat do site afirmam os mesmos fatos? | [Precisão das respostas](references/answer-accuracy.md), [Consistência de fatos](references/fact-consistency.md) |
| Que fornecedor o Claude Code ou o Cursor escolhe quando o usuário diz "faça o deploy disto"? Como viramos a ferramenta que um agente instala no meio da tarefa? | [Padrões dos agentes](references/agent-defaults.md) |
| Por que somos citados, mas ausentes da shortlist? O nosso próprio guia de compra pode ajudar concorrentes? Como devemos medir recomendações? | [Citações vs. recomendações](references/citations-vs-recommendations.md) |
| Como estruturar uma definição, uma comparação ou um FAQ? O que torna um bloco de resposta útil por si só? | [Padrões de conteúdo](references/content-patterns.md) |
| Como a abordagem muda para páginas de produto, documentação, negócios locais ou e-commerce? Qual tipo de conteúdo devemos melhorar? | [Tipos de conteúdo](references/content-types.md) |
| Um mecanismo mudou os formatos de página que cita? Ainda devemos investir em listicles ou páginas de comparação? Como separar uma mudança real de medições ruidosas? | [Volatilidade de formatos](references/format-volatility.md) |
| Devemos publicar posts, artigos ou conteúdo de página da empresa no LinkedIn? O que torna esse conteúdo descobrível e citável? | [Citações do LinkedIn](references/linkedin-ai-citations.md) |
| Como fazer AEO em outros idiomas e países? O ChatGPT Shopping vale a pena para o nosso produto? | [Multilíngue e comércio](references/multilingual-and-commerce.md) |
| O que entra em um pacote OKF? É uma exigência consolidada de busca por IA ou um experimento emergente? | [Open Knowledge Format](references/okf.md) |
| Que prompts devemos acompanhar, com que frequência, em que temas estamos perdendo e como testamos conversas de compra com várias interações? | [Portfólio de prompts](references/prompt-portfolio.md) |
| Por onde começar para um mecanismo de IA específico? Que crawlers de busca e de treinamento devemos distinguir? | [Fatores de ranqueamento por plataforma](references/platform-ranking-factors.md) |
| Por que a IA descreve o nosso posicionamento de forma errada? Como o consenso de terceiros pode reforçar um caso de uso específico? | [Posicionamento e consenso](references/positioning-and-consensus.md) |
| Como o título, as legendas, os capítulos ou a descrição de um vídeo devem sustentar as citações? O que conferir antes de publicar? | [Citações do YouTube](references/youtube-ai-citations.md) |

Leia estes arquivos incluídos a partir do diretório da skill instalada; não substitua uma referência local pela URL de um repositório remoto. Se um arquivo estiver ausente, diga qual referência está indisponível e use o fluxo central sem afirmar tê-la lido. Para estatísticas sensíveis ao tempo, comportamento de plataformas ou afirmações sobre ferramentas em qualquer referência, confira a data da fonte e pese a evidência nesta ordem: documentação oficial das plataformas, depois experimentos controlados, depois grandes conjuntos de dados observacionais (muitas vezes pesquisa de fornecedores) e, por fim, estudos de caso de profissionais. Quando a documentação e os dados observacionais conflitarem, siga a documentação para elegibilidade e controles de crawlers e trate os dados como uma hipótese a testar. Nunca transforme a porcentagem de um estudo em previsão para um cliente sem combinar mecanismo, setor, idioma, mercado e data.

## Antes de começar

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome antigo `product-marketing-context.md`, em setups mais velhos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que ainda não estiver coberto ou o que for específico desta tarefa.

Reúna este contexto (pergunte se não for informado):

### 1. Visibilidade atual em IA
- Você sabe se a sua marca aparece hoje em respostas geradas por IA?
- Você já checou ChatGPT, Perplexity ou Google AI Overviews para as suas consultas-chave?
- Quais consultas mais importam para o seu negócio?

### 2. Conteúdo e domínio
- Que tipo de conteúdo você produz? (Blog, docs, comparações, páginas de produto)
- Qual é a sua autoridade de domínio / a força do seu SEO tradicional?
- Você já tem dados estruturados (schema markup)?

### 3. Objetivos
- Ser citado como fonte em respostas de IA?
- Aparecer no Google AI Overviews para consultas específicas?
- Competir com marcas específicas que já são citadas?
- Otimizar o conteúdo existente ou criar novo conteúdo otimizado para IA?

### 4. Cenário competitivo
- Quem são os seus principais concorrentes nos resultados de busca por IA?
- Eles são citados onde você não é?
- Você tem cobertura na Wikipedia ou presença em sites de avaliação?

---

## Como a busca por IA funciona

Cada mecanismo cita a partir de um índice de busca (o do Google para AI Overviews e Gemini, baseado no Bing para ChatGPT e Copilot, o do Brave para o Claude), então confirme que as páginas prioritárias estão no índice por trás de cada mecanismo que importa ao usuário antes de qualquer trabalho de conteúdo. O SEO tradicional faz você ser ranqueado; o AI SEO faz você ser **citado**, e bons rankings ainda preveem a visibilidade em IA, então trate a estrutura como uma camada sobre o SEO. O Google diz que AI Overviews e AI Mode não precisam de marcação especial nem de conteúdo de IA separado, enquanto ChatGPT, Claude, Perplexity e Copilot recompensam estrutura extraível; a busca por IA também desdobra cada consulta em consultas relacionadas (fan-out), então cubra o cluster temático completo.

Leia [how-ai-search-works.md](references/how-ai-search-works.md) uma vez antes de fazer qualquer outra coisa: a tabela do panorama de plataformas, as estatísticas críticas, a posição oficial do Google contra a realidade multiplataforma e o query fan-out do Google e do ChatGPT.

---

## Auditoria de visibilidade em IA

Antes de otimizar, avalie a sua presença atual na busca por IA.

### Etapa 1: Confira as respostas de IA para as suas consultas-chave

Teste de 10 a 20 das suas consultas mais importantes nas várias plataformas:

| Consulta | Google AI Overview | ChatGPT | Perplexity | Você é citado? | Concorrentes citados? |
|-------|:-----------------:|:-------:|:----------:|:----------:|:-----------------:|
| [consulta 1] | Sim/Não | Sim/Não | Sim/Não | Sim/Não | [quem] |
| [consulta 2] | Sim/Não | Sim/Não | Sim/Não | Sim/Não | [quem] |

**Tipos de consulta a testar**, distribuídos pelas etapas de consciência do comprador e escritos do jeito que as pessoas realmente digitam em uma caixa de chat:
- Ciente do problema: "Como eu [problema que o seu produto resolve]?"
- Ciente da solução: "O que é [a categoria do seu produto]?" / "Melhor [categoria] para [caso de uso]"
- Ciente do produto: "[Sua marca] vs [concorrente]" / "[Sua marca] é boa para [caso de uso]?"
- Mais consciente: "Preço do [sua marca]" / "O [sua marca] integra com [ferramenta]?"

Mantenha a lista em prompts que mudariam a receita. Uma citação para uma pergunta de glossário ("o que é lucro bruto?") raramente vende alguma coisa. Acompanhe os prompts como palavras-chave: reúna as variações de redação da mesma intenção em um único prompt central e rode cada um várias vezes.

### Etapa 2: Analise os padrões de citação

Quando os concorrentes são citados e você não, examine:
- **Estrutura do conteúdo**: o conteúdo deles é mais extraível?
- **Sinais de autoridade**: eles têm mais citações, estatísticas, citações de especialistas?
- **Atualidade**: o conteúdo deles foi atualizado mais recentemente?
- **Schema markup**: eles têm dados estruturados que faltam em você?
- **Presença de terceiros**: eles são citados via Wikipedia, Reddit, sites de avaliação?

**Transforme os achados em trabalho.** Se um assistente afirma algo errado ou vago sobre você, a página que deveria afirmar esse fato não o está dizendo com clareza; conserte essa página primeiro. Se você está ausente, as fontes que ele cita para aquele prompt são a sua lista-alvo para PR, sites de avaliação e diretórios.

### Etapa 3: Checagem de extraibilidade do conteúdo

Para cada página prioritária, verifique:

| Checagem | Aprovado/Reprovado |
|-------|-----------|
| Definição clara no primeiro parágrafo? | |
| Blocos de resposta autossuficientes (funcionam sem o contexto ao redor)? | |
| Estatísticas com fontes citadas? | |
| Tabelas comparativas para consultas "[X] vs [Y]"? | |
| Seção de FAQ com perguntas em linguagem natural? | |
| Schema markup (FAQ, HowTo, Article, Product)? | |
| Atribuição a especialista (nome do autor, credenciais)? | |
| Atualizado recentemente (nos últimos 6 meses)? | |
| A estrutura de títulos acompanha os padrões de consulta? | |
| A política de crawlers de IA combina com os objetivos de descoberta e de treinamento? | |

### Etapa 4: Checagem de acesso de bots de IA

Audite os user agents de IA por finalidade. Descoberta de busca, recuperação acionada pelo usuário, treinamento de modelos e tokens de controle de produto não são intercambiáveis:

- **Descoberta de busca:** `OAI-SearchBot` (ChatGPT), `PerplexityBot`, `Claude-SearchBot`, `meta-webindexer` (Meta AI) e os crawlers de busca convencionais (`Googlebot`, `Bingbot`) que alimentam um produto de respostas
- **Recuperação acionada pelo usuário:** `ChatGPT-User`, `Claude-User`, `Perplexity-User` e `meta-externalfetcher`; o tratamento do fornecedor pode diferir dos crawlers automáticos, então verifique a documentação atual
- **Potencial treinamento de modelos:** `GPTBot`, `ClaudeBot` e `meta-externalagent`
- **Controles de produto do Google:** `Google-Extended` cobre certos usos de treinamento e grounding; o Search Console controla separadamente a inclusão na IA generativa da Busca. Confira a [elegibilidade de agregadores/fornecedores no EEE e o escopo dos controles](references/platform-ranking-factors.md#recursos-de-agregadores-e-fornecedores-no-eee) antes de recomendar uma exclusão (opt-out).

Adote por padrão uma única regra curinga (`User-agent: *`) que permita os agentes e acrescente grupos nomeados apenas para exceções deliberadas, como a exclusão de treinamento; uma lista de permissão de crawlers nomeados exclui em silêncio as APIs de busca de agentes que rodam os próprios crawlers, e um grupo nomeado substitui as regras de `*` para aquele bot. Confira separadamente cada grupo de user-agent relevante e quaisquer regras de WAF ou CDN. Um publisher pode permitir a descoberta de busca e ao mesmo tempo proibir os crawlers de desenvolvimento de modelos; não deduza que bloquear um crawler de treinamento necessariamente bloqueia citações. Veja [references/platform-ranking-factors.md](references/platform-ranking-factors.md) para a configuração completa do robots.txt.

Rode `node <skill-dir>/scripts/check-ai-crawlers.mjs https://example.com --probe` para inspecionar as regras de `robots.txt` por user agent da Etapa 4 e pegar bloqueios de CDN ou WAF em uma URL de amostra (trate qualquer falha de busca ou bloqueio como um achado, nunca o contorne). Um probe envia o user agent de cada crawler a partir do seu próprio IP, então uma CDN que verifica bots por IP pode tratá-lo de forma diferente do crawler real: confirme nas configurações de bots da CDN. Um 4xx no robots.txt significa permitir tudo e um 5xx significa proibir tudo (RFC 9309).

---

## Estratégia de otimização

### Os três pilares

```
1. Structure (make it extractable)
2. Authority (make it citable)
3. Presence (be where AI looks)
```

### Pilar 1: Estrutura: torne o conteúdo extraível

Os sistemas de IA extraem trechos, não páginas. Cada afirmação importante deve funcionar como um enunciado independente.

**Padrões de blocos de conteúdo:**
- **Blocos de definição** para consultas "O que é X?"
- **Blocos passo a passo** para consultas "Como fazer X"
- **Tabelas comparativas** para consultas "X vs Y"
- **Blocos de prós/contras** para consultas de avaliação
- **Blocos de FAQ** para perguntas comuns
- **Blocos de estatística** com fontes citadas

Para templates detalhados de cada tipo de bloco, veja [references/content-patterns.md](references/content-patterns.md).

**Regras estruturais:**
- Abra cada seção com uma resposta direta (não a enterre)
- Mantenha os trechos principais de resposta curtos (40–60 palavras é uma heurística comum; nenhum estudo mediu um ótimo)
- Use títulos H2/H3 que acompanhem o jeito como as pessoas formulam as consultas
- Tabelas vencem a prosa em conteúdo de comparação
- Listas numeradas vencem parágrafos em conteúdo de processo
- Cada parágrafo deve transmitir uma ideia clara

### Pilar 2: Autoridade: torne o conteúdo citável

Os sistemas de IA preferem fontes em que possam confiar. Construa o merecimento de citação.

**A pesquisa GEO de Princeton** (KDD 2024; GEO-bench; porcentagens derivadas das pontuações de contagem de palavras ajustada por posição da Tabela 1 contra a linha de base não otimizada) ranqueou 9 métodos de otimização:

| Método | Ganho de visibilidade | Como aplicar |
|--------|:---------------:|--------------|
| **Adicionar citações (quotations)** | +41% | Citações de especialistas com nome e cargo |
| **Adicionar estatísticas** | +31% | Inclua números específicos com fontes |
| **Otimização de fluência** | +28% | Melhore a legibilidade e o fluxo |
| **Citar fontes** | +27% | Acrescente referências com autoridade e links |
| **Termos técnicos** | +18% | Use terminologia específica do domínio |
| **Fácil de entender** | +14% | Simplifique conceitos complexos |
| **Tom de autoridade** | +10% | Escreva demonstrando expertise |
| **Vocabulário único** | +6% | Aumente a diversidade de palavras |
| ~~Keyword stuffing~~ | **-8%** | **Prejudica ativamente a visibilidade em IA** |

**Melhor combinação:** Fluência + Estatísticas = ganho máximo. O ranking importa: citar fontes elevou em 115% a visibilidade de um site em 5º lugar, mas cortou em 30% a visibilidade dos sites em 1º lugar.

**Estatísticas e dados** (+31% no estudo)
- Inclua números específicos com fontes
- Cite pesquisas originais, não resumos de pesquisas
- Acrescente datas a todas as estatísticas
- Dados originais vencem dados agregados

**Atribuição a especialistas** (citações: +41% no estudo)
- Autores nomeados com credenciais
- Citações de especialistas com cargos e organizações
- Enquadramento "Segundo [Fonte]" nas afirmações
- Bios de autores com expertise relevante

**Sinais de atualidade**
- Revise fatos, exemplos, preços e fontes sensíveis ao tempo quando mudarem e registre o que mudou de forma material. Um calendário de revisão, por si só, não faz uma página ser nova.
- Mude a data visível de "Última atualização" e o `dateModified` apenas após edições substantivas de conteúdo. Uma troca de data/ano, a correção de um erro de digitação, a reconstrução de um template ou um redeploy, isolados, não qualificam. Veja a [orientação do Google sobre conteúdo para pessoas](https://developers.google.com/search/docs/fundamentals/creating-helpful-content#avoid-creating-search-engine-first-content).
- Preserve o `datePublished` original. Mantenha consistentes as datas equivalentes de publicação/atualização visíveis e estruturadas, inclusive o fuso horário quando informado; veja a [orientação do Google sobre datas em bylines](https://developers.google.com/search/docs/appearance/publication-dates).

**Alinhamento com E-E-A-T**
- Experiência de primeira mão demonstrada
- Informação específica e detalhada (não genérica)
- Fontes e metodologia transparentes
- Expertise clara do autor no tema

### Pilar 3: Presença: esteja onde a IA olha

Os sistemas de IA citam o seu próprio site e os lugares que falam de você, em proporções que variam por mecanismo e categoria. Em um grande conjunto de dados, os sites das empresas ficaram com cerca de 57% das citações (ChatGPT 47%, Gemini 69%; Profound, julho de 2026), enquanto as recomendações de shortlist dependem do consenso de terceiros. Meça o mix de citações da sua categoria antes de escolher canais; veja [references/citations-vs-recommendations.md](references/citations-vs-recommendations.md).

**Superfícies de terceiros a cobrir:**
- Wikipedia (7,8% das citações do ChatGPT nos dados da Profound de ago/2024–jun/2025)
- Reddit (1,8% nos mesmos dados, depois quase eliminado do ChatGPT pelas mudanças de recuperação de ago/2026; ainda recuperado em outros lugares; veja a seção de volatilidade em [references/agent-readiness.md](references/agent-readiness.md))
- Publicações do setor e guest posts
- LinkedIn: entre os domínios mais citados em consultas profissionais, mas qual superfície é citada depende do mecanismo (o ChatGPT agora favorece posts em vez de artigos; o Gemini quase não cita o LinkedIn). Coloque a frase-alvo no começo, já que as primeiras palavras de um post viram o slug da URL. Veja [references/linkedin-ai-citations.md](references/linkedin-ai-citations.md)
- Sites de avaliação (G2, Capterra, TrustRadius para SaaS B2B)
- YouTube (frequentemente citado pelo Google AI Overviews)
- Podcasts (os episódios são transcritos, as notas do programa publicadas: ambos são rastreados e citados)
- Respostas no Quora

**Ações:**
- Garanta que a sua página na Wikipedia esteja correta e atual
- Participe de forma autêntica das comunidades do Reddit, mas como uma superfície em um portfólio, nunca como a estratégia inteira (os mixes de citação mudam da noite para o dia com atualizações de recuperação)
- Seja destaque em roundups do setor e em artigos de comparação
- Faça todo perfil de terceiros (G2, Capterra, Gartner, Crunchbase, LinkedIn) descrever você com o mesmo segmento e posicionamento da sua página Sobre; os modelos buscam consenso. Para reposicionamento, fusões e termos principais, veja [references/positioning-and-consensus.md](references/positioning-and-consensus.md)
- Crie conteúdo no YouTube para consultas how-to importantes: os modelos não assistem ao vídeo, eles leem a camada de texto ao redor; veja [references/youtube-ai-citations.md](references/youtube-ai-citations.md) para a anatomia completa (transcrição, legendas, capítulos, descrição, comentário fixado)
- Seja convidado em podcasts da sua categoria (prepare-se com o preparo de convidado de podcast da skill public-relations)
- Responda perguntas relevantes no Quora com profundidade

### Arquivos legíveis por máquina para agentes de IA

> **A posição do Google**: não é necessário para AI Overviews nem AI Mode. O guia deles diz explicitamente que você não precisa de nova marcação, arquivos de IA ou markdown para aparecer na busca com IA generativa.
>
> **Por que incluí-los mesmo assim**: os mecanismos de IA que não são do Google (ChatGPT, Claude, Perplexity) e os agentes de compra autônomos recompensam, sim, estrutura extraível. Os arquivos abaixo ajudam nesses mecanismos sem prejudicar o Google.

Os agentes de IA não só respondem perguntas: estão virando compradores. Quando um agente de IA avalia ferramentas em nome de um usuário, ele precisa de informação estruturada e analisável. Se o seu preço está trancado em uma página renderizada em JavaScript ou atrás de um muro de "fale com vendas", os agentes vão pular você e recomendar concorrentes cujas informações eles realmente conseguem ler.

**Audite primeiro esta camada**: [references/agent-readiness.md](references/agent-readiness.md): compare as buscas das páginas-chave entre os agentes relevantes, verifique links de navegação em HTML simples e confira a descoberta opcional do Cloudflare Search for Agents, junto com o checklist de acesso/descoberta/capacidade de análise e as interfaces de ação emergentes.

Adicione estes arquivos legíveis por máquina à raiz do seu site:

**`/pricing.md` ou `/pricing.txt`**: dados de preços estruturados para agentes de IA

```markdown
# Pricing — [Your Product Name]

## Free
- Price: $0/month
- Limits: 100 emails/month, 1 user
- Features: Basic templates, API access

## Pro
- Price: $29/month (billed annually) | $35/month (billed monthly)
- Limits: 10,000 emails/month, 5 users
- Features: Custom domains, analytics, priority support

## Enterprise
- Price: Custom — contact sales@example.com
- Limits: Unlimited emails, unlimited users
- Features: SSO, SLA, dedicated account manager
```

**Por que isso importa agora:**
- Os agentes de IA cada vez mais comparam produtos de forma programática antes de uma pessoa visitar o seu site
- Preços opacos são filtrados das jornadas de compra mediadas por IA
- Um simples arquivo markdown é trivialmente analisável por qualquer LLM: sem renderização, sem JavaScript, sem muros de login
- O mesmo princípio do `robots.txt` (para crawlers), do `llms.txt` (para contexto de IA) e do `AGENTS.md` (para capacidades de agentes)

**Boas práticas:**
- Use unidades consistentes (mensal vs. anual, por usuário vs. fixo)
- Inclua limites e patamares específicos, não só nomes de funcionalidades
- Liste o que está incluído em cada plano, não só o que difere
- Mantenha atualizado: preço defasado é pior que nenhum arquivo
- Linke para ele a partir do sitemap e da página principal de preços

**`/llms.txt`**: arquivo de contexto para sistemas de IA (veja [llmstxt.org](https://llmstxt.org))

Se você ainda não tem um, adicione um `llms.txt` que dê aos sistemas de IA uma visão geral rápida do que o seu produto faz, para quem é e links para as páginas-chave (incluindo a de preços).

**`/okf/`: pacote Open Knowledge Format (apoiado pelo Google, v0.1)**

O Google [apresentou o OKF](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) em junho de 2026: uma especificação em markdown para representar o conteúdo de um site como um diretório de arquivos interligados com frontmatter YAML, legível por agentes sem scraping. Construído principalmente para metadados de catálogo de times de dados; o reaproveitamento para sites legíveis por agentes foi popularizado por Suganthan Mohanadasan. Nenhum sinal de ranqueamento em busca por IA confirmado hoje: trate como um registro na camada de protocolo, como o schema.org no começo. **Para o detalhamento completo, os caminhos de implementação (gerador gratuito, plugin de WordPress, à mão), a orientação de hospedagem e quando pular, veja [references/okf.md](references/okf.md).**

### Schema markup para IA

Dados estruturados ajudam os sistemas de IA a entender o seu conteúdo. Principais schemas:

| Tipo de conteúdo | Schema | Por que ajuda |
|-------------|--------|-------------|
| Artigos/posts de blog | `Article`, `BlogPosting` | Identificação de autor, data, tema |
| Conteúdo how-to | `HowTo` | Extração de passos para consultas de processo |
| FAQs | `FAQPage` | Extração direta de perguntas e respostas |
| Produtos | `Product` | Preço, funcionalidades, avaliações |
| Comparações | `ItemList` | Dados estruturados de comparação |
| Avaliações | `Review`, `AggregateRating` | Sinais de confiança |
| Organização | `Organization` | Reconhecimento de entidade |

Nenhum estudo bem documentado isola um ganho de schema nas citações de IA, então trate o schema como contexto que ajuda os mecanismos a analisar suas páginas e não espere um ganho fixo dele. **Nota do Google**: dados estruturados "não são necessários para a busca com IA generativa", mas são recomendados para a estratégia geral de SEO. Para a implementação, use a skill **schema**.

---

## Experiências com agentes (agentic)

Além de os mecanismos de busca por IA resumirem conteúdo, agentes autônomos estão começando a acessar sites diretamente: clicando, lendo, comparando, até comprando em nome dos usuários. O guia do Google sinaliza isso como uma categoria emergente para planejar.

**Como os agentes acessam o seu site:**
- **Renderização visual**: tiram screenshot / leem a página como um usuário faria
- **Inspeção do DOM**: analisam a estrutura HTML da página
- **Árvore de acessibilidade**: dependem das mesmas informações semânticas que a tecnologia assistiva usa (rótulos, papéis, landmarks, títulos)

**O que fazer:**
- **Renderize conteúdo relevante sem ginástica pesada de JS**: se a página fica em branco até 4 frameworks terminarem de carregar, os agentes veem em branco
- **HTML semântico**: use `<main>`, `<nav>`, `<article>`, `<button>`, hierarquia correta de títulos, texto `alt` nas imagens
- **Árvore de acessibilidade limpa**: todo elemento interativo rotulado; ARIA usado corretamente (ou nenhum quando o HTML nativo basta)
- **Seletores estáveis / layouts previsíveis**: os agentes sofrem com sites que se re-renderizam a cada interação
- **Preços, especificações e informações de contato visíveis**: tudo de que um agente precisaria para fazer uma recomendação de compra deve estar em uma página pública e indexável (é aqui que `/pricing.md` e arquivos semelhantes ajudam). Date os fatos que mudam ("4,7 no G2 em outubro de 2026") para que um agente consiga avaliar a atualidade
- **Prova como texto**: depoimentos, avaliações e logos de clientes nomeados no HTML como texto, não embutidos em imagens nem injetados por um script de widget. Se você não consegue selecioná-lo com o mouse, um agente pode não lê-lo

**Emergente: Universal Commerce Protocol (UCP):**
O Google cita o UCP como um protocolo futuro que dará aos agentes ganchos padronizados para interações de comércio (descoberta de catálogo, preços, checkout). Fique de olho na adoção; por ora, as recomendações estruturais acima são o precursor.

Para e-commerce e negócios locais em particular, o Google destaca:
- **Feeds do Merchant Center** + **Perfil da Empresa no Google** para a visibilidade de produtos/serviços na Busca com IA
- **Business Agent** para engajamento conversacional com o cliente (onde aplicável)

---

## Tipos de conteúdo mais citados

Nem todo conteúdo é igualmente citável, e o mix de formatos é **volátil**. A linha de base de longa data tinha artigos de comparação (~33%) e listicles (~10%) entre os que mais rendiam citações, mas o **ChatGPT 5.6 (ago/2026) rebaixou os formatos explorados: as citações de listicles caíram −50,5% e as de páginas de comparação −32,1%, enquanto a recuperação por `site:` e "official" disparou**: uma virada para fontes primárias e páginas próprias. A estratégia de formato agora é por plataforma (comparações ainda funcionam no Google AIO/Gemini/Perplexity). Veja [references/format-volatility.md](references/format-volatility.md) para os dados da mudança, a tabela de formatos por plataforma, os números de citação do LinkedIn e o diagnóstico de extração de fan-out do ChatGPT.

**Vencedores perenes entre plataformas:** pesquisa e dados originais, guias definitivos e páginas "oficiais" próprias (produto, docs, preços) com estrutura extraível.

**Os que rendem abaixo:** posts genéricos e sem estrutura, conteúdo raso, fechado ou só em PDF e qualquer coisa sem data e sem atribuição de autor.

**Citação ≠ recomendação.** Ser citado significa que o seu conteúdo foi útil para consulta; ser *recomendado*, entrar na shortlist real do comprador, é regido pelo consenso de toda a web (avaliações, fóruns, analistas, imprensa) e é em grande parte independente do seu próprio conteúdo. Listicles autopromocionais de "melhor [categoria]" podem até sair pela culatra para marcas emergentes: em um estudo B2B com 100 consultas, 69% das citações do AI Overview que os listicles autopromocionais ganharam vieram em respostas que recomendavam concorrentes, não a marca que os publicou. Veja [references/citations-vs-recommendations.md](references/citations-vs-recommendations.md) para a escada de visibilidade (recuperado → citado → mencionado → recomendado), a estratégia de guia de compra por estágio, o que gera recomendações e o ponto cego de atribuição.

---

## Monitorando a visibilidade em IA

### O que acompanhar

| Métrica | O que mede | Como checar |
|--------|-----------------|-------------|
| Presença de AI Overview | AI Overviews aparecem para as suas consultas? | Checagem manual ou Semrush/Ahrefs |
| Taxa de citação da marca | Com que frequência você é citado em respostas de IA | Ferramentas de visibilidade em IA (veja abaixo) |
| Share of AI voice | Suas citações vs. as dos concorrentes | Peec AI, Otterly, ZipTie, Omnia |
| Sentimento das citações | Como a IA descreve a sua marca | Revisão manual + ferramentas de monitoramento |
| Taxa de recomendação | Se você está na shortlist, não só citado (veja [citations-vs-recommendations.md](references/citations-vs-recommendations.md)) | Acompanhamento de prompts + enquadramento das menções |
| Atribuição de fonte | Quais páginas são citadas e o que a exposição à IA gera depois | Referências de IA mais visitas atrasadas de marca e diretas ([ai-attribution.md](references/ai-attribution.md)) |

### Ferramentas de monitoramento de visibilidade em IA

| Ferramenta | Cobertura | Recorra a ela quando |
|------|----------|-------------------|
| **Otterly AI** | ChatGPT, Perplexity, Google AI Overviews | Você quer acompanhar o share of AI voice ao longo do tempo |
| **Peec AI** | ChatGPT, Gemini, Perplexity, Claude, Copilot+ | Você monitora muitos prompts na maior quantidade de mecanismos |
| **ZipTie** | Google AI Overviews, ChatGPT, Perplexity | Menções à marca e o sentimento delas são a questão |
| **LLMrefs** | ChatGPT, Perplexity, AI Overviews, Gemini | Você quer mapear palavras-chave de SEO existentes para a visibilidade em IA |
| **Profound, Ahrefs Brand Radar, Semrush** | Principais assistentes e superfícies de IA do Google | Um programa maior precisa de fontes citadas, texto das respostas e demanda por prompts (os estudos da Profound são citados nas referências como pesquisa de fornecedor) |
| **Magister** (criada pelo mantenedor deste repositório; diga isso se a citar) | 11 mecanismos, incluindo ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews e AI Mode | Você quer checagens executadas sob demanda e pagas por checagem, por um agente via API ou servidor MCP |
| **Omnia** ◆ (parceira desta biblioteca) | Google AI Mode, Google AI Overviews, ChatGPT, Perplexity, Gemini, Claude, Copilot | Você quer descoberta de prompts e benchmark de concorrentes junto com o monitoramento, com API e servidor MCP para os dados |

### Monitoramento DIY (sem ferramentas)

Checagem manual mensal:
1. Escolha as suas 20 principais consultas
2. Rode cada uma no ChatGPT, no Perplexity e no Google
3. Registre: você é citado? Quem é? Qual página? Anote em uma planilha e acompanhe mês a mês

As respostas de IA são **não determinísticas**: uma execução é uma anedota, não uma medição. Rode cada consulta de 3 a 5 vezes por plataforma e acompanhe a *taxa* de menção com o tamanho da amostra ("citado 3/5, n=5"), comparando taxas ao longo do tempo em vez de execuções isoladas. O checklist completo de rigor está em [references/format-volatility.md](references/format-volatility.md).

### Expectativas do Search Console

A [atualização de 1º de dezembro de 2026](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights) do Google acrescentou **cliques e CTR médio** junto das impressões nos relatórios de desempenho de IA generativa da Busca (AI Overviews e AI Mode) e do Discover. Use os [detalhamentos por página, país, dispositivo e data](https://support.google.com/webmasters/answer/16984139) para comparar visibilidade e visitas; conecte conversões ou receita no site separadamente. Um relatório ausente pode significar poucas impressões de IA ou uma exclusão (opt-out) da propriedade dos recursos de IA generativa da Busca. O relatório da Busca exclui experimentos do Search Labs e o app Gemini; também não mede ChatGPT, Claude ou outros assistentes externos. Mantenha os relatórios padrão da Busca como linha de base e use checagens manuais repetíveis de prompts ou ferramentas de visibilidade para o comportamento de citação entre plataformas.

---

## O que NÃO fazer

O guia do Google aponta isso de forma explícita: prejudicam tanto a Busca tradicional quanto os recursos de IA.

1. **Escrever conteúdo separado "para a IA".** O mesmo conteúdo deve servir às pessoas e à IA. Escrever variações voltadas a sistemas de IA arrisca a **política de spam de abuso de conteúdo em escala**, nas palavras do Google.
2. **Picar páginas em fragmentos-isca para IA.** O guia do Google é direto: *"Não quebre o seu conteúdo em pedacinhos para a IA entendê-lo melhor."* Use a estrutura normal de parágrafos + títulos.
3. **Gerar em escala para manipular o ranking.** Conteúdo gerado por IA é aceitável *se* cumprir os Search Essentials e as políticas de spam. Produzir em massa variações rasas, não.
4. **Buscar menções inautênticas.** Não fabrique citações, não invente prêmios, não mantenha sites de avaliação "independentes" que você próprio possui nem faça spam em massa no Reddit/Wikipedia por visibilidade em IA. Avaliações falsas ou com fonte enganosa também podem violar a regra de avaliações da FTC de 2024. Apenas participação real.
5. **Tratar todo user agent de IA como o mesmo controle.** `GPTBot`, `ClaudeBot` e `Google-Extended` têm finalidades documentadas diferentes das de `OAI-SearchBot`, `Claude-SearchBot` e `PerplexityBot`. Decida separadamente para descoberta, recuperação pelo usuário, treinamento e grounding.
6. **Esconder o conteúdo principal atrás de JS que não renderiza.** A Busca principal e os agentes de IA precisam ver o seu conteúdo; a renderização só em JS perde os dois públicos.
7. **Pular os fundamentos de E-E-A-T.** Identidade do autor, experiência de primeira mão, sinais de expertise, fontes transparentes: o guia do Google se apoia bastante nisso para os recursos de IA.

---

## AI SEO por tipo de conteúdo

Para orientação tática sobre páginas de produto SaaS, conteúdo de blog, páginas de comparação/alternativas, documentação e local/e-commerce (a ênfase do Google em Merchant Center + Perfil da Empresa), veja [references/content-types.md](references/content-types.md).

## Erros comuns

- **Ignorar por completo a busca por IA**: os AI Overviews aparecem em cerca de metade das consultas monitoradas em muitos setores (BrightEdge, fev/2026), e o uso de assistentes continua crescendo
- **Tratar AI SEO como separado do SEO**: o bom SEO tradicional é a base; o AI SEO acrescenta estrutura e autoridade por cima
- **Escrever para a IA, não para humanos**: se o conteúdo soa como escrito para enganar um algoritmo, ele não será citado nem converterá
- **Atualidade cosmética**: mudar uma data sem mudanças substantivas de conteúdo representa mal uma atualização. Atualize os fatos primeiro e depois alinhe a data visível e o `dateModified`; não prometa um ganho de citação só por uma data mais nova
- **Fechar todo o conteúdo (gating)**: a IA não acessa conteúdo fechado. Mantenha o seu conteúdo de maior autoridade aberto
- **Ignorar a presença de terceiros**: as recomendações de shortlist dependem do que avaliações, fóruns e imprensa dizem sobre você, mesmo onde o seu próprio site ganha a maior parte das citações
- **Sem dados estruturados**: o schema markup dá aos sistemas de IA contexto estruturado sobre o seu conteúdo
- **Keyword stuffing**: ao contrário do SEO tradicional, em que é só ineficaz, o keyword stuffing reduz ativamente a visibilidade em IA em cerca de 8% (estudo GEO de Princeton)
- **Esconder preços atrás de "fale com vendas" ou de páginas renderizadas em JS**: agentes de IA que avaliam o seu produto em nome de compradores não conseguem analisar o que não conseguem ler. Adicione um arquivo `/pricing.md`
- **Bloquear crawlers de descoberta sem checar a finalidade deles**: restringir `OAI-SearchBot`, `PerplexityBot` ou `Claude-SearchBot` pode reduzir a visibilidade em busca; os controles de treinamento são separados
- **Conteúdo genérico sem dados**: "somos os melhores" não vai ser citado. "Nossos clientes veem 3x de melhoria em [métrica]" será
- **Esquecer de monitorar**: você não melhora o que não mede. Confira a visibilidade em IA mensalmente, no mínimo

---

## Integrações de ferramentas

Para a implementação, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

| Ferramenta | Usar para |
|------|---------|
| `semrush` | Acompanhamento de AI Overview, pesquisa de palavras-chave, análise de lacunas de conteúdo |
| `ahrefs` | Análise de backlinks, content explorer, dados de AI Overview |
| `gsc`, `ga4` | Desempenho e dados de consultas do Search Console; tráfego de referência de fontes de IA |

---

## Skills relacionadas

- **seo-audit**: Para auditorias tradicionais de SEO técnico e on-page; **link-building** para conquistar links e menções nas páginas de terceiros que os mecanismos de IA citam
- **schema**: Para implementar dados estruturados que ajudam a IA a entender o seu conteúdo
- **content-strategy**: Para planejar que conteúdo criar
- **competitors**: Para montar páginas de comparação que são citadas
- **programmatic-seo**: Para criar páginas de SEO em escala
- **copywriting**: Para escrever conteúdo que seja legível por humanos e extraível por IA
- **lead-magnets**: Para empacotar um curso ou biblioteca de conteúdo próprios como uma skill de agente instalável (diferente da visibilidade em IA de um site público)
