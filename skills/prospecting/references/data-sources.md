# Fontes de dados de prospecção

Guia de seleção de ferramentas para prospecção em todas as ramificações.

---

## Seleção de ferramentas por objetivo

| Objetivo | Ferramentas principais | Observações |
|------|--------------|-------|
| **Montar a lista firmográfica inicial (B2B / SaaS)** | Apollo, ZoomInfo, Clay | Apollo para amplitude, ZoomInfo para enterprise + intenção, Clay para fluxos personalizados |
| **Mapeamento de decisores** | LinkedIn Sales Navigator (manual), Apollo, ZoomInfo | O Sales Nav é o padrão-ouro. Nunca faça scraping em massa dele. |
| **Qualificação por stack de tecnologia (SaaS)** | BuiltWith, Wappalyzer, a página de subprocessadores da própria conta | O BuiltWith tem cobertura maior + planos pagos para volume; o Wappalyzer é mais leve + gratuito para uso pequeno; uma página de subprocessadores é gratuita e de fonte primária, mas cobre apenas fornecedores que tocam dados de clientes (veja signal-plays.md) |
| **Sinais de investimento (SaaS)** | Crunchbase, Pitchbook | O plano gratuito do Crunchbase basta para sinais iniciais; Pitchbook para dados mais profundos de investidores |
| **Descoberta de padrão de e-mail** | Hunter, Snov, Apollo | Dedução de padrão, seguida de verificação |
| **Verificação de entregabilidade de e-mail** | Truelist, Hunter, NeverBounce, ZeroBounce | Sempre verifique antes de adicionar às listas de outreach |
| **Identificação de visitantes (intenção quente)** | RB2B, Warmly, Vector, Ploy ◆ (sites hospedados no Ploy) | Tráfego anônimo → identificação de empresa ou pessoa |
| **Dados de intenção** | ZoomInfo Intent, 6sense, Bombora | Sinais já aquecidos; preços de mid-market em diante |
| **Monitoramento de eventos-gatilho** | Google Alerts, Feedly, alertas do LinkedIn Sales Nav | As opções gratuitas bastam para a maioria |
| **Descoberta de negócios locais** | Google Maps (manual), Yelp, páginas do Facebook | Assistida por navegador, não extraída em massa |

---

## Apollo

**Use para**: dados firmográficos e de contato B2B / SaaS em geral. Melhor ponto de partida se você ainda não tem uma lista.

**Pontos fortes**:
- Base grande (>200 milhões de contatos, >60 milhões de empresas)
- Interface de filtros forte (setor, porte, tecnologias, sinais)
- Localizador integrado de e-mail + LinkedIn
- Planos pay-as-you-go e escalonados

**Atenção a**:
- A atualização dos dados varia: reverifique antes de pontuar como "Hot"
- A precisão dos e-mails fica em ~60–80%: sempre valide
- Aplicam-se limites de exportação em massa

**Integração**: veja [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md)

---

## Clay

**Use para**: enriquecimento com várias fontes, consultas em cascata, lógica de pontuação personalizada. Quando a qualidade da lista importa mais que o tamanho.

**Pontos fortes**:
- Lógica de cascata (waterfall): consulte os provedores em ordem e pare no primeiro resultado verificado (veja [sourcing-and-enrichment.md](sourcing-and-enrichment.md) para a ordenação e o bake-off)
- Mais de 100 integrações com provedores de dados
- Enriquecimento com IA (extração guiada por LLM a partir de URLs)
- Colunas personalizadas + fórmulas de pontuação
- Servidor MCP nativo

**Atenção a**:
- O preço por crédito pode disparar em listas grandes
- Sobrecarga de complexidade: é fácil superengenheirar os fluxos

**Integração**: veja [clay.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/clay.md)

---

## ZoomInfo

**Use para**: B2B enterprise + dados de intenção. Perfis de comprador de mid-market em diante.

