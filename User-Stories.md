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