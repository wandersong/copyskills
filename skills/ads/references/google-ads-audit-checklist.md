# Checklist de auditoria do Google Ads (e-commerce)

Uma auditoria item a item, orientada a e-commerce, de uma conta ativa de Google Ads + Merchant Center: 34 checagens, feitas para achar desperdício de verba, descobrir oportunidades de prospecção e revelar receita incremental antes de escalar.

**Carregue primeiro o [audit-guardrails.md](audit-guardrails.md): ele rege como cada item abaixo é pontuado.** Cada checagem resolve para exatamente um entre **aprovado / reprovado / desconhecido / não aplicável**. Um *desconhecido* (evidência indisponível) reduz a cobertura, nunca a saúde. *Não aplicável* (ex.: checagens de Shopping em uma conta de geração de leads) não afeta nenhum dos dois. Não dê nota ao que você não viu, não invente palavras-chave negativas e redija toda mudança antes de tocar em uma conta ativa.

Trabalhe de cima para baixo. Para cada item, registre o resultado, a evidência que você viu (ou a fonte que faltou) e, em caso de reprovação, uma correção em rascunho, não aplicada.

---

## Rastreamento

1. **Configuração do rastreamento de conversão**: confirme uma única fonte de verdade para as compras. Dois sistemas contando o mesmo pedido (importação do GA4 + tag nativa, ou um gtag duplicado) inflam as conversões e fazem o algoritmo de lances otimizar para um volume fantasma. *Reprovado se houver contagem dupla ou falta do valor da compra; aprovado se houver uma conversão de teste verificada com o valor + moeda corretos.* Aprofundamento: a skill **conversion-tracking**.

## Segmentação

2. **Lista de clientes para segmentação de público**: confira se uma lista hasheada de e-mails de clientes foi enviada e está sendo *ativamente usada*, como sinal/origem de lookalike para prospecção e como exclusão onde deve ser (compradores existentes em campanhas que não são de upsell). Enviada, mas sem uso, é reprovação. Aprofundamento: Customer Match em [audience-targeting.md](audience-targeting.md).
3. **Listas de palavras-chave negativas** *(Search, Shopping)*: revise as negativas compartilhadas e no nível de campanha atrás de buscas irrelevantes, fora de mercado ou não lucrativas drenando a verba. **Sem relatório de termos de busca → desconhecido, não reprovado.** Nunca nomeie negativas candidatas por imaginação; peça o relatório e rode a revisão de bloqueio excessivo (veja audit-guardrails).

## Estrutura de campanha

4. **Separação marca vs. não marca**: isole o tráfego de marca em uma campanha própria. Termos de marca enterrados em campanhas "genéricas" ou pega-tudo inflam o ROAS blended e escondem a ineficiência do não marca. Reprovado se marca e não marca dividem uma campanha sem como lê-las separadamente.

## Merchant Center (GMC)

5. **Configurações de frete**: confirme que as velocidades/custos de frete configurados batem com o atendimento real. Velocidade subestimada perde o leilão; velocidade superestimada arrisca reprovação. Os limites de frete grátis devem estar refletidos.
6. **Promoções**: confira se vendas, descontos e ofertas evergreen ativos estão configurados como promoções do GMC para aparecerem como links de promoção nos anúncios do Shopping. Ausência = deixar CTR na mesa.
7. **Títulos do feed de produtos**: os primeiros ~70 caracteres do título fazem o ranqueamento e o clique. Verifique se a palavra-chave de maior intenção e depois a principal característica/benefício estão *antes* do truncamento: títulos que começam pela marca desperdiçam esse espaço, a menos que a marca seja a busca.
8. **Imagens dos produtos**: avalie se as imagens se destacam no carrossel do Shopping (limpas, em fundo branco quando exigido, mas distintas dos concorrentes). Imagens fracas limitam o CTR, não importa o lance.
9. **Visão geral da qualidade da loja**: leia os diagnósticos do Merchant Center: reprovações, atributos ausentes/inválidos (GTIN, disponibilidade, divergências de preço) e avisos de feed. Produtos reprovados = vazamento silencioso de receita com zero impressões.
10. **Avaliações de produtos**: verifique se as notas individuais dos produtos sincronizam da fonte de reviews e aparecem como estrelas. Um feed configurado que não mostra estrelas é uma reprovação que vale perseguir.
11. **Impressões nos produtos elegíveis**: confira se o catálogo inteiro está de fato sendo exibido, e não só um punhado de SKUs-herói absorvendo todas as impressões. Produtos elegíveis com zero impressões são estoque não testado.

