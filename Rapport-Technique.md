# Rapport Technique

## 1) Introduction

Ci-dessous sont répertoriées l'état d'avancement des différents service que nous avons instaurés dans le cadre de ce projet.

## 2) Serveur Web :
Notre serveur web tourne et est fonctionnel dans Ubuntu grâce au docker d’Apache.
Le docker du serveur DNS quant à lui est également fonctionnel, nous avons enfin réussi à régler le soucis après plusieurs heures de recherche. Il aura fallu recommencer le docker depuis le début pour avoir enfin un résultat fonctionnel. Tout cela est dû au port 53 qui n'était pas ouvert pour UDP.

### Schéma Réseaux Woodytoys :
Au niveau de notre Schéma réseaux, nous possédons une première zone qui est notre DMZ contenant tout les services répondant à des requêtes venant de l'extérieur(DNS, Mail, VOIP,etc…). Nous avons ensuite le réseau local qui lui contient les serveurs ne recevant pas de requêtes de l'extérieur. Et un dernier réseau comprenant les Vlans ainsi que les machines appartenant à l’entreprise.

### Schéma prototype :
Pour le schéma prototype, Nous avons décidé de créer un VPS pour les Vlans, un vps pour tout ce qui concerne la DMZ (SAUF le site b2b) et un vps pour le réseaux local, la base de données et le site b2b. le choix du derniers VPS a été fait de telles manières à ce que le b2b n’aie pas de problèmes à contacter la base de données.

## Difficultés rencontrées :
	
La principale difficulté a été l'installation du serveur DNS (bind9). La raison principale est que nous avons sous estimés le temps que son installation allait prendre et la complexité de celle-ci. En effet, nous n’avons toujours pas fini l’installation de son image docker.
