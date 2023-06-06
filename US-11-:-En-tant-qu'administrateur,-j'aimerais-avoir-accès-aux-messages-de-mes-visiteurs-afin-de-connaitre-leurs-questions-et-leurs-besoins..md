Le visiteur doit avoir accès à un interface qui lui permet d'envoyer un message à Electric city. ses messages sont accessible dans l'espace administrateur pour permettre à Electric city de les lire et d'y répondre au besoin.

# Description, intérêt et objectif
  - Dans la page Contact, il y a un interface qui permet de contacter Electric city sans devoir passer par sa boite mail personnelle.
  - L'intérêt est de pouvoir contacter facilement Electric city qui dispose d'une boite mail dans son espace perso avec toutes les demandes et questions des visiteurs. 


# Critères d'acceptation
  - La page Concact est convenablement configurée avec un interface qui permet d'envoyer des messages.
  - L'administrateur dispose d'un espace où il reçoit les messages des différents client.

## Validations fonctionnelles spécifiques à la US
  - Les messages s'envoient convenablement.
  - L'administrateur reçois les messages.

## Validations génériques
  * La US est couverte par plusieurs tests unitaires, et tous les tests passent
  * Le taux de couverture de test de la US est de min 85 %
  * Le client a testé lui-même la US et l'a validée
  * Au moins un autre développeur a fait une "review de code"
  * Le code de la US est déployé sur la branche production
  * La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
  - Dans la page Contact
  - Dans l'espace Administrateur

## Maquettes