## Shopping

12. **Segmentação de campanhas**: confirme que cada segmento de Shopping/PMax tem volume de conversão suficiente (~30–50+/mês) para o algoritmo aprender. A supersegmentação deixa todos os grupos sem dados; consolide antes de acrescentar estrutura.
13. **Alocação de verba entre produtos**: rastreie se a verba flui para SKUs de ROI positivo. Se os perdedores comem o orçamento enquanto os vencedores estão limitados, é uma reprovação de realocação (redija a transferência; não reestruture uma campanha em aprendizado por reflexo).

## Lances e orçamento

14. **Estratégia de lances: marca** *(Search)*: na marca, cliques de alta intenção são baratos e quase certos; tROAS básico/Maximizar valor de conversão pode fazer o Google pagar demais por um volume que você ganharia de qualquer jeito. Prefira controle manual/de portfólio ou uma meta apertada na marca.
15. **Metas de lance das campanhas**: faça uma checagem de sanidade em cada ROAS/CPA-alvo conforme o tipo de campanha (marca vs. não marca, herói vs. cauda longa). Uma única meta genérica sobre economias díspares é reprovação, e, segundo o audit-guardrails, uma única razão verba-CPA não serve a todos os objetivos.
16. **Termos não de marca em campanhas de marca**: leia os termos de busca da campanha de marca atrás de buscas genéricas, não de marca, que vazaram para lá. Mova-os para o não marca, para que o ROAS de marca não seja sustentado por gasto de prospecção.
17. **Estratégia de lances: não marca** *(Search, PMax, Shopping, Demand Gen)*: combine a estratégia com o volume e o objetivo: lances baseados em valor exigem dados de conversão; campanhas magras podem precisar primeiro de manual/tCPA. Uma estratégia incompatível com baixo volume nunca sai do aprendizado.

## Search

18. **Novos termos de busca para expansão**: garimpe o relatório de termos de busca atrás de buscas que convertem e ainda não são segmentadas diretamente; expanda para palavras-chave e devolva a linguagem para os títulos de produtos e o conteúdo. (O mesmo relatório libera o item 3: puxe uma vez, use nos dois.)
19. **Performance da copy dos anúncios**: confira o CTR em relação às impressões, a força do anúncio e se os de pior desempenho estão sendo renovados. Uma copy fraca eleva o CPC via Quality Score antes mesmo de custar uma conversão.
20. **Tipos de correspondência das palavras-chave de marca**: as palavras-chave de proteção de marca devem rodar apenas em exata ou de frase. Ampla na marca convida o Google a gastar a verba de marca em buscas vagamente relacionadas e de menor intenção.
21. **Qualidade da copy de marca**: verifique se os anúncios de marca usam formatação consistente, abrem com os diferenciais (USPs) e acompanham o calendário promocional. A marca é a sua superfície de maior intenção; uma copy de marca genérica converte abaixo do que poderia com um público cativo.
22. **Quality Score**: um QS baixo significa CPC mais alto e posição pior para o mesmo lance. Leia-o como diagnóstico (componentes de CTR esperado / relevância do anúncio / experiência da landing page), não como uma métrica a manipular.

## Performance Max

23. **Sinais do PMax**: confira se os grupos de recursos realmente carregam sinais de público (temas de busca mais a lista de clientes) em vez de campos de sinal vazios. Os sinais são consultivos, não determinísticos, mas sinais vazios abrem mão de uma alavanca real de otimização.
24. **Verba do PMax no Shopping**: o Shopping costuma ser o posicionamento que rende dinheiro dentro do PMax. Confirme que uma parcela significativa do gasto do PMax cai ali (pelo relatório da conta ou por dados no nível do produto), em vez de vazar para display/vídeo de baixa intenção.

## Landing page

