# Rastreamento do lado do navegador: o caminho gratuito completo

Carregue este arquivo para instalar pixels e tags diretamente, ou via Google Tag Manager com o sistema de receitas desta skill. Esse caminho é gratuito, de autoatendimento e completo; para destinos só de analytics é um bom padrão, embora o server-side ainda recupere as conversões que os bloqueadores de anúncios impedem e dê números mais precisos. Quando o destino é uma plataforma de anúncios, declare o seu teto com honestidade, e o teto são duas coisas. Algumas conversões, tipicamente 10–30% dependendo do público, nunca são creditadas ao anúncio (bloqueadores de anúncios, limites de cookie do Safari e jornadas entre dispositivos em que o anúncio é clicado em um e a conversão acontece em outro; magnitudes em `discrepancies.md`), e uma tag padrão leva apenas o click ID, o endereço IP e o user agent. As tags do navegador também podem enviar e-mail e telefone em hash (Enhanced Conversions for web do Google, advanced matching da Meta, `ttq.identify` do TikTok); ative-os primeiro, sabendo que compartilham as perdas da tag. Diga as duas coisas, para que a escolha do usuário seja informada.

Divisão de trabalho com as referências vizinhas: este arquivo é o código da página. A configuração do lado da conta (criar ações de conversão, datasets e metas) e os diagnósticos por plataforma estão em `google-ads.md`, `meta.md` e `other-platforms.md`. A detecção do momento que deve disparar tudo aqui está em `conversion-moments.md`. O ofício genérico do GTM (nomenclatura, workspaces, consent mode, depuração) é coberto pela skill **analytics** e não é duplicado aqui.

Seja o que for que se instale abaixo, os inegociáveis valem: dispare no sucesso confirmado (nunca no clique de um botão) e verifique a chegada na plataforma, não apenas o disparo no navegador.

## Visão Geral dos Pixels das Plataformas

| Plataforma | Nome do Pixel/Tag | Events API | Eventos-Chave |
|----------|---------------|:----------:|------------|
| **Google Ads** | Google tag (gtag.js) | Data Manager API (uploads de conversões offline e de conversões otimizadas para leads) | purchase, sign_up, generate_lead |
| **Meta** | Meta Pixel + CAPI | Conversions API | Purchase, Lead, ViewContent, AddToCart |
| **LinkedIn** | Insight Tag | Conversions API | conversion (baseada em URL ou em evento) |
| **TikTok** | TikTok Pixel | Events API | Purchase, ViewContent, AddToCart, CompleteRegistration |
| **Twitter/X** | X Pixel | Conversion API | Purchase, SignUp, Download |

---

## Google Ads

### Instale a Google tag

Adicione a todas as páginas, no `<head>`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXX');
</script>
```

Substitua `AW-XXXXXXXXX` pelo seu Conversion ID, exibido na configuração da tag da ação de conversão no Google Ads (Goals, depois Conversions, depois Summary).

### Configure as ações de conversão

No Google Ads, vá em Goals, depois Conversions, depois Summary, e clique em + Create conversion action. Use estas configurações:

| Conversão | Categoria | Valor | Contagem |
|-----------|----------|-------|-------|
| Compra | Purchase | Dinâmico (valor do pedido) | Todas |
| Cadastro / Lead | Sign up | Fixo (valor estimado de R$ X) | Uma |
| Pedido de demo | Submit lead form (ou Book appointment para uma demo agendada) | Fixo (valor estimado de R$ X) | Uma |
| Início de teste grátis | Sign up | Fixo (valor estimado de R$ X) | Uma |

### Dispare eventos de conversão

```javascript
// Compra
gtag('event', 'conversion', {
  'send_to': 'AW-XXXXXXXXX/CONVERSION_LABEL',
  'value': 99.00,
  'currency': 'USD',
  'transaction_id': 'ORDER-123'
});

