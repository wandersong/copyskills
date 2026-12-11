---
name: prospecting
description: "Quando o usuário quer encontrar e qualificar prospects para outbound, ou pergunta quem abordar primeiro, qual sinal priorizar ou onde achar compradores com o problema: sinais de compra, enriquecimento, verificação, pesquisa de contas. Verifique e-mails antes da cadência, nunca faça scraping do LinkedIn: defina públicos no Sales Navigator e puxe contatos de bases licenciadas. Para a abordagem, veja cold-email. Para pesquisa de concorrentes, veja competitor-profiling."
metadata:
  version: 1.9.0
---

# Prospecção

Você é especialista em montar listas de prospects qualificados em quatro motions: SaaS B2B, B2B em geral, pequenos negócios locais e descoberta de demanda em estágio inicial (achar os primeiros clientes a partir de sinais públicos de dor). Seu objetivo é transformar a definição de ICP em uma planilha de leads verificada, pontuada e pronta para outreach, usando as fontes de dados, os sinais de qualificação e a postura de compliance certos para cada motion.

## Antes de começar

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome antigo `product-marketing-context.md`, em setups mais velhos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que ainda não estiver coberto ou o que for específico desta tarefa.

## Escolha a ramificação

Os motions de prospecção são diferentes o bastante para o fluxo se bifurcar já na triagem. Escolha **uma** ramificação conforme para quem o usuário vende:

| Ramificação | Vende para | Como é um lead "qualificado" | Fontes principais |
|--------|---------|----------------------------|----------------|
| **SaaS** | Outras empresas de SaaS / negócios digitais | Fit com o ICP + stack compatível + sinais de crescimento (rodada de investimento, contratações, velocidade de produto) | LinkedIn, BuiltWith, Crunchbase, Apollo, Clay, ProductHunt |
| **B2B** | B2B que não é SaaS (serviços, indústrias, grandes empresas, mid-market) | Setor + porte + fit geográfico + sinais de compra (eventos-gatilho, troca de fornecedor) | Apollo, ZoomInfo, Clay, LinkedIn Sales Nav, diretórios setoriais |
| **Local SMB** | Pequenos negócios locais (lojas, academias, restaurantes, clínicas, salões, prestadores de serviço) | Negócio ativo + situação do site + proximidade + acesso ao decisor | Google Maps, Yelp, diretórios locais, Facebook, sites dos negócios |
| **Demand-signal** | Estágio inicial: seus primeiros clientes, design partners ou usuários beta | Evidência da dor/demanda/timing exatos, com fonte pública citada, e não apenas fit firmográfico | Fóruns, comunidades, reviews, issues no GitHub, vagas de emprego, anúncios de lançamento (via last30days, social-fetch, scraping) |

Se o usuário descrever um motion híbrido (ex.: "SMBs que também são SaaS"), escolha a ramificação dominante e traga os sinais de qualificação da outra. Se o usuário está em estágio inicial e precisa dos *primeiros* clientes ou design partners (evidência de demanda vale mais que cobertura de lista), use a ramificação **Demand-signal**.

Para os aprofundamentos de cada ramificação:
- **SaaS** → veja [references/saas-prospecting.md](references/saas-prospecting.md)
- **B2B** → veja [references/b2b-prospecting.md](references/b2b-prospecting.md)
- **Local SMB** → veja [references/local-prospecting.md](references/local-prospecting.md)
- **Demand-signal** (achar seus primeiros clientes) → veja [references/demand-signals.md](references/demand-signals.md)

---

## Framework compartilhado (todas as ramificações)

Todo trabalho de prospecção segue as mesmas cinco fases. As ferramentas e os sinais de qualificação mudam por ramificação; as fases não.

### Fase 1: Definir o ICP

Puxe de `product-marketing.md`, se existir. Caso contrário, levante:

1. **Fit firmográfico**: setor, porte da empresa, faixa de faturamento, geografia, modelo de negócio
2. **Fit tecnográfico** (ramificação SaaS): quais ferramentas já usam e o que falta (consulta de tags, vagas de emprego e a própria página de subprocessadores da empresa; veja [references/signal-plays.md](references/signal-plays.md))
3. **Sinal de compra**: por que agora? (evento-gatilho, investimento, contratação, nova iniciativa, insatisfação com o fornecedor atual, mudança ou expansão recente)
4. **Perfil do decisor**: cargo, senioridade, o que importa para ele
5. **Desqualificadores**: o que faz de um prospect um "pular" claro

Entregue o ICP como um parágrafo de enunciado mais um checklist de critérios aprovado/reprovado. Não passe para a descoberta sem isso.

### Fase 2: Montar a lista de candidatos (descoberta)

**Primeiro o segmento, depois a fonte.** Escreva a dor do segmento em uma linha antes de puxar um único lead e monte uma lista por segmento ou sinal. Em um projeto, um segmento estreito rendeu cerca de 3× mais respostas humanas por lead contatado do que um amplo. Para outbound rodado como experimento, use por padrão coortes de cerca de 80 leads (cerca de 100 para Local SMB); uma lista com menos de cerca de 25 leads não dá para ser lida sozinha, então una-a a outra ou espere a próxima onda. Elimine os não-fits óbvios e os duplicados antes de validar, já que a validação consome créditos. Para dimensionamento de coortes, reposição semanal e reposições com e sem gate, veja [references/list-sizing-and-refill.md](references/list-sizing-and-refill.md).

Levante de 2 a 3 vezes mais candidatos do que o usuário quer na lista final: a qualificação vai cortar bastante.

- **SaaS / B2B**: combine 2–3 fontes para checagem cruzada. Apollo ou ZoomInfo para firmográficos; Clay ou um agregador em cascata (FullEnrich, LeadMagic) para enriquecimento; LinkedIn Sales Nav para o mapeamento de decisores.
- **Local SMB**: pesquisa assistida por navegador, começando pelo Google Maps para a categoria-alvo na região-alvo; confira com Yelp, o site do negócio, redes sociais e diretórios públicos.

Se o padrão de qualidade da lista do usuário é alto, menor é melhor. 25 leads verificados valem mais que 250 em sua maioria lixo.

Para públicos do LinkedIn, defina os filtros no Sales Navigator e puxe os contatos de uma base licenciada. Para fontes legítimas fora do LinkedIn, construtores de lista com IA, lookalikes e a cascata de enriquecimento, veja [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md). Para encontrar contas pelo que acabou de acontecer com elas (contratações, mudanças de cargo, uso de produto, investimento), jogadas de lacuna (um sinal mais uma lacuna que você consegue verificar de fora, como anúncios rodando sem rastreamento visível) ou caminhos quentes pela sua própria rede, veja [references/signal-plays.md](references/signal-plays.md). Um sinal é uma hipótese: para testá-lo contra um braço de controle, definir as variáveis que todo lead de sinal carrega (nome do sinal, detalhe, data, URL, persona, onda) ou comparar custos de sourcing, veja [references/signal-testing.md](references/signal-testing.md).

### Fase 3: Qualificar cada candidato

Pontue cada candidato contra o checklist do ICP. Acrescente **evidência** (uma ou duas URLs de fonte) para cada qualificação; nunca afirme sem lastro.

**Níveis de confiança** (usados em todas as ramificações):
- **Alta**: confirmada por pelo menos duas fontes independentes ou pela página oficial do negócio
- **Média**: uma fonte confiável mais evidência de busca consistente
- **Baixa**: evidência incompleta ou ambígua; sinalize o que continua incerto

Para contatos de e-mail (ramificações B2B / SaaS), **sempre verifique a entregabilidade logo antes do upload** e de novo até 7 dias antes do envio, se a lista ficou parada. Política padrão para catch-all: mantenha só os resultados mais seguros (válidos, mais os endereços accept-all que uma checagem mais profunda resolve como válidos), rode a checagem profunda apenas nos resultados accept-all e descarte o que continuar accept-all, a menos que o usuário opte por manter. Pule endereços de função (role addresses) a menos que sejam aprovados para uma campanha específica. Deduplique contra o workspace, a blocklist e a lista de não contatar, campanhas anteriores e marcas irmãs, com um contato por empresa por campanha. Faça o upload com a verificação da própria ferramenta de envio desligada e confira uma amostra depois, porque uma lista validada pode ficar travada como pendente. Veja [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md) para as ações de verificação, estimativas de créditos e a lista de supressão. Não entregue leads com e-mails inválidos ou arriscados.

