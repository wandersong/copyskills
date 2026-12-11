# Medindo o impacto da busca por IA além do clique de referência

As respostas de IA influenciam compradores que nunca clicam em um link. Eles leem uma recomendação e, alguns dias depois, buscam a sua marca ou digitam a sua URL. Os relatórios de referência perdem a maior parte disso, então "a IA quase não nos manda tráfego" costuma ser uma lacuna de medição, e o impacto está em outros canais.

A Profound cruzou mais de dois milhões de conversas com IA com o comportamento de navegação posterior (Profound, julho de 2026; observacional, só EUA, mediu visitas ao site, não compras). Dois achados moldam a configuração abaixo:

- Só **42%** das visitas posteriores depois de um assistente de IA apresentar uma marca aconteceram em até 24 horas. Uma janela da mesma sessão perde a maior parte do efeito.
- Mais de **97%** dessas visitas não traziam nenhum parâmetro de referência de IA, mesmo depois de o ChatGPT facilitar o clique nos links.

Os dados de jornada da SimilarWeb apontam na mesma direção: cerca de 9% das visitas pós-recomendação chegaram como referências de IA visíveis (veja [citations-vs-recommendations.md](citations-vs-recommendations.md)). A Profound vende acompanhamento de visibilidade em IA, então trate os números dela como pesquisa de fornecedor e não apresente o ganho de nenhum dos dois estudos como previsão para uma marca.

## Quatro camadas

Reporte cada camada separadamente. Visibilidade em alta não prova receita em alta.

| Camada | O que captura | De onde vem |
|---|---|---|
| **Exposição** | Menções, recomendações, destaque, enquadramento, citações | Acompanhamento de prompts (veja [prompt-portfolio.md](prompt-portfolio.md)) |
| **Comportamento imediato** | Sessões de referência de IA, landing pages, sessões engajadas | Analytics, com os referrers de IA agrupados (veja a skill **analytics**) |
| **Comportamento atrasado** | Busca de marca, visitas diretas, visitas de retorno, conversões entre sessões | Consultas de marca no Search Console, analytics, CRM |
| **Resultado de negócio** | Cadastros, leads, pipeline qualificado, compras, receita, retenção | CRM e cobrança |

## Configuração

1. **Nomeie a decisão.** "Devemos continuar financiando conteúdo de AEO?" pede um desenho diferente de "Consertar a nossa página de preços mudou alguma coisa?"
2. **Defina a exposição** por mecanismo, coorte de prompts, mercado, idioma e data, para saber o que mudou e quando.
3. **Conserte a captura de referência.** Agrupe os referrers de IA conhecidos (chatgpt.com, perplexity.ai, gemini.google.com, copilot.microsoft.com, claude.ai e assim por diante) em um único canal. Preserve a landing page, o referrer e os parâmetros de consulta. Espere que ele subconte.
4. **Adicione janelas atrasadas.** Meça a busca de marca e as visitas diretas às páginas expostas em janelas de 1 hora, 24 horas e 7 dias depois de uma mudança de exposição conhecida.
5. **Pergunte às pessoas.** Um campo "Como você ficou sabendo de nós?" com uma opção de IA e uma pergunta de acompanhamento "O que você perguntou?", além de anotações de ligações de vendas com tags, captam jornadas que o analytics não vê.
6. **Cruze com os resultados** no CRM sem contar a mesma conversão duas vezes entre as camadas.

## Desenhos de avaliação

Escolha o desenho mais forte que você puder bancar e diga qual usou.

| Desenho | Use quando | Confiança |
|---|---|---|
| **Grupo de controle (holdout)** | Você pode deixar páginas, produtos ou mercados comparáveis intocados | Mais alta |
| **Comparação pareada** | Existem páginas ou mercados parecidos, mas você não pode randomizar | Média |
| **Série temporal interrompida** | Uma data clara de intervenção e uma linha de base longa e estável | Média |
| **Pré/pós em uma coorte estável** | Nada melhor é possível | Baixa; os fatores de confusão facilmente a engolem |
| **Painel de exposição ou estudo de incrementalidade** | Há orçamento para um painel de fornecedor | Varia com o método do painel |

Liste os fatores de confusão antes de ler os resultados: campanhas, lançamentos, imprensa, sazonalidade, mudanças de preço e atualizações de modelo ou de recuperação.

## Linguagem do relatório

Diga qual destas três coisas você tem: uma **observação** ("a busca de marca subiu 18% depois da mudança"), uma **associação** ("as páginas com mais menções de IA tiveram mais visitas diretas") ou um **resultado causal** ("as páginas do grupo de controle não se moveram; as tratadas sim"). A maior parte do reporte de AEO só sustenta as duas primeiras. Diga isso.

Respeite as regras de privacidade nos dados de painel e autorrelatados: agregue grupos pequenos e siga as suas políticas de consentimento e retenção.

---

*Linhagem do framework: o modelo de quatro camadas, as janelas de atribuição e os desenhos de avaliação são adaptados (reexpressos e reestruturados) da skill ai-search-attribution-planner da Profound, licenciada sob MIT, e do estudo "AI mention effect" dela (julho de 2026), com crédito.*
