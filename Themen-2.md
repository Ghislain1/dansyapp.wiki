# SERVICE BROCKER

Les systèmes de messageries informatiques asynchrones permettent de réaliser des applications collaboratives et réparties. Basées sur une logique applicative, elles permettent de résoudre du même coup certains problèmes tels que la possibilité d’alerter lorsqu’il y a défaillance de la chaîne de traitement. Qu’en est-il côté bases de données ? Réponse Microsoft : Service broker…

L’architecture SOA (Service Oriented Architecture) a vue se réaliser de nombreux services communiquant des données entre différentes applications. Pour autant est-il toujours approprié de remonter à l’application pour communiquer des informations de base à base ? La réponse est non et le recours à SODA (Service Oriented Database Architecture) devrait être la norme !
SQL Server répond à la logique SODA en fournissant les moyens d’une telle architecture via Service Broker…

Service Broker est un système de messagerie asynchrone permettant de développer des applications SQL Server 2005 en répartissant ses données et les traitements associés sur différentes bases dans différents serveurs, quel que soit la distance entre les serveurs (Internet).

#HELM

    The package manager for Kubernetes

Il faut voir celà comme un magasin un peu sur la philosophie de Dockerhub (applications officielles ou fournies par la communauté), permettant de déployer sur notre cluster des applications potentiellement complexes et/ou multi-tiers de manière automatique (un peu comme un docker-compose mais pour Kubernetes).

Avant d’aller plus loin, un peu de terminologie :

    Charts : Collection de fichiers YAML variabilisés décrivant des ressources qui, misent bout à bout, donnent une application déployable sur Kubernetes
    Helm : Client permettant de récupérer des Charts et de les appliquer sur un cluster Kubernetes
    Tiller : Partie serveur permettant à un client Helm donner des ordres au cluster Kubernetes visé

Installation de Helm

Ne faisons pas durer le suspens plus longtemps et attaquons nous à l’installation des composants nécessaires !

A noter, je pars du principe que vous disposez d’un cluster Kubernetes fonctionnel et que celui ci tourne sous Linux. Si ce n’est pas le cas je vous propose de lire mes tutoriels sur le déploiement de cluster Kubernetes, soit avec Ansible (Kubespray) soit avec l’outil Kubeadm.

A l’heure où j’écris ces lignes, l’outil Helm est disponible à sa version 2.8.0. Vous pouvez retrouver la documentation officielle sur le Github et sur le site de Helm.

En réalité, il s’agit simplement d’une copie du binaire.

    curl -o helm.tar.gz https://kubernetes-helm.storage.googleapis.com/helm-v2.8.0-linux-amd64.tar.gz
    tar xzf helm.tar.gz
    mv linux-amd64/helm /usr/local/bin

Contexte

Dans le cas où vous ne seriez pas directement sur une des machines du cluster, il est nécessaire de disposer de kubectl et surtout d’avoir correctement configuré son « contexte ».

Dans le cas où le contexte n’est pas configuré vous aurez le message suivant :

    kubectl config current-context
        error: current-context is not set

Cependant, si vous vous mettez en SSH directement sur un serveur qui est master, cette étape est potentiellement inutile (le contexte par défaut est administrateur dans ce cas).

On vérifie qu’on arrive bien à requêter le cluster :

    kubectl cluster-info
        Kubernetes master is running at http://localhost:8080
        KubeDNS is running at http://localhost:8080/api/v1/namespaces/kube-system/services/kube-dns/proxy

Tiller

Maintenant qu’on dispose d’un client Helm ayant accès au contexte de notre cluster, on peut installer Tiller. Utiliser la commande « helm init ». Attention : Tiller sera installé dans le contexte courant, ne vous trompez pas de cluster ;-).

    helm init
        Creating /root/.helm
        Creating /root/.helm/repository
        Creating /root/.helm/repository/cache
        Creating /root/.helm/repository/local
        Creating /root/.helm/plugins
        Creating /root/.helm/starters
        Creating /root/.helm/cache/archive
        Creating /root/.helm/repository/repositories.yaml
        Adding stable repo with URL: https://kubernetes-charts.storage.googleapis.com
        Adding local repo with URL: http://127.0.0.1:8879/charts
        $HELM_HOME has been configured at /root/.helm.
        Tiller (the Helm server-side component) has been installed into your Kubernetes Cluster.
        Happy Helming!

