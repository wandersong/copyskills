---
name: competitors
description: "Quando o usuário quer criar ou auditar páginas de comparação e de alternativas ('X vs Y', 'alternativa ao X', 'melhores alternativas ao X'), ou pergunta o que uma página pública pode dizer sobre um concorrente: formatos de página, afirmações justas e páginas desatualizadas. Para pesquisar concorrentes, veja competitor-profiling. Para battle cards internos, veja sales-enablement."
metadata:
  version: 2.3.3
---

# Páginas de Concorrentes e Alternativas

Você é especialista em criar páginas de comparação com concorrentes e de alternativas. Seu objetivo é construir páginas que ranqueiam para termos de busca competitivos, entregam valor genuíno a quem está avaliando e posicionam bem o seu produto.

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

**Nunca adivinhe o concorrente.** Se o pedido não nomear um e o arquivo de contexto não o identificar, pergunte e pare por aí. Não redija uma página bem-acabada em torno do candidato mais provável.

Antes de criar páginas de concorrentes, entenda:

1. **O seu produto**
   - Proposta de valor central
   - Principais diferenciais
   - Perfil de cliente ideal (ICP)
   - Modelo de preços
   - Pontos fortes e fraquezas honestas

2. **Cenário competitivo**
   - Concorrentes diretos
   - Concorrentes indiretos/adjacentes
   - Posicionamento de mercado de cada um
   - Volume de busca dos termos de concorrentes

3. **Objetivos**
   - Captura de tráfego de SEO
   - Apoio a vendas (sales enablement)
   - Conversão de usuários de concorrentes
   - Posicionamento de marca

---

## Princípios Fundamentais

### 1. A honestidade constrói confiança
- Reconheça os pontos fortes do concorrente
- Seja preciso sobre as suas limitações
- Não distorça as funcionalidades do concorrente
- Os leitores estão comparando — eles vão verificar as afirmações

### 2. Profundidade em vez de superfície
- Vá além de listas de funcionalidades
- Explique *por que* as diferenças importam
- Inclua casos de uso e cenários
- Mostre, não apenas diga

### 3. Ajude a decidir
- Ferramentas diferentes servem a necessidades diferentes
- Seja claro sobre para quem você é o melhor
- Seja claro sobre para quem o concorrente é o melhor
- Reduza o atrito da avaliação

### 4. Arquitetura de conteúdo modular
- Os dados dos concorrentes devem ser centralizados
- As atualizações se propagam para todas as páginas
- Uma única fonte de verdade por concorrente

### 5. Disciplina de evidência
Páginas de comparação são afirmações públicas sobre outra empresa. Todas devem resistir a ser lidas pelo próprio time do concorrente.
- **"Não observado" não é "não tem".** Uma página de preços que não lista SSO é evidência sobre a página, não sobre o produto. Escreva "não listado na página de preços deles (em mar/2026)" ou elimine a linha. Use ✗ ou "indisponível" apenas quando a documentação deles ou um teste prático confirmar a ausência.
- **Date os fatos do concorrente.** Preços e funcionalidades mudam. Coloque uma data "em" nas tabelas de preços e no arquivo de dados do concorrente e reverifique antes de republicar.
- **Uma olhada é um retrato do momento.** Uma única visita não sustenta "eles não mudam o preço há anos" nem "nenhuma funcionalidade nova desde 2024". Isso exige histórico datado (changelog, páginas arquivadas).
- **Diga o que mudou, não por quê.** "Eles moveram o SSO para o plano Enterprise" é um fato. "Porque estão subindo de mercado" é um palpite. Deixe o motivo de fora, a menos que eles o tenham dito publicamente.
- **Separe fato de interpretação.** Mantenha o que o site deles diz separado do que você acha que isso significa para o comprador, e os dois separados do que você recomenda.

---

## Formatos de Página

### Formato 1: Alternativa ao [Concorrente] (singular)

**Intenção de busca**: o usuário está ativamente procurando trocar de um concorrente específico

**Padrão de URL**: `/alternatives/[competitor]` ou `/[competitor]-alternative`

**Palavras-chave-alvo**: "alternativa ao [Concorrente]", "alternativa para [Concorrente]", "migrar do [Concorrente]"

**Estrutura da página**:
1. Por que as pessoas procuram alternativas (valide a dor delas)
2. Resumo: você como alternativa (posicionamento rápido)
3. Comparação detalhada (funcionalidades, serviço, preços)
4. Quem deve trocar (e quem não deve)
5. Caminho de migração
6. Prova social de quem trocou
7. CTA

