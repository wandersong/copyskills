# Kit de Listagem

A maioria dos diretórios, sites de avaliação, registros e awesome lists pede os mesmos 20 a 25 fatos, com limites de tamanho diferentes. Preencha este kit uma única vez antes da primeira submissão e depois copie dele. Isso mantém os fatos consistentes entre as listagens (mesmo nome, URL, preço e categoria em todo lugar), o que ajuda tanto os moderadores quanto os mecanismos de IA a associar as listagens a um único produto.

O kit guarda os fatos e uma versão-base do texto em cada tamanho. A Regra 3 continua valendo: antes de cada tier, adapte a frase de abertura e a ênfase usando `positioning-variations.md`. Mantenha os fatos idênticos; varie o enquadramento.

Salve como `listing-kit.json` (ou `.md`) no repositório ou em uma pasta compartilhada, para que submissões futuras, relançamentos e colegas usem a mesma fonte.

---

## Reúna Antes de Perguntar

Preencha o máximo que puder com o que já existe e pergunte ao usuário apenas o que faltar:

- `package.json`, `README.md` e quaisquer manifestos de plugin ou registro no repositório
- O `<title>` da home, a meta description e as tags Open Graph
- As páginas de preços, privacidade, termos e contato
- Arquivos de logo, favicon e screenshots na pasta public ou assets do repositório
- `.agents/product-marketing.md`, se existir, para público, concorrentes e posicionamento

Sinalize tudo o que não bater entre as fontes (duas taglines diferentes, um preço antigo na página de preços) e pergunte qual está valendo antes de usar.

---

## Template

```json
{
  "product": {
    "name": "",
    "url": "https://",
    "pricing_url": "",
    "privacy_url": "",
    "terms_url": "",
    "contact_url": "",
    "listing_email": "",
    "launch_date": "",
    "company_name_public": "",
    "github_repo": ""
  },
  "copy": {
    "tagline_40": "",
    "tagline_60": "",
    "summary_100": "",
    "summary_160": "",
    "description_500": "",
    "description_150_words": "",
    "awesome_list_line": "- [Name](https://url) - Plain one-line description.",
    "key_features": [],
    "founder_story": ""
  },
  "taxonomy": {
    "primary_category": "",
    "secondary_categories": [],
    "tags": [],
    "alternatives_to": [],
    "audience": "",
    "platforms": []
  },
  "pricing": {
    "model": "free | freemium | free trial | paid | open source",
    "starting_price": "",
    "free_tier": "",
    "checked_on": ""
  },
  "assets": {
    "logo_svg": "",
    "logo_square_1024": "",
    "logo_square_512": "",
    "favicon": "",
    "og_image_1200x630": "",
    "screenshots_1920x1080": [],
    "screenshots_1280x800": [],
    "demo_video_url": ""
  },
  "agent": {
    "mcp_endpoint": "",
    "mcp_registry_name": "",
    "package": "",
    "install_command": "",
    "llms_txt": ""
  }
}
```

### Notas sobre os campos

| Campo | Limite | Notas |
|---|---|---|
| `tagline_40` | 40 caracteres | Sites de lançamento e widgets de badge. Diga o que o produto faz, não um slogan. |
| `tagline_60` | 60 caracteres | Taglines no estilo Product Hunt e campos de título. Nomeie a categoria para casar com a intenção de busca. |
| `summary_100` | 100 caracteres | Campos de descrição curta e a descrição do `server.json` do Official MCP Registry (veja o limite em `agent-registry-files.md`). |
| `summary_160` | 160 caracteres | Campos do tamanho de uma meta description. Para quem é, o que entra, o que sai. |
| `description_500` | ~500 caracteres | Campos com mínimo ou máximo perto de 500. Alguns formulários rejeitam texto abaixo do mínimo, então confira antes de colar. |
| `description_150_words` | ~150 palavras | Descrições longas. Parta dela e adapte por tier com `positioning-variations.md`. |
| `awesome_list_line` | Uma linha | Siga exatamente o formato de cada lista. Sem palavras de hype, sem parâmetros de rastreamento. |
| `alternatives_to` | 3 a 5 nomes | Para AlternativeTo, SaaSHub e campos de "alternativa". Apenas produtos que um comprador realmente compararia. |
| `listing_email` | — | Um endereço de função no domínio do produto (`hello@`, `press@`), não uma caixa pessoal. Veja a higiene de contato na skill principal. |
| `company_name_public` | — | O nome da marca, não uma holding nem uma LLC pessoal, a menos que o diretório exija a entidade legal. |
| `pricing.checked_on` | — | Data da última confirmação do preço. Reverifique antes de um novo lote. |

Conte caracteres, não palavras, nos campos `_40`, `_60`, `_100` e `_160`. Os limites dos formulários são cortes secos, e uma tagline cortada ao meio parece descuido na listagem publicada.

### Escrevendo o texto

- Frases simples e factuais. Moderadores e mantenedores de awesome lists rejeitam texto que parece anúncio.
- Evite palavras de hype ("revolucionário", "perfeito", "que muda o jogo", "libere"), pontos de exclamação e emoji.
- Nomeie entradas, saídas, integrações e limites concretos. "Transforma exportações do Stripe em um relatório mensal de churn" vence "análises poderosas".
- Mantenha só alegações que você consegue sustentar. Não ponha número de usuários, nota nem "nº 1" em uma listagem a menos que esteja atualizado e com fonte.

### Tamanhos dos assets

Deixe estes arquivos exportados e hospedados em URLs estáveis antes do primeiro lote:

| Asset | Tamanho | Usado por |
|---|---|---|
| Logo quadrado | PNG 1024×1024 e 512×512, mais SVG | A maioria dos diretórios; alguns exigem fundo transparente |
| Ícone pequeno | PNG ou WebP de 48 a 64px, mais favicon | Cards de diretório, registros |
| Imagem social | 1200×630 | Prévias de link, alguns sites de lançamento |
| Screenshots | 1920×1080 e 1280×800 | Sites de avaliação, sites de lançamento; alguns limitam o tamanho do arquivo, então mantenha uma cópia comprimida |
| Vídeo de demonstração | 60 a 90 segundos | Product Hunt, sites de avaliação |

---

## Log de Submissões

Mantenha um único log com toda tentativa, inclusive puladas e rejeitadas, e consulte-o antes de iniciar cada diretório para que nada seja submetido duas vezes. O CSV de `submission-tracker-template.csv` serve, ou mantenha os mesmos campos em JSON:

```json
{
  "directory": "AlternativeTo",
  "submit_url": "https://alternativeto.net/manage-item/",
  "tier": 2,
  "status": "submitted | live | rejected | skipped_paid_only | skipped_not_a_fit | needs_human",
  "listing_or_pr_url": "",
  "submitted_on": "2026-11-11",
  "link_check": "unqualified link observed | nofollow | sponsored | ugc | missing | unverified",
  "notes": ""
}
```

Use `needs_human` para tudo em que o agente parou: um CAPTCHA, um login, um pagamento, um acordo legal ou uma categoria incerta.

---

A abordagem de kit único e as regras de submissão por agente da skill principal foram inspiradas na [skill directory-submissions de Ilias Ism](https://github.com/Illyism/seo-skills); o conteúdo aqui foi escrito de forma independente.
