# Sistema de decisão do Meta (B2B)

Um motor quantificado de pausar/manter/escalar para anúncios do Meta. Todo limiar deriva de um único número-âncora, então as decisões viram aritmética em vez de achismo. Combina com o playbook estratégico do Meta no SKILL.md (criativo como segmentação, volume de criativos): este arquivo é a camada *operacional*.

## Conteúdo

- TCPL: a variável-âncora
- O teto de quantidade de anúncios
- Estrutura de duas campanhas (Escala / Teste)
- Teste de destinos (CBO por persona, um conjunto de anúncios por destino)
- Etapa 1: checagem de entrega (dia 7)
- Etapa 2: avaliação de qualidade (semanal)
- Critérios de graduação
- Detecção de fadiga
- Regras de troca
- Conta de produção criativa
- Protocolo de escala
- Cadência semanal
- Formulários de lead e amnésia social
- Transição para Advantage+
- Anúncios de parceria (a alavanca de alcance novo)
- Alcance contínuo como sinal de saúde
- Benchmarks e sazonalidade

## TCPL: a variável-âncora

TCPL = **Target Cost Per Qualified Lead** (custo-alvo por lead qualificado: qualificado = atinge o seu padrão de ICP, não só preencheu um formulário). Defina de uma de três maneiras:

1. **A partir da conta do negócio (melhor):** TCPL = custo-alvo por demo × taxa de lead qualificado → demo. (US$ 2.000/demo × 0,28 = US$ 560.)
2. **A partir do histórico:** TCPL = CPL (qualificado) dos últimos 30 dias × 0,80: uma melhoria de 20% é alcançável só com faxina operacional (cortar anúncios sem leads qualificados, graduar vencedores). Quando tiver os dois, use o mais apertado.
3. **Conta nova:** CAC-alvo × taxa de lead qualificado → cliente, ou um valor provisório da sua faixa de ACV; substitua pelo método 2 após 30 dias.

Toda regra abaixo é expressa em múltiplos do TCPL. Revise o TCPL todo mês.

## O teto de quantidade de anúncios

Mais anúncios ativos do que a sua verba consegue alimentar = todo anúncio passa fome e nada recebe uma leitura justa.

**Teto = (verba diária × 14) / (2 × TCPL)**: ou seja, em uma janela de avaliação de 14 dias, cada anúncio precisa de pelo menos 2× o TCPL de gasto para ser julgado.

US$ 1.000/dia com TCPL de US$ 500 → teto de 14 anúncios; rode **6–10** (vencedores + 2–3 vagas de teste). No teto, lançar um novo teste exige cortar algo antes.

## Estrutura de duas campanhas (Escala / Teste)

Rode duas campanhas CBO sobre o **mesmo público**:

- **Campanha de escala (~80% da verba)**: só anúncios graduados e comprovados.
- **Campanha de teste (~20%)**: novos conceitos e iterações, com verba própria protegida.

Por quê: dentro de um único CBO, anúncios comprovados sempre deixam os novos à míngua: os testes nunca recebem gasto suficiente para serem julgados. Por que não ABO para testes: a distribuição igual forçada continua gastando em anúncios que o Meta já despriorizou. A separação é *proteção de verba*, não segmentação de público.

**Validação primeiro em imagem:** lance os novos conceitos como estáticos primeiro; só produza a versão em vídeo/carrossel/UGC depois que a imagem passar nas checagens abaixo. Exceção: conceitos que são inerentemente vídeo (depoimento, demo, UGC).

## Teste de destinos (CBO por persona, um conjunto de anúncios por destino)

Uma estrutura complementar para quando **a página de destino, e não o criativo, é a maior incógnita**: um CBO por persona; dentro dele, um conjunto de anúncios por tipo de destino (PDP, listicle/advertorial, quiz, página de demo), com os **mesmos criativos em todos os conjuntos de anúncios**. Manter o criativo constante deixa a leitura limpa: qualquer divergência de CPM ou de performance entre os conjuntos de anúncios é o destino.

