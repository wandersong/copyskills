# Modelos de Sequência de SMS

Modelos de texto completos, com contagem de caracteres, timing e lógica de segmentação, para todos os principais fluxos de SMS.

> As contagens de caracteres assumem a codificação GSM-7. Emojis forçam a UCS-2 (70 caracteres por segmento em vez de 160), e o mesmo vale para vogais acentuadas do português que ficam fora do alfabeto GSM-7 (ã, á, ê, ó, ú e outras): se a sua plataforma enviar em UCS-2, o limite cai para 70 caracteres por segmento. Todos os modelos usam `[Marca]`, `[Nome]` e `[short.link]` como tokens de substituição.

---

## Boas-Vindas / Confirmação de Opt-In

### Envio 1: imediato (após o opt-in)

```
[Marca]: Boas-vindas! Seu código de 10% de desconto: BEMVINDO10. Compre: [short.link]
STOP p/ sair, HELP p/ ajuda. Tarifas de msg/dados podem ser aplicadas.
```
~156 caracteres / 1 segmento (no limite). Rodapé obrigatório no primeiro envio.

### Envio 2: 24 horas depois (opcional)

```
[Marca]: Não esqueça seu código BEMVINDO10, expira em 48h. Mais vendidos: [short.link]
```
~86 caracteres / 1 segmento.

### Envio 3: 7 dias depois (opcional, condicionado a não ter comprado)

```
[Marca]: Última chance de 10% de desconto com BEMVINDO10. Expira hoje à meia-noite: [short.link]
```
~96 caracteres / 1 segmento.

---

## Carrinho Abandonado (fluxo de maior ROI no e-commerce)

### Envio 1: 30 minutos após o abandono

```
[Marca]: Oi, [Nome], você deixou algo para trás! Seu carrinho está aqui: [short.link]
```
~85 caracteres / 1 segmento.

### Envio 2: 4 horas após o abandono (se não houve compra)

```
[Marca]: Os itens do seu carrinho estão saindo rápido. Reservados para você por 24h: [short.link]
```
~97 caracteres / 1 segmento.

### Envio 3: 24 horas após o abandono (se não houve compra, desconto permitido)

```
[Marca]: Ainda pensando? Aqui vai 10% de desconto para fechar negócio: ECONOMIZE10. Compre: [short.link]
```
~104 caracteres / 1 segmento.

**Observações**:
- Desconto no Envio 1 ensina os clientes a abandonar. Reserve para o Envio 2 ou 3.
- Exclua clientes que abandonaram carrinhos com valor abaixo de $X ou que abandonam repetidamente (abusando do desconto).
- Interrompa a sequência na compra, no opt-out ou após 48 horas.

---

## Abandono de Navegação

### Envio 1: 1 hora após a navegação (produto único ou categoria)

```
[Marca]: Ainda pensando em [produto]? Dê outra olhada: [short.link]
```
~67 caracteres / 1 segmento.

**Observações**:
- Acione apenas após um sinal relevante de navegação (3+ visualizações de produto ou 2+ min na página do produto).
- Exclua se houve uma compra de um produto diferente.

---

## Fluxo de Pós-Compra

### Envio 1: imediatamente após a compra (transacional, consentimento separado)

```
[Marca]: Pedido #12345 confirmado! Mandaremos as atualizações de envio por aqui. Rastreie: [short.link]
```
~103 caracteres / 1 segmento.

### Envio 2: no dia do despacho

```
[Marca]: Seu pedido está a caminho. Entrega estimada: [data]. Rastreie: [short.link]
```
~84 caracteres / 1 segmento.

### Envio 3: no dia da entrega

```
[Marca]: Seu pedido deve chegar hoje! Dúvidas? Responda ou acesse [short.link]
```
~78 caracteres / 1 segmento.

### Envio 4: 2 dias após a entrega (consentimento de marketing necessário)

```
[Marca]: O que está achando do seu [produto]? Deixe uma avaliação e ganhe 15% de desconto no próximo pedido: [short.link]
```
~121 caracteres / 1 segmento.

### Envio 5: 14 dias após a entrega (cross-sell, consentimento de marketing)

```
[Marca]: Combina muito com o seu [produto]: [item-relacionado]. 10% de desconto no kit: [short.link]
```
~100 caracteres / 1 segmento.

---

## Win-Back (Clientes Inativos)

### Envio 1: 60-90 dias após a última compra

```
[Marca]: [Nome], sentimos sua falta! Seleção que achamos que você vai amar: [short.link]
```
~88 caracteres / 1 segmento.

### Envio 2: 14 dias depois (se não houve compra)

```
[Marca]: Volte com 15% de desconto no próximo pedido: VOLTEI15. Expira em 7 dias: [short.link]
```
~94 caracteres / 1 segmento.

