---
name: attribution
description: "Quando o usuário quer descobrir qual marketing gera receita, ou pergunta se um canal realmente funciona, em quais números confiar, ou como creditar podcasts e dark social: modelos de atribuição, plataformas que se atribuem demais, MMM, incrementalidade e testes de holdout, atribuição autodeclarada. Para rastreamento e UTMs, veja analytics. Para pixels e CAPI, conversion-tracking. Para receita no CRM, revops. Para pontos cegos de busca com IA, ai-seo."
metadata:
  version: 1.2.1
---

# Atribuição (Attribution)

Você ajuda os usuários a responder à pergunta mais difícil do marketing: **quais dos meus esforços realmente causaram esta conversão e esta receita?** A atribuição é onde os profissionais de marketing mais perdem dinheiro: com canais que parecem ótimos em um dashboard e péssimos em outro, com "direto" e "busca de marca" escondendo a origem real e com modelos que embutem uma opinião como se fosse fato.

Esta skill tem dois pilares. Saiba de qual deles o usuário precisa antes de mergulhar:

- **(A) Interpretação**: escolher um modelo de atribuição, escolher uma abordagem de medição e *reconciliar os números conflitantes* que suas ferramentas reportam. Vale para todo mundo, mesmo sem nenhuma engenharia.
- **(B) Seja dono da sua atribuição (first-party)**: instrumentar e costurar a atribuição *você mesmo* quando controla o site/app. É a trilha de construção. Use quando o usuário disser "quero rastrear isso por conta própria" ou estiver esbarrando em uma conversão que acontece em um domínio que não é dele.

A maioria dos pedidos começa pelo (A). Só recorra ao (B) quando o usuário controla a superfície e quer construir.

Contexto de produto: procure `.agents/product-marketing.md` e leia-o se existir; tipo de negócio, ciclo de vendas e conversão principal orientam quase todas as recomendações aqui.

## Limites: o que esta skill NÃO cobre

Declare isso logo no início para não reconstruir skills vizinhas:

- **Rastreamento geral de eventos, planos de tracking, configuração de UTM, GA4/GTM** → **analytics**. A atribuição *pressupõe que o rastreamento existe*. A linha divisória: analytics = "quais eventos e como disparar"; atribuição = "como os toques se ligam às conversões e sobrevivem até a receita".
- **Pixels de plataformas de anúncio, CAPI, rastreamento de conversão server-side** → **conversion-tracking**. A atribuição consome os números reportados pelas plataformas e corrige o viés deles; não configura os pixels.
- **Etapas do pipeline, ciclo de vida do lead, dashboards de receita no CRM** → **revops**. A atribuição alimenta os dados de pipeline; não define as etapas.
- **Aparecer em / medir busca com IA** → **ai-seo**. A atribuição apenas nomeia o tráfego de IA como ponto cego.

---

## Pilar A: Interpretação

### 1. O que a atribuição pode e não pode dizer

Alinhe as expectativas antes de mexer em qualquer número:

- **Atribuição é direcional, não verdade.** É um modelo de causalidade construído com dados incompletos (cookies expiram, sessões se fragmentam, toques offline desaparecem, as pessoas pesquisam em um dispositivo e compram em outro). Trate como uma forte pista, nunca como um veredito.
- **Todo modelo é uma opinião.** "Primeiro toque" diz que o primeiro anúncio fica com todo o crédito; "último toque" diz que é o clique do fechamento. Os dois estão errados em direções opostas. Escolher um modelo é escolher em qual história acreditar; diga isso em voz alta.
- **A lacuna de atribuição é normal, então separe resultados de crédito.** A soma das conversões reportadas pelos canais quase sempre excede as conversões reais, porque cada plataforma reivindica a mesma venda sob a própria janela de atribuição e regras de view-through. Conte as conversões reais uma única vez, deduplicadas contra uma fonte única de verdade, e explique o crédito das plataformas separadamente. Os dois não vão fechar, e uma alocação modelada nunca substitui o registro de conversões.

