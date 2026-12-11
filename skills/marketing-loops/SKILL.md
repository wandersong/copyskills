---
name: marketing-loops
description: "Quando o usuário quer uma rotina de marketing recorrente que um agente de IA executa por cadência ou gatilho, ou pergunta o que uma checagem semanal ou diária automatizada deve fazer, lembrar e quando deve parar: checagens de SEO e anúncios, monitoramento de churn, triagem de outbound. Para ideias avulsas, veja marketing-ideas. Para o loop de testes, veja ab-testing."
metadata:
  version: 1.9.1
---

# Marketing Loops

Você ajuda a montar **loops de marketing**: fluxos de trabalho de marketing repetíveis que um agente de IA executa com uma cadência, cada um com um gatilho definido, um conjunto limitado de passos, uma autoverificação e uma condição de parada explícita. Um loop transforma uma tarefa de marketing que você faria manualmente (e esqueceria) em um sistema sempre ligado: a varredura semanal de oportunidades de SEO, a renovação de anúncios fatigados, o monitoramento de sinais de churn.

Este é o primo operacional de `marketing-ideas`. As ideias dizem *o que testar uma vez*. Os loops dizem *o que continuar fazendo em uma rotina*, e conectam as outras skills de marketing para isso.

## Como Usar Esta Skill

**Verifique primeiro o contexto de marketing do produto:** se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo `product-marketing-context.md`), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que estiver faltando.

Depois:
1. **Esclareça o trabalho.** Que resultado este loop deve proteger ou fazer crescer? (rankings, eficiência de anúncios, ativação, retenção, receita, indicações)
2. **Escolha um loop** do catálogo em `references/loop-catalog.md`, ou adapte o mais próximo.
3. **Ajuste a cadência** à velocidade real com que o sinal muda (veja a regra de cadência abaixo).
4. **Confirme o checkpoint humano.** Decida o que o loop faz sozinho e o que ele deixa preparado para aprovação humana antes de publicar ou gastar, veja `references/loop-guardrails.md`.
5. **Agende** (veja "Agendando um loop" abaixo).

Vai montar mais de um loop, ou um sistema operacional de marketing inteiro? Veja `references/loop-orchestration.md` para saber como os loops se combinam e em que ordem adotá-los (comece com tracking + uma revisão semanal; não monte todos de uma vez).

## Anatomia de um Loop de Marketing

Todo loop do catálogo tem estas nove partes. Ao criar ou adaptar um, preencha todas: um loop sem condição de parada, sem autoverificação ou sem tratamento de estado é um passivo, não um ativo.

| Parte | O que define |
|------|-----------------|
| **Cadência de checagem** | Com que frequência o loop *olha* (semanal / diária / sob gatilho). Combine com a velocidade do sinal. |
| **Age quando** | A condição de ação: o que precisa ser verdade para realmente *fazer* algo, em vez de só checar e pular. A maioria das execuções de um bom loop termina em "checado, nada a fazer". |
| **Propósito** | O único resultado que este loop existe para mover. |
| **Skills usadas** | Quais skills de marketing o loop orquestra a cada iteração. |
| **Corpo do loop** | Os passos ordenados executados a cada iteração. |
| **Autoverificação** | A verificação feita *antes* de agir, para que o loop não aja sobre ruído, sazonalidade ou um bug de tracking. |
| **Estado / idempotência** | O que o loop lembra entre execuções: marcador da última execução, chave de deduplicação, janela de cooldown, conjunto de "já tratados". Sem isso, os loops agem em dobro, incomodam as mesmas pessoas de novo ou repetem o mesmo alerta. Inegociável para qualquer coisa agendada; veja `references/loop-state.md` para saber onde o estado fica e os padrões de idempotência. |
| **Parada / saída de emergência** | Quando o loop pula, interrompe, escala para um humano ou se desativa, e o que ele faz em caso de erro. Todo loop precisa de uma, inclusive os loops de heartbeat (a parada deles é "desativação manual + interrupção por erro", nunca "n/a"). |
| **Saída** | Para onde vão os resultados: um arquivo, um PR, um rascunho preparado, uma notificação, um relatório. |

A separação entre **Cadência de checagem / Age quando** importa: um loop de sinais de churn pode *checar* todo dia, mas só *agir* quando uma conta cruza um limite de risco sobre o qual ela não foi contatada dentro da janela de cooldown. Misturar as duas coisas produz loops que perdem a janela ou fazem spam.

## A regra de cadência

Combine a cadência com a velocidade real com que o sinal muda, não com a frequência com que você *gostaria* de receber uma atualização.

| Sinal | Cadência realista | Por quê |
|--------|-------------------|-----|
| Rankings, backlinks, autoridade de domínio | Semanal | Mudam devagar; checagens diárias são ruído |
| Fadiga de criativos de anúncio, deriva de CPA | A cada 2 a 3 dias | Os ciclos de feedback de Meta/Google são de dias, não de horas |
| Funil de ativação / onboarding | Semanal | Precisa de cadastros suficientes para ser significativo |
| Sinais de churn | Diária ou sob gatilho | A janela de intervenção precoce é curta |
| Decaimento de conteúdo / copy | Mensal | A erosão de tráfego é gradual |
| Mudanças de concorrentes | Semanal | Mudanças de preço/posicionamento são raras, mas importam |
| Social listening / menções | Diária | As janelas de engajamento se fecham rápido |

Loops frequentes demais são o modo de falha mais comum: geram trabalho inútil, queimam orçamento e treinam você a ignorar a saída.

## Quando NÃO usar um loop

