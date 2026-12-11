# Do Código Entregue ao Marketing

A maioria das atualizações de produto nunca é divulgada porque ninguém as traduz. Os engenheiros escreveram a descrição do PR uns para os outros e, quando o marketing fica sabendo, o momento já passou. Um agente com acesso ao repositório pode fechar essa lacuna toda semana: ler o que foi entregue, decidir o que vale contar e redigir em linguagem de cliente.

## Entradas

Para a janela escolhida (normalmente a última semana, ou desde a última tag de release):
- **PRs mesclados**, com títulos, descrições e issues vinculadas. Eles explicam o *porquê* melhor que os commits.
- **Log de commits** para qualquer coisa mesclada sem PR: `git log --since="1 week ago" --no-merges --pretty=format:"%h %s (%an, %ar)"`
- **Arquivos alterados**, lidos sempre que um título não deixa claro o efeito para o usuário.
- **Release notes ou tags**, se o time já as escreve.
- **Feature flags**: o que está de fato no ar para os clientes versus o que foi mesclado atrás de uma flag.

Divulgue apenas o que os clientes conseguem usar hoje. Tudo o que estiver atrás de uma flag, em beta interno ou ainda não implantado espera.

## Traduza antes de escrever

As mudanças de engenharia são descritas pelo que mudou no código. Os clientes se importam com o que mudou para eles. Para cada mudança, escreva uma linha: **"Agora você pode ___"** ou **"___ não ___ mais."** Se você não conseguir preencher, a mudança é invisível para os clientes. Refatorações, atualizações de dependências, CI e mudanças de testes não entram em nenhum material de marketing.

Depois agrupe as mudanças visíveis pelos níveis da seção Estratégia de Lançamento Contínuo do `SKILL.md`:

| Nível | Mudanças típicas | Saída |
|-------|------------------|-------|
| **Grande** | Nova capacidade, novo plano, grande mudança de fluxo de trabalho | Changelog + post de blog + e-mail + redes sociais + in-app |
| **Média** | Nova integração, melhoria notável de UX, ganho de performance que os clientes sentem | Changelog + e-mail segmentado ou in-app + um post social |
| **Pequena** | Correções, acabamento, pequenas adições | Somente changelog, em lote |

Várias mudanças médias que compartilham um tema ("cinco melhorias nos relatórios") podem ser agrupadas numa única história de nível grande.

## Baseie cada afirmação na mudança

- Diga o que a mudança faz, não o que ela poderia fazer por alguém. "As exportações agora incluem campos personalizados", e não "desbloqueie insights mais profundos".
- Use números somente se vierem da própria mudança (um benchmark no PR, um ganho de velocidade medido). Nunca invente resultados de clientes, adoção ou impacto.
- Se um PR diz que a mudança é parcial ("fase 1", "primeiro passo rumo a"), o anúncio também diz.
- Dê crédito ao usuário que pediu, quando o time faz isso e o usuário concordou.

## Fique atento ao marketing que acabou de ficar errado

Toda mudança entregue também pode tornar falsa uma afirmação existente: um novo limite, um plano renomeado, uma integração removida, uma mudança de preço. Verifique o site, a documentação, as páginas de comparação e os anúncios em busca de afirmações que a mudança contradiz. Em base agendada, este é o loop de claim-drift no `marketing-loops`.

Novas capacidades também abrem nova demanda de busca. Uma nova integração pode merecer a sua própria página ("integração [Produto] + [Ferramenta]"), e uma nova funcionalidade pode responder a buscas ou comparações que o produto não conseguia vencer antes. Adicione isso ao backlog de conteúdo (veja `content-strategy` e `competitors`).

## Formato do resumo semanal

```markdown
## Entregue: [intervalo de datas]

### Para os clientes
- **[Grande]** [Agora você pode ...] (PR #123)
- **[Média]** [Agora você pode ...] (PR #130)
- **[Pequena]** [Corrigido ...] (PR #131, #134)

### Entrada do changelog
## [versão ou data]
### Adicionado
- [Descrição voltada ao cliente]
### Alterado
- [...]
### Corrigido
- [...]

### Rascunhos
- Post de blog: [título provisório], [ângulo], [para quem é]
- E-mail: [opções de assunto] → [segmento]
- Redes sociais: [um post por mudança grande ou média, baseado no seu detalhe mais útil]
- In-app: [mensagem + onde aparece]

### Páginas a atualizar
- [Página]: [afirmação que agora está errada ou incompleta]

### Novas oportunidades de conteúdo
- [Busca ou comparação que a mudança torna vencível]
```

Use os títulos do Keep a Changelog (Added, Changed, Deprecated, Removed, Fixed, Security) para que o changelog continue fácil de percorrer ao longo do tempo.

## Escrevendo os rascunhos

- **Changelog:** uma linha por mudança, escrita para um cliente e no tempo passado ou presente. Linke a documentação para qualquer coisa não óbvia.
- **Post de blog (somente grandes):** o problema que o cliente tinha, o que mudou, como usar (com screenshots) e para quem é. A skill `copywriting` cobre a estrutura; as regras dela sobre marcas de IA se aplicam.
- **E-mail:** abra com a mudança para aquele segmento; um único call to action que leve até a funcionalidade. Veja `emails`.
- **Redes sociais:** um detalhe concreto por post, com um screenshot ou um clipe de 10 segundos da funcionalidade fazendo aquilo. Veja `social`.

Os rascunhos ficam preparados para um humano revisar e enviar. Nada neste fluxo publica por conta própria.
