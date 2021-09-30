# Description des User Story

## 

## User Story n°3 : Alimentation Ampli On-Off
### Description
```
- En tant que utilisateur Invité ou Administrateur
- Je souhaite pouvoir allumer l'ampli
- Afin de pouvoir écouter ma musique
```

Afin de pourvoir jouer un son sur l'ampli , celui-ci doit être allumable depuis la page d'administration du site.

Pour ce faire, il faut connecter un Arduino à l'alimentation d'un ampli.

Cet Arduino communique avec un Raspberry afin d'obtenir une connexion au site Administrateur.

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