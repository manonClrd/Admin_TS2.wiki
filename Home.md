Welcome to the Admin_TS2 wiki!
# Troubleshooting exercice 3:
* Colard Manon
* 27/11/2025
* 

## 1. Bug Report
* La direction d'une entreprise nous a informé qu'elle rencontre des problème lorsque quelqu'un essaie de se connecter à internet.

Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

* Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette * dernière dispose d'une connectivité Internet.
* Démarrer les deux postes clients et les deux serveurs.
* Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
* Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :
<img width="387" height="317" alt="image" src="https://github.com/user-attachments/assets/276dd014-e1cd-474b-b642-705c241ca87f" />
* Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et simuler une navigation Web via un "ping [www.google.com](http://www.google.com/)" : Le ping échoue.

## 2. Collecte des symptômes 
On a vérifié étape par étape:

1. Est-ce que l'on sait atteindre www.google.com si on contacte directement un serveur de google (8.8.8.8):

--> on fait: nslookp google.com 8.8.8.8

<img width="235" height="282" alt="image" src="https://github.com/user-attachments/assets/342cf18b-c665-47af-a07d-3818a0d23b56" />

--> ça fonctionne, ce qui signifie que le DNS est bien fonctionnel.

2. Est-ce que le résolveur répond bien sur le port 53:

--> on fait: netstat -tulpn | grep :53

<img width="480" height="200" alt="image" src="https://github.com/user-attachments/assets/2bbf34ba-e133-466f-bccd-e9f1ea7ef803" />

--> les ports écoutent en TCP mais pas en UDP
## 3. Identification et description du problème 


## 4.Proposition de solution
<img width="416" height="285" alt="image" src="https://github.com/user-attachments/assets/ec2de97f-c069-4d91-97cf-a5bee4cb54fc" />
<img width="415" height="289" alt="image" src="https://github.com/user-attachments/assets/20cab4f3-8a92-4a4c-a460-545b5b60ebed" />
<img width="321" height="122" alt="image" src="https://github.com/user-attachments/assets/7f8a821b-3bb5-4233-badc-acb9fd1c917b" />

