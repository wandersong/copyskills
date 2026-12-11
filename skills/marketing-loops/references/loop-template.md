# Template de Loop

Um template de copiar e colar para criar o seu próprio loop de marketing. Preencha as nove partes: um loop sem **estado/idempotência**, **autoverificação** ou **parada/saída de emergência** não é um sistema, é uma forma de fazer a coisa errada em uma agenda.

Antes de começar, confira se isto *deve* mesmo ser um loop (veja "Quando NÃO usar um loop" em `SKILL.md`): ele é recorrente, movido por sinais e não exige julgamento humano para definir estratégia ou direção criativa a cada execução.

---

## Template em branco (copie isto)

```markdown
### The <name> loop
- **Check cadence**: <how often it looks — match to how fast the signal changes, not how often you'd like an update>
- **Acts when**: <the action condition — what must be true to actually DO something vs. just check and skip. Most runs should skip.>
- **Purpose**: <the ONE outcome this loop exists to move>
- **Skills used**: <which marketing skills the loop orchestrates each run>
- **Loop body**:
  1. <step — usually: pull data / diff vs. last run>
  2. <step — identify what, if anything, crossed the action condition>
  3. <step — draft or stage the response>
- **Self-check**: <the verification done BEFORE acting — is the signal real vs. noise/seasonality/tracking bug? Is the sample big enough to be significant?>
- **State / idempotency**: <what it remembers between runs — last-run marker, dedupe key, cooldown window, "already handled" set — so it doesn't double-act or re-nag the same people>
- **Stop / bail-out**: <when it skips, halts, escalates to a human, or disables itself — plus what it does on error. Include a human checkpoint before anything that spends money or publishes.>
- **Output**: <where results go — a file, a PR, a staged draft, a notification, a report>
```

---

## Perguntas de preenchimento (responda na ordem)

1. **Que resultado isto protege ou faz crescer?** (rankings, eficiência de anúncios, ativação, retenção, receita, indicações) → *Purpose*
2. **Com que velocidade esse sinal realmente muda?** (horas / dias / semanas / meses) → *Check cadence*
3. **O que precisa ser verdade para valer a pena agir?** (um limite cruzado, um item novo apareceu, uma regressão em relação à linha de base) → *Acts when*
4. **Que dados ele lê e o que produz a cada execução?** → *Loop body* + *Output*
5. **O que o faria agir sobre um sinal falso?** (ruído, sazonalidade, uma quebra de tracking, amostra pequena demais) → *Self-check*
6. **O que ele precisa lembrar para não se repetir?** (chave de deduplicação, cooldown, marcador da última execução) → *State / idempotency*
7. **Quando ele deve parar, pular ou passar para um humano?** (nenhuma ação necessária, erro, decisão de gasto/publicação, N tentativas fracassadas) → *Stop / bail-out*

Se você não consegue responder às perguntas 5, 6 e 7 de forma concreta, o loop não está pronto para rodar.

---

## Exemplo prático (de em branco a preenchido)

Digamos que você venda uma ferramenta de API freemium e queira parar de perder cadastros que nunca fazem a primeira chamada de API.

```markdown
### The first-call activation loop
- **Check cadence**: Daily
- **Acts when**: A user who signed up 48h ago still hasn't made a successful API call and isn't already in this nudge sequence.
- **Purpose**: Increase the share of new signups that reach first value (first successful API call).
- **Skills used**: `onboarding`, `emails`, `analytics`
- **Loop body**:
  1. Pull signups from ~48h ago and their first-call status.
  2. Filter to those with zero successful calls and no active nudge.
  3. Draft a targeted "get your first call working" email (docs link, common blocker, offer to help).
- **Self-check**: Is "no call" a real activation gap, or a tracking gap (calls firing but not logged)? Confirm against server logs before emailing.
- **State / idempotency**: Track which users have entered this sequence; suppress anyone who has made a call since; one nudge per user per stage.
- **Stop / bail-out**: After 2 nudges with no call, stop and route to the broader re-engagement loop — don't keep emailing. Skip the run entirely if the events pipeline looks stale.
- **Output**: A staged activation email per qualifying user + a daily count of new activations.
```

Repare no que o torna seguro: a **autoverificação** protege contra um bug de tracking que mandaria e-mail para usuários ativos, o **estado** impede que ele incomode as mesmas pessoas de novo, e a **parada** limita as tentativas e passa a bola em vez de ficar em loop para sempre.

---

## Checklist de lançamento

Antes de agendar um novo loop, confirme:

- [ ] As nove partes estão preenchidas, especialmente autoverificação, estado e parada.
- [ ] A cadência combina com a velocidade do sinal (você não está checando diariamente um sinal que se move semanalmente).
- [ ] Ele foi desenhado para que **a maioria das execuções não faça nada**: só age diante de uma condição real.
- [ ] Qualquer coisa que **gasta dinheiro ou publica** tem um checkpoint humano (a menos que tetos + uma allowlist estejam explicitamente autorizados).
- [ ] O estado impede agir em dobro e incomodar as mesmas pessoas de novo.
- [ ] Existe um caminho de erro (dados desatualizados → relate "desatualizado", não fabrique movimento) e um interruptor manual de desligamento.
- [ ] Para a mecânica de agendamento, veja a seção "Agendando um loop" em `SKILL.md`.

Depois que ele rodar, dê alguns ciclos e faça a pergunta "é um loop de vaidade?": se ninguém age sobre a saída, apague-o.
