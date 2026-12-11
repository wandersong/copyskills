# Por que os números nunca batem

Carregue este arquivo para qualquer pergunta sobre discrepâncias ("o GA4 e o Google Ads não batem", "a Meta diz mais que o Google") e para a gestão de expectativas ao final de uma configuração. Compilado em agosto de 2026, material sobre reembolsos em setembro de 2026. Afirmações de fornecedores marcadas com [VENDOR].

**Recuperando as perdas.** A entrega server-side a partir de um domínio de loader first-party recupera parte da fatia dos bloqueadores de anúncios, porque muitas listas de bloqueio miram domínios conhecidos de rastreadores de terceiros e um subdomínio do próprio site não é um deles (os loaders padrão ainda são bloqueados por lista; veja 2.3). Enviar a identidade do lead (e-mail e telefone em hash) com cada conversão, a partir do navegador (Enhanced Conversions for web, advanced matching da Meta) ou de um servidor, recupera boa parte da fatia do ITP e de dispositivos cruzados, porque a plataforma consegue então casar a conversão com a pessoa logada que clicou mesmo quando o click ID se perdeu. A negação de consentimento é a exceção. Nenhum método a recupera, e nenhum deveria. A comparação honesta de opções está em `server-side.md`.

## 0. Enquadramento central: o GA4 e o Google Ads NUNCA batem, isso é normal

Defina as expectativas antes de diagnosticar. Motivos pelos quais uma configuração perfeita ainda diverge:
1. **Atribuição de data**: o Ads lança as conversões na data do clique; o GA4, na data da conversão. As conversões são lançadas no Ads até 90 dias após o clique; intervalos recentes do Ads crescem retroativamente.
2. **Modelo de atribuição**: o Ads credita os próprios cliques; o DDA do GA4 divide entre TODOS os canais. O GA4 sempre atribui menos conversões à busca paga.
3. **View-through / engage-through / entre dispositivos**: o Ads conta view-through e dispositivos cruzados que o GA4 não enxerga. A Meta conta 1 dia de visualização e (2026) engage-through.
4. **Regras de contagem**: Todas vs. Uma (Ads), Todas vs. Primeira (Meta), por evento vs. por sessão (GA4).
5. **Modelagem**: com o Consent Mode, o Ads e o GA4 rodam cada um o SEU PRÓPRIO mecanismo de modelagem.
6. **Atraso de processamento**: GA4 24-48 h; importações GA4→Ads +1-3 dias. Nunca compare janelas que terminaram há menos de 3 dias.
7. **Divergências de fuso horário/moeda** deslocam os limites dos dias.

**Normal vs. quebrado**: uma diferença de 10-30% entre Ads e GA4 é normal. Investigue quando: diferença >40%, a direção se inverte, a diferença muda de repente ou uma plataforma marca zero.

## 1. Causas inerentes entre plataformas (gestão de expectativas)
- Contabilidade por data do clique vs. data da conversão: toda a diferença da janela recente em ciclos longos
- Escopo do modelo de atribuição: parte dos 10-30% normais
- View/engage-through + entre dispositivos: varia com o investimento em Display/Vídeo/PMax
- Janelas de atribuição: Google Ads 1-90 d de clique (padrão 30); Meta no máximo 7 d de clique / 1 d de visualização (pós-2026: apenas cliques em links); um lead do dia 10 existe para o Google e é invisível para a Meta
- Divergências no método de contagem
- **Importação do GA4 + tag nativa ambas Primárias = até 2x de contagem em dobro** (correção: rebaixe uma para Secundária; prefira a tag nativa como Primária: mais rápida, suporta EC e view-through; as importações chegam com 1-3 dias de atraso)
- Conversões modeladas: a modelagem do consent mode precisa de cerca de 700 cliques em anúncios por 7 dias por agrupamento país-domínio; abaixo do limite, não há preenchimento modelado; a maioria dos sites de pequenas empresas nunca se qualifica. Usuários que consentem convertem de 2 a 5x mais que a média, então a extrapolação corrige em excesso.
- Thresholding/cardinalidade do GA4 esconde linhas: (other), (not set); ~5-10% de perda nos relatórios [VENDOR]

## 2. Subcontagem ambiental (rastreamento instalado corretamente e mesmo assim perde dados)

