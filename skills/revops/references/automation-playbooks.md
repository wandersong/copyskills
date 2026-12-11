# Playbooks de automação

Receitas de workflow específicas por plataforma para HubSpot, Salesforce, ferramentas de agendamento e automação entre ferramentas.

## Receitas de workflow no HubSpot

### 1. Alerta e atribuição de MQL

**Nome:** MQL Notification and Task Creation
**Gatilho:** a propriedade do contato "Lifecycle Stage" muda para "Marketing Qualified Lead"
**Ações:**
1. Rotacionar o responsável pelo contato entre o time de vendas (round-robin)
2. Enviar notificação interna por e-mail ao responsável com o contexto do lead
3. Criar tarefa: "Follow up with [Nome do contato]" com prazo de 4 horas
4. Enviar notificação no Slack para o canal #sales-alerts
5. Inscrever na sequência "MQL Follow-Up" (se usar HubSpot Sequences)
**Resultado:** todo MQL é atribuído instantaneamente com um SLA claro
**Observações:** defina critérios de inscrição para excluir leads que já têm vendedor responsável

---

### 2. Escalonamento de SLA de MQL

**Nome:** MQL SLA Breach Alert
**Gatilho:** a propriedade do contato "Lifecycle Stage" é igual a "MQL" E "Days since last contacted" é maior que 0,5 (12 horas)
**Ações:**
1. Enviar e-mail interno ao responsável pelo contato: "SLA warning: [Nome do contato] has not been contacted"
2. Se ainda não houver atividade após 24 horas, enviar alerta ao gerente de vendas
3. Se ainda não houver atividade após 48 horas, reatribuir o responsável por rotação, se o time tiver acordado uma regra de reatribuição; caso contrário, alertar o gerente e manter o responsável (veja [inbound-routing.md](inbound-routing.md))
4. Criar tarefa para o novo responsável: "Urgent: Contact [Nome do contato] — reassigned due to SLA breach"
**Resultado:** nenhum MQL fica mais de 48 horas sem ser trabalhado
**Observações:** exclua contatos cujo último tipo de atividade seja "Call" ou "Meeting" (já engajados)

---

### 3. Atualização de lead scoring e promoção a MQL

**Nome:** Auto-MQL on Score Threshold
**Gatilho:** a propriedade do contato "HubSpot Score" é maior ou igual a 65
**Ações:**
1. Definir o lifecycle stage como "Marketing Qualified Lead"
2. Definir "MQL Date" como a data atual
3. Suprimir dos workflows de nurture de marketing
4. Disparar o workflow de MQL Alert (receita nº 1)
**Resultado:** os leads são promovidos automaticamente a MQL ao atingir o limiar de scoring
**Observações:** adicione uma lista de supressão para clientes existentes e concorrentes

---

### 4. Notificação de reunião agendada

**Nome:** Meeting Booked Alert to AE
**Gatilho:** uma atividade de reunião é registrada para o contato (via Calendly/HubSpot meetings)
**Ações:**
1. Enviar e-mail interno ao responsável pelo contato com os detalhes da reunião
2. Atualizar a propriedade do contato "Last Meeting Booked" para a data atual
3. Se o lifecycle stage for "Lead", atualizar para "MQL"
4. Criar tarefa: "Prepare for meeting with [Nome do contato]" com prazo de 1 hora antes da reunião
5. Enviar notificação no Slack para o canal #meetings
**Resultado:** os AEs chegam preparados a toda reunião, com contexto completo
**Observações:** inclua no e-mail de notificação as páginas visitadas recentemente e os conteúdos baixados

---

### 5. Handoff de closed-won para o CS

**Nome:** Customer Onboarding Trigger
**Gatilho:** a etapa do negócio muda para "Closed Won"
**Ações:**
1. Atualizar o lifecycle stage do contato associado para "Customer"
2. Definir a data "Customer Since" como a data atual
3. Atribuir o contato a um membro do time de CS (conforme segmento/território)
4. Criar tarefa para o CS: "Schedule kickoff call with [Nome da empresa]" com prazo de 2 dias úteis
5. Inscrever o contato na sequência de e-mails "Customer Onboarding"
6. Enviar notificação interna ao gerente de CS
7. Remover de todas as sequências de vendas
**Resultado:** handoff fluido de vendas para customer success
**Observações:** inclua na notificação ao CS as notas do negócio, o valor do contrato e os principais stakeholders

---

### 6. Alerta de negócio parado

**Nome:** Pipeline Hygiene — Stale Deal Detection
**Gatilho:** a propriedade do negócio "Days in current stage" é maior que [2x a média daquela etapa]
**Ações:**
1. Enviar e-mail interno ao responsável pelo negócio: "Deal stale alert: [Nome do negócio] has been in [Etapa] for [X] days"
2. Criar tarefa: "Update or close [Nome do negócio]" com prazo de 3 dias úteis
3. Se não houver atualização após 7 dias, alertar o gerente de vendas
4. Adicionar à lista "Stale Deals" do dashboard
**Resultado:** o pipeline fica limpo e o forecast fica preciso
**Observações:** personalize os limites por etapa (Discovery: 14 dias, Proposta: 10 dias, Negociação: 21 dias)

