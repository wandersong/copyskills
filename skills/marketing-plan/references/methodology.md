# Metodologia — Como um plano de marketing é feito

O fluxo de trabalho em três fases que produz um plano de marketing abrangente. O SKILL.md é a camada de orquestração; este documento traz o detalhe operacional.

## Conteúdo
- [Fase 1: INIT (pesquisa + intake)](#fase-1--init-pesquisa--intake)
- [Fase 2: REVIEW (redação seção a seção)](#fase-2--review-redação-seção-a-seção)
- [Fase 3: FINALIZE (compilar + verificar + publicar)](#fase-3--finalize-compilar--verificar--publicar)
- [Retomando um plano](#retomando-um-plano)
- [Modos de falha a observar](#modos-de-falha-a-observar)

## Fase 1 — INIT (pesquisa + intake)

**Objetivo:** Chegar à Fase 2 com contexto suficiente para redigir cada seção sem chutar.

### Passo 1.1 — Montar a pasta do plano

Estrutura canônica de arquivos de todo plano:

```
~/marketing-plans/{client-slug}/
├── materials/         # Arquivos fornecidos pelo cliente (decks, saída de auditoria, doc de tom de voz etc.)
├── research.md        # Escrito na Fase 1 (INIT)
├── progress.md        # Máquina de estados — veja o Passo 1.1.1 para o esquema
├── sections/
│   ├── 01.md          # Resumo executivo (escrito por último, ordenado primeiro)
│   ├── 02.md          # Quadro estratégico
│   ├── ...
│   └── 13.md          # Mensuração, RACI, decisões em aberto, apêndice
└── final_plan.md      # Entrega compilada (saída da Fase 3)
```

### Passo 1.1.1 — Esquema de estado do `progress.md`

Todo plano acompanha um único arquivo `progress.md` na raiz do plano. Ele é a fonte da verdade para a retomada. Esquema:

```markdown
# {Client} — Marketing Plan Progress

phase: init | review | finalize | finalized
current_section: <número, só faz sentido durante a fase review>
plan_version: v1
last_updated: YYYY-MM-DD HH:MM

## Sections completed
- [ ] 2. Quadro estratégico
- [ ] 3. Estado atual
- [ ] 4. Aquisição
- [ ] 5. Ativação
- [ ] 6. Retenção
- [ ] 7. Referral
- [ ] 8. Receita
- [ ] 9. Roadmap de 90 dias
- [ ] 10. Visão de 12 meses
- [ ] 11. Stack de operações de marketing
- [ ] 12. Banco de ideias táticas
- [ ] 13. Mensuração, RACI, decisões em aberto, apêndice
- [ ] 1. Resumo executivo (sintetizado por último)

## Approved artifacts
sections/02.md, sections/03.md, ... (liste conforme forem escritos)

## Notes
<decisões em aberto, bloqueios ou contexto fora de banda que não estejam no research.md>
```

### Passo 1.1.2 — Árvore de decisão de retomada

**Segurança de caminho (vale para todos os passos abaixo).** `{client-slug}` é o nome do cliente transformado em slug apenas com minúsculas `[a-z0-9-]` — rejeite `..`, `/` e caminhos absolutos, e nunca leia, crie ou apague fora de `~/marketing-plans/`.

A cada invocação, verifique o estado nesta ordem:

1. **Sem pasta `{client-slug}/`** → plano novo. Crie a pasta + `materials/` + `sections/` vazia. Comece o INIT (Passo 1.2).
2. **A pasta existe, sem `research.md`** → o INIT foi interrompido. Retome a partir do Passo 1.2.
3. **`research.md` existe, sem `progress.md`** → INIT concluído, REVIEW não iniciado. Crie o `progress.md` e comece o REVIEW pela Seção 2.
4. **`progress.md` existe, `phase: review`** → REVIEW em andamento. Retome a partir de `current_section` (ou da primeira caixa desmarcada).
5. **`progress.md` existe, `phase: finalize`** → o FINALIZE foi interrompido. Rode de novo a Fase 3.
6. **`progress.md` existe, `phase: finalized`** → o plano está pronto. **Não sobrescreva em silêncio.** Pergunte ao usuário: *"Este plano está finalizado (v{N}). Quer (a) revisá-lo como v{N+1}, (b) começar um plano novo em outra pasta, ou (c) reabrir uma seção específica?"*

Atualize `phase` e `last_updated` sempre que o estado mudar.

### Passo 1.2 — Ler os materiais existentes

Se `materials/` tiver arquivos, leia todos. Itens comuns:
- Pitch deck / deck para investidores
- Documento de posicionamento / tom de voz da marca
- Pesquisa com clientes / documento de ICP
- Métricas da App Store / snapshot de analytics
- Inventário de e-mails de lifecycle
- Saída de auditorias anteriores (qualquer avaliação pontuada do estado atual que o time já tenha feito)
- Pesquisa de SEO (`seo/plan.md`, `seo/keyword-shortlist.md`)
- Transcrição da call de kickoff
- Anotações do fundador no Slack / assíncronas

Leia tudo. Registre os fatos-chave no `research.md` conforme avança.

### Passo 1.3 — Puxar dados ao vivo onde houver integração

Se há MCPs/APIs integrados para este cliente, puxe:

- **Ahrefs** → domain rating, palavras-chave orgânicas, backlinks, páginas principais, domínios de referência (conforme a skill `/seo-audit`)
- **GA4 MCP** → tráfego por canal, eventos de conversão, curvas de retenção
- **Stripe MCP** → MRR, ARR, churn, mix de planos, LTV combinado por coorte
- **App Store Connect** (manual ou `dev-browser`) → funil instalação → trial → pago; retenção por coorte
- **Customer.io MCP** → inventário de fluxos, taxas de envio / abertura / clique / descadastro
- **Shopify** → conversão da página de produto, AOV, taxa de recompra
- **GitHub MCP** → inventário de repositórios, datas dos últimos commits, o que está parado
- **Notion** → diretório interno de conhecimento, se exposto

Não peça ao usuário para copiar/colar dados que podem ser puxados diretamente.

### Passo 1.4 — Conduzir o intake estruturado

Para cada lacuna nos materiais, pergunte ao usuário. O intake mínimo cobre dez tópicos:

#### Intake 1 — Visão geral do cliente
- O que a empresa faz, em uma frase (nas palavras do fundador)?
- Qual é o produto principal?
- Que outros produtos / SKUs / tiers existem?
- O produto está no ar, em beta ou em pré-lançamento?
- Se em beta: há limitação de acesso? Qual o cronograma de GA?

#### Intake 2 — ICP
- Para quem vocês são, em uma frase?
- O que eles dizem que querem?
- O que eles realmente querem?
- Qual é o problema declarado? E o problema real?
- Demografia / firmografia: quem se encaixa exatamente no ICP?

#### Intake 3 — Estado do funil hoje
- Quais são os números atuais do funil? (cadastros, ativações, pagantes, retenção)
- Qual é o *formato* do funil — o gargalo está no topo, no meio ou no fundo?
- Qual é o maior vazamento?

#### Intake 4 — Situação de funding
- Rodada atual (pré-seed / seed / Série A / etc.)?
- Total captado até hoje?
- Burn / runway atuais?
- Captação ativa? Fecha quando?
- Investidores de destaque?
- Permissão para mencionar o trabalho de fCMO em pitches?

#### Intake 5 — Time
- Fundadores e o que cada um é dono (produto, marketing, vendas etc.)?
- Outros papéis no time e sua superfície de atuação em marketing?
- Advisors que tocam em marketing?
- Agências / freelancers / fracionados?
- Onde estão as lacunas óbvias?
- Para o dono atual de marketing do time (se houver): o formato é π (duas competências profundas), T (uma profunda, ampla) ou só tático? Veja `team-and-agency-model.md` para o framework que embasa o RACI da Seção 11 e a recomendação da primeira contratação na Seção 9.

#### Intake 6 — Orçamento
- Gasto mensal atual de marketing, aberto: aquisição paga, ferramentas, retainers, headcount?
- A que tier de orçamento isso corresponde (veja `funding-stage-unlocks.md`)?
- O que o orçamento libera quando a próxima rodada fechar?
- CAC combinado, se conhecido (incluindo salários, custos de conteúdo, ferramentas, retainers — não só o gasto com anúncios). Se desconhecido, sinalize como a principal decisão em aberto da Seção 13 — toda projeção de receita depende dele.
- ARPC, taxa anual de retenção (ou taxa de churn), para que a conta de orçamento do `budget-planning.md` possa ser aplicada à Seção 8 (Receita) e à Seção 10 (Visão de 12 meses).

#### Intake 7 — Canais atualmente ativos
- Aquisição: SEO orgânico, busca paga, social pago, conteúdo, social, parcerias, eventos, PR, embaixadores etc. — para cada um, o status (no ar / pausado / nunca testado)
- Ativação: estado do onboarding, fluxo de cadastro, paywall, experiência da primeira sessão, listagem na loja de apps
- Retenção: estado do e-mail de lifecycle, upsells in-app, coorte de churn
- Referral: existência de programa, atribuição, interesse inbound
- Receita: estrutura de preço, mix de planos, experimentos recentes

#### Intake 8 — O que já foi feito
Qual trabalho passado este plano deve reconhecer?
- Grandes lançamentos e datas
- Momentos de PR e quem cobriu
- Pilares de conteúdo / hubs / peças-pilar
- Parcerias
- Prêmios / certificações
- Clientes / usuários notáveis (se forem usuários consumidores nomeados)
- Advisors / fracionados anteriores

#### Intake 9 — Em andamento e travado
- O que está rascunhado mas não foi publicado? Por quê?
- O que está "quase pronto" há meses?
- O que bloqueia cada item?
- O que está quebrado ou ativamente prejudicial?

#### Intake 10 — Postura estratégica
- A coisa mais importante a consertar neste trimestre (a leitura do fundador)
- A coisa mais importante a ignorar neste trimestre (a leitura do fundador)
- O que investidores / conselho mais perguntam
- Quaisquer restrições não visíveis em outro lugar (legais, ligadas a parcerias, ligadas à marca)

### Passo 1.5 — Pontuar o estado atual contra a rubrica

Use a rubrica de 17 seções em `references/current-state-rubric.md` como sua lente de pontuação. Dois modos:

- **A partir de material rico.** Quando o time compartilhou decks, auditorias de conteúdo anteriores, um documento de tom de voz existente, trabalho recente de posicionamento ou a transcrição de uma call de kickoff — pontue a partir deles. Marque "pontuado a partir dos materiais" no título da seção.
- **A partir de uma auditoria já pontuada.** Se o time já tem uma avaliação pontuada do estado atual (em qualquer formato), incorpore esses números diretamente. Não refaça o trabalho.

De qualquer forma, a saída é a tabela pontuada de 17 linhas que vira a Seção 3 do plano, seguida de uma "interpretação do formato" de 2 a 4 frases apontando onde os pontos fortes e as lacunas se concentram.

### Passo 1.6 — Escrever o research.md

Compile tudo no `research.md` com esta estrutura:

```markdown
# {Client} — Registro de Pesquisa do Plano de Marketing

**Data:** AAAA-MM-DD
**Autor:** (nome do fCMO / de quem planeja)

## Panorama da empresa
- Descrição em uma frase
- Estágio (pré-seed / seed / Série A / etc.)
- Status do produto (beta / GA)

## ICP
- ICP principal
- Problema declarado vs. real
- Demografia / firmografia

## Estado do funil hoje
- Números atuais
- Formato do funil
- Maior vazamento

## Funding
- Total captado
- Status da rodada atual
- Runway

## Time
- Fundadores e responsabilidades
- Superfície de atuação em marketing por pessoa
- Lacunas

## Orçamento atual de marketing
- US$/mês total
- Abertura
- Mapeamento de tier

## Canais atualmente ativos
[Por estágio do AARRR]

## Já feito (reconhecer no plano)
[Lista]

## Em andamento e travado
[Lista com bloqueios]

## Postura estratégica
- Principal prioridade do fundador
- Principal despriorização do fundador
- Pontos de pressão dos investidores
- Restrições

## Notas da rubrica do estado atual
[Notas das 17 seções usando `references/current-state-rubric.md`. Se existir uma auditoria pontuada anterior, cole essas notas. Caso contrário, marque "pontuado a partir dos materiais".]

## Materiais lidos
[Lista de arquivos em materials/ + quando foram lidos]
```

Salve. Passe para a Fase 2.

---

## Fase 2 — REVIEW (redação seção a seção)

**Objetivo:** Percorrer as 13 seções do template do plano (`references/plan-template.md`), redigindo cada uma, obtendo a confirmação do usuário e salvando conforme avança.

### Passo 2.1 — Inicializar o progress.md

Use o esquema definido no Passo 1.1.1 acima. Defina `phase: review`, `current_section: 2`, `plan_version: v1` e carimbe `last_updated`.

### Passo 2.2 — Percorrer cada seção nesta ordem: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, depois 1

A Seção 1 (Resumo executivo) é redigida **por último** porque depende das conclusões de todas as outras seções. Percorra as Seções 2 → 13 em ordem numérica e depois sintetize a Seção 1 a partir das outras. O `final_plan.md` compilado é sempre apresentado na ordem canônica 1 → 13.

Para cada seção, use o template em `references/plan-template.md` para redigir. Depois, no chat:

1. Apresente o rascunho (ou os pontos-chave — seções curtas inline, seções longas primeiro como esboço em tópicos)
2. Pergunte: *"Aprovar, ajustar ou aprofundar?"*
3. Itere até o usuário confirmar
4. Salve o texto confirmado em `sections/01.md` ... `sections/13.md` (um arquivo por seção, com zeros à esquerda para ordenar). Este é o artefato persistido canônico — a recuperação depende dele.
5. Marque a caixa no `progress.md`
6. Passe para a próxima seção

### Passo 2.3 — Orientação específica por seção

**Seção 1 (Resumo executivo)** é sintetizada a partir das Seções 2–13 depois que todas estiverem aprovadas. Redija por último; apresente primeiro no documento de saída.

**Seção 3 (Estado atual)** usa a rubrica embutida de 17 seções em `references/current-state-rubric.md`. Se existir uma auditoria pontuada anterior, cole essas notas. Se não, pontue a partir dos materiais disponíveis.

**Seções 4–8 (AARRR)** seguem todas a mesma estrutura interna: estado atual, o plano (movimentos numerados), movimentos de 90 dias, visão de 12 meses, skills + ferramentas. Não pule a subseção de skills + ferramentas — é ela que torna o plano operacionalmente honesto.

**Seção 11 (Stack de operações de marketing)** pode ser gerada automaticamente a partir de `references/ops-stack-mapping.md` mais os movimentos específicos nomeados nas Seções 4–8.

**Seção 12 (Banco de ideias)** pode ser gerada automaticamente a partir de `references/idea-cross-reference.md` mais filtros específicos do cliente (descarte ideias que conflitam com o tom de voz da marca; os status mudam conforme o timing do estágio de funding).

**Seção 13** fica no final. As decisões em aberto devem ser ranqueadas por impacto. O apêndice deve referenciar apenas arquivos que o time consegue acessar (avise sobre caminhos locais da máquina).

### Passo 2.4 — Consistência do tom de voz da marca

Se o cliente tem regras documentadas de tom de voz (capturadas no research.md / Seção 2), toda seção deve respeitá-las. Restrições de voz comuns:
- Regras de vocabulário (listas do que SIM / NÃO)
- Regras de CTA (ex.: "nunca pressionar")
- Enquadramento iniciático vs. explicativo
- Tom (ex.: autoritativo porém acessível, íntimo porém profissional)

Se o rascunho de uma seção viola o tom de voz da marca, refaça antes de mostrar ao usuário.

---

## Fase 3 — FINALIZE (compilar + verificar + publicar)

**Objetivo:** Produzir o `final_plan.md` e, opcionalmente, publicar em um repositório compartilhado.

### Passo 3.1 — Compilar

Defina `phase: finalize` no `progress.md` antes de começar. Concatene `sections/01.md` até `sections/13.md` em `final_plan.md` (ordem canônica 1 → 13, independentemente da ordem de redação). Acrescente:
- Cabeçalho de título com a data e um marcador de versão "v1"
- Frontmatter "Preparado por / Para / Data / Status"
- Âncoras de seção que funcionem ao colar no Notion

### Passo 3.2 — Verificação

Antes de imprimir:

- **Checagem de referências cruzadas** — todo número do marketing-ideas (ex.: "ideia #17") bate com a ideia real em `references/idea-cross-reference.md`. Toda menção a skill relacionada ou existe no repositório `marketingskills` ou está documentada como dependência externa (veja a nota do ops-stack-mapping sobre skills entre marketplaces).
- **Checagem de MCP/API** — toda ferramenta mencionada na Seção 11 de fato existe na stack do usuário (conforme o intake do research.md) OU está sinalizada como "futura / ainda não integrada".
- **Checagem de caminhos** — nenhum caminho específico da máquina (`/Users/...`, `/home/...`) na saída. Substitua por referências descritivas.
- **Checagem de voz** — leitura final contra as regras de tom de voz da marca. Sinalize e corrija violações.
- **Checagem de decisões em aberto** — todo "TBD" ou pergunta sem resposta do intake está listado nas decisões em aberto da Seção 13, não escondido no corpo.
- **Checagem de reconhecimento** — todo item de "já feito" do research.md é reconhecido em algum lugar do plano.

### Passo 3.3 — Imprimir

Grave o `final_plan.md` na pasta do plano. Imprima um resumo no chat:

> *"Plano de Marketing v1 salvo em `~/marketing-plans/{client-slug}/final_plan.md`. ~X.XXX palavras em 13 seções. Pronto para colar no Notion ou compartilhar com o time."*

### Passo 3.4 — Publicar (opcional)

Planos de clientes contêm orçamentos, métricas e dados de funding confidenciais. Publique apenas em um **repositório privado verificado**, e somente com **autorização explícita do cliente** para compartilhar este plano com os membros desse repositório.

Pergunte ao usuário:
> *"Quer que eu publique isto em um repositório privado do GitHub para o time acessar? Se sim, qual é o repositório de destino e o caminho (ex.: `{client-org}/{client-context}/marketing/plan.md`), e o cliente autorizou explicitamente o compartilhamento deste plano com os membros desse repositório?"*

Antes de clonar, copiar, fazer commit ou push:
- Confirme a autorização explícita do cliente para este plano e para o público do repositório. Um "sim, publique" genérico não basta.
- Verifique a visibilidade privada por metadados somente leitura do repositório; não infira pelo nome do repositório ou da organização.
- Se o repositório for público, se a visibilidade não puder ser verificada ou se faltar a autorização do cliente, mantenha o `final_plan.md` local, explique o bloqueio e peça um destino privado ou a confirmação que falta. Não clone, copie, faça commit nem push enquanto uma das duas condições não for atendida.

Somente quando as duas condições forem atendidas:
- Clone (ou presuma clonado) o repositório de destino
- Crie uma feature branch ou faça push direto na main, conforme a preferência do usuário
- Copie o `final_plan.md` para o caminho de destino
- Ajuste o apêndice para usar caminhos relativos ao repositório (não caminhos da máquina)
- Commit + push
- Confirme com a URL do commit

Se não: deixe local. Pronto.

### Passo 3.5 — Marcar como finalizado

Defina `phase: finalized` no `progress.md` e carimbe `last_updated`. Este é o estado terminal e impede que futuras invocações de `/marketing-plan` sobrescrevam o plano em silêncio (veja o Passo 1.1.2, caso 6).

---

## Retomando um plano

A retomada é governada inteiramente pela árvore de decisão do Passo 1.1.2 acima — verifique sempre o estado nessa ordem a cada invocação.

Se o usuário disser *"começar de novo"* → pergunte se ele quer apagar a pasta existente ou movê-la antes para `archive/`; não sobrescreva em silêncio.
Se o usuário disser *"refazer a Seção X"* → desmarque essa caixa no `progress.md`, apague `sections/0X.md` e redija de novo.

## Modos de falha a observar

- **Pular o intake.** Um plano escrito sem intake adequado é genérico e não sobrevive ao contato com o fundador. Faça sempre o intake completo de dez tópicos, a menos que o usuário dispense explicitamente.
- **Fingir que os dados existem.** Se você não consegue confirmar um número (MRR atual, taxa de retenção etc.), não chute. Marque `[TBD — a confirmar com o time]` no plano e acrescente às decisões em aberto.
- **Ignorar o tom de voz da marca.** Se o cliente tem uma voz forte (a maioria tem), toda seção deve respeitá-la. Leia as regras de voz antes de redigir qualquer texto próximo de copy.
- **Encher o banco de ideias.** A Seção 12 só é abrangente se incluir a lista de descartes com os motivos. Não encha com ideias que claramente não se encaixam só para chegar às 139.
- **Passar por cima de métricas desconfortáveis.** Se o churn é alto ou a ativação é baixa, nomeie isso no Estado atual. Fundadores enxergam além de açúcar.
- **Esquecer a lógica de estágio de funding.** Se o cliente está no meio de uma captação, o plano deve explicar o que muda quando a rodada fechar. Pular isso transforma um plano em lista de desejos.
