# Gestion des environnements

Lorsqu'on configure un projet, on doit s'assurer de bien séparer les configurations pour chaque environnements.

La configuration des valeurs non-sensibles tel que les adresses ip, port et autres peut être séparés sans utiliser de protection. 

Par contre, lorsque vient le temps de sauvegarder des mots de passe et des clés privées. On doit s'assurer de les protéger à l'aider d'un logiciel qui a une fonction de voute.

# Gestionnaire de configuration

Grâce à l'intégration continue et à la livraison continue (CI/CD), vous pouvez apporter des modifications de code incrémentielles tout en conservant une version logicielle facilement déployable dans le référentiel. Grâce à une gestion de configuration réussie, vous établissez un pipeline automatisé qui recrée facilement des environnements de test à partir de paramètres prédéfinis. 

## Avantages de la gestion de configuration

1. Améliorer la capacité de restauration du système

Certaines valeurs de configuration peuvent changer et affecter la stabilité du système lorsque vous introduisez de nouvelles fonctionnalités. Grâce à la gestion de la configuration, vous pouvez éviter toute interruption de service en récupérant et en rétablissant les valeurs de configuration qui fonctionnaient auparavant. 
   
2. Réduit les interruptions du système

Un logiciel mal configuré entraîne une panne de service, ce qui affecte les employés et les clients qui dépendent du système informatique. Un système de gestion de configuration documente et enregistre toutes les modifications de configuration sur une plateforme centralisée.
   
3. Activer la documentation vérifiable
   
Les systèmes informatiques fonctionnent avec des dizaines de valeurs de configuration qui changent au fil du temps. Vous pouvez utiliser des plateformes de gestion des configurations pour déterminer pourquoi des configurations spécifiques ont été modifiées et pour suivre leur impact sur le logiciel.


# Logiciels Voute/Vault 

Il existe plusieurs logiciels spécialisés pour sécuriser vos clés privés et vos mots de passe.

Ansible Vault, K8s Sealed Secrets, Spring Cloud Config Ciphers, Vault By HashiCorp. 

Ces logiciels permettent de restreindre l'accès à une ou plusieurs applications en fonction des utilisateurs (et des groupes d'utilisateurs). De plus, il maintient un historique dans le temps des différentes valeurs entrées. Chaque application de voute permet d'avoir accès aux valeurs désirées avec l'aide de librairie ou de d'interface (API).

## Règles d'or avec les accès aux valeurs sécurisées

1. Principe du moindre accès
   
Chaque composant (utilisateur, application, service) de votre système ne devrait avoir accès qu’aux secrets nécessaires à son fonctionnement. Cela réduit l’impact d’un attaquant en cas de fuite d’un secret.

2. Court cycle de vie des secrets 
   
Les secrets doivent être changés régulièrement et automatiquement. Cela empêche les attaquants d’exploiter les secrets volés.

3. Ne jamais partager les secrets
   
Traitez tous les secrets comme des informations strictement confidentielles qui ne doivent jamais être partagées entre les composants (utilisateurs, applications, services). Cela garantit que si un secret fuit, l’impact est limité et la rotation du secret en question est facile et n’affecte pas les autres systèmes.

# Configuration manuel

Il n'est pas nécessaire d'avoir Spring Cloud Config ou bien Ansible pour réussir une stratégie de configuration à plusieurs environnements. On peut par exemple, utilisez dans nos scripts 
de déploiement, une variable d'environnement. Cette variable peut être relié à un répertoire de configuration spécifique. Dans ce cas précis, la configuration utilisée pour le déploiement 
doit être en provenance d'un sous-répertoire ayant le nom de la variable. Ceci n'est qu'un exemple.

## Avantages

Très facile à mettre en place.

## Désavantages

Aucun historique (sauf les versions dans le gestionnaire de sources)




# Spring Boot

## Profile 

La configuration avec Spring Boot passe par les profiles Spring Boot. Il est possible de configurer Spring avec des annotations, des fichiers yaml, properties ou XML.

De plus, au démarrage, Spring Boot va prendre la valeur du profil dans la valeurs d'environnements **spring.profiles.active**. Si cette valeur n'est pas là, vous devez l'ajouter en paramètre via l'option **-Dspring.profiles.active=dev** par exemple.

Il est également possible de mettre la valeur du profil dans les propriétés *Maven*. 

    <profiles>
        <profile>
            <id>dev</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <spring.profiles.active>dev</spring.profiles.active>
            </properties>
        </profile>
        <profile>
            <id>prod</id>
            <properties>
                <spring.profiles.active>prod</spring.profiles.active>
            </properties>
        </profile>
    </profiles>

## Profile par défaut

Si vous ne spécifiez aucun profil, le profile par défaut sera utilisé pour une valeur non spécifiée ou toutes les valeurs.

# Référence

https://www.gologic.ca/gestion-des-secrets-dans-les-pipelines-ci-cd/
https://aws.amazon.com/fr/what-is/configuration-management/
https://www.baeldung.com/spring-profiles