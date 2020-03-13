Debongnie Nathan									13/03/2020
Luyckx Matthieu									Groupe 6
Pastori Lucas

Administration Systèmes et Réseaux :
Analyse de la Sécurité.


Afin de d’être prêt en cas de problèmes, voici une série de problèmes qui pourraient êtres rencontrés lors de la mise en place de nos VPS ou des services les composants.
Ce fichier sert principalement à mettre en avant et à anticiper ces différents problèmes afin de ne pas être pris de court en cas de réalisation de l’un d’entre eux.

Risques encourus par VPS / DOCKER:
1. Hacking du VPS lors de l’entrée des identifiants / mot de passe si ils ne sont pas protégés.
2. Malware au niveau des dockers (mauvais dockers).
3. BruteForce sur quasiment n’importe quelle information d’enregistrement.

Contre-mesures :
1. Mise en place d’une configuration SSH
2. Vérifier les / être sûr des dockers (pas d’autres idée actuellement)
3. Mise en place de Fail2Ban .



Risques encourus par les services déployés :
1. Attaque du site web. (DDOS)
2. Entrées dans la base de données.
3. hacking d’infos au niveau du service de MAIL.
4. Mail phishing

Contres-mesures:
1. *
2. Mise en place de firewall empêchant l’accès au VPS le contenant.
3. *
4. Mise en place d’un système de “spam” et autres au niveau de la boîte mail.




