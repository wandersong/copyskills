# Exemplos de Programas de Indicação

Exemplos reais de programas de indicação bem-sucedidos.

## Conteúdo
- Dropbox (Clássico)
- Uber/Lyft
- Morning Brew
- Notion
- Comparação de Tipos de Incentivo
- Framework de Dimensionamento de Incentivos
- Coeficiente Viral e Métricas (Métricas-Chave, Calculando o ROI do Programa de Indicação)

## Dropbox (Clássico)

**Programa:** Dê 500 MB de armazenamento, receba 500 MB de armazenamento

**Por que funcionou:**
- Recompensa diretamente ligada ao valor do produto
- Baixo atrito (só um e-mail)
- As duas partes se beneficiam igualmente
- Gamificado, com acompanhamento de progresso

---

## Uber/Lyft

**Programa:** Dê US$ 10 de crédito em corridas, receba US$ 10 quando o indicado andar

**Por que funcionou:**
- Valor imediato e claro
- Incentivo dos dois lados
- Fácil de compartilhar (código/link)
- Acionado em momentos naturais

---

## Morning Brew

**Programa:** Recompensas escalonadas por indicações de assinantes
- 3 indicações: adesivos da newsletter
- 5 indicações: camiseta
- 10 indicações: caneca
- 25 indicações: moletom

**Por que funcionou:**
- A gamificação sustenta o engajamento contínuo
- Recompensas físicas são compartilháveis (geram mais indicações)
- Custo baixo em relação ao valor do assinante
- Construiu status/identidade

---

## Notion

**Programa:** US$ 10 de crédito por indicação (educação)

**Por que funcionou:**
- Mirou uma audiência de alto compartilhamento (estudantes)
- O produto se espalha naturalmente em equipes
- O crédito mantém os usuários engajados

---

## Comparação de Tipos de Incentivo

| Tipo | Prós | Contras | Melhor para |
|------|------|------|----------|
| Dinheiro/crédito | Valorizado universalmente | Parece transacional | Marketplaces, fintechs |
| Crédito de produto | Impulsiona o uso | Só vale se a pessoa for usar | SaaS, assinaturas |
| Meses grátis | Valor claro | Pode atrair caçadores de brindes | Produtos por assinatura |
| Desbloqueio de funcionalidade | Custo baixo para você | Só funciona para funcionalidades restritas | Produtos freemium |
| Brindes/presentes | Memorável, compartilhável | Complexidade logística | Empresas focadas em marca |
| Doação para caridade | Faz bem | Menor motivação pessoal | Marcas movidas por missão |

---

## Framework de Dimensionamento de Incentivos

**Mantenha o incentivo dentro do orçamento total de aquisição:**
```
CAC Total de Indicação = Custo Total das Recompensas + Outro Custo de Aquisição
Custo Máximo Total das Recompensas = max(0, CAC-Alvo - Outro Custo de Aquisição)
```

Use custos por novo cliente pagante adquirido, sobre a mesma coorte e o mesmo período. O custo total das recompensas inclui os dois lados de uma recompensa dupla; o outro custo de aquisição inclui custos alocados de ferramenta, campanha e gestão. Estime o custo real ou a contribuição abdicada de créditos e meses grátis de forma consistente, em vez de tratar o valor de face como custo em dinheiro ou de ignorá-lo.

**Exemplo:**
- Receita vitalícia: US$ 1.200; margem bruta: 70% → lucro bruto vitalício: US$ 840
- CAC total de indicação-alvo: US$ 200
- Outro custo de aquisição por cliente adquirido: US$ 40
- Custo máximo combinado das recompensas: US$ 200 - US$ 40 = US$ 160 (por exemplo, US$ 80 em dinheiro para cada lado)
- CAC total de indicação: US$ 160 + US$ 40 = US$ 200

A antiga recompensa de US$ 640 produziria um CAC de US$ 680 com esses outros custos, excedendo a meta de US$ 200. O lucro bruto vitalício ajuda a avaliar se o orçamento de aquisição escolhido é viável; ele não é o orçamento de recompensa menos o CAC-alvo. Confira retenção, reembolsos e payback de caixa antes de se comprometer com o orçamento. Se os outros custos já atingirem ou superarem o CAC-alvo, pause ou redesenhe o programa; um orçamento de recompensa zerado não torna aceitável uma aquisição que já estourou o orçamento.

Para a definição de custo/coorte do CAC, veja o [guia de cálculo de CAC da Stripe](https://stripe.com/resources/more/cac-in-saas).

**Recompensas típicas de indicação:**
- B2C: US$ 10-50 ou 10-25% da primeira compra
- B2B SaaS: US$ 50-500 ou 1-3 meses grátis
- Enterprise: mais altas, muitas vezes sob medida

---

## Coeficiente Viral e Métricas

### Métricas-Chave

**Coeficiente viral (fator K):**
```
K = Convites × Taxa de Conversão

K > 1 = crescimento viral (cada usuário traz mais de 1 novo usuário)
K < 1 = crescimento amplificado (as indicações complementam outras aquisições)
```

**Exemplo:**
- O cliente médio envia 3 convites
- 15% dos convites convertem
- K = 3 × 0,15 = 0,45

**Taxa de indicação:**
```
Taxa de Indicação = (Clientes que indicam) / (Total de clientes)
```

Benchmarks:
- Bom: 10-25% dos clientes indicam
- Ótimo: 25-50%
- Excepcional: 50%+

**Indicações por indicador:**

Benchmarks:
- Médio: 1-2 indicações por indicador
- Bom: 2-5
- Excepcional: 5+

### Calculando o ROI do Programa de Indicação

```
Retorno do programa de indicação = (Contribuição incremental antes dos custos do programa - Custos do programa) / Custos do programa

Contribuição antes dos custos do programa = Receita líquida indicada - Custos de atendimento / produto
Custos do programa = Custo econômico das recompensas + Custos alocados de ferramenta / campanha + Horas de gestão × Custo horário carregado
```

Use a mesma coorte e a mesma janela de observação para receita e custos. A receita líquida considera reembolsos e descontos; os custos de atendimento/produto incluem os custos necessários para entregar a compra do cliente indicado. Valore os créditos de forma consistente e evite subtrair um desconto tanto na receita líquida quanto no custo da recompensa. Informe a razão como porcentagem ao multiplicar por 100. Com custo de programa zero, a razão é indefinida; informe a contribuição e os custos separadamente.

**Verificação de margem ilustrativa:** US$ 10.000 de receita líquida indicada com margem de contribuição de 20% rendem US$ 2.000 de contribuição antes dos custos do programa. Com US$ 3.000 de custo de programa, o retorno é (US$ 2.000 - US$ 3.000) / US$ 3.000 = **−33,3%**, apesar de uma razão receita-menos-custo-do-programa de +233,3%. Receita não é lucro; veja a [explicação de ROI do Google](https://support.google.com/google-ads/answer/1722066?hl=en).

A atribuição de indicações não prova que todas as vendas indicadas sejam incrementais. Estime o contrafactual com um holdout adequado ou outro desenho defensável. Se você só tiver vendas atribuídas, chame o resultado de **retorno de contribuição atribuída**, declare a premissa de incrementalidade e não alegue ROI causal do programa. Separe a recuperação de caixa observada da contribuição vitalícia projetada.

**Acompanhe separadamente:**
- Custo por cliente indicado (CAC via indicação)
- LTV dos clientes indicados (muitas vezes maior que a média)
- Período de payback das recompensas de indicação
