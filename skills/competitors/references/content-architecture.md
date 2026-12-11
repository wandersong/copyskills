# Arquitetura de Conteúdo para Páginas de Concorrentes

Como estruturar e manter os dados dos concorrentes para páginas de comparação escaláveis.

## Conteúdo
- Dados Centralizados dos Concorrentes
- Template de Dados do Concorrente
- Dados do Seu Produto
- Geração de Páginas
- Estrutura das Páginas de Índice (índice de alternativas, índice de comparações vs, boas práticas de páginas de índice)
- Navegação no Rodapé

## Dados Centralizados dos Concorrentes

Crie uma única fonte de verdade para cada concorrente:

```
competitor_data/
├── notion.md
├── airtable.md
├── monday.md
└── ...
```

---

## Template de Dados do Concorrente

Documente, por concorrente:

```yaml
name: Notion
website: notion.so
tagline: "The all-in-one workspace"
founded: 2016
headquarters: San Francisco

# Posicionamento
primary_use_case: "docs + bancos de dados leves"
target_audience: "times que querem um workspace flexível"
market_position: "premium, rico em funcionalidades"

# Procedência (reverifique antes de republicar)
last_verified: 2026-03-14
sources:
  pricing: notion.so/pricing
  features: notion.so/help + teste prático

# Preços
pricing_model: per-seat
free_tier: true
free_tier_limits: "blocos limitados, 1 usuário"
starter_price: $8/user/month
business_price: $15/user/month
enterprise: custom

# Funcionalidades (dê nota de 1 a 5 ou descreva)
features:
  documents: 5
  databases: 4
  project_management: 3
  collaboration: 4
  integrations: 3
  mobile_app: 3
  offline_mode: 2
  api: 4

# Pontos fortes (seja honesto)
strengths:
  - Extremamente flexível e personalizável
  - Interface bonita e moderna
  - Forte ecossistema de templates
  - Comunidade ativa

# Pontos fracos (seja justo)
weaknesses:
  - Pode ficar lento com bancos de dados grandes
  - Curva de aprendizado para funcionalidades avançadas
  - Automações limitadas em comparação com ferramentas dedicadas
  - O modo offline é limitado

# Ideal para
best_for:
  - Times que querem um workspace tudo-em-um
  - Fluxos de trabalho com muito conteúdo
  - Times que priorizam documentação
  - Startups e times pequenos

# Não ideal para
not_ideal_for:
  - Necessidades complexas de gestão de projetos
  - Bancos de dados grandes (milhares de linhas)
  - Times que precisam de um offline robusto
  - Empresas enterprise com compliance rigoroso

# Reclamações comuns (das avaliações)
common_complaints:
  - "Fica lento com muito conteúdo"
  - "É difícil achar as coisas conforme o workspace cresce"
  - "O app mobile é desajeitado"

# Notas de migração
migration_from:
  difficulty: medium
  data_export: "Markdown, CSV, HTML"
  what_transfers: "Páginas, bancos de dados"
  what_doesnt: "Automações, configuração de integrações"
  time_estimate: "1-3 dias para um time pequeno"
```

---

## Dados do Seu Produto

A mesma estrutura para você mesmo — seja honesto:

```yaml
name: [Seu Produto]
# ... mesmos campos

strengths:
  - [Seus pontos fortes reais]

weaknesses:
  - [Suas fraquezas honestas]

best_for:
  - [Seus clientes ideais]

not_ideal_for:
  - [Quem deveria usar outra coisa]
```

---

## Geração de Páginas

Cada página puxa dos dados centralizados:

- **Página Alternativa ao [Concorrente]**: puxa os dados do concorrente + os seus
- **Página Alternativas ao [Concorrente]**: puxa os dados do concorrente + os seus + outras alternativas
- **Página Você vs [Concorrente]**: puxa os seus dados + os do concorrente
- **Página [A] vs [B]**: puxa os dados dos dois concorrentes + os seus

**Benefícios**:
- Atualize o preço do concorrente uma vez e ele se atualiza em todo lugar
- Adicione uma nova comparação de funcionalidade uma vez e ela aparece em todas as páginas
- Precisão consistente entre as páginas
- Mais fácil de manter em escala

---

## Estrutura das Páginas de Índice

### Índice de Alternativas

**URL**: `/alternatives` ou `/alternatives/index`

**Finalidade**: lista todas as páginas "Alternativa ao [Concorrente]"

**Estrutura da página**:
1. Headline: "[Seu Produto] como Alternativa"
2. Breve introdução sobre por que as pessoas trocam para você
3. Lista de todas as páginas de alternativas, com:
   - Nome/logo do concorrente
   - Resumo de uma linha do principal diferencial frente àquele concorrente
   - Link para a comparação completa
