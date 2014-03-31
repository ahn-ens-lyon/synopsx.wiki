https://docs.google.com/presentation/d/1OeJpz9V5SoNnuEqJjAY4TsevaumhhDAtio56wm01Pw4/present#slide=id.p

### Configuration de SynopsX pour le projet

Qui : 
- administrateur/développeur du projet

Quoi : 
- Donner un nom au projet (deviendra l'espace de nom)
- Gérer des utilisateurs (création/suppression de compte et affection de droits d'après les profils utilisateur)

### Gérer les sources

La bdd sera composée d'une collection de fichiers

Qui : 
- encodeur/resp. scientifique du projet

Quoi :
* charger ou modifier une source : ajout/modif/suppression d'un fichier dans la bdd
* organiser les sources : peut-on penser à une organisation en sous-répertoires dans la webapp d'après le type de contenu/source (manuscrit, édition) ou de format (EAD, TEI) ou à un système de nommage ou à un mécanisme pour chercher l'info existant par ex. dans l'entête de la source. Doit-on donner un niveau de validité par rapport à la publication de cette source (ex : 1 = en construction, 2 = mûr pour la publication, 3 = en révision, c'est à dire revient au stade de non publiable alors qu'il a été pendant un temps)
* affecter un schéma à une source

### Adapter les squelettes / templates

Qui : 
- développeur du projet 

Quoi : 
* développer des fonctions : A un niveau moindre, il s'agira juste d'adapter les requêtes xqm à nos besoins, ou alors de concevoir et développer un à plusieurs modules (regroupant plusieurs fonctions). Le développement peut se faire dans le cadre du projet ou dans le cadre d'une collaboration avec d'autres projets de publication ayant le même besoin (Biblio).
* développer le front-end (modifier ajouter les XSLT, CSS, JS) 
  
