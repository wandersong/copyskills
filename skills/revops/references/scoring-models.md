# Modelos de lead scoring

Templates detalhados de scoring, modelos de exemplo por tipo de negócio e orientação de calibração.

## Template de scoring explícito (fit)

### Atributos da empresa

| Atributo | Critério | Pontos |
|----------|----------|--------|
| **Porte da empresa** | 1-10 funcionários | +5 |
| | 11-50 funcionários | +10 |
| | 51-200 funcionários | +15 |
| | 201-1000 funcionários | +20 |
| | 1000+ funcionários | +15 (a menos que o foco seja enterprise, então +25) |
| **Setor** | Setor-alvo principal | +20 |
| | Setor-alvo secundário | +10 |
| | Setor fora do alvo | 0 |
| **Receita** | Abaixo de US$ 1 mi | +5 |
| | US$ 1 mi a US$ 10 mi | +10 |
| | US$ 10 mi a US$ 100 mi | +15 |
| | US$ 100 mi+ | +20 |
| **Geografia** | Mercado principal | +10 |
| | Mercado secundário | +5 |
| | Mercado fora do alvo | 0 |

### Atributos do contato

| Atributo | Critério | Pontos |
|----------|----------|--------|
| **Cargo** | C-level (CEO, CTO, CMO) | +25 |
| | Nível VP | +20 |
| | Nível diretor | +15 |
| | Nível gerente | +10 |
| | Contribuidor individual | +5 |
| **Departamento** | Departamento principal de compra | +15 |
| | Departamento adjacente | +5 |
| | Departamento sem relação | 0 |
| **Senioridade** | Decisor | +20 |
| | Influenciador | +10 |
| | Usuário final | +5 |

### Atributos de tecnologia

| Atributo | Critério | Pontos |
|----------|----------|--------|
| **Stack de tecnologia** | Usa ferramenta complementar | +15 |
| | Usa concorrente | +10 (eles entendem a categoria) |
| | Usa a ferramenta que você substitui | +20 |
| **Maturidade tecnológica** | Stack moderna (nuvem, SaaS first) | +10 |
| | Stack legada | +5 |

---

## Template de scoring implícito (engajamento)

### Sinais de alta intenção

| Sinal | Pontos | Decaimento |
|-------|--------|------------|
| **Pedido de demo** | +30 | Nenhum |
| **Visita à página de preços** | +20 | -5 por semana |
| **Cadastro em teste grátis** | +25 | Nenhum |
| **Formulário de contato com vendas** | +30 | Nenhum |
| **Página de case (2+)** | +15 | -5 a cada 2 semanas |
| **Visita à página de comparação** | +15 | -5 por semana |
| **Calculadora de ROI usada** | +20 | -5 a cada 2 semanas |

### Sinais de média intenção

| Sinal | Pontos | Decaimento |
|-------|--------|------------|
| **Inscrição em webinar** | +10 | -5 por mês |
| **Presença em webinar** | +15 | -5 por mês |
| **Download de whitepaper** | +10 | -5 por mês |
| **Visita ao blog (3+ em uma semana)** | +10 | -5 a cada 2 semanas |
| **Clique em e-mail** | +5 por clique | -2 por mês |
| **Abertura de e-mail (3+)** | +5 | -2 por mês |
| **Engajamento em redes sociais** | +5 | -2 por mês |

### Sinais de baixa intenção

| Sinal | Pontos | Decaimento |
|-------|--------|------------|
| **Visita isolada ao blog** | +2 | -2 por mês |
| **Abertura de newsletter** | +2 | -1 por mês |
| **Abertura isolada de e-mail** | +1 | -1 por mês |
| **Visitou só a homepage** | +1 | -1 por semana |

### Sinais de uso do produto (PLG)

| Sinal | Pontos | Decaimento |
|-------|--------|------------|
| **Criou conta** | +15 | Nenhum |
| **Concluiu o onboarding** | +20 | Nenhum |
| **Usou funcionalidade central (3+ vezes)** | +25 | -5 por mês inativo |
| **Convidou um membro do time** | +25 | Nenhum |
| **Atingiu o limite de uso** | +20 | -10 por mês |
| **Exportou dados** | +10 | -5 por mês |
| **Conectou uma integração** | +15 | Nenhum |
| **Ativo diariamente por 5+ dias** | +20 | -10 a cada 2 semanas inativo |

---

## Sinais de scoring negativo