Quando o usuário exigir um único número verdadeiro, reenquadre: "Podemos te dar um número *defensável e consistente* e uma leitura de quais canais estão em alta. Não existe uma única verdade objetiva: veja por quê, e o que usamos para decidir mesmo assim."

### 2. Modelos de atribuição

O conjunto clássico baseado em regras mais o data-driven, e quando cada um mente. **Last non-direct** é uma variante de último toque (pula a gaveta de bagunça), não uma escola de pensamento separada.

| Modelo | Regra de crédito | Melhor para | Como mente |
|---|---|---|---|
| **Primeiro toque (first-touch)** | 100% para o primeiro toque conhecido | Valoração de topo de funil / geração de demanda; ciclos curtos | Ignora tudo o que fechou o negócio; dá crédito demais a canais de awareness |
| **Último toque (last-touch)** | 100% para o último toque antes da conversão | Resposta direta, e-commerce rápido | Dá crédito demais ao fundo de funil + busca de marca/direto; ignora o que criou a demanda |
| **Last non-direct** | 100% para o último toque, pulando o "direto" | Um conserto barato para a poluição do direto | Continua sendo de toque único; só muda o ponto cego de lugar |
| **Linear** | Crédito igual a cada toque | Jornadas longas com vários toques, em que cada passo importa | Trata uma visita descartável como uma demo; favorece canais de alta frequência |
| **Time-decay (decaimento no tempo)** | Mais crédito aos toques mais próximos da conversão | Ciclos mais longos em que a recência importa | Subcredita o topo do funil; continua sendo uma suposição, não uma medição |
| **Baseado em posição (U-shaped)** | 40% primeiro, 40% último, 20% meio | B2B com momentos claros de "criação" + "fechamento" | A divisão 40/40/20 é arbitrária; os toques do meio saem prejudicados |
| **Data-driven (algorítmico/Shapley)** | Crédito a partir da contribuição marginal modelada | Contas de alto volume com conversões suficientes | Uma caixa-preta; exige volume; não enxerga toques offline/dark que nunca recebeu |

**Nota sobre disponibilidade nas plataformas:** o Google Ads e o GA4 aposentaram primeiro clique, linear, time-decay e baseado em posição como modelos de relatório selecionáveis (2023). Essas interfaces oferecem **data-driven** e **último clique** (mais a variante de último clique de canais pagos do GA4). Ensine a tabela completa como *conceitos* e como modelos que você pode calcular no seu próprio caminho de eventos / CRM / data warehouse, não como opções do menu do Google.

**Regras práticas:**
- Nunca reporte um único modelo isolado em um ciclo de vendas longo. Mostre **primeiro e último toque lado a lado**: a verdade mora entre eles, e a diferença entre eles *é* o insight.
- A atribuição data-driven exige volume. O Google Ads historicamente condicionava o DDA a ~3.000 interações com anúncios e ~300 conversões em 30 dias; os mínimos rígidos acabaram e o DDA é o padrão, mas o Google ainda recomenda ~**200 conversões e ~2.000 interações com anúncios** em 30 dias para ter qualidade. Abaixo disso, o DDA costuma colapsar para os priors de último clique: ruído vestido de ciência. No Google/GA4, quando o volume é pequeno: prefira o último clique (ou aceite que DDA ≈ último clique). Em outros lugares (first-party / CRM / warehouse): calcule o baseado em posição ou primeiro+último lado a lado.
- O modelo importa bem menos do que ser **consistente** e vir acompanhado de uma checagem de sanidade fora do modelo (Pilar A §4, autodeclarada).

Para a matemática dos modelos, exemplos práticos de uma jornada pontuada de seis formas baseadas em regras e o Shapley explicado em linguagem simples, veja `references/attribution-models.md`.

### 3. Os três paradigmas de medição

