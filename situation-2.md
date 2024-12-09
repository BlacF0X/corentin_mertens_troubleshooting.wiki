# detection du problème

tout d'abord effectuons un ping vers 'www.woodytoys.lab'

![#1](https://github.com/user-attachments/assets/cd9a9b7e-98c4-44fd-9f85-2e0cd7ca1579)

ainsi qu'un dig @192.168.0.3 'www.woodytoys.lab'

![#6](https://github.com/user-attachments/assets/6bc29022-0519-4528-b85d-68c108a56e34)

on peut voir une connection refusée

# verifications et recherche de l'origine du problème

tout d'abord verifions avec ifconfig si le resolveuret le soa ont une adresse ip

![#3](https://github.com/user-attachments/assets/30f080f9-6293-424f-b13a-51003296bde9)

![#4](https://github.com/user-attachments/assets/a9aa8458-ee0f-40ee-89ce-274714080004)

ensuite lancons une capture wireshark entre le switch et le resolveur,

et faisons une requete dig @192.168.0.3 'www.woodytoys.lab'

![#7](https://github.com/user-attachments/assets/6dbba9c9-ca71-40b0-ae36-80b32ecf5fcf)

![#8](https://github.com/user-attachments/assets/89b1a246-724c-4f0f-b860-941e481856cf)

on peut voir sur la capture que l'erreur vient d'un port inatteignable, dans ce cas ci le 53

faisons donc un netstat -nltpu sur le resolveur et le soa

![#9](https://github.com/user-attachments/assets/c4f0976d-7a77-4e60-8c01-86303798b7c3)

le resolveur ecoute bien sur les bon port et via les bonnes adresses

![#10](https://github.com/user-attachments/assets/0be07fbb-d510-4572-874b-375ea30f48bb)

pour le soa cependant, on voit qu'il n'ecoute pas sur le port 53 de l'adresse 192.168.0.3

le problème vient donc probablement du fichier de configuration du resolveur

lorsque l'on regarde le fichier de configuration on peut voir qu'effectivement dans le listen du resolveur, il n'ecoute que sur l'adresse de bouclage

![#11](https://github.com/user-attachments/assets/e491a6d1-b2a4-4d94-bcad-36fd48a0b07c)

en plus de ca les zones ne sont pas complet il manquent les forwards only des zones

![#13](https://github.com/user-attachments/assets/b5c72133-84d3-4e8e-b4e9-f436d0f91fae)

# explication du problème

Le problème vient donc du fait que le SOA n'écoute pas sur l'adresse 192.168.0.3 alors que c'est là que le resolver envoyait la requete

Et l'oubli du forward only pour les deux zones directe et inverse de woodytoys.lab

# correction du problème

pour commencer on va remplacer l'adresse de bouclage dans le listen des option par un any

![#18](https://github.com/user-attachments/assets/269e7f0d-f1e6-4a24-b6a7-eb6bbae82543)

ensuite on va modifier les deux zones 

![#14](https://github.com/user-attachments/assets/5a99e779-08c8-429b-835a-497b79efaad6)

# preuve de fonctionnement

après avoir redémarrés les services faisons un netstat pour verifier l'écoute

![image](https://github.com/user-attachments/assets/68bf0052-ed6c-4558-863f-fc2152acb732)

cette fois ci le soa ecoute bel et bien sur les bon ports

tentons a présent un dig et un dig inverse

![#16](https://github.com/user-attachments/assets/9d3a18e4-d6f0-441c-bde2-dd1bbab10dad)

![#17](https://github.com/user-attachments/assets/2d308b5c-ac72-4c3a-afa0-f7b0388a954d)

on peut voir que ca fonctionne




