[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
  - Sur la page d'accueil, il y a un menu qui reprend les différentes pages disponible sur le site. Sur chaque nom de page différente , lorsque l'on 
    appuie dessus cela nous redirige directement vers la page souhaité.
  - L'intérêt est d'avoir une vue d'ensemble du site ainsi que facilité l'accès aux différentes partie du site. 


# Critères d'acceptation
  - Les différents noms de pages se retrouve sur le menu
  - L'ergonomie est simple et bien agencé

## Validations fonctionnelles spécifiques à la US
  - Lors du clique sur un des noms de pages, cela redirige sur le nom de page souhaité. 

## Validations génériques
  * La US est couverte par plusieurs tests unitaires, et tous les tests passent
  * Le taux de couverture de test de la US est de min 85 %
  * Le client a testé lui-même la US et l'a validée
  * Au moins un autre développeur a fait une "review de code"
  * Le code de la US est déployé sur la branche production
  * La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
  - Directement sur la page d'accueil du site. Il y a tout en haut un menu.

## Maquettes

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/07c256f4-1018-498a-9739-0d72d80f1709)

# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]
- la page home 

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]
pas d'utilisation de l'api

## Librairies

[Librairies nécessaires pour l'implémentation de la US]
- Nuxt3 dans ce cas si Nuxtlink plus précisement

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]
aucun
# Découpage en tâches

- créé une nav barre qui contient le nom des différentes pages/endroit du site
- rendre cliquable chaque nom de page
- redirigé l'utilisateur au bon endroit suivant la page choisit
... 

+ Estimation du temps de réalisation
1h