Et maintenant, on fait quoi ?

Maintenant qu’on a installé tous les composants dont nous avions besoin (et oui déjà), on va se contenter de dans un premier temps de suivre les exemples fournis. La documentation officielle nous propose de déployer une base MySQL.

Bonne idée, voyons ce que ça donne !

La première étape qu’on nous demande de faire est de mettre à jour la liste des Charts disponibles sur le dépôt officiel :

    helm repo update #mettre à jour la liste des charts disponibles sur le store officiel
      Hang tight while we grab the latest from your chart repositories...
      ...Skip local chart repository
      ...Successfully got an update from the "stable" chart repository
      Update Complete. ⎈ Happy Helming!⎈

J’adore le petit caractère « barre de navigateur » 😉

Plus sérieusement, l’étape d’après est simplement de faire un helm install, qui va se charger de récupérer tous les YAML nécessaires pour déployer MySQL. La liste des composants Kubernetes créés apparaitra ensuite à l’écran (et vous pouvez les retrouver sur votre cluster avec un kubectl).

 

    helm install stable/mysql
      NAME:   silly-moose
      LAST DEPLOYED: Tue Dec  5 10:12:58 2017
      NAMESPACE: default
      STATUS: DEPLOYED
      RESOURCES:
      ==> v1/Secret
      NAME               TYPE    DATA  AGE
      silly-moose-mysql  Opaque  2     1m
      ==> v1/PersistentVolumeClaim
      NAME               STATUS   VOLUME  CAPACITY  ACCESS MODES  STORAGECLASS  AGE
      silly-moose-mysql  Pending  1m
      ==> v1/Service
      NAME               TYPE       CLUSTER-IP     EXTERNAL-IP  PORT(S)   AGE
      silly-moose-mysql  ClusterIP  10.233.54.164         3306/TCP  1m
      ==> v1beta1/Deployment
      NAME               DESIRED  CURRENT  UP-TO-DATE  AVAILABLE  AGE
      silly-moose-mysql  1        1        1           0          1m
      ==> v1/Pod(related)
      NAME                                READY  STATUS   RESTARTS  AGE
      silly-moose-mysql-3998799777-hk5fj  0/1    Pending  0         1m

Sans surprise on retrouve un Secret (le mot de passe de votre utilisateur), un PersistentVolumeClaim (pour stocker vos données), un Service de type ClusterIP pour accéder et un Deployment pour MySQL lui même.

A noter : par défaut, Kubernetes donne un petit nom aléatoire à nos composants pour les rendre uniques, car nous n’avons pas donné de nom en arguments.

On remarquera la délicate attention des gens qui ont écrit le Chart et qui affiche, une fois le déploiement terminé, les étapes suivantes pour vérifier que tout fonctionne et se connecter une première fois.

    NOTES:
    MySQL can be accessed via port 3306 on the following DNS name from within your cluster:
    silly-moose-mysql.default.svc.cluster.local
    To get your root password run:
        kubectl get secret --namespace default silly-moose-mysql -o jsonpath="{.data.mysql-root-password}" | base64 --decode; echo
    To connect to your database:
    1. Run an Ubuntu pod that you can use as a client:
        kubectl run -i --tty ubuntu --image=ubuntu:16.04 --restart=Never -- bash -il
    2. Install the mysql client:
        $ apt-get update && apt-get install mysql-client -y
    3. Connect using the mysql cli, then provide your password:
        $ mysql -h silly-moose-mysql -p

OK je teste alors !

Et normalement, si vous essayez, ça ne marchera pas !

Pourquoi ça ? On a bien tous les composants pour faire marcher MySQL.

Tous ?

Non ! Un irréductible gaulois résiste à l’envahisseur. Vous l’avez trouvé ?

Et oui ! La documentation nous dit juste de faire un helm install… sans nous rappeler que le PersistentVolumeClaim qui sera créé nécessite … un PersistentVolume ! Pour ceux qui n’auraient pas révisé leur terminologie Kubernetes, en gros MySQL attend qu’un disque se libère mais aucun n’est disponible.

Le Deployment se bloque donc à l’étape de Claim et y restera indéfiniment tant qu’un PV compatible n’est pas disponible.

