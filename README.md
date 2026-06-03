# Analyse des Joueurs EA FC 26 — Clustering, Classification et Regression

Projet de **Machine Learning & Data Mining** realise sur le jeu de donnees des
joueurs d'**EA Sports FC 26** (14 412 joueurs de champ). Le projet applique et
compare plusieurs techniques vues en cours a travers trois parties
complementaires, sur un meme jeu de donnees.

## Objectif

A partir des statistiques des joueurs (vitesse, tir, passe, dribble, defense,
physique et environ 29 attributs detailles), on repond a trois questions :

| Partie | Question | Techniques |
|--------|----------|-----------|
| **A. Archetypes** | Quels types de joueurs existent ? | K-Means, K-Means++, Hierarchique, DBSCAN |
| **B. Poste** | Peut-on predire le poste d'un joueur ? | Arbre de decision, Foret aleatoire, AdaBoost, Regression logistique |
| **C. Note globale** | Qu'est-ce qui determine la note d'un joueur ? | Regression lineaire, Elastic Net |

La validation s'appuie sur `cross_validate` avec `StratifiedKFold`, `KFold` et
`LeaveOneOut`. La standardisation est placee a l'interieur des pipelines pour
eviter toute fuite de donnees (la colonne `rank` et `position` sont supprimees
pour la meme raison).

## Principaux resultats

- **Clustering** : 5 archetypes interpretables (defenseurs centraux, milieux
  defensifs / lateraux, joueurs complets, attaquants de complement, attaquants
  rapides et puissants).
- **Classification** : Foret aleatoire ~**88 %** d'exactitude (F1-macro 0,87).
- **Regression** : Regression lineaire **R2 ~0,91** (erreur moyenne ~1,5 point).

## Contenu du depot

| Fichier | Description |
|---------|-------------|
| `ea_fc26_analysis.ipynb` | Notebook principal : exploration, pretraitement, les 3 parties et les visualisations |
| `ea_fc26_outfield.csv` | Jeu de donnees (14 412 joueurs, ~50 colonnes) |
| `Analyse_EA FC 26_Rapport.pdf` | Rapport complet du projet |
| `requirements.txt` | Dependances Python |

## Utilisation

```bash
pip install -r requirements.txt
jupyter notebook ea_fc26_analysis.ipynb
```

Executer ensuite toutes les cellules du notebook (Run All).
Le rapport complet redige est disponible dans le fichier
`Analyse_EA FC 26_Rapport.pdf`.

## Auteur

**Gouiga Yassine** — Licence ISI, Faculte des Sciences Semlalia (FSSM),
Universite Cadi Ayyad.
Encadre par **Pr. Fahd Kalloubi** — Module Machine Learning & Data Mining,
annee universitaire 2025/2026.
