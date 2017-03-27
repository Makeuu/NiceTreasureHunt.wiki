Cette page Wiki va vous permettre de pouvoir installer le framework Meteor sur votre ordinateur, de savoir créer votre premier projet meteor et bien sûr d'éxécuter une application Meteor :

# Installation de Meteor

## Installation sur Windows

Afin d'installer Meteor sur Windows, veuillez vous rendre sur le site officiel du framework [https://www.meteor.com/install](https://www.meteor.com/install) et télécharger l'éxécutable correspondant.

Il faut ensuite exécuter le fichier `.exe` téléchargé et suivre simplement le processus d'installation.

## Installation sur Mac/Linux

Pour installer Meteor sur Mac ou Linux, ouvrir un Terminal et y lancer la commande `curl https://install.meteor.com/ | sh`

Patientez ensuite jusqu'à l'installation complète du framework.

# Créer un projet Meteor

Pour créer un projet Meteor, ouvrez une fenêtre du Terminal et lancer `meteor create <nom_du_projet>`

Par exemple, pour créer le projet MyFirstMeteorProject : 
![Créer un projet Meteor](https://github.com/FlorianLdt/NiceTreasureHunt/blob/wiki_attachments/wiki_attachments/wikiPictures/cmd_meteor_create.jpg?raw=true)

# Lancer un projet Meteor

Une fois un projet créé ou importé via Github par exemple, il suffit de se diriger dans le dossier du projet à l'aide du Terminal et d'exécuter la commande `meteor`

![Lancer un projet Meteor](https://github.com/FlorianLdt/NiceTreasureHunt/blob/wiki_attachments/wiki_attachments/wikiPictures/cmd_meteor.jpg?raw=true)

Une fois lancé, ouvrez votre navigateur internet et saisissez dans la barre d'adresse l'adresse donnée par la commande `meteor`. 

Dans le cas de l'exemple ci-dessus, il s'agit de `http://localhost:3000/`

![Ouvrir le projet sur un navigateur](https://github.com/FlorianLdt/NiceTreasureHunt/blob/wiki_attachments/wiki_attachments/wikiPictures/localhost.png?raw=true)

## Erreur courante rencontrée lors de la première exécution d'un projet Meteor

Il est courant de rencontrer cette erreur lors de la première exécution de la commande `meteor` : 

![Erreur courante rencontrée lors de la première exécution d'un projet Meteor](https://github.com/FlorianLdt/NiceTreasureHunt/blob/wiki_attachments/wiki_attachments/wikiPictures/meteor_error_npm.jpg?raw=true)

Pour corriger cette erreur, il suffit d'interrompre la commande en cours `Ctrl + C` puis de lancer `meteor npm install --save babel-runtime` 

![Correction de l'erreur babel-runtime](https://github.com/FlorianLdt/NiceTreasureHunt/blob/wiki_attachments/wiki_attachments/wikiPictures/cmd_npm_runtime.jpg?raw=true)

Exécutez à nouveau votre projet avec la commande `meteor` pour vérifier que tout fonctionne.

# Lancer l'utilitaire de BDD Mongo fourni par Meteor

Afin d'avoir accès à Mongo depuis Meteor, ouvrir un nouvel onglet du Terminal **(ATTENTION : GARDER VOTRE PROJET METEOR EN MODE RUN)**, et, toujours en étant dans le répertoire du projet, lancez`meteor mongo`

![Lancer Mongo via Meteor](https://github.com/FlorianLdt/NiceTreasureHunt/blob/wiki_attachments/wiki_attachments/wikiPictures/cmd_mongo.jpg?raw=true)

# Informations supplémentaires

Pour de plus amples informations sur l'utilisation de Meteor, rendez vous sur le site officiel : https://www.meteor.com/