**Pontos fortes**:
- Profundidade firmográfica de nível enterprise
- Sinais de intenção (empresas pesquisando temas relevantes para a sua oferta)
- Melhor da categoria para vendas B2B com ACV acima de US$ 50 mil
- Servidor MCP nativo

**Atenção a**:
- Caro (US$ 15 mil+/ano no plano inicial)
- Exagero para prospecção de SMB
- Em geral, contratos plurianuais com fidelidade

**Integração**: veja [zoominfo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zoominfo.md)

---

## Agregadores em cascata (FullEnrich, LeadMagic)

**Use para**: enriquecimento de e-mail e telefone por uma única chamada de API que consulta vários provedores em sequência. A alternativa mais simples a montar uma cascata no Clay.

**Atenção a**:
- Cobertura e taxas de falso positivo variam conforme o ICP; faça o bake-off descrito em [sourcing-and-enrichment.md](sourcing-and-enrichment.md) antes de se comprometer
- Verifique os resultados de qualquer forma; encontrar um endereço não é o mesmo que confirmá-lo

**Integração**: veja [fullenrich.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/fullenrich.md) e [leadmagic.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/leadmagic.md)

---

## Clearbit (legado)

O Clearbit foi absorvido pelo HubSpot (Breeze Intelligence). As ferramentas gratuitas dele acabaram em 2025 e o novo acesso independente à API deixou de estar amplamente disponível. Use o enriquecimento do HubSpot se você estiver no HubSpot; caso contrário, use os provedores acima.

**Integração**: veja [clearbit.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/clearbit.md)

---

## Hunter / Snov

**Use para**: descoberta de padrão de e-mail + verificação leve em listas pequenas.

**Pontos fortes do Hunter**:
- Descoberta de e-mail por domínio
- Verificação de entregabilidade embutida
- Plano gratuito razoável para uso eventual

**Pontos fortes do Snov**:
- Localizador de e-mail + campanhas drip (sobreposição com ferramentas de outreach)
- Verificação em massa
- Mais barato que o Hunter em escala

**Atenção a**:
- Ambos são ferramentas de dedução de padrão: a precisão depende de o padrão de e-mail da empresa-alvo ser dedutível
- Sempre passe os resultados por um validador dedicado (Truelist ou similar) antes do outreach

**Integrações**: veja [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md), [snov.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/snov.md)

---

## Truelist

**Use para**: validação de entregabilidade de e-mail antes de adicionar contatos às listas de outreach. Etapa de segurança crítica.

**Pontos fortes**:
- Verificação síncrona de e-mail individual (`/api/v1/verify_inline`) + assíncrona em massa (`/api/v1/verify`)
- Devolve `email_state` (ok / email_invalid / risky / unknown / accept_all) + `email_sub_state` (email_ok / is_disposable / is_role / unknown_error / failed_smtp_check) + sugestões de correção de erros de digitação (did-you-mean)
- Pega domínios catch-all, contas de função, spam traps e provedores descartáveis
- Servidor MCP oficial para fluxos conduzidos por agentes (Claude, Cursor, VS Code)
- SDKs oficiais em 7 linguagens + integrações com frameworks (Django, Laravel, Next.js, Rails, React, Svelte, Vue, WordPress)
- Integrações nativas com Mailchimp, Klaviyo, HubSpot, Zapier, Make, n8n, Clay, Salesforce e mais
- Preço por e-mail verificado

**Por que isso importa**: a reputação do cold email despenca quando a taxa de bounce passa de 2%. Validar antes de enviar é inegociável. Os dados de Apollo/ZoomInfo/Hunter costumam ter 60–80% de precisão; o Truelist pega o resto.

**Integração**: veja [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md)

---

## LinkedIn Sales Navigator

**Use para**: descoberta manual de decisores. O padrão-ouro para prospecção B2B / SaaS, mas só quando usado como ferramenta de pesquisa.

**Pontos fortes**:
- Os dados de decisores mais precisos do mercado
- Mudanças de cargo, posts e sinais em tempo real
- Listas de leads, alertas, buscas salvas
- Créditos de InMail (canal separado do cold email)

