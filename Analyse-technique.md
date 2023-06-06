# Architecture 

## Schéma d'architecture

![Architecture_dev3_2023 drawio](https://github.com/Martin-Hayot/Projet-Dev-3/assets/94972132/914f9f30-b506-4171-a19b-28f5463848d9)

## Explication du schéma d'architecture

Un visiteur peut se connecter s'il a accès à internet et à un browser que soit sur mobile ou ordinateur. Il peut faire une recherche et trouver le site web d'Electric city. Nous avons deux serveur, un serveur API et le serveur backend. Le serveur API contient une api qui permet de récupérer, ajouter, modifier, supprimer des données de la db ainsi que de s'occuper des tâches plus lourde afin que le site soit toujours rapide côté client. Le serveur backend contient la base de données ainsi que les ressources pour le site en lui-même.

# Backend 

# Pourquoi Node.js ?

Node.js est une plateforme logicielle très populaire dans le monde du développement. Node.js ne possède pas de code bloquant et la plupart du code est appelé avec des callbacks.

### Avantages de Node.js : 

* L'utilisation de Javascript en Frontend et Backend, permet de partager du code entre les deux si nécessaire et d'éviter les erreurs de compatibilité. On évite des erreurs potentielles notamment du fait que JSON soit natif au Javascript
* Node.js possède une grande capacité à gérer un grand nombre de requêtes/connexions, notamment persistantes.
* Il est efficace pour le transfert de gros fichiers.
* Il possède un grand choix de modules.
* Il possède aussi un grand choix d'ORMs.
* Et enfin avantage non négligeable pour des débutants, il dispose d'une large communauté d'utilisateurs et il est facile de trouver des informations et des ressources pour développer en Node.js.

### Désavantages de Node.js :

Tout d'abord les désavantages de Node.js ne nous impact pas trop dans notre projet car:

* La difficulté de "scalability", est seulement limitante pour l'utilisation sur des projets de grande envergure.
* la mauvaise efficacité de Node.js pour des tâches impliquant beaucoup de calculs ne nous contraint pas du fait de la petite taille de notre projet.
* la difficulté de lecture des fichiers ne nous impacte pas non plus car nous n'en lirons pas.

## Express.js
De plus nous utilisons le framework Express.js de Node.js. Nous avons choisi Express.js car nous l'avions vu lors d'un workshop, ce qui nous donnait l'avantage de ne pas partir de 0. Aussi Express.js est très réputé pour sa simplicité et sa facilité d'utilisation, ce qui nous aide nous en tant que débutant. Cela se couple avec sa large communauté et la facilité pour trouver de l'aide quand nous faisons face à un problème ou quand on se pose des questions.

Express a le défaut d'être minimaliste et pas forcément le plus rapide mais cela ne nous gêne pas dans notre projet.


# Autres options : 

1. Django

Il est vrai que Django possèdes de gros avantages comme ses nombreuses fonctionnalités déjà implémentéés, la sécurité et sa "scalability". Mais nous avons décidé de ne pas le choisir pour les raisons suivantes:

* d'abord, il est écrit en Python. Certes le python est un langage que nous maîtrisons et qui est réputé à juste titre pour son accessibilité et sa facilité d'utilisation, mais le fait d'avoir un langage différent coté frontend et backend augmente la possibilité d'erreurs de compatibilité.
* Ensuite, La philosophie "batteries included" peut entraîner un code lourd qui utilise beaucoup de ressources et de temps du server, ce qui peut être problématique pour les petites applications web.
* Enfin, le besoin de "scalability" n'est pas nécessaire dans notre projet vu la petite taille de notre site et sa relative petite chance d'être encore agrandi.

2. PHP

Une autre alternative sérieuse est PHP.

PHP est un langage qui seul peut déjà être utilisé coté backend avec des packages comme WAMP qui permette de mettre un site sur pied très facilement et très rapidement. Aussi PHP, avec un framework comme symfonie, permet d'avoir un code bien organisé, facilement compréhensible et flexible. De plus, PHP est reconnu pour sa réutilisabilité, ses modules de connexion http et au base de données inclus nativement et sa rapidité pour charger des pages.

Malgré ces nombreux avantages, PHP a le gros défaut d'être un langage qu'aucun de nous ne maîtrise et donc se lancer dans l'apprentissage de PHP ralentirait le début de notre projet. Il a aussi des problèmes notamment du à sa syntaxe qui est très permissive mais qui du coup peut entrainer facilement des failles de sécurité.


2. Organisation du code

- Le dossier server contient tous les fichiers nécessaire pour faire tourner le backend
  - Le dossier routes contient les différents endpoint de l'app
  - Le dossier prisma contient les modèles de la base de données
  - Le dossier middelware les fonctions pour vérifier les droits de l'utilisateur et l'identifier
- Le dossier client contient toutes ressources nécessaires pour faire fonctionner le frontend

3. Fonctionnement

Le backend écoute sur un certain port. Si une requête est réceptionnée, on parcourt le fichier "server.js" à la recherche de l'endpoint. Si rien n'est trouvé, une erreur est renvoyée. Dans le cas contraire, le back end va ensuite remonter vers le fichier de traitement de l'endpoint (stocké dans le dossier "routes"). Une fois cela fait, le traitement sera exécuté (demande de datas de la DB, changement d'états …) puis une réponse sera renvoyée sous format Json.

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

