# Exemplo — Plano de Marketing v1 da Quietude

**Este é um exemplo ilustrativo de referência para a skill `/marketing-plan`.** Baseia-se em um projeto real de fCMO para uma plataforma de bem-estar híbrida de hardware e software. **Nomes, domínios e detalhes identificáveis foram alterados** — aqui o cliente se chama "Quietude" e os membros do time foram renomeados (Alex / Sam / Casey / Devon). Os números do funil, o orçamento e as lições estruturais preservam o formato do projeto original, para que o exemplo mantenha o seu valor didático.

Use a sua especificidade — movimentos com responsável atribuído, ideias descartadas com motivos e decisões em aberto nomeadas — ao redigir um novo plano. Adapte o mix de canais, o tamanho das seções e os números ao cliente.

**Arquétipo da Quietude:** Híbrido hardware + software com uma camada de credibilidade deep tech / clínica. Veja `references/client-types.md` para os padrões de arquétipos.

**Contexto do estágio de funding:** Pré-fechamento do seed (no meio da captação de um seed de US$ 3 milhões). Tier 1 conforme `references/funding-stage-unlocks.md`. US$ 0 de orçamento pago; apenas orgânico + lifecycle + embaixadores.

**O que foi forte neste plano:**
- O quadro estratégico (Seção 2) se apoiou no próprio enquadramento do fundador, meditação vs. regulação, como pilar de conteúdo
- O estado atual (Seção 3) incluiu a rubrica de auditoria de 17 seções pontuada a partir dos materiais existentes (nenhuma auditoria formal foi feita)
- O roadmap de 90 dias (Seção 9) tinha movimentos com responsável atribuído, não só ações
- A stack de ops (Seção 11) incluiu uma prova operacional concreta (Customer.io MCP usado ao vivo por um fundador não técnico na call de kickoff)
- O banco de ideias táticas (Seção 12) cruzou as 139 ideias do marketing-ideas com o AARRR + o status específico da Quietude, incluindo 23 descartes explícitos com justificativa