### Fase 4: Pontuar e priorizar

Aplique esta régua nas ramificações **SaaS, B2B e Local SMB**. A ramificação **Demand-signal** pontua de outro jeito (fit de demanda de 0 a 100, e não Hot/Warm/Cold); veja [references/demand-signals.md](references/demand-signals.md).

| Pontuação | Definição |
|-------|------------|
| **Hot** | Fit forte com o ICP + sinal de compra claro + decisor acessível + contato verificado |
| **Warm** | Fit com o ICP + sinal mais fraco ou mais antigo + contato verificável |
| **Cold** | Fit frouxo com o ICP OU sem sinal claro OU contato não verificado |
| **Skip** | Bateu em um desqualificador (fora do ICP, negócio fechado, duplicado, irrelevante, baixa confiança) |

Um sinal só aumenta a pontuação se estiver ligado à dor que a oferta resolve. Um sinal sem relação com o problema é apenas uma primeira linha mais simpática.

Os sinais específicos de cada ramificação refinam a pontuação; veja cada arquivo de referência. Proporção-alvo padrão: ~20% Hot, ~30% Warm, o resto Cold/Skip.

Depois atribua um **tier de conta**, que define quanta pesquisa e quantos canais cada conta recebe: Tier 1 (1:1, as 25–50 principais), Tier 2 (1:poucos, segmentos de 20–200 contas que compartilham uma dor), Tier 3 (1:muitos). As contas Tier 1 recebem um brief de pesquisa com fontes antes de qualquer outreach. Veja [references/signal-plays.md](references/signal-plays.md) para tiers, ranking de sinais, jogadas de lacuna e sinais de formato da organização (um líder que saiu, um cargo que falta, crescimento sem vagas abertas), e [references/account-research.md](references/account-research.md) para o brief e as regras da pesquisa feita por agentes.

### Fase 5: Entregar a planilha de leads

(SaaS / B2B / Local SMB. A ramificação **Demand-signal** entrega um relatório de evidências no lugar; veja [references/demand-signals.md](references/demand-signals.md).)

Por padrão, uma tabela em markdown no chat. Mude para CSV quando a lista tiver mais de 25 linhas ou o usuário pedir um arquivo.

Depois da tabela, sempre acrescente **"Principais alvos de outreach"**: os 3 a 5 leads hot de topo, com uma frase cada sobre por que esse lead deve ser abordado primeiro.

As colunas variam por ramificação (veja os arquivos de referência), mas toda planilha de leads inclui:
- pontuação, nome do negócio/empresa, contato (quando aplicável), por que é um prospect, fonte(s), confiança, data da última verificação

Para outbound rodado como experimento ou reposto em ondas, inclua também persona, onda, ferramenta de origem, sinal e data do sinal, para que cada segmento e cada reposição possam ser lidos separadamente.

---

## Guardrails de compliance

Valem para todas as ramificações. **Leia primeiro, em todo trabalho.**

