Sujet 2 : Détection de spam dans les emails
Contexte : Les fournisseurs de messagerie doivent filtrer automatiquement les courriers indésirables afin d'améliorer l'expérience utilisateur.
Dataset: SMS Spam Collection Dataset (UCI)
Travail demandé: Concevoir un système de classification permettant d'identifier automatiquement les messages spam.
Consignes
1.Nettoyer les textes.
2.Transformer les messages en vecteurs numériques (TF-IDF).
3.Construire un classifieur Naive Bayes.
4.Tester également un SVM.
5.Comparer les performances des deux approches.
6.Identifier les mots les plus discriminants.

Description
- Ce sujet analyse le dataset `SMSSpamCollection` pour détecter les messages spam.
- Il utilise dorénavant principalement le notebook Jupyter `detection_spam.ipynb`.

Fichiers principaux
- `detection_spam.ipynb` : notebook interactif pour visualiser les étapes et les résultats.
- `SMSSpamCollection` : dataset local (format UCI).
- `figs/` : dossier de sortie pour les figures générées.
- `Rapport_Detection_Spam.docx` : rapport de projet détaillé.

Prérequis
- Python 3.8+ recommandé.
- Packages Python requis :
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `scikit-learn`
  - `nltk`
  - `jupyter` (pour exécuter le notebook)

Installation
1. Ouvrir une console dans le dossier du projet.
2. Installer les dépendances :

```powershell
py -3 -m pip install pandas numpy matplotlib seaborn scikit-learn nltk jupyter
```

Exécution du notebook

```powershell
py -3 -m jupyter notebook detection_spam.ipynb
```

Exécution directe du notebook

```powershell
py -3 -m jupyter nbconvert --to notebook --execute detection_spam.ipynb --inplace
```

Remarques
- Le fichier `SMSSpamCollection` doit être présent dans le dossier du projet ou dans `data/`.
- Si les stopwords NLTK sont manquants, ils seront téléchargés automatiquement lors de l’exécution.
- Les figures générées sont enregistrées dans le dossier `figs/`.
