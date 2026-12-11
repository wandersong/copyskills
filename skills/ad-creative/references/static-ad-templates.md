# Biblioteca de Templates de Anúncios Estáticos

Templates estruturais para criativos de anúncio estáticos (imagem). Cada um é um framework de layout com slots para a copy específica da marca: a estrutura é comprovada; os insumos a tornam sua.

Use-os ao gerar conceitos de anúncios estáticos em volume (Meta, Instagram, LinkedIn, display). Percorra **todos** os templates em vez de se agrupar em 2 ou 3 favoritos: diversidade de templates é diversidade de ângulos, e o vencedor geralmente não é o que você teria escolhido à mão.

## Unicórnio de Escala vs. Elenco de Apoio (leia os níveis assim)

Cada template traz um **nível (S–F)** e um **papel no funil**, destilados do ranking de 51 formatos criativos da Meta feito por Dara Denney. A pergunta que organiza os níveis não é "funciona?", mas **"é um *unicórnio de escala* que fura públicos frios inéditos, ou um *membro do elenco de apoio* que converte pessoas que já estão no meio/fundo do funil?"**

- **Unicórnios de escala** (S/A) escalam de forma confiável em públicos frios e inéditos. Poucos fazem isso: recorra a eles primeiro quando precisar de alcance novo.
- **Elenco de apoio** (B/C) converte principalmente no meio do funil. Isso não é rebaixamento: um template de nível B ainda pode ser o seu melhor conversor para tráfego aquecido. **Não mate um bom formato de apoio por falhar em escalar no frio: esse nunca foi o trabalho dele.** Monte um portfólio.
- Os formatos **decaídos** (D–F) saturaram, trazem risco de direitos/compliance ou "não convertem" mais. Estão sinalizados no texto para você não gastar um lote com eles.

Leia os níveis como *prioridade de alcance*, não como *qualidade*. Quando o objetivo é escala no frio, pese o lote para S/A. Ao alimentar o meio do funil e o retargeting, o elenco de apoio de nível B é exatamente o certo.

Os níveis aqui cobrem **apenas estáticos**. Para o mapa S–F completo de *todos* os formatos criativos da Meta (incluindo os formatos de vídeo/UGC/parceria que dominam o topo do ranking: anúncios de parceria, VSLs, anúncios yapper, anúncios de autoridade), veja `references/meta-creative-formats.md`, o mapa de formatos. Esta biblioteca é a fatia estática desse quadro maior.

## Como Usar Esta Biblioteca

1. **Embase primeiro.** Leia o corpus de insumos (anúncios vencedores, avaliações, comentários de anúncios, tom de voz da marca) antes de gerar qualquer coisa. Veja "Insumos Embasados" no SKILL.md.
2. **Percorra os templates, ponderados por nível.** Para um lote de N conceitos, distribua por todo o conjunto de templates. Quando o objetivo é alcance inédito em público frio, pese para os níveis S/A (Founder Message, Origin Story, Grid Static); ao alimentar o meio do funil e o retargeting, o elenco de apoio de nível B é exatamente o certo. Pule os formatos decaídos D–F, a menos que tenha um motivo específico.
3. **Preencha os slots a partir do material-fonte.** Toda variação tira a copy de uma avaliação real, de um padrão de anúncio vencedor ou de um comentário de anúncio, e cita qual.
4. **Escreva a descrição visual.** Cada conceito inclui direção visual suficiente para que um designer ou uma ferramenta de geração de imagem o produza sem adivinhar.

## Regras de Geração

- Toda variação deve incluir: **nome do template, copy da headline, copy do corpo, descrição visual, embasamento na fonte**
- Embasamento na fonte = em qual avaliação, anúncio vencedor ou comentário este conceito se baseia
- Nunca produza uma variação sem embasamento na fonte: sem afirmações, estatísticas ou depoimentos inventados
- Tire a copy diretamente da linguagem do cliente sempre que possível; não parafraseie avaliações em marketês
- Siga o documento de tom de voz da marca no tom, não a voz genérica de resposta direta
- Apenas nomes, estatísticas e citações reais: prova social fabricada é uma violação de compliance e de confiança

---

## Os Templates

Cada template é marcado com **Nível** (prioridade de alcance S–F) e **Papel** (escala em público frio vs. elenco de apoio). Veja a nota de enquadramento acima.

### 1. Headline Statement

Afirmação ousada de uma linha. Uma única imagem de produto como herói. Fundo mínimo. A headline faz todo o trabalho.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. Formato raiz da era impressa; só bomba com uma mensagem *excelente* e combina melhor com um tratamento Callout (veja abaixo).
- **Estrutura**: uma linha de texto dominante (60%+ do peso visual), imagem do produto, logo pequeno
- **Slot de copy**: uma afirmação específica o bastante para parar o scroll
- **Exemplo DTC**: "O último pó de greens que você vai comprar."
- **Exemplo SaaS**: "Feche os livros em 3 dias, não em 3 semanas."
- **De onde tirar**: o gancho do seu anúncio vencedor mais forte ou o benefício mais repetido nas avaliações

### 2. Nós vs. Eles

