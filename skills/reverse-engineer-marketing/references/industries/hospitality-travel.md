# Hotelaria e Turismo: Pacote de Teardown

Carregue este pacote para hotéis, aluguéis de temporada, restaurantes e redes, marcas de viagens e operadoras de turismo. O crescimento aqui é uma disputa com intermediários: agências de viagens online (OTAs), metabuscadores e apps de delivery controlam boa parte da demanda, então a pergunta central é como uma marca conquista reservas diretas sem perder o alcance que essas plataformas trazem.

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

- Um motor de reservas, widget de reserva ou botão "Peça online" como principal chamada para ação.
- Ferramentas de reservas no código-fonte da página ou como CNAMEs em subdomínios `book.`, `reservations.`, `order.`, visíveis pelo `teardown.mjs stack` e `teardown.mjs dns` (motores de reservas de hotéis, plataformas de reservas de restaurantes e de pedidos online).
- Páginas de unidades com endereços, cardápios, quartos ou datas de passeios; schema para hotéis, restaurantes ou eventos.
- Páginas de programa de fidelidade e mensagens de "Reserve direto".
- `teardown.mjs detect <domain>` sinaliza esses itens em conjunto como hotelaria ou turismo.

## O Que Impulsiona o Crescimento Aqui

- **Mix de direto vs. terceiros.** Cada reserva por uma OTA ou app de delivery custa uma comissão. Uma migração para reservas diretas muitas vezes é a verdadeira história de crescimento, mesmo quando a demanda total está estável.
- **Metabuscadores e o Google importam.** Marcas de hotéis e viagens competem no Google Hotels, em metabuscadores e nos Perfis da Empresa no Google. Rankings, tarifas exibidas ali e reviews impulsionam os cliques.
- **Reviews e fotos convertem.** As notas em plataformas de viagens e reviews decidem se uma listagem chega a ser clicada.
- **Sazonalidade e eventos.** A demanda segue estações, feriados e eventos locais. Compare um mês com o mesmo mês do ano anterior.
- **Fidelidade e visitas recorrentes.** Para redes e restaurantes, o app de fidelidade e o CRM impulsionam a frequência de retorno, que é onde mora a margem.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Ofertas de reserva direta ao longo do tempo | `teardown.mjs history <url>` e `teardown.mjs hero <url>` na home e na página de reservas, para "melhor tarifa", tarifa de membro ou vantagens só para reserva direta | Quando passaram a empurrar reservas diretas; cada mudança vira um movimento no moves.csv |
| ★ Checagens pontuais de paridade tarifária | Compare o preço do mesmo quarto e data no site deles (deslogado e logado), nas principais OTAs e no Google Hotels | Se mantêm paridade pública e só cobrem a oferta com uma tarifa de membro restrita ao login, a forma usual de contornar cláusulas de paridade |
| ★ Links gratuitos de reserva do Google e metabuscadores | A propriedade deles no Google Hotels e no Google Vacation Rentals; "Reserve com o Google" em listagens de restaurantes | Se o motor de reservas próprio aparece ao lado das OTAs no Google |
| ★ Markup em apps de delivery | Os mesmos itens do cardápio no site próprio de pedidos vs. nos apps de delivery | Se precificam mais alto nos apps de delivery para empurrar os pedidos próprios |
| Histórico de unidades e inaugurações | `teardown.mjs sitemap-growth <domain>` para páginas de unidades, além de listas de unidades arquivadas | Aberturas e fechamentos por data; cada abertura vira um movimento |
| Presença em OTAs e apps de delivery | As listagens deles nas principais OTAs, metabuscadores e apps de delivery | De quais intermediários dependem e quais abandonaram |
| Volume e notas de reviews | Plataformas de reviews de viagens e notas do Google por APIs oficiais ou verificações manuais, não por scrapers do Maps | Demanda e sentimento dos hóspedes por unidade; picos de reviews viram movimentos |
| Mudanças no programa de fidelidade | Páginas de fidelidade arquivadas e histórico de versões na loja de apps | Novos níveis, mudanças de pontos e lançamentos de apps; mudanças datadas viram movimentos |
| Mudanças de preço de cardápio ou pacotes | `teardown.mjs history <url>` em páginas de cardápio, quartos ou passeios | Movimentos de preço e ofertas por tempo limitado |
| Anúncios pagos | `teardown.mjs sc-ads`, bibliotecas de anúncios e presença de anúncios em metabuscadores | Gasto sazonal, segmentação por destino e ofertas promocionais |
| Conteúdo de criadores e UGC | Coletas do ScrapeCreators no TikTok, Instagram e YouTube pela marca e pelas unidades | Demanda impulsionada por criadores, muitas vezes o principal canal de restaurantes e experiências |
| Captura de e-mail e SMS | Popups e formulários de cadastro no site | A oferta usada para construir a lista direta |
| ★ Calendário de eventos e sazonal | Banners arquivados da home e páginas de eventos | Como preenchem as baixas temporadas e as noites fracas |
| Parcerias | Parcerias com companhias aéreas, cartões de crédito e órgãos locais de turismo, com datas | Canais de co-marketing que trazem viajantes |

