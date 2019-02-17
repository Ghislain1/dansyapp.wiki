# SERVICE BROCKER

Les systèmes de messageries informatiques asynchrones permettent de réaliser des applications collaboratives et réparties. Basées sur une logique applicative, elles permettent de résoudre du même coup certains problèmes tels que la possibilité d’alerter lorsqu’il y a défaillance de la chaîne de traitement. Qu’en est-il côté bases de données ? Réponse Microsoft : Service broker…

L’architecture SOA (Service Oriented Architecture) a vue se réaliser de nombreux services communiquant des données entre différentes applications. Pour autant est-il toujours approprié de remonter à l’application pour communiquer des informations de base à base ? La réponse est non et le recours à SODA (Service Oriented Database Architecture) devrait être la norme !
SQL Server répond à la logique SODA en fournissant les moyens d’une telle architecture via Service Broker…

Service Broker est un système de messagerie asynchrone permettant de développer des applications SQL Server 2005 en répartissant ses données et les traitements associés sur différentes bases dans différents serveurs, quel que soit la distance entre les serveurs (Internet).

Si Microsoft en est arrivé à un tel système, c’est parce que l’on commence à comprendre l’importance du concept d’applications pilotées par les données, mais aussi que répartir ses données et ses traitements sur différents serveurs, met l’information plus proche de l’utilisateur. En quelques sortes, Microsoft entame avec Service Broker un renouveau de la micro-informatique côté serveur…

Service Broker propose donc un système de messagerie intégrée au serveur SQL : il permet d’élaborer des stratégies de communication d’information (véhiculée via le protocole http), sans jamais quitter l’univers de la base de données et cela de manière asynchrone et transactionnel, ce qui permet d’obtenir un bon lissage de la charge.

Étudions maintenant quelques un des concepts du système : Les messages sont constitués par des informations binaires encapsulant tout type de données. Des dialogues sont initiés entre les applications qui les envoient, et les services qui les consomment. Ces dialogues peuvent être routés de manière spécifique et l’information peut être cryptée. Les messages sont reçus dans l’ordre de leur expédition et sont aiguillé dans les files d’attente (QUEUE).
Ces files d’attente peuvent être à consommateurs multiples ce qui permet par exemple de paralléliser des traitements sur une batterie de serveurs.

On entre ainsi dans le domaine de la base de données répartie et cela quel que soit l’OS, la machine et la version de SQL Server 2005… En effet Microsoft a intégré Service Broker dans la version « run-time », SQL Server 2005 Express, libre et gratuite.

Afin de ne pas recevoir n’importe quoi, un service s’appuie sur des contrats qui définissent quels types de messages il consomme. Vous l’aurez sans doute compris, toute la cinématique de flux des messages est élaborée à l’aide de documents XML et les services sont basés sur le protocole SOAP. En fait les points de livraison des messages sont des « http endpoint », autrement dit des services Web dédié à Service Broker.

![Exemple](https://blog.developpez.com/sqlpro/files/2015/10/Service-Broker-SQL-Server.jpg)


**A quoi sert Service Broker ?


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