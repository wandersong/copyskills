# Definições dos estágios do ciclo de vida

Templates completos para os estágios do ciclo de vida do lead, critérios de MQL por tipo de negócio, SLAs e workflows de rejeição/reciclagem.

## Templates de estágio

### Subscriber

**Critérios de entrada:**
- Aceitou receber blog, newsletter ou atualizações de conteúdo
- Não exige informação da empresa

**Critérios de saída:**
- Informa dados da empresa via formulário ou enriquecimento
- Visita 3+ páginas em uma sessão
- Baixa conteúdo restrito (gated)

**Responsável:** Marketing (automatizado)

**Ações na entrada:**
- Adicionar ao nurture de newsletter
- Começar a acompanhar o score de engajamento

---

### Lead

**Critérios de entrada:**
- Contato identificado com nome + e-mail + empresa
- Pode vir de preenchimento de formulário, enriquecimento ou importação

**Critérios de saída:**
- Atinge o limiar de MQL (fit + engajamento)
- Qualificado manualmente por marketing/SDR

**Responsável:** Marketing

**Ações na entrada:**
- Enriquecer os dados do contato (porte da empresa, setor, cargo)
- Começar o scoring
- Adicionar à sequência de nurture relevante

---

### MQL (Marketing Qualified Lead)

**Critérios de entrada:**
- Atinge o limiar de score de fit E o de score de engajamento
- OU dispara uma ação de alta intenção (pedido de demo, página de preços + preenchimento de formulário)

**Critérios de saída:**
- Vendas aceita (vira SQL)
- Vendas rejeita (reciclado para nurture com código de motivo)
- Sem resposta dentro do SLA (escalado ao gerente)

**Responsável:** Marketing → Vendas (handoff)

**Ações na entrada:**
- Alerta instantâneo ao vendedor atribuído
- Criar tarefa de follow-up com SLA de 4 horas
- Pausar as sequências de nurture de marketing
- Registrar toda a atividade recente para dar contexto a vendas

---

### SQL (Sales Qualified Lead)

**Critérios de entrada:**
- O vendedor teve uma conversa de qualificação
- Confirmado: orçamento, autoridade, necessidade ou prazo (pelo menos 2 dos 4)

**Critérios de saída:**
- Oportunidade criada com valor projetado
- Desqualificado (reciclado com código de motivo)

**Responsável:** Vendas (SDR ou AE)

**Ações na entrada:**
- Atualizar o estágio do ciclo de vida no CRM
- Avisar o AE se foi qualificado por um SDR
- Iniciar a sequência de vendas, se ainda não estiver em conversa

---

### Oportunidade

**Critérios de entrada:**
- Oportunidade formal criada no CRM
- Valor do negócio, data de fechamento e etapa atribuídos

**Critérios de saída:**
- Closed-won ou closed-lost

**Responsável:** Vendas (AE)

**Ações na entrada:**
- Adicionar ao relatório de pipeline
- Criar tarefas do negócio (proposta, demo etc.)
- Avisar o CS se o negócio tem boa chance de fechar

---

### Cliente

**Critérios de entrada:**
- Negócio closed-won
- Contrato assinado e condições de pagamento definidas

**Critérios de saída:**
- Churn, expansão ou renovação

**Responsável:** Customer Success / Gestão de contas

**Ações na entrada:**
- Disparar a sequência de onboarding
- Atribuir um gerente de CS
- Agendar a call de kickoff
- Remover de todas as sequências de vendas

---

### Evangelista

**Critérios de entrada:**
- NPS 9-10, ou comportamento ativo de indicação
- Concordou com case, depoimento ou programa de indicação

**Critérios de saída:**
- Participação contínua no programa

**Responsável:** Customer Success + Marketing

**Ações na entrada:**
- Adicionar ao programa de advocacy
- Solicitar case ou depoimento
- Convidar para o programa de indicação
- Destacar em campanhas de marketing (com permissão)

---

## Templates de critérios de MQL por tipo de negócio

