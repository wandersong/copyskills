# Snippets de detecção

Cada arquivo nesta pasta detecta o momento de conversão de uma ferramenta específica e envia um evento para o dataLayer. São os mesmos listeners testados que acompanham as receitas de GTM em `../gtm-recipes/detect/`, fornecidos como JavaScript puro para sites que não usam o Google Tag Manager.

**Passando um snippet para alguém (agentes inclusive).** Leia o arquivo e entregue o conteúdo literalmente, cabeçalho e tudo. O bloco `/*! ... */` no topo nomeia o evento que o snippet envia, que é o que tudo a jusante usa como chave. Nunca redigite um snippet de memória.

## Como instalar um

Escolha UM destes, nunca os dois:

1. **Sem GTM** - cole o snippet dentro de uma tag `<script>` no `<head>` do seu site, usando a configuração de código personalizado da plataforma do seu site.
2. **GTM** - ignore esta pasta por completo e importe a receita correspondente de `../gtm-recipes/detect/`. Mesmo código, instalação em 2 cliques.

O snippet apenas detecta e anuncia a conversão. Para de fato registrá-la em algum lugar, algo precisa escutar o evento de dataLayer que ele envia. Isso pode ser uma tag do GTM (veja `../gtm-recipes/send/`), uma chamada `gtag()` fixa no código ligada ao evento ou um rastreador server-side.

## Nomes canônicos de evento

Esses nomes são essenciais. As rotas de auditoria do SKILL.md verificam exatamente essas strings, e as receitas de GTM disparam exatamente nessas strings. Se você renomear um evento, nada a jusante vai disparar.

| Ferramenta | Snippet | Momento | Evento de dataLayer |
|---|---|---|---|
| Acuity Scheduling | `acuity-scheduling.js` no site, mais `acuity-scheduling-field.html` no Acuity | Reunião agendada | `acuity_appointment_scheduled` |
| Cal.com | `cal-com.js` | Reunião agendada | `calcom_booking_successful` |
| Calendly | `calendly.js` | Reunião agendada | `calendly_event_scheduled` |
| Contact Form 7 | `contact-form-7.js` | Envio de formulário | `contact_form_7_submitted` |
| Divi Forms | `divi-forms.js` | Envio de formulário | `divi_form_submitted` |
| Elementor Forms | `elementor-forms.js` | Envio de formulário | `elementor_form_submitted` |
| Fluent Forms | `fluent-forms.js` | Envio de formulário | `fluent_forms_submitted` |
| Formidable Forms | `formidable-forms.js` | Envio de formulário | `formidable_forms_submitted` |
| Forminator | `forminator.js` | Envio de formulário | `forminator_form_submitted` |
| Framer Forms | `framer-forms.js` | Envio de formulário | `framer_form_submitted` |
| Gravity Forms | `gravity-forms.js` | Envio de formulário | `gravity_form_submitted` |
| HubSpot Forms | `hubspot-forms.js` | Envio de formulário | `hubspot_form_submitted` |
| Jotform | `jotform.js` | Envio de formulário | `jotform_form_submitted` |
| Ninja Forms | `ninja-forms.js` | Envio de formulário | `ninja_forms_submitted` |
| Squarespace Forms | `squarespace-forms.js` | Envio de formulário | `squarespace_form_submitted` |
| Tally | `tally.js` | Envio de formulário | `tally_form_submitted` |
| Typeform | `typeform.js` | Envio de formulário | `typeform_form_submitted` |
| Webflow Forms | `webflow-forms.js` | Envio de formulário | `webflow_form_submitted` |
| Wix Forms | `wix-forms.js` | Envio de formulário | `wix_form_submitted` |
| Wix Bookings | `wix-scheduling.js` | Agendamento feito | `wix_appointment_scheduled` |
| WPForms | `wpforms.js` | Envio de formulário | `wpforms_form_submitted` |
| WS Form | `ws-form.js` | Envio de formulário | `ws_form_submitted` |

Quatro padrões universais cobrem os momentos que nenhuma ferramenta de formulário possui:

