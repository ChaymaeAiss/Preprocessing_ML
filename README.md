# TP Titanic — Prétraitement des Données (Google Colab)

Ce projet contient mon notebook (PretraitementML.ipynb) pour le TP :
- Nettoyage des données (valeurs manquantes, outliers)
- Transformation (encodage, normalisation, standardisation)
- Gestion du déséquilibre (undersampling, SMOTE)

## Structure du projet
- `PretraitementML.ipynb` : notebook principal
- `data/train.csv` : dataset Titanic (utilisé dans le notebook)

## Prérequis
Python 3.11.0 et les librairies suivantes :
```bash
pip install pandas numpy scikit-learn imbalanced-learn seaborn matplotlib
```

## Exécution
1. Ouvrir `PretraitementML.ipynb` dans Google Colab ou Jupyter Notebook.
2. Vérifier que le chargement du dataset utilise bien :
   ```python
   df = pd.read_csv("data/train.csv")
   ```
3. Exécuter les cellules dans l’ordre.

## Notes
- Le dataset est inclus dans le dossier `data/`, donc le projet est reproductible après clonage.