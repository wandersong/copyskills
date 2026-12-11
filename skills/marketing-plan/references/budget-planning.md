# Planejamento de Orçamento — Métodos científicos para definir o orçamento de marketing

O problema da maioria dos orçamentos de marketing de SaaS é que eles saem do nada — um número que, na melhor das hipóteses, não limita demais o crescimento, mas também não se ancora na economia de aquisição de clientes. O resultado: quando alguém pergunta "por que esse número?", não há resposta.

Dois métodos científicos resolvem isso. Use um (não os dois) na Seção 8 (Receita) e na Seção 10 (visão de 12 meses) de todo plano.

Trecho adaptado de *Founding Marketing*, de Corey Haines.

## Conteúdo
- [Método 1: Baseado em receita (5–40% da receita anual)](#método-1--baseado-em-receita-540-da-receita-anual)
- [Método 2: Baseado em meta (engenharia reversa a partir da meta de receita)](#método-2--baseado-em-meta-engenharia-reversa-a-partir-da-meta-de-receita)
- [O caminho de crescimento de VC (regra 3-3-2-2-2)](#o-caminho-de-crescimento-de-vc-regra-3-3-2-2-2)
- [Calculando o CAC (combinado, não só mídia paga)](#calculando-o-cac-combinado-não-só-mídia-paga)
- [A checagem de realidade sobre previsões](#a-checagem-de-realidade-sobre-previsões)
- [Como isso entra no plano](#como-isso-entra-no-plano)
- [Quando escolher cada método](#quando-escolher-cada-método)

## Método 1 — Baseado em receita (5–40% da receita anual)

**Direção:** orçamento → meta de receita.

Você começa pelo que a empresa pode gastar com marketing sem sufoco e depois projeta qual receita esse gasto pode gerar de forma plausível.

### As faixas

| Postura | % do ARR | Quando usar |
|---|---|---|
| **Conservadora (preserva o lucro)** | 5% | Negócio estabelecido focado em distribuição de lucro; bootstrapped; base de clientes trazida pelo fundador |
| **Crescimento padrão** | 15–25% | A maioria dos SaaS saudáveis na faixa de seed a Série A |
| **Crescimento agressivo (aplicando capital captado)** | até 40% | Rodada recente, mandato para aplicar rápido, conselho aceita o burn |

Como referência: empresas de SaaS de capital aberto costumam reportar gastos de vendas e marketing entre 20% e 55% da receita (a Zoom historicamente ficou entre 20% e 55% ao longo dos anos).

### A conta (exemplo conservador)

Negócio com US$ 1 milhão de ARR, alocação de 5%:

- Orçamento anual de marketing: **US$ 50.000**
- CAC combinado: US$ 100 → dá para adquirir **500 novos clientes**
- ARPC: US$ 50/mês → acrescenta **US$ 300 mil** ao ARR
- Suponha 85% de retenção de receita tanto para a base inicial quanto para as novas aquisições, sem expansão/reativação. Esta é uma premissa ilustrativa, não uma previsão medida.
- ARR inicial retido: 85% × US$ 1 milhão = **US$ 850 mil**
- ARR retido dos novos clientes: 85% × US$ 300 mil = **US$ 255 mil**
- Variação líquida: US$ 255 mil − US$ 150 mil perdidos da base inicial = **+US$ 105 mil de ARR**
- Meta de fim de ano sob essas premissas: **US$ 1,105 milhão de ARR**

### A conta (exemplo agressivo)

Negócio com US$ 1 milhão de ARR, alocação de 40%:

- Orçamento anual de marketing: **US$ 400.000**
- CAC combinado: US$ 100 → dá para adquirir **4.000 novos clientes**
- ARPC: US$ 50/mês → acrescenta **US$ 2,4 milhões** ao ARR
- Com as mesmas premissas ilustrativas de 85% de retenção de receita: US$ 850 mil de ARR inicial retido + US$ 2,04 milhões de ARR retido dos novos clientes = **US$ 2,89 milhões de ARR no fim do ano**. O número de US$ 3,4 milhões exigiria nenhuma perda de receita em nenhuma das duas coortes.

### Duas chaves para o método funcionar

1. **Conheça o seu CAC combinado** (veja "Calculando o CAC" abaixo)
2. **Case o percentual de alocação com a sua ambição real.** Um fundador que roda com 5% de alocação enquanto diz ao conselho que espera triplicar a receita está emitindo dois sinais incompatíveis.

## Método 2 — Baseado em meta (engenharia reversa a partir da meta de receita)

**Direção:** meta de receita → orçamento.

Você começa pela meta de receita e volta pelas unit economics até derivar o orçamento necessário para atingi-la. Melhor para:

- Empresas que estão começando (ainda sem histórico de CAC, trabalhando a partir de primeiros princípios)
- Empresas que esperam capital externo (precisam defender o valor pedido)
- Empresas que usam financiamento baseado em receita (Pipe, Capchase, Founderpath)

### A fórmula

```
ARR retido necessário dos novos clientes = max(0, ARR final-alvo − ARR retido da base inicial)
ARR retido da base inicial = ARR inicial × Retenção líquida de receita da base existente
Novos clientes = ceil(ARR retido necessário dos novos clientes / (ARPC × 12 × Retenção da nova coorte))
Orçamento de aquisição = Novos clientes × CAC
```

Use a retenção de receita para fazer a ponte do ARR, não a retenção de logos, a menos que se assuma explicitamente que os clientes têm valores iguais. A retenção líquida de receita da base existente pode incluir expansão/contração; não some de novo. A retenção da nova coorte deve refletir o momento da aquisição e a exposição restante até o fim do ano, não automaticamente uma taxa de ano inteiro. Se a base retida já atinge a meta, esta fórmula não exige nenhuma aquisição adicional. As [definições de movimentos de MRR/ARR](https://help.chartmogul.com/article/158-chart-mrr-movements) separam novos negócios de expansão, contração e churn.

### Exemplo prático: US$ 1 milhão de ARR → US$ 2 milhões de ARR

Suponha ARPC mensal de US$ 50, CAC de US$ 100, 85% de retenção de receita na base existente e uma retenção ilustrativa de 85% nas novas aquisições. Não se assume nenhuma expansão/reativação.

Passo 1 — Reter a base inicial
US$ 1.000.000 × 0,85 = **US$ 850.000 de ARR inicial retido**

Passo 2 — ARR retido necessário dos novos clientes
US$ 2.000.000 − US$ 850.000 = **US$ 1.150.000** — as aquisições precisam repor os US$ 150 mil perdidos da base, além de entregar o aumento líquido de US$ 1 milhão.

Passo 3 — ARR retido no fim do ano por cliente adquirido
US$ 50 × 12 × 0,85 = **US$ 510**

Passo 4 — Clientes e orçamento de aquisição
ceil(US$ 1.150.000 / US$ 510) = **2.255 novos clientes**
2.255 × US$ 100 = **US$ 225.500 de orçamento de aquisição**, antes do buffer abaixo.

Conferência: US$ 850.000 + 2.255 × US$ 510 = **US$ 2.000.050 de ARR no fim do ano**. Orçar apenas para o aumento líquido de US$ 1 milhão faria a meta ser perdida, porque ignora as perdas dos clientes existentes.

Quando alguém perguntar como você chegou ao orçamento, percorra os quatro passos. É defensável.

### Por que esta fórmula e não algo mais simples

Os quatro passos reconciliam a meta com a base que sobrevive, depois convertem a lacuna restante de ARR em novos clientes retidos e custo de aquisição. Mantenha separadas a retenção da base existente e a da nova coorte, para que a receita de reposição não seja omitida nem contada duas vezes.

### Buffer obrigatório

**Sempre acrescente de 10 a 20% como "orçamento experimental"** por cima do resultado da fórmula. O CAC é a principal dependência; se o CAC vier 50% acima do estimado, o efeito em cascata é perder a meta de receita. É muito mais barato superestimar o CAC do que subestimá-lo.

O orçamento experimental também financia os experimentos que encontram o seu próximo canal antes que o atual estabilize (veja `growth-patterns.md` — curvas em S de canais).

## O caminho de crescimento de VC (regra 3-3-2-2-2)

Quando uma empresa passa de US$ 1 milhão de ARR e capta uma Série A, o benchmark implícito que os VCs esperam é:

| Ano | Múltiplo de ARR | ARR acumulado (partindo de US$ 1 milhão) |
|---|---|---|
| Ano 0 | — | US$ 1 milhão |
| Ano +1 | 3× | US$ 3 milhões |
| Ano +2 | 3× | US$ 9 milhões |
| Ano +3 | 2× | US$ 18 milhões |
| Ano +4 | 2× | US$ 36 milhões |
| Ano +5 | 2× | US$ 72 milhões |
| Ano +6 | 2× | US$ 144 milhões |
| Ano +7 | 2× | US$ 288 milhões |

Essa é a regra 3-3-2-2-2. Útil quando:

- O plano precisa mapear marcos de 12 e 36 meses às expectativas de VC
- O fundador está no meio de uma captação e o conselho precisa ver um caminho plausível até a próxima rodada
- A Seção 10 (visão de 12 meses) precisa de âncora em um benchmark do setor, não apenas na ambição interna

A maioria das empresas não bate essa meta. Tudo bem. Conhecer o benchmark dá ao time uma razão defensável para igualá-lo ou para escolher explicitamente não fazê-lo.

## Calculando o CAC (combinado, não só mídia paga)

Se não há CAC histórico, use uma base: **um ano de receita do menor plano pago.** Aplique o orçamento, capture dados reais de CAC e substitua a base pelo número medido no próximo ciclo de planejamento.

Para um cálculo de CAC estabelecido, **o CAC precisa ser combinado.** Inclua:

- Salários de marketing (custo total carregado, não só o salário-base)
- Gasto com anúncios
- Custos da stack de tecnologia de marketing
- Custos de produção de conteúdo (redatores, designers, editores de vídeo)
- Retainers de agências / freelancers
- Salários de SDR / BDR, se houver outbound
- Ferramentas (CRM, automação de marketing, analytics)

Depois divida pelo número de novos clientes adquiridos no período. Esse número combinado é o que deve ser usado em qualquer um dos métodos de orçamento.

O erro a evitar: calcular o CAC só com o gasto em anúncios. Uma empresa que "não roda anúncios" ainda tem um CAC — ele só está escondido no time de conteúdo, no tempo do fundador, no freelancer de SEO, no estande da conferência.

## A checagem de realidade sobre previsões

Todo este framework deriva um orçamento e uma meta de receita — não uma previsão mês a mês de 12 meses com precisão de centavos.

**A menos que a empresa seja de capital aberto, toda previsão é um palpite bem informado.** Nenhuma startup com menos de US$ 100 milhões de ARR acerta previsões mês a mês de forma confiável. O enquadramento honesto para o plano:

- A meta anual é uma direção de viagem defensável
- O orçamento é o compromisso de recursos que torna a meta plausível
- O roadmap de 90 dias (Seção 9) é o que é acionável agora
- Variação mês a mês é esperada; a revisão trimestral é quando o plano se ajusta

O que é acionável: como aplicar o orçamento, quais movimentos concretos executar, o que ajustar quando chegarem dados reais.

O que não é acionável: tentar prever tráfego, pipeline, curvas de retenção, taxas de conversão e mix de canais até a casa decimal e esperar que a previsão se sustente. Fundadores que superengenheiram a previsão tendem a passar o período do plano explicando variações em vez de executar.

**Regra para o plano:** o número do orçamento é honesto. A meta anual é honesta. A projeção mês a mês é ilustrativa.

## Como isso entra no plano

| Seção | O que incluir |
|---|---|
| **3 (Estado atual)** | Gasto mensal atual de marketing aberto por linha (mídia paga, ferramentas, conteúdo, headcount, retainers). Calcule a alocação atual em %-do-ARR. |
| **8 (Receita)** | A tabela de unit economics (CAC, ARPC, churn) que alimenta o método de orçamento escolhido. |
| **10 (Visão de 12 meses)** | Aplique o Método 1 ou o Método 2 para derivar o orçamento de 12 meses e a meta de receita resultante. Ancore na regra 3-3-2-2-2 se for Série A+ com apoio de VC. |
| **11 (Stack de ops)** | Mostre a alocação do orçamento pelos estágios do AARRR — qual % para Aquisição, Ativação etc. O mapeamento da stack de ops indica quais linhas crescem quando a próxima faixa de funding é liberada. |
| **13 (Decisões em aberto)** | Se o CAC é desconhecido ou contestado, sinalize-o como a decisão em aberto de maior impacto — todos os outros números dependem dele. |

## Quando escolher cada método

- **Método 1 (Baseado em receita)** quando a empresa tem dados históricos de CAC, uma postura de lucro/burn e a pergunta é "dada a nossa postura, qual é uma meta plausível".
- **Método 2 (Baseado em meta)** quando a empresa tem uma meta específica (mandato do conselho, marco de VC, alvo de captação) e a pergunta é "de que orçamento precisamos para atingi-la".

Para a maioria dos planos na faixa de seed a Série A, o Método 2 é mais útil — ele força a conversa sobre se a meta está financiada.
