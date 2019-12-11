# Document de specification technique
## Spring application

Rédigé par :

* Bastien Didier
* Gilles Labrousse
* Kamal Aarab
* Emma Dos Santos
* Brian Grillot






## Contexte de l'application

Cette application web permmettant la visualisation des message de commit d 'un gestionnaire de code distant a l'aide de son url a été développée dans le cadre de notre première année de master plus précisement pour le cours de développement collcaboratif 


## Limite de l'application

Cette application a pour object la visualisation desmessages de commits pour un repertoire d'un gestionnaire de code distant. A l'heure actuelle seuls les gestionnnaire de code distant suivant sont supportés : 

*github

de plus l'application ne gere l'utilisation du repertoire (push, pull, fork ...)



## Exigences
 
#### Disposer d'une application pouvant acceder a tous les commits de n'importe quel repertoire git accessible

#### Pour tous repertoire git accessible l'application doit pouvoir lister l'ensemble des commits ainsi que leur message

#### L'application doit pouvoir supporter plusieurs gestionnaire de code

#### L'application web doit pouvoir fonctionner que l'url du repertoire distant soit sur github ou gitlab

#### Le développement de l'application doit se faire a l'aide d'un gestionnnaire de code style git

#### L'application doit detecter automatiquement le type de repertoire (github, gitlab)
#### L'application doit pouvoir exporter la liste de commit au format pdf
#### L 'application doit pouvoir etre deployé a l'aide d'une image Docker
#### L'application doit pouvoir permettre de s'identifier au gestionnaire de code





## Specification fonctionnelles de l'application


Les fonctions de l'application soint les suivantes
* acceder a la liste des commits pour un repertoire distant
* detecter automatiquement le type du repertoire distant 
* exporter la liste au format PDF
* gerer l'authetification aux gestionnaire de code  pour les repertoires privés