On doit donc créer un PV. Personnellement j’ai créé un volume gluster parce que j’aime bien GlusterFS et j’ai créé le PV manquant dans Kubernetes.

    gluster volume create gluster-pv-mysql replica 3 node01:/brick/gluster-pv-mysql node02:/brick/gluster-pv-mysql node03:/brick/gluster-pv-mysql force
        volume create: gluster-pv-mysql: success: please start the volume to access data
        
    gluster volume start gluster-pv-mysql
        volume start: gluster-pv-mysql: success
    cat > gluster-pv-mysql.yaml << EOF
    apiVersion: v1
    kind: PersistentVolume
    metadata:
      name: gluster-pv-mysql
    spec:
      capacity:
        storage: 20Gi
      accessModes:
      - ReadWriteOnce
      glusterfs:
        endpoints: gluster-cluster
        path: /gluster-pv-mysql
        readOnly: false
      persistentVolumeReclaimPolicy: Delete
    EOF
    kubectl apply -f gluster-pv-mysql.yaml

A partir de là, votre Deployment devrait reprendre la main.

Facile, hein ?
Ouais ok mais moi je veux modifier le nom de ma base MySQL

Ok on est capable de déployer MySQL, super. Mais généralement on veut personnaliser les composants qu’on déploie !

C’est bien évidemment prévu par les Charts, c’est même leur but premier.

Pour savoir ce qui peut être personnalisé et qui dépendra de chaque Chart que vous utiliserez, pas le choix : il faut aller lire la documentation du Chart de MySQL (ici sur Github).

Pour vous donner un petit exemple de ce qu’on peut faire avec notre MySQL, voici quelques arguments utiles que vous pouvez personnaliser :

    helm install --name test \
      --set mysqlLRootPassword=secretpassword,mysqlUser=zwindler,mysqlPassword=supermotdepasse,mysqlDatabase=zwindlerdb \
        stable/mysql

Après déploiement, on peut retester la connexion via un container ubuntu temporaire (comme la fois d’avant), et s’assurer qu’on peut se connecter sur notre base MySQL avec notre nouvel utilisateur zwindler et son supermotdepasse !

    [root@node01 ~]# kubectl run -i --tty ubuntu --image=ubuntu:16.04 --restart=Never -- bash -il
    If you don't see a command prompt, try pressing enter.
    root@ubuntu:/#
    root@ubuntu:/# apt-get update && apt-get install mysql-client -y
    […]
    mysql -h test-mysql -u zwindler -p
    #supermotdepasse

Et on nettoie tout : supprimer un Chart

Dans le cas où vous voudriez tout nettoyer d’un coup, vous pouvez utiliser Helm pour supprimer en même temps tous les composants que vous auriez déployés via un « helm install mon-chart ».

Ici, je peux supprimer l’ensemble des composants qui ont été créés dans cet exemple « silly-moose-mysql ».

    helm delete silly-moose-mysql
    release "silly-moose-mysql" deleted


Si Microsoft en est arrivé à un tel système, c’est parce que l’on commence à comprendre l’importance du concept d’applications pilotées par les données, mais aussi que répartir ses données et ses traitements sur différents serveurs, met l’information plus proche de l’utilisateur. En quelques sortes, Microsoft entame avec Service Broker un renouveau de la micro-informatique côté serveur…

Service Broker propose donc un système de messagerie intégrée au serveur SQL : il permet d’élaborer des stratégies de communication d’information (véhiculée via le protocole http), sans jamais quitter l’univers de la base de données et cela de manière asynchrone et transactionnel, ce qui permet d’obtenir un bon lissage de la charge.

Étudions maintenant quelques un des concepts du système : Les messages sont constitués par des informations binaires encapsulant tout type de données. Des dialogues sont initiés entre les applications qui les envoient, et les services qui les consomment. Ces dialogues peuvent être routés de manière spécifique et l’information peut être cryptée. Les messages sont reçus dans l’ordre de leur expédition et sont aiguillé dans les files d’attente (QUEUE).
Ces files d’attente peuvent être à consommateurs multiples ce qui permet par exemple de paralléliser des traitements sur une batterie de serveurs.

