# Terceiro Setor (ONGs): Pacote de Teardown

Carregue este pacote para instituições de caridade, grupos de advocacy, fundações e organizações sem fins lucrativos de associados. As ONGs crescem por doadores, não por clientes, e as organizações sem fins lucrativos dos EUA publicam suas finanças todo ano, então um teardown pode alinhar movimentos de captação de recursos com a receita real.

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

- Páginas "Doe", "Doe mensalmente", "Arrecade fundos" e "Formas de doar", muitas vezes em um subdomínio `donate.` ou `give.`
- Plataformas de doação na página de doação (Classy, Givebutter, Donorbox, Blackbaud, Fundraise Up, Bloomerang, Funraise, Every.org). O `teardown.mjs stack` sinaliza Classy, Givebutter, Donorbox e Fundraise Up; confira a página de doação e seu subdomínio para as demais
- Uma linha de 501(c)(3) ou EIN no rodapé e linguagem de "dedutível de impostos"
- Páginas de arrecadação peer-to-peer (`/fundraise`, páginas pessoais dentro de uma campanha)
- `teardown.mjs detect <domain>` sinaliza essas plataformas de doação e a linguagem de organizações sem fins lucrativos

## O Que Impulsiona o Crescimento Aqui

- **Doadores mensais são a base.** A doação recorrente é mais estável e mais valiosa do que doações únicas, então o pedido mensal e seu posicionamento importam.
- **Momentos de campanha geram picos.** Giving Tuesday, fim de ano, desastres, campanhas de contrapartida (matching) e aniversários criam a maior parte da receita pontual.
- **O peer-to-peer transforma apoiadores em arrecadadores.** Eventos, desafios e arrecadações de aniversário alcançam redes que a organização não consegue alcançar diretamente.
- **Grandes doações e convênios dominam muitos orçamentos.** O marketing visível pode ser uma pequena parcela da receita. Leia as demonstrações financeiras antes de creditar o marketing.
- **Créditos gratuitos de anúncios mudam a conta.** O Google Ad Grants dá a organizações elegíveis até US$ 10.000 por mês em anúncios de busca, com regras associadas (uma taxa de cliques de pelo menos 5% em toda a conta, entre outras).

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Receita do Form 990 do IRS por ano | ProPublica Nonprofit Explorer e o IRS Tax Exempt Organization Search | Contribuições, receita de programas, despesas de captação e remuneração de equipe por ano: números reais, não estimativas. Organizações pequenas apresentam o 990-EZ ou 990-N com menos detalhe, e fundações privadas apresentam o 990-PF. Os registros atrasam meses em relação ao ano fiscal |
| ★ Mix de receita | Form 990 Parte VIII (demonstração de receitas), Schedule A (apoio público) e relatórios anuais | Quanto vem de contribuições, convênios governamentais, eventos e serviços de programas. Os nomes de doadores no Schedule B não são públicos para a maioria das instituições de caridade |
| ★ Captadores pagos e resultados de eventos | Form 990 Schedule G | Empresas profissionais de captação que pagam e quanto cada evento arrecadou bruto e líquido |
| ★ Calendário de campanhas | Capturas do Wayback da home e da página de doação; `teardown.mjs hero <domain>` | Giving Tuesday, fim de ano e campanhas de matching, datados. Cada um vira um movimento no moves.csv |
| Página de doação e valores padrão | `teardown.mjs history <url>` na página de doação | Mudanças nos valores sugeridos, no padrão mensal e no pedido |
| Mudanças de plataforma de doação | `teardown.mjs stack <domain>` | Quando trocaram de plataforma, o que muitas vezes muda a conversão |
| Programas peer-to-peer | Páginas de arrecadação, páginas de eventos, sites de desafios | Campanhas lideradas por apoiadores e o alcance delas |
| Ferramentas de doação com contrapartida | Widgets de matching de empregadores (Double the Donation e semelhantes) | Se captam contrapartidas corporativas |
| Fundos de doação (DAF) e opções com ações | Botões "Doe do seu DAF" (como o DAFpay), páginas de doação de ações e cripto | Se cortejam doações maiores e planejadas online |
| Cobertura de taxas e doação em homenagem | O formulário de doação | Se pedem que os doadores cubram as taxas e oferecem doações em honra ou memória |
| Uso do Google Ad Grants | Anúncios de busca para os termos da causa | Se usam anúncios de busca gratuitos e em quais temas |
| Apelos por e-mail e SMS | Inscreva-se sob a identidade real do usuário; registre os apelos | Cadência de apelos, linhas de assunto e enquadramento de urgência |
| Avaliações de instituições de caridade | Perfis no Charity Navigator e no Candid (GuideStar) | Sinais de confiança que os doadores veem e mudanças nas avaliações |
| Parceiros corporativos | Páginas de parceiros e campanhas de cause marketing | Fontes de receita de patrocínio e cause marketing |
| Contratação | Páginas de carreiras | Equipe de desenvolvimento (captação), cargos digitais, oficiais de grandes doações |

## Entrando por Dentro

- Faça uma doação apenas com a aprovação explícita e o orçamento do usuário, sob a identidade real dele. Depois registre a sequência de agradecimento, os recibos e o próximo pedido.
- Assine e-mails e SMS para registrar a cadência de apelos, especialmente em torno do fim de ano e do Giving Tuesday.
- Inicie uma página de arrecadação peer-to-peer apenas se o usuário for de fato arrecadar. Não crie campanhas falsas.

## Regras que Limitam a Cópia

- **Registro de solicitação de doações:** muitos estados dos EUA exigem registro antes de pedir doações a residentes. Consulte um advogado antes de rodar uma campanha nacional.
- **As regras do IRS** regem recibos de doação, divulgações de quid pro quo e limites de atividade política para organizações 501(c)(3).
- **As políticas do Google Ad Grants** definem a elegibilidade (entidades governamentais, hospitais e escolas são excluídos), a estrutura da conta e requisitos de qualidade. Copiar uma estrutura de busca paga para uma conta Grants pode violá-las.
- **Leis de cause marketing:** alguns estados regulam as joint ventures comerciais, em que uma empresa promove que uma compra beneficia uma instituição de caridade.
- **As regras de consentimento de e-mail e SMS** (CAN-SPAM, TCPA) também se aplicam a organizações sem fins lucrativos.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Um pedido de doação mensal como padrão na página de doação | **cro**, **offers** |
| Uma sequência de campanhas de fim de ano e Giving Tuesday | **emails**, **launch** |
| Arrecadação peer-to-peer para eventos e aniversários | **referrals**, **events** |
| Campanhas de doação com contrapartida e prazo | **offers** |
| Conteúdo que ranqueia para buscas sobre a causa e temas | **content-strategy**, **seo-audit** |
| Sequências de agradecimento e retenção de doadores | **emails**, **churn-prevention** |

## Métricas a Perguntar

- **Taxa de retenção de doadores:** parcela dos doadores do ano passado que doaram de novo
- **Doadores recorrentes** e receita mensal recorrente
- **Doação média** e doações por doador
- **Taxa de conversão da página de doação**
- **Custo para arrecadar um dólar:** despesa de captação dividida pelas contribuições
- **Alcance peer-to-peer:** doadores por arrecadador
