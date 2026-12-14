---
tipo: indice
tags: []
fontes:
  - https://arxiv.org/abs/2607.04581
  - https://arxiv.org/abs/2607.04071
criado: 2026-12-14
atualizado: 2026-12-14
---
# RAG com embeddings: quando e como

Guia para quando o vault sair da busca textual e passar para busca vetorial.

## Quando migrar

Embeddings não são o ponto de partida. Até umas 200 ou 300 notas bem nomeadas, a busca textual + `_meta/mapa.md` + os `_index.md` das regiões resolvem, sem nenhuma infra.

Sinais de que chegou a hora:
- Buscas por conceito falham. Ex.: "como trato falha em chamada externa?" não encontra `retry-with-backoff`, porque a nota não usa essas palavras.
- A IA precisa abrir muitas notas irrelevantes até achar a certa.
- Você começa a criar aliases e tags só para a busca funcionar.

---

## 1. Modelo multilíngue, escolhido por benchmark em português

**Recomendação:** use um modelo de embedding multilíngue e escolha pela performance de *retrieval* em português nativo, não pelo ranking geral.

**Por quê:**
- Um embedding transforma o *significado* do texto em vetor. Modelos treinados quase só em inglês viram pouco português no treino e quebram as palavras em pedaços sem sentido, então representam o PT-BR pior.
- Este vault mistura idiomas: texto em PT-BR com termos técnicos em inglês (`idempotency-key`, `outbox`). Um modelo multilíngue coloca "idempotência" e "idempotency" perto um do outro no mesmo espaço vetorial. Assim, uma pergunta em português encontra uma nota com o termo em inglês, e vice-versa.
- O ranking multilíngue geral não basta. O benchmark MTEB-BR (tarefas nativas em português do Brasil, sem tradução) mostrou que a posição no leaderboard multilíngue prevê a posição em português só de forma moderada: teve modelo que ficou em 3º lá e em 49º no ranking em PT-BR.

**Como escolher:** consulte o leaderboard público do MTEB-BR, olhe só as tarefas de retrieval, pré-selecione 2 ou 3 modelos e decida com a avaliação da seção "Como avaliar".

## 2. Rodar o modelo localmente

**Recomendação:** prefira um modelo aberto, rodando na sua máquina ou no seu servidor.

**Por quê:**
- O vault vai ter decisões e contexto de projetos reais. Rodando local, esse conteúdo não sai da sua máquina para gerar vetores.
- Reindexar não custa nada, e você vai reindexar várias vezes enquanto ajusta o setup.
- Não precisa abrir mão de qualidade: o MTEB-BR mostrou um modelo aberto e auto-hospedável entre os melhores em português.

**Trade-off:** você cuida de hardware e latência. Para um vault pessoal, o volume é pequeno e isso pesa pouco.

## 3. Busca híbrida (texto + vetor)

**Recomendação:** combine busca full-text com busca vetorial e una os rankings (ex.: Reciprocal Rank Fusion).

**Por quê:**
- Embeddings são bons em conceito e ruins em correspondência exata: nome de lib, código de erro (`ECONNRESET`), nome de tabela, nome de variável.
- A busca textual acerta o exato e a vetorial acerta o conceito. Juntas, cobrem os dois tipos de pergunta.
- Ex.: em um stack com PostgreSQL, isso cabe num banco só: `pgvector` para os vetores e o full-text search nativo com a configuração `portuguese` (stemming em PT).

## 4. Um chunk por nota (ou por seção)

**Recomendação:** cada nota é um chunk. Se uma nota ficar grande, corte pelos títulos `##` e prefixe cada pedaço com o título da nota + o título da seção.

**Por quê:** as notas já são atômicas (uma ideia por nota). Cortar por tamanho fixo de tokens quebra a ideia no meio e separa a "Regra" do "Por quê", que é justamente a parte mais valiosa.

## 5. Frontmatter vira filtro, não texto do vetor

**Recomendação:** não inclua o frontmatter no texto que vira embedding. Guarde os campos como metadados e filtre **antes** da busca vetorial.

**Por quê:**
- `tipo: decisao` e `status: ativo` dentro do vetor só poluem o significado.
- Como filtro, eles permitem buscas como "só convenções ativas de backend com stack postgres".
- Por padrão, exclua: `status: obsoleto`, `00-inbox/` (capturas ainda não revisadas), `90-arquivo/` e `_meta/templates/`.

## 6. Reindexação incremental e versão do modelo

**Recomendação:** guarde um hash do conteúdo de cada arquivo e reindexe só o que mudou. Guarde também o nome e a versão do modelo junto do índice.

**Por quê:** vetores de modelos diferentes não são comparáveis. Se trocar de modelo, você precisa reindexar tudo, e o registro da versão evita misturar vetores de modelos diferentes sem perceber.

---

## Como avaliar (antes de escolher e a cada mudança)

1. Escreva de 15 a 20 perguntas reais, do jeito que você e a IA perguntariam (ex.: "onde decidi usar outbox?", "como eu trato erro de domínio?"), e anote qual nota deveria aparecer em cada uma.
2. Meça se a nota certa aparece entre os 3 primeiros resultados (recall@3).
3. Rode de novo sempre que trocar o modelo, o chunking ou o peso da busca híbrida.

**Por quê:** benchmark público mede os dados dos outros. O seu vault tem o seu vocabulário e o seu jargão, e só as suas perguntas dizem se a busca funciona para você.

## Fontes
- MTEB-BR: benchmark nativo de embeddings para português do Brasil, com leaderboard público. https://arxiv.org/abs/2607.04581
- MTEB-PT: mostra que a performance em português varia muito por tipo de tarefa e que nenhum modelo domina todas. https://arxiv.org/abs/2607.04071
