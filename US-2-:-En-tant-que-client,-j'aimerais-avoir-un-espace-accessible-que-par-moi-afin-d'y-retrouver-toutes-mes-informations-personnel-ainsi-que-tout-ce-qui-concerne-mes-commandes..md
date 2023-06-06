[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
  - Sur la page principale lorsque l'utilisateur est connecter, il a accès au dashboard (espace client) qui lui contient les informations du profile, les 
    commandes ect... 
  - Interet: permettre aux client d'accéder aux différente fonctionnalité du site réservé qu'aux utilisateurs inscrit.

# Critères d'acceptation
  - espace garde les habitudes des client aux niveau ui/ux
  - L'ergonomie est simple et bien agencé

## Validations fonctionnelles spécifiques à la US
  - Un menu de navigation permettant de changer de pages en lien avec l espace client 
  - possibilité de se deconnecter 
  - possibilité de retour a la page d'acceuil 

## Validations génériques
  * La US est couverte par plusieurs tests unitaires, et tous les tests passent
  * Le taux de couverture de test de la US est de min 85 %
  * Le client a testé lui-même la US et l'a validée
  * Au moins un autre développeur a fait une "review de code"
  * Le code de la US est déployé sur la branche production
  * La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
  - Bouton pour y accéder en haut a droite 
  - dans l'espace nav bar a gauche tout le long

## Maquettes

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/c45b87cc-aaa9-4310-bea9-39e0ca9f1086)

# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]
- la page home 
- login

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]
"http://localhost:3001/api/orders/" method GET
"http://localhost:3001/api/profile/" method GET

## Librairies

[Librairies nécessaires pour l'implémentation de la US]
- vuetify
- "vee-validate"
- date-fns

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]
- pour l'historique des commandes requête get pour la lecture de données dans la db
- méthode get pour le profile , récupération des données utilisateur dans la db
- méthode put pour update des données dans la db (information compte utilisateur)
# Découpage en tâches

- créer une nav bar verticale qui contient les différents lien vers les différentes pages de l'espace client
- récupération des donnée utilisateur pour l'afficher en permanence dans la nav bar qui est connecter
- création des différentes pages (orders,profile,appointment)
- création d'un bouton logout dans le bas de la nav bare
... 

+ Estimation du temps de réalisation
15h
## Auteur:
- gaetan leplae