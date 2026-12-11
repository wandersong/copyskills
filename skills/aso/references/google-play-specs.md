# Google Play Store: Especificações e Diretrizes Oficiais

Todos os dados vêm de support.google.com e developer.android.com, posição de março de 2026.

## Limites de Caracteres

| Campo               | Limite              | Indexado?                  | Observações                                      |
| ------------------- | ------------------- | -------------------------- | ------------------------------------------------ |
| Título do app       | 30 caracteres       | Sim (sinal mais forte)     | Reduzido de 50 em setembro de 2021               |
| Descrição curta     | 80 caracteres       | Sim                        | Visível sem expandir                             |
| Descrição completa  | 4.000 caracteres    | **Sim (fortemente)**       | O NLP do Google indexa o texto inteiro           |
| Nome do desenvolvedor | 64 caracteres     | Parcialmente               | Mesmas restrições de emoji/maiúsculas do título  |

## Proibido nos Metadados (aplicado desde setembro de 2021)

**Título, ícone, nome do desenvolvedor:**

- Emojis, emoticons, caracteres especiais repetidos
- TUDO EM MAIÚSCULAS (exceto marca registrada)
- Alegações de desempenho: "top", "best", "#1", "free", "no ads"
- Desempenho enganoso na loja ou endosso enganoso
- Chamadas para ação: "update now", "download now"

**Descrição curta:**

- As mesmas alegações de desempenho do título
- Chamadas para ação
- Depoimentos sem atribuição

**Screenshots, feature graphic, vídeo:**

- Slogans sensíveis ao tempo
- Chamadas para ação ("Download now", "Play now")
- Devem mostrar de forma autêntica a funcionalidade do app

## Especificações de Screenshots

| Dispositivo | Mín.  | Máx.  | Proporção     | Resolução mín.        | Maior lado máx. |
| ----------- | ----- | ----- | ------------- | --------------------- | --------------- |
| Celular     | **2** | **8** | 9:16 ou 16:9  | 320px em qualquer lado| 3.840px         |
| Tablet 7"   | 4     | 8     | 9:16 ou 16:9  | 1.080px no lado curto | 7.680px         |
| Tablet 10"  | 4     | 8     | 9:16 ou 16:9  | 1.080px no lado curto | 7.680px         |
| Chromebook  | 4     | 8     | 9:16 ou 16:9  | 1.080px no lado curto | 7.680px         |
| Wear OS     | 1     | 8     | **1:1**       | 384x384               | 3.840px         |
| Android TV  | 1     | 8     | **16:9**      | 1.920x1.080           | 3.840px         |

- **Tamanho recomendado para celular:** 1080x1920 (retrato)
- **Formato:** JPEG ou PNG de 24 bits (sem alfa)
- **Tamanho máximo do arquivo:** 8 MB cada

**Observação:** O máximo do Google Play é de 8 screenshots por dispositivo, e não 10 como na Apple.

## Feature Graphic

- **Dimensões:** 1024 x 500 px (exatas, obrigatório)
- **Formato:** JPEG ou PNG de 24 bits (sem alfa)
- Exibido no topo da página e nos posicionamentos em destaque

## Ícone do App

- **Dimensões:** 512 x 512 px
- **Formato:** PNG de 32 bits (com alfa)
- **Tamanho máximo do arquivo:** 1.024 KB
- **Forma:** Quadrado completo (o Google aplica automaticamente 30% de raio de canto)
- **Proibido:** Alegações de ranking, contagem de downloads, texto de promoção, emoji

## Vídeo de Preview

- **Formato:** URL do YouTube (público ou não listado)
- **Duração:** Recomendados de 30 segundos a 2 minutos
- Sem anúncios, sem monetização, deve ser incorporável, sem restrição de idade
- **Reprodução:** Pode reproduzir automaticamente em linha, sem som, por até 30 segundos, dependendo do dispositivo, das configurações do usuário, da rede e do posicionamento. Um botão de reprodução aparece quando a reprodução automática não está disponível.
- **Criativo:** Demonstre o uso real do app e o principal benefício logo no início, com visuais compreensíveis sem áudio. Não presuma que todo visitante vê a reprodução automática ou assiste ao vídeo inteiro.
- **Mensuração:** As taxas de toque para reproduzir excluem a exposição pela reprodução automática; use os experimentos da página e os seus próprios dados de conversão antes de decidir se um vídeo vale a pena.

