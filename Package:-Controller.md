Le package controlleur est au cœur de l'application SXP. Presque tous les autres modules sont génériques et pourraient être utilisés pour d'autres choses. Mais celui-ci les orchestre de manière à obtenir SXP.

Il a le principal, qui instancie tout.

Il traite et distribue également les demandes provenant du module de repos.

Dans une architecture MVC traditionnelle, le contrôleur transmettrait simplement les demandes au modèle. Mais ici, les contrôleurs / gestionnaires sont empilés sur le gestionnaire de base fourni par le modèle, ce qui permet un traitement ultérieur.