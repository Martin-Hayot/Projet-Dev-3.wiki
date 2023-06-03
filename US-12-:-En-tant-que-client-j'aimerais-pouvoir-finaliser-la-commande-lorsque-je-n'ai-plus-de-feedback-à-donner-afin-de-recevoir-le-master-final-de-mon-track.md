# Description, intérêt et objectif

Une fois que le client est satisfait du résultat des tracks reçues par l'entreprise, il peut les valider dans l'espace client pour pouvoir ensuite recevoir les fichiers audio.

L'intérêt est juste de permettre au client de mettre une ultime validation pour finaliser sa commande.

# Critères d'acceptation

* Un bouton de validation dans l'onglet des preview
* La capacité de pouvoir télécharger sa piste audio
* l'unicité de l'accès au téléchargement de la piste audio

## Validations fonctionnelles spécifiques à la US

* Un client qui a reçu des tracks temporaires peut appuyer sur un bouton de validation pour confirmer qu'il est satisfait du résultat
* Il devra par contre être en ordre au niveau des paiements en parallèle si il veut que les fichiers audios soit envoyés sur son espace client : 
- Cela veut donc dire que ce bouton de validation détermine uniquement que le client est satisfait du résultat et le paiement lui débloquera l'envoi des fichiers

## Validations génériques

que seul le client puisse pouvoir télécharger sa piste audio grâce à un système d'authetification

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

Cette fonctionnalité se trouve dans l'onglet client là où les produits temporaires reçus par le client se trouvent.

## Maquettes

<img width="299" alt="Capture d’écran 2023-03-08 à 20 32 51" src="https://user-images.githubusercontent.com/94972132/223824866-ed2944b8-aac4-4060-9ddd-00ea1798c256.png">

# Dépendances techniques

## Prérequis

* La mise en place de l'onglet espace client
* Le traitement des commandes en backend (en db aussi)

## Utilisation de l'API

- l'endpoint api/user/orders/download

## Librairies

multer pour le téléchargement

## Impact sur la DB

le status de la commande passe de en cours à livrée

# Découpage en tâches

- Mise en place de la route backend qui permet de valider une commande
- Mise en place de la route backend qui permet de télécharger la piste audio
- Mise en forme du bouton de validation

1h d'apprentissage

3 à 4 heures d'implémentation

