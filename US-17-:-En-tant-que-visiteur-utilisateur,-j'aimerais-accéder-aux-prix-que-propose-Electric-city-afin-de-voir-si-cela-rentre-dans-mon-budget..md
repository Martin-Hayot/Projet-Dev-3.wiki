
Les prix seront affichés et détaillés dans une page dédiée a cet effet.


# Description, intérêt et objectif

Une page page qui permet de voir les différents services que propose Electric city et le prix de chaque service. L'utilisateur pour liquer sur le service pour passer commande si il a déjà créer un compte client


# Critères d'acceptation

Mise en forme simple et efficace d'une page web contenant:
 1. Chaque service avec une description du service et le prix affilié.
 2. La possibilité de cliquer dessus.
 3. Une redirection vers la page de création de compte si l'utilisateur n'a pas de compte client.

## Validations fonctionnelles spécifiques à la US

Lorsque l'utilisateur clique sur l'onglet Client depuis la page d'accueil, une liste de services est proposée et l'utilisateur n'a qu'a choisir le service qu'il souhaite.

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
La page est accessible depuis la page principale en cliquant sur l'onglet Client

## Maquettes
<img width="310" alt="image" src="https://user-images.githubusercontent.com/116923453/223953674-2750e82d-7021-4e1d-b679-3b48ec60b9a8.png">
# Dépendances techniques

## Prérequis

Il faut que la route menant à la page Client soit déjà mise en place et que la page d'accueil avec le menu principal soit déjà faite ainsi que la page de création de compte. Il faut aussi des routes qui mènent vers la DB où sont stockées les informations sur les différents services.  

## Utilisation de l'API

Aucune

## Librairies

Aucune

## Impact sur la DB

La DB sera mise à jour en cas de commande

# Découpage en tâches

- Mise en place d'une route backend qui mène de la page principale à la page Client
- Mise en places de routes backend vers la DB en cas d'achat.
- Mise en place d'une route vers la page de création de compte client si l'utilisateur n'en a pas.

4 à 5 heures