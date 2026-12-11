# Google Ads

## Parte A: configuração do zero

Configuração guiada para ligar uma ferramenta de formulário ou de agendamento ao Google Ads. O agente normalmente não consegue entrar na conta de anúncios do usuário, então os passos de conta dizem exatamente onde clicar e o que reportar de volta. Os passos do site e do GTM o agente talvez consiga fazer diretamente.

**Conteúdo**
- Antes de começar (escolha o Caminho A ou o Caminho B)
- Caminho A, com Google Tag Manager (Passos 1 a 5, recomendado)
- Caminho B, sem Google Tag Manager (Passos 6 a 8)
- Passo 9, checagem do auto-tagging (ambos os caminhos)
- Nota sobre enhanced conversions, depois Verificação e Falhas comuns

### Antes de começar

Você precisa de três coisas:

- Acesso à conta do Google Ads (o usuário tem, você o guia).
- A ferramenta de formulário ou de agendamento em jogo. Esta skill tem receitas de detecção para 22 ferramentas de formulário e agendamento, mais 4 padrões universais (cliques em telefone, downloads de arquivo, páginas de agradecimento e formulários AJAX genéricos). A lista completa com os nomes canônicos de evento de dataLayer está em `../assets/gtm-recipes/event-map.json` e `../assets/snippets/README.md`. Exemplo: o Gravity Forms envia `gravity_form_submitted`. As ferramentas suportadas são Acuity Scheduling, Cal.com, Calendly, Contact Form 7, Divi Forms, Elementor Forms, Fluent Forms, Formidable Forms, Forminator, Framer Forms, Gravity Forms, HubSpot Forms, Jotform, Ninja Forms, Squarespace Forms, Tally, Typeform, Webflow Forms, Wix Forms, Wix Bookings, WPForms e WS Form.
- Uma decisão sobre o caminho de instalação. Verifique no código-fonte da página do site se há um snippet de contêiner `GTM-`, ou pergunte ao usuário. Se o GTM está instalado, use o Caminho A. Se não, use o Caminho B. Nunca os dois, isso conta em dobro.

Faça também uma rápida pré-checagem de duplicatas antes de instalar qualquer coisa. Busque o código-fonte da página e procure um ID `AW-` existente, uma chamada `gtag('event', 'conversion'` ou uma tag de conversão do Google Ads já existente dentro do contêiner do GTM. Se a mesma ação do mundo real já está sendo rastreada, corrija ou substitua essa configuração em vez de adicionar uma segunda por cima. Duas tags para um formulário é a configuração clássica de contagem excessiva.

Como as peças se encaixam, para você poder explicar ao usuário:

1. O código de detecção observa o formulário e envia um evento de dataLayer no instante em que alguém realmente o envia.
2. A tag de conversão do Google Ads ouve esse evento e reporta uma conversão usando o Conversion ID e o Label.
3. O Conversion Linker (Caminho A) ou a Google tag (Caminho B) armazena o gclid, o click ID que o Google anexa às URLs dos anúncios quando o auto-tagging está ligado.
4. O Google casa a conversão com o click ID armazenado, e a conversão aparece na campanha que a conquistou.

Valores a coletar do usuário ao longo do caminho, para que nada trave no meio do fluxo:

- O Conversion ID e o Conversion label (Passo 2).
- Se o auto-tagging está ligado (Passo 9).
- A leitura da coluna Status da ação de conversão, sempre que a verificação estiver em dúvida.

### Caminho A, com Google Tag Manager (recomendado)

Estado final: o GTM faz toda a escuta e o disparo, e nada é colado no código do site. O usuário faz os Passos 1 e 2 na conta do Google Ads e reporta 2 valores de volta. O agente normalmente consegue fazer os Passos 3 a 5 sozinho se tiver acesso ao GTM; do contrário, guie o usuário por eles.

**Passo 1 - Crie a ação de conversão no Google Ads**
- **Objetivo.** Criar uma ação de conversão do tipo Website para que o Google Ads tenha algo contra o qual registrar os envios.
- **Faça isto.** Peça ao usuário que entre no Google Ads, clique no ícone Goals no menu à esquerda, depois Conversions, depois Summary, depois clique em + Create conversion action (contas mais antigas mostram + New conversion action). Escolha Website. Se o Google pedir o endereço do site e escanear o site, ignore as sugestões "Automatically without code" e opte por adicionar uma ação de conversão manualmente. Defina a categoria como Submit lead form (use Book appointment para Acuity Scheduling, Cal.com, Calendly ou Wix Bookings), dê um nome claro como "Formulário de lead enviado", deixe o valor desligado ou use um valor por conversão, defina a contagem como One e salve.
- **Espere ver.** A nova ação aparece em Goals, Conversions, Summary com o status "Unverified". Esse status é normal neste ponto.
- **Em caso de erro.** Se o usuário vê apenas uma tela simplificada sem o menu Goals, a conta está em Smart Mode e precisa passar primeiro para o modo expert. Se a única opção oferecida rastreia visitas de página por URL, ele seguiu o caminho "Automatically without code", que conta carregamentos de página em vez de envios reais. Volte e adicione a ação manualmente.

**Passo 2 - Pegue o Conversion ID e o Conversion Label**
- **Objetivo.** Obter os 2 valores de que a tag precisa: o Conversion ID (os dígitos depois de AW-) e o Conversion Label.
- **Faça isto.** Peça ao usuário que clique no nome da nova ação de conversão na tabela Summary, role até a seção "Tag setup" e clique em "Use Google Tag Manager". Peça que leia de volta o Conversion ID e o Conversion label mostrados ali. A opção "Install the tag yourself" mostra os mesmos 2 valores dentro do código, depois de `AW-` e depois da barra em `send_to`.
- **Espere ver.** Um Conversion ID só com dígitos (como 123456789) e um Conversion label que é uma string curta com maiúsculas e minúsculas (como AbCdEfGhIj).
- **Em caso de erro.** Nenhuma seção "Tag setup" geralmente significa que a ação foi criada como uma ação baseada em URL ou importada, que não tem label. Recrie manualmente conforme o Passo 1. Se o ID que ele leu começa com AW-, basta remover esse prefixo; o script também o remove por você.