Comparação lado a lado. O concorrente ou o "jeito antigo" à esquerda (esmaecido), seu produto à direita (em cores plenas). 4-6 linhas de comparação.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. O "nós vs. eles" entra de forma confiável no top 8 de uma marca; converte bem para quem já está pesando você contra uma alternativa, mas raramente é o formato que abre alcance inédito em público frio.
- **Estrutura**: duas colunas, marcas de certo/errado por linha, o seu lado visualmente vivo
- **Slot de copy**: linhas de comparação, cada uma um diferencial real, sem enchimento
- **Exemplo DTC**: "O multivitamínico deles: 13 ingredientes. O nosso: 60."
- **Exemplo SaaS**: "Planilhas: 6 horas por semana. Nós: 6 minutos."
- **De onde tirar**: avaliações que mencionam troca, ou comentários comparando você a um concorrente

### 3. Stat Callout

Um único número dominante ocupa 60% do visual. Contexto de apoio embaixo.

- **Nível**: C. **Papel**: elenco de apoio situacional. Estáticos de estatística funcionam para marcas de luxo/varejo e objetivos de awareness/tráfego, mas rendem abaixo no ROI de resposta direta de D2C. Use quando o número *é* o diferencial, não como padrão.
- **Estrutura**: estatística gigante, uma linha de contexto, âncora de produto ou logo
- **Slot de copy**: um número real e defensável: medição vence superlativo
- **Exemplo DTC**: "97% dos usuários sentem diferença em 14 dias."
- **Exemplo SaaS**: "11 horas economizadas por vendedor, por semana."
- **De onde tirar**: estudos de caso, analytics do produto ou dados de pesquisa: nunca invente o número

### 4. Review Card

Um depoimento de cinco estrelas estilizado como print de uma avaliação de produto. Nome do avaliador, nota em estrelas, data.

- **Nível**: E. **Papel**: decaído. Estáticos de depoimento costumam decepcionar ("profissionais de marketing são ruins nisso"), *a menos que* a avaliação seja uma pepita de ouro genuína: uma frase específica, surpreendente e literal que não poderia ser inventada. Pule o elogio genérico de 5 estrelas; reserve isto para a única avaliação que te faz parar.
- **Estrutura**: parece uma interface de avaliação nativa (G2, Trustpilot, Amazon, App Store: combine com o lugar onde seus compradores leem avaliações)
- **Slot de copy**: uma avaliação real, literal: a credibilidade do artefato é o seu realismo
- **Exemplo DTC**: um card do Trustpilot: "Já testei 6 desses. Esse é o único que comprei de novo."
- **Exemplo SaaS**: um card no estilo G2: "Matei 4 ferramentas e substituí por essa."
- **De onde tirar**: `inputs/reviews/` literalmente, com permissão onde a plataforma exigir

### 5. Testimonial Stack

Três citações de clientes dispostas na vertical, com foto + nome + citação de uma linha cada.

- **Nível**: E. **Papel**: decaído (mesma classe do Review Card). Uma pilha de depoimentos continua sendo uma pilha de depoimentos: só vale o espaço se as três citações forem pepitas de ouro específicas e cada uma cobrir uma objeção *diferente*. Se forem elogios intercambiáveis, corte.
- **Estrutura**: três linhas curtas; as citações precisam ser escaneáveis em 2 segundos cada
- **Slot de copy**: três citações cobrindo objeções ou benefícios *diferentes*, não o mesmo elogio três vezes
- **Exemplo DTC**: três clientes falando de resultado, sabor e conveniência
- **Exemplo SaaS**: três cargos (colaborador, gestor, executivo), cada um elogiando o próprio resultado
- **De onde tirar**: avaliações: escolha por cobertura, não apenas por entusiasmo

### 6. Antes / Depois

Imagem dividida com uma seta no meio. Enquadramento de transformação: resultados do produto, fluxo de trabalho ou prova visual.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. Antes/depois (e seu primo, os anúncios de progressão) convertem bem para quem já é consciente do problema; mostram o resultado, mas raramente abrem alcance frio sozinhos.
- **Estrutura**: dois painéis, seta ou divisor, copy mínima rotulando cada estado
- **Slot de copy**: rotule os estados nas palavras do cliente ("pavor de planilha no domingo à noite" → "Os relatórios se enviam sozinhos")
- **Exemplo DTC**: pele, energia, espaço: a clássica transformação visual
- **Exemplo SaaS**: fluxo bagunçado de 6 abas → um painel limpo
- **Nota de compliance**: afirmações de antes/depois são reguladas em saúde, finanças e beleza: confira a política da plataforma antes de usar
- **De onde tirar**: linguagem de transformação nas avaliações ("eu costumava X, agora eu Y")

### 7. Problema / Solução

A dor em cima (texto ou imagem), o produto como resposta embaixo.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. Parente próximo do tratamento de objeções, que "funciona rápido" e cai no top 15 da maioria das marcas. Mais forte quando a dor é formulada com as palavras exatas do cliente.
- **Estrutura**: duas zonas: tensão em cima, alívio embaixo
- **Slot de copy**: a dor nas palavras exatas do cliente, depois a resposta de uma linha do produto
- **Exemplo DTC**: "Cansada de 6 suplementos toda manhã?" → visual de uma única dose
- **Exemplo SaaS**: "Seu CRM não sabe nada sobre o uso do produto." → print da integração
- **De onde tirar**: a formulação de dor mais comum em `inputs/reviews/`: o literal vence a paráfrase

### 8. Founder Message

Bilhete em estilo manuscrito ou em texto simples do fundador. Tom conversacional e pessoal.

