# Tests d'acceptations et sécurisation du code

Les tests d'acceptations et la phase de validation de la qualité du code vont compléter les étapes du pipeline avant de passer en production. Il faut construire une suite de test pour couvrir tous les scénarios de tests. Ces tests serviront à s'assurer que l'application ne régresse pas. Certaines entreprises appelent cela aussi les tests de régression. 

En plus des tests d'acceptions, nous allons aussi voir comment faire sécuriser du code pour y détecter des problèmes de sécurité potentiel.


## Tests d'acceptation

La première étape pour faire des tests d'acceptation est de créer des scénarios de tests en fonction des requis. Il faut se poser la question à savoir quels sont les scénarios qui couvriraient tous les requis. L'objectif est de s'assurer après le déploiement du pipeline qu'il se comporte comme prévu et qu'il n'a pas eu de régression dans son comportement.

### Exemple de tests d'acceptations

Dans notre laboratoire, nous pourrioms créer 2 tests étant donné qu'il y a 2 endpoints. Si on y ajoute les exceptions, il y aurait évidemment bien plus que 2 tests d'acceptations. Alors, il faut faire une analyse en profondeur de votre application pour tenir compte de tous les scénarios réels.

## Sécurisation du code

Il existe plusieurs types d'outil de scan de code. Voici les 3 principaux types de sécurisation du code.

### Analyse statique de sécurité (Static Application Security Testing - SAST) 

Ces outils analysent le code source pour détecter des vulnérabilités. Vous pouvez intégrer un outil SAST dans un pipeline ou simplement envoyer votre code source dans l'interface de l'outil de scan (sur le web).

Voici quelques fournisseurs (top 3): 

Checkmarx, Spectral et Veracode.

Veracode (SAST):
https://www.veracode.com/products/binary-static-analysis-sast

### Analyse dynamique de sécurité (Dynamic Application Security Testing - DAST) 

Tester l'application en cours d'exécution pour détecter les vulnérabilités exploitables. Il existe énormément d'outil pour faire des tests lors de l'exécution. L'outil choisi doit être en fonction du domaine d'activité et du type de technologie utilisée (web, mobile, base de données, interface, etc.)

![image](img/dast-essentials.png)

https://www.rapid7.com/fundamentals/dast/

Voici quelques fournisseurs (top 11): 
https://expertinsights.com/insights/the-top-dynamic-application-security-testing-dast-tools/

Comme vous pouvez le constater dans la liste, il y a des fournisseurs qui offrent aussi des services pour DAST tel que Checkmarx, Veracode.

### Analyse de la composition logicielle (Software Composition Analysis - SCA) 

Identifier les vulnérabilités dans les dépendances open source.  Vous devez appliquer cette étape le plus tôt possible dans votre développement pour mettre à jour systématiquement les sources les plus fiables à chaque fois que vous faites un changement. Il est aussi important de faire des scans régulièrement même si votre code n'évolue pas. Car il arrive que des vulnérabilités sont détectées avec le temps dans certaines sources. Vous devrez alors mettre à jour votre code et faire un déploiement dans un délai donné selon la gravité de la vulnérabilité trouvée.

https://owasp.org/www-community/Vulnerability_Scanning_Tools

Voici quelques fournisseurs pour SCA:
Snyk, OWASP Dependency-Check, Sonatype Nexus Lifecycle.

https://chpk.medium.com/top-10-software-composition-analysis-sca-tools-for-devsecops-85bd3b7512dd

# Référence

SAST:

https://spectralops.io/blog/top-10-static-application-security-testing-sast-tools-in-2025/#:~:text=To%20date%2C%20Checkmarx%20is%20considered,without%20sacrificing%20speed%20or%20effectiveness.

DAST:

https://owasp.org/www-community/Vulnerability_Scanning_Tools

https://expertinsights.com/insights/the-top-dynamic-application-security-testing-dast-tools/

SCA:

https://www.rapid7.com/fundamentals/dast/

https://chpk.medium.com/top-10-software-composition-analysis-sca-tools-for-devsecops-85bd3b7512dd
