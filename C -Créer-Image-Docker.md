# Création du Dockerfile
   
![image](https://miro.medium.com/v2/resize:fit:720/format:webp/1*bQs7kGuHjLfgXEJPxhzzuw.png)

    FROM eclipse-temurin:21
    ARG JAR_FILE=/target/*.jar
    COPY ${JAR_FILE} app.jar
    ENTRYPOINT ["java","-jar","/app.jar"]


3. Build du docker

    sudo docker build . -t maintenance:0.0.8

# Valider l'Application localement avant de déployer

Démarrer votre application Spring Boot via le run configuration dans Intellij. 
http://localhost:8080/actuator/health

Vous devriez voir dans le fureteur: 

    {"status":"UP"}