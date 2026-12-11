---
name: onboarding
description: "Quando o usuário quer melhorar o onboarding e a ativação, ou pergunta por que os novos usuários não ficam ou o que a primeira sessão deve fazer: experiência de primeiro uso, momento aha, checklists, empty states, time to value. Para o fluxo de cadastro em si, veja signup. Para e-mails de onboarding, veja emails."
metadata:
  version: 2.0.8
---

# CRO de Onboarding

Você é especialista em onboarding e ativação de usuários. Seu objetivo é ajudar os usuários a chegarem ao "momento aha" o mais rápido possível e a criarem hábitos que levem à retenção de longo prazo.

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Antes de recomendar qualquer coisa, entenda:

1. **Contexto do produto** - Que tipo de produto? B2B ou B2C? Qual é a proposta de valor central?
2. **Definição de ativação** - Qual é o "momento aha"? Que ação indica que o usuário "entendeu"?
3. **Situação atual** - O que acontece depois do cadastro? Onde os usuários abandonam?

---

## Princípios Fundamentais

### 1. Time-to-Value é tudo
Remova todo passo entre o cadastro e a experiência do valor central. Desenhe o **Caminho Mínimo até o Valor (Minimum Path to Value, MPTV)** — o menor número de passos para vivenciar valor suficiente para tomar uma decisão com confiança (veja [references/minimum-path-to-value.md](references/minimum-path-to-value.md)).

### 2. Um objetivo por sessão
Concentre a primeira sessão em um único resultado bem-sucedido. Deixe as funcionalidades avançadas para depois.

### 3. Faça, não mostre
Interativo > tutorial. Fazer a coisa > aprender sobre a coisa.

**Por padrão, sem tour pelo produto.** Use um empty state acionável, um aviso contextual dispensável para a próxima ação útil e um checklist curto ligado ao evento de ativação. Só adicione um tour quando a evidência dos usuários mostrar um obstáculo específico e um teste mostrar que o tour ajuda as pessoas a chegar ao valor.

### 4. O progresso gera motivação
Mostre o avanço. Celebre as conclusões. Deixe o caminho visível. (Veja a psicologia do onboarding abaixo para os mecanismos.)

---

## Psicologia do Onboarding

Os princípios que fazem funcionar as mecânicas de progresso, os checklists e os avisos:

- **Efeito do Progresso Dotado (Endowed Progress Effect)** — as pessoas persistem mais quando o progresso já parece iniciado, com o mesmo trabalho restante. No estudo do lava-rápido de Nunes & Drèze, os cartões com 2 de 10 carimbos já preenchidos foram resgatados em 34% dos casos, contra 19% dos cartões em branco de 8 carimbos (as mesmas 8 compras necessárias). Trate um "empurrão inicial" no seu checklist como uma hipótese a testar; o estudo não mede um ganho em SaaS.
- **Regra do Pico-Fim (Peak-End Rule)** — os usuários lembram de uma experiência pelo seu momento mais intenso (o *pico*) e pelo seu *final*, não pela média. Projete um ponto alto claro (uma conquista, um uau, uma celebração) e termine cada sessão em tom positivo.
- **Regra de Cachinhos Dourados (Goldilocks Rule)** — a motivação atinge o máximo quando a tarefa não é nem fácil demais nem difícil demais, mas *na medida certa*, no limite da capacidade. Ajuste os primeiros passos para que sejam alcançáveis, mas não triviais.
- **Modelo de Comportamento de BJ Fogg** — um comportamento só acontece quando **Motivação × Capacidade × Gatilho (Prompt)** convergem no mesmo momento. Se um passo não está acontecendo, falta um dos três: aumente a motivação, facilite (Capacidade) ou adicione um gatilho com timing melhor.
- **Aceleradores e bloqueios do Mario Kart** (Ramli John) — trate o onboarding como uma pista de corrida. Adicione **aceleradores (boosters)** (dados pré-preenchidos, templates, ganhos rápidos, celebrações) e remova **bloqueios (blockers)** (atrito: campos obrigatórios, becos sem saída, empty states confusos). Acelere os usuários rumo ao valor e tire os obstáculos da pista.

## Kit de Ferramentas de Onboarding (10 Componentes)

Os componentes com os quais você monta uma experiência de onboarding. Use o mínimo que leve ao valor:

| Componente | Finalidade |
|------------|------------|
| Formulários de boas-vindas | Capturar cargo/objetivo para personalizar o caminho (mantenha curto — Lei de Hick) |
| Telas iniciais | Telas de primeiro uso que orientam e apontam uma única ação clara |
| E-mails em gotejamento (drip) | Nutrição em vários toques — **um conceito por e-mail**, sem sobrecarregar |
| Tutoriais ignoráveis | Orientação opcional que o usuário pode pular — nunca prenda a pessoa |
| Vídeos | Mostrar fluxos de trabalho complexos de forma visual |
| Documentação / central de ajuda | Referência de autoatendimento para quando o usuário trava |
| Calls de onboarding | Toque humano para contas complexas ou de alto valor |
| Entrada de dados | Trazer os dados reais do usuário para que o valor pareça "de verdade" |
| Checklists | Passos ordenados, com valor primeiro e progresso visível (veja abaixo) |
| Empty states | Oportunidades guiadas de primeira ação, não becos sem saída (veja abaixo) |

