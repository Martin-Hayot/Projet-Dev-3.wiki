# Description, intérêt et objectif

Une fois que la commande est validée et payée par le client les différents fichiers audio sont rénvoyés sur la commande correspondante dans l'espace client. Ils ne sont cependant pas accessible indéfiniment, il y a une limite de temps. Elle sera bien sur assez longue.

L'intérêt est de faciliter l'accès aux fichiers finaux pour le client.

# Critères d'acceptation

* Les fichiers sont téléchargables
* Les fichiers sont organisés correctement et se trouvent dans la bonne commande du client
* La mise en page est agréable et lisible

## Validations fonctionnelles spécifiques à la US

* Lorsque qu'un client a validé et payé sa commande il reçoit les fichiers audio sur l'espace dédié à cette commande dans son espace client

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement

Dans l'espace dédié à cette commande dans son espace client

## Maquettes

![Capture d’écran 2023-06-03 175217](https://github.com/Martin-Hayot/Projet-Dev-3/assets/116923453/e92460f3-e794-4b18-b175-7bb33fb0e73d)


# Dépendances techniques

## Prérequis

* Mise en place de l'onglet espace client
* Dépôt des fichiers pour l'admin
* Mise en place du système de commande

## Utilisation de l'API

utilisation de l'endpoint /api/user/orders/download

## Librairies

utilisation de multer

## Impact sur la DB

aucun

# Découpage en tâches

- Récupération des fichiers déposés par l'admin
- Compression des fichiers pour un envoi moins lourd
- Bouton qui permet de télécharger les fichiers récupérés

2 à 3 heures d'apprentissage

5 à 7 heures d'implémentation

