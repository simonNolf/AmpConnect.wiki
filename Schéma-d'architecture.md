![](https://github.com/simonNolf/AmpConnect/blob/main/images/archi-Ampconnect.PNG)

## explications

Notre projet est divisé en deux parties
La première, qui est la plus petite, est constitué d’un VPS qui permettra d’héberger le site web vitrine de notre projet. Le VPS contiendra un server web et DNS se qui nous permettra de déployer e site au grand public
La seconde possède comme point centrale un Raspberry pi qui hébergera une interface web, une base de données MongoDB ainsi qu’une API.

Deux choses communiqueront avec cette api :
* L’interface web
* Une application mobile

Pour terminer, Le Raspberry pi est relié a un ampli ce qui permettra d’acheminer le son. Un Arduino est aussi la afin de modifier le son de l’ampli et de permettre a l’utilisateur de l’éteindre quand il le souhaite sur les différente plate-forme qui lui seront proposé ( l’application mobile et l’interface web ) .
