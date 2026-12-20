# 🎬 Prédiction du succès commercial et critique des films (TMDB)

Projet de Data Science réalisé en binôme visant à analyser et prédire la réussite d'un film avant sa sortie à partir des données de The Movie Database (TMDB).

🔗 **Lire le notebook dans le navigateur :** https://nbviewer.org/github/LucieEsigelec/tmdb-movie-success-prediction/blob/1f95a4722ca186bfcc3d1f21c491053397abeade/ProjetData_Science.ipynb

---

## 🎯 Problématique

Au-delà de l'intuition des studios, les données historiques permettent-elles d'anticiper le succès d'une œuvre ? Nous répondons à deux questions :
1. **Succès commercial :** Peut-on estimer la rentabilité nette (`revenue - budget`) d'un film ?
2. **Succès critique :** Est-il possible de prévoir la note moyenne du public (`vote_average`) sur la base de critères techniques ?



---

## 💼 Compétences démontrées

- **Data Wrangling & Cleaning (Pandas / NumPy) :** fusion de tables relationnelles hétérogènes (`merge`), gestion des types et des valeurs aberrantes/manquantes (`dropna`, `to_numeric`), filtrage métier rigoureux.
- **Feature Engineering :** extraction de variables temporelles et catégorielles, encodage *one-hot* de variables multi-labels (`get_dummies`), et normalisation financière (ajustement des budgets/revenus à l'inflation).
- **Analyse Exploratoire (EDA) & DataViz :** calcul de matrices de corrélation, création de graphiques comparatifs lisibles avec Matplotlib et Seaborn, interprétation statistique et identification de biais (valeurs nulles, données manquantes).
- **Démarche Scientifique & Esprit Critique :** formulation d'hypothèses mesurables, remise en question des résultats (limites des données tabulaires face aux facteurs marketing/externes) et proposition de pistes d'amélioration (NLP, historiques de box-office).
- **Travail collaboratif & Documentation :** conduite de projet en binôme et rédaction d'un notebook reproductible et structuré (Jupyter / Google Colab).



---

## 🛠️ Stack technique

- **Langage :** Python 3
- **Manipulation de données :** Pandas, NumPy
- **Visualisation :** Matplotlib, Seaborn
- **Machine Learning :** Scikit-learn
- **Environnement :** Google Colab / Jupyter Notebook

---


## 🎯 Problématique

Au-delà de l'intuition des studios, les données historiques permettent-elles d'anticiper le succès d'une œuvre ? Nous répondons à deux questions :
1. **Succès commercial :** Peut-on estimer la rentabilité nette (`revenue - budget`) d'un film ?
2. **Succès critique :** Est-il possible de prévoir la note moyenne du public (`vote_average`) sur la base de critères techniques ?

---

## 📊 Données & Prétraitement

- **Source :** [The Movie Database (TMDB) Comprehensive Dataset](https://www.kaggle.com/datasets/rishabhkumar2003/the-movie-database-tmdb-comprehensive-dataset) (Kaggle).
- **Volume :** 9 771 films bruts → **3 429 films exploitables** après nettoyage (fusion des tables `movies`, `crew` et `cast`, suppression des valeurs manquantes et filtrage des budgets/revenus nuls).
- **Feature engineering :**
  - Extraction du réalisateur (`director`), de l'acteur principal (`main_actor`), de l'année et du mois de sortie.
  - Encodage binaire (*one-hot*) des genres multiples via `get_dummies`.
  - **Ajustement à l'inflation (base dollars 2026)** des budgets et revenus pour comparer équitablement les films des années 1920 à 2026.

---

## 🔎 Premiers enseignements (Corrélations)

- **Durée vs Note moyenne ($r \approx 0{,}36$) :** corrélation modérée ; les films plus longs obtiennent souvent une meilleure réception.
- **Rentabilité vs Note moyenne ($r \approx 0{,}25$) :** lien faible ; un succès financier n'est pas systématiquement bien noté.
- **Durée vs Rentabilité ($r \approx 0{,}21$) :** les plus gros succès financiers se concentrent surtout entre 100 et 150 minutes.

*(Les graphiques complets sont visibles directement dans le notebook.)*

---

## 📝 Conclusion

Ce projet avait pour objectif d'évaluer dans quelle mesure les données historiques de TMDB permettent d'anticiper le **succès commercial** (rentabilité nette) et le **succès critique** (note moyenne) d'un film[cite: 4].

 **Analyse exploratoire :** nos visualisations montrent que :
  - la **durée d'un film** présente une corrélation modérée avec sa **note moyenne** ($r \approx 0{,}36$)[cite: 4] ;
  - le lien entre **rentabilité et note critique** reste faible ($r \approx 0{,}25$), confirmant qu'un succès au box-office n'est pas systématiquement plébiscité par le public[cite: 4] ;
  - les plus gros succès financiers se concentrent majoritairement sur des films de **100 à 150 minutes**[cite: 4].

### Limites & perspectives
La prédiction du succès d'un film reste un problème complexe : au-delà des variables techniques disponibles dans le dataset (budget, durée, genres, casting principal), des facteurs externes déterminants comme les **campagnes marketing**, le **contexte concurrentiel à la sortie** ou le **bouche-à-oreille** échappent aux données tabulaires.

L'ajout de fonctionnalités de **NLP** (analyse du synopsis `overview` et des critiques), de données sur la **notoriété réelle des acteurs/réalisateurs** (historique de box-office) et la comparaison de modèles plus avancés (comme **Random Forest** ou **XGBoost**) permettraient d'affiner significativement les prédictions.



Si tu as déjà généré les résultats de tes 3 modèles, envoie-moi les métriques et je les intègre dans le tableau.