Por que funciona: o destino é um eixo de teste do mesmo nível do criativo: um funil perdedor pode esconder um criativo vencedor, e personas diferentes convertem por formatos de funil diferentes. O CBO aloca verba entre destinos do jeito que aloca entre anúncios, e profissionais que rodam isso relatam grandes diferenças de CPM/performance entre destinos, além de ganhos relevantes de alcance novo (~30%) com a variedade adicionada.

Encaixe com a estrutura de duas campanhas: trate um teste de destino como um teste de conceito: rode-o na campanha de Teste com verba protegida, julgue cada conjunto de anúncios contra o TCPL nos gates de gasto de sempre e então gradue o par criativo vencedor × destino. *Padrão relatado por profissionais (Alexander Pauwelyn, 2026), não uma mecânica documentada pela plataforma: valide contra os dados da sua própria conta.*

## Etapa 1: checagem de entrega (dia 7)

A alocação de gasto do CBO é, por si só, um sinal: o Meta pré-seleciona os seus anúncios. No dia 7, para cada anúncio em teste:

- **Teste da parcela justa:** gasto mínimo esperado = (verba diária da campanha ÷ anúncios ativos) × 7 × 0,5. Abaixo disso → **corte** (o Meta o despriorizou ativamente). Gasto zero → corte imediato.
- **Contínuo:** se um anúncio gastou ≥ 1× o TCPL no total E teve média abaixo de ~US$ 10/dia nos últimos 7 dias → corte. (O gate de gasto total impede que você corte anúncios que o CBO simplesmente ainda não explorou.)

Ao iterar um anúncio cortado por entrega, mude **apenas o gancho/visual/formato**: o público nunca avançou o bastante para a copy ou o CTA importarem.

## Etapa 2: avaliação de qualidade (semanal, dados contínuos de 14 dias)

Rode em ordem; pare na primeira ação acionada:

1. **Gate de dados:** gasto < 3× o TCPL → **espere** (sinal insuficiente). Com custo por lead qualificado real = meta, 3× o TCPL de gasto deve produzir ~3 leads qualificados; zero leads qualificados com esse gasto tem ~5% de probabilidade: então julgar em 3× dá ~95% de confiança sem desperdiçar verba (2× tem 13% de taxa de falso negativo; 5× paga demais por certeza).
2. **Zero leads no pixel** com ≥3× o TCPL → **troque e abandone o conceito** (não itere um conceito morto).
3. **Checagem de qualidade** (a camada que o Meta não enxerga, exige o seu CRM):
   - Leads no pixel mas zero qualificados → troque; mantenha o formato, mude o ângulo.
   - Taxa de qualificados <40% → troque; o anúncio atrai as pessoas erradas. Acrescente linguagem de filtro de ICP. (Com 40% de taxa de qualificados, o custo real por lead qualificado é 2,5× o CPL do pixel que você vê no Ads Manager: dois anúncios idênticos na plataforma podem diferir 60%+ no custo real.)
   - 40–60% → monitore mais uma semana. ≥60% → siga em frente.
4. **Checagem de custo:** custo por lead qualificado ≤ TCPL → candidato a vencedor. 1–1,5× o TCPL → monitore (variância normal). >1,5× o TCPL → troque (desempenho abaixo estrutural, não ruído).

## Critérios de graduação (Teste → Escala)

Gradue apenas quando **todos** forem verdadeiros: ≥5 leads qualificados · taxa de qualificados ≥60% · custo por lead qualificado ≤ TCPL · rodando há ≥14 dias · ≥1 lead qualificado nos últimos 7 dias.

## Detecção de fadiga

Faixas de frequência por tipo de campanha (seguro / alerta / crítico):

