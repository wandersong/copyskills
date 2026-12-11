# Jogos de PC e Console: Pacote de Teardown

Carregue este pacote para jogos de PC e console e os estúdios e publishers por trás deles. O crescimento se concentra em alguns momentos datados (a página da loja entrando no ar, festivais, a demo, o lançamento, atualizações, promoções), e o próprio algoritmo da loja amplifica o impulso que um jogo traz a esses momentos. Jogos mobile usam o [mobile-apps-games.md](mobile-apps-games.md).

## Conteúdo
- Como reconhecer
- O que impulsiona o crescimento aqui
- Sinais a coletar
- Entrando por dentro
- Regras que limitam a cópia
- Plays que costumam se transferir
- Métricas a perguntar

---

## Como Reconhecer

- "Adicione à lista de desejos na Steam" como principal chamada para ação, com selos da Steam, PlayStation, Xbox, Nintendo eShop ou Epic Games Store.
- Uma página de press kit, um convite do Discord como segundo CTA e um trailer incorporado acima da dobra.
- Links para `store.steampowered.com/app/<id>` que dão o ID do app na Steam para todas as consultas seguintes.
- Um site de publisher ou estúdio que lista vários jogos, cada um com seus links de lojas.
- `teardown.mjs detect <domain>` sinaliza links da loja Steam, CTAs de lista de desejos e schema `VideoGame`. Sites com muitas notícias ou trailers também podem ser pontuados como mídia; confirme o setor com o usuário.

## O Que Impulsiona o Crescimento Aqui

- **Listas de desejos antes do lançamento decidem a semana de lançamento.** A Steam notifica quem tem o jogo na lista de desejos no lançamento e em descontos, e boas vendas iniciais alimentam os recursos de visibilidade da própria Steam. A maior parte do marketing acontece antes do lançamento.
- **Festivais e eventos são movimentos agendados.** A Steam Next Fest acontece três vezes por ano, e festivais temáticos da Steam e promoções sazonais dão aos jogos janelas de visibilidade datadas. Quais eventos um jogo disputou e o que entregou em cada um explicam os degraus de listas de desejos dele.
- **Demos e playtests são aquisição.** Uma demo durante a Next Fest, um playtest público ou um lançamento em early access transformam atenção em listas de desejos e reviews.
- **Criadores movem a curva.** A cobertura de streamers e YouTubers costuma anteceder os maiores saltos, e a distribuição de keys do estúdio para criadores é uma campanha deliberada.
- **Atualizações relançam o jogo.** Grandes atualizações, DLCs e portes para console trazem os jogadores de volta e dão visibilidade nova, então um jogo ao vivo tem várias curvas, não uma só.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Histórico de seguidores e jogadores | Sites públicos de dados da Steam como o SteamDB para contagem de seguidores, jogadores simultâneos e histórico de preços por ID do app | A verdadeira curva de demanda antes e depois do lançamento; a contagem de seguidores é um indicador público comum das listas de desejos, então rotule como Inferido |
| ★ Histórico da página da loja | `teardown.mjs hero <url>` (título e descrição curta) e `history <url>` (preço) na página da loja Steam, além de capturas arquivadas lidas manualmente para capsule art, tags e trailers | Quando a capsule art, a descrição curta, as tags, o trailer e o preço mudaram; cada mudança vira um movimento no moves.csv |
| Data de "em breve" da página da loja | Capturas do Wayback da página da Steam, o histórico do app no SteamDB | Por quanto tempo a página coletou listas de desejos antes do lançamento |
| ★ Participação em festivais e eventos | Páginas de eventos da Steam, os posts de anúncio do próprio jogo na Steam, listagens de demos da Next Fest | Quais eventos disputaram e o que entregaram em cada um (uma demo, um trailer, um desconto); movimentos datados |
| Demo e playtest | A listagem de demo da página da Steam, cadastros de playtest e suas datas | Quando abriram o jogo aos jogadores e as contagens de seguidores e reviews da própria demo |
| Número e nota de reviews ao longo do tempo | O histograma de reviews da Steam na página da loja | Impulso de lançamento, picos de reviews após atualizações e review bombing |
| ★ Cobertura de criadores | Coletas do ScrapeCreators no YouTube e TikTok pelo nome do jogo e rastreadores públicos de audiência da Twitch | Quais criadores cobriram, quando e qual vídeo coincidiu com um salto de seguidores |
| Programas de keys para criadores | O press kit, a página "para criadores" e listagens em plataformas de distribuição de keys | Se rodam uma campanha organizada de keys e para qual faixa de criadores |
| Comunidade no Discord | Número de membros na página pública de convite, amostrado ao longo do tempo | Crescimento da comunidade e como reúnem playtesters |
| Desempenho social e de trailers | Coletas do ScrapeCreators nos canais deles; visualizações de trailers no YouTube e em canais no estilo IGN | Qual trailer ou clipe explodiu |
| Lançamentos em consoles e plataformas | Páginas de loja da PlayStation, Xbox, Nintendo e Epic e datas de anúncio | Portes e exclusividades temporárias como movimentos de crescimento separados |
| Publisher e financiamento | Press releases, sites de publishers, `teardown.mjs filings <company>` para publishers de capital aberto | Quem financia o marketing e quando um publisher assumiu |
| Histórico de vendas e descontos | Histórico de preços em sites públicos de dados da Steam | Profundidade e cadência dos descontos e o quanto cada promoção moveu jogadores |

