# Lendo Campanhas Pequenas

A maior parte do outbound real começa com 20 a 100 leads por campanha. Nesse tamanho, as pessoas ou declaram um vencedor depois de um punhado de envios ou nunca decidem nada. Esta referência cobre o que uma campanha pequena pode e não pode dizer, quando lê-la e as regras padrão para manter, estender ou encerrar uma fonte.

Conteúdo: [positivas esperadas](#comece-pelas-positivas-esperadas) · [o que um teste detecta](#o-que-um-teste-consegue-detectar) · [espere pela etapa 2](#espere-pela-etapa-2) · [classifique toda resposta](#classifique-toda-resposta) · [regras de decisão](#regras-de-decisão) · [coortes](#coortes) · [inconclusivo](#inconclusivo-é-um-resultado) · [cadência](#cadência-de-leitura) · [o relatório semanal](#o-relatório-semanal)

A estrutura das campanhas, os quatro slots de variantes e o ledger estão em [experiment-design.md](experiment-design.md). Os números abaixo vêm de três projetos rodados dessa forma.

## Comece pelas positivas esperadas

Antes de ler qualquer campanha, calcule quantas positivas ela deveria produzir se nada de especial estivesse acontecendo:

**Positivas esperadas = contatados × a sua taxa de positivas**

No único projeto com volume suficiente para medir, a taxa foi de cerca de 0,4 positivas por 100 contatados. Nessa taxa:

| Contatados | Positivas esperadas | Chance de zero positivas em uma fonte que é apenas mediana |
|-----------|--------------------|---------------------------------------------------------------|
| 20 (um slot de variante) | 0,08 | 92% |
| 80 (uma campanha) | 0,32 | 73% |
| 300 | 1,2 | 30% |
| 1.000 | 4 | 2% |

Use a sua própria taxa quando tiver algumas centenas de contatados. Até lá, 0,4 por 100 é uma suposição cautelosa de partida, não um benchmark.

## O que um teste consegue detectar

Comparar duas variantes exige positivas suficientes no controle para enxergar uma diferença. Para captar um ganho real em cerca de 80% das vezes, o braço de controle precisa esperar aproximadamente:

| Ganho que você quer detectar | Positivas esperadas no braço de controle | Contatados por braço a 0,4 por 100 | A 2 por 100 |
|-------------------------|---------------------------------------|----------------------------------|--------------|
| 3× | cerca de 7 | cerca de 1.750 | cerca de 350 |
| 2× | cerca de 20 | cerca de 5.000 | cerca de 1.000 |

(Teste unilateral com 5% de significância, comparando dois braços de tamanho igual. Ganhos menores exigem muito mais.)

O que isso significa na prática:

- **Uma única campanha de 80 leads não consegue comparar variantes.** Cada slot recebe 20 leads e espera bem menos de uma positiva. Leia os slots somente somados entre campanhas (veja [experiment-design.md](experiment-design.md)).
- **Uma única campanha só consegue triar uma fonte**, distinguindo "não há nada aqui" de "claramente viva". É isso que as regras de decisão abaixo fazem.
- **Ganhos abaixo de cerca de 3× são ruído nesses volumes.** Quando a diferença entre duas variantes é pequena, pare de ajustar e teste uma mudança maior: outra fonte, oferta ou pedido.
- **Informe as contagens ao lado de toda taxa.** "1 positiva em 80" é honesto. "1,25% de taxa de positivas" parece uma medição.

## Espere pela etapa 2

Os follow-ups trazem as respostas. No maior projeto, 15 de 27 respostas humanas vieram depois da etapa 1, e uma positiva veio na etapa 4. A única resposta de outra campanha veio na etapa 2.

- **Não leia uma campanha antes de a etapa 2 ter saído** para toda a coorte.
- **A leitura final espera pela última etapa** mais alguns dias para respostas tardias.

## Classifique toda resposta

A maioria das respostas não é boa notícia. Em um trimestre, cerca de 15 de 22 respostas humanas foram não, descadastro ou pessoa errada. Classifique toda resposta com os tipos de [reply-handling.md](reply-handling.md) e depois conte as positivas e as calls. A taxa bruta de resposta sobe quando mais gente diz não.

Mais um dado que vale conhecer: uma resposta de um caractere ("1") a um e-mail de despedida numerado foi uma positiva. Um único caso, mas incluir o menu não custa nada.

## Regras de decisão

Padrões para começar e ajustar quando você tiver as suas próprias taxas. Cada uma pressupõe uma coorte de cerca de 80 leads que terminou pelo menos a etapa 2:

| Decisão | Regra padrão |
|----------|--------------|
| **Manter e repor** uma fonte | 2+ positivas, ou 1 call agendada, a cada ~80 leads |
| **Estender** | 1 positiva: rode mais uma coorte do mesmo tamanho da mesma fonte |
| **Encerrar** | 0 positivas depois que a coorte termina a etapa 2 |
| **Promover um slot de variante** a novo padrão | 3+ positivas e pelo menos 2 a mais que todos os outros slots, somadas entre campanhas |
| **Insight entre marcas** | Roda como teste primeiro na outra marca; vira padrão lá só depois de vencer duas vezes |

**Entenda o que a regra de encerrar faz.** Com 0,4 positivas por 100, uma fonte mediana produz zero positivas em uma coorte de 80 leads cerca de 73% das vezes, e uma fonte três vezes melhor que a média ainda faz isso cerca de 38% das vezes. Então "encerrar" significa "não é claramente melhor que a média", não "morta comprovada". Essa troca é deliberada: a regra caça fontes várias vezes melhores que a sua linha de base e gasta pouco com o resto. A regra de estender é a proteção para o caso limítrofe. Se boas fontes forem escassas, estenda em vez de encerrar uma fonte em que você tem um bom motivo para acreditar, e diga isso no ledger.

A regra de manter, de 2 positivas por 80 leads, equivale a cerca de 2,5 por 100, mais de seis vezes a linha de base de 0,4. Uma fonte que a atinge vale ser reposta, mesmo que uma coorte não consiga dizer exatamente o quão boa ela é.

## Coortes

- **Cerca de 80 leads por campanha**, carregados uma vez, percorrendo todas as etapas e depois lidos. São 20 por slot de variante.
- **Não despeje leads aos poucos em uma campanha que você está lendo.** Leads novos zeram o relógio e embaçam a leitura. Reponha com uma nova coorte (veja reposições em [sending-ops.md](sending-ops.md)).
- **Dimensione a onda pelas caixas que você tem**, não pelos leads que você tem. A conta de capacidade está em [sending-ops.md](sending-ops.md).

## Inconclusivo é um resultado

Escreva **inconclusivo** no ledger quando uma coorte terminar sem positivas suficientes para decidir, e siga em frente. Não mude o texto por causa de menos de cerca de 3 positivas.

Coisas que pareceram sinais nesses projetos e não eram:

- Aberturas genéricas por sinal: 1 resposta em 27 contatados, e era um descadastro
- Duas variantes de oferta testadas em 13 leads no total
- Sequências personalizadas por IA: 0 respostas em 30 contatados

Nenhuma delas prova que a ideia é ruim. Cada uma é pequena demais para dizer qualquer coisa, que é o sentido do status inconclusivo.

## Cadência de leitura

- **Primeira leitura:** 10 dias úteis após o primeiro envio. Geralmente só o suficiente para captar problemas de encanamento e positivas precoces.
- **Leitura final:** cerca de 4 semanas após o primeiro envio, quando a última etapa e alguns dias de respostas tardias já estiverem contados.
- **Prazo:** nenhuma campanha passa de 6 semanas sem uma decisão de manter, estender, encerrar ou inconclusivo.

## O relatório semanal

Mantenha o mesmo formato toda semana, nesta ordem:

```
1. Calls agendadas e positivas desta semana, por nome ou conta
   (contagem de cada uma, com a campanha e o slot que as produziram)

2. Alertas de encanamento
   Campanhas sem enviar, leads travados em pendente, caixas pausadas ou
   desconectadas, taxa de bounce, pontuações de warmup, dias de pista
   de leads (a checagem diária em sending-ops.md)

3. Por fonte: campanha | contatados | etapa alcançada | respostas | positivas | calls | status
4. Por slot de variante, somado: slot | contatados | positivas | calls

5. Decisões: manter, estender, encerrar, inconclusivo, e o que repõe a seguir
```

Calls e positivas vêm primeiro porque são o resultado. O encanamento vem em segundo porque, na prática, uma campanha parada ou uma caixa desconectada custa mais do que qualquer mudança de texto consegue ganhar.
