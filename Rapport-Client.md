Debongnie Nathan									13/03/2020
Luyckx Matthieu									Groupe 6
Pastori Lucas

Administration Systèmes et Réseaux :
Rapport Client


Cahier des charges

WoodyToys, une petite entreprise fabriquant des jouets en bois, désire renouveler ses serveurs qui se font vieux. Nous avons donc été appelé dans le but de concevoir le nouveau réseau de l’entreprise. Le but sera donc d’installer tous les systèmes adéquats pour permettre à cette entreprise d’avoir une installation réseau de meilleure qualité.

Traduction des besoins en langage informatique

Plusieurs points clés assureront le bon suivi de la création et de la mise en place du nouveau réseau. Les voici détaillés dans un langage plus informatique 
Le premier point clé de cette conception sera la mise en place de la résolution DNS. 

Ensuite, une infrastructure web devra être installée. Bien que cette entreprise fonctionne en B2B, la gestion de clients, la gestion des commandes, la gestion des stocks ainsi que l’organisation de la production sera gérée par un outil ERP web, qui serait uniquement accessible via un réseau interne à l’entreprise. Face à cela, un site web propre à l’entreprise (www.woodytoys.be) dans lequel celle-ci présente ses produits au grand public sera mis en place. Dans un deuxième temps, un site de vente en ligne (b2b.woodytoys.be, uniquement accessible par les revendeurs) sera mis en place, afin que ces derniers puissent passer leurs commandes sur internet.

Dans un troisième temps, un service mail devra être mis en place. En effet, l’entreprise confère à chaque employé une adresse mail (sous forme nom.prenom@woodytoys.be). WoodyToys met également à disposition du client 2 adresses mail plus générique :
contact@woodytoys.be, géré par la secrétaire
b2b@woodytoys.be, géré par les commerciaux.
	Les employés de cette entreprise seront en mesure de consulter leurs mails au 
	travail bien évidemment, mais également lors de leurs déplacement ainsi qu’à leur 
	domicile.

Enfin, le dernier point dans la conception du réseau de l’entreprise sera la création d’un service de téléphonie IP. En effet, les différents départements doivent pouvoir se contacter entre eux, et certains doivent également pouvoir contacter l’extérieur et recevoir des appels. Ci-dessous, une liste détaillée montrant les différentes configurations téléphoniques:
Un accès VoIP doit être établi depuis l’extérieur pour que les clients puissent contacter l’entreprise via l’adress contact@woodytoys.be.
Les ouvriers doivent posséder un téléphone IP dans leur atelier/hangar pour pouvoir contacter les différents départements de l’entreprise.
La secrétaire possède un ordinateur sur lequel est installé un softphone, lui permettant de contacter n’importe qui d’autre.
Le service comptable, qui est séparé en deux bureaux distincts, possède un seul numéro, qui redirige vers le premier comptable disponible. Quant à ceux-ci, ils peuvent joindre n’importe qui à l’extérieur, ainsi que n’importe qui en interne, mis à part le directeur.
Le directeur, lui, possède un numéro qui permet d’appeler n’importe qui, sans exception, que ce soit en interne ou en externe. Par contre, personne ne peut le joindre directement. Quiconque désirant joindre le directeur devra transiter par la secrétaire

En plus de tout cela, tous les employés se doivent de posséder un boîte vocale, permettant d’enregistrer les messages si ceux-ci ont raté un/plusieurs appels pour quelconque raison.

De plus, il nous est demandé de préparer au mieux, au niveau téléphonique, une potentielle fusion découlant du rachat d’une entreprise concurrente par WoodyToys. Dès lors, il faudra fusionner les deux plans d’adressage, tout en effectuant un minimum de changements au plan initial de l’entreprise. Il faudra également penser que les deux serveurs téléphoniques devront se contacter mutuellement, au travers également d’un nouveau plan d’adressage.

Propositions de solutions techniques

Pour le service de containers, nous avons choisi Docker. Le service Web sera quant à lui desservi par Apache, et enfin, le service DNS fonctionnera via Bind9.

Choix et justifications de la solution
Docker:
Docker est tout simplement le meilleur dans le domaine, il n’a pas de concurrence directe.
Apache: 
Apache est statique basé sur fichier
Permet des configurations supplémentaires
	Possède des modules supplémentaires chargeables dynamiquement 
(simplement via un téléchargement de fichier).
	Apache a une excellente sécurité.

	Bind9: 
		Bind9 est le seul dans le milieu, il n’a aucune concurrence.


Schéma Réseau WoodyToys


Schéma Prototype	
	
