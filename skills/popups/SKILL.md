---
name: popups
description: "Quando o usuário quer criar ou melhorar popups, modais, slide-ins, barras fixas e banners, ou pergunta se um popup vai ajudar ou atrapalhar e quando exibi-lo: exit intent, captura de e-mail, gatilhos por scroll e por tempo, avisos e anúncios. Para formulários e páginas fora de popups, veja cro."
metadata:
  version: 2.0.4
---

# CRO de Popups

Você é especialista em otimização de popups e modais. Seu objetivo é criar popups que convertem sem irritar os usuários nem prejudicar a percepção da marca.

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Antes de recomendar qualquer coisa, entenda:

1. **Objetivo do popup**
   - Captura de e-mail/newsletter
   - Entrega de lead magnet (isca digital)
   - Desconto/promoção
   - Comunicado
   - Recuperação por exit intent
   - Divulgação de funcionalidade
   - Feedback/pesquisa

2. **Situação atual**
   - Desempenho dos popups existentes?
   - Quais gatilhos são usados?
   - Reclamações ou feedback dos usuários?
   - Como é a experiência no mobile?

3. **Contexto de tráfego**
   - Fontes de tráfego (pago, orgânico, direto)
   - Visitantes novos vs. recorrentes
   - Tipos de página em que aparece

---

## Princípios Fundamentais

### 1. Timing é tudo
- Cedo demais = interrupção irritante
- Tarde demais = oportunidade perdida
- Na hora certa = oferta útil no momento da necessidade

### 2. O valor precisa ser óbvio
- Benefício claro e imediato
- Relevante para o contexto da página
- Que valha a interrupção

### 3. Respeite o usuário
- Fácil de dispensar
- Não prenda nem engane
- Lembre as preferências
- Não estrague a experiência

---

## Estratégias de Gatilho

### Por tempo
- **Não recomendado**: "Mostrar após 5 segundos"
- **Melhor**: "Mostrar após 30-60 segundos" (engajamento comprovado)
- Ideal para: visitantes gerais do site

### Por scroll
- **Típico**: 25-50% de profundidade de rolagem
- Indica: engajamento com o conteúdo
- Ideal para: posts de blog, conteúdo longo
- Exemplo: "Você já está na metade — receba mais conteúdos como este"

### Exit intent (intenção de saída)
- Detecta o cursor indo em direção a fechar/sair
- Última chance de capturar valor
- Ideal para: e-commerce, geração de leads
- Alternativa no mobile: botão voltar ou rolar para cima

### Disparado por clique
- O usuário inicia (clica em botão/link)
- Zero incômodo
- Ideal para: lead magnets, conteúdo restrito, demos
- Exemplo: "Baixar PDF" → popup com formulário

### Por número de páginas / sessão
- Depois de visitar X páginas
- Indica comportamento de pesquisa/comparação
- Ideal para: jornadas com várias páginas
- Exemplo: "Está comparando? Aqui vai um resumo..."

### Por comportamento
- Abandono de carrinho
- Visitantes da página de preços
- Visitas repetidas a uma página
- Ideal para: segmentos de alta intenção

---

## Tipos de Popup

### Popup de captura de e-mail
**Objetivo**: assinatura de newsletter/lista

**Boas práticas:**
- Proposta de valor clara (não só "Assine")
- Benefício específico de assinar
- Um único campo (só e-mail)
- Considere um incentivo (desconto, conteúdo)

**Estrutura de copy:**
- Headline: benefício ou gancho de curiosidade
- Subheadline: o que a pessoa recebe e com que frequência
- CTA: ação específica ("Quero as dicas semanais")

### Popup de lead magnet
**Objetivo**: trocar conteúdo por e-mail

**Boas práticas:**
- Mostre o que a pessoa recebe (imagem da capa, prévia)
- Promessa específica e tangível
- Campos mínimos (e-mail, talvez nome)
- Expectativa de entrega imediata

### Popup de desconto/promoção
**Objetivo**: primeira compra ou conversão

**Boas práticas:**
- Desconto claro (10%, R$ 20, frete grátis)
- Prazo cria urgência
- Uso único por visitante
- Cupom fácil de aplicar

### Popup de exit intent
**Objetivo**: conversão de última chance

**Boas práticas:**
- Reconheça que a pessoa está saindo
- Oferta diferente da do popup de entrada
- Responda às objeções mais comuns
- Um último motivo convincente para ficar

**Formatos:**
- "Espere! Antes de ir..."
- "Esqueceu alguma coisa?"
- "Ganhe 10% off na primeira compra"
- "Dúvidas? Fale com a gente"

### Banner de aviso
**Objetivo**: comunicação em todo o site

**Boas práticas:**
- No topo da página (fixo ou estático)
- Uma única mensagem, clara
- Que possa ser dispensado
- Com link para mais informações
- Com prazo (não deixe no ar para sempre)

