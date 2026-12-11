# A Página de Revisão de Criativos

Uma página web compartilhável e autocontida que apresenta conceitos de anúncio gerados para um cliente ou stakeholder **revisar e escolher**: a evolução visual do `INDEX.md`. Enquanto as saídas em markdown são feitas para o operador, a página de revisão é feita para quem aprova o investimento: mostra cada conceito como um mockup de plataforma no feed, divide carrosséis em um storyboard quadro a quadro rotulado, permite alternar entre variações de copy e informa o que está embasado em ativos reais.

O template está em [assets/creative-review-template.html](../assets/creative-review-template.html). É um arquivo único: CSS e JS inline, sem build, sem dependências, sem rede. Abra localmente, hospede em qualquer host estático (Vercel/Netlify/GitHub Pages) ou entregue o arquivo `.html` diretamente.

## Quando produzir uma

- **Apresentar um lote para aprovação**: depois da geração do Modo 1 ou do Modo 3, empacote os melhores conceitos numa página de revisão no lugar do `INDEX.md` (ou junto com ele). Escolher 5 entre 50 é uma decisão *visual*; um cliente não deveria ter que ler markdown para tomá-la.
- **Propor uma parceria whitelist / co-branded**: o formato para o qual o padrão original foi criado: mostre ao parceiro exatamente como o anúncio fica sob cada handle, com a mecânica de rollout explicada.
- **Revisão mensal do conjunto** (Modo 4): renderize os conceitos do conjunto para que a decisão sobre o estado da conta e a escolha aconteçam a partir de um único link.

Não produza uma para um ajuste de headline isolado nem para uma checagem interna rápida: a saída em markdown é mais rápida. Recorra à página de revisão quando uma pessoa que não é você precisar escolher.

## Como ela é construída

O template renderiza tudo a partir de um bloco JSON no topo do arquivo: `<script type="application/json" id="review-data">`. Preencha-o com seus conceitos gerados e todo o resto é renderizado: abas, prévias, storyboard, painel de copy. Você não edita o código de renderização abaixo do bloco de dados. O modelo anotado abaixo é mostrado com comentários `//` para facilitar a leitura; **o arquivo em si é JSON estrito**: sem comentários, sem vírgulas finais (veja "Preenchendo os dados com segurança").

### Modelo de dados

```jsonc
{
  project: {
    brand: "Truvani",              // obrigatório
    agency: "Light Labs",          // opcional: adiciona a linha de co-marca + o handle padrão de reserva (rótulo/iniciais do parceiro)
    date: "2026-07-12",            // opcional
    note: "contexto em uma linha"  // opcional
  },
  platforms: ["instagram", "facebook"],   // prévias a oferecer; a primeira é a padrão. Suportadas: instagram, facebook
  concepts: [                              // cada conceito é um ÂNGULO estratégico (veja SKILL.md "Defina Seus Ângulos")
    {
      name: "Prova de Metais Pesados",     // obrigatório: o nome do ângulo
      tagline: "Herói lifestyle, depois os resultados do laboratório",   // uma linha, o que torna este conceito distinto
      handles: [                            // opcional. 1 item = post normal; 2 = alternância de handle whitelist
        { name: "truvani", partner: "Paid partnership with lightlabs", initials: "TV" },
        { name: "Light Labs", partner: "Paid partnership with truvani", initials: "LL" }
      ],
      frames: [                             // 1 quadro = anúncio único; vários = storyboard de carrossel
        {
          label: "Gancho",                  // a função do quadro no arco narrativo
          prompt: "Pacote do produto como herói sobre rosa suave, sobreposição de renda dourada",  // descrição da imagem (exibida como placeholder se não houver imagem)
          image: "images/heavy-metal-01.png",   // opcional: caminho local/URL de arquivo ou data URI; omita para conceitos só de texto
          headline: "Finalmente, uma proteína vegetal testada por laboratório independente para metais pesados.",  // sobreposição opcional por quadro
          headlineTheme: "dark"             // opcional: "dark" (padrão, texto branco) ou "light" (texto escuro sobre imagem clara)
        }
        // … um objeto por quadro
      ],
      headlines: [                          // variações selecionáveis; a escolhida se sobrepõe ao quadro 1 na prévia
        "Finalmente, uma proteína vegetal testada por laboratório independente para metais pesados.",
        "Testamos nossa proteína para metais pesados. Veja o que um laboratório independente encontrou.",
        "A maioria das proteínas em pó nunca é testada para metais pesados. A nossa é."
      ],
      primaryText: "A legenda / o texto do corpo.",
      likes: "6,240",                       // opcional: contagem de curtidas do Instagram; omita e nenhuma contagem é exibida
      destination: { url: "shop.truvani.com", cta: "Shop now", offer: "72% OFF Protein Starter Kit" },
      rollout: {                            // opcional: a mecânica de como roda (whitelist, plano de lançamento)
        title: "Como o whitelist funciona",
        steps: ["passo 1", "passo 2", "…"]
      },
      grounding: "O que neste conceito é real: a divulgação obrigatória. Veja abaixo."
    }
    // … de 2 a 4 conceitos é o ponto ideal; mais do que isso e as abas deixam de ser uma decisão
  ]
}
```

### O storyboard de quadros = um arco narrativo de carrossel

