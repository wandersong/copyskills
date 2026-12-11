# Posicionamento e consenso nas respostas de IA

Os LLMs não apenas recuperam páginas. Eles guardam uma associação entre a sua marca e uma categoria, um segmento e um conjunto de pontos fortes e fracos, construída a partir de tudo o que foi escrito sobre você. Esta referência cobre como moldar essa associação e por que ela se move devagar.

Boa parte disto vem da experiência de profissionais, não de estudos controlados, principalmente de Harpreet Singh no podcast de Edward Sturm (E1182, "AEO Companies Are Selling You 2016 SEO", set/2026). As afirmações são rotuladas como anedota ou opinião quando é só isso que são.

## Conteúdo
- SEO antigo, nome novo
- O posicionamento se move devagar
- Faça todo perfil dizer a mesma coisa
- Trabalhe de trás para a frente a partir do fan-out
- Páginas de segmento e de setor
- Gerenciando os "contras" que outros escrevem
- Termos principais em que os incumbentes já foram escolhidos
- O que não copiar

---

## SEO antigo, nome novo

Muito do que é vendido como AEO é SEO tradicional: palavras-chave em URLs, FAQs, meta descriptions, páginas de solução, listicles, comunicados de imprensa. Isso ainda funciona, porque bons rankings orgânicos continuam sendo um dos melhores preditores de visibilidade em IA, principalmente nos recursos de IA do Google.

O risco é aplicá-los sem o histórico. Táticas que foram calibradas por anos (quantos FAQs, quão entupida de palavras-chave uma URL, quantas páginas quase duplicadas) são usadas em excesso quando alguém as apresenta como novas, e o resultado pode ser um ganho de curto prazo seguido de perda de tráfego orgânico (opinião de profissionais; sem dados citados).

**Como aplicar:** antes de recomendar uma tática como "para IA", pergunte se é uma tática de SEO com um modo de falha conhecido e mantenha-a dentro dos limites normais do SEO. Desconfie de estatísticas de fornecedores sem fonte ou data.

---

## O posicionamento se move devagar

Uma marca conhecida por um segmento durante anos não passa a ser conhecida por outro só porque as páginas dela mudam.

- **Reposicionamento:** uma marca de mercado médio que reescreve o site para enterprise pode perder as respostas de mercado médio antes de ganhar as de enterprise e "sumir dos LLMs por um tempo". Os prompts enterprise já estão associados aos incumbentes (anedota, um cliente).
- **Fusões e rebrands:** uma marca adquirida muitas vezes deixa de aparecer em prompts que antes dominava quando as páginas dela são absorvidas pela controladora (observação de profissionais).
- **Mercados locais e de nicho também:** em muitas categorias, os modelos "já escolheram os vencedores", e os novos entrantes começam atrás (opinião).

**Como aplicar antes de um reposicionamento, rebrand ou fusão** (uma sequência de profissionais, não um playbook testado):
1. Registre uma linha de base para os prompts do segmento antigo *e* para os do segmento-alvo.
2. Fique atento a uma queda e avise as partes interessadas de que ela pode acontecer. Isso se apoia em relatos de profissionais, não em dados controlados.
3. Mova primeiro os sinais fora do site (perfis, avaliações, imprensa, listagens de analistas, páginas de parceiros) e só depois faça a reescrita no site em etapas, em vez de trocar tudo de uma vez.
4. Mantenha as páginas que ainda vencem os prompts do segmento antigo até a nova associação aparecer no acompanhamento.

---

## Faça todo perfil dizer a mesma coisa

Os modelos buscam consenso. Os seus perfis no G2, Capterra, Gartner, Crunchbase, LinkedIn e em diretórios de parceiros devem descrever você com o mesmo segmento, categoria e diferenciais da sua página Sobre. Se você mira enterprise, esses perfis devem dizer enterprise.

- Preencha por completo os perfis gratuitos (o que você faz, para quem é, quais setores), mesmo em plataformas pelas quais você não paga.
- O texto das avaliações importa tanto quanto o texto do perfil. Os modelos leem o que os clientes dizem nessas páginas.
- É uma das mudanças mais baratas disponíveis: uma tarde de edições nos perfis que você já tem.

