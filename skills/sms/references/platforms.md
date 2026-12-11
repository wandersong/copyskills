# Referência de Plataformas de SMS

Análise aprofundada das principais plataformas de marketing por SMS: recursos, preços, suporte a A2P 10DLC e caminhos de integração.

> Os preços são aproximados e mudam com frequência. Sempre confirme no site do fornecedor antes de se comprometer.

---

## Klaviyo SMS

**Melhor para**: marcas DTC de e-commerce que já usam o Klaviyo para e-mail.

### Principais recursos
- Integração nativa com o e-mail e a segmentação do Klaviyo
- Perfil de assinante compartilhado entre e-mail + SMS
- Registro A2P 10DLC embutido
- Construtor de fluxos compartilhado com os fluxos de e-mail
- SMS conversacional (de mão dupla) suportado

### Preços
- Incluído nos planos do Klaviyo, cobrado por crédito de SMS
- EUA: ~US$ 0,0075–US$ 0,015 por SMS; MMS ~US$ 0,04
- Faixa gratuita: 150 créditos de SMS/mês nos planos de e-mail mais baixos

### Caminhos de integração
- Integração direta com Shopify, WooCommerce, BigCommerce, Magento
- API para plataformas sob medida
- Servidor MCP disponível

### Compliance
- Registro A2P 10DLC tratado dentro da plataforma
- Provisionamento de toll-free e short code disponível (o short code acrescenta US$ 1.000+/mês)
- Horário de silêncio aplicado por fuso horário do destinatário (configurável)

### Atenção
- A cobrança combinada de e-mail + SMS pode disparar rápido em listas grandes
- Os custos de short code são um overhead real; só compensam com 100 mil+ assinantes ativos de SMS

---

## Postscript

**Melhor para**: marcas DTC nativas da Shopify que querem ferramentas específicas de SMS e suporte no onboarding.

### Principais recursos
- Integração profunda com a Shopify (a mais profunda entre as plataformas de SMS)
- Automações fortes de carrinho abandonado e abandono de navegação
- AI Reply (resposta automática treinada na voz da marca)
- SMS conversacional / atendente ao vivo
- Públicos extraídos dos dados de clientes da Shopify

### Preços
- Planos escalonados: Starter (grátis, 1 mil msgs/mês), Growth (US$ 100+/mês), Professional, Enterprise
- Cobrança por envio somada ao plano: ~US$ 0,015 por SMS, ~US$ 0,04 por MMS

### Caminhos de integração
- Foco na Shopify; suporte limitado a outras plataformas
- API + webhooks disponíveis

### Compliance
- A2P 10DLC tratado dentro da plataforma
- Ferramentas fortes de compliance de opt-in (construtor de popup, opt-in por palavra-chave)
- Horário de silêncio aplicado

### Atenção
- Aumento acentuado de custo depois do plano Starter
- Menos útil se você não está na Shopify

---

## Attentive

**Melhor para**: marcas DTC de médio e grande porte que querem SMS com serviço completo.

### Principais recursos
- Serviço completo: CSM dedicado, apoio de copy, estratégia
- SMS conversacional em escala
- Vendas via SMS com concierge
- Analytics e atribuição fortes
- Resolução de identidade (associar visitantes anônimos do site a números de telefone)

### Preços
- Contratos sob medida; tipicamente US$ 1 mil–US$ 10 mil+/mês + tarifas por envio
- Contratos anuais são o padrão
- O preço raramente faz sentido com menos de 50 mil assinantes de SMS

### Caminhos de integração
- Shopify, BigCommerce, Salesforce Commerce Cloud, sob medida
- API robusta

### Compliance
- A2P 10DLC totalmente gerenciado
- Ferramentas de compliance e suporte a auditoria de primeira linha
- Provisionamento de short code incluído na maioria dos planos

### Atenção
- Os termos do contrato podem prendê-lo por 12+ meses
- Exagero para marcas em estágio inicial

---

## Twilio

**Melhor para**: construções sob medida, SMS transacional, SaaS B2B embutindo SMS em produtos, desenvolvedores.

### Principais recursos
- API de SMS pura
- Preço por envio, sem taxas de plataforma
- Cobertura global enorme (200+ países)
- Programmable Voice, WhatsApp Business e RCS disponíveis em conjunto
- Studio (construtor visual de fluxos) para automação sem código

