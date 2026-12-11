# Referência de prospecção de Local SMB

Para quando o usuário vende para pequenos negócios locais: lojas, academias, restaurantes, salões, clínicas, serviços profissionais, prestadores de serviço, imobiliárias, estúdios de fitness, consultórios odontológicos.

Adaptado e generalizado a partir do padrão local-client-prospector (descoberta assistida por navegador + classificação da situação do site + pontuação por proximidade).

---

## Sinais de ICP que importam (ramificação Local SMB)

### Sinais operacionais

- **Negócio ativo**: Perfil da Empresa no Google atualizado, avaliações recentes, atualizações recentes de horário
- **Atividade recente**: aberto agora, horário regular publicado, fotos recentes enviadas pelo dono
- **Engajamento com clientes**: dono respondendo avaliações, postando nas redes, agenda ativa (para negócios de serviço)

### Sinais de presença online (o principal eixo de qualificação de SMB)

A skill de referência local-client-prospector usa a **situação do site** como qualificação principal; adote-a diretamente. Quatro classificações:

| Situação | Definição | Resultado típico |
|--------|-----------|-----------------|
| **Sem site** | Nenhum site próprio crível após busca com checagem cruzada | **Prospect hot** para serviço de web/marketing |
| **Só redes sociais** | Apenas Facebook, Instagram, WhatsApp, Linktree, portal de agendamento ou página de marketplace, sem site próprio | **Prospect hot** para serviço de web/marketing |
| **Site fraco** | Existe um site próprio, mas desatualizado, quebrado, muito raso, não adaptado a celular, ou sem um fluxo claro de contato/conversão | **Prospect warm** para serviço de renovação / refação |
| **Tem site** | Existe um site próprio crível e moderno | **Prospect fraco**, a menos que outros sinais se apliquem (ex.: SEO ruim, design de conversão fraco) |

### Sinais de proximidade

- **Distância** da localização do usuário ou da área de atuação
- **Densidade**: aglomerados de negócios semelhantes em uma área = oportunidade de abordagem por bairro
- **Tempo de deslocamento**: útil quando a descoberta presencial, a instalação ou a prestação do serviço exigem presença

### Sinais de declínio

- Fechado em definitivo (aviso do Google Maps)
- Avaliações paradas ou listagem do negócio reportada como fechada
- Última atividade (avaliação, post) há mais de 12 meses

---

## Fontes de descoberta (ramificação Local SMB)

### Primárias

- **Google Maps** (navegador, manual): busque "categoria perto de [local]" e percorra os resultados visíveis. Confira os detalhes. Não extraia em massa.
- **Yelp**: verificação secundária; categorias complementares
- **Bing Local / Apple Maps**: cobertura diferente para negócios menores
- **Busca de páginas do Facebook**: muitos SMBs existem só no Facebook

### Verificação cruzada

- **Site do próprio negócio** (se houver)
- **Diretórios setoriais** (ex.: Healthgrades para saúde, OpenTable para restaurantes, Avvo para jurídico)
- **Listagens da Câmara de Comércio local**
- **Registros estaduais de empresas** para a situação de constituição
- **Resultados de busca por "[nome do negócio] [cidade]"** para descobrir presença fora do Maps

---

## Fluxo de pesquisa no navegador

1. Abra um navegador e busque no Google Maps a categoria perto de `base_location`
2. Monte uma lista de candidatos a partir dos resultados locais visíveis, dos resultados de busca e dos diretórios públicos
3. Para cada candidato, inspecione as fontes públicas para preencher os campos obrigatórios
4. Busque o nome exato do negócio mais cidade/município para checar se existe um site próprio
5. Classifique a situação do site conforme a tabela acima
6. Marque a confiança: Alta (2+ fontes), Média (1 fonte + evidência consistente), Baixa (incompleta/ambígua)

Quando o usuário pedir explicitamente subagentes E eles estiverem disponíveis, divida os candidatos em lotes sem sobreposição e peça a cada subagente que verifique apenas a situação de site/redes sociais/contato. Não use subagentes na busca principal se isso atrasar o andamento.

### Opcional: verificação programática com Firecrawl ou Browserbase

Quando você já tem a URL do site de um candidato (achada por descoberta manual no Maps/Yelp), pode acelerar a classificação da situação do site acessando a URL de forma programática:

- **Firecrawl** para leituras simples do tipo "este site está no ar, é moderno, adaptado a celular e tem fluxo de conversão": devolve markdown limpo que você pode inspecionar
- **Browserbase** quando o site do candidato exige renderização em JS, tem diálogo de consentimento de cookies ou você precisa de estado de sessão

