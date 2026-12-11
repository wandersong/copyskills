# Playbook do Algoritmo do X (Twitter)

Como o feed "Para Você" do X ranqueia posts, com base no algoritmo de código aberto da xAI ([xai-org/x-algorithm](https://github.com/xai-org/x-algorithm), release de maio de 2026: o ranqueador Phoenix e o pipeline de compreensão de conteúdo Grox), e o que mudar na sua prática de postagem por causa dele.

**Nota sobre as fontes:** o release publica a *estrutura* do ranqueamento (quais sinais são pontuados e como se combinam), mas não os *valores* dos pesos (o `params.rs` foi omitido). As regras abaixo são marcadas **[verificado]** quando o mecanismo é visível no código e **[relatado]** quando o número ou a magnitude específicos vêm de análise secundária do release. A estrutura muda devagar; os números relatados envelhecem rápido: trate-os como direcionalmente verdadeiros.

## Como o ranqueamento funciona (versão de 60 segundos)

1. Os posts candidatos vêm de duas fontes: contas que o espectador segue (Thunder) e posts recuperados por ML do corpus global (recuperação do Phoenix). Você sempre disputa alcance fora da rede, não apenas os feeds dos seus seguidores.
2. Filtros removem posts inelegíveis *antes* da pontuação: antigos demais, já vistos ou já servidos, palavras-chave silenciadas, autores bloqueados/silenciados.
3. O transformer Phoenix prevê uma probabilidade para cada tipo de engajamento: não uma única "nota de qualidade", mas ~15 previsões separadas.
4. A nota final = soma ponderada dessas probabilidades. Ações positivas somam; ações negativas previstas (não tenho interesse, silenciar, bloquear, denunciar) subtraem.
5. Um pontuador de diversidade de autores então reduz as notas de autores repetidos dentro de uma resposta de feed, de modo que os seus posts competem entre si.

O modelo não tem nenhuma característica de "qualidade" feita à mão: ele aprende inteiramente a partir de históricos de engajamento. Você não consegue otimizar para o algoritmo diretamente; você otimiza para os *comportamentos* específicos que ele prevê. E repare quais são esses comportamentos: ficar para ler, enviar a um amigo, seguir o autor, entrar na conversa. São as coisas que uma história bem contada produz. Contar histórias e se conectar de verdade com o público não é uma estratégia separada da mecânica abaixo: é o que a mecânica recompensa. As regras ajustam a distribuição; a história conquista o engajamento.

## Os sinais pelos quais o seu post é pontuado [verificado]

Cada sinal abaixo é um termo ponderado separado no código de pontuação:

| Sinal | O que observar |
|--------|---------------|
| Favorito (curtida) | A linha de base, e a alavanca mais fraca, dada a quantidade de outros sinais |
| Resposta | Posts que iniciam conversa ganham um sinal distinto |
| Repost | Amplificação pública |
| Quote **e** clique na citação | Dois termos separados: o engajamento em um quote post *e* os cliques para o post citado pontuam |
| Clique | Abrir o detalhe do post |
| Clique no perfil | Clicar para o seu perfil é uma ação pontuada própria |
| Compartilhar, compartilhar por DM, compartilhar por copiar link | **Três sinais de compartilhamento separados**: o compartilhamento privado é modelado explicitamente, não agrupado em um só |
| Visualização de vídeo de qualidade | Só é paga se a duração do vídeo exceder um limiar mínimo (`MIN_VIDEO_DURATION_MS`); clipes curtos não ganham crédito de vídeo |
| Permanência (duas formas) | O tempo gasto lendo é pontuado tanto como limiar quanto como tempo contínuo |
| Expandir foto | Tocar para ampliar uma imagem |
| Seguir o autor | Um post que converte um espectador em seguidor ganha o seu próprio sinal |
| Não tenho interesse / silenciar / bloquear / denunciar | **Pesos negativos**: o modelo prevê isso também, e eles subtraem da sua nota |

## As 10 regras

1. **Abra com uma afirmação específica nas primeiras 8 palavras.** [relatado] A permanência é pontuada de duas formas [verificado], e passar direto é o que mata a permanência. Não faça aquecimento: o hook *é* o post.

2. **Espere ~60 minutos entre posts originais.** [número relatado] O pontuador de diversidade de autores é verificado: dentro de uma resposta de feed, cada post adicional do mesmo autor recebe uma nota reduzida. Posts agrupados canibalizam o alcance uns dos outros.

3. **Nomeie o seu tema nas primeiras 10 palavras.** [relatado] A seleção de candidatos por tópico e a hidratação de tópicos seguidos são verificadas no pipeline: o algoritmo roteia posts para os seguidores de um tópico, mas só se conseguir identificar qual é o tópico. Divagações vagas não são roteadas.

4. **Escreva para o encaminhamento por DM, não para a curtida.** [estrutura verificada; peso relativo relatado] O compartilhamento por DM é um sinal pontuado próprio. O teste para cada post: "alguém mandaria isto para um amigo?" vence "alguém curtiria isto?"

5. **Quote tweets pontuam duas vezes.** [estrutura verificada] O engajamento na citação e o clique na citação são termos separados. Citar com um insight adicionado vence o repost simples, para as duas partes.

6. **Escreva para o follow.** [estrutura verificada] Seguir o autor é um sinal distinto. Posts que fazem um desconhecido pensar "quero mais disto" superam posts que o fazem pensar "ha, legal".

7. **Deixe-os curiosos o bastante para clicar no seu perfil.** [estrutura verificada] Os cliques no perfil são pontuados. Este é o argumento mecânico para uma bio e um post fixado fortes: o algoritmo recompensa posts que disparam o clique, e o seu perfil o converte.

8. **Nomeie coisas específicas.** [mecanismo verificado] Por dois motivos: a especificidade é o que viabiliza o roteamento por tópico (regra 3), e o filtro de palavras-chave silenciadas remove posts *antes da pontuação*: frases genéricas de isca de engajamento costumam ser silenciadas; substantivos específicos ("Claude", "Stripe") raramente são.

9. **O vídeo precisa passar da duração mínima, com legendas.** [mecanismo verificado; ~8 s relatado] O peso da visualização de vídeo de qualidade só se aplica acima de `MIN_VIDEO_DURATION_MS`. Abaixo do limiar, o vídeo não ganha nenhum crédito de vídeo. As legendas servem aos sinais de permanência (a maior parte das visualizações é sem som).

10. **Esteja presente nos primeiros 30 minutos.** [relatado] Respostas cedo se acumulam: cada resposta que você responde é um novo evento de engajamento, e as cadeias de respostas alimentam os sinais de permanência e conversa. Poste quando puder ficar, não quando o agendador disparar.

## O que mata o alcance [verificado]

- **Palavras-chave silenciadas**: filtradas antes mesmo de a pontuação acontecer. Frases de CTA com cara de spam e vocabulário de isca de raiva são amplamente silenciadas.
- **Ações negativas previstas**: se o padrão do seu post se parece com conteúdo que as pessoas bloqueiam, silenciam ou marcam como "não tenho interesse", ele é penalizado *antes de alguém agir*. Isca de engajamento não só irrita humanos; é um negativo modelado.
- **Rajadas de postagem**: decaimento de diversidade de autores (regra 2). O seu segundo post em uma hora começa em desvantagem.
- **Conteúdo já visto**: repostar o mesmo conteúdo rapidamente esbarra nos filtros de já visto/já servido. Reprises de conteúdo perene precisam de espaçamento.

## Ressalvas

- **Os pesos não são publicados.** Afirmações como "compartilhamentos valem N× curtidas" são inferência, não fonte. A conclusão segura é quais comportamentos são pontuados *de qualquer forma*, e que compartilhamentos privados, follows, cliques no perfil e permanência importam, cada um de forma independente.
- **Isto envelhece rápido.** O repositório recebe releases atualizados; se você estiver lendo isto bem depois de maio de 2026, confira [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) em busca de mudanças antes de tratar os números como atuais.
- **Estas regras são específicas do X.** Os princípios gerais (hook cedo, especificidade, presença nas respostas) valem para outras plataformas; a mecânica (espaçamento de 60 minutos, dupla contagem de quotes, mínimos de vídeo) não.
