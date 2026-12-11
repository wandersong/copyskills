# Lendo os dados do Google Ads sem chegar a conclusões falsas

Carregue este arquivo antes de analisar, auditar ou reportar sobre uma conta do Google Ads, ou antes de decidir se deve pausar, manter ou escalar qualquer coisa nela. O [audit-guardrails.md](audit-guardrails.md) cobre como *pontuar* o que você achar. Este arquivo cobre como os dados *enganam* você antes de chegar lá.

Os relatórios do Google Ads são parciais por desenho e plausíveis por acidente. As visões padrão omitem dados sem avisar, os nomes de recursos sugerem conteúdos que eles não têm e contas pequenas produzem números que parecem achados. A maioria das conclusões erradas vem de não saber disso, não de raciocínio ruim.

Padrões de consulta e pegadinhas da API estão em [google-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/google-ads.md).

## O que os dados escondem

### Termos de busca são uma amostra, não o total

O Google oculta qualquer busca feita por pessoas de menos. Em contas de baixo volume, **50–65% dos cliques costumam não ter termo de busca divulgado.** Os termos visíveis são uma amostra não aleatória, enviesada para buscas comuns.

- Qualquer afirmação sobre "o que esta campanha está comprando" carrega a proporção: *dos 13 cliques que o Google divulga, de 33 no total.*
- Puxe o relatório **sem filtros primeiro**. Filtrar por `clicks > 0` também derruba todo termo só com impressões e, combinado com um `LIMIT` baixo, esconde a maior parte do quadro.
- **Nada recupera as buscas ocultas.** A busca nunca é repassada ao site, então GA4, PostHog ou um CRM conseguem mostrar o que cada sessão *fez* (cruzando por gclid), nunca o que foi *digitado*.

```
disclosed clicks = SUM(clicks in the search terms report)
total clicks     = campaign clicks for the same window
withheld         = total - disclosed
```

### Nomes descrevem intenções, não conteúdos

Um grupo de anúncios chamado "Competitor - Commercial" pode conter palavras-chave inteiramente informacionais. Uma campanha com nome de um tema pode segmentar outro. Leia a lista de palavras-chave e os termos de busca; trate todo nome como uma etiqueta que alguém digitou uma vez.

### "Conversões" são várias coisas em uma coluna

`metrics.conversions` conta as ações marcadas como primárias, mais qualquer ação secundária que a meta personalizada de uma campanha traga. `metrics.all_conversions` soma o resto. Confira as metas da campanha, além das configurações das ações. As conversões de uma campanha podem misturar um proxy de visualização de página, um cadastro de trial e uma demo agendada.

- Segmente por ação de conversão antes de chamar qualquer coisa de lead ou de demo.
- Confira o modelo de atribuição e a janela de clique de cada ação enquanto estiver lá.
- A atribuição baseada em dados também funciona com baixo volume, mas, com poucas conversões, a atribuição individual de crédito é frágil. Não leia muito na parcela de uma única campanha.

### Um grupo de anúncios pode mandar tráfego para várias páginas

Os anúncios carregam as próprias URLs finais, e páginas antigas ficam em rotação muito depois de uma nova landing page ir ao ar. Antes de concluir qualquer coisa sobre a performance de uma landing page, confira quais destinos estão sendo servidos e como o tráfego se divide entre eles.

### As datas são datas de clique

As conversões são atribuídas de volta ao clique de origem. Uma conversão registrada hoje pode aparecer datada de uma semana antes. Quando um cliente diz "tivemos uma conversão hoje" e a sua extração diz dia 11, os dois estão certos. Diga "clicou no dia 11".

### Nomes de campanha idênticos costumam ser braços de experimento

Braços de experimentos expirados herdam o nome da campanha-base e podem manter o status ENABLED sem servir nada. Confira `campaign.experiment_type` e `campaign.serving_status` antes de acreditar que existe uma duplicata.

### O histórico de alterações é curto: 30 dias com detalhe, 90 sem

`change_event` (antes e depois no nível do campo) cobre 30 dias. `change_status` cobre 90 dias, mas só diz qual recurso mudou, não o quê. Depois disso, a API não tem nada. Uma mudança de performance de quatro meses atrás pode não ter nenhuma explicação recuperável, então diga isso em vez de chutar uma.

### Outras pessoas estão mudando a conta

Equipe do cliente, regras automatizadas, scripts e agentes deixam alterações. Em `change_event`, `client_type` diz qual cliente fez a mudança: `GOOGLE_ADS_WEB_CLIENT` (a UI), `GOOGLE_ADS_API`, `GOOGLE_ADS_SCRIPTS`, `GOOGLE_ADS_AUTOMATED_RULE`, `GOOGLE_ADS_BULK_UPLOAD`, `GOOGLE_ADS_RECOMMENDATIONS`, `INTERNAL_TOOL` (ferramentas do lado do Google) e outros no enum. Reporte o cliente, não um palpite sobre quem ou por quê: uma mudança via API pode ser uma ferramenta de agência ou um script. As mudanças do Google Ads Editor não são devolvidas de forma alguma, então uma edição ausente não significa que ninguém a fez. Um padrão repetido de dia da semana e horário sob um mesmo usuário é um job agendado, não uma pessoa.

