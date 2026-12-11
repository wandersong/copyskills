# O Loop de Estratégia Criativa

A geração (Modos 1–3) responde a "faça anúncios para mim". Esta referência responde à pergunta que vem antes: **quais anúncios valem a pena produzir, em que ordem e a que custo de produção**, mais a retrospectiva que transforma os resultados de cada mês no plano do mês seguinte. É o loop operacional permanente de um estrategista criativo, executado por um agente com um humano decidindo.

```
Sinais → Conceitos (ranqueados por evidência) → Roadmap (em níveis, com checagem de capacidade) → Briefings → [Modos 1–3 produzem] → Retrospectiva mensal → de volta ao icebox
```

---

## Passo 1: Leia os Três Sinais

A direção criativa vem da síntese de três fontes de sinal independentes. Uma fonte sozinha engana: a conta diz o que funcionou *entre as coisas que você já tentou*, os clientes dizem por que compram *nas palavras deles*, e o conteúdo orgânico mostra o que o público *escolhe assistir quando ninguém está pagando*.

| Sinal | O que puxar | Como |
|---|---|---|
| **Desempenho da conta** | Vencedores/perdedores por ângulo, gancho, formato; métricas de funil por conceito (veja o funil diagnóstico em [hook-system.md](hook-system.md)); estado de saturação | CLIs `google-ads` / `meta-ads` / `linkedin-ads` / `tiktok-ads` (veja Integrações de Ferramentas no SKILL.md) |
| **Cliente/marca** | Linguagem literal de dor/desejo/objeção; casos de uso inesperados; quem está *de fato* comprando vs. quem está sendo segmentado | O corpus de Insumos Embasados (`inputs/reviews/`, `inputs/comments/`), notas de ligações de vendas, temas de suporte, conforme **customer-research** |
| **Orgânico externo** | O que o nicho assiste sem pagar: melhores conteúdos orgânicos, seus ganchos, formatos, vocabulário; anúncios de concorrentes no ar há tempo suficiente para presumir que funcionam | **scraping**, as ferramentas de social listening em **social**, bibliotecas de anúncios, **competitor-profiling** |

**Cadência:** um mergulho mensal (60–90 min, as três fontes, alimenta o roadmap do mês) mais uma atualização semanal de ~20 minutos (o que mudou: novos vencedores/perdedores, novos temas nas avaliações, qualquer coisa disparando no orgânico). Pesquisar além do que a próxima decisão exige é trabalho de fachada: toda sessão de síntese deve terminar em conceitos, não em anotações.

**Regra de confiança:** todo insight que o agente trouxer deve vir com o seu comprovante: qual avaliação, as métricas de qual anúncio, qual post orgânico. Um insight sem fonte não entra no icebox. (As mesmas regras de embasamento de todo o resto desta skill.)

---

## Passo 2: Transforme Sinais em Conceitos Ranqueados por Evidência

Um **conceito** é uma hipótese criativa testável: *segmento × motivação × ângulo × formato*, com a evidência anexada. "UGC para mães" não é um conceito; "pais de recém-nascidos com insônia (segundo mais de 40 avaliações que citam mamadas às 3h) × 'silencioso o bastante para não acordar o bebê' × demo de antes/depois × vídeo POV noturno" é.

Ranqueie cada conceito pela evidência mais forte que o sustenta:

| Nível | Evidência | Peso |
|---|---|---|
| 1 | Sua própria conta: um anúncio que converte com o mesmo ângulo/segmento | Mais forte: itere e estenda |
| 2 | Seus clientes, literalmente: linguagem recorrente em avaliações/ligações | Forte: construa criativos novos em cima dela |
| 3 | Criativo de concorrente no ar há 60+ dias (presumivelmente funcionando) | Bom: adapte o ângulo, nunca o anúncio |
| 4 | Engajamento orgânico no nicho (views/salvamentos sem pagar no tema) | Moderado: valide barato primeiro |
| 5 | Padrão entre nichos (funcionou em uma categoria adjacente) | Fraco: icebox até ser corroborado |
| 6 | Palpite do time, sem sinal externo | Mais fraco: teste de baixa fidelidade ou descarte |

Mais evidência garante *prioridade* no roadmap: um lugar mais cedo no conjunto. O nível de produção é outra decisão, definida pela força da validação, pelos ativos existentes, pela capacidade e pelo risco: mesmo um conceito de linguagem de cliente do nível 2 começa em baixa fidelidade até mostrar sinal de funil. Palpites não são proibidos; só são baratos e ficam por último.

---

## Passo 3: Ramifique Conforme o Estado da Conta

O mix criativo certo depende de em qual de dois estados a conta está. Diagnostique antes de montar o roadmap: um plano feito para o estado errado desperdiça o mês.

**Estado de exploração**: nada (ou nada de novo) está funcionando:
- Vá **amplo, não fundo**: principalmente conceitos inéditos em segmentos e ângulos diferentes; mantenha as iterações em uma pequena minoria, porque iterar em perdedores multiplica perdedores
- **Redefina "vitória" por métrica**: sem vencedores de funil completo, a melhora em uma única métrica (aumento de hold rate, queda de CPC, ganho de CVR) em qualquer teste é um acerto que vale puxar. Veja o funil diagnóstico
- Itere **apenas nos acertos**; todo o resto continua exploratório
- Causas-raiz comuns a checar durante os testes: o criativo é sem graça (seguro, já visto), a mensagem é complicada demais, a oferta/proposta única de valor está confusa, ou os CPMs estão punindo um público estreito demais

