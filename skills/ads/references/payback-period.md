# Orçamento por período de payback

O portão antes de toda decisão de canal: **eu consigo bancar este canal?** A publicidade precisa ser **determinística**: US$ 1 entra, mais de US$ 1 sai, em um relógio que você consegue nomear. O período de payback (Payback Period) é como você define o relógio.

## Mate primeiro o LTV:CAC

**O LTV:CAC é uma métrica inútil e, muitas vezes, destrutiva.** Parece rigorosa e costuma ser uma mentira. Quatro falhas:

1. **Ele presume que todos os clientes dão churn.** O LTV embute uma morte eventual para toda conta. Seus melhores clientes não dão churn: eles se acumulam. Uma métrica que escreve de antemão o obituário de todos subestima a sua base real.
2. **Ele presume que o churn tem tempo uniforme.** Não tem. Os dados da Baremetrics mostram que **ocorre mais churn nos primeiros 3 meses do que em qualquer outra janela**: concentrado no início, não suave. O LTV blended dilui esse pico em uma média plana e esconde o risco real (e a conta real do payback).
3. **Ele esconde a variância por plano sob um ARPU blended.** Um plano de US$ 9/mês e um de US$ 999/mês são tirados em média em um único número que não descreve nenhum dos dois. Os canais, o criativo e o payback que funcionam para o comprador de US$ 9 não têm nada a ver com os do comprador de US$ 999, mas o LTV:CAC blended diz "3:1, estamos bem" e você escala a coisa errada.
4. **Ele ignora o atraso da receita.** Trials gratuitos, planos gratuitos e ciclos de venda longos significam que o dinheiro chega semanas ou meses depois de o CAC ser gasto. O LTV:CAC trata aquisição e receita como simultâneas. Não são. A lacuna é onde as startups ficam sem caixa.

Um LTV:CAC "saudável" de 3:1 pode estar em cima de um canal que quebra você, porque a razão nunca pergunta *quando o dinheiro volta*.

## A substituição: o período de payback

