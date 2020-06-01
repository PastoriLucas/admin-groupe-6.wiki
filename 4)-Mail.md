# Mail

La configuration que nous avons a été principalement faite à partir du container 'mailserver' créé par Tomav (https://github.com/tomav/docker-mailserver). Cette configuration contient évidement un service postfix (avec SMTP), mais également beaucoup d'autres service utiles comme Spamassassin (contre le spam), Dovecot (pour la partie IMAP), fail2ban, OpenDKIM et j'en passe. Ce container est vraiment très complet, facile à utiliser et simple à maintenir. Toutes les informations nécessaires à l'utilisation de ce service se trouvent ci-dessous.

## Installation :
Pour pouvoir installer ce service mail, la première chose à faire est de pull l'image docker permettant d'avoir le service mail, grâce à la commande : 
 - `sudo docker pull tvial/docker-mailserver:lastest`

Ensuite, il faudra également aller chercher 3 fichiers qui serviront à la configuration via les commandes suivantes : 
 - `sudo curl -o setup.sh https://github.com/PastoriLucas/admin-groupe-6/blob/master/mail/setup.sh`
 - `sudo curl -o docker-compose.yml https://github.com/PastoriLucas/admin-groupe-6/blob/master/mail/docker-compose.yml`
 - `sudo curl -o env-mailserver https://github.com/PastoriLucas/admin-groupe-6/blob/master/mail/env-mailserver`

Toutes les informations à propos de ces fichier peuvent se trouver sur la page de Tomav : https://github.com/tomav/docker-mailserver

Ensuite, vient le moment de démarrer le container. Pour cela, une seule commande simple suffit : 
  - `sudo docker-compose up -d mail`
Lorsque cette commande aura été lancée, le container sera lancé, et il ne restera plus qu'à ajouter les nouveaux utilisateurs via la commande : 
  - `sudo ./setup.sh email add nom.prenom@wt2-6.ephec-ti.be`
Le mot de passe assigné à cette adresse mail sera demandé immédiatement après l'envoi de cette commande.

Enfin, lorsque les différentes adresses mail auront été ajoutées, il faudra générer la clé DKIM avec la commande 
  - `sudo ./setup.sh config dkim`
Une fois toute cette configuration terminée, il restera à redémarrer le container grâce à la suite de ces commandes : 
  - `sudo docker-compose down`
  - `sudo docker pull tvial/docker-mailserver:latest`
  - `sudo docker-compose up -d mail`

## Configuration : 

La plupart des configurations se trouvent dans le fichier 'env-mailserver'. Chaque ligne est commentée et explique quelles sont les différentes configurations possibles pour chaque service. La configuration du nom de domaine se fait dans les premières lignes, et il suffit de modifier la valeur en fonction de votre besoin.

De plus, pour ajouter un nouvel utilisateur, il suffit d'effectuer la commande ci-dessous :

 - `sudo ./setup.sh email add nom.prenom@wt2-6.ephec-ti.be`

Pour en supprimer un, il faut effectuer la commande : 
 - `sudo ./setup.sh email del nom.prenom@wt2-6.ephec-ti.be`

Pour cette commande, il vous sera demandé le mot de passe de l'administrateur.

## Maintenance : 
