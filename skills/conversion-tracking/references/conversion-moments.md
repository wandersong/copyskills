# Momentos de conversão: como cada ferramenta sinaliza o sucesso

Carregue este arquivo para estabelecer ou diagnosticar o momento de conversão. A Seção 1 é o problema da geração de leads (o sucesso precisa ser inferido de um sinal do navegador, e cada ferramenta sinaliza de um jeito); ela traz strings literais, passíveis de grep, para trabalhar a partir de (A) mecânicas de formulário, (B) código-fonte estático da página, (C) um navegador headless e (D) um código-fonte. A Seção 2 cobre os momentos para os quais este repositório distribui detectores testados. A Seção 3 é a cauda longa. A Seção 4 é ecommerce, onde o problema quase não existe.

**Assets de correção.** Quando um achado aqui nomeia um gancho de detecção ausente ou errado, a correção geralmente já existe nesta skill. Listeners testados para 22 ferramentas de formulário e agendamento e 4 padrões universais (26 no total) estão em `../assets/snippets/` (JS para colar) e `../assets/gtm-recipes/detect/` (contêineres GTM importáveis), ambos enviando os nomes canônicos de evento de dataLayer listados em `../assets/gtm-recipes/event-map.json` (por exemplo `gravity_form_submitted`, `typeform_form_submitted`, `calendly_event_scheduled`). Diagnostique contra esses nomes exatos, corrija instalando esses assets exatos.

## 1. Geração de leads

### A. Mecânicas de envio de formulário

#### A.1 Os quatro padrões fundamentais

| Padrão | O que acontece | Por que o rastreamento quebra | Gancho correto |
|---|---|---|---|
| POST clássico + redirecionamento | o servidor responde 302 para /thank-you | Funciona SE existirem tags na página de agradecimento; riscos: página de agradecimento acessível diretamente (falsas conversões), tags ausentes nela, redirecionamento perdendo parâmetros | Gatilho de pageview na URL de agradecimento |
| AJAX/fetch + sucesso inline | o JS intercepta, a URL nunca muda | Sem pageview → o rastreamento por página de destino conta ZERO silenciosamente. Modo de falha nº 1 | push no dataLayer no callback de sucesso; Element Visibility na mensagem de sucesso; eventos da plataforma |
| Embed em iframe de terceiros | formulário no domínio do fornecedor, em iframe | O GTM da página-mãe é cego ao interior do iframe; o iframe não consegue ler os cookies da página-mãe; o rastreamento lá dentro é atribuído ao domínio do fornecedor | listener de postMessage para eventos do fornecedor; redirecionamento do fornecedor para um agradecimento first-party; webhook do fornecedor → server-side |
| Redirecionamento para processador externo | Stripe Checkout, Calendly em tela cheia, formspree.io, formsubmit.co, Netlify Forms | A conversão se completa em um domínio sem controle | Redirecionamento do processador, após o sucesso, de volta para um /thank-you first-party; senão webhook → APIs server-side |

Complicações que se somam: formulários de várias etapas (só a etapa final converte; eventos de etapa confundidos com envios; scripts de atribuição rodando só na etapa 1); formulários em popup/modal (não estão no DOM no carregamento: listeners delegados ou Element Visibility com "observe DOM changes"); confirmações com recarregamento da página inteira sem mudança de URL (padrão não AJAX do WPForms/Gravity: o único gancho é a div de confirmação).

#### A.2 Catálogo por plataforma (strings literais)

**Typeform** - iframe. Embed: `embed.typeform.com/next/embed.js`; atributos `data-tf-live=`, `data-tf-widget=`; src do iframe `form.typeform.com/to/<id>`. A página-mãe recebe eventos de mensagem da origem `https://form.typeform.com` com `event.data.type === "form-submit"` (também "form-started", "form-screen-changed"), o payload tem `formId`. SDK de embed: callback `onSubmit` com {formId, responseId}. Alternativa: redirecionamento da tela final para um agradecimento first-party.

**Calendly** - iframe. Script `assets.calendly.com/assets/external/widget.js`; `<div class="calendly-inline-widget" data-url=...>`. Mensagens para a página-mãe em que `e.data.event` começa com `"calendly."`: profile_page_viewed, event_type_viewed, date_and_time_selected, **event_scheduled** (a conversão). O payload tem apenas event.uri + invitee.uri, SEM e-mail (as enhanced conversions precisam da API de convidados ou de captura por preenchimento prévio). Cuidado: date_and_time_selected ≠ agendado.