- **Nível**: S. **Papel**: unicórnio de escala em público frio. O conteúdo do fundador é o *primeiro* destaque de performance mais confiável em qualquer nível de produção: contar a história de *por que* você criou a marca conecta automaticamente com públicos frios que têm o mesmo problema. A variante estática "carta do fundador" bomba em períodos de vendas. Recorra a ela primeiro.
- **Estrutura**: layout de bilhete, nome/foto do fundador, sem imagem glamourizada do produto
- **Slot de copy**: "Eu criei isso porque..." um parágrafo honesto, sem verniz de marketing
- **Exemplo DTC**: "Oi, eu fiz isso porque todo snack 'saudável' era doce disfarçado."
- **Exemplo SaaS**: "Trabalhei 6 anos com RevOps. Essa é a ferramenta que eu vivia desejando que existisse."
- **De onde tirar**: a história real da fundação: este template desmorona se for fabricado

### 9. Feature Spotlight (Destaque de Ingrediente)

O produto como herói no centro, 4-6 caixas de callout nas bordas destacando os componentes-chave.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. É um tratamento *callout*, uma das alavancas estáticas mais confiáveis; combina com o Headline Statement. Quando os callouts ensinam em vez de vender, resvala para o território do infográfico educativo (também B, abaixo).
- **Estrutura**: imagem no centro, callouts radiais, cada callout com 3-6 palavras
- **Slot de copy**: os componentes sobre os quais os compradores realmente perguntam, não a lista completa de funcionalidades
- **Exemplo DTC**: frasco do produto com callouts por ingrediente-chave e o que ele faz
- **Exemplo SaaS**: print do painel com callouts nas 4 funcionalidades que as avaliações mais mencionam
- **De onde tirar**: quais funcionalidades/ingredientes mais aparecem em avaliações e comentários

### 10. Press Mention

"Visto em" com logos de publicações e uma citação destacada.

- **Nível**: F. **Papel**: decaído, evite. Estáticos de imprensa foram campeões anos atrás; hoje são um pesadelo de direitos/permissões: grandes veículos (Vogue e companhia) perseguem ativamente o uso não licenciado de logos. A exposição jurídica pesa mais que o ganho. Se você tem cobertura genuína e licenciada, uma única citação dentro de outro formato é mais segura do que um paredão de logos. Padrão: não construa estes.
- **Estrutura**: linha de logos + uma citação forte + âncora de produto
- **Slot de copy**: uma citação real de uma cobertura real
- **Exemplo DTC**: "A primeira ideia genuinamente nova da categoria em anos." — [publicação]
- **Exemplo SaaS**: citação de analista ou de newsletter do setor com o logo do veículo
- **Nota de compliance**: use apenas logos de veículos que de fato cobriram você; confira os termos de uso de logo deles
- **De onde tirar**: imprensa, podcasts, newsletters ou menções de analistas reais

### 11. Lifestyle Hero

Produto em uso em um ambiente real. Copy mínima. Aspiracional, não vendedor.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. O visual nativo do orgânico (selfie no espelho / flat-lay / energia de "story de hot girl no IG" para marcas de consumo) parece nativo e dá bom suporte, mas não abre alcance frio de forma confiável sozinho. Para vestuário em particular, veja a variante Mood Board abaixo.
- **Estrutura**: uma fotografia faz o trabalho; no máximo uma frase curta e o logo
- **Slot de copy**: 5-8 palavras, com sabor de identidade ("Manhãs, resolvidas.")
- **Exemplo DTC**: produto na bancada da cozinha em plena rotina
- **Exemplo SaaS**: a ferramenta na tela num momento real de trabalho (daily, fechamento, dia de entrega)
- **De onde tirar**: padrões visuais dos anúncios vencedores; linguagem de identidade nas avaliações

### 12. Numbered List

"5 motivos pelos quais [público] está trocando para [marca]." Ícones ao lado de cada ponto.

- **Nível**: E. **Papel**: decaído. Estáticos de listículo funcionaram um ou dois anos atrás e esfriaram ultimamente. Se precisar, um *infográfico educativo* (abaixo) é a evolução mais saudável do mesmo instinto de "ensinar em um quadro". Não abra um lote com isto.
- **Estrutura**: linhas numeradas, ícone + frase curta em cada, âncora de produto na base
- **Slot de copy**: cada motivo um ângulo distinto: dor, resultado, prova, diferencial, preço
- **Exemplo DTC**: "5 motivos pelos quais corredores trocaram para [marca] este ano"
- **Exemplo SaaS**: "4 motivos pelos quais times financeiros estão deixando [ferramenta legada]"
- **De onde tirar**: agregue os motivos de troca mais comuns nas avaliações

### 13. FAQ Card

Uma objeção comum como a pergunta, respondida diretamente.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. É o tratamento de objeções em forma estática: um dos formatos de apoio que funcionam mais rápido, top 15 na maioria das marcas. A objeção *do jeito que os clientes a formulam* é o gancho inteiro.
- **Estrutura**: pergunta em destaque, resposta concisa, âncora de produto
- **Slot de copy**: a objeção *do jeito que os clientes a formulam*: o reconhecimento é o gancho
- **Exemplo DTC**: "Mas funciona em pele sensível? Funciona. Testamos em 200 pessoas com eczema."
- **Exemplo SaaS**: "Isso passa na nossa revisão de segurança? SOC 2 Tipo II, SSO, hospedagem na UE."
- **De onde tirar**: `inputs/comments/`: as objeções que as pessoas postam publicamente sob seus anúncios

