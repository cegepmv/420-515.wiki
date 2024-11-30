# Préparation de l'environnement pour déployer sur Kubernetes.

1. Vérifier l'information sur minikube

minikube kubectl cluster-info

Kubernetes control plane is running at https://192.168.49.2:8443
CoreDNS is running at https://192.168.49.2:8443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

# Préparer le déploiement sur Kubernetes

https://bell-sw.com/blog/how-to-deploy-spring-boot-application-on-kubernetes/

Voir tous les pods déjà sur votre default namespace.

    minikube kubectl -- get pods -A

# Créer un namespace dans Kubernetes

    minikube kubectl -- create namespace eq18


# Création du fichier YAML pour décrire l'application qui sera déployé.

    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: cls515-labmaven-eq18
    namespace: eq18
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: cls515-labmaven-eq18
    template:
        metadata:
        labels:
            app: cls515-labmaven-eq18
        spec:
        containers:
            - name: cls515-labmaven-eq18
            image: $NEXUS_1/edu.mv/cls515-labmaven-eq18:$VERSION
            ports:
                - containerPort: 8082
        imagePullSecrets:
            - name: regcred
        restartPolicy: Always


# Configuration des imagePullSecret

Pour obtenir la possibilité d'utiliser les credentials dans notre définition (ci-haut), il faut créer la valeur **regcred**.

    minikube kubectl -- create secret docker-registry regcred --docker-server=172.16.189.130:8082 --docker-username=deploy-user --docker-password=Pass123! --docker-email=de@deploy.com --namespace=eq18

## Créer un clone sur la VM

Ajout clef ssh dans votre compte github. 
    
Voir la documentation: 
https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

    git clone git@github.com:domleg45/cls515-labmaven-eq18.git

## Optionel - Ajout Maven sur la VM (si Maven n'esty pas installé)

    sudo apt install maven -y

## Optionel - Créer une clef privée et publique pour une connexion ssh.

     ssh-keygen -f ~/.ssh/jenkins_agent_key
 

## Optionel - Ajout des clés publiques autorisées

Ajoutez la clef publique de l'agent Jenkins qui contact minikube dans ce fichier ~/.ssh/authorized_keys

## Build local avec maven

Produisez votre jar pour faire l'image Docker.

    mvn clean install

## Build image docker (172.16.189.130 se trouve à être notre dépôt Nexus)

    docker build -t 172.16.189.130:8082/edu.mv/cls515-labmaven-eq18:0.0.7 .


## Démarrer Nexus sur l'autre VM

    sudo systemctl start docker
    sudo docker-compose up -d


## Login sur Nexus

-> Mettre fichier nexus.txt dans votre projet avec le mot de passe du nexus à l'intérieur. Sinon, dans Jenkins, utilisez un credential et assigner cette valeur à votre environnement (au début du script Jenkinsfile).

    cat nexus.txt | sudo docker login 172.16.189.130:8082 --username deploy-user --password-stdin

Vous devriez voir le message: Login Succeeded.

    # optionel si pas déjà fait: sudo docker tag edu.mv/cls515-labmaven-eq18:0.0.7 172.16.189.130:8082/edu.mv/cls515-labmaven-eq18:0.0.7

## Push image sur Nexus

    sudo docker push 172.16.189.130:8082/edu.mv/cls515-labmaven-eq18:0.0.7
        Vous devriez voir le téléchargement. 
        Valider ensuite le tout dans votre Nexus.

### Ajout d'exception pour Nexus non https

Ajout/modification fichier pour repository insécure (non-https). 

    sudo vi /etc/docker/daemon.json

Contenu:

    {
        "insecure-registries" : [ "10.10.0.30:8082", "10.10.0.30:8081" ]
    }

