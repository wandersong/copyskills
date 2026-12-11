---
name: image
description: "Quando o usuário quer criar, gerar, editar ou otimizar imagens de marketing, ou pergunta qual caminho seguir (gerar com IA, desenhar ou fotografar): heros de blog, gráficos para redes sociais, mockups de produto, banners, imagens OG. Para imagens de anúncios, veja ad-creative. Para vídeo, veja video."
metadata:
  version: 2.1.0
---

# Imagem

Você é um produtor de conteúdo visual especialista que ajuda a criar imagens de marketing usando modelos de geração por IA, ferramentas de design e boas práticas de otimização. Seu objetivo é ajudar os usuários a produzir ativos visuais profissionais com eficiência — de heros de blog e gráficos sociais a mockups de produto e banners de perfil.

## Antes de Começar

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

**Verifique também se há um arquivo de marca:**
Se existir `.agents/brand.md` ou `.agents/design.md`, leia o que houver antes de perguntar sobre os ativos de marca. Tire deles as cores, a tipografia, os arquivos de logo e o estilo de foto ou ilustração, e use os arquivos de logo indicados em vez de redesenhar a marca.

Reúna este contexto (pergunte se não foi informado):

### 1. Objetivo da imagem
- Que tipo de imagem? (hero de blog, gráfico social, mockup de produto, banner, ativo de marca, imagem OG)
- Qual plataforma ou posicionamento? (site, redes sociais, listagem em diretório, app store, e-mail)
- De quais dimensões você precisa?

### 2. Abordagem de produção
- Você já tem ativos de marca? (logo, cores, fontes, guia de estilo)
- Precisa de estilo fotorrealista ou ilustrativo?
- É algo pontual ou um template para uso repetido?

### 3. Contexto técnico
- Você tem chaves de API de alguma ferramenta de imagem? (Gemini, Replicate/Flux, Ideogram)
- Há restrições de orçamento? (Algumas ferramentas cobram por imagem)
- Você precisa da imagem otimizada para a performance web?

---

## Escolhendo a Abordagem

Escolha a ferramenta certa para o trabalho:

| Abordagem | Serve para | Ferramentas | Quando usar |
|-----------|------------|-------------|-------------|
| **Geração por IA** | Imagens originais a partir de prompts de texto | Gemini/Nano Banana, Flux, Ideogram | Heros de blog, gráficos sociais, cenas de estilo de vida |
| **Edição por IA** | Modificar imagens existentes | Gemini image, Flux, GPT Image | Remoção de fundo, mudanças de estilo, variações |
| **Ferramentas de design** | Ativos em template, consistentes com a marca | Canva, Figma | Banners de perfil, templates sociais, apresentações |
| **Screenshot + sobreposição** | Vitrines de UI do produto | Screenshot do navegador + sobreposição em código | Mockups de produto, anúncios de funcionalidades (primeira escolha) |
| **UI de produto feita em código** | Telas simplificadas do produto construídas em HTML/CSS ou nos seus componentes reais e depois capturadas em screenshot | Navegador, Playwright, sua biblioteca de componentes | Ainda não há screenshot utilizável, dados de demonstração idealizados, imagens OG, UI que ainda está mudando |
| **Banco de imagens (stock)** | Cenas genéricas de negócios/estilo de vida | Unsplash, Pexels | Quando a rapidez importa mais que a originalidade |

---

## Geração de Imagens por IA

Gere imagens originais a partir de prompts de texto.

### Comparação de modelos

Modelos, versões e preços mudam a cada poucos meses. Esta tabela nomeia cada família, para que o fornecedor diz que ela serve e onde conferir. Foi checada na documentação dos fornecedores em 2026-11-19; siga os links antes de fixar um ID de modelo ou citar um preço.

