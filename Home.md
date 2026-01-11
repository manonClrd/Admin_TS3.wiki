Welcome to the Admin_TS3 wiki!
Welcome to the Admin_TS2 wiki!
# Troubleshooting exercice 3:
* Colard Manon
* 15/12/2025
* Usage des IAG : correction des formulations de phrases et orthographe, demande d'explications de certaines commandes.

## 1. Bug Report


Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

* Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette * dernière dispose d'une connectivité Internet.
* Démarrer les deux postes clients et les deux serveurs.
* Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
* Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
* Sur le serveur WEB : Lorsqu’on charge un module, un lien symbolique est créé depuis le répertoire /etc/apache2/mods-enabled vers le 
   répertoire/etc/apache2/mods-available.  
   Dans ce répertoire, vous devriez voir apparaitre les fichiers suivants, signe que les modules correspondants sont activés :
    >  * mpm_prefork.load
    >  * authz_core.load
    >  * dir.load 
   Si le répertoire mods-enabled ou ces fichiers ne sont pas présents, voici la procédure pour les réactiver:
      > * mkdir /etc/apache2/mods-enabled
      > * a2enmod mpm_prefork
      > * a2enmod authz_core
      > * a2enmod authz_core
      > * a2enmod dir


Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :

<img width="501" height="365" alt="image" src="https://github.com/user-attachments/assets/8fb19ab0-3d25-46d7-9173-0cac4b2eecd4" />



* Pour mettre en évidence le bug, on inscrit la commande: links http://www.woodytoys.lab/index.html

<img width="409" height="287" alt="image" src="https://github.com/user-attachments/assets/739b5551-34d5-4e9a-8de2-2c64f98d0c2b" />


--> nous atterrissons sur la page d'accueil par défaut qui est celle du site et non du blog.


## 2. Collecte des symptômes 
Nous avons vérifié plusieurs points, étape par étape :

### 1. La connexion à internet fonctionne-t-elle?
--> on fait: ping 8.8.8.8 depuis le pc "direction"

<img width="433" height="242" alt="image" src="https://github.com/user-attachments/assets/940672ab-7614-4fc0-9a91-df7787c9a88e" />

--> ça fonctionne, on en conclue que la connectivité n'est pas le problème.

### 2. on vérifie que la résolution DNS est fonctionnelle:
--> commande: ping google.com

<img width="419" height="176" alt="image" src="https://github.com/user-attachments/assets/230be0a4-f554-4d6f-a705-9204973eb647" />

--> le DNS est fonctionnel, il n'est par conséquent pas le problème lors de l'envoie de mail.

### 3.Est ce que le SMTP fonctionne?
Pour le savoir, on vérifie si on arrive a joindre le serveur mail sans avoir besoin de résolution DNS
--> commande "telnet 192.168.0.5 25"

<img width="244" height="59" alt="image" src="https://github.com/user-attachments/assets/3fa494f6-1bd9-40dd-b464-0bc65b803f62" />


### 4. Sait on joindre mail.woodytoys.lab?
--> commande: "nslookup mail.woodytoys.lab"

<img width="269" height="95" alt="image" src="https://github.com/user-attachments/assets/7f1f6d99-534c-4b1d-bbea-81d173f69df3" />

--> le resolveur ne trouve pas mail.woodytoys.lab.

la trace wireshark ici nous le montre aussi:

<img width="554" height="265" alt="image" src="https://github.com/user-attachments/assets/d28c658e-06d0-4ffc-a3d4-e2eddbd4cd83" />


## 3. Identification et description du problème 

## 4.Proposition de solution

