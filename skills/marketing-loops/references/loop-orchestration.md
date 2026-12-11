# Orquestração e Implantação de Loops

Os loops não são scripts independentes: eles se combinam em um sistema operacional de marketing. Esta referência cobre como eles se encaixam e a ordem de adoção, para que você nunca monte todos de uma vez.

## A visão do sistema

Os loops se dividem em quatro camadas. Os dados fluem para baixo e os aprendizados voltam para cima.

```
SENSING        analytics-anomaly · tracking-QA · weekly-marketing-review
                  │  (detectar o que mudou; confiar nos números primeiro)
                  ▼
DIAGNOSTIC     observadores por etapa — onboarding drop-off, churn-signal,
               ranking-drop, landing-page regression, ad-fatigue, …
                  │  (descobrir o que fazer a respeito)
                  ▼
ACTION         rascunhos preparados, nudges, outreach, movimentos de orçamento
                  │  (na maioria com checkpoint humano)
                  ▼
LEARNING       experiment-backlog · campaign-postmortem · voice-of-customer
                  │  (registrar o que funcionou)
                  └──────────────► realimenta SENSING e DIAGNOSTIC
```

Tecido conectivo principal:
- **weekly-marketing-review é o roteador.** Ele lê as métricas de topo e despacha cada variação relevante para o loop que é dono dela. É o único loop que enxerga o tabuleiro inteiro.
- **tracking-QA + analytics-anomaly são a fundação.** Todo outro loop lê do analytics. Se o tracking está quebrado, todo loop a jusante age com base em mentiras. Estes vêm primeiro.
- **experiment-backlog é o ralo.** As hipóteses geradas por vários loops (signup-leak, pricing, onboarding, voice-of-customer) convergem aqui e depois passam para `ab-testing`. Não deixe cada loop rodar os próprios testes.
- **voice-of-customer é uma fonte.** A linguagem dos clientes que ele minera alimenta a copy dos loops de ad-fatigue, lifecycle-email, landing-page e pricing.
- **campaign-postmortem fecha o ciclo.** Seus aprendizados viram as hipóteses e os insumos de planejamento do próximo trimestre, e os que se sustentam são propostos para a tabela **Learnings** do documento de contexto de marketing do produto, onde toda skill de redação os lê.

Evite a propriedade duplicada: quando dois loops poderiam agir sobre o mesmo sinal, um é dono da ação e o outro apenas sinaliza. (Por exemplo, uma conta em risco pertence ao churn-signal, não ao expansion/upsell: nunca faça upsell em uma conta que está saindo.)

## Trilha de implantação (adote nesta ordem)

Adicione um loop apenas quando os anteriores estiverem rodando e se pagando. Cada estágio pressupõe que o anterior está sólido.

**Estágio 0: Fundação (confiar nos dados + enxergar o tabuleiro).**
`tracking-QA`, `weekly-marketing-review`.
Você não consegue rodar nenhum loop com responsabilidade sobre dados não confiáveis ou sem um pulso do funil completo. Isso é inegociável e vem primeiro.

**Estágio 1: Tapar os vazamentos (maior ROI, protege a receita existente).**
`failed-payment/dunning`, `churn-signal`, `lifecycle-email-refresh`.
Recuperar clientes que você já tem é mais barato do que adquirir novos. Só o dunning muitas vezes paga o sistema inteiro.

**Estágio 2: Converter o que você já recebe (conserte o balde antes de pôr mais água).**
`onboarding drop-off`, `signup-funnel-leak`, `trial-conversion`.
Mais tráfego em um funil furado é desperdício. Sele a ativação e a conversão em seguida.

**Estágio 3: Crescer o topo (agora escale a aquisição).**
`keyword-gap`, `content-repurposing`, `ad-fatigue`, `social-listening`, `analytics-anomaly`.
Com o balde selado, ligue a geração de demanda e o observador de anomalias como rede de segurança.

**Estágio 4: Otimizar a monetização.**
`pricing-page-experiment`, `paywall-optimization`, `PQL/upgrade-intent`, `expansion/upsell`.
Com o volume saudável, ajuste a receita por usuário, julgada pela qualidade da receita, não só pela conversão.

**Estágio 5: Composição e advocacy.**
`referral-nudge`, `review-and-UGC-harvest`, `review-site-management`, `case-study-sourcing`, `partner-pipeline`, `brand-mention/reputation`, `experiment-backlog`, `campaign-postmortem`.
O flywheel: clientes satisfeitos e mídia conquistada que realimentam a aquisição, além dos loops de aprendizado que fazem tudo se acumular.

Os demais loops do catálogo (content-decay, striking-distance push, AI-answer check, AI-answer accuracy audit, claim-drift, signal-sweep, reply-triage, cold-domain health, sequence-retro, internal-linking, programmatic-SEO quality, content-calendar refill, weekly ads-check, paid-search query-mining, retargeting-hygiene, landing-page regression, community-engagement, competitor-watch, backlink-prospecting, directory-submission, feature-adoption, lead-capture-asset, email-deliverability, voice-of-customer, agent-default check, niche-outlier, format-finding, creator-scouting, launch-reaction) se encaixam no estágio que corresponde à sua função, à medida que cada canal vira prioridade.

## Regras de implantação

- **Um de cada vez.** Prove que um loop se paga (alguém age sobre a saída, ele move a sua métrica) antes de adicionar o próximo.
- **Fundação antes do crescimento.** Loops de aquisição antes de tracking e retenção sólidos = colocar água em um balde furado.
- **Limite o total.** Se você roda mais loops do que consegue revisar a saída, você tem loops de vaidade. Aposente os que ninguém usa.
- **Reaudite a cada trimestre.** Recalibre limites, elimine loops mortos e promova os que consistentemente geram ação.

Para exemplos práticos de vários loops combinados em um operador de canal, veja `seo-operator.md` e `outbound-operator.md`.
