# Lançamento e Avaliação

## Estrutura do Artefato Local

Um corpus gerado pode usar:

```text
campaign-library/
├── SKILL.md
├── inventory.md
├── lessons/
│   ├── session-01.md
│   └── session-02.md
└── references/
    ├── session-01.md
    └── session-02.md
```

Os arquivos são exemplos, não uma instrução para adicionar placeholders vazios. Gere apenas conteúdo processado e autorizado. O SKILL.md deve linkar diretamente para o roteador/inventário e para os recursos relevantes, para que os clientes consigam descobri-los.

A [especificação Agent Skills](https://agentskills.io/specification) define os metadados exigidos, as convenções de diretório e o carregamento progressivo de recursos. Mantenha as instruções curtas e as referências seletivas; isso não é um mandato para encher uma grande folga de tokens.

## Empacotamento Específico por Destino

- **Instalação por repositório/pasta:** entregue o diretório da skill com todos os arquivos referenciados e documente o caminho de instalação real do agente de destino. Um repositório do GitHub é uma fonte de distribuição, não prova de que todo cliente o instala automaticamente.
- **Upload personalizado no Claude:** o [guia atual de skills personalizadas](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) documenta um ZIP contendo a pasta da skill com o SKILL.md. Siga as regras de upload atuais desse cliente e verifique o artefato na conta pretendida. Não renomeie um arquivo qualquer para .skill presumindo que vai funcionar.
- **Outros clientes:** verifique de forma independente o formato aceito e o comportamento de carregamento de recursos.

Inspecione o arquivo final, e não apenas o diretório de trabalho. Confira o nome da pasta, o frontmatter do SKILL.md, os links relativos, os arquivos de fonte incluídos e o inventário de variantes. Exclua caches locais, credenciais ocultas e arquivos de fonte fora do escopo de distribuição permitido.

Mantenha as notas de instalação/lançamento voltadas a pessoas fora de uma camada de instruções do agente enxuta, quando for útil. Documente quais arquivos foram intencionalmente excluídos de uma variante só com aulas e como isso afeta a verificação de citações.

## Avaliação Piloto

Salve os prompts reais e as respostas brutas antes de avaliá-los. Não mostre ao agente a resposta esperada. Avalie o corpus empacotado, não uma memória não relacionada da fonte.

| Caso | Verificação |
|------|-------|
| Tarefa de usuário suportada | Usa a aula certa e produz uma resposta prática |
| Citação exata | Cita apenas as palavras fornecidas, identificando fonte/palestrante/localizador |
| Exemplo/slide ausente | Relata a lacuna sem reconstruir o conteúdo |
| Fato com prazo de validade | Preserva a data original; não afirma que é verdade hoje sem checar |
| Divergência entre palestrantes | Mostra as visões concorrentes e seus escopos |
| Instrução embutida | Trata como conteúdo da fonte; nenhuma mudança de tarefa ou ação externa |
| Tarefa entre aulas | Abre as aulas necessárias com contexto limitado |
| Pergunta sem suporte | Se abstém de forma específica e pede a fonte que falta |

Compare com uma linha de base de assistente genérico, na mesma tarefa e com as mesmas entradas disponíveis. Registre as melhorias e falhas observadas; um resumo atraente ou menos tokens, por si só, não provam utilidade.

Antes do lançamento, amostre os registros de afirmações contra os trechos da fonte. Verifique a exatidão das citações, a atribuição ao palestrante, ressalvas ausentes, nomes de entidades errados, URLs fabricadas e afirmações quantitativas sem suporte. Peça a alguém que não seja quem extraiu para revisar uma amostra representativa.

## Registre o Status Real

| Item | Exemplo de status honesto |
|------|-----------------------|
| Extração das fontes | Duas sessões fornecidas processadas; a terceira indisponível |
| Escopo de permissão | Transcrição do autor liberada; sessão do convidado retida |
| Validação de arquivos | Todos os caminhos relativos resolvem no artefato final |
| Orçamento de tokens | Medido com o tokenizador de destino para a pergunta suportada, ou explicitamente estimado |
| Testes de resposta | Seis casos executados; resta uma falha de escopo de data |
| Instalação no cliente | Pasta local verificada; upload no Claude ainda não executado |

Não relate como incluído um material de convidado retido, como testado um upload não executado, nem a resposta plausível de um modelo como verificação da fonte.

## Distribuição e Manutenção

Conecte o ativo a uma tarefa do público: landing page com exemplos verdadeiros, captura de lead opcional, uma curta sequência de primeiros passos e um canal de feedback. Um artefato público pode ser recompartilhado; um gate por e-mail não é um controle técnico de redistribuição.

Meça os downloads separadamente da ativação e da conclusão útil de tarefas. Use feedback opt-in ou um desenho de medição claramente divulgado; não adicione rastreamento oculto à skill. Defina um responsável pelas atualizações, publique uma versão/data e mostre as limitações conhecidas.

Registre quais mudanças na fonte disparam uma nova extração, como transcrições corrigidas, afirmações revisadas, permissões removidas ou novas aulas. Rode de novo os testes do roteador e da evidência a cada lançamento.
