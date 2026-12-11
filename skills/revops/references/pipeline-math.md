# Matemática de pipeline e funil

Carregue este playbook quando o usuário perguntar quanto pipeline ou quantos leads precisa, se a cobertura (coverage) é suficiente, por que as taxas de conversão divergem entre relatórios, ou quanto vale o pipeline originado por marketing. Cobre planejar de trás para frente a partir de uma meta de bookings, medir a conversão por etapa com honestidade, velocidade, cobertura e os dados do CRM a extrair. Para saber qual toque merece o crédito, veja a skill **attribution**. Para o payback do CAC, veja a referência de payback da skill **ads**.

## Planeje de trás para frente a partir da meta

Comece pelos bookings e divida por cada taxa de conversão, do fundo ao topo do funil. Use taxas das suas próprias coortes maduras (veja a próxima seção), não benchmarks.

```
Vitórias necessárias  = meta de bookings ÷ ticket médio
Oportunidades         = vitórias ÷ win rate das oportunidades
SQLs                  = oportunidades ÷ taxa de SQL para oportunidade
MQLs                  = SQLs ÷ taxa de MQL para SQL
Leads                 = MQLs ÷ taxa de lead para MQL
Valor do pipeline     = oportunidades × ticket médio
```

### Exemplo prático

Meta de novos negócios no próximo trimestre: **US$ 1.200.000**. Últimos quatro trimestres: ticket médio de closed-won **US$ 30.000**, win rate das oportunidades **25%**, SQL→oportunidade **60%**, MQL→SQL **35%**, lead→MQL **10%**.

| Etapa | Cálculo | Resultado |
|-------|---------|-----------|
| Vitórias | 1.200.000 ÷ 30.000 | 40 |
| Oportunidades | 40 ÷ 0,25 | 160 |
| SQLs | 160 ÷ 0,60 | 266,7 → **267** |
| MQLs | 266,7 ÷ 0,35 | 761,9 → **762** |
| Leads | 761,9 ÷ 0,10 | 7.619,05 → **7.620** |
| Valor do pipeline | 160 × 30.000 | **US$ 4.800.000** (4,0x a meta) |

- **Carregue os valores sem arredondar ao longo da cadeia e arredonde para cima só no final.** Arredondar para cima a cada passo dá 267 → 763 → 7.630 leads; o desvio cresce a cada estágio.
- **Desloque pelo tamanho do ciclo.** Se a oportunidade mediana leva 90 dias para fechar, as 160 oportunidades precisam ser *criadas* mais ou menos um ciclo antes do trimestre em que fecham. Um plano que as gera dentro do trimestre erra o alvo.
- **Divida por origem antes de distribuir metas.** Se o marketing historicamente origina 60% das oportunidades, a parte do marketing é de 96 oportunidades (US$ 2,88 milhões de pipeline), não as 160. Use a mesma definição de origem que você usa nos relatórios (veja "Originado vs. influenciado" abaixo).
- **Segmente quando o ticket ou o win rate diferem mais do que pouco.** Uma única cadeia combinada de SMB e enterprise esconde que um segmento pode precisar de 3x mais leads por dólar. Rode a cadeia por segmento e some os resultados.

## Meça a conversão por coorte, não por período

Uma **razão de período** divide os SQLs deste trimestre pelos MQLs deste trimestre. Os SQLs muitas vezes vieram dos MQLs do trimestre passado, então a razão mistura duas populações e oscila com mudanças de volume.

Uma **taxa de coorte** acompanha um grupo: dos MQLs criados no T1, quantos chegaram a SQL dentro de uma janela fixa (digamos, 60 dias)?

| Método | Números | Taxa |
|--------|---------|------|
| Razão de período | 150 SQLs no T2 ÷ 400 MQLs no T2 | 37,5% |
| Taxa de coorte | 133 de 380 MQLs do T1 chegaram a SQL em 60 dias | 35,0% |

Use taxas de coorte para planejar. Regras que as mantêm honestas:

