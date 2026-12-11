# Desenho de Programas de Afiliados

Orientações detalhadas para construir e gerenciar programas de afiliados.

## Conteúdo
- Estruturas de Comissão
- Duração do Cookie
- Recrutamento de Afiliados
- Enablement de Afiliados
- Verificar um Link de Parceiro Existente
- Ferramentas e Plataformas (Ferramentas de Programa de Indicação, Ferramentas de Programa de Afiliados, Escolhendo uma Ferramenta)
- Prevenção de Fraude (Fraudes Comuns em Indicações, Medidas de Prevenção)

## Estruturas de Comissão

**Porcentagem da venda:**
- Padrão: 10-30% da primeira venda ou do primeiro ano
- Funciona para: e-commerce, SaaS com preços claros
- Exemplo: "Ganhe 25% de cada venda que você indicar"

**Valor fixo por ação:**
- Padrão: US$ 5-500, conforme o valor
- Funciona para: geração de leads, trials, freemium
- Exemplo: "US$ 50 por cada demo qualificada"

**Comissão recorrente:**
- Padrão: 10-25% da receita recorrente
- Funciona para: produtos por assinatura
- Exemplo: "20% da assinatura por 12 meses"

**Comissão escalonada (tiered):**
- Funciona para: motivar os de alta performance
- Exemplo: "20% de 1 a 10 vendas, 25% de 11 a 25, 30% a partir de 26"

---

## Duração do Cookie

Por quanto tempo depois do clique o afiliado recebe o crédito?

| Duração | Caso de uso |
|----------|----------|
| 24 horas | Compras de alto volume e baixa consideração |
| 7-14 dias | E-commerce padrão |
| 30 dias | SaaS/B2B padrão |
| 60-90 dias | Ciclos de venda longos, enterprise |
| Vitalício | Relações premium com afiliados |

---

## Recrutamento de Afiliados

### Onde encontrar afiliados:
- Clientes existentes que criam conteúdo
- Blogueiros e resenhistas do setor
- YouTubers do seu nicho
- Autores de newsletters
- Empresas de ferramentas complementares
- Consultores e agências

### Modelo de abordagem:
```
Assunto: Oportunidade de parceria — [Seu Produto]

Olá, [Nome],

Tenho acompanhado o seu conteúdo sobre [tema], em especial [peça específica], e acho que pode haver um ótimo fit para uma parceria.

O [Seu Produto] ajuda [público] a [alcançar resultado], e acredito que a sua audiência veria valor nele.

Oferecemos [estrutura de comissão] aos parceiros, além de [benefícios adicionais: acesso antecipado, co-marketing etc.].

Você toparia saber mais?

[Seu nome]
```

---

## Enablement de Afiliados

Forneça aos afiliados:
- [ ] Links/códigos de rastreamento exclusivos
- [ ] Visão geral do produto e principais benefícios
- [ ] Descrição do público-alvo
- [ ] Comparação com os concorrentes
- [ ] Materiais criativos (logos, banners, imagens)
- [ ] Textos de exemplo e pontos de fala
- [ ] Estudos de caso e depoimentos
- [ ] Acesso à demo ou conta gratuita
- [ ] FAQ e tratamento de objeções
- [ ] Condições e calendário de pagamento

---

## Verificar um Link de Parceiro Existente

Use quando um parceiro já compartilha um link de indicação e precisa saber se ele ainda credita o parceiro (por exemplo, depois que o programa envia um novo link ou muda a oferta).

1. Pegue as duas URLs exatas: a que realmente é enviada aos clientes (incluindo qualquer encurtador) e a que o programa agora fornece. Rastreie a cadeia de redirecionamentos de cada uma separadamente, a partir de uma sessão limpa, com um **GET** normal; o `HEAD` pode devolver um status diferente sem exercitar o caminho do cliente:

   ```sh
   set -o pipefail
   curl -sS --location --max-redirs 8 --max-time 20 --dump-header - --output /dev/null -- "$url" \
     | awk 'tolower($0) ~ /^(http\/|location:)/'
   ```

   Use um cookie jar separado por link se o fluxo precisar de cookies e mantenha os valores de cookie e os IDs por clique fora de anotações compartilhadas. Se o rastreamento depender do navegador, use o teste de clique documentado pela rede; um rastreamento apenas de cabeçalhos não é um teste de conversão ponta a ponta.
