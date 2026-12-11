# Caminho Mínimo até o Valor (MPTV)

**Caminho Mínimo até o Valor (Minimum Path to Value, MPTV)** — o menor número de passos para vivenciar valor *suficiente* para tomar uma decisão com confiança.

Não é o caminho mais rápido até *qualquer* valor, e também não é o tour completo de funcionalidades. É a rota mais curta até um momento convincente o bastante para o usuário decidir "sim, isto é para mim". Todo o resto espera.

## Por que menos passos vencem: a Lei de Hick

**Lei de Hick** — o tempo e o esforço para tomar uma decisão crescem com o número e a complexidade das escolhas. Cada passo, campo e opção no onboarding é mais uma decisão. Mais decisões = mais hesitação, mais abandono.

O MPTV é a aplicação deliberada da Lei de Hick ao onboarding: reduza o caminho ao menor número de decisões necessárias para chegar ao valor.

## A realidade do abandono

Você tem muito menos tempo e paciência do que imagina:

- **40–60% dos usuários que se cadastram para um teste grátis abandonam após uma única sessão** — e nunca mais voltam.
- **75–80% do abandono de trial acontece no primeiro dia.**

A decisão de ficar ou ir embora é tomada quase de imediato. Se o valor não for alcançado na primeira sessão, a maioria dos usuários já foi embora. O MPTV existe porque a janela é tão pequena.

## O processo: inventariar → remover → reconstruir

Construa (ou conserte) o seu MPTV em três passadas:

1. **Faça o inventário.** Liste *cada* passo entre o cadastro e o valor — toda tela, campo de formulário, clique, confirmação, pedido de permissão e empty state. Seja exaustivo e honesto. A maioria dos times subestima em metade o próprio número de passos.

2. **Remova o que não é essencial.** Para cada passo, pergunte: o usuário *precisa* fazer isso para chegar ao valor agora? Se não, corte, adie, pré-preencha ou torne ignorável. O padrão é remover. Configuração, perfil completo, ajustes avançados e educação do tipo "bom saber" quase nunca são essenciais para o primeiro valor.

3. **Reconstrua / itere.** Reconstrua o caminho apenas com o que sobreviveu, na ordem valor-primeiro. Depois meça e itere — a primeira reconstrução é uma hipótese, não uma linha de chegada. Observe onde os usuários ainda travam e corte de novo.

## Padrões de referência

Produtos com caminhos até o valor famosos por serem curtos:

| Produto | Padrão de MPTV |
|---------|----------------|
| **Stripe** | Uma integração de pagamento funcionando em **~7 linhas de código / ~60% de ativação** — valor (uma cobrança real) antes de qualquer acabamento de conta. |
| **Calendly** | Configuração em **3 passos** até um link de agendamento compartilhável e funcional. O valor é um link que você pode enviar imediatamente. |
| **Notion** | **Divulgação progressiva** — começa quase vazio, revela funcionalidades só quando o usuário precisa delas. O caminho até o primeiro valor (uma página escrita) é trivial; a profundidade se revela depois. |

O padrão nos três: chegar rápido a um resultado real e utilizável e esconder a complexidade até que ela seja pedida.

## Aplicando

- Defina primeiro o momento de valor (o momento aha — veja o SKILL.md). O MPTV é o caminho *até* esse momento.
- Conte os seus passos atuais antes de otimizar. Você não consegue remover o que não inventariou.
- Trate cada passo mantido como culpado até que se prove essencial.
- Meça a conclusão por passo e o time-to-value depois de cada reconstrução; as estatísticas de abandono significam que a sua margem de erro é uma sessão.
