# Estado do Loop e Registro de Execuções

A idempotência só é real se o loop consegue lembrar entre execuções o que já fez. Esta referência define onde esse estado fica e como registrar as execuções, para que os loops não ajam em dobro, não incomodem as mesmas pessoas de novo nem repitam o mesmo alerta.

## Onde o estado fica

Persista o estado de cada loop em um arquivo dentro de `.agents/loops/`, a mesma convenção `.agents/` que este repositório usa para `product-marketing.md` e `listening-sources.md`. Um arquivo de estado por loop:

```
.agents/loops/<loop-name>.json     # a memória do loop
.agents/loops/<loop-name>.log      # log de execuções, só de acréscimo
```

Se o seu agendador ou plataforma oferece o próprio armazenamento de deduplicação/cursor, use-o: o essencial é um estado durável, não o arquivo específico. Nunca mantenha o estado apenas em memória; um loop que esquece ao reiniciar vai se repetir.

## O que armazenar

Um arquivo de estado guarda o que o loop precisa para não se repetir:

```json
{
  "loop": "churn-signal",
  "last_run": "2026-07-01T09:00:00Z",
  "cursor": "2026-06-30T23:59:59Z",        // watermark — only process items newer than this
  "handled": ["acct_1042", "acct_1077"],    // dedupe keys already acted on
  "cooldowns": {                             // entity -> next-eligible timestamp
    "acct_1042": "2026-07-15T00:00:00Z"
  },
  "in_flight": ["exp_pricing_v3"],           // actions/tests currently open
  "counters": { "acct_1042_attempts": 2 }    // e.g. dunning/win-back attempt counts
}
```

- **cursor / watermark**: a marca d'água do que já foi processado (um timestamp ou o último ID). O loop só olha os itens além dela.
- **handled**: chaves de deduplicação dos itens sobre os quais já se agiu, para que as reexecuções os pulem.
- **cooldowns**: janelas de supressão por entidade, para nunca recontatar alguém dentro da janela.
- **in_flight**: itens em aberto (testes em andamento, intervenções ativas), para que o loop não inicie um conflitante.
- **counters**: contagens de tentativas que alimentam as condições de parada (por exemplo, "após 2 e-mails de win-back, pare").

Mantenha o estado pequeno e faça a limpeza: expire entradas antigas de `handled`/`cooldown` quando passarem da janela.

## Padrões de idempotência

- **Watermark**: processe apenas itens mais novos que o `cursor`; avance o `cursor` no fim de uma execução bem-sucedida. É seguro reexecutar: ele não reprocessa.
- **Conjunto de deduplicação**: antes de agir sobre um item, confira a chave dele em `handled`; adicione-a depois de agir.
- **Mapa de cooldown**: antes de contatar uma entidade, confira `cooldowns[entity]`; defina-o depois do contato.
- **Trava de in-flight**: antes de iniciar uma ação que não deve se sobrepor (um teste, uma intervenção), confira `in_flight`.

## Registro de execuções

Acrescente uma linha por execução, tenha ele agido ou não. Esta é a trilha de auditoria e o detector de loops de vaidade.

```
2026-07-01T09:00Z  checked=312  acted=2   note="2 accounts newly at-risk, interventions staged"
2026-07-02T09:00Z  checked=298  acted=0   note="no action"
2026-07-03T09:00Z  checked=305  acted=0   note="no action"
```

Registre no mínimo: timestamp, quantos itens foram checados, quantos receberam ação e uma nota curta. Use isso para responder a duas perguntas:
- **É um loop de vaidade?** Se toda execução tem `acted=0` por semanas e ninguém sente falta, ou se ele age em toda execução (sinal de que está perseguindo ruído), reconsidere-o.
- **Ele agiu em dobro?** Duas execuções agindo sobre a mesma entidade significam que o estado de deduplicação/cooldown não está funcionando.

## Resetar e fazer backfill com segurança

- Para **resetar** um loop, limpe o `cursor`/`handled`, mas mantenha os `cooldowns`, para que um reset não faça spam com pessoas contatadas recentemente.
- Na **primeira execução** (sem estado ainda), defina a marca d'água como "agora" em vez de processar todo o histórico, ou você vai disparar para todos os itens históricos. Se você realmente quer um backfill, faça antes uma execução de teste (registre o que *faria*, sem agir sobre nada) e respeite os cooldowns.
- Nunca registre PII bruta no estado ou nos logs de execução: use IDs ou hashes (veja `loop-guardrails.md`).

## Fim de sessão: decisões e aprendizados

O arquivo de estado impede que um loop se repita. Ele não ajuda o resto do time, nem a próxima sessão de redação, a aprender com o que o loop encontrou. Feche toda execução que agiu, e toda sessão de trabalho manual em um loop, com um passo curto de fim de sessão:

1. **Escreva de 1 a 3 decisões no log de execução.** Uma decisão é algo que muda o que acontece a seguir: "pausei o grupo de anúncios de termos de concorrentes até haver uma nova landing page", "mantive a variante B como controle", "tirei o Reddit das fontes de listening". Execuções de rotina que não mudaram nada não ganham linha de decisão; "no action" no log basta.
2. **Anote os itens em aberto** que passam para a próxima execução (um teste ainda coletando dados, uma aprovação ainda pendente) no `in_flight` do arquivo de estado, para que a próxima execução os retome em vez de começar do zero.
3. **Proponha aprendizados que ainda valerão no próximo trimestre.** Se a execução produziu uma lição que deveria mudar rascunhos ou planos futuros, proponha uma linha para a tabela **Learnings** em `.agents/product-marketing.md` (o formato e as regras de promoção estão na skill **product-marketing**). Promova apenas lições respaldadas por um teste concluído ou por um padrão visto em duas ou mais execuções ou campanhas. Resultados isolados ficam no log de execução.
4. **Mostre as propostas ao usuário.** Os aprendizados são contexto compartilhado que toda skill lê, então são adicionados mediante aprovação, nunca escritos silenciosamente por uma execução agendada.
5. **Aposente o que a execução contradisse.** Se o resultado de uma execução contradiz um aprendizado ativo, proponha marcá-lo como `retired` com o motivo.

Exemplo de linha de log de execução com decisões:

```
2026-10-15T09:00Z  checked=42  acted=3  note="2 fatigued ads refreshed; 1 learning proposed"
  decision: kept UGC testimonial as control (CTR 1.9% vs 1.1%, 6,800 impressions each)
  decision: paused static carousel concept (3 rounds, no winner)
  learning-proposed: "Testimonial hooks beat feature demos on Meta cold audiences" (2 campaigns)
```

O log de execução continua sendo o registro completo. A tabela Learnings guarda a lista curta de lições que devem moldar o próximo trabalho.
