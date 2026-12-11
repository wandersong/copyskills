# Modelo de Relatório de Auditoria de ASO

Use esta estrutura em todos os relatórios de auditoria de ASO.

---

## Cabeçalho

```
# Auditoria de ASO: {Nome do App}
**Loja:** {Apple App Store / Google Play}
**URL:** {URL da página}
**Data da auditoria:** {data}
**Nível da marca:** {Dominante / Estabelecido / Desafiante} — {justificativa em uma linha}
**Nota geral:** {nota}/100 (Conceito: {A/B/C/D/F})
```

---

## Scorecard

```
| Dimensão | Nota | Conceito | Principal problema |
|-----------|-------|-------|-----------|
| Título e Subtítulo | X/10 | {conceito} | {resumo em uma linha} |
| Descrição | X/10 | {conceito} | {resumo em uma linha} |
| Ativos Visuais | X/10 | {conceito} | {resumo em uma linha} |
| Avaliações e Reviews | X/10 | {conceito} | {resumo em uma linha} |
| Metadados e Atualização | X/10 | {conceito} | {resumo em uma linha} |
| Sinais de Conversão | X/10 | {conceito} | {resumo em uma linha} |
| **GERAL** | **{ponderada}/100** | **{conceito}** | |
```

Escala de conceito por dimensão: 9-10 = A, 7-8 = B, 5-6 = C, 3-4 = D, 1-2 = F

---

## Top 3 Quick Wins

Mudanças de maior impacto que levam menos de 1 hora:

```
### 1. {Verbo de ação} — {mudança específica}
**Impacto:** {Alto/Médio} | **Esforço:** {<15 min / <30 min / <1 hora}
**Atual:** {como está agora}
**Recomendado:** {substituição exata, com contagem de caracteres}
**Por quê:** {uma frase explicando o impacto}

### 2. ...
### 3. ...
```

---

## Achados Detalhados

### Análise de Título e Subtítulo

```
**Título atual:** "{título}" ({X}/30 caracteres usados)
**Subtítulo/descrição curta atual:** "{subtítulo}" ({X}/30 ou /80 caracteres usados)

**Problemas encontrados:**
- {problema 1}
- {problema 2}

**Título recomendado:** "{novo título}" ({X}/30 caracteres) — {justificativa}
**Subtítulo recomendado:** "{novo subtítulo}" ({X}/30 ou /80 caracteres) — {justificativa}
```

### Análise da Descrição

```
**Primeiras 3 linhas (acima da dobra):**
> {texto citado}

**Problemas encontrados:**
- {problema 1}
- {problema 2}

**Densidade de palavras-chave (apenas Google Play):** {X}% — meta: 2-3%
**Principais palavras-chave encontradas:** {palavra-chave1} (Xn), {palavra-chave2} (Xn), ...
**Palavras-chave de alto valor ausentes:** {palavra-chave1}, {palavra-chave2}, ...

**Primeiras 3 linhas recomendadas:**
> {texto reescrito}
```

### Análise dos Ativos Visuais

```
**Screenshots:** {quantidade} ({loja} mostra os primeiros {3/todos} na busca)
**Vídeo de preview:** {Sim/Não}
**Avaliação do ícone:** {descrição}
**Feature graphic (Google Play):** {Sim/Não}

**Auditoria dos screenshots:**
1. {descrição do screenshot 1} — {ok/problema}
2. {descrição do screenshot 2} — {ok/problema}
...

**Recomendações:**
- {mudança visual específica 1}
- {mudança visual específica 2}
```

### Análise de Avaliações e Reviews

```
**Nota média:** {X,X} estrelas ({quantidade} avaliações)
**Sentimento das avaliações recentes:** {Positivo/Misto/Negativo}
**Reclamações comuns:** {tema1}, {tema2}
**Respostas do desenvolvedor:** {Sim, ativas / Esporádicas / Nenhuma}

**Recomendações:**
- {ação específica 1}
- {ação específica 2}
```

### Metadados e Atualização

```
**Última atualização:** {data} (há {X dias/meses})
**Localizações:** {quantidade} idiomas
**Categoria:** {categoria atual}
**Eventos no app/LiveOps:** {Sim/Não}

**Recomendações:**
- {ação específica 1}
- {ação específica 2}
```

### Sinais de Conversão

```
**Modelo de preço:** {Grátis / Freemium / Pago}
**Quantidade de compras no app:** {quantidade}
**Downloads (Google Play):** {faixa}
**Prova social visível:** {prêmios, imprensa, selos — ou "nenhuma"}

**Recomendações:**
- {ação específica 1}
- {ação específica 2}
```

---

## Sugestões de Palavras-Chave

```
| Palavra-chave | Justificativa | Onde colocar | Prioridade |
|---------|-----------|----------------|----------|
| {palavra-chave} | {por que esta palavra-chave} | {título/subtítulo/descrição/campo de palavras-chave} | {Alta/Média/Baixa} |
| ... | ... | ... | ... |
```

Observação: Sem ferramentas pagas de ASO, o volume exato de busca não está disponível. Estas
sugestões se baseiam em análise de categoria, metadados dos concorrentes e relevância
semântica. Valide com AppTweak, Sensor Tower ou MobileAction para obter dados de volume.

---

## Comparação com Concorrentes (se aplicável)

```
| Métrica | {Seu App} | {Concorrente 1} | {Concorrente 2} |
|--------|-----------|----------------|----------------|
| Palavras-chave do título | ... | ... | ... |
| Nota | ... | ... | ... |
| Screenshots | ... | ... | ... |
| Vídeo | ... | ... | ... |
| Palavras-chave da descrição | ... | ... | ... |
| Última atualização | ... | ... | ... |
| Nota geral de ASO | ... | ... | ... |
```

---

## Plano de Ação Priorizado

Ordenado por impacto (do maior para o menor), agrupado por esforço:

```
### Faça Esta Semana (Quick Wins)
1. {ação} — {impacto esperado}
2. {ação} — {impacto esperado}

### Faça Este Mês (Esforço Médio)
3. {ação} — {impacto esperado}
4. {ação} — {impacto esperado}

### Planeje para o Próximo Trimestre (Alto Esforço)
5. {ação} — {impacto esperado}
6. {ação} — {impacto esperado}
```

---

## Limitações

Inclua sempre esta seção:

> **O que esta auditoria não consegue medir sem ferramentas pagas de ASO:**
>
> - Volume exato de busca de palavras-chave e notas de dificuldade
> - Posições históricas de ranking de palavras-chave
> - Estimativas de downloads e receita
> - Conteúdo do campo de palavras-chave da Apple (oculto da visão pública)
> - Dados de taxa de conversão de instalação (disponíveis só para o dono do app, no console)
> - Resultados de testes A/B de experimentos anteriores
>
> Para esses dados, considere usar AppTweak (US$ 69/mês), Sensor Tower ou
> MobileAction (US$ 69/mês).
