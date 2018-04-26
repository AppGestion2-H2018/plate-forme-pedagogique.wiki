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