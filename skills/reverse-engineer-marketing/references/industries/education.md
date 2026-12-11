# Educação: Pacote de Teardown

Carregue este pacote para produtos de edtech, cursos online e programas em turma, bootcamps e faculdades e escolas. Educação é uma compra ponderada e de alta ansiedade, com ciclos longos, ingressos sazonais e regras rígidas sobre alegações de resultados, então o funil passa por sessões informativas, consultores, financiamento e prova de resultados.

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

- "Inscreva-se agora", "Solicite informações", "Agende uma sessão informativa" ou "Próxima turma começa em" como principais chamadas para ação.
- Páginas de programas com datas de início, mensalidade e financiamento; downloads de ementa ou currículo atrás de um formulário.
- CRM de matrículas e ferramentas de inscrição no código-fonte da página ou em subdomínios (`apply.`, `admissions.`, `learn.`, `courses.`), visíveis pelo `teardown.mjs stack` e `teardown.mjs subdomains`.
- Plataformas de cursos por trás das páginas dos cursos (Teachable, Thinkific, Kajabi, Podia, Maven), visíveis em scripts da página ou como alvos CNAME brutos em subdomínios como `learn.` e `academy.` no `teardown.mjs dns`.
- Para escolas e faculdades: domínios `.edu`, declarações de credenciamento e páginas de resultados ou informações ao consumidor.
- `teardown.mjs detect <domain>` sinaliza esses itens em conjunto como educação.

## O Que Impulsiona o Crescimento Aqui

- **Os ingressos são sazonais.** As matrículas disparam antes do início de cada turma ou período, então a curva de tráfego tem formato de dente de serra. Compare ingresso com ingresso, não mês com mês.
- **A sessão informativa é a etapa de conversão.** Webinars, portas abertas e ligações com consultores movem a maior parte dos candidatos. Conte com que frequência acontecem e o que oferecem no final.
- **O financiamento destrava o preço.** Planos de pagamento, empréstimos, acordos de participação nos rendimentos (ISAs), patrocínio de empregadores e bolsas muitas vezes coincidem mais com o crescimento do que os anúncios.
- **Os resultados são o produto.** Relatórios de colocação profissional, alegações salariais e histórias de alunos carregam o marketing, e são rigidamente regulados.
- **Parcerias trazem demanda.** Parcerias com empregadores, universidades e plataformas (marketplaces de cursos, programas de qualificação profissional) podem entregar turmas inteiras.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Datas de início de turmas ao longo do tempo | Capturas do Wayback das páginas de programas e calendário, lidas manualmente (o `history` só acompanha preços) | Com que frequência lançam turmas e como essa cadência cresceu; cada novo ingresso vira um movimento no moves.csv |
| Histórico de mensalidade e financiamento | `teardown.mjs history <tuition page url>` e capturas do Wayback das páginas de financiamento | Mudanças de preço e quando apareceram planos de pagamento, ISAs ou parceiros de crédito |
| ★ Relatórios de resultados | Relatórios publicados de colocação ou resultados e suas versões arquivadas | O que alegam, como medem e se o método mudou |
| Cadência de sessões informativas e webinars | Páginas de eventos, páginas de inscrição e seus arquivos | Com que frequência rodam o principal evento de conversão |
| Campanhas de bolsas e descontos | Banners arquivados da home via `teardown.mjs hero` e páginas de bolsas | Promoções com prazo vinculadas a cada ingresso |
| Novos programas e trilhas | `teardown.mjs sitemap-growth <domain>` para novos caminhos de programas | Quando expandiram para novas áreas; a primeira aparição vira um movimento |
| Parceiros empregadores e universidades | Páginas de parceiros e press releases, com datas | Canais de matrícula impulsionados por parcerias |
| Presença em marketplaces de cursos | As listagens deles em marketplaces de cursos e plataformas de aprendizagem | Se marketplaces de terceiros alimentam alunos para eles |
| Anúncios pagos | `teardown.mjs sc-ads` e bibliotecas de anúncios, filtrando por prazos de ingresso | Padrão sazonal de gasto e com quais resultados eles abrem |
| ★ Reviews de alunos e comunidade | Sites de reviews de cursos e bootcamps, threads no Reddit, grupos de ex-alunos | Resultados reais, reclamações e o que gera indicações |
| Conteúdo gratuito e iscas digitais | Cursos gratuitos, minicursos, desafios e downloads de ementa | O topo do funil de matrículas |
| Para faculdades: dados públicos | Dados federais como o College Scorecard e o IPEDS nos EUA | Matrículas, custos e conclusão ao longo dos anos, como números reais |
| ★ Divulgações estaduais de escolas privadas | Registros em reguladores estaduais, como as School Performance Fact Sheets da Califórnia e os relatórios anuais de escolas aprovadas pelo Bureau for Private Postsecondary Education | Taxas de conclusão e colocação nos termos do regulador, para conferir com as alegações de marketing |

