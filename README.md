# copyskills: skills de marketing e copy em português para agentes de IA

53 skills de marketing traduzidas para o português do Brasil, prontas para Claude Code, Codex, Cursor, Windsurf e qualquer agente compatível com o padrão [Agent Skills](https://agentskills.io): CRO, copywriting, e-mail, SEO, SEO para IA, anúncios, criativos, preço, ofertas, lançamento, indicação, churn, vendas, RevOps e plano de marketing.

> ### ✍️ Quer escrever cartas de venda que vendem?
> Instale também a **[carta-mestra](https://github.com/wandersong/carta-mestra)**: uma skill separada, treinada em centenas de cartas de venda campeãs de resposta direta, analisadas bloco a bloco. Escreve e revisa cartas de venda, páginas longas, VSLs, advertoriais, e-mails de lançamento, headlines, leads, Big Ideas, ofertas e fechamentos. Funciona no Claude, no ChatGPT e no Gemini.
>
> ```bash
> npx skills add wandersong/carta-mestra
> ```

## Instalação

### Opção 1: CLI (recomendado)

```bash
# Instalar todas as skills
npx skills add wandersong/copyskills

# Instalar só algumas
npx skills add wandersong/copyskills --skill cro copywriting

# Ver a lista
npx skills add wandersong/copyskills --list

# Junto com a carta-mestra (cartas de venda)
npx skills add wandersong/carta-mestra
```

O CLI detecta os agentes instalados e pergunta onde instalar. Para o Claude Code ele instala em `.claude/skills/`. Se rodar o comando de dentro de uma sessão de agente, passe o agente explicitamente: `npx skills add wandersong/copyskills -a claude-code`.

### Opção 2: plugin do Claude Code

```bash
/plugin marketplace add wandersong/copyskills
/plugin install marketing-skills
```

Fora do modo interativo, use `claude plugin marketplace add wandersong/copyskills` e `claude plugin install marketing-skills@copyskills`.

### Opção 3: clonar e copiar

```bash
git clone https://github.com/wandersong/copyskills.git
cp -r copyskills/skills/* ~/.claude/skills/
```

Para usar em todos os projetos, copie para `~/.claude/skills/`; para um projeto só, para `.claude/skills/` (ou `.agents/skills/`) dentro dele.

### ChatGPT e Gemini

As skills são arquivos Markdown. Para usar uma delas num GPT personalizado ou num Gem do Gemini, cole o conteúdo do `SKILL.md` nas instruções e anexe os arquivos da pasta `references/` como conhecimento. A [carta-mestra](https://github.com/wandersong/carta-mestra) já vem com as instruções prontas para os dois.

## Como funcionam

Skills são arquivos Markdown que dão ao agente conhecimento e processos específicos. Quando você pede uma tarefa de marketing, o agente reconhece a skill certa e aplica os frameworks dela. A skill `product-marketing` é a base: as outras leem primeiro o contexto do seu produto, público e posicionamento.

Exemplos de pedidos:

```
"Otimize esta landing page para conversão"      → cro
"Escreva o texto da home do meu SaaS"            → copywriting
"Configure o GA4 para rastrear cadastros"        → analytics
"Crie uma sequência de 5 e-mails de boas-vindas" → emails
"Escreva uma carta de vendas para meu curso"     → carta-mestra
```

Também dá para chamar direto: `/cro`, `/emails`, `/seo-audit`, `/carta-mestra`.

## Skills disponíveis

| Skill | Descrição |
|-------|-----------|
| [ab-testing](skills/ab-testing/) | Quando o usuário quer planejar, rodar ou interpretar testes A/B, ou pede um julgamento sobre um: o resultado é real,... |
| [ad-creative](skills/ad-creative/) | Quando o usuário quiser escrever ou avaliar criativos de anúncio, ou perguntar qual anúncio, gancho ou ângulo rodar... |
| [ads](skills/ads/) | Quando o usuário quer planejar, rodar ou consertar anúncios pagos no Google, Meta e LinkedIn, ou faz uma pergunta de... |
| [ai-seo](skills/ai-seo/) | Quando o usuário quer ser citado e recomendado em respostas de IA (ChatGPT, Perplexity, AI Overviews), ou pergunta... |
| [analytics](skills/analytics/) | Quando o usuário quiser configurar ou auditar analytics, ou perguntar se uma métrica ou número foi calculado certo,... |
| [aso](skills/aso/) | Quando o usuário quiser auditar ou otimizar uma página de app na App Store ou no Google Play, ou perguntar qual... |
| [attribution](skills/attribution/) | Quando o usuário quer descobrir qual marketing gera receita, ou pergunta se um canal realmente funciona, em quais... |
| [churn-prevention](skills/churn-prevention/) | Quando o usuário quiser reduzir churn, ou perguntar por que clientes cancelam, se deve oferecer desconto ou pausa:... |
| [co-marketing](skills/co-marketing/) | Quando o usuário quer parceiros de co-marketing ou campanhas conjuntas, ou pergunta se um parceiro faz sentido, se a... |
| [cold-email](skills/cold-email/) | Quando o usuário quiser escrever ou rodar cold outbound B2B, ou perguntar se uma abertura, um motivo de contato ou... |
| [community-marketing](skills/community-marketing/) | Quando o usuário quer criar ou fazer crescer uma comunidade online, ou pergunta se vale a pena ter uma comunidade,... |
| [competitor-profiling](skills/competitor-profiling/) | Quando o usuário quiser pesquisar concorrentes e montar perfis datados, ou perguntar quanto um rival cobra, o que... |
| [competitors](skills/competitors/) | Quando o usuário quer criar ou auditar páginas de comparação e de alternativas ('X vs Y', 'alternativa ao X',... |
| [content-strategy](skills/content-strategy/) | Quando o usuário quer planejar conteúdo, ou pergunta qual tema ou peça priorizar, sobre o que escrever, ou por que... |
| [conversion-tracking](skills/conversion-tracking/) | Quando o usuário quiser configurar, auditar ou consertar o rastreamento de conversões para Google Ads, Meta, GA4,... |
| [copy-editing](skills/copy-editing/) | Quando o usuário quiser editar, enxugar, revisar ou atualizar um copy que já existe, ou perguntar se deve manter,... |
| [copywriting](skills/copywriting/) | Quando o usuário quiser escrever ou reescrever o texto de uma página (home, landing page, preços, funcionalidade),... |
| [cro](skills/cro/) | Quando o usuário quer mais conversões em uma página ou formulário, ou pergunta por que uma página não converte, o... |
| [customer-research](skills/customer-research/) | Quando o usuário quiser conduzir ou sintetizar pesquisa com clientes, ou perguntar o que depoimentos, reviews ou... |
| [directory-submissions](skills/directory-submissions/) | Quando o usuário quiser listar um produto em diretórios de startups, SaaS, IA, MCP e sites de avaliação, ou... |
| [emails](skills/emails/) | Quando o usuário quiser criar ou melhorar sequências de e-mail automatizadas, ou perguntar o que enviar, quando... |
| [events](skills/events/) | Quando o usuário quiser planejar, realizar, patrocinar ou palestrar em eventos, ou perguntar se um evento ou estande... |
| [free-tools](skills/free-tools/) | Quando o usuário quer planejar ou criar uma ferramenta gratuita como estratégia de marketing, ou pergunta se uma... |
| [image](skills/image/) | Quando o usuário quer criar, gerar, editar ou otimizar imagens de marketing, ou pergunta qual caminho seguir (gerar... |
| [influencer-marketing](skills/influencer-marketing/) | Quando o usuário quiser parcerias com criadores, influenciadores ou embaixadores, ou perguntar quais criadores... |
| [launch](skills/launch/) | Quando o usuário quer planejar o lançamento de um produto ou funcionalidade, ou pergunta se está pronto, quando... |
| [lead-magnets](skills/lead-magnets/) | Quando o usuário quiser planejar ou melhorar uma isca digital (lead magnet), ou perguntar o que oferecer em troca de... |
| [link-building](skills/link-building/) | Quando o usuário quer backlinks e menções que sustentem rankings e citações em IA, ou pergunta como conseguir links,... |
| [marketing-council](skills/marketing-council/) | Quando o usuário quiser a opinião de vários especialistas sobre uma decisão de marketing, ou perguntar o que um... |
| [marketing-ideas](skills/marketing-ideas/) | Quando o usuário quer ideias de marketing ou táticas de crescimento para um produto de software, ou pergunta o que... |
| [marketing-loops](skills/marketing-loops/) | Quando o usuário quer uma rotina de marketing recorrente que um agente de IA executa por cadência ou gatilho, ou... |
| [marketing-plan](skills/marketing-plan/) | Quando o usuário quer um plano completo de marketing ou go-to-market para um cliente, uma empresa que assessora ou o... |
| [marketing-psychology](skills/marketing-psychology/) | Quando o usuário quer aplicar psicologia ao marketing, ou pergunta por que os compradores se comportam ou valorizam... |
| [offers](skills/offers/) | Quando o usuário quer criar ou melhorar a oferta em si, ou pergunta por que ela não vende ou como criar urgência de... |
| [onboarding](skills/onboarding/) | Quando o usuário quer melhorar o onboarding e a ativação, ou pergunta por que os novos usuários não ficam ou o que a... |
| [paywalls](skills/paywalls/) | Quando o usuário quer criar ou melhorar paywalls e momentos de upgrade dentro do app, ou pergunta quando e com que... |
| [popups](skills/popups/) | Quando o usuário quer criar ou melhorar popups, modais, slide-ins, barras fixas e banners, ou pergunta se um popup... |
| [pricing](skills/pricing/) | Quando o usuário quiser definir preços e empacotamento, ou perguntar quanto cobrar, se deve aumentar os preços ou... |
| [product-marketing](skills/product-marketing/) | Quando o usuário quer criar ou atualizar o documento de contexto de marketing do produto... |
| [programmatic-seo](skills/programmatic-seo/) | Quando o usuário quer páginas de SEO em escala a partir de templates e dados, ou pergunta se um conjunto de páginas... |
| [prospecting](skills/prospecting/) | Quando o usuário quer encontrar e qualificar prospects para outbound, ou pergunta quem abordar primeiro, qual sinal... |
| [public-relations](skills/public-relations/) | Quando o usuário quer cobertura de imprensa e mídia, ou pergunta o que dizer a um jornalista, se uma pauta tem valor... |
| [referrals](skills/referrals/) | Quando o usuário quiser programas de indicação e afiliados ou boca a boca, ou perguntar o que oferecer de... |
| [reverse-engineer-marketing](skills/reverse-engineer-marketing/) | Quando o usuário quer saber como outra empresa cresceu e o que copiar, ou pergunta o que um concorrente fez e... |
| [revops](skills/revops/) | Quando o usuário quer estruturar revenue operations, ou pergunta quando um lead está pronto para vendas ou por que... |
| [sales-enablement](skills/sales-enablement/) | Quando o usuário quer material de vendas, pergunta o que entregar a um champion ou a um vendedor, ou como responder... |
| [schema](skills/schema/) | Quando o usuário quer adicionar, corrigir ou validar schema markup (JSON-LD), ou pergunta qual tipo serve para uma... |
| [seo-audit](skills/seo-audit/) | Quando o usuário quer auditar ou diagnosticar SEO, ou pergunta por que o tráfego caiu, por que uma página não... |
| [signup](skills/signup/) | Quando o usuário quer melhorar o fluxo de cadastro, registro ou início de trial, ou pergunta quais campos ou etapas... |
| [site-architecture](skills/site-architecture/) | Quando o usuário quiser planejar ou reestruturar um site, ou perguntar de quais páginas precisa ou onde algo deve... |
| [sms](skills/sms/) | Quando o usuário quiser marketing por SMS, MMS ou WhatsApp, ou perguntar se vale a pena mandar texto ou se uma... |
| [social](skills/social/) | Quando o usuário quiser conteúdo orgânico para LinkedIn, X, Instagram, TikTok ou Facebook, ou perguntar o que... |
| [video](skills/video/) | Quando o usuário quiser criar vídeo com ferramentas de IA ou código, ou perguntar qual abordagem usar (gravação de... |

## Créditos e licença

Tradução e adaptação para PT-BR do projeto [marketingskills](https://github.com/coreyhaines31/marketingskills), de Corey Haines, distribuído sob licença [MIT](LICENSE). Os nomes das skills (slugs) foram mantidos em inglês para preservar a compatibilidade entre elas.
