# Sourcing, enriquecimento e verificação

Como obter contatos de forma legítima, preencher dados faltantes sem pagar duas vezes nem confiar em dados ruins e verificar cada endereço antes que ele chegue a uma cadência.

## Sourcing sem fazer scraping do LinkedIn

O LinkedIn é onde as pessoas estão, e fazer scraping dele é onde estão os processos judiciais (veja [compliance.md](compliance.md)). O padrão que funciona:

1. **Defina o público no Sales Navigator** (ou na busca do LinkedIn): cargos, senioridade, porte da empresa, setor, geografia, mudanças recentes de cargo, crescimento. Isso é pesquisa, e tudo bem.
2. **Puxe os contatos de uma base licenciada** com os mesmos filtros: Apollo, ZoomInfo, provedores do Clay, Prospeo e similares. Eles têm licença para fornecer os dados e carregam a procedência.
3. **Use o LinkedIn à mão** para as contas Tier 1: confirme que a pessoa ainda ocupa o cargo, leia os posts recentes, decida se vale conectar.

Outras fontes que não envolvem o LinkedIn:

| Fonte | Boa para | Observações |
|--------|----------|-------|
| Sites de vagas via TheirStack ou PredictLeads | Empresas contratando na sua função | Revela também as ferramentas delas |
| Diretórios e marketplaces | Listas de nicho: desenvolvedores de lojas de apps, diretórios de agências, listas de parceiros, categorias de sites de avaliação de software | Confira os termos de cada site; prefira APIs oficiais ou exportações |
| Páginas de clientes de concorrentes | Logos e cases | Públicas, mas use-as como contas, não como argumento ("vejo que vocês usam X") |
| Google Places API | Listas locais e de SMB | O caminho programático em conformidade; veja compliance.md |
| GitHub | Ferramentas para desenvolvedores | Veja a referência da ramificação SaaS |
| Convidados de podcasts, palestrantes de conferências | Líderes que falam em público | Material de pesquisa pronto também |
| Construtores de lista com IA (Exa Websets, Parallel FindAll) | Listas de nicho a partir de uma descrição em linguagem comum ("fintechs Série A que adicionaram uma página de preços este ano") | Precisas, mas incompletas. Em uma avaliação de 2026, a melhor ferramenta achou cerca de um quinto das correspondências possíveis, com alta precisão. Use-as por profundidade, não por cobertura |
| Actors do Apify | Dados estruturados de sites sem API | Escolha actors para sites públicos cujos termos permitam; nunca para o LinkedIn |
| Lookalikes | "Mais empresas como nossos melhores clientes" | `find-similar` do Exa, Ocean.io ou busca por sementes na sua base |

## Enriquecimento: rode os provedores em ordem

Nenhum provedor sozinho encontra todo mundo, e os que mais encontram também devolvem mais dados errados. A abordagem padrão é uma **cascata (waterfall)**: consulte os provedores um de cada vez e pare no primeiro resultado confiante.

1. **Ordene os provedores pela precisão para o seu ICP e depois pela cobertura.** Comparações independentes discordam muito. Diferentes benchmarks de 2025–26 colocaram as mesmas ferramentas em qualquer ponto entre 25% e 87% de taxa de acerto, e os que mais encontravam às vezes tinham quatro vezes a taxa de falsos positivos. Faça o seu próprio bake-off (abaixo).
2. **Pare no primeiro resultado que passar na verificação.** Pagar três provedores pelo mesmo contato é o desperdício mais comum.
3. **Defina um teto de custo por contato** e registre qual provedor preencheu cada campo.
4. **Números de celular são só para Tier 1.** São o campo mais caro e muitos são telefones pessoais (veja as regras de telefone em compliance.md). Para números da UE e do Reino Unido, provedores com dados europeus verificados por humanos tendem a se sair melhor.
5. **Guarde o resultado do enriquecimento nos seus dados, não só na ferramenta de envio**, para poder reverificar depois e responder a solicitações de titulares de dados.

Para regras de aceitação por campo, chaves de cache e como tratar erros versus ausências genuínas de correspondência, veja [enrichment-playbook.md](enrichment-playbook.md). O Clay é a forma comum de orquestrar uma cascata entre muitos provedores. FullEnrich e agregadores semelhantes fazem isso em uma única chamada de API. Construir você mesmo significa chamar a API de cada provedor em sequência.

### Bake-off de provedores

Antes de se comprometer com um provedor ou com uma ordem, teste no seu próprio ICP:
1. Pegue 200 contatos que você já sabe que estão corretos (clientes, conversas recentes).
2. Remova os e-mails e telefones e rode cada provedor candidato.
3. Pontue cada um: **encontrado**, **correto**, **errado** (uma resposta confiante que era falsa), **custo por contato correto**.
4. Ordene a cascata primeiro pelo menor número de respostas erradas e depois pelo custo por contato correto.

Repita a cada trimestre, porque a qualidade dos dados dos provedores muda.

## Verificação

Verifique cada endereço antes que ele chegue a uma cadência. É a proteção mais barata da reputação do remetente.

**Quando verificar**
- Quando você enriquece o contato.
- Logo antes do upload, em toda lista. Revalide até 7 dias antes do envio se a lista ficou parada. Dados B2B decaem de forma constante (estimativas de fornecedores giram em torno de 2% ao mês e 20–30% ao ano).
- Reverifique os contatos do CRM a cada trimestre, e qualquer coisa com mais de 30–60 dias antes de usá-la.

Corte concorrentes, personas erradas, entradas da lista de não contatar e duplicados **antes** de validar, para não pagar créditos por leads que você vai descartar (veja [list-sizing-and-refill.md](list-sizing-and-refill.md)).

