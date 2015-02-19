## Welcome to the TSA API documentation!  


### Swagger documentation   
http://52.10.153.232:8080/api/spec.json


### Authentification d'un utilisateur
    $ curl http://52.10.153.232:8080/authenticate/ -X POST -v -H "X-Login: login" -H "X-Password: password"  
Cette méthode retourne un token (hash sha256) qui sera utilisé en header **Authorization** pour toutes les autres méthodes. Exemple :    

    {
      "creationDate": "2015-02-19 19:45:26.060843", 
      "token": "9c9074aad0ff25c3eb50c4e1e48094fa5d992254cff3f630c20b321651d3d251", 
      "user": "login"
    }