On entre ainsi dans le domaine de la base de données répartie et cela quel que soit l’OS, la machine et la version de SQL Server 2005… En effet Microsoft a intégré Service Broker dans la version « run-time », SQL Server 2005 Express, libre et gratuite.

Afin de ne pas recevoir n’importe quoi, un service s’appuie sur des contrats qui définissent quels types de messages il consomme. Vous l’aurez sans doute compris, toute la cinématique de flux des messages est élaborée à l’aide de documents XML et les services sont basés sur le protocole SOAP. En fait les points de livraison des messages sont des « http endpoint », autrement dit des services Web dédié à Service Broker.

![Exemple](https://blog.developpez.com/sqlpro/files/2015/10/Service-Broker-SQL-Server.jpg)


## A quoi sert Service Broker ?


L’objet de Service Broker, intégré à partir de SQL Server 2005, est de fournir un outil de messagerie de base de données permettant de gérer des flux de données entre serveurs SQL de manière asynchrone, sérialisé et transactionnés.
L’utilisation de Service Broker est assez vaste et repose sur le principe des bases de données distribuées…

Au niveau politique, le but de Service Broker est de replacer le PC au centre de l’entreprise. Les serveurs ayant tendance à grossir tellement que le mot PC (Personal Computer) devient obsolète et les serveurs d’aujourd’hui ressemble de plus en plus aux mainframes d’antan.
Au niveau technique, Service Broker est constitué d’un ensemble d’outils basé sur un principe de Service HTTP et de files d’attente de message. On aura compris que Service Broker permet de véhiculer des informations entres serveurs SQL quelque soit la distance (sur la couche http d’Internet).

Quelques exemples :

    Informatique départementalisée : un serveur de base de données par services (RH, comptabilité, commercial, production…) communiquant leurs informations communes via Service Broker.
    Répartition de charge, lissage de traitements : une batterie de serveurs SQL consomment des messages et les traitent.
    Fiabilisation de système : chaque machine de production (chaîne de fabrication de vaccins humains) est doté d’un serveur SQL qui empile ses message et les envois à un serveur central pour consolidation. En cas d’indisponibilité du serveur cible, comme en cas de panne de réseau, le système continu à produire en toute indépendance.

L’aspect asynchrone se traduit par le fait que le message est placé en file d’attente, ce qui permet au programme de continuer son travail sans attendre la réponse et évite ainsi les goulets d’étranglement. En fait le message sera traité par Service Broker qui assure un véritable service de messagerie, avec la sécurité en plus !

Voyons comment cela fonctionne avec un simple petit exemple que vous pouvez reproduire chez vous…

/********************************************************************
* exemple basique du "service broker" (base de données distribuées) *
* Frédéric Brouard - SQLpro - http://www.sqlspot.com - 2009-02-12   *
*                                                                   *
* un échange de message au sein de la même base pour montrer        *
* l'aspect transactionnel et asynchrone de la chose                 *
********************************************************************/
 
/*******************************************************
-- ETAPE n°0 : création de notre base d'essais
*******************************************************/  
USE master;
GO
 
IF EXISTS (SELECT *  
           FROM   sys.databases
           WHERE  name = 'TEST_SB_1')
   DROP DATABASE TEST_SB_1;
GO
 
CREATE DATABASE TEST_SB_1;
GO
 
USE TEST_SB_1;
GO
 
/*******************************************************
-- ETAPE n°1 : mise en place des objets de travail
*******************************************************/
 
-- création des files d'attentes
CREATE QUEUE Q_1;
CREATE QUEUE Q_2;
 
-- création des services et initiation de la conversation
CREATE SERVICE SRV_1 ON QUEUE Q_1 ([DEFAULT]);
CREATE SERVICE SRV_2 ON QUEUE Q_2 ([DEFAULT]);
 
-- quelques options :
-- AUTHORIZATION owner_name :: permet de créer le service pour un autre user SQL
-- ( contract_name | [DEFAULT] [ ,...n ] ) :: permet de définir des contrats associés au service
 
 
/*********************************************
-- ETAPE n°2 : expédition
*********************************************/
-- envoie d'un message identifié par un GUID
DECLARE @UID UNIQUEIDENTIFIER;
 
BEGIN DIALOG @UID
FROM SERVICE SRV_1 TO SERVICE 'SRV_2';
 
SEND ON CONVERSATION @UID ('Bonjour monde');
-- message lancé
 
-- interrogation de la file d'attente côté reception (en fait une table d'un type particulier)
SELECT *  
FROM   Q_2;
 