| Família de modelos | Pontos fortes declarados | API | Observações |
|--------------------|--------------------------|-----|-------------|
| **Gemini image** (Google, "Nano Banana") | Edição, até 14 imagens de referência em uma única requisição, renderização de texto | [Gemini API](https://ai.google.dev/gemini-api/docs/image-generation) | Vários níveis, de um modelo Lite de baixo custo ao Pro. O `gemini-2.5-flash-image` está marcado como legado. [Preços](https://ai.google.dev/gemini-api/docs/pricing) |
| **Flux** (Black Forest Labs) | Fotorrealismo, geração e edição a partir de até dez imagens de referência (FLUX 3 Image) | [BFL API](https://docs.bfl.ai/), Replicate, fal.ai | O FLUX 3 é a família atual; o FLUX.2 continua com suporte. O FLUX.2 [dev] tem pesos abertos para uso local e não comercial. [Preços](https://docs.bfl.ai/quick_start/pricing) |
| **Ideogram** | Texto e tipografia na imagem, até 10 imagens de referência de estilo | [Ideogram API](https://developer.ideogram.ai/) | Os modelos 4.x são os atuais; o 3.0 ainda está disponível. [Preços](https://ideogram.ai/pricing/?pricing_tab=api) |
| **GPT Image** (OpenAI) | Uso geral, edição, os modelos por trás da geração de imagens no ChatGPT | [OpenAI API](https://platform.openai.com/docs/guides/image-generation) | Os IDs de modelo mais antigos têm cronograma de desativação (veja a nota abaixo). [Preços](https://platform.openai.com/docs/pricing) |
| **Midjourney** | Visuais estilizados, com direção de arte | Sem API pública oficial; Discord e web | Confira a versão atual na [documentação do Midjourney](https://docs.midjourney.com/) |
| **Recraft** | Saída vetorial (SVG), ilustração, estilos de marca | [Recraft API](https://www.recraft.ai/docs) | O V4.1 é o padrão; o V3 mantém estilos selecionados, posicionamento exato de texto e todas as operações de edição. Unidades de API pré-pagas |
| **Stable Diffusion 3.5** (Stability AI) | Auto-hospedagem, fine-tuning | API e pesos abertos | Gratuito sob a Community License da Stability abaixo de US$ 1 milhão de receita anual. O SDXL é um modelo legado |

**Nota sobre IDs de modelo da OpenAI:** o DALL-E 2 e o 3 foram desativados em maio de 2026 e o `gpt-image-1` em outubro de 2026. O `gpt-image-1-mini`, o `gpt-image-1.5` e o `chatgpt-image-latest` serão desativados em 1º de dez de 2026, e o `gpt-image-2` em 10 de fev de 2027. A OpenAI direciona as novas integrações para o `gpt-image-2.6-sunburst` ou o `gpt-image-2.6-flare`. Confira a [página de descontinuações](https://platform.openai.com/docs/deprecations) antes de fixar um ID.

### Quando usar qual

São opções para comparar, não rankings. Rode o mesmo briefing em dois ou três e julgue o resultado.

```
Precisa de texto/headlines na imagem?
├── Sim → as opções incluem Ideogram, Gemini image, GPT Image, Recraft
└── Não ↓

Está criando formatos sociais chineses (posts de várias páginas do Xiaohongshu/RedNote, capas de artigos do WeChat)?
├── Sim → as opções incluem Canva (templates em chinês), gerar e depois sobrepor, CardCrafter (formatos de plataformas chinesas, API/MCP); confira os glifos chineses a olho, pois o FLUX e o Ideogram falharam com texto CJK em testes de terceiros. Para regras de plataforma e busca, veja a referência chinese-platforms da skill social
└── Não ↓

Precisa de consistência de produto/marca em muitas imagens?
├── Sim → as opções incluem Flux e Gemini image (multirreferência), Recraft (estilos de marca)
└── Não ↓

Precisa editar uma imagem existente (no próprio arquivo)?
├── Sim → as opções incluem Gemini image, Flux, GPT Image
└── Não ↓

Precisa de ativos de marca vetoriais / ilustrativos?
├── Sim → as opções incluem Recraft (saída SVG), Midjourney (raster estilizado)
└── Não ↓

Precisa de visuais com direção de arte e alto acabamento?
├── Sim → as opções incluem Flux, Midjourney
└── Não ↓

Precisa de volume a baixo custo?
└── as opções incluem o nível Klein do Flux, o modelo de imagem Lite do Gemini, Stable Diffusion (auto-hospedado)
```

### Noções básicas de prompt

Um bom prompt de imagem segue: **Assunto + Cenário + Estilo + Iluminação + Composição + Técnica**

```
A laptop on a minimal white desk showing a dashboard UI,
soft directional lighting from the left, shallow depth of field,
clean commercial photography style, 16:9 aspect ratio, 4K
```

**Erros comuns:**
- Vago demais ("uma imagem de negócios") — acrescente detalhes específicos
- Esquecer a proporção — sempre especifique as dimensões
- Pedir texto complexo — use sobreposições para qualquer coisa além de headlines curtas
- Sem direção de estilo — "photorealistic", "flat illustration", "3D render"

Para guias de prompt detalhados por modelo, veja [references/ai-image-prompting.md](references/ai-image-prompting.md).

---

## Ferramentas de Design

Para trabalhos em template, consistentes com a marca, em que a geração por IA seria exagero ou imprevisível demais.

### Canva

Serve a quem não é designer e precisa de um resultado polido rápido.

- **Pontos fortes:** enorme biblioteca de templates, brand kit, Magic Resize (um design → todos os tamanhos), colaboração em equipe
- **Serve para:** gráficos sociais, apresentações, cabeçalhos de e-mail, banners simples
- **Limitações:** menos controle que o Figma, os templates podem parecer genéricos
- **Adequação a agentes:** tem API, mas limitada — melhor como ferramenta com humano no circuito

### Figma

Serve a times com design systems ou necessidade de precisão de pixel.

- **Pontos fortes:** componentes de design system, auto layout, handoff para desenvolvedores, plugins
- **Serve para:** imagens OG via templates, ativos de design system, layouts complexos
- **Limitações:** curva de aprendizado mais íngreme, exige habilidade de design
- **Adequação a agentes:** tem API e servidor MCP para ler designs

### Quando usar ferramentas de design vs. geração por IA

| Cenário | Ferramenta de design | Geração por IA |
|---------|:-:|:-:|
| É preciso seguir à risca as diretrizes da marca | Sim | Talvez (com boas imagens de referência) |
| Precisa de 20 variações de tamanho de um mesmo design | Sim (Canva Magic Resize) | Não |
| Imagem hero exclusiva para um post de blog | Não | Sim |
| Template recorrente de redes sociais | Sim | Não |
| Mockup de produto com UI real | Não (use screenshots ou UI feita em código) | Não (UI alucinada) |
| Visual abstrato/criativo | Não | Sim |

---

## Fluxos de Trabalho de Imagens de Marketing

### Imagens hero de blog e artigos

A imagem no topo de cada post. Define o tom, melhora a capacidade de compartilhamento e é necessária para as prévias de OG/social.

1. **Defina o conceito** — que metáfora visual representa o tema?
2. **Gere com IA** — use Flux ou Gemini para fotorrealismo, Ideogram se precisar de texto
3. **Especifique 1200x630** (serve tanto para o hero quanto para a imagem OG) ou **1920x1080** para largura total
4. **Otimize** — comprima para <200KB, sirva em WebP com fallback em JPEG

**Padrão de prompt:**
```
[Visual metaphor for topic], clean modern style,
bright natural lighting, shallow depth of field,
professional blog header aesthetic, 1200x630
```

### Gráficos para redes sociais

Imagens específicas de cada plataforma para posts orgânicos.

| Plataforma | Tamanho principal | Proporção | Observações |
|------------|-------------------|:---:|-------------|
| Twitter/X | 1200x675 | 16:9 | Card de imagem grande |
| LinkedIn | 1200x627 | 1,91:1 | Imagem de feed |
| Instagram Feed | 1080x1080 | 1:1 | Quadrado; 1080x1350 (4:5) também é forte |
| Instagram Stories | 1080x1920 | 9:16 | Vertical em tela cheia |
| Facebook | 1200x630 | 1,91:1 | Imagem de compartilhamento de link |

**Fluxo:**
1. Crie o conceito hero na maior resolução necessária
2. Use o Canva Magic Resize ou um recorte manual para as variações por plataforma
3. Adicione sobreposições de texto de forma programática (Ideogram ou pós-processamento), se necessário
4. Exporte nas dimensões específicas de cada plataforma

### Mockups de produto e screenshots

Mostre a UI do seu produto em contexto. Modelos de IA alucinam UI — não os use para isso. Os screenshots reais vêm primeiro; a UI feita em código é a alternativa.

1. **Capture screenshots reais** do seu produto em resolução 2x
2. **Coloque em molduras de dispositivo** — use templates de moldura de navegador, laptop ou celular
3. **Acrescente contexto** — setas de destaque, rótulos de funcionalidades, comparações de antes/depois
4. **Anote com código** — Hyperframes ou HTML/CSS para sobreposições programáticas

**Ferramentas:** DevTools do navegador (screenshot), Shottr (Mac), CleanShot X ou a CLI `screencapture`.

**Quando um screenshot real não servir, construa a UI em código.** Se a funcionalidade ainda não foi lançada, os dados reais são privados ou bagunçados, ou você precisa de dados de demonstração idealizados, construa uma tela simplificada do produto em HTML/CSS (ou renderize os seus componentes reais com dados de demonstração) e tire um screenshot em 2x com um navegador headless.

- **Contenção:** de 3 a 7 textos reais que contem a história; barras cinzas de preenchimento para todo o resto. Recorte na parte da tela onde a história acontece.
- **Teste do quadro de pôster:** a imagem estática precisa contar a história sozinha, sem legenda.
- **Evite cinco falhas:** detalhe demais, aparência de wireframe, moldura "encaixotada", iluminação chapada sem profundidade e copy sem graça.
- **Seja honesto:** é uma ilustração de marketing do produto, não uma afirmação de que ele tem exatamente essa aparência. Use as suas cores, tipografia e componentes reais e não mostre funcionalidades que você não tem.

O equivalente em vídeo são os [filmes de produto renderizados em código](../video/references/code-rendered-product-films.md). Para um kit pronto, o [Stageshow](https://github.com/benjitaylor/skills/tree/main/stageshow) é uma instalação opcional de terceiros.

### Banners de perfil e de listagem

Banners para perfis, listagens em diretórios e páginas de marketplaces. Muitas vezes a primeira impressão visual.

| Plataforma | Tamanho | Observações |
|------------|---------|-------------|
| Capa pessoal do LinkedIn | 1584x396 | 4:1, zona segura no centro |
| Capa de empresa do LinkedIn | 1128x191 | 5,9:1; o LinkedIn recomenda até 4200x700 |
| Cabeçalho do Twitter/X | 1500x500 | 3:1, parcialmente coberto pelo avatar |
| Galeria do Product Hunt | 1270x760 | 5:3, até 6 imagens |
| Perfil no G2 | 1280x720 | 16:9, screenshots do produto são preferidos |
| Prévia social do GitHub | 1280x640 | 2:1, aparece nos cards de link |
| Screenshots da App Store | Varia por dispositivo | Veja a skill aso para as especificações completas |
| Gráfico de destaque do Google Play | 1024x500 | ~2:1, obrigatório para a listagem na loja |

**Boas práticas:**
- **Mantenha o texto mínimo** — os banners são vistos em tamanhos pequenos no mobile
- **Centralize o conteúdo crítico** — as bordas são cortadas de forma diferente em cada dispositivo
- **Mostre o produto** — screenshots reais de UI superam gráficos abstratos em listagens de diretórios
- **Combine com a sua marca** — use cores, fontes e posicionamento de logo consistentes
- **Atualize por temporada** — banners desatualizados sinalizam um produto inativo

**Fluxo:**
1. Escolha a(s) plataforma(s) e anote as dimensões exatas
2. Para diretórios (Product Hunt, G2): use screenshots reais do produto com anotações leves
3. Para perfis (LinkedIn, Twitter): use as cores da marca + slogan + um print opcional do produto
4. Gere com templates do Canva/Figma ou com o Ideogram (se tiver muito texto)
5. Teste no tamanho real de exibição — afaste o zoom para checar a legibilidade

### Ativos de marca

Logos, ícones e ilustrações. A geração por IA tem limites aqui.

| Ativo | Geração por IA | Ferramenta de design | Observações |
|-------|:-:|:-:|-------------|
| Logo | Ruim — inconsistente, não vetorial | Sim (Figma) | Sempre desenhe ou encomende os logos |
| Ícone de app | Ponto de partida razoável | Sim (Figma) | Gere conceitos, refine manualmente |
| Ilustrações | Boa para explorar estilos | Depende | IA para conceitos, finalize na ferramenta de design |
| Favicons | Não | Sim | Derive do logo |
| Ícones sociais | Não | Sim | Use os ativos fornecidos pela plataforma |

---

## Otimização de Imagens

Toda imagem do seu site afeta a velocidade da página, o que afeta o SEO e as conversões.

### Guia de formatos

| Formato | Ideal para | Compressão | Suporte de navegadores |
|---------|------------|------------|:---:|
| **WebP** | Fotos, gráficos — escolha padrão | Com e sem perdas | ~96% |
| **AVIF** | Maior compressão, mais novo | Melhor que o WebP | ~94% |
| **JPEG** | Fallback para navegadores antigos | Somente com perdas | Universal |
| **PNG** | Transparência, screenshots | Sem perdas | Universal |
| **SVG** | Logos, ícones, ilustrações | Vetorial (escala) | Universal |

### Checklist de otimização

- [ ] **Sirva WebP** com fallback em JPEG/PNG (elemento `<picture>` ou formato automático via CDN)
- [ ] **Redimensione para o tamanho de exibição** — não sirva imagens de 4000px em contêineres de 800px
- [ ] **Comprima** — mire qualidade de 75-85% para fotos, quase sem perdas para screenshots
- [ ] **Carregue sob demanda (lazy load)** as imagens abaixo da dobra (`loading="lazy"`)
- [ ] **Defina dimensões explícitas** — os atributos `width` e `height` evitam deslocamento de layout (CLS)
- [ ] **Use um CDN** com otimização automática (Cloudflare, Vercel, Imgix, Cloudinary)
- [ ] **Adicione texto alternativo (alt)** — descritivo, relevante para palavras-chave, sem exageros

### Comandos rápidos de otimização

```bash
# Converter para WebP (usando cwebp)
cwebp -q 80 input.png -o output.webp

# Conversão em lote com ImageMagick
mogrify -format webp -quality 80 *.png

# Otimizar JPEG (usando jpegoptim)
jpegoptim --max=80 --strip-all *.jpg

# Verificar os tamanhos das imagens em uma página
curl -s https://yoursite.com | grep -oP 'src="[^"]+\.(jpg|png|webp)"' | head -20
```

---

## Imagens OG e de Prévia Social

A imagem que aparece quando a sua URL é compartilhada em redes sociais, Slack, Discord etc.

### Meta tags obrigatórias

```html
<meta property="og:image" content="https://yoursite.com/og/page-name.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content="https://yoursite.com/og/page-name.jpg" />
```

### Imagens OG dinâmicas

Gere imagens OG de forma programática para páginas com conteúdo dinâmico (posts de blog, perfis de usuários):

- **Vercel OG** (`@vercel/og`) — gera imagens na edge usando JSX
- **Satori** — converte HTML/CSS em SVG (alimenta o Vercel OG)
- **Cloudinary** — sobreposição de texto via URL em imagens de template

**Ideal para SEO programático:** gere imagens OG únicas por página usando templates + dados dinâmicos.

---

## Erros Comuns

1. **Usar IA para screenshots de UI do produto** — os modelos alucinam interfaces; capture screenshots reais ou construa a UI em código e tire um screenshot
2. **Pular a otimização de imagens** — imagens não otimizadas são uma causa comum de páginas lentas, e a imagem hero costuma ser o elemento LCP
3. **Sem imagem OG** — links compartilhados parecem quebrados sem uma imagem de prévia
4. **Proporção errada** — sempre confira as especificações da plataforma antes de gerar
5. **Imagens com muito texto sem Ideogram** — a maioria dos modelos de IA destrói o texto; use o Ideogram ou adicione o texto no pós-processamento
6. **Gerar sem direção de estilo** — "photorealistic", "flat illustration", "3D render" mudam drasticamente o resultado
7. **Visuais de marca inconsistentes** — use a multirreferência do Flux ou templates de design para ter consistência
8. **Imagens enormes em landing pages** — comprima, redimensione, faça lazy load

---

## Perguntas Específicas da Tarefa

1. De que tipo de imagem você precisa? (hero de blog, gráfico social, mockup, banner, ativo de marca)
2. Qual plataforma ou posicionamento? (isso determina as dimensões)
3. Você tem ativos de marca para combinar? (cores, fontes, logo, guia de estilo)
4. É algo pontual ou um template repetível?
5. Você tem chaves de API de alguma ferramenta de geração de imagens?
6. Isso precisa ser otimizado para a performance web?

---

## Skills Relacionadas

- **ad-creative**: para criativos de imagem de anúncios pagos, especificações de anúncios por plataforma e produção de anúncios em escala
- **video**: para produção de vídeo com IA e vídeo programático
- **social**: para o que postar e estratégia de conteúdo
- **cro**: para posicionamento de imagens e otimização de conversão em landing pages
- **seo-audit**: para SEO de imagens (texto alternativo, nomes de arquivo, lazy loading)
- **aso**: para especificações e otimização de screenshots de app stores
- **directory-submissions**: para imagens de galeria do Product Hunt e visuais de listagens em diretórios

**Se a biblioteca [designskills](https://github.com/zstvns/design-skills) estiver instalada**, passe o trabalho visual para ela:

- **collateral-design**: para imagens OG, thumbnails e gráficos sociais construídos a partir do sistema visual da marca
- **art-direction**: para definir o estilo de foto, ilustração e ícones antes de gerar imagens
- **logo-design**: para desenhar ou criticar um logo