### Envio 3: 14 dias após o Envio 2 (final, se não houve compra)

```
[Marca]: Última chance: 20% de desconto só até hoje à noite: VOLTEI20. Se preferir parar de receber, responda STOP. [short.link]
```
~128 caracteres / 1 segmento.

**Observações**:
- Após o Envio 3 sem engajamento, suprima por no mínimo 90 dias.
- Após dois ciclos completos de win-back sem engajamento, faça o sunset (remova da lista ativa).

---

## Envios Promocionais / de Campanha

### Venda relâmpago (envio único)

```
[Marca]: RELÂMPAGO DE 24H: 25% de desconto em tudo com RELAMPAGO25. Termina à meia-noite: [short.link]
```
~102 caracteres / 1 segmento.

### Drop limitado / lançamento

```
[Marca]: Lançamento novo chegou: [nome-do-produto]. Estoque limitado, membros têm acesso antecipado: [short.link]
```
~113 caracteres / 1 segmento.

### Datas comemorativas / BFCM (sequência de 2 envios)

Envio 1: dia do lançamento:
```
[Marca]: A Black Friday está NO AR: até 50% de desconto em todo o site. Compre agora: [short.link]
```
~98 caracteres / 1 segmento.

Envio 2: no mesmo dia (ou à noite, empurrão de expiração):
```
[Marca]: Últimas 6 horas de ofertas da Black Friday. Não fique de fora: [short.link]
```
~84 caracteres / 1 segmento.

---

## Transacional / Notificações de Conta

### Confirmação de pedido

```
[Marca]: Pedido #12345 confirmado. Total R$ XX,XX. Rastreie em [short.link]. Responda HELP para ajuda.
```

### Atualização de envio

```
[Marca]: Seu pedido #12345 foi enviado! Rastreie: [short.link]. Previsão: [data].
```

### Confirmação de entrega

```
[Marca]: Pedido #12345 entregue. Aproveite! Algum problema? Responda ou acesse [link-de-suporte].
```

### Código de autenticação (2FA)

```
Código de verificação [Marca]: 123456. Expira em 10 min. Não compartilhe.
```

### Alerta de conta

```
[Marca]: Login em um novo dispositivo em [local]. Não foi você? Proteja sua conta: [short.link]
```

---

## Reengajamento / Reativação (Assinantes que Esfriaram)

Para assinantes de SMS que não interagiram com nenhum envio em 60+ dias.

### Envio 1: reativação suave

```
[Marca]: Sentimos sua falta, [Nome]! Veja as novidades: [short.link]
```
~68 caracteres / 1 segmento.

### Envio 2: confirmar interesse (se não houve engajamento)

```
[Marca]: Quer continuar recebendo nossas mensagens? Responda SIM para ficar na lista, ou STOP para sair.
```
~104 caracteres / 1 segmento.

Sem resposta: suprima por 60 dias e depois remova da lista ativa. Isso protege as métricas de taxa de opt-out e reduz gasto desperdiçado.

---

## Reposição (E-commerce de Consumíveis)

Para produtos com ciclos de uso previsíveis (skincare, suplementos, café, ração para pets).

### Envio 1: na janela esperada de recompra (ex.: 28 dias para um suprimento de 30 dias)

```
[Marca]: Seu [produto] está acabando? Reponha com um toque: [short.link]
```
~72 caracteres / 1 segmento.

### Envio 2: 7 dias depois (se não houve compra)

```
[Marca]: Não fique sem! 10% de desconto na reposição de [produto]: REPOR10 [short.link]
```
~87 caracteres / 1 segmento.

---

## VIP / Membros de Fidelidade

Frequência maior, ofertas exclusivas, acesso antecipado: valem regras de cadência diferentes, mas o horário de silêncio e o STOP continuam obrigatórios.

### Acesso antecipado

```
[Marca]: VIPs recebem o lançamento 24h antes. O seu já está liberado: [short.link]
```
~82 caracteres / 1 segmento.

### Marco de fidelidade

```
[Marca]: Você chegou ao nível Ouro! Seus benefícios: 15% de desconto + frete grátis. [short.link]
```
~97 caracteres / 1 segmento.

---

## Regras de segmentação para todos os fluxos

- **Suprima** clientes em sequências ativas dos envios promocionais (sem duplo toque)
- **Suprima** assinantes que fizeram opt-out de tudo (a plataforma cuida disso)
- **Limite de frequência**: no máximo 4–6 envios de marketing/semana por assinante (menos para assinantes mais novos)
- **Horário de silêncio**: 9h–20h no horário local do destinatário
- **Período de descanso**: após uma compra motivada por desconto, suprima os envios promocionais por 14 dias