Cada limiar abaixo se encaixa apenas na sua própria tabela de pontos. O [scoring-models.md](scoring-models.md) traz modelos de exemplo mais completos, com pesos e limiares diferentes, e o método de holdout para definir um limiar a partir dos seus próprios dados de closed-won, que é melhor que qualquer um dos conjuntos de números de exemplo.

### PLG (Product-Led Growth)

**Score de fit (peso de 40%):**

| Atributo | Pontos |
|----------|--------|
| Porte da empresa 10-500 | +15 |
| Porte da empresa 500-5000 | +20 |
| Setor-alvo | +10 |
| Cargo de decisor | +15 |
| Usa ferramenta complementar | +10 |

**Score de engajamento (peso de 60%): dê muito peso ao uso do produto:**

| Sinal | Pontos |
|-------|--------|
| Criou conta gratuita | +15 |
| Concluiu o onboarding | +20 |
| Usou uma funcionalidade central 3+ vezes | +25 |
| Convidou um membro do time | +20 |
| Atingiu o limite de uso | +15 |
| Visitou a página de preços | +10 |

**Limiar de MQL:** 65 pontos

---

### Sales-led (enterprise)

**Score de fit (peso de 60%): dê muito peso ao fit:**

| Atributo | Pontos |
|----------|--------|
| Porte da empresa 500+ | +20 |
| Setor-alvo | +15 |
| Cargo de VP+ | +20 |
| Autoridade de orçamento confirmada | +15 |
| Usa produto de concorrente | +10 |

**Score de engajamento (peso de 40%):**

| Sinal | Pontos |
|-------|--------|
| Pediu demo | +25 |
| Participou de webinar | +10 |
| Baixou whitepaper | +10 |
| Visitou a página de preços 2+ vezes | +15 |
| Engajou com e-mail de vendas | +10 |

**Limiar de MQL:** 70 pontos

---

### Mid-market (equilibrado)

**Score de fit (peso de 50%):**

| Atributo | Pontos |
|----------|--------|
| Porte da empresa 50-1000 | +15 |
| Setor-alvo | +10 |
| Cargo de gerente+ | +15 |
| Geografia-alvo | +10 |

**Score de engajamento (peso de 50%):**

| Sinal | Pontos |
|-------|--------|
| Pedido de demo | +25 |
| Cadastro em teste grátis | +20 |
| Visita à página de preços | +10 |
| Download de conteúdo (2+) | +10 |
| Cliques em e-mail (3+) | +10 |
| Presença em webinar | +10 |

**Limiar de MQL:** 60 pontos

---

## Templates de SLA

### SLA de MQL para SQL

| Métrica | Meta | Escalonamento |
|---------|------|---------------|
| Primeira tentativa de contato | Em até 4 horas úteis | Alerta ao gerente de vendas em 4 horas |
| Decisão de qualificação | Em até 48 horas | Escalonamento automático em 48 horas |
| Reunião agendada (se qualificado) | Em até 5 dias úteis | Sinalização na revisão semanal de pipeline |

### SLA de SQL para oportunidade

| Métrica | Meta | Escalonamento |
|---------|------|---------------|
| Call de discovery concluída | Em até 3 dias úteis após o SQL | Alerta ao gerente de AEs |
| Oportunidade criada | Em até 5 dias úteis após o SQL | Sinalização na revisão de pipeline |

### SLA de oportunidade até o fechamento

| Métrica | Meta | Escalonamento |
|---------|------|---------------|
| Proposta entregue | Em até 5 dias úteis após a demo | Alerta ao gerente de AEs |
| Negócio parado na etapa | 2x a média de dias daquela etapa | Sinalização na revisão de pipeline |
| Data de fechamento adiada 2+ vezes | Imediato | Revisão de forecast obrigatória |

---

## Rejeição e reciclagem de leads

### Códigos de motivo de rejeição

