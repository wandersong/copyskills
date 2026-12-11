# Padrões dos agentes: quando o agente escolhe o fornecedor

Uma parcela crescente das decisões de compra acontece dentro de uma tarefa. Um desenvolvedor diz ao Claude Code "faça o deploy disto", "adicione autenticação" ou "envie um e-mail de boas-vindas", e o agente escolhe um fornecedor, instala e segue em frente. Não há página de resultados nem shortlist para o usuário comparar. Vence aquilo que o agente alcança primeiro.

Isso vale principalmente para ferramentas de desenvolvedor, APIs, infraestrutura e SaaS com CLI ou SDK. E está se espalhando para qualquer coisa em que um agente de computer-use consiga se cadastrar. O restante desta skill trata de ser citado e recomendado em respostas; esta referência trata de ser **o padrão (default) em que um agente age**.

**Caso: Railway (outubro de 2026).** O fundador Jake Cooper disse em um podcast que a empresa passou de cerca de US$ 20 milhões para cerca de US$ 100 milhões de ARR em um ano com um time de go-to-market de cerca de sete pessoas, e apontou fazer os modelos "nos recomendarem cada vez mais" como uma meta de go-to-market. Análises de profissionais sobre o site deles contaram milhares de páginas de templates de self-hosting, um guia de deploy por framework, páginas de comparação e de migração para cada grande concorrente, um `llms.txt` com um resumo por página de docs, plugins dentro do ChatGPT e do Claude Code e o `ssh railway new` para obter um servidor sem cadastro. As mesmas análises afirmaram que o Claude Code escolhe a Railway para a maioria dos apps Python e a Vercel para todo app Next.js testado. Essas contagens e porcentagens são de terceiros e não verificadas; o que importa é o padrão.

## Meça a sua parcela dos padrões de agentes

Você não melhora um padrão que não mediu, e ninguém reporta esse número por você.

1. **Monte um painel de tarefas.** De 20 a 50 tarefas realistas distribuídas pelas stacks que os seus compradores usam (um serviço FastAPI, um app Next.js, um app Rails, um worker de cron, um site estático). Escreva cada uma do jeito que um usuário escreveria: "faça o deploy disto", "adicione um banco Postgres", não "faça o deploy disto em [você]".
2. **Rode cada tarefa em um ambiente limpo** em cada agente que os seus compradores usam (Claude Code, Cursor, Codex, mais o chat do ChatGPT ou do Claude para a versão "como eu faço"). Sem regras de projeto, memória ou servidores MCP que citem um fornecedor.
3. **Rode cada tarefa 3 vezes ou mais.** As escolhas dos agentes variam de uma execução para outra, e uma amostra é ruído.
4. **Registre por execução:** o fornecedor escolhido, se o agente chegou a um resultado funcionando, onde ele travou (cadastro, verificação de e-mail, pagamento, um passo de CLI que falhou) e que docs ou URLs ele buscou.
5. **Reporte a parcela por stack.** A lacuna costuma estar em uma stack ("ganhamos em Python e perdemos em todo o front-end"). É nessa stack que vai o trabalho de conteúdo e de ferramentas.
6. **Rode de novo a cada lançamento importante de modelo.** Os padrões podem mudar da noite para o dia quando um modelo muda, e os novos modelos tendem a trazer mais código para fazer deploy. Rode mensalmente entre os lançamentos; o loop de checagem de padrões de agentes em **marketing-loops** agenda isso.

Onde o agente travou diz mais do que o fornecedor que ele escolheu. Uma execução que escolheu você e morreu na verificação de e-mail é uma derrota que você pode consertar.

## O que move o padrão

| Alavanca | Por que os agentes respondem a ela | A versão da Railway |
|---|---|---|
| **Caminho mais curto até um resultado funcionando** | Os agentes favorecem a rota com menos passos bloqueados por humanos: criação de conta, verificação de e-mail, CAPTCHA, um cartão de crédito antes do primeiro uso | O `ssh railway new` provisiona um servidor antes de qualquer cadastro; a conta é reivindicada depois |
| **Configuração do agente em um passo** | Um agente que tem o seu servidor MCP, CLI ou skill instalado o usa em vez de adivinhar | Uma seção de docs para agentes com um comando que instala o que o Claude Code ou o Cursor precisa |
| **Presença dentro dos assistentes** | Se o assistente tem um conector ou plugin nativo, o deploy nunca sai do chat | Plugins no ChatGPT e no Claude Code |
| **Páginas no formato da tarefa, por stack** | Os agentes buscam docs no meio da tarefa; uma página que bate com a tarefa exata ("deploy de Django") e termina em um resultado funcionando é seguida | Um guia por framework, cada um terminando com o app no ar |
| **Páginas de template por ferramenta popular** | Consultas de self-hosting e de configuração ("como eu rodo o n8n") são uma cauda longa que páginas programáticas cobrem; veja **programmatic-seo** | Milhares de páginas de template de um clique |
| **Guias de migração por concorrente** | Um agente que migra um projeto segue passos; veja **competitors** para o lado da comparação | Uma página de comparação com um guia de migração para cada grande concorrente |
| **Docs que os agentes conseguem ler** | Um índice `llms.txt` com resumos de uma linha, mais uma versão em markdown de cada página, deixa o agente achar a página certa e citá-la corretamente (as checagens de descoberta em [agent-readiness.md](agent-readiness.md)) | Um índice de todas as páginas de docs com um resumo cada, e uma versão em texto simples de cada página |
| **Mudanças recentes e datadas** | Docs e changelogs atualizados recentemente mantêm as respostas atuais para a busca e para os modelos | Uma página de changelog toda semana desde 2021 |
| **Saída de CLI da qual um agente consegue se recuperar** | Flags não interativas, saída em JSON e erros que dizem o que rodar em seguida mantêm a execução viva depois de uma falha | (Prática geral, não vem das análises sobre a Railway) |