### 14. Competitor Callout

Nomeie um concorrente específico (ou o padrão da categoria) e explique a diferença. Ousado, mas factual.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. Um híbrido mais afiado de "nós vs. eles" / callout; converte quem compara e já está no seu conjunto de consideração. Ótimo para o morno/meio de funil, não é um abridor de alcance frio.
- **Estrutura**: o nome deles vs. o seu, um único eixo claro de diferença
- **Slot de copy**: uma diferença que você consegue defender com fatos: afirmações comparativas atraem escrutínio
- **Exemplo DTC**: "Como a [concorrente], menos 14 g de açúcar."
- **Exemplo SaaS**: "A [concorrente] cobra por usuário. Nós não."
- **Nota de compliance**: publicidade comparativa precisa ser verdadeira e comprovável; algumas plataformas restringem citar concorrentes
- **De onde tirar**: menções a concorrentes em avaliações e comentários: os clientes nomeiam a alternativa por você

### 15. Origin Story

Foto do fundador com a narrativa do por-que-criamos-isto. Copy mais longa que nos outros formatos.

- **Nível**: S. **Papel**: unicórnio de escala em público frio (mesma família de conteúdo do fundador da Founder Message). O momento específico de origem conecta automaticamente com públicos frios que têm o mesmo problema; é o único estático de copy longa que abre alcance inédito de forma confiável. Combina bem também com públicos aquecidos/retargeting.
- **Estrutura**: retrato ou foto da equipe, 2-3 parágrafos curtos, produto em segundo plano
- **Slot de copy**: o momento ou a frustração específica que deu início a tudo: a especificidade é a credibilidade
- **Exemplo DTC**: "Passamos 2 anos e 47 lotes para acertar isso. Eis o porquê."
- **Exemplo SaaS**: "Éramos o cliente. A ferramenta de que precisávamos não existia, então a construímos."
- **De onde tirar**: a história real: combina melhor com públicos aquecidos/retargeting do que com o frio

### 16. Grid Static (Multi-SKU / Kit)

Uma grade organizada da sua linha de produtos, de um kit ou de uma coleção: um quadro limpo, vários SKUs. Linha opcional "compre o conjunto".

- **Nível**: A. **Papel**: escala em público frio. Fácil de fazer e um teste comprovado de fruta mais baixa: destaque de performance em uma marca de 9 dígitos. Escala porque mostra variedade e deixa o espectador frio escolher sozinho o SKU que serve para ele. O primeiro estático a testar quando você tem mais de um produto.
- **Estrutura**: 4–9 blocos de produto sobre um fundo neutro, iluminação/corte consistentes, logo pequeno + preço opcional do kit
- **Slot de copy**: mínima: o nome de uma coleção ou uma linha "monte seu kit"; os produtos falam por si
- **Exemplo DTC**: uma grade 3×3 de todos os sabores com o preço do kit "Experimente a linha toda"
- **Exemplo SaaS**: uma grade das ferramentas/integrações incluídas no plano: "uma assinatura, tudo incluso"
- **De onde tirar**: em torno de quais SKUs/kits as avaliações e os comentários se agrupam; abra com as combinações pedidas

### 17. Callout

Produto como herói com 3–5 rótulos curtos apontando partes específicas: o "o que torna isto diferente" anotado diretamente na imagem.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. Uma das alavancas estáticas mais duráveis; combina com o Headline Statement e sustenta o Feature Spotlight. Barato de iterar, lê rápido.
- **Estrutura**: produto no centro, linhas-guia até 3–5 rótulos, cada rótulo com 2–5 palavras
- **Slot de copy**: os atributos sobre os quais os compradores realmente perguntam, não enchimento de ficha técnica
- **Exemplo DTC**: um tênis com callouts na sola, no material, no peso
- **Exemplo SaaS**: um print do painel com callouts nas três funcionalidades que as avaliações mais citam
- **De onde tirar**: as funcionalidades/atributos que se repetem em avaliações e comentários de anúncios

### 18. Mood Board (Vestuário)

Uma colagem curada (produto, textura, cenário, paleta) montada como um board do Pinterest. Identidade acima de informação.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil, vestuário/lifestyle. Ótimo para marcas de moda e casa em que a *vibe* é o produto; vende o mundo em que o comprador está entrando.
- **Estrutura**: 3–6 blocos misturando fotos de produto, tecido/textura e cena aspiracional; paleta coesa
- **Slot de copy**: no máximo uma frase curta de identidade ("Luxo discreto, no dia a dia.")
- **Exemplo DTC**: um guarda-roupa cápsula disposto com a paleta da estação e uma foto de local
- **Exemplo SaaS**: raramente aplicável: use o Lifestyle Hero, a menos que a marca venda uma estética
- **De onde tirar**: a linguagem visual dos anúncios vencedores; palavras de identidade/estética nas avaliações

### 19. Educational Infographic

