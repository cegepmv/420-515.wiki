
# Docker

Docker est un projet *open-source* ou logiciel libre pour aider le déploiement d'application en utilisant un logiciel conteneur. L'Approche est d'exécuter une application avec un environnement complet (fichiers, librairies, outils, etc.). Docker est similaire à la virtualisation. Il permet à un application d'être construite pour être exécuter n'importe où.

## Docker en image

![image](img/concept_docker.png)

## Comparaison avec une machine virtuelle

![image](img/concept_vm.png)

## Pourquoi Docker?

### Environnement

L'installation des logiciels sont déjà faites dans la plupart des cas. Cela évite de prendre des décisions sur le système d'exploitation, les ressources, librairies, services, permission et autres.

Comme par exemple, c'est facile de trouver une image Docker qui a un serveur MySql déjà fonctionel. On sauve alors beaucoup de temps pour en installer un, configurer celui-ci et de tester s'il fonctionne correctement, etc.

### Isolation

On garde l'environnement de notre conteneur isolé et petite. Une application peut changer le comportement d'une autre. On lui réserve un port, son espace, sa mémoire, etc. Chaque morceau de notre application peut avoir son conteneur Docker.

### Applications organisées

On se trouve à mieux organiser notre structure de projet en ayant des conteneurs Docker séparés pour chaque application. On peut faire des recherches, le lister et le superviser plus facilement. On met à jour une application à la fois plutôt qu'un serveur au complet.

### Portabilité

On écrit notre code à un endroit et il peut être exécuter n'importe où. Il suffit d'avoir un *Docker Engine* d'installé. 

## Image Docker

Une image Docker représente tous les fichiers pour permettre d'exécuter une application. Elle n'a aucun état. On peut lui donner un nom, une version et la déposer sur un dépôt tel que Nexus, Docker Hub, etc.

## Conteneur Docker

Le conteneur est une instance d'une image. On peut créer autant de conteneur que l'on veut à partir d'une image Docker. Le conteneur à un état et peut être manipulé en temps réel.


![image](img/docker_2.png)

## Docker Applications

Il existe énormément de projet offert sous forme Docker. Docker Hub est remplit d'exemple de technologies prêtes à être déployées.


### Images officielles

https://hub.docker.com/search?image_filter=official

## Dockerfile

Il est possible de créer sa propre image à partir d'un fichier au lieu des lignes de commandes. Avec ce fichier qui sera basé sur une image de base, vous pourrez créer (écrire et builder). Ensuite, vous pourrez déposer votre propre image sur le dépôt de votre choix.

Voici de la documentation utile pour ce sujet:

https://www.axopen.com/blog/2021/03/docker-presentation-concepts-cles/#:~:text=Un%20Dockerfile%20est%20un%20fichier,cours%20du%20processus%20de%20build.&text=On%20y%20retrouve%20cette%20id%C3%A9e,commande%20au%20lancement%20du%20conteneur.

# Pull image

   docker image pull mysql:latest

# Lister les images

   docker images

# Démarrer un conteneur

   docker run  -i -t -e MYSQL_ROOT_PASSWORD=1234 mysql:latest

## Options run

-e variables d'environnements.

-i garderSTDIN ouvert si non attaché.

-p publier le port sur le container du host.

# Référence

Rafal Leszko (2022), Continuous Delivery with Docker and Jenkins, Third Edition, Packt
