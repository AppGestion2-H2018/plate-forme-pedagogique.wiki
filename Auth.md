# Gestion des accès avec Auth
## Tokens
> Format de token utilisé par l'API et la BD.
{

access_token: {
* remember_token: valeur,
* token_type: valeur,
* expires_in: valeur,
* created_at: valeur
    }

}

## Cookies
> Les cookies sont automatiquement géré par le app.component et l'API Auth.
* auth_da : valeur
* auth_token : valeur