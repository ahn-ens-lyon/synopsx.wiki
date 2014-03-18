### Utilisateurs
1. administrateur serveur
1. administrateur plateforme
1. développeur/administrateur projet(bdd)
1. encodeur projet(bdd)

### Cas d'utilisation
1. UseCase 1 - Phase d'installation / paramétrage

* installer baseX (_administrateur serveur_ / _administrateur plateforme_) 
* installer la distribution (synopsX) (_administrateur serveur_ / _administrateur plateforme_)
* mettre à jour la distribution (synopsX) (_administrateur serveur_ /_administrateur plateforme_ / _développeur-admin projet_)
* [paramétrer la distribution](https://github.com/ahn-ens-lyon/synopsx/wiki/Paramétrer la distribution) (synopsX) (_administrateur plateforme_ / _développeur-admin projet_)

2- UseCase 2 - Phase de gestion et édition les sources (adaptation de synopX)
* créer un projet (_développeur-admin projet_) - **répétable**
* affecter les droits sur le(s) projets (_développeur-admin projet_)
* ajouter ou développer des modules (_développeur-admin projet_)
* gérer les sources (_développeur-admin projet_ / _encodeur_)
  * charger les sources (bdd composée d'une collection de fichier par exple) (_développeur-admin projet_ / _encodeur_)
  * structurer les sources (bdd composée d'une collection de fichier par exple) (_développeur-admin projet_)
  * modifier les sources (_encodeur_)
  * affecter un schéma aux sources / Structure du projetD (_développeur-admin projet_ / _encodeur_)

* adapter les squelettes de la distrib par projet pour la publi° (_développeur-admin projet_)
  * développer les requêtes (modifier ou ajouter ajouter des xqm) (_développeur-admin projet_)
  * développer le front-end (modifier ajouter les XSLT, CSS, JS) (_développeur-admin projet_)

* valider les sources (encodeur)

3- UseCase 3 - Phase de Publication
	