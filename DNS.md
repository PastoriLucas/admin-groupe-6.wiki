## Installation :
Il faut d'abord télécharger notre image docker  : 

"docker pull inkmonster/admin:extsoa"

Ensuite : 

"docker run -dit -p 5060:5060 --name resolv inkmonster/admin:extsoa


"docker pull inkmonster/admin:
## Configuration : 
### Résolveur
pour configurer le résolveur, il suffit de remplacer les fichiers se trouvant dans /etc ou /etc/bind9 ayant le même nom par ceux se trouvant [ici](https://github.com/PastoriLucas/admin-groupe-6/tree/master/resolveur) sans considérer les fichiers dockerfile et dockerfile.save
### SOA externe
Pour configurer le SOA externe, remplacer les fichiers se trouvant dans /etc/bind par [ceux-ci](https://github.com/PastoriLucas/admin-groupe-6/tree/master/DNS/SOA%20Externe)

### SOA interne 
Enfin, pour configurer le SOA interne, modifier les fichier de /etc et /etc/bind par [ceux-ci](https://github.com/PastoriLucas/admin-groupe-6/tree/master/DNS/SOA%20Interne) sauf pour le dossier zone qu'il faudra créer dans /etc/bind
