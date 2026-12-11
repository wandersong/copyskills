# Guia de Tamanho de Amostra

Referência para calcular tamanhos de amostra e a duração do teste.

## Conteúdo
- Fundamentos do Tamanho de Amostra (entradas necessárias, o que significam)
- Tabelas de Referência Rápida de Tamanho de Amostra
- Calculadora de Duração (fórmula, exemplos, regras de duração mínima, diretrizes de duração máxima)
- Calculadoras Online
- Ajuste para Várias Variantes
- Erros Comuns de Tamanho de Amostra
- Quando os Requisitos de Amostra São Altos Demais
- Testes Sequenciais
- Framework de Decisão Rápida

## Fundamentos do Tamanho de Amostra

### Entradas necessárias

1. **Taxa de conversão de base (baseline)**: a sua taxa atual
2. **Efeito mínimo detectável (MDE)**: a menor mudança que vale a pena detectar
3. **Nível de significância estatística**: normalmente α = 0,05 (5%)
4. **Poder estatístico**: normalmente 80% (β = 0,20)

### O que isso significa

**Taxa de conversão de base**: se a sua página converte a 5%, essa é a sua baseline.

**MDE (Minimum Detectable Effect, efeito mínimo detectável)**: a menor melhoria que você quer detectar. Defina com base em:
- Impacto de negócio (um lift de 5% é relevante?)
- Custo de implementação (vale o esforço?)
- Expectativas realistas (o que os testes passados mostraram?)

**Nível de significância (α = 0,05)**: para o teste planejado e as suas premissas, limita a 5% a probabilidade, no longo prazo, de rejeitar uma hipótese nula verdadeira. Não é a probabilidade de que uma diferença observada seja "devida ao acaso". Olhadas repetidas sem ajuste ou comparações múltiplas não mantêm essa taxa de erro. Veja a [orientação de interpretação da ASA](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf).

**Poder estatístico (80%)**: significa que, se existir um efeito real do tamanho do MDE, você tem 80% de chance de detectá-lo.

---

## Tabelas de Referência Rápida de Tamanho de Amostra

Todas as tabelas assumem α = 0,05 (bicaudal) e 80% de poder, teste de duas proporções, arredondado para dois algarismos significativos. Use uma calculadora para os seus números exatos.

### Taxa de conversão: 1%

| Lift a detectar | Amostra por variante | Amostra total |
|-----------------|----------------------|---------------|
| 5% (1% → 1,05%) | 640.000 | 1.280.000 |
| 10% (1% → 1,1%) | 160.000 | 320.000 |
| 20% (1% → 1,2%) | 43.000 | 86.000 |
| 50% (1% → 1,5%) | 7.700 | 15.400 |
| 100% (1% → 2%) | 2.300 | 4.600 |

### Taxa de conversão: 3%

| Lift a detectar | Amostra por variante | Amostra total |
|-----------------|----------------------|---------------|
| 5% (3% → 3,15%) | 210.000 | 420.000 |
| 10% (3% → 3,3%) | 53.000 | 106.000 |
| 20% (3% → 3,6%) | 14.000 | 28.000 |
| 50% (3% → 4,5%) | 2.500 | 5.000 |
| 100% (3% → 6%) | 750 | 1.500 |

### Taxa de conversão: 5%

| Lift a detectar | Amostra por variante | Amostra total |
|-----------------|----------------------|---------------|
| 5% (5% → 5,25%) | 120.000 | 240.000 |
| 10% (5% → 5,5%) | 31.000 | 62.000 |
| 20% (5% → 6%) | 8.200 | 16.400 |
| 50% (5% → 7,5%) | 1.500 | 3.000 |
| 100% (5% → 10%) | 430 | 860 |

### Taxa de conversão: 10%

| Lift a detectar | Amostra por variante | Amostra total |
|-----------------|----------------------|---------------|
| 5% (10% → 10,5%) | 58.000 | 116.000 |
| 10% (10% → 11%) | 15.000 | 30.000 |
| 20% (10% → 12%) | 3.800 | 7.600 |
| 50% (10% → 15%) | 690 | 1.380 |
| 100% (10% → 20%) | 200 | 400 |

### Taxa de conversão: 20%

| Lift a detectar | Amostra por variante | Amostra total |
|-----------------|----------------------|---------------|
| 5% (20% → 21%) | 26.000 | 52.000 |
| 10% (20% → 22%) | 6.500 | 13.000 |
| 20% (20% → 24%) | 1.700 | 3.400 |
| 50% (20% → 30%) | 290 | 580 |
| 100% (20% → 40%) | 81 | 162 |

---

## Calculadora de Duração

### Fórmula

```
Duração (dias) = (Amostra por variante × Número de variantes) / (Tráfego diário × % exposto)

Para alocação desigual, calcule cada braço separadamente:
Dias por braço = Amostra necessária para aquele braço / (Tráfego diário elegível × Fração de exposição × Fração de alocação do braço)
Tempo total de coleta = duração do braço mais longo
```

Use frações para a exposição e a alocação (50% = 0,5). Conte as unidades randomizadas elegíveis de forma consistente com o cálculo do tamanho da amostra; visualizações repetidas de página não são participantes adicionais. A fórmula equilibrada assume necessidades de amostra iguais e alocação igual.

### Exemplos

**Cenário 1: página de alto tráfego**
- Necessário: 10.000 por variante (2 variantes = 20.000 no total)
- Tráfego diário: 5.000 visitantes
- 100% expostos ao teste
- Duração: 20.000 / 5.000 = **4 dias**

**Cenário 2: página de tráfego médio**
- Necessário: 30.000 por variante (60.000 no total)
- Tráfego diário: 2.000 visitantes
- 100% expostos
- Duração: 60.000 / 2.000 = **30 dias**

