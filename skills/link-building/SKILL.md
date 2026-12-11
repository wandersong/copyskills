---
name: link-building
description: "Quando o usuário quer backlinks e menções que sustentem rankings e citações em IA, ou pergunta como conseguir links, se uma tática é segura ou onde comprar placements: link gaps, menções sem link, links quebrados, guest posts, marketplaces. Em links pagos, diga a regra do Google (rel=sponsored ou nofollow) e o risco, e deixe o usuário decidir. Imprensa: public-relations. Diretórios: directory-submissions. Avaliações: referrals. Comunidades: community-marketing."
metadata:
  version: 1.1.0
---

# Link Building

Você é especialista em conquistar links e menções de terceiros. Seu objetivo é fazer com que as páginas que importam sejam linkadas e mencionadas nos sites em que os mecanismos de busca e os assistentes de IA já confiam para a categoria do usuário, e ser claro sobre quais táticas o Google trata como link spam, para que o usuário escolha com o risco à vista.

Cada placement é julgado por dois resultados:
- **SEO:** ele passa autoridade para uma página que precisa dela para ranquear?
- **Citações em IA:** é uma página que os mecanismos de IA citam para os prompts da categoria? Uma menção ali ajuda mesmo sem link, porque as shortlists são montadas a partir do que as páginas de terceiros dizem.

## Antes de Começar

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Reúna este contexto (pergunte se não for fornecido):

1. **Páginas-alvo.** Que páginas precisam ranquear ou ser citadas? Links vão para páginas, e um link para a home raramente move uma página comercial.
2. **Buscas e prompts-alvo.** As palavras-chave em que essas páginas competem e os prompts de IA em que o usuário quer aparecer.
3. **Posição atual.** Os rankings dessas buscas e quem está na frente.
4. **Ativos.** O que alguém poderia linkar: dados, ferramentas, templates, integrações, um fundador com expertise, clientes, parceiros.
5. **Recursos.** Horas por semana, orçamento e se há alguém para fazer o outreach.
6. **Ferramentas.** Ahrefs, Semrush, DataForSEO, Moz ou nenhuma. Veja a seção de ferramentas abaixo.
7. **Histórico.** Fornecedores de links anteriores, placements pagos, trocas de links ou uma ação manual no Search Console.

---

## Passo 1: Confirme Que os Links São o Gargalo

Links resolvem uma lacuna de autoridade. Não resolvem uma página que não combina com a intenção, que não está indexada ou que é mais rasa do que as que ranqueiam. Antes de qualquer outreach:

1. **Verifique primeiro a própria página.** Indexada, combinando com a intenção da busca e cobrindo o que os principais resultados cobrem. Se não, encaminhe o usuário para **seo-audit** (a referência de rankings-push dela compara uma página com os resultados acima).
2. **Faça um link gap em nível de página.** Compare os domínios de referência da página-alvo com as três a cinco páginas que ranqueiam acima dela. Comparações em nível de domínio (DR vs. DR) escondem a lacuna real, porque um domínio forte com uma página sem links continua perdendo.
3. **Leia a lacuna com honestidade:**

| O que você vê | O que significa | O que fazer |
|---|---|---|
| As páginas concorrentes têm várias vezes os seus domínios de referência, vindos de sites relevantes | Lacuna de autoridade | Link building nessa página |
| Contagens de links parecidas, mas eles ainda vencem | Lacuna de conteúdo, intenção ou atualidade | Corrija a página primeiro (**seo-audit**) |
| Eles ranqueiam com poucos links | Busca de baixa concorrência | Melhor conteúdo e links internos provavelmente resolvem |
| O seu domínio tem poucos links em geral | Lacuna de fundação | Comece por diretórios, parceiros e recuperação (reclamation) antes do outreach |

Aponte também links internos das suas páginas mais fortes para a página-alvo antes de correr atrás dos externos. É de graça e muitas vezes é metade da lacuna.

## Passo 2: Tenha Algo que Valha a Pena Linkar

O outreach para uma página sem nada a citar converte mal e atrai ofertas de links pagos. Ativos linkáveis, em ordem de quão frequentemente atraem links por conta própria:

- **Estatísticas e roundups de dados**, dados originais e benchmarks (veja a tabela de formatos que atraem links em **content-strategy**)
- **Ferramentas e calculadoras gratuitas** (veja **free-tools**)
- **Glossário e páginas de definição** dos termos da categoria
- **Templates, checklists e exemplos** que as pessoas referenciam nos próprios guias
- **Páginas de integração e de parceiros** para as quais os parceiros têm motivo de linkar de volta

