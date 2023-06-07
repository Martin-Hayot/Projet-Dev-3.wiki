[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
  - L'administrateur se connecte avec un compte spéciale qui lui donne accès a un espace qui remplacera celui du client.
  - L'intérêt est d'avoir a un seul endroit toutes les commandes des clients ainsi que d'autres potentiels informations.


# Critères d'acceptation
  - Un bouton en haut a droite est bien visible
  - l'ergonomie de l'espace admin est simple tout comme l'espace client

## Validations fonctionnelles spécifiques à la US
  - Lors du clique sur le bouton, cela me redirige vers l'espace admin. 
  - Il n'y a que les comptes admin qui puisse y accéder
  - Toutes les commandes de tous les clients sont classées

## Validations génériques
  * La US est couverte par plusieurs tests unitaires, et tous les tests passent
  * Le taux de couverture de test de la US est de min 85 %
  * Le client a testé lui-même la US et l'a validée
  * Au moins un autre développeur a fait une "review de code"
  * Le code de la US est déployé sur la branche production
  * La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
  - Tout en haut a droite, il y a un bouton en permanence.

## Maquettes

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/32473ba0-b642-4ec5-a095-0be14ba0819b)

# Dépendances techniques

## Prérequis
- Page acceuil
- Login
- Bouton dashboard avec vérification de rôle
- Creation d'un utilisateur admin


## Utilisation de l'API
- http://localhost:3001/api/orders/admin method get
- http://localhost:3001/api/orders/admin/download methode post
- http://localhost:3001/api/orders/status/edit méthode put

## Librairies
- vuetify
- date-fns
- multer

## Impact sur la DB
récupération des données des commande en lecture dans la table Order
modification (Update) du status de la commande dans la table Order

# Découpage en tâches

- Créé nav bar verticale a gauche avec les différents lien de page 
- Création dynamique d'un tableau pour y mettre toutes les données des commandes reçus avec la requête GET
- creation d'un bouton logout en bas de la nav bar
... 

+ Estimation du temps de réalisation
20h
## Auteur
- Gaetan leplae