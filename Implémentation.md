# Qualité du code

Nous avons utilisé VSCode comme éditeur de code. Nous avons chacun utilisé des outils de linting différents mais nous avons décidés de règles de codage similaires. Nous avons tous codé en CamelCase pour ce projet.
# Bilan global de la réalisation

Nous avons rencontré pas mal de difficulté à cause de Nuxt 3 qui est une technologie très récente. Nous avons dû faire du hybrid rendering en fonction des routes (SSR ou SPA) en fonction des besoins techniques. Nuxt 3 n'a pas encore une documentation complète et claire ce qui à freiner certain aspect du développement, par exemple: l'implémentation de modules et plugin. Nous avons aussi rencontré des problèmes lors de l'implémentation de vuetify car nous utilisions déjà Tailwind css, ce qui a créé des conflits de classes. Martin à réussi toutefois à l'implémenter en modifiant le fichier de configuration tailwind css pour ajouter un mot clé (tw-) devant chaque classe tailwind. Express js à été un très bon choix, nous l'avons tous adoré pour sa simplicité, sa stabilité ainsi que sa documentation et sa popularité(ce qui facilite le troubleshooting). Vue 3 nous a aussi charmé par sa puissance et sa réactivité.
Vuetify 3 n'a pas été à la hauteur aussi à cause du fait qu'elle était trop récente. En effet, la documentation n'est pas encore complètes, beaucoup d'api pour les composants n'ont pas encore de description ([example](https://vuetifyjs.com/en/api/v-form/)). Certain composant n'étant même pas encore porté sur la version 3 (comme le Calendar pour la us de martin).

## Historique des fonctionnalités
- Login
- Signup
- Route Error handling
- Login & Signup error handling
- Espace client
- Espace admin
- prendre des rdv
- prendre des commandes
- modifier son profil
- contacter admin via formulaire
- téléchargement de fichier
- upload de fichier
- Intégration api google maps
- Intégration api spotify

# MVP

- Création d'un frontend sommaire de la page d'accueil et des routes du Header.
- Concertation avec le clients sur les choix esthétiques et adaptations en fonction de ceux-ci.

# Sprint 1

- Création d'une page de login.
- Mise en place de la page contact.

# Sprint 2

- Création des pages signup et signin.

## Sprint 3

- Mise en place des différents chemins endpoints grâce à une API express.
- Simulation de réception et affichage de données grâce à du hardcoding.

# Sprint 4

- Création d'une base de données PostreSQL avec Figma comme ORM
- Mise en place de l'espace Admin et Client.

# Sprint 5

- Ajout de fonctionnalités dans l'espace Client et Admin.
- Testing des fonctionnalités

# Sprint 6

- déploiement


## Historique de conception

Changements de technologies du au choix du client. Celui-ci étant à cheval sur le SEO. Il voulait un site avec un bon référencement naturelle. Des changements sont aussi intervenu dans le but d'implémenter des nouvelles technologies comme tailwindCSS par exemple ou pour orienter le style que le site devait avoir.

## Bugs résiduels / dette technique

Problème de comptabilité de vue3 avec d'autres technologie du à la nouveauté de cette technologie

# Bilan des implémentations individuelles d'US

## Bilan Basil Huwart

J'ai réalisé la page contact et le formulaire qui permet au visiteur d'envoyer des messages à Electric city qui reçoit ces messages dans l'espace admin. J'ai aussi réalisé la page display dans l'espace admin qui affiche ces messages et permet de les trier en fonction de la date et de l'envoyeur.
Cette US était globalement simple et c'est pourquoi j'ai décidé de en faire un peu plus. Le plus compliqué était les routes backend et les demandes à l'api avec laquelle j'ai eux quelques soucis mais dans l'ensemble la difficulté était abordable. J'ai réalisé 2 pages frontend pour cette US ainsi que 3 routes backend. J'ai rajouté une fonctionnalité qui permet de supprimer les messages reçus. Donc cette US se compose en fait de l'US 11 et 18 ainsi qu'une fonctionnalité qui n'est pas dans les US et qui consiste à pouvoir supprimer les messages.

## Bilan Gaëtan Leplae

Mon us perso étais la fonctionnalité première de notre site, elle consistait a pouvoir faire des commandes. Au premier abord, je trouvais déjà cela difficile car il y a des fichier qui sont envoyer et les données qui doivent être stocker dans la db. J'ai pris beaucoup de temps non seulement pour le frontend pour avoir quelque chose de minimum présentable , clair et facile d'utilisation mais surtout au niveau du backend qui m'a causé pas mal de problème . Le principale problème a été de géré l'envoie de fichier mais aura été résolu grâce a la librairie multer. Ensuite une fois le fichier en notre possession il a fallu que je stocke les fichiers quelque part , ducoup j'ai créé temporairement des dossiers de destination pour les fichiers car on ne stocke pas les fichiers dans la db , plus tard lors du déploiement du site , ces destination seront remplace par une destination dans un cloud. Pour pouvoir par la suite accéder a ces fichier et les télécharger j ai du générer des noms de fichier unique pour éviter tout problème d'unicité de nom de fichier mais bien évidement tout en gardant l'extension du fichier d'origine.

[LIEN US PERSO](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-6-:-En-tant-que-client,-j'aimerais-pouvoir-commander-un-mastering-afin-que-ma-musique-soit-masterisé.)

## Bilan Martin Hayot

Ma us consistait à créer un calendrier où on pouvait prendre des rendez-vous avec le client. C'était plus compliquer que prévu car j'ai du créer moi même sans utiliser de librairie externe. Je suis content du résultat mais une des améliorations serait que l'admin puisse décider quels jours sont disponibles.
Le plus compliqué était la logique de calendrier et la disposition des dates. Par exemple pour savoir si dans la semaine il y a des jours du mois précédents ou le mois prochain. De bien gérer si les dates sont disponibles ou si elles sont pas prises et changer le style en fonction. Il y a pas mal de logique qui en découle ce qui fait qu'a la fin on peut s'y perdre. J'ai fait 4 endpoint pour cet us et les fonctionnalité autours de celle-ci.

[lien us perso](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-20-:-En-tant-que-client,-j'aimerais-pouvoir-prendre-rendez-vous-avec-Electric-city-afin-de-participer-et-donner-mon-feedback-en-personne.)

## Bilan Antoine Geonet

Cette us n'était pas compliquée techniquement mais m'a quand même appris des nouvelles choses. Une des principale fonctionnalité que j'ai découvert était l'envoie de mail. Je n'avais jamais auparavant fait un système d'envoi de mail automatisé.

Il y a toujours des améliorations possibles et je pense notamment qu'un popup avec peut-être un peu plus de détail serait mieux pour l'utilisation d'un client. Par exemple mettre un lien cliquable qui permet de renvoyer un mail si jamais le client ne l'a pas reçu.

[LIEN US PERSO](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-26-:-En-tant-que-client,-j'aimerais-recevoir-un-mail-de-validation-lorsque-je-passe-une-commande-afin-de-m'avertir-que-ma-commande-a-bien-%C3%A9t%C3%A9-enregistr%C3%A9e-et-envoy%C3%A9e.)
