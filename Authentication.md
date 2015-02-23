<a name="connect" />
### Connexion
http://52.10.153.232:8080/authenticate/   

**Requête** :  

    $ curl http://52.10.153.232:8080/authenticate/ -X POST -v -H "X-Login: login" -H "X-Password: password"  

**Réponse** :       

    HTTP 201
    {
      "creationDate": "2015-02-19 19:45:26.060843", 
      "token": "9c9074aad0ff25c3eb50c4e1e48094fa5d992254cff3f630c20b321651d3d251", 
      "user": {
           "creationDate": "2015-02-19 19:45:26.060843", 
           "login": "hbidi",
           "email": "hbidi@ecp.fr",
           "firstname": "Hamid",
           "lastname": "Bidi"
      }
    }

<a name="disconnect" />
### Déconnexion  
http://52.10.153.232:8080/authenticate/   

**Requête** :  
 
    $ curl http:52.10.153.232:8080/authenticate/ -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" -X DELETE -v

**Réponse** :   

    HTTP 202