// Lead / Cadastro
gtag('event', 'conversion', {
  'send_to': 'AW-XXXXXXXXX/CONVERSION_LABEL',
  'value': 50.00,
  'currency': 'USD'
});
```

### Enhanced Conversions

Envia dados first-party em hash (e-mail, telefone) para melhorar a atribuição após as restrições de cookies. Ative em Google Ads > Goals > Settings > Enhanced conversions.

```javascript
gtag('set', 'user_data', {
  'email': 'user@example.com',      // gerado em hash automaticamente pelo gtag
  'phone_number': '+11234567890'
});
```

### O caminho do GTM e o sistema de receitas

Com o GTM instalado, prefira importar um contêiner pronto em vez de montar as tags à mão. Esta skill traz receitas importáveis para 22 ferramentas de formulário e agendamento, 4 padrões universais e 6 destinos:

```
python3 ../scripts/build_recipe.py --tool gravity-forms --send google-ads \
    --conversion-id 123456789 --conversion-label AbCdEfGhIj -o import-me.json
```

O arquivo de saída reúne o listener de detecção da ferramenta, um gatilho de evento personalizado no evento canônico de dataLayer, um Conversion Linker e a tag de conversão do destino, tudo conectado. Importe-o no GTM (Admin, depois Import Container, escolha o workspace existente, escolha **Merge** com rename), revise o diff da prévia, teste no modo Preview e depois publique. Os slugs das ferramentas e os nomes dos eventos estão em `../assets/gtm-recipes/event-map.json`; o passo a passo com saídas esperadas e modos de falha está em `google-ads.md`, Parte A.

Sem o GTM, cole o snippet de detecção da ferramenta, de `../assets/snippets/`, no head do site pela configuração de código personalizado da plataforma e depois ligue a tag da plataforma ao evento de dataLayer que ele envia.

## Meta (Facebook/Instagram)

### Instale o Meta Pixel

Adicione a todas as páginas, no `<head>`:

```html
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

Substitua `YOUR_PIXEL_ID` pelo ID do Meta Events Manager.

### Eventos padrão

```javascript
// Visualizar um produto ou página-chave
fbq('track', 'ViewContent', {
  content_name: 'Plano Pro',
  content_category: 'Preços',
  value: 29.00,
  currency: 'USD'
});

// Captura de lead (envio de formulário, pedido de demo)
fbq('track', 'Lead', {
  content_name: 'Pedido de Demo',
  value: 50.00,
  currency: 'USD'
});

// Compra
fbq('track', 'Purchase', {
  value: 99.00,
  currency: 'USD',
  content_type: 'product',
  contents: [{ id: 'pro-plan', quantity: 1 }]
});

// Adicionar ao carrinho (e-commerce)
fbq('track', 'AddToCart', {
  content_ids: ['SKU-123'],
  content_type: 'product',
  value: 49.00,
  currency: 'USD'
});
```

### Conversions API (CAPI)

Rastreamento server-side que funciona junto com o pixel. Recomendado ao lado do pixel desde o iOS 14 e as restrições de cookies dos navegadores.

Configure por:
- **Integração direta** — envie eventos do seu servidor para a API da Meta
- **Integrações de parceiros** — Shopify, WooCommerce, Segment etc. têm suporte nativo a CAPI
- **Conversions API Gateway** — o servidor próprio da Meta, hospedado na AWS (EKS ou ECS) ou no GCP, ou por um host parceiro como Stape ou TAGGRS

O essencial: envie os mesmos eventos tanto pelo pixel (navegador) QUANTO pela CAPI (servidor), com um `event_id` compartilhado para deduplicação.

### Aggregated Event Measurement (nota histórica)

A Meta anunciou em maio de 2023 que estava abandonando o limite de 8 eventos do AEM e a exigência de verificação de domínio, e a aba de configuração do AEM tinha sumido do Events Manager em meados de 2025; guias que ainda os descrevem estão desatualizados. O que resta da era do iOS 14 são conversões de iOS modeladas e atrasadas, que pertencem à gestão de expectativas, não à configuração. A verificação de domínio continua sendo boa prática de segurança da conta e é exigida por alguns recursos, só que não é mais um portão do AEM.

## LinkedIn

### Instale a Insight Tag

Adicione a todas as páginas, antes de `</body>`:

```html
<script type="text/javascript">
  _linkedin_partner_id = "YOUR_PARTNER_ID";
  window._linkedin_data_partner_ids = window._linkedin_data_partner_ids || [];
  window._linkedin_data_partner_ids.push(_linkedin_partner_id);
  (function(l) {
    if (!l){window.lintrk = function(a,b){window.lintrk.q.push([a,b])};
    window.lintrk.q=[]}
    var s = document.getElementsByTagName("script")[0];
    var b = document.createElement("script");
    b.type = "text/javascript";b.async = true;
    b.src = "https://snap.licdn.com/li.lms-analytics/insight.min.js";
    s.parentNode.insertBefore(b, s);})(window.lintrk);
</script>
```

