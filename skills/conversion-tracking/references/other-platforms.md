# LinkedIn, TikTok, Microsoft e as demais

## Parte A: configuração do zero

Conteúdo:
1. Antes de começar (vale para as 3)
2. LinkedIn Ads (Insight Tag e regras de conversão)
3. Microsoft Ads (tag UET e metas de conversão)
4. TikTok Ads (pixel e eventos de formulário)
5. Verificação e falhas comuns

Antes de começar. Você geralmente não consegue entrar nas contas de anúncios do usuário, então os passos de conta são guiados. Dê os cliques exatos e pergunte o que ele vê. Os passos do site e do GTM você mesmo consegue fazer com acesso. Os momentos de conversão vêm dos snippets de detecção deste repositório, que enviam eventos canônicos de dataLayer no momento real do envio. Os nomes estão em ../assets/gtm-recipes/event-map.json e snippets/README.md (por exemplo, o Typeform envia typeform_form_submitted). E defina as expectativas uma vez, logo de início. Mesmo uma configuração perfeita do lado do navegador perde tipicamente 10–30% (dependendo do público) das conversões para bloqueadores de anúncios, limites de cookie do Safari e jornadas entre dispositivos que o navegador não consegue ligar de volta ao clique do anúncio. Veja discrepancies.md.

### LinkedIn Ads

O LinkedIn está no meio de uma troca de nomes de menu. Contas novas mostram Data no menu à esquerda, contas mais antigas mostram Analyze. Se o usuário não encontra uma tela sob um deles, peça que confira o outro.

**Passo 1 - Crie a Insight Tag**
- Objetivo. Gerar a tag de site inteiro e o Partner ID dela.
- Faça isto. No Campaign Manager, peça ao usuário que clique em Data no menu à esquerda, depois Signals Manager, role até a seção Sources catalog e clique em Insight Tag (contas mais antigas usam Analyze, depois Insight Tag). Depois ele escolhe "I will use a tag manager" para obter o Partner ID, ou "I will install the tag myself" para obter o código completo. Peça que cole de volta o Partner ID ou o código.
- Espere ver. Um Partner ID numérico curto, ou um bloco de código contendo _linkedin_partner_id.
- Em caso de erro. Se nem Data nem Analyze mostram a opção, o papel do usuário no Campaign Manager é limitado demais (precisa de Account Manager ou superior). Se já existe uma tag, reutilize-a. Apenas 1 Insight Tag pode rodar por página.

**Passo 2 - Instale a tag**
- Objetivo. Carregar a Insight Tag em todas as páginas.
- Faça isto. Com o GTM, crie uma nova tag usando o template da comunidade LinkedIn Insight (ou uma tag Custom HTML com o código completo), informe o Partner ID, defina o gatilho como All Pages, depois Submit e Publish. Sem o GTM, cole o código completo no rodapé global do site, logo antes da tag de fechamento do body, em todas as páginas.
- Espere ver. A aba Network em qualquer página mostra requisições para snap.licdn.com e px.ads.linkedin.com/collect.
- Em caso de erro. Instalada só na página de destino significa que o retargeting e as conversões baseadas em página perdem todo o resto em silêncio, então precisa ser no site inteiro. Se as requisições nunca aparecem, um banner de consentimento ou um bloqueador de conteúdo está impedindo o snap.licdn.com.

**Passo 3 - Crie a regra de conversão**
- Objetivo. Dizer ao LinkedIn o que conta como lead.
- Faça isto. Peça ao usuário que clique em Analyze, depois Conversion tracking (algumas contas mostram isso em Data ou Measurement), depois Create conversion. Dê um nome, escolha Lead como tipo e escolha como será detectada. Prefira uma conversão baseada em evento específico, ou uma regra de carregamento de página que corresponda à URL da página de agradecimento. Se for uma regra de URL, escolha "contains" em um fragmento de caminho estável como /thank-you. Não use Exact match. O LinkedIn anexa os próprios parâmetros (incluindo li_fat_id) às URLs de destino, e as regras de correspondência exata quebram com eles.
- Espere ver. A nova regra listada em Conversion tracking.
- Em caso de erro. Regras de correspondência exata não registram nada mesmo quando todo o resto funciona, que é a principal falha específica do LinkedIn. E "contains /thank-you" também corresponde a subpáginas, então confira regras sobrepostas que contam em dobro.

