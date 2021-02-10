### Types d'utilisateurs ### <br>
Pour cette application, nous identifions différents type d'utilisateurs: 
* L'utilisateur non connecté
* L'utilisateurs connecté
* L'administrateur (rôle réservé à l'informaticien et au patron de la boulangerie)


### _**US01: Inscription <br>**_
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
Lors de l’envoi, un pop-up avec le message « inscription complété. » et lorsque le bouton ‘ok’ du pop-up est cliqué, la page se rafraichi 
</details>

### _**US02: Connexion<br>**_
En tant qu’utilisateur, je souhaite pouvoir me connecter à mon compte sur le site, afin d'avoir accès à toutes les fonctionnalités de celle-ci.

<details>
<Summary>Détails</summary>

_Critère d'acceptation:_<br>
La connexion devrait se faire à partir d’un bouton présent sur le site web, il doit rediriger les utilisateurs à une page de connexion présentant un formulaire où ils pourront rentrer leur adresse mail et leur mot de passe afin de pouvoir avoir accès à leur compte ainsi qu'un bouton "inscription" redirigeant vers la page d'inscription. <br>
Si l’un des champs n’est pas complet, le bouton de connexion n’est pas cliquable.<br>
Si l’adresse mail n’est pas connue, le site affiche un pop-up avec l’information « mail inexistant vous devez créer un compte. ». <br>
Si l’adresse est correcte, mais que le mot de passe est incorrect, le site affiche un pop-up avec l’information « mot de passe incorrect. ». <br>
Lors de l’envoi, un pop-up s’affiche avec le message « connexion… » lorsque le bouton ‘ok’ du pop-up est cliqué, la page se rafraichi et un bouton de déconnexion apparait.
</details>

### _**US03: Liste des produits**_<br>
En tant qu'utilisateurs, je souhaite pouvoir visionner la liste des produits disponibles afin de savoir ce que la boulangerie propose.

<details>
<summary>Détails</summary>

_Critère d'acceptation:_<br>
L'accès à cette fonctionnalités ne nécessite pas d'être connecté. <br>
Sur la page d'accueil, un bouton "listes des produits" est présent. Lorsque l'on clique sur celui-ci, l'utilisateur est redirigé vers une nouvelle page affichant une liste reprenant tout les produits proposé à la vente et à la commande dans la boulangerie. 

La liste se présente sous la forme suivante: <br>
pour chaque produit, il y a une image, avec le nom du produit en dessous, et le prix du produit à coté du nom.<br>
Un petit bouton "+" se trouve également à coté de l'image, l'utilité de celui-ci est détaillé dans la user storie 4.<br>
En haut de la liste se trouve des onglets cliquable (un par catégorie) qui permettent de naviguer entre les différentes catégories de produit. (Pain, pâtisserie, viennoiserie, divers). <br>
En haut de la page se trouve une barre de recherche permettant de chercher un produit en particulier.
</details>

### _**US04: Ajout au panier**_<br>
En tant qu'utilisateur, je souhaite pouvoir, depuis la liste des produits, ajouter un produit à mon panier afin de préparer ma commande.

<details>
<summary>Détails</summary>

_Critère d'acceptation:_<br>