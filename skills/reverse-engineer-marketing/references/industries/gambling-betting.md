# Jogos de Azar e Apostas: Pacote de Teardown

Carregue este pacote para casas de apostas esportivas, cassinos online, cassinos de sorteio (sweepstakes) e sociais, daily fantasy, pôquer e loterias. O crescimento aqui é limitado pela lei: uma empresa só pode crescer onde tem licença ou onde seu modelo é legal, então os lançamentos por estado e por país são os maiores movimentos da linha do tempo, e toda tática de marketing está sujeita a regras de publicidade e de jogo responsável que mudam com frequência.

O status legal varia por jurisdição e produto e muda com frequência. Trate tudo neste pacote como ponto de partida, confirme o status atual com o regulador e consulte um advogado antes de copiar qualquer tática.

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

- Odds, "aposte", "giros", "código promocional" ou "bônus de cadastro" como principal chamada para ação, muitas vezes com um seletor de estado ou verificação de geolocalização.
- Rodapés de jogo responsável: limites de idade (21+ ou 18+), um número de linha de ajuda, números de licença e nomes de reguladores.
- Ferramentas de geolocalização e verificação de idade na página ou no fluxo do app e subdomínios ou caminhos específicos por estado (`nj.`, `/pa/`).
- Cassinos de sweepstakes e sociais mostram a linguagem "no purchase necessary" e duas moedas (uma para jogar, outra resgatável).
- `teardown.mjs detect <domain>` sinaliza linguagem de apostas esportivas e odds, ofertas de match de depósito, linhas de ajuda para jogo problemático e termos de sweepstakes. Confirme o setor com o usuário.

## O Que Impulsiona o Crescimento Aqui

- **Os lançamentos são o crescimento.** Cada nova licença de estado, província ou país abre um mercado de uma vez, geralmente com uma guerra de bônus no dia do lançamento. Alinhe primeiro a curva com as datas de lançamento.
- **A aquisição é guiada por bônus e cara.** Ofertas para novos clientes, odds turbinadas e matches de depósito impulsionam os cadastros, então o custo de aquisição de clientes e o abuso de bônus moldam a economia. Observe como as ofertas encolhem à medida que um mercado amadurece.
- **Afiliados são um canal primário.** Sites de reviews, de comparação de odds e de palpites ganham comissões por depositante ou participação na receita. O posicionamento nesses sites muitas vezes é comprado, e os afiliados podem precisar da própria licença ou registro.
- **A retenção é produto e promoções.** Same-game parlays, apostas ao vivo, níveis de fidelidade e promoções personalizadas mantêm os jogadores. A venda cruzada de apostas esportivas para cassino é uma grande alavanca onde o cassino é legal.
- **Modelos de sweepstakes e de mercados de previsão cresceram onde os produtos licenciados não eram legais,** e ambos enfrentam contestações jurídicas em rápida evolução, com vários estados americanos banindo cassinos de sweepstakes em 2025.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Datas de licença e lançamento por jurisdição | Listas de licenças de reguladores estaduais e nacionais e press releases, a página "onde operamos" deles e `teardown.mjs history <url>` nela | A verdadeira linha do tempo de crescimento; cada lançamento vira um movimento no moves.csv |
| ★ Relatórios de receita e handle dos reguladores | Relatórios mensais que muitos reguladores estaduais dos EUA publicam por operador | Receita, handle e participação de mercado reais e datados, não estimativas |
| Histórico da oferta de boas-vindas | `teardown.mjs history <url>` e `teardown.mjs hero <url>` em páginas de promoção; listagens de ofertas arquivadas em sites de afiliados | Tamanho e estrutura da oferta por mês e mercado; as mudanças viram movimentos |
| ★ Pegada de afiliados | Sites de comparação de odds e de reviews, a página do programa de afiliados deles e links de afiliados com parâmetros de rastreamento | Quanto da aquisição passa por afiliados e quais sites os colocam em primeiro |
| Campanhas de códigos promocionais | Códigos em anúncios, patrocínios e conteúdo de criadores | Quais parceiros recebem códigos rastreáveis, o que mostra os canais que eles medem |
| Patrocínios e parcerias | Anúncios de parcerias com times, ligas, mídia e locais | Gasto de marca por mercado, muitas vezes cronometrado com os lançamentos |
| Anúncios pagos | `teardown.mjs sc-ads <name> --domain <domain>` e bibliotecas de anúncios | Criativos, ofertas e quais mercados eles miram; as plataformas de anúncios só aceitam anúncios de jogos de anunciantes certificados |
| Presença nas lojas de apps | Páginas nas lojas por país e observações de disponibilidade por estado | Onde o app de dinheiro real está no ar e as tendências de notas |
| Lançamentos de produtos | Changelogs, notas de versão do app, imprensa | Same-game parlays, apostas ao vivo, complementos de cassino e novos esportes; movimentos datados |
| Funcionalidades de jogo responsável | Limites de depósito, pausas, páginas de autoexclusão | Postura de conformidade, que reguladores e parceiros verificam |
| Documentos de empresas de capital aberto | `teardown.mjs filings <company>` | Número de clientes, gasto promocional e resultados mercado a mercado de operadores listados |

