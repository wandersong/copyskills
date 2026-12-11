# Análise de win-loss

Como transformar resultados de negócios em evidência sobre por que você ganha e perde, e contra quem.

## Fontes e seus vieses

| Fonte | Para que serve | Viés a corrigir |
|-------|----------------|-----------------|
| Motivos de perda (closed-lost) no CRM | Volume, tendências ao longo do tempo | Preenchidos pelo vendedor, muitas vezes no fechamento, enviesados para "preço", "timing" e "sem decisão". Raramente apontam uma lacuna de produto. |
| Notas de ganho (closed-won) no CRM | Quais segmentos e concorrentes você vence | Rasas. Os vendedores raramente documentam por que ganharam. |
| Transcrições de calls | As palavras do próprio comprador durante o negócio | Mostram o que foi dito, não o que decidiu. Calls de fim de funil pesam mais que as de discovery. |
| Entrevistas com compradores (ganhos e perdas) | A decisão real e quem a tomou | Amostras pequenas. Compradores que perderam são educados, então peça especificidades. |
| Notas de clientes em churn | Lacunas que apareceram depois da venda | Não é uma perda para concorrente, a menos que tenham trocado. Mantenha separado. |

Quando as fontes divergem, prefira as palavras do comprador ao resumo do vendedor. "Preço" no CRM muitas vezes vira "não vimos valor suficiente pelo preço" na entrevista.

## Esquema de codificação

Codifique cada negócio com um **motivo principal**, motivos secundários opcionais, uma citação ou nota de apoio e a fonte.

| Código | Use quando |
|--------|------------|
| Fit de produto | Uma capacidade ausente ou mais fraca decidiu. Nomeie a capacidade. |
| Preço / valor | O custo total ou o valor percebido decidiu. Anote se foi orçamento absoluto ou valor pelo preço. |
| Onboarding / time to value | O esforço de implementação, o tempo ou os serviços decidiram. |
| Confiança / risco | Segurança, referências, porte da empresa ou risco do fornecedor decidiram. |
| Relacionamento / processo | Relacionamento do incumbente, saída do champion, compras ou um processo de vendas melhor. |
| Timing / sem decisão | O comprador não comprou de ninguém. Não é uma perda competitiva. |

Regras:
- **Um motivo principal por negócio**, para que as contagens somem o número de negócios.
- **Nenhum motivo sem fonte.** Se um negócio tem só um motivo de uma palavra no CRM, codifique-o, mas marque como baixa confiança.
- **Nomeie o concorrente** que ganhou, ou "sem decisão" ou "construído internamente". Não o deduza de quem foi mencionado uma vez.

## Perguntas de entrevista

Faça em 2 a 4 semanas depois da decisão. Se possível, peça para alguém que não seja o vendedor do negócio conduzir.

- Me conte como a avaliação começou. O que a desencadeou?
- Quem mais vocês olharam e como a shortlist se formou?
- Quais foram os 2 ou 3 critérios que mais pesaram no final?
- Onde saímos na frente? Onde ficamos devendo?
- Houve um momento em que a decisão virou? O que aconteceu?
- Se tivéssemos mudado uma coisa, isso teria mudado o resultado?

Nos negócios perdidos, vá além de "preço": "O que vocês precisariam ter visto para nos escolher a esse preço?" Evite "Se tivéssemos o mesmo preço, vocês nos teriam escolhido?" Compradores educados dizem que sim.

## Como ler os resultados

- **Segmente antes de contar**: por concorrente, segmento, tamanho do negócio e etapa em que o negócio foi perdido.
- **Reporte contagens, não percentuais, em amostras pequenas.** "6 de 9" diz ao leitor quanto confiar. "67%" esconde isso.
- **Com menos de ~5 negócios em uma fatia, é um sinal a acompanhar.** Não coloque num battle card como conclusão ainda.
- **Separe perdas competitivas de sem decisão.** Perder para a inação pede correções diferentes de perder para um concorrente.
- **Olhe as vitórias também.** Os motivos pelos quais você ganha de um concorrente são o que os vendedores devem usar como abertura contra ele.

## Formato do relatório

1. **Escopo**: período, número de negócios (ganhos / perdidos / sem decisão), fontes usadas
2. **Principais conclusões**: 3 a 5, cada uma com contagem, citação e o segmento a que se aplica
3. **Por concorrente**: win rate quando conhecido, principais motivos de ganho, principais motivos de perda
4. **Notas de confiança**: quais conclusões se apoiam em dados escassos ou unilaterais
5. **Ações**: atualizações de battle cards, respostas a objeções novas ou revisadas, perguntas de discovery, lacunas de produto

## Alimentando outros materiais

| Conclusão | Vai para |
|-----------|----------|
| Por que vencemos um concorrente | Battle card, "Onde ganhamos e para quem" |
| Por que perdemos para um concorrente | Battle card, "Quando abrir mão" ou "Onde são fortes" |
| Objeção recorrente | Biblioteca de objeções, com a resposta que funcionou |
| Critérios que decidiram negócios | Perguntas de discovery |
| Capacidade ausente, repetida | Time de produto, com número de negócios e receita perdida |
