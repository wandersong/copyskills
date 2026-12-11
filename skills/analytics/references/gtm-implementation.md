# Referência de Implementação do Google Tag Manager

Guia detalhado para implementar tracking via Google Tag Manager.

## Conteúdo
- Estrutura do Container (tags, gatilhos, variáveis)
- Convenções de Nomenclatura
- Padrões de Data Layer
- Configurações Comuns de Tags (tag de configuração do GA4, tag de evento do GA4, pixel do Facebook)
- Preview e Debug
- Workspaces e Versionamento
- Gestão de Consentimento
- Padrões Avançados (sequenciamento de tags, tratamento de exceções, variáveis JavaScript personalizadas)

## Estrutura do Container

### Tags

Tags são trechos de código que executam quando acionados.

**Tipos de tag comuns:**
- GA4 Configuration (configuração base)
- GA4 Event (eventos personalizados)
- Google Ads Conversion
- Facebook Pixel
- LinkedIn Insight Tag
- Custom HTML (para outros pixels)

### Gatilhos (Triggers)

Os gatilhos definem quando as tags disparam.

**Gatilhos nativos:**
- Page View: All Pages, DOM Ready, Window Loaded
- Click: All Elements, Just Links
- Form Submission
- Scroll Depth
- Timer
- Element Visibility

**Gatilhos personalizados:**
- Custom Event (do dataLayer)
- Trigger Groups (várias condições)

### Variáveis (Variables)

As variáveis capturam valores dinâmicos.

**Nativas (ative conforme necessário):**
- Click Text, Click URL, Click ID, Click Classes
- Page Path, Page URL, Page Hostname
- Referrer
- Form Element, Form ID

**Definidas pelo usuário:**
- Variáveis de Data Layer
- Variáveis JavaScript
- Tabelas de consulta (lookup)
- Tabelas de RegEx
- Constantes

---

## Convenções de Nomenclatura

### Formato Recomendado

```
[Tipo] - [Descrição] - [Detalhe]

Tags:
GA4 - Event - Signup Completed
GA4 - Config - Base Configuration
FB - Pixel - Page View
HTML - LiveChat Widget

Gatilhos:
Click - CTA Button
Submit - Contact Form
View - Pricing Page
Custom - signup_completed

Variáveis:
DL - user_id
JS - Current Timestamp
LT - Campaign Source Map
```

---

## Padrões de Data Layer

### Estrutura Básica

```javascript
// Inicialize (no <head>, antes do GTM)
window.dataLayer = window.dataLayer || [];

// Envie um evento
dataLayer.push({
  'event': 'event_name',
  'property1': 'value1',
  'property2': 'value2'
});
```

### Dados no Carregamento da Página

```javascript
// Defina no carregamento da página (antes do container do GTM)
window.dataLayer = window.dataLayer || [];
dataLayer.push({
  'pageType': 'product',
  'contentGroup': 'products',
  'user': {
    'loggedIn': true,
    'userId': '12345',
    'userType': 'premium'
  }
});
```

### Envio de Formulário

```javascript
document.querySelector('#contact-form').addEventListener('submit', function() {
  dataLayer.push({
    'event': 'form_submitted',
    'formName': 'contact',
    'formLocation': 'footer'
  });
});
```

### Clique em Botão

```javascript
document.querySelector('.cta-button').addEventListener('click', function() {
  dataLayer.push({
    'event': 'cta_clicked',
    'ctaText': this.innerText,
    'ctaLocation': 'hero'
  });
});
```

### Eventos de E-commerce

```javascript
// Visualização de produto
dataLayer.push({ ecommerce: null }); // Limpa o anterior
dataLayer.push({
  'event': 'view_item',
  'ecommerce': {
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'item_category': 'Category',
      'quantity': 1
    }]
  }
});

// Adicionar ao carrinho
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'add_to_cart',
  'ecommerce': {
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});

// Compra
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'purchase',
  'ecommerce': {
    'transaction_id': 'T12345',
    'value': 99.99,
    'currency': 'USD',
    'tax': 5.00,
    'shipping': 10.00,
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});
```

---

## Configurações Comuns de Tags

### Tag de Configuração do GA4

**Tipo de Tag:** Google Analytics: GA4 Configuration

**Configurações:**
- Measurement ID: G-XXXXXXXX
- Send page view: marcado (para pageviews)
- User Properties: adicione quaisquer dimensões no nível do usuário

**Gatilho:** All Pages

### Tag de Evento do GA4

**Tipo de Tag:** Google Analytics: GA4 Event

