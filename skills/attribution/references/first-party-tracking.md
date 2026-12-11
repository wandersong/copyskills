# Atribuição first-party: o runbook para ser dono da sua atribuição

Como instrumentar e costurar a atribuição por conta própria quando você controla o site/app. Esta é a trilha de construção (Pilar B). Foi destilada de construções reais de produção e mantida independente de ferramenta: **PostHog + SavvyCal são o exemplo prático**, mas o padrão se aplica a qualquer ferramenta de product analytics com `identify()`/merge (Segment, Amplitude, user-id do GA4) e a qualquer domínio de conversão de terceiros com metadata passthrough + webhook (Calendly, Cal.com, Stripe Checkout, Typeform).

O método central, fechar a lacuna do `identify()` para que as conversões se liguem ao histórico de navegação anônima, é **adaptado da abordagem de atribuição com PostHog de Tessa Kriesel**. Vários refinamentos de produção que fazem isso funcionar em escala também são dela e estão creditados no texto: a captura do caminho completo de toques que alimenta a trilha de modelos (Passo 4), a última milha no CRM com source/confidence/basis e uma leitura de Pago vs. Orgânico (Passo 5), a consolidação por conta e a janela de "espere ~zero até a costura ser verificada, com fallback de janela de campanha + backfill" (Costura entre subdomínios). Os créditos a quem de direito.

## A única ideia

A atribuição first-party liga a **navegação anônima** à **conversão final**:

```
anonymous visitor          identify() at conversion         breakdown
─────────────────          ────────────────────────         ─────────
distinct_id = anon_uuid    identify(email)                  conversion event
$initial_utm_source=...  → merges anon history        →     by $initial_utm_source
$initial_referrer=...      into person(email)               = "where do customers come from"
```

Tudo o que vem abaixo serve a essa ligação. Se o `identify()` nunca dispara, todo cliente parece ter surgido do nada: essa é *a lacuna*.

## Passo 0: faça uma auditoria antes de construir

O erro mais caro é reconstruir uma atribuição que já funciona. Muitos apps SaaS já chamam `identify()` no cadastro e já carregam o primeiro toque nos perfis das pessoas. **Verifique primeiro os dados reais:**

- Os perfis das pessoas carregam `$initial_utm_source` / `$initial_referring_domain`?
- Um evento de conversão (`Signed up`, `Converted to paid`) se detalha *de forma limpa* por canal, ou está tudo como "Direct"?
- A identidade é baseada em **e-mail** ou em um **UUID** interno? (Isso muda todas as salvaguardas abaixo.)
- A costura entre subdomínios funciona (site de marketing → app.seudominio.com)?

Instrumente apenas as **conversões específicas que estão realmente sem ligação**. Em uma auditoria real, o funil self-serve já estava resolvido de ponta a ponta; a *única* lacuna era um agendamento em um domínio de terceiros. Não mexa no que funciona.

## Passo 1: identifique em cada conversão real

Em cada momento de conversão, chame `identify()` com um id estável e defina as propriedades da pessoa:

```js
// Normalize before use as a distinct_id — analytics tools match exact strings,
// so "Corey@x.com" and "corey@x.com" split into two people otherwise.
export function identifyUser(email) {
  const normalized = email.trim().toLowerCase();
  window.posthog?.identify(normalized, { email: normalized });
}
```

Com `person_profiles: 'identified_only'`, esse é o momento em que a pessoa é criada e suas propriedades de primeiro toque são carimbadas. Dispare no sucesso do formulário, no cadastro, na primeira compra: em qualquer momento em que você descobre quem o visitante anônimo realmente é.

## Passo 2: costure conversões em um domínio que você não possui

Quando a conversão se completa em um domínio de terceiros (uma ferramenta de agendamento, um checkout hospedado), você não consegue rodar seu analytics lá. Contrabandeie o id anônimo pelo **metadata passthrough** da ferramenta e depois mescle-o de volta no **webhook**.

### 2a: decorador de links em fase de captura

Um único listener no nível do documento reescreve todo link de agendamento de saída no momento do clique: sem edição por CTA, e cobre cliques simples, ativação por teclado e clique com o botão do meio (`auxclick`):

