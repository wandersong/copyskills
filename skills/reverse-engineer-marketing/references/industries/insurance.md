# Seguros: Pacote de Teardown

Carregue este pacote quando o alvo vende seguros: seguradoras, managing general agents (MGAs), insurtechs e corretoras independentes ou exclusivas, em linhas de auto, residencial, locatário, vida, saúde, Medicare, pet e comerciais. O crescimento aqui é um funil de cotação comprado por busca paga, agregadores e agentes, e cada palavra dele é regulada estado por estado.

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

- "Peça uma cotação" como CTA principal, um campo de CEP (ZIP) na home e fluxos de cotação em um subdomínio `quote.` ou `get.` (`teardown.mjs subdomains <domain>`).
- Avisos de licenciamento no rodapé: números de licença estaduais, "licenciada nos 50 estados" ou "subscrito por [seguradora]". Uma linha "subscrito por" indica uma MGA ou insurtech com uma seguradora por trás.
- Páginas de localização de agentes (`/agents/<state>/<city>`), típicas de seguradoras exclusivas e redes de corretoras.
- Scripts de leads e de rastreamento de chamadas (`teardown.mjs stack <domain>`, `teardown.mjs phones <url>`) e texto de consentimento do TCPA sob o formulário de cotação.
- `teardown.mjs detect <domain>` sinaliza CTAs de cotação e o tipo de schema `InsuranceAgency`.
- **Subtipo:** o nome de uma única seguradora e uma página de sinistros indicam uma seguradora; "compare cotações de mais de 20 seguradoras" indica uma corretora ou agregador; páginas de planos Medicare e um aviso de TPMO indicam um profissional de marketing de Medicare.

## O Que Impulsiona o Crescimento Aqui

- **O funil de cotação é o negócio.** Visitantes, inícios de cotação, apólices emitidas (bound), com o preço mostrado cedo ou tarde. Pequenas mudanças no número de perguntas e na ordem delas movem mais o crescimento do que trabalho de marca.
- **Busca paga e agregadores compram a maior parte da demanda.** Termos de auto, residencial, vida e Medicare estão entre as palavras-chave mais caras da busca. Muitas seguradoras também compram cliques, leads e ligações de sites de comparação e redes de leads.
- **Taxa e subscrição decidem o crescimento.** Uma seguradora pode crescer rápido simplesmente porque suas taxas ficaram competitivas em um estado, ou travar porque recuou. O gasto de marketing segue as taxas aprovadas.
- **O mix de distribuição importa:** online direto, agentes exclusivos, corretores independentes, parceiros embutidos (seguro oferecido dentro da compra de um carro, de um financiamento imobiliário, de um app de aluguel) e grupos de afinidade têm, cada um, o seu motor.
- **A retenção se acumula:** as apólices renovam a cada seis ou doze meses, então pacotes (residencial mais auto) e a taxa de renovação são alavancas de crescimento.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Protocolos de taxas (rate filings) | SERFF Filing Access (o portal público da NAIC, em estados participantes) e bases de protocolos dos departamentos estaduais de seguros | Mudanças de taxa aprovadas por estado e linha, com datas. Um corte de taxa muitas vezes explica um pico de crescimento; cada protocolo vira um movimento |
| ★ Licenças estaduais e expansão | Consultas de licenças nos departamentos estaduais de seguros e as ferramentas de busca de empresas da NAIC | Em quais estados são licenciados e quando entraram em cada um |
| Demonstrações financeiras | Protocolos estatutários resumidos por reguladores estaduais e pela NAIC e `teardown.mjs filings <company>` para seguradoras de capital aberto | Crescimento de prêmio emitido por estado e linha, a verdadeira curva de crescimento |
| Presença em busca paga | Anúncios de busca para "seguro [linha]", "cotações de seguro [linha]" e "seguro [linha] barato" em estados-chave | Onde e com que intensidade compram demanda; o copy do anúncio e a landing page por linha |
| ★ Posicionamento em agregadores e comparadores | Sites de comparação e listas de "melhor seguro [linha]" ao longo do tempo, com o Wayback | Posicionamento pago e editorial nos sites que vendem leads e cliques |
| Extensão do fluxo de cotação | Conte as perguntas e etapas até um preço no fluxo de cotação de cada linha | Quanto de fricção trocam por dados de subscrição |
| Parcerias embutidas | Páginas de parceiros, imprensa e fluxos de checkout de parceiros (concessionárias, financeiras, plataformas de aluguel) | Distribuição pelos clientes de outras empresas; cada lançamento de parceiro vira um movimento |
| Tamanho da rede de agentes | Contagens do localizador de agentes ao longo do tempo a partir de capturas arquivadas | Crescimento da rede exclusiva ou de corretores por região |
| Dados de reclamações | Índices de reclamações dos departamentos estaduais e o NAIC Consumer Insurance Search | Problemas de atendimento que antecedem o churn, por empresa e linha |
| ★ Calendário de marketing de Medicare | Inícios de anúncios e landing pages em torno do Annual Enrollment Period (15 de out. a 7 de dez.) | Como um profissional de marketing de Medicare concentra gasto e a capacidade do call center dele |
| Anúncios de TV e podcast | A busca de anúncios em podcasts da referência de sinais ocultos e rastreadores de anúncios de TV, se o usuário tiver um | Gasto de marca que impulsiona a busca pela marca |
| Contratação | Vagas de agentes licenciados e de centros de vendas por localidade | Ampliação do call center antes de uma investida, datada |