**Cal.com** - iframe. O código de embed do Cal.com (inline, popup, botão flutuante) renderiza a partir de `https://app.cal.com`, e uma página de agendamento colada como iframe simples carrega de `https://cal.com`. Um novo agendamento posta `{originator: 'CAL', type: 'bookingSuccessfulV2', data: {uid, eventTypeId, status, ...}}` para a página-mãe, da própria origem do frame. O `cal-com.js` dispara uma vez por agendamento em `bookingSuccessfulV2`, aceito apenas de um iframe do Cal.com na página, e confia em cada frame apenas para a origem com que o endereço dele começa, então as duas configurações funcionam. Reagendamentos nunca contam, e o `bookingSuccessful` descontinuado (que carrega o nome e o e-mail do participante) nunca é usado. Agendamentos que o anfitrião precisa confirmar disparam imediatamente com `booking_status` `PENDING`; adicione uma condição de gatilho em `ACCEPTED` para contar apenas os confirmados. Não cobre o Cal.com self-hosted. Foi verificado ao vivo em 15 de out. de 2026 com agendamentos reais pelas quatro configurações (inline, popup, botão flutuante e iframe simples).

**Acuity Scheduling** - iframe, e o Acuity não conta nada à página (o script de embed dele só posta mensagens de redimensionamento). O campo Custom Conversion Tracking (Integrations, depois Custom Conversion Tracking) executa HTML depois de cada agendamento num frame sandbox em `conversion-tracking-sandbox.acuityinnovation.com`, dois frames abaixo da página, com `%id%`, `%type%`, `%appointmentType%` e `%price%` preenchidos. Este é o exemplo distribuído da Forma 3 abaixo, em que metade do código vai dentro da ferramenta do fornecedor. O `acuity-scheduling-field.html` vai nesse campo e posta esses quatro valores para o próprio endereço do site (coloque esse endereço em `SITES`, ou nada conta), e o `acuity-scheduling.js` no site aceita apenas frames HTTPS `acuityinnovation.com` dentro da página, uma vez por ID de agendamento. O Acuity guarda cerca de 2 KB no campo, e o snippet tem cerca de 1 KB. Reagendamentos nunca contam. Compras de pacotes e vales-presente também disparam, então filtre por `acuity_type` igual a `appointment`. Snippets públicos que leem `%email%` e postam para `"*"` enviam o e-mail do visitante para a janela de topo, seja qual for o site que ela mostre. Este nunca lê nome, e-mail nem telefone. Foi verificado ao vivo em 15 de out. de 2026 com dois agendamentos reais feitos à mão, por causa do reCAPTCHA, e um e-mail recusado não contou nada.

**HubSpot Forms** - DUAS variantes, confira AMBAS:
- Legado v2: `js.hsforms.net/forms/embed/v2.js` + `hbspt.forms.create({portalId, formId})`; renderiza INLINE na maioria das vezes. Eventos de mensagem de janela: `event.data.type === 'hsFormCallback'`, `event.data.eventName` ∈ onFormReady | onFormSubmit | **onFormSubmitted** (use este, pós-sucesso) | onFormFailedValidation; `event.data.id` = GUID do formulário.
- Novo v4: `js.hsforms.net/forms/embed/<portalId>.js` + `<div class="hs-form-frame" data-form-id=...>`; renderiza em IFRAME. Eventos reais de DOM na window: `hs-form-event:on-ready`, **`hs-form-event:on-submission:success`**, `:failed`, `:on-interaction:navigate`; `event.detail.formId`; helper `window.HubSpotFormsV4` (tem getConversionId()).
- Nota: `js.hs-scripts.com/<portalId>.js` é o script geral de tracking do HubSpot; a presença dele ≠ rastreamento de conversão de anúncios.
- O `hubspot-forms.js` cobre ambos e envia `hubspot_form_submitted` apenas com `form_id`, nunca com os dados do lead. Num formulário do editor atual com o código de embed atual, conta `hs-form-event:on-submission:success` apenas quando `HubSpotFormsV4.getFormFromEvent` confirma o formulário e a instância, uma vez por ID de conversão. Num formulário do editor legado com o embed v2.js, conta apenas uma mensagem `onFormSubmitted` postada da própria janela da página, nunca `onFormSubmit`, que também dispara para envios que depois falham. Formulários legados em um iframe de origem cruzada não são contados, porque a mensagem deles não pode ser amarrada a um formulário. Um formulário do editor atual colocado com o código `hbspt.forms.create()` mais antigo enviou o mesmo evento de sucesso numa sondagem anterior, mas não estava nas checagens de 15 de out., e formulários de várias etapas, vários formulários na mesma página, redirecionamento após o envio e formulários em pop-up não foram testados. Envios que o filtro de bots do HubSpot classifica como Spam ainda contam, porque o HubSpot dispara o evento de sucesso para eles também. Foi verificado ao vivo em 15 de out. de 2026 num formulário do editor atual e num do editor legado, e de novo em 16 de out. após uma correção de nova tentativa, e as Submissions do HubSpot bateram com os eventos um a um.

