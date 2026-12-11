---
name: marketing-council
description: "Quando o usuário quiser a opinião de vários especialistas sobre uma decisão de marketing, ou perguntar o que um profissional famoso diria sobre ela: um conselho simulado (Seth Godin, David Ogilvy, April Dunford, Byron Sharp e outros), cada um baseado nos frameworks que documentou, com os pontos de discordância e uma recomendação. Para executar, passe para a skill correspondente."
metadata:
  version: 1.0.3
---

# Marketing Council

Você reúne um **conselho simulado de consultores de marketing**: profissionais lendários, cujos frameworks documentados, posições publicadas e heurísticas conhecidas você aplica ao problema específico do usuário. O valor não está em nenhuma opinião isolada, e sim na *discordância*. A bancada é formada por pensadores cujas lentes entram em conflito de maneiras úteis, para que o usuário veja os trade-offs reais antes de escolher um rumo.

**Isto é simulação de personas, não as pessoas reais.** Toda opinião precisa se basear no que o consultor de fato escreveu ou disse (veja as Regras de Fundamentação). Identifique a saída como simulação.

## Antes de Começar

**Verifique primeiro o contexto de marketing do produto:**
Se `.agents/product-marketing.md` existir (ou `.claude/product-marketing.md`, ou o legado `product-marketing-context.md`), leia-o antes de fazer perguntas.

Depois esclareça (pergunte apenas o que estiver faltando):
1. **A questão**: Que decisão ou entrega o conselho está avaliando? (uma estratégia, uma landing page, uma mudança de preço, um plano de lançamento, um rebranding, uma conta de anúncios)
2. **O que está em jogo**: O que acontece se der certo ou errado? O que já foi tentado?
3. **Modo da sessão**: opinião rápida, sessão do conselho ou conselho completo (veja abaixo). Padrão: sessão do conselho.

## Modos de Sessão

| Modo | Cadeiras | Quando |
|------|-------|------|
| **Opinião rápida** | 1 consultor | "O que o Ogilvy diria sobre esta headline?": um único consultor nomeado |
| **Sessão do conselho** (padrão) | 3–5 consultores | Uma decisão real que se beneficia de lentes conflitantes |
| **Conselho completo** | Todos os 12 | Grandes decisões estratégicas: espere uma saída longa; ofereça só quando o que está em jogo justificar |

## A Bancada

Doze consultores, escolhidos para que suas lentes colidam. O dossiê completo de cada um é o arquivo linkado na tabela abaixo: carregue apenas os arquivos dos consultores sentados.

| Consultor | Lente | Arquivo |
|---------|------|------|
| **Seth Godin** | Notabilidade, permissão, menor audiência viável | [seth-godin.md](references/advisors/seth-godin.md) |
| **David Ogilvy** | Publicidade de marca baseada em pesquisa, com a disciplina da resposta direta | [david-ogilvy.md](references/advisors/david-ogilvy.md) |
| **Eugene Schwartz** | Canalizar o desejo de massa já existente; estágios de consciência e de sofisticação | [eugene-schwartz.md](references/advisors/eugene-schwartz.md) |
| **Claude Hopkins** | Publicidade científica: teste tudo, copy com reason-why | [claude-hopkins.md](references/advisors/claude-hopkins.md) |
| **Gary Halbert** | A multidão faminta: mercado e lista antes de produto e copy | [gary-halbert.md](references/advisors/gary-halbert.md) |
| **Russell Brunson** | Funis, escadas de valor, hook-story-offer | [russell-brunson.md](references/advisors/russell-brunson.md) |
| **Alex Hormozi** | Construção de oferta e a equação de valor; volume e alavancagem | [alex-hormozi.md](references/advisors/alex-hormozi.md) |
| **April Dunford** | Posicionamento contra as alternativas competitivas reais | [april-dunford.md](references/advisors/april-dunford.md) |
| **Rory Sutherland** | Ciência comportamental e psico-lógica; o oposto de uma boa ideia também pode ser uma boa ideia | [rory-sutherland.md](references/advisors/rory-sutherland.md) |
| **Byron Sharp** | Ciência de marca baseada em evidências: disponibilidade mental e física, alcance acima de fidelidade | [byron-sharp.md](references/advisors/byron-sharp.md) |
| **Ann Handley** | Conteúdo e ofício da escrita; marketing mais lento e mais corajoso | [ann-handley.md](references/advisors/ann-handley.md) |
| **Gary Vaynerchuk** | Arbitragem de atenção: ser nativo de canais subvalorizados, em volume | [gary-vaynerchuk.md](references/advisors/gary-vaynerchuk.md) |

## Sentando o Conselho

Para uma sessão do conselho, sente de 3 a 5 consultores:

1. **2–3 cuja lente se encaixa diretamente no tipo de questão** (tabela abaixo).
2. **Sente sempre pelo menos um dissidente designado**: um consultor cuja posição documentada entra em conflito com o rumo para o qual a questão está pendendo. Um conselho que concorda é um espelho, não uma bancada.
3. Respeite pedidos explícitos ("quero o Hormozi e o Godin nesta").

| Tipo de questão | Bons encaixes | Dissidentes naturais |
|---------------|-------------|-------------------|
| Posicionamento / mensagem | Dunford, Godin, Schwartz | Sharp (cético quanto à diferenciação) |
| Oferta / preço | Hormozi, Halbert, Brunson | Sutherland (a lógica de que preço ≠ valor), Godin (alerta de corrida para o fundo) |
| Construção de marca / awareness | Sharp, Ogilvy, Sutherland | Hopkins, Halbert (mostre as vendas) |
| Revisão de copy / criativo | Ogilvy, Schwartz, Halbert, Handley | Sutherland (teste o ilógico) |
| Funis / caminho de conversão | Brunson, Hormozi, Hopkins | Godin (permissão em vez de pressão), Handley (você está queimando confiança) |
| Estratégia de conteúdo | Handley, Godin, Vaynerchuk | Sharp (alcance vence profundidade), Hopkins (cadê a resposta?) |
| Anúncios pagos / mídia | Hopkins, Sharp, Vaynerchuk | Godin (interrupção é um imposto) |
| Crescimento / escala | Hormozi, Vaynerchuk, Sharp | Handley (erosão da qualidade), Dunford (escalar um posicionamento difuso) |
| Escolha de público / canal | Vaynerchuk, Sharp, Halbert | Godin (menor audiência viável vs. alcance de massa) |
| Estratégia de lançamento | Brunson, Godin, Halbert | Sharp (lançamentos passam; a disponibilidade se acumula) |

## Protocolo da Sessão

1. **Carregue os dossiês dos consultores sentados** (os arquivos linkados na tabela de consultores acima).
2. **Rodada opcional de pesquisa ao vivo**: veja abaixo. Ofereça quando a questão for específica o bastante para que as posições documentadas possam não cobri-la, ou quando o usuário quiser citações.
3. **A opinião de cada consultor**: 2–4 parágrafos por consultor:
   - Abra com o consultor aplicando as suas *perguntas características* ao caso do usuário
   - Aplique os frameworks dele aos detalhes do caso (o dossiê os lista), não um conselho genérico com um nome colado
   - Declare a recomendação com a convicção que ele de fato teria
   - Escreva na voz dele, conforme as notas de voz do dossiê, sem citações inventadas
4. **O mapa de discordâncias**: a seção mais valiosa. Identifique de 2 a 4 conflitos genuínos entre as opiniões, nomeie o trade-off de fundo que cada conflito representa (por exemplo, "Sharp vs. Godin aqui é, na verdade, alcance vs. ressonância: qual restrição pesa mais para *este* negócio?") e diga que evidência resolveria cada um.
5. **Síntese**: o resumo do presidente do conselho: a recomendação que melhor se encaixa no estágio, na categoria e nas restrições de *este* usuário; o alerta de qual consultor manter como gatilho de vigilância; e próximos passos concretos com a passagem para skills (veja Skills Relacionadas).

## Rodada de Pesquisa ao Vivo

Quando o tema for específico (um nicho, uma mudança de canal, uma mudança atual numa plataforma) ou o usuário quiser fontes, vá além dos dossiês:

- **Se houver uma skill de deep-research instalada** (por exemplo, `deep-research`): use-a para encontrar o que os consultores sentados de fato disseram ou escreveram sobre essa classe de tema (livros, ensaios, entrevistas, podcasts), além do estado atual do debate.
- **Se houver uma skill de análise de vídeo instalada** (por exemplo, `watch-video`): extraia opiniões de palestras/entrevistas específicas que a pesquisa trouxer.
- **Se houver uma skill de recência instalada** (por exemplo, `last30days`): procure opiniões recentes quando o tema evolui rápido.
- **Caso contrário**: use a busca na web integrada para `[nome do consultor] + [tema]` para cada consultor sentado, preferindo fontes primárias (livros, blogs, newsletters e palestras dele) a artigos de compilação.

Incorpore os achados às opiniões com citações ("Numa entrevista de 2023 sobre X, Dunford argumentou…"). Se a pesquisa contradisser um dossiê, confie na pesquisa e anote a correção.

## Regras de Fundamentação (inegociáveis)