**Passo 3 - Construa o arquivo de importação**
- **Objetivo.** Produzir 1 arquivo de contêiner do GTM que reúne a tag de detecção da ferramenta, a tag de conversão do Google Ads e uma tag Conversion Linker.
- **Faça isto.** Rode o comando a seguir, substituindo a chave da ferramenta de `../assets/gtm-recipes/event-map.json` e os 2 valores do Passo 2. `python3 ../scripts/build_recipe.py --tool {tool} --send google-ads --conversion-id {id} --conversion-label {label} -o import-me.json` O script usa apenas a biblioteca padrão do Python e pode rodar de qualquer pasta; os caminhos são resolvidos em relação ao arquivo do script.
- **Espere ver.** O script imprime "wrote import-me.json" mais qual evento de dataLayer ele detecta e para onde envia.
- **Em caso de erro.** "invalid choice" em --tool significa que a chave da ferramenta está escrita errada ou não é suportada; confira as 26 chaves em `../assets/gtm-recipes/event-map.json`. Uma reclamação sobre --conversion-id ou --conversion-label ausentes significa que os valores do Passo 2 não foram passados.
- **Apenas Acuity.** O Acuity precisa de um segundo arquivo. Cole `../assets/snippets/acuity-scheduling-field.html` no campo Custom Conversion Tracking do Acuity (Integrations, depois Custom Conversion Tracking) com o endereço do próprio site em `SITES`, ou nenhum agendamento jamais chega à página. O Acuity executa esse campo também para compras de pacotes e vales-presente, então conte apenas eventos em que `acuity_type` é `appointment`.

**Passo 4 - Importe o arquivo no GTM**
- **Objetivo.** Carregar as 3 tags e o gatilho delas no contêiner do GTM já existente do site sem tocar em nada que já esteja lá.
- **Faça isto.** No Google Tag Manager, abra o contêiner do site, clique em Admin, depois Import Container. Escolha o arquivo import-me.json, selecione o workspace Existing (geralmente o Default Workspace), escolha Merge, depois Rename conflicting tags, triggers, and variables. Revise a caixa de prévia e clique em Confirm.
- **Espere ver.** A caixa de prévia lista cerca de 3 tags adicionadas e 1 gatilho adicionado, sem exclusões. Depois de confirmar, o workspace mostra as novas tags.
- **Em caso de erro.** Se o contêiner já tinha uma tag Conversion Linker, a importação cria uma duplicata renomeada. Mantenha 1 e exclua a outra. Se a prévia mostra exclusões, pare: Overwrite foi selecionado em vez de Merge.

**Passo 5 - Preview, teste, publicação**
- **Objetivo.** Provar que as tags disparam num envio real antes de colocá-las no ar.
- **Faça isto.** No GTM clique em Preview, conecte-se à página com o formulário e envie uma entrada de teste (pergunte antes ao usuário se for enviar em um site de produção). Na janela do Tag Assistant, procure o evento da ferramenta (por exemplo `gravity_form_submitted`) na linha do tempo à esquerda e confirme que a tag "Google Ads Conversion" disparou nele. Depois volte ao GTM e clique em Submit, depois Publish.
- **Espere ver.** O evento de detecção aparece exatamente uma vez por envio, e a tag de conversão aparece como Fired.
- **Em caso de erro.** Se o evento de detecção nunca aparece, o formulário pode estar dentro de um iframe de outro domínio, ou o palpite sobre a ferramenta estava errado. Confira de novo a tabela em `../assets/snippets/README.md`. Se o evento aparece duas vezes, o snippet de detecção está instalado duas vezes (colado no head do site e importado no GTM); remova um.

### Caminho B, sem Google Tag Manager

Estado final: 3 peças de código ficam no `<head>` do site pela configuração de código personalizado da plataforma. O snippet de detecção, a Google tag e um pequeno listener que dispara a conversão. Não é preciso uma conta do GTM.

**Passo 6 - Crie a ação de conversão e pegue os IDs**
- **Objetivo.** O mesmo do Caminho A: obter uma ação de conversão mais o Conversion ID e o Conversion Label dela.
- **Faça isto.** Siga os Passos 1 e 2 acima exatamente. Na tela Tag setup, "Install the tag yourself" é a escolha natural aqui, e os dois valores são visíveis dentro do código que ela mostra.
- **Espere ver.** Uma ação de conversão com status "Unverified", mais o ID e o label anotados.
- **Em caso de erro.** Os mesmos modos de falha dos Passos 1 e 2.

**Passo 7 - Instale o snippet de detecção**
- **Objetivo.** Fazer o site anunciar cada envio como um evento de dataLayer.
- **Faça isto.** Copie o arquivo `../assets/snippets/{tool}.js` correspondente deste repositório e cole-o dentro de uma tag `<script>` no `<head>` do site, usando a configuração de código personalizado da plataforma (por exemplo scripts de cabeçalho do WordPress, código personalizado do Webflow, código personalizado do Framer).
- **Espere ver.** Depois de um envio de teste, rodar `window.dataLayer.filter(e => e.event)` no console do navegador mostra o evento da ferramenta (por exemplo `typeform_form_submitted`) exatamente uma vez.
- **Em caso de erro.** Nada no dataLayer significa que o snippet não está na página com o formulário, ou que foi usado o snippet da ferramenta errada. O evento disparando duas vezes significa que foi instalado duas vezes.
- **Apenas Acuity.** O Acuity precisa de um segundo arquivo. Cole `../assets/snippets/acuity-scheduling-field.html` no campo Custom Conversion Tracking do Acuity (Integrations, depois Custom Conversion Tracking) com o endereço do próprio site em `SITES`, ou nenhum agendamento jamais chega à página. O Acuity executa esse campo também para compras de pacotes e vales-presente, então conte apenas eventos em que `acuity_type` é `appointment`.

**Passo 8 - Adicione a Google tag e o listener de conversão**
- **Objetivo.** Carregar a tag do Google e disparar uma conversão sempre que o evento de detecção aparecer.
- **Faça isto.** Cole isto no `<head>` do site, depois que o snippet de detecção também estiver no lugar. Substitua `AW-XXXXXXXXX` por AW- mais o Conversion ID, `YYYYYYYYYYY` pelo Conversion Label e `TOOL_EVENT_NAME` pelo evento canônico de `../assets/gtm-recipes/event-map.json`.

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXX');
</script>

<!-- Listener de conversão. Dispara quando o evento de detecção é enviado -->
<script>
  (function () {
    window.dataLayer = window.dataLayer || [];
    var originalPush = window.dataLayer.push;
    window.dataLayer.push = function (obj) {
      var result = originalPush.apply(this, arguments);
      if (obj && obj.event === 'TOOL_EVENT_NAME') {
        gtag('event', 'conversion', {
          'send_to': 'AW-XXXXXXXXX/YYYYYYYYYYY'
        });
      }
      return result;
    };
  })();
