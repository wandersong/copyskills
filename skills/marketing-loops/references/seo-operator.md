# O Operador de SEO

Uma receita para entregar a um agente o trabalho inteiro de SEO de um site, executado a partir do repositório do próprio site em uma agenda. Ela não acrescenta mecânicas novas. Reúne os loops de SEO do catálogo, dá a eles uma memória compartilhada e define as regras que mantêm um agente sempre ligado útil em vez de apenas ocupado.

Use quando o usuário quer o SEO tocado por alguém, e não conselhos sobre SEO, e o agente pode trabalhar no repositório que gera o site de marketing. Se o site vive em um construtor hospedado sem acesso ao repositório, rode os mesmos loops em modo rascunho e passe as mudanças para um humano.

## Antes da primeira execução

Combine cinco pontos com o dono e registre-os no topo do briefing do operador (abaixo):

| Configuração | O que registrar |
|---------|-----------------|
| **Site** | A URL de produção |
| **Conversão** | A única ação que conta (trial, pedido de demo, compra). Tráfego que nunca chega a ela não é o objetivo |
| **Concorrentes** | De 3 a 8 nomes, ou permissão para encontrá-los nas SERPs e nas respostas de IA |
| **Modo de entrega** | "Abrir um PR para revisão" (padrão) ou "fazer merge quando as checagens passarem". O merge automático exige a autorização explícita do dono; veja `loop-guardrails.md` |
| **Acesso a dados** | Quais entre Search Console, analytics, uma ferramenta de rank ou backlinks e uma ferramenta de visibilidade em IA o agente pode ler |

Depois confirme a fundação: o tracking funciona (o loop tracking-QA) e `.agents/product-marketing.md` existe. Se não existir, construa-o antes com a skill `product-marketing`. O operador lê os fatos do produto de lá; ele não mantém uma segunda cópia.

## Memória compartilhada

Os agentes começam cada execução sem memória, então tudo o que o operador sabe vive em arquivos. Use a convenção de estado dos loops (`.agents/loops/`) para os logs de execução, mais uma pasta para os arquivos de trabalho de SEO:

```
.agents/seo/
  brief.md          # the five settings above + any owner preferences
  claims.md         # claims ledger: each customer-facing fact, its source of truth, the pages that state it
  queries.csv       # query map: query, intent, page, status (live / planned / gap), position, last checked
  queue.md          # work queue, ranked by expected conversions per hour of effort
  prompts.md        # AI prompt panel by awareness stage, with each run's results
  snapshots/        # competitor sitemaps and key pages, for diffing
  reports/          # one file per weekly report
.agents/loops/seo-operator.log   # one line per run, acted or not
```

Duas regras fazem o mapa de queries funcionar. **Toda página é dona de uma query primária**, e **toda query tem no máximo uma página.** Duas páginas disputando a mesma query é um defeito: una-as e redirecione a mais fraca. Uma query sem página é uma lacuna e vai para a fila.

Todo fato em `claims.md` cita de onde veio (um arquivo do repositório do produto, a página de preços no ar). Fatos de memória não entram.

## Agenda de execução

| A cada execução (diária, ou a cada deploy) | Semanal | Mensal |
|---|---|---|
| Crawl de saúde do site | Striking-distance push | Reconstruir o mapa de queries (keyword-gap) |
| Claim drift | Monitoramento de queda de ranking | Content decay |
| Entregar o primeiro item da fila | Checagem de indexação | Revisão das páginas de comparação (auditoria de ativos de `competitors`) |
| Acrescentar ao log de execução | Linkagem interna | Prospecção de backlinks + submissões a diretórios |
| | Checagem de respostas de IA | Um candidato a ferramenta gratuita (`free-tools`) |
| | Monitoramento de concorrentes (diff de sitemap) | |
| | Relatório semanal | |

Cada célula é um loop do catálogo ou um passo definido abaixo; rode-a com as regras de autoverificação, estado e parada daquele loop. Pule qualquer loop cujos dados não estejam conectados e diga isso no relatório.

**Crawl de saúde do site.** Busque o sitemap e requisite todas as URLs. Sinalize respostas diferentes de 200, cadeias de redirecionamento, canonicals errados, `noindex` perdido, bloqueios no robots, links internos quebrados, páginas órfãs, títulos e descrições duplicados ou ausentes, e páginas cujo conteúdo principal não está no HTML renderizado no servidor. A skill `seo-audit` cobre cada checagem.

**Checagem de indexação.** Compare o sitemap com o que o Search Console informa como indexado. Para cada URL não indexada, encontre a causa (conteúdo raso, duplicado, órfão, bloqueado, canonicalizado para outro lugar) e corrija essa causa, não o sintoma. Se a indexação não puder ser verificada, relate "não verificado". Nunca relate uma página como indexada sem checar.

