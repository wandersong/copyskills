# Bens Regulados: Pacote de Teardown

Carregue este pacote para álcool, cannabis, cânhamo e CBD, tabaco e vaping e armas de fogo e acessórios. Essas empresas não podem usar a maior parte dos canais de que outras marcas dependem, então como crescem contornando as restrições é o teardown. O status legal difere por produto e por estado e está mudando, então date toda alegação jurídica e confira de novo antes de agir com base nela.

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

- Uma barreira de idade na entrada ("Você tem 21 anos ou mais?") e verificação de idade no checkout (AgeChecker.Net, Veriff, Yoti, escaneamento de documento)
- Álcool: "Onde comprar", listas de estados para envio, plataformas de clubes de vinho e ferramentas de conformidade (Commerce7, WineDirect, Vinoshipper, ShipCompliant)
- Cannabis: menus de dispensários incorporados (Dutchie, Jane, Leafly, Weedmaps), números de licença no rodapé, localizadores de lojas por estado
- Tabaco e vaping: o aviso obrigatório de nicotina nas páginas de produto, cadastro apenas para adultos e limites de envio por estado
- Armas de fogo: linguagem "enviado ao seu FFL", localizadores de revendedores FFL e avisos de restrição estadual
- `teardown.mjs detect <domain>` sinaliza barreiras de idade, avisos de nicotina, menus de dispensários e linguagem de FFL

## O Que Impulsiona o Crescimento Aqui

- **As grandes plataformas de anúncios estão em sua maioria fechadas.** O Google e a Meta proíbem ou restringem fortemente anúncios de cannabis, tabaco e vapes e armas de fogo e limitam o álcool por país e idade do público. O crescimento vem de canais próprios, parceiros de varejo e comunidade.
- **A distribuição é o fosso competitivo.** O álcool passa por distribuidores e varejistas sob o sistema de três camadas; a cannabis por dispensários licenciados em cada estado; as armas de fogo por revendedores. Novos distribuidores, estados e pontos de varejo explicam a maior parte do crescimento.
- **Menus e localizadores de varejo são a vitrine.** Para cannabis e álcool, estar nos menus de dispensários e apps de varejistas importa mais do que o próprio site da marca.
- **E-mail e SMS são canais próprios, mas restritos.** As operadoras tratam essas categorias como conteúdo SMS restrito, e alguns provedores de mensagens proíbem algumas delas por completo, então as listas que existem são valiosas.
- **Cada estado é um lançamento.** Um novo mercado legal, uma nova licença ou um novo estado de envio é um movimento datado.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Aprovações de rótulos de álcool | O COLA Registry público do TTB, pesquisado por marca ou empresa | Todo rótulo aprovado, com datas: novos produtos, extensões de linha e cadência de lançamentos. Cada onda vira um movimento no moves.csv |
| ★ Pegada de licenças estaduais | Consultas de licenças de reguladores estaduais de cannabis; consultas de controle estadual de bebidas alcoólicas; listagens de FFL da ATF para revendedores de armas | Locais e mercados licenciados adicionados ao longo do tempo |
| Dados de vendas estaduais | Alguns reguladores estaduais de cannabis publicam dados de vendas ou de impostos por licença ou por mês | Tendências reais de receita de operadores licenciados nesses estados |
| ★ Presença em menus de varejo | Páginas de marcas em plataformas de menus de dispensários; apps de varejistas e serviços de delivery para álcool | Pontos de venda que os carregam e onde novos pontos são adicionados |
| Anúncios de distribuidores | Press releases, imprensa do setor, notícias de parcerias estaduais com distribuidores | Novos estados e distribuidores, datados |
| Autorização de marketing de tabaco | As listas de produtos de tabaco autorizados da FDA e as cartas de advertência dela | Se os produtos deles podem ser vendidos legalmente e o histórico de fiscalização |
| Estados de envio DTC | A página de política de envio deles; `teardown.mjs history <url>` nela | Quando cada estado abriu ou fechou para envio direto |
| Canais próprios com barreira de idade | Cadastros de e-mail e SMS, programas de fidelidade, clubes de associados | Como constroem alcance sem anúncios; os incentivos que oferecem |
| Programas de conteúdo e criadores | Criadores, podcasts, canais do YouTube, programas de embaixadores | Alcance construído onde anúncios não são permitidos; confira divulgações e regras de idade |
| Eventos e feiras | Feiras do setor, degustações, festivais, dias de estande de tiro, pop-ups em dispensários | Lançamentos offline e ativações no varejo |
| Anúncios que rodam | `teardown.mjs ads <name> --domain <domain>` e `teardown.mjs sc-ads <name> --domain <domain>` | O que passa pela política da plataforma (conteúdo de marca, lifestyle, acessórios) e como o enquadram |
| Reviews e notas | Reviews em varejistas e plataformas de menus, reviews em lojas de apps | Tração do produto por ponto de venda e mercado |

