# Plataformas de ecommerce: Shopify, WooCommerce e as demais

Carregue este arquivo quando a conversão for uma compra e a loja rodar em uma plataforma. Ele cobre o que de fato funciona em cada plataforma hoje, o que parou de funcionar recentemente (com datas, porque "meu rastreamento morreu" cada vez mais tem uma explicação de calendário) e a mecânica que vale para toda loja, seja qual for a plataforma.

## A mecânica que toda loja compartilha

O registro do pedido é a fonte da verdade. Tudo abaixo decorre de usá-lo direito.

- **A deduplicação é obrigatória, não opcional.** Quase toda configuração de ecommerce acaba com dois emissores para a mesma compra (um pixel de navegador e um evento de servidor, ou o canal nativo da plataforma e um app que alguém instalou). Os dois disparam, os dois contam, a receita dobra. Todo par de emissores deve compartilhar um ID de evento por compra (a Meta deduplica por `event_id` + nome do evento; o GA4, por `transaction_id`), ou um dos emissores precisa ser removido. Ao auditar contagem excessiva, faça o inventário dos emissores antes de mexer em qualquer tag.
- **A correção do valor é onde a confiança morre em silêncio.** Decida uma única vez se o valor reportado inclui impostos e frete, aplique isso de forma idêntica em todo emissor e confira a moeda. Lojas multimoeda podem reportar a moeda de apresentação do comprador a uma plataforma e a moeda da loja a outra, o que torna o ROAS errado nas duas direções ao mesmo tempo.
- **Os IDs dos itens precisam bater com o feed do merchant.** O remarketing dinâmico e as campanhas de Shopping cruzam os dados dos itens da compra com o feed de produtos. IDs que não correspondem (ID de variante enviado onde o feed traz o ID do produto-pai, ou vice-versa) quebram o cruzamento em silêncio; as campanhas seguem rodando com menos dados e nada dá erro.
- **As plataformas otimizam pelo funil, não só pela compra.** Visualização de item, adicionar ao carrinho e início do checkout alimentam os lances e o retargeting. Uma configuração só com compra funciona, mas subalimenta os algoritmos.
- **Reembolsos são uma assimetria, não uma configuração.** O Google Ads suporta ajustes de conversão (restate para reembolsos parciais, retract para totais; apenas gclid e gbraid, em até 54 dias da conversão e em até 7 dias para os lances os usarem, e uma conversão retratada nunca mais pode ser ajustada). O GA4 tem um evento `refund` padrão. A Meta não documenta nenhum mecanismo de reembolso. Quase ninguém liga nada disso, então "os reembolsos são ajustados em algum lugar?" é uma pergunta de auditoria legítima cuja resposta usual é não. As consequências estão em `discrepancies.md`.

## Shopify

### O calendário de descontinuações (confira isto primeiro em qualquer auditoria)

A Shopify removeu, nestas datas, os lugares onde as pessoas colaram código de rastreamento durante uma década, conforme verificado na própria documentação para desenvolvedores da Shopify:

| Data | O que parou |
|---|---|
| 1 fev. 2025 | Apps não podem mais criar script tags com escopo na página de status do pedido |
| 28 ago. 2025 | Script tags e Additional Scripts param nas páginas Thank you e Order status, **lojas Plus** |
| **26 ago. 2026** | A mesma parada para **todas as lojas restantes**, aplicada por atualização automática tenha o lojista migrado ou não |
| 1 out. 2026 | Apps não podem mais criar ou atualizar script tags da vitrine (os existentes continuam rodando até 1 mar. 2027) |
| 1 mar. 2027 | Script tags da vitrine param na própria vitrine (a próxima onda) |

A falha é silenciosa. O checkout funciona, a página de agradecimento renderiza, só as tags sumiram. **Qualquer loja Shopify cujo rastreamento de conversão "simplesmente parou" no fim de agosto de 2026 deve ser checada quanto a isso antes de qualquer outra coisa.** A checagem de um minuto é ver se a tag que sumiu morava nos Additional Scripts do checkout ou vinha de um app que personalizava as páginas do pedido. A maioria dos guias de rastreamento na internet ainda ensina o método morto, então um usuário seguindo um tutorial de aparência recente pode construir hoje uma configuração que já nasce quebrada.

### O que funciona agora

- **Os canais nativos, primeiro.** O canal Google & YouTube instala a Google tag, configura o rastreamento de conversão de compra e envia Enhanced Conversions com dados do checkout em hash. As compras ("Checkout completed" apenas) também são importadas de servidor para servidor pelo Data Manager do Google, deduplicadas contra a tag, e a importação liga automaticamente com o app. O canal Facebook & Instagram na configuração de compartilhamento de dados "Enhanced" ou "Maximum" envia as compras no lado do servidor via CAPI. Para uma loja cujos destinos são Google Ads e Meta, isso é completo, gratuito e mantido pela Shopify, e a recomendação honesta é começar por ele. Veja `server-side.md` para as outras opções e para quando uma ferramenta de terceiros merece a mensalidade (outros destinos, profundidade de funil, controle de parâmetros, necessidades de agência com várias lojas).
- **Web pixels, para todo o resto.** Os custom pixels são adicionados no admin em Settings, depois Customer events, e assinam eventos padrão (`page_viewed`, `product_viewed`, `product_added_to_cart`, `checkout_started`, `checkout_completed`). Os apps distribuem app pixels pela mesma API. Esta é a única forma suportada de rodar o seu próprio código de rastreamento no checkout e nas páginas do pedido.
- **Conheça o sandbox antes de depurá-lo.** Os pixels rodam em sandbox (custom pixels em um sandbox permissivo, app pixels em um estrito), com acesso controlado às APIs do navegador. Scripts que presumem acesso total à página podem se comportar de forma diferente dentro de um pixel do que se comportavam em um tema. Quando uma tag se comporta mal em um pixel, consulte a documentação de instalação específica de pixels da plataforma antes de presumir que a tag está errada.
- **Os eventos de checkout são confiáveis.** O `checkout_completed` dispara no próprio fluxo de pedido da plataforma, então a regra de disparar no sucesso confirmado é satisfeita por construção. O problema de geração de leads de inferir o sucesso não existe aqui.

