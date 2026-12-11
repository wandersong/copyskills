# ChatGPT Ads

**Verificado em 6 de dezembro de 2026.** O Ads Manager está em beta e o acesso por conta/mercado varia. Reconfira as fontes oficiais linkadas e a conta real antes de recomendar um controle ou formato. Registre a evidência indisponível como MISSING; não invente benchmarks.

## Quando faz sentido

Considere um teste delimitado quando os compradores pesquisam, comparam ou escolhem produtos/serviços em uma conversa e a sua oferta atende a uma necessidade concreta. Comece com uma landing page útil e um resultado qualificado mensurável. Não trate um novo posicionamento como motivo para ampliar a verba antes de o rastreamento e a oferta funcionarem.

Os anúncios são separados das recomendações orgânicas: pagar por um anúncio não influencia as respostas do ChatGPT. A [visão geral de formato e entrega da OpenAI](https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics) descreve anúncios abaixo das respostas e exclui da entrega usuários dos planos Plus, Pro e Business e contas de menores de 18 anos identificados. Não presuma que todos os usuários do ChatGPT são alcançáveis.

## Segmentação e formatos

- **Controles de entrega:** verifique os países/locais compatíveis da conta, as seleções de plataforma e quaisquer controles de público na [configuração de campanha](https://help.openai.com/en/articles/20001210-creating-campaigns-for-chatgpt-ads). Algumas contas self-serve novas começam com elegibilidade apenas no país de origem. Selecionar mais países não anula essa restrição. Use locais incluídos e exclusões explícitos; uma dica de contexto não consegue impô-los.
- **Relevância:** as [context hints](https://help.openai.com/en/articles/20001521-writing-context-hints-for-chatgpt-ads) do grupo de anúncios descrevem detalhes, necessidades e situações reais do produto. Não são palavras-chave de correspondência exata, segmentação de público garantida nem instruções de posicionamento. Agrupe casos de uso relacionados e atualize os fatos quando a oferta mudar.
- **Criativo padrão:** os formatos de imagem única e de várias imagens compartilham uma headline, uma descrição e uma landing page. Os limites atuais são 50 caracteres de headline e 100 de descrição. Carrosséis de várias imagens usam de 4 a 6 imagens quadradas. Anúncios de feed de produtos são um formato separado, guiado por catálogo. Confira o [guia de formatos atual](https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics) antes de montar os ativos.
- **Sponsored Business Agents:** anunciantes elegíveis podem anexar um agente publicado a uma campanha de otimização de conversão com os chats com agente ativados. Os clientes podem conversar ou visitar o site; publicar o agente por si só não inicia a entrega de anúncios. O acesso está sendo liberado gradualmente. Siga o [guia do Agent builder](https://help.openai.com/en/articles/20001651-setting-up-a-sponsored-business-agent-in-ads-manager), teste fatos do produto, disponibilidade, políticas e perguntas não suportadas, e mantenha dados privados fora das informações/diretrizes do negócio.

## Primeiro teste

1. Confirme o negócio/conta correto, o papel, o acesso ao mercado, a prontidão de cobrança, o teto de verba aprovado e a condição de parada. Revise a configuração completa antes de ativar; o onboarding da primeira campanha pode tornar os anúncios elegíveis para rodar após a revisão, então não publique só para revelar os controles de agendamento.
2. Escolha um caso de uso genuíno, um destino e algumas variações de criativo. Mantenha geografia, oferta e definição de conversão estáveis enquanto testa a mensagem. Use a skill **ad-creative** para a copy.
3. Defina um resultado de negócio, como um lead qualificado ou uma compra concluída. Verifique o objetivo de campanha disponível e o evento de otimização suportado antes de criar a campanha. Encaminhe a configuração de Pixel/CAPI para **conversion-tracking** e preserve as referências reais de clique `oppref` nos redirecionamentos quando disponíveis; nunca fabrique identificadores ou conversões.
4. Acompanhe visitas com tag, resultados de backend/CRM e resultados atribuídos pela plataforma separadamente. Use o mesmo ID de evento para as cópias de navegador/servidor de uma mesma ação quando ambas forem enviadas. Siga as exigências de consentimento e de dados suportados em [Conversion Measurement](https://help.openai.com/en/articles/20001409-conversion-measurement).
5. Compare as janelas de observação concluídas com a meta aprovada de CPA/payback. Mantenha entrega, cliques, resultados qualificados e receita distintos. Pare ou investigue na condição combinada; não escale a partir de CTR ou de uma contagem de chats com agente isoladamente.

## Relatórios e limites atuais

Os [relatórios do Ads Manager](https://help.openai.com/en/articles/20001214-measure-results) incluem métricas de entrega/gasto e conversões atribuídas quando configurados. As colunas Order Created Sales/ROAS usam eventos `order_created` atribuídos; outros eventos não contribuem para essas colunas. Confira as colunas selecionadas e as exportações antes de declarar uma métrica indisponível.

- Impressões/cliques costumam atualizar em cerca de 15 minutos, o gasto em cerca de 7–8 horas, e as conversões atribuídas podem levar de 24 a 48 horas. São estimativas; use o corte de relatório da conta e conte com revisões.
- As conversões usam por padrão a data da interação com o anúncio que recebeu o crédito. Alinhe base de data, fuso horário, evento de conversão e janelas de clique/visualização antes de comparar com o CRM. Os relatórios atuais suportam janelas de clique de 7/14/30 dias e de visualização de 0/1 dia. Essas escolhas de relatório não alteram lances nem otimização.
- Um evento recebido não é prova de atribuição nem de vendas incrementais. Os totais da plataforma podem diferir do seu backend e podem incluir conversões modeladas quando disponíveis; use **attribution** para conciliar, nunca some alegações concorrentes de plataformas.

Se usar o [plugin do Ads Manager](https://help.openai.com/en/articles/20001558-use-the-chatgpt-ads-manager-plugin), distinga o acesso dele da interface completa: ele não recebe valores de conversão e não consegue reportar receita/ROAS. Os diagnósticos de eventos brutos recentes cobrem apenas os últimos 50 eventos dos 15 minutos anteriores. Os fluxos de cobrança/identidade continuam no Ads Manager, e a criação de anúncios de business agent não é suportada pelo plugin. As revisões recorrentes são somente leitura. Trate qualquer escrita de acompanhamento suportada como uma proposta separada: confirme a conta exata, a mudança proposta, o gasto e os ativos públicos antes de agir.
