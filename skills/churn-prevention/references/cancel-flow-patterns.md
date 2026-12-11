# Padrões de Fluxo de Cancelamento

Padrões detalhados de fluxo de cancelamento por tipo de negócio, provedor de cobrança e setor.

---

## Fluxo de Cancelamento por Tipo de Negócio

### B2C / SaaS Self-Serve

Alto volume, pouco contato humano. O fluxo precisa funcionar sem intervenção humana.

**Estrutura do fluxo:**
```
Botão cancelar → Pesquisa de saída (1 pergunta) → Oferta dinâmica → Confirmação → Pós-cancelamento
```

**Características:**
- Totalmente automatizado, sem humano no circuito
- Rápido: 2-3 telas no máximo
- Uma oferta + uma alternativa, não um menu de opções
- Otimizado para mobile (parcela significativa dos cancelamentos vem do celular)
- "Continuar cancelando" claro em todas as etapas

**Taxa de retenção típica:** 20-30%

**Exemplo de fluxo para um app de produtividade de $29/mês:**
1. "Qual é o principal motivo?" → 6 opções
2. Selecionou "Caro demais" → "Ganhe 25% de desconto por 3 meses (economize $21,75)"
3. Recusou → "Ou mude para o nosso plano Starter por $12/mês"
4. Recusou → "Sentimos muito ver você partir. Seu acesso continua até [data]."

---

### B2B / Planos para Equipes

Menor volume, apostas maiores. O contato pessoal compensa o custo.

**Estrutura do fluxo:**
```
Botão cancelar → Pesquisa de saída → Oferta (ou encaminhar ao CS) → Confirmação → Pós-cancelamento
```

**Características:**
- Encaminhe contas acima de um limite de MRR para o customer success
- Mostre o impacto na equipe ("Seus 8 membros perderão o acesso")
- Ofereça uma conversa de admin para admin em contas enterprise
- Consideração mais longa: permita "agendar uma conversa" como opção de retenção
- Exija o papel de admin/dono para cancelar (não qualquer membro da equipe)

**Taxa de retenção típica:** 30-45% (maior por causa do contato pessoal)

**Roteamento baseado em MRR:**

| MRR da Conta | Fluxo de Cancelamento |
|-------------|-------------|
| <$100/mês | Fluxo automatizado com ofertas |
| $100-$500/mês | Automatizado + sinalizar para acompanhamento do CS |
| $500-$2.000/mês | Encaminhar ao CS antes de o cancelamento ser concluído |
| $2.000+/mês | Bloquear o cancelamento self-serve, exigir uma ligação com o CS |

---

### Freemium / Gratuito-para-Pago

Usuários que cancelam o pago para voltar ao plano gratuito. Psicologia diferente: eles não estão saindo, estão fazendo downgrade.

**Estrutura do fluxo:**
```
Botão cancelar → Pergunta "Mudar para o Gratuito?" → Pesquisa de saída (se ainda for cancelar) → Oferta → Confirmação
```

**Características:**
- Comece pelo plano gratuito como primeira opção (não como oferta de retenção)
- Mostre o que eles mantêm no gratuito e o que perdem
- A "retenção" é mantê-los no gratuito, não perdê-los por completo
- Acompanhe os usuários do plano gratuito para futuras campanhas de novo upgrade

---

## Fluxo de Cancelamento por Intervalo de Cobrança

### Assinantes Mensais

- Mais sensíveis a preço, compromisso mais curto
- Ofertas de desconto funcionam bem (20-30% por 2-3 meses)
- A pausa é eficaz (1-2 meses)
- Sugira o plano anual com desconto como alternativa

**Prioridade das ofertas:**
1. Desconto (se o motivo = preço)
2. Pausa (se o motivo = não uso / temporário)
3. Mudança para o plano anual (se engajado, mas sensível a preço)

### Assinantes Anuais

- Compromisso maior, muitas vezes cancelam por motivos mais fortes
- A expectativa de reembolso proporcional importa
- Janela de retenção mais longa (eles já pagaram)
- Contato pessoal mais justificado (mais LTV em jogo)

**Prioridade das ofertas:**
1. Pausar o restante do contrato (se temporário)
2. Ajuste de plano + crédito para a próxima renovação
3. Contato pessoal do CS
4. Reembolso parcial + downgrade (melhor do que reembolso total + cancelamento)

