# Predict the attack

Projet de prédiction autour des dynamiques de conflit en Ukraine.

## Contexte personnel
Il s’agissait d’une de mes premières analyses en prédiction.
Ce travail a été réalisé au début de la guerre en Ukraine, par curiosité analytique pour voir ce que les données pouvaient révéler sur les réactions militaires au jour suivant.

## Objectif
Évaluer si l’on peut prédire une riposte russe le lendemain d’une attaque ukrainienne à partir des événements observés.

## Fichiers
- `Benyazza01.ipynb` : notebook principal
- `2019-07-16-2022-07-24-Ukraine.csv` : dataset source

## Méthode (résumé)
1. Préparation et nettoyage des variables clés (`event_date`, acteurs, type d’événement, victimes)
2. Encodage des variables catégorielles
3. Construction de la cible `russia_attack_within_1_day`
4. Entraînement et comparaison de modèles (régression logistique, random forest)

## Exécution
```bash
pip install -r requirements.txt
jupyter notebook Benyazza01.ipynb
```
