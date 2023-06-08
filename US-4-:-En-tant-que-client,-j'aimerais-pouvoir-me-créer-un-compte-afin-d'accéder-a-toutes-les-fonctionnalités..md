
# Description, intérêt et objectif
  - Dans la page d'accueil il y a un bouton s'inscrire et qui vous demandera votre nom , prénom, adresse email et mot de passe.
  - L'intérêt est de savoir qui est connecté et a pour but de donné au utilisateur inscrit plus de fonctionnalité et ainsi ne plus être restreint


# Critères d'acceptation
  - Un bouton S'inscrire se trouve en haut a droite et juste a coté un bouton se connecter 
  - Les bouton sont bien visible par l'utilisateur 

## Validations fonctionnelles spécifiques à la US
  - Lors du clique sur le bouton s'inscrire, cela me redirige vers la page d'inscription. 
  - Lors du clique sur le bouton se connecter, cela me redirige vers la page de connexion. 
  - Apres avoir créé un compte je sais me connecter a se compte.

## Validations génériques
  * La US est couverte par plusieurs tests unitaires, et tous les tests passent
  * Le taux de couverture de test de la US est de min 85 %
  * Le client a testé lui-même la US et l'a validée
  * Au moins un autre développeur a fait une "review de code"
  * Le code de la US est déployé sur la branche production
  * La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
  - Tout en haut a droite, il y a un bouton en permanence.

## Maquettes

![image](https://github.com/Martin-Hayot/Projet-Dev-3/assets/113911495/9839172a-f011-4e6b-b548-9a09fe832976)

# Dépendances techniques

## Prérequis
- Page acceuil
- db en place 


## Utilisation de l'API
- hhttp://localhost:3001/api/auth/signup methode post
- http://localhost:3001/api/auth/login methode post

## Librairies
- vuetify
- jwtwebtoken
- bcrypt

## Impact sur la DB
creation d'un nouvelle utilisateur, envoie des nouvelles données dans la table User
Lors du login, lecture de la table User et modification du accesToken dans cette même table si utilisateur trouvé et password correct

# Découpage en tâches

- création des bouton s'inscrire et se connecter
- création de la table User dans la db
- création d'une fonction qui génère des accesToken
- creation de la route API
- création des requêtes frontend
... 

+ Estimation du temps de réalisation
25h
## Auteur
- Martin Hayot

# Testing
## code des tests unitaire 
### code des tests de la route api/auth 
Pour cette us c'est a dire la création d'un compte, je test d'abord avec des valeur d'entré valide , puis je test avec une adresse email déjà utiliser. Il n'y a pas besoins de vérifier si un champs est vide car tout champs dans le formulaire est requis donc le formulaire s'envoie pas si ne serait ce qu'un seul input n'est pas rempli ou si on entre une adresse email invalide ou encore si la confirmation du mot de passe n'est pas le même que le mot de passe.

```javascript
const axios = require("axios");
const db = require("../utils/db.server.ts");
let accessToken = "";
let accessTokenAdmin = "";

beforeAll(async () => {
	const deleteUser = await db.User.deleteMany({});
	const response = await axios.post("http://localhost:3001/api/auth/signup", {
		email: "admin@admin.com",
		password: "admin123",
		firstname: "admin",
		lastname: "admin",
	});
	const editRoleUser = await db.User.update({
		where: {
			email: "admin@admin.com",
		},
		data: {
			role: "ADMIN",
		},
	});
});
afterAll(async () => {
	const deleteUser = await db.User.deleteMany({});
});

describe("road to auth", () => {
	test("POST /signup", async () => {
		const response = await axios.post("http://localhost:3001/api/auth/signup", {
			email: "test@example.com",
			password: "password123",
			firstname: "jhon",
			lastname: "Doe",
		});
		expect(response.data).toEqual({
			email: "test@example.com",
			user_type: "USER",
			firstname: "jhon",
			lastname: "Doe",
		});
	});
	test("POST /signup error user already exist", async () => {
		const response = await axios.post("http://localhost:3001/api/auth/signup", {
			email: "test@example.com",
			password: "password123",
			firstname: "jhon",
			lastname: "Doe",
		});
		expect(response.data).toEqual({ errors: { msg: "User already exists" } });
	});
});

describe("road to auth", () => {
	test("POST /login", async () => {
		const response = await axios.post("http://localhost:3001/api/auth/login", {
			email: "test@example.com",
			password: "password123",
		});
		accessToken = response.data.accessToken;
		expect(response.data).toEqual(
			expect.objectContaining({
				email: "test@example.com",
				role: "USER",
			})
		);
		accessToken = response.data.accessToken;
	});
});

describe("road to auth", () => {
	test("POST /login error password", async () => {
		const response = await axios.post("http://localhost:3001/api/auth/login", {
			email: "test@example.com",
			password: "password",
		});
		expect(response.data).toEqual({ errors: { msg: "Invalid credentials" } });
	});
});

describe("road to auth ", () => {
	test("POST /login error email", async () => {
		const response = await axios.post("http://localhost:3001/api/auth/login", {
			email: "test@error.com",
			password: "password123",
		});
		expect(response.data).toEqual({ errors: { msg: "User not found" } });
	});
});

describe("road to auth", () => {
	test("POST /login", async () => {
		const response = await axios.post("http://localhost:3001/api/auth/login", {
			email: "admin@admin.com",
			password: "admin123",
		});
		accessTokenAdmin = response.data.accessToken;
		expect(response.data).toEqual(
			expect.objectContaining({
				email: "admin@admin.com",
				role: "ADMIN",
			})
		);
		accessTokenAdmin = response.data.accessToken;
	});
});

describe("road to auth", () => {
	test("GET /role", async () => {
		const response = await axios.get("http://localhost:3001/api/auth/role", {
			headers: { Authorization: accessToken },
		});
		expect(response.data).toEqual({
			role: "USER",
		});
	});
});

describe("road to auth", () => {
	test("GET /role", async () => {
		const response = await axios.get("http://localhost:3001/api/auth/role", {
			headers: { Authorization: accessTokenAdmin },
		});
		expect(response.data).toEqual({
			role: "ADMIN",
		});
	});
});

describe("road to auth", () => {
	test("GET /authenticate", async () => {
		const response = await axios.get(
			"http://localhost:3001/api/auth/authenticate",
			{
				headers: { Authorization: accessToken },
			}
		);
		expect(response.data).toEqual({
			authenticated: true,
		});
	});
});

```

### tableau associé : 

| INPUT                                       | OUTPUT                                                                 |
|---------------------------------------------|------------------------------------------------------------------------|
| prénom: Jhon <br/>nom: Doe <br/>email: test@email.com<br/>password: password123<br/> **Test l'envoie correct des données**    | data: {email: "test@example.com"<br/>user_type: "USER"<br/>firstname: "jhon"<br/>lastname: "Doe",<br/>}|
prénom: Jhon <br/>nom: Doe <br/>email: test@email.com<br/>password: password123<br/> **Test l'envoie correct des données mais avec un email deja utiliser**    | {error: {message: "User already exist"}}|


