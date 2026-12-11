# Comunicação de crise

Adaptado de uma contribuição de @fyscleaning-jpg (PR #381).

RP reativo para quando algo deu errado: um vazamento, uma queda de serviço, uma reclamação viral, uma polêmica de executivo. O RP proativo segue o seu calendário. Em uma crise, a história já está rodando, e o seu trabalho é responder com rapidez, honestidade e sem piorar a situação.

## Sumário
- Primeiro, os fatos
- Exposição jurídica, regulatória e de segurança
- Princípios
- Níveis de severidade
- Os primeiros 60 minutos
- Ordem dos canais
- Playbooks por tipo de crise
- O que não fazer
- Depois da crise
- Checklist de revisão

## Primeiro, os fatos

Antes de redigir qualquer coisa, estabeleça:

1. **O que realmente aconteceu.** O fato confirmado, separado do boato. Se não está confirmado, a declaração diz isso.
2. **Quem é afetado.** Clientes, funcionários, o público, um grupo específico, órgãos reguladores.
3. **A exposição.** Contida, ainda em andamento ou com probabilidade de piorar (mais dados expostos, mais pessoas prejudicadas, queda em curso).
4. **O que já é público.** Circulando nas redes, coberto pela imprensa ou conhecido apenas internamente.
5. **O que o jurídico, a segurança ou a engenharia conseguem confirmar agora** versus o que ainda está sob investigação.

Nunca redija uma declaração que afirme algo ainda não confirmado. Uma declaração que você precisa retirar 24 horas depois faz mais estrago do que uma mais lenta e precisa.

## Exposição jurídica, regulatória e de segurança

Se o incidente envolve vazamento de dados, lesão física ou risco à segurança, processo judicial ou um órgão regulador, chame o jurídico antes de admitir culpa, descrever a causa ou publicar qualquer coisa além de uma declaração provisória (holding statement).

Vazamentos de dados podem ter prazos obrigatórios de notificação e conteúdo exigido, e isso varia conforme a jurisdição e o tipo de dado envolvido. Cabe ao jurídico determinar o que se aplica. Não cite um prazo específico, a menos que o jurídico o tenha confirmado.

Mantenha a postura jurídica e a declaração pública como documentos separados. O jurídico decide o que você pode dizer. A declaração pública diz isso em linguagem humana e clara.

## Princípios

- **A velocidade importa, a precisão importa mais.** O silêncio nas primeiras horas soa como incompetência ou ocultação. Uma declaração errada soa como desonestidade.
- **Uma única fonte de verdade.** Designe um único porta-voz e um único canal oficial. Mensagens desencontradas de pessoas diferentes viram uma crise à parte.
- **Reconheça antes de explicar.** Abra com o que aconteceu e quem é afetado. Os leitores procuram "isso me afeta e o que eu faço".
- **Peça desculpas sem um "mas".** "Pedimos desculpas, mas nossos sistemas geralmente..." é uma defesa com um pedido de desculpas na frente. Depois que o jurídico liberar assumir a responsabilidade, peça desculpas, diga o que você está fazendo e pare.
- **Continue atualizando.** Uma crise é uma sequência de atualizações. Comprometa-se com uma cadência ("próxima atualização até as 18h, horário de Brasília") e cumpra, mesmo quando a atualização for "ainda investigando".

## Níveis de severidade

Ajuste a resposta à severidade real. Na dúvida, suba de nível: reagir de menos a um Nível 3 fica pior do que reagir demais a um Nível 2.

| Nível | Exemplos | Resposta |
|------|----------|----------|
| **1. Contida** | Bug em uma funcionalidade, thread de reclamação isolada, erro menor de texto | O time de suporte ou de comunidade responde diretamente. Sem declaração pública. |
| **2. Visível** | Degradação do serviço, uma reclamação ganhando tração, uma alegação de marketing questionada | Reconhecimento público na página de status ou nas redes, sob responsabilidade do líder de suporte ou de marketing |
| **3. Significativa** | Queda total, erro de cobrança em muitos clientes, uma história de dano ao cliente amplamente compartilhada | Declaração formal revisada pela diretoria na página de status, por e-mail e nas redes. Porta-voz designado. |
| **4. Grave** | Vazamento de dados, incidente de segurança, conduta indevida de executivo, questão de segurança física, consulta de órgão regulador | Declaração revisada pelo jurídico, porta-voz de nível executivo, página dedicada ao incidente. Podem se aplicar obrigações de notificação. |

## Os primeiros 60 minutos

1. **Confirme os fatos** com as pessoas que têm conhecimento direto (engenharia, segurança, jurídico, líder de suporte), não com resumos de segunda mão.
2. **Avalie o nível.** Para o Nível 4, chame o jurídico agora.
3. **Designe o porta-voz** e o canal oficial (página de status, post fixado ou ambos).
4. **Publique uma declaração provisória.** Ela diz que você sabe do problema e está trabalhando nele, sem nenhuma alegação não confirmada sobre causa ou alcance. Veja [statement-templates.md](statement-templates.md).
5. **Avise a equipe antes de divulgar ou junto com a divulgação.** Uma nota interna curta cobre o que está acontecendo, o que dizer se perguntarem e para onde encaminhar perguntas da imprensa e de clientes.
6. **Defina o horário da próxima atualização** e informe-o publicamente.

## Ordem dos canais

Errar a ordem, como postar publicamente antes de avisar os clientes afetados, cria uma segunda crise.

1. **Primeiro, as partes diretamente afetadas.** E-mail individual ou aviso no app para as pessoas realmente impactadas, principalmente em vazamentos e erros de cobrança.
2. **Nota interna**, em paralelo com o passo 1.
3. **Página de status ou página do incidente.** A fonte de verdade linkável que você controla e atualiza.
4. **Redes sociais próprias.** Um post curto com link para a declaração completa. Limites de caracteres forçam omissões que soam evasivas.
5. **Imprensa.** Se os repórteres já estão perguntando, responda diretamente em vez de esperar. A imprensa nunca deve receber a notícia antes dos clientes afetados.

## Playbooks por tipo de crise

| Tipo | Primeiro movimento | Atenção para |
|------|-----------|-----------|
| **Vazamento de dados / incidente de segurança** | Confirme o alcance com a segurança e chame o jurídico antes de qualquer alegação pública sobre o que foi ou não exposto. O jurídico verifica as obrigações de notificação. | "Nenhum dado sensível foi afetado" é a declaração mais retirada depois. Não diga isso até a segurança confirmar. |
| **Queda do produto** | Atualização da página de status em minutos, mesmo que diga apenas "investigando". | Não se comprometa com um prazo que você não consegue cumprir. "Próxima atualização às [hora]" é mais seguro do que um horário de correção chutado. |
| **Conduta indevida de executivo** | Envolva o jurídico e o conselho antes de qualquer declaração. Aqui, acertar vale mais que velocidade. | Uma declaração que soe como proteger o executivo em vez das pessoas afetadas. |
| **História de dano ao cliente viralizando** | Contate o cliente em particular antes de responder publicamente. | Discutir fatos em threads públicas de resposta. Resolva em particular e depois publique uma atualização breve, se for apropriado. |
| **Erro de cobrança / preço** | Confirme o alcance (quantos clientes, quanto dinheiro) antes de anunciar a correção. | Esperar que perguntem. Reembolse ou dê crédito de forma proativa; reembolsos depois de pressão pública soam como ceder sob fogo. |
| **Vazamento antecipado de demissões** | Antecipe o comunicado interno para que os funcionários ouçam da empresa. | Deixar o vazamento correr sem uma declaração oficial. |
| **Alegação de marketing enganosa questionada** | Cite a alegação específica, corrija-a e explique a correção. | Defender a intenção. O público se importa com a correção. |

## O que não fazer

- **Ficar em silêncio.** "Ainda sem novas informações, próxima atualização às [hora]" é melhor que nada.
- **Apagar críticas.** Threads apagadas viram print e se tornam uma segunda história, a de acobertamento.
- **Emitir um pedido de desculpas que não é um.** "Lamentamos se alguém foi afetado" joga o peso na reação do leitor em vez de assumir a ação.
- **Especular.** "Acreditamos que isso também pode ter afetado..." inicia um ciclo de correções. Diga o que está confirmado e nomeie o que ainda está sob investigação.
- **Admitir culpa ou causa antes que os fatos e o jurídico permitam.** Você pode reconhecer o problema e o impacto sem atribuir uma culpa que ainda não consegue sustentar.
- **Deixar juridiquês entrar na declaração humana.** "A Empresa nega qualquer irregularidade" dentro de um pedido de desculpas ao cliente soa insincero.
- **Enterrar o lide.** Não abra com parágrafos de contexto antes de dizer o que aconteceu e quem foi afetado.

## Depois da crise

1. **Postmortem público** para os Níveis 3 e 4: o que aconteceu, a causa raiz e o que vai mudar. Compromissos específicos e verificáveis constroem confiança; "levamos isso a sério" não.
2. **Retrospectiva interna**, separada do postmortem, sobre o que deve mudar no próprio processo de resposta.
3. **Acompanhe cada promessa.** Se a declaração prometeu uma correção, um crédito ou uma mudança de política, cumpra e publique um acompanhamento quando for entregue.
4. **Monitore o sentimento por 1 a 2 semanas.** As crises muitas vezes têm uma segunda onda quando um novo detalhe aparece.

## Checklist de revisão

- A resposta corresponde ao nível?
- As partes diretamente afetadas foram avisadas antes de qualquer declaração pública?
- O rascunho afirma apenas o que está confirmado?
- Em vazamentos, lesões, processos ou órgãos reguladores: o jurídico revisou?
- Há um porta-voz e um canal oficial?
- Qual é o compromisso da próxima atualização e quem é o responsável por ele?