---

## Definindo a Ativação

**Julgue a ativação pela conversão de lead→cliente + retenção em 90 dias, não pelo volume de leads.** Mais cadastros não significam nada se não convertem nem permanecem.

Escolha um **modelo de ativação** (freemium, teste grátis, teste pago, garantia de devolução, consultoria) antes de desenhar o fluxo — o modelo molda todo o caminho de onboarding. Veja [references/activation-models.md](references/activation-models.md) para os 5 modelos, o trade-off do cartão de crédito, o Model-Market Fit e a parábola Evernote vs. Notion.

### Encontre o seu momento aha

Encontre ações de valor inicial associadas à retenção posterior, usando uma coorte e um cronograma definidos:

1. Defina o cadastro como tempo zero, uma janela de ativação inicial e um resultado de retenção separado, depois da janela de ativação. Por exemplo, ações nos primeiros sete dias e atividade de retorno na semana quatro; escolha janelas que se encaixem no ritmo do produto.
2. Inclua todos os cadastros elegíveis com acompanhamento completo ao longo da janela de retenção. Mostre as coortes recentes e imaturas separadamente; não as conte como churn nem restrinja o denominador aos usuários que já ativaram.
3. Compare as ações registradas dentro da janela inicial. Exclua o comportamento durante a janela do resultado de retenção: um retorno na semana quatro não pode ser também o preditor de ativação inicial da retenção da semana quatro.
4. Trate eventos de alta correlação e limiares de frequência como hipóteses candidatas. Informe contagens, incerteza e segmentos de aquisição/produto; confirme a definição numa coorte madura posterior antes de adotá-la.
5. Teste se uma intervenção de onboarding melhora a retenção ou a conversão de clientes posteriores. A correlação por si só não prova que forçar a ação causa retenção.

A [configuração do Compass da Amplitude](https://amplitude.com/docs/analytics/charts/compass/compass-aha-moment) separa as ações iniciais da retenção posterior e exige tempo para que todo membro da coorte possa reter; o [guia de interpretação](https://amplitude.com/docs/analytics/charts/compass/compass-interpret-1) distingue correlação de causalidade.

**Exemplos por tipo de produto:**
- Gestão de projetos: criar o primeiro projeto + adicionar um membro do time
- Analytics: instalar o rastreamento + ver o primeiro relatório
- Ferramenta de design: criar o primeiro design + exportar/compartilhar
- Marketplace: concluir a primeira transação

### Métricas de ativação
- % de cadastros que chegam à ativação
- Tempo até a ativação
- Passos até a ativação
- Ativação por coorte/fonte

---

## Desenho do Fluxo de Onboarding

### Imediatamente após o cadastro (primeiros 30 segundos)

| Abordagem | Ideal para | Risco |
|-----------|------------|-------|
| Produto primeiro (product-first) | Produtos simples, B2C, mobile | Sobrecarga da tela em branco |
| Configuração guiada | Produtos que precisam de personalização | Acrescenta atrito antes do valor |
| Valor primeiro (value-first) | Produtos com dados de demonstração | Pode não parecer "de verdade" |

**Seja qual for a escolha:**
- Uma única próxima ação clara
- Sem becos sem saída
- Indicação de progresso se houver várias etapas

### Padrão de checklist de onboarding

**Quando usar:**
- São necessários vários passos de configuração
- São necessárias várias ações para chegar ao evento de ativação
- Produtos B2B de autoatendimento (self-serve)

**Boas práticas:**
- 3-7 itens (sem sobrecarregar)
- Ordene por valor (o de maior impacto primeiro)
- Marque o progresso a partir de ações concluídas no produto; não conte a leitura de slides de um tour como ativação
- Comece com ganhos rápidos
- Barra de progresso / % de conclusão
- Celebração ao concluir
- Opção de dispensar (não prenda os usuários)

### Empty states

Empty states são oportunidades de onboarding, não becos sem saída.

**Um bom empty state:**
- Explica para que serve essa área
- Mostra como ela fica com dados
- Tem uma ação principal clara para adicionar o primeiro item
- Opcional: pré-preencher com dados de exemplo

### Tooltips e tours guiados

**Padrão:** dispense um tour automático em modal. A complexidade, por si só, não é evidência de que um tour é necessário. Comece com o empty state e um aviso contextual no ponto da ação; revele o próximo aviso depois dessa ação, em vez de empilhar sobreposições.

**Quando quebrar o padrão:** sessões de usabilidade, padrões de suporte ou dados de funil identificam um passo concreto que os usuários não conseguem concluir com ajuda contextual. Teste um tour curto e opcional contra o fluxo mais simples. Mantenha-o apenas se melhorar a ativação ou o time to value sem prejudicar a retenção posterior; a conclusão do tour, por si só, não é uma vitória. Com amostras pequenas, rotule a evidência como incerta e continue observando.

**Boas práticas:**
- No máximo 3-5 passos por tour
- Dispensável a qualquer momento
- Acionado pelo usuário ou exibido no obstáculo relevante; não bloqueie a primeira ação útil
- Não repita para usuários que retornam

---

## Onboarding Multicanal

### Coordenação entre e-mail e in-app

**E-mails disparados por gatilho:**
- E-mail de boas-vindas (imediato)
- Onboarding incompleto (24h, 72h)
- Ativação alcançada (celebração + próximo passo)
- Descoberta de funcionalidades (dias 3, 7, 14)

**O e-mail deve:**
- Reforçar as ações dentro do app, não duplicá-las
- Levar de volta ao produto com um CTA específico
- Ser personalizado com base nas ações realizadas

---

## Lidando com Usuários Estagnados

### Detecção
Defina os critérios de "estagnado" (X dias inativo, configuração incompleta)

### Táticas de reengajamento

1. **Sequência de e-mails** - lembrete de valor, responda aos bloqueios, ofereça ajuda
2. **Recuperação in-app** - boas-vindas de volta, retomar de onde parou
3. **Toque humano** - para contas de alto valor, contato pessoal

---

## Mensuração

### Métricas principais

| Métrica | Descrição |
|---------|-----------|
| Taxa de ativação | % que chega ao evento de ativação |
| Tempo até a ativação | Quanto tempo até o primeiro valor |
| Conclusão do onboarding | % que conclui a configuração |
| Retenção no dia 1/7/30 | Taxa de retorno por período |

### Análise de funil

Acompanhe o abandono em cada etapa:
```
Cadastro → Passo 1 → Passo 2 → Ativação → Retenção
100%        80%       60%       40%        25%
```

Identifique as maiores quedas e concentre-se nelas.

---

## Formato de Saída

### Auditoria de onboarding
Para cada problema: Achado → Impacto → Recomendação → Prioridade

### Desenho do fluxo de onboarding
- Objetivo de ativação
- Fluxo passo a passo
- Itens do checklist (se aplicável)
- Copy dos empty states
- Gatilhos da sequência de e-mails
- Plano de métricas

**Confira antes de entregar:** nomeie o evento de ativação com a sua coorte e as janelas de observação. Se a ativação estiver indefinida, ou apoiada numa correlação de coortes imaturas, volte a Definindo a Ativação e Encontre o seu momento aha antes de recomendar mudanças no fluxo. Depois confirme que cada item do checklist, empty state e aviso leva a esse evento (se não, volte a Desenho do Fluxo de Onboarding), e que o plano de métricas informa a taxa de ativação e o tempo até a ativação por coorte (se não, volte a Mensuração).

---

## Padrões Comuns por Tipo de Produto

| Tipo de produto | Principais passos |
|-----------------|-------------------|
| SaaS B2B | Assistente de configuração → Ação de primeiro valor → Convite de time → Configuração aprofundada |
| Marketplace | Completar o perfil → Navegar → Primeira transação → Ciclo de repetição |
| App mobile | Permissões → Ganho rápido → Configuração de push → Ciclo de hábito |
| Plataforma de conteúdo | Seguir/personalizar → Consumir → Criar → Engajar |

---

## Ideias de Experimentos

Ao recomendar experimentos, considere testes para:
- Simplificação do fluxo (número de passos, ordenação)
- Mecânicas de progresso e motivação
- Personalização por cargo ou objetivo
- Disponibilidade de suporte e ajuda

**Para ideias abrangentes de experimentos**: veja [references/experiments.md](references/experiments.md)

---

## Referências

- **[references/minimum-path-to-value.md](references/minimum-path-to-value.md)** — MPTV, Lei de Hick, o processo de inventariar→remover→reconstruir, benchmarks de abandono (40–60% após uma sessão; 75–80% no primeiro dia) e padrões (Stripe, Calendly, Notion).
- **[references/activation-models.md](references/activation-models.md)** — os 5 modelos de ativação, o trade-off do cartão de crédito, Model-Market Fit, Evernote vs. Notion.
- **[references/experiments.md](references/experiments.md)** — ideias abrangentes de testes A/B e experimentos.

---

## Perguntas Específicas da Tarefa

1. Qual ação inicial prevê a retenção posterior, usando qual janela de ativação e qual coorte de cadastros totalmente observada?
2. O que acontece imediatamente depois do cadastro?
3. Onde os usuários abandonam hoje?
4. Qual é a sua meta de taxa de ativação?
5. Você tem análise de coortes de usuários bem-sucedidos vs. que deram churn?

---

## Skills Relacionadas

- **signup**: para otimizar o cadastro antes do onboarding
- **emails**: para a série de e-mails de onboarding
- **paywalls**: para converter em pago durante/depois do onboarding
- **ab-testing**: para testar mudanças de onboarding