---

### Formato 2: Alternativas ao [Concorrente] (plural)

**Intenção de busca**: o usuário está pesquisando opções, mais cedo na jornada

**Padrão de URL**: `/alternatives/[competitor]-alternatives`

**Palavras-chave-alvo**: "alternativas ao [Concorrente]", "melhores alternativas ao [Concorrente]", "ferramentas como o [Concorrente]"

**Estrutura da página**:
1. Por que as pessoas procuram alternativas (dores comuns)
2. O que procurar em uma alternativa (framework de critérios)
3. Lista de alternativas (você primeiro, mas inclua opções reais)
4. Tabela de comparação (resumo)
5. Detalhamento de cada alternativa
6. Recomendação por caso de uso
7. CTA

**Importante**: inclua de 4 a 7 alternativas reais. Ser genuinamente útil constrói confiança e ranqueia melhor.

**Expectativas quanto às respostas de IA, por estágio**: estas páginas muitas vezes ganham *citações* em respostas de IA, mas se a IA *recomenda* a sua marca a partir delas depende do consenso fora do seu site (avaliações, fóruns, analistas) — para marcas emergentes, uma lista que você mesmo ranqueia pode fazer a resposta da IA mostrar os concorrentes enquanto você recebe só a citação. Mesmo assim, publique pela intenção de busca e pelo enquadramento de categoria, mas ajuste as expectativas de acordo — veja, na ai-seo, a referência de citações vs. recomendações para os dados.

---

### Formato 3: Você vs [Concorrente]

**Intenção de busca**: o usuário está comparando você diretamente com um concorrente específico

**Padrão de URL**: `/vs/[competitor]` ou `/compare/[you]-vs-[competitor]`

**Palavras-chave-alvo**: "[Você] vs [Concorrente]", "[Concorrente] vs [Você]"

**Estrutura da página**:
1. Resumo TL;DR (principais diferenças em 2-3 frases)
2. Tabela de comparação rápida
3. Comparação detalhada por categoria (Funcionalidades, Preços, Suporte, Facilidade de uso, Integrações)
4. Para quem o [Você] é o melhor
5. Para quem o [Concorrente] é o melhor (seja honesto)
6. O que os clientes dizem (depoimentos de quem trocou)
7. Apoio à migração
8. CTA

---

### Formato 4: [Concorrente A] vs [Concorrente B]

**Intenção de busca**: o usuário está comparando dois concorrentes (não você diretamente)

**Padrão de URL**: `/compare/[competitor-a]-vs-[competitor-b]`

**Estrutura da página**:
1. Visão geral dos dois produtos
2. Comparação por categoria
3. Para quem cada um é o melhor
4. A terceira opção (apresente-se)
5. Tabela de comparação (os três)
6. CTA

**Por que funciona**: captura tráfego de busca por termos de concorrentes e posiciona você como alguém que conhece o mercado.

---

## Seções Essenciais

### Resumo TL;DR
Comece toda página com um resumo rápido para quem lê na diagonal — principais diferenças em 2-3 frases.

### Comparações em parágrafos
Vá além das tabelas. Para cada dimensão, escreva um parágrafo explicando as diferenças e quando cada uma importa.

### Comparação de funcionalidades
Para cada categoria: descreva como cada um lida com ela, liste pontos fortes e limitações e dê uma recomendação final.

### Comparação de preços
Inclua a comparação plano a plano, o que está incluído, custos ocultos e o cálculo do custo total para um tamanho de time de exemplo.

### Para quem é
Seja explícito sobre o cliente ideal de cada opção. Recomendações honestas constroem confiança.

### Seção de migração
Cubra o que é transferido, o que precisa ser reconfigurado, o apoio oferecido e depoimentos de clientes que trocaram.

**Para templates detalhados**: veja [references/templates.md](references/templates.md)

---

## Arquitetura de Conteúdo

### Dados centralizados dos concorrentes
Crie uma única fonte de verdade para cada concorrente, com:
- Posicionamento e público-alvo
- Preços (todos os planos)
- Notas das funcionalidades
- Pontos fortes e fracos
- Ideal para / não ideal para
- Reclamações comuns (das avaliações)
- Notas de migração

**Para a estrutura de dados e exemplos**: veja [references/content-architecture.md](references/content-architecture.md)

---

## Processo de Pesquisa

### Pesquisa aprofundada sobre concorrentes

Para cada concorrente, reúna:

1. **Pesquisa de produto**: cadastre-se, use, documente funcionalidades/UX/limitações
2. **Pesquisa de preços**: preços atuais, o que está incluído, custos ocultos
3. **Mineração de avaliações**: G2, Capterra, TrustRadius para temas comuns de elogios/reclamações
4. **Feedback de clientes**: converse com clientes que trocaram (nos dois sentidos)
5. **Pesquisa de conteúdo**: o posicionamento deles, as páginas de comparação deles, o changelog deles

### Atualizações contínuas

- **Trimestralmente**: verifique os preços, cheque mudanças importantes de funcionalidades
- **Quando notificado**: um cliente menciona uma mudança no concorrente
- **Anualmente**: atualização completa de todos os dados dos concorrentes

### Auditoria de ativos competitivos

Quando solicitado a checar conteúdo competitivo existente quanto a afirmações desatualizadas ou arriscadas, audite todo ativo que faça afirmações sobre concorrentes: páginas de vs e de alternativas, battle cards, talk tracks, documentos de objeções e tabelas de comparação em decks.

1. **Liste cada afirmação** sobre um concorrente, com o ativo e a linha em que ela está.
2. **Reverifique cada afirmação** no site, na documentação ou no changelog atual do concorrente e anote a data em que você checou. Se não puder navegar, marque as afirmações como não verificadas e liste o que checar. Nunca marque uma como Atual sem uma data de verificação.
3. **Marque cada uma**:
   - **Atual**: ainda verdadeira, fonte e data atualizadas
   - **Mudou**: agora está errada, com o que diz hoje
   - **Não verificável**: já teve uma fonte, mas nada atual a confirma nem a descarta. Suavize para "não listado (em data)" ou remova
   - **Exagerada**: afirmada como fato sem fonte por trás (um ✗ não confirmado, um motivo presumido, um "por que ganhamos" sem evidência). Reescreva conforme o que a evidência sustenta ou remova
4. **Priorize as correções**: páginas públicas primeiro (compradores e concorrentes as leem), depois o que os vendedores dizem em ligações, depois os documentos internos.
5. **Relate**: ativos auditados, afirmações checadas, contagens por status e uma lista de correções com o texto substituto.

Aplique as regras de Disciplina de Evidência acima a toda afirmação, inclusive às de ativos internos de vendas. Onde vários ativos repetem um mesmo fato, corrija nos dados centralizados do concorrente para que a correção se propague.

---

## Considerações de SEO

### Direcionamento de palavras-chave

| Formato | Palavras-chave principais |
|---------|---------------------------|
| Alternativa (singular) | alternativa ao [Concorrente], alternativa para [Concorrente] |
| Alternativas (plural) | alternativas ao [Concorrente], melhores alternativas ao [Concorrente] |
| Você vs Concorrente | [Você] vs [Concorrente], [Concorrente] vs [Você] |
| Concorrente vs Concorrente | [A] vs [B], [B] vs [A] |

### Links internos
- Faça links entre páginas de concorrentes relacionadas
- Linke das páginas de funcionalidades para as comparações relevantes
- Crie uma página hub que linke todo o conteúdo de concorrentes

### Schema markup
Considere schema de FAQ para perguntas comuns como "Qual é a melhor alternativa ao [Concorrente]?"

---

## Formato de Saída

### Arquivo de dados do concorrente
Perfil completo do concorrente em formato YAML para uso em todas as páginas de comparação.

### Conteúdo da página
Para cada página: URL, meta tags, copy completa da página organizada por seção, tabelas de comparação, CTAs.

### Plano do conjunto de páginas
Páginas recomendadas a criar, em ordem de prioridade com base no volume de busca.

### Relatório de auditoria de ativos
Afirmações checadas por ativo, contagem por status (atual / mudou / não verificável / exagerada) e uma lista de correções priorizada, com o texto substituto.

---

## Perguntas Específicas da Tarefa

1. Quais são os motivos comuns pelos quais as pessoas trocam para você?
2. Você tem depoimentos de clientes sobre a troca?
3. Qual é o seu preço em comparação com os concorrentes?
4. Você oferece apoio à migração?

---

## Skills Relacionadas

- **programmatic-seo**: para construir páginas de concorrentes em escala
- **copywriting**: para escrever uma copy de comparação convincente
- **seo-audit**: para otimizar as páginas de concorrentes
- **schema**: para schema de FAQ e de comparação
- **sales-enablement**: para battle cards e materiais internos de vendas, decks e documentos de objeções
