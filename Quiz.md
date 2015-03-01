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

Ou alors, pour aller plus loin ...     

**Requête** :  

    $ curl http://52.10.153.232:8080/quiz/ -X POST -v -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  

    {
     "title": "Quiz TSA Estounie",
     "comments": "Ce quiz a pour but de recenser les parents d'autistes en Estounie",
     "language": "fr",
     "questions": [
       {
        "number": 1,    
        "type": "singleValue",    
        "title": "Avez Vous des enfants ?",
        "answersTemplate": [
            {            
                "number": 1,
                "value": "Oui"
            },
            {
                "number": 2,            
                "value": "Non"
            }
        ]
       },{
        "number": 2,
        "launchedBy": "1.1",
        "type": "singleValue",
        "rule": "^[1-9][0-9]?$",
        "title": "Combien d'enfants avez vous ?",
        "answersTemplate": [
            {
                "number":1,
                "value": "^[1]$"
            },
            {
                "number":2,
                "value": "^[^1]$"
            }
        ]
       },{
        "number": 3,
        "launchedBy": "2.1",
        "type": "simple",    
        "title": "Quel est le comportement de votre enfant ?"
       },{
        "number": 4,
        "type": "simple",
        "title": "où habitez vous ?"
       }
      ]
     

**Réponse** :       

    HTTP 201
    {
      "quiz_id": "19"
    }

<a name="update_quiz" />
### Modification d'un quiz      
http://52.10.153.232:8080/quiz/{quiz_id}          
Modification des commentaires, de la langue ou du titre du quiz        

**Requête** :  
 
    $ curl http://52.10.153.232:8080/quiz/9 -X PATCH -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  -v

    {
     	"comments": "Ce quiz est un test",
     	"language": "fr",    
     	"title": "Quiz Example 8"
    }

**Réponse** :       

    HTTP 200
    {
    	"message": "modified 8"
	}


<a name="add_questions" />
### Ajout de questions
http://52.10.153.232:8080/quiz/{quiz_id}         
Ajouter une ou plusieurs questions à un quiz      

**Requête** :  
 
    $ curl http://52.10.153.232:8080/quiz/9 -X PATCH -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  -v

    {
      "questions": [
        {
         "number": 4,
         "type": "simple",
         "title": "où habitez vous ?"
        },
		{
         "number": 5,
         "type": "simple",
         "title": "adresse ?"
        },
		{
         "number": 6,
         "type": "simple",
         "title": "date de naissance ?"
        }
       ]
     }

**Réponse** :       

    HTTP 200
    {
    	"message": "modified 8"
	}

<a name="list" />
### Liste des questionnaires
http://52.10.153.232:8080/quiz/     
Liste de tous les questionnaires (stats) sans les questions     

**Requête** :  
 
    $ curl http://52.10.153.232:8080/quiz/ -X GET -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  -v


**Réponse** :       

    HTTP 200
    [
        {
            "_id": 10,
            "comments": "Ce quiz a pour but de recenser les parents d'autistes en Estounie",
            "createdBy": "sioAdmin",
            "creationDate": "2015-02-26 16:28:30.957593",
            "language": "fr",
            "questionsCount": 3,
            "title": "Quiz Example"
        },
        ...        
        {
            "_id": 14,
            "comments": "Ce quiz a pour but de recenser les parents d'autistes en Estounie",
            "createdBy": "sioAdmin",
            "creationDate": "2015-02-26 17:43:00.668146",
            "language": "fr",
            "questionsCount": 3,
            "title": "Quiz Example"
        }        
    ]


<a name="details" />
### Détails d'un questionnaire    
http://52.10.153.232:8080/quiz/{quiz_id}     
Affiche les détails d'un questionnaire     

**Requête** :  
 
    $ curl http://52.10.153.232:8080/quiz/10 -X GET -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  -v


**Réponse** :       

    HTTP 200
    {
        "_id": 10,
        "comments": "Ce quiz a pour but de recenser les parents d'autistes en Estounie",
        "createdBy": "sioAdmin",
        "creationDate": "2015-02-26 16:28:30.957593",
        "language": "fr",
        "questions": [
            {
                "answersTemplate": [],
                "creationDate": "2015-02-26 16:28:30.960940",
                "launchedBy": null,
                "number": 1,
                "rule": null,
                "title": "où habitez vous ?",
                "type": "simple"
            },
            {
                "answersTemplate": [],
                "creationDate": "2015-02-26 16:28:30.962178",
                "launchedBy": null,
                "number": 2,
                "rule": null,
                "title": "adresse ?",
                "type": "simple"
            },
            {
                "answersTemplate": [],
                "creationDate": "2015-02-26 16:28:30.964104",
                "launchedBy": null,
                "number": 3,
                "rule": null,
                "title": "date de naissance ?",
                "type": "simple"
            }
        ],
        "title": "Quiz Example"
    }


<a name="remove_questions" />
### Suppression des questions d'un questionnaire      
http://52.10.153.232:8080/quiz/{quiz_id}/{question_id}      
Supprime les questions d'un questionnaire       

**Requête** :  
 
    $ curl http://52.10.153.232:8080/quiz/10/1 -X DELETE -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  -v


**Réponse** :       

    HTTP 204 No Content


<a name="remove_quiz" />
### Suppression d'un questionnaire      
http://52.10.153.232:8080/quiz/{quiz_id}      
SUpprime le questionnaire en entier et ses questions    

**Requête** :  
 
    $ curl http://52.10.153.232:8080/quiz/9 -X DELETE -H "Authorization: Bearer b9d8e13b9af4b3d85eb909adf3ea4e1eb4115c03b26f636d3009be34b9f0249a"  -v


**Réponse** :       

    HTTP 204 No Content


