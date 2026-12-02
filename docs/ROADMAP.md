# Roadmap Futuro — CineRAG Analytics (Evolução para Dados & Analytics)

Ideias registradas em **02/12/2026** para evoluir o CineRAG Analytics de um app de favoritos + chat para um projeto real de **Engenharia de Dados, Analytics e NLP aplicado** — conectando a base atual (TMDB + SentimentAI + PostgreSQL + Gemini) com análises reais de mercado/público.

---

## Direção: Transformar o "Analytics" em Análise Real de Dados

### Fase 1 — Pipeline de Coleta & Base Analítica (ETL)
- [ ] **Ingestão em lote via TMDB API:** script/job agendado (ou CLI) para coletar metadados (gênero, orçamento, bilheteria, nota média, quantidade de votos, ano) e reviews completas de centenas/milhares de filmes.
- [ ] **Modelagem analítica no PostgreSQL (Neon):** separar camada operacional (usuários/favoritos/chat) de tabelas analíticas (ex.: `fact_movie_reviews`, `dim_movies`, `agg_sentiment_metrics`) com particionamento/índices para consultas rápidas.
- [ ] **Inferência em lote (`SentimentAI`):** processar todas as reviews coletadas armazenando `sentiment_label`, `confidence_score` e timestamp da análise.

### Fase 2 — Métricas Reais de Mercado & NLP
- [ ] **Índice de Divergência (Nota Oficial vs. Sentimento Real):** medir a diferença entre a nota numérica do TMDB (`vote_average`) e o sentimento real expresso no texto das reviews.
  - Detectar possíveis casos de **review bombing** (muitas reviews negativas extremas destoando do histórico).
  - Detectar **joias escondidas / cult** (reviews muito positivas mesmo com nota média moderada).
  - Calcular **índice de polarização** ("filmes ame ou odeie" — alta variância entre positivo e negativo).
- [ ] **Análise por Gênero, Época e Orçamento:** cruzar sentimento real do público com ROI (`revenue / budget`), gênero e ano de lançamento.
- [ ] **Extração de Tópicos (Prós & Contras sem Spoiler):** usar o Gemini em lote para estruturar os principais motivos de elogio e crítica por filme em JSON no banco.

### Fase 3 — Dashboard Público & Acesso Sem Atrito
- [ ] **Endpoints analíticos públicos (`/analytics/...`):** expor rankings, séries temporais e comparativos sem exigir login na entrada.
- [ ] **Dashboard interativo:** página pública no frontend (ou painel dedicado) com gráficos de dispersão (Nota TMDB × Sentimento Real), filmes mais polarizados e busca instantânea "Vale a pena assistir? (Sem Spoiler)".
- [ ] **Higiene de repositório:** remover `__pycache__/*.pyc` já versionados e garantir cobertura no `.gitignore`.