**Passo 4 - Associe a regra às campanhas**
- Objetivo. Fazer as conversões realmente serem registradas. Esta é a pegadinha crítica do LinkedIn.
- Faça isto. No último passo do fluxo de criação, marque as campanhas às quais a conversão se aplica antes de clicar em Create. Para regras existentes, abra a conversão e edite as campanhas associadas dela.
- Espere ver. A linha da conversão mostra 1 ou mais campanhas associadas.
- Em caso de erro. Uma regra sem associação a campanhas não registra nada, para sempre, sem aviso. Sempre que o LinkedIn mostrar 0 conversões, confira primeiro a associação.

Realidade dos testes. Apenas um clique real em anúncio pode produzir uma conversão no LinkedIn. Pré-visualizações de anúncio, visitas diretas e envios de teste nunca contam. Teste com um clique real em anúncio numa janela anônima e espere até 24 horas para que apareça.

### Microsoft Ads

**Passo 1 - Pegue a tag UET**
- Objetivo. Encontrar o ID e o código da tag.
- Faça isto. Peça ao usuário que clique em Conversions no menu à esquerda, depois UET tag (layouts mais antigos usam Tools, depois Conversion tracking). Contas novas geralmente têm uma tag criada automaticamente. Na coluna Action ele clica em View tag para ver o código e cola de volta o ID da tag.
- Espere ver. Um ID de tag numérico e um bloco de código que referencia bat.bing.com/bat.js.
- Em caso de erro. Nenhuma tag listada significa clicar em Create UET tag e dar a ela o nome do site. Várias tags significam confirmar qual delas as metas da conta usam e instalar apenas essa.

**Passo 2 - Instale a tag**
- Objetivo. Carregar a UET em todas as páginas, incluindo a página de agradecimento.
- Faça isto. Com o GTM, crie uma tag com o template nativo Microsoft Advertising Universal Event Tracking, informe o ID da tag, gatilho em All Pages, Submit e Publish. Sem o GTM, cole o código no head global do site.
- Espere ver. A aba Network mostra o bat.bing.com/bat.js carregando e um beacon para bat.bing.com/action/0.
- Em caso de erro. Tag só nas páginas de destino perde a página de agradecimento, então as metas de destino nunca disparam. Atualizações de tema ou plugin removendo a tag em silêncio são comuns, então reconfira depois de mudanças no site.

**Passo 3 - Crie uma meta de conversão**
- Objetivo. Fazer qualquer coisa contar. A falha nº 1 da Microsoft é uma tag UET instalada sem meta, e nada conta até que exista uma meta.
- Faça isto. Peça ao usuário que clique em Conversions, depois Conversion goals, depois Create. Escolha Website como tipo, depois uma meta Destination URL (página de agradecimento) ou uma meta Event. Para metas de URL, use "Contains" com um fragmento curto e estável como /thank-you, nunca Equals, já que barras finais, variantes https e parâmetros anexados quebram correspondências exatas. Para metas de Event, os valores de action e category diferenciam maiúsculas de minúsculas e precisam corresponder exatamente à chamada uetq.push.
- Espere ver. A meta listada com Tag status Unverified no início.
- Em caso de erro. Meta criada mas travada em Unverified por dias significa que a tag nunca disparou uma vez (revise o Passo 2). "No recent conversions" com uma tag funcionando geralmente significa que a regra de URL não corresponde à URL real de agradecimento, então compare caractere por caractere.

