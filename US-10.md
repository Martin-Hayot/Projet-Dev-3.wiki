[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
  - Dans la page Contact, il y a un interface qui permet de contacter Electric city sans devoir passer par sa boite mail personnelle.
  - L'intérêt est de pouvoir contacter facilement Electric city qui dispose d'une boite mail dans son espace perso avec toutes les demandes et questions des visiteurs. 


# Critères d'acceptation
  - La page Concact est convenablement configurée avec un interface qui permet d'envoyer des messages.
  - L'administrateur dispose d'un espace où il reçoit les messages des différents client.

## Validations fonctionnelles spécifiques à la US
  - Les messages s'envoient convenablement.
  - L'administrateur reçois les messages.

## Validations génériques
  * La US est couverte par plusieurs tests unitaires, et tous les tests passent
  * Le taux de couverture de test de la US est de min 85 %
  * Le client a testé lui-même la US et l'a validée
  * Au moins un autre développeur a fait une "review de code"
  * Le code de la US est déployé sur la branche production
  * La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
  - Dans la page Contact
  - Dans l'espace Administrateur

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques
   - la capacité du backend d'aller chercher et de mettre à jour les informations de la base de données.

## Prérequis

  - l'espace admin.
  - la page contact.

## Utilisation de l'API

- endpoint contact
- endpoint display

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

utilisation de la DB en écriture et en lecture sur la table Messages

# Découpage en tâches

- créer la table Messages dans la db
- créer la page Contact avec le formulaire
- créer la route qui permet d'ajouter des informations dans la DB grâce au formulaire de la page Contact
- créer l'espace admin
- créer la route qui permet d'afficher les informations de la DB dans l'espace admin
... 

+ Estimation du temps de réalisation
10 h