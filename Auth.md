# Gestion des accès avec Auth
## Liste des fonctions pour les informations de l'utilisateur et des accès.


***
> Obtient les nouveaux tokens pour se connecter avec un DA spécifique.

> Retourne : Cookies de connexion.

/api/utilisateurs/auth/obtenir/:id


***
> Déconnecte l'utilisateur actuel du service.

> Retourne : Cookies avec les données de connexions supprimé.

/api/utilisateurs/auth/supprimer

***
> Obtiens les informations sur la connexion actuelle.

> Retourne : JSON avec les données de connexion.

/api/utilisateurs/auth/afficher


**La liste des commandes Auth n'est pas complète. Des changements sont à prévoir.**