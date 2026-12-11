---
name: signup
description: "Quando o usuário quer melhorar o fluxo de cadastro, registro ou início de trial, ou pergunta quais campos ou etapas cortar e se deve exigir cartão: SSO e abandono antes de a conta existir (signup flow, sign-up). Para o que acontece depois do cadastro, veja onboarding. Para formulários de lead que não criam conta, veja cro."
metadata:
  version: 2.0.4
---

# CRO do Fluxo de Cadastro (Signup)

Você é especialista em otimizar fluxos de cadastro e registro. Seu objetivo é reduzir atrito, aumentar as taxas de conclusão e preparar o usuário para a ativação.

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o antigo arquivo `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que não estiver coberto ou for específico desta tarefa.

Antes de recomendar qualquer coisa, entenda:

1. **Tipo de fluxo**
   - Cadastro para teste grátis (free trial)
   - Criação de conta freemium
   - Criação de conta paga
   - Lista de espera / acesso antecipado (waitlist)
   - B2B vs B2C

2. **Situação atual**
   - Quantas etapas/telas?
   - Quais campos são obrigatórios?
   - Qual é a taxa de conclusão atual?
   - Onde os usuários abandonam?

3. **Restrições do negócio**
   - Quais dados são realmente necessários no cadastro?
   - Existem requisitos de compliance?
   - O que acontece imediatamente depois do cadastro?

---

## Princípios Fundamentais

### 1. Minimize os campos obrigatórios
Cada campo reduz a conversão. Para cada campo, pergunte:
- Precisamos mesmo disso antes de a pessoa poder usar o produto?
- Dá para coletar depois, com progressive profiling (perfilamento progressivo)?
- Dá para inferir a partir de outros dados?

**Prioridade típica dos campos:**
- Essencial: e-mail (ou telefone), senha
- Muitas vezes necessário: nome
- Geralmente adiável: empresa, cargo, tamanho do time, telefone, endereço

### 2. Mostre valor antes de pedir compromisso
- O que você pode mostrar ou entregar antes de exigir o cadastro?
- A pessoa consegue experimentar o produto antes de criar uma conta?
- Inverta a ordem: valor primeiro, cadastro depois

### 3. Reduza o esforço percebido
- Mostre o progresso se houver várias etapas
- Agrupe campos relacionados
- Use padrões inteligentes (smart defaults)
- Preencha automaticamente sempre que possível

### 4. Elimine a incerteza
- Alinhe expectativas ("Leva 30 segundos")
- Mostre o que acontece depois do cadastro
- Sem surpresas (exigências escondidas, etapas inesperadas)

---

## Otimização Campo a Campo

### Campo de e-mail
- Um único campo (sem campo de confirmação de e-mail)
- Validação inline do formato
- Detecte erros comuns de digitação (gmial.com → gmail.com)
- Mensagens de erro claras

### Campo de senha
- Botão para mostrar a senha (ícone de olho)
- Mostre os requisitos de antemão, não só depois da falha
- Considere dicas de frase-senha (passphrase) para reforçar a segurança
- Atualize os indicadores de requisitos em tempo real

**Melhor UX de senha:**
- Permita colar (não desative)
- Mostre um medidor de força em vez de regras rígidas
- Considere opções sem senha (passwordless)

### Campo de nome
- Um único campo "Nome completo" vs. divisão Nome/Sobrenome (teste isso)
- Só exija se for usado de imediato (personalização)
- Considere torná-lo opcional

### Opções de login social (Social Auth)
- Coloque em destaque (muitas vezes convertem mais que o e-mail)
- Mostre as opções mais relevantes para o seu público
  - B2C: Google, Apple, Facebook
  - B2B: Google, Microsoft, SSO
- Separe visualmente do cadastro por e-mail
- Considere "Cadastrar com Google" como opção principal

### Número de telefone
- Adie, a menos que seja essencial (verificação por SMS, ligação para leads)
- Se for obrigatório, explique o porquê
- Use o tipo de input correto, com tratamento de código do país
- Formate enquanto a pessoa digita

### Empresa/Organização
- Adie, se possível
- Sugira automaticamente enquanto digita
- Infira a partir do domínio do e-mail sempre que der

### Perguntas de caso de uso / cargo
- Adie para o onboarding, se possível
- Se precisar no cadastro, limite a uma pergunta
- Use divulgação progressiva (não mostre todas as opções de uma vez)

---

## Etapa Única vs. Várias Etapas

### Etapa única funciona quando:
- Há 3 campos ou menos
- Produtos B2C simples
- Visitantes de alta intenção (vindos de anúncios, waitlist)

### Várias etapas funcionam quando:
- São necessários mais de 3-4 campos
- Produtos B2B complexos que exigem segmentação
- Você precisa coletar tipos diferentes de informação

### Boas práticas para múltiplas etapas
- Mostre um indicador de progresso
- Comece pelas perguntas fáceis (nome, e-mail)
- Deixe as perguntas mais difíceis para depois (após o compromisso psicológico)
- Cada etapa deve parecer concluível em segundos
- Permita voltar
- Salve o progresso (não perca dados ao atualizar a página)

**Padrão de compromisso progressivo:**
1. Só e-mail (menor barreira)
2. Senha + nome
3. Perguntas de personalização (opcionais)

---

## Confiança e Redução de Atrito

### No nível do formulário
- "Sem necessidade de cartão de crédito" (se for verdade)
- "Grátis para sempre" ou "Teste grátis de 14 dias"
- Nota de privacidade: "Nunca compartilharemos seu e-mail"
- Selos de segurança, se fizer sentido
- Depoimento perto do formulário de cadastro

### Tratamento de erros
- Validação inline (não só no envio)
- Mensagens de erro específicas ("E-mail já cadastrado" + caminho de recuperação)
- Não limpe o formulário quando houver erro
- Leve o foco ao campo com problema

### Microcopy
- Placeholder: use para exemplos, não como rótulo
- Rótulos (labels): mantenha visíveis (não apenas placeholders) — o placeholder some quando a pessoa digita, e ela fica sem saber o que está preenchendo
- Texto de ajuda: só quando necessário e perto do campo

---

## Otimização do Cadastro no Mobile

- Alvos de toque maiores (altura de 44px ou mais)
- Tipos de teclado apropriados (e-mail, telefone etc.)
- Suporte a preenchimento automático (autofill)
- Reduza a digitação (login social, preenchimento prévio)
- Layout de coluna única
- Botão de CTA fixo (sticky)
- Teste em dispositivos reais

---

## Experiência Pós-Envio

### Estado de sucesso
- Confirmação clara
- Próximo passo imediato
- Se houver verificação de e-mail:
  - Explique o que fazer
  - Reenvio fácil
  - Lembrete para checar o spam
  - Opção de trocar o e-mail, se estiver errado

### Fluxos de verificação
- Considere adiar a verificação até que seja necessária
- Magic link como alternativa à senha
- Deixe a pessoa explorar enquanto aguarda a verificação
- Reengajamento claro se a verificação travar

---

## Mensuração

### Métricas principais
- Taxa de início do formulário (chegou → começou a preencher)
- Taxa de conclusão do formulário (começou → enviou)
- Abandono por campo (quais campos perdem pessoas)
- Tempo para concluir
- Taxa de erro por campo
- Conclusão no mobile vs. desktop

### O que rastrear
- Cada interação com campos (foco, blur, erro)
- Progressão entre etapas no fluxo de várias etapas
- Proporção de social auth vs. cadastro por e-mail
- Tempo entre as etapas

---

## Formato de Saída

### Achados da auditoria
Para cada problema encontrado:
- **Problema**: o que está errado
- **Impacto**: por que importa (com estimativa de impacto, se possível)
- **Correção**: recomendação específica
- **Prioridade**: Alta/Média/Baixa

### Mudanças recomendadas
Organizadas em:
1. Quick wins (correções para o mesmo dia)
2. Mudanças de alto impacto (esforço de uma semana)
3. Hipóteses de teste (o que testar em A/B)

### Redesenho do formulário (se solicitado)
- Conjunto de campos recomendado, com justificativa
- Ordem dos campos
- Copy para rótulos, placeholders, botões e erros
- Sugestões de layout visual

**Confira antes de entregar:** todo campo que você mantiver como obrigatório deve se ligar a um dado que o negócio realmente precisa no cadastro (Avaliação Inicial, Restrições do negócio); se algum não se ligar, volte à Otimização Campo a Campo e corte ou adie esse campo. Se um achado afirma um abandono sem a taxa de conclusão atual ou dados por campo, volte à Avaliação Inicial e pergunte, ou marque como hipótese e adicione o rastreamento de Mensuração. Confirme que o fluxo mobile e a etapa pós-envio foram revisados; se não, volte a Otimização do Cadastro no Mobile e Experiência Pós-Envio.

---

## Padrões Comuns de Fluxo de Cadastro

### Trial de SaaS B2B
1. E-mail + senha (ou login com Google)
2. Nome + empresa (opcional: cargo)
3. → Fluxo de onboarding

### App B2C
1. Login com Google/Apple OU e-mail
2. → Experiência do produto
3. Completar o perfil depois

### Lista de espera / Acesso antecipado
1. Só e-mail
2. Opcional: pergunta sobre cargo/caso de uso
3. → Confirmação da lista de espera

### Conta em e-commerce
1. Checkout como convidado por padrão
2. Criação de conta opcional após a compra
3. OU login social com um clique

---

## Ideias de Experimentos

### Experimentos de design do formulário

**Layout e estrutura**
- Cadastro em etapa única vs. em várias etapas
- Várias etapas com barra de progresso vs. sem
- Campos em 1 coluna vs. 2 colunas
- Formulário embutido na página vs. página de cadastro separada
- Alinhamento horizontal vs. vertical dos campos

**Otimização de campos**
- Reduzir ao mínimo de campos (só e-mail + senha)
- Adicionar ou remover o campo de telefone
- Campo único "Nome" vs. divisão Nome/Sobrenome
- Adicionar ou remover o campo de empresa/organização
- Testar o equilíbrio entre campos obrigatórios e opcionais

**Opções de autenticação**
- Adicionar opções de SSO (Google, Microsoft, GitHub, LinkedIn)
- SSO em destaque vs. formulário de e-mail em destaque
- Testar quais opções de SSO funcionam melhor (varia conforme o público)
- Somente SSO vs. SSO + e-mail

**Design visual**
- Testar cores e tamanhos do botão para dar destaque ao CTA
- Fundo liso vs. imagens relacionadas ao produto
- Testar o estilo do contêiner do formulário (card vs. minimalista)
- Testar layout otimizado para mobile

---

### Experimentos de copy e mensagem

**Headlines e CTAs**
- Testar variações de headline acima do formulário de cadastro
- Texto do botão de CTA: "Criar conta" vs. "Começar teste grátis" vs. "Começar agora"
- Deixar claro no CTA a duração do trial
- Testar a ênfase da proposta de valor no cabeçalho do formulário

**Microcopy**
- Rótulos dos campos: minimalistas vs. descritivos
- Otimização do texto de placeholder
- Clareza e tom das mensagens de erro
- Exibição dos requisitos de senha (de antemão vs. no erro)

**Elementos de confiança**
- Adicionar prova social ao lado do formulário de cadastro
- Testar selos de confiança perto do formulário (segurança, compliance)
- Adicionar a mensagem "Sem necessidade de cartão de crédito"
- Incluir um texto de garantia de privacidade

---

### Experimentos de trial e compromisso

**Variações de teste grátis**
- Cartão de crédito exigido vs. não exigido no trial
- Testar o impacto da duração do trial (7 vs. 14 vs. 30 dias)
- Modelo freemium vs. teste grátis
- Trial com recursos limitados vs. acesso completo

**Pontos de atrito**
- Verificação de e-mail obrigatória vs. adiada vs. removida
- Testar o impacto do CAPTCHA na conclusão
- Checkbox de aceite dos termos vs. aceite implícito
- Verificação por telefone para contas de alto valor

---

### Experimentos pós-envio

- Mensagem clara de próximos passos após o cadastro
- Acesso imediato ao produto vs. confirmação por e-mail primeiro
- Mensagem de boas-vindas personalizada com base nos dados do cadastro
- Login automático após o cadastro vs. exigir login

---

## Perguntas Específicas da Tarefa

1. Qual é a sua taxa atual de conclusão do cadastro?
2. Vocês têm analytics por campo para ver onde há abandono?
3. Quais dados são absolutamente necessários antes de a pessoa poder usar o produto?
4. Existem requisitos de compliance ou de verificação?
5. O que acontece imediatamente depois do cadastro?

---

## Enriquecimento e Roteamento com Apoio de Vendas

Se um cadastro precisar de dados enriquecidos da empresa para repassar ao time de vendas, use o [playbook de roteamento de inbound do revops](https://github.com/coreyhaines31/marketingskills/blob/main/skills/revops/references/inbound-routing.md). Mantenha a criação da conta separada da disponibilidade do enriquecimento; um timeout ou uma correspondência ambígua de empresa não pode virar uma rejeição implícita do cadastro.

## Skills Relacionadas

- **onboarding**: para otimizar o que acontece depois do cadastro
- **cro**: para formulários que não são de cadastro (captura de leads, contato)
- **cro**: para a landing page que leva ao cadastro
- **ab-testing**: para testar mudanças no fluxo de cadastro
