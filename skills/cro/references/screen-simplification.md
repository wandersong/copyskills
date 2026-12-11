# Simplificação de Tela

Use isto quando o usuário pedir para simplificar uma página, hero ou formulário existente, ou disser que a tela está carregada ou poluída. Acrescenta duas checagens à análise de CRO: um teste das três respostas e contagens que tornam "mais simples" verificável. Para reescrever a própria copy, use **copywriting** (incluindo o teste de troca para headlines) e **copy-editing** (o que colocar no lugar de palavras vagas).

## Teste das Três Respostas

A partir apenas da tela, sem nada que o visitante tenha visto antes dela, responda:

1. **O que é?**
2. **O que eu ganho?**
3. **Onde eu ajo?**

Cite as palavras na tela que dão cada resposta. Uma resposta ausente ou vaga é a primeira lacuna a corrigir, antes de qualquer corte. Rode o teste no original e na reescrita: a reescrita precisa responder às três.

## Conte Antes e Depois

Conte as duas versões do mesmo jeito e informe a reescrita com as contagens.

| Contagem | O que incluir |
|---|---|
| Palavras na tela | Toda palavra visível: headline, texto, rótulos de botões e links, placeholders de formulário, palavras dentro de imagens. Deixe de fora os logos. |
| Botões preenchidos | Botões sólidos, de alto contraste. Uma tela com uma única função normalmente precisa de um. |
| Outras saídas | Todo o resto em que um visitante pode clicar ou tocar: itens de navegação, botões secundários, links de texto, ícones de redes sociais. |
| Passos até o resultado | Telas, etapas de formulário ou cliques entre a chegada e o recebimento do que a tela prometeu (o download, a call agendada, o primeiro relatório). |

Informe em uma tabela:

| | Antes | Depois |
|---|---|---|
| Palavras na tela | 64 | 29 |
| Botões preenchidos | 3 | 1 |
| Outras saídas | 11 | 4 |
| Passos até o resultado | 4 | 2 |

As contagens tornam uma reescrita verificável. Não são uma cota, e não existe uma meta fixa de palavras. Corte o que não ajuda o visitante a responder às três perguntas. Mantenha fatos, preços, avisos e divulgações obrigatórias mesmo quando custarem palavras, e, se uma contagem subir (a inclusão de um preço que faltava, por exemplo), diga por quê.

## Rode as Contagens

Salve o texto visível de cada versão como texto simples, um arquivo por tela, com o rótulo de cada botão ou link em sua própria linha. `scripts/` fica dentro do diretório desta skill: chame o script pelo caminho completo a partir do projeto do usuário, para que os arquivos fiquem no projeto:

```bash
node <skill-dir>/scripts/screen-counts.mjs before.txt after.txt
```

O script imprime a contagem de palavras de cada tela e sinaliza jargão, autoelogio e rótulos de botão fracos (uma linha que contém apenas "Submit", "Learn more" e similares), com os números das linhas. Ele sai com código 1 quando a tela "depois" ainda tem uma palavra sinalizada ou um rótulo de botão fraco (com um único arquivo, quando esse arquivo tem um). Uma reescrita mais longa é informada, não reprovada. Use a contagem de palavras dele na tabela. Conte botões, saídas e passos você mesmo, a partir da tela, porque o texto simples não mostra quais linhas são botões. Troque uma palavra sinalizada pelo fato que ela representava, não por um sinônimo.

Método e verificador adaptados do caveman-marketing do time 5dive (MIT), via #893 de @atorn8.
