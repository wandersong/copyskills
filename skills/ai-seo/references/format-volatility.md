# Volatilidade de formatos: que formatos de conteúdo a IA cita (e com que rapidez isso muda)

A volatilidade das *fontes* de citação (Reddit eliminado da noite para o dia, Gemini favorecendo sites próprios) está em [agent-readiness.md](agent-readiness.md). Esta referência cobre o segundo eixo de volatilidade: o *formato* das citações, ou seja, que tipos de página os mecanismos de IA recuperam e citam, e as evidências de agosto de 2026 de que formatos muito explorados são rebaixados.

Leia isto antes de recomendar páginas de comparação, listicles ou conteúdo "melhor X" para visibilidade em IA. A orientação mudou de forma material com o ChatGPT 5.6.

## A virada de formatos do ChatGPT 5.6 (agosto de 2026)

Dados da Peec AI (compartilhados por Tomek Rudzki via Lily Ray, ago/2026), comparando o comportamento de recuperação do ChatGPT antes e depois do lançamento do 5.6:

**Consultas de fan-out**: os modificadores que mais perderam participação nas buscas de fundo do ChatGPT:

- "vs"
- "comparison"
- "top"
- "best"
- "reviews"

Ao mesmo tempo: um aumento nas buscas `site:` e em modificadores como **"official"**.

**Citações por tipo de página**: participação no total de citações do ChatGPT:

| Tipo de página | Pré-5.6 | Pós-5.6 | Variação |
|---|---:|---:|---:|
| Listicles ("Top 10 X", "8 melhores Y") | 15,77% | 7,80% | **−50,5%** |
| Páginas de comparação ("X vs Y", alternativas) | 9,08% | 6,17% | **−32,1%** |

A interpretação (de Lily Ray, e que combina com os dados de fan-out): esses são exatamente os dois formatos que as empresas escalaram para GEO nos 18 meses anteriores, e o ChatGPT ajustou a recuperação para mitigar o spam. O aumento de `site:`/"official" aponta na mesma direção: **rumo a fontes primárias e domínios próprios, longe de formatos de agregadores**.

## O que isso muda (e o que não muda)

**NÃO significa "pare de fazer páginas de comparação".** O conteúdo de comparação e de "melhores" ainda:

- Converte compradores humanos (a função original dele)
- É citado pelo Google AI Overviews (que segue os rankings centrais, não a recuperação do ChatGPT)
- Alimenta o Gemini e o Perplexity, que não mostraram o mesmo rebaixamento
- Responde a consultas reais de meio de funil no seu próprio site

**SIGNIFICA que:**

1. **Pare de justificar a produção em escala de listicles/comparações com "ele ganha citações de IA".** No ChatGPT, a maior superfície de respostas de IA, essa justificativa perdeu metade da força em um único lançamento.
2. **A virada para "official"/fonte primária favorece as suas páginas próprias.** Páginas de produto, docs, páginas de preços, pesquisa original: as páginas que só você pode publicar estão subindo como a classe citável. Isso se soma ao achado do Gemini (sites próprios das empresas ≈ 60% das citações).
3. **A estratégia de formato agora é por plataforma.** Confira quais mecanismos importam para a sua categoria antes de escolher os formatos:

| Formato | ChatGPT (pós-5.6) | Google AIO | Gemini | Perplexity |
|---|---|---|---|---|
| Listicles / melhores | Rebaixado | Depende do ranking | OK | OK |
| Páginas de comparação / vs | Rebaixado | Depende do ranking | OK | OK |
| Pesquisa original + dados | Forte | Forte | Forte | Forte |
| Produto/docs/preços (próprios, "official") | **Em alta** | Forte | **Dominante** | Forte |
| How-to / guias | Estável | Forte | OK | Forte |

*(Ressalva da tabela: o rebaixamento foi medido só no ChatGPT. "OK" para Gemini/Perplexity significa que nenhum rebaixamento foi reportado ali, não que a estabilidade tenha sido medida. Qualquer mecanismo pode lançar a sua própria virada no estilo do 5.6.)*

4. **Trate todo número acima como um retrato datado.** Mesma doutrina da volatilidade de fontes: são medições de agosto de 2026 de um sistema em movimento. Verifique contra o seu próprio monitoramento de citações antes de apostar orçamento.

## O LinkedIn como superfície de citação

