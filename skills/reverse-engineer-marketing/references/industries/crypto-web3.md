# Cripto e Web3: Pacote de Teardown

Carregue este pacote para exchanges, carteiras, protocolos DeFi, redes layer-1 e layer-2 e projetos de NFT ou token. Cripto é o único setor em que boa parte da evidência de crescimento é pública por desenho: a atividade é registrada on-chain e os programas de incentivo são anunciados abertamente.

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

- Bibliotecas de conexão de carteiras (WalletConnect, RainbowKit, wagmi, ethers, web3.js) nos scripts do app. O `teardown.mjs stack` sinaliza o WalletConnect; confira o código-fonte da página do app para as demais
- Botões "Connect wallet", subdomínios `app.` para a interface do protocolo e links para exploradores de blocos
- Tickers de tokens, endereços de contratos, auditorias, documentação no GitBook ou Mintlify e fóruns de governança (muitas vezes Discourse em `gov.` ou `forum.`)
- Links de comunidade para Discord, Telegram e X antes de qualquer cadastro por e-mail
- `teardown.mjs detect <domain>` sinaliza WalletConnect e linguagem de carteira e on-chain; `teardown.mjs subdomains <domain>` mostra lançamentos de `app.`, `gov.`, `bridge.`, `stake.` por data

## O Que Impulsiona o Crescimento Aqui

- **Incentivos geram a maioria dos picos.** Programas de pontos, airdrops, liquidity mining e rebates de taxas trazem usuários rápido. A questão é quantos ficam depois que o incentivo acaba.
- **Ciclos de mercado movem tudo.** A atividade em toda a categoria sobe e desce com os preços. Compare o alvo com pares no mesmo período antes de creditar qualquer movimento.
- **A comunidade é o principal canal próprio.** Discord, Telegram e X muitas vezes importam mais do que e-mail ou busca, e as contas dos fundadores têm alcance desproporcional.
- **Integrações são distribuição.** Estar listado em carteiras, agregadores e interfaces de outros protocolos traz volume sem gasto de marketing.
- **Exchanges crescem com listagens e regiões.** Novas listagens de tokens, novas licenças por país e on-ramps em moeda fiduciária mudam o que os usuários podem fazer.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Atividade on-chain ao longo do tempo | Exploradores de blocos e painéis públicos de analytics (Dune, DefiLlama, Token Terminal) | Endereços ativos diários, transações, volume e taxas: uso real, não estimativas |
| ★ Total value locked (TVL) por dia | DefiLlama para protocolos DeFi | Depósitos ao longo do tempo, por chain. Os saltos coincidem com lançamentos de incentivos |
| ★ Anúncios de pontos e airdrops | O blog, a documentação, o X e o fórum de governança do projeto | Movimentos de incentivo datados. Cada lançamento, temporada e encerramento vira um movimento no moves.csv |
| ★ Retenção após incentivos | Atividade on-chain nas semanas após o fim de uma temporada de pontos ou airdrop | Se o incentivo comprou usuários duradouros ou apenas atividade mercenária |
| Propostas de governança | O fórum de governança e a plataforma de votação (Snapshot, Tally) | Orçamentos para crescimento, grants, incentivos e parcerias, com valores e datas |
| Grants do ecossistema | A página de grants da fundação e os anúncios | Quais construtores e integrações eles financiam para crescer o uso |
| Listagens de integração | Diretórios de apps de carteiras, agregadores, páginas de parceiros | De onde vem a distribuição deles e quando cada listagem começou |
| Listagens em exchanges | Páginas de anúncios das exchanges | Listagens datadas que mudaram liquidez e alcance |
| Códigos de indicação e afiliados | A página de indicação deles; links de criadores com códigos | A estrutura de recompensas e quem os promove |
| ★ Desbloqueios de tokens e movimentos do tesouro | O cronograma de vesting do token na documentação e os endereços do tesouro em exploradores | Desbloqueios de oferta e gastos do tesouro datados; as investidas de crescimento muitas vezes se concentram em torno de desbloqueios |
| Programas de atenção paga | Rodadas de criadores ou KOLs, leaderboards de posts que premiam menções, programas de embaixadores | Se o alcance no X foi comprado; rotule esses posts como pagos, não orgânicos |
| Tamanho da comunidade ao longo do tempo | Número de membros no Discord e Telegram, seguidores no X (Wayback para contagens antigas) | Crescimento da comunidade em torno de lançamentos e incentivos |
| Auditorias e incidentes | Relatórios de auditoria, post-mortems, rastreadores de incidentes | Exploits e quedas que travaram o crescimento |
| Licenciamento por região | A página jurídica ou de regiões deles; registros de reguladores | Países adicionados ou abandonados, datados |

