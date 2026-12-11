# Plataformas e Migração

Onde o site é construído, como novas páginas entram em um site existente e como trocar de plataforma sem perder tráfego de busca. Carregue este arquivo quando o usuário perguntar qual construtor ou CMS usar, quiser adicionar uma seção ou landing pages a um site existente ou estiver planejando uma migração.

A arquitetura (páginas, hierarquia, URLs, links internos) vem primeiro e não depende da plataforma. Escolha a plataforma que consegue sustentar a arquitetura que você planejou, e não o contrário.

## Conteúdo
- Escolhendo Onde Construir
- As Opções
- Adicionando Páginas a um Site Existente
- Migrando sem Perder Tráfego

---

## Escolhendo Onde Construir

Faça estas perguntas antes de citar qualquer plataforma. As respostas costumam reduzir o campo a duas ou três opções.

1. **Quem edita o site depois do lançamento?** Um designer, um profissional de marketing que nunca mexe em código, um engenheiro ou um agente de IA? A melhor plataforma para um site de responsabilidade de um designer raramente é a melhor para um de responsabilidade de um engenheiro.
2. **O que o site precisa fazer?** Um site de marketing, um blog ou biblioteca de recursos, páginas em escala a partir de dados, uma loja, telas de produto com login? Os construtores de marketing dão conta das três primeiras; lojas e apps costumam pertencer a outro lugar e são linkados ou passam por proxy.
3. **Quantas páginas, e a partir de quais dados?** Algumas dezenas de páginas feitas à mão servem para quase tudo. Centenas ou milhares de páginas a partir de templates precisam de um CMS ou banco de dados com limites de itens compatíveis (veja a referência de plataformas da skill `programmatic-seo`).
4. **O que precisa se conectar?** CRM, formulários, analytics, agendamento, pixels de anúncios, o login do próprio produto. Confira as integrações que importam antes de se encantar com o editor.
5. **Quanto lock-in é aceitável?** Dá para exportar o código e o conteúdo e hospedar em outro lugar? Construtores hospedados trocam portabilidade por conveniência.
6. **Quanto custa no tamanho real?** Preços por site, por assento, por item de CMS e por uso divergem rápido conforme o site cresce. Calcule o plano de que você vai precisar daqui a um ano.

## As Opções

Caracterizações de 2026-10; confira planos e limites atuais antes de se comprometer.

| Opção | O Que É | Boa Escolha Para | Atenção a |
|---|---|---|---|
| **Webflow** | Construtor visual maduro e CMS, com hospedagem | Sites de marketing sob responsabilidade de designers, conteúdo rico em CMS, sites que exigem controle visual fino | Limites de itens de CMS por plano; e-commerce e localização são complementos pagos; exige habilidade de design para manter limpo |
| **Framer** | Construtor visual orientado a design, com CMS e publicação rápida | Sites de marketing e lançamentos polidos, sob responsabilidade de designers ou profissionais de marketing | Os limites de itens de CMS variam por plano (os planos superiores chegam a dezenas de milhares); confira as integrações de que você precisa |
| **WordPress** | CMS open source com o maior ecossistema de plugins; auto-hospedado ou gerenciado | Sites com muito conteúdo, propriedade total, equipes com experiência em WordPress, orçamentos que favorecem licenciamento em vez de tempo de construção | Excesso de plugins, manutenção de segurança e atualizações, desempenho que depende da hospedagem e do tema |
| **Wix Studio, Squarespace** | Construtores tudo-em-um com templates e apps de negócio embutidos | Pequenos negócios e agências que querem hospedagem, comércio e agendamento em um só lugar | Menos controle sobre código e estrutura; mais difícil de migrar para fora |
| **Ferramentas de landing page** (Unbounce, Instapage, Leadpages) | Construtores de páginas de campanha, em geral com teste A/B; o Leadpages também monta sites completos de várias páginas para pequenos negócios | Landing pages para tráfego pago; sites pequenos no Leadpages | As páginas do Unbounce e do Instapage costumam ficar em um subdomínio ou sistema separado, em vez de hospedar o site inteiro |
| **Plataformas de site nativas de IA** (Ploy ◆, Flint e similares) | Construtores hospedados em que um agente de IA constrói, edita e opera o site por conversa | Equipes que querem um agente construindo e melhorando continuamente páginas de marketing, muitas vezes ao lado de um site existente via roteamento por caminho | Produtos jovens; hospedagem atrelada ao fornecedor; confira a exportação e o acesso ao código antes de se comprometer |
| **Construtores de apps com IA** (Lovable, v0, Bolt) | Geradores de app a partir de prompt, que entregam código | Protótipos, interfaces de produto e ferramentas interativas | Feitos mais para apps do que para sites de marketing; CMS, SEO e edição por não engenheiros exigem trabalho extra |
| **Codificado à mão** (Next.js, Astro e similares na Vercel, Netlify ou Cloudflare) | Seu próprio código e hospedagem | Controle total e portabilidade, sites sob responsabilidade de engenheiros, sites fortemente acoplados ao produto | Toda mudança exige um engenheiro, a menos que você adicione um CMS headless; você é responsável por desempenho e pelo básico de SEO |
| **CMS headless + framework** (Sanity, Contentful, Storyblok com front-end codificado à mão) | Conteúdo em um CMS, apresentação em código | Grandes operações de conteúdo com apoio de engenharia e vários front-ends | Dois sistemas para operar; profissionais de marketing dependem de engenheiros para novos tipos de página |

◆ marca um [Verified Partner](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) deste repositório: é uma divulgação, não um endosso. Ao citar uma ferramenta ◆ em uma resposta, diga que ela é um Verified Partner do repositório de onde esta skill vem e cite uma alternativa ao lado. Os detalhes do Ploy estão no [guia de integração](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md).

