# Remise finale


## Pondération

20% (+10% examen au dernier cours)

# Contexte

Vous devez mettre en marche un pipeline fonctionnel. Il doit inclure tous les correctifs demandés dans les laboratoires 1 à 4.

# Évaluation - fonctions de base du pipeline

## Tests unitaires - 10% 
Tests unitaires conformes et complet 90%+ avec les améliorations pour la réduction des lignes de code inutiles. Ajoutez le plugin **Jacoco** dans Maven et Jenkins si ce n'est pas déjà fait.

## Stages Jenkins - 10 %
Il faut que toutes les étapes (stages) Jenkins soient corrigées avec les bons paramètres

## Fichiers descriptifs - 10%
Il faut rendre tous les .yaml avec les paramètres en utilisant la méthode envsubst ou une autre méthode équivalente.

## Utilisation parameters et when dans Jenkins - 10%
Assurez-vous que toutes étapes utilisent des paramètres et des conditions pour réduire le temps d'exécution.

## Ne plus utiliser des versions héritées du parent - 10%
Assurez-vous de retirer toute les dépendances en double du pom parent. Il faut que le pom.xml soit propre, sans référence déjà déclarée dans le pom parent.

## Utilisez des paramètres - 10%
La gestion de la configuration doit être facilement portable. Il faut alors que chaque valeur qui dépend de l'environnement soit dans un paramètre qui change en fonction de l'environnment: Local, VM, dev, release, prod.

## Effectuez un test d'acceptance - 10%
Pour certifier que le projet continue de répondre aux critères de créer et de récupérer un rocket, vous devez ajouter une étape supplémentaire pour tester l'application déployer en **dev**. Vous devez effectuer le test dans le pipeline une fois que le déploiement est terminé. Vous pouvez utiliser la commande **kubectl** **get** **deploy** pour vous informer de l'état du déploiement.

# Évalutation - Améliorations du pipeline (au choix pour 30%, 10% à 15% pour chaque changement )

## Ajoutez un paramètre pour ajuster la charge 
Assurez-vous de mettre un paramètre pour ajuster la charge. Vous avez le choix de manipuler votre deployement.yaml ou d'utiliser HorizontalPodAutoscaler pour d'adapter la charge de façon dynamique. Pour un maximum de points, il est suggéré d'implémenter la solution avec HorizontalPodAutoscaler.

## Retrait de l'application 
À l'aide des paramètres et des stages Jenkins, ajoutez la possibilité de retirer toute les dépendances, l'application, les pods déployés sur minikube.

## Ajout du plugin des checks de dépendances

Tentez de trouver une idée pour améliorer la qualité de votre code via le pipeline 
(pas nécessairement le code source).
Vous êtes invités à utiliser le plugin Dependency-check qui sera démontré en classe le 25 novembre.

## Innovation

Tentez de trouver une idée pour améliorer votre pipeline de façon créative, sans nécessairement prendre 
un exemple dans ce qui a été montré dans le cours de maintenance.

# Remise

Disposez du projet le 12 décembre 21h avec la création d'un PR de dev vers release.

## Retard

Les retards seront acceptés à raison de 10% de pénalité par jour.