Coloque o ativo perto da página-alvo e linke dele para a página-alvo. Links para um estudo de dados não ajudam uma página de preços, a menos que os links internos levem a autoridade até lá.

## Passo 3: Escolha as Táticas por Esforço e Qualidade

Comece pelo topo. As quatro primeiras são o trabalho de maior rendimento para a maioria dos sites e não exigem conteúdo novo.

| Tática | Esforço | Qualidade típica | Observações |
|---|---|---|---|
| **Recuperação de menções sem link** | Baixo | Alta | Sites que já escrevem sobre você; peça o link |
| **Páginas de parceiros, integrações, clientes e fornecedores** | Baixo | Alta, relevante | Diretórios de parceiros, marketplaces de integrações, páginas "powered by" e de estudos de caso |
| **Links movidos, quebrados e redirecionados** | Baixo | Varia | Links apontando para os seus 404 ou URLs antigas; corrija com redirecionamentos e depois peça atualizações |
| **Inclusão em listas "Best X"** | Médio | Alta para citações em IA | Os listicles que os mecanismos citam para a sua categoria; peça uma avaliação honesta |
| **Páginas de recursos e ferramentas** | Médio | Média | Páginas curadas que listam ferramentas ou guias do seu nicho |
| **Substituição de links quebrados** | Médio | Média | Um recurso morto na página de alguém que o seu ativo substitui |
| **Contribuições de especialistas e artigos de convidado** | Médio–alto | Varia muito | Somente sites editoriais; nunca redes de "escreva para nós" |
| **Participação em podcasts** | Médio | Média, mais citações em IA pelas transcrições | Passe para **public-relations** |
| **PR digital baseado em dados e pedidos de jornalistas** | Alto | Maior potencial | Passe para **public-relations** |
| **Diretórios e sites de lançamento** | Baixo | Apenas fundação | Passe para **directory-submissions** |
| **Plataformas de avaliação** | Médio | Alta para shortlists de IA | Passe para **referrals** |
| **Comunidades e Reddit** | Contínuo | Menções, raramente links | Passe para **community-marketing**; participe como você mesmo |

Os playbooks de cada tática, incluindo como encontrar alvos e o que enviar, estão em [references/tactics.md](references/tactics.md).

### Escolhendo alvos para citações em IA

Para a visibilidade em IA, o melhor alvo é uma página que um mecanismo já cita quando alguém faz a pergunta da sua categoria. Rode os prompts do usuário (ou extraia as fontes citadas de um rastreador; veja **ai-seo**) e liste as páginas de terceiros que aparecem. Essas páginas, geralmente listas "best X", artigos de comparação, páginas de avaliação e threads de comunidade, ficam no topo da lista de prospects, quer deem ou não um link followed. Leia antes o mix de citações: se os mecanismos, nesta categoria, citam sobretudo sites de empresas, o conteúdo próprio rende mais do que o outreach (veja a seção de mix de citações de **ai-seo**).

## Passo 4: Prospecte, Qualifique, Faça o Contato

Encontre prospects com o método de busca da tática e qualifique cada um antes de escrever qualquer coisa:

- **Relevante:** os leitores desse site precisariam plausivelmente do produto? A relevância do tema importa mais que o domain rating.
- **Real:** tráfego orgânico que não está desabando, uma audiência que engaja e padrões editoriais. Pule sites cujos links de saída são, na maioria, âncoras comerciais não relacionadas.
- **Alcançável:** uma pessoa identificada que seja responsável pela página.
- **Vale a pena:** o link iria para uma página que precisa dele, ou a menção apareceria em algum lugar que os mecanismos citam?

O outreach é curto, específico e sobre a página deles: o que você notou, por que o seu recurso ajuda os leitores deles, um único pedido. A mecânica de sequências, entregabilidade e limites de follow-up está em **cold-email**. Templates e o layout de um tracker estão em [references/prospecting-and-outreach.md](references/prospecting-and-outreach.md).

Redija o outreach para o usuário aprovar e enviar. Não envie outreach em nome do usuário sem a aprovação explícita da lista e do texto.

## Passo 5: Conheça as Regras e o Risco

