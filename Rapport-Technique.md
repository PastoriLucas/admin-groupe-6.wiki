# Rapport Technique

## Introduction

Ci-dessous sont répertoriées l'état d'avancement des différents service que nous avons instaurés dans le cadre de ce projet.

### 1) DNS :
Notre DNS fonctionne grâce à un container Docker contenant le service Bind9. Nous avons choisi Bind9 tout simplement parce que c'est le plus courant pour configurer un DNS, et on peut même dire que c'est le seul dans le milieu.
Notre serveur web tourne et est fonctionnel dans Ubuntu grâce au docker d’Apache. Le docker du serveur DNS est également fonctionnel. Il aura fallu recommencer le docker depuis le début pour avoir enfin un résultat fonctionnel.
Nous avons donc créé deux Dockers différents pour séparer le SOA externe du SOA interne. Le premier, l'externe, sert à convertir les différents nom de domaines venant de l'extérieur vers des adresses IP propres à Woodytoys. Quant au SOA interne, lui, sert en tant que résolveur pour les différents accès internes à l'entreprise.

### 2)

### Schéma Réseaux Woodytoys :
Au niveau de notre Schéma réseaux, nous possédons une première zone qui est notre DMZ contenant tout les services répondant à des requêtes venant de l'extérieur(DNS, Mail, VOIP,etc…). Nous avons ensuite le réseau local qui lui contient les serveurs ne recevant pas de requêtes de l'extérieur. Et un dernier réseau comprenant les Vlans ainsi que les machines appartenant à l’entreprise.

### Schéma prototype :
Pour le schéma prototype, Nous avons décidé de créer un VPS pour les Vlans, un vps pour tout ce qui concerne la DMZ (SAUF le site b2b) et un vps pour le réseaux local, la base de données et le site b2b. le choix du derniers VPS a été fait de telles manières à ce que le b2b n’aie pas de problèmes à contacter la base de données.

## Difficultés rencontrées :
	
La principale difficulté a été l'installation du serveur DNS (bind9). La raison principale est que nous avons sous estimés le temps que son installation allait prendre et la complexité de celle-ci. En effet, nous n’avons toujours pas fini l’installation de son image docker.
