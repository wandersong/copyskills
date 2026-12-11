# Saúde: Pacote de Teardown

Carregue este pacote quando o alvo for uma clínica, um consultório odontológico ou dermatológico, uma clínica de estética (med spa), uma empresa de telessaúde ou saúde digital ou uma marca de medtech ou farmacêutica. O crescimento aqui passa por confiança, convênios e regulação. O rastreamento é restrito, as alegações de anúncios são fiscalizadas e a jornada do paciente muitas vezes envolve uma indicação, um pagador ou um prescritor.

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

- Widgets de agendamento de plataformas (Zocdoc, NexHealth, Solutionreach, Jane, Healthie) e "agende uma consulta" como CTA principal.
- Páginas de convênios ("convênios que aceitamos"), páginas de biografia de profissionais com credenciais e páginas de unidade por clínica.
- Padrões de telessaúde: um quiz de triagem antes dos preços, "prescrito por um profissional licenciado", listas de estados atendidos e preços por assinatura.
- Padrões de farmacêuticas e medtech: blocos de "Important Safety Information", seções de "Indicação", separação entre sites para profissionais de saúde (HCP) e para pacientes (`/hcp`, subdomínios `hcp.` encontrados pelo `teardown.mjs subdomains`).
- Analytics com forte controle de consentimento: tag server-side, ferramentas de analytics compatíveis com a HIPAA e poucos ou nenhum pixel de anúncios em páginas logadas ou de triagem. `teardown.mjs detect <domain>` e `teardown.mjs stack <domain>` mostram isso.

## O Que Impulsiona o Crescimento Aqui

- **Quem decide varia.** Em clínicas, o paciente escolhe. Em cuidados especializados, o médico que encaminha escolhe. Em farmacêuticas, prescritores e pagadores escolhem. Descubra a quem o alvo faz marketing antes de julgar os canais dele.
- **Convênio e preço moldam a demanda.** Negócios de pagamento particular (med spas, telessaúde, odontologia estética) fazem marketing como ecommerce. Consultórios credenciados a convênios crescem por diretórios de pagadores, indicações e busca local.
- **Sinais de confiança convertem.** Credenciais dos profissionais, reviews, galerias de antes e depois onde permitidas e conteúdo sobre condições escrito ou revisado por clínicos.
- **O rastreamento é restrito.** Depois que o HHS emitiu orientações sobre tecnologias de rastreamento (dezembro de 2022, revisadas em março de 2024), muitos prestadores removeram pixels. Um tribunal federal anulou parte dessa orientação em junho de 2024 (*AHA v. Becerra*), mas a HIPAA ainda proíbe enviar informações de pacientes a plataformas de anúncios, e a FTC agiu contra apps de saúde pelo mesmo motivo. A Meta também restringe eventos de conversão de fundo de funil para muitos anunciantes de saúde e bem-estar. Pixels ausentes ou eventos de compra ausentes podem ser conformidade, não falta de anúncios pagos.
- **A telessaúde cresce como DTC com uma barreira clínica:** paid social, influenciadores, quizzes e assinaturas, limitados pelo licenciamento estadual e pelas regras de prescrição.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| Número de unidades e profissionais ao longo do tempo | Capturas do Wayback das páginas de unidades e do diretório de profissionais | Ritmo de expansão e aquisições; cada onda é um movimento no moves.csv |
| Biblioteca de páginas de condições e tratamentos | `teardown.mjs site` e `sitemap-growth` | O motor de SEO deles; quando cada família foi lançada |
| ★ Assinaturas de revisores médicos | Leia as páginas de condições em busca de "revisado clinicamente por" e credenciais do autor | Como constroem credibilidade para buscas de saúde |
| Reviews por unidade | API oficial do Places ou leitura manual; perfis no Healthgrades, Zocdoc, Vitals | Velocidade de reviews; picos são campanhas de reviews |
| Listagens em pagadores e diretórios | Páginas de convênios, diretórios do Zocdoc e de operadoras | Em quais redes estão e onde os pacientes os encontram |
| ★ Remoção de pixels ou mudanças de consentimento | `teardown.mjs stack <domain>` ao longo do tempo | Quando mudaram o rastreamento, o que pode explicar uma queda no desempenho pago reportado |
| Presença e alegações na biblioteca de anúncios | `teardown.mjs ads` e `sc-ads`; bibliotecas da Meta e do Google | Quais tratamentos eles anunciam e como formulam as alegações dentro da política |
| Fluxo do quiz de triagem | Percorra o quiz público até o ponto de inserir dados de saúde | Segmentação, qualificação e o timing de revelação do preço |
| Mudanças de disponibilidade por estado | Wayback da página "onde estamos disponíveis" | Expansão de licenciamento; cada novo estado é um movimento |
| Conteúdo de influenciadores e criadores | Busque nas redes sociais pela marca e por #ad ou #sponsored | Programas de criadores de telessaúde e estética |
| Ensaios clínicos e aprovações | ClinicalTrials.gov, comunicados da FDA, press releases | Pipeline e timing de lançamento para medtech e farmacêuticas |
| ★ Registros de profissionais | O NPPES NPI Registry (busca pública e API) por nome da organização e localização | Profissionais vinculados à organização e quando cada um foi cadastrado, uma conferência de alegações de número de profissionais e de contratações em novas unidades |
| Licenciamento estadual para telessaúde | Consultas de licenças em conselhos médicos estaduais para os clínicos do alvo | Quais estados eles realmente podem atender e quando cada licença foi emitida |
| ★ Pagamentos abertos a médicos | A base CMS Open Payments | Quais médicos uma farmacêutica ou empresa de dispositivos paga por palestras e consultoria, um indicador de marketing para prescritores |