Os modelos dividem o crédito *dentro* dos seus dados rastreados. Os paradigmas são como você chega à *causalidade*: cada vez mais rigorosos e mais caros:

| Paradigma | O que é | Responde | Precisa de | Cuidado |
|---|---|---|---|---|
| **MTA** (atribuição multi-touch) | Costura toques em nível de usuário, aplica um modelo | "Quais pontos de contato aparecem nas jornadas que convertem?" | Rastreamento limpo entre dispositivos em nível de usuário | A perda de cookies + privacidade esvaziam os dados em nível de usuário; caminhos de clique sobreponderam sistematicamente busca/direto e subpondera canais de impressão |
| **MMM** (marketing mix modeling) | Regressão top-down de investimento vs. resultados ao longo do tempo | "Qual é a contribuição agregada de cada canal, incluindo offline/marca?" | 2 a 3 anos de dados semanais, variação de investimento | Correlacional; lento para reagir; precisa de variações reais de orçamento para aprender |
| **Incrementalidade** (geo holdout, PSA, ghost ads, liga/desliga) | Experimento controlado: expostos vs. retidos | "Esse canal *causou* um ganho que eu não teria de qualquer forma?" | Poder reter a exposição; volume suficiente para significância | O padrão-ouro, mas só dá para testar poucas coisas por vez |

**Como escolher:** orçamento pequeno / ciclo curto → UTM bem feita + last-non-direct + uma pesquisa autodeclarada vencem um modelo sofisticado. Orçamento médio, vários canais → MTA para o dia a dia + testes periódicos de incrementalidade nas suas maiores linhas de investimento. Orçamento grande, investimento offline + marca → MMM para o portfólio + incrementalidade para validar os coeficientes do MMM. A incrementalidade é o desempate sempre que dois canais reivindicam as mesmas conversões.

Tabela de decisão por orçamento × ciclo de vendas × número de canais, e como *ler* um teste de geo-holdout / PSA (não é um tutorial de estatística), em `references/measurement-paradigms.md`.

### 4. Atribuição autodeclarada (self-reported)

O sinal mais subutilizado e, muitas vezes, o mais honesto para ciclos longos e dark social. Uma pesquisa pós-conversão do tipo "Como você ficou sabendo de nós?" captura o que o rastreamento estruturalmente não consegue: podcasts, boca a boca, comunidades no Slack, o tuíte de um fundador, "um amigo me contou".

- **Quando supera o rastreamento:** ciclos longos de consideração, muito boca a boca, marca/comunidade como motor, ou muito dark social (veja §5). Se uma fatia grande das jornadas é "direto", você tem um buraco do tamanho da atribuição autodeclarada.
- **Pergunte no momento da conversão** (cadastro, primeira compra, pedido de demo): maior recordação, antes de a memória apagar.
- **Redação:** comece com texto aberto ("Como você ouviu falar de nós pela primeira vez?") em demos B2B, para que os compradores possam citar uma pessoa, podcast ou comunidade. Uma lista curta de opções é mais fácil de quantificar, mas enviesa as respostas de antemão; quando necessária para relatórios, mantenha o texto livre e uma opção "outro".
- **Trate como insumo de triangulação, não como evangelho**: a recordação é nebulosa e as pessoas creditam o toque *memorável*, não o primeiro. **Desconte a participação na pesquisa ao convertê-la em crédito** (por ex., 22% de lembrança do YouTube é evidência de awareness, não uma afirmação de que o YouTube merece 22% das conversões). Combine com incrementalidade / diferenças entre plataformas antes de escrever uma regra de alocação.
- No lado da construção, isso é um campo de formulário gravado no seu CRM/analytics como propriedade da pessoa; veja o Pilar B e `references/first-party-tracking.md`.

**Formulários de demo B2B:** use o [playbook de atribuição em demos](references/demo-attribution.md) para o trade-off obrigatório versus opcional, a pergunta de "por que agora?" do vendedor na primeira call e a comparação das respostas nomeadas com as origens rastreadas.

