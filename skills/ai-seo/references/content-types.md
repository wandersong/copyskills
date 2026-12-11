# AI SEO por tipo de conteúdo

Orientação tática para otimizar tipos específicos de conteúdo para citação na busca por IA. Estas táticas funcionam para os mecanismos de IA que não são do Google (ChatGPT, Claude, Perplexity, Copilot) e não prejudicam o Google AI Overviews / AI Mode.

Para a estratégia transversal, veja [SKILL.md](../SKILL.md).

---

## Páginas de produto SaaS

**Objetivo:** ser citado em consultas "O que é [categoria]?" e "Melhor [categoria]". (A citação é o objetivo realista aqui; ser *recomendado* na resposta depende do consenso fora do site: veja [citations-vs-recommendations.md](citations-vs-recommendations.md).)

**Otimize:**
- Descrição clara do produto no primeiro parágrafo (o que faz, para quem é)
- Tabelas comparativas de funcionalidades (você vs. a categoria, não só os concorrentes)
- Métricas específicas ("processa 10.000 transações/s" e não "ultrarrápido")
- Número de clientes ou prova social com números
- Transparência de preços (a IA cita páginas com preços visíveis): adicione um arquivo `/pricing.md` para que os agentes de IA analisem os seus planos sem renderizar a sua página (veja "Arquivos legíveis por máquina" na skill principal)
- Seção de FAQ respondendo às dúvidas comuns dos compradores

---

## Conteúdo de blog

**Objetivo:** ser citado como fonte com autoridade sobre os temas do seu espaço.

**Otimize:**
- Uma consulta-alvo clara por post (combine o título com a consulta)
- Definição no primeiro parágrafo para consultas "O que é"
- Dados originais, pesquisa ou citações de especialistas
- Data de "Última atualização" visível
- Bio do autor com credenciais relevantes
- Links internos para páginas de produto/funcionalidade relacionadas

---

## Páginas de comparação / alternativas

**Objetivo:** ser citado em consultas "[X] vs [Y]" e "Melhores alternativas a [X]".

**Otimize:**
- Tabelas comparativas estruturadas (não só prosa)
- Justas e equilibradas (a IA penaliza comparações obviamente enviesadas)
- Critérios específicos com notas ou pontuações
- Dados de preços e funcionalidades atualizados
- Use a skill `competitors` para montar essas páginas

---

## Páginas de setor / segmento

**Objetivo:** ser recomendado quando um prompt cita um setor ou porte de empresa ("software de e-mail marketing para e-commerce", "software de licitação para governo", "[categoria] enterprise"). Os modelos cada vez mais separam as marcas por segmento e personalizam as respostas, então uma página genérica pode perder para a página de segmento de um concorrente.

**Otimize:**
- Uma página por setor ou segmento central que você realmente atende, com fluxos de trabalho, integrações, compliance e provas de clientes específicos do setor
- Comece pelos segmentos centrais. Muitas páginas são aceitáveis se cada uma acrescentar valor real e específico do segmento; páginas em template que só trocam o nome do setor são o alvo da política de conteúdo em escala (veja a skill `programmatic-seo`)
- Combine com a linguagem de segmento usada nos seus perfis de terceiros (veja [positioning-and-consensus.md](positioning-and-consensus.md))

---

## Documentação / conteúdo de ajuda

**Objetivo:** ser citado em consultas "Como fazer [X] com [seu produto]".

**Otimize:**
- Formato passo a passo com listas numeradas
- Exemplos de código onde for relevante
- Schema markup de HowTo
- Screenshots com texto alt descritivo
- Pré-requisitos e resultados esperados claros

---

## Negócios locais / e-commerce (ênfase do Google)

Os recursos de IA do Google puxam de feeds de produtos e perfis de empresas para consultas locais e de e-commerce. Otimize:

- **Feeds do Merchant Center** mantidos em dia, com estoque, preços e atributos corretos
- **Perfil da Empresa no Google** completo, com horários, serviços, fotos, posts e perguntas e respostas respondidas
- **Avaliações**: recentes e em volume suficiente; responda às avaliações para sinalizar uma gestão ativa
- **Schema de área de atendimento** para serviços locais
- **Business Agent** (onde disponível) para engajamento conversacional com o cliente
