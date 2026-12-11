# Fitness e Bem-Estar: Pacote de Teardown

Carregue este pacote quando o alvo for uma academia, um estúdio boutique, uma marca de fitness franqueada ou um app, coach ou programa de bem-estar. O crescimento aqui é uma oferta de entrada que vira uma mensalidade, mantida viva por comunidade e hábito e limitada pela facilidade com que os alunos podem cancelar.

## Conteúdo
- Como reconhecer
- O que impulsiona o crescimento aqui
- Sinais a coletar
- Entrando por dentro
- Regras que limitam a cópia
- Plays que costumam se transferir
- Métricas a perguntar

---

## Como Reconhecer

- Uma grade de aulas, um CTA "reserve uma aula" ou "primeira aula grátis" e uma oferta de entrada ("2 semanas por US$ 49", "primeiro mês por US$ 1").
- Plataformas de reservas e mensalidades em scripts ou links da página: Mindbody, Mariana Tek, Zen Planner, Glofox, ABC Fitness, Wellhub e agregadores de aulas como o ClassPass. Confira o `teardown.mjs stack <domain>` e os links de saída.
- Um localizador de unidades com uma página por estúdio e uma página `/franchise` para marcas franqueadas.
- Para apps e coaching: selos da App Store e do Google Play, um funil de onboarding baseado em quiz e um paywall de trial para assinatura.
- `teardown.mjs detect <domain>` sinaliza esses itens com tipos de schema como `ExerciseGym`, `HealthClub` e `SportsActivityLocation`.

## O Que Impulsiona o Crescimento Aqui

- **A oferta de entrada é o funil.** Os estúdios vivem do volume de ofertas de entrada e da parcela que converte em mensalidade dentro da janela da oferta. O preço, a duração e o follow-up depois da primeira aula decidem tudo.
- **Novas unidades adicionam crescimento em degraus.** Em fitness franqueado, as inaugurações (e as pré-vendas antes de um estúdio abrir) são a curva. Campanhas de pré-venda vendem mensalidades de fundador meses antes de as portas abrirem.
- **A sazonalidade é extrema.** Janeiro, volta às aulas e pré-verão impulsionam as matrículas. O gasto e as ofertas disparam nessas datas.
- **Retenção é comunidade.** A frequência nos primeiros 30 a 60 dias prevê quem fica. Desafios, rankings e a base de seguidores dos instrutores são ferramentas de retenção que também geram indicações.
- **Agregadores cortam para os dois lados.** ClassPass e Wellhub trazem novos visitantes e preenchem vagas ociosas, mas podem ensinar os clientes a não comprar mensalidades. Observe como um estúdio os usa.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Franchise disclosure documents | FDDs de bases estaduais de franquias (Califórnia, Wisconsin, Minnesota e outras) | Desempenho financeiro do Item 19 (se incluído), aberturas, fechamentos e transferências de unidades por ano (Item 20), taxas e gasto obrigatório de marketing. Números reais, de anos atrás |
| Número de unidades e pré-vendas | Capturas do localizador ao longo do tempo, páginas "em breve" e de pré-venda | Ritmo de inaugurações; cada lançamento de pré-venda vira um movimento |
| Histórico da oferta de entrada | `teardown.mjs history <url>` na página de preços ou da oferta de entrada e homes arquivadas com `teardown.mjs hero <domain>` | Mudanças de preço e duração da oferta por data; cada mudança vira um movimento |
| Preços das mensalidades | Páginas de preços e preços por unidade onde variam | Faixas de preço, pacotes de aulas vs. ilimitado e testes de preço locais |
| ★ Termos de cancelamento | Contrato de mensalidade e páginas de FAQ, arquivados | Prazos de aviso, taxas e cancelamento presencial ou online, que afetam reclamações e churn |
| Presença em agregadores | Listagens no ClassPass e no Wellhub: quais unidades, quais aulas e preços em créditos | O quanto dependem de agregadores e em quais mercados |
| Calendário de desafios | Posts sociais, páginas de eventos e e-mails de desafios de seis semanas ou 30 dias | Os momentos de retenção e reengajamento deles, datados |
| Reviews do Perfil da Empresa no Google por estúdio | API oficial do Places ou leitura manual | Velocidade de reviews por unidade e menções a instrutores; picos viram movimentos |
| Presença de instrutores e criadores | Contas sociais dos instrutores e desdobramentos das aulas | Se o crescimento depende de instrutores estrela |
| Acordos de bem-estar corporativo | Páginas de parceiros e listagens de programas de empregadores ou do Wellhub | Distribuição paga por empregadores |
| Dados de lojas de apps (apps) | Histórico da página na loja e notas (veja **aso**) | Lançamentos de funcionalidades, mudanças de paywall e tendências de notas |
| Ofertas em paid social | `teardown.mjs sc-ads <brand> --domain <domain>` e bibliotecas de anúncios, por estação | As ofertas de entrada que anunciam e quando |

