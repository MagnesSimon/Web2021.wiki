# Configuration serveur

Le serveur que nous utilisons pour la base de données, le serveur web et Asterisk est le même. Il s'agit d'un serveur en linux (Ubuntu 18.04 LTS) hébergé chez OMGServ.<br>
Nous avons choisis ce fournisseur car Gaëtan avait déjà un serveur chez eux et donc une réduction lorsque nous avons commandés.<br>
Le serveur est relativement léger (2 Go RAM) et ne pourra pas soutenir une charge importante dans le cas où notre application serait commercialisée.

Afin d'avoir un serveur toujours à jour, il est mis à jour tous les mercredis et redémarré juste après et ce afin qu'il soit pleinement opérationnel pour la démonstration ou le coaching du jeudi matin.

Les différents programmes qui ont été installés sont : 
- git (2.17.1)
- nano (2.9.3)
- nodeJS (12.16.0)
- Angular (9.1.12)
- fail2ban (0.10.2)
- mysql-server (14.14)
- apache2 (2.4.29)
- docker (19.03.13)
- asterisk (16.15.0)
- jenkins (2.249.3)
- java  (1.8.0_275)
- certbot (0.27.0)

# Sécurité

VPS sécuriser avec un mot de passe et un nom d'utilisateur, la base de données MySQL est également sécuriser avec un mot de passe.

## Sécurité serveur
Ports ouverts : 
- 22 pour la connexion ssh
- 80 pour le script PHP
- 1720 pour Asterisk
- 2000 pour Asterisk
- 3000 pour l'API
- 4200 pour le site web
- 8080 pour le monitoring et paramétrage de Jenkins<br>
Tout les ports sont en TCP.<br>
![Port scanner](https://user-images.githubusercontent.com/50208294/102093886-f75f6880-3e21-11eb-94ac-1f264b9b25a1.PNG)


Pour bloquer des adresses IP malveillantes, nous avons installé Fail2Ban sur notre serveur pour éviter qu'une attaque brute force soit utilisée sur notre connexion SSH.

Nous n'utilisons pas d'utilisateur root pour avoir accès à notre serveur mais un compte non administrateur. Pour pouvoir modifier le serveur, on doit passer par la commande _sudo_ .