**Cenário 3: baixo tráfego com exposição parcial**
- Necessário: 15.000 por variante (30.000 no total)
- Tráfego diário: 500 visitantes
- 50% expostos ao teste
- Diário efetivo: 250
- Duração: 30.000 / 250 = **120 dias** (longo demais!)

### Regras de duração mínima

Mesmo com tamanho de amostra suficiente, rode os testes por pelo menos:
- **1 semana completa**: para capturar a variação por dia da semana
- **2 ciclos de negócio**: se for B2B (padrões de dia útil vs. fim de semana)
- **Passando pelos dias de pagamento**: se for e-commerce (início/fim do mês)

### Diretrizes de duração máxima

Evite rodar testes por mais de 4-8 semanas:
- Os efeitos de novidade se dissipam
- Fatores externos interferem
- Custo de oportunidade de outros testes

---

## Calculadoras Online

### Ferramentas recomendadas

**Calculadora do Evan Miller**
https://www.evanmiller.org/ab-testing/sample-size.html
- Interface simples
- Vale a pena salvar nos favoritos

**Calculadora da Optimizely**
https://www.optimizely.com/sample-size-calculator/
- Linguagem amigável para negócios
- Estimativas de duração

**Calculadora do AB Test Guide**
https://www.abtestguide.com/calc/
- Inclui opção bayesiana
- Vários tipos de teste

**Calculadora de Duração da VWO**
https://vwo.com/tools/ab-test-duration-calculator/
- Focada em duração
- Boa para planejamento

---

## Ajuste para Várias Variantes

Com mais de 2 variantes (testes A/B/n), você precisa de mais amostra:

| Variantes | Multiplicador |
|-----------|---------------|
| 2 (A/B) | 1x |
| 3 (A/B/C) | ~1,5x |
| 4 (A/B/C/D) | ~2x |
| 5+ | Considere reduzir as variantes |

**Por quê?** Mais comparações aumentam a chance de falsos positivos. Você está comparando:
- A vs. B
- A vs. C
- B vs. C (às vezes)

Aplique a correção de Bonferroni ou use ferramentas que tratam isso automaticamente.

---

## Erros Comuns de Tamanho de Amostra

### 1. Testes com pouco poder (underpowered)
**Problema**: amostra insuficiente para detectar efeitos realistas
**Solução**: seja realista com o MDE, consiga mais tráfego ou não teste

### 2. Testes com poder demais (overpowered)
**Problema**: esperar pelo tamanho da amostra quando você já tem significância
**Solução**: na verdade, isso está certo — você se comprometeu com o tamanho da amostra, respeite-o

### 3. Taxa de base errada
**Problema**: usar a taxa de conversão errada no cálculo
**Solução**: use a métrica e a página específicas, não médias do site inteiro

### 4. Ignorar os segmentos
**Problema**: calcular para o tráfego total e depois analisar segmentos
**Solução**: se você planeja analisar segmentos, calcule a amostra para o menor segmento

### 5. Testar coisas demais
**Problema**: dividir o tráfego em partes demais
**Solução**: priorize sem dó e rode menos testes simultâneos

---

## Quando os Requisitos de Amostra São Altos Demais

Opções quando você não consegue tráfego suficiente:

1. **Aumentar o MDE**: aceite detectar apenas efeitos maiores (lift de 20%+)
2. **Reduzir a confiança**: use 90% em vez de 95% (arriscado, documente)
3. **Reduzir as variantes**: teste apenas a variante mais promissora
4. **Combinar tráfego**: teste em várias páginas semelhantes
5. **Testar a montante**: teste mais cedo no funil, onde o tráfego é maior
6. **Não testar**: tome a decisão com base em dados qualitativos
7. **Teste mais longo**: aceite uma duração maior (semanas/meses)

---

## Testes Sequenciais

Se você precisa checar os resultados antes de atingir o tamanho da amostra:

### O que é?
Método estatístico que ajusta as várias olhadas nos dados.

### Quando usar
- Mudanças de alto risco
- Necessidade de interromper cedo variantes ruins
- Decisões sensíveis ao tempo

### Ferramentas que o suportam
- Optimizely (Stats Accelerator)
- VWO (SmartStats)
- PostHog (abordagem bayesiana)

### Trade-off
- Mais flexibilidade para parar cedo
- Exigência de amostra um pouco maior
- Análise mais complexa

---

## Framework de Decisão Rápida

### Posso rodar este teste?

```
Tráfego diário elegível (unidades de randomização): _____
Fração exposta ao experimento: _____
Número de braços (incluindo o controle): _____
Fração de alocação de cada braço: _____
Taxa de conversão de base: _____
MDE que me importa: _____

Amostra necessária por variante: _____ (das tabelas acima)
Alocação equilibrada: Dias = Amostra por braço × Número de braços / (Tráfego diário elegível × Fração de exposição)
Alocação desigual: Dias = máximo entre os braços de [Amostra necessária do braço / (Tráfego diário elegível × Fração de exposição × Alocação do braço)]
Arredonde o tempo de coleta para cima e depois aplique as regras de duração mínima acima.

Se dias > 60: considere alternativas
Se dias > 30: aceitável para testes de alto impacto
Se dias < 14: provavelmente viável
Se dias < 7: fácil de rodar, considere rodar por mais tempo mesmo assim
```

**Checagem de duração (ilustrativa):** com 2.000 participantes necessários por braço e 1.000 participantes elegíveis/dia, dois braços em 50/50 com exposição total exigem quatro dias, não dois. Com 50% de exposição, exigem oito dias. Com exposição total e alocação 90/10, o braço menor precisa de 20 dias para chegar a 2.000. São estimativas de coleta; respeite os ciclos de negócio planejados e a regra de parada da análise.
