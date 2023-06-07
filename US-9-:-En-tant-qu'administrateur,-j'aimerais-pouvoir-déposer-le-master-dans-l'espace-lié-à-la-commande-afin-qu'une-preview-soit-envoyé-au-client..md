# Description, intérêt et objectif

Dans l'espace admin, dans l'espace des commandes, si on clique sur une commande ça nous envoie sur la page correspondante de celle-ci et permet de déposer un fichier son qui sera directement envoyé dans l'espace client correspondant.

# Critères d'acceptation
- On peut déposer un fichier son dans l'endroit dédié.
- un bouton détails se trouve sur chaque commande;
- la page détails n'a que les détails de la commande spécifié

## Validations fonctionnelles spécifiques à la US
- Si on clique sur une commande, ça nous envoie sur la bonne page.
- Quand on clique sur le bouton submit, le mix est envoyé au bon client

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
dans l'espace admin dans la tableau commande, dans la colonne détails.

## Maquettes

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/75a0c3da-832a-40d7-a5ee-d1fd543fcd8e)
![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/93f97ebd-3804-45f2-b781-3adce88ce56b)



# Dépendances techniques

## Prérequis
- page accueil
- pouvoir se créé un compte
- pouvoir se connecter
- avoir modifier un utilisateur pour le rendre admin
- vérification du rôle de l'utilisateur lorsqu'on appuie sur le bouton dashboard
- espace admin
- page order dans l'espace client

## Utilisation de l'API
- http://localhost:3001/api/orders/details/ methode get
- http://localhost:3001/api/orders/admin/upload method put

## Librairies
- vuetify

## Impact sur la DB
- lecture de la table Order pour récupéré toutes les données des commandes
- modification de la colonne masteredFile dans la table Order , on modifie le path du fichier que viens de upload l'admin

# Découpage en tâches

- crée le bouton détails dans une nouvelle colonne détails dans le tableau des commandes
- créé une nouvelle page contenant toutes les informations de la commande 
- relié le bouton a la page pour naviguer 
- sur la nouvelle page créé un form pour sélectionner et envoyer un nouveau fichier
... 

+ Estimation du temps de réalisation
Story point : 40
## Auteur:
- Gaetan leplae