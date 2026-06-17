# Especificação de Requisitos: Motor de Busca Híbrida com Embeddings

> Documento de requisitos técnicos portável, derivado da análise do motor de busca do qmd.
> Objetivo: servir como base adaptável para implementar busca lexical + vetorial + reranking
> em **qualquer projeto**, independentemente de linguagem ou stack de persistência.

## 1. Objetivo

Implementar um motor de busca que combine:
- Busca lexical (full-text, BM25 ou equivalente)
- Busca semântica (similaridade vetorial via embeddings)
- Fusão de resultados de múltiplas estratégias de recuperação
- Expansão de query e reranking opcionais via LLM, para melhorar precisão sem exigir
  reescrita manual de queries pelo usuário

O documento separa **o que é essencial** (RF/RNF) do **como o qmd implementou** (referência),
para permitir adaptação a outras stacks (Postgres+pgvector, Elasticsearch, OpenSearch,
Pinecone, Qdrant, etc.) sem ficar amarrado a SQLite/sqlite-vec.

## 2. Escopo

**Dentro do escopo:**
- Indexação de documentos (texto/código) com chunking
- Geração e armazenamento de embeddings
- Busca lexical, busca vetorial, busca híbrida
- Fusão de ranking (RRF)
- Expansão de query (opcional, requer LLM)
- Reranking de candidatos (opcional, requer LLM)

**Fora do escopo:**
- UI/frontend de busca
- Autenticação/autorização
- Crawling/ingestão de fontes externas (assume-se que os documentos já estão disponíveis)

## 3. Arquitetura de referência (pipeline)

```
Query do usuário
   │
   ├─[1]─> Busca lexical rápida (probe) ──> sinal forte? ──sim──> pula expansão
   │                                            │
   │                                           não
   │                                            ▼
   ├─[2]─> Expansão de query (LLM, opcional, com cache)
   │         gera variantes: lexical | semântica | "hypothetical document" (HyDE)
   │
   ├─[3]─> Busca paralela
   │         ├─ Lexical (BM25) para cada variante lexical
   │         └─ Vetorial (cosine/dot) para cada variante semântica/HyDE
   │
   ├─[4]─> Fusão de ranks (Reciprocal Rank Fusion)
   │         peso maior para a query original vs. variantes expandidas
   │
   ├─[5]─> Chunking + seleção do melhor trecho por documento
   │
   ├─[6]─> Reranking (LLM, opcional) dos top-N candidatos
   │
   ├─[7]─> Combinação de score (rank-fusion x reranker), com peso dependente da posição
   │
   └─[8]─> Deduplicação, filtro por score mínimo, corte no limite solicitado
```

Cada estágio pode ser desabilitado independentemente — um MVP só precisa dos estágios 1, 3 (lexical) e 8.

## 4. Requisitos Funcionais

### RF-1 — Indexação e chunking
- O sistema deve dividir documentos longos em chunks de tamanho configurável (referência: ~900 tokens, overlap de 15%).
- A quebra de chunk deve preferir limites estruturais (headings, blocos de código, parágrafos) a cortes arbitrários por caractere.
- Para código-fonte, deve haver suporte opcional a chunking por AST (limites de função/classe), com fallback para chunking genérico se o parser falhar.
- Cada chunk deve manter referência ao documento de origem e à posição (sequência) dentro dele.

### RF-2 — Busca lexical
- Deve indexar texto para busca full-text com ranking por relevância (BM25 ou equivalente).
- Deve suportar filtragem por escopo (ex: coleção, namespace, tenant).
- Deve ser independente de LLM (funcionar sem nenhum modelo de IA).

### RF-3 — Geração e armazenamento de embeddings
- Deve gerar embeddings vetoriais por chunk usando um modelo configurável.
- Deve armazenar metadados junto ao vetor: modelo usado, fingerprint (hash do modelo + parâmetros de chunking), timestamp de geração.
- Deve detectar vetores obsoletos quando o modelo ou os parâmetros de chunking mudam (via fingerprint) e permitir reembedding seletivo.
- Processamento deve ser em lote (batch) e crash-safe: o registro de metadados deve preceder a escrita do vetor, permitindo recuperação caso o processo seja interrompido.

### RF-4 — Busca vetorial
- Deve buscar os k vetores mais similares a um vetor de query, usando métrica configurável (cosine recomendado).
- Deve suportar filtragem por escopo sem degradar performance (evitar JOINs custosos quando o backend vetorial não otimiza para isso).

