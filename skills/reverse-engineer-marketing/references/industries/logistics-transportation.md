# Logística e Transporte: Pacote de Teardown

Carregue este pacote para corretores de frete (freight brokers), 3PLs e prestadores de fulfillment, transportadoras rodoviárias, empresas de last mile e courier, agentes de carga (freight forwarders) e freight tech. As empresas de logística operam dois funis ao mesmo tempo: um para embarcadores que compram capacidade e outro para as transportadoras ou motoristas que a fornecem. Os dados de registro federais tornam público boa parte do crescimento delas.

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

- "Peça uma cotação", "Envie conosco" e "Rastreie uma carga" ao lado de "Transportadoras", "Transporte conosco" ou "Dirija para nós"
- Números USDOT e MC no rodapé ou na página de transportadoras
- Páginas de recrutamento de motoristas com pagamento, tempo em casa, bônus de adesão e formulários "Candidate-se em minutos"
- Portais de onboarding de transportadoras (pacotes de cadastro, envio de seguro, termos de quick-pay) e links de load boards
- Mapas de localização de armazéns, páginas de integração com Shopify e marketplaces e preço por pedido para fulfillment
- `teardown.mjs detect <domain>` sinaliza números USDOT e MC e CTAs de embarcadores, transportadoras e motoristas

## O Que Impulsiona o Crescimento Aqui

- **O ciclo do frete move todo mundo.** Tarifas spot, tarifas de contrato e capacidade oscilam em ciclos de vários anos. Um corretor que cresceu rápido em um mercado apertado pode estar encolhendo em um mercado frouxo. Compare o alvo com o ciclo antes de creditar qualquer movimento.
- **Capacidade é metade do funil.** Corretores vencem pelo relacionamento com transportadoras; transportadoras vencem pelos motoristas. O gasto com recrutamento de motoristas e a velocidade de onboarding de transportadoras muitas vezes decidem quanta carga eles conseguem aceitar.
- **O crescimento com embarcadores roda em RFPs e routing guides.** Temporadas anuais de licitação e entrar no routing guide de um embarcador importam mais do que leads inbound para cargas de médio porte e enterprise.
- **3PLs de fulfillment crescem por plataformas de ecommerce.** Integrações, listagens em lojas de apps e parcerias com agências trazem marcas; o número de armazéns limita quantas.
- **O número de vendedores é o motor dos corretores.** Muitas corretoras crescem contratando e fazendo evoluir agentes de frete e gerentes de contas, muitas vezes com programas de agentes que dividem a receita.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Datas de autoridade operacional | Snapshot de empresa do FMCSA SAFER e registros de Licensing and Insurance; o dataset FMCSA Authority History em data.transportation.gov | Quando cada número MC foi concedido, revogado ou restabelecido. Novas autoridades para novas entidades datam expansões; cada uma vira um movimento no moves.csv |
| ★ Tamanho da frota ao longo do tempo | Snapshots do SAFER (unidades de tração, motoristas, quilometragem da atualização bienal MCS-150), com o Wayback para capturas mais antigas | Crescimento real da frota de transportadoras, não estimativas |
| Histórico de segurança | Dados SMS e CSA do FMCSA, inspeções e acidentes | Se o crescimento veio com problemas de segurança que limitam os embarcadores dispostos a usá-los |
| ★ Intensidade do recrutamento de motoristas | As páginas de motoristas deles, portais de vagas para CDL e sites de empregos; `teardown.mjs history <url>` na página de pagamento | Bônus de adesão, mudanças de pagamento e para quantas rotas contratam. Saltos de bônus sinalizam investidas de capacidade |
| Presença em load boards | Perfis públicos de corretores e notas em load boards e serviços de avaliação de corretores | Como as transportadoras os avaliam em rapidez de pagamento e honestidade, o que afeta a capacidade |
| Termos de onboarding de transportadoras | A página de transportadoras e o pacote de cadastro | Taxas de quick-pay, prazos de pagamento e ferramentas oferecidas às transportadoras |
| Licenças de intermediários marítimos | A lista da Federal Maritime Commission de intermediários de transporte marítimo licenciados | Status de NVOCC e agente de carga licenciados, com datas |
| Parceria EPA SmartWay | A lista pública de parceiros SmartWay da EPA | Credenciais de sustentabilidade que os embarcadores pedem em RFPs |
| Pegada de armazéns | Capturas do Wayback da página de unidades; notícias locais sobre novas instalações | Capacidade de fulfillment adicionada por mês |
| Integrações de ecommerce | Shopify App Store e listagens de parceiros em marketplaces | Quando cada integração foi lançada e as reviews dela |
| ★ Cases e logos de embarcadores | Wayback da página de clientes | Verticais e portes de embarcadores que conquistam ao longo do tempo |
| Programas de agentes de frete | Páginas "Torne-se um agente" e vagas de agentes | Modelos de divisão de receita usados para adicionar capacidade de vendas |
| Captação e aquisições | `teardown.mjs filings <company>` (Form D para captações privadas) e imprensa | Capital levantado e corretoras adquiridas, datados |

