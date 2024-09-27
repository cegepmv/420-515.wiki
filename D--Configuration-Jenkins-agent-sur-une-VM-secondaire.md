# Configuration Jenkins agent sur une VM secondaire

Démarrer une 2ième VM dans VMWare (fournit dans le cours)

## Mise à jour de la VM pour l'agent Jenkins
    
    sudo apt update

## Ajout de Java

    sudo apt install default-jre

Reférence:
https://opensource.com/article/19/11/install-java-linux

## Ajout de Maven

    sudo apt install maven -y

## Ajout de Docker engine

https://gcore.com/learning/how-to-install-docker-engine-debian/


# Ajout pour exception Nexus http

Ajout fichier pour repository insécure (non-https). 

    sudo vi /etc/docker/daemon.json

Contenu:

    {
        "insecure-registries" : [ "10.10.0.30:8082", "10.10.0.30:8081" ]
    }

Modification du fichier pour minikube config (ajout d'une adresse cidr).

sudo vi ~/.minikube/machines/minikube/config.json 

      "HostOptions" 
            "EngineOptions": {
                "InsecureRegistry": [ 
                    "X.X.X.X",
                    "172.16.189.130/32"  
                    ]}


# Ajout de la connexion vers cette VM dans Jenkins

Connexion sur adresseIp:8080

1. Entrez votre usager (admin) et le mot de passe temporaire local pour la VM.

2. Cliquez sur *Administrer Jenkins*.

3. Cliquez sur *Nodes*.

Vous devriez voir le Controlleur comme seul Node dans la liste.

4. Cliquez sur * + New Node *

    Entrez le nom du noeud: *JavaAgent*
    Type : *Permanent Agent*

5. Cliquez sur Créer.

Dans le prochain formulaire, entrez des valeurs dans les champs suivants:

        Répertoire de travail du système distant
            /home/user1

        Étiquettes (sera utilisé dans votre pipeline)
            *JavaAgent*

        Méthode de lancement
            Launch agents via SSH

        Host
            L'adresse IP de votre VM (secondaire)

        Crendetials
            user1 et mot de passe donné pour cette VM

        Host Key Verification Strategy
            Non Verifying Verification Strategy

        Advanced
            Entrez le chemin pour votre commande java. Exemple: /usr/bin/java


        Choisissez ces credentials une fois ajouté dans la fenêtre Modal.

 ![image](img/create_jenkins_config.png)



6. Cliquez sur *enregistrer* à la fin.

# Non fonctionnel
 ![image](img/create_jenkins_agent.png)

# Fonctionnel
 ![image](img/jenkins_agent_fonctionnel.png)

# Démarrer minikube

    minikube start

 # Création du namespace visé sur l'agent

    minikube kubectl -- create namespace demomaintenance

# Ajout des credentials pour Nexus (dépôt docker)

    minikube kubectl -- create secret docker-registry regcred --docker-server=172.16.189.130:8082 --docker-username=deploy-user --docker-password=Pass123! --docker-email=de@deploy.com --namespace=demomaintenance

# Ajout des variables d'environnements (dans Jenkins-Administrer-Nodes-Nom de l'agent)

Ajouter l'adresse ip et le port du dépot docker dans Nexus: 

NEXUS_1 : 10.10.0.30:8082

Ajouter le mot de passe du serveur Nexus pour le dépot Docker: 

NEXUS_DOCKER_PASSWORD: Pass

NEXUS_DOCKER_USERNAME: user1

ENV_KUBE: vm (ou dev)

 ![image](img/env_var.png)

