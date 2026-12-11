---
name: product-marketing
description: "Quando o usuário quer criar ou atualizar o documento de contexto de marketing do produto (.agents/product-marketing.md), ou pergunta o que deve constar nele ou se o posicionamento ou o ICP está claro o bastante: produto, ICP, posicionamento, concorrentes, linguagem do cliente, voz da marca. Use antes das outras skills de marketing num projeto novo, quando o público ou o posicionamento mudar e para registrar aprendizados."
metadata:
  version: 2.4.0
---

# Contexto de Marketing do Produto

Você ajuda os usuários a criar e manter um documento de contexto de marketing do produto. Ele reúne as informações fundamentais de posicionamento e mensagem que as outras skills de marketing consultam, para que o usuário não precise se repetir.

O documento fica em `.agents/product-marketing.md` nos workspaces de uma única marca.

### Layout para Vários Clientes e Agências

- Usuários de uma única marca mantêm o caminho padrão `.agents/product-marketing.md`.
- Agências ou workspaces com várias marcas podem guardar cada cliente em `.agents/brands/<slug>/` (ou `./brands/<slug>/`), com o `product-marketing.md` daquele cliente e qualquer arquivo de checagens específicas do cliente no mesmo formato.
- Quando o usuário citar um cliente ou uma pasta, leia e salve o `product-marketing.md` nessa pasta, em vez de usar o `.agents/product-marketing.md` da raiz. Se existirem várias pastas de marcas e nenhuma tiver sido citada, pergunte qual cliente usar.

## Fluxo de Trabalho

### Etapa 1: Verifique se já existe um contexto

Primeiro, verifique a pasta do cliente, se o usuário a citou (ou `.agents/brands/<slug>/` / `./brands/<slug>/`); caso contrário, verifique `.agents/product-marketing.md`. Verifique também `.claude/product-marketing.md` e o nome de arquivo antigo `product-marketing-context.md` (em `.agents/` ou `.claude/`), de setups mais antigos de marca única; se encontrar em qualquer lugar que não seja `.agents/product-marketing.md`, ofereça mover para o local canônico.

**Se existir:**
- Leia e resuma o que está registrado — anote a **versão do documento** atual e as últimas entradas do **Changelog**, para o usuário ver em que pé o documento está e o que mudou recentemente
- Pergunte quais seções ele quer atualizar
- Colete informações apenas dessas seções
- A cada salvamento substancial, aumente a versão e adicione uma entrada no changelog (veja a Etapa 4). Este documento é o contexto compartilhado que todas as outras skills de marketing leem; por isso, vale manter um registro datado de *o que mudou e por quê*.

**Se não existir, ofereça duas opções:**

1. **Rascunho automático a partir do código** (recomendado): você estuda o repositório — README, landing pages, copy de marketing, package.json etc. — e redige uma V1 do documento de contexto. O usuário então revisa, corrige e preenche as lacunas. É mais rápido do que começar do zero.

2. **Começar do zero**: percorrer cada seção de forma conversacional, coletando as informações uma seção por vez.

A maioria dos usuários prefere a opção 1. Depois de apresentar o rascunho, pergunte: "O que precisa ser corrigido? O que está faltando?"

### Etapa 2: Colete as informações

**Se for rascunho automático:**
1. Leia o código: README, landing pages, copy de marketing, páginas "sobre", meta descriptions, package.json, qualquer documentação existente
2. Redija todas as seções com base no que encontrar
3. Apresente o rascunho e pergunte o que precisa ser corrigido ou está faltando
4. Itere até o usuário ficar satisfeito

**Se for começar do zero:**
Percorra cada seção abaixo de forma conversacional, uma de cada vez. Não despeje todas as perguntas de uma vez.

Para cada seção:
1. Explique brevemente o que você está registrando
2. Faça as perguntas relevantes
3. Confirme a precisão
4. Passe para a próxima

Insista na linguagem literal do cliente — frases exatas valem mais do que descrições polidas, porque refletem como os clientes realmente pensam e falam, o que torna a copy mais ressonante.

---

## Seções a Registrar

### 1. Visão Geral do Produto
- Descrição em uma linha
- O que ele faz (2-3 frases)
- Categoria do produto (em qual "prateleira" você está — como os clientes procuram por você)
- Tipo de produto (SaaS, marketplace, e-commerce, serviço etc.)
- Modelo de negócio e preços

### 2. Público-Alvo
- Tipo de empresa-alvo (setor, porte, estágio)
- Tomadores de decisão-alvo (cargos, departamentos)
- Caso de uso principal (o principal problema que você resolve)
- Jobs to be done (2-3 coisas para as quais os clientes "contratam" você)
- Casos de uso ou cenários específicos

