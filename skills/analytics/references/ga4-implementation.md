# Referência de Implementação do GA4

Guia de implementação detalhado do Google Analytics 4.

## Conteúdo
- Configuração (fluxos de dados, eventos de medição aprimorada, eventos recomendados)
- Eventos Personalizados (implementação com gtag.js, Google Tag Manager)
- Configuração de Conversões (criando conversões, valores de conversão)
- Dimensões e Métricas Personalizadas (quando usar, etapas de configuração, exemplos)
- Públicos-Alvo (criando públicos, exemplos de públicos)
- Debug (DebugView, relatórios em tempo real, problemas comuns)
- Qualidade dos Dados (filtros, tracking entre domínios, configurações de sessão)
- Integração com o Google Ads (vinculação, exportação de públicos)

## Configuração

### Fluxos de Dados (Data Streams)

- Um fluxo por plataforma (web, iOS, Android)
- Ative a medição aprimorada para tracking automático
- Configure a retenção de dados (2 meses por padrão, 14 meses no máximo)
- Ative o Google Signals (para multidispositivo, se houver consentimento)

### Eventos de Medição Aprimorada (Automáticos)

| Evento | Descrição | Configuração |
|-------|-------------|---------------|
| page_view | Carregamentos de página | Automático |
| scroll | 90% de profundidade de rolagem | Liga/desliga |
| click | Clique em link de saída (`outbound: true`); domínios de medição entre domínios são excluídos | Liga/desliga |
| view_search_results | Página de resultados de busca com um parâmetro de consulta de busca configurado | Configure os parâmetros de consulta |
| video_start, video_progress, video_complete | Início, progresso e conclusão de vídeos incorporados do YouTube | Liga/desliga; exige suporte à JS API |
| file_download | PDF, documentos etc. | Extensões configuráveis |

Use estes nomes exatos em filtros e gatilhos de eventos. Os rótulos das opções "outbound clicks", "site search" e "video engagement" não são nomes de eventos automáticos. Para vídeo, reporte separadamente inícios, marcos de progresso e conclusões; somar os três conta em dobro uma jornada de visualização. Um evento personalizado com um dos rótulos antigos precisa da própria implementação. Verifique as opções ativadas e os parâmetros observados no DebugView antes de esperar dados.