- **Use apenas coortes maduras.** Uma coorte cuja janela ainda não fechou continua convertendo. Mostre-a como pendente, não como uma taxa baixa.
- **Conte "chegou alguma vez", não o estágio atual.** Um negócio hoje closed-lost passou por SQL e oportunidade. Contar o estágio atual subestima todas as conversões anteriores.
- **Defina uma regra para estágios pulados.** Uma oportunidade criada direto de um pedido de demo pulou o MQL. Decida uma vez se ela entra no denominador de MQL, escreva e aplique a toda coorte.
- **Fixe a janela por estágio.** Use uma janela em torno do percentil 80-90 do tempo observado entre os dois estágios, para contar os convertedores lentos sem esperar para sempre.
- **Reporte contagens junto com as taxas.** 3 de 8 não é um 37,5% confiável. Abaixo de cerca de 30 entrantes por coorte, agrupe trimestres ou segmentos antes de planejar com a taxa.

## Velocidade do pipeline

```
Velocidade (por dia) = (oportunidades abertas × win rate × ticket médio) ÷ duração média do ciclo em dias
```

120 oportunidades abertas × 0,25 × US$ 30.000 ÷ 90 dias = **US$ 10.000 por dia**.

A velocidade é um **diagnóstico de qual alavanca puxar**, não um forecast:

- Cada termo do numerador move a velocidade proporcionalmente: um win rate 10% melhor é +10%.
- A duração do ciclo está no denominador: cortar de 90 para 81 dias (−10%) eleva a velocidade em **11,1%**, um pouco mais que um ganho de 10% no numerador.
- Ela mistura uma foto do momento (oportunidades abertas) com taxas históricas. US$ 10.000 × 90 = US$ 900.000 não significa que US$ 900.000 vão fechar no próximo trimestre; para isso, use a checagem de cobertura abaixo.
- Calcule por segmento. Um número combinado com alguns negócios enterprise grandes diz pouco a um time de SMB.

## Cobertura: pondere por etapa e depois compare

"Cobertura de 3-4x" é um atalho. A cobertura de que você precisa é **1 ÷ o win rate do pipeline que você está contando**: com win rate de 25% você precisa de 4x; com 40%, de 2,5x.

Cheque um trimestre em três passos:

1. **Conte apenas o pipeline que pode fechar neste trimestre**: data de fechamento dentro do período, não fechado e além da sua primeira etapa qualificada.
2. **Pondere cada etapa pelo seu win rate histórico dentro do trimestre**: dos negócios que estavam naquela etapa com data de fechamento no trimestre, que fração fechou como closed-won *naquele trimestre*? Negócios que escorregaram contam como não ganhos.
3. **Compare o valor esperado com a meta restante.**

### Exemplo prático

Meta do trimestre US$ 1.200.000; já closed-won US$ 300.000; restante **US$ 900.000**.

| Etapa | Valor em aberto | Win rate no trimestre | Esperado |
|-------|-----------------|-----------------------|----------|
| Discovery | US$ 1.000.000 | 15% | US$ 150.000 |
| Proposta | US$ 800.000 | 40% | US$ 320.000 |
| Negociação | US$ 500.000 | 70% | US$ 350.000 |
| **Total** | **US$ 2.300.000** | | **US$ 820.000** |

A cobertura bruta é 2.300.000 ÷ 900.000 = **2,56x**, o que parece apertado, mas próximo. O valor esperado é de **US$ 820.000**, uma **lacuna de US$ 80.000**. Fechá-la com novo pipeline de Discovery a 15% exigiria cerca de US$ 533.000 criados *e* fechados no trimestre, o que é improvável num ciclo de 90 dias. A decisão é antecipar negócios em estágio avançado ou redefinir o forecast, não pedir mais topo de funil ao marketing neste trimestre.

## Pipeline originado vs. influenciado

Concorde com estas definições antes de reportar a contribuição do marketing:

| Termo | Definição | Soma o pipeline total? |
|-------|-----------|------------------------|
| **Originado (sourced)** | Uma origem por oportunidade, definida a partir de um campo travado na criação (por ex., a origem original da conta ou do contato principal antes de a oportunidade existir) | Sim, cada oportunidade é contada uma vez |
| **Influenciado (influenced)** | A oportunidade teve pelo menos um toque de marketing em uma janela definida antes da criação ou do fechamento | Não, o mesmo negócio conta para cada canal que o tocou |

- **Trave o campo de origem.** Se os vendedores podem sobrescrever a origem depois da criação, o pipeline originado deriva para quem editou por último.
- **Nunca some o pipeline influenciado entre canais** para compará-lo ao pipeline total. Ele passará de 100% por construção.
- **Reporte "desconhecido" como uma linha própria.** Espalhar proporcionalmente os negócios de origem desconhecida entre os canais esconde um problema de rastreamento.
- **Originado não é incremental.** Um negócio que o marketing originou poderia ter chegado de qualquer jeito. Para saber se um canal causou pipeline, use um teste de holdout ou de incrementalidade (veja a skill **attribution**).

## O que extrair do CRM

| Necessidade | HubSpot | Salesforce |
|-------------|---------|------------|
| Coorte de oportunidades | Deals: Create date, Close date, Amount, Deal stage, Pipeline | `Opportunity`: `CreatedDate`, `CloseDate`, `Amount`, `StageName`, `IsClosed`, `IsWon` |
| Datas de entrada nas etapas | `hs_v2_date_entered_{stage_id}` em deals e contatos | `OpportunityHistory` (mudanças em Stage, Amount, Probability, Close Date) |
| Ligação lead → oportunidade | Datas de entrada nos lifecycle stages do contato mais as associações com deals | `Lead`: `IsConverted`, `ConvertedDate`, `ConvertedOpportunityId` |
| Origem | Original source no contato/empresa, copiada para uma propriedade travada do deal por um workflow seu na criação | `Opportunity.LeadSource` ou um campo customizado de origem travado |

- As propriedades v2 de entrada em etapa do HubSpot não preenchem uma data para uma etapa pulada, então uma data de entrada em branco pode significar "pulou", não "nunca chegou". Aplique sua regra de estágio pulado de forma explícita.
- Verifique a data mais antiga em que cada fonte de histórico é confiável (por exemplo, quando o rastreamento do histórico de campos foi ativado) e não calcule coortes anteriores a ela.
- Exclua contas de teste e internas da mesma forma que na seção de métricas de pipeline da skill principal.
- Extraia também os registros closed-lost e desqualificados. Analisar só os negócios ganhos infla todas as taxas.

Referências de campos: [Salesforce Opportunity](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunity.html), [OpportunityHistory](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunityhistory.html), [Lead](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-lead.html); [anúncio das propriedades de etapa v2 do HubSpot](https://community.hubspot.com/t/upcoming-sunset-of-legacy-stage-calculated-properties-for-contacts-and-deals/114378).

## Modos de falha comuns

- **Planejar com benchmarks.** Faixas do setor servem para checagem de sanidade; os planos usam suas coortes maduras.
- **Razões de período no plano.** Elas oscilam com o volume e misturam duas coortes.
- **Um funil combinado** entre segmentos com tickets ou ciclos muito diferentes.
- **Ignorar o lag.** O pipeline criado neste trimestre, num ciclo de 90 dias, fecha em sua maioria no próximo.
- **Regras de cobertura fixas.** 3x é pouco com win rate de 20% e demais com 50%.
- **Contar negócios que escorregaram como vitórias em aberto.** O histórico de adiamentos faz parte do win rate dentro do trimestre.
- **Pipeline influenciado apresentado como originado**, ou somado entre canais.

## Saída

Ao ser pedido para fazer a matemática de pipeline, entregue: os dados de entrada usados e as coortes de origem (com contagens), a cadeia de trás para frente por segmento, o deslocamento de tempo, uma tabela de cobertura ponderada por etapa para o trimestre atual e a única decisão para a qual ela aponta. Sinalize qualquer taxa baseada em coorte imatura ou pequena.
