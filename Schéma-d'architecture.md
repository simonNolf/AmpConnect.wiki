![](https://github.com/simonNolf/AmpConnect/blob/main/images/architecture-Ampconnect.PNG)

## explications

Notre projet est divisé en deux parties.
La première, qui est la plus petite, est constitué d’un VPS qui permettra d’héberger le site web vitrine de notre projet. Le VPS contiendra un server web et DNS ce qui nous permettra de déployer le site au grand public.
La seconde possède comme point central un Raspberry pi qui hébergera une interface web, une base de données MongoDB ainsi qu’une API.

Deux choses communiqueront avec cette api :
* L’interface web
* L'application mobile

Pour terminer, Le Raspberry pi est relié à un ampli ce qui permettra d’acheminer le son. Un Arduino est aussi la afin de modifier le son de l’ampli et de permettre à l’utilisateur de l’éteindre quand il le souhaite sur les différentes plate-formes qui lui seront proposées ( l’application mobile et l’interface web ) .
