# Padrões de conteúdo para AEO e GEO

Padrões reutilizáveis de blocos de conteúdo otimizados para mecanismos de resposta e citação por IA.

---

## Conteúdo
- Padrões de Answer Engine Optimization (AEO) (bloco de definição, bloco passo a passo, bloco de tabela comparativa, bloco de prós e contras, bloco de FAQ, bloco de listicle)
- Padrões de Generative Engine Optimization (GEO) (bloco de citação de estatística, bloco de citação de especialista, bloco de afirmação com autoridade, bloco de resposta autossuficiente, bloco sanduíche de evidência)
- Matriz de fan-out por família de fatos
- Táticas de GEO por domínio (conteúdo de tecnologia, de saúde/médico, financeiro, jurídico, de negócios/marketing)
- Otimização para busca por voz (formatos de pergunta para voz, estrutura de resposta otimizada para voz)

## Padrões de Answer Engine Optimization (AEO)

Estes padrões ajudam o conteúdo a aparecer em featured snippets, AI Overviews, resultados de busca por voz e caixas de resposta.

### Bloco de definição

Use para consultas "O que é [X]?".

```markdown
## O que é [termo]?

[Termo] é [definição concisa em 1 frase]. [Explicação ampliada em 1-2 frases com as principais características]. [Breve contexto sobre por que importa ou como é usado].
```

**Exemplo:**
```markdown
## O que é Answer Engine Optimization?

Answer Engine Optimization (AEO) é a prática de estruturar o conteúdo para que sistemas movidos por IA consigam extraí-lo e apresentá-lo com facilidade como respostas diretas às consultas dos usuários. Ao contrário do SEO tradicional, que busca ranquear nos resultados de busca, o AEO otimiza para featured snippets, AI Overviews e respostas de assistentes de voz. Essa abordagem se tornou essencial, já que mais de 60% das buscas no Google agora terminam sem um clique.
```

### Bloco passo a passo

Use para consultas "Como fazer [X]". Ideal para snippets de lista.

```markdown
## Como [ação/objetivo]

[Visão geral do processo em 1 frase]

1. **[Nome do passo]**: [Descrição clara da ação em 1-2 frases]
2. **[Nome do passo]**: [Descrição clara da ação em 1-2 frases]
3. **[Nome do passo]**: [Descrição clara da ação em 1-2 frases]
4. **[Nome do passo]**: [Descrição clara da ação em 1-2 frases]
5. **[Nome do passo]**: [Descrição clara da ação em 1-2 frases]

[Opcional: breve nota sobre o resultado esperado ou a estimativa de tempo]
```

**Exemplo:**
```markdown
## Como otimizar conteúdo para featured snippets

Conquistar featured snippets exige formatação estratégica e respostas diretas às consultas de busca.

1. **Identifique as oportunidades de snippet**: use ferramentas como Semrush ou Ahrefs para achar palavras-chave em que os concorrentes têm snippets que você poderia conquistar.
2. **Combine com o formato do snippet**: analise se o snippet atual é um parágrafo, uma lista ou uma tabela e formate o seu conteúdo de acordo.
3. **Responda à pergunta diretamente**: dê uma resposta clara e concisa (40-60 palavras para snippets de parágrafo) logo depois do título da pergunta.
4. **Acrescente contexto de apoio**: aprofunde a resposta com exemplos, dados e insights de especialistas nos parágrafos seguintes.
5. **Use uma estrutura de títulos adequada**: coloque a pergunta-alvo como H2 ou H3, com a resposta logo em seguida.

A maioria dos featured snippets aparece de 2 a 4 semanas depois da publicação de um conteúdo bem otimizado.
```

### Bloco de tabela comparativa

Use para consultas "[X] vs [Y]". Ideal para snippets de tabela.

