
# Analyse de Segmentation du Marketing Bancaire

Ce projet de **Statistiques Multivariées** vise à analyser les données d'une campagne de marketing direct d'une institution bancaire portugaise. L'objectif est de segmenter la clientèle pour optimiser les taux de souscription aux dépôts à terme.

## Auteure

- **Nherlyse Morisset** - *Informatics Professional & Data Analyst* (Mars 2026)

## Objectifs du Projet

1. **Analyse Exploratoire (EDA) :** Identification des tendances et traitement rigoureux des valeurs aberrantes (outliers) par winsorisation et transformation logarithmique.
2. **Analyses Factorielles :** Réduction de dimension via l'**ACP** (données numériques) et l'**ACM** (données catégorielles) pour identifier les leviers de souscription.
3. **Clustering :** Segmentation de la clientèle via trois approches complémentaires :
   * Classification Ascendante Hiérarchique (CAH)
   * K-Means
   * K-Médoïdes (Approche par médoïdes pour la robustesse)

## Structure du Projet

* `Projet_Statistiques_Multivariees.ipynb` : Le notebook Jupyter contenant l'intégralité de l'analyse et du code.
* `data/` : Dossier contenant les jeux de données `bank.csv` et `bank-full.csv`.
* `requirements.txt` : Liste des dépendances Python nécessaires.

## Installation et Utilisation

### Prérequis

Assurez-vous d'avoir Python 3.9+ installé.

### Installation

1. Clonez ce dépôt ou téléchargez les fichiers.
2. Installez les bibliothèques requises :
   ```bash
   pip install -r requirements.txt
   ```
