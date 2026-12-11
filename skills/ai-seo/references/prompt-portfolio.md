# Desenho do portfólio de prompts

Os prompts que você acompanha decidem o que significam os seus números de visibilidade em IA. Um portfólio entupido de perguntas de glossário vai reportar uma visibilidade saudável enquanto você perde todas as shortlists. Esta referência cobre como escolher os prompts, agrupá-los, versioná-los e com que frequência rodá-los, incluindo as conversas de compra com várias interações que prompts isolados perdem.

## Comece pela pergunta de medição

Anote a decisão que os números vão orientar antes de escolher um único prompt. "Estamos na shortlist dos compradores de mercado médio de [categoria] nos EUA?" pede um portfólio diferente de "A reescrita dos nossos docs consertou como o Claude descreve os limites da nossa API?"

## Construa a partir da demanda real

Use as palavras que os compradores de fato digitam. Em ordem de preferência:

1. Prompts que os compradores relatam diretamente (uma pergunta de acompanhamento "O que você perguntou à IA?" no seu campo de como ficou sabendo, anotações de ligações de vendas)
2. Dados de demanda de prompts de uma ferramenta de acompanhamento, se você tiver
3. Pesquisa com clientes, tickets de suporte, tópicos de comunidades e objeções de vendas
4. Os seus termos de busca, reescritos como alguém os formularia para um assistente

Não transforme mecanicamente uma lista de palavras-chave em perguntas. "crm pequena empresa" e "Que CRM uma agência de 5 pessoas deve usar se vivemos no Gmail?" recuperam fontes diferentes.

## Cubra as famílias de intenção

| Família | Formato de exemplo |
|---|---|
| Descoberta de categoria | "Que ferramentas os times usam para [tarefa]?" |
| Pesquisa de problema e solução | "Como eu faço para parar [problema]?" |
| Comparações e alternativas | "[Você] vs [concorrente]", "alternativas a [concorrente]" |
| Recomendações e "melhor para" | "Melhor [categoria] para [segmento ou restrição]" |
| Confiança, risco e validação | "[Você] é confiável?" "[Você] tem SOC 2?" |
| Preço, disponibilidade, compatibilidade, limites | "Preço do [você]", "[Você] funciona com [ferramenta]?" |
| Implementação e solução de problemas | "Como eu configuro o [você] com [stack]?" |
| Local, compras ou regulado | Somente quando se aplicam ao negócio |

Pese as famílias pelo valor para o negócio. Uma citação para uma pergunta de definição raramente vende alguma coisa; veja o filtro de receita na etapa de auditoria do SKILL.md.

## Três coortes

| Coorte | Finalidade | Regras |
|---|---|---|
| **Núcleo estável** | Medição de tendência | Muda raramente e só por versionamento. É o conjunto sobre o qual você reporta. |
| **Exploratória** | Demanda emergente, novos segmentos, novos concorrentes | Gira livremente. Promova prompts ao núcleo quando provarem valor. |
| **Controles de diagnóstico** | Resultados conhecidos que dizem se a medição derivou | Inclua prompts em que você deve sempre aparecer (o nome da sua marca) e nunca aparecer (uma categoria sem relação). Se eles se moverem, a ferramenta ou o mecanismo mudou, e o seu trabalho não teve nada a ver com isso. |

Mantenha mecanismos, mercados, idiomas e personas como configurações separadas. Uma execução do ChatGPT em inglês dos EUA e uma do Gemini em alemão são medições diferentes; veja [multilingual-and-commerce.md](multilingual-and-commerce.md).

Adicione variantes de paráfrase apenas onde precisar medir a sensibilidade à redação. Caso contrário, reúna as variantes da mesma intenção em um único prompt central.

## Com que frequência rodar

Dois regimes, conforme o tamanho do portfólio:

- **Um portfólio amplo (centenas de prompts):** uma vez por dia costuma bastar. Na comparação da Profound de 753 prompts em sete plataformas ao longo de duas semanas, as estimativas de visibilidade de uma execução diária ficaram a cerca de dois pontos percentuais de rodar cada prompt dez vezes por dia (Profound, julho de 2026). Execuções extras ajudaram mais a parcela de citações do que a visibilidade e não conseguiram eliminar a deriva diária das plataformas. A composição importou mais do que a frequência.
- **Um conjunto pequeno (os 10–20 prompts de uma auditoria DIY), experimentos curtos ou precisão na parcela de citações:** rode cada prompt várias vezes (3–5 por plataforma) e reporte a taxa com o tamanho da amostra, como descreve a seção de monitoramento do SKILL.md. Com poucos prompts, uma execução por prompt é, em sua maior parte, ruído.