![Capture d’écran 2023-05-13 221925](https://github.com/Martin-Hayot/Projet-Dev-3/assets/116923453/d9d95e3e-f19d-4304-8e77-fcb31c250e3c)


# Dépendances techniques
   - la capacité du backend d'aller chercher et de mettre à jour les informations de la base de données.

## Prérequis

  - l'espace admin.
  - la page contact.

## Utilisation de l'API

- endpoint contact
- endpoint display

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

utilisation de la DB en écriture et en lecture sur la table Messages

# Découpage en tâches

- créer la table Messages dans la db
- créer la page Contact avec le formulaire
- créer la route qui permet d'ajouter des informations dans la DB grâce au formulaire de la page Contact
- créer l'espace admin
- créer la route qui permet d'afficher les informations de la DB dans l'espace admin
... 

+ Estimation du temps de réalisation
10 h

# Testing
## code des tests unitaire 
### code du test de la route messages 
Ce test est relatif à l'US 18 mais pour des raisons de cohérence je l'ai inclut ici. L'US 11 et 18 étant fortement liées.

```javascript
const request = require('supertest');
const express = require('express');
const router = require('../routes/messages');
const db = require('../utils/db.server.ts');

jest.mock('../utils/db.server.ts', () => ({
    messages: {
      create: jest.fn(() => Promise.resolve({ id: 1, email: 'test@email.com', message: 'Ceci est un message de test' })),
    },
}));
  

const app = express();
app.use(express.json());
app.use('/', router);

describe('POST /', () => {
  it('devrait répondre avec du json contenant le nouveau message', async () => {
    const email = 'test@email.com';
    const message = 'Ceci est un message de test';

    const response = await request(app)
      .post('/')
      .send({ email, message });

    expect(response.statusCode).toBe(200);
    expect(response.body).toEqual({ id: 1, email: 'test@email.com', message: 'Ceci est un message de test' });


    expect(db.messages.create).toHaveBeenCalledWith({
      data: {
        email: email,
        message: message,
        date: expect.any(String),
      },
    });
  });

  it('devrait répondre avec le statut 500 si quelque chose ne va pas', async () => {
    db.messages.create.mockImplementationOnce(() => {
      throw new Error('Something went wrong');
    });

    const email = 'test@email.com';
    const message = 'Something went wrong';

    const response = await request(app)
      .post('/')
      .send({ email, message });

    expect(response.statusCode).toBe(500);
    expect(response.body).toEqual({
      message: 'Something went wrong',
    });
  });
});
```

### tableau associé : 

| INPUT                                       | OUTPUT                                                                 |
|---------------------------------------------|------------------------------------------------------------------------|
| email: test@email.com<br/>message: Ceci est un message de test <br/> **Test l'envoie correct des données**    | statusCode: 200<br/>body: { id: 1, email: 'test@email.com', message: 'Ceci est un message de test' }<br/>createData: { data: { email: 'test@email.com', message: 'Ceci est un message de test', date: expect.any(String) } } <br/> **Les données sont correctement envoyées et le status est bien le status attendu (200)**|
| email: test@email.com<br/>message: Something went wrong <br/>    **Test l'envoie incorrect des données**     | statusCode: 500<br/>body: { message: 'Something went wrong' } <br/> **L'erreur renvoie un message d'erreur et le status est bien le status attendu (500)**  |

### code du test la route adminMessages

```javascript

const request = require('supertest');
const express = require('express');
const router = require('../routes/adminMessages');

jest.mock('../utils/db.server.ts', () => {
    const mockFindMany = jest.fn();
    return {
        messages: {
            findMany: mockFindMany,
        },
    };
});

const db = require("../utils/db.server.ts");

const app = express()
app.use(express.json())
app.use('/', router)

describe('GET /', () => {
    it('retourne 200 + array de messages si tout va bien', async () => {
        const mockMessages = [{id: '1', message: 'Test 1'}, {id: '2', message: 'Test 2'}];
        db.messages.findMany.mockResolvedValue(mockMessages);

        const res = await request(app).get('/')
        expect(res.statusCode).toEqual(200)
        expect(res.body).toEqual(mockMessages)
    })

    it('retourne 500 si erreur du server', async () => {
        db.messages.findMany.mockRejectedValue(new Error('Something went wrong'))

        const res = await request(app).get('/')
        expect(res.statusCode).toEqual(500)
        expect(res.body).toHaveProperty('message', 'Something went wrong')
    })
})

```
### tableau associé

| INPUT                                               | OUTPUT                                                                                                  |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Pas de paramètres d'entrée pour GET**         | statusCode: 200<br/>body: [{id: '1', message: 'Test 1'}, {id: '2', message: 'Test 2'}] <br/> **En cas de succès, les données sont correctement reçues et le status est le status attendu (200)**                    |
| **Pas de paramètres d'entrée pour GET**               | statusCode: 500<br/>body: {message: 'Something went wrong'} <br/> **En cas d'erreur, aucune donnée n'est reçue et le status est le status attendu (500)**                                                |


### code du test de la route deleteMessages

L'option de supprimer des messages n'est pas en quoi consiste l'US 11 mais est sa suite logique. Voyez cela comme un bonus.

```javascript

const request = require('supertest');
const express = require('express');
const router = require('../routes/deleteMessages');

jest.mock('../utils/db.server.ts', () => {
    const mockDelete = jest.fn();
    return {
        Messages: {
            delete: mockDelete,
        },
    };
});

const db = require("../utils/db.server.ts");

const app = express()
app.use(express.json())
app.use('/', router)

describe('PUT /', () => {
    it("retourne 400 si l'id est pas la", async () => {
        const res = await request(app).put('/').send({})
        expect(res.statusCode).toEqual(400)
        expect(res.body).toHaveProperty('error', "il manque l'id")
    })

    it("doit retournée 400 si aucun message trouvé avec l'id", async () => {
        db.Messages.delete.mockResolvedValue(0)

        const res = await request(app).put('/').send({id: '123'})
        expect(res.statusCode).toEqual(400)
        expect(res.body).toHaveProperty('error', 'aucun message avec cette id')
    })

    it('retourne 200 si message bien supprimé', async () => {
        db.Messages.delete.mockResolvedValue(1)

        const res = await request(app).put('/').send({id: '123'})
        expect(res.statusCode).toEqual(200)
        expect(res.body).toHaveProperty('ok', 'nickel')
    })

    it('retourne 500 si erreur du serveur', async () => {
        db.Messages.delete.mockRejectedValue(new Error('erreur 500')) 

        const res = await request(app).put('/').send({id: '123'})
        expect(res.statusCode).toEqual(500)
        expect(res.body).toHaveProperty('message', 'erreur 500')
    })
})

```

### tableau associé

| INPUT                        | OUTPUT                                                                 |
|------------------------------|-----------------------------------------------------------------------|
| {}     <br/> **Test de l'envoie d'aucune donnée**                      | statusCode: 400<br/>body: {error: "il manque l'id"}         <br/> **L'erreur renvoie le message d'erreur correspondant et le status est bien le status attendu (400)**          |
| {id: '123'}          <br/> **Test de l'envoie d'une donnée mais qui n'existe pas dans la base de donnée**        | statusCode: 400<br/>body: {error: 'aucun message avec cette id'} <br/>  **L'erreur renvoie le message correspondant et le status est bien le status attendu (400)**   |
| {id: '123'}        <br/>  **Test de l'envoie d'une donnée qui existe bien dans la base de donnée**          | statusCode: 200<br/>body: {ok: 'nickel'} <br/>            **Aucune erreur n'est renvoyée et les status est bien le status attendu (200)**                 |
| {id: '123'}     <br/>   **Test d'une erreur coté serveur**          | statusCode: 500<br/>body: {message: 'erreur 500'}       <br/>    **L'erreur renvoie le message correspondant et le status est bien le status attendu (500)**          |

