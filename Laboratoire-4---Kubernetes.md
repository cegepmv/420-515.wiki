# Laboratoire 4 - Kubernetes

Le but de ce laboratoire est de déployer vos projets Maven fait dans les laboratoires précédents. Le déploiement sera fait à partir de l'image Docker qui a été déposé dans le dépôt Nexus. 

## Pondération

15%

# Contexte

Vous devez déployer le projet dans Kubernetes (minikube) à partir de fichier descriptifs de format YAML.

# Schéma


![image](img/serveurEtapes.png)

# Le projet

Suite de votre projet du laboratoire 3. Dans la branche *dev* ou *develop*.

# Objectifs et évaluations

## Déployer sur Minikube

Créer un pipeline avec votre branche *dev*.

Ajouter à votre fichier *jenkinsfile* les stages pour déployer sur Kubernetes.

Créer 2 jeux de configuration pour travailler sur votre VM ou dans l'environnement *dev*.

## Exécution du code dans Jenkins (50%)

- Chargement de votre image Docker sur minikube.
- Ajout des étapes pour créer un NodePort ou un Load Balancer.
- Création du namespace.

### Tutoriel pour le déploiement sur Kubernetes
https://github.com/domleg45/420-515/wiki/F---Pr%C3%A9parer-Deploy-Kubernetes

## Gestion des configurations (50%)

- 2 jeux de configurations YAML (VM et dev).
- Utilisez des paramètres pour choisir un environnement plutôt qu'un autre.
- Utilisez des conditions pour raccourcir la durée de l'exécution des commandes.

Voir les notes de cours pour la configuration:
https://github.com/domleg45/420-515/wiki/7---Gestion-d'environnement


# Date limite pour la remise du laboratoire

11 novembre 2024 11h heure de l'est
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

USER_KUBE_1 (valeur user1 - utilisateur pour minikube)

NEXUS_DOCKER_USERNAME (usager Nexus)

MINIKUBE_1 (valeur 10.10.0.41 serveur minikube 1)

MINIKUBE_2 (valeur 10.10.0.42 serveur minikube 2)

MINIKUBE_3 (valeur 10.10.0.43 serveur minikube 3)

ENV_KUBE ( **dev** sur les serveurs du Cégep et **vm** pour les serveurs locaux)

# Credentials

NEXUS_PASSWORD = credentials('DEPLOY_USER_PASSWORD')   (ligne à ajouter dans environment de votre Jenkinsfile)

Pour le SSH agent pour se connecter à minikube:

Minikube 1

credentials : ['minikube-dev-1-ssh']

Minikube 2

credentials : ['minikube-dev-2-ssh']

Minikube 3

credentials : ['minikube-dev-3']

# Code pour se connecter à Jenkins (autre serveur via ssh)

    sshagent(credentials : ['minikube-dev-3']) {
                  echo "connect to ${env.DEPLOY_SERVER}"

## Copier les configurations dans votre répertoire de travail

Où ENV_CUBE est votre répertoire de configuration pour les configurations en dev (valeur=dev).

Où DEPLOY_SERVER est 10.10.0.41,  10.10.0.42 ou  10.10.0.43.

Où EQUIPE est le répertoire que vous allez créer pour copier vos configurations.

               sh '''
                      [ -d ~/.ssh ] || mkdir ~/.ssh && chmod 0700 ~/.ssh
                      ssh-keyscan -t rsa,dsa ${DEPLOY_SERVER} >> ~/.ssh/known_hosts
                      ssh ${USER_MINIKUBE}@${DEPLOY_SERVER} "rm -rf ${USER_PERSONNEL}"
                      ssh ${USER_MINIKUBE}@${DEPLOY_SERVER} "mkdir ${USER_PERSONNEL}"
                      ssh ${USER_MINIKUBE}@${DEPLOY_SERVER}
                      scp -r config/${ENV_KUBE} ${DEPLOY_SERVER}:/home/${USER_MINIKUBE}/${USER_PERSONNEL}
                      