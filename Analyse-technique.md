# Architecture 

## Schéma d'architecture
![schema_architecture_projet_dev3 drawio](https://user-images.githubusercontent.com/94972132/233067239-7d972e6f-0758-453d-969b-a1c3120ea7b6.png)
## Explication du schéma d'architecture

Un utilisateur peut se connecter s'il a accès à internet et à un browser que soit sur mobile ou ordinateur. Il peut faire une recherche et trouver le site web d'Electric city. Nous avons deux serveur, un serveur API et le serveur backend. Le serveur API contient une api qui permet de récupérer, ajouter, modifier, supprimer des données de la db ainsi que de s'occuper des tâches plus lourde afin que le site soit toujours rapide côté client. Le serveur backend contient la base de données ainsi que l'hébergement du site en lui-même.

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

Malgré ces nombreux avantages, PHP a le gros défaut d'être un langage qu'aucun de nous ne maîtrisent et donc se lancer dans l'apprentissage de PHP ralentirait le début de notre projet. Il a aussi des problème notamment du à sa syntaxe qui est très permissive mais qui du coup peut entrainer facilement des failles de sécurité.


2. Organisation du code

- Le dossier serveur contient tous les fichiers nécessaire pour faire tourner le backend.
  - Le dossier routes contient les différents endpoint de l'app
  - Le dossier controllers contient toutes les fonctions à effectuer lors de la requête associé.  
- Le dossier client contient tous les fichiers nécessaire pour faire tourner le frontend.

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Le back end écoute sur un certains port. Si une requête est réceptionner, on parcours le fichier "server.js" à la recherche de l'endpoint. Si rien n'est trouvé, une erreur est renvoyée. Dans le cas contraire, le back end va ensuite remonté vers le fichier de traitement de l'endpoint (stocké dans le dossier "routes"). Une fois cela fait, le traitement sera exécuter (demande de datas de la DB, changement d'états …) puis une réponse sera renvoyée sous format Json.

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# (OLD) Base de données : MongoDB

Nous avons choisi de partir sur une base de données nosql notamment dû à nos choix technologiques et aux contraintes du client. En effet, les bases de données nosql permettent plus facilement de manipuler des données non conventionnelles tel que des pistes audio, ce que l'on doit implémenter dans le cadre des demandes du client. De plus les base de données nosql possèdent l'avantage d'avoir une structure de données plus facilement modifiable.

Donc nous avons choisi MongoDB. L'un des choix les plus populaire dans les nombreux choix de base de données nosql. MongoDB possède l'avantage d'être très facilement pris en main par des non initiés et surtout il dispose d'une excellente comptabilité avec les technologies backend que nous utilisons. Node.js et Express.js fonctionnent parfaitement avec MongoDB, c'est pourquoi beaucoup de spécialiste la recommande lors d'une utilisation avec Node.js.
Cette bonne comptabilité entre Node.js et MongoDB est notamment due au fait que MongoDB stock ses données sous format JSON, format natif de javascript qui est le langage avec lequel MongoDB est construit.

Les bases de données nosql ont aussi des défauts mais cela n'impacte pas notre site car:
* Les relations sont moins solides, mais comme nous aurons peu de dépendance, ce problème est minimal.
* La documentation sql est plus large et mieux référencée, ce qui permet de facilement trouver des solutions à des potentiels problèmes. Mais dans le cas de MongoDB, sa facilité d'implémentation et sa bonne synchronisation avec Node.js compense ce problème.

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

### 1. (New) Justification du choix du framework JS

Nous allons utiliser Nuxt 3 pour notre framework frontend. Nous sommes au départ parti sur du vue mais nous nous sommes rendu compte qu'une SPA pour le SEO était très mauvais. Nous devions donc partir sur un framework avec un système de rendu qui puisse bien marcher pour le SEO. C'est dans cet optique que nous sommes parti sur Nuxt 3 car ils proposent un système de rendu qui s'appellent Universal Rendering. Cela permet d'avoir le même UX qu'une SPA tout en étant tout à fait optimiser pour le SEO, et aussi en étant léger et rapide. Cela nous a demandé de changer de framework ce qui étaient une grosse perte de temps car il fallait apprendre cet techno en plus. Cependant, le gain de temps et la structure que propose Nuxt nous fera gagner du temps plus tard dans le projet.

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
Nous faisons ceci car le client ne nous a toujours pas donné de directives précise ce qui oblige à être très flexible sur le style des pages et tailwind permet de faire le style des pages plus rapidement que les autres frameworks.
Nous utilisons aussi Vuetify 3 qui est une Components Based Library faite pour Vue 3. Martin à cependant réussi malgré quelques problèmes à intégrer Tailwind css et vuetify 3 ensemble. Le problème était que les deux frameworks utilisaient des classes qui ont le même nom et donc il y avait des conflits. Ces problèmes ont pu être résolu en ajoutant un prefix "tw" devant les classes tailwind.


### 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

### 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]