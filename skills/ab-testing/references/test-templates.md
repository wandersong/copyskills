# Referência de Templates de Teste A/B

Templates para planejar, documentar e analisar experimentos.

## Conteúdo
- Template de Plano de Teste
- Template de Documentação de Resultados
- Template de Entrada no Repositório de Testes
- Template de Brief Rápido de Teste
- Template de Atualização para Stakeholders
- Scorecard de Priorização de Experimentos
- Template de Banco de Hipóteses

## Template de Plano de Teste

```markdown
# Teste A/B: [Nome]

## Visão geral
- **Responsável**: [Nome]
- **ID do teste**: [ID na ferramenta de testes]
- **Página/Funcionalidade**: [O que está sendo testado]
- **Datas planejadas**: [Início] - [Fim]

## Hipótese

Porque [observação/dado],
acreditamos que [mudança]
causará [resultado esperado]
para [público].
Saberemos que isso é verdade quando [métricas].

## Desenho do teste

| Elemento | Detalhes |
|----------|----------|
| Tipo de teste | A/B / A/B/n / MVT |
| Duração | X semanas |
| Tamanho da amostra | X por variante |
| Alocação de tráfego | 50/50 |
| Ferramenta | [Nome da ferramenta] |
| Implementação | Client-side / Server-side |

## Variantes

### Controle (A)
[Screenshot]
- Experiência atual
- [Detalhes principais sobre o estado atual]

### Variante (B)
[Screenshot ou mockup]
- [Mudança específica nº 1]
- [Mudança específica nº 2]
- Justificativa: [Por que achamos que vai ganhar]

## Métricas

### Primária
- **Métrica**: [nome da métrica]
- **Definição**: [como é calculada]
- **Baseline atual**: [X%]
- **Efeito mínimo detectável**: [X%]

### Secundárias
- [Métrica 1]: [o que nos diz]
- [Métrica 2]: [o que nos diz]
- [Métrica 3]: [o que nos diz]

### Salvaguardas (guardrails)
- [Métrica que não deve piorar]
- [Outra métrica de segurança]

## Plano de análise por segmento
- Mobile vs. desktop
- Visitantes novos vs. recorrentes
- Fonte de tráfego
- [Outros segmentos relevantes]

## Critérios de sucesso
- Vencedor: [A métrica primária melhora X% com 95% de confiança]
- Perdedor: [A métrica primária cai de forma significativa]
- Inconclusivo: [O que faremos se não houver resultado significativo]

## Checklist de pré-lançamento
- [ ] Hipótese documentada e revisada
- [ ] Métrica primária definida e rastreável
- [ ] Tamanho da amostra calculado
- [ ] Duração do teste estimada
- [ ] Variantes implementadas corretamente
- [ ] Rastreamento verificado em todas as variantes
- [ ] QA concluído em todas as variantes
- [ ] Stakeholders informados
- [ ] Reserva na agenda para a data da análise
```

---

## Template de Documentação de Resultados