**Configurações:**
- Configuration Tag: selecione a sua tag de configuração
- Event Name: {{DL - event_name}} ou fixo no código
- Event Parameters: adicione parâmetros do dataLayer

**Gatilho:** Custom Event com correspondência do nome do evento

### Facebook Pixel - Base

**Tipo de Tag:** Custom HTML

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

**Gatilho:** All Pages

### Facebook Pixel - Evento

**Tipo de Tag:** Custom HTML

```html
<script>
  fbq('track', 'Lead', {
    content_name: '{{DL - form_name}}'
  });
</script>
```

**Gatilho:** Custom Event - form_submitted

---

## Preview e Debug

### Preview Mode

1. Clique em "Preview" no GTM
2. Informe a URL do site
3. O painel de debug do GTM abre na parte inferior

**O que verificar:**
- Tags disparadas neste evento
- Tags não disparadas (e por quê)
- Variáveis e seus valores
- Conteúdo do data layer

### Dicas de Debug

**Tag não dispara:**
- Verifique as condições do gatilho
- Confirme o push do data layer
- Verifique o sequenciamento de tags

**Valor de variável errado:**
- Verifique a estrutura do data layer
- Confirme o caminho da variável (objetos aninhados)
- Verifique o timing (o dado pode ainda não existir)

**Disparos múltiplos:**
- Verifique a unicidade do gatilho
- Procure tags duplicadas
- Verifique as opções de disparo da tag

---

## Workspaces e Versionamento

### Workspaces

Use workspaces para colaboração em equipe:
- Workspace padrão para produção
- Workspaces separados para mudanças grandes
- Faça o merge quando estiver pronto

### Gestão de Versões

**Boas práticas:**
- Dê um nome descritivo a cada versão
- Acrescente notas explicando as mudanças
- Revise as mudanças antes de publicar
- Mantenha a versão de produção anotada

**Exemplo de notas de versão:**
```
v15: Adicionado tracking de conversão de compra
- Nova tag: GA4 - Event - Purchase
- Novo gatilho: Custom Event - purchase
- Novas variáveis: DL - transaction_id, DL - value
- Testado: Chrome, Safari, Mobile
```

---

## Gestão de Consentimento

### Integração com o Consent Mode

```javascript
// Estado padrão (antes do consentimento)
gtag('consent', 'default', {
  'analytics_storage': 'denied',
  'ad_storage': 'denied'
});

// Atualização ao consentir
function grantConsent() {
  gtag('consent', 'update', {
    'analytics_storage': 'granted',
    'ad_storage': 'granted'
  });
}
```

### Visão Geral de Consentimento do GTM

1. Ative o Consent Overview em Admin
2. Configure o consentimento de cada tag
3. As tags respeitam o estado de consentimento automaticamente

---

## Padrões Avançados

### Sequenciamento de Tags

**Configure tags para disparar em ordem:**
Tag Configuration > Advanced Settings > Tag Sequencing

**Casos de uso:**
- Tag de configuração antes das tags de evento
- Inicialização do pixel antes do tracking
- Limpeza depois da conversão

### Tratamento de Exceções

**Exceções de gatilho** - impedem a tag de disparar:
- Excluir determinadas páginas
- Excluir tráfego interno
- Excluir durante testes

### Variáveis JavaScript Personalizadas

```javascript
// Obter parâmetro de URL
function() {
  var params = new URLSearchParams(window.location.search);
  return params.get('campaign') || '(not set)';
}

// Obter valor de cookie
function() {
  var match = document.cookie.match('(^|;) ?user_id=([^;]*)(;|$)');
  return match ? match[2] : null;
}

// Leia um valor legível por máquina, não o texto de exibição localizado.
// Exemplo: <span class="product-price" data-price="1234.56">$1,234.56</span>
function() {
  var el = document.querySelector('.product-price');
  var raw = el ? el.getAttribute('data-price') : null;
  if (raw === null || !/^(?:0|[1-9][0-9]*)(?:\.[0-9]+)?$/.test(raw)) return null;
  var amount = Number(raw);
  return isFinite(amount) ? amount : null;
}
```

Para tracking monetário, prefira o valor numérico e a moeda vindos do data layer da aplicação. Se uma variável do DOM for necessária, faça a aplicação renderizar o `data-price` como um decimal sem formatação, não negativo, em unidades principais da moeda; passe a moeda separadamente. Não infira o valor nem a moeda a partir do texto de apresentação: o `parseFloat` transforma `$1,234.56` em `1` depois de remover o `$`, e separadores localizados têm significados diferentes. Um valor ausente ou inválido retorna `null`, então pule esse evento monetário ou diagnostique antes de enviar; reserve o `0` para um item explicitamente gratuito.
