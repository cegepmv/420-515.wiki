# Préparation de l'environnement pour déployer sur Kubernetes.

1. Vérifier l'information sur minikube

minikube kubectl cluster-info

Kubernetes control plane is running at https://192.168.49.2:8443
CoreDNS is running at https://192.168.49.2:8443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

2. Création du Dockerfile
   
![image](https://miro.medium.com/v2/resize:fit:720/format:webp/1*bQs7kGuHjLfgXEJPxhzzuw.png)

    FROM eclipse-temurin:21
    ARG JAR_FILE=/target/*.jar
    COPY ${JAR_FILE} app.jar
    ENTRYPOINT ["java","-jar","/app.jar"]


3. Build du docker

    sudo docker build . -t maintenance:0.0.5



# Valider l'Application localement avant de déployer

Démarrer votre application Spring Boot via le run configuration dans Intellij. 
http://localhost:8080/actuator/health

Vous devriez voir dans le fureteur: 

    {"status":"UP"}


Référence: https://medium.com/codemonday/setup-nexus-oss-on-docker-as-docker-registry-for-learning-748c23f0b951

# Créer le repository Docker dans Nexus

1.  Dans *server administration and configuration*.
2.  Cliquez sur *Repository - Repositories*.
   ![image](img/nexus_repo1.png)

3.  Créer un repository *dev-docker (Hosted)*.
4.  Donnez-lui un nom. Tel que *docker*. Http port: 8433.
5.  Créer un repository *Docker (Group)*.  
6.  Donnez-lui un nom. Tel que *docker-group*. Http port: 8434.
7.  Ajouter *dev-docker* comme membre du groupe.

8. Ajout du Nexus au Docker

Ajout fichier pour repository insécure (non-https)

sudo vi /etc/docker/daemon.json

    {
    "insecure-registries" : [ "172.16.189.130:8082", "172.16.189.130:8081" ]
    }

Repartir le service docker    
    
    sudo service docker restart
    -> Valider le champ insecure-registry
    sudo docker info




# Création du fichier YAML pour décrire l'application qui sera déployé.

    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: maintenance
    namespace: demomaintenance
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: maintenance
    template:
        metadata:
        labels:
            app: maintenance
        spec:
        containers:
            - name: maintenance
            image: 172.16.189.130:8082/edu.mv/maintenance:0.0.7
            ports:
                - containerPort: 8082
        imagePullSecrets:
            - name: regcred
        restartPolicy: Always




# Créer un namespace dans Kubernetes

    minikube kubectl -- create namespace demomaintenance

# ConfigMap

Le ConfigMap est un emplacement pour sauvegarder la configuration qui sera utilisé dans le conteneur au moment de l'exécution de celui-ci (runtime)

Il sera composé d'une liste de clef et valeur (key:value). Il est limité à 1 Mo en espace.

Vous pouvez mettre dans ce ConfigMap 

    1. Variable d'environnement.
    2. Argument au démarrage pour le container.
    3. Fichier dans un volume.
   
*Ne pas mettre de données sensibles tel que des mots de passe et des clés secretes dans les configMap*.

Il est utilise de créer un ConfigMap par environnement (dev, test et prod).

Créer à partir de la ligne de commande et à partir d'un fichier.

    minikube kubectl -- create cm testmap --from-file cmfile.txt

Inspecter que les configurations de ConfigMap fonctionnent.

    54d5dddcdf-7minikube kubectl -- get cm

    minikube kubectl -- describe cm testmap



# Configuration des imagePullSecret

    minikube kubectl -- create secret docker-registry regcred --docker-server=172.16.189.130:8082 --docker-username=deploy-user --docker-password=Pass123! --docker-email=de@deploy.com --namespace=demomaintenance

Extraire le résultat dans un yaml (leak de sécurité)

    minikube kubectl -- -n demomaintenance get secret regcred --output=yaml --namespace=demomaintenance


Ligne de commande pour créer les secrets du nexus local.

    minikube kubectl -- -n demomaintenance create secret docker-registry nexuslocal \
  --docker-server=172.16.189.130:8082 \
  --docker-username=deploy-user \
  --docker-password=Pass123! \
  --docker-email=de@deploy.com


# Créer le fichier de configuration pour la connexion docker au nexus 

Encodez en base64 votre username:password

    echo -n 'deploy-user:Pass123!' | base64

Prennez le résultat encodé et créer ce fichier

    $HOME/.docker/config.json
        {
            "auths": {
                "http://172.16.189.130:8082/v2/": {
                    "auth": "YW11cmRhY2E6c3VwZXJzZWNyZXRwYXNzd29yZA==",
                    "email": "amurdaca@redhat.com"
                }
            }
        }


# Préparer le déploiement sur Kubernetes

https://bell-sw.com/blog/how-to-deploy-spring-boot-application-on-kubernetes/

Voir tous les pods déjà sur votre default namespace.

    minikube kuberctl -- get pods -A


Créer un clone sur la VM

    Ajout clef ssh
    git@github.com:domleg45/cls515-maintenance.git

Ajout Maven sur la VM

    sudo apt install maven -y

Build local avec maven

    mvn clean install

Build image docker (si pas déjà fait)

    docker build -t 172.16.189.130:8082/edu.mv/maintenance:0.0.7 .

-> Mettre fichier nexus.txt dans votre projet avec le mot de passe du nexus à l'intérieur.

    cat nexus.txt | sudo docker login 172.16.189.130:8082 --username deploy-user --password-stdin

Vous devriez voir le message: Login Succeeded.

    # optionel si pas déjà fait: sudo docker tag edu.mv/maintenance:0.0.6 172.16.189.130:8082/edu.mv/maintenance:0.0.6
    
    sudo docker push 172.16.189.130:8082/edu.mv/maintenance:0.0.6
        Vous devriez voir le téléchargement. 
        Valider ensuite le tout dans votre Nexus.

Ajouter les services et déploiments. Pour tout appliquer dans votre dossier courant (fichier yaml).

    minikube kubectl -- apply -f . --namespace=demomaintenance

Valider les pods créés

    minikube kubectl -- get pods -A

Valider les logs

    minikube kubectl -- logs nomdupodcomplet

Vous devriez votre le nom de votre deployement et service avec la mention *created*.
   ![image](img/kubecreated.png)

Autrement, si vous avez une erreur dans votre image *errimagepull* ou *imagepullbackoff*
    https://sysdig.com/blog/kubernetes-errimagepull-imagepullbackoff/    

# Effacer des pods dans Kubernetes

    minikube kubectl -- -n demonmaintenance deletepod nomdupod

# Effacer contenu namespace

    minikube kubectl -- delete ns demomaintenance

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
                    "Y.Y.Y.Y"  
                    ]}

Cela doit contenir votre repository avec cidr.