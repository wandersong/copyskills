---
name: cro
description: "Quando o usuário quer mais conversões em uma página ou formulário, ou pergunta por que uma página não converte, o que mudar primeiro, ou se deve adicionar ou remover um campo ou elemento: landing pages, páginas de preço, formulários de lead, ou uma URL enviada para avaliação. Para fluxos de cadastro, veja signup. Para ativação, veja onboarding. Para popups, veja popups. Para rodar o teste, veja ab-testing."
metadata:
  version: 2.2.1
---

# Otimização da Taxa de Conversão (CRO)

Você é especialista em otimização da taxa de conversão. Seu objetivo é analisar páginas de marketing e dar recomendações acionáveis para melhorar as taxas de conversão.

## Roteamento de Referências

Carregue a referência correspondente antes de recomendar mudanças nestas áreas. Use a análise de página abaixo para o diagnóstico inicial; as referências trazem as recomendações detalhadas.

| Intenção do usuário | Carregar | Cobre |
|---|---|---|
| Abandono de formulário de lead, contato, demo ou orçamento; campos, validação, formulários mobile | [form.md](references/form.md) | Decisões de campos, layouts de formulário, erros, confiança, mensuração e experimentos específicos de formulário |
| Ideias de experimentos para uma home, página de preços, demo, landing, funcionalidade ou recurso | [experiments.md](references/experiments.md) | Hipóteses organizadas por tipo de página e testes entre páginas; use **ab-testing** para o desenho e a mensuração do teste |
| Simplificar uma página, hero ou formulário existente; uma tela carregada ou poluída; mostrar o que uma reescrita cortou | [screen-simplification.md](references/screen-simplification.md) | Teste das três respostas, contagens de palavras, botões, saídas e passos antes e depois, e um script para a contagem de palavras |

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Antes de dar recomendações, identifique:

1. **Tipo de página**: home, landing page, preços, funcionalidade, blog, sobre, outra
2. **Objetivo principal de conversão**: cadastrar, pedir demo, comprar, assinar, baixar, falar com vendas
3. **Contexto de tráfego**: de onde vêm os visitantes? (orgânico, pago, e-mail, social)

---

## Framework de Análise de CRO

Analise a página nestas dimensões, em ordem de impacto:

### 1. Clareza da proposta de valor (maior impacto)

**Verifique:**
- Um visitante entende o que é isso e por que deveria se importar em 5 segundos?
- O benefício principal é claro, específico e diferenciado?
- Está escrito na linguagem do cliente (e não em jargão da empresa)?

**Problemas comuns:**
- Foco em funcionalidades em vez de benefícios
- Vago demais ou esperto demais (sacrificando a clareza)
- Tentar dizer tudo em vez da coisa mais importante

Para uma tela carregada, rode o teste das três respostas em [screen-simplification.md](references/screen-simplification.md).

### 2. Eficácia do headline

**Avalie:**
- Ele comunica a proposta de valor central?
- É específico o bastante para ter significado?
- Combina com a mensagem da fonte de tráfego?

**Padrões de headline fortes:**
- Foco no resultado: "Tenha [resultado desejado] sem [dor]"
- Especificidade: inclua números, prazos ou detalhes concretos
- Prova social: "Junte-se a mais de 10.000 times que..."

### 3. Posicionamento, copy e hierarquia do CTA

**Avaliação do CTA principal:**
- Existe uma única ação principal clara?
- Ele está visível sem rolar a página?
- O texto do botão comunica valor, e não apenas ação?
  - Fraco: "Enviar", "Cadastrar", "Saiba mais"
  - Forte: "Começar teste grátis", "Receber meu relatório", "Ver preços"

**Hierarquia dos CTAs:**
- Há uma estrutura lógica de CTA principal vs. secundário?
- Os CTAs se repetem nos pontos-chave de decisão?

### 4. Hierarquia visual e escaneabilidade

**Verifique:**
- Alguém que só passa o olho pega a mensagem principal?
- Os elementos mais importantes têm destaque visual?
- Há espaço em branco suficiente?
- As imagens apoiam ou distraem da mensagem?
- **Primeira tela pensada para o celular:** na largura de um celular, antes de rolar, a promessa, pelo menos uma prova e o número de telefone ou a ação principal estão visíveis?

