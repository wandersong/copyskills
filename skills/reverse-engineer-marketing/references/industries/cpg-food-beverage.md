# CPG, Alimentos e Bebidas: Pacote de Teardown

Carregue este pacote quando o alvo fabrica bens de consumo embalados vendidos principalmente por varejistas: supermercados, conveniência, farmácias, atacarejos e lojas de massa, além das versões online deles. O crescimento aqui é, antes de tudo, distribuição: conquistar espaço na prateleira, mantê-lo com velocidade de vendas e pagar por ambos com verba de trade e retail media.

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

- Um localizador de lojas ou página "Onde comprar", muitas vezes alimentado por um widget de localização de terceiros, e logos de varejistas na home.
- Páginas de produto com tabela nutricional, ingredientes e UPCs, mas com pouco ou nenhum checkout (ou uma pequena loja DTC ao lado do varejo).
- Links para páginas de produto em varejistas (Target, Walmart, Kroger, Whole Foods, Instacart, Amazon).
- Vagas de "gerente de categoria", "gerente de contas-chave", "broker" ou "trade marketing".
- `teardown.mjs detect <domain>` sinaliza localizadores de lojas e links de varejistas.

## O Que Impulsiona o Crescimento Aqui

- **Distribuição:** o crescimento vem em degraus, conforme a marca conquista novos varejistas, regiões e posições de prateleira. A contagem de "onde comprar" é a curva que importa mais do que o tráfego web.
- **Velocidade:** os varejistas mantêm os produtos que vendem por loja por semana. Promoções, degustações e retail media existem para elevar a velocidade, de modo que o espaço sobreviva ao próximo reset.
- **Verba de trade:** descontos, taxas de slotting e abatimentos promocionais pagos aos varejistas costumam ser a maior linha de marketing. Promoções frequentes de preço mostram para onde ela vai.
- **Retail media:** anúncios dentro de sites e apps de varejistas (Walmart Connect, Amazon Ads, Instacart, Kroger, Target Roundel) movem a prateleira digital.
- **Demanda de marca:** social, criadores, degustação e PR criam a atração que faz o comprador procurar o produto na loja. A busca pela marca e o burburinho social antecedem novas conquistas de varejistas.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Número de lojas ao longo do tempo | O localizador de lojas e suas capturas arquivadas | Crescimento da distribuição; cada salto vira um movimento datado na captura |
| ★ Anúncios de varejistas | Press releases, posts de fundadores no LinkedIn e X ("agora em 2.000 lojas da Target"), imprensa do setor | Conquistas de varejistas datadas, os verdadeiros pontos de inflexão. Afirmações de fundadores são "relatadas" |
| Lista de varejistas no site | Logos da home e a lista de varejistas em "Onde comprar" ao longo do tempo | Quais canais conquistaram e em que ordem |
| Anúncios de retail media | Listagens patrocinadas em sites de varejistas e no Instacart para os termos da categoria | Onde pagam pela prateleira digital |
| ★ Resets de prateleira e revisões de linha | O calendário de revisões de categoria dos varejistas na imprensa do setor e novos SKUs aparecendo nos sites de varejistas | As conquistas costumam cair no calendário de reset do varejista, então os degraus de distribuição se concentram nas datas de reset |
| Lançamentos de produtos e sabores | Páginas de produto e `teardown.mjs sitemap-growth <domain>` | Extensões de linha, que os varejistas muitas vezes pedem para os resets; movimentos datados |
| ★ Reviews e notas em varejistas | Notas exibidas nas páginas de produto da Walmart, Target e Amazon, ao longo do tempo | Um indicador de velocidade por varejista e programas de amostragem de reviews |
| Frequência de preço e promoção | Páginas de produto e encartes de varejistas, conferidos ao longo do tempo | Quanto da verba de trade vai para promoções de preço |
| Degustações e demonstrações | Páginas de eventos, posts sociais sobre degustações em loja, plataformas de amostragem | A ativação em loja pela qual pagam |
| Programas de criadores e UGC | Social, TikTok e páginas de links de criadores | O motor de demanda por trás da velocidade no varejo |
| Feiras do setor | Listas de expositores da Expo West, Expo East e Fancy Food Show | Quando investiram em distribuição e junto a quais compradores |
| Loja DTC | `teardown.mjs shopify <domain>` se estiver na Shopify | Se o DTC é um canal real ou uma amostra e fonte de dados |
| Contratação de categoria e brokers | Vagas, datadas | Expansão para novos canais ou regiões |

## Entrando por Dentro

Com aprovação, sob a identidade real do usuário:
- **Compre o produto** em um varejista e na loja DTC deles (dentro do orçamento). Anote embalagem, ofertas na embalagem, QR codes e encartes. QR codes na embalagem muitas vezes revelam a jogada de fidelidade ou de captura de dados.
- **Captura de e-mail:** assine e registre a série de boas-vindas e os cupons.
- **Reembolsos e cupons:** verifique apps de cashback e cupons digitais em apps de varejistas para a marca.
- Não contate compradores de varejistas nem brokers da marca fingindo ser um comprador e não compre nem mova produto de modo a distorcer os dados de vendas de uma loja.

## Regras que Limitam a Cópia

- **Regras de rotulagem da FDA (EUA):** tabela nutricional, listas de ingredientes, rotulagem de alérgenos e alegações são regulados. A FDA atualizou a alegação de conteúdo de nutrientes "healthy" em uma regra final em dezembro de 2024, e alegações de estrutura-função em suplementos exigem um aviso. Não copie uma alegação sem conferir as regras atuais.
- **Comprovação pela FTC:** alegações de sabor, sustentabilidade e "natural" precisam de evidência. Alegações "verdes" estão sujeitas aos Green Guides da FTC.
- **Álcool:** as regras do TTB regulam rótulos e publicidade nos EUA, o sistema de três camadas limita vendas diretas e as regras estaduais variam. As políticas de anúncios das plataformas também restringem a segmentação de álcool por idade e país. Consulte um advogado.
- **Contratos com varejistas:** os termos de slotting e promoção são contratos privados. Você vê o resultado (preço, posicionamento), não os termos.
- **Divulgação de criadores:** o Endorsement Guides da FTC se aplica a posts de criadores pagos e de produto cedido.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Programa de criadores e degustação para construir atração | **influencer-marketing**, **events** |
| Anúncios de lançamento em varejistas e PR | **public-relations**, **launch** |
| Localizador de lojas e páginas "onde comprar" para busca | **programmatic-seo**, **seo-audit** |
| Captura de e-mail com cupons e receitas | **emails**, **lead-magnets** |
| Formatos de conteúdo social que levam a visitas à loja | **social**, **video** |
| Kits e assinaturas DTC como amostra | **offers**, **pricing** |

## Métricas a Perguntar

- **ACV ou pontos de distribuição:** quantas lojas e quanto do mercado vende o produto.
- **Velocidade:** unidades por loja por semana, por varejista.
- **Taxa de verba de trade:** a verba de trade como parcela das vendas brutas.
- **ROAS de retail media:** vendas dos anúncios de retail media divididas pelo custo deles.
- **Lift de promoção:** unidades extras vendidas durante uma promoção em comparação com a base.
- **Taxa de recompra:** parcela de compradores que compram de novo, a partir de dados de painel ou de fidelidade.
- **Busca pela marca e share of voice social:** sinais de demanda que antecedem novas conquistas de varejistas.
