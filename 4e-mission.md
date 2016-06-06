Welcome to the configs wiki!

#Mettre en place un service de fichiers

##Owncloud:

###installer owncloud et php
sudo apt-get install lamp-server^ php5-gd php5-json php5-curl php5-intl php5-mcrypt php5-imagick -y

sudo apt-get  install wget
wget https://download.owncloud.org/community/owncloud-9.0.2.tar.bz2
tar xvfj owncloud-9.0.2.tar.bz2


###créer les dossiers nécessaires
sudo mkdir -p /var/www/cloud.loc/{logs,ssl}


###déplace owncloud dans le dossier
sudo mv owncloud /var/www/cloud.loc/


###modifier les authorisations d'accès
sudo chown -R www-data:www-data /var/www/cloud.loc/owncloud
sudo chmod -R 755 /var/www/cloud.loc/owncloud

###créer cloud.loc et ssl-cloud.loc
cd && ls /var/www/cloud.loc

###configuration de owncloud (avec une copie)

sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/ssl-cloud.loc.conf
sudo nano /etc/apache2/sites-available/ssl-cloud.loc.conf
sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/cloud.loc.conf
sudo nano /etc/apache2/sites-available/cloud.loc.conf


###pour enregistrer la configuration
  sudo a2ensite cloud.loc.conf && sudo service apache2 restart
sudo a2enmod rewrite ssl headers && sudo service apache2 restart

###créer la base de données
mysql -u root –p
* CREATE DATABASE owncloud;
* GRANT ALL ON owncloud.* TO 'owncloud'@'localhost' IDENTIFIED BY 'owncloud';
* FLUSH PRIVILEGES;