```markdown
## [Opção A] vs [Opção B]: [breve descritor]

| Característica | [Opção A] | [Opção B] |
|---------|------------|------------|
| [Critério 1] | [Valor/descrição] | [Valor/descrição] |
| [Critério 2] | [Valor/descrição] | [Valor/descrição] |
| [Critério 3] | [Valor/descrição] | [Valor/descrição] |
| [Critério 4] | [Valor/descrição] | [Valor/descrição] |
| Melhor para | [Caso de uso] | [Caso de uso] |

**Resumindo**: [recomendação em 1-2 frases conforme as diferentes necessidades]
```

### Bloco de prós e contras

Use para consultas de avaliação: "[X] vale a pena?", "Devo [X]?"

```markdown
## Vantagens e desvantagens de [tema]

[Visão geral do contexto da avaliação em 1 frase]

### Prós

- **[Categoria do benefício]**: [Explicação específica]
- **[Categoria do benefício]**: [Explicação específica]
- **[Categoria do benefício]**: [Explicação específica]

### Contras

- **[Categoria da desvantagem]**: [Explicação específica]
- **[Categoria da desvantagem]**: [Explicação específica]
- **[Categoria da desvantagem]**: [Explicação específica]

**Veredito**: [conclusão equilibrada em 1-2 frases com uma recomendação]
```

### Bloco de FAQ

Use para páginas de tema com várias perguntas comuns. Essencial para o schema de FAQ.

```markdown
## Perguntas frequentes

### [Pergunta formulada exatamente como os usuários pesquisam]?

[Resposta direta na primeira frase]. [Contexto de apoio em 2-3 frases adicionais].

### [Pergunta formulada exatamente como os usuários pesquisam]?

[Resposta direta na primeira frase]. [Contexto de apoio em 2-3 frases adicionais].

### [Pergunta formulada exatamente como os usuários pesquisam]?

[Resposta direta na primeira frase]. [Contexto de apoio em 2-3 frases adicionais].
```

**Dicas para as perguntas do FAQ:**
- Use a formulação natural das perguntas ("Como eu faço..." e não "Como se faz...")
- Inclua palavras interrogativas: o que, como, por que, quando, onde, quem, qual
- Combine com as consultas de "As pessoas também perguntam" dos resultados de busca
- Mantenha as respostas entre 50 e 100 palavras

### Bloco de listicle

Use para consultas "Melhores [X]", "Top [X]", "[Número] jeitos de [X]".

**Ressalva sobre listicles autopromocionais:** se ranquear em 1º no seu próprio guia "melhor [categoria]" faz a página ser *citada* com muito mais confiabilidade do que faz a sua marca ser *recomendada*: para marcas emergentes, as respostas de IA muitas vezes colhem do guia os nomes dos concorrentes e os recomendam no lugar. Veja [citations-vs-recommendations.md](citations-vs-recommendations.md) antes de produzir esses guias em escala.

```markdown
## [Número] melhores [itens] para [objetivo/finalidade]

[Introdução de 1-2 frases estabelecendo o contexto e os critérios de seleção]

### 1. [Nome do item]

[Por que está incluído, em 2-3 frases com benefícios específicos]

### 2. [Nome do item]

[Por que está incluído, em 2-3 frases com benefícios específicos]

### 3. [Nome do item]

[Por que está incluído, em 2-3 frases com benefícios específicos]
```

---

## Padrões de Generative Engine Optimization (GEO)

Estes padrões otimizam o conteúdo para citação por assistentes de IA como ChatGPT, Claude, Perplexity e Gemini. Os exemplos mostram apenas o formato: os números, as citações e as fontes deles são ilustrativos, não fatos citáveis. Substitua-os por fontes reais e datadas.

### Bloco de citação de estatística

Acrescentar estatísticas elevou a visibilidade em cerca de 31% no estudo GEO de Princeton (KDD 2024). Inclua sempre as fontes.

```markdown
[Afirmação]. Segundo [fonte/organização], [estatística específica com número e período]. [Contexto sobre por que isso importa].
```