**Passo 4 - Dispare o momento do lead e verifique**
- Objetivo. Enviar o evento de conversão e provar a instalação.
- Faça isto. Para uma meta de destino, nada mais é necessário se o formulário redireciona para a página de agradecimento. Do contrário, dispare um evento personalizado no evento canônico de dataLayer de ../assets/gtm-recipes/event-map.json, por uma tag Custom HTML do GTM contendo window.uetq = window.uetq || []; uetq.push('event', 'submit_lead_form', {}); e crie uma meta Event correspondente com essa string exata de action. Depois instale a extensão do Chrome UET Tag Helper, carregue o site e ative-a.
- Espere ver. O UET Tag Helper reporta "This UET tag is set up correctly", e um envio de teste mostra o evento personalizado no helper mais uma requisição bat.bing.com/action/0.
- Em caso de erro. O helper é em tempo real, mas a UI de status da meta atrasa até 24 horas, então não entre em pânico com um painel atrasado quando o helper está verde. O evento dispara mas a meta fica em 0 geralmente significa divergência de maiúsculas e minúsculas entre o push e a meta.

### TikTok Ads

**Passo 1 - Crie o pixel**
- Objetivo. Criar a fonte de dados web e obter o ID do pixel.
- Faça isto. Peça ao usuário que abra o TikTok Ads Manager, vá a Tools, depois Events Manager. Clique em Connect Data Source, selecione Web, informe a URL do site e escolha Manual Setup (não uma integração com parceiro). Ele cria e nomeia o pixel e depois cola de volta o ID do pixel e o código.
- Espere ver. Um pixel listado no Events Manager com seu ID e um bloco de código de instalação que referencia analytics.tiktok.com.
- Em caso de erro. Escolher um fluxo de integração com parceiro quando a plataforma do site não está listada leva a um beco sem saída. Volte e use o Manual Setup. Um pixel que já existe deve ser reutilizado, não duplicado.

**Passo 2 - Instale o código base**
- Objetivo. Carregar o pixel em todo o site, cedo na página.
- Faça isto. Com o GTM, use o template oficial TikTok Pixel da galeria da comunidade com o ID do pixel, gatilho em All Pages, Submit e Publish. Sem o GTM, cole o código no alto do head global do site.
- Espere ver. A aba Network mostra o analytics.tiktok.com carregando em todas as páginas.
- Em caso de erro. O TikTok sinaliza "code not installed in header" quando o script carrega tarde, e os eventos em fila são descartados. Suba-o no head. Nenhuma requisição aponta para um banner de consentimento ou bloqueador.

**Passo 3 - Dispare o evento de formulário**
- Objetivo. Reportar o momento do lead. As receitas desta skill enviam SubmitForm, que o TikTok suporta indefinidamente e reporta como Lead. A orientação do TikTok de maio de 2025 diz que novas configurações devem usar Lead, enquanto a lista de eventos de abril de 2026 ainda mostra Submit Form, então qualquer um funciona. Use CompleteRegistration para cadastros de conta.
- Faça isto. No GTM, crie um gatilho Custom Event para o evento canônico de dataLayer de ../assets/gtm-recipes/event-map.json e anexe uma tag Custom HTML contendo um script com ttq.track('SubmitForm');. Sem o GTM, use o mesmo padrão de observador de dataLayer mostrado em meta.md (Passo 7, o pequeno observador de dataLayer), chamando ttq.track('SubmitForm') em vez de fbq.
- Espere ver. Num envio de teste, uma requisição para analytics.tiktok.com carregando o evento SubmitForm.
- Em caso de erro. Erros de digitação no nome do evento ou nomes antigos não registram nada em silêncio, então copie SubmitForm exatamente. Se a tag dispara mas nada chega ao TikTok, o código base carregou depois que o evento disparou.

**Passo 4 - Teste**
- Objetivo. Confirmar que os eventos chegam ao TikTok.
- Faça isto. Peça ao usuário que abra o Events Manager, selecione o pixel e use o recurso Test Events enquanto carrega o site e envia uma entrada de teste. A extensão do Chrome TikTok Pixel Helper dá uma leitura no nível da página, e a aba Diagnostics mostra avisos de instalação.
- Espere ver. Pageview no carregamento, depois SubmitForm uma vez por envio, sem avisos em Diagnostics.
- Em caso de erro. Eventos aparecem no Pixel Helper mas não no Events Manager geralmente significa um ID de pixel errado. Linhas duplicadas de SubmitForm significam 2 instalações da tag de evento.

