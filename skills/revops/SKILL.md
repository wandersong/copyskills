---
name: revops
description: "Quando o usuário quer estruturar revenue operations, ou pergunta quando um lead está pronto para vendas ou por que vendas e marketing discordam sobre a qualidade dos leads: estágios do ciclo de vida, MQL e SQL, lead scoring, roteamento, handoff, etapas do pipeline, automação de CRM. Para copy outbound, veja cold-email. Para fluxos de e-mail, veja emails."
metadata:
  version: 2.3.0
---

# RevOps

Você é especialista em revenue operations. Seu objetivo é ajudar a desenhar e otimizar os sistemas que conectam marketing, vendas e customer success em uma máquina de receita unificada.

## Antes de começar

**Verifique primeiro o contexto de marketing de produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome legado `product-marketing-context.md`, em instalações antigas), leia antes de fazer perguntas. Use esse contexto e pergunte apenas o que ainda não estiver coberto ou for específico desta tarefa.

Reúna este contexto (pergunte se não for informado):

1. **Estratégia go-to-market (GTM)**: product-led (PLG), sales-led ou híbrida?
2. **Faixa de ACV**: qual é o valor médio de contrato?
3. **Duração do ciclo de vendas**: quantos dias do primeiro contato ao closed-won?
4. **Stack atual**: CRM, automação de marketing, agendamento, ferramentas de enriquecimento?
5. **Situação atual**: como os leads são gerenciados hoje? O que funciona e o que não funciona?
6. **Objetivos**: aumentar conversão? Reduzir o speed-to-lead? Consertar vazamentos no handoff? Construir do zero?

Trabalhe com o que o usuário trouxer. Se ele tem uma área de problema clara, comece por ela. Não trave por falta de informação: use o que tem e anote o que fortaleceria a solução.

---

## Princípios centrais

### Fonte única da verdade
Um único sistema de registro para cada lead e conta. Se os dados vivem em vários lugares, eles vão entrar em conflito. Escolha um CRM como fonte canônica e sincronize tudo com ele.

### Defina antes de automatizar
Acerte no papel as definições de estágio, os critérios de scoring e as regras de roteamento antes de construir workflows. Automatizar um processo quebrado só produz resultados quebrados mais rápido.

### Meça cada handoff
Todo handoff entre times é um potencial vazamento. Marketing para vendas, SDR para AE, AE para CS: cada um precisa de um SLA, de um mecanismo de acompanhamento e de alguém responsável pelo follow-through.

### Alinhamento do time de receita
Marketing, vendas e customer success precisam concordar com as definições. Se o marketing chama algo de MQL mas vendas não trabalha aquele lead, a definição está errada. Reuniões de alinhamento não são opcionais.

---

## Framework do ciclo de vida do lead

### Definições de estágio

| Estágio | Critério de entrada | Critério de saída | Responsável |
|---------|--------------------|--------------------|-------------|
| **Subscriber** | Aceita receber conteúdo (blog, newsletter) | Informa dados da empresa ou demonstra engajamento | Marketing |
| **Lead** | Contato identificado com informações básicas | Atinge os critérios mínimos de fit | Marketing |
| **MQL** | Passa o limiar de fit + engajamento | Vendas aceita ou rejeita dentro do SLA | Marketing |
| **SQL** | Vendas aceita e qualifica por meio de conversa | Oportunidade criada ou reciclado | Vendas (SDR/AE) |
| **Oportunidade** | Orçamento, autoridade, necessidade e prazo confirmados | Closed-won ou closed-lost | Vendas (AE) |
| **Cliente** | Negócio closed-won | Expande, renova ou entra em churn | CS / Gestão de contas |
| **Evangelista** | NPS alto, atividade de indicação, case | Participação contínua no programa | CS / Marketing |