**Tratamento de reembolso:**
- Ofereça reembolso proporcional se restar bastante tempo
- "Pausar até a renovação" se faltarem menos de 3 meses
- Seja generoso: experiências ruins de reembolso criam detratores barulhentos

---

## Padrões de Oferta de Retenção

### A Escada de Descontos

Não comece pelo seu maior desconto. Escale:

```
Clique em cancelar → 15% off → Continua cancelando → 25% off → Continua cancelando → Deixe ir
```

**Regras:**
- No máximo 2 ofertas de desconto por sessão de cancelamento
- Nunca passe de 30% (acima disso, treina o comportamento de cancelar por desconto)
- Limite os descontos no tempo (2-3 meses, depois volta ao preço cheio)
- Acompanhe quem aceitou desconto: se cancelar de novo ao preço cheio, não ofereça outra vez

### O Playbook da Pausa

A pausa costuma ser melhor do que um desconto porque não desvaloriza o seu produto.

**Implementação:**

| Configuração | Recomendação |
|---------|---------------|
| Opções de duração da pausa | 1 mês, 2 meses, 3 meses |
| Seleção padrão | 1 mês (a mais curta) |
| Pausa máxima | 3 meses (pausas mais longas raramente voltam) |
| Durante a pausa | Manter os dados, remover o acesso |
| Reativação | Reativar automaticamente, com e-mail 7 dias antes |
| Pausas repetidas | Permitir 1 pausa por período de 12 meses |

**Sequência de reativação da pausa:**
- Dia -7: "Sua pausa termina em 7 dias. Estivemos ocupados — veja as novidades."
- Dia -1: "Bem-vindo de volta amanhã! Veja o que está esperando por você."
- Dia 0: "Você voltou! Um tour rápido pelas novidades."

### O Caminho do Downgrade

Para produtos com vários planos, o downgrade é a retenção mais forte:

```
┌─────────────────────────────────────────┐
│  Antes de ir, que tal ajustar o plano   │
│  ao seu tamanho?                        │
│                                         │
│  Atual: Pro ($49/mês)                   │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ Mudar para o Starter ($19/mês)  │    │
│  │                                 │    │
│  │ ✓ Mantém: Projetos, integrações │    │
│  │ ✗ Perde: Analytics avançado,    │    │
│  │          recursos de equipe     │    │
│  │                                 │    │
│  │ [Mudar para o Starter]          │    │
│  └─────────────────────────────────┘    │
│                                         │
│  [Não, obrigado, continuar cancelando]  │
└─────────────────────────────────────────┘
```

**Boas práticas de downgrade:**
- Mostre exatamente o que eles mantêm e o que perdem
- Use marcas de check e X para facilitar a leitura dinâmica
- Preserve os dados deles mesmo no plano inferior
- Se fizerem downgrade, não mostre prompts de upgrade por pelo menos 30 dias

### O Tratamento de Mudança para Concorrente

Quando o motivo do cancelamento é "mudando para um concorrente":

1. **Pergunte qual concorrente** (opcional, não force)
2. **Mostre uma comparação** se tiver uma (veja a skill competitors)
3. **Ofereça um crédito de migração** ("Cobrimos o preço deles por 3 meses")
4. **Peça uma conversa de feedback** ("15 minutos para entender o que estamos deixando a desejar")

Esse dado vale ouro para os times de produto e de marketing.

---

## Experiência Pós-Cancelamento

O que acontece depois do cancelamento importa para:
- Potencial de win-back
- Boca a boca
- Sentimento nas avaliações

### Página de Confirmação

```
Sua assinatura foi cancelada.

O que acontece agora:
• Seu acesso continua até [data de fim do período de cobrança]
• Seus dados serão preservados por 90 dias
• Você pode reativar a qualquer momento nas configurações da conta

[Reativar Minha Conta]

Adoraríamos ter você de volta. Vamos continuar melhorando com base
no feedback de clientes como você.
```

### Sequência Pós-Cancelamento

| Timing | Ação |
|--------|--------|
| Imediatamente | E-mail de confirmação com a data de fim do acesso |
| Dia 1 | (Nada: não demonstre desespero) |
| Dia 7 | Pesquisa de NPS/satisfação sobre a experiência geral |
| Dia 30 | E-mail "O que há de novo" com as melhorias recentes |
| Dia 60 | Tratar o motivo específico do cancelamento, se resolvido |
| Dia 90 | Win-back final com oferta especial |