### 2.1 Banner de consentimento bloqueando o GTM/gtag de forma rígida
- Sintoma: queda acentuada em TODAS as métricas, datada do lançamento da CMP; mais forte na UE.
- Mecanismo: a CMP bloqueia o gtm.js/gtag.js até o opt-in (bloqueio de script, não Consent Mode). Todos que ignoram ou rejeitam o banner ficam invisíveis.
- Confirme: aba anônima, sem tocar no banner, confira no Network o gtm.js/collect; sobreponha a data de instalação da CMP ao gráfico de tráfego.
- Correção: Consent Mode v2 (as tags carregam, pings sem cookies quando negado → modelagem possível).
- Magnitude: Alemanha/França com <25% de aceitação em alguns estudos vs. 80%+ nos EUA; até ~55% de perda em mercados estritos da UE.

### 2.2 Implementação incorreta do Consent Mode v2 (o assassino silencioso do Google Ads)
- Sintoma: as conversões do Ads desabam (queda documentada de 90% da noite para o dia) enquanto cliques/gasto continuam.
- Mecanismo: o banner parece funcional, mas nunca transmite ad_user_data/ad_personalization → o Google descarta as conversões. Uma fiscalização mais rígida a partir de julho de 2025 é amplamente relatada (não é um anúncio formal do Google).
- Confirme: aba Consent do GTM Preview; parâmetros gcs/gcd; os diagnósticos do Google atrasam 48-72 h.
- Magnitude: depois da correção, apenas ~40% da atribuição perdida é recuperável via modelagem.

### 2.3 Bloqueadores de anúncios / extensões de privacidade / Brave
- ~29,5% dos usuários globais usam bloqueadores de anúncios (Q2 2025 GWI); EUA ~32,5%. Públicos de desenvolvedores/SaaS 40-60%, software B2B 30-50%, finanças 25-35%, ecommerce de consumo 15-25% [estimativas VENDOR].
- Bloquear o contêiner do GTM silencia TODAS as tags dentro dele de uma só vez.
- Confirme: compare a contagem de leads do plugin de formulário/CRM com as conversões da plataforma.
- O sGTM com loaders padrão AINDA é bloqueado por lista: são necessários loaders personalizados. Nunca totalmente corrigível.

### 2.4 Safari ITP
- Cookies first-party definidos por JS (_ga, _gcl_aw, _fbp, _fbc) limitados a 7 dias; limitados a 24 HORAS quando a URL de destino carrega parâmetros de rastreamento conhecidos (gclid/fbclid); o CNAME cloaking é detectado e limitado.
- Sintoma: conversões "diretas" crescendo; usuários recorrentes do Safari contados como novos; ciclos de consideração >7 dias perdem atribuição. Atinge forte a geração de leads B2B/financeira/serviços residenciais.
- Correção: um Set-Cookie HTTP do próprio servidor é isento (até 400 dias) = o argumento do server-side. Mitigação no cliente: capture a atribuição para o CRM no primeiro toque por campos ocultos.
- Magnitude: o Safari ≈ 20-30% do tráfego de geração de leads nos EUA/Austrália.

### 2.5 Firefox ETP / Edge Tracking Prevention
- O Firefox bloqueia o pixel da Meta por padrão no modo standard, o GA no strict/privado; o Edge Balanced bloqueia rastreadores de sites não visitados. 5-10% do tráfego; concentrado em pixels de terceiros.

### 2.6 Ecossistema iOS (especificidades de geração de leads)
- O ATT limita identificadores dentro de apps (cliques no navegador in-app da Meta/TikTok); o iCloud Private Relay mascara o IP (degrada o match); o Link Tracking Protection do iOS 17+ remove click IDs no Mail/Mensagens/navegação privada; o navegador in-app da Meta + ITP encurta a vida de _fbp/_fbc.
- Resultado: leads de iOS ficam desproporcionalmente como "direct/unassigned"; a Meta no iOS depende de modelagem. Correção parcial: CAPI/enhanced conversions com e-mail em hash vindo do formulário.

### 2.7 Jornadas entre dispositivos
- O anúncio é clicado em um dispositivo (geralmente um celular) e a conversão é concluída em outro (geralmente um desktop). O cookie do click ID vive no primeiro dispositivo, então o navegador que converte não tem nada a reportar e a conversão cai sem atribuição.
- Atinge com mais força compras ponderadas e a geração de leads B2B, em que a pesquisa acontece no celular e os formulários são preenchidos numa mesa.
- Correção: envie a identidade com a conversão (e-mail e telefone em hash por Enhanced Conversions no navegador ou advanced matching da Meta, ou server-side via CAPI) para que a plataforma case com o usuário logado que clicou. O Google e a Meta também rodam seus próprios grafos logados entre dispositivos, o que é parte do motivo de seus totais superarem os do GA4.
- Não é corrigível só pelo click ID; as opções de identidade no navegador ajudam quando a tag dispara, os envios server-side ajudam quando não dispara. Invisível a partir da página.