### Preços
- SMS 10DLC nos EUA: US$ 0,0079 por mensagem
- SMS toll-free nos EUA: US$ 0,0079 por mensagem
- SMS por short code nos EUA: US$ 0,0079 por mensagem + US$ 1.000/mês de aluguel
- MMS: ~US$ 0,02
- Sobretaxas das operadoras somadas (~US$ 0,005 por 10DLC nos EUA)
- Registro A2P 10DLC: ~US$ 15 pela marca + US$ 10/mês por campanha

### Caminhos de integração
- API em primeiro lugar (REST + SDKs em Node, Python, Ruby, Go etc.)
- Sem integrações nativas de e-commerce: você as constrói

### Compliance
- Registro A2P 10DLC dentro da plataforma, mas o trabalho é seu
- O TwilioSendGrid (produto separado) cuida do compliance do lado do e-mail
- Horário de silêncio e tratamento de STOP/HELP precisam ser implementados por você

### Atenção
- Você é responsável pelo compliance, sem ninguém para guiar
- Sem segmentação nativa, painéis de entregabilidade nem interface de marketing
- Funciona melhor combinado com Customer.io, Segment ou uma camada própria de orquestração

---

## Brevo (antiga Sendinblue)

**Melhor para**: marcas sediadas na UE, combo de e-mail + SMS, amigável a PMEs.

### Principais recursos
- E-mail + SMS + WhatsApp combinados numa única plataforma
- Sede na UE, nativa em GDPR
- Faixa gratuita generosa para e-mail; SMS cobrado por envio
- Fluxos de automação de marketing
- CRM incluído

### Preços
- Faixa gratuita: 300 e-mails/dia; SMS cobrado por envio
- SMS nos EUA: ~US$ 0,015 por mensagem
- SMS na UE: varia por país, ~€ 0,04–€ 0,07

### Caminhos de integração
- Integrações diretas: Shopify, WooCommerce, WordPress, Magento
- API + Zapier
- Servidor MCP disponível

### Compliance
- GDPR + ePrivacy embutidos
- A2P 10DLC para os EUA (menos polido que as plataformas dedicadas aos EUA)

### Atenção
- Os recursos de SMS para os EUA ficam atrás do Klaviyo/Postscript
- Melhor se você é UE em primeiro lugar ou já está no Brevo para e-mail

---

## SimpleTexting

**Melhor para**: PMEs, negócios de serviços, disparos simples de campanha, baixo volume.

### Principais recursos
- Interface fácil de usar
- Opt-in por palavra-chave para construir listas de forma orgânica
- Landing pages embutidas para opt-in
- Automação simples

### Preços
- Planos a partir de ~US$ 30/mês por 500 créditos, escalando
- Apenas SMS nos EUA

### Caminhos de integração
- Zapier, Make, nativo em alguns apps
- API disponível, mas básica

### Compliance
- A2P 10DLC tratado
- Ferramentas de TCPA

### Atenção
- Profundidade de automação limitada em comparação com Klaviyo/Postscript
- Melhor para casos de uso de baixa complexidade e baixo volume (academias, salões, imobiliárias)

---

## Plivo

**Melhor para**: construções sob medida de SMS em que o custo por envio importa; API no estilo Twilio por um preço menor.

### Principais recursos
- Concorrente direto da Twilio, com superfície semelhante
- Powerpack para envio em massa com remetente fixo em pools de números
- A2P 10DLC tratado dentro da plataforma
- WhatsApp e voz disponíveis junto com o SMS
- SDKs para as principais linguagens

### Preços
- SMS 10DLC nos EUA: ~US$ 0,0055/msg (tipicamente 20–30% abaixo da Twilio)
- SMS por short code nos EUA: semelhante + aluguel mensal
- MMS: ~US$ 0,02
- Aluguel de número: ~US$ 0,80/mês local, ~US$ 1/mês toll-free

### Caminhos de integração
- API em primeiro lugar (REST + SDKs)
- Sem integrações nativas de e-commerce: você as constrói

### Compliance
- A2P 10DLC gerenciado dentro da plataforma
- A parte hidráulica do compliance (STOP/HELP, horário de silêncio) é responsabilidade sua, no mesmo modelo da Twilio

### Atenção
- Ecossistema menor que o da Twilio (menos produtos complementares, integrações e recursos da comunidade)
- Ferramentas de WhatsApp menos maduras

---