**Para sequências detalhadas de e-mail de win-back**: veja a skill emails.

---

## Regras de Segmentação

Os fluxos de cancelamento mais eficazes usam segmentação para mostrar ofertas diferentes a clientes diferentes.

### Dimensões de Segmentação

| Dimensão | Por Que Importa |
|-----------|---------------|
| Plano / MRR | Clientes de maior valor recebem contato pessoal |
| Tempo de casa | Clientes de longa data recebem ofertas mais generosas |
| Nível de uso | Clientes de alto uso recebem mensagens diferentes das dos inativos |
| Intervalo de cobrança | Mensal vs. anual exigem abordagens diferentes |
| Retenções anteriores | Não ofereça o mesmo desconto de novo a quem cancela repetidamente |
| Motivo do cancelamento | Define qual oferta mostrar (mapeamento central) |

### Fluxos Específicos por Segmento

**Cliente novo (< 30 dias):**
- Ele não ativou. A retenção é onboarding, não desconto.
- Oferta: ligação de onboarding gratuita, ajuda com a configuração, trial estendido
- Pergunte: "O que você esperava conseguir?" (descubra o que está faltando)

**Cliente engajado cancelando por preço:**
- Ele adora o produto, mas não consegue justificar o custo.
- Oferta: desconto, mudança para o plano anual, downgrade
- Alto potencial de retenção

**Cliente inativo (sem login há 30+ dias):**
- Ele se esqueceu de você. Um desconto não vai trazê-lo de volta.
- Oferta: pausar a assinatura, conversa "o que mudou?"
- Baixo potencial de retenção: foque em aprender o motivo

**Power user mudando para um concorrente:**
- Ele está escolhendo ativamente outra coisa.
- Oferta: cobertura de preço do concorrente, conversa de feedback, prévia do roadmap
- Potencial médio de retenção: depende do motivo

---

## Checklist de Implementação

### Fase 1: Fundação (Semana 1)
- [ ] Adicionar o fluxo de cancelamento (pesquisa + 1 oferta + confirmação)
- [ ] Configurar a pesquisa de saída com 5-7 categorias de motivo
- [ ] Mapear uma oferta por motivo (mapeamento simples 1:1)
- [ ] Acompanhar os motivos de cancelamento e a taxa de retenção no analytics
- [ ] Ativar os e-mails de pré-dunning de validade do cartão

### Fase 2: Otimização (Semanas 2-4)
- [ ] Adicionar ofertas alternativas (principal + secundária por motivo)
- [ ] Implementar a opção de pausar a assinatura
- [ ] Configurar a sequência de e-mails de dunning (4 e-mails em 10 dias)
- [ ] Ativar as retentativas inteligentes (Stripe Smart Retries ou equivalente)
- [ ] Adicionar roteamento baseado em MRR para contas de alto valor

### Fase 3: Avançado (Mês 2+)
- [ ] Montar o health score a partir de sinais de uso
- [ ] Configurar gatilhos de intervenção proativa
- [ ] Testar A/B valores de desconto e tipos de oferta
- [ ] Segmentar fluxos por plano, tempo de casa e uso
- [ ] Sequência de win-back pós-cancelamento (coordenar com a skill emails)
- [ ] Análise de coortes: churn por canal, plano e tempo de casa

---

## Notas de Compliance

### Regra Click-to-Cancel da FTC (EUA)
- O cancelamento deve ser tão fácil quanto o cadastro
- Não se pode exigir uma ligação para cancelar se o cadastro foi online
- Não se podem adicionar etapas excessivas para desencorajar o cancelamento
- Ofertas de retenção são permitidas, mas "continuar cancelando" precisa estar claro

### GDPR / Retenção de Dados (UE)
- Informe os usuários sobre o período de retenção de dados após o cancelamento
- Ofereça a exportação de dados antes de excluir a conta
- Atenda aos pedidos de exclusão em até 30 dias
- Não use dados pós-cancelamento para marketing sem consentimento

### Boas Práticas Gerais
- Sempre mostre um caminho claro para concluir o cancelamento
- Nunca esconda o botão de cancelar (dark pattern)
- Processe o cancelamento mesmo que o fluxo de retenção tenha erros
- Confirme o cancelamento com um recibo por e-mail
