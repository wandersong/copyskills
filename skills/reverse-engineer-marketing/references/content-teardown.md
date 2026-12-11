# Teardown de Conteúdo, Canal por Canal

A etapa 6 por completo: como descobrir o que os melhores posts de uma empresa têm em comum e transformar isso em fórmulas que o usuário possa reutilizar. Aqui entra o que a empresa publica. O que os outros dizem sobre ela pertence à linha de social e criadores da etapa 2.

## Conteúdo
- Amostragem
- Divisão em terços
- Leitura das imagens
- Checklists por canal
- Relatório
- Contact sheets

---

## Amostragem

- **Perfis:** apenas contas com link no site do alvo, ou cuja bio linka de volta para ele. Contas pessoais de fundadores contam quando o site ou a imprensa as linka.
- **Janela:** até 100 posts dos últimos 180 dias por canal. Salve em `teardowns/<target>/<channel>/posts.csv` com a data da coleta.
- **Tempo de maturação:** ignore posts com menos de 10 dias. Os números deles ainda estão mudando.
- **Fonte:** actors sociais do ScrapeCreators ou do Apify (veja [data-sources.md](data-sources.md)). O LinkedIn é lido manualmente.

| Canal | Pontue cada post por |
|---|---|
| YouTube | Visualizações (pontue vídeos longos e Shorts separadamente) |
| TikTok | Visualizações, com salvamentos e compartilhamentos como desempate |
| Instagram | Curtidas + comentários (visualizações, para reels, quando disponíveis) |
| X | Visualizações |
| LinkedIn | Reações + comentários |
| Reddit | Score |

## Divisão em Terços

Com código, ranqueie os posts dentro de um único canal e divida em terços. Compare o terço superior com o inferior e deixe o do meio de fora, já que ele borra o contraste. Nunca compare pontuações entre canais: um TikTok fraco muitas vezes supera um post forte no LinkedIn.

Menos de 24 posts consolidados em um canal → liste-os com os números e não declare nenhum padrão.

## Leitura das Imagens

Baixe a thumbnail, capa ou primeiro slide de todo post do terço superior e de um número equivalente de posts do terço inferior, tudo em um único lote. Os links de mídia do TikTok e do Instagram expiram em poucas horas. Abra cada arquivo antes de descrevê-lo.

- O que a imagem mostra é **Observado**. Por que ela pode funcionar é **Inferido**.
- Um arquivo que não baixou é "não lido". Nunca descreva uma imagem a partir da legenda ou do título.

## Checklists por Canal

### YouTube
- **Título:** número de palavras, um número ou valor em dólar, primeira pessoa, uma pergunta, colchetes ou uma tag, a promessa
- **Thumbnail:** um rosto e sua expressão, texto na imagem (número de palavras), o produto ou o resultado, uma divisão ou antes/depois, a cor dominante, o logo
- **Combinação:** a thumbnail repete o título ou acrescenta uma segunda ideia?
- **Formato:** Shorts vs. vídeos longos, duração, série ou avulsos

### TikTok
- **Capa:** qual frame e o texto dele
- **Abertura:** a primeira linha da legenda e o texto na tela nos primeiros segundos
- **Formato:** talking head, gravação de tela, slideshow, esquete, green screen, dueto ou stitch
- **Som:** em alta ou original
- Duração, número de hashtags, ritmo de postagem

### Instagram
- **Mix:** reels vs. carrosséis vs. imagens únicas, e qual vence
- **Capa ou primeiro slide:** tamanho do título, número de palavras, template
- **Carrosséis:** número de slides e o que o último slide pede
- **Legenda:** a linha exibida antes do "mais"
- **Grid:** cores recorrentes, tipografia, molduras, posição do logo

### X
- **A primeira linha**, exibida antes de "Mostrar mais", e o comprimento total
- **Thread ou post único**
- **Mídia:** nenhuma, screenshot do produto, gráfico ou card de métrica, vídeo, meme
- **Conta:** fundador vs. marca, e qual rende mais
- Se os melhores posts compartilham números (receita, usuários, crescimento)

### LinkedIn
- **As duas primeiras linhas**, exibidas antes de "ver mais"
- **Formato:** só texto, imagem, carrossel em documento, vídeo
- Pessoas vs. produto nos visuais
- Página da empresa vs. posts de funcionários, e se os posts dos funcionários combinam com os anúncios da empresa no LinkedIn

### Reddit
- **Padrão de título:** pergunta, história, "Eu criei..."
- Subreddits, posts de texto vs. de link
- Se a conta diz para quem trabalha

## Relatório

Por canal:

- **O que os vencedores têm em comum:** de três a cinco traços, cada um contado nos dois terços ("7 de 10 thumbnails do topo mostram um rosto, 1 de 10 das de baixo"). As contagens são Observadas; o motivo é Inferido.
- **Estilo da casa:** o que se mantém em todos os posts: cores nomeadas com valores hex lidos nas imagens, tipografia, templates, posição do logo, séries recorrentes.
- **Fórmulas:** dois ou três templates de preencher por trás dos melhores títulos, capas ou aberturas, com um exemplo real de cada, por exemplo "[Número] [público] usam [produto] para [resultado]. Veja como."
- **O que mudou:** antes vs. depois da inflexão, quando as datas permitirem.

Para destrinchar por que um post específico se espalhou, veja o framework de engenharia reversa na skill **social**.

## Contact Sheets

Por canal, uma imagem com o terço superior em uma linha e a amostra do terço inferior na linha de baixo, cada uma rotulada com a pontuação e a data. É a forma mais rápida de alguém conferir um padrão alegado. Monte a partir dos arquivos baixados, por exemplo com o filtro `tile` do ffmpeg, e coloque o link no relatório.
