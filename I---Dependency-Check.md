# Dependency-Check - Vérification des dépendances

Dependency-Check est un outil **SCA** qui permet d'automatiser l'analyse des dépendances de votre code source. Il est possible
d'analyser chaque librairie et d'avoir les vulnérabilités de sécurité connues. L'outil OWASDP Dependency-Check s'intègre
comme plugin en y occupant un stage avant le déploiement de votre code.

## SCA 

Software Composition Analysis. C'est un outil pour scanner la composition de votre projet.

## Objectifs

1. Identifier les vulnérabilités connues dans les bibliothèques et dépendances d'un projet.
2. Générer des rapports détaillés directement depuis Jenkins.
3. Intégrer les résultats dans le pipeline CI/CD pour renforcer la sécurité des applications.

# Création et configuration

1. Connectez-vous sur https://nvd.nist.gov/ pour obtenir une clef (fournit dans nos labs).
2. Installer ensuite le plugin **OWASDP Dependency-Check Plugin** dans l'onglet **Available**.
3. Allez ensuite dans tools et choisissez Dependency Check.

Voici ce petit tutoriel et choisissez la version 10.X ou 11.X au lieu de 8.X.

https://sudheer-baraker.medium.com/integrate-owasp-dependency-check-in-jenkins-pipeline-748d8aefc2b7

Au fond, pour le laboratoire, il vous faut seulement utiliser le bout de code suivant pour l'ingrérer dans votre
pipeline.

Dans Jenkinsfile, ajoutez dans **environment**:

        NVD_API_KEY = credentials('NVD-API-KEY')

Ensuite, ajoutez le stage suivant avec les paramètres de votre choix:

        stage('OWASP Dependency-Check Vulnerabilities') {
              steps {
                dependencyCheck additionalArguments: '''
                            --nvdApiKey ${NVD_API_KEY}
                            --nvdApiDelay 16000
                            --scan .
                            --format HTML''', odcInstallation: 'DP-Check'
              }
        }

# Validation de l'installation

À la première exécution, il peut prendre 2 heures pour charger la liste des vulnérabilités. Par contre, par la suite, cela prendre beaucoup moins de temps.

![image](img/exempleOWASP.png)


![image](img/exempleOWASP_2.png)