### Auditando uma loja Shopify

1. Date a quebra contra o calendário acima.
2. Faça o inventário dos emissores: canais nativos conectados, app pixels instalados, custom pixels definidos, qualquer código legado de tema. A contagem excessiva na Shopify quase sempre é dois destes disparando para a mesma compra sem deduplicação.
3. Confira as configurações de valor por emissor (impostos e frete dentro ou fora, moeda de apresentação versus moeda da loja).
4. Verifique com um pedido de teste real de baixo valor, se a política permitir, ou com as superfícies de teste da plataforma, e reembolse-o depois (observando que o reembolso não chegará à Meta).

## WooCommerce

### Dois checkouts, dois comportamentos

O WooCommerce hoje distribui duas arquiteturas de checkout, e o conselho de rastreamento precisa se bifurcar conforme a que a loja usa. O checkout clássico por shortcode renderiza por templates PHP e dispara os hooks e eventos jQuery dos quais uma década de plugins depende. O checkout Blocks (padrão para novas instalações desde o WooCommerce 8.3) renderiza por React e não dispara muitos deles, o que quebra em silêncio plugins de rastreamento mais antigos e listeners jQuery caseiros. Uma loja que redesenhou o checkout e perdeu o rastreamento geralmente cruzou essa linha.

Mudanças de versão também importam aqui. O WooCommerce 10.9 (23 de junho de 2026) aproximou da hora de finalizar o pedido a criação de pedidos-rascunho da Store API. As notas do WooCommerce não dizem que isso quebrou algo, mas uma integração que esperava que um pedido existisse cedo no checkout poderia deixá-lo passar (inferido). Quando o rastreamento de um site WooCommerce parar, pergunte o que foi atualizado naquela semana; a resposta muitas vezes está no changelog.

### O que funciona agora

- **Acople-se ao pedido, não à página.** Os hooks de pedido do lado do servidor (`woocommerce_payment_complete` e, como companheiro do lado da página, `woocommerce_thankyou`) disparam independentemente de qual checkout renderiza. Tudo que depende deles sobrevive às duas arquiteturas e a qualquer redesenho do front-end. Esta é a forma mais pura de ler o registro do pedido.
- **Proteja a página de agradecimento.** A URL de agradecimento é atualizada, salva nos favoritos e revisitada. O padrão de nível de produção é gravar um sinalizador de rastreado na meta do pedido na primeira vez que o rastreamento dispara para ele e checá-lo antes de disparar de novo, para que cada pedido conte exatamente uma vez. Qualquer tag baseada na página de agradecimento sem essa proteção conta em excesso.
- **O caminho dos plugins.** Existem plugins oficiais da plataforma para Google e Meta, e plugins independentes (o Conversion Bridge é um exemplo atual de múltiplas integrações, abrangendo WooCommerce, Easy Digital Downloads e dezenas de plugins de formulário e de associação) cuidam da detecção e do envio em todo o ecossistema WordPress. A cobertura server-side difere por plugin e muda entre versões, então verifique na documentação atual o que um dado plugin realmente envia no lado do servidor em vez de presumir. As mesmas regras de hook de pedido e deduplicação valem para o que quer que o plugin entregue.
- **O cache é um modo de falha real.** Um cache de página agressivo pode servir marcação obsoleta de checkout e de agradecimento que quebra o rastreamento dinâmico. Quando o rastreamento funciona logado e falha deslogado, suspeite do cache.
- O **Easy Digital Downloads** segue a mesma forma, com os próprios hooks (`edd_update_payment_status` para o ciclo de vida do pedido, `edd_refund_order` para reembolsos).

### Auditando uma loja WooCommerce

1. Qual checkout, clássico ou Blocks? Tudo o que vem depois depende disso.
2. O que foi atualizado recentemente (núcleo do WooCommerce, o plugin de rastreamento, o tema)?
3. De onde se origina o evento de compra: um template de página, um plugin ou um hook de pedido? O rastreamento originado na página recebe as checagens de disparo duplo e de cache; o originado em hook precisa sobretudo das checagens de deduplicação e de valor.
4. O mesmo inventário de emissores e as mesmas checagens de valor da Shopify.

## Outras plataformas, em resumo

- **BigCommerce, Squarespace Commerce, Wix Stores** e carrinhos hospedados semelhantes variam quanto ao acesso a scripts e às integrações nativas que oferecem, e seus detalhes mudam com frequência suficiente para que este arquivo não tente congelá-los. Aplique a mecânica compartilhada acima (identifique o momento de pedido confirmado que a plataforma expõe, faça o inventário dos emissores, deduplicação, correção do valor), confira a documentação atual da plataforma para ver sua superfície de rastreamento suportada e trate qualquer campo de colar o ID de um pixel como lado do navegador, com todas as perdas de sempre.
- **Lojas feitas sob medida** são o caso mais limpo, não o mais difícil. O back-end já conhece o pedido; envie as conversões a partir do webhook ou handler de confirmação do pedido, pelas APIs das plataformas ou por um contêiner server-side (`server-side.md`), anexe os click IDs capturados na chegada e deduplique contra qualquer pixel de navegador que também dispare. A regra de disparar no sucesso confirmado é trivialmente satisfeita e não há plataforma no caminho.
