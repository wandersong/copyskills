# Fontes de Listening: Template

Copie este arquivo para `.agents/listening-sources.md` no seu projeto (ou `.claude/listening-sources.md`) e preencha os colchetes. O Claude o lê ao rodar o [fluxo de listening](listening.md).

Apague as seções que você não usar. Mantenha este arquivo curto e atualizado: fontes desatualizadas são piores que nenhuma fonte.

## Conteúdo
- [O Que Estamos Ouvindo](#o-que-estamos-ouvindo)
- [ICP (para pontuação)](#icp-para-pontuação)
- [Contas-Alvo](#contas-alvo)
- [Palavras-Chave (sinais de intenção)](#palavras-chave-sinais-de-intenção)
- [Subreddits](#subreddits)
- [Buscas Salvas (manual / guiado por navegador)](#buscas-salvas-manual--guiado-por-navegador)
- [Não Engajar](#não-engajar)
- [Notas para o Claude](#notas-para-o-claude)

---

## O Que Estamos Ouvindo

**Marca / produto:** [Nome do seu produto]
**Categoria:** [ex.: "assistente de escrita com IA", "interface gráfica de Postgres"]
**Objetivo:** [ex.: "encontrar pessoas migrando do Notion", "engajar com fundadores de SaaS B2B de 50 a 200 funcionários"]

## ICP (para pontuação)

Usado pelo [critério de pontuação](listening.md#critério-de-pontuação) para julgar o encaixe com o ICP.

- **Cargo:** [ex.: "fundador, head de marketing, líder de marketing ops"]
- **Estágio da empresa:** [ex.: "SaaS do seed à Série B, 10 a 200 funcionários"]
- **Setor:** [ex.: "SaaS B2B, infra, devtools"]
- **Sinais de que se encaixam:** [ex.: "escreve sobre GTM, roda anúncios pagos, captou recentemente"]

---

## Contas-Alvo

Engaje com **todo** post dessas contas quando for relevante. Mantenha esta lista em no máximo 20 a 50.

### LinkedIn (guiado por navegador: use a ferramenta de navegador disponível)
- [Nome] — `linkedin.com/in/handle`
- [Nome] — `linkedin.com/in/handle`

### X / Twitter (guiado por navegador)
- [@handle]
- [@handle]

### Reddit
- u/[nome de usuário]
- u/[nome de usuário]

### Bluesky
- [handle.bsky.social]

### Blogs / Newsletters (RSS)
- [Nome] — `https://example.com/feed/`
- [Nome] — `https://example.substack.com/feed`

### Canais do YouTube (RSS)
- [Nome] — ID do canal `UCxxxxxxxx`

---

## Palavras-Chave (sinais de intenção)

Pesquise em todas as plataformas. O Claude as roda no Reddit, no HN e no Bluesky no [ciclo diário](listening.md#o-ciclo-diário-de-triagem).

### Alta intenção (alguém comparando ou migrando)
- `"alternative to [concorrente]"`
- `"looking for a [categoria] tool"`
- `"recommend a [categoria]"`
- `"switching from [concorrente]"`
- `"frustrated with [concorrente]"`

### Sinais de problema (alguém com dor)
- `"[categoria] is so [bad/hard/expensive]"`
- `"why is [categoria] [problema]"`
- `"hate [ponto de dor]"`

### Menções à marca
- `"[sua marca]"`
- `"[erro de grafia da sua marca]"`
- `"[seu domínio]"`

### Menções a concorrentes (monitore a linguagem de migração)
- `"[concorrente 1]"`
- `"[concorrente 2]"`

---

## Subreddits

Puxados pela API JSON do Reddit no ciclo diário.

- r/SaaS
- r/Entrepreneur
- r/[seu nicho, ex.: "marketing", "devtools"]
- r/[comunidade adjacente]

---

## Buscas Salvas (manual / guiado por navegador)

URLs que o Claude abre em uma ferramenta de navegador para varrer.

### LinkedIn Sales Navigator
- [Nome da busca] — `https://linkedin.com/sales/search/people?...`

### LinkedIn (comum)
- Hashtag de posts — `https://linkedin.com/feed/hashtag/yourtopic/`

### Busca avançada do X
- [Nome da busca] — `https://x.com/search?q=...&f=live`

---

## Não Engajar

Poupe-se do arrependimento.

- Contas conhecidas por ataques de má-fé: [@handle], [@handle]
- Marcas bloqueadas / concorrentes que vão tirar print: [lista]
- Assuntos a evitar: [política, [opiniões polêmicas do seu fundador], etc.]

---

## Notas para o Claude

- Quando pedirem o "top 10 de hoje", entregue no formato definido em [listening.md](listening.md#o-ciclo-diário-de-triagem)
- Para LinkedIn e X, use a ferramenta de navegador disponível com a sessão do usuário, depois da checagem de risco da conta em [listening.md](listening.md#linkedin-e-x-use-o-navegador)
- Para todo o resto, use as receitas de curl em [listening.md](listening.md#fontes-e-ferramentas-leves-receitas-de-curl)
- Janela padrão de retrospecto: 24h. O usuário pode alterar.
- Sempre pergunte antes de postar: entregue rascunhos, o usuário aprova e posta manualmente
