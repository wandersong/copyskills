# Paradigmas de medição: MTA vs. MMM vs. incrementalidade

Os *modelos* de atribuição (veja `attribution-models.md`) dividem o crédito *dentro* dos seus dados rastreados. Eles não conseguem dizer o que teria acontecido de qualquer forma. É para isso que servem estes três paradigmas: formas cada vez mais rigorosas e mais caras de chegar mais perto da causalidade. Use esta referência para ajudar o usuário a escolher e para explicar como um teste é *lido* (não como rodar a estatística).

## Os três, comparados

| | **MTA** (multi-touch) | **MMM** (marketing mix modeling) | **Incrementalidade** (experimentos) |
|---|---|---|---|
| **Abordagem** | De baixo para cima: costura toques em nível de usuário, aplica um modelo | De cima para baixo: faz regressão de resultados vs. investimento/fatores ao longo do tempo | Controlada: retém a exposição de um grupo e mede a diferença |
| **Responde** | "Quais pontos de contato estão nas jornadas que convertem?" | "Qual é a contribuição agregada de cada canal?" | "Esse canal *causou* um ganho que eu não teria obtido?" |
| **Granularidade** | Por usuário, por toque | Por canal, por semana | Por teste (um canal/tática por vez) |
| **Dados necessários** | Rastreamento limpo entre dispositivos em nível de usuário | 2 a 3 anos de dados semanais + variação de investimento | Poder reter a exposição + volume suficiente para significância |
| **Reação** | Em tempo real | Lenta (semanas/trimestres) | Por ciclo de teste |
| **Lida com offline/marca** | Não | Sim | Sim (se você consegue dividir a exposição) |
| **Durável à privacidade** | Fraco (perda de cookie/ID) | Forte (agregado) | Forte (agregado) |
| **Custo/esforço** | Baixo a médio | Alto | Médio a alto |

## MTA: atribuição multi-touch

**O que é:** a abordagem em nível de usuário que a maioria dos profissionais de marketing quer dizer com "atribuição": juntar os toques de uma pessoa e aplicar crédito de primeiro toque/linear/posição/data-driven.

**Onde brilha:** decisões táticas do dia a dia. "Esta campanha está aparecendo nas jornadas que convertem?" Rápido, granular, barato se seu rastreamento existe.

**Por que está estruturalmente enfraquecendo:** o MTA depende de rastrear uma pessoa entre toques e dispositivos, e esses dados continuam se erodindo: limites de cookie no estilo ITP do Safari/Firefox, ATT do iOS, bloqueio por consentimento no navegador, ad blockers e o comportamento comum entre dispositivos / navegadores in-app (pesquisa no celular, compra no desktop). (A descontinuação dos cookies de terceiros no Chrome foi anunciada e depois revertida, então "os cookies estão acabando" não é mais a história limpa de antes, mas todo o resto dessa lista já limita hoje o rastreamento em nível de usuário.)

Caminhos baseados em clique acrescentam um segundo viés: **canais de impressão (social, vídeo, display) muitas vezes nunca entram na jornada**, pois uma visualização sem clique não deixa um toque costurável, então o MTA **sobreatribui sistematicamente à captura de demanda** (busca, e-mail, direto) e **subatribui à criação de demanda**. O MTA não anuncia a lacuna: ele subestima em silêncio tudo o que não consegue seguir (despejando no direto) e superestima o que *consegue* ver. Trate o MTA como **incompleto e com viés direcional**, não como um limite inferior limpo (seus números de retargeting/marca costumam ser *superestimados*), e nunca como a única base de uma grande realocação.

**Use-o para:** otimização contínua e acompanhamento de tendências; nunca como a única base de uma grande realocação de orçamento.

## MMM: marketing/media mix modeling

**O que é:** um modelo estatístico de cima para baixo (historicamente regressão; opções open-source modernas como o Robyn da Meta ou o Meridian do Google) que explica um resultado (receita, cadastros) como função do investimento por canal mais controles (sazonalidade, promoções, preço, macro). Ele nunca olha para indivíduos: é tudo série temporal agregada, e é exatamente por isso que mudanças de privacidade não o afetam.