## Entrando por Dentro

- Com aprovação, siga o jogo e adicione-o à lista de desejos na Steam com a conta real do usuário, entre no Discord e assine a newsletter. Registre toda notificação da Steam, anúncio no Discord e e-mail por 30 dias.
- Jogue a demo ou o playtest e registre os primeiros 15 minutos: o hook, o tutorial, onde a demo termina e o convite para a lista de desejos no final.
- Não compre o jogo completo sem aprovação. Não peça keys de criador ou de imprensa a menos que o usuário seja de fato um criador ou um veículo de imprensa.
- Nunca entre em playtests ou betas com contas extras e nunca deixe reviews que você não conquistou jogando.

## Regras que Limitam a Cópia

- **Regras do Steamworks:** a documentação da Valve rege os assets da página da loja, as políticas de reviews, a distribuição de keys e a participação em eventos. A Steam proíbe oferecer incentivos por reviews, e keys vendidas fora da Steam têm regras próprias. Leia a documentação atual do Steamworks antes de copiar uma tática de keys ou de reviews.
- **Certificação em consoles:** PlayStation, Xbox e Nintendo têm, cada uma, regras de submissão, classificação etária e assets de marketing, e os recursos da loja (como o destaque em pré-venda) dependem de acordos com a plataforma.
- **Classificações etárias:** ESRB, PEGI e outros órgãos de classificação limitam como e para quem um jogo pode ser anunciado.
- **Divulgação de criadores:** streams e vídeos patrocinados seguem o Endorsement Guides da FTC nos EUA e regras semelhantes em outros lugares, e uma key gratuita pode configurar um vínculo material que exige divulgação.
- **Loot boxes e compras no jogo:** vários países regulam recompensas aleatórias pagas, e as plataformas exigem a divulgação das probabilidades.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Uma página de loja "em breve" no ar meses antes do lançamento, com capsule art testada | **aso**, **ad-creative** |
| Uma demo na Next Fest que termina com um convite para a lista de desejos | **launch**, **cro** |
| Uma campanha de keys para criadores por faixa e timing | **influencer-marketing** |
| Um playtest liderado pelo Discord que alimenta as reviews no lançamento | **community-marketing** |
| Uma fórmula de trailer e clipes curtos por canal | **video**, **social** |
| Uma atualização ou DLC tratada como relançamento | **launch**, **emails** |

## Métricas a Perguntar

- **Listas de desejos e conversão delas:** listas de desejos antes do lançamento e a parcela que compra nas primeiras semanas.
- **Razão de seguidores para listas de desejos:** como o número público se relaciona com o privado nos jogos deles.
- **Jogadores simultâneos:** pico e média, por semana após o lançamento e após cada atualização.
- **Número de reviews e parcela positiva:** a contagem da primeira semana importa para a visibilidade.
- **Jogadores da demo e taxa de demo para lista de desejos.**
- **Receita por plataforma:** Steam vs. consoles vs. outras lojas.
- **Lift de desconto:** unidades vendidas durante uma promoção vs. nas semanas anteriores.
