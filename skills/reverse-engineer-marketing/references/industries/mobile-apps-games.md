# Apps e Jogos Mobile: Pacote de Teardown

Carregue este pacote para apps mobile de consumo e jogos mobile. A maior parte do funil vive dentro das lojas de apps e dentro do próprio app, onde o analytics web não enxerga, então a evidência vem de páginas de loja ao longo do tempo, bibliotecas de anúncios e da experiência do primeiro uso.

Jogos de PC e console devem carregar o [games-pc-console.md](games-pc-console.md).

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

- Selos da App Store e do Google Play como principal chamada para ação, muitas vezes com um QR code no desktop.
- Um Smart App Banner (meta tag `apple-itunes-app`) no código-fonte da página, que também informa o ID do app na App Store.
- Subdomínios de deep links (`link.`, `go.`, `open.`) vindos do `teardown.mjs dns <domain>` e do `teardown.mjs subdomains <domain>`.
- Domínios de links de atribuição em botões e anúncios: `onelink.me` (AppsFlyer), `adj.st` (Adjust), `app.link` (Branch).
- `/.well-known/apple-app-site-association` e `/.well-known/assetlinks.json` no domínio, que listam os IDs dos apps e os caminhos que abrem no app.
- Um site enxuto com um press kit, páginas de suporte e termos, e pouco mais.
- `teardown.mjs detect <domain>` sinaliza esses itens em conjunto como um app mobile.

## O Que Impulsiona o Crescimento Aqui

- **A página da loja é a landing page.** Ícone, screenshots, título, subtítulo e nota decidem a conversão de todas as origens. Mudanças na página da loja muitas vezes coincidem com o crescimento de instalações mais do que novas campanhas.
- **Aquisição paga de usuários e seu payback.** Apps e jogos escalam com instalações pagas assim que a receita por usuário cobre o custo por instalação. O volume e a taxa de renovação de criativos são as alavancas.
- **Destaques e rankings se acumulam.** Um destaque editorial ou uma posição em um ranking traz uma onda de instalações orgânicas.
- **A monetização molda o funil.** Apps de assinatura põem um paywall cedo; jogos monetizam depois, por compras no app e anúncios. O onboarding mostra qual modelo eles usam.
- **Jogos fazem soft launch primeiro.** Muitos jogos testam em poucos países por meses antes de um lançamento global, ajustando a retenção antes de escalar o gasto.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Histórico da página da loja | Cópias arquivadas das páginas da App Store e do Google Play: `teardown.mjs hero <url>` para título e descrição, `history` para preço e screenshots manualmente | Mudanças de título, subtítulo e screenshots por mês; cada mudança vira um movimento no moves.csv |
| Palavras-chave da loja no título e subtítulo | A listagem atual na loja comparada com versões anteriores | Quais termos de busca eles miram na busca da loja (veja **aso**) |
| Notas e número de reviews | Páginas da loja ao longo do tempo | Velocidade de reviews, um indicador grosseiro de crescimento de instalações, e quando adicionaram pedidos de avaliação |
| Histórico de versões | As notas de versão "Novidades" nas páginas da loja | Cadência de lançamento de funcionalidades; versões datadas viram movimentos |
| ★ Eventos no app e conteúdo promocional | Eventos no app na página da App Store e conteúdo promocional no Google Play | Movimentos sazonais e de live-ops exibidos na loja |
| ★ Países de soft launch | Disponibilidade na loja por país, páginas de loja arquivadas em outras regiões e imprensa de lançamento | Onde testaram antes de ir ao global e quando |
| Criativos de UA pago | `teardown.mjs sc-ads <name> --domain <domain>` e as bibliotecas de anúncios da Meta, Google e TikTok | Volume de criativos, formatos, anúncios playable ou de gameplay e os hooks há mais tempo no ar |
| Presença no Apple Ads | Busque os termos da categoria e de concorrentes na App Store em um dispositivo e verifique a aba Hoje e os posicionamentos "Você Também Pode Gostar" | Se dão lance em termos da categoria ou de concorrentes. A Apple renomeou o Apple Search Ads para Apple Ads em abril de 2025 e adicionou posicionamentos além da busca |
| ★ Páginas de produto personalizadas e experimentos na loja | Links da loja nos anúncios (links da App Store com um parâmetro `ppid` abrem uma página de produto personalizada); listagens personalizadas do Google Play por país | Quais públicos recebem screenshots e mensagem próprios e o que testam na página da loja |
| ★ Mapa de deep links | `/.well-known/apple-app-site-association` e `/.well-known/assetlinks.json` | Quais caminhos web passam para o app: as rotas web-to-app que importam para eles |
| ★ Parceiros de monetização por anúncios (jogos e apps gratuitos) | `/app-ads.txt` no site do desenvolvedor | As redes de anúncios pelas quais vendem inventário, o que mostra se os anúncios são uma linha central de receita |
| Destaques | Histórias do "Hoje" da App Store, listas editoriais do Google Play e a imprensa deles sobre ser destaque | Picos orgânicos ligados a destaques; destaques datados viram movimentos |
| Atribuição e deep links | Domínios de links em botões e anúncios (`onelink.me`, `adj.st`, `app.link`) e `teardown.mjs dns <domain>` para subdomínios de links | Qual parceiro de mensuração mobile usam e como operam links web-to-app |
| Conteúdo de influenciadores e criadores | Coletas do ScrapeCreators no TikTok e YouTube pelo nome do app | Ondas de instalações impulsionadas por criadores |
| ★ Redes de contas | Busque no TikTok e no Instagram pelo nome do app, pelo domínio do link na bio e pelo link da App Store; veja quais contas compartilham o mesmo link na bio ou postam os mesmos formatos. O ScrapeCreators ou o Apify coletam os posts de cada conta com datas | Muitos apps crescem por várias contas de nicho que não carregam o nome da marca. Registre a data do primeiro post de cada conta, posts por dia e o formato que carrega os melhores posts. Uma nova conta ou um salto na cadência é um movimento, e o formato repetido entre as contas costuma ser o vencedor deles |
| Funis web-to-app | Landing pages com quizzes ou checkout web antes da instalação | Se vendem assinaturas na web, fora da loja |

