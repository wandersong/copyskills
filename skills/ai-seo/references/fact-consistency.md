# Consistência de fatos: as suas próprias fontes concordam entre si?

A [precisão das respostas](answer-accuracy.md) parte do que um assistente disse e rastreia de volta. Esta checagem parte do seu lado. Quando duas das suas próprias páginas declaram um fato de formas diferentes, um assistente pode citar qualquer uma delas, e o bot de chat ou de suporte do seu próprio site também. Conserte esses conflitos primeiro e uma classe inteira de vereditos "falso" e "defasado" desaparece antes de você rodar um único prompt.

É também como se constrói o primeiro registro de afirmações (claims ledger), a lista contra a qual o loop de claim-drift de **marketing-loops** confere cada mudança de produto.

## Conteúdo
- [Quando rodar](#quando-rodar)
- [1. Escolha os fatos](#1-escolha-os-fatos)
- [2. Liste todas as superfícies que os declaram](#2-liste-todas-as-superfícies-que-os-declaram)
- [3. Cite, não parafraseie](#3-cite-não-parafraseie)
- [4. Compare e classifique](#4-compare-e-classifique)
- [5. Nomeie uma fonte de verdade e um responsável](#5-nomeie-uma-fonte-de-verdade-e-um-responsável)
- [6. Pergunte às suas próprias superfícies de IA](#6-pergunte-às-suas-próprias-superfícies-de-ia)
- [7. Conserte em ordem](#7-conserte-em-ordem)
- [Relatório](#relatório)
- [Exemplo](#exemplo)

## Quando rodar

- Antes da primeira auditoria de precisão das respostas, para que as correções dela não briguem entre si
- Depois de uma mudança de preço, renomeação de plano, rebrand ou funcionalidade aposentada
- Antes de lançar ou retreinar um agente de IA que responde a partir do seu site ou docs (chat do site, bot da central de ajuda, assistente dentro do app)
- Quando o time de vendas ouve de prospects um preço, limite ou termo que ninguém reconhece

## 1. Escolha os fatos

Comece com 10 a 20 fatos que mudam uma decisão de compra. A maioria está nestas famílias:

| Família | Exemplos |
|---|---|
| Preço | Preço por plano, unidade de cobrança (por usuário, por workspace, por uso), mensal vs. anual, moeda |
| Trial e plano gratuito | Duração do trial ou do piloto, o que inclui, se exige cartão, limites do plano gratuito |
| Planos | Nomes dos planos, quais funcionalidades ficam em qual plano, limites de uso, excedente |
| Integrações | A lista completa, e quais são nativas, feitas por parceiros ou via conector de terceiros |
| Segurança e compliance | Certificações e o tipo delas (SOC 2 Tipo I vs. Tipo II), SSO e qual plano o tem, residência de dados, DPA |
| Termos do contrato | Cancelamento, prazo de aviso, reembolsos, renovação automática, prazo mínimo |
| Implantação | Tempo de implementação, o que o cliente precisa fazer, o que o suporte cobre |

## 2. Liste todas as superfícies que os declaram

- **Páginas do site**: preços, comparação de planos, FAQ, páginas de funcionalidades e de integrações, página de segurança ou de confiança, páginas de comparação e de alternativas, landing pages de anúncios
- **Docs e jurídico**: central de ajuda, docs de API, changelog, termos, modelo de formulário de pedido, DPA
- **Conteúdo antigo**: posts de blog, anúncios de lançamento e páginas de webinar que citam um preço ou limite
- **Cópias legíveis por máquina**: JSON-LD de Product/Offer (veja **schema**), `llms.txt` ou um arquivo markdown de preços, um pacote OKF (veja [okf.md](okf.md))
- **Superfícies de IA que você opera**: chat do site, bot da central de ajuda, assistente no app, qualquer agente público ou endpoint MCP
- **Perfis**: G2, Capterra, marketplaces de apps, Crunchbase, LinkedIn (veja [positioning-and-consensus.md](positioning-and-consensus.md))

Busque no seu próprio domínio as palavras-chave de cada fato (`site:yourdomain.com "free trial"`, mais a busca do seu site), já que a cópia defasada costuma estar em uma página que ninguém considera uma página de preços.

## 3. Cite, não parafraseie

Para cada fato em cada superfície, registre a frase exata, a URL e a data em que você a leu. Uma paráfrase esconde a diferença: "a partir de US$ 49" e "US$ 49 por usuário, cobrado anualmente" se resumem à mesma coisa e significam preços diferentes.

Leia o texto HTML servido, não só a página renderizada. Um preço que só existe em uma imagem, uma calculadora ou um script já é um achado por si só (veja [agent-readiness.md](agent-readiness.md)). Se uma superfície deveria declarar um fato e não declara, registre "não declarado". As omissões também são achados.

## 4. Compare e classifique

| Tipo | Como aparece |
|---|---|
| **Conflito** | Dois valores para um mesmo fato: um trial de 14 dias na página de preços, 30 dias no FAQ |
| **Defasado** | Um valor antigo deixado para trás: o nome de um plano aposentado em um artigo de ajuda |
| **Deriva de escopo** | Mesmo número, condição diferente: por usuário vs. por workspace, cobrança mensal vs. anual, "SSO" sem plano nomeado |
| **Omissão** | Uma lista que deixa itens de fora: a página de integrações lista cinco CRMs, os docs listam quatro |
| **Absoluto vs. qualificado** | O marketing diz "cancele quando quiser", os termos exigem 30 dias de aviso |
| **Sem sustentação** | Uma afirmação que nenhuma fonte de verdade apoia: uma certificação em uma landing page, mas não na página de confiança |
| **Máquina vs. humano** | O preço do JSON-LD ou do `llms.txt` difere do preço visível |

## 5. Nomeie uma fonte de verdade e um responsável

O texto de marketing é uma cópia de um fato, não a fonte dele. Para cada fato, anote onde mora o valor real e quem pode alterá-lo:

| Fato | Fonte de verdade usual | Responsável usual |
|---|---|---|
| Preço, unidade de cobrança, limites | Sistema de cobrança ou configuração de preços | Produto ou financeiro |
| Termos do contrato | Termos e formulário de pedido | Jurídico |
| Certificações, SSO, residência de dados | Página de confiança respaldada pelo relatório de auditoria | Segurança |
| Funcionalidades por plano, integrações | Produto e docs | Produto |

Depois mantenha o resultado como um registro de afirmações:

| Fato | Valor | Fonte de verdade | Responsável | Superfícies que o declaram | Status |
|---|---|---|---|---|---|
| Duração do trial | 14 dias, sem cartão | Configuração de cobrança | Produto | preços, FAQ, artigo de ajuda, chat do site | O FAQ diz 30 dias: corrigir |

## 6. Pergunte às suas próprias superfícies de IA

Comparar páginas entre si pega conflitos. Não pega um fato que nunca entrou no conhecimento do bot, porque nada o contradiz. Então faça a cada superfície de IA que você opera as perguntas dos compradores diretamente e registre as respostas com os vereditos de [answer-accuracy.md](answer-accuracy.md).

- **Faça perguntas de lista e perguntas de sim/não.** "Com quais CRMs vocês integram?" pode deixar de fora um item que "Vocês integram com [um CRM específico]?" acerta. A recuperação costuma responder à pergunta estreita e perder o item na pergunta ampla.
- **Peça o qualificador.** "Posso cancelar quando quiser? Há prazo de aviso?" mostra se o bot carrega os termos ou só a frase de marketing.
- **Pergunte do jeito que os compradores falam.** "Existe um piloto?", "Posso testar antes?" e "Vocês têm um trial gratuito?" podem puxar páginas diferentes.
- **Rode cada pergunta várias vezes**, e de novo após cada reindexação. Uma resposta limpa prova pouco.

## 7. Conserte em ordem

Classifique cada divergência com a escala de gravidade de [answer-accuracy.md](answer-accuracy.md) e conserte da fonte para fora:

1. **Confirme a fonte de verdade.** Se o jurídico e a cobrança discordam, isso é uma decisão deles, não uma edição de texto.
2. **Páginas que compradores e crawlers mais acessam**: preços, comparação de planos, FAQ, página de segurança.
3. **Cópias legíveis por máquina**: dados estruturados, `llms.txt`, feeds.
4. **Conteúdo antigo**: atualize o fato com uma data, ou redirecione a página se ela não tem outra função.
5. **Superfícies de IA que você opera**: ressincronize ou reindexe e depois faça as mesmas perguntas de novo.
6. **Perfis e diretórios**, depois pedidos de correção factual a terceiros.

A redação de preço, contrato e compliance vai ao responsável para aprovação antes de ir ao ar. Não resolva um conflito apagando o fato em todo lugar. Um fato ausente é preenchido a partir da página de outra pessoa, muitas vezes uma mais antiga.

## Relatório

1. Os fatos checados, as superfícies lidas e a data da captura
2. As divergências por tipo e gravidade, cada uma com as duas citações e as URLs
3. O registro de afirmações, com uma fonte de verdade e um responsável por fato
4. As respostas das superfícies de IA que discordaram do registro, com a redação da pergunta
5. A lista de correções em ordem, com a frase exata de substituição para cada página
6. O que não pôde ser checado (páginas fechadas, PDFs atrás de formulário, um bot que você não consegue consultar)

## Exemplo

A Northwind Forms (um construtor de formulários fictício) confere quatro fatos no site e no bot de suporte:

| Fato | Página de preços | Em outro lugar do site | Bot de suporte | Tipo |
|---|---|---|---|---|
| Trial | "14 dias de teste grátis" | FAQ: "Teste grátis por 30 dias" | "30 dias" | Conflito; o bot segue o FAQ |
| SSO | Apenas o plano Business | Página de segurança: "SSO em todos os planos pagos" | "Sim" (sem plano nomeado) | Conflito e deriva de escopo |
| Integrações | Lista 6 | A central de ajuda lista 5, sem sincronização de planilhas | A pergunta de lista recebe 5; perguntado diretamente sobre a sincronização de planilhas, diz que sim | Omissão |
| Cancelamento | "Cancele quando quiser" | Termos: 30 dias de aviso nos planos anuais | "Cancele quando quiser" | Absoluto vs. qualificado |

A configuração de cobrança diz 14 dias, então o FAQ muda primeiro, e o bot é reindexado e questionado de novo. A linha de SSO da página de segurança vai para o responsável de segurança. O texto de cancelamento vai para o jurídico com os termos citados ao lado.
