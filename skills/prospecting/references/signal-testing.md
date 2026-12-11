# Teste de sinais

Um sinal é uma hipótese: "quem demonstra isso vai responder mais do que quem não demonstra." Esta referência cobre como testar isso contra um controle, o que todo lead originado por sinal precisa carregar para que você possa aprender com ele depois, quanto custou encontrar cada sinal em rodadas reais e como pesquisar posts públicos e transcrições sem pôr uma citação errada na copy.

Para saber quais sinais tentar e quão frescos precisam estar, veja [signal-plays.md](signal-plays.md). Para saber qual deve ser o tamanho de cada coorte, veja [list-sizing-and-refill.md](list-sizing-and-refill.md).

## Um sinal precisa estar ligado à dor

Um sinal só ajuda quando se conecta ao problema que a oferta resolve. Caso contrário, é só uma primeira linha mais simpática. Em uma rodada, aberturas genéricas de sinal (uma menção ao sinal sem ligação com o problema) renderam 1 resposta e 1 descadastro em 27 leads contatados. Um post de vaga para uma função de marketing é um sinal para uma agência de marketing; para uma ferramenta de contabilidade, é curiosidade.

Antes de levantar um sinal, escreva uma frase: "Este sinal significa que eles provavelmente têm [problema], porque [motivo]." Se não conseguir escrevê-la, não levante o sinal.

## Divisão sinal vs controle

Para aprender se o sinal compensa o custo de levantá-lo, divida um pool de leads em dois braços que diferem apenas pelo sinal:

| | Braço do sinal | Braço de controle |
|---|---|---|
| Leads | Metade do pool, escolhida ao acaso | A outra metade |
| Primeira linha | O sinal específico, ligado ao problema | Sem linha de sinal |
| Oferta, corpo, CTA | Iguais | Iguais |
| Caixas de entrada, limites diários, janela de envio | Iguais | Iguais |

Regras:

1. **Mesmo pool, dividido 50/50 ao acaso.** Não ponha os leads de melhor aparência no braço do sinal. Ordene por uma coluna aleatória e depois alterne.
2. **Mude apenas a linha do sinal.** Se a oferta ou as caixas de entrada forem diferentes, o resultado não diz nada sobre o sinal.
3. **Registre antes do lançamento**: a métrica (respostas humanas por lead contatado, excluindo respostas automáticas e out-of-office), a data da leitura, o número de leads por braço e a menor diferença que esse tamanho consegue detectar.
4. **Diga de antemão o que o teste consegue detectar.** Braços pequenos só captam efeitos grandes. Com 19 leads por braço, o braço do sinal precisa de cerca de 5 respostas humanas contra 0 do controle para a diferença ser improvável de acaso (teste exato de Fisher bicaudal, p < 0,05). Com 80 por braço, precisa de cerca de 8 contra 1. Um teste que volta "sem diferença" nesses tamanhos significa "sem diferença grande", não "o sinal não funciona".
5. **Não leia antes da hora.** Espere a data da leitura, depois que o último follow-up teve tempo de chegar.

Vale a pena rodar um piloto com 19 leads por braço para captar um efeito grande a baixo custo. Trate qualquer coisa menor como direção e confirme na próxima onda. Para cálculo de tamanho de amostra além disso, veja a skill **ab-testing**.

## Variáveis obrigatórias do lead

Todo lead originado por sinal carrega a sua evidência como campos, definidos no upload:

| Variável | Exemplo | Regra |
|----------|---------|------|
| `project` | `acme-outbound-q4` | Obrigatória: a falta bloqueia o upload |
| `source_tool` | `x-search`, `job-board`, `podcast-index` | Obrigatória: a falta bloqueia o upload |
| `signal_name` | `hiring_marketing_role` | Obrigatória: a falta bloqueia o upload |
| `persona` | `founder_agency` | Obrigatória: a falta bloqueia o upload |
| `wave` | `w3` | Obrigatória: a falta bloqueia o upload. Mantém as reposições separáveis na leitura (veja [list-sizing-and-refill.md](list-sizing-and-refill.md)) |
| `signal_detail` | `Posted a Head of Growth role` | Obrigatória antes de o lead receber a linha do sinal |
| `signal_date` | `2026-11-12` | Obrigatória antes do envio. Um campo de data, não uma anotação, para que a defasagem possa ser checada no momento do envio contra as janelas de atualidade em [signal-plays.md](signal-plays.md) |
| `signal_url` | Link do post, da página ou do episódio | Obrigatória antes do envio. Apenas trilha de auditoria; nunca aparece na copy |
| `validation_status` | `valid`, `accept_all_resolved` | Obrigatória antes do envio. Veja [sourcing-and-enrichment.md](sourcing-and-enrichment.md) |

