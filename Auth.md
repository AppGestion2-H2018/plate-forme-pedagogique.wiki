# Gestion des accès avec Auth
## Liste des fonctions pour les informations de l'utilisateur et des accès.


***
> Indique si l'utilisateur est connecté avec conformité.

> Retourne : Bool => Indique si il est connecté ou pas.

Auth::Check();


***
> Déconnecte l'utilisateur actuel de la page web.

> Retourne : Bool => Indique si l'opération à été réussi.

Auth::Disconnect();

***
> Obtiens les informations sur l'utilisateur actuel.

> Retourne : Utilisateur => Class objet de type Utilisateur.

Auth::User();


**La liste des commandes Auth n'est pas complète. Des changements sont à prévoir.**