# Comment se connecter à un autre serveur via ssh dans Jenkins

## Créer une clef privée et publique sur le client ssh

    ssh-keygen

Laissez le passphrase vide.

Allez dans le répertoire ~/.ssh

Copiez le contenu de la clef privée ~/.ssh/id_rsa

## Création d'un credential dans Jenkins

Aller dans Administrer Jenkins -> Identifiants.

Cliquez sur (global)

Cliquez sur Add Credentials en haut à droite (bouton bleu)

Entrez les informations pour la connexion. 

![image](img/creer-ssh-agent.png)

Copier le contenu du fichier id_rsa dans votre clef privée.

## Ajouter le stage pour vous connecter ssh

                sshagent(credentials : ['agent-dev-2-ssh']) {
                  sh '''
                      [ -d ~/.ssh ] || mkdir ~/.ssh && chmod 0700 ~/.ssh
                      ssh-keyscan -t rsa,dsa 10.10.0.41 >> ~/.ssh/known_hosts
                      ssh user1@10.10.0.41
                      minikube kubectl -- apply -f ./config/${ENV_KUBE}/. --namespace=demomaintenance
                  '''
                }