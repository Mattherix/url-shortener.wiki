# Fonctionnement
Le projet est séparé en 2 parties, le front et le back.

Le front est un single page fait avec vue 3 et tailwind css
Le back est une api fait en python avec FastApi stoquant ses données sois dans une base de données sois dans un fichier json/pickel
Api endpoints

* POST /shorten {url: "https://github.com/Mattherix/"}
  * Réponse: {id: 1, password: "hjdshfksjd"} (le password permet de d'avoir le nombre de vue, il est stocké dans le navigateur )
* GET /<:id>, /1
  * 302 https://https://github.com/Mattherix/ (Redirection, +1 au nombre de vue)
* GET /views/<:id>?password=hjdshfksjd
  * { views: 101 } (Appeler tous les 5s pour chaque lien créé par l'utilisateur)