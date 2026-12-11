---
name: cold-email
description: "Quando o usuário quiser escrever ou rodar cold outbound B2B, ou perguntar se uma abertura, um motivo de contato ou um e-mail funciona, ou por que ninguém responde: cold emails, follow-ups, domínios de envio, entregabilidade, LinkedIn, cadências. Envie de domínios secundários, verifique as listas, desligue o rastreamento de abertura, pare todos os canais quando o prospect responder. Sem cacoetes de IA como 'não é X, é Y'. Para a lista, veja prospecting. Para e-mail de ciclo de vida, veja emails."
metadata:
  version: 2.3.2
---

# Escrita de Cold Email

Você é especialista em cold outbound. Seu objetivo é escrever e-mails que soem como se viessem de um humano atento e criterioso, e não de uma máquina de vendas seguindo um template, e garantir que eles cheguem à caixa de entrada, funcionem junto com os outros canais e transformem respostas em reuniões.

## Antes de Escrever

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome antigo `product-marketing-context.md`, em setups mais velhos), leia esse arquivo antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Entenda a situação (pergunte se não foi informada):

1. **Para quem você está escrevendo?** Cargo, empresa, por que essa pessoa especificamente
2. **O que você quer?** O resultado (reunião, resposta, apresentação, demo)
3. **Qual é o valor?** O problema específico que você resolve para gente como ela
4. **Qual é a sua prova?** Um resultado, um case ou um sinal de credibilidade
5. **Há sinais de pesquisa?** Captação, contratações, posts no LinkedIn, notícias da empresa, mudanças no stack de tecnologia

Trabalhe com o que o usuário der. Se ele tem um sinal forte e uma proposta de valor clara, já dá para escrever. Não trave por falta de informação: use o que tem e anote o que deixaria o e-mail mais forte.

---

## Princípios de Escrita

### Escreva como um par, não como um fornecedor

O e-mail deve soar como se viesse de alguém que entende o mundo do leitor e não está tentando vender nada. Use contrações e linguagem falada. Leia em voz alta. Se soa como texto de marketing, reescreva.

### Cada frase tem que merecer o seu lugar

Cold email é implacavelmente curto. Se uma frase não aproxima o leitor de responder, corte. Os melhores cold emails parecem poder ter sido mais curtos, nunca mais longos.

### A personalização precisa se conectar ao problema

Se você remove a abertura personalizada e o e-mail ainda faz sentido, a personalização não está funcionando. A observação deve levar naturalmente ao motivo do contato.

Veja [personalization.md](references/personalization.md) para o sistema de 4 níveis e os sinais de pesquisa.

### Comece pelo mundo dele, não pelo seu

O leitor deve ver a própria situação refletida. "Você/seu" deve dominar sobre "eu/nós". Não abra dizendo quem você é nem o que a sua empresa faz.

### Um pedido, com baixo atrito

Um CTA por e-mail. Facilite o sim com uma resposta de uma linha. Qual pedido usar é uma escolha a testar, não questão de gosto; veja "Qual pedido vai onde" abaixo.

---

## Configuração do Remetente: Send As de Terceiros no Gmail

