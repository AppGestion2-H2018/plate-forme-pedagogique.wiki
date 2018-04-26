# Gestion des accès avec Auth
## Tokens
> Format de token utilisé par l'API et la BD.

{

access_token: {
* remember_token: String,
* token_type: String,
* expires_in: Number,
* created_at: ISODate
   
   }

}

## Cookies
> Les cookies sont automatiquement géré par le app.component et l'API Auth.
* auth_da : String
* auth_token : String

## Codes login

### Code 0
default

### Code 1
La connexion à été effectué avec succès.

### Code 2
Le numéro de DA ou le mot de passe n'est pas valide.

### Code 3
Une erreur interne est survenue, veuillez réessayer plus tard.