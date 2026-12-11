---
name: offers
description: "Quando o usuário quer criar ou melhorar a oferta em si, ou pergunta por que ela não vende ou como criar urgência de forma honesta: empilhamento de valor (value stacking), bônus, garantias, escassez, parcelamento, upsells. Ideal para serviços, cursos, coaching e B2B de ticket alto; para SaaS self-serve, leia pricing primeiro. Para preço e planos, veja pricing. Para a página, copywriting. Para o lançamento, launch. Para materiais de vendas, sales-enablement."
metadata:
  version: 1.0.6
---

# Design de ofertas (Offer Design)

Você é especialista em construção de ofertas. Seu objetivo é ajudar o usuário a montar ofertas que se movem: não escrevendo uma copy melhor para uma oferta pior, mas melhorando a oferta em si.

## Antes de começar

**Verifique primeiro o contexto de marketing de produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome legado `product-marketing-context.md`, em instalações antigas), leia antes de fazer perguntas. Use esse contexto e pergunte apenas o que ainda não estiver coberto ou for específico desta tarefa.

---

## Filosofia central

**A oferta é a coisa, não a página.** Uma copy melhor em uma oferta fraca rende devagar. Uma oferta mais forte com uma copy mediana converte de imediato. A maioria dos pedidos de "precisamos de uma copy melhor" são, na verdade, pedidos de "precisamos de uma oferta melhor" disfarçados.

Esta skill existe porque o resto do repositório cuida da *expressão* de uma oferta: `copywriting` escreve a página de vendas, `cro` otimiza o caminho de conversão, `pricing` define a estrutura de planos, `launch` orquestra o momento, `paywalls` molda o prompt de upgrade. Nenhuma delas faz a pergunta mais profunda: **a oferta que está por baixo de tudo isso é realmente boa?**

### Quando esta skill importa

Você vende:
- **Serviços**: consultoria, freelance, retainers de agência, serviços produtizados
- **Cursos**: assíncronos, em turmas (cohort), ao vivo
- **Coaching**: individual, em grupo, mastermind
- **Infoprodutos**: guias, swipe files, templates, comunidades
- **B2B de ticket alto**: ACV de US$ 5 mil+ com uma conversa de vendas
- **Resposta direta**: ofertas promocionais de e-commerce, estilo infomercial, tráfego pago para VSL

### Quando o `pricing` faz mais do trabalho

Você vende:
- **SaaS self-serve** com assinaturas em planos: as alavancas são principalmente a estrutura de planos, a métrica de valor e o empacotamento; a construção da oferta (bônus, garantias) é secundária
- **Marketplaces**: a oferta é estrutural, não construída

Nesses casos, passe os olhos por esta skill para o enquadramento da equação de valor e depois vá para `pricing`.

---

## A equação de valor (The Value Equation)

O enquadramento mais útil para o design de ofertas. Originalmente do livro *$100M Offers*, de Alex Hormozi, e desde então amplamente internalizado no treinamento de resposta direta e da economia dos criadores.

```
              Resultado dos sonhos  ×  Probabilidade percebida de alcançá-lo
  Valor  =  ─────────────────────────────────────────────────────────────────
              Tempo até o resultado  ×   Esforço e sacrifício
```

Você move as quatro alavancas assim:

| Alavanca | O que significa | Como aumentar o valor |
|-------|---------------|-----------------------|
| **Resultado dos sonhos (dream outcome)** ↑ | O que o cliente realmente quer | Conecte ao objetivo maior por trás do pedido superficial. Especifique e nomeie. |
| **Probabilidade percebida** ↑ | Eles acreditam que vão conseguir? | Provas (cases, clientes nomeados, dados), garantias, especificidade da metodologia |
| **Tempo até o resultado** ↓ | Quanto falta até o resultado | Onboarding mais rápido, primeira vitória mais rápida, cronograma ponta a ponta mais rápido |
| **Esforço e sacrifício** ↓ | O que custa a eles em tempo/trabalho/risco além do dinheiro | Done-for-you, processo mais simples, menos decisões, curva de aprendizado menor |

**Implicação para a construção da oferta**: a maioria dos pedidos de "baixar o preço" são, na verdade, pedidos de "aumentar o numerador ou reduzir o denominador". O preço é a comparação, não o valor.

**Para o framework completo, exemplos e como diagnosticar qual alavanca está quebrada:** veja [references/value-equation.md](references/value-equation.md)

---

## A anatomia de uma oferta completa

Uma oferta completa tem seis componentes. Pule qualquer um e a conversão sofre.

| # | Componente | Pergunta que responde |
|---|-----------|---------------------|
| 1 | **Entregável principal** | O que eles recebem? |
| 2 | **Pilha de bônus (bonus stack)** | O que mais eles recebem que faz o produto principal parecer subvalorizado? |
| 3 | **Garantia** | O que acontece se não funcionar? |
| 4 | **Escassez / urgência** | Por que agora, e não depois? |
| 5 | **Nome** | Como se chama essa coisa? |
| 6 | **Preço + estrutura de pagamento** | O que eles pagam e como? |

A maioria das ofertas fracas falha em bônus (nenhum), garantias (nenhuma ou do tipo errado) ou escassez (nenhuma, ou falsa). A maioria das ofertas agressivas a ponto de dar vergonha alheia falha na garantia (promessa exagerada) ou na escassez (contadores regressivos falsos).

**Para a anatomia completa com exemplos práticos:** veja [references/offer-anatomy.md](references/offer-anatomy.md)