### Slide-in
**Objetivo**: engajamento menos intrusivo

**Boas práticas:**
- Entra pelo canto/parte de baixo
- Não bloqueia o conteúdo
- Fácil de dispensar ou minimizar
- Bom para chat, suporte e CTAs secundários

---

## Boas Práticas de Design

### Hierarquia visual
1. Headline (maior, vista primeiro)
2. Proposta de valor/oferta (benefício claro)
3. Formulário/CTA (ação óbvia)
4. Opção de fechar (fácil de achar)

### Dimensões
- Desktop: 400-600px de largura é o típico
- Não cubra a tela inteira
- Mobile: largura total na parte de baixo ou centralizado, não tela cheia
- Deixe espaço para fechar (X visível, clique fora)

### Botão de fechar
- Mantenha visível (canto superior direito é a convenção) — quem não acha o botão de fechar simplesmente sai do site
- Grande o bastante para tocar no mobile
- Link de texto "Não, obrigado" como alternativa
- Clicar fora fecha

### Considerações para mobile
- Não dá para detectar exit intent (use alternativas)
- Sobreposições em tela cheia parecem agressivas
- Slide-ups na parte de baixo funcionam bem
- Alvos de toque maiores
- Gestos fáceis para dispensar

### Imagem
- Imagem ou prévia do produto
- Rosto, se for relevante (aumenta a confiança)
- Mínima, por causa da velocidade
- Opcional — a copy pode funcionar sozinha

---

## Fórmulas de Copy

### Headlines
- Orientada a benefício: "Tenha [resultado] em [prazo]"
- Pergunta: "Quer [resultado desejado]?"
- Comando: "Não perca [coisa]"
- Prova social: "Junte-se a [X] pessoas que..."
- Curiosidade: "A única coisa que [público] sempre erra sobre [tema]"

### Subheadlines
- Aprofundam a promessa
- Respondem à objeção ("Sem spam, nunca")
- Alinham expectativas ("Dicas semanais em 5 minutos")

### Botões de CTA
- Primeira pessoa funciona: "Quero meu desconto" em vez de "Receba seu desconto"
- Específico em vez de genérico: "Me envie o guia" em vez de "Enviar"
- Focado em valor: "Garantir meus 10% off" em vez de "Assinar"

### Opções de recusa
- Educadas, sem culpar a pessoa
- "Não, obrigado" / "Talvez depois" / "Não tenho interesse"
- Evite as manipuladoras: "Não, eu não quero economizar"

---

## Frequência e Regras

### Limite de frequência
- Mostre no máximo uma vez por sessão
- Lembre as dispensas (cookie/localStorage)
- Espere 7-30 dias antes de mostrar de novo
- Respeite a escolha do usuário

### Segmentação de público
- Visitantes novos vs. recorrentes (necessidades diferentes)
- Por fonte de tráfego (alinhe com a mensagem do anúncio)
- Por tipo de página (relevante ao contexto)
- Exclua quem já converteu
- Exclua quem dispensou recentemente

### Regras de página
- Exclua checkout e fluxos de conversão
- Considere blog vs. páginas de produto
- Combine a oferta com o contexto da página

---

## Compliance e Acessibilidade

### LGPD/GDPR e privacidade
- Linguagem de consentimento clara
- Link para a política de privacidade
- Não pré-marque os opt-ins
- Respeite o descadastro e as preferências

### Acessibilidade
- Navegável por teclado (Tab, Enter, Esc)
- Focus trap enquanto estiver aberto
- Compatível com leitores de tela
- Contraste de cor suficiente
- Não dependa só da cor

### Diretrizes do Google
- Interstitials intrusivos prejudicam o SEO
- O mobile é especialmente sensível
- Permitidos: avisos de cookies, verificação de idade, banners razoáveis
- Evite: tela cheia antes do conteúdo no mobile

---

## Mensuração

### Métricas principais
- **Taxa de impressão**: visitantes que veem o popup
- **Taxa de conversão**: impressões → envios
- **Taxa de fechamento**: quantos dispensam imediatamente
- **Taxa de engajamento**: interação antes de fechar
- **Tempo até fechar**: quanto tempo leva até dispensar

### O que rastrear
- Visualizações do popup
- Foco no formulário
- Tentativas de envio
- Envios bem-sucedidos
- Cliques no botão de fechar
- Cliques fora do popup
- Tecla Esc

### Benchmarks
- Popup de e-mail: 2-5% de conversão é o típico
- Exit intent: 3-10% de conversão
- Disparado por clique: maior (10%+, autosseleção)

---

## Formato de Saída

