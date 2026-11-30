Lien Canva : https://www.canva.com/design/DAG-BT3pqfk/cWNQtgzT0phBE7GsUT2sNQ/view?utm_content=DAG-BT3pqfk&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hc5dd1189f1

# 1/Introduction
Ce rapport constitue le document  rendant compte de l’ensemble du travail accompli par notre équipe dans le cadre du projet de développement d’une application de messagerie instantanée. Il reflète fidèlement les choix techniques, les décisions d’architecture, les fonctionnalités implémentées et les étapes de développement réalisées jusqu’à la date de rendu. Bien que certaines fonctionnalités du cahier des charges restent à finaliser, ce document trace de manière exhaustive l’avancement concret du projet, les compétences mobilisées et les bases solides établies pour une éventuelle poursuite. Il ne s’agit ni d’un prototype conceptuel, ni d’un simple rapport d’intention, mais bien du relevé technique et méthodologique du travail effectué.
# 2/ Contexte du projet
Dans le cadre de notre formation en Réseaux & Télécommunications, ce projet vise à mettre en œuvre des compétences en : développement full-stack, protocoles de communication asynchrone, sécurité des sessions utilisateur, modélisation de bases de données.
L’application s’inspire des messageries grand public, mais reste centrée sur les fondamentaux pédagogiques.
# 3/ Objectifs fixés (Cahier des charges)
Version 1 (V1) – Obligatoire
Page d’accueil après authentification
Recherche d’utilisateurs et envoi de demandes d’amis
Accès à la liste des conversations
Création de nouvelles discussions privées (liste d’amis)
Envoi/réception de messages en temps réel
Notification visuelle (badge) pour les messages non lus
# 4/ Stack technique retenue
Le projet repose entièrement sur Python et un ensemble de bibliothèques Flask complémentaires, comme indiqué dans le fichier requirements.txt :

Flask, Flask-SocketIO, Flask-SQLAlchemy, Flask-Login, eventlet

Cette stack a été choisie pour sa simplicité, sa modularité et sa capacité à couvrir tous les besoins du cahier des charges avec un minimum de dépendances externes.
# 5/ Architecture du système
Le site web est sur la base d’un script Python serveur.py (le serveur) qui va communiquer en permanence avec les codes HTML présents dans le répertoire templates (le client) , mais aussi stocker l’ensemble des informations des comptes et discussions de chaque utilisateur sur la base de données, suivant le modèle de base de données models.py.

Nous pouvons commencer par ce qui va être affiché au client : les fichiers HTML. Ceux-ci vont s’occuper de récupérer les informations et de changer des items dynamiquement via les échanges avec le code du serveur que nous verrons plus tard.

Nous avons trois fichiers dans le répertoire templates :

`login.html` : c’est la première page ouverte par un utilisateur, celle de connexion au site web. L’utilisateur doit entrer son pseudonyme et son mot de passe. Si l'utilisateur n’a pas créé de compte, il peut, en dessous de ce formulaire de connexion, cliquer sur le lien “S’inscrire” menant à la page suivante.

`register.html` : cette page permet la création d’un compte avec un pseudonyme et un mot de passe via un formulaire. Si l’utilisateur possède déjà un compte, il a la possibilité de retourner sur la page de connexion avec le lien “Se connecter”.

`chat.html` : c’est la page d'accueil du site, la page principale. Elle n’est accessible qu’en étant connecté avec un compte. Sur celle-ci, nous avons une barre latérale à gauche de l’écran qui va permettre à l’utilisateur d’ajouter des amis en fonction de leur pseudo, d'avoir accès à l’ensemble des discussions avec ses amis, de créer des groupes de discussion et d'y avoir accès, et enfin la possibilité de se déconnecter. Ensuite, sur la partie droite de l’écran, c’est ici que va être affiché le fil de discussion de l'ami ou du groupe sélectionné avec, en bas de celui-ci, la barre de saisie permettant l’envoi des messages sur la discussion sélectionnée.

Nous avons présenté les codes affichés sur le navigateur, côté client, mais ceux-ci ne peuvent pas fonctionner sans le cerveau qu’est le serveur et ses codes d'automatisation et de traitement des informations.

Nous avons un premier code, celui du modèle de la base de données : models.py. Ce code va, grâce à Flask et son module SQLAlchemy, permettre d’utiliser Python et notamment les objets afin de les transformer en format de base de données lisible qui sera contenu dans le fichier database.db du répertoire instance.

