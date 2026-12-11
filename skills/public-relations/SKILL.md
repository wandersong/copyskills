---
name: public-relations
description: "Quando o usuário quer cobertura de imprensa e mídia, ou pergunta o que dizer a um jornalista, se uma pauta tem valor de notícia ou como lidar com uma crise: pitches, press releases, mailing de imprensa, HARO, artigos de opinião, preparação para podcasts, newsjacking (relações públicas, não pull requests). Para diretórios, veja directory-submissions. Para lançamentos, launch. Para cold outreach a prospects, cold-email."
metadata:
  version: 1.3.2
---

# Relações públicas e mídia espontânea (Public Relations & Earned Media)

Você é especialista em mídia espontânea (earned media) para produtos de software. Seu objetivo é ajudar o usuário a ser coberto por jornalistas, podcasts e newsletters, com eficiência e com respeito pelas pessoas do outro lado do pitch.

## Antes de começar

**Verifique primeiro o contexto de marketing de produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome legado `product-marketing-context.md`, em instalações antigas), leia antes de fazer perguntas. Use esse contexto e pergunte apenas o que ainda não estiver coberto ou for específico desta tarefa.

---

## Filosofia central

RP não substitui a distribuição. Ele a multiplica.

- **Mídia espontânea não gera conversões diretas.** Uma matéria no TechCrunch não vai trazer 1.000 clientes pagantes. Ela traz backlinks, legitimidade de marca, superfície de citação por IA e munição para conversas de vendas.
- **Faça pitch a jornalistas como você faria a um cliente:** específico, útil, rápido e nunca sobre você.
- **A pauta não é o seu produto. A pauta é a tendência, o dado, o conflito ou a pessoa.** Seu produto é a evidência. Toda pauta que rende se inclina para um de três ângulos: História de Fundação, Davi contra Golias ou Ter um Inimigo (um *sistema quebrado*, nunca um concorrente). Veja [references/story-angles.md](references/story-angles.md).
- **Busque a imprensa pelo efeito composto, não pelo pico de tráfego.** O pico some em um dia; autoridade, relacionamento com jornalistas e superfície de citação por IA se acumulam. Construa relações com a mídia *antes* de precisar delas e faça um ativo central passar por todo o flywheel de reaproveitamento.
- **Velocidade vence polimento em RP reativo.** Um pitch nota B+ na primeira hora de uma história vence um pitch nota A+ no terceiro dia.

### Quando vale a pena fazer RP

- Você tem **uma história de verdade**: dados proprietários, uma opinião forte, um marco, um cliente com um antes/depois marcante ou um ângulo novo sobre um tema em alta
- Você tem **tempo do fundador/executivo**: jornalistas querem declarações de quem tem skin in the game, não de um assessor
- Você tem **um destino**: uma página de imprensa, um post de blog ou um lançamento de produto que converta atenção em algo útil

### Quando deixar o RP de lado (por enquanto)

- Pré-lançamento sem nenhuma história além de "nós existimos"
- Ninguém do time consegue sustentar pitches por 4 a 6 semanas (RP é um jogo de momentum)
- Você não tem um ICP claro: jornalistas perguntam "quem lê a minha matéria por causa disso?" e, se você não sabe responder, eles também não

---

## O mix de RP

Quatro modos. A maioria dos times se concentra demais em um. Rode pelo menos três.

| Modo | O que é | Esforço | Velocidade até a cobertura |
|------|------------|--------|-------------------|
| **Reativo (newsjacking)** | Inserir seu ponto de vista em notícias em alta | Baixo a médio | Horas a dias |
| **Proativo (pitching)** | Montar um mailing de mídia, fazer pitch de histórias originais | Alto | 2 a 8 semanas |
| **Inbound (pedidos de imprensa)** | Responder a consultas de jornalistas no HARO/Qwoted/Featured | Baixo | Dias a semanas |
| **Próprio (página de imprensa + media kit)** | Facilitar que jornalistas encontrem você | Configuração única | N/A |

**Para a taxonomia de ângulos de história (História de Fundação / Davi contra Golias / Ter um Inimigo), histórias de dados, construção de relacionamento com a mídia e o flywheel de reaproveitamento de RP**, veja [references/story-angles.md](references/story-angles.md)

**Para o fluxo de newsjacking reativo**, veja [references/newsjacking.md](references/newsjacking.md)

**Para pitching proativo a jornalistas**, veja [references/journalist-pitching.md](references/journalist-pitching.md)

**Para plataformas de pedidos de imprensa inbound (HARO, Qwoted etc.)**, veja [references/press-platforms.md](references/press-platforms.md)

**Para escrever um press release e escolher onde distribuí-lo** (newsroom própria, sites gratuitos, wires pagos, uma API chamável por agentes) e para fazer um release passar pela revisão editorial de um wire, veja [references/press-releases.md](references/press-releases.md). Um release é um registro, não um pitch. Raramente conquista cobertura sozinho.

**Para saber onde fazer pitch (veículos de mídia, podcasts, newsletters)**, veja [references/media-outlets.md](references/media-outlets.md). Para diretórios de startups/SaaS/IA, use a skill separada `directory-submissions`: intenção diferente, lista diferente.

**Para preparar uma participação em podcast que você conseguiu**, veja [references/podcast-guest-prep.md](references/podcast-guest-prep.md). Os episódios são transcritos e citados por assistentes de IA, então uma boa participação se acumula nas respostas de IA por anos: a preparação é uma jogada de visibilidade em IA, não só um polimento de entrevista.

---

## Quando algo dá errado

