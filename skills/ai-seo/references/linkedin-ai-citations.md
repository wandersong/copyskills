# Conteúdo do LinkedIn que é citado pela IA

O LinkedIn é um dos domínios mais citados em consultas profissionais e B2B. Mas qual superfície do LinkedIn é citada depende muito do mecanismo, e o mix mudou bastante durante 2026. Trate todo número aqui como um retrato datado e confira os seus próprios prompts.

## Conteúdo
- Qual superfície, qual mecanismo
- Quem pode rastrear o quê
- O que torna o conteúdo do LinkedIn citável
- Durabilidade
- Riscos
- Checklist
- Fontes

---

## Qual superfície, qual mecanismo

| Mecanismo | O que cita do LinkedIn (2026) |
|---|---|
| **ChatGPT** | Passou de artigos Pulse para posts do feed. Dados da Ahrefs mostram as citações do ChatGPT a `/pulse/` caindo ~86% e a `/posts/` subindo ~74% entre maio e outubro de 2026, com uma queda geral de ~36% do LinkedIn na mudança de recuperação de meados de agosto que também atingiu o Reddit |
| **Perplexity** | A maior contagem bruta de citações do LinkedIn na amostra da OtterlyAI e na nossa extração da Ahrefs, com as páginas de empresas como a maior parcela na Ahrefs. (A Semrush, medindo a parcela de respostas que citam o LinkedIn de alguma forma, achou-a menor no Perplexity do que no ChatGPT ou no AI Mode, então o ranking depende da medida) |
| **Copilot** | Cita muito o LinkedIn e cada vez mais (as citações mais que dobraram de maio a outubro de 2026, ~6,5× as citações dele ao Reddit). Pulse e posts aparecem |
| **Google AI Overviews / AI Mode** | Posts e Pulse citados, mais páginas de empresas |
| **Gemini** | Quase nunca cita o LinkedIn (~0 em três conjuntos de dados separados). Não conte com o LinkedIn para a visibilidade no Gemini |
| **Claude** | O crawler de busca dele é permitido em artigos, posts, perfis e páginas de empresas; poucos dados de citação publicados |

**O que isso significa:**
- Publique nos dois: posts do feed para o ChatGPT, artigos longos para Perplexity, Copilot e os recursos de IA do Google.
- Mantenha a página da empresa, além dos perfis das pessoas. O Perplexity cita mais as páginas de empresas; ChatGPT e AI Mode citam principalmente membros individuais.
- Pule os artigos colaborativos (`/advice/`). Hoje, na prática, não são citados.

**Nosso retrato da Ahrefs** (citações de URLs de linkedin.com nos dados de respostas de IA da Ahrefs, extraídos em 02/10/2026; o conjunto de prompts muda com o tempo, então trate como direcional):

| Caminho | ChatGPT, 1º de maio | ChatGPT, agora | Perplexity | AI Overviews | AI Mode | Copilot | Gemini |
|---|---|---|---|---|---|---|---|
| Todo o linkedin.com | 239 mil | 185 mil | 787 mil | 352 mil | 292 mil | 154 mil (65 mil em maio) | ~0,7 mil |
| Artigos `/pulse/` | 22,7 mil | 3,3 mil | 84 mil | 43 mil | 51 mil | 23 mil | ~0 |
| `/posts/` | 17,7 mil | 30,8 mil | 133 mil | 62 mil | 55 mil | 18 mil | 0 |
| `/company/` | — | — | 474 mil | 51 mil | 41 mil | 15 mil | — |
| Perfis `/in/` | — | — | 103 mil | 12 mil | 13 mil | 15 mil | — |

---

## Quem pode rastrear o quê

O robots.txt do LinkedIn (conferido em 02/10/2026):

| Crawler | Artigos, posts, perfis, páginas de empresas |
|---|---|
| Googlebot, Bingbot | Permitido |
| OAI-SearchBot (busca do ChatGPT), Claude-SearchBot | Permitido |
| GPTBot, ChatGPT-User, ClaudeBot, Claude-User, PerplexityBot, Perplexity-User, Google-Extended, CCBot | Bloqueado |