## Entrando por Dentro

- **Instale e registre a primeira sessão** em um dispositivo real que o usuário controle, com aprovação. Tire screenshot de cada tela de onboarding, pedido de permissão, pergunta de personalização e do paywall.
- **Paywall:** anote a duração do trial, a ordem dos planos, a seleção padrão e o preço. Não inicie um trial pago sem aprovação e defina um lembrete para cancelar se um for aprovado.
- **Pedido de avaliação:** anote quando o app pede uma nota e o que acontece logo antes (muitos pedem logo após um momento de sucesso). No iOS, o prompt do sistema aparece no máximo três vezes por ano, então o timing dele é uma escolha deliberada.
- **Notificações:** com aprovação, permita notificações e registre cada push por duas semanas, por dia e tipo, do mesmo modo que o go-inside.md registra e-mails.
- **Jogos:** jogue o tutorial e a primeira sessão e anote a primeira oferta de compra e quando os anúncios aparecem.
- **Salvaguardas:** nada de reviews falsas, trocas de reviews ou manipulação de notas. Nunca descompile o app nem inspecione o tráfego de rede dele além do que qualquer usuário vê; isso viola os termos da loja e muitas vezes a lei.

## Regras que Limitam a Cópia

- **Diretrizes de Revisão da Apple App Store e políticas do Google Play:** regras sobre divulgação de assinaturas, screenshots enganosos e reviews incentivadas. A Apple exige a própria API de avaliação (sem prompts personalizados de "avalie-nos" que peçam uma review); o Google Play oferece uma In-App Review API com cotas próprias.
- **Links de pagamento externos:** as regras diferem por loja e região. Nos EUA, uma decisão judicial de 2025 em Epic v. Apple abriu a porta para links externos para um checkout web; na UE, o Digital Markets Act define termos próprios. Confira a política atual da loja antes de copiar um fluxo web-to-app.
- **Privacidade e atribuição:** o App Tracking Transparency da Apple exige consentimento antes de rastrear entre apps, então a atribuição no iOS depende do SKAdNetwork e do AdAttributionKit. A GDPR e as leis estaduais de privacidade dos EUA acrescentam mais limites.
- **Jogos:** Apple e Google exigem que apps com loot boxes divulguem as probabilidades, e alguns países (a Bélgica, por exemplo) tratam loot boxes pagas como jogo de azar. As classificações etárias limitam a quem você pode se dirigir.
- **Lei de assinaturas:** a regra federal de "click-to-cancel" da FTC foi anulada por um tribunal federal de apelações em 2025, mas as leis estaduais de renovação automática (a da Califórnia, por exemplo) e as regras da UE ainda definem exigências de divulgação e de fluxo de cancelamento. Consulte um advogado.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Testes na página da loja para ícone, primeiros screenshots e subtítulo | **aso** |
| Um paywall posicionado após o primeiro resultado personalizado | **paywalls** |
| Onboarding que personaliza antes de pedir dinheiro | **onboarding** |
| Lançamento liderado por criadores no TikTok e YouTube | **influencer-marketing**, **social** |
| O formato curto vencedor deles, refeito nas suas próprias contas aquecidas com cadência escalonada | **social** (guia de formato curto), **video** |
| Criativos pagos em alto volume com renovação rápida | **ad-creative**, **ads** |
| Um funil web-to-app com um quiz na web | **cro**, **paywalls** |
| Páginas de produto personalizadas alinhadas a cada público de anúncio | **aso**, **ad-creative** |
| Pushes e e-mails de win-back para usuários inativos | **emails**, **churn-prevention** |

## Métricas a Perguntar

- **Taxa de conversão na loja:** visualizações da página para instalações.
- **Retenção no dia 1, 7 e 30:** parcela dos instaladores ainda ativos.
- **Início de trial e taxa de trial para pago:** para apps de assinatura.
- **ARPU ou LTV:** receita por usuário ao longo do tempo.
- **CPI e período de payback:** custo por instalação e quanto tempo até recuperá-lo.
- **Parcela orgânica das instalações:** instalações não atribuídas a campanhas pagas.
- **Velocidade de notas e reviews:** nota média e novas reviews por semana.