**O que fazer com cada resultado**

| Resultado | Ação |
|--------|--------|
| Válido | Envie |
| Inválido, descartável ou spam trap | Suprima em definitivo |
| Endereço de função (info@, hello@, sales@) | Pule por padrão em cadências pessoais. Inclua apenas com um sim explícito para uma campanha específica. Negócios locais que publicam um como contato principal são a exceção usual |
| **Catch-all (accept-all)** | Checagem mais profunda, depois a política padrão abaixo |
| Desconhecido | Tente de novo uma vez mais tarde; não envie se continuar desconhecido |

**Domínios catch-all** aceitam e-mail para qualquer endereço, então a verificação básica não consegue dizer se a pessoa existe. Eles formam uma parcela grande dos domínios B2B (estimativas de fornecedores giram em 15–28%), e muito mais em públicos de fundadores e agências, que usam muito Google Workspace. Em uma lista de 54 endereços desse tipo, 36 voltaram accept-all na checagem padrão. A decisão sobre catch-all pode alterar o tamanho da lista mais que qualquer outra.

**Política padrão para catch-all** (use-a a menos que o usuário opte por algo mais arriscado):
1. **Mantenha só os resultados mais seguros**: válidos, mais os endereços accept-all que uma checagem mais profunda resolve como válidos.
2. **Rode a checagem profunda apenas nos resultados accept-all**, não na lista toda. A checagem profunda usa um verificador que vai além do teste SMTP (BounceBan, Scrubby, a estratégia Enhanced do Truelist e outros combinam sinais adicionais). Alguns verificadores só marcam catch-alls como "arriscados". Na lista de 54 endereços acima, a checagem profunda resolveu 26 dos 36 como válidos, 7 como inválidos e deixou 3 ainda accept-all. Sem ela, dois terços da lista teriam sido descartados ou enviados às cegas.
3. **Descarte o que continuar accept-all** depois da checagem profunda. Envie só se o usuário optar, e então apenas para contas Tier 1, de caixas de entrada separadas e de menor volume, acompanhando os bounces de perto.

Com essa política, um conjunto de campanhas em três marcas teve 11 bounces em cerca de 3.700 envios (0,29%).

**Estimando créditos de validação.** A checagem profunda custa mais que uma checagem padrão (3 créditos por endereço em uma configuração; confira o preço do seu verificador). Estime antes de rodar:

```text
credits = list size × 1 (standard pass) + accept-all count × deeper-pass cost
credits per sendable lead = credits ÷ (valid + resolved-valid)
```

Para a lista de 54 endereços, a 1 crédito por checagem padrão: 54 + 36 × 3 = 162 créditos, dos quais 108 foram para a checagem profunda e compraram 26 leads enviáveis, cerca de 4 créditos cada. A parcela de resultados accept-all é que determina o custo, então estime-a com uma pequena amostra do público antes de validar uma lista inteira. Se a checagem profunda custar mais por lead resolvido do que levantar um novo, levante mais.

**Limites rígidos:** mantenha os bounces abaixo de 2% por campanha (abaixo de 1% é o melhor da categoria) e pause automaticamente acima disso. Veja a referência de entregabilidade da skill cold-email.

### Depois do upload: a armadilha da verificação travada

Uma lista validada ainda pode travar na ferramenta de envio. Subir 70 leads validados para uma ferramenta de envio com a verificação própria ligada colocou todos em um estado pendente que nunca saiu, e nada foi enviado.

- **Faça o upload com a verificação da própria ferramenta de envio desligada** quando a lista já foi validada.
- **Confira uma amostra na ferramenta de envio depois do upload**: abra alguns leads e confirme que o status é ativo (não pendente nem em verificação) e que estão agendados na campanha.
- Se os leads ficarem travados em pendente, remova-os e suba de novo com a verificação da ferramenta desligada, em vez de esperar.

## Lista de supressão

Mantenha uma lista de supressão, sincronizada com todas as ferramentas que enviam (e-mail, LinkedIn, discador, CRM), e consulte-a antes de cada envio:
- Descadastros e opt-outs de qualquer canal
- Hard bounces e endereços inválidos
- Clientes atuais e negócios em aberto (outbound para eles é um problema do time de vendas)
- Concorrentes e parceiros
- Pessoas que responderam "sem interesse", pelo período de espera que você escolher
- Pedidos de não contatar e pedidos de exclusão de dados

Use como chave o e-mail, a URL do LinkedIn e o número de telefone, para que uma pessoa removida em um canal seja removida em todos.

**Lista de não contatar.** Concorrentes, agências e qualquer pessoa que disse não entram em uma lista de não contatar consultada antes de cada upload, não só antes dos envios. Exporte os descadastros da ferramenta de envio para ela em uma agenda (pelo menos antes de cada upload), para que um opt-out em uma campanha ou marca chegue à lista seguinte.

**Deduplique antes de cada upload**, nesta ordem:
1. O workspace de envio (todos que já estão em qualquer campanha lá)
2. A blocklist e a lista de não contatar
3. Campanhas anteriores, inclusive as encerradas
4. Qualquer marca irmã que divida o workspace ou o mesmo público

Depois mantenha **um contato por empresa por campanha**, para que duas pessoas da mesma empresa não recebam a mesma cadência nos mesmos dias.

## Procedência

Todo contato carrega: a fonte (provedor ou URL), a data de coleta, a base legal para contatos da UE/Reino Unido e a data e o resultado da última verificação. Isso responde a "onde você conseguiu meu e-mail?" e viabiliza pedidos de exclusão de dados.
