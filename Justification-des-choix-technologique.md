# Justification des technologies
Les différentes technologies n'ont pas été choisies sans considération. Voici donc notre chemin de pensée.

## Le hardware
   ### Le Raspberry Pi:
Il a été choisi d'utiliser un Raspberry Pi pour trois raisons simples : son coût est relativement bas, ses performances sont suffisantes et surtout le micro-ordinateur embarque toutes les connectiques nécessaires au projet. Il comprend à la fois le wifi et l'ethernet, mais aussi et surtout une sortie audio analogique. Nous n'avions pas considéré d'alternative car il n'y existe pas d'alternative qui soit aussi peu cher, opensource et qui possède toutes les connectiques nécessaires.
   ###  L'arduino :
Nous avions besoin d'un micro-contrôleur pour pouvoir placer les contrôles de l'ampliphicateur à l'intérieur de l'ampliphicateur. Nous avions donc plusieurs possibilités :
nous pouvions utiliser un PIC, un Teensy, un Raspberry Pi Pico ou un arduino . Il n'y a pas de grosse différence entre les différents devices dans le cadre de notre utilisation. Nous avons donc choisi l'arduino au depart entre autres car nous possédions déjà un kit de développement. De plus, nous étions familiers avec le matériel et le software arduino. Apres réflexion, nous avons remarqué que le choix d'un arduino pour prendre en charge différentes fonctionnalités électroniques nous était paru naturel. Grâce à son bas coût, sa flexibilité et sa basse consommation, l'arduino nous paraissait être l'outil parfait pour notre projet. De plus, il ne nécessitait pas de créer un circuit imprimé pour pouvoir être utilisé, ce qui facilite donc le développement.

## Le Software 
Nous avons choisi de créer 2 interfaces distinctes pour notre projet : une interface web et une application mobile. 
### L'application 
Le choix du langage Kotlin pour développer l'application nous a paru plus que normal étant donné qu'il est nativement supporté par Android et qu'il a une syntaxe entre le Python (que tous les membres (de l'équipe) maîtrisent) et le Java (que beaucoup voulait apprendre). Le langage présente aussi de nombreux points forts comme la gestion des null. nous aurions pour travailler en JAVA qui est aussi suporter nativement par android mais JAVA ne possede pas la sintaxe legere et les securité  de kotlin 

## Le Software 
Nous avons choisi de créer 2 interfaces distinctes pour notre projet : une interface web et une application mobile. 
### L'application 
Le choix du langage Kotlin pour développer l'application nous a paru plus que normal étant donné qu'il est nativement supporté par Android et qu'il a une syntaxe entre le Python (que tous les membres de l'équipe maîtrisent) et le Java (que beaucoup voulaient apprendre). Le langage présente aussi de nombreux points forts, comme la gestion des null. Nous aurions pû travailler en Java, qui est aussi supporté nativement par Android, mais Java ne possède pas la syntaxe légère et les sécurités  de Kotlin. 

### Le Web
#### Le back end
Nous avons choisi de développer notre back end avec NodeJs et Express car ces technologies permettent une grande scalabilité et sont très très bien documentées, en plus d'être très modernes. De plus, l'utilisation de Typesrcipt permet des vérifications de type. Nous aurions également pû travailler avec Flask ou Caravel mais nous voulions, par simplicité, travailler dans le même langage en front et en back end.
##### Node 
* application créée avec Node

![application créée avec node](https://www.mobileappdaily.com/public/uploads/mad_4831e85bf0.png)

* utilisation de node

![](https://tsh.io/wp-content/uploads/2020/06/Stackoverflow-2019-survey_.png)

##### Express 

* application utilisant express

![](https://www.startechup.com/wp-content/uploads/Expressjs-What-it-is-used-for-and-when-where-to-use-it-for-your-enterprise-app-development.jpg)

* utilisation d'Express

![](https://blog.dyma.fr/content/images/2020/02/express.png)
#### Le front end
Le front end est pour sa part développé en Angular car nous voulions utiliser un framework moderne et aussi profiter de la robustesse du typescript. 
L'objectif de ce projet étant aussi d'apprendre de nouvelles technologies et vu que nous avions tous déjà travaillé soit avec Vue soit avec  React, nous avons décidé d'utiliser le framework de Google. Ainsi nous ajoutons une corde à notre arc.

* site créés avec Angular

![](https://www.amarinfotech.com/wp-content/uploads/2018/04/Top-Websites-Developed-with-AngularJS.jpg)

#### La DB
La DB est une base de données non-relationnelle qui se trouvera en local dans un fichier JSON. On utilise un fichier JSON car on a apas besoin de beaucoup d'informations a enregistrer. afin d'optimiser les ressources de notre utilisateur nous avons donc décidé d'utiliser un fichier JSON afin de simuler une base de données locale.