**Regras rígidas**:
- **Nunca faça scraping em massa**. O LinkedIn bane scrapers com agressividade. O risco de banimento da conta é real e permanente.
- Use o Sales Nav como interface de pesquisa: abra perfis, leia, anote, registre manualmente os dados-chave.
- Apollo e outras ferramentas alegam ter dados do LinkedIn via parcerias / espelhamento público: verifique a legitimidade da fonte antes de presumir conformidade.

**Integração**: não há MCP nem acesso por API no nível de consumidor. Apenas pesquisa manual.

---

## BuiltWith / Wappalyzer

**Use para**: qualificação por stack de tecnologia (ramificação SaaS).

**BuiltWith**:
- ~50 mil+ tecnologias monitoradas
- API + consultas em massa (pagas)
- Dados históricos (quando o stack mudou)

**Wappalyzer**:
- Extensão de navegador gratuita; API paga
- Cobertura mais leve que a do BuiltWith
- Mais rápido para consultas pontuais

Cruze as duas para sinais de stack com alta confiança.

---

## Crunchbase

**Use para**: sinais de investimento (ramificação SaaS).

**Pontos fortes**:
- O plano gratuito mostra eventos de investimento recentes
- Os planos pagos (Pro / Enterprise) liberam alertas e histórico profundo
- Acesso à API para usuários pagos

**Atenção a**:
- A cobertura é melhor para empresas com VC; empresas bootstrapped e pequenos negócios ficam sub-representados
- Dados autodeclarados: verifique os valores de investimento de forma independente

---

## GitHub (stargazers / forks / watchers)

**Use para**: prospecção por intenção de desenvolvedores. Especialmente poderoso para SaaS de ferramentas para devs: os stargazers de repositórios de concorrentes ou que definem a categoria são sinal de mercado ativo.

**Pontos fortes**:
- API pública, sem preocupação de scraping
- Sinal de alta qualidade (um repositório favoritado = interesse explícito)
- Forks são um sinal ainda mais forte (intenção de modificar, não só de guardar)
- O CLI `github-prospects.js` incluído cuida de paginação + enriquecimento + saída em CSV
- Gratuito, com limite de 5.000 req/h autenticado

**Atenção a**:
- Só ~5–20% dos usuários publicam e-mail: combine com Apollo/Clay/Hunter para enriquecer
- Repositórios muito populares (100 mil+ estrelas) são em grande parte ruído; repositórios menores e mais específicos (5 mil–25 mil) dão melhor densidade de sinal
- A maioria dos prospects são indivíduos, não contatos diretos de empresa: é preciso descobrir a empresa pelo campo `company` ou pelo LinkedIn

**Integração**: veja [github.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/github.md)

---

## Firecrawl / Browserbase (pesquisa em site de um único alvo)

**Use para**: extrair conteúdo, de forma programática, do **site próprio de um prospect** que você já achou por descoberta em plataformas como Google Maps, Yelp ou LinkedIn. Não serve para fazer scraping dessas plataformas em si.

### Firecrawl

- **Melhor para**: "só me dê a página em markdown": checagem da situação do site em Local SMB, extração de páginas sobre/equipe de empresas B2B, extração estruturada de campos
- **Pontos fortes**: baixa sobrecarga, devolve markdown limpo pronto para LLM, lida com a maioria dos sites renderizados em JS, tem servidor MCP
- **API + MCP + SDKs**: Node, Python, Go, Rust

### Browserbase

- **Melhor para**: quando você precisa de um Chromium de verdade: páginas pesadas em JS, diálogos de consentimento de cookies, envio de formulário para chegar a uma página de contato, estado de sessão
- **Pontos fortes**: controle total do navegador via Playwright/Puppeteer; o Stagehand oferece extração em linguagem natural amigável a IA; gravações de sessão para depuração
- **API + MCP (Stagehand) + SDKs**: Node, Python

