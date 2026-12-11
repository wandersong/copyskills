# Como a busca por IA funciona

De qual índice cada mecanismo de IA cita, como a citação difere do ranqueamento, a posição oficial do Google em comparação com a de outros mecanismos e o query fan-out. Leia uma vez antes de começar o trabalho de AI SEO.

## Conteúdo
- [O panorama da busca por IA](#o-panorama-da-busca-por-ia)
- [Diferença-chave em relação ao SEO tradicional](#diferença-chave-em-relação-ao-seo-tradicional)
- [A posição oficial do Google vs. a realidade multiplataforma](#a-posição-oficial-do-google-vs-a-realidade-multiplataforma)
- [Query fan-out (busca por IA do Google)](#query-fan-out-busca-por-ia-do-google)

## O panorama da busca por IA

| Plataforma | Como funciona | Seleção de fontes | Confira que você está no índice |
|----------|-------------|----------------|-----------------|
| **Google AI Overviews** | Resume as páginas mais bem ranqueadas | Forte correlação com os rankings tradicionais | Índice do Google (Search Console) |
| **ChatGPT (com busca)** | Pesquisa na web, cita fontes | Puxa de uma faixa mais ampla, não só das mais bem ranqueadas | Um índice baseado no Bing (Bing Webmaster Tools) |
| **Perplexity** | Sempre cita fontes com links | Favorece conteúdo com autoridade, recente e bem estruturado | Índice próprio mais o do Google |
| **Gemini** | Assistente de IA do Google | Puxa do índice do Google + Knowledge Graph | Índice do Google (Search Console) |
| **Copilot** | Busca com IA movida pelo Bing | Índice do Bing + fontes com autoridade | Índice do Bing (Bing Webmaster Tools) |
| **Claude** | Brave Search (quando ativado) | Dados de treinamento + resultados do Brave Search | Índice do Brave (busque em search.brave.com; peça um rastreamento em search.brave.com/submit-url) |

**Confira primeiro o índice.** Um mecanismo não consegue citar uma página que o índice de busca dele não contém, então, antes de qualquer trabalho de conteúdo, confirme que as páginas prioritárias aparecem no índice por trás de cada mecanismo que importa ao usuário. Sites que só enviaram ao Google muitas vezes estão ausentes do Bing e do Brave. Para saber como cada plataforma seleciona fontes e o que otimizar por plataforma, veja [references/platform-ranking-factors.md](platform-ranking-factors.md).

## Diferença-chave em relação ao SEO tradicional

O SEO tradicional faz você ser ranqueado. O AI SEO faz você ser **citado**.

Na busca tradicional, você precisa ranquear na página 1. Na busca por IA, uma página bem estruturada pode ser citada mesmo ranqueando na página 2 ou 3: os sistemas de IA selecionam fontes pela qualidade, estrutura e relevância do conteúdo, não só pela posição no ranking. Bons rankings orgânicos ainda são um dos melhores preditores de visibilidade em IA, então trate a estrutura como uma camada sobre o SEO, não uma substituição.

**Estatísticas críticas** (elas oscilam; reconfira antes de citar a um cliente e desconfie de estatísticas de fornecedores sem fonte ou data):
- Os AI Overviews apareceram em ~48% das consultas que a BrightEdge acompanha (BrightEdge, fev/2026), e o CTR da posição um no desktop caiu ~58% quando havia um (Ahrefs, dados de dez/2025). Ambos são específicos de uma amostra, então não projete a perda de tráfego de um site a partir deles
- Adicionar estatísticas e citações elevou a visibilidade em cerca de 30–40% no estudo GEO original (Aggarwal et al., 2023)

## A posição oficial do Google vs. a realidade multiplataforma

É importante ler isto uma vez antes de fazer qualquer outra coisa.

**A posição do Google** ([guia de otimização para recursos de IA](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)):
> "As melhores práticas de SEO continuam relevantes porque os nossos recursos de IA generativa na Busca do Google se baseiam nos nossos sistemas centrais de ranqueamento e qualidade da Busca."

O Google diz explicitamente que:
- **Nenhuma marcação ou arquivo especial é necessário** para AI Overviews ou AI Mode
- **Não quebre o conteúdo em pedaços para a IA**: escreva para pessoas, organize com títulos e parágrafos normais
- **Não escreva conteúdo separado para a IA**: isso arrisca a política de spam de "abuso de conteúdo em escala"
- **Conteúdo útil, confiável e voltado às pessoas** vence: os mesmos padrões de E-E-A-T da Busca comum
- **Meça nos relatórios de desempenho de IA generativa do Search Console**: cliques, impressões e CTR médio para a Busca (AI Overviews e AI Mode) e o Discover

**Os outros mecanismos de IA (ChatGPT, Claude, Perplexity, Copilot) se comportam de forma diferente:**
- Recompensam ativamente a estrutura extraível: trechos, FAQs, tabelas comparativas, blocos de definição
- Analisam `llms.txt`, páginas de preços estruturadas e arquivos legíveis por máquina quando presentes
- Citam além das páginas mais bem ranqueadas, incluindo Reddit, Wikipedia e sites de avaliação, em um mix que varia por mecanismo

**O que isso significa para o trabalho:**
- Os padrões estruturais desta skill (blocos de resposta de 40–60 palavras, schema de FAQ, tabelas comparativas) ajudam de forma material os **mecanismos de IA que não são do Google**. Também não prejudicam o Google: são apenas uma boa organização normal de conteúdo.
- Para o Google AI Overviews / AI Mode em especial: otimize para pessoas e para a Busca central, ponto. E-E-A-T forte, informação original, HTML semântico, indexabilidade limpa.
- Para ChatGPT/Claude/Perplexity: acrescente por cima a estrutura extraível + llms.txt + arquivos legíveis por máquina. Na dúvida, escreva para pessoas e organize para a clareza; isso agrada aos dois lados.

## Query fan-out (busca por IA do Google)

Os recursos de IA do Google não respondem apenas à única consulta que o usuário digitou: geram **consultas relacionadas e simultâneas** por baixo dos panos e recuperam resultados para cada uma.

O próprio exemplo do Google: um usuário perguntando "como consertar gramados" dispara consultas de fan-out sobre herbicidas, remoção sem químicos, prevenção de ervas daninhas etc. A IA sintetiza o conjunto.

**Implicações:**
- Segmentar uma página por palavra-chave é menos eficaz. Cubra o **cluster temático completo** para ser recuperável também para as variantes do fan-out.
- A intenção de cauda longa importa menos do que a autoridade temática: os sistemas de IA do Google entendem sinônimos e equivalência semântica.
- Uma página que responde de forma abrangente a um tema-pai (com as subperguntas cobertas) será recuperada com mais frequência do que páginas estreitas por consulta.

**Ação**: ao planejar conteúdo, faça um brainstorm das 5 a 10 consultas relacionadas para as quais a IA provavelmente fará o fan-out e garanta que o seu conteúdo (ou o seu site como um todo) as cubra, com uma página responsável por família de fatos (matriz em [references/content-patterns.md](content-patterns.md)).

O ChatGPT também faz fan-out, e você pode extrair as consultas de fundo *literais* dele para o seu nicho via DevTools (método em [references/format-volatility.md](format-volatility.md)). Depois do 5.6, os fan-outs do ChatGPT se afastaram dos modificadores "best/vs/top" rumo a buscas `site:` e "official": use a extração para ver onde estão hoje os fan-outs da sua categoria.