| Código | Motivo | Ação de reciclagem |
|--------|--------|--------------------|
| **FIT-01** | Empresa pequena demais | Nurture; refazer o score se a empresa crescer |
| **FIT-02** | Setor errado | Arquivar; não reciclar |
| **FIT-03** | Cargo errado / sem autoridade | Nurture; monitorar mudanças organizacionais |
| **ENG-01** | Sem resposta após 3 tentativas | Reciclar para nurture em 90 dias |
| **ENG-02** | Interessado, mas timing ruim | Reciclar para nurture; reengajar em 60 dias |
| **QUAL-01** | Sem orçamento | Reciclar para nurture em 90 dias |
| **QUAL-02** | Usa concorrente, preso em contrato | Reciclar; acionar antes da renovação do contrato |
| **QUAL-03** | Não é um projeto real | Arquivar; não reciclar |

### Workflow de reciclagem

1. Vendas rejeita o MQL com um código de motivo
2. O CRM atualiza o estágio do ciclo de vida para "Recycled"
3. O lead entra na sequência de nurture de reciclagem (diferente do nurture original)
4. O score de engajamento volta ao valor-base (mantém o score de fit)
5. Se o lead reengaja e cruza o limiar de MQL, é roteado de novo a vendas com a flag "Recycled MQL"
6. Acompanhe a taxa de conversão de MQLs reciclados separadamente

### Sequência de nurture de reciclagem

- **Frequência:** quinzenal ou mensal (menor que a do nurture inicial)
- **Conteúdo:** insights do setor, cases, novidades do produto
- **Duração:** 6 meses, depois arquivar se não houver engajamento
- **Gatilho de novo MQL:** ação de alta intenção (pedido de demo, nova visita à página de preços)

---

## Estágios outbound

Contatos outbound não se encaixam no ciclo de vida inbound: eles nunca "convertem" num formulário e a maioria nunca responde. Acompanhe-os em estágios próprios, para que o pipeline outbound não fique escondido dentro de "Lead" e as respostas não se percam.

| Estágio | Entrada | Saída | Responsável |
|---------|---------|-------|-------------|
| **Targeted (alvo definido)** | Adicionado a uma lista outbound: fit checado, e-mail verificado, tier atribuído | Inscrito em uma sequência, ou descartado | SDR / dono do outbound |
| **In sequence (em sequência)** | Primeiro toque enviado | Qualquer resposta, sequência concluída ou descadastro | SDR / dono do outbound |
| **Replied (respondeu)** | Qualquer resposta humana em qualquer canal | Classificada em até um dia útil | SDR |
| **Positive (positivo)** | A resposta mostra interesse ou pede informação | Reunião agendada, ou silêncio por 14 dias | SDR |
| **Meeting booked (reunião agendada)** | Convite de calendário aceito | Reunião realizada ou no-show | SDR → AE |
| **Meeting held (reunião realizada)** | A reunião aconteceu | Qualificado em oportunidade, ou reciclado | AE |
| **Opportunity (oportunidade)** | Qualificada (mesma definição do inbound) | Closed-won ou closed-lost | AE |
| **Not now (agora não)** | Pediu para ser contatado depois | Data do lembrete atingida → volta para Targeted | SDR |
| **Suppressed (suprimido)** | Descadastrou, deu bounce, hostil, cliente ou concorrente | Nunca (a menos que se inscreva de novo) | Sistema |

**Campos a capturar em todo contato outbound** para que as reuniões possam ser atribuídas e as sequências comparadas:
- Lista de origem e provedor de dados
- Sinal (tipo e data) que o colocou na lista
- Tier
- Sequência e passo que geraram a resposta
- Canal da resposta (e-mail, LinkedIn, telefone, outro)
- Tipo de resposta (veja a referência de tratamento de respostas da skill cold-email)
- Data e resultado da última verificação

**SLA de handoff:** respostas positivas recebem retorno humano em poucos minutos em horário comercial, e uma proposta de reunião já nessa primeira resposta. Reuniões agendadas por um SDR passam para o AE com o briefing da conta e a thread completa anexada.

**Outbound e inbound colidem.** Se um contato outbound preenche um formulário ou se cadastra, mantenha o histórico e o responsável do outbound e registre a ação inbound. Não deixe o workflow inbound reatribuir o contato e reiniciar uma sequência de nurture no meio de uma conversa.
