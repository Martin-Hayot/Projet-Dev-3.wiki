# Description, intérêt et objectif

Lorsque qu'un client passe une commande sur le site, un mail de confirmation avec les informations encodées doit être envoyé au client pour confirmer que la commande a bien été transmise à l'entreprise.

L'intérêt ici est que le mail s'envoie après que la commande du client soit encodée dans la liste des commandes de l'entreprise. Cela permet d'avoir un retour chez le client qui se verra notifié que la démarche de son côté est correctement faite.

# Critères d'acceptation

* Le serveur backend encode correctement les données dans le mail
* Le serveur envoie correctement le mail à la bonne adresse
* Le client reçoit correctement le mail dans sa boîte

## Validations fonctionnelles spécifiques à la US

* Lorsque le client valide sa commande sur le site : 
   - Si tout va bien, il reçoit son mail dans les 5 minutes suivant l'enregistrement de la commande
   - Si il y a un problème avec le serveur, un mail est directement envoyé au client disant de réessayer ultérieurement
   - Si au bout de 5 minutes aucun mail n'est reçu, un mail est envoyé pour dire qu'il y a eu un problème et qu'il est préférable d'appeler si la commande est bien reçue par l'entreprise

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

Cette fonctionnalité est utilisé après qu'un client ait validé sa commande sur le site. C'est-à-dire après qu'il ait appuyer sur un bouton de validation et ce sans erreur.

## Maquettes

<img width="401" alt="Capture d’écran 2023-03-08 à 15 23 03" src="https://user-images.githubusercontent.com/94972132/223737945-3018215b-1977-4ca0-af9b-8eca9154793a.png">

# Dépendances techniques

## Prérequis

* L'espace client doit être en place
* Le formulaire de commande
* L'envoie du formulaire de commande au serveur

## Utilisation de l'API

A définir

## Librairies

A définir

## Impact sur la DB

A priori pas besoin de lecture de DB vu que l'envoie du mail se fait au moment de l'enregistrement de la commande.

# Découpage en tâches

- Récupération des données d'une commande
- Mise en forme des données pour qu'elles soient prêtes à être mise en mail
- Mise en forme du mail
- Envoi du mail

2h à 2h30 d'apprentissage

Prévoir environ 8h d'implémentation maximum

