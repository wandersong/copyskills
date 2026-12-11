# Guia de Prompts para Imagens com IA

Como escrever prompts eficazes para modelos de geração de imagens por IA (Gemini image, Flux, Ideogram, GPT Image, Midjourney). Os prompts de exemplo e as palavras-chave de estilo ficam em inglês, de propósito: é o idioma em que a maioria dos modelos responde melhor.

---

## Estrutura do Prompt

Um bom prompt de imagem segue esta fórmula:

```
[Subject] + [Setting/context] + [Visual style] + [Lighting] + [Composition] + [Technical specs]
```

### Exemplos de prompts por caso de uso

**Hero de blog — produto SaaS:**
```
A clean workspace with a laptop displaying a colorful analytics dashboard,
minimalist desk with a coffee cup and notebook,
bright natural window lighting from the right,
shallow depth of field, commercial photography style,
1200x630, high resolution
```

**Gráfico para redes sociais — anúncio:**
```
Abstract flowing gradient in deep purple and electric blue,
geometric shapes forming a network pattern,
dramatic rim lighting on edges,
modern tech aesthetic, clean and minimal,
1080x1080, vibrant colors
```

**Foto lifestyle de produto:**
```
A person in a modern office smiling while looking at a tablet,
showing a project management interface on screen,
warm candid photography, natural lighting,
medium shot, shallow depth of field, editorial style
```

**Banner de perfil — profissional:**
```
Wide panoramic abstract background in navy blue and teal,
subtle geometric grid pattern with soft gradient,
clean corporate aesthetic, muted lighting,
1584x396, no text, space for logo overlay on left third
```

**Listagem em diretório — Product Hunt:**
```
Product screenshot on a clean gradient background,
soft shadow underneath, slight 3D perspective tilt,
modern SaaS product presentation style,
1270x760, bright and professional
```

---

## Palavras-Chave de Estilo

### Fotorrealista (Photorealistic)
- "commercial photography"
- "shot on Canon EOS R5"
- "editorial style"
- "natural lighting"
- "shallow depth of field"

### Limpo/Corporativo (Clean/Corporate)
- "clean modern aesthetic"
- "minimal design"
- "professional corporate style"
- "bright and airy"
- "white background"

### Ilustrativo (Illustrative)
- "flat vector illustration"
- "isometric 3D render"
- "hand-drawn sketch style"
- "watercolor illustration"
- "line art"

### Abstrato/Marca (Abstract/Brand)
- "flowing gradient"
- "geometric pattern"
- "abstract data visualization"
- "particle effects"
- "holographic iridescent"

### Tech/SaaS
- "dark mode UI aesthetic"
- "neon accent lighting"
- "glassmorphism"
- "futuristic minimal"
- "developer-focused"

---

## Palavras-Chave de Iluminação

| Termo | Efeito | Ideal para |
|-------|--------|------------|
| **Natural light** | Sensação quente e orgânica | Lifestyle, editorial |
| **Studio lighting** | Uniforme, controlada | Fotos de produto |
| **Rim lighting** | Realce nas bordas, dramática | Imagens hero, abstratos |
| **Soft directional** | Sombras suaves, dá dimensão | Cabeçalhos de blog |
| **Volumetric** | Raios de luz, atmosférica | Dramático, cinematográfico |
| **Flat/even** | Sem sombras, limpa | Ícones, diagramas |
| **Golden hour** | Tons laranja quentes | Lifestyle, externas |
| **High key** | Clara, sombras mínimas | Limpo, corporativo |

---

## Palavras-Chave de Composição

| Termo | Efeito | Ideal para |
|-------|--------|------------|
| **Rule of thirds** | Assunto fora do centro | Editorial, lifestyle |
| **Centered** | Assunto no meio | Fotos de produto, ícones |
| **Wide/panoramic** | Visão ampla | Banners, cabeçalhos |
| **Close-up/macro** | Foco no detalhe | Textura, detalhe de produto |
| **Bird's eye/overhead** | Visão de cima para baixo | Mesas de trabalho, flat lays |
| **Negative space** | Espaço para sobreposição de texto | Cabeçalhos de blog, banners |
| **Symmetrical** | Equilibrada, formal | Corporativo, luxo |

---

## Dicas Específicas por Modelo

### Gemini Image (Google)

- Uma opção de uso geral para imagens de marketing
- Suporta **edição de imagem** — envie uma imagem existente e descreva as mudanças
- Renderiza texto; mantenha em headlines curtas
- Especifique "high resolution" para o melhor resultado
- Funciona bem com prompts detalhados e descritivos
- Chamado pela Gemini API; aceita até 14 imagens de referência em uma única requisição

### Flux (Black Forest Labs)

