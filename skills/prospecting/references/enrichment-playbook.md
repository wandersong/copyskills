# Enriquecimento em cascata e reaproveitamento de cache

Carregue este arquivo quando uma lista de prospects precisar de vários provedores de dados, consultas repetidas ou um orçamento de créditos. Mantenha o ICP, a linhagem das fontes, a verificação de contatos e as regras de compliance da skill de prospecção. Isto é um desenho de fluxo de trabalho, não uma nova API nem uma promessa de cobertura.

## Defina a condição de sucesso antes de chamar os provedores

Para cada campo faltante, especifique a entrada necessária, a saída aceitável, a atualidade e o custo máximo. Uma resposta não vazia não basta: um endereço deduzido, uma correspondência com a empresa errada ou um cargo antigo podem falhar na regra de aceitação.

Exemplo: encontrar um contato comercial publicado de uma conta que se encaixa no ICP e depois verificar a entregabilidade separadamente. Um provedor que devolve apenas um nome não concluiu essa tarefa. Não passe para e-mails pessoais só porque os provedores de e-mail corporativo não acharam nada.

Ordene os provedores por adequação ao campo, cobertura observada, custo e latência. Não existe uma ordem universal Hunter/Apollo/FullEnrich. Use as ferramentas já conectadas pelo usuário; uma consulta manual em fonte pública também é uma etapa válida.

## Rode uma cascata, não todos os provedores

1. Normalize as entradas e confira os campos já verificados no CRM.
2. Leia a entrada exata do cache para a primeira consulta ao provedor.
3. Se não houver entrada reaproveitável, faça essa consulta dentro do orçamento autorizado.
4. Valide a identidade e o campo devolvidos; registre a fonte e o horário da consulta.
5. Pare quando a regra de aceitação for satisfeita. Caso contrário, avance para o próximo provedor adequado.
6. Se todas as etapas devolverem resultado inaceitável, mantenha a linha como não resolvida, com o motivo. Não preencha lacunas com valores inventados.

| Resultado da consulta | Próxima ação |
|---|---|
| Resultado atual e aceito | Reaproveite; encerre a cascata deste campo |
| Sem correspondência genuíno | Avance; opcionalmente faça cache da ausência por pouco tempo |
| Entidade errada ou saída inválida | Registre a rejeição; avance se outra fonte puder resolver |
| Erro de autenticação/permissão | Conserte a conexão; não rotule o contato como inexistente |
| Limite de taxa, timeout, queda do provedor | Respeite a orientação de retentativa e o orçamento do provedor; adie ou use uma fonte independente autorizada |
| Falta uma entrada obrigatória | Resolva a identidade primeiro; outra chamada idêntica com entrada vazia não vai ajudar |

Aplique as condições por linha. Um contato já verificado não deve gastar créditos para descobrir o mesmo campo de novo. Etapas dependentes esperam o resultado da anterior; campos faltantes independentes podem rodar em paralelo dentro dos limites do provedor.

No Clay, configure a sequência de provedores, as entradas e as condições de execução usando a [documentação de waterfall](https://university.clay.com/docs/building-a-data-waterfall). A [orientação de workflow](https://university.clay.com/docs/enrichment-in-workflows) deles distingue publicar uma configuração de executá-la e gastar créditos. Outras ferramentas têm a própria semântica de execução documentada.

## Chaves de cache exatas

Use uma chave estruturada com estas dimensões:

```text
workspace/account + provider + endpoint/version + normalized inputs + requested fields/options
```

Mantenha o escopo de conta separado mesmo quando dois clientes consultam o mesmo domínio. Normalize os domínios de forma consistente (maiúsculas/minúsculas, host da URL, ponto final); remova caminhos de URL apenas nas consultas por domínio. Preserve as distinções que um provedor considera significativas: pessoa versus empresa, subdomínio, país, filtros e regras de parte local do e-mail. Uma correspondência aproximada por nome de empresa não é um acerto exato de cache.

Guarde status, campos aceitos, identificadores de entidade, fonte, horário da consulta, validade e resultado da validação. Nunca guarde chaves de API em chaves de cache ou em logs de resultado. Restrinja o acesso aos dados de contato e respeite as exigências de exclusão/retenção.

- **Acerto atual e aceito:** reaproveite sem nova chamada cobrada.
- **Acerto expirado:** atualize os campos que exigem evidência atual; rotule explicitamente qualquer dado provisório defasado.
- **Falha de cache (miss):** consulte o provedor; um 404 documentado de um endpoint de cache pode significar só que o cache não tem a entrada, não que o provedor não achou a empresa.
- **Acerto negativo:** aplique uma validade separada, em geral mais curta; mudar as entradas invalida a correspondência.
- **Erro:** mantenha as falhas operacionais distintas dos registros sem correspondência.

Una os campos aceitos com a procedência, em vez de sobrescrever dados verificados do CRM com nulos ou correspondências mais fracas. Para consultas duplicadas concorrentes, reaproveite uma única requisição em andamento quando houver suporte; proteja a gravação final para que um resultado tardio e mais fraco não substitua um verificado e mais novo.

## Entregável e piloto

Devolva uma tabela com identidade da linha, campo faltante, ordem dos provedores, regra de aceitação, decisão de cache, fonte/data, resultado, status de verificação, custo e motivo de não resolução. Acompanhe o custo por campo aceito e por contato verificado, o reaproveitamento de cache, a taxa de sem correspondência, a taxa de correspondência inválida e a precisão por amostragem. Relate a economia real medida; um cache não garante uma redução específica.

Faça um piloto em linhas representativas antes de uma rodada ampla: acerto atual, acerto expirado, sem correspondência verdadeiro, empresa ambígua, falha de provedor e entrada duplicada. Compare com um controle de provedor único sob a mesma regra de aceitação e o mesmo orçamento. Repasse as linhas qualificadas ao cold-email só depois da verificação do contato; use o playbook de roteamento inbound do revops para envios de formulário em tempo real.

Padrões adaptados do toolkit de GTM engineering de eliasstravik, de licença MIT. Este playbook funciona com provedores já existentes ou com pesquisa manual.
