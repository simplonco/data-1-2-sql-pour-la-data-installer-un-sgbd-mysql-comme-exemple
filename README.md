---
title: "1.2 SQL pour la Data - Installer un SGBD (MySQL comme exemple)"
description: "Comprends ce qu'est un SGBD, installe et configure MySQL, puis écris ta première requête SQL."
show_toc: true
---

## Introduction

Une base de données sert à conserver et à organiser les informations nécessaires à ton application.  
Tu découvriras bientôt comment interagir avec ces données dans les ressources suivantes.  
Pour commencer, il te faut installer un logiciel de gestion de bases de données, appelé **SGBD (Système de Gestion de Base de Données)**.  
Dans cette ressource, nous allons installer **MySQL** en tant que SGBD, mais sache qu'il en existe d'autres comme MariaDB, PostgreSQL ou Microsoft SQL Server.  
Le principe de fonctionnement reste similaire d’un SGBD à l’autre.

---

## Objectifs

- Comprendre ce qu'est un SGBD.
- Installer et configurer MySQL.
- Écrire ta première requête SQL.

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.1 SQL pour la Data - Modéliser une base de données (Méthodologie MERISE comme exemple)"](https://simplonco.github.io/data-1-1-sql-pour-la-data-modeliser-une-base-de-donnees-methodologie-merise-comme-exemple/)

---

## Un peu de vocabulaire

### Rappel : Différence entre SQL, SGBD et MySQL

- **SQL** (Structured Query Language) est le langage standard pour interagir avec une base de données. Il est utilisé par tous les SGBD.
- Un **SGBD** est un logiciel qui gère la création, la maintenance et l'interrogation des bases de données en utilisant SQL.
- **MySQL** est **un** SGBD très répandu, initialement développé par MySQL AB et actuellement détenu par Oracle. Dans les prochaines ressources, tu vas apprendre à utiliser SQL sur MySQL, mais tu pourras aussi appliquer ces connaissances à d'autres SGBD.

Attention, chaque SGBD peut implémenter le standard SQL de façon légèrement différente. Pour les fonctionnalités de base, ces différences sont généralement minimes.
{:.alert-info}

---

## Architecture client-serveur de MySQL

MySQL fonctionne sur un modèle client-serveur :

- **Le serveur MySQL** : Il stocke les données et exécute les requêtes SQL. Il ne dispose pas d’interface graphique.
- **Le client MySQL** : C'est l'outil qui te permet d'envoyer des requêtes SQL au serveur. Il reçoit et affiche les réponses du serveur.

Le processus se décompose en deux étapes fondamentales :

1. Le client envoie une requête SQL au serveur.
2. Le serveur traite la requête et renvoie la réponse au client.

![](images/architecture-client-serveur-mysql.png)

---

## Installation de MySQL Server

Avant de continuer, assure-toi de ne pas avoir déjà installé MySQL ou un autre logiciel qui pourrait inclure un serveur MySQL. Cela pourrait créer des conflits par la suite.
{:.alert-warning}

Si MySQL n'est pas encore installé sur ta machine, choisis l'onglet correspondant à ton système d'exploitation (Ubuntu, Mac OS ou Windows) et suis les instructions ci-dessous.
{:.alert-warning}

<details markdown="1">
<summary>Ubuntu</summary>

Pour installer MySQL sur Ubuntu, ouvre un terminal et exécute les commandes suivantes :

```sh
sudo apt update
sudo apt install mysql-server
```

Une fois installé, sécurise ton installation avec :

```sh
sudo mysql_secure_installation
```

Cette commande te guidera pour configurer notamment le mot de passe de l'utilisateur root et désactiver certaines options par défaut.

**Digital Ocean - Install MySQL Ubuntu 22.04**

Ressource complète pour une installation sécurisée sur Ubuntu.

[https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-22-04](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-22-04)
{:.alert-info}

</details>

<details markdown="1">
<summary>Mac OS</summary>

**A. Télécharger MySQL Server**