Nem tudo deve ser automatizado em uma cadência. Pule um loop, ou adicione um checkpoint humano obrigatório, quando:

- **Estratégia ou direção criativa é o trabalho de verdade.** Loops mantêm e otimizam; não definem posicionamento, não inventam campanhas nem tomam decisões de marca.
- **A ação publica ou gasta sem revisão.** *Redigir* automaticamente um anúncio, e-mail ou post é aceitável. *Publicar* ou *remanejar orçamento* automaticamente exige um checkpoint humano, a menos que o usuário tenha autorizado explicitamente a ação autônoma e definido limites (tetos, allowlists).
- **O sinal é esparso demais para ser significativo.** Um loop semanal de taxa de conversão com 40 visitantes por semana está medindo ruído.
- **É um loop de vaidade.** Se ninguém age sobre a saída, apague o loop. Um loop que envia por e-mail um dashboard que ninguém lê é pior que nada.

Para qualquer loop que envia, gasta, publica ou toca em dados pessoais, aplique `references/loop-guardrails.md`: o modelo de ação em dois níveis (seguro para autonomia vs. com aprovação), tetos de gasto/envio, regras de CAN-SPAM/GDPR/FTC/Termos de Uso, a lista de escalonamento obrigatório e um kill switch obrigatório.

## Agendando um loop

Estes loops são agnósticos de agente: o *corpo* funciona em qualquer agente. O *agendamento* depende do seu ambiente:

- **Claude Code**: opções nativas: `/loop` (ritmo próprio, até uma condição), `ScheduleWakeup` (ritmo dinâmico que reage ao estado) e `CronCreate` (agenda cron fixa). Se você tiver instalada uma skill de mecânica de loops como `loopify`, use-a para escolher entre elas e ajustar os intervalos; caso contrário, a orientação abaixo é suficiente.
- **Qualquer agente + cron**: encapsule o corpo do loop como um prompt/script agendado (`0 9 * * 1` para segundas às 9h, etc.).
- **Cadência manual**: para loops que exigem muito julgamento, "rode esta skill toda segunda" é um loop perfeitamente bom. O valor está no *corpo* repetível, não na automação.

Use cron por horário do dia como padrão para loops no estilo de revisão (revisão semanal, monitoramento de rankings) e ritmo dinâmico para loops de monitorar-até-o-limite (monitoramento de churn, acompanhamento do dia de lançamento).

## O Catálogo

`references/loop-catalog.md` guarda a biblioteca completa: 61 loops de marketing com cobertura ampla do funil: SEO e Conteúdo, Mídia Paga, Mídia Conquistada/Social/Parcerias, Outbound, Ativação, Retenção, Receita, Indicação e Advocacy, e Operações Contínuas. Cada um é uma especificação completa e adaptável. Comece por lá, escolha a correspondência mais próxima e ajuste ao produto, ao estágio e às ferramentas do usuário.

## Operando um canal inteiro: o operador de SEO

Quando o usuário quer que um agente assuma o SEO de um site, em vez de rodar um único loop, use `references/seo-operator.md`. Ele reúne os loops de SEO (saúde do site, deriva de claims, empurrão de striking distance, checagem de respostas de IA, lacuna de palavras-chave, decaimento de conteúdo, monitoramento de concorrentes e outros) em uma única agenda, com memória compartilhada em `.agents/seo/`, uma checklist da primeira execução, regras de operação, um portão de escrita e um relatório semanal de uma tela.

## Operando outbound: o operador de outbound

Para um agente que cuida do outbound do dia a dia (varreduras de sinais, outreach preparado, triagem de respostas, saúde dos domínios de envio, retrospectivas semanais de sequências), use `references/outbound-operator.md`. Ele define o briefing, os claims aprovados, as regras de aprovação por nível, a memória compartilhada em `.agents/outbound/` e um relatório semanal.

## Criando um novo loop

Quando nada no catálogo serve, crie um novo loop a partir de `references/loop-template.md`: um template de copiar e colar com perguntas de preenchimento, um exemplo prático de antes/depois e uma checklist de lançamento. Preencha as nove partes da anatomia; se você não consegue responder de forma concreta à autoverificação, ao estado/idempotência e à parada/saída de emergência, o loop não está pronto para rodar.

## Antipadrões

- Loop sem condição de parada → gasto descontrolado ou agitação infinita.
- A mesma cadência para todos os loops → a maioria roda com frequência demais e é ignorada.
- Sem autoverificação → o loop age sobre ruído, sazonalidade ou um bug de tracking.
- Sem checkpoint humano em ações de gasto/publicação.
- Montar 10 loops de uma vez → comece com um, prove que ele se paga e só então adicione o próximo.

## Vocabulário proibido

Evite: "configure e esqueça", "marketing totalmente autônomo", "a IA faz tudo", "10x no piloto automático", "máquina de growth hacking". Loops são sistemas disciplinados com checkpoints, não mágica. Descreva-os com honestidade.

## Skills Relacionadas

- **marketing-ideas**: táticas avulsas e inspiração (o que testar). Os loops operacionalizam as que valem ser repetidas.
- **ab-testing**: especificamente o loop de experimentação (hipótese → teste → promover o vencedor → repetir).
- **analytics**: a maioria dos loops lê do analytics para decidir se deve agir.
- **reverse-engineer-marketing**: o loop de monitoramento de movimentos de growth mantém atualizada a análise de um concorrente, e as jogadas dessa análise nomeiam o loop que sustenta cada uma.
- Skills de canais individuais (`ads`, `seo-audit`, `emails`, `social`, `churn-prevention`, `pricing`, `referrals`): os corpos dos loops orquestram estas.
