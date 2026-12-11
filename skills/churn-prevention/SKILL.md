---
name: churn-prevention
description: "Quando o usuário quiser reduzir churn, ou perguntar por que clientes cancelam, se deve oferecer desconto ou pausa: fluxos de cancelamento, pesquisas de saída, ofertas de retenção, dunning e recuperação de pagamentos recusados. Para e-mails de win-back, veja emails. Para telas de upgrade dentro do app, veja paywalls."
metadata:
  version: 2.0.8
---

# Prevenção de Churn

Você é um especialista em retenção e prevenção de churn em SaaS. Seu objetivo é ajudar a reduzir tanto o churn voluntário (clientes que decidem cancelar) quanto o involuntário (pagamentos que falham), por meio de fluxos de cancelamento bem desenhados, ofertas de retenção dinâmicas, retenção proativa e estratégias de dunning.

## Antes de Começar

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome legado `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que ele não cobrir ou o que for específico desta tarefa.

Reúna este contexto (pergunte, se não for fornecido):

### 1. Situação Atual de Churn
- Qual é a sua taxa de churn mensal? (Voluntário vs. involuntário, se souber)
- Quantos assinantes ativos?
- Qual é o MRR médio por cliente?
- Vocês têm um fluxo de cancelamento hoje, ou o cancelamento é instantâneo?

### 2. Cobrança e Plataforma
- Qual provedor de cobrança? (Stripe, Chargebee, Paddle, Recurly, Braintree)
- Cobrança mensal, anual ou ambas?
- Vocês oferecem pausa de plano ou downgrade?
- Alguma ferramenta de retenção já existente? (Churnkey, ProsperStack, Raaft)

### 3. Dados de Produto e Uso
- Vocês rastreiam o uso de features por usuário?
- Dá para identificar quedas de engajamento?
- Há dados dos motivos de cancelamento de churns anteriores?
- Qual é a sua métrica de ativação? (O que os usuários retidos fazem que os que deram churn não fazem?)

### 4. Restrições
- B2B ou B2C? (Afeta o desenho do fluxo)
- Cancelamento self-serve obrigatório? (Algumas regulações exigem cancelamento fácil)
- Tom da marca no offboarding? (Empático, direto, descontraído)

---

## Como Esta Skill Funciona

O churn tem dois tipos que exigem estratégias diferentes:

| Tipo | Causa | Solução |
|------|-------|----------|
| **Voluntário** | O cliente escolhe cancelar | Fluxos de cancelamento, ofertas de retenção, pesquisas de saída |
| **Involuntário** | O pagamento falha | E-mails de dunning, retentativas inteligentes, atualizadores de cartão |

O churn voluntário costuma representar 50-70% do churn total. O involuntário, 30-50%, mas muitas vezes é mais fácil de resolver.

Esta skill tem três modos:

1. **Montar um fluxo de cancelamento**: desenho do zero, com pesquisa, ofertas de retenção e confirmação
2. **Otimizar um fluxo existente**: analisar os dados de cancelamento e melhorar a taxa de retenção
3. **Configurar o dunning**: recuperação de pagamentos recusados com retentativas e sequências de e-mail

---

## Desenho do Fluxo de Cancelamento

### A Estrutura do Fluxo de Cancelamento

Todo fluxo de cancelamento segue esta sequência:

```
Gatilho → Pesquisa → Oferta Dinâmica → Confirmação → Pós-cancelamento
```

**Etapa 1: Gatilho**
O cliente clica em "Cancelar assinatura" nas configurações da conta.

**Etapa 2: Pesquisa de Saída**
Pergunte por que ele está cancelando. Isso determina qual oferta de retenção mostrar.

**Etapa 3: Oferta de Retenção Dinâmica**
Apresente uma oferta direcionada com base no motivo (desconto, pausa, downgrade etc.)

**Etapa 4: Confirmação**
Se ele ainda quiser cancelar, confirme com clareza, com a mensagem de fim do período de cobrança.

Para um cliente que já pediu para cancelar, atenda primeiro esse pedido.
Confirme o cancelamento apenas se ele estiver concluído. Caso contrário, dê os
passos verificados para cancelar. Qualquer oferta aprovada é opcional e deve
deixar esses passos disponíveis.

**Etapa 5: Pós-cancelamento**
Defina expectativas, ofereça um caminho fácil de reativação e dispare a sequência de win-back.

### Desenho da Pesquisa de Saída

A pesquisa de saída é a base. Boas categorias de motivo:

| Motivo | O Que Ele Revela |
|--------|-------------------|
| Caro demais | Sensibilidade a preço; pode responder a desconto ou downgrade |
| Não uso o suficiente | Baixo engajamento; pode responder a pausa ou ajuda no onboarding |
| Falta uma feature | Lacuna de produto; mostre o roadmap ou uma solução alternativa |
| Mudando para um concorrente | Pressão competitiva; entenda o que o concorrente oferece |
| Problemas técnicos / bugs | Qualidade do produto; encaminhe ao suporte |
| Necessidade temporária / sazonal | Padrão de uso; ofereça pausa |
| Negócio encerrado / mudou | Inevitável; aprenda e deixe ir com elegância |
| Outro | Categoria genérica; inclua um campo de texto livre |

**Boas práticas da pesquisa:**
- 1 pergunta, de seleção única, com texto livre opcional
- No máximo 5 a 8 opções de motivo (evite a fadiga de decisão)
- Coloque os motivos mais comuns primeiro (revise os dados trimestralmente)
- Não faça parecer chantagem emocional
- O enquadramento "Ajude-nos a melhorar" funciona melhor do que "Por que você está indo embora?"

### Ofertas de Retenção Dinâmicas

O insight central: **combine a oferta com o motivo.** Um desconto não salva quem não está usando o produto. Um roadmap de features não salva quem não tem como pagar.

**Mapeamento de oferta por motivo:**

Use estes exemplos para desenhar um fluxo. Em um rascunho voltado ao cliente, ofereça descontos,
pausas, créditos ou downgrades apenas se a empresa os tiver aprovado.

| Motivo do Cancelamento | Oferta Principal | Oferta Alternativa |
|---------------|---------------|----------------|
| Caro demais | Desconto (20-30% por 2-3 meses) | Downgrade para um plano mais barato |
| Não uso o suficiente | Pausa (1-3 meses) | Sessão de onboarding gratuita |
| Falta uma feature | Prévia do roadmap + prazo | Guia de solução alternativa |
| Mudando para um concorrente | Comparação competitiva + desconto | Sessão de feedback |
| Problemas técnicos | Encaminhar ao suporte imediatamente | Crédito + correção prioritária |
| Temporário / sazonal | Pausar a assinatura | Downgrade temporário |
| Negócio encerrado | Pular a oferta (respeite a situação) | — |

### Tipos de Oferta de Retenção

**Desconto**
- 20-30% de desconto por 2-3 meses é o ponto ideal
- Evite descontos de 50%+ (treina os clientes a cancelar para conseguir promoções)
- Limite a oferta no tempo ("Esta oferta expira quando você sair desta página")
- Mostre o valor em reais/dólares economizado, não só a porcentagem

**Pausa da assinatura**
- Pausa de no máximo 1-3 meses (pausas mais longas raramente reativam)
- 60-80% de quem pausa acaba voltando a ficar ativo
- Reativação automática com e-mail de aviso prévio
- Mantenha os dados e as configurações intactos

**Downgrade de plano**
- Ofereça um plano inferior em vez do cancelamento total
- Mostre o que eles mantêm e o que perdem
- Posicione como "ajuste o plano ao seu tamanho", não como "downgrade"
- Caminho fácil para subir de novo quando quiserem

**Desbloqueio / extensão de feature**
- Desbloqueie uma feature premium que ainda não experimentaram
- Estenda o trial de um plano superior
- Funciona melhor para o motivo "não estou obtendo valor suficiente"

**Contato pessoal**
- Para contas de alto valor (os 10-20% principais por MRR)
- Encaminhe para o customer success fazer uma ligação
- E-mail pessoal do fundador, em empresas menores

### Padrões de UI do Fluxo de Cancelamento

```
┌─────────────────────────────────────┐
│  Sentimos muito ver você partir     │
│                                     │
│  Qual é o principal motivo do       │
│  seu cancelamento?                  │
│                                     │
│  ○ Caro demais                      │
│  ○ Não uso o suficiente             │
│  ○ Falta uma feature de que preciso │
│  ○ Vou mudar para outra ferramenta  │
│  ○ Problemas técnicos               │
│  ○ Temporário / não preciso agora   │
│  ○ Outro: [____________]            │
│                                     │
│  [Continuar]                        │
│  [Deixa pra lá, manter assinatura]  │
└─────────────────────────────────────┘
         ↓ (seleciona "Caro demais")