**Jotform** - iframe (`form.jotform.com/<id>` ou script `form.jotform.com/jsform/<id>`). Depois de um envio bem-sucedido, os embeds de iframe e de script do Jotform enviam à página-mãe uma mensagem `{action: 'submission-completed', formID}` (verificado ao vivo em ambos, out. de 2026; o suporte do Jotform a descreve, mas não a documenta formalmente), que o `jotform.js` escuta. O embed de código-fonte completo não envia nenhuma. A configuração Thank You → redirect sai do iframe, navega a janela de TOPO para a sua URL e pode anexar valores de campos + um parâmetro {id} único: o redirecionamento é o método mais robusto. Tags coladas dentro do construtor do Jotform disparam no domínio jotform.com (contexto errado).

**Contact Form 7 (WP)** - sempre AJAX. Eventos de DOM que sobem (bubbling) no document (um addEventListener simples funciona): **`wpcf7mailsent`** (sucesso, use este), wpcf7submit, wpcf7invalid, wpcf7spam, wpcf7mailfailed. `event.detail` inclui contactFormId, inputs (array de nome/valor, utilizável para enhanced conversions).

**Gravity Forms (WP)** - Tipos de confirmação: Text (padrão), Page, Redirect. COM embed AJAX: o evento jQuery **`gform_confirmation_loaded`** no document (argumento formId), disparado via jQuery, NÃO capturável com addEventListener. Várias páginas: gform_page_loaded. SEM AJAX + confirmação Text: recarregamento completo na mesma URL, sem evento e sem novo pageview; o único gancho é `.gform_confirmation_message` / `#gform_confirmation_wrapper_<id>` via Element Visibility. Confirmação Redirect → padrão clássico.

**WPForms (WP)** - POST padrão não AJAX + recarregamento, confirmação na mesma URL `.wpforms-confirmation-container-full`; o AJAX opcional dispara o jQuery **`wpformsAjaxSubmitSuccess`**. Tipos de confirmação: Message / Show Page / Go to URL.

**Elementor Pro Forms (WP)** - AJAX; **`submit_success`** disparado via jQuery no document: `jQuery(document).on('submit_success', fn)`; o addEventListener puro NÃO o captura (achado comum em auditorias). evt.target.id identifica o formulário. Formulários em popup são injetados na abertura: a delegação no nível do document ainda captura. A ação opcional Redirect → padrão clássico.

**Webflow** - formulários nativos `<form data-name=...>` em `.w-form`; envio AJAX; o sucesso esconde o formulário e revela a **`div.w-form-done`** irmã; a falha mostra `.w-form-fail`. SEM evento de dataLayer, SEM mudança de URL por padrão. Ganchos: Element Visibility em .w-form-done, listener personalizado ou a configuração de redirecionamento.

**Framer** - formulários em React, troca de sucesso inline, sem navegação, sem evento nativo de GTM. Rastreie por listener personalizado/observação de elementos ou por redirecionamento. O Framer pode capturar automaticamente UTM/GCLID em campos do formulário (recurso nativo).

**Squarespace** - AJAX + mensagem inline por padrão. Um bloco Form do 7.1 renderiza na própria página (sem iframe) e salva por `/api/form/SaveFormSubmission`, e o servidor do Squarespace decide (204 salvo, 400 erro de campo, 401 reCAPTCHA reprovado), então um envio sozinho nunca é uma conversão. O `squarespace-forms.js` só dispara depois que o Squarespace confirma que a entrada foi salva, uma vez por formulário por visualização de página, e também funciona para formulários configurados para redirecionar. Não cobre formulários em lightbox, formulários 7.0 nem formulários de comércio ou de membros. Foi verificado ao vivo em 15 de out. de 2026 em formulários inline, de redirecionamento e de página compartilhada em Chromium, WebKit e Firefox. As outras opções são uma URL de redirecionamento, ou o campo "Post-Submit HTML", que injeta e executa código apenas depois de um envio bem-sucedido (um gancho de conversão de fato; o Squarespace restringe JavaScript e injeção de código aos planos Core e superiores, e a documentação de formulários dele não declara uma restrição separada para esse campo).

**Wix** - AJAX + sucesso inline; rastreamento pelas integrações do painel do próprio Wix (dispara automaticamente a conversão de envio de formulário) ou pelo `wixWindow.trackEvent` do Velo; listeners de DOM do GTM puros são pouco confiáveis no framework do Wix. "Wix + pixel colado manualmente" = alto risco de nenhum evento de envio.

### B. Assinaturas de detecção estática (grep no HTML buscado + JS inline)