Nota sobre qualidade de leads. O TikTok empurra com força o pareamento do pixel com a Events API para campanhas de leads, e isso é um trabalho server-side com tokens e hash, não um snippet de colar. Quando o usuário quiser, encaminhe por server-side.md.

### Verificação

Tudo observável, por plataforma:

- LinkedIn. A Insight Tag aparece como ativa no Signals Manager depois de tráfego real (conte até 24 horas). A regra de conversão lista campanhas associadas. Um clique real em anúncio seguido de um envio de teste aparece no Campaign Manager em até 24 horas.
- Microsoft. O UET Tag Helper mostra verde em toda página-chave. Um envio produz uma requisição bat.bing.com/action/0. O status da meta passa de Unverified para Recording depois da primeira conversão real.
- TikTok. O Test Events mostra exatamente 1 SubmitForm por envio, o Pixel Helper reporta o ID de pixel correto e o Diagnostics não mostra avisos de header ou de cobertura.

### Falhas comuns

Quando uma checagem falha ou os números parecem errados mais tarde, diagnostique pelos catálogos de falha por plataforma na Parte B deste arquivo (LinkedIn L1 a L8, Microsoft B1 a B9, TikTok T1 a T10, mais a folha de consulta entre plataformas).

## Parte B: referência de diagnóstico

### Diagnóstico do LinkedIn

#### Anatomia da Insight Tag
- variável `_linkedin_partner_id = "1234567"`; script `snap.licdn.com/li.lms-analytics/insight.min.js`
- Noscript: `px.ads.linkedin.com/collect/?pid=<id>&fmt=gif`
- Conversões por evento: `window.lintrk('track', { conversion_id: 12345678 })`
- Console: `window._linkedin_data_partner_ids`, `typeof window.lintrk`

#### Click ID
- `li_fat_id` é anexado com o Enhanced Conversion Tracking ativado (padrão em tags novas); armazenado no cookie first-party `li_fat_id`, 30 dias. idType da CAPI: LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID: a chave de match mais forte além do e-mail em hash.
- O match no navegador, fora isso, depende da sessão logada no LinkedIn (cookies de terceiros): degrada muito com o bloqueio de cookies; tráfego de não membros nunca casa.

#### Modos de falha
- **L1. Tag não instalada/verificada** (MUITO COMUM)
- **L2. Partner ID errado ou conversion_id divergente** (COMUM)
- **L3. Regra de conversão com correspondência de URL mal configurada** (MUITO COMUM, a principal causa específica do LinkedIn): "Exact" quebra com parâmetros anexados INCLUINDO o próprio li_fat_id do LinkedIn; "Starts with" + protocolo quebra em http/https; a tag pode REORDENAR parâmetros de URL. Use "contains" em fragmentos de caminho estáveis.
- **L4. Conversão não vinculada a uma campanha** (COMUM, específico do LinkedIn): regras de conversão sem associação NÃO registram NADA.
- **L5. Dependência de member-match e armadilhas de teste** (falso alarme COMUM): cliques de pré-visualização de anúncio nunca convertem; testar logado na conta do anunciante é suprimido; atraso de 2-24 h. Teste por um clique real em anúncio em aba anônima; espere 24 h.
- **L6. Contagem em dobro por regras de URL sobrepostas** (OCASIONAL): "contains /thank-you" também corresponde a subpáginas.
- **L7. CSP / bloqueador de anúncios / tags duplicadas** (COMUM): a CSP precisa permitir snap.licdn.com + px.ads.linkedin.com; apenas UMA Insight Tag por página.
- **L8. Mudanças de rota em SPA sem rastreamento** (COMUM): chame `window.lintrk('track')` nas mudanças de rota.

#### CAPI do LinkedIn
Caminho de API direta: token sem expiração do Campaign Manager > Signals Manager > Direct API (viável para pequenas empresas). O caminho do Developer Portal precisa de app aprovado + revisão (lento). Identificadores: e-mail em SHA-256 ou li_fat_id. Realidade B2B: a divergência entre e-mail pessoal e corporativo limita as taxas de match. Não há extensão oficial de teste no navegador: use o status do Campaign Manager + checagens de rede.

