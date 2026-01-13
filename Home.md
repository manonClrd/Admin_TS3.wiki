Welcome to the Admin_TS3 wiki!
Welcome to the Admin_TS2 wiki!
# Troubleshooting exercice 3 (web scénario 2):
* Colard Manon
* 15/12/2025
* Usage des IAG : correction des formulations de phrases et orthographe.

## 1. Bug Report

L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment.  Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  

Aujourd'hui, le site http://www.woodytoys.lab refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.  


Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

* Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
* Démarrer l'ensemble des machines.
* Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
* Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
* Sur le SOA : lancer la commande "named -g" dans le répertoire /etc/bind/.
* Sur le serveur WEB :  exécuter le script repair-config.sh qui se trouve dans /etc/apache2 avec la commande /etc/apache2/repair-config.sh. Ensuite, démarrez apache avec la commande apache2ctl start.

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :

<img width="501" height="365" alt="image" src="https://github.com/user-attachments/assets/8fb19ab0-3d25-46d7-9173-0cac4b2eecd4" />



* Pour mettre en évidence le bug, on inscrit la commande: links http://www.woodytoys.lab & links http://blog.woodytoys.lab

<img width="408" height="288" alt="image" src="https://github.com/user-attachments/assets/2900a1a0-a96b-4ccd-8976-b7cfdd494845" />

<img width="948" height="505" alt="image" src="https://github.com/user-attachments/assets/e7e70e6a-1b5b-4413-b442-04144a7c3b03" />


--> on reçoit un code erreur.

<img width="400" height="278" alt="image" src="https://github.com/user-attachments/assets/acb71a5a-0b10-435e-92b3-cd1f13d6cb54" />

--> on arrive bien sur la page du blog.

## 2. Collecte des symptômes 
Nous avons vérifié plusieurs points, étape par étape :

### 1. La connexion à internet fonctionne-t-elle?
--> on fait: "ping 8.8.8.8" sur le poste Directeur

<img width="433" height="242" alt="image" src="https://github.com/user-attachments/assets/940672ab-7614-4fc0-9a91-df7787c9a88e" />

--> ça fonctionne, on en conclut que la connectivité n'est pas le problème.

<img width="379" height="142" alt="image" src="https://github.com/user-attachments/assets/e7927f31-8502-4381-bd2d-4e66ba374889" />

### 2. on vérifie que la résolution DNS est fonctionnelle:
--> commande: "ping www.woodytoys.lab" sur le poste Directeur

<img width="396" height="287" alt="image" src="https://github.com/user-attachments/assets/b5ee9f7f-a991-4f16-8684-640349c0531a" />


--> le DNS est fonctionnel, il n'est par conséquent pas le problème.

### 3.Est ce qu'on sait faire la même chose pour contacter blog.woodytoys.lab?

--> commande: "ping blog.woodytoys.lab" sur le poste Directeur

<img width="404" height="142" alt="image" src="https://github.com/user-attachments/assets/20353f5e-abc6-4e40-8a60-05df79b19d74" />

--> cela fonctionne aussi.

### 4. Sait-on joindre www.woodytoys.lab?
--> commande: "nslookup www.woodytoys.lab" sur notre serveur WEB

<img width="260" height="97" alt="image" src="https://github.com/user-attachments/assets/b84f0a01-f1af-4d72-903e-2f1f720f5e2c" />

--> le résolveur trouve bien www.woodytoys.lab.

### 5. Est-ce que Apache écoute sur les bons ports?
-->commande : "netstat -nltp" sur notre serveur WEB

<img width="379" height="77" alt="image" src="https://github.com/user-attachments/assets/f6002bb8-5558-4a0c-aba0-e59738d24794" />

-->on écoute bien le port 80

### 6. Vérification des log.
--> on regarde sur notre serveur web si on a bien un répertoire pour chaque site (www & blog) dans /var/log/apache2.

<img width="331" height="25" alt="image" src="https://github.com/user-attachments/assets/2931fe3a-5385-4ef1-be70-08d62d8abaef" />

--> idem pour les fichiers HTML dans le répertoire /var/www/html 

<img width="164" height="33" alt="image" src="https://github.com/user-attachments/assets/9ba84ea9-8607-4fdf-91ad-72a7e7a95d64" />

--> dans le fichier index.html du blog:

<img width="413" height="296" alt="image" src="https://github.com/user-attachments/assets/a42e12fd-352f-4f22-b8f8-48b57f79b134" />

--> dans le fichier index.html du site www:

<img width="399" height="284" alt="image" src="https://github.com/user-attachments/assets/ed0a1a7e-1f83-419b-a5aa-f61babc071e5" />

### 7. on regarde la configuration du VirtualHost.
--> commande : "apache2ctl -S" sur le serveur WEB

<img width="409" height="230" alt="image" src="https://github.com/user-attachments/assets/03cb33bc-5930-40a6-a8a6-7e64d90a94ba" />

-->  notre VirtualHost est bien configuré et grâce à netstat on sait que Apache écoute le bon port.

### 8. forcer l'accès au site www.woodytoys.lab
--> on va essayer de forcer l'accès en indiquant directement le chemin vers la page HTML. On utilise cette fois la commande : "links http://www.woodytoys.lab/index.html" sur le poste directeur.

<img width="403" height="287" alt="image" src="https://github.com/user-attachments/assets/29f6d2a7-fbd0-49c3-a417-09a5b0854dbb" />

--> ça fonctionne. On peut en déduire que c'est le chemin vers notre HTML qui est mal renseigné.

### 9. vérifions notre hypothèse en allant regarder la config de notre site.
--> pour cela, on va se rendre dans le répertoire "/etc/apache2/sites-enabled" sur notre serveur WEB et y mettre la commande "nano www-woodytoys-lab.conf"

<img width="398" height="287" alt="image" src="https://github.com/user-attachments/assets/1d397a36-32b5-4987-9076-ae1e763767ec" />

--> on remarque effectivement dans le "DirectoryIndex" que l'on cherche un fichier qui s'appelle "home.html" alors que le fichier HTML de notre site est appelé "index.html" comme nous avons pu le voir plus haut.

## 3. Identification et description du problème 

Grâce à tous nos tests, on a pu identifier le problème venant d'une mauvaise configuration du fichier de configuration du site "www.woodytoys.lab". En effet, on avait renseigné un fichier HTML erroné.

## 4.Proposition de solution
--> il nous suffit de modifier le "DirectoryIndex" dans la configuration du site "www.woodytoys.lab" et remplacer "home.html" par "index.html".

--> vérifions que cela fonctionne en faisant "links http://www.woodytoys.lab"

<img width="836" height="611" alt="image" src="https://github.com/user-attachments/assets/b73995b6-b2cf-4017-8a20-a59156d3f227" />

<img width="1850" height="912" alt="image" src="https://github.com/user-attachments/assets/af72b168-dbf9-42a8-9e8e-7382113324d5" />


--> Cela fonctionne!

