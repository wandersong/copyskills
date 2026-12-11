# Prospecção e Outreach

Como montar uma lista de prospects, qualificá-la, escrever um outreach que as pessoas respondam e acompanhá-lo para que ninguém receba o pitch duas vezes.

## Montando a Lista

Comece pela página-alvo e vá para fora:

1. **Link gap dos concorrentes.** Puxe os domínios de referência das três a cinco páginas que ranqueiam acima da página-alvo. Os domínios que linkam para dois ou mais concorrentes, mas não para você, são os prospects mais quentes (Ahrefs Link Intersect, Semrush Backlink Gap ou uma comparação de backlinks do DataForSEO).
2. **Páginas citadas por IA.** Rode os prompts-alvo e registre as páginas de terceiros que os mecanismos citam. Adicione todas as que tratam da categoria.
3. **Buscas por tática.** Menções sem link, páginas de recursos, links quebrados e listas "best X", usando as buscas de [tactics.md](tactics.md).
4. **Relacionamentos.** Parceiros, integrações, clientes, fornecedores e organizadores de eventos.

Deduplique por domínio e mantenha a página específica de cada domínio, porque o outreach é sobre uma página.

## Qualificando

Pontue cada prospect antes de escrever. Descarte tudo o que reprovar nos dois primeiros.

| Checagem | Passa | Reprova |
|---|---|---|
| **Relevância** | Os leitores poderiam plausivelmente precisar do produto, ou a página cobre a categoria | Tema não relacionado, qualquer que seja o domain rating |
| **Legitimidade** | Tráfego orgânico real, autores identificados, padrões editoriais | Links de saída majoritariamente com âncoras comerciais não relacionadas, "write for us" em todo assunto, preços de links listados |
| **Citação em IA** | Os mecanismos citam esta página para os prompts-alvo | Não citada (não reprova, apenas pontua menos) |
| **Valor para a página-alvo** | Um link aqui chegaria a uma página que precisa de autoridade | Linkaria apenas a home |
| **Alcançabilidade** | Uma pessoa identificada é responsável pela página | Apenas um formulário genérico |

O domain rating e pontuações semelhantes são estimativas de terceiros. Use-os para ordenar, nunca como o teste de qualificação.

## Escrevendo o Outreach

Regras que valem para toda tática:

- **Comece pela página deles.** Cite a página e o que você notou nela. Se você não consegue nomear algo específico, o prospect ainda não está qualificado.
- **Um único pedido.** Escolha um: um link, uma atualização ou uma avaliação.
- **Facilite.** Dê a URL exata e, no caso de uma correção, o local exato na página deles.
- **Ofereça algo real** quando tiver: um dado para o artigo deles, um link quebrado corrigido, uma citação de especialista, uma conta grátis para avaliar. Não ofereça dinheiro por um link em um pitch frio. Placements pagos são outra rota, com as suas próprias checagens em [risk-policy.md](risk-policy.md).
- **Mantenha abaixo de 100 palavras.** Editores passam o olho.
- **Um follow-up**, cerca de uma semana depois. Depois pare. Veja **cold-email** para limites de envio, entregabilidade e tratamento de descadastro.

### Menção sem link

```
Assunto: Obrigado por incluir a [marca] em [título do artigo]

Olá, [nome],

Obrigado por mencionar a [marca] em "[título do artigo]". O trecho sobre [detalhe específico] ficou perfeito.

Você poderia linkar a menção para [URL específica]? Ela mostra [o que o leitor encontra ali], o que combina com aquela seção.

[nome do remetente]
```

### Link quebrado

```
Assunto: Link quebrado em [título da página]

Olá, [nome],

O link para [nome do recurso morto] na seção "[título da página]", em [página deles], retorna um 404.

Se quiser uma substituição, o nosso [nome do ativo] cobre o mesmo [tema], atualizado para [ano]: [URL]. De qualquer forma, queria avisar.

[nome do remetente]
```

### Avaliação em "Best X"

```
Assunto: [produto] para a sua [título da lista]

Olá, [nome],

A sua "[título da lista]" é um dos guias que as pessoas usam para escolher uma ferramenta de [categoria]. Somos a [produto], feita para [público e caso de uso específicos].

Se você for atualizá-la, posso enviar uma conta grátis, os preços e screenshots para você avaliar por conta própria.

[nome do remetente]
```

### Página de recursos

```
Assunto: Um recurso para a sua página [título da página]

Olá, [nome],

A sua página [título da página] lista [tipo de recursos] para [público]. O nosso [nome do ativo] ([URL]) é um [o que é] gratuito que [o que faz por esse público].

Se couber na lista, ficaria feliz em vê-lo ali.

[nome do remetente]
```

Reescreva cada rascunho para a página específica. Templates enviados sem alteração parecem templates.

## Acompanhamento

Mantenha uma única planilha para que ninguém seja contatado duas vezes e os resultados possam ser medidos:

| Coluna | O que vai nela |
|---|---|
| Domínio e página | A URL exata |
| Tática | Menção, link quebrado, lista, recurso, parceiro, guest |
| Página-alvo | Para qual das suas páginas o link deve ir |
| Citada por IA? | Sim ou não, e para qual prompt |
| Contato | Nome, cargo, como foi encontrado |
| Status | Qualificado, redigido, aprovado, enviado, follow-up feito, respondeu, com placement, recusou |
| Datas | Enviado, follow-up, placement |
| Resultado | Link (followed, nofollow, sponsored), apenas menção ou nenhum |

O loop de prospecção de backlinks da skill **marketing-loops** lê esta planilha como o seu estado, de modo que uma rodada semanal consegue pular quem já foi contatado.