### Diagnóstico do TikTok

#### Anatomia do pixel
- Global `ttq`; script `analytics.tiktok.com/i18n/pixel/events.js`
- `ttq.load('<id>')`, `ttq.page()`, `ttq.track('SubmitForm'|'Lead'|'Contact')`
- Advanced matching: `ttq.identify({email, phone_number})`

#### Click ID
- `ttclid` → cookie first-party `ttclid`. `_ttp` é o ID do navegador. Os cookies do pixel do TikTok expiram em 13 meses. O ttclid é o sinal de match mais forte da Events API, o _ttp o segundo. Os mesmos riscos de remoção do fbclid.

#### Modos de falha
- **T1. Código base ausente / ID errado** (MUITO COMUM)
- **T2. "Code not installed in header"** (COMUM): carrega tarde demais, eventos em fila descartados
- **T3. Lead dispara no momento errado / parâmetros ausentes** (COMUM): condição de corrida com redirecionamento, problemas de seletor no GTM
- **T4. "First-party cookies not found"** (OCASIONAL): desativado nas configurações do pixel
- **T5. Erros de formato no Advanced Matching** (COMUM): e-mail em minúsculas, telefone em E.164, senão fica inútil em silêncio
- **T6. Supressão por consentimento/bloqueador de anúncios** (MUITO COMUM): tipicamente 10–30% de perda, dependendo do público
- **T7. Deduplicação mal configurada entre Pixel e Events API** (COMUM): dedup por event_id + nome em uma janela de 48 h
- **T8. Falhas de autenticação/payload na Events API** (COMUM): token expirado, timestamps malformados, PII sem hash
- **T9. Navegação em SPA sem rastreamento** (COMUM): chame ttq.page() nas mudanças de rota
- **T10. Nomes de evento legados/com erro de grafia** (OCASIONAL)

#### Events API
Código do pixel + token de acesso de autoatendimento (mais fácil que o do LinkedIn). event_id espelhado com o pixel; e-mail em SHA-256 minúsculo; telefone em SHA-256 E.164; IP+UA brutos; ttclid da URL/cookie. Ferramentas de teste: extensão TikTok Pixel Helper, aba Test Events, aba Diagnostics.

### Diagnóstico do Microsoft Ads (UET)

#### Anatomia da UET
- Script `bat.bing.com/bat.js`; fila global `window.uetq`; ID da tag `{ti:"XXXXXXXX"}`
- Eventos personalizados: `window.uetq.push('event', 'action', {event_category, event_label, event_value})`
- Beacons: `bat.bing.com/action/0?ti=...`

#### Click ID
- O auto-tagging MSCLKID vem ligado por padrão (Settings > Account level options); `msclkid=` → cookie first-party `_uetmsclkid` (~90 d); `_uetsid` sessão, `_uetvid` visitante (13 meses). Riscos de remoção: redirecionamentos, entre domínios (precisa ser carregado manualmente).

#### Modos de falha
- **B1. A falácia "UET instalada = conversões rastreadas"** (MUITO COMUM, a falha nº 1 da Microsoft): a UET só registra atividade bruta; NADA conta até que uma meta de conversão seja criada.
- **B2. Meta de URL de destino nunca corresponde** (MUITO COMUM): barras finais, http/https, maiúsculas e minúsculas, .html, parâmetros anexados. Use "contains".
- **B3. Decodificador de status da meta**: Unverified (ainda sem atividade, espere 24 h) / Tag inactive (sem hits em 24 h) / InactiveDueToTagUnavailable (mudança de permissão) / No recent conversions (a regra não está correspondendo) / Recording. A UI atrasa até 24 h; o UET Tag Helper é em tempo real.
- **B4. Sensibilidade a maiúsculas e minúsculas em metas de evento** (COMUM): a correspondência de action/category/label diferencia maiúsculas de minúsculas.
- **B5. Tag só nas páginas de destino / removida por atualização de tema** (COMUM): precisa estar no site inteiro, incluindo o agradecimento.
- **B6. GTM mal configurado** (COMUM)
- **B7. Lacuna de Consent Mode** (MUITO COMUM desde maio de 2025, amplamente ignorada): a Microsoft exige sinais de consentimento desde 5 de maio de 2025; no modo básico as conversões com consentimento negado são PERDIDAS POR COMPLETO (sem modelagem, ao contrário do Google). Opt-in do Advanced Consent Mode desde fev. de 2026. Usuários de GTM podem herdar o Google Consent Mode pelo toggle "Consent settings" da tag UET: precisa ser ativado explicitamente.
- **B8. Tags UET duplicadas** (OCASIONAL)
- **B9. Copiar metas do Google sem ajustar** (OCASIONAL): campanhas importadas não importam um rastreamento que funcione.

