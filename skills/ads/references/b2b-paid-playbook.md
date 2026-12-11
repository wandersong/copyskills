# Playbook de mídia paga B2B

Regras operacionais entre plataformas para aquisição paga B2B, onde os ciclos de venda duram de 2 a 24 meses, as conversões dentro da plataforma enganam e a *qualidade* do lead importa mais que o custo do lead. Use junto com os playbooks de cada plataforma ([Meta decision system](meta-decision-system.md), [LinkedIn](linkedin-b2b-playbook.md), [Google Search](google-search-playbook.md), [ABM](abm-playbook.md)).

## Conteúdo

- O ciclo de vida da demanda (5 etapas, além do funil)
- Verba por etapa
- Sinais antecedentes vs. atrasados
- Economia unitária: CPL e CPC de breakeven
- Regras de corte
- A armadilha de otimizar para qualidade (e o loop de conversão offline)
- Pontuação de qualidade do lead (Urgência / Orçamento / Fit)
- O quadrante de escala
- Checagem de maturidade de mensuração
- Seleção de canais

## O ciclo de vida da demanda (5 etapas, além do funil)

TOFU/MOFU/BOFU para na conversão. A receita B2B não: negócios perdidos, pipeline em aberto e clientes existentes são todos endereçáveis com anúncios. Planeje em cinco etapas:

| Etapa | Resultado | Consciência do comprador | Ofertas típicas | KPIs |
|-------|---------|-----------------|----------------|------|
| **Create** | Construir afinidade e confiança | Inconsciente / Ciente do problema | Conteúdo educativo, ponto de vista (POV) | Custo por consumo, custo/opp blended |
| **Capture** | Converter compradores em momento de compra | Ciente da solução / do produto | Demos, trials | Pipe-to-spend, custo/opp direto |
| **Accelerate** (vendas assistidas) / **Activate** (product-led) | Fechar negócios abertos mais rápido / converter usuários gratuitos | Ciente do produto / da oferta | Cases, webinars, eventos | Velocidade do pipeline, cadastros pagos |
| **Revive** | Reiniciar negócios perdidos | Ciente da oferta | Demos com incentivo, trials guiados | SQOs criados, custo/SQO |
| **Expand** | Crescer as contas existentes | O mais consciente | Programas de indicação, conteúdo de novas funcionalidades | Receita de expansão, SQOs influenciados |

**Construa de baixo para cima para o ROI mais rápido**: Expand → Revive → Accelerate/Activate → Capture → Create. As etapas de baixo são baratas, de público pequeno e retornam rápido; Create é o maior e mais lento investimento. A maioria dos times constrói de cima para baixo e queima meses esperando o ROI.

## Verba por etapa

| Etapa | Tamanho da verba | Tempo até o ROI | Dificuldade |
|-------|------------|-------------|------------|
| Create | Alta | 90+ dias | Alta (exige bom conteúdo + POV) |
| Capture | Moderada | <45 dias | Alta (cara, competitiva) |
| Accelerate/Activate | Baixa | Acompanha o ciclo de vendas | Baixa |
| Revive | Baixa | <45 dias | Baixa |
| Expand | Baixa | <60 dias | Média (públicos pequenos) |

Pese pelo motion: product-led inclina a verba para Create + Capture; vendas assistidas com TAM pequeno inclinam para Create + Accelerate. A etapa com mais *pipeline* não é automaticamente a que merece mais *verba*: financie onde a fatia de pipeline supera a fatia de verba e o público está pouco penetrado.

## Sinais antecedentes vs. atrasados

Você não consegue otimizar em closed-won quando os negócios fecham em 6 meses. Separe as métricas de cada etapa:

- **Antecedentes** (mexem em <1 mês: otimize nelas): CTR, engajamento, CPL, custo por lead qualificado, contas alcançadas
- **Atrasados** (mexem em >1 mês: a verdade, revisada mensal/trimestralmente): pipe-to-spend, receita influenciada, tempo até fechar, receita de expansão

A métrica antecedente precisa demonstrar correlação com a atrasada: uma métrica proxy que vale otimizar é mensurável, movível, não é uma média e é difícil de manipular. Se o CPL cai e o pipeline não se mexe, o proxy quebrou; conserte o proxy, não os anúncios.

## Economia unitária: CPL e CPC de breakeven

Derive as metas da conta do negócio, não de benchmarks da plataforma:

- **CPL de breakeven** = ticket médio × taxa de lead-para-fechamento. (US$ 3.000 de ACV × 10% de fechamento = CPL de US$ 300.)
- **CPC de breakeven** = CPL-alvo × taxa de conversão da landing page. (CPL de US$ 300 × 5% de conversão da LP = CPC de US$ 15.)

Defina a meta real abaixo do breakeven pela margem que você exige. Toda regra de corte e toda decisão de escala partem desse número.

## Regras de corte

Duas regras rígidas que tiram a emoção das decisões de pausa:

- **Regra do não performer** (anúncios novos, a qualquer momento): pause quando um anúncio tiver gasto **2–3× o CPL-alvo com zero conversões**. CPL-alvo de US$ 300 → corte com US$ 600–900 gastos e nenhuma conversão.
- **Regra de manutenção** (anúncios com mais de ~7–14 dias): pause quando o CPL de um anúncio estiver **1,5–2× acima da meta**. Meta de US$ 300 → corte com CPL de US$ 450–600.

Essas regras não são estatisticamente rigorosas: são repetíveis, baratas de aplicar e melhores que decidir pelo humor. Nunca pause um produtor sem uma substituição preparada (veja as regras de troca no [Meta decision system](meta-decision-system.md)).

## A armadilha de otimizar para qualidade (e o loop de conversão offline)

O smart bidding otimiza para o que você chamar de "conversão". Alimente-o com preenchimentos brutos de formulário e ele vai comprar para você preenchimentos baratos e sem valor: o CPL melhora enquanto o pipeline morre. A correção, em ordem:

1. **Feche o loop de conversão offline.** Devolva às plataformas de anúncios as mudanças de etapa do CRM (MQL → SQL → oportunidade → closed-won): GCLID + importação offline no Google, eventos de ciclo de vida via CAPI no Meta, conversion API no LinkedIn. É o movimento de maior impacto em uma conta de anúncios B2B: o algoritmo passa a comprar pipeline em vez de preenchimentos de formulário.
2. **Dê valores diferentes às conversões.** Um pedido de demo não é um download de ebook.
3. **Enquanto os dados offline não fluem, mantenha uma pessoa lendo a qualidade dos leads toda semana**: cargos e empresas, não só o CPL.

Concilie as conversões reportadas pelas plataformas com o CRM todo mês. Quando discordarem, **o CRM vence**.

## Pontuação de qualidade do lead (Urgência / Orçamento / Fit)

A plataforma não enxerga a qualidade do lead: pontue você mesmo e ranqueie os anúncios por ela:

- **Urgência** (0–3): 0 só olhando → 3 necessidade urgente com prazo
- **Orçamento** (0–3): 0 nenhum/sem autoridade → 3 aprovado e pronto
- **Fit** (0–3): 0 fora do ICP → 3 ICP perfeito

Quem faz as calls de vendas pontua cada lead (máx. 9) e registra contra o anúncio de origem. Depois de ~20 calls pontuadas, **ranqueie os anúncios pela nota média de qualidade, não pelo CPL ou CTR**: o anúncio com melhor CPL costuma ser justamente o que produz leads de 3/9. Escale os anúncios de nota alta; corte as variações cuja média cair abaixo de ~5.

## O quadrante de escala

Direcione as táticas de escala pela sua restrição real:

| | Pouco esforço | Muito esforço |
|---|---|---|
| **Verba alta** | **Públicos**: públicos maiores, mais segmentos, mais frequência | **Geografia**: novos países/regiões (trabalho de localização) |
| **Verba baixa** | **Anúncios**: novos criativos, ângulos, formatos | **Objetivos e lances**: mude o objetivo ou a estratégia de lances para comprar mais barato |

- Tem verba, mas não tem tempo → trabalhe a linha de cima (públicos, depois geografia).
- Precisa de escala, mas está limitado na verba → trabalhe a linha de baixo (criativo melhor e lances mais baratos liberam dinheiro).

## Checagem de maturidade de mensuração

Antes de escalar a verba, dê-se uma nota de 1 a 3 em cada item: painel de pipeline blended; painel por canal; rastreamento de conversão (1 = nenhum, 2 = só pixel, 3 = conversões offline fluindo); web analytics; um processo de atribuição documentado e acordado. Abaixo de ~6/15, conserte a visibilidade antes de acrescentar verba: você está voando às cegas e toda otimização é um palpite. Conserte primeiro a menor nota.

## Seleção de canais

Cinco famílias de canais: social pago, busca paga, **listagens pagas em sites de avaliação** (G2, Capterra, Software Advice, muitas vezes ignoradas, de alta intenção), programática (display, áudio, CTV, native) e patrocínios (newsletters, podcasts, eventos, creators). Avalie em quatro eixos: você consegue de fato segmentar o seu ICP; custo de mídia (CPC/CPM); alcance na sua segmentação; política da plataforma para o seu setor.

Antes de se comprometer com um novo canal, **rode uma campanha de teste de ~US$ 100** para aprender o CPC/CPM real da sua segmentação: as estimativas das plataformas e os benchmarks publicados erram de forma consistente para ICPs específicos.

---

*Linhagem do framework: várias regras operacionais deste arquivo foram adaptadas (reexpressas, reestruturadas e estendidas) de playbooks de profissionais, em especial o ads-skills de Ivan Falco. Benchmarks e limiares são pontos de partida relatados por profissionais: sempre recalibre contra os primeiros 30 dias da sua própria conta.*