```js
// Refresh anonymous metadata on each SavvyCal activation; clear stale IDs.
function decorate(e) {
  const anchor = e.target?.closest?.("a[href]");
  if (!(anchor instanceof HTMLAnchorElement)) return;

  let url;
  try { url = new URL(anchor.href); } catch { return; }
  const host = url.hostname;
  if (host !== "savvycal.com" && !host.endsWith(".savvycal.com")) return;

  const distinctId = getPostHogDistinctId();   // anonymous-only — see guard
  if (distinctId) {
    url.searchParams.set("metadata[ph_distinct_id]", distinctId);
  } else {
    // The same anchor may have been decorated before identify() or reset().
    url.searchParams.delete("metadata[ph_distinct_id]");
  }
  anchor.href = url.toString();
}
document.addEventListener("click", decorate, true);    // capture phase
document.addEventListener("auxclick", decorate, true);
```

Um retorno antecipado quando a salvaguarda rejeita o ID atual deixa qualquer metadata adicionado anteriormente no link. Remova esse único parâmetro, preservando o caminho do agendamento, os outros parâmetros e o fragmento. Verifique `click` e `auxclick` depois de uma mudança de identidade.

Para um **embed inline** (por ex., `/demo` com um calendário embutido), passe o mesmo id na configuração de metadata do embed; faça um polling breve (~2s) pelo id em visitas novas, mas nunca bloqueie a renderização do calendário.

### 2b: leia o id anônimo com segurança

O stub do SDK enfileira chamadas antes de carregar, então `get_distinct_id()` retorna undefined no início; recorra ao cookie da própria ferramenta:

```js
export function getPostHogDistinctId() {
  if (typeof window === "undefined") return null;

  // Prefer the loaded SDK.
  try {
    if (window.posthog?.__loaded) {
      const id = window.posthog.get_distinct_id();
      if (id) return isAnonymousDistinctId(id) ? id : null;
    }
  } catch {}

  // Fall back to PostHog's cookie before the SDK finishes loading.
  try {
    const prefix = `ph_${POSTHOG_API_KEY}_posthog=`;
    const cookie = document.cookie.split(/;\s*/).find(c => c.startsWith(prefix));
    if (!cookie) return null;
    const parsed = JSON.parse(decodeURIComponent(cookie.slice(prefix.length)));
    return typeof parsed.distinct_id === "string" && isAnonymousDistinctId(parsed.distinct_id)
      ? parsed.distinct_id : null;
  } catch { return null; }
}
```

### 2c: mescle no webhook

A ferramenta de terceiros devolve seu metadata no webhook de `booking.created` (ou `checkout.completed`). Dispare uma mesclagem de identidade + um evento de conversão para o endpoint de ingestão do seu analytics:

```js
// Normalize the booking email the same way the app does (Step 1), or the
// booking person will split from the app-side identity for the same user.
const userId = email.trim().toLowerCase();

const events = [];
if (anonId) {
  events.push({
    event: "$identify",
    distinct_id: userId,                                  // the known person
    properties: { $anon_distinct_id: anonId, $set: { email: userId, name } },  // merge the journey
  });
}
events.push({
  event: "discovery_call_booked",
  distinct_id: userId,
  properties: { booking_id, journey_linked: Boolean(anonId) },  // track the fallback rate
});

// Run after the booking's business-critical work; analytics must not fail it.
try {
  const response = await fetch(`${POSTHOG_HOST}/batch/`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ api_key: POSTHOG_API_KEY, batch: events }),
    signal: AbortSignal.timeout(3000),
  });
  // fetch resolves for HTTP errors too; a resolved promise isn't acceptance.
  if (!response.ok) {
    console.warn("Analytics ingestion rejected", { booking_id, status: response.status });
  }
} catch {
  // Timeouts and network errors stay non-fatal. Never log the payload or email.
  console.warn("Analytics ingestion unavailable", { booking_id });
}
```

Quando nenhum id sobrevive (o link contornou o decorador, por ex., um link de agendamento dentro de um e-mail/PDF gerado), recorra à **captura apenas por e-mail** com `journey_linked: false`. Você ainda obtém a conversão; só não obtém a jornada daquela.

