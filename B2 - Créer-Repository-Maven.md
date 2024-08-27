# Créer le repository maven dans Nexus

1.  Dans *server administration and configuration*.
2.  Cliquez sur *Repository - Repositories*.
   ![image](img/nexus_repo1.png)

3.  Créer un repository *Maven2 (Hosted)*.
4.  Donnez-lui un nom. Tel que *dev*. Version policy: Release.
5.  Créer un repository *Maven2 (Hosted)*.  
6.  Donnez-lui un nom. Tel que *dev-snapshot*. Version policy: Snapshot.
7.  Créer un repository *Maven2 (Group)*.  
8.  Donnez-lui un nom. Tel que *dev-group*. Version policy: Mixed.
9.  Choisissez les membres dev et dev-snapshot dans le group.
     ![image](img/nexus_repo2.png)  
   


# Ajoutez le plugin pour maven déployer votre application dans Nexus

1. Ajout des repository release et snapshots dans votre pom.xml.
   
   	<distributionManagement>
		<repository>
            <id>dev</id>
            <name>dev</name>
			<url>http://192.168.220.129:8081/repository/dev/</url>
		</repository>
		<snapshotRepository>
            <id>dev</id>
            <name>dev Snapshots</name>
			<url>http://192.168.220.129:8081/repository/dev-snapshot/</url>
		</snapshotRepository>
	</distributionManagement>

2. Ajout du plugin *maven-deploy-plugin* dans le pom.xml.

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-deploy-plugin</artifactId>
				<version>${maven-deploy-plugin.version}</version>
			</plugin>	

   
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

2. Connectez-vous dans Nexus pour voir si le fichier à été téléchargé dans le *dev* repository.
