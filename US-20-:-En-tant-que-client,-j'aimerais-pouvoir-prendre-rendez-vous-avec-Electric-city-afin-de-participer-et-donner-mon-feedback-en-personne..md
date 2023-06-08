# Description, intérêt et objectif

Dans l'espace client, il y a un onglet rendez-vous qui m'envoie sur le calendrier. Je peux y voir les dates disponibles et je peux choisir le nombre de track que je veux dans la limite qu'un track prends environ 1h15.


# Critères d'acceptation

- Je peux accéder à la section rendez-vous.
- Je peux voir les dates disponible
- Pour chaque date, en prenant en compte qu'un master dure environ 1h15, je peux choisir un nombre adéquat de morceaux à masteriser en fonction du temps disponible.
- Je peux voir le prix final et finaliser le rendez-vous.
- Le rendez-vous est bien accepté et est visible dans l'espace admin et l'espace client correspondant.

## Validations fonctionnelles spécifiques à la US

- On ne peut que cliquer sur les dates qui ne sont pas encore passées.
- Quand on clique sur le bouton comfirm cela envoie bien une requête qui contient les informations du user et de la date sélectionné.
- Quand on clique sur une date c'est bien celle-ci qui est selectionné.

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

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
Pour y accéder, il faut être connecté. On y accède depuis l'espace client, dans l'onglet rendez-vous (appointments).

## Maquettes

![Capture d’écran 2023-06-03 183151](https://github.com/Martin-Hayot/Projet-Dev-3/assets/116923453/a3b0136a-c483-4bdf-a69a-515f1495c08c)


# Dépendances techniques

## Prérequis

- espace utilisateur

## Utilisation de l'API

Endpoint utilisé : POST /api/agenda/appointments --> Permet de stocker un nouveau rdv dans la db

## Librairies

Aucune tout est fait en vue et le composant est rendu côté client.

## Impact sur la DB

Utilisation de la db en lecture et en écriture de la table Agenda qui contient la liste de tout les meetings et qui référence le user qui à fait la demande.

# Découpage en tâches

1. créer la page appointment dans l'espace user
2. créer le calendrier en frontend dans la page appointment
3. créer la route backend qui envoie les dates déjà prises au frontend
4. permettre au client de choisir sa date grâce au frontend
5. envoyer les données du rdv au backend.


+ Estimation du temps de réalisation

10h
auteur : Martin Hayot


## Testing 
test route agenda

tout d'abord je setup mon test 

```javascript 
beforeAll(async () => {
	const deleteAgenda = await db.Agenda.deleteMany({});
	const responseAdmin = await axios.post(
		"http://localhost:3001/api/auth/signup",
		{
			email: "test@example.com",
			password: "password123",
			firstname: "Jhon",
			lastname: "Doe",
		}
	);
	const res = await axios.post("http://localhost:3001/api/auth/login", {
		email: "test@example.com",
		password: "password123",
	});
	accessToken = res.data.accessToken;
});

afterAll(async () => {
	const deleteAgenda = await db.Agenda.deleteMany({});
	const deleteUser = await db.User.deleteMany({});
});

```

1er test : 
```javascript
describe("Appointments", () => {
	test("POST /appointments", async () => {
		const response = await axios.post(
			"http://localhost:3001/api/agenda/appointments",
			{
				accessToken: accessToken,
				date: "2021-09-01",
				description: "test",
				nbrTrack: 1,
			}
		);
		expect(response.data).toEqual({
			status: "success",
		});
	});
});

```
| INPUT | OUTPUT |
| :--------------- |:---------------:|
| accessToken : JWT, date : "2021-09-01", description: "test", nbrTrack: 1 | status code : 200, response.data : {status: "success"} |
| if token is not valid | ```{errors: { msg: "Token not found" },authenticated: false,}``` |

2ème test : 

```javascript
describe("Appointments", () => {
	test("GET /appointments", async () => {
		const response = await axios.get(
			"http://localhost:3001/api/agenda/appointments",
			{
				headers: {
					Authorization: accessToken,
				},
			}
		);
		orderId = response.data.data[0].id;
		expect(response.data.data[0]).toEqual(
			expect.objectContaining({
				date: "2021-09-01",
				description: "test",
				nbrOfTrack: 1,
			})
		);
	});
});
```
| INPUT | OUTPUT |
| :--------------- |:---------------:|
| headers : {Authorization: accessToken} | status code : 200, response.data : {data: [{id: orderId, date: "2021-09-01",description: "test",nbrTrack: 1,}],status: "success"} |
| if token is not valid | ```{errors: { msg: "Token not found" },authenticated: false,}``` |

3ème test : 
```javascript
describe("Appointments", () => {
	test("Get appointment details", async () => {
		const response = await axios.get(
			`http://localhost:3001/api/agenda/details/${orderId}`,
			{
				headers: {
					Authorization: accessToken,
				},
			}
		);
		expect(response.data).toEqual({
			id: orderId,
			date: "2021-09-01",
			description: "test",
			nbrOfTrack: 1,
			client: {
				firstname: "Jhon",
				lastname: "Doe",
				email: "test@example.com",
			},
		});
	});
});

```

| INPUT | OUTPUT |
| :--------------- |:---------------:|
| headers : {Authorization: accessToken} | status code : 200, response.data : {id: orderId, date : "2021-09-01", description: "test",nbrOfTrack: 1, firstname : firstname_of_client, lastname: lastname_of_client, email: email_of_client} |
|db error | status code : 500 |