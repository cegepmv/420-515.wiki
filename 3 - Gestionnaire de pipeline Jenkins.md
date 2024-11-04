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

# Création d'un pipeline

Il existe plusieurs façons de créer un pipeline. On peut fournir un fichier *jenkinsfile* qui contient le code pour exécuter le pipeline. Il est possible de coder directement dans l'interface web de Jenkins.

Dans notre cas, nous allons nous concentrer sur le fichier fournit à partir du code source. En fournissant le fichier via notre dépôt github, Jenkins va automatiquement détecter les étapes du pipeline.

## Étapes / Stages

Dans un pipeline Jenkins, il faut séparer les étapes par *stage*. Chaque *stage* réprésente une étape. Que ce soit compiler, tester, déployer ou déposer du code sur un dépôt. C'est le développeur de l'application qui décide des stages.

## Plugins

Vous devez installer tous les plugins spécifiques au technologies utilisées. Si vous décidez d'utiliser par exemple Maven et Java. Vous devez accéder aux paramètres de configuration de Jenkins et d'y ajouter les plugins pour Java et Maven au minimum. 

## Agent

Jenkins agit comme contrôleur et distribue les tâches à ses *noeuds* ou si vous voulez, ses agents. Si vous spécifier un agent pour exécuter un pipeline, vous devez vous assurez qu'il est bien identié. Dans Jenkins, l'agent est identifié par un *label*. De plus, l'agent doit contenir les logiciels pour exécuter vos commandes. Si par exemple, on utilise Java et Maven, vous devez l'avoir installé sur l'agent Jenskins.

Il est fortement recommandé de ne pas exécuter les pipelines sur le contrôleur. 

## Exemple de pipeline simple dans plusieurs langages

Voici un exemple de pipeline en python:

    /* Requires the Docker Pipeline plugin */
    pipeline {
        agent { docker { image 'python:3.12.6-alpine3.20' } }
        stages {
            stage('build') {
                steps {
                    sh 'python --version'
                }
            }
        }
    }

https://www.jenkins.io/doc/pipeline/tour/hello-world/

# Tests d'acceptances dans les pipelines (Jenkins)

Voici les étapes typiques des tests d'acceptances pour un pipeline Jenkins. 

1. Le développeur pousse le changement sur GitHub.

2. Jenkins détecte le changement et provoque un build and valide le code courrant.

3. Jenkins provoque la phase de commit pour contruire l'image Docker.

4. Jenkins pousse la nouvelle image Docker sur le dépôt docker.

5. Jenkins exécute le container Docker dans un environnement de test (staging).

6. Le containeur Docker récupère la nouvelle image Docker du dépôt (pull).

7. Jenkins exécute les tests d'acceptance dans une application roulant dans l'environnement de test (stating).

![image](img/jenkinsacctest.png)


## Paramètres

Il est possible de définir des paramètres de plusieurs types pour faire certains branchements dans un pipeline Jenkins. On peut y mettre des choix, un boolean, un string, etc.

![image](img/jenkins_params.png)

Par exemple, au début du fichier Jenkinsfile. Vous pouvez les ajouter après le *agent label*:

    parameters {
        choice(name: 'DEPLOY_SERVER', choices: ['10.10.0.43','10.10.0.42','10.10.0.41'], description: 'Serveur?')
        string(name: 'SSH_AGENT_CRED', defaultValue: 'ssh-minikube-3', description: 'Quel ssh agent credentials?')
        booleanParam(name: 'NEW_NAMESPACE', defaultValue: false, description: 'Nouveau namespace?')
        booleanParam(name: 'SKIP_PUSH', defaultValue: true, description: 'Skip Nexus?')
    }

## Credentials

À défaut d'avoir une voute. Vous pouvez ou vous devez utiliser les credentials dans Jenkins pour protéger vos mots de passe et vos clés privés dans le but de les réutiliser sans les révéler.

![image](img/jenkins_credentials.png)

Vous pouvez par la suite, les utiliser dans vos scripts de cette manière:

    NEXUS_PASSWORD = credentials('DEPLOY_USER_PASSWORD')

## Triggers

Pour mettre à jour votre code de façon continue. Vous devez vérifier direction à la source (sur github) pour savoir si du nouveau code est disponible.

    triggers {
        pollSCM 'H/2 * * * *'
    }

Cela va provoquer une validation au 2 minutes sur github. **Attention** pour ne pas abuser sur la fréquence de polling vers github. Vous pourriez être bloqué si vous essayez trop souvent.

## Conditions when

Pour être en mesure de rendre votre script le plus adapté possible. Il est possible de fixer certaine condition en fonction des paramètres ou de certaines variables.

Par exemple, vous pouvez passer à la prochaine étape si vous ne voulez pas exécuter un push sur Nexus.

      stage('Push image to Nexus') {
            when {
                expression {
                    params.SKIP_PUSH == false
                }
            }
            steps {
                echo 'Login & Push to Nexus'
            }
        }