# Franquias: Pacote de Teardown

Carregue este pacote quando o alvo cresce vendendo franquias: marcas de restaurantes, fitness, serviços residenciais, cuidado, educação e varejo com unidades franqueadas. As marcas de franquia operam dois funis ao mesmo tempo. O desenvolvimento de franquias vende territórios a investidores, e o marketing local enche cada unidade de clientes. A circular de oferta de franquia (franchise disclosure document) torna pública boa parte desse crescimento.

## Conteúdo
- Como reconhecer
- O que impulsiona o crescimento aqui
- Sinais a coletar
- Entrando por dentro
- Regras que limitam a cópia
- Plays que costumam se transferir
- Métricas a perguntar

---

## Como Reconhecer

- Um link "seja dono de uma franquia", "oportunidades de franquia" ou "torne-se um franqueado", muitas vezes para um site ou subdomínio separado de desenvolvimento de franquias (`franchise.`, `ownafranchise.`), encontrado pelo `teardown.mjs subdomains <domain>`.
- Um localizador de unidades com páginas por unidade (`/locations/<city>`), às vezes com telefones, horários e reviews por unidade.
- Frases "de propriedade e operação independentes" no rodapé ou nas páginas de unidades.
- Páginas de desenvolvimento de franquias com faixas de investimento, mapas de "mercados disponíveis" e cadastros em webinars ou Discovery Days.
- Plataformas de listagem local por trás das páginas de unidades, encontradas pelo `teardown.mjs stack <domain>`. Carregue também o pacote do setor da categoria da marca.

## O Que Impulsiona o Crescimento Aqui

- **Dois funis, dois compradores.** Investidores compram territórios; consumidores compram o serviço. O crescimento de unidades vem do funil de desenvolvimento. A receita por unidade vem do marketing e da operação locais. Leia os dois.
- **Assinado não é aberto.** As marcas anunciam unidades vendidas, mas o pipeline de desenvolvimento (assinadas, mas não abertas) pode travar ou fracassar. Aberturas, fechamentos e transferências contam a história real.
- **Brokers e portais impulsionam o desenvolvimento.** Brokers e redes de consultores de franquias, portais de franquias e feiras enviam muitos leads de investidores, geralmente por uma taxa em cada venda.
- **Fundos da marca pagam o marketing.** Os franqueados contribuem para um fundo da marca e muitas vezes precisam gastar um valor definido localmente. Esse fundo decide a publicidade nacional, e o gasto local varia por franqueado.
- **A economia da unidade vende franquias.** Os números de desempenho financeiro, quando a marca os publica, são o principal argumento de vendas. Qualquer alegação desse tipo, onde quer que apareça, deve ter uma base razoável e constar no Item 19 da circular.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Franchise disclosure documents | Bases estaduais gratuitas: a busca de franquias do Wisconsin DFI, a busca de franquias do California DFPI, a busca de FDDs de Minnesota e a busca multiestadual da NASAA | O registro oficial: taxas, investimento, número de unidades e desempenho financeiro, por ano |
| ★ Tabelas de unidades do Item 20 | Item 20 do FDD de cada ano | Aberturas, fechamentos, rescisões, transferências e aberturas projetadas para três anos: a verdadeira curva de crescimento; adicione cada ano ao moves.csv |
| ★ Desempenho financeiro do Item 19 | Item 19, se a marca o incluir | Receita média ou mediana por unidade, que a marca usa para vender franquias; compare entre os anos |
| Taxas e obrigações de marketing | Itens 5, 6, 7 e 11 | Taxa inicial, royalty, fundo da marca e exigências de publicidade local e investimento inicial; mudanças são movimentos |
| ★ Dados de empréstimos da SBA | Dados FOIA SBA 7(a) e 504 em data.sba.gov, que incluem códigos de franquias | Volume de empréstimos por marca e ano, uma conferência de quantas unidades realmente foram financiadas |
| Número de unidades ao longo do tempo | Capturas do Wayback do localizador; `teardown.mjs sitemap-growth <domain>` | Crescimento público de unidades entre os anos do FDD |
| Marketing de desenvolvimento de franquias | O site de desenvolvimento, webinars, Discovery Days, `teardown.mjs sc-ads <name> --domain <domain>` | Como vendem a investidores e quais mercados impulsionam |
| Presença em brokers e portais | Portais de franquias, rankings de franquias e listagens em redes de brokers | Quais canais de desenvolvimento eles pagam |
| Sistema de marketing local | Páginas de unidades, contas sociais por unidade, anúncios locais nas bibliotecas de anúncios | O quanto do marketing local é centralizado vs. deixado a cargo dos franqueados |
| Reviews e sentimento dos franqueados | Fóruns de franqueados, cobertura de imprensa e processos judiciais | Saúde dos franqueados, um sinal antecedente de fechamentos |
| Reviews de consumidores por unidade | API oficial do Places ou leitura manual em várias unidades | Consistência entre unidades e quais unidades têm desempenho abaixo |
| Mudanças de controle acionário | Press releases, `teardown.mjs filings <company>` para franqueadores de capital aberto e suas controladoras | Controle por private equity e plataformas multimarca |

