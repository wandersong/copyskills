# Atribuição por tipo de negócio

Os padrões de atribuição diferem bastante conforme o modelo de negócio. A mesma pergunta, "qual canal gera receita?", pede uma fonte de verdade, um modelo e um paradigma diferentes dependendo da duração do ciclo, de quantas pessoas estão envolvidas e de para onde vai o orçamento. Dois playbooks: B2B SaaS e E-commerce/DTC. Encaixe o produto do usuário em um deles (ou misture, no caso de PLG com vendas).

---

## B2B SaaS (ciclo longo, vendas assistidas)

**Formato do problema:** as jornadas duram semanas a meses, envolvem várias pessoas (champion, comprador econômico, usuários) e incluem toques que nunca aparecem no analytics web: uma conversa em conferência, uma call de vendas, uma menção em comunidade de Slack, uma indicação de colega. Os valores dos negócios são altos e o volume é baixo, então cada negócio importa e as médias são ruidosas.

**Por que modelos de toque único enganam muito aqui:** com 15 toques em 3 meses entre 4 pessoas, "último toque = direto" e "primeiro toque = um anúncio no LinkedIn" são ambos quase inúteis. O meio, e o offline, é onde o negócio de fato foi ganho.

### O playbook B2B

1. **Fonte de verdade = o CRM**, não qualquer ferramenta de analytics. A receita é real no CRM (closed-won, ARR); todo o resto explica de onde vieram esses negócios. A atribuição de pipeline e de receita mora no **revops**: a atribuição lhe fornece a dimensão de "origem".
2. **Modelos: primeiro toque + baseado em posição, mostrados juntos.** O primeiro toque valora a criação de demanda (qual canal *iniciou* as contas que viraram pipeline). O baseado em posição credita as pontas de criação e fechamento, as duas decisões que você de fato toma. O último toque sozinho vai desfinanciar seu topo de funil: não comece por ele.
3. **A atribuição autodeclarada é seu sinal mais forte, não um extra desejável.** Pergunte "Como você ouviu falar de nós pela primeira vez?" no **formulário de pedido de demo / cadastro** e de novo, de forma qualitativa, nas calls de vendas. Em B2B com muito boca a boca e dark social, isso captura o que o rastreamento estruturalmente não consegue (podcasts, comunidades, "meu ex-colega usava vocês"). Dê muito peso a isso.
4. **Atribua às etapas do pipeline, não só à conversão.** A pergunta B2B útil não é "o que gerou o preenchimento do formulário", e sim "o que gerou *pipeline qualificado* e *receita fechada*". Detalhe MQL→SQL→closed-won por canal de primeiro toque; um canal que enche formulários mas nunca fecha é uma armadilha. (Mecânica das etapas → revops.)
5. **O MTA é o mais fraco aqui; a incrementalidade é desajeitada, mas valiosa.** O volume baixo torna a atribuição data-driven pouco confiável e os geo-testes difíceis. Use **testes liga/desliga** em programas de ticket alto (desligue um canal por um trimestre e observe o pipeline) e apoie-se na autodeclarada + primeiro toque para o resto.
6. **No nível da conta, não só do lead.** A atribuição deve consolidar os toques na *conta* (todas as pessoas da empresa compradora), ou você creditará o indivíduo que por acaso preencheu o formulário. Na prática, uma organização são várias pessoas se cadastrando com **e-mails de trabalho *e* pessoais misturados**, então a atribuição por pessoa espalha a história por vários registros: associe os contatos à conta (domínio de e-mail, enriquecimento ou o vínculo contato→conta do seu CRM) e atribua no nível da **conta**. É aí que o sinal precisa chegar para ser útil a um vendedor que trabalha todo o comitê de compra. Exclua domínios de e-mail gratuito (gmail/yahoo/outlook) da correspondência por domínio, pois eles não identificam uma empresa; recorra a enriquecimento ou correspondência manual para cadastros com e-mail pessoal. *(Ênfase de produção de Tessa Kriesel; a mecânica de sincronização com o CRM está em `first-party-tracking.md`, Passo 5.)*

**Ferramentas:** CRM (HubSpot/Salesforce) como verdade; uma ferramenta de product analytics identificando por UUID de usuário/conta para o primeiro toque first-party (veja `first-party-tracking.md`); campos autodeclarados gravados no CRM; desanonimização no estilo RB2B para capturar visitas de contas sem formulário.

