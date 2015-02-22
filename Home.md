## TSA API

http://52.10.153.232:8080/api/spec.html   

| **Fonction**                    | **Chemin**    | **Méthode HTTP** | **Headers & Params** |
|:--------------------------------|:--------------|:-----------------|:------------|
| Connexion                       | http://52.10.153.232:8080/authenticate | POST | X-Login, X-Password |
| Déconnexion                     | http://52.10.153.232:8080/authenticate | DELETE | Authorization |
| Creation d'un utilisateur       | http://52.10.153.232:8080/user | POST | Authorization + JSON BODY |
| Infos d'un utilisateur          | http://52.10.153.232:8080/user/{login} | GET | Authorization |
| Modification d'un utilisateur   | http://52.10.153.232:8080/user | PUT | Authorization + JSON BODY |
| Suppression d'un utilisateur    | http://52.10.153.232:8080/user | DELETE | Authorization |