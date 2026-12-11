# Auditoria de SEO técnico

As checagens técnicas da skill de auditoria de SEO: rastreabilidade, indexação, velocidade, mobile, segurança e estrutura de URL. Percorra-as na ordem de prioridade da skill.

## Sumário
- [Rastreabilidade](#crawlability)
- [Indexação](#indexation)
- [Velocidade do site e Core Web Vitals](#site-speed--core-web-vitals)
- [Adequação a mobile](#mobile-friendliness)
- [Segurança e HTTPS](#security--https)
- [Estrutura de URL](#url-structure)

## Rastreabilidade

**Robots.txt**
- Verifique bloqueios não intencionais
- Confirme que as páginas importantes são permitidas
- Verifique a referência ao sitemap

**Sitemap XML**
- Confirme que o sitemap está acessível. Amostre as URLs enviadas, ao menos uma por template de página, e informe quantas você checou. Registre cada status HTTP, o destino final dos redirects e a URL com falha nas respostas 4xx ou 5xx. Uma homepage 200 com subpáginas 404 geralmente indica um rewrite ou uma configuração de permalink quebrados.
- Enviado ao Search Console
- Contém apenas URLs canônicas e indexáveis
- Atualizado regularmente
- Formatação correta

**Arquitetura do site**
- Páginas importantes a até 3 cliques da homepage
- Hierarquia lógica
- Estrutura de links internos
- Sem páginas órfãs

**Problemas de crawl budget** (para sites grandes)
- URLs com parâmetros sob controle
- Navegação facetada tratada corretamente
- Scroll infinito com fallback de paginação
- IDs de sessão fora das URLs

## Indexação

**Status do índice**
- Checagem com site:dominio.com
- Relatório de cobertura do Search Console
- Compare indexado vs. esperado

**Problemas de indexação**
- Tags noindex em páginas importantes
- Canonicals apontando na direção errada
- Cadeias/loops de redirect
- Soft 404s
- Conteúdo duplicado sem canonicals

**Canonicalização**
- Todas as páginas têm tags canonical
- Canonicals autorreferenciais em páginas únicas
- Canonicals HTTP → HTTPS
- Consistência entre www e sem www
- Consistência da barra final

## Velocidade do site e Core Web Vitals

**Core Web Vitals**
- LCP (Largest Contentful Paint): < 2,5 s
- INP (Interaction to Next Paint): < 200 ms
- CLS (Cumulative Layout Shift): < 0,1

**Fatores de velocidade**
- Tempo de resposta do servidor (TTFB)
- Otimização de imagens
- Execução de JavaScript
- Entrega de CSS
- Cabeçalhos de cache
- Uso de CDN
- Carregamento de fontes

**Ferramentas**
- PageSpeed Insights
- WebPageTest
- Chrome DevTools ou Lighthouse CLI: se o PageSpeed Insights estiver indisponível, rode uma auditoria local de navegação do Lighthouse no DevTools ou, sem tela, use `npx -y lighthouse <url> --chrome-flags="--headless=new" --output=json --output-path=./lighthouse.json`. Use as configurações mobile padrão e adicione `--preset=desktop` para uma comparação em desktop. Rotule os resultados como dados de laboratório e reporte as métricas de campo indisponíveis como não medidas.
- Relatório de Core Web Vitals do Search Console

## Adequação a mobile

- Design responsivo (não um site m. separado)
- Tamanho das áreas de toque
- Viewport configurado
- Sem rolagem horizontal
- Mesmo conteúdo do desktop
- Prontidão para a indexação mobile-first

## Segurança e HTTPS

- HTTPS em todo o site
- Certificado SSL válido
- Sem conteúdo misto (mixed content)
- Redirects HTTP → HTTPS
- **Back-button hijacking:** a partir de uma página de origem controlada, abra as principais landing pages e URLs de destino de anúncios com parâmetros de campanha representativos; pressione Voltar imediatamente e depois de uma interação normal. Confirme que ele retorna à página anterior sem entradas forçadas no histórico, redirects ou um intersticial inesperado. Teste em desktop e mobile com as tags de terceiros ativas; inspecione os handlers de histórico/navegação se falhar. Não gere cliques pagos em anúncios para essa checagem. Distinga o histórico normal de rotas dentro do app de prender o visitante. A [política de práticas maliciosas](https://developers.google.com/search/docs/essentials/spam-policies#malicious-practices) do Google cobre esse comportamento, inclusive quando causado por um script de publicidade de terceiros.
- Cabeçalho HSTS (bônus)

## Estrutura de URL

- URLs legíveis e descritivas
- Palavras-chave nas URLs quando natural
- Estrutura consistente
- Sem parâmetros desnecessários
- Minúsculas e separadas por hífen
