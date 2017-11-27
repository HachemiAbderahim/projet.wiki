Le module modèle décrit tous les types de données, les différents formats qu'ils doivent prendre, s'ils doivent être signés ou non, etc. Il fournit également la base de données qui les enregistre. Il fournit le gestionnaire de base qui s'occupe de sauvegarder / modifier / rechercher des objets dans la base de données, et un gestionnaire asynchrone par-dessus.

### Probléme 

Chaque fois que vous modifiez le modèle, vous devez supprimer la base de données (dossiers .db-XXXX) pour éviter certains conflits. JPA va créer la base de données à partir de zéro.