Fonte: [diretrizes de ativos de preview do Google Play](https://support.google.com/googleplay/android-developer/answer/9866151).

## Store Listing Experiments (Teste A/B)

- **Variantes:** Até 3 por experimento (mais o controle)
- **Testável:** Ícone, feature graphic, screenshots, vídeo, descrição curta, descrição completa
- **Simultâneos:** Não é possível rodar mais de 1 experimento de gráficos padrão ao mesmo tempo
- **Público:** Apenas usuários logados no Google Play
- **Métricas:** Instaladores de primeira vez + instaladores de primeira vez retidos (retenção de 1 dia)
- **Duração:** Rode por pelo menos 7 dias (variação entre dias úteis e fim de semana)
- **Localizado:** Teste em até 5 idiomas simultaneamente

## Custom Store Listings

- **Máximo:** 50 por app (100 para parceiros do Play)
- **Personalizável:** Título, descrição curta/completa, ícone, screenshots, feature graphic, vídeo
- **Segmentação:** País/região, pré-registro, estado de instalação, campanhas do Google Ads, usuários inativos/que abandonaram (28+ dias)
- **Novidade de 2025:** A IA Gemini gera automaticamente textos para as CSLs no Play Console

## Conteúdo Promocional (LiveOps)

| Tipo                | Descrição                               | Duração                    |
| ------------------- | --------------------------------------- | -------------------------- |
| Ofertas             | Descontos, itens grátis, pacotes        | Até 28 dias                |
| Eventos             | Eventos no app com tempo limitado       | Devem ter limite de tempo  |
| Grande atualização  | Funcionalidades novas significativas    | No máximo 1 semana         |
| Crossover (jogos)   | Colaboração entre jogos/IPs             | Varia                      |

- Envie **4+ dias** antes do início (revisão padrão)
- Envie **14+ dias** antes para pedidos de destaque
- **Impacto:** "Over twice as many explore acquisitions during featuring" (oficial do Google)

## Android Vitals: Limiares de Ranking

Apps que excedem estes limiares têm **visibilidade reduzida** na busca e nas recomendações.

| Métrica                              | Limiar geral | Limiar por dispositivo |
| ------------------------------------ | ------------ | ---------------------- |
| Taxa de crash percebida pelo usuário | **1,09%**    | 8%                     |
| Taxa de ANR percebida pelo usuário   | **0,47%**    | 8%                     |
| Partial wake locks excessivos        | 5%           | N/A                    |

**Consequências:** Visibilidade reduzida na busca, rótulos de alerta na página, avisos de qualidade aos usuários antes da instalação.
**Recuperação:** O Google confere diariamente usando uma média móvel de 28 dias.

## Ranking de Busca: Fatores Oficiais

O Google confirma que estes fatores afetam o ranking:

1. **Relevância dos metadados**: o título tem o maior peso. O NLP varre título + descrição curta + descrição completa.
2. **Qualidade do app**: Android Vitals (taxas de crash/ANR)
3. **Notas e avaliações**: nota em estrelas + texto das avaliações. 85% dos apps em destaque têm 4,0+
4. **Volume e velocidade de instalações**: total de instalações + frequência diária/semanal
5. **Engajamento e retenção**: frequência de sessões, duração, taxas de retenção
6. **Frequência de atualização**: atualizações regulares sinalizam manutenção ativa
7. **Localização**: adaptação regional de palavras-chave/visuais. 59% dos apps dos EUA localizam os títulos.

Fontes: support.google.com/googleplay/android-developer/answer/4448378,
support.google.com/googleplay/android-developer/answer/9898842,
developer.android.com/topic/performance/vitals