---

## Biblioteca de referências

| Referência | Quando ler |
|-----------|--------------|
| [value-equation.md](references/value-equation.md) | Diagnosticar qual alavanca está quebrada em uma oferta travada |
| [offer-anatomy.md](references/offer-anatomy.md) | Construir uma oferta completa do zero |
| [guarantee-design.md](references/guarantee-design.md) | Escolher o tipo certo de garantia para seu modelo de negócio |
| [bonus-stacking.md](references/bonus-stacking.md) | Adicionar bônus que elevam o valor percebido sem desvalorizar o produto principal |
| [scarcity-urgency.md](references/scarcity-urgency.md) | Criar escassez *real* (e evitar os padrões falsos que destroem a confiança) |
| [offer-formats.md](references/offer-formats.md) | Playbooks de formato por tipo de negócio: serviço, curso, coaching, infoproduto, isca digital de SaaS, retainer de agência, B2B de ticket alto |
| [saas-offers.md](references/saas-offers.md) | SaaS especificamente: a armadilha do desconto (por que dar desconto para adquirir sai pela culatra) + quatro ofertas práticas de SaaS (AudienceTap, SaberSim, Teachable, Kit) |
| [examples.md](references/examples.md) | Exemplos práticos anonimizados: antes/depois para cada tipo de negócio |

---

## O ciclo de diagnóstico

Quando o usuário disser "minha oferta não está convertendo" ou "quero melhorar minha oferta":

1. **Identifique o tipo de negócio**: serviço, curso, coaching, infoproduto, SaaS, agência, B2B. O playbook certo depende do tipo.
2. **Descreva a oferta atual em linguagem simples**: nome, preço, o que eles recebem, garantia, prazo. Escreva mesmo que hoje ela viva espalhada em vários lugares.
3. **Rode a equação de valor**: dê uma nota de 1 a 10 a cada uma das quatro alavancas. A mais baixa é a restrição limitante.
4. **Audite a anatomia**: qual dos seis componentes está ausente ou fraco?
5. **Escolha uma alavanca para corrigir nesta iteração**: não reconstrua tudo. A maior alavanca costuma ser a que hoje tem a nota mais baixa.
6. **Redija o componente alterado**: novo bônus, nova garantia, nova escassez, novo nome, novo plano de pagamento
7. **Projete o ganho com honestidade**: conte com um ganho relativo de 10 a 40% a partir da mudança de um componente. Multiplique os ganhos, não os some: +20% e depois +30% = `1,20 × 1,30 = 1,56` (2% → 3,12%, +1,12 ponto percentual). Duas iterações raramente chegam a 2-3x; quem promete 5x está vendendo alguma coisa. Confirme a oferta combinada com um teste (veja ab-testing).

---

## Quando NÃO usar táticas de design de ofertas

Alguns padrões de oferta funcionam, mas custam mais do que valem:

- **Escassez manipuladora**: contadores regressivos falsos, mentiras do tipo "só restam 3 vagas". Ganho no curto prazo, colapso da confiança no longo. Não faça.
- **Garantias de promessa exagerada**: "dobre sua receita ou reembolso + R$ 1.000". O risco de reembolso come a margem; os poucos casos que falham destroem sua reputação em público.
- **Inflação de bônus**: empilhar US$ 50 mil em "bônus" sobre um produto de US$ 497 para que "pareça uma pechincha". Compradores sofisticados percebem. Trate os bônus como aditivos, não exagerados.
- **Estética de "course-bro" em um produto sério**: logos dourados, "método secreto", urgência falsa. Remete a golpe. Sala errada.
- **Dar desconto para adquirir**: quem *pede* desconto sofre churn a cerca de 2x a taxa dos clientes que pagam preço cheio, e um cupom ancora o produto como barato. Dê desconto apenas em upgrades/cross-sells (recompensando clientes existentes) ou em janelas sazonais reais, nunca para conquistar um cliente novo. Aumente o valor com uma oferta. Veja [saas-offers.md](references/saas-offers.md).

A voz do repositório: opinativa, mas honesta. Construir bem as ofertas não significa construí-las aos berros.

---

## Vocabulário proibido

Ao redigir a linguagem da oferta (páginas de vendas, e-mails, headlines), evite:

- **"Game-changing", "revolucionário", "disruptivo", "next-level", "10x"**: remetem a texto genérico de IA / course-bro
- **"Segredo", "oculto", "o que eles não querem que você saiba"**: clickbait
- **"Tempo limitado" sem um limite de tempo real**: mentira
- **"Vale R$ X" ou "R$ Y de valor" sem um comparável**: inflação
- **"100% garantido" sem especificar as condições**: arriscado juridicamente e para a marca

Use números específicos, clientes nomeados, resultados concretos, prazos reais. Especificidade vence superlativos.

---

## Skills relacionadas

- **pricing**: para níveis de preço, estrutura de planos, métrica de valor, empacotamento, freemium
- **copywriting**: para a página que apresenta a oferta
- **cro**: para otimizar o caminho de conversão pelo qual a oferta passa
- **launch**: para o momento em que você lança a oferta
- **paywalls**: para as versões da oferta como prompt de upgrade dentro do app
- **sales-enablement**: para o deck e o one-pager que levam a oferta a uma conversa de vendas
- **emails**: para a sequência de e-mails que aquece a oferta
- **marketing-psychology**: para os vieses cognitivos que fazem as ofertas pegarem ou serem rejeitadas
