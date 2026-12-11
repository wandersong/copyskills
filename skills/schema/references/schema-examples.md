# Exemplos de Schema Markup

Exemplos completos de JSON-LD para os tipos de schema mais comuns.

## Conteúdo
- Organization
- WebSite (identidade do site)
- Article / BlogPosting
- Product
- SoftwareApplication
- FAQPage
- HowTo
- BreadcrumbList
- LocalBusiness
- Event
- Vários Tipos de Schema
- Exemplo de Implementação (Next.js)

## Organization

Para a home ou a página institucional da empresa/marca.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Company",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "sameAs": [
    "https://twitter.com/example",
    "https://linkedin.com/company/example",
    "https://facebook.com/example"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+1-555-555-5555",
    "contactType": "customer service"
  }
}
```

---

## WebSite (identidade do site)

Para a home/identidade do site. O Google aposentou a caixa de busca de sitelinks em novembro de 2024; adicionar `SearchAction` não a traz de volta. Mantenha a marcação `WebSite` útil para os nomes de site. Veja o [anúncio sobre a caixa de busca](https://developers.google.com/search/blog/2024/10/sitelinks-search-box).

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Example",
  "url": "https://example.com"
}
```

---

## Article / BlogPosting

Para posts de blog e artigos de notícias.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Como Implementar Schema Markup",
  "image": "https://example.com/image.jpg",
  "datePublished": "2024-01-15T08:00:00+00:00",
  "dateModified": "2024-01-20T10:00:00+00:00",
  "author": {
    "@type": "Person",
    "name": "Jane Doe",
    "url": "https://example.com/authors/jane"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Example Company",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "description": "Um guia completo para implementar schema markup...",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://example.com/schema-guide"
  }
}
```

---

## Product

Para páginas de produto (e-commerce ou SaaS).

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Premium Widget",
  "image": "https://example.com/widget.jpg",
  "description": "Nosso widget mais vendido para profissionais",
  "sku": "WIDGET-001",
  "brand": {
    "@type": "Brand",
    "name": "Example Co"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/products/widget",
    "priceCurrency": "USD",
    "price": "99.99",
    "availability": "https://schema.org/InStock",
    "priceValidUntil": "2024-12-31"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127"
  }
}
```

---

## SoftwareApplication

Para páginas de produto SaaS e landing pages de apps.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Example App",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web, iOS, Android",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.6",
    "ratingCount": "1250"
  }
}
```

---

## FAQPage

Para perguntas frequentes visíveis, quando um consumidor precisa da semântica do Schema.org. Os rich results de FAQ do Google foram aposentados em maio de 2026; este exemplo não habilita resultados de busca expansíveis no Google. Use o Schema.org Validator para validar o vocabulário e não trate a falta de detecção no Rich Results Test como uma falha. Veja as [atualizações da documentação do Google](https://developers.google.com/search/updates).

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "O que é schema markup?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Schema markup é um vocabulário de dados estruturados que ajuda os mecanismos de busca a entenderem o seu conteúdo..."
      }
    },
    {
      "@type": "Question",
      "name": "Como implemento o schema?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A abordagem recomendada é usar o formato JSON-LD, colocando o script no head da página..."
      }
    }
  ]
}
```

---

## HowTo

Para conteúdo instrucional e tutoriais, quando um consumidor precisa da semântica do Schema.org. O Google aposentou os rich results de HowTo em setembro de 2023; este exemplo não restaura essa aparência. Veja o [anúncio da aposentadoria](https://developers.google.com/search/blog/2023/08/howto-faq-changes).

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "Como Adicionar Schema Markup ao Seu Site",
  "description": "Um passo a passo para implementar schema em JSON-LD",
  "totalTime": "PT15M",
  "step": [
    {
      "@type": "HowToStep",
      "name": "Escolha o tipo de schema",
      "text": "Identifique o tipo de schema adequado ao conteúdo da sua página...",
      "url": "https://example.com/guide#step1"
    },
    {
      "@type": "HowToStep",
      "name": "Escreva o JSON-LD",
      "text": "Crie a marcação JSON-LD seguindo as especificações do schema.org...",
      "url": "https://example.com/guide#step2"
    },
    {
      "@type": "HowToStep",
      "name": "Adicione à sua página",
      "text": "Insira a tag script na seção head da sua página...",
      "url": "https://example.com/guide#step3"
    }
  ]
}
```

---

## BreadcrumbList

Para qualquer página com navegação em breadcrumbs.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://example.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Blog",
      "item": "https://example.com/blog"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Guia de SEO",
      "item": "https://example.com/blog/seo-guide"
    }
  ]
}
```

---

## LocalBusiness

Para páginas de unidades de negócios locais.

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Example Coffee Shop",
  "image": "https://example.com/shop.jpg",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main Street",
    "addressLocality": "San Francisco",
    "addressRegion": "CA",
    "postalCode": "94102",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "37.7749",
    "longitude": "-122.4194"
  },
  "telephone": "+1-555-555-5555",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "18:00"
    }
  ],
  "priceRange": "$$"
}
```

---

## Event

Para páginas de eventos, webinars e conferências.

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Conferência Anual de Marketing",
  "startDate": "2024-06-15T09:00:00-07:00",
  "endDate": "2024-06-15T17:00:00-07:00",
  "eventAttendanceMode": "https://schema.org/OnlineEventAttendanceMode",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "VirtualLocation",
    "url": "https://example.com/conference"
  },
  "image": "https://example.com/conference.jpg",
  "description": "Participe da nossa conferência anual de marketing...",
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/conference/tickets",
    "price": "199",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock",
    "validFrom": "2024-01-01"
  },
  "performer": {
    "@type": "Organization",
    "name": "Example Company"
  },
  "organizer": {
    "@type": "Organization",
    "name": "Example Company",
    "url": "https://example.com"
  }
}
```

---

## Vários Tipos de Schema

Combine vários tipos de schema usando @graph.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Example Company",
      "url": "https://example.com"
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com",
      "name": "Example",
      "publisher": {
        "@id": "https://example.com/#organization"
      }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [...]
    }
  ]
}
```

---

## Exemplo de Implementação (Next.js)

```jsx
export default function ProductPage({ product }) {
  const schema = {
    "@context": "https://schema.org",
    "@type": "Product",
    name: product.name,
    // ... outras propriedades
  };

  return (
    <>
      <Head>
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(schema).replace(/</g, '\\u003c') }}
        />
      </Head>
      {/* Conteúdo da página */}
    </>
  );
}
```

Quando o JSON-LD é inserido como HTML bruto, apenas o escape do JSON não impede que uma string de produto contendo uma tag de fechamento de script encerre o elemento. Escape todo `<` no JSON serializado como `<`, como no exemplo acima; ao interpretar o JSON, o texto original do produto é recuperado. Faça isso na fronteira de incorporação ao HTML, sem apagar caracteres legítimos dos dados de origem. Veja o [guia de JSON-LD do Next.js](https://nextjs.org/docs/app/guides/json-ld).
