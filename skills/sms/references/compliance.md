# Referência de Compliance para SMS

Referência abrangente de compliance para marketing por SMS nas principais jurisdições, com modelos de texto de opt-in e modelos de resposta a STOP/HELP.

> Isto é orientação operacional, não aconselhamento jurídico. Para programas de alto volume (50 mil+ assinantes) ou qualquer programa com receita relevante, submeta a sua configuração de compliance a um advogado com experiência em TCPA.

---

## Estados Unidos: TCPA

### O que é

O Telephone Consumer Protection Act (1991, com emendas) regula ligações e textos de marketing. A FCC o fiscaliza; autores privados processam com base nele. Danos estatutários: US$ 500–US$ 1.500 **por mensagem**. Ações coletivas chegam facilmente a 7–8 dígitos.

### Níveis de consentimento

| Tipo | O que cobre | Como obter |
|------|---------------|----------------|
| **Consentimento expresso por escrito** | SMS de marketing (vendas, promoções, ofertas) | Checkbox + texto claro de divulgação, registrado eletronicamente com data e hora |
| **Consentimento expresso (não escrito)** | Informativo/transacional (entrega, alertas de conta) | Número de telefone fornecido durante a transação, com ciência de que será usado para enviar textos |
| **Relação comercial estabelecida** | NÃO é suficiente para SMS de marketing | Não se aplica |

### Requisitos do consentimento expresso por escrito

O fluxo de opt-in deve registrar tudo isto:

1. O destinatário concordou em receber SMS de marketing da sua marca
2. O destinatário entende que o consentimento não é condição para a compra
3. A divulgação mostrou a expectativa de frequência, o aviso de tarifas de mensagem e dados, as instruções de STOP/HELP e o link para os termos
4. A concordância foi registrada eletronicamente, com data e hora

### Modelo de divulgação de opt-in (em conformidade)

```
Ao se cadastrar por mensagem de texto, você concorda em receber mensagens de texto
automatizadas e recorrentes de marketing promocional e personalizado (por exemplo,
lembretes de carrinho) da [Marca] no número de celular usado no cadastro. O
consentimento não é condição para nenhuma compra. Responda HELP para ajuda e STOP
para cancelar. A frequência das mensagens varia. Podem ser aplicadas tarifas de
mensagens e dados. Veja os [Termos](link) e a [Privacidade](link).
```

Coloque isto **diretamente ao lado** do campo de telefone e do botão de envio. Não o enterre num rodapé.

### Horário de silêncio

- **Federal**: 8h às 21h no fuso horário local do destinatário
- **Estados mais rígidos**: Flórida (8h–20h), Oklahoma (8h–20h), Washington (8h–20h)
- **Recomendado pelas operadoras**: 9h–20h no horário local do destinatário
- **Padrão prático**: 9h–20h no horário local do destinatário, por segurança

O fuso horário é determinado pelo DDD, mas os DDDs mentem (as pessoas se mudam). As principais plataformas (Klaviyo, Postscript, Attentive) tratam isso automaticamente; confirme que a sua trata.

### Tratamento de STOP/HELP

**Variantes de STOP que você deve respeitar**: STOP, END, CANCEL, UNSUBSCRIBE, QUIT, STOPALL, OPTOUT

**Resposta ao STOP** (depois de receber o STOP):
```
Você foi descadastrado dos alertas da [Marca]. Não enviaremos mais mensagens. Responda HELP para ajuda.
```

**Variantes de HELP**: HELP, INFO

**Resposta ao HELP**:
```
Alertas da [Marca]: para ajuda, acesse [URL] ou escreva para [suporte@marca.com]. Podem ser aplicadas tarifas de mensagens e dados. Responda STOP para cancelar.
```

**Regras críticas**:
- Respeite o STOP **em segundos**, sempre, em todas as variantes de palavra-chave
- Não exija que o destinatário faça login ou visite um site para sair
- Uma confirmação de STOP é permitida; não envie mensagens adicionais depois dela
- As respostas ao HELP não contam como mensagens de marketing e não estão sujeitas ao horário de silêncio

### Exemplos de rodapé de compliance conforme a TCPA, por tipo de sequência

- **Confirmação de opt-in**: "Responda HELP para ajuda, STOP para cancelar. Podem ser aplicadas tarifas de mensagens e dados." (obrigatório)
- **Promocional recorrente**: "Responda STOP para sair" (obrigatório no mínimo trimestralmente; recomendado pelas operadoras em todo envio)
- **Transacional**: não exigido pela TCPA, mas as operadoras esperam; inclua por segurança

---

## Estados Unidos: A2P 10DLC

### O que é

O registro de Application-to-Person 10-Digit Long Code, operado pela The Campaign Registry (TCR). Obrigatório desde 2022 para empresas que enviam SMS por números 10DLC (long codes comuns). As operadoras (T-Mobile, AT&T, Verizon) o fazem cumprir; o tráfego não registrado é limitado ou bloqueado.