## Entrando por Dentro

- **Solicite informações de franquia apenas se o usuário estiver de fato explorando a compra de uma franquia.** Uma consulta de desenvolvimento vai para um time de vendas e, muitas vezes, para um broker. Se o usuário não é um franqueado em potencial, use o FDD público, as páginas de desenvolvimento e os webinars que não exigem uma ligação de vendas.
- Com aprovação e interesse genuíno: inscreva-se no webinar para investidores ou no Discovery Day sob o nome real do usuário e depois registre a sequência de follow-up, as perguntas de qualificação e a rapidez com que avançam para o FDD.
- **Não contate franqueados listados no Item 20 para pesquisa.** Compradores em potencial ligam para eles em sua due diligence; um teardown não deve usar essa lista para abordagem.
- Para o lado do consumidor, as verificações de primeira mão do pacote da categoria se aplicam a uma única unidade.

## Regras que Limitam a Cópia

- **FTC Franchise Rule:** o franqueador deve entregar o FDD pelo menos 14 dias corridos antes de o comprador assinar ou pagar. Alegações de desempenho financeiro só são permitidas se estiverem no Item 19, então as alegações de ganhos de um concorrente em anúncios podem não ser permitidas para o usuário.
- **Registro estadual:** cerca de uma dúzia de estados, incluindo Califórnia, Illinois, Maryland, Minnesota, Nova York, Virgínia, Washington e Wisconsin, exigem registro antes de oferecer franquias, e alguns exigem que os anúncios de venda de franquias sejam protocolados antes do uso.
- **Orientação da FTC de julho de 2024:** os franqueadores não podem cobrar taxas que não tenham sido divulgadas no FDD, e cláusulas que impedem franqueados de falar com reguladores são tratadas como práticas desleais.
- **Brokers:** alguns estados exigem que brokers ou vendedores de franquias se registrem. Confira antes de pagar por vendas originadas por brokers.
- **Lado do consumidor:** valem as regras do próprio setor da categoria (saúde, alimentos, serviços residenciais), e os anúncios locais dos franqueados ainda seguem os padrões da marca e os legais.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Sistema de páginas de unidades com conteúdo e reviews por unidade | **programmatic-seo**, **schema** |
| Programa de webinars para investidores e Discovery Days | **events**, **emails** |
| Site de desenvolvimento de franquias construído em torno da economia da unidade | **copywriting**, **cro** |
| Playbook e templates de marketing local para franqueados | **marketing-plan**, **ad-creative** |
| Canal de brokers e portais com custo por venda rastreado | **revops**, **attribution** |
| Programa de indicação de franqueados para novos donos | **referrals** |
| Programa de consistência de reviews entre unidades | **referrals**, **social** |

## Métricas a Perguntar

- **Crescimento líquido de unidades:** aberturas menos fechamentos e rescisões por ano.
- **Pipeline de assinadas e não abertas:** unidades vendidas que não abriram e há quanto tempo esperam.
- **Volume médio por unidade:** receita por unidade e sua dispersão entre as unidades.
- **Custo por venda de franquia:** marketing de desenvolvimento e taxas de brokers por contrato assinado.
- **Taxa de lead para contrato assinado:** para leads de investidores, por origem.
- **Crescimento das vendas nas mesmas lojas:** crescimento da receita das unidades existentes.
- **Rotatividade de franqueados:** transferências e rescisões como parcela das unidades.