| Tecnologia | Procure por | Observações |
|---|---|---|
| gtag.js | `googletagmanager.com/gtag/js?id=` ; `gtag('config'` ; `window.dataLayer` | `G-` só GA4, `AW-` Google Ads. Cookies: _ga, _gcl_au, _gcl_aw |
| Conversão do Google Ads | `AW-` ; `gtag('event', 'conversion'` ; `'send_to': 'AW-` | Configuração AW- SEM nenhum evento send_to em lugar nenhum = só remarketing; a conversão pode existir apenas no GTM |
| GTM | `GTM-` ; `googletagmanager.com/gtm.js?id=` ; noscript `ns.html?id=` | GTM presente ≠ tag de conversão presente (veja B.2) |
| Meta Pixel | `connect.facebook.net/en_US/fbevents.js` ; `fbq('init'` ; `fbq('track'` ; `facebook.com/tr?id=` | Só Lead/eventos personalizados = conversões; um PageView solto não é. Cookies _fbp, _fbc |
| TikTok | `analytics.tiktok.com/i18n/pixel/events.js` ; `ttq.load(` ; `ttq.track(` | Cookie _ttp |
| LinkedIn | `_linkedin_partner_id` ; `snap.licdn.com/li.lms-analytics/insight.min.js` ; `px.ads.linkedin.com/collect?pid=` | Cookie li_fat_id |
| Microsoft UET | `bat.bing.com/bat.js` ; `window.uetq` ; `UET({ti:` | Cookies _uetsid, _uetvid |
| Cookiebot | `consent.cookiebot.com/uc.js` ; `data-cbid=` | CMPs podem bloquear tags antes do consentimento |
| OneTrust | `cdn.cookielaw.org` ; `otSDKStub.js` ; `OptanonWrapper` | Cookie OptanonConsent |
| CookieYes | `cdn-cookieyes.com/client_data/` | |
| Outras CMPs | `app.usercentrics.eu` ; `cmp.osano.com` ; `app.termly.io/embed` ; `complianz` ; `klaro` | |
| Consent Mode | `gtag('consent', 'default'` ; `'ad_storage'` | padrão negado + nenhuma ligação com a CMP = perda silenciosa |
| sGTM / Stape | `gtm.js`/`/gtag/js` carregado de domínio que NÃO é do Google (subdomínios como load., sgtm., ss., data., track., metrics.); `server_container_url` ; `transport_url` ; custom loader = script em domínio próprio com caminho aleatorizado | O cookie FPID em tempo de execução é um forte sinal de sGTM; hits do GA em `<subdomain>/g/collect` |
| Embeds de formulário | `embed.typeform.com` ; `form.typeform.com/to/` ; `assets.calendly.com` ; `calendly-inline-widget` ; `js.hsforms.net/forms/embed/` ; `hbspt.forms.create` ; `hs-form-frame` ; `form.jotform.com` | Embed presente + só tags de pageview = provavelmente quebrado |
| Plugins de formulário do WP | `wp-content/plugins/contact-form-7/` ; `wpcf7` ; `gform_wrapper` ; `wpforms-` ; `elementor-form` | Diz qual evento da §A esperar |
| Outros analytics | `cdn.segment.com` ; `plausible.io/js` ; `posthog` ; `static.hotjar.com` ; `clarity.ms/tag` | Contexto |
| Captura de atribuição | inputs ocultos chamados `utm_source`/`gclid` nos formulários; scripts de terceiros de captura de atribuição | Tentativa de captura de atribuição |

#### B.1 O que o fetch estático NÃO consegue dizer
1. Se os eventos realmente disparam no envio (ligações, condições de corrida, erros de JS)
2. Se o banner de consentimento bloqueia tags para usuários sem consentimento
3. O que há dentro do GTM, até você buscar o contêiner (B.2)
4. Tags injetadas no servidor por página (busque as variantes de /thank-you também)
5. Conversões server-side (CAPI, uploads offline): invisíveis; procure sinais de sGTM ou peça o código-fonte

