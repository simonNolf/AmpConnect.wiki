# Justification des technologies
Les différentes technologies n'ont pas été choisies sans considération. Voici donc notre chemin de pensée.

## Le hardware
   ### Le raspberry Pi:
Il a été choisi d'utiliser un raspberry pi pour trois raisons simples : son coût est relativement bas, ses performances sont suffisantes et surtout le micro-ordinateur embarque toutes les connectiques nécesaires au projet. Il comprend à la fois le wifi et l'ethernet, mais aussi et surtout une sortie audio analogique.
   ###  L'arduino :
Le choix d'un arduino pour (prendre en charge?) différentes fonctionnalités électroniques nous a paru naturel. Grâce à son bas coût, sa flexibilité et sa basse consommation, l'arduino nous paraissait être l'outil parfait pour notre projet. De plus, il ne nécessitait (demande?) pas de créer un circuit imprimé pour pouvoir être utilisé, ce qui facilite donc le développement.

## Le Software 
Nous avons choisi de créer 2 interfaces distinctes pour notre projet : une interface web et une application mobile. 
### L'application 
Le choix du langage Kotlin pour développer l'application nous a paru plus que naturel (synonyme? -> il revient +ieurs fois) étant donné qu'il est nativement (pas sur que ca se dise dans le contexte, initialement pe?) supporté par Android et qu'il a une syntaxe entre le Python (que tous les membres (de l'équipe) maîtrisent) et le Java (que beaucoup voulait apprendre). Le langage présente aussi beaucoup de (de nombreux?) points forts comme la gestion des null (des quoi?).

### Le Web
#### Le back end
Nous avons choisi de développer notre back end avec NodeJs et Express car ces technologies permettent une grande scalabilité et sont très très bien documentées, en plus d'être très modernes. De plus, l'utilisation de Typesrcipt permet des vérifications de type.

#### Le front end
Le front end est pour sa part développé en Angular car nous voulions utiliser un framework moderne et aussi (profiter de?) la robustesse du typescript. 
L'objectif de ce projet étant aussi d'apprendre de nouvelles technologies et vu que nous avions tous déjà travaillé soit avec Vue soit avec  React, nous avons décidé d'utiliser le framework de Google. afin d'ajouter (Ainsi nous ajoutons?) une corde à notre arc.

#### La DB
La DB est une base de données non-relationnelle qui tourne sous mongoDB. Nous n'avions pas besoin d'une base de données relationnelle vu que (car) le projet nécessite de stocker très peu de données et que celles-ci n'ont aucun lien entre elles.