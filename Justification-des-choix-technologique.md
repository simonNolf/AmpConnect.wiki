# Justification des technologies
Les différentes technologies n'ont pas été choisies sans considération. Voici donc notre chemin de pensée.

## Le hardware
   ### Le raspberry Pi:
Il a été choisi d'utiliser un raspberry pi pour trois raisons simples : son coût est relativement bas, ses performances sont suffisantes et surtout le micro-ordinateur embarque toutes les connectiques nécessaires au projet. Il comprend à la fois le wifi et l'ethernet, mais aussi et surtout une sortie audio analogique.Nous n'avions pas considérer d'alternative car il n'y a pas d'alternative qui soit aussi peu cher, opensource et qui possède toute les connectique nécessaire.
   ###  L'arduino :
Nous avions besoin d'un micro contrôleur pour pouvoir placer les contrôles de l'ampli à l’intérieur de l'ampli nous avions donc plusieurs possibilité :
nous pouvions utiliser un PIC, un Teensy, un raspbery pico ou un arduino . Il n'y a pas de grosse différence entre les différents device pour notre utilisation. Nous avons donc choisi l'arduino au départ aussi car nous possédions déjà un kit de développement et nous étions familier avec le matériel et le software arduino.avec un peu de réflexion nous avons remarquer que le choix d'un arduino pour prendre en charge différentes fonctionnalités électroniques nous était paru naturel. Grâce à son bas coût, sa flexibilité et sa basse consommation, l'arduino nous paraissait être l'outil parfait pour notre projet. De plus, il ne nécessitait pas de créer un circuit imprimé pour pouvoir être utilisé, ce qui facilite donc le développement.

## Le Software 
Nous avons choisi de créer 2 interfaces distinctes pour notre projet : une interface web et une application mobile. 
### L'application 
Le choix du langage Kotlin pour développer l'application nous a paru plus que normal étant donné qu'il est nativement supporté par Android et qu'il a une syntaxe entre le Python (que tous les membres (de l'équipe) maîtrisent) et le Java (que beaucoup voulait apprendre). Le langage présente aussi de nombreux points forts comme la gestion des null. nous aurions pour travailler en JAVA qui est aussi suporter nativement par android mais JAVA ne possede pas la sintaxe legere et les securité  de kotlin 

### Le Web
#### Le back end
Nous avons choisi de développer notre back end avec NodeJs et Express car ces technologies permettent une grande scalabilité et sont très très bien documentées, en plus d'être très modernes. De plus, l'utilisation de Typesrcipt permet des vérifications de type. Nous aurions pus travailler avec flask ou caravel mais nous voulions par simplicité travailer dans le meme language en frond et en back end 

#### Le front end
Le front end est pour sa part développé en Angular car nous voulions utiliser un framework moderne et aussi profiter de la robustesse du typescript. 
L'objectif de ce projet étant aussi d'apprendre de nouvelles technologies et vu que nous avions tous déjà travaillé soit avec Vue soit avec  React, nous avons décidé d'utiliser le framework de Google. Ainsi nous ajoutons une corde à notre arc.

#### La DB
La DB est une base de données non-relationnelle qui tourne sous mongoDB. Nous n'avions pas besoin d'une base de données relationnelle car le projet nécessite de stocker très peu de données et que celles-ci n'ont aucun lien entre elles.D'autre gestionaire de base de donnée non relationel existe tel que CouchDB, CouchBase, Cassandra, HBase, Redis, Riak, Neo4J mais il ne sont pas aussi bien documenter que mongoDB