Os `frames` de um conceito são o seu storyboard. Rotule cada quadro pela *função que ele cumpre*, não pelo conteúdo: `Gancho`, `O problema`, `Os resultados`, `O pedido`. É o mesmo raciocínio de arco narrativo dos frameworks de carrossel: um conceito guiado por prova é literalmente Gancho → Problema → Mecanismo → Resultados → Contexto → Pedido. Para os cinco arcos reutilizáveis de carrossel (Value-Stack, Problem-Proof, Hack List, Rant Callout, Demo Walkthrough), veja `carousel-frameworks.md` na skill **social** e escolha o arco que combina com o ângulo antes de escrever os quadros.

### Imagens vs. placeholders

Todo quadro é renderizado de uma de duas formas:
- **`image` informada**: o criativo real (da pasta `images/` do Modo 3 ou de um data URI) preenche o quadro.
- **`image` omitida**: um placeholder estilizado mostra o `label` + o `prompt` do quadro. É o estado previsto para conceitos que têm copy + prompt de imagem, mas ainda não foram renderizados em imagem: a página de revisão é útil *antes* de as imagens existirem e continua útil conforme elas são preenchidas.

URLs de imagem remotas e relativas ao protocolo são bloqueadas, inclusive grafias de URL que o navegador normaliza. Baixe os ativos criativos autorizados para a pasta local `images/` e mantenha os caminhos relativos ao hospedar ou compartilhar; ativos relativos hospedados ainda carregam a partir daquele host. Essa restrição se aplica às fontes de imagem fornecidas, não é um sandbox contra edições arbitrárias no HTML nem uma garantia sobre o servidor de hospedagem.

Pode enviar páginas de revisão com placeholders sem receio; eles comunicam o conceito. Troque por imagens conforme forem geradas.

## Embasamento: o bloco de divulgação é obrigatório

Todo conceito deve ter uma linha `grounding`, e ela deve ser verdadeira. É a mesma regra do corpus de Insumos Embasados, apresentada ao cliente: diga exatamente o que é real (qual painel de laboratório, qual avaliação, qual fotografia de produto) e, por omissão, o que é ilustrativo. A linha do padrão original é o modelo: *"Os resultados são o painel real da Light Labs da Truvani (Baunilha, testado em 13 de nov. de 2025). As imagens são a fotografia de produto e de lifestyle da própria Truvani."*

Nunca apresente estatísticas inventadas, resultados de testes fabricados ou imagens de banco como se fossem da marca. Se a prova de um conceito ainda não é real, a linha de embasamento diz isso ("Os resultados exibidos são ilustrativos, aguardando o painel do laboratório"): uma página de revisão que disfarça ficção de fato é pior do que nenhuma página de revisão.

## Preenchendo os dados com segurança

Os `DATA` ficam num bloco `<script type="application/json" id="review-data">`: são dados inertes (interpretados com `JSON.parse`), não código executável, então um valor nunca pode rodar como script. Duas regras ao escrevê-los:

- **Apenas JSON válido**: chaves e strings entre aspas duplas, sem comentários, sem vírgulas finais. (A página mostra um banner de erro claro se o JSON estiver malformado, então um erro de digitação falha de forma visível, não silenciosa.)
- **Escape `<` como `<` em todo valor de texto.** Um valor que contenha literalmente `</script>` fecharia o bloco de dados antes da hora. Como agentes escrevem o JSON, aplique esse escape mecanicamente a todos os valores de string. Todos os valores são escapados como HTML novamente na renderização, então isso é defesa em profundidade, mas o escape na origem é o que importa: faça-o.

## Produzindo e entregando

1. Copie `assets/creative-review-template.html` para a pasta de saída do lote como `review.html` (por exemplo, `outputs/YYYY-MM-DD/review.html`).
2. Substitua o objeto `DATA` pelo projeto real: conceitos, quadros, copy, embasamento. Preencha os caminhos de `image` dos quadros que você já renderizou (mantenha-os relativos ao arquivo html para que a pasta continue portátil).
3. Verifique se renderiza: abra no navegador, clique em todas as abas de conceito, nas duas alternâncias de plataforma e de handle, e em cada quadro do storyboard.
4. Entregue: repasse a pasta (html + `images/`) ou hospede. Para um link de cliente, `vercel deploy` ou qualquer host estático serve: é uma página única com ativos locais.

Mantenha a página de revisão ao lado das saídas em markdown, não no lugar delas: o `INDEX.md` e os arquivos por conceito continuam sendo o registro do operador e a trilha de auditoria do embasamento; o `review.html` é a superfície de aprovação construída por cima.

## Erros comuns

- **Conceitos demais**: de 2 a 4 abas é uma decisão; 10 é um cardápio que ninguém termina. Faça a curadoria antes de apresentar.
- **Quadros sem rótulo ou rotulados pelo conteúdo**: rotule pela função narrativa (`A prova`), não pelo que aparece na imagem (`Print da tabela`).
- **Embasamento ausente ou desonesto**: todo conceito informa o que é real; prova ilustrativa é rotulada como ilustrativa.
- **Editar o código de renderização**: tudo é orientado por dados; se algo não aparece, é um campo de `DATA`, não o JS.
- **Caminhos de imagem absolutos**: mantenha os caminhos de imagem relativos para que a pasta de saída possa ser compactada, movida ou hospedada intacta.
