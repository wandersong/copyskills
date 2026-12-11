# Paywalls de Apps Mobile de Assinatura

Apps de assinatura de consumo para iOS e Android (fitness, aprendizado, foco, fé, scanners) funcionam com uma mecânica de paywall diferente das telas de upgrade de SaaS. A cobrança passa pelas lojas de aplicativos, o paywall geralmente fica dentro do onboarding e a maior parte da receita vem de um plano anual vendido logo no primeiro dia. Use esta referência para esses apps; o restante da skill continua valendo para a copy, o design e os testes.

## Conteúdo

- Posicionamento: depois do primeiro resultado personalizado
- Hard paywall vs. freemium
- Apresentação dos planos
- Trials
- Uma oferta de abandono
- Taxas das lojas e checkout web
- Unit economics por download
- Checklist de revisão da App Store

## Posicionamento: depois do primeiro resultado personalizado

O padrão comum é **onboarding → resultado personalizado → paywall**. O onboarding faz algumas perguntas sobre o objetivo do usuário, o app mostra algo construído para ele (um plano, uma pontuação, uma primeira análise) e o paywall vem enquanto esse resultado está na tela. O resultado é o momento de valor em que o paywall se apoia; um paywall na primeira abertura, antes de qualquer coisa pessoal ter acontecido, pede dinheiro sem ter nada para apontar.

## Hard paywall vs. freemium

Um hard paywall (nenhum uso do núcleo sem trial ou compra) e o freemium (um plano gratuito limitado) são ambos legítimos. O State of Subscription Apps 2026, da RevenueCat, constatou que apps com hard paywall converteram cerca de cinco vezes mais usuários em pagantes nos primeiros 35 dias do que apps freemium, enquanto a retenção de um ano dos assinantes anuais foi praticamente a mesma nos dois (27% vs. 28%). O freemium ainda se encaixa quando o plano gratuito impulsiona o compartilhamento ou o boca a boca. Se mantiver um plano gratuito, limite-o por dia, para que o limite seja sentido no hábito e não só depois de um mês.

## Apresentação dos planos

1. **Comece pelo plano anual**, com o equivalente por semana ou por mês como texto de apoio ("$0.58/week, billed $29.99 yearly"). O valor cobrado e o período precisam continuar claros; a divisão é enquadramento, não substituição.
2. **Ofereça no máximo uma opção mais curta** (semanal ou mensal) como comparação.
3. **Localize os preços por loja (storefront)** em vez de converter um único preço.
4. **Teste preço, mix de planos, duração do trial e design** remotamente, para que as mudanças não exijam um novo release do app. Plataformas de paywall como Superwall, RevenueCat Paywalls e Adapty fazem isso; escolha conforme o encaixe com a sua stack.

## Trials

- **Ofereça um teste grátis no plano anual** e agende um lembrete antes do fim. Renovações-surpresa geram reembolsos, avaliações de uma estrela e chargebacks.
- **A duração do trial é um teste, não um padrão.** Os dados de 2026 da RevenueCat mostram que trials mais longos (17+ dias) convertem com uma taxa mediana maior do que trials de quatro dias ou menos, ao custo de esperar mais pela receita. Trials curtos servem a apps em que o valor chega em um ou dois dias; trials mais longos servem a hábitos que levam uma semana para se formar.

## Uma oferta de abandono

Quando alguém fecha o paywall sem iniciar um trial, uma oferta anual com desconto é uma jogada padrão. Mostre-a **uma vez**, não a cada fechamento, e mantenha-a coerente com as regras da skill principal (respeite o não, sem contagens regressivas falsas).

## Taxas das lojas e checkout web

As taxas mudam e variam por país; portanto, trate isto como um retrato do momento (outubro de 2026) e confira os termos atuais antes de modelar:

- **Apple:** as assinaturas pagam 15% para membros do App Store Small Business Program (menos de US$ 1 milhão em proceeds anuais). Nos demais casos, 30% no primeiro ano de um assinante e 15% depois.
- **Google Play (EUA, Reino Unido, EEE, a partir de 30 de junho de 2026):** uma taxa de serviço de 10% sobre as assinaturas mais uma taxa de cobrança de 5% quando se usa o billing do Google Play, ou seja, 15% na prática. A taxa de serviço de 10% também se aplica quando os usuários pagam por um cobrador alternativo ou por um link web; só a taxa de cobrança deixa de existir. Outros mercados seguem em datas posteriores.
- **Link-outs de iOS para checkout web nos EUA** são permitidos, e a comissão da Apple sobre eles ainda está sendo definida na justiça. Modele o caminho web com uma faixa de taxas possíveis, em vez de zero.

**Funil web-to-app:** anúncio → quiz de onboarding na web → paywall na web → link de download. Ele tira o pagamento da loja e permite testar o onboarding sem releases do app, mas acrescenta uma etapa entre o anúncio e o app. Confira as regras de link-out de cada loja antes de construí-lo.

## Unit economics por download

```
receita por download = taxa de início de trial × taxa de trial-para-pago × preço anual × (1 − taxa da loja)
```

A estimativa de trabalho de um fundador é que 30% dos downloads iniciam um trial e 30% dos trials pagam cerca de US$ 30 por ano, o que dá cerca de US$ 2,70 por download antes das taxas. Trate isso como uma premissa inicial a ser substituída pelos seus próprios números em poucas semanas após o lançamento, não como um benchmark. A receita por download é o que diz quanto você pode pagar por instalação em anúncios ou criadores.

## Checklist de revisão da App Store

- [ ] Preço, período de cobrança, duração do trial e "renova automaticamente até o cancelamento" exibidos no paywall
- [ ] Links para os Termos de Uso (EULA) e a Política de Privacidade
- [ ] Restaurar compras (Restore Purchases)
- [ ] Um botão de fechar visível, sem dark patterns
- [ ] Lembrete de fim de trial agendado
- [ ] Os eventos `paywall_viewed`, `trial_started` e `subscription_started` disparam com o ID da variante do paywall

---

*Padrões adaptados do ai-app-playbook de Blake Anderson (MIT, outubro de 2026); dados de conversão e de duração do trial do State of Subscription Apps 2026 da RevenueCat; taxas do Android Developers Blog do Google (junho de 2026), dos termos do Small Business Program da Apple e da cobertura dos processos de link-out do caso Epic v. Apple.*
