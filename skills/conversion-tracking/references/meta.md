# Meta

## Parte A: configuração do zero

Conteúdo:
1. Crie o dataset e obtenha o seu Pixel ID
2. Instale o código base (caminho do GTM ou colagem direta)
3. Dispare o evento Lead no momento da conversão
4. Teste com o Test Events
5. Event Match Quality e a Conversions API (o teto honesto)
6. Verificação e falhas comuns

Como usar este guia. Você geralmente não consegue entrar na conta da Meta do usuário, então os passos da conta de anúncios são guiados. Dê ao usuário os cliques exatos e peça que ele relate o que vê. Os passos do site e do GTM você muitas vezes consegue fazer sozinho, se tiver acesso.

Terminologia. A Meta renomeou o contêiner do pixel. O que antes era "um pixel" agora vive dentro de um dataset no Events Manager. A tag do site ainda se chama Meta Pixel e o ID funciona do mesmo jeito, então trate Dataset ID e Pixel ID como o mesmo número.

### 1. Crie o dataset

**Passo 1 - Abra o Events Manager**
- Objetivo. Levar o usuário à tela em que os datasets são criados e listados.
- Faça isto. Peça ao usuário que acesse business.facebook.com, clique em All tools no menu à esquerda e abra o Events Manager. Confirme que o portfólio de negócios correto está selecionado no canto superior esquerdo.
- Espere ver. Um painel Data sources, vazio ou listando datasets existentes. Peça ao usuário que leia os nomes e IDs de qualquer dataset que já esteja lá.
- Em caso de erro. Se ele cair em uma conta de anúncios pessoal sem portfólio de negócios, precisa usar a conta que é dona das campanhas de anúncios. Se já existe um dataset para este site, reutilize-o e pule o Passo 2. Criar um segundo dataset para o mesmo site divide os seus dados e convida instalações duplicadas.

**Passo 2 - Crie o dataset**
- Objetivo. Criar o contêiner que recebe os eventos e gera o Pixel ID.
- Faça isto. Clique no botão verde Connect data, escolha Web e clique em Connect. Dê ao dataset o nome do site (por exemplo "acme.com website") e conclua o fluxo de criação. Se a Meta perguntar se deve configurar "Conversions API and Meta Pixel" ou "Meta Pixel only", escolha Meta Pixel only por enquanto. Recuse quaisquer ofertas de integração com parceiros, já que você vai instalar o código diretamente.
- Espere ver. Um novo dataset em Data sources.
- Em caso de erro. Se o botão Connect data não aparece, o papel do usuário não tem permissão. Ele precisa de Manage access ao portfólio de negócios, ou um administrador pode criar o dataset por ele. Se o fluxo forçar uma tela de integração com parceiro, geralmente há um link de pular ou "do it manually" perto da parte de baixo.

**Passo 3 - Pegue o Pixel ID**
- Objetivo. Capturar o ID exato de que os snippets de código precisam.
- Faça isto. Abra o novo dataset e clique na aba Settings. Peça ao usuário que copie o Dataset ID e o cole de volta para você.
- Espere ver. Um número de 15 a 16 dígitos.
- Em caso de erro. Se o usuário cola um número curto ou algo com letras, copiou o campo errado (muitas vezes o ID do negócio). O Dataset ID fica no topo de Settings. Se existem 2 datasets, confirme para qual deles as campanhas de anúncios otimizam antes de ligar qualquer coisa.

### 2. Instale o código base

O código base carrega o script da Meta em todas as páginas e registra o PageView. Ele ainda não registra leads. Escolha 1 caminho de instalação, nunca os dois. Uma instalação dupla é a causa mais comum de eventos duplicados.

Este é o snippet base padrão. Substitua YOUR_PIXEL_ID (nos dois lugares) pelo ID do Passo 3.

```html
<!-- Código base do Meta Pixel -->
<script>
!function(f,b,e,v,n,t,s)
{if(f.fbq)return;n=f.fbq=function(){n.callMethod?
n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
n.queue=[];t=b.createElement(e);t.async=!0;
t.src=v;s=b.getElementsByTagName(e)[0];
s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');
fbq('init', 'YOUR_PIXEL_ID');
fbq('track', 'PageView');
</script>
<noscript><img height="1" width="1" style="display:none"
src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"
/></noscript>
```

