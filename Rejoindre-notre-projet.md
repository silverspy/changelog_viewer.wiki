Vous rejoignez notre équipe voici les outils et la procédure pour commencer a travailler sur notre projet.

# Prérequis

Vous aurez besoin d'installer les logiciels suivants :

* [Node.js](https://nodejs.org) V8.0 ou supérieure
* [Visual Studio Code](https://code.visualstudio.com/Download) (Vous pouvez utilisez une autre IDE si vous le souhaitez mais nous ne détaillerons pas ici comment intégrés Visual Studio a notre projet)
* [Git](https://git-scm.com/downloads)

# Liens relatifs au projet :

* [Travis CI](https://travis-ci.com/silverspy/changelog_viewer) pour l'intégration continue
* [Trello](https://trello.com/b/REEvQqzv/changelog-viewer) notre kanban/gestionnaire de tickets

# Mise en place de Visual Studio Code et lancement du projet

1) Récupérer le projet depuis notre Git avec la commande suivante : 

`git clone https://github.com/silverspy/changelog_viewer.git`

2) Ouvrir visual studio puis aller dans File>Open Folder puis sélectionner la racine du projet ou ce trouve le fichier .vscode (celui-ci paramétreras automatiquement votre IDE)

3) Pour exécuter l'application en local : 

Dans Visual Studio Code sélectionnez le dossier /src/changelog_viewer puis clic droit "Open in terminal".

La première fois (ou lors de l'ajout de librairies a l’application) exécutez les commandes suivantes :

`npm install`

`npm start`

Les fois suivantes exécutez juste la commande suivante : 

`npm start`

Une fois les commandes suivantes exécutés une page web devrait s'ouvrir avec l'application lancée.