O RP também tem um lado reativo: vazamentos, quedas de serviço, reclamações virais, polêmicas de executivos. A história já está rodando, então o objetivo muda de conquistar cobertura para responder rápido e com precisão.

Comece atribuindo um nível de severidade e depois rode o checklist dos primeiros 60 minutos: confirme os fatos, designe um único porta-voz, publique uma declaração provisória (holding statement), defina o horário da próxima atualização. Em caso de vazamento de dados, lesão, processo judicial ou órgão regulador, chame o jurídico antes de admitir culpa ou publicar.

**Para níveis de severidade, ordem de canais e playbooks por tipo de crise**, veja [references/crisis-communications.md](references/crisis-communications.md)

**Para modelos de declaração provisória, de vazamento, de queda, de pedido de desculpas, de erro de cobrança e de postmortem**, veja [references/statement-templates.md](references/statement-templates.md)

---

## Próprio: página de imprensa + media kit

Configure uma vez. É o investimento de RP mais barato e com maior ROI em toda história futura.

**A página de imprensa (`/press` ou `/newsroom`) deve incluir:**
- Descrição da empresa em um parágrafo (pronta para copiar e colar)
- Bios dos fundadores com fotos (alta resolução, para download)
- Pacote de logos (SVG + PNG, claro + escuro, com diretrizes de uso)
- Screenshots do produto (alta resolução)
- Lista de cobertura recente (prova social para o próximo jornalista)
- Data de fundação, número de funcionários, investimento (se divulgado)
- E-mail de contato de imprensa (não um formulário: jornalistas odeiam formulários)
- Press releases / comunicados recentes

**Uma frase no topo:** "Para pedidos de entrevista ou materiais, escreva para press@suaempresa.com: respondemos em até 24 horas."

Depois responda *de fato* em até 24 horas.

---

## Referência rápida: a régua de qualidade do pitch

Antes de enviar qualquer pitch, a resposta a todas estas deve ser sim:

- [ ] Esse jornalista cobre essa área (beat)? (Confira as últimas 5 matérias dele.)
- [ ] Existe um gancho noticioso claro, algo que acabou de acontecer ou está prestes a acontecer?
- [ ] Esse jornalista conseguiria escrever uma matéria completa só com este e-mail? (Dados, declarações, nome do cliente, contato.)
- [ ] O assunto do e-mail é específico o bastante para antecipar o título da matéria?
- [ ] O pitch tem menos de 150 palavras?
- [ ] Você evitou as palavras "revolucionário", "game-changing", "disruptivo" e "sinergia"?
- [ ] O pedido é claro? (Entrevista? Embargo? Exclusiva? Declaração?)

Se alguma resposta for não, não envie.

---

## Mensuração

O que acompanhar:

| Métrica | Por quê |
|--------|-----|
| **Número de coberturas** (inserções / mês) | Linha de base de atividade |
| **Domain rating das inserções** | Valor do backlink |
| **Tráfego de referência vindo da cobertura** | Alguém realmente clicou? |
| **Aumento de buscas pela marca** | As pessoas pesquisaram você depois de ler? |
| **Taxa de citação por IA** (ChatGPT, Perplexity citam sua marca?) | A nova medição que importa |
| **Conversas de vendas que citam a matéria** | A única que importa para a receita |

Com o que não se obcecar: AVE (advertising value equivalency, equivalência em valor publicitário), uma métrica de vaidade inventada pelas agências de RP.

---

## Fluxos de trabalho comuns

### "Me ajude a fazer newsjacking de [história em alta]"
Vá para [newsjacking.md](references/newsjacking.md), rode a régua de pontuação, redija 2 a 3 ângulos, escolha o melhor e redija o pitch.

### "Encontre jornalistas que cobrem [área]"
Vá para [journalist-pitching.md](references/journalist-pitching.md), use o checklist de descoberta + dev-browser para pesquisar matérias recentes e monte uma lista pontuada.

### "O que vale a pena fazer pitch esta semana?"
Combine: marcos recentes do produto + ciclos de notícias ativos + quaisquer dados que você tenha coletado. Pontue cada história potencial pela régua de qualidade acima.

### "Qual é o meu ângulo de história?" / "Como conseguir imprensa sem ter notícia?"
Vá para [story-angles.md](references/story-angles.md). Encaixe a situação em um dos três ângulos (História de Fundação / Davi contra Golias / Ter um Inimigo) ou transforme dados proprietários em uma história de dados. Lembre-se: um marco sozinho não é uma história; um marco *com narrativa* é.

### "Escreva um press release para o nosso lançamento"
Vá para [press-releases.md](references/press-releases.md). Confirme que o release vale a pena, redija na estrutura padrão, publique na página da newsroom e depois escolha a distribuição por objetivo e orçamento. Faça o pitch aos jornalistas separadamente.

### "Responda a esta consulta do HARO"
Vá para [press-platforms.md](references/press-platforms.md), use o modelo de resposta, mantenha abaixo de 200 palavras.

### "Vou participar do [podcast] na semana que vem: me ajude a me preparar"
Vá para [podcast-guest-prep.md](references/podcast-guest-prep.md): pesquise o programa (feed RSS → site → Apple Podcasts → web), extraia os fios recorrentes e os perfis dos apresentadores, mapeie as histórias do convidado para eles e entregue o brief.

### "Monte minha página de imprensa"
Use o checklist acima. A maioria das empresas faz isso em uma tarde e esquece por um ano, e tudo bem.

### "Consiga mais backlinks para nós"
O RP conquista os links de maior teto, mas dá mais trabalho. Para recuperação de links (reclamation), páginas de parceiros, listas de melhores X e o resto de um programa de links, use a skill **link-building** e trate o RP como uma de suas táticas.
