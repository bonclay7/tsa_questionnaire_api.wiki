<a name="creation" />
### Creation
http://52.10.153.232:8080/user/   

**Requête** :  

    $ curl http://52.10.153.232:8080/user/ -X POST -v -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  
    {
      "login": "hbidi",
      "email": "hbidi@ecp.fr",
      "firstname": "Hamid",
      "lastname": "Bidi"
    }  

**Réponse** :       

    HTTP 201
    {
      "creationDate": "2015-02-19 19:45:26.060843", 
      "login": "hbidi",
      "email": "hbidi@ecp.fr",
      "firstname": "Hamid",
      "lastname": "Bidi"
    }

<a name="infos" />
### Infos sur un utilisateur  
http://52.10.153.232:8080/user/{login}   

**Requête** :  
 
    $ curl http:52.10.153.232:8080/user/hbidi -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" -X GET -v

**Réponse** :       

    HTTP 200
    {
      "creationDate": "2015-02-19 19:45:26.060843", 
      "login": "hbidi",
      "email": "hbidi@ecp.fr",
      "firstname": "Hamid",
      "lastname": "Bidi"
    }

  
<a name="update" />
### Modifier un utilisateur
http://52.10.153.232:8080/user/{login}   

**Requête** :  
 
    $ curl http:52.10.153.232:8080/user/hbidi -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" -X PUT -v
    {
      "login": "hbidi",
      "email": "hbidi@ecp.fr",
      "firstname": "Hamid",
      "lastname": "Bidi",
      "password": "popo"
    }

**Réponse** :       

    HTTP 200
    {
      "login": "hbidi",
      "email": "hbidi@ecp.fr",
      "firstname": "Hamid",
      "lastname": "Bidi"
    }


<a name="delete" />
### Supprimer un utilisateur
http://52.10.153.232:8080/user/{login}   

**Requête** :  
 
    $ curl http:52.10.153.232:8080/user/hbidi -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a" -X DELETE -v
    
**Réponse** :       

    HTTP 200
    {"message": "deleted"}


