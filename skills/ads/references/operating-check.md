# A checagem operacional: revisão semanal da conta que termina em uma decisão

Uma checagem recorrente da conta só é útil se terminar em uma decisão que alguém possa executar. Uma lista de métricas sem decisão é teatro de relatório: todo mundo lê, nada muda e o problema que ela insinuava continua custando dinheiro.

Rode esta checagem semanalmente em toda conta, e diariamente em contas com testes ativos, lançamentos recentes ou gasto diário grande. Leva cerca de 15 minutos depois que os dados estão puxados. Combine com o [audit-guardrails.md](audit-guardrails.md), que rege o que conta como evidência.

## Entradas

Puxe sempre as mesmas entradas, para a mesma janela de comparação (este período vs o período anterior comparável, ou hoje vs os últimos 7 dias em uma checagem diária). Puxe também as mesmas métricas para os **últimos 6–8 períodos** (semanas em uma checagem semanal, dias da semana em uma diária). Essa faixa é a variância normal da conta, e a decisão HOLD abaixo depende dela:

- Gasto, orçamento e pacing por campanha
- Impressões, cliques, CPC, CTR, CPM e parcela de impressões perdida por orçamento e por ranking
- Conversões, CVR, CPA ou ROAS e valor de conversão, cada um com a janela de atribuição nomeada
- Qualidade do lead ou resultado posterior vindo do CRM, se a conta for de geração de leads
- Frequência e tendência de CTR dos anúncios de maior gasto
- Taxa de conversão da landing page por dispositivo, a partir do analytics
- Histórico de alterações do período (quem mudou o quê, quando)

Se uma entrada estiver indisponível, marque-a como **MISSING** e siga em frente. Não a estime.

## A checagem, em ordem

Trabalhe de cima para baixo. A ordem importa: um problema mais acima na lista explica sintomas mais abaixo, então pare na primeira causa real em vez de perseguir os efeitos dela.

| # | Pergunta | O que olhar | Causa típica quando mexeu |
|---|---|---|---|
| 1 | **O gasto mudou?** | Pacing vs orçamento, limites diários atingidos, limites de entrega, parcela de impressões perdida por orçamento | Mudança de orçamento, limite atingido, campanha limitada, problema de cobrança |
| 2 | **O tráfego mudou?** | Cliques, CPC, CTR, CPM, novos termos de busca ou posicionamentos | Pressão do leilão, um novo concorrente, deriva de tipo de correspondência, um pico de posicionamento |
| 3 | **As conversões mudaram?** | CVR, CPA ou ROAS, valor de conversão, qualidade do lead | Mudança de oferta, sazonalidade, queda na qualidade do lead, defasagem de atribuição nos dias recentes |
| 4 | **O criativo fadigou?** | Frequência, CTR vs o próprio pico do anúncio, gasto concentrado em poucos anúncios envelhecendo | Saturação do público, nenhum conceito novo em rotação |
| 5 | **A landing page quebrou?** | Velocidade da página, erros de formulário ou de checkout, diferença de CVR entre mobile e desktop | Um deploy, um formulário quebrado, um script de rastreamento bloqueando a renderização |
| 6 | **O rastreamento quebrou?** | Contagens de conversão vs analytics e CRM, qualidade de correspondência de eventos, taxa de consentimento, importações offline | Tag removida, disparo duplicado, mudança no banner de consentimento, falha no job de importação |

Cruze o histórico de alterações com cada movimento. Uma métrica que mexeu no dia seguinte a uma edição de orçamento, a uma troca de estratégia de lances ou ao lançamento de um novo anúncio provavelmente mexeu por causa disso.