## 3. Causas no nível do site
### 3.1 Redirecionamentos removendo gclid/fbclid
- http→https, não-www→www, barra final, migrações, URLs de vaidade, redirecionamentos geográficos, saltos entre domínios. O Ads pode mostrar "Website redirects are losing click data".
- Confirme: `curl -I "https://final-url?gclid=TEST123"` siga a cadeia; confira o _gcl_aw após a chegada; diferença entre cliques do Ads e sessões google/cpc do GA4.
- Correção: preserve as query strings (Apache QSA, Nginx $is_args$args) ou aponte os anúncios para a URL final. 100% de perda nos caminhos afetados.

### 3.2 Auto-tagging desativado ou URL reescrita no cliente
- O GA4 mostra google/organic para tráfego pago; frameworks/roteadores removendo parâmetros de query no primeiro carregamento (por exemplo, Angular).

### 3.3 SPA / a página de agradecimento nunca "carrega" de fato
- Rota virtual = sem carregamento de página = gatilhos de URL de pageview nunca disparam. Também: formulários AJAX com sucesso inline nunca navegam. Secundário: uma referência indevida reinicia a atribuição; valores obsoletos no dataLayer.
- Correção: gatilhos de History Change ou um evento de dataLayer enviado pelo desenvolvedor no sucesso do envio. Binário: 100% ausente para o formulário afetado.

### 3.4 Formulários de terceiros/em iframe (Typeform, Calendly, HubSpot...)
- O GTM da página-mãe não enxerga dentro de um iframe de origem cruzada; eventos lá dentro pertencem ao domínio do fornecedor; fluxos de redirecionamento entre domínios reiniciam a atribuição (auto-referência).
- Correção: callbacks de postMessage do fornecedor → dataLayer; exclusões de referência; ou webhook do fornecedor → conversão server-side.

### 3.5 Conversões duplicadas (contagem excessiva)
- Tag duas vezes (GTM + código fixo, plugin + manual, dois contêineres); atualização/favorito/botão voltar na página de agradecimento; Contagem=Todas; importação do GA4 + nativa ambas Primárias; sem deduplicação por event_id entre navegador + servidor.
- Confirme: disparo duplo no GTM Preview; atualize a página de agradecimento; ações de conversão irmãs; diagnósticos de deduplicação da Meta.

## 4. "Conversões, mas nenhum lead na caixa de entrada", e o inverso
### 4.1 Conversões, mas nenhum lead (real)
- Envios de formulário por bots (a tag dispara honestamente): nomes sem sentido, mensagens vazias, termos de busca idênticos com ~100% de CVR, taxas de conversão de 20-30% sem nenhum retorno
- Fraude na rede de Search Partners (uma auditoria: metade das conversões suspeitas vinha de ~5% das impressões); posicionamentos lixo do PMax
- Envios de teste não excluídos; contagem duplicada; falha na entrega de e-mail (confira a PRÓPRIA lista de entradas da ferramenta de formulário antes de culpar o rastreamento); modelo mental de view-through vs. expectativa de clique
- Correções: desative os Search Partners, reCAPTCHA/honeypot, exclusões de IP, importação offline para que apenas leads qualificados pelo CRM treinem os lances
### 4.2 Leads na caixa de entrada, mas nenhuma conversão
- Bloqueador de anúncios / consentimento / ITP; agradecimento que nunca carrega / iframe; gclid removido (a conversão cai como orgânica); lead por um caminho não rastreado (telefone, resposta de e-mail, chat); janela de atribuição expirada; registrada como Secundária ou como outra ação; atraso nos relatórios

