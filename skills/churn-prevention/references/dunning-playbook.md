# Playbook de Dunning

Guia completo para recuperar pagamentos recusados e reduzir o churn involuntário.

---

## Por Que o Dunning Importa

- Pagamentos que falham causam 30-50% de todo o churn de assinaturas
- A maioria dos pagamentos que falham é recuperável com a estratégia certa
- Negócios de assinatura perdem cerca de $129 bilhões por ano com churn involuntário
- Um dunning eficaz recupera 50-60% dos pagamentos que falharam

---

## A Linha do Tempo do Dunning

```
Dia -30 a -7:  Pré-dunning (prevenir falhas)
Dia 0:         Pagamento falha → Retentativa inteligente #1 + E-mail #1
Dia 1-3:       Retentativa inteligente #2 + E-mail #2
Dia 3-5:       Retentativa inteligente #3
Dia 5-7:       Retentativa inteligente #4 + E-mail #3
Dia 7-10:      Retentativa final + E-mail #4 (aviso final)
Dia 10-14:     Fim do período de carência → Conta pausada/cancelada
Dia 14+:       Começa a sequência de win-back
```

---

## Pré-Dunning: Prevenir Falhas Antes que Aconteçam

### Gestão de Validade do Cartão

| Timing | Ação |
|--------|--------|
| 30 dias antes do vencimento | E-mail: "Seu cartão com final 4242 vence no próximo mês" |
| 15 dias antes do vencimento | E-mail: "Atualize sua forma de pagamento para evitar interrupções" |
| 7 dias antes do vencimento | E-mail: "Seu cartão vence em 7 dias: atualize agora" |
| 3 dias antes do vencimento | Banner no app: "Forma de pagamento prestes a vencer" |

**Template de e-mail — Cartão vencendo:**
```
Assunto: Seu cartão com final 4242 vence em breve

Olá, [Nome],

O cartão cadastrado na sua assinatura do [Produto] vence em [data].

Atualize sua forma de pagamento agora para evitar qualquer interrupção:

[Atualizar forma de pagamento →]

Leva menos de 30 segundos.

— Equipe [Produto]
```

### Serviços de Atualização de Cartão

As principais bandeiras oferecem programas de atualização automática de cartão:

| Serviço | Bandeira | O Que Faz |
|---------|---------|--------------|
| Visa Account Updater (VAU) | Visa | Atualiza automaticamente números de cartão e datas de validade armazenados |
| Mastercard Automatic Billing Updater (ABU) | Mastercard | O mesmo para a Mastercard |
| Amex Cardrefresher | American Express | O mesmo para a Amex |

**Impacto:** reduz em 30-50% as recusas definitivas por cartões vencidos/substituídos.

**Como ativar:**
- **Stripe**: Automático, ativado por padrão
- **Chargebee**: Ativado nas configurações do gateway
- **Recurly**: Nativo, ativado por padrão
- **Braintree**: Entre em contato com o processador para ativar

### Formas de Pagamento Reserva

Peça uma segunda forma de pagamento:
- No cadastro: "Adicione uma forma de pagamento reserva" (baixa conversão)
- Após o primeiro pagamento aprovado: "Proteja sua conta com um cartão reserva" (timing melhor)
- Depois que um pagamento recusado é recuperado: "Adicione uma reserva para evitar interrupções futuras" (melhor timing: a pessoa sentiu o problema)

### Avisos Pré-Cobrança

Para planos anuais ou assinaturas de alto valor:
- E-mail 7 dias antes da renovação com valor e data
- Inclua o link para atualizar a forma de pagamento
- Mostre o que está incluído na renovação
- Exigido por algumas regulações para renovações automáticas

---

## Estratégia de Retentativa Inteligente

### Classificação por Tipo de Recusa

| Código | Tipo | Significado | Tentar de novo? |
|------|------|---------|--------|
| `insufficient_funds` | Brando | Saldo temporariamente baixo | Sim: tentar de novo em 2-3 dias |
| `card_declined` (genérico) | Brando | Vários motivos temporários | Sim: tentar de novo 3-4 vezes |
| `processing_error` | Brando | Problema de gateway/rede | Sim: tentar de novo em até 24h |
| `expired_card` | Definitivo | O cartão está vencido | Não: peça um novo cartão |
| `stolen_card` | Definitivo | Cartão com roubo reportado | Não: peça um novo cartão |
| `do_not_honor` | Brando/Definitivo | Banco recusou (ambíguo) | Tente mais uma vez e depois peça um novo cartão |
| `authentication_required` | Autenticação | SCA/3DS necessário | Leve o cliente a autenticar |