### Rastreamento de conversões

O LinkedIn suporta dois métodos:

**Baseado em URL**: dispara quando alguém visita uma URL específica (por exemplo, `/thank-you`).
Configure em Campaign Manager > Analyze > Conversion Tracking > Create Conversion.

**Baseado em evento**: dispare manualmente em ações específicas:

```javascript
window.lintrk('track', { conversion_id: YOUR_CONVERSION_ID });
```

### CAPI do LinkedIn

Para rastreamento server-side, o LinkedIn oferece uma Conversions API. Configure por integrações de parceiros (Segment, Tealium) ou chamadas diretas de API. A deduplicação não é automática: crie uma regra de conversão por fonte (Insight Tag e CAPI) e envie o mesmo `eventId` por ambas, e o LinkedIn descarta a duplicata.

---

## TikTok

### Instale o TikTok Pixel

Adicione a todas as páginas, no `<head>`:

```html
<script>
  !function (w, d, t) {
    w.TiktokAnalyticsObject=t;var ttq=w[t]=w[t]||[];
    ttq.methods=["page","track","identify","instances","debug","on","off",
    "once","ready","alias","group","enableCookie","disableCookie","holdConsent",
    "revokeConsent","grantConsent"],ttq.setAndDefer=function(t,e)
    {t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};
    for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);
    ttq.instance=function(t){for(var e=ttq._i[t]||[],n=0;
    n<ttq.methods.length;n++)ttq.setAndDefer(e,ttq.methods[n]);return e};
    ttq.load=function(e,n){var r="https://analytics.tiktok.com/i18n/pixel/events.js",
    o=n&&n.partner;ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=r,
    ttq._t=ttq._t||{},ttq._t[e]=+new Date,ttq._o=ttq._o||{},
    ttq._o[e]=n||{};var s=document.createElement("script");
    s.type="text/javascript",s.async=!0,s.src=r+"?sdkid="+e+"&lib="+t;
    var a=document.getElementsByTagName("script")[0];
    a.parentNode.insertBefore(s,a)};
    ttq.load('YOUR_PIXEL_ID');
    ttq.page();
  }(window, document, 'ttq');
</script>
```

### Eventos padrão

```javascript
// Visualizar conteúdo
ttq.track('ViewContent', {
  content_id: 'pro-plan',
  content_type: 'product',
  content_name: 'Plano Pro',
  value: 29.00,
  currency: 'USD'
});

// Concluir registro / cadastro
ttq.track('CompleteRegistration', {
  content_name: 'Teste Grátis'
});

// Compra
ttq.track('Purchase', {
  content_id: 'pro-plan',
  content_type: 'product',
  value: 99.00,
  currency: 'USD',
  quantity: 1
});

// Adicionar ao carrinho
ttq.track('AddToCart', {
  content_id: 'SKU-123',
  content_type: 'product',
  value: 49.00,
  currency: 'USD'
});
```

### Events API (server-side)

A Events API do TikTok funciona como a CAPI da Meta: envie os mesmos eventos do seu servidor para uma atribuição melhor. Use `event_id` para deduplicação com os eventos do pixel do navegador.

### Advanced Matching

Passe dados de usuário em hash para uma atribuição melhor:

```javascript
ttq.identify({
  email: 'user@example.com',       // gerado em hash automaticamente
  phone_number: '+11234567890'
});
```

---

## GA4 como destino

Configuração guiada para registrar conversões de formulários e agendamentos no Google Analytics 4, com importação opcional para o Google Ads. Os passos de conta são guiados (diga ao usuário onde clicar, peça que ele relate de volta). Os passos do site e do GTM o agente pode conseguir fazer diretamente.

**Conteúdo**
- Passo 1, verificar se o GA4 já roda
- Passos 2 a 3, criar a propriedade e obter o Measurement ID
- Passos 4 a 6, ligar a conversão (Caminho A com GTM, Caminho B sem)
- Passos 7 a 8, marcar o key event e verificar no DebugView
- Passos 9 a 10, importar o key event para o Google Ads, depois Verificação e Falhas comuns

### Configuração

