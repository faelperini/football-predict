# ⚽ Checklist — Projeto de ML para Previsão de Jogos de Futebol

> **Como usar:** Marque cada item com `[x]` conforme for concluindo. Consulte o `log_football_ml.md` para registrar detalhes do que foi feito.

---

## 📌 Escopo Definido

| Campo | Decisão |
|---|---|
| **Liga** | Brasileirão Série A |
| **Dados de treino** | 2021 – 2024 (temporadas completas) |
| **Dados de teste inicial** | 2025 (rodada a rodada) |
| **Atualização contínua** | Retraining após cada rodada de 2026 com dados acumulados |
| **Variável alvo** | Resultado: Vitória mandante / Empate / Vitória visitante (3 classes) |
| **Nível de features** | Intermediário + escalações (titulares e banco), sem desfalques |
| **Input pré-jogo** | Escalação dos dois times inserida até 1h antes do jogo |
| **Entrega final** | Dashboard interativo com previsões e acertividade histórica por ano |

---

## 📦 Fase 1 — Planejamento e Ambiente

- [x] Definir o escopo do projeto (Brasileirão 2021–2024 treino, 2025+ teste)
- [x] Definir a variável alvo (Vitória / Empate / Derrota — 3 classes)
- [ ] Criar repositório Git para o projeto
- [ ] Criar ambiente virtual Python (`venv` ou `conda`)
- [ ] Criar arquivo `requirements.txt` com dependências iniciais
- [ ] Instalar bibliotecas base: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `streamlit`

---

## 🗄️ Fase 2 — Coleta de Dados

### Resultados e estatísticas dos jogos
- [ ] Avaliar fonte principal para resultados históricos do Brasileirão
  - [ ] Opção A: `soccerdata` (lib Python) — FBref como backend
  - [ ] Opção B: Understat (verificar cobertura do Brasileirão)
  - [ ] Opção C: Kaggle — buscar dataset do Brasileirão
  - [ ] Opção D: API-Football — verificar cobertura 2021+
- [ ] Coletar dados de resultados: temporadas 2021, 2022, 2023, 2024
- [ ] Verificar se xG, posse e finalizações estão disponíveis para todo o período
- [ ] Salvar dados brutos em `/data/raw/jogos/` (nunca modificar)
- [ ] Documentar fonte, data de coleta e formato

### Escalações
- [ ] Definir fonte para escalações históricas (titulares + banco) a partir de 2022
- [ ] Verificar disponibilidade via API-Football ou SofaScore
- [ ] Coletar escalações de 2022 a 2024 e salvar em `/data/raw/escalacoes/`
- [ ] Definir pipeline para inserção de escalação pré-jogo no dashboard

---

## 🔍 Fase 3 — Análise Exploratória (EDA)

- [ ] Verificar shape e tipos dos dados (`df.info()`, `df.describe()`)
- [ ] Verificar valores nulos e decidir estratégia de imputação
- [ ] Analisar distribuição da variável alvo (% V/E/D no Brasileirão)
- [ ] Visualizar distribuição de gols por time, temporada e mando
- [ ] Verificar inconsistências: jogos adiados, W.O., placares atípicos
- [ ] Verificar cobertura de escalações por temporada (% jogos com dados)
- [ ] Salvar notebook em `/notebooks/01_eda.ipynb`

---

## 🛠️ Fase 4 — Feature Engineering

### Features de forma e desempenho
- [ ] Criar feature: **forma recente** (pontos nos últimos 5 jogos de cada time)
- [ ] Criar feature: **média de gols marcados e sofridos** (janela móvel 5 jogos)
- [ ] Criar feature: **aproveitamento em casa / fora** na temporada corrente
- [ ] Criar feature: **diferença de posição na tabela** antes do jogo
- [ ] Criar feature: **dias de descanso** desde o último jogo
- [ ] Criar feature: **número de jogos na semana** (fadiga — copas + campeonato)
- [ ] Criar feature: **distância de viagem** estimada (mando fora de casa)

### Features de estatísticas avançadas
- [ ] Criar feature: **xG médio** marcado e sofrido (janela móvel, se disponível)
- [ ] Criar feature: **finalizações médias** a favor e contra
- [ ] Criar feature: **posse média** nos últimos jogos

