# detection du problème

tout d'abord effectuons un ping vers 'www.woodytoys.lab'

![#11](https://github.com/user-attachments/assets/3a2bd49c-f7f1-4ff6-99a7-e17aa5896820)

on peut voir une erreur de name ou de service inconnu

# verification et recherche du problème

tout d'abord verifions avec ifconfig si le resolveur, le soa et la direction ont une adresse ip

![#3](https://github.com/user-attachments/assets/30f080f9-6293-424f-b13a-51003296bde9)

![#4](https://github.com/user-attachments/assets/a9aa8458-ee0f-40ee-89ce-274714080004)

![#2](https://github.com/user-attachments/assets/df2fce76-4cbb-447c-9431-4b32c303cf00)

ont peut voir que c'est le cas

faison ensuite un dig vers le resolver depuis le poste de direction

![#12](https://github.com/user-attachments/assets/f376d301-febd-4e7e-896f-c480220df34b)



on peut voir ici non pas une reponse mais un flag authority section. Ce qui veut dire que la requete du resolveur n'a pas abouti car le nom de domaine n'a pas pu etre resolu par le serveur racine

pour approfondir la recherche du problème nous pouvons lancer une capture entre le swwitch et le resolveur 


![#13](https://github.com/user-attachments/assets/0f842c8f-a293-4f57-8307-7c4776a6156e)

on peut voir dans celui ci que que la reponse envoyée confirme bien que la requete n'abouti pas. Le "No such name" montre que le resolveur ne connait pas le nom du domaine car les zones ne sont pas écrite

# explication du problème

on peut voir dans le fichier du résolveur que les zones ne sont tout simplement pas écrites donc la requête du poste de direction est redirigée vers l'extérieur du réseau

# correction du problème

pour corriger ce problème il suffit d'écrire les zones dans le fichier de configuration du résolveur

![#4](https://github.com/user-attachments/assets/2be28047-a2f2-41e5-b5aa-72ea6789f0f3)

# preuve de fonctionnement

après avoir relancé les différent services nous pouvons faire un ping vers 'www.woodytoys.lab'

![#7](https://github.com/user-attachments/assets/4eb904bb-8841-422b-8f0e-2465cb4cc51f)

le ping fonctionne et verifions aussi des dig en direct et en inverse

![#5](https://github.com/user-attachments/assets/de555f8f-8208-4396-9a57-dc4e67d08599)

![#6](https://github.com/user-attachments/assets/28484498-c344-4368-8b37-a943d36aba8b)

on peut voir que tout fonctionne