## A janela não é o quadro

Uma extração de 30 dias de uma campanha que roda desde a primavera é um recorte de uma série mais longa. O CPA recente pode diferir bastante do CPA de toda a vida.

- **Estabeleça há quanto tempo algo está rodando** antes de citar qualquer número de eficiência. Cite o recente e o de toda a vida quando divergirem.
- **Não agrupe através de mudanças de configuração.** Se lances, palavras-chave, orçamento, anúncios ou segmentação mudaram no meio da janela, o período é vários experimentos tirados em média.
- **Mudanças só de lance são um caso especial.** Invalidam comparações de custo e volume, mas deixam legíveis as questões de intenção e de público.
- **Estratégias de lances em aprendizado são ilegíveis.** `primary_status = LEARNING` significa: não julgue a performance nem otimize sobre ela. Consertar uma quebra verificada (rastreamento fora do ar, URL errada) continua vindo primeiro; veja [audit-guardrails.md](audit-guardrails.md).

## Números pequenos

A maioria dos falsos achados em contas pequenas são erros de tamanho de amostra com cara de insight. O ceticismo vale nos dois sentidos: uma conversão em um clique não prova mais do que zero conversões em cinco cliques refuta.

Zero conversões em N cliques só descarta taxas de conversão iguais ou acima de (95% de confiança):

| Cliques | Descarta CVR ≥ | O que dá para dizer |
|---|---|---|
| 5 | 45% | Nada. Zero é o resultado esperado |
| 10 | 26% | Ainda nada de útil |
| 30 | 10% | Dá para começar a duvidar de um CVR forte |
| 50 | 6% | Significativo para busca de alta intenção |
| 100 | 3% | Desempenho abaixo se o CVR de equilíbrio estiver acima de 3% |

Antes de chamar um gasto de desperdício, calcule com que taxa ele teria de converter para valer a pena mantê-lo:

```
break-even CVR = CPC ÷ target CPA
```

Se o CVR de equilíbrio estiver abaixo da faixa plausível para aquele tráfego, o termo não está falhando: está sem medição. Depois estime quanto tempo leva uma amostra legível ao volume atual de cliques. "Deixe rodar" só é uma resposta honesta quando vem com uma data em que você de fato vai saber. Com cinco cliques por mês, às vezes a resposta honesta é que você nunca vai saber.

## Documentos descrevem um dia; as contas se movem

Auditorias, documentos de status e propostas eram verdadeiros quando escritos. Todo número de performance neles está desatualizado até ser puxado de novo. As afirmações com mais chance de serem repetidas com confiança ("zero conversões", "verba desperdiçada", "intenção errada") são exatamente as que mudam. Leve a data junto com a afirmação: *conforme a auditoria do dia 2*.

## Declarando os achados

Saiba qual destes cada afirmação é:

- **Verificada**: puxada ao vivo nesta sessão, sem filtros e conciliada com um total
- **Inferida**: deduzida de dados verificados, pode estar errada
- **Defasada**: vinda de um documento, de uma sessão anterior ou do cliente, com a data anexada

Mantenha afirmações defasadas fora das frases voltadas ao cliente, a menos que estejam rotuladas como tais.

**O teste antes de qualquer coisa chegar a um cliente: ele consegue desmentir isto em um minuto com o próprio acesso à conta?** Ele tem os mesmos relatórios. Antecipe os limites primeiro (a proporção de cliques divulgados, o tamanho da amostra, as mudanças de configuração). Não custa nada, já que ele os acharia de qualquer forma, e é o que torna o resto crível.

Se uma afirmação toca uma landing page, abra-a. Não caracterize uma página pela URL, por um documento de status ou pelo que o cliente diz que está nela. Embeds de agenda e widgets de chat carregam por JavaScript e não aparecem em uma busca estática, então a ausência ali não é evidência.

Quando um cliente contesta um achado e tem razão, conceda a substância com clareza e siga em frente. Retratações empilhadas custam mais credibilidade que o erro original.

## Conclusões que parecem certas

| Soa como | Normalmente |
|---|---|
| "Esta campanha tem zero conversões" | Verdade no dia em que o documento foi escrito |
| "Os termos de busca são lixo" | Você está vendo ~40% dos cliques |
| "Esse grupo de anúncios é de intenção errada" | Ele é *chamado* assim; as palavras-chave dizem outra coisa |
| "US$ X desperdiçados nesses termos" | Abaixo de qualquer tamanho de amostra legível |
| "Converteu, então o termo funciona" | Uma conversão em um clique é ruído |
| "A performance caiu em agosto" | Os lances mudaram três vezes naquele mês |
| "O tráfego cai na página nova" | Dois anúncios rodam; um aponta para a página antiga |
| "Gerou uma demo" | Gerou uma conversão; confira qual ação |
| "Há campanhas duplicadas" | Braços de experimentos expirados com o nome-base |
| "Ninguém mexeu no trimestre passado" | O histórico de alterações só cobre 30 dias |