Um único quadro que *ensina* algo verdadeiro (um mecanismo, uma comparação, um "como funciona") estilizado para parecer conteúdo, não anúncio.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil, e subutilizado. Disfarça-se de conteúdo, então conquista uma atenção que os formatos de venda agressiva não conquistam. A evolução mais saudável do Listicle (hoje decaído).
- **Estrutura**: um diagrama, ciclo ou corte transversal rotulado; marca mínima até a âncora
- **Slot de copy**: um ponto de ensino genuíno e verificável: nunca uma estatística ou um mecanismo fabricado
- **Exemplo DTC**: "Como [ingrediente] é realmente absorvido" em um diagrama simples de três passos
- **Exemplo SaaS**: um mapa de fluxo "antes vs. depois da sua stack" mostrando onde a ferramenta se encaixa
- **Nota de compliance**: o enquadramento educativo eleva o nível de exigência de verdade: toda afirmação no gráfico precisa ser comprovável
- **De onde tirar**: as perguntas de mecanismo nos comentários ("mas como funciona?") e fatos documentados do produto

### 20. Challenging Your Beliefs

Abre com uma afirmação contrária que nomeia uma crença limitante da persona e depois a vira do avesso. Gancho de confronto, resolvido embaixo.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil. Funciona quando você realmente conhece as crenças limitantes da persona; exige um reenquadramento específico e merecido (em vídeo pede B-roll; como estático pede um contraste visual nítido).
- **Estrutura**: afirmação de crença ousada no alto, a virada embaixo, o produto como prova
- **Slot de copy**: a crença nas palavras do cliente, depois o fato que a corrige. Declare o fato; não encene uma revelação do tipo "Você não precisa de X. Você precisa de Y." (um cacoete de IA)
- **Exemplo DTC**: "A maioria das pessoas desiste do whey na terceira semana. O nosso é uma goma de 90 calorias que você vai tomar de verdade."
- **Exemplo SaaS**: "O time médio tem 40 painéis e lê três. O [Produto] manda esses três números para o Slack toda manhã."
- **De onde tirar**: objeções e equívocos que aparecem em comentários e avaliações

### 21. Tweet / Reddit Screenshot

Um único tweet ou post do Reddit estilizado como print nativo: prova social real como criativo, mais forte quando usado como *primeiro quadro*.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil; especialmente eficaz como gancho/primeiro quadro. Ponto ideal em torno da faixa de investimento mensal de US$ 100 mil–250 mil, onde ângulos novos importam.
- **Estrutura**: um card de tweet/Reddit com precisão de pixel: avatar, handle, carimbo de hora, contagens de engajamento
- **Slot de copy**: um post real, literal: uma menção espontânea ou a sua própria melhor linha orgânica
- **Exemplo DTC**: um comentário do Reddit em print: "uso o [X] há 3 meses, funciona mesmo"
- **Exemplo SaaS**: um tweet de um usuário real descrevendo o resultado exato
- **Nota de compliance**: use posts reais com permissão onde exigido; nunca fabrique um print de rede social: um tweet falso é uma violação de confiança e da plataforma
- **De onde tirar**: menções reais em redes sociais, seus próprios posts orgânicos ou `inputs/comments/`

### 22. Ugly / Handwriting / Post-it

Deliberadamente sem polimento: bilhete manuscrito, post-it ou texto simples sobre uma foto. O visual antidesign parece nativo e urgente.

- **Nível**: B. **Papel**: elenco de apoio e especialista em períodos de vendas. Arrasam em janelas de vendas/promoções justamente porque parecem improvisados e sensíveis ao tempo. Entre em rotação para Black Friday, lançamentos e vendas relâmpago; não rode como padrão sempre ativo.
- **Estrutura**: um elemento tosco (post-it, bilhete de pincel, print) sobre o produto ou um fundo liso
- **Slot de copy**: uma frase direta e humana: a oferta ou o motivo, em palavras simples
- **Exemplo DTC**: um post-it com "40% off termina hoje à noite. Não esquece." colado no produto
- **Exemplo SaaS**: um rabisco "lembrete: cancelar a outra ferramenta" antes da troca
- **De onde tirar**: a própria oferta; o jeito simples como um cliente lembraria um amigo

### Mais templates de bibliotecas de anúncios ativos

Os templates 23-32 vêm de uma análise de estáticos de longa duração em bibliotecas públicas de anúncios (novembro de 2026), não do ranking de Denney. Seus níveis são **provisórios**: um palpite inicial a partir da família de formato a que cada um pertence. Os resultados da sua própria conta prevalecem sobre eles. "Visto no ar" registra o que foi observado, o que mostra que uma marca continuou pagando por aquilo, não que era lucrativo.

### 23. Apology Letter ("Sentimos Muito")

Um falso pedido de desculpas que acaba sendo uma boa notícia: "Queremos pedir desculpas a todos que compraram..." depois o motivo (esgotou, queda de preço, sabor novo), depois a oferta.

- **Nível**: B (provisório). **Papel**: elenco de apoio e especialista em períodos de vendas, da família da carta do fundador. A headline de desculpas para o scroll porque marcas raramente pedem desculpas em anúncios; a reviravolta carrega a oferta.
- **Estrutura**: headline grande "Sentimos muito", 3-5 linhas curtas de corpo em estilo de carta, a oferta em negrito, produto pequeno ou ausente
- **Slot de copy**: um motivo real para "pedir desculpas" (o estoque acabou, o preço antigo era alto demais, os clientes estavam perdendo algo) e uma oferta real. O pedido de desculpas deve ser bem-humorado, não um falso recall ou aviso de segurança
- **Exemplo DTC**: "Sentimos muito. Esquecemos de contar que cada sachê tem tanta fibra quanto 12 xícaras de brócolis. Aqui vão 40% de desconto para compensar."
- **Exemplo SaaS**: "Desculpa a todo mundo que pagou o plano anual no mês passado. Acabamos de baixar o preço. A diferença vira crédito para você."
- **Visto no ar**: um anúncio de apologia + leve 2 pague 1 de uma marca de chá rodou 56 dias durante uma promoção; o de uma marca de gomas rodou 50 dias
- **De onde tirar**: a oferta, mais uma história verdadeira por trás dela (um esgotamento, uma mudança de preço, uma funcionalidade que os clientes não viram)

