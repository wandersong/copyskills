# Guia de Headless CMS

Referência para escolher, modelar e implementar um headless CMS para conteúdo de marketing.

## Conteúdo
- [Quando Usar Esta Referência](#quando-usar-esta-referência)
- [Headless vs. CMS Tradicional](#headless-vs-cms-tradicional)
- [Modelagem de Conteúdo para Marketing](#modelagem-de-conteúdo-para-marketing)
- [Fluxos Editoriais](#fluxos-editoriais)
- [Comparação de Plataformas](#comparação-de-plataformas)
- [Integração com as Skills de Marketing](#integração-com-as-skills-de-marketing)
- [Checklist de Implementação](#checklist-de-implementação)
- [Guias de Integração Relevantes](#guias-de-integração-relevantes)

## Quando Usar Esta Referência

Use-a ao escolher um CMS para um novo projeto, desenhar modelos de conteúdo para sites de marketing, configurar fluxos editoriais ou conectar o conteúdo do CMS a páginas programáticas.

---

## Headless vs. CMS Tradicional

Um headless CMS separa a gestão de conteúdo da apresentação. O conteúdo fica armazenado em um backend estruturado e é entregue por API a qualquer frontend.

### Quando o headless faz sentido

- Vários frontends consomem o mesmo conteúdo (web, mobile, e-mail)
- Os desenvolvedores querem controle total sobre a stack do frontend
- O conteúdo precisa ser reutilizado entre canais
- Você está construindo com um framework moderno (Next.js, Remix, Astro)
- O marketing precisa de blocos de conteúdo estruturados e reutilizáveis

### Quando o tradicional funciona melhor

- Time pequeno, sem desenvolvedores dedicados
- Blog simples ou site institucional
- A edição WYSIWYG é um requisito rígido
- O orçamento é apertado e o WordPress/Webflow dá conta do recado

### Checklist de decisão

| Fator | Headless | Tradicional |
|-------|----------|-------------|
| Entrega multicanal | Sim | Limitada |
| Controle do desenvolvedor | Total | Restrito |
| Edição por não técnicos | Exige configuração | Nativa |
| Tempo para lançar | Maior | Menor |
| Reutilização de conteúdo | Nativa | Manual |
| Flexibilidade de hospedagem | Qualquer frontend | Depende da plataforma |

---

## Modelagem de Conteúdo para Marketing

### Princípios fundamentais

1. **Pense em tipos, não em páginas.** Uma "Landing Page" é um tipo de conteúdo com campos — não um arquivo HTML. Isso permite reutilizar componentes entre páginas.
2. **Separe o conteúdo da apresentação.** Armazene o texto do headline, não o headline estilizado. A apresentação pertence ao frontend.
3. **Desenhe para a reutilização.** Se os depoimentos aparecem em 5 páginas, crie um tipo Testimonial e referencie-o — não duplique.
4. **Mantenha os modelos planos.** Estruturas muito aninhadas são difíceis de consultar e manter. Prefira referências a aninhamentos.

### Tipos comuns de conteúdo de marketing

| Tipo | Campos principais | Observações |
|------|-------------------|-------------|
| **Landing Page** | title, slug, hero, sections[], seo | Seções modulares para dar flexibilidade |
| **Blog Post** | title, slug, body, author, category, tags, publishedAt, seo | Corpo em rich text ou Portable Text |
| **Case Study** | title, customer, challenge, solution, results, metrics[], logo | Linke a produtos/funcionalidades relacionados |
| **Testimonial** | quote, author, role, company, avatar, rating | Referenciado a partir das landing pages |
| **FAQ** | question, answer, category | Agrupe por categoria para páginas programáticas |
| **Author** | name, bio, avatar, social links | Referenciado a partir dos posts de blog |
| **CTA Block** | heading, body, buttonText, buttonUrl, variant | Reutilizável entre páginas |

### Checklist de campos de SEO

Todo tipo de conteúdo em nível de página precisa de:

- `metaTitle` — 50-60 caracteres
- `metaDescription` — 150-160 caracteres
- `ogImage` — prévia social de 1200x630px
- `slug` — segmento do caminho da URL
- `canonicalUrl` — substituição opcional
- `noIndex` — booleano para excluir da busca
- `structuredData` — substituição opcional do JSON-LD

---

## Fluxos Editoriais

### Ciclo Rascunho → Revisão → Publicação

1. **Rascunho (Draft)** — o autor cria ou edita o conteúdo
2. **Revisão (Review)** — o editor revisa precisão, voz da marca e SEO
3. **Aprovação (Approve)** — o stakeholder dá o aval
4. **Agendamento (Schedule)** — defina a data/hora de publicação
5. **Publicação (Publish)** — o conteúdo vai ao ar via API

### APIs de preview

Todas as principais plataformas de headless CMS suportam prévias de rascunho:

- **Sanity**: prévia em tempo real com `useLiveQuery` ou a ferramenta Presentation
- **Contentful**: Preview API (`preview.contentful.com`) com token de acesso separado
- **Strapi**: sistema de Draft & Publish com o parâmetro de consulta `status=draft` (v5; substitui o `publicationState` da v4)

Configure uma rota de preview no seu frontend (por exemplo, `/api/preview`) que autentique e renderize o conteúdo em rascunho.

### Papéis e permissões

| Papel | Pode criar | Pode editar | Pode publicar | Pode excluir |
|-------|:----------:|:-----------:|:-------------:|:------------:|
| Autor | Sim | Os próprios | Não | Os próprios rascunhos |
| Editor | Sim | Todos | Sim | Rascunhos |
| Admin | Sim | Todos | Sim | Todos |

Os modelos exatos de permissão variam por plataforma. O Sanity usa acesso baseado em papéis. O Contentful tem papéis em nível de space. O Strapi tem RBAC granular.

---

## Comparação de Plataformas

| Recurso | Sanity | Contentful | Strapi |
|---------|--------|------------|--------|
| Hospedagem | Cloud (gerenciada) | Cloud (gerenciada) | Auto-hospedada ou Cloud |
| Linguagem de consulta | GROQ | REST / GraphQL | REST / GraphQL |
| Plano gratuito | Generoso | Limitado | Código aberto (grátis) |
| Colaboração em tempo real | Sim (nativa) | Limitada | Não |
| Ideal para | Flexibilidade para desenvolvedores | Enterprise multilocale | Orçamento / auto-hospedagem |
| Modelagem de conteúdo | Schema como código | Interface web | Interface web ou código |
| Gestão de mídia | DAM nativo | Nativa | Baseada em plugin |

### Sanity

**Pontos fortes**: a linguagem de consulta GROQ é poderosa e flexível. Schema definido em código (versionado). Edição colaborativa em tempo real. Portable Text para conteúdo rico. Plano gratuito generoso.

**Considerações**: curva de aprendizado mais íngreme para quem não é desenvolvedor. A customização do Studio exige conhecimento de React. Lock-in com o fornecedor nas consultas GROQ.

**Fit com marketing**: melhor quando desenvolvedores e profissionais de marketing colaboram de perto. Forte para sites com muito conteúdo e modelos complexos.

### Contentful

**Pontos fortes**: plataforma enterprise madura. Excelente suporte a múltiplos locales. Forte ecossistema de integrações. Conteúdo componível com o Studio. APIs bem documentadas.

**Considerações**: o preço escala com tipos de conteúdo e locales. Duas APIs separadas (Delivery e Management). Os limites de requisição podem ser apertados nos planos menores.

**Fit com marketing**: melhor para empresas com necessidades de conteúdo em vários mercados. Bom quando você precisa da confiabilidade de um fornecedor consolidado.

### Strapi

**Pontos fortes**: código aberto, com opção de auto-hospedagem. Controle total dos dados. Sem preço por usuário. Painel de administração customizável. Ecossistema de plugins. REST por padrão, GraphQL via plugin.

**Considerações**: auto-hospedar significa cuidar da infraestrutura. Ecossistema menor que o do Sanity/Contentful. A migração para a V5 pode ser grande a partir da V4.

**Fit com marketing**: melhor para times com capacidade de DevOps que querem controle total e nenhum lock-in com fornecedor. Bom para projetos com orçamento enxuto.

### Outros que vale conhecer

- **Hygraph** — nativo em GraphQL, forte em federação e conteúdo de múltiplas fontes
- **Keystatic** — baseado em Git, bom para fluxos híbridos de desenvolvimento e conteúdo
- **Payload** — TypeScript-first, auto-hospedado, configurado por código como o Sanity
- **Builder.io** — editor visual com backend headless, bom para profissionais de marketing não técnicos
- **Prismic** — modelagem de conteúdo baseada em slices, forte integração com o Next.js

---

## Integração com as Skills de Marketing

### SEO programático

Use o CMS como fonte de dados das páginas programáticas. Armazene dados estruturados (FAQs, comparações, páginas de cidades) como tipos de conteúdo e gere as páginas a partir de consultas. Veja a skill **programmatic-seo**.

### Copywriting

Os modelos de conteúdo do CMS impõem uma estrutura consistente. Defina campos que correspondam aos seus frameworks de copy (headline, subtítulo, prova social, CTA). Veja a skill **copywriting**.

### Arquitetura do site

A estrutura de URLs, a hierarquia de navegação e os links internos dependem de como o conteúdo é organizado no CMS. Planeje juntos o seu modelo de conteúdo e a arquitetura do site. Veja a skill **site-architecture**.

### Sequências de e-mail

Traga o conteúdo do CMS para os templates de e-mail, para manter uma mensagem consistente entre a web e o e-mail. Estudos de caso, depoimentos e posts de blog podem alimentar sequências de nutrição por e-mail. Veja a skill **emails**.

---

## Checklist de Implementação

- [ ] Defina os tipos de conteúdo com base nos tipos de página e nos blocos reutilizáveis
- [ ] Adicione campos de SEO a todo tipo de conteúdo em nível de página
- [ ] Configure o modo preview/rascunho no seu frontend
- [ ] Configure papéis e permissões para o seu time
- [ ] Crie conteúdo de exemplo para cada tipo antes de construir o frontend
- [ ] Configure notificações por webhook para mudanças de conteúdo (gatilhos de rebuild)
- [ ] Documente as diretrizes de conteúdo para os editores (descrições dos campos, limites de caracteres)
- [ ] Teste a performance da entrega de conteúdo (CDN, cache, ISR)
- [ ] Planeje a estratégia de migração se estiver saindo de um CMS existente

---

## Guias de Integração Relevantes

- [Sanity](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/sanity.md) — consultas GROQ, mutations, CLI
- [Contentful](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/contentful.md) — APIs Delivery/Management, publicação
- [Strapi](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/strapi.md) — CRUD REST, filtros, document API