| Sinal | Pontos | Observações |
|-------|--------|-------------|
| **Domínio de e-mail de concorrente** | -50 | Sinalizar automaticamente para revisão |
| **E-mail de estudante (.edu)** | -30 | Pode ainda ser válido em alguns casos |
| **E-mail pessoal (gmail, yahoo)** | -10 | Menos relevante para B2B; ajuste para SMB |
| **Descadastro de e-mails** | -20 | Reduz o score de engajamento |
| **Bounce (hard)** | -50 | Remover do scoring |
| **Reclamação de spam** | -100 | Remover de todas as sequências |
| **Cargo: estudante/estagiário** | -25 | Baixa autoridade de compra |
| **Cargo: consultor** | -10 | Pode estar avaliando para um cliente |
| **Nenhuma visita ao site em 90 dias** | -15 | Decaimento do score |
| **Telefone inválido** | -10 | Sinal de qualidade de dados |
| **Visitou só a página de carreiras** | -30 | Provavelmente busca emprego |

---

## Modelos de scoring de exemplo

### Modelo 1: SaaS PLG (ACV de US$ 500 a US$ 5 mil)

**Peso: 30% fit / 70% engajamento (favoreça muito o uso do produto)**

**Critérios de fit:**
- Porte da empresa 10-500: +15
- Setor-alvo: +10
- Cargo de gerente+: +10
- Usa ferramenta complementar: +10

**Critérios de engajamento:**
- Criou conta gratuita: +15
- Concluiu o onboarding: +20
- Usou funcionalidade central 3+ vezes: +25
- Convidou membro do time: +25
- Atingiu o limite de uso: +20
- Visita à página de preços: +15

**Negativos:**
- E-mail pessoal: -10
- Sem login em 14 dias: -15
- Domínio de concorrente: -50

**Limiar de MQL: 60 pontos**
**Recalibração: mensal** (ciclo de feedback rápido com alto volume)

---

### Modelo 2: Enterprise sales-led (ACV de US$ 50 mil+)

**Peso: 60% fit / 40% engajamento (o fit é crítico nesse ACV)**

**Critérios de fit:**
- Porte da empresa 500+: +20
- Receita de US$ 50 mi+: +15
- Setor-alvo: +15
- Cargo de VP+: +20
- Decisor confirmado: +15
- Usa concorrente: +10

**Critérios de engajamento:**
- Pedido de demo: +30
- Vários stakeholders engajados: +20
- Participou de webinar executivo: +15
- Baixou guia de ROI: +10
- Visitou a página de preços 2+ vezes: +15

**Negativos:**
- Empresa pequena demais (<100): -30
- Apenas contribuidor individual: -15
- Domínio de concorrente: -50

**Limiar de MQL: 75 pontos**
**Recalibração: trimestral** (ciclos de vendas mais longos, amostra menor)

---

### Modelo 3: Mid-market híbrido (ACV de US$ 5 mil a US$ 25 mil)

**Peso: 50% fit / 50% engajamento (abordagem equilibrada)**

**Critérios de fit:**
- Porte da empresa 50-1000: +15
- Setor-alvo: +10
- Cargo de gerente a VP: +15
- Geografia-alvo: +10
- Usa ferramenta complementar: +10

**Critérios de engajamento:**
- Pedido de demo ou cadastro em trial: +25
- Visita à página de preços: +15
- Download de case: +10
- Presença em webinar: +10
- Engajamento com e-mail (3+ cliques): +10
- Visitas ao blog (5+ páginas): +10

**Negativos:**
- E-mail pessoal: -10
- Sem engajamento em 30 dias: -10
- Domínio de concorrente: -50
- Cargo de estudante/estagiário: -25

**Limiar de MQL: 65 pontos**
**Recalibração: trimestral**

---

## Calibração do limiar

### Definindo o limiar inicial

