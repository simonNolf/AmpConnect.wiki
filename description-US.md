# Description des User Story

## User Story n°1: structure interface web
### Description
```
- En tant qu'utilisateur
- je souhaite avoir une interface web
- afin d'interagir avec mon AmpConnect
```
### Technical Tasks
- [] créer le site
- [] création de la maquette
- [] création des différent composants du site
- [] routage des différent composants

### critères de validation
l'interface web dois s'afficher lorsque l'on navigue sur l'ip de l'AmpConnect

### estimation de la durée
10h
valeur : élevé


## User Story n °2: site web vitrine
### Description
```
- En tant que visiteur
- Je souhaite avoir un site web
- Afin d'y retrouver les différentes informations relatives au produit AmpConnect
```
### Technical Tasks
- [] créer la page vitrine
- [] ajouter la description du produit sur la page web
- [] ajouter des image du produit sur la page web
- [] héberger le site sur internet
- [] obtenir les certificats SSL et https
- [] mettre en place le référencement du site

### critères de validation
je sais accéder à la page de présentation et y naviguer grâce aux liens à travers les différentes pages. j'y trouve de la documentation claire, je sais prendre connaissance de toutes les fonctionnalités du prduit AmpConnect.

### estimation de la durée
10h
valeur : basse

## User Story n°3 : Alimentation Ampli On-Off
### Description
```
- En tant que utilisateur Invité ou Administrateur
- Je souhaite pouvoir allumer l'ampli
- Afin de pouvoir écouter ma musique
```

Afin de pourvoir jouer un son sur l'ampli , celui-ci doit être allumable depuis l'interface WEB.

Pour ce faire, il faut connecter un Arduino à l'alimentation d'un ampli.

Cet Arduino communique avec un Raspberry afin d'obtenir une connexion a l'API.

### Technical Task

- [ ] Lier l'ampli à l'Arduino
- [ ] faire communiquer l'Arduino au Raspberry
- [ ] Coder l'Arduino afin de gérer un interrupteur permettant la mise sous tension de l'ampli

### Estimation de la durée
Tache moyenne
15h

### Critère d'acceptation

- [ ] L'ampli est allumable à distance
- [ ] L'ampli est éteignable à distance

### Maquette
<a href="https://ibb.co/sbDGNJP"><img src="https://i.ibb.co/bQyZCR3/sch-ma.png" alt="sch-ma" border="0"></a>

## User Story n°4 : Android App
###Description
```
- En tant qu'utilisateur
- je souhiate avoir une interface android
- afin de pouvoir gérer mon ampConnct deuis mon gsm
```

### Technical Task
- [ ] créer la barre de navigation
- [] créer les différentes pages
- [] lier les différentes pages

### estimation de la durée
10h
valeur : important

### critère d'acceptation
- l'appli s'affiche correctement
- la navigation se fait de manière intuitive

## User Story n°5 : Ampli volume UP / DOWN
### Description
```
- En tant qu' utilisateur,
- Je souhaite pouvoir modifier le volume de l'amplificateur depuis l'interface web ou mobile
- Afin de pouvoir écouter la musique comme je le souhaite
```

### Technical Task

- [ ] Lier l'ampli à l'Arduino
- [ ] faire communiquer l'Arduino au Raspberry
- [ ] Coder l'Arduino afin d' augmenter ou de diminuer le volume de l'ampli
- [ ] Contrôler le volume de l'ampli depuis l'interface mobile
- [ ] Contrôler le volume de l'ampli depuis l'interface web
- [ ] Ajouter un retour après chaque modifications de volume pour valider la réception de l'information par l'arduino

### Estimation de la durée
Tache moyenne
10h

### Critère d'acceptation

- [ ] Le son augmente à distance en appuyant sur le bouton de l'interface web / mobile
- [ ] Le son diminue à distance en appuyant sur le bouton de l'interface web / mobile

### Maquette
<a href="https://ibb.co/sbDGNJP"><img src="https://i.ibb.co/bQyZCR3/sch-ma.png" alt="sch-ma" border="0"></a>

## User Story n °7: YouTube Links
```
- En tant qu'utilisateur,
- je dois pouvoir steamer de la musique via un lien YouTube.
- afin d'en profiter comme je le souhaite
```

### Technical Task
- [] s'informer sur l'API Youtube
- [] récupérer les vidéo depuis l'API YouTube
- [] lancer les vidéo dans l'application


### critères de validation
- [] obtenir une liste de vidéo et savoir les lire

