# Referência de prospecção B2B

Para quando o usuário vende para B2B que não é SaaS: serviços, agências, indústrias, empresas de mid-market e enterprise, escritórios de serviços profissionais.

---

## Sinais de ICP que importam (ramificação B2B)

### Sinais firmográficos

- **Setor / vertical**: códigos NAICS ou SIC (no Brasil, CNAE) se a precisão importar
- **Porte da empresa**: faixa de funcionários, faixa de faturamento, número de unidades
- **Geografia**: relevante para fusos horários, regulamentação, exigências de atuação presencial
- **Modelo de negócio**: serviço vs produto vs distribuição; B2B vs B2B2C
- **Controle acionário**: independente, com private equity, capital aberto, empresa familiar; afeta o processo de compra

### Sinais de compra

- **Eventos-gatilho**: nova contratação de nível C, aquisição ou desinvestimento recente, IPO/investimento, abertura de nova unidade, rebrand recente, anúncio de expansão
- **Sinais de fornecedor**: publicação de RFPs, custos de troca citados no último relatório trimestral, janelas de renovação de contrato
- **Sinais operacionais**: demissões recentes (pressão de custo) ou contratação acelerada (pressão de capacidade)
- **Menções na imprensa**: lançamento de nova iniciativa, entrada em novo mercado, mudança regulatória que força uma ação
- **PR / imprensa**: qualquer coisa que sinalize "esta empresa está mudando agora"

### Sinais de declínio

- Várias falências ou operações esvaziadas por PE
- Crescimento negativo + manchetes de corte de custos
- Estagnação societária (empresa familiar pequena, sem incentivo de crescimento)
- Rotatividade do comprador (3 ou mais diretores de marketing em 2 anos)

---

## Fontes de descoberta (ramificação B2B)

### Tier 1: descoberta primária

- **Apollo**: melhor opção geral para descoberta firmográfica e de contatos B2B
- **ZoomInfo**: B2B enterprise + sinais de intenção (mid-market em diante)
- **LinkedIn Sales Navigator**: busca por setor + cargo + sinal; o padrão-ouro para mapeamento de decisores (manual)
- **Clay**: quando você precisa de consultas em cascata personalizadas (ex.: enriquecer registros do Apollo com o Hunter e depois com um agregador em cascata)

### Tier 2: diretórios específicos do setor

- **Crunchbase / Pitchbook**: empresas que captaram investimento
- **D&B Hoovers**: firmográficos de grandes empresas B2B tradicionais
- **Registros estaduais / nacionais de empresas**: para dados de constituição verificados
- **Listas de associados de associações setoriais**: entidades de classe costumam publicar listas de membros
- **Listas de expositores de feiras**: sinalizam participação ativa em uma vertical
- **Bases de compras e licitações** (Procore para construção, por exemplo): sinais específicos de cada vertical

### Tier 3: monitoramento de eventos-gatilho

- **Google Alerts / Feedly**: palavras-chave de gatilho ("adquire", "contrata", "expansão", "capta", "anuncia")
- **PR Newswire / Business Wire**: comunicados controlados pela própria empresa
- **Documentos da SEC** (empresas de capital aberto; no Brasil, a CVM): divulgação de fatos relevantes
- **Registros estaduais**: constituição ou dissolução de empresas

---

## Checklist de qualificação (ramificação B2B)

- [ ] Setor / vertical bate com o ICP (use uma classificação reconhecida, se possível)
- [ ] Porte da empresa dentro da faixa (funcionários ou faturamento)
- [ ] Geografia compatível
- [ ] Pelo menos um evento-gatilho nos últimos 90–180 dias
- [ ] Existe o cargo de decisor (CEO, COO, VP de Operações, Diretor de X, conforme o perfil do comprador)
- [ ] Contato de e-mail verificável (cargo nomeado > info@ catch-all)
- [ ] URLs de fonte registradas para as afirmações firmográficas
- [ ] Sem desqualificadores (fechada, adquirida e pausada, várias falências, fora do ICP)

---

## Colunas de saída (ramificação B2B)

Colunas de CSV recomendadas:

```csv
score,company,domain,industry,naics_code,size_band,revenue_band,country,city,trigger_event,trigger_date,contact_name,contact_title,contact_email,email_status,linkedin_url,source_urls,why_prospect,confidence,verified_date,notes
```

Para a tabela no chat, condense em: Score | Company | Industry | Size | Trigger | Contact | Email status | Confidence.

---

## Seleção dos principais alvos de outreach (B2B)

Priorize, para os 3 a 5 leads hot de topo:

1. **Recência do evento-gatilho**: 30 dias vale mais que 6 meses
2. **Especificidade do evento-gatilho**: um novo CMO contratado no cargo do seu comprador vale mais que "empresa na imprensa"
3. **Acesso ao decisor**: contato nomeado com e-mail verificado + LinkedIn vale mais que só o cargo
4. **Precisão do fit de vertical**: correspondência exata de NAICS vale mais que "setor adjacente"

A justificativa de cada alvo de topo nomeia o gatilho e o decisor: "Contratou novo VP de Marketing há 14 dias; e-mail verificado; fabricante de mid-market que bate com o ICP."

---

## Erros comuns (B2B)

1. **Tratar B2B como SaaS**: rodadas de investimento importam menos; controle por PE e atividade de aquisição importam mais.
2. **Tentar verificar o faturamento de empresas privadas com precisão**: a maioria das bases públicas aproxima. Use faixas de porte, não estimativas pontuais.
3. **Ignorar a complexidade de compras** em escala enterprise: sua lista de contatos do prospect pode não incluir quem de fato aprova.
4. **Fazer cold email para assistentes executivos**: eles não são o comprador e vão marcar seu outreach como spam.
5. **Higiene das URLs de fonte**: sem linhagem de fonte, você não consegue defender um contato diante de uma solicitação de titular (DSAR) do GDPR ou de uma contestação do CAN-SPAM.
6. **Parar em uma fonte só**: o Apollo pode ter 60% de precisão em pequenos negócios. Confira com o LinkedIn ou com o site da empresa.
