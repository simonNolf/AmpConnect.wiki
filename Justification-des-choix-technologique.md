# Justification des technologies
Les Differentes technologie n'ont pas ete choisie sans consideration voici donc notre chemin de penssé.

## Le hardware
   ### Le raspbery Pie:
     Il a ete choisi d'utiliser un rasbpery pie pour 3 raison simple le cout est relativement bas les performance sont sifisante et surtout le micro ordinateur embarque toute les connectiques necesaire au projet. Il comprend a la fois le wifi et l'ethernet mais aussi et surtout une sortie audio analogique.
   ###  L'arduino :
     Le choix d'un arduino pour des differentes fonctionalitée electronique nous a paru naturel grace a son bas coup ca flexibilitée et ca basse consomation l'arduino nous parraisait etre l'util parfait pour notre projet de plus il ne necesitait pas de crée un circuit imprimer pour pouvoir etre utiliser ce qui facilite donc le developement

## Le Software 
nous avons choisi de crée 2 interface distincte pour notre projet une interface web et une application mobile.

### L'application 
le choix du language Kotlin pour developer l'application nous a parut plus que naturel vu qu'il est nativment suporter par android et qu'il a une syntaxe entre le python (que tout les membres metrisent) et le Java (que beaucoup voulais apprendre). le language presente aussi beaucoup de point fort comme la gestion des null.

###Le Web
####le back end
nous avons choisis de developer notre back end avec nodeJs et Express car ces technologie permettent une grande scalabilitée et son tres tres bien documentée en plus d'etre tres moderne de plus l'utilisation de typesrcipt permet des verification de type

#### le front end
le front end est pour ca part developer en angular car nous voulions aussi la robustesse du typescript et utiliser un framework moderne 
l'objectif de ce projet etant aussi d'aprendre de nouvelle technologie et vu que nous avions tous deja travailer soit avec Vue soit React nous avons decider d'utiliser le framework de google affin d'ajouter une corde a notre arc

####la DB
la db est une basse de donnée non relationelle qui tourne sous mongoDB nous n'avion pas besoin d'une base de donné relationel vu que le projet necesite de stoquer tres peu de donnée et qu'elle n'ont pas de lien entre elle. 