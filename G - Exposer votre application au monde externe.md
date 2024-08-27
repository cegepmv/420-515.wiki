# Exposer votre application au monde externe

Maintenant que votre application est déployée dans le namespace demomaintenance. 
Il vaut exposer celle-ci et lui donner un nom. On doit être
capable d'y accéder via une adresse IP du répartisseur de charge (load balander).
L'adresse d'un node dans Kubernetes change constament à chaque fois
que celui-ci est créé.

# Configuration du service

Entrez la commande pour savoir sur quelle adresse le service loadbalancer maintenance a été créé.

    minikube kubectl -- get service maintenance --namespace=demomaintenance

# Proxy

Commande pour créer un proxy avec la commande *kubectl*.

    minikube kubectl -- proxy --port=8080 --namespace=demomaintenance


# Valider la version du api

    curl http:/localhost:8080/api

Vous devriez voir l'adresse du serveur dans le champs *serverAddress*.

# Trouver le port et l'adresse du service avec minikube

minikube service maintenance --url --namespace=demomaintenance

ou

minikube kubectl -- describe serivces maintenance --namespace=demomaintenance
