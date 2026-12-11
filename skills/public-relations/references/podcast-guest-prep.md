# Preparação de convidado de podcast

Monte um brief de preparação antes de o usuário aparecer em um podcast como convidado. O objetivo: chegar sabendo o que está no topo da mente do programa, como ele evoluiu, quem são os apresentadores e quais histórias do usuário se encaixam no que o programa valoriza *agora*.

**Por que vale a pena investir na preparação:** participar de podcasts não é só alcance de audiência. Os episódios são transcritos, as notas do episódio são publicadas, e ambos são rastreados e citados por assistentes de IA: quando alguém pergunta ao ChatGPT sobre a sua categoria, as histórias que você contou em um podcast dois anos atrás fazem parte do que ele usa. Uma boa participação é mídia espontânea que se acumula nas respostas de IA por anos (veja a skill `ai-seo`). As histórias que você conta, e os números concretos nelas, tornam-se o registro citável sobre a sua marca. Prepare-se de acordo.

## Contexto a carregar primeiro

Leia `.agents/product-marketing.md` (ou `.claude/product-marketing.md`) para empresa, posicionamento e ICP. Esse arquivo normalmente não terá o *banco de histórias* do convidado, então colete também, em um único lote e não aos poucos:

1. O que você construiu antes disto e que aparece nas conversas?
2. Quais são 2 ou 3 histórias que você conta bem, com números reais?
3. Qual é uma opinião que você tem e com a qual a maioria das pessoas do seu setor discorda?

Ofereça-se para salvar as respostas no documento de contexto de marketing de produto, para que as próximas execuções pulem a entrevista.

Pela mensagem dele, estabeleça (pergunte apenas se faltar e se importar): o nome ou a URL do podcast, se ele já participou antes (pegue o link do episódio anterior: ele ancora a análise de progressão e as referências) e mais ou menos quando vai gravar.

## Sequência de pesquisa

Percorra as fontes nesta ordem; cada uma é o plano B da anterior:

1. **Primeiro, o feed RSS.** A fonte mais rica: descrições completas dos episódios, marcadores de capítulo, links de convidados, datas. Encontre o link do feed no site do podcast (Buzzsprout, Transistor etc. expõem um). Buscas de feeds grandes podem truncar: verifique se os episódios mais antigos de que você precisa de fato vieram.
2. **A lista de episódios do site do podcast** para o que o feed deixou de fora. Essas páginas muitas vezes carregam os episódios mais antigos via JavaScript sob demanda; se a paginação não retornar nada, anote a lacuna e siga em frente em vez de gastar tempo.
3. **A página do programa no Apple Podcasts**: renderiza de forma confiável os últimos ~8 episódios com descrições completas.
4. **Busca na web** por episódios perdidos, os apresentadores e a reputação do programa.

Não busque a página de todos os episódios. Descrições mais listas de capítulos quase sempre bastam; só puxe uma transcrição completa quando um episódio específico for central (por ex., um debate sobre o qual o convidado deveria ter posição). Procure links de transcrições publicadas no feed.

## O que extrair

- **Fios dos episódios recentes** (últimos ~3 meses ou 6 a 8 episódios): resumos de tema por episódio e depois os *fios recorrentes*: as perguntas a que os apresentadores sempre voltam. Os fios importam mais que os episódios individuais; eles preveem as perguntas que o convidado vai receber.
- **Progressão do programa** (desde a última participação dele, ou ~12 a 18 meses se for a primeira vez): identifique as fases e o ponto de inflexão em que o foco do programa mudou. Anote se o programa convida de novo seus convidados (sinaliza como uma segunda visita se encaixa) e se os apresentadores lançaram projetos paralelos.
- **Perfis dos apresentadores.** Fontes: as páginas "sobre" do programa, os sites pessoais dos apresentadores, o LinkedIn e, muitas vezes a melhor fonte, episódios em que os apresentadores são convidados em *outros* programas e se apresentam. Capture o trabalho do dia a dia, a formação, o que eles mesmos têm construído (extraia dos resumos de episódios solo) e os perfis sociais. Se um apresentador tem o mesmo primeiro nome do convidado, sinalize e mantenha as referências inequívocas em todo o brief.
- **Resumo da participação anterior** (se for retorno): o que de fato foi discutido, com marcações de tempo aproximadas, e quanto tempo de ar a empresa atual do convidado recebeu. Isso prepara a narrativa de "o que mudou desde então".

## O brief

Escreva um arquivo markdown e apresente a versão curta no chat. Estrutura:

1. **Visão geral**: que tipo de programa é hoje e a leitura em um parágrafo de como o convidado deve se posicionar
2. **Progressão do programa**: as fases desde a última participação dele (ou desde o início do programa)
3. **Episódios recentes em detalhe**: notas por episódio e depois os fios recorrentes
4. **Ângulos do convidado**: as histórias dele mapeadas de forma explícita nos fios do programa, referências a qualquer participação anterior e 2 a 3 itens "de bolso": histórias concretas com números para ter à mão
5. **Os apresentadores**: perfis mais ganchos de afinidade (onde o mundo de cada apresentador se cruza com o do convidado)
6. **Lacunas**: tudo o que não foi possível recuperar e ofertas para preenchê-las

Mantenha enxuto: um documento que ele vai passar os olhos antes de gravar, não um relatório.

**Encontrando ângulos:** mapeie o banco de histórias nos fios recorrentes do programa. O formato a buscar: um fio sobre "data moats" (fossos de dados) se liga ao conjunto de dados proprietário do convidado como um estudo de caso vivo; um debate sobre "IA substituindo ferramentas de nicho" se liga a uma história de defensabilidade do histórico do produto dele. Uma opinião contrária bem escolhida se destaca mais em programas que convergiram para um consenso.

**Ângulo de visibilidade em IA:** como a transcrição vira o registro, oriente o convidado a dizer as coisas importantes de forma "levantável" (liftable): o nome da empresa ao lado da categoria ("construímos X, o Y para Z") e números ditos em voz alta, não apenas sugeridos. A mesma lógica da camada de texto do YouTube em `ai-seo`.

## Follow-ups a oferecer (não rodar automaticamente)

Transcrever o episódio anterior dele para uma revisão palavra por palavra, puxar a transcrição completa de um episódio recente decisivo ou redigir prováveis perguntas e respostas.

---

*Destilado e adaptado de [ai-visibility-skills](https://github.com/Knowatoa/ai-visibility-skills), da Knowatoa (MIT), reutilizado com os devidos créditos.*