### Cronograma de Retentativa por Provedor

**Stripe (Smart Retries, recomendado):**
- Ative o "Smart Retries" em Stripe Dashboard → Billing → Settings
- O modelo de ML do Stripe escolhe o timing ideal de retentativa com base em bilhões de transações
- Normalmente 4-8 tentativas ao longo de 3-4 semanas
- Recupera ~15% a mais do que retentativas em cronograma fixo

**Cronograma manual de retentativa (se não houver retentativas inteligentes):**

| Retentativa | Timing | Melhor Dia/Horário |
|-------|--------|--------------|
| 1 | Dia 1 (24h após a falha) | Manhã, no mesmo dia da semana do original |
| 2 | Dia 3 | Tente outro horário do dia |
| 3 | Dia 5 | Depois do dia de pagamento típico (dias 1 e 15) |
| 4 | Dia 7 | Manhã do próximo dia útil |
| 5 (final) | Dia 10 | Última tentativa antes de o período de carência acabar |

**Insights sobre o timing das retentativas:**
- Tente de novo no mesmo dia do mês em que o pagamento original foi aprovado
- Tente de novo depois dos dias de pagamento comuns (dias 1 e 15 do mês)
- Evite retentativas nos fins de semana (taxas de aprovação menores)
- Retentativas pela manhã (8h-10h, horário local) têm desempenho um pouco melhor

---

## Sequência de E-mails de Dunning

Estes templates ilustram um cronograma e uma política possíveis. Antes de usá-los em
um rascunho voltado ao cliente, confirme datas, mudanças de acesso e retenção de dados
com a política de cobrança aplicável. Omita afirmações que você não consegue verificar.

### E-mail 1: Pagamento Falhou (Dia 0)

**Tom:** amigável, objetivo. Sem alarme.

```
Assunto: Ação necessária — seu pagamento não foi processado

Olá, [Nome],

Tentamos cobrar o seu [tipo de cartão] com final [últimos 4] pela
assinatura do [Produto] (R$ [valor]), mas a cobrança não foi processada.

Isso acontece de vez em quando — em geral, uma atualização rápida
do cartão resolve.

[Atualizar forma de pagamento →]

Seu acesso ainda não foi afetado. Vamos tentar de novo automaticamente,
mas atualizar o cartão é a solução mais rápida.

Precisa de ajuda? É só responder a este e-mail.

— Equipe [Produto]
```

### E-mail 2: Lembrete (Dia 3)

**Tom:** prestativo, um pouco mais urgente.

```
Assunto: Lembrete rápido — atualize seu pagamento do [Produto]

Olá, [Nome],

Só um aviso — ainda não conseguimos processar o seu pagamento de
R$ [valor] do [Produto].

[Atualizar forma de pagamento →]

Leva menos de 30 segundos. Seus [dados/projetos/acesso da equipe]
estão seguros, mas precisaremos de uma forma de pagamento válida
para manter a sua conta ativa.

Dúvidas? Responda aqui e a gente ajuda.

— Equipe [Produto]
```

### E-mail 3: Urgência (Dia 7)

**Tom:** direto, com consequências claras.

```
Assunto: Sua conta do [Produto] será pausada em 3 dias

Olá, [Nome],

Tentamos processar o seu pagamento várias vezes, mas o seu
[tipo de cartão] com final [últimos 4] continua sendo recusado.

Se não recebermos o pagamento até [data], sua conta será
pausada e você perderá o acesso a:

• [Feature/dado-chave que a pessoa usa]
• [Projetos/workspace dela]
• [Acesso da equipe para X membros]

[Atualizar forma de pagamento agora →]

Seus dados não serão apagados — você pode reativar a qualquer momento
atualizando a forma de pagamento.

— Equipe [Produto]
```

### E-mail 4: Aviso Final (Dia 10)

**Tom:** final, claro, sem chantagem emocional.