**Estado de escala**: um ou mais conceitos estão convertendo com lucro:
- Vá **fundo no vencedor** enquanto ele está aberto: um conjunto liderado pelo vencedor, com variações visualmente distintas do conceito vencedor (mesma mensagem, nova execução: quase-duplicatas na maior parte canibalizam o alcance do original e não ensinam nada de novo, então as variações precisam parecer significativamente diferentes), mais uma frente de remix (reexecuções tonais/emocionais) e sondagens de subângulos que aprofundam *dentro* do segmento vencedor; ajuste a divisão conforme orçamento, velocidade de saturação e velocidade de produção
- Mantenha uma pequena alocação de exploração viva mesmo durante a escala: vencedores saturam, e o próximo vencedor raramente é uma iteração do atual
- A velocidade importa mais neste estado: a janela de escala é finita

---

## Passo 4: O Artefato do Roadmap

Mantenha um documento vivo (sugestão: `roadmap.md` ao lado do corpus de Insumos Embasados) com três horizontes:

```
## Icebox        — todo conceito, com nível de evidência + fonte anexados, nada agendado
## Este trimestre — 2-4 temas escolhidos do icebox (as apostas), com o porquê agora
## Este mês      — o conjunto: conceito | nível de evidência | nível de produção | responsável | status
```

Cada conceito do conjunto mensal recebe um **nível de produção**:

| Nível | Custo | O que é | Use para |
|---|---|---|---|
| **T1 — Iteração** | Horas | Novo gancho/legenda/corte sobre um ativo existente | Estender vencedores comprovados |
| **T2 — Remix** | Dias | Criativo novo a partir de filmagens/ativos existentes/geração por IA | Conceitos com evidência razoável ou um primeiro sinal de baixa fidelidade |
| **T3 — Produção** | Semanas | Gravação inédita, creators, produção completa | Apenas ângulos com prova na própria conta ou um sinal de funil anterior de baixa fidelidade (escada de fidelidade em [hook-system.md](hook-system.md)) |

**Checagem de capacidade, a regra que mantém os roadmaps honestos:** conte o que o time (ou o pipeline de IA) consegue produzir *com qualidade* neste mês e planeje até esse número. Um conjunto de 20 conceitos para uma capacidade real de 8 não produz 20 anúncios; produz 20 comprometidos e um time esgotado. Corte pelo ranking de evidência até o conjunto caber.

A partir do conjunto, gere **um briefing por conceito** (segmento, motivação + fonte literal, ângulo, formato, linhas da matriz de ganchos, nível de produção, métrica de sucesso) e entregue cada um aos Modos 1–3 para produção.

---

## Passo 5: A Retrospectiva Criativa Mensal

Último passo do loop e primeiro insumo do próximo. Um artefato por mês (sugestão: `retros/YYYY-MM.md`):

```
## Vencedores        — conceito, os números do funil e o PORQUÊ (qual elemento o fez ganhar)
## Perdedores        — conceito, em que ponto do funil morreu, hipótese do motivo
## Vitórias de métrica — perdedores de funil completo com uma métrica forte (são pistas, não perdas)
## Aprendizados      — notas em nível de padrão → devolvidas ao icebox como conceitos novos/revisados
## Descartes         — conceitos aposentados do icebox, com o motivo
## Próximo conjunto  — primeiro rascunho do mês seguinte, com rankings de evidência atualizados
```

Regras da retrospectiva:

- **Julgue conceitos, não anúncios.** Três execuções de um mesmo conceito falhando dizem que o conceito está errado; uma só falhando diz que a execução estava.
- **Leia o funil, não a coluna de ROAS.** O funil diagnóstico diz *o que* consertar; o ROAS sozinho só diz *que* algo está quebrado.
- **Dados suficientes antes de veredictos**: respeite os limites de impressões/gasto em Erros Comuns e nos sistemas de decisão da skill **ads**; uma leitura de dois dias é cara ou coroa.
- **Todo aprendizado cai em algum lugar**: atualização do icebox, reclassificação de evidência ou descarte. Uma retrospectiva que não muda nada no roadmap foi uma reunião, não uma retrospectiva.

Para rodar esse loop em agenda fixa (retrospectiva no dia 1º, atualização semanal às segundas, lotes diários via Modo 3), veja os loops criativos em **marketing-loops**.

---

## Modos de Falha

- **Montar roadmap sem diagnóstico**: um conjunto feito antes de ler os três sinais é lista de desejos; testar sem diagnóstico não é estratégia
- **Conjuntos pesados em iteração no estado de exploração**: polir perdedores enquanto o problema real (ângulo, oferta, público) fica sem teste
- **Ignorar a capacidade**: o plano que o time não consegue produzir com qualidade é um plano para produzir lixo
- **Conceitos sem evidência furando a fila**: o palpite do stakeholder que fala mais alto vira uma gravação T3 enquanto a linguagem de cliente do nível 2 fica parada no icebox
- **Retrospectiva como teatro**: vencedores comemorados, nada reclassificado, icebox intocado
- **Acomodação no estado de escala**: 100% do conjunto em variações do vencedor; quando o vencedor satura, o pipeline está vazio