## Entrando por Dentro

- **Solicite informações e participe de uma sessão informativa** com aprovação, sob o nome real do usuário. Registre a sequência de e-mails e SMS por dia, a rapidez com que um consultor faz o follow-up, as perguntas que ele faz e a oferta no final da sessão.
- **Inicie uma inscrição** apenas se o usuário aprovar e pare antes de enviá-la. Anote os passos, a redação ou avaliação e qualquer taxa de inscrição.
- **Cursos gratuitos ou trials:** faça-os e registre o caminho de upsell para o programa pago.
- **Salvaguardas:** não agende ligações com consultores a que não comparecerá e não envie inscrições sob uma identidade falsa; as equipes de admissão e os pequenos criadores de cursos perdem tempo real.

## Regras que Limitam a Cópia

- **Alegações de resultados e ganhos:** a FTC fiscaliza alegações de colocação profissional e salário e, em 2021, enviou a escolas com fins lucrativos um aviso de práticas puníveis (notice of penalty offenses) sobre alegações de ganhos e empregos, o que torna as violações passíveis de multa. Muitos estados regulam escolas privadas de ensino pós-secundário e bootcamps, incluindo o que podem anunciar (o Bureau for Private Postsecondary Education da Califórnia é um deles).
- **Credenciamento:** apenas instituições credenciadas podem alegar credenciamento, e alguns termos ("diploma", "universidade") são protegidos em muitas jurisdições.
- **Financiamento:** empréstimos e acordos de participação nos rendimentos estão sujeitos às regras de crédito. Uma ordem de consentimento da CFPB de 2021 tratou os ISAs como empréstimos educacionais privados, o que traz deveres de divulgação. Consulte um advogado antes de copiar uma oferta de financiamento.
- **Privacidade dos alunos:** a FERPA (EUA) e leis semelhantes protegem os registros dos alunos; depoimentos exigem consentimento.
- **Regras de captação:** escolas que recebem auxílio federal a estudantes (Title IV) não podem pagar recrutadores por matrícula, o que molda o time de vendas e os acordos com fornecedores de leads.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Uma sessão informativa ou workshop ao vivo recorrente como principal etapa de conversão | **events** |
| Um minicurso ou desafio gratuito que leva ao programa pago | **lead-magnets** |
| Um lançamento por ingresso com prazo e bolsa | **launch**, **offers** |
| Uma página de resultados com um método claro e honesto | **copywriting**, **product-marketing** |
| Páginas de programa por carreira ou habilidade, construídas a partir de currículos reais | **programmatic-seo** |
| Uma sequência de follow-up de consultores por e-mail e SMS | **emails**, **sms** |
| Um programa de indicação por ex-alunos | **referrals** |

## Métricas a Perguntar

- **Taxa de lead para candidato:** consultas que iniciam uma inscrição.
- **Taxa de candidato para matriculado:** inscrições que viram matrículas pagas.
- **Taxa de comparecimento e conversão da sessão informativa:** inscritos que comparecem e participantes que se candidatam.
- **Custo por matrícula:** gasto de marketing por aluno matriculado.
- **Taxa de conclusão:** alunos matriculados que terminam.
- **Taxa de resultado:** formados que alcançam o resultado prometido, pelo método publicado.
- **Taxa de preenchimento da turma:** vagas preenchidas por ingresso.
