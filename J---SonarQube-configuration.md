# SonarQube

SonarQube est un outil d'assurance qualité de code qui collecte et analyse le code source et fournit des rapports sur la qualité du code de votre projet . Il combine des outils d'analyse statique et dynamique et permet de mesurer la qualité en continu au fil du temps.

# Configuration

Dans cette section, je vous renseigne comment configurer votre client SonarQube avec un serveur déjà installé.

## Connexion au serveur pour la création d'un projet

Connectez-vous au serveur (http://10.10.0.28:9001/)

![image](img/sonarQubeCreerProjet.png)

Donnez-lui un nom pour l'affichage (display), un project key (à réutiliser plus tard) et le nom de la branche par défaut (main, dev, etc.)

![image](img/sonarQubeCreerProjet2.png)

## Ajustez votre projet Maven

Vous devez ajouter un plugin dans votre pom.xml: **sonar-maven-plugin**.

Référez-vous à ce site web que j'ai utilisé pour ma démonstration:
https://medium.com/@denis.verkhovsky/sonarqube-with-docker-compose-complete-tutorial-2aaa8d0771d4

N'oubliez pas de mettre à jour vos versions dans vos différents plugins.


## Votre projet avec Jenkinsfile

Ajoutez les valeurs importantes dans l'environnement de votre Jenkinsfile. Vous aurez à mettre le mot de passe dans vos configurations et également le jeton (token) qui est utilisé par le serveur Sonar.

        SONAR_KEY = credentials('Jenkins-A-Sonar-Token')
        SONAR_PASSWORD = credentials('SONAR_PASSWORD')

Ajoutez le stage dans votre Jenkinsfile. Ici, on se réfère aux configurations dans les **Tools** de Jenkins pour le serveur SonarQube et son plugin (Sonar-Scanner).

    stage('Code Analysis') {
            environment {
                scannerHome = tool 'Sonar'
            }
            steps {
                script {
                    withSonarQubeEnv('Sonar') {
                        sh "${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=<project-key> \
                            -Dsonar.projectName=<project-name> \
                            -Dsonar.projectVersion=<project-version> \
                            -Dsonar.sources=<project-path>"
                    }
                }
            }
        }

Pour tous les paramètres, voir cette documentation en ligne:

https://docs.sonarsource.com/sonarqube-server/latest/analyzing-source-code/analysis-parameters/


# Résultat 

Lorsque votre projet aura exécuté votre stage avec succès. Connectez-vous sur SonarQube avec le login et mot de passe fournit en classe. Vous devriez être en mesure de votre le rapport de test de votre projet.

![image](img/codesmell.png)


# Référence

Comment créer le serveur:

https://medium.com/@denis.verkhovsky/sonarqube-with-docker-compose-complete-tutorial-2aaa8d0771d4

Comment se connecter avec Jenkins (plugin + config):

https://www.geeksforgeeks.org/how-to-integrate-sonarqube-with-jenkins/

Paramètres SonarQube:

https://docs.sonarsource.com/sonarqube-server/latest/analyzing-source-code/analysis-parameters/