Combine com o playbook de geração de avaliações da skill directory-submissions.

---

## Trabalhe de trás para a frente a partir do fan-out

Extraia as consultas de fundo reais dos seus prompts-chave (o método do DevTools em [format-volatility.md](format-volatility.md)) e depois veja quais domínios elas nomeiam.

- Se a primeira rodada de fan-out do ChatGPT roda buscas `site:` no Gartner, G2 ou Capterra para a sua categoria, esses perfis são a sua prioridade, muitas vezes à frente de publicar mais uma página no seu próprio site.
- O mix difere por categoria e muda com o tempo, então confira os seus próprios prompts em vez de copiar a lista de outra pessoa. Um profissional viu o Gartner subir nos fan-outs de software financeiro e moveu o esforço de avaliações do G2 para o Gartner (anedota).

---

## Páginas de segmento e de setor

As respostas de IA são cada vez mais personalizadas e cientes de segmento: os modelos colocam as marcas em enterprise, mercado médio ou SMB e as associam a setores.

- Crie páginas para os setores ou segmentos centrais que você de fato atende ("e-mail marketing para e-commerce", "software de licitação para governo"), com especificidades reais para cada um.
- Comece pelos seus segmentos centrais. Escala não é o problema em si; páginas quase duplicadas que trocam o nome do setor sem agregar valor real são o alvo da política de conteúdo em escala do Google. Veja [content-types.md](content-types.md).

---

## Gerenciando os "contras" que outros escrevem

Afiliados e agregadores de avaliações listam um contra para cada produto para parecerem equilibrados. Descubra o que dizem sobre você.

- Se um contra listado reforça uma fraqueza conhecida que os modelos já repetem (por exemplo, implementação longa), peça ao publisher que use um contra diferente que também seja verdadeiro e menos central.
- Nunca peça que negativos sejam removidos nem afirmações falsas. O objetivo é a precisão, não uma ficha limpa.

Para reparar uma fraqueza que os modelos repetem, enfrente-a em público com especificidades: o cliente de um profissional reverteu o "a implementação demora uma eternidade" ao longo de 1,5 a 2 anos com posts do fundador sobre o processo, guias sobre prazos reais e um "4 a 8 semanas" concreto na página de implementação (anedota). Veja também a seção "recomendado contra" de [citations-vs-recommendations.md](citations-vs-recommendations.md).

---

## Termos principais em que os incumbentes já foram escolhidos

Para prompts como "melhor software de e-mail marketing", os incumbentes estão nos dados de treinamento e em todas as listas. Playbooks de profissionais (opinião, não testados):

- **Rode os dois formatos.** Uma página de solução para o termo e um listicle de guia de compra, já que os mecanismos hoje os pesam de forma diferente (veja [format-volatility.md](format-volatility.md)).
- **Amplifique a prova espontânea de terceiros.** Publique e divulgue as colocações no G2 Grid e as menções de analistas; não apenas as colecione.
- **Ocupe vários lugares na página de resultados.** Seu vídeo no YouTube, cobertura de criadores, perfis de avaliação e imprensa, não só a sua própria página. Compare os resultados do Google e do Bing, já que mecanismos diferentes recorrem a backends diferentes.
- **Ranqueie o líder com honestidade.** Em um guia "melhor X para Y", pode funcionar melhor nomear primeiro o líder da categoria e mostrar onde você vai além do que se ranquear em 1º (veja o risco do listicle autopromocional em [citations-vs-recommendations.md](citations-vs-recommendations.md)).

---

## O que não copiar

O mesmo episódio lança táticas que esta skill não recomenda:

- **Prêmios inventados ou sites de "avaliação" operados pela marca** apresentados como independentes. São menções inautênticas, e avaliações falsas ou com fonte enganosa podem violar a regra da FTC de 2024 sobre avaliações e depoimentos de consumidores (16 CFR Part 465).
- **Truques de comunicado de imprensa de efeito rápido que se esgota** (qual wire barata sindica em quais veículos). Se você usa comunicados de imprensa, confira se as páginas de destino são indexadas antes de pagar; os veículos mudam isso sem aviso.
