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

Référence: https://medium.com/codemonday/setup-nexus-oss-on-docker-as-docker-registry-for-learning-748c23f0b951


# Mise à jour du fichier settings.xml

Ajouter votre nouveau id pour le serveur *dev-docker*

# Mise à jour du fichier pom.xml

Ajouter le nouveau *repository* et *snapshotRepository* pour votre *dev-docker*.

