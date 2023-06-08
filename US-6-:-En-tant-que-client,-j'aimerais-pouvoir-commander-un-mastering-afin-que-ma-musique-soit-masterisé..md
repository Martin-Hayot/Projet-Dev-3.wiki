

# Description, intérêt et objectif
  - Dans l'espace client il y a la un espace spécial juste pour l'historique des commandes dans lequel se trouve également en haut a droite un bouton 
    pour commander. Une fois qu' on appuie sur le bouton cela nous ouvre une autre page spéciale pour commander.
  - Cela a pour but de permettre aux client de commander des sons masterisé et donc vendre les services d'Electric city.
  


# Critères d'acceptation
  - Une page dédié aux commandes est créé dans l'espace client
  - Un bouton accédant a la page se trouve dans l'espace commande du client


## Validations fonctionnelles spécifiques à la US
  - Les données rentrées dans le formulaire sont bien envoyé et stocker
  - Le formulaire ne peut pas être envoyer si un champs est manquant , tout est requis.

## Validations génériques
  * La US est couverte par plusieurs tests fonctionnels, et tous les tests passent
  * Le taux de couverture de test de la US est de min 85 %
  * Le client a testé lui-même la US et l'a validée
  * Au moins un autre développeur a fait une "review de code"
  * Le code de la US est déployé sur la branche production
  * La documentation de la US est réalisée

# Apparence / Layout


## Emplacement
  - Dans une nouvelle page 
  - Accessible depuis l'espace client (commande)

## Maquettes



![US PERSO1](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/ce557f31-7475-49af-beaf-db7b1df1c6be)


# Dépendances techniques
   - la capacité du backend d'aller chercher et de mettre à jour les informations de la base de données.

## Prérequis

  - l'espace client
  - l'espace commande dans l'espace client.
  - login user pour pouvoir y accédé

## Utilisation de l'API

- endpoint http://localhost:3001/api/orders/order" methode POST
- endpoint "http://localhost:3001/api/auth/authenticate" method GET

## Librairies

Librairies nécessaires pour l'implémentation de la US:
  - express
  - multer
  - jsonwebtoken
  - prisma

## Impact sur la DB

  - Utilisation de la db d'abord en lecture pour trouver l'id de l'utilisateur qui fait la commande. Une fois trouver, utilisation de la db en ecriture 
    avec les données de la commande récemment introduites

# Découpage en tâches

- création du bouton dans l'espace client commande
- création d'une page avec le formulaire
- redirection sur la page pour faire une commande grâce au bouton
- création table et colonne dans la db pour les données récupérées via le formulaire 
- création de la route API
- création de la route coté serveur
- création de la requête fetch coté client


+ Estimation du temps de réalisation
10 h

# Testing
Lien vers l'US dont j ai fait les testings [LIEN US](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-4-:-En-tant-que-client,-j'aimerais-pouvoir-me-créer-un-compte-afin-d'accéder-a-toutes-les-fonctionnalités.)