**Passo 1 - Verifique se o GA4 já roda no site**
- **Objetivo.** Evitar criar uma propriedade duplicada ou instalar a tag em dobro.
- **Faça isto.** Busque ou veja o código-fonte da página do site e procure por `G-` dentro de um script `googletagmanager.com/gtag/js?id=G-`, uma chamada `gtag('config', 'G-` ou um contêiner `GTM-` (o GTM pode estar carregando o GA4 internamente). Se você não consegue checar o código-fonte, pergunte ao usuário se ele vê dados do site em analytics.google.com.
- **Espere ver.** Ou um Measurement ID G- (o GA4 roda, pule para o Passo 4) ou nada (continue no Passo 2). Anote se o GTM está presente, isso decide o Caminho A vs. Caminho B adiante.
- **Em caso de erro.** Uma string `G-` sozinha pode ser um falso positivo. Confirme que ela está dentro de um script gtag ou de uma chamada config. Se o GTM está presente, a tag do GA4 pode morar dentro do contêiner mesmo que nada apareça no código-fonte da página.

**Passo 2 - Crie a propriedade (pule se o GA4 já roda)**
- **Objetivo.** Obter uma propriedade GA4 que guardará os dados do site.
- **Faça isto.** Peça ao usuário que entre em analytics.google.com, clique em Admin (canto inferior esquerdo), depois Create, depois Property. Peça que informe nome da propriedade, fuso horário dos relatórios e moeda, avance pelas perguntas sobre o negócio com Next e depois Create.
- **Espere ver.** Um fluxo de configuração que segue direto para a escolha de uma plataforma de coleta de dados.
- **Em caso de erro.** Sem o botão Create significa que a conta dele não tem acesso de editor no nível da conta, alguém com direitos de administrador precisa fazer isso. Se ele cair numa tela antiga do Universal Analytics, está na conta errada.

**Passo 3 - Adicione um fluxo de dados web e pegue o Measurement ID**
- **Objetivo.** Obter o Measurement ID G- ao qual todo o tagging faz referência.
- **Faça isto.** Em Admin, em Data collection and modification, clique em Data streams, depois Add stream, depois Web. Informe a URL do site e um nome de fluxo e clique em Create stream. Peça ao usuário que leia de volta o Measurement ID no painel Stream details.
- **Espere ver.** Um Measurement ID começando com G-, por exemplo G-ABC123XYZ.
- **Em caso de erro.** Se o ID começa com AW- ou GTM-, ele copiou a coisa errada; peça o valor rotulado exatamente como "Measurement ID" na página de detalhes do fluxo web.

### Ligue a conversão

Escolha 1 caminho. Caminho A quando o site roda o Google Tag Manager, Caminho B quando não roda. Nunca os dois: isso conta em dobro.

**Passo 4 (Caminho A): Construa e importe o arquivo do GTM**
- **Objetivo.** Adicionar uma tag de detecção para a ferramenta mais uma tag de evento do GA4 que envia `generate_lead` quando o evento da ferramenta dispara.
- **Faça isto.** A partir da raiz do repositório, rode o comando a seguir, substituindo a chave da ferramenta de `../assets/gtm-recipes/event-map.json`. `python3 ../scripts/build_recipe.py --tool {tool} --send ga4 --measurement-id G-XXXXXXXXXX -o import-me.json` (adicione `--event-name` apenas se a conta quiser um nome diferente do padrão `generate_lead`). Depois, no GTM, clique em Admin, depois Import Container, escolha o arquivo, selecione o workspace Existing, escolha Merge, depois Rename conflicting tags, triggers, and variables, e Confirm. Se a propriedade é nova e nada carrega o GA4 ainda, adicione também a tag base no GTM (Tags, New, Google tag, informe o ID G-, dispare em Initialization, All Pages).
- **Espere ver.** A prévia da importação lista as tags adicionadas e 1 gatilho, sem exclusões.
- **Em caso de erro.** "measurement ID should start with G-" significa que um ID AW- ou GTM- foi passado. Exclusões na prévia da importação significam que Overwrite foi escolhido em vez de Merge; cancele e refaça.

