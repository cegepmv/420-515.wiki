# Référence pour les VM utilisées pour nos labs

# Démarrage de Docker (VM agent & JNK01)

    sudo systemctl start docker

# Démarrage de Nexus et de Jenkins (VM JNK01)

    sudo docker-compose up -d

# Démarrage de minikube (VM agent)

    minikube start --driver=docker

# Adresse et port 

Valider l'adresse avec la commande ip

    ip a | less

Prennez en note votre adresse, comme par exemple 172.16.189.130

## Jenkins (VM JNK01)

Jenkins sera sur le port 8080 (non sécurisé, donc http)

    http://172.16.189.130:8080

## Nexus (VM JNK01)

Nexus est accessible sur le port 8081 (non sécurisé)

    http://172.16.189.130:8081

## Accès via le login (VM JNK01)

    Pour les 2 serveurs *Jenkins* et *Nexus*, on utilise le nom d'utilisateur *admin* avec le même mot de passe que votre utilisateur root pour simplifier l'accès à nos serveurs locaux (sur votre VM).


# Mise à l'arrêt (VM agent) 

## Pour la VM JNK01: 

sudo docker-compose down

minikube stop

## Pour la VM agent: 

sudo service docker restart

sudo systemctl stop docker

sudo shutdown -h now
