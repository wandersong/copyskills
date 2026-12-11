# Referência da Plataforma WhatsApp Business

Adaptado de uma contribuição de @Inflimity (PR #516).

> Os fatos da plataforma abaixo são **de 2026-10** e têm como fonte a documentação para desenvolvedores da Meta (links em [Fontes](#sources)). A Meta muda preços e limites com frequência. Confira a página de preços antes de citar custos a um cliente.

---

## Quando o WhatsApp Serve vs. SMS

O WhatsApp é o app de mensagens padrão na maior parte da América Latina, Europa, África, Oriente Médio e Sul e Sudeste Asiático. Nos EUA e no Canadá, o SMS ainda alcança mais gente.

| Situação | Melhor opção | Por quê |
|-----------|-----------|-----|
| Clientes principalmente na AL, EMEA, Índia, Sudeste Asiático | **WhatsApp** | É onde as conversas já acontecem |
| Clientes principalmente nos EUA | **SMS** | Atualmente a Meta não entrega templates de marketing para números dos EUA (+1) |
| Mensagens ricas de produto (imagens, botões, listas) | **WhatsApp** | Formatos interativos nativos, sem sobretaxa de MMS |
| Conversas de vendas ou suporte de mão dupla | **WhatsApp** | Chat encadeado, botões de resposta, transferência para humano |
| Mídia social paga é um grande canal de aquisição | **WhatsApp** | Anúncios click-to-WhatsApp abrem uma janela gratuita |
| Alertas simples de mão única, códigos de autenticação, lista concentrada nos EUA | **SMS** | Configuração mais simples, alcance universal |
| Programa multipaís | **Ambos** | WhatsApp onde a adoção é alta, SMS como alternativa |

**Pergunte primeiro**: onde estão os clientes? Se mais da metade está nos EUA, o marketing por WhatsApp é, no máximo, uma camada de suporte ou transacional até a Meta suspender a restrição de marketing nos EUA.

---

## App vs. Plataforma

- **App WhatsApp Business**: gratuito, manual, um celular ou alguns dispositivos vinculados. Serve para um operador solo que responde conversas. Não foi feito para automação nem para grandes disparos.
- **Plataforma WhatsApp Business (Cloud API)**: envio programático, templates, webhooks, automação. Você a acessa diretamente pela Meta ou por meio de um Business Solution Provider (BSP).

Os BSPs incluem APIs de mensagens (Twilio, Infobip, Sinch, MessageBird/Bird), ferramentas focadas em WhatsApp (Wati, Interakt, AiSensy), ferramentas de automação de chat (ManyChat, respond.io) e plataformas de lifecycle que adicionaram WhatsApp (Klaviyo, Brevo, Customer.io). Escolha com base na sua stack atual, nos mercados para os quais você envia e na necessidade de um construtor de fluxos sem código. Todos repassam as tarifas por mensagem da Meta; a maioria soma uma margem ou taxa de plataforma por cima.

---

## A Janela de Atendimento ao Cliente de 24 Horas

- **A janela abre** quando o cliente envia uma mensagem a você. Dura 24 horas a partir da última mensagem dele. Cada nova mensagem do cliente a reinicia.
- **Dentro da janela**: você pode enviar mensagens de texto livre (texto, mídia, botões interativos e listas) sem aprovação prévia.
- **Fora da janela**: você só pode enviar um **template pré-aprovado**. Envios de texto livre falham (erro 131047, "Re-engagement message").

Desenhe os fluxos em torno disso. Uma mensagem de recuperação de carrinho 1 hora após o abandono quase sempre está fora de uma janela, então precisa ser um template aprovado.

---

## Categorias de Template

Todo template pertence a uma de três categorias. A Meta confere a categoria que você escolhe.

| Categoria | O que se qualifica | Exemplos |
|----------|---------------|----------|
| **Marketing** | Qualquer coisa promocional, de awareness ou de retargeting | Ofertas, lançamentos, volta ao estoque, **lembretes de carrinho abandonado**, reengajamento |
| **Utilidade (Utility)** | Não promocional E específico ao pedido ou à conta do usuário (ou crítico para ele) | Confirmação de pedido, atualização de envio, lembrete de agendamento, aviso de cobrança |
| **Autenticação** | Somente senhas de uso único, usando os formatos prontos da Meta | Códigos de login, códigos de verificação |

Regras que pegam as pessoas:

- **Lembretes de carrinho são marketing**, mesmo quando o usuário pediu para ser lembrado. As diretrizes da Meta listam "Você deixou {{items}} no seu carrinho" como exemplo de retargeting.
- **Conteúdo misto vira marketing.** Uma atualização de pedido com um código promocional, ou uma pesquisa de feedback com um desconto, é um template de marketing.
- **Recategorização automática.** Desde 9 de abril de 2025, um template enviado como utilidade que a Meta julgue ser marketing é aprovado como marketing. A Meta também reavalia templates aprovados e os recategoriza (normalmente com 1 dia de aviso, nenhum em caso de uso indevido repetido).
- **Recursos**: você tem 60 dias a partir da criação ou de uma mudança de categoria para solicitar revisão.
- **Templates de autenticação** não podem conter URLs, mídia nem emojis.

**Anatomia do template**: cabeçalho opcional (texto, imagem, vídeo, documento), corpo com variáveis como `{{1}}`, rodapé opcional (geralmente a linha de opt-out) e botões opcionais (resposta rápida, URL, telefone, copiar código). Envie valores de exemplo realistas para cada variável. Exemplos vagos são uma causa comum de rejeição.

---

## Opt-In e Opt-Out

A Meta exige opt-in antes de você mandar mensagem a alguém. O opt-in deve informar claramente à pessoa que ela receberá mensagens da **sua empresa** e deve estar em conformidade com a lei local (GDPR, LGPD, a DPDP Act da Índia, TCPA e assim por diante). A Meta permite um opt-in geral para a empresa, mas citar o WhatsApp explicitamente é a prática mais segura e o que muitas leis efetivamente esperam, então faça isso, a menos que tenha um motivo para não fazer.

Você pode coletá-lo por um formulário no site, um checkbox no checkout, SMS, URA, presencialmente ou dentro de uma conversa no WhatsApp. A Meta recomenda opt-ins separados (ou um opt-in que cite as categorias) para atualizações de pedido e para ofertas.

Exemplo de opt-in no checkout (desmarcado por padrão):

> [ ] Quero receber atualizações de pedido e ofertas da Acme pelo WhatsApp. Você pode sair quando quiser.

**Tratamento de opt-out:**

- Adicione um botão de resposta rápida como `Parar promoções` a todo template de marketing, ou um rodapé como "Responda STOP para sair"
- Quando alguém sair, sinalize a pessoa no CRM imediatamente e interrompa todos os templates de marketing
- Envie uma confirmação: "Você saiu das ofertas da Acme. Responda START para voltar."
- Continue enviando as mensagens de utilidade de que ela ainda precisa (atualizações de pedido), se ela fez opt-in para elas separadamente

Um opt-out fácil protege você. Se a única forma de parar suas mensagens é o botão Bloquear, as pessoas vão bloquear, e os bloqueios derrubam sua classificação de qualidade.

---

## Classificação de Qualidade e Limites de Mensagens

### Classificação de qualidade

Cada número de telefone tem uma classificação de qualidade baseada em como os destinatários reagiram às suas mensagens nos **últimos 7 dias**: bloqueios, denúncias e os motivos informados ("Não me cadastrei", "Spam", "Não preciso mais").

| Classificação | Significado |
|--------|---------|
| **Verde (Alta)** | Saudável, elegível para escalar |
| **Amarela (Média)** | Alerta, feedback negativo em alta |
| **Vermelha (Baixa)** | O número passa ao status **Flagged** |

Se um número Flagged se recuperar para média ou alta em 7 dias, nada muda. Se não se recuperar, o seu **limite de mensagens cai um nível**.

Os templates também têm suas próprias classificações de qualidade. Templates novos ou de baixa qualidade de marketing e utilidade são **ritmados (paced)** (a Meta retém parte de um envio para coletar feedback primeiro). Feedback ruim **pausa** o template, e as mensagens retidas falham.

### Limites de mensagens

O limite de mensagens é quantos **usuários únicos** você pode alcançar com mensagens de template **fora** de uma janela de atendimento em 24 horas corridas. O limite agora é compartilhado em todo o seu **portfólio de negócios**, e não definido por número de telefone, então um número movimentado pode consumir a cota de todos.

| Nível | Usuários únicos por 24h |
|------|---------------------|
| Padrão inicial | 250 |
| Após verificação ou escala | 2.000 |
| Próximos níveis | 10.000 → 100.000 → Ilimitado |

- **De 250 a 2.000**: conclua a verificação da empresa, ou entregue 2.000 mensagens de template de alta qualidade a usuários únicos em 30 dias
- **Acima de 2.000**: automático quando você tiver usado pelo menos metade do limite atual nos últimos 7 dias com mensagens de alta qualidade em todos os números e templates. Os aumentos chegam em cerca de 6 horas.
- Respostas dentro de uma janela de atendimento não contam para o limite

### Limites de marketing por usuário

A Meta também limita quantos templates de marketing **uma pessoa** recebe de todas as empresas, com base na taxa de leitura recente dela. Envios bloqueados devolvem o erro 131049. Aguarde pelo menos 24 horas antes de tentar de novo. Uma mensagem de marketing enviada dentro de uma janela de atendimento aberta não conta para esse limite.

### Aquecendo um número novo

1. Faça primeiro a verificação da empresa. Ela torna a conta elegível a escalar até 2.000, mas a Meta ainda aprova ou nega o aumento depois de uma revisão de qualidade, então confira o limite real antes de agendar envios
2. Envie seus primeiros templates para opt-ins recentes e de alta intenção (compradores dos últimos 30 dias, pessoas que mandaram mensagem a você)
3. Aumente o volume ao longo de 1-2 semanas enquanto o número se mantiver verde
4. Distribua os grandes envios ao longo de horas em vez de disparar tudo de uma vez
5. Observe os motivos de bloqueio no WhatsApp Manager depois de cada campanha

---

## Formatos de Mensagem

| Formato | Limites | Melhor para |
|--------|--------|----------|
| **Botões de resposta** | Até 3 botões, 20 caracteres cada | Sim/não, escolher um caminho, opt-out |
| **Mensagem de lista** | Até 10 linhas em até 10 seções, títulos de linha com 24 caracteres | Categorias de produtos, horários de agendamento, qualificação |
| **Botões de URL / ligação** (templates) | Abre um link ou inicia uma ligação | Checkout, rastreamento, linha de suporte |
| **Cabeçalho de mídia** | Imagem, vídeo ou documento | Fotos de produto, drops, recibos |
| **Mensagens de catálogo / produto** | Puxa de um catálogo de comércio da Meta | Navegar e comprar dentro do chat |

Diretrizes de copy:

- Mantenha cada balão em 1-3 frases curtas (algo como menos de 60 palavras)
- Use botões em vez de colar URLs cruas
- A formatação do WhatsApp funciona: `*negrito*`, `_itálico_`, quebras de linha
- Um ou dois emojis são aceitáveis. Ao contrário do SMS, eles não mudam o custo
- Cite a sua marca na primeira linha dos templates, já que muitos usuários não terão o seu número salvo

---

## Preços (de 2026-10)

A Meta passou do preço por conversa para o **preço por mensagem em 1º de julho de 2025**. Você paga por mensagem entregue, a uma tarifa definida pela categoria da mensagem e pelo código de país do destinatário.

| Tipo de mensagem | Como é cobrada |
|--------------|-----------------|
| **Template de marketing** | Cobrado em toda entrega, dentro ou fora de uma janela de atendimento |
| **Template de utilidade** | Cobrado fora de uma janela. Dentro de uma janela aberta era gratuito de 1º de julho de 2025 até **1º de outubro de 2026**, quando a Meta passou a cobrar |
| **Template de autenticação** | Cobrado por entrega; confira a tabela de tarifas atual para o tratamento dentro da janela no seu mercado |
| **Mensagem de atendimento** (resposta de texto livre) | Gratuita desde 1º de novembro de 2024. A partir de **1º de outubro de 2026**, cada número de telefone da empresa recebe **1.000 mensagens de atendimento gratuitas por mês** (sem acúmulo); depois disso, são cobradas por mensagem à mesma tarifa de utilidade/autenticação naquele mercado, sem faixas de volume |
| **Meta Business Agent** (agente de IA da Meta) | Cobrado por token a partir de 1º de agosto de 2026, cerca de US$ 2 por 1 milhão de tokens. Nunca gratuito |
| **Qualquer coisa dentro de uma janela de ponto de entrada gratuito** | Gratuito (veja abaixo) |

**Faixas de volume**: as tarifas de utilidade e autenticação caem conforme o volume mensal cresce, medido em todo o seu portfólio por mercado. As faixas reiniciam a cada mês-calendário. O marketing não tem faixas de volume, mas a Marketing Messages API permite definir um preço máximo por entrega.

**Conta prática**: as tarifas diferem muito por país. O marketing é a categoria mais cara em todos os mercados, muitas vezes várias vezes a tarifa de utilidade. Puxe as tarifas atuais das tabelas da Meta (ou do seu BSP, que incluem a margem dele) e modele o custo por pedido recuperado antes de lançar um fluxo.

As mudanças de outubro de 2026 significam que conversas de suporte além das primeiras 1.000 por mês por número, e atualizações de pedido dentro da janela, agora custam dinheiro. Se o seu business case antigo presumia que "as respostas são de graça", refaça-o.

---

## Anúncios Click-to-WhatsApp

Os anúncios Click-to-WhatsApp (CTWA) rodam no Facebook e no Instagram e abrem uma conversa no WhatsApp com a sua empresa quando tocados.

**Janela de ponto de entrada gratuito**: quando alguém envia mensagem a você a partir de um anúncio CTWA ou de um botão de call-to-action de uma Página do Facebook e você responde em 24 horas, abre-se uma janela de ponto de entrada gratuito a partir do momento em que você responde. A Meta diz que ela pode ficar aberta por até 7 dias (de 2026-10). Enquanto estiver aberta, a Meta não cobra por mensagens de marketing, utilidade, autenticação ou atendimento; as mensagens do Meta Business Agent continuam sendo cobradas. Confira o vencimento real da janela nos seus dados de entrega em vez de presumir o máximo.

Como usar:

1. **Ancore o anúncio em um motivo para conversar**: um quiz, ajuda com tamanhos, um orçamento, um código para resgatar
2. **Pré-preencha a primeira mensagem do usuário**: "Oi! Quero o meu código de boas-vindas de 15%."
3. **Responda rápido, com botões**: 2-3 perguntas de qualificação como botões de resposta
4. **Converta ou transfira enquanto a janela gratuita estiver aberta**: link de checkout, link de agendamento ou um atendente ao vivo
5. **Peça o opt-in de marketing na conversa** para poder fazer follow-up com templates depois

---

## Playbooks

### 1. Recuperação de carrinho abandonado

- **Gatilho**: 45-60 minutos após o abandono, apenas para contatos com opt-in de marketing no WhatsApp
- **Tipo**: template de marketing (fora da janela, e lembretes de carrinho são marketing por definição)
- **Saída**: interrompa na compra, no opt-out ou em 48 horas
- **Segundo toque** (opcional, 24 horas): só se o primeiro não foi lido nem clicado, e reserve qualquer desconto para este ponto

```text
Cabeçalho: [imagem do produto]
Corpo: Oi, {{1}}, aqui é a Acme. Você deixou {{2}} no seu carrinho. Estamos reservando para você, mas o estoque é limitado.
Rodapé: Responda STOP para sair
Botões: [URL: Finalizar compra] [Resposta rápida: Tenho uma dúvida]
```

"Tenho uma dúvida" abre uma janela de atendimento. Direcione para a transferência ao suporte abaixo.

### 2. Boas-vindas (após o opt-in ou CTWA)

- **Gatilho**: imediatamente após o opt-in, ou a primeira mensagem recebida de um anúncio
- **Tipo**: texto livre se a pessoa acabou de mandar mensagem (janela aberta), caso contrário um template de marketing

```text
Oi, {{1}}, boas-vindas à Acme! Aqui está o seu código: BEMVINDO15. O que você procura hoje?
Botões: [Skincare] [Cabelos] [Só olhando]
```

Cada botão leva a 2-3 sugestões de produtos com um link de checkout. Peça o opt-in de marketing aqui se a pessoa veio de um anúncio.

### 3. Reengajamento / win-back

- **Público**: clientes com opt-in e sem compra há 60-90 dias
- **Tipo**: template de marketing
- **Frequência**: 1-2 envios de marketing por mês para este segmento. Mais do que isso gera bloqueios e erros de limite por usuário

```text
Oi, {{1}}, aqui é a Acme. O seu {{2}} costuma acabar por volta de agora. Quer que a gente separe uma reposição?
Botões: [Sim, repor] [Agora não] [Parar promoções]
```

"Agora não" suprime a pessoa por 30 dias. "Parar promoções" faz o opt-out dela.

### 4. Transferência para o suporte

- **Gatilho**: um botão de ajuda, uma palavra-chave como "atendente", ou o bot não reconhecer a mensagem duas vezes
- **Tipo**: mensagens de atendimento (janela aberta). São cobradas a partir de 1º de outubro de 2026, então resolva com o menor número de mensagens possível

```text
Entendi. Vou conectar você a alguém da nossa equipe. O tempo típico de resposta é de menos de 10 minutos, das 9h às 18h.
```

Passe o contexto do carrinho ou do pedido ao atendente para que o cliente não precise repetir tudo. Fora do horário de atendimento, diga quando uma pessoa vai responder e ofereça uma lista de FAQ. Se a resposta passar de 24 horas, você precisará de um template de utilidade para responder.

---

## Fontes

Todas acessadas em 2026-10.

- Preços: https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing
- Atualizações de preços para mensagens de atendimento e utilidade (out. 2026): https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages
- Limites de mensagens: https://developers.facebook.com/documentation/business-messaging/whatsapp/messaging-limits
- Classificação de qualidade do número de telefone: https://www.facebook.com/business/help/896873687365001
- Categorização de templates: https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization
- Ritmo (pacing) de templates: https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-pacing
- Limites de marketing por usuário (incl. a restrição dos EUA): https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/per-user-limits/
- Opt-in: https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in
- Botões de resposta: https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-reply-buttons-messages
- Mensagens de lista: https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-list-messages
- Anúncios Click-to-WhatsApp: https://developers.facebook.com/documentation/ads-commerce/marketing-api/ad-creative/messaging-ads/click-to-whatsapp
