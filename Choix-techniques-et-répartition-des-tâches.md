# Choix techniques
Pour les besoins du projet, il était obligatoire de choisir une technologie web afin d'appréhender la communication client/serveur nécessaire. C'est pourquoi, il a été proposé de travailler sur une base Javascript avec NodeJS utilisant les websockets et naturellement une base de donnée MongoDB.

Afin de rendre le développement plus souple et plus rapide pour le temps impartis, nous avons décidé d'un commun accord de développer avec l'environnement Meteor, un framework open-source de développement web en JavaScript basé sur Node.js. Celui-ci confère une gestion à la fois client et serveur via la même application; tout en réalisant une synchronisation en temps réel des données.

De plus, l'interface de carte a été géré grâce à l'API OpenStreetMap. Celle-ci offre, entre autre, la possibilité d'afficher une carte et des "pins".

D'autre part, nous avons choisi de travailler avec le framework Materialize. Ce dernier est un framework CSS moderne et responsive basé sur le Material Design de Google. Ce choix a été étayé sur le fait qu'il permette une intégration clair et immédiate, ainsi que son esthétique moderne.

# Répartition des tâches
Depuis le cahier des charges, nous avons découpé le projet en cinq fonctionnalités, que nous avons distribué tel que : 
* Une map avec enregistrement des positions (HysenArsene, FlorianLdt)
* Un chat
* Une gestion des parcours / missions (sachant que 1 parcours est composé de plusieurs « étapes »). Un parcours est donc un enchaînement d'étape, avec un schéma prédéfinie mais qui peut bouger (pas de modification d'étapes mais une insertion d'une ou deux étapes supplémentaires dans le parcours d'une équipe)
* Profil / Equipe (Makeuu, Mortash)
* Panel de l'admin (Magmort)

