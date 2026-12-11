# Entrando por Dentro do Produto

A etapa 3 por completo: cadastrar-se, acompanhar os e-mails, testar os fluxos de upgrade e cancelamento, agendar uma demo e questionar o chatbot. Ela mostra o que as páginas públicas nunca mostram: como a empresa realmente ativa, converte, vende e retém clientes.

## Conteúdo
- Regras
- Preparação
- Cadastro e onboarding
- A sequência de e-mails
- Upgrade e paywall
- O fluxo de cancelamento
- O processo de vendas
- A sonda no chat e no suporte
- Screenshots e registro

---

## Regras

Cada uma destas é uma ação voltada para o exterior. O agente confirma com o usuário antes de todo cadastro, agendamento de demo, conversa no chat e cancelamento. A aprovação de uma não cobre a seguinte.

- **Apenas identidade real.** Cadastre-se e agende com o nome real do usuário, a empresa real e um endereço real no domínio do usuário. Nada de personas inventadas, empresas falsas ou identidades emprestadas. O concorrente poderá ver quem se cadastrou. Garanta que o usuário esteja de acordo com isso.
- **Leia os termos primeiro.** Alguns termos de serviço proíbem concorrentes de se cadastrar ou usar o produto para pesquisa competitiva. Se for o caso, avise o usuário e deixe que ele decida; não contorne.
- **Nenhum pagamento sem aprovação explícita.** Use planos gratuitos e trials. Um plano pago exige o sim do usuário, com o valor, e um lembrete para cancelar.
- **Não faça o time de vendas deles perder tempo com um pretexto.** Agende uma demo apenas se o usuário estiver disposto a dizer quem é quando perguntarem. Nunca se passe por um comprador com um orçamento que você não tem.
- **Não extraia o que não é seu.** Nada de baixar dados de outros clientes, testar segurança, fazer scraping dentro do app ou compartilhar acesso de login.
- **Pare quando pedirem.** Se a empresa pedir que você pare ou encerrar a conta, pare.

## Preparação

- **Navegador:** um navegador real que o agente possa conduzir e do qual possa tirar screenshots: Claude in Chrome, agent-browser ou [Browserbase](../../../tools/integrations/browserbase.md). Use um perfil limpo, para que o retargeting e a personalização comecem do zero.
- **Caixa de entrada:** um endereço dedicado no domínio do usuário (por exemplo `research@usercompany.com`) ou um alias identificado, usado apenas para este teardown. Todo e-mail que chega é evidência.
- **Pasta:** `teardowns/<target>/inside/`, com `screens/`, `emails.csv` e `notes.md`.

## Cadastro e Onboarding

Tire screenshot de cada tela, da landing page até o primeiro resultado, e registre:

| O quê | Por que importa |
|---|---|
| Opções de cadastro (SSO, e-mail, magic link) e campos pedidos | Fricção e o que eles usam para qualificar |
| Cartão obrigatório? Duração e limites do trial | O modelo de conversão |
| Perguntas do onboarding ("Qual é o seu cargo?", "Tamanho do time?") | Como eles segmentam e, provavelmente, o que cada segmento vê depois |
| Template, dados de exemplo ou começo em branco | Como eles levam você a um primeiro resultado |
| Passos e minutos até o primeiro resultado | Time to value, o número a bater |
| Checklists, tooltips, estados vazios, nudges | O playbook de ativação |
| Convites para o time | Quando eles empurram o loop de time |
| Prompts de upgrade na primeira sessão | O quão cedo pedem dinheiro |

Compare o que você vê com as boas práticas de **onboarding** e **signup** e anote tudo que eles fazem e o usuário não.

## A Sequência de E-mails

Deixe a conta quieta depois do cadastro e registre todo e-mail por 30 a 60 dias em `emails.csv`. Entregue o teardown no prazo com a sequência marcada como pendente e combine com o usuário como o resto será coletado: uma nova rodada desta etapa em uma data definida (um lembrete ou o loop de watch) ou o usuário encaminhando a exportação da caixa de entrada. Depois atualize a seção Por Dentro do Produto do playbook.

`received_at,day,from,subject,preview,type,cta,offer,link`

- **Tipos:** boas-vindas, dica de onboarding, funcionalidade, prova social, nudge (inativo), fim do trial, oferta de upgrade, win-back, newsletter, abordagem de vendas.
- **Dia** é o número de dias desde o cadastro. O padrão dos dias é o desenho da sequência.
- Faça algo pela metade (comece, mas não termine a configuração) em uma segunda conta, se o usuário aprovar, para ver a ramificação disparada por comportamento.
- Anote quais e-mails vêm de uma pessoa ("Oi, aqui é o Sam, o fundador") e se as respostas chegam a um humano.

Passe os achados para **emails** para desenhar a sequência do próprio usuário.

## Upgrade e Paywall

Sem pagar, force os limites gratuitos: atinja o teto de uso, tente uma funcionalidade paga, abra a tela de upgrade. Tire screenshot de:
- O copy do paywall, o plano que ele empurra e qualquer desconto
- Se o preço exibido difere da página de preços (sinal de teste ou de preço por região)
- O enquadramento anual vs. mensal e a seleção padrão

Veja **paywalls** e **pricing** para saber com o que comparar.

## O Fluxo de Cancelamento

Em um trial ou plano gratuito, inicie um cancelamento ou downgrade e tire screenshot de cada passo: a pesquisa, as ofertas de retenção (descontos, pausas, downgrades) e a confirmação. Pare antes da confirmação final se o usuário quiser continuar acompanhando os e-mails e cancele ao término. Compare com **churn-prevention**.

## O Processo de Vendas

Se o usuário aprovar uma demo sob o próprio nome:

| Registre | Exemplo |
|---|---|
| Ferramenta de agendamento e perguntas do formulário | Chili Piper, 6 campos, pergunta orçamento e prazo |
| Roteamento | Calendário instantâneo vs. "entraremos em contato" |
| Velocidade da primeira resposta | 4 minutos, de um SDR |
| E-mails e materiais pré-call | Pauta, case, um vídeo curto |
| O que a demo cobre | A ordem das funcionalidades, a história, a prova mostrada |
| Preço e descontos | Preço apresentado, a oferta de fim de trimestre |
| Cadência de follow-up | E-mails nos dias 1, 3, 7 e um convite no LinkedIn |

Nunca grave uma chamada sem o consentimento da outra parte. Faça anotações. Veja **sales-enablement** para transformar os achados na demo e no follow-up do próprio usuário.

## A Sonda no Chat e no Suporte

Faça ao chatbot do site, ou ao suporte, as perguntas que os compradores fazem, com o nome real do usuário:
- "Em que vocês são diferentes da [empresa do usuário]?" e do outro grande concorrente
- "Por que eu escolheria vocês em vez de [alternativa da categoria]?"
- "O que está incluído no plano gratuito?" e "Vocês oferecem descontos?"

Os bots costumam repetir o roteiro de posicionamento e o tratamento de objeções de vendas palavra por palavra. Registre as respostas literalmente, com screenshots, e marque como Observado.

## Screenshots e Registro

- Nomeie os screenshots como `NN-stage-what.png` (`03-onboarding-role-question.png`) para que se ordenem em um storyboard.
- Todo achado do playbook linka seu screenshot ou a linha do e-mail.
- Desfoque ou corte qualquer dado pessoal antes de compartilhar o playbook: nomes de funcionários deles nos e-mails, dados de outros clientes que apareçam em templates compartilhados.