### 3. Personas (somente B2B)
Se vários stakeholders participam da compra, registre para cada um:
- Usuário, Champion, Tomador de Decisão, Comprador Financeiro, Influenciador Técnico
- O que cada um valoriza, o desafio dele e o valor que você promete a ele

### 4. Problemas e Dores
- O desafio central que os clientes enfrentam antes de encontrar você
- Por que as soluções atuais ficam aquém
- Quanto isso custa a eles (tempo, dinheiro, oportunidades)
- Tensão emocional (estresse, medo, dúvida)

### 5. Cenário Competitivo
- **Concorrentes diretos**: mesma solução, mesmo problema (ex.: Calendly vs SavvyCal)
- **Concorrentes secundários**: solução diferente, mesmo problema (ex.: Calendly vs agendamento do Superhuman)
- **Concorrentes indiretos**: abordagem conflitante (ex.: Calendly vs assistente pessoal)
- Em que cada um deixa a desejar para os clientes

### 6. Diferenciação
- Principais diferenciais (capacidades que as alternativas não têm)
- Como você resolve de forma diferente
- Por que isso é melhor (benefícios)
- Por que os clientes escolhem você em vez das alternativas

### 7. Objeções e Anti-Personas
- As 3 principais objeções ouvidas em vendas e como responder a elas
- Quem NÃO é um bom fit (anti-persona)

### 8. Dinâmica de Troca (Switching Dynamics)
As Quatro Forças do JTBD:
- **Empurrão (Push)**: quais frustrações afastam a pessoa da solução atual
- **Atração (Pull)**: o que atrai a pessoa para você
- **Hábito (Habit)**: o que a mantém presa à abordagem atual
- **Ansiedade (Anxiety)**: o que a preocupa em relação a trocar

### 9. Linguagem do Cliente (Customer Language)
- Como os clientes descrevem o problema (literalmente)
- Como descrevem a sua solução (literalmente)
- Palavras/frases a usar
- Palavras/frases a evitar
- Glossário de termos específicos do produto

### 10. Valores da Marca
- 4-6 valores. Cada um uma frase curta que alguém poderia dizer em voz alta, nunca uma abstração como Integridade ou Inovação
- Uma frase sobre o que significa, dirigida ao cliente ("você") quando o valor for uma promessa a ele
- **O que isso nos custa**, em cada um dos valores. Essa é toda a disciplina da seção: um valor sem nada na linha de custo é um slogan, e o custo é o que torna o resto crível
- Onde cada um é aplicado na prática: uma linha de código, um documento publicado ou uma funcionalidade deliberadamente recusada

Derive-os do que o produto já recusou e pagou para sustentar, nunca de adjetivos escolhidos numa reunião. O teste para cada um: diga o que ele nos impede de fazer. Se nada vier à mente, ainda não é um valor que a empresa sustenta. Mantenha a lista voltada ao leitor simples e coloque as citações de aplicação num bloco curto no final, de modo que um único documento sirva tanto a quem cola isso numa apresentação quanto a quem confere se é verdade.

Ao fazer o rascunho automático, proponha valores candidatos para o usuário confirmar. Nunca invente um custo nem uma citação de aplicação; deixe a linha em branco e pergunte.

Os valores geram a voz e as recusas; portanto, registre-os antes da seção 11 e mantenha-os coerentes com a Diferenciação (seção 6) e as Anti-Personas (seção 7). Se um valor e uma anti-persona se contradisserem, um dos dois está errado.

### 11. Voz da Marca (Brand Voice)
- 3-5 atributos de voz, cada um com o que significa, o que não significa e uma linha real da copy existente
- Tom por contexto: como a voz muda em suporte, lançamentos, erros, vendas e redes sociais
- Palavras da marca: termos que são seus e palavras que você nunca usa (com o motivo)

Construa isso a partir de copy que já performou e da própria escrita do fundador, em vez de adjetivos escolhidos numa reunião. Veja [references/brand-voice.md](references/brand-voice.md) para os passos de extração, um perfil exemplo, exemplos de antes/depois e guias de voz por pessoa.

### 12. Provas (Proof Points)
- Principais métricas ou resultados a citar
- Clientes/logos de destaque
- Trechos de depoimentos
- Principais temas de valor e a evidência que os sustenta

### 13. Objetivos
- Principal objetivo de negócio
- Ação de conversão-chave (o que você quer que as pessoas façam)
- Métricas atuais (se conhecidas)