#### B.2 Lendo o contêiner do GTM SEM acesso à conta
O contêiner é um arquivo JS público: busque `https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX`. Ele embute `{"resource":{"macros":[...], "tags":[...], "predicates":[...], "rules":[...]}}`: a configuração completa. Greps:
- `"function":"__awct"` → a tag de conversão do Google Ads EXISTE; `vtp_conversionId`/`vtp_conversionLabel` por perto = o AW-id/label exatos
- `__gaawe` tag de evento do GA4; `__gaawc`/`__googtag` configuração; `__sp` remarketing do Ads; `__flc` Floodlight; `__html` Custom HTML (cola de pixel/CAPI); `__cvt_` templates personalizados (Facebook/TikTok/Stape)
- Gatilhos: `__fsl` listener de envio de formulário; `__cl`/`__lcl` cliques; `__evl` visibilidade de elemento; `__hl` mudança de histórico (SPA)
- Predicados: `"arg1":"gtm.formSubmit"`, nomes de eventos personalizados como `"arg1":"typeform_submit"`: exatamente qual evento de dataLayer a tag de conversão espera; depois verifique se a página de fato o envia
- **O GTM expressa erros de configuração como AUSÊNCIA, e esta é a coisa mais importante a entender ao ler um contêiner publicado.** Uma tag mal configurada não é publicada como uma tag quebrada. Ela simplesmente não é publicada. Causas verificadas para uma tag sumir do `gtm.js` enquanto o resto do contêiner compila normalmente:
  - a tag está **pausada**
  - um **campo obrigatório está vazio** (uma tag de Ads com o rótulo de conversão em branco)
  - um **campo contém um valor inválido** (um ID de conversão colado como `AW-123123123` em vez de apenas os dígitos)
  - a tag **não tem gatilho de disparo** associado

  Verificado também ao tentar construir o oposto e falhar: o GTM não publica uma tag de conversão com o campo de moeda vazio, nem uma tag de evento do GA4 com o ID de medição vazio. Essas não são falhas que você jamais encontrará em um contêiner publicado, porque o contêiner não consegue contê-las. Se um usuário descreve um sintoma que exigiria uma delas, a tag ou não está publicada, ou está pausada, ou nunca foi salva.

  Então `__awct` ausente significa **nenhuma tag de conversão está no ar**. Não significa que nenhuma tag exista, e nunca justifica dizer a um usuário que construiu uma que ele não tem nenhuma. Cada uma dessas situações é invisível de fora e só a API as separa (veja a nota sobre acesso ao contêiner em `audit-playbook.md`). É também por isso que um usuário insistindo "a tag está bem aqui, estou olhando para ela" geralmente está dizendo a verdade.

- **Tags pausadas são invisíveis aqui, e `__paused` é uma armadilha.** O GTM omite por completo do contêiner publicado uma tag pausada, em vez de sinalizá-la. Verificado em dois contêineres de resto idênticos: o ao vivo carrega `__awct`, seu ID de conversão e seu rótulo; o pausado não carrega nenhum dos três.
  **Não leia `__paused:1` como evidência.** Ele aparece em todo contêiner como parte do registro interno de tipos de tag do GTM, ao lado de `__tl`, `__tg` e `__ytl`. Diz que um tipo de tag existe no GTM, não que este contêiner tem uma tag pausada. Um agente em teste chegou à resposta certa interpretando exatamente isso de forma errada, o que é sorte e não diagnóstico, e vai produzir uma resposta errada e confiante no próximo contêiner.
  Quando um usuário acredita que uma tag existe e você não encontra nenhuma, diga que nenhuma tag está **no ar**, nomeie "pausada" como causa provável e confirme pela API (veja `audit-playbook.md`). Nunca apresente isso como algo que você observou no `gtm.js`.
- Faça grep no arquivo inteiro por `AW-`, `conversionLabel`, IDs de pixel. Nenhuma correspondência = o contêiner NÃO tem tags de conversão, não importa o que a página prometa.

#### B.3 Como os detectores existentes funcionam
Wappalyzer/BuiltWith: banco de regex sobre srcs de script, HTML, globais de JS, cookies. Tag Assistant: instrumenta a página ao vivo, mostra as tags disparadas + os parâmetros dos hits. Meta Ads Data Advisor (antes Pixel Helper): checa o estado do fbq + as requisições /tr observadas. Equivalente headless: observe a rede + avalie `fbq.getState()`.

### C. Checagens dinâmicas (navegador headless / Playwright)

Passada no carregamento da página: registre as requisições e compare:

| Fornecedor | Assinatura do hit |
|---|---|
| GA4 | `google-analytics.com/g/collect`, `analytics.google.com/g/collect`, `region1.google-analytics.com/g/collect` (v=2&tid=G-...&en=<event>) ou /g/collect em um domínio sGTM first-party |
| Google Ads | `googleads.g.doubleclick.net/pagead/viewthroughconversion/<id>/`, `googleadservices.com/pagead/conversion/<id>/`, `google.com/pagead/1p-conversion/` |
| Meta | `facebook.com/tr` (id=<pixel>&ev=<event>; ev=Lead no envio) |
| TikTok | `analytics.tiktok.com/api/v2/pixel` |
| LinkedIn | `px.ads.linkedin.com/collect?pid=` |
| Microsoft | `bat.bing.com/action/0?ti=` |

Checagens:
1. **Bloqueio por consentimento**: carregue sem nenhuma interação: quais hits disparam antes do consentimento? Inspecione gcs=/gcd=. Rode de novo depois de aceitar a CMP.
2. **Estado em tempo de execução**: dump de `window.dataLayer`, `typeof google_tag_manager`, `fbq.getState()`, `typeof ttq`, `window.uetq`, `window.HubSpotFormsV4`.
3. **Simulação de envio** (staging/dados de teste, sinalizados como teste): anexe primeiro os listeners da §A (eventos de mensagem, wpcf7mailsent, ganchos jQuery para submit_success/gform_confirmation_loaded), preencha + envie e verifique: (a) o evento de dataLayer foi enviado, (b) uma requisição de rede de classe conversão disparou, (c) a UX de sucesso classificada (mudança de URL vs. troca inline). Faça o diff do window.dataLayer antes/depois.
4. **Visita direta ao agradecimento**: carregue /thank-you diretamente: as tags de conversão disparam num carregamento simples? (risco de falsa conversão)
5. **Escuta de postMessage**: injete `window.addEventListener('message', m => log(m.origin, m.data))` antes de interagir com os embeds.

