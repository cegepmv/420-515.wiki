# Kubernetes

Kubernetes a été développé par un groupe de Google en réponse à l'apparition d'AWS et de docker. Il est la version open-source d'un mix des ancienes versions Borg et Omega de Google.

# C'est quoi?

Kubernetes est un orchestrateur et un gestionnaire de conteneurs et de micro-services. Il agit comme plate-forme complète pour déployer des micro-services. 

Avec Kubernetes, il est possible de maintenir, faire la mise à l'échelle et redéployer sans interuption de service.

La plupart de ces fonctionnalités n'ont pas besoin d'être configurer explicitement, car Kubernetes le gère avec son comportement et sa configuration par défaut. 

On le surnomme aussi le système d'exploitation du cloud. Les ressources du cloud nous sont présentés comme non spécifique à un fournisseur en particulier. 

Il n'est pas nécessaire de savoir si votre micro-service se trouve sur AWS, Azure, GCP ou autre.

## Gestion de conteneur

Kubernetes créer des conteneur à partir d'image de base et créer un paquet pour son exécution. Tel que vu dans le chapitre sur Docker. Kubernetes utilise les images fournit 
par un dépôt Docker tel que Nexus ou DockerHub.

## Raison de son importance

1.  Il rend les structures abstraites (comme AWS).
2.  Il simplifie le déplacement des applications entre différents systèmes info-nuagiques (différents clouds).

# Les types de conteneur

 ![image](img/kubernetes-cluster-architecture.svg)

## Les noeuds maîtres (Master Nodes, Control Plane)

Le Contrôleur est une collection de service qui implémente le cerveau de Kubernetes.
Il expose le API, les tâches cédulées, les systèmes d'auto-guérison (self-healing), la gestion de la charge (scaling operations) et beaucoup plus.

Il faut normallement plusieurs instances de contrôleurs pour assurer la disponibilité et la fiabilité la plus élévé possible. En production, il est recommandé d'avoir de 3 à 5 controleurs de disponible.

Ce type de node peut être installé sur un système d'exploitation Linux seulement.


## Les noeuds de travail (Worker nodes)

Les "Worker nodes" servent à exécuter les applications conteneurisées (pods) des usagers. 

Ce type de node peut être installé sur in système d'exploitation Linux ou Windows.


## Le serveur API (API Server ou Kube-apiserver)

C'est le point d'entrée pour toutes les interactions avec Kubernetes. L'accès aux fonctionnalités des services de Kubernetes est disponible via cet API.
Ce API RESTful à partir de HTTPS s'occupe de l'authentification et de l'autorisation. Voici un exemple concret de son utilisation dans le cas d'un déploiement.

### Exemple déploiement

1. Décrire les requis dans un ou plusieurs fichiers de configuration YAML
2. Faire un post des fichiers de configurations au API.
3. La requête est authentifiée et autorisée.
4. Les requêtes sont sauvegardées dans le "cluster store".
5. Les mises à jour nécessaires sont cédulées au cluster.

## Cluster store (etcd)

Le cluster store sauvegarde tous les états désirés de toutes les applications et des composantes des clusters. Ce service utilise le type de base de données distribuées etcd.

Il existe pour rester le plus fiable possible, plusieurs répliques de etcd. 

## Controller Manager

Ce composant est chargé de gérer différents types de contrôleurs qui surveillent l’état des ressources dans le cluster et apportent des modifications si nécessaire. Par exemple, le Replication Controller s'assure qu’un nombre donné de copies (réplicas) d’un pod sont toujours en cours d’exécution.


## Le céduleur (Scheduler)

Le céduleur observe le serveur API pour de nouvelles tâches et assigne des pods à des worker nodes en santé (en bon état).

En gros, il faut 3 tâches:

1. Observe le serveur API.
2. Identifie les nodes en santé.
3. Assigne les tâches à ces nodes en santé.

# Les services de base de Kubernetes

## Pods

L'unité d'exécution de base dans Kubernetes. Un Pod est un groupe de conteneurs qui partagent le même réseau et le même espace de stockage. 
Les conteneurs d’un même pod sont étroitement couplés et sont généralement exécutés sur le même nœud. Ils communiquent entre eux via des localhost et partagent le même stockage.
Ils peuvent être recréés ou déplacés si l'application est mise à jour.

## Nodes

Les machines physiques ou virtuelles qui exécutent les Pods.

## Labels et Selectors

Des mécanismes pour identifier et sélectionner des Pods, des Services et d'autres objets Kubernetes.

## Controllers

Des processus en arrière-plan qui assurent que l'état souhaité du cluster est maintenu. Les principaux contrôleurs sont:

Deployment: Permet de déployer et gérer des réplicas de Pods.

ReplicaSet: Gère un ensemble de Pods avec les mêmes étiquettes de sélection.

StatefulSet: Gère des applications à état comme les bases de données.

DaemonSet: Assure qu'un Pod s'exécute sur chaque nœud (ou un sous-ensemble).

## Services

Expose un ensemble de Pods et fournit un moyen stable pour que les clients puissent y accéder.

