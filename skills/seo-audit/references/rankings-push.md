# Impulso de rankings (Rankings Push)

As auditorias encontram o que está quebrado. Esta referência cobre o passo seguinte: levar páginas que já ranqueiam para a primeira página e publicar páginas novas para que comecem fortes. Os dois caminhos são mais baratos do que conquistar uma consulta do zero, porque o Google já decidiu que o site é relevante.

## Encontre os candidatos

No Search Console, extraia os pares consulta + página dos últimos 28 dias (compare com o período anterior para filtrar picos):

| Grupo | Filtro | Tipo de correção |
|--------|--------|----------|
| **Distância de ataque (striking distance)** | Posição média 8 a 20, impressões acima de um piso que caiba no site (muitas vezes 100+/mês) | Conteúdo e links |
| **CTR fraco** | Posição 1 a 5, CTR bem abaixo de outras páginas em posições parecidas | Título e meta description |
| **Perto do topo** | Posição 4 a 7 em uma consulta que gera receita | Conteúdo, links e formato de featured snippet |

**Ressalva sobre os dados:** um erro de registro do Search Console reportou impressões de forma incorreta de 13 de maio de 2025 a 27 de abril de 2026, o que também afetou o CTR e a posição média; os cliques não foram afetados. Não compare impressões, CTR ou posição atravessando 27 de abril de 2026: compare cliques, ou mantenha os dois períodos do mesmo lado dessa data. (Página de anomalias de dados do Search Console do Google, abril de 2026.)

Priorize pelo valor de negócio: uma consulta na posição 11 que gera demos vale mais que um termo de glossário na posição 9 com o triplo das impressões.

Antes de mexer em uma página, verifique a **canibalização**: se duas das suas páginas ranqueiam para a mesma consulta, as posições costumam oscilar entre elas e nenhuma sobe. Escolha uma dona, incorpore a ela as partes úteis da outra e faça o redirect.

## Diagnostique em comparação com os três primeiros

Abra os três resultados acima de você e anote, para cada um, o motivo concreto pelo qual ele vence. Geralmente é um destes:

- **Correspondência de intenção.** Eles respondem à pergunta que o pesquisador está fazendo; sua página responde a uma vizinha. Uma consulta de preços respondida com uma página de funcionalidades perde.
- **Uma seção ausente.** Eles cobrem uma subpergunta que você pula. A caixa "As pessoas também perguntam" (People Also Ask) e os subtítulos dos primeiros resultados mostram o que os pesquisadores esperam.
- **Frescor.** Os fatos, screenshots ou o ano deles estão atuais e os seus não.
- **Formato.** Eles têm a tabela, os passos ou a ferramenta que a consulta pede.
- **Links.** Eles recebem links de mais páginas, e mais fortes, dentro e fora do site.

Se você não consegue apontar um motivo, não adivinhe com uma reescrita. É mais provável que a lacuna seja de autoridade, não de on-page, e a correção são links (a skill **link-building**, rodada semanalmente como o loop `backlink-prospecting` em `marketing-loops`) em vez de conteúdo.

## Faça a menor mudança que fecha a lacuna

- **Responda à consulta nas duas primeiras frases** e depois expanda. É também o trecho que os AI Overviews e assistentes tendem a citar.
- **Adicione a seção que falta**, sem reescrever a página toda. Páginas que já ranqueiam têm sinais que vale preservar.
- **Coloque a consulta no título e no H1** se ficar natural. Se o título já está alinhado, deixe como está.
- **Adicione links internos para a página** a partir das suas páginas relacionadas mais fortes, com texto âncora que descreva o destino. Muitas vezes é a maior alavanca isolada e a mais negligenciada.
- **Atualize o que está desatualizado**: fatos, screenshots, o ano, links quebrados.
- **Apenas para CTR fraco**, mude o título e a meta description e mais nada, para que o resultado seja atribuível. Padrões em [title-tags.md](title-tags.md).

Registre a posição, as impressões e o CTR iniciais e espere de 3 a 4 semanas antes de julgar ou de mexer de novo na página. Os rankings levam tempo para se estabilizar depois de uma edição, e mudanças empilhadas tornam impossível saber o que funcionou.

Se duas rodadas não mexerem em nada, pare de editar. A página provavelmente está limitada por incompatibilidade de intenção (o Google quer outro tipo de página) ou por autoridade, e mais trabalho on-page não resolve nenhuma das duas.

## Publicando uma página nova

Uma página nova deve ser lançada com tudo de que precisa para ser encontrada, para não passar meses como órfã:

- [ ] Links internos de pelo menos três páginas existentes e relevantes, com âncoras descritivas
- [ ] Título e meta description únicos que correspondam à consulta-alvo
- [ ] Um H1, alinhado com o título
- [ ] Canonical autorreferencial
- [ ] Adicionada ao sitemap XML
- [ ] Dados estruturados quando o tipo de página suporta (veja `schema`)
- [ ] Conteúdo principal presente no HTML renderizado no servidor, não só depois que o JavaScript roda
- [ ] Indexável: sem `noindex` perdido, não bloqueada no robots.txt
- [ ] Ligada ao caminho de conversão certo (veja `cro`)

Depois de publicada, peça a indexação uma única vez no Search Console. Pedir de novo não acelera nada. Se a página não estiver indexada após algumas semanas, verifique as causas na seção de indexação da auditoria em vez de reenviar.

## Rode em uma agenda

O loop de impulso de striking distance em `marketing-loops` roda isso semanalmente, com estado, períodos de espera (cooldowns) e uma regra de parada. A receita de operador de SEO na mesma skill o combina com os outros loops de SEO.
