# Laboratoire Jenkins

Le but de ce laboratoire est d'explorer les liens entre vos projets Maven fait dans le laboratoire précédent, le dépôt Nexus et de comprendre comment faire un projet de déploiement en continu avec Jenkins.

## Pondération

15%

# Contexte

Vous devez migrer le projet sur Jenkins et vous assurer qu'il fonctionne toujours et qu'il respecte certains critères de qualité.

# Le projet

Suite de votre projet (individuel cette fois-ci).

# Objectifs et évaluations

## Migrer vers Jenkins

Créer un pipeline avec votre branche *dev*.

- Spring Framework (issue du Spring Boot 3.3.3)
- Spring Boot 3.3.3
- Java 17 seulement

Créer un fichier *jenkinsfile* qui service pour la création de l'image Docker de votre API.

Donnez un le nom de votre pipeline avec le nom de votre *repository* dans github. Par exemple: cls515-labmaven-eq18.

Changez le nom *artifactId* en y ajouter le nom de votre équipe comme par exemple *cls515-labmaven-eq18*. Le nom du pipeline doit être le même que le nom de l'image docker et de la valeur de l'artifactId.

## Exécution du code dans Jenkins (40%)

- Exécution avec succès de mvn compile, test, package.
- Création de l'image Docker.
- Chargement de l'image Docker sur le dépôt Nexus.

### Tutoriel pour la création simple d'une image Docker
https://github.com/domleg45/420-515/wiki/C--Cr%C3%A9er-Image-Docker

### Tutoriel pour la création d'un pipeline Jenkins
https://github.com/domleg45/420-515/wiki/E---Cr%C3%A9ation-du-pipeline-Jenkins


## Fix pour les tests unitaires. (30%)

- Ajout de couverture de tests unitaires pour le code actuel. Plus le pourcentage sera élevé. Plus vous aurez de chance d'avoir les 20% dédié pour cette amélioration.
- Ajoutez un mécanisme pour bloquer la création de l'image Docker à 60% de couverture des tests unitaires.

## Participation individuelle et amélioration de l'application (30%)

- Créez les branches selon le principe gitflow.

# Date limite pour la remise du laboratoire

16 octobre jusqu'à 21h heure de l'est
*Pull Request* de *dev* (vos changements) vers *release* -> une branche crée à partir de la branche originale (production ou *main*).

# Accès

## Agents
Les agents Jenkins disponibles sont :

JavaAgent

JavaAgent2

## Jenkins
Jenkins: http://10.10.0.30:8080/

## Nexus
Nexus: http://10.10.0.30:8081/

# Variables d'environnements
Les variables ci-dessous sont disponible dans les agents qui vont exécuter vos stages. Il n'est pas nécessaire de les assigner à des valeurs.

NEXUS_1 (valeur du dépot, son url avec le port).

NEXUS_DOCKER_PASSWORD (mot de passe Nexus)

NEXUS_DOCKER_USERNAME (usager Nexus)