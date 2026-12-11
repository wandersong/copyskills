# Entregabilidade de Cold Email

O melhor cold email não adianta nada se cair no spam. A entregabilidade é preparada antes do primeiro envio e vigiada toda semana depois. Esta referência cobre a configuração de envio, as regras dos provedores de e-mail, os limites de volume, o warmup, o monitoramento e a hora de parar.

Conteúdo: [as regras dos provedores](#as-regras-do-google-yahoo-e-microsoft) · [configuração de envio](#configuração-de-envio) · [warmup](#warmup) · [o e-mail em si](#o-e-mail-em-si) · [verifique antes de enviar](#verifique-antes-de-enviar) · [monitoramento](#monitoramento) · [regras de stop-loss](#regras-de-stop-loss) · [erros comuns](#erros-comuns) · [ferramentas](#ferramentas)

A operação diária das campanhas (admissão na caixa de entrada, limites diários, capacidade versus quantidade de leads, leads travados, reposições e a checagem diária de encanamento) está em [sending-ops.md](sending-ops.md).

Os números aqui vêm principalmente de fornecedores de infraestrutura de envio e das próprias diretrizes dos provedores de e-mail. Os provedores mudam a aplicação das regras sem aviso, então trate os números de volume como pontos de partida e deixe seus próprios testes de posicionamento decidirem.

## As regras do Google, Yahoo e Microsoft

| Provedor | O que exige | Aplicação |
|----------|------------------|-------------|
| **Gmail** | SPF e DKIM para todos; para remetentes em massa (cerca de 5.000+ mensagens por dia para contas pessoais do Gmail), também DMARC, alinhamento, descadastro com um clique em e-mails de marketing e reclamações de spam abaixo de 0,3% | Desde novembro de 2025, e-mails fora de conformidade recebem rejeições permanentes em vez de adiamentos temporários. Uma vez classificado como remetente em massa, o status é permanente |
| **Yahoo** | Igual às exigências do Google | Desde 2024 |
| **Microsoft** (Outlook.com, Hotmail, Live) | SPF, DKIM e DMARC para remetentes acima de 5.000 por dia | Desde 5 de maio de 2025, e-mails fora de conformidade são rejeitados (`550 5.7.515`) |

As regras do Google para remetentes em massa se aplicam a e-mails enviados para contas pessoais do Gmail, não a endereços corporativos do Google Workspace. Um programa de cold email abaixo de 5.000 por dia não é tecnicamente um "remetente em massa". Siga as regras mesmo assim: elas descrevem o que todo filtro recompensa, e o limite de reclamações vale para todos.

**Taxa de reclamação:** mantenha as reclamações de spam abaixo de 0,1% e nunca chegue a 0,3%. Profissionais relatam que o envio pelo Workspace se degrada bem antes de 0,3%.

## Configuração de envio

**Nunca envie cold email do seu domínio principal.** Uma campanha ruim pode danificar o domínio de que dependem seus clientes, faturas e redefinições de senha.

1. **Compre domínios secundários** que obviamente sejam seus (`getacme.com`, `acmehq.com`, `tryacme.com`). Redirecione cada um para o seu site principal.
2. **Autentique cada domínio:** SPF, DKIM e DMARC (comece em `p=none` com relatórios), alinhados ao domínio do From. Adicione um domínio de rastreamento personalizado apenas se você rastrear cliques (veja Rastreamento, abaixo).
3. **Crie 2 a 3 caixas por domínio**, cada uma uma pessoa com aparência real, com nome, foto e assinatura. Nunca use aliases de uma única caixa; tanto o Google quanto a Microsoft tratam isso como abuso dos termos deles.
4. **Compre caixas apenas de tenants devidamente licenciados.** No fim de 2025, o Google teria suspendido grandes quantidades de caixas revendidas do Workspace criadas sobre contas educacionais, sem fins lucrativos ou legadas. Caixas baratas de "revendedor" são, no melhor dos casos, descartáveis.
5. **Combine o provedor com o dos seus prospects sempre que puder.** Caixas hospedadas no Google para públicos no Google Workspace (a maioria das startups e SaaS), hospedadas na Microsoft para públicos corporativos no Microsoft 365. Fornecedores relatam melhor posicionamento na caixa de entrada quando os dois coincidem. Confira o host de e-mail do prospect pelo registro MX.

### Conta de volume

| Configuração | Ponto de partida |
|---------|----------------|
| Envios por caixa por dia | 20 a 30 (hospedadas no Google); teste menos para as hospedadas na Microsoft, onde relatos de operadores em 2026 vão de um dígito a dezenas |
| Caixas por domínio | 2 a 3 |
| Volume diário | Caixas × envios por caixa |

Exemplo: 500 envios por dia ≈ 20 caixas a 25 cada ≈ 7 a 10 domínios. Os follow-ups contam para o volume diário.

Para programas pequenos, valem os padrões mais apertados de [sending-ops.md](sending-ops.md): comece com 5 a 10 cold sends por caixa, limite em 20 e mantenha o total entre campanhas em no máximo caixas × 10.

Planeje reservas. Mantenha 10 a 20% de domínios extras aquecidos e parados, para que um domínio queimado possa ser trocado sem parar o programa.

## Warmup

Caixas novas precisam de 3 a 4 semanas de rampa antes do volume pleno de cold:
- **Semanas 1 e 2:** apenas warmup, mais um punhado de e-mails reais para pessoas com probabilidade de responder.
- **Semanas 3 e 4:** comece os cold sends com 5 a 10 por dia por caixa e aumente gradualmente.
- **Depois disso:** mantenha um warmup leve rodando em segundo plano.

Redes de warmup ainda ajudam caixas novas, mas uma caixa cujo único engajamento é tráfego de warmup é um padrão reconhecível. Respostas reais são o sinal de reputação mais forte que existe, mais um motivo para escrever e-mails que as pessoas respondam.

## O e-mail em si

- **Texto simples.** Sem imagens, sem templates HTML, sem anexos.
- **Sem link no primeiro e-mail**, e no máximo um link nos seguintes. Nunca use encurtadores de link.
- **Desligue o rastreamento de abertura.** O Apple Mail Privacy Protection torna as aberturas sem sentido, e o próprio pixel de rastreamento é um sinal de spam. Um grande conjunto de dados de remetentes constatou taxas de resposta cerca de duas vezes maiores com o rastreamento de abertura desligado. Meça respostas.
- **Desligue o rastreamento de cliques** a menos que precise dele, e então apenas com um domínio de rastreamento personalizado.
- **Abaixo de cerca de 80 palavras** no primeiro e-mail.
- **Varie o texto.** Corpos idênticos em milhares de envios parecem e-mail em massa. Texto específico por segmento e personalização real resolvem isso naturalmente. Deixe o spintax como último recurso.
- **Linha de descadastro.** Uma linha em texto simples ("Se isto não for relevante, responda 'não' e eu não volto a escrever") mais o seu endereço postal na assinatura. A CAN-SPAM exige as duas coisas; na UE, a Alemanha e a Itália exigem ainda o consentimento prévio do destinatário para o próprio envio. Veja a referência de compliance da skill prospecting.

## Verifique antes de enviar

Bounces são a forma mais rápida de danificar um domínio. Mantenha-os abaixo de 2% por campanha; abaixo de 1% é o melhor patamar. Um único dia com vários por cento de bounce pode disparar uma revisão no Google.

- Verifique toda lista antes do upload e reverifique tudo que tiver mais de cerca de uma semana.
- Trate domínios catch-all com uma política. Veja a referência de sourcing e enriquecimento da skill prospecting.
- Pause automaticamente qualquer campanha cuja taxa de bounce passe de 2%.

## Monitoramento

| Verificação | Como | Quando |
|-------|-----|------|
| Posicionamento na caixa de entrada | Testes com seed (MailReach, GlockApps ou o teste embutido da sua ferramenta de envio) | Antes de cada campanha nova e semanalmente |
| Reputação do domínio | Google Postmaster Tools; Microsoft SNDS | Semanalmente |
| Taxa de bounce | Ferramenta de envio, por campanha e por caixa | Diariamente |
| Reclamações de spam | Postmaster Tools; respostas contendo "spam" ou "pare" | Semanalmente |
| Blocklists | Um verificador de blocklist para cada domínio de envio | Semanalmente |
| Autenticação | Relatórios agregados do DMARC | Mensalmente |

## Regras de stop-loss

Decida estas regras antes do lançamento e aplique-as automaticamente onde a ferramenta permitir:

| Gatilho | Ação |
|---------|--------|
| Taxa de bounce acima de 2% em uma campanha | Pause a campanha e reverifique a lista |
| Posicionamento na caixa de entrada abaixo de ~70% em uma caixa ou domínio | Tire-o da rotação, devolva-o ao warmup e investigue |
| Reclamações de spam se aproximando de 0,1% | Pause, reduza o volume, revise a segmentação e o texto |
| Domínio aparece em uma blocklist importante | Pare de enviar dele; peça a remoção ou aposente-o |
| Taxa de resposta humana abaixo de ~1% após 300+ envios, ou nenhuma positiva depois que uma coorte terminou a etapa 2 | Pare a campanha; a segmentação ou a oferta está errada, e mais volume piora. Veja [readout-and-sample-size.md](readout-and-sample-size.md) para as regras de manter, estender e encerrar |
| Pontuação de warmup abaixo de 90 em uma caixa | Tire-a das campanhas e devolva-a ao warmup |

## Erros comuns

- Enviar do domínio principal
- Comprar as caixas de revendedor mais baratas e perder todas de uma vez
- Pular a verificação "porque o provedor de dados já verificou"
- Deixar o rastreamento de abertura ligado e otimizar por um número que não é real
- Aumentar o volume para corrigir uma taxa de resposta baixa
- Rodar warmup e cold sends em volume pleno desde o primeiro dia

## Ferramentas

| Tarefa | Opções |
|-----|---------|
| Envio e rotação de caixas | Instantly, Smartlead, lemlist, EmailBison, Salesforge |
| Provisionamento de domínios e caixas | Inframail, Maildoso, Mailforge, Truelist Outbound (domínios, caixas e IP dedicado gerenciados, com rampa obrigatória), Zapmail, ou Google Workspace e Microsoft 365 diretamente |
| Teste de posicionamento | GlockApps, MailReach, ou o teste embutido da sua ferramenta de envio (o Instantly tem um) |
| Reputação | Google Postmaster Tools, Microsoft SNDS |
| Monitoramento de DMARC | EasyDMARC, dmarcian, Valimail |
| Verificação de lista | Bouncer, MillionVerifier, NeverBounce, Truelist, ZeroBounce e outras |

Guias de configuração: [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).