Um lead sem esses campos não pode ser rastreado até o sinal, então não pode entrar na leitura. Os leads do braço de controle carregam os mesmos campos, com os campos de sinal ainda preenchidos; a copy é que não os usa.

## Matriz de fontes de sinal

Preencha esta tabela apenas com rodadas reais e adicione uma linha cada vez que medir um sinal. Um custo ou taxa de acerto copiado da página de um fornecedor não pertence aqui.

| Sinal | Onde encontrar | Custo por lead | Taxa de acerto | Modos de falha |
|--------|------------------|---------------|----------|---------------|
| Posts públicos sobre o problema (X) | Busca por palavra-chave com operadores de data (`since:`, `until:`) | Bem abaixo de US$ 0,001 por chamada de busca | Ainda não medida | Posts que citam as palavras sem o problema; contas sem empresa para qualificar |
| Transcrições de podcasts sobre o problema | Busca de frases em transcrições com filtro de data; nomes dos falantes a partir dos destaques do resultado | Ainda não medido | Ainda não medida | Sem filtro de categoria, então os resultados precisam de checagem de ICP; rótulos de falantes e paráfrases podem estar errados (veja abaixo) |
| Contratação para uma função de marketing | Sites de vagas, páginas de carreiras | Ainda não medido | Ainda não medida | Vaga já preenchida; reposts de recrutadores |
| Investimento recente | Bases de investimento, press releases | Ainda não medido | Ainda não medida | Todo fornecedor enxerga; defasado após 60 dias |
| Mudança de preços no site | Capturas datadas da página de preços | Ainda não medido | Ainda não medida | Sem data da mudança sem uma cópia salva ou captura de arquivo |
| Boas avaliações, site fraco | Sites de avaliação mais o site do próprio negócio | Ainda não medido | Ainda não medida | "Fraco" é um julgamento; registre o que você checou |
| Pagando por anúncios, site fraco | Bibliotecas públicas de anúncios mais a landing page | Ainda não medido | Ainda não medida | Veja as regras de jogada de lacuna em [signal-plays.md](signal-plays.md) |
| Uma vaga local | Sites de vagas locais | Ainda não medido | Ainda não medida | Pequenos negócios repostam a mesma vaga por meses |

Achar o contato depois do sinal é um custo à parte. Medido em um conjunto de rodadas:

| Consulta | Custo | Taxa de acerto | Observação |
|--------|------|----------|------|
| E-mail corporativo a partir da URL de um perfil do LinkedIn | Cerca de 1 centavo por acerto, grátis em caso de falha | 35 de 42 perfis (83%) | O melhor custo-benefício entre as ferramentas de consulta testadas. A URL do perfil deve vir de uma fonte licenciada ou de checagem manual, não de scraping |
| E-mail corporativo a partir de nome + domínio da empresa | Por consulta | 4 de 12 (33%) | Use só quando não houver URL de perfil disponível |

Divida o custo pela taxa de acerto para comparar as consultas: o que importa é o custo por contato encontrado, não por chamada.

## Busca de frases em posts, blogs e podcasts

Quando o sinal é alguém descrevendo o problema em público:

1. **Busque o problema com as palavras do comprador**, não com o nome da sua categoria. "Nossos e-mails de onboarding não são abertos" acha mais do que "lifecycle marketing".
2. **Adicione um filtro de data** para que todo resultado esteja dentro da janela de atualidade. No X, use `since:` e `until:`. Para transcrições de podcasts, que podem não ter filtro de categoria, busque frases nas transcrições com filtro de data e pegue os nomes dos falantes dos destaques do resultado.
3. **Qualifique cada resultado contra o ICP.** Uma boa citação de fora do ICP continua sendo um skip.
4. **Verifique a citação palavra por palavra contra a fonte antes de ela entrar na copy.** Abra o post, a página ou o episódio e confira a frase exata. Em uma rodada, seis frases que eram paráfrases, e não as palavras do falante, foram pegas assim e reescritas antes do uso. Se você não conseguir conferir, descreva a ideia com as suas palavras e não a ponha entre aspas.
5. **Confirme quem disse.** Os rótulos de falantes nas transcrições às vezes estão errados, e os apresentadores parafraseiam os convidados. Confira a página do episódio.
6. **Guarde a URL em `signal_url`**, não na mensagem.

## Erros comuns

- Tratar um sinal como provado porque o braço do sinal teve uma ou duas respostas.
- Mudar a oferta entre os braços e depois dar o crédito ao sinal.
- Ler um teste de 19 por braço como "o sinal não funciona" quando ele só poderia ter detectado um efeito grande.
- Guardar a data do sinal em uma anotação de texto livre, de modo que ninguém a confira no momento do envio.
- Citar uma paráfrase como se fossem as palavras do prospect.
