# Guia de Prompts para Vídeo com IA

Como escrever prompts eficazes para modelos de geração de vídeo por IA (Veo, Runway, Kling, Pika).

---

## Estrutura do Prompt

Um bom prompt de vídeo segue esta fórmula:

```
[Sujeito] + [Ação] + [Movimento de câmera] + [Estilo visual] + [Iluminação/clima] + [Especificações técnicas]
```

### Exemplos de Prompts por Caso de Uso

**Plano de destaque do produto (hero shot):**
```
A sleek laptop on a minimal white desk, screen glowing with a dashboard UI,
camera slowly orbits 180 degrees around the desk,
soft volumetric lighting from the left, shallow depth of field,
cinematic commercial aesthetic, 4K
```

**B-roll de estilo de vida:**
```
A woman in a modern co-working space smiling while looking at her phone,
natural window light, candid documentary feel,
camera handheld with subtle movement, warm color grading
```

**Abstrato/de marca:**
```
Flowing liquid gold particles forming the shape of a network graph,
dark background, particles catch light as they move,
slow-motion macro photography style, dramatic rim lighting
```

**Cena de explicativo de SaaS:**
```
An overhead shot of a team around a conference table pointing at charts,
camera slowly pushes in, bright modern office,
clean corporate style, even lighting, 1080p
```

---

## Vocabulário de Movimento de Câmera

Use estes termos, que os modelos de vídeo entendem:

| Termo | Efeito |
|------|--------|
| **Static** (estático) | Câmera travada, sem movimento |
| **Pan left/right** | A câmera gira na horizontal |
| **Tilt up/down** | A câmera gira na vertical |
| **Dolly in/out** | A câmera se aproxima/afasta do sujeito |
| **Orbit** | A câmera circula o sujeito |
| **Tracking shot** | A câmera acompanha um sujeito em movimento |
| **Crane/aerial** | A câmera sobe ou desce |
| **Handheld** | Leve tremor, ar documental |
| **Zoom** | Zoom da lente (diferente do dolly) |
| **Slow push** | Dolly in gradual: cria tensão/foco |

---

## Palavras-Chave de Estilo

### Cinematográfico
- "cinematic color grading"
- "anamorphic lens flare"
- "shallow depth of field"
- "film grain"
- "35mm film"

### Comercial/Corporativo
- "clean commercial lighting"
- "bright and airy"
- "professional corporate aesthetic"
- "even, diffused lighting"

### Documental
- "handheld documentary style"
- "natural lighting"
- "candid, unposed"
- "observational camera"

### Social/Tendência
- "vertical 9:16"
- "fast-paced cuts"
- "bold text overlays"
- "high contrast, saturated colors"

---

## Dicas Específicas por Modelo

Os limites específicos de cada versão mudam com frequência; a comparação de modelos da skill de vídeo traz os números conferidos.

### Veo (Google)

- Gera som junto com o vídeo; descreva no prompt o áudio que você quer
- Os clipes têm 4, 6 ou 8 segundos, então escreva um plano por prompt
- Funciona bem com prompts detalhados e descritivos
- Informe a proporção de tela (9:16 ou 16:9)
- Aceita um primeiro frame, um primeiro e último frame, ou imagens de referência

### Runway

- Especifique o movimento de câmera com precisão
- O image-to-video parte de um frame de referência; forneça um
- Use o modelo video-to-video para reestilizar ou editar filmagem existente
- Mantenha os prompts curtos e específicos

### Kling

- Clipes únicos mais longos que a maioria (até 30 segundos no Kling 4.0, segundo a listagem da Runway)
- Serve para um plano contínuo mais longo
- O áudio é gerado junto com o clipe
- Cenas mais simples, com menos sujeitos, se sustentam melhor num clipe longo

### Pika

- Um app para iterações rápidas e experimentação
- Adiciona movimento a imagens estáticas
- Serve para clipes curtos
- Menos controle sobre o movimento de câmera

---

## Erros Comuns de Prompt

| Erro | Por que falha | Correção |
|---------|-------------|-----|
| "Uma pessoa usando nosso app" | Vago demais, sem detalhe visual | Descreva a pessoa, o cenário, a iluminação, a câmera |
| Incluir texto/logos | A IA não renderiza texto legível | Adicione o texto na pós-produção via Hyperframes/CapCut |
| "Faça viralizar" | Não é uma instrução visual | Descreva o estilo visual que você quer |
| Prompts extremamente longos (200+ palavras) | Os modelos perdem o foco | Mantenha em 50-100 palavras, seja específico |
| Sem direção de câmera | Câmera aleatória/estática | Sempre especifique o movimento ou "static" |
| "Realistic" sozinho | Não é específico o bastante | "Photorealistic, natural lighting, shot on RED camera" |

---

## Fluxo de Prompts

1. **Comece pela referência**: encontre um vídeo real parecido com o que você quer
2. **Descreva-o**: decomponha em sujeito, ação, câmera, estilo, clima
3. **Gere 3-4 variações**: mesmo conceito, ângulos ou estilos diferentes
4. **Itere sobre a melhor**: refine o prompt com base nos resultados
5. **Componha**: combine a filmagem de IA com texto/sobreposições programáticos

---

## Proporções de Tela

Sempre especifique no prompt ou nas configurações de geração:

| Plataforma | Proporção | Resolução |
|----------|-------|-----------|
| YouTube | 16:9 | 1920x1080 ou 3840x2160 |
| TikTok/Reels/Shorts | 9:16 | 1080x1920 |
| Feed do Instagram | 1:1 ou 4:5 | 1080x1080 ou 1080x1350 |
| Hero de site | 16:9 | 1920x1080 |
| LinkedIn | 16:9 ou 1:1 | 1920x1080 |

---

## Otimização de Custos

- **Itere em baixa resolução**: faça upscale só da versão final
- **Use o Kling para rascunhos**: o mais barato por segundo; troque para Veo/Runway nas versões finais
- **Image-to-video**: fornecer um frame de referência economiza créditos de geração e dá resultados melhores
- **Agrupe prompts parecidos**: os modelos costumam oferecer descontos por volume
- **Armazene e reutilize**: clipes de B-roll podem ser reaproveitados em vários vídeos
