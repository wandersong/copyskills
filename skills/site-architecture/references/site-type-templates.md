# Templates por Tipo de Site

Templates completos de hierarquia de páginas, com árvores ASCII, mapas de URLs e recomendações de navegação para os tipos de site mais comuns.

---

## Site de Marketing de SaaS

### Hierarquia de Páginas

```
Homepage (/)
├── Features (/features)
│   ├── Feature A (/features/feature-a)
│   ├── Feature B (/features/feature-b)
│   └── Feature C (/features/feature-c)
├── Pricing (/pricing)
├── Customers (/customers)
│   ├── Case Study 1 (/customers/company-name)
│   └── Case Study 2 (/customers/company-name-2)
├── Resources (/resources)
│   ├── Blog (/blog)
│   │   └── [Posts] (/blog/post-slug)
│   ├── Templates (/resources/templates)
│   │   └── [Template] (/resources/templates/template-slug)
│   └── Guides (/resources/guides)
│       └── [Guide] (/resources/guides/guide-slug)
├── Integrations (/integrations)
│   └── [Integration] (/integrations/integration-name)
├── Docs (/docs)
│   ├── Getting Started (/docs/getting-started)
│   ├── Guides (/docs/guides)
│   └── API Reference (/docs/api)
├── About (/about)
│   ├── Careers (/about/careers)
│   └── Contact (/contact)
├── Compare (/compare)
│   └── [Competitor] (/compare/competitor-name)
├── Privacy (/privacy)
└── Terms (/terms)
```

### Mapa de URLs

| Página | URL | Local na Nav | Prioridade |
|------|-----|-------------|----------|
| Homepage | `/` | Cabeçalho (logo) | Crítica |
| Features | `/features` | Cabeçalho | Alta |
| Páginas de feature | `/features/{slug}` | Dropdown do cabeçalho | Média |
| Pricing | `/pricing` | Cabeçalho | Crítica |
| Customers | `/customers` | Cabeçalho | Média |
| Cases | `/customers/{slug}` | Dropdown de Customers | Média |
| Blog | `/blog` | Cabeçalho (Resources) | Alta |
| Posts do blog | `/blog/{slug}` | — | Média |
| Integrations | `/integrations` | Cabeçalho | Média |
| Docs | `/docs` | Cabeçalho | Média |
| Compare | `/compare/{slug}` | Rodapé | Alta (SEO) |
| About | `/about` | Rodapé | Baixa |
| CTA de Pricing | `/pricing` | Cabeçalho (botão de CTA) | Crítica |

### Navegação

**Cabeçalho (6 itens + CTA)**: Features | Pricing | Customers | Resources | Integrations | Docs | [Get Started]

**Colunas do rodapé**:
- Produto: Features, Pricing, Integrations, Changelog, Security
- Recursos: Blog, Templates, Guides, Case Studies
- Empresa: About, Careers, Contact, Press
- Jurídico: Privacy, Terms, Security

---

## Site de Conteúdo / Blog

### Hierarquia de Páginas

```
Homepage (/)
├── Blog (/blog)
│   ├── [Category: Topic A] (/blog/category/topic-a)
│   ├── [Category: Topic B] (/blog/category/topic-b)
│   ├── [Category: Topic C] (/blog/category/topic-c)
│   └── [Posts] (/blog/post-slug)
├── Newsletter (/newsletter)
├── Resources (/resources)
│   ├── Guides (/resources/guides)
│   │   └── [Guide] (/resources/guides/guide-slug)
│   └── Tools (/resources/tools)
│       └── [Tool] (/resources/tools/tool-slug)
├── About (/about)
├── Contact (/contact)
├── Privacy (/privacy)
└── Terms (/terms)
```

### Mapa de URLs

| Página | URL | Local na Nav | Prioridade |
|------|-----|-------------|----------|
| Homepage | `/` | Cabeçalho (logo) | Crítica |
| Índice do blog | `/blog` | Cabeçalho | Alta |
| Categorias | `/blog/category/{slug}` | Dropdown do cabeçalho | Média |
| Posts | `/blog/{slug}` | — | Média |
| Newsletter | `/newsletter` | Cabeçalho (CTA) | Alta |
| Guias | `/resources/guides` | Cabeçalho | Média |
| About | `/about` | Cabeçalho | Baixa |

### Navegação

**Cabeçalho (4 itens + CTA)**: Blog | Resources | About | Contact | [Subscribe]

**Barra lateral** (no blog): Categorias, Posts Populares, Cadastro na newsletter

---

## E-commerce

### Hierarquia de Páginas

```
Homepage (/)
├── Shop (/shop)
│   ├── Category A (/shop/category-a)
│   │   ├── Subcategory (/shop/category-a/subcategory)
│   │   │   └── [Product] (/shop/category-a/subcategory/product-slug)
│   │   └── [Product] (/shop/category-a/product-slug)
│   ├── Category B (/shop/category-b)
│   │   └── [Product] (/shop/category-b/product-slug)
│   └── Category C (/shop/category-c)
│       └── [Product] (/shop/category-c/product-slug)
├── Collections (/collections)
│   └── [Collection] (/collections/collection-slug)
├── Sale (/sale)
├── Blog (/blog)
│   └── [Posts] (/blog/post-slug)
├── About (/about)
│   └── Our Story (/about/our-story)
├── Help (/help)
│   ├── FAQ (/help/faq)
│   ├── Shipping (/help/shipping)
│   ├── Returns (/help/returns)
│   └── Contact (/contact)
├── Cart (/cart)
├── Account (/account)
├── Privacy (/privacy)
└── Terms (/terms)
```

