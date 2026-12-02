## 1. Présentation du projet

Ce projet porte sur l'application de méthodes d'algèbre linéaire numérique et d'apprentissage automatique à un problème de reconnaissance faciale.

L'objectif est d'identifier un individu à partir d'une image de son visage en utilisant la méthode des Eigenfaces, qui repose sur l'analyse en composantes principales (ACP) et la décomposition en valeurs singulières (SVD).

L'intérêt de ce projet réside notamment dans l'implémentation de la réduction dimensionnelle à partir de zéro avec NumPy, sans utiliser directement l'algorithme PCA de Scikit-learn.

## 2. Jeu de données

Le jeu de données utilisé est Olivetti Faces, constitué de :

- 400 images de visages en niveaux de gris ;
- 40 individus différents ;
- 10 images par individu ;
- Images de résolution 64 × 64 pixels ;
- 4 096 caractéristiques initiales par image ;
- 300 images d'entraînement et 100 images de test.

## 3. Méthodologie

Les différentes étapes de l'algorithme sont les suivantes :

1. Chargement et exploration des données.
2. Séparation des données d'entraînement et de test.
3. Calcul du visage moyen et centrage des données.
4. Construction de la matrice de Gram.
5. Décomposition en valeurs singulières (SVD).
6. Construction des Eigenfaces.
7. Projection des images dans un espace de dimension réduite.
8. Calcul des centres de chaque classe.
9. Classification par minimisation de la distance euclidienne.
10. Évaluation des performances du modèle.

## 4. Fondements mathématiques

### Réduction dimensionnelle

Chaque image est représentée par un vecteur de dimension 4 096.

Afin de réduire le coût du problème spectral, on construit la matrice de Gram à partir de la matrice des données d'entraînement centrées M :

$$G = MM^\top$$

Cette approche permet de travailler avec une matrice de taille 300 × 300 plutôt qu'une matrice de taille 4 096 × 4 096.

On applique ensuite une décomposition en valeurs singulières :

$$G = U\Sigma V^\top$$

Les Eigenfaces sont obtenues à partir des vecteurs propres associés aux valeurs propres strictement positives :

$$w_i=\frac{M^\top u_i}{\sqrt{\lambda_i}}$$

On conserve les 150 premières composantes principales afin de représenter les images dans un espace de dimension réduite.

La projection d'une image x est donnée par :

$$z=W^\top(x-\mu)$$

### Classification

Pour chaque individu, on calcule le centre de sa classe dans l'espace réduit :

$$c_j=\frac{1}{n_j}\sum_{i:y_i=j}z_i$$

La reconnaissance faciale consiste alors à déterminer le centre le plus proche de l'image projetée au sens de la distance euclidienne :

$$\widehat{y}=\arg\min_j\|z-c_j\|_2$$

## 5. Résultats expérimentaux

| Métrique | Entraînement | Test |
|---|---:|---:|
| Exactitude (Accuracy) | 96,00 % | 87,00 % |
| Précision macro | 96,21 % | 86,04 % |
| Rappel macro | 96,35 % | 86,52 % |
| F1-score macro | 95,98 % | 84,12 % |

L'algorithme atteint une exactitude de **87 % sur les données de test**, tout en réduisant la dimension de l'espace des caractéristiques de 4 096 à 150.

Cela représente une réduction dimensionnelle de **96,34 %**.

L'extraction des caractéristiques et le calcul des centres des classes sont effectués uniquement à partir des données d'entraînement afin d'éviter les fuites de données.

Ces résultats reposent sur une seule partition des données et pourront être consolidés par une validation croisée.

## 6. Compétences mathématiques et techniques mobilisées

- Algèbre linéaire numérique.
- Décomposition spectrale.
- Décomposition en valeurs singulières (SVD).
- Analyse en composantes principales (ACP).
- Réduction dimensionnelle.
- Traitement numérique d'images.
- Classification multiclasse.
- Évaluation statistique des performances.

## 7. Technologies utilisées

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 8. Perspectives d'amélioration

Plusieurs extensions sont envisagées afin d'améliorer les performances du modèle et d'approfondir l'étude comparative :

- Classification par machines à vecteurs de support (SVM).
- Classification par les k plus proches voisins (KNN).
- Utilisation de la distance de Mahalanobis.
- Étude de l'influence du nombre de composantes principales.
- Analyse de la variance expliquée.
- Reconstruction des images à partir des Eigenfaces.
- Validation croisée et optimisation des hyperparamètres.
- Comparaison avec les réseaux de neurones convolutifs (CNN).

## 9. Auteur

Da Silva Costa Mayko en Master de Mathématiques Appliquées à l'Université de Bourgogne, particulièrement intéressé par le traitement mathématique des images, l'optimisation numérique, la vision par ordinateur et l'apprentissage automatique.