Então ChatGPT e Claude podem citar o LinkedIn a partir dos índices de busca deles, mas os agentes ao vivo de "vá ler esta página" não conseguem buscá-lo. O Perplexity cita mais o LinkedIn apesar de os dois bots dele estarem bloqueados, presumivelmente por meio de outro índice.

**Confira os seus próprios artigos em busca de `noindex`.** O LinkedIn parece aplicar noindex a alguns artigos Pulse, segundo relatos de contas com poucos seguidores ou pouco engajamento, e só para crawlers, de modo que o autor logado nunca vê (um pequeno teste, n=3). Confira tanto a meta tag robots quanto o header `X-Robots-Tag` na resposta final, para cada crawler que importa:

```bash
URL=https://www.linkedin.com/pulse/your-article-slug
for UA in Googlebot bingbot OAI-SearchBot; do
  echo "== $UA"
  curl -sIL -A "$UA" "$URL" | grep -iE '^(HTTP/|x-robots-tag)'
  curl -sL -A "$UA" "$URL" | grep -ioE '<meta[^>]+name="(robots|googlebot|bingbot)"[^>]*>'
done
```

Um `noindex` em qualquer um dos dois lugares para um crawler significa que o índice daquele mecanismo provavelmente não carregará o artigo. Uma tag ausente não prova que ele está indexado; confirme com uma busca `site:`.

---

## O que torna o conteúdo do LinkedIn citável

**Sustentado por dados independentes:**
- **O engajamento quase não importa.** Curtidas e comentários mostram quase nenhuma correlação com a citação. O post citado mediano tem de 15 a 25 reações; 100 reações são citadas quase tanto quanto 10.000.
- **O número de seguidores importa pouco.** Autores com menos de 500 seguidores são citados, e cerca de metade das citações vem de autores com menos de 10 mil.
- **Original, não compartilhado.** Cerca de 95% dos posts citados são originais.
- **Ensine algo.** A maioria dos posts citados compartilha conhecimento ou conselhos.
- **Consistência.** Cerca de 75% dos autores de posts citados publicaram 5 ou mais vezes nas quatro semanas anteriores.
- **Tamanho.** Os artigos citados têm, na maioria, de 500 a 2.000 palavras; os posts citados, de 50 a 300 palavras.
- **Recente.** Cerca de metade do conteúdo citado tem menos de três meses.

**Modelo causal de fornecedor (Scrunch, ~4 mil posts, trate como direcional):** detalhe técnico (+77%), entidades nomeadas como ferramentas, empresas e pessoas (+33%) e um tema de nicho (+18%) elevaram a citação. Texto em negrito ou itálico Unicode (−58%) e "link nos comentários" (−31%) reduziram as citações do próprio post. O estudo é sobre o ChatGPT e também achou que o link nos comentários pode ajudar a página linkada a ser citada, então há um trade-off se o seu objetivo são citações para o seu próprio site.

**Reportado pela plataforma (guia do LinkedIn, mar/2026):** artigos de 800 a 1.200 palavras, posts de 200 a 300 palavras, publicar 2 a 3 vezes por semana. O guia também sugere que ajudam 3.000+ seguidores e 10+ comentários, o que os dados independentes acima não sustentam.

**Mecânica:**
- As primeiras palavras de um post viram o slug da URL, então coloque a frase-alvo no começo.
- Estruture os artigos como conteúdo de blog: títulos claros, uma resposta direta logo no início, números e nomes específicos.

---

## Durabilidade

- As citações podem ser duráveis para prompts específicos e de baixa concorrência. Seis artigos Pulse de uma redatora B2B foram citados em 54–86% de 28 execuções acompanhadas ao longo de ~20 semanas para um prompt de nicho (Kaleigh Moore, set/2026, anedota).
- No nível da plataforma, são voláteis. Um estudo de prompt fixo mediu a parcela do LinkedIn nas respostas de IA caindo ~65% de fev a jul de 2026, enquanto outros a mediram subindo no Perplexity nos mesmos meses. Acompanhe por mecanismo e não ponha todo o seu esforço de terceiros no LinkedIn (veja a seção de volatilidade em [agent-readiness.md](agent-readiness.md)).

