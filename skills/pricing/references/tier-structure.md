# Estrutura de Planos e Empacotamento

## Conteúdo
- Quantos Planos?
- Framework Bom-Melhor-Ótimo
- Estratégias de Diferenciação de Planos
- Exemplo de Estrutura de Planos
- Empacotamento por Persona (Identificando Personas de Preço, Empacotamento Baseado em Persona)
- Freemium vs. Teste Gratuito (Quando Usar Freemium, Quando Usar Teste Gratuito, Abordagens Híbridas)
- Preços Enterprise (Quando Adicionar Preço Personalizado, Elementos do Plano Enterprise, Estratégias de Preço Enterprise)

## Quantos Planos?

**2 planos:** escolha simples e clara
- Funciona para: divisão clara entre PMEs e Enterprise
- Risco: pode deixar dinheiro na mesa

**3 planos:** padrão do mercado
- Plano Bom = porta de entrada
- Plano Melhor = recomendado (ancorado no Ótimo)
- Plano Ótimo = clientes de alto valor

**4+ planos:** mais granularidade
- Funciona para: ampla variedade de tamanhos de cliente
- Risco: paralisia de decisão, complexidade

---

## Framework Bom-Melhor-Ótimo

**Plano Bom (Entrada):**
- Propósito: remover barreiras de entrada
- Inclui: features essenciais, uso limitado
- Preço: baixo, acessível
- Alvo: times pequenos, quem quer testar antes de comprar

**Plano Melhor (Recomendado):**
- Propósito: onde a maioria dos clientes aterrissa
- Inclui: todas as features, limites razoáveis
- Preço: o seu preço "âncora"
- Alvo: times em crescimento, usuários sérios

**Plano Ótimo (Premium):**
- Propósito: capturar clientes de alto valor
- Inclui: tudo, features avançadas, limites mais altos
- Preço: premium (muitas vezes 2 a 3x o "Melhor")
- Alvo: times maiores, power users, empresas

---

## Estratégias de Diferenciação de Planos

**Bloqueio de features:**
- Features básicas em todos os planos
- Features avançadas nos planos mais altos
- Funciona quando as features têm diferenças claras de valor

**Limites de uso:**
- Mesmas features, limites diferentes
- Mais usuários, armazenamento e chamadas de API nos planos mais altos
- Funciona quando o valor escala com o uso

**Nível de suporte:**
- Suporte por e-mail → suporte prioritário → sucesso do cliente dedicado
- Funciona para produtos com complexidade de implantação

**Acesso e personalização:**
- Acesso à API, SSO, marca personalizada
- Funciona para diferenciar o enterprise

---

## Exemplo de Estrutura de Planos

```
┌────────────────┬─────────────────┬─────────────────┬─────────────────┐
│                │ Starter         │ Pro             │ Business        │
│                │ $29/mês         │ $79/mês         │ $199/mês        │
├────────────────┼─────────────────┼─────────────────┼─────────────────┤
│ Usuários       │ Até 5           │ Até 20          │ Ilimitados      │
│ Projetos       │ 10              │ Ilimitados      │ Ilimitados      │
│ Armazenamento  │ 5 GB            │ 50 GB           │ 500 GB          │
│ Integrações    │ 3               │ 10              │ Ilimitadas      │
│ Analytics      │ Básico          │ Avançado        │ Personalizado   │
│ Suporte        │ E-mail          │ Prioritário     │ Dedicado        │
│ Acesso à API   │ ✗               │ ✓               │ ✓               │
│ SSO            │ ✗               │ ✗               │ ✓               │
│ Logs de auditoria │ ✗            │ ✗               │ ✓               │
└────────────────┴─────────────────┴─────────────────┴─────────────────┘
```

---

## Empacotamento por Persona

### Identificando Personas de Preço

Clientes diferentes têm diferentes:
- Disposição a pagar
- Necessidades de features
- Processos de compra
- Percepção de valor

**Segmente por:**
- Porte da empresa (solopreneur → PME → enterprise)
- Caso de uso (marketing vs. vendas vs. suporte)
- Sofisticação (iniciante → power user)
- Setor (normas de orçamento diferentes)

### Empacotamento Baseado em Persona

**Passo 1: defina as personas**

