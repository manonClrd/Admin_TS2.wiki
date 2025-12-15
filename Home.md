Welcome to the Admin_TS2 wiki!
# Troubleshooting exercice 3 DNS:
* Colard Manon
* 27/11/2025
* Usage des IAG : correction des formulations de phrases et orthographe, demande d'explications de certaines commandes.

<img width="608" height="470" alt="image" src="https://github.com/user-attachments/assets/304391d6-0b31-427f-8d4e-9b7a3635e3ea" />

## 1. Bug Report
La direction d'une entreprise nous a informé qu'elle rencontre des problème lorsque quelqu'un essaie de se connecter à internet.

Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

* Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette * dernière dispose d'une connectivité Internet.
* Démarrer les deux postes clients et les deux serveurs.
* Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
* Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :

<img width="387" height="317" alt="image" src="https://github.com/user-attachments/assets/276dd014-e1cd-474b-b642-705c241ca87f" />

* Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et simuler une navigation Web via un "ping [www.google.com](http://www.google.com/)" : Le ping échoue.

<img width="304" height="40" alt="image" src="https://github.com/user-attachments/assets/9298d8da-fe9e-45ec-a9b5-2f57d21f4b65" />

--> on sait grâce au résultat que le problème vient de la résolution de noms ce qui est assuré par le résolveur.

## 2. Collecte des symptômes 
Nous avons vérifié plusieurs points, étape par étape :

### 1. La connexion à internet fonctionne-t-elle?

--> on fait: ping 8.8.8.8 depuis le pc "direction"

<img width="349" height="172" alt="image" src="https://github.com/user-attachments/assets/4c278858-2b82-4721-ac97-17a1dfec346a" />

--> ça fonctionne, on en conclue que la connectivité n'est pas le problème.

### 2. Peut-on atteindre www.google.com en contactant directement un serveur DNS publique (8.8.8.8)?

--> on fait: nslookup google.com 8.8.8.8

<img width="235" height="282" alt="image" src="https://github.com/user-attachments/assets/342cf18b-c665-47af-a07d-3818a0d23b56" />

--> ça fonctionne, ce qui signifie que la résolution DNS est bien fonctionnelle.

### 3. Est-ce que le résolveur écoute bien sur le port 53?

--> on fait: netstat -tulpn | grep :53

<img width="389" height="187" alt="image" src="https://github.com/user-attachments/assets/48f81ee3-de99-473b-b65d-11dec13d3e22" />

--> le port est bien en écoute.

### 4. Analyse d'une capture Wireshark:

Une capture a été faite pendant un ping vers google.com.

<img width="689" height="245" alt="image" src="https://github.com/user-attachments/assets/767a4954-8030-423f-b6b5-f74e52cae2ac" />

--> il y a bien des échanges DNS mais ceux-ci n'aboutissent pas.  

<img width="321" height="122" alt="image" src="https://github.com/user-attachments/assets/7f8a821b-3bb5-4233-badc-acb9fd1c917b" />

--> un dig nous indique également que le résolveur n'arrive pas a contacter de serveur.

## 3. Identification et description du problème 

En conclusion: 
* le problème se situe au niveau du DNS
* on a un résolveur qui est techniquement fonctionnel 
* le port 53 est bien à l'écoute
* le résolveur nous dit qu'il n'arrive pas à contacter de serveur

On en déduit que le réseau dans lequel on se trouve n'a pas la droit d'interroger le résolveur. Celle-ci n'a pas été communiquée dans le fichier de configuration du résolveur. Par conséquent, celui-ci refuse nos demandent.

--> On vérifie notre hypothèse dans le fichier de configuration /etc/bind/named.cong:

<img width="376" height="157" alt="image" src="https://github.com/user-attachments/assets/13c560e8-ac83-4512-b658-f18f63d52724" />

--> On constate que l'adresse ip du réseau ne figure pas dans "allow-recursion".

## 4.Proposition de solution

Il suffit d’ajouter le réseau client dans la liste des réseaux autorisés à effectuer des requêtes récursives auprès du résolveur.

La configuration modifiée:

<img width="281" height="223" alt="image" src="https://github.com/user-attachments/assets/0ee032b7-8154-465e-81a7-5402defe9608" />


Après redémarrage, le ping renvoie:

<img width="406" height="265" alt="image" src="https://github.com/user-attachments/assets/9390c224-a339-402f-80ec-e39a80f6cd37" />

--> le ping fonctionne, la résolution DNS est désormais opérationnelle.

