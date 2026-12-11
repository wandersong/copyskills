# Apple App Store: Especificações e Diretrizes Oficiais

Todos os dados vêm de developer.apple.com, posição de março de 2026.

## Limites de Caracteres

| Campo                           | Limite              | Indexado para busca?        | Observações                                                    |
| ------------------------------- | ------------------- | --------------------------- | -------------------------------------------------------------- |
| Nome do app                     | 30 caracteres (mín. 2) | Sim                      | Deve ser único; sem marcas registradas, nomes de concorrentes, preços |
| Subtítulo                       | 30 caracteres       | Sim                         | Sem alegações não verificáveis                                 |
| Palavras-chave                  | 100 caracteres      | Sim (oculto)                | Vírgulas, sem espaços entre os termos                          |
| Descrição                       | 4.000 caracteres    | **Não**                     | Apenas texto simples, sem HTML                                 |
| Texto promocional               | 170 caracteres      | **Não** (confirmado pela Apple) | Atualizável sem uma nova versão                            |
| Novidades (What's New)          | 4.000 caracteres    | Não                         | Obrigatório em todas as versões depois da primeira             |
| Nome da compra no app (IAP)     | 35 caracteres       | Sim                         | Aparece na busca                                               |
| Descrição da compra no app (IAP)| 55 caracteres       | Não                         |                                                                |
| Nome do evento no app           | 30 caracteres       | Sim                         | Title case obrigatório                                         |
| Descrição curta do evento no app| 50 caracteres       | Sim                         | Sentence case                                                  |
| Descrição longa do evento no app| 120 caracteres      | Não                         | Sentence case                                                  |

**Campo de palavras-chave: planeje 100 caracteres por localização.** A página de Ajuda
da Apple diz "até 100 bytes", mas o validador do App Store Connect conta caracteres: uma
string coreana de 100 caracteres (cerca de 270 bytes em UTF-8) é salva, e 102 caracteres é
rejeitada com "Keywords for Korean cannot be longer than 100 characters" (observado em
dezembro de 2026). Páginas em chinês, japonês, coreano e árabe recebem os 100
caracteres completos, e não um terço deles. Confira a contagem restante no App Store Connect antes de
enviar, já que a Apple pode mudar qualquer um dos lados.

## Especificações de Screenshots

| Dispositivo       | Obrigatório?     | Quantidade | Dimensões (retrato)        |
| ----------------- | ---------------- | ---------- | -------------------------- |
| iPhone 6,9"       | **Obrigatório**  | 1-10       | 1260 x 2736                |
| iPad 13"          | **Obrigatório**  | 1-10       | 2064 x 2752                |
| Mac               | Se aplicável     | 1-10       | Até 2880 x 1800 (16:10)    |
| Apple Watch       | Se aplicável     | 1-10       | Varia conforme o modelo    |
| Apple TV          | Se aplicável     | 1-10       | 1920 x 1080 ou 3840 x 2160 |
| Apple Vision Pro  | Se aplicável     | 1-10       | 3840 x 2160                |

- Formatos: JPEG, PNG
- A Apple redimensiona automaticamente a partir dos tamanhos-base obrigatórios para os dispositivos menores

## Especificações do Vídeo de Preview do App

- **Quantidade:** Até 3 por app
- **Duração:** 15-30 segundos
- **Tamanho máximo do arquivo:** 500 MB
- **Codecs:** H.264 (10-12 Mbps, até 30fps) ou ProRes 422 HQ
- **Áudio:** Estéreo, AAC de 256 kbps ou PCM, 44,1/48 kHz
- **Formatos:** .mov, .m4v, .mp4
- **Comportamento:** Reproduz automaticamente sem som na página do produto (iOS 11+)

## Custom Product Pages (CPPs)

- **Máximo:** 70 páginas adicionais (mais 1 padrão)
- **Personalizável:** Screenshots, texto promocional, previews do app, deep links (iOS 18+)
- **Palavras-chave:** Cada combinação de palavras-chave deve ser exclusiva de uma única CPP
- **Revisão:** Enviadas ao App Review independentemente das atualizações do app
- **Busca orgânica:** As CPPs aparecem nos resultados de busca orgânica desde julho de 2025
- **Desempenho:** +2,5 pontos percentuais nos acessos vindos da busca orgânica em relação à página padrão; em todo o tráfego de CPPs, o ganho médio é de +5,9% para apps (veja [benchmarks.md](benchmarks.md))

## Product Page Optimization (Teste A/B)

- **Tratamentos:** Até 3 contra o original
- **Testável:** Ícones do app, screenshots, vídeos de preview do app
- **NÃO testável:** Título, subtítulo, descrição, palavras-chave
- **Testes simultâneos:** 1 por app
- **Duração máxima:** 90 dias
- **Restrição do ícone:** Todas as variantes de ícone devem estar no binário publicado do app
- **Confiança:** A Apple recomenda um limiar de 90% (método bayesiano)
- **Não é possível modificar** um teste depois de iniciado

## Eventos no App

- **Máximo aprovados:** 15 no App Store Connect ao mesmo tempo
- **Máximo publicados:** 10 na App Store simultaneamente
- **Duração máxima:** 31 dias por evento
- **Promoção pré-evento:** Até 14 dias antes do início
- **Tipos de badge:** Challenge, Competition, Live Event, Major Update, New Season, Premiere, Special Event

**Imagem do card do evento:** 16:9, mín. 1920x1080, máx. 3840x2160
**Imagem de detalhes do evento:** 9:16, mín. 1080x1920, máx. 2160x3840

**Não adequados:** Tarefas diárias repetitivas, promoções de preço sem conteúdo novo, campanhas gerais de awareness.

## Notas e Avaliações

- **SKStoreReviewController:** No máximo 3 solicitações por período de 365 dias
- O sistema controla a frequência de exibição (pode mostrar menos de 3)
- Não use botões personalizados para solicitar avaliações
- Os desenvolvedores podem responder a todas as avaliações no App Store Connect
- A nota resumida é específica por território

## Gatilhos de Rejeição de Metadados (App Review Guidelines)

| Diretriz | Gatilho de rejeição                                                              |
| -------- | -------------------------------------------------------------------------------- |
| 2.3.1    | Funcionalidades ocultas, marketing enganoso, preços falsos                        |
| 2.3.2    | Não divulgar compras no app na descrição/screenshots                              |
| 2.3.3    | Screenshots que não mostram o app em uso (só splash/login)                        |
| 2.3.4    | Vídeos de preview com conteúdo que não é do app                                   |
| 2.3.5    | Categoria errada selecionada                                                      |
| 2.3.7    | Keyword stuffing: marcas registradas, nomes de concorrentes, preços, termos irrelevantes |
| 2.3.8    | Metadados inadequados para todos os públicos (devem ter classificação 4+)         |
| 2.3.10   | Nomes/imagens de outras plataformas (Android etc.) nos metadados                  |
| 2.3.12   | "Novidades" genérico para mudanças significativas                                 |
| 2.3.13   | Metadados imprecisos de eventos no app                                            |

Fontes: developer.apple.com/app-store/product-page/,
developer.apple.com/app-store/search/,
developer.apple.com/app-store/review/guidelines/
