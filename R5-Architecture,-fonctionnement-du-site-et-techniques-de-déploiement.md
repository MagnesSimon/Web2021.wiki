## Architecture
### Arborescence du code
Nous avons décidé de séparé le code en 4 parties : 

* la directory bakery qui est le frontend
* la directory backend qui comme son nom l'indique est le backend
* la directory rapports coaching qui contient les différents rapport des coachings
* la directory image qui contient les maquettes ou les images pour le wiki

### Arborescence du frontend

![front](https://github.com/MagnesSimon/Web2021/blob/main/image/wiki/Capture%20d%E2%80%99%C3%A9cran%20(299).png)

### Arborescence du backend

![back](https://github.com/MagnesSimon/Web2021/blob/main/image/wiki/Capture%20d%E2%80%99%C3%A9cran%20(298).png)

Dossier Configs : configuration de la base de données<br>
Dossier Controllers : Dossier qui traite les actions de l'utilisateur, modifie les données du modèle<br>
Dossier Models : Lien avec la base de données, action query de la base de données<br>
Dossier Routes : Chemin url des api<br>

***

## Fonctionnement du site

Pour faire tourner le site, il faut lancer à la fois le frontend et le backend en même temps.
Aller dans le dossier frontend (bakery) et lancer la commande "npm start" et pour faire tourner le backend, aller dans le dossier backend (backend) et lancer la commande node/nodemon index.js.

***

## Techniques de déploiement

Déploiment sur un VPS, le frontend et le backend tournent h24 avec pm2.