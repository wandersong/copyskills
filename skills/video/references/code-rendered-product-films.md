# Filmes de Produto Renderizados por Código

Como produzir uma biblioteca de vídeos de produto (hero da landing page, filmes de lançamento, walkthroughs de funcionalidades para o app e a documentação) inteiramente em código, com agentes fazendo a produção e um humano dando feedback de bom gosto. Sem gravação de tela, sem editor de vídeo.

*Adaptado do texto de Elie Steinbock sobre como a Inbox Zero produziu seu hero, os filmes de lançamento e cerca de 15 walkthroughs, cada um custando bem menos de US$ 1 em chamadas de API (outubro de 2026).*

## Quando Usar Este Formato

| Necessidade | Use |
|---|---|
| Uma biblioteca de walkthroughs que precisa continuar precisa conforme a interface muda | Este método |
| Uma gravação repetível de um fluxo, refeita a cada versão | [product-demo-recording.md](product-demo-recording.md) (o Playwright conduz o app ao vivo) |
| Demo narrada, conduzida pela personalidade de quem apresenta | Gravação de tela ao vivo |
| Filmes por conta em volume | O fluxo Vídeo Personalizado por Conta do SKILL.md (mesmas fundações) |

O custo inicial é o kit (interface capturada, motor, briefings). Ele se paga a partir do terceiro ou quarto vídeo.

## Ideia Central: Cada Frame É uma Função do Tempo

Cada vídeo é uma página HTML/CSS/JS em que cada frame é uma função pura de `t`. O Chrome headless tira uma captura de cada frame e o ffmpeg os codifica.

- **Mudanças de texto são re-renderizações, não re-edições.**
- **Os frames são renderizados em paralelo**, porque nada é carregado de um frame para o outro.
- **A pureza da renderização é obrigatória**: nada de `Date.now()`, nada de aleatoriedade sem seed, nada de estado carregado entre frames. Os workers começam no meio da timeline.
- Esconda cenas com `display:none`, não com `visibility:hidden` (filhos visíveis vazam através de um pai escondido).
- Movimentos de câmera, trajetos de cursor, digitação e destaques são todos transformações CSS calculadas a partir de `t` com molas (springs) e easing.
- Visualize no navegador com um parâmetro `?t=17` para pular para 17s.

Um motor pequeno (algumas centenas de linhas) basta; o Hyperframes e o Remotion usam o mesmo modelo se você preferir não escrever um.

## Monte um Repositório Privado de Vídeo

Mantenha os vídeos em um repositório privado próprio, separado do produto.

```
AGENTS.md     # leitura obrigatória primeiro: pipeline, regras de bom gosto, erros cometidos
README.md     # catálogo: cada vídeo, sua branch, duração, status, onde é usado
BRIEF.md      # verdades do produto, elenco fictício, API do kit, regras de tela final e de bom gosto
engine.js     # renderAt(t), cenas, easing, legendas palavra por palavra
render.mjs    # renderizador paralelo de frames com Playwright → ffmpeg
mix.sh        # mixagem de voz + música
kit/app/      # telas reais do app capturadas como snapshots do DOM
kit/          # sobreposições (legendas, callouts, cursor, toasts), tela final, simulações de interfaces de terceiros
music/        # bases musicais compartilhadas
```

- **Uma branch e um git worktree por vídeo.** A `main` guarda apenas o que é compartilhado (kit, briefings, ferramentas). Faça commit separado das correções de kit encontradas no meio de um vídeo, para poder fazer cherry-pick para a `main`.
- Faça commit da codificação web de cada vídeo, do pôster, das legendas `.vtt` e de um `VARIANT.md` (roteiro, tempos, capítulos, checagens de alegações, discrepâncias entre documentação e interface). Coloque no git-ignore os masters e os intermediários.
- **Mantenha o `AGENTS.md` vivo.** Cada nota de revisor e cada erro de agente vira uma regra de uma linha. É isso que faz o décimo vídeo sair certo de primeira.

## Capture a Interface Real

1. Rode o app localmente sobre um **banco de dados com dados fictícios**: um elenco consistente (um usuário principal, 4–5 contatos, uma empresa fictícia) com registros falsos realistas. Use emuladores locais para APIs de terceiros sempre que possível.
2. Um script do Playwright visita cada tela e estado de que os vídeos precisam e salva o **DOM renderizado com CSS embutido** como um snapshot HTML independente, mais um PNG de referência.
3. Estados que faltam são **derivados** do snapshot mais próximo, editando o DOM para corresponder ao código-fonte do componente real. Nunca invente interface.
4. **Audite cada snapshot em busca de vazamentos antes do commit**: nomes reais, e-mails, avatares, chaves de API, e o fuso horário e a localidade da máquina de captura. Depois do commit, um vazamento fica no histórico do git.

## Escreva o Roteiro (Precisão em Primeiro Lugar)

- Leia a página de documentação **e o código-fonte do app** da funcionalidade. Cada rótulo, botão e passo na tela deve corresponder ao produto.
- **Quando documentação e interface divergem, a interface vence.** Registre a discrepância no `VARIANT.md` e corrija a documentação depois. Isso transforma a produção de vídeo numa fonte constante de correções de documentação e relatos de bugs.
- **Confira as alegações no código**, não só na documentação ("a funcionalidade X realmente usa o dado Y?").
- Guarde as **verdades do produto** no `BRIEF.md`: plataformas suportadas, termos do período de teste, o que está em acesso antecipado.
- Formato do walkthrough: um ganho do produto de 1–2s logo de início, passos numerados com uma legenda cada, um plano de resultado, uma tela final mínima.
- Aberturas de hero e de lançamento precisam dizer o que o produto *é* na primeira linha. Escreva vários candidatos, deixe o revisor escolher e registre a escolha.

