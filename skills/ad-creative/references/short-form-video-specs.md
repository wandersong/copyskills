# Vídeo Vertical Curto: Especificação de Produção e Formatos de Creator

A camada de ofício de plataforma por baixo de qualquer vídeo 9:16 para TikTok, Reels ou Shorts (as restrições que decidem se uma boa ideia sobrevive ao contato com o feed), mais uma biblioteca em níveis de formatos de creator/UGC e de fundador que rendem de forma consistente para crescimento e mídia paga.

A Parte 1 (a especificação) se aplica a **todo** vídeo vertical que esta skill produz: as revelações de iMessage em [imessage-video-ads.md](imessage-video-ads.md), os anúncios em motion em [motion-video-ads.md](motion-video-ads.md) e os formatos de creator abaixo. A Parte 2 é a biblioteca de formatos.

---

## Parte 1: A Especificação de Vídeo Vertical

### Canvas
- **1080×1920 (9:16), 30 fps, MP4.** Filmagens de qualquer resolução/orientação são cortadas no centro para preencher (`object-fit: cover`); misturar resoluções de origem não é problema.

### Zonas seguras (a restrição mais esquecida)
A interface das plataformas cobre as bordas do quadro: a barra de ações, a pilha de legendas, o botão de música e a linha da conta ficam todos *por cima* do seu vídeo. Texto ou visuais importantes nessas faixas ficam cobertos. Mantenha tudo dentro da **faixa segura multiplataforma**: o pior caso entre as margens do TikTok e do IG Reels num canvas de 1080×1920:

| Borda | Mantenha livre | Por quê |
|---|---|---|
| **Topo** | 220px | Abas do TikTok + linha da conta do IG |
| **Base** | 500px | Pilha de legenda / música / CTA (as duas plataformas) |
| **Esquerda** | 180px | Simetria com a direita |
| **Direita** | 180px | Barra de ações (curtir/comentar/compartilhar/música) |

**Resultado: uma faixa de texto centralizada de 720×1200, de y=220 a y=1420.** Componha todas as legendas e visuais essenciais dentro dela. Confira com uma sobreposição de zona segura antes de um grande investimento. (Esses números mudam com as atualizações dos apps: reverifique de vez em quando; são um pior caso bem fundamentado, não uma lei permanente.)

### Estilo de legenda (TikTok clássico)
Preenchimento branco, contorno preto, **sem pílula de fundo**: o visual nativo que parece orgânico, e não anúncio:

```css
color: #fff;
font-family: "TikTok Sans", sans-serif;  /* ou uma sans variável parecida; embuta a fonte, não presuma que está instalada */
font-weight: 700;
paint-order: stroke fill;                  /* contorno atrás do preenchimento: mantém os glifos nítidos */
-webkit-text-stroke: 8px #000;
text-shadow: 0 2px 10px rgba(0, 0, 0, 0.35);
```

- **As legendas são estáticas**: sem transições de entrada/saída. A legenda está totalmente visível no primeiro quadro da sua janela, e a janela coincide exatamente com o trecho de vídeo (mesmo início, mesmo fim). Legendas animadas parecem "feitas por uma marca".
- **Ajuste automático de tamanho para caber na faixa.** Comece em ~58px e reduza em passos de ~2px até o texto caber na faixa segura (caixa de ajuste de ~1150px de altura), mínimo de ~26px. Nunca estoure a faixa, nunca corte no meio de um glifo. Ganchos longos em paredão de texto são uma entrada *suportada*, não um caso de falha: apenas encolhem. Meça de novo depois que a fonte realmente carregar (`document.fonts.ready`) para que o ajuste use a fonte real, e não uma reserva.

### Padrões de áudio (e a decisão orgânico vs. embutido)
- **Silencie o áudio dos clipes por padrão; deixe uma única faixa de música carregar o som.** O áudio por clipe é opcional (por exemplo, manter a voz de um creator no volume total e silenciar o B-roll).
- **Faça fade out da música nos ~0,8 s finais**: um corte seco para o silêncio parece defeito.
- **A decisão orgânica:** em TikTok/Reels orgânicos, muitas vezes é melhor postar **sem música embutida** e anexar o som em alta *dentro do app*: o algoritmo da plataforma recompensa áudio nativo/em alta, e um som dentro do app pode ser descoberto/anexado por outras pessoas. **Embuta a música** em anúncios pagos e em qualquer lugar onde não dê para anexar um som nativo (alguns cross-posts, algumas plataformas). Essa decisão afeta significativamente o alcance orgânico.

