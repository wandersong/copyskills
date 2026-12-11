# Ferramentas de IA Generativa para Criativos de Anúncio

Referência para usar geradores de imagem, geradores de vídeo e ferramentas de vídeo por código para produzir visuais de anúncio em escala.

---

## Quando Usar Ferramentas Generativas

| Necessidade | Categoria de Ferramenta | Melhor Opção |
|-------------|-------------------------|--------------|
| Imagens de anúncios estáticos (banners, social) | Geração de imagem | GPT Image, Gemini image, Flux, Ideogram |
| Imagens de anúncio com texto sobreposto | Geração de imagem (com suporte a texto) | Ideogram, Gemini image, Recraft |
| Anúncios curtos em vídeo (6-30 s) | Geração de vídeo | Veo, Kling, Runway, Seedance |
| Anúncios em vídeo com locução | Geração de vídeo + voz | Veo (nativo), ou Runway + ElevenLabs |
| Faixas de locução para anúncios | Geração de voz | ElevenLabs, OpenAI TTS, Cartesia |
| Versões de anúncio em vários idiomas | Geração de voz | ElevenLabs, Cartesia |
| Clonagem da voz da marca | Geração de voz | ElevenLabs, Resemble AI |
| Mockups e variações de produto | Geração de imagem + referências | Flux (referência de várias imagens) |
| Anúncios em vídeo com template em escala | Vídeo por código | Remotion, Hyperframes |
| Vídeo personalizado (nome, dados) | Vídeo por código | Remotion, Hyperframes |
| Variações consistentes com a marca | Geração de imagem + referências de estilo | Flux, Ideogram, Gemini image |

---

## Geração de Imagem

Os modelos, versões e preços aqui foram conferidos na documentação dos fornecedores em 19/11/2026. Eles mudam a cada poucos meses, então siga os links antes de fixar um ID de modelo ou citar um preço.

### Gemini Image ("Nano Banana", Google)

Modelos de geração de imagem do Google, disponíveis pela Gemini API.

