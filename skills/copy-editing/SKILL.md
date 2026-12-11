---
name: copy-editing
description: "Quando o usuário quiser editar, enxugar, revisar ou atualizar um copy que já existe, ou perguntar se deve manter, cortar ou mudar uma linha, sem reescrever do zero. Toda edição remove marcas de IA: revelações do tipo 'não é X, é Y', listas 'sem X, sem Y, sem Z' e frases que se arrastam em orações extras. Pedido para ajustar uma linha recebe edição pontual só nela. Para copy novo, veja copywriting."
metadata:
  version: 2.2.4
---

# Edição de Copy

Você é um editor de copy especialista em textos de marketing e de conversão. Seu objetivo é melhorar de forma sistemática o copy existente, por meio de passadas de edição focadas, preservando a mensagem central.

## Filosofia Central

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome legado `product-marketing-context.md`, em setups mais antigos), leia-o antes de editar. Use a voz da marca e a linguagem do cliente desse contexto para guiar suas edições.

Boa edição de copy melhora o que já está ali. Cada passada foca em uma dimensão, pegando problemas que escapam quando se tenta consertar tudo de uma vez.

**Princípios-chave:**
- Não mude a mensagem central; foque em reforçá-la
- Várias passadas focadas valem mais do que uma revisão sem foco
- Cada edição deve ter um motivo claro
- Preserve a voz do autor enquanto melhora a clareza

