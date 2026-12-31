# Classification du cancer du sein par réseau de neurones (ANN)

Projet 1 de Machine Learning, groupe 3 Vertex, classe 4SSA10, ESPRIT, 2026-2027.
Encadrante : Mme Wided Askri.

**Équipe :** Sirine Amri, Sarra Battikh, Ranim Ben Rejeb, Ahmed Aziz Khlass, Taher Sahli, Rayen Zouabi

Le projet reproduit le réseau de Rahman et al. (2021), puis l'améliore. Il prédit si une tumeur est bénigne ou maligne à partir de 30 mesures du dataset WDBC.

![Le réseau : 30 entrées, 15 neurones cachés, 2 sorties](images/architecture.png)

## Résultats sur 170 patientes de test

| Modèle | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| ANN à 15 neurones, moyenne de 30 lancements | 97,24 % | 98,90 % | 93,60 % | 96,15 % | 99,67 % |
| Ensemble de 30 réseaux, seuil 0,3 | **98,24 %** | 98,39 % | **96,83 %** | 97,60 % | 99,78 % |

Le modèle amélioré classe bien 167 patientes sur 170. Il manque 2 cancers sur 63, au lieu de 4.

![Matrices de confusion avant et après l'amélioration](images/avant_apres.png)

**Limite :** un seul dataset et 170 cas de test. Ce projet est un travail d'étudiants, pas un outil de diagnostic.

## Fichiers

| Fichier | Contenu |
|---|---|
| `Projet_ANN_Cancer_du_sein.ipynb` | Tout le code, de la lecture des données à l'explication des décisions |
| `resultats_taguchi_L16.csv` | Résultats du plan de Taguchi L16, longs à recalculer |
| `wdbc.data` | Dataset WDBC : 569 patientes, 30 mesures |
| `requirements.txt` | Bibliothèques à installer |
| `docs/Rapport_Vertex_Cancer_du_sein.pdf` | Rapport du projet |
| `docs/Presentation_Vertex.pptx` | Présentation |

## Installation

1. Installer Python 3 avec Jupyter, par exemple avec Anaconda.
2. Installer les bibliothèques :

```bash
pip install -r requirements.txt
```

Le dataset `wdbc.data` est déjà dans le dépôt. Source : [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic), licence CC BY 4.0.

## Exécution

1. Ouvrir un terminal dans le dossier du projet et lancer :

```bash
jupyter notebook Projet_ANN_Cancer_du_sein.ipynb
```

2. Dans le menu, choisir **Kernel > Restart & Run All**.

Deux parties sont longues : le choix du nombre de neurones (environ 10 minutes) et les 30 lancements (environ 5 minutes).
Le plan L16 est relu dans le fichier CSV. Pour le recalculer (environ 20 minutes), mettre `RECALCULER = True` dans la partie 5.2.

## Reproductibilité

- Graine 42 pour le modèle principal, puis 42 à 71 pour les 30 lancements.
- Découpage stratifié : 279 entraînement, 60 validation, 60 test interne, 170 test final.
- La standardisation est calculée sur l'entraînement seulement.
- De petites différences sont possibles selon l'ordinateur et les versions des bibliothèques.

Des messages roses (`UserWarning`, `FutureWarning`) peuvent apparaître : ils n'empêchent pas l'exécution.

## Références

- Rahman, M. A. et al. (2021). Artificial neural network with Taguchi method for robust classification model to improve classification accuracy of breast cancer. *PeerJ Computer Science*, 7, e344. https://doi.org/10.7717/peerj-cs.344
- Wolberg, W. et al. (1993). Breast Cancer Wisconsin (Diagnostic). UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B
