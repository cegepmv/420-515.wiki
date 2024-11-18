# Disponibilité et fiabilité

Malgré le fait qu'on soit très alerte lorsque vient le temps de protéger nos serveurs et de rendre le service disponible le plus longtemps possible sans avoir une panne. Il arrive un moment où tout brise. Que ce soit au niveau local ou national, il se peut qu'une partie des clients de nos serveurs soit coupée du monde.

Voici quelques concepts pour vous aidez à concevoir un système plus facile à maintenir!

# Stratégie de reprise après sinistre / Disarter Recovery (DR)

En informatique, il est commun d'avoir des serveurs dans 2 zones du globe. Que ce soit pour pallier à des attaques ou à répartir la charge selon où se trouve vos clients.

La reprise après sinistre (DR, Disaster Recovery) est la capacité d'une organisation à restaurer l'accès à l'infrastructure informatique et ses fonctionnalités après un sinistre, qu'il soit d'origine naturelle ou provoqué par une action (ou une erreur) humaine. La reprise après sinistre est considérée comme un sous-domaine de la continuité des activités. Elle vise explicitement à garantir que les systèmes informatiques assurant des fonctions métier critiques sont opérationnels dès que possible après un événement perturbateur.

# Haute disponibilité ou High Availability (HA)

Ne vous laissez pas prendre par le chiffre magique de disponibilité à 99%. C'est très mauvais en fait. Voyez par vous-même. Un serveur qui est disponible 99,9% du temps aura tout de même des pannes de 8,77 heures par année! Imaginez 99% au niveau du nombre de jours de panne.

Voici comment se calcul le tout en pourcentage:
https://en.wikipedia.org/wiki/High_availability


# Mesure de la Haute Disponibility

On peut utiliser ce qu'on appel un surveilleur de santé (Health Check). Spring Book fournit le service **Actuator**. 

Assure-toi que ton application utilise Spring Boot Actuator pour exposer les endpoints de santé (/actuator/health).

Voici la partie à inclure pour votre application.yaml

    management:
        endpoints:
            web:
            exposure:
                include: health, info
        health:
            livenessstate:
            enabled: true
            readinessstate:
            enabled: true

Il faut également ajouter les points d'entrées dans la définition de votre déploiement.

    management:
      endpoint:
        health:
          group:
            readiness:
              include: readinessState
          show-components: always
          show-details: always
          probes:
            enabled: true

# Répartisseur de charge - Load Balancer

Le trafic en ligne s’intensifie de manière exponentielle depuis dix ans. Quant aux internautes, ils deviennent de plus en plus exigeants en matière de rapidité d’accès et de sécurité. Les serveurs web sont donc extrêmement sollicités. Aussi, une stratégie d’optimisation de leur charge de travail a été mise en place : le load balancing. Celui-ci permet à un groupe de serveurs (cluster) de faire face aux pics de trafic, mais aussi de prévoir une solution de secours en cas de panne. C’est à ce moment qu’intervient le load balancer (répartiteur de charge). Il permet d’équilibrer la charge de travail entre les serveurs, pour maintenir leur capacité à un niveau optimal. Lorsque votre site internet est hébergé sur nos serveurs avec un load balancer, il sera ainsi moins sujet à des ralentissements ou des interruptions de service.

# Réplication de bases de données

La réplication maître-esclave via des outils comme Amazon RDS DB Instance (AWS) est rendu monnaie courante. 

https://docs.aws.amazon.com/images/AmazonRDS/latest/UserGuide/images/read-and-standby-replica.png

# Utilisation d'un orchestrateur

Le fait d'utiliser un orchestrateur tel que Kubernetes facilite cette gestion de service de Load Balancer avec une stratégie qui peut aussi s'adapter à la charge. On peut alors à l'aide d'un seul déploiement ou de règle prédéfinie s'adapter à plusieurs scénarios prévus ou non.

# Tests de basculement (Failover tests)

Il est important de faire des tests de bascule régulièrement pour éprouver notre stratégie et appliquer des changements AVANT les réelles pannes. Pour se faire, la maintenance doit systématiquement réviser la santé des serveurs en place avec les composantes qui en dépendent (Bases de données, système de journalisation, serveurs tierces, etc.)

# Ajustement de la charge

Il est possible de fixer la charge en assignant plus ou moins de ressource avec le temps. Ce qui permet d'offrir une meilleure expérience à l'usager de votre service.

## HorizontalPodAutoscaler

Pour automatiser la répartition de la charge avec le temps, il est possible d'utiliser un service automatisé pour cette tâche. Le HorizontalPodAutoscaler permet de fixer un minimum et un maximum de charge. 

Voici un exemple de service avec Kubernetes: 

https://kubernetes.io/fr/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/

# Référence

https://www.ovhcloud.com/fr-ca/public-cloud/what-load-balancing/#:~:text=Le%20load%20balancing%2C%20ou%20r%C3%A9partition,son%20rendement%20et%20sa%20capacit%C3%A9.

https://cloud.google.com/learn/what-is-disaster-recovery