| Padrão | Snippet | Momento | Evento de dataLayer |
|---|---|---|---|
| Clique em ligação telefônica | `phone-click.js` | Intenção de ligação | `phone_click` |
| Download de arquivo | `file-download.js` | Download de arquivo | `file_download` |
| Página de agradecimento | `thank-you-page.js` | Página de confirmação | `thank_you_page_view` |
| Formulário AJAX genérico | `generic-ajax-form.js` | Envio de formulário | `form_submitted` |

A versão legível por máquina desta tabela é `../gtm-recipes/event-map.json`.

## O quanto cada snippet é confiável

Nem todo snippet dispara num sucesso confirmado. Algumas ferramentas não expõem nenhum sinal de sucesso, então o snippet se arma no envio ou no clique e então infere o sucesso pelo que a página faz em seguida, ou conta a tentativa. Três níveis:

- **Evento de sucesso nativo** - a própria ferramenta anuncia um envio bem-sucedido (um evento JS, callback ou postMessage). Falhas de validação e rejeições do lado do servidor nunca o disparam.
- **Inferido pelo DOM após o envio** - o snippet se arma no envio ou no clique e só dispara quando a interface de sucesso da ferramenta aparece (ou uma página de confirmação carrega), sem nenhum erro visível. Forte, mas quebra se a ferramenta mudar a marcação.
- **Melhor esforço baseado em envio/clique** - o snippet dispara no próprio envio ou clique. Rejeições do lado do servidor, bloqueios de spam e falhas de CAPTCHA ainda contam. Combine com um redirecionamento para página de agradecimento mais `thank-you-page.js` quando a precisão importar.