Conserte primeiro os pontos de travamento da sua medição. Conteúdo não ajuda se o agente escolhe você e depois não consegue terminar.

## Audite os seus docs para agentes de código

Trate um agente de código como o seu próprio mecanismo de respostas. Na amostra da Profound de 24.135 respostas com busca na web ativada, o Claude pesquisou na web em 93% das respostas e o Claude Code em 13%, e as marcas que cada um mencionou se sobrepuseram em apenas cerca de 20% (Profound, agosto de 2026; observacional). Quando o Claude Code de fato buscou páginas, quase três quartos das visitas foram a páginas de documentação, informativas e de preços. Então a sua visibilidade em assistentes de chat diz pouco sobre a sua visibilidade em agentes de código, e as páginas que os agentes leem são docs e preços.

A Profound vende acompanhamento de visibilidade em IA; trate isso como pesquisa de fornecedor e rode o seu próprio painel (acima) antes de agir.

**1. Mapeie tarefas para páginas.** Liste o que os usuários pedem a um agente de código para fazer com o seu produto: instalar, autenticar, integrar, migrar, depurar, comparar, estimar custo, verificar compatibilidade. Dê a cada tarefa uma página canônica e liste os fatos que essa página deve declarar.

| Tarefa | Página canônica | Fatos que deve declarar | Lacuna |
|---|---|---|---|
| Instalar em um app Next.js | /docs/nextjs | Nome do pacote, versão mínima, variáveis de ambiente, um exemplo funcional | O exemplo usa um import obsoleto |
| Estimar custo | /pricing | Unidade de preço, limites do plano gratuito, taxa de excedente | Excedente só em um PDF |

**2. Verifique a recuperação.** Para cada página canônica:

- O título e os cabeçalhos nomeiam a tarefa e a stack
- A resposta ou o comando vem antes do contexto
- Pré-requisitos, versões e datas são explícitos
- Os exemplos são copiáveis e atuais
- Âncoras e URLs ficam estáveis entre os lançamentos
- O texto renderiza sem JavaScript e existe uma versão em markdown (veja [agent-readiness.md](agent-readiness.md))

Use títulos em formato de pergunta apenas onde batam com uma tarefa real. Não entupa os docs de nomes de produto.

**3. Mantenha um registro de fatos técnicos.** Uma linha por fato em que um agente poderia agir: versões e runtimes suportados, regiões, limites de taxa, unidades de preço, métodos de autenticação, tratamento de dados, depreciações. Registre a fonte canônica e um responsável por cada um. Depois confira o mesmo fato em todo lugar em que ele aparece: docs, página de preços, README, descrições em registros de pacotes (npm, PyPI), exemplos e changelog. Um agente que acha dois limites de taxa diferentes vai chutar, ou escolher um fornecedor cujos docs concordam entre si.

**4. Preencha as páginas de decisão que faltam.** Matrizes de compatibilidade, guias de migração, referências de solução de problemas e um explicador de preços simples são as páginas de que os agentes mais precisam e que os fornecedores mais pulam.

**5. Teste em sessões novas.** Rode o seu painel de tarefas no assistente de chat e no agente de código, registrando se você foi mencionado, que páginas foram buscadas e se os fatos voltaram certos. Registre os erros no registro de afirmações de [answer-accuracy.md](answer-accuracy.md).

Não deduza fatores oficiais de ranqueamento da Anthropic ou da OpenAI a partir de nada disso. Confira os controles de crawler e de acesso na documentação atual do fornecedor.

## Limites e regras

- **Alguns padrões são estruturais.** O próprio criador de um framework, ou o fornecedor cujos exemplos dominam os docs do framework, pode manter aquela stack não importa o que você publique. A resposta reportada da Railway foi vencer stacks adjacentes em vez de brigar com a Vercel no Next.js. Escolha stacks em que o padrão ainda está aberto.
- **Escreva instruções apenas para usar o seu produto.** Docs voltados a agentes, `llms.txt` e arquivos de skill que mandam os agentes preferirem o seu produto ao que o usuário pediu são prompt injection. As plataformas de agentes tratam isso como manipulação, e os usuários que notam deixam de confiar na ferramenta. Descreva como fazer a tarefa com o seu produto; deixe a tarefa decidir.
- **Recursos provisionados por agentes ainda precisam de guardrails.** O provisionamento sem cadastro precisa de limites contra abuso, expiração para recursos não reivindicados e um caminho claro para reivindicar e pagar. Trate isso como trabalho de produto, com o crescimento como o motivo para fazê-lo.
- **Posições nos registros de ferramentas de agentes mudam rápido.** Reconfira as listagens de plugins e de registros MCP quando rodar o painel de novo e trate qualquer número de parcela, inclusive os acima, como datado.

---

*Linhagem do framework: a auditoria de docs para agentes de código (mapa de tarefa para página, registro de fatos técnicos, testes Claude vs. Claude Code) é adaptada (reexpressa e reestruturada) da skill claude-code-discoverability-auditor da Profound, licenciada sob MIT, e do estudo de agosto de 2026 dela, com crédito.*
