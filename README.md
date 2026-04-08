# 🕵️‍♂️ Criminal Investigation Tracker

Une application web CRUD immersive pour la gestion des enquêtes criminelles, développée en **Swift 6.2** avec le framework **Hummingbird 2** et **SQLite**.

## description du Projet

Cette application permet aux enquêteurs de centraliser et de suivre l'évolution des affaires criminelles. Elle offre une interface de type "Bureau d'enquêteur" (Dark Mode) pour une immersion totale. L'utilisateur peut créer des dossiers, les modifier, les supprimer, et effectuer des recherches avancées par titre, enquêteur ou personnes impliquées.

##  Fonctionnalités

- **Tableau de Bord Immersif** : Vue d'ensemble de toutes les enquêtes avec badges de statut colorés.
- **CRUD Complet** :
  - **Créer** : Ouverture de nouveaux dossiers d'enquête.
  - **Lire** : Consultation des détails complets de chaque affaire.
  - **Mettre à jour** : Modification des informations (statut, enquêteur, description).
  - **Supprimer** : Archivage définitif (suppression) des dossiers.
- **Moteur de Recherche** : Recherche dynamique par titre, enquêteur ou suspects.
- **Filtrage par Statut** : Filtres rapides pour afficher les enquêtes "En cours", "Résolues" ou "Classées sans suite".
- **Interface Responsive** : Optimisée pour tous les écrans grâce à Pico CSS.

##  Architecture Technique

L'application repose sur 4 fichiers principaux :
1. `Models.swift` : Définit la structure `CriminalCase` (7 champs) et l'énumération `CaseStatus`.
2. `Database.swift` : Gère la persistance SQLite avec des expressions typées.
3. `main.swift` : Configure le serveur Hummingbird et définit les routes (7 routes implémentées).
4. `Views.swift` : Génère l'interface HTML dynamique avec un style personnalisé.

## 🛣️ Routes Exposées

| Méthode | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Page d'accueil (Liste + Recherche + Filtres) |
| `GET` | `/add` | Formulaire d'ouverture de dossier |
| `GET` | `/case/:id` | Détails et modification d'une affaire |
| `POST` | `/add` | Action de création d'une affaire |
| `POST` | `/update/:id` | Action de mise à jour d'une affaire |
| `POST` | `/delete/:id` | Action de suppression d'une affaire |
| `POST` | `/search` | (Géré via GET sur `/` pour la simplicité de navigation) |

##  Installation et Exécution

Dans l'environnement GitHub Codespaces :
1. Exécutez `./build.sh` pour compiler le projet.
2. Exécutez `./run.sh` pour lancer le serveur.
3. Accédez à l'application sur le port `8080`.

---
*Projet réalisé dans le cadre du cours de développement iOS 2026 - Université Paris 8.*
