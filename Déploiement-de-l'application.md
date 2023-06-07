# Choix du serveur d'hébergement

Nous avons choisis d'utiliser un vps de chez hostinger.

Configuration matériel : 

- 2gb de mémoire ce qui est plus que suffisant pour les besoins du client
- 40gb de diskstorage 
- 2TB de bande passante 
- Processeurs à 2 cœurs. 

Tout cela pour 5€ par mois.

C'est le déploiement le rentable et qui remplit le plus de fonction pour nous. En effet, nous utilisons une db postgresql qu'il fallait déployer avec en parallèle un serveur frontend(serveur nitro pour le build de nuxt 3) et backend (serveur express js).
Pour faciliter le processus de déploiement nous avons tout mis au même endroit.

# Technique de déploiement

On a choisis Ubuntu 22.04 64bit comme os pour le vps.
- d'abord il faut faire apt update et upgrade pour avoir les dernières versions.
- Puis, on installe les outils nécessaires(git, node js, postgresql, ufw(pare-feux), certbot, nginx) 
- on doit configurer la db pour mettre un mot de passe a l'user postgres et on crée la db de production
- on utilise git pour cloner la branche main dans le vps. On mets les bonnes variables d'environnement dans le .env du côté backend.
- on fait npm i dans le dossier client et server pour installer les dépendances.
- dans le dossier server, on doit faire npx prisma migrate deploy pour populer la db.
- ensuite on doit télécharger globalement pm2 
```
npm i -g pm2
```
- ensuite on configure nginx
```
sudo nano /etc/nginx/sites-available/default
```
```
...
   server_name electriccity.live www.electriccity.live

   location / {
      proxy_pass http://localhost:3000; 
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection 'upgrade';
      proxy_set_header Host $host;
      proxy_cache_bypass $http_upgrade;
   }
}
server {
        server_name api.electriccity.live;

        location / {
        proxy_pass https://localhost:3001;    # or which other port your app runs on
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        }
}
```
- on check si la conf est bonne puis on restart le service nginx 
```
sudo nginx -t
sudo service nginx restart
```
- on utilise certbot pour le certificat ssl du site et de l'api 
```
sudo certbot --nginx -d electriccity.live -d www.electriccity.live -d api.electriccity.live

# Only valid for 90 days, test the renewal process with
certbot renew --dry-run
```
- on build l'app nuxt dans le dossier client
```
npm run build
```
- puis on lance les deux serveurs 
```
// dans le dossier client
pm2 start .output/server/index.mjs (serveur frontend)

// dans le dossier server
pm2 start server.js
```

- S'il y a des erreurs elles sont stocker et on peut les voir avec la commande 
```
pm2 logs
```

Les serveur frontend et backend sont tous les deux seulement accessible en https et l'api est accorde tout accès provenant de l'origin electriccity.live.

Le nom de domaine vient de chez goDaddy et nous avons ajouter un sous domaine pour l'api pour activer https.

pour avoir les nouvelles versions il suffit d'utiliser git car la branche main est la branche de production. de modifier les variables d'environnement, npm i, npm run build ,redémarrer tout les services.


## Conclusion

Nous avons eu pas mal de soucis pour la production, des erreurs inattendue et du code non fonctionnel avec le changement d'environnement. Nous avons eu aussi pas mal de problème avec le CORS et l'installation de la db postgres.

Déploiement fait en grande partie par Martin hayot et avec l'aide de Gaetan Leplae pour le troubleshooting des erreurs.