### estimation de la durée
15h
valeur : moyen

## User Story n °8: DAB+ support
```
- En tant qu'utilisateur,
- je dois pouvoir écouter la radio en DAB+
- afin d'en profiter lorsque je le désire
```

### Technical Task
- [] s'informer sur le DAB+
- [] l'implémenter
- [] récupérer le signal
- [] envoyer le sifgnal sur le pie

### critères de validation
- [] j'arrive a écouter du flux provenant du DAB+

### estimation de la durée
20h
valeur : bas

## User Story n °9: Output sélection
```
- En tant qu'administrateur,
- je souhaite pouvoir sélectionner la sortie que je veux utiliser
- afin d'utiliser la sortie voulue.
```

### Technical Task
- [] choisir l'output

### critères de validation
-[] je sais choisir sur quel output je sort le son

### estimation de la durée
15h
valeur : bas

## User Story n °10: Auto discoverabilité
```
- En tant qu'utilisateur,
- je souhaite que les différents AmpConnect sur mon réseau apparaissent sans configuration sur mon dashboard
- afin de pouvoir sélectionner celui que je veux utiliser.
```

### Technical Task
- [] je sais voir quels appareils sont disponibles

### critères de validation
- [] je sais choisir mon périphérique de sortie

### estimation de la durée
10h
valeur : bas

## User Story n °11: Déclenchement reconnaissance vocale
```
- En tant qu'utilisateur,
- je dois pouvoir déclencher avec la voix la reconnaissance vocale
- afin de contrôler le Raspberry au moyen de ma voix.
```

### Technical Task
- [] s'informer sur le module
- [] l'implémenter
- [] permettre l'auto-déclenchement

### critères de validation
- [] lorsque je parle mon interface le reconnait

### estimation de la durée
20h
valeur : bas

## User Story n °12: Multiroom support
```
- En tant qu'utilisateur,
- je souhaite pouvoir diffuser de la musique sur plusieurs appareils en même temps
- afin de jouer ma musique à plusieurs endroits.
```

### Technical Task
- [] voir les périphérique disponible
- [] dire au autres périphériques qui est le 'maitre'
- [] dire au périphérique maitre qui sont les 'esclaves'

### critères de validation
- [] je sais steamer sur plusieurs appareils en même temps 

### estimation de la durée
15h
valeur : bas

## User Story n °13: Android local
``` 
- En tant qu'utilisateur,
- je souhaite pouvoir steamer ma musique qui se trouve sur mon appareil
- afin de l'écouter à ma guise
```

### Technical Task
- [] steamer de la musique qui se trouve sur mon gsm
- [] choisir la musique que je stream

### critères de validation
- [] je sais streamer de la musique locale depuis mon gsm

### estimation de la durée
15h
valeur : important

## User Story n °14: Android YouTube
```
- En tant qu'utilisateur,
- je souhaite pouvoir steamer de la musique depuis YouTube
- afin de profiter lorsque j'en ai envie.
```
### Technical Task
- [] chercher la musique
- [] avoir un champ de recherche
- [] savoir lancer la musique sur youtube

### critères de validation
- [] je sais streamer de la musique depuis youtube
- [] je sais chercher de la musique sur youtube

### estimation de la durée
20h
valeur : important

## User Story n °15: DLNA support
```
- En tant qu'utilisateur,
- je dois pouvoir steamer de la musique au travers d'un flux DLNA
- afin d'accéder a mon AmpConnect
```

### Technical Task
- [] s'informer sur le plugin
- [] l'implémenter

### critères de validation
- [] vérifier que le DLNA fonctionne

### estimation de la durée
15h
valeur : bas

## User Story n° 16 : Web Local
```
- En tant qu'utilisateur,
- je souhaite pouvoir steamer de la musique qui se trouve sur mon ordinateur
- afin de pouvoir la steamer
```

### Technical Task
- [] créer le formulaire pour upload la musique
- [] lier a la db
- [] supprimer le fichier de la db après la lecture

### critères de validation
- [] le sais écouter une musique depuis l'interface web
- [] le fichier se supprim de la db a la fin de la musique

### estimation de la durée
10h
valeur : important
## User Story n°17 : page contact
```
- En tant qu'utilisateur,
- je souhaite pouvoir contacter les fabriquant a tout moment
- afin de bénéficier d'aide si besoin
```

### Technical Task
- [] réer la page
- [] accéder a la page

### critères de validation
- [] je sais accéder a la page de contact

### estimation de la durée
5h
valeur : moyen