Enfin, il y a le code principal s’occupant de coordonner toutes les pages du site web avec les informations reçues du navigateur : serveur.py. Ce code importe de nombreux modules de Flask tels que les sockets (outils d’écoute), un gestionnaire de connexion, etc. Le script va principalement s’occuper de gérer les requêtes HTML reçues par le navigateur ou encore mettre en écoute, envoyer des données du/au navigateur et ainsi, coordonner les routes URL.
# 6/ Travaux accomplis 
Le développement de l’application s’est déroulé en plusieurs phases structurées, chacune correspondant à un volet essentiel du cahier des charges.

Nous avons tout d’abord procédé à l’initialisation du projet : création du dépôt Git partagé, définition de l’arborescence des fichiers, et mise en place de scripts d’installation (“install_linux.sh”, “install_windows.bat”) ainsi que de lancement (“lancer_app_linux.sh”, “lancer_app_windows.bat”) pour faciliter la prise en main sur différents systèmes d’exploitation.

La modélisation de la base de données a constitué une étape fondamentale. À l’aide de Flask-SQLAlchemy, nous avons conçu un schéma relationnel comprenant quatre entités principales :  
- User (gestion des comptes),  
- Friendship (relations entre utilisateurs), 
- Message (contenu et métadonnées des échanges),  
- Group Members (relations lié aux groupes),
- Group (gestion des groupes)
Ce modèle assure la cohérence des données et permet une gestion efficace des interactions entre utilisateurs sur notre application.

L’implémentation du serveur a ensuite été menée via le fichier `serveur.py`. Celui-ci centralise l’ensemble de la logique applicative :  
- gestion des sessions utilisateur grâce à Flask-Login,  
- définition des routes HTTP (connexion, inscription, accès au chat),  
- mise en œuvre de WebSockets via Flask-SocketIO pour permettre une communication bidirectionnelle en temps réel.

Parallèlement, le développement de l’interface utilisateur a abouti à trois templates HTML :  
- login.html et register.html pour l’authentification et l’inscription,  
- chat.html comme interface principale, dotée d’une barre latérale dynamique affichant la liste des amis et des conversations, et d’une zone centrale pour visualiser et envoyer des messages.  
L’interface est entièrement responsive et mise à jour sans rechargement de page grâce aux sockets.

L’intégration des notifications a permis d’améliorer l’expérience utilisateur : un badge visuel apparaît à côté des conversations contenant des messages non lus, offrant une indication claire et intuitive de l’activité en cours.

Enfin, une phase rigoureuse de tests et de débogage a validé l’ensemble des flux :  
- correction de bugs liés à la persistance des sessions après rechargement,  
- synchronisation fiable des messages via les sockets,  
- vérification du bon fonctionnement de l’envoi/acceptation de demandes d’amis,  
- affichage immédiat des messages côté destinataire.
# 7/ Fonctionnalités implémentées
Les fonctionnalités suivantes, correspondant aux Versions 1 et 2 du cahier des charges, sont pleinement opérationnelles :

***Authentification et gestion de session***

Inscription avec pseudonyme et mot de passe.
Connexion sécurisée via Flask-Login.
Déconnexion propre avec vidage de la session.

***Gestion des amis***

Demande d’amis par pseudo.
Affichage dynamique de la liste des amis dans la barre latérale.

***Messagerie en temps réel***

Création automatique de conversations privées entre amis.
Envoi et réception instantanés de messages via WebSocket (Socket.IO).
Affichage de l’historique complet lors de la sélection d’une conversation.
Notifications visuelles (badge rouge) pour les messages non lus.

***Interface utilisateur***

Design clair et intuitif.
Mise à jour dynamique sans rechargement de page.
Messages envoyés affichés immédiatement côté destinataire.

Gestion des groupes:
Création de groupes à partir de la barre latérale en cochant les amis (49 maximum)
Accès aux discussions de groupe de manière dynamique sous la création de groupe
# 8/ Conclusion
Ce projet SAE 302 a permis à notre équipe de concrétiser, de manière collaborative et rigoureuse, une application communicante complète, alliant développement full-stack, modélisation de données, protocoles réseau et expérience utilisateur.

L’architecture choisie légère, modulaire et entièrement basée sur Python/Flask  s’est révélée adaptée aux objectifs pédagogiques et suffisamment souple pour évoluer. Toutes les fonctionnalités des Versions 1 et 2 sont implémentées, testées et fonctionnelles, ce qui constitue une base solide pour toute évolution future.

Au-delà du code, ce travail a développé nos compétences en organisation, résolution de problèmes techniques, et documentation  des qualités essentielles dans le domaine des réseaux et des télécommunications.