| Persona | Porte | Necessidades | Disposição a pagar | Exemplo |
|---------|------|-------|-----|---------|
| Freelancer | 1 pessoa | Features básicas | Baixa | $19/mês |
| Time Pequeno | 2-10 | Colaboração | Média | $49/mês |
| Empresa em Crescimento | 10-50 | Escala, integrações | Mais alta | $149/mês |
| Enterprise | 50+ | Segurança, suporte | Alta | Personalizado |

**Passo 2: mapeie as features para as personas**

| Feature | Freelancer | Time Pequeno | Em Crescimento | Enterprise |
|---------|------------|------------|---------|------------|
| Features essenciais | ✓ | ✓ | ✓ | ✓ |
| Colaboração | — | ✓ | ✓ | ✓ |
| Integrações | — | Limitadas | Completas | Completas |
| Acesso à API | — | — | ✓ | ✓ |
| SSO/SAML | — | — | — | ✓ |
| Logs de auditoria | — | — | — | ✓ |
| Contrato personalizado | — | — | — | ✓ |

**Passo 3: precifique pelo valor para cada persona**
- Pesquise a disposição a pagar de cada segmento
- Defina preços que capturem valor sem bloquear a adoção
- Considere landing pages específicas por segmento

---

## Freemium vs. Teste Gratuito

### Quando Usar Freemium

**O freemium funciona quando:**
- O produto tem efeitos virais/de rede
- Usuários gratuitos geram valor (conteúdo, dados, indicações)
- Mercado grande, em que a % de conversão gera volume
- Baixo custo marginal para atender usuários gratuitos
- Há limites claros de features/uso como gatilho de upgrade

**Riscos do freemium:**
- Usuários gratuitos podem nunca converter
- Desvaloriza a percepção do produto
- Custos de suporte para quem não paga
- Mais difícil aumentar os preços depois

### Quando Usar Teste Gratuito

**O teste gratuito funciona quando:**
- O produto precisa de tempo para demonstrar valor
- É exigido investimento em onboarding/configuração
- B2B com comitês de compra
- Pontos de preço mais altos
- O produto é "pegajoso" depois de configurado

**Boas práticas de trial:**
- 7 a 14 dias para produtos simples
- 14 a 30 dias para produtos complexos
- Acesso total (sem limitar features)
- Contagem regressiva e lembretes claros
- Trade-off entre cartão de crédito opcional vs. obrigatório

**Cartão de crédito logo de cara:**
- Maior conversão de trial para pago (40 a 50% vs. 15 a 25%)
- Menor volume de trials
- Leads mais bem qualificados

### Abordagens Híbridas

**Freemium + Trial:**
- Plano gratuito com features limitadas
- Trial das features premium
- Exemplo: Zoom (40 min grátis, trial do Pro)

**Trial reverso (reverse trial):**
- Comece com acesso total
- Depois do trial, faça o downgrade para o plano gratuito
- Exemplo: o usuário vê o valor premium e convive com as limitações até estar pronto

---

## Preços Enterprise

### Quando Adicionar Preço Personalizado

Adicione "Fale com Vendas" quando:
- O tamanho dos negócios passa de $10k+ de ARR
- Os clientes precisam de contratos personalizados
- É necessária implantação/onboarding
- Há requisitos de segurança/compliance
- Há processos de procurement envolvidos

### Elementos do Plano Enterprise

**O mínimo esperado (table stakes):**
- SSO/SAML
- Logs de auditoria
- Controles de administração
- SLA de uptime
- Certificações de segurança

**Agregadores de valor:**
- Suporte/sucesso do cliente dedicado
- Onboarding personalizado
- Sessões de treinamento
- Integrações personalizadas
- Voz prioritária no roadmap

### Estratégias de Preço Enterprise

**Por assento em escala:**
- Descontos por volume para times grandes
- Exemplo: $15/usuário (padrão) → $10/usuário (100+)

**Taxa de plataforma + uso:**
- Taxa-base pelo acesso
- Baseado em uso acima de determinados limites
- Exemplo: $500/mês de base + $0,01 por chamada de API

**Contratos baseados em valor:**
- Preço atrelado à receita/resultados do cliente
- Exemplo: % das transações, divisão de receita