## Entrando por Dentro

- **Nada de cargas ou cotações falsas.** Um pedido de cotação ou uma carga publicada custa tempo real a um corretor ou transportadora. Peça uma cotação apenas se o usuário de fato despacha cargas, com aprovação.
- Se o usuário é um embarcador real, registre a velocidade da cotação, como o preço é apresentado (all-in vs. por itens), as atualizações de rastreamento e o follow-up de vendas.
- Leia a página pública de cadastro de transportadoras e o pacote. Não inicie o onboarding de transportadora se passando por uma transportadora falsa e nunca envie o número USDOT ou MC de outra pessoa.
- Para 3PLs de fulfillment, use a calculadora pública de preços e a documentação de integração. Agende uma ligação de vendas apenas sob a identidade real do usuário.

## Regras que Limitam a Cópia

- **Registro no FMCSA:** corretores precisam de autoridade operacional própria e de uma fiança de US$ 75.000 (surety bond) ou trust (BMC-84 ou BMC-85). Copiar um modelo de corretor sem autoridade é ilegal.
- **Double brokering e fraude:** re-corretar cargas sem autorização e usar a identidade de outra empresa são ilegais e um foco crescente de fiscalização. Não copie nenhum "hack de capacidade" que dependa disso.
- **Anúncios de recrutamento de motoristas:** as alegações de pagamento devem ser precisas, e verificações de antecedentes caem no Fair Credit Reporting Act. Enviar mensagens a motoristas exige consentimento do TCPA.
- **Alegações a embarcadores:** alegações de pontualidade e de índice de avarias em RFPs e anúncios precisam de evidência.
- **Segurança:** o marketing não pode prometer níveis de serviço que exijam violar as regras de horas de serviço.
- Consulte um advogado antes de copiar um modelo de divisão de receita com agentes ou de corretor.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Um funil de recrutamento de motoristas com pagamento claro, candidatura rápida e follow-up por mensagem | **signup**, **sms** |
| Páginas de rotas e cidades para buscas de embarcadores ("frete de [cidade] para [cidade]") | **programmatic-seo** |
| Ferramentas de cotação instantânea para embarcadores | **free-tools**, **cro** |
| Listas de prospecção de RFPs e routing guides para embarcadores-alvo | **prospecting**, **sales-enablement** |
| Integrações com plataformas de ecommerce e listagens em apps para fulfillment | **co-marketing**, **directory-submissions** |
| Programas de indicação e fidelidade para transportadoras | **referrals** |
| Cases de embarcadores por vertical | **sales-enablement** |

## Métricas a Perguntar

- **Cargas por dia** ou embarques por mês e receita por carga
- **Margem bruta por carga:** para corretores, a tarifa do embarcador menos a tarifa da transportadora
- **Base de transportadoras:** transportadoras ativas e novos cadastros de transportadoras por mês
- **Rotatividade de motoristas** e custo por motorista contratado
- **Aceitação de tenders:** parcela das cargas de contrato aceitas
- **Coleta e entrega no prazo**
- **Fulfillment:** pedidos por mês, custo por pedido e churn de clientes
