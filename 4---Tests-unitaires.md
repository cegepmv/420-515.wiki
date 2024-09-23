# Tests unitaires

Il existe plusieurs logiciels de tests unitaires automatisés pour faciliter la réalisation de ces tests. Nous vous proposons quelques exemples ci-dessous : 

## Junit
Junit est un outil de test gratuit utilisé pour le langage de programmation Java. Cet outil teste d’abord les données et les insère ensuite dans le morceau de code. Il est important de prendre la bonne version selon la génération du code. La nouvelle version de JUnit se nomme junit-jupiter-engine. Elle est en fait ce qu'on nomme Junit 5. Lorsqu'on migre vers la nouvelle version des tests unitaire JUnit Jupiter, il faut changer nos classes de tests pour importer les nouveaux outils de tests unitaires. Alors garde aux migrations! On doit aussi migrer les tests unitaires lorsqu'on migre une application!


## UnitTest
UnitTest est un framework de style xUnites pour Python. Il s’agit d’un logiciel standard qui est fourni avec Python pour la réalisation de test unitaire.  

## NUtit
NUnit est un framework qui prend en charge beaucoup de plateformes .NET.  Il s’agit d’un outil open source qui permet d’écrire des scripts manuellement. Il permet de tester les données et de les exécuter en même temps sans interruption. 

## EMMA
EMMA est une boîte à outils open source pour l’analyse et le suivi du code écrit en langage Java. Emma supporte les types de couverture comme les méthodes, les lignes, les blocs de base. 

## PHPUnit 
PHPUnit est un logiciel de test unitaire pour les programmeurs PHP. Il prend de petites portions de code, appelées unités, et teste chacune d’entre elles séparément. 

Des outils d’analyse de la qualité du code comme SonarQube, permettent également de mesurer le taux de couverture du code par des tests unitaires.

Ce ne sont là que quelques-uns des outils de test unitaire qui sont disponibles. La liste est bien plus longue, notamment pour les langages C et Java, mais vous êtes certain de trouver un outil de test unitaire pour vos besoins de programmation, quel que soit le langage que vous utilisez. 

# Test unitaire : Avantages

Pour les développeurs qui souhaitent savoir quelles sont les caractéristiques d’une unité et comment les utiliser, les tests unitaires permet d’acquérir une connaissance de base sur l’API de l’unité. 

Les tests unitaires permettent au programmeur de remanier le code ultérieurement et de s’assurer que le module fonctionne toujours correctement (c’est le test de régression). 

La procédure consiste à écrire des cas de test pour toutes les fonctions et méthodes, afin que chaque fois qu’un changement provoque une erreur, celle-ci puisse être rapidement identifiée et corrigée. 

Du fait de la structure des tests unitaires, nous pouvons tester certaines parties du projet sans attendre que d’autres soient terminées.

# Test unitaire : Inconvénients

Il est impossible d’attendre de la part des tests unitaires qu’ils détectent toutes les erreurs d’un programme. En effet, il n’est pas possible d’évaluer tous les chemins possibles dans le processus de développement, même dans les programmes les plus simples. 

Les tests unitaires, de par leur propre conception, se focalisent sur une seule unité de code. Ils ne peuvent donc pas détecter les erreurs liées à l’intégration ou les erreurs généralisées liées au système.

Il est recommandé d’utiliser les tests unitaires en complément d’autres activités de test.

## Bonnes pratiques des tests unitaires

Les cas de tests unitaires doivent être totalement indépendants. En cas d’amélioration ou de modification des exigences, les cas de tests unitaires ne doivent pas être affectés. 

Suivez des règles de nommage précises et cohérentes pour vos tests unitaires. 

En cas de changement de code dans un module, assurez-vous qu’il existe un scénario de test unitaire correspondant au module, et que celui-ci a passé les tests avant de modifier sa structure. 

Les bogues identifiés pendant les tests unitaires doivent être corrigés avant de passer à la phase suivante du Cycle de Vie de Développement de Logiciel (SDLC).  

Tester un seul code à la fois. 

Optez pour une approche du type « testez à mesure que vous codez ».

# Stratégie de tests unitaires

Les *tests en boîte blanche* (également appelés tests en boîte transparente ou en boîte de verre) sont un type de technique de test unitaire où le test est conçu en tenant compte de la structure interne du logiciel testé.

La meilleure stratégie pour couvrir le maximum de tests est de bien séparer les composantes et de les rendre le plus légère possible. Ça semble plus simple à dire qu'à faire. Alors, voici certains outils pour nous aider à bien découper nos tests.

Une autre stratégie populaire est les TDD: Test-Driven Development. Le développement TDD est une méthode de développement de logiciel qui consiste à concevoir un logiciel par des itérations successives très courtes (ou petits pas), telles que chaque itération est accomplie en formulant un sous-problème à résoudre sous forme d'un test avant d'écrire le code source correspondant, et où le code est continuellement remanié dans une volonté de simplification.

## Mockito

Mockito s’utilise conjointement à JUnit. JUnit permet de créer les tests unitaires du code applicatif. Mockito quant à lui va nous permettre de simuler les comportements des dépendances afin d’isoler nos tests. Si on est capable d'isoler notre test, c'est qu'il ne contient pas trop de paramètres et de dépendances. Le rôle de la composante testée est limitée et peut être simulée.

### Configuration

