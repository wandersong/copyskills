# AEO multilíngue e superfícies de compras por IA

Duas extensões do fluxo central que falham de maneiras previsíveis: traduzir um plano de AEO em inglês para outros mercados e investir em superfícies de compras por IA para produtos que essas superfícies raramente mostram.

## AEO multilíngue e multimercado

O idioma da consulta muda quais fontes são citadas. A análise da Profound de 3,25 bilhões de citações em sete modelos e 14 países, usando prompts no idioma nativo, achou que o mix de citações e as taxas de fontes sociais mudaram de forma material com o idioma da consulta (Profound, abril de 2026). Os mercados de língua espanhola se pareceram entre os países, então o idioma às vezes importou mais que a geografia. As plataformas também divergiram: o Google AI Overviews recorreu a um conjunto variado de fontes sociais locais, enquanto as citações sociais do ChatGPT ficaram concentradas no Reddit. A Profound vende acompanhamento de visibilidade em IA; trate isso como pesquisa de fornecedor e valide na sua própria categoria.

### Checklist

1. **Trate idioma e país como dimensões separadas.** Espanhol no México, espanhol na Espanha e inglês no México são três configurações.
2. **Monte os prompts a partir da demanda no idioma nativo.** Use pesquisa local com clientes, termos de busca locais e falantes nativos. Não traduza a lista de prompts em inglês palavra por palavra; nomes de categoria, unidades e critérios de decisão diferem.
3. **Rode cada prompt em cada mecanismo-alvo** e classifique as fontes citadas: própria, de concorrente, editorial espontânea, institucional, social, marketplace ou diretório (taxonomia em [citations-vs-recommendations.md](citations-vs-recommendations.md)).
4. **Descubra o mercado de fontes local.** Anote que publishers, diretórios, sites de avaliação, comunidades e autoridades locais se repetem por mecanismo. Não presuma que Reddit, YouTube, LinkedIn ou um publisher global importem igualmente em todo lugar.
5. **Audite os fatos locais.** Preços e moeda, disponibilidade, políticas, afirmações legais, horários de suporte e entidades locais. Um preço local errado é um erro crítico (veja [answer-accuracy.md](answer-accuracy.md)).
6. **Separe três tipos de lacuna.** Uma lacuna de tradução significa que a página existe, mas não neste idioma. Uma lacuna de informação significa que o fato não existe em lugar nenhum localmente. Uma lacuna de entidade significa que os perfis locais descrevem você de forma inconsistente.
7. **Recomende canais locais apenas onde o mix de citações local os sustentar.**
8. **Atribua revisão por nativos e um responsável pela atualidade** a cada página localizada.
9. **Reporte cada idioma, país e mecanismo separadamente** antes de consolidar qualquer coisa.

## Superfícies de compras por IA

Os recursos de compras por IA (ChatGPT Shopping, resultados de produtos no Google AI Mode, o agente Muse da Meta e semelhantes) só valem o investimento para as categorias que de fato mostram. Nos testes da Profound, a categoria do produto foi um gatilho mais forte para o ChatGPT Shopping do que a redação de intenção de compra: os produtos físicos de consumo o ativaram com muito mais frequência do que software, serviços, viagens ou produtos financeiros (Profound, março de 2026; observacional, e a OpenAI não publicou as regras de gatilho). Verifique os requisitos atuais de merchant e de feed na documentação de cada plataforma.

### Primeiro, a checagem de adequação

Classifique a oferta antes de auditar qualquer coisa:

| Oferta | Adequação típica |
|---|---|
| Produto de consumo enviável, consumíveis | Forte; audite por completo |
| Grandes equipamentos ou veículos | Teste de forma restrita |
| Software, produtos digitais, serviços, viagens, produtos financeiros | Geralmente fraca; ponha o esforço nas recomendações comuns de IA |
| Ofertas só locais | Foque nas superfícies locais e no Perfil da Empresa |

Depois teste com prompts representativos repetidos. Cards e ofertas variam entre execuções, então um único carrossel não é um ranking.

### Auditoria de dados (quando a adequação é real)

- Título e descrição canônicos, marca e identificadores (GTIN, MPN)
- Categoria, atributos, variantes, tamanhos, cores e compatibilidade
- Imagens
- Preço, moeda, status de promoção e disponibilidade, com a rapidez com que as mudanças se propagam
- Envio, devoluções e políticas do merchant
- Avaliações e notas de clientes reais

Os agentes que compram também podem recorrer diretamente a catálogos de comércio. O Muse, por exemplo, pesquisa o catálogo de produtos da Shopify, então os dados de catálogo de um merchant da Shopify fazem parte da auditoria.

Compare o feed, a página de produto, os dados estruturados, os registros do merchant e as listagens em marketplaces para achar conflitos. Conserte os dados errados antes de qualquer trabalho editorial. Acompanhe três resultados separadamente: se o produto é incluído, se você é o merchant ou a oferta em destaque e se você aparece entre todas as ofertas.

Nunca fabrique avaliações, notas, disponibilidade nem descontos. Para os protocolos do lado dos agentes (Merchant Center, UCP), veja a seção Experiências com agentes no SKILL.md.

---

*Linhagem do framework: a checklist de mercados e a checagem de adequação de comércio são adaptadas (reexpressas e reestruturadas) das skills international-aeo-strategist e ai-commerce-readiness-auditor da Profound, licenciadas sob MIT, e dos estudos delas (março e abril de 2026), com crédito.*
