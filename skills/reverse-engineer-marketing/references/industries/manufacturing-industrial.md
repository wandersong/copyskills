# Manufatura e Indústria: Pacote de Teardown

Carregue este pacote para fabricantes, fornecedores industriais B2B, fabricantes de componentes e distribuidores. O crescimento aqui passa por engenheiros e compradores que especificam peças, por distribuidores e revendedores e por ciclos de venda longos, então a evidência está em catálogos, registros comerciais e parceiros de canal mais do que em anúncios.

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

- Catálogos de produtos com códigos de peças, fichas técnicas (spec sheets), datasheets e downloads de CAD (STEP, DWG)
- Páginas "Solicite uma cotação", "Encontre um distribuidor", "Onde comprar" e "Torne-se um revendedor"
- Certificações no rodapé ou na página institucional: ISO 9001, AS9100, registro ITAR, listagens UL
- Páginas de setores (aeroespacial, alimentos e bebidas, automotivo, médico) e páginas de aplicações
- Plataformas de CAD e catálogo (CADENAS PARTcommunity, TraceParts, listagens na Thomasnet) com link no site
- `teardown.mjs detect <domain>` sinaliza padrões de catálogo, RFQ e localizador de distribuidores

## O Que Impulsiona o Crescimento Aqui

- **Ser especificado ganha o pedido.** Um engenheiro que coloca um código de peça em um projeto cria anos de pedidos. Arquivos CAD, fichas técnicas e configuradores existem para ganhar esse momento.
- **Distribuidores e revendedores carregam boa parte do volume.** Adicionar um distribuidor, um território ou um programa de revendedores muitas vezes explica o crescimento melhor do que o marketing.
- **Feiras do setor ainda geram pipeline.** O tamanho do estande, a escolha da feira e lançamentos de produtos cronometrados com as feiras são movimentos datados e visíveis.
- **A intenção de busca é estreita e técnica.** Códigos de peças, materiais e especificações carregam alta intenção. Famílias de páginas por produto, material ou aplicação muitas vezes geram a maior parte do tráfego orgânico.
- **A capacidade limita o crescimento.** Novas fábricas, linhas e aquisições mostram onde se espera demanda.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Registros de importação dos EUA | Bases de bill of lading como a ImportYeti (gratuita) ou a Panjiva (paga) | Embarques marítimos para os EUA ao longo do tempo, os fornecedores no exterior e, para algumas empresas, os compradores. Frete aéreo, compras domésticas e embarcadores que pedem confidencialidade não aparecem. Mudanças de volume são movimentos no moves.csv |
| ★ Localizador de distribuidores e revendedores ao longo do tempo | Capturas do Wayback da página do localizador; conte as entradas por captura | Quando o canal cresceu e em quais regiões |
| ★ Downloads de CAD e fichas técnicas | Páginas de produto, plataformas de CAD, bloqueio de downloads por formulário | Se captam engenheiros como leads e como |
| Catálogo e famílias de páginas | `teardown.mjs site` e `teardown.mjs sitemap-growth` | Lançamento de páginas de produtos, materiais e aplicações por mês |
| Presença em feiras | Listas de expositores nos sites das feiras, a página de eventos deles | Quais feiras, com que frequência e lançamentos cronometrados com elas |
| Listagens em diretórios industriais | Thomasnet, GlobalSpec, diretórios de associações do setor | Posicionamento pago e categorias em que competem |
| ★ Presença em catálogos de distribuidores | Os códigos de peças deles nos grandes distribuidores de catálogo da categoria (Grainger, McMaster-Carr, MSC para MRO; Digi-Key, Mouser, Arrow para eletrônicos) | Quais distribuidores os têm em estoque, quando as listagens apareceram e quantos SKUs cada um carrega |
| ★ Contratos governamentais | USAspending.gov para adjudicações; SAM.gov para registros e oportunidades abertas | Adjudicações de contratos federais, datadas, com valores e o órgão comprador |
| ★ Patentes | Google Patents e o USPTO | Direção de produto, datada pelo depósito |
| Certificações adicionadas | Wayback da página de qualidade ou certificações | Novos mercados abertos (aeroespacial, médico, defesa) |
| Vagas para fábricas e territórios | Página de carreiras e portais de vagas | Novas fábricas, linhas, territórios de vendas e gerentes de canal |
| Cobertura em publicações do setor | Revistas do setor e o conteúdo patrocinado delas | Programas de conteúdo pago e PR de lançamento de produtos |
| Aquisições e novas instalações | Press releases, notícias locais, anúncios de desenvolvimento econômico estaduais | Expansão de capacidade e de mercado, datada |

## Entrando por Dentro

- **Nada de RFQs falsos.** Um pedido de cotação custa horas reais a uma equipe de vendas. Envie um apenas se o usuário realmente precisar da peça.
- Baixe um arquivo CAD ou ficha técnica com bloqueio sob a identidade real do usuário, com aprovação, e depois registre o follow-up: quem liga, com que rapidez e o que enviam.
- Tire screenshot de configuradores de produtos e de como eles captam o lead.
- Cadastre-se nas páginas de programas de distribuidores ou revendedores apenas para ler termos que sejam públicos. Não se candidate como um revendedor falso.

## Regras que Limitam a Cópia

- **Controles de exportação:** ITAR e EAR limitam quais dados técnicos podem ser publicados ou enviados ao exterior. Não copie um play de download de CAD para itens controlados. Consulte um advogado.
- **Alegações de produto:** alegações de segurança, desempenho e certificação precisam de evidência. UL, CE e outras marcas têm regras de uso. Alegações "Made in USA" estão sujeitas à Made in USA Labeling Rule da FTC, que exige que todo ou virtualmente todo o produto seja feito nos EUA.
- **Acordos com distribuidores** podem restringir vendas diretas online ou preços, então a tática de venda direta ao comprador de um concorrente pode violar os termos de canal do próprio usuário.
- **Contratos governamentais:** os órgãos não endossam fornecedores, e muitos contratos têm cláusulas de publicidade que limitam citar o órgão ou usar o logo dele. Leia a cláusula antes de copiar uma alegação do tipo "confiado pela Força Aérea dos EUA".

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Famílias de páginas de produto, material e aplicação para buscas técnicas | **programmatic-seo** |
| Downloads de CAD e fichas técnicas com bloqueio e follow-up rápido de vendas | **lead-magnets**, **revops** |
| Um programa de distribuidores e revendedores com apoio de co-marketing | **co-marketing** |
| Lançamentos em feiras com contato pré-feira e follow-up pós-feira | **events**, **cold-email** |
| Listagens em diretórios e plataformas de catálogo | **directory-submissions** |
| Abordagem baseada em contas (ABM) para equipes de engenharia e compras | **prospecting**, **ads** |
| Cases de aplicação por setor | **sales-enablement**, **content-strategy** |

## Métricas a Perguntar

- **Pedidos de cotação (RFQs)** e taxa de cotação para pedido
- **Vitórias de especificação (spec-in):** projetos que citam a peça
- **Downloads de CAD** e taxa de download para oportunidade
- **Sell-through dos distribuidores:** o que os distribuidores vendem, não o que mantêm em estoque
- **Duração do ciclo de vendas** e taxa de vitória por setor
- **Receita por distribuidor** e número de distribuidores ativos