O LinkedIn está entre os domínios mais citados em consultas profissionais, mas o mix de superfícies mudou durante 2026 e difere por mecanismo: o ChatGPT passou de artigos Pulse para posts do feed, Perplexity e Copilot ainda citam artigos e páginas de empresas, e o Gemini quase não cita o LinkedIn. As primeiras palavras de um post ainda viram o slug da URL, então coloque a frase-alvo no começo.

Correção: o guia do LinkedIn não diz que os artigos recebem ~60% das citações contra ~40% dos posts. Ele diz que artigos, newsletters e posts *somados* respondem por 60%. Divisões de terceiros põem os artigos à frente no geral (cerca de 60–70% vs 25–35%), mas não mais no ChatGPT.

Detalhamento completo por mecanismo, acesso de crawlers, uma autoverificação de `noindex` e o que torna os posts citáveis: [linkedin-ai-citations.md](linkedin-ai-citations.md).

## Diagnóstico DIY: extraia as consultas reais de fan-out do ChatGPT

Você não precisa de uma ferramenta para ver o que o ChatGPT de fato busca no seu nicho (método que circula publicamente, ago/2026):

1. Rode no ChatGPT (com busca) uma consulta importante da sua categoria.
2. Abra o DevTools → aba Network e atualize a conversa (o id da URL depois de `/c/`).
3. Ache o payload de resposta da conversa e procure nele por `queries`.
4. Você verá as buscas de fundo literais para as quais o ChatGPT fez o fan-out.

**Use para:** montar a sua lista de consultas de teste a partir do comportamento *real* de fan-out em vez de palpites; conferir se os fan-outs da sua categoria ainda usam modificadores "best/vs" ou mudaram para padrões `site:`/"official"; achar subtemas que o seu conteúdo não cobre.

**Depois trabalhe de trás para a frente a partir dos domínios.** Se o fan-out roda buscas `site:` em fontes de terceiros (Gartner, G2, Capterra) para a sua categoria, esses perfis são a sua lista de prioridades, muitas vezes à frente de novas páginas no seu próprio site. Veja [positioning-and-consensus.md](positioning-and-consensus.md).

**Não use para:** gerar automaticamente e publicar em massa um artigo por consulta de fan-out. Esse é exatamente o padrão de conteúdo em escala que o 5.6 rebaixou (e que a política de abuso de conteúdo em escala do Google nomeia). O diagnóstico serve ao planejamento de cobertura, não a spam de conteúdo.

## Rigor de medição: as respostas de IA são não determinísticas

Uma única resposta do ChatGPT é uma anedota, não uma medição: o mesmo prompt devolve fontes diferentes de uma execução para a outra. (O enquadramento de rigor estatístico aqui foi popularizado pela skill de auditoria de AEO da Initial Commit, Josh Pigford, ago/2026; a prática se sustenta por si.)

Ao auditar ou monitorar:

- **Acompanhe prompts como palavras-chave.** "Estou procurando o melhor X", "qual é o melhor X" e "ache para mim o melhor X" normalmente devolvem as mesmas marcas. Reúna as variações de redação em um único prompt central por intenção e gaste o orçamento em execuções repetidas.
- **Rode cada consulta de 3 a 5 vezes por plataforma**, em uma sessão nova a cada vez.
- **Acompanhe a *taxa* de menção/citação** ("citado em 3 de 5 execuções"), nunca um sim/não de uma única execução.
- **Reporte o tamanho da amostra** junto a cada número ("40% de taxa de menção, n=5") para que o você do futuro saiba quanto confiar.
- **Compare taxas ao longo do tempo, não execuções.** Uma queda de 4/5 para 3/5 é ruído; uma queda de 4/5 para 0/5 sustentada ao longo de um mês é sinal.
- Antes de diagnosticar *por que* você não é citado, separe as causas do jeito que uma auditoria deve: **técnica** (não consegue ser rastreado/analisado: veja agent-readiness.md), **compreensão** (a IA descreve você de forma imprecisa ou vaga) ou **confiança** (entendido, mas não selecionado: veja citations-vs-recommendations.md).

---

*Fontes, todas rotuladas e datadas: dados de citação pré/pós-5.6 da Peec AI via Tomek Rudzki e Lily Ray (ago/2026); números do guia de AEO do LinkedIn via Chris Long (set/2026, reportados pela plataforma); método de extração de fan-out como circula publicamente (ago/2026); enquadramento de rigor de medição creditado à skill de auditoria de AEO da Initial Commit (Josh Pigford, ago/2026). Todos são retratos de um sistema volátil: verifique contra o seu próprio monitoramento.*
