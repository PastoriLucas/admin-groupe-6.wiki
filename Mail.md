## Installation :
Pour pouvoir installer ce service mail, la première chose à faire est de pull l'image docker qui se trouve sur notre Docker Hub grâce à la commande : 
    sudo docker pull tvial/docker-mailserver:lastest
Ensuite, il faudra également aller chercher 3 fichiers qui serviront à la configuration via les commandes suivantes : 
    sudo curl -o setup.sh https://github.com/PastoriLucas/admin-groupe-6/blob/master/mail/setup.sh
    sudo curl -o docker-compose.yml https://github.com/PastoriLucas/admin-groupe-6/blob/master/mail/docker-compose.yml
    sudo curl -o env-mailserver https://github.com/PastoriLucas/admin-groupe-6/blob/master/mail/env-mailserver

Toutes les informations à propos de ces fichier peuvent se trouver sur la page de Tomav : https://github.com/tomav/docker-mailserver

Ensuite, vient le moment de démarrer le container. Pour cela, une seule commande simple suffit : 
    sudo docker-compose up -d mail
Lorsque cette commande aura été lancée, le container sera lancé, et il ne restera plus qu'à ajouter les nouveaux utilisateurs via la commande : 
    sudo ./setup.sh email add nom.prenom@wt2-6.ephec-ti.be
Le mot de passe assigné à cette adresse mail sera demandé immédiatement après l'envoi de cette commande.

Enfin, lorsque les différentes adresses mail auront été ajoutées, il faudra générer la clé DKIM avec la commande 
    sudo ./setup.sh config dkim
Une fois toute cette configuration terminée, il restera à redémarrer le container grâce à la suite de ces commandes : 
    sudo docker-compose down
    sudo docker pull tvial/docker-mailserver:latest
    sudo docker-compose up -d mail
## Configuration : 

## Maintenance : 
