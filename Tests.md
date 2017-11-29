## Lancer les tests
### Via Eclipse

Après l'installation de Gradle, Les tests sont lancés avec "Gradle Build" en allant dans le "Gradle tasks", ``Application> build> build``


### Liste des bugs 
Après avoir fait un premier build, plusieurs tests ne passent pas, notamment : 

1. Les deux méthodes 
``"test_B" et "test_C"`` dans le package ``"Controller.mannagers.CryptoMessageManagerDecoratorTest"`` qui affichent des erreurs d'inssertion

2. La méthode ``"testStoreInKeystore"`` dans le package ``"Crypt.impl.certificate.X509V3GeneratorTest"`` qui affichent une erreur de comparaisonn, qu'on a pu corriger 

3. Les méthodes ``"TestMessage" et "TestAdvertAsync"`` dans le package ``"Network.impl.EstablisherServiceTest"`` qui affichent des erreurs d'inssertion
* Ce test ne peut pas être lancé comme un test de junit
  Nous devons lancer 2 pairs que le protocole JXTA ne pourra pas faire, donc, nous devons le tester manuellement par 
  démarrage de 2 applications

4. Dans le package``"protool.impl.SigmaEstablisherTest"`` avec une erreur qui dit que l'entrée trop grande pour le chiffrement ElGamal avec 125 caractères


Un autre build...

Une fois ces tests effectués, si on refait un gradle build, on remarque que les tests du premier build passent mais on a de nouveaux problèmes sur les classes du packages ``controller.controllerTest``
Affichant deux fois ``ClassMethod`` comme étant les tests ratés. avec une erreur de base de données ``Failed to create database 'simpleDb'``


### Tester les aspects réseaux 

Étant donné que deux pairs ne peuvent être lancés en même temps sur le même serveur, aucun test réseau ne peut étre effectué. Pour contourner ce problème, on devrait probablement utiliser soit un serveur avec un IP fixe quelque part ou un conteneur "docker" qui pourrait lancer d'autres pairs pendant les tests.