## Entrando por Dentro

Com aprovação, sob a identidade real do usuário:
- **Percorra o fluxo de cotação** até a tela de preço sem emitir uma apólice. Registre as perguntas, a ordem delas, quando pedem dados de contato e quando o preço aparece.
- **Conheça as consequências antes.** Cotações podem acionar consultas de pontuação de seguro baseada em crédito e ligações de agentes licenciados. Avise o usuário antes de começar e insira apenas as informações reais do próprio usuário. Nunca insira motoristas, casas ou dados de saúde inventados: informações falsas em uma proposta de seguro podem configurar fraude.
- **Registre o follow-up:** ligações, mensagens e e-mails após uma cotação, o timing deles e se um agente humano liga.
- **Sites de comparação:** enviar um formulário ali vende os dados do usuário a várias empresas. Faça isso apenas com aprovação explícita e anote quantas empresas entram em contato com o usuário.
- Nunca emita uma apólice, abra um sinistro ou converse com agentes sob um falso pretexto.

## Regras que Limitam a Cópia

- **Regulação estadual:** o seguro é regulado pelo departamento de seguros de cada estado. Vender, solicitar ou negociar seguros exige uma licença de produtor naquele estado, e a publicidade segue as leis estaduais de práticas comerciais desleais baseadas em modelos da NAIC.
- **Leis contra rebating:** muitos estados restringem dar presentes ou incentivos para contratar um seguro, embora mudanças no modelo da NAIC em 2020 tenham afrouxado as regras sobre serviços de valor agregado. Recompensas de indicação e bônus de cadastro que funcionam em outros lugares podem ser ilegais aqui; consulte um advogado.
- **Medicare:** as regras do CMS regem o marketing do Medicare Advantage e do Part D, incluindo avisos obrigatórios de organização de marketing terceirizada (TPMO) e a revisão de materiais.
- **TCPA:** ligações e mensagens a leads exigem consentimento expresso prévio e consentimento por escrito para marketing com sistemas automatizados. A regra de consentimento um a um da FCC foi anulada pelo Décimo Primeiro Circuito em janeiro de 2025, mas os compradores de leads ainda enfrentam ações do TCPA por consentimento fraco. Copie o fluxo de consentimento, nunca uma lista de leads comprada.
- **Alegações de preço:** alegações do tipo "economize até US$ X" precisam de comprovação conforme as regras estaduais e a lei da FTC.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Fluxo de cotação mais curto com o preço mostrado mais cedo | **cro**, **signup** |
| Landing pages por estado e linha com conteúdo real de taxas e coberturas | **programmatic-seo**, **seo-audit** |
| Follow-up de cotações abandonadas com consentimento em conformidade | **emails**, **sms** |
| Parcerias embutidas com empresas que já detêm o momento da necessidade | **co-marketing** |
| Posicionamento em comparadores e listas de "melhor seguro [linha]" | **competitors**, **public-relations** |
| Oferta de pacote na cotação e na renovação | **offers**, **pricing** |
| Calculadoras de valores e custos de cobertura | **free-tools** |

## Métricas a Perguntar

- **Taxa de início e de conclusão de cotação:** visitantes que iniciam uma cotação e inícios que chegam a um preço.
- **Taxa de emissão (bind rate):** cotações que viram apólices.
- **Custo por apólice emitida:** gasto de marketing dividido pelas apólices emitidas, por canal.
- **Crescimento de prêmio emitido:** por estado e linha.
- **Retenção e taxa de renovação:** apólices renovadas ao fim da vigência.
- **Apólices por domicílio:** profundidade de pacotes.
- **Sinistralidade por canal:** se um canal traz risco lucrativo, não apenas volume.