**Passo 4 - Instale pelo GTM (Caminho A)**
- Objetivo. Carregar o código base em todas as páginas pelo Google Tag Manager.
- Faça isto. Em tagmanager.google.com, abra o contêiner do site. Clique em Tags, depois New. Dê o nome "Meta Pixel - Base Code". Escolha Tag Configuration, depois Custom HTML, e cole o snippet acima sem o bloco noscript (o GTM injeta com JavaScript, então a parte noscript não faz nada ali). Em Triggering escolha All Pages. Salve, depois clique em Submit e Publish.
- Espere ver. Uma nova versão publicada do contêiner listando a tag. Em qualquer página do site no ar, a aba Network do navegador mostra uma requisição para connect.facebook.net.
- Em caso de erro. O deslize clássico é salvar sem publicar. O GTM Preview mostrará a tag enquanto o site no ar fica em silêncio até que Submit seja clicado. O outro é um segundo código base já presente no tema do site ou em um plugin, o que depois aparece como "pixel activated multiple times" no Meta Ads Data Advisor (antes Pixel Helper). Mantenha exatamente 1.

**Passo 5 - Cole no head do site (Caminho B)**
- Objetivo. Carregar o código base em todo o site sem o GTM.
- Faça isto. Cole o snippet completo, incluindo o noscript, na área global de head do site usando a configuração de código personalizado da plataforma (por exemplo Site settings do Webflow em Custom code, WordPress por um plugin de snippet de cabeçalho, Site settings do Framer em Custom Code). Ele precisa carregar em todas as páginas, não só na do formulário.
- Espere ver. O código-fonte de qualquer página mostra fbq('init' com o ID correto, e a aba Network mostra o connect.facebook.net carregando.
- Em caso de erro. Código colado nas configurações de uma única página em vez da configuração do site inteiro significa que as páginas de agradecimento e outros pontos de entrada ficam sem rastreamento. Código colado no body funciona, mas dispara tarde e perde alguns eventos, então mova-o para o head se a plataforma permitir.

### 3. Dispare o evento Lead no momento da conversão

O código base sozinho não mede nada que importe. Você precisa que fbq('track', 'Lead') rode no momento exato em que um formulário é enviado.

Use o evento padrão Lead, não um nome personalizado. A Meta estaciona como bloqueados os nomes de eventos personalizados vistos pela primeira vez até que o dono da conta os aprove, e nomes personalizados precisam de uma camada extra de conversão personalizada antes que as campanhas possam otimizar por eles. O Lead funciona em qualquer lugar imediatamente. Este repositório distribui snippets de detecção que observam cada ferramenta de formulário e enviam um evento canônico de dataLayer no momento real do envio. Os nomes canônicos estão em ../assets/gtm-recipes/event-map.json e snippets/README.md. Por exemplo, o snippet do Typeform envia typeform_form_submitted. Instale primeiro o snippet de detecção ou a receita de GTM para a ferramenta de formulário do usuário e depois conecte esse evento à Meta com 1 dos 2 passos abaixo.

**Passo 6 - Com o GTM, um gatilho Custom Event mais uma tag Lead**
- Objetivo. Disparar o evento Lead sempre que o evento canônico de dataLayer aparecer.
- Faça isto. No GTM, clique em Triggers, depois New. Escolha Custom Event e defina o Event name como o evento canônico da ferramenta, por exemplo typeform_form_submitted (procure o seu em ../assets/gtm-recipes/event-map.json). Dê ao gatilho um nome correspondente. Depois clique em Tags, depois New, escolha Custom HTML e cole isto exatamente. Anexe o gatilho que você acabou de criar, salve, Submit e Publish.

```html
<script>
  fbq('track', 'Lead');
</script>
```

- Espere ver. No GTM Preview, um envio de formulário de teste mostra o evento canônico na linha do tempo à esquerda e a tag Lead listada em Tags Fired.
- Em caso de erro. Se o Preview mostra o evento mas a tag não dispara, o Event name do gatilho não corresponde à string do dataLayer caractere por caractere. Copie do event-map.json em vez de redigitar. Se o próprio evento nunca aparece no Preview, o snippet de detecção ou a receita não está instalado, ou a ferramenta de formulário foi identificada errado.

**Passo 7 - Sem o GTM: um pequeno observador de dataLayer**
- Objetivo. Disparar o evento Lead a partir de código simples quando o snippet de detecção envia o evento dele.
- Faça isto. Os snippets do repositório anunciam as conversões com dataLayer.push, então cole este wrapper no head do site depois do código base da Meta. Substitua o nome do evento pela ferramenta do usuário, de ../assets/gtm-recipes/event-map.json.

```html
<script>
(function () {
  var EVENT_NAME = 'typeform_form_submitted'; // o nome do evento da sua ferramenta

  window.dataLayer = window.dataLayer || [];
  var originalPush = window.dataLayer.push;
  window.dataLayer.push = function () {
    for (var i = 0; i < arguments.length; i++) {
      var entry = arguments[i];
      if (entry && entry.event === EVENT_NAME && typeof fbq === 'function') {
        fbq('track', 'Lead');
      }
    }
    return originalPush.apply(window.dataLayer, arguments);
  };
})();
</script>
```

- Espere ver. Num envio de teste, a aba Network mostra uma requisição para facebook.com/tr contendo ev=Lead.
- Em caso de erro. Se nada dispara, confira a ordem de carregamento. Este wrapper precisa rodar depois que o código base define o fbq e antes de o formulário ser enviado, então mantenha as 3 peças (código base, wrapper, snippet de detecção) no head. Se o Lead dispara duas vezes por envio, o site tem este wrapper e também uma tag do GTM fazendo o mesmo trabalho. Mantenha 1.

### 4. Teste com o Test Events

**Passo 8 - Rode um teste ao vivo**
- Objetivo. Ver os eventos chegarem à Meta em tempo real.
- Faça isto. Peça ao usuário que abra o Events Manager, abra o dataset e clique na aba Test events. Ele informa a URL da página com o formulário e clica no botão para abri-la. Nessa nova aba, ele envia uma entrada de teste no formulário. Opcionalmente, instale antes a extensão do Chrome Meta Ads Data Advisor, que adiciona um selo mostrando o que disparou na página.
- Espere ver. Uma linha de PageView aparece conforme a página carrega e depois uma linha de Lead em poucos segundos após o envio. Um Lead saudável mostra o Pixel ID correto, chega exatamente uma vez por envio e é marcado como recebido do navegador. O Meta Ads Data Advisor mostra 1 pixel com o ID certo e lista PageView e Lead.
- Em caso de erro. O PageView aparece mas o Lead nunca, o que significa que o momento da conversão não está ligado (revise o Passo 6 ou 7 e confirme que o snippet de detecção está instalado). Ou aparecem 2 linhas de Lead por envio, o que significa uma instalação dupla. Nada aparecer geralmente significa que o navegador de teste roda um bloqueador de anúncios ou que o banner de consentimento foi rejeitado em silêncio; teste de novo em uma janela normal e aceite o banner.

### 5. Event Match Quality e a Conversions API

O Event Match Quality (EMQ) é a nota de 1 a 10 da Meta para o quanto ela consegue casar cada evento com uma pessoa real. O usuário pode vê-lo abrindo o cartão do evento Lead no Events Manager e clicando em View details. As notas atualizam devagar, então conte de 24 a 48 horas após as mudanças.

Um Lead só de navegador como o construído acima tipicamente pontua de 3 a 5. Isso é esperado, não é quebra. Ele carrega apenas sinais de cookie e de navegador (os cookies _fbp e _fbc, IP, user agent) e nenhuma informação do cliente. (Essas notas são relatadas por praticantes, não publicadas pela Meta.) Elevar o EMQ exige enviar os dados reais do lead, como e-mail e telefone em hash, por advanced matching ou pela Conversions API. Ative primeiro o advanced matching automático no Events Manager (gratuito); a CAPI é o passo seguinte, com opções em `server-side.md`.

A Conversions API (CAPI) envia os mesmos eventos de servidor para servidor, algo que bloqueadores de anúncios e os limites de cookie do Safari não alcançam, e pode anexar os dados do cliente que elevam o EMQ. Uma regra importa acima de todas quando pixel e CAPI rodam juntos. Cada conversão do mundo real enviada pelos dois deve compartilhar o mesmo event_id e o mesmo event_name, porque a Meta deduplica apenas por esse par. IDs divergentes significam que cada lead conta duas vezes, e "lead" e "Lead" são nomes diferentes. Um par saudável mostra 1 linha marcada como Deduplicated no Test Events.

O limite honesto. Construir a CAPI por conta própria exige um servidor ou um fornecedor pago, um token de acesso, hash SHA-256 de dados normalizados do cliente e coordenação de event_id com o pixel. Isso está além de uma configuração de copiar e colar, então encaminhe essa decisão por server-side.md em vez de improvisá-la.

Defina expectativas de qualquer forma. Mesmo uma configuração do lado do navegador perfeitamente configurada perde tipicamente 10–30% (dependendo do público) das conversões para bloqueadores de anúncios, limites de cookie do Safari e jornadas entre dispositivos que o navegador não consegue ligar de volta ao clique do anúncio. Detalhes e magnitudes estão em discrepancies.md.

### Verificação

Rode todas as checagens que se aplicam. Todas são observáveis, sem adivinhação.

- O Test Events mostra exatamente 1 linha de Lead por envio de teste, nunca 0 e nunca 2.
- A aba Network do navegador mostra, no envio, uma requisição para facebook.com/tr com ev=Lead retornando status 2xx.
- O Meta Ads Data Advisor reporta exatamente 1 pixel, e o ID dele corresponde ao Dataset ID do Passo 3.
- Em 24 a 48 horas, a aba Overview do dataset mostra o evento Lead com contagem diferente de zero.
- No Ads Manager, o evento Lead pode ser selecionado como meta de conversão ao editar uma campanha.

### Falhas comuns

Quando qualquer checagem acima falhar, ou os eventos se comportarem de forma estranha depois da configuração, diagnostique pela Parte B deste arquivo (anatomia do pixel, o ciclo de vida do click ID e os modos de falha M1 a M12).

## Parte B: referência de diagnóstico

**Lendo a aba Diagnostics.** A Meta mostra aqui problemas que nem a Overview nem o Test Events vão mostrar. Dois comportamentos que vale conhecer antes de interpretar o que um usuário relata:

- **Os problemas saem de vista com o tempo.** Se a Meta não detecta de novo um problema no dia seguinte, ele passa de **Active** para **Previously detected**. Então "a aba de diagnósticos está limpa" não significa que o problema foi corrigido; pode significar apenas que ele ainda não foi visto de novo. Peça que ele confira também Previously detected.
- **A deduplicação falha por formatação, não só por IDs ausentes.** O navegador enviando `ord-123` enquanto o servidor envia `ord_123` é uma divergência, e uma diferença de maiúsculas e minúsculas também. O sintoma é de conversões dobradas com as duas fontes aparentemente configuradas corretamente, o que parece uma implementação bem-sucedida até o momento em que os números estão errados.

### Anatomia do pixel
- src do script: `connect.facebook.net/en_US/fbevents.js`
- Init: `fbq('init', '<id de 15-16 dígitos>')`; o advanced matching adiciona `{em:..., ph:...}` como segundo argumento
- Eventos: `fbq('track', 'Lead')` padrão; `fbq('trackCustom', 'X')`; pronto para dedup, adiciona um 4º argumento `{eventID: '...'}`
- Noscript: `facebook.com/tr?id=<pixel>&ev=PageView&noscript=1`
- Verdade de campo: requisição 2xx para `facebook.com/tr/?id=<pixel>&ev=<event>`
- Console: `typeof fbq === 'function'`

### Ciclo de vida do click ID
- `?fbclid=` anexado a todo clique em anúncio → o pixel grava o cookie first-party `_fbc` = `fb.1.<timestampMs>.<fbclid>` (90 d nominais). Só é criado se o pixel carrega na página de destino com o fbclid presente.
- `_fbp` = cookie de ID do navegador, definido na primeira visita (90 d).
- Quebradores da cadeia: o ITP do Safari limita cookies de JS a 7 dias, e a 24 HORAS em URLs que carregam parâmetros de rastreamento conhecidos como fbclid; bloqueadores de anúncios removem o fbclid; cadeias de redirecionamento perdem parâmetros de query; banners de consentimento bloqueando o pixel na página de destino = nenhum _fbc jamais.
- _fbc perdido = a conversão chega sem atribuição → aparece como orgânica; o ROAS é subreportado.

### Modos de falha
- **M1. Código base ausente/não carregando** (MUITO COMUM): nenhuma atividade no Events Manager. Confira no DOM `fbq`/`connect.facebook.net`; no Network, `/tr`.
- **M2. Pixel ID errado / Business Manager errado** (COMUM): o pixel dispara no dataset de outra pessoa (agência antiga). Compare `/tr?id=` com Events Manager > Data Sources.
- **M3. CMP bloqueando o pixel** (MUITO COMUM na UE/Reino Unido): funciona quando você testa (você aceitou), mas o volume em produção é uma fração do tráfego. Teste em aba anônima sem aceitar.
- **M4. O evento Lead nunca dispara no envio** (MUITO COMUM, a falha nº 1 de geração de leads): (a) só o código base instalado, sem chamada de Lead; (b) dispara no clique mas a página redireciona antes de o /tr terminar; (c) embeds em iframe: o envio acontece em um domínio de terceiros; (d) gatilho do GTM preso a um seletor CSS que mudou; (e) SPA/várias etapas, o agradecimento é uma mudança de rota.
- **M5. Novos eventos personalizados "Blocked by Meta"** (OCASIONAL): nomes de eventos personalizados vistos pela primeira vez são estacionados como bloqueados até o dono aprovar. Events Manager > Settings > Manage Event Blocking. ~20 min para ativar depois do desbloqueio.
- **M6. Eventos duplicados** (MUITO COMUM): duas instalações (tema+GTM+plugin); clique E agradecimento disparando juntos; Pixel + CAPI sem event_id correspondente. A Meta deduplica SOMENTE por event_name + event_id. Divergência de maiúsculas ("lead" vs "Lead"), IDs regenerados e IDs reutilizados quebram a deduplicação. Um par saudável mostra uma linha marcada como "Deduplicated" no Test Events.
- **M7. A CAPI chega, mas com Event Match Quality baixo** (MUITO COMUM): EMQ 1-10; fatores em ordem: e-mail em hash, telefone em hash (E.164), fbc, fbp, IP+UA, nome/CEP, external_id. Os PII devem estar em SHA-256 depois da normalização (minúsculas, sem espaços nas pontas). Telefone ausente ou _fbp/_fbc não encaminhados derrubam a nota. Confira o cartão do evento > View Details; conte 24-48 h após as mudanças.
- **M8. Falhas na infraestrutura da CAPI** (COMUM): token expirado, ID de dataset errado, event_time com mais de 7 dias rejeitado (eventos de loja física até 62 dias), action_source ausente, nenhum user_data. Use o Test Events com test_event_code.
- **M9. Avisos do Meta Ads Data Advisor**: "did not load" = fbevents.js bloqueado; "activated multiple times" = duplicata; "took too long" = perdido no redirecionamento; "new domain sending data" = pixel sequestrado (corrija com Traffic Permissions).
- **M10. Atrito de navegador/dispositivo** (ESTRUTURAL): tipicamente 10–30% abaixo do back-end do formulário, dependendo do público; o iOS é o pior. O argumento central da CAPI.
- **M11. Legado do iOS14/AEM** (em grande parte resolvido): o limite de 8 eventos + a exigência de verificação de domínio foram abandonados (anunciado em maio de 2023); a aba AEM saiu do Events Manager por volta de meados de 2025. Resíduo: conversões de iOS modeladas/atrasadas.
- **M12. Evento personalizado não selecionável no Ads Manager** (OCASIONAL): nomes personalizados precisam de uma camada de conversão personalizada para otimizar. Prefira o evento padrão `Lead`.

### Requisitos da Meta CAPI
A Offline Conversions API independente da Meta foi encerrada em 14 de maio de 2025; eventos offline e de CRM agora passam pela Conversions API com um `action_source`.

Dataset ID + token de acesso (Events Manager > Settings), POST para `graph.facebook.com/v*/{dataset_id}/events`. Precisa de event_name, event_time (≤7 d), action_source, event_id (dedup), user_data com ≥1 identificador (e-mail/telefone em SHA-256, minúsculas/sem espaços nas pontas; fbp/fbc/IP/UA em formato bruto). Dificuldade para pequenas empresas: código de servidor ou intermediário pago, coordenação de event_id, regras de hash, gestão de tokens, verificação de deduplicação.

### Ferramentas de teste
Test Events (navegador + servidor via test_event_code, mostra o status de dedup), extensão Meta Ads Data Advisor, aba Diagnostics do Events Manager.
