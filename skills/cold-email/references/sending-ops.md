# Operações de Envio

O [deliverability.md](deliverability.md) cobre domínios, warmup e as regras dos provedores de e-mail. Esta referência cobre o lado operacional que estrangula as campanhas depois que elas estão rodando: capacidade das caixas versus quantidade de leads, fluxo diário de novos leads, leads que silenciosamente nunca são enviados, reposição de uma campanha em andamento e a checagem diária que pega tudo isso.

Conteúdo: [admissão de caixas](#admissão-de-caixas) · [limites diários](#limites-diários) · [conta de capacidade](#conta-de-capacidade) · [leads carregados que nunca são enviados](#leads-carregados-que-nunca-são-enviados) · [reposições](#reposições) · [separação de marcas](#separação-de-marcas) · [checagem diária de encanamento](#checagem-diária-de-encanamento) · [stop-loss](#stop-loss)

Em três projetos, o fluxo de leads e o encanamento de envio, e não o texto, foram a restrição determinante:
- Um projeto não contatou nenhum lead novo em 5 de 11 dias de envio em duas semanas.
- Uma campanha ficou "ativa", mas não conseguia enviar, porque suas caixas haviam sido movidas para outro workspace.
- 70 leads validados enviados a uma campanha nunca receberam e-mail. Estavam presos no próprio estado de verificação pendente da ferramenta de envio, e a campanha informava "nenhum lead pronto". Readicioná-los com a verificação da ferramenta desligada resolveu: os leads contatados foram de 18 para 30 na mesma tarde. A lista estava boa; o job de verificação da ferramenta era o que travava.

Os números abaixo são os padrões a que esses projetos chegaram. Ficam no extremo cauteloso das faixas de [deliverability.md](deliverability.md), o que serve a programas pequenos, em que uma caixa queimada é uma grande fatia da capacidade.

## Admissão de caixas

Uma caixa só entra em uma campanha quando todas estas condições são verdadeiras:
- Pontuação de warmup 98 ou mais, e warmup informado como saudável
- Status ativo e conectada, no mesmo workspace da campanha
- Pelo menos 3 semanas de warmup, ou 4 para um domínio novinho

Uma caixa que falha em qualquer uma delas fica no warmup.

## Limites diários

- **Cold sends por caixa por dia:** comece com 5 a 10 e limite em 20, mesmo que o limite da ferramenta permita 30. Mantenha o warmup rodando em paralelo.
- **Teto do conjunto de caixas:** a soma dos limites diários de todas as campanhas que compartilham um conjunto de caixas fica em no máximo **caixas × 10**, a menos que alguém aprove uma rampa.
- **Novos leads por dia:** defina explicitamente em toda campanha. Quando os follow-ups começam, cerca de metade do limite diário da campanha. Deixado no padrão da ferramenta, os follow-ups podem expulsar os leads novos, e o fluxo de leads novos para sem nenhum erro.

## Conta de capacidade

Calcule três números antes de carregar uma coorte:

- **Orçamento diário de envio** = caixas × envios por caixa
- **Total de envios** = leads × etapas da sequência (um pouco menos na prática, já que respostas e bounces param os leads)
- **Pista (runway)** = leads ainda não contatados ÷ novos leads por dia, em dias de envio

**Exemplo trabalhado.** 3 caixas saudáveis a 10 por dia dão um orçamento de 30 envios por dia. Uma coorte de 80 leads em uma sequência de 4 etapas precisa de até 320 envios. Com os leads novos limitados a 15 por dia, a coorte fica totalmente contatada em cerca de 5 a 6 dias de envio; os follow-ups do dia 3 em diante preenchem as outras 15 vagas. Depois disso as caixas só carregam follow-ups, então a próxima coorte precisa estar validada e pronta por volta do dia 4, ou o fluxo de leads novos cai a zero. Se os follow-ups da primeira coorte já preenchem o orçamento, a solução é mais caixas, não um limite maior.

**Toda campanha precisa de um plano de reposição desde o primeiro dia**, não depois que a pista acabar: de onde vem a próxima coorte, quem a valida e o dia em que ela precisa estar carregada.

## Leads carregados que nunca são enviados

Quando uma campanha mostra leads, mas os contatados não sobem, confira nesta ordem:

1. **Status de verificação dos leads.** Se os leads estão no estado de verificação pendente da ferramenta, o job de verificação da própria ferramenta travou. Você já validou a lista, então readicione esses leads com a verificação da ferramenta desligada.
2. **O status de envio ou código de erro da campanha.** "Ativa" na visão de lista não significa que está enviando. Procure "nenhum lead pronto", agenda fora do horário de envio ou um limite diário já consumido pelos follow-ups.
3. **Vínculo das caixas.** Confirme que as caixas da campanha continuam vinculadas, conectadas e no mesmo workspace.
4. **Limite de leads novos.** Confirme que está acima de zero e não deixado em um padrão que os follow-ups consomem.

**Faça o upload com a verificação da ferramenta de envio desligada**, já que você valida antes do upload (veja [deliverability.md](deliverability.md) e a skill **prospecting**), e depois confira o status de verificação em uma amostra de leads logo após cada upload.

## Reposições

Algumas ferramentas de envio só aceitam leads novos em uma campanha em rascunho ou pausada. Repor uma campanha em andamento significa então pausar, adicionar, retomar, e retomar muitas vezes é uma etapa humana. Coloque essa etapa na agenda de alguém, ou a campanha fica pausada.

Prefira carregar uma reposição como uma nova campanha de coorte, para não embaçar a leitura (veja [readout-and-sample-size.md](readout-and-sample-size.md)).

| Via | Como | Use para |
|------|-----|------------|
| **Com portão (gated)** | Puxe os leads, valide e depois adicione | O padrão. Todo lead passa pelo seu validador |
| **Reabastecimento automático sem portão** | A ferramenta ou o provedor de dados adiciona leads automaticamente quando a campanha está baixa | Apenas como reserva de volume. Esses leads pulam o seu validador, então observe os bounces e pause primeiro o reabastecimento se os bounces subirem |

## Separação de marcas

Quando várias marcas compartilham um workspace ou um fundador:
- **As caixas de uma marca só carregam as campanhas dessa marca.**
- **Deduplique entre marcas** antes do upload, para que um mesmo negócio nunca receba pitch de duas das suas marcas.
- **Sem menções cruzadas entre marcas** em assuntos, variáveis, corpos ou assinaturas. Confira principalmente as variáveis de mesclagem; um template compartilhado é o vazamento habitual.
- **O endereço do rodapé** vem da política de privacidade ou dos termos publicados pela própria marca, nunca de um endereço pessoal ou residencial.
- **O assinante** é o dono daquela marca, não a pessoa que opera o outreach.

## Checagem diária de encanamento

Rode em toda campanha ativa, todo dia de envio. Um agente pode rodá-la e sinalizar; uma pessoa corrige o que precisar de acesso.

| Verificação | Saudável | Sinalize quando |
|-------|---------|-----------|
| Status de envio | Enviando | Ativa, mas sem enviar, ou com um código de erro |
| Leads novos contatados hoje | Acima de zero | Zero em um dia de envio com leads não contatados restantes |
| Leads não contatados e pista | Mais dias de pista do que a reposição leva para ficar pronta | Menos de 3 dias de envio sem reposição carregada |
| Leads presos em verificação pendente | Nenhum | Qualquer um |
| Caixas | Todas conectadas e ativas | Qualquer uma desconectada, pausada ou movida para outro workspace |
| Pontuação de warmup | 98+ | Abaixo de 98 (tire de campanhas novas); abaixo de 90 (stop-loss) |
| Taxa de bounce | Abaixo de 2% | 2% ou mais |

## Stop-loss

Pause a campanha e avise o responsável em qualquer um destes casos:
- **Taxa de bounce acima de 2%**
- **Qualquer reclamação de spam.** Em volume pequeno, uma reclamação já passa da linha de 0,1%: uma em 300 envios é 0,33%.
- **Pontuação de warmup abaixo de 90** em qualquer caixa da campanha

A tabela completa de stop-loss, incluindo posicionamento e blocklists, está em [deliverability.md](deliverability.md#regras-de-stop-loss).