## Entrando por Dentro

- **Entre no programa de fidelidade e na lista de e-mail** com aprovação, sob a identidade real do usuário, e registre cada mensagem por dia e oferta por 30 a 60 dias.
- **Percorra o fluxo de reserva ou de pedido** até a etapa final de confirmação e pare ali. Tire screenshot de taxas, adicionais, upsells (upgrades de quarto, passeios adicionais, sobremesas) e termos de cancelamento. Compare o total da primeira tela com o total no checkout, que é onde as regras de divulgação de taxas pegam.
- **Instale o app de fidelidade ou de pedidos** e anote a oferta do primeiro pedido e a cadência de push.
- **Salvaguardas:** nunca conclua uma reserva ou um pedido que o usuário não vai usar. Uma falta custa a um hotel pequeno um quarto e a um restaurante uma mesa. Só reserve se o usuário realmente pretende se hospedar ou comer e cancele dentro do prazo gratuito se os planos mudarem.

## Regras que Limitam a Cópia

- **Exibição de preços e taxas:** a Rule on Unfair or Deceptive Fees da FTC, em vigor desde 12 de maio de 2025, exige que hotéis, aluguéis de temporada e as plataformas que os vendem mostrem antecipadamente o preço total, incluindo taxas obrigatórias como resort fees. Alguns estados (a Califórnia, por exemplo) têm leis de preço all-in mais amplas, e a UE e o Reino Unido têm suas próprias regras de exibição de preços.
- **Cláusulas de paridade tarifária:** os contratos das OTAs podem limitar como uma propriedade precifica reservas diretas. Na UE, o Digital Markets Act proíbe as cláusulas de paridade do Booking.com (desde o fim de 2024) e alguns países as restringiram antes; em outros lugares elas ainda aparecem nos contratos. Confira os contratos das OTAs do próprio usuário antes de copiar uma tática de preço.
- **Reviews:** a regra da FTC sobre reviews de consumidores proíbe reviews falsas e incentivos atrelados ao sentimento de uma review. As plataformas vão além: muitas, incluindo o Google e o Tripadvisor, proíbem qualquer incentivo por uma review e o review gating. Copie o timing do pedido, não o incentivo.
- **Álcool e alimentos:** regras de publicidade de álcool e de rotulagem de alérgenos limitam o copy de cardápios e promoções.
- **Aluguéis de curta temporada:** muitas cidades exigem registro e limitam as listagens.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Uma tarifa de membro ou vantagem de reserva direta promovida na página de reservas | **offers**, **cro** |
| Um programa de fidelidade construído em torno de visitas recorrentes | **referrals**, **emails** |
| Páginas de unidades com conteúdo local, cardápios e schema | **programmatic-seo**, **schema** |
| Um programa de criadores para criadores locais de gastronomia ou viagens | **influencer-marketing** |
| Campanhas sazonais e de eventos para preencher períodos fracos | **events**, **emails** |
| Uma oferta de captura de e-mail e SMS no site | **popups**, **sms** |
| Um fluxo de pedido de review após toda estadia ou refeição | **referrals** |

## Métricas a Perguntar

- **Parcela de reservas diretas:** reservas ou pedidos por canais próprios vs. intermediários.
- **Custo de comissão por reserva:** taxas pagas a OTAs e apps de delivery.
- **Ocupação e RevPAR:** para hotéis, quartos preenchidos e receita por quarto disponível.
- **Couverts e ticket médio:** para restaurantes, clientes atendidos e gasto por cliente.
- **Taxa de visitas recorrentes:** hóspedes ou clientes que voltam em um período.
- **Nota e volume de reviews por unidade.**
- **Membros do programa de fidelidade e taxa de ativos:** membros que reservaram ou pediram recentemente.