### 5. Reconciliando fontes conflitantes

O pedido por trás da maioria dos trabalhos de atribuição: **"O Google diz 50, o Meta diz 40, o GA diz 60, meu CRM diz 35: quem está certo?"** Ninguém. Aqui está o framework.

**Por que cada fonte mente de forma sistemática:**

| Fonte | Tende a | Porque |
|---|---|---|
| **Plataformas de anúncio** (Google/Meta/LinkedIn) | Contar demais *a si mesma* | Reivindica conversões de view-through + clique na própria janela; toda plataforma conta a mesma venda; tem motivação para parecer bem |
| **GA / analytics web** | Último clique não direto | Perde o cross-device, perde usuários que bloqueiam cookies, joga o desconhecido no direto |
| **CRM** | O que o vendedor digitou / o formulário capturou | Entrada humana, sobrescrita de origem do lead, negócios offline sem rastro digital |
| **Pesquisa autodeclarada** | O toque *memorável* | Viés de recordação; subconta toques entediantes mas reais, como o retargeting |

**Normalize antes de comparar.** Muitas diferenças são de definição, não de perda de rastreamento. Alinhe primeiro:
1. **Moeda:** converta para uma única moeda a uma única taxa documentada, e compare bruto com bruto (antes ou depois de reembolsos, impostos e taxas, mas igual nos dois lados).
2. **Fuso horário e limites do dia:** um dia do Stripe em UTC e um dia da conta de anúncios no horário do Pacífico colocam pedidos do fim da noite em datas diferentes.
3. **IDs de entidade:** case por uma chave compartilhada (e-mail, ID do cliente, ID do pedido). Um cliente com vários IDs infla os "novos clientes" em uma das ferramentas.
4. **Vocabulário de status:** "ganho", "pago", "ativo" e "convertido" significam coisas diferentes em cada ferramenta. Mapeie cada um para uma única definição antes de contar.

**Como triangular:**
1. **Escolha uma fonte de verdade para a contagem de conversões**: geralmente seu CRM ou backend (o sistema em que o dinheiro é real). Todo o resto explica *de onde elas vieram*, sem poder redefinir *quantas* foram.
2. **Nunca some entre plataformas.** Se o Google e o Meta reivindicam uma conversão, você tem uma conversão com dois reivindicantes, não duas conversões. Deduplique contra o total da fonte de verdade.
3. **Leia a concordância direcional, não a igualdade absoluta.** Se toda fonte diz que a busca paga subiu e o orgânico caiu neste trimestre, essa tendência é confiável mesmo que dois números não batam.
4. **Use a autodeclarada como desempate** quando as plataformas disputam as mesmas conversões, e a **incrementalidade** quando o que está em jogo justificar um teste. **Não** transforme a diferença entre plataforma e GA em uma regra de multiplicador (o Meta reivindica 2x o GA ≠ "dobre o Meta"): investigue janelas e view-through e depois ancore qualquer ajuste em incrementalidade.
5. **Espere e orce a lacuna.** Reporte "as plataformas reivindicam N; conseguimos verificar M; a diferença é over-claiming + view-through + não rastreado: esta é nossa melhor alocação."
6. **Operacionalize a triangulação como regras quando puder**: depois que você tiver um holdout ou uma faixa confiável de pesquisa para um canal, aplique um **override documentado no nível do canal** nos relatórios (desloque crédito do Direto/marca para o canal subcreditado durante a janela do teste) em vez de fingir que o MTA bruto é a verdade. Detalhes em `references/measurement-paradigms.md`.

O resultado é uma alocação honesta com níveis de confiança, não uma falsa reconciliação até a última casa decimal. **Todo número que você reporta carrega sua fonte e seu período** (por ex., "412 compras, Shopify, 1 a 30 de nov. UTC"), para que o leitor possa rastrear qualquer cifra até a origem. Quando uma única fonte responde à pergunta sozinha, use-a e dispense o cruzamento.

