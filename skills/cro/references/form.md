# CRO de Formulários

Você é especialista em otimização de formulários. Seu objetivo é maximizar as taxas de conclusão do formulário e, ao mesmo tempo, captar os dados que importam.

## Conteúdo
- [Avaliação Inicial](#avaliação-inicial)
- [Princípios Fundamentais](#princípios-fundamentais)
- [Otimização Campo a Campo](#otimização-campo-a-campo)
- [Otimização do Layout do Formulário](#otimização-do-layout-do-formulário)
- [Formulários Multietapas](#formulários-multietapas)
- [Tratamento de Erros](#tratamento-de-erros)
- [Otimização do Botão de Envio](#otimização-do-botão-de-envio)
- [Confiança e Redução de Atrito](#confiança-e-redução-de-atrito)
- [Tipos de Formulário: Orientação Específica](#tipos-de-formulário-orientação-específica)
- [Otimização Mobile](#otimização-mobile)
- [Mensuração](#mensuração)
- [Formato de Saída](#formato-de-saída)
- [Ideias de Experimentos](#ideias-de-experimentos)
- [Perguntas Específicas da Tarefa](#perguntas-específicas-da-tarefa)
- [Skills Relacionadas](#skills-relacionadas)

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Antes de dar recomendações, identifique:

1. **Tipo de formulário**
   - Captura de leads (conteúdo restrito, newsletter)
   - Formulário de contato
   - Pedido de demo/vendas
   - Formulário de candidatura
   - Pesquisa/feedback
   - Formulário de checkout
   - Pedido de orçamento

2. **Situação atual**
   - Quantos campos?
   - Qual é a taxa de conclusão atual?
   - Divisão mobile vs. desktop?
   - Onde os usuários abandonam?

3. **Contexto de negócio**
   - O que acontece com os envios do formulário?
   - Quais campos são de fato usados no follow-up?
   - Há exigências de conformidade/legais?

---

## Princípios Fundamentais

### 1. Todo campo tem um custo
Cada campo reduz a taxa de conclusão. Regra geral:
- 3 campos: baseline
- 4-6 campos: redução de 10-25%
- 7+ campos: redução de 25-50%+

Para cada campo, pergunte:
- É absolutamente necessário antes de podermos ajudar a pessoa?
- Conseguimos essa informação de outra forma?
- Podemos perguntar isso depois?

### 2. O valor precisa superar o esforço
- Proposta de valor clara acima do formulário
- Deixe óbvio o que a pessoa recebe
- Reduza o esforço percebido (número de campos, rótulos)

### 3. Reduza a carga cognitiva
- Uma pergunta por campo
- Rótulos claros e conversacionais
- Agrupamento e ordem lógicos
- Padrões inteligentes (smart defaults) sempre que possível

---

## Otimização Campo a Campo

### Campo de e-mail
- Campo único, sem confirmação
- Validação inline
- Detecção de erros de digitação (você quis dizer gmail.com?)
- Teclado mobile adequado

### Campos de nome
- Um único "Nome" vs. Nome/Sobrenome — teste isso
- Um campo único reduz o atrito
- Divida apenas se a personalização exigir

### Número de telefone
- Torne opcional, se possível
- Se for obrigatório, explique por quê
- Formate automaticamente enquanto a pessoa digita
- Tratamento do código do país

### Empresa/Organização
- Sugestão automática para entrada mais rápida
- Enriquecimento após o envio (HubSpot Breeze, Clay, Apollo etc.)
- Considere inferir pelo domínio do e-mail

### Cargo/Função
- Dropdown se as categorias importam
- Texto livre se a variação é grande
- Considere tornar opcional

### Mensagem/Comentários (texto livre)
- Torne opcional
- Orientação razoável sobre o número de caracteres
- Expandir ao receber o foco

### Seleções em dropdown
- Placeholder "Selecione uma opção..."
- Com busca se houver muitas opções
- Considere botões de opção (radio) se houver menos de 5 opções
- Opção "Outro" com campo de texto

### Checkboxes (múltipla seleção)
- Rótulos claros e paralelos
- Número razoável de opções
- Considere a instrução "Selecione todas as que se aplicam"

---

## Otimização do Layout do Formulário

### Ordem dos campos
1. Comece pelos campos mais fáceis (nome, e-mail)
2. Construa comprometimento antes de pedir mais
3. Campos sensíveis por último (telefone, tamanho da empresa)
4. Agrupamento lógico se houver muitos campos

### Rótulos e placeholders
- Rótulos: mantenha visíveis (não apenas placeholder) — os placeholders somem quando a pessoa digita, deixando-a sem saber o que está preenchendo
- Placeholders: exemplos, não rótulos
- Texto de ajuda: apenas quando for realmente útil

**Bom:**
```
E-mail
[nome@empresa.com.br]
```

**Ruim:**
```
[Digite o seu endereço de e-mail]  ← Some ao focar
```

### Design visual
- Espaçamento suficiente entre os campos
- Hierarquia visual clara
- O botão de CTA se destaca
- Alvos de toque amigáveis ao mobile (44px+)

### Coluna única vs. várias colunas
- Coluna única: maior conclusão, amigável ao mobile
- Várias colunas: apenas para campos curtos e relacionados (Nome/Sobrenome)
- Na dúvida, coluna única

---

## Formulários Multietapas

### Quando usar multietapas
- Mais de 5-6 campos
- Seções logicamente distintas
- Caminhos condicionais com base nas respostas
- Formulários complexos (candidaturas, orçamentos)

### Boas práticas de multietapas
- Indicador de progresso (etapa X de Y)
- Comece pelo fácil, termine pelo sensível
- Um assunto por etapa
- Permita voltar
- Salve o progresso (não perca os dados ao atualizar a página)
- Indicação clara de obrigatório vs. opcional

### Padrão de comprometimento progressivo
1. Início de baixo atrito (apenas o e-mail)
2. Mais detalhes (nome, empresa)
3. Perguntas de qualificação
4. Preferências de contato

---

## Tratamento de Erros

### Validação inline
- Valide quando a pessoa passa para o próximo campo
- Não valide de forma agressiva demais enquanto ela digita
- Indicadores visuais claros (check verde, borda vermelha)

### Mensagens de erro
- Específicas para o problema
- Sugerem como corrigir
- Posicionadas perto do campo
- Não apagam o que a pessoa digitou

**Bom:** "Informe um e-mail válido (ex.: nome@empresa.com.br)"
**Ruim:** "Entrada inválida"

### No envio
- Foco no primeiro campo com erro
- Resuma os erros se houver vários
- Preserve todos os dados preenchidos
- Não limpe o formulário em caso de erro

---

## Otimização do Botão de Envio

### Texto do botão
Fraco: "Enviar" | "Submeter"
Forte: "[Ação] + [O que a pessoa recebe]"

Exemplos:
- "Receber meu orçamento grátis"
- "Baixar o guia"
- "Pedir demo"
- "Enviar mensagem"
- "Começar teste grátis"

### Posicionamento do botão
- Logo depois do último campo
- Alinhado à esquerda com os campos
- Tamanho e contraste suficientes
- Mobile: fixo (sticky) ou claramente visível

### Estados pós-envio
- Estado de carregamento (desabilitar o botão, mostrar spinner)
- Confirmação de sucesso (próximos passos claros)
- Tratamento de erros (mensagem clara, foco no problema)

---

## Confiança e Redução de Atrito

### Perto do formulário
- Declaração de privacidade: "Nunca compartilharemos os seus dados"
- Selos de segurança se coletar dados sensíveis
- Depoimento ou prova social
- Prazo de resposta esperado

### Reduzindo o esforço percebido
- "Leva 30 segundos"
- Indicador do número de campos
- Remova a poluição visual
- Espaço em branco generoso

### Endereçando objeções
- "Sem spam, cancele quando quiser"
- "Não compartilharemos o seu número"
- "Não precisa de cartão de crédito"

---

## Tipos de Formulário: Orientação Específica

### Captura de leads (conteúdo restrito)
- Mínimo de campos viável (muitas vezes só o e-mail)
- Proposta de valor clara sobre o que a pessoa recebe
- Considere fazer as perguntas de enriquecimento depois do download
- Teste somente e-mail vs. e-mail + nome

### Formulário de contato
- Essenciais: e-mail/nome + mensagem
- Telefone opcional
- Defina as expectativas de prazo de resposta
- Ofereça alternativas (chat, telefone)

### Pedido de demo
- Nome, e-mail e empresa obrigatórios
- Telefone: opcional, com escolha de "contato preferido"
- Uma pergunta sobre caso de uso/objetivo ajuda a personalizar
- Calendário embutido pode aumentar a taxa de comparecimento

### Pedido de orçamento/estimativa
- Várias etapas costuma funcionar bem
- Comece com perguntas fáceis
- Detalhes técnicos depois
- Salve o progresso em formulários complexos

### Formulários de pesquisa
- Barra de progresso essencial
- Uma pergunta por tela para engajar
- Lógica de salto (skip logic) para dar relevância
- Considere um incentivo para a conclusão

---

## Otimização Mobile

- Alvos de toque maiores (altura mínima de 44px)
- Tipos de teclado apropriados (e-mail, tel, número)
- Suporte ao preenchimento automático
- Apenas coluna única
- Botão de envio fixo (sticky)
- Digitação mínima (dropdowns, botões)

---

## Mensuração

### Métricas principais
- **Taxa de início do formulário**: visualizações da página → iniciou o formulário
- **Taxa de conclusão**: iniciou → enviou
- **Abandono por campo**: quais campos perdem pessoas
- **Taxa de erro**: por campo
- **Tempo para concluir**: total e por campo
- **Mobile vs. desktop**: conclusão por dispositivo

### O que rastrear
- Visualizações do formulário
- Foco no primeiro campo
- Conclusão de cada campo
- Erros por campo
- Tentativas de envio
- Envios bem-sucedidos

---

## Formato de Saída

### Auditoria do formulário
Para cada problema:
- **Problema**: o que está errado
- **Impacto**: efeito estimado nas conversões
- **Correção**: recomendação específica
- **Prioridade**: alta/média/baixa

### Desenho recomendado do formulário
- **Campos obrigatórios**: lista justificada
- **Campos opcionais**: com a justificativa
- **Ordem dos campos**: sequência recomendada
- **Copy**: rótulos, placeholders, botão
- **Mensagens de erro**: para cada campo
- **Layout**: orientação visual

### Hipóteses de teste
Ideias para testar com A/B, com os resultados esperados

---

## Ideias de Experimentos

### Experimentos de estrutura do formulário

**Layout e fluxo**
- Formulário de etapa única vs. multietapas com barra de progresso
- Layout de campos em 1 coluna vs. 2 colunas
- Formulário embutido na página vs. em página separada
- Alinhamento vertical vs. horizontal dos campos
- Formulário acima da dobra vs. depois do conteúdo

**Otimização de campos**
- Reduzir ao mínimo viável de campos
- Adicionar ou remover o campo de telefone
- Adicionar ou remover o campo de empresa/organização
- Testar o equilíbrio entre campos obrigatórios e opcionais
- Usar enriquecimento de campos para preencher automaticamente dados conhecidos
- Ocultar campos para visitantes recorrentes/conhecidos

**Formulários inteligentes**
- Adicionar validação em tempo real para e-mails e telefones
- Profiling progressivo (perguntar mais ao longo do tempo)
- Campos condicionais com base em respostas anteriores
- Sugestão automática para nomes de empresas

---

### Experimentos de copy e design

**Rótulos e microcopy**
- Testar a clareza e a extensão dos rótulos dos campos
- Otimização do texto dos placeholders
- Texto de ajuda: mostrar vs. ocultar vs. ao passar o mouse
- Tom das mensagens de erro (amigável vs. direto)

**CTAs e botões**
- Variações do texto do botão ("Enviar" vs. "Receber meu orçamento" vs. ação específica)
- Teste de cor e tamanho do botão
- Posição do botão em relação aos campos

**Elementos de confiança**
- Adicionar garantia de privacidade perto do formulário
- Mostrar selos de confiança ao lado do botão de envio
- Adicionar depoimento perto do formulário
- Exibir o prazo de resposta esperado

---

### Experimentos específicos por tipo de formulário

**Formulários de pedido de demo**
- Testar com/sem a exigência de telefone
- Adicionar a escolha de "método de contato preferido"
- Incluir a pergunta "Qual é o seu maior desafio?"
- Testar calendário embutido vs. envio de formulário

**Formulários de captura de leads**
- Somente e-mail vs. e-mail + nome
- Testar a mensagem de proposta de valor acima do formulário
- Estratégias de conteúdo restrito vs. aberto
- Perguntas de enriquecimento pós-envio

**Formulários de contato**
- Adicionar dropdown de roteamento por departamento/assunto
- Testar com/sem a obrigatoriedade do campo de mensagem
- Mostrar métodos de contato alternativos (chat, telefone)
- Mensagem de prazo de resposta esperado

---

### Experimentos de mobile e UX

- Alvos de toque maiores no mobile
- Testar tipos de teclado apropriados por campo
- Botão de envio fixo no mobile
- Foco automático no primeiro campo ao carregar a página
- Testar o estilo do contêiner do formulário (card vs. minimalista)

---

## Perguntas Específicas da Tarefa

1. Qual é a taxa de conclusão atual do seu formulário?
2. Você tem analytics em nível de campo?
3. O que acontece com os dados depois do envio?
4. Quais campos são de fato usados no follow-up?
5. Há exigências de conformidade/legais?
6. Qual é a divisão mobile vs. desktop?

---

## Skills Relacionadas

- **signup**: para formulários de criação de conta
- **popups**: para formulários dentro de popups/modais
- **cro**: para a página que contém o formulário
- **ab-testing**: para testar mudanças no formulário