## Conteúdo
- [1. Resumo executivo](#1-resumo-executivo)
- [2. Quadro estratégico](#2-quadro-estratégico)
- [3. Estado atual](#3-estado-atual)
- [4. Aquisição](#4-aquisição)
- [5. Ativação](#5-ativação)
- [6. Retenção](#6-retenção)
- [7. Referral](#7-referral)
- [8. Receita](#8-receita)
- [9. Roadmap de 90 dias](#9-roadmap-de-90-dias)
- [10. Visão de 12 meses](#10-visão-de-12-meses)
- [11. Stack de operações de marketing](#11-stack-de-operações-de-marketing)
- [12. Banco de ideias táticas: referência cruzada das 139 ideias](#12-banco-de-ideias-táticas--referência-cruzada-das-139-ideias)
- [13. Mensuração, RACI, decisões em aberto, apêndice](#13-mensuração-raci-decisões-em-aberto-apêndice)

---

# Quietude — Plano de Marketing v1

**Preparado por:** Casey Reed (fCMO)
**Para:** Alex, Sam e o time da Quietude
**Data:** 2026-05-27
**Status:** Rascunho v1 — para revisão do time

## 1. Resumo executivo

A Quietude construiu algo raro: um produto clinicamente validado, coerente com a marca e liderado pelos fundadores, em uma categoria que ainda não tem nome. A oportunidade dos próximos doze meses não é inventar um motor de marketing do zero — é **converter a gravidade orgânica que já existe em um funil mensurável e repetível** e, depois, colocar a aquisição paga por cima desse funil quando a rodada seed fechar.

**Três grandes apostas, ranqueadas por alavancagem:**

1. **Conserte o vazamento antes de despejar mais água.** O formato do funil do Dia 1 → Dia 35 (1,34% → 5,46%) nos diz que o produto converte quando há tempo e contato. O que falta é um momento de primeira sessão que funcione (o headphone gate está matando a conversão) e uma camada de lifecycle para entregar o contato. Essas duas peças — a reconstrução do onboarding e os fluxos do Customer.io publicados — destravam todo o resto.
2. **Componha os fossos que a Quietude já tem.** Estudo clínico revisado por pares, PR com influenciador de longevidade, 15 mil participantes de eventos ao vivo, a voz do fundador Alex — são geradores de links, pilares de conteúdo e âncoras de credibilidade que a maioria das marcas de bem-estar mataria para ter. Estão subaproveitados. SEO, conteúdo e otimização da App Store os traduzem em superfície de busca e descoberta.
3. **Construa o sistema operacional fundadores-e-fCMO que permite a um time de 4 pessoas fazer marketing como um de 20.** É o que torna o plano realmente executável no tamanho de time e no burn da Quietude — ferramentas agênticas por cima de Customer.io, Shopify, App Store, Stripe, GitHub e da biblioteca de skills de marketing nos permitem entregar sem contratar.

**Como são os doze meses, de forma plausível:**

- O app passa de beta para GA. O onboarding converte com ganho relevante sobre a base de hoje.
- 4 pilares de conteúdo de SEO fincados, com o Pilar 1 (Regulação do Sistema Nervoso) e o Pilar 2 (Sono + Máscara de dormir) ranqueando em palavras-chave Tier 1.
- Lifecycle completo no ar no Customer.io: onboarding, reengajamento de inativos, pós-compra de hardware, opt-ins da central de assinatura.
- Programa de embaixadores no ar com 15–25 hosts ativos. Primeiro piloto de certificação Quietude Guides rodado.
- A cunha da máscara de dormir vendendo em escala pela Shopify, com um caminho limpo de ativação hardware → app. CAC combinado medido e acompanhado.
- Aquisição paga rodando após o fechamento do seed, com US$ 5–10 mil/mês de orçamento de teste inicial, escalando para US$ 20–50 mil/mês se as unit economics se validarem.
- A narrativa da Série A se escreve sozinha: evidência clínica + ganho de ativação + composição do lifecycle + primeiros casos de referência de instalações B2B.

**As prioridades dos 90 dias** (que o restante deste documento operacionaliza):

1. Matar o headphones gate. Entregar a correção de base esta semana.
2. Rodar o teste de onboarding com três variantes. Encontrar o vencedor de ativação.
3. Publicar os Flows 6 (pós-compra da máscara de dormir) e 4 (usuário inativo) do Customer.io — segurar o Flow 2 (onboarding) até a UI do app estabilizar.
4. Reescrever a listagem da App Store no tom de voz da marca da Quietude. O ativo de maior alavancagem fora do site neste momento.
5. Fincar a base de SEO: consolidar em `quietude.app`, publicar o hub do Pilar 1 + 3 satélites, publicar a landing page do estudo de psicofisiologia revisado por pares.
6. Lançar o programa de embaixadores com os ~5 inbound que estão esperando.

Todo o resto se compõe em cima desses seis.

---

## 2. Quadro estratégico

Esta seção destila posicionamento, ICP e tom de voz da marca no que o time precisa ter em mente durante a execução. O detalhe completo está em `marketing-os.md`, `icp.md` e `sound-philosophy.md`.

### O que a Quietude é, em uma frase

Uma plataforma de inteligência do sistema nervoso — áudio espacial clinicamente validado + companheira de reflexão com IA (Mira) + hardware + instalações em espaços + rede de praticantes. *"Começamos pelo som. Expandimos para todos os sentidos. Terminamos nas cidades."*

### A categoria que estamos reivindicando (e defendendo)

A Quietude não se encaixa na categoria de apps de meditação, na de áudio para foco nem na de tecnologia do sono. A marca faz uma afirmação mais forte: **regulação do sistema nervoso de baixo para cima por meio de áudio espacial**, com evidência clínica como prova e credibilidade somática como defesa.

O enquadramento que define a categoria, segundo Alex (2026-05-19): **A meditação é de cima para baixo. A Quietude é de baixo para cima.** A meditação usa a mente para comandar o corpo — um kung fu mental que falha justamente com as pessoas que mais precisam de ajuda, porque o córtex pré-frontal está desligado sob estresse. A Quietude entra pelo tronco encefálico, antes da mente pensante. O corpo responde antes de precisar tentar. (Tratamento completo como pilar de conteúdo em `meditation-vs-regulation.md`.)

Esta é a mensagem estratégica mais importante. Ela pertence à copy da App Store, ao onboarding, ao e-mail de lifecycle, ao conteúdo de SEO, aos argumentos dos embaixadores e ao seed deck.

### Para quem somos (ICP D2C, destilado)

Profissionais de alto desempenho superestimulados, 25–45 anos, urbanos (Bay Area, NYC, Londres, Berlim, Austin). Profissionais de tecnologia, fundadores, criadores, acadêmicos, designers, consultores. Frequentemente neurodivergentes (TDAH, HSP, superdotados). Compradores sofisticados de bem-estar — já investiram muito na própria vida interior.

**O problema declarado:** *"Não consigo desligar o meu cérebro. Já testei apps de meditação. Não funcionam."*

**O problema real:** Superestimulação, não falta de motivação. O dom deles (pensar rápido) virou uma maldição. Eles precisam de permissão para parar de otimizar — inclusive o próprio descanso.

**O que eles realmente estão comprando:** a *sensação* de estabilidade, indulgência sensorial, rituais bonitos, eficácia sem esforço, um atalho luxuoso para o gênio a que não conseguem ter acesso no caos.

### A lógica do modelo de negócio (conforme o seed deck)

**O B2B semeia o mercado. O D2C colhe.** Uma instalação em um espaço coloca a Quietude diante de ~20 mil pessoas/ano a um custo de ~US$ 17 mil → 5% convertem em assinaturas → ~US$ 430 mil/ano por espaço. Seis canais que se compõem (referral, Guides, conteúdo, hosting em casa, PR, comunidade) fazem o CAC tender a zero até o Ano 3. Ano 5: 75% das novas assinaturas vêm de canais de custo próximo de zero.

**Escopo do fCMO conforme o kickoff: liderado pelo D2C.** O Alex é dono das vendas B2B por meio de eventos/rede/credibilidade do fundador. A alavancagem do fCMO está no lado D2C do app/hardware. Este plano reflete essa divisão — o B2B é reconhecido como o motor de colheita, mas não é tratado como superfície principal de trabalho.

### Tom de voz da marca (o inegociável)

Conforme o Marketing OS:
- **Tom.** Autoritativo, porém acessível. Íntimo, porém profissional. Revolucionário, porém com os pés no chão. A autoridade vem da experiência vivida, não da explicação.
- **Falar a partir do corpo, não da mente.** Cada frase restaura a segurança somática e a orientação. A linguagem abre espaço em vez de fechar significado.
- **Vocabulário SIM:** Vivacidade, vida interior, sistema nervoso, som espacial, ressonância, segurança somática, clareza incorporada, ritmo natural, orientação, iniciação, dizer a verdade.
- **Vocabulário NÃO:** Zen, chill, vibes, "alta vibração", bypass espiritual, clichês de meditação, linguagem didática/explicativa, "deixa eu explicar por que isso funciona".
- **Método central: Reflexão Iniciática.** O propósito da escrita não é explicar nem convencer — é mudar o estado interno de quem lê. O resultado deve ser *"algo em mim se moveu"*, não *"eu entendi esse conceito"*.
- **Regra de CTA:** Nunca pressionar. "Não lembramos. Convidamos."

Esta regra restringe toda peça de copy em todos os estágios do AARRR. Na dúvida: reescreva a partir do corpo.

---

## 3. Estado atual

É daqui que estamos partindo — time, orçamento, o que já está em movimento, o que está travado, pontuado pela rubrica de 17 seções do CF Marketing Audit.

### Composição do time (superfície de atuação em marketing)

| Pessoa | Papel | Superfície de atuação em marketing |
|---|---|---|
| **Alex** | Cofundador, CEO | Dono de: LinkedIn pessoal, eventos ao vivo, vendas B2B, narrativa do fundador, relações com investidores, autoria do tom de voz da marca |
| **Sam** | Cofundador, CXO | Dono de: credibilidade clínica/somática, curadoria do tom de voz da marca, ângulo somático na revisão de copy, rede de praticantes |
| **Devon** | Dev Lead | Dono de: construção de produto/UI, instrumentação, integração de eventos no Customer.io, deploy na App Store |
| **Ed Dorsey** | Advisor de Design | Cadência consultiva (ex-Apple/Airbnb/Strava) |
| **Emily Babich** | Estratégia Criativa | Cadência consultiva |
| **Matt Mikkelsen** | Gravação de campo | Biblioteca de áudio, não é marketing |
| **Casey Reed** | fCMO | Estratégia, lifecycle, SEO, testes de onboarding, conteúdo, programa de embaixadores, stack de ops |

**Ainda sem contratação dedicada de marketing.** A primeira contratação provavelmente virá após o fechamento do seed (candidata para o T3 2026): um gerente de marketing de lifecycle + conteúdo que seja dono, no dia a dia, do Customer.io, da produção de conteúdo de SEO e das operações dos embaixadores.

### Orçamento de marketing (atual)

- **Aquisição paga:** US$ 0. Confirmado pelo Alex, 2026-05-20: *"UA D2C até agora: meus posts pessoais no LinkedIn, eventos ao vivo da Quietude, boca a boca orgânico e descoberta orgânica na App Store."* Nenhuma camada paga.
- **Stack de ferramentas:** assinatura do Customer.io, Shopify (loja da máscara de dormir), App Store Connect, GA4 (ou pendente), Stripe, Notion, Dub.co (atribuição de embaixadores). Estimativa de ~US$ 500–1.500/mês somados.
- **Retainer do fCMO:** projeto de Casey Reed.
- **PR:** Sem PR pago. Vento a favor orgânico do influenciador de longevidade, angels de tecnologia de consumo + rede de laboratórios de foundation models.

**Implicação:** O plano de 90 dias precisa produzir ganhos sem acionar nenhuma alavanca paga. Tudo nas próximas 12 semanas é orgânico, de lifecycle ou no nível do produto. A mídia paga é uma liberação do T2–T3.

### O que já foi feito (reconhecer, depois construir em cima)

| Ativo | Status | Alavancagem de marketing |
|---|---|---|
| Estudo de psicofisiologia revisado por pares (2025) | Publicado | Âncora da autoridade clínica. O ativo menos divulgado que a Quietude possui. |
| Endosso da máscara de dormir por um influenciador de longevidade | No ar, gerando vendas na Shopify | Gancho de imprensa. Subutilizado como prova social nas landing pages. |
| Investimento de angels de tecnologia de consumo + laboratório de foundation models | Fechado | Oportunidade de PR com investidores. Textos "Por que eu investi" no Substack/Medium. |
| 15 mil+ participantes de eventos ao vivo ao longo de uma década | Real | Potencial de lista de e-mails, pool de embaixadores, banco de depoimentos, referência B2B. |
| Máscara de dormir Quietude (5 mil em estoque) | Vendendo | O produto-cunha. Caminho de ativação hardware → app. |
| 38% de retenção em 12 meses (vs. média da categoria de 20%) | Real | Métrica de destaque. Pertence a todo lugar. |
| Integração Customer.io + Shopify | Integrada | A infraestrutura de lifecycle existe. Os fluxos só precisam ser publicados. |
| 4 repositórios no GitHub para contexto + produto | Configurados | `quietude-context` (cérebro compartilhado), `quietude-promo`, `quietude-app` (app), `mira` (IA), `quietude-api` |
| Documento Sound Philosophy do Alex | Documento de trabalho | Position paper linkável depois de polido e publicado. |
| ~5 embaixadores inbound esperando | Inbound | Programa de referral pronto para lançar — sem necessidade de geração de demanda na v1. |
| Instalação B2B da Aurora (~€250 mil, prazo em julho) | Em andamento | Primeiro espaço de vitrine. Caso de referência depois de instalado. |
| Diretório de Conhecimento no Notion | No ar | Contexto interno. |
| Customer.io MCP (integração com o Claude) | Validado no kickoff | Um time não técnico consegue publicar fluxos de forma independente. |

### O que está em andamento (rascunhado mas não publicado)

| Item | Status | Bloqueio |
|---|---|---|
| Flow 2 — Onboarding do app (8 e-mails / 14 dias) | Rascunho | UI do app em mudança; a copy referencia telas que podem mudar |
| Flow 4 — Reengajamento de usuário inativo (5 e-mails / 38 dias) | Rascunho | Nenhum — pronto para publicar |
| Flow 6 — Pós-compra da máscara de dormir | Rascunho | Nenhum — pronto para publicar |
| Reconstrução do onboarding (plano de teste de 3 variantes) | Documento de estratégia pronto | Escopo de engenharia + remoção do headphone gate |
| Plano de SEO de 90 dias + pesquisa de palavras-chave | Pronto | Aguardando a decisão de consolidação de domínio + início da produção de conteúdo |

### O que está travado (e precisa destravar neste trimestre)

| Problema | Custo da inação | Ação |
|---|---|---|
| Headphones hard-gate no onboarding | Queda de conversão confirmada pós-lançamento | Matar esta semana (correção de base) |
| 4 domínios não consolidados (quietude.app, quietude.space, quietude.audio, quietude.center) | Autoridade de SEO fragmentando, confusão nos e-mails transacionais | Consolidar em `quietude.app` conforme os dados de SEO |
| Copy da listagem da App Store fora do tom de voz da marca | Superfície mais visitada da Quietude; experiência fora da marca para quem chega | Reescrever no tom de voz (Pilar 1) |
| A consolidação de domínio exige plano de 301 + migração do remetente de e-mail | Risco de perda de tráfego se mal conduzida | Planejar nas semanas 1–2, executar nas semanas 3–4 |
| O repositório `quietude-promo` não recebe entrega desde março de 2026 | Site de marketing desatualizado | Confirmar se está no ar; reescrever ou substituir |
| 29% de churn mensal na App Store vs. alegação de 38% de retenção em 12 meses | Definição de métrica divergente confundindo o time | Reconciliar com o Devon + dados do Customer.io |
| Escopo da reflexão pós-sessão da Mira desconhecido | Bloqueia os testes de onboarding das Variantes B e C | Resolver com o Devon |

### Snapshot da rubrica de auditoria (17 seções)

Pontuado de 0 a 5 a partir dos materiais, usando a rubrica embutida em `references/current-state-rubric.md`. Marcado como "pontuado a partir dos materiais" em vez de "auditoria formal" — o Alex pode contestar qualquer nota em que tenha dados melhores.

| # | Seção | Nota | Observação |
|---|---|---|---|
| 1 | Posicionamento | **4** | Reivindicação de categoria clara e original. O enquadramento de baixo para cima é a peça mais forte. Precisa de articulação externa mais ampla. |
| 2 | Pesquisa com clientes | **4** | Pesquisa profunda liderada pelos fundadores, uma década de participantes ao vivo. Poderia ser capturada de forma mais sistemática. |
| 3 | Homepage | **2** | O `quietude-promo` não recebe entrega desde março. Tom de voz fora da marca em alguns pontos. |
| 4 | Páginas de vendas / produto | **2** | A página da máscara de dormir existe na Shopify, mas não está otimizada para SEO nem para a narrativa de vendas. Não há landing page de produto do app no tom de voz da marca. |
| 5 | Páginas de conversão | **2** | `/partner` existe em `quietude.app`. Nenhuma página `/science`, `/eye-mask`, `/ambassadors`, `/guides` no ar. |
| 6 | Comparação com concorrentes | **1** | Não existe nada. Grande oportunidade de SEO + vendas (dominar as SERPs de "Quietude vs. Calm/Headspace/Brain.fm/Endel"). |
| 7 | Recursos / conteúdo | **1** | A Sound Philosophy ainda não é pública. O estudo de psicofisiologia revisado por pares ainda não tem uma página dedicada. Sem blog. |
| 8 | Onboarding | **2** | O headphones gate está matando a conversão. Projeto de segurar-e-consertar neste trimestre. |
| 9 | E-mail de lifecycle | **1** | Os três fluxos estão rascunhados, nenhum no ar. Ordem de publicação definida. |
| 10 | Material de vendas | **3** | O seed deck é forte (voltado a investidores). O material de vendas B2B é mais liderado pelo fundador do que baseado em ativos. |
| 11 | Mensagens | **5** | Alex + Sam criaram o tom de voz de marca mais distintivo da categoria de bem-estar. Isso é um fosso. |
| 12 | Preço | **3** | US$ 30/mês o app, US$ 45 a máscara de dormir, US$ 7.500 as caixas de som, US$ 50–200 mil o B2B. Não foi testado sob pressão para ganho de conversão D2C. |
| 13 | CRO | **2** | A taxa de conversão da App Store é rastreável, mas sem histórico de testes A/B. O headphones gate é a primeira remoção de teste óbvia. |
| 14 | Lançamentos de GTM | **2** | App em beta limitado. Grandes lançamentos (máscara de dormir, Mira pública) não tiveram GTM estruturado. |
| 15 | Anúncios | **0** | Sem camada paga. Reflete a estratégia orgânica atual — não é uma fraqueza, mas a liberação do orçamento fará isso se mexer. |
| 16 | SEO | **1** | Estado atual: 7 visitas orgânicas/mês. O plano existe; a execução ainda não começou. |
| 17 | Internacionalização | **1** | Sede na Finlândia + ICP global, mas copy só em inglês e centrada nos EUA. Adiar para o T4+. |

**Total: 36 / 85 (42%).** O formato importa mais que a nota: alto em Posicionamento + Mensagens + Pesquisa com clientes, baixo em Páginas de conversão + E-mail de lifecycle + SEO + Recursos + Anúncios. Essa é a lacuna que este plano fecha.

---

## 4. Aquisição

> *"Como desconhecidos passam a conhecer a Quietude?"*

### Estado atual

100% orgânico. Quatro canais reais: o LinkedIn pessoal do Alex, eventos ao vivo da Quietude, boca a boca orgânico, descoberta orgânica na App Store. Mais o arrasto passivo de PR do endosso do influenciador de longevidade + estudo clínico.

Isso é uma boa notícia, não uma ruim. Toda a receita obtida até hoje foi conquistada sem aquisição paga. A barra para superá-la não é alta; o potencial em cima de uma base orgânica é significativo.

### O plano

**Canal 1 — SEO (principal investimento dos 90 dias).**
O plano completo de 90 dias está em `seo/plan.md`. Resumo: consolidar em `quietude.app`, mirar três clusters assimétricos (regulação do sistema nervoso KD 14–32, máscara de dormir com peso/blackout KD 6–30, WELL + clubes sociais de bem-estar B2B KD 5–34), publicar 4 pilares de conteúdo. Meta de 90 dias: 500–1.500 visitas orgânicas/mês, 80+ palavras-chave ranqueando. Meta de 12 meses: 10.000/mês, 1.000+ palavras-chave.

**Canal 2 — Otimização da App Store (ativo de maior alavancagem fora do site).**
A listagem da App Store é hoje a URL mais visitada da Quietude, pelo algoritmo da Apple. Consertar a copy tem mais alavancagem neste trimestre do que consertar o site de marketing. Reescrever no tom de voz da marca. Acrescentar o enquadramento meditação-vs-regulação. Abrir com a âncora clínica. Testar variações de screenshots.

**Canal 3 — LinkedIn do Alex (transformar o canal em produto).**
Hoje é publicação ad hoc do fundador. O próximo movimento é estruturar: cadência de 2–3x/semana, categorias de post que mapeiam para os pilares de conteúdo (sistema nervoso, ciência do som, jornada do fundador, evidência clínica, bastidores), links rastreáveis via Dub, funil seguidor → assinante de e-mail → instalação do app medido. Esta é a voz do Alex — o canal só funciona se for ele quem escreve. fCMO + agendamento no Typefully tornam a cadência sustentável.

**Canal 4 — Amplificação de PR.**
O vento a favor do influenciador de longevidade é real, mas subutilizado nas superfícies próprias. Adicionar uma página `/notable-users` ou `/in-the-press`. Pitchar o estudo de psicofisiologia revisado por pares para 5 veículos (imprensa de bem-estar: Well+Good, MindBodyGreen; adjacentes à tecnologia: Wired com o gancho do influenciador de longevidade; mainstream: Outside, Forbes Wellness). Respostas no HARO/Help-A-B2B-Writer citando os dados da Quietude. Momentos de PR com investidores (textos "Why I invested in Quietude" no Substack dos angels de tecnologia de consumo — incentivá-los com backlinks).

**Canal 5 — Instrumentação de evento-para-app.**
Os eventos ao vivo são a exposição de ICP de maior conversão que a Quietude tem (15 mil+ participantes, uma década de confiança). Não estão instrumentados. Acrescentar: QR code por evento → instalação do app + captura de e-mail, lifecycle pós-evento (Customer.io Flow 7?), acompanhamento do ROI do evento. Meta: transformar um evento de um momento de conversão de uma noite em um funil de 30 dias.

**Canal 6 — Cunha da máscara de dormir (produto de entrada para o consumidor).**
5 mil máscaras em estoque. A loja Shopify existe, mas não está otimizada. Melhorias: otimizar a página de produto para SEO (mirar "weighted sleep mask", "blackout sleep mask", "silk sleep mask"), acrescentar avaliações via Judge.me (conforme decisão do kickoff), política de devolução de 30 dias (expectativa do mercado dos EUA, conforme o kickoff), construir o listicle ("Quietude vs. Manta vs. Nodpod vs. Lumon"). Considerar a listagem na Amazon como jogada de distribuição da v2.

**Canal 7 — Instalações B2B em espaços (mantido enxuto, conforme o kickoff).**
O Alex é o dono disso. O marketing apoia com: estudos de caso após cada instalação, reescrita da página `/partner` no tom de voz (já existe em quietude.app), conteúdo do Pilar 4 ("O recurso de som que falta no WELL"), links recíprocos dos espaços parceiros incluídos nos contratos.

**Canal 8 — Camada paga (liberada após o fechamento do seed).**
Retida até o funding entrar. Orçamento de teste inicial: US$ 5–10 mil/mês dividido entre Apple Search Ads (maior intenção para a App Store), Meta (Instagram + Facebook para a máscara de dormir) e LinkedIn (compradores B2B de espaços). Não disparar até: (a) a correção de base do onboarding estar publicada, (b) o Flow 6 estar no ar, (c) pelo menos uma landing page de Pilar estar no tom de voz. A mídia paga amplifica o que já funciona — mídia paga prematura amplifica o que está quebrado.

### Movimentos de aquisição dos 90 dias

- Semanas 1–2: Decisão de consolidação de domínio + plano de 301. Primeira passada da reescrita da listagem da App Store.
- Semanas 3–4: 301s de domínio executados. Migração no GSC. Hub do Pilar 1 de SEO rascunhado.
- Semanas 5–8: Hub do Pilar 1 + 3 satélites publicados. Hub do Pilar 2 (Máscara de dormir) + listicle publicados. Cadência de LinkedIn do Alex operacionalizada via Typefully. O estudo de psicofisiologia revisado por pares vai para uma página `/science` dedicada.
- Semanas 9–12: Conteúdo-âncora do Pilar 4 (WELL/B2B) publicado. A Sound Philosophy se torna pública em `/research/sound-philosophy`. Primeiro impulso de PR: pitch do estudo + gancho do influenciador de longevidade para 5 veículos.

### Visão de aquisição em 12 meses

- T1 (Meses 1–3): Fundação. Pilares de SEO fincados. Reescrita da App Store publicada. Cadência de LinkedIn estável. Impulso de PR lançado.
- T2 (Meses 4–6, após o fechamento do seed): Piloto de aquisição paga com US$ 5–10 mil/mês. SEO se compondo — Pilar 1 ranqueando. Primeiro caso de referência de instalação B2B no ar.
- T3 (Meses 7–9): A mídia paga escala para US$ 20–30 mil/mês se as unit economics se sustentarem. Os quatro pilares produzindo. App em GA — novo momento de GTM.
- T4 (Meses 10–12): Canais que se compõem no ar. 50+ peças de conteúdo de pilar. Primeiro piloto do programa Quietude Guides gerando SEO local + mídia espontânea.

### Skills + ferramentas

- **Skills:** `seo-audit`, `ai-seo`, `programmatic-seo`, `schema`, `content-strategy`, `competitors`, `launch`, `ads`, `ad-creative`, `social`, `typefully`, `analytics`, `copywriting`, `marketing-website-design`, `free-tools`
- **MCPs / APIs:** Ahrefs API, DataForSEO API, Typefully MCP (agendamento no LinkedIn), GA4 MCP (quando integrado), GitHub MCP (trabalho no repositório `quietude-promo`), Notion (diretório de conhecimento), Stripe MCP (conta de LTV / CAC pago), `agent-browser` (rascunho + testes no LinkedIn), `defuddle` (pesquisa)

---

## 5. Ativação

> *"Quando alguém experimenta a Quietude, vive uma experiência que converte?"*

### Estado atual

Dia 1 → pago: **1,34%**. Dia 7 → pago: **3,73%**. Dia 35 → pago: **5,46%**. *O formato do funil é o sinal.* O ganho de ~4× em 35 dias significa que o produto converte quando há tempo e contato — e o onboarding atual prejudica os dois, enquanto a camada de lifecycle ainda não os oferece.

Ressalvas: o app está em beta limitado. As métricas são ruidosas. Não otimize contra números absolutos; otimize contra o *formato* do funil e a *comparação entre coortes*.

### O plano

**Movimento 1 — Matar o headphones hard-gate (correção de base, esta semana).**
Queda de conversão confirmada depois que o gate foi ao ar. A correção não é uma copy melhor no gate — é remover o gate. Substituir por detecção passiva de fones + um lembrete suave de uma linha. Mudança sem arrependimento. Raciocínio completo em `onboarding-recommendation.md`.

**Movimento 2 — Rodar o teste de onboarding com três variantes.**
Três variantes, cada uma a expressão pura de uma crença sobre o que gera ativação neste ICP:
- **Variante 1 — Confiança primeiro.** Promessa ousada + âncora clínica + mural de depoimentos + mecanismo em uma linha. Testa se o ICP saturado precisa de enquadramento antes de investir.
- **Variante 2 — Ser visto primeiro.** Diagnóstico em várias etapas → resumo "nós enxergamos você" gerado por IA → sessão personalizada. Testa se ser nomeado com precisão é o evento de conversão.
- **Variante 3 — Sentir primeiro.** O áudio começa ao abrir o app. ~15 palavras na tela. A sessão É o onboarding. Testa se o produto consegue se sustentar a frio.

Sequência de testes (sequencial, ~7 semanas até um vencedor): base de correção → V3 vs. base → vencedor vs. V1 → vencedor vs. V2. Sistema completo em `onboarding-recommendation.md`.

**Movimento 3 — Reescrita da listagem da App Store.**
Ativo de maior alavancagem fora do site. Reescrever no tom de voz da marca. Abrir com meditação-vs-regulação. Variações de screenshots para testar. Este também é um movimento de Aquisição (descoberta orgânica), mas vive aqui porque é o limiar de entrada para o trial.

**Movimento 4 — Flow 2 do Customer.io (segurado até a UI estabilizar).**
A sequência de onboarding de 8 e-mails / 14 dias está rascunhada e fiel à marca. Seguramos a publicação porque os e-mails referenciam telas do app que vão mudar durante a reconstrução do onboarding. Quando uma variante vencedora de onboarding for ao ar, o Flow 2 recebe uma atualização de copy contra a UI final e entra no ar.

**Movimento 5 — Revisão de paywall + preço (cruza com Receita).**
Qual é a estrutura atual do trial? Duração, gatilho do paywall, preço de introdução? Quando o formato do funil é "ganho ao longo de 35 dias", estender o trial pode converter melhor do que travar de forma agressiva mais cedo. A ser auditado no T1.

### Movimentos de ativação dos 90 dias

- Semana 1: Headphones gate removido. Base estabelecida.
- Semanas 2–3: Variante 3 (Sentir primeiro) prototipada, instrumentada e entregue a uma coorte de teste.
- Semanas 4–5: Leitura da Variante 3 vs. base. Decidir entregar/iterar. Começar a construção da Variante 1.
- Semanas 6–7: Variante 1 (Confiança primeiro) no ar.
- Semanas 8–9: Leitura da V1 vs. vencedor. Começar a construção da Variante 2.
- Semanas 10–11: Variante 2 (Ser visto primeiro) no ar.
- Semana 12: Leitura final. Variante vencedora agendada para entrega permanente. Flow 2 destravado.

### Visão de ativação em 12 meses

- T1: Variante vencedora identificada e entregue.
- T2: Flow 2 vai ao ar. Começam os testes A/B do paywall.
- T3: Lançamento do GA — onboarding revalidado com mais tráfego. A segmentação de coortes por fonte de aquisição (Shopify/máscara de dormir vs. direto vs. embaixador vs. pago) começa a gerar bifurcações de variantes.
- T4: O onboarding deixa de ser o gargalo. O foco passa para a transição Ativação → Retenção (sessões 2–7).

### Skills + ferramentas

- **Skills:** `onboarding`, `signup`, `cro`, `cro`, `paywalls`, `popups`, `copywriting`, `copy-editing`, `copycraft`, `marketing-website-design`, `ab-testing`, `marketing-psychology`
- **MCPs / APIs:** App Store Connect (manual + `dev-browser` para automação de screenshots), GitHub MCP (repositório do app `quietude-app` para o código do onboarding), Figma / Pencil MCP (para o design das telas de onboarding), Customer.io MCP (para qualquer coordenação in-app/e-mail), GA4 MCP (eventos de ativação)

---

## 6. Retenção

> *"Quando alguém converte, ele fica — e aprofunda o uso?"*

### Estado atual

**Métrica de destaque (conforme o seed deck): 38% de retenção em 12 meses** — quase o dobro da média da categoria (~20%). É o sinal de retenção isolado mais forte do deck e uma das alegações menos divulgadas que a Quietude possui.

**Snapshot da App Store, 2026-05-16:** 145 pagantes, 42 em churn (~29% de churn mensal). Divergência de definição com a alegação de 38% — a reconciliar. Possivelmente: 38% é a retenção anual por coorte (quem pagou no mês 1 e ainda paga no mês 12) e 29% é o churn mensal bruto (quem pagou neste mês e não pagou no seguinte). Ambos podem ser verdade. É preciso esclarecer qual métrica é reportada externamente e qual é o sinal real de saúde do produto.

### O plano

**Movimento 1 — Publicar primeiro o Flow 6 (Pós-compra da máscara de dormir).**
Conforme a decisão do kickoff e o documento de recomendação de onboarding: este é o fluxo pronto para publicar. Ancorado no hardware, não referencia telas do app, pode ir ao ar hoje. Liga o caminho de ativação hardware → app (compradores da máscara de dormir devem receber um trial Premium gratuito de 6 meses — formalizar isso como parte do fluxo).

**Movimento 2 — Publicar em segundo o Flow 4 (Reengajamento de usuário inativo).**
Cinco e-mails em 38 dias. A linguagem é universal — não depende do estado da UI do app. Publicar depois que o Flow 6 estiver no ar.

**Movimento 3 — Segurar o Flow 2 (Onboarding).**
Oito e-mails em 14 dias. Segura até a UI do app estabilizar após a reconstrução do onboarding. Não publique copy que precisará ser reescrita em 8 semanas.

**Movimento 4 — Central de assinatura do Customer.io com tópicos opt-in.**
Conforme a decisão do kickoff. Tópicos: eventos, atualizações do app, somática e sistema nervoso, promoções da máscara de dormir. Os usuários se autossegmentam. Melhora a entregabilidade (taxas de reclamação menores) e dá ao lifecycle uma superfície de segmentação mais rica.

**Movimento 5 — Reflexão pós-sessão da Mira (quando tiver escopo).**
O movimento de retenção mais poderoso no médio prazo. Depois de uma sessão, a Mira pergunta *"O que você percebeu?"* Chips predefinidos opcionais + texto livre. Dois retornos: (a) dá à Mira informações prévias para personalização a partir da sessão 2, (b) as respostas de reflexão viram uma mina de ouro de conteúdo + segmentação para o time. Pergunta de escopo para o Devon — a Mira já suporta isso ou é uma construção nova?

**Movimento 6 — Fluxo de ativação hardware → app.**
O caminho em que o comprador da máscara de dormir vira assinante Premium está sugerido no seed deck (CAC combinado via hardware), mas não é visível no dashboard da App Store. Auditar o fluxo existente: uma compra de máscara de dormir na Shopify realmente entrega um código Premium gratuito? Como ele é resgatado? Qual é a taxa de conversão? Isso é fundamental para a tese da "cunha B2C".

**Movimento 7 — Reconciliar a métrica de retenção.**
Qual é a definição real de "38% de retenção em 12 meses"? Coorte? Tipo de plano (mensal vs. anual)? Isso vale mesmo que a resposta seja desconfortável — o time e os investidores precisam falar da mesma métrica.

**Movimento 8 — Plano anual como padrão (cruza com Receita).**
Padrão do setor: definir o anual como padrão reduz a ansiedade de churn e melhora o LTV. A testar no T2.

### Movimentos de retenção dos 90 dias

- Semanas 1–2: Flow 6 (pós-compra da máscara de dormir) vai ao ar. Tratar os ajustes da revisão do kickoff (quebra de linha no link do estudo, rodapé CAN-SPAM, assinatura do fundador com o balão do rosto, avaliações do Judge.me).
- Semanas 3–4: Flow 4 (reengajamento de usuário inativo) vai ao ar.
- Semanas 5–6: Central de assinatura do Customer.io construída e no ar.
- Semanas 7–8: Fluxo de ativação hardware → app auditado e documentado. Corrigir quaisquer vazamentos.
- Semanas 9–10: Reconciliação da métrica de retenção (com o Devon).
- Semanas 11–12: Campanha de win-back para a coorte em churn — testar a copy de reativação.

### Visão de retenção em 12 meses

- T1: Flows 6 + 4 disparando. Central de assinatura no ar.
- T2: Flow 2 vai ao ar (pós-reconstrução do onboarding). Reflexão pós-sessão da Mira em produção. Plano anual como padrão testado.
- T3: Lançamento do GA — métricas de retenção recalibradas com mais volume. Fluxos de lifecycle baseados em coorte (máscara de dormir vs. instalação direta do app).
- T4: Lifecycle completo se compondo. A retenção deixa de estar entre as três principais preocupações — o foco passa para Referral e Receita.

### Skills + ferramentas

- **Skills:** `emails`, `churn-prevention`, `copywriting`, `copy-editing`, `paywalls`, `ab-testing`
- **MCPs / APIs:** **Customer.io MCP** (validado no kickoff — um time não técnico consegue publicar fluxos), Shopify (compradores da máscara de dormir como fonte de eventos), Stripe MCP (estado da assinatura, extração de coortes de churn), GA4 MCP (eventos de sessão, curvas de retenção)

---

## 7. Referral

> *"Usuários retidos trazem mais usuários — e a que custo?"*

### Estado atual

~5 embaixadores inbound esperando (conforme o kickoff). Dub.co configurado. Ainda sem programa formal. O WOM acontece naturalmente, conforme a abertura de UA do Alex.

Este é um dos indicadores antecedentes mais fortes do negócio: 5 pessoas sem vínculo levantaram a mão pedindo para levar a Quietude à sua rede *antes de existir qualquer programa*. Esse sinal não aparece em apps com product-market fit mais fraco.

### O plano

**Movimento 1 — Lançar o programa de embaixadores com os 5 inbound.**
Tier 1 do programa. Landing pages por embaixador (ex.: `quietude.app/with/sarah`). O Dub.co acompanha a atribuição. Estrutura de comissão a definir (conforme o kickoff, US$/assinatura ou rev-share a definir). Soft-launch com os 5 — tratar como coorte-piloto, coletar feedback, refinar antes de abrir inscrições.

**Movimento 2 — Construir o momento de compartilhar-depois-da-mudança.**
A reflexão pós-sessão da Mira (veja Retenção) é o momento natural para mostrar um prompt de compartilhamento. Depois que o usuário relata uma mudança sentida, oferecer: *"Quer compartilhar a Quietude com alguém que precisa disso?"* Uma linha, nunca insistente. O mecanismo de WOM mais poderoso: fluxo de presentear-um-mês, em que o destinatário recebe uma introdução com desconto ou gratuita.

**Movimento 3 — Amplificação pelos fundadores (Alex + Sam como embaixadores zero).**
O Alex mencionando o trabalho de fCMO em pitches de captação (permissão concedida). Menções recíprocas em conteúdo do lado do fCMO. A rede clínica da Sam → pool de embaixadores praticantes.

**Movimento 4 — Piloto de certificação Quietude Guides (longo prazo, T3+).**
O programa Guides é o composto de referral da Fase 2 (conforme o seed deck). 500–1.000 Guides em 50+ cidades até o Ano 3–5. Primeiro piloto de certificação: 3–5 hosts que conduzem sessões ao vivo, recebem rev-share + co-marketing. Constrói SEO local + mídia espontânea + o flywheel de embaixador-de-embaixadores. Segurar até a mídia paga + o lifecycle estarem disparando — o Guides é uma construção de vários trimestres.

**Movimento 5 — Fluxo de presente da máscara de dormir.**
Referral de hardware é raro e poderoso. *"Envie uma máscara de dormir Quietude a um amigo. Ele recebe a máscara + 3 meses de Premium grátis. Você recebe um crédito para a sua próxima compra."* As janelas de pico de feriados/presentes são o teste.

### Movimentos de referral dos 90 dias

- Semanas 1–4: Programa de embaixadores definido em escopo, estrutura de comissão decidida, template de landing page por embaixador construído, 5 inbound integrados.
- Semanas 5–8: Primeiras vendas guiadas por embaixadores rastreadas via Dub. Fluxo de atribuição e pagamento validado.
- Semanas 9–12: Abrir inscrições para os próximos 10–15 embaixadores. Começar o escopo do Quietude Guides.

### Visão de referral em 12 meses

- T1: Programa de embaixadores no ar com 5–10 ativos.
- T2: 15–25 embaixadores ativos. Momento de compartilhar-depois-da-mudança em produção (pós-reflexão da Mira).
- T3: Piloto de certificação Guides lançado (3–5 hosts). Fluxo de presente da máscara de dormir no ar para o pico dos feriados.
- T4: 50+ embaixadores + 5–10 Guides. O referral responde por 15–25% das novas assinaturas D2C.

### Skills + ferramentas

- **Skills:** `referrals`, `social`, `copywriting`, `marketing-website-design` (landing pages por embaixador)
- **MCPs / APIs:** Dub.co (atribuição — já na stack), Stripe MCP (contabilidade de comissões + pagamentos), GitHub MCP (deploy das landing pages em `quietude-promo` ou em um novo repositório `quietude-ambassadors`), Customer.io MCP (lifecycle do embaixador: onboarding, resumo mensal de desempenho, aviso de pagamento)

---

## 8. Receita

> *"O que cobramos, quem paga e como isso se compõe?"*

### Estado atual

| Produto | Preço | Sinal de volume |
|---|---|---|
| Quietude App + Mira | ~$30/mês | 145 assinantes pagantes (snapshot da App Store 2026-05-16) |
| Máscara de dormir Quietude | ~$45 | 5 mil em estoque, vendas movidas por PR do influenciador de longevidade |
| Quietude Audio (caixas de som) | ~$7.500 | Nicho, liderado pelo fundador |
| Quietude Spaces (instalação B2B) | $50–200 mil | Vitrine da Aurora em andamento (~€250 mil), pipeline de 4 espaços |
| Quietude Experiences (eventos) | Varia | 15 mil+ participantes históricos |
| Quietude Guides | Rev share | Ainda não operacional |

**Receita até hoje: ~US$ 500 mil sobre ~US$ 250 mil captados.** Eficiência de capital. Hardware + B2B + assinaturas do app, todos contribuindo.

**MRR (snapshot da App Store): US$ 592.** Limitado pelo beta, não é estado estacionário. Os ~US$ 4/assinatura/mês implícitos contra os US$ 30/mês de preço de tabela sugerem forte adoção do plano anual (que comprime a receita mensal, mas melhora o LTV) ou preço promocional significativo — a reconciliar com o Alex.

### O plano

**Movimento 1 — Auditoria de preço.**
O que de fato está sendo cobrado hoje? Preço de tabela, mix de planos comum, preço de introdução, ofertas de recuperação de churn? A conta implícita de US$ 4/assinatura/mês não conta uma história limpa — é preciso a verdade de base antes de recomendar mudanças.

**Movimento 2 — Plano anual como padrão (teste).**
Padrão do setor, com referência cruzada para Retenção. Testar no T2.

**Movimento 3 — Formalização do bundle hardware → app.**
Conforme o enquadramento de negócio de eventos parceiros do seed deck: CAC combinado via hardware → assinatura do app é a jogada. Hoje um comprador da máscara de dormir recebe... o quê, exatamente? Premium grátis? Código de trial? Auditar + formalizar. A máscara de dormir é a cunha; o app é o LTV.

**Movimento 4 — Otimização da loja Shopify da máscara de dormir.**
A página atual rende menos do que poderia. Acrescentar: direcionamento de SEO ("weighted sleep mask", "blackout sleep mask"), avaliações do Judge.me (decisão do kickoff), política de devolução de 30 dias (decisão do kickoff), fluxo de upsell para o app Premium.

**Movimento 5 — Considerar a listagem na Amazon para a máscara de dormir.**
A Amazon leva margem, mas é um motor de descoberta por si só. Testar como distribuição v2 se o volume da Shopify validar.

**Movimento 6 — Estudos de caso de instalações B2B + material de vendas.**
O Alex é dono das vendas B2B, mas o marketing apoia com: estudos de caso pós-instalação (a Aurora como vitrine), reescrita da página `/partner` no tom de voz, conteúdo de SEO do Pilar 4. Cada instalação B2B vale ~US$ 430 mil/ano recorrentes + o multiplicador de caso de referência.

**Movimento 7 — Licenciamento de dados (longo prazo, sinalizar para a stack de ops).**
Conforme o bolsão de valor do seed deck para os Anos 10–15: US$ 100–160 milhões/ano. Não é receita imediata. Pertence à agenda estratégica de 24 meses. Sinalizar aqui para não perdermos de vista.

### Movimentos de receita dos 90 dias

- Semanas 1–2: Auditoria de preço. Reconciliar MRR implícito vs. listado.
- Semanas 3–4: Fluxo de ativação hardware → app auditado (também o movimento 6 de Retenção).
- Semanas 5–8: Reescrita da página da máscara de dormir na Shopify + otimização de SEO + Judge.me + política de devolução. Estudo de caso da Aurora estruturado para o pós-instalação.
- Semanas 9–12: Teste do plano anual como padrão definido em escopo.

### Visão de receita em 12 meses

- T1: Auditoria de preço encerrada. Ativação hardware → app formalizada.
- T2: Teste do plano anual como padrão no ar. A Shopify da máscara de dormir produzindo ganho mensurável.
- T3: Estudos de caso de instalações B2B (1–2) publicados. Lançamento do GA + consideração de novo tier de preço (ex.: um plano de tier superior focado na Mira?).
- T4: Preço otimizado pelos resultados dos testes. CAC combinado hardware → app acompanhado e reportado. Primeiros números da tese de licenciamento de dados (ainda muito inicial).

### Skills + ferramentas

- **Skills:** `pricing`, `paywalls`, `sales-enablement`, `revops`, `ab-testing`, `copywriting`
- **MCPs / APIs:** Stripe MCP (testes de preço, analytics de assinatura, coorte de churn, conta de CAC combinado), Customer.io MCP (lifecycle ligado a paywall), Shopify (transações da máscara de dormir), GA4 MCP (eventos de receita), Notion (diretório de conhecimento comercial)

---

## 9. Roadmap de 90 dias

Camada tática de execução. Cada item é etiquetado por AARRR para que a prioridade fique visível.

### Semanas 1–2 — Destravar

| Movimento | Estágio | Responsável |
|---|---|---|
| Matar o headphones hard-gate | Ativação | Casey + Devon |
| Decisão de consolidação de domínio documentada | Aquisição | Casey + Alex |
| Plano de 301 rascunhado (página a página) | Aquisição | Casey |
| Reescrita da listagem da App Store — primeira passada | Ativação + Aquisição | Casey + Alex + Sam (revisão de voz) |
| Flow 6 (pós-compra da máscara de dormir) vai ao ar | Retenção | Casey + Customer.io MCP |
| Documento de escopo do programa de embaixadores | Referral | Casey |
| Auditoria de preço iniciada | Receita | Casey + Alex |

### Semanas 3–4 — Fundação

| Movimento | Estágio | Responsável |
|---|---|---|
| 301s da consolidação de domínio executados | Aquisição | Devon + Casey |
| GSC + GA4 configurados em `quietude.app` | Aquisição | Casey |
| Hub do Pilar 1 de SEO rascunhado (Regulação do Sistema Nervoso) | Aquisição | Casey |
| Hub `/science` construído com o estudo de psicofisiologia revisado por pares | Aquisição + marca | Casey + Sam |
| Onboarding da Variante 3 (Sentir primeiro) prototipado + testado | Ativação | Casey + Devon |
| Flow 4 (usuário inativo) vai ao ar | Retenção | Casey |
| Programa de embaixadores: 5 inbound integrados | Referral | Casey |
| Fluxo de ativação hardware → app auditado | Retenção + Receita | Casey + Devon |
| Reescrita da listagem da App Store — final + publicação | Ativação + Aquisição | Alex + Sam + Casey |

### Semanas 5–8 — Velocidade

| Movimento | Estágio | Responsável |
|---|---|---|
| Hub do Pilar 1 + 3 satélites publicados | Aquisição | Casey |
| Hub do Pilar 2 (Máscara de dormir) + listicle publicados | Aquisição | Casey |
| Cadência de LinkedIn do Alex operacionalizada (Typefully) | Aquisição | Alex + Casey |
| Primeiro impulso de PR: estudo + gancho do influenciador de longevidade para 5 veículos | Aquisição | Casey + Alex |
| Leitura da Variante 3; entregar ou iterar | Ativação | Casey |
| Variante 1 (Confiança primeiro) prototipada + testada | Ativação | Casey + Devon |
| Central de assinatura do Customer.io construída | Retenção | Casey |
| Reescrita da loja Shopify da máscara de dormir (SEO + avaliações + devolução) | Aquisição + Receita | Casey + Alex |
| Primeira atribuição de embaixador verificada via Dub | Referral | Casey |

### Semanas 9–12 — Composição

| Movimento | Estágio | Responsável |
|---|---|---|
| Conteúdo-âncora do Pilar 4 (WELL/B2B) publicado | Aquisição | Casey |
| Mais 3 satélites do Pilar 1 publicados | Aquisição | Casey |
| Sound Philosophy publicada em `/research/sound-philosophy` | Aquisição + marca | Alex + Casey |
| Leitura da Variante 1; começar a construção da Variante 2 (Ser visto primeiro) (dependente da Mira) | Ativação | Casey + Devon |
| Campanha de win-back para a coorte em churn | Retenção | Casey |
| Teste do plano anual como padrão definido em escopo | Receita | Casey + Alex |
| Abrir inscrições de embaixadores para os próximos 10–15 | Referral | Casey |
| Revisão de 90 dias + recalibragem do plano do T2 | Transversal | Casey + Alex |

---

## 10. Visão de 12 meses

Marcos trimestrais com as capacidades liberadas por estágio de funding nomeadas explicitamente.

### T1 — Meses 1–3 (jun–ago 2026)

**Situação de funding:** Pré-fechamento do seed. Orçamento pago = US$ 0. Apenas fCMO + liderado pelos fundadores + custos de ferramentas.

**Foco:** Fundação. Tapar os vazamentos. Fincar o terreno de SEO. Colocar o lifecycle para disparar.

**Resultados até o fim do T1:**
- Headphones gate eliminado; vencedor do onboarding identificado
- Os quatro pilares de SEO semeados (hub + primeiros satélites)
- Flows 4 + 6 de lifecycle no ar
- Listagem da App Store no tom de voz da marca
- 5 embaixadores ativos
- Auditoria de preço encerrada
- Domínio consolidado

**Metas de KPI:** Ganho de 25–50% no Dia 1 → pago do onboarding. Tráfego orgânico de 500–1.500/mês. Taxa de conversão da App Store +20%.

### T2 — Meses 4–6 (set–nov 2026)

**Situação de funding:** Fechamento do seed (meta de ~T3 2026). Primeira liberação de orçamento pago: teste de US$ 5–10 mil/mês.

**Foco:** Validar a mídia paga. Escalar o onboarding vencedor. Acrescentar o Flow 2.

**Resultados até o fim do T2:**
- Aquisição paga disparando no Apple Search Ads + Meta
- Onboarding vencedor entregue em caráter permanente
- Flow 2 (e-mails de onboarding) publicado
- Reflexão pós-sessão da Mira em produção
- 15–25 embaixadores ativos
- Primeiro caso de referência de instalação B2B (Aurora) publicado
- Plano anual como padrão testado

**Metas de KPI:** CAC pago combinado < US$ 50. Tráfego orgânico de 1.500–3.500/mês. Curvas de retenção melhorando de forma visível.

### T3 — Meses 7–9 (dez 2026–fev 2027)

**Situação de funding:** Seed em execução. A mídia paga escala para US$ 20–50 mil/mês se as unit economics se sustentarem. Primeira contratação de marketing (gerente de lifecycle + conteúdo).

**Foco:** Escalar + diversificar. App em GA. Os casos de referência B2B se compõem.

**Resultados até o fim do T3:**
- App GA lançado com um novo momento de GTM (PR + atualização dos criativos de anúncios + ciclo de conteúdo do Pilar 3, ciência do áudio espacial)
- Primeiro piloto de certificação Quietude Guides (3–5 hosts)
- Os quatro pilares produzindo conteúdo semanal
- Fluxo de presente da máscara de dormir no ar para o pico dos feriados
- Nova contratação de marketing integrada

**Metas de KPI:** CAC combinado pago + orgânico estabilizando. Conversão do app GA +50% sobre a base do beta. O piloto Guides valida o modelo de rev-share + co-marketing.

### T4 — Meses 10–12 (mar–mai 2027)

**Situação de funding:** Pré-Série A. A escala da mídia paga continua. Pitch da Série A em andamento.

**Foco:** Compor. Posicionar para a Série A.

**Resultados até o fim do T4:**
- Canais que se compõem (orgânico + embaixadores + Guides + lifecycle) produzindo 50%+ das novas assinaturas
- 50+ embaixadores, 5–10 Guides
- 4 pilares de SEO + 30+ peças de conteúdo no ar
- Mídia paga escalando para US$ 50–150 mil/mês, se validada
- Narrativa da Série A: evidência clínica + ganho de ativação + composição do lifecycle + pipeline de casos de referência B2B

**Metas de KPI:** Trajetória do run-rate de ARR D2C clara. LTV/CAC combinado > 3. Narrativa do fundador + dados + casos de referência prontos para a Série A.

---

## 11. Stack de operações de marketing

É isto que torna o plano executável no tamanho de time da Quietude. Um time de 4 fundadores + fCMO + ferramentas agênticas consegue entregar a produção de uma organização tradicional de marketing de 15–20 pessoas — porque a biblioteca de skills de marketing e as integrações MCP fazem a orquestração.

### A tese

Todo movimento do detalhamento AARRR acima mapeia para (a) uma ou mais skills de marketing que operacionalizam o trabalho e (b) uma ou mais integrações MCP/API que permitem executá-lo sem headcount dedicado por canal.

O trabalho do fCMO é:
1. Definir a estratégia e o sequenciamento (este documento)
2. Rodar as skills contra o contexto certo na hora certa
3. Manter o contexto compartilhado (`quietude-context`) e as ferramentas para que Alex + Sam + futuras contratações consigam se plugar
4. Passar o trabalho operacional a humanos (ou futuras contratações) somente onde o custo da execução agêntica > execução humana

### Skills mapeadas aos estágios do AARRR

| Estágio | Skills principais | Skills de apoio |
|---|---|---|
| **Aquisição** | `seo-audit`, `ai-seo`, `programmatic-seo`, `schema`, `content-strategy`, `competitors`, `ads`, `ad-creative`, `social`, `typefully` | `launch`, `free-tools`, `analytics`, `cold-email`, `copywriting`, `marketing-website-design` |
| **Ativação** | `onboarding`, `signup`, `paywalls`, `cro`, `copywriting`, `copy-editing`, `copycraft` | `marketing-website-design`, `ab-testing`, `marketing-psychology`, `cro`, `popups` |
| **Retenção** | `emails`, `churn-prevention` | `copywriting`, `copy-editing`, `ab-testing`, `paywalls` |
| **Referral** | `referrals`, `social` | `copywriting`, `marketing-website-design`, `emails` |
| **Receita** | `pricing`, `paywalls`, `sales-enablement`, `revops` | `ab-testing`, `copywriting` |
| **Transversal** (marca, inteligência) | `product-marketing`, `customer-research`, `marketing-psychology` | `marketing-ideas`, `diagram-maker` |

### MCPs / APIs mapeados aos estágios

| Estágio | Conexões existentes na Quietude | Camada de ferramentas (stack de fCMO da Casey) |
|---|---|---|
| **Aquisição** | App Store Connect (manual), Shopify, GA4 (em andamento), Notion | Ahrefs API, DataForSEO API, Typefully MCP, GitHub MCP (`quietude-promo`), `agent-browser`, `defuddle` |
| **Ativação** | App Store Connect, Customer.io, Shopify | App Store Connect (via `dev-browser` para automação de screenshots), Figma / Pencil MCP, GitHub MCP (repositório do app `quietude-app`), Stripe MCP |
| **Retenção** | **Customer.io (com Claude MCP — validado no kickoff)**, Stripe, Shopify | Customer.io MCP, Stripe MCP, GA4 MCP |
| **Referral** | Dub.co, Stripe | Dub.co, Stripe MCP, GitHub MCP (landing pages por embaixador), Customer.io MCP |
| **Receita** | Stripe, Shopify, Customer.io | Stripe MCP, Shopify, GA4 MCP, Notion |
| **Transversal** | Notion, GitHub (`quietude-context`) | Notion, GitHub MCP, `defuddle`, `obsidian-cli` (para as notas de trabalho da Casey) |

### O destravamento do Customer.io MCP (exemplo concreto)

Conforme a call de kickoff: *"Construído ao vivo na call — fluxo de carrinho abandonado rascunhado usando o Claude MCP do Customer.io. Validou que um time não técnico consegue usar o padrão de skills de forma independente."*

Esta é a prova operacional de que a stack funciona. O Alex, que não é desenvolvedor, rascunhou um fluxo de lifecycle funcional com o Claude + Customer.io MCP em tempo real, em uma call de kickoff. O mesmo padrão se aplica a: publicação do Flow 4 (reengajamento de usuário inativo), construção da central de assinatura, campanha de win-back, fluxo de presente da máscara de dormir, lifecycle dos embaixadores. O papel do fCMO passa a ser orquestração + QA do tom de voz da marca, não fabricar cada e-mail na mão.

### Capacidades liberadas por estágio de funding

| Estágio | Headcount | Ferramentas | Canais no ar |
|---|---|---|---|
| **Pré-fechamento do seed (agora)** | fCMO + time de fundadores | Todas as ferramentas atuais + biblioteca de skills de marketing da Casey + camada de MCP | Só orgânico (SEO, conteúdo, App Store, LinkedIn, eventos, WOM, embaixadores) |
| **Fechamento do seed (~T3 2026)** | + primeira contratação de marketing (lifecycle/conteúdo) até o fim do T3 | + contas de anúncios pagos (Apple Search Ads, Meta, LinkedIn) | + piloto de aquisição paga de US$ 5–10 mil/mês |
| **Seed em execução (T3–T4 2026)** | + designer (possivelmente fracionado) | + expansão de analytics (Mixpanel ou Amplitude, se necessário) | + escala de mídia paga de US$ 20–50 mil/mês, + piloto de certificação Guides |
| **Série A (2027)** | + líder de marketing de performance + líder de conteúdo | + gasto dedicado em ferramentas (~US$ 2–5 mil/mês de software) | + escala de mídia paga de US$ 50–150 mil/mês, + internacional, + expansão vertical B2B |

A biblioteca de skills de marketing escala esses estágios. Cada canal adicionado não exige um aumento de headcount 1:1, porque cada skill codifica o fluxo de trabalho.

---

## 12. Banco de ideias táticas — referência cruzada das 139 ideias

A skill `marketing-ideas` cataloga 139 táticas de marketing comprovadas. As Seções 4–8 (AARRR) prescrevem o que estamos *fazendo*. Esta seção mapeia todo o universo do que é *possível* — cada ideia cruzada com o estágio do AARRR que ela atende principalmente, com a aplicabilidade e o timing para a Quietude.

Este é o cardápio exaustivo. O plano acima é o caminho curado. Quando passarmos para o T2 / T3 / Série A e liberarmos nova capacidade, é deste inventário que vamos puxar.

**Legenda de status:**

- **Agora (T1)** — já está no plano de 90 dias OU pode rodar em paralelo sem nova capacidade
- **T2** — pós-correção de base, pós-fundação; camadas do segundo trimestre
- **T3+** — pós-fechamento do seed, pós-GA; movimentos de expansão
- **T4+** — jogo de longo prazo / movimentos de grande investimento
- **Descartar / fora da marca** — incompatível com o tom de voz da marca, o modelo de negócio ou a categoria de produto da Quietude

### 12.1 Ideias de Aquisição (88 mapeadas)

**Agora (T1):**

| # | Ideia | Nota da Quietude |
|---|---|---|
| 1 | Easy Keyword Ranking (ranquear palavras-chave fáceis) | O cluster Tier 1 do plano de SEO (sistema nervoso, máscara de dormir, B2B) mira exatamente isso |
| 2 | SEO Audit (auditoria de SEO) | Rodar `/seo-audit quietude.app` trimestralmente; publicar os achados como conteúdo |
| 5 | Content Repurposing (reaproveitamento de conteúdo) | Sound Philosophy → ensaios → posts de LinkedIn → newsletter → ciclo de podcast |
| 6 | Proprietary Data Content (conteúdo com dados proprietários) | Estudo de psicofisiologia revisado por pares agora; dataset anonimizado de HRV / sono da Quietude depois |
| 7 | Internal Linking (links internos) | Embutido na estrutura de pilares/satélites do plano de SEO |
| 10 | Parasite SEO | O LinkedIn do Alex já faz isso; considerar espelhar no Substack |
| 12 | Marketing Jiu-Jitsu | Meditação-vs-Regulação É isso — virar a premissa de que "meditação funciona" contra si mesma |
| 36 | Quora Marketing | Responder "por que a meditação não funciona para mim" + HRV + perguntas somáticas |
| 37 | Reddit Keyword Research (pesquisa de palavras-chave no Reddit) | Minerar r/somatic, r/CPTSD, r/HSP, r/ADHD atrás da linguagem do ICP (alimenta a Customer Language #139) |
| 39 | LinkedIn Audience (audiência no LinkedIn) | Canal do Alex transformado em produto — principal topo de funil D2C hoje |
| 59 | Article Quotes (citações em artigos) | HARO / Help-A-B2B-Writer para Alex + Sam — vitórias fáceis de imprensa |
| 70 | Conference Speaking (palestras em conferências) | Alex: WELL Conference, eventos de design biofílico, Mindful Leadership Summit |
| 74 | Press Coverage (cobertura de imprensa) | Pitchar o estudo revisado por pares + gancho do influenciador de longevidade para 5 veículos no T1 |
| 109 | Public Demos (demos públicas) | Os eventos ao vivo da Quietude SÃO isso; instrumentar a conversão presencial → app |
| 114 | Moneyball Marketing | Já praticado — palavras-chave de SEO assimétricas, canais subvalorizados |
| 133 | Investor Marketing (marketing para investidores) | Captação do Alex — usar o canal de bastidores com angels para PR + apresentações |

**T2:**

| # | Ideia | Nota da Quietude |
|---|---|---|
| 3 | Glossary Marketing (marketing de glossário) | Glossário de som + sistema nervoso — "o que é polivagal", "o que é HRV", "o que é escuta somática" |
| 8 | Content Refreshing (atualização de conteúdo) | Revisitar o Pilar 1 trimestralmente com novos dados e atualizações de intenção de busca |
| 11 | Competitor Comparison Pages (páginas de comparação com concorrentes) | Quietude vs. Calm / Headspace / Brain.fm / Endel / Wavepaths — SERPs de alta intenção |
| 13 | Competitive Ad Research (pesquisa de anúncios dos concorrentes) | SpyFu + Facebook Ad Library antes de lançar a mídia paga |
| 17 | Quiz Marketing (marketing com quizzes) | "Qual é o seu perfil de sistema nervoso?" — gera semente de personalização + captura de leads |
| 25 | Facebook Ads | Criativo da máscara de dormir + conteúdo somático + retargeting dos participantes de eventos |
| 26 | Instagram Ads | Produto visual + anúncios nativos de Reels (especialmente a máscara de dormir) |
| 28 | LinkedIn Ads | Compradores B2B de espaços + ICP adjacente a investidores |
| 31 | Google Ads | Primeiro Apple Search Ads (intenção da App Store); Google para a máscara de dormir + B2B |
| 38 | Reddit Marketing | Participação autêntica em r/somatic, r/HSP, r/ADHD depois que existir uma base de conteúdo |
| 40 | Instagram Audience (audiência no Instagram) | Máscara de dormir + criadores somáticos; nativo de Reels |
| 44 | Comment Marketing (marketing de comentários) | Comentários ponderados em Huberman / the partner-event-business / Tim Ferriss / criadores de bem-estar |
| 49 | Monthly Newsletters (newsletters mensais) | Com a marca Quietude ou sincronizada com a newsletter da Sam no Substack |
| 54 | Affiliate Discovery via Backlinks (descoberta de afiliados via backlinks) | Descobrir quem linka para Calm/Headspace/Brain.fm — pitchar o programa de afiliados da Quietude a eles |
| 58 | Newsletter Swaps (troca de newsletters) | the partner-event-business, Substacks de bem-estar de fundadores, rede de investidores do Alex |
| 64 | Community Sponsorship (patrocínio de comunidades) | Newsletters somáticas, Substacks de bem-estar, comunidades de fundadores |
| 65 | Live Webinars (webinars ao vivo) | Alex + Sam apresentando "Som + o Sistema Nervoso" |
| 101 | Industry Interviews (entrevistas do setor) | Alex + Sam entrevistam especialistas da categoria (vira a semente do podcast da Quietude) |
| 102 | Social Screenshots (prints sociais) | Respostas de reflexão da Mira (anonimizadas, com consentimento) — ouro em prova social |
| 108 | Changelogs | Changelog público em `quietude.app/changes` — sinal de momentum do produto |
| 115 | Curation as Marketing (curadoria como marketing) | Destaque curado de "field recordings do ano"; diretório da Quietude Spaces |
| 135 | Support as Marketing (suporte como marketing) | Trazer momentos de suporte ao cliente / reflexão da Mira como conteúdo |
| 138 | Podcast Tours (turnê de podcasts) | Alex no Huberman, the partner-event-business, Tim Ferriss, Rich Roll, Rangan Chatterjee |

**T3+:**

| # | Ideia | Nota da Quietude |
|---|---|---|
| 4 | Programmatic SEO (SEO programático) | Páginas de cidades do Quietude Guides quando o programa Guides escalar |
| 9 | Knowledge Base SEO (SEO de base de conhecimento) | Quando os docs de ajuda crescerem o bastante para cobrir problema-solução |
| 14 | Side Projects (projetos paralelos) | Eventualmente uma ferramenta gratuita adjacente à Quietude que viva fora do app |
| 15 | Engineering as Marketing (engenharia como marketing) | Guia de interpretação de HRV; autoavaliação do sistema nervoso; diretório de busca de sound baths |
| 18 | Calculator Marketing (marketing com calculadoras) | Calculadora de latência do sono; índice de superestimulação |
| 20 | Microsites | Para momentos específicos de GTM (ex.: lançamento do GA da Mira) |
| 23 | Podcast Advertising (anúncios em podcasts) | Huberman, Tim Ferriss, Rich Roll, the partner-event-business — host-read mais relevante |
| 24 | Pre-targeting Ads (anúncios de pré-segmentação) | Públicos aquecidos via conteúdo antes da resposta direta |
| 29 | Reddit Ads | r/HSP, r/ADHD, r/somatic — alta densidade de ICP, baixa saturação de anunciantes |
| 30 | Quora Ads | Rico em intenção para buscas "por que a meditação não funciona" |
| 32 | YouTube Ads | Pre-roll em vídeos de Huberman / Lex Fridman / criadores de bem-estar |
| 33 | Cross-Platform Retargeting (retargeting entre plataformas) | Camada padrão quando a mídia paga estiver disparando |
| 35 | Community Marketing (marketing de comunidade) | Comunidade da Quietude Spaces (Discord/Circle); host de drop-ins mensais |
| 42 | Short Form Video (vídeo curto) | TikTok / Reels — educação somática + UGC da máscara de dormir |
| 55 | Influencer Whitelisting | Rodar anúncios pelas contas de embaixadores / Guides para dar autenticidade |
| 57 | Expert Networks (redes de especialistas) | O programa Quietude Guides É isso — hosts certificados que conseguem fazer marketing |
| 60 | Pixel Sharing (compartilhamento de pixel) | Padrão quando a mídia paga estiver disparando |
| 61 | Shared Slack Channels (canais compartilhados no Slack) | Slacks dos espaços parceiros (Aurora, Lumen, Stillwater) |
| 63 | Integration Marketing (marketing de integrações) | Apple Health (dados de HRV), Oura, Whoop — co-marketing |
| 66 | Virtual Summits (summits virtuais) | A Quietude participa ou realiza |
| 68 | Local Meetups (meetups locais) | Cidades com alta densidade de ICP (SF, NYC, LA, Austin) |
| 69 | Meetup Sponsorship (patrocínio de meetups) | Patrocinar meetups de bem-estar / biohacking |
| 72 | Conference Sponsorship (patrocínio de conferências) | Conferências do setor quando o orçamento for liberado |
| 75 | Fundraising PR (PR de captação) | O momento "Quietude capta US$ 3 milhões" quando o seed fechar |
| 78 | Product Hunt Launch (lançamento no Product Hunt) | Momento do lançamento público da Mira |
| 79 | Early-Access Referrals (referrals de acesso antecipado) | Lista de acesso antecipado do GA do app (referência cruzada com Referral) |
| 81 | Early Access Pricing (preço de acesso antecipado) | GA do app — tier de acesso antecipado travado para a primeira coorte |
| 82 | Product Hunt Alternatives (alternativas ao Product Hunt) | BetaList, Launching Next, AlternativeTo no GA |
| 97 | Playlists as Marketing (playlists como marketing) | A Quietude cura playlists no Spotify para escuta somática |
| 98 | Template Marketing (marketing com templates) | PDFs gratuitos de protocolo de "reset do sistema nervoso" |
| 100 | Promo Videos (vídeos promocionais) | Filmes de marca de alta qualidade — Ed Dorsey orienta, Matt Mikkelsen faz o áudio de campo |
| 103 | Online Courses (cursos online) | Curso Sound Philosophy do Alex; curso de metodologia somática da Sam |
| 107 | Podcasts | Podcast da Quietude — formato de entrevistas com especialistas da categoria e clientes |
| 111 | Challenges as Marketing (desafios como marketing) | "Reset do sistema nervoso em 21 dias" — com bom gosto, sem tom de fitness-bro |
| 113 | Controversy as Marketing (polêmica como marketing) | Meditação-vs-Regulação É uma polêmica leve — apostar com cuidado |
| 126 | YouTube Reviews (reviews no YouTube) | Pitchar a Quietude a YouTubers de bem-estar — nível de criadores fãs do Huberman |
| 127 | YouTube Channel (canal no YouTube) | Bastidores do design de som; demos de sessões da Sam |
| 129 | Review Sites (sites de avaliação) | Avaliações da App Store gerenciadas ativamente; Trustpilot para a Shopify da máscara de dormir |
| 130 | Live Audio (áudio ao vivo) | Twitter Spaces / LinkedIn Audio com o Alex sobre som + corpo |
| 134 | Certifications (certificações) | A certificação Quietude Guides É isso — piloto T3+ |

**T4+ / jogo de longo prazo:**

| # | Ideia | Nota da Quietude |
|---|---|---|
| 56 | Reseller Programs (programas de revendedores) | Plataformas de bem-estar corporativo (Modern Health, Lyra) como revendedoras |
| 67 | Roadshows | A Quietude Experiences É isso — pop-ups de máscara de dormir + sessão de escuta em 3 cidades |
| 71 | Conferences (conferências próprias) | "Som + o Corpo" sediada pela Quietude — momento de longo prazo que define a categoria |
| 76 | Documentaries (documentários) | A história do Alex tem qualidade de documentário — jogo de longo prazo |
| 77 | Black Friday Promotions (promoções de Black Friday) | Bundle de feriado máscara de dormir + Premium |
| 80 | New Year Promotions (promoções de Ano Novo) | Campanha de Ano Novo de reset do sistema nervoso |
| 84 | Giveaways (sorteios) | Sorteio de máscara de dormir com parceiro de marca (nível Wellness Mama) |
| 85 | Vacation Giveaways (sorteios de viagem) | Sorteio Quietude + parceiro de retiro (quietude.center poderia ser o local) |
| 87 | Powered By Marketing (marketing "powered by") | Selo "Sistema de som por Quietude" nas instalações B2B em espaços |
| 104 | Book Marketing (marketing com livro) | A Sound Philosophy como livro — âncora de posicionamento de longo prazo |
| 105 | Annual Reports (relatórios anuais) | "Estado do Sistema Nervoso" — dados da Quietude + comentário do setor |
| 106 | End of Year Wraps (retrospectivas de fim de ano) | "O seu ano do sistema nervoso" — equivalente ao Spotify Wrapped |
| 110 | Awards as Marketing (prêmios como marketing) | A Quietude cria um prêmio de design acústico biofílico inovador |
| 116 | Grants as Marketing (bolsas / fomento como marketing) | Assinaturas gratuitas da Quietude para terapeutas, assistentes sociais, socorristas |
| 119 | OOH Advertising (mídia out-of-home) | Outdoors em SF / NYC se o orçamento da Série A for liberado |
| 120 | Marketing Stunts (ações impactantes de marketing) | Uma instalação sonora pública poderia funcionar — combina com a marca |
| 121 | Guerrilla Marketing (marketing de guerrilha) | Instalação sonora no metrô / aeroporto — interessante, mas exige cuidado |
| 131 | International Expansion (expansão internacional) | Sede na Finlândia + ICP global — T4 ou pós-Série A |

**Descartar / fora da marca para a Quietude:**

| # | Ideia | Por que descartar |
|---|---|---|
| 16 | Importers as Marketing (importadores como marketing) | Não há dados de concorrentes para importar (bem-estar de consumo, não SaaS) |
| 19 | Chrome Extensions (extensões do Chrome) | Fora da plataforma (produto mobile-first) |
| 21 | Scanners | Nenhum encaixe óbvio de produto |
| 22 | Public APIs (APIs públicas) | Não é o negócio central |
| 27 | Twitter Ads | Prioridade menor, a menos que a presença do Alex no X cresça |
| 34 | Click-to-Messenger Ads (anúncios com clique para o Messenger) | Fora da marca (sem padrão de vendas por DM) |
| 41 | X Audience (audiência no X) | Depende da disponibilidade do Alex — adiar, a menos que ele queira |
| 43 | Engagement Pods (pods de engajamento) | Fora da marca |
| 73 | Media Acquisitions (aquisições de mídia) | Intensivo demais em capital neste estágio |
| 83 | Twitter Giveaways (sorteios no Twitter) | Fora do tom de voz da marca |
| 86 | Lifetime Deals (ofertas vitalícias) | Conflito de marca — pressiona o tom de "sem pressão" e prejudica a conta do LTV |
| 88 | Free Migrations (migrações gratuitas) | Não há dados de concorrentes para migrar |
| 89 | Contract Buyouts (compra de contratos) | Não se aplica a assinaturas D2C |
| 99 | Graphic Novel Marketing (marketing com graphic novel) | Fora da marca |
| 112 | Reality TV Marketing | Fora da marca |
| 117 | Product Competitions (competições de produto) | Não é um produto para desenvolvedores |
| 118 | Cameo Marketing | Fora da marca |
| 122 | Humor Marketing (marketing com humor) | O tom de voz da marca é sério; humor soaria deslocado |
| 123 | Open Source as Marketing (open source como marketing) | Biblioteca de áudio proprietária |
| 125 | App Marketplaces (marketplaces de apps) | Não se aplica a app nativo de consumo (sem o padrão app-dentro-de-app) |
| 128 | Source Platforms (plataformas de fonte) | G2 / Capterra são voltadas a B2B; o D2C usa avaliações da App Store |
| 132 | Price Localization (localização de preços) | T4+ — ligado à expansão internacional |
| 136 | Developer Relations (relações com desenvolvedores) | Não é um produto para desenvolvedores |

### 12.2 Ideias de Ativação (7 mapeadas)

| # | Ideia | Status | Nota da Quietude |
|---|---|---|---|
| 124 | App Store Optimization (otimização da App Store) | Agora | Prioridade do T1 — reescrita da listagem no tom de voz (também Aquisição) |
| 90 | One-Click Registration (cadastro com um clique) | Agora | OAuth (Apple, Google) para o cadastro no app — ganho padrão de ativação |
| 51 | Onboarding Emails (e-mails de onboarding) | T2 | Flow 2 — segurado até a UI estabilizar pós-reconstrução do onboarding |
| 96 | Onboarding Optimization (otimização do onboarding) | T1-T2 | O teste de 3 variantes É isso — trabalho principal de ativação |
| 47 | Founder Welcome Email (e-mail de boas-vindas do fundador) | T2 | Boas-vindas pessoais do Alex ou da Sam no início do Flow 2 |
| 48 | Dynamic Email Capture (captura dinâmica de e-mail) | T2 | Captura inteligente em `quietude.app` — intenção de saída + profundidade de rolagem |
| 95 | Concierge Setup (configuração concierge) | T3+ | Onboarding de alto contato para clientes B2B de espaços + assinantes de alto valor |

### 12.3 Ideias de Retenção (8 mapeadas)

| # | Ideia | Status | Nota da Quietude |
|---|---|---|---|
| 46 | Reactivation Emails (e-mails de reativação) | Agora | O Flow 4 vai ao ar nas semanas 3–4 — exatamente isso |
| 52 | Win-back Emails | T1 (semana 11-12) | Campanha avulsa em cima do Flow 4 |
| 53 | Trial Reactivation (reativação de trial) | T2 | Campanha de recuperação de trial expirado quando o paywall estiver disparando |
| 45 | Mistake Email Marketing (e-mail de "erro" proposital) | T2 | Quando algo realmente der errado, enviar um "ops" — gera engajamento |
| 50 | Inbox Placement (entregabilidade na caixa de entrada) | T1 | A estratégia de silos por subdomínio (`mail.quietude.app` / `commerce.quietude.app`) resolve isso |
| 91 | In-App Upsells (upsells in-app) | T2 | Pontos de upsell Premium dentro do app (também Receita) |
| 94 | Offboarding Flows (fluxos de saída) | T2 | Otimizar o fluxo de cancelamento para reter ou aprender — alimenta a inteligência de churn |
| 135 | Support as Marketing (suporte como marketing) | T2 | Histórias do suporte ao cliente viram conteúdo (também Aquisição) |

### 12.4 Ideias de Referral (5 mapeadas)

| # | Ideia | Status | Nota da Quietude |
|---|---|---|---|
| 62 | Affiliate Program (programa de afiliados) | Agora | A v1 do programa de embaixadores é exatamente isso — lançada com os 5 inbound |
| 137 | Two-Sided Referrals (referrals de dois lados) | T2 | Recompensar quem indica e quem é indicado — momento de compartilhar-depois-da-mudança + fluxo de presente |
| 92 | Newsletter Referrals (referrals de newsletter) | T3 | Se lançarmos uma newsletter, mecânica de referral no estilo Sparkloop |
| 93 | Viral Loops (loops virais) | T3 | Mecânicas de compartilhamento nativas pós-reflexão da Mira |
| 79 | Early-Access Referrals (referrals de acesso antecipado) | T3 | Referrals da lista de acesso antecipado do GA do app (referência cruzada com Aquisição) |

### 12.5 Ideias de Receita (3 mapeadas — a maioria das ideias serve ao topo de funil)

| # | Ideia | Status | Nota da Quietude |
|---|---|---|---|
| 91 | In-App Upsells (upsells in-app) | T2 | Prompts de upgrade Premium; cross-sell da máscara de dormir a partir do app (também Retenção) |
| 132 | Price Localization (localização de preços) | T4+ | Ajustar o preço ao poder de compra local quando for internacional |
| 86 | Lifetime Deals (ofertas vitalícias) | Descartar | Conflito de marca — veja a lista de descartes de Aquisição |

### 12.6 Ideias transversais / de fundação da marca

| # | Ideia | Status | Nota da Quietude |
|---|---|---|---|
| 139 | Customer Language (linguagem do cliente) | Agora | Respostas de reflexão da Mira + a linguagem dos 7 Ds = a fonte da verdade da linguagem do cliente em toda a copy |
| 114 | Moneyball Marketing | Contínuo | Encontrar canais subvalorizados em cada estágio — metodologia, não uma tática isolada |

### Resumo do banco de ideias

- **88 ideias aplicáveis à Aquisição** (o estágio dominante no estágio atual da Quietude — faz sentido, o produto da Quietude converte bem; o gargalo é o topo de funil)
- **7 ideias para Ativação, 8 para Retenção** (menos porque esses estágios são sobre profundidade, não amplitude — executar bem as poucas certas em vez de rodar um cardápio largo de táticas)
- **5 ideias para Referral** (guiado por programa, não por tática)
- **3 ideias para Receita** (a maior parte do trabalho de receita é estratégia de preço, não truques táticos)
- **2 transversais**
- **23 ideias descartadas por encaixe com a marca / modelo de negócio** — o posicionamento de categoria da Quietude restringe o que está disponível

**O que isso prova:** o plano cobre aproximadamente 30% da superfície tática disponível, não 100%. Isso é apropriado neste estágio e orçamento. À medida que a capacidade for liberada entre T2 → T3 → Série A, a referência cruzada vira o inventário do qual puxamos para escalar a atividade sem perder a coerência estratégica.

---

## 13. Mensuração, RACI, decisões em aberto, apêndice

### Mensuração — as métricas que importam

**Métrica norte (proposta):**
**Razão LTV combinado / CAC combinado por usuário adquirido**, em que:
- O LTV combinado soma a receita de assinatura do app + a receita de hardware (máscara de dormir + caixas de som) + quaisquer cross-sells, por coorte
- O CAC combinado soma o gasto pago + o custo de produção de conteúdo + as comissões de embaixadores + o gasto com ferramentas de lifecycle, por coorte

Isso captura o modelo de negócio: a cunha da máscara de dormir não é de graça se custa US$ X para ser fabricada, e a assinatura do app não é cara de adquirir se um momento de PR no estilo Bryan Johnson se paga sozinho.

Se for preferível uma única métrica para o foco do time, recorra a: **novos assinantes D2C por mês vindos de canais não pagos.** Isso isola os canais que se compõem, dos quais a estratégia de longo prazo depende.

**Indicadores antecedentes por estágio do AARRR:**

| Estágio | Indicadores antecedentes |
|---|---|
| Aquisição | Visitas orgânicas/mês (geral + por pilar), taxa de visita-para-instalação na App Store, engajamento no LinkedIn do Alex → assinantes de e-mail, taxa de conversão de evento para app, visitas atribuídas a embaixadores |
| Ativação | Conversão Dia 1 / Dia 7 / Dia 35 → pago, taxa de conclusão da sessão de onboarding, conclusão da reflexão da Mira na primeira sessão |
| Retenção | Retenção em 30 / 60 / 90 dias, churn mensal, taxa de reativação do Flow 4, taxa de ativação hardware → app |
| Referral | Novas assinaturas atribuídas a embaixadores (Dub), taxa de compartilhar-depois-da-mudança, referrals do piloto Guides (quando no ar) |
| Receita | MRR combinado, ARPU, % de adoção do plano anual, LTV por coorte, taxa de attach da máscara de dormir |

**Cadência de revisão:**
- **Semanal:** alinhamento de 30 min fCMO ↔ Alex. Placar AARRR + o que foi entregue nesta semana.
- **Mensal:** Revisão completa de métricas (alinhamento ampliado, com a Sam). Comparar com as metas trimestrais de KPI.
- **Trimestral:** Recalibragem do plano. O que está funcionando, o que não está, quais movimentos de estágio de funding estamos disparando.

### RACI

| Domínio | Responsável (R) | Aprovador (A) | Consultado (C) | Informado (I) |
|---|---|---|---|---|
| Plano estratégico (este documento) | Casey | Alex | Sam, Emily | Time |
| Tom de voz da marca | Alex + Sam | Alex + Sam | Casey | Time |
| Implementação do app + onboarding | Devon | Alex | Casey | Time |
| Fluxos de lifecycle (Customer.io) | Casey | Alex | Sam (QA de copy) | Time |
| Conteúdo de SEO | Casey | Casey | Sam, Alex | Time |
| Copy da App Store | Casey | Alex | Sam | Time |
| Cadência de LinkedIn do Alex | Alex | Alex | Casey (orquestração) | Time |
| Eventos | Alex + Sam | Alex | Casey (só instrumentação) | Time |
| Programa de embaixadores | Casey | Casey | Alex | Time |
| Vendas B2B | Alex | Alex | Casey (estudos de caso) | Time |
| Preço | Alex | Alex | Casey | Sam |
| Narrativa para investidores | Alex | Alex | Casey, Sam | Time |
| Programa Quietude Guides (T3+) | A definir (provavelmente uma contratação futura) | Alex + Sam | Casey | Time |
| Futura contratação de marketing (T3) | Casey | Alex | Sam | Time |

### Decisões em aberto que bloqueiam o plano

As mais bloqueantes, ranqueadas por impacto:

1. **Domínio canônico.** Os dados de SEO + este plano recomendam `quietude.app`. Precisa de aprovação da diretoria + plano de execução dos 301. *Bloqueia: consolidação de domínio, base de SEO, migração do remetente de e-mail.*
2. **Definição da métrica de retenção.** Reconciliar a alegação de 38% de retenção em 12 meses com o churn mensal de 29% na App Store. *Bloqueia: dashboards limpos, coerência da narrativa para investidores, leitura dos testes de lifecycle.*
3. **Escopo da reflexão pós-sessão da Mira.** A Mira já suporta isso ou é uma construção nova? *Bloqueia: Variantes 1 e 2 do onboarding (que dependem do momento de reflexão da Mira), movimentos de composição da retenção.*
4. **Cronograma de estabilidade da UI do app.** Quando a remoção do headphone gate + a reconstrução do onboarding permitem que o Flow 2 vá ao ar sem risco de retrabalho? *Bloqueia: Flow 2, lifecycle completo, timing da aquisição paga.*
5. **Cronograma do lançamento do GA.** Quando o beta limitado vira GA? *Bloqueia: escala da aquisição paga, planejamento de GTM do T3.*
6. **Verdade de base da estrutura de preços.** O que de fato é cobrado hoje? *Bloqueia: conclusões da auditoria de preço, teste do plano anual como padrão, conta do LTV combinado.*
7. **Escopo da primeira contratação de marketing.** Dono de lifecycle + conteúdo, ou outra coisa? Quando a descrição da vaga será escrita? *Bloqueia: plano de capacidade do T3, sucessão do trabalho operacional do fCMO.*
8. **Estrutura de comissão dos embaixadores.** US$/assinatura, rev-share, híbrido? *Bloqueia: lançamento do programa de embaixadores, dashboards de atribuição.*

### Apêndice — links de aprofundamento

**Publicado para o time via o repositório do GitHub `Quietude-Inc/quietude-context`:**
- `marketing/seo/plan.md` — Plano completo de SEO de 90 dias + pesquisa de palavras-chave
- `marketing/seo/keyword-shortlist.md` — Lista curta de palavras-chave Tier 1
- `marketing/seo/raw/` — Extrações das APIs do Ahrefs + DataForSEO
- `marketing/onboarding-recommendation.md` — Plano de teste de onboarding com três variantes

**Contexto estratégico escrito pelos fundadores** (na base de conhecimento interna da Quietude):
- Seed deck — Narrativa para investidores
- Sound Philosophy — Documento de trabalho técnico/filosófico do Alex
- Marketing OS — Tom de voz da marca, ritmo de conteúdo, sistema visual
- Documento de ICP — Perfil da audiência D2C
- Nota Meditação-vs-Regulação (2026-05-19) — Pilar central de conteúdo
- Transcrição da call de kickoff (2026-05-18) — Decisões + perguntas em aberto
- Snapshot da copy da App Store + análise de lacuna de voz
- Snapshot de métricas da App Store (2026-05-16)
- Inventário dos fluxos de lifecycle do Customer.io

---

*Plano de Marketing v1. Preparado por Casey Reed (fCMO), 2026-05-27. Para revisão e discussão do time.*
