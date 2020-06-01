## Installation :
Récupérer l'image 
 - `docker pull inkmonster/admin:asterisk`

démarrer l'image 
 - `docker run -dit -p 5060:5060 --name voip inkmonster/admin:asterisk`

## Configuration : 
Remplacer les fichiers à l'intérieur du docker se trouvant dans /etc/asterisk par [ceux-ci](https://github.com/PastoriLucas/admin-groupe-6/tree/master/asterisk)

Après avoir modifier les fichiers
 - `service asterisk restart`

## Plan de numérotation
| Cadre       |       Id       |                          Utilisateurs                         | Droits des utilisateurs                                                                                                                                            |
|-------------|:--------------:|:-------------------------------------------------------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Ouvrier     | 1001 1002 1003 |                Atelier Hangar Voicemail Ouvrier               | Ils ne peuvent appeler qu'en interne                                                                                                                               |
| Commerciaux |      2001      |                    Commerciaux et Voicemail                   | Ils peuvent appeler en interne et en externe                                                                                                                       |
| Comptables  | 3001 3002 3003 | Bureau comptables Comptable 1 Voicemail Comptable 2 Voicemail | Ils peuvent joindre en interne et en externes                                                                                                                      |
| Direction   |      4001      |                     Directeur et Voicemail                    | Les appels entrant pour le directeur doivent être redirigé vers la secrétaire. Il peut joindre en interne et en externe. Il peut appeler tout le monde en interne. |
| Secrétaire  |      5001      |                    Secrétaire et Voicemail                    | Il peut contacter n'importe qui et les appels de l'extérieur lui parviennent aussi                                                                                 |

## TroubleShooting
Certaines commande peuvent être utile pour troubleshooter asterisk une fois dans le CLI (commande : "asterisk -rvvv") de celui-ci

* sip show peers
* sip set debug on
