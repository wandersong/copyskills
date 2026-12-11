# Serviços de Cuidado: Pacote de Teardown

Carregue este pacote quando o alvo presta cuidados a pessoas: residências para idosos, home care, atendimento domiciliar de saúde, cuidados paliativos (hospice), creches e educação infantil, ou aulas particulares em casa e centros de aprendizagem operados como serviço local. O crescimento aqui passa por famílias e por quem indica. O comprador costuma ser um filho adulto ou um pai/mãe, a decisão é emocional e urgente, e agências de indicação, hospitais e registros de licenciamento moldam quem é escolhido.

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

- "Agende uma visita", "avaliação gratuita em domicílio", "consulte disponibilidade" ou "entre na lista de espera" como principais chamadas para ação.
- Páginas de unidades ou de comunidades com níveis de cuidado (vida independente, vida assistida, cuidados com memória), listas de serviços (companhia, cuidados pessoais, enfermagem especializada) ou faixas etárias e salas, no caso de creches.
- Páginas de preços que dizem "a partir de" ou "fale conosco", além de páginas de pagamento sobre seguro de cuidados de longo prazo, waivers do Medicaid, benefícios para veteranos ou subsídios para creche.
- Declarações de licenciamento e números de licença no rodapé e "certificado pelo Medicare" para home health e hospice.
- Marcas de franquia com muitos territórios locais (`/locations/<city>`). `teardown.mjs detect <domain>` e `teardown.mjs site <domain>` sinalizam a maior parte disso.

## O Que Impulsiona o Crescimento Aqui

- **O pagador divide o modelo.** O Medicare cobre home health e hospice mediante prescrição médica, então esses segmentos crescem por indicações de hospitais e médicos. Home care não médico e a maior parte da vida assistida são pagos pela família, por seguro de cuidados de longo prazo ou por waivers do Medicaid, então crescem por famílias, busca e agências de colocação. Creches vivem de pagamento privado e subsídios estaduais.
- **Agências de colocação e de indicação ficam no meio.** Serviços de colocação de idosos e marketplaces de cuidado coletam consultas de famílias e as repassam a prestadores, muitas vezes por uma taxa de indicação. A dependência do prestador em relação a elas é um custo e um risco.
- **Ocupação e capacidade são a restrição real.** Residências para idosos crescem preenchendo unidades, home care contratando cuidadores, creches por vagas licenciadas e proporção de equipe. Sinais de contratação e capacidade muitas vezes explicam a curva melhor do que o marketing.
- **Reviews e inspeções carregam a decisão.** As famílias leem reviews, classificações governamentais por estrelas e relatórios de inspeção antes de ligar.
- **A densidade local importa.** Franquias e redes crescem território por território, e as relações de indicação com hospitais, médicos e escolas locais se acumulam.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Classificações e inspeções governamentais | CMS Care Compare e CMS Provider Data Catalog para home health, hospice e casas de repouso; consultas estaduais de licenciamento e inspeção para vida assistida e creches | Classificações por estrelas, resultados de vistorias, deficiências e capacidade: fatos públicos que as famílias veem primeiro |
| ★ Registros de licenciamento | Bases estaduais de licenciamento (capacidade licenciada, datas de licença, autuações) | Novas unidades e vagas ou leitos licenciados, datados como movimentos no moves.csv |
| Número de unidades e territórios | Capturas do Wayback da página de unidades; `teardown.mjs sitemap-growth <domain>` | Ritmo de expansão e aquisições |
| Presença em colocação e marketplaces | Perfis em serviços de colocação de idosos e marketplaces de cuidado, sites de busca de creches | Dependência de agências de indicação e onde as famílias os encontram |
| Reviews específicas de cuidado | Sites de reviews de residências para idosos e home care, marketplaces de cuidado, além da API oficial do Places ou leitura manual para o Google | Velocidade de reviews por unidade; picos são campanhas |
| ★ Contratação de cuidadores e equipe | Páginas de carreiras e portais de vagas, por unidade | Crescimento de capacidade e se a contratação é o gargalo |
| Páginas de preços e pagamento | `teardown.mjs history <url>` nas páginas de preços; Wayback das páginas de formas de pagamento | Mudanças de preço e quando adicionaram opções de Medicaid, VA ou subsídio |
| Programas de parceiros de indicação | Páginas para hospitais, médicos, responsáveis por altas hospitalares ou escolas | Motores de indicação profissional |
| Conteúdo para quem decide pela família | Guias sobre como pagar pelo cuidado, como escolher uma creche, sinais de alerta; `teardown.mjs sitemap-growth <domain>` | O motor de busca deles e quando foi lançado |
| Busca paga e social | `teardown.mjs sc-ads <name> --domain <domain>` e as bibliotecas de anúncios | Quais níveis de cuidado e unidades eles pagam para preencher |
| Eventos de visita e portas abertas | Páginas de eventos e posts sociais | O principal evento de conversão deles e sua cadência |
| Rastreamento de chamadas | `teardown.mjs phones <url>` | Quais canais eles rastreiam separadamente |

