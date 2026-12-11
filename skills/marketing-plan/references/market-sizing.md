# Dimensionamento de Mercado

Adaptado de uma contribuição de @imMamdouhaboammar (PR #418).

Use esta referência quando o portão de qualidade de mercado levantar a pergunta "esse mercado é grande o suficiente para planejar em cima dele?" ou quando o usuário perguntar diretamente qual é o tamanho de um mercado. O objetivo é uma faixa defensável que sustente uma decisão (entrar, estreitar, validar ou evitar). Um número com aparência precisa e sem conta visível faz mais mal do que uma faixa honesta.

## Conteúdo
- [Defina o mercado primeiro](#defina-o-mercado-primeiro)
- [TAM, SAM e SOM em linguagem simples](#tam-sam-e-som-em-linguagem-simples)
- [Os quatro métodos de dimensionamento](#os-quatro-métodos-de-dimensionamento)
- [Evidência e confiança](#evidência-e-confiança)
- [Scorecard de atratividade de mercado](#scorecard-de-atratividade-de-mercado)
- [Onde isso alimenta o plano](#onde-isso-alimenta-o-plano)
- [Erros comuns](#erros-comuns)

## Defina o mercado primeiro

Dimensionar uma categoria vaga ("saúde", "SaaS") produz um número sem sentido. Antes de estimar qualquer coisa, escreva uma definição de mercado de uma frase cobrindo geografia, comprador, caso de uso e modelo de preço.

> Ferramentas de anotação com IA para times de vendas de empresas de SaaS B2B de língua inglesa com 20–500 funcionários, vendidas por assento.

Diga também o que está fora do escopo (segmentos adjacentes, outras geografias, enterprise).

## TAM, SAM e SOM em linguagem simples

| Camada | Significado simples | Estreitada por |
|---|---|---|
| **TAM** (total addressable market, mercado total endereçável) | Gasto anual se todo comprador possível dessa categoria comprasse | Apenas a definição da categoria |
| **SAM** (serviceable addressable market, mercado endereçável atendível) | A fatia que você poderia de fato atender com o produto como ele existe hoje | Geografia, segmento, caso de uso, idioma, faixa de preço, integrações |
| **SOM** (serviceable obtainable market, mercado obtível atendível) | O que você consegue conquistar de forma realista nos próximos 1–3 anos | Canais, orçamento, capacidade de vendas, taxas de conversão, concorrência |

O SOM é o número que importa para um plano de marketing. O TAM importa principalmente para narrativas de captação, e um TAM grande não prova nada sobre demanda. Dimensione o TAM apenas quando alguém precisar dele.

## Os quatro métodos de dimensionamento

Os miniexemplos abaixo usam um único produto inventado (um anotador de reuniões com IA para times de vendas) com números ilustrativos, para mostrar a conta. Não são dados reais de mercado.


Nenhum método sozinho é confiável. Rode pelo menos dois e compare.

### 1. Bottom-up

`compradores alcançáveis × gasto anual esperado × taxa realista de captura`

Melhor para serviços locais, nichos B2B, agências e marketplaces em que os compradores podem ser contados.

**Miniexemplo** (anotador para vendas, SAM):
- ~18.000 empresas de SaaS B2B na faixa (filtro de empresas do LinkedIn, exportação do Crunchbase)
- Média de 8 assentos de vendas cada, US$ 25/assento/mês = US$ 2.400/ano por conta
- SAM ≈ 18.000 × US$ 2.400 = **~US$ 43 milhões/ano**
- SOM com 1–2% de captura até o fim do Ano 1 = **US$ 0,4 milhão–0,9 milhão de ARR**

Pontos fracos: o número de assentos e a taxa de captura são premissas. Rotule-os como tal.

### 2. Guiado por busca

Estime a demanda a partir de clusters de palavras-chave de alta intenção e depois aplique premissas de clique e conversão.

**Miniexemplo:**
- Cluster de alta intenção ("AI meeting notes for sales", "Gong alternative", "sales call summary tool"): ~9.000 buscas/mês em 40 termos
- Participação de cliques alcançável com ranqueamento na primeira página: 10–20% → 900–1.800 visitas/mês
- Visita-para-trial 4%, trial-para-pago 20% → 7–14 novas contas/mês
- A US$ 2.400/ano por conta: **~US$ 0,2 milhão–0,4 milhão de novo ARR/ano** só com busca

O volume de busca é um proxy de intenção. Ele mede pessoas procurando ativamente, o que subestima a demanda latente e categorias que os compradores não buscam pelo nome. Os níveis de CPC e a densidade de anúncios dos concorrentes mostram quanto os outros pagarão por essa intenção.

### 3. Guiado por concorrentes

Infira o tamanho e a maturidade do mercado a partir do que os concorrentes visivelmente faturam.

**Miniexemplo:**
- 6 concorrentes diretos; 2 divulgam o ARR publicamente ou pela imprensa (~US$ 15 milhões e ~US$ 8 milhões), os outros 4 estimados pelo headcount (~40–80 funcionários cada, a ~US$ 150 mil de receita por funcionário → ~US$ 6 milhões–12 milhões cada)
- Receita visível combinada: **~US$ 47 milhões–71 milhões**
- Conferência cruzada: contagem de avaliações no G2 e no Capterra, páginas de preço, ritmo de contratação, atividade de anúncios

Se a receita combinada dos concorrentes for maior do que a sua estimativa de SAM, o seu SAM provavelmente está estreito demais (ou os concorrentes atendem segmentos que você excluiu). Neste exemplo, US$ 47 milhões–71 milhões excedem o SAM bottom-up de US$ 43 milhões, o que sugere que os concorrentes também vendem para enterprise ou para times que não são de vendas. Se a receita combinada for minúscula, a categoria pode estar em fase inicial ou a demanda pode ser mais fraca do que parece.

### 4. Guiado por canais

Dimensione o mercado que você consegue alcançar por canais específicos com o orçamento atual. Muitas vezes é o número mais útil para um plano em estágio inicial, porque embute os limites de execução.

**Miniexemplo** (estágio seed, US$ 10 mil/mês de orçamento de mídia paga):
- LinkedIn: público-alvo de ~60.000 líderes de vendas no segmento; US$ 10 mil/mês a ~US$ 80 de CPL → ~125 leads/mês → 10% para pago → ~12 contas/mês
- Outbound: 1 SDR, 1.000 contas/mês, 1,5% de taxa de reunião, 25% de fechamento → ~4 contas/mês
- Combinado: ~16 contas/mês ≈ **~US$ 0,45 milhão de novo ARR/ano**, limitado por orçamento e headcount

### Triangule e confira

Coloque o resultado de cada método lado a lado para a mesma camada (geralmente SOM ou SAM):

| Método | Estimativa de SOM (Ano 1) | Premissa-chave | Confiança |
|---|---|---|---|
| Bottom-up | US$ 0,4 milhão–0,9 milhão | 1–2% de captura | Média |
| Guiado por busca | US$ 0,2 milhão–0,4 milhão (apenas o canal de busca) | 10–20% de participação de cliques | Média |
| Guiado por canais | ~US$ 0,45 milhão | O CPL de US$ 80 se mantém em escala | Baixa |

Como ler a comparação:
- **Compare coisas comparáveis.** O número guiado por busca cobre um único canal, então é um piso para o SOM, não uma estimativa concorrente. Aqui, o bottom-up e o guiado por canais concordam em torno de US$ 0,4 milhão–0,5 milhão, e a busca sozinha chega a cerca de metade disso, o que é consistente.
- **As estimativas se sobrepõem** → a sobreposição é a sua faixa de trabalho.
- **As estimativas diferem em mais de ~3×** → uma premissa está quebrada. Encontre-a antes de apresentar qualquer número.
- **O bottom-up supera de longe o guiado por canais** → a demanda existe, mas o plano ainda não consegue alcançá-la. Isso aponta para uma restrição de orçamento ou de canal, que pertence à Seção 10 (capacidades liberadas por estágio de funding).
- **O guiado por canais supera de longe o bottom-up** → a contagem de compradores alcançáveis provavelmente está baixa demais, ou as premissas de canal estão otimistas.

Relatórios top-down de analistas podem servir como teste de sanidade do TAM. Não os use como método principal para um mercado local ou de nicho, porque números globais de categoria raramente se traduzem.

## Evidência e confiança

Rotule cada estimativa e cada insumo importante.

| Rótulo | Use quando |
|---|---|
| **Alta** | Dois ou mais tipos independentes de evidência concordam, ou dados próprios (CRM, dados de conversão, termos de busca paga) sustentam |
| **Média** | Evidência crível, mas incompleta, ex.: os concorrentes estão ativos, mas a receita deles é estimada |
| **Baixa** | Inferência plausível com sustentação fraca, ex.: uma tendência global com adoção local desconhecida |
| **Desconhecida** | Dados ausentes ou contraditórios. Transforme em uma tarefa de validação |

Classifique a evidência pela proximidade ao comportamento real do comprador:
1. Dados comerciais próprios (anotações de vendas, CRM, taxas de conversão, motivos de churn)
2. Comportamento de mercado observado (anúncios de concorrentes, páginas de preço, volume de avaliações, vagas abertas)
3. Proxies de busca e demanda (volume de palavras-chave, CPC, autocomplete)
4. Relatórios de terceiros (analistas, governo, dados de plataforma)
5. Opinião de especialistas (entrevistas com fundadores, posts de praticantes)
6. Proxies fracos (afirmações de tamanho de mercado sem citação, artigos de tendência, resumos de IA)

### A regra de apresentação

Nunca apresente um único número de mercado preciso sem fontes. Mostre sempre:
- Uma **faixa**, não uma estimativa pontual
- As **premissas** por trás dela, listadas separadamente dos fatos observados
- O(s) **método(s)** usado(s) e se eles concordam
- Um **rótulo de confiança**
- A **única premissa** que mais mudaria a resposta, e como testá-la

Ruim: "O mercado é de US$ 4,27 bilhões."
Bom: "O SAM é de aproximadamente US$ 35 milhões–50 milhões/ano (confiança média), com base na conta de assentos bottom-up e na receita dos concorrentes. O maior fator de oscilação é a média de assentos por conta; 10 ligações com clientes ajudariam a apertar a faixa."

## Scorecard de atratividade de mercado

O tamanho sozinho não faz um mercado valer a entrada. Pontue cada fator de 1 a 5 e some o total sobre 50.

| Fator | 1 | 3 | 5 |
|---|---|---|---|
| Clareza da demanda | A dor não é clara | A dor existe, a intenção é mista | Comportamento claro e repetido de compra ou busca |
| Disponibilidade de orçamento | Nenhum pagador claro | O pagador existe, o valor é incerto | Dono de orçamento claro e precedente de gasto |
| Fraqueza competitiva | Líderes fortes por toda parte | Algumas lacunas | Lacunas óbvias com as quais os compradores se importam |
| Alcançabilidade | Difícil de segmentar | Alcançável com trabalho | Fácil de alcançar por canais conhecidos |
| Viabilidade de canal | Canais caros ou pouco claros | Alguns canais testáveis | Caminho de validação claro e de baixo risco |
| Urgência | Algo "bom de ter" | Necessidade periódica | Disparada por um gatilho, dolorosa, sensível ao tempo |
| Disponibilidade de prova | Difícil provar resultados | Alguma prova pode ser construída | Prova forte é fácil de mostrar |
| Risco de execução | Risco regulatório ou operacional pesado | Restrições gerenciáveis | Risco baixo |
| Velocidade até o sinal | Meses para aprender | 2–6 semanas | 7–14 dias |
| Encaixe estratégico | Encaixe fraco com o time e os ativos | Encaixe parcial | Encaixe forte |

| Total | Leitura | Implicação para o plano |
|---|---|---|
| 40–50 | Entrar agora | Planeje em torno de toda a faixa de SOM |
| 30–39 | Entrar de forma estreita | Escolha um segmento ou cunha; dimensione o SOM só para essa cunha |
| 20–29 | Validar primeiro | Faça dos primeiros 90 dias um sprint de validação com critérios de encerramento |
| Abaixo de 20 | Evitar por enquanto | Sinalize nas decisões em aberto da Seção 13, a menos que o time tenha uma vantagem única |

Use o scorecard junto com o portão de tamanho do problema × frequência. Um SOM grande no quadrante fraco (problema pequeno e pouco frequente) ainda restringe o CAC e o mix de canais.

## Onde isso alimenta o plano

- **Seção 2 (Quadro estratégico)**: definição de mercado, quadrante, nota de atratividade
- **Seção 8 (Receita)** e **Seção 10 (Visão de 12 meses)**: faixa de SOM como teto das metas de receita
- **Seção 13 (Decisões em aberto)**: insumos de baixa confiança ou desconhecidos, cada um com uma tarefa de validação

## Erros comuns

- Tratar o TAM como prova de demanda
- Usar um relatório global para uma decisão de mercado local
- Ler volume de busca como tamanho de mercado
- Apresentar o resultado de um método sem conferência cruzada
- Ignorar substitutos e o status quo (planilhas, agências, não fazer nada), que competem pelo mesmo orçamento