Ajoutez la dépendance dans votre pom.xml.

    <dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.13.0</version>
    </dependency>

Voir dans le dépôt https://mvnrepository.com/artifact/org.mockito/mockito-core

### Annotation Mock

Utilisez l'annotation @Mock sur les objets de dépendance que vous voulez simuler. 

    @Mock
    private RocketRepository mockRocketRepository

ou

    private RocketRepository mockRocketRepository = mock(RocketRepository.class)


### Classe de test 

Au début du test unitaire, il vous faut ajouter l'annotation suivante:

    @ExtendedWith(MockitoExtension.class)
    public class myTestClass {}

### Préparer les objets simulés ou mockés

    when(mockRocketRepository.getAll()).thenReturn(rocketList);


### Validation des comptes

En observant cette méthode, on se rend bien compte que la tester comme les autres n’est pas possible. Pour pallier ce problème, nous utiliserons la méthode verify.

    verify(mockedObject, times(x)).someMethod();

### AssertEquals
 
Vous pouvez valider les valeurs attendues avec les méthode AssertEquals qui se trouvent dans le package *org.junit.jupiter.api.Assertions*.

    assertEquals(rocketExpected.getId(), rocketToValidate.getId());


## Alternative à Mockito - EasyMock

https://easymock.org/


# Test avec Spring Boot

Le défi pour les tests avec Spring Boot est de simuler le point d'entré. Si vous contruisez un API avec un contrôleur, vous autrez 2 choix pour le point d'entré. Soit vous utilisez **webmvc** ou **webflux**. Webmvc est de moins en moins utilisé pour les applications plus complexes, car il est bloquant. Tandis que webflux est de plus en plus utilisé pour sa gestion non-bloquante des appels. Par contre, webflux est plus difficile à apprendre et à maîtriser. 

## Test avec WebMvc

Il est possible de simuler un appel au modèle webmvc avec la classe *MockMvc*. Voici un exemple pour un appel GET avec un url prédéfi.

            private MockMvc mvc;

            ...

            mvc.perform(MockMvcRequestBuilders
                .get("/rocket/1")
                .accept(MediaType.APPLICATION_JSON))
                .andDo(print())
                .andExpect(status().isOk())
                .andExpect(MockMvcResultMatchers.jsonPath("id").exists())
                .andExpect(MockMvcResultMatchers.jsonPath("name").isNotEmpty());

Dans cet exemple, on fait un test avec un GET /rocket/1 avec un type JSON. Il s'attend à recevoir HTTP OK (200). De plus, il faut qu'il contient dans sa réponse un id et un nom qui n'est pas vide.

### Injecter les services requis pour le contrôleur testé

Tout comme les autres tests avec mockito, il faut insérer les dépendances pour avoir un test qui a du sens. On sait que notre contrôleur va appeler le service pour obtenir notre objet après un get.

Il faut alors créer la simulation avec un objet annoté @MockBean qui sera initialisé avant.

    @MockBean
    private RocketService mockRocketService;


    when(mockRocketService.getRocket(anyInt())).thenReturn(creerRocketDTOTest());

## Test avec webflux

La différence avec webmvc pour les appels aux API est au niveau du WebClient qui remplace resttemplate et les servlet.

### Configuration des tests

Il faut tout d'abord définir les annotations pour déclarer que l'on utilise WebClient.

    @SpringBootTest
    @AutoConfigureWebTestClient
    class MaClassWebTestClient {

Le test est similaire au mock webMvc.

    @Test
	void exampleTest(@Autowired WebTestClient webClient) {
		webClient
			.get().uri("/")
			.exchange()
			.expectStatus().isOk()
			.expectBody(String.class).isEqualTo("Hello World");
	}


## Test avec un serveur fonctionnel en test

Il est possible aussi de configurer un test unitaire avec un port ouvert pour exécuter divers tests unitaires ou intégrés.

    @SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
    class MyRandomPortWebTestClientTests {


### Source
https://howtodoinjava.com/spring-boot/junit-with-spring-boot/

https://ashok-s-nair.medium.com/java-unit-testing-a-spring-boot-rest-controller-4914a57c344d

https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html


# Plugin de Couverture de code

Il est utile de générer systématiquement les pourcentage de couverture de code pour s'assurer de ne pas dégrader l'application en lui fournissant des nouvelles fonctionnalités.

## Jacoco

Jacoco est un plugin relativement simple à configurer pour fournir à notre pipeline un rapport détailé de couverture de test unitaire. Voici donc comment configurer celui-ci avec Java 17+, Spring Framework 6 et Junit 5.

https://www.codementor.io/@noelkamphoa/how-to-generate-code-coverage-report-using-jacoco-in-a-java-application-2a3at1ts4l

# Autres outils pour les tests

## Json

Ici, on utilise json pour récupérer des objets java à partir du format json. Il est préférable de sauvegarder nos tests en format json pour ensuite les utiliser au lieu de les créer à chaque fois à l'aide d'un Builder ou un constructeur.

https://www.baeldung.com/jackson-object-mapper-tutorial

# Référence

https://www.all4test.fr/blog-du-testeur/test-unitaire-guide-complet/

https://blog.ippon.fr/2020/06/05/mockito-pour-les-debutants/

Résolution junit-jupiter vs spring-boot-test (exclude):

https://stackoverflow.com/questions/60471228/junit-java-lang-nosuchmethoderror-org-junit-jupiter-api-extension-extensioncont