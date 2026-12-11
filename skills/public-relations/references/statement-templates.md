# Modelos de declaração de crise

Adaptado de uma contribuição de @fyscleaning-jpg (PR #381).

Estruturas para as declarações de crise mais comuns. Preencha com especificidades reais. Nada vai ao ar com colchetes ainda no texto. Para saber quando usar cada uma, veja [crisis-communications.md](crisis-communications.md).

## Sumário
- Declaração provisória (holding statement)
- Declaração completa do incidente
- Notificação de vazamento de dados / incidente de segurança
- Declaração de queda do produto
- Declaração de dano ao cliente / pedido de desculpas
- Declaração de erro de cobrança ou de preço
- Postmortem público

## Declaração provisória (holding statement)

Use nos primeiros 30 a 60 minutos, antes de os fatos serem confirmados.

```
Estamos cientes de [problema específico: queda / relatos de X / o incidente descrito em Y].

Estamos investigando ativamente e compartilharemos uma atualização completa até [horário específico].

[Opcional: Enquanto isso, [link da página de status / solução alternativa].]
```

Não diga nada sobre causa, alcance ou quem é afetado. Isso pertence à declaração completa, depois de confirmado.

## Declaração completa do incidente

```
[O que aconteceu, em uma ou duas frases em linguagem simples.]

[Quem é afetado. Seja específico: "clientes do plano X", "usuários que se cadastraram antes de [data]", "todos os usuários em [região]".]

[O que está confirmado e o que ainda está sob investigação.]

[O que estamos fazendo a respeito agora.]

[O que as pessoas afetadas devem fazer, se for o caso.]

[Quando compartilharemos a próxima atualização.]

[Um contato ou canal direto para dúvidas.]
```

## Notificação de vazamento de dados / incidente de segurança

Peça ao jurídico que revise isto antes de enviar. Os prazos de notificação e o conteúdo exigido variam conforme a jurisdição e o tipo de dado, e cabe ao jurídico decidir quais se aplicam. Mantenha a linguagem de responsabilidade e de pedido de desculpas apenas depois que o jurídico a liberar.

```
Assunto: Atualização importante de segurança sobre sua conta na [Empresa]

Escrevemos para informar sobre um incidente de segurança que [afetou / pode ter afetado] a sua conta.

O que aconteceu: [Como foi descoberto, quando e por quem (time interno, pesquisador externo, relato de cliente).]

Quais informações foram envolvidas: [Seja exato. Se o alcance ainda está sendo confirmado: "Confirmamos que [X] foi afetado. Ainda estamos investigando se [Y] foi afetado e atualizaremos você até [data] de qualquer forma."]

O que fizemos: [Etapas de contenção, por ex.: "Corrigimos a vulnerabilidade, trocamos as credenciais afetadas e contratamos uma empresa externa de segurança para auditar a correção."]

O que você deve fazer: [Passos concretos: redefina sua senha, ative a autenticação em dois fatores, acompanhe seus extratos em busca de [atividade específica].]

O que estamos mudando: [A mudança de processo ou sistema que evita a repetição.]

Lamentamos a preocupação que isso causou. Se tiver dúvidas, entre em contato em [contato] e responderemos em até [prazo].
```

## Declaração de queda do produto

**Inicial (página de status ou post fixado):**
```
Estamos com [sintoma específico, por ex.: "taxas de erro elevadas em [funcionalidade]" ou "uma queda total do serviço"] afetando [alcance: todos os usuários / usuários na região X / usuários do plano Y].

Estamos investigando e publicaremos uma atualização até [horário].
```

**Resolução:**
```
Este incidente foi resolvido às [horário].

Causa raiz: [Resumo em linguagem simples. Guarde o detalhe técnico completo para o postmortem.]

Duração: de [início] a [fim], afetando [alcance].

O que está mudando: [Medida específica de prevenção.]

Lamentamos a interrupção. [Se aplicável: detalhes do crédito e como será aplicado automaticamente, sem necessidade de solicitação.]
```

## Declaração de dano ao cliente / pedido de desculpas

Para a má experiência de um cliente que se tornou pública. Contate o cliente em particular primeiro. Um pedido de desculpas público que ele ainda não viu, ou que contradiz o que você disse a ele, piora a situação.

```
Vimos a experiência de [cliente] com [situação específica] e pedimos desculpas. [Diga com clareza o que deu errado, sem linguagem condicional ("se").]

[O que estamos fazendo para corrigir a situação para esse cliente.]

[O que estamos mudando para que isso não aconteça com outros. Nomeie a mudança, não "estamos revisando nossos processos".]

Entramos em contato diretamente com [cliente] e continuaremos trabalhando com ele até que isto seja resolvido.
```

## Declaração de erro de cobrança ou de preço

Comece pela correção já em andamento. Não peça que os clientes afetados se apresentem.

```
Encontramos um erro que [problema específico, por ex.: "cobrou a mais dos clientes do plano anual entre [datas]"], afetando [número ou porcentagem] dos clientes.

Já [emitimos reembolsos / aplicamos créditos / corrigimos a lógica de cobrança]. Você não precisa fazer nada. [Os reembolsos / créditos] aparecerão até [data]. Se não aparecerem até lá, entre em contato em [canal].

Isso aconteceu porque [causa raiz breve e honesta, por ex.: "um bug na nossa migração de cobrança"]. Corrigimos o problema e adicionamos [salvaguarda específica] para detectar isso antes que chegue aos clientes.

Lamentamos o transtorno e agradecemos a sua paciência.
```

## Postmortem público

Para incidentes de Nível 3 e 4, publicado depois que a crise é resolvida e a causa raiz é confirmada.

```
# [Nome do incidente]: Postmortem

Resumo: [2 a 3 frases: o que aconteceu, impacto, duração.]

Linha do tempo:
- [Horário]: [Evento, por ex.: problema introduzido, primeiros relatos, escalonamento interno, correção implantada, totalmente resolvido]

Causa raiz: [Causa técnica ou de processo específica. Evite frases vagas como "um problema de configuração".]

Impacto: [Quem e o que foi afetado, alcance, duração.]

O que estamos mudando:
1. [Mudança específica e verificável, por ex.: "adicionamos rollback automático em deploys com falha"]
2. [Mudança específica e verificável]

O que deu certo: [Opcional. Por ex.: detecção rápida, comunicação interna clara.]

O que faríamos diferente: [Lacunas honestas na resposta, além da causa técnica.]
```

Compromissos vagos ("vamos fazer melhor") são esquecíveis. Os específicos e verificáveis reconstroem a confiança.