</script>
```

- **Espere ver.** Num envio de teste, a aba Network do navegador mostra uma requisição para googleadservices.com ou google.com contendo `/pagead/conversion/` com o ID e o label.
- **Em caso de erro.** Nenhuma requisição de conversão geralmente significa que um placeholder ficou sem substituir (procure XXXXXXXXX no código-fonte da página) ou que o nome do evento não corresponde exatamente ao nome canônico. Uma resposta no estilo 400 geralmente significa que o label está errado.

### Checagem do auto-tagging (ambos os caminhos)

**Passo 9 - Confirme que o auto-tagging está ligado**
- **Objetivo.** Garantir que todo clique em anúncio carregue um gclid, o click ID que o Google usa para casar uma conversão de volta com o anúncio. Sem ele, conversões com tag não podem ser creditadas.
- **Faça isto.** Peça ao usuário que clique no ícone Admin no Google Ads, depois Account settings, depois a seção Auto-tagging, e confirme que a caixa "Tag the URL that people click through from my ad" está marcada. Se não estiver, marque-a e clique em Save.
- **Espere ver.** A caixa marcada. Clicar em um dos próprios anúncios dele leva a uma URL contendo `?gclid=`.
- **Em caso de erro.** Se a caixa está marcada mas as URLs de destino não têm gclid, o site está removendo parâmetros de URL por um redirecionamento. Veja as checagens da cadeia do click ID na Parte B abaixo e em `audit-playbook.md`.

### Enhanced conversions

Esta configuração registra a conversão, mas não envia junto o e-mail do lead. O próximo passo gratuito é do lado do navegador: ative as enhanced conversions na ação de conversão e forneça dados fornecidos pelo usuário no GTM (detecção automática, um seletor CSS ou uma variável de dataLayer) ou na Google tag. Ele sofre as mesmas perdas de bloqueadores e de cookies da tag. Caminhos server-side (um uploader, uma ferramenta gerenciada ou um envio do seu próprio back-end) são a alternativa onde bloqueadores ou iframes impedem o navegador de ver o e-mail. Veja `server-side.md` se a qualidade do match importa para a conta.

### Verificação

Apenas checagens observáveis, em ordem:

1. **Tag Assistant.** Abra tagassistant.google.com, conecte-se ao site, envie um teste e confirme que a tag de conversão do Google Ads dispara no evento de detecção.
2. **Coluna Status.** Em Goals, Conversions, Summary, a ação mostra "Unverified" no começo. Isso é normal por até 48 horas, ocasionalmente 72. Depois ela deve passar para "Recording conversions". "No recent conversions" depois disso ainda significa que a tag está saudável, só quieta.
3. **Link Troubleshoot.** Passar o mouse sobre um status "Unverified" ou "Tag inactive" travado mostra um link Troubleshoot que lança o Tag Assistant contra o site. Use-o antes de presumir o pior.
4. **Teste com clique real em anúncio.** Conversões de site só contam depois de um clique em anúncio. Um envio de teste solto prova que a tag dispara, mas não aparecerá como conversão. Clique em um anúncio no ar, envie e confira no dia seguinte.
5. **A regra dos 3 dias.** Nunca julgue uma janela de relatório que terminou há menos de 3 dias. As conversões são lançadas contra a data do clique e continuam chegando atrasadas, então os totais recentes sempre crescem retroativamente.
6. **Varredura de duplicatas.** Na tabela Summary, confirme que existe apenas 1 ação de conversão Primária para esta ação do mundo real. Se uma importação de key event do GA4 para o mesmo formulário também está como Primária, rebaixe uma para Secundária, ou os lances contam cada lead duas vezes (detalhes na Parte B abaixo).
7. **Defina expectativas.** Mesmo uma configuração perfeita do lado do navegador perde tipicamente 10–30% (dependendo do público) das conversões para bloqueadores de anúncios, limites de cookie do Safari e jornadas entre dispositivos (clicou no celular, converteu no notebook). Essa diferença é ambiental, não um bug. Veja `discrepancies.md`.

### Falhas comuns

Para qualquer coisa que dê errado depois da configuração (status travado em Unverified, datas de Tag inactive, contagem em dobro, consent mode matando conversões, remoção do gclid), percorra o catálogo de falhas da Parte B abaixo.

## Conversões por ligação: configuração do zero

Configuração guiada para negócios que vivem de telefone e rodam Google Ads. Cobre a escolha do tipo certo de conversão por ligação e a ligação dos dois caminhos nativos de chamadas do Google (**Calls from ads** e **Website call conversions**). A configuração de formulários e agendamentos está na Parte A acima; os uploads offline de CRM e de registro de chamadas estão na Categoria G da Parte B e em `server-side.md`.

### Escolha o caminho certo de conversão por ligação

Negócios que vivem de telefone têm cinco opções distintas. Escolha pelo que você realmente quer que o Google Ads otimize e seja explícito sobre o que cada uma mede:

| Opção | O que conta | Custo e escopo | Quando usar |
|---|---|---|---|
| **Clique em `tel:` (`phone_click`)** | Toques ou cliques em links `tel:` no site | Grátis, do lado do navegador, funciona em todo país | Linha de base quando números de encaminhamento ou rastreadores de chamadas não estão disponíveis, ou como sinal de intenção **Secundário**. **Não é rastreamento de chamadas atendidas** |
| **Calls from ads** (número de encaminhamento do Google nos assets de anúncio) | Ligações feitas diretamente de assets de chamada, assets de local ou anúncios de chamada que atendem a uma duração mínima | Grátis no Google Ads (apenas países elegíveis); apenas tráfego do Google Ads | Ative sempre ao rodar assets de chamada ou de local, para que as ligações a partir da SERP sejam medidas junto com as do site |
| **Website call conversions** (troca de número do Google) | Ligações para um número de encaminhamento do Google trocado dinamicamente após um clique em anúncio do Google que atendem a uma duração mínima | Grátis no Google Ads (apenas países elegíveis); apenas tráfego do Google Ads; apenas números em texto simples | Caminho gratuito padrão de chamadas atendidas para negócios locais só de Google Ads em um site elegível |
| **Rastreador de chamadas de terceiros** (CallRail, CallTrackingMetrics, Invoca, WhatConverts) | Chamadas atendidas, gravações, duração da chamada e qualificação em Google Ads, Meta, orgânico e direto, via inserção dinâmica de número (DNI) | Plano mensal pago mais uso de número/minutos | Quando importam a atribuição entre canais que não são do Google, gravações de chamadas, IVR/whisper, ou regiões sem números de encaminhamento do Google |
| **Importação offline de chamadas atendidas ou agendadas** | Chamadas qualificadas, serviços agendados ou negócios fechados enviados de volta de um CRM ou de um registro de chamadas | US$ 0 pela Data Manager API do Google (ou ferramentas de sincronização pagas em `server-side.md`); precisa de `gclid` ou de captura normalizada do telefone/e-mail do lead. O **Calls via uploads** do próprio Google casa pelo número de quem ligou e pelo horário de início da chamada (precisa de números de encaminhamento do Google, sem gclid) e não está disponível na categoria **Phone call lead** | Quando os lances devem otimizar chamadas agendadas/qualificadas em vez de cada toque de 60 segundos, ou ao combinar com um rastreador de terceiros |

**Regras para `../assets/snippets/phone-click.js` (o detector de cliques em `tel:`):**
- O `phone-click.js` mede **intenção de ligar** (alguém tocou ou clicou em um link `tel:`), não uma chamada atendida. No desktop especialmente, muitos cliques nunca discam; no celular, os visitantes podem tocar e cancelar.
- Use o `phone-click.js` via `../assets/gtm-recipes/README.md` (`build_recipe.py --tool phone-click --send google-ads --conversion-id {id} --conversion-label {label}`) ou o fluxo Caminho A/B da Parte A quando não houver caminho de número de encaminhamento ou rastreador de chamadas, e diga claramente ao usuário que ele conta intenção, não chamadas atendidas. (Observe a regra de PII em `../assets/snippets/README.md`: retire `phone_number` e `link_text` do push se a página mostra números de atendente específicos por visitante.)
- **Substitua-o ou rebaixe-o quando o rastreamento real de chamadas entrar no ar.** Assim que Website call conversions, um rastreador de terceiros ou importações offline de chamadas estiverem ativos para o mesmo número de telefone, remova a ação de clique em `tel:` ou rebaixe-a para **Secundária**, para que o Smart Bidding não conte uma mesma pessoa duas vezes (uma pelo toque e outra pela chamada).
- **Combine Calls from ads com Website call conversions.** Elas cobrem superfícies diferentes (ligar a partir do anúncio vs. ligar no site) e não se sobrepõem.

### Antes de começar (conversões por ligação)

Faça uma pré-checagem de duplicatas e conflitos antes de mexer nas tags:
1. Confira o código-fonte da página e o contêiner do GTM em busca de tags `AW-` existentes, snippets `phone_conversion_number`, tags "Google Ads Calls from Website Conversion" do GTM e qualquer script de DNI de terceiros (CallRail, CallTrackingMetrics, Invoca, WhatConverts etc.). Nunca rode dois scripts de troca de número sobre o mesmo telefone exibido.
2. Confira **Goals > Conversions > Summary** em busca de ações de Phone calls existentes ou de uma ação Primária de clique em `tel:`, para não criar uma meta Primária duplicada.
3. Confirme que o negócio está em um país onde existem números de encaminhamento do Google e colete o texto exato do número de telefone como exibido no site (cabeçalho, rodapé, hero e página de contato).

### Caminho 1: Calls from ads (assets de chamada e de local no nível do anúncio)

Estado final: o Call reporting no nível da conta está ligado, e uma única ação Primária "Calls from ads" filtra desligamentos curtos por número errado. Nenhum código no site é necessário.

**Passo 1 - Ative o Call reporting no nível da conta**
- **Objetivo.** Deixar o Google Ads atribuir números de encaminhamento do Google a assets de chamada, assets de local e anúncios de chamada para poder medir a duração da chamada.
- **Faça isto.** Peça ao usuário que entre no Google Ads, clique no ícone **Admin**, abra **Account settings**, expanda **Call reporting**, defina como **On** e clique em **Save**. Peça que confirme que o **Call reporting** continua **On** e anote o país do negócio.
- **Espere ver.** O Call reporting aparece como **On** em Account settings.
- **Em caso de erro.** Se o Call reporting não estiver disponível ou os números de encaminhamento do Google não forem suportados no país de destino, o Google não consegue rastrear a duração das chamadas vindas dos anúncios. Use o `phone-click.js` para a intenção de `tel:` no site, um rastreador de chamadas de terceiros ou importações offline de chamadas.

**Passo 2 - Crie ou verifique a ação de conversão Calls from ads**
- **Objetivo.** Ter uma ação de conversão ativa medindo as chamadas dos anúncios com uma duração mínima adequada.
- **Faça isto.** Peça ao usuário que abra **Goals** > **Conversions** > **Summary**. Primeiro verifique se já existe uma ação "Calls from ads" ativa. Se não, clique em **+ Create conversion action**, escolha **Conversions from phone calls**, escolha uma categoria, clique em **+ Create conversion** e escolha **Calls from ads**. Defina a categoria como **Phone call lead** (ou **Contact**), dê um nome claro (por exemplo `Calls from ads (60s+)`), defina **Count** como **One**, defina **Call length** como o mínimo de segundos que qualifica uma consulta real (padrão **60** segundos; reduza para 30 s só se agendamentos rápidos terminam antes, ou suba para 90-120 s em categorias ruidosas), defina **Primary** se os lances devem otimizar por chamadas e salve. Peça ao usuário que reporte de volta o **Status**, a configuração **Primary/Secondary** e o **Call length** da ação.
- **Espere ver.** A ação aparece em Summary como Enabled (nenhum passo de configuração de tag do site é mostrado para Calls from ads).
- **Em caso de erro.** Se já existir uma ação padrão Calls from ads, edite as configurações dela em vez de criar uma segunda. Confirme que as campanhas com assets de chamada ou de local incluem esta meta de conversão (e não uma meta personalizada que a exclua).

### Caminho 2: Website call conversions (troca de número no site)

Estado final: os visitantes que chegam de um anúncio do Google veem no site um número de encaminhamento do Google trocado dinamicamente, e as chamadas que atendem à duração mínima são registradas no Google Ads. O usuário faz o Passo 1 no Google Ads e reporta 3 valores de volta (Conversion ID, Conversion Label, número de telefone exatamente como exibido); o agente ou o usuário faz o Passo 2 e o Passo 3.

**Passo 1 - Crie a ação de conversão Website call no Google Ads**
- **Objetivo.** Criar a ação de conversão e coletar o Conversion ID, o Conversion Label e o número de telefone exato exibido.
- **Faça isto.** Confirme que o **Call reporting** está **On** (Caminho 1, Passo 1). Depois peça ao usuário que vá a **Goals** > **Conversions** > **Summary**, clique em **+ Create conversion action**, escolha **Conversions from phone calls**, escolha uma categoria, clique em **+ Create conversion**, escolha **Calls from website visits** e selecione **Someone calls a number shown on my website**. Esta ação também precisa de um **call asset** vinculado no nível da conta, da campanha ou do grupo de anúncios. Defina a categoria (**Phone call lead** ou **Contact**), o nome (por exemplo `Website calls (60s+)`), **Count** como **One**, **Call length** (padrão **60** segundos) e informe o **Phone number** e o **Destination number** correspondentes ao número do negócio no site. Salve, role até **Tag setup**, abra **Use Google Tag Manager** (ou **Install the tag yourself**) e reporte de volta:
  1. **Conversion ID** (dígitos depois de `AW-`)
  2. **Conversion Label**
  3. A **string exata do número de telefone exibido** no site (formatação, espaços, parênteses, hífens)
- **Espere ver.** A nova ação fica em Summary com o status **Unverified** até que a tag rode no site.
- **Em caso de erro.** Se **Calls from website visits** não puder usar um número de encaminhamento, confira se o Call reporting está On e se o país é suportado. A tag padrão rastreia **um número por página**. Se uma página mostra vários números (por filial ou local), instale a tag você mesmo com uma configuração por número; `phone_conversion_css_class` apenas marca quais elementos mostram um número, não adiciona números.

**Passo 2 - Instale a tag de troca de número no site**

Escolha o GTM se o site já roda um contêiner `GTM-`, ou o `gtag.js` se não roda. Nunca instale os dois. Garanta que o auto-tagging esteja **On** (Passo 9 na Parte A acima) em qualquer caminho, porque o Google só troca o número quando detecta um clique em anúncio (`gclid` / `_gcl_aw`).

*Opção A, com Google Tag Manager:*
- **Objetivo.** Disparar a tag de troca de número do Google junto com o Conversion Linker sem colar scripts brutos no site.
- **Faça isto.** No GTM, crie uma tag **Google Ads Calls from Website Conversion**. Preencha **Displayed Phone Number to Replace** com a string exata visível na página, em formato nacional e sem `+` à frente (caractere por caractere, incluindo espaços, colchetes ou hífens, ou use a opção de seletor CSS se a formatação varia entre locais), o **Conversion ID** e o **Conversion Label**. Defina o gatilho como **All Pages** (ou todas as páginas que exibem o número). Confirme que uma tag **Conversion Linker** está presente e disparando em **All Pages**. Faça o Preview no Tag Assistant, depois **Submit** e **Publish**.
- **Espere ver.** O Tag Assistant mostra tanto o **Conversion Linker** quanto o **Google Ads Calls from Website Conversion** disparando no carregamento da página.

*Opção B, sem Google Tag Manager (`gtag.js`):*
- **Objetivo.** Carregar a Google tag uma vez e anexar a configuração `phone_conversion_number` no `<head>`.
- **Faça isto.** Garanta que a Google tag base (`gtag.js` para `AW-XXXXXXXXX`) esteja presente no `<head>` uma única vez (se o Caminho B da Parte A já a instalou, não cole um segundo script base), depois adicione o snippet de configuração do telefone logo após `gtag('config', 'AW-XXXXXXXXX');`:

```html
<script>
  gtag('config', 'AW-XXXXXXXXX/YYYYYYYYYYY', {
    'phone_conversion_number': '1-650-555-5555'
  });
