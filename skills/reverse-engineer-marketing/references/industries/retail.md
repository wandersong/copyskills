# Varejo: Pacote de Teardown

Carregue este pacote quando o alvo vende por lojas físicas, sozinho ou junto com o online: redes de lojas, varejistas omnichannel e varejo franqueado. O crescimento aqui vem de abrir as lojas certas, enchê-las e conectar o comportamento online e em loja por meio de fidelidade e busca local.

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

- Um localizador de lojas com muitas unidades e uma página por loja (`/stores/<city>`, `/locations/<state>/<city>`).
- "Compre online e retire na loja", consultas de estoque da loja ou "em estoque na sua loja" nas páginas de produto.
- Um programa de fidelidade e um app mobile com link no site.
- Vagas para gerentes de loja, gerentes regionais e cargos de imóveis ou seleção de pontos.
- Para franquias: uma página `/franchise` ou "Seja dono de uma franquia".
- `teardown.mjs detect <domain>` sinaliza localizadores de lojas e famílias de páginas de unidades.

## O Que Impulsiona o Crescimento Aqui

- **Aberturas de lojas:** novas unidades são a principal alavanca de crescimento, então o número de lojas ao longo do tempo é a curva de crescimento. O ritmo, as regiões e os formatos (formato pequeno, outlet) importam.
- **Vendas nas mesmas lojas:** o crescimento nas lojas existentes vem de tráfego e do tamanho da cesta, impulsionados por promoções, sortimento e fidelidade.
- **Busca local:** os compradores buscam "perto de mim". Páginas de lojas, Perfis da Empresa no Google e estoque local decidem quem recebe a visita.
- **Fidelidade e o app:** os dados de fidelidade impulsionam ofertas personalizadas e visitas recorrentes. Instalações do app e cadastros de fidelidade são movimentos-chave.
- **Franquias:** o crescimento pode ser venda de franquias, então o funil de recrutamento de franqueados é um segundo motor de marketing.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Número de lojas ao longo do tempo | O localizador de lojas e suas capturas arquivadas; `teardown.mjs sitemap-growth <domain>` nas páginas de unidades | Ritmo de aberturas e regiões. Cada lote de aberturas vira um movimento |
| ★ Aberturas de lojas em vagas | Vagas para a equipe de novas lojas, por cidade, datadas | Aberturas antes de serem anunciadas |
| Qualidade das páginas de unidades | Uma amostra de páginas de lojas: horários, estoque, eventos, schema | O motor de SEO local (veja **schema**) |
| Perfis da Empresa no Google | Número de reviews, notas e taxa de resposta por unidade, pela API oficial do Google Places ou manualmente | Reputação local por loja; nunca use um scraper do Maps |
| Cadência do encarte semanal | A página do encarte ou de ofertas e seu arquivo | O calendário de promoções e a profundidade de desconto; promoções viram movimentos |
| Programa de fidelidade | A página de fidelidade e suas versões arquivadas | Estrutura de recompensas e quando mudou |
| Ranking e reviews nas lojas de apps | Páginas da App Store e do Google Play (veja **aso**) | O quanto empurram o app e como é recebido |
| Anúncios de estoque local | Resultados do Google Shopping com rótulos "na loja" | Se empurram a retirada em loja pela busca |
| ★ Fechamentos de lojas | Capturas do localizador e tabelas do Item 20 do FDD | Os fechamentos se escondem atrás do número líquido de lojas; aberturas e fechamentos brutos mostram o ritmo real |
| ★ Rede de retail media | Uma página de "mídia" ou "anuncie conosco" voltada a marcas | Se operam um negócio de retail media, que financia descontos |
| Eventos e experiências em loja | Páginas de eventos das lojas e posts sociais | Geradores de tráfego além do preço |
| ★ Franchise disclosure documents | A página de franquias, além do FDD de bases estaduais de franquias (Califórnia, Wisconsin, Minnesota e outros os publicam) | Declarações de desempenho financeiro do Item 19 (se incluídas), número de unidades e aberturas e fechamentos por ano (Item 20) e taxas. Números reais, muitas vezes de anos atrás |
| Notícias de imóveis e expansão | Imprensa, notícias locais sobre novos aluguéis, vagas de imóveis | Para onde vão a seguir |

## Entrando por Dentro

Com aprovação, sob a identidade real do usuário:
- **Cadastro de fidelidade:** entre com a caixa de entrada dedicada. Registre a oferta de boas-vindas, as regras de pontos e a cadência de e-mails e pushes.
- **App:** instale, tire screenshot do onboarding, dos pedidos de permissão (localização, notificações) e da primeira oferta.
- **Compre online e retire na loja:** dentro do orçamento, teste o fluxo e a experiência de retirada.
- **Visita à loja:** se o usuário ou a equipe dele visitar presencialmente, fotografe exposições públicas apenas onde a política da loja permitir. Anote sinalização, QR codes e convites de fidelidade no caixa.
- Não fotografe funcionários nem clientes e não interrogue a equipe da loja sob falsos pretextos.

## Regras que Limitam a Cópia

- **Preços e promoções:** preços "de" e alegações de promoção devem seguir a orientação da FTC e a lei estadual sobre preços de referência. Consulte um advogado antes de copiar alegações.
- **Fidelidade e dados:** as leis estaduais de privacidade (CCPA e CPRA na Califórnia e outras) cobrem dados de fidelidade e avisos de incentivos financeiros. Copie o programa com os avisos.
- **SMS e push do app:** as regras do TCPA se aplicam a mensagens de marketing.
- **Venda de franquias:** a FTC Franchise Rule exige um documento de divulgação e alguns estados exigem registro. O marketing de franquias de um concorrente não pode ser copiado sem as mesmas divulgações.
- **Acessibilidade:** os tribunais dos EUA aplicaram o ADA a sites e apps de varejo, e ações de acessibilidade contra varejistas são comuns. Construa conforme o WCAG; consulte um advogado.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Família de páginas de lojas e unidades | **programmatic-seo**, **schema** |
| Programa de reviews locais por unidade | **referrals** |
| Programa de fidelidade e seus fluxos de e-mail | **emails**, **offers** |
| Investida de instalação do app e onboarding | **aso**, **onboarding** |
| Calendário de promoções e eventos | **marketing-plan**, **events** |
| Lançamentos de inauguração por loja | **launch**, **public-relations** |
| Ofertas por SMS com opt-in em conformidade | **sms** |

## Métricas a Perguntar

- **Crescimento das vendas nas mesmas lojas:** crescimento de vendas em lojas abertas há mais de um ano.
- **Tráfego e conversão nas lojas:** visitas por loja e parcela das visitas que compram.
- **Cesta média:** gasto por transação.
- **Penetração da fidelidade:** parcela das vendas vinda de membros do programa.
- **Parcela online para loja:** parcela dos pedidos online retirados na loja e visitas à loja impulsionadas pelo online.
- **Maturação de novas lojas:** meses para uma nova loja atingir a meta de vendas.
- **Ações de busca local:** ligações, pedidos de rotas e visitas vindos dos Perfis da Empresa por loja.
