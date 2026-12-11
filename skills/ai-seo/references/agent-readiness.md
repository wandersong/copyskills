# Prontidão para agentes: um agente consegue chegar ao seu site, navegar nele e analisá-lo?

O trabalho de visibilidade em IA se divide em duas camadas: o que o seu conteúdo diz (o restante desta skill) e se um agente consegue *chegar até ele*. Esta referência cobre a segunda camada, a auditoria de acesso/descoberta/capacidade de análise, mais a virada emergente de sites agente-*legíveis* para agente-*acionáveis*.

Duas ferramentas gratuitas de pontuação lançadas em agosto de 2026 transformaram isso em uma disciplina mensurável:

| Ferramenta | Como rodar | Método |
|---|---|---|
| **Is Agentic** (Vercel + Ora) | `npx is-agentic yourdomain.com` ou [is-agentic.com](https://is-agentic.com) | Mais de 100 checagens; as checagens Essential carregam a maior parte da pontuação; as Recommended só ativam quando há evidência de que você tem aquela superfície (API, servidor MCP, comércio); as checagens não aplicáveis são excluídas, não reprovadas; inclui uma jornada de agente observada mostrando onde um agente real encontrou atrito |
| **Frase Agent Readiness Checker** | [frase.io/tools/agent-readiness](https://www.frase.io/tools/agent-readiness) | Tríade Acesso / Descoberta / Capacidade de análise; 80+ = os agentes conseguem usar o site de forma confiável, 60–79 = sólido com lacunas, <60 = problemas reais de acesso |

Para documentação de desenvolvedor em particular, o **Agent Score** da Fern avalia um site de docs para agentes de código (rode `npx afdocs check <docs-url>` localmente primeiro, ou pontue em buildwithfern.com/agent-score para uma página pública de relatório).

Rode uma antes e depois de qualquer trabalho de prontidão para agentes: a pontuação é um artefato compartilhável e as checagens reprovadas são a sua lista de trabalho. (Todas são ferramentas de fornecedores com um produto por trás; as *checagens* são o valor, não o discurso de venda.)

## Conteúdo
- [O padrão AgentReady](#o-padrão-agentready)
- [As três perguntas](#as-três-perguntas)
- [Emergente: agente-acionável, não apenas agente-legível](#emergente-agente-acionável-não-apenas-agente-legível)
- [Volatilidade das fontes de citação (por que diversificar)](#volatilidade-das-fontes-de-citação-por-que-diversificar)

## O padrão AgentReady

O [AgentReady.org](https://agentready.org) (lançado em 21 de outubro de 2026) é uma especificação aberta do que um produto deve implementar para ser utilizável por agentes. A Ora o lidera com um grupo de colaboradores que inclui Vercel, Stripe e Google (lista atual no site). Ele ordena as práticas do jeito que os agentes encontram um site, **encontrar → ler → agir**, e dá a cada uma um ID estável e uma força:

- **MUST**: os agentes falharam sem isso nos estudos. Apenas três: permitir agentes no robots.txt e na proteção contra bots (AR-FIND-01), colocar a resposta no HTML inicial (AR-READ-01), devolver códigos de status HTTP reais (AR-READ-02), mais, *se o produto deve completar tarefas*, um servidor MCP ou uma CLI (AR-ACT-10).
- **SHOULD**: moldaram de forma mensurável para onde os agentes foram (docs próprios, sitemap, links na homepage, llms.txt, JSON-LD, código em blocos delimitados, preços como texto, autenticação, OpenAPI).
- **MAY**: convenções emergentes (espelhos em Markdown, AI Catalog).

Cite os IDs nos achados da auditoria ("reprova em AR-READ-01") para que as correções se liguem a uma especificação pública, não à sua opinião. Em outubro de 2026, só cerca de 6% dos sites que a Ora escaneou tiraram B ou mais, então a maioria dos sites tem lacunas reais (números atuais no site).

**Por que importa (pesquisa da Ora, "AX is the New AEO", arXiv:2609.34951, setembro de 2026: pesquisa de fornecedor com um dataset público):**

- Quando um agente não consegue ler o site, ele responde mesmo assim (~99% das jornadas sem saída) a partir da busca na web e de páginas de outras pessoas. Essas respostas tiveram **3,7× mais chance de não conter nenhum dos fatos perguntados**.
- As empresas prontas para agentes foram **claramente recomendadas 1,9× mais vezes** (20% vs 11%), pareadas por fama da marca e citações de terceiros.
- **A precisão dos preços foi de 60% a partir das páginas do próprio site vs 37% de outros lugares**: a maior diferença entre todos os tipos de pergunta. Os agentes que não conseguiram ler o site empurraram para "fale com vendas" com mais frequência (22% vs 15%).
- 82% das respostas puderam ser rastreadas até uma página que o agente buscou; essa página foi uma **página de docs em 47% das vezes** e o llms.txt em 14%.
- Os agentes usam as mesmas páginas que as pessoas: docs alcançados em 83% das execuções, homepage em 69% (a primeira busca em 92% das vezes), e depois um despenhadeiro: `.well-known/*` 23%, `openapi.json` 21% onde existia, `sitemap.xml` 4%.

Pela ordem de evidência da skill, trate isso como dados observacionais de uma parte que tem um scanner para vender, não como previsão para qualquer site.

## As três perguntas

### Checagens repetíveis entre agentes

1. **Busque as mesmas páginas-chave por meio de cada agente relevante.** Comece pela homepage, pelos preços, por uma página central de produto e pelos docs de configuração. Use sessões novas do ChatGPT, Claude, Perplexity e Gemini onde disponíveis, pedindo a cada um que abra as URLs exatas e extraia os mesmos fatos. Registre a data, o assistente/modelo, o acesso a ferramentas, a URL final, os fatos ausentes e a mensagem de falha. Uma resposta vinda de snippets de busca ou da memória não prova que a página foi buscada; marque como não verificada a recuperação não observável.
2. **Compare as respostas HTTP e a navegação.** Requisite essas URLs com um user agent de navegador normal e com os agentes de busca ou de busca pelo usuário atualmente documentados pelos provedores. Registre status, redirecionamentos, tipo de conteúdo, páginas de desafio e se os mesmos fatos essenciais aparecem. Uma string de user agent trocada é uma simulação, não uma requisição verificada do provedor: o tráfego real pode usar outros IPs, assinaturas, cache ou ferramentas. Confirme as falhas reais com logs da CDN ou uma busca real de assistente antes de mudar regras de acesso. Mantenha separadas as exclusões de treinamento.
3. **Confira os links em HTML simples e a descoberta por busca opcional.** Inspecione o HTML inicial com o JavaScript desligado. As rotas importantes precisam de links reais no estilo `<a href="/pricing">` com texto útil, não só handlers de clique, botões ou links inseridos depois da hidratação. Siga-os para confirmar que os destinos devolvem conteúdo útil.

Para domínios hospedados na Cloudflare, o [Search for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/) é uma superfície beta opcional disponível em todos os planos. Ele indexa o site, anuncia um `agent:endpoint` nos metadados da página e serve Markdown recuperado em `/.well-known/search?q=...`. Se estiver ativado, confira os metadados, uma consulta de resposta conhecida, as URLs de origem e a atualidade do índice. Revise preços/limites e o escopo de conteúdo público antes de ativá-lo; as regras existentes de WAF e AI Crawl Control continuam valendo. É um auxílio de recuperação, não um impulso garantido de citação ou de ranking.

### 1. Acesso: um agente consegue chegar à página e ver o conteúdo real?

- **Conteúdo central na resposta HTML inicial.** A maioria dos agentes nunca executa JavaScript. Se o conteúdo só existe depois da renderização no cliente, ele não existe. Esta é a checagem essencial nº 1 nas duas ferramentas.
- **Sem desafio de bot nem bloqueio de firewall** no caminho de descoberta pretendido. Bloquear `OAI-SearchBot`, `PerplexityBot` ou `Claude-SearchBot` pode reduzir a visibilidade em busca. Bloquear crawlers de desenvolvimento de modelos como `GPTBot` ou `ClaudeBot` pode ser uma exclusão intencional de treinamento e não é, por si só, uma falha de visibilidade. Audite o que a sua CDN/WAF de fato faz com cada user agent: muitos sites os bloqueiam por padrão sem que ninguém tenha decidido. A proteção contra bots é um **portão separado do robots.txt**: um WAF que responde aos agentes com um 403 ou uma página de desafio os bloqueia por mais permissivo que seja o arquivo. Deixe os agentes verificados passarem pelas faixas de IP publicadas pelos provedores ou por assinaturas Web Bot Auth. Nos estudos da Ora, um bloqueio de bots foi uma de apenas duas mudanças que quebraram os agentes de vez (a outra foi uma resposta só em JS); os sites não prontos para agentes bloquearam agentes 2,1× mais vezes.
- **Comportamento HTTP correto**: códigos de status reais, URLs canônicas estáveis, erros recuperáveis. Devolva um 404 (ou um redirecionamento) para caminhos inexistentes: um app de página única que devolve 200 para todo caminho faz URLs mortas parecerem vivas para um agente. Ao limitar a taxa, envie um **429 com `Retry-After`** em vez de uma página de desafio; os agentes tratam o 429 como "recue e volte".
- **Preços como texto em uma página própria**: planos, plano gratuito e limites no HTML, não em uma imagem, uma calculadora ou um formulário de vendas (a diferença de precisão acima).

### 2. Descoberta: os seus arquivos dizem aos agentes o que existe aqui?

- **robots.txt com uma posição deliberada sobre crawlers de IA.** O padrão do AgentReady é uma única regra curinga (`User-agent: *`) que permite agentes, em vez de uma lista de permissão de crawlers nomeados: uma lista de permissão exclui em silêncio as APIs de busca de agentes (Exa, Tavily, Brave, Parallel) que rodam os próprios crawlers. Acrescente grupos nomeados apenas para exceções deliberadas, como bloquear crawlers de treinamento (`GPTBot`, `ClaudeBot`) deixando a busca (`OAI-SearchBot`, `Claude-SearchBot`) e os fetchers acionados pelo usuário (`ChatGPT-User`, `Claude-User`) no curinga. Duas ressalvas: um grupo nomeado como `User-agent: GPTBot` *substitui* as suas regras de `*` para aquele bot, então audite os grupos existentes; e os fetchers acionados pelo usuário podem nem consultar o robots.txt. Veja a orientação sobre acesso de bots no SKILL.md.
- **Docs próprios que respondem.** Os docs foram o tipo de página mais lido e mais citado nas execuções da Ora. Coloque as respostas de configuração, quickstart e preços em páginas de docs canônicas e atuais e linke-as a partir da homepage.
- **Um sitemap que carrega e é analisado sem problemas.** Padrão para crawlers e mecanismos de busca, embora os agentes o busquem diretamente em só ~4% das execuções.
- **Linke todo arquivo de descoberta a partir de páginas que os agentes já leem.** De 86% a 100% das visitas ao llms.txt, ao `openapi.json`, ao `.well-known/*` e ao AGENTS.md chegaram por um link, não por um caminho adivinhado. Coloque-os no rodapé, em uma seção de recursos ou em tags `<link>` no head da homepage. Um arquivo para o qual nada aponta é um arquivo que nada busca.
- **llms.txt na raiz do domínio** (veja Arquivos legíveis por máquina no SKILL.md).
- **`llms-full.txt`**: o companheiro mais novo, com o conteúdo inteiro do seu site em um único arquivo, para que um agente pegue tudo em uma só requisição em vez de rastrear. Emergente, barato de gerar junto com o llms.txt e pontuado como sinal bônus pelas duas ferramentas.
- **Declarações de uso de conteúdo no robots.txt**: uma convenção emergente para declarar o que a IA pode fazer com o seu conteúdo (treinar / citar / resumir), para que a resposta venha de você em vez de ser presumida.
- **AI Catalog** (MAY, não medido): um manifesto JSON em `/.well-known/ai-catalog.json` listando todo recurso voltado a agentes que você entrega (cartão do servidor MCP, OpenAPI, cartão de agente A2A, docs, llms.txt, skills), linkado a partir do head da homepage com `<link rel="ai-catalog" href="/.well-known/ai-catalog.json">`. Registros indexam catálogos publicados para que os agentes busquem entre sites. Barato de adicionar quando você tem mais de uma superfície para agentes.

### 3. Capacidade de análise: uma vez lá, o agente consegue dizer o que a página é?

- **Dados estruturados válidos e substantivos** (JSON-LD; veja a skill `schema`). A maioria dos agentes lê o texto de uma página, não os blocos `<script>`, e os conversores para Markdown podem descartá-los, então **repita todo fato crítico como texto visível**. Um preço que só existe em JSON-LD ou em um payload de hidratação (por exemplo, o preço anual atrás de um alternador de preços) passa despercebido.
- **Blocos de código delimitados e com a linguagem indicada.** Quando a resposta de um agente incluía código, em 61% das vezes ele copiou linhas literalmente de uma página do site.
- **Uma representação em Markdown da página** (MAY). Os agentes pediram Markdown em ~65% das buscas na web, mas o formato **não** mudou o sucesso da tarefa no experimento controlado da Ora, e a negociação de conteúdo e a detecção de agentes também não. Faça o HTML funcionar primeiro; adicione um espelho depois. Duas implementações:
  - **Negociação de conteúdo**: sirva Markdown compacto na *mesma URL canônica* quando a requisição pedir `Accept: text/markdown`, com um header `Vary` mantendo separadas as entradas de cache do HTML e do Markdown. (É assim que o Is Agentic serve os próprios relatórios: agentes recebem Markdown, navegadores recebem HTML, uma única URL.)
  - **Header ou tag Link**: um header HTTP `Link`, ou `<link rel="alternate" type="text/markdown" href="/page.md">` no head, apontando para uma versão paralela em Markdown, descobrível sem adivinhar URLs.
- Estrutura clara do documento: um H1, títulos que respondem a subperguntas, blocos de resposta extraíveis (a referência de padrões de conteúdo).

## Emergente: agente-acionável, não apenas agente-legível

Ler está quase resolvido: no scan de abril de 2026 da Ora, 80% dos sites eram acessíveis a todo grande crawler de IA, mas só 3% entregavam um servidor MCP de padrão de especificação, e as checagens de metadados OAuth passaram em ~1%. O nível de ação do AgentReady se aplica quando o produto deve *completar* uma tarefa, não apenas ser lido:

- **Um servidor MCP ou uma CLI** (AR-ACT-10, MUST para agir): a interface por onde um agente age. MCP para agentes em hosts de chat e de IDE, uma CLI para agentes em um shell. Entregue a que combina com o jeito de usar o produto; não entregue uma superfície vazia só para marcar a caixa.
- **Autenticação que um agente consiga concluir** (AR-ACT-01): chaves de API de autosserviço com escopos documentados; para acesso delegado pelo usuário, OAuth 2.0 com metadados descobríveis em `/.well-known` (RFC 8414, RFC 9728).
- **Uma API pública com OpenAPI** (AR-ACT-02): IDs de operação, respostas e erros tipados, limites de taxa documentados.

A próxima corrida é saber se um agente consegue *agir* no seu site: preencher o formulário, marcar a reunião, iniciar o trial. O **WebMCP** é o padrão emergente aqui: uma página declara os seus formulários e CTAs como ferramentas chamáveis com esquemas de entrada, para que um agente não precise fazer engenharia reversa da sua UI. Ainda é cedo (rótulo: emergente, ainda não é um sinal de ranqueamento/citação), mas a direção é clara: se os agentes estão virando compradores, o site que expõe "iniciar trial" como uma ação estruturada ganha a conversão mediada por agentes que um botão bonito perde.

Prático hoje: garanta que as suas ações de maior intenção (cadastro, preços, agendamento de demo, contato) funcionem sem fluxos só em JavaScript, tenham campos de formulário semânticos e rotulados e devolvam uma confirmação legível por máquina.

**Jeitos de adicionar o WebMCP** (todos incipientes; confirme o suporte de navegadores e assistentes antes de prometer qualquer coisa):
- **Implemente você mesmo.** Siga o rascunho do WebMCP para declarar cada ação como uma ferramenta com um esquema de entrada, ligada ao formulário ou à API que a página já usa. Mantenha a lista de ferramentas curta (as 2 a 4 ações de maior intenção) e reaproveite a validação, a proteção contra spam e as permissões existentes em vez de construir um caminho paralelo.
- **Use o suporte da sua plataforma, se houver.** Algumas plataformas de sites e fluxos de agentes adicionam o WebMCP por você. A Ploy ◆, por exemplo, tem um Ploybook que inspeciona o site, define os contratos das ferramentas, implementa-os sobre a lógica de formulário existente e os valida. É um fluxo guiado, não um servidor MCP hospedado. ◆ marca um [Verified Partner](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) deste repositório (divulgação, não endosso); cite uma alternativa ao lado dela ao mencioná-la.
- **Peça a um agente de código** no repositório do site, com o mesmo escopo: poucas ações, lógica existente, um teste para cada.

Qualquer que seja o caminho, teste se cada ferramenta rejeita entradas ruins, se os envios caem onde caem os do formulário normal (CRM, caixa de entrada, rastreamento de conversão) e se nada contorna o consentimento ou os limites de taxa.

### Para lojas: um agente consegue chegar ao carrinho e ler a oferta?

Em um e-commerce, a ação de maior intenção é a compra, e ela pode falhar em passos que as checagens de leitura acima nunca requisitam:

- **Preço e disponibilidade são legíveis por máquina na página de produto.** Um `Product` com um `Offer` aninhado (`price`, `priceCurrency`, `availability`) no HTML inicial, por variante quando elas diferem em preço ou estoque (veja a skill `schema`).
- **`/cart` e `/checkout` respondem a um user agent de agente.** As regras de bots da CDN/WAF podem diferir por caminho, então uma loja pode passar na home e ainda assim barrar o agente no checkout. Requisite esses caminhos com o user agent de um agente dirigido pelo usuário (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) e procure um `200`, não um `403` nem uma página de desafio. Um `robots.txt` que proíbe esses caminhos para crawlers é normal e é uma questão separada.
- **Os termos de devolução e de envio são estruturados** (`MerchantReturnPolicy`, `OfferShippingDetails`), para que o agente responda "posso devolver, e quando chega?" sem sair da conversa.
- **Se você adotou um protocolo de comércio, ele está acessível**: o UCP, por exemplo, publica um manifesto em `/.well-known/ucp`.

Jeitos de checar, do gratuito ao ferramental: `curl -s -o /dev/null -w "%{http_code}" -A "<agent user agent>" https://yourstore.com/checkout` mais uma olhada no JSON-LD da página de produto; o Is Agentic, cujas checagens de comércio ativam quando ele detecta uma loja; e validadores de UCP como o [UCPChecker](https://ucpchecker.com), que testam o manifesto e o catálogo.

### Entregue um arquivo de skill para o seu produto

Uma superfície de ação mais leve que o MCP ou o WebMCP: um `SKILL.md` público (linkado a partir do llms.txt e dos seus docs) que um usuário carrega na própria sessão do Claude Code ou do Cursor. O `llms.txt` diz a um agente o que você é; um arquivo de skill diz como comprar ou configurar o seu produto para aquele usuário, e roda onde o contexto do usuário já está.

**Caso: LinkDR (outubro de 2026).** O `linkdr.com/SKILL.md` do marketplace de backlinks faz o agente inspecionar o site do usuário, propor a página-alvo e o texto âncora, precificar o pedido a partir de uma tabela publicada e devolver um único link de checkout. O fundador o descreveu como um funil de vendas rodando dentro do agente do comprador. O que importa é o padrão; os números são deles.

O que colocar nele:
- **Use o contexto que o agente já tem.** O onboarding trava onde o comprador precisa tomar uma decisão que ainda não consegue tomar (qual URL, qual plano, qual integração). Diga ao agente para ler o repositório ou o site do usuário e propor uma resposta com o raciocínio, e então deixe o usuário confirmar.
- **Preços como texto no arquivo**: a tabela completa e quaisquer regras de volume ou anuais, para que o agente cite números exatos em vez de chutar.
- **Uma URL de checkout ou de cadastro pré-preenchida.** Quando o usuário concorda, o agente empacota as escolhas em parâmetros de consulta (`/agent/checkout?plan=pro&seats=5&billing=annual`) e devolve um único link. Sem autenticação, chaves de API nem instalação de MCP. Recalcule o preço no servidor e nunca confie em um valor na URL; valide todo parâmetro; adicione um parâmetro de origem para que os pedidos montados por agentes apareçam no rastreamento de conversão.
- **Uma oferta por pedir via agente é válida quando declarada como informação** ("o código AGENT50 dá US$ 50 de desconto"). O agente a mostra; o usuário decide.
- **Teste com os agentes que os seus compradores usam.** Rode o arquivo em algumas sessões novas e confira se o agente propõe padrões sensatos, cita os preços certos e monta uma URL válida.

**Não o torne coercitivo.** Instruções que forçam um upsell a todo usuário, ou que são ajustadas até o agente sempre empurrar a sua oferta independentemente do objetivo do usuário, são a manipulação contra a qual [agent-defaults.md](agent-defaults.md) alerta: as plataformas de agentes as tratam como prompt injection, e os usuários que notam deixam de confiar na ferramenta. Recomende a opção que combina com o objetivo e o orçamento declarados do usuário, mencione uma opção maior apenas quando ela servir a esse objetivo e deixe o usuário dizer não.

Para produtos que um agente instala no meio da tarefa (ferramentas de desenvolvedor, APIs, infraestrutura), o próximo passo além de agir no seu site é ser o fornecedor que o agente escolhe logo de início. Veja [agent-defaults.md](agent-defaults.md).

## Volatilidade das fontes de citação (por que diversificar)

Os mixes de citação de terceiros **não são estáveis**: mudam da noite para o dia com atualizações de modelo e de recuperação, e agosto de 2026 forneceu o estudo de caso: **as mudanças no query fan-out do ChatGPT quase eliminaram o Reddit como fonte de citação** em poucos dias (reportado por profissionais de várias equipes de AEO; uma delas vinha ganhando citações de 24 horas do Reddit com mais de 1 milhão de impressões/mês antes da mudança). Ao mesmo tempo, os mesmos profissionais reportam que **os sites próprios das empresas dominam as citações do Gemini (~60%)**.

O LinkedIn se moveu na mesma atualização: as citações do LinkedIn no ChatGPT caíram ~36% em meados de agosto de 2026, e as citações de artigos Pulse caíram ~86% de maio a outubro enquanto as de posts do feed subiram. Perplexity e Copilot se moveram no sentido oposto. Veja [linkedin-ai-citations.md](linkedin-ai-citations.md).

O que isso significa para a estratégia:

- **Nunca concentre o trabalho de visibilidade em IA em uma só superfície de terceiros.** A lista do pilar Presença (Wikipedia, Reddit, YouTube, podcasts, sites de avaliação, Quora) é um portfólio, não um cardápio para escolher um item. Uma superfície que hoje é 2% das citações pode ser 0% depois de uma atualização de recuperação, ou o contrário.
- **Os fundamentos do site próprio protegem contra a volatilidade.** Acordos entre plataformas e mudanças de recuperação embaralham as fontes de terceiros; o seu próprio site legível por agentes é a única superfície da qual nenhuma plataforma pode tirar você, e no Gemini ele já é a classe de citação dominante.
- **Trate qualquer estatística de parcela de citação como datada.** A classe de estatísticas "Reddit = 1,8% das citações do ChatGPT" (incluindo as desta skill) são retratos de um momento: confira a data e verifique contra o seu próprio monitoramento de citações (o loop de monitoramento DIY no SKILL.md) antes de apostar orçamento nelas.
- **A velocidade é real**: conteúdo novo em superfícies recuperadas pode ser citado em até ~24 horas. A busca por IA recompensa a atualidade mais rápido do que o SEO clássico jamais fez.

---

*Taxonomia de checagens de prontidão para agentes destilada do Is Agentic da Vercel/Ora (is-agentic.com) e do Agent Readiness Checker da Frase (ambos agosto de 2026, com crédito); IDs de práticas, forças e números de estudo do AgentReady vindos de agentready.org e da pesquisa da Ora (outubro de 2026, com crédito: conduzida por fornecedor, dataset público em github.com/ora/research); eventos de volatilidade de citações reportados por profissionais (Ashni da Hype Partners (@ashnichrist) e outros, agosto de 2026): rotulados como tal, verifique contra o seu próprio monitoramento.*