| Tipo de campanha | Seguro | Alerta | Crítico |
|---|---|---|---|
| Prospecção fria | 1,0–2,5 | 2,5–4,0 | >4,0 |
| Retargeting | 2,0–4,0 | 4,0–6,0 | >6,0 |
| ABM (públicos pequenos) | 2,0–5,0 | 5,0–8,0 | >8,0 |

Outros sinais, em ordem de urgência: CTR caindo 20%+ em relação à linha de base em 7 dias; CPM subindo 30%+ em 2 semanas (indicador antecedente: mexe antes do CTR); rankings de relevância do anúncio "abaixo da média"; CPA subindo com a segmentação estável.

Para os **anúncios da campanha de escala**, aplique um padrão deliberadamente mais rígido que as faixas gerais: esses anúncios carregam ~80% do gasto, então a fadiga ali custa mais: alerta com frequência de 3,0–3,5 ou custo +20% → comece 2 iterações agora (levam ~14 dias para ficar prontas); troque com >3,5, custo +40% ou >1,5× o TCPL por 2 semanas.

**Expectativas de vida útil (B2B):** estáticos 14–28 dias; vídeo curto e carrosséis 21–35; UGC/depoimento 28–42. Públicos B2B pequenos acumulam frequência rápido: planeje a renovação a cada 14–21 dias.

**Aposente (não itere)** quando o CTR cair 30%+ em relação ao pico ou a frequência cruzar a faixa crítica do tipo de campanha acima: o conceito está esgotado, não a execução.

**Rotação sem reiniciar o aprendizado:** nunca edite o criativo dentro de um anúncio que está performando: isso reinicia a fase de aprendizado. Lance novos anúncios ao lado dos existentes ou crie um novo conjunto de anúncios com a mesma segmentação. Pausar não reinicia; editar, sim.

## Regras de troca

**Nunca pause sem uma substituição.** Mantenha 2–3 iterações preparadas; substituição no ar em até 7 dias, imediata em caso de fadiga crítica. Se o pipeline estiver vazio, redirecione a verba para anúncios comprovados em vez de deixar um zumbi rodando. O que mudar depende de por que ele morreu: corte por entrega → gancho/visual; corte por qualidade → ângulo e linguagem de ICP; corte por custo → oferta e público; fadiga → execução nova do mesmo conceito comprovado.

## Conta de produção criativa

- **Vazão de testes** ≈ (verba mensal × 0,20) ÷ (3 × TCPL), por mês. Cortes por entrega liberam verba cedo, então a vazão real fica em ~1,5–2× a taxa-base.
- **Taxas de vitória:** iterações sobre vencedores ~25%; conceitos totalmente novos ~10%; blended ~1 em 6. Para ter N vencedores, planeje ~6× N testes.
- **Estoque mínimo de anúncios comprovados** ≈ verba mensal ÷ US$ 5.000: cada anúncio B2B comprovado absorve cerca de US$ 5 mil/mês antes de fadigar. **Você não consegue escalar a verba à frente da oferta de criativos**; se os anúncios comprovados forem menos que o mínimo, conserte o déficit criativo antes de subir a verba.
- **Prioridade de iteração** ao renovar um vencedor (por impacto): 1. gancho (muda quem para) → 2. tratamento visual → 3. formato → 4. texto do corpo/CTA.

## Protocolo de escala

Escale apenas quando todos: a quantidade de anúncios comprovados atinge o mínimo do próximo nível de verba; frequência da conta <3,0; custo por lead qualificado ≤ TCPL por 2+ semanas consecutivas; 3+ substituições preparadas.

- **Ritmo:** +20% a cada 5 dias. Nunca +30% ou mais em um único movimento: isso reinicia o aprendizado.
- **Gatilho de rollback:** custo por lead qualificado >1,5× o TCPL após um passo de escala → corte a verba em 20–30% imediatamente, estabilize por 2 semanas, retome em +10% por semana.
- **Bater na parede** (frequência média da conta inteira >3,5: um guardrail de *escala* no nível da conta, distinto das faixas de fadiga por anúncio acima): expanda lookalikes de 1% → 2–3%, adicione novos públicos-semente, teste amplo, ative públicos de UTM entre canais (veja o [playbook de ABM](abm-playbook.md)), reabra o remarketing.