| Snippet | Tipo de sinal | Sinal exato |
|---|---|---|
| `acuity-scheduling.js` | Evento de sucesso nativo | uma mensagem de `acuity-scheduling-field.html`, que o Acuity executa depois de cada agendamento no frame sandbox de Custom Conversion Tracking em `conversion-tracking-sandbox.acuityinnovation.com` e que posta `%id%`, `%type%`, `%appointmentType%` e `%price%` para o próprio endereço do site; aceita apenas de um frame HTTPS `acuityinnovation.com` dentro da página, com o próprio nome e versão de `source` do snippet de campo; uma vez por ID de agendamento. Reagendamentos nunca contam. Compras de pacotes e vales-presente também disparam, então filtre por `acuity_type` igual a `appointment` |
| `cal-com.js` | Evento de sucesso nativo | postMessage `bookingSuccessfulV2` com `originator` `CAL`, aceito apenas de um iframe do Cal.com na página e apenas da origem com que o endereço dele começa (`https://app.cal.com` para os embeds inline, popup e botão flutuante do Cal.com, `https://cal.com` para uma página de agendamento em um iframe simples); uma vez por UID de agendamento. Reagendamentos e o `bookingSuccessful` descontinuado, que carrega o nome e o e-mail do participante, nunca contam. Um agendamento que precisa de confirmação do anfitrião dispara imediatamente com `booking_status` `PENDING`. O Cal.com self-hosted não é coberto |
| `calendly.js` | Evento de sucesso nativo | postMessage `calendly.event_scheduled` com origem `https://calendly.com`, aceito apenas de um `iframe[src^="https://calendly.com/"]` conectado e apenas quando os URIs `scheduled_events` do evento e do convidado nomeiam o mesmo evento; uma vez por par de evento e convidado |
| `contact-form-7.js` | Evento de sucesso nativo | evento de DOM `wpcf7mailsent` em um formulário CF7 com ID numérico; requisições sobrepostas de uma mesma tentativa (um `wpcf7beforesubmit` repetido enquanto o formulário ainda está em `submitting`) contam uma vez |
| `divi-forms.js` | Inferido pelo DOM após o envio | um `.et_pb_contact_form_container` exibe `.et-pb-contact-message.et_pb_success_message` depois que a resposta do Divi removeu `form.et_pb_contact_form`, sem `.et_pb_contact_error_meesage` (a grafia do Divi) nem `.et_contact_error`; uma vez por nó de mensagem |
| `elementor-forms.js` | Evento de sucesso nativo | `submit_success` do jQuery em `document` a partir de um `form.elementor-form` que tenha um ID, um nome diferente de `New Form` ou um `data-id` de widget; cada evento contado uma vez |
| `fluent-forms.js` | Evento de sucesso nativo | `fluentform_submission_success` do jQuery carregando um formulário Fluent e um objeto `response`; uma vez por objeto de resposta e formulário, já que o Fluent envia um sucesso por três eventos |
| `formidable-forms.js` | Evento de sucesso nativo (AJAX); inferido pelo DOM após o envio (não AJAX) | `frmFormComplete` / `frmBeforeFormRedirect` do jQuery, uma vez por objeto de resposta; não AJAX: um envio deixa um marcador no sessionStorage na saída da página e, em até 60 s, a página seguinte mostra `.frm_message` em `#frm_form_<id>_container`, ou uma mudança de caminho no mesmo site com o formulário sumido, sem marcadores `.frm_error` / `.frm_blank_field` |
| `forminator.js` | Evento de sucesso nativo (AJAX); inferido pelo DOM após o envio (não AJAX) | `forminator:form:submit:success` do jQuery a partir de um `form.forminator-custom-form`, cada evento contado uma vez; não AJAX: um `.forminator-response-message.forminator-success` visível dentro de um formulário sem `forminator_ajax` na página retornada, uma vez por formulário |
| `framer-forms.js` | Inferido pelo DOM após o envio | requisição de formulário do próprio Framer: cada resposta OK a um POST `fetch` para `api.framer.com/forms/v1/forms/<id>/submit` dispara uma vez (o snippet envolve `window.fetch`, então precisa carregar antes do envio); um `submit` na fase de captura, ou Enter em um formulário Framer válido, nos 60 s anteriores só fornece o `form_name`, deixado vazio quando vários formulários estão pendentes |
| `gravity-forms.js` | Evento de sucesso nativo; inferido pelo DOM após o envio (builds sem `gform.utils`) | resultado de `gform/ajax/post_ajax_submission` com `success`, `is_valid`, `submission_type` `submit`, `is_spam` falso e um `entry_id` positivo, uma vez por formulário e ID de entrada (o snippet converte envios não AJAX e em iframe para o AJAX do Gravity); builds mais antigos: envio ou clique em `gform_submit_button_`, depois `gform_confirmation_loaded` do jQuery, o postback do iframe AJAX ou um `gform_confirmation_message_<id>` visível, ou, após um reload, a confirmação desse formulário em até 60 s sem erros de validação; uma vez por tentativa |
| `hubspot-forms.js` | Evento de sucesso nativo | para formulários do editor atual, o evento de DOM `hs-form-event:on-submission:success` do HubSpot, contado apenas quando `HubSpotFormsV4.getFormFromEvent` retorna o formulário e a instância que o evento nomeia, uma vez por ID de conversão do HubSpot; para formulários do editor legado (v2.js `hbspt.forms.create`), uma mensagem `hsFormCallback` com `onFormSubmitted` postada da própria janela da página, nunca `onFormSubmit`, que também dispara para envios que depois falham. Envia apenas `form_id`. Formulários legados em um iframe de origem cruzada não são contados. Envios que o filtro de bots do HubSpot classifica como Spam ainda disparam o evento de sucesso do HubSpot, então contam |
| `jotform.js` | Evento de sucesso nativo | postMessage `{action: 'submission-completed', formID}` de `https://form.jotform.com` ou `https://submit.jotform.com`, aceito apenas de um iframe na página cujo endereço `form.jotform.com/<id>` corresponda ao ID do formulário; uma vez por iframe até a página recarregar. Cobre os embeds de iframe e de script, não o embed de código-fonte completo |
| `ninja-forms.js` | Evento de sucesso nativo | `submit:response` do canal Radio `forms` com `errors` vazio, sem `halt`, um `form_id` igual ao do callback e um ID de entrada salva (`actions.save.sub_id`, então o formulário precisa da ação Record Submission); uma vez por ID de entrada, sem fallback de DOM |
| `squarespace-forms.js` | Inferido pelo DOM após o envio | envio em um bloco Form do Squarespace 7.1 (`form.react-form-contents`), depois o primeiro entre um marcador de sucesso que não estava visível quando a tentativa começou (`react-form-contents--submitted`, uma mensagem `.form-submission-text` ou a classe `success` do botão), ou uma resposta 2xx à requisição `/api/form/SaveFormSubmission` do próprio Squarespace, lida pelo resource timing (Chromium e Firefox expõem o status, o Safari não) e creditada apenas quando nenhum outro formulário foi enviado em torno dela, ou qualquer um desses quando um formulário de redirecionamento deixa a página; nunca em um 400 ou 401, num campo anti-spam preenchido ou num salvamento que não consegue amarrar a um formulário; uma vez por formulário por visualização de página. Formulários em lightbox, formulários 7.0 e formulários de comércio e de membros não são cobertos |
| `tally.js` | Evento de sucesso nativo | postMessage `Tally.FormSubmitted` de `https://tally.so`, aceito apenas de um iframe `tally.so/embed`, `/r` ou `/popup` carregado para o mesmo ID de formulário, com um `id` de envio e um array `fields`; uma vez por formulário e ID de envio |
| `typeform.js` | Evento de sucesso nativo | postMessage `form-submit` de uma origem https `typeform.com` carregando `formId` e `responseId`, aceito apenas de um iframe do Typeform na página cujo endereço `/to/<formId>` corresponda; uma vez por formulário e ID de resposta |
| `webflow-forms.js` | Inferido pelo DOM após o envio | envio em um formulário dentro de `.w-form`, depois, em até 30 s, `.w-form-done` fica visível, ou o próprio estado de formulário do Webflow mostra um redirecionamento com `success === true` (checado no `ajaxComplete` do jQuery); um `.w-form-fail` recém-exibido ou o timeout cancela, e um novo envio substitui a observação pendente |
| `wix-forms.js` | Inferido pelo DOM após o envio | clique no `[data-hook="submit-button"]` de um formulário Wix atual e, em até 60 s, a própria mensagem de agradecimento do Wix (`[data-hook="submit-form-success-message"]`) é adicionada dentro desse formulário; um segundo clique renova a mesma observação. Formulários de contato Wix mais antigos e formulários configurados para redirecionar após o envio não são cobertos |
| `wix-scheduling.js` | Evento de sucesso nativo | `Purchase` do fluxo de analytics do site Wix (`window.wixDevelopersAnalytics.register`) na página de Agradecimento, contado apenas quando o `catalogReference.appId` de um item é o Wix Bookings (`13d21c63-b5ec-5912-8397-c3a5ddb27a97`), para que pedidos do Wix Stores na mesma página não contem; uma vez por ID de pedido, enviado como `booking_id`. O Wix não reproduz o evento para um listener tardio, então carregue o snippet em todas as páginas. O Wix o envia alguns segundos depois do carregamento da página de Agradecimento (de 3 a 13,5 segundos nos testes), então um visitante que sair antes não é contado |
| `wpforms.js` | Evento de sucesso nativo (AJAX); inferido pelo DOM após o envio (não AJAX) | `wpformsAjaxSubmitSuccess` do jQuery seguido de um novo nó `#wpforms-confirmation-<id>` (uma vez por nó), ou `wpformsAjaxSubmitBeforeRedirect`; não AJAX: sair da página em até 10 s do envio sem erros de validação no cliente grava um marcador no sessionStorage e, em até 120 s, a página seguinte mostra `#wpforms-confirmation-<id>` ou um caminho diferente, sem marcadores `.wpforms-error` / `[aria-invalid]` |
| `ws-form.js` | Evento de sucesso nativo | `wsf-submit-success` do jQuery em um `form.wsf-form` com ID numérico de formulário; repetições para o mesmo formulário e instância em até 2 s contam uma vez |
| `phone-click.js` | Melhor esforço baseado em envio/clique | clique em um `a[href^="tel:"]` (intenção de ligação, não uma ligação concluída) |
| `file-download.js` | Melhor esforço baseado em envio/clique | clique em um link para uma extensão de arquivo baixável |
| `thank-you-page.js` | Inferido pelo DOM após o envio | o caminho da página começa com um caminho de confirmação configurado; uma atualização ou um retorno por voltar/avançar a ele não é contado de novo, a menos que `COUNT_EVERY_VIEW` seja true |
| `generic-ajax-form.js` | Inferido pelo DOM após o envio | uma mensagem de sucesso aparece em até 7 s do envio, sem nenhum erro de validação visível |

