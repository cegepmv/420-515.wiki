# Exposer votre application au monde externe

Maintenant que votre application est déployée dans le namespace demomaintenance. 
Il vaut exposer celle-ci et lui donner un nom. On doit être
capable d'y accéder via une adresse IP du répartisseur de charge (load balander).
L'adresse d'un node dans Kubernetes change constament à chaque fois
que celui-ci est créé.

# Configuration du service

Entrez la commande pour savoir sur quelle adresse le service loadbalancer maintenance a été créé.

    minikube kubectl -- get service maintenance --namespace=demomaintenance

Vous devriez voir l'adresse qui a été créé pour le load balancer. Prennez l'adresse en question et ajoutez l'information de l'actuator.

    curl 192.168.49.2:30169/actuator/health

Résultat:

    {"status":"UP","groups":["liveness","readiness"]} 

Ceci donne l'information que votre API est connecté et fonctionne bien à l'interne. 


# Exposer un service à l'externe

Valider la commande suivante pour trouver si la valeur EXTERNAL-IP est présente.

     minikube kubectl -- get services maintenance --namespace=demomaintenance


![image](img/externalIp.png)

# External IP non fonctionnel?

Démarrer le tunnel de minikube

    minikube tunnel

# Commande pour voir l'adresse externe

    minikube kubectl -- get svc --namespace=demomaintenance

ou

    minikube kubectl -- get ingress --namespace=demomaintenance

Testez cette adresse avec une commande curl sur le serveur

    curl 10.99.87.252:8080/actuator/health

# Ingress


## Installation Ingress pour Minikube

    minikube addons enable ingress

![image](img/addingress.png)

## Valider la création

    minikube kubectl -- get pods -n ingress-nginx

![image](img/validationingress.png)

## Ajout Minikube comme serveur dns

    minikube addons enable ingress-dns

## Changement adresse 

Ouvrez le fichier sudo vi /etc/resolv.conf 

et remplacer l'adresse ip par celle que vous obtenez avec la commande minikube ip.

    sudo vi /etc/resolv.conf 

![image](img/ipchange.png)


## Ajout ingress service

Ajout du yaml dans votre projet:

    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
    name: maintenance-all
    spec:
    ingressClassName: nginx
    rules:
        - host: maintenance.example
        http:
            paths:
            - path: /
                pathType: Prefix
                backend:
                service:
                    name: maintenance
                    port:
                    number: 8080


### Valider que le service fonctionne.

    minikube kubectl -- describe ing maintenance-all --namespace=demomaintenance

![image](img/resultat-ingix.png)

### Récupérer l'adresse

    minikube kubectl -- get ing maintenance-all --namespace=demomaintenance

![image](img/resultat-adresse.png)


# Ajout hosts localement
 Dans /etc/hosts ajouter la ligne suivante:

    192.168.49.2    maintenance.example

Remplacez 192.168.49.2 par votre ip -> minikube ip

# Valider votre nouveau hostname

    curl maintenance.example/actuator/health

![image](img/validernouveauhost.png)


# Extra - Effacer service

Par exemple, si vous voulez effacer le service *maintenanceextra*.

    minikube kubectl -- delete service maintenanceextra --namespace=demomaintenance


# Reference:

https://minikube.sigs.k8s.io/docs/handbook/accessing/

https://minikube.sigs.k8s.io/docs/handbook/addons/ingress-dns/#Linux