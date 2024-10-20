# Nexus

Nexus est une plate-forme de gestion de référentiel pour l'hébergement d'artefacts. Ces artefacts sont, par exemple, des composants générés lors de la construction du projet et déposés sur Nexus à l'aide des outils Maven. Cet outil s'appuie fortement sur Maven.

## Pourquoi utiliser Nexus?

 Au lieu de disperser vos artefacts sur différents systèmes, Nexus les regroupe en un seul endroit, facilitant ainsi la gestion et la localisation.

 ## Version utilisée

 Il est possible de récupérer l'image de vos artefacts pour une version précise. C'est donc possible de faire un retour en arrière ou de déployer une version avec les fonctionnalités que vous désirez.

## Versionnage

1.2.3

Chacun de ces nombres est associé à un type de changement par rapport à la version précédente. Dans l'ordre :

Le **premier** nombre représente une modification majeure.

Le **deuxième** nombre représente une modification mineure.

Le **troisième** nombre représente une correction ou un patch.


### Premier

On augmente le chiffre de la version majeure de 1.x.x à 2.0.0 si les modifications apportées créent des incompatibilités avec la version précédente, que ce soit à cause de nouvelles fonctionnalités ou pas. Dans ce cas également, lorsqu'on augmente la version majeure, la version mineure et la correction redémarre à 0. 

### Deuxième

On augmente le deuxième chiffre si les modifications apportées respectent la rétrocompatibilité MAIS qu'une ou plusieurs fonctionnalités ont été ajoutées. Veuillez noter que lorsqu'on augmente la version mineure, le chiffre de correction redémarre à 0.

Par exemple :

- Pouvoir ajouter le champ "middle name" dans un carnet d'adresse, tout en gardant "first name" et "last name" intacts.

- Pouvoir imprimer un document en modalité horizontale, tout en gardant la version verticale intacte et comme choix prédéfini.

### Troisième

Si les modifications apportés respectent la rétrocompatibilité ET s'il n'y a aucune fonctionnalité ajoutée par rapport à la version précédente. Les changements de type correction sont les plus fréquents et peuvent concerner des modifications subtiles telles que :

- Des petits bugs
- Des problèmes de sécurité
- Amélioration du code
- Réduction du temps d'exécution
- Etc.

 ## Sécurité et contrôle d'accès

 En utilisant un rôle et un utilisateur pour se connecter au dépôt, seulement les personnes responsables pourront charger une nouvelle version des artifacts. De plus, il est possible d'avoir la même mécanique pour restreindre les versions disponibles en lecture également.

 ## Intégration avec Jenkins, Azure, DevOps

 Il est relativement simple d'intégrer les plates-formes d'hébergement d'artefacts avec un pipeline (CI/CD). 

 ![image](img/nexus-deploy.png)

# Comment intégrer Nexus dans un pipeline?

1. Build : Lors d'un build, vos outils de compilation (Maven, Gradle, etc.) téléchargent les dépendances nécessaires depuis Nexus.

2. Publication : Une fois le build terminé, les artefacts générés comme par exemple, un ,jar sont publiés dans Nexus.

3. Déploiement : Les environnements de test ou de production récupèrent les artefacts de Nexus pour effectuer le déploiement. Voir le chapitre 8 sur Kubernetes.


Voici la documentation pour gérer un dépôt et des rôles pour des utilisateurs:

https://github.com/domleg45/420-515/wiki/A---Configuration-Nexus

https://github.com/domleg45/420-515/wiki/B---Creer-Repos-Docker-Nexus

# Référence

https://www.linuxteacher.com/getting-started-with-sonatype-nexus-repositories/
https://edutechwiki.unige.ch/fr/Versionnage_s%C3%A9mantique