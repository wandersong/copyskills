# Regras de roteamento de leads

Árvores de decisão, configurações específicas por plataforma, roteamento por território, roteamento ABM e benchmarks de speed-to-lead.

## Árvore de decisão de roteamento

Use este template para mapear sua lógica de roteamento:

```
Novo lead chega
│
├─ É uma conta nomeada/alvo?
│  ├─ SIM → Rotear para o responsável pela conta
│  └─ NÃO ↓
│
├─ O ACV provável é > US$ 50 mil? (com base em porte da empresa + setor)
│  ├─ SIM → Rotear para o time de AEs enterprise
│  └─ NÃO ↓
│
├─ É um signup PLG com uso em equipe?
│  ├─ SIM → Rotear para o especialista de vendas PLG
│  └─ NÃO ↓
│
├─ O lead corresponde a um território?
│  ├─ SIM → Rotear para o responsável pelo território
│  └─ NÃO ↓
│
└─ Padrão: round-robin entre os vendedores disponíveis
   └─ Se nenhum vendedor estiver disponível: atribuir à fila do time com SLA de 1 hora
```

Personalize essa árvore para o seu negócio. O princípio-chave: **roteie primeiro para a correspondência mais específica e recorra à geral depois.**

---

## Configuração de round-robin

### Regras básicas de round-robin

1. Distribua os leads igualmente entre os vendedores elegíveis
2. Pule vendedores de férias, no limite de capacidade ou com pipeline cheio
3. Pondere pelo atingimento de cota (vendedores abaixo da cota têm leve prioridade)
4. Zere a contagem de distribuição semanal ou mensalmente
5. Registre cada atribuição para auditoria

### Configuração de round-robin no HubSpot

**Usando a ferramenta de rotação do HubSpot:**
- Vá em Automation → Workflows
- Gatilho: a propriedade do contato "Lifecycle Stage" é igual a "MQL"
- Ação: rotacionar o responsável pelo contato entre os usuários selecionados
- Opções: distribuição uniforme, pular responsáveis indisponíveis
- Adicione um delay + criação de tarefa depois da atribuição

**Rotação customizada com workflows:**
1. Crie uma propriedade customizada "Rotation Counter" (número)
2. Gatilho do workflow: novo MQL criado
3. Ramifique pelo valor do contador de rotação (0, 1, 2... para cada vendedor)
4. Defina o responsável pelo contato como o vendedor correspondente
5. Incremente o contador (zere no máximo)
6. Crie uma tarefa de follow-up com prazo de SLA

### Configuração de round-robin no Salesforce

**Usando Lead Assignment Rules:**
1. Setup → Feature Settings → Marketing → Lead Assignment Rules
2. Crie as entradas de regra em ordem de prioridade (mais específica primeiro)
3. Para round-robin: use a regra de atribuição + lógica customizada

**Usando Flow para roteamento avançado:**
1. Crie um Record-Triggered Flow na criação do Lead
2. Get Records: consulte um objeto customizado "Rep Queue" para achar o próximo vendedor disponível
3. Elemento Decision: verifique disponibilidade, capacidade e território do vendedor
4. Update Records: atribua o responsável pelo lead
5. Create Task: tarefa de follow-up com SLA
6. Atualize o "Rep Queue" para registrar a última atribuição

---

## Roteamento por território

### Por geografia

| Território | Regiões | Time atribuído |
|------------|---------|----------------|
| Oeste | CA, WA, OR, NV, AZ, UT, CO, HI | Time Oeste |
| Centro | TX, IL, MN, MO, OH, MI, WI, IN | Time Centro |
| Leste | NY, MA, PA, NJ, CT, VA, FL, GA | Time Leste |
| Internacional | Tudo fora dos EUA | Time internacional |

### Por porte da empresa

| Segmento | Porte da empresa | Time |
|----------|------------------|------|
| SMB | 1-50 funcionários | Inside sales |
| Mid-market | 51-500 funcionários | AEs mid-market |
| Enterprise | 501-5000 funcionários | AEs enterprise |
| Estratégico | 5000+ funcionários | Time de contas estratégicas |

### Por setor

| Vertical | Setores | Especialista |
|----------|---------|--------------|
| Tecnologia | SaaS, serviços de TI, hardware | Vendedor da vertical de tecnologia |
| Financeiro | Bancos, seguros, fintech | Vendedor da vertical financeira |
| Saúde | Hospitais, farmacêuticas, healthtech | Vendedor da vertical de saúde |
| Geral | Todos os outros | Pool geral (round-robin) |

