## Description
Identification automatique de spams parmi des commentaires YouTube
à partir du contenu textuel uniquement.
Pipeline NLP complet avec comparaison de plusieurs approches de vectorisation
et optimisation par ensemble de modèles.

## Approche
- Prétraitement : suppression colonnes inutiles (AUTHOR, DATE, VIDEO_NAME)
- Vectorisation **TF-IDF** (+2.14% vs CountVectorizer)
- Optimisation du seuil de décision (0.5 → 0.7)
- Ensemble de 5 modèles : Naive Bayes, Random Forest, ExtraTrees, Logistic Regression, GBM
- Analyse overfitting : 9 modèles < 5 modèles bien calibrés

## Résultats
| Modèle | Score Kaggle |
|--------|-------------|
| Naive Bayes seul | 0.9015 |
| NB + seuil optimisé | 0.9393 |
| TF-IDF + Logistic Regression | 0.9679 |
| Ensemble 5 modèles | **0.9607** |
| Ensemble 9 modèles | 0.95 (overfitting) |

## Leçon clé
La simplicité bat la complexité : un ensemble de 5 modèles bien choisis
surpasse un ensemble de 9 modèles fait du surapprentissage.

## Stack
Python · Scikit-learn · TF-IDF · Naive Bayes · Random Forest · Ensemble Learning · GridSearchCV