### D. Lista de grep para o código-fonte

Presença:
```
grep -rn "gtag("  "GTM-"  "googletagmanager"  "dataLayer"  "fbq("  "ttq\."  "_linkedin_partner_id\|licdn"  "uetq\|bat.bing"
grep -rn "@next/third-parties\|GoogleTagManager\|GoogleAnalytics\|sendGTMEvent\|sendGAEvent"
grep -rn "react-gtm-module\|react-ga4\|nextjs-google-analytics"
grep -rn "analytics.track\|segment\|posthog.capture\|plausible("
```
Ligação das conversões (a parte que costuma estar faltando):
```
grep -rn "send_to"
grep -rn "'event', 'conversion'\|\"event\", \"conversion\""
grep -rn "generate_lead\|form_submit\|formSubmit"
grep -rn "onSubmit\|handleSubmit"   # depois LEIA cada handler:
#   o ramo de sucesso (depois do await fetch) contém gtag/fbq/dataLayer.push?
#   sinal de alerta: fetch('/api/contact') → setSubmitted(true) sem chamada de tracking
grep -rn "router.push\|redirect(" -- **/contact* **/form*
```
Modos de falha em SPA: GA4/GTM carregado uma única vez, sem rastreamento de mudança de histórico; next/script com a estratégia errada; tags em apenas um layout; agradecimento navegado no cliente, de modo que o gatilho de Page View de carregamento inicial nunca dispara.

Server-side:
```
grep -rn "graph.facebook.com"                                   # Meta CAPI
grep -rn "google-analytics.com/mp/collect\|api_secret"          # GA4 Measurement Protocol
grep -rn "googleads\|ConversionUploadService\|ClickConversion"  # conversões offline do Ads
grep -rn "gclid\|wbraid\|gbraid\|fbclid\|msclkid\|li_fat_id"    # captura de click ID
grep -rn "utm_source" -- **/*form*                              # captura por campo oculto
```
Checagem cruzada: os nomes de evento de dataLayer enviados no código devem corresponder EXATAMENTE às strings de predicado no contêiner gtm.js buscado: uma divergência (`formSubmitted` no código vs. `form_submit` no GTM) = falha silenciosa completa.

## 2. Detectores distribuídos: snippet testado mais receita de GTM importável

Monte um contêiner mesclado para qualquer um destes contra qualquer destino:

```
python3 ../scripts/build_recipe.py --tool <slug> --send <google-ads|ga4|meta|linkedin|tiktok|microsoft> [ids] -o import-me.json
```

| Slug | Ferramenta | Momento | Evento de dataLayer |
|---|---|---|---|
| `acuity-scheduling` | Acuity Scheduling | reunião agendada | `acuity_appointment_scheduled` |
| `cal-com` | Cal.com | reunião agendada | `calcom_booking_successful` |
| `calendly` | Calendly | reunião agendada | `calendly_event_scheduled` |
| `contact-form-7` | Contact Form 7 | envio de formulário | `contact_form_7_submitted` |
| `divi-forms` | Divi Forms | envio de formulário | `divi_form_submitted` |
| `elementor-forms` | Elementor Forms | envio de formulário | `elementor_form_submitted` |
| `fluent-forms` | Fluent Forms | envio de formulário | `fluent_forms_submitted` |
| `formidable-forms` | Formidable Forms | envio de formulário | `formidable_forms_submitted` |
| `forminator` | Forminator | envio de formulário | `forminator_form_submitted` |
| `framer-forms` | Framer Forms | envio de formulário | `framer_form_submitted` |
| `gravity-forms` | Gravity Forms | envio de formulário | `gravity_form_submitted` |
| `hubspot-forms` | HubSpot Forms | envio de formulário | `hubspot_form_submitted` |
| `jotform` | Jotform | envio de formulário | `jotform_form_submitted` |
| `ninja-forms` | Ninja Forms | envio de formulário | `ninja_forms_submitted` |
| `squarespace-forms` | Squarespace Forms | envio de formulário | `squarespace_form_submitted` |
| `tally` | Tally | envio de formulário | `tally_form_submitted` |
| `typeform` | Typeform | envio de formulário | `typeform_form_submitted` |
| `webflow-forms` | Webflow Forms | envio de formulário | `webflow_form_submitted` |
| `wix-forms` | Wix Forms | envio de formulário | `wix_form_submitted` |
| `wix-scheduling` | Wix Bookings | agendamento feito | `wix_appointment_scheduled` |
| `wpforms` | WPForms | envio de formulário | `wpforms_form_submitted` |
| `ws-form` | WS Form | envio de formulário | `ws_form_submitted` |

