# Playbook de LinkedIn B2B

Regras operacionais para o LinkedIn Ads: lances, dimensionamento de público, gatilhos de escala, benchmarks e táticas específicas de formato. O LinkedIn é o canal de precisão: a segmentação B2B de maior qualidade ao maior custo, então a disciplina operacional é sobre não desperdiçar essa precisão.

## Conteúdo

- Progressão de lances
- Regras de dimensionamento de público
- Funções vs. cargos
- Regras de divisão de público
- Escala baseada em penetração
- Benchmarks por etapa do funil
- Thought leader ads (TLAs)
- Ordem de montagem dos grupos de campanha
- Notas de formato (documento, conversa, CTV)
- Configuração de retargeting (não retroativo!)
- Shortlist de auditoria da conta

## Progressão de lances

1. **Semana 1:** lance com lances automatizados / entrega máxima. Não mexa: você está comprando dados de CPC.
2. **Semana 2+:** mude para CPC manual definido **~20% abaixo do CPC médio** que a fase automatizada produziu. Isso corta o CPC de forma confiável sem matar a entrega.
3. **Exceções:** públicos pequenos de retargeting/ABM ficam em automatizado (o manual entrega abaixo em públicos pequenos); volte para automatizado por uma semana sempre que mudar o objetivo; públicos abaixo de ~10 mil podem nunca gastar a verba inteira, qualquer que seja o lance.

Nota de agendamento: o dia de anúncios do LinkedIn reinicia à meia-noite UTC. A atividade profissional atinge o pico de manhã até o começo da tarde em dias úteis, no fuso do público; fazer dayparting nessa janela estica orçamentos limitados.

## Regras de dimensionamento de público

- **Prospecção fria:** 50 mil–300 mil membros. Mínimo de ~15 mil por campanha fria.
- **Modo de falha de estreito demais:** públicos hiperestreitos multiplicam os CPMs e travam a entrega por completo: a verba não gasta, qualquer que seja o lance. Se não está gastando, o público costuma ser pequeno demais, e não o lance baixo demais.
- **TAM minúsculo (<~30 mil endereçáveis):** pule a divisão TOF/BOF: rode uma única campanha que sature todo o público com todas as camadas do funil.
- **Retargeting:** públicos de aproximadamente 1 mil–5 mil por segmento (visitantes do site, quem viu 50%+ do vídeo) são viáveis; abaixo de ~300 não entregam.

## Funções vs. cargos

A segmentação por cargo é precisa, mas pequena e cara. A segmentação por **função + senioridade** costuma triplicar o público endereçável, com alcance materialmente mais barato e engajamento semelhante, ao custo de uma passada semanal de "cargos negativos" nos primeiros ~2 meses (como palavras-chave negativas: exclua cargos irrelevantes à medida que aparecem nos dados demográficos).

Pegadinhas da plataforma:
- **A segmentação por cargo e a por senioridade são mutuamente exclusivas**: não dá para empilhá-las. Exclusões de nível júnior só funcionam sob a segmentação por função/senioridade.
- A função **Business Development inclui muitos CEOs, CMOs e diretores-gerentes.** Não exclua BD por atacado se você vende para o C-level: filtre com exclusões de senioridade.
- Deixe a **Audience Expansion DESLIGADA** (ela gasta discretamente uma parcela relevante da verba com membros fora do ICP) e a **Audience Network DESLIGADA** para geração de leads B2B.

## Regras de divisão de público

Prioridade de divisão: **intenção > persona > região/porte da empresa > senioridade.**

- **Região:** mantenha os EUA separados (o mercado mais caro: agrupado com regiões mais baratas, ele come a verba). DACH precisa de anúncios localizados; Reino Unido/Canadá/Austrália agrupam bem; países nórdicos/Holanda funcionam bem em inglês. Nunca agrupe um mercado caro com os pequenos.
- **Porte da empresa:** segmente por número de funcionários (não por faturamento: os dados de faturamento do LinkedIn são estimados). Comece com duas faixas, não três. Sem segmentar, o LinkedIn entrega demais aos extremos (empresas pequenas e muito grandes) e de menos ao mid-market: dividir força uma distribuição justa.

## Escala baseada em penetração

A penetração do público (alcançados ÷ tamanho do público) é o gatilho de escala, não o gasto:

- Penetração em 30 dias **<25%** → há espaço para aumentar a verba nesse público.
- **25–35%** → segure; deixe a penetração acumular antes de acrescentar gasto.
- **~35%+** = saturação saudável → escale horizontalmente (novos públicos), não verticalmente.
- Espere retornos decrescentes: dobrar a verba aumenta a penetração em ~50–70%, não em 100%.
- Uma campanha com 35%+ de penetração vale mais que três campanhas com 12% cada: consolide antes de multiplicar.
- **Gasto subindo, mas alcance estável (frequência subindo)?** Ou os concorrentes estão superando seu lance, ou a qualidade do anúncio está puxando para baixo o preço do seu leilão. Anúncios fortes → aumente verba/lances; anúncios fracos → conserte o criativo primeiro: mais dinheiro só compra as mesmas pessoas de novo.

## Benchmarks por etapa do funil

Faixas de SaaS B2B relatadas por profissionais: recalibre na sua própria conta. **Cuidado:** em campanhas de objetivo de engajamento e de thought leader, o "CTR" reportado pelo LinkedIn inclui ações sociais; julgue o tráfego pelo **clique até a landing page (CTRTLP)** especificamente.