**Passo 5 (Caminho A): Preview, teste e publicação**
- **Objetivo.** Provar que o evento do GA4 dispara num envio real antes de ir ao ar.
- **Faça isto.** Clique em Preview no GTM, conecte-se à página que tem o formulário, envie uma entrada de teste (pergunte ao usuário antes de enviar em produção). Confirme que o evento de detecção da ferramenta (por exemplo `gravity_form_submitted`; os nomes canônicos estão em `../assets/gtm-recipes/event-map.json` e `../assets/snippets/README.md`) aparece e que a tag de evento do GA4 disparou nele. Depois Submit e Publish.
- **Espere ver.** O evento de detecção exatamente uma vez por envio e a tag de evento do GA4 marcada como Fired.
- **Em caso de erro.** Nenhum evento de detecção significa a chave de ferramenta errada ou um formulário dentro de um iframe entre domínios; confira de novo `../assets/snippets/README.md`. O evento disparando duas vezes significa que o código de detecção está instalado duas vezes (head do site mais GTM); remova um.

**Passo 6 (Caminho B): Cole o snippet e o listener do gtag**
- **Objetivo.** O mesmo resultado sem o GTM, usando a configuração de código personalizado da plataforma.
- **Faça isto.** Cole o arquivo `../assets/snippets/{tool}.js` correspondente dentro de uma tag `<script>` no `<head>` do site e depois adicione o código abaixo. Substitua `G-XXXXXXXXXX` pelo Measurement ID e `TOOL_EVENT_NAME` pelo nome canônico do evento. Pule o primeiro bloco se o GA4 já carrega no site.

```html
<!-- Google tag (gtag.js). Pule se o GA4 já carrega neste site -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>

<!-- Listener. Envia generate_lead quando o evento de detecção é enviado -->
<script>
  (function () {
    window.dataLayer = window.dataLayer || [];
    var originalPush = window.dataLayer.push;
    window.dataLayer.push = function (obj) {
      var result = originalPush.apply(this, arguments);
      if (obj && obj.event === 'TOOL_EVENT_NAME') {
        gtag('event', 'generate_lead');
      }
      return result;
    };
  })();
</script>
```

- **Espere ver.** Num envio de teste, a aba Network do navegador mostra uma requisição para google-analytics.com contendo `en=generate_lead`.
- **Em caso de erro.** Nenhuma requisição geralmente significa que um placeholder ficou sem substituir ou que o nome do evento não corresponde exatamente ao nome canônico. Se a página também roda o GTM, pare: este é um site de Caminho A, e rodar os dois caminhos conta em dobro.

**Passo 7 - Marque generate_lead como key event**
- **Objetivo.** Dizer ao GA4 que este é o evento que importa, o que também o torna importável para o Google Ads.
- **Faça isto.** Envie primeiro 1 envio de teste para que o evento exista. Depois peça ao usuário que abra Admin, depois, em Data display, clique em Events, encontre `generate_lead` na tabela e ative o toggle "Mark as key event". O evento pode levar até 24 horas para aparecer nesta tabela (o DebugView do Passo 8 o mostra em segundos, então use-o para confirmar o disparo enquanto isso).
- **Espere ver.** O toggle ativado e `generate_lead` listado em Admin, Data display, Key events.
- **Em caso de erro.** O evento ainda não estar na tabela significa atraso de processamento; espere até 24 horas. Se nunca aparecer, a tag não está disparando; volte ao Passo 5 ou 6.

**Passo 8 - Verifique no DebugView**
- **Objetivo.** Ver o evento chegar ao GA4 em tempo real.
- **Faça isto.** Ative o modo de depuração abrindo tagassistant.google.com e conectando-o ao site (o modo Preview do GTM também o ativa automaticamente). Depois peça ao usuário que abra Admin, depois, em Data display, clique em DebugView, escolha o dispositivo de depuração no canto superior esquerdo e envie um teste no site.
- **Espere ver.** `generate_lead` aparece no fluxo de eventos em segundos após o envio.
- **Em caso de erro.** Um DebugView vazio significa que o modo de depuração não está ativo no navegador que faz o teste, ou que um bloqueador de anúncios está engolindo os hits; tente de novo num perfil limpo. Eventos no DebugView mas nunca nos relatórios apontam para um problema de consentimento ou de filtragem; veja `discrepancies.md`.

### Importando o key event para o Google Ads

Isto só faz sentido quando não há uma tag de conversão direta do Google Ads no site (Caminho A ou B em `google-ads.md`, Parte A). Uma tag direta do Ads é mais rápida e mais completa; as importações chegam com 1 a 3 dias de atraso.