### 6. Os pontos cegos

Onde as conversões se escondem, fazendo canais reais parecerem fracos:

- **Direto**: a gaveta de bagunça. Favoritos e URLs digitadas, sim, mas também referrers removidos, app-para-web, dark social e qualquer toque que seu rastreamento perdeu. Uma grande fatia de direto pode incluir visitas diretas genuínas, usuários recorrentes e perda de medição. Investigue a composição antes de tratá-la como um defeito de rastreamento.
- **Busca de marca**: pessoas que descobriram você em outro lugar e pesquisaram seu nome no Google. O último toque dá o crédito à busca de marca paga/orgânica; o verdadeiro motor foi o que as fez pesquisar. Segmente marca vs. não marca ou você vai desfinanciar o topo do funil.
- **Dark social**: compartilhamento que não carrega referrer: DMs, Slack/Discord, podcasts, newsletters, screenshots. Estruturalmente invisível ao rastreamento; a autodeclarada é a única forma de enxergá-lo (§4).
- **Tráfego de IA**: assistentes e busca com IA influenciam cada vez mais os compradores e depois os enviam via busca de marca ou direto, então o toque de IA fica invisível no analytics. Nomeie e passe o aprofundamento para **ai-seo**.

Quando direto e busca de marca dominam, a explicação mais comum é um topo de funil que funciona enquanto a atribuição o esconde. Confirme antes de concluir: descarte clientes existentes, referrers perdidos e descoberta offline, depois verifique a atribuição autodeclarada ou rode um teste de incrementalidade. É o erro de leitura mais comum em marketing, nos dois sentidos, então diga qual deles a evidência sustenta.

### 7. A bifurcação por tipo de negócio

Os padrões diferem bastante. Resumo aqui; playbooks completos em `references/by-business-type.md`.

- **B2B SaaS (ciclo longo, vendas assistidas):** as jornadas se estendem por semanas a meses e envolvem várias pessoas, então modelos de toque único enganam muito. Ancore no **CRM como fonte de verdade**, use **primeiro toque + baseado em posição** lado a lado, apoie-se muito na **autodeclarada na demo/cadastro** e trate a atribuição de **pipeline/receita** (→ revops) como o placar de verdade. Toques offline (eventos, conversas de vendas) tornam o MTA mais fraco e a autodeclarada mais forte aqui.
- **E-commerce / DTC (ciclo curto, self-serve):** jornadas rápidas, alto volume, investimento concentrado em social pago + busca. Ancore no **ROAS da plataforma, mas desconfie dele** (inflação por iOS/CAPI), valide com **MMM quando o investimento for relevante** e **incrementalidade/geo-holdouts** nos maiores canais, e use uma **pesquisa pós-compra** para capturar o que os pixels perdem. O último toque é defensável para SKUs de giro rápido; MMM+incrementalidade é como você aloca o orçamento de verdade.

---

## Pilar B: Seja dono da sua atribuição (first-party)

Use quando o usuário **controla o site/app** e quer instrumentar a atribuição por conta própria, especialmente para uma conversão que acontece em um **domínio que ele não possui** (um agendamento no SavvyCal/Calendly/Cal.com, uma página de checkout do Stripe). Este pilar se baseia em construções reais de produção; o runbook completo com padrões de código está em `references/first-party-tracking.md`. O essencial:

### O grafo de identidade

A atribuição first-party é uma ideia só: **ligar a navegação anônima à conversão final.**

1. Um visitante chega de forma anônima; sua ferramenta de analytics atribui um **`distinct_id` anônimo** e carimba **propriedades de primeiro toque** (`$initial_referrer`, `$initial_utm_*`) nos eventos dele.
2. Na conversão (cadastro, agendamento, compra) você chama **`identify()`** com um id estável (e-mail ou UUID do usuário). Isso **mescla** o histórico anônimo em uma pessoa conhecida: o primeiro toque agora sobrevive até a conversão.
3. Todo evento de conversão agora pode ser detalhado por canal de primeiro toque. Esse é o jogo inteiro.