Toutes les routes du serveur backend commence par '/api'.
Il y a 6 types de requêtes différentes: 
* auth => pour l'authentification
* orders => pour les commandes
* agenda => pour les rendez-vous
* profile => pour les informations liées au profil
* message => pour les messages de contact
* mail => pour la confirmation de commande par mail

[Lien vers la liste des endpoints documentés](https://app.swaggerhub.com/apis-docs/MINILEPIN_1/electric-city/1.0)

# Base de données

## POSTGRESQL

Nous avons choisi d'utiliser une base de donnée relationnelle et avons du choisir entre MySql ou Postgresql.

Nous avons préféré utiliser Postgresql pour plusieurs raisons.

### Comparatif

* MySql est très bon quand il s'agit de faire des demandes de lecture plutôt conséquente. Postgresql est plus efficace au niveau de l'écriture des données et ici cela nous intéresse plus dans le cadre du projet.
* Postgresql accepte un plus grand nombre de types de données que MySql nous donnant ainsi plus de libertés et de compatibilités dans les données que nous voulons stocker.
* En MySql toutes les tables doivent être en relation d'une manière ou d'une autre entre elles. En Postgresql, non seulement les tables ne sont pas obligatoirement être liées, mais on peut aussi stocker des objets et des classes.

En résumé Postgresql nous permet d'avoir des libertés et des facilités dans les types de données que l'on stocke ainsi que d'être plus ouvert que MySql. Par contre la marge d'erreur est du coup plus grande car Postgresql est plus permissife que MySql.


## ORM — Object-relational Mapping - Prisma

Nous avons décidé d’utiliser un ORM (object-relational mapping) et ici Prisma en particulier. En informatique cela permet de convertir des données entre différent type de système incompatible à la base en utilisant un langage de programmation de type objet. Cela permet en quelques sortes de travailler avec une base de données virtuelle.

### Les avantages d’utiliser un ORM

* Les ORMs écrivent des requêtes SQL correctes et optimisées réduisant la complexité pour le développeur
* Cela permet de maintenir le code beaucoup plus facilement et de manipuler les données avec aisance
* Elle apporte une protection contre les injections SQL
* Les ORMs apportent également une abstraction de la base de données

## Les différents ORM qui existent

**Knex**

Un ORM flexible, simple et portable

**Sequelize**

Sequelize qui est un ‘promise-based’ ORM. Les gros avantages sont le support des transactions et les relations

**TypeORM**

Le but de cette ORM est de toujours utiliser les dernières fonctionnalités et rajoute des aides pour mettre en place des applications de n’importe quel taille.

**Prisma**

Prisma est un ORM qui est un peu différent des autres ORM car il évite les problèmes récurrents présents dans les autres.

Les ORMs sont généralement orientés objet ce qui permet de convertir les données et tables dans son langage de programmation choisi. Le soucies c’est qu’il y a parfois des problèmes de cohérence.

Prisma défini un schéma avec différents modèles qui est l’unique source pour les tables de la base de données ainsi que pour le langage de programmation utilisé. 

Prisma communique ensuite avec ce qu’on appelle Prisma Client qui ne renverra que des objets JSON ce qui garanti des données cohérentes.

## Diagrammes

![schema_db_projet_dev3 drawio](https://github.com/Martin-Hayot/Projet-Dev-3/assets/94972132/312660fb-22d2-4153-9c6a-e84a6e1a2b9c)

Quand il y un '?' a coté du type de donnée, cela veut dire que c'est optionnel

# Frontend 

### 1. (New) Justification du choix du framework JS

Nous allons utiliser Nuxt 3 pour notre framework frontend. Nous sommes au départ parti sur du vue mais nous nous sommes rendu compte qu'une SPA pour le SEO était très mauvais. Nous devions donc partir sur un framework avec un système de rendu qui puisse bien marcher pour le SEO. C'est dans cette optique que nous sommes parti sur Nuxt 3 car il propose un système de rendu qui s'appelle Universal Rendering. Cela permet d'avoir le même UX qu'une SPA tout en étant tout à fait optimisé pour le SEO, et aussi en étant léger et rapide. Cela nous a demandé de changer de framework ce qui était une grosse perte de temps car il fallait apprendre cet techno en plus. Cependant, le gain de temps et la structure que propose Nuxt nous fera gagner du temps plus tard dans le projet.

Nuxt 3 propose une structure de projet fixe et déterminé, ce qui permet de bien déstructurer son code et de pas tout mélanger.
Nuxt propose aussi plein de modules pour améliorer son application 

### 1. (Old) Justification du choix du framework JS

Nous allons utiliser Vue JS pour notre framework frontend. Tout utilisons un framework js plutôt que du PHP car comme décrit ci-dessus dans la section des technologies backend, le développement en est grandement facilité, et la compatibilité est bien meilleur.
Pourquoi ce choix ? : 
- Légèreté et rapidité
Vue est le framework le plus léger comparé à React et Angular. Comme nous avons la nécessité d'avoir un site performant pour le SEO, c'est un avantage à ne pas négliger.
- Framework modulable
Vue est un framework qui permet d'installer des fonctionnalités supplémentaire même en cours de projet. Etant donné que nous sommes toujours dans son apprentissage, cela permet plus de flexibilité.
- Vue router
Vue router permet de créer un site pseudo multipage, ce qui est une contrainte du client.
- Simplicité d'apprentissage et documentation ultra détaillé
Vue est le framework considéré le plus simple à apprendre. Il permet de facilement commencer un petit projet pour ensuite le transformer au fur et à mesure en projet plus conséquent.
- Communauté grandissante
Vue est un framework qui grandis très vite et commence à prendre de plus en plus de place dans le monde du développement web.Il est un des framework les plus aimé et possède une communauté très active, ce qui augmente les chances de trouver de l'aide sur internet et des trouver des librairies compatibles.

### 2. Justification du choix pour la mise en oeuvre du CSS.
Nous allons utiliser tailwind css pour faire le style des pages. 
Nous faisons ceci car le client ne nous a toujours pas donné de directives précises ce qui oblige à être très flexible sur le style des pages et tailwind permet de faire le style des pages plus rapidement que les autres frameworks.
Nous utilisons aussi Vuetify 3 qui est une Components Based Library faite pour Vue 3. Martin à cependant réussi malgré quelques problèmes à intégrer Tailwind css et vuetify 3 ensemble. Le problème était que les deux frameworks utilisaient des classes qui ont le même nom et donc il y avait des conflits. Ces problèmes ont pu être résolu en ajoutant un prefix "tw" devant les classes tailwind.


### 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

### 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]