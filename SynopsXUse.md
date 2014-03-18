### Spécifications

* [Spécifications pour le développement et la gestion de projet de SynopsX](https://github.com/ahn-ens-lyon/synopsx/wiki/SpecsDev)
* [Spécifications pour l'utilisation et installation de synopsX dans le cadre d'un projet de recherche](https://github.com/ahn-ens-lyon/synopsx/wiki/SpecsUse)

### Utilisateurs
1. administrateur serveur
1. administrateur plateforme
1. développeur/administrateur projet(bdd)
1. encodeur projet(bdd)

### Cas d'utilisation
1- UseCase 1 - Phase d'installation / paramétrage
* installer baseX (_administrateur serveur_ / _administrateur plateforme_) 
* installer la distribution (synopsX) (_administrateur serveur_ / _administrateur plateforme_)
* mettre à jour la distribution (synopsX) (_administrateur serveur_ /_administrateur plateforme_ / _développeur-admin projet_)
* [paramétrer la distribution](https://github.com/ahn-ens-lyon/synopsx/wiki/Paramétrer la distribution) (synopsX) (_administrateur plateforme_ / _développeur-admin projet_)

2- UseCase 2 - Phase de gestion et édition les sources (adaptation de synopX)
* créer un projet (_développeur-admin projet_) - 
* affecter les droits sur le(s) projets (_développeur-admin projet_)
* [Gérer les sources](https://github.com/ahn-ens-lyon/synopsx/wiki/Gérer les sources) (_développeur-admin projet_ / _encodeur_)
* [Adapter les squelettes / Ajouter des modules](https://github.com/ahn-ens-lyon/synopsx/wiki/Adapter les squelettes) (_développeur-admin projet_)  
* valider les sources (encodeur)

3- UseCase 3 - Phase de Publication
	