Rends-toi sur la page [MySQL Downloads](https://dev.mysql.com/downloads/mysql/) pour télécharger le serveur MySQL.  
Assure-toi que « macOS » est sélectionné dans **« Select Operating System »** et choisis la version correspondant à ton système (vérifie en cliquant sur le logo Apple > **« À propos de ce Mac »**).

Clique sur **« Download »** pour obtenir l’installateur DMG.

**B. Installer MySQL Server**

Ouvre le fichier téléchargé et suis les instructions d'installation en acceptant les paramètres par défaut.  
Lors de l'installation, il te sera demandé de définir un mot de passe pour l’utilisateur **root**. **Note bien ce mot de passe** pour pouvoir te connecter ultérieurement.

Après l'installation, ouvre **Préférences Système** et lance MySQL :
- Si l'indicateur est en rouge, clique sur **Start MySQL Server**.
- Si l'indicateur est en vert, le serveur est déjà en marche.

</details>

<details markdown="1">
<summary>Windows</summary>

````stepper

# Étape 1 - Téléchargement de MySQL

Rends-toi sur [MySQL Installer](https://dev.mysql.com/downloads/installer/).  
Il est recommandé de télécharger le **second programme** proposé (la version complète de l'installeur).

L'image ci-dessous montre la version 8.0.30 de MySQL Installer. La version actuelle peut être différente, mais le processus d'installation reste similaire.
{:.alert-warning}

![](images/mysql-installer-page-telechargement.jpeg)

Télécharge et exécute le programme d'installation.

# Étape 2 - Installation de MySQL

Sélectionne l'option **Server Only** puis clique sur **Next**.  
Le programme va télécharger et installer le serveur MySQL. Clique sur **Execute** pour lancer le processus.

Après le téléchargement, continue avec **Next** et **Execute** pour finaliser l'installation.

Une fois l'installation terminée, tu devras configurer le serveur en définissant un mot de passe pour l'utilisateur **root**. **N'oublie pas ce mot de passe !**

![](images/mysql-installer-mot-de-passe-root.jpeg)

Cette étape est **très importante** : choisis un mot de passe que tu pourras facilement retenir. Pour la formation, un mot de passe simple est suffisant.
{:.alert-warning}

Après avoir défini ton mot de passe, clique sur **Next** pour finaliser l'installation.

# Étape 3 - Lancement de MySQL

Pour lancer MySQL, cherche **MySQL Command Line Client** dans le menu Démarrer de Windows.  
Sélectionne-le et saisis le mot de passe root lorsque demandé.

Pour vérifier que tout fonctionne, exécute la commande suivante dans le client :

```sql
SELECT VERSION();
```

N'oublie pas de terminer chaque commande SQL par un point-virgule (`;`).
{:.alert-info}
````

</details>

---

## Installation du client MySQL Workbench

### Pourquoi utiliser MySQL Workbench ?

Bien que la ligne de commande permette d'exécuter des requêtes SQL, elle présente certains inconvénients :

- **Lisibilité limitée** : Les résultats sont affichés en texte brut, ce qui peut rendre leur interprétation difficile pour des ensembles de données volumineux.
- **Erreurs de syntaxe** : L'absence d'assistance visuelle peut favoriser les erreurs lors de la saisie des commandes.
- **Absence de visualisation graphique** : Il n'est pas possible de voir facilement les relations entre les tables ou d'explorer la structure de la base de données.
- **Gestion manuelle des connexions** : À chaque nouvelle connexion, tu dois entrer tes identifiants manuellement.

MySQL Workbench offre une interface graphique intuitive pour :

- Écrire et exécuter des requêtes SQL avec aide à la syntaxe.
- Visualiser la structure de la base de données et les relations entre les tables.
- Gérer plus efficacement les connexions et configurations.

### Installation de MySQL Workbench

Pour installer MySQL Workbench, rends-toi sur la page [MySQL Workbench Downloads](https://dev.mysql.com/downloads/workbench/) et télécharge la version adaptée à ton système d'exploitation.  
De nombreux tutoriels en ligne sont disponibles pour t'aider dans cette installation.

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=AaISTiooIVU)