**Ressalva sobre a sobrevivência do primeiro toque (específica do PostHog):** a mesclagem por `$anon_distinct_id` carrega o histórico de *eventos* da pessoa anônima, mas com `person_profiles: 'identified_only'` o visitante anônimo pode nunca ter tido um perfil de pessoa, então suas propriedades de primeiro toque `$initial_*` não têm garantia de chegar à pessoa mesclada. Duas correções robustas: chamar `posthog.createPersonProfile()` no cliente *antes* de o visitante navegar para o domínio de terceiros (para que o perfil e seus `$initial_*` existam para receber a mesclagem), **ou** capturar os valores de primeiro toque no cliente e passá-los pelo mesmo metadata passthrough, reafirmando-os depois no webhook com `$set_once` (o `$set_once` nunca sobrescreve um valor existente, então é seguro). Sem uma dessas, você pode ter o agendamento ligado aos *eventos* da jornada, mas um `$initial_utm_source` em branco na pessoa: verifique em um agendamento real. ([posthog-js#1524](https://github.com/PostHog/posthog-js/issues/1524).)

## Passo 3: as salvaguardas (não pule)

### Guarda de anonimato: falhe fechado

Contrabandeie apenas o id *anônimo*. Depois do `identify()`, o `distinct_id` atual passa a ser o e-mail/UUID do usuário: vazá-lo em uma URL de terceiros, ou mesclar com base nele no webhook, funde pessoas sem relação e vaza PII.

**Escolha a guarda que corresponde ao seu modelo de identidade; as duas não são intercambiáveis.** A checagem de `@` abaixo só é segura quando seu app identifica por **e-mail**; não a copie para um app com identidade por UUID.

```js
// EMAIL-IDENTITY apps only. True only for ids safe to smuggle: reject
// email-shaped values (an identified email) and cap length.
export function isAnonymousDistinctId(id) {
  return id.length > 0 && id.length <= 100 && !id.includes("@");
}
```

**Se o app identifica por UUID, não por e-mail**, a checagem de `@` é inútil: um UUID identificado passaria por ela e vazaria. Em vez disso, teste se o `distinct_id` atual ainda é igual ao `device_id` (chamar `identify()` altera o `distinct_id`, mas deixa o `device_id`) e **falhe fechado** quando o `device_id` não puder ser lido:

```js
// UUID-identity variant: only anonymous when distinct_id still == device_id.
function isAnonymous(posthog) {
  const did = posthog.get_distinct_id?.();
  const dev = posthog.get_property?.("$device_id");
  if (!did || !dev) return false;   // ambiguous → treat as identified, send nothing
  return did === dev;
}
```

A regra em uma linha: **quando a identidade for ambígua, não envie nada.** Uma jornada ausente é uma lacuna de dados; uma mesclagem errada é corrupção.

### Qualidade dos dados de primeiro toque: a vitória grande mais barata

Redirecionamentos sobrescrevem o verdadeiro primeiro toque, inflando "Direct"/"Referral" e escondendo a aquisição real. Exclua estes da classificação de referrer/canal (normalmente uma mudança de *configuração* na ferramenta de analytics, não de código):

- **Redirecionamentos de OAuth / checkout:** `accounts.google.com`, `login.microsoftonline.com`, `login.live.com`, `checkout.stripe.com`
- **Auto-referências / subdomínios:** `yourdomain.com`, `app.yourdomain.com`, `auth.yourdomain.com`
- **Tráfego de dev/interno:** `localhost`, `127.0.0.1`, contas de teste

É o conserto de **maior confiança por esforço** de todo o runbook: sem deploy, ganho imediato de precisão. Faça-o primeiro.

### Costura entre subdomínios

O site de marketing → app em um subdomínio precisa compartilhar **um único projeto de analytics** e um **cookie entre subdomínios** (o padrão `cross_subdomain_cookie` do PostHog cobre `yourdomain.com` → `app.yourdomain.com`). Verifique se a jornada sobrevive à passagem, ou todo cadastro parecerá ter começado no app.

**Espere números próximos de zero até a costura ser verificada em produção; não entre em pânico.** (Nota de produção de Tessa Kriesel.) Antes de a costura entre subdomínios ser confirmada no ar, a atribuição first-party lê *basicamente nada*: as jornadas quebram na passagem e tudo parece direto. Ela vira de ~0 para números reais na semana em que a costura de fato é publicada. Duas coisas ajudam a atravessar essa janela:

- **Um fallback heurístico de janela de campanha.** Quando um cadastro não tem jornada ligada, atribua-o à campanha/canal que estava ativo na janela do cadastro, mas apenas quando **data + landing page + UTMs ativas o reduzem de forma única a uma origem**. Com campanhas sobrepostas, anúncios evergreen, envios de e-mail, demanda de marca/direta ou uma landing page compartilhada, a janela não consegue isolar a causa: marque como `unknown` / baixa confiança em vez de creditar falsamente o que estava no ar. Usada de forma estreita, é um sinal real enquanto a costura se estabiliza e vale mais que um campo em branco; usada de forma grosseira, fabrica atribuição falsa.
- **Faça backfill apenas dos registros pré-costura que realmente não têm origem.** Muitos cadastros pré-costura já têm atribuição verificada ou autodeclarada: **nunca sobrescreva uma origem de maior confiança com a heurística.** Faça backfill só dos vazios (janela de campanha ou autodeclarada), etiquete-os como tal e mantenha o histórico preenchido pela heurística visualmente separado das tendências verificadas, para não ler um penhasco no dia do lançamento como uma mudança real.

Marque essas conversões atribuídas por fallback com um `basis` de menor confiança (veja o Passo 5) para nunca confundir um palpite heurístico com uma jornada verificada.

### Endureça o webhook

- Verifique a **assinatura** do provedor (`SAVVYCAL_WEBHOOK_SECRET` etc.).
- **Valide** o id contrabandeado (string, ≤100 caracteres, sem `@`) antes de mesclar.
- Execute a chamada de analytics **depois** de qualquer trabalho crítico para o negócio, limitada por um timeout e **não fatal** em caso de falha. Verifique o status HTTP e capture rejeições de timeout/rede, como no Passo 2c. Se a entrega precisar de garantias de nova tentativa, enfileire o analytics separadamente com idempotência em vez de falhar ou reexecutar o agendamento.
- **Registre o id do agendamento, nunca o e-mail.**

## Passo 4: relatório

- **Checagem de configuração:** muitas ferramentas vêm com *último toque* por padrão (a cena de Marketing Analytics do PostHog vem). A atribuição first-party quer primeiro toque: construa os insights sobre `$initial_*` explicitamente, ou mude o padrão.
- **O insight de retorno:** evento de conversão detalhado por `$initial_utm_source` / `$initial_referring_domain`: "de onde vem cada cadastro/agendamento".
- **Canal → receita:** evento de conversão por canal, ligado às propriedades de receita/MRR da pessoa. Observação: algumas ferramentas calculam as propriedades de receita *na ingestão* (person-on-events), então eventos históricos podem ler 0; use a tabela de pessoas para o MRR atual, ou segmente por plano.
- **Acompanhe sua própria cobertura:** a taxa de `journey_linked: false` diz quantas conversões contornaram a costura. Observe-a depois do lançamento.
- **Armazene o caminho completo de toques, não só `$initial_*`.** (Refinamento de Tessa Kriesel.) Só o primeiro toque permite detalhar as conversões pelo *primeiro* canal, mas não roda os modelos multi-touch da trilha de interpretação (SKILL.md §2: baseado em posição, linear, time-decay). Se você também persistir a **sequência ordenada de toques** por pessoa (canal + timestamp de cada um, por ex., uma consulta na tabela de eventos ou um array `touch_path` na pessoa), a trilha de construção *alimenta* a trilha de interpretação: você passa a pontuar a mesma jornada de seis formas nos seus próprios dados em vez de só ler sobre os modelos. É isso que faz o Pilar A e o Pilar B se darem as mãos: capture o primeiro toque para publicar, capture o caminho completo para modelar.

## Passo 5: a última milha, leve a atribuição para o CRM

(Este passo inteiro é um refinamento de produção de Tessa Kriesel: foi o que transformou a atribuição first-party de um dashboard em um sinal operacional.)

Um detalhamento por canal que vive na sua ferramenta de analytics é um *relatório*. O que vendas e ciclo de vida realmente usam é a **atribuição gravada no registro no CRM**, por conta. Sincronize-a:

- **Um campo `source`, mais `source_confidence` e `source_basis`.** Não grave um canal solto: grave o canal *e como você sabe disso*. `basis` é o **tipo de evidência**: `journey_linked` (costura verificada), `self_reported` (pesquisa) ou `campaign_window` (o fallback heurístico acima). `confidence` é calculada a partir da **qualidade da evidência, não só do basis**: um toque journey_linked com UTMs limpas é alto, o mesmo toque com UTMs sujas/ausentes é mais baixo, e uma autodeclaração *específica* pode ser alta enquanto uma vaga é baixa. Vendas trata uma origem de alta confiança de forma muito diferente de um palpite de baixa confiança: dê os dois campos ou eles vão desconfiar de tudo.
- **Uma leitura de Pago vs. Orgânico a partir do medium.** O recorte mais usado na prática: marque um toque como **`paid`** apenas a partir de mediums explicitamente pagos (`cpc`, `ppc`, `paid-social`, `display`, `paid`) e classifique o resto em uma taxonomia pequena e configurável, em vez de um "orgânico" grosseiro: `owned` (e-mail, push, SMS, embora uma newsletter patrocinada seja *paga*), `earned` (busca/social orgânico, referral, mas uma indicação de parceiro/afiliado se aproxima mais de paga), `direct` (sem medium: desconhecido, não orgânico), `unknown`. A pergunta operacional rápida de que um vendedor ou fluxo de nurture precisa é, de fato, **pago vs. não pago** (essa conta custou dólares de aquisição?): acerte essa fronteira e mantenha os compartimentos mais finos configuráveis.
- **Consolide na conta, não só no contato** (B2B): veja a nota de consolidação por conta abaixo e em `by-business-type.md`.
- **Passe o registro ao revops.** Depois que source/confidence/basis + pago/orgânico vivem na conta, como pipeline e ciclo de vida os *usam* (roteamento, lead scoring, ramificação de nurture, relatórios de atribuição de receita) é trabalho da skill **revops**. O trabalho deste runbook é colocar uma origem confiável e rotulada no registro.

**Consolidação por conta (B2B).** Uma organização são várias pessoas se cadastrando com e-mails de trabalho *e* pessoais misturados, então a atribuição por pessoa espalha a história por vários registros. Consolide a origem de cada pessoa na **conta** e atribua no nível da conta: é aí que o sinal precisa chegar para ser útil a um vendedor que trabalha todo o comitê de compra. Faça a correspondência por domínio de e-mail, **mas exclua domínios de e-mail gratuito** (`gmail.com`, `yahoo.com`, `outlook.com`, …): eles não identificam uma empresa, então uma correspondência por domínio colapsaria pessoas sem relação em uma única conta falsa. Para cadastros com e-mail pessoal, recorra a enriquecimento, ao vínculo contato→conta do seu CRM ou a correspondência manual.

## Checklist de verificação

- Clique em um CTA de agendamento → a URL mostra `metadata[<id_param>]=<anon-uuid>`.
- No console: `posthog.identify('test@x.com')` → clique de novo → o parâmetro **NÃO** deve aparecer (a guarda funciona). `posthog.reset()` depois.
- Faça um POST manual de um payload de webhook em `/batch/` → espere `{"status":"Ok"}`, a pessoa aparece mesclada.
- Pós-lançamento: o primeiro log real de webhook mostra `journey_linked: true`.
- Confirme que o primeiro toque sobrevive entre subdomínios: comece no site de marketing, cadastre-se no app, verifique se a pessoa carrega o `$initial_utm_source` original.

## Adaptando a outras stacks

| Peça | PostHog (exemplo prático) | Generaliza para |
|---|---|---|
| Id anônimo | `distinct_id` / `$device_id` | `anonymousId` do Segment, `deviceId` do Amplitude, client_id do GA4 |
| Chamada de merge | `$identify` + `$anon_distinct_id` | `identify` do Segment (`userId` conhecido, mesmo `anonymousId`) + `alias` quando necessário; `setUserId` do Amplitude na sessão que ainda guarda o `deviceId` anônimo (a costura é deviceId↔userId: a Identify API do Amplitude só define *propriedades* do usuário, não mescla); `user_id` do GA4 sobre o mesmo `client_id` |
| Ingestão | `/batch/` | HTTP API do Segment, HTTP v2 do Amplitude, Measurement Protocol do GA4 |
| Passthrough de terceiros | `metadata[...]` do SavvyCal | **Calendly:** apenas UTMs padrão (`utm_source`/`medium`/`campaign`/`content`/`term`) mais `salesforce_uuid`: mapeie o id anônimo para uma UTM suportada (por ex., `utm_term`), não para um parâmetro livre `metadata[]`. Metadata do Cal.com; `client_reference_id`/metadata do Stripe |
| Propriedades de primeiro toque | `$initial_*` | Primeiro toque do Segment/Amplitude, dimensões first_user_* do GA4 |

O formato nunca muda: **pegue o id anônimo → leve-o através da fronteira → mescle do outro lado → detalhe a conversão por primeiro toque.**
