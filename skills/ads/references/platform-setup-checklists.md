# Checklists de configuração de plataformas

Checklists completos de configuração para as principais plataformas de anúncios.

## Conteúdo
- Configuração do Google Ads (base da conta, rastreamento de conversão, integração com analytics, configuração de públicos, prontidão da campanha, extensões de anúncio, proteção de marca)
- Configuração do Meta Ads (base do Business Manager, pixel e rastreamento, domínio, configuração de públicos, catálogo, ativos criativos, compliance)
- Configuração do LinkedIn Ads (base do Campaign Manager, Insight Tag e rastreamento, configuração de públicos, Lead Gen Forms, anúncios de documento, ativos criativos, considerações de orçamento)
- Configuração do Twitter/X Ads (base da conta, rastreamento, configuração de públicos, criativo)
- Configuração do TikTok Ads (base da conta, pixel e rastreamento, configuração de públicos, criativo)
- Checklist universal pré-lançamento

## Configuração do Google Ads

### Base da conta

- [ ] Conta do Google Ads criada e verificada
- [ ] Informações de cobrança adicionadas
- [ ] Fuso horário e moeda definidos corretamente
- [ ] Acesso à conta concedido aos membros do time

### Rastreamento de conversão

- [ ] Tag do Google instalada em todas as páginas
- [ ] Ações de conversão criadas (compra, lead, cadastro)
- [ ] Valores de conversão atribuídos (se aplicável)
- [ ] Conversões otimizadas (enhanced conversions) ativadas
- [ ] Conversões de teste disparando corretamente
- [ ] Importar conversões do GA4 (opcional)

### Integração com analytics

- [ ] Google Analytics 4 vinculado
- [ ] Marcação automática (auto-tagging) ativada
- [ ] Públicos do GA4 disponíveis no Google Ads
- [ ] Rastreamento entre domínios configurado (se houver vários domínios)

### Configuração de públicos

- [ ] Tag de remarketing verificada
- [ ] Públicos de visitantes do site criados:
  - Todos os visitantes (180 dias)
  - Visitantes de páginas-chave (preços, demo, funcionalidades)
  - Quem converteu (para exclusão)
- [ ] Listas de customer match enviadas
- [ ] Públicos semelhantes ativados

### Prontidão da campanha

- [ ] Listas de palavras-chave negativas criadas:
  - Negativas universais (grátis, vagas, carreiras, reviews, reclamações)
  - Negativas de concorrentes (se necessário)
  - Termos de setores irrelevantes
- [ ] Segmentação por local definida (incluir/excluir)
- [ ] Segmentação por idioma definida
- [ ] Agenda de anúncios configurada (se B2B, horário comercial)
- [ ] Ajustes de lance por dispositivo avaliados

### Extensões de anúncio

- [ ] Sitelinks (4–6 páginas relevantes)
- [ ] Callouts (principais benefícios, ofertas)
- [ ] Snippets estruturados (funcionalidades, tipos, serviços)
- [ ] Extensão de chamada (se leads por telefone forem valiosos)
- [ ] Extensão de formulário de lead (se for usar)
- [ ] Extensões de preço (se aplicável)
- [ ] Extensões de imagem (onde disponíveis)

### Proteção de marca

- [ ] Campanha de marca rodando (proteger os termos de marca)
- [ ] Campanhas de concorrentes avaliadas
- [ ] Termos de marca nas listas de negativas das campanhas de não marca

---

## Configuração do Meta Ads

### Base do Business Manager

- [ ] Business Manager criado
- [ ] Empresa verificada (se for rodar certos tipos de anúncio)
- [ ] Conta de anúncios criada dentro do Business Manager
- [ ] Forma de pagamento adicionada
- [ ] Acesso do time configurado com os papéis adequados

### Pixel e rastreamento

- [ ] Pixel do Meta instalado em todas as páginas
- [ ] Eventos padrão configurados:
  - PageView (automático)
  - ViewContent (páginas de produto/funcionalidade)
  - Lead (envio de formulários)
  - Purchase (conversões)
  - AddToCart (se e-commerce)
  - InitiateCheckout (se e-commerce)
- [ ] Conversions API (CAPI) configurada para rastreamento server-side
- [ ] Pontuação de Event Match Quality > 6
- [ ] Eventos testados no Events Manager

### Domínio

- [ ] Domínio verificado no Business Manager (controla quem pode editar as prévias de link; o Meta disse em 2023 que isso deixaria de ser obrigatório para a configuração de eventos, e ainda o recomenda)
- [ ] Sem priorização de eventos a configurar: o Meta anunciou em 2023 que o limite de 8 eventos e a priorização deixariam de ser necessários. Confirme no Events Manager, que mudou desde então (veja **conversion-tracking**)

### Configuração de públicos

- [ ] Públicos personalizados criados:
  - Visitantes do site (todos, 30/60/90/180 dias)
  - Visitantes de páginas-chave
  - Quem viu vídeos (25%, 50%, 75%, 95%)
  - Quem engajou com a página/Instagram
  - Lista de clientes enviada
- [ ] Públicos lookalike criados (1%, 1–3%)
- [ ] Públicos salvos para segmentações comuns

### Catálogo (e-commerce)