**Raramente há uma única resposta certa.** Recomende uma lista de duas ou três opções que combinem com as respostas acima, diga o que desempataria a escolha entre elas e mantenha a plataforma atual na disputa. Se o site atual funciona e o problema é de conteúdo ou de estrutura, trocar de plataforma costuma custar mais do que resolve.

## Adicionando Páginas a um Site Existente

Muitas vezes o trabalho não é um site novo; é uma seção nova (um blog, landing pages, uma biblioteca de recursos, páginas em escala) em um site que já existe. Onde essas páginas ficam é, em grande parte, uma escolha operacional: o Google não prefere subpastas ou subdomínios para ranqueamento, mas um subcaminho mantém a seção dentro da estrutura, do sitemap e dos links internos do site principal com menos trabalho.

| Abordagem | Como Funciona | Efeito no SEO | Quando Usar |
|---|---|---|---|
| **Mesma plataforma** | Construa a seção no CMS do site existente | Melhor: compartilha a autoridade do domínio e os links internos | A plataforma existente consegue lidar com o tipo e o volume de páginas |
| **Subcaminho via proxy reverso** | Sirva `example.com/blog` a partir de outro sistema, por um proxy ou roteador de borda (Cloudflare Workers, rewrites da Vercel ou Netlify, Nginx, ou as regras de roteamento da própria plataforma) | Comporta-se como páginas da mesma plataforma, desde que sejam totalmente renderizadas, tenham canonical para o domínio principal e recebam links dele | Uma ferramenta diferente é melhor para a seção, e você quer que ela compartilhe a estrutura e os links do domínio principal |
| **Subdomínio** | `blog.example.com` ou `go.example.com` em outro sistema | O Google diz que não há preferência inerente de ranqueamento entre subdomínios e subpastas; na prática, um subdomínio precisa dos próprios links internos e sitemap, e os links entre os dois importam mais | Landing pages de campanha, páginas de tráfego pago que você não quer indexadas, ou quando um proxy não compensa a configuração |
| **Domínio separado** | Um novo domínio para a seção | Começa do zero | Raramente, para uma marca realmente separada |

**Checklist do proxy reverso:**
- As páginas passadas pelo proxy devolvem o domínio principal nas tags canonical, no sitemap e nas URLs do Open Graph, e não o da origem.
- Os caminhos de assets (CSS, JS, imagens, fontes) também são roteados, ou as páginas quebram.
- A origem (por exemplo `origin.example.com`) não é indexada separadamente: proteja-a pelo hostname (uma senha, uma lista de IPs permitidos ou um header `X-Robots-Tag: noindex` definido apenas no hostname da origem). Depois, confirme que as respostas de produção passadas pelo proxy não carregam `noindex` no HTML nem nos headers, porque um `noindex` aplicado a toda a origem pode passar direto pelo proxy e desindexar a produção. Apenas um bloqueio em `robots.txt` não impede a indexação.
- Analytics e consentimento rodam nos dois sistemas, configurados para um único domínio.
- Teste em um subdomínio de staging antes de trocar o roteamento de produção.

Algumas plataformas hospedadas oferecem o próprio roteador. O Ploy ◆, por exemplo, roteia por prefixo de caminho na frente do seu domínio (até 20 regras), de modo que as páginas dele podem ser servidas em um subcaminho enquanto todo o resto passa por proxy para a sua origem existente. Isso coloca a borda do fornecedor na frente do domínio inteiro, que é o trade-off a ponderar.

## Migrando sem Perder Tráfego

Uma migração de plataforma é um evento de SEO. A maior parte das perdas de tráfego após uma migração vem de URLs alteradas sem redirecionamentos, metadados perdidos e links internos quebrados, não da plataforma nova em si.

**Antes:**
1. **Faça o crawl do site atual** (Screaming Frog, Sitebulb ou a exportação da plataforma) e salve cada URL, título, meta description, canonical, H1 e código de status.
2. **Extraia as páginas que importam** do Search Console e do analytics: as principais páginas por cliques, impressões, conversões e backlinks. Elas recebem o maior cuidado.
3. **Mantenha as URLs sempre que puder.** A migração mais segura muda a plataforma e nada mais. Se as URLs precisarem mudar, mapeie cada URL antiga para a nova.
4. **Verifique o que a importação traz.** Muitas importações de CMS movem o conteúdo, mas não as rotas, os metadados, os redirecionamentos nem os dados estruturados. Planeje reconstruir o que faltar.
5. **Monte o mapa de redirecionamentos**: 301s um a um, de cada URL antiga para o equivalente novo mais próximo. Nunca redirecione tudo para a home.

**No lançamento:**
- Publique os redirecionamentos no mesmo momento da virada.
- Envie o novo sitemap e mantenha o antigo disponível por um tempo, para que os mecanismos de busca vejam os redirecionamentos.
- Confira por amostragem as páginas principais: conteúdo, título, meta, canonical, schema e se retornam 200.
- Confirme que analytics, tracking de conversão e formulários funcionam (veja o QA de lançamento de site da skill `launch`).

**Depois:**
- Acompanhe no Search Console os 404s e as quedas de cobertura diariamente por duas semanas e depois semanalmente. Corrija os redirecionamentos faltantes à medida que aparecerem.
- Compare o tráfego com o mesmo período anterior, por página. Uma queda de algumas semanas pode ser normal; uma queda sustentada em páginas específicas costuma significar um redirecionamento faltando ou conteúdo perdido.
- Atualize os links internos para as novas URLs em vez de depender dos redirecionamentos.
