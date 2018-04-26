# Informations de connexion
## Fonctionnement et utilité dans le projet
Les Cookies sont utilisé pour conserver les informations de connexion pour rester connecter au service de l'API.

## Format des Cookies
> Les cookies sont automatiquement géré par le app.component et l'API Auth.
* auth_da : String
* auth_token : String

## Comment obtenir les Cookies
### Dans l'API
req.cookies.auth_da;

### Dans Angular