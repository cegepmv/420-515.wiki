# Création du pipeline Jenkins

Pour que Jenkins détecte votre projet comme pipeline. Vous devez créer un fichier à la racine de celui-ci portant le nom *Jenkinsfile*.

Exemple de fichier *Jenkinsfile*

    pipeline {
        agent { 
            label 'JavaAgent'
        }
        stages {
            stage('clean') {
                steps {
                    sh 'mvn clean'
                }
            }
            stage('deploy') {
                steps {
                    sh 'mvn clean deploy -s ./settings.xml'
                }
            }

            stage('docker build') {
                steps {
                    echo 'Building Image ...'
                    sh "docker build . -t 172.16.189.130:8082/edu.mv/maintenance:latest"
                }
            }

            stage('push image')
                steps {
                    sh "docker login -u deploy-user --password todopass 172.16.189.128:8081"
                    sh "docker push dlegare/maintenance"
                }
            }
        }
    }

La mention du label *JavaAgent* est importante, car elle donnera le signal à Jenkins de trouver un agent disponible portant ce même nom. On peut créer des agents pour tous les types désirés. Cela dépend de ce qu'on veut exécuter comme projet (Java, Python, C++, PHP, etc.).

Après avoir configuré ce fichier avec vos *stages*, poussez ce fichier dans la branche sur *github* visée et préparez-vous à créer le pipeline dans Jenskins.

# Ajout d'une Job Jenkins à partir du projet dans github.

1. Dans Jenkins, cliquez sur *Nouveau Item*.
2. Choisissez un nom pour votre pipeline.
3. Choisissez le type *Pipeline Multibranches*. 
4. Cliquez sur *OK*.
5. Dans l'écran suivant, remplissez les champs suivants:
    Display Name : *Maintenance515 dev*
    Branch Sources: GitHub

        Repository HTTPS URL: Votre URL pour faire un git clone. xxxyyyzz.git

        Assurez-vous que votre repository est visible (public).
        Vous n'êtes pas obligés de mettre les crendentials

6. Cliquez ensuite sur Save. Nous n'allons pas ajouter d'autres paramètres pour le moment.

 ![image](img/jenkins_new_job_created.png)

# Consulter l'historique des exécutions de la job de votre projet sur Jenkins

Pour s'assurer que votre projet ne contient pas d'erreur dans le script du pipeline. Il est fortement conseillé de consulté l'historique de sa première exécution.

La plupart du temps, il faut plusieurs essais pour réussir à faire fonctionner l'éxécution de celle-ci. Il est préférable de bien séparer les *stages* de votre script Jenkinfile.

## Identifiant incrémental de build

Chaque fois que Jenkins exécute votre job, un numéro y est associé. Cliquez sur le lien du numéro pour consulter l'historique de son exécution. Vous y observerez également la couleur et un icône pour vous indiquer si ça été exécuté avec succès (vert) ou non (rouge).

Une fois que vous aurez cliqué sur le build (le numéro du build). Vous pouvez consulter l'historique (Console Output), les paramètres du build, rejoué le build (replay), etc.

 ![image](img/jenkins_output_error.png)

 ## Correction de vos erreurs

 Une fois que vous avez fixer une erreur. Il est possible que Jenkins se déclanche automatiquement s'il est relié au notification de github. Sinon, vous pouvez vous-même configurer une cédule ou faire les builds manuellement.

 ## Lancez de nouveau le build

Il est possible de lancer le build de nouveau. Vous verrez alors le nouveau numéro du build. Une fois l'exécution terminée. Vous verrez le statut de celui-ci.

  ![image](img/jenkins_launch_new.png)

## Assurez-vous d'avoir un agent fonctionnel

Voir [Section Agent](D -Configuration-Jenkins-agent-sur-une-VM-secondaire)

# Plugins installés pour notre pipeline

Dans Jenkins -> Administrer Jenkins -> Plugins, assurez-vous d'avoir installer tous ces plugins:

Docker Commons Plugin

Docker Pipeline

Git

Git client plugin

GitHub

GitHub API Plugin

GitHub Branch Source

Coverage Plugin

Jacoco Plugin

Environment Injector Plugin

Pipeline

Pipeline Utility Steps

SSH Agent Plugins

SSH Pipeline Steps


# Approbation des commandes (1ere tentative)

N'oubliez pas d'approuver les commandes dans ce menu:

[Tableau de bord]
[Administrer Jenkins]
[ScriptApproval]



# Création du docker-compose Jenkins local

Référence: https://www.cloudbees.com/blog/how-to-install-and-run-jenkins-with-docker-compose

