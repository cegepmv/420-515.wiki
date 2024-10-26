# Laboratoire Git (avec GitHub)

Mise en contexte. En équipe de 3 étudiants, vous aurez à jouer des rôles différents. L'objectif est de préparer la promotion d'une livraison fictive pour le stade de tests. Chaque étudiant(e) devra faire un changement à une branche de développement pour ensuite créer un pull request vers la branche de release.

# Notion Gitflow

S'inspirant de Gitflow, nous serons appelés à suivre un standard très utilisé dans le marché.

Référence:
https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

# Création du projet de départ

1. Configurer votre user.name et user.email à l'aide de la commande git config.

2. Création du projet à partir de Spring Initializr
![image](img/springinitilizer.png)
    Choisir Maven, Spring Boot 3.3.2, Jar, Java 17.

3. Ajoutez les dépendances de votre choix.
   Suggestion: Lombok, Spring Reactive Web, etc.

4. Cliquez sur Generate pour récupérer votre projet en format zip.

5. Créez le repository dans github. Donnez-lui le nom du cours avec le numéro de votre équipe.
   
   420-515-EQUIPE-1

6. Récupérer votre repository vide à partir de la commande git clone *adresseici*.

Initialisez votre projet.

Créer un fichier *.gitignore* pour exclure les fichiers non répertoriés.

Dans le répertoire du projet qui contient le fichier .git exécutez la commande: 

    git init

Ajoutez les fichiers (de votre zip récupéré des étapes 2 à 4).

    git add .

Créer un commit avec un message (un membre seulement dans votre équipe).

    git commit -m "Début du projet"

Validez l'historique.

    git log

Poussez vos changements sur le repository remote (exemple si votre branche principale est master).

    git push origin master

Pour le reste des opérations dans le laboratoire, tentez de les faire dans une console / ligne de commande. La seule exception est pour la résolution des conflits. Dans ce cas précis, il est préférable d'avoir les bons outils visuels.



# Création de toutes les branches

1. Créer une branche *dev*, *release* à partir de votre branche racine (master ou main).

2. Créer 3 branches de changement à partir de la branche dev: changement1, changement2 et changement3.

3. Récupérer votre branche respective.
   
4. Créer ou modifier un fichier sur votre branche de changement.

5. Poussez vos changements sur le repository remote.

6. Chaque étudiant(e) doit faire un *Pull Request* vers *dev* à partir de la branche *changementX*. Ajoutez vos 2 collègues comme réviseur (reviewer). Assignez la PR à votre nom.

Vous serez en mesure de voir les changements entre les deux branches.

Conseil: Assurez-vous de mettre à jour vos branches locales avec les branches remote le plus souvent possible (*git pull*).

7. Après l'acceptation de celle-ci par vos pairs, un merge sera fait.


# Faire la PR dans github

Création de la PR dans github et approbation de celle-ci par 2 collègues avec ou sans commentaire. Les 3 étudiants doivent être des collaborateurs dans le répository *420-515-EQUIPE-X*.

# Faire le merge de la PR manuellement

Tentez de faire la commande dans la console au lieu de la faire avec un aide graphique (GUI). Il est important de faire l'exercise pour comprendre les commandes de base git. Lorsque vos opérations seront sur des serveurs. Il arrive que les interfaces graphiques ne soient pas disponible.

# Remise

1. Ajouter mon code d'utilisateur à votre repository *domleg45*.

2. Faites une PR de dev vers *release* avec mon nom comme réviseur (reviewer).

Voilà, c'est tout! 

# Évaluation

Respect des consignes (technologie demandée): 
2 points

Pull Request: 
3 points (1 point chaque PR)


Pertinence des messages dans vos commits (note individuelle): 
1 point

Pull Request finale: 
1 point

Fichier .gitignore: 
1 point

Application fonctionnelle (aucune erreur, démarre): 
1 point

Documentation (Readme.md): 
1 point