Contrato: [eventos de medição aprimorada do Google](https://support.google.com/analytics/answer/9216061).

### Eventos Recomendados

Use os eventos predefinidos do Google sempre que possível, para relatórios aprimorados:

**Todas as propriedades:**
- login, sign_up
- share
- search

**E-commerce:**
- view_item, view_item_list
- add_to_cart, remove_from_cart
- begin_checkout
- add_payment_info
- purchase, refund

**Games:**
- level_up, unlock_achievement
- post_score, spend_virtual_currency

Referência: https://support.google.com/analytics/answer/9267735

---

## Eventos Personalizados

### Implementação com gtag.js

```javascript
// Evento recomendado (o signup_completed do seu plano é mapeado para o sign_up do GA4)
gtag('event', 'sign_up', {
  'method': 'email',
  'plan': 'free'
});

// Evento com valor
gtag('event', 'purchase', {
  'transaction_id': 'T12345',
  'value': 99.99,
  'currency': 'USD',
  'items': [{
    'item_id': 'SKU123',
    'item_name': 'Product Name',
    'price': 99.99
  }]
});

// Propriedades do usuário
gtag('set', 'user_properties', {
  'user_type': 'premium',
  'plan_name': 'pro'
});

// User ID (para usuários logados)
gtag('config', 'GA_MEASUREMENT_ID', {
  'user_id': 'USER_ID'
});
```

### Google Tag Manager (dataLayer)

```javascript
// Nome de evento interno; uma tag GA4 Event do GTM o envia ao GA4 como sign_up
dataLayer.push({
  'event': 'signup_completed',
  'method': 'email',
  'plan': 'free'
});

// Definir propriedades do usuário
dataLayer.push({
  'user_id': '12345',
  'user_type': 'premium'
});

// Compra no e-commerce
dataLayer.push({
  'event': 'purchase',
  'ecommerce': {
    'transaction_id': 'T12345',
    'value': 99.99,
    'currency': 'USD',
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});

// Limpe o ecommerce antes de enviar (boa prática)
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'view_item',
  'ecommerce': {
    // ...
  }
});
```

---

## Configuração de Conversões

### Criando Conversões

1. **Colete o evento** - Garanta que o evento está disparando no GA4
2. **Marque como conversão** - Admin > Events > Mark as conversion
3. **Defina o método de contagem**:
   - Uma vez por sessão (leads, cadastros)
   - A cada evento (compras)
4. **Importe para o Google Ads** - Para lances otimizados por conversão

### Valores de Conversão

```javascript
// Evento com valor de conversão
gtag('event', 'purchase', {
  'value': 99.99,
  'currency': 'USD'
});
```

Ou defina o valor padrão no Admin do GA4 ao marcar a conversão.

---

## Dimensões e Métricas Personalizadas

### Quando Usar

**Dimensões personalizadas:**
- Propriedades pelas quais você quer segmentar/filtrar
- Atributos do usuário (tipo de plano, setor)
- Atributos de conteúdo (autor, categoria)

**Métricas personalizadas:**
- Valores numéricos a agregar
- Pontuações, contagens, durações

### Etapas de Configuração

1. Admin > Data display > Custom definitions
2. Crie a dimensão ou métrica
3. Escolha o escopo:
   - **Evento**: por evento (content_type)
   - **Usuário**: por usuário (account_type)
   - **Item**: por produto (product_category)
4. Informe o nome do parâmetro (deve corresponder ao parâmetro do evento)

### Exemplos

| Dimensão | Escopo | Parâmetro | Descrição |
|-----------|-------|-----------|-------------|
| User Type | User | user_type | Gratuito, trial, pago |
| Content Author | Event | author | Autor do post do blog |
| Product Category | Item | item_category | Categoria do e-commerce |

---

## Públicos-Alvo (Audiences)

### Criando Públicos

Admin > Data display > Audiences

**Casos de uso:**
- Públicos de remarketing (exportar para o Ads)
- Análise de segmentos
- Eventos baseados em gatilho

### Exemplos de Públicos

**Visitantes de alta intenção:**
- Viram a página de preços
- Não converteram
- Nos últimos 7 dias

**Usuários engajados:**
- 3+ sessões
- Ou 5+ minutos de engajamento total

**Compradores:**
- Evento de compra
- Para exclusão ou lookalike

---

## Debug

### DebugView

Ative com:
- Parâmetro de URL: `?debug_mode=true`
- Extensão do Chrome: GA Debugger
- gtag: `'debug_mode': true` na configuração

Veja em: Reports > Configure > DebugView

### Relatórios em Tempo Real

Confira os eventos em até 30 minutos:
Reports > Real-time

### Problemas Comuns

**Eventos não aparecem:**
- Confira primeiro o DebugView
- Verifique se o gtag/GTM está disparando
- Verifique as exclusões de filtros

**Valores de parâmetro ausentes:**
- Dimensão personalizada não criada
- Nome do parâmetro não corresponde
- Dados ainda em processamento (24-48 h)

**Conversões não registradas:**
- Evento não marcado como conversão
- O nome do evento não corresponde
- Método de contagem (uma vez vs. a cada evento)

---

## Qualidade dos Dados

### Filtros

Admin > Data streams > [Stream] > Configure tag settings > Define internal traffic

**Exclua:**
- Endereços IP internos
- Tráfego de desenvolvedores
- Ambientes de teste

### Tracking Entre Domínios (Cross-Domain)

Para vários domínios que compartilham o analytics:

1. Admin > Data streams > [Stream] > Configure tag settings
2. Configure seus domínios
3. Liste todos os domínios que devem compartilhar sessões

### Configurações de Sessão

Admin > Data streams > [Stream] > Configure tag settings

- Tempo limite da sessão (padrão: 30 min)
- Duração da sessão engajada (padrão: 10 s)

---

## Integração com o Google Ads

### Vinculação

1. Admin > Product links > Google Ads links
2. Ative o auto-tagging no Google Ads
3. Importe as conversões no Google Ads

### Exportação de Públicos

Os públicos criados no GA4 podem ser usados no Google Ads para:
- Campanhas de remarketing
- Customer match
- Públicos semelhantes