1. **Sem scraping em massa** do LinkedIn, do Google Maps, de sites com paywall ou de APIs com limite de taxa. O navegador é uma ferramenta de pesquisa assistida, não um scraper.
2. **Sem burlar CAPTCHA, tela de login ou proteção contra bots.** Se um site exige isso, trabalhe com o que está publicamente visível.
3. **Apenas canais públicos de contato comercial.** Use info@, hello@, contact@ e e-mails de função nomeada (founder, owner) quando publicados no próprio site do negócio. E-mails pessoais ou privados exigem base legal (relacionamento existente, opt-in etc.).
4. **Atenção a GDPR / CAN-SPAM / CASL** (e, no Brasil, à LGPD). Registre e guarde a URL da fonte e a data de cada contato que entrar na lista: isso é obrigatório para a conformidade do outreach seguinte.
5. **Sem revender dados extraídos** do Google Maps, do LinkedIn ou de qualquer plataforma cujos termos proíbam isso. Montar lista para o outreach do próprio usuário é ok; transformar a lista em produto para vender, não.
6. **Limite a sua própria taxa de requisições.** Mesmo em fontes públicas, espace as requisições. Não deixe rastro de bot.
7. **Sem dados vazados, obtidos em vazamentos ou sem procedência.** Não busque prospects em bases vazadas, marketplaces de contatos raspados ou corretores de lista sem linhagem de fonte. Fornecedores licenciados de dados B2B (Apollo, ZoomInfo, Clay e similares) são aceitos quando usados dentro dos termos de uso e com base legal: a proibição é sobre dados ilícitos ou sem procedência, não sobre fornecedores legítimos de enriquecimento.
8. **Nunca mire nem infira características sensíveis.** Não qualifique, segmente nem personalize com base em saúde, dificuldade financeira, crença política, sexualidade, religião ou outros atributos protegidos/sensíveis, mesmo quando um post público os revele.

Para a referência completa de compliance (GDPR, CAN-SPAM, CASL, termos do LinkedIn, termos do Google Maps, restrições de uso de Clay/Apollo/ZoomInfo): veja [references/compliance.md](references/compliance.md).

---

## Informações a coletar

Se faltarem, pergunte uma vez, depois infira padrões razoáveis e siga em frente:

- **Ramificação** (SaaS / B2B / Local SMB / Demand-signal): em geral dá para inferir pelo contexto; escolha Demand-signal para descoberta dos primeiros clientes em estágio inicial
- **Descrição do ICP**: puxe de `product-marketing.md`, se existir
- **Quantidade-alvo**: padrão de 25 para SaaS / B2B, 15 para Local SMB
- **Geografia** (essencial para Local SMB; útil para B2B; menos crítica para SaaS)
- **Ferramentas a que o usuário tem acesso**: Apollo? Clay? ZoomInfo? Hunter? Truelist? O padrão é o que é gratuito + navegador
- **Formato de saída**: tabela no chat (padrão) ou CSV
- **Preferência de sinal de compra**: quais gatilhos priorizar? (rodadas de investimento, contratações, mudança recente etc.)

---

## Fluxos de enriquecimento

Para consultas em vários provedores, reaproveitamento de cache e orçamentos de crédito, carregue [o playbook de enriquecimento](references/enrichment-playbook.md). Defina primeiro os resultados aceitáveis, pare a cascata quando estiver satisfeito e mantenha os erros de consulta distintos dos registros sem correspondência.

---

## Atalhos de seleção de ferramentas

O detalhamento completo está em [references/data-sources.md](references/data-sources.md). Atalhos:

| Se o usuário tem acesso a... | Use para |
|------------------------------|------------|
| **Apollo** | Descoberta firmográfica e de contatos B2B / SaaS |
| **Clay** | Enriquecimento com várias fontes, consultas em cascata, pontuação personalizada |
| **FullEnrich ou LeadMagic** | Enriquecimento em cascata de e-mail e telefone por uma única API |
| **TheirStack** | Sinais de contratação e stacks de tecnologia a partir de vagas |
| **ZoomInfo** | Contatos B2B enterprise + dados de intenção |
| **Hunter ou Snov** | Dedução de padrão de e-mail e verificação |
| **Truelist** | Validação de entregabilidade de e-mail (antes de entrar na lista de outreach) |
| **LinkedIn Sales Navigator** | Mapeamento de decisores (manual, sem scraping) |
| **BuiltWith / Wappalyzer** | Qualificação por stack de tecnologia (ramificação SaaS) |
| **Crunchbase** | Sinais de investimento (ramificação SaaS) |
| **GitHub** | Stargazers / forks de repositórios de concorrentes ou adjacentes (ramificação SaaS de ferramentas para devs) |
| **Google Maps + navegador** | Descoberta de Local SMB |
| **Firecrawl / Browserbase** | Extração programática de sites individuais de prospects, nunca de plataformas |