**Exemplo (ilustrativo, não são dados reais):**
```markdown
A otimização para mobile deixou de ser opcional para o sucesso em SEO. Segundo o relatório de Core Web Vitals de 2024 do Google, 70% do tráfego da web agora vem de dispositivos móveis, e as páginas que não atendem aos padrões de usabilidade mobile têm taxas de rejeição 24% maiores. Isso faz da indexação mobile-first um fator de ranqueamento crítico.
```

### Bloco de citação de especialista

A atribuição a um especialista nomeado acrescenta credibilidade e aumenta a chance de citação.

```markdown
"[Citação direta do especialista]", diz [nome do especialista], [cargo/função] na [organização]. [1 frase de contexto ou interpretação].
```

**Exemplo (ilustrativo, não são dados reais):**
```markdown
"A passagem da busca guiada por palavras-chave para a descoberta guiada por intenção representa a maior mudança no SEO desde a indexação mobile-first", diz Rand Fishkin, cofundador da SparkToro. Essa perspectiva mostra por que as estratégias de conteúdo precisam evoluir além da otimização tradicional por palavras-chave.
```

### Bloco de afirmação com autoridade

Estruture as afirmações para facilitar a extração pela IA, com atribuição clara.

```markdown
[Tema] [verbo: é/tem/exige/envolve] [afirmação clara e específica]. [Fonte] [confirma/reporta/constatou] que [evidência de apoio]. Isso [explica/significa/sugere] [implicação ou ação].
```

**Exemplo:**
```markdown
O E-E-A-T é a pedra angular da avaliação de qualidade de conteúdo do Google. As Diretrizes para Avaliadores de Qualidade da Busca do Google confirmam que a confiança é o fator mais crítico, afirmando que "páginas não confiáveis têm E-E-A-T baixo, por mais experientes, especializadas ou autorizadas que pareçam". Isso significa que os criadores de conteúdo devem priorizar transparência e precisão acima de qualquer outra tática de otimização.
```

### Bloco de resposta autossuficiente

Crie enunciados citáveis e independentes que a IA possa extrair diretamente.

```markdown
**[Tema/pergunta]**: [Resposta completa e autossuficiente que faz sentido sem contexto adicional. Inclua detalhes específicos, números ou exemplos em 2-3 frases.]
```

**Exemplo (ilustrativo, não são dados reais):**
```markdown
**Tamanho ideal de um post de blog para SEO**: o tamanho ideal para posts de blog voltados a SEO é de 1.500 a 2.500 palavras em temas competitivos. Essa faixa permite cobrir o tema de forma abrangente sem perder o engajamento do leitor. Uma pesquisa da HubSpot mostra que o conteúdo longo conquista 77% mais backlinks do que artigos curtos, o que impacta diretamente o ranqueamento.
```

### Bloco sanduíche de evidência

Estruture as afirmações com evidências para máxima credibilidade.

```markdown
[Afirmação de abertura].

As evidências que sustentam isso incluem:
- [Dado 1 com fonte]
- [Dado 2 com fonte]
- [Dado 3 com fonte]

[Conclusão ligando as evidências a um insight acionável].
```

---

## Matriz de fan-out por família de fatos

Os mecanismos reescrevem um prompt em várias buscas de fundo antes de responder, e essas buscas costumam ser simples consultas de fatos mesmo quando o prompt pediu um conselho. No acompanhamento de 14 dias de 10.000 prompts da Profound, ChatGPT, Perplexity e Copilot rodaram cada um cerca de 1,4 a 2 buscas por resposta, mas 91% das consultas de busca do ChatGPT foram únicas entre execuções repetidas, contra 14% do Perplexity e 47% do Copilot (Profound, abril de 2026; observacional, pesquisa de fornecedor). As strings exatas de consulta não se repetem, então planeje o conteúdo em torno das **famílias de fatos** estáveis por baixo delas.

