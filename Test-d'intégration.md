# test d'intégration

## site vitrine & interface web

Pour réaliser nos tests d'intégrations nous utilisons aussi Jest.
Lors de ces tests nous testons le status de chacunes des routes, le header, le contenu du body, les types de requêtes et ce qu'elles renvoient à l'utilisateur.
En backend, nous utilisons express avec des fichiers typescript donc, nous avons créer un fichier de configuration permettant à Jest d’interpréter le typescript.
Un git workflow a aussi été créé afin d'automatiser les tests d'intégrations. Ces tests sont lancés pour chaque push réaliser sur n'importe quelle branche.