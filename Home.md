# Dev Web - Groupe 09 - Projet du site web d'Electric city

## Membres du groupe

Nom | Pseudo Github | US décrite  | US vérifiée
--- | ------------- | ----------  | -----------
Martin Hayot | Martin-Hayot | [Lien US](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-20-:-En-tant-que-client,-j'aimerais-pouvoir-prendre-rendez-vous-avec-Electric-city-afin-de-participer-et-donner-mon-feedback-en-personne.) 
Gaetan Leplae | Gaetan2002 | [Lien US](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-6-:-En-tant-que-client,-j'aimerais-pouvoir-commander-un-mastering-afin-que-ma-musique-soit-masterisé.) 
Basil Huwart | bahuwart | [Lien US](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-11-:-En-tant-qu'administrateur,-j'aimerais-avoir-acc%C3%A8s-aux-messages-de-mes-visiteurs-afin-de-connaitre-leurs-questions-et-leurs-besoins.)  | [Lien US](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G09/Documents%20partages/G09%20-%20Ev%C3%A9nements/US%20v%C3%A9rifi%C3%A9e/[Analyse_US_PERSO_Martin_Hayot.xlsx](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G09/Documents%20partages/G09%20-%20Ev%C3%A9nements/US%20v%C3%A9rifi%C3%A9e/Analyse_US_PERSO_Martin_Hayot.xlsx?d=wdfc779aeae784ac280c4ef690a57bd30&csf=1&web=1&e=mgGoqD)?d=wdfc779aeae784ac280c4ef690a57bd30&csf=1&web=1&e=mgGoqD)
Antoine Geonet | he202020 | [Lien US](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-16-:-En-tant-que-client,-j'aimerais-recevoir-un-mail-de-validation-lorsque-je-passe-une-commande-afin-de-m'avertir-que-ma-commande-a-bien-%C3%A9t%C3%A9-enregistr%C3%A9e-et-envoy%C3%A9e.)


## Description du projet

Monsieur Guerry souhaite faire la refonte du site d'Electric city. Actuellement, leur site présente le studio d'Electric city. Il permet de développer leur visibilité sur internet, ainsi que de les contacter plus facilement.

Dans le cadre de ce projet, à la demande de Mr Guerry, nous allons améliorer l'ergonomie et le design du site ainsi que rajouter et mettre à jour le contenu. Ensuite, il s'agira de développer une interface entre Electric city et ses clients pour pouvoir interagir entre eux directement depuis le site.

Cet interface se présentera sous forme d'espace client et d'espace admin : 
- L'espace client sera une page accessible si connecté/inscrit au site. Il pourra grâce à cet espace : 
  - Commander des masters
  - Voir ses commandes et accéder aux détails de celles-ci
  - Prendre rendez-vous grâce à un agenda
  - Accéder aux informations de son compte et les supprimer
- L'espace admin sera une page accessible si connecté avec un compte admin. Il pourra grâce à cet espace : 
  - Voir les commandes des clients et les informations relatives à celles-ci
  - voir les rendez-vous
  - voir les statistiques relatives au site
  - déposer le mix d'une commande

Les concurrents, qui sont les autres studio de mastering, ne proposent que leur services et travaillent généralement par mails avec leur client. Voici la plus grosse différence avec ce projet car nous voulons pouvoir faciliter l'interaction en créant un espace client et admin. 

Des notifications par mail seront envoyé pour notifier de chaque étape d'une commande pour le client et l'administrateur lié à la commande.

## Technologies choisies

* Backend : Nodejs / Express js
* Frontend : Vuejs / Nuxt 3
* Gestion du temps : Clockify
* Planning : Trello
* DB : Postgres SQL / Prisma
* Design : Tailwind css / Figma / Vuetify 3

## Site du projet

[Accès au site du projet](https://url_to_fill)

## Liens vers les outils

* [Gestionnaire de tâches](https://trello.com/b/Ehl0TXaV/suivi-des-us-et-t%C3%A2ches)
* [Gestionnaire de temps](https://app.clockify.me/dashboard)
* [Vidéo de présentation du projet final](https://url_to_fill)
* ... 

# Organisation du groupe

Nous avons créé un serveur discord où nous mettons en commun chaque ressources et information que nous trouvons. Nous utilisons aussi plusieurs canaux de discussions. Les réunions sont décidés à l'avance, Cependant, le jour peut-être différent chaque semaine car nous faisons en fonction des disponibilités.
Les réunions avec le client sont décidés toutes les deux semaines selon les disponibilités. Celles-ci servent à montrer l'avancement du projet pour récupérer des commentaires constructifs du client.

# Outils utilisés

## Git 

Lors de ce projet, nous allons utiliser l'outil git. Cet outil va nous permettre de définir un cadre de travail solide.
Voici les différentes branches de notre projet : 
- master/main : branche destiné à la production/déploiement.
- hotfixes : branche destiné à réparer rapidement les bugs de la branche master.
- release : branche destiné à préparer et rendre stable une nouvelle version du projet.
- develop : branche de travail peu stable où l'on envoie les features terminé.
- feature : branche pour travailler séparément sur les différentes features.

## Gestionnaire de tâches

Nous utilisons Trello et discord pour nous organiser. Trello pour le suivi des tâches, leur avancement et leur affectation. Discord pour nous coordonner et organiser nos réunions. Nous utilisons aussi clockify pour mesurer le temps consacré au projet.
