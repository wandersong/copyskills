# Playbook de Google Search (B2B)

Regras operacionais guiadas por intenção para o Google Ads: onde gastar primeiro, como estruturar a conta, quando afrouxar os tipos de correspondência e como manter o smart bidding apontado para receita em vez de preenchimentos de formulário sem valor. Para a mecânica de geração de RSAs, veja [rsa-output-spec.md](rsa-output-spec.md).

## Conteúdo

- A escada de intenção
- Lances na marca (e o teste de pausa)
- Capturar antes de criar
- Estrutura da conta
- Palavras-chave e tipos de correspondência
- Palavras-chave negativas
- O ritual semanal dos termos de busca
- Lances por volume de conversão
- Conversões offline
- Quality Score e landing pages
- PMax para B2B
- Benchmarks e o scorecard semanal

## A escada de intenção

A verba abre degrau por degrau: cada nível só é liberado depois que o de baixo prova que converte em *pipeline*:

1. **Marca**: "eles querem você" (nome da marca, marca + preços/login). Cliques mais baratos, maior conversão. Sempre ligada.
2. **Não marca de alta intenção**: pronto para comprar ("software de cold email", "melhor CRM para agências"). O centro de lucro; a maior parte da verba vive aqui.
3. **Concorrente**: avaliando alternativas ("alternativa ao [concorrente] / vs"). CPC maior, CVR menor; rode de forma seletiva, com páginas de comparação dedicadas.
4. **Ciente do problema**: tem o problema, não está comprando ("como escalar outbound"). Payback mais longo; só depois que os níveis 1–2 funcionarem.
5. **Demand gen/awareness**: amplo, Display, YouTube. Por último, só com verba sobrando.

**Não pule degraus.** Gastar amplo antes de ter prova de alta intenção é como contas B2B queimam orçamentos sem nada no CRM.

## Lances na marca (e o teste de pausa)

Dê lances na marca por padrão: se você não der, os concorrentes darão, e você paga em negócios perdidos, não em cliques. A exceção: se você é o único anunciante e o orgânico domina toda a SERP, teste pausar a marca e observe as **conversões totais da marca (pagas + orgânicas)**, não só as pagas. Se o total se mantiver, você estava se canibalizando; se cair, religue. Limite a verba da marca: ela raramente precisa de muito, e orçamentos compartilhados deixam a marca comer tudo (veja abaixo).

## Capturar antes de criar

A busca **colhe a demanda existente**; ela não consegue criar demanda. Se a sua categoria tem volume de busca quase zero, diga isso e coloque a verba mais acima no funil (LinkedIn/Meta/YouTube), em vez de forçar palavras-chave que ninguém digita. A criação de demanda acontece nas redes sociais; a Busca é onde você a pega aterrissando.

## Estrutura da conta

Divisão mínima viável, cada uma com **orçamento independente**:

- **Marca** (orçamento próprio, nunca compartilhado)
- **Não marca de alta intenção** (uma campanha, grupos de anúncios temáticos por solução)
- **Concorrente** (orçamento e mensagem próprios: a economia de CPC/CVR é diferente)
- **Remarketing** (separado da Busca)

Por que orçamentos independentes: em um orçamento compartilhado, a campanha mais barata e de maior conversão (sempre a marca) deixa à míngua as de que você realmente precisa de dados. A conta parece lucrativa no papel e é cega em tudo o que importa.

- **Grupos de anúncios temáticos, não SKAGs:** 5–15 palavras-chave estreitamente relacionadas que compartilham uma intenção, respondíveis por uma promessa. Se duas palavras-chave precisam de landing pages ou propostas de valor diferentes, divida o grupo. 2–3 RSAs por grupo de anúncios.
- **Regra de consolidação:** uma campanha que não consegue chegar a ~15–30 conversões/mês não consegue alimentar o smart bidding: una-a a outra. Menos campanhas, bem alimentadas, vencem estruturas elaboradas em B2B de baixo volume.
- **Configurações padrão a mudar em toda nova campanha de Search:** DESLIGUE Search Partners e a Rede de Display até que provem o valor; defina a segmentação de local para **"Presença"** (pessoas fisicamente na geografia-alvo: o padrão "presença ou interesse" atende pessoas apenas interessadas nela); lembre que a segmentação de idioma depende do idioma da interface do Google do usuário, não do idioma da busca.
- **Não compita contra você mesmo:** a mesma palavra-chave no mesmo tipo de correspondência em vários grupos de anúncios divide seus dados e dá lance contra a sua própria conta. Use negativas para direcionar cada busca para exatamente uma casa.