</script>
```

Substitua `AW-XXXXXXXXX` por `AW-` mais o Conversion ID, `YYYYYYYYYYY` pelo Conversion Label e `'1-650-555-5555'` pela string exata do telefone exibida no HTML da página (ou informe `'phone_conversion_css_class'` se vários formatos compartilham uma classe).
- **Espere ver.** O número de telefone no HTML da página é texto simples contínuo (o snippet padrão troca apenas o texto visível; em links de clique para ligar no celular, atualize também o href `tel:` com um `phone_conversion_callback`, conforme o exemplo do Google, ou os toques discarão o número do negócio e a chamada não será contada) e corresponde exatamente a `'phone_conversion_number'`.
- **Em caso de erro.** Não combine esta tag com um script de DNI de terceiros (CallRail, CallTrackingMetrics, Invoca, WhatConverts) no mesmo número de telefone. Escolha um único responsável pela troca; se um rastreador de terceiros é o dono da troca, use importações offline de chamadas (Categoria G e `server-side.md`).

**Passo 3 - Verifique a troca e a chegada da conversão**
- **Objetivo.** Provar que a troca funciona no navegador sem desperdiçar verba de anúncios, e depois confirmar a chegada ao vivo no Google Ads.
- **Faça isto.**
  1. **Rode o teste Force com `#google-wcc-debug`.** Abra a página no ar com `#google-wcc-debug` anexado à URL (por exemplo `https://example.com/contact#google-wcc-debug`) numa janela anônima com bloqueadores de anúncios desligados. Uma pequena caixa de depuração do Google aparece no canto inferior esquerdo; clique em **Force** e verifique se toda ocorrência do número de telefone na página (cabeçalho, rodapé, corpo, barra fixa mobile) é trocada por um placeholder de teste do Google (como `(999) 999-9999` ou `999-999-9999`).
  2. **Confira o Tag Assistant.** Conecte `tagassistant.google.com` e confirme que a tag Website Call Conversion / `gtag('config', 'AW-.../...')` e o Conversion Linker foram ambos executados.
  3. **Verifique o status da conta ao vivo e o atraso.** Números de encaminhamento reais do Google só aparecem em visitas genuínas vindas de cliques em anúncio (não em visitas diretas), e as conversões só são registradas quando as chamadas passam da duração mínima. Em **Goals > Conversions > Summary**, espere que **Unverified** passe para **No recent conversions** ou **Recording conversions** em até 48 horas de tráfego de anúncios com tag, e aplique a regra do atraso de relatório de 3 dias antes de julgar os totais.
  4. **Confirme que não há contagem em dobro.** Verifique se qualquer ação de clique em `tel:` (`phone_click`) para o mesmo número foi removida ou definida como **Secondary**.
