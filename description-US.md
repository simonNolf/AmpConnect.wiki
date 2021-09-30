# Description des User Story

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

## User Story n°5 : Ampli volume UP / DOWN
### Description
```
- En tant qu' utilisateur Invité ou Administrateur
- Je souhaite pouvoir modifier le volume de l'amplificateur depuis l'interface web ou mobile
- Afin de pouvoir écouter la musique comme je le souhaite
```

Afin de pourvoir augmenter ou diminuer le volume sur l'ampli , le volume doit être modifiable depuis l'interface WEB.

Pour ce faire, il faut connecter un Arduino à l'alimentation d'un ampli.

Cet Arduino communique avec un Raspberry afin d'obtenir une connexion a l'API.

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