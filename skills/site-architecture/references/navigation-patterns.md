# Padrões de Navegação

Padrões detalhados de navegação para diferentes tipos de site e contextos.

---

## Navegação do Cabeçalho

### Cabeçalho Simples (4-6 itens)

Indicado para: pequenos negócios, SaaS simples, portfólios.

```
[Logo]   Features   Pricing   Blog   About   [CTA Button]
```

Regras:
- O logo sempre leva à home
- O botão de CTA fica mais à direita, visualmente distinto (botão preenchido, cor contrastante)
- Itens ordenados por prioridade (os mais visitados primeiro)
- A página ativa recebe um indicador visual (sublinhado, negrito, cor)

### Cabeçalho com Mega Menu

Indicado para: SaaS com muitas features, e-commerce com categorias, sites de conteúdo grandes.

```
[Logo]   Product ▾   Solutions ▾   Resources ▾   Pricing   Docs   [CTA]
```

Quando "Product" recebe hover/clique:

```
┌─────────────────────────────────────────────────┐
│  Features           Platform        Integrations │
│  ─────────          ─────────       ──────────── │
│  Analytics           Security       Slack         │
│  Automation          API            HubSpot       │
│  Reporting           Compliance     Salesforce    │
│  Dashboards                         Zapier        │
│                                                   │
│  [See all features →]                             │
└─────────────────────────────────────────────────┘
```

Regras do mega menu:
- 2-4 colunas no máximo
- Agrupe os itens de forma lógica (por área de feature, caso de uso ou público)
- Inclua um link "Ver tudo" no fim
- Não aninhe dropdowns dentro de mega menus
- Mostre descrições nos itens quando os rótulos sozinhos não forem claros

### Navegação Dividida

Indicada para: apps com navegação de marketing e de produto.

```
[Logo]   Features   Pricing   Blog        [Login]   [Sign Up]
├── Marketing nav (left) ──────┘          └── Auth nav (right) ──┤
```

O lado direito trata das ações de autenticação. O lado esquerdo trata da navegação entre páginas.

---

## Navegação do Rodapé

### Rodapé em Colunas (Padrão)

Indicado para: a maioria dos sites. Organize os links em 3-5 colunas temáticas.

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  Product          Resources        Company       Legal   │
│  ─────────        ──────────       ─────────     ─────   │
│  Features         Blog             About         Privacy │
│  Pricing          Guides           Careers       Terms   │
│  Integrations     Templates        Contact       GDPR    │
│  Changelog        Case Studies     Press                 │
│  Security         Webinars         Partners              │
│                                                          │
│  [Logo]  © 2026 Company Name                             │
│  Social: [Twitter] [LinkedIn] [GitHub]                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Rodapé Mínimo

Indicado para: sites simples, landing pages.

```
┌──────────────────────────────────────────────────────────┐
│  [Logo]                                                  │
│  © 2026 Company  ·  Privacy  ·  Terms  ·  Contact        │
└──────────────────────────────────────────────────────────┘
```

### Rodapé Expandido

Indicado para: sites que usam o rodapé para SEO (páginas de comparação, de localização, links de recursos).

```
┌──────────────────────────────────────────────────────────┐
│  Product     Resources    Compare         Use Cases      │
│  Features    Blog         vs Competitor A  For Startups  │
│  Pricing     Guides       vs Competitor B  For Enterprise│
│  API         Templates    vs Competitor C  For Agencies  │
│                                                          │
│  Integrations             Popular Posts                  │
│  Slack       Zapier       How to Do X                    │
│  HubSpot     Salesforce   Guide to Y                     │
│                           Template: Z                    │
│                                                          │
│  [Logo]  © 2026  ·  Privacy  ·  Terms  ·  Security      │
└──────────────────────────────────────────────────────────┘
```

---

## Navegação Lateral

### Barra Lateral de Documentação

Barra lateral esquerda fixa, com seções recolhíveis.

```
Getting Started
  ├── Installation
  ├── Quick Start
  └── Configuration

Guides
  ├── Authentication
  ├── Data Models
  └── Deployment

API Reference
  ├── REST API
  │   ├── Users
  │   ├── Projects
  │   └── Webhooks
  └── GraphQL

Examples
  ├── Next.js
  ├── Rails
  └── Python

Changelog
```

Regras:
- Página atual destacada
- Seções recolhíveis (expandidas por padrão na seção ativa)
- Busca no topo da barra lateral
- Navegação "Anterior / Próxima" página no fim da área de conteúdo
- Fixa na rolagem (não some ao rolar)

