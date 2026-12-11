# Citações vs. recomendações: a escada de visibilidade em IA

Ser citado por um mecanismo de IA e ser recomendado por ele são **dois resultados diferentes, regidos por dois sistemas diferentes**. Uma citação significa que a sua página foi útil o bastante para dela se extrair informação. Uma recomendação significa que o modelo pôs a sua marca na shortlist do comprador. Otimizar para o primeiro não garante automaticamente o segundo, e, para marcas menores, confundir os dois leva a estratégias de conteúdo que podem ativamente ajudar os concorrentes.

Nota de fonte: a análise e os dados desta referência vêm do estudo de 2026 de Lily Ray (Amsive) sobre consultas B2B "best [category] software", de estudos comportamentais da Scrunch e da SimilarWeb e de comentários de John-Henry Scherck (Growth Plays). A taxonomia do mix de citações e as regras de decisão são adaptadas (reexpressas e reestruturadas) da skill ai-citation-mix-strategist da Profound, licenciada sob MIT, com crédito.

## Conteúdo
- [A escada de visibilidade](#a-escada-de-visibilidade)
- [O risco do listicle autopromocional](#o-risco-do-listicle-autopromocional)
- [O que gera recomendações](#o-que-gera-recomendações)
- [Lendo o mix de citações antes de escolher canais](#lendo-o-mix-de-citações-antes-de-escolher-canais)
- [O que vale uma recomendação](#o-que-vale-uma-recomendação)
- [Aplicando isto](#aplicando-isto)

---

## A escada de visibilidade

A visibilidade em IA é uma escada, não um binário. Cada degrau tem critérios de seleção e medição diferentes:

| Degrau | O que significa | O que o rege | Como ver |
|---|---|---|---|
| **1. Recuperado** | O modelo leu o seu conteúdo ao montar a resposta, sem citá-lo | Rastreabilidade, estrutura analisável, relevância para a consulta | Quase invisível; os logs de bots dão pistas |
| **2. Citado** | A sua página aparece como fonte na resposta | Utilidade do conteúdo: estrutura, estatísticas, clareza, atualidade | Ferramentas de acompanhamento de prompts, listas de fontes dos AI Overviews |
| **3. Mencionado** | A sua marca é nomeada no texto da resposta | Reconhecimento de entidade + como a web fala de você | Ferramentas de acompanhamento de prompts |
| **4. Recomendado** | O seu produto está na shortlist que o comprador de fato considera | **Consenso agregado da web**: avaliações, fóruns, analistas, imprensa, vídeo, em grande parte independente do seu próprio conteúdo | Acompanhamento de prompts + o enquadramento em torno da menção |

Os degraus 1 a 3 são sinais legítimos de que o seu conteúdo está funcionando, e a maioria das ferramentas de acompanhamento de prompts os reporta. Mas o degrau 4 é onde o comportamento de compra muda, e ele se conquista de outro jeito: **a citação diz se o seu conteúdo é útil para consulta; a recomendação é, na maior parte, um reflexo do que a web mais ampla diz sobre você**, tenha você publicado um guia sobre o tema ou não.

Há também um degrau-sombra: **recomendado contra**. Em prompts detalhados e cheios de requisitos, os modelos cada vez mais nomeiam produtos que um comprador deveria *evitar* para o seu caso de uso, com fontes. O prejuízo de um consenso fraco de terceiros deixou de ser só a ausência na shortlist: pode ser uma exclusão explícita. Isso faz monitorar o *enquadramento* em torno das suas menções (favorável / neutro / com ressalvas / negativo), e não apenas contá-las, parte do trabalho.

**Reparando uma fraqueza que os modelos repetem.** Enfrente-a em público, com especificidades, a partir de uma pessoa real. O cliente de um profissional foi "massacrado" no tempo de implementação; ao longo de 1,5 a 2 anos, posts do fundador sobre o processo, guias sobre prazos reais e um "4 a 8 semanas" concreto na página de implementação mudaram como os modelos o descreviam (anedota, Harpreet Singh no podcast de Edward Sturm, set/2026). Mais em [positioning-and-consensus.md](positioning-and-consensus.md).

---

## O risco do listicle autopromocional

A tática comum de publicar um guia "best [category] software", se ranquear em 1º e deixar que isso molde tanto a busca orgânica quanto as respostas de IA agora tem um retorno que depende do estágio.

**Os dados:** Lily Ray (Amsive) analisou 100 consultas B2B "best [category] software" em três datas na primavera de 2026. Em todo o conjunto, os listicles autopromocionais ganharam 323 citações em AI Overviews, e em 224 delas (**69% das citações**) a resposta deixou a marca que publicou fora das recomendações, apontando os compradores para os concorrentes.

**O mecanismo:** o modelo trata o seu guia como uma fonte sobre a *categoria*. Ele extrai de bom grado os nomes dos concorrentes, as comparações e os critérios de avaliação que você compilou, e depois faz a recomendação a partir do consenso de toda a web, onde os players estabelecidos dominam. Para uma marca emergente, um guia de compra autopromocional pode funcionar como **um voto nos seus concorrentes**: você fez a pesquisa que ajuda o modelo a descrevê-los.

**A divisão por estágio:**

- **Líderes de categoria estabelecidos** ficam com os dois resultados. Os guias deles ganham citações *e* as marcas deles são recomendadas, porque analistas, sites de avaliação e discussões em fóruns já os validam. Para líderes, um guia de compra definitivo é muito vantajoso: molda como a categoria inteira (concorrentes inclusos) é descrita.
- **Marcas emergentes** podem ganhar a citação e até moldar o enquadramento da categoria, mas perdem a recomendação. Não é um resultado perdido, já que influenciar como um LLM define a categoria e seus critérios de avaliação é trabalho real de posicionamento, mas não é a colocação na shortlist que a tática promete.

**O que isso muda (e o que não muda):** guias de compra genuinamente úteis ainda têm lugar em uma estratégia de conteúdo B2B em qualquer estágio. O que muda é a expectativa e a divisão do investimento. Se você ainda não é a escolha do consenso, direcione o esforço para os sinais fora do site que de fato regem as recomendações (abaixo), em vez de publicar uma enxurrada de listicles em que você mesmo se ranqueia.

**Uma terceira opção entre se ranquear em 1º e não escrever o guia:** nomeie primeiro o líder da categoria, diga com honestidade o que ele faz bem e depois mostre os casos específicos em que o seu produto vai além (padrão de profissionais, set/2026). Isso soa como uma fonte justa, que é o que os modelos estão começando a filtrar.

---

## O que gera recomendações

A recomendação é um sinal de consenso. Os insumos que os modelos pesam moram, na maior parte, fora do seu site:

| Canal | Por que move as recomendações | Skill relacionada |
|---|---|---|
| **Plataformas de avaliação** (G2, Capterra, TrustRadius, lojas de apps) | Validação de terceiros que os modelos tratam como evidência de legitimidade | customer-research (loops de geração de avaliações) |
| **Cobertura de analistas** (Gartner, Forrester, relatórios do setor) | Enquadramento de categoria de alta autoridade; os modelos repetem as shortlists dos analistas | public-relations |
| **Comunidades e fóruns** (Reddit, HN, Slack/Discord, fóruns de nicho) | A discussão espontânea de profissionais é muito recuperada e difícil de falsificar | community-marketing |
| **Mídia espontânea e PR** | Fontes independentes repetindo o seu posicionamento além do seu próprio site | public-relations |
| **Vídeo e podcasts** | Cada vez mais recuperados; as transcrições carregam associações de marca + categoria | video, social |

O teste a aplicar antes de investir em mais um guia em que você se ranqueia: *se um modelo ignorasse tudo no nosso domínio, o resto da web ainda nos colocaria na shortlist?* Se não, essa lacuna é a prioridade. O discurso de AEO costuma parar em "estamos na resposta?"; a pergunta melhor é "somos críveis o bastante para sermos recomendados?"

O lado animador: conquistar uma recomendação de IA é mais difícil de manipular do que um bom ranking de busca jamais foi. A estratégia durável é a mesma em todo estágio: seja a melhor opção para um conjunto claro de compradores e dê a esses compradores motivos para falar de você em público, onde os modelos conseguem recuperar.

---

## Lendo o mix de citações antes de escolher canais

"Faça mais PR" e "poste no Reddit" são palpites até você saber quais fontes os mecanismos de fato citam para os seus prompts. O mix difere muito por mecanismo e setor. A análise da Profound de 11,84 bilhões de citações em oito modelos e 29 setores achou que cerca de 57% foram para sites operados por empresas no geral, com o ChatGPT em 47% e o Gemini em 69%; em 24 de 29 setores, o cliente mediano da Profound recebeu mais citações de sites de marcas do que de fontes espontâneas ou sociais (Profound, julho de 2026). A Profound vende acompanhamento de visibilidade em IA, então trate isso como pesquisa de fornecedor. Ahrefs Brand Radar, Semrush, Peec AI e Otterly também reportam domínios citados que você pode classificar do mesmo jeito.

**Classifique toda fonte citada** em uma amostra estável de prompts, dividida por mecanismo e cluster de prompts:

| Classe | Exemplos | Agrupamento |
|---|---|---|
| Seu próprio site | Produto, docs, preços, blog | Próprio (Owned) |
| Site de concorrente ou de empresa adjacente | A página de comparação de um rival, os docs de um parceiro | Próprio (de outra pessoa) |
| Editorial espontâneo | Imprensa especializada, avaliações independentes, newsletters | Espontâneo (Earned) |
| Autoridade institucional ou primária | Órgãos de normas, governo, universidades, empresas de análise | Espontâneo |
| Wire de PR | Distribuição de comunicados de imprensa | Espontâneo |
| Social e conteúdo gerado por usuários | Reddit, YouTube, LinkedIn, fóruns | Comunidade |
| Marketplace, diretório ou plataforma de avaliação | G2, Capterra, lojas de apps, Amazon | Comunidade |
| Outro ou desconhecido | Qualquer coisa que você ainda não consegue classificar | Não classificado |

Diagnostique com as classes granulares; reporte aos executivos com os três agrupamentos. Separe as fontes que citam *você* das fontes que só moldam a resposta ao redor.

**Depois siga o mix:**

- **Os mecanismos já citam sites de empresas, e o seu não tem os fatos:** fortaleça primeiro o conteúdo próprio. Declare fatos específicos e atuais na página que deveria ser a dona deles.
- **Fontes editoriais ou institucionais dominam:** busque cobertura espontânea e inclusão por analistas. A skill **link-building** transforma as páginas citadas em uma lista de prospecção.
- **As comunidades contribuem de forma material:** participe onde conseguir fazê-lo com honestidade e em seu próprio nome. Pule as comunidades que os mecanismos não citam.
- **Páginas de concorrentes são citadas:** leia-as pelos fatos e enquadramentos que faltam em você. Não as copie.
- **Os mecanismos discordam:** planeje por mecanismo. Uma média misturada pode esconder comportamentos opostos.

Remeça na mesma coorte de prompts ao longo do tempo; os mixes mudam com atualizações de recuperação (veja a seção de volatilidade em [agent-readiness.md](agent-readiness.md)).

---

## O que vale uma recomendação

Dois estudos comportamentais quantificaram a diferença entre os degraus:

- **Scrunch** (painel opt-in ligando conversas com IA ao comportamento posterior na web, comparado com a linha de base de cada usuário: observacional, não um experimento controlado): uma recomendação genuína ("uma ótima opção é X") foi associada a pessoas buscando, visitando e avaliando uma marca **cerca de duas vezes mais** do que uma menção de passagem. Para usuários sem engajamento recente observado com a marca, uma recomendação foi seguida, em uma semana, por **+182% de buscas de marca, +117% de visitas ao site e +185% de visualizações de produto**.
- **SimilarWeb** (milhares de jornadas reais de usuários, sete dias após a resposta): quando o ChatGPT recomendou uma marca, ela recebeu **cerca de 2,5× mais novos visitantes** na semana seguinte do que os concorrentes deixados de fora da lista.

**O ponto cego de atribuição:** nos dados da SimilarWeb, só cerca de **9%** dessas visitas pós-recomendação chegaram como tráfego de referência de IA visível; a maior parcela chegou por busca de marca, e direto e outros canais formaram o resto, indistinguíveis de visitantes orgânicos comuns. As recomendações de IA já estão mandando compradores reais e engajados, mas a atribuição padrão subnotifica o toque da IA.

**Tríade de medição** (nenhum sinal sozinho é completo; juntos dão uma leitura confiável):

1. **Acompanhamento de prompts de IA**: se e como você é mencionado/recomendado em respostas de LLMs, mesmo quando nenhum clique chega (ferramentas na seção Monitoramento do SKILL.md). Acompanhe o enquadramento em torno das menções (recomendado, neutro, com ressalvas ou recomendado contra), não só a contagem.
2. **Atribuição autorrelatada**: um campo "como você ficou sabendo de nós?" capta compradores cuja jornada começou em um chat de IA, mas que chegaram por busca de marca ou direto. Adicione uma opção de IA com uma pergunta de acompanhamento, "O que você digitou?", para que os compradores lhe entreguem prompts reais para acompanhar. Os UTMs de referência do ChatGPT subcontam, e a receita de AI Overview não consegue ser separada do orgânico no analytics, então esse campo costuma ser o sinal mais claro que você tem.
3. **Gravações de ligações de vendas**: a linguagem dos próprios compradores muitas vezes revela que uma conversa com IA moldou a shortlist muito antes de qualquer preenchimento de formulário.

Observe também o **volume de busca de marca** como um proxy: aumentos sustentados sem uma campanha correspondente são, cada vez mais, a influência da IA aparecendo com outro nome.

---

## Aplicando isto

- **Auditando uma marca estabelecida:** guias de compra e conteúdo de comparação têm alta alavancagem: publique a versão definitiva e molde os critérios de avaliação da categoria.
- **Auditando uma marca emergente:** publique os guias genuinamente úteis de que o seu ICP precisa, mas alinhe as expectativas (citação e enquadramento, não recomendação no curto prazo) e reequilibre o investimento para avaliações, comunidades, analistas e mídia espontânea.
- **Reportando:** reporte a escada, não um único número de "visibilidade em IA": recuperado/citado/mencionado/recomendado, mais o enquadramento das menções. Uma contagem de citações subindo com uma taxa de recomendação estável é uma lacuna específica e diagnosticável: a web ainda não corrobora o seu conteúdo.
- **Checagem de risco:** para consultas cheias de requisitos na sua categoria, confira se os modelos recomendam *contra* você e rastreie as fontes que eles citam quando o fazem.