---

### 7. Reentrada de lead reciclado no nurture

**Nome:** MQL Recycling to Nurture
**Gatilho:** a propriedade do contato "Sales Rejection Reason" é conhecida (qualquer valor)
**Ações:**
1. Atualizar o lifecycle stage para "Recycled"
2. Redefinir o score de engajamento para o valor-base (manter o score de fit)
3. Inscrever na sequência "Recycled Lead Nurture" (menor frequência)
4. Definir "Recycle Date" como a data atual
5. Definir o gatilho de reinscrição: se o HubSpot Score superar o limiar novamente, disparar de novo o workflow de MQL
**Resultado:** leads rejeitados ganham uma segunda chance sem entupir o pipeline
**Observações:** acompanhe a taxa de conversão de reciclado para MQL como uma métrica separada

---

### 8. Resumo de atividade dos leads

**Nome:** Daily Lead Activity Summary
**Gatilho:** agendado, todo dia às 8h no horário local
**Ações:**
1. Filtrar contatos: lifecycle stage é "SQL" ou "Opportunity" E teve atividade no site nas últimas 24 horas
2. Enviar um e-mail de resumo a cada responsável com a atividade dos seus leads
3. Incluir: páginas visitadas, conteúdos baixados, e-mails abertos/clicados
**Resultado:** os vendedores começam cada dia sabendo quais leads estão ativos
**Observações:** inclua apenas leads com atividade relevante (exclua visitas isoladas à homepage)

---

## Equivalentes em Salesforce Flow

### 1. Alerta e atribuição de MQL (Salesforce Flow)

**Tipo:** Record-Triggered Flow
**Objeto:** Lead
**Gatilho:** o campo "Status" do Lead muda para "MQL"
**Passos do flow:**
1. Get Records: consultar o objeto customizado "Rep Assignment" para achar o próximo vendedor disponível
2. Update Records: definir o Lead Owner como o vendedor atribuído
3. Create Records: criar uma Task, "Contact MQL: {Lead.Name}", com data de vencimento = NOW + 4 horas
4. Action: enviar alerta por e-mail ao novo responsável pelo lead
5. Update Records: atualizar o timestamp de última atribuição em "Rep Assignment"
**Observações:** use um objeto customizado "Rep Assignment" para controlar o estado do round-robin

### 2. Escalonamento de SLA (Salesforce Flow)

**Tipo:** Scheduled-Triggered Flow
**Agenda:** a cada 4 horas em horário comercial
**Passos do flow:**
1. Get Records: Leads com Status = "MQL" E LastActivityDate < TODAY - 1
2. Decision: o lead tem mais de 48 horas sem atividade?
   - SIM → avisar o gerente e criar tarefa urgente; reatribuir ao próximo vendedor apenas sob uma regra de reatribuição acordada
   - NÃO → enviar e-mail de lembrete ao responsável atual
**Observações:** combine com o Process Builder para alertas em tempo real na atribuição inicial

### 3. Automação das etapas do pipeline (Salesforce Flow)

**Tipo:** Record-Triggered Flow
**Objeto:** Opportunity
**Gatilho:** o campo Stage é atualizado
**Passos do flow:**
1. Decision: para qual etapa mudou?
2. Para cada etapa:
   - **Discovery:** criar a tarefa "Complete discovery questionnaire"
   - **Demo:** criar a tarefa "Prepare demo environment"
   - **Proposta:** criar a tarefa "Send proposal" + alertar o deal desk se o ACV > US$ 25 mil
   - **Closed Won:** disparar o handoff para o CS (criar Case, atribuir responsável do CS, enviar e-mail de boas-vindas)
   - **Closed Lost:** criar a tarefa "Log loss reason" + adicionar ao relatório de análise de win/loss

### 4. Detecção de negócio parado (Salesforce Flow)

**Tipo:** Scheduled-Triggered Flow
**Agenda:** diariamente às 7h
**Passos do flow:**
1. Get Records: Opportunities abertas com Days_In_Stage > Stage_SLA_Threshold
2. Percorrer os resultados:
   - Create Task: "Update stale deal: {Opportunity.Name}"
   - Enviar e-mail ao Opportunity Owner
   - Se Days_In_Stage > 2x o limite, enviar e-mail ao gerente do Owner
3. Atualizar o campo customizado "Stale Flag" = true para visibilidade no dashboard

---

## Padrões de integração com Calendly / SavvyCal

### Agendamento de reuniões em round-robin