### Determinismo (se você gera de forma programática)
As renderizações devem ser reproduzíveis: sem relógios (`Date.now()`), sem `Math.random()`, sem requisições de rede na hora da renderização. Mesmas entradas → mesmo MP4, sempre. (Vale se você usa Remotion, HyperFrames ou um pipeline ffmpeg; veja a skill `video` para a escolha de framework.)

---

## Parte 2: Biblioteca de Formatos de Creator

Formatos curtos guiados por UGC e por creators que rendem de forma confiável para crescimento e mídia paga. Cada um é uma *estrutura*, não um roteiro: alimente-a com suas próprias filmagens e seu gancho. Todos obedecem à Parte 1.

Os **níveis** ranqueiam um formato em um único eixo: ele *escala um anúncio frio para públicos inéditos* (um formato "unicórnio de escala") ou apenas *converte pessoas que já estão no meio/fundo do funil* (um formato de "elenco de apoio")? **S** = os raros formatos que escalam em público frio e ainda carregam muita educação. **A** = escala bem. **B** = elenco de apoio sólido nas condições certas. **C** = situacional ou operacionalmente complexo (direitos, talento específico, ou melhor simulado do que captado). Monte um *portfólio* entre os níveis: não espere que todo formato escale. A entrega baseada em personas da Meta é o motivo de formatos protagonizados por creators (Yapper, Investigação, Autoridade, VSL) ficarem tão no alto: eles alcançam personas de forma nativa por meio dos creators que essas personas já seguem. Para a taxonomia completa dos 51 formatos e onde cada um fica, veja [meta-creative-formats.md](meta-creative-formats.md) (referência complementar) e a lógica de níveis/portfólio em [ads/references/meta-decision-system.md](../../ads/references/meta-decision-system.md).

### Formato 1: Reação + Demo (corte seco) · A
**Estrutura:** clipe de reação do creator com legenda de gancho → **corte seco** para uma gravação de tela de demo do app/produto. ~9–12 s no total.

```
[ reação · ~3 s · legenda de gancho ] → [ demo · duração completa · legenda opcional de resultado ]
```

- **Quando:** você tem (ou consegue) uma reação de creator com aparência genuína e uma demo nítida. O formato de UGC de trabalho para apps/ferramentas.
- **A legenda de gancho** acompanha o trecho da reação e faz toda a venda: ela é o anúncio. Escreva-a como o monólogo interno da reação ("eu ia apertar e esse app me convenceu do contrário"), não como uma afirmação sobre o produto.
- **O corte seco é a mecânica**: sem transição. A reação conquista a atenção, o corte entrega o resultado. Uma segunda legenda opcional na demo fecha o resultado ("12/12 desejos resistidos").
- Fonte: reações reais de UGC são o gargalo de insumo; o formato é tão bom quanto a autenticidade da reação.

### Formato 2: Tutorial em Tela Dividida "Sem Enrolação" · B
**Estrutura:** tutorial silencioso e rápido. Introdução em tela cheia → **divisão 50/50** (digitação/ação de um lado, resultado ao vivo do outro), legendas dos passos na junção. A promessa "…mas sem enrolação" = valor puro, sem conversa.

```
[ introdução · tela cheia · gancho ] → [ divisão: entrada | saída · legendas de passo em ordem na junção ]
```

- **Quando:** um passo a passo em que *mostrar* vence *narrar*: fluxos de configuração, walkthroughs de prompts, tutoriais de ferramentas. O silêncio é o diferencial (as pessoas assistem no mudo; "sem enrolação" filtra por alta intenção).
- **As legendas carregam os passos**: ordenadas, estáticas, uma por momento, posicionadas na junção da divisão para que as duas metades continuem visíveis. Ajuste o tamanho automaticamente conforme a Parte 1.
- Sem locução; só música (veja a nota sobre som orgânico). Ritmo enxuto: tempo morto mata a retenção.

### Formato 3: Reação em Chroma Key · A
**Estrutura:** um vídeo toca em tela cheia; o creator é **recortado do fundo** (chroma key/segmentação) e composto por cima, reagindo ou narrando sobre o conteúdo de baixo. Opcionalmente comece centralizado e depois encolha/arraste para um canto, para que o vídeo de baixo assuma.

```
[ vídeo em tela cheia (por exemplo, uma gravação de tela / outro post) + recorte do creator sobreposto · texto de gancho opcional ]
```

