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

   Si le répertoire mods-enabled et sites-enabled ou ces fichiers ne sont pas présents, voici la procédure pour les réactiver:
      > * mkdir /etc/apache2/mods-enabled
      > * mkdir /etc/apache2/sites-enabled
      > * a2enmod mpm_prefork
      > * a2enmod authz_core
      > * a2enmod mime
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

<img width="379" height="142" alt="image" src="https://github.com/user-attachments/assets/e7927f31-8502-4381-bd2d-4e66ba374889" />

### 2. on vérifie que la résolution DNS est fonctionnelle:
--> commande: ping WWW.woodytoys.lab

<img width="396" height="287" alt="image" src="https://github.com/user-attachments/assets/b5ee9f7f-a991-4f16-8684-640349c0531a" />


--> le DNS est fonctionnel, il n'est par conséquent pas le problème.

on a aussi fait une capture wireshark de la commande:

<img width="928" height="514" alt="image" src="https://github.com/user-attachments/assets/7c40466a-6e21-43d0-a1b5-299e171dcb9a" />

<img width="682" height="377" alt="image" src="https://github.com/user-attachments/assets/91ae5c8d-90ff-4b3d-99af-04e35fbbbebf" />

--> HTML = http://www.w3.org/1999/xhtml

### 3.Est ce qu'on sait faire la même chose pour contacter blog.woodytoys.lab?

--> commande: ping blog.woodytoys.lab

<img width="404" height="142" alt="image" src="https://github.com/user-attachments/assets/20353f5e-abc6-4e40-8a60-05df79b19d74" />

--> cela fonctionne aussi.

On a aussi fait une capture wireshark de la commande:

<img width="926" height="506" alt="image" src="https://github.com/user-attachments/assets/6448f810-3459-472c-9902-e82003d5a0d6" />

<img width="684" height="389" alt="image" src="https://github.com/user-attachments/assets/988a3965-4e50-4d51-96f8-c810b7f0b926" />

--> HTML = http://www.w3.org/1999/xhtml, ça nous montre qu'on arrive sur la même page.

### 4. Sait on joindre www.woodytoys.lab?
--> commande: "nslookup www.woodytoys.lab"

<img width="251" height="101" alt="image" src="https://github.com/user-attachments/assets/9cc6a0b7-3efa-4388-be0f-c2fa9069a0b3" />

--> le resolveur trouve bien www.woodytoys.lab.

### 5. Vérification des log.
--> on regarde sur notre serveur web si on a bien un répertoire pour chaque site (www & blog) dans /var/log/apache2.

<img width="331" height="25" alt="image" src="https://github.com/user-attachments/assets/2931fe3a-5385-4ef1-be70-08d62d8abaef" />

--> idem pour les fichiers HTML dans le répertoire /var/www/html 

<img width="164" height="33" alt="image" src="https://github.com/user-attachments/assets/9ba84ea9-8607-4fdf-91ad-72a7e7a95d64" />

--> dans le fichier index.html du blog:

<img width="413" height="296" alt="image" src="https://github.com/user-attachments/assets/a42e12fd-352f-4f22-b8f8-48b57f79b134" />

--> dans --> dans le fichier index.html du site www:

<img width="399" height="284" alt="image" src="https://github.com/user-attachments/assets/ed0a1a7e-1f83-419b-a5aa-f61babc071e5" />

### 6. on regarde la configuration du VirtualHost.
--> /etc/apache2# apache2ctl -S

<img width="337" height="152" alt="image" src="https://github.com/user-attachments/assets/0f5a2450-70a7-48ea-a0da-7eeada15c27e" />

--> on a pas de VirtuelHost 

## 3. Identification et description du problème 

Notre VirtualHost n'est pas configuré et le HTTP écoutant sur le port 80 ne va pas voir sur le port 8000. Il renvoie donc par défaut le site WWW/woodytoys.lab.

## 4.Proposition de solution

On doit activer le VirtualHost grâce à la commande : a2ensite

* a2ensite www-woodytoys-lab 
* a2ensite blog-woodytoys-lab

Il ne faut pas oublier de reload le service apache2 après les commandes : service apache2 reload

Lorsqu'on refait "apache2ctl -S", on voit maintenant les VirtualHost.

<img width="410" height="197" alt="image" src="https://github.com/user-attachments/assets/9dfd100c-e369-40f4-8beb-dc6086ec4c7f" />

De plus, on modifie le port de blog.woodytoys.lab en 80.