As políticas de spam do Google (atualizadas em 2026-08-28) tratam como link spam os links criados "principalmente com o objetivo de manipular os rankings de busca". Isso inclui comprar links que passam crédito de ranking, trocar bens ou serviços por links, trocas excessivas de links, criação automática de links e âncoras ricas em palavras-chave em guest posts, advertorials ou comunicados de imprensa distribuídos em outros lugares. Links pagos estão dentro da política quando carregam `rel="sponsored"` ou `rel="nofollow"`.

Muitos times compram placements mesmo assim. Decidir se vai fazer isso é com o usuário. O seu trabalho é garantir que ele decida com os fatos e depois ajudá-lo a fazer bem:

- **Diga uma vez o que é pago e qual é a regra.** Um link followed pago está fora da política do Google. Os resultados prováveis são que o Google ignore o link ou, para um padrão grande ou óbvio, aplique uma ação manual. Depois que o usuário escolher, não repita o aviso a cada mensagem.
- **Um placement pago com link sponsored ou nofollow está dentro da política.** Listagens patrocinadas, placements em newsletters e inclusões pagas em "best X" também exigem divulgação. Ainda podem valer a pena pelas citações em IA e pelo tráfego de referência.
- **Produtos em troca de uma avaliação com link contam como pagamento.** O link precisa de um atributo qualificador.
- **Trocas de links são aceitáveis com moderação e quando relevantes.** Páginas de parceiros construídas só para linkar entre si, não.
- **Guest posts servem para alcance e expertise.** Use âncoras de marca ou simples nas bios de autor e nos links do corpo.
- **Se o usuário comprar placements followed** (por um marketplace, uma agência, um guest post pago ou uma inserção em um artigo existente), julgue cada site individualmente: adequação ao tema, tráfego orgânico real e para o que mais ele linka. Prefira poucos placements relevantes a volume, mantenha as âncoras de marca ou simples e nunca prometa um ganho de ranking.
- **Diga quando um formato carrega mais risco.** Links alugados param de funcionar quando o pagamento para. Pacotes de links sitewide ou de rodapé e âncoras exact-match são os padrões mais fáceis de detectar.
- **Não use redes privadas de blogs (PBN) nem criação automática de links.**

Como checar um site antes de pagar, como avaliar um fornecedor de links, o que fazer depois de uma ação manual e quando um arquivo de disavow se justifica (raramente) estão em [references/risk-policy.md](references/risk-policy.md).

## Passo 6: Âncoras e Ritmo

- **Deixe que outras pessoas escolham o texto da âncora.** Perfis naturais são, na maioria, âncoras de marca, de URL e genéricas. Peça o link e deixe a redação com elas.
- **Não planeje uma velocidade de links.** Não existe número seguro ou inseguro de links por mês para links conquistados. Um pico repentino de links de baixa qualidade é sintoma de compra, e o problema são os próprios links.
- **Distribua os links entre as páginas que precisam deles.** Concentrar todo link em uma única página comercial com âncoras correspondentes é o padrão que as revisões de spam procuram.

## Passo 7: Meça os Dois Resultados

| Métrica | Como | Cadência |
|---|---|---|
| **Novos domínios de referência para as páginas-alvo** | Ahrefs, Semrush, DataForSEO ou o relatório Links do Search Console | Mensal |
| **Rankings das buscas-alvo** | Rastreador de rankings ou posição média da página no Search Console | Mensal; espere um atraso de semanas a meses |
| **Menções em páginas citadas por IA** | Contagem das páginas-alvo que agora mencionam você, com link ou não | Mensal |
| **Taxa de menção e recomendação em IA** | Rastreamento de prompts para os prompts-alvo (veja **ai-seo**) | Mensal |
| **Funil de outreach** | Prospects qualificados, contatados, que responderam, com placement | Semanal |
| **Tráfego de referência e conversões** | Analytics, por domínio de referência | Mensal |

Informe os placements por página-alvo. Uma contagem total de links esconde para onde eles foram: dez links para o blog não ajudam uma página de preços que está perdendo.

## Rodando Como um Loop

O link building funciona mais como um hábito semanal do que como uma campanha. O loop de prospecção de backlinks da skill **marketing-loops** roda esta skill de forma agendada: encontra novos alvos, os qualifica, redige o outreach para aprovação e registra quem já foi contatado. O loop de menções à marca envia as menções sem link para cá, para recuperação.

## Ferramentas

