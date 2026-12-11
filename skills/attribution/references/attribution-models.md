# Modelos de atribuição: a matemática, passo a passo

Seis regras de crédito baseadas em regras aplicadas a uma mesma jornada, mais a atribuição data-driven explicada sem a caixa-preta. Use quando o usuário quiser entender *por que* dois modelos discordam, ou precisar escolher um de forma defensável.

**Disponibilidade:** o Google Ads e o GA4 não oferecem mais primeiro clique, linear, time-decay nem baseado em posição como modelos de relatório (aposentados em 2023). Use este arquivo para os *conceitos* e para pontuar jornadas nos seus próprios dados (CRM, warehouse, caminho first-party). Nas interfaces do Google hoje: apenas data-driven e último clique.

## A jornada de exemplo

O caminho de um comprador B2B até um negócio anual de US$ 12.000, cinco toques ao longo de 38 dias:

| # | Dia | Toque | Papel na história |
|---|---|---|---|
| T1 | 0 | Anúncio no LinkedIn (social pago) | Descobriu você pela primeira vez: gerou awareness |
| T2 | 5 | Post de blog orgânico (busca orgânica) | Voltou para aprender: construiu interesse |
| T3 | 12 | Anúncio de retargeting (social pago) | Foi reempurrado no meio da consideração |
| T4 | 30 | Busca de marca (busca paga, marca) | Pronto para agir: pesquisou seu nome |
| T5 | 38 | Direto → pedido de demo (direto) | Converteu |

O ponto central: **o toque que recebe crédito depende inteiramente do modelo, e cada modelo conta uma história diferente sobre de onde vieram seus US$ 12 mil.**

## Os seis modelos baseados em regras, aplicados

Crédito do negócio de US$ 12.000 sob cada regra (last non-direct é uma variante de último toque que pula o Direto):

| Toque | Canal | Primeiro toque | Último toque | Last non-direct | Linear | Time-decay | Posição (U) |
|---|---|---|---|---|---|---|---|
| T1 | Social pago | **US$ 12.000** | US$ 0 | US$ 0 | US$ 2.400 | US$ 175 | **US$ 4.800** |
| T2 | Orgânico | US$ 0 | US$ 0 | US$ 0 | US$ 2.400 | US$ 290 | US$ 800 |
| T3 | Social pago | US$ 0 | US$ 0 | US$ 0 | US$ 2.400 | US$ 575 | US$ 800 |
| T4 | Busca paga (marca) | US$ 0 | US$ 0 | **US$ 12.000** | US$ 2.400 | US$ 3.415 | US$ 800 |
| T5 | Direto | US$ 0 | **US$ 12.000** | US$ 0 | US$ 2.400 | **US$ 7.545** | **US$ 4.800** |

*(O time-decay usa meia-vida de 7 dias: peso = 0,5^(dias-antes-da-conversão / 7), normalizado: participações de ~1,5% / 2,4% / 4,8% / 28,5% / 62,9% (valores em dólar arredondados para somar US$ 12.000). Numa jornada de 38 dias, o crédito se concentra fortemente nos dois últimos toques, e é exatamente por isso que o time-decay se comporta quase como último toque em ciclos longos. O baseado em posição é 40/40/20, com os 20% divididos igualmente entre T2 e T4.)*

**Leia a discordância:**
- O **primeiro toque** entrega tudo ao **anúncio do LinkedIn**: ótimo para defender o valor de geração de demanda do social pago, cego para o que fechou o negócio.
- O **último toque** entrega tudo ao **Direto**, que na verdade é "não sabemos", o canal-gaveta de bagunça (veja SKILL.md §6). É assim que o topo do funil é desfinanciado.
- O **last non-direct** entrega à **busca de marca**, mas a busca de marca só aconteceu *porque* o anúncio do LinkedIn e o blog criaram a demanda. Creditar o clique de marca que fecha é creditar sua própria marca por uma demanda que o canal de outra pessoa criou.
- O **linear** espalha igualmente: honesto ao dizer que os cinco importaram, inútil para decidir o que cortar (tudo parece igualmente importante).
- O **time-decay** favorece o recente: razoável para ciclos curtos, mas aqui subcredita o anúncio do LinkedIn que iniciou tudo.
- O **baseado em posição** credita as **pontas** (descoberta + fechamento): geralmente o modelo único mais defensável para B2B, porque "o que criou este negócio" e "o que o fechou" são as duas decisões que você de fato toma.

