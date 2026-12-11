# Anúncios em Vídeo de Revelação Nativa do iOS (iMessage, ChatGPT, Apple Notes, AirDrop)

Uma família de formatos de vídeo 9:16 nativos de redes sociais que recriam em tempo real uma superfície familiar do iOS e deixam a marca emergir dentro dela. O carro-chefe é a **revelação por chat do iMessage**: alguém envia um print de um resultado ou produto, um amigo reage e pergunta o que é, e a conversa revela a marca, geralmente com um código promocional. Os balões de mensagem aparecem ao longo de ~15–22 segundos, com sons autênticos de envio/recebimento, e depois um end card estático da marca entrega o CTA. A mesma arquitetura sustenta as **revelações de ChatGPT**, as **revelações de Apple Notes** e as **revelações de AirDrop**, abordadas em [Outras Superfícies de Revelação Nativas do iOS](#outras-superfícies-de-revelação-nativas-do-ios) mais abaixo.

O formato funciona porque toma emprestada a interface mais lida do planeta. Uma conversa de chat é uma dramatização familiar e de alta atenção: espelha como as recomendações acontecem de verdade, então o espectador se inclina para olhar em vez de rolar adiante. O CTA chega de forma conversacional ("usa o código FREEPACK") e não como venda agressiva, o que evita que o reflexo de pular o anúncio dispare antes de o pitch ter sido entregue. Rode-o apenas como um posicionamento pago claramente identificado (a etiqueta "Patrocinado" da Meta faz o trabalho de divulgação); nunca o distribua organicamente como se fosse uma conversa real vazada.

Crédito: esta referência destila o formato popularizado por Shiv Sakhuja e pelo time da Gooseworks ([@shivsakhuja](https://x.com/shivsakhuja), [gooseworks-ai/gooseworks-ads-skills](https://github.com/gooseworks-ai/gooseworks-ads-skills)), que relatam um desempenho forte do formato na Meta.

---

## Quando Usar Este Formato

**Boa opção:**
- Anúncios de reação/descoberta em que a piada final é a curiosidade de quem recebe ("peraí, que app é esse?")
- Ofertas com código promocional: a entrega conversacional parece muito menos anúncio do que um código numa tela de slate
- Produtos com um resultado que dá para printar: um número, um painel, um recibo, um antes/depois
- Ângulos em estilo UGC quando você não tem creators de UGC à mão

**Opção ruim:**
- Compras B2B ponderadas, em que uma troca casual de mensagens prejudica a credibilidade
- Produtos sem nada visual ou numérico para printar (conserte primeiro o gancho, não o formato)
- Marcas cuja revisão de compliance não consegue aprovar conversas dramatizadas (setores regulados: confira antes)

**Adequação às plataformas:** Feito para posicionamentos de Reels/Stories da Meta (9:16, 1080×1920), com uma variação de corte central 1:1 para o feed. Funciona no TikTok e no YouTube Shorts com o mesmo arquivo master.

---

## Compliance e Embasamento

Isto é uma **dramatização**: uma conversa roteirizada, não uma real. É um recurso publicitário padrão e legítimo, mas duas regras o mantêm honesto e do lado certo da orientação da FTC:

1. **Toda afirmação na conversa precisa ser verdadeira sobre o produto.** O tempo de corrida, a conta da economia, o "5 minutos por dia": embase cada um em um resultado real de cliente, uma avaliação ou um fato verificável do produto, exatamente como as regras de Insumos Embasados do SKILL.md exigem. A conversa é fictícia; os fatos dentro dela não podem ser.
2. **Não apresente a conversa como um depoimento real.** Sem nomes de clientes reais, sem enquadramento do tipo "esta é uma mensagem de verdade de um cliente", sem endossos fabricados. O formato persuade pelo reconhecimento, não fingindo ser uma gravação encontrada.

Se uma afirmação precisa de um aviso legal na sua landing page, ela precisa de um neste anúncio também.

---

## Ângulos de Conceito

A maioria dos anúncios de iMessage se encaixa em um de seis ângulos. Escolha o ângulo antes de escrever qualquer copy: o modo de falha mais comum ("o roteiro está bom, mas o anúncio parece estranho") é um descompasso de ângulo, não falas ruins. Os ganchos mais fortes compartilham uma de três características: um número específico, um pequeno ato de autoconfiança ou uma mecânica de produto fisicamente inédita.

| Ângulo | O anexo do gancho | A revelação |
|---|---|---|
| **Resultado como print** | Um número que se exibe sozinho: tempo de corrida, resumo de app, estatística de painel | "X minutos por dia. só isso." |
| **Exibir a estrutura** | Uma foto do seu espaço: academia num apartamento minúsculo, canto do kit de corrida, setup da mesa | "esse é o setup inteiro" |
| **Momento do cancelamento** | Um comprovante de confirmação: e-mail de cancelamento da academia, página de "assinatura cancelada" | "R$ X/mês → R$ Y/mês. faz a conta" |
| **Funcionalidade como piada final** | Um clipe curto da mecânica do produto em movimento | A mecânica *é* a marca |
| **Amigo pergunta ao amigo (inverso)** | O *colega* abre com o uau: "como você tá fazendo isso 😭" | *Você* responde com a marca |
| **Recibo como gancho** | Um documento financeiro banal: extrato, recibo da App Store | Um pequeno ato de autoconfiança |

---

## Anatomia do Anúncio

```
0:00  O anexo do gancho aparece (o print sobre o qual o chat inteiro gira)
      ↓ reações curtas, com 250–450 ms de intervalo ("mano, não acredito" / "peraí, é real?")
0:06  A pergunta: "que app é esse??"
      ↓ indicador de digitação … depois a resposta com o nome da marca
0:12  O pitch, em voz de mensagem de texto: um ou dois balões no máximo
0:15  O código: "usa FREEPACK, o primeiro pacote é grátis" (o código aparece com sublinhado de link)
0:17  Um instante de silêncio, depois o fechamento: "fechou" / "ok, baixando"
0:18  Crossfade de 300 ms → end card estático da marca: logo, código, tagline (~3 s)
```

**Regras de roteiro:**

- **8–14 balões no total.** Menos parece raso; mais perde o espectador que está só rolando.
- **Escreva em voz real de mensagem de texto.** Minúsculas, fragmentos, no máximo um emoji por mensagem, sem adjetivos de marketing. Leia em voz alta como dois amigos: todo balão que soar como copy de anúncio é cortado.
- **A marca aparece uma vez, tarde.** A conversa é sobre o *resultado* até alguém perguntar. Citar a marca no segundo balão mata a revelação.
- **O ritmo tem cadência, não é um metrônomo.** Reações de uma palavra disparam com 250–450 ms de intervalo; respostas em frase ganham 600–900 ms de respiro depois; deixe ~600 ms de silêncio antes da reação final para que ela pouse.
- **Indicadores de digitação vão antes de respostas do colega em extensão de frase**, opcionais antes de reações curtas. O aparecimento do indicador é silencioso (veja as regras de SFX abaixo).
- **O código promocional vai dentro de um balão**, com o sublinhado de detecção de link do iOS, *e* no end card. Entrega conversacional primeiro, reforço depois.

---

## Rotas de Produção

Duas formas de produzir, em ordem de controle:

### Rota 1: Pipeline por código (controle total)

A arquitetura que produz um resultado convincente: renderize o chat em HTML/CSS imitando a interface do iMessage, conduza a animação com um script de timeline, grave de forma headless com o Playwright e monte o áudio + o end card com o ffmpeg.

1. **Roteiro como dado.** Guarde a conversa em JSON: participantes (nome do colega, iniciais, cor do avatar), mensagens em ordem (`from`, `text`, caminhos de anexos, flags de indicador de digitação), tema, cabeçalho. O roteiro pode ser revisado e rerrenderizado sem mexer em código.
2. **Renderize a interface do chat em HTML/CSS.** O tema escuro é o que parece mais nativo. Duas variantes: chat em tela cheia, ou o chat dentro de uma moldura de iPhone (barra de status + Dynamic Island) sobre uma foto de fundo relevante para a marca; a variante com moldura parece mais nativa no feed e é o melhor padrão.
3. **Anime com uma timeline e grave em UMA sessão contínua.** Todos os balões existem no DOM, mas ocultos (`display: none`, e não `opacity: 0`, ou a conversa pré-aloca espaço e nunca "cresce"). Um script condutor percorre um array de timeline revelando cada balão, acionando o compositor e rolando automaticamente. Nunca grave cena por cena e concatene: cada recarregamento de página causa um microflicker visível.
4. **Digite no compositor para cada balão enviado.** O texto digitado deve ser exatamente igual ao texto enviado (uma divergência parece falsa na segunda vez que se assiste). Ritmo de ~12–15 caracteres/segundo com variação aleatória de ±30% por caractere, para parecer polegares e não um script.
5. **Grave na resolução nativa de saída.** Defina o `viewport` do Playwright *e* o `recordVideo.size` como 1080×1920: se você omitir o `recordVideo.size`, o Playwright grava um vídeo reduzido por padrão. Gravar pequeno e ampliar entrega texto dos balões mole e borrado.
6. **Sobreponha o áudio com o ffmpeg.** Cues de SFX calculados de forma determinística a partir da mesma timeline que conduziu a gravação, para que os sons caiam exatamente nos aparecimentos dos balões.
7. **Costure: chat → crossfade de 300 ms → end card estático.** O `xfade` do ffmpeg exige que as duas entradas coincidam em resolução, formato de pixel e taxa de quadros: renderize o end card em um MP4 de quadro fixo com as mesmas specs da gravação do chat antes de fazer o fade. Exporte o master 9:16 mais um corte central 1:1.

### Rota 2: Vídeo por código (escala com template)

Quando uma estrutura de roteiro vencedora surgir, reconstrua-a como uma composição Remotion ou Hyperframes (veja [generative-tools.md](generative-tools.md)) com o JSON da conversa como props. Assim, variações (novos ganchos, novos códigos, novas personas) são mudanças de dados, não reproduções. É a jogada certa na fase "estamos testando 10 variantes de roteiro por semana", não para o primeiro anúncio.

---

## Regras de Acabamento (os detalhes que vendem a ilusão)

São a diferença entre "parece um chat de verdade" e "parece um mockup":

- **Os sons reais de envio/recebimento, nunca sons de notificação genéricos.** A sensação do iMessage é em grande parte o áudio. O BigSoundBank hospeda gravações dos sons de mensagem da Apple sob CC0: o whoosh de envio (`bigsoundbank.com/UPLOAD/mp3/1313.mp3`, ~0,5 s) e o tritone de recebimento (`bigsoundbank.com/UPLOAD/mp3/1111.mp3`; corte para ~1,4 s com fade de 400 ms). Normalize alto (≈ -9 LUFS) para que cortem a música. Note que as gravações serem CC0 não significa que a Apple tenha licenciado suas marcas sonoras ou o trade dress da interface: isso é prática padrão no formato, mas marcas reguladas e times jurídicos avessos a risco devem revisar a imitação do iMessage como um todo; uma skin genérica de app de chat (balões neutros, sons que não sejam da Apple) é a alternativa que preserva a mecânica.
- **Sem som no indicador de digitação.** O iOS é silencioso quando alguém começa a digitar. Toque o som de recebimento apenas quando o balão de fato substituir os pontinhos. Este é o deslize mais comum.
- **Trilha: instrumental lofi/hip-hop baixinho.** ~30% de volume, filtro passa-altas em torno de 60 Hz para abrir espaço para os SFX, fade out de ~1,5 s antes da revelação do código para que o CTA caia num relativo silêncio.
- **End card estático: sem zoom, sem deriva Ken Burns.** O slate da marca precisa pousar com firmeza; um end card à deriva parece enchimento.
- **SVG do logo real da marca no end card, nunca texto estilizado em CSS.** Wordmarks aproximados com fontes parecem amadores mesmo quando chegam perto. Pegue o SVG oficial no press kit da marca, na Wikimedia ou em brandfetch.com.
- **Prints do gancho: imite a interface do app real, não a gere com IA.** Interfaces de app geradas por IA saem com a moldura embaralhada e parecem lixo. Monte uma pequena página HTML copiando as cores da marca, a tipografia e as convenções de layout do app real (a faixa laranja do Strava, o carimbo de data "Público · há 2 h") e tire o print. Reserve a geração de imagem por IA para ganchos *fotográficos*: uma foto de praia, uma imagem lifestyle, o fundo da variante com moldura.
- **Pegadinha de mixagem de áudio:** o `amix` do ffmpeg divide o volume pelo número de entradas por padrão: passe `normalize=0` ou a mixagem inteira sai misteriosamente baixa. Depois passe a mixagem por um limiter com o teto logo abaixo da escala máxima (por exemplo, `alimiter=limit=0.95`, ≈ -0,4 dB) para ficar alta sem distorcer.

---

## Checklist de Qualidade

Antes de publicar:

- [ ] Toda afirmação factual na conversa tem rastreabilidade até uma avaliação, resultado ou fato de produto real (Insumos Embasados)
- [ ] O roteiro soa como voz real de mensagem de texto quando lido em voz alta, sem adjetivos de marketing nos balões
- [ ] O nome da marca aparece só depois que o colega pergunta
- [ ] Nenhum som em qualquer indicador de digitação; o SFX de recebimento dispara quando o balão de texto aparece
- [ ] Os SFX caem exatamente nos aparecimentos dos balões (confira por amostragem o primeiro e o último)
- [ ] Todo balão enviado teve a digitação completa no compositor; o texto digitado é igual ao enviado
- [ ] Nenhum microflicker em lugar algum do chat: o único corte é chat → end card (crossfade de 300 ms)
- [ ] O código promocional tem sublinhado de link no balão e é repetido no end card
- [ ] O end card é estático, com o SVG do logo real
- [ ] O master é nativo 1080×1920; a variante 1:1 é um corte, não um esmagamento
- [ ] O balão final ganha ~600–800 ms de respiro antes do crossfade
- [ ] O áudio é limitado logo abaixo da escala máxima (sem distorção); a música nunca briga com os SFX

---

## Iterando o Formato

Trate a conversa como a variável e o pipeline como fixo. Teste nesta ordem: o gancho primeiro, o resto depois:

1. **Anexo do gancho**: o print é a thumbnail e os 2 primeiros segundos; ele decide o scroll-stop
2. **Ângulo**: exibir resultado vs. cancelamento vs. inverso muda com quem o espectador se identifica
3. **Formulação da revelação do código**: "o primeiro pacote é grátis com FREEPACK" vs. "FREEPACK te dá um grátis"
4. **Persona do colega**: nome, avatar e estilo de digitação mudam o público percebido
5. **Duração**: teste um corte de 12 balões e um de 8 do mesmo roteiro

A mesma arquitetura se estende a outras superfícies também (WhatsApp, Slack, uma caixa de busca): mesma gravação conduzida por timeline, outra casca de interface.

---

## Outras Superfícies de Revelação Nativas do iOS

Tudo o que foi dito acima sobre produção (mockup da interface → gravação contínua conduzida por timeline → cues de SFX determinísticos → end card estático), embasamento e divulgação vale sem alterações. O que muda por superfície é a *mecânica de persuasão* e um punhado de detalhes de acabamento.

| Superfície | Mecânica de persuasão | Recorra a ela quando |
|---|---|---|
| **iMessage** | A recomendação de um amigo: prova social por meio do diálogo | O produto é descoberto por resultados que as pessoas compartilham ("que app é esse?") |
| **ChatGPT** | Uma resposta com autoridade à pergunta do próprio espectador | O problema tem formato de pergunta: algo que as pessoas digitariam literalmente no ChatGPT |
| **Apple Notes** | Uma confissão privada tornada pública: primeira pessoa, sem diálogo | O ângulo é transformação ou descoberta ("coisas que ninguém me contou sobre os 45") |
| **AirDrop** | Um compartilhamento espontâneo de alguém próximo: "alguém por perto achou que valia te mandar isso *agora*", com uma decisão aceitar/recusar embutida | O produto é algo que as pessoas passam umas às outras (uma oferta, um link, uma descoberta, um arquivo) e o toque em aceitar pode *ser* a revelação |

O sinal mais forte para escolher: qual dessas superfícies já ocupa o dia do seu público. Produtos de recomendação pedem iMessage; problemas de busca por conselho pedem ChatGPT; histórias de identidade/transformação pedem Notes; e tudo que as pessoas passam espontaneamente umas às outras pede AirDrop.

### Revelação de ChatGPT

O espectador se identifica com quem *pergunta*. A pergunta digitada é o gancho e deve ser a pergunta literal do cliente-alvo, com a formulação desajeitada e tudo ("por que minha barriga ficou tão inchada de repente aos 47?"). A resposta em streaming nomeia o mecanismo real do problema e depois a categoria da solução; a marca entra na recomendação da resposta ou em um follow-up digitado ("qual é o melhor?").

**Detalhes de acabamento:**
- **Faça o streaming da resposta em blocos de palavras**, não caractere por caractere (isso é digitação, não geração) nem em parágrafos inteiros de uma vez. Um tique sutil por baixo do streaming e uma parada limpa quando a resposta termina; nenhum tritone do iMessage em lugar algum.
- **Digite a pergunta como polegares, faça o streaming da resposta como um modelo.** Dois ritmos distintos: o contraste é o que parece "ChatGPT de verdade".
- **Mantenha a resposta escaneável:** parágrafos curtos, uma expressão em negrito ou uma lista curta, exatamente como o ChatGPT de fato formata. Um paredão de texto quebra a ilusão e perde o espectador.
- A interface da OpenAI é o trade dress dela: mesma postura de revisão jurídica da nota sobre a imitação da interface da Apple acima, com uma skin genérica de "assistente de IA" como alternativa.

**Compliance: mais rígido aqui do que em qualquer outro ponto desta família.** A "resposta" é a sua copy de anúncio vestindo jaleco: uma fantasia de autoridade. Toda afirmação nela precisa da mesma comprovação de uma afirmação feita na sua própria voz, e a autoridade emprestada do formato eleva a exigência, não a reduz. Não coloque conselho de saúde, médico ou financeiro numa resposta de IA fabricada sem revisão jurídica: essa é a versão de maior risco deste formato. E nunca apresente a troca como uma saída real e espontânea do ChatGPT endossando seu produto; é uma dramatização, como a conversa de iMessage.

### Revelação de Apple Notes

Um gênero diferente dos formatos de chat: **confissão, não conversa.** O espectador vê alguém digitar uma nota privada (uma lista de descobertas, uma entrada "coisas que eu queria ter sabido") com o teclado visível. O título da nota é o gancho e faz o trabalho que o slide 1 faz num carrossel ("Coisas que ninguém me contou sobre os 45."). O produto aparece como um item da lista, nomeado do jeito que uma pessoa realmente escreveria para si mesma, e não do jeito que uma marca escreveria.

**Detalhes de acabamento:**
- **O áudio são apenas toques de teclado.** Sem SFX de chat, sem tons de recebimento: uma nota não tem outra parte. Uma trilha baixinha por baixo ainda funciona.
- **Digite no ritmo real de polegares, com variação**, como na regra do compositor do iMessage. Um erro de digitação com correção parece humano; vários parecem encenação.
- **Acerte a interface do Notes:** título maior que o corpo, a barra de formatação acima do teclado, detalhes em amarelo iOS. Mesma abordagem de imitação em HTML (e a mesma nota de revisão do trade dress da Apple e a alternativa de app de notas genérico) de todo o resto aqui.
- **Ajuste a nota ao quadro.** Escreva curto o bastante para a nota inteira caber sem rolar, ou role uma vez, de propósito, mais para o fim.
- **Primeira pessoa, ou não funciona.** No momento em que a nota soa como copy de anúncio ("[Marca] mudou tudo!"), a intimidade que faz o formato converter se perde. A menção ao produto deve ser a linha *menos* entusiasmada da nota.

A regra de embasamento pesa de outro jeito aqui: a confissão é uma dramatização de uma história de cliente *composta e verdadeira*. Tire as descobertas de avaliações e entrevistas reais (o corpus de Insumos Embasados) e mantenha quaisquer números ou resultados restritos aos documentados.

### Revelação de AirDrop

O único formato nativo de interação da família: o gancho é uma **solicitação de AirDrop recebida**, e o **toque em Aceitar é a revelação**. O espectador assiste do ponto de vista de *quem recebe*: um card translúcido de AirDrop sobe, "[Remetente] quer compartilhar [prévia]", com um Recusar cinza e um Aceitar azul. A curiosidade é estrutural ("o que é isso e quem está mandando?") e a escolha aceitar/recusar é um microbeat de conversão embutido no próprio iOS. Tocar em Aceitar transfere o item, e é *aí* que o produto, a oferta ou o resultado aparece.

**Detalhes de acabamento:**
- **A miniatura de prévia é o gancho.** É a única imagem no card do AirDrop antes de Aceitar, então precisa merecer o toque: mesma função do anexo de print no iMessage. Faça dela o resultado, o money-shot do produto ou a oferta.
- **Escolha o nome do remetente como num compartilhamento real.** "iPhone da Sarah", "Mãe", "MacBook do Jordan" parecem nativos; um nome de marca no campo do remetente parece anúncio: deixe a marca como remetente para a revelação, não para o card recebido.
- **O anel de progresso da transferência é o movimento-assinatura: não o pule.** Card recebido → um instante de hesitação ("aceitar?") → o toque em Aceitar → o anel circular de progresso se preenche → o item chega + end card. Esse momento do anel de progresso é o que faz parecer um AirDrop de verdade e não um corte.
- **O áudio é o swoosh do AirDrop / tom de recebido**, não os tritones do iMessage. Mesma origem de sons da Apple em CC0 e mesma nota de revisão do trade dress da Apple do resto da família, com uma skin genérica de "compartilhamento por proximidade" como alternativa.
- **Seja curto e acerte o material.** O desfoque/translucidez do card e o par de botões Recusar cinza / Aceitar azul são as pistas reconhecíveis; uma folha plana e opaca quebra a ilusão. O momento todo é mais rápido que nos formatos de chat: a interação *é* o anúncio.
- **Ponto de vista de quem recebe por padrão; de quem envia como diferencial.** Receber parece descoberta ("alguém me mandou isso"); enviar parece uma recomendação que você faz ("tive que mandar isso por AirDrop pro grupo"): use o ponto de vista de quem envia quando o ângulo for defesa da marca, e não descoberta.

O embasamento segue a regra da família: é a dramatização de um compartilhamento, não a afirmação de que uma pessoa real de fato mandou seu produto por AirDrop. Toda afirmação no item transferido é comprovada conforme as regras de Insumos Embasados, e a troca nunca é apresentada como um endosso real e espontâneo.