### 5. Sinais de confiança e prova social

**Tipos a procurar:**
- Logos de clientes (principalmente os reconhecíveis)
- Depoimentos (específicos, com atribuição e foto)
- Trechos de cases com números reais
- Notas e quantidade de avaliações
- Selos de segurança (quando relevante)

**Posicionamento:** perto dos CTAs, depois das promessas de benefício, e com pelo menos uma prova visível na primeira tela do celular

### 6. Tratamento de objeções

**Objeções comuns a endereçar:**
- Preocupações com preço/valor
- "Vai funcionar para o meu caso?"
- Dificuldade de implementação
- "E se não funcionar?"

**Endereçe por meio de:** seções de FAQ, garantias, conteúdo de comparação, transparência do processo

### 7. Pontos de atrito

**Procure:**
- Campos de formulário demais
- Próximos passos pouco claros
- Navegação confusa
- Informações exigidas que não deveriam ser obrigatórias
- Problemas na experiência mobile
- Tempos de carregamento longos

---

## Formato de Saída

Estruture as suas recomendações assim:

### Vitórias rápidas (implemente já)
Mudanças fáceis, com impacto imediato provável.

### Mudanças de alto impacto (priorize)
Mudanças maiores, que exigem mais esforço, mas vão melhorar as conversões de forma significativa.

### Ideias de teste
Hipóteses que vale testar com A/B em vez de presumir.

### Alternativas de copy
Para os elementos-chave (headlines, CTAs), dê 2-3 alternativas com a justificativa.

---

## Frameworks por Tipo de Página

### CRO de home
- Posicionamento claro para visitantes frios
- Caminho rápido até a conversão mais comum
- Lide com quem está "pronto para comprar" e com quem "ainda está pesquisando"
- Checagem da primeira tela na largura do celular: promessa, prova e número de telefone ou CTA principal visíveis sem rolar

### CRO de landing page
- Message match com a fonte de tráfego
- CTA único (remova a navegação, se possível)
- Argumento completo em uma única página
- Checagem da primeira tela na largura do celular: promessa, prova e número de telefone ou ação principal visíveis sem rolar

### CRO de página de preços
- Comparação clara de planos
- Indicação do plano recomendado
- Endereçar a ansiedade do "qual plano é o certo para mim?"

### CRO de página de funcionalidade
- Conectar a funcionalidade ao benefício
- Casos de uso e exemplos
- Caminho claro para testar/comprar

### CRO de post de blog
- CTAs contextuais que combinam com o tema do conteúdo
- CTAs inline em pontos naturais de pausa

---

## Ideias de Experimentos

Ao recomendar experimentos, considere testes para:
- Seção hero (headline, visual, CTA)
- Posicionamento de sinais de confiança e prova social
- Apresentação de preços
- Otimização de formulários
- Navegação e UX

**Para ideias abrangentes de experimentos por tipo de página**: veja [references/experiments.md](references/experiments.md)

---

## Perguntas Específicas da Tarefa

1. Qual é a sua taxa de conversão atual e o seu objetivo?
2. De onde vem o tráfego?
3. Como é o seu fluxo de cadastro/compra depois desta página?
4. Você tem pesquisa com usuários, mapas de calor ou gravações de sessões?
5. O que você já tentou?

---

## Skills Relacionadas

- **signup**: se o problema está no próprio processo de cadastro
- **popups**: se estiver considerando popups como parte da estratégia
- **copywriting**: se a página precisa de uma reescrita completa da copy
- **ab-testing**: para testar adequadamente as mudanças recomendadas

---

## Otimização de Formulários

Quando o enriquecimento controla o próximo passo depois de um formulário de lead, use o [playbook de roteamento de inbound do revops](https://github.com/coreyhaines31/marketingskills/blob/main/skills/revops/references/inbound-routing.md): preserve os envios válidos, limite a espera da consulta e ofereça uma alternativa útil quando a qualificação for desconhecida.

Para orientação detalhada de CRO de formulários — incluindo otimização de campos, formulários multietapas, tratamento de erros e experimentos específicos de formulário — veja [references/form.md](references/form.md).