**A armadilha B2B para apontar ao usuário:** a busca de marca e o direto vão parecer seus melhores "canais" porque é onde compradores que pesquisaram convertem. Eles não são canais: são onde a demanda *criada em outro lugar* se realiza. Segmente busca de marca vs. não marca e trate uma grande fatia de direto como evidência de que seu topo de funil funciona, não como um canal para investir.

---

## E-commerce / DTC (ciclo curto, self-serve)

**Formato do problema:** as jornadas são rápidas (de minutos a poucos dias), de alto volume e quase inteiramente digitais e self-serve. O orçamento se concentra em social pago + busca paga + e-mail/SMS. A conversão é uma compra que você controla por completo (seu checkout ou um hospedado). A mentira dominante é a **sobreatribuição das plataformas**: Meta e Google reivindicando as mesmas vendas.

### O playbook DTC

1. **Fonte de verdade = sua loja/backend** (Shopify, seu sistema de pagamentos): a contagem de pedidos reais. As conversões reportadas pelas plataformas são deduplicadas *contra* esse total; nunca o definem e nunca são somadas.
2. **Desconfie do ROAS da plataforma por padrão.** Depois do ATT do iOS, as plataformas modelam e estimam conversões, contam view-through e usam janelas generosas: o ROAS reportado fica bem acima do ROAS incremental. Use-o para otimização dentro da plataforma (serve para o algoritmo), mas não como verdade de orçamento entre canais.
3. **O último toque é defensável para SKUs de giro rápido e por impulso**: o clique de fechamento é de fato a maior parte da história numa compra por impulso de US$ 30. Ele fica perigoso à medida que a consideração se alonga (ticket médio maior, compras ponderadas), pois credita demais o retargeting e a busca de marca.
4. **MMM quando o investimento for relevante.** Quando você gasta dinheiro de verdade em social pago, busca e offline (podcasts, TV, influenciadores, mídia exterior), o MMM é como você aloca: é o único paradigma que enxerga os canais não rastreáveis e as curvas de saturação. Abaixo de seis dígitos por mês de investimento combinado, o MMM é exagero; UTMs bem feitas + uma pesquisa rendem mais.
5. **Incrementalidade nos seus maiores canais, especialmente nos "sempre creditados".** Geo-holdouts e testes liga/desliga mostram valor em retargeting, busca de marca e prospecção no Meta, que o relatório das plataformas mais favorece. O CPA incremental (investimento ÷ pedidos *incrementais*) é o número que deve mover o orçamento. (Veja `measurement-paradigms.md`.)
6. **Pesquisa pós-compra para capturar o dark social + a demanda de marca.** Um "Como você ficou sabendo de nós?" de uma pergunta na página de confirmação do pedido revela, consistentemente, que podcasts, TikTok orgânico e boca a boca impulsionam muito mais do que os pixels creditam, porque esses toques convertem depois como "direto" ou busca de marca. Marcas DTC da era Kickstarter rodam isso como padrão exatamente por esse motivo.

**Ferramentas:** loja/backend como verdade; pixels de plataforma + CAPI para otimização (configuração → conversion-tracking); Supermetrics/Coupler para reunir os números das plataformas em um só lugar e deduplicar; um app de pesquisa pós-compra; ferramentas de MMM (Robyn/Meridian ou um fornecedor) quando o investimento justificar.

**A armadilha DTC para apontar ao usuário:** somar as conversões reportadas pelas plataformas. Se o Meta reivindica 100 e o Google reivindica 80, mas você teve 120 pedidos, você **não** tem 180 conversões: tem 120 com reivindicações sobrepostas. Ancore nos 120 e aloque a sobreposição com incrementalidade, não confiando em quem grita mais alto.

---

## Misto / PLG com vendas

Muitos negócios SaaS modernos são os dois: cadastros self-serve *e* uma operação assistida por vendas para contas maiores. Misture os playbooks:

- Use a **abordagem DTC para o funil self-serve** (rápido, alto volume, primeiro toque first-party → conversão, last-non-direct defensável + pesquisa).
- Use a **abordagem B2B para o funil assistido por vendas** (CRM como verdade, baseado em posição, atribuição por etapa do pipeline, autodeclarada na demo).
- **Crie alias de identidades entre os dois** para que um cadastro self-serve que depois vira uma expansão assistida por vendas mantenha uma única jornada (alias e-mail↔UUID no cadastro; veja `first-party-tracking.md`).
- Reporte-os **separadamente.** Misturar um cadastro self-serve de US$ 50 e um negócio enterprise de US$ 50 mil em um único número de "atribuição" esconde as duas histórias.