25. **Funil de página comparativa**: procure uma página de review em estilo listicle, em um domínio independente, que posicione a marca como nº 1: um funil comprovado de tráfego frio para o qual Shopping/PMax podem apontar.
26. **Páginas de confronto direto com concorrentes**: páginas "nós vs. eles" que capturam a demanda da fase de comparação. A ausência é uma oportunidade, não um defeito.
27. **Advertorials**: confira se o tráfego frio do Google encontra landers de advertorial (guiados por história, com cara editorial), e não só uma PDP crua.
28. **Otimização da landing page**: confirme que a promessa do anúncio (oferta, preço, produto-herói) aparece com clareza acima da dobra no lander. O descompasso de "cheiro" entre anúncio e página desperdiça o clique, não importa o lance: é a correção pós-clique de maior alavancagem.

## Demand Gen

29. **Performance por formato**: segmente os resultados do Demand Gen por rede (Shorts, In-Stream, In-Feed + Discovery, Gmail, Display) para achar qual formato de fato gera conversões eficientes; um número blended de DG esconde o vencedor e o ralo.
30. **Funil de quiz para tráfego frio** *(Landing Page)*: um funil de quiz aquece e segmenta o tráfego frio do Google/Demand Gen por um caminho personalizado. A ausência é uma lacuna no funil de prospecção a sinalizar.
31. **Demografia do Demand Gen**: analise a performance por idade, gênero, situação parental e faixas de renda domiciliar para pegar entregas desalinhadas e orientar exclusões/ajustes de lance.
32. **Campanha de topo de funil** *(Search)*: confirme que algo está alcançando públicos frios que ainda não conhecem o produto, com uma meta de conversão, não um objetivo puro de awareness. Contas só de fundo de funil esbarram no teto da demanda existente.

---

## Checagens de mudanças de dezembro de 2026

**Verificado em 6 de dezembro de 2026.** Reconfira os avisos oficiais antes de agir; registre as configurações reais da conta e os mercados afetados.