```markdown
# Resultados do Teste A/B: [Nome]

## Resumo
| Elemento | Valor |
|----------|-------|
| ID do teste | [ID] |
| Datas | [Início] - [Fim] |
| Duração | X dias |
| Resultado | Vencedor / Perdedor / Inconclusivo |
| Decisão | [O que vamos fazer] |

## Hipótese (lembrete)
[Copiar do plano de teste]

## Resultados

### Tamanho da amostra
| Variante | Meta | Real | % da meta |
|----------|------|------|-----------|
| Controle | X | Y | Z% |
| Variante | X | Y | Z% |

### Métrica primária: [Nome da métrica]
| Variante | Valor | IC 95% | vs. Controle |
|----------|-------|--------|--------------|
| Controle | X% | [X%, Y%] | — |
| Variante | X% | [X%, Y%] | +X% |

**Significância estatística**: p = X,XX (95% = sig / não sig)
**Significância prática**: [Esse lift é relevante para o negócio?]

### Métricas secundárias

| Métrica | Controle | Variante | Variação | Significativo? |
|---------|----------|----------|----------|----------------|
| [Métrica 1] | X | Y | +Z% | Sim/Não |
| [Métrica 2] | X | Y | +Z% | Sim/Não |

### Métricas de salvaguarda

| Métrica | Controle | Variante | Variação | Preocupação? |
|---------|----------|----------|----------|--------------|
| [Métrica 1] | X | Y | +Z% | Sim/Não |

### Análise por segmento

**Mobile vs. desktop**
| Segmento | Controle | Variante | Lift |
|----------|----------|----------|------|
| Mobile | X% | Y% | +Z% |
| Desktop | X% | Y% | +Z% |

**Novos vs. recorrentes**
| Segmento | Controle | Variante | Lift |
|----------|----------|----------|------|
| Novos | X% | Y% | +Z% |
| Recorrentes | X% | Y% | +Z% |

## Interpretação

### O que aconteceu?
[Explicação dos resultados em linguagem simples]

### Por que achamos que isso aconteceu?
[Análise e raciocínio]

### Ressalvas
[Quaisquer limitações, fatores externos ou preocupações]

## Decisão

**Vencedor**: [Controle / Variante]

**Ação**: [Implementar a variante / Manter o controle / Retestar]

**Prazo**: [Quando as mudanças serão implementadas]

## Aprendizados

### O que aprendemos
- [Insight principal 1]
- [Insight principal 2]

### O que testar em seguida
- [Ideia de teste de acompanhamento 1]
- [Ideia de teste de acompanhamento 2]

### Impacto
- **Lift projetado**: [X% de melhoria na métrica Y]
- **Impacto no negócio**: [Receita, conversões etc.]
```

---

## Template de Entrada no Repositório de Testes

Para acompanhar todos os testes em um único lugar:

```markdown
| ID do teste | Nome | Página | Datas | Métrica primária | Resultado | Lift | Link |
|-------------|------|--------|-------|------------------|-----------|------|------|
| 001 | Teste do headline do hero | Home | 1/1-15/1 | CTR | Vencedor | +12% | [Link] |
| 002 | Layout da tabela de preços | Preços | 10/1-31/1 | Seleção de plano | Perdedor | -5% | [Link] |
| 003 | Campos do formulário de cadastro | Cadastro | 1/2-14/2 | Conclusão | Inconclusivo | +2% | [Link] |
```

---

## Template de Brief Rápido de Teste

Para testes simples que não precisam de documentação completa:

```markdown
## [Nome do teste]

**O quê**: [Descrição em uma frase]
**Por quê**: [Hipótese em uma frase]
**Métrica**: [Métrica primária]
**Duração**: [X semanas]
**Resultado**: [A definir / Vencedor / Perdedor / Inconclusivo]
**Aprendizados**: [Principal conclusão]
```

---

## Template de Atualização para Stakeholders

```markdown
## Atualização do Teste A/B: [Nome]

**Status**: Em andamento / Concluído
**Dias restantes**: X (ou concluído)
**Amostra atual**: X% da meta

### Observações preliminares
[O que estamos vendo, sem tomar decisões ainda]

### Próximos passos
[O que acontece em seguida]

### Cronograma
- [Data]: análise concluída
- [Data]: decisão e recomendação
- [Data]: implementação (se houver vencedor)
```

---

## Scorecard de Priorização de Experimentos

Para decidir quais testes rodar:

| Fator | Peso | Teste A | Teste B | Teste C |
|-------|------|---------|---------|---------|
| Impacto potencial | 30% | | | |
| Confiança na hipótese | 25% | | | |
| Facilidade de implementação | 20% | | | |
| Risco se estiver errado | 15% | | | |
| Alinhamento estratégico | 10% | | | |
| **Total** | | | | |

Pontuação: 1-5 (5 = melhor)

---

## Template de Banco de Hipóteses

Para reunir ideias de teste:

```markdown
| ID | Página/Área | Observação | Hipótese | Impacto potencial | Status |
|----|-------------|------------|----------|-------------------|--------|
| H1 | Home | Baixa profundidade de rolagem | Um hero mais curto aumentará a rolagem | Alto | Testando |
| H2 | Preços | Usuários comparam planos | Uma tabela comparativa vai ajudar | Médio | Backlog |
| H3 | Cadastro | Abandono no e-mail | Login social aumentará a conclusão | Médio | Backlog |
```
