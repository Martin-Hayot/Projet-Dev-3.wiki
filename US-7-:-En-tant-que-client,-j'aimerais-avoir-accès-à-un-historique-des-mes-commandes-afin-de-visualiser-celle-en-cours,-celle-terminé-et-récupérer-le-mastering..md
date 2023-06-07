# Description, intérêt et objectif

Dans l'espace client, il y a un onglet mastering qui reprends toute les commandes effectué, quel soit terminé ou en cours. Je peux voir leur informations spécifique et récupérer le master si terminée.

# Critères d'acceptation

- Je peux accéder à l'onglet mastering.
- Mes commandes s'affiche toutes et les états de celle-ci sont correct.
- Les informations liées à la commande sont correct.

## Validations fonctionnelles spécifiques à la US
- l'utilisateur peut recupere le son masterisé si la commande est fini
- les commande sont trié par date de la plus anciennes a la plus récente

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
dans l'espace admin , une page que pour les commandes

## Maquettes

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/09e5fb2e-36a3-4e86-9ffb-56f4c8979961)

# Dépendances techniques

## Prérequis
- la création de compte
- pouvoir se connecter
- bouton dashboard dans la page d'accueil
- création de l'espace client


## Utilisation de l'API
- http://localhost:3001/api/orders/ methode get
- http://localhost:3001/api/orders/download methode post


## Librairies

- vuetify
- date-fns

## Impact sur la DB
- lecture de la table Order (récupération de toutes les commandes)

# Découpage en tâches

- création d'un tableau dynamique qui contiendra les données de toutes les commandes
- creation de la table Order dans la db
- creation route API
- recuperation de toutes les donnée grace a la requete get
- rajout d'un bouton download dynamique en fonction du statu de la commande 
... 

## Estimation du temps de réalisation
- Story point : 40
## Auteur:
- Gaetan leplae
