# Template do Playbook

A principal entrega do teardown, `teardowns/<target>/playbook.md`. O modo Quick usa as mesmas seções, enxutas: cinco plays, apenas os achados principais, sem seção de conteúdo.

---

```markdown
# [Alvo]: Como Cresceu, [Mês Ano] a [Mês Ano]

Para [empresa do usuário], [data]. Construído a partir de evidências públicas; sem afiliação com [Alvo].
Rótulos: Observado (evidência com link), Inferido (deduzido da evidência), Não encontrado.

## Em Resumo

- **Curva:** [~X → ~Y visitas mensais, fornecedor, data da coleta]. Inflexão: [mês(es)].
- **Coincidiu com o crescimento:** [os 1 a 3 principais clusters, uma linha cada, com o lift]
- **Maior gap para você:** [uma linha]
- **Comece esta semana:** [play nº 1 em uma linha]

## Scorecard

| Métrica | Valor | Fonte e data |
|---|---|---|
| Visitas mensais (mesmo fornecedor da curva) | | |
| Parcela da marca no tráfego de busca | | |
| Parcela da principal família de páginas no tráfego não marca | | |
| Citações em IA ou share of voice | | |
| Domínios de referência (e a variação, se a ferramenta tiver) | | |
| Custo de dados até agora | | |

Escreva `indisponível` quando a ferramenta não estava conectada. Não invente o número.

## A Curva e os Movimentos

[Gráfico ou tabela mês a mês da curva com cada movimento fixado no seu mês]

| Data | Canal | Movimento | Alcance | Lift (visitas / marca) | Rótulo |
|---|---|---|---|---|---|

## O Funil

| Etapa | O que [Alvo] faz | Rótulo + link |
|---|---|---|
| Aquisição | [famílias de busca, respostas de IA, redes pagas, social, PR] | |
| Ativação | [método de cadastro, primeira ação, tempo até o primeiro resultado] | |
| Receita | [planos, regra do trial, mudanças de preço e datas] | |
| Indicação | [selos, resultados compartilhados, convites, programa de afiliados] | |
| Sinais de retenção | [ferramentas de ciclo de vida, cadência do changelog] | |
| Contratação | [canais sendo escalados] | |

## Famílias de Páginas

| Família | Como as páginas são feitas | Parcela | URL principal | Antes ou depois da inflexão |
|---|---|---|---|---|
| [ex.: /templates/*] | [escritas uma a uma, ou um template preenchido a partir de um dataset] | [parcela do tráfego não marca ou das palavras-chave ranqueadas] | | [antes ou depois da inflexão] |

Abra a página principal das três famílias que mais carregam tráfego não marca e diga como cada uma é construída. Se nenhuma ferramenta de SEO estiver conectada, liste as famílias do `site` e marque as parcelas como indisponíveis.

## Links Mais Fortes

| Tipo de página | O que é | Domínios de referência | URLs de exemplo |
|---|---|---|---|
| [ferramenta, relatório, família de templates ou uma única página citada] | | [quantos dos domínios de referência mais fortes apontam para ela] | |

Liste apenas os tipos que não são a home e continuam atraindo links fortes. Se nenhuma fonte de backlinks estiver conectada, marque esta seção como indisponível e não invente contagens.

## Por Dentro do Produto

| Passo | O que vimos | Screenshot |
|---|---|---|
| Cadastro | | `inside/screens/01-...png` |
| Primeiro resultado | [minutos, passos] | |
| E-mails | [n e-mails em 30 dias; o padrão dia a dia] | `inside/emails.csv` |
| Paywall de upgrade | | |
| Fluxo de cancelamento | [ofertas de retenção] | |
| Vendas | [ferramenta de agendamento, tempo de resposta, cadência de follow-up] | |
| Sonda no chat | [a resposta deles a "em que vocês são diferentes de nós?", literal] | |

## O que o Time Diz

| Dito em | Quem | Afirmação (relatada) | Sobre quando | Bate com os dados? | Link |
|---|---|---|---|---|---|

## Sinais Ocultos

- **Infraestrutura:** [ferramentas de e-mail, verificações, novos subdomínios com datas]
- **Mudanças de posicionamento:** [mudanças de headline por mês]
- **Lançamento de páginas:** [crescimento do sitemap e datas da primeira aparição das famílias]
- **Promoção paga:** [patrocínios, afiliados, cupons, eventos]
- **Contadores:** [picos de reviews, listagens em marketplaces, tamanho da comunidade]

## Conteúdo

### [Canal]
- **Amostra:** [n posts, intervalo de datas]
- **O que os vencedores têm em comum:** [traços contados, terço superior vs. terço inferior]
- **Estilo da casa:** [cores com hex, tipografia, templates]
- **Fórmulas:** [templates de preencher com um exemplo real de cada]
- **Contact sheet:** [link]

## Seu Gap

| Etapa do funil | [Alvo] | Você | Gap |
|---|---|---|---|

[Anote se a comparação é estimativa vs. estimativa ou usa os seus próprios dados.]

## O que Não se Transfere

- **Busca pela marca:** [parcela do tráfego ou das principais palavras-chave, fonte, data]. Não é um play.
- **Links acumulados ou idade:** [domínios de referência e qualquer idade ou tendência que a ferramenta forneça]. Não é um play.
- **Outras vantagens que você não tem:** [audiência, financiamento, fama do fundador, distribuição exclusiva].

Esses itens ficam fora da lista de plays. Plays específicos que ainda assim falham por outros motivos vão em Plays a Descartar.

## Plays

### 1. [Nome do play]
- **Evidência:** [Observado/Inferido, links; antes ou depois da inflexão; lift]
- **Seu gap:** [da tabela de gaps]
- **Execute com:** [skill] · **Mantenha rodando com:** [loop, ou "único"]
- **Esforço:** [um dia / uma semana / um trimestre] · **Primeiro resultado:** [prazo] · **Acompanhe:** [métrica] · **Custo para testar:** [R$/US$]
- **Prompt:**
  > Use a skill [skill]. [Evidência em uma frase.] [A versão do usuário, concreta.] [Fórmula ou estilo da casa, para plays de conteúdo.] [Métrica e quando conferi-la.]

## Plays a Descartar

- **[Play]:** [por quê: evidência fraca, ou dependia de algo que você não tem]

## Início em 14 Dias

| Dia | Faça | Skill |
|---|---|---|
| 1 | | |
| 14 | Confira [métrica] | |

## Notas de Método

- **Fontes e datas de coleta:**
- **Bloqueado ou indisponível:**
- **Imagens não lidas:**
- **Contas criadas e demos agendadas:** [com datas, sob qual nome]
- **Afirmações inferidas:**
- **Custo de dados:** [total e por etapa]
```

---

## Template do Relatório Watch

`teardowns/<target>/watch-<YYYY-MM>.md`:

```markdown
# [Alvo]: Novos Movimentos, [Mês Ano]

Comparado com o log de [data anterior].

| Data | Canal | Movimento | Rótulo + link | Muda um play? | Passar para |
|---|---|---|---|---|---|

[Ou: "Nenhum movimento novo neste mês."]
```

## Plays Fracos vs. Fortes

| Fraco | Forte |
|---|---|
| "Poste mais no LinkedIn" | "Use a skill social: poste seu número semanal de cadastros toda segunda-feira como um card de um número só, o formato por trás de 6 dos 8 melhores posts de [Alvo] no LinkedIn" |
| "Faça SEO" | "Use a skill programmatic-seo: construa páginas `/templates/[use-case]`, a família por trás de ~41% do tráfego não marca de [Alvo]" |
| "Faça viralizar" | "Use a skill referrals: adicione um link removível 'Feito com [Produto]' nos resultados do plano gratuito, apontando para uma página de cadastro que abre o mesmo template" |
