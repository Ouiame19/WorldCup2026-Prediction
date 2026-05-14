# 🏆 World Cup 2026 — Winner & Semi-Finalists Prediction

> **Auteure :** Ouiame Tayibi | **Apogée :** 2333452 | **Filière :** ISI — Semestre 6

---

## 📌 Description

Ce projet utilise des techniques de **Machine Learning supervisé et non-supervisé** pour prédire le **vainqueur** et les **4 demi-finalistes** de la Coupe du Monde FIFA 2026. La prédiction finale repose sur une simulation **Monte Carlo de 10 000 tournois** alimentée par des modèles de classification entraînés sur les données historiques des Coupes du Monde 2002–2022.

---

## 🎯 Objectifs

- Explorer et analyser les données historiques des équipes nationales (2002–2022)
- Regrouper les équipes par profil de force via K-Means
- Entraîner et comparer 6 modèles de classification multi-cibles
- Simuler le tournoi 2026 (48 équipes, 12 groupes) par Monte Carlo
- Produire une prédiction probabiliste du vainqueur et du Top 4

---

## 📁 Structure du projet

```
WorldCup2026_Prediction/
├── Ouiame-Tayibi-WorldCup2026_Prediction.ipynb   # Notebook principal
├── train.csv                                      # Données 
├── test.csv           

## 🗂️ Données

| Fichier | Description |
|---------|-------------|
| `train.csv` | Données des équipes participants aux WC 2002–2022 (192 lignes) |
| `test.csv` | 48 équipes qualifiées pour la WC 2026 |

### Variables principales
- **Forme récente :** `goals_scored_last_4y`, `wins_last_4y`, `win_rate_last_4y`
- **Classement FIFA :** `fifa_rank_pre_tournament`, `fifa_points_pre_tournament`
- **Valeur de l'effectif :** `squad_total_market_value_eur`
- **Historique WC :** `world_cup_titles_before`, `semifinals_before`, `finals_before`
- **Contexte :** `is_host`, `continent`

### Variables cibles
| Cible | Description |
|-------|-------------|
| `winner` | A remporté la Coupe du Monde |
| `finalist` | A atteint la finale |
| `semi_finalist` | A atteint les demi-finales |
| `quarter_finalist` | A atteint les quarts de finale |

---

## ⚙️ Pipeline ML

```
1. Chargement & EDA
       ↓
2. Prétraitement & Feature Engineering
       ↓
3. Clustering K-Means (K=4) + PCA
       ↓
4. Classification multi-cibles (6 modèles × 4 cibles)
       ↓
5. Évaluation (StratifiedKFold CV-F1)
       ↓
6. Simulation Monte Carlo (10 000 tournois)
       ↓
7. Prédiction finale
```

---

## 🛠️ Technologies utilisées

| Bibliothèque | Usage |
|-------------|-------|
| `pandas`, `numpy` | Manipulation des données |
| `matplotlib`, `seaborn` | Visualisations |
| `scikit-learn` | Modèles ML, scaling, évaluation |
| `KMeans`, `PCA` | Apprentissage non-supervisé |
| `RandomForestClassifier` | Modèle principal |
| `GradientBoostingClassifier` | Boosting |
| `LogisticRegression`, `SVM`, `KNN`, `DecisionTree` | Modèles de comparaison |
| `random`, `itertools` | Simulation Monte Carlo |

---

## 🚀 Installation & Exécution

### Prérequis
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Lancement
```bash
jupyter notebook Ouiame-Tayibi-WorldCup2026_Prediction.ipynb
```

> **Attention :** Les fichiers `train.csv` et `test.csv` doivent être dans le même répertoire que le notebook.

---

## 📊 Résultats

### Meilleurs modèles par cible (CV-F1)

| Cible | Meilleur Modèle |
|-------|----------------|
| `winner` | Random Forest / Gradient Boosting |
| `finalist` | Random Forest |
| `semi_finalist` | Random Forest |
| `quarter_finalist` | Random Forest / SVM |

### Prédiction finale (Monte Carlo — 10 000 simulations)

| Rang | Équipe | Probabilité Champion |
|------|--------|---------------------|
| 🥇 1 | **Brazil** | ~20–25% |
| 🥈 2 | France | ~15–18% |
| 🥉 3 | Argentina | ~12–15% |
| 4 | Spain / Germany | ~8–12% |

> *Les probabilités exactes varient selon la graine aléatoire et les données d'entraînement.*

---

## ⚠️ Limites

- Dataset restreint : 6 tournois seulement (192 exemples)
- Cibles très déséquilibrées (seulement 6 vainqueurs sur 192)
- Absence de données joueurs (blessures, forme individuelle)
- Le tirage au sort du groupe influence les confrontations en phases éliminatoires

---

## 👩‍💻 Auteure

**Ouiame Tayibi**
- Apogée : 2333452
- Filière : ISI — S6

