# Descobrir o que Moveu a Curva

A etapa 7 por completo. Não precisa de dados novos, apenas dos dois arquivos da espinha dorsal, e roda por `scripts/teardown.mjs moves`. Mostra quais movimentos coincidiram com a aceleração do crescimento. Não consegue mostrar quais movimentos a causaram.

## Conteúdo
- Entradas
- O que o script calcula
- Lendo a saída
- Fatores de confusão a citar

---

## Entradas

**`moves.csv`**, uma linha por movimento datado:

| Coluna | Valores |
|---|---|
| `date` | `YYYY-MM-DD` (use o dia 1º do mês se só o mês for conhecido) |
| `channel` | search, ai, paid, x, youtube, tiktok, instagram, linkedin, reddit, creators, sponsorship, pr, events, product-loop, referral, pricing, lifecycle, sales, infrastructure, hiring, launch |
| `kind` | launch, raise, founder-post, creator-video, ad-start, sponsorship, loop-first-seen, page-family, subdomain, tool-added, positioning-change, pricing-change, content-format, review-spike, reported-claim, hire |
| `move` | Uma linha: o que aconteceu |
| `reach` | Visualizações, curtidas ou pontuação, se houver |
| `link` | A URL da evidência |
| `evidence` | Observed ou Inferred |

**`traffic.csv`**: `month,visits,brand_searches`, uma linha por mês, de um único fornecedor para toda a série. Deixe `brand_searches` em branco se não tiver. Células em branco e meses ausentes são tratados como lacunas, nunca como zero, e um mês listado duas vezes é um erro.

## O que o Script Calcula

```bash
node scripts/teardown.mjs moves --moves moves.csv --traffic traffic.csv --out moves-vs-growth.csv
```

- **Crescimento:** variação mês a mês nas visitas (e nas buscas pela marca), em percentual.
- **Clusters:** um movimento a até 42 dias do anterior entra no cluster dele. O crédito vai para o cluster como um todo.
- **Lift por cluster:** crescimento médio nos três meses a partir do mês do cluster, menos a média dos três meses anteriores, em pontos percentuais. Calculado separadamente para visitas e buscas pela marca. Precisa dos seis meses completos: um cluster perto de qualquer ponta da série, ou ao lado de uma lacuna, fica sem lift em vez de ter um lift parcial.
- **Principais clusters:** os três com maior lift de visitas.
- **Canal líder:** para cada canal, correlação de postos de Spearman entre a contagem mensal de movimentos dele e o crescimento no mesmo mês, um mês depois e dois meses depois. Com menos de 18 meses de dados ou menos de 6 movimentos no canal, o script devolve "poucos dados para concluir".

A saída é JSON: `clusters`, `top` e `leading`. O `--out` também grava os clusters em CSV.

## Lendo a Saída

- **Principais clusters:** nomeie cada movimento de cada um. O lift é Observado, como números. A afirmação de que os movimentos o causaram é Inferida.
- **Canal líder:** um canal cuja atividade se correlaciona com o crescimento um ou dois meses depois é uma pista que vale testar, não um achado. Dados mensais e movimentos sobrepostos tornam a evidência fraca.
- **Visitas vs. buscas pela marca:**
  - Buscas pela marca em alta, visitas estáveis → o movimento criou demanda que chegou por outro caminho (direto, respostas de IA, boca a boca).
  - Visitas em alta, buscas pela marca estáveis → olhe para as páginas de busca não marca ou para o pago.
  - Ambas em alta → demanda e captura se moveram juntas, o que é típico depois de um lançamento ou de um momento viral.
- **Alto alcance, sem lift:** posts ou campanhas que se espalharam amplamente e não moveram nada. São bons candidatos para a lista de plays a descartar.
- **Antes vs. depois da inflexão:** movimentos que começaram antes dela são candidatos mais fortes do que os que começaram depois, que podem ser resultado do crescimento (mais orçamento, mais contratações).

## Fatores de Confusão a Citar

Todo relato de lift lista os que se aplicam:

- Uma rodada de investimento ou onda de imprensa nos mesmos meses
- Uma alta de toda a categoria (confira as curvas de dois pares com o mesmo fornecedor)
- Sazonalidade (compare com o mesmo mês um ano antes)
- Uma mudança na estimativa do fornecedor (um salto repentino em muitos domínios ao mesmo tempo)
- Uma troca de domínio, um redesign ou uma grande migração do site
