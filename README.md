# Détection d'attaques DDoS par réseau de neurones

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/idrisstchuisseu/detection-attaques-ddos/blob/main/detection_attaques_ddos.ipynb)

Ce projet analyse du trafic réseau et entraîne un réseau de neurones à distinguer le trafic **bénin** des attaques **DDoS** de type ACK et PSH-ACK.

> **Projet en cours :** l'exploration et le prétraitement sont rédigés. L'entraînement et l'évaluation finale restent à exécuter.

## Données

- **Fichier :** `DDoS_Dataset.csv`
- **Taille :** 151 200 connexions, 23 colonnes, aucune valeur manquante
- **Période :** trafic capturé le 16 juin 2020
- **Cible :** colonne `Label`

| Classe | Proportion | Étiquette du modèle |
|---|---:|---:|
| Benign | 50 % | 0 |
| DDoS-ACK | 25 % | 1 |
| DDoS-PSH-ACK | 25 % | 1 |

Le jeu de données n'est pas inclus dans ce dépôt.

## Méthode

1. **Exploration :** répartition des classes, évolution du trafic dans le temps, distributions et corrélations.
2. **Nettoyage :** suppression des colonnes sans information, qui ont une valeur unique (`ip.dst`, `tcp.dstport`, `ip.proto`, `tcp.seq`, `tcp.ack` et plusieurs indicateurs TCP/IP).
3. **Réduction de la redondance :** suppression de `Tx Bytes` et `Rx Bytes`.
4. **Transformation :** conversion des dates, normalisation z-score des variables numériques et encodage de `ip.src`.
5. **Division des données :** 119 070 connexions pour l'entraînement, 17 010 pour la validation et 15 120 pour le test.
6. **Classification binaire** avec un réseau de neurones.

## Modèle

| Élément | Configuration |
|---|---|
| Entrée | 10 variables |
| Couche cachée | 5 neurones, ReLU, régularisation L2 (0,3) |
| Sortie | 1 neurone, sigmoïde, régularisation L2 (0,1) |
| Optimiseur | Adam, taux d'apprentissage de 0,001 |
| Fonction de perte | Entropie croisée binaire |
| Entraînement | 100 époques, lots de 1 024 |

Le modèle compte 61 paramètres.

## Résultats

À venir après l'exécution complète du notebook. L'évaluation portera sur l'exactitude, la précision, le rappel et le F1-score.

## Utilisation

1. Placer `DDoS_Dataset.csv` dans Google Drive, dans le dossier `MyDrive/ML_Cyber/`.
2. Ouvrir le notebook avec le bouton Colab ci-dessus.
3. Cliquer sur **Run all** et autoriser l'accès à Google Drive.

**Bibliothèques :** pandas, NumPy, Matplotlib, seaborn, scikit-learn, TensorFlow, XGBoost.

## Limites

- Le modèle utilise l'heure (`frame.time`) et l'adresse source (`ip.src`). Il peut apprendre le contexte de la capture plutôt que le comportement d'une attaque.
- La normalisation est calculée sur toutes les données avant la division, ce qui crée une légère fuite d'information.
- Les données ne couvrent que deux types d'attaques DDoS, visant une seule machine.

## Améliorations possibles

- Retirer `frame.time` et `ip.src`, puis comparer les performances.
- Comparer le réseau de neurones à un modèle XGBoost.
- Distinguer les deux types d'attaques avec une classification multiclasse.
- Tester le modèle sur une autre capture réseau.

## Auteur

**Idriss Tchuisseu** ([@idrisstchuisseu](https://github.com/idrisstchuisseu))

Projet réalisé dans un cadre universitaire.
