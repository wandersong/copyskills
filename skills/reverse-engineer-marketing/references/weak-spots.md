# Onde Eles São Fracos

Copiar o que funcionou é metade de um teardown. A outra metade é descobrir onde o alvo está perdendo: do que os clientes dele reclamam, o que ele parou de fazer e quais compradores ele ignora. Esses gaps são onde o usuário pode ganhar sem gastar mais do que ele.

## Conteúdo
- Fontes de fraqueza
- Garimpar reclamações
- Ler o padrão
- Transformar pontos fracos em plays
- Regras para usar pontos fracos

---

## Fontes de Fraqueza

| Fraqueza | Onde encontrar | Comando ou ferramenta |
|---|---|---|
| **O que os clientes odeiam** | Reviews de 1-2 estrelas em lojas de apps | `teardown.mjs reviews "<app>" --domain <domain>` |
| | G2, Capterra, Trustpilot, Google Play | Exporte com uma ferramenta de scraping ou a API da plataforma para `date,rating,title,text`, depois `reviews --from file.csv` |
| | Threads no Reddit e no Hacker News | `site:reddit.com "<company>" (slow OR expensive OR switched OR alternative)`; busca no Reddit via ScrapeCreators ou Apify |
| | Setores regulados | Reclamações da `cfpb` (finanças), reclamações em conselhos estaduais de licenciamento (serviços locais), BBB |
| **Por que as pessoas saem** | Posts de "mudei da X" e "alternativa à X", guias de migração, ferramentas de importação dos concorrentes | Busque `"switched from <company>"`, `"<company> alternative"`, `"migrate from <company>"` |
| **Onde o suporte quebra** | Etapa 3: tempo de resposta a uma pergunta ao suporte, becos sem saída do chatbot, quanto tempo leva o fluxo de cancelamento | Entre por dentro, com aprovação |
| **Dor com preço** | Aumentos de preço vistos no `history`, reclamações de preço nas reviews, planos removidos | `teardown.mjs history <url>/pricing` |
| **Busca que eles abandonaram** | Famílias de páginas que encolheram ou sumiram, palavras-chave em que o ranking deles caiu | `sitemap-growth`; as palavras-chave perdidas do domínio na ferramenta de SEO |
| **Mercados que deixaram ou ignoram** | Idiomas removidos do sitemap, países sem vagas ou páginas, segmentos sem landing page | `site`, `sitemap-growth`, `jobs` |
| **Produto desacelerando** | Cadência do changelog que caiu, uma parcela menor de contratações em engenharia | O changelog por mês; `jobs` por função, comparado a uma página de carreiras arquivada |
| **Respostas de IA fracas** | Prompts em que eles não aparecem, aparecem com o nome do usuário ou são descritos de forma errada | O rastreador de prompts da etapa 2 |
| **Parceiros insatisfeitos** | Listagens de integração com notas baixas, parceiros que as removeram | Listagens em marketplaces (Zapier, Shopify, Slack, HubSpot, Salesforce) |

## Garimpar Reclamações

1. Puxe reviews de pelo menos duas fontes, das mais novas para as mais antigas, e anote o intervalo de datas de cada uma.
2. Rode `reviews` em cada uma. `complaint_terms` lista as palavras e frases que aparecem em uma parcela maior das reviews de 1-2 estrelas do que das de 4-5 estrelas. `by_month` mostra se a parcela de notas baixas está subindo.
3. Leia as reviews de `recent_low` por inteiro. Agrupe em temas com as suas próprias palavras: preço, funcionalidade ausente, bugs depois de uma atualização, suporte, cobrança, onboarding, desempenho.
4. Para cada tema, registre a contagem, a parcela das reviews baixas, o primeiro mês em que aparece e duas citações curtas com links.
5. Verifique se um aumento nas reclamações coincide com um movimento datado (uma mudança de preço vista no `history`, um redesign visto no `hero`, um grande lançamento no changelog). Adicione o pico ao `moves.csv` como `kind: review-spike`.

Um tema precisa de pelo menos cinco reviews baixas, de mais de um mês, para valer. Uma thread barulhenta é uma anedota.

## Ler o Padrão

- **Reclamações sobre uma mudança recente** (um redesign, um aumento de preço, um plano gratuito removido) são as mais aproveitáveis: os clientes insatisfeitos ainda estão decidindo se vão sair.
- **Reclamações que nunca mudam** (suporte lento por três anos) são estruturais. O alvo decidiu não corrigi-las, o que as torna um ângulo duradouro.
- **Reclamações que vêm com o crescimento** (quedas, tempo de espera no suporte) podem significar que o alvo está ganhando. Leia-as ao lado da curva de tráfego antes de chamá-las de fraqueza.
- **Elogios em reviews de nota baixa** ("amo o produto, mas o preço dobrou") mostram o que não atacar.
- **Quem reclama** importa mais do que quantos: reclamações do segmento que o usuário atende pesam mais do que o resto.

## Transformar Pontos Fracos em Plays

| Ponto fraco | Play | Skill |
|---|---|---|
| Um tema de reclamação que o usuário resolve | Página "Alternativa à X para [o segmento que reclama]" com a diferença específica | **competitors** |
| Dor com preço depois de um aumento | Uma oferta de migração ou ajuda para migrar do plano deles | **offers**, **pricing** |
| Clientes saindo por uma funcionalidade ausente | Posicionamento que abre com essa funcionalidade | **product-marketing**, **copywriting** |
| Buscas por "alternativa à [marca deles]" e "[marca deles] [problema]" | Anúncios de busca e páginas de comparação nessas consultas, dentro das regras de marca registrada | **ads**, **competitors** |
| Reclamações de suporte ou onboarding | Promessas de onboarding e suporte no funil, depois prova nas reviews | **onboarding**, **cro** |
| Famílias de busca que eles abandonaram | Construir a família de páginas que eles largaram, se a demanda de busca ainda existir | **programmatic-seo**, **content-strategy** |
| Mercados que eles deixaram | Páginas ou campanhas localizadas para esse mercado | **site-architecture**, **launch** |
| Respostas de IA fracas ou erradas sobre eles | Conteúdo que responde a esses prompts com a evidência do usuário | **ai-seo** |
| Objeções de vendas que o alvo não consegue responder | Um battle card para o time de vendas do usuário | **sales-enablement** |
| Voz do cliente a partir das reviews deles | Prompts de entrevista e pesquisa usando as palavras dos próprios reclamantes | **customer-research** |

## Regras para Usar Pontos Fracos

- **Ataque o gap, não a empresa.** Escreva sobre o que o usuário faz melhor, com a evidência. Não publique as reclamações dos clientes deles como se fossem achados do usuário.
- **Toda afirmação comparativa deve ser verdadeira, atual e comprovável.** A publicidade comparativa é lícita nos EUA e na UE apenas quando é precisa e não enganosa. Date cada afirmação e guarde a fonte. Consulte um advogado antes de citar um concorrente em anúncios pagos.- **Marcas registradas:** dar lance no nome da marca de um concorrente é permitido em muitos mercados, mas usar a marca registrada deles no texto do anúncio muitas vezes não é. Confira a política de marcas de cada plataforma de anúncios.
- **Sem dados pessoais:** cite reviews sem o nome ou o perfil do autor e nunca contate autores de reviews com base em uma reclamação.
- **Reconfira antes de publicar.** Uma fraqueza do ano passado pode ter sido corrigida. Rode `reviews` de novo e reconfira os preços antes de qualquer página ou anúncio entrar no ar.
