## Lancer les tests
### Via Eclipse

Après l'installation de Gradle, Les tests sont lancés avec "Gradle Build" en allant dans le "Gradle tasks", Application> build> build


### Liste des bugs 
Après avoir fait un premier build, on aura plusieurs tests qui ne passent pas notamment : 

1. Les deux méthodes 
``"test_B" et "test_C"`` dans le package ``"Controller.mannagers.CryptoMessageManagerDecoratorTest"`` qui affichent des erreurs d'inssertion

2. La méthode ``"testStoreInKeystore"`` dans le package ``"Crypt.impl.certificate.X509V3GeneratorTest"`` qui affichent une erreur de comparaison

3. Les méthodes ``"TestMessage" et "TestAdvertAsync"`` dans le package ``"Network.impl.EstablisherServiceTest"`` qui affichent des erreurs d'inssertion

4. Dans le package``"protool.impl.SigmaEstablisherTest"`` avec une erreur qui dit que l'entrée trop grande pour le chiffrement ElGamal avec 125 caractères
