# SaaS: Pacote de Teardown

Carregue este pacote quando o alvo vende software por assinatura ou uso: ferramentas product-led, plataformas sales-led, ferramentas para desenvolvedores e apps de IA. O crescimento aqui se acumula pelo próprio produto, então o plano gratuito, as integrações e o movimento de vendas importam tanto quanto o site de marketing.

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

- Subdomínios `app.`, `dashboard.`, `console.` ou `api.` no `teardown.mjs subdomains <domain>` e um caminho `/login` ou `/signup` no sitemap.
- Uma página `/pricing` com planos por usuário (seat), por uso ou por crédito e um plano gratuito ou trial.
- Famílias de páginas como `/integrations`, `/templates`, `/changelog`, `/docs`, `/vs`, `/alternatives`.
- Scripts de analytics de produto e de ciclo de vida no `teardown.mjs stack <domain>` (Segment, PostHog, Amplitude, Intercom, Customer.io).
- `teardown.mjs detect <domain>` devolve indícios de SaaS a partir desses padrões.
- **Subtipo:** um CTA "Agende uma demo" antes de "Comece grátis" indica sales-led. Documentação, uma referência de API e um link de npm ou GitHub indicam uma ferramenta para desenvolvedores. Preço baseado em créditos e nomes de modelos na página de preços indicam um app de IA.

## O Que Impulsiona o Crescimento Aqui

- **Product-led:** os cadastros vêm de busca, templates e compartilhamento; a receita vem de usuários gratuitos que atingem um limite ou convidam um time. Examine bem os limites do plano gratuito e o que quem não é usuário vê.
- **Sales-led:** o pipeline vem de outbound, busca paga em termos de alta intenção, eventos, parceiros e cobertura de analistas. O processo de vendas e quem eles miram importam mais do que a home.
- **Ferramentas para desenvolvedores:** a adoção começa na documentação, no GitHub, em registros de pacotes e, agora, em assistentes de código com IA. O tráfego de busca na documentação e os downloads de pacotes antecedem a receita.
- **Apps de IA:** o crescimento muitas vezes vem em picos de lançamentos, posts de fundadores e demos de criadores e depois depende da retenção. Verifique se a curva se sustenta depois de cada pico.
- **Expansão:** em SaaS maduros, boa parte do crescimento vem de contas existentes (usuários, uso, upgrades) e não de novos logos. Procure planos para times e enterprise, complementos de uso e limites de "Fale com vendas" adicionados ao longo do tempo.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| Limites do plano gratuito ao longo do tempo | `teardown.mjs history <domain>/pricing` e as capturas arquivadas (abra as capturas para ver os limites, já que o comando só compara preços) | Quando afrouxaram ou apertaram o plano gratuito, uma alavanca de crescimento comum. Cada mudança vira um movimento |
| ★ Listagens em marketplaces de integrações | Zapier, Slack, HubSpot, Salesforce AppExchange, Atlassian Marketplace, Chrome Web Store; Wayback para datas das listagens | Distribuição pelos usuários de outros produtos. Cada nova listagem é um movimento datado |
| Tamanho da galeria de templates | `teardown.mjs sitemap-growth <domain>`, lendo a família `/templates` | Um motor de busca e ativação; a data de lançamento e a taxa de crescimento |
| Cadência do changelog | A página do changelog e seu arquivo | Velocidade de entrega e quais lançamentos foram anunciados como momentos de marketing |
| ★ Experimentos no lado do cliente | `teardown.mjs experiments <domain>` | Testes A/B em execução, muitas vezes com nomes legíveis (padrões de preço, etapas de onboarding): o roadmap de testes deles |
| Páginas de comparação | Famílias `/vs`, `/alternatives`, `/compare` do `site` | Quais concorrentes eles miram e quando começaram |
| Tráfego de busca na documentação | Palavras-chave ranqueadas em `docs.` ou `/docs` na ferramenta de SEO | Para ferramentas de desenvolvedores, o principal topo de funil |
| Adoção de pacotes e repositórios | Stars e contribuidores do GitHub ao longo do tempo, contagens de pulls de npm, PyPI ou Docker | Adoção por desenvolvedores que antecede a receita de ferramentas para devs |
| ★ Presença em assistentes de IA | O rastreador de prompts, além de perguntar a assistentes de código como fazer a tarefa que o produto resolve | Se as ferramentas de IA recomendam ou escrevem código para o produto |
| Posicionamento em sites de reviews | Grades de categorias do G2 e Capterra e número de reviews ao longo do tempo | Credibilidade no mid-market; picos de reviews coincidem com campanhas de reviews (muitas vezes cronometradas antes de um relatório trimestral do G2) e viram movimentos |
| ★ Mudanças de unidade na página de preços | Páginas de preços arquivadas: de por usuário para por uso, créditos ou preço por resultado | Uma mudança de empacotamento, muitas vezes o maior movimento datado em ferramentas de IA e baseadas em uso |
| ★ Documentos de empresas de capital aberto | `teardown.mjs filings <company>` para pares de capital aberto | Número real de clientes, gasto de vendas e marketing e divulgações de retenção para conferir estimativas |
| Contratação de vendas | Vagas de SDRs, AEs, engenheiros de soluções, por região | Uma migração para sales-led ou um novo mercado, datado pela primeira publicação |
| Programa de parceiros e afiliados | `/partners`, `/affiliates` e `stack` (PartnerStack, Rewardful, Tolt) | Distribuição por agências e afiliados e a recompensa |

