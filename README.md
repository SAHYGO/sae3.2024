# Modules Réseaux : SAÉ S2.03

## 1. Gestion des services : systemd

* Consultez le manuel de la commande systemctl : ```man systemctl ```

* Affichez la liste des services démarrés avec la commande : ```systemctl```

* Vérifiez que le service sshd est démarré en faisant une connexion ssh sur votre propre machine : ```ssh 10.31.33.170  ```

* Stoppez le service sshd :  ```systemctl stop sshd ```

* Redémarrez le service sshd :  ```systemctl start sshd ```


## 2. Serveur Web Apache
### 2.1. Configuration de base

* Installez le paquet apache2 :  ```sudo apt install apache2 ```

* Vérifiez le bon démarrage du service apache2 : ```systemctl | grep apache2 ```

* Explorez le contenu du répertoire /etc/apache2 : ```ls /etc/apache2```

* Installation du paquet ACL : ```sudo apt installa acl ```

* On donne l’accès à notre répertoire d’accueil avec la commande : ```sudo setfacl -R -m u : www-data:rX /home/iut ```

*	On donne l’accès à public_html avec la commande : ```sudo setfacl -R -m u : www-data : rX /home/iut/public_html ```

* On affecte les droits par défaut grâce a la commande : ```sudo setfacl -d -m u: www-data:rX /home/iut/public_html ```


### 2.2. Les serveurs virtuels

* Création d'un répertoire de travail mon_serveur : ``` mkdir mon_serveur```

* Donnez les droits d'accès à ce répertoire pour l'utilisateur www-data : ```sudo -R -m u:www-data:rX ~/mon_serveur```

* Copiez le fichier 000-default.conf en <nom_DNS_de_votre_VM>.conf : ```sudo cp 000-default.conf <nom_DNS_de_votre_VM>.conf```

* Activer le site : ``` a2ensite <nom_DNS_de_votre_VM>```

* Rechargez la configuration d'apache avec systemctl : ``` systemctl reload apache2```


Durant cette partie nous avons eu un souci avec la commande ``` ssh ```, qui retourner « Connection refused », donc nous avons relancer la session avec la commande ```systemctl restart ssh ```mais qui n’a pas fonctionner, donc nous avons utilisés la commande ```sudo apt-get –reinstall openssh-server```. Qui n’a toujours pas fonctionne non plus, donc nous avons finis par supprimer complètement openssh server avec la commande ```sudo apt-get purge openssh-server```, puis nous avons installés de nouveau avec la commande ```sudo apt-get install openssh-server```, qui a fini par marché 


## 3. Serveur Web sécurisé https

* Installez si nécessaire les paquets manquants : ```sudo apt-get install libssl-dev openssl ssl-cert ```

* Créez le fichier de configuration du VirtualHost de votre serveur ssl en faisant une copie du fichier default-ssl.conf : ```sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/mon-serveur-ssl.conf```


## 4. Langage de programmation PHP

* Installation PHP : ```sudo apt-get install php```

* Installtion libapache2-mod-php : ```sudo apt-get install libapache2-mod-php```


## 5. Serveur de base de données MySQL

* Intallation du paquet mysql-server : ```sudo apt-get install mysql-server```

* Redémarrez le service mysql : ```sudo systemctl restart mysql ```


## 6. Outil d'administration de bases de données phpMyAdmin

* Installation de phpmyadmin : ``` sudo apt-get install phpmyadmin```

* Redémarrez le service apache2 : ```sudo systemctl restart apache2 ```


## 7. Installation de la plateforme collaborative MediaWiki

* Installation du paquet unzip : ```sudo apt-get install unzip```

* Extraire le paquet du logiciel MediaWiki dans le répertoire /home/iut/mon_serveur : ```wget https://releases.wikimedia.org/mediawiki/1.41/mediawiki-1.41.1.zip ```

* Se connecter à mysql : ```sudo mysql```

* Configuration de la base de données MariaDB/MySQL :
    - ```CREATE DATABASE my_wiki;``` 
    - ```CREATE USER 'wikiuser'@'localhost' IDENTIFIED BY 'database_password';``` 
    - ```GRANT ALL PRIVILEGES ON my_wiki.* TO 'wikiuser'@'localhost' WITH GRANT OPTION;```

* Installation d'extension PHP manquant : ```sudo apt-get install  php-intl```

* Redémarrage de apache2 : ```sudo systemctl restart apache2```

<<<<<<< HEAD
=======
* Exécutez le script d'installation de MediaWiki : [https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:Config_script](https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:Config_script)

* Terminez l'installation et vérifiez le bon fonctionnement en accédant à l'URL de votre machine virtuelle : [https://<nom_DNS_de_votre_VM>.ad-urca.univ-reims.fr](https://<nom_DNS_de_votre_VM>.ad-urca.univ-reims.fr)





>>>>>>> 60df9fff39debcee773bdf16a5a39ccedf504196