### RF-5 — Expansão de query (opcional)
- Deve gerar variantes da query original, tipadas (ex: lexical, semântica, "documento hipotético"/HyDE).
- Deve haver fallback estático determinístico se o LLM de expansão falhar ou não estiver disponível.
- Resultados de expansão devem ser cacheáveis por (query, modelo, contexto/intenção).
- Deve haver heurística de "sinal forte" para pular a expansão quando a busca lexical simples já retorna um resultado claramente destacado (economiza custo de inferência).

### RF-6 — Fusão de ranking (RRF)
- Deve combinar múltiplas listas rankeadas (lexical, vetorial, variantes expandidas) em uma lista única.
- Fórmula de referência: `score += peso_lista / (k + rank + 1)`, com `k` configurável (padrão 60).
- A lista da query original deve ter peso maior que as listas de variantes expandidas (referência: 2.0 vs 1.0), para evitar que a expansão "afogue" a intenção original.
- Deve ser possível rastrear a contribuição de cada lista ao score final de um resultado (importante para debug/tuning).

### RF-7 — Reranking (opcional)
- Deve permitir reordenar os top-N candidatos pós-fusão usando um modelo de reranking (cross-encoder ou LLM).
- Deve truncar documentos longos para caber no orçamento de contexto do modelo, reservando espaço para template/overhead.
- Deve deduplicar textos idênticos antes de pontuar (eficiência).
- Resultados de reranking devem ser cacheáveis por (query, modelo, texto do chunk).

### RF-8 — Combinação final de score
- O score final deve combinar o score de fusão (RRF) com o score do reranker.
- O peso de cada um deve poder variar pela posição no ranking (ex: confiar mais em RRF nas primeiras posições, mais no reranker nas posições incertas).

### RF-9 — Saída
- Deve deduplicar por documento (não retornar múltiplos chunks do mesmo doc, a menos que solicitado).
- Deve suportar filtro por score mínimo e limite de resultados.
- Deve suportar múltiplos formatos de saída (json, csv, texto, etc.) conforme necessidade do consumidor.

## 5. Requisitos Não Funcionais

| ID | Requisito |
|----|-----------|
| RNF-1 | Cada estágio do pipeline (expansão, reranking) deve ser opcional e desativável sem quebrar os demais. |
| RNF-2 | O sistema deve funcionar 100% sem LLM (modo lexical/vetorial puro), com LLM apenas como enriquecimento. |
| RNF-3 | Modelos (embedding, reranking, expansão) devem ser substituíveis via configuração/env, sem alterar código. |
| RNF-4 | Cache de chamadas a LLM (expansão e reranking) é obrigatório para viabilizar uso repetido sem custo de latência/inferência redundante. |
| RNF-5 | Buscas lexicais devem responder em baixa latência (idealmente single-digit ms a poucas centenas de ms) mesmo em coleções grandes — validar uso de índices. |
| RNF-6 | A escrita de vetores deve ser idempotente e recuperável em caso de falha no meio do processo. |
| RNF-7 | O design deve permitir múltiplos escopos/tenants/coleções isolados logicamente sem exigir bancos separados. |

## 6. Modelo de dados (genérico, adaptável a SQL ou NoSQL)

| Entidade | Campos essenciais | Notas |
|----------|--------------------|-------|
| `documents` | id, scope/collection, path/uri, title, content_hash, active | Hash de conteúdo permite content-addressing e dedup |
| `content` | hash (PK), body, created_at | Separar conteúdo de metadados permite reuso entre documentos idênticos |
| `chunks` (ou `content_vectors`) | content_hash, seq, position, model, fingerprint, total_chunks, embedded_at | Metadados do chunk, sem o vetor em si |
| `vectors` | chunk_id (ou hash+seq), embedding (array float), metric | Pode ser tabela própria, extensão vetorial (sqlite-vec, pgvector) ou serviço externo (Pinecone/Qdrant) |
| `llm_cache` | cache_key (hash de query+modelo+contexto), result, created_at | Usado tanto para expansão quanto reranking |
| `scopes`/`collections` | name, path/pattern, config | Define limites de busca e ingestão |

Índices mínimos recomendados: `(scope, active)`, `(content_hash)`, `(path, active)`.

## 7. Parâmetros configuráveis (defaults de referência)