### A linha crítica de compliance

As duas ferramentas podem tecnicamente apontar para qualquer URL. A regra rígida:

- ✓ **OK**: extrair conteúdo do site próprio de um único negócio (`joescoffeeshop.com`) que você achou por descoberta manual
- ✗ **NÃO OK**: apontá-las para `google.com/maps`, resultados de busca do LinkedIn, listagens do Yelp ou qualquer plataforma cujos termos proíbam a extração em massa

A descoberta acontece nas plataformas (pesquisa manual assistida por navegador). A extração acontece nos sites públicos de cada negócio.

**Integrações**: veja [firecrawl.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/firecrawl.md), [browserbase.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/browserbase.md)

---

## Identificação de visitantes (RB2B, Warmly, Vector)

**Use para**: identificar visitantes anônimos do site como sinais de intenção quente.

**Pontos fortes**:
- Identificação visitante → empresa por pixel
- Alta intenção: a pessoa foi até o seu site, já está em modo de pesquisa
- Alertas por Slack / e-mail em visitas importantes

**Atenção a**:
- Questões de privacidade/GDPR: confira o que a sua política de privacidade informa
- A identificação em nível de pessoa levanta mais preocupações que a de nível de empresa

**Integração**: veja [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md)

## Embutida em uma plataforma de sites (Ploy ◆)

Algumas plataformas de sites identificam visitantes nativamente. O Ploy, um [Verified Partner](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) deste repositório (divulgação, não endorsement), devolve pessoa, empresa, cargo e páginas vistas dos visitantes de sites hospedados nele, com enriquecimento de contato junto.

**Atenção a**:
- Só funciona se o site estiver hospedado no Ploy; para qualquer outro site use uma ferramenta de pixel como RB2B, Warmly ou Vector
- Medido pelo plano (em 2026-10: 50 enriquecimentos por mês no Starter, 1.000 no Pro)
- O Ploy diz que não é preciso banner de consentimento; as mesmas cautelas de privacidade e de nível de pessoa acima continuam valendo, e a decisão jurídica é sua

**Integração**: veja [ploy.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md)

---

## Alternativas gratuitas / só com navegador

Quando o usuário não tem ferramentas pagas, apoie-se em:

- **Google Search**: buscas por nome exato do negócio + cidade + cargo
- **LinkedIn** (manual, sem scraping): páginas de empresa, consulta de funcionários
- **Plano gratuito do Crunchbase**: eventos de investimento
- **Extensão Wappalyzer do navegador**: stack de tecnologia de relance
- **Páginas de subprocessadores e DPA**: os fornecedores que uma empresa diz que tratam os dados dos clientes dela; busque `"subprocessors" "<vendor>"` para achar usuários de uma ferramenta
- **Plano gratuito do Hunter.io**: 25 consultas/mês
- **Google Maps**: para descoberta de Local SMB
- **Sites dos negócios + páginas Sobre**: fonte primária para qualquer afirmação
- **Sites de notícias + press releases**: monitoramento de eventos-gatilho via Google Alerts

Mais lento que os fluxos com ferramentas, mas produz listas menores de alta qualidade se o usuário estiver disposto a fazer o trabalho.

---

## Recomendações de sequência

Um fluxo típico de prospecção com a stack completa:

1. **Definir o ICP** a partir do contexto de marketing do produto (sem ferramentas)
2. **Lista inicial** pelo Apollo ou ZoomInfo (filtro firmográfico)
3. **Enriquecer** com o Clay (cascata: stack de tecnologia, investimento, eventos-gatilho)
4. **Mapeamento de decisores** no LinkedIn Sales Nav (manual)
5. **Descoberta de padrão de e-mail** com o Hunter ou o recurso embutido do Apollo
6. **Validação de e-mail** com o Truelist antes da lista final
7. **Repassar** para a skill cold-email para a copy do outreach

Adapte essa sequência conforme as ferramentas que o usuário realmente tem.