## Regras Iniciais de Bom Gosto

Some a estas as regras do seu revisor:

- **Aberturas**: leves e nativas do produto; chegue ao ganho do produto em ~2s. Sem gradientes escuros, ícones de app falsos com badges, nem legendas sobre fundo borrado e poluído.
- **Sem recapitulações**, nem em palavras nem como montagem final.
- **Telas finais**: lockup de logo centralizado, uma linha, uma URL discreta. Cortes de landing podem levar um CTA. Sem texto separado por pontos, sem botões lotados de texto.
- **Legibilidade**: texto de corpo ≥ 20px em 1080p; nenhum plano aberto de interface ilegível por mais de ~1s; nenhuma palavra cortada nas bordas do frame; legendas estabilizadas ≥ 0,4s antes do clique que descrevem.
- **Transições**: nada de crossfades longos entre duas interfaces carregadas. Corte, empurre a câmera ou use um blur-through curto.

## Áudio

- **Narração (voiceover)**: um modelo de TTS com instruções de estilo, uma voz por formato. Gere 2–3 takes por fala e faça um modelo com capacidade de áudio avaliar ritmo, erros de pronúncia, acentuações estranhas e finais cortados; depois escolha.
- **Música**: uma base compartilhada por formato. Os modelos de música ignoram a duração pedida, então detecte a grade de batidas (por exemplo, com librosa) e corte ou faça loop nas fronteiras de frase.
- **Mixagem**: abaixe a música sob a voz com sidechain e depois normalize em duas passagens para −14 LUFS integrado e −1,2 dBTP de true peak.
- **Agentes não conseguem ouvir.** Sinalize finais de música e pontos de loop para uma checagem de ouvido humana.

## Renderização

- Divida os frames entre N workers do Playwright; cada um carrega a página, define `t` e tira a captura. Codifique um master de alta qualidade (CRF ~12) e uma cópia web (CRF ~20).
- Adicione timeout e nova tentativa nas capturas; renderizações longas esbarram em frames instáveis.
- Suporte renderizar um subintervalo ou um único segmento, para que uma correção não exija renderizar tudo de novo.
- **Em máquina compartilhada**: limite os workers por agente e encerre apenas os seus próprios processos pelo PID. Um `pkill` amplo mata as renderizações de outros agentes.

## Revise Antes de Qualquer Pessoa Ver

- Amostre frames em contact sheets 2×2 e **olhe você mesmo**, dando zoom em legendas, bordas e dados. Esta é a revisão principal.
- Um modelo com capacidade de vídeo pode conferir tempos e ordem das legendas no filme inteiro, mas **trate o resultado dele como pistas**: juízes de vídeo e áudio relatam falhas que não existem. Verifique cada alegação contra os frames.
- Checklist: alegações batem com o código, apenas elenco fictício, sem vazamentos, regras de legibilidade, tela final.
- Entregue ao revisor os arquivos prontos junto com a lista de discrepâncias do `VARIANT.md`.

## Produção em Paralelo

Quando o kit e os briefings existirem, rode **um subagente por vídeo**, cada um com seu próprio worktree e branch, o briefing, a página de documentação relevante e a instrução de ler o `AGENTS.md` primeiro. Cada um escreve, monta, renderiza, revisa e devolve o caminho do arquivo e as discrepâncias encontradas. Um coordenador faz o merge das correções de kit na `main`, publica os uploads e posiciona os vídeos.

## Publicar e Medir

- **Hospedagem**: um host de vídeo com player limpo (sem recomendações) e legendas automáticas, em vez de embeds do YouTube. Registre o ID de cada ativo no repositório; passe os tokens de API por variáveis de ambiente. Scripts de upload precisam expor erros da API (um limite de plano engolido em silêncio é um vídeo faltando).
- **No app e na documentação**: carregue o player sob demanda (lazy-load) para que não acrescente nada à página até ser aberto.
- **Hero da landing**: acompanhe os eventos de clique, início, progresso, conclusão e fechamento com um `video_id`. Não faça A/B test do vídeo do hero sobre os cadastros totais: só os visitantes que clicam em play podem ser afetados, então o teste tem poder estatístico insuficiente. Publique o corte melhor e compare os cortes por watch-through e por taxa de espectador-para-cadastro por `video_id`. Veja ab-testing.
- **YouTube**: a API mantém privados os uploads de projetos não auditados, então faça o upload pelo Studio. Se um agente automatizar o Studio, faça-o reler cada campo antes de agendar.

## Erros a Evitar

| Erro | Regra |
|---|---|
| Interface inventada no primeiro corte | Apenas snapshots reais do DOM |
| Uma alegação que o produto não faz | Confira as alegações no código |
| Um slogan que a empresa não usa | Ofereça opções, registre a escolha do revisor |
| Um fuso horário real vazou para um snapshot commitado | Audite os snapshots antes do commit |
| Agentes mataram as renderizações uns dos outros | Encerre processos apenas pelo seu próprio PID |
| Um modelo-juiz "encontrou" falhas que não existiam | Verifique contra os frames |
| Um script de upload engoliu um erro do host | Scripts expõem erros da API |
