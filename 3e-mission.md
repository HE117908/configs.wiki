Welcome to the configs wiki!

#Mettre en place un service voip

##Asterisk:

###installer asterisk
> sudo apt-get install asterisk asterisk-config asterisk-core-sounds-fr

###configuration globale d'Asterisk
> sudo nano /etc/asterisk/sip.conf 



###configuration des différents utilisateurs
> sudo nano /etc/asterisk/users.conf  


###configuration du dial plan
>  sudo nano /etc/asterisk/extensions.conf  



###pour enregistrer la configuration
>  service asterisk restart

###console asterisk
> sudo asterisk -rvvvvvv

###dans la console asterisk pour montrer les utilisateurs
>sip show peers

###dans la console asterisk pour enregistrer
> core reload