### Modelo híbrido de território

Combine várias dimensões para mais precisão:

```
Lead chega
├─ Porte da empresa > 1000?
│  ├─ SIM → Time enterprise
│  │  └─ Sub-rotear por geografia
│  └─ NÃO ↓
├─ Setor = Saúde ou Financeiro?
│  ├─ SIM → Especialista da vertical
│  └─ NÃO ↓
└─ Round-robin no pool geral
   └─ Ponderado pela preferência de geografia
```

---

## Roteamento de conta nomeada / ABM

### Configuração

1. **Defina a lista de contas-alvo** (normalmente 50 a 500 contas)
2. **Atribua responsáveis pelas contas** no CRM (1 vendedor por conta)
3. **Lógica de correspondência:** qualquer lead do domínio de uma conta-alvo é roteado ao responsável pela conta
4. **Regras de correspondência:**
   - Correspondência de domínio de e-mail (primária)
   - Correspondência aproximada (fuzzy) do nome da empresa (secundária, exige revisão manual)
   - Resolução de IP para empresa (terciária, para visitantes anônimos)

### Regras de roteamento ABM

| Tier | Tipo de conta | Roteamento | SLA de resposta |
|------|---------------|------------|-----------------|
| Tier 1 | Top 20 contas estratégicas | Responsável nomeado, alerta instantâneo | 1 hora |
| Tier 2 | Top 100 contas-alvo | Responsável nomeado, alerta padrão | 4 horas |
| Tier 3 | Correspondência de setor / porte alvo | Território ou round-robin | No mesmo dia útil |

### Tratamento de vários contatos

Quando vários contatos da mesma conta engajam:
- Roteie todos os contatos para o **mesmo responsável pela conta**
- Avise o responsável quando novos contatos entrarem
- Acompanhe o score de engajamento no nível da conta (soma de todos os contatos)
- Dispare um alerta de "comitê de compra" quando 3+ contatos de uma conta engajarem

---

## Dados de speed-to-lead

### Impacto do tempo de resposta na conversão

| Tempo de resposta | Taxa relativa de qualificação | Observações |
|-------------------|-------------------------------|-------------|
| Menos de 5 minutos | **21x** mais chance de qualificar | Padrão-ouro |
| 5-10 minutos | 10x mais chance | Ainda forte |
| 10-30 minutos | 4x mais chance | Aceitável para a maioria |
| 30 min - 1 hora | 2x mais chance | Abaixo da boa prática |
| 1-24 horas | Linha de base | Média do setor |
| 24+ horas | 60% abaixo da linha de base | O lead está efetivamente frio |

Fonte: Lead Connect, InsideSales.com

### Implementando o speed-to-lead

1. **Notificação instantânea**: push + e-mail ao vendedor na criação do MQL
2. **Tarefa automática com timer**: crie uma tarefa com contagem regressiva de SLA de 5 minutos
3. **Cadeia de escalonamento:**
   - 5 min: o vendedor original é alertado
   - 15 min: o vendedor reserva é alertado
   - 30 min: o gerente é alertado
   - 1 hora: o lead é reatribuído ao próximo vendedor disponível
4. **Meça e reporte**: acompanhe os tempos de resposta reais semanalmente; reconheça quem responde rápido

### Automação de speed-to-lead

**Gatilho:** novo MQL criado
**Ações:**
1. Atribuir a um vendedor pelas regras de roteamento (instantâneo)
2. Enviar push + e-mail ao vendedor
3. Criar tarefa: "Contact [Nome do lead] — 5 min SLA"
4. Iniciar o timer de SLA
5. Se nenhuma atividade for registrada em 15 min, alertar o vendedor reserva
6. Se nenhuma atividade em 30 min, alertar o gerente
7. Se nenhuma atividade em 60 min, reatribuir via round-robin

### Medindo o speed-to-lead

Acompanhe estas métricas semanalmente:
- **Tempo médio até o primeiro contato** (da criação do MQL à primeira ligação/e-mail)
- **Tempo mediano até o primeiro contato** (menos distorcido por outliers)
- **% de leads contatados dentro do SLA** (meta: 90%+)
- **Taxa de contato por horário do dia** (identifique lacunas de cobertura)
- **Taxa de conversão por tempo de resposta** (prove o ROI da velocidade)
