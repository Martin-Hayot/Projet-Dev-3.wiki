
Les prix sont affichés au moment de passer commande. Il existe trois type de mastering que le client peut choisir qui ont chacun un prix différent.


# Description, intérêt et objectif

Les prix seront visibles dans l'espace user où le client peut passer commande. Un formulaire s'affiche et le client choisit le type de mastering qu'il veut ainsi que d'autres informations relatives à la commande


# Critères d'acceptation

Mise en forme simple et efficace d'une page web contenant:
 1. Chaque service et le prix affilié.
 2. La possibilité de cliquer dessus.

## Validations fonctionnelles spécifiques à la US

Lorsque le client passe commande. Il peut choisir le service qu'il désir et celui-ci sera enregistré pour l'administrateur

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
Les prix sont visibles dans le formulaire de commande dans l'espace client.

## Maquettes
![Capture d’écran 2023-06-03 181656](https://github.com/Martin-Hayot/Projet-Dev-3/assets/116923453/bebaa9ad-8bb4-4fd1-8985-62b6b49e1591)


# Dépendances techniques

## Prérequis

L'espace client doit avoir été implémenté, la formulaire pour passer commande doit avoir été implémenté

## Utilisation de l'API

api/user/orders/order

## Librairies

Aucune

## Impact sur la DB

Aucun

# Découpage en tâches

création d'un bouton radio pour choisir les prix avec les prix affichés et le service qui leur est affilié

1 heure