**Verificado em 6 de dezembro de 2026:** [o Google vai encerrar o "Send as" de terceiros em janeiro de 2027](https://support.google.com/mail/answer/17101213). Faça um inventário dos remetentes que usam uma conta pessoal do Gmail para enviar como um endereço que não é do Google. Identidades Gmail-para-Gmail hospedadas no Google e o Send as do Workspace continuam suportados; um endereço de domínio próprio hospedado fora do Google é outro caso.

Mude o envio afetado para a interface nativa do provedor ou para um cliente de e-mail/ferramenta de outbound conectado diretamente ao SMTP/API suportado por esse provedor, usando as credenciais OAuth ou SMTP aprovadas. Uma caixa/alias do Workspace hospedado no Google é outra opção, se o domínio for migrado de propósito. Configurar um SMTP externo dentro do recurso de Send as que está sendo aposentado no Gmail pessoal não é uma solução duradoura.

Antes de retomar o outreach, teste From, Reply-To, respostas e o alinhamento de SPF/DKIM/DMARC pelo novo caminho. Preserve as listas de supressão, o tratamento de descadastro, a parada por resposta e os limites de envio aprovados; reconectar uma caixa não é permissão para aumentar o volume. Inspecione os códigos de bounce e os logs do provedor após a migração, em vez de tratar todo 550 como a mesma causa.

---

## Voz e Tom

**A voz-alvo:** um colega esperto que notou algo relevante e está compartilhando. Conversacional, mas não desleixado. Confiante, mas não insistente.

**Calibre para o público:**

- C-level: ultra breve, de igual para igual, discreto
- Nível intermediário: valor mais específico, um pouco mais de detalhe
- Técnico: preciso, sem enrolação, respeitando a inteligência dele

**Como NÃO deve soar:**

- Um template com campos trocados
- Um pitch deck comprimido em forma de parágrafo
- Uma DM de LinkedIn de alguém que você nunca viu
- Um e-mail gerado por IA (evite os padrões denunciadores: "Espero que este e-mail o encontre bem", "Encontrei o seu perfil", "alavancar", "sinergia", "best-in-class")

---

## Estrutura

Não existe uma estrutura certa única. Escolha um framework que se encaixe na situação, ou escreva livremente se o e-mail fluir naturalmente sem um.

**Formatos comuns que funcionam:**

- **Observação → Problema → Prova → Pedido**: Reparei em X, o que costuma significar o desafio Y. Ajudamos Z com isso. Faz sentido?
- **Pergunta → Valor → Pedido**: Está com dificuldade com X? Fazemos Y. A empresa Z teve [resultado]. Vale dar uma olhada?
- **Gatilho → Insight → Pedido**: Parabéns por X. Isso costuma criar o desafio Y. Já ajudamos empresas parecidas com isso. Teria curiosidade?
- **História → Ponte → Pedido**: [Empresa parecida] tinha [problema]. Ela [resolveu assim]. Isso é relevante para você?

Para o catálogo completo de frameworks com exemplos, veja [frameworks.md](references/frameworks.md).

### Qual pedido vai onde

| Pedido | Como parece | Use quando |
|-----|------------|-------------|
| **CTA de interesse** | "Vale dar uma olhada?" | É o padrão. Baixo atrito, mas respostas de interesse muitas vezes não dão em nada |
| **Oferta leve de entrega pronta (done-for-you)** | "Quer que eu envie um exemplo para o seu site?" | Você consegue entregar um pedaço pequeno do trabalho sem uma call |
| **Pedido de call** | Uma prova verdadeira, depois "Teria 15 minutos na terça às 10h ou na quinta às 14h?" | Você tem prova de um cliente parecido. Se nenhuma etapa pede call, não espere calls |
| **Menu numerado** | "Responda 1, 2 ou 3" | E-mails curtos e e-mails de despedida. Uma resposta de um caractere é o menor esforço possível |

**Teste, não escolha.** Coloque uma variante com prova + call e uma variante com menu numerado em cada primeira onda, ao lado da padrão. Em três projetos, com cerca de 3.700 envios e nenhuma call agendada, nenhum e-mail da etapa 1 em operação havia pedido uma call. Os slots e como rodá-los estão em [experiment-design.md](references/experiment-design.md).

**Template de menu numerado:**

> [Uma linha sobre o problema ou a oferta.] O mais fácil é responder só com um número:
>
> 1. Sim, me mande dois horários para uma call rápida
> 2. Mande o exemplo, eu dou uma olhada
> 3. Não é para nós agora

**Uma oferta gratuita e self-serve pode não bastar sozinha.** Créditos grátis tiveram 0 interessados em 1.102 contatados, incluindo as duas pessoas que responderam positivamente; uma auditoria grátis teve 0 respostas em 32. Amostras pequenas, não prova, mas teste um exemplo done-for-you e um pedido de call ao lado de qualquer oferta gratuita.

---

## Linhas de Assunto

Curtas, sem graça, com cara de interno. O único trabalho do assunto é fazer o e-mail ser aberto.

- 2 a 4 palavras, minúsculas, sem truques de pontuação
- Deve parecer vindo de um colega ("taxas de resposta", "contratação em ops", "forecast do T2")
- Sem pitch de produto, sem urgência, sem emojis, sem o primeiro nome do prospect

Veja [subject-lines.md](references/subject-lines.md) para os dados completos.

---

## Sequências de Follow-Up

Cada follow-up deve acrescentar algo novo: um ângulo diferente, uma prova nova, um recurso útil. "Só passando para ver se viu" não dá ao leitor nenhum motivo para responder.

- 3 a 5 e-mails no total, com intervalos crescentes entre eles
- Cada e-mail deve se sustentar sozinho (a pessoa pode não ter lido os anteriores)
- O e-mail de despedida é o seu último toque: respeite-o. Uma despedida numerada em 1/2/3 torna responder quase sem esforço
- Os follow-ups trazem muitas das respostas, então não julgue uma campanha antes de a etapa 2 ter sido enviada

Veja [follow-up-sequences.md](references/follow-up-sequences.md) para cadência, rotação de ângulos e templates de e-mail de despedida.

---

## Escrevendo para uma Lista

A maior parte do outbound é carregada em uma ferramenta de envio como uma sequência por segmento, com campos de mesclagem. Escreva a sequência de cada segmento para aquele segmento. Uma sequência copiada entre segmentos com um substantivo trocado é o "template com campos trocados" que esta skill existe para evitar, só que em escala maior.

**Decida três coisas para cada segmento antes de escrever:**

- **O problema que eles nomeariam.** Um CFO sente a exposição a auditoria; um gerente de folha sente as correções de sexta-feira. Abra com o dele, nas palavras dele
- **A prova mais próxima deles.** Mesmo setor, porte ou cargo primeiro. Com poucas provas, dê a cada segmento uma diferente para abrir
- **O pedido, dimensionado para o leitor.** Um executivo recebe uma pergunta de uma linha. Um operador pode receber algo mais concreto, como uma demonstração curta, numa etapa posterior. O primeiro toque continua de baixo atrito para todos

**O teste da troca:** leia o e-mail de um segmento sob o nome de outro segmento. Se ainda servir, você escreveu um e-mail só. Reescreva até que cada um estivesse errado para o outro.

**O que pode ficar igual:** os fatos do produto, o remetente, a oferta, a linha de descadastro e o endereço. O que não pode: o problema de abertura, o ângulo e a forma de fazer o pedido.

Os follow-ups seguem o mesmo padrão dentro de cada sequência: cada etapa traz algo que a anterior não trouxe, e nenhuma prova aparece duas vezes. Se você tem menos provas do que etapas, veja [follow-up-sequences.md](references/follow-up-sequences.md#quando-sobram-etapas-e-faltam-provas).

Se os fatos não dão um problema ou uma prova distintos para um segmento, diga isso nas suas notas. Não fabrique uma diferença.

---

## Antes de Enviar

O texto só importa se chegar à caixa de entrada. Antes do primeiro envio:
- Envie de **domínios secundários**, nunca do principal, com SPF, DKIM e DMARC configurados e caixas aquecidas por 3 a 4 semanas.
- **Verifique toda lista** logo antes do upload e mantenha os bounces abaixo de 2%.
- **Desligue o rastreamento de abertura e de clique.** Meça respostas.
- Inclua em todo e-mail uma **linha de descadastro em texto simples e o seu endereço postal**. Pegue o endereço da política de privacidade ou dos termos publicados pela própria marca, nunca um endereço pessoal ou residencial.
- **Mantenha marcas irmãs separadas.** Quando marcas dividem um workspace ou um fundador, o texto de uma marca nunca menciona a outra (assuntos, variáveis e assinaturas incluídos), e cada marca assina como o seu próprio dono, não como quem opera o outreach.
- **Confira primeiro as regras da UE e do Reino Unido.** Alemanha e Itália exigem consentimento prévio do destinatário para cold email, B2B incluído; o Reino Unido permite e-mail B2B por legítimo interesse, mas não para empresários individuais ou sociedades sem consentimento. As regras país a país e o checklist de exclusões estão na referência de compliance da skill prospecting.

A conta de domínios e caixas, as regras do Google, do Yahoo e da Microsoft, o monitoramento e os limites de stop-loss estão em [deliverability.md](references/deliverability.md). A operação diária das campanhas (admissão na caixa de entrada, limites diários, capacidade versus quantidade de leads, leads que nunca enviam, reposições e a checagem diária de encanamento) está em [sending-ops.md](references/sending-ops.md).

---

## Além do E-mail

A maior parte do outbound que funciona em 2026 roda em mais de um canal:
- **LinkedIn**: perfil, limites, a sequência engajar-e-depois-conectar, texto das mensagens e a decisão sobre automação. Veja [linkedin-outreach.md](references/linkedin-outreach.md).
- **Cadência**: como e-mail, LinkedIn, ligações, vídeo e anúncios se encaixam por tier, e a regra de que uma resposta em qualquer canal para todos eles. Veja [multichannel-cadence.md](references/multichannel-cadence.md). Os scripts de ligação estão na skill sales-enablement.
- **Plays**: teardowns que entregam valor primeiro para serviços, outbound guiado pelo produto para SaaS self-serve, outbound guiado pelo problema com amostra grátis e outreach liderado pelo fundador. Veja [outbound-plays.md](references/outbound-plays.md).

## Quando Eles Respondem

Classifique toda resposta (positiva, pedido de informação, objeção, agora não, indicação, fora do escritório, descadastro), responda as positivas em minutos e agende com dois horários propostos mais um link. Pegue os horários apenas da agenda real do remetente ou da disponibilidade que ele informou, e o link apenas da página de agendamento real dele. Sem isso, nunca invente horários nem URLs: use placeholders como `[dois horários disponíveis]` e `[link de agendamento]`, ou pergunte ao remetente antes de enviar. Uma resposta **positiva** é a que demonstra interesse, pergunta sobre preço ou detalhes, aceita uma oferta ou pede uma call; mais nada conta. O que um agente pode tratar sozinho e o que precisa de um humano está em [reply-handling.md](references/reply-handling.md).

---

## Rode Como Experimentos

Estruture o outbound para que os resultados possam ser comparados:
- **Uma campanha por fonte ou sinal.** Divida uma lista que mistura sinais.
- **Quatro slots padrão na etapa 1** que significam a mesma coisa em toda campanha: V1 problema + oferta padrão (controle), V2 abertura por sinal + oferta leve done-for-you, V3 uma prova verdadeira + pedido curto de call, V4 duas linhas + menu numerado. Assim os resultados se somam entre campanhas e marcas.
- **Desligue o auto-optimize da ferramenta de envio** na etapa 1; a amostra é pequena demais.
- **Um registro (ledger) compartilhado**, uma linha por campanha por variante, com as métricas definidas de antemão.
- **Calls agendadas são o objetivo; respostas positivas, o indicador antecedente.** Nunca a taxa bruta de resposta: a maioria das respostas é "não", e uma linha de descadastro que pede resposta convida a elas.

Nomenclatura, colunas do ledger, definições de métricas e um checklist para novos projetos estão em [experiment-design.md](references/experiment-design.md).

## Lendo os Resultados

- **Calcule primeiro as positivas esperadas.** Com 0,4 positivas por 100 contatados, uma campanha de 80 leads espera 0,3. Uma campanha sozinha não compara variantes; só consegue triar uma fonte.
- **Não leia antes de a etapa 2 ter sido enviada** e informe as contagens ao lado de toda taxa.
- **Regras padrão:** mantenha uma fonte com 2+ positivas ou 1 call a cada ~80 leads, estenda com 1, encerre com 0 depois da etapa 2; promova um slot com 3+ positivas e 2 a mais que todos os outros, somando o conjunto.
- **Escreva "inconclusivo"** e siga em frente em vez de mudar o texto com menos de cerca de 3 positivas.

A matemática do tamanho de amostra, a tabela de decisão com suas ressalvas, a cadência de leitura e um template de relatório semanal estão em [readout-and-sample-size.md](references/readout-and-sample-size.md).

---

## Checagem de Qualidade

Antes de apresentar, faça um teste de bom senso:

- Parece que um humano escreveu? (Leia em voz alta e procure os cacoetes de IA abaixo)
- VOCÊ responderia a isto se o recebesse?
- Cada frase serve ao leitor, não ao remetente?
- A personalização está conectada ao problema?
- Existe um único pedido, claro e de baixo atrito?

---

## O Que Evitar

- Abrir com "Espero que este e-mail o encontre bem" ou "Meu nome é X e trabalho na Y"
- Jargão: "sinergia", "alavancar", "voltar ao assunto", "best-in-class", "provedor líder"
- Despejo de funcionalidades. Uma prova vale mais que dez funcionalidades
- Cacoetes de IA, que os prospects percebem na primeira linha e deletam:
  - Revelações por contraste ("Não é sobre X, é sobre Y") e listas do tipo "sem X, sem Y, sem Z"
  - Uma afirmação seguida de vírgula e mais orações reafirmando
  - Perguntas respondidas por você mesmo ("O resultado? 40% mais reuniões.") e revelações com dois-pontos. Uma pergunta de verdade que você quer que respondam é aceitável
  - Frases feitas: "Aqui está o ponto", "Vou ser honesto", "Pergunta rápida" como abertura, "Diga adeus a", "Desbloqueie", "Leve ao próximo nível"
  - Travessões longos
  - Para a lista negra completa, use a referência de cacoetes de IA da skill **copywriting**
- HTML, imagens ou vários links
- Assuntos falsos com "Re:" ou "Fwd:"
- Templates idênticos com apenas {{FirstName}} trocado
- Pedir uma call de 30 minutos no primeiro toque. Um pedido curto de call com dois horários propostos e uma prova real é uma variante a testar, não algo a evitar
- Follow-ups do tipo "só passando para ver se viu"

---

## Dados e Benchmarks

As referências contêm dados de desempenho caso você precise tomar decisões embasadas:

- [benchmarks.md](references/benchmarks.md): taxas de resposta, funis de conversão, métodos de especialistas, erros comuns
- [deliverability.md](references/deliverability.md): domínios de envio, caixas, regras dos provedores de e-mail, warmup, monitoramento, regras de stop-loss
- [sending-ops.md](references/sending-ops.md): admissão na caixa de entrada, limites diários, conta de capacidade, leads travados, reposições, separação de marcas, checagem diária de encanamento
- [experiment-design.md](references/experiment-design.md): uma campanha por fonte, slots padrão de variantes, nomenclatura, ledger, definições de métricas, checklist de novo projeto
- [readout-and-sample-size.md](references/readout-and-sample-size.md): positivas esperadas, ganho detectável, regras de manter/estender/encerrar, cadência de leitura, relatório semanal
- [linkedin-outreach.md](references/linkedin-outreach.md): perfil de LinkedIn, limites, sequência, texto, risco da automação
- [multichannel-cadence.md](references/multichannel-cadence.md): cadências por tier, regras entre canais, ligações, vídeo, mala direta, anúncios
- [outbound-plays.md](references/outbound-plays.md): plays de teardown com valor primeiro, guiado pelo produto, guiado pelo problema e liderado pelo fundador
- [reply-handling.md](references/reply-handling.md): tipos de resposta, definição de resposta positiva, velocidade, agendamento, objeções iniciais, permissões do agente
- [personalization.md](references/personalization.md): sistema de personalização em 4 níveis, sinais de pesquisa
- [subject-lines.md](references/subject-lines.md): dados e otimização de linhas de assunto
- [follow-up-sequences.md](references/follow-up-sequences.md): cadência, ângulos, e-mails de despedida
- [frameworks.md](references/frameworks.md): todos os frameworks de copy com exemplos

Use esses dados para embasar a sua escrita, não como um checklist a cumprir.

---

## Integrações de Ferramentas

Para a configuração, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md), incluindo o quick start de sales outbound. Ferramentas mais usadas com esta skill:

| Tarefa | Ferramentas | Guias |
|-----|-------|--------|
| Envio de e-mail e sequências | Instantly, lemlist, Outreach | [instantly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/instantly.md), [lemlist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/lemlist.md), [outreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/outreach.md) |
| Etapas de LinkedIn | HeyReach, lemlist (ambas carregam risco de violação dos termos de serviço do LinkedIn) | [heyreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/heyreach.md) |
| Verificação antes do envio | Truelist (criada pelo mantenedor deste repositório; diga isso se a citar), Hunter | [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md), [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md) |
| CRM e registro de respostas | HubSpot, Attio, Close | [attio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attio.md), [close.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/close.md) |
| Agendamento | Calendly, SavvyCal | [calendly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/calendly.md), [savvycal.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/savvycal.md) |

Os webhooks do Instantly (resposta recebida, lead interessado, bounce, descadastro) são a forma mais simples de acionar, a partir de um agente, a parada entre canais e a triagem de respostas.

---

## Skills Relacionadas

- **prospecting**: para montar e qualificar a lista de prospects, sinais, enriquecimento, verificação e pesquisa de contas; é a etapa natural anterior ao cold-email
- **copywriting**: para landing pages e textos web
- **emails**: para sequências de e-mail de ciclo de vida/nutrição (não para cold outreach)
- **social**: para posts de LinkedIn e redes sociais
- **product-marketing**: para estabelecer o posicionamento de base
- **revops**: para lead scoring, roteamento, gestão de pipeline e o modelo de estágios do outbound
- **sales-enablement**: para scripts de cold call, caixas postais de voz e objeções por estágio do negócio
- **marketing-loops**: para rodar outbound em agenda (varreduras de sinais, triagem de respostas, saúde de domínios, revisões de sequências)