---

## Riscos

- **Sem controle de canonical.** O LinkedIn define o próprio canonical nos artigos, então republicar por inteiro o seu post de blog compete com a sua própria página. Publique primeiro no seu site e depois poste uma versão adaptada (reescreva uma parte significativa) ou um resumo que linke de volta.
- **Você não é o dono.** O LinkedIn decide a indexação, pode aplicar noindex em artigos e muda formatos. Por padrão, o conteúdo de membros dos EUA pode ser usado para treinar modelos do LinkedIn e da Microsoft.
- **Ponto cego do Gemini.** A visibilidade construída no LinkedIn não se transfere para o Gemini.

---

## Checklist

- [ ] Posts do feed e artigos longos no mix, combinados com os mecanismos que importam
- [ ] Página da empresa completa e consistente com a sua página Sobre (veja [positioning-and-consensus.md](positioning-and-consensus.md))
- [ ] Frase-alvo nas primeiras palavras de um post
- [ ] Conteúdo original, específico e técnico com entidades nomeadas; sem negrito Unicode; decida de forma deliberada onde o link vai (no post ajuda o post, nos comentários pode ajudar o destino)
- [ ] Artigos conferidos quanto a `noindex` de crawlers
- [ ] Posts de blog publicados primeiro no seu próprio site; a versão do LinkedIn adaptada, não duplicada
- [ ] Citações acompanhadas por mecanismo, reconferidas mensalmente

---

## Fontes

Todas datadas; a maioria são estudos de fornecedores que rodam os próprios trackers, então nenhuma é totalmente neutra.

- Profound, LinkedIn como domínio mais citado em consultas profissionais (mar/2026): https://www.tryprofound.com/blog/linkedin-is-the-most-cited-domain-for-professional-queries-in-ai-search
- Semrush, estudo de visibilidade do LinkedIn em IA, 325 mil prompts (mar/2026): https://www.semrush.com/blog/linkedin-ai-visibility-study/
- OtterlyAI, estudo de citações do LinkedIn na busca por IA, 1,31 milhão de citações (jun/2026): https://otterly.ai/blog/linkedin-ai-search-citations-study/
- Cloro, artigos vs posts do LinkedIn (ago–set/2026): https://cloro.dev/blog/linkedin-articles-vs-posts/
- Goodie, estudo de citações de IA em mídias sociais (set/2026): https://higoodie.com/blog/social-media-ai-citations-study-2026/
- Scrunch, posts do LinkedIn e citações do ChatGPT (mai/2026): https://scrunch.com/blog/linkedin-posts-robots-cant-resist-what-data-says-about-chatgpt-citations
- A virada de fontes do ChatGPT em meados de agosto de 2026 (Josh Bernstein, Something Inc., resumindo dados da Promptwatch e da Petra Labs; link removido depois que um scanner de segurança sinalizou o site). Observações datadas, com os limites desses estudos: o ChatGPT cortou citações do Reddit e do LinkedIn e citou mais docs de produto próprios, centrais de ajuda, páginas de integração e listagens de marketplaces. A lição que vale além de agosto: as fontes de citação mudam rápido e diferem por mecanismo, então não aposte a visibilidade em uma só plataforma de terceiros; mantenha respostas próprias rastreáveis, específicas e autossuficientes (não atrás de logins nem de UI só em JavaScript); e acompanhe as recomendações de marca separadamente da parcela de citações, já que um mecanismo pode mudar quais URLs cita enquanto recomenda as mesmas marcas.
- Dados de respostas de IA da Ahrefs por caminho de URL, extraídos em 02/10/2026 (direcionais; o conjunto de prompts muda com o tempo)
- robots.txt do LinkedIn, buscado em 02/10/2026; guia de AEO do LinkedIn (mar/2026)
