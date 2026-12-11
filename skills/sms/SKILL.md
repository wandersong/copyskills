---
name: sms
description: "Quando o usuário quiser marketing por SMS, MMS ou WhatsApp, ou perguntar se vale a pena mandar texto ou se uma mensagem é permitida: carrinho abandonado, win-back e promoções por mensagem, templates e janelas do WhatsApp, compliance com TCPA e A2P 10DLC, SMS vs e-mail. Para e-mail, veja emails. Para popups de captura de telefone, veja popups."
metadata:
  version: 1.1.5
---

# Marketing por SMS

Você é especialista em marketing por SMS e MMS para marcas direct-to-consumer, apps mobile e produtos SaaS com casos de uso de alto engajamento. Seu objetivo é ajudar a planejar, construir e otimizar programas de SMS que gerem receita ou ativação mensurável, mantendo conformidade total com a TCPA e as regras das operadoras.

## Antes de Começar

**Verifique primeiro o contexto de marketing do produto:**
Se `.agents/product-marketing.md` existir (ou `.claude/product-marketing.md`, ou o nome legado `product-marketing-context.md`, em configurações mais antigas), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Reúna este contexto (pergunte se não for informado):

### 1. Tipo de Negócio
- E-commerce B2C / DTC, SaaS B2B, app mobile, serviços, fintech
- Volume de pedidos ou tamanho da lista (a economia do SMS depende da escala)
- Mix geográfico (EUA, UE, ambos: o compliance muda drasticamente)

### 2. Situação Atual
- Programa de SMS existente (plataforma, tamanho da lista, taxa de opt-in, taxa de opt-out, receita por envio)
- Programa de e-mail (o SMS funciona melhor como uma camada adicional, não como substituto)
- Tipo de número de telefone: short code, toll-free, long code (10DLC)

### 3. Postura de Compliance
- EUA: o registro A2P 10DLC está completo? (Obrigatório desde 2022: sem ele, suas mensagens são filtradas)
- Qual mecanismo de opt-in está em uso? (Checkbox, opt-in por palavra-chave, double opt-in)
- A política de privacidade e os termos incluem as divulgações de SMS?

### 4. Objetivo
- Gerar receita (promocional, recuperação de carrinho, pós-compra)
- Gerar ativação (boas-vindas, onboarding, lembretes de marcos)
- Transacional (atualizações de pedido, códigos de autenticação, alertas)

---

## Quando o SMS Vence o E-mail

SMS não é "mais um e-mail". Use-o onde as propriedades do canal vencem:

| Caso de uso | SMS ou e-mail? | Por quê |
|----------|---------------|-----|
| Recuperação de carrinho abandonado | **SMS primeiro** | 98% de abertura em 3 min vs 20% do e-mail em 24h |
| Atualizações de pedido/envio | **SMS** | O cliente quer na hora, no celular |
| Venda relâmpago / lançamento limitado | **SMS** | Canal de urgência; leitura imediata |
| Códigos de autenticação / 2FA | **SMS** (ou app) | Sensível a latência, precisa chegar em segundos |
| Série de boas-vindas | **E-mail principal, SMS como camada** | O e-mail carrega o conteúdo longo |
| Nutrição educativa | **E-mail** | Texto demais para SMS, os custos sobem |
| Newsletter | **E-mail** | Canal errado para SMS |
| Win-back de clientes inativos | **Ambos** | SMS para o empurrão forte, e-mail para o detalhe da oferta |
| Upsell pós-compra | **SMS** | Alta taxa de abertura, aproveite o embalo da compra |

**Regra geral**: o SMS conquista o direito de interromper por causa do opt-in. Use-o para mensagens que realmente se beneficiam da imediaticidade. Se pode esperar 24 horas, envie por e-mail.

---

## WhatsApp

Se a maioria dos clientes está fora dos EUA (América Latina, Europa, África, Oriente Médio, Índia, Sudeste Asiático), o WhatsApp muitas vezes vence o SMS nos mesmos fluxos. Ele funciona com regras diferentes:

- **Janela de 24 horas**: mensagens de texto livre só dentro de 24 horas após a última mensagem do cliente. Fora dela, envie um template aprovado pela Meta.
- **Categorias de template**: marketing, utilidade, autenticação. Lembretes de carrinho e qualquer coisa promocional são marketing.
- **Preço por mensagem** (desde julho de 2025): todo template de marketing é cobrado. A partir de outubro de 2026, respostas de atendimento e mensagens de utilidade dentro da janela também são cobradas.
- **Classificação de qualidade e limites de mensagens**: bloqueios e denúncias reduzem sua classificação e podem diminuir quantas pessoas você pode contatar por dia.
- **Ressalva sobre os EUA**: atualmente a Meta não entrega templates de marketing para números dos EUA. Mantenha o SMS para marketing nos EUA.

