# Referência da Biblioteca de Eventos

Lista abrangente de eventos a rastrear por tipo de negócio e contexto.

## Conteúdo
- Eventos do Site de Marketing (navegação e engajamento, interações com CTAs e formulários, eventos de conversão)
- Eventos de Produto/App (onboarding, uso central, erros e suporte)
- Eventos de Monetização (preços e checkout, gestão de assinatura)
- Eventos de E-commerce (navegação, carrinho, checkout, pós-compra)
- Eventos Específicos de B2B / SaaS (time e colaboração, integrações, conta)
- Propriedades de Evento (Parâmetros)
- Sequências de Eventos de Funil

## Eventos do Site de Marketing

### Navegação e Engajamento

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| page_view | Página carregada (aprimorado) | page_title, page_location, content_group |
| scroll_depth | Usuário rolou até um limite | depth (25, 50, 75, 100) |
| outbound_link_clicked | Clique para um site externo | link_url, link_text |
| internal_link_clicked | Clique dentro do site | link_url, link_text, location |
| video_played | Vídeo iniciado | video_id, video_title, duration |
| video_completed | Vídeo concluído | video_id, video_title, duration |

### Interações com CTAs e Formulários

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| cta_clicked | Call to action clicado | button_text, cta_location, page |
| form_started | Usuário começou o formulário | form_name, form_location |
| form_field_completed | Campo preenchido | form_name, field_name |
| form_submitted | Formulário enviado com sucesso | form_name, form_location |
| form_error | Validação do formulário falhou | form_name, error_type |
| resource_downloaded | Material baixado | resource_name, resource_type |

### Eventos de Conversão

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| signup_started | Iniciou o cadastro | source, page |
| signup_completed | Concluiu o cadastro | method, plan, source |
| demo_requested | Formulário de demo enviado | company_size, industry |
| contact_submitted | Formulário de contato enviado | inquiry_type |
| newsletter_subscribed | Inscrição na lista de e-mails | source, list_name |
| trial_started | Trial gratuito iniciado | plan, source |

---

## Eventos de Produto/App

### Onboarding

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| signup_completed | Conta criada | method, referral_source |
| onboarding_started | Iniciou o onboarding | - |
| onboarding_step_completed | Etapa concluída | step_number, step_name |
| onboarding_completed | Todas as etapas concluídas | steps_completed, time_to_complete |
| onboarding_skipped | Usuário pulou o onboarding | step_skipped_at |
| first_key_action_completed | Momento "aha" alcançado | action_type |

### Uso Central

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| session_started | Sessão do app iniciada | session_number |
| feature_used | Interação com feature | feature_name, feature_category |
| action_completed | Ação central concluída | action_type, count |
| content_created | Usuário criou conteúdo | content_type |
| content_edited | Usuário modificou conteúdo | content_type |
| content_deleted | Usuário removeu conteúdo | content_type |
| search_performed | Busca dentro do app | query, results_count |
| settings_changed | Configurações modificadas | setting_name, new_value |
| invite_sent | Usuário convidou outros | invite_type, count |

### Erros e Suporte

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| error_occurred | Erro ocorrido | error_type, error_message, page |
| help_opened | Ajuda acessada | help_type, page |
| support_contacted | Pedido de suporte feito | contact_method, issue_type |
| feedback_submitted | Feedback do usuário enviado | feedback_type, rating |

---

## Eventos de Monetização

### Preços e Checkout

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| pricing_viewed | Página de preços vista | source |
| plan_selected | Plano escolhido | plan_name, billing_cycle |
| checkout_started | Checkout iniciado | plan, value |
| payment_info_entered | Pagamento enviado | payment_method |
| purchase_completed | Compra bem-sucedida | plan, value, currency, transaction_id |
| purchase_failed | Compra falhou | error_reason, plan |

