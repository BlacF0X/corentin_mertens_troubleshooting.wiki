# Detection du problème

la première chose a faire est de tester si un simple ping vers 'www.woodytoys.lab' fonctionne

![#1](https://github.com/user-attachments/assets/c56b24d6-66e3-48b3-b8a0-e01726a86276)

On peut voir que le ping ne marche pas du a un 'name resolution'

le problème vient donc très probablement du resolveur

# verifications et recherche de l'origine du problème

regardons déja si le resolveur a une adresse ip avec ifconfig

![#2](https://github.com/user-attachments/assets/f5f52ffd-abbf-4189-9511-73472f16c491)

ici on peut voir que c'est le cas

![#3](https://github.com/user-attachments/assets/2be00925-b043-4526-857f-53f3e6fbb372)

le client aussi a une adresse ip

utilisons a présent la commande dig entre le poste de direction et le resolveur

![#6](https://github.com/user-attachments/assets/710f44ca-7156-438b-a5df-ab2ba19bbe9c)

On peut voir dans le warning qu'il y a une requete pour de la recursion mais qu'elle ne marche pas.

le problème vient donc probablement du fichier de configuration

# origine du problème

si on regarde dans le fichier named.conf

![#7](https://github.com/user-attachments/assets/bf089a93-d3c2-4acc-8dd4-efa220a8bb4e)

on peut voir que dans les options que pour la partie allow-recursion c'est l'adresse 192.168.1.0/24 qui est enregistré alors que ca devrait etre l'adresse 192.168.0.0/24

# explication du problème

Allow-recursion permet de définir les adresses ip qui peuvent faire de la requêtes. Dans ce cas ci l'adresse notée ne fait pas partie du réseau donc ca ne fonctionne pas et le poste de direction ne peut pas faire de requête

# correction du problème

une fois les corrections appliquées et les différents services redémarrés

![#8](https://github.com/user-attachments/assets/616e8f1a-d7b7-4d23-a600-4b459a08fb3d)

# preuve de fonctionnement

A présent on peut tester le ping vers 'www.woodytoys.lab'

![#9](https://github.com/user-attachments/assets/1cdc80f3-c58b-4efb-8974-f5848eb256c1)

et tout fonctionne 