| Métrica | Frio / TOF | MOF | BOF/retargeting |
|---|---|---|---|
| CTRTLP | 0,30–0,55% | 0,55–0,80% | 0,80–1,30% |
| CPM | US$ 33–65 típico | — | — |
| CPC | US$ 8–22+ | — | menor |
| Custo por lead (Lead Gen Form) | — | US$ 50–200 | — |
| Custo por preenchimento de formulário no site | — | — | US$ 200–500 |

Outras referências úteis: taxa de preenchimento do lead-gen form >8% (abaixo disso = formulário longo demais, oferta fraca ou público frio demais); o custo por SQL deve ficar abaixo de ~US$ 500 (ACVs enterprise toleram CPLs de US$ 300–500+; SMB precisa de US$ 50–150); taxa de visualização de vídeo >40%, conclusão de 8–15% no horizontal; espere os dados de retorno com defasagem de 3–6 meses.

## Thought leader ads (TLAs)

Anúncios promovidos a partir do perfil de uma pessoa, e não da página da empresa: hoje, a maior arbitragem de eficiência da plataforma:

- Os TLAs costumam entregar **~3–6× o CTR dos anúncios da página da empresa** por uma fração do CPC.
- **TLAs de não funcionários/creators muitas vezes superam os de funcionários**: parcerias com creators de nicho valem 30–50% da verba de TLA, se disponíveis.
- **Pipeline orgânico primeiro:** posts que chegam a ~2–3% de CTR orgânico são os seus candidatos a TLA: o público já votou.
- **A edição de 72 horas:** o alcance orgânico se concentra nos primeiros ~3 dias de um post. Deixe-o rodar no orgânico, depois edite o post para acrescentar o CTA/menção ao produto e promova-o como TLA: você captura primeiro a credibilidade orgânica e depois a converte em demand gen.
- Insight de leilão: anúncios de imagem única enfrentam a maior concorrência de leilão. Os formatos de documento, conversa e TLA muitas vezes compram alcance mais barato só porque menos anunciantes os usam: diversificar formatos é uma tática de *lances*, não só variedade criativa.

## Ordem de montagem dos grupos de campanha

Adicione os grupos em ordem de ROI, financiando cada um antes do seguinte: **1. Valor do produto** (resposta direta sobre a sua oferta principal) → **2. Remarketing** → **3. Conteúdo** (apenas conteúdo que não pode ser consumido no feed: ele precisa merecer o clique) → **4. Prova social** (cases, depoimentos) → **5. Thought leadership** (payback mais lento, adicione por último). A otimização de verba por grupo tende a favorecer públicos baratos e vídeo: não misture enterprise com SMB nem estático com vídeo em um mesmo grupo.

## Notas de formato

- **Anúncios de documento:** sempre 1080×1350 retrato (4:5). 5–7 slides: gancho → dor → virada → solução → diferenciais → CTA. O erro clássico é fazer do slide de "solução" requisitos genéricos da categoria e do slide de "diferencial" uma repetição: o slide N precisa acrescentar o que o slide N-1 não conseguiu. Slides grandes com uma única estatística (um número, a fonte pequena) sustentam esses anúncios.
- **Anúncios de conversa:** assunto de 2–4 palavras; 3–5 linhas curtas por mensagem; números específicos vencem promessas vagas de benefício; abra com um CTA suave ("veja como funciona") em vez de "agende uma demo"; direcione o CTA principal para um Lead Gen Form, não para um link de agendamento. Benchmarks: 35–50%+ de taxa de abertura, 2–5% de CTR.
- **CTV:** apenas o objetivo Brand Awareness, apenas lance automático, ~US$ 50/dia no mínimo, geografias limitadas. Métricas de conclusão não significam nada (visualização forçada). Só vale a pena acima de cerca de US$ 15 mil/mês de gasto total: abaixo disso, canibaliza a verba de sinais mensuráveis.

## Configuração de retargeting (não retroativo!)

**Os públicos de retargeting do LinkedIn só começam a coletar a partir do momento em que você os cria.** Crie todos os públicos de retargeting que você possa vir a querer (visitantes do site, quem viu vídeos, quem engajou com anúncios, quem abriu formulários de lead, visitantes da página da empresa) **antes do lançamento**: os dados que você não capturou se perdem para sempre.

**Sequencie por comportamento**, para que cada público veja o próximo passo em vez do mesmo anúncio de novo: viu um anúncio de fundador ou creator → prova de clientes; visitou o site → o caso de uso que combina com a página que leu; viu a maior parte de um vídeo → um CTA mais forte (trial, demo ou Lead Gen Form). Exclua quem já converteu.

Entre canais: marque o tráfego de busca paga com UTMs e monte públicos de retargeting do LinkedIn (e do Meta) a partir dele: veja o [playbook de ABM](abm-playbook.md) para a mecânica.

## Shortlist de auditoria da conta

Os achados de maior frequência ao auditar contas do LinkedIn, em ordem: Audience Expansion deixada ligada · Audience Network deixada ligada · públicos pequenos demais para entregar · menos de 4 anúncios ativos por campanha · campanhas com menos de ~10 resultados/semana (sem dados: consolide) · criativo defasado (3+ meses) · nenhum público de retargeting criado · qualidade dos leads nunca conciliada com o CRM · mistura de verba de marca/geografia · tudo em lance automatizado para sempre.

---

*Linhagem do framework: adaptado (reexpresso e reestruturado) de playbooks de profissionais, em especial o ads-skills de Ivan Falco. Os benchmarks são pontos de partida relatados por profissionais: recalibre contra a sua própria conta.*