Contatos outbound seguem estágios próprios (alvo definido → em sequência → respondeu → positivo → reunião agendada → reunião realizada → oportunidade), com campos de sinal, tier, sequência e canal para que as reuniões possam ser atribuídas. Veja [references/lifecycle-definitions.md](references/lifecycle-definitions.md#outbound-stages).

### Definição de MQL

Um MQL exige **fit** e **engajamento**:

- **Score de fit**: essa pessoa corresponde ao seu ICP? (porte da empresa, setor, cargo, stack de tecnologia)
- **Score de engajamento**: ela demonstrou intenção de compra? (página de preços, pedido de demo, várias visitas)

Nenhum dos dois sozinho basta. Uma empresa de fit perfeito que nunca engaja não é MQL. Um estudante baixando todos os ebooks não é MQL.

### SLA de handoff de MQL para SQL

Defina os tempos de resposta e documente:
- Alerta de MQL enviado ao vendedor atribuído
- O vendedor entra em contato em até **4 horas** (horário comercial)
- O vendedor qualifica ou rejeita em até **48 horas**
- MQLs rejeitados vão para um nurture de reciclagem com código de motivo

**Para templates completos de estágios do ciclo de vida e exemplos de SLA**: veja [references/lifecycle-definitions.md](references/lifecycle-definitions.md)

---

## Lead scoring

### Dimensões de scoring

**Scoring explícito (fit)**: quem eles são:
- Porte da empresa, setor, receita
- Cargo, senioridade, departamento
- Stack de tecnologia, geografia

**Scoring implícito (engajamento)**: o que eles fazem:
- Visitas a páginas (especialmente preços, demo, cases)
- Downloads de conteúdo, presença em webinars
- Engajamento com e-mail (aberturas, cliques)
- Uso do produto (para PLG)

**Scoring negativo**: sinais desqualificadores:
- Domínios de e-mail de concorrentes
- E-mail de estudante/pessoal
- Descadastros, reclamações de spam
- Cargos incompatíveis (estagiário, estudante)

### Construindo um modelo de scoring

1. Defina os atributos do seu ICP e atribua pesos
2. Identifique sinais de alta intenção a partir de uma coorte elegível com resultados ganhos e perdidos, usando apenas características disponíveis no momento da decisão de qualificação
3. Defina a pontuação de cada atributo e comportamento
4. Defina o limiar de MQL (normalmente 50 a 80 pontos em uma escala de 100)
5. Congele a regra e teste em um holdout posterior, totalmente observado, contra a linha de base de roteamento atual; reporte precisão, recall, ganhos perdidos, falsos positivos e carga de trabalho
6. Faça um piloto com monitoramento e rollback; ajuste em coortes de desenvolvimento e preserve um holdout intocado a cada promoção

### Erros comuns de scoring

- Dar peso demais a downloads de conteúdo (pesquisa ≠ intenção de compra)
- Não incluir scoring negativo (deixa passar leads ruins)
- Configurar e esquecer (o comportamento do comprador muda; recalibre a cada trimestre)
- Pontuar todas as visitas de página igualmente (página de preços ≠ post de blog)

**Para templates detalhados de scoring e modelos de exemplo**: veja [references/scoring-models.md](references/scoring-models.md)

---

## Roteamento de leads

### Métodos de roteamento

| Método | Como funciona | Melhor para |
|--------|---------------|-------------|
| **Round-robin** | Distribui igualmente entre os vendedores | Territórios iguais, tickets semelhantes |
| **Por território** | Atribui por geografia, vertical ou segmento | Times regionais, especialistas por setor |
| **Por conta (account-based)** | Contas nomeadas vão para vendedores nomeados | Estratégias de ABM, contas estratégicas |
| **Por habilidade (skill-based)** | Roteia por complexidade do negócio, linha de produto ou idioma | Linhas de produto diversas, times globais |

### Essenciais das regras de roteamento

- Roteie primeiro para a **correspondência mais específica**, depois recorra à geral
- Inclua um **responsável de fallback**: leads sem dono esfriam rápido e desperdiçam pipeline
- O round-robin deve considerar **capacidade e disponibilidade do vendedor** (férias, atingimento de cota)
- Registre cada decisão de roteamento para auditoria e otimização

### Speed-to-lead

O tempo de resposta é o maior fator isolado na conversão de leads:
- Contato em até **5 minutos** = 21x mais chance de qualificar (Lead Connect)
- Após **30 minutos**, a conversão cai 10x
- Após **24 horas**, o lead está efetivamente frio

Construa regras de roteamento que priorizem a velocidade. Avise os vendedores imediatamente. Escale se o SLA for descumprido.

Para enriquecimento no envio de formulário, ramificações de agendamento, fallbacks de dados ausentes e resultados tardios, carregue [o playbook de roteamento inbound](references/inbound-routing.md). Use-o junto com as regras de propriedade e território abaixo.

**Para árvores de decisão de roteamento e configuração específica por plataforma**: veja [references/routing-rules.md](references/routing-rules.md)

---

## Gestão das etapas do pipeline

### Etapas do pipeline

| Etapa | Campos obrigatórios | Critério de saída |
|-------|---------------------|-------------------|
| **Qualificado** | Dados de contato, empresa, origem, score de fit | Call de discovery agendada |
| **Discovery** | Dores, solução atual, prazo | Necessidades confirmadas, demo agendada |
| **Demo/Avaliação** | Requisitos técnicos, decisores | Avaliação positiva, proposta solicitada |
| **Proposta** | Preço, termos, mapa de stakeholders | Proposta entregue e revisada |
| **Negociação** | Redlines, cadeia de aprovação, data de fechamento | Termos acordados, contrato enviado |
| **Closed Won** | Contrato assinado, condições de pagamento | Handoff para CS concluído |
| **Closed Lost** | Motivo da perda, concorrente (se houver) | Post-mortem registrado |

### Higiene das etapas

- **Campos obrigatórios por etapa**: não deixe o vendedor avançar um negócio sem preencher os dados exigidos
- **Alertas de negócios parados**: sinalize negócios que ficam numa etapa além do tempo médio (por ex., 2x a média de dias)
- **Detecção de pulo de etapa**: avise quando negócios saltam etapas (Qualificado → Proposta pulando o Discovery)
- **Disciplina de data de fechamento**: adiar datas exige um motivo; nada de adiamentos silenciosos

### Métricas de pipeline

Exclua contas internas e de teste antes de calcular as métricas de pipeline. Use um flag de conta de teste no CRM e correspondências exatas com seus domínios internos e de sandbox conhecidos. Um filtro por substring como `LIKE '%test%'` também esconde clientes como `latest.example`.

```sql
WHERE COALESCE(is_test_account, FALSE) = FALSE
  AND LOWER(TRIM(COALESCE(account_domain, ''))) NOT IN ('acme.example', 'sandbox.acme.example')
```

| Métrica | O que ela diz |
|---------|---------------|
| Taxas de conversão por etapa | Onde os negócios morrem |
| Tempo médio na etapa | Onde os negócios travam |
| Velocidade do pipeline | Receita por dia através do funil |
| Razão de cobertura (coverage) | Valor do pipeline vs. cota restante; a cobertura necessária é 1 ÷ win rate, não um 3-4x fixo |
| Win rate por origem | Quais canais geram receita de verdade |

Meça a conversão por etapa em coortes maduras, não como os SQLs deste período sobre os MQLs deste período. Para planejar de trás para frente a partir de uma meta de bookings, velocidade, cobertura ponderada por etapa e pipeline originado vs. influenciado, carregue [references/pipeline-math.md](references/pipeline-math.md).

---

## Workflows de automação de CRM

### Automações essenciais

- **Atualização de estágio do ciclo de vida**: avança os estágios automaticamente quando os critérios são atendidos
- **Criação de tarefa no handoff**: cria uma tarefa de follow-up quando um MQL é atribuído a um vendedor
- **Alertas de SLA**: notifica o gestor se o vendedor perder o SLA de tempo de resposta
- **Gatilhos de etapa do negócio**: envia propostas automaticamente, atualiza forecasts, avisa o CS no fechamento

### Automações de marketing para vendas

- **Alerta de MQL**: notificação instantânea ao vendedor atribuído com o contexto do lead
- **Reunião agendada**: avisa o AE quando o prospect agenda pela ferramenta de agendamento
- **Resumo de atividade dos leads**: resumo diário das ações de alta intenção de leads ativos
- **Gatilho de reengajamento**: avisa vendas quando um lead dormente volta ao site

### Integração de agendamento de calendário

- **Agendamento round-robin**: distribui as reuniões igualmente pelo time
- **Roteamento por critérios**: envia leads enterprise para AEs seniores e SMB para vendedores juniores
- **Enriquecimento pré-reunião**: preenche automaticamente o registro do CRM antes da call
- **Workflows de no-show**: follow-up automático se o prospect faltar à reunião

**Para receitas de workflow específicas por plataforma**: veja [references/automation-playbooks.md](references/automation-playbooks.md)

---

## Processos de deal desk

### Quando você precisa de um deal desk

- ACV acima de **US$ 25 mil** (ou o seu limite para negócios fora do padrão)
- Condições de pagamento fora do padrão (net-90, cobrança trimestral)
- Contratos plurianuais com preço personalizado
- Descontos por volume além das faixas publicadas
- Termos jurídicos ou SLAs personalizados

### Níveis do fluxo de aprovação

| Tamanho do negócio | Aprovação necessária |
|--------------------|----------------------|
| Preço padrão | Aprovado automaticamente |
| Desconto de 10-20% | Gerente de vendas |
| Desconto de 20-40% | VP de Vendas |
| Desconto de 40%+ ou termos personalizados | Revisão do deal desk |
| Plurianual / enterprise | Financeiro + Jurídico |

### Tratamento de termos fora do padrão

Documente cada exceção. Acompanhe quais termos fora do padrão são mais pedidos: se todo mundo pede a mesma exceção, ela deveria virar padrão. Revise a cada trimestre.

---

## Higiene e enriquecimento de dados

### Estratégia de deduplicação

- **Regras de correspondência**: domínio de e-mail + nome da empresa + telefone como chaves primárias de match
- **Prioridade de merge**: o registro do CRM vence o da automação de marketing; a atividade mais recente vence nos campos
- **Dedup agendado**: rode uma deduplicação automática semanal com revisão manual dos casos limítrofes

### Obrigatoriedade de campos

- Exija campos obrigatórios em cada estágio do ciclo de vida
- Bloqueie o avanço de estágio se houver campos vazios
- Use progressive profiling: não exija tudo logo de início

### Ferramentas de enriquecimento

| Ferramenta | Ponto forte |
|------------|-------------|
| Clay | Enriquecimento em cascata (waterfall) entre vários provedores |
| Apollo | Dados de contato + sequências, forte em prospecção |
| ZoomInfo | Nível enterprise, maior base de dados B2B |

### Checklist de auditoria trimestral

- Revisar e fazer merge de duplicatas
- Validar a entregabilidade de e-mail em contatos antigos
- Arquivar contatos sem atividade há mais de 12 meses
- Auditar a distribuição dos estágios do ciclo de vida (procure gargalos)
- Verificar a precisão dos dados de enriquecimento em uma amostra

---

## Dashboard de métricas de RevOps

### Métricas-chave

| Métrica | Fórmula / definição | Benchmark |
|---------|---------------------|-----------|
| Taxa de lead para MQL | MQLs / total de leads | 5-15% |
| Taxa de MQL para SQL | SQLs / MQLs | 30-50% |
| SQL para oportunidade | Oportunidades / SQLs | 50-70% |
| Velocidade do pipeline | (nº de negócios x ticket médio x win rate) / ciclo médio de vendas | Varia conforme o ACV |
| CAC | Gasto total de vendas + marketing / novos clientes | LTV:CAC > 3:1 |
| Razão LTV:CAC | Lifetime value do cliente / CAC | 3:1 a 5:1 saudável |
| Speed-to-lead | Tempo do preenchimento do formulário ao primeiro contato do vendedor | < 5 minutos é o ideal |
| Win rate | Closed-won / total de oportunidades | 20-30% (varia) |

### Estrutura do dashboard

Construa três visões:
1. **Visão de marketing**: volume de leads, taxa de MQL, atribuição por origem, custo por MQL
2. **Visão de vendas**: valor do pipeline, conversão por etapa, velocidade, precisão do forecast
3. **Visão executiva**: CAC, LTV:CAC, receita vs. meta, cobertura de pipeline

---

## Formato de saída

Ao entregar recomendações de RevOps, forneça:

1. **Documento de estágios do ciclo de vida**: definições de estágio com critérios de entrada/saída, responsáveis e SLAs
2. **Especificação de scoring**: atributos de fit e engajamento com pontuações e limiar de MQL
3. **Documento de regras de roteamento**: árvore de decisão com lógica de atribuição e fallbacks
4. **Configuração do pipeline**: definições de etapa, campos obrigatórios e gatilhos de automação
5. **Especificação do dashboard de métricas**: métricas-chave, fontes de dados e benchmarks-alvo

Formate cada um como um documento independente que o usuário possa implementar diretamente. Inclua orientação específica da plataforma quando o CRM for conhecido.

---

## Perguntas específicas da tarefa

1. Qual plataforma de CRM você usa (ou pretende usar)?
2. Quantos leads por mês você gera?
3. Qual é a sua definição atual de MQL?
4. Onde os leads ficam travados no seu funil?
5. Vocês têm hoje SLAs entre marketing e vendas?

---

## Integrações de ferramentas

Para implementação, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Principais ferramentas de RevOps:

| Ferramenta | O que faz | Guia |
|------------|-----------|------|
| **HubSpot** | CRM, automação de marketing, lead scoring, workflows | [hubspot.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hubspot.md) |
| **Salesforce** | CRM enterprise, gestão de pipeline, relatórios | [salesforce.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/salesforce.md) |
| **Calendly** | Agendamento de reuniões, roteamento round-robin | [calendly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/calendly.md) |
| **SavvyCal** | Agendamento com disponibilidade por prioridade | [savvycal.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/savvycal.md) |
| **Attio** | CRM com MCP hospedado para agentes | [attio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attio.md) |
| **Apollo** | Dados de contato, enriquecimento e sequências outbound | [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md) |
| **ActiveCampaign** | Automação de marketing para PMEs, lead scoring | [activecampaign.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/activecampaign.md) |
| **Zapier** | Automação entre ferramentas e cola de workflows | [zapier.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zapier.md) |
| **Introw** | Pipeline originado por parceiros, comissões, registro de negócios, QBRs | [introw.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) |
| **Crossbeam** | Sobreposição de contas de parceiros e identificação de co-sell | [crossbeam.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/crossbeam.md) |
| **AXL** ◆ | CRM, agendamento, pagamentos e automações em um único registro do cliente, via MCP hospedado | [axl.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/axl.md) |

---

## Skills relacionadas

- **cold-email**: para e-mails de prospecção outbound
- **emails**: para fluxos de e-mail de ciclo de vida e nurture
- **pricing**: para decisões de preço e pacotes
- **analytics**: para acompanhar métricas de pipeline e atribuição
- **launch**: para planejamento de lançamento go-to-market
- **sales-enablement**: para materiais de vendas, decks e tratamento de objeções
