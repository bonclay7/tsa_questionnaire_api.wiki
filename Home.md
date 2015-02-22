## Welcome to the TSA API documentation!  


1. [Swagger Documentation link](#printUser)
2. [Authentification](#authentification-dun-utilisateur)

### Swagger documentation   
http://52.10.153.232:8080/api/spec.html


### Déconnexion d'un utilisateur   
http://52.10.153.232:8080/authenticate/   

**Requête** :  
 
    $ curl http:52.10.153.232:8080/authenticate/ -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" -X DELETE -v

**Réponse** :   

    HTTP 202

### Création d'un utilisateur   
http://52.10.153.232:8080/user/   

**Requête** :  

    $ curl http://52.10.153.232:8080/user/ -X POST -v -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" 
    {  
       "login":"",
       "password":"",
       "email":"",
       "firstname":"",
       "lastname":""
    }

**Réponse** :  

    HTTP 201
    {
      "creationDate": "Sat, 21 Feb 2015 15:12:29 -0000",
      "email": "user@ecp.fr",
      "firstname": "user",
      "lastname": "user",
      "login": "user"
    }

### [[Affichage d'un utilisateur|printUser]]   
### Modification d'un utilisateur   
### Liste des utilisateurs   
   