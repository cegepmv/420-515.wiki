# Créer le repository Docker dans Nexus

1.  Dans *server administration and configuration*.
2.  Cliquez sur *Repository - Repositories*.
3.  Créer un repository *dev-docker (Hosted)*.
4.  Donnez-lui un nom. Tel que *docker*. Http port: 8082.
5.  Cliquez sur Create Repository en bas.
6.  Créer un repository *Docker (Group)*.  
7.  Donnez-lui un nom. Tel que *dev-docker-group*. Http port: vide.
8   Ajouter *dev-docker* comme membre du groupe.5.  Cliquez sur Create Repository en bas.
9.  Valider dans la liste des repositories que vous avez les 2 repo: *dev-docker* et *dev-docker-groupe*.

## EN ligne de commande directement sur le serveur

Ajout fichier pour repository insécure (non-https)

sudo vi /etc/docker/daemon.json

    {
    "insecure-registries" : [ "172.16.189.130:8082", "172.16.189.130:8081" ]
    }

Repartir le service docker    
    
    sudo service docker restart
    -> Valider le champ insecure-registry
    sudo docker info

Le champ insecure Registries devrait contenir les 2 nouvelles adresses ip (non sécurisé).


Référence: https://medium.com/codemonday/setup-nexus-oss-on-docker-as-docker-registry-for-learning-748c23f0b951


# Mise à jour du fichier settings.xml

Ajouter votre nouveau id pour le serveur *dev-docker*

# Mise à jour du fichier pom.xml

Ajouter le nouveau *repository* et *snapshotRepository* pour votre *dev-docker*.

