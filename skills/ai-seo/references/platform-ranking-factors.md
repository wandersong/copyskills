# Como cada plataforma de IA escolhe as fontes

Cada plataforma de busca por IA tem o próprio índice de busca, a própria lógica de ranqueamento e as próprias preferências de conteúdo. Este guia cobre o que importa para ser citado em cada uma.

Fontes citadas ao longo do texto: estudo GEO de Princeton (KDD 2024), estudo de domínios da SE Ranking (nov/2025), modelo de fatores de ranqueamento da Sellm.io e dados de citações da Profound (2025). A maioria é pesquisa de fornecedores com métodos correlacionais.

**Ordem de evidência.** Pese as afirmações nesta ordem: (1) documentação oficial dos mecanismos e orientações para webmasters, (2) experimentos controlados e pesquisa primária, (3) grandes conjuntos de dados observacionais, (4) estudos de caso e comentários de profissionais. Quando a orientação oficial e os dados observacionais conflitarem, siga a documentação para elegibilidade e controles de crawlers e teste a observação. Todo número abaixo é um retrato datado de um sistema em movimento; reconfira antes de citá-lo a um cliente.

## Conteúdo
- [Os fundamentos](#os-fundamentos)
- [Google AI Overviews](#google-ai-overviews)
- [Recursos de agregadores e fornecedores no EEE](#recursos-de-agregadores-e-fornecedores-no-eee)
- [ChatGPT](#chatgpt)
- [Perplexity](#perplexity)
- [Microsoft Copilot](#microsoft-copilot)
- [Claude](#claude)
- [Meta AI e Muse](#meta-ai-e-muse)
- [Permitindo bots de IA no robots.txt](#permitindo-bots-de-ia-no-robotstxt)
- [Por onde começar](#por-onde-começar)

---

## Os fundamentos

Toda plataforma de IA compartilha três requisitos básicos:

1. **O seu conteúdo precisa estar no índice delas**: cada plataforma usa um backend de busca diferente (Google, Bing, Brave ou o próprio). Se você não está indexado, não pode ser citado.
2. **O seu conteúdo precisa ser rastreável para descoberta**: permita o caminho de descoberta de busca relevante pelo robots.txt e pelo WAF; os controles de treinamento de modelos são separados.
3. **O seu conteúdo precisa ser extraível**: os sistemas de IA puxam trechos, não páginas. Estrutura clara e parágrafos autossuficientes vencem.

Além do básico, cada plataforma pesa sinais diferentes. Eis o que importa e onde.

---

## Google AI Overviews

Os Google AI Overviews puxam do índice do próprio Google e se apoiam muito nos sinais de E-E-A-T (Experiência, Expertise, Autoridade, Confiabilidade). A BrightEdge os mediu em cerca de 48% das consultas que acompanha em fevereiro de 2026, com grandes variações por setor (a maioria das consultas de tecnologia B2B e de saúde, poucas de compras).

**O que torna o Google AI Overviews diferente:** eles já têm os seus sinais de SEO tradicional: backlinks, autoridade de página, relevância temática. A camada adicional de IA acrescenta uma preferência por conteúdo com fontes citadas e dados estruturados. O estudo GEO (Aggarwal et al., 2023) achou que adicionar citações, quotations e estatísticas elevou a visibilidade em cerca de 30–40% na métrica dele; exemplos individuais no artigo mostram saltos muito maiores, mas não são típicos nem aditivos.

**Os AI Overviews não reciclam apenas o Top 10 tradicional.** Alguns estudos colocaram a sobreposição entre as fontes dos AI Overviews e os resultados orgânicos convencionais em apenas ~15%, embora os números variem muito por estudo, data e conjunto de consultas. Páginas que não chegariam à página 1 ainda podem ser citadas com respostas claras e extraíveis. Mesmo assim, os profissionais constatam de forma consistente que melhores rankings orgânicos significam melhor visibilidade em IA, então não trate a estatística de baixa sobreposição como licença para pular o SEO.

**No que focar:**
- O schema markup dá aos AI Overviews contexto estruturado (Article, HowTo, Product). É uma alavanca entre várias, e o Google diz que nenhuma marcação especial é necessária para os recursos de IA. O Google limitou os rich results de FAQ a sites governamentais e de saúde em 2023, então não prometa um ganho de IA com o schema de FAQPage
- Construa autoridade temática com clusters de conteúdo e forte linkagem interna
- Inclua citações nomeadas e com fonte no seu conteúdo (não só afirmações)
- Bios de autores com credenciais reais importam: o E-E-A-T tem peso grande
- Entre no Knowledge Graph do Google sempre que possível (um verbete correto na Wikipedia ajuda)
- Mire padrões de consulta "como fazer" e "o que é": são os que mais disparam AI Overviews

**Fique de olho no OKF.** Em junho de 2026 o Google apresentou o [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing), uma especificação em markdown para pacotes de site legíveis por agentes. Não há sinal confirmado de que os AI Overviews o considerem hoje, mas a especificação está publicada, o repositório do GitHub fica sob `GoogleCloudPlatform` e ele é entregue dentro do Knowledge Catalog. Para jogadas de "registrar cedo" na camada de protocolo, tem o mesmo formato que a adoção antecipada do schema.org teve há uma década. Veja **Arquivos legíveis por máquina para agentes de IA** no `SKILL.md` principal para saber como gerar e servir um pacote.

---

## Recursos de agregadores e fornecedores no EEE

**Conferido em 6 de dezembro de 2026.** A orientação do Google de 4 de dezembro sobre [agregadores](https://developers.google.com/search/docs/appearance/aggregator-feature) e [fornecedores](https://developers.google.com/search/docs/appearance/supplier-feature) estende essas unidades ao AI Mode e aos AI Overviews **para usuários no EEE**, onde esses recursos de IA estão disponíveis. Os agregadores aprovados ainda precisam dos requisitos relevantes de elegibilidade/dados; os fornecedores precisam cumprir os requisitos de participação. Isso não garante colocação. Unidades padrão de agregador/fornecedor também existem na África do Sul, mas a extensão documentada para IA é só do EEE.

**Controle versus visibilidade:** a elegibilidade nessas unidades de IA exige inclusão nos recursos de IA generativa da Busca. O [controle do Search Console](https://support.google.com/webmasters/answer/16908024) está disponível no mundo todo desde 31 de agosto de 2026; a mudança de dezembro não introduziu uma exclusão (opt-out) separada só para o EEE. Em Configurações → IA generativa da Busca, excluir a propriedade remove os links e o conteúdo dela dos recursos de IA cobertos, incluindo AI Overviews, AI Mode e IA generativa no Discover, e impede que o conteúdo fundamente (grounding) essas respostas. Isso dá controle sobre esse uso ao custo de abrir mão das impressões e do tráfego dele. A demais inclusão/ranqueamento na Busca não é afetada, e o controle não rege o treinamento.

Antes de recomendar uma mudança, confira a herança entre propriedades pai/filha e o escopo de URLs afetado. Registre a configuração atual e a linha de base de impressões de IA, cliques e conversões posteriores. Explique o trade-off de visibilidade ao responsável e combine o escopo pretendido antes de mudar. Mantenha separadas as escolhas de treinamento sob `Google-Extended`.

---

## ChatGPT

A busca na web do ChatGPT puxa de um índice baseado no Bing, e a OpenAI roda o próprio crawler de busca (`OAI-SearchBot`). Ele combina isso com o seu conhecimento de treinamento para gerar respostas e depois cita as fontes da web em que se apoiou.

**O que torna o ChatGPT diferente:** a autoridade de links tem forte correlação com a citação. O estudo da SE Ranking com 129.000 domínios (nov/2025) achou que os domínios de referência foram o preditor individual mais forte: sites com até 2.500 domínios de referência tiveram em média 1,6–1,8 citação, sites com mais de 350.000 tiveram 8,4, e as citações quase dobraram acima de cerca de 32.000. É uma correlação, e as grandes marcas têm tanto links quanto todo o resto.

**A atualidade é um grande diferencial.** Vários estudos de fornecedores reportam que páginas atualizadas recentemente ganham várias vezes mais citações do ChatGPT do que as defasadas. Os multiplicadores variam por estudo e nenhum é bem documentado, então trate a atualidade como uma forte tendência e não faça previsões com um único multiplicador.

**A adequação conteúdo-resposta é o que mais importa entre os sinais no nível da página.** A Sellm.io treinou um modelo com mais de 400.000 URLs em 10.000 consultas (estudo de fornecedor sem data) e achou que o quanto a substância e a estrutura de uma página combinam com a própria resposta do ChatGPT foi o preditor mais forte de citação, bem à frente da autoridade de domínio e da estrutura on-page. Escreva a resposta direta que a pergunta merece e você tem mais chance de ser a fonte que ele cita.

**Onde o ChatGPT olha além do seu site:** nos dados da Profound de ago/2024 a jun/2025 (680 milhões de citações), a Wikipedia ficou com 7,8% das citações do ChatGPT, o Reddit com 1,8% e a Forbes com 1,1%. Essas parcelas mudaram desde então: as mudanças de recuperação do ChatGPT de agosto de 2026 quase eliminaram o Reddit como fonte (veja a seção de volatilidade em [agent-readiness.md](agent-readiness.md)). Os sites de empresas ficaram com a maioria das citações no conjunto de dados mais recente da Profound (veja [citations-vs-recommendations.md](citations-vs-recommendations.md)), e as menções de terceiros ainda moldam as recomendações.

**No que focar:**
- Invista em links conquistados e autoridade; os domínios de referência foram o correlato mais forte no estudo da SE Ranking
- Atualize o conteúdo competitivo pelo menos mensalmente
- Estruture o seu conteúdo do jeito que o ChatGPT estrutura as respostas dele (conversacional, direto, bem organizado)
- Inclua estatísticas verificáveis com fontes nomeadas
- Hierarquia de títulos limpa (H1 > H2 > H3) com títulos descritivos

---

## Perplexity

O Perplexity sempre cita as fontes com links clicáveis, o que o torna a plataforma de busca por IA mais transparente. Ele combina o próprio índice com o do Google e passa os resultados por várias etapas de reranqueamento: recuperação inicial por relevância, depois pontuação por fatores tradicionais de ranqueamento e depois uma avaliação de qualidade baseada em ML que pode descartar conjuntos inteiros de resultados que não atingem os limiares de qualidade.

**O que torna o Perplexity diferente:** é o mecanismo de busca por IA mais "orientado à pesquisa", e o comportamento de citação dele reflete isso. Análises de terceiros (2025, não confirmadas pelo Perplexity) reportam listas curadas de domínios com autoridade (Amazon, GitHub, grandes sites acadêmicos) que recebem impulsos de ranqueamento, e um fator de decaimento temporal que dá ao conteúdo novo uma chance real de citação.

**O Perplexity tem preferências de conteúdo próprias:**
- **FAQ Schema (JSON-LD)**: páginas com dados estruturados de FAQ são citadas de forma perceptivelmente mais frequente
- **Documentos PDF**: PDFs acessíveis publicamente (whitepapers, relatórios de pesquisa) são priorizados. Se você tem conteúdo em PDF com autoridade atrás de um formulário, considere tornar uma versão pública.
- **Velocidade de publicação**: a frequência com que você publica importa mais do que o direcionamento por palavras-chave
- **Parágrafos autossuficientes**: o Perplexity prefere parágrafos atômicos e semanticamente completos que ele extrai com limpeza

**No que focar:**
- Permita o PerplexityBot no robots.txt
- Implemente o schema FAQPage em qualquer página com conteúdo de perguntas e respostas
- Hospede recursos em PDF publicamente (whitepapers, guias, relatórios)
- Adicione o schema Article com carimbos de data de publicação e modificação
- Escreva em parágrafos claros e autossuficientes que funcionem como respostas independentes
- Construa autoridade temática profunda no seu nicho específico

---

## Microsoft Copilot

O Copilot está embutido no ecossistema da Microsoft: Edge, Windows, Microsoft 365 e Bing Search. Ele depende inteiramente do índice do Bing, então se o Bing não indexou o seu conteúdo, o Copilot não consegue citá-lo.

**O que torna o Copilot diferente:** a conexão com o ecossistema da Microsoft cria oportunidades únicas de otimização. O Copilot cita muito o LinkedIn (as citações dele ao LinkedIn mais que dobraram de maio a outubro de 2026 e correspondem a cerca de 6,5× as citações dele ao Reddit, segundo dados da Ahrefs), e o conteúdo do GitHub também é um encaixe natural. O Copilot também dá mais peso à velocidade da página: tempos de carregamento abaixo de 2 segundos são um limiar claro.

**No que focar:**
- Envie o seu site ao Bing Webmaster Tools (muitos sites só enviam ao Google Search Console)
- Leia o relatório **AI Performance** dele (beta desde fevereiro de 2026): com que frequência as suas páginas são citadas nas respostas de IA do Copilot e do Bing, mais as **grounding queries** que o Bing usou para recuperá-las. As grounding queries são a interpretação do Bing para a requisição, não o que o usuário digitou, então mostram o que o mecanismo está de fato buscando. Sem dados de cliques e sem mapeamento de uma consulta para uma citação específica.
- Use o protocolo IndexNow para indexar mais rápido conteúdo novo e atualizado
- Otimize a velocidade da página para menos de 2 segundos
- Escreva definições de entidade claras: quando o seu conteúdo define um termo ou conceito, torne a definição explícita e extraível
- Construa presença no LinkedIn (artigos, posts e uma página de empresa completa; veja [linkedin-ai-citations.md](linkedin-ai-citations.md)) e no GitHub, se for relevante
- Garanta que o Bingbot tenha acesso total de rastreamento

---

## Claude

O Brave Search foi reportado como adicionado à lista de subprocessadores da Anthropic para a busca na web em março de 2025 (TechCrunch, Simon Willison), e testes independentes casaram as citações do Claude com os resultados do Brave. A Anthropic não documenta o Brave como a única fonte e roda o próprio crawler de busca (`Claude-SearchBot`), então trate a visibilidade no Brave como um forte sinal a conferir, não o quadro todo.

**O que torna o Claude diferente:** o Claude é extremamente seletivo no que cita. Embora processe quantidades enormes de conteúdo, a taxa de citação dele é muito baixa: ele busca o conteúdo mais factualmente correto e bem fundamentado sobre um dado tema. Conteúdo rico em dados, com números específicos e atribuição clara, rende de forma significativamente melhor do que conteúdo de propósito geral.

**No que focar:**
- Verifique se o seu conteúdo aparece nos resultados do Brave Search (busque a sua marca e os termos-chave em search.brave.com)
- Se estiver ausente, peça um rastreamento em search.brave.com/submit-url. Isso só avisa o crawler do Brave: não há console de webmaster nem envio de sitemap, então confira as referências de search.brave.com no seu analytics para ver se funcionou
- Decida separadamente se vai permitir o `Claude-SearchBot` para descoberta de busca, o `Claude-User` para recuperação dirigida pelo usuário e o `ClaudeBot` para potencial treinamento de modelos
- Maximize a densidade factual: números específicos, fontes nomeadas, estatísticas datadas
- Use estrutura clara e extraível com títulos descritivos
- Cite fontes com autoridade no seu conteúdo
- Busque ser a fonte mais factualmente precisa sobre o seu tema: o Claude recompensa a precisão
- Não conte com listas "melhores X" em que você mesmo se ranqueia. Em um teste ao vivo (set/2026), o Claude observou que os resultados de uma consulta "melhor [categoria]" eram dominados por fornecedores que se ranqueiam em 1º e se apoiou em prêmios com júri e na reputação entre profissionais

---

## Meta AI e Muse

O Meta AI responde a perguntas no Facebook, Instagram, WhatsApp, Messenger e nos óculos da Meta. O Muse, o agente pessoal da Meta construído sobre o modelo Muse Spark, foi lançado em setembro de 2026 e age pelo usuário: conecta-se a apps, recomenda produtos e os compra. O Muse consegue pesquisar o catálogo completo de produtos da Shopify e finalizar compras com Link by Stripe, Shop Pay e PayPal, além de conectores de varejo como Walmart, Best Buy, Sephora e Wayfair (TechCrunch, set/2026). A Meta oferece o Muse de graça e espera ganhar uma taxa sobre as transações, então as compras são a superfície a observar.

A Meta não documentou qual índice de busca o Meta AI usa nem como escolhe as fontes. Testes práticos iniciais acharam o Muse pouco confiável em tarefas de compras (Tom's Guide e CNN, set/2026). Trate como não verificadas as afirmações de profissionais sobre "ranquear no Muse".

**No que focar:**
- Permita o `meta-webindexer`. A Meta diz que ele rastreia para melhorar os resultados de busca do Meta AI e para que a Meta possa citar e linkar o seu conteúdo. Decida separadamente sobre o `meta-externalagent` (treinamento)
- Para produtos físicos, garanta que os dados do seu catálogo Shopify estejam completos e atuais: títulos, atributos, variantes, preço e disponibilidade (veja [multilingual-and-commerce.md](multilingual-and-commerce.md))
- Aplique o básico de legibilidade por agentes da seção Experiências com agentes do SKILL.md, já que o Muse lê e age em páginas pelo usuário
- Teste com prompts reais no app do Meta AI e registre os resultados com datas; não há relatório de citações da Meta em que se apoiar

---

## Permitindo bots de IA no robots.txt

Não copie uma única lista de permissão genérica. Escolha os controles pela finalidade documentada e confira também as regras de WAF e CDN, além do `robots.txt`.

```text
# Automatic search discovery
User-agent: Bingbot
User-agent: Googlebot
User-agent: OAI-SearchBot
User-agent: PerplexityBot
User-agent: Claude-SearchBot
User-agent: meta-webindexer
Allow: /

# Potential model training (publisher choice shown as disallow)
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: meta-externalagent
Disallow: /

# Gemini model training and grounding (publisher choice shown as disallow)
User-agent: Google-Extended
Disallow: /
```

Os fetchers acionados pelo usuário, como `ChatGPT-User`, `Claude-User` e `Perplexity-User`, são separados da descoberta automática. O comportamento dos fornecedores pode diferir: a OpenAI diz que as regras do `robots.txt` podem não valer para o `ChatGPT-User`, e a Perplexity diz que o `Perplexity-User` em geral as ignora porque essas buscas são solicitadas pelo usuário; a Meta diz que o `meta-externalfetcher` pode contorná-las. A Meta também roda o `facebookexternalhit` para as prévias de link quando uma URL é compartilhada nos apps dela; deixe-o permitido, senão os links compartilhados perdem o título e a imagem. Use o `OAI-SearchBot`, não o `ChatGPT-User`, para gerenciar a inclusão na ChatGPT Search. O `Google-Extended` é um token de produto independente, não um crawler HTTP separado; o Google diz que ele controla certos usos de treinamento e grounding do Gemini e não afeta a inclusão nem o ranqueamento na Busca do Google.

Verifique os nomes e as consequências atuais na documentação mantida pelos fornecedores: [OpenAI](https://developers.openai.com/api/docs/bots), [Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers), [Anthropic](https://privacy.anthropic.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), [Meta](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers) e [Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers).

Para a implementação, inspecione primeiro o `/robots.txt` manualmente. Auxiliares opcionais incluem a documentação de crawlers de cada fornecedor e ferramentas de teste de robots.txt.

---

## Por onde começar

Se você está otimizando para a busca por IA pela primeira vez, concentre o esforço onde o seu público realmente está:

**Comece pelo Google AI Overviews**: eles alcançam mais usuários (cerca de 48% das consultas acompanhadas pela BrightEdge, fev/2026) e você provavelmente já tem as bases de SEO do Google. Adicione schema markup, inclua fontes citadas no seu conteúdo e fortaleça os sinais de E-E-A-T.

**Depois, o ChatGPT**: é a ferramenta de busca por IA independente mais usada por públicos de tecnologia e negócios. Foque na atualidade (atualize o conteúdo mensalmente), na autoridade de domínio e em combinar a estrutura do seu conteúdo com o jeito como o ChatGPT formata as respostas.

**Depois, expanda para o Perplexity**: especialmente valioso se o seu público inclui pesquisadores, early adopters ou profissionais de tecnologia. Adicione FAQ schema, publique recursos em PDF e escreva em parágrafos claros e autossuficientes.

**Copilot, Claude e Meta AI são menor prioridade**, a menos que o seu público tenda para enterprise/Microsoft (Copilot), desenvolvedor/analista (Claude) ou compras de consumo nos apps da Meta (Meta AI e Muse). Mas os fundamentos (conteúdo estruturado, fontes citadas, schema markup) ajudam em todas as plataformas.

**Ações que ajudam em todo lugar:**
1. Defina uma política de robots explícita e específica por finalidade: permita os crawlers de descoberta relevantes e decida separadamente o treinamento e a recuperação acionada pelo usuário
2. Implemente schema markup (FAQPage, Article, Organization, no mínimo)
3. Inclua estatísticas com fontes nomeadas no seu conteúdo
4. Atualize o conteúdo regularmente: mensalmente nos temas competitivos
5. Use uma estrutura de títulos clara (H1 > H2 > H3)
6. Mantenha o tempo de carregamento da página abaixo de 2 segundos
7. Adicione bios de autores com credenciais