**Linha rígida**: use essas ferramentas na URL do negócio individual. **Não** as aponte para o Google Maps, o Yelp ou qualquer plataforma cujos termos proíbam a extração em massa: a descoberta continua manual.

Veja [data-sources.md](data-sources.md) para detalhes de configuração.

---

## Checklist de qualificação (ramificação Local SMB)

- [ ] O negócio está ativo (avaliações ou atividade recentes nos últimos 6 meses)
- [ ] A categoria combina com o serviço oferecido pelo usuário
- [ ] Distância / proximidade dentro do raio-alvo
- [ ] Situação do site classificada
- [ ] Telefone ou canal de contato verificado
- [ ] Pelo menos uma fonte cruzada confirma que o negócio funciona no endereço listado
- [ ] Não é duplicado / unidade de rede / categoria fora de escopo
- [ ] Não está fechado em definitivo

---

## Pontuação de leads (Local SMB)

Use esta régua simples (segue o padrão do local-client-prospector):

| Pontuação | Critérios |
|-------|----------|
| **Hot** | Sem site OU só redes sociais + telefone presente + negócio ativo + dentro do raio-alvo |
| **Warm** | Site fraco, apresentação online ruim ou apenas página de marketplace/agendamento |
| **Cold** | Já tem um bom site OU confiança baixa |
| **Skip** | Fechado, duplicado, fora do raio, categoria irrelevante ou não é um prospect de negócio |

---

## Colunas de saída (ramificação Local SMB)

Tabela no chat (até 15 linhas):

```
| Score | Business | Category | Area | Distance | Website status | Website/Social | Phone | Why it's a prospect | Confidence |
```

CSV:

```csv
score,business,category,area,distance_km,website_status,website_url,social_urls,phone,email,source_urls,why_prospect,confidence,verified_date,notes
```

Regras:
- Mantenha "Why it's a prospect" curto e acionável
- Use `Not found` em vez de deixar campos em branco
- Inclua links de fonte com moderação, não todos
- Depois da tabela, acrescente **Melhores primeiros alvos de outreach** com os 3 principais leads e uma razão prática para cada
- Se a confiança for baixa, diga exatamente o que continua incerto

---

## Seleção dos principais alvos de outreach (Local SMB)

Priorize, para os 3 principais leads hot:

1. **Sem site / só redes sociais + telefone presente** = a oportunidade de serviço mais clara
2. **Muitas avaliações** = negócio ativo e estabelecido, com clientes reais
3. **Avaliações respondidas pelo dono** = dono engajado = mais propenso a avaliar um fornecedor
4. **Alinhamento setorial com a sua especialidade de serviço** vale mais que uma correspondência genérica de categoria

A justificativa de cada alvo de topo deve ser uma frase que nomeia a lacuna e o sinal: "Sem site próprio (checagem cruzada); mais de 80 avaliações no Google com respostas do dono; a 2 km da área-alvo."

---

## Notas de compliance (específicas de Local SMB)

A ramificação local é a mais sensível a scraping entre os três motions. Em particular:

- Os **Termos de Serviço do Google Maps** proíbem a extração em massa. Trate as visitas pelo navegador como pesquisa, não como aquisição de dados.
- **Não guarde Place IDs completos do Google Maps no seu CRM**: os termos limitam o armazenamento de dados do Maps.
- **Apenas canais públicos de contato comercial**: telefone publicado, formulário de contato, e-mail info@. Não alcance funcionários individuais por canais pessoais.
- **Nome do dono/operador quando publicado no site do próprio negócio** pode ser usado. Se você só o obteve pelo LinkedIn, marque a fonte.

---

## Erros comuns (Local SMB)

1. **Fazer scraping em massa do Google Maps**: o jeito mais rápido de violar os termos e perder o canal de pesquisa.
2. **Tratar os dados do Google Maps como verdade**: as listagens ficam desatualizadas. Confira horários, situação e avaliações.
3. **Pular a checagem cruzada da situação do site**: achar "sem site" no Maps não significa que não existe site; faça uma busca na web pelo nome exato antes de classificar.
4. **Mirar só os maiores negócios**: eles já são cobertos por outros fornecedores. Os SMBs de 2 a 5 funcionários são a oportunidade mal atendida.
5. **Outreach genérico para todos os leads hot**: os SMBs locais respondem melhor a uma abordagem que nomeia a lacuna específica deles ("notei que o seu cardápio não aparece no celular") do que a pitches genéricos.
6. **Descartar redes e franquias como Skip sem checar**: às vezes o franqueado é o comprador e tem autoridade sobre o marketing local. Verifique antes de pular.
