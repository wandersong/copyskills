# QA de Lançamento de Site

As checagens a rodar antes e logo depois de um site ir ao ar: um site novo, um redesign, uma migração de plataforma ou uma grande seção nova. Lançamentos de produto falham em silêncio quando o site por baixo quebra, e a maioria dessas falhas é invisível a partir da home.

Rode em três passadas: antes da virada, na virada e nas duas primeiras semanas depois.

## Antes da virada

**Conteúdo e links**
- [ ] Toda página do plano existe, com a copy final (sem lorem ipsum, "TBD" nem preços de teste)
- [ ] Rastreie o site de staging em busca de links internos quebrados e imagens ausentes
- [ ] As páginas legais (privacidade, termos, política de cookies) estão presentes e atualizadas
- [ ] Dados de contato, preços e nomes de planos batem com o que vendas e suporte dizem

**Formulários e conversões**
- [ ] Envie cada formulário com uma entrada de teste e confirme que chega à caixa de entrada, ao CRM ou à ferramenta certa
- [ ] As mensagens de confirmação e os redirecionamentos funcionam, e a proteção contra spam não bloqueia envios reais
- [ ] O rastreamento de conversão dispara no envio confirmado, não no clique do botão (a skill `conversion-tracking` cobre a configuração e o teste)
- [ ] O analytics está instalado uma única vez, em todas as páginas, com o tráfego interno filtrado
- [ ] O banner de consentimento funciona e as tags o respeitam

**SEO**
- [ ] Toda página tem título único, meta description e um único H1
- [ ] As tags canonical apontam para o domínio de produção, não para o de staging
- [ ] O staging está com `noindex` ou protegido por senha, e a produção **não** está (a falha de SEO mais comum no dia do lançamento é subir o `noindex` do staging)
- [ ] O `robots.txt` permite as páginas que você quer indexadas; o sitemap XML lista URLs de produção
- [ ] Os dados estruturados validam (Rich Results Test para recursos do Google, Schema Markup Validator para todo o resto)
- [ ] Em uma migração: o mapa de redirecionamentos está carregado e testado em uma amostra de URLs antigas (veja a referência de plataformas e migração da skill `site-architecture`)

**Performance e acesso**
- [ ] Os Core Web Vitals estão aceitáveis nos templates principais, no mobile
- [ ] As páginas funcionam no mobile, no Safari e dentro de navegadores in-app (LinkedIn, Instagram, Facebook)
- [ ] As imagens têm texto alternativo; os formulários têm rótulos; a navegação por teclado funciona
- [ ] As imagens e os títulos Open Graph são renderizados corretamente quando a URL é compartilhada

**Rollback**
- [ ] Você sabe fazer rollback nesta plataforma, e alguém já fez isso uma vez. Exemplos: Vercel e Netlify promovem um deploy anterior; Webflow restaura um backup do site; WordPress restaura a partir de um plugin de backup ou de um snapshot da hospedagem; Ploy ◆ promove um deploy anterior na tela de Deploys (a CLI dele sempre publica em produção, sem alvo de staging; portanto, faça a prévia antes de publicar).
- [ ] TTL do DNS reduzido um dia antes, se a virada envolver mudanças de DNS

◆ marca um [Verified Partner](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) deste repositório: é uma divulgação, não um endosso.

## Na virada

- [ ] Publique os redirecionamentos no mesmo momento que o novo site
- [ ] Confirme que o HTTPS funciona em todo hostname (`www` e apex) e que um redireciona para o outro
- [ ] Carregue as 10 páginas com mais tráfego e confira conteúdo, título, canonical e status 200
- [ ] Envie um formulário de verdade e confirme que ele chega em todos os lugares que deveria
- [ ] Envie o sitemap no Search Console e no Bing Webmaster Tools
- [ ] Confira de novo que a produção não está com `noindex`

## As duas primeiras semanas

- [ ] Search Console: acompanhe a cobertura e os 404 diariamente na primeira semana e depois semanalmente; corrija os redirecionamentos ausentes à medida que aparecerem
- [ ] Compare tráfego e conversões com o mesmo período anterior, página a página, e não apenas no total
- [ ] Confirme que as conversões estão chegando em cada plataforma de anúncios na taxa esperada
- [ ] Corrija os links internos que ainda apontam para URLs redirecionadas
- [ ] Reúna os bugs reportados pelo time e pelos clientes e decida o que é urgente
