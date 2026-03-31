# 📋 Log de Progresso — Projeto ML Futebol

> **Como usar:** A cada sessão de trabalho, adicione uma entrada com a data, o que foi feito, decisões tomadas e próximos passos. Cole aqui qualquer resultado relevante (métricas, erros resolvidos, links).

---

## 📌 Informações do Projeto

| Campo | Valor |
|---|---|
| **Objetivo** | Prever resultados de jogos do Brasileirão com ML |
| **Liga** | Brasileirão Série A |
| **Treino** | Temporadas 2021 – 2024 |
| **Teste** | 2025 (walk-forward) + retraining contínuo em 2026 |
| **Variável alvo** | Vitória mandante / Empate / Vitória visitante (3 classes) |
| **Input pré-jogo** | Escalação dos dois times inserida até 1h antes do jogo |
| **Entrega** | Dashboard Streamlit com previsões e acertividade por ano |
| **Iniciado em** | 31/03/2026 |
| **Status atual** | 🟡 Fase 1 — em andamento |

---

## 🗓️ Sessão 1 — 31/03/2026

**O que foi feito:**
- Conversa inicial sobre estratégia geral do projeto
- Definido roadmap em 9 fases: planejamento → dados → EDA → features → split → modelos → avaliação → dashboard → entrega
- Criado checklist e log iniciais

**Decisões tomadas:**
- Walk-forward validation (nunca split aleatório)
- Log-loss como métrica principal
- Testar Regressão Logística (baseline) + XGBoost/LightGBM

**Próximos passos definidos:**
- Fechar escopo detalhado do projeto

---

## 🗓️ Sessão 2 — 31/03/2026

**O que foi feito:**
- Fechamento completo do escopo do projeto
- Definidas todas as decisões de design do sistema

**Decisões tomadas:**

| Decisão | Detalhe | Justificativa |
|---|---|---|
| Liga | Brasileirão Série A | Familiaridade, dados acessíveis |
| Período de treino | 2021–2024 | 4 temporadas completas = base sólida |
| Estratégia de teste | Walk-forward rodada a rodada em 2025 | Simula uso real; sem data leakage |
| Atualização | Retraining após cada rodada de 2026 | Modelo sempre atualizado com dados recentes |
| Variável alvo | V / E / D (3 classes) | Mais tratável que placar; útil na prática |
| Escalações | Titulares + banco (sem desfalques) | Desfalques históricos indisponíveis de forma estruturada |
| Input pré-jogo | Escalação inserida até 1h antes do jogo | Reflete informação real disponível no momento |
| Features | Forma recente, xG, posse, finalizações, distância de viagem, fadiga, valor de mercado da escalação | Equilíbrio entre disponibilidade e poder preditivo |
| Dashboard | Streamlit — telas: previsão, histórico, acertividade por ano, importância de features | Interativo e fácil de manter |

**Sobre escalações (decisão importante):**
- A partir de 2022, escalações históricas são coletáveis via API-Football ou SofaScore
- Para 2021, provavelmente sem escalação — usar fallback de médias históricas do time
- Estratégia de representação: soma do valor de mercado dos titulares (Transfermarkt) como proxy de força

**Próximos passos:**
- [ ] Criar repositório Git para o projeto
- [ ] Criar ambiente virtual Python
- [ ] Criar `requirements.txt` inicial
- [ ] Instalar bibliotecas base: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `streamlit`
- [ ] Pesquisar disponibilidade real de dados do Brasileirão nas fontes candidatas

---

## 🗓️ Sessão 3 — DD/MM/AAAA

**O que foi feito:**
-

**Decisões tomadas:**
-

**Problemas encontrados e como resolveu:**
-

**Métricas / resultados parciais:**
-

**Próximos passos:**
- [ ]

---

## 📊 Tabela de Modelos Treinados

| Modelo | Acurácia | Log-loss | Brier Score | Observações |
|---|---|---|---|---|
| Baseline (classe mais frequente) | — | — | — | — |
| Regressão Logística | — | — | — | — |
| XGBoost | — | — | — | — |
| LightGBM | — | — | — | — |
| Poisson (Dixon-Coles) | — | — | — | — |

---

## 📈 Acertividade por Ano (atualizar conforme treinar)

| Temporada | Jogos previstos | Acertos | % Acertividade |
|---|---|---|---|
| 2022 | — | — | — |
| 2023 | — | — | — |
| 2024 | — | — | — |
| 2025 | — | — | — |
| 2026 | — | — | — |

---

## 🧠 Decisões de Design Importantes

| Data | Decisão | Justificativa |
|---|---|---|
| 31/03/2026 | Walk-forward validation | Dados temporais — split aleatório causaria data leakage |
| 31/03/2026 | Log-loss como métrica principal | Avalia qualidade das probabilidades, não só a classe prevista |
| 31/03/2026 | Escalações sem desfalques | Dados históricos de desfalques indisponíveis de forma estruturada |
| 31/03/2026 | Input de escalação até 1h antes do jogo | Simula uso real; escalação confirmada sai ~1h antes |
| 31/03/2026 | Dashboard Streamlit | Fácil de desenvolver, deploy local simples, interativo |

---

## 🔗 Fontes de Dados Candidatas

| Fonte | Tipo de dado | Cobertura Brasileirão | Gratuito? | Link |
|---|---|---|---|---|
| API-Football | Resultados, escalações, stats | 2021+ | Parcial (500 req/dia) | https://www.api-football.com |
| FBref / soccerdata | Stats avançadas, xG | 2021+ | Sim | https://fbref.com |
| Understat | xG por jogo | Verificar | Sim | https://understat.com |
| Kaggle | Datasets históricos | Variável | Sim | https://www.kaggle.com |
| Transfermarkt | Valor de mercado dos jogadores | Histórico | Scraping | https://www.transfermarkt.com.br |

---

## ⚠️ Riscos e Pontos de Atenção

| Risco | Impacto | Mitigação |
|---|---|---|
| Escalações de 2021 indisponíveis | Features de escalação ausentes no treino inicial | Usar fallback: médias históricas do time |
| xG pode não cobrir todos os jogos | Features avançadas com lacunas | Treinar versão sem xG e comparar |
| Desbalanceamento de classes (empates ~25%) | Modelo pode ignorar empates | Usar `class_weight='balanced'` ou SMOTE |
| Data leakage ao criar features | Modelo inflado no teste | Sempre calcular features só com dados até a data do jogo |

---

*Última atualização: 31/03/2026*