Voici un exemple de service pour exposer votre API par exemple à un port en particulier.

    apiVersion: v1
    kind: Service
    metadata:
      name: maintenance
      namespace: demomaintenance
    spec:
      type: NodePort
      selector:
        app: maintenance
    ports:
        - protocol: TCP
          port: 8080
          targetPort: 8080
          nodePort: 30001

## Namespace

Un mécanisme pour diviser un cluster en plusieurs espaces de noms virtuels.

Vous pouvez créer votre namespace au préalable:

    minikube kubectl -- create namespace equipe123

# Les services de avancés de Kubernetes

## Ingress

Un objet qui expose les services HTTP d'un cluster à l'extérieur. Il permet de gérer le trafic HTTP et HTTPS en utilisant des règles de routage.

Voici un exemple de service ingress:

    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: maintenance-all
      namespace: demomaintenance
      annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
    spec:
      ingressClassName: nginx
      rules:
      - host: devminikube3.lan
        http:
        paths:
            - path: /
            pathType: Prefix
            backend:
                service:
                name: maintenance
                port:
                    number: 8080

## Volumes

Permettent de persister des données au-delà de la durée de vie d'un Pod.

## ConfigMaps et Secrets

Utilisés pour stocker des configurations et des informations sensibles de manière sécurisée. Les valeurs des *ConfigMaps* et des *Secrets* sont sauvegardées sur un **volume**. Ces valeurs sont en lecture seulement.

## Job 

Exécute une tâche une fois et se termine. Selon les configurations de nombre de tentative d'exécution. La Job va tenter de démarrer les pods jusqu'à la limite spécifiée de tentative de démarrage. On peut utiliser un Job pour démarrer plusieurs pods en parrallèle.

## CronJob

Exécute un Job de manière périodique. Le fonctionnement est très similaire à une Job. Par contre, on y ajouter une cédule.

## NetworkPolicy

Ce service permet de définir comment le pod communique avec le cluster et les différentes composantes réseaux. 

# La commande Kubectl 

Kubectl est un outil en ligne de commande pour contrôler des clusters Kubernetes. kubectl recherche un fichier appelé config dans le répertoire $HOME/.kube.

## Syntaxe

    kubectl [commande] [TYPE] [NOM] [flags]

commande: Indique l'opération que vous désirez exécuter sur une ou plusieurs ressources, par exemple create, get, describe, delete.

TYPE: Indique le type de ressource. Les types de ressources sont insensibles à la casse et vous pouvez utiliser les formes singulier, pluriel ou abrégé. Par exemple, les commandes suivantes produisent le même résultat :

```shell
$ kubectl get pod pod1
$ kubectl get pods pod1
$ kubectl get po pod1
```

NOM: Indique le nom de la ressource. Les noms sont sensibles à la casse. Si le nom est omis, des détails pour toutes les ressources sont affichés, par exemple $ kubectl get pods.

flags: Indique des flags optionnels. Par exemple, vous pouvez utiliser les flags -s ou --server pour indiquer l'adresse et le port de l'API server Kubernetes.

## Opérations

### **apply**	

Applique un changement de configuration à une ressource depuis un fichier ou stdin.

    kubectl apply -f FICHIER [flags]	

Ajout de paramètres (NAMESPACE, IMAGE_REPO et IMAGE_VERSION):

    kubectl apply -f FICHIER \
    --namespace=${params.NAMESPACE} \
    --set image.repo=${params.IMAGE_REPO} \
    --set image.version=${params.IMAGE_VERSION}
    
### cluster-info	

Affiche les informations des endpoints du master et des services du cluster.

    kubectl cluster-info [flags]	
    

### **config**	

Modifie les fichiers kubeconfig. Voir les sous-commandes individuelles pour plus de détails.
    
    kubectl config SOUS-COMMANDE [flags]	
    

### **delete**

Supprime des ressources soit depuis un fichier ou stdin, ou en indiquant des sélecteurs de label, des noms, des sélecteurs de ressources ou des ressources.

    kubectl delete (-f FICHIER | TYPE [NOM | /NOM | -l label | --all]) [flags]	
    
    

### **describe**	

Affiche l'état détaillé d'une ou plusieurs ressources.
    
    kubectl describe (-f FICHIER | TYPE [PREFIXE_NOM | /NOM | -l label]) [flags]	

### **expose**	

Expose un replication controller, service ou pod comme un nouveau service Kubernetes.

    kubectl expose (-f FICHIER | TYPE NOM | TYPE/NOM) [--port=port] [--protocol=TCP|UDP] [--target-port=nombre-ou-nom] [--name=nom] [--external-ip=ip-externe-ou-service] [--type=type] [flags]	

### **logs**

Affiche les logs d'un conteneur dans un pod.

	kubectl logs POD [-c CONTENEUR] [--follow] [flags]	


### **top**	

Affiche l'utilisation des ressources (CPU/Mémoire/Stockage).

    kubectl top [flags] [options]




# Référence

https://kubernetes.io/

https://kubernetes.io/fr/docs/reference/kubectl/overview/

Nigel Poulton (2024), The Kubernetes Book, nigelpoulton