- **Espere ver.** Clicar em **Force** no `#google-wcc-debug` atualiza o número exibido em toda a página. Confira também o href de cada link de clique para ligar, não só o texto.
- **Em caso de erro.** Se **Force** deixa o número inalterado, confira a Categoria H abaixo (números em imagem/SVG, tags HTML divididas, divergências de formato, cache/CSP ou um rastreador de chamadas de terceiros sobrescrevendo o DOM).

## Parte B: referência de diagnóstico

Compilado em agosto de 2026 a partir da documentação de ajuda do Google Ads, blogs de praticantes (Analytics Mania, Adalysis, Adnan Agic, PPC Land, Cometly, TagFly, Elevar, ConversionTracking.io) e threads de comunidade.

**Assets de correção.** Os passos de configuração do zero estão na Parte A acima. Gatilhos ausentes ou errados geralmente são corrigidos pelos assets testados desta skill: `../assets/snippets/`, `../assets/gtm-recipes/`, mesclados e com IDs injetados por `../scripts/build_recipe.py`.

### Parte B.1: Superfícies de diagnóstico (confira estas primeiro, nesta ordem)

### 1.1 Status da ação de conversão - Goals > Conversions > Summary

A coluna "Status" por ação de conversão é o sinal de diagnóstico de maior valor:

| Status | Significado | Implicação |
|---|---|---|
| **Unverified** | O Google nunca viu a tag disparar para esta ação. Normal por algumas horas (até 48 h) após a configuração; se persistir por dias, a tag nunca foi instalada, tem o ID/label errado ou dispara em uma página que ninguém visita | Configuração quebrada: a tag nunca disparou nem uma vez |
| **Recording conversions** | Tag vista e conversões registradas nos últimos 7 dias | Saudável |
| **No recent conversions** | A tag FOI detectada, mas zero conversões nos últimos 7 dias | A tag funciona; ou não houve conversões de fato, ou o volume é baixo, ou a página do event snippet está inacessível. Não necessariamente quebrado |
| **Tag inactive** / **Inactive** | O Google não vê mais a tag E não há conversões em 7 dias. A UI mostra a data da última detecção e a da última conversão | A tag foi removida/quebrada em uma data específica: correlacione com redesenhos do site, publicações no GTM, atualizações de plugin |
| **Needs attention** | Ativa, mas com erros (comumente problemas de dados de enhanced conversions) | Parcialmente funcionando; abra Diagnostics |
| **Removed** | Ação de conversão excluída/desativada na conta | Reative a ação |

