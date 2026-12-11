# Métodos de Pesquisa de Preços

## Conteúdo
- Van Westendorp Price Sensitivity Meter (As Quatro Perguntas, Como Analisar, Dicas de Pesquisa, Exemplo de Resultado)
- Análise MaxDiff (Como Funciona, Exemplo de Pergunta, Analisando os Resultados, Usando o MaxDiff para Empacotamento)
- Pesquisas de Disposição a Pagar
- Análise de Correlação Uso-Valor

## Van Westendorp Price Sensitivity Meter

A pesquisa Van Westendorp identifica a faixa de preço aceitável para o seu produto.

### As Quatro Perguntas

Pergunte a cada respondente:
1. "A que preço você consideraria [produto] tão caro que não pensaria em comprá-lo?" (Caro demais)
2. "A que preço você consideraria [produto] tão barato que desconfiaria da qualidade?" (Barato demais)
3. "A que preço você consideraria [produto] começando a ficar caro, mas ainda poderia considerá-lo?" (Lado caro)
4. "A que preço você consideraria [produto] uma pechincha, uma ótima compra pelo dinheiro?" (Lado barato/bom valor)

### Como Analisar

1. Valide as respostas em uma só moeda, período de cobrança e descrição de produto. Sinalize respostas ausentes, não numéricas ou com ordem de limites inconsistente (`barato demais ≤ barato ≤ caro ≤ caro demais`); documente qualquer exclusão em vez de alterar respostas em silêncio.
2. Plote o preço candidato no eixo x e a parcela de respondentes no eixo y. As duas curvas do lado barato diminuem conforme o preço sobe; as duas do lado caro aumentam. Para cada preço candidato `p`, use:

   | Curva | Parcela a plotar | Direção |
   |-------|---------------|-----------|
   | Barato demais | Respondentes cujo limite de barato demais está em `p` ou acima | Decrescente |
   | Barato / bom valor | Respondentes cujo limite de barato está em `p` ou acima | Decrescente |
   | Caro | Respondentes cujo limite de caro está em `p` ou abaixo | Crescente |
   | Caro demais | Respondentes cujo limite de caro demais está em `p` ou abaixo | Crescente |

   Use uma convenção consistente de extremidade para empates e registre-a. Não aplique uma distribuição acumulada crescente às quatro perguntas: isso inverte o significado das curvas do lado barato. [O exemplo da Sawtooth](https://sawtoothsoftware.com/resources/blog/posts/van-westendorp-pricing-sensitivity-meter) ilustra a parcela de barato demais caindo conforme o preço aumenta.
3. Encontre as interseções:
   - **Ponto de Barateza Marginal (PMC):** "Barato demais" cruza "Caro"
   - **Ponto de Caridade Marginal (PME):** "Caro demais" cruza "Barato"
   - **Ponto de Preço Ótimo (OPP):** "Barato demais" cruza "Caro demais"
   - **Ponto de Preço de Indiferença (IDP):** "Caro" cruza "Barato"

**A faixa de preço aceitável:** do PMC ao PME
**Preços candidatos a testar:** o OPP e o IDP podem embasar uma lista curta; eles não estabelecem uma zona economicamente ótima.

As quatro perguntas medem percepções de preço, não probabilidades de compra. Antes de projetar a demanda, use pesquisa adicional de intenção de compra (como a extensão Newton-Miller-Smith, com as premissas declaradas), um estudo de escolha ou testes de preço reais. Compare receita, margem e retenção; uma faixa aceitável mais alta não garante demanda inalterada. Veja [a explicação da Sawtooth sobre o método e seus limites](https://sawtoothsoftware.com/resources/blog/posts/van-westendorp-pricing-sensitivity-meter).

### Dicas de Pesquisa
- São necessários de 100 a 300 respondentes para dados confiáveis
- Segmente por persona (disposição a pagar diferente)
- Use descrições de produto realistas
- Considere acrescentar perguntas de intenção de compra

### Exemplo de Resultado

```
Resultados da Análise de Sensibilidade de Preço:
─────────────────────────────────
Ponto de Barateza Marginal:  $29/mês
Ponto de Preço Ótimo:        $49/mês
Ponto de Preço de Indiferença: $59/mês
Ponto de Caridade Marginal:  $79/mês

Preços candidatos para teste: $49 e $59/mês
Preço atual: $39/mês
Variações de preço: +25,6% e +51,3%
Impacto em demanda, conversão e churn: não medido por estas quatro perguntas
Próximo passo: validar o comportamento de compra e a unit economics antes do rollout
```

---

## Análise MaxDiff (Best-Worst Scaling)

O MaxDiff identifica quais features os clientes mais valorizam, embasando decisões de empacotamento.

### Como Funciona

1. Liste de 8 a 15 features que você poderia incluir
2. Mostre aos respondentes conjuntos de 4 a 5 features por vez
3. Pergunte: "Qual é a MAIS importante? Qual é a MENOS importante?"
4. Repita em vários conjuntos até todas as features serem comparadas
5. A análise estatística gera pontuações de importância

### Exemplo de Pergunta de Pesquisa

```
Qual feature é a MAIS importante para você?
Qual feature é a MENOS importante para você?

□ Projetos ilimitados
□ Marca personalizada
□ Suporte prioritário
□ Acesso à API
□ Analytics avançado
```

### Analisando os Resultados

As features são ranqueadas pela pontuação de utilidade:
- Utilidade alta = indispensável (inclua no plano base)
- Utilidade média = diferenciador (use para separar os planos)
- Utilidade baixa = bom de ter (plano premium ou corte)

### Usando o MaxDiff para Empacotamento

| Pontuação de utilidade | Decisão de empacotamento |
|---------------|-------------------|
| 20% do topo | Inclua em todos os planos (obrigatório, o mínimo esperado) |
| 20-50% | Use para diferenciar os planos |
| 50-80% | Apenas nos planos mais altos |
| 20% da base | Considere cortar ou vender como add-on premium |

---

## Pesquisas de Disposição a Pagar

**Método direto (simples, mas enviesado):**
"Quanto você pagaria por [produto]?"

**Melhor: método Gabor-Granger:**
"Você compraria [produto] por [$X]?" (Sim/Não)
Varie o preço entre os respondentes para construir a curva de demanda.

**Ainda melhor: análise conjoint:**
Mostre pacotes de produto a preços diferentes
Os respondentes escolhem a opção preferida
A análise estatística revela a sensibilidade a preço de cada feature

---

## Análise de Correlação Uso-Valor

### 1. Instrumente os dados de uso
Acompanhe como os clientes usam seu produto:
- Frequência de uso de cada feature
- Métricas de volume (usuários, registros, chamadas de API)
- Métricas de resultado (receita gerada, tempo economizado)

### 2. Correlacione com o sucesso do cliente
- Quais padrões de uso predizem retenção?
- Quais padrões de uso predizem expansão?
- Quais clientes pagam mais, e por quê?

### 3. Identifique limiares de valor
- Em que nível de uso os clientes "pegam a ideia"?
- Em que nível de uso eles expandem?
- Em que nível de uso o preço deveria subir?

### Exemplo de Análise

```
Análise de Correlação Uso-Valor:
─────────────────────────────────
Segmento: clientes de alto LTV (>$10k ARR)
Média de usuários ativos mensais: 15
Média de projetos: 8
Média de integrações: 4

Segmento: clientes que deram churn
Média de usuários ativos mensais: 3
Média de projetos: 2
Média de integrações: 0

Insight: o valor se correlaciona com a adoção pelo time (usuários)
        e com a profundidade de uso (integrações)

Recomendação: cobrar por usuário, bloquear integrações nos planos mais altos
```