### Componentes do registro

1. **Registro da marca**
   - Razão social, EIN, tipo de empresa
   - Atribuição de uma nota de confiança (Standard ou Verified)
   - Mais confiança = melhor throughput, taxas menores

2. **Registro da campanha** (uma por caso de uso)
   - Caso de uso: Marketing, Account Notification, Customer Care, Public Service, Higher Education, Polling and Voting, 2FA, Delivery Notification etc.
   - Texto das mensagens de exemplo (deve corresponder ao que você realmente envia)
   - Descrição do fluxo de opt-in e captura de tela
   - Texto de opt-out
   - Texto da mensagem de ajuda
   - Estimativa de volume

3. **Atribuição de números de telefone** às campanhas

### Níveis de throughput (variam por operadora e nota de confiança)

| Nota de confiança + caso de uso | Throughput |
|------------------------|-----------|
| Marca Verified, marketing | 75–100+ msg/s |
| Marca Standard, marketing | 4–10 msg/s |
| Não registrado | 0,1 msg/s ou bloqueado |

### Rejeições comuns

- O texto da mensagem de exemplo não corresponde aos envios reais
- A captura de tela do fluxo de opt-in não mostra o texto de divulgação exigido
- Conteúdo "SHAFT" (Sex, Hate, Alcohol, Firearms, Tobacco) sem um caso de uso explícito
- Descrições de campanha genéricas ou vagas

**Tempo de processamento**: 1–7 dias úteis. Considere isso nos prazos de lançamento.

---

## UE / Reino Unido: GDPR + Diretiva ePrivacy

### Requisitos de consentimento

- **Opt-in explícito**: ação afirmativa clara (sem caixas pré-marcadas)
- **Específico**: o opt-in deve ser especificamente para SMS de marketing, separado dos Termos de Serviço genéricos
- **Informado**: o titular dos dados deve saber quem está tratando os dados e por quê
- **Livre**: não pode ser condicionado ao acesso ao serviço

### Disposições obrigatórias

- Identidade do remetente em toda mensagem
- Opt-out fácil em toda mensagem
- Direito de acesso aos dados (DSARs)
- Direito à exclusão
- Registros de consentimento mantidos durante o tratamento + o prazo de prescrição

### Exposição a multas

Multas do GDPR de até € 20 milhões ou 4% da receita global, o que for maior.

---

## Canadá: CASL

### Consentimento

- **Consentimento expresso**: opt-in explícito (mesmo padrão do consentimento expresso por escrito da TCPA nos EUA)
- **Consentimento implícito**: relação comercial existente nos últimos 24 meses (uso limitado, expira)

### Toda mensagem deve incluir

- Identificação do remetente (razão social + eventuais nomes de operação)
- Endereço postal
- Contato por telefone, e-mail ou site
- Mecanismo de descadastro que funcione em até 10 dias úteis

### Exposição a multas

Até CAD $10 milhões por violação. Fiscalizado pelo CRTC.

---

## Austrália: Spam Act 2003

- Consentimento expresso ou inferido (o inferido tem aplicação restrita)
- ID do remetente obrigatório
- Descadastro funcional obrigatório
- Fiscalizado pela ACMA

---

## Programas multijurisdicionais

Se você envia simultaneamente para EUA + UE + Canadá:

- Adote como padrão o critério **mais rigoroso** entre todas as jurisdições (consentimento expresso por escrito da TCPA nos EUA + opt-in explícito do GDPR)
- Registre a jurisdição do consentimento por assinante
- Adote como padrão o horário de silêncio de 9h–20h no horário local do destinatário
- Inclua todos os identificadores exigidos em toda mensagem

---

## Checklist de compliance pronto para auditoria

- [ ] Registro A2P 10DLC concluído (EUA, se aplicável)
- [ ] O fluxo de opt-in inclui todas as divulgações exigidas, ao lado do campo de telefone
- [ ] O texto de divulgação corresponde às mensagens de exemplo registradas no A2P
- [ ] O evento de opt-in registra: data e hora, IP, URL da página, divulgação exata exibida
- [ ] Palavras-chave STOP/HELP respeitadas em todas as variantes
- [ ] Horário de silêncio aplicado no nível da plataforma (horário local do destinatário)
- [ ] A política de privacidade inclui uma seção de SMS
- [ ] Os termos de serviço incluem termos de SMS
- [ ] Registros de consentimento retidos conforme a lei aplicável (tipicamente 4+ anos nos EUA, mais na UE)
- [ ] Processo para tratar DSARs (UE) e revogação de consentimento
- [ ] Identidade do remetente em toda mensagem
- [ ] Rodapé de compliance em toda mensagem promocional (recomendado) ou no mínimo trimestralmente (obrigatório)
- [ ] Teste STOP/HELP de um número de telefone real a cada trimestre para verificar se ainda funciona