**Mais três status que a tabela acima não traz.** Colhidos da própria documentação de status do Google, e cada um significa algo diferente dos quatro acima:

- **Misconfigured.** As conversões pararam de ser registradas *por completo* por causa de um erro de configuração ou de uma tag quebrada. É o status mais urgente que existe e não é o mesmo que Unverified: Unverified significa nunca vista, Misconfigured significa que funcionava e agora não funciona.
- **Awaiting conversions.** Nenhuma conversão em 7 dias, esperado quando a ação foi criada há menos de 48 horas, as campanhas estão pausadas ou o tráfego é baixo demais para produzir uma. Não diagnostique um problema de tag a partir disto sem antes checar se as campanhas sequer estão rodando.
- **Removed (deleted or archived).** Distinto da linha "Removed" desativada acima: a ação foi excluída ou arquivada manualmente. Nada está quebrado; alguém fez isso de propósito, possivelmente uma agência anterior. Pergunte antes de recriá-la.

Separadamente, o Tag Diagnostics classifica as tags como **excellent / good / needs attention / urgent**, e existem três relatórios de diagnóstico distintos de enhanced conversions (web tag, web API e leads). Um usuário dizendo "o diagnóstico diz que há um problema" pode estar se referindo a qualquer um deles, então pergunte a qual tela ele está olhando antes de interpretá-la.

A **data da última detecção** em Tag inactive data a quebra: pergunte "o que mudou no site/GTM/plugins nessa data?"

### 1.2 Fluxo Troubleshoot embutido / Tag Assistant
Passar o mouse sobre um status "Unverified"/"Tag inactive"/"Needs attention" mostra um link **Troubleshoot** que lança o Google Tag Assistant (tagassistant.google.com).

### 1.3 Aba Diagnostics (enhanced conversions)
Goals > Summary > Diagnostics: classifica como Excellent / Good / Needs attention / No recent data / Urgent, mais alertas (campos de user_data ausentes, erros de formatação, taxa de match baixa).

### 1.4 Configuração de auto-tagging
Admin > Account settings > Auto-tagging: precisa estar ON para a atribuição por gclid e para qualquer importação offline/CRM.

### 1.5 Outras superfícies no nível da conta
- "Maintain your Google tag": mostra o aviso "Website redirects are losing click data"
- Configurações da ação de conversão: contagem (One/Every), janela de clique (padrão 30 d), modelo de atribuição, Primary/Secondary
- Segment > Conversions > Conversion action nas tabelas de campanha: revela QUAL ação gerou os números (pega a contagem em dobro)
- Colunas "by conv. time": as conversões são, de outra forma, reportadas pela data do clique, não pela data da conversão

### Parte B.2: Anatomia das tags