- **Quando:** reagir ao post de um concorrente, a uma tendência, a uma gravação de tela ou ao seu próprio produto: o formato "deixa eu reagir a isso" nativo do TikTok. Parece comentário, que o algoritmo e o público tratam como orgânico.
- **As duas trilhas sonoras podem coexistir** (vídeo de baixo + creator), ao contrário da regra de silenciar por padrão: a voz da reação é o ponto aqui.
- O movimento de arrastar para o canto (o creator começa grande para estabelecer presença e depois encolhe para o conteúdo respirar) é o momento-assinatura.

### Formato 4: Yapper · A
**Estrutura:** um creator fala direto para a câmera, contando uma história pessoal que termina no seu produto. Não precisa de cortes: a história *é* o anúncio. ~20–60 s.

```
[ creator falando para a câmera · linha de gancho primeiro · história pessoal → produto como a resolução ]
```

- **Quando:** você tem o creator *certo* (alguém que parece um nível acima do espectador, empolgado e específico) e uma história *roteirizada* com um arco narrativo real. Difícil de acertar: exige creator + roteiro + cenário funcionando juntos, mas escala em público frio quando pega.
- **Mecânica:** abra com uma opinião forte ou um gancho de história ("quase cancelei esse app três vezes"), não com uma afirmação sobre o produto. Estruture como gancho → história → o produto entrando como a virada, nunca como lista de funcionalidades. Legendas ligadas (estilo da Parte 1); cenário low-fi (carro, caminhada, um único lugar) parece nativo. Energia sem graça mata o formato: a entrega carrega tudo.
- O casting é o gargalo: o formato falha muito mais pelo creator errado do que pelo roteiro errado.

### Formato 5: Investigação Amadora · A
**Estrutura:** um creator "investiga" seu produto, nicho ou uma pergunta em nome do espectador: visitando lugares, comparando opções, testando afirmações. O arco de descoberta é o motor de retenção.

```
[ creator apresenta a pergunta · sai para investigar (filmagem real) · chega ao seu produto como a descoberta ]
```

- **Quando:** seu produto vence na comparação ou resiste ao escrutínio: a investigação conquista a recomendação em vez de afirmá-la. Escala em público frio porque funciona como conteúdo, não como anúncio.
- **Mecânica:** enquadre uma pergunta genuína ("as garantias estendidas de concessionária valem mesmo a pena?"), deixe o creator fazer o trabalho de campo diante da câmera e deixe seu produto surgir como a *conclusão a que a investigação chegou*, não como um espaço de patrocinador. A captação do mundo real (locais, comparações) é a credibilidade.

### Formato 6: Davi e Golias · A
**Estrutura:** posicione a marca como o azarão (Davi) contra uma grande indústria, um incumbente ou um status quo falho (Golias). Storytelling de torcer por você.

```
[ nomeie o Golias (o vilão / norma falha) · a luta da marca contra ele · por que você vence / como você é diferente ]
```

- **Quando:** você tem um antagonista real: um incumbente inchado, uma prática do setor que lesa as pessoas, um padrão da categoria pior que o seu. A história faz o espectador *querer* que você vença.
- **Mecânica:** torne o Golias concreto e as apostas emocionais; a origem da marca ("criamos isso porque X estava quebrado") alimenta o formato. Combina naturalmente com a entrega do fundador. Não fabrique um vilão que não é real: o formato vive ou morre com um antagonista genuíno.

### Formato 7: Autoridade · A
**Estrutura:** um especialista com credenciais (médico, dermatologista, engenheiro, profissional da área) apresenta ou endossa o produto com base na sua expertise.

```
[ especialista na câmera (credenciais claras) · o problema no domínio dele · por que este produto é a resposta certa ]
```

- **Quando:** nichos hipercompetitivos e dependentes de confiança (suplementos, skincare, saúde, qualquer coisa regulada) em que uma credencial persuade como o UGC não consegue. Acrescenta validação e diversidade criativa além do UGC de creators.
- **Mecânica:** o especialista precisa ser real e as afirmações precisam ser verdadeiras e comprovadas: este formato é o que mais se aproxima do risco regulatório. Encaminhe afirmações de saúde/médicas/financeiras para a revisão jurídica; nunca fabrique credenciais nem ponha palavras na boca de um especialista. Segue rigorosamente as regras de Insumos Embasados da skill.

### Formato 8: VSL (Carta de Vendas em Vídeo) · S
**Estrutura:** vídeo de resposta direta de longa duração (60 s a vários minutos) que educa antes de vender: problema → mecanismo → prova → oferta.

