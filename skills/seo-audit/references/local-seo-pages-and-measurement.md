# Páginas de unidade e mensuração

Use quando o pedido incluir páginas locais, schema ou relatórios de desempenho.

## Conteúdo de página que ajuda o cliente local

Para uma unidade real, voltada ao cliente, inclua dados corretos de localização/contato, horários, serviços disponíveis ali, links de agendamento/ligação, orientações de acesso/estacionamento quando conhecidas, evidências da equipe ou da unidade e informações úteis sobre a região/serviço. Faça link a partir de um índice de unidades e das páginas de serviço relevantes.

Para cobertura de serviço sem escritório, explique a disponibilidade real, as restrições, as políticas de deslocamento ou de chamado, exemplos relevantes de trabalhos locais quando houver e um caminho claro para contato. Diga que é uma área de atendimento. Não exiba um endereço falso nem sugira uma filial com equipe.

Exemplo de decisão: um encanador tem uma base operacional e atende duas cidades vizinhas. Uma única página honesta de cobertura pode bastar. Páginas separadas por cidade só se justificam por informação ou evidência adicional útil; nenhuma das cidades merece automaticamente outro Perfil da Empresa.

Antes de escalar, confirme uma fonte de dados estável e diferenças significativas entre as páginas. Confira a [política atual de doorway abuse](https://developers.google.com/search/docs/essentials/spam-policies#doorway-abuse). Encaminhe templates justificados para programmatic-seo e a hierarquia para site-architecture; consolide as páginas quando as variantes propostas não agregarem valor.

## Dados estruturados locais

Use o subtipo de LocalBusiness mais específico e correto e um identificador estável para cada unidade real. Combine com os fatos visíveis na página; conecte a URL da unidade, o telefone público, os horários e as coordenadas físicas quando aplicável. Não marque cidades atendidas como filiais inventadas nem publique um endereço residencial oculto via JSON-LD.

Distinção importante: o Schema.org pode descrever um negócio sem satisfazer os requisitos de rich result do Google. A [documentação de LocalBusiness](https://developers.google.com/search/docs/appearance/structured-data/local-business) do Google exige um endereço para esse recurso de busca. Para um negócio que não pode publicá-lo, preserve a privacidade e explique que o requisito do rich result não foi atendido; não fabrique um endereço nem prometa elegibilidade apenas com `areaServed`.

A marcação de avaliações autoproclamadas de LocalBusiness não rende estrelas de avaliação só porque o negócio exibe depoimentos. Não importe a nota de um perfil para a marcação como atalho para ganhar estrelas.

Use o schema para a implementação. Valide a página renderizada e as ferramentas de teste relevantes e depois verifique se a marcação publicada corresponde ao conteúdo público. Uma busca de texto sem scripts não é prova suficiente de que um JSON-LD injetado por JavaScript está ausente. A validação não garante exibição nem mudança no ranqueamento do local pack.

## Meça os resultados para o cliente

Mantenha uma linha de base por unidade e período:

| Métrica | Evidência | Limites de interpretação |
|---|---|---|
| Ligações/agendamentos/leads qualificados | CRM ou resultados confirmados pelo dono | Deduplique; a atribuição pode estar incompleta |
| Interações no perfil | Exportação de desempenho do Perfil da Empresa disponível | Interação não é uma venda concluída |
| Consultas/páginas locais orgânicas | Relatórios de consulta/página do Search Console | Limites de privacidade e agregação restringem o detalhe |
| Ações no site vindas de links do perfil | Analytics com tags de campanha consistentes | Consentimento, bloqueadores e tagueamento podem afetar as contagens |
| Visibilidade local | Observações comparáveis de consulta/localização | Distância, personalização e volatilidade importam |

Use uma convenção consistente de tags para os links de site do perfil, mantendo estável a URL canônica da unidade. Teste se os redirects e os fluxos de agendamento preservam a atribuição necessária. Para rastreamento de ligações, mantenha um contato comercial genuíno e acessível e verifique as regras atuais de telefone da plataforma; não substitua às cegas os números canônicos das citações.

Revise as mudanças comparando com um período equivalente, a sazonalidade, alterações de horário de funcionamento e a capacidade de atendimento. Registre o que mudou e quando. Trate um aumento de visibilidade como uma observação, não como prova de causalidade ou de receita adicional. Defina com o usuário o prazo de acompanhamento em vez de prometer um prazo universal de recuperação.
