Afin de tester mon script, j’ai créé une machine virtuelle Ubuntu 22.04 (en accès par pont), appelée “SRVLX01”, avec comme utilisateur principal “tssr”.
Dans un premier temps, je crée le fichier script en l’appelant install.sh avec la commande sudo touch.
Pour rendre le fichier exécutable, je fais la commande “sudo chmod +x install.sh”.
Je commence par créer le document root permettant de créer le chemin pour la configuration glpi.
 
Ensuite, j’écris les commandes d’installation d’apache (serveur web) et de vsftpd (serveur FTP). J’ai installé les dépendances utiles (PHP, mariadb pour les bases de données, etc) ainsi que net-tools afin que nos configurations des serveurs se fassent sans erreurs. 

Je crée la base de données glpi, et attribuer les droits à l’utilisateur glpi@tssr.info
 
Après l’installation du serveur web et du serveur FTP, j’installe GLPI qui sera lié au serveur web afin d’afficher l’interface web.
 
J’en profite pour créer un fichier de type “ReadMe” dans le but de répertorier les technologies installées via ce script.
 


Ensuite, je configure le serveur web apache 2.

 

Cette configuration permet :
•	La définition du chemin d’accès au dossier de configuration du serveur
•	Définition du port 80 pour établir le HTTP
•	La mise en ligne du site “glpi.tssr.info” et de “intranet.tssr.info”
Enfin, j’ai ajouté une règle permettant au serveur FTP de laisser des échanges entre différents ports
 
Notre fichier de script terminé, j’ai pu lancer le script avec la commande sudo ./install.sh
 

On peut remarquer également l’installation de tous les paquets et configurations dépendants du script que j’ai créé.

En tapant sur ma barre de recherche “glpi.tssr.info”, je tombe sur l’interface de glpi.

 