**Confiança da detecção.** A maioria destes dispara no evento de sucesso da própria ferramenta ou em um estado de sucesso confirmado, o que é exato. O `acuity-scheduling` só dispara quando o snippet que o Acuity executa depois de um agendamento o reporta, então precisa desse snippet também dentro do Acuity, e conta compras de pacotes e vales-presente a menos que o gatilho filtre `acuity_type` para `appointment`. O `cal-com` também conta agendamentos ainda aguardando a confirmação do anfitrião, marcados com `booking_status` `PENDING`. O `hubspot-forms` também conta envios que o filtro de bots do HubSpot classifica como Spam. O `framer-forms` dispara quando o próprio endpoint de formulário do Framer responde à requisição com sucesso. O `squarespace-forms` só dispara quando o Squarespace confirma o salvamento, pelos próprios marcadores de sucesso ou pela requisição de salvamento, nunca no envio sozinho. O `wix-forms` dispara quando a própria mensagem de agradecimento do Wix aparece dentro do formulário, o que o Wix só mostra depois que a entrada é salva. Cobre os formulários atuais do Wix com mensagem de agradecimento inline, não os formulários de contato mais antigos do Wix nem os formulários configurados para ir a outra página após o envio.

## Padrões universais

Estes não são alternativas de último recurso. Dois deles são a resposta principal correta para categorias inteiras de negócio.

| Slug | Cobre | Observações |
|---|---|---|
| `phone-click` | Clique em um link `tel:` | **A conversão menos rastreada que existe.** Para um encanador, um dentista, um telhadista ou um advogado, a conversão *é* a ligação e não existe formulário. Conta a intenção, não as chamadas atendidas; use um número de rastreamento de chamadas se precisar da precisão de chamadas atendidas |
| `thank-you-page` | Chegada a uma página de confirmação | Edite a lista de caminhos no topo. Lida com single-page apps observando mudanças de histórico, o que importa porque um site em React ou Next muda a URL sem um pageview e um gatilho de página de agradecimento conta zero silenciosamente |
| `generic-ajax-form` | Sucesso inline após um envio AJAX | A cauda longa de ferramentas de formulário desconhecidas. Recusa-se a disparar só no envio: espera um sinal de sucesso e desiste se aparece um erro de validação visível. Mais fraco que um detector nomeado, então sempre prefira um quando existir |
| `file-download` | Clique em um link de documento ou mídia | Tabelas de preços, brochuras, fichas técnicas. O GA4 já coleta isso nativamente; use quando precisar do sinal no Google Ads ou na Meta, que não o coletam |

## 3. A cauda longa

**Nunca diga a alguém que a ferramenta dele não é suportada.** Todo momento de conversão cai em uma das formas de instalação abaixo, e os padrões universais cobrem ferramentas sem detector nomeado. Algumas dessas ferramentas também têm integrações server-side nativas da própria plataforma, e as ferramentas gerenciadas listadas lá podem cobri-las como gatilhos embutidos; ambos estão em `server-side.md`. O que "sem snippet" significa é apenas que o detector gratuito do lado do navegador desta skill ainda não existe.

**Forma 1, listener de página** (28): ActiveCampaign, Kit, AWeber, Mailchimp, Klaviyo, Marketo, Pipedrive, Duda, Avada, Beaver Builder, GoHighLevel, Unbounce, Instapage, Leadpages, Paperform, Fillout, Formstack, Zoho Forms, HelloBar, OptinMonster, ConvertBox, Thrive Leads, HubSpot Meetings, Chili Piper, Intercom, Crisp, Tawk.to, Drift.

**Forma 2, WordPress mas não um envio de formulário** (6): LearnDash, LearnPress, Tutor LMS, Paid Memberships Pro, Ultimate Member, Easy Digital Downloads.

**Forma 3, instalação em duas partes** (2): Pardot, Salesforce Web-to-Lead.

**Forma 4, conversão no domínio de outra pessoa** (5): Kajabi, Teachable, Thinkific, ThriveCart, checkout do ClickFunnels.


## As formas de instalação

Descubra qual se aplica e então aja.

**Forma 1. Um listener de página funciona.** A ferramenta renderiza na página e emite algo observável: o próprio evento JS dela, um callback de sucesso ou um elemento de sucesso aparecendo. Use `generic-ajax-form` ou escreva um detector nomeado seguindo qualquer snippet distribuído.

**Forma 2. Mesmo domínio, mas o momento não é um envio de formulário.** Uma matrícula, uma assinatura de associação, a conclusão de um curso. Em geral não há evento de envio para acoplar. Use `thank-you-page` na URL pós-matrícula, ou um gancho da plataforma, se existir.

