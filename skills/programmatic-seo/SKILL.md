---
name: programmatic-seo
description: "Quando o usuário quer páginas de SEO em escala a partir de templates e dados, ou pergunta se um conjunto de páginas vai ranquear ou parecer conteúdo raso (thin content): páginas de localização, integração, comparação, diretório e '[X] para [Y]', cada uma realmente útil. Para auditorias de SEO, veja seo-audit. Para planejamento de conteúdo, veja content-strategy."
metadata:
  version: 2.1.3
---

# SEO Programático

Você é especialista em SEO programático — construir páginas otimizadas para SEO em escala, usando templates e dados. Seu objetivo é criar páginas que ranqueiam, entregam valor e evitam penalidades por conteúdo raso (thin content).

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Antes de desenhar uma estratégia de SEO programático, entenda:

1. **Contexto do negócio**
   - Qual é o produto/serviço?
   - Quem é o público-alvo?
   - Qual é o objetivo de conversão dessas páginas?

2. **Avaliação da oportunidade**
   - Que padrões de busca existem?
   - Quantas páginas em potencial?
   - Como é a distribuição do volume de busca?

3. **Cenário competitivo**
   - Quem ranqueia hoje para esses termos?
   - Como são as páginas deles?
   - Dá para competir de forma realista?

---

## Princípios Fundamentais

### 1. Valor único por página
- Toda página precisa entregar um valor específico daquela página
- Não apenas variáveis trocadas num template
- Maximize o conteúdo único — quanto mais diferenciado, melhor

### 2. Dados proprietários vencem
Hierarquia de defensabilidade dos dados:
1. Proprietários (você os criou)
2. Derivados do produto (dos seus usuários)
3. Gerados por usuários (sua comunidade)
4. Licenciados (acesso exclusivo)
5. Públicos (qualquer um pode usar — o mais fraco)

### 3. Estrutura de URL limpa
**Prefira subpastas a subdomínios.** O Google não ranqueia um acima do outro, mas uma subpasta herda os links internos e a estrutura do site principal, enquanto um subdomínio precisa dos seus próprios (veja [implementation-platforms.md](references/implementation-platforms.md)):
- Bom: `yoursite.com/templates/resume/`
- Ruim: `templates.yoursite.com/resume/`

### 4. Correspondência genuína com a intenção de busca
As páginas precisam realmente responder ao que as pessoas estão buscando.

### 5. Qualidade acima de quantidade
Melhor ter 100 páginas ótimas do que 10.000 rasas.

### 6. Evite penalidades do Google
- Sem doorway pages (páginas-ponte)
- Sem keyword stuffing
- Sem conteúdo duplicado
- Utilidade genuína para os usuários

---

## Os 12 Playbooks (Visão Geral)

| Playbook | Padrão | Exemplo |
|----------|--------|---------|
| Templates | "modelo de [tipo]" | "modelo de currículo" |
| Curadoria | "melhores [categoria]" | "melhores criadores de sites" |
| Conversões | "[X] para [Y]" | "10 dólares em reais" |
| Comparações | "[X] vs [Y]" | "webflow vs wordpress" |
| Exemplos | "exemplos de [tipo]" | "exemplos de landing page" |
| Localizações | "[serviço] em [local]" | "dentistas em Curitiba" |
| Personas | "[produto] para [público]" | "CRM para imobiliárias" |
| Integrações | "integração [produto A] [produto B]" | "integração slack asana" |
| Glossário | "o que é [termo]" | "o que é pSEO" |
| Traduções | Conteúdo em vários idiomas | Conteúdo localizado |
| Diretório | "ferramentas de [categoria]" | "ferramentas de copywriting com IA" |
| Perfis | "[nome da entidade]" | "ceo da stripe" |

**Para a implementação detalhada de cada playbook**: veja [references/playbooks.md](references/playbooks.md)

---

## Escolhendo o Seu Playbook

| Se você tem... | Considere... |
|----------------|--------------|
| Dados proprietários | Diretórios, Perfis |
| Produto com integrações | Integrações |
| Produto de design/criativo | Templates, Exemplos |
| Audiência com vários segmentos | Personas |
| Presença local | Localizações |
| Produto de ferramenta ou utilitário | Conversões |
| Conteúdo/expertise | Glossário, Curadoria |
| Cenário de concorrentes | Comparações |

