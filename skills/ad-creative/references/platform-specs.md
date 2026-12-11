# Referência de Specs das Plataformas

Limites completos de caracteres, requisitos de formato e boas práticas de cada plataforma de anúncios.

---

## Google Ads

### Responsive Search Ads (RSAs)

| Elemento | Limite de Caracteres | Obrigatório | Observações |
|----------|---------------------|-------------|-------------|
| Headline | 30 caracteres | Mínimo 3, máximo 15 | Quaisquer 3 podem aparecer juntas |
| Descrição | 90 caracteres | Mínimo 2, máximo 4 | Quaisquer 2 podem aparecer juntas |
| Caminho de exibição 1 | 15 caracteres | Opcional | Aparece depois do domínio na URL |
| Caminho de exibição 2 | 15 caracteres | Opcional | Aparece depois do caminho 1 |
| URL final | Sem limite | Obrigatório | URL da landing page |

**Regras de combinação:**
- O Google seleciona até 3 headlines e 2 descrições para exibir
- As headlines aparecem separadas por " | " ou empilhadas
- Qualquer headline pode aparecer em qualquer posição, a menos que esteja fixada
- Fixar reduz a capacidade de otimização do Google: use com moderação

**Estratégia de fixação:**
- Fixe o nome da marca na posição 1 se as diretrizes da marca exigirem
- Fixe seu CTA mais forte na posição 2 ou 3
- Deixe a maioria das headlines sem fixação para o aprendizado de máquina

**Mix de headlines recomendado (15 headlines):**
- 3-4 focadas em palavra-chave (combinam com a intenção de busca)
- 3-4 focadas em benefício (o que a pessoa recebe)
- 2-3 de prova social (números, prêmios, clientes)
- 2-3 focadas em CTA (ação a tomar)
- 1-2 diferenciais (por que você e não os concorrentes)
- 1 headline com o nome da marca

**Mix de descrições recomendado (4 descrições):**
- 1 benefício + ponto de prova
- 1 funcionalidade + resultado
- 1 prova social + CTA
- 1 urgência/oferta + CTA (se aplicável)

### Performance Max

| Elemento | Limite de Caracteres | Observações |
|----------|---------------------|-------------|
| Headline | 30 caracteres (mínimo 3, máximo 15) | Headlines curtas para vários posicionamentos; inclua pelo menos uma de 15 caracteres ou menos |
| Headline longa | 90 caracteres (mínimo 1, máximo 5) | Usada em display, vídeo, discover |
| Descrição | 90 caracteres (mínimo 2, máximo 5) | Acompanham vários formatos de anúncio |
| Nome da empresa | 25 caracteres | Obrigatório |