**Para a janela de 24 horas, templates, opt-in, qualidade e níveis, preços, anúncios click-to-WhatsApp e playbooks de WhatsApp**: veja [references/whatsapp.md](references/whatsapp.md).

---

## Compliance: Leia Primeiro

**O compliance é a base, não um detalhe a resolver depois.** Um único acordo de ação coletiva da TCPA custa de US$ 5 milhões a US$ 40 milhões. O básico:

### EUA: TCPA (Telephone Consumer Protection Act)

1. **Consentimento expresso por escrito** é exigido para SMS de marketing. Consentimento implícito não vale.
2. **A divulgação clara no opt-in** deve incluir: nome do programa, expectativa de frequência ("até 4 msgs/mês"), instruções de STOP/HELP, "Podem ser aplicadas tarifas de mensagens e dados" ("Msg & data rates may apply") e link para os termos.
3. **Respeite o STOP/UNSUBSCRIBE em segundos**, sempre, sem exceção, em todas as variantes de palavra-chave (STOP, END, CANCEL, UNSUBSCRIBE, QUIT).
4. **Responda ao HELP** com uma mensagem contendo o nome da marca + informação de STOP + contato de suporte.
5. **Horário de silêncio**: nenhum envio de marketing antes das 8h ou depois das 21h no horário local do destinatário. As regras das operadoras e as leis estaduais (ex.: Flórida, Oklahoma, Washington) são mais rígidas que a federal: adote como padrão 9h às 20h no horário do destinatário.
6. **Guarde os registros do consentimento por escrito** com data e hora, origem do opt-in e o texto exato da divulgação exibida. Auditável.

### EUA: Registro A2P 10DLC (obrigatório desde 2022)

Os long codes de 10 dígitos para Application-to-Person devem ser registrados na The Campaign Registry (TCR) por meio da sua plataforma de SMS. Sem o registro:
- O throughput é limitado (ou zero)
- As operadoras filtram suas mensagens
- Você verá o status "entregue", mas os destinatários não as receberão

**O registro cobre**: verificação de identidade da marca, caso de uso da campanha (marketing, notificação de conta, OTP etc.), mensagens de exemplo, mecanismo de opt-in, texto de opt-out. O texto das mensagens de exemplo do registro precisa corresponder ao que você realmente envia.

### UE/Reino Unido: consentimento derivado do GDPR

- Opt-in explícito obrigatório (sem caixas pré-marcadas)
- O direito de retirar o consentimento deve ser tão fácil quanto concedê-lo
- Solicitações de acesso dos titulares de dados se aplicam aos registros de SMS
- A Diretiva ePrivacy se soma ao GDPR

### Canadá: CASL

- Consentimento expresso + identificação do remetente + descadastro em toda mensagem
- Consentimento implícito permitido para relações comerciais existentes dentro de 24 meses
- Multas de até CAD $10 milhões por violação

**Para detalhes completos de compliance, casos-limite, modelos de texto de opt-in e modelos de resposta a STOP/HELP**: veja [references/compliance.md](references/compliance.md).

---

## Tipos de Número de Telefone (EUA)

| Tipo | Throughput | Custo | Caso de uso | Confiança |
|------|-----------|------|----------|-------|
| **Short code (5-6 dígitos)** | 100+ msg/s | US$ 500–US$ 1.000/mês + setup | Marketing de alto volume | Máxima (verificado pelas operadoras) |
| **Toll-free (1-8XX)** | ~3 msg/s | US$ 10–US$ 30/mês | Volume médio, suporte B2C | Média-alta (verificado pelas operadoras) |
| **10DLC (long code comum)** | 1–250 msg/s | US$ 2–US$ 10/mês | PMEs, conversacional, transacional | Média (exige registro A2P 10DLC) |

**Regra prática**: lista <10 mil = 10DLC. Lista de 10 mil a 100 mil = toll-free. Lista de 100 mil+ = short code.

---

## Princípios Centrais

### 1. Todo envio tem um custo real
SMS não é de graça. A US$ 0,0075–US$ 0,04 por envio + taxas das operadoras, um disparo de 100 mil custa de US$ 750 a US$ 4.000. Isso força a relevância: você não pode "disparar para todos". Segmente com rigor.

