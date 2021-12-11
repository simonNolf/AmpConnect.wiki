# Application Android , Interface Web ,Backend & site vitrine:
Le projet possède 2 interface l'application Android et l'interface web ,les 2 permettent d'interfacer avec le serveur Node JS en backend et de contrôler la musique qui est jouée sur l'ampli audio 
Le site vitrine a pour seul objectif de fournir une jolie interface pour les nouveau client qui souhaiterai découvrir notre produit 

# Infrastructure réseau :
Notre Interface web est hébergée par le Raspberry et communique avec le serveur via le réseau local( le backend étant hébergé par le pi) tout comme l'application. Le Site vitrine quand a lui est hébergé sur le serveur de Louis De Wilde. Nous avons aussi un ESP8268 qui est connecter au réseau local et communique avec le pi via ce dernier. 

# Sécurité :
Vu que nos systèmes principaux fonctionnent tous via un réseau local nous n'avons pas vraiment de gros aspect de sécurité et vu que le système en général n'utilise pas de donnée il n’y a rien qui pourrais être contourner de manière malicieuse.
Pour ce qui est du site vitrine il dois être héberger en https.

# Méthodologie:

Durant ce projet, nous avons suivi la méthodologie Scrum. En effet, nous avons fait 6 sprints de 2 semaines . Pour chaque sprint, un nouveau Scrum Master sera choisi.

# Électronique
En terme hardware nous utilisons un Raspberry pie 3B+ ou 4B (les 2 sont équivalent pour notre projet) nous avons aussi adruino(ESP8266) qui contrôle un potentiomètre contrôlable numériquement (X9C103S de renesas) et un relais qui sont brancher dans l'ampli que l'on souhaite contrôler
