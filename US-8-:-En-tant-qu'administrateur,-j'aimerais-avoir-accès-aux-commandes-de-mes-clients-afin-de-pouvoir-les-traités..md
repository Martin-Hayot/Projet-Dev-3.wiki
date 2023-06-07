# Description, intérêt et objectif

L'administrateur doit se connecter avec un compte utilisateurs pour accéder à l'espace administrateur. Dans cet espace, il y a l'onglet commande qui permette de traiter les commandes.
Chaque commande a un état (pas en cours, en cours, terminé).

# Critères d'acceptation

- On peut se connecter en tant qu'admin et avoir les droits adéquat.
- il y a un bouton qui permette d'aller dans l'espace admin.
- On peut cliquer sur l'onglet commandes et ça nous envoie à la page des commandes client.
- Les commandes client sont trié par date ordre croissant(ancien a nouveau).
- Si on clique sur une commande on est envoyé sur la page de la commande et elle contient toutes les informations.

## Validations fonctionnelles spécifiques à la US
- lorsqu'un compte admin se connecte le bouton dashboard le renvoie dans l'espace admin et pas dans l'espace client
- je peux changer l'état des commandes des clients
- je peux envoyer le fichier final au client a la commande correspondante
- je peux télécharger le fichier original que le client a envoyé pour tel commande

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
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

## Maquettes

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/edd5e3d0-6c66-475c-b52c-2bd9fcdd886b)
![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/077c5bae-281e-4f87-b54a-3bb457b5f833)


# Dépendances techniques

## Prérequis

- page accueil
- pouvoir se créé un compte
- pouvoir se connecter
- avoir modifier un utilisateur pour le rendre admin
- vérification du rôle de l'utilisateur lorsqu'on appuie sur le bouton dashboard
- espace admin

## Utilisation de l'API
- http://localhost:3001/api/orders/admin methode get
- http://localhost:3001/api/orders/status/edit method put
- http://localhost:3001/api/orders/admin/download methode post

## Librairies

- vuetify
- date-fns

## Impact sur la DB
- lecture de la table Order pour récupérer toutes les commandes
- modification de la colonne status dans la table Order
# Découpage en tâches

- création d'un tableau dynamique qui contiendra toutes les données des commandes
- creation route
- creation bouton doawnload pour telecharger le fichier original du client
- creation bouton qui change le statu de la commande
- creation bouton detail pour acceder a tous les details de cette commande
- creation d'un nouvelle page detail qui en pkus d'avoir tous les details de la commande, permet aussi d'envoyer le fichier final au client
... 

+ Estimation du temps de réalisation
20h

## Auteur:
- Gaetan Leplae
