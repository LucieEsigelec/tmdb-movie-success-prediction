# 🎬 Prédiction du succès commercial et critique des films (TMDB)

Projet de Data Science réalisé en binôme visant à analyser et prédire la réussite d'un film avant sa sortie à partir des données de The Movie Database (TMDB).

🔗 **Lire le notebook dans le navigateur :** [Ouvrir sur nbviewer](https://nbviewer.org/github/TON_PSEUDO/tmdb-movie-success-prediction/blob/main/Projet_Akim_%26_Lucie_%281%29.ipynb)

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

## 🤖 Modélisation

Comparaison de **3 modèles prédictifs** *(à compléter avec tes résultats finaux)* :

| Modèle | MAE | RMSE | $R^2$ |
| :--- | :---: | :---: | :---: |
| Régression linéaire | — | — | — |
| Random Forest | — | — | — |
| Gradient Boosting / XGBoost | — | — | — |

---

## 🛠️ Stack technique

- **Langage :** Python 3
- **Manipulation de données :** Pandas, NumPy
- **Visualisation :** Matplotlib, Seaborn
- **Machine Learning :** Scikit-learn
- **Environnement :** Google Colab / Jupyter Notebook

---

## 🚀 Lancer le notebook

1. Télécharger les fichiers CSV (`movies.csv`, `crew.csv`, `cast.csv`) depuis le [dataset Kaggle](https://www.kaggle.com/datasets/rishabhkumar2003/the-movie-database-tmdb-comprehensive-dataset).
2. Ouvrir le notebook sur **Google Colab** ou en local avec **Jupyter**.
3. Adapter les chemins des fichiers CSV dans la cellule d'importation (`pd.read_csv(...)`) puis exécuter les cellules dans l'ordre.
```[cite: 4, 5, 6]

Si tu as déjà généré les résultats de tes 3 modèles, envoie-moi les métriques et je les intègre dans le tableau.