```
Assunto: Última chance de manter sua conta do [Produto] ativa

Olá, [Nome],

Este é o nosso último lembrete. Seu pagamento de R$ [valor] está
em atraso, e sua conta será pausada amanhã ([data]).

[Atualizar forma de pagamento →]

Depois da pausa:
• Seus dados ficam guardados por [90 dias]
• Você pode reativar a qualquer momento
• Basta atualizar o cartão para restaurar o acesso

Se você pretendia cancelar, não precisa fazer nada — sua conta
será pausada automaticamente.

— Equipe [Produto]
```

---

## Gestão do Período de Carência

### O Que Acontece Durante o Período de Carência

| Configuração | Recomendação |
|---------|---------------|
| Duração | 7-14 dias após a retentativa final |
| Acesso | Reduzido (somente leitura) ou acesso completo |
| Visibilidade | Banner no app: "Pagamento em atraso — atualize para continuar" |
| Retentativa | Continuar as retentativas em segundo plano durante a carência |
| Comunicação | Os e-mails de dunning continuam |

### Opções de Redução de Acesso

**Opção A: Acesso completo durante a carência (recomendada para B2B)**
- Menos atrito, o cliente se sente respeitado
- Maior taxa de recuperação (ele ainda enxerga valor)
- Risco: alguns clientes exploram o período de carência

**Opção B: Acesso somente leitura (recomendada para B2C)**
- Pode ver, mas não criar/editar
- Cria urgência sem medo de perder dados
- Mensagem clara: "Atualize o pagamento para retomar o acesso completo"

**Opção C: Bloqueio imediato (não recomendada)**
- Agressiva, prejudica o relacionamento
- Menor taxa de recuperação
- Só adequada para planos de custo muito baixo

### Pós-Carência

| Timing | Ação |
|--------|--------|
| Fim do período de carência | Pausar a conta (não excluir) |
| Dia 1 após a pausa | E-mail "Sua conta foi pausada" |
| Dia 7 após a pausa | Lembrete "Seus dados ainda estão aqui" |
| Dia 30 após a pausa | Tentativa de win-back com nova oferta |
| Dia 60 após a pausa | Win-back final |
| Dia 90 após a pausa | Aviso de exclusão de dados (se aplicável) |

---

## Configuração por Provedor

### Stripe

**Ative o Smart Retries:**
1. Dashboard → Settings → Billing → Subscriptions and emails
2. Ative o "Smart Retries" em retry rules
3. Configure os e-mails de pagamento falho em Dashboard → Settings → Emails

**Regras de retentativa personalizadas (se não usar o Smart Retries):**
```
Retry 1: 3 dias após a falha
Retry 2: 5 dias após a falha
Retry 3: 7 dias após a falha
Final:   Marcar a assinatura como unpaid após a última retentativa
```

**Eventos de webhook a tratar:**
- `invoice.payment_failed` — dispara o dunning
- `invoice.paid` — cancela o dunning, restaura o acesso
- `customer.subscription.updated` — mudanças de status
- `customer.subscription.deleted` — cancelamento final

### Chargebee

**Dunning nativo:**
1. Settings → Configure Chargebee → Retry Settings
2. Configure as tentativas e os intervalos de retentativa
3. Settings → Configure Chargebee → Email Notifications → Dunning

**Opções de dunning:**
- Retentativas automáticas com cronograma configurável
- E-mails de dunning nativos (templates personalizáveis)
- Configuração de período de carência por plano

### Paddle

**Dunning gerenciado:**
- A Paddle cuida das retentativas e do dunning automaticamente
- Personalização limitada (a Paddle gerencia o relacionamento)
- **Webhooks do Paddle Billing** (nomes de `event_type` separados por ponto):
  - `transaction.payment_failed` informa uma tentativa de pagamento que falhou. Use o `subscription_id` para associar a uma renovação de assinatura; uma transação avulsa que falhou não é churn de assinatura.
  - `subscription.past_due` informa que a assinatura está em atraso.
  - `subscription.canceled` informa um cancelamento efetivo. Um cancelamento agendado para o próximo período de cobrança emite antes `subscription.updated`; mantenha o acesso conforme o estado atual da assinatura até essa mudança entrar em vigor.
