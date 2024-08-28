# Référence pour les VM utilisées pour nos labs

# Démarrage de Docker

    sudo systemctl start docker

# Démarrage de Nexus et de Jenkins

    sudo docker-compose up -d

# Démarrage de minikube

    minikube start --driver=docker


# Adresse et port 

Valider l'adresse avec la commande ip

    ip a | less

Prennez en note votre adresse, comme par exemple 172.16.189.130

## Jenkins

Jenkins sera sur le port 8080 (non sécurisé, donc http)

    http://172.16.189.130:8080

## Nexus

Nexus est accessible sur le port 8081 (non sécurisé)

    http://172.16.189.130:8081

## Accès via le login

    Pour les 2 serveurs *Jenkins* et *Nexus*, on utilise le nom d'utilisateur *admin* avec le même mot de passe que votre utilisateur root pour simplifier l'accès à nos serveurs locaux (sur votre VM).


# Mise à l'arrêt

Pour la VM principal: 

sudo docker-compose down

minikube stop

Pour l'agent: sudo service docker restart

sudo systemctl stop docker

sudo shutdown -h now
