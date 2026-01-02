# 📊 Analyse des Performances et Rémunérations RH

## 📌 Présentation du Projet
Ce projet consiste en une analyse exploratoire de données (EDA) sur un dataset de ressources humaines. L'objectif principal est de vérifier la cohérence entre la politique salariale de l'entreprise, l'investissement en temps (heures supplémentaires) et les performances réelles des employés.

## 🎯 Objectifs de l'Analyse
- Identifier les disparités salariales par département.
- Détecter statistiquement les hauts salaires (Outliers).
- Évaluer l'impact des heures supplémentaires sur la notation de performance.
- Proposer des recommandations basées sur les données.

## 🛠️ Stack Technique
- **Langage :** Python 3.12.6
- **Bibliothèques :** - `Pandas` pour la manipulation des données.
  - `Matplotlib` & `Seaborn` pour la visualisation.
  - `Numpy` pour les calculs statistiques.

## 🔍 Découvertes Clés

### 1. Détection des Outliers
Grâce à la méthode de l'Écart Interquartile (IQR), nous avons identifié **114 employés** comme étant des outliers de revenus (très hauts salaires). 



### 2. Le Paradoxe Salaire vs Performance
L'analyse montre que les employés les mieux payés (outliers) n'ont pas une meilleure note de performance que les autres :
- **Performance moyenne (Outliers) :** 3.14
- **Performance moyenne (Standard) :** 3.15

### 3. Comparaison par Département
| Département | Salaire Moyen | Performance Moyenne |
| :--- | :--- | :--- |
| **Sales** | **6 966 $** | 3.13 |
| **Human Resources** | 6 654 $ | 3.14 |
| **Research & Development** | 6 280 $ | **3.16** |

*Conclusion : Le département R&D est le plus performant malgré le salaire moyen le plus bas.*



## 📈 Visualisations incluses
Le notebook contient plusieurs visualisations avancées :
- **Distribution des notes de performance** (Countplot).
- **Proportion des heures supplémentaires** (Pie Chart).
- **Comparaison croisée Performance vs OverTime** (Boxplot).
- **Répartition des salaires par département** (Barplot).

## 🚀 Comment utiliser ce projet
1. Cloner le dépôt : `git clone https://github.com/votre-utilisateur/votre-projet.git`
2. Installer les dépendances : `pip install pandas seaborn matplotlib`
3. Ouvrir le fichier `analyse_rh.ipynb` dans VS Code ou Jupyter Notebook.

## ✍️ Auteur
**[LéaNgoh]** - Data Analyst