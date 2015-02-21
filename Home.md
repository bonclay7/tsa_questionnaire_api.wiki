## Welcome to the TSA API documentation!  


### Swagger documentation   
http://52.10.153.232:8080/api/spec.html


### Authentification d'un utilisateur
    $ curl http://52.10.153.232:8080/authenticate/ -X POST -v -H "X-Login: login" -H "X-Password: password"  
Cette méthode retourne un token (hash sha256) qui sera utilisé en header **Authorization** pour toutes les autres méthodes. Exemple :       

    {
      "creationDate": "2015-02-19 19:45:26.060843", 
      "token": "9c9074aad0ff25c3eb50c4e1e48094fa5d992254cff3f630c20b321651d3d251", 
      "user": "login"
    }


### Déconnexion d'un utilisateur

    $ curl http:amazon-ait-server:8080/authenticate/ -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" -X DELETE -v


### Création d'un utilisateur   
On peut créer un utilisateur étant authentifié (avec le super utilisateur sioAdmin qui ne peut être supprimé). Voici le corps de la requête à poster :    
  
      {  
         "login":"",
         "password":"",
         "email":"",
         "firstname":"",
         "lastname":""
      }

En reponse on obtient l'utilisateur créé : 
   
      {
        "creationDate": "Sat, 21 Feb 2015 15:12:29 -0000",
        "email": "bonclay7@ecp.fr",
        "firstname": "bonclay",
        "lastname": "7",
        "login": "bonclay7",
        "password": "6058381e8b362144c37bab2e591cb3b98293539b50ec465193d5692188d4eb83"
      }

