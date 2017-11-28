Le module Network fournit tous les services de mise en réseau.

Le module Network est actuellement interfacé avec JXTA mais a été conçu pour être interfaceable avec n'importe quel autre protocole P2P. La technologie JXTA est un ensemble de protocoles ouverts qui permettent à tout appareil connecté sur le réseau (téléphones intelligents, tablettes, PC ...) de communiquer et de collaborer de manière P2P. Les homologues JXTA créent un réseau virtuel dans lequel n'importe quel homologue peut interagir directement avec d'autres homologues et ressources, même lorsque certains homologues et ressources se trouvent derrière des pare-feu et des NAT ou sur des transports réseau différents.

### Notes sur les tests réseau (To Do)
Étant donné que deux pairs ne peuvent être lancés en même temps sur le même serveur, aucun test réseau n'a été effectué. Pour contourner ce problème, on devrait probablement utiliser un conteneur docker qui pourrait lancer d'autres pairs pendant les tests.