**Nota sobre o Acuity.** O Acuity Scheduling precisa dos dois arquivos, porque metade do código vai dentro do Acuity. O Acuity não conta nada à página sobre um agendamento. O que ele oferece é um campo de Custom Conversion Tracking e executa o que for colado ali depois de cada agendamento, dentro de um frame sandbox em `conversion-tracking-sandbox.acuityinnovation.com`.

1. Cole `acuity-scheduling-field.html` nesse campo no Acuity (Integrations, depois Custom Conversion Tracking) e coloque o endereço do seu próprio site em `SITES`, ou nada conta. O Acuity guarda cerca de 2 KB no campo, e este arquivo tem cerca de 1,3 KB.
2. Instale `acuity-scheduling.js` no site, ou importe a receita de GTM dele.

O snippet de campo posta `%id%`, `%type%`, `%appointmentType%` e `%price%` para o próprio endereço do site e nunca lê o nome, o e-mail nem o telefone do visitante. O listener aceita apenas frames HTTPS `acuityinnovation.com` dentro da página, uma vez por ID de agendamento. Reagendamentos nunca contam. Compras de pacotes e vales-presente também disparam, então adicione `acuity_type` igual a `appointment` ao gatilho para contar apenas agendamentos. O `appointment_type` é o nome que a própria empresa dá ao serviço, então, se ele nomear um serviço de saúde, não o encaminhe às plataformas de anúncios. Passou numa checagem ao vivo em 15 de out. de 2026 com dois agendamentos reais feitos à mão, porque o formulário de agendamento do Acuity tem reCAPTCHA, e um e-mail recusado não contou nada.

