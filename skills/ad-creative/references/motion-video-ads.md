# Anúncios em Vídeo no Estilo Motion (Faceless, Totalmente Gerados)

> Formato popularizado por Borja ([@borjafat](https://x.com/borjafat)) e pela receita aberta de colagem em motion `super-video-maker` da [Bomx](https://github.com/Bomx/super-video-maker-skill); este guia é uma reexpressão original do método, ampliada com uma biblioteca de vários estilos e com lições de produção de quem o construiu e entregou de ponta a ponta.

Produza um anúncio em vídeo ou explicativo faceless de 15–45 s a partir de nada além de um
conceito: um still de pôster estilizado (modelo de imagem) → trazido à vida com movimento
sutil (modelo de imagem para vídeo) → narrado (TTS) → legendas sincronizadas por palavra.
Sem filmagem, sem apresentador, sem editor. O custo por vídeo finalizado é de cerca de
US$ 3–6 em chamadas de API; tempo real de relógio, ~15 minutos.

O formato funciona porque o *still* carrega a ideia (um visual literal, levemente surreal,
por momento) e o *movimento* apenas o faz respirar. Resista à vontade de fazer o vídeo
contar a história: isto é design de pôster animado, não cinema.

## Quando usar

- Anúncios de conceito/explicativos: uma ideia tornada concreta ("seu CRM é uma gaveta de bagunça")
- Vídeo social de topo de funil (9:16 Reels/Shorts/TikTok, 4:5 e 1:1 no feed)
- Híbridos de resposta de marca em que um estilo próprio e distintivo supera o UGC de banco
- NÃO para: anúncios de demo/prova (gravações de tela vencem), formatos de depoimento/UGC,
  qualquer coisa que exija uma imagem real do produto como evidência

## Pipeline (agnóstico de provedor)

1. **Roteiro** de 3–6 momentos, 20–45 s de locução. Uma ideia por momento. Calmo e específico
   vence o exagero. Termine com uma única linha de CTA.
2. **Stills de pôster**: um por momento, usando uma *fórmula de estilo* (abaixo). Gere o
   momento 1, aprove-o e depois passe-o como imagem de referência para todos os momentos
   seguintes, para que o conjunto pareça uma série. Corrija texto de rótulo embaralhado
   regenerando com uma frase mais curta.
3. **Anime** cada still aprovado com um modelo de imagem para vídeo (5–8 s por momento).
   O movimento pertence aos objetos no quadro; a composição não pode mudar.
4. **Locução + legendas**: uma única tomada contínua de TTS, transcreva com marcações de tempo
   por palavra (whisper), corte os momentos nos limites de frase, grave no vídeo grupos de legenda
   de 2–3 palavras.
5. **Montagem**: concatene os momentos cortados nos trechos da locução (segure o último quadro
   para completar), normalize a loudness para `I=-16:TP=-1.5:LRA=11`, exporte na proporção de
   cada posicionamento.

**Opções de provedor** (qualquer combinação funciona; a receita é agnóstica de modelo):

| Etapa | Caminho Gemini com uma chave só | Alternativas |
|---|---|---|
| Stills | Nano Banana Pro (`gemini-3-pro-image`), usado aqui pela tipografia dos rótulos | GPT-Image, Flux, Ideogram |
| Movimento | Veo 3.1 fast de imagem para vídeo (nota: 1080p exige clipes de 8 s) | Seedance via fal.ai, Kling, Runway |
| Locução | Gemini TTS (vozes calmas: Charon/Kore) | ElevenLabs, OpenAI TTS |
| Legendas | tempos de palavra do whisper + gravação com PIL/ASS | CapCut, legendas automáticas das plataformas |

## A biblioteca de estilos

Cinco visuais comprovados. Cada um é uma fórmula de prompt de preencher espaços; mantenha UM estilo por
campanha para que a conta construa uma identidade visual reconhecível. Os cinco animam bem.

### A. Colagem em serigrafia (editorial, energia de documentário "In a Nutshell")
> Pôster de colagem plana em serigrafia, fundo único `<COR>` saturado, granulação sutil de papel jornal. Peça central: um recorte em meio-tom preto e branco de `<SUJEITO FAZENDO O CONCEITO LITERAL>`, tratado como um adesivo de papel com um fino contorno branco de corte, bordas levemente rasgadas e uma sombra projetada suave. Textura de pontos de meio-tom visível, aparência de foto editorial vintage, sujeito em escala de cinza. Recortes de acento: 2–4 formas planas (um sol em círculo creme, um zigue-zague preto, pontos espalhados). Uma etiqueta de papel rasgado perto da parte inferior com as palavras "`<RÓTULO>`" em tipografia de jornal condensada, em negrito e caixa alta. Estética de risografia impressa fosca, paleta limitada. Sem gradientes, sem brilho, sem 3D, sem fotorrealismo, sem texto extra.

### B. Explicativo vetorial chapado (limpo, tech, infinitamente adaptável à marca)
> Ilustração explicativa vetorial chapada no estilo de um canal de ciência animado premium: um `<SUJEITO>` simpático e simplificado, formas chapadas e ousadas com bordas arredondadas e limpas, fundo sólido na `<COR DA MARCA>`, paleta limitada de `<2-3 ACENTOS>`, acentos geométricos chapados, sombras longas suaves, design 2D completamente chapado. Um banner retangular limpo perto da parte inferior diz "`<RÓTULO>`" em sans serif geométrica em negrito e caixa alta. Sem contornos, sem 3D, sem fotorrealismo, sem textura, sem texto extra.

### C. Diorama de papel (caloroso, tátil, artesanal premium)
> Diorama em camadas de papel: `<SUJEITO>`, cada elemento recortado à mão em papel colorido com espessura de papel visível e sombras projetadas reais entre as camadas, fundo de papel `<COR>` com acentos de papel recortado, sensação artesanal e tátil, com cortes de tesoura levemente imperfeitos. Um banner de papel recortado perto da parte inferior diz "`<RÓTULO>`" em letras grossas de papel recortado. Iluminação suave de estúdio sobre as camadas de papel. Sem gradientes digitais, sem humanos fotorrealistas, sem texto extra.

### D. Quadrinho pop-art (alto, que para o scroll, bom para promoções)
> Quadro de quadrinhos pop-art vintage: `<SUJEITO>`, contornos pretos de nanquim ousados, sombreamento com pontos Ben-Day, cores de processo chapadas (`<PALETA>`), acentos de explosão de quadrinhos, borda grossa de quadro, textura de papel jornal envelhecido. Uma caixa de legenda de quadrinhos perto da parte inferior diz "`<RÓTULO>`" em letras de quadrinhos em negrito. Estética de quadrinho impresso dos anos 1960, leve desalinhamento de tinta. Sem 3D, sem fotorrealismo, sem gradientes, sem texto extra.

### E. Claymation (charmoso, grande quebra de padrão)
> Cena de claymation em stop-motion: um `<SUJEITO>` charmoso de massa de modelar feito à mão, impressões digitais e textura de argila visíveis, cenário e chão de argila `<COR>`, adereços de argila robustos, iluminação suave e quente de estúdio como em um set de filme de stop-motion, baixa profundidade de campo. Uma pequena placa de argila perto da parte inferior diz "`<RÓTULO>`" em letras de argila moldadas à mão. Sensação de miniatura artesanal. Sem ilustração 2D, sem humanos fotorrealistas, sem texto extra.

## Estilos flexíveis à marca (guiados por tokens)

Os cinco visuais acima têm *personalidade*: impõem a própria paleta. Esta segunda
camada é *marca em primeiro lugar*: cada estilo é definido por *slots*, de modo que os tokens de
qualquer empresa se encaixam e o resultado parece o design system da própria marca.

**O contrato de slots da marca.** Antes de gerar, resolva estes itens a partir das
diretrizes da marca (ou de `.agents/product-marketing.md`):

- `FIELD`: o fundo neutro (branco/off-white da marca, ou o escuro da marca)
- `INK`: a cor do traço/tipografia (cinza/grafite da marca, quase preto)
- `ACCENT`: UMA cor ou gradiente da marca, usada com parcimônia (um filete, um feixe, um quadrado)
- `TYPE FEEL`: a voz tipográfica da marca ("grotesca moderna e limpa", "sans geométrica", "legendas em mono")
- Quaisquer restrições específicas da marca (por exemplo, "gradientes apenas em bordas, nunca em preenchimentos")

Mantenha o acento realmente escasso: um elemento por quadro. A escassez é o que faz
esses estilos parecerem desenhados em vez de gerados.

### F. Monolinha editorial (o mais universalmente adaptável à marca)
> Pôster de ilustração editorial minimalista em monolinha: `<SUJEITO>`, desenhado inteiramente em linhas finas e elegantes de espessura única na cor `<INK>` sobre um fundo `<FIELD>` limpo, no estilo de uma ilustração de blog de uma empresa de tecnologia premium. Composição esparsa com bastante espaço em branco, alguns pequenos detalhes de acento em monolinha e UM elemento `<ACCENT>` contido: `<um fino sublinhado de acento em varredura / um pequeno arco de acento>`. Uma pequena legenda perto da parte inferior diz "`<RÓTULO>`" em `<TYPE FEEL>`, `<INK>`, caixa alta com espaçamento entre letras, com um fino sublinhado `<ACCENT>`. Preciso, técnico, refinado. Sem preenchimentos exceto o acento único, sem gradientes, sem 3D, sem fotorrealismo, sem textura, sem texto extra.

### G. Tipográfico suíço (a tipografia É o visual: qualquer marca com uma fonte e uma cor)
> Pôster no Estilo Tipográfico Internacional Suíço: as palavras "`<RÓTULO>`" compostas em tamanho enorme em `<TYPE FEEL>` em negrito, `<INK>` sobre um fundo `<FIELD>`, preenchendo os dois terços superiores com entrelinha apertada e bordas cortadas. Um pequeno recorte fotográfico em preto e branco de `<SUJEITO>` fica sobre uma fina grade de linha de base no terço inferior, alinhado a uma grade assimétrica com uma fina linha de filete `<ACCENT>` e um pequeno quadrado `<ACCENT>` como únicas cores. Linhas de grade tênues visíveis, margens precisas, composição matemática. Chapado, impresso, fosco. Sem gradientes, sem 3D, sem decoração, sem texto extra além do rótulo e de uma pequena linha de legenda com espaçamento entre letras.

### H. Wireglow (keynote escuro: marcas de dev-tool / dark mode)
> Pôster minimalista escuro de keynote de tecnologia: `<SUJEITO>` renderizado como um elegante desenho de linhas de wireframe fino em cinza-claro sobre um fundo `<FIELD>` quase preto com granulação sutil de filme. Do `<objeto focal>` emana um feixe suave e estreito de luz em gradiente `<ACCENT>` brilhante, a única cor, esfumaçado e atmosférico. Tênues círculos geométricos concêntricos de guia. Uma legenda perto da parte inferior diz "`<RÓTULO>`" em `<TYPE FEEL>`, cinza-claro, caixa alta com espaçamento entre letras, com um filete fino em gradiente logo abaixo. Contido, premium, técnico. Sem fotorrealismo, sem aparência de render 3D, sem elementos carregados, sem texto extra.

### I. Serigrafia duotone (marcas de foto: impacto editorial a partir de dois tokens)
> Pôster fotográfico em serigrafia duotone ousada: uma fotografia dramática de `<SUJEITO>`, reproduzida como serigrafia de duas cores (`<INK>` para as sombras e `<ACCENT>` para as altas-luzes) sobre um fundo de papel off-white `<FIELD>` com granulação de meio-tom grossa visível e leve desalinhamento de tinta. Composição diagonal forte, a figura grande e cortada. Uma larga barra sólida `<INK>` perto da parte inferior traz as palavras "`<RÓTULO>`" vazadas em `<TYPE FEEL>` condensada, em negrito e caixa alta, com um pequeno marcador quadrado `<ACCENT>`. Energia de pôster editorial, sensação de impressão fosca. Sem gradientes além do duotone, sem 3D, sem texto extra.

**Notas de movimento para esta camada**: F/G animam como movimentos de desenho (as linhas se estendem,
a varredura do acento se desenha sozinha, a tipografia se acomoda por alguns pixels); H anima como pulso do feixe + sensação de
rotação lenta do wireframe; I como cintilar de granulação + empurrão lento. As mesmas regras rígidas valem: o movimento
pertence aos elementos existentes, a composição nunca muda.

## Fórmula do prompt de movimento

> Movimento sutil e vivo em estilo `<estilo>` apenas dos elementos existentes. `<UM movimento literal ligado ao conceito: a pilha infla / a seta sobe devagar / o megafone treme a cada grito>`. `<Movimento ambiente secundário: os acentos derivam, leve aproximação>`. Cada elemento que está visível agora é a única coisa que aparecerá; a composição permanece exatamente como está. Tudo permanece `<descritor do estilo: uma colagem chapada impressa / vetor 2D chapado / papel recortado / quadrinho impresso / argila feita à mão>`. Sem chicoteada de câmera, sem troca de cena, sem morphing, sem texto adicionado.

## Armadilhas aprendidas na prática

- **Os modelos de vídeo adoram acrescentar "mãos de artesão" fotorrealistas** entrando no quadro, sobretudo
  em movimentos de apertar/manusear, e *prompts negativos pioram* ("sem mãos" é uma
  armadilha de atenção). Nunca mencione mãos; descreva o movimento como pertencente aos objetos
  e inclua "a composição permanece exatamente como está".
- **Sempre faça o QC dos 2 últimos segundos de cada clipe**: é onde aparecem objetos intrusos e deriva de
  estilo. Corte antes deles ou regenere; nunca publique um quadro "realificado".
- **Um movimento dominante por momento.** Dois movimentos parecem caos na velocidade do feed.
- **TTS e whisper divergem em palavras de som parecido** ("laws" → "loss"). Confira a transcrição
  com o roteiro antes de gravar as legendas; prefira uma formulação de CTA sem ambiguidade fonética.
- **Mantenha as legendas longe da faixa do rótulo** (legendas a ~60% da altura, rótulo a ~80%).
  Limite os grupos de legenda para que dois nunca se sobreponham; reduza para caber nos grupos longos.
- **Específico de anúncio**: coloque a marca/rótulo no próprio pôster (sobrevive ao autoplay
  sem som), antecipe o conceito no momento 1 (o gancho de 3 segundos é o pôster) e
  exporte 9:16 + 4:5 + 1:1 a partir dos mesmos momentos regenerando os stills por proporção
  em vez de cortar.

## Compliance

Personagens totalmente sintéticos: sem problemas de divulgação de imagem/UGC, mas confira os
requisitos de divulgação de conteúdo de IA das plataformas (Meta e TikTok rotulam mídia gerada por IA).
Não fabrique estatísticas ou depoimentos na locução; embase cada afirmação.
