# 🕵️‍♂️ Fake News Detection System

> Pipeline NLP capable de distinguer les informations vérifiées des *Fake News* avec une précision de **98,5%**.

L'intérêt majeur de ce projet réside dans le **nettoyage chirurgical des biais** (signatures d'agences, résidus de balisage web) pour garantir que le modèle apprend réellement le style journalistique — et non de simples métadonnées triviales.

---

## 📋 Table des Matières

- [Points Clés](#-points-clés)
- [Stack Technique](#️-stack-technique)
- [Pipeline de Traitement](#-pipeline-de-traitement)
- [Résultats](#-résultats)
- [Installation & Utilisation](#-installation--utilisation)
- [Conclusion](#-conclusion)

---

## 🚀 Points Clés

- **Nettoyage de Données Avancé** : Identification et suppression du *Data Leakage* (ex : mentions "Reuters", "Twitter", "Featured Image").
- **Analyse de Style** : Distinction entre le registre factuel (citations directes) et le registre sensationnaliste (subjectivité).
- **Interprétabilité** : Analyse des coefficients du modèle pour comprendre quels mots influencent la décision de l'IA.

---

## 🛠️ Stack Technique

| Catégorie | Détails |
|---|---|
| **Langage** | Python 3.x |
| **Bibliothèques** | Pandas, Scikit-learn, Matplotlib, Seaborn |
| **Vectorisation** | TF-IDF Vectorizer (Unigrams & Bigrams) |
| **Modèle** | Régression Logistique |

---

## 📊 Pipeline de Traitement

```
Raw Data
   │
   ▼
1. EDA ──────────────► Distribution des classes & longueur des articles
   │
   ▼
2. Pré-traitement
   ├── Fusion titres + corps de texte
   ├── Suppression des signatures d'agences de presse
   └── Normalisation (ponctuation, minuscules)
   │
   ▼
3. Vectorisation ────► TF-IDF  ngram_range=(1, 2)
   │
   ▼
4. Entraînement ─────► Régression Logistique
   │
   ▼
5. Évaluation ───────► Accuracy, F1-Score, Analyse des coefficients
```

### Détail des étapes

1. **Exploration (EDA)** : Analyse de la distribution des classes et de la longueur des articles.
2. **Pré-traitement** :
   - Fusion des titres et des corps de texte.
   - Suppression des bruits structurels (signatures d'agences de presse).
   - Suppression de la ponctuation et mise en minuscules.
3. **Vectorisation** : TF-IDF avec `ngram_range=(1, 2)` pour capturer le contexte des expressions.
4. **Entraînement** : Régression Logistique, choisie pour son excellent rapport performance/interprétabilité.

---

## 📈 Résultats

Le modèle a été évalué sur un jeu de test représentant **20% du dataset**, qu'il n'avait jamais vu.

| Métrique | Score |
|---|---|
| **Accuracy** | 98.51% |
| **F1-Score (Fake)** | 0.99 |
| **F1-Score (True)** | 0.98 |

### Marqueurs sémantiques identifiés

| Classe | Mots influents |
|---|---|
| ✅ **Vrai (True)** | `said`, `on tuesday`, `washington`, `reuters`, `us president` |
| ❌ **Faux (Fake)** | `via`, `video`, `hillary`, `gop`, `you`, `just` |

---

## 💻 Installation & Utilisation

### Prérequis

- Python 3.x
- pip

### Installation

```bash
git clone https://github.com/juanjosephangelique-ai/american-fake-news-detection.git
cd fake-news-detection
pip install -r requirements.txt
```

---

## 📝 Conclusion

Ce projet démontre que la performance d'un modèle de détection de fake news dépend **moins de la complexité de l'algorithme** que de la **qualité du pré-traitement des données**. En neutralisant les biais de source, nous obtenons un outil robuste capable de généraliser sur de nouveaux articles.

---