#### Server-side
A Microsoft tem uma Conversions API (UET CAPI). É de autoatendimento onde disponível, usando um token das configurações da tag UET (edite a tag, escolha Use Conversions API, depois Copy Token), embora a página de ajuda da Microsoft ainda diga que nem toda conta a tem (verificado em outubro de 2026). Aceita eventos web, de CRM, offline e de app cujo eventTime esteja nos últimos 7 dias, até 1.000 por lote. Deduplica contra a UET quando ambas enviam o mesmo eventId e eventName na mesma tag (o `event_id` da UET). Fora isso: importações de conversões offline via msclkid capturado no CRM, ou enhanced conversions da UET com e-mail/telefone em hash. Falha: msclkid nunca capturado em campo oculto ou auto-tagging desligado. Teste: extensão UET Tag Helper (verde/amarelo/vermelho), requisições bat.bing.com/action/0, Tracking Status da meta.

### Folha de consulta entre plataformas

| | Meta | LinkedIn | TikTok | Microsoft |
|---|---|---|---|---|
| Host do script | connect.facebook.net | snap.licdn.com | analytics.tiktok.com | bat.bing.com |
| Beacon | facebook.com/tr | px.ads.linkedin.com/collect | analytics.tiktok.com | bat.bing.com/action/0 |
| Global | fbq | lintrk, _linkedin_data_partner_ids | ttq | uetq |
| Click ID → cookie | fbclid → _fbc (90 d; ITP 24 h/7 d) | li_fat_id → li_fat_id (30 d) | ttclid → ttclid (13 meses) | msclkid → _uetmsclkid (~90 d) |
| ID do navegador | _fbp (90 d) | cookies de membro (terceiros) | _ttp (13 meses) | _uetvid (13 meses) |
| Chave de dedup | event_name + event_id | eventId compartilhado entre Insight Tag e CAPI, uma regra de conversão por fonte | event_id + nome, 48 h | no nível da meta |
| Server-side | CAPI (token, em/ph em hash, event_id) | CAPI (token Direct API, e-mail/li_fat_id) | Events API (token, em/ph, ttclid) | Conversions API (token da tag UET, ainda em liberação gradual), ou importações offline via msclkid |
| Ferramenta de teste | Test Events + Meta Ads Data Advisor (antes Pixel Helper) | Apenas o status do Campaign Manager | Test Events + Pixel Helper | UET Tag Helper |

Checagens universais em toda auditoria: banner de consentimento (teste de aceitar vs. recusar); atrito de bloqueadores de anúncios tipicamente 10–30% (dependendo do público); condição de corrida redirecionamento-antes-do-beacon; embeds em iframe; rotas de SPA; agradecimento sem a tag base; instalações duplicadas; conta/ID errado; divergências em regras de URL; higiene de teste (aba anônima, cliques reais em anúncio, atrasos de 24 h).

Fontes principais: trackingplan.com meta pixel; watsspace.com dedup; niblin.com EMQ; ego-digital.io _fbc; measureschool.com; jonloomer.com AEM; bluefroganalytics.com LinkedIn; jacobfilipp.com LinkedIn; b2linked.com ep38; learn.microsoft.com LinkedIn CAPI + click IDs; benly.ai TikTok; admanage.ai TikTok helper; ads.tiktok.com cookies; conversios.io UET; mbadv.agency Microsoft UET; help.ads.microsoft.com.