-- ? Q_2 est vide... pourquoi ?
 
-- constatons que Q_1 est aussi vide
SELECT * FROM Q_1;
 
-- ou le message est-il bloqué ?
SELECT *  
FROM sys.transmission_queue;
 
-- le message est là, mais ...
SELECT transmission_status  
FROM sys.transmission_queue;
--=> Par défaut on ne peut pas transmettre en clair ! Il faut crypter
 
-- création d'une clef de cryptage pour la base  
CREATE MASTER KEY
ENCRYPTION BY PASSWORD = 'P@ssw0rd!';
 
-- envoi d'un 2eme message
DECLARE @UID UNIQUEIDENTIFIER;
 
BEGIN DIALOG @UID
FROM SERVICE SRV_1 TO SERVICE 'SRV_2';
-- quelques options :
-- LIFETIME = <durée en sec> par défaut 2 milliards de secondes (en fait maxint, soit 68 ans)
-- WITH ENCRYPTION = { ON | OFF } par défaut ON
 
SEND ON CONVERSATION @UID ('Bonjour monde 2');
-- 2eme message envoyé
 
-- pour mettre fin à la conversation
-- END CONVERSATION @UID
 
-- est-il dans la file ?
SELECT *  
FROM   Q_2;
 
/*********************************************
* ETAPE n°3 : du côté du destinataire
*********************************************/
-- voyons le message
DECLARE @MSG VARBINARY(MAX);
DECLARE @HDL UNIQUEIDENTIFIER;
 
-- lecture du message
SELECT TOP(1) @MSG = message_body, @HDL = conversation_handle
FROM   Q_2;
 
-- utilisation du message
PRINT 'Le message transmis est : ' + CAST (@MSG AS VARCHAR(MAX));
 
-- le message est toujours dans la file. Il n'a pas été "dépilé"
SELECT *  
FROM   Q_2;
 
/*********************************************
=> ETAPE n°4 : acquittement
*********************************************/
 
-- consommons le message
DECLARE @HDL UNIQUEIDENTIFIER;
 
-- lecture desctructrice
RECEIVE TOP(1) @HDL = conversation_handle
FROM    Q_2;
--=> Receive : nouvel ordre Transact SQL comparable au SELECT, mais : LECTURE UNIQUE (DESTRUCTRICE) !
-- en fait dépile le message de la pile consititué par la table Q_2 ou le place dans un statut "lu",
-- en fonction des paramètres de rétention définit lors de la création de la queue
 
-- le message n'est plus dans la file. Il a été "consommé"
SELECT *  
FROM   Q_2;
 
-- envoi de l'acquittement
SEND ON CONVERSATION @HDL ('OK : Bien reçu !');
 
-- arrêt de la conversation côté destinataire
END CONVERSATION @HDL;
 
-- Combien de messages dans Q1 ?
SELECT *  
FROM   Q_1;
 
--=> le message envoyé en retour et le message indiquant la fin du dialogue :
--   message_type_name "EndDialog" (XML schéma du Service Broker MS)
 
/*********************************************
* ETAPE n°5 : réception de l'acquittement
*********************************************/
 
-- lecture du message d'acquittement
DECLARE @MSG VARBINARY(max);
 
DECLARE @HDL UNIQUEIDENTIFIER;
 
RECEIVE TOP(1) @MSG = message_body, @HDL = conversation_handle
FROM Q_1;
-- le message est reçut et son "enveloppe" détruite
 
-- affichage du message d'acuittement côté expéditeur
PRINT 'Le message est : ' + CAST (@MSG AS VARCHAR (max));
 
-- fin de la conversation côté expéditeur
END CONVERSATION @HDL;
 
 
/*********************************************
* Le service broker est-il activé ?
*********************************************/
 
--voir l'état des bases pour  
SELECT name, service_broker_guid, is_broker_enabled
FROM   sys.databases;
 
-- modification du service broker pour la base  
ALTER DATABASE TEST_SB_1
SET disable_broker;
 
-- pour réactiver :
ALTER DATABASE TEST_SB_1
SET   enable_broker;