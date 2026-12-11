# Vozes do Time

A etapa 4 por completo: o que fundadores, líderes e funcionários da empresa dizem em público sobre como crescem. Entrevistas e palestras costumam ser a evidência mais forte que um teardown consegue, porque as pessoas dizem abertamente o que funcionou, quando e por quê. As vagas deles dizem o que planejam fazer a seguir.

## Conteúdo
- Encontrar as pessoas
- Encontrar o que disseram
- Obter as palavras
- Extrair afirmações
- Vagas como documentos de estratégia

---

## Encontrar as Pessoas

Comece pelos líderes cujo trabalho molda o crescimento: fundadores, CEO, heads de growth, marketing, produto, vendas, parcerias, comunidade e devrel. Fontes:

- As páginas de time, sobre e imprensa e as assinaturas de autores no blog
- Bios do X e do Bluesky que citam a empresa e quem as contas dos fundadores mais seguem e respondem
- Páginas de convidados de podcasts e listas de palestrantes de conferências
- Anúncios de investimento e press releases, que citam líderes e primeiros contratados
- Páginas de empresa no LinkedIn, lidas manualmente (este repositório não faz scraping do LinkedIn)

Limite-se a pessoas que falam publicamente no exercício da função. Não trace perfis de vida privada e não contate ninguém.

## Encontrar o que Disseram

| Fonte | Como encontrar |
|---|---|
| Podcasts | Busque "[nome] podcast" e "[empresa] founder interview"; busca do Apple Podcasts e do Spotify; APIs de busca de podcasts (Listen Notes, Podscan) se o usuário tiver uma chave |
| Palestras e entrevistas no YouTube | Busque "[nome]" e "[empresa] [conferência]", ordenado por visualizações |
| Palestras em conferências | Sites dos eventos, slides no Speaker Deck ou SlideShare |
| Threads no X | Os melhores posts da pessoa e buscas por "how we grew", "lessons", "ARR", "users" a partir do perfil dela |
| Posts de blog e newsletters | O próprio blog e guest posts, blogs de investidores, newsletters de growth que a entrevistaram |
| AMAs de fundadores | Reddit, Hacker News, Indie Hackers, comentários de makers no Product Hunt |

## Obter as Palavras

- **YouTube, TikTok, vídeos do X:** transcrições via [ScrapeCreators](../../../tools/integrations/scrapecreators.md) (`/v1/youtube/video/transcript`, `/v1/tiktok/video/transcript`, `/v1/twitter/tweet/transcript`), ou as legendas do próprio YouTube.
- **Podcasts:** muitos feeds publicam transcrições (uma tag `podcast:transcript` no feed RSS) e muitos programas também postam os episódios no YouTube. Caso contrário, baixe o áudio e transcreva localmente.
- Salve cada transcrição em `teardowns/<target>/voices/<date>-<person>-<show>.txt` com o link da fonte.

## Extrair Afirmações

Leia cada transcrição e extraia as afirmações sobre crescimento para `voices.csv`:

`said_on,person,role,source,claim,topic,dated_to,quote,link`

- **Tópicos:** canal, tática, número, erro, contratação, preço, posicionamento, ICP, o que vem a seguir.
- **dated_to** é quando aconteceu aquilo que descrevem ("nossos primeiros 1.000 usuários vieram do Reddit no início de 2024"), o que muitas vezes difere de quando disseram.
- **Cite** as palavras exatas, de forma curta. Rotule toda afirmação como "relatada": é o que eles dizem, não o que foi medido.
- Toda afirmação com `dated_to` também vira uma linha em `moves.csv` (evidência: Inferido, fonte: relatada).

Depois procure:
- **Afirmações que batem com os dados** (dizem que templates impulsionaram o SEO, e a família de templates cresceu antes da inflexão): evidência forte.
- **Afirmações que os dados não sustentam**: anote. Fundadores lembram da história, nem sempre da ordem.
- **Coisas que dizem que não funcionaram**: vão direto para os plays a descartar.
- **Frases repetidas** entre entrevistas: é o posicionamento que eles ensaiaram.

## Vagas como Documentos de Estratégia

Leia o texto completo das vagas atuais e passadas, não só os títulos. Comece com `teardown.mjs jobs <domain> --out teardowns/<target>/jobs.csv`, que encontra um quadro público do Greenhouse, Lever ou Ashby e o resume: cargos por função, canais de marketing contratados, ferramentas citadas, idiomas exigidos e expressões como "primeira contratação de marketing". Vagas passadas estão no Wayback (`web.archive.org/web/*/target.com/careers*`) e em portais de vagas. Salvar o `jobs.csv` todo mês permite que o modo Watch identifique novos cargos pelo id.

O que extrair de cada vaga:
- **O mandato:** "ser dono do nosso movimento PLG", "escalar SEO programático para 10.000 páginas", "lançar nosso programa de parceiros", "montar nosso primeiro time de outbound". Esse é o plano, por escrito.
- **Números:** tamanho do time, metas, orçamentos ("gerenciar US$ 2 mi/ano em mídia paga").
- **Ferramentas citadas:** o stack que o time usa.
- **Reporta a:** onde a função se encaixa.
- **Primeira aparição:** a data em que a vaga apareceu pela primeira vez, que data a investida.

Adicione cada mandato ao `moves.csv` como `kind: hire` com a data da publicação. A [TheirStack](../../../tools/integrations/theirstack.md) busca vagas por empresa, se o usuário a tiver.