## Entrando por Dentro

- **Nunca agende uma consulta a que não vai comparecer.** Uma falta custa ao consultório um horário real e pode bloquear um paciente de verdade. Agende apenas se o usuário realmente quiser o atendimento.
- **Nunca insira informações de saúde, reais ou falsas.** Interrompa os quizzes de triagem antes das perguntas de saúde ou use perguntas que não exijam dados pessoais de saúde. Não crie um prontuário de paciente.
- Com aprovação, é aceitável: ler preços públicos, ligar para a recepção para perguntar sobre preços, convênios e disponibilidade sob o nome real do usuário e registrar a velocidade de resposta e o fluxo de agendamento.
- Para telessaúde, percorra o funil até o checkout ou a triagem médica e pare. Tire screenshot dos preços, planos e termos da assinatura.

## Regras que Limitam a Cópia

- **HIPAA e orientações de rastreamento do HHS:** as entidades cobertas não podem enviar informações protegidas de saúde a plataformas de anúncios por meio de pixels. Copiar a configuração de rastreamento de um concorrente pode gerar violações. Consulte um advogado.
- **A FTC Health Breach Notification Rule** se aplica a muitos apps de saúde que não são cobertos pela HIPAA.
- **FDA e FTC dividem o trabalho.** A FDA rege a publicidade de medicamentos de prescrição e de dispositivos restritos: equilíbrio justo (fair balance), Important Safety Information e apenas indicações aprovadas. A FTC cobre medicamentos de venda livre, suplementos, a maioria dos dispositivos e as alegações de saúde em geral. Em setembro de 2025, a FDA iniciou uma ampla ofensiva de fiscalização sobre anúncios de medicamentos, incluindo posts em redes sociais e de influenciadores, e alertou empresas de telessaúde contra divulgar medicamentos manipulados como se fossem produtos aprovados.
- **Comprovação pela FTC:** alegações de saúde precisam de evidência científica competente e confiável. Alegações de antes e depois precisam de contexto sobre o resultado típico.
- **Políticas das plataformas:** a política de saúde e medicamentos do Google exige certificação para algumas categorias (farmácias online, serviços de dependência). A Meta restringe a segmentação e afirmações pessoais sobre saúde ("Você está lutando contra...").
- **Substâncias controladas:** prescrevê-las por telessaúde cai nas regras da DEA, cujas flexibilidades temporárias foram prorrogadas várias vezes. Confira o status atual antes de copiar um modelo de telessaúde.
- **Regras estaduais:** publicidade médica, a prática corporativa da medicina e o licenciamento de telessaúde variam por estado. Consulte um advogado.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Biblioteca de páginas de condições e tratamentos com revisão clínica | **content-strategy**, **programmatic-seo** |
| Páginas de profissionais e unidades com schema | **schema**, **site-architecture** |
| Programa de reviews após as consultas, dentro das regras das plataformas | **referrals** |
| Quiz de triagem que segmenta e revela o preço | **lead-magnets**, **cro** |
| Criativos de anúncios em conformidade com comprovação das alegações | **ad-creative**, **ads** |
| Rastreamento de conversões server-side e atento ao consentimento | **conversion-tracking**, **analytics** |
| Relações de indicação com profissionais que encaminham, sem pagamento nem presentes atrelados às indicações, a menos que o jurídico libere (Anti-Kickback Statute, Stark Law) | **co-marketing**, **sales-enablement** |

## Métricas a Perguntar

- **Custo por consulta agendada:** gasto dividido por consultas realizadas, não por formulários preenchidos.
- **Taxa de comparecimento:** parcela das consultas agendadas que são realizadas.
- **Volume de novos pacientes:** por unidade por mês.
- **Lifetime value do paciente:** visitas ou meses de assinatura vezes a margem.
- **Parcela de indicações:** pacientes vindos de profissionais que encaminham vs. por conta própria.
- **Taxa de conclusão da triagem:** para telessaúde, do início do quiz à consulta paga.
- **Retenção:** churn de assinatura para telessaúde, taxa de retorno para consultórios.
