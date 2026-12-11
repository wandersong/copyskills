# Funnel Hack

O modo Funnel Hack por completo: compre do alvo como um cliente compraria e mapeie cada passo, do primeiro anúncio ao último follow-up. Ele estende o [go-inside.md](go-inside.md), e todas as regras de lá valem: o usuário aprova cada ação, a identidade real do usuário e uma caixa de entrada dedicada no domínio dele.

## Conteúdo
- Antes de comprar
- Mapear o caminho do dinheiro
- Descobrir os testes deles
- Ler a busca paga deles
- Montar o swipe file
- A entrega do mapa do funil

---

## Antes de Comprar

- **Defina um orçamento com o usuário** antes da primeira compra: o total, os produtos e se vai aceitar upsells. Toda compra precisa de um sim explícito com o valor.
- **Compre para ficar.** Peça reembolso apenas conforme a política publicada do vendedor e por um motivo real. Não planeje compras em torno de reembolsos.
- **Use o meio de pagamento e o nome do usuário.** Nada de cartões virtuais em nomes inventados.
- **Não explore bugs.** Se um checkout precifica algo errado ou um desconto se acumula por engano, anote e não use.
- **Escolha a porta de entrada que um comprador real usaria:** um anúncio ativo (do `sc-ads` ou das bibliotecas de anúncios), uma isca digital ou a home. Registre qual foi, porque os funis variam conforme a entrada.

## Mapear o Caminho do Dinheiro

Tire screenshot e registre cada passo em `teardowns/<target>/funnel/steps.csv`:

`step,url,screenshot,offer,price,anchor_price,cta,timer_or_scarcity,notes`

| Passo | O que capturar |
|---|---|
| **Anúncio** | Hook, oferta e a landing page exata com os parâmetros UTM |
| **Landing page** | Headline, stack de oferta, prova, garantia, CTA, velocidade da página |
| **Opt-in** | Campos, isca digital, texto de consentimento, opt-in de SMS |
| **Página de obrigado** | A próxima oferta imediata, geralmente uma primeira compra de baixo valor |
| **Checkout** | Order bump, formas de pagamento (Shop Pay, compre agora pague depois, PayPal), limite de frete grátis, assine e economize, selos de confiança |
| **Upsells e downsells** | Cada oferta única após o checkout: produto, preço e o que acontece se você recusar |
| **Confirmação** | Ofertas pós-compra, convite de indicação, criação de conta |
| **Follow-up** | Todo e-mail e SMS por 30 dias, registrado como no go-inside.md |

Depois percorra os caminhos laterais:

- **Carrinho abandonado:** adicione ao carrinho, informe o e-mail e saia. Registre os e-mails e SMS, o timing deles e se o desconto cresce a cada um.
- **Opt-in abandonado:** comece o quiz ou o opt-in e pare no meio, se o fluxo captura o e-mail logo no início.
- **Popups:** anote o gatilho de cada um (tempo, scroll, intenção de saída), a oferta e se ela muda numa segunda visita (passe para **popups**).
- **Funis de webinar:** página de inscrição, confirmação, sequência de lembretes, página de replay, o minuto em que o pitch começa, a oferta e o prazo.
- **Funis de quiz:** cada pergunta, as ramificações, cada página de resultado e a oferta que cada resultado recebe.

### Verifique a Urgência

Abra cada contador regressivo, "restam apenas N" e mensagem "oferta termina hoje à noite" em duas sessões limpas de navegador, com algumas horas de intervalo, e de novo depois do prazo declarado. Registre exatamente o que viu como Observado: "o timer reiniciou em uma nova sessão", "a contagem ficou em 7 por três dias". Se a escassez é encenada é Inferido: uma contagem que nunca se move pode significar que não há vendas, e um timer que reinicia pode ser uma oferta por visitante informada de forma transparente. De qualquer jeito, não copie urgência como se fosse o que converte, e lembre que escassez falsa esbarra nas regras da FTC sobre práticas enganosas.

## Descobrir os Testes Deles

- **`teardown.mjs experiments <domain>`** lista as ferramentas de teste no lado do cliente e, para Optimizely e GrowthBook, os nomes legíveis nas configurações. Nomes como `pricing_annual_default_v3` ou `checkout_bump_socks` dão pistas do que eles testam, embora um nome em uma configuração possa estar pausado ou encerrado.
- **Verificação de variantes:** carregue a landing page, a página de preços e o checkout em três ou quatro sessões novas e compare. Headlines, preços ou bumps diferentes sugerem um teste ativo ou personalização, rotulado como Inferido. Tire screenshot de cada variante.
- **Texto dinâmico:** altere `?keyword=`, `?utm_term=` ou `?q=` em uma landing page de anúncio e veja se o headline muda para acompanhar.
- **Preço por região:** se a ferramenta de navegador suportar proxies de país, compare os preços por país.

## Ler a Busca Paga Deles

Resultados de busca com anúncios, vindos de uma API de SERP (DataForSEO, SerpApi) ou manualmente:

| Consulta | O que mostra |
|---|---|
| O nome da marca deles | Se eles a protegem e quem dá lance nela |
| O nome da sua marca | Se eles dão lance em você e o copy dos anúncios deles contra você |
| Nomes de outros concorrentes | Quem eles tratam como rivais |
| Termos da categoria ("melhor X", "software de X", "X perto de mim") | O copy dos anúncios e as landing pages pelas quais eles pagam |
| "alternativa à [marca deles]", "preço da [marca deles]" | Como eles defendem o próprio funil |

Registre o copy do anúncio e a landing page de cada um, com data. Passe os achados de conquesting para **ads** e **competitors**.

## Montar o Swipe File

Um arquivo, `teardowns/<target>/funnel/swipe.md`, agrupado por tipo, cada item com link e data:

- **Hooks:** primeiras linhas de anúncios, e-mails e landing pages
- **Headlines e subheads**
- **Stacks de oferta:** bônus, garantias, planos de pagamento, âncoras de preço
- **Prova:** formatos de depoimento, números, logos, widgets de review
- **CTAs e copy de botões**
- **Assuntos de e-mail** com o dia de envio

Passe o swipe file para **offers**, **copywriting** e **emails**. Copie a estrutura, nunca as palavras: o copy deles é protegido.

## A Entrega do Mapa do Funil

`teardowns/<target>/funnel/map.md`:

1. **O diagrama:** cada passo como uma caixa com o preço, em ordem, com ramificações para recusas e abandonos
2. **A tabela do stack de ofertas:** cada produto e oferta, seu preço, sua âncora e onde aparece
3. **O calendário de follow-up:** dia a dia, e-mail e SMS, com as ofertas
4. **Testes vistos:** ferramentas, nomes de configuração, variantes
5. **Resultados da verificação de urgência**
6. **O que copiar e o que não copiar:** com a skill que executa cada peça copiada (**offers**, **cro**, **popups**, **emails**, **sms**, **pricing**, **paywalls**)
7. **Gasto:** o que foi comprado, o total e eventuais reembolsos conforme a política publicada