1. **Defina primeiro a decisão e o resultado.** Por exemplo, pontue um lead elegível na sua primeira revisão de qualificação e preveja uma vitória nos próximos 90 dias. Use um horizonte adequado ao seu ciclo de vendas. Selecione a coorte completa de leads elegíveis, incluindo os que nunca foram promovidos a MQL; mantenha os resultados de ganho e perda e deixe os leads não resolvidos à parte até que sua janela de observação amadureça.
2. **Reconstrua as características como estavam no momento da decisão.** Use apenas atributos e eventos disponíveis naquele momento, incluindo o instante em que o CRM efetivamente os recebeu. Valores atuais do CRM e a atividade ao longo da vida do lead não são fotos históricas. Exclua mudanças de estágio posteriores, status de fechamento, onboarding e convites a colegas de time quando ocorreram depois do corte do scoring. Eventos de produto anteriores ao corte continuam sendo sinais PLG válidos. Se faltar histórico, colete snapshots de forma prospectiva e classifique a avaliação retrospectiva como incompleta.
3. **Divida antes de ajustar.** Use coortes anteriores para desenvolver os pesos e escolher um limiar, e reserve uma coorte posterior, totalmente observada, como holdout intocado. Os rótulos de resultado do desenvolvimento devem ter amadurecido e estar disponíveis antes da primeira decisão de qualificação do holdout; exclua ou adie coortes cujas janelas de resultado atravessem esse corte de treinamento. Evite que contatos/negócios relacionados da mesma conta vazem entre as partições. Congele as regras de características, os pesos e o limiar antes de avaliar o holdout; nunca os ajuste com base nos resultados dele. Veja a [orientação sobre data leakage](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage) e a [validação ordenada no tempo](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html).
4. **Escolha o limiar usando custos e capacidade de vendas.** Nos dados de desenvolvimento, compare precisão (vitórias entre os leads sinalizados), recall (vitórias sinalizadas entre todas as vitórias), falsos positivos, vitórias perdidas e carga de trabalho com a regra de roteamento atual. Capturar 80% das vitórias, por si só, não estabelece um limiar útil: não diz nada sobre quantos não ganhadores vendas precisa trabalhar.
5. **Avalie a regra congelada no holdout.** Reporte as datas da coorte, o corte e o horizonte do resultado, as contagens de elegíveis e resolvidos, precisão/recall, contagens de falsos positivos/negativos e o custo de revisão esperado ou a contribuição sob premissas rotuladas. Compare a mesma população com a regra existente. Coortes pequenas ou incompletas são inconclusivas; um score retrospectivo não é prova de receita incremental. Faça um piloto com monitoramento e rollback antes de promover amplamente.

**Exemplo de vazamento (ilustrativo):** um lead tem 20 pontos na qualificação e depois ganha 20 pelo onboarding e 25 por convidar um colega após se tornar cliente. Pontuar o registro de hoje dá 65 e parece superar um limiar de 60 pontos. O score histórico na qualificação era 20; os 45 pontos posteriores não podem ser usados para afirmar que a regra teria identificado aquela vitória.

[A documentação de scoring do HubSpot](https://knowledge.hubspot.com/scoring/understand-the-lead-scoring-tool) descreve a pontuação de propriedades e eventos atuais do registro com filtros de período. Essas capacidades do produto, por si sós, não reconstroem o que se sabia numa decisão de qualificação passada.

### Cadência de calibração

| Tipo de negócio | Frequência de recalibração | Por quê |
|-----------------|----------------------------|---------|
| PLG / alto volume | Mensal | Ciclo de feedback rápido, muitos dados |
| Mid-market | Trimestral | Ciclo de duração moderada |
| Enterprise | Trimestral a semestral | Ciclos longos, amostra pequena |

### Passos de calibração

1. **Reconstrua a coorte elegível com snapshots do momento da decisão** e resultados maduros, incluindo leads abaixo do limiar; dados só de MQL não conseguem medir vitórias perdidas entre os leads excluídos.
2. **Compare o modelo congelado com os resultados reais e com a linha de base de roteamento atual** na mesma população. Reporte precisão, recall, falsos positivos/negativos e carga de trabalho de vendas, com os tamanhos de amostra.
3. **Proponha mudanças de peso e de limiar apenas com dados de desenvolvimento.** Separe a deriva de mercado de histórico ausente, definições alteradas e rótulos de resultado atrasados.
4. **Valide o candidato em um novo holdout posterior** antes de promover. Um holdout usado para escolher uma mudança passa a ser dado de desenvolvimento; guarde outra coorte intocada para a próxima decisão.
5. **Versione o modelo e preserve o registro da decisão:** regras de corte de características, datas da coorte, pesos, limiar, resultados, responsável e rollback. Comunique as mudanças a vendas e monitore o piloto.

### Sinais de alerta de que seu modelo precisa de recalibração

- A taxa de aceitação de MQL para SQL cai abaixo de 30%
- Vendas rejeita consistentemente os MQLs como "não está pronto"
- Leads com score alto não convertem; leads com score baixo, sim
- O volume de MQLs dispara sem a receita correspondente
- Mudanças de produto/mercado desde a última calibração