## Entrando por Dentro

- Apenas com a aprovação do usuário, sob a identidade real dele e só se o usuário tiver a idade legal e estiver localizado onde o produto é legal. As verificações de geolocalização existem por um motivo; nunca use uma VPN ou uma localização falsa para contorná-las.
- Percorra o cadastro até o ponto da verificação de identidade e pare, a menos que o usuário aprove ir além. Tire screenshot dos termos da oferta, dos requisitos de apostas (wagering) e dos avisos de jogo responsável exibidos.
- Não deposite nem aposte sem aprovação explícita e um valor definido. Nunca resgate bônus com várias contas; isso é abuso de bônus e viola os termos.
- Registre e-mails, mensagens e pushes promocionais por 30 dias, se o usuário aceitar, anotando a rapidez com que chegam após o cadastro.

## Regras que Limitam a Cópia

- **Licenciamento:** produtos de dinheiro real e o marketing deles só são legais onde o operador é licenciado. Fazer marketing em um mercado onde não é legal pode violar a lei estadual ou nacional. Consulte um advogado.
- **Códigos de publicidade:** nos EUA, os reguladores estaduais definem as regras de publicidade (limites de idade, alegações de "sem risco", segmentação de universitários), e o Responsible Marketing Code da American Gaming Association estabelece padrões do setor. No Reino Unido, aplicam-se a Gambling Commission e os códigos CAP e BCAP, e os requisitos de apostas dos bônus estão limitados a 10 vezes o bônus desde janeiro de 2026.
- **Nunca mire menores ou pessoas vulneráveis.** Nada de marketing para menores da idade legal, em campi universitários ou para jogadores autoexcluídos. Não copie nenhuma tática que dependa de mirar pessoas com problemas de jogo.
- **Plataformas de anúncios:** o Google exige que anunciantes de jogos sejam certificados, a Meta exige permissão prévia por escrito e ambos limitam a segmentação por país e estado.
- **Afiliados e termos promocionais:** muitos reguladores responsabilizam os operadores pelas alegações dos afiliados, e alguns exigem que os afiliados se registrem. Os termos das ofertas devem ser claros e não enganosos.
- **Sweepstakes e cassinos sociais:** o status legal difere por estado e está mudando rápido. Não copie o modelo sem assessoria jurídica atual.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Um playbook de lançamento por novo mercado, com oferta datada e plano de parceiros | **launch**, **offers** |
| Um programa de afiliados com termos claros e em conformidade | **referrals** |
| Landing pages específicas por mercado com equipes e eventos locais | **programmatic-seo**, **site-architecture** |
| Ativações de parcerias e patrocínios com códigos rastreáveis | **co-marketing**, **attribution** |
| Promoções de ciclo de vida atreladas ao calendário esportivo | **emails**, **sms** |
| Presença em sites de comparação e de reviews | **competitors**, **link-building** |

## Métricas a Perguntar

- **Primeiros depositantes:** novos jogadores que depositam, por mercado e canal.
- **Custo de aquisição de clientes:** incluindo o custo do bônus, não só mídia.
- **Handle e hold:** valor total apostado e a parcela que o operador retém.
- **Receita líquida de jogo:** receita após os créditos promocionais.
- **Intensidade promocional:** gasto promocional como parcela da receita bruta.
- **Retenção e venda cruzada:** jogadores ativos após 30 e 90 dias e a parcela que usa mais de um produto.
- **Parcela de afiliados na aquisição.**