## 5. Server-side: o que ele recupera e por que fazer por conta própria é difícil
- Afirmações de fornecedores [TODAS VENDOR]: o número da CAPI mais citado pela própria Meta: 19% de compras atribuídas adicionais, 13% de custo por resultado menor. Casos da Stape: 46% mais conversões do Google Ads reportadas (Square), 38% de recuperação de atribuição. Trate como limites superiores.
- Mecanismos de recuperação real: cookies HTTP first-party com TTL completo (vs. 7 d/24 h do ITP); servir de um subdomínio first-party escapa de ALGUMAS listas de bloqueio (os loaders padrão do sGTM ainda são bloqueados); a entrega de servidor para servidor é imune ao bloqueio do navegador.
- Número de praticantes, não um benchmark: foi relatada uma subcontagem de cerca de 30% só no lado do cliente, contra o banco de dados de formulários/CRM, na geração de leads fora da UE, pior para a UE e para públicos técnicos. Meça a diferença da própria conta (CRM vs. plataforma) em vez de citar este número.
- Por que o sGTM por conta própria é difícil: produção no GCP ≈ US$ 90+/mês ou hospedado a partir de US$ 17/mês cobrados anualmente (Stape Pro), US$ 83/mês cobrados anualmente no Business; subdomínio personalizado + DNS; reconstruir toda tag no lado do servidor; 50-120 horas de desenvolvimento para configurar [VENDOR, ponta alta]; quebras silenciosas ("as conversões ficam no escuro por 72 h antes que alguém perceba"); o consentimento ainda se aplica no server-side (disparar para usuários que recusaram = violação).

## 6. Tabela de magnitudes

| Causa | Direção | Magnitude | Classe de correção |
|---|---|---|---|
| Data do clique vs. data da conversão | Ads mais cedo | toda a diferença da janela recente | Inerente |
| Escopo do modelo de atribuição | GA4 menor | parte dos 10-30% | Inerente |
| View/engage-through | Ads/Meta maior | varia com display | Inerente |
| Importação do GA4 + tag ambas Primárias | Ads inflado | até 2x | Configurações |
| Tags duplicadas / atualização da página | Inflado | caso a caso | Lado do cliente |
| Bloqueio rígido por consentimento | Tudo cai | até 55% (UE) | Lado do cliente (CMv2) |
| Consent Mode v2 quebrado | Ads desaba | até 90%; ~40% recuperável | Lado do cliente |
| Bloqueadores de anúncios | Tudo cai | ~30% global; 40-60% B2B/dev | Server-side (parcial) |
| Safari ITP | → direto | parcela do Safari × quem converte em >7 d | Server-side |
| Jornadas entre dispositivos | → sem atribuição | varia com a parcela mobile dos anúncios | Dados de identidade (opções de identidade no navegador ou server-side) |
| Firefox/Edge | Pixels caem | 5-10% do tráfego | Server-side (parcial) |
| Redirecionamentos removendo gclid | Ads → 0 | 100% do caminho afetado | Lado do cliente |
| Agradecimento em SPA/iframe | → 0 | binário | Lado do cliente |
| Preenchimentos por bots/spam | Conversões > leads | pode ser ~metade | Lado do cliente |
| Divergência de janela | Meta < Google | leads de ciclo lento | Inerente |

## 7. A assimetria dos reembolsos (ecommerce)

As plataformas discordam sobre se uma compra reembolsada algum dia deixa de ser uma conversão:

- O **Google Ads** suporta ajustes de conversão. Restate altera o valor (reembolso parcial), retract remove a conversão por completo. Os ajustes funcionam com gclid e gbraid, não com wbraid, em geral precisam de um order_id, devem ocorrer em até 54 dias (em até 7 dias para os lances os usarem) e são de uma só vez: uma conversão retratada nunca mais pode ser ajustada.
- O **GA4** tem um evento `refund` padrão, com chave em transaction_id.
- A **Meta** não documenta nenhum mecanismo de reembolso, então um Purchase enviado continua contado.

Duas consequências práticas. Primeiro, uma loja que ajusta diligentemente o Google e envia reembolsos ao GA4 mostrará um ROAS estruturalmente maior na Meta do que no Google, e isso é uma assimetria de plataforma, não um bug de rastreamento. Segundo, quase ninguém liga os ajustes, então em qualquer loja de alta taxa de devolução o ROAS de toda plataforma está superestimado em aproximadamente a taxa de reembolso, e "os reembolsos são ajustados em algum lugar?" é uma pergunta de auditoria cuja resposta usual é não.

Fontes principais: support.google.com/google-ads/answer/7457111 (discrepancy factors), /10548233 (consent modeling), /15629968 (redirects); nicelookingdata.com; seresa.io; ppcpanos.com; ppc.land CMv2 enforcement; cookieyes.com consent trends; introtrace.com ad blocker stats; simoahava.com ad-blocker measurement; dataunlocker.com sGTM vs blockers; stape.io (ITP, benefits, discrepancies) [VENDOR]; convert.com ETP/ITP; cardinalpath.com iOS17 LTP; adnanagic.com gclid; analyticsmania.com SPA; webeminence.com spam conversions; jonloomer.com Meta attribution 2026; clickport.io data loss [VENDOR]; hallam.agency custom loaders.
