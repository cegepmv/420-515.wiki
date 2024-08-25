# Jenkins

Jenkins est une serveur d'automatisation créé en Java et qui est open-source. Cette application a une communauté active et supporte un bon nombre de plugins. Elle est considérée comme un des outils les plus populaire d'implémentation de plateforme de d'intégration et de déploiement en continu (CI/CD).

# Pourquoi Jenkins

Il existe de plus en plus d'outils efficaces sur le marché, tel que GitHub Action, Gitlab CI, AWS CodePipeline et j'en passe. Par contre, Jenkins revient souvent dans les choix des entreprises par le fait qu'il est peu dispendieux et qu'il est indépendant des solutions infonuagiques.

# Caractéristiques

1. Jenkins n'est pas relié à un langage en particulier. Plusieurs plugins existent pour chaque langage populaire. De plus, vous pouvez faire les commandes à partir de script shell.

2. Jenkins fournit plusieurs plugins via sa communauté. De plus, vous pouvez créer votre propre plugin.

3. Jenkins est portable. Il est écrit en Java et peut être installé sur n'importe quelle système d'exploitation. Il peut venir sous plusieurs formes: Fichier War, Docker, Helm Charts, Kubenetes operators, Windows binaires, MacOS binaires et Linux binaires.

4. Supporte plusieurs types de gestionnaires de source (SCM). Il suffit d'installer le plugin relié à votre gestionnaire de source.

5. Charge distribuée. Jenkins peut distribué sa charge avec son mode master/agent. Il peut être installé sur plusieurs machines avec des configurations différentes selon le besoin.

6. Configuration simple. Il est possible de faire un pipeline sans base de données. Inutile d'avoir d'autre logiciel. Il suffit de configurer les fichiers de configurations XML et les scripts Groovy. De plus, l'interface graphique facilite sa configuration et son utilisation.

7. Orienté code. Les pipelines Jenkins sont définies avec du code. On peut configurer un pipeline avec du YAML/XML ou des fichiers scripts Groovy. On peut sauvegarder ces configurations dans les sources directement.

