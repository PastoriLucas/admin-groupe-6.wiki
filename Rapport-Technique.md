# Rapport Technique

## Présentation du projet :

Lors de cette première session l’objectif était d’installer un serveur web ainsi qu’un serveur DNS. La majorité de la mission a été de bien comprendre ce qui était demandé et la réflexion autour de tout cela. Comme première étape, nous avons dû installer une machine virtuelle pour simuler Ubuntu et faire nos premiers tests. Par après il nous a fallu installer docker dans notre Ubuntu afin de pouvoir utiliser les Dockerfiles nous permettant de faire tourner nos serveurs.

## Etat actuel :

### Serveur Web :
Notre serveur web tourne et est fonctionnel dans Ubuntu grâce au docker d’Apache.
Le docker du serveur DNS quant à lui est installé mais ne fonctionne pas.. *Bien qu'ayant passé des heures à chercher ce qu'il n'allait pas, nous n'arrivons pas à cibler le problème concret qui nous fait face, et n'arrivons donc toujours pas à faire marcher le DNS.*

### Schéma Réseaux Woodytoys :
Au niveau de notre Schéma réseaux, nous possédons une première zone qui est notre DMZ contenant tout les services répondant à des requêtes venant de l'extérieur(DNS, Mail, VOIP,etc…). Nous avons ensuite le réseau local qui lui contient les serveurs ne recevant pas de requêtes de l'extérieur. Et un dernier réseau comprenant les Vlans ainsi que les machines appartenant à l’entreprise.

### Schéma prototype :
Pour le schéma prototype, Nous avons décidé de créer un VPS pour les Vlans, un vps pour tout ce qui concerne la DMZ (SAUF le site b2b) et un vps pour le réseaux local, la base de données et le site b2b. le choix du derniers VPS a été fait de telles manières à ce que le b2b n’aie pas de problèmes à contacter la base de données.

## Difficultés rencontrées :
	
La principale difficulté a été l'installation du serveur DNS (bind9). La raison principale est que nous avons sous estimés le temps que son installation allait prendre et la complexité de celle-ci. En effet, nous n’avons toujours pas fini l’installation de son image docker.
