##### **# Mini-projet:Système de détection d'intrusions (IDS)**



Module :Apprentissage automatique pour les réseaux



**## Auteurs**

\- Zetout Imene

\- Sellami Sarah



**## Description:**

Ce mini-projet consiste à réaliser un système de détection d'intrusions (IDS) basé sur le Machine Learning. L'objectif est de distinguer le trafic réseau normal des différents types d'attaques à partir du dataset CIC-IDS2017.



\## **Dataset**

Nous utilisons CIC-IDS2017 (Canadian Institute for Cybersecurity, Université

du Nouveau-Brunswick), version « MachineLearningCSV ».

Source:https://www.unb.ca/cic/datasets/ids-2017.html



Les 8 fichiers CSV  ne sont pas dans ce dépôt.Pour

relancer le notebook 01, il faut les télécharger et les mettre directement

dans le dossier 'data/'. Le fichier 'data/echantillon.csv' est fourni, ce qui permet de commencer au notebook 02.



**## Organisation du projet:**



data/: données du projet.

notebooks/: notebooks Jupyter.

results/: résultats.

report/: les figures.



**## Installation:**

jupyter notebook



**## Contenu des notebooks**

À lancer dans cet ordre, car chacun utilise les fichiers produits par le précédent.



| Notebook | Contenu |

|---|---|

| `01\_echantillon.ipynb` | Fusion des 8 fichiers CSV et création de l'échantillon (10 000 lignes maximum par classe) |

| `02\_exploration.ipynb` | Exploration : classes, valeurs manquantes et infinies, doublons, colonnes constantes, graphiques |

| `03\_Nettoyage.ipynb` | Suppression des valeurs infinies et manquantes, des doublons et des colonnes constantes |

| `04\_pretraitement.ipynb` | Regroupement des attaques web, retrait des classes trop petites, séparation train/test, normalisation |

| `05\_selection\_variables.ipynb` | Sélection des variables : corrélation, importance (Random Forest), 30 variables gardées |

| `06\_modeles.ipynb` | Comparaison de 3 modèles par validation croisée, avec et sans Destination Port |

| `07\_evaluation.ipynb` | Évaluation sur le jeu de test : métriques, matrice de confusion, faux positifs, temps d'inférence |