### Gestão de Assinatura

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| trial_started | Trial iniciado | plan, trial_length |
| trial_ended | Trial expirado | plan, converted (bool) |
| subscription_upgraded | Upgrade de plano | from_plan, to_plan, value |
| subscription_downgraded | Downgrade de plano | from_plan, to_plan |
| subscription_cancelled | Cancelada | plan, reason, tenure |
| subscription_renewed | Renovada | plan, value |
| billing_updated | Forma de pagamento alterada | - |

---

## Eventos de E-commerce

### Navegação

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| product_viewed | Página de produto vista | product_id, product_name, category, price |
| product_list_viewed | Categoria/lista vista | list_name, products[] |
| product_searched | Busca realizada | query, results_count |
| product_filtered | Filtros aplicados | filter_type, filter_value |
| product_sorted | Ordenação aplicada | sort_by, sort_order |

### Carrinho

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| product_added_to_cart | Item adicionado | product_id, product_name, price, quantity |
| product_removed_from_cart | Item removido | product_id, product_name, price, quantity |
| cart_viewed | Página do carrinho vista | cart_value, items_count |

### Checkout

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| checkout_started | Checkout iniciado | cart_value, items_count |
| checkout_step_completed | Etapa concluída | step_number, step_name |
| shipping_info_entered | Endereço informado | shipping_method |
| payment_info_entered | Pagamento informado | payment_method |
| coupon_applied | Cupom usado | coupon_code, discount_value |
| purchase_completed | Pedido realizado | transaction_id, value, currency, items[] |

### Pós-Compra

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| order_confirmed | Confirmação vista | transaction_id |
| refund_requested | Reembolso iniciado | transaction_id, reason |
| refund_completed | Reembolso processado | transaction_id, value |
| review_submitted | Produto avaliado | product_id, rating |

---

## Eventos Específicos de B2B / SaaS

### Time e Colaboração

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| team_created | Novo time/organização criado | team_size, plan |
| team_member_invited | Convite enviado | role, invite_method |
| team_member_joined | Membro aceitou | role |
| team_member_removed | Membro removido | role |
| role_changed | Permissões atualizadas | user_id, old_role, new_role |

### Eventos de Integração

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| integration_viewed | Página de integração vista | integration_name |
| integration_started | Configuração iniciada | integration_name |
| integration_connected | Conectada com sucesso | integration_name |
| integration_disconnected | Integração removida | integration_name, reason |

### Eventos de Conta

| Nome do Evento | Descrição | Propriedades |
|------------|-------------|------------|
| account_created | Nova conta | source, plan |
| account_upgraded | Upgrade de plano | from_plan, to_plan |
| account_churned | Conta encerrada | reason, tenure, mrr_lost |
| account_reactivated | Cliente que voltou | previous_tenure, new_plan |

---

## Propriedades de Evento (Parâmetros)

### Propriedades Padrão a Incluir

**Contexto do Usuário:**
```
user_id: "12345"
user_type: "free" | "trial" | "paid"
account_id: "acct_123"
plan_type: "starter" | "pro" | "enterprise"
```

**Contexto da Sessão:**
```
session_id: "sess_abc"
session_number: 5
page: "/pricing"
referrer: "https://google.com"
```

**Contexto da Campanha:**
```
source: "google"
medium: "cpc"
campaign: "spring-sale"
content: "hero-cta"
```

**Contexto do Produto (E-commerce):**
```
product_id: "SKU123"
product_name: "Nome do Produto"
category: "Categoria"
price: 99.99
quantity: 1
currency: "USD"
```

**Tempo:**
```
timestamp: "2024-01-15T10:30:00Z"
time_on_page: 45
session_duration: 300
```

---

## Sequências de Eventos de Funil

### Funil de Cadastro
1. signup_started
2. signup_step_completed (email)
3. signup_step_completed (password)
4. signup_completed
5. onboarding_started

### Funil de Compra
1. pricing_viewed
2. plan_selected
3. checkout_started
4. payment_info_entered
5. purchase_completed

### Funil de E-commerce
1. product_viewed
2. product_added_to_cart
3. cart_viewed
4. checkout_started
5. shipping_info_entered
6. payment_info_entered
7. purchase_completed
