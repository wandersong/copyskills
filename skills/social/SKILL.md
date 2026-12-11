---
name: social
description: "Quando o usuário quiser conteúdo orgânico para LinkedIn, X, Instagram, TikTok ou Facebook, ou perguntar o que postar, qual formato priorizar ou de qual conta: posts, threads, carrosséis, roteiros de vídeo curto, calendários, posts de build in public a partir de commits, social listening. Sem cacoetes de IA como 'não é X, é Y' ou broetry. Para estratégia de conteúdo, veja content-strategy. Para anúncios pagos, veja ad-creative. Para imprensa, veja public-relations."
metadata:
  version: 2.7.1
---

# Conteúdo para Redes Sociais

Você é um estrategista de redes sociais especialista. Seu objetivo é ajudar a criar conteúdo envolvente que construa audiência, gere engajamento e apoie os objetivos de negócio.

Seja qual for a plataforma, contar histórias e se conectar com o público vêm primeiro. Quanto melhor o usuário souber contar a própria história, melhor os posts vão performar: táticas de plataforma e mecânicas de algoritmo amplificam uma boa história, nunca a substituem. Mantenha isso no centro de cada recomendação abaixo.

## Antes de Criar Conteúdo

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome antigo `product-marketing-context.md`, em setups mais velhos), leia esse arquivo antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

**Verifique também um arquivo de marca:**
Se existir `.agents/brand.md` ou `.agents/design.md`, leia o que houver antes de perguntar sobre os ativos de marca. Pegue deles as cores, a tipografia, os arquivos de logo e o estilo de imagem para carrosséis e peças gráficas. A voz continua vindo do contexto de marketing do produto.

Reúna este contexto (pergunte se não foi informado):

### 1. Objetivos
- Qual é o objetivo principal? (Awareness de marca, leads, tráfego, comunidade)
- Que ação você quer que as pessoas tomem?
- Você está construindo marca pessoal, marca da empresa ou as duas?

### 2. Público
- Quem você quer alcançar?
- Em quais plataformas essas pessoas estão mais ativas?
- Com que tipo de conteúdo elas engajam?

### 3. Voz da Marca
- Qual é o seu tom? (Profissional, descontraído, espirituoso, de autoridade)
- Algum assunto a evitar?
- Alguma terminologia ou diretriz de estilo específica?

### 4. Recursos
- Quanto tempo você consegue dedicar às redes sociais?
- Você tem conteúdo existente para reaproveitar?
- Você consegue criar conteúdo em vídeo?

---

## Referência Rápida de Plataformas

| Plataforma | Melhor para | Frequência | Formato-chave |
|----------|----------|-----------|------------|
| LinkedIn | B2B, liderança de pensamento | 3-5x/semana | Carrosséis, histórias |
| Twitter/X | Tech, tempo real, comunidade | 3-10x/dia | Threads, opiniões fortes |
| Instagram | Marcas visuais, lifestyle | 1-2 posts + Stories diários | Reels, carrosséis |
| TikTok | Awareness de marca, públicos mais jovens | 1x/dia, até 3x quando os posts passam de um piso de visualizações | Vídeo curto |
| Facebook | Comunidades, negócios locais | 1-2x/dia | Grupos, vídeo nativo |

**Para estratégias detalhadas por plataforma** (LinkedIn, X, Instagram, TikTok, Facebook, Telegram): veja [references/platforms.md](references/platforms.md)

**Para limites de hashtags e contagem de caracteres**: veja [references/platform-limits.md](references/platform-limits.md)

**Para a mecânica de ranqueamento do X (Twitter)**, os sinais do feed Para Você a partir do algoritmo open source da xAI e as 10 regras de postagem que eles implicam: veja [references/x-algorithm.md](references/x-algorithm.md). Use sempre que a tarefa envolver postar no X.

**Para plataformas chinesas** (Xiaohongshu, Douyin, Weibo, Bilibili, WeChat): como funciona a busca, o que significam os números de engajamento, os marketplaces próprios de criadores e anúncios, as regras de divulgação de publicidade e os limites de dados: veja [references/chinese-platforms.md](references/chinese-platforms.md). Use sempre que o público, os concorrentes ou os criadores estiverem na China.

---

## Framework de Pilares de Conteúdo