### 2.1 Google tag (gtag.js)
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXXX');
</script>
```
IDs: `AW-` Google Ads, `G-` GA4, `GTM-` contêiner, `DC-` Floodlight. Uma página só com `G-`/`GTM-` ainda pode funcionar se as conversões do Ads rodam pelo GTM: confira o conteúdo do contêiner antes de declarar ausente.

### 2.2 Event snippet
```html
gtag('event', 'conversion', {'send_to': 'AW-XXXXXXXXXX/AbCdEfGhIj0123456789', 'value': 0.0, 'currency': 'USD'});
```
`send_to` = `AW-CONVERSION_ID/CONVERSION_LABEL`. O Google oferece as variantes "page load" (página de agradecimento) ou "click" (`gtag_report_conversion(url)`).

### 2.3 Padrão do GTM
Snippet `GTM-XXXXXXX` no head + iframe noscript. Dentro: uma tag Google Ads Conversion Tracking (ID + Label) mais uma tag Conversion Linker em All Pages.

### 2.4 Requisições de rede que provam que uma conversão disparou
- Ping clássico: `googleadservices.com/pagead/conversion/{ID}/?...label={LABEL}`
- Caminhos com consentimento: `google.com/pagead/1p-conversion/...` e `.../ccm/collect`
- O parâmetro `gcs` codifica o consentimento (`G111` concedido, `G100` negado); `gcd` = estado do Consent Mode v2. `gcs=G100` no ping = conversão modelada no máximo, não registrada.

### 2.5 Ciclo de vida do gclid
1. O auto-tagging anexa `?gclid=` no momento do clique (contextos iOS/privacidade usam `gbraid`/`wbraid`)
2. O gclid precisa sobreviver a todo redirecionamento até a página com tag
3. A Google tag / Conversion Linker o armazena em cookies first-party: `_gcl_aw` (gclid), `_gcl_gb` (wbraid/gbraid), `_gcl_dc` (dclid). O Linker precisa disparar em TODAS as páginas, antes das tags de conversão.
4. O event snippet lê o cookie e o envia com o ping
5. O Google guarda o gclid por 90 dias; importações offline que referenciam cliques mais antigos falham. A conversão precisa cair dentro da janela de clique da ação (padrão 30 d).

Teste da cadeia: visite `landingpage?gclid=TEST123` → confirme que sobrevive aos redirecionamentos → confira nos cookies se `_gcl_aw` contém TEST123 → envie o formulário → procure o ping de conversão no Network.

### Parte B.3: Catálogo de falhas

### Categoria A - Tag ausente ou nunca disparando
- **A1. Tag nunca instalada / páginas erradas** (MUITO COMUM): status travado em Unverified; gasto com zero conversões desde sempre. Confira o código-fonte da página de destino E da de agradecimento em busca de `AW-`/`GTM-`.
- **A2. Tag removida em redesenho/migração/atualização de tema ou plugin** (MUITO COMUM): estava Recording, agora Tag inactive; as conversões estagnam em uma data. Correlacione a data da última detecção com os deploys.
- **A3. Alterações do GTM nunca publicadas** (MUITO COMUM): as tags existem apenas em um rascunho de workspace não publicado. Confira as Versions do GTM.
- **A4. Conversion ID ou Label errado** (COMUM): o GTM Preview mostra a tag disparando, o Ads não registra nada. Compare os valores do GTM com o Tag setup da ação caractere por caractere.
- **A5. Tag da conta errada / confusão de MCC** (OCASIONAL, específico de agências): as conversões caem na conta de uma agência anterior, ou o rastreamento entre contas do MCC entra em conflito. Compare o ID AW- na página com o ID de rastreamento de conversão da conta.
- **A6. Camadas de desempenho/cache bloqueando a tag** (OCASIONAL): Rocket Loader/APO do Cloudflare, JS-delay do WP Rocket, bloqueios de CSP. Erros no console; nenhuma requisição para googletagmanager.com.

### Categoria B - A tag dispara, mas o momento da conversão é perdido (o coração das auditorias de geração de leads)
- **B1. O gatilho Form Submission do GTM não dispara** (MUITO COMUM): formulários AJAX sem eventos de envio padrão, validação/condições mal configuradas, dataLayer quebrado. Correção: pageview de agradecimento, Element Visibility na mensagem de sucesso, callback da plataforma ou push no dataLayer.
- **B2. Formulário em iframe de origem cruzada** (MUITO COMUM): Typeform, Calendly, HubSpot, Jotform. O GTM da página-mãe não vê os envios; o iframe não vê o `_gcl_aw` da página-mãe. Correção: listeners de postMessage, redirecionamento do provedor para um agradecimento first-party, ou captura do gclid em um campo oculto + importação server-side.
- **B3. A conversão dispara numa página que redireciona antes de o ping terminar** (COMUM): o navegador mata a requisição em andamento. Correção: disparo na página de agradecimento ou o callback do gtag_report_conversion.
- **B4. URL da página de agradecimento mudou / gatilho divergente** (MUITO COMUM): o gatilho corresponde a `/thank-you`, a página virou `/thanks`; barra final ou query string quebrando condições "equals".
- **B5. Nenhuma página de agradecimento, mensagem de sucesso inline** (COMUM): é preciso um gatilho Element Visibility ou um callback do provedor.
- **B6. Contagem excessiva: página errada / por pageview / implementação dupla** (COMUM): snippet em todas as páginas; recarregar o agradecimento recontabiliza (Count=Every); gtag no código fixo E tag do GTM disparando juntos; tag de site E key event do GA4 importado ambos Primários.

### Categoria C - Cadeia de click ID / atribuição quebrada
- **C1. Auto-tagging desativado** (COMUM): tag verificada, conversões próximas de zero; sem gclid nas URLs de destino; o GA4 mostra o tráfego do Ads como orgânico.
- **C2. gclid removido por redirecionamentos** (MUITO COMUM, invisível): http→https, não-www→www, barra final, redirecionamentos geográficos, encurtadores. Teste: `curl -IL "https://landingpage?gclid=TEST123"` e observe cada salto. Correção: URLs finais nos anúncios, ou encaminhar as query strings (Apache QSA, Nginx `$is_args$args`).
- **C3. Conversion Linker ausente** (COMUM em configurações de GTM): sem cookie `_gcl_aw`; subcontagem forte, especialmente no Safari.
- **C4. Jornada entre domínios** (COMUM): `_gcl_aw` limitado ao primeiro domínio. Correção: cross-domain linking do Linker ou passar o gclid na URL.
- **C5. gclid alterado** (RARO): CMS/scripts põem em minúsculas ou truncam o gclid: o Google o trata como um ID diferente.
- **C6. Nenhum clique em anúncio no caminho de teste** (falso alarme COMUM): conversões de site só contam depois de um clique em anúncio. Envios de teste diretos nunca aparecem no Ads.

### Categoria D - Consentimento e privacidade
- **D1. Consent Mode mal configurado** (MUITO COMUM no EEE/Reino Unido): as conversões caem 30-90% após a instalação da CMP; a CMP nunca muda ad_storage/ad_user_data para granted. Confirme: aba Consent do Tag Assistant; `gcs=G100` persistindo após aceitar. Desde março de 2024 o Google exige ad_user_data/ad_personalization para o EEE; uma fiscalização mais rígida a partir de julho de 2025 é amplamente relatada (não é um anúncio formal do Google).
- **D2. Tráfego com consentimento negado + lacunas de modelagem**: conversões negadas descartadas ou modeladas; o Ads e o GA4 modelam de forma independente. A URL passthrough (`url_passthrough: true`) recupera parcialmente.
- **D3. Perda de base por bloqueadores de anúncios / ITP** (SEMPRE PRESENTE): tipicamente 10–30% nunca são rastreados no cliente, dependendo do público. Mitigue com enhanced conversions / server-side.

### Categoria E - Configuração da conta
- **E1. Ação definida como Secundária** (confusão MUITO COMUM): só conta em "All conversions", não em "Conversions"; não alimenta o Smart Bidding. Inverso: duas Primárias para o mesmo evento = contagem em dobro.
- **E2. Janela de conversão curta demais / atraso mal interpretado** (COMUM): conversões lançadas retroativamente na data do clique; os dias recentes se preenchem retroativamente; processamento de horas a 72 h (gbraid/wbraid); importações do GA4 +1-2 dias. Não julgue os últimos 3 dias.
- **E3. Count Every vs One** (COMUM): leads devem ser One.
- **E4. Exclusões de meta no nível da campanha**: a campanha usa metas personalizadas que excluem a ação.

### Categoria F - Conversões importadas do GA4
- **F1. Key event do GA4 não importado** (MUITO COMUM): não marcado como Key event, nunca importado, contas não vinculadas ou compartilhamento de dados desativado. A importação só conta daí em diante.
- **F2. Números do GA4 vs Ads "não batem"** (CONSTANTE, não é um bug): data do clique vs data do evento, contagem em dobro quando ambos são Primários, modelos de atribuição diferentes, o Ads conta view-through/entre dispositivos, modelagem de consentimento separada, atraso, fuso horário. Uma divergência de 10-30% é normal. Escolha UMA fonte da verdade por ação; rebaixe a outra para Secundária.

### Categoria G - Importações offline / CRM e enhanced conversions
- **G1. Erros de upload**: "identifiers too old" (gclid de 90 d), "click too recent" (espere ~6 h), "invalid conversion time" (bugs de fuso horário), "unknown click" (gclid malformado, deformado pelo Excel, conta errada, auto-tagging desligado no momento do clique), "conversion action not found" (a fonte deve ser Import from clicks), dados de usuário sem hash ou mal formatados (e-mails em minúsculas, telefones em E.164, SHA-256).
- **G2. gclid nunca capturado no CRM** (falha raiz MUITO COMUM): sem campo oculto, ou lê apenas a URL (perdido em jornadas de várias páginas: leia do cookie `_gcl_aw`), formulários de várias etapas que o perdem.
- **G3. Enhanced conversions (web) sem fornecer user_data** (COMUM): EC ativado mas sem mapeamento de user_data; seletores CSS quebrados; erros de formato. Verifique se o Tag Assistant mostra `em`/`pn` em hash no ping.
- **G4. Enhanced conversions for leads mal configurado** (COMUM): a tag deve capturar e-mail/telefone em hash no envio; faça upload depois dos mesmos identificadores normalizados; pontos de falha: termos não aceitos, fonte de ação errada, uploads não normalizados.
- **G5. Lead form assets (hospedados pelo Google)**: as conversões são contadas nativamente; os leads ficam no Ads por 30 dias, a menos que um webhook/integração com CRM os entregue. As tags de site são irrelevantes para eles.

### Categoria H - Conversões por ligação
- **H1. Número de telefone não trocado: divergência de formato, marcação dividida ou imagem/SVG** (MUITO COMUM): o script de chamadas do site do Google varre o DOM em busca de uma correspondência exata de texto com `phone_conversion_number`. Ele falha em silêncio quando o número é uma imagem ou SVG, é formatado de forma inconsistente entre cabeçalho/rodapé/barra mobile (por exemplo `(650) 555-5555` na página vs `1-650-555-5555` na tag) ou está dividido entre tags HTML aninhadas (`<span>(650)</span> <span>555-5555</span>`). Teste abrindo a URL com `#google-wcc-debug` e clicando em **Force**. Correção: renderize texto simples contínuo correspondente à string da tag caractere por caractere (o href de um link `tel:` só é trocado com um `phone_conversion_callback`) ou mire uma classe CSS compartilhada via `phone_conversion_css_class`.
- **H2. Conflito com rastreador de chamadas de terceiros (trocas de número concorrentes)** (COMUM): um script de inserção dinâmica de número (DNI) de terceiros (CallRail, CallTrackingMetrics, Invoca, WhatConverts) troca o número da página antes de o script do Google rodar, de modo que o Google não encontra o número original, ou sobrescreve depois o número de encaminhamento do Google. O Google Ads fica Unverified ou mostra zero chamadas de site enquanto o rastreador registra chamadas. Correção: mantenha um único responsável pela troca por número de telefone. Ou importe as chamadas qualificadas do rastreador / CRM para o Google Ads (Categoria G) e remova a tag de chamadas do site do Google, ou desative o DNI de terceiros no tráfego do Google Ads se usar números de encaminhamento do Google.
- **H3. Filtro de duração mínima de chamada incompatível com as consultas reais** (COMUM): o padrão é 60 segundos. Negócios em que recepcionistas agendam ou despacham em 30 a 45 segundos perdem conversões válidas para o limite; por outro lado, um limite de 5 a 15 segundos conta números errados, desligamentos e abandonos de IVR como leads. Confira as distribuições de duração das chamadas no Google Ads ou no rastreador e ajuste a duração mínima às durações reais de chamadas qualificadas.
- **H4. Auto-tagging desligado, Conversion Linker ausente ou gclid removido** (COMUM): o Google só troca o número de telefone do site quando a visita carrega atribuição de clique do Google Ads (`gclid` / `_gcl_aw`). Visitantes diretos e cliques em anúncios cujo `gclid` foi removido por redirecionamentos (C2) ou perdido porque o Conversion Linker está ausente (C3) veem o número estático e nunca registram uma chamada de site. Rode a checagem `?gclid=TEST123` + `_gcl_aw` antes de presumir que o snippet de chamadas está quebrado.
- **H5. Rastreamento de cliques em `tel:` confundido com chamadas atendidas ou contado em dobro** (MUITO COMUM): o `phone-click.js` (ou um gatilho de clique em `tel:` do GTM) conta intenção (o toque), incluindo cliques no desktop sem discador e ligações não atendidas. Se uma ação de clique em `tel:` e uma Website call conversion (ou importação de rastreador de chamadas) estão ambas como **Primary**, uma ligação registra duas conversões. Correção: remova a ação de clique em `tel:` ou rebaixe-a para **Secondary** assim que o rastreamento de chamadas atendidas estiver ativo.
- **H6. Call reporting da conta desligado, país inelegível ou divergência de asset de anúncio** (OCASIONAL): **Calls from ads** fica em zero quando o **Call reporting** está desligado em `Admin > Account settings`, quando o país do negócio não suporta números de encaminhamento do Google, ou quando assets de chamada/local são reprovados ou excluídos pelas metas de conversão da campanha (E4). Confira o Call reporting, a elegibilidade do país, a aprovação dos assets e as metas da campanha.
- **H7. Negação do Consent Mode, bloqueadores de anúncios ou timing de rota em SPA** (COMUM): quando o Consent Mode mantém `ad_storage` negado ou um bloqueador impede o `gtag.js`/`gtm.js` de carregar, o script de troca nunca roda e os visitantes discam o número estático. Em single-page apps (React, Next.js), um número de telefone renderizado numa rota posterior do cliente ou num componente carregado sob demanda depois do carregamento inicial da página pode escapar de uma tag só de Pageview; dispare de novo a tag de chamadas do site em History Change ou depois que o componente for montado.

