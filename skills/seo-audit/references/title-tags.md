# Title tags

Como escrever e auditar títulos para rankings e para cliques. O título é o sinal de relevância on-page mais forte que você controla e a primeira coisa que o pesquisador lê, então ele tem duas funções. Precisa corresponder à consulta e precisa ganhar o clique contra outros nove resultados.

## Comece pela página de resultados

Pesquise a consulta-alvo da página antes de escrever. Os títulos que já ranqueiam dizem três coisas:
- **O formato que o Google recompensa** nessa consulta: listas, guias, ferramentas, páginas de produto, comparações.
- **As palavras que os pesquisadores esperam ver**: modificadores como "melhor", "grátis", "modelo", "vs", um ano, um número.
- **A lacuna**: o que todos os títulos prometem e o que nenhum deles faz.

Combine com o formato, use as palavras esperadas e se diferencie na lacuna. Um título de passo a passo numa consulta em que todo resultado é uma página de ferramenta perde, não importa quão bem escrito esteja.

## Estrutura padrão

```text
[Consulta principal] + [o que torna este resultado digno de clique] + [marca, se ajudar]
```

- **Consulta primeiro.** Coloque-a nas primeiras palavras, onde começam tanto o ranqueamento quanto a leitura dinâmica do leitor.
- **Depois, o motivo para clicar**: um número, um resultado específico, um escopo ("para lojas Shopify"), frescor ou um formato ("modelo grátis").
- **Marca por último**, e só quando merece o espaço. Uma marca conhecida adiciona cliques; uma desconhecida costuma só aumentar o risco de truncamento.
- **Cerca de 50 a 60 caracteres.** O Google trunca por largura em pixels, não por caracteres, então mantenha as palavras importantes nos primeiros 50.

## Padrão por tipo de página

Escolha primeiro o tipo de página e depois o padrão. Não misture dois padrões em um título, a menos que a página de resultados faça isso.

| Tipo de página | Quando | Padrão |
|-----------|------|---------|
| Produto / funcionalidade | Consulta comercial pelo que você vende | `[Categoria] para [Público] \| [Marca]` |
| Preços | "preço da [marca]", "custo de [categoria]" | `Preços da [Marca]: planos e custos` |
| Comparação | "X vs Y" | `[A] vs [B]: [a diferença decisiva]` |
| Alternativas | "alternativas a [concorrente]" | `As [N] melhores alternativas a [Concorrente] ([Ano])` |
| Lista (listicle) | "melhores [coisas]" | `As [N] melhores [coisas] para [Público] em [Ano]` |
| Passo a passo | Consulta de tarefa | `Como [fazer a tarefa]` ou `Como [fazer a tarefa] sem [obstáculo]` |
| Definição | "o que é [termo]" | `O que é [termo]? [Resumo do ganho]` |
| Guia / pilar | Tema amplo | `[Tema]: guia completo para [Público]` |
| Modelo / ferramenta | "modelo de [coisa]", "calculadora de [coisa]" | `[Modelo/Calculadora] de [coisa] grátis ([Formato])` |
| Resolução de problemas | Consulta de erro ou problema | `Como corrigir [problema]` ou `[Erro]: o que significa e como corrigir` |

Use "grátis", um ano ou um número apenas quando a página cumprir o que promete. Um título "2026" em uma página atualizada pela última vez em 2024 é uma promessa que o conteúdo quebra.

## Mantenha o conjunto consistente

- **Title, H1, slug da URL e meta description** devem descrever o mesmo tema. Não precisam ter redação idêntica, mas um leitor que passa do título para a página nunca deve se perguntar se chegou ao lugar certo.
- **Todo título é único.** Duplicatas dividem a relevância e geralmente significam que um template está preenchendo a mesma string em todo lugar.
- **Não mude slugs** para perseguir um ano ou um número. Mude o título; deixe a URL e seus links em paz.

## O Google reescreve títulos

O Google substitui a title tag por um texto próprio em uma parcela significativa dos resultados, geralmente tirando-o do H1 ou do texto âncora. Ele faz isso com mais frequência quando um título é:
- Muito mais longo que a largura de exibição
- Entupido de palavras-chave ou de boilerplate repetido ("| Marca | Blog da Marca | Home")
- Fora de sintonia com o H1 ou o conteúdo da página
- Genérico ("Home", "Produtos", "Sem título")

Se o Search Console ou uma busca ao vivo mostra um título diferente do que você escreveu, trate isso como um sinal: enxugue o título e alinhe-o ao H1.

## Corrigindo CTR baixo

Uma página entre as cinco primeiras com um CTR bem abaixo de outras páginas na mesma posição tem um problema de título ou de descrição, não de conteúdo. Compare-a com os resultados ao redor e reescreva para:
- Declarar o resultado ou a resposta específica, não o tema
- Adicionar o qualificador pelo qual o pesquisador está filtrando (público, plataforma, preço, formato)
- Remover palavras que aumentam o tamanho sem significado ("Definitivo", "Guia completo sobre os diversos...")

Mude uma página por vez e registre o CTR de referência, para que um ganho seja atribuível. Espere de 3 a 4 semanas antes de julgar.

## Correções comuns

| Problema | Antes | Depois |
|---------|--------|-------|
| Não diz nada | `Home` | `Software de faturamento para freelancers \| Acme` |
| Inchado | `O guia definitivo e completo sobre tudo de entregabilidade de e-mail` | `Entregabilidade de e-mail: 12 correções para cair na caixa de entrada` |
| Tipo de página errado | `Planos que crescem com você` | `Preços da Acme: planos e custos` |
| Marca primeiro em uma marca desconhecida | `Acme \| Gestão de projetos para agências` | `Gestão de projetos para agências \| Acme` |
| Promessa que a página quebra | `Modelos de CRM grátis` (um único modelo pago) | `Modelo de CRM para pequenos times (Google Sheets)` |

## Auditorias em massa

Trabalhe a partir de uma exportação de rastreamento (URL, título, H1, tamanho, status de indexabilidade) e, se disponível, das consultas do Search Console por página. Devolva as mudanças em uma tabela que o dono possa aprovar linha a linha:

```markdown
| Página | Título atual | Título proposto | Motivo |
|------|---------------|----------------|--------|
| /pricing | Planos que crescem com você | Preços da Acme: planos e custos | Corresponde à consulta "preços acme" |
```

Dê 2 a 3 opções apenas para as páginas que mais importam (páginas que mais geram receita, top 5 de ranqueamento com CTR fraco). Para a cauda longa, uma proposta por página mantém a revisão rápida.