## AudienceTap

**Melhor para**: marcas DTC que querem ferramentas criativas com foco em IA ou opt-in por QR na embalagem como principal canal de aquisição.

> Plataforma mais nova: verifique os recursos, os preços e a superfície da API atuais antes de se comprometer.

### Principais recursos
- SMS + e-mail numa única plataforma (modelo combinado semelhante ao do Klaviyo)
- Geração criativa por IA (texto de SMS, assuntos, variantes de imagem)
- Opt-in por QR code na embalagem: cartões inseridos nos pedidos enviados que impulsionam o crescimento da lista de SMS
- Integrações com Shopify, BigCommerce e e-commerce headless
- A2P 10DLC gerenciado dentro da plataforma
- Resolução de identidade e segmentação

### Preços
- Escalonado por número de assinantes + volume de envio
- Preço por envio comparável ao de outras plataformas de SMS para DTC

### Caminhos de integração
- Acesso à API nos planos Growth+
- Integrações diretas de e-commerce
- Webhooks para eventos

### Compliance
- A2P 10DLC tratado dentro da plataforma
- Ferramentas de TCPA: verifique a profundidade em escala enterprise antes de se comprometer com listas grandes

### Atenção
- Entrante mais novo: menos clientes de referência, menos testado em alto volume do que os players estabelecidos
- Alguns recursos foram lançados recentemente: confirme o que é GA e o que é beta antes de depender deles

---

## Customer.io

**Melhor para**: SaaS B2B, automação baseada em comportamento, orquestração multicanal (e-mail + SMS + push).

### Principais recursos
- Dispare SMS a partir de eventos do produto (cadastro, marco, risco de churn)
- Segmentação de públicos poderosa
- Construtor de workflows
- Sincronização de dados em tempo real por API/webhooks

### Preços
- Planos a partir de ~US$ 150/mês, escalando com o número de perfis
- SMS via integração com a Twilio ou nativo (varia)

### Caminhos de integração
- API em primeiro lugar
- Integrações diretas com Segment, Heap, Mixpanel etc.

### Compliance
- A2P 10DLC via Twilio se usar a integração nativa
- Gestão granular de assinatura/consentimento

### Atenção
- Menos voltado a e-commerce do que o Klaviyo/Postscript
- Melhor para SaaS product-led ou apps com rastreamento profundo de eventos

---

## Tabela rápida de seleção

| Stack / Objetivo | Recomendado | Por quê |
|--------------|------------|-----|
| E-commerce na Shopify, já no Klaviyo | **Klaviyo SMS** | Uma plataforma, um perfil de assinante |
| E-commerce na Shopify, foco em SMS | **Postscript** | Shopify mais profunda + recursos específicos de SMS |
| E-commerce de médio porte, quer suporte concierge | **Attentive** | Equipe de serviço completo + ferramentas |
| Plataforma própria, SaaS B2B, transacional | **Twilio** | API em primeiro lugar, controle total |
| Construção sob medida, sensível a custo | **Plivo** | ~20–30% mais barato que a Twilio por envio |
| DTC que quer criativo com IA ou opt-in por QR na embalagem | **AudienceTap** | Foco em IA; o opt-in por cartão inserido é único |
| PME sediada na UE | **Brevo** | Nativa em GDPR, preço amigável na UE |
| PME de serviços locais, campanhas simples | **SimpleTexting** | Interface fácil, baixo overhead |
| SaaS product-led com rastreamento de eventos | **Customer.io** | Gatilhos baseados em comportamento |

---

## A2P 10DLC: o que a sua plataforma deve tratar

Seja qual for a sua escolha, confirme que a plataforma trata:

- [ ] Registro da marca e da campanha na TCR
- [ ] Texto das mensagens de exemplo alinhado ao que você realmente envia
- [ ] Documentação do fluxo de opt-in enviada às operadoras
- [ ] Visibilidade da nota de confiança (e um caminho para melhorá-la)
- [ ] Throughput adequado ao tamanho da sua lista e à frequência de envio
- [ ] Tratamento das palavras-chave STOP/HELP
- [ ] Horário de silêncio por fuso horário do destinatário
- [ ] Gestão de listas de supressão
- [ ] Retenção de registros de consentimento com data e hora

Todas as principais plataformas acima tratam disso. A Twilio faz o trabalho de nível mais baixo e empurra mais responsabilidade para você.