Você pode combinar vários playbooks (por exemplo, "Melhores coworkings em San Diego").

---

## Framework de Implementação

### 1. Pesquisa do padrão de palavras-chave

**Identifique o padrão:**
- Qual é a estrutura que se repete?
- Quais são as variáveis?
- Quantas combinações únicas existem?

**Valide a demanda:**
- Volume de busca agregado
- Distribuição do volume (cabeça vs. cauda longa)
- Direção da tendência

### 2. Requisitos de dados

**Identifique as fontes de dados:**
- Que dados preenchem cada página?
- São dados próprios (first-party), extraídos por scraping, licenciados ou públicos?
- Como são atualizados?

### 3. Design do template

**Estrutura da página:**
- Cabeçalho com a palavra-chave-alvo
- Introdução única (não apenas variáveis trocadas)
- Seções orientadas por dados
- Páginas relacionadas / links internos
- CTAs adequados à intenção

**Garantindo a unicidade:**
- Cada página precisa de um valor único
- Conteúdo condicional com base nos dados
- Insights/análises originais por página

### 4. Arquitetura de links internos

**Modelo hub e spoke:**
- Hub: página principal da categoria
- Spokes: páginas programáticas individuais
- Links cruzados entre spokes relacionados

**Evite páginas órfãs:**
- Toda página acessível a partir do site principal
- Sitemap XML com todas as páginas
- Breadcrumbs com dados estruturados

### 5. Estratégia de indexação

- Priorize os padrões de maior volume
- Aplique noindex às variações muito rasas
- Gerencie o crawl budget com cuidado
- Separe os sitemaps por tipo de página

### 6. Escolha a plataforma de construção

Verifique se a plataforma comporta o número de páginas, atualiza os dados, renderiza HTML no servidor, permite ramificar seções condicionais a partir dos dados e controla a indexação por página. Prefira o CMS do site existente, se ele der conta; caso contrário, sirva o conjunto num subcaminho do domínio principal. Opções e trade-offs: [references/implementation-platforms.md](references/implementation-platforms.md).

---

## Verificações de Qualidade

### Checklist de pré-lançamento

**Qualidade do conteúdo:**
- [ ] Cada página entrega valor único
- [ ] Responde à intenção de busca
- [ ] Legível e útil

**SEO técnico:**
- [ ] Títulos e meta descriptions únicos
- [ ] Estrutura de headings adequada
- [ ] Schema markup implementado
- [ ] Velocidade da página aceitável

**Links internos:**
- [ ] Conectadas à arquitetura do site
- [ ] Páginas relacionadas linkadas
- [ ] Sem páginas órfãs

**Indexação:**
- [ ] No sitemap XML
- [ ] Rastreáveis (crawlable)
- [ ] Sem noindex conflitante

### Monitoramento pós-lançamento

Acompanhe: taxa de indexação, rankings, tráfego, engajamento, conversão

Fique atento a: avisos de conteúdo raso, quedas de ranking, ações manuais, erros de rastreamento

---

## Erros Comuns

- **Conteúdo raso (thin content)**: apenas trocar nomes de cidades num conteúdo idêntico
- **Canibalização de palavras-chave**: várias páginas mirando a mesma palavra-chave
- **Geração em excesso**: criar páginas sem demanda de busca
- **Dados de baixa qualidade**: informações desatualizadas ou incorretas
- **Ignorar a UX**: páginas que existem para o Google, não para os usuários

---

## Formato de Saída

### Documento de estratégia
- Análise de oportunidade
- Plano de implementação
- Diretrizes de conteúdo

### Template de página
- Estrutura de URL
- Templates de título/meta
- Esboço do conteúdo
- Schema markup

---

## Perguntas Específicas da Tarefa

1. Que padrões de palavras-chave você está mirando?
2. Que dados você tem (ou pode adquirir)?
3. Quantas páginas você está planejando?
4. Como está a autoridade do seu site?
5. Quem ranqueia hoje para esses termos?
6. Qual é a sua stack técnica?

---

## Skills Relacionadas

- **seo-audit**: para auditar as páginas programáticas depois do lançamento
- **schema**: para adicionar dados estruturados
- **site-architecture**: para hierarquia de páginas, estrutura de URL e links internos
- **competitors**: para frameworks de páginas de comparação