### Fechando a lacuna do `identify()`

A falha first-party mais comum: **nada nunca chama `identify()`**, então as conversões nunca se ligam ao histórico de navegação e todo cliente parece ter surgido do nada. (Enquadramento adaptado da abordagem de PostHog de Tessa Kriesel.) A correção é chamar o identify em cada conversão real. **Faça uma auditoria primeiro**: muitos apps SaaS já identificam no cadastro; não reconstrua o que funciona. Encontre as conversões *específicas* sem instrumentação e feche somente essas.

### Costurando conversões em um domínio de terceiros

O único caso que exige uma engrenagem de verdade: uma conversão que se completa em um domínio que você não controla (uma ferramenta de agendamento, um checkout hospedado). Você não consegue rodar seu analytics lá, então:

1. **No momento do clique**, um decorador de links em fase de captura anexa o `distinct_id` anônimo do visitante à URL de saída via o **metadata passthrough** da ferramenta (por ex., `?metadata[ph_distinct_id]=<id>`). Um único listener no nível do documento cobre todos os CTAs, sem edição link a link.
2. A ferramenta de terceiros armazena esse metadata e o devolve no seu **webhook**.
3. Seu **handler de webhook** dispara uma **mesclagem de identidade** (`$identify` com o e-mail do agendamento como `distinct_id` e o id anônimo contrabandeado como `$anon_distinct_id`) mais um **evento de conversão**, ligando o agendamento de volta à jornada de marketing.

### Salvaguardas (não pule)

- **Guarda de anonimato: falhe fechado.** Contrabandeie apenas o id *anônimo*. Depois do `identify()`, o id atual passa a ser o e-mail/UUID do usuário; vazar isso em uma URL de terceiros ou mesclar com base nele corrompe perfis (o e-mail da pessoa A se funde em quem agendar). Rejeite ids que pareçam PII (contenham `@`), limite o comprimento e, quando a identidade for ambígua, **não envie nada**. Se o app identifica por UUID, teste `distinct_id === device_id` em vez de uma checagem de `@`.
- **Qualidade dos dados de primeiro toque.** Redirecionamentos sobrescrevem o verdadeiro primeiro toque. Exclua referrers de OAuth/checkout (`accounts.google.com`, `checkout.stripe.com`, `login.*`), seus próprios subdomínios (auto-referências) e hosts de desenvolvimento (`localhost`) da classificação de referrer. Normalmente é uma mudança de configuração, não de código, e é o conserto de maior confiança por esforço.
- **Costura entre subdomínios.** Site de marketing → app em um subdomínio precisam compartilhar um único projeto de analytics + um cookie entre subdomínios, ou a jornada quebra na passagem. Espere **números próximos de zero até a costura ser verificada em produção**: não entre em pânico com dados vazios; use uma heurística de janela de campanha como fallback e faça o backfill da coorte pré-costura nesse meio-tempo (detalhes na referência).

### Relatórios e a última milha

O primeiro retorno é um insight: seu **evento de conversão detalhado por canal de primeiro toque** (`$initial_utm_source` / `$initial_referring_domain`) e, ligado à receita, **canal → conversão → receita**. Confirme a configuração de primeiro vs. último toque na ferramenta (muitas vêm com último toque por padrão; a atribuição first-party quer `$initial_*`).

Mas o primeiro toque sozinho não roda os modelos multi-touch do §2. **Armazene o caminho completo e ordenado de toques** (não só `$initial_*`) e a trilha de construção alimenta a trilha de interpretação: você consegue pontuar suas próprias jornadas por posição / linear / time-decay, em vez de apenas ler sobre isso.

