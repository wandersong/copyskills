# Gravação de Demo de Produto

Adaptado de uma contribuição de @klepfish (PR #345).

Como gravar uma demo roteirizada e repetível de uma funcionalidade de um app web (cadastro, onboarding, um fluxo de configurações, uma interação no dashboard), conduzindo o app no Chromium headless com o Playwright. A saída é um MP4 com cartela de título, legendas por cena, um cursor visível e narração TTS opcional.

## Quando Usar Este Formato

| Situação | Formato |
|-----------|--------|
| Fluxo de funcionalidade que você vai regravar a cada versão | **Gravação roteirizada dentro do app** (este guia) |
| Walkthrough narrado em que a personalidade importa | Gravação de tela ao vivo (Loom, Screen Studio, Tella) |
| Hero de homepage ou vídeo de lançamento com motion design | Programático (Hyperframes/Remotion) sobre capturas de tela |
| Explicativo talking head com cortes para a interface | Avatar de IA mais gravação de tela |
| Demo de vendas sob medida para um prospect | Gravação ao vivo, ou uma ferramenta de demo interativa |

A gravação roteirizada compensa quando:
- A interface muda com frequência e você precisa regenerar o vídeo em minutos
- Você quer execuções idênticas pixel a pixel (mesmos dados, mesmo ritmo, sem tremor de mouse)
- A demo precisa rodar contra um build local ou de staging antes do lançamento
- Vários fluxos precisam do mesmo visual de marca

Pule para um vídeo pontual em que uma gravação humana levaria dez minutos.

## Implementação de Referência

Os scripts funcionais do contribuidor (um template de gravador e um narrador) ficam num commit fixo do histórico deste repositório:

https://github.com/coreyhaines31/marketingskills/tree/37cb655f4017ccec2680f9fa5f3c13e6eed36a7d/skills/feature-demo/scripts

Eles exigem Node 18+, Playwright e ffmpeg. Trate-os como uma implementação de referência para copiar e adaptar. O fluxo abaixo foi escrito para que você possa reconstruí-lo sem eles.

## Antes de Gravar

Reúna:
1. **Público e produto**: prospects, clientes atuais, desenvolvedores ou QA interno. Isso define o tom das legendas (pouco jargão para prospects, detalhe de implementação para desenvolvedores) e o ritmo.
2. **URL de entrada e lista de cenas**: uma linha por cena. A lista de cenas serve também como as legendas, então escreva cada linha como a legenda que você quer na tela.
3. **Estado de autenticação**: a demo começa logada? Planeje um usuário de teste mais um login programático ou cookies injetados.
4. **Narração**: o padrão é silencioso com legendas. Adicione locução só se pedirem.
5. **Marca**: nome do app, domínio da demo para a barra de URL falsa, cores de fundo e de destaque da cartela de título, SVG de logo opcional. Puxe isso do contexto de marketing do produto quando ele existir.

## Fluxo de Gravação

### 1. Suba o app localmente

Rode o app numa URL estável (ex.: `http://127.0.0.1:8000`). Qualquer stack serve, já que o gravador só precisa de HTTP e de uma página que renderize no Chromium headless. Abra-o primeiro num navegador de verdade e percorra o fluxo uma vez. Leia a seção de armadilhas abaixo antes da primeira execução.

### 2. Instale as ferramentas

```bash
npx playwright install chromium --with-deps
which ffmpeg || brew install ffmpeg   # or apt-get install ffmpeg
```

### 3. Configure o contexto do navegador

Crie um contexto com:
- `viewport` e `recordVideo.size` definidos com o mesmo tamanho (1280×800 é um bom padrão)
- `bypassCSP: true` para que as sobreposições injetadas não sejam bloqueadas
- `ignoreHTTPSErrors: true` se você servir um certificado autoassinado
- Um `addInitScript` que injeta a sobreposição (barra de legendas, selo de passo, cursor falso) a cada carregamento de página

Registre `Date.now()` quando o contexto iniciar. Cada legenda registra o deslocamento (offset) a partir desse momento, o que permite alinhar a narração depois.

### 4. Roteirize o fluxo em passos

Envolva cada cena num helper `step(label, caption, fn, { mode })` que:
1. Mostra a legenda na barra de legendas e registra `{ step, text, offsetMs }` num array de tempos
2. Espera a duração da narração (veja os modos de passo)
3. Executa as ações do Playwright em `fn`
4. Em caso de falha, salva uma captura de tela com o nome do label para triagem

Diretrizes:
- **Legendas de 50-80 caracteres** leem bem e mantêm as pausas curtas
- **Mostre um selo "STEP N / TOTAL"** para que os espectadores saibam quanto tempo a demo dura
- **Reinicie o estado do backend no início** se a demo usa uma conta fixa (veja as armadilhas)
- **Use esperas explícitas** (`waitForURL`, `getByRole(...).waitFor()`) em vez de pausas fixas

Antes de adicionar o cursor ou a narração, espere por uma evidência visível de que a ação foi concluída. Uma demo de configurações pode mostrar a nova opção enquanto o valor salvo ainda é o antigo. Confira o resultado depois da ação de Salvar.

```js
await page.getByRole('combobox', { name: 'Digest schedule' }).selectOption('Weekly');
await page.getByRole('button', { name: 'Save changes' }).click();
await page.getByRole('status').filter({ hasText: /^Saved schedule: Weekly$/ }).waitFor({ state: 'visible' });
```

Para uma configuração persistente, recarregue a página e confira o valor salvo de novo. No MP4 final, reproduza o trecho depois do clique e confirme que o resultado é legível no tamanho de entrega.

### 5. Torne o cursor visível

O Playwright dispara eventos do DOM sem ponteiro visível, então os espectadores não veem o que foi clicado. Injete um elemento de cursor falso e envolva cliques e preenchimentos em helpers:
- `clickWithCursor(locator)` rola até o alvo, anima o cursor até o centro dele (~500 ms), toca uma ondulação de clique e então clica
- `fillWithCursor(locator, value)` faz o mesmo e depois digita

Mantenha os alvos acima da barra de legendas, para que ela nunca cubra o elemento clicado.

### 6. Adicione uma cartela de título e o chrome do navegador

- **Cartela de título**: renderize um PNG de quadro inteiro com o logo (ou um wordmark em texto) sobre o fundo da marca com um sublinhado de destaque. Segure-a no início do vídeo. Ela também vira a miniatura de pré-visualização.
- **Chrome do navegador**: renderize uma faixa de abas e uma barra de URL mostrando `demoDomain + path` como um PNG separado e empilhe-o sobre a gravação com o ffmpeg. Isso mantém o localhost real fora do vídeo.

### 7. Exporte

Grave o array de tempos num arquivo JSON auxiliar ao lado do `.webm`. Para uma versão silenciosa com legendas e chrome:

```bash
ffmpeg -y -i recording.webm -i browser-frame.png \
  -filter_complex "[1:v][0:v]vstack=inputs=2" \
  -c:v libx264 -crf 23 out.mp4
```

Corte os frames em branco da primeira renderização no início (comece cerca de 150 ms antes do deslocamento da primeira legenda). Exporte na proporção de tela da plataforma de destino.

## Modos de Passo

Cada passo escolhe quando a narração toca em relação à sua ação. É isso que mantém áudio e imagem alinhados.

| Modo | Ordem | Use para |
|------|-------|---------|
| **before** (padrão) | A legenda e a narração terminam, depois a ação roda | Transições: um clique que navega para uma nova página |
| **during** | Narração e ação rodam em paralelo; ambas precisam terminar | Ações visíveis no mesmo lugar: preencher um formulário, arrastar, abrir um menu |
| **after** | A ação roda, depois a legenda e a narração | Descrever um estado que a ação acabou de produzir (raro) |

**Por que before é o padrão:** se um clique que navega disparar cedo demais, o narrador continua descrevendo a página antiga enquanto o espectador já está na nova. O vídeo inteiro fica então uma cena fora de sincronia.

**Escolhendo um modo:**

| Cena | Modo |
|-------|------|
| Clicar num botão e a página navegar | `before` |
| Preencher um formulário ou digitar num campo | `during` |
| Pular ou dispensar, depois navegar | `before` |
| Passar o mouse ou abrir um menu sem navegar | `during` |
| Chegar a um estado final (dashboard, tela de sucesso) | `during` |
| Clique que abre um modal que você quer descrever | `before` |

Os clipes de narração costumam durar 3-7 segundos, enquanto as ações levam 1,5-2 segundos. Com um único modo fixo para todos os passos, os dois se afastam ao longo de uma demo longa.

## Armadilhas de App Local

### Cookies `Secure; SameSite=None` são rejeitados em HTTP

Os navegadores não definem cookies `Secure` em HTTP puro num host que não seja localhost (por exemplo, um IP de LAN ou um domínio de desenvolvimento personalizado), então a sessão nunca se mantém e toda navegação volta para o login. `http://localhost` costuma ser tratado como seguro e funciona. Caso contrário, ou remova o flag `Secure` durante a gravação (`SameSite=None` exige `Secure`, então mude para `SameSite=Lax` ao mesmo tempo; muitas vezes é uma flag de ambiente), ou sirva HTTPS com um certificado autoassinado e `ignoreHTTPSErrors: true`.

### CSP estrita bloqueia a sobreposição

Uma política `style-src 'self'` sem `unsafe-inline` bloqueia os estilos inline da barra de legendas e do cursor. Mantenha `bypassCSP: true` no contexto.

### Falhas do SPA na inicialização produzem um vídeo em branco

Uma variável de ambiente ausente que causa erro durante o bootstrap (um cliente de realtime ou um construtor de analytics que recebeu uma chave vazia) deixa a página em branco, e o gravador captura isso sem reclamar. Confirme primeiro que a página renderiza num navegador de verdade. Cortar o início não salva uma página quebrada.

### O estado se acumula entre execuções

Reexecuções contra uma conta fixa deixam linhas extras para trás, o que torna ambíguos os seletores de texto (a nova opção do modal e um cartão que sobrou correspondem ao mesmo seletor). Adicione um reset no início do script que limpe apenas as linhas que a demo toca, usando a ferramenta da sua stack (`rails runner`, `php artisan tinker`, uma linha de SQL, uma chamada à API de admin). Ao chamar o shell, use a forma de array do `spawnSync` para que o shell não expanda variáveis. Demos que cadastram um e-mail aleatório novo a cada execução podem dispensar isso.

### Variáveis de ambiente apontando para produção

Algumas sessões de agente exportam `DB_HOST` ou `DB_PASSWORD` de um banco de produção. Qualquer comando de reset ou seed que herde o ambiente do shell vai atingir a produção. Passe um env explícito aos processos filhos com o host do banco local, em vez de repassar `process.env`.

### Reverta a configuração feita só para gravar

Volte atrás nos flags de cookie e nos overrides de env alterados para a gravação antes de fazer commit, para que o diff contenha apenas o script do gravador.

## Narração Opcional

A narração reaproveita as legendas como roteiro.

1. **Gere um clipe por legenda** com um provedor de TTS. Opções neutras incluem ElevenLabs (vozes expressivas, ampla biblioteca de vozes) e a API de TTS da OpenAI (simples, barata). Armazene os clipes em cache por passo para que regravações pulem a API.
2. **Use as durações reais dos clipes como esperas dos passos.** Meça cada clipe com `ffprobe` e alimente isso na temporização de `before`/`during`. Sem TTS, estime cerca de 12 caracteres por segundo.
3. **Narre a cartela de título** com uma introdução de uma frase, na mesma voz.
4. **Faça o mux com o ffmpeg**: atrase cada clipe até o deslocamento da sua legenda (`adelay`), empurre para depois qualquer clipe que se sobreponha ao anterior, misture com `amix` e preencha o final do vídeo (`tpad=stop_mode=clone`) se o áudio passar do visual.

**Chaves de API:** a chave do TTS pertence a uma variável de ambiente (ex.: `ELEVENLABS_API_KEY`) ou a um gerenciador de segredos, carregada pelo script em tempo de execução. Nunca peça ao usuário para colar uma chave no chat e nunca grave uma no repositório nem num arquivo `.env` commitado. Se a chave não estiver definida, diga ao usuário qual variável definir no próprio shell e, enquanto isso, volte para uma gravação silenciosa. Se um usuário colar uma chave no chat mesmo assim, não a use: diga a ele para rotacioná-la, já que logs de chat não são um lugar seguro para segredos.

## Checklist de Entrega

- [ ] A página renderiza corretamente num navegador de verdade antes de gravar
- [ ] A sessão persiste entre as navegações (checagem de cookie)
- [ ] Cada passo usa o modo certo
- [ ] Cursor visível em cada clique e preenchimento
- [ ] O resultado de cada ação importante é legível no MP4 entregue
- [ ] Legendas legíveis e nunca cobrindo o elemento ativo
- [ ] A barra de URL falsa mostra o domínio público
- [ ] A cartela de título funciona como miniatura
- [ ] Configuração só de gravação revertida
- [ ] MP4 devolvido com um resumo de uma linha do que ele mostra