## Entrando por Dentro

Com aprovação, sob a identidade real do usuário:
- **Plano gratuito ou trial:** tempo até o primeiro resultado, as perguntas do onboarding (revelam a segmentação) e o primeiro convite de upgrade. Anote se o produto pede que você convide colegas e quando.
- **Limites:** atinja o limite gratuito e tire screenshot da barreira de upgrade e do plano que ela empurra.
- **Convites de usuários e de uso:** adicione um segundo workspace ou projeto se for gratuito e veja como a expansão é acionada.
- **Sales-led:** agende uma demo apenas sob o nome do usuário. Registre o roteamento (calendário instantâneo ou "entraremos em contato"), a velocidade de resposta e a sequência de follow-up.
- **E-mails de ciclo de vida:** registre a sequência do trial, especialmente o dia antes e depois do fim do trial.
- Não crie contas extras para esticar um trial gratuito e não use a API de formas que os termos proíbem.

## Regras que Limitam a Cópia

- **Os termos de serviço** muitas vezes proíbem concorrentes de se cadastrar ou fazer benchmarking. Leia-os primeiro (veja go-inside).
- **Plataformas de reviews:** o G2 e o Capterra têm regras sobre reviews incentivadas. Copie a estrutura do programa, não qualquer incentivo que viole a política deles.
- **Páginas de comparação:** as alegações sobre um concorrente nomeado devem ser precisas e atuais. Alegações comparativas falsas criam risco jurídico sob a lei de publicidade (a FTC nos EUA e equivalentes em outros lugares); consulte um advogado para comparações agressivas.
- **Abordagem por e-mail:** o CAN-SPAM define as regras dos EUA para e-mail comercial (cabeçalhos precisos, um endereço físico, um opt-out funcional). A GDPR e a PECR restringem o e-mail não solicitado na UE e no Reino Unido de forma mais rígida. Copie o desenho da sequência, não uma lista.
- **Marcas registradas:** segundo a política de marcas do Google Ads, dar lance no nome da marca de um concorrente como palavra-chave é permitido, mas o titular pode abrir uma reclamação que restringe o uso da marca no texto do anúncio. A lei de marcas ainda se aplica além da política da plataforma; consulte um advogado.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Família de páginas de templates ou casos de uso | **programmatic-seo** |
| Páginas de comparação e de alternativa | **competitors** |
| Limites do plano gratuito e a barreira de upgrade | **pricing**, **paywalls** |
| Primeiro resultado mais rápido e convites de colegas | **onboarding**, **signup** |
| Listagens de integrações e co-marketing | **co-marketing**, **directory-submissions** |
| Sequência de e-mails de trial e ciclo de vida | **emails** |
| Aparecer em respostas de IA e assistentes de código | **ai-seo** |
| Programa de afiliados e parceiros de agências | **referrals** |

## Métricas a Perguntar

- **Taxa de cadastro para ativação:** parcela dos cadastros que alcançam o primeiro resultado relevante.
- **Conversão de gratuito para pago:** parcela dos usuários gratuitos ou em trial que pagam e quanto tempo leva.
- **Net revenue retention:** receita de uma coorte um ano depois, incluindo expansão e churn.
- **Payback do CAC:** meses de margem bruta para recuperar o custo de adquirir um cliente.
- **Pipeline por origem:** para sales-led, a parcela do pipeline qualificado vinda de cada canal.
- **Time to value:** minutos ou dias do cadastro ao primeiro resultado.
- **Expansão de usuários ou de uso:** crescimento de usuários ou uso dentro das contas pagantes.