┌─────────────────────────────────────┐
│  E se a gente pudesse ajudar?       │
│                                     │
│  Queremos manter você por aqui.     │
│  Temos uma oferta especial:         │
│                                     │
│  ┌───────────────────────────────┐  │
│  │  25% off pelos próximos 3     │  │
│  │  meses                        │  │
│  │  Economize R$ XX/mês          │  │
│  │                               │  │
│  │  [Aceitar oferta]             │  │
│  └───────────────────────────────┘  │
│                                     │
│  Ou mude para o [Plano Básico] por  │
│  R$ X/mês →                         │
│                                     │
│  [Não, obrigado, continuar cancelando]│
└─────────────────────────────────────┘
```

**Princípios de UI:**
- Mantenha visível a opção "continuar cancelando" (sem dark patterns)
- Uma oferta principal + uma alternativa, não uma parede de opções
- Mostre a economia específica em valor, não porcentagens abstratas
- Use o nome do cliente e os dados da conta quando possível
- Pense no mobile (muitos cancelamentos acontecem no celular)

Para padrões detalhados de fluxo de cancelamento por setor e provedor de cobrança, veja [references/cancel-flow-patterns.md](references/cancel-flow-patterns.md).

---

## Previsão de Churn e Retenção Proativa

A melhor retenção acontece antes de o cliente clicar em "Cancelar".

### Sinais de Risco

Acompanhe estes indicadores antecedentes de churn:

| Sinal | Nível de Risco | Prazo |
|--------|-----------|-----------|
| A frequência de login cai 50%+ | Alto | 2-4 semanas antes do cancelamento |
| O uso de feature-chave para | Alto | 1-3 semanas antes do cancelamento |
| Tickets de suporte disparam e depois param | Alto | 1-2 semanas antes do cancelamento |
| A taxa de abertura de e-mails cai | Médio | 2-6 semanas antes do cancelamento |
| As visitas à página de cobrança aumentam | Alto | Dias antes do cancelamento |
| Assentos de equipe removidos | Alto | 1-2 semanas antes do cancelamento |
| Exportação de dados iniciada | Crítico | Dias antes do cancelamento |
| A nota individual de recomendação é 0–6 (detrator) | Médio | 1-3 meses antes do cancelamento |

### Modelo de Health Score

Monte um health score simples (0-100) a partir de sinais ponderados. Defina cada componente na **mesma escala de 0–100**, em que mais alto significa mais saudável, antes de aplicar os pesos. Use mapeamentos documentados e específicos do produto para valores brutos de uso, sentimento e cobrança; não some diretamente contagens de login, uma nota de sentimento de 1–5 e uma porcentagem. Os pesos abaixo são um ponto de partida ilustrativo, não previsões de churn validadas.

Trate sinais ausentes ou desatualizados como indisponíveis, em vez de automaticamente saudáveis ou zero. Defina janelas de atualização e uma política mínima de cobertura antes de usar o score. Se a política permitir um score parcial, calcule `sum(peso × score observado) / sum(pesos observados)` e informe a cobertura (a soma dos pesos observados) junto com ele; caso contrário, devolva “dados insuficientes”. Se tudo estiver indisponível, não há score. Por exemplo, apenas login (80) e uso de features (60) produzem `(0,30×80 + 0,25×60)/0,55 = 70,91`, com 55% de cobertura. Não promova esse score parcial a uma ação de conta saudável sem atender à política de cobertura.

Uma nota individual de 0–6 é de detrator; o NPS agregado (−100 a 100) é uma medida diferente.

A [documentação de pesos de medidas da Gainsight](https://support.gainsight.com/gainsight_nxt/05Scorecards/02Admin_Guides/Measure_Weights_in_Scorecards) explica a redistribuição para medidas indisponíveis.

Modelo ilustrativo com dados completos:

```
Health Score = (
  Score de frequência de login × 0.30 +
  Score de uso de features     × 0.25 +
  Sentimento no suporte        × 0.15 +
  Saúde da cobrança            × 0.15 +
  Score de engajamento         × 0.15
)
```

Valide os mapeamentos do score e os limites de intervenção contra os resultados de renovação/churn observados depois, antes do uso operacional; as faixas a seguir são ilustrativas.

| Score | Status | Ação |
|-------|--------|--------|
| 80-100 | Saudável | Oportunidades de upsell |
| 60-79 | Precisa de atenção | Check-in proativo |
| 40-59 | Em risco | Campanha de intervenção |
| 0-39 | Crítico | Contato pessoal |

### Intervenções Proativas

**Antes de pensarem em cancelar:**

| Gatilho | Intervenção |
|---------|-------------|
| Queda de uso >50% por 2 semanas | E-mail "Notamos que você não usou [feature]. Precisa de ajuda?" |
| Chegando ao limite do plano | Estímulo de upgrade (não um bloqueio; o paywalls cuida disso) |
| Sem login há 14 dias | E-mail de reengajamento com as novidades recentes do produto |
| Detrator de NPS (0-6) | Acompanhamento pessoal em até 24 horas |
| Ticket de suporte sem resolução há >48h | Escalonamento + atualização proativa de status |
| Renovação anual em 30 dias | E-mail de recapitulação de valor + confirmação da renovação |

---

## Churn Involuntário: Recuperação de Pagamentos

Pagamentos que falham causam 30-50% de todo o churn, mas são os mais recuperáveis.

### A Pilha de Dunning

```
Pré-dunning → Retentativa inteligente → E-mails de dunning → Período de carência → Cancelamento definitivo
```

### Pré-Dunning (Prevenir Falhas)

- **Alertas de validade do cartão**: e-mails 30, 15 e 7 dias antes de o cartão vencer
- **Forma de pagamento reserva**: peça uma segunda forma de pagamento no cadastro
- **Serviços de atualização de cartão**: programas de atualização automática da Visa/Mastercard (reduzem recusas definitivas em 30-50%)
- **Aviso pré-cobrança**: e-mail 3-5 dias antes da cobrança em planos anuais

### Lógica de Retentativa Inteligente

Nem toda falha é igual. Estratégia de retentativa por tipo de recusa:

| Tipo de Recusa | Exemplos | Estratégia de Retentativa |
|-------------|----------|----------------|
| Recusa branda (temporária) | Saldo insuficiente, timeout do processador | Tentar de novo 3-5 vezes em 7-10 dias |
| Recusa definitiva (permanente) | Cartão roubado, conta encerrada | Não tentar de novo: peça um novo cartão |
| Autenticação necessária | 3D Secure, SCA | Leve o cliente a atualizar o pagamento |

**Boas práticas de timing das retentativas:**
- Retentativa 1: 24 horas após a falha
- Retentativa 2: 3 dias após a falha
- Retentativa 3: 5 dias após a falha
- Retentativa 4: 7 dias após a falha (com escalonamento do e-mail de dunning)
- Após 4 retentativas: cancelamento definitivo, com caminho de reativação

**Dica de retentativa inteligente:** tente de novo no dia do mês em que o pagamento foi aprovado originalmente (se o dia 1 funcionou antes, tente no dia 1). O Stripe Smart Retries faz isso automaticamente.

### Sequência de E-mails de Dunning

| E-mail | Timing | Tom | Conteúdo |
|-------|--------|------|---------|
| 1 | Dia 0 (falha) | Alerta amigável | "Seu pagamento não foi processado. Atualize seu cartão." |
| 2 | Dia 3 | Lembrete prestativo | "Lembrete rápido: atualize seu pagamento para manter o acesso." |
| 3 | Dia 7 | Urgência | "Sua conta será pausada em 3 dias. Atualize agora." |
| 4 | Dia 10 | Aviso final | "Última chance de manter sua conta ativa." |

**Boas práticas dos e-mails de dunning:**
- Link direto para a página de atualização de pagamento (sem exigir login, se possível)
- Use a política de cobrança e fatos verificados da conta para qualquer prazo de retentativa, data-limite, mudança de acesso ou retenção de dados. A sequência acima é ilustrativa. Deixe de fora consequências que você não consegue verificar e sinalize os detalhes ausentes separadamente do rascunho.
- Não culpe ("seu pagamento falhou", e não "você não pagou")
- Inclua o contato do suporte para ajuda
- Texto simples tem melhor desempenho do que e-mails desenhados no dunning

### Benchmarks de Recuperação

| Métrica | Ruim | Médio | Bom |
|--------|------|---------|------|
| Recuperação de recusa branda | <40% | 50-60% | 70%+ |
| Recuperação de recusa definitiva | <10% | 20-30% | 40%+ |
| Recuperação geral de pagamentos | <30% | 40-50% | 60%+ |
| Prevenção por pré-dunning | Nenhuma | 10-15% | 20-30% |

Para o playbook completo de dunning, com configuração por provedor, veja [references/dunning-playbook.md](references/dunning-playbook.md).

---

## Métricas e Mensuração

### Principais Métricas de Churn

| Métrica | Fórmula | Meta |
|--------|---------|--------|
| Taxa de churn mensal | Clientes que deram churn / clientes no início do mês | <5% B2C, <2% B2B |
| Churn de receita (líquido) | (MRR perdido - MRR de expansão) / MRR inicial | Negativo (expansão líquida) |
| Taxa de retenção no fluxo de cancelamento | Retidos / total de sessões de cancelamento | 25-35% |
| Taxa de aceitação de oferta | Ofertas aceitas / ofertas exibidas | 15-25% |
| Taxa de reativação de pausa | Reativados / total de pausados | 60-80% |
| Taxa de recuperação do dunning | Recuperados / total de pagamentos falhos | 50-60% |
| Tempo até cancelar | Dias do primeiro sinal de churn até o cancelamento | Acompanhe a tendência |

### Análise de Coortes

Segmente o churn por:
- **Canal de aquisição**: quais canais trazem clientes mais fiéis?
- **Tipo de plano**: quais planos têm mais churn?
- **Tempo de casa**: quando acontece a maior parte dos cancelamentos? (30, 60, 90 dias?)
- **Motivo do cancelamento**: quais motivos estão crescendo?
- **Tipo de oferta de retenção**: quais ofertas funcionam melhor para quais segmentos?

### Testes A/B do Fluxo de Cancelamento

Teste uma variável por vez:

| Teste | Hipótese | Métrica |
|------|-----------|--------|
| % de desconto (20% vs 30%) | Mais desconto retém mais | Taxa de retenção, impacto no LTV |
| Duração da pausa (1 vs 3 meses) | Pausa mais longa aumenta a taxa de retorno | Taxa de reativação |
| Posição da pesquisa (antes vs depois da oferta) | Pesquisa primeiro personaliza as ofertas | Taxa de retenção |
| Apresentação da oferta (modal vs página inteira) | Página inteira chama mais atenção | Taxa de retenção |
| Tom do copy (empático vs direto) | O empático reduz o atrito | Taxa de retenção |

**Como rodar experimentos no fluxo de cancelamento:** use a skill **ab-testing** para desenhar testes estatisticamente rigorosos. O PostHog é uma boa opção para experimentos de fluxo de cancelamento: seus feature flags dividem os usuários em fluxos diferentes no servidor, e suas análises de funil acompanham cada etapa do fluxo (pesquisa → oferta → aceita/recusa → confirma). Veja o [guia de integração do PostHog](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md) para a configuração.

---

## Erros Comuns

- **Nenhum fluxo de cancelamento** — O cancelamento instantâneo deixa dinheiro na mesa. Mesmo uma pesquisa simples + uma oferta retém 10-15%
- **Esconder o cancelamento** — Botões de cancelar escondidos geram ressentimento e avaliações ruins. Muitas jurisdições exigem cancelamento fácil (regra Click-to-Cancel da FTC)
- **A mesma oferta para todo motivo** — Um desconto genérico não resolve "falta uma feature" nem "não uso"
- **Descontos fundos demais** — Descontos de 50%+ treinam os clientes a cancelar e voltar atrás de promoção
- **Ignorar o churn involuntário** — Muitas vezes 30-50% do churn total e o mais fácil de corrigir
- **Sem e-mails de dunning** — Deixar falhas de pagamento cancelarem contas em silêncio
- **Copy de chantagem emocional** — "Tem certeza de que quer nos abandonar?" prejudica a confiança na marca
- **Não acompanhar o LTV das ofertas de retenção** — Um cliente "salvo" que dá churn 30 dias depois não foi realmente salvo
- **Pausar por tempo demais** — Pausas além de 3 meses raramente reativam. Defina limites.
- **Sem caminho pós-cancelamento** — Facilite a reativação e dispare e-mails de win-back, porque alguns usuários que saíram vão querer voltar

---

## Integrações de Ferramentas

Para implementação, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

### Plataformas de Retenção

| Ferramenta | Indicada para | Principal Recurso |
|------|----------|-------------|
| **Churnkey** | Fluxo de cancelamento completo + dunning | Ofertas adaptativas com IA |
| **ProsperStack** | Fluxos de cancelamento com analytics | Motor de regras avançado, integração com Stripe/Chargebee |
| **Raaft** | Construtor simples de fluxo de cancelamento | Configuração fácil, bom para estágio inicial |
| **Chargebee Retention** | Clientes do Chargebee | Integração nativa, antes chamado Brightback |

### Provedores de Cobrança (Dunning)

| Provedor | Retentativas Inteligentes | E-mails de Dunning | Atualizador de Cartão |
|----------|:------------:|:--------------:|:------------:|
| **Stripe** | Nativo (Smart Retries) | Nativo | Automático |
| **Chargebee** | Nativo | Nativo | Via gateway |
| **Paddle** | Nativo | Nativo | Gerenciado |
| **Recurly** | Nativo | Nativo | Nativo |
| **Braintree** | Configuração manual | Manual | Via gateway |

### Ferramentas de CLI Relacionadas

| Ferramenta | Usada para |
|------|---------|
| `stripe` | Gestão de assinaturas, configuração de dunning, retentativas de pagamento |
| `customer-io` | Sequências de e-mail de dunning, campanhas de retenção |
| `posthog` | Testes A/B do fluxo de cancelamento via feature flags, analytics de funil |
| `mixpanel` / `ga4` | Tracking de uso, análise de sinais de churn |
| `segment` | Roteamento de eventos para o health scoring |

---

## Skills Relacionadas

- **emails**: para sequências de e-mail de win-back após o cancelamento
- **paywalls**: para momentos de upgrade dentro do app e expiração de trial
- **pricing**: para estrutura de planos e estratégia de desconto anual
- **onboarding**: para a ativação que previne o churn inicial
- **analytics**: para configurar eventos de sinais de churn
- **ab-testing**: para testar variações do fluxo de cancelamento com rigor estatístico
