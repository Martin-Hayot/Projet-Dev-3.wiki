# Description, intérêt et objectif

Dans la page principale, il y a différentes petites box qui sont toutes des genres de musiques différentes. Chacune d'elle est divisé en deux parties, une partie qui contient un bouton Play/Stop qui lance la musique avant le mastering et la deuxième partie qui contient un bouton Play/Stop qui lance la musique après le mastering. Chaque box est un genre de musique différents.

L'intérêt est que le client puisse se faire une idée du travail produit par l'entreprise et qu'il se fasse une idée sur la qualité du travail fournit. Et le fait qu'il y ait plusieurs genres de musiques différents permet d'élargir les clients potentiellement intéressés.

# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* Il y des box différentes, une pour un genre particulier
* Les boutons play et stop fonctionnent
* La lecture des morceaux fonctionne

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

Cette fonctionnalité est accessible pour tout utilisateur dans l'onglet à propos qui sert à présenter l'entreprise.

## Maquettes

<img width="491" alt="Capture d’écran 2023-03-08 à 16 03 29" src="https://user-images.githubusercontent.com/94972132/223748785-c316ef82-7070-4ed7-84f9-fd9bb08aea99.png">

# Dépendances techniques

## Prérequis

* Mise en place du squelette de base du site web
* Mise en place de la base de données pour le stockage éventuel des morceaux (à voir où l'on stocke ces morceaux)

## Utilisation de l'API

A définir

## Librairies

A définir

## Impact sur la DB

Si les morceaux utilisés pour ces démos sont stockées dans la DB, alors il faut prévoir une table qui permet de stocker ces morceaux. Sinon, pas d'impact sur la DB.

# Découpage en tâches

- Mise en forme des différentes boîtes pour chaque morceau
- Implémentation d'un lecteur de morceau
- Implémentation du bouton play et stop
- Mise en forme correct des différentes boîtes associées aux genres

3 à 4 heures d'apprentissage
9 à 12 heures d'implémentation