4. Motivos comuns pelos quais as pessoas trocam (agregados)
5. CTA

**Exemplo**:
```markdown
## Conheça o [Seu Produto] como Alternativa

Quer trocar? Veja como o [Seu Produto] se compara às ferramentas que você está avaliando:

- **[Alternativa ao Notion](/alternatives/notion)** — Melhor para times que precisam de [X]
- **[Alternativa ao Airtable](/alternatives/airtable)** — Melhor para times que precisam de [Y]
- **[Alternativa ao Monday](/alternatives/monday)** — Melhor para times que precisam de [Z]
```

---

### Índice de Comparações Vs

**URL**: `/vs` ou `/compare`

**Finalidade**: lista todas as páginas "Você vs [Concorrente]" e "[A] vs [B]"

**Estrutura da página**:
1. Headline: "Compare o [Seu Produto]"
2. Seção: "[Seu Produto] vs Concorrentes" — lista de comparações diretas
3. Seção: "Comparações Frente a Frente" — lista de páginas [A] vs [B]
4. Breve nota de metodologia
5. CTA

---

### Boas Práticas das Páginas de Índice

**Mantenha-as atualizadas**: ao adicionar uma nova página de comparação, inclua-a no índice correspondente.

**Links internos**:
- Link do índice → páginas individuais
- Link das páginas individuais → de volta ao índice
- Links cruzados entre comparações relacionadas

**Valor de SEO**:
- As páginas de índice podem ranquear para termos amplos como "comparações de ferramentas de gestão de projetos"
- Passam link equity para as páginas de comparação individuais
- Ajudam os mecanismos de busca a descobrir todo o conteúdo de comparação

**Opções de ordenação**:
- Por popularidade (volume de busca)
- Em ordem alfabética
- Por categoria/caso de uso
- Por data de adição (mostra atualidade)

**Inclua nas páginas de índice**:
- Data da última atualização, para dar credibilidade
- Número de páginas/comparações disponíveis
- Filtros rápidos, se houver muitas comparações

---

## Navegação no Rodapé

O rodapé do site aparece em todas as páginas de marketing, o que o torna uma poderosa oportunidade de links internos para as páginas de concorrentes.

### Opção 1: Linkar para as páginas de índice (mínimo)

No mínimo, adicione ao rodapé links para as suas páginas de índice de comparação:

```
Rodapé
├── Compare
│   ├── Alternativas →  /alternatives
│   └── Comparações →  /vs
```

Isso garante que toda página de marketing passe link equity ao seu hub de conteúdo de comparação.

### Opção 2: Colunas no rodapé por formato (recomendado para SEO)

Para um link interno mais forte, crie colunas dedicadas no rodapé para cada formato que você construiu, linkando diretamente para os seus principais concorrentes:

```
Rodapé
├── [Produto] vs               ├── Alternativas a             ├── Compare
│   ├── vs Notion              │   ├── Alternativa ao Notion  │   ├── Notion vs Airtable
│   ├── vs Airtable            │   ├── Alternativa ao Airtable│   ├── Monday vs Asana
│   ├── vs Monday              │   ├── Alternativa ao Monday  │   ├── Notion vs Monday
│   ├── vs Asana               │   ├── Alternativa ao Asana   │   ├── ...
│   ├── vs Clickup             │   ├── Alternativa ao Clickup │   └── Ver todas →
│   ├── ...                    │   ├── ...                    │
│   └── Ver todas →            │   └── Ver todas →            │
```

**Diretrizes**:
- Inclua até 8 links por coluna (principais concorrentes por volume de busca)
- Adicione um link "Ver todas" para a página de índice completa
- Crie colunas apenas para os formatos em que você realmente construiu páginas
- Priorize os concorrentes com maior volume de busca

### Por que os links no rodapé importam

1. **Distribuição em todo o site**: os links do rodapé aparecem em todas as páginas de marketing, passando link equity de todo o seu site para o conteúdo de comparação
2. **Eficiência de rastreamento**: os mecanismos de busca descobrem rapidamente todas as páginas de comparação
3. **Descoberta pelo usuário**: visitantes que avaliam o seu produto encontram as comparações com facilidade
4. **Posicionamento competitivo**: sinaliza aos mecanismos de busca que você é um player importante do setor

### Notas de implementação

- Atualize o rodapé ao adicionar novas páginas de comparação de alta prioridade
- Mantenha o rodapé enxuto — não liste todas as comparações, apenas as principais
- Combine os títulos das colunas com a sua estrutura de URL (ex.: a coluna "vs" → URLs `/vs/`)
- Considere o mobile: as colunas podem empilhar, então ordene por prioridade