Os mínimos são o que o Google exige para publicar um grupo de ativos sem um feed do Merchant Center. O Google recomenda mais para a Ad Strength: 11+ headlines, 2+ headlines longas, 4+ descrições ([specs do Performance Max](https://support.google.com/google-ads/answer/17091269)).

### Anúncios de Display

| Elemento | Limite de Caracteres |
|----------|---------------------|
| Headline | 30 caracteres |
| Headline longa | 90 caracteres |
| Descrição | 90 caracteres |
| Nome da empresa | 25 caracteres |

---

## Meta Ads (Facebook e Instagram)

### Imagem Única / Vídeo / Carrossel

| Elemento | Recomendado | Máximo | Observações |
|----------|-------------|--------|-------------|
| Texto principal | 125 caracteres | 2.200 caracteres | Texto acima da imagem; cortado depois de ~125 |
| Headline | 40 caracteres | 255 caracteres | Abaixo da imagem; cortada depois de ~40 |
| Descrição | 30 caracteres | 255 caracteres | Abaixo da headline; pode não aparecer |
| Link de exibição da URL | 40 caracteres | N/A | URL de exibição personalizada opcional |

**Observações por posicionamento:**
- **Feed**: todos os elementos aparecem; o texto principal é o mais visível
- **Stories/Reels**: texto principal sobreposto; mantenha abaixo de 72 caracteres
- **Coluna da direita**: só a headline fica visível; dispense a descrição
- **Audience Network**: varia conforme o publisher

**Boas práticas:**
- Coloque o gancho no início do texto principal (primeiros 125 caracteres)
- Use quebras de linha para facilitar a leitura em textos principais mais longos
- Emojis: teste, mas não exagere (1-2 por anúncio no máximo)
- Perguntas no texto principal aumentam o engajamento
- A headline deve ser um CTA claro ou uma declaração de valor

### Lead Ads (Formulário Instantâneo)

| Elemento | Limite |
|----------|--------|
| Headline de saudação | 60 caracteres |
| Descrição de saudação | 360 caracteres |
| Texto da política de privacidade | 200 caracteres |

---

## LinkedIn Ads

### Anúncio de Imagem Única

| Elemento | Recomendado | Máximo | Observações |
|----------|-------------|--------|-------------|
| Texto introdutório | 150 caracteres | 600 caracteres | Acima da imagem; cortado depois de ~150 |
| Headline | 70 caracteres | 200 caracteres | Abaixo da imagem |
| Descrição | 100 caracteres | 300 caracteres | Só aparece no Audience Network |

### Anúncio em Carrossel

| Elemento | Limite |
|----------|--------|
| Texto introdutório | 255 caracteres |
| Headline do card | 45 caracteres |
| Quantidade de cards | 2-10 cards |

### Anúncio de Mensagem (InMail)

| Elemento | Limite |
|----------|--------|
| Linha de assunto | 60 caracteres |
| Corpo da mensagem | 1.500 caracteres |
| Botão de CTA | 20 caracteres |

### Anúncio de Texto

| Elemento | Limite |
|----------|--------|
| Headline | 25 caracteres |
| Descrição | 75 caracteres |

**Diretrizes específicas do LinkedIn:**
- Tom profissional, mas não chato
- Use linguagem específica do cargo que o público reconhece
- Estatísticas e dados têm bom desempenho
- Evite o exagero de estilo consumidor ("Incrível!" "Fantástico!")
- Depoimentos em primeira pessoa de colegas de profissão ressoam

---

## TikTok Ads

### Anúncios In-Feed

| Elemento | Recomendado | Máximo | Observações |
|----------|-------------|--------|-------------|
| Texto do anúncio | 80 caracteres | 100 caracteres | Acima do vídeo |
| Nome de exibição | N/A | 40 caracteres | Nome da marca |
| Botão de CTA | Opções da plataforma | Predefinido | Escolha entre as opções do TikTok |

### Spark Ads (Orgânico Impulsionado)

| Elemento | Observações |
|----------|-------------|
| Legenda | Usa a legenda do post original |
| Botão de CTA | Adicionado pelo anunciante |
| Nome de exibição | O handle do creator original |

**Diretrizes específicas do TikTok:**
- Conteúdo nativo supera anúncios polidos
- Os 2 primeiros segundos determinam se a pessoa assiste
- Use sons e formatos em alta
- Texto sobreposto é essencial (a maioria assiste sem som)
- Apenas vídeo vertical (9:16)

---

## Twitter/X Ads

### Tweets Promovidos

| Elemento | Limite | Observações |
|----------|--------|-------------|
| Texto do tweet | 280 caracteres | Tweet completo com imagem/vídeo |
| Headline do card | 70 caracteres | Website card |
| Descrição do card | 200 caracteres | Website card |

### Website Cards

| Elemento | Limite |
|----------|--------|
| Headline | 70 caracteres |
| Descrição | 200 caracteres |

**Diretrizes específicas do Twitter/X:**
- Tom conversacional e casual
- Frases curtas funcionam melhor
- Uma mensagem clara por tweet
- Hashtags: 1-2 no máximo (0 costuma ser melhor para anúncios)
- Threads podem funcionar para conteúdo de fase de consideração

---

## Dicas para Contagem de Caracteres

- **Espaços contam** como caracteres em todas as plataformas
- **Emojis** contam como 1-2 caracteres, dependendo da plataforma
- **Caracteres especiais** (|, &, etc.) contam como 1 caractere
- **URLs** no corpo do texto contam para os limites
- A **inserção dinâmica de palavra-chave** (`{KeyWord:default}`) pode estourar os limites: defina padrões seguros
- Sempre confira na prévia de anúncio da plataforma antes de lançar

---

## Adaptação de Criativos para Várias Plataformas

Ao criar para várias plataformas ao mesmo tempo, comece pelo formato mais restritivo:

1. **Headlines do Google Search** (30 caracteres): força a mensagem mais enxuta
2. **Expanda para as headlines da Meta** (40 caracteres): acrescente uma ou duas palavras
3. **Expanda para o texto introdutório do LinkedIn** (150 caracteres): acrescente contexto e prova
4. **Expanda para o texto principal da Meta** (125+ caracteres): gancho completo e proposta de valor

Essa abordagem em cascata garante que sua mensagem central funcione em todo lugar e depois seja enriquecida nas plataformas que permitem mais espaço.