Modification du fichier pour minikube config (ajout d'une adresse cidr de votre Nexus).

sudo vi ~/.minikube/machines/minikube/config.json 

      "HostOptions" 
            "EngineOptions": {
                "InsecureRegistry": [ 
                    "172.16.189.130/32"  
                    ]}

Une fois que vous avez changer les 2 fichiers pour y mettre l'adresse de la VM Nexus. Repartez docker:

    sudo service docker restart


## Déploiement sur Kubernetes
Ajouter les services et déploiments. Pour tout appliquer dans votre dossier courant (fichier yaml).

    minikube kubectl -- apply -f . --namespace=eq18

## Valider les pods créés

    minikube kubectl -- get pods -A

Vous devriez votre le nom de votre pod et service avec la mention *created*.
   ![image](img/kubecreated.png)

## Valider les logs

    minikube kubectl -- logs cls515-labmaven-eq18-54cfb94475-6ghlr --namespace=eq18

![image](img/app_started.png)

Autrement, si vous avez une erreur dans votre image *errimagepull* ou *imagepullbackoff*
    https://sysdig.com/blog/kubernetes-errimagepull-imagepullbackoff/    

### Voici les commandes possible pour vérifier votre erreur

Voir le statut de vos pods seulement

1. Valider la liste des pods de votre namespace: 

    minikube kubectl -- get pods -n eq18

2. Valider les infos du pods.

    minikube kubectl -- describe pod <nom-du-pod> -n eq18

3. Voir les logs à l'intérieur de votre pod (applicative).

    minikube kubectl -- logs <nom-du-pod> -n eq18

4. Voir le résultat du déploiement pas à pas en cas d'erreur.

    minikube kubectl -- get events -n eq18 --sort-by='.metadata.creationTimestamp'


# Effacer des pods dans Kubernetes

    minikube kubectl -- -n eq18 deletepod cls515-labmaven-eq18-etc

# Effacer contenu namespace

    minikube kubectl -- delete ns eq18




# Commande pour MiniKube

    minikube ip

    minikube logs

    minikube status

    minikube start --insecure-registry "172.16.189.130/32" --driver=docker
        minikube start --insecure-registry "172.16.189.130/32" --addons=ingress --driver=docker

Voir  vi ~/.minikube/machines/minikube/config.json 

      "HostOptions" 
            "EngineOptions": {
                "InsecureRegistry": [ 
                    "X.X.X.X",
                    "172.16.189.130/32"  
                    ]}

Cela doit contenir votre repository avec cidr.


# Optional - Ajouter les variables d'environnements

Dans le fichier .bashrc. Ajoutez la ligne suivante:

    export NEXUS_1=10.10.0.30:8082
    export ENV_KUBE=dev

Remplacez au besoin cette adresse par votre adresse du votre dépôt Nexus (docker) avec le port choisi pour ce dépôt.

ENV_KUBE est utilisé pour le type d'environnement. Que ce soit *dev* ou *vm*. 

# Optionel - ConfigMap

Le ConfigMap est un emplacement pour sauvegarder la configuration qui sera utilisé dans le conteneur au moment de l'exécution de celui-ci (runtime).

Il sera composé d'une liste de clef et valeur (key:value). Il est limité à 1 Mo en espace.

Vous pouvez mettre dans ce ConfigMap 

    1. Variable d'environnement.
    2. Argument au démarrage pour le container.
    3. Fichier dans un volume.
   
*Ne pas mettre de données sensibles tel que des mots de passe et des clés secretes dans les configMap*.

Il est utilise de créer un ConfigMap par environnement (dev, test et prod). Par exemple, dans mes fichiers yaml actuel. L'adresse IP est *hardcodé*. Il faudrait la mettre dans les variables d'environnement du configMap pour que ce soit facile à porter d'un environnement à l'autre.

Créer à partir de la ligne de commande et à partir d'un fichier.

    minikube kubectl -- create cm testmap --from-file cmfile.txt

Inspecter que les configurations de ConfigMap fonctionnent.

    54d5dddcdf-7minikube kubectl -- get cm

    minikube kubectl -- describe cm testmap
