# Régression logistique multinomiale avec NumPy

## Présentation

Ce projet consiste à implémenter une régression logistique multiclasse (Softmax Regression) à partir de zéro avec NumPy, puis à l'utiliser pour classifier des variétés de haricots secs à partir de leurs caractéristiques physiques.

L'objectif est de comprendre le fonctionnement de l'algorithme en construisant les principales étapes mathématiques plutôt que d'utiliser directement un modèle de classification déjà implémenté dans Scikit-learn.

## Jeu de données

Le projet utilise le **Dry Bean Dataset**, qui contient 16 caractéristiques numériques permettant de décrire les haricots et une variable cible `Class` comportant sept variétés :

- BARBUNYA
- BOMBAY
- CALI
- DERMASON
- HOROZ
- SEKER
- SIRA

Les fichiers du jeu de données sont conservés dans le dossier `archive/`.

## Travail réalisé

Le notebook regroupe les différentes étapes du projet :

- exploration et analyse des données ;
- traitement des doublons et préparation des variables ;
- encodage des classes ;
- séparation des données en ensembles d'entraînement et de test ;
- standardisation des caractéristiques ;
- initialisation des poids et des biais ;
- implémentation de Softmax ;
- calcul de la Cross-Entropy Loss ;
- calcul des gradients ;
- entraînement par descente de gradient ;
- prédiction des classes et calcul des probabilités ;
- évaluation du modèle et analyse des erreurs.

## Résultats

Sur le jeu de test, l'implémentation réalisée avec NumPy a obtenu les résultats suivants :

| Métrique | Résultat |
|---|---:|
| Accuracy | 86,53 % |
| Macro Precision | 0,90 |
| Macro Recall | 0,88 |
| Macro F1-score | 0,88 |

Une comparaison a également été réalisée avec `LogisticRegression` de Scikit-learn, entraîné sur les mêmes données :

| Modèle | Accuracy sur le test |
|---|---:|
| Implémentation NumPy | 86,53 % |
| Scikit-learn | 91,88 % |

Scikit-learn obtient ici une meilleure accuracy. L'analyse par classe montre notamment que la reconnaissance de la variété SIRA constitue une difficulté pour notre implémentation.

## Technologies utilisées

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (évaluation et comparaison)
- Jupyter Notebook
- Seaborn

## Structure du projet

```text
RegressionLogisticMultinomiale/
├── Untitled.ipynb
├── archive/
│   └── Dry_Bean_Dataset/
│       ├── Dry_Bean_Dataset.arff
│       ├── Dry_Bean_Dataset.xlsx
│       └── Dry_Bean_Dataset_Citation_Request.txt
└── README.md
```

Le travail et les expérimentations sont regroupés dans le notebook `RegressionLogisticMultinomiale.ipynb`.

## Remarque

Le modèle a été implémenté avec NumPy dans un objectif d'apprentissage et de compréhension des mécanismes de la régression logistique multiclasse. Les résultats présentés correspondent à cette version du notebook.