As mudanças das plataformas não aparecem no seu histórico de alterações. **Audite cada novo padrão na semana em que ele chega**, porque a plataforma pode ter alterado os seus anúncios sem que ninguém do time tenha encostado neles. Os exemplos atuais do Meta (navegação de produtos em anúncios existentes, códigos promocionais do seu site, Product showcase em anúncios criados por API, posicionamentos no Threads) estão nas [checagens de mudanças do Meta](meta-andromeda-playbook.md#checagens-de-mudanças-do-meta-em-dezembro-de-2026); as do Google estão nas [checagens de mudanças de dezembro de 2026](google-ads-audit-checklist.md#checagens-de-mudanças-de-dezembro-de-2026).

Os dias recentes contam menos conversões em qualquer conta com defasagem de conversão. Leia os últimos dias como incompletos e nunca declare uma tendência só a partir deles.

**Um período contra um período não é uma tendência.** Uma semana que parece ruim ao lado da anterior muitas vezes é só a anterior ter sido incomumente boa. Antes de dar qualquer decisão que não seja HOLD sobre uma métrica de performance, veja onde este período se situa em relação aos últimos 6–8 períodos: dentro dessa faixa é variância normal; fora dela, ou três ou mais períodos andando na mesma direção, é um movimento que merece FIX, TEST ou INVESTIGATE. Problemas de gasto, de rastreamento e de página quebrada são exceções: são fatos, não tendências, e não precisam de linha de base. Também são exceções os limiares de parada explícitos medidos contra uma meta, como custo por lead qualificado acima de 1,5× o TCPL no [sistema de decisão do Meta](meta-decision-system.md): eles disparam contra a meta mesmo quando a métrica está dentro da própria faixa de 6–8 períodos, porque um anúncio persistentemente ruim é normal para si mesmo. As faixas de fadiga criativa do sistema de decisão do Meta (frequência, custo e CTR contra as próprias janelas) e o guardrail de alcance contínuo dele estão isentos pelo mesmo motivo: já medem ao longo de semanas, não de um único período.

## A decisão

Toda checagem termina em **exatamente uma** decisão para a conta (e, opcionalmente, uma por campanha que mexeu):

| Decisão | Significado | Quando usar |
|---|---|---|
| **HOLD** | Não mude nada; confira de novo em 24 horas ou na próxima checagem programada | O movimento está dentro da faixa dos últimos 6–8 períodos (variância normal) e não é uma sequência de três períodos nem um limiar isento, a amostra é pequena demais, a campanha está em aprendizado ou a causa é defasagem |
| **FIX** | Um problema conhecido e nomeado, com correção conhecida | Um formulário quebrado, um orçamento limitado em uma campanha vencedora, um anúncio reprovado, uma tag de rastreamento que parou de disparar |
| **TEST** | Uma hipótese que vale gastar dinheiro para responder | Fadiga criativa com um novo conceito a tentar, uma mudança de estratégia de lances com volume suficiente, uma variação de landing page |
| **INVESTIGATE** | Ainda não dá para confiar nos dados, então nenhuma decisão sobre performance é possível | As conversões divergem entre plataforma, analytics e CRM; as contagens saltaram sem explicação de negócio; uma fonte está MISSING |

Regras para a decisão:

- **INVESTIGATE vence tudo.** Se o rastreamento está em dúvida, nenhuma decisão de performance é válida até que seja resolvido.
- **FIX nomeia o problema e a correção.** "A performance caiu" não é um FIX.
- **TEST nomeia a hipótese, a métrica e a regra de parada.** Um teste sem regra de parada vira uma mudança permanente que ninguém escolheu.
- **HOLD ainda precisa de um motivo.** Diga por que você está segurando e o que mudaria a decisão.
- **Nenhuma decisão mexe em dinheiro sozinha.** Mudanças de orçamento, lance, status e rastreamento vão para uma pessoa como rascunho (estado atual → mudança → efeito esperado → rollback) para aprovação.

Toda decisão termina com três listas curtas: **fatos** (nos dados), **hipóteses** (inferidas) e **dados faltantes** (o que mudaria a decisão).

## O relatório de sexta

Feche a semana com um relatório que um stakeholder consiga ler em um minuto.

1. **Resultados vs meta.** Uma linha por conta ou programa, marcada em verde, amarelo ou vermelho contra o CPA, ROAS ou meta de pipeline.
2. **O que mexeu e por quê.** Os dois ou três principais movimentos, cada um com uma causa provável e um nível de confiança (alto, médio, baixo).
3. **Decisões para a próxima semana.** Cada uma rotulada HOLD, FIX, TEST ou INVESTIGATE, com uma linha sobre o porquê.

Deixe de fora métricas sobre as quais ninguém vai agir. Se um número aparece no relatório, ele deve sustentar um resultado, uma causa ou uma decisão. Nomeie qualquer dado faltante que limite uma conclusão e deixe claro que qualquer mudança que mexa em dinheiro está aguardando aprovação.

## Transformando em hábito

Rode a checagem à mão por duas semanas antes de automatizar qualquer parte dela. As execuções manuais mostram quais entradas são difíceis de obter e quais decisões você continua tomando, e é isso que a automação precisa tratar. Quando for agendá-la, a skill **marketing-loops** cobre a execução de checagens recorrentes com estado entre as rodadas.

---

*Linhagem do framework: a checagem ordenada, a decisão de quatro opções e o relatório para stakeholders foram reexpressos a partir de "The Paid Ads Operator's Guide to Claude", de Marek Dąbrowski (Adlume, 2026-07-16), adaptados aos guardrails desta skill.*
