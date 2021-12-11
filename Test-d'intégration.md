# test d'intégration

## site vitrine & interface web

Pour réaliser nos tests d'intégration nous utilisons aussi Jest.Lors de ces tests nous testons le status de chacune des routes, le header,le contenu du body, les types de requêtes et ce qu'elle renvoie à l'utilisateur.
En backend, nous utilisons express avec des fichiers typescript donc nous avons creer un fichier de configuration permettant à Jest d'interprêter le typescript.
Un git workflow a aussi été creer afin d'automatiser les tests d'intégrations. Ces tests sont lancé pour chaque push réaliser sur n'importe qu'elle branche.