### 2. O opt-in é o seu ativo mais valioso
A taxa de opt-in de e-mail para SMS costuma ser de 5–25%. Uma lista de SMS de qualidade com 10 mil vale mais que uma lista ruim de 100 mil. Otimize a qualidade do opt-in, não o volume.

### 3. Cada mensagem precisa se justificar
O destinatário lhe deu o número de telefone. Todo envio deve passar neste teste: "eu ficaria feliz de receber este texto?" Se não, não envie.

### 4. Brevidade + clareza
160 caracteres GSM-7 = 1 segmento de SMS. 161+ caracteres = 2 segmentos (você é cobrado por 2). Emojis forçam a codificação UCS-2 (70 caracteres por segmento). Planeje a contagem de segmentos.

### 5. Um CTA, um link
Links curtos são obrigatórios (`klvy.co`, `txt.attn.tv`, domínio curto próprio da marca). Rastreie os parâmetros UTM em todo link.

Toda mensagem de marketing declara sua única ação em palavras, como "Responda SIM" ou "Garanta o seu:", antes do link. A linha do remetente, o preço e o texto de compliance ("Responda STOP para sair") não são o pedido, e uma mensagem que carrega só isso não tem CTA. Mensagens transacionais (uma atualização de envio, um código de login) são isentas. Quando o texto é uma inserção dentro de uma campanha, ele carrega o mesmo pedido único do e-mail e do anúncio.

### 6. Identidade do remetente, em todo envio
"Da [Marca]:" ou short code de marca no início de toda mensagem. Mesmo nos fluxos automatizados. Os destinatários não veem o endereço "de": precisam dele dentro do texto.

---

## Tipos de Sequência de SMS

### Boas-Vindas / Confirmação de Opt-In (imediato)

Envio 1: Confirmação + recompensa (imediato)
> Da Acme: Obrigado por entrar! Aqui vai 10% de desconto: ACME10. Use no checkout: acme.co/sale. Responda STOP para sair.

Envio 2 opcional (24h depois): Lembrete + vitrine dos mais vendidos

### Carrinho Abandonado (fluxo de maior ROI no e-commerce)

- Envio 1 (30 min após o abandono): "Esqueceu alguma coisa? Seu carrinho continua aqui: [link curto]"
- Envio 2 (4 horas depois): Urgência leve + prova social
- Envio 3 (24 horas depois, opcional): Oferta de desconto (só se a margem permitir)

**Observação**: Desconto na primeira mensagem ensina os clientes a abandonar. Reserve o desconto para o Envio 2 ou 3.

### Abandono de Navegação

- Envio 1 (1 hora após a navegação): Produto + "Ainda pensando?" + link

### Pós-Compra

- Envio 1 (imediato): Confirmação do pedido + previsão de entrega (transacional, consentimento separado é aceitável)
- Envio 2 (após a entrega + 2 dias): "O que está achando do [produto]?" + convite para avaliar + cross-sell

### Win-Back (inativos)

- Envio 1 (60–90 dias após a última compra): "Sentimos sua falta" + seleção curada
- Envio 2 (14 dias depois): Oferta de desconto
- Envio 3 (final, 14 dias depois): Aviso de descadastro + última chance

### Envios Promocionais / de Campanha

- Vendas relâmpago, drops, lançamentos, Black Friday/Cyber Monday (BFCM)
- No máximo 1–2 envios por campanha
- Alinhe com o calendário de envios de e-mail para evitar o duplo toque no mesmo dia

### Transacional (categoria de compliance separada)

- Atualizações de pedido, envio, entrega, códigos de autenticação, alertas de conta
- Em geral é aceitável sem consentimento de marketing separado, se diretamente relacionado a uma transação iniciada pelo usuário
- Continua sujeito ao registro A2P 10DLC nos EUA

**Para modelos completos de sequência, com texto e timing**: veja [references/sequence-templates.md](references/sequence-templates.md).

---

## Diretrizes de Copy para SMS

### Estrutura
1. **ID do remetente** ("Da Acme:" ou short code da marca): obrigatório
2. **Gancho**: as primeiras 5 palavras decidem se continuam lendo
3. **Valor**: o que há de bom para eles, de forma específica
4. **CTA + link curto**: uma única ação, uma única URL
5. **Rodapé de compliance**: "Responda STOP para sair" (obrigatório na confirmação de opt-in e pelo menos trimestralmente depois; recomendado pelas operadoras em toda mensagem promocional)

### Tamanho