### 24. Important Update

Um card de comunicado: "ATUALIZAÇÃO IMPORTANTE:" sobre um texto simples que informa uma mudança real (preço, disponibilidade, um novo mercado, um novo plano).

- **Nível**: B (provisório). **Papel**: elenco de apoio; mais forte quando a atualização é uma novidade genuína para quem já conhece a categoria. Parece um aviso, não um anúncio.
- **Estrutura**: fundo sólido, rótulo "Atualização importante", 3-4 linhas curtas, um número ou nome destacado, logo na base
- **Slot de copy**: uma mudança real com seus detalhes (o novo preço, a data, quem se qualifica)
- **Exemplo DTC**: "Atualização importante: o [produto] agora é enviado para o Canadá. A partir de US$ 24."
- **Exemplo SaaS**: "Atualização importante: o SSO agora está em todos os planos, inclusive no Starter."
- **Nota de compliance**: nunca o estilize como uma mensagem de uma plataforma, de um órgão regulador, do banco ou do empregador do comprador
- **De onde tirar**: mudanças reais de produto, preço ou disponibilidade, do changelog ou do calendário de lançamentos

### 25. Reassurance List ("Pare de Achar Que Tem Algo Errado Com Você")

Diz ao leitor para parar de se culpar, lista as experiências específicas que são normais e então apresenta o produto como a forma de lidar com elas.

- **Nível**: B (provisório). **Papel**: elenco de apoio para compradores conscientes do problema que se sentem sozinhos com ele. O alívio é o gancho; a lista prova que você entende a experiência.
- **Estrutura**: headline ousada "Pare de achar que...", 3-4 tópicos de experiências específicas, uma linha nomeando o produto
- **Slot de copy**: as experiências nas palavras exatas do cliente, cada uma específica o bastante para fazer a pessoa se sentir vista
- **Exemplo DTC**: "Pare de achar que você é ruim com dinheiro. Esquecer uma conta quando você tem 14 vencimentos por mês não é defeito de caráter..."
- **Exemplo SaaS**: "Pare de achar que você é ruim com e-mail. Perder threads com 200 mensagens por dia não é um problema de habilidade..."
- **Nota de compliance**: em saúde, não faça diagnóstico, não diga às pessoas para ignorarem sintomas e tenha em mente a regra da Meta contra insinuar autopercepção negativa
- **De onde tirar**: avaliações e posts de fóruns em que os clientes descrevem o que achavam que estava errado com eles

### 26. Simple Guarantee

A garantia é a headline: "Se você não amar em 60 dias, compramos o seu frasco de volta."

- **Nível**: B (provisório). **Papel**: elenco de apoio de meio de funil para compradores céticos e avessos a risco; um dos formatos de maior duração observados. A reversão de risco faz a persuasão.
- **Estrutura**: a garantia como headline, uma linha sobre por que é seguro experimentar, imagem do produto, um selo de confiança
- **Slot de copy**: os termos reais da garantia em palavras simples: o prazo, a condição, o que a pessoa recebe de volta
- **Exemplo DTC**: "Durma melhor em 30 noites, ou sai de graça. Sem perguntas constrangedoras."
- **Exemplo SaaS**: "Reduza seu fechamento em 3 dias no primeiro mês, ou devolvemos o ano."
- **Visto no ar**: o anúncio de garantia de uma marca de suplementos rodou 481 dias
- **Nota de compliance**: declare as condições que se aplicam; uma garantia em um anúncio é uma promessa que a empresa precisa cumprir
- **De onde tirar**: a política real de reembolso ou garantia. Combine com **offers** para desenhar uma se você não tiver

### 27. With / Without

Dois estados lado a lado da mesma pessoa ou tarefa: com o jeito antigo e com você. Ao contrário do Antes / Depois, nada precisa mudar com o tempo.

- **Nível**: B (provisório). **Papel**: elenco de apoio de meio de funil, na família Nós vs. Eles. Mais fácil de comprovar que uma transformação porque compara duas abordagens, e não os resultados de uma pessoa.
- **Estrutura**: quadro dividido, cor contrastante por lado, "Com [jeito antigo]" vs. "Com [você]", 2-3 linhas de resultado sob cada um
- **Slot de copy**: o mesmo resultado medido dos dois jeitos (candidaturas enviadas, horas gastas, passos dados)
- **Exemplo DTC**: "Com uma balança comum: um número. Com o [produto]: tendências de músculo, gordura e água."
- **Exemplo SaaS**: "Com planilhas: 6 horas por semana. Com o [produto]: 10 minutos."
- **Visto no ar**: um app de ferramentas para vagas reutilizou este layout 26 vezes
- **Nota de compliance**: se você citar um concorrente, siga as regras do Competitor Callout
- **De onde tirar**: histórias de troca nas avaliações; seus próprios benchmarks medidos