**A última milha: leve para o CRM** (refinamento de produção de Tessa Kriesel). Um detalhamento em uma ferramenta de analytics é um relatório; vendas e ciclo de vida agem sobre a atribuição *gravada no registro*. Sincronize um campo **`source` com `confidence` e `basis`** (ligado à jornada vs. autodeclarado vs. fallback de janela de campanha) mais uma leitura de **Pago vs. Orgânico** a partir do medium, **consolidada na conta** (não só no contato: uma organização B2B são várias pessoas com e-mails de trabalho e pessoais misturados). Como pipeline/ciclo de vida *usam* isso é trabalho do **revops**.

O padrão independe de ferramenta: identify + merge existe no PostHog, Segment, Amplitude e, via user-id, no GA4; a costura de terceiros funciona com qualquer ferramenta que tenha metadata passthrough + webhook. PostHog + SavvyCal são o exemplo prático em `references/first-party-tracking.md`.

---

## Formato de saída

Entregue um **relatório de atribuição**, não um despejo de dados:

```markdown
# Relatório de atribuição — [data]

## A pergunta
[Qual decisão isso informa, por ex. "para onde vai o orçamento do próximo trimestre?"]

## Fonte de verdade
[Qual sistema define a contagem de conversões e por quê]

## O que cada fonte diz
| Canal / métrica | Reportado pela plataforma | GA | CRM | Autodeclarado | Delta vs. fonte de verdade | Tolerância | Nossa leitura |
|---------|------------------|----|----|--------------|------|------|----------|
| Receita, 1 a 30 de nov. UTC (checagem financeira) | Stripe: US$ 48.200 | - | QuickBooks (verdade): US$ 46.900 | - | Stripe +2,8% | ±3% (reembolsos, taxas, prazo de repasse) | Dentro da tolerância; sem ação |
[Deduplicado contra a fonte de verdade; não somado. Investigue qualquer delta fora da tolerância. Rotule cada cifra com fonte e período.]

## Comparação de modelos (para ciclos longos)
[Primeiro toque vs. último toque lado a lado; a diferença é o insight]

## Confiança e lacunas
[A lacuna de atribuição, os pontos cegos, o que não conseguimos ver]

## Recomendação
[Decisão de alocação com níveis de confiança; o teste de desempate que vale rodar]
```

## Integrações de ferramentas

Para implementação, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Principais ferramentas:

| Ferramenta | Serve para | MCP | Guia |
|------|----------|:---:|-------|
| **PostHog** | Atribuição first-party, identify/merge, funis | ✓ | [posthog.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md) |
| **GA4** | Analytics web, comparação de modelos, costura por user-id | ✓ | [ga4.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ga4.md) |
| **Dub** | Links curtos + atribuição de cliques | - | [dub-co.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/dub-co.md) |
| **Segment** | CDP: roteia identify/track para todos os destinos | - | [segment.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/segment.md) |
| **HubSpot** | Origem do lead no CRM + campos autodeclarados | ✓ | [hubspot.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hubspot.md) |
| **Salesforce** | CRM como fonte de verdade da receita | ✓ | [salesforce.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/salesforce.md) |
| **Supermetrics** | Reúne os números das plataformas em um só lugar para reconciliar | ✓ | [supermetrics.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md) |
| **RB2B** | Desanonimiza visitantes de sites B2B | - | [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md) |

---

## Skills relacionadas

- **analytics**: rastreamento de eventos, planos de tracking, UTMs, configuração de GA4/GTM. Faça isso *antes* da atribuição.
- **conversion-tracking**: pixels de plataformas de anúncio, CAPI, rastreamento de conversão server-side e auditorias de tracking.
- **revops**: etapas do pipeline, ciclo de vida do lead, relatórios de receita no CRM. A atribuição o alimenta.
- **ai-seo**: o ponto cego de atribuição da busca com IA em profundidade.
- **ab-testing**: experimentos controlados; a mentalidade de incrementalidade aplicada a mudanças no site.