### Mapa de URLs

| Página | URL | Local na Nav | Prioridade |
|------|-----|-------------|----------|
| Homepage | `/` | Cabeçalho (logo) | Crítica |
| Shop | `/shop` | Cabeçalho | Crítica |
| Categorias | `/shop/{category}` | Mega menu do cabeçalho | Alta |
| Produtos | `/shop/{category}/{product}` | — | Alta |
| Coleções | `/collections/{slug}` | Cabeçalho | Média |
| Sale | `/sale` | Cabeçalho (destacado) | Alta |
| Carrinho | `/cart` | Cabeçalho (ícone) | Crítica |
| Conta | `/account` | Cabeçalho (ícone) | Média |

### Navegação

**Cabeçalho (5 itens + carrinho/conta)**: Shop (mega menu) | Collections | Sale | Blog | Help | [ícone do Carrinho] [ícone da Conta]

**Mega menu em Shop**: colunas de categorias com produtos/imagens em destaque

---

## Site de Documentação

### Hierarquia de Páginas

```
Docs Home (/docs)
├── Getting Started (/docs/getting-started)
│   ├── Installation (/docs/getting-started/installation)
│   ├── Quick Start (/docs/getting-started/quick-start)
│   └── Configuration (/docs/getting-started/configuration)
├── Guides (/docs/guides)
│   ├── Guide A (/docs/guides/guide-a)
│   ├── Guide B (/docs/guides/guide-b)
│   └── Guide C (/docs/guides/guide-c)
├── API Reference (/docs/api)
│   ├── Authentication (/docs/api/authentication)
│   ├── Endpoints (/docs/api/endpoints)
│   └── Webhooks (/docs/api/webhooks)
├── Examples (/docs/examples)
│   └── [Example] (/docs/examples/example-slug)
├── Changelog (/docs/changelog)
└── FAQ (/docs/faq)
```

### Mapa de URLs

| Página | URL | Local na Nav | Prioridade |
|------|-----|-------------|----------|
| Home dos docs | `/docs` | Cabeçalho | Alta |
| Getting Started | `/docs/getting-started` | Barra lateral (topo) | Crítica |
| Guias | `/docs/guides` | Barra lateral | Alta |
| Referência da API | `/docs/api` | Barra lateral | Alta |
| Changelog | `/docs/changelog` | Barra lateral (base) | Baixa |

### Navegação

**Cabeçalho**: Docs | API | Blog | Community | GitHub | [Dashboard]

**Barra lateral** (fixa, à esquerda): Getting Started, Guides, API Reference, Examples, Changelog, com subseções expansíveis

**Na página**: navegação Anterior/Próxima no fim de cada página de documentação

---

## SaaS + Conteúdo Híbrido

### Hierarquia de Páginas

```
Homepage (/)
├── Product (/product)
│   ├── Feature A (/product/feature-a)
│   ├── Feature B (/product/feature-b)
│   └── Feature C (/product/feature-c)
├── Solutions (/solutions)
│   ├── By Use Case (/solutions/use-case-slug)
│   └── By Industry (/solutions/industry-slug)
├── Pricing (/pricing)
├── Blog (/blog)
│   ├── [Category] (/blog/category/slug)
│   └── [Posts] (/blog/post-slug)
├── Resources (/resources)
│   ├── Guides (/resources/guides)
│   ├── Templates (/resources/templates)
│   ├── Webinars (/resources/webinars)
│   └── Case Studies (/resources/case-studies)
├── Docs (/docs)
│   ├── Getting Started (/docs/getting-started)
│   └── API (/docs/api)
├── Integrations (/integrations)
│   └── [Integration] (/integrations/slug)
├── Compare (/compare)
│   └── [Competitor] (/compare/competitor-slug)
├── About (/about)
│   ├── Careers (/about/careers)
│   └── Contact (/contact)
├── Privacy (/privacy)
└── Terms (/terms)
```

### Navegação

**Cabeçalho (7 itens + CTA)**: Product | Solutions | Pricing | Resources | Blog | Docs | Integrations | [Start Free Trial]

Use mega menus para Product (lista de features), Solutions (casos de uso + setores) e Resources (blog, guias, templates, webinars, cases).

---

## Pequeno Negócio / Local

### Hierarquia de Páginas

```
Homepage (/)
├── Services (/services)
│   ├── Service A (/services/service-a)
│   ├── Service B (/services/service-b)
│   └── Service C (/services/service-c)
├── About (/about)
├── Testimonials (/testimonials)
├── Blog (/blog)
│   └── [Posts] (/blog/post-slug)
├── Contact (/contact)
├── Privacy (/privacy)
└── Terms (/terms)
```

### Mapa de URLs

| Página | URL | Local na Nav | Prioridade |
|------|-----|-------------|----------|
| Homepage | `/` | Cabeçalho (logo) | Crítica |
| Services | `/services` | Cabeçalho | Alta |
| Páginas de serviço | `/services/{slug}` | Dropdown do cabeçalho | Alta |
| About | `/about` | Cabeçalho | Média |
| Testimonials | `/testimonials` | Cabeçalho | Média |
| Blog | `/blog` | Cabeçalho | Média |
| Contact | `/contact` | Cabeçalho (CTA) | Alta |

### Navegação

**Cabeçalho (5 itens + CTA)**: Services | About | Testimonials | Blog | [Contact Us]

Mantenha simples. Sites de pequenos negócios devem ser rasos (1-2 níveis no máximo). Toda página deve ser alcançável a partir do cabeçalho.