### 28. Venn Diagram

Dois ou três círculos para as coisas que o comprador quer, com o produto na interseção.

- **Nível**: C (provisório). **Papel**: elenco de apoio situacional. Funciona quando o argumento do produto realmente é "o único que faz tudo isso"; cai por terra quando os círculos são genéricos.
- **Estrutura**: uma headline de problema de uma linha, 2-3 círculos rotulados, logo na interseção, fundo liso
- **Slot de copy**: benefícios que os compradores normalmente precisam trocar uns pelos outros
- **Exemplo DTC**: "Gostoso" / "Saudável de verdade" / "Menos de R$ 10 por porção", com o produto no meio
- **Exemplo SaaS**: "Rápido de configurar" / "Relatórios poderosos" / "Preço por empresa, não por usuário"
- **De onde tirar**: avaliações que dizem "o único que..."; os trade-offs que os compradores mencionam em posts de comparação

### 29. Stages (Quadrinho de Progressão)

Uma sequência de 3-4 painéis mostrando como a situação do comprador progride, terminando com o produto. O formato de progressão como estático.

- **Nível**: B. **Papel**: elenco de apoio de meio de funil (a Progressão é de nível B no mapa de formatos). Cada painel avança a história, então segura a atenção por mais tempo do que um quadro único.
- **Estrutura**: headline "Os 4 estágios de [problema]", painéis numerados com uma linha cada, um painel final ou banner com o produto
- **Slot de copy**: estágios que o comprador reconhece da própria experiência, nas palavras dele
- **Exemplo DTC**: "Os 4 estágios do meal prep: planejar, comprar, cozinhar, desistir na quarta"
- **Exemplo SaaS**: "Os 4 estágios do reporting: planilhas, mais planilhas, uma ferramenta de BI que ninguém abre, [produto]"
- **Nota de compliance**: não prometa resultados médicos na copy dos painéis; painéis também são afirmações
- **De onde tirar**: a ordem em que os clientes descrevem ter testado coisas nas avaliações ("primeiro tentei X, depois Y...")

### 30. Character Story ("Esse É o Mike")

Um personagem simples (boneco de palitos ou ilustração simples) com uma história de três linhas: quem é, o problema, o que fez. Termina com "Seja como o Mike."

- **Nível**: C (provisório). **Papel**: elenco de apoio situacional; pega emprestada uma estrutura de meme conhecida. Melhor para públicos que respondem a humor e para problemas constrangedores de mostrar em uma pessoa real.
- **Estrutura**: headline "Esse é o [nome].", história curta em 3 linhas, um desenho simples, fecho "Seja como o [nome]."
- **Slot de copy**: uma persona que o comprador reconhece, com idade, rotina e problema específicos
- **Exemplo DTC**: "Esse é o Sam. O Sam corre 3 vezes por semana. Os joelhos do Sam doem. O Sam trocou de tênis. Seja como o Sam."
- **Exemplo SaaS**: "Essa é a Priya. A Priya passava as sextas montando relatórios. A Priya automatizou. Seja como a Priya."
- **De onde tirar**: o perfil mais comum do seu ICP e a solução mais comum dele

### 31. Signs Checklist

"7 sinais de que seu tênis de corrida acabou" ou "Donos de casa: reparam nisso?" Uma lista de autodiagnóstico que o leitor confere em si mesmo.

- **Nível**: C (provisório). **Papel**: elenco de apoio situacional, primo do Numbered List decaído. Se sustenta melhor porque o leitor se confere com a lista em vez de ler motivos para comprar.
- **Estrutura**: headline "[N] sinais...", 4-9 itens curtos (checkboxes ou tópicos), uma imagem de apoio, produto ou CTA por último
- **Slot de copy**: sinais nas palavras do comprador que sejam verdadeiros para o problema, não uma lista construída para fazer todo mundo se qualificar
- **Exemplo DTC**: "5 sinais de que a ração do seu cachorro não está caindo bem"
- **Exemplo SaaS**: "6 sinais de que os dados do seu CRM estão custando negócios"
- **Nota de compliance**: em saúde, listas de sintomas não podem insinuar um diagnóstico nem empurrar as pessoas para a automedicação; a Meta restringe anúncios que afirmam condições de saúde pessoais ("Você está deprimido?")
- **De onde tirar**: avaliações e tickets de suporte descrevendo o que as pessoas notaram antes de comprar

### 32. Exaggerated Visual

Uma imagem impactante e exagerada (um joelho gritando, um produto gigante, uma cena surreal) com uma headline curta e direta e um corpo de prova.

- **Nível**: B (provisório). **Papel**: elenco de apoio com alcance frio quando a imagem é estranha o bastante para parar o scroll. A imagem faz o gancho; a copy precisa ser simples para que o anúncio não pareça um truque.
- **Estrutura**: uma imagem exagerada cobrindo a maior parte do quadro, headline de 3-6 palavras, 1-2 linhas de prova, produto pequeno
- **Slot de copy**: a dor ou o resultado que a imagem exagera, declarado literalmente
- **Exemplo DTC**: um sofá ilustrado afundando no chão: "Ainda sentando no sofá da faculdade?"
- **Exemplo SaaS**: uma caixa de entrada desenhada como uma torre desabando: "500 não lidos até terça?"
- **Nota de compliance**: corpos e partes do corpo acionam as regras de saúde pessoal da Meta: sem humilhar e sem imagens de corpo de antes/depois para emagrecimento
- **De onde tirar**: a metáfora de dor mais forte que os clientes usam nas avaliações ("meus joelhos gritam", "minha caixa de entrada está me afogando")