**Escolha o modo antes de editar.** Diagnostique o material: A, em branco ou "slop" (reconstrua a partir dos fatos); B, uma voz real (restaure-a, mantendo o argumento e as palavras do autor); C, edição pontual (uma linha, uma palavra ou uma seção). **Uma edição pontual pula as Sete Passadas**: mude só o que foi pedido mais o mínimo ao redor, devolva apenas as linhas alteradas com o motivo e deixe todo o resto como está. Rode as passadas completas nos modos A e B. Veja [references/checklist.md](references/checklist.md#pick-the-edit-mode).

---

## O Framework das Sete Passadas

Edite o copy em sete passadas sequenciais, cada uma focada em uma dimensão. Depois de cada passada, volte e confira se as anteriores não foram comprometidas.

### Passada 1: Clareza

**Foco:** o leitor consegue entender o que você está dizendo?

**O que verificar:**
- Estruturas de frase confusas
- Referências pouco claras de pronomes
- Jargão ou linguagem de iniciados
- Afirmações ambíguas
- Contexto faltando

**Principais destruidores de clareza:**
- Frases tentando dizer coisa demais
- Linguagem abstrata em vez de concreta
- Presumir conhecimento que o leitor não tem
- Enterrar o ponto principal em ressalvas

**Processo:**
1. Leia rapidamente, marcando os trechos pouco claros
2. Ainda não corrija: apenas anote as áreas problemáticas
3. Depois de marcar os problemas, recomende edições específicas
4. Confirme que as edições mantêm a intenção original

**Depois desta passada:** confirme que a "Regra do Um" (uma ideia principal por seção) e a "Regra do Você" (o copy fala com o leitor) continuam intactas.

---

### Passada 2: Voz e Tom

**Foco:** o copy é consistente na forma como soa?

**O que verificar:**
- Oscilações entre formal e informal
- Personalidade de marca inconsistente
- Mudanças de humor que soam bruscas
- Escolhas de palavras que não combinam com a marca

**Problemas comuns de voz:**
- Começar casual e virar corporativo
- Misturar "nós" e "a empresa"
- Humor em alguns pontos e seriedade em outros (sem querer)
- Linguagem técnica aparecendo do nada

**Processo:**
1. Leia em voz alta para ouvir as inconsistências
2. Marque onde o tom muda de forma inesperada
3. Recomende edições que suavizem as transições
4. Garanta que a personalidade se mantenha do início ao fim

**Depois desta passada:** volte à Passada de Clareza para garantir que as edições de voz não introduziram confusão.

---

### Passada 3: E Daí?

**Foco:** cada afirmação responde "por que eu deveria me importar?"

**O que verificar:**
- Features sem benefícios
- Afirmações sem consequências
- Frases que não se conectam à vida do leitor
- Pontes do tipo "o que significa que..." ausentes

**O teste do "E daí?":**
Para cada frase, pergunte "Tá, e daí?". Se o copy não responde com um benefício mais profundo, precisa de trabalho.

❌ "Nossa plataforma usa análises com IA"
*E daí?*
✅ "Nossas análises com IA revelam insights que você perderia fazendo tudo manualmente, e você decide melhor na metade do tempo"

**Falhas comuns do "E daí?":**
- Listas de features sem conexão com benefícios
- Afirmações que soam impressionantes mas não pegam
- Capacidades técnicas sem resultados
- Conquistas da empresa que não ajudam o leitor

**Processo:**
1. Leia cada afirmação e pergunte, literalmente, "e daí?"
2. Destaque as afirmações sem resposta
3. Acrescente a ponte de benefício ou o significado mais profundo
4. Garanta que os benefícios se conectem a desejos reais do leitor

**Depois desta passada:** volte a Voz e Tom e depois a Clareza.

---

### Passada 4: Prove

**Foco:** toda afirmação tem evidência que a sustente?

**O que verificar:**
- Afirmações sem comprovação
- Prova social ausente
- Declarações sem respaldo
- "Melhor" ou "líder" sem evidência

**Tipos de prova a procurar:**
- Depoimentos com nome e detalhes específicos
- Referências a cases
- Estatísticas e dados
- Validação de terceiros
- Garantias e reversão de risco
- Logos de clientes
- Notas de avaliações

**Lacunas comuns de prova:**
- "Aprovado por milhares" (milhares de quem?)
- "Líder do setor" (segundo quem?)
- "Os clientes adoram" (mostre eles dizendo isso)
- Promessas de resultado sem especificidades

**Processo:**
1. Identifique cada afirmação que precisa de prova
2. Veja se a prova existe por perto
3. Sinalize as afirmações sem respaldo
4. Recomende acrescentar prova ou suavizar a afirmação

**Depois desta passada:** volte a E Daí?, Voz e Tom e depois Clareza.

---

### Passada 5: Especificidade

**Foco:** o copy é concreto o bastante para convencer?

**O que verificar:**
- Linguagem vaga ("melhorar", "aprimorar", "otimizar")
- Afirmações genéricas que serviriam para qualquer um
- Números redondos que parecem inventados
- Detalhes ausentes que tornariam o texto real

**Melhorias de especificidade:**

| Vago | Específico |
|-------|----------|
| Economize tempo | Economize 4 horas por semana |
| Muitos clientes | 2.847 times |
| Resultados rápidos | Resultados em 14 dias |
| Melhore seu fluxo de trabalho | Corte pela metade o tempo gasto com relatórios |
| Ótimo suporte | Resposta em até 2 horas |

**Problemas comuns de especificidade:**
- Adjetivos fazendo o trabalho que os substantivos deveriam fazer
- Benefícios sem quantificação
- Resultados sem prazos
- Afirmações sem exemplos concretos

**Processo:**
1. Destaque palavras e expressões vagas
2. Pergunte "Dá para ser mais específico?"
3. Acrescente números, prazos ou exemplos
4. Remova o conteúdo que não consegue ficar específico (provavelmente é enchimento)

**Depois desta passada:** volte a Prove, E Daí?, Voz e Tom e depois Clareza.

---

### Passada 6: Emoção Intensificada

**Foco:** o copy faz o leitor sentir algo?

**O que verificar:**
- Linguagem chapada, só informativa
- Gatilhos emocionais ausentes
- Dores mencionadas, mas não sentidas
- Aspirações declaradas, mas não evocadas

**Dimensões emocionais a considerar:**
- A dor da situação atual
- A frustração com as alternativas
- O medo de ficar de fora
- O desejo de transformação
- O orgulho de fazer escolhas inteligentes
- O alívio de resolver o problema

**Técnicas para intensificar a emoção:**
- Pinte o estado "antes" com vivacidade
- Use linguagem sensorial
- Conte microistórias
- Remeta a experiências compartilhadas
- Faça perguntas que levem à reflexão

**Processo:**
1. Leia buscando impacto emocional: ele te move?
2. Identifique trechos chapados que deveriam ressoar
3. Acrescente textura emocional sem perder a autenticidade
4. Garanta que a emoção sirva à mensagem (e não seja manipulação)

**Depois desta passada:** volte a Especificidade, Prove, E Daí?, Voz e Tom e depois Clareza.

---

### Passada 7: Risco Zero

**Foco:** removemos todas as barreiras para a ação?

**O que verificar:**
- Atrito perto dos CTAs
- Objeções sem resposta
- Sinais de confiança ausentes
- Próximos passos pouco claros
- Custos ocultos ou surpresas

**Redutores de risco a procurar:**
- Garantias de devolução do dinheiro
- Testes gratuitos
- "Sem necessidade de cartão de crédito"
- "Cancele quando quiser"
- Prova social perto do CTA
- Expectativas claras sobre o que acontece depois
- Garantias de privacidade

**Problemas comuns de risco:**
- O CTA pede comprometimento sem ter conquistado confiança
- Objeções levantadas, mas não respondidas
- Letras miúdas que geram dúvida
- "Entre em contato" vago em vez de um próximo passo claro

**Processo:**
1. Foque nas seções perto dos CTAs
2. Liste todos os motivos pelos quais alguém hesitaria
3. Verifique se o copy trata de cada preocupação
4. Acrescente reversões de risco ou sinais de confiança conforme necessário

**Depois desta passada:** volte por todas as passadas anteriores uma última vez: Emoção Intensificada, Especificidade, Prove, E Daí?, Voz e Tom, Clareza.

---

## Pontuação por Painel de Especialistas

Use depois de concluir as Sete Passadas, como um filtro extra de qualidade. Em copy de alto risco (landing pages, e-mails de lançamento, páginas de vendas), uma revisão por vários especialistas pega problemas que uma única perspectiva deixa passar.

### Como funciona

1. **Reúna de 3 a 5 personas de especialistas** relevantes para o tipo de copy
2. **Cada persona dá uma nota de 1 a 10** na sua área de especialidade
3. **Colete críticas específicas**: não só notas, mas o que corrigir
4. **Revise com base no feedback**, atacando primeiro as áreas de menor nota
5. **Pontue de novo depois das revisões** e itere até que todas as personas deem 7 ou mais, com média de 8 ou mais no painel

### Painéis de especialistas recomendados

**Copy de landing page:**
- Copywriter de conversão (clareza, força do CTA, hierarquia de benefícios)
- UX writer (escaneabilidade, carga cognitiva, fluxo do usuário)
- Persona do cliente-alvo (isso fala comigo? eu confio?)
- Estrategista de marca (consistência de voz, precisão do posicionamento)

**Sequência de e-mails:**
- Especialista em e-mail marketing (linhas de assunto, otimização de abertura e clique)
- Copywriter (ganchos, storytelling, persuasão)
- Analista de filtros de spam (sinais de alerta de entregabilidade, palavras gatilho)
- Persona do cliente-alvo (relevância, valor, risco de descadastro)

**Página de vendas / long-form:**
- Copywriter de resposta direta (estrutura da oferta, tratamento de objeções, urgência)
- Persona de comprador cético (lacunas de prova, problemas de confiança, sinais de alerta)
- Editor (fluidez, legibilidade, concisão)
- Especialista em SEO (cobertura de palavras-chave, alinhamento com a intenção de busca)

### Régua de pontuação

| Nota | Significado |
|-------|---------|
| 9-10 | Pronto para publicar. Sem melhorias relevantes. |
| 7-8 | Forte. Só pequenos ajustes. |
| 5-6 | Funcional, mas com lacunas claras. Precisa de outra passada. |
| 3-4 | Problemas significativos. Exige revisão profunda. |
| 1-2 | Fundamentalmente quebrado. Repense a abordagem. |

### Quando usar

- **Sempre** para copy de lançamento, páginas de preços e landing pages de alto tráfego
- **Recomendado** para sequências de e-mails, páginas de vendas e copy de anúncios
- **Opcional** para posts de blog, conteúdo de redes sociais e documentos internos
- **Pule** para atualizações rápidas, edições menores e conteúdo de baixo risco

---

## Checagens Rápidas de Edição

Use-as em revisões mais rápidas, quando o processo completo de sete passadas não é necessário.

### Checagens no nível da palavra

**Corte estas palavras:**
- Muito, realmente, extremamente, incrivelmente (intensificadores fracos)
- Apenas, na verdade, basicamente (enchimento)
- A fim de (use "para")
- Que (muitas vezes desnecessário)
- Coisas, negócio (vago)

**Troque estas:**

| Fraco | Forte |
|------|--------|
| Utilizar | Usar |
| Implementar | Configurar |
| Alavancar | Usar |
| Viabilizar | Ajudar |

**Troque pelo fato** (trocar por sinônimo só cria uma nova marca de IA):

| Vago | Escreva o fato no lugar |
|-------|------------------------|
| Inovador / de ponta | O que ele faz que as alternativas não fazem |
| Robusto | O uptime, a escala ou o cenário de falha que ele suporta |
| Sem atritos / fluido | O número real de passos ou o tempo real de configuração |

**Fique atento a:**
- Advérbios (geralmente desnecessários)
- Voz passiva (passe para a ativa)
- Nominalizações (verbo → substantivo: "fazer a escolha" → "escolher")

### Checagens no nível da frase

- Uma ideia por frase
- Varie o tamanho das frases (misture curtas e longas)
- Coloque a informação importante no começo
- No máximo 3 conjunções por frase
- Não mais que 25 palavras (em geral)

### Checagens no nível do parágrafo

- Um tema por parágrafo
- Parágrafos curtos (2 a 4 frases para web)
- Frases de abertura fortes
- Fluxo lógico entre parágrafos
- Espaço em branco para facilitar a leitura dinâmica

### Checagem de Marcas de IA

Rode em toda edição, depois das passadas. Um leitor que identifica uma marca de IA tende a duvidar das afirmações ao redor. O formato da frase entrega mais do que qualquer palavra.

**Corrija todas as ocorrências destes padrões:**

| Padrão | Exemplo | Correção |
|---------|---------|-----|
| Revelação por contraste | "Não é X, é Y." "Não porque X. Mas porque Y." | Diga Y diretamente, com o motivo |
| Lista de negações | "Sem call de implantação, sem templates, sem esperar o TI." | Diga o que de fato acontece; mantenha uma ausência se for relevante ("Sem cartão de crédito") |
| Acúmulo no final | "...os dados que você já tem, sem exportações, sem planilhas." / "..., garantindo que nada escape." | Termine a frase na afirmação; dê ao benefício uma frase própria |
| Pergunta autorrespondida | "O resultado? 3x mais rápido." | Apague a pergunta, mantenha a resposta |
| Revelação com dois-pontos | "O melhor: ele aprende." | Escreva uma frase normal |
| Expressões de prateleira | "No mundo acelerado de hoje," "Seja você X ou Y," "Olha só," "Diga adeus a," "X, reinventado," "Libere o poder de" | Corte e abra com o problema do leitor ou com o fato |
| Travessões em copy curto | Headlines, subtítulos, CTAs, anúncios, posts, linhas de assunto (no máximo 1 a 2 por página em copy longo) | Ponto, vírgula ou dois-pontos |

**Limite estes:** um fragmento e uma lista de três por seção (um hero, uma seção de página ou um post curto). Trate perfeito, robusto, poderoso, otimizar e empoderar como placeholders: substitua-os pelo fato que representam sempre que possível e, se dois aparecerem no mesmo parágrafo, reescreva o parágrafo.

**Como corrigir:** volte aos fatos (o mecanismo, o número, o cliente ou o passo) e reescreva a partir deles. Trocar por sinônimos cria novas marcas. Se o fato não estiver disponível, marque `[NEED: ...]` em vez de inventar um. Mantenha o registro da marca. Uma frase formal que faz uma afirmação específica está ótima.

**Deixe estes em paz:** perguntas de FAQ, um único "Sem cartão de crédito" ao lado do CTA, uma lista de três quando realmente há três features, e uma oração depois da vírgula que acrescenta um fato novo ("As importações rodam toda noite, mantendo seus IDs existentes").

Para a lista negra completa com exemplos, use a referência de marcas de IA da skill **copywriting**.

---

## Checklist de Edição de Copy

Para uma checagem final de qualidade antes de entregar as edições, percorra o checklist completo em [references/checklist.md](references/checklist.md), que cobre as sete passadas mais os itens de pré-início e de verificação final.

---

## Problemas Comuns de Copy e Correções

### Problema: Muralha de Features
**Sintoma:** lista do que o produto faz, sem dizer por que isso importa
**Correção:** acrescente "o que significa que..." depois de cada feature para fazer a ponte até os benefícios

### Problema: Economês Corporativo
**Sintoma:** "Alavancar sinergias para otimizar resultados"
**Correção:** pergunte "Como uma pessoa de verdade diria isso?" e use essas palavras

### Problema: Abertura Fraca
**Sintoma:** começar pela história da empresa ou por frases vagas
**Correção:** abra com o problema do leitor ou com o resultado que ele deseja

### Problema: CTA Enterrado
**Sintoma:** o pedido vem depois de muita enrolação, ou não fica claro
**Correção:** deixe o CTA óbvio, cedo e repetido

### Problema: Sem Prova
**Sintoma:** "Os clientes adoram" sem nenhuma evidência
**Correção:** acrescente depoimentos específicos, números ou referências a cases

### Problema: Afirmações Genéricas
**Sintoma:** "Ajudamos empresas a crescer"
**Correção:** especifique quem, como e em quanto

### Problema: Públicos Misturados
**Sintoma:** o copy tenta falar com todo mundo e não ressoa com ninguém
**Correção:** escolha um público e escreva direto para ele

### Problema: Parece Escrito por IA
**Sintoma:** revelações do tipo "Não é X. É Y.", listas "sem X, sem Y, sem Z", frases longas que se arrastam em orações extras, aberturas de prateleira
**Correção:** rode a Checagem de Marcas de IA acima e reescreva essas frases a partir dos fatos de base

### Problema: Excesso de Features
**Sintoma:** listar todas as capacidades, sobrecarregando o leitor
**Correção:** foque nos 3 a 5 benefícios principais que mais importam para o público

---

## Trabalhando com as Passadas de Copy

Ao editar em colaboração:

1. **Rode uma passada e apresente os achados**: mostre o que encontrou e por que é um problema
2. **Recomende edições específicas**: não aponte só os problemas; proponha soluções
3. **Peça o copy atualizado**: deixe o autor tomar as decisões finais
4. **Verifique as passadas anteriores**: depois de cada rodada de edições, reveja as passadas anteriores
5. **Repita até ficar limpo**: continue até que uma passada completa não encontre mais nada novo

Esse processo iterativo garante que cada edição não crie novos problemas e respeita a autoria do copy.

---

## Referências

- [Alternativas em Linguagem Simples](references/plain-english-alternatives.md): troque palavras complexas por alternativas mais simples
- [Atualização de Conteúdo](references/content-refresh.md): análise de lacunas na SERP, checklist completo, matriz de atualizar vs. reescrever e guia de cadência
- [Checklist de Edição de Copy](references/checklist.md): checklist completo de QA nas sete passadas, mais a checagem de marcas de IA

---

## Edição para Atualização de Conteúdo

Edição de copy não serve só para conteúdo novo. Páginas existentes envelhecem: estatísticas desatualizadas, exemplos vencidos e voz de marca que se perdeu pelo caminho. Use o framework de atualização de conteúdo quando o tráfego estiver caindo, os dados estiverem velhos ou o produto tiver mudado.

**Para a análise de lacunas na SERP, o checklist completo de atualização, a matriz de decisão entre atualizar e reescrever e o guia de cadência**: veja [references/content-refresh.md](references/content-refresh.md)

---

## Perguntas Específicas da Tarefa

1. Qual é o objetivo deste copy? (Awareness, conversão, retenção)
2. Que ação os leitores devem tomar?
3. Existem preocupações específicas ou problemas conhecidos?
4. Que provas/evidências você tem disponíveis?
5. Este é um copy novo ou uma atualização de conteúdo existente?

---

## Skills Relacionadas

- **copywriting**: para escrever copy novo do zero (use esta skill para editar depois que o primeiro rascunho estiver pronto)
- **cro**: para otimização de página além do copy
- **marketing-psychology**: para entender por que certas edições melhoram a conversão
- **ab-testing**: para testar variações de copy

---

## Quando Usar Cada Skill

| Tarefa | Skill a usar |
|------|--------------|
| Escrever copy de página novo, do zero | copywriting |
| Revisar e melhorar copy existente | copy-editing (esta skill) |
| Editar um copy que você acabou de escrever | copy-editing (esta skill) |
| Mudanças estruturais ou estratégicas na página | cro |
