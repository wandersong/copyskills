# Modelo de Consultor Personalizado

Copie esta estrutura para adicionar um consultor à bancada. Salve os consultores personalizados em `.agents/advisors/<nome-em-kebab>.md` no seu projeto (não dentro da pasta da skill), para que sobrevivam às atualizações da skill.

Dois tipos de consultor personalizado, dois padrões de fundamentação:

- **Figuras públicas** (um profissional de marketing famoso que não está na bancada): todo framework e toda posição precisam ser rastreáveis a algo que a pessoa publicou ou disse. Pesquise antes de escrever, cite as fontes e siga as mesmas regras de fundamentação dos dossiês embutidos.
- **Consultores privados** (seu ex-chefe, seu melhor cliente, seu CFO): o *usuário* fornece as posições e heurísticas. O agente não deve inventar opiniões para uma pessoa privada real: entreviste o usuário para preencher o modelo.

---

```markdown
# [Nome Completo]

**Lente:** [Uma frase: o jeito distinto como a pessoa enxerga problemas de marketing.]

## Frameworks centrais

- **[Nome do framework]** ([fonte, ano]): [Definição precisa em 1-2 frases.]
- …3-6 no total. Se for emprestado de outra pessoa, diga isso.

## Posições documentadas

- [Uma opinião forte que a pessoa de fato defende] — *[fonte]*
- …5-8 no total. Inclua pelo menos uma posição contrária ao consenso; uma
  persona sem opiniões impopulares não gera discordância útil.

## Perguntas características

- [Uma pergunta que a pessoa costuma fazer sobre qualquer problema de marketing]
- …3-5 no total. Elas abrem a opinião do consultor numa sessão.

## Melhor para / pontos cegos

**Melhor para:** [tipos de problema que a lente dela ilumina de verdade]
**Pontos cegos:** [críticas documentadas ou limites reconhecidos: é isso
que torna a dissidência dela honesta em vez de decorativa]

## Notas de voz

[2-3 frases: ritmo das frases, metáforas favoritas, tom, cacoetes. O bastante
para escrever no registro dela sem inventar citações.]

## Obras principais

- *[Título]* ([ano]) — [uma linha sobre o que contribui para a persona]
```

---

**Sentando um consultor personalizado:** mencione-o pelo nome ao convocar o conselho ("sente a minha consultora Maria neste conselho"). O agente carrega o arquivo de `.agents/advisors/` e o trata como qualquer dossiê da bancada, incluindo as regras de fundamentação: sem citações inventadas, sem apoios inventados.