## Estilos Visuais (aplique a qualquer template)

Um estilo muda como o template parece, não o que ele defende. Combine qualquer template acima com um destes para obter um anúncio de aparência nova sem um ângulo novo; teste o estilo e o template separadamente para saber qual dos dois moveu os resultados.

| Estilo | Como parece | Combina bem com |
|---|---|---|
| **Texto em modo escuro** | Texto branco sobre preto, sensação de bloco de notas do celular, sem imagens | Founder Message, Reassurance List |
| **Tela de computador retrô** | Terminal azul ou monitor antigo, tipografia monoespaçada | Reassurance List, Headline Statement |
| **Outdoor** | A mensagem em um outdoor de beira de estrada numa foto | Headline Statement, Nós vs. Eles (um outdoor de dois painéis) |
| **Mural / flyer** | Um cartaz ou flyer colado numa parede | Signs Checklist, Headline Statement |
| **Slide de apresentação** | A mensagem numa tela de conferência com um palestrante e plateia | Challenging Your Beliefs, Headline Statement |
| **Quadro branco** | Pincel manuscrito num quadro branco | Nós vs. Eles, With / Without |
| **Placa manuscrita** | Uma pessoa real segurando uma placa letrada à mão | Review Card, Origin Story |
| **Escrita no espelho** | Texto escrito num espelho de banheiro | Problema / Solução, Reassurance List |
| **Card de revista ou notícia** | Um rótulo "Notícias" e um layout de headline editorial | Educational Infographic, Important Update |
| **Jornal** | A capa de um jornal com a oferta como manchete | Ugly / Post-it de vendas, Important Update |
| **Anúncio impresso vintage** | Anúncio ilustrado dos anos 1950-60 com tipografia de época | Exaggerated Visual, Headline Statement |
| **Ilustração** | Arte desenhada à mão ou em estilo de livro infantil | Character Story, Educational Infographic |
| **Meme** | Um template de meme conhecido com os dois estados rotulados | With / Without, Antes / Depois |
| **Moldura de app de pintura / retrô** | O design exibido dentro de um programa de pintura antigo ou numa tela de celular retrô | Ugly / Post-it, Founder Message |

**Regras para estilos que tomam emprestado um visual real:**
- **Estilos de notícia e revista** não devem copiar o nome, o cabeçalho ou o logo de um veículo real, nem fazer um anúncio parecer reportagem independente (o problema de direitos do Press Mention, mais as regras de formato enganoso). Um rótulo "Notícias" só é aceitável quando o conteúdo é uma notícia real sobre você.
- **Molduras de app retrô** são um estilo visual. **Caixas de diálogo de sistema falsas não são**: um anúncio que parece um alerta de sistema operacional, uma notificação, uma tela de "conteúdo sensível" ou um botão funcional mostra recursos que não existem, o que a Meta rejeita. Mantenha a moldura obviamente decorativa e o CTA no botão real do anúncio.
- **Estilos vintage e de tabloide** convidam a afirmações de tabloide ("médicos chocados", "surpreendentemente, funcionou"). Mantenha as afirmações no que você consegue comprovar; o estilo é a piada, não a afirmação.

---

## Formato de Saída por Conceito

Cada conceito gerado segue esta estrutura:

```markdown
## Concept [N]: [Nome do Template]

**Headline**: [a copy da headline]
**Body**: [copy de apoio, se o template a usar]
**Visual**: [descrição de layout específica o bastante para desenhar ou gerar a partir dela]
**Image prompt**: [prompt para a ferramenta de imagem, se for gerar — veja generative-tools.md]
**Grounded in**: [qual avaliação / anúncio vencedor / comentário originou isto, citado ou nomeado]
```

Registre o **nível** de cada conceito junto ao seu template para que o revisor veja o papel no funil de relance. Para um lote, acrescente um `INDEX.md` listando cada conceito com seu tipo de template, nível e fonte de embasamento, para que o revisor escaneie 50 conceitos em dois minutos.

## Distribuição do Lote

Para um lote padrão de 50 conceitos: distribua as variações pelo conjunto de templates, mas deixe o nível e o objetivo de funil moldarem a ponderação em vez de distribuir por igual. Para um lote de alcance frio, priorize os níveis S/A (Founder Message, Origin Story, Grid Static); para um lote aquecido/retargeting, apoie-se no elenco de apoio de nível B (Callout, FAQ Card, Antes/Depois, Competitor Callout, Simple Guarantee, With / Without); para uma promoção, acrescente Apology Letter, Important Update e Ugly / Post-it. Trate os níveis provisórios dos templates 23-32 como palpites até a sua conta ter resultados. Pule os formatos decaídos D–F (Press Mention, estáticos de depoimento, Numbered List), a menos que tenha um motivo específico. Se os dados de performance mostrarem que certos templates vencem de forma consistente para esta marca, mude para 60% de templates comprovados / 40% de cobertura do ciclo completo, mas nunca reduza a cobertura a zero. A fadiga é o motivo de você gerar diariamente; o template que estará cansado no mês que vem é o que você está escalando hoje.