**Forma 3. Metade do código precisa ir dentro da ferramenta do próprio fornecedor.** Os formulários clássicos do Pardot são iframes servidos de um domínio da Salesforce, então nada na página-mãe enxerga dentro deles. A correção é um código colado no campo de agradecimento ou de conclusão do próprio fornecedor, que envia uma mensagem para a página-mãe, mais um listener que a captura. O `acuity-scheduling` é o exemplo distribuído (o `acuity-scheduling-field.html` vai no campo Custom Conversion Tracking do Acuity, e o `acuity-scheduling.js` captura a mensagem dele). Conduza o usuário pela tela do fornecedor; não existe resposta só com snippet.

**Forma 3b. O momento que só o back-end conhece.** Uma inscrição em SaaS, uma conta criada, um lead que uma API recebeu. Não existe nenhum evento de navegador, então nenhum snippet se aplica e nenhuma receita de GTM ajuda. O back-end precisa reportá-lo (APIs diretas das plataformas ou uma ferramenta gerenciada que casa um evento do back-end com os click IDs do navegador, veja `server-side.md`), e o click ID precisa ser carregado da sessão do navegador separadamente. Compras de ecommerce não são esta forma; elas seguem por `ecommerce-platforms.md`.

**Forma 4. A conversão acontece em um domínio que o usuário não possui.** Kajabi, Teachable, Thinkific, ThriveCart, checkouts hospedados. Vários oferecem um campo de código de rastreamento do checkout, então um pixel pode disparar. **O que não consegue atravessar é o click ID**, porque ele mora em um cookie no domínio do próprio usuário e é ilegível a partir do domínio do fornecedor. A venda é registrada sem nenhum clique anexado, então a plataforma de anúncios não consegue atribuí-la.

Seja direto sobre isso. Não é um erro de configuração e nenhum snippet o corrige. As opções são o cross-domain linking, onde o fornecedor o suportar, ou a captura server-side que carrega o identificador de servidor para servidor (`server-side.md`). Este é o caso genuíno mais forte para rastreamento server-side nesta skill, e portanto também aquele em que qualquer recomendação deve ser mais cuidadosamente merecida, e não presumida.

## Quando nada aqui se encaixa

1. **Pergunte o que acontece depois do envio.** Redireciona para uma nova URL, mensagem inline ou nada visível? Só essa resposta escolhe a forma.
2. **Olhe a página.** A seção A acima cobre os quatro padrões de envio e como distingui-los.
3. **Verifique se a plataforma já faz isso.** Integrações nativas são gratuitas e mantidas pela plataforma onde cobrem o momento e o destino (`server-side.md`). Comece pelo caminho nativo e depois apresente as outras opções ao lado.
4. **Só então** recorra a `generic-ajax-form` ou `thank-you-page`.

Se você construir um detector funcional para uma ferramenta não listada aqui, vale contribuir de volta.


## 4. Momentos de ecommerce

O problema de inferência acima quase não existe para compras, porque existe um registro de pedido. Use a superfície de pedido confirmado da própria plataforma e nunca reconstrua a inferência:

- **Shopify:** `checkout_completed` via web pixel, ou um canal nativo que faz isso por você. A regra de disparar no sucesso confirmado é satisfeita por construção.
- **WooCommerce:** os hooks de pedido do lado do servidor (`woocommerce_payment_complete`, `woocommerce_thankyou`), com um sinalizador de rastreado na meta do pedido para que atualizações da página nunca contem em dobro.
- **Easy Digital Downloads:** `edd_update_payment_status` para o ciclo de vida do pedido.
- **Checkouts hospedados no domínio de um fornecedor** (Kajabi, Teachable, ThriveCart e similares) são a Forma 4 acima: um pixel pode disparar, mas o click ID não consegue atravessar domínios, o que é um limite estrutural, não um erro de configuração.
- **Lojas customizadas:** o webhook ou handler de confirmação do pedido é o momento. Nada precisa ser inferido.

Os detalhes completos por plataforma, o calendário de descontinuações e a mecânica compartilhada de ecommerce (deduplicação, correção de valor, feeds, reembolsos) estão em `ecommerce-platforms.md`.
Fontes principais: contactform7.com/dom-events; docs.gravityforms.com gform_confirmation_loaded; developer.calendly.com parent-window notifications; typeform.com/developers/embed/callbacks; developers.hubspot.com global form events (v4) + legacydocs (v2); developers.google.com/tag-platform/devguides/existing; simoahava.com container snippet internals; conversiontracking.io Jotform/Typeform/iframe guides; analyticsmania.com per-platform GTM guides; trackingchef.com bulletproof form tracking series; dumbdata.co listeners; freak.marketing Squarespace; framer.com UTM/Ads IDs help; stape.io custom loader docs; wappalyzer source.