## Entrando por Dentro

- **Não agende visitas ou avaliações de que você não precisará.** Uma visita a uma residência para idosos ou uma avaliação em domicílio toma o tempo de um diretor de vendas ou de uma enfermeira. Agende apenas se o usuário realmente precisar do cuidado para a própria família.
- **Não envie consultas a serviços de colocação para fazer pesquisa.** Uma consulta é repassada a vários prestadores e dispara ligações para o usuário.
- Com aprovação e uma necessidade genuína: agende uma visita ou peça informações sob o nome real do usuário e registre o tempo de resposta, a cadência de follow-up, as perguntas feitas, a transparência de preços e as ofertas de depósito ou de mudança.
- Nunca compartilhe dados de saúde, idade ou família de terceiros. Nunca fotografe moradores ou crianças.

## Regras que Limitam a Cópia

- **Indicações do Medicare e do Medicaid:** o Anti-Kickback Statute federal proíbe pagar por indicações de pacientes cobertos por programas federais de saúde. Programas de indicação de home health e hospice precisam de revisão jurídica.
- **Regras para agências de colocação:** alguns estados regulam agências de colocação e indicação de idosos. Washington e Oregon, por exemplo, exigem a divulgação de taxas e relacionamentos. Confira as regras estaduais antes de operar ou depender de um modelo de taxa de indicação.
- **Licenciamento e publicidade:** os estados restringem como prestadores sem licença podem se chamar ("vida assistida", "creche licenciada"), e muitos exigem números de licença nos anúncios.
- **Saúde e privacidade:** a HIPAA se aplica a prestadores de home health e hospice, então valem os limites de rastreamento do pacote de saúde. Fotos e histórias de crianças exigem consentimento dos pais.
- **Reviews:** a regra da FTC sobre reviews de consumidores se aplica, e as famílias muitas vezes postam em nome de um morador; não solicite reviews em troca de descontos.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Guias para quem decide pela família (como pagar pelo cuidado, como escolher o cuidado) | **content-strategy**, **lead-magnets** |
| Páginas de unidades com classificações, licenciamento e equipe real | **programmatic-seo**, **schema** |
| Programa de visitas e portas abertas com follow-up | **events**, **emails** |
| Programa de parceiros de indicação profissional | **co-marketing**, **sales-enablement** |
| Programa de reviews para famílias depois da mudança ou da matrícula | **referrals** |
| Mensagens de lista de espera e de capacidade para unidades lotadas | **cro**, **copywriting** |
| Recrutamento de cuidadores como canal de marketing | **ads**, **social** |

## Métricas a Perguntar

- **Taxa de ocupação ou de matrícula:** unidades preenchidas, clientes atendidos ou vagas preenchidas, por unidade.
- **Taxa de consulta para visita ou avaliação** e **taxa de visita para mudança ou matrícula.**
- **Custo por mudança ou novo cliente:** por canal, incluindo taxas de colocação.
- **Mix de origem das indicações:** famílias, agências de colocação, hospitais e médicos, busca.
- **Tempo de permanência ou de relacionamento com o cliente:** meses por morador, cliente ou criança.
- **Contratação e rotatividade de cuidadores:** a restrição de capacidade do home care.