A Profound vende acompanhamento de visibilidade em IA, então trate esses números como pesquisa de fornecedor de uma única configuração. Outros trackers incluem Ahrefs Brand Radar, Semrush, Peec AI, Otterly e ZipTie; confira o que cada um amostra antes de comparar os números deles.

## Versione o portfólio

- Dê ao portfólio um número de versão e registre cada adição, remoção e mudança de peso com data e motivo.
- Nunca compare dois períodos que usaram portfólios materialmente diferentes. Recalcule sobre os prompts que os dois períodos compartilham.
- Congele o núcleo durante um experimento.

## Leia os resultados por tema e conserte antes de criar

Pontue o portfólio por tema de compra, não prompt por prompt. "Melhor API de autenticação", "provedor de SSO para SaaS" e "ferramentas de autenticação SAML" são um único tema. Para cada tema, conte com que frequência você e cada concorrente aparecem nos prompts e nas execuções dele: um concorrente em 18 de 25 execuções enquanto você está em 4 é por onde começar, não um único prompt em que os dois apareceram uma vez.

Para os temas que você está perdendo:

1. **Abra as fontes que o mecanismo citou quando os concorrentes venceram.** Registre a página, o domínio, o tipo de página e qual concorrente ela menciona. Depois de 20 a 30 prompts, as mesmas páginas e domínios se repetem.
2. **Confira se você já tem uma página que deveria vencer.** Se existe, descubra por que ela não aparece (intenção errada, desatualizada, resposta enterrada, sem a prova ou a comparação que a página vencedora tem) antes de escrever uma nova. Duas páginas fracas sobre um tema é pior que uma página consertada.
3. **Descarte a camada técnica** (indexação, acesso de crawlers, links internos) antes de reescrever qualquer coisa.
4. **Decida a correção:** uma página nova, uma página existente melhor, fatos atualizados ou fontes de terceiros (páginas de comparação e discussões em que você está ausente).
5. **Rode de novo o portfólio idêntico** quando as mudanças forem rastreadas, com os mesmos prompts e mecanismos, e compare por tema.

*Método de lacunas por tema adaptado da auditoria de busca por IA da Jam (outubro de 2026).*

## Jornadas de compra com várias interações

Os compradores não param em um único prompt. As conversas comerciais no ChatGPT tinham menos chance de acabar após uma interação do que as informacionais, e a intenção comercial subiu de 13,9% para 19,2% das conversas amostradas em um ano (Profound, agosto de 2026; estimativas amostrais e modeladas). Uma pesquisa anterior da Profound achou que as citações da web se concentram nas interações iniciais de uma conversa de pesquisa (Profound, dados do 4º tri de 2025). Então o prompt de abertura decide quais fontes são puxadas, e as interações seguintes decidem quem fica na shortlist.

Mapeie a jornada por etapa e depois escreva um prompt de abertura e dois ou três acompanhamentos realistas para cada uma:

| Etapa | Acompanhamento típico |
|---|---|
| Definir a necessidade | "O que devo procurar em um(a) [categoria]?" |
| Montar uma shortlist | "Quais destes funcionam para [restrição]?" |
| Comparar | "Como o [A] se compara ao [B] em [critério]?" |
| Validar | "Do que os usuários reclamam no [A]?" |
| Resolver o risco | "Posso migrar do [incumbente] sem perder [dados]?" |
| Escolher | "Qual você escolheria para um time como o meu?" |

Rode a conversa em uma única sessão e registre, por interação, se você foi mencionado, recomendado, citado ou descartado, e o enquadramento em torno da menção. A interação em que você sai da shortlist é a lacuna de conteúdo ou de evidência a consertar. Acompanhe separadamente a menção, a inclusão na shortlist, o enquadramento e as citações; veja a escada de visibilidade em [citations-vs-recommendations.md](citations-vs-recommendations.md).

Primeiro decida se as conversas de compra com IA importam para a categoria. A Profound achou que a parcela de intenção comercial variou cerca de dez vezes entre os setores no mesmo estudo.

---

*Linhagem do framework: o desenho de coortes, os regimes de cadência e o mapa de jornada são adaptados (reexpressos e reestruturados) das skills ai-prompt-portfolio-builder e commercial-ai-journey-mapper da Profound, licenciadas sob MIT, e dos estudos que elas citam (julho e agosto de 2026), com crédito.*
