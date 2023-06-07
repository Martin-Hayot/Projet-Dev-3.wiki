
# Description, intérêt et objectif
  - Dans la page d'accueil il y a un bouton s'inscrire et qui vous demandera votre nom , prénom, adresse email et mot de passe.
  - L'intérêt est de savoir qui est connecté et a pour but de donné au utilisateur inscrit plus de fonctionnalité et ainsi ne plus être restreint


# Critères d'acceptation
  - Un bouton S'inscrire se trouve en haut a droite et juste a coté un bouton se connecter 
  - Les bouton sont bien visible par l'utilisateur 

## Validations fonctionnelles spécifiques à la US
  - Lors du clique sur le bouton s'inscrire, cela me redirige vers la page d'inscription. 
  - Lors du clique sur le bouton se connecter, cela me redirige vers la page de connexion. 
  - Apres avoir créé un compte je sais me connecter a se compte.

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

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/9839172a-f011-4e6b-b548-9a09fe832976)

# Dépendances techniques

## Prérequis
- Page acceuil
- db en place 


## Utilisation de l'API
- hhttp://localhost:3001/api/auth/signup methode post
- http://localhost:3001/api/auth/login methode post

## Librairies
- vuetify
- jwtwebtoken
- bcrypt

## Impact sur la DB
creation d'un nouvelle utilisateur, envoie des nouvelles données dans la table User
Lors du login, lecture de la table User et modification du accesToken dans cette même table si utilisateur trouvé et password correct

# Découpage en tâches

- création des bouton s'inscrire et se connecter
- création de la table User dans la db
- création d'une fonction qui génère des accesToken
- creation de la route API
- création des requêtes frontend
... 

+ Estimation du temps de réalisation
25h
## Auteur
- Martin Hayot