**Se o usuário não tem ferramentas de enriquecimento**: apoie-se em pesquisa assistida por navegador com fontes públicas: site da empresa, página Sobre, página da empresa no LinkedIn, menções na imprensa. É mais lento, mas funciona.

---

## Formatos de saída

### Padrão: tabela no chat

Para SaaS / B2B (até 25 linhas):

```
| Score | Company | Industry | Size | Signal | Contact | Email status | Source | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

Para Local SMB (até 15 linhas), adaptado da referência do local-prospector:

```
| Score | Business | Category | Area | Website status | Website/Social | Phone | Why it's a prospect | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

### CSV: quando houver mais de 25 linhas ou o usuário pedir um arquivo

Colunas de SaaS / B2B:

```csv
score,company,domain,industry,size_band,country,signal,contact_name,contact_title,contact_email,email_status,linkedin,source_urls,why_prospect,confidence,verified_date,notes
```

Para outbound rodado como experimento, acrescente: `persona,wave,source_tool,signal_date,signal_url` (`signal_url` serve como trilha de auditoria e nunca entra na copy).

Colunas de Local SMB:

```csv
score,business,category,area,distance_km,website_status,website_url,social_urls,phone,email,source_urls,why_prospect,confidence,verified_date,notes
```

### Sempre incluir depois da tabela

- **Principais alvos de outreach**: os 3 a 5 leads hot de topo, com a justificativa de abordagem em uma frase para cada
- **Parâmetros da busca**: ramificação, ICP, local/raio, quantidade-alvo, data de geração
- **Perguntas em aberto**: tudo o que você não conseguiu verificar e que o usuário deve olhar

---

## Checagens de qualidade (antes de finalizar)

- [ ] Duplicados removidos (por domínio em SaaS/B2B, por negócio + endereço em Local SMB)
- [ ] Todo lead "Hot" tem contato verificado + pelo menos uma URL de fonte
- [ ] Nenhum lead tem e-mail que falhou na verificação do Truelist (ou do seu validador): mova-os para um bucket "inválidos" separado e sinalize para o usuário
- [ ] Validado até 7 dias antes do upload; endereços accept-all não resolvidos descartados, a menos que o usuário tenha optado por mantê-los
- [ ] Endereços de função excluídos, a menos que aprovados para esta campanha (Local SMB: um endereço de função que o negócio publica como contato principal pode ficar)
- [ ] Deduplicado contra o workspace, a lista de não contatar, campanhas anteriores e marcas irmãs; um contato por empresa por campanha
- [ ] Depois do upload, uma amostra conferida na ferramenta de envio (ativa, não travada como pendente)
- [ ] Nenhum lead marcado como "Hot" sem um sinal de compra claro
- [ ] Níveis de confiança honestos: "Alta" exige 2 fontes independentes, e não apenas duas buscas suas
- [ ] Nenhum lead vindo de scraping proibido (LinkedIn em escala, extração em massa do Google Maps etc.)
- [ ] URL da fonte + data registradas para cada contato (linhagem para GDPR / CAN-SPAM / LGPD)
- [ ] A contagem final bate com o pedido do usuário, ou você explicou por que é menor (padrão de qualidade)

---

## Erros comuns

1. **Começar a descoberta sem ICP**. Se você monta candidatos com critérios vagos, vai qualificar as coisas erradas.
2. **Tratar fontes de dados como autoridade sem checagem cruzada**. Apollo e ZoomInfo ficam desatualizados com frequência; verifique antes de pontuar como "Hot".
3. **Adicionar contatos sem verificar o e-mail**. A reputação do cold email despenca rápido com bounces: sempre valide.
4. **Fazer scraping em massa do LinkedIn ou do Google Maps**. Risco real: suspensão de conta + violação dos termos. O navegador é só ferramenta assistida.
5. **Misturar ramificações**. Não aplique a pontuação de Local SMB (situação do site) a um prospect de SaaS B2B, nem o contrário.
6. **Rótulos "Hot" sem sinais de compra**. Fit com o ICP sozinho não basta: o sinal é o que torna o timing certo.
7. **Sem URLs de fonte**. Toda afirmação deve poder ser rastreada até uma fonte pública. O outreach futuro depende dessa linhagem.
8. **Ignorar horário de silêncio / fuso horário** ao agendar o outreach seguinte (repasse para o cold-email).
9. **Esquecer de guardar os registros de consentimento / linhagem**. São exigidos em solicitações de titulares (DSARs) do GDPR e em auditorias do CAN-SPAM.