```
[ gancho + problema · por que acontece (o mecanismo) · a solução + prova · a oferta + CTA ]
```

- **Quando:** a venda precisa de *educação logo de início*: saúde, bem-estar, fitness, finanças, qualquer coisa em que o comprador precisa entender o mecanismo antes de converter. Um dos poucos formatos que escalam em público frio e ainda carregam muito ensino, daí o nível S.
- **Mecânica:** o ofício está no roteiro: um gancho de problema enxuto, um mecanismo crível, prova empilhada e uma oferta clara. A retenção é construída momento a momento (loops abertos, viradas no meio do roteiro que acrescentam um fato novo). Legendas do início ao fim; uma pessoa real ou locução sobre B-roll, ambos funcionam. É antes de tudo uma disciplina de escrita: invista no roteiro.

### Formato 9: Comentário em Chroma Key · A
**Estrutura:** o creator fala *sobre* imagens em tela cheia (screenshots, imagens de produto, gráficos, a página de um concorrente), combinando uma opinião educativa com o visual a que ela se refere. (Diferente da reação do Formato 3: aqui é uma sobreposição de *ensino*, não uma reação a um post.)

```
[ recorte do creator + imagens de referência em tela cheia atrás dele · narração educativa sincronizada com o que está na tela ]
```

- **Quando:** vestuário e tudo que tenha ângulo educativo em que *mostrar a coisa enquanto a explica* vence falar sozinho. Parece comentário/ensino, que a entrega trata como orgânico.
- **Mecânica:** troque as imagens de fundo para acompanhar cada momento da narração (o visual deve sempre ilustrar o ponto atual). A voz do creator carrega; mantenha a opinião genuinamente útil, não um pitch disfarçado.

### Formato 10: Conversa · B
**Estrutura:** duas pessoas numa troca real (entrevista, diálogo, vai e volta) em que o produto surge naturalmente na conversa.

```
[ duas pessoas conversando · uma troca real de pergunta/resposta · o produto entra como parte do diálogo ]
```

- **Quando:** você consegue encenar uma dinâmica de duas pessoas com aparência genuína e o produto cabe num momento conversacional natural. Elenco de apoio sólido; converte mais do que escala em público frio.
- **Mecânica:** difícil de executar: a química e a naturalidade são tudo; um diálogo com cara de roteiro mata o formato. Funciona melhor quando a troca traz uma objeção real e a responde no fluxo.

### Formato 11: Dueto / Reação · C (exige direitos)
**Estrutura:** reaja, faça dueto ou stitch com o vídeo de outro creator: seu comentário ao lado do clipe dele ou depois dele.

```
[ clipe do creator original · sua reação / dueto / stitch respondendo a ele ]
```

- **Quando:** há um post específico que vale a pena responder e que conquista bolsões inéditos de público. Situacional.
- **Mecânica:** **você precisa de direitos** do creator original para usar a filmagem dele num anúncio pago: esse é o portão operacional, não o criativo. Sem direitos liberados, não rode como anúncio.

### Formato 12: ASMR · C
**Estrutura:** vídeo sensorial, guiado pelo som (toques, unboxing, aplicação, textura) com o produto como o objeto sensorial.

```
[ ação sensorial em close · produto em destaque · o áudio ASMR carrega (sem locução) ]
```

- **Quando:** produtos de pet, beleza, comida ou táteis em que a experiência sensorial *é* o apelo. Situacional e exige o creator nativo de ASMR certo.
- **Mecânica:** quebra a regra de silenciar por padrão: o áudio é o ponto; capte-o limpo. Exige um talento que realmente grave ASMR; um creator generalista não consegue fingir o ofício sensorial.

### Formato 13: Entrevista de Rua · C ("muitas vezes é melhor simular")
**Estrutura:** perguntas a pessoas na rua (reais ou recriadas) captando reações espontâneas ao seu produto ou a uma pergunta da categoria.

```
[ montagem na rua · pergunta aos passantes · respostas espontâneas → seu ângulo ]
```

- **Quando:** você quer a credibilidade da reação pública sem roteiro. Situacional e operacionalmente pesado de captar com honestidade.
- **Mecânica:** a captação honesta é dolorosa (autorizações, tomadas perdidas, clima, sorte), então este formato é **muitas vezes melhor encenado/recriado** com a mesma linguagem visual: a versão recriada é mais rápida, controlável e parece igual. Se encenar, mantenha as afirmações reais (os Insumos Embasados continuam valendo).

### Estruturas de Vlog do Fundador / Orgânico

