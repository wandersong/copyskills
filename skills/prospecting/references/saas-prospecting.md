# Referência de prospecção de SaaS

Para quando o usuário vende SaaS ou serviços digitais para outras empresas de SaaS / negócios digitais.

---

## Sinais de ICP que importam (ramificação SaaS)

Além dos firmográficos padrão (setor, porte, geografia), os prospects de SaaS são qualificados por:

### Sinais tecnográficos

- **Stack de tecnologia**: usam ferramentas complementares (seu alvo de integração) ou concorrentes (oportunidade de troca)?
- **Mudanças recentes de stack**: adicionar/remover ferramentas sinaliza avaliação ativa de fornecedores
- **Feito sob medida vs pronto**: ferramentas caseiras (DIY) muitas vezes indicam um comprador que se beneficiaria do seu produto
- **Sinais de plano gratuito/freemium**: usar um concorrente gratuito pode significar que estão prontos para fazer upgrade

### Sinais de crescimento

- **Rodada de investimento**: Série A / B / C nos últimos 6 meses = orçamento + novas contratações + necessidade de ferramentas
- **Crescimento de headcount**: crescimento de 10%+ no último trimestre sinaliza pressão de escala
- **Sinais de contratação**: vagas específicas (ex.: "Head of RevOps" → ICP para ferramentas de revops)
- **Velocidade de produto**: entregas frequentes, novas funcionalidades, posts de blog = motion de crescimento saudável
- **Vagas abertas para o cargo do seu comprador**: se você vende para Marketing Ops e eles estão contratando um, isso é um sinal

### Sinais de declínio (rebaixam a pontuação)

- Demissões no departamento-alvo
- Rodada de investimento há mais de 2 anos sem seguimento
- Produto sem entregas há mais de 6 meses
- A página da equipe mostra só os fundadores (muito cedo: pode não ter orçamento)

---

## Fontes de descoberta (ramificação SaaS)

Combine 2 ou mais fontes para checagem cruzada.

### Tier 1: descoberta primária

- **Apollo**: dados firmográficos + tecnográficos + de contato. Bom para montar listas iniciais grandes.
- **Clay**: enriquecimento em cascata, pontuação personalizada, fusão de várias fontes. Melhor para listas menores e de alta qualidade.
- **ZoomInfo**: firmográficos de nível enterprise + sinais de intenção. Caro; mid-market em diante.
- **LinkedIn Sales Navigator**: mapeamento de decisores. Use manualmente, nunca faça scraping em massa.

### Tier 2: sinais tecnográficos / de crescimento

- **BuiltWith**: consultas de stack de tecnologia, achar sites que usam ferramentas específicas
- **Wappalyzer**: extensão de navegador gratuita + API; sinal de stack mais leve
- **Crunchbase**: rodadas de investimento, headcount, fundadores
- **Pitchbook**: dados mais profundos de investidores (enterprise/pago)
- **ProductHunt**: lançamentos recentes, público de construtores
- **Hacker News / Show HN**: construtores técnicos lançando produtos

### Tier 3: sinais de compra

- **Sites de vagas** (LinkedIn Jobs, Indeed, AngelList): vagas abertas como sinais
- **RB2B, Warmly ou Vector**: identificação de visitantes (tráfego anônimo quente)
- **Stars/forks no GitHub de repositórios de concorrentes ou adjacentes**: sinal de intenção em nível de desenvolvedor (veja `tools/integrations/github.md` e o CLI `github-prospects.js`). Especialmente forte para SaaS de ferramentas para devs: um desenvolvedor que deu star em `vercel/next.js` semana passada está no mercado por infraestrutura adjacente de Next.js.
- **Posts de blog / changelog recentes**: sinais da direção do produto
- **Reviews no G2 que mencionam troca de concorrentes**: sinal explícito de insatisfação

#### Padrão de prospecção no GitHub (quando o público são desenvolvedores)

Para SaaS de ferramentas para devs, o GitHub é um dos canais de descoberta de maior qualidade:

1. Identifique 3–5 repositórios "âncora": seus concorrentes diretos, o líder da sua categoria, ferramentas complementares que o seu comprador usa
2. Puxe os stargazers (ou forks, para uma intenção mais forte) com `node tools/clis/github-prospects.js stargazers <owner/repo> --enrich --with-company --format csv`
3. Filtre para usuários com `company` preenchido: são os mais fáceis de enriquecer depois
4. Combine com Apollo/Clay/Hunter para buscar o e-mail por nome + empresa
5. Valide com o Truelist antes de adicionar à lista de outreach

Contrapartidas: o GitHub entrega e-mail diretamente para só ~5–20% dos usuários. O ponto forte é a qualidade do sinal: um stargazer de uma ferramenta de dev de nicho está de fato no mercado, de um jeito que os firmográficos do Apollo sozinhos não conseguem dizer.

---

## Checklist de qualificação (ramificação SaaS)

Para cada candidato, verifique:

- [ ] O setor/vertical bate com o ICP
- [ ] Porte da empresa (headcount) dentro da faixa
- [ ] O stack de tecnologia inclui (ou notoriamente exclui) uma tecnologia-alvo
- [ ] O estágio de investimento combina com a maturidade do comprador
- [ ] Pelo menos um sinal de crescimento nos últimos 90 dias (investimento, contratação, velocidade de produto)
- [ ] Existe o cargo de decisor na empresa (nomeado ou deduzível pelas vagas)
- [ ] Contato de e-mail verificável
- [ ] Sem desqualificadores (fechada, adquirida e pausada, demissões, fora do ICP)

---

## Colunas de saída (ramificação SaaS)

Colunas de CSV recomendadas:

```csv
score,company,domain,industry,size_band,country,funding_stage,last_round_date,tech_stack_match,signal,signal_date,contact_name,contact_title,contact_email,email_status,linkedin_url,source_urls,why_prospect,confidence,verified_date,notes
```

Para a tabela no chat, condense em: Score | Company | Industry | Size | Signal | Contact | Email status | Confidence.

---

## Seleção dos principais alvos de outreach (SaaS)

Priorize, para os 3 a 5 leads hot de topo:

1. **Recência do sinal mais forte**: investimento há 30 dias vale mais que investimento há 9 meses
2. **Força da correspondência de stack**: parceiro de integração conhecido vale mais que fit inferido
3. **Decisor nomeado com e-mail verificado**: vale mais que e-mail deduzido por padrão de cargo
4. **Confiança em várias fontes**: Apollo + Crunchbase concordando vale mais que uma fonte só

Cada alvo de topo recebe uma justificativa de outreach de uma frase que nomeia o sinal específico: "Captou Série B há 30 dias; contratando Head of RevOps; e-mail verificado de VP de Operações."

---

## Erros comuns (SaaS)

1. **Comprar listas do Apollo no atacado** sem reverificar o e-mail e reconferir os firmográficos. Dados desatualizados são a regra.
2. **Tratar os dados de stack de tecnologia como 100% precisos**. BuiltWith e Wappalyzer deixam coisas passar; as cascatas do Clay também. Cruze as fontes.
3. **Mirar Série C+ quando você é um vendedor de SaaS em estágio inicial**. O perfil do comprador está errado: burocracia de compras demais, trâmites demais.
4. **Mirar Pre-Seed/Seed** para produtos que exigem orçamento relevante. Eles não têm orçamento nem banda para avaliadores.
5. **Ignorar dados de intenção quando eles existem** (ZoomInfo Intent, 6sense etc.): sinais pré-aquecidos ganham do frio sempre.