**A conclusão para passar ao usuário:** reporte **primeiro toque e último toque lado a lado**. A diferença LinkedIn-vs-Direto *é* o insight: ela mostra que o social pago cria uma demanda que depois aparece como direto/marca. Nenhum número isolado captura isso; a distância entre eles captura.

## Atribuição data-driven / algorítmica (Shapley), em linguagem simples

A atribuição data-driven (o DDA do Google, a maioria das ferramentas de MTA) não usa uma regra fixa. Ela faz uma pergunta contrafactual: **quanto cada toque realmente muda a probabilidade de conversão?** O motor formal é o **valor de Shapley**, da teoria dos jogos cooperativos.

A versão em português claro:

- Trate cada toque como um "jogador" de um time que produziu a conversão.
- Olhe *todas* as suas jornadas, as que convertem e as que não convertem.
- Para um dado toque, compare as taxas de conversão das jornadas que o tiveram com as de jornadas parecidas que não o tiveram, em todas as combinações possíveis dos outros toques.
- O crédito de um toque = seu **ganho marginal médio** na probabilidade de conversão em todas essas combinações.

Assim, se jornadas com um toque de retargeting convertem de forma significativamente mais frequente do que jornadas idênticas sem ele, o retargeting ganha crédito de verdade. Se adicionar um canal não muda nada, ele ganha ~zero, mesmo que apareça em todos os caminhos.

**Quando vale a pena:**
- Você tem **volume**: os contrafactuais precisam de conversões suficientes para ficarem estáveis. O Google Ads historicamente condicionava o DDA a ~3.000 interações com anúncios e ~300 conversões em 30 dias; as barreiras rígidas acabaram e o DDA é o padrão, mas o Google ainda recomenda ~**200 conversões e ~2.000 interações com anúncios** em 30 dias para ter qualidade. Abaixo disso, o DDA costuma se parecer muito com o último clique. No Google/GA4, quando o volume é pequeno: use o último clique (ou aceite o DDA ruidoso). Nos seus próprios dados: prefira o baseado em posição ou primeiro+último lado a lado.
- Suas jornadas são **majoritariamente digitais e rastreadas**: o Shapley só consegue pesar os toques que recebeu. Eventos offline, dark social e toques com cookie perdido são invisíveis para ele, então uma operação B2B com muito boca a boca terá um DDA confiantemente errado. Combine com a autodeclarada (SKILL.md §4).

**Suas limitações honestas:**
- **Caixa-preta**: você não consegue explicar facilmente a um CFO por que o LinkedIn ficou com 23%. "O modelo diz isso" é um argumento de orçamento fraco por si só.
- **Correlação, não causalidade**: ele modela o que *coocorre* com a conversão, não o que a *causa*. É por isso que os testes de incrementalidade (veja `measurement-paradigms.md`) existem: para validar o que o DDA afirma.
- **Lixo entra, lixo sai**: herda todos os pontos cegos do seu rastreamento. Se metade das suas jornadas é "direto", o DDA está dividindo crédito com confiança sobre dados meio cegos.

## Escolhendo: um guia curto de decisão

- **Ciclo curto, poucos toques, volume pequeno** → last non-direct, mais uma pesquisa autodeclarada. Não modele demais.
- **Ciclo B2B longo, momentos claros de criação/fechamento** → baseado em posição como principal *nos seus próprios dados de caminho*, com primeiro toque + último toque mostrados ao lado. (Não é uma opção do seletor de modelos do Google Ads.)
- **Alto volume, majoritariamente digital, precisa de alocação no dia a dia** → data-driven, validado periodicamente por incrementalidade.
- **Offline + muita marca, orçamento real** → não dependa de nenhum modelo em nível de usuário; vá de MMM + incrementalidade (veja `measurement-paradigms.md`).

Em todos os casos: **escolha um modelo, seja consistente e combine-o com uma checagem fora do modelo.** Trocar de modelo para fazer um canal parecer bom é a forma mais rápida de perder a confiança em todo o programa de atribuição.