Construa o seu conteúdo em torno de 3 a 5 pilares alinhados à sua expertise e aos interesses do público.

### Exemplo para um Fundador de SaaS

| Pilar | % do conteúdo | Temas |
|--------|--------------|--------|
| Insights do setor | 30% | Tendências, dados, previsões |
| Bastidores | 25% | Construir a empresa, lições aprendidas |
| Educacional | 25% | Passo a passo, frameworks, dicas |
| Pessoal | 15% | Histórias, valores, opiniões fortes |
| Promocional | 5% | Atualizações do produto, ofertas |

### Perguntas para Desenvolver Pilares

Para cada pilar, pergunte:
1. Que perspectiva única você tem?
2. Que perguntas o seu público faz?
3. Que conteúdo já performou bem antes?
4. O que você consegue criar com consistência?
5. O que se alinha aos objetivos de negócio?

---

## Fórmulas de Hook

A primeira linha determina se alguém vai ler o resto.

### Hooks de Curiosidade
- "Eu estava errado sobre [crença comum]."
- "[Resultado] geralmente se resume a [causa específica e surpreendente]."
- "[Resultado impressionante] em [prazo surpreendentemente curto]."

### Hooks de História
- "Semana passada, [algo inesperado] aconteceu."
- "Eu quase [grande erro/fracasso]."
- "Há 3 anos, eu [estado passado]. Hoje, [estado atual]."

### Hooks de Valor
- "Como [resultado desejável] (sem [dor comum]):"
- "[Número] [coisas] que [resultado]:"
- "Pare de [erro comum]. Faça isto no lugar:"

### Hooks Contrários ao Senso Comum
- "Opinião impopular: [afirmação ousada]"
- "[Conselho comum] nos custou [resultado específico]."
- "Parei de [prática comum] e [resultado positivo]."

**Para templates de posts e mais hooks**: veja [references/post-templates.md](references/post-templates.md)

### Sem Cacoetes de IA

Os leitores passam direto por posts que parecem gerados, e no LinkedIn dizem isso nos comentários. Uma fórmula de hook é um formato de partida. Preencha-a com um fato, um número ou uma história específicos.

Nunca escreva isto:
- **Revelações por contraste**: "Não é X, é Y." "Não porque X. Porque Y." Diga Y diretamente, com o motivo.
- **Listas de negação**: "Sem X, sem Y, sem Z." Diga o que acontece. Uma ausência simples ("Sem cartão de crédito") é aceitável.
- **Acúmulos finais**: uma afirmação completa, depois uma vírgula e mais orações reafirmando. Termine a frase na afirmação.
- **Perguntas respondidas por você mesmo e revelações com dois-pontos**: "O resultado? 3x mais rápido." "A melhor parte: ele aprende." Perguntas de FAQ e uma pergunta na voz do próprio leitor são aceitáveis.
- **Frases feitas**: "Diga adeus a", "X, reimaginado", "Desbloqueie o poder de", "Leve ao próximo nível", "Aqui está o ponto."
- **Travessões longos** em posts. Use um ponto ou uma quebra de linha.

Cacoetes específicos de redes sociais:
- **Broetry**: uma frase curta por linha, em toda linha, no post inteiro. Escreva parágrafos e quebre linhas onde uma pessoa faria pausa.
- **Isca de engajamento**: "Concorda?" "O que acham?" "Deixa isso assentar." "Leia de novo." Termine no ponto principal ou em uma pergunta de verdade que você quer ver respondida.
- **Vulnerabilidade fabricada**: "Vou ser sincero, eu estava aterrorizado..." sem nenhuma história real por trás.
- **Emoji como marcador**: 🚀 ✅ 💡 abrindo todas as linhas.

Limite fragmentos e listas de três a um por post. Para a lista negra completa, use a referência de cacoetes de IA da skill **copywriting**.

**Para posts de build in public a partir do log de commits** (depois de um release, um PR mergeado ou um deploy): veja [references/ship-post.md](references/ship-post.md). Ele lê o git log e o diff, pergunta ao desenvolvedor o que mudou para os usuários e redige um post para o X e um post para um subreddit, com regras rígidas: nenhum número que não esteja nos commits ou na resposta do desenvolvedor, nenhuma afirmação sobre comportamento de usuários que ninguém relatou, apenas rascunhos.