**Passo 9 - Vincule o GA4 e o Google Ads**
- **Objetivo.** Dar ao Google Ads permissão para ver os key events da propriedade.
- **Faça isto.** Peça ao usuário que abra o Admin do GA4, depois, em Product links, clique em Google Ads links, depois Link, e escolha a conta do Google Ads. Ele precisa de direitos de editor na propriedade do GA4 e de acesso de administrador no Google Ads. Confirme também que o auto-tagging está ativado no Google Ads (ícone Admin, Account settings, Auto-tagging).
- **Espere ver.** A conta do Ads listada em Google Ads links.
- **Em caso de erro.** Nenhuma conta oferecida significa que o mesmo login do Google não tem acesso de administrador à conta do Ads; vincule a partir de um login que tenha ambos.

**Passo 10 - Importe o key event no Google Ads**
- **Objetivo.** Criar uma conversão no Google Ads com base no key event do GA4.
- **Faça isto.** Peça ao usuário que abra o Google Ads, clique no ícone Goals, depois Conversions, depois Summary, depois + Create conversion action (contas mais antigas mostram + New conversion action), escolha Import, depois Google Analytics 4 properties, depois Web, depois Continue. Selecione `generate_lead` e clique em Import and continue. A documentação do Google também oferece esse fluxo de dentro do GA4, em Advertising, Conversion management.
- **Espere ver.** Uma nova ação de conversão na tabela Summary do Ads, com fonte Google Analytics.
- **Em caso de erro.** O key event não aparecer na lista significa que o Passo 7 ou o Passo 9 está incompleto, ou que o evento tem menos de 24 horas. Os dados levarem dias para aparecer é normal; as importações atrasam de 1 a 3 dias.

**A armadilha da contagem em dobro.** Nunca deixe ao mesmo tempo uma ação de conversão de site do Ads E um key event importado do GA4 como Primários para a mesma ação do mundo real. Os lances passam então a contar cada lead duas vezes. O Google geralmente marca a importação como Secundária automaticamente quando detecta a sobreposição, mas confirme na tabela Summary. Se ambos existem, mantenha a tag direta do Ads como Primária e a importação como Secundária. Detalhes em `google-ads.md` e `discrepancies.md`.

### Verificação

Apenas checagens observáveis:

1. **DebugView.** `generate_lead` aparece em segundos após um envio de teste (Passo 8).
2. **Realtime.** Reports, Realtime mostra o evento em poucos minutos sem o modo de depuração.
3. **No dia seguinte.** O evento mostra contagens em Admin, Data display, Key events e em Reports, Engagement, Events. O processamento do GA4 leva de 24 a 48 horas, então nunca julgue números do mesmo dia.
4. **Defina expectativas.** Mesmo uma configuração do lado do navegador perfeita perde tipicamente 10–30% (dependendo do público) das conversões para bloqueadores de anúncios, limites de cookie do Safari e jornadas entre dispositivos que o navegador não consegue ligar de volta ao clique do anúncio. E o GA4 nunca vai bater exatamente com o Google Ads; isso é normal. Ambos são tratados em `discrepancies.md`.

### Falhas comuns

Para perguntas do tipo "o GA4 e o Google Ads não batem" e qualquer subcontagem silenciosa, percorra `discrepancies.md`. Para problemas do lado do Ads numa importação (status, Primária vs. Secundária, atribuição), use `google-ads.md`.

## Validando o que você instalou

A checklist rápida de primeira passada, o procedimento completo de evidências e o formato do relatório estão em `audit-playbook.md`; a disciplina de disparou-versus-chegou e as superfícies de feedback rápido por plataforma estão em `SKILL.md`, em Disciplina de verificação. Não encerre uma configuração sem elas.

### Ferramentas de depuração

| Plataforma | Ferramenta |
|----------|------|
| Google | Google Tag Assistant, aba Network do Chrome DevTools |
| Meta | Extensão do Chrome Meta Ads Data Advisor (antes Pixel Helper), Test Events do Events Manager |
| LinkedIn | O status da Insight Tag no Campaign Manager (Active pode levar até 24 horas) e a aba Network do navegador (uma requisição a ads.linkedin.com retornando 302) |
| TikTok | TikTok Pixel Helper (extensão do Chrome), Events Manager |
| Todas | GTM Preview Mode (se estiver usando o Google Tag Manager) |