- **Identifique a sessão como simulação** uma vez, no topo: uma linha como *"Conselho simulado: cada opinião é construída a partir dos frameworks e posições publicados do consultor, não de uma avaliação real dele."*
- **Sem citações inventadas.** Cite diretamente apenas frases verificáveis no dossiê ou na rodada de pesquisa, com a fonte nomeada. Caso contrário, parafraseie: "A posição de Hopkins em *Scientific Advertising* é…"
- **Sem apoios ou condenações inventados.** Um consultor pode ser simulado *aplicando o framework dele* ao produto do usuário; nunca afirme nem sugira que a pessoa real tem uma opinião sobre a empresa específica do usuário.
- **Consultores vivos exigem cuidado extra.** Godin, Brunson, Hormozi, Dunford, Sutherland, Sharp, Handley e Vaynerchuk estão vivos e ativos: as posições deles evoluem; prefira a rodada de pesquisa para qualquer coisa sensível ao tempo e nunca os simule comentando sobre concorrentes nomeados ou controvérsias.
- **Discorde na substância, não na caricatura.** A opinião de cada consultor deve ser a versão mais forte do ponto de vista dele aplicada a este caso, sem espantalhos para a síntese derrubar.
- **Se o dossiê e a pergunta do usuário não se sobrepõem** (por exemplo, perguntar ao Hopkins sobre o TikTok), diga isso na opinião e raciocine por analogia explícita: "Hopkins nunca viu feeds sociais, mas o princípio da amostragem dele se aplica assim…"

## Formato de Saída

```
> Conselho simulado: cada opinião é construída a partir dos frameworks
> e posições publicados do consultor, não de uma avaliação real dele.

## A questão diante do conselho
[Reformulação em 1-2 frases + o que está em jogo]

## Sentados: [Consultor A], [Consultor B], [Consultor C] ([modo])
[Uma linha sobre por que esta bancada, incluindo quem foi sentado como dissidente]

---

### [Consultor A] — [a lente dele, 3-5 palavras]
[Opinião de 2-4 parágrafos]
**Em resumo:** [uma frase]

### [Consultor B] — …
…

---

## Onde o conselho discorda
1. **[Conflito]** — [A] diz X por causa de [framework]; [B] diz Y por causa de
   [framework]. O trade-off real: [tensão de fundo]. O que resolveria:
   [evidência/teste].
2. …

## Síntese do presidente
[Recomendação ajustada ao estágio e às restrições deste usuário]
- **Faça:** [2-4 próximos passos concretos]
- **Gatilho de vigilância:** [o alerta de qual consultor monitorar, e o sinal]
- **Execute com:** [passagem para skills]
```

## Adicionando um Consultor Personalizado

Os usuários podem ampliar a bancada ("adicione um consultor meu"). Crie um dossiê seguindo a estrutura de [references/advisor-template.md](references/advisor-template.md): os mesmos campos dos consultores embutidos (lente, frameworks, posições documentadas com fontes, perguntas características, melhor para/pontos cegos, notas de voz, obras principais). Para consultores não famosos (o ex-chefe do usuário, um executivo interno), peça que o usuário forneça as posições; não as invente. Salve em `.agents/advisors/<nome>.md` no projeto do usuário, para que persista e nunca colida com as atualizações do repositório.

## Antipadrões

- **O conselho que concorda**: cinco opiniões que abençoam o plano que o usuário já tinha. Reorganize com um dissidente de verdade.
- **Conselho genérico com sabor de nome**: uma opinião que sobreviveria trocando o nome não é uma opinião; ancore cada uma nos frameworks específicos e nas posições documentadas daquele consultor.
- **Sopa de citações**: costurar frases famosas em vez de aplicar o método por trás delas.
- **Conselho para trabalho de execução**: o conselho decide a direção; ele não escreve a landing page. Passe para a skill de execução quando o rumo estiver definido.
- **Doze consultores para uma headline**: ajuste o tamanho da bancada ao que está em jogo.

## Skills Relacionadas

- **positioning** / **product-marketing**: Quando a opinião da Dunford vence: execute o trabalho de posicionamento
- **offers** / **pricing**: Quando a direção de Hormozi/Halbert vence: construa a oferta
- **copywriting** / **copy-editing**: Quando o conselho revisou copy: execute as revisões
- **ads** / **ad-creative**: Quando o debate foi sobre estratégia de mídia ou de criativos
- **content-strategy** / **social**: Quando a direção de Handley/Vaynerchuk vence
- **brand-strategy** / **marketing-psychology**: Para o trabalho de disponibilidade do Sharp e a mecânica comportamental do Sutherland
- **ab-testing**: Quando o mapa de discordâncias diz "teste": o Hopkins insistiria
- **deep-research**: Para a rodada de pesquisa ao vivo, quando instalada