```yaml
chunking:
  size_tokens: 900
  overlap_ratio: 0.15        # 15%
  strategy: regex            # ou "ast" para código
rrf:
  k: 60
  weight_original_query: 2.0
  weight_expanded_query: 1.0
  top_rank_bonus:
    rank_0: 0.05
    rank_1_2: 0.02
strong_signal_skip_expansion:
  min_score: 0.85
  min_gap: 0.15
rerank:
  candidate_limit: 40
  context_overhead_tokens: 512
  score_blend_by_rank:
    rank_1_3: { rrf_weight: 0.75 }
    rank_4_10: { rrf_weight: 0.60 }
    rank_11_plus: { rrf_weight: 0.40 }
models:
  embedding: <configurável via env>
  reranker: <configurável via env>
  query_expansion: <configurável via env>
```

## 8. Pontos de extensão / adaptação por tipo de projeto

| Cenário do novo projeto | Adaptação recomendada |
|---|---|
| Já usa Postgres | Trocar SQLite FTS5 por `tsvector`/`pg_trgm`; trocar sqlite-vec por `pgvector` |
| Stack Node/TypeScript sem SQLite | Usar Elasticsearch/OpenSearch para lexical + Qdrant/Pinecone/Weaviate para vetorial |
| Sem acesso a LLM local | Usar API externa (OpenAI, Anthropic, etc.) para expansão/reranking, mantendo os fallbacks estáticos do RF-5 |
| Volume muito grande (>10M docs) | Avaliar sharding por scope/collection; mover RRF e fusão para camada de aplicação stateless |
| Latência crítica (<50ms) | Desabilitar expansão e reranking por padrão; usá-los só como fallback quando score lexical for baixo |
| Multilíngue / não-latino | Trocar tokenizer (ex: Porter stemmer é específico de inglês); validar normalização Unicode antes de indexar |

## 9. Plano de implementação em fases

**Fase 1 — MVP (lexical apenas)**
- Schema de documentos + chunking básico (por tamanho fixo ou parágrafo)
- Índice full-text (FTS5/tsvector/Elasticsearch)
- Busca com ranking BM25, filtro por scope, paginação

**Fase 2 — Busca vetorial**
- Pipeline de geração de embeddings em batch
- Armazenamento de vetores com fingerprint de modelo
- Busca vetorial isolada (`vsearch` equivalente)

**Fase 3 — Fusão híbrida**
- Implementar RRF combinando lexical + vetorial
- Testes de qualidade de ranking (ground truth manual ou eval set)

**Fase 4 — Enriquecimento por LLM**
- Expansão de query com cache e fallback estático
- Reranking dos top-N com truncamento e dedup
- Heurística de "sinal forte" para pular estágios caros

**Fase 5 — Observabilidade e tuning**
- Rastreamento de contribuição de cada lista ao score final (debug de RRF)
- Métricas de latência por estágio
- Parametrização externa de todos os pesos/thresholds (config, não hardcoded)

## 10. Critérios de aceite

- [ ] Busca lexical funciona sem qualquer dependência de LLM
- [ ] Busca vetorial retorna resultados consistentes com a métrica de similaridade escolhida
- [ ] RRF combina corretamente múltiplas listas, com peso maior para a query original
- [ ] Expansão e reranking são desativáveis via configuração sem erro
- [ ] Reembedding seletivo funciona quando o modelo ou chunking mudam (fingerprint)
- [ ] Existe suite de avaliação (eval set) comparando resultados com/sem cada estágio
- [ ] Cache de chamadas LLM reduz latência em queries repetidas (medir hit rate)
- [ ] Sistema deduplica corretamente por documento na saída final

## 11. Riscos conhecidos (lições do projeto de referência)

- RRF com peso fixo entre query original e expansões pode "afogar" a intenção do usuário se mal calibrado — testar com eval set antes de fixar pesos em produção.
- Reranking com truncamento agressivo perde contexto em documentos longos sem estrutura clara (headings) — considerar pré-seleção de chunk mais relevante por documento antes do reranking, não o documento inteiro.
- Backends vetoriais com extensões (sqlite-vec, pgvector) podem ter restrições de uso com JOINs — validar plano de execução e preferir busca em duas etapas se necessário.
- Tokenizers de stemming (Porter, Snowball) são específicos de idioma — não assumir que funcionam bem para conteúdo multilíngue sem validação.
