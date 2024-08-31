# Apache Maven

La majorité des utilisateurs vont mentionner que Maven est un logiciel pour faire des builds à partir du code source. D'autres vont plutôt mentionner que c'est un utilitaire de gestion de projet. 

En fait, Maven peut fournir plusieurs fonctionnalités en plus de compiler et de gérer les builds d'un projet. Il peut générer des pages web, générer des rapports, faciliter la communication entre les membres d'une équipe, etc.

Il permet également de gérer plusieurs buts (goals) distincts et gérer le cycle de vie d'une application.

# Configuration

Le fichier de base de configuration de Maven est le pom.xml.

Le standard de Maven assume que les sources seront dans ${baseDir}/src/main/java. Les ressources seront dans ${baseDir}/src/main/resources. Enfin, les tests seront dans ${baseDir}/src/test.

Le résultat du build sera dans le répertoire ${baseDir}/target. Par défaut, le fichier produit sera un .jar.

Notez que les configurations mentionnées ci-haut peuvent être modifiées. 

# Interface commune

Avant l'arrivée de Maven et des outils similaires pour la gestion de build, chaque projet avait sa propre façon de bâtir un projet. Une personne dans chaque projet devait passer un certain temps à assembler les sources et les dépendances selon leur besoin.

Aujourd'hui pas mal tous les projets de la communauté open-source produit les librairies sur un dépôt publique et le rend disponible sur Internet. Il est possible d'importer les dépendances des autres projet en spécifiant le nom d'artifact, le groupe et la version. 

# Plugin

La base de Maven est plutôt simple. La base du concept de Maven est de délégué la responsabilité aux autres composantes de type plugin pour gérer les tâches plus complexes ou des tâches plus ciblées. On peut se service des buts (goals) pour mieux organiser le cycle de livraison du projet. 

Par exemple, pour la gestion des tests unitaires, le plugin Maven Surefire va s'occuper d'exécuter les tests JUnit. Selon la version du plugin, il pourra exécuter les tests JUnit 4 ou 5. 

Il existe un plugin aussi pour la compilation, le déploiement, la création des containers (Docker), la couverture des tests unitaires dans votre code, etc.

La communauté est très active à fournir des plugins à jour. De plus,

Voici la liste des plugins qui sont supportés par Apache:
https://maven.apache.org/plugins/

Voici une liste provenant de MojoHaus: 
https://www.mojohaus.org/plugins.html

# Concept d'une projet

Maven maintient le modèle d'un projet. Vous ne faites pas juste compiles votre code source en bytecode. Vous créez une description pour votre projet. Vous lui donnez des attributs, de l'information sur ces contributeurs, etc. Voici une liste d'éléments importants au niveau des fonctionnalités:

1. Gestion des dépendances

Un projet est définit par des coordonnées qui est identifié par son groupe, son artefact et sa version. Ces 3 informations peuvent être utilisées aussi pour les autres projets qui sont dépendants.

2. Dépôts distants (Remote repositories)

Vous pouvez relier un ou plusieurs dépôts distants pour y récupérer une ou plusieurs dépendances.

3. Réutilisation universelle de la logique de build

Les plugins sont codés pour être intégrés dans le pom.xml. 

4. Outil portable et réutilisable

Les outils tel que Eclipse, NetBeans ou IntelliJ ont maintenant une façon commune d'importer un projet. Maven a réussi à donner un standard pour décrire les projets. 

5. Recherche et filtre sur les artefacts

Les outils tel que Nexus permettent de faire des recherches et de filtrer les artefacts. Toute l'information du projet se trouve dans le pom.xml.

# Recherche des librairies

Pour faire une recherche dans les librairies qui se sont déposées dans votre dépôt local. On doit utiliser les commandes suivantes:

    mvn dependency:tree


![image](img/mvndependencytree.png)

# Où sont les librairies sur le dépôt local?

Selon vos configurations, cet emplacement peut être modifié dans le fichier settings.xml. Par défaut, les librairies qui sont téléchargées seront dans ce chemin: *~/.m2/repository*.

# Comment configurer les dépôts central

Dans le répertoire .m2 de votre répertoire utilisateur. Vous devriez avoir un fichier qui se nomme settings.xml. Sinon, vous pouvez le créer pour configurer vous-même les différents dépôts externes nécessaires à votre projet.

![image](img/maven-repositories.png)

Source: https://maven.apache.org/repositories/index.html

# Comparatif

Il existe plusieurs outils similaires à Maven. En voici quelques uns:

Gradle: https://gradle.org/

Ant: https://ant.apache.org/




