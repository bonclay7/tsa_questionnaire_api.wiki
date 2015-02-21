## Welcome to the TSA API documentation!  


### Swagger documentation   
http://52.10.153.232:8080/api/spec.html


### Authentification d'un utilisateur    
http://52.10.153.232:8080/authenticate/   

**Requête** :  

    $ curl http://52.10.153.232:8080/authenticate/ -X POST -v -H "X-Login: login" -H "X-Password: password"  

**Réponse** :       

    {
      "creationDate": "2015-02-19 19:45:26.060843", 
      "token": "9c9074aad0ff25c3eb50c4e1e48094fa5d992254cff3f630c20b321651d3d251", 
      "user": "login"
    }


### Déconnexion d'un utilisateur

**Requête** :   
    $ curl http:52.10.153.232:8080/authenticate/ -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" -X DELETE -v

**Réponse** :   
    HTTP 202

### Création d'un utilisateur   

**Requête** :  
      {  
         "login":"",
         "password":"",
         "email":"",
         "firstname":"",
         "lastname":""
      }

**Réponse** :  
      {
        "creationDate": "Sat, 21 Feb 2015 15:12:29 -0000",
        "email": "bonclay7@ecp.fr",
        "firstname": "bonclay",
        "lastname": "7",
        "login": "bonclay7",
        "password": "6058381e8b362144c37bab2e591cb3b98293539b50ec465193d5692188d4eb83"
      }