### Barra Lateral de Categorias do Blog

```
Categories
  ├── SEO (24)
  ├── CRO (18)
  ├── Content (15)
  ├── Paid Ads (12)
  └── Analytics (9)

Popular Posts
  ├── How to Improve SEO
  ├── Landing Page Guide
  └── Analytics Setup

Newsletter
  └── [Email signup form]
```

---

## Breadcrumbs

### Formato Padrão

```
Home > Features > Analytics
Home > Blog > SEO Category > How to Do Keyword Research
Home > Docs > API Reference > Authentication
```

Regras:
- Separador: `>` ou `/` (seja consistente)
- Todo segmento é um link, exceto a página atual
- A página atual é texto simples (sem link)
- Não inclua a página atual se o título já estiver visível como H1

### Com Schema Markup

```html
<nav aria-label="Breadcrumb">
  <ol itemscope itemtype="https://schema.org/BreadcrumbList">
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/"><span itemprop="name">Home</span></a>
      <meta itemprop="position" content="1" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/features"><span itemprop="name">Features</span></a>
      <meta itemprop="position" content="2" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <span itemprop="name">Analytics</span>
      <meta itemprop="position" content="3" />
    </li>
  </ol>
</nav>
```

Ou use JSON-LD (recomendado):

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Features", "item": "https://example.com/features" },
    { "@type": "ListItem", "position": 3, "name": "Analytics" }
  ]
}
```

---

## Navegação Mobile

### Menu Hambúrguer

Padrão no mobile. Todos os itens da nav se recolhem em um ícone de menu.

Regras:
- Ícone de hambúrguer (três linhas) no canto superior direito ou esquerdo
- Painel em tela cheia ou deslizante
- Botão de CTA visível sem abrir o menu (cabeçalho fixo)
- Busca acessível a partir do menu mobile
- Padrão sanfona (accordion) para itens aninhados

### Barra de Abas Inferior

Indicada para: web apps, PWAs, produtos mobile-first.

```
┌──────────────────────────────────────┐
│                                      │
│           [Page Content]             │
│                                      │
├──────────────────────────────────────┤
│  Home    Search    Create    Profile │
│   🏠       🔍        ➕       👤    │
└──────────────────────────────────────┘
```

Regras:
- 3-5 itens no máximo
- Ícones + rótulos (não só ícones)
- Estado ativo claramente indicado
- A ação mais importante no centro

---

## Antipadrões

### O Que Evitar

- **Itens demais no cabeçalho** (8+): causa paralisia de decisão e a nav fica ilegível em telas menores
- **Dropdown inception**: dropdowns dentro de dropdowns dentro de dropdowns
- **Ícones misteriosos**: ícones sem rótulos, e os usuários não sabem o que significam
- **Nav principal escondida**: enterrar páginas importantes em menus hambúrguer no desktop
- **Nav inconsistente entre páginas**: a nav deve ser idêntica em todo o site (exceto app vs. marketing)
- **Sem pensar no mobile**: nav de desktop que não se traduz para o mobile
- **Rodapé como depósito de sitemap**: 50+ links no rodapé sem organização
- **Breadcrumbs que não batem com as URLs**: o breadcrumb diz "Products > Widget", mas a URL é `/shop/widget-pro`

### Correções Comuns

| Problema | Correção |
|---------|-----|
| Itens demais na nav | Agrupe em dropdowns ou mega menus |
| Usuários não encontram páginas | Adicione busca, melhore os rótulos |
| Bounce alto vindo da nav | Simplifique as escolhas, use rótulos mais claros |
| Páginas de SEO sem link | Adicione ao rodapé ou às seções de recursos |
| A nav mobile está quebrada | Teste em dispositivos reais, use o padrão hambúrguer |

---

## Navegação para SEO

Os links internos na navegação transmitem PageRank. Use isso com estratégia:

- **Os links da nav do cabeçalho são os mais fortes**: coloque ali as suas páginas mais importantes
- **Os links do rodapé passam menos valor**, mas ainda contam: bons para páginas de comparação e de localização
- **Os links da barra lateral** ajudam na autoridade no nível da seção: bons para categorias do blog e seções de docs
- **Os breadcrumbs** dão sinais estruturais aos mecanismos de busca: implemente com schema markup
- **Não use nav só em JavaScript**: os mecanismos de busca precisam de links HTML rastreáveis
- **Use texto âncora descritivo**: "Analytics Features", não apenas "Features"