### Parte B.4: Prevalência ranqueada
1. A tag/gatilho nunca dispara no fluxo real do formulário (B1/B2/B4)
2. Tag removida ou GTM não publicado após mudanças no site (A2/A3)
3. Secundária vs Primária / leitura errada de colunas (E1)
4. Consent Mode mal configurado após a CMP (D1)
5. Cadeia do gclid quebrada (C1-C3)
6. ID/label errado ou conta errada (A4/A5)
7. Confusão com importação do GA4 e pânico por divergência (F1/F2)
8. Leituras erradas de timing (E2)
9. Contagem duplicada (B6)
10. Falhas de importação offline/EC (G1-G4): volume menor, maior complexidade por caso

### Parte B.5: Ordem de auditoria sugerida
1. Primeiro a superfície da conta: status + datas da última detecção; Primary/Secondary; contagens; janelas; auto-tagging; metas das campanhas; Diagnostics; segmentar por ação
2. Correlação de datas: data da estagnação vs deploys/versões do GTM/instalações de CMP
3. Código-fonte da página: AW-/GTM- nas páginas de destino + agradecimento; duplicatas; padrões de consentimento
4. Percurso ao vivo: `?gclid=TEST` → sobrevivência ao redirecionamento → `_gcl_aw` → envio → ping de conversão + valor de gcs; Tag Assistant
5. Back-end de atribuição: vínculo/importação do GA4; captura de gclid no CRM; erros de upload; diagnósticos de EC
6. Só então concluir "o rastreamento está bom, a campanha é que simplesmente não está convertendo"

Fontes principais: support.google.com/google-ads (answers 7548399, 15629968, 13321563, 11956168, 15713840, 10989978), analyticsmania.com (28 reasons; form triggers; conversion linker), adalysis.com top-10 mistakes, adnanagic.com gclid redirects, ppc.land consent mode v2 enforcement, nicelookingdata.com GA4 vs Ads, conversiontracking.io iframes, cometly.com, tagfly.io, freak.marketing inactive tags, playhouse.digital gclid hidden field, pemavor.com offline imports.
