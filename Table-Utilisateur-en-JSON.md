# Structure de la table Utilisateur en format JSON.

{
* "_id" : ObjectID,
* "da" : String,
* "prenom" : String,
* "nom" : String,
* "courriel" : String,
* "datedenaissance" : Date(),
* "codepermanent" : String,
* "programme" : ObjectID,
* "sexe" : String,
* "role" : ObjectID,
* "motdepasse" : String,
* "photo" : String,
* "access_token": 
{
"remember_token": String,
"token_type": String,
"expires_in": Number,
"created_at": ISODate(),
},

}

**En cours de structuration. Des modifications sont à venir...**


***
# Exemple

{
* "_id" : "CEAFEADSAFREWT423543rdfEDEADA",
* "da" : "1234567",
* "prenom" : "Jean",
* "nom" : "Marc",
* "courriel" : "courriel@couriel.com",
* "datedenaissance" : Date(),
* "codepermanent" : "ABCD12345678",
* "programme" : 5,
* "sexe" : "homme",
* "role" : 2,
* "motdepasse" : "dwadDWER2432AdwdaWagr",
* "photo" : "",
* "access_token": 
{
"remember_token": "imSXTs2OqSrGWzsFQhIXziFCO3rF",
"token_type": "bearer",
"expires_in": 1209599,
"created_at": 2018-04-10
},

}