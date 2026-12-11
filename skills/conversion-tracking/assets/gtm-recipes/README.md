# Receitas de GTM

Contêineres importáveis do Google Tag Manager que geram um arquivo pronto para importar por ferramenta e destino, sem montar tags manualmente (26 detectores x 6 destinos).

## As 2 camadas

**`detect/` (26 receitas, prontas para importar como estão).** Cada uma contém uma tag listener que detecta o momento de conversão de uma ferramenta (formulário enviado, reunião agendada) e envia um evento canônico para o dataLayer, além de um gatilho de evento personalizado para esse evento e variáveis de dataLayer para o ID do formulário ou do agendamento. Os nomes dos eventos estão listados em `../snippets/README.md` e em `event-map.json`.

**`send/` (6 templates, precisam ter valores preenchidos antes da importação).** Cada uma contém a tag que de fato registra a conversão, ligada a um gatilho provisório:

- `send/google-ads.json` - uma tag de conversão do Google Ads mais uma tag Conversion Linker. Tokens a substituir: `__GOOGLE_ADS_CONVERSION_ID__` (apenas dígitos, sem o prefixo AW-), `__GOOGLE_ADS_CONVERSION_LABEL__`, `__DETECTION_EVENT__`, `__RECIPE_LABEL__`. Ela não envia valor nem moeda de conversão, então o Google Ads recorre ao valor padrão da ação de conversão. Para lances por valor (Maximizar valor de conversão, tROAS), abra a tag depois de importar e preencha **Conversion Value** e **Currency Code** (um valor fixo como `150` e `USD`, ou uma variável de dataLayer), ou adicione `{ "type": "TEMPLATE", "key": "conversionValue", "value": "150" }` e `{ "type": "TEMPLATE", "key": "currencyCode", "value": "USD" }` à lista `parameter` da tag antes de importar.
- `send/ga4.json` - uma tag de evento do GA4. Tokens a substituir: `__GA4_MEASUREMENT_ID__`, `__GA4_EVENT_NAME__` (use `generate_lead`, a menos que o usuário tenha um esquema de nomenclatura), `__DETECTION_EVENT__`, `__RECIPE_LABEL__`. Ela pressupõe que uma tag do GA4 já roda no site. Este template envia apenas o evento de conversão, então não pode contar pageviews em dobro.

## Montando uma receita combinada (caminho preferido)

O `../../scripts/build_recipe.py` mescla uma receita de detecção e um template de envio em UM único arquivo importável, com os IDs do usuário injetados:

```bash
python3 ../../scripts/build_recipe.py --tool gravity-forms --send google-ads \
    --conversion-id 123456789 --conversion-label AbCdEfGhIj -o import-me.json
```

Se você é um agente de IA usando este repositório: colete primeiro os IDs do usuário (as referências de configuração em `../../references/` mostram exatamente onde cada ID mora na interface de cada plataforma), rode o script e entregue ao usuário o arquivo único de saída com estas instruções de importação. No Google Tag Manager, vá em Admin, depois Import Container, escolha o arquivo, selecione o workspace existente e escolha MERGE. Depois faça o Preview para testar e Publique.

Sem Python disponível? Faça a mesclagem manualmente: importe a receita de detecção como está, depois abra o template de envio, substitua todo `__TOKEN__`, defina o valor `arg1` do gatilho com o nome do evento da ferramenta e importe-o no mesmo workspace com MERGE.

## Depois da importação

1. Faça o **Preview** no GTM, envie uma entrada de teste e confirme que o evento personalizado dispara e que a tag de conversão dispara junto com ele.
2. **Publique** o workspace. Tags em um workspace não publicado não registram nada.
3. Se o contêiner já tinha uma tag Conversion Linker, exclua a duplicada que a receita adicionou.
4. Os mesmos detectores também são distribuídos, com outros nomes, no toolkit ConversionKit que esta skill adapta. Instale-os a partir de uma única fonte, ou um site rodando as duas pode contar conversões em dobro.

## Consentimento e privacidade

Toda tag em `send/` é distribuída com as **Additional consent checks** do GTM definidas como "Require additional consent for tag to fire" (`consentStatus: NEEDED` no JSON):

| Tag | Tipos de consentimento exigidos |
|---|---|
| Google Ads Conversion | `ad_storage` |
| Conversion Linker | `ad_storage` |
| GA4 Event | `analytics_storage` |
| Meta, TikTok, LinkedIn, Microsoft tags base e tags de conversão | `ad_storage` |

A tag de conversão do Google Ads não exige `ad_user_data` nem `ad_personalization`, porque medir uma conversão não é personalização de anúncios, um visitante que aceita cookies de anúncios mas recusa anúncios personalizados ainda deve ser contado, e a tag do Google aplica as próprias checagens para esses dois tipos.

Os próprios listeners de detecção continuam `NOT_SET`: eles só enviam um evento de dataLayer e não gravam cookies.

**O que acontece com e sem uma configuração de consentimento.** Essas checagens leem o estado de consentimento que uma plataforma de gerenciamento de consentimento (CMP) define via Google Consent Mode, normalmente a partir de uma tag no gatilho Consent Initialization. A API de consentimento do Google trata um tipo de consentimento que ninguém definiu como concedido, e o gtm.js atual se comporta da mesma forma (conferido em outubro de 2026). Então, num site sem configuração de consentimento, essas tags disparam, e onde um banner define o padrão como negado elas ficam retidas até o visitante aceitar. Uma tag retida não reproduz uma conversão que aconteceu antes do consentimento.

Os pixels base disparam em All Pages. Quando o visitante concede o consentimento depois que a página já carregou, o pixel base não tenta de novo sozinho. Adicione um segundo gatilho de disparo, no evento de dataLayer de atualização de consentimento da sua CMP (por exemplo, `cookie_consent_update`), às tags base para que elas carreguem assim que o consentimento chegar.

**Para alterar:** no GTM, abra a tag, depois Advanced Settings, depois Consent Settings, e escolha "No additional consent required" ou edite os tipos listados. Para alterar antes de importar, edite o `consentSettings` da tag no JSON: `{"consentStatus": "NOT_NEEDED"}`, ou `NEEDED` com uma lista `consentType` de itens `{"type": "TEMPLATE", "value": "<consent type>"}`. As tags do próprio Google (Google Ads, Conversion Linker, GA4) também têm checagens de consentimento embutidas, então um site rodando o Consent Mode em modo avançado (pings sem cookies antes do consentimento) pode mudar essas três para "No additional consent required" e deixar o Consent Mode cuidar delas.

## O que as receitas do lado do navegador não conseguem fazer

Essas receitas disparam conversões a partir do navegador do visitante. Bloqueadores de anúncios (uma parcela considerável dos usuários), os limites de cookies do Safari e as recusas de consentimento vão descartar silenciosamente uma parte das conversões reais, e ferramentas embutidas em iframe e o envio para várias plataformas têm limites estruturais. Para a comparação honesta entre as opções do lado do navegador e as server-side, leia `../../references/server-side.md`.

---

*Os snippets de detecção e as receitas de GTM desta skill são adaptados do [toolkit de rastreamento de conversões ConversionKit](https://github.com/ConversionKit/conversion-tracking), de código aberto (MIT), mantido pela equipe por trás da Converly ◆, um Verified Partner deste repositório. Essa equipe os contribuiu aqui sob a mesma licença MIT, com nomenclatura neutra.*
