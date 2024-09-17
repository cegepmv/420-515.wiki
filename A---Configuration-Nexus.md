# Ajout d'un rôle pour déployer une nouvelle version dans le repository

*Prérequis*: Démarrer votre container Docker qui contient Nexus (via commande docker-compose).

1.  Dans *server administration and configuration*
2.  Rendez-vous sur *Security -> Roles*
![image](img/Screenshot%20from%202024-07-27%2017-38-48.png)
3. Cliquez à droite sur *Create Role* et donnez-lui un nom tel que *deploy-role*.
    Role ID: deploy-role
    Role Name: deploy-role

4. Cliquez sur *modified applied privileges*
5. Choisissez le privileges *nx-all*
6. Cliquez sur *Confirm* dans la fenêtre modal.
7. Cliquez sur *Save*
8. Vous devriez voir votre nouveau role *deploy-role*.
 ![image](img/nexus_createrole_result.png)

# Ajout d'un utilisateur avec le nouveau rôle dans Nexus
1. Allez dans Security-> Users
2. Cliquez sur create local user
3. Remplissez tous les champs requis et assignez celui-ci au rôle que vous venez de créer.
![image](img/nexus_createuser.png)
4. Cliquez sur le bouton create user en bas à droite.
5. Vous devriez avoir votre usager créer correctement dans la liste des usagers.

# Ajoutez l'utilisateur dans votre fichier de votre projet settings.xml
1. Ajouter l'adresse url de votre repository.
2. Ajouter l'utilisateur et le mot de passe que vous venez de créer.

# Utilisation de variable d'environnement (plugin Jenkins)

Installer le plugin *envinject* en allant dans *Administrer Jenkins* -> *Plugins*.

Faites une recherche de plugin disponible avec le mot clef suivant: *envinject*.

Ensuite, ajoutez également *pipeline-build-step*.

Finalement, ajoutez également *Pipeline Utility Steps* pour lire les fichiers maven (pom artifact, version).


## Configurer le Nexus dans les variables du Node de l'agent

Dans le node de votre agent et de votre contrôleur, ajoutez la variable d'environnement NEXUS_1 avec l'adresse et le port de votre dépôt de type docker dans Nexus.

![image](img/varEnvNexus.png)
