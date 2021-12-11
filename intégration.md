# Application Andriod , Interface Web ,Back end & site vitrine:
Le projet possede 2 interface l'application Android et l'interface web ,les 2 permetent d'interfacer avec le serveur Node JS en back end et de controler la musique qui est jouée sur l'ampli audio 
Le site vitrine a pour seul objectif de fournir une jolie interface pour les nouveau clien qui souhaiterai decouvir notre produit 

# Infrastrucutre reseau :
Notre Interface web est hebergée par le raspbery et communique avec le serveur via le reseau local( le back end etant heberger par le pi) tt comme l'application. Le Site vitrine quand a lui est hebergé sur le serveur de Louis De Wilde. Nous avons aussi un ESP8268 qui est connecter au reseau local et communique avec le pi viu ce dernier 

# Securité :
Vu que nos systemen principaux foncione tous via un reseau local nous n'avons pas vraiment de gros aspect de securité et vu que le systeme en general n'utilise pas de donnée il ny a rien qui pourais etre contourner de maniere malicieuse.
Pour ce qui est du site vitrine il dois etre heberger en https.

# Methodologie:

Durant ce projet, nous avons suivi la méthodologie Scrum. En effet, nous avons fait 5 sprints de 2 semaines . Pour chaque sprint, un nouveau Scrum Master sera choisi.

# Electronique
En terme hardware nous utilisont un raspbery pie 3B+ ou 4B (les 2 sont equivalent pour notre projet) nous avons aussi adruino(ESP8266) qui controle un potentiomettre controlable numeriquement (X9C103S de renesas) et un relais qui sont brancher dans l'ampli que l'on souhaite controler