## Entrando por Dentro

Com aprovação, sob a identidade real do usuário e com um orçamento definido pelo usuário:
- **Reserve uma aula experimental real** apenas se o usuário ou a equipe dele for comparecer. Uma falta tira a vaga de um cliente de verdade. Registre o fluxo de reserva, as mensagens de lembrete, o upsell no estúdio depois da aula e o follow-up ao longo de duas semanas.
- **Da oferta de entrada para a mensalidade:** registre cada e-mail, mensagem e ligação durante a janela de entrada e o pitch da mensalidade.
- **Teste de cancelamento:** se o usuário comprou uma mensalidade de entrada, cancele-a e registre cada passo, a oferta de retenção e se o cancelamento online está disponível.
- **Apps:** passe pelo quiz de onboarding, tire screenshot do paywall e dos termos do trial e registre os e-mails do trial. Cancele antes da renovação, a menos que o usuário aprove mantê-lo.
- Nunca tire fotos de alunos nas aulas e não recrute instrutores ou alunos nas dependências.

## Regras que Limitam a Cópia

- **Leis de renovação automática:** a regra "click-to-cancel" da FTC de 2024 foi anulada pelo Oitavo Circuito em julho de 2025, mas a ROSCA, a regra anterior de negative option da FTC e as leis estaduais ainda se aplicam. A lei revisada de renovação automática da Califórnia (em vigor desde 1º de julho de 2025) exige consentimento expresso e cancelamento no mesmo meio em que o cliente se cadastrou. Copie a oferta, não um fluxo difícil de cancelar.
- **Leis de academias:** muitos estados têm estatutos de health club ou health studio que cobrem duração do contrato, prazos de arrependimento e direitos de cancelamento (por exemplo, após mudança de cidade ou incapacidade). Confira cada estado antes de copiar termos de contrato.
- **Alegações de saúde:** alegações de perda de peso e de resultados de saúde precisam de comprovação pela lei da FTC, e imagens de antes e depois são restritas pelas políticas de anúncios da Meta e do TikTok.
- **Dados de saúde em apps:** apps de bem-estar que coletam dados de saúde podem cair na Health Breach Notification Rule da FTC (atualizada em 2024), que limita o compartilhamento de dados por pixels de anúncios.
- **Venda de franquias:** a FTC Franchise Rule e as leis estaduais de registro regem o marketing de franquias.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Teste da oferta de entrada (preço, duração, formato da primeira aula) | **offers**, **pricing** |
| Sequência de follow-up na janela de entrada por e-mail e mensagem | **emails**, **sms** |
| Campanha de pré-venda para uma nova unidade | **launch**, **ads** |
| Desafios que impulsionam frequência e indicações | **referrals**, **community-marketing** |
| Família de páginas de unidades com grades e reviews | **programmatic-seo**, **schema** |
| Ofertas de retenção e opções de pausa em um fluxo de cancelamento em conformidade | **churn-prevention** |
| Onboarding por quiz e paywall do app | **onboarding**, **paywalls** |

## Métricas a Perguntar

- **Conversão da oferta de entrada:** parcela dos compradores da oferta de entrada que viram alunos dentro da janela.
- **Custo por venda de entrada e por aluno:** por canal.
- **Frequência nos primeiros 30 dias:** visitas por novo aluno, o principal sinal antecedente de churn.
- **Churn mensal e tempo médio de mensalidade.**
- **Parcela de agregadores:** parcela das visitas e da receita vinda do ClassPass, Wellhub e similares.
- **Receita por unidade e número de pré-vendas na inauguração.**
- **Trial para pago (apps):** parcela dos trials que convertem e retenção no segundo mês.
