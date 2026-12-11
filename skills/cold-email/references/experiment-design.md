# Rodando o Outbound como Experimentos

Um monte de campanhas, cada uma com lista, ângulo e oferta diferentes, não ensina nada, porque você não consegue comparar nenhum par delas. Esta referência monta as campanhas de modo que seus resultados possam ser comparados e somados: uma fonte por campanha, slots de texto fixos, um esquema de nomenclatura e um ledger.

Conteúdo: [uma fonte por campanha](#uma-campanha-por-fonte-ou-sinal) · [os quatro slots da etapa 1](#os-quatro-slots-da-etapa-1) · [nomenclatura](#nomenclatura) · [o ledger](#o-ledger) · [definições de métricas](#definições-de-métricas) · [o que conta como sucesso](#o-que-conta-como-sucesso) · [adicionando um novo projeto](#adicionando-um-novo-projeto)

A estrutura aqui vem de rodar outbound em três projetos ao mesmo tempo. Escrever o texto de cada segmento está coberto na skill principal; este arquivo trata da estrutura das campanhas e da medição. Como ler os resultados está em [readout-and-sample-size.md](readout-and-sample-size.md).

## Uma campanha por fonte ou sinal

Toda campanha contém leads de exatamente uma fonte ou sinal: um diretório, uma busca de vagas, uma lista de captações, um gatilho de uso do produto. Assim, uma diferença entre campanhas aponta para a fonte, e não para uma mistura impossível de desembaraçar.

- **Uma lista que mistura sinais é dividida** em uma campanha por sinal antes do upload, mesmo que isso deixe campanhas pequenas. Uma lista misturada produz um resultado misturado.
- **Mantenha a persona constante dentro de uma campanha** também. Se uma fonte rende tanto fundadores quanto líderes de ops, são duas campanhas.
- **A precisão do segmento aparece aqui.** Em um projeto, as respostas humanas por lead contatado foram 5,9% (11 de 186) em um segmento estreito com uma dor específica, 2,1% (9 de 422) em uma lista ampla de agências e 1,25% (5 de 400) em uma lista de grandes empresas legadas. Um projeto, contagens pequenas, mas só dá para ver uma divisão assim quando as fontes são mantidas separadas.

De onde vêm as fontes e os sinais é trabalho da skill **prospecting** (veja as referências de plays de sinais e de sourcing).

## Os quatro slots da etapa 1

A etapa 1 de toda campanha leva as mesmas quatro variantes, e cada slot significa a mesma coisa em todo lugar:

| Slot | Abertura e corpo | Oferta | Pedido | O que testa |
|------|-----------------|-------|-----|---------------|
| **V1** (controle) | O problema do segmento | A oferta padrão | CTA de interesse ("Vale dar uma olhada?") | Linha de base |
| **V2** | O sinal que colocou a pessoa na lista | Uma oferta leve done-for-you: um exemplo ao qual se pode dizer sim sem uma call | "Quer que eu envie?" | Se entregar trabalho primeiro supera pedir |
| **V3** | Uma prova verdadeira de um cliente parecido | A call | Uma call curta com dois horários propostos | Se pedir a call diretamente agenda mais |
| **V4** | Duas linhas | Todas | Um menu de resposta numerado 1/2/3 | Se uma resposta de esforço quase zero move mais gente |

Os templates de cada pedido estão na seção "Qual pedido vai onde" da skill principal.

Como os slots significam a mesma coisa em toda campanha, os resultados de um slot se somam entre campanhas e entre marcas. Essa soma é a única forma de campanhas pequenas chegarem a uma amostra legível.

**Regras**
- **Mantenha as etapas 2 em diante idênticas entre os quatro slots** dentro de uma campanha, para que uma diferença seja rastreável até a etapa 1. Os follow-ups ainda trazem muitas das respostas; credite uma resposta ao slot da etapa 1 que o lead recebeu.
- **Desligue o auto-optimize ou a seleção de vencedor da ferramenta de envio** na etapa 1. Ela escolhe um "vencedor" a partir de um punhado de respostas, o que é ruído nesse volume, e priva os outros slots da amostra de que precisam.
- **Divida os leads igualmente** entre os quatro slots, ao acaso. Não atribua à mão os leads de melhor aparência ao slot de que você gosta.
- **Toda prova no V3 deve ser verdadeira** e aprovada. Se você não tem uma para um segmento, deixe o V3 de fora daquela campanha em vez de inventar uma.

## Nomenclatura

- **Campanhas:** `{PROJECT}-SRC-{nn} {signal}`, por exemplo `ACME-SRC-07 hiring-revops`.
- **Variantes:** `{campaign}-V{n}`, por exemplo `ACME-SRC-07-V3`.
- **Texto substituído ganha uma letra, nunca um número novo.** Se você reescrever o texto do V2, a nova versão é `V2b`. O slot mantém o significado (abertura por sinal mais oferta leve), e `V2` e `V2b` podem ser lidos separados ou juntos.

Um nome que carrega a fonte e o slot permite que qualquer pessoa, inclusive um agente, some os resultados sem abrir cada campanha.

## O ledger

Mantenha um único ledger compartilhado para todos os projetos, uma linha por campanha por variante. Uma planilha basta.

| Coluna | Exemplo |
|--------|---------|
| Campaign | ACME-SRC-07 hiring-revops |
| Variant | V3 |
| Source / signal | Vagas para contratação de RevOps, últimos 30 dias |
| Persona | Head de Vendas, 50 a 200 funcionários |
| Angle | Uma nova contratação de RevOps significa que o stack será refeito |
| Offer | Call de 15 minutos |
| Leads | 20 |
| Contacted | 20 |
| Sent | 68 |
| Replies | 2 |
| Positives | 1 |
| Calls | 1 |
| Bounces | 0 |
| First send / last send | 2026-11-02 / 2026-11-27 |
| Status | running · inconclusive · keep · extend · kill |

Os status e as regras para passar de um a outro estão em [readout-and-sample-size.md](readout-and-sample-size.md). O CRM continua guardando o tipo de resposta e o desfecho de cada contato (veja [reply-handling.md](reply-handling.md)); o ledger é o consolidado a partir do qual você decide.

## Definições de métricas

Defina estas antes do primeiro envio e use as mesmas definições em todo projeto, ou os números somados não significam nada:

| Métrica | Definição |
|--------|------------|
| **Leads** | Carregados na campanha |
| **Contacted** | Receberam a etapa 1 |
| **Sent** | Todos os e-mails enviados, em todas as etapas |
| **Replies** | Humanos únicos que responderam. Respostas automáticas e fora do escritório excluídas |
| **Positive** | Respondeu com interesse, perguntou sobre preço ou detalhes, aceitou a oferta ou pediu uma call. Mais nada conta: "não", "me remova", "pessoa errada" e "agora não" não são positivas |
| **Calls** | Calls agendadas |
| **Bounces** | Hard bounces |

Informe toda taxa com a contagem ao lado ("1 positiva em 80 contatados", não "1,25%").

## O que conta como sucesso

- **A métrica-objetivo são as calls agendadas.**
- **O indicador antecedente são as positivas**, porque as calls são raras demais para guiar semana a semana.
- **A taxa bruta de resposta não é uma métrica de sucesso.** A maioria das respostas é "não", e uma linha de descadastro que pede resposta ("responda 'não' e eu não volto a escrever") convida a elas. Em um trimestre, cerca de 15 de 22 respostas humanas foram não, descadastro ou pessoa errada. Uma campanha consegue aumentar a taxa de resposta irritando mais gente.

## Adicionando um novo projeto

Antes de uma nova marca ou produto enviar qualquer coisa:

- [ ] Workspace e acessos configurados na ferramenta de envio, com o responsável nomeado
- [ ] Domínios e caixas de envio **só desta marca** (veja [sending-ops.md](sending-ops.md) para a separação de marcas)
- [ ] Endereço do rodapé tirado da política de privacidade ou dos termos publicados pela própria marca
- [ ] Assinante escolhido: o dono da marca, não quem opera o outreach
- [ ] ICP e exclusões registrados (clientes, negócios abertos, concorrentes, lista de supressão)
- [ ] As quatro ofertas escritas: padrão, done-for-you leve, prova + call, menu numerado
- [ ] Matriz de fontes: quais fontes ou sinais viram quais campanhas (da skill **prospecting**)
- [ ] Rota de validação escolhida para toda lista antes do upload
- [ ] Ledger criado, com as definições de métricas acima
- [ ] Primeira onda dimensionada para as caixas saudáveis disponíveis (veja a conta de capacidade em [sending-ops.md](sending-ops.md)), com cerca de 80 leads por campanha