Para **anúncios em vídeo liderados pelo fundador** e conteúdo de marca nativo do orgânico, quatro estruturas narrativas (Oren John) dão ao fundador algo para *dizer*, e um sistema de gravação + edição torna a produção rápida. Elas não são um nível à parte: são o arco de história *dentro* de um Yapper, de uma Investigação ou de um vlog. O conteúdo do fundador costuma ser o *primeiro* destaque de performance de uma marca: contar a história de *por que* você criou a marca conecta automaticamente com compradores que têm o mesmo problema.

**As quatro estruturas (escolha o arco, depois grave para ele):**
- **Jornada do herói**: passe tudo o que está acontecendo no negócio por: problema → história de fundo → tentativa → fracasso → epifania → virada → cliffhanger. O reenquadramento importa mais do que os eventos. Permite postar *menos*: um ótimo vlog-história por semana pode vencer o conteúdo diário, porque as pessoas acompanham a jornada. (Para este arco especificamente, tudo bem passar a situação bruta por um LLM *apenas para o esboço*: alimente com o contexto da marca/persona, peça um esboço de jornada do herói de 60–90 s, e depois escreva as palavras você mesmo.)
- **Matemática**: dinheiro como alavanca: uma decomposição de custos ou um desafio de orçamento fixo ("Gastei R$ 1.000 em anúncios na Meta. Veja a conta."). *Inesperadamente barato* supera caro; a pergunta de acessibilidade gera curiosidade intrínseca. Não use luxo como gancho: não escala e parece ostentação.
- **Objeto brilhante**: ancore em algo visualmente inédito que o espectador nunca viu e a que você tem *acesso* (sua fábrica, uma máquina, um processo artesanal, uma feira). Nunca dinheiro/luxo como objeto brilhante.
- **Guia de nicho com expertise**: narre o mundo real pela sua lente profissional ("o que eu evitaria como designer de interiores", filmado na loja). Um ponto de vista de *aprendiz* também funciona: só seja honesto sobre qual dos dois você é. Sair para o mundo é o atalho enquanto todo mundo fala sem parar dentro do carro.

**O sistema de três capturas de gravação** (deixa qualquer um dos acima rápido):
- Filme cada momento **de três formas: close / médio / aberto (0,5x)** para maximizar o material aproveitável de qualquer momento.
- **Apenas clipes de 2–3 segundos**: muitos clipes pequenos, nunca tomadas longas e perambulantes (montagem fácil na timeline).
- **Regra de movimento:** se o sujeito está se movendo, segure o celular parado; se nada se move, acrescente uma aproximação lenta ou um deslizamento lateral.
- Faça a atividade primeiro e depois percorra tudo de novo no final (~5 min) captando três ângulos de 10–12 coisas: menos interrupção.
- Uma pasta no celular por saída; **favorite o seu melhor "plano de gancho"** para que a abertura já esteja escolhida. Tenha **≥5 planos de você mesmo**: você é o fio condutor.

**A fórmula de corte de 0,5–1 s** (a edição): cada plano dura **0,5–1 segundo**: uma locução de 45 segundos vira ~45 planos de um segundo. Grave primeiro a locução/trilha de fala, coloque os clipes por baixo, reordene, apare. Edite no CapCut ou no app Edits do Instagram: não recorra ao Premiere/DaVinci. Essa cadência de cortes é a prima em velocidade de vlog do corte seco do Formato 1 e é o que faz as filmagens parecerem enérgicas, e não lentas.

---

*A especificação de vídeo vertical (faixa de zona segura, receita de legenda, ajuste automático de tamanho, áudio orgânico vs. embutido) e os três primeiros formatos de creator são destilados do `reelclaw-templates` de Daniel Hangan (construído sobre o HyperFrames da HeyGen; TikTok Sans redistribuída sob a SIL OFL 1.1): padrões creditados, nenhum código incorporado. A biblioteca de formatos em níveis (Yapper, Investigação, Davi e Golias, Autoridade, VSL e a lógica de níveis) é adaptada da tier list de tipos de criativos da Meta de Dara Denney; as estruturas de vlog do fundador/orgânico, o sistema de três capturas de gravação e a fórmula de corte de 0,5–1 s são adaptados dos playbooks de vlog + yapping de Oren John: fontes creditadas, expressas de forma original. Os números de zona segura são um pior caso multiplataforma; reverifique com a interface atual dos apps. Para escolhas de framework/ferramentas para de fato renderizar esses vídeos, veja a skill `video`.*
