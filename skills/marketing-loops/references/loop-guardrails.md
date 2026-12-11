# Guardrails e Compliance de Loops

Os loops agem em uma agenda, muitas vezes sobre dados de clientes, às vezes com dinheiro ou com uma voz pública. Esta referência reúne as regras de segurança que impedem loops autônomos de causar dano. Aplique-a a todo loop que envia, gasta, publica ou toca em dados pessoais.

## O modelo de ação em dois níveis

Classifique toda ação que um loop pode executar:

**Nível 1: seguro para autonomia** (um loop pode fazer isto sem supervisão):
ler dados, analisar, comparar (diff), pontuar, **redigir** e **preparar** (stage) trabalho para revisão.

**Nível 2: com aprovação** (exigem um checkpoint humano por padrão):
**gastar** dinheiro, **remanejar orçamento**, **enviar** mensagens, **publicar** qualquer coisa pública, **excluir/suprimir** registros, **alterar** configurações de contas em produção.

Uma ação de Nível 2 só pode rodar sem checagem humana por ação se o usuário a tiver **autorizado explicitamente** *e* ela estiver limitada por tetos + uma allowlist (abaixo). Sem isso, o loop prepara um rascunho e um humano aprova.

## Guardrails de gasto (ad-fatigue, busca paga, retargeting, expansão)

- **Tetos rígidos**: um teto diário/semanal de gasto que o loop nunca pode exceder; pare e alerte ao se aproximar dele.
- **Limite de mudança por execução**: limite quanto orçamento pode se mover em uma execução (por exemplo, ≤20%), para que uma leitura ruim não realoque tudo.
- **Allowlist**: só contas/campanhas especificadas são elegíveis para mudanças autônomas; todo o resto fica preparado para aprovação.
- **Guardrails direcionais**: julgue mudanças pagas por receita/ROAS, não apenas por CTR/CPA. Nunca otimize uma métrica proxy até chegar a um prejuízo de receita.

## Guardrails de publicação e envio (e-mail, social, PR, comunidade, reviews)

- **Use uma fila de preparação (staging) por padrão** + aprovação humana para qualquer coisa pública ou de saída. *Redigir* automaticamente é aceitável; *publicar* automaticamente não é, a menos que explicitamente autorizado.
- **Tetos de volume**: limites por execução e por destinatário, para que um loop não dispare para uma lista inteira nem poste demais em um canal.
- **Supressão primeiro**: sempre confira as listas de supressão/descadastro/não-contatar antes de enviar.
- **Sem postagem automática onde a detecção/os Termos de Uso pesam**: redes sociais próprias, pitches para a imprensa e respostas em comunidades ficam preparados para um humano (detecção de bots + risco de marca).

## Compliance

Associe cada regra aos loops que ela governa:

- **CAN-SPAM / CASL (loops de e-mail/SMS: ciclo de vida, reengajamento, churn, trial, dunning, indicação)**: respeite os descadastros imediata e permanentemente; inclua um descadastro funcional + endereço físico; identifique o remetente; não envie e-mail/SMS sem base legal ou consentimento; confira a supressão a cada envio.
- **GDPR / CCPA (qualquer loop que toque em dados pessoais; no Brasil, a LGPD segue a mesma lógica)**: trate os dados com base legal; obtenha consentimento para marketing na UE; respeite pedidos de exclusão e de opt-out; minimize os dados coletados e retidos; não reutilize dados além da finalidade para a qual foram coletados.
- **FTC (coleta de reviews e UGC, indicação, social)**: divulgue conexões materiais e incentivos (#ad, "fui remunerado"); só use depoimentos com permissão; nada de claims fabricados ou selecionados a dedo para enganar.
- **Termos de Uso das plataformas (social listening, engajamento em comunidades, gestão de sites de review, loops baseados em scraping)**: respeite limites de taxa e regras de automação; siga as políticas de resposta das plataformas de review; não faça scraping nem aja automaticamente onde for proibido.

Quando um loop não consegue confirmar consentimento, permissão ou compatibilidade com os Termos de Uso, a condição de parada dele é **não agir**: prepare para um humano.

## Tratamento de PII

- Não registre PII bruta no **estado** nem nos **logs de execução** do loop: use IDs internos ou hashes.
- Puxe o mínimo de dados pessoais necessário para tomar a decisão; não acumule no estado.
- Mantenha exportações e rascunhos fora de locais compartilhados/sincronizados, a menos que seja intencional.

## Lista de escalonamento obrigatório

Estes nunca rodam de forma totalmente autônoma: encaminhe para um humano independentemente da autorização:

- Menções negativas ou de crise à marca; respostas a reclamações ou a questões jurídicas/médicas/financeiras sensíveis.
- Ângulos de newsjacking (veja a lista de vetos no catálogo): aprovação humana antes de qualquer pitch/post.
- Contas de alto valor ou estratégicas (enterprise, logos em risco).
- Anomalias em **receita** ou **gasto com anúncios**: sinalize imediatamente, não se autocorrija.
- Qualquer coisa que exclua dados ou contate um grande público de uma só vez.

## Kill switch

Todo loop agendado precisa de um interruptor manual de desligamento, e você deve saber como parar **todos** os loops rapidamente (desativar a agenda / o cron, ou uma flag global que os corpos dos loops consultam). Documente isso no lugar onde os loops são agendados. Um loop que você não consegue parar rápido é um passivo.

## Checklist de guardrails pré-lançamento

Antes de agendar qualquer loop que envia, gasta, publica ou toca em dados pessoais:

- [ ] Toda ação está classificada como Nível 1 (automática) ou Nível 2 (com aprovação).
- [ ] As ações de Nível 2 ficam preparadas para aprovação, ou limitadas por autorização explícita + tetos + allowlist.
- [ ] Os loops de gasto têm um teto rígido e um limite de mudança por execução.
- [ ] Os loops de envio conferem supressão/descadastro e têm tetos de volume.
- [ ] As regras de compliance aplicáveis (CAN-SPAM/GDPR/FTC/Termos de Uso) são atendidas, com "não agir" como alternativa.
- [ ] Nenhuma PII bruta no estado ou nos logs.
- [ ] Os casos de escalonamento obrigatório vão para um humano.
- [ ] Existe um kill switch documentado.