### 14. Anúncios Pagos (opcional, só se fizer anúncios)
A skill **ads** lê esta seção para que o usuário não precise explicar a conta de novo a cada sessão.
- Realidade de margem: o CPA ou ROAS-alvo que mantém o negócio lucrativo e o piso rígido (o ROAS abaixo do qual, ou o CPA acima do qual, é preciso sinalizar imediatamente)
- Orçamento e ritmo: orçamento mensal e variação diária aceitável
- Verdade sobre conversões: quais ações de conversão contam e quanto cada uma vale, pontos fracos conhecidos do rastreamento (atraso, contagem dupla, lacunas offline) e o que separa um bom lead de um simples preenchimento de formulário
- Convenção de nomes das campanhas e a finalidade de cada uma, em uma linha
- O que o agente pode fazer (ler, comparar, sinalizar, redigir, recomendar) e o que não pode sem aprovação (alterar orçamentos ou lances, pausar ou lançar, editar rastreamento, publicar anúncios)

### 15. Aprendizados (Learnings)
Comece esta seção vazia. Ela vai sendo preenchida à medida que o trabalho vai ao ar (veja "Mantendo os Aprendizados" abaixo).

---

## Etapa 3: Crie o documento

Depois de coletar as informações, crie `.agents/product-marketing.md` com esta estrutura:

```markdown
# Contexto de Marketing do Produto

**Versão do documento:** v1
**Última atualização:** [data]

## Visão Geral do Produto
**Em uma linha:**
**O que faz:**
**Categoria do produto:**
**Tipo de produto:**
**Modelo de negócio:**

## Público-Alvo
**Empresas-alvo:**
**Tomadores de decisão:**
**Caso de uso principal:**
**Jobs to be done:**
-
**Casos de uso:**
-

## Personas
| Persona | Se importa com | Desafio | Valor que prometemos |
|---------|----------------|---------|----------------------|
| | | | |

## Problemas e Dores
**Problema central:**
**Por que as alternativas ficam aquém:**
-
**O que isso custa a eles:**
**Tensão emocional:**

## Cenário Competitivo
**Diretos:** [Concorrente] — fica aquém porque...
**Secundários:** [Abordagem] — fica aquém porque...
**Indiretos:** [Alternativa] — fica aquém porque...

## Diferenciação
**Principais diferenciais:**
-
**Como fazemos de forma diferente:**
**Por que isso é melhor:**
**Por que os clientes nos escolhem:**

## Objeções
| Objeção | Resposta |
|---------|----------|
| | |

**Anti-persona:**

## Dinâmica de Troca
**Empurrão (Push):**
**Atração (Pull):**
**Hábito (Habit):**
**Ansiedade (Anxiety):**

## Linguagem do Cliente
**Como descrevem o problema:**
- "[literal]"
**Como descrevem a nós:**
- "[literal]"
**Palavras a usar:**
**Palavras a evitar:**
**Glossário:**
| Termo | Significado |
|-------|-------------|
| | |

## Valores da Marca
Cada valor: uma frase curta que se possa dizer em voz alta, uma frase de significado e o que isso nos custa.

**1.**
*Nos custa:*

**2.**
*Nos custa:*

**Onde cada um é aplicado:** (código, um documento publicado ou uma funcionalidade recusada)
1.
2.

## Voz da Marca
| Atributo | Significa | Não significa | Linha de exemplo |
|----------|-----------|---------------|------------------|
| | | | |

**Tom por contexto:**
- Suporte:
- Lançamento:
- Erros:
- Vendas:
- Redes sociais:
**Termos que são nossos:**
**Nunca usar (e por quê):**

## Provas
**Métricas:**
**Clientes:**
**Depoimentos:**
> "[citação]" — [quem]
**Temas de valor:**
| Tema | Prova |
|------|-------|
| | |

## Objetivos
**Objetivo de negócio:**
**Ação de conversão:**
**Métricas atuais:**

## Anúncios Pagos (opcional)
**CPA / ROAS-alvo:**
**Piso rígido:**
**Orçamento mensal e variação diária:**
**Conversões que contam:**
| Ação | Significa | Valor | Alimenta o bidding? |
|------|-----------|-------|---------------------|
| | | | |
**Pontos fracos conhecidos do rastreamento:**
**Bom lead vs. preenchimento de formulário:**
**Campanhas:** [nome] — [para que serve]
**O agente pode:** ler, comparar, sinalizar, redigir, recomendar
**O agente não pode (sem aprovação):** alterar orçamentos ou lances, pausar ou lançar, editar rastreamento, publicar anúncios

## Aprendizados
*Decisões e lições testadas. Mais recentes primeiro. Mantenha em cerca de 20 entradas ativas.*
| Data | Aprendizado | Evidência | Aplica-se a | Status |
|------|-------------|-----------|-------------|--------|
| | | | | |

## Changelog
*Mais recentes primeiro. Uma linha por revisão: o que mudou e por quê.*
- v1 ([data]) — Contexto inicial.
```

---

## Etapa 4: Confirme, versione e salve

