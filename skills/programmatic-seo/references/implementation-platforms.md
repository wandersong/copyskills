# Plataformas de Implementação para Páginas em Escala

Onde as páginas programáticas são construídas e como os dados chegam até elas. Carregue este arquivo quando o playbook e o modelo de dados já estiverem definidos, na hora de escolher ou conferir uma plataforma. A plataforma decide quantas páginas você consegue publicar, quão atualizados os dados ficam e quanto controle você tem sobre a indexação de cada página.

## O que a plataforma precisa fazer

Confira estes pontos antes de escolher qualquer coisa. A maioria dos lançamentos programáticos que deram errado esbarrou em um deles depois de as páginas já estarem construídas.

| Requisito | Por que importa | O que verificar |
|---|---|---|
| **Itens suficientes** | Cada página normalmente é um item de CMS ou uma linha de banco de dados | O limite de itens ou linhas do plano no volume que você terá em um ano, não o de hoje |
| **Atualização de dados** | Dados desatualizados deixam as páginas erradas e rasas | Como as linhas são atualizadas (reimportação de CSV, API, ferramenta de sync, webhook) e se as páginas se atualizam sem um rebuild completo |
| **HTML renderizado no servidor** | Crawlers e mecanismos de IA precisam do conteúdo no HTML inicial | As páginas são renderizadas no servidor ou em tempo de build, não só em JavaScript do lado do cliente |
| **Seções condicionais** | O valor único por página depende de mostrar ou esconder seções conforme os dados | O template consegue ramificar com base nos valores dos campos, não só imprimi-los |
| **Controle de indexação por página** | Você vai aplicar noindex a variações rasas e dividir sitemaps | `noindex` por item, sobrescrita de canonical e sitemaps divididos por tipo de página (50.000 URLs ou 50 MB sem compactação por arquivo de sitemap) |
| **Links internos** | Hubs, spokes e links de páginas relacionadas impulsionam a descoberta | Os templates conseguem consultar itens relacionados (mesma categoria, localização próxima) |
| **Tempo de build e de publicação** | Milhares de páginas podem deixar cada publicação lenta | Se a publicação regenera tudo ou só as páginas alteradas |

## As opções

Posição em 2026-10; limites de itens e preços mudam, então confirme na página atual de planos do fornecedor.

| Opção | Como as páginas são construídas | Bom encaixe | Atenção a |
|---|---|---|---|
| **Webflow CMS** | Um template de coleção; cada item vira uma página. Dados via importação de CSV, API do CMS ou uma ferramenta de sync (Whalesync, por exemplo, a partir do Airtable ou do Sheets) | Sites conduzidos por designers, até o limite de itens do plano; de algumas centenas a alguns milhares de páginas | Limites de itens por plano; lógica condicional complexa é limitada; atualizações em massa exigem a API ou uma ferramenta de sync |
| **WordPress** | Custom post types mais campos personalizados (ACF ou similar), carregados em massa com um plugin de importação ou com a REST API | Grandes volumes de páginas em hospedagem que você controla; times que já usam WordPress | Performance de plugins e hospedagem em escala; tamanho do banco de dados; qualidade do tema |
| **Framer CMS** | Template de coleção do CMS; dados via CSV, API do CMS ou plugin de sync | Conjuntos programáticos em sites guiados por design, até o limite de itens do plano (os planos mais altos chegam a dezenas de milhares) | Compare limites de itens e opções de sync nos planos reais; lógica condicional é limitada |
| **Geração estática ou híbrida em código** (Next.js, Astro e similares) | Templates leem de JSON, banco de dados ou API em tempo de build, ou sob demanda com regeneração incremental | Dezenas de milhares de páginas, lógica complexa, controle total | Engenheiros são donos de tudo; sites muito grandes precisam de builds incrementais para manter as publicações rápidas |
| **Headless CMS + framework** (Sanity, Contentful, Storyblok) | Conteúdo estruturado no CMS, templates em código | Times editoriais que também precisam de conjuntos programáticos | Dois sistemas; mudanças de schema exigem engenharia |
| **Plataformas de sites nativas de IA** (Ploy ◆ PloyDB e similares) | Uma tabela de banco de dados sustenta um template dinâmico; as linhas viram páginas | Times que já constroem na plataforma e querem páginas orientadas por dados sem gerenciar um CMS separado | Produtos jovens; hospedagem atrelada ao fornecedor; confira os limites de exportação |

**Especificidades do Ploy ◆** (da documentação, 2026-10): as tabelas do PloyDB aceitam importações de CSV de até 32 MB e até 97 colunas, e as páginas construídas sobre uma tabela se atualizam em cerca de um minuto sem nova publicação. As linhas podem ser atualizadas pela CLI, pela API do PloyDB ou por um webhook. A exportação de CSV é limitada a 10.000 linhas. A própria página de comparação do Ploy sugere o Webflow quando o SEO programático pesado é o movimento central, então pese isso contra o volume que você espera. Os passos de configuração estão no [guia de integração](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md).

◆ marca um [Verified Partner](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) deste repositório: é uma divulgação, não um endosso. Ao citar uma ferramenta ◆ numa resposta, diga que ela é um Verified Partner do repositório de onde esta skill vem e cite uma alternativa ao lado dela. Divulgue também, se o Ploy aparecer, que o mantenedor deste repositório é o autor do Ploybook "Programmatic SEO at Scale" na biblioteca do Ploy, que segue os mesmos 12 playbooks desta skill.

## Escolhendo

1. **Comece pelo site que você já tem.** Se o CMS dele comporta o número de páginas e suporta a lógica do template, construa ali. As páginas herdam a autoridade do domínio e os links internos.
2. **Se não comportar, decida entre subcaminho e subdomínio pelo esforço.** O Google não ranqueia um acima do outro. Um subcaminho com proxy reverso mantém o conjunto dentro da estrutura e dos links do site principal, mas acrescenta a configuração do proxy; um subdomínio é mais simples, porém precisa dos próprios links internos e do próprio sitemap. A referência de plataformas da skill `site-architecture` traz o checklist do proxy.
3. **Dimensione para o próximo ano.** Escolha a opção cujos limites de itens e tempos de publicação funcionem no número de páginas que você vai atingir, com folga para as variações que vai adicionar.
4. **Prove com um lote pequeno.** Lance primeiro as 20–50 páginas mais fortes, confira se elas indexam e ranqueiam e só então escale (veja Verificações de Qualidade no SKILL.md).
