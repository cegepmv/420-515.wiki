# Laboratoire Git (avec GitHub)

Mise en contexte. En équipe de 3 étudiants, vous aurez à jouer des rôles différents. L'objectif est de préparer la promotion d'une livraison fictive pour le stade de tests. Chaque étudiant devra faire un changement à une branche de développement pour ensuite créer un pull request vers la branche de test.

# Création du projet de départ

1. Création du projet à partir de Spring Initializr
![image](img/springinitilizer.png)
    Choisir Maven, Spring Boot 3.3.2, Jar, Java 17.

2. Ajoutez les dépendances de votre choix.
   Suggestion: Lombok, Spring Reactive Web, etc.

3. Cliquez sur Generate pour récupérer votre projet gabarit.

4. Créez le repository dans github.

6. Récupérer votre repository vide à partir de la commande git clone *adresseici*.

7. Configurer votre user.name et user.email à l'aide de la commande git config.

Initialisez votre projet.

Créer un fichier *.gitignore* pour exclure les fichiers non répertoriés.

Dans le répertoire du projet (.git) exécutez la commande: 

    git init.

Ajoutez les fichiers.

    git add .

Créer un commit avec un message.

    git commit -m "Début du projet"

Validez l'historique.

    git logs

Poussez vos changements sur le repository remote.

    git push



# Création de toutes les branches

Création des branches, dev, changement1, changement2, changement3 et test.

Les branches suivantes changement1, changement2 et changement3 seront créées à partir de la branche dev. Par la suite, chacun des étudiants devront faire un PR vers dev avec leur branche changementX. Après l'acceptation de celle-ci, un merge aura lieu. 

# Modification individuelle

Pour les 2 autres étudiants, ils devront être vigilants et récupérer les changements de la branche dev qui a nouvellement été mise à jour. Ils devront utiliser la commande git pull pour se faire et effectuer un merge au besoin.

    git checkout dev

    git pull

    git checkout changement1

    git merge dev

# Faire la PR dans github

Création de la PR dans github et approbation de celle-ci par 2 collègues avec ou sans commentaire.