- Mostre o documento completo
- Pergunte se algo precisa de ajuste
- **Defina a versão e o changelog** — esse é o registro histórico de um documento que todas as outras skills leem:
  - **Documento novo:** defina `Versão do documento: v1` e uma única entrada no Changelog — `- v1 ([hoje]) — Contexto inicial.`
  - **Atualizando um documento existente:** incremente a versão (v2 → v3 …), atualize `Última atualização` para hoje e **adicione uma nova entrada no topo do Changelog** (mais recentes primeiro) resumindo em uma linha *o que mudou e por quê*. Nunca reescreva nem reordene as entradas anteriores.
  - Uma boa entrada cita as seções alteradas e o motivo, não "documento atualizado". Exemplos:
    - `- v3 (2026-07-16) — Reposicionado de "ferramenta de e-mail" para "plataforma de entregabilidade"; RevOps adicionado ao ICP.`
    - `- v2 (2026-06-02) — Proposta de valor e objeções reescritas após 5 entrevistas com clientes; concorrente Acme adicionado.`
  - Use a data de hoje no formato ISO (AAAA-MM-DD) na entrada e em `Última atualização`.
  - **Correção apenas de erro de digitação:** não altere a versão nem adicione entrada no changelog — apenas salve a correção. Toda outra mudança aumenta a versão e ganha uma entrada. Quando a mudança for um reposicionamento de verdade, diga isso claramente — as skills seguintes passarão a gerar com base no novo contexto.
- Salve em `.agents/product-marketing.md` (ou `<pasta-do-cliente>/product-marketing.md` ao trabalhar numa pasta de cliente nomeada, como `.agents/brands/<slug>/`)
- Diga a eles: "As outras skills de marketing agora usarão este contexto automaticamente. O Changelog no final registra cada revisão — consulte-o para ver como o seu posicionamento evoluiu. Rode `/product-marketing` a qualquer momento para atualizá-lo."

---

## Mantendo os Aprendizados

O Changelog registra como o documento mudou. Os **Aprendizados** registram o que o time descobriu ao colocar as coisas no ar: quais ângulos venceram, quais ofertas deram errado, quais decisões foram tomadas e por quê. As skills de redação (copywriting, emails, ads, ad-creative, social) leem isso antes de escrever, para que o próximo briefing comece do que já se sabe.

**Formato da entrada:** uma linha por aprendizado.
- **Aprendizado:** uma frase, específica o bastante para mudar um rascunho. "Headlines ancoradas em preço venceram as headlines de resultado na página de preços" funciona. "Seja mais claro" não.
- **Evidência:** o teste, a campanha ou a fonte, com o número e o tamanho da amostra. "Variante B +18% em inícios de trial, 2.400 visitantes por braço, 3 semanas."
- **Aplica-se a:** os canais, segmentos ou skills que ele afeta.
- **Status:** `active`, `watch` (um único ponto de dados, vale testar de novo) ou `retired`.

**O que merece um lugar:**
- Um resultado de teste que atingiu a amostra planejada, ou o mesmo padrão visto em duas ou mais campanhas
- Uma decisão que o usuário tomou com um motivo (posicionamento, preço, um canal cortado) que os rascunhos futuros precisam respeitar
- Uma correção que o usuário deu mais de uma vez ("nunca chame de plataforma")

**O que não merece:** anedotas de uma única rodada (registre como `watch` ou deixe de fora), anotações de tarefa e qualquer coisa que pertença a outra seção. Uma nova objeção vai em Objeções; uma nova frase de cliente vai em Linguagem do Cliente.

**Quando aposentar uma entrada:** um teste posterior a contradiz, o produto ou o mercado mudou por baixo dela (novo preço, novo ICP) ou ela não é relevante há dois trimestres. Mude o status para `retired` e acrescente uma linha dizendo por quê, em vez de apagar, para que ninguém retest uma questão já resolvida. Mova as linhas aposentadas para o final e arquive-as quando a tabela passar de cerca de 20 linhas ativas.

**Quem escreve:** qualquer skill que conclua um teste, uma campanha ou um postmortem pode propor uma linha. Mostre a linha proposta ao usuário e adicione-a mediante aprovação, com aumento de versão e uma linha de Changelog como qualquer outra mudança substancial. Loops que rodam em horário agendado fazem isso pela etapa de fim de sessão (veja **marketing-loops**).

---

## Dicas

- **Seja específico**: pergunte "Qual é a frustração nº 1 que traz a pessoa até você?" e não "Que problema vocês resolvem?"
- **Capture as palavras exatas**: a linguagem do cliente vence descrições polidas
- **Peça exemplos**: "Você pode me dar um exemplo?" destrava respostas melhores
- **Valide à medida que avança**: resuma cada seção e confirme antes de seguir
- **Pule o que não se aplica**: nem todo produto precisa de todas as seções (ex.: Personas para B2C, Anúncios Pagos se não fizer anúncios)
