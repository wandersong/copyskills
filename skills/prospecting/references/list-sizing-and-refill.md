# Dimensionamento de lista e reposição

Como dimensionar e segmentar uma lista quando o outbound roda como experimento, e como manter uma campanha em andamento abastecida sem deixar entrar leads não validados ou que não combinam.

Para testar se um sinal funciona, veja [signal-testing.md](signal-testing.md). Para validação e deduplicação, veja [sourcing-and-enrichment.md](sourcing-and-enrichment.md).

## Primeiro o segmento, depois a fonte

Monte uma lista por segmento ou por sinal, não uma lista grande. Em um projeto, o segmento estreito e específico teve cerca de 3× mais respostas humanas por lead contatado do que o amplo (5,9% contra 2,1%). Um segmento é estreito quando um único problema serve para todo ele.

Antes de puxar um único lead, escreva a dor do segmento em uma linha: "[Quem] tem dificuldade com [problema] porque [motivo]." Se duas partes da lista precisam de linhas diferentes, são dois segmentos.

## Tamanho da coorte

| Motion | Coorte padrão | Por quê |
|--------|----------------|-----|
| SaaS / B2B | Cerca de 80 leads | Grande o bastante para ler, pequena o bastante para descartar |
| Local SMB | Cerca de 100 leads | Taxas de resposta menores exigem mais envios por leitura |

Abaixo de cerca de 25 leads, uma coorte não consegue dizer nada sozinha. Em um conjunto de rodadas, foram montadas listas de 1, 17, 19, 26, 37, 54 e 73 leads para sinais diferentes; as que ficaram abaixo de 25 só puderam ser lidas junto com outras. Para uma lista tão pequena:

- **Una** com outra lista que compartilhe a mesma linha de dor e a mesma oferta, mantendo o `signal_name` para que a leitura ainda consiga separá-las, ou
- **Espere** a próxima onda para completá-la.

Uma campanha de 1 a 20 leads não vale a pena sozinha. Anote a quantidade de leads por segmento antes do lançamento, ao lado da data da leitura. Um piloto dividido entre um sinal e um braço de controle é a exceção: rode-o pequeno para captar um efeito grande e diga isso de antemão (veja [signal-testing.md](signal-testing.md)).

## Ordem das operações

A validação consome créditos, então corte antes de validar:

1. **Levante** candidatos de um segmento.
2. **Corte os não-fits óbvios**: concorrentes, persona errada, fora do ICP e qualquer pessoa na lista de não contatar.
3. **Deduplique** nesta ordem: o workspace de envio, a blocklist, campanhas anteriores e qualquer marca irmã que divida o workspace. Mantenha um contato por empresa por campanha.
4. **Valide** o que sobrou (veja a política de catch-all em [sourcing-and-enrichment.md](sourcing-and-enrichment.md)).
5. **Etiquete e roteie**: persona, onda, ferramenta de origem, sinal, data do sinal.

## Reposição semanal

Uma campanha em andamento precisa de leads novos. Reponha-a do mesmo jeito toda semana:

1. **Puxe** novos candidatos das mesmas fontes e filtros.
2. **Deduplique** contra o workspace, a blocklist, campanhas anteriores e marcas irmãs.
3. **Etiquete cada lead com uma persona** usando os pacotes de sinais de persona abaixo.
4. **Valide** e revalide tudo que ficou parado por mais de 7 dias antes do upload.
5. **Roteie** cada lead para a campanha da sua persona.
6. **Segure o resto.** Leads cuja persona ainda não tem campanha vão para um arquivo de espera, não para a campanha mais próxima. Quando o arquivo de espera atinge o tamanho de uma coorte, ele vira uma campanha.
7. **Defina a variável `wave`** (`w1`, `w2`, ...) em todo lead, para que as reposições dentro de uma mesma campanha continuem separáveis na leitura.

## Reposição com gate vs. sem gate

| | Reposição com gate | Top-up automático sem gate |
|---|---|---|
| O que é | A receita semanal acima | O localizador de leads embutido na ferramenta de envio adiciona leads à campanha |
| Validação | Seu validador e sua política | Pula o seu validador |
| Roteamento por persona | Sim | Não |
| Use para | O abastecimento principal | Apenas como reserva de volume |

**Pause primeiro o top-up sem gate** quando os bounces subirem, antes de mexer em qualquer outra coisa. Os leads dele são os que pularam a validação. Etiquete os leads dele com `source_tool` e `wave` próprios para que possam ser lidos e cortados separadamente.

## Pacotes de sinais de persona

Um pacote de sinais de persona é o conjunto de regras escritas para etiquetar um lead em uma persona. Ele deixa a etiquetagem rápida e consistente e permite que a reposição semanal rode sem decisões subjetivas.

```markdown
## Persona: [nome, ex.: founder_agency]

**Regras de cargo:** [incluir: Founder, Owner, Managing Director] [excluir: Intern, Assistant]
**Regras de empresa:** [setor, faixa de porte, geografia, modelo de negócio] [excluir: concorrentes, agências parceiras]
**Regras de sinal:** [quais sinais qualificam, com a janela de atualidade de cada um]
**Linha de dor:** [uma linha: quem tem dificuldade com o quê e por quê]
**Campanha-alvo:** [nome da campanha, ou "hold" se ainda não houver]
```

Um pacote por persona. Um lead que não combina com nenhum pacote vai para o arquivo de espera; um lead que combina com dois vai para o de sinal mais forte.

## Colunas da planilha de leads

Acrescente estas a toda planilha de leads de outbound rodado como experimento, junto com as colunas padrão do SKILL.md:

```csv
persona,wave,source_tool,signal,signal_date
```

## Erros comuns

- Levantar uma lista ampla e segmentá-la depois.
- Rodar uma campanha de 15 leads e ler a taxa de resposta dela como resultado.
- Validar antes de cortar concorrentes e duplicados, pagando por leads que vão ser descartados.
- Empurrar uma persona sem correspondência para a campanha mais próxima em vez de para o arquivo de espera.
- Deixar o top-up sem gate rodando enquanto os bounces sobem.
- Misturar ondas de reposição sem o campo `wave`, de modo que a leitura não distingue a semana 1 da semana 4.
