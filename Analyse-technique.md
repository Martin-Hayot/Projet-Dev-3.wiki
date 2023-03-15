# Architecture 

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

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

express a le défaut d'être minimaliste et pas forcément le plus rapide mais cela ne nous gêne pas dans notre projet.


# Autres options : 

1. Django

Il est vrai que Django possèdes de gros avantages comme ses nombreuses fonctionnalités déjà implémetées, la scurité et sa "scalability". Mais nous avons décidés de ne pas le choisir pour les raisons suivantes:

* d'abord, il est écrit en Python. Certes le python est un language que nous maîtrisons et qui est réputé à juste titre pour son accessibilté et sa facilité d'utilisation, mais le fait d'avoir un langage différent coté frontend et backend augmente la possibilité d'erreurs de compatibilité.
* Ensuite, La philosophie "batteries included" peut entraîner un code lourd qui utilise beaucoup de ressources et de temps du server, ce qui peut être problématique pour les petites applications web.
* Enfin, le besoin de "scalability" n'est pas nécessaire dans notre projet vu la petite taille de notre site et sa relative petite chance d'être encore agrandi.

2. PHP

Une autre alternative sérieuse est PHP.

PHP est un langage qui seul peut déjà être utilisé coté backend avec des package comme WAMP qui permette de mettre un site sur pied très facilement et très rapidement. Aussi PHP, avec un framework comme symfonie, permet d'avoir un code bien organisé, facilement compréhensible et flexible. De plus, PHP est reconnu pour sa réutilisabilité, ses modules de connexion http et au base de données inclus nativement et sa rapidité pour charger des pages.

Malgré ces nombreux avantages, PHP a le gros défaut d'être un langage que aucun de nous maîtrisons pas et donc se lancer dans l'apprentissage de PHP ralentirait le début de notre projet. Il a aussi des problème notamment du à sa syntaxe qui est très permissive mais qui du coup peut entrainer facilement des failles de sécurité.


2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : [Technologie choisie]

1. Justification du choix 

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

**[Technologie(s) choisie(s)]**

1. Justification du choix du framework JS

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]