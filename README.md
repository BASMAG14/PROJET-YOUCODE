# Exploration de données avec Python — Sell4All

## 1. Présentation du projet

Ce projet a été réalisé dans le cadre du projet de sélection pour le parcours Développement en Intelligence Artificielle à YouCode.

L'objectif est de réaliser une première exploration des données clients de l'entreprise Sell4All, une entreprise de vente au détail spécialisée dans la vente de vêtements d'occasion en ligne.

L'entreprise souhaite préparer ses données avant d'intégrer une future fonctionnalité d'intelligence artificielle permettant de recommander automatiquement des produits aux utilisateurs.

L'analyse porte principalement sur les informations suivantes :

- Le pays du client
- L'âge
- Le genre
- Les dépenses du client

Le projet a été réalisé avec Python, Pandas, Matplotlib et Jupyter Notebook.

---

## 2. Objectifs du projet

Les principaux objectifs sont :

- Charger les données depuis un fichier CSV : dataset-sell4all.csv
- Explorer la structure et le contenu du dataset.
- Afficher les premières lignes des données.
- Identifier le nombre de lignes et de colonnes.
- Identifier les types de données.
- Calculer des statistiques descriptives.
- Analyser l'âge et les dépenses des clients.
- Comparer l'âge médian des clients selon leur pays.
- Visualiser les dépenses totales par pays.
- Nettoyer les données.
- Supprimer les dépenses inférieures à 10 €.
- Supprimer les doublons.
- Conserver uniquement les colonnes utiles à l'analyse.
- Exporter le dataset nettoyé dans un nouveau fichier CSV.

---

## 3. Technologies et bibliothèques utilisées

### Environnement

- Python
- Jupyter Notebook
- Miniconda

### Bibliothèques Python

- Pandas : manipulation, exploration et nettoyage des données.
- Matplotlib : création des visualisations.

---

## 4. Structure des données

Le dataset initial contient :

- 505 lignes
- 11 colonnes

Les principales colonnes utilisées dans l'analyse sont :

| Colonne | Description |
|---|---|
| Country | Pays du client |
| Age | Âge du client |
| Gender | Genre du client |
| Customer spendings | Montant dépensé par le client |

Les colonnes `Age` et `Customer spendings` sont de type entier (`int64`).

Les autres colonnes sont principalement de type `object`, car elles contiennent des données textuelles ou des valeurs stockées sous forme de texte.

---