**Configuração no Calendly:**
1. Crie um tipo de evento de equipe com todos os vendedores elegíveis
2. Distribuição: "Optimize for equal distribution"
3. Disponibilidade: cada vendedor gerencia a própria agenda
4. Buffer: 15 min antes e depois das reuniões
5. Antecedência mínima: 4 horas (evite agendamentos de última hora)

**Integração com o CRM:**
1. O webhook do Calendly dispara no agendamento
2. Casar o e-mail do convidado com um contato do CRM
3. Se o contato existe, atribuir a reunião ao responsável pelo contato (sobrepor o round-robin se já tiver dono)
4. Se for um contato novo, criar o lead, atribuir pelas regras de roteamento e registrar a reunião
5. Definir o lifecycle stage como MQL (reunião = alta intenção)

### Configuração do SavvyCal

**Vantagens sobre o Calendly:**
- Agendamento por prioridade (prefere certos horários)
- Calendários sobrepostos (mostram a disponibilidade do time em uma só visão)
- Links de agendamento personalizados por vendedor

**Padrão de integração:**
1. Crie um link de agendamento de equipe com regras de prioridade
2. Webhook no agendamento → Zapier/Make → CRM
3. Casar ou criar o contato, atribuir o responsável, criar a tarefa
4. Enviar a confirmação com materiais de preparação para a reunião

### Roteamento de reuniões por critérios

```
Formulário de agendamento enviado
├─ Porte da empresa > 500? (campo do formulário)
│  ├─ SIM → Rotear para a agenda do AE enterprise
│  └─ NÃO ↓
├─ Já é cliente? (consulta no CRM)
│  ├─ SIM → Rotear para a agenda do responsável pela conta
│  └─ NÃO ↓
└─ Round-robin entre o time de SDRs
```

### Workflow de no-show

**Gatilho:** o horário da reunião passa + nenhuma nota de reunião registrada em 30 minutos
**Ações:**
1. Aguardar 30 minutos depois do horário agendado
2. Verificar: foi registrada uma ligação ou reunião?
   - SIM → nenhuma ação
   - NÃO → enviar ao prospect o e-mail "Sorry we missed you"
3. Criar tarefa: "Reschedule with [Nome do contato]" com prazo no próximo dia útil
4. Se for o segundo no-show, sinalizar o contato e alertar o gerente

---

## Padrões de Zapier entre ferramentas

### 1. Novo lead → CRM + Slack + tarefa

**Gatilho:** novo envio de formulário (Typeform, HubSpot, Webflow)
**Ações:**
1. Criar/atualizar o contato no CRM
2. Enriquecer com seu provedor de enriquecimento (HubSpot Breeze, Clay, Apollo ou similar)
3. Postar no Slack #new-leads com os dados enriquecidos
4. Criar tarefa na ferramenta de gestão de projetos (Asana, Linear)

### 2. Reunião agendada → CRM + e-mail de preparação

**Gatilho:** novo agendamento no Calendly/SavvyCal
**Ações:**
1. Encontrar ou criar o contato no CRM
2. Atualizar o lifecycle stage para MQL
3. Enviar e-mail de preparação ao vendedor atribuído (inclua link do CRM, perfil do LinkedIn, atividade recente)
4. Criar a tarefa pré-reunião

### 3. Negócio fechado → stack de onboarding

**Gatilho:** a etapa do negócio no CRM muda para "Closed Won"
**Ações:**
1. Criar o registro do cliente na ferramenta de CS (Vitally, Gainsight, ChurnZero)
2. Adicionar ao template de projeto de onboarding
3. Enviar e-mail de boas-vindas pela ferramenta de e-mail
4. Criar canal no Slack: #customer-[nome-da-empresa]
5. Notificar o time de CS no Slack

### 4. Lead scoring → sincronização entre ferramentas

**Gatilho:** o lead score do CRM ultrapassa o limiar de MQL
**Ações:**
1. Atualizar o status na plataforma de automação de marketing
2. Adicionar à audiência de retargeting (Facebook, Google Ads)
3. Disparar a sequência de outreach dos SDRs
4. Registrar o evento na ferramenta de analytics (Mixpanel, Amplitude)

### 5. Quebra de SLA → alerta multicanal

**Gatilho:** tarefa do CRM em atraso (tarefa de follow-up de MQL)
**Ações:**
1. Enviar DM no Slack ao vendedor
2. Enviar e-mail ao vendedor
3. Se estiver 2+ horas atrasada, enviar DM no Slack ao gerente
4. Se estiver 4+ horas atrasada, reatribuir no CRM (via webhook de volta ao CRM), apenas sob uma regra de reatribuição acordada; caso contrário, escalar ao gerente

### 6. Resumo semanal do pipeline

**Gatilho:** agenda, toda segunda-feira às 8h
**Ações:**
1. Consultar o CRM para o resumo do pipeline (valor total, novos negócios, negócios parados, fechamentos esperados)
2. Formatar como resumo
3. Postar no Slack #sales-team
4. Enviar o resumo por e-mail à liderança de vendas
