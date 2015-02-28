<a name="creation" />
### Creation
http://52.10.153.232:8080/quiz/   

**Requête** :  

    $ curl http://52.10.153.232:8080/quiz/ -X POST -v -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  
    {
     "title": "Quiz Example",
     "comments": "Ce quiz a pour but de recenser les parents d'autistes en Estounie",
     "language": "fr",
     "questions": [
       {
        "number": 1,
        "type": "simple",
        "title": "où habitez vous ?"
       },
    	{
        "number": 2,
        "type": "simple",
        "title": "adresse ?"
       },
    	{
        "number": 3,
        "type": "simple",
        "title": "date de naissance ?"
       }
      ]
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

