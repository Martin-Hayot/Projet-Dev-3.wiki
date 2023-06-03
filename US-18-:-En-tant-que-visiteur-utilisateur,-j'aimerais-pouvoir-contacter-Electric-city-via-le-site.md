Une page de contact comprenant un formulaire sera disponible sur le site pour contacter Electric city.


# Description, intérêt et objectif

Une page page qui permet de contacter et poser des questions directement à Electric city via un formulaire


# Critères d'acceptation

Mise en forme simple et efficace d'une page web contenant:
 1. Un formulaire avec le type de question que l'utilisateur veux poser.
 2. Une zone texte où l'utilisateur peut écrire sa question.
 3. Une zone texte où l'utilisateur doit écrire son email si electric city veut leur répondre
 4. Un bouton pour confirmer l'envoie du formulaire.
 5. Un pop-up qui confirme que le message à bien été envoyé

## Validations fonctionnelles spécifiques à la US

Lorsque l'utilisateur clique sur contact, il est redirigé vers une page avec un formulaire qui lui propose le choix du type de question, un espace texte pour écrire la question et un bouton pour valider sa question. Lorsque le formulaire est validé, un pop-up va indiquer à l'utilisateur que le message a bien été envoyé. 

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
La page est accessible depuis la page principale en cliquant sur le mot-clé contact qui envoie l'utilisateur sur la page contact

## Maquettes

<img width="444" alt="image" src="https://user-images.githubusercontent.com/116923453/223954615-9918d54e-4ab1-4704-af03-335eb0369912.png">

## Prérequis

Il faut que la route menant à la page contact soit déjà mise en place et que la page d'accueil avec le menu principal soit déjà faite ainsi que la route entre la db et la page contact qui sauvegarde les questions des utilisateurs.  

## Utilisation de l'API

endpoint /api/messages/

## Librairies

Aucune

## Impact sur la DB

La DB sera mise à jour en cas de question dans la table Messages

# Découpage en tâches

- Mise en place d'une route backend qui mène de la page principale à la page contact
- Mise en places de routes backend vers la DB en cas de question.

3 à 4 heures