## Cadência semanal

- **Segunda: dia de decisão:** puxe os dados contínuos de 14 dias; rode a Etapa 2 em cada anúncio em teste; rode a checagem de fadiga em cada anúncio de escala.
- **Quarta: dia de lançamento:** lance novos testes nas vagas liberadas; rode a Etapa 1 nos anúncios que chegaram ao dia 7.
- **Sexta: dia de escala:** aplique passos de escala ou rollbacks.
- **Mensal:** auditoria da biblioteca de criativos + revisão do TCPL.

## Formulários de lead e amnésia social

O problema nº 1 de qualidade de lead B2B no Meta: formulários sem atrito e preenchidos automaticamente produzem leads que não se lembram de ter convertido ("amnésia social"). **Atrito intencional = consciência = qualidade:**

- Use o tipo de formulário **Higher Intent** (acrescenta uma etapa de revisão), não More Volume.
- **Exija e-mail corporativo**: ele não preenche sozinho a partir do perfil do Facebook, forçando um ato consciente. É a maior alavanca de qualidade isolada.
- Acrescente 1–3 perguntas de qualificação de múltipla escolha (4+ dispara o abandono), ordenadas da mais fácil para a mais difícil.
- A mensagem de confirmação define as expectativas do que acontece a seguir (combate a amnésia na etapa de follow-up).

Formulário de lead vs. landing page: LP convertendo ≥5% → use a LP; LP abaixo de ~2% → formulário de lead; ofertas de demo/trial → LP; conteúdo/webinar → formulário.

## Transição para Advantage+

O manual é onde você aprende; o Advantage+ é onde você ganha. Faça a transição de uma campanha para o Advantage+ só depois de: uma oferta comprovada, um público validado e **~50 conversões/semana** no evento de otimização (o patamar de saída da fase de aprendizado: verba necessária ≈ CPA-alvo × 50 ÷ 7 por dia). Se você não consegue chegar a 50/semana no evento-alvo, otimize um evento de maior volume mais acima no funil e faça retargeting de quem converteu. O Advantage+ conflita com o ABM rigoroso (não dá para travá-lo em uma lista): veja o [playbook de ABM](abm-playbook.md). Acompanhe o Campaign Score de forma direcional (70+ saudável, <50 = brigando com o algoritmo), mas nunca troque qualidade de lead por nota.

## Anúncios de parceria (a alavanca de alcance novo)

Tudo acima otimiza a *conversão dentro de um público que o Meta já alcança para você*. Anúncios de parceria são a forma de alcançar um público **novo**. O Andromeda segmenta por **persona**, não por listas de interesses, e a própria base de seguidores de um creator *é* uma persona pré-montada. Rodar um anúncio como parceria (conteúdo de marca a partir do perfil do creator) herda esse público-semente, então o algoritmo expande a partir de pessoas que já confiam no creator que dá a cara. É a alavanca de maior impacto no Meta hoje; uma conta séria sem anúncios de parceria está levando uma faca de manteiga para um tiroteio.

**Onde se encaixa no sistema de decisão:** anúncios de parceria são um movimento de *escala*, não um truque de teste. Quando a conta bate na parede (frequência >3,5, alcance contínuo se achatando: veja abaixo), o passo "adicione novos públicos-semente" do [protocolo de escala](#protocolo-de-escala) é em grande parte *isto*. Julgue-os contra o TCPL como qualquer outro anúncio, mas espere um modo de falha diferente: um anúncio de parceria fraco costuma ser o *creator* errado, não o gancho errado.

**Playbook de anúncios de parceria:**

1. **Faça um pré-teste antes de promover.** Não pague para impulsionar o post de um creator por fé. Deixe o conteúdo dele rodar no orgânico (ou em um teste barato de tráfego/engajamento) primeiro; promova apenas as peças que já ganham salvamentos, compartilhamentos e retenção. O gasto pago amplifica o que funciona: não resgata um creator morno.
2. **Escolha por sobreposição de persona, não por número de seguidores.** O público-semente só ajuda se os seguidores do creator *forem* o seu ICP. Um creator de 15 mil seguidores cujo público é exatamente o seu comprador vale mais que um generalista de 500 mil. Examine o público, não a métrica de vaidade.
3. **Noções básicas da estrutura do acordo:** consiga **whitelisting / acesso de parceiro de conteúdo de marca** (rodar anúncios *a partir do perfil do creator*, não só reposts: é o que libera o público-semente) com **direitos de uso** por uma janela definida (tipicamente 3–6 meses, renovável) mais **direitos de gasto/amplificação paga**. Pague um valor fixo pelo conteúdo; acrescente preço por entregável para cortes extras. Evite divisão pura de receita com creators frios: você ainda não consegue atribuir com limpeza.
4. **Tática complementar: encomende estáticos low-fi por creator.** Ao contratar um creator para o vídeo de parceria, *encomende também* alguns estáticos rápidos e low-fi (estilo screenshot, "como ele postaria nos próprios stories"). Cada creator vira então um **mini-funil**: o vídeo de parceria fura o alcance novo e frio, e os estáticos low-fi sustentam a conversão do meio de funil sob o mesmo rosto de confiança. Barato de acrescentar, e multiplica o retorno da relação com o creator.

A orientação em nível de formato sobre *quais* formatos guiados por creators rodar (conteúdo de fundador, yapper, autoridade, investigação amadora, estáticos low-fi de creators etc.) vive na taxonomia de formatos do ad-creative: [meta-creative-formats.md](../../ad-creative/references/meta-creative-formats.md).

## Alcance contínuo como sinal de saúde

O **alcance mês a mês** contínuo (pessoas únicas alcançadas, MoM) é o medidor de público novo da conta: aquilo que as métricas de conversão não conseguem dizer. CPL e ROAS podem parecer bons enquanto você recicla em silêncio o mesmo grupo cada vez menor; o sinal é o alcance achatando ou caindo mês a mês mesmo com o gasto constante.

- **Acompanhe-o mensalmente** junto com a revisão do TCPL. Um alcance contínuo em queda é um indicador *antecedente* da parede da frequência (mexe antes de a frequência cruzar 3,5 e antes de os CPMs dispararem).
- **Gatilho:** alcance contínuo caindo MoM → **implante anúncios de parceria** para restaurar o alcance novo (novos públicos-semente), antes que as faixas de fadiga forcem a sua mão. Trate como a mesma classe de guardrail do teto de frequência no [protocolo de escala](#protocolo-de-escala): um sinal de escala no nível da conta, não uma leitura de fadiga por anúncio.

## Benchmarks e sazonalidade

Faixas do Meta para SaaS B2B (relatadas por profissionais; recalibre nos seus primeiros 30 dias): CTR 1,0–1,5% (alerta vermelho <0,8%); CPM US$ 10–20 (alerta vermelho >US$ 25); CPL (formulário) US$ 20–50 (alerta vermelho >US$ 75); CVR da landing page 8–12%. Sazonalidade: os CPMs do 1º trimestre são os menores do ano (escale com agressividade); o 4º trimestre roda +60–80% (considere reduzir a verba B2B e guardar orçamento para janeiro).

---

*Linhagem do framework: este sistema de decisão é adaptado (reexpresso, reconciliado e reestruturado) de sistemas operacionais de profissionais, em especial o ads-skills de Ivan Falco. Todos os limiares são pontos de partida: recalibre contra a sua própria conta.*