**O que ele entrega de único:**
- **Offline + marca + canais difíceis de rastrear**: TV, podcasts, mídia exterior, PR, orgânico, porque trabalha com investimento e resultados agregados, não com cliques.
- **Retornos decrescentes / curvas de saturação**: onde o próximo real em um canal deixa de compensar.
- **Uma visão de portfólio**: como o mix inteiro impulsiona o resultado, não o crédito de uma jornada.

**O que custa e onde é fraco:**
- Precisa de **2 a 3 anos de dados semanais** e **variação real de investimento**: se você sempre gasta o mesmo no Meta, o modelo não consegue aprender o efeito do Meta. Às vezes é preciso variar os orçamentos de propósito para alimentá-lo.
- **Correlacional e lento**: vê o que se moveu junto historicamente; reage em trimestres, não em dias. Não consegue dizer o que fazer com a campanha de amanhã.
- **Sensível à especificação**: controles ruins, coeficientes ruins. É um exercício de modelagem de verdade, não um botão de dashboard.

**Use-o para:** alocação anual/trimestral de orçamento em um investimento relevante, com vários canais (especialmente incluindo offline). Valide seus coeficientes com testes de incrementalidade: o MMM diz "o Meta contribuiu com X"; um holdout prova se isso é causal.

## Incrementalidade: os experimentos

**O que é:** o único paradigma que mede a *causalidade* diretamente. Divida sua audiência em um grupo **exposto** e um grupo **retido/controle**; a diferença nos resultados é o **ganho incremental (lift)**: as conversões que você obteve *por causa* do canal, não as que aconteceriam de qualquer jeito.

