# FOAD 06/02 – Base de données & CRUD  
## Projet NovaTech

## Contexte
Le site vitrine **NovaTech** évolue.  
Une interface interne est mise en place afin d’administrer les services proposés.

## Description
Projet Symfony permettant la gestion des services via un **CRUD** connecté à une base de données.

## Fonctionnalités
- Ajouter un service
- Consulter la liste des services
- Modifier un service
- Supprimer un service

## Configuration de la base de données
Créer et configurer votre base de données dans le fichier :

.env.local
Exemple :
DATABASE_URL="mysql://user:password@127.0.0.1:3306/novatech

## Installation
Installer ou mettre à jour les dépendances :
```bash
composer update

Créer la base de données :
php bin/console doctrine:database:create

Exécuter les migrations :
php bin/console doctrine:migrations:migrate

Lancement du projet
Démarrer le serveur Symfony :
symfony server:start

Projet réalisé dans le cadre d’un travail pratique (FOAD).