- A **referência com várias imagens** é o principal motivo para escolhê-lo: envie screenshots de produto, ativos de marca ou referências de estilo (até dez no FLUX 3 Image)
- Serve para **consistência de marca** em um conjunto de imagens
- Use o FLUX 3 Image para os ativos finais e um nível Klein para rascunhos. O FLUX.2 [dev] tem pesos abertos apenas para uso local e não comercial
- Os níveis Klein são a opção de menor custo para lotes de alto volume (confira os [preços da BFL](https://docs.bfl.ai/quick_start/pricing))
- Transferência de estilo via imagens de referência > palavras-chave de estilo no prompt
- Os prompts podem ser mais curtos que em outros modelos — as referências fazem o trabalho pesado

### Ideogram

- **Renderização de texto forte**, seu principal diferencial
- Use quando precisar de headlines, slogans ou nomes de marca na imagem
- Referências de estilo (até 10 imagens via API) para consistência de marca
- Suporta o aprimoramento automático "Magic Prompt"
- Mantenha os pedidos de texto simples — no máximo 3-5 palavras, para ter confiabilidade
- Serve para gráficos sociais e banners que precisam do texto embutido

### GPT Image (OpenAI)

- A OpenAI direciona as novas integrações para o `gpt-image-2.6-sunburst` ou o `gpt-image-2.6-flare` (conferido em 2026-11-19). Os IDs mais antigos têm cronograma de desativação; confira a página de descontinuações da OpenAI antes de fixar um
- Integrado ao ChatGPT — geração de imagem conversacional
- Bom em seguir prompts detalhados
- Renderiza texto; teste a sua headline antes de confiar nela
- Reescrita automática do prompt — pode se desviar do pedido exato
- Serve para trabalhos pontuais rápidos pela interface do ChatGPT
- A API dá mais controle que a interface do ChatGPT

### Midjourney

- Conhecido pela saída estilizada e com direção de arte
- Sem API oficial — interface via Discord ou web
- **Não é amigável a agentes** — use apenas para exploração criativa manual
- Flags de estilo: `--style raw` para menos estilização, `--ar 16:9` para a proporção
- Serve para imagens hero em que a direção de arte importa mais que o controle exato
- A renderização de texto melhorou ao longo das versões, mas é mais difícil de controlar do que nos modelos focados em texto. Confira as notas da versão atual

---

## Erros Comuns de Prompt

| Erro | Por que falha | Correção |
|------|---------------|----------|
| "A professional image" | Sem detalhe visual | Descreva assunto, cenário, estilo, iluminação |
| Longo parágrafo de texto na imagem | Os modelos não conseguem renderizar parágrafos | 3-5 palavras no máximo; adicione o texto no pós-processamento |
| "Make it look good" | Não é acionável | Especifique o estilo: "commercial photography, bright" |
| Prompts com mais de 200 palavras | Os modelos perdem o foco | 40-80 palavras, específico em vez de abrangente |
| Sem proporção | Tamanho de saída aleatório | Sempre especifique as dimensões ou a proporção |
| "Logo in bottom right" | Posicionamento pouco confiável | Adicione os logos no pós-processamento |
| "Make it viral" | Não é uma instrução visual | Descreva a estética que você quer |
| Pedir screenshots de UI | A IA alucina interfaces | Capture screenshots reais |

---

## Fluxo de Geração em Lote

Quando precisar de várias imagens com estilo consistente (por exemplo, uma série de blog ou uma campanha social):

1. **Gere de 3 a 4 imagens de teste** com prompts de estilo diferentes
2. **Escolha o estilo vencedor** com base no encaixe com a marca
3. **Salve o prompt exato** como o seu template
4. **Use a multirreferência do Flux** — envie a imagem vencedora como referência de estilo
5. **Gere em lote** variações com o mesmo estilo e assuntos diferentes
6. **Pós-processe** — adicione sobreposições de texto, logos e recortes para os tamanhos de cada plataforma

---

## Referência Rápida de Proporções

| Caso de uso | Proporção | Pixels | Observações |
|-------------|-----------|--------|-------------|
| Hero de blog / imagem OG | 1,91:1 | 1200x630 | Padrão universal da web |
| Hero em largura total | 16:9 | 1920x1080 | Cabeçalhos de site |
| Instagram Feed | 1:1 | 1080x1080 | Quadrado |
| Instagram Feed (alto) | 4:5 | 1080x1350 | Mais área de tela |
| Stories / Reels | 9:16 | 1080x1920 | Vertical em tela cheia |
| Capa do LinkedIn | 4:1 | 1584x396 | Perfil pessoal |
| Cabeçalho do Twitter/X | 3:1 | 1500x500 | Banner de perfil |
| Galeria do Product Hunt | 5:3 | 1270x760 | Página de lançamento |
| Prévia social do GitHub | 2:1 | 1280x640 | Card de link do repositório |

---

## Otimização de Custos

- **Itere primeiro em baixa qualidade** — use o FLUX.2 [dev] ou o Gemini Flash para rascunhos e suba de nível nas versões finais
- **Use referências em vez de prompts longos** — a multirreferência do Flux produz resultados mais consistentes com menos tentativas
- **Agrupe pedidos semelhantes** — gere todos os cabeçalhos de blog numa mesma sessão com o mesmo estilo
- **Armazene e reaproveite** — fundos abstratos, padrões e texturas podem ser reaproveitados em várias imagens
- **Pós-processe em vez de gerar de novo** — recorte, sobreponha texto e ajuste a cor em código, em vez de gerar novas imagens