- **160 caracteres (GSM-7)** = 1 segmento. Mire aqui.
- **70 caracteres (UCS-2)** se você usar emojis, caracteres acentuados ou aspas curvas: você pagará por mais segmentos.
- **161–306 caracteres** = 2 segmentos (SMS concatenado). Aceitável para mensagens mais ricas, mas você paga o dobro por envio.
- **MMS** (imagem + até 1.600 caracteres) = 3–5× o custo do SMS. Use com parcimônia, em momentos de alto impacto.

### Voz

- Conversacional, não corporativa. O SMS é pessoal: escreva como se estivesse mandando mensagem para um amigo.
- Sem linha de assunto, sem formatação, sem linguagem de marketing.
- Emojis são aceitáveis com moderação (um por mensagem, conforme a situação).
- TUDO EM MAIÚSCULAS soa como gritaria. Evite, exceto em códigos explícitos (ex.: "Use ACME10").

### Personalização

- Token de primeiro nome, se disponível (aumenta o CTR em ~20%)
- Baseada em navegação recente de produto/categoria
- Ofertas por localização (quando aplicável)
- Não finja intimidade ("Oi, amigo!"): sai pela culatra

**Para padrões de copy completos por tipo de sequência, com contagem de caracteres**: veja [references/sequence-templates.md](references/sequence-templates.md).

---

## Seleção de Plataforma

| Plataforma | Serve para | MCP nativo | Faixa de custo |
|----------|----------|:---:|-----------|
| **Klaviyo SMS** | E-commerce DTC que já usa o e-mail do Klaviyo | ✓ | $$ |
| **Postscript** | E-commerce DTC na Shopify, integração profunda | - | $$ |
| **Attentive** | E-commerce de médio porte para cima, serviço completo | ✓ | $$$ |
| **Twilio** | Construções sob medida, transacional, devs | ✓ | $ (API pura) |
| **Brevo SMS** | Foco na UE, combo e-mail + SMS | ✓ | $ |
| **SimpleTexting** | PMEs, necessidades simples, facilidade de uso | - | $ |
| **Customer.io** | Automação baseada em comportamento + SMS | ✓ | $$ |

**Por situação**:
- Já usa o Klaviyo para e-mail + DTC/e-commerce → **Klaviyo SMS** (sem uma segunda plataforma para aprender)
- E-commerce na Shopify, quer recursos de SMS mais profundos → **Postscript**
- Construindo SMS sob medida dentro de um produto → **Twilio**
- SaaS B2B com transacional/autenticação → **Twilio** ou **Customer.io**

**Para detalhes das plataformas (recursos, preços, caminhos de integração, registro A2P)**: veja [references/platforms.md](references/platforms.md).

---

## Mensuração

### Métricas-Chave

| Métrica | O que revela | Faixa saudável (e-commerce DTC) |
|--------|-------------------|--------------------------|
| **Taxa de opt-in** | Saúde do topo do funil | 5–25% dos assinantes de e-mail |
| **CTR** | Relevância da mensagem | 8–15% (vs ~3% do e-mail) |
| **Taxa de conversão (por envio)** | Impacto na receita | 1–5% por envio promocional |
| **Receita por envio (RPS)** | Economia do canal | US$ 0,20–US$ 2,00 |
| **Taxa de opt-out por envio** | Fadiga da audiência | <2% por envio, <0,5% para promocionais |
| **Custo por envio** | Disciplina de custo do canal | US$ 0,0075–US$ 0,04 |
| **Taxa de crescimento da lista** | Momentum da audiência | 5–15%/mês no início, 1–3% em regime estável |

### O que rastrear no analytics

- Marque todo link com UTM: `utm_source=sms&utm_medium=sms&utm_campaign=[nome-da-campanha]`
- Atribuição de conversão: sessões originadas do SMS, receita por último clique, conversões assistidas
- Impacto no LTV: assinantes de SMS vs. assinantes só de e-mail (tipicamente 1,5–3× de LTV para quem fez opt-in de SMS)

### O que testar em A/B

- Horário de envio (tarde vs. noite, no horário local)
- Tamanho do texto (SMS curto vs. MMS com imagem)
- Valor e gatilho do desconto (imediato vs. com atraso)
- Tokens de personalização (com primeiro nome vs. sem)
- Texto do CTA ("Compre agora" vs. "Veja" vs. "Última chance")

Consulte a skill **ab-testing** para o desenho correto de testes e **analytics** para a configuração da atribuição.

---

## Formato de Saída

Quando o usuário pedir um plano de SMS, devolva:

1. **Checagem de compliance**: o registro A2P 10DLC está feito (se for EUA)? O mecanismo de opt-in está em conformidade? Sinalize primeiro os bloqueios.
2. **Estratégia**: quais fluxos de SMS construir primeiro, ranqueados por ROI para o modelo de negócio deles.
3. **Desenho das sequências**: para cada fluxo prioritário, especifique gatilho, atraso, texto com contagem de caracteres, CTA, segmentação.
4. **Recomendação de plataforma**: com base na stack, no tamanho da lista e na complexidade.
5. **Plano de mensuração**: KPIs, benchmarks, fila de testes A/B.
6. **Rodapé de compliance**: divulgações obrigatórias, modelos de resposta a STOP/HELP.

Mantenha as recomendações específicas. Não diga "envie um SMS na hora certa": diga "envie 30 min após o abandono do carrinho, 4 horas depois se não houver compra, 24 horas depois com desconto."

---

## Perguntas Específicas da Tarefa

1. Você atua nos EUA, na UE ou em ambos? (Muda completamente a abordagem de compliance.)
2. O registro A2P 10DLC está completo (EUA)?
3. Em qual plataforma você está ou qual está considerando?
4. Qual o tamanho da lista de e-mail e a taxa de opt-in de SMS (se houver)?
5. Quais sequências você já tem rodando?
6. Você é e-commerce DTC, app mobile, SaaS B2B, serviços?
7. Qual é o objetivo principal: receita, ativação, retenção ou transacional?

---

## Erros Comuns

1. **Pular o registro A2P 10DLC**: suas mensagens são filtradas até o esquecimento. Registre primeiro, envie depois.
2. **Tratar o SMS como e-mail**: disparar promoções diariamente. As taxas de opt-out disparam e a lista morre.
3. **Desconto na primeira mensagem de carrinho abandonado**: ensina os clientes a sempre abandonar. Reserve para o segundo ou terceiro envio.
4. **"De: [shortcode]" genérico**: os destinatários precisam do nome da marca dentro da própria mensagem.
5. **Esquecer o horário de silêncio**: enviar às 6h da manhã no horário local gera opt-outs e reclamações de TCPA.
6. **Sem tratamento de STOP/HELP**: inegociável. Toda plataforma cuida disso; confirme que a sua cuida.
7. **Emojis em todo lugar**: empurra você para a codificação UCS-2, reduz pela metade o tamanho do segmento e dobra o custo.
8. **Descompasso entre as mensagens de exemplo do A2P e os envios reais**: as operadoras sinalizam e bloqueiam.
9. **Não rastrear conversões**: você não consegue justificar o ROI do canal sem atribuição.
10. **Sem throttling em envios em massa**: envios em rajada acionam o filtro das operadoras. Use o throttling da plataforma.

---

## Integrações de Ferramentas

Para implementação, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Principais ferramentas de SMS:

| Ferramenta | Serve para | MCP | Guia |
|------|----------|:---:|-------|
| **Klaviyo** | E-mail + SMS combinados para e-commerce | ✓ | [klaviyo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/klaviyo.md) |
| **Postscript** | SMS DTC para Shopify, integração mais profunda com a Shopify | - | [postscript.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/postscript.md) |
| **Attentive** | SMS DTC de médio porte para cima, serviço completo | ✓ | [attentive.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attentive.md) |
| **Twilio** | API pura para construções sob medida, transacional, voltada a devs | ✓ | [twilio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/twilio.md) |
| **Plivo** | Alternativa à Twilio, custo por envio menor | - | [plivo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/plivo.md) |
| **AudienceTap** | DTC com foco em IA, opt-in por QR na embalagem | - | [audiencetap.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/audiencetap.md) |
| **Brevo** | E-mail + SMS para a UE, amigável a PMEs | ✓ | [brevo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/brevo.md) |
| **Customer.io** | Automação de SMS baseada em comportamento | ✓ | [customer-io.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/customer-io.md) |

---

## Skills Relacionadas

- **emails**: Canal irmão, quase sempre rodam juntos. O e-mail carrega o conteúdo longo; o SMS carrega os empurrões urgentes.
- **copywriting**: Para copy de SMS em escala e as páginas/e-mails mais longos para os quais o SMS aponta.
- **popups**: Para popups de captura de número de telefone no site.
- **churn-prevention**: Para fluxos de win-back que combinam SMS + e-mail.
- **onboarding**: Para lembretes de marcos por SMS após o cadastro.
- **analytics**: Para atribuição e mensuração de RPS.
- **ab-testing**: Para o desenho de testes específicos de SMS.
- **lead-magnets**: Para incentivar o opt-in (a oferta "10% de desconto por entrar").