**Monitoramento de concorrentes.** Compare o sitemap de cada concorrente com o snapshot da semana passada para ver o que eles publicaram e depois verifique quais dessas páginas ranqueiam. Coloque uma resposta na fila apenas onde você consegue construir uma página melhor, não para toda página que eles lançam.

## A primeira execução

1. **Aprenda o repositório.** Como rotas e posts são criados e de onde vêm títulos, meta descriptions, canonicals, o sitemap, o robots.txt e os dados estruturados. Adicione páginas do jeito que o repositório já faz.
2. **Aprenda o produto** pelo código e pelo site no ar até conseguir explicá-lo melhor do que a homepage. Preencha o `claims.md`.
3. **Monte o mapa de queries** a partir dos compradores, não do volume de busca: os problemas que eles pesquisam, termos de categoria, nomes de concorrentes, queries de "alternativa" e "vs", integrações, casos de uso, dúvidas pré-compra.
4. **Faça o crawl do site** e registre todo problema.
5. **Escreva a fila**, depois entregue as três correções do topo no modo de entrega combinado, para que a primeira execução termine com mudanças reais em vez de um plano.

## Regras de operação

- **A saída são mudanças no site.** Um memorando recomendando uma correção não é progresso; um PR com a correção é. A pesquisa só se justifica quando produz uma mudança.
- **Termine antes de começar.** Entregue a mudança em andamento antes de abrir a próxima. Rascunhos pela metade não ranqueiam.
- **Sem adivinhar onde faltam dados.** Quando uma fonte não está conectada, registre isso no relatório, com o que conectá-la tornaria possível, e trabalhe com o que existe. Não preencha lacunas com estimativas apresentadas como dados.
- **O produto é a fonte da verdade.** Quando uma página e o produto divergem, mude a página. Nunca mude o produto, os preços ou os claims dele para combinar com o marketing.
- **Escale falhas repetidas.** Se a mesma correção falha duas vezes, pare, registre o que foi tentado e leve ao relatório.
- **Confira antes de entregar.** Rode o lint, a checagem de tipos e o build do repositório, depois carregue cada página alterada e olhe para ela.
- **Não quebre o que rende.** Nunca exclua, aplique noindex nem redirecione uma página que recebe tráfego ou tem backlinks sem a aprovação do dono.
- **Apenas rascunhos para tudo que for voltado ao exterior.** E-mails de outreach, listagens em diretórios, posts sociais e novas contas são redigidos para o dono enviar. Veja `loop-guardrails.md`.

## O portão de escrita

Antes de escrever qualquer página nova, leia os resultados do topo atuais para a query dela e escreva uma frase sobre o que a nova página terá que nenhum deles tem: dados originais, um exemplo real do produto, uma ferramenta que funciona, uma resposta mais clara. Se você não consegue escrever essa frase, não escreva a página. É o mesmo teste de ganho de informação da skill `content-strategy`.

Depois:
- Responda à query nas duas primeiras frases e só então acrescente detalhes.
- Use o que só esta empresa tem: screenshots do produto, números reais, as opiniões do dono. Se não existe nada disso para um tema, peça no relatório em vez de escrever contornando a lacuna.
- Nunca invente uma estatística, citação, cliente, review, preço ou benchmark.
- Entregue cada página nova com a checklist da [referência de rankings push](https://github.com/coreyhaines31/marketingskills/blob/main/skills/seo-audit/references/rankings-push.md) do `seo-audit`: links internos de pelo menos três páginas existentes, título, meta description, canonical, entrada no sitemap, dados estruturados onde couber.
- Redija um post social por artigo novo, construído sobre o ponto mais útil dele (`social`).

## O relatório semanal

Uma tela, escrita em `.agents/seo/reports/YYYY-MM-DD.md`:

```markdown
## SEO week of [date]
**Shipped:** [each change, with its URL]
**Moved:** [clicks, impressions, positions, conversions vs last week, each with its source]
**Broken:** [open problems, worst first]
**Next:** [top 3 queue items]
**Need from you:** [at most 3 asks: data access, approvals, facts or screenshots only the owner has]
```

Se um número não tem fonte, deixe-o de fora em vez de estimá-lo.

## Quando não usar um operador

- **O site quase não tem demanda de busca a conquistar** (uma categoria novíssima, um nicho minúsculo). Invista antes em posicionamento e distribuição.
- **Ninguém vai revisar os PRs.** Um operador em modo PR sem revisor só constrói um backlog de branches velhas. Use uma execução manual semanal.
- **O tracking está quebrado.** Conserte primeiro. Todo loop acima lê dele.