## Palavras-chave e tipos de correspondência

Levante palavras-chave a partir de como os **compradores descrevem o problema** (linguagem das calls de vendas, seu próprio relatório de termos de busca, copy de anúncios de concorrentes), não de como você descreve o produto. Uma palavra-chave com 50 buscas/mês e intenção clara vence uma com 5.000 e intenção mista. Etiquete cada palavra-chave por nível de intenção.

**Progressão de tipos de correspondência, nesta ordem:**

1. Comece os termos de alta intenção em **Frase + Exata** (a Exata ainda corresponde a variações próximas; a Frase é a cavalo de batalha do B2B), CPC manual ou Maximizar Conversões enquanto o volume é baixo.
2. Garimpe o relatório de termos de busca toda semana (ritual abaixo).
3. Introduza a **Ampla só depois de**: 30+ conversões/mês na campanha, E smart bidding ativo, E uma lista de negativas apertada. Ampla sem as três coisas é uma doação ao Google.

O **AI Max for Search** segue o mesmo gate. Ele corresponde a buscas além da sua lista de palavras-chave, pode reescrever o texto do anúncio para se ajustar à busca e pode enviar cliques para outra página do seu site (expansão de URL final). Foi feito para as perguntas mais longas e específicas que os compradores digitam hoje, mas em B2B também pode levar um comprador a uma página de carreiras ou a um post de blog. Se for testá-lo: exclua URLs que não devem receber tráfego de anúncios, revise no ritual semanal os termos de busca e as landing pages que ele escolheu e compare com uma campanha sem ele.

## Palavras-chave negativas

Listas iniciais para aplicar na montagem:

- **Lixo universal:** grátis (free), barato (cheap), vagas (jobs), salário (salary), contratando (hiring), carreira (career), estágio (intern), estudante (student), curso (course), tutorial, treinamento (training), certificação (certification), pdf, template, reddit, wiki, login (exceto em campanhas de marca)
- **Intenção de pesquisa:** "o que é", "como", "exemplos", "significado", "definição"
- **Colisões de categoria:** termos que a sua categoria compartilha com uma categoria sem relação (vende sales engagement? negative "employee engagement")
- **A sua marca como negativa nas campanhas de não marca**: direciona o tráfego de marca para a campanha de marca, onde ele pertence

**Pegadinha da mecânica dos tipos de correspondência:** a negativa ampla exige que TODAS as suas palavras estejam presentes (em qualquer ordem): a negativa ampla "free trial" **não** bloqueia "free" sozinha. A negativa de frase bloqueia frases em ordem; a negativa exata bloqueia só aquela busca exata. A maioria dos bloqueios excessivos e insuficientes acidentais vem daqui.

**Não exagere nas negativas:** cada negativa estreita o alcance, e isso se acumula rápido em volumes B2B. Negative o claramente errado, não o apenas incerto: um termo ambíguo merece mais dados antes de ser cortado.

## O ritual semanal dos termos de busca

Uma vez por semana, por campanha, três passadas:

1. **Desperdício:** termos com gasto (3+ cliques) e zero conversões → negative os irrelevantes.
2. **Vencedores:** termos de busca que convertem e ainda não são palavras-chave → adicione como Exata/Frase no grupo de anúncios certo.
3. **Deriva:** correspondências amplas/de frase puxando significados adjacentes, mas errados → aperte o tipo de correspondência ou negative a deriva.

## Lances por volume de conversão

| Conversões/mês (campanha) | Estratégia |
|---|---|
| 0–15 | CPC manual ou Maximizar Conversões (sem meta) |
| 15–30 | Maximizar Conversões |
| 30+ estáveis | CPA desejado (tCPA): defina igual ou ligeiramente acima do seu real dos últimos 30 dias |
| Valores reais de receita voltando | ROAS desejado (tROAS) |

