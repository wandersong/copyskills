# Modo Landscape

Compare de três a cinco concorrentes lado a lado antes de fazer o teardown de qualquer um deles. Um único teardown mostra o que uma empresa fez. Um landscape mostra o que a categoria inteira faz, quais plays são o mínimo esperado, quais são a aposta de uma só empresa e onde ninguém está jogando.

## Conteúdo
- Quando rodar
- Rodar a comparação
- Ler a matriz
- Adicionar as colunas pagas e de leitura manual
- Escolher quem estudar
- A entrega do landscape

---

## Quando Rodar

- O usuário cita vários concorrentes ou pergunta "o que todo mundo na minha categoria está fazendo?"
- Antes de um teardown completo, para escolher a empresa que mais vale a pena estudar.
- Quando o usuário não tem um concorrente principal claro e precisa ver o campo primeiro.

Use de três a cinco concorrentes. Menos de três não forma padrão; mais de seis vira ruído.

## Rodar a Comparação

```bash
node <skill-dir>/scripts/teardown.mjs compare a.com b.com c.com --you yours.com --out teardowns/landscape/matrix.csv
```

Para cada domínio, o `compare` lê, tudo gratuitamente:

- **Scripts da home:** pixels de anúncios, analytics, testes, indicação e ferramentas de ciclo de vida (das assinaturas do `stack`, apenas a home atual)
- **DNS:** plataformas de e-mail marketing, verificações de contas de anúncios e redes sociais e as plataformas por trás de subdomínios de marketing
- **Sitemap:** famílias de páginas com 10 ou mais páginas (templates, integrações, comparações, clientes, um site localizado)
- **Contratação:** os canais de marketing em um quadro público do Greenhouse, Lever ou Ashby (do `jobs`)

Ele devolve:

| Campo | Significado |
|---|---|
| `everyone` | Sinais que todo concorrente apresenta. O mínimo esperado nesta categoria |
| `most` | Sinais que pelo menos metade deles apresenta |
| `only_one` | Sinais que uma empresa apresenta e as demais não. Cada um é uma aposta, que vale verificar em um teardown completo |
| `you_missing` | Sinais que pelo menos metade deles apresenta e o usuário não (precisa de `--you`) |
| `you_unchecked` | Lacunas em uma fonte que não pôde ser lida para o site do usuário (home, sitemap ou quadro de vagas). Desconhecido, não ausente: verifique manualmente |
| `you_only` | Sinais que o usuário apresenta e nenhum concorrente apresenta |
| `profiles` | Por empresa: headline, provável setor, tamanho do sitemap, principais famílias de páginas, vagas abertas por função |

O CSV é a matriz completa: uma linha por sinal, uma coluna por domínio.

## Ler a Matriz

- **O mínimo esperado que o usuário não tem** são os primeiros gaps a fechar, mas só quando fazem sentido para o estágio do usuário. Todo concorrente rodando um pixel da Meta diz que o canal é normal aqui, não que o usuário deva começar amanhã.
- **A aposta de uma única empresa** é a linha mais interessante. Verifique se essa empresa está crescendo mais rápido que as outras (estimativas de tráfego do mesmo fornecedor, ou `adoption` para ferramentas de desenvolvedor). Uma aposta mais crescimento mais rápido é o teardown a rodar primeiro.
- **Ninguém faz** é uma faixa livre ou um beco sem saída. Uma família de páginas ausente pode ser demanda de busca inexplorada, ou pode ter sido tentada e abandonada. Verifique o `sitemap-growth` ou o Wayback em busca de uma família que existiu e foi removida e confira o volume de busca antes de chamá-la de oportunidade.
- **As linhas de contratação antecipam o resto.** Um concorrente contratando para SEO ou parcerias hoje mostrará essas famílias de páginas ou programas daqui a três a seis meses.
- **Sinais são Observados; estratégia é Inferida.** "Tem um pixel da Meta" é Observado. "Roda anúncios na Meta" exige a biblioteca de anúncios. "Os anúncios da Meta impulsionam o crescimento deles" exige um teardown completo.

## Adicionar as Colunas Pagas e de Leitura Manual

O `compare` cobre o que é gratuito e rápido. Adicione estas colunas manualmente ou com as ferramentas do usuário, rotuladas com fonte e data:

| Coluna | Fonte |
|---|---|
| Estimativa de tráfego e tendência de 12 meses | Um único fornecedor para todas as empresas (DataForSEO, Semrush, Ahrefs ou Similarweb) |
| Parcela não marca e principal família de páginas por tráfego | A mesma ferramenta de SEO |
| Anúncios ativos por rede | `sc-ads` ou os links das bibliotecas de anúncios do `ads` |
| Share of voice em respostas de IA | O rastreador de prompts da etapa 2, o mesmo conjunto de prompts para todas |
| Preços: preço de entrada, plano gratuito, trial | Cada página de preços, na mesma data |
| Quantidade de reviews e nota | `reviews` para lojas de apps; G2, Capterra ou Trustpilot manualmente |
| Posicionamento | O `headline` de cada perfil, lado a lado |

## Escolher Quem Estudar

Ranqueie os concorrentes por: taxa de crescimento (mesmo fornecedor), número de apostas `only_one` que possuem e proximidade com o comprador do usuário. Recomende uma empresa para um teardown completo e diga por que em uma linha.

## A Entrega do Landscape

`teardowns/landscape/landscape.md`:

1. **O campo:** uma linha por empresa com headline, tendência de tráfego e vagas abertas
2. **O mínimo esperado:** o que todos fazem e quais desses itens o usuário não tem
3. **Apostas:** os sinais exclusivos de cada empresa, com a indicação de se essa empresa está crescendo mais rápido
4. **Faixas livres:** o que ninguém faz, cada uma verificada contra a demanda de busca e o Wayback
5. **Onde cada um é fraco:** a principal reclamação ou lacuna por empresa (veja [weak-spots.md](weak-spots.md))
6. **Recomendação:** a empresa a estudar primeiro e o gap a fechar neste mês, com a skill que o executa
