# Automotivo: Pacote de Teardown

Carregue este pacote para concessionárias e grupos de concessionárias, montadoras (OEMs), marcas de EV, serviços e oficinas automotivas e varejistas de autopeças. O marketing automotivo se divide entre a marca, que constrói a demanda, e as concessionárias, que a capturam localmente, e boa parte da evidência está em listagens de estoque e marketplaces de terceiros.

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

- Páginas de estoque com VINs, números de estoque e filtros de "novo", "usado" e "seminovo certificado"
- Plataformas de sites de concessionárias (Dealer.com, DealerOn, Dealer Inspire, Dealer eProcess), citadas no rodapé. O `teardown.mjs stack` sinaliza Dealer.com e Dealer Inspire
- Ferramentas de chat e de leads comuns em concessionárias (CarNow, Gubagoo, ActivEngage), além de ferramentas de avaliação de troca, no código-fonte da página
- Páginas "Agende uma revisão", "Avalie seu carro na troca", "Obtenha pré-aprovação" e "Monte e simule"
- Rastreamento de telefone em todas as páginas, muitas vezes por departamento (vendas, serviços, peças); verifique com `teardown.mjs phones <url>`
- `teardown.mjs detect <domain>` sinaliza plataformas de concessionárias e padrões de estoque

## O Que Impulsiona o Crescimento Aqui

- **O estoque é a página de produto.** O número de veículos listados, a rapidez do giro e o quanto cada listagem ranqueia e é distribuída geram leads.
- **Marketplaces de terceiros carregam boa parte da pesquisa de compra.** Cars.com, Autotrader, CarGurus e Facebook Marketplace são onde muitos compradores começam. As concessionárias pagam por posicionamento e selos ali.
- **O dinheiro de co-op molda os anúncios das concessionárias.** As OEMs reembolsam parte da publicidade da concessionária se ela seguir as regras da marca, então os padrões de anúncios das concessionárias costumam seguir os programas das OEMs.
- **Serviços geram lucro e fidelidade.** A oficina traz os clientes de volta, e o marketing de serviços (lembretes, promoções, recalls) é um motor de crescimento por si só.
- **Marcas de EV vendem direto.** Sem concessionárias, dependem de reservas, programas de indicação, eventos de test drive e comunidades de proprietários.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Quantidade de estoque ao longo do tempo | Capturas do Wayback das páginas de estoque; contagens de listagens em marketplaces | Tamanho e mix do estoque (novos vs. usados) por mês. Grandes mudanças viram movimentos no moves.csv |
| ★ Posicionamento e selos em marketplaces | As listagens deles no Cars.com, Autotrader, CarGurus | Em quais marketplaces eles pagam, avaliações de preço e contagem de reviews |
| Linguagem de preço | Páginas de estoque e listagens | Preço "sem barganha", preço baseado no mercado ou adicionais, que moldam a conversão |
| Promoções de serviços | `teardown.mjs history <url>` na página de promoções de serviços | Ofertas de serviços por mês e a frequência com que rotacionam |
| Reviews da concessionária | Sites de reviews de concessionárias (DealerRater) e reviews do Google pela API do Places | Volume de reviews e temas por departamento |
| Rastreamento de telefone por departamento | `teardown.mjs phones <url>` | Quais canais e departamentos eles rastreiam |
| Pegada do grupo | A página de unidades do grupo de concessionárias ao longo do tempo | Aquisições de unidades, datadas |
| ★ Programas de indicação e reserva (EV) | Páginas de indicação, fóruns de proprietários, Wayback de páginas de reserva | Recompensas e depósitos de reserva que impulsionaram vendas diretas |
| Programas de test drive e eventos | Páginas de eventos, listagens de eventos locais | Geração de demanda direto ao consumidor |
| Campanhas de recall e serviços | Base de recalls da NHTSA | Oportunidades para a oficina e risco de marca, datados |
| Páginas de busca local | `teardown.mjs site` para famílias de páginas de modelo, cidade e serviço | Páginas programáticas por modelo e localidade |
| ★ Anúncios de listagens de veículos | Resultados de busca do Google para "[modelo] à venda perto de [cidade]" (carrossel de anúncios de veículos) e anúncios de estoque automotivo da Meta na biblioteca de anúncios | Se o estoque ao vivo deles alimenta listagens pagas e em quais plataformas |
| Promoções de incentivo e leasing | `teardown.mjs history <url>` na página de promoções; páginas de incentivos da OEM | Quais ofertas vêm da OEM e quais a concessionária acrescenta, por mês |
| Contratação | Páginas de carreiras | Equipe de BDC (business development center), cargos digitais, novas lojas |

## Entrando por Dentro

- **Nada de leads falsos.** As concessionárias pagam por leads e a equipe responde rápido. Envie um formulário de lead apenas se o usuário estiver de fato comprando.
- Se o usuário estiver comprando, registre o tempo de resposta, os canais usados (ligação, mensagem, e-mail) e a cadência de follow-up.
- Tire screenshot dos fluxos de avaliação de troca, pré-aprovação de financiamento e compra online. Uma proposta de crédito pode gerar uma consulta rígida, então obtenha aprovação explícita e prefira a pré-qualificação.
- Para serviços, agende um horário real apenas se o usuário precisar de um.

## Regras que Limitam a Cópia

- **Regras da FTC sobre publicidade automotiva:** a CARS Rule da FTC foi anulada pelo Quinto Circuito em 27 de janeiro de 2025, antes de entrar em vigor, mas a FTC ainda aplica a Seção 5 contra preços enganosos, taxas adicionais indevidas e alegações de financiamento, e vários estados têm regras próprias sobre preços anunciados e oferecidos. Confira a orientação atual antes de copiar a linguagem de preço.
- **Leis estaduais de publicidade de concessionárias** muitas vezes exigem divulgações específicas para preços, taxas e incentivos anunciados.
- **Truth in Lending (Regulation Z) e Consumer Leasing Act (Regulation M):** anúncios de parcelas e de leasing acionam exigências de divulgação.
- **As regras de co-op das OEMs** limitam o que as concessionárias podem dizer e mostrar se quiserem o reembolso.
- **Leis de venda direta:** alguns estados restringem a venda direta pelas montadoras, o que limita a cópia de modelos diretos de EV.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Famílias de páginas de modelo, versão e cidade que ranqueiam em buscas locais de compra | **programmatic-seo** |
| Um processo rápido de resposta a leads por ligação, mensagem e e-mail | **revops**, **sms** |
| Lembretes e promoções de serviços que trazem os proprietários de volta | **emails**, **sms** |
| Pedidos de review após vendas e serviços | **referrals** |
| Um programa de indicação para proprietários | **referrals** |
| Eventos de test drive e para proprietários | **events** |
| Anúncios de estoque e serviços atrelados ao estoque ao vivo | **ads** |

## Métricas a Perguntar

- **Leads por veículo em estoque** e taxa de lead para venda
- **Velocidade de resposta ao lead:** minutos até a primeira resposta
- **Dias de giro:** quanto tempo o estoque fica parado
- **Custo por venda** por origem (marketplaces, busca paga, social)
- **Retenção em serviços:** parcela dos compradores que voltam para a revisão
- **Ordens de reparo pagas pelo cliente:** receita de serviços por mês