Regras práticas: o smart bidding precisa de ~30 conversões em 30 dias por campanha para aprender. Defina o tCPA perto do real: uma meta agressivamente baixa sufoca a entrega (o Google simplesmente para de dar lances). Mova as metas em **passos de ±10–15% e espere 1–2 semanas**; toda mudança reinicia o aprendizado, então não faça edições em pânico dentro da janela de aprendizado. Mecânica de orçamento: as campanhas podem gastar até **2× o orçamento diário** em um dia (o Google equilibra no mês: um gasto excessivo em um único dia é normal); uma campanha limitada por orçamento que converte muitas vezes *reduz* o CPA quando você sobe o orçamento, porque o smart bidding limitado rende menos.

## Conversões offline

O movimento de maior impacto em uma conta B2B do Google: **importar os resultados do CRM** (SQL, oportunidade, closed-won) de volta para o Google via GCLID + importação de conversões offline ou uma integração nativa de CRM, com valores reais de negócio. Até lá, o smart bidding otimiza para preenchimentos de formulário e compra lixo para você (veja a armadilha de otimizar para qualidade em [b2b-paid-playbook.md](b2b-paid-playbook.md)). Cliques B2B fecham em 60–180 dias: as contagens de conversão dentro da plataforma nunca dirão a verdade sozinhas. Concilie com o CRM todo mês; o CRM vence.

## Quality Score e landing pages

O QS (1–10, por palavra-chave) = CTR esperado + relevância do anúncio + experiência da landing page. QS baixo significa pagar mais pela mesma posição: **conserte o componente fraco antes de subir o lance.** Regras de landing page que o movem: message match (a headline da página ecoa a promessa do anúncio e a busca, não uma homepage genérica); um trabalho e um CTA por página; velocidade; prova acima da dobra. **O tamanho do formulário é um portão de intenção:** formulários curtos compram volume com menor qualidade, formulários mais longos e qualificados compram menos e melhor: combine-o com o que você está devolvendo como evento de conversão.

## PMax para B2B

Ranking de valor: **Search de marca > Search não marca de alta intenção > remarketing > PMax > demand-gen amplo.** O PMax só merece verba depois que as vitórias mais baratas e claras estiverem esgotadas. Nunca o rode como primeira campanha, com rastreamento fraco ou com orçamentos minúsculos.

Guardrails quando for rodá-lo: **exclusões de marca** no nível da conta (ou ele canibaliza a Search de marca e fica com o crédito); sinais de público a partir de dados first-party; palavras-chave negativas desde o primeiro dia; conversões offline importadas *antes* de escalá-lo; confira no CRM a qualidade dos leads do PMax por campanha: se eles viram pipeline à metade da taxa dos leads da Search, o PMax é barato na aparência e caro na realidade. O Google gera automaticamente um vídeo ruim se você não fornecer um.

Confira a sobreposição com a Search como rotina. Em um estudo de fevereiro de 2025 com 503 contas que gerencia, a Optmyzr (fornecedora de ferramentas de PPC) achou que 91% tinham sobreposição exata de palavras-chave entre Search e PMax, atingindo 56% de 5.768 campanhas de Search. Isso mede o quão comum é a sobreposição; não diz nada sobre quanto gasto ela custa. Para dimensioná-la na sua conta, compare os insights de termos de busca do PMax com as suas palavras-chave de Search e procure termos de marca e de alta intenção que a Search ganharia de forma mais barata.

## Benchmarks e o scorecard semanal

Faixas de Search para SaaS B2B (largas de propósito: ancore nos seus primeiros 30 dias): CTR de marca 8–20%, CVR 15–40%; não marca de alta intenção CTR 2–6%, CVR 3–10%, CPC US$ 8–40+, CPL US$ 80–400+; termos de concorrentes têm CPC maior e CVR menor que o não marca.

Scorecard semanal: exatamente oito números: gasto · leads · CPL · taxa lead→SQL (do CRM) · SQLs · custo por SQL · parcela de impressões da Search · principais termos de busca desperdiçados. Diagnóstico: **Search Lost IS (orçamento)** vs **Lost IS (ranking)** diz se você está limitado por dinheiro ou pelo Ad Rank: problemas diferentes, correções diferentes. Se os oito estão saudáveis e com tendência certa, a conta está saudável.

---

*Linhagem do framework: adaptado (reexpresso e reestruturado) de playbooks de profissionais, em especial o ads-skills de Ivan Falco. Os benchmarks são pontos de partida relatados por profissionais: recalibre contra a sua própria conta.*