- Configure as assinaturas de notificação com estes nomes exatos. `subscription.payment_failed` e `subscription.cancelled` não são tipos de evento do Paddle Billing; não misture os webhooks do Billing com os nomes de alerta separados do Paddle Classic.
- Verifique os contratos de [falha de pagamento](https://developer.paddle.com/webhooks/transactions/transaction-payment-failed/) e de [cancelamento](https://developer.paddle.com/webhooks/subscriptions/subscription-canceled/) antes de ligar as mudanças de estado da conta.
- Ideal para uma abordagem sem mão na massa

### Recurly

**Revenue Recovery:**
1. Configuration → Dunning Management
2. Defina o cronograma de retentativa por plano
3. Configure o período de carência e a ação final (pausar vs. cancelar)

**Recursos avançados:**
- Otimização de retentativa com machine learning
- Cronogramas de dunning por plano
- Account Updater nativo

---

## Dunning Dentro do App

Não dependa só do e-mail. Mostre as falhas de pagamento no app:

### Padrão de Banner
```
┌──────────────────────────────────────────────────────┐
│ ⚠ Seu pagamento de R$ 29 falhou. Atualize o cartão   │
│ para não perder o acesso. [Atualizar pagamento →]    │
│ [Dispensar]                                          │
└──────────────────────────────────────────────────────┘
```

**Regras:**
- Mostre a cada carregamento de página durante o período de dunning
- Permita dispensar (mas mostre de novo na próxima sessão)
- Link direto para a atualização do pagamento (o menor número possível de cliques)
- Não bloqueie o produto: deixe-os continuar usando

### Padrão de Modal (para o aviso final)
```
┌─────────────────────────────────────┐
│                                     │
│  Sua conta será pausada             │
│  em [data]                          │
│                                     │
│  Atualize sua forma de pagamento    │
│  para manter o acesso aos seus [X]  │
│  projetos e [Y] membros da equipe.  │
│                                     │
│  [Atualizar forma de pagamento]     │
│  [Lembrar mais tarde]               │
│                                     │
└─────────────────────────────────────┘
```

---

## Medindo o Desempenho do Dunning

### Principais Métricas

| Métrica | Como Calcular | Meta |
|--------|-----------------|--------|
| Taxa de recuperação | Pagamentos recuperados / total de falhas | 50-60% |
| Taxa de recuperação por tipo de recusa | Recuperados / falhas por tipo | Brando: 70%+, Definitivo: 40%+ |
| Tempo até a recuperação | Dias da falha até o pagamento aprovado | <5 dias |
| Taxa de prevenção do pré-dunning | Falhas evitadas / falhas esperadas | 20-30% |
| Taxa de abertura dos e-mails de dunning | Aberturas / enviados por e-mail | 60%+ |
| Taxa de cliques dos e-mails de dunning | Cliques / aberturas por e-mail | 30%+ |
| Receita recuperada (mensal) | Soma dos valores de pagamentos recuperados | Acompanhe a tendência |
| Receita perdida com churn involuntário | Soma dos valores falhos + não recuperados | Acompanhe a tendência |

### Benchmarking

**Por estágio da empresa:**

| Estágio | Churn Involuntário Típico | Meta Após a Otimização |
|-------|--------------------------|--------------------------|
| Inicial (< $1M de ARR) | 3-5% do MRR/mês | 1-2% |
| Crescimento ($1-10M de ARR) | 2-4% do MRR/mês | 0,5-1,5% |
| Escala ($10M+ de ARR) | 1-3% do MRR/mês | 0,3-0,8% |

### Cálculo de ROI

```
Valor assumido de faturas que falharam:   $10.000/mês
Valor coletado na linha de base:          30% ($3.000/mês)
Valor coletado no cenário:                60% ($6.000/mês)
Caixa adicional recuperado:               $3.000/mês
Se repetido por 12 meses:                 $36.000/ano
Custo incremental assumido de ferramentas: $200-500/mês
Razão receita recuperada / ferramentas:   6-15x
Líquido de ferramentas / custo:           5-14x (500-1.400%)
```

Os 6–15x são caixa recuperado ÷ custo de ferramentas. Líquido das ferramentas, ficam em 5–14x (`(3.000 - 500) / 500 = 5`; `(3.000 - 200) / 200 = 14`), antes de mão de obra e taxas de pagamento. Valide a meta de recuperação de 60% contra a sua própria linha de base. Veja [lucro bruto versus lucro líquido](https://stripe.com/resources/more/gross-vs-net-profit-what-businesses-need-to-know).