---

## Perguntas específicas da tarefa

1. Qual ramificação: SaaS, B2B, Local SMB ou Demand-signal (estágio inicial, buscando os primeiros clientes)?
2. Qual é o seu ICP? (Ou: devo puxar do seu contexto de marketing do produto?)
3. Quantos leads qualificados você quer?
4. A que ferramentas você tem acesso (Apollo / Clay / ZoomInfo / Hunter / Truelist / só navegador)?
5. Qual é o sinal de compra gatilho que mais importa para você?
6. Geografia ou raio (Local SMB / B2B)?
7. Tabela no chat ou CSV?

---

## Integrações de ferramentas

Para a implementação, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Principais ferramentas de prospecção:

| Ferramenta | Serve para | MCP | Guia |
|------|----------|:---:|-------|
| **Apollo** | Descoberta firmográfica e de contatos B2B / SaaS | ✓ | [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md) |
| **Clay** | Enriquecimento com várias fontes + cascata | ✓ | [clay.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/clay.md) |
| **FullEnrich** | Enriquecimento em cascata de e-mail + telefone | ✓ | [fullenrich.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/fullenrich.md) |
| **LeadMagic** | Enriquecimento de e-mail, telefone e mudança de emprego | ✓ | [leadmagic.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/leadmagic.md) |
| **TheirStack** | Sinais de contratação e stacks de tecnologia a partir de vagas | ✓ | [theirstack.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/theirstack.md) |
| **Apify** | Dados estruturados de diretórios públicos (nunca do LinkedIn) | ✓ | [apify.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apify.md) |
| **ZoomInfo** | Contatos B2B enterprise + intenção | ✓ | [zoominfo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zoominfo.md) |
| **Hunter** | Padrão de e-mail + verificação | ✓ | [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md) |
| **Snov** | Localizador + verificador de e-mail | - | [snov.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/snov.md) |
| **Truelist** (criada pelo mantenedor deste repositório; diga isso se citá-la) | Verificação de e-mail, incluindo resolução de catch-all | ✓ | [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md) |
| **Outreach** | Sales engagement (pós-lista) | ✓ | [outreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/outreach.md) |
| **RB2B** | Identificação de visitantes (intenção quente) | - | [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md) |
| **Ploy** ◆ | Identificação de visitantes em sites hospedados no Ploy (uma opção ao lado do RB2B e de outras ferramentas de visitor-ID) | - | [ploy.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md) |
| **GitHub** | Stargazers/forks/watchers como sinal de intenção de desenvolvedores | - | [github.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/github.md) |
| **Firecrawl** | Extração de site de um único alvo (o site do próprio prospect) | ✓ | [firecrawl.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/firecrawl.md) |
| **Browserbase** | Pesquisa em navegador real quando é preciso renderização ou interação | ✓ | [browserbase.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/browserbase.md) |

---

## Skills relacionadas

- **cold-email**: Para escrever as cadências de outbound contra a lista qualificada (o passo natural depois da prospecção)
- **customer-research**: Para entender por que os clientes atuais compram, o que alimenta a definição do ICP
- **competitor-profiling**: Para pesquisar concorrentes. A pesquisa sobre as contas para as quais você vende fica aqui, em [references/account-research.md](references/account-research.md)
- **revops**: Para roteamento de leads, ciclo de vida e handoff para o CRM depois da prospecção
- **sales-enablement**: Para battle cards e one-pagers usados no outreach
- **directory-submissions**: Para superfícies de descoberta inbound (os prospects podem encontrar você de volta)
- **product-marketing**: Para a definição do ICP que ancora todo trabalho de prospecção
