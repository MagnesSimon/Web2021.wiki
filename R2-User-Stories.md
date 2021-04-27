### Types d'utilisateurs <br>
Pour cette application, nous identifions différents type d'utilisateurs: 
* L'utilisateur non connecté
* L'utilisateurs connecté
* L'administrateur (rôle réservé à l'informaticien et au patron de la boulangerie)

***

### _**US01: Page d'accueil <br>**_
En tant qu'utilisateur, je souhaite, lors de mon accès au site, arriver sur une page d'accueil afin d'avoir accès à toutes les fonctionnalités du site. 
<details>
<summary>Détails</summary>
Cette page d'accueil sera une page vitrine contenant toutes les informations concernant la boulangerie. (Adresse, horaires, présentation du lieu, ...).
Elle contiendra également la barre de navigation permettant de naviguer sur le site. <br>
Le design de cette page d'accueil sera moderne et joli.<br>

_Critères d'acceptation_ <br>
La connexion n'est pas obligatoire.<br>

_Scénario_ <br>
Étant donné que je suis un utilisateur lorsque je parcours la liste alors elle est affiché.

_Description_ <br>
En entrant l'url du site web, nous arrivons à la page d'accueil du site ressemblant à la maquette ci-dessous.
Cette page d'accueil sert de vitrine au site et ne présente que de quelques photo de produit et de l'horaire de la boulangerie, une description écrit de la boulangerie doit également être présent.
![](https://github.com/MagnesSimon/Web2021/blob/main/image/wiki/Acceuil.PNG?raw=true)
</details>

***

### _**US02: Barre de navigation <br>**_
En tant qu'utilisateur non connecté, je souhaite avoir une barre de navigation afin de naviguer à ma guise sur le site.
<details>
<summary>Détails</summary>
Sur la haut de la page d'accueil, il y aura une barre de navigation contenant tous les onglets du site. Lorsque l'on clique sur un onglet, on est redirigé vers cette partie du site.<br>

_Critères d'acceptation_ <br>
La barre de navigation doit toujours être présentes dans le haut de l'écran, même lorsque l'on scroll.<br>
Si on essaie d'accéder à une page qui nécessite d'être connecté, on est redirigé vers la page de connexion, avec un message indiquant qu'il est nécessaire d'être connecté pour accéder à cette page.<br> 


_Scénario_ <br>
Étant donné que je suis un visiteur du site, lorsque je veux parcourir le site je souhaite une barre de navigation qui me permet d'accéder aux diffèrents fonctionnalités du site plus rapidement. 

_Description_ <br>
Je me trouve sur la page d'accueil et je souhaite m'inscrire, il suffit de cliquer sur "inscription" qui se trouve sur la barre de navigation en haut de la page pour arriver sur la page d'inscription.
</details>

***

### _**US03: Liste des articles**_<br>
En tant qu'utilisateurs, je souhaite pouvoir visionner la liste des articles disponibles afin de savoir ce que la boulangerie propose.

<details>
<summary>Détails</summary> 

La liste se présente sous la forme suivante: <br>
pour chaque article, il y a une image, avec le nom de l'article en dessous, et le prix de l'article à coté du nom.<br>
Un petit bouton se trouve également à coté de l'image, l'utilité de celui-ci est détaillé dans la user storie 4.<br>
En haut de la page se trouve une barre de recherche permettant de chercher un article en particulier. Une API articles sera nécessaire pour le fonctionnement de la page, obtenir les données via un GET sur "url/articles" renvoie toutes les informations nécessaire (nom de l'article, prix, catégorie de l'article, description et sa photo) sur toute les articles.

_Critère d'acceptation:_<br>
L'accès à cette fonctionnalités ne nécessite pas d'être connecté. <br>
Sur la page d'accueil, un bouton "listes des articles " est présent. Lorsque l'on clique sur celui-ci, l'utilisateur est redirigé vers une nouvelle page affichant une liste reprenant tout les articles proposé à la vente et à la commande dans la boulangerie. 

_Scénario_ <br>
Étant donné que je suis un visiteur, lorsque j'arrive à cette page, je voudrai une liste qui s'affiche, lorsque je clique sur les différentes numéros de pages alors la liste s'actualise et change pour passer à la page souhaité.

_Description_ <br>
En arrivant sur la page des articles, en tant que visiteur du site, je pourrais voir toutes les articles proposées avec leur information à coté comme leur nom, une photo et le prix, si je suis un utilisateur, un bouton sera présent pour ajouter l'article dans mon panier de commande.
![](https://raw.githubusercontent.com/MagnesSimon/Web2021/main/image/wiki/Commande.PNG)
</details>

***

### _**US04: Inscription <br>**_
En tant qu'utilisateur, je souhaite pouvoir m'inscrire afin de posséder un compte sur le site de la boulangerie. <br>
<details>
<Summary>Détails</summary>

_Critère d'acceptation:_<br>
L'inscription se fait à l'aide d'un petit bouton indiquant son rôle en haut à droite de la page d'accueil, il doit redirigé les utilisateurs vers une page présentant un formulaire où l'utilisateurs peut encoder ses informations suivante:
* Le nom
* Le prénom
* L'adresse mail
* Le numéro de téléphone
* Le mot de passe
* Un champ permettant de confirmer le mot de passe
* Un captcha pour vérifié que l'utilisateurs n'est pas un robot 

L'adresse mail et le numéro de téléphone seront unique dans la base de données donc si l'un d'eux y est déjà présent, l'inscription sera refusée. <br>
Si le formulaire n’est pas rempli correctement, le bouton "confirmer l'inscription" n’est pas cliquable. 
En cas de problème au niveau de la complétion du formulaire, le site web affichera un pop-up contenant un message d’erreur.
Lors de l’envoi, un pop-up avec le message « inscription complété. » et lorsque le bouton ‘ok’ du pop-up est cliqué, la page se rafraichi.

_Scénario_ <br>
Étant un visiteur du site et souhaitant avoir un compte, lorsque je remplie le formulaire d'inscription et que je confirme alors je suis inscrit avec le compte que j'ai choisi.

_Description_ <br>
Je suis un visiteur du site et je souhaite m'inscrire pour obtenir toutes les fonctionnalités du site, j'arrive sur la page d'inscription du site qui ressemblera à la maquette ci-dessous et j'entrerais tous les champs puis je confirmerais les informations pour être inscrit. J'obtiendrai un pop-up de confirmation.
![](https://github.com/MagnesSimon/Web2021/blob/main/image/wiki/Inscription.PNG?raw=true)
</details>

***

### _**US05: Connexion<br>**_
En tant qu’utilisateur, je souhaite pouvoir me connecter à mon compte sur le site, afin d'avoir accès à toutes les fonctionnalités de celle-ci.

<details>
<Summary>Détails</summary>

La connexion devrait se faire à partir d’un bouton présent sur le site web, il doit rediriger les utilisateurs à une page de connexion présentant un formulaire où ils pourront rentrer leur adresse mail et leur mot de passe afin de pouvoir avoir accès à leur compte ainsi qu'un bouton "inscription" redirigeant vers la page d'inscription.

_Critère d'acceptation:_<br>
Si l’un des champs n’est pas complet, le bouton de connexion n’est pas cliquable.<br>
Si l’adresse mail n’est pas connue, le site affiche un pop-up avec l’information « mail inexistant vous devez créer un compte. ». <br>
Si l’adresse est correcte, mais que le mot de passe est incorrect, le site affiche un pop-up avec l’information « mot de passe incorrect. ». <br>
Lors de l’envoi, un pop-up s’affiche avec le message « connexion… » lorsque le bouton ‘ok’ du pop-up est cliqué, la page se rafraichi et un bouton de déconnexion apparait.<br>
Si je me connecte avec un compte dit "administrateur", je deviens un utilisateur de type "administrateur du site" et ai accès aux fonctionnalité réservée à ce type d'utilisateur.

_Scénario_ <br>
Étant donné que je possède normalement un compte et voulant m'y connecté, lorsque je remplie mon mail et mon mot de passe correspondant alors je suis connecté avec mon compte.

_Description_ <br>
Je me suis inscrit au site et je souhaite me connecté, la page sera semblable à la maquette ci-dessous, j'entre les information correspondant à mon compte et je valide, j'obtiendrais un pop-up de confirmation et je serai redirigé à la page d'accueil mais en tant qu'utilisateur connecté.
![](https://github.com/MagnesSimon/Web2021/blob/main/image/wiki/Connexion.PNG?raw=true)

</details>

***

### _**US06: Ajout au panier**_<br>
En tant qu'utilisateur, je souhaite pouvoir, depuis la liste des articles , ajouter un article à mon panier afin de préparer ma commande.

<details>
<summary>Détails</summary>

Depuis la page "liste des articles", un bouton "ajout de panier" est présent à coté de chaque article, lors du clic sur un de ces boutons, un texte s'affiche pendant quelques secondes pour confirmer l'ajout de l'article au panier et notifier l'utilisateur que l'article a bien été ajouté.

_Critère d'acceptation:_<br>
Le bouton "ajout de panier" n'est pas affiché si l'utilisateur n'est pas connecté à un compte.

_Scénario_ <br>
Étant donné que je suis un utilisateur du site, lorsque je veux ajouter un article dans mon panier je souhaite bouton à côté de l'articles en question qui me permet d'ajouter l'article au panier. Une fois le bouton cliqué, un texte apparaît pour m'indiquer l'ajout.

_Description_ <br>
Je souhaite ajouter au panier, il suffit de me connecter si j'ai un compte, d'aller à la page des articles et de cliquer sur un bouton "ajout de panier" se trouvant à côté des articles que je souhaite acheter.
</details>

***

### _**US07: Valider la commande**_<br>
En tant qu'utilisateur connecté, je souhaite pouvoir envoyé la commande de mon "panier" au boulanger afin de valider ma commande.

<details>
<summary>Détails</summary>

Lorsque l'on est dans son panier, un bouton "Commander" est disponible et lorsque l'on clique dessus, nous avons une fenêtre s'ouvre affichant un récapitulatif des articles commandé, leurs quantité et le prix de chaque articles, ainsi que le prix total.<br>
Un calendrier est présent pour que l'utilisateur sélectionne un jour de retrait de la commande.<br>
Au bas du récapitulatif, se trouve champ radio permettant de choisir la tranche horaire (périodes de 1h) ou l'utilisateur souhaite venir retirer sa commande à la boulangerie.<br>
Au bas de la fenêtre, un bouton valider est présent. Lorsque l'on clique sur "Valider", La commande est envoyée vers la base de données.

_Critères d'acceptation_ <br>
L'utilisateur doit être connecté. <br>
Le panier doit contenir au moins un élément. <br>
Un tranche horaire doit être sélectionnée afin de pouvoir cliqué sur le bouton "Valider".

_Description_ <br>
Je suis sur de vouloir acheter les produits mis dans mon panier, il suffit d'appuyer sur le bouton valider de mon panier qui se trouve sur la barre de navigation et ma commande sera valider, il suffira ensuite d'aller chercher et payer ma commande en allant dans la boulangerie.
</details>

***

### _**US08: Page de contact**_<br>
En tant que visiteur, je souhaite envoyer un message en cas de problème ou de bug rencontré sur le site.

<details>
<summary>Détails</summary>

Une page de contact sera présent avec un formulaire qui demanderont les informations suivante :

* nom/prénom
* adresse mail
* message

_Critères d'acceptation:_ <br>
La page de contact sera accessible via un bouton contact présent sur la barre de navigation, il redirigera vers une page présentant un formulaire où l'utilisateurs peut encoder les informations suivante: <br>

* Nom/Prénom
* Adresse mail
* Un message

Il ne faudra pas être connecté pour pouvoir envoyer un message, lorsque qu'on clique sur submit le message sera envoyé avec l'adresse et le prenom et nom sur notre adresse mail, et un pop up avec "message envoyé s'affichera.

_Scnénario_ <br>
En tant que  un visiteur du site, je souhaite pouvoir envoyer un message en cas de problème ou de bug rencontré sur le site sans devoir me connecter et sans devoir m'inscrire, en cliquant sur le bouton confirmer 

_Description_ <br>
Je suis visiteur du site je souhaite reporter un bug ou envoyer un message en cas de problème, j'arrive sur la page de contact et je remplirai le formulaire et je confirmerai l'envoie, j'obtiendrai un pop-up "message envoyé" 

</details>

***

### _**US09: Suppression d'article à la liste**_<br>
En tant qu'administrateur du site, je souhaite pouvoir supprimer un article de la liste des articles afin de ne plus le proposer à mes clients.

<details>
<summary>Détails</summary>

En mode administrateur, lorsque je suis  sur la page "Liste des articles", si je clique sur un article, le détails de celui-ci s'affiche et un bouton est présent permettant de supprimer définitivement l'article de la liste. Lors du clic sur ce bouton, un avertissement apparait avec un message annonçant que cette action est définitive, un bouton est présent pour confirmer la décision. Lors du clic sur le deuxième bouton, l'article est supprimé de la liste.

_Critères d'acceptation:_ <br>
Cette fonctionnalité n'est accessible qu'en "mode administrateur".<br>
Lorsqu'un article est supprimé, il n'apparait plus dans la liste des articles.<br>

_Description_ <br>
sur la page de commande, un bouton "supprimer" sera présent à côté des articles pour les supprimer, en cliquant sur ce bouton un pop-up de validation apparait et l'article sera supprimé.
</details>

***

### _**US10: Liste des commandes**_<br>
En tant qu'administrateur, je souhaite avoir une liste des commandes qui ont été effectuée afin de préparer ces commandes.

<details>
<summary>Détails</summary>

Lorsque l'on est connecté en mode "administrateur" sur le site, un onglet supplémentaire "Listes des commandes" apparaît dans la barre de navigation. <br>
Dans cet onglet, sera affiché sous forme de liste, toutes les commandes qui ont été effectuée sous forme de liste. Les commandes sont trié par ordre chronologique de quand elles ont été effectuées. <br>
Chaque élément de la liste donne les informations suivantes: 
* Jour de retrait de la commande.
* Heure de passage de la commande.
* Tranche horaire de retrait de la commande.
* Coordonnées de la personne qui passe la commande. (Nom, prénom, mail, téléphone non obligatoire). 
* L'état de la commande (en cours, terminé, prise par le client)

Lorsque l'administrateur clique sur une commande, une fenêtre s'ouvre affichant les détails de cette commande (Les articles commandés, leurs quantités, les commentaires éventuels).

_Critères d'acceptation_ <br>
L'utilisateur doit être connecté avec un compte administrateur pour accéder à l'onglet "Liste des commandes". <br>

_Description_ <br>
En allant sur la page des commandes, l'administrateur pourra voir un historique de toutes les commandes faite.

</details>

***

### _**US11: Changer l'état d'une commande**_<br>
En tant qu'administrateur, je souhaite pouvoir changer l'état d'une commande afin de savoir si une commande est préparée ou non.

<details>
<summary>Détails</summary>

Dans la liste des commande, lorsque l'on clique sur la case "état de la commande", une fenêtre apparait avec un champ radio avec trois possibilités:
* Non préparée
* Prête
* Retirée par le client

_Critères d'acceptation:_ <br>
De base, les nouvelles commandes sont dans l'état "Non préparée".
Chaque jour, à une heure précise (fermeture de la boulangerie), les commandes dans l'état "Retirée par le client" sont supprimées du système.

_Description_ <br>
L'administrateur pourra changer les états des commandes avec un bouton qui affichera plusieurs choix d'état.

</details>

***

### _**US12 : captcha pour contact**_<br>
En tant qu'administrateur du site je veux des captcha pour contact, pour ne pas me faire spam

<details>
<summary>Détails</summary>

Dans la page de contact, un captcha s'y trouve et doit être valider pour envoyer un message

_Critères d'acceptation:_ <br>
Tant que la catpcha est pas validé, on ne peut pas envoyer le message

</details>

***

### _**US13 : filtre pour la liste des articles**_<br>
En tant que visiteur, je voudrai un moyen pour filtrer les différentes catégorie des articles pour trouver plus facilement les produits que je recherche.

<details>
<summary>Détails</summary>

Sur la page article, des boutons radio s'y trouve et permettent de choisir les différentes catégories

_Critères d'acceptation:_ <br>
La liste change selon la catégorie choisie.

</details>

***

### _**US14 : Retirer du panier**_<br>
En tant qu'utilisateur connecté, je souhaite pouvoir retirer un article de mon panier afin de corriger ma commande.

<details>
<summary>Détails</summary>

Lorsque l'on se trouve sur son panier, et qu'il y a des article dans ce panier, un bouton retirer du panier est présent. Lorsque je clique dur ce bouton, l'article sélectionné se retrouve enlever de mon panier. La page est rafraichie et le panier apparait sans l'article que j'ai enlever du panier.

_Critère d'acceptation:_ <br>
* Le panier ne doit pas être vide.