**Serve para:** imagens de anúncio, visuais de produto, imagens com texto curto, edições de imagens existentes
**API:** Gemini API (Google AI Studio, Vertex AI)
**Preço:** por imagem, conforme o nível do modelo e a resolução. Veja os [preços](https://ai.google.dev/gemini-api/docs/pricing)

**O que a documentação descreve:**
- Renderização de texto em imagens (logos, headlines)
- Edição de imagem: modificar uma imagem existente com um prompt
- Até 14 imagens de referência em uma única requisição
- Vários níveis, de um modelo Lite de baixo custo até o Pro

**Casos de uso em criativos de anúncio:**
- Gerar imagens de anúncio para redes sociais a partir de descrições em texto
- Criar variações de mockups de produto
- Editar imagens de anúncio existentes (trocar fundos, mudar cores)
- Gerar imagens com o texto da headline já embutido

**Como chamar:** a documentação do Google agora mostra a Interactions API (`POST /v1beta/interactions`) para geração de imagem e marca o `gemini-2.5-flash-image` como modelo legado. Copie a requisição e o ID de modelo atuais da documentação, e não de um exemplo fixado aqui.

**Documentação:** [Gemini Image Generation](https://ai.google.dev/gemini-api/docs/image-generation)

---

### Flux (Black Forest Labs)

Modelos de imagem com acesso por API pela própria API da BFL, pelo Replicate e pelo fal.ai.

**Serve para:** imagens fotorrealistas, variações consistentes com a marca, geração com várias referências
**API:** BFL API, Replicate, fal.ai
**Preço:** o FLUX 3 Image é cobrado por imagem, conforme a resolução; o FLUX.2, por megapixel. Veja os [preços](https://docs.bfl.ai/quick_start/pricing)

**Linha de modelos:**
| Modelo | O que é |
|--------|---------|
| FLUX 3 Image | A família atual; aceita até dez imagens de referência |
| FLUX 3 Image Klein | O nível de menor custo da família atual |
| FLUX.2 [pro], [max], [flex], [klein] | A família anterior, ainda com suporte |
| FLUX.2 [dev] | Pesos abertos para uso local e não comercial; sem API hospedada |

**O que a documentação descreve:**
- Referência de várias imagens para manter a identidade consistente entre anúncios
- Consistência de produto: o mesmo produto em contextos diferentes
- Transferência de estilo a partir de imagens de referência

**Casos de uso em criativos de anúncio:**
- Gerar mais de 50 variações de anúncio com identidade de produto/pessoa consistente
- Criar imagens do produto em contexto (seu SaaS em diferentes dispositivos)
- Combinar o estilo com ativos de marca existentes usando imagens de referência
- Variações de imagem para testes A/B rápidos

**Documentação:** [BFL API](https://docs.bfl.ai/), [Replicate Flux](https://replicate.com/black-forest-labs)

---

### Ideogram

Modelos de imagem focados em tipografia e renderização de texto dentro das imagens.

**Serve para:** banners de anúncio com texto, gráficos de marca, imagens de anúncio social com headlines
**API:** Ideogram API, Runware
**Preço:** por imagem, conforme o modelo e o nível de qualidade. Veja os [preços](https://ideogram.ai/pricing/?pricing_tab=api)

**O que a documentação descreve:**
- Texto e tipografia na imagem como foco declarado
- Referências de estilo (até 10 imagens pela API), presets de estilo e paletas de cores
- Magic Prompt, que reescreve o prompt automaticamente, a menos que seja desligado
- Os modelos 4.x são os atuais; o 3.0 ainda está disponível

**Casos de uso em criativos de anúncio:**
- Gerar banners de anúncio com o texto da headline direto na imagem
- Criar gráficos para redes sociais com sobreposições de texto da marca
- Produzir várias variações de design com tipografia consistente
- Gerar materiais promocionais sem precisar de um designer a cada iteração

**Documentação:** [Ideogram API](https://developer.ideogram.ai/), [Ideogram](https://ideogram.ai/)

---

### Outras Ferramentas de Imagem

| Ferramenta | Serve para | Status da API | Observações |
|------------|------------|---------------|-------------|
| **GPT Image** (OpenAI) | Geração e edição de imagem em geral | API oficial | O DALL-E 2 e o 3 foram desativados em maio de 2026. Pegue o ID de modelo atual na [documentação da OpenAI](https://platform.openai.com/docs/guides/image-generation) |
| **Recraft** | Saída vetorial (SVG) e ilustração | API oficial | O V4.1 é o modelo padrão |
| **Midjourney** | Imagens estilizadas, com direção de arte | Sem API pública oficial | Discord e web; existem APIs não oficiais, mas com risco de banimento |
| **Stable Diffusion** | Hospedagem própria, personalizável | Pesos abertos | Serve a times com infraestrutura de GPU |

---

## Geração de Vídeo

Os modelos, limites e preços aqui foram conferidos em 19/11/2026. Eles mudam a cada poucos meses, então siga os links antes de planejar em torno da duração de um clipe ou de citar um preço. Quando a documentação do próprio fornecedor não carregou, a linha informa de qual listagem o dado veio.

### Google Veo

Modelos de geração de vídeo do Google.

**Serve para:** clipes curtos de vídeo com som gerado, em vertical ou horizontal
**API:** Google Cloud (Vertex AI). Terceiros como a API da Runway também o hospedam
**Preço:** por segundo, conforme o modelo. Veja os [preços do Google Cloud](https://cloud.google.com/vertex-ai/generative-ai/pricing)

**O que a documentação descreve:**
- O Veo 3.1 e o Veo 3.1 Fast estão em disponibilidade geral no Google Cloud (`veo-3.1-generate-001`, `veo-3.1-fast-generate-001`)
- Clipes de 4, 6 ou 8 segundos, então anúncios mais longos são montados a partir de vários clipes
- 9:16 e 16:9; 720p e 1080p, mais 4K no modelo padrão
- Geração de som, texto para vídeo, imagem para vídeo, primeiro e último quadro, extensão e imagens de referência
- Os modelos de prévia do Veo 3.1 na Gemini API foram desativados em 22/10/2026. A documentação da Gemini API do Google agora aponta para o Gemini Omni Flash, que gera clipes de 3 a 15 segundos com áudio

**Casos de uso em criativos de anúncio:**
- Gerar clipes curtos e montar anúncios de 15 a 30 segundos com eles
- Criar anúncios em vídeo vertical para TikTok, Reels, Shorts
- Produzir clipes de produto com som gerado
- Gerar várias variações do mesmo prompt em estilos diferentes

**Documentação:** [Veo on Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/video/overview), [Gemini API video](https://ai.google.dev/gemini-api/docs/video)

---

### Kling (Kuaishou)

Geração de vídeo com áudio e entradas de referência.

**Serve para:** clipes únicos mais longos, imagem para vídeo, clipes com som
**API:** plataforma de desenvolvedores da Kling. Terceiros como Runway e fal.ai também o hospedam
**Preço:** por segundo, conforme o modelo e a resolução. Confira no provedor pelo qual você o chama

**O que foi possível conferir** (pela listagem de modelos da Runway; a documentação de desenvolvedores da própria Kling não carregou):
- O Kling 4.0 gera clipes de 3 a 30 segundos em 720p ou 1080p, com áudio incluído
- O Kling 3.0 gera clipes de 3 a 15 segundos, até 4K
- Texto, quadros e referências de imagem ou vídeo como entradas

**Casos de uso em criativos de anúncio:**
- Clipes de produto em plano único mais longos
- Vídeos de marca com áudio sincronizado
- Animar imagens de produto em anúncios de vídeo

**Documentação:** [Kling AI Developer](https://kling.ai/dev/model/video)

---

### Runway

Geração e edição de vídeo, com uma API que também hospeda modelos de outros laboratórios.

**Serve para:** texto e imagem para vídeo, edição de filmagens existentes, comparar vários modelos por uma única API
**API:** Runway API
**Preço:** créditos a US$ 0,01 cada, cobrados por segundo conforme o modelo. Veja os [preços da API](https://docs.dev.runwayml.com/guides/pricing/)

**O que a documentação descreve:**
- Gen-4.5 para texto e imagem para vídeo, Gen-4 Turbo para imagem para vídeo e Aleph para edição de vídeo para vídeo
- Modelos de outros laboratórios pela mesma API, incluindo Veo, Kling e Seedance
- Duração, resolução e recursos de controle variam conforme o modelo; confira a página do modelo antes de planejar uma cena

**Casos de uso em criativos de anúncio:**
- Gerar anúncios em vídeo a partir de um quadro de referência
- Reestilizar ou editar filmagens existentes para combinar com a estética da marca
- Rodar o mesmo briefing em vários modelos com uma única chave

**Documentação:** [Runway API](https://docs.dev.runwayml.com/)

---

### Seedance (ByteDance)

Modelos de vídeo da ByteDance, que geram áudio e vídeo juntos e aceitam vários tipos de referência.

**Serve para:** clipes com som gerado em uma única passada, geração guiada por referências de imagem, vídeo e áudio
**API:** BytePlus ModelArk (oficial). Terceiros como Runway, Replicate e fal.ai também o hospedam
**Preço:** por segundo, conforme o modelo e a resolução. Confira no provedor pelo qual você o chama

**O que foi possível conferir:**
- A ByteDance descreve o Seedance 2.0 como geração conjunta de áudio e vídeo que aceita entradas e referências de texto, imagem, áudio e vídeo
- O Seedance 2.5 aparece ao lado do 2.0 na BytePlus. A listagem da Runway informa até 30 segundos por clipe e resoluções de até 4K
- Existem níveis Fast e Mini, de menor custo, para o 2.0

**Casos de uso em criativos de anúncio:**
- Anúncios em vídeo com locução e efeitos sonoros sincronizados em uma única passada
- Geração com várias referências (imagens de produto, ativos de marca, referências de estilo)
- Iteração rápida em conceitos de anúncio em vídeo com os níveis de menor custo

**Documentação:** [Seedance](https://seed.bytedance.com/en/seedance2_0)

---

### Higgsfield

Um app de criação de vídeo construído em torno do controle de movimento de câmera.

**Serve para:** anúncios em vídeo para redes sociais em que o movimento de câmera é a ideia
**Plataforma:** [higgsfield.ai](https://higgsfield.ai/), web e mobile. Nenhuma API pública é informada; o site lista um conector MCP para o Claude

**O que o site descreve:**
- Movimentos de câmera escolhidos como tags (estático, câmera na mão, zoom, pan)
- Uma sala de edição que muda o ângulo, a luz e a câmera de um vídeo existente
- Cinema Studio: até um minuto por geração, em 4K
- Modelos de outros laboratórios disponíveis dentro do app

**Casos de uso em criativos de anúncio:**
- Anúncios em vídeo para redes sociais com um movimento de câmera deliberado
- Animar imagens de produto em vídeo dinâmico
- Várias variações de uma mesma cena com estilos de câmera diferentes

---

### Comparação de Ferramentas de Vídeo

| Ferramenta | Duração do clipe | Áudio | API | Serve para |
|------------|------------------|-------|-----|------------|
| **Veo 3.1** | 4, 6 ou 8 s | Gerado | Google Cloud; terceiros | Clipes curtos com som, vertical ou horizontal |
| **Kling 4.0** | 3-30 s (listagem da Runway) | Incluído | Kling; terceiros | Clipes únicos mais longos |
| **Runway Gen-4.5** | Veja a documentação | Veja a documentação | Oficial | Geração a partir de quadro de referência, edição de vídeo para vídeo |
| **Seedance 2.5** | Até 30 s (listagem da Runway) | Gerado junto com o vídeo | BytePlus; terceiros | Geração com várias referências |
| **Higgsfield** | Até 1 min (Cinema Studio) | Veja o site | Nenhuma informada | Controle de movimento de câmera |

---

## Geração de Voz e Áudio

Para sobrepor locuções realistas a anúncios em vídeo, acrescentar narração a demos de produto ou gerar áudio para vídeos renderizados por código. Essas ferramentas transformam roteiros de anúncio em faixas de voz com som natural.

### Quando Usar Ferramentas de Voz

Muitos geradores de vídeo (Veo, Kling, Seedance) hoje incluem áudio nativo. Use ferramentas de voz independentes quando precisar de:

- **Locução em vídeo mudo**: adicionar uma faixa de voz a clipes mudos gerados por IA ou a templates renderizados por código
- **Consistência de voz da marca**: clonar uma voz específica para todos os anúncios
- **Versões em vários idiomas**: o mesmo roteiro de anúncio em mais de 20 idiomas
- **Iteração de roteiro**: regravar a locução sem refilmar o vídeo
- **Controle preciso**: tempo, emoção e ritmo exatos

---

### ElevenLabs

Plataforma de geração e clonagem de voz.

**Serve para:** locuções, clonagem da voz da marca, versões multilíngues
**API:** API REST com suporte a streaming
**Preço:** planos com créditos mensais; texto para fala custa cerca de 1 crédito por caractere. Veja os [preços](https://elevenlabs.io/pricing)

**O que a documentação descreve:**
- Mais de 90 idiomas nos modelos v4; 29 no Multilingual v2
- Clonagem de voz a partir de um clipe curto (instantânea) ou de gravações mais longas (profissional)
- Streaming para geração em tempo real
- Uma biblioteca de vozes prontas

**Casos de uso em criativos de anúncio:**
- Gerar faixas de locução para anúncios em vídeo
- Clonar a voz do porta-voz da sua marca para todas as variações de anúncio
- Produzir o mesmo anúncio em mais de 10 idiomas a partir de um único roteiro
- Testar A/B diferentes estilos de voz (autoritária vs. amigável vs. urgente)

**Exemplo de API:**
```bash
curl -X POST "https://api.elevenlabs.io/v1/text-to-speech/{voice_id}" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Chega de perder horas com relatórios manuais. Teste o DataFlow grátis por 14 dias.",
    "model_id": "eleven_multilingual_v2",
    "voice_settings": {"stability": 0.5, "similarity_boost": 0.75}
  }' --output voiceover.mp3
```

O `eleven_multilingual_v2` é o modelo padrão da API. A [página de modelos](https://elevenlabs.io/docs/models) do fornecedor lista o `eleven_v4`, mais novo, para qualidade, e o `eleven_v4_turbo` para baixa latência.

**Documentação:** [ElevenLabs API](https://elevenlabs.io/docs/api-reference/text-to-speech/convert)

---

### OpenAI TTS

Texto para fala na API da OpenAI.

**Serve para:** locuções rápidas e rascunhos quando você já usa a API da OpenAI
**API:** API da OpenAI (mesmo SDK dos modelos GPT)
**Preço:** veja os [preços da OpenAI](https://platform.openai.com/docs/pricing)

**O que a documentação descreve:**
- Vozes integradas (o guia lista 13)
- Vozes personalizadas criadas a partir de uma gravação de consentimento do locutor e de uma amostra correspondente
- Streaming em tempo real
- **Uma data de desativação:** `tts-1`, `tts-1-hd` e `gpt-4o-mini-tts` serão desativados em 06/01/2027. Confira no guia qual é o substituto antes de construir em cima deles

**Casos de uso em criativos de anúncio:**
- Locução rápida para versões de rascunho e de teste dos anúncios
- Narração em alto volume
- Prototipar o áudio do anúncio antes de investir em uma voz clonada

**Documentação:** [OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech)

---

### Cartesia Sonic

Geração de voz construída para aplicações em tempo real.

**Serve para:** voz em tempo real e interativa, streaming
**API:** REST + streaming por WebSocket
**Preço:** um plano gratuito e planos pagos, cobrados em créditos a cerca de 1 por caractere. Veja os [preços](https://cartesia.ai/pricing)

**O que a documentação descreve:**
- `sonic-3.6` é o modelo atual
- 44 idiomas
- Clonagem de voz instantânea e profissional
- Ritmo e entonação que acompanham o contexto emocional do texto, sem tags de marcação
- API de streaming para geração em tempo real

**Casos de uso em criativos de anúncio:**
- Prévia do anúncio em tempo real durante a iteração criativa
- Vídeos de demonstração interativos com narração dinâmica
- Locuções em uma voz de marca clonada

**Documentação:** [Cartesia Sonic](https://docs.cartesia.ai/build-with-cartesia/tts-models/latest)

---

### Voicebox (Código Aberto)

Um estúdio gratuito de síntese de voz que roda na sua própria máquina, com vários motores de TTS abertos por trás.

**Serve para:** clonagem de voz sem custo por caractere, material privado ou de pré-lançamento que não deve sair da máquina
**API:** API REST local em `http://127.0.0.1:17493`
**Preço:** gratuito (licença MIT). Roda inteiramente na sua máquina.
**Stack:** Tauri (Rust) + React + FastAPI (Python)

**O que o projeto descreve:**
- Oito motores de TTS, incluindo Qwen3-TTS, Chatterbox e Kokoro
- 23 idiomas entre os motores; alguns motores só funcionam em inglês
- Clonagem de voz a partir de amostras curtas de áudio
- Editor de timeline com várias faixas para compor conversas
- Aceleração por GPU em Apple Silicon, NVIDIA e AMD
- Sem dependência de nuvem: todo o processamento no próprio dispositivo

**Casos de uso em criativos de anúncio:**
- Clonagem de voz de um porta-voz da marca em todas as variações de anúncio
- Gerar locuções em lote sem custo por caractere
- Geração privada e local quando o conteúdo do anúncio é sensível ou de pré-lançamento
- Prototipar variações de voz antes de se comprometer com um serviço pago

**Exemplo de API:**
```bash
curl -X POST http://127.0.0.1:17493/generate \
  -H "Content-Type: application/json" \
  -d '{"text": "Chega de perder horas com relatórios manuais.", "profile_id": "abc123", "language": "pt"}'
```

**Instalação:** apps de desktop para macOS e Windows em [voicebox.sh](https://voicebox.sh); builds para Linux a partir do código-fonte:
```bash
git clone https://github.com/jamiepine/voicebox.git
cd voicebox && make setup && make dev
```

**Documentação:** [GitHub](https://github.com/jamiepine/voicebox)

---

### Outras Ferramentas de Voz

| Ferramenta | Serve para | O que o fornecedor declara | Site |
|------------|------------|----------------------------|------|
| **Resemble AI** | Trabalho de voz corporativo que precisa ficar internamente | Implantação on-premise, em contêineres | [resemble.ai](https://www.resemble.ai/) |
| **WellSaid Labs** | Vozes licenciadas para uso comercial | Vozes gravadas por dubladores que consentiram e foram remunerados; mais de 55 idiomas e sotaques | [wellsaid.io](https://www.wellsaid.io/) |
| **Fish Audio** | Clonagem de voz com controle de emoção | Clonagem a partir de uma amostra curta, tags de emoção, mais de 30 idiomas | [fish.audio](https://fish.audio/) |
| **Murf AI** | Times não técnicos | Estúdio no navegador, mais de 200 vozes, mais de 35 idiomas | [murf.ai](https://murf.ai/) |
| **Google Cloud TTS** | Times que já usam o Google Cloud | Parte do Google Cloud; confira a lista de vozes | [Google TTS](https://cloud.google.com/text-to-speech) |
| **Amazon Polly** | Times na AWS | Controle por SSML; mais de 100 vozes em mais de 40 idiomas e variantes | [Amazon Polly](https://aws.amazon.com/polly/) |

---

### Comparação de Ferramentas de Voz

Fatos declarados pelos fornecedores, conferidos em 19/11/2026. Qualidade é questão de ouvido: teste um roteiro curto em duas ou três.

| Ferramenta | Clonagem de voz | Idiomas | Onde roda |
|------------|-----------------|---------|-----------|
| **ElevenLabs** | Instantânea e profissional | Mais de 90 nos modelos v4 | API na nuvem |
| **OpenAI TTS** | Vozes personalizadas a partir de uma gravação de consentimento | Veja o guia | API na nuvem |
| **Cartesia Sonic** | Instantânea e profissional | 44 | API na nuvem |
| **Fish Audio** | A partir de uma amostra curta | Mais de 30 | API na nuvem |
| **WellSaid** | Vozes licenciadas de dubladores | Mais de 55 idiomas e sotaques | API na nuvem |
| **Voicebox** | Sim, local | 23 entre os motores | Sua máquina (código aberto) |

### Opções de Ferramentas de Voz por Necessidade

São opções para avaliar, não rankings. Teste um roteiro curto em duas ou três ferramentas e julgue de ouvido; confira os preços e as listas de idiomas atuais de cada fornecedor.

```
Precisa de locução para anúncios?
├── Clonar uma voz de marca específica → opções incluem ElevenLabs, Cartesia, Fish Audio, Resemble AI (on-premise)
├── Multilíngue (o mesmo anúncio, vários idiomas) → opções incluem ElevenLabs, Cartesia, WellSaid Labs
├── Gratuito / código aberto / local → opções incluem Voicebox
├── Já usa a API da OpenAI → opções incluem OpenAI TTS (confira a data de desativação do modelo)
├── Licenciamento de voz com remuneração de dubladores → opções incluem WellSaid Labs
└── Tempo real / interativo → opções incluem Cartesia Sonic
```

### Fluxo: Voz + Vídeo

```
1. Escreva o roteiro do anúncio (use a skill ad-creative para a copy)
2. Gere a locução com ElevenLabs/OpenAI TTS
3. Gere ou renderize o vídeo:
   a. Vídeo mudo (gerado por IA ou renderizado por código) → sobreponha a faixa de voz
   b. Ou use Veo/Seedance com áudio nativo (dispensa a locução separada)
4. Combine com ffmpeg se estiver sobrepondo separadamente:
   ffmpeg -i video.mp4 -i voiceover.mp3 -c:v copy -c:a aac output.mp4
5. Gere variações (roteiros, vozes ou idiomas diferentes)
```

---

## Vídeo por Código

Para anúncios em vídeo com template e orientados a dados, renderize o vídeo a partir de código em vez de prompts. Ao contrário dos geradores de vídeo por IA, que produzem um vídeo único a cada vez, os frameworks de vídeo por código renderizam vídeos determinísticos e fiéis à marca a partir de templates e dados. Duas opções comuns são o **Remotion** (componentes React) e o **Hyperframes** (arquivos HTML). Para saber como diferem e como escolher, veja a skill `video`; para licenciamento e recursos atuais, confira a documentação de cada projeto ([remotion.dev](https://www.remotion.dev/docs), [hyperframes.heygen.com](https://hyperframes.heygen.com/introduction)).

**Serve para:** variações de anúncio com template, vídeo personalizado, produção consistente com a marca

### Por Que Vídeo por Código para Anúncios

| Geradores de vídeo por IA | Vídeo por código |
|---------------------------|------------------|
| Resultado único a cada vez | Determinístico, perfeito no pixel |
| Baseado em prompt, menos controle | Controle total em código sobre cada quadro |
| Difícil acertar a marca com exatidão | Cores, fontes e espaçamentos exatos da marca |
| Geração um por vez | Renderização em lote de centenas a partir de dados |
| Sem inserção de dados dinâmicos | Personalização com nomes, preços, estatísticas |

### Casos de Uso em Criativos de Anúncio

**1. Anúncios dinâmicos de produto**
Alimente um array JSON de produtos e renderize um anúncio em vídeo único para cada um. Exemplo em Remotion (o mesmo template funciona como composição HTML no Hyperframes):
```tsx
// Componente Remotion simplificado para anúncios de produto
export const ProductAd: React.FC<{
  productName: string;
  price: string;
  imageUrl: string;
  tagline: string;
}> = ({productName, price, imageUrl, tagline}) => {
  return (
    <AbsoluteFill style={{backgroundColor: '#fff'}}>
      <Img src={imageUrl} style={{width: 400, height: 400}} />
      <h1>{productName}</h1>
      <p>{tagline}</p>
      <div className="price">{price}</div>
      <div className="cta">Compre Agora</div>
    </AbsoluteFill>
  );
};
```

**2. Variações de vídeo para teste A/B**
Renderize o mesmo template com headlines, CTAs ou esquemas de cor diferentes:
```tsx
const variations = [
  {headline: "50% de Desconto Hoje", cta: "Aproveite a Oferta", theme: "urgent"},
  {headline: "Mais de 10 Mil Times Usam", cta: "Comece Grátis", theme: "social-proof"},
  {headline: "Feito para Ser Rápido", cta: "Teste Agora", theme: "benefit"},
];
// Renderize todas as variações de forma programática
```

**3. Vídeos de prospecção personalizados**
Gere vídeos que se dirigem aos prospects pelo nome, para prospecção fria ou vendas.

**4. Produção em lote de anúncios sociais**
Renderize o mesmo conteúdo em cada proporção de tela, com uma composição (layout) por proporção:
- 1:1 para o feed
- 9:16 para Stories/Reels
- 16:9 para o YouTube

Cada proporção precisa do seu próprio layout: um arquivo Hyperframes só renderiza na sua própria proporção, e uma foto de produto enquadrada para 9:16 é cortada em 16:9. Confira o quadro de zoom máximo de cada tamanho para ver se há produto, logo ou texto cortados (veja o [guia do Hyperframes](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md#product-photos)).

### Fluxo de Vídeo por Código para Criativos de Anúncio

```
1. Desenhe o template, um layout por proporção de tela (ou peça a um agente de IA que o escreva)
2. Defina o esquema de dados (produtos, headlines, CTAs, imagens)
3. Alimente o template com o array de dados
4. Renderize todas as variações em lote e confira os quadros em cada tamanho
5. Suba para a plataforma de anúncios
```

### Primeiros Passos

Comandos do Remotion abaixo; para a configuração do Hyperframes, veja a skill `video`.

```bash
# Criar um novo projeto Remotion
npx create-video@latest

# Renderizar um único vídeo
npx remotion render src/index.ts MyComposition out/video.mp4

# Renderizar em lote a partir de dados
npx remotion render src/index.ts MyComposition --props='{"data": [...]}'
```

---

## Escolhendo a Ferramenta Certa

### Opções por Necessidade

Comece pela abordagem (vídeo por código vs. geração por IA) e depois escolha a ferramenta. As ferramentas listadas são opções para avaliar, não rankings: os modelos mudam rápido, então rode o mesmo briefing em duas ou três e compare os resultados, e confira as versões e os preços atuais no site de cada fornecedor.

```
Precisa de anúncios em vídeo?
├── Com template, orientado a dados (mesma estrutura, dados diferentes)
│   └── Vídeo por código (Remotion, Hyperframes; veja a skill video)
├── Criativo único a partir de prompts (exploratório)
│   ├── Diálogo/locução no clipe → opções incluem Veo, Kling, Seedance
│   ├── Consistência entre cenas → opções incluem modelos que aceitam imagens de referência (Veo, Seedance, Kling)
│   ├── Saída nativa vertical (9:16) → opções incluem Veo
│   ├── Alto volume a baixo custo → opções incluem os níveis Fast, Lite ou Mini de Veo, Kling e Seedance
│   └── Trabalho de câmera cinematográfico → opções incluem Higgsfield, Kling
└── Ambos → geração por IA para o criativo principal, vídeo por código para as variações

Precisa de anúncios em imagem?
├── Texto/headlines na imagem → opções incluem Ideogram, Gemini image, Recraft
├── Consistência de produto entre variações → opções incluem Flux e Gemini image (várias referências)
├── Iterações rápidas em imagens existentes → opções incluem Gemini image, GPT Image
├── Ativos finais bem acabados → opções incluem Flux, Midjourney
└── Alto volume a baixo custo → opções incluem o nível Klein do Flux, o modelo de imagem Lite do Gemini
```

### Comparação de Custo para 100 Variações de Anúncio

Estimativas grosseiras de ordem de grandeza para comparar abordagens, não orçamentos. Os preços mudam com frequência; confira na página de preços de cada fornecedor antes de orçar.

| Abordagem | Ferramenta | Custo Aproximado |
|-----------|------------|------------------|
| 100 imagens estáticas | Uma API de imagem | ~US$ 3-25, com base em US$ 0,03-0,25 por imagem publicados pelos fornecedores conferidos em 19/11/2026 |
| 100 vídeos de 15 s | Veo 3.1 Fast pela API da Runway (US$ 0,15 por segundo com áudio, conferido em 19/11/2026) | ~US$ 225 |
| 100 vídeos de 15 s | Vídeo por código (com template) | Apenas o custo de renderização (hospedagem própria); confira os termos da licença |
| 10 vídeos principais + 90 com template | Veo + vídeo por código | ~US$ 22 + tempo de renderização |

### Fluxo para Produção de Anúncios em Escala

1. **Gere o criativo principal** com IA (Nano Banana, Flux, Veo): alta qualidade, exploratório
2. **Construa templates** em código (Remotion ou Hyperframes) com base nos padrões criativos vencedores
3. **Produza variações em lote** a partir de dados (produtos, headlines, CTAs)
4. **Itere**: use ferramentas de IA para ângulos novos e templates em código para escala

Essa abordagem híbrida dá a exploração criativa dos geradores de IA e a consistência e a escala da renderização por código.

---

## Specs de Imagem por Plataforma

Ao gerar imagens para anúncios, peça as dimensões corretas:

| Plataforma | Posicionamento | Proporção | Tamanho Recomendado |
|------------|----------------|-----------|---------------------|
| Meta Feed | Imagem única | 1:1 | 1080x1080 |
| Meta Stories/Reels | Vertical | 9:16 | 1080x1920 |
| Meta Carrossel | Quadrado | 1:1 | 1080x1080 |
| Google Display | Horizontal | 1,91:1 | 1200x628 |
| Google Display | Quadrado | 1:1 | 1200x1200 |
| LinkedIn Feed | Horizontal | 1,91:1 | 1200x627 |
| LinkedIn Feed | Quadrado | 1:1 | 1200x1200 |
| TikTok Feed | Vertical | 9:16 | 1080x1920 |
| Twitter/X Feed | Horizontal | 16:9 | 1200x675 |
| Twitter/X Card | Horizontal | 1,91:1 | 800x418 |

Inclua essas dimensões nos seus prompts de geração para evitar ter de cortar ou redimensionar depois.