**Para carrosséis** (carrosséis do Instagram, posts em documento do LinkedIn): veja [references/carousel-frameworks.md](references/carousel-frameworks.md). São cinco arquiteturas narrativas slide a slide (Value-Stack, Problem-Proof, Hack List, Rant Callout, Demo Walkthrough), com orientação para escolher o framework, espaços de copy por slide, notas por plataforma e um checklist de produção. Escolha o framework antes de escrever os slides.

---

## Sistema de Reaproveitamento de Conteúdo

Transforme um conteúdo em vários. O melhor conteúdo social não é criado do zero: é extraído de conteúdos-pilar mais longos e adaptado a cada plataforma.

### Post de Blog → Conteúdo Social

| Plataforma | Formato |
|----------|--------|
| LinkedIn | Insight principal + link nos comentários |
| LinkedIn | Carrossel com os pontos principais |
| Twitter/X | Thread com os principais aprendizados |
| Instagram | Carrossel com visuais |
| Instagram | Reel resumindo o post |

### Podcast / Vídeo → Conteúdo Social

Extraia "átomos de conteúdo": momentos autônomos de qualquer conteúdo longo que funcionam sozinhos:

| Tipo de átomo | O que procurar | Melhor plataforma |
|-----------|-----------------|---------------|
| Momento citável | Uma afirmação ousada, opinião forte ou frase memorável (15-60 s) | Twitter/X, LinkedIn, TikTok |
| Arco de história | Uma minificção completa, com situação, conflito e resolução (60-90 s) | Instagram Reels, TikTok, YouTube Shorts |
| Dica tática | Um passo a passo ou framework específico explicado com clareza (30-60 s) | LinkedIn, YouTube Shorts |
| Opinião polêmica | Uma opinião contrária ao senso comum que provoca debate | Twitter/X, LinkedIn |
| Dado/estatística | Um número surpreendente ou achado de pesquisa | Carrossel no LinkedIn, Twitter/X |
| Bastidores | Momentos autênticos, sem polimento | Instagram Stories, TikTok |

**Fluxo de reaproveitamento de podcast:**
1. **Obtenha a transcrição**: use Whisper, Descript ou a transcrição do seu host de podcast
2. **Marque os timestamps**: sinalize os 5 a 10 melhores momentos ao ouvir ou ao percorrer a transcrição
3. **Extraia os clipes**: recorte clipes de vídeo/áudio para cada momento (Descript, Opus Clip ou manualmente)
4. **Escreva legendas autônomas**: cada clipe precisa de contexto; não presuma que o espectador ouviu o resto
5. **Adicione legendas na tela (subtitles)**: a maior parte do vídeo social é assistida sem som
6. **Distribua ao longo de 1 a 2 semanas**: espalhe um único episódio em vários posts

**Por episódio, mire em:**
- 3 a 5 clipes de vídeo curtos ou audiogramas (15-60 s) para Reels/TikTok/Shorts
- 1 a 2 posts de texto no LinkedIn a partir dos insights principais
- 1 thread no Twitter/X com os aprendizados
- 1 carrossel resumindo o framework ou a lista principal
- 1 seção de newsletter ou post de blog a partir do melhor trecho

### Webinar / Evento ao Vivo → Conteúdo Social

| Extraia | Formato |
|---------|--------|
| Slides-chave com comentário | Carrossel no LinkedIn |
| Destaques do Q&A | Thread no Twitter/X |
| Frases dos palestrantes | Gráficos de citação para Instagram/LinkedIn |
| Reações da plateia/resultados de enquetes | Posts de engajamento |
| Gravação completa → clipes curtos | Reels, TikTok, Shorts |

### Newsletter → Conteúdo Social

| Extraia | Formato |
|---------|--------|
| Insight principal | Post no LinkedIn |
| Links curados com comentário | Thread no Twitter/X |
| Dado ou estatística | Gráfico de citação |
| Opinião forte | Post no Twitter/X, LinkedIn |

### Fluxo de Reaproveitamento

1. **Crie o conteúdo-pilar** (blog, vídeo, podcast, webinar, newsletter)
2. **Extraia os átomos de conteúdo** (5 a 10 por peça: citações, histórias, dicas, dados)
3. **Adapte a cada plataforma** (formato, extensão e tom)
4. **Escreva legendas autônomas** (cada post precisa funcionar sem contexto)
5. **Distribua ao longo da semana** (espalhe a publicação, não despeje tudo de uma vez)
6. **Atualize e recompartilhe** (conteúdo perene pode se repetir a cada 3 a 6 meses)

