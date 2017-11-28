Le module modèle décrit tous les types de données, les différents formats qu'ils doivent prendre, s'ils doivent être signés ou non, etc. Il fournit également la base de données qui les enregistre. Il fournit le gestionnaire de base qui s'occupe de sauvegarder / modifier / rechercher des objets dans la base de données, et un gestionnaire asynchrone par-dessus.

### Notes sur la persistance
Les tests effectués sur le package model.syncManager vérifient que l'API Java Persitence (JPA) est correctement implémentée. Toutes les instances de test utilisent une base de données EclipseLink différente (toutes déclarées avec un nom aléatoire différent). Tous les SyncManagers testés (élément, utilisateur et message) utilisent le formalisme JPA pour placer ou supprimer des objets dans et vers la base de données (voir la section Modèle).

Ces tests passent. Néanmoins, selon le délai de persistance, certains objets peuvent être vus comme faisant partie d'une base de données qui n'est pas celle à laquelle ils appartiennent.

Pour mettre en évidence ce phénomène, commentez tous les controller.ControllerTest.testL () puis lancez la commande ./gradlew test. Le fichier model.syncManager.UserSyncManagerImplTest.testC () doit avoir échoué.

En fait, une instance User est créée et validée dans la base de données dans le ControllerTest (qui n'est évidemment plus supprimée par la méthode testL ()) et elle est vue lors de l'exécution de UserSyncManagerImplTest.testC (), ce qui la fait échouer. Notez que cet objet Utilisateur ne peut pas être dans la base de données créée par le ControllerTest car cette base de données est supprimée par l'exécution de la méthode ControllerTest.deleteBaseAndPeer () à la fin du scénario de test. Cela signifie que ce "chevauchement d'objets" est un effet secondaire de la persistance.

### Probléme 

Chaque fois que vous modifiez le modèle, vous devez supprimer la base de données (dossiers .db-XXXX) pour éviter certains conflits. JPA va créer la base de données à partir de zéro.