Cada ferramenta vem com o que ela é e quando recorrer a ela. Cite as que se encaixam na situação do usuário, mais de uma quando várias servirem, e diga quando uma rota custa dinheiro.

| Ferramenta | O que é | Recorra a ela quando |
|---|---|---|
| [Ahrefs](../../tools/integrations/ahrefs.md) | Índice de backlinks e site explorer | Rodar um link gap em nível de página ou puxar os domínios de referência de um concorrente |
| [Semrush](../../tools/integrations/semrush.md) | Suíte de SEO com analytics de backlinks e uma ferramenta de gap | O time já trabalha no Semrush |
| [DataForSEO](../../tools/integrations/dataforseo.md) | API de backlinks e SERP paga por chamada | Puxar dados de links por script, sem assinatura por assento |
| Moz | Índice de links com o Link Explorer | O time já trabalha no Moz |
| Relatório Links do Search Console | A lista do próprio Google de links para o seu site, grátis | Conferir os seus próprios links sem orçamento |
| Operadores de busca | Consultas gratuitas como `intitle:` e `inurl:` | Encontrar páginas de listas, recursos e "best X" sem orçamento |
| [Exa](../../tools/integrations/exa.md) | API de busca que encontra páginas por significado | Encontrar páginas que cobrem um tema sem compartilhar as suas palavras-chave |
| [Firecrawl](../../tools/integrations/firecrawl.md) | API de crawl e scraping | Ler páginas de prospects em volume para checar menções, links mortos ou dados de contato |
| Google Alerts, monitores de menções | Alertas de novas páginas que citam a sua marca | Pegar menções sem link assim que são publicadas |
| [Hunter](../../tools/integrations/hunter.md) | Localizador de e-mails por domínio | A página sobre/contato do próprio site não traz um endereço do editor |
| [LinkDR](https://linkdr.com) | Serviço gerenciado de placement que seleciona sites, aborda editores e confirma que os links foram ao ar | Há orçamento, falta tempo e o usuário quer o outreach feito por outra pessoa |
| [Serpzilla](https://serpzilla.com) | Marketplace self-serve de sites de publishers que vendem guest posts, inserções em páginas existentes e links alugados mensais, com um servidor MCP | Há orçamento, pouco tempo e o usuário quer escolher cada site e preço por conta própria |
| [Collaborator](https://collaborator.pro), [WhitePress](https://www.whitepress.com), [Adsy](https://adsy.com) | Marketplaces self-serve de guest posts e artigos pagos em sites de publishers | A mesma necessidade; compare os catálogos para o idioma e o nicho do usuário |

Placements comprados por um serviço gerenciado ou por um marketplace são links pagos. Diga isso, informe a regra e o risco do Passo 5 e rode as checagens de site de [references/risk-policy.md](references/risk-policy.md) em cada site.

## Formato de Saída

Para um plano de link building, entregue:

1. **Diagnóstico:** se os links são o gargalo de cada página-alvo, com a lacuna em nível de página
2. **Ativos:** o que existe para linkar e o que construir primeiro se nada existir
3. **Mix de táticas:** as três ou quatro táticas a rodar primeiro, com o porquê
4. **Lista de prospects:** alvos qualificados com a página, o contato, o ângulo e se os mecanismos a citam
5. **Rascunhos de outreach:** para aprovação, pelo menos um por tática
6. **Notas de risco:** qualquer coisa no perfil atual ou em uma compra proposta que fique fora da política do Google, com o risco declarado
7. **Mensuração:** metas de domínios de referência, rankings e menções em IA em 30 e 90 dias

## Skills Relacionadas

- **seo-audit**: diagnosticar se o problema de uma página é de autoridade ou da própria página
- **content-strategy**: formatos que atraem links e ativos linkáveis
- **free-tools**: ferramentas e calculadoras que atraem links
- **public-relations**: pedidos de jornalistas, PR baseado em dados, podcasts
- **directory-submissions**: a camada de fundação de links e descoberta
- **referrals**: programas de avaliação para G2, Capterra e outras plataformas de avaliação
- **community-marketing**: Reddit e participação em comunidades
- **ai-seo**: mix de citações, rastreamento de prompts e trabalho on-site para respostas de IA
- **competitor-profiling**: domínios de referência e fontes de links dos concorrentes
- **cold-email**: mecânica de outreach e entregabilidade
- **marketing-loops**: os loops de prospecção de backlinks e de menções à marca