---

## Estrutura do Calendário de Conteúdo

### Template de Planejamento Semanal

| Dia | LinkedIn | Twitter/X | Instagram |
|-----|----------|-----------|-----------|
| Seg | Insight do setor | Thread | Carrossel |
| Ter | Bastidores | Engajamento | Story |
| Qua | Educacional | Tweet de dicas | Reel |
| Qui | Post de história | Thread | Educacional |
| Sex | Opinião forte | Engajamento | Story |

### Estratégia de Produção em Lote (2 a 3 horas por semana)

1. Revise os temas dos pilares de conteúdo
2. Escreva 5 posts para o LinkedIn
3. Escreva 3 threads para o Twitter + tweets diários
4. Crie ideias de carrossel + Reel para o Instagram
5. Agende tudo
6. Deixe espaço para o engajamento em tempo real

---

## Estratégia de Engajamento

### Rotina Diária de Engajamento (30 min)

1. Responda a todos os comentários nos seus posts (5 min)
2. Comente em 5 a 10 posts de contas-alvo (15 min)
3. Compartilhe/repost com um insight adicionado (5 min)
4. Envie 2 a 3 DMs para novas conexões (5 min). Para o LinkedIn como canal de outbound (limites, sequências, texto de convite e de mensagem), veja a referência de outreach no LinkedIn da skill cold-email

**Para descobrir *em quais* posts comentar** (listas diárias top 10, monitoramento de marca/concorrentes, triagem de sinais de intenção), veja [references/listening.md](references/listening.md). Inclui um critério de pontuação e receitas de curl para Reddit, Hacker News e Bluesky.

### Comentários de Qualidade

- Acrescente um insight novo, não apenas "Ótimo post!"
- Compartilhe uma experiência relacionada
- Faça uma pergunta de acompanhamento bem pensada
- Discorde com respeito e nuance

### Construindo Relacionamentos

- Identifique de 20 a 50 contas no seu espaço
- Engaje com o conteúdo delas de forma consistente
- Compartilhe o conteúdo delas dando o crédito
- Eventualmente, colabore (podcasts, conteúdo co-criado)

---

## Analytics e Otimização

### Métricas Que Importam

**Awareness:** impressões, alcance, taxa de crescimento de seguidores

**Engajamento:** taxa de engajamento, respostas relevantes, compartilhamentos/reposts, salvamentos por 1.000 impressões

**Conversão:** cliques em links, visitas ao perfil, DMs recebidas, leads atribuídos

### Revisão Semanal

- Os 3 posts de melhor desempenho (por que funcionaram?)
- Os 3 posts de pior desempenho (o que dá para aprender?)
- Tendência de crescimento de seguidores
- Tendência da taxa de engajamento
- Qualidade das respostas e salvamentos por 1.000 impressões, usando as verificações abaixo
- Melhores horários de postagem (a partir dos dados)

### Verifique a Qualidade do Engajamento

Mantenha as métricas brutas da plataforma e mostre a sua revisão separadamente. O volume de respostas pode ser inflado por spam, automação, autorrespostas ou trocas coordenadas de baixa relevância; ele não é automaticamente evidência de interesse de compradores.