**Razão apenas sobre receita = CAC / ARPU mensal.** Para a recuperação do custo de aquisição, use o **payback sobre margem bruta = CAC / (ARPU mensal × margem bruta)**, com a margem bruta como fração. A razão apenas sobre receita presume 100% de margem bruta; exclui os custos de entrega. Veja [a definição de CAC payback](https://chartmogul.com/saas-metrics/cac-payback/).

A razão simplificada é em **meses** e presume lucro bruto mensal estável, sem churn nem atraso de cobrança. **Uma meta de 3–12 meses é uma referência de planejamento.** Escolha uma meta conforme o seu runway de caixa, margens e recuperação por coorte; uma razão mais curta ou mais longa, por si só, não justifica mudar o gasto.

Por ser por coorte e por plano (não blended), ela expõe exatamente o que o LTV:CAC esconde.

### Exemplo prático: mesmo CAC, payback totalmente diferente

Digamos que um canal custe **US$ 300 para adquirir um cliente** (CAC = US$ 300). A tabela abaixo é apenas sobre receita, antes dos custos de entrega e do churn; é uma comparação, não uma licença para escalar:

| Plano | ARPU (mensal) | Razão apenas sobre receita = CAC / ARPU | Veredito |
|------|---------------|----------------------|---------|
| Starter | US$ 9 | 300 / 9 = **33,3 meses** | Não financie aquisição paga para este plano. 33,3 meses antes de custos e churn, e mais ainda quando a margem entrar. |
| Pro | US$ 99 | 300 / 99 = **3,0 meses** | Confira a margem primeiro. Com 80% de margem bruta são 3,8 meses; com 20% são 15,2 meses, lento demais para escalar. |
| Enterprise | US$ 999 | 300 / 999 = **0,3 mês** | Escale, depois de confirmar quando o dinheiro é de fato recebido (faturas anuais, prazos de net-60). |

Mesmo CAC não implica a mesma capacidade de bancar. Com 20% de margem bruta, o plano de US$ 99 leva 300 / (99 × 0,20) = **15,2 meses** mesmo antes do churn, apesar da razão de 3,0 meses sobre a receita. Compare os planos separadamente e verifique os custos de entrega antes de aprovar o gasto.

O movimento prático: calcule a recuperação **por plano (ou por coorte)** contra a margem, a retenção e o timing de caixa medidos. Use a meta de 3–12 meses como premissa de planejamento a comparar com o runway, não como uma regra universal de aprovação.

## Recuperação por coorte: considere quando o churn acontece

`CAC / (ARPU × retenção anual)` não é payback descontado. Um único percentual de retenção de fim de ano não consegue identificar o caminho de recuperação mensal. O desconto pelo valor do dinheiro no tempo exige uma taxa de desconto explícita; a retenção descreve a sobrevivência dos clientes.

Para uma coorte, ache o primeiro mês em que o lucro bruto acumulado por cliente adquirido original cobre o CAC:

```
Cumulative recovery through month n = sum(ARPU_t × gross_margin_t × retained_fraction_t)
```

Use a receita retida medida por cliente original quando disponível; não multiplique pela retenção de novo. Inclua o atraso de cobrança ao avaliar a recuperação de caixa. Se a coorte observada ainda não recuperou o CAC, reporte isso em vez de inventar uma data de payback.

Exemplo: CAC de US$ 300, ARPU de US$ 99 e 80% de margem bruta. Duas coortes retêm 70% no mês 12:
- Perda cedo: 70% retidos em todos os meses 1–12 → US$ 55,44 de lucro bruto mensal por cliente original; a recuperação cruza US$ 300 pela primeira vez no **mês 6**.
- Perda tarde: 100% retidos nos meses 1–11, 70% no mês 12 → US$ 79,20 nos primeiros onze meses; a recuperação cruza US$ 300 no **mês 4**.

A antiga razão de retenção única dá os mesmos 4,3 meses às duas coortes e ignora a margem bruta. A recuperação real delas difere apesar da retenção idêntica no fim do ano.

## Usando como portão de canal

1. Calcule o CAC do canal (all-in: gasto / clientes, incluindo criativo e gestão).
2. Calcule o payback sobre margem bruta e confira o caminho de recuperação medido da coorte, incluindo o timing da cobrança da receita.
3. Compare a recuperação com o runway e a meta escolhida (a faixa de 3–12 meses é uma referência de planejamento). Não escale com base em uma razão apenas sobre receita ou em um multiplicador de retenção anual.
4. Refaça todo mês: o CAC sobe conforme você escala; o portão se move junto.

Isso se combina com a conta de CPL/CPC de breakeven em [b2b-paid-playbook.md](b2b-paid-playbook.md): o breakeven diz o *máximo* que você pode pagar por lead; o payback diz *por quanto tempo o seu caixa fica preso*: você precisa dos dois para escalar sem secar.

## Duas regras adjacentes

**OOH sem amplificação social é desperdício de dinheiro.** A mídia out-of-home (outdoors, transporte, impresso) não tem clique, pixel nem loop determinístico por conta própria. Só se paga quando é planejada para ser fotografada, postada e amplificada nas redes: o OOH compra o momento, o social compra o alcance. Rodar OOH sem um plano social é comprar awareness que você não consegue medir nem acumular.

**Momentum narrativo** (copy de anúncio): os anúncios de melhor desempenho levam uma história adiante em vez de repetir um pitch: cada linha conquista a seguinte, criando tensão até o CTA em vez de despejar as funcionalidades de início. Combine com a disciplina de **testar uma variável por vez** (copy, depois criativo, depois público) para saber o que de fato moveu o payback. A profundidade sobre os dois está na skill **ad-creative**; este arquivo só os sinaliza como alavancas que mudam o seu CAC.

---

*Fonte: Corey Haines, *Founding Marketing*, cap. 7 ("Spend budget where customers spend their time"). As metas de payback e o achado da Baremetrics sobre o churn dos primeiros 3 meses são relatados por profissionais: recalibre contra os dados de coorte da sua própria base. Para a atribuição das entradas do CAC, veja a skill **attribution**; para definir o ARPU e a estrutura de planos, veja a skill **pricing**.*
