# Ajout d'un rôle pour déployer une nouvelle version dans le repository

1.  Dans *server administration and configuration*
2.  Rendez-vous sur *Security -> Roles*
![image](img/Screenshot%20from%202024-07-27%2017-38-48.png)
3. Cliquez à droite sur *Create Role* et donnez-lui un nom tel que *deploy-role*.
![image](img/nexus_createrole.png)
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
   
# Tester la commande mvn avec l'option d'utiliser le fichier settings


        <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
        <servers>
            <server>
                <id>dev</id>
                <username>deploy-user</username>
                <password>yourpassword</password>
            </server>
        </servers>
    </settings>

1. Testez la commande 
   
        mvn deploy -s settings.xml