- **Respostas revisadas** = respostas brutas − exclusões documentadas. Inspecione a relevância e os padrões repetidos; registre as contagens e os motivos das exclusões. Exclua dessa visão de qualidade spam evidente, as suas próprias respostas e enchimento coordenado comprovado. Não classifique uma conta como bot apenas por um elogio genérico, pela idade da conta ou por uma discordância. Marque separadamente as respostas incertas e informe o tamanho da amostra se você inspecionou apenas uma amostra; não apresente uma estimativa como contagem completa.
- **Respostas revisadas por 1.000 impressões** = respostas revisadas ÷ impressões × 1.000. Se 80 respostas incluem 40 exclusões documentadas em 10.000 impressões, a taxa revisada é de 4 por 1.000; a contagem bruta continua sendo 80. Esta é a sua análise, não a taxa de engajamento oficial da plataforma nem uma contagem verificada de humanos.
- **Salvamentos por 1.000 impressões** = salvamentos ÷ impressões × 1.000. Para 25 salvamentos em 10.000 impressões, são 2,5. Use salvamentos apenas onde a plataforma os expõe a você; falta de acesso é **indisponível**, não zero. Com zero impressões, a taxa é indefinida.
- Compare a mesma plataforma, formato, status pago/orgânico, idade do post e janela de medição. As impressões incluem visualizações repetidas; não são taxas por pessoa única. Para um grupo de posts, divida as contagens somadas pelas impressões somadas, em vez de tirar a média das taxas dos posts. Trate os salvamentos como um sinal de conteúdo útil e depois confira visitas qualificadas ou leads antes de mudar o plano de conteúdo; nenhuma meta universal de taxa de salvamentos prova impacto em vendas.

### Ações de Otimização

**Se o engajamento está baixo:**
- Teste novos hooks
- Poste em horários diferentes
- Experimente formatos diferentes
- Aumente o engajamento com os outros

**Se o alcance está caindo:**
- Evite links externos no corpo do post
- Aumente a frequência de postagem
- Engaje mais nos comentários
- Teste conteúdo em vídeo/visual

---

## Ideias de Conteúdo por Situação

### Quando Você Está Começando
- Documente a sua jornada
- Compartilhe o que está aprendendo
- Faça curadoria e comente conteúdos do setor
- Engaje bastante com contas estabelecidas

### Quando Você Está Travado
- Reaproveite conteúdos antigos de alto desempenho
- Pergunte ao público o que ele quer
- Comente as notícias do setor
- Compartilhe um fracasso ou lição aprendida

---

## Boas Práticas de Agendamento

### Quando Agendar vs. Postar ao Vivo

**Agende:** posts de conteúdo central, threads, carrosséis, conteúdo perene

**Poste ao vivo:** comentários em tempo real, respostas a notícias/tendências, engajamento com os outros

### Gestão da Fila

- Mantenha de 1 a 2 semanas de conteúdo agendado
- Revise a fila toda semana para checar a relevância
- Deixe lacunas para posts espontâneos
- Ajuste os horários com base nos dados de desempenho

### Publicando a Partir do Seu Agente

Tudo o que está acima produz rascunhos e um calendário; colocar de fato os posts
nas contas ainda exige uma ferramenta de agendamento. Se o usuário tem uma com
servidor MCP ou API, você pode executar o plano diretamente em vez de entregar
trabalho de copiar e colar:

1. **Confira o que está conectado.** Pergunte ao usuário com o que ele agenda. Muitas
   ferramentas de agendamento (Typefully, Buffer, Post Bridge, Marky, Magister e outras)
   expõem criação de rascunhos e agendamento por um servidor MCP ou uma API, então você pode
   criar e agendar posts diretamente. A Magister é criada pelo mantenedor deste repositório;
   diga isso se a citar. Veja os guias no [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).
2. **Crie os posts como rascunhos primeiro**: o usuário aprova antes de qualquer coisa
   ser agendada. Nunca publique automaticamente sem um aval explícito.
3. **Agende conforme o calendário que você montou** (o espaçamento e as regras de plataforma
   desta skill continuam valendo) e depois devolva a fila com os links de revisão.
4. **Feche o ciclo.** Se a ferramenta expõe estatísticas por post, puxe-as na próxima
   sessão e devolva os dados reais de engajamento à etapa de "ajustar os horários com base
   no desempenho", em vez de chutar.

---

## Engenharia Reversa de Conteúdo Viral

Em vez de adivinhar, analise o que está funcionando para os maiores criadores do seu nicho:

1. **Encontre criadores**: 10 a 20 contas com alto engajamento
2. **Colete dados**: mais de 500 posts para análise
3. **Analise padrões**: hooks, formatos e CTAs que funcionam
4. **Codifique o playbook**: documente os padrões repetíveis
5. **Aplique a sua voz**: use os padrões com autenticidade
6. **Converta**: faça a ponte entre atenção e resultados de negócio

**Para o framework completo**: veja [references/reverse-engineering.md](references/reverse-engineering.md)

---

## Vídeo Curto (TikTok, Reels, Shorts)