33. **Extração de imagens da landing page no PMax**: a partir de **4 de dezembro de 2026**, campanhas PMax recém-criadas passam a ter a extração de imagens ativada por padrão na UI, no Editor e na API, mesmo com Dynamic images desligado no nível da conta. As campanhas existentes mantêm a configuração. Audite templates de novas campanhas, configurações reais das campanhas, direitos de uso das imagens da landing page e ofertas desatualizadas. Registre a escolha pretendida pelo dono; automação ativada não é, por si só, uma falha. Para desativar, use Configurações da campanha → Otimização de recursos → Imagens → Imagens da landing page, ou defina explicitamente `GENERATE_IMAGE_EXTRACTION` como `OPTED_OUT` em `asset_automation_settings`. Atualizações via API substituem todo esse array de configurações: recupere e preserve as outras entradas pretendidas. Não deduza a desativação a partir do toggle da conta nem de uma configuração de campanha não lida. Fontes: [aviso datado para desenvolvedores](https://developers.google.com/ads/blog/posts/2026/10/upcoming-changes-to-image-extraction-in), [instruções da UI](https://support.google.com/google-ads/answer/16189810?hl=en).
34. **Interrupção do Shopping na Itália**: o [aviso oficial](https://support.google.com/google-ads/answer/2454022?hl=en) do Google diz que os anúncios de Merchant, CSS Shopping e Local Inventory na Busca, na Busca de Imagens e no Lens na **Itália** estão temporariamente removidos até a manhã de **16 de dezembro de 2026, horário local da Itália**. Identifique feeds voltados à Itália, a exposição de Shopping/PMax, orçamentos e previsões por país; redija qualquer resposta de canal/verba para aprovação. Listagens gratuitas e a entrega do Shopping em outros mercados não são afetadas por esse aviso. Mantenha os feeds atualizados para os usos elegíveis; não exclua produtos da Itália nem pare o Shopping global por padrão. Reconfira a disponibilidade atual em vez de prometer uma data de reabertura.

---

## Aprofundamentos dos itens 1 e 3

Essas duas checagens acham mais dinheiro na maioria das contas. Quando uma delas reprovar, rode a versão mais profunda.

### Auditoria do sinal de conversão (item 1)

O item 1 pergunta se as conversões estão sendo contadas corretamente. Esta pergunta se o algoritmo de lances está aprendendo com as ações certas. O Smart Bidding otimiza para o que estiver incluído na coluna "Conversões", então uma ação barata incluída ali treina a conta a comprar mais dela. A mecânica de configuração está na [skill conversion-tracking](../../conversion-tracking/SKILL.md); esta é a auditoria.

Puxe todas as ações de conversão ativas com a categoria, a configuração de contagem (uma ou todas), o valor (estático ou dinâmico), o status primário ou secundário e o volume recente. Depois confira:

1. **Ações de baixa intenção alimentando os lances.** Inscrições em newsletter, visualizações de página, profundidade de rolagem, adicionar ao carrinho em uma conta de geração de leads ou qualquer preenchimento de formulário que vendas não chamaria de lead. Se uma for primária, o algoritmo está otimizando para ela.
2. **Contagem dupla.** O mesmo evento rastreado duas vezes (importação do GA4 mais a tag nativa, duas tags na mesma página de agradecimento), ou uma ação de lead configurada para contar "todas" quando uma pessoa pode enviar mais de uma vez.
3. **Valores incompatíveis.** Um valor estático em uma ação cujo valor real varia (compras com tamanhos de pedido diferentes, leads que fecham com tickets diferentes) ou valores que não refletem margem ou taxa de fechamento.
4. **Primária vs. secundária.** Apenas ações que rastreiam receita ou pipeline qualificado devem ser primárias. Mantenha o resto como secundárias (somente observação) para ainda poder reportar sobre elas.
5. **Qualidade do lead, para geração de leads.** Cruze uma amostra de conversões recentes com os resultados do CRM. Se os leads de uma ação raramente viram oportunidades, ela não deveria estar ensinando o algoritmo.

Termine com a única mudança com mais probabilidade de melhorar a qualidade dos leads ou da receita e com o que verificar antes de fazê-la. Mudar quais ações são primárias reinicia o aprendizado de toda campanha que as usa, então redija-a para aprovação e programe-a fora de um período de pico.

### Desperdício de verba e negativas (item 3)

Com um relatório de termos de busca (e um relatório de posicionamentos para Display, PMax ou Demand Gen) dos últimos 30–60 dias:

1. **Sinalize termos e posicionamentos com gasto acima do CPA-alvo e zero conversões.** Use a conta de CVR de equilíbrio em [reading-google-ads-data.md](reading-google-ads-data.md) antes de chamar termos de baixo gasto de desperdício.
2. **Agrupe por motivo:** intenção irrelevante, geografia errada, posicionamentos lixo, termos de concorrentes que você não quer, quem busca emprego e assim por diante.
3. **Divida a lista em duas:**
   - **Seguro para adicionar agora:** claramente irrelevante para qualquer coisa que você venda.
   - **Confira antes de excluir:** termos adjacentes à marca, buscas de pesquisa de topo de funil e qualquer coisa que possa assistir uma conversão posterior. Exigem decisão humana.
4. **Some o gasto que cada lista teria economizado no período passado.** Esse número é o que faz a lista ser revisada.

As negativas continuam como rascunho para aprovação. Rode a revisão de bloqueio excessivo do [audit-guardrails.md](audit-guardrails.md) em cada candidata e confira a mecânica de tipos de correspondência (uma negativa ampla exige que todas as suas palavras estejam presentes) em [google-search-playbook.md](google-search-playbook.md).

---

## Consolidando

- Pontue apenas itens verificados. Apresente a **saúde** (proporção de aprovados/reprovados nas checagens verificadas) e a **cobertura de evidências** (parcela das checagens aplicáveis que você conseguiu verificar) como dois números separados, nunca os misture.
- Abaixo de 60% de cobertura, reporte achados e desconhecidos em vez de uma nota única de saúde (veja as faixas de cobertura do audit-guardrails).
- Liste cada desconhecido com a evidência exata de que você precisaria para resolvê-lo (em geral: relatório de termos de busca, acesso ao Merchant Center, configurações das ações de conversão ou relatórios de PMax/DG no nível da conta).
- Entregue as reprovações como correções em rascunho (estado atual → mudança proposta → efeito esperado → rollback) e aplique somente com aprovação explícita.

---

*Adaptado ao enquadramento desta skill a partir do Google Ads Audit Checklist público da ECHELONN (Jackson Blackledge, ECHELONN.IO). A estrutura dos itens tem crédito; as descrições e a pontuação foram reescritas na voz desta skill e combinadas com o modelo de auditoria de quatro estados do [audit-guardrails.md](audit-guardrails.md). Os aprofundamentos dos itens 1 e 3 reexpressam a auditoria de sinal de conversão e o localizador de desperdício de verba de "The Paid Ads Operator's Guide to Claude", de Marek Dąbrowski (Adlume, 2026-07-16).*
