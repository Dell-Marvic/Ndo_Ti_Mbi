# Ndo Ti Mbi

## Description
Ndo Ti Mbi est une plateforme immobilière permettant aux utilisateurs de publier et de rechercher des biens immobiliers (appartements, terrains, maisons, boutiques) à vendre ou à louer. L'application facilite la mise en relation entre les propriétaires et les potentiels acheteurs/locataires.

## Technologies Utilisées

### Backend
- Java 
- Spring Boot
- MySQL (Base de données)

### Frontend
- JavaScript
- React.js
- Vite.js

## Fonctionnalités Principales

### Gestion des Utilisateurs
- Création de compte utilisateur
- Système de connexion sécurisé
- Système de récupération de mot de passe
- Modification des informations du profil

### Gestion des Annonces
- Publication d'annonces immobilières (maisons, terrains, boutiques)
- Catégorisation des biens (vente/location)
- Système de messagerie entre acheteurs et vendeurs
- Gestion des photos et descriptions des biens

### Administration
- Interface d'administration dédiée
- Gestion des comptes utilisateurs
  - Suppression de comptes
  - Bannissement d'utilisateurs
  - Désactivation temporaire de comptes
- Modération des annonces

## Installation

### Prérequis
- Java JDK 17 ou supérieur
- Node.js et npm
- MySQL

### Backend
1. Cloner le repository
```bash
git clone [url-du-repo]
```

2. Configuration de la base de données
- Créer une base de données MySQL
- Modifier le fichier `src/main/resources/application.properties` avec vos paramètres

3. Lancer le serveur
```bash
./gradlew bootRun
```

### Frontend
1. Naviguer vers le dossier frontend
```bash
cd frontend
```

2. Installer les dépendances
```bash
npm install
```

3. Lancer l'application
```bash
npm run dev
```

## Structure du Projet
```
ndo_ti_mbi/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   └── build.gradle

frontend/
    ├── src/
    ├── public/
    └── package.json
```

## Configuration
- Backend : `application.properties` pour la configuration de la base de données et des paramètres du serveur
- Frontend : `.env` pour les variables d'environnement

## Licence
[À définir]