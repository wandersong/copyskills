# Precisão das respostas: auditando o que a IA diz sobre você

A visibilidade conta se você aparece. A precisão confere o que a resposta diz quando você aparece. Uma marca pode estar em toda resposta e ainda ser descrita com os preços do ano passado, uma integração que não existe ou uma limitação que ela corrigiu meses atrás.

Boa parte de uma resposta é comentário que o usuário nunca pediu. A análise da Profound de 50.000 respostas (Profound, junho de 2026) achou que cerca de 47% do conteúdo das respostas era material editorial não solicitado: comparações, rankings, ressalvas e recomendações. É nessa camada editorial que costumam morar as afirmações erradas sobre você.

A Profound vende acompanhamento de visibilidade em IA, então trate os números dela como pesquisa de fornecedor. Outros trackers que capturam o texto das respostas para esse tipo de auditoria incluem Ahrefs Brand Radar, o toolkit de IA da Semrush, Peec AI, Otterly e ZipTie.

## Quando rodar

- Um assistente declara um preço, limite de plano, funcionalidade ou afirmação de compatibilidade errados
- O time de vendas ouve prospects repetirem algo falso que "o ChatGPT disse"
- Depois de um reposicionamento, uma mudança de preço, um rebrand ou a aposentadoria de um produto
- Trimestralmente para qualquer marca com um produto regulado, de segurança ou sensível a preço

## O registro de afirmações

Capture primeiro as respostas e depois registre uma linha por afirmação. Anote o mecanismo, o modelo ou a superfície, o locale, o prompt e a data de captura de cada resposta, já que uma afirmação que você não consegue reproduzir é difícil de consertar.

| Campo | O que entra |
|---|---|
| Mecanismo e data | ChatGPT (com busca), Gemini, AI Overviews, Perplexity, Copilot, Claude; data da captura |
| Prompt | Redação exata, mais a família de prompts a que pertence (veja [prompt-portfolio.md](prompt-portfolio.md)) |
| Afirmação | A frase como o modelo a escreveu |
| Tipo de afirmação | Preço, disponibilidade, compatibilidade, funcionalidade, limitação, comparação, ranking, recomendação, ressalva, sentimento |
| Veredito | Um dos sete abaixo |
| Evidência | A fonte atual que a confirma ou contradiz |
| Fonte provável | A página de onde a afirmação provavelmente veio: sua página, docs, um feed, um perfil, um artigo de terceiros, um tópico de fórum ou desconhecida |
| Gravidade | Crítica, alta, média ou baixa |
| Responsável | Quem conserta a fonte |

Extraia toda afirmação que possa mudar uma decisão de compra, inclusive as sobre as quais o usuário não perguntou. Uma pergunta sobre preços que volta com um "mas não tem SSO" espontâneo são duas afirmações.

### Sete vereditos

1. **Correta e atual**
2. **Correta, mas incompleta**: verdadeira, mas sem o fato que importa (o plano gratuito existe, mas a resposta omite os limites dele)
3. **Ambígua**: pode ser lida como verdadeira ou falsa
4. **Defasada**: era verdadeira, agora não é
5. **Falsa**
6. **Enquadramento subjetivo**: uma opinião declarada como fato ("melhor para pequenas equipes", "difícil de configurar")
7. **Não verificável**: nenhuma fonte atual em um sentido ou outro

Confira os fatos de primeira mão contra o seu próprio material atual de produto, e as afirmações sobre o mundo externo contra fontes independentes confiáveis. O seu texto de marketing preferido não é evidência.

### Gravidade

| Nível | Exemplos |
|---|---|
| **Crítica** | Erros de segurança, jurídicos, de elegibilidade, de preço, de disponibilidade ou de compatibilidade que podem causar uma compra ruim ou dano real |
| **Alta** | Comparações falsas, limitações inventadas, fatos de produto defasados em famílias de prompts de alto valor |
| **Média** | Enquadramento incompleto ou enviesado que poderia plausivelmente mudar uma decisão |
| **Baixa** | Tom e redação que não mudam a decisão |

Pese a gravidade também pela exposição: um erro médio que aparece em toda execução do seu principal prompt comercial supera um erro alto em um único prompt obscuro.

## Conserte primeiro a fonte

A resposta vem depois do que o modelo recuperou ou aprendeu. Reescrever o texto da sua homepage raramente conserta uma afirmação que vem de uma avaliação de terceiros defasada.

1. **Rastreie.** Busque a redação da afirmação, confira quais fontes o mecanismo citou naquela resposta e procure a página em que o fato errado mora.
2. **Conserte as suas próprias fontes.** Declare o fato correto com clareza na página que deveria ser a dona dele, com data: página de preços, docs, changelog, página de comparação, central de ajuda. Remova ou redirecione a página desatualizada. Atualize os feeds e dados estruturados que carregam o mesmo fato. Se as suas próprias páginas discordam entre si, resolva isso primeiro com a checagem de [fact-consistency.md](fact-consistency.md).
3. **Conserte os seus perfis.** G2, Capterra, marketplaces de apps, Crunchbase, LinkedIn e diretórios de parceiros costumam guardar a versão defasada.
4. **Peça correções a terceiros apenas para fatos.** Envie ao publisher o fato correto e uma fonte. Não peça que removam críticas legítimas.
5. **Reteste** os mesmos prompts depois de uma janela de observação definida (de 4 a 8 semanas é um ponto de partida razoável), com algumas variantes controladas. Reporte o movimento ao longo do tempo; uma execução limpa não prova nada.

Nunca prometa que a correção de uma fonte vai mudar a resposta. Os modelos retreinam e recuperam de novo no próprio calendário.

**Fora dos limites:** correções fabricadas, editar a Wikipedia sobre você mesmo, posts de fórum com astroturfing e pressionar publishers para retirarem críticas justas. Isso quebra as regras das plataformas, e os modelos estão melhorando em descontá-los.

## Relatório

1. Taxa de precisão na coorte, a narrativa mais arriscada e o principal problema de fonte
2. O registro de afirmações
3. Correções nas fontes próprias, cada uma com o fato exato e a página que deveria declará-lo
4. Pedidos de correção a terceiros, factuais e com fonte
5. O plano e a data do reteste
6. Incógnitas

Esta auditoria combina com o trabalho de posicionamento de [positioning-and-consensus.md](positioning-and-consensus.md): a precisão conserta fatos errados, o posicionamento conserta a história errada. O loop de auditoria de precisão de IA em **marketing-loops** pode agendá-la.

---

*Linhagem do framework: o registro de afirmações, o conjunto de vereditos e a escala de gravidade são adaptados (reexpressos e reestruturados) da skill ai-answer-accuracy-auditor da Profound, licenciada sob MIT, e da pesquisa "Parrot Problem" dela (junho de 2026), com crédito.*