- [ ] Catálogo de produtos conectado
- [ ] Feed de produtos atualizando corretamente
- [ ] Campanhas de vendas do catálogo ativadas
- [ ] Anúncios dinâmicos de produtos configurados

### Ativos criativos

- [ ] Imagens nos tamanhos corretos:
  - Feed: 1080x1080 (1:1)
  - Stories/Reels: 1080x1920 (9:16)
  - Paisagem: 1200x628 (1,91:1)
- [ ] Vídeos nos formatos corretos
- [ ] Variações de copy do anúncio prontas
- [ ] Parâmetros UTM em todas as URLs de destino

### Compliance

- [ ] Categorias Especiais de Anúncios declaradas (se moradia, crédito, emprego, política)
- [ ] A landing page cumpre as políticas do Meta
- [ ] Nenhum conteúdo proibido nos anúncios

---

## Configuração do LinkedIn Ads

### Base do Campaign Manager

- [ ] Conta do Campaign Manager criada
- [ ] Página da empresa conectada
- [ ] Informações de cobrança adicionadas
- [ ] Acesso do time configurado

### Insight Tag e rastreamento

- [ ] LinkedIn Insight Tag instalada em todas as páginas
- [ ] Tag verificada e disparando
- [ ] Rastreamento de conversão configurado:
  - Conversões por URL
  - Conversões por evento específico
- [ ] Valores de conversão definidos (se aplicável)

### Configuração de públicos

- [ ] Matched Audiences criados:
  - Públicos de retargeting do site
  - Lista de empresas enviada (para ABM)
  - Lista de contatos enviada
- [ ] Públicos lookalike criados
- [ ] Públicos salvos para segmentações comuns

### Lead Gen Forms (se for usar)

- [ ] Templates de lead gen form criados
- [ ] Campos do formulário selecionados (minimize para converter)
- [ ] URL da política de privacidade adicionada
- [ ] Mensagem de agradecimento configurada
- [ ] Integração com o CRM configurada (ou processo de exportação em CSV)

### Anúncios de documento (se for usar)

- [ ] Documentos enviados (PDF, PowerPoint)
- [ ] Gating configurado (bloqueio total ou prévia)
- [ ] Lead gen form conectado

### Ativos criativos

- [ ] Anúncios de imagem única: 1200x627 (1,91:1) ou 1080x1080 (1:1)
- [ ] Imagens de carrossel prontas
- [ ] Especificações de vídeo atendidas (se for usar)
- [ ] Copy do anúncio dentro dos limites de caracteres:
  - Texto de introdução: máximo de 600, 150 recomendados
  - Headline: máximo de 200, 70 recomendados

### Considerações de orçamento

- [ ] Orçamento realista para os CPCs do LinkedIn (US$ 8–15+ é típico)
- [ ] Tamanho do público validado (50 mil+ recomendado)
- [ ] Orçamento diário vs. vitalício decidido
- [ ] Estratégia de lances selecionada

---

## Configuração do Twitter/X Ads

### Base da conta

- [ ] Conta de anúncios criada
- [ ] Forma de pagamento adicionada
- [ ] Conta verificada (se exigido)

### Rastreamento

- [ ] Pixel do Twitter instalado
- [ ] Eventos de conversão criados
- [ ] Tag do site verificada

### Configuração de públicos

- [ ] Públicos sob medida (tailored audiences) criados:
  - Visitantes do site
  - Listas de clientes
- [ ] Lookalikes de seguidores identificados
- [ ] Alvos de interesse e palavras-chave pesquisados

### Criativo

- [ ] Texto do tweet dentro de 280 caracteres
- [ ] Imagens: 1200x675 (1,91:1) ou 1200x1200 (1:1)
- [ ] Especificações de vídeo atendidas (se for usar)
- [ ] Cards configurados (site, app etc.)

---

## Configuração do TikTok Ads

### Base da conta

- [ ] Conta do TikTok Ads Manager criada
- [ ] Verificação da empresa concluída
- [ ] Forma de pagamento adicionada

### Pixel e rastreamento

- [ ] Pixel do TikTok instalado
- [ ] Eventos configurados (ViewContent, Purchase etc.)
- [ ] Events API configurada (recomendado)

### Configuração de públicos

- [ ] Públicos personalizados criados
- [ ] Públicos lookalike criados
- [ ] Categorias de interesse identificadas

### Criativo

- [ ] Vídeo vertical (9:16) pronto
- [ ] Conteúdo com cara de nativo (não polido demais)
- [ ] Os 3 primeiros segundos são ganchos convincentes
- [ ] Legendas adicionadas (a maioria assiste sem som)
- [ ] Música/sons selecionados (licenciados, se necessário)

---

## Checklist universal pré-lançamento

Antes de lançar qualquer campanha:

- [ ] Rastreamento de conversão testado com uma conversão real
- [ ] Landing page carrega rápido (<3 s)
- [ ] Landing page adaptada a celular
- [ ] Parâmetros UTM funcionando
- [ ] Orçamento definido corretamente (diário vs. vitalício)
- [ ] Datas de início/fim corretas
- [ ] A segmentação bate com o público pretendido
- [ ] Criativo do anúncio aprovado
- [ ] Time avisado do lançamento
- [ ] Painel de relatórios pronto