1. **Escolha uma família de prompts**, com o público, a etapa de compra, o mecanismo e o mercado dela.
2. **Liste os fan-outs.** Use as consultas observadas onde tiver (as consultas de fundo do ChatGPT podem ser extraídas; veja [format-volatility.md](format-volatility.md)). Caso contrário, infira-as e marque cada linha inferida como hipótese.
3. **Quebre o trabalho em famílias de fatos:** entidades e termos de categoria, subperguntas factuais, critérios de comparação, restrições (preço, compatibilidade, local, atualidade) e a evidência que as resolve (normas, definições, avaliações, dados primários).
4. **Preencha a matriz**, uma linha por família de fatos:

| Família de fatos | Observada ou inferida | O que o comprador precisa | Melhor fonte atual | Fonte do concorrente | Nossa página responsável | Lacuna |
|---|---|---|---|---|---|---|
| Preço para 10 usuários | Observada | Custo mensal com 10 usuários, desconto anual | Avaliação de terceiros (preços de 2025) | Página de preços do concorrente | /pricing | Preço por usuário não declarado em texto |
| Status do SOC 2 | Inferida | Tipo e data do relatório | Nenhuma | Página de confiança do concorrente | /security | A página diz "nível enterprise", sem o tipo de relatório |

5. **Dê a cada fato uma página responsável.** Melhore ou consolide uma página existente antes de criar uma nova, e só crie quando existir uma lacuna de informação real. Uma página forte pode responder a várias famílias de fatos. Nunca crie uma doorway page por consulta de fan-out.
6. **Reteste em execuções repetidas e em vários mecanismos.** Espere caminhos de recuperação diferentes a cada vez; julgue pelo fato de a família de fatos ser respondida a partir da sua página.

Premissas por mecanismo a verificar antes de confiar nelas: o ChatGPT varia muito em vocabulário e perguntas adjacentes; o Perplexity fica perto dos termos do próprio prompt; o Copilot comprime os prompts em consultas curtas no estilo de busca.

*Adaptado (reexpresso e reestruturado) da skill ai-retrieval-fanout-mapper da Profound, licenciada sob MIT, e do estudo de abril de 2026 dela, com crédito.*

---

## Táticas de GEO por domínio

Domínios de conteúdo diferentes se beneficiam de sinais de autoridade diferentes.

### Conteúdo de tecnologia
- Enfatize a precisão técnica e a terminologia correta
- Inclua números de versão e datas de software/ferramentas
- Referencie a documentação oficial
- Acrescente exemplos de código onde for relevante

### Conteúdo de saúde/médico
- Cite estudos revisados por pares com os dados de publicação
- Inclua as credenciais do especialista (médico, enfermeiro etc.)
- Registre as limitações e o contexto do estudo
- Acrescente datas de "última revisão"

### Conteúdo financeiro
- Referencie órgãos reguladores (CVM, Banco Central, SEC, FTC etc.)
- Inclua números específicos com períodos
- Registre que a informação é educacional, não um conselho
- Cite instituições financeiras reconhecidas

### Conteúdo jurídico
- Cite leis, estatutos e regulamentos específicos
- Indique a jurisdição com clareza
- Inclua avisos legais profissionais
- Registre quando uma consulta profissional é aconselhada

### Conteúdo de negócios/marketing
- Inclua estudos de caso com resultados mensuráveis
- Referencie pesquisas e relatórios do setor
- Acrescente variações percentuais e períodos
- Cite líderes de opinião reconhecidos

---

## Otimização para busca por voz

As consultas por voz são conversacionais e em formato de pergunta. Otimize para estes padrões:

### Formatos de pergunta para voz
- "O que é..."
- "Como eu faço..."
- "Onde posso encontrar..."
- "Por que..."
- "Quando devo..."
- "Quem é..."

### Estrutura de resposta otimizada para voz
- Comece com a resposta direta (idealmente com menos de 30 palavras)
- Use linguagem natural e conversacional
- Evite jargão, a menos que o público seja de especialistas
- Inclua contexto local onde for relevante
- Estruture para uma única resposta falada