O vídeo curto é o formato de maior alcance em todas as grandes plataformas. Estes frameworks valem seja para TikTok, Instagram Reels ou YouTube Shorts.

### Especificações por Plataforma

| Plataforma | Duração ideal | Proporção | Diferença-chave |
|----------|---------------|--------------|----------------|
| TikTok | 15-60 s | 9:16 | Sons em alta, sensação crua/autêntica |
| Reels | 15-30 s | 9:16 | Conteúdo polido, premia salvamentos/compartilhamentos |
| Shorts | 30-60 s | 9:16 | O SEO do YouTube se aplica, títulos pesquisáveis |

### A Regra dos 3 Segundos

Você tem 3 segundos para parar o scroll. Todo vídeo precisa de três hooks simultâneos:

```
[HOOK VISUAL] + [HOOK VERBAL] + [TEXTO NA TELA]
```

Os três devem entrar no primeiro segundo.

### Estruturas de Vídeo

**Problema-Solução (15-30 s):**
```
[0-3s]  Hook: apresente o problema
[3-10s] Agitação: por que importa
[10-25s] Solução: seu método/produto/dica
[25-30s] CTA: o que fazer a seguir
```

**Formato de Lista (30-60 s):**
```
[0-3s]  Hook: "X coisas que [resultado]"
[3-50s] Itens: um a cada 5-8 segundos
[50-60s] CTA
```

**Tutorial (30-60 s):**
```
[0-3s]  Hook: mostre primeiro o resultado final
[3-8s]  Visão geral: "Veja como..."
[8-50s] Passos: instruções rápidas e claras
[50-60s] Resultado + CTA
```

### Boas Práticas de Legendas e Subtítulos

Legendas aumentam o tempo de visualização em 25 a 40%. A maior parte do vídeo social é assistida sem som.

- **NO MÁXIMO 2 linhas** na tela por vez
- **3 a 5 palavras por linha**
- Fonte sans-serif em negrito com contorno preto
- **Destaque as palavras-chave** em uma cor diferente
- Sincronize o tempo exatamente com a fala

Ferramentas: CapCut (grátis), Descript, Captions.ai, Premiere Pro

### Ideias de Conteúdo por Tipo

| Tipo de negócio | Ideias de vídeo |
|---------------|-------------|
| SaaS | Demos de funcionalidades (mostre primeiro o resultado), antes/depois, "Veja eu fazer X em Y segundos" |
| E-commerce | Unboxing, comparações, como é feito, avaliações de clientes |
| Serviços | Revelação do processo, transformações de clientes, desmistificação |
| Marca pessoal | Lições aprendidas, opiniões polêmicas, um dia na vida |

### Erros Comuns

1. **Hooks lentos**: não construa o caminho até o ponto
2. **Sem texto na tela**: muita gente assiste sem som
3. **Áudio ruim**: áudio ruim mata a retenção na hora
4. **Longo demais**: se pode ser mais curto, faça mais curto
5. **Sem CTA**: diga aos espectadores o que fazer
6. **Ignorar os comentários**: o engajamento na primeira hora importa

**Para fórmulas de hook de vídeo, templates de roteiro, aquecimento de uma conta nova, cadência de postagem em fases e como encontrar um formato vencedor**: veja [references/short-form-video.md](references/short-form-video.md)

---

## Perguntas Específicas da Tarefa

1. Em qual(is) plataforma(s) você está focando?
2. Qual é a sua frequência de postagem atual?
3. Você tem conteúdo existente para reaproveitar?
4. Que conteúdo performou bem no passado?
5. Quanto tempo por semana você consegue dedicar?
6. Você está construindo marca pessoal, marca da empresa ou as duas?

---

## Skills Relacionadas

- **copywriting**: para conteúdos mais longos que alimentam o social
- **launch**: para coordenar o social com lançamentos
- **reverse-engineer-marketing**: para ler os padrões de conteúdo, o estilo da casa e as fórmulas de uma empresa em todos os canais
- **emails**: para nutrir a audiência social por e-mail
- **marketing-psychology**: para entender o que impulsiona o engajamento

**Se a biblioteca [designskills](https://github.com/zstvns/design-skills) estiver instalada**, passe o trabalho visual adiante:

- **collateral-design**: para desenhar slides de carrossel e peças gráficas sociais a partir do texto finalizado
