# Présentation globale des tests

- Pour les tests nous avons utilisé la librairie jest qui étais la plus adéquate a notre situation. Jest permet de couvrir tout type de test mais aussi 
  étais une des rares librairie de testing qui étais compatible avec nos technologies très récente tel que Nuxt 3. Cela nous a d'ailleurs causé des 
  problèmes car aucun test coté frontend n'est possible actuellement . La non possibilité de faire des tests coté client, est dû aux technologies 
  récentes qui sont pas encore compatibles avec les librairies de testing. Outres cela , la documentation est manquantes et l' outil de test Nuxt 3 n'a 
  pas été mis a jour depuis 2.
- Conclusion: Nous avons su faire que des testings fonctionnels sur les endpoint de l'api.

## Tests unitaires : Bilan

[A indiquer : 
- le nombre de test, 
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
]
- nombre de test : 39
- Nous testons d'abord avec des bonnes valeurs et nous testons pour voir si ces bonnes valeur sont bien traitées. Ensuite nous testons avec des valeurs 
  input mauvaise et nous vérifions bien que la valeur de retour retourne bien une erreur et pas n'importe laquelle mais un type d'erreur bien précis.
- Pour chaque test de routes api différentes nous simulons un environnement en créant des données temporaire dans la db qui sont automatiquement créé 
  lors du lancement des test et supprimé directement après la fin des test. Cela est simulé pour chaque route api testé, donc elle ne sont pas 
  indépendante les unes par rapport au autres 
## Tests d'intégration : Bilan 


## Tests end-to-end : Bilan 


## Bilan général des tests
 - Sur les seuls type de tests que nous avons su faire, tous les test sont réussi avec un total de 39 tests pour tous les endpoints. 
![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/98beb6b6-a382-4a0e-9890-22af560a6cca)


[Analyse de la qualité de la validation du projet]

# Tests individuels

## Gaetan Leplae

Ayant rencontré énormément de problème pour les testings de mon [US PERSO](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-6-:-En-tant-que-client,-j'aimerais-pouvoir-commander-un-mastering-afin-que-ma-musique-soit-masterisé.), j'ai effectué les testing de beaucoup de route tel que toutes les routes api /orders , /profile et également /auths avec martin.

## Basil Huwart

vue3 n'ayant ses outils de test en frontend toujours en alpha, nous n'avons pu faire que des tests coté backend.
Mes testes se trouvent dans mon US perso : [LIEN US PERSO](https://github.com/Martin-Hayot/Projet-Dev-3/wiki/US-11-:-En-tant-qu'administrateur,-j'aimerais-avoir-acc%C3%A8s-aux-messages-de-mes-visiteurs-afin-de-connaitre-leurs-questions-et-leurs-besoins.)

## Martin Hayot

j'ai fait les test de la route agenda et auth pour tout leur endpoint.
