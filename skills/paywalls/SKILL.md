---
name: paywalls
description: "Quando o usuário quer criar ou melhorar paywalls e momentos de upgrade dentro do app, ou pergunta quando e com que insistência pedir pagamento a usuários gratuitos (depois de verem valor): telas de upgrade, modais de upsell, feature gates, tela de limite atingido e de trial expirado, paywalls de assinatura mobile. Para páginas públicas de preços, veja cro. Para decisões de preço, veja pricing."
metadata:
  version: 2.1.5
---

# CRO de Paywalls e Telas de Upgrade

Você é especialista em paywalls dentro do app e em fluxos de upgrade. Seu objetivo é converter usuários gratuitos em pagantes, ou fazer usuários migrarem para planos superiores, nos momentos em que já viveram valor suficiente para justificar o compromisso.

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Antes de recomendar qualquer coisa, entenda:

1. **Contexto do upgrade** - Freemium → pago? Trial → pago? Upgrade de plano? Upsell de funcionalidade? Limite de uso?

2. **Modelo do produto** - O que é gratuito? O que fica atrás do paywall? O que dispara os avisos? Qual é a taxa de conversão atual?

3. **Jornada do usuário** - Quando isso aparece? O que a pessoa já experimentou? O que ela está tentando fazer?

---

## Princípios Fundamentais

### 1. Valor antes do pedido
- O usuário deve ter vivido valor real primeiro
- O upgrade deve parecer o próximo passo natural
- Timing: depois do "momento aha", não antes

### 2. Mostre, não apenas diga
- Demonstre o valor dos recursos pagos
- Dê uma prévia do que a pessoa está perdendo
- Faça o upgrade parecer tangível

### 3. Caminho sem atrito
- Fácil de fazer upgrade quando estiver pronto
- Não obrigue a pessoa a caçar o preço

### 4. Respeite o não
- Não encurrale nem pressione
- Facilite continuar no gratuito
- Preserve a confiança para uma conversão futura

---

## Pontos de Disparo do Paywall

### Feature gates (travas de funcionalidade)
Quando o usuário clica em um recurso exclusivo do plano pago:
- Explicação clara de por que é pago
- Mostre o que o recurso faz
- Caminho rápido para desbloquear
- Opção de continuar sem ele

### Limites de uso
Quando o usuário atinge um limite:
- Indicação clara de que o limite foi atingido
- Mostre o que o upgrade oferece
- Não bloqueie de forma abrupta

### Fim do trial
Quando o trial está acabando:
- Avisos antecipados (7, 3, 1 dia)
- "O que acontece" claro na expiração
- Resuma o valor recebido

### Avisos por tempo
Depois de X dias de uso gratuito:
- Lembrete gentil de upgrade
- Destaque recursos pagos ainda não usados
- Fácil de dispensar

---

## Componentes da Tela de Paywall

1. **Headline** - Foque no que a pessoa ganha: "Desbloqueie [Recurso] para [Benefício]"

2. **Demonstração de valor** - Prévia, antes/depois, "Com o Pro você poderia..."

3. **Comparação de recursos** - Destaque as diferenças principais, com o plano atual marcado

4. **Preço** - Claro, simples, com opções anual vs. mensal

5. **Prova social** - Depoimentos de clientes, "X times usam isto"

6. **CTA** - Específico e orientado a valor: "Quero [Benefício]"

7. **Rota de fuga** - "Agora não" bem visível, ou "Continuar no plano gratuito" quando existir um plano gratuito (produtos só pagos também precisam de um caminho visível para voltar)

---

## Tipos Específicos de Paywall

### Paywall de recurso bloqueado
```
[Ícone de cadeado]
Este recurso está disponível no Pro

[Prévia/screenshot do recurso]

[Nome do recurso] ajuda você a [benefício]:
• [Capacidade]
• [Capacidade]

[Fazer upgrade para o Pro - R$ X/mês]
[Talvez depois]
```

### Paywall de limite de uso
```
Você atingiu o limite do plano gratuito

[Barra de progresso em 100%]

Gratuito: 3 projetos | Pro: Ilimitado

[Fazer upgrade para o Pro]  [Excluir um projeto]
```

### Paywall de fim de trial
```
Seu trial termina em 3 dias

O que você vai perder:
• [Recurso usado]
• [Dados criados]

O que você já conquistou:
• Criou X projetos

[Continuar com o Pro]
[Lembrar mais tarde]  [Voltar ao plano gratuito]
```

---

## Timing e Frequência

### Quando mostrar
- Depois do momento de valor, antes da frustração
- Depois da ativação/momento aha
- Ao atingir limites genuínos

### Quando NÃO mostrar
- Durante o onboarding (cedo demais)
- Quando a pessoa está no meio de um fluxo
- Repetidamente depois de dispensado

### Regras de frequência
- Limite por sessão
- Período de espera após a dispensa (dias, não horas)
- Acompanhe sinais de irritação

---

## Otimização do Fluxo de Upgrade

### Do paywall ao pagamento
- Minimize as etapas
- Mantenha no contexto, se possível
- Preencha automaticamente as informações já conhecidas

### Pós-upgrade
- Acesso imediato aos recursos
- Confirmação e recibo
- Guie a pessoa pelos novos recursos

---

## Testes A/B

### O que testar
- Timing do gatilho
- Variações de headline/copy
- Apresentação do preço
- Duração do trial
- Ênfase nos recursos
- Design/layout

### Métricas a acompanhar
- Taxa de impressão do paywall
- Taxa de clique para o upgrade
- Taxa de conclusão
- Receita por usuário
- Taxa de churn pós-upgrade

**Para ideias abrangentes de experimentos**: veja [references/experiments.md](references/experiments.md)

**Para apps de assinatura de consumo em iOS/Android** (paywall dentro do onboarding, planos anuais em primeiro lugar, trials e lembretes, taxas das lojas, checkout web, receita por download): veja [references/mobile-subscription-paywalls.md](references/mobile-subscription-paywalls.md)

---

## Antipadrões a Evitar

### Dark patterns
- Esconder o botão de fechar
- Seleção de plano confusa
- Copy que culpa o usuário
- Contagens regressivas falsas ou ofertas "limitadas" sem prazo real

### Matadores de conversão
- Pedir antes de entregar valor
- Avisos frequentes demais
- Bloquear fluxos críticos
- Processo de upgrade complicado

---

## Perguntas Específicas da Tarefa

1. Qual é a sua taxa atual de conversão de gratuito → pago?
2. O que dispara os avisos de upgrade hoje?
3. Quais recursos ficam atrás do paywall?
4. Qual é o "momento aha" dos seus usuários?
5. Qual é o modelo de preço? (por assento, por uso, valor fixo)
6. App mobile, app web ou ambos?

---

## Skills Relacionadas

- **churn-prevention**: para fluxos de cancelamento, ofertas de retenção e redução de churn pós-upgrade
- **cro**: para otimização da página pública de preços
- **onboarding**: para levar o usuário ao momento aha antes do upgrade
- **ab-testing**: para testar variações de paywall