### Features de escalação
- [ ] Representar escalação como **soma de valor de mercado** dos titulares (Transfermarkt)
- [ ] Criar feature: **% de titulares habituais** presentes na escalação
- [ ] Criar feature: **força relativa** da escalação mandante vs visitante
- [ ] Definir fallback para jogos sem escalação disponível (usar médias históricas)

### Validação das features
- [ ] Verificar correlação entre features e variável alvo
- [ ] Remover ou combinar features altamente correlacionadas entre si
- [ ] Salvar dataset processado em `/data/processed/`
- [ ] Salvar notebook em `/notebooks/02_feature_engineering.ipynb`

---

## ✂️ Fase 5 — Divisão dos Dados

- [ ] **Nunca usar `train_test_split` aleatório** — dados têm ordem temporal!
- [ ] Treino inicial: temporadas 2021–2024 completas
- [ ] Teste: 2025 rodada a rodada (walk-forward)
- [ ] Implementar pipeline de **retraining incremental** após cada rodada
- [ ] Verificar ausência de data leakage (nenhum dado futuro no treino)
- [ ] Verificar distribuição da variável alvo em treino e teste

---

## 🤖 Fase 6 — Modelagem

### Baseline
- [ ] Treinar modelo **Regressão Logística** como baseline
- [ ] Registrar métricas do baseline

### Modelo principal
- [ ] Treinar **XGBoost** ou **LightGBM**
- [ ] Fazer tuning de hiperparâmetros com `Optuna`
- [ ] Registrar melhores parâmetros encontrados

### Pipeline de previsão pré-jogo
- [ ] Criar função `predict_match(escalacao_casa, escalacao_visitante)` → probabilidades V/E/D
- [ ] Testar integração do pipeline com o dashboard

### Modelo alternativo (opcional)
- [ ] Implementar **Regressão de Poisson dupla** (Dixon-Coles) para comparação

---

## 📊 Fase 7 — Avaliação

- [ ] Calcular **acurácia** geral e por classe no conjunto de teste
- [ ] Calcular **log-loss** (métrica principal para probabilidades)
- [ ] Calcular **Brier Score**
- [ ] Plotar **matriz de confusão**
- [ ] Plotar **curva de calibração** das probabilidades
- [ ] Analisar importância das features
- [ ] Comparar todos os modelos em tabela resumo
- [ ] Calcular **acertividade por ano** (2022, 2023, 2024, 2025) para exibir no dashboard
- [ ] Salvar notebook em `/notebooks/03_modelagem_avaliacao.ipynb`

---

## 🖥️ Fase 8 — Dashboard (Streamlit)

- [ ] Criar tela **Previsão pré-jogo:** input das escalações, botão prever, exibe % V/E/D
- [ ] Criar tela **Histórico:** tabela com jogos previstos vs resultado real
- [ ] Criar tela **Acertividade por ano:** contador/gráfico com % de acertos por temporada
- [ ] Criar tela **Importância de features:** quais variáveis mais influenciam o modelo
- [ ] Testar fluxo completo: inserir escalação → gerar previsão → salvar resultado
- [ ] Fazer deploy local e validar usabilidade

---

## 📝 Fase 9 — Documentação e Entrega

- [ ] Escrever `README.md` com instruções de instalação e uso
- [ ] Organizar estrutura de pastas do repositório
- [ ] Listar limitações do projeto e melhorias futuras
- [ ] Fazer commit final no Git

---

## 🗂️ Estrutura de Pastas Sugerida

```
brasileirao_ml/
├── data/
│   ├── raw/
│   │   ├── jogos/          # Resultados e stats por temporada
│   │   └── escalacoes/     # Escalações históricas
│   └── processed/          # Features prontas para treino
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_modelagem_avaliacao.ipynb
├── src/
│   ├── features.py         # Funções de feature engineering
│   ├── models.py           # Treinamento e avaliação
│   └── predict.py          # Pipeline de previsão pré-jogo
├── app/
│   └── dashboard.py        # App Streamlit
├── requirements.txt
├── README.md
├── checklist_football_ml.md
└── log_football_ml.md
```

---

*Última atualização: 31/03/2026 | Projeto: Previsão de Resultados — Brasileirão Série A*