## Entrando por Dentro

- **Só compre se o usuário tiver a idade legal, estiver em um local onde o produto é legal e aprovar a compra.** Nunca informe idade ou localização falsas para passar por uma barreira.
- Não compre armas de fogo, munição, nicotina ou cannabis para um teardown, a menos que o usuário compraria de qualquer forma e possa fazê-lo legalmente. Páginas públicas, menus e localizadores costumam mostrar o suficiente.
- Cadastre-se em e-mail, SMS e programas de fidelidade sob a identidade real do usuário para registrar cadência e ofertas.
- Tire screenshot da barreira de idade, da etapa de verificação e das restrições do checkout por estado.

## Regras que Limitam a Cópia

- **Álcool:** o TTB regula a rotulagem (os rótulos precisam de um COLA aprovado) e o conteúdo publicitário sob 27 CFR partes 4, 5 e 7. Os códigos de autorregulação dos grupos do setor de destilados, cerveja e vinho exigem que os anúncios rodem apenas onde uma parcela definida do público, acima de 70% conforme o código, tenha a idade legal para beber. O envio direto é permitido para vinho na maioria dos estados e para destilados em apenas alguns, e as regras estaduais diferem.
- **Cannabis:** a maconha de uso adulto ainda é uma substância controlada da Schedule I no nível federal. Uma ordem de abril de 2026 moveu medicamentos de maconha aprovados pela FDA e a maconha medicinal licenciada pelos estados para a Schedule III, um reescalonamento mais amplo ainda estava em revisão e a ordem enfrentava contestações judiciais. A lei estadual rege o licenciamento e a publicidade, muitas vezes com regras de idade do público e de conteúdo. Não envie através de fronteiras estaduais.
- **Cânhamo e CBD:** uma lei federal de novembro de 2025 redefine o cânhamo e proíbe a maior parte dos produtos intoxicantes de THC derivados de cânhamo (mais de 0,4 mg de THC total por embalagem) a partir de 12 de novembro de 2026. A FDA também limita alegações de saúde e o CBD em alimentos.
- **Tabaco e vaping:** a FDA exige autorização pré-comercialização para produtos de tabaco, incluindo cigarros eletrônicos, e um aviso de dependência de nicotina nos produtos cobertos e em seus anúncios. O PACT Act, estendido aos cigarros eletrônicos em 2020, exige o registro de vendedores e a verificação de idade na entrega e proíbe enviar vapes pelo USPS. Muitos estados proíbem produtos aromatizados.
- **Armas de fogo:** as vendas online de armas de fogo devem ser transferidas por um revendedor licenciado (FFL). As regras de munição e acessórios variam por estado. O Google e a Meta proíbem anúncios de armas de fogo e munição e restringem muitos acessórios.
- **Plataformas e SMS:** as políticas do Google e da Meta mudam com frequência e diferem por país. Para SMS, a barreira de idade é o mínimo, não um passe livre: as operadoras restringem conteúdo de álcool, armas de fogo e tabaco, e provedores de mensagens como a Twilio proíbem algumas categorias (cannabis e CBD entre elas) seja qual for a barreira de idade, com regras que variam por tipo de número. Confira a política atual de conteúdo proibido do provedor antes de propor um play de SMS.
- **Influenciadores:** os criadores devem divulgar posts pagos conforme as regras da FTC, e os códigos de álcool e cannabis acrescentam regras de idade do público.
- As leis aqui mudam rápido. Consulte um advogado antes de copiar qualquer canal, alegação ou prática de envio.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Um programa de e-mail com barreira de idade e um motivo para entrar, mais SMS apenas onde o provedor permite a categoria | **emails**, **sms** |
| Presença em varejo e menus com um localizador e apoio ao varejista | **co-marketing**, **sales-enablement** |
| Um clube de associados ou programa de fidelidade | **referrals**, **offers** |
| Playbooks de lançamento por estado com abordagem a varejistas e imprensa | **launch**, **public-relations** |
| Conteúdo educativo que ranqueia sem fazer alegações de saúde | **content-strategy**, **seo-audit** |
| Eventos, degustações e pop-ups | **events** |
| Programas de criadores e embaixadores em conformidade | **influencer-marketing** |

## Métricas a Perguntar

- **Pontos de venda e menus:** locais de varejo ou menus de dispensários que carregam o produto
- **Depletions:** para álcool, o que os distribuidores vendem aos varejistas. Fica entre os envios do produtor aos distribuidores e as vendas do varejista aos consumidores, então não é demanda do consumidor
- **Velocidade:** unidades vendidas por ponto de venda por semana
- **Mercados ativos:** estados ou países abertos e o tempo para lançar um novo
- **Tamanho e crescimento da lista própria:** assinantes de e-mail e SMS com idade verificada
- **Retenção do clube ou da fidelidade:** membros ainda ativos após um período definido
- **Taxa de recompra** por canal
