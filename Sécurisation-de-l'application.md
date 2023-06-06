# Analyse de la sécurité

## Biens à protéger

Les données confidentielles de nos utilisateurs sont stockées de manière sécurisée dans notre base de données et sont toujours accessibles par celui-ci tant que nos services sont en fonction. Ces informations sont associées à un identifiant unique attribué à chaque utilisateur. Il est essentiel de préciser que seul l'utilisateur concerné et l'administrateur autorisé ont le droit d'accéder à ces informations.

Notre code est conçu pour maintenir des normes élevées de sécurité, notamment par le hachage des mots de passe, l'établissement de communications sécurisées grâce à JWT, la sécurité de la base de données et une connexion sécurisée.

Notre infrastructure de serveur est hébergée sur un VPS personnel. Elle bénéficie de sécurité du fait que ce VPS nous appartient et non pas à une compagnie tierce. Ce serveur web fonctionne avec nginx et donc bénéficie des capacités de sécurité d'nginx. De plus nous avons sécurisé le site web avec un https avec certbot.

## Risques

| Nom | Risque | Probabilité | Impact |
| --- | ------ | ----------- | ------ |
| Vol de données | Élevé | Haute | Corruption de la base de données, Rançon, Poursuite judiciaire, mise en danger de la vie privée |
| DDOS | Moyen | Faible | Indisponibilité des services du site |
| Crash du VPS | Moyen | Très faible | Services inaccessibles |


## Contre-mesures

### Sécurité de notre site web

Nous avons mis en place différents processus pour garantir la sécurité de notre projet.


## Nom de domaine et droits d'utilisation

Notre nom de domaine est réservé via goDaddy, nous garantissant ainsi les droits d'utilisation associés. De plus, nous utilisons des images libres de droits provenant de banques d'images appropriées.

## Gestion des informations utilisateur

Les informations d'un utilisateur sont associées à son ID dans notre base de données, garantissant leur confidentialité. Seul notre administrateur privilégié peut accéder aux différentes données stockées dans la base de données via l'espace admin. Pour y accéder, nous avons besoin de connaître le compte du propriétaire associé.


## Sécurité des échanges avec la base de données

Les requêtes envoyées à notre base de données sont protégées par des jetons JSON (JWT). Seules les requêtes correctement authentifiées, avec les permissions suffisantes, obtiendront une réponse de la base de données. Les JWT assurent également la sécurité des données elles-mêmes grâce à un système de cryptage.

## Hashage des données sensibles

Les données sensibles accessibles via le code sont hashées, comme les mots de passe et les informations personnelles.


## Suivi de la sécurisation

Nous nous occupons du suivi et de la maintenance en faisant des nouveaux tests à chaque nouvelle implémentation de fonctionnalité. Ce faisant, cela nous permet de pouvoir facilement localiser d'éventuels problèmes et de pouvoir débugger rapidement ces problèmes. 

# Validation de la sécurité

Nous avons fait des tests avec Kaspersky et Google Safe browsing pour voir si notre site était sécurisé.

# Cadre légal

## Contraintes légales

Nous n'avons pas mit en place de RGPD pour notre site. Il est évident que pour la suite du développement de ce site il devrait en avoir un.

## Mise en oeuvre de ces contraintes

En Belgique, la loi crée un cadre strict que les internautes et webmaster doivent suivre. Un exemple de ces règles est le fait qu'un site et/ou une entreprise ne peut pas garder des informations sur un client plus de 5 ans après que celui-ci est supprimé son compte. Après le délais de 5 ans, le site est obligé d'anonymiser les informations.

# Bilan

La sécurité doit être améliorer pour la suite si le site se veut être autre chose qu'un projet pour l'école. Mais il possède déjà certains atouts tel que le https, l'utilisation de jwt ou encore le cryptage des mots de passes. Il faut aussi constamment mettre à jour les logiciels que nous utilisons pour ne pas laisser des failles dans la sécurité du site.
