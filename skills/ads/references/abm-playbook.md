# Playbook de ABM (pago)

Account-based marketing com anúncios: segmentar contas nomeadas no LinkedIn e no Meta, acelerar o pipeline em aberto e costurar os canais entre si. Anúncios de ABM são um motion de *influência no pipeline*, não de geração de leads: meça de acordo.

## Conteúdo

- Quando fazer ABM (go/no-go)
- ABM no LinkedIn
- ABM no Meta
- Campanhas de aceleração (anúncios contra o pipeline em aberto)
- Orquestração entre canais
- Remarketing entre canais com UTM
- Orquestração com vendas
- Medindo o ABM

## Quando fazer ABM (go/no-go)

Rode ABM pago quando: a lista de contas-alvo tem ≥ ~1.000 empresas (ou você aceita a economia de 1:1/1:poucos), o ticket é de ~US$ 25 mil+, o ciclo de vendas passa de 60 dias, vendas e marketing estão de fato alinhados sobre a lista e (no Meta) há enriquecimento de contatos disponível.

Pule quando: a TAL tem menos de ~500 contas e não há enriquecimento, não há dados próprios (first-party), a verba é menor que ~US$ 3 mil/mês ou o ciclo é curto e transacional: a segmentação padrão por ICP vai render mais.

## ABM no LinkedIn

Três motions, conforme o tamanho da lista:

- **1:1**: adicione a empresa pelo nome; criativo totalmente personalizado para uma conta.
- **1:poucos**: até ~10–20 contas por campanha, com um ângulo de dor/setor em comum.
- **1:muitos**: lista enviada (ou segmentação nativa), criativo escalado.

**Mecânica de listas:**
- O LinkedIn precisa de **300 membros correspondidos no mínimo** para entregar; mire em 1.000+ linhas (duplicar nomes de empresas para encher o upload é aceitável: ele deduplica na correspondência). Listas de contatos correspondem melhor em escala (o LinkedIn sugere ~10 mil e-mails); **listas de empresas ganham das listas de contatos** para a maioria dos times: são mais fáceis de levantar, têm melhores taxas de correspondência e dão menos manutenção.
- Públicos de ABM frios precisam de ~15 mil membros para entregar com confiabilidade.
- **Segmente listas mistas.** Deixada como um único público, o LinkedIn entrega demais para as maiores empresas da lista: já houve contas paradas em 15% de cobertura da lista porque o algoritmo se fixou em algumas grandes. Divida em faixas homogêneas (ex.: enterprise / mid-market / SMB), com campanhas e verbas separadas.
- A segmentação por lista costuma comprar alcance bem mais barato que a segmentação firmográfica nativa, com engajamento mais forte de decisores.
- Use o relatório de engajamento por empresa (Audiences → clique na lista) para achar contas prioritárias mal atendidas e depois separe-as em uma campanha dedicada.

**Páginas de conta.** Para 1:1 e 1:poucos, mande o clique para uma página feita para aquela conta ou segmento, não para a homepage genérica. Formas de construí-las:
- **Camada de personalização sobre o site existente** (Mutiny e similares): troca headlines e provas conforme a empresa visitante.
- **Template de CMS alimentado por uma lista** (CMS do Webflow, WordPress ou Framer, com Clay, Whalesync ou a API do CMS preenchendo um item por conta).
- **Rota dinâmica codificada à mão** lendo do seu CRM ou de uma planilha.
- **Plataforma de sites com IA** (o Ploy ◆ documenta uma linha do Clay postando em um webhook que roda um Ploybook para publicar `/for/<company>`; ◆ marca um [Verified Partner](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) deste repositório, divulgação, não endorsement).

Seja qual for a sua escolha: mantenha as páginas de conta em `noindex` e fora do sitemap, use apenas fatos públicos ou first-party sobre a conta e faça uma pessoa revisar antes de qualquer publicação.

**Criativo 1:1 personalizado:** colocar o nome/logo da conta-alvo no criativo pode elevar o CTR em ~5–10× sobre anúncios genéricos. **Exceção legal: não rode anúncios personalizados com nome/logo da empresa na Alemanha**: é uma questão de lei de privacidade, não de política da plataforma.

**Limite de frequência:** mire em ~3 impressões/pessoa/semana nas contas prioritárias. Mecânica: monte um público de engajamento por empresa com as contas que passaram de ~500 impressões nos últimos 7 dias e adicione-o como *exclusão*: ele tira as contas da rotação sozinho conforme elas esfriam. Ajuste o limiar (300 se aparecer fadiga, 750 para mais pressão).

## ABM no Meta

O Meta não tem segmentação nativa por empresa: a jogada é **traga o seu próprio público correspondido**:

- **O problema da taxa de correspondência:** exportações brutas do CRM com e-mails corporativos correspondem a menos de ~5% no Meta. Provedores de enriquecimento (ferramentas de identity graph que ligam identidades profissionais a perfis pessoais, ex.: Primer, Metadata, ZoomInfo) elevam as correspondências para ~40–85%. Fluxo: critérios firmográficos → correspondência por identity graph → upload como Custom Audience → segmente direto ou use como semente de um lookalike de 1%.
- **Tamanhos mínimos:** públicos de lista de contas ~1.000 empresas (5–10 mil é o ideal); fatias de retargeting funcionam a partir de ~100 contas; sementes de lookalike pedem 500+.
- O Advantage+ **conflita com o ABM rigoroso**: ele não fica preso à sua lista. Rode as campanhas de ABM manuais (ou híbridas: manual para a lista, Advantage+ para a camada ampla).
- O papel do Meta no ABM é de **cobertura aérea e multi-threading** baratos (alcançar o comitê de compra além do seu champion), enquanto o LinkedIn faz a precisão: veja a divisão abaixo.

## Campanhas de aceleração (anúncios contra o pipeline em aberto)

Anúncios dirigidos a contas que já estão no seu pipeline, para acelerar negócios em vez de originá-los:

- Segmente o CRM por etapa (avaliação / proposta / negociação), filtre os negócios que valem o investimento, envie como público e atualize semanalmente.
- **Use um objetivo de awareness/alcance, não de conversões**: você está mantendo o fornecedor na memória do comitê de compra, não pedindo a contas no pipeline que "agendem uma demo" que elas já agendaram.
- Criativo: cases, provas, tratadores de objeção, combinados com a etapa. A verba escala com o valor do negócio (negócios abertos maiores justificam US$ 100–200/dia de cobertura aérea; negócios parados recebem uma dose de manutenção).

## Orquestração entre canais

Divisão padrão para ABM B2B: **~60% LinkedIn / ~30% Meta / ~10% outros**. O LinkedIn compra precisão (pessoa certa, empresa certa) a CPMs de US$ 40–70; o Meta compra presença e alcance do comitê a US$ 10–25. Sequencie o LinkedIn primeiro para validar o público e depois estenda ao Meta. O ABM multicanal supera de forma consistente e material o de canal único em engajamento e conversão: os canais se somam, não competem.

## Remarketing entre canais com UTM

O público de alta qualidade mais barato que você consegue montar: fazer retargeting dos clicadores validados de uma plataforma em outra plataforma.

1. Marque todo o tráfego pago com UTMs consistentes (`utm_source=linkedin`, `utm_source=google&utm_medium=cpc`).
2. No Meta, monte um Custom Audience de site com a regra **"URL contém `utm_source=linkedin`"** (ou `utm_source=google`).
3. Faça retargeting desse público no Meta: qualidade de público do nível do LinkedIn a CPMs do nível do Meta (tipicamente um alcance 50–70% mais barato).

Funciona nos dois sentidos (clicadores de busca → remarketing no LinkedIn exige volume de busca significativo: vale a pena acima de cerca de US$ 30 mil/mês de gasto em busca). Exige tráfego suficiente no canal de origem para atingir os tamanhos mínimos de público. Use um token consistente de conta/campanha nas UTMs para que a atribuição sobreviva ao salto.

## Orquestração com vendas

Anúncios de ABM sem follow-up de vendas são gasto em outdoor:

- Leve os sinais de engajamento dos anúncios para o CRM (exportações de engajamento por empresa do LinkedIn, ou conectores que sincronizam o engajamento por conta) e trate um pico de engajamento como gatilho de vendas: **outreach em até ~48 horas** do pico.
- Roteie os novos leads para um canal compartilhado (webhook do Slack) com uma reação de qualidade por campanha (👍/👎): o loop de feedback de qualidade de lead mais barato que existe.
- Faça uma sessão mensal de vendas e marketing sobre a própria lista: quem está engajando, quem está no escuro, quem fechou, e reajuste a lista.
- Espere ~7–10 toques entre canais antes de uma conversa de vendas: é normal em tickets de ABM.

## Medindo o ABM

Julgue o ABM pelo movimento das contas, não pelo CPL:

- **Penetração de contas** (% da lista alcançada): meta de ~40–60%.
- **Custo por conta engajada** (não por clique): ~US$ 100–300 é uma faixa viável.
- **Taxa conta → oportunidade:** ~10–20%.
- **Pipeline influenciado:** mire em 3–5× o investimento; espere melhorias de win rate e de velocidade em contas engajadas vs. não engajadas.
- **Incrementalidade:** deixe ~20% da lista de fora dos anúncios (holdout) e compare a formação de pipeline após 21+ dias: a única resposta honesta para "os anúncios fizeram alguma coisa?"

---

*Linhagem do framework: adaptado (reexpresso e reestruturado) de playbooks de profissionais, em especial o ads-skills de Ivan Falco. Os limiares são pontos de partida relatados por profissionais: recalibre contra as suas próprias contas.*