## Entrando por Dentro

- Use uma carteira que o usuário controle e aprove para a pesquisa. Nunca peça seed phrases ou chaves privadas e nunca assine transações que o usuário não tenha revisado.
- Não mova nem gaste fundos sem aprovação explícita, incluindo taxas de gas.
- Tire screenshot do onboarding: conexão da carteira, o prompt da primeira ação, o painel de pontos e o convite de indicação.
- Em exchanges, criar conta significa verificação de identidade (KYC). Faça isso apenas sob a identidade real do usuário e com aprovação.
- Nunca faça farm de um airdrop ou programa de pontos com várias carteiras, wash trading ou burle qualquer incentivo. Isso viola as regras do programa e, muitas vezes, a lei.

## Regras que Limitam a Cópia

- **Regras de valores mobiliários:** reguladores nos EUA e em outros lugares podem tratar alguns tokens, produtos de rendimento e programas de staking como valores mobiliários, e a posição dos EUA vem mudando. Copiar um incentivo de token ou uma alegação de rendimento pode trazer risco jurídico. Consulte um advogado.
- **Stablecoins:** o GENIUS Act dos EUA (assinado em 18 de julho de 2025) estabeleceu regras federais para emissores de stablecoins de pagamento, incluindo limites para divulgá-las como garantidas pelo governo ou seguradas.
- **Políticas das plataformas de anúncios:** o Google Ads exige certificação para anúncios de exchanges e carteiras cripto em muitos países e proíbe alguns produtos por completo. A Meta exige permissão prévia por escrito ou uma licença qualificada para a maioria dos anúncios de cripto. Ambos variam por país.
- **Regras regionais:** o marco MiCA da UE, o regime de promoções financeiras da FCA do Reino Unido e outros limitam como cripto pode ser divulgado a investidores de varejo.
- **Regras de sanções e KYC** limitam onde as exchanges podem operar e a quem podem servir.
- **Divulgação de influenciadores:** a promoção paga deve ser divulgada conforme as regras da FTC nos EUA e regras semelhantes em outros lugares.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Um programa de indicação com recompensas on-chain ou na conta | **referrals** |
| Listagens de integração e de parceiros que trazem distribuição | **co-marketing** |
| Uma presença liderada pelo fundador no X com atualizações de build in public | **social** |
| Documentação e guias que ranqueiam em buscas de "como fazer" na categoria | **content-strategy**, **programmatic-seo** |
| Um programa de comunidade com papéis e reconhecimento claros | **community-marketing** |
| Uma sequência de lançamento para novas funcionalidades, chains ou temporadas | **launch** |

## Métricas a Perguntar

- **Endereços ativos diários e mensais:** carteiras únicas interagindo com os contratos
- **TVL:** valor depositado no protocolo
- **Volume e taxas:** volume de negociação ou de transações e taxas auferidas
- **Retenção após incentivos:** parcela dos usuários ainda ativos semanas depois do fim de um programa
- **Custo por usuário retido:** gasto com incentivos dividido pelos usuários ainda ativos depois
- **Contas verificadas:** para exchanges, contas que concluíram o KYC e fizeram depósito