**Desenhos comuns:**
- **Geo holdout / geo-lift**: rode o canal em algumas regiões, retenha-o em outras comparáveis; compare os resultados. O cavalo de batalha para canais que você não consegue dividir em nível de usuário. *(GeoLift da Meta, geo experiments do Google.)*
- **Testes PSA**: o grupo de controle vê um *anúncio de utilidade pública* no lugar do seu, então os dois grupos são igualmente segmentados e "expostos a anúncios"; a única diferença é se viram o *seu* anúncio. Isola o efeito do anúncio do viés de qualidade da audiência (o grupo exposto não é só "pessoas que o algoritmo julgou propensas a converter").
- **Ghost ads**: a plataforma roda o leilão, mas **retém seu anúncio** do grupo de controle e registra a impressão que *teria* sido servida; o usuário de controle pode ver o anúncio de outro anunciante (ou inventário orgânico) em vez de um PSA de preenchimento. Você compara os convertidos entre os que teriam sido expostos e os realmente expostos. Mais limpo e mais barato que os PSAs (sem gasto desperdiçado com PSA), e o padrão moderno onde a plataforma oferece suporte. (Registrar as oportunidades que teriam sido servidas ajuda a identificar o conjunto de comparação relevante; é algo à parte do princípio de análise por intenção de tratar.)
- **Análise por intenção de tratar (intent-to-treat)**: compare os resultados pelos grupos aos quais os participantes foram designados aleatoriamente, independentemente de terem de fato visto um anúncio. Estima o efeito da designação e preserva a comparação randomizada; não é sinônimo de desligar um canal. Veja a [explicação da Cochrane sobre efeitos da designação](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-08).
- **Testes liga-desliga (pulse)**: desligue um canal por uma janela definida e examine os resultados totais. Uma simples comparação antes/depois pode ser confundida por sazonalidade, mudanças de demanda e outras campanhas. Use regiões ou blocos de tempo randomizados e uma análise apropriada quando viável; a [pesquisa de geo-experiments do Google](https://research.google.com/pubs/archive/38355.pdf) descreve um desenho controlado de publicidade. Considere o efeito residual (carryover) e o transbordamento (spillover) antes de interpretar a mudança como causal.
- **Audiências de holdout**: retenha uma % aleatória de um programa de retargeting ou e-mail; o delta é o lift verdadeiro do programa.

### Como *ler* um teste (não rodar a estatística)

Você não precisa calcular a significância à mão, mas precisa ler um resultado com honestidade:

1. **Lift = taxa dos expostos − taxa do controle.** Se as regiões expostas converteram a 4,2% e o controle a 3,6%, o lift incremental é de ~0,6 p.p.: o resto daqueles 4,2% teria convertido de qualquer jeito. É por isso que o ROAS de último clique é quase sempre *superestimado*: ele conta os 4,2% inteiros.
2. **Confira o intervalo de confiança.** "Lift de 5%, intervalo de −2% a +12%" inclui zero e perdas: você não pode declarar vitória. Compare o intervalo com o menor lift que mudaria sua decisão; se ele a atravessa, o teste foi pequeno demais para decidir.
3. **Fique atento à contaminação.** Usuários de controle que foram alcançados de qualquer forma (cross-device, transbordamento entre regiões) encolhem a diferença medida. Um resultado de "sem lift" pode ser um teste furado, não um canal morto.
4. **Traduza em decisão.** CPA incremental = investimento ÷ conversões *incrementais* (não totais). É o número que deve orientar o orçamento, e geralmente é pior que o CPA reportado pela plataforma, que é justamente o ponto.

**Use-os para:** as perguntas de maior risco e os desempates: "o retargeting realmente faz alguma coisa?", "a busca de marca paga está só comprando cliques que teríamos de graça?", "qual dos nossos dois maiores canais realmente impulsiona o crescimento?" Só dá para testar poucas coisas por vez, então gaste esses testes nas decisões que mais importam.

## Juntando tudo (a stack madura)

São camadas, não concorrentes:

- **MTA** para otimização tática diária/semanal e acompanhamento de tendências: barato, granular, direcional.
- **MMM** para alocação de portfólio trimestral/anual em todo o mix, incluindo offline: durável, holístico. Prefira **ROI marginal / curvas de saturação** ao ROAS médio das plataformas ao alocar o próximo real.
- **Incrementalidade** como **calibração e desempate**: a verdade de campo que mantém o MTA e o MMM honestos, rodada nas suas maiores apostas.

### Overrides triangulados (aproximando o MTA da realidade)

Quando incrementalidade, pesquisas e diferenças entre plataformas apontam, todas, que o mesmo canal está subcreditado no MTA por clique, **não invente um multiplicador de diferença entre plataformas**. Documente uma regra:

1. **Override no nível do canal (camada de relatório):** depois que o MTA roda, desloque uma parcela limitada das conversões de Direto / busca de marca para o canal subcreditado, na janela em que você tem evidência (datas do holdout, flight da campanha). Mantenha a tabela bruta do MTA intacta; os dashboards de decisão leem a tabela ajustada. Rápido de implantar; apenas no nível do canal.
2. **Inserção em nível de usuário (avançado):** antes de o MTA rodar, adicione pontos de contato sintéticos (por ex., "impressão no YouTube") a um subconjunto de jornadas Diretas em que a correspondência da pesquisa, a participação no geo-teste ou os logs de exposição da plataforma o justifiquem; depois pontue de novo. Exige engenharia; destrava granularidade de criativo/audiência.

Comece com um canal, um override, limites temporais e uma fatia conservadora do lift medido (não 100% de uma estimativa pontual ruidosa). Só expanda depois que os stakeholders confiarem na primeira regra.

**Escale conforme o usuário:** a maioria das PMEs precisa de UTMs bem feitas + last-non-direct + uma pesquisa autodeclarada + o ocasional teste liga/desliga, não de um MMM. Traga o MMM quando o investimento em offline/marca for relevante e o MTA visivelmente não conseguir enxergá-lo. Traga a incrementalidade formal quando o orçamento de um único canal for grande o bastante para que errar sobre ele seja caro. Ajuste o rigor ao tamanho da decisão.
