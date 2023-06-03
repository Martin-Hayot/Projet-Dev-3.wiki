# Description, intérêt et objectif

Dans l'espace client, il y a un onglet rendez-vous qui m'envoie sur le calendrier. Je peux y voir les dates disponibles et je peux choisir le nombre de track que je veux dans la limite qu'un track prends environ 1h15.


# Critères d'acceptation

- Je peux accéder à la section rendez-vous.
- Je peux voir les dates disponible
- Pour chaque date, en prenant en compte qu'un master dure environ 1h15, je peux choisir un nombre adéquat de morceaux à masteriser en fonction du temps disponible.
- Je peux voir le prix final et finaliser le rendez-vous.
- Le rendez-vous est bien accepté et est visible dans l'espace admin et l'espace client correspondant.

## Validations fonctionnelles spécifiques à la US

- On ne peut que cliquer sur les dates qui ne sont pas encore passées.
- Quand on clique sur le bouton comfirm cela envoie bien une requête qui contient les informations du user et de la date sélectionné.
- Quand on clique sur une date c'est bien celle-ci qui est selectionné.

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
Pour y accéder, il faut être connecté. On y accède depuis l'espace client, dans l'onglet rendez-vous (appointments).

## Maquettes

![Capture d’écran 2023-06-03 183151](https://github.com/Martin-Hayot/Projet-Dev-3/assets/116923453/a3b0136a-c483-4bdf-a69a-515f1495c08c)


# Dépendances techniques

## Prérequis

- espace utilisateur

## Utilisation de l'API

Endpoint utilisé : POST /api/agenda/appointments --> Permet de stocker un nouveau rdv dans la db

## Librairies

Aucune tout est fait en vue et le composant est rendu côté client.

## Impact sur la DB

Utilisation de la db en lecture et en écriture de la table Agenda qui contient la liste de tout les meetings et qui référence le user qui à fait la demande.

# Découpage en tâches

1. créer la page appointment dans l'espace user
2. créer le calendrier en frontend dans la page appointment
3. créer la route backend qui envoie les dates déjà prises au frontend
4. permettre au client de choisir sa date grâce au frontend
5. envoyer les données du rdv au backend.


+ Estimation du temps de réalisation

10h