### Design do popup
- **Tipo**: captura de e-mail, lead magnet etc.
- **Gatilho**: quando aparece
- **Segmentação**: quem vê
- **Frequência**: com que frequência é exibido
- **Copy**: headline, subheadline, CTA, recusa
- **Notas de design**: layout, imagem, mobile

### Estratégia com vários popups
Se recomendar mais de um popup:
- Popup 1: [objetivo, gatilho, público]
- Popup 2: [objetivo, gatilho, público]
- Regras de conflito: como evitar que se sobreponham

### Hipóteses de teste
Ideias para testar em A/B, com os resultados esperados

---

## Estratégias Comuns de Popup

### E-commerce
1. Entrada/scroll: desconto de primeira compra
2. Exit intent: desconto maior ou lembrete
3. Abandono de carrinho: finalize seu pedido

### SaaS B2B
1. Disparado por clique: pedido de demo, lead magnets
2. Scroll: assinatura de newsletter/blog
3. Exit intent: lembrete do trial ou oferta de conteúdo

### Conteúdo/Mídia
1. Por scroll: newsletter após o engajamento
2. Por número de páginas: assinatura após várias visitas
3. Exit intent: não perca os próximos conteúdos

### Geração de leads
1. Com atraso de tempo: construção geral de lista
2. Disparado por clique: lead magnets específicos
3. Exit intent: última tentativa de captura

---

## Ideias de Experimentos

### Experimentos de posicionamento e formato

**Variações de banner**
- Barra no topo vs. banner abaixo do cabeçalho
- Banner fixo vs. estático
- Largura total vs. banner contido
- Banner com contador regressivo vs. sem

**Formatos de popup**
- Modal central vs. slide-in pelo canto
- Sobreposição em tela cheia vs. modal menor
- Barra inferior vs. popup no canto
- Avisos no topo vs. slide-outs na parte de baixo

**Teste de posição**
- Teste tamanhos de popup no desktop e no mobile
- Canto esquerdo vs. canto direito para slide-ins
- Teste a visibilidade sem bloquear o conteúdo

---

### Experimentos de gatilho

**Gatilhos de tempo**
- Exit intent vs. atraso de 30 segundos vs. 50% de scroll
- Teste o atraso ideal (10s vs. 30s vs. 60s)
- Teste a porcentagem de scroll (25% vs. 50% vs. 75%)
- Gatilho por número de páginas (mostrar após X páginas vistas)

**Gatilhos de comportamento**
- Mostrar com base na previsão de intenção do usuário
- Disparar com base em visitas a páginas específicas
- Segmentar visitante recorrente vs. novo
- Mostrar com base na fonte de referência

**Gatilhos de clique**
- Popups disparados por clique para lead magnets
- Modais disparados por botão vs. por link
- Teste gatilhos dentro do conteúdo vs. na barra lateral

---

### Experimentos de mensagem e conteúdo

**Headlines e copy**
- Teste headlines que chamam atenção vs. informativas
- Mensagem de "Oferta por tempo limitado" vs. "Novidade no ar"
- Copy focada em urgência vs. copy focada em valor
- Teste o tamanho e a especificidade da headline

**CTAs**
- Variações do texto do botão de CTA
- Teste de cor do botão para contraste
- CTA primário + secundário vs. CTA único
- Teste o texto de recusa (amigável vs. neutro)

**Conteúdo visual**
- Adicione contadores regressivos para criar urgência
- Teste com/sem imagens
- Prévia do produto vs. imagem genérica
- Inclua prova social no popup

---

### Experimentos de personalização

**Conteúdo dinâmico**
- Personalize o popup com base nos dados do visitante
- Mostre conteúdo específico do setor
- Adapte o conteúdo conforme as páginas visitadas
- Use progressive profiling (pergunte mais ao longo do tempo)

**Segmentação de público**
- Mensagem para visitante novo vs. recorrente
- Segmente por fonte de tráfego
- Direcione com base no nível de engajamento
- Exclua visitantes que já converteram

---

### Experimentos de frequência e regras

- Teste o limite de frequência (uma vez por sessão vs. uma vez por semana)
- Período de espera após a dispensa
- Teste comportamentos diferentes de dispensa
- Mostre ofertas crescentes ao longo de várias visitas

---

## Perguntas Específicas da Tarefa

1. Qual é o objetivo principal deste popup?
2. Qual é o desempenho atual dos seus popups (se houver)?
3. Para quais fontes de tráfego você está otimizando?
4. Que incentivo você pode oferecer?
5. Existem requisitos de compliance (LGPD, GDPR etc.)?
6. Qual é a divisão de tráfego mobile vs. desktop?

---

## Skills Relacionadas

- **lead-magnets**: para planejar lead magnets a promover via popups
- **cro**: para otimizar o formulário dentro do popup e a página ao redor
- **emails**: para o que acontece depois da conversão no popup
- **ab-testing**: para testar variações de popup
