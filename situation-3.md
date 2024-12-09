# detection du problème

tout d'abord effectuons un ping vers 'www.woodytoys.lab'

![#1](https://github.com/user-attachments/assets/cd9a9b7e-98c4-44fd-9f85-2e0cd7ca1579)

ainsi qu'un dig @192.168.0.3 'www.woodytoys.lab'

![#2](https://github.com/user-attachments/assets/9dc2d135-2211-41fd-af0c-dd2128a45967)

on peut voir un time out. le poste ne doit donc pas pouvoir atteindre le 192.168.0.3 et cela peut venir du fichier de configuration du resolveur

# verification et recherche du problème

tout d'abord verifions avec ifconfig si le resolveur, le soa et la direction ont une adresse ip

![#3](https://github.com/user-attachments/assets/30f080f9-6293-424f-b13a-51003296bde9)

![#4](https://github.com/user-attachments/assets/a9aa8458-ee0f-40ee-89ce-274714080004)

![#2](https://github.com/user-attachments/assets/df2fce76-4cbb-447c-9431-4b32c303cf00)

ont peut voir que c'est le cas

allons voir du coté du fichier de configuration du resolveur

# explication du problème

on peut voir dans le fichier du resolveur que les zones ne sont tout simplement pas ecrites donc la requet du poste de direction n'est pas redigirer vers le SOA

# correction du problème

pour corriger ce problème il suffit d'écrire les zones dans le fichier de configuration du resolveur

![#4](https://github.com/user-attachments/assets/2be28047-a2f2-41e5-b5aa-72ea6789f0f3)

# preuve de fonctionnement

après avoir relancé les différent services nous pouvons faire un ping vers 'www.woodytoys.lab'

![#7](https://github.com/user-attachments/assets/4eb904bb-8841-422b-8f0e-2465cb4cc51f)

le ping fonctionne et verifions aussi des dig en direct et en inverse

![#5](https://github.com/user-attachments/assets/de555f8f-8208-4396-9a57-dc4e67d08599)

![#6](https://github.com/user-attachments/assets/28484498-c344-4368-8b37-a943d36aba8b)

on peut voir que tout fonctionne