2. Compare o que decide a atribuição: a chave de parceiro da rede, a presença de um ID de clique, o resultado HTTP final, o mercado e a oferta visível ou o CTA de cadastro. Cada rede tem seus próprios parâmetros; confira a documentação dela. Por exemplo, a PartnerStack usa `ps_partner_key` com `ps_xid`, ou `gspk` com `gsxid` (decodifique a query de URL primeiro e decodifique também a chave, se ela parecer codificada; veja o [guia de compartilhamento de links](https://support.partnerstack.com/hc/en-us/articles/360009184274-Sharing-your-link) dela). Compare a chave com a chave conhecida do parceiro ou com o link exato fornecido para aquela conta. Um nome de campanha ou uma UTM, sozinhos, não provam a titularidade.
3. Reutilize a URL de compartilhamento emitida pelo programa exatamente como foi fornecida, em vez de uma URL de landing ou de um ID de clique gerado. Dois links podem carregar a mesma chave de parceiro e mesmo assim levar a ofertas diferentes: relate separadamente uma divergência de oferta e uma de atribuição. Um redirecionamento rastreado só prova o resultado em nível de link; para uma questão de comissão, confira o cadastro indicado e o status da comissão no dashboard do parceiro.

---

## Ferramentas e Plataformas

### Ferramentas de Programa de Indicação

**Plataformas completas:**
- ReferralCandy — focada em e-commerce
- Ambassador — programas de indicação corporativos
- Friendbuy — e-commerce e assinatura
- GrowSurf — SaaS e empresas de tecnologia
- Mention Me — marketing de indicação com IA
- Viral Loops — campanhas baseadas em templates

**Opções nativas:**
- Stripe (rastreamento básico de indicações)
- HubSpot (integrado ao CRM)
- Segment (rastreamento e analytics)

### Ferramentas de Programa de Afiliados

**Redes de afiliados:**
- ShareASale — grande rede de lojistas
- Impact — parcerias corporativas
- PartnerStack — focada em SaaS
- Tapfiliate — rastreamento simples de afiliados para SaaS
- FirstPromoter — gestão de afiliados para SaaS

**Gestão de Relacionamento com Parceiros (PRM):**
- Introw — PRM completo com registro de negócios, comissões, níveis, QBRs e acompanhamento do engajamento de parceiros ([guia de integração](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md))

**Plataformas adicionais:**
- Rewardful — afiliados integrados ao Stripe
- Refersion — afiliados para e-commerce

### Escolhendo uma Ferramenta

Considere:
- Integração com o seu sistema de pagamento
- Capacidade de detecção de fraude
- Gestão de pagamentos
- Relatórios e analytics
- Opções de personalização
- Preço vs. escala do programa

---

## Prevenção de Fraude

### Fraudes Comuns em Indicações
- Autoindicações (criação de contas falsas)
- Anéis de indicação (grupos que indicam uns aos outros)
- Distribuição não autorizada de cupons ou interceptação de atribuição
- Endereços de e-mail falsos
- VPN/falsificação de dispositivo

### Medidas de Prevenção

**Técnicas:**
- Verificação de e-mail obrigatória
- Fingerprinting de dispositivo
- Monitoramento de endereço IP
- Pagamento da recompensa com atraso (após a ativação)
- Limite mínimo de atividade

**De política:**
- Termos de serviço claros
- Máximo de indicações por período
- Estorno da recompensa em caso de reembolsos/chargebacks
- Revisão manual de padrões suspeitos

**Estruturais:**
- Exigir que o usuário indicado realize uma ação significativa
- Limitar as recompensas vitalícias
- Pagar recompensas em crédito de produto (menos atraente para fraudadores)