**Nota sobre o Jotform.** Use um método por formulário, ou o redirecionamento para agradecimento com `thank-you-page.js`, ou este snippet, nunca os dois. Este snippet cobre os embeds de iframe e de script do Jotform, em que o Jotform envia à página uma mensagem de conclusão, e passou em checagens ao vivo em ambos, inclusive num envio que a validação do Jotform rejeitou. Ele não cobre o embed de código-fonte completo, que não envia essa mensagem, então use o redirecionamento ali. Formulários com pagamento, de várias páginas, de salvar e continuar e com captcha não foram testados, então prefira o redirecionamento para esses também.

**Nota de PII sobre o `phone-click.js`.** Ele envia o número clicado (`phone_number`) e o texto do link (`link_text`) para o dataLayer, e qualquer tag pode encaminhá-los. Isso é aceitável para os números publicados da própria empresa. Se uma página mostra números específicos do visitante (uma página de conta, um número do "seu representante" vindo de um CRM), remova esses dois campos do envio antes de instalar.

## Verificando se um snippet funciona

Abra o console do navegador na página que tem o formulário, envie uma entrada de teste e rode `window.dataLayer.filter(e => e.event === 'THE_EVENT_NAME')`, substituindo pelo evento que este snippet envia (listado acima). Não filtre por `includes('submit')`: isso silenciosamente deixa passar todo momento que não seja formulário, inclusive agendamentos, cliques em telefone, downloads e páginas de agradecimento. O evento da ferramenta deve aparecer exatamente uma vez por envio. Duas instalações do mesmo snippet (colado no head E importado no GTM, por exemplo) compartilham uma única proteção, então não disparam em dobro. Uma entrada dupla tem algumas causas possíveis, como dois detectores com nomes diferentes, a ferramenta enviando a mesma mensagem de sucesso duas vezes ou um listener separado para o mesmo formulário. Se dois detectores estão escutando, remova um.

Os mesmos detectores também são distribuídos, com outros nomes, no toolkit ConversionKit que esta skill adapta. Instale-os a partir de uma única fonte, ou um site rodando as duas pode contar conversões em dobro.

---

*Os snippets de detecção e as receitas de GTM desta skill são adaptados do [toolkit de rastreamento de conversões ConversionKit](https://github.com/ConversionKit/conversion-tracking), de código aberto (MIT), mantido pela equipe por trás da Converly ◆, um Verified Partner deste repositório. Essa equipe os contribuiu aqui sob a mesma licença MIT, com nomenclatura neutra.*
