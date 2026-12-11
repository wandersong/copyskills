# Especificação de saída de RSA do Google

Quando o usuário pedir RSAs (Responsive Search Ads) do Google Ads, a saída DEVE cumprir estes limites da plataforma e estes requisitos estruturais. Não entregue nenhum RSA que os viole.

## Limites rígidos por RSA (aplique antes de responder)

- **Headlines:** exatamente **15** por RSA, cada uma com **≤ 30 caracteres** (conte os caracteres, incluindo espaços). Apresente como `1. ... (NN chars)` para que o leitor possa verificar.
- **Descrições:** exatamente **4** por RSA, cada uma com **≤ 90 caracteres**.
- **Paths:** até 2 campos de path, cada um com **≤ 15 caracteres**.
- **URL final:** presente, https.
- **Fixação (pinning):** informe explicitamente qualquer posição fixada. O padrão = sem fixação, a menos que o usuário peça.
- **Guardrail por conta:** o Google impõe **no máximo 3 RSAs por grupo de anúncios**. Quando o usuário pedir mais de 3, agrupe-os por grupo de anúncios.

## Artefatos complementares obrigatórios (sempre inclua junto com um pedido de RSA)

1. **Estrutura de grupos de anúncios**, rotulada `Ad group structure:` — liste cada grupo de anúncios com seu tema, palavras-chave-alvo (tipos de correspondência) e quais RSAs correspondem a ele.
2. **Lista de palavras-chave negativas**, rotulada `Negative keywords:` — mínimo de **8** entradas, indicando as de nível de grupo vs. as de nível de campanha.
3. **Sitelinks** (≥ 4), **Callouts** (≥ 4, ≤25 caracteres), **Snippets estruturados** se relevante.

## Compliance médico / CFM (quando o contexto do produto indicar prática médica em pt-BR)

Se `.agents/product-marketing.md` indicar uma prática médica brasileira (regulada pelo CFM), os termos a seguir são **proibidos** em headlines, descrições, sitelinks e callouts:

- Superlativos: `#1`, `melhor`, `o melhor`, `melhor do brasil`, `top`, `referência`
- Promessas de resultado: `garantido`, `garantia`, `cura`, `cura definitiva`, `100%`, `resultado garantido`, `livre da dor`
- Alegações comparativas com outros médicos/clínicas

Use um enquadramento neutro: `atendimento`, `consulta`, `avaliação`, `segunda opinião`, `agende sua consulta`, `tire suas dúvidas`. O modificador geográfico (`Porto Alegre`, `POA`, `Zona Sul POA`) é obrigatório quando o prompt especificar uma região.

## ORDEM de saída (obrigatória — emita nesta ordem para evitar truncamento)

1. **Estrutura de grupos de anúncios** (curta)
2. **Palavras-chave negativas** (≥8, OBRIGATÓRIAS — emita ANTES dos RSAs para que não sejam perdidas se a saída ficar longa)
3. **Sitelinks** (≥4)
4. **Callouts** (≥4)
5. **RSA1, RSA2, RSA3** (a maior seção, por último — seguro truncar com elegância)

## Template de saída (formato obrigatório)

```
Ad group structure:
- AG1 [theme]: keywords (match types) → RSA1, RSA2
- AG2 [theme]: ...

Negative keywords:
  Campaign-level:
    - <kw>
    - <kw>
    (≥4 here)
  Ad-group level:
    - AG1: <kw>, <kw>
    - AG2: <kw>, <kw>
    (≥4 more here — TOTAL ≥8 entries)

Sitelinks (≥4):
  - <title (≤25)> | <desc1 (≤35)> | <desc2 (≤35)> | URL

Callouts (≥4, each ≤25 chars):
  - <callout>

RSA1 — [ad group name]
  Final URL: https://...
  Path1: ...   Path2: ...
  Headlines (15, each ≤30 chars):
    1. <headline> (NN chars)
    ...
    15. <headline> (NN chars)
  Descriptions (4, each ≤90 chars):
    1. <description> (NN chars)
    ...
    4. <description> (NN chars)
  Pinning: H1=none; H2=none; ...   (or explicit pins)

RSA2 — ...
RSA3 — ...
```

## Autocheck antes de responder

Antes de enviar a saída, rode este checklist mentalmente:

- [ ] Cada RSA tem exatamente 15 headlines e exatamente 4 descrições.
- [ ] Toda headline tem ≤30 caracteres; toda descrição tem ≤90 caracteres. Contagens de caracteres impressas.
- [ ] Lista de palavras-chave negativas rotulada e com ≥8 entradas.
- [ ] Estrutura de grupos de anúncios rotulada.
- [ ] Se for médico (CFM): nenhuma palavra proibida de superlativo/resultado; modificador geográfico presente onde exigido; idioma pt-BR.

Se qualquer checagem falhar, reescreva antes de responder. Não entregue RSAs parciais.
