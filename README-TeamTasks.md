# TeamTasks — Plateforme de gestion de tâches d'équipe

## 1. Présentation du projet

**TeamTasks** est une application web de gestion de tâches d'équipe, développée avec **Django** en utilisant l'approche classique **Vues + Templates** (rendu HTML côté serveur), et une base de données **SQLite**.

Contrairement à un projet basé sur une API REST, TeamTasks affiche directement des pages web complètes : formulaires, listes, boutons — l'utilisateur navigue dans un site, sans passer par un client séparé.

Ce projet a été réalisé dans le cadre d'un travail pratique sur la collaboration avec **Git et GitHub**. L'objectif principal est de mettre en place une organisation professionnelle de développement avec :

* Gestion de versions avec Git.
* Dépôt centralisé GitHub.
* Travail collaboratif avec des branches.
* Pull Requests et revue de code.
* Protection de la branche principale.
* Intégration Continue (CI) avec GitHub Actions.

---

## 2. Objectifs du projet

* Concevoir une application web backend avec Django (vues fonctions/classes + templates).
* Appliquer une stratégie de gestion de branches (Git Flow simplifié).
* Utiliser GitHub comme plateforme collaborative.
* Automatiser la vérification du code avec GitHub Actions.
* Exécuter automatiquement les tests unitaires.
* Apprendre la résolution des conflits Git.
* Mettre en place un processus professionnel de validation du code.

---

## 3. Technologies utilisées

### Backend
* Python
* Django (vues + templates — sans Django REST Framework)
* Django Forms (gestion et validation des formulaires HTML)

### Frontend
* Templates Django (HTML)
* Bootstrap 5 (mise en forme simple, via CDN)

### Base de données
* SQLite

### Gestion de versions
* Git
* GitHub

### Qualité et automatisation
* GitHub Actions
* Ruff (analyse statique du code)
* Django Unit Tests

---

## 4. Fonctionnalités principales

### Gestion des utilisateurs
* Inscription (création de compte).
* Connexion / déconnexion.
* Page de profil utilisateur.

Application Django : `accounts`

---

### Gestion des tâches
* Créer une tâche (titre, description, date d'échéance).
* Modifier une tâche existante.
* Supprimer une tâche.
* Consulter la liste des tâches (avec filtres simples).
* Marquer une tâche comme terminée.

Application Django : `tasks`

---

### Gestion des catégories
* Créer une catégorie (ex : Urgent, En cours, Terminé, Idée).
* Modifier une catégorie.
* Supprimer une catégorie.
* Associer une tâche à une catégorie.

Application Django : `categories`

---

### Collaboration (assignation & commentaires)
* Assigner une tâche à un membre de l'équipe.
* Ajouter un commentaire sur une tâche.
* Consulter l'historique des commentaires d'une tâche.

Application Django : `collaboration`

---

## 5. Architecture du projet

```
teamtasks/

│
├── accounts/
│
├── tasks/
│
├── categories/
│
├── collaboration/
│
├── config/
│
├── templates/
│   ├── base.html
│   ├── accounts/
│   ├── tasks/
│   ├── categories/
│   └── collaboration/
│
├── static/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── manage.py
│
├── requirements.txt
│
├── README.md
│
├── LICENSE
│
└── .gitignore
```

---

## 6. Organisation Git et GitHub

Le projet utilise une organisation basée sur une branche principale protégée et une branche d'intégration.

```
main 🔒
 |
develop
 |
 ├── feature/tests-ci
 ├── feature/accounts
 ├── feature/tasks
 ├── feature/categories
 └── feature/collaboration
```

---

## 7. Rôle des branches

### main
La branche `main` représente la version stable du projet.

Règles :
* Aucun push direct autorisé.
* Fusion uniquement par Pull Request.
* Validation obligatoire avant fusion.

---

### develop
La branche `develop` est utilisée pour intégrer les différentes fonctionnalités développées par les membres. Toutes les branches `feature/*` sont fusionnées vers `develop` après validation.

---

### Branches fonctionnalités

#### feature/accounts
Responsable : **Iteriteka Ange Chanciella**
Travail : Authentification, gestion des comptes utilisateurs.

#### feature/tasks
Responsable : **Irishura Darlene**
Travail : CRUD des tâches, filtrage, marquage "terminé".

#### feature/categories
Responsable : **Ezako Juste Ariel**
Travail : Gestion des catégories, association avec les tâches.

#### feature/collaboration
Responsable : **Akimana Nelly Franck**
Travail : Assignation des tâches, commentaires, historique.

#### feature/tests-ci
Responsable : **Masango Alain Blaise**
Travail : Tests unitaires, configuration GitHub Actions, analyse qualité avec Ruff, documentation du projet.

---

## 8. Workflow de collaboration

Chaque développeur suit le processus suivant :

### 1. Récupérer les dernières modifications
```bash
git checkout develop
git pull origin develop
```

### 2. Créer une branche fonctionnalité
```bash
git checkout -b feature/tasks
```

### 3. Développer la fonctionnalité
```bash
git add .
git commit -m "Add task CRUD feature"
```

### 4. Envoyer la branche
```bash
git push origin feature/tasks
```

### 5. Créer une Pull Request

```
feature branch
        |
        ↓
Code Review
        |
        ↓
GitHub Actions CI
        |
        ↓
Merge vers develop
```

---

## 9. Protection de la branche main

* Interdiction des push directs.
* Pull Request obligatoire.
* Validation par au moins un membre.
* Vérification automatique du pipeline CI avant fusion.

---

## 10. Pipeline CI avec GitHub Actions

Fichier : `.github/workflows/ci.yml`

Le pipeline se déclenche automatiquement lors de :
* Push.
* Pull Request.

### Étape 1 : Installation
```bash
pip install -r requirements.txt
```

### Étape 2 : Analyse du code (Ruff)
```bash
ruff check .
```
Vérifie : erreurs de syntaxe, problèmes de qualité, mauvaises pratiques.

### Étape 3 : Tests unitaires
```bash
python manage.py test
```

Si les tests échouent → `CI Failed` → la Pull Request est bloquée.
Si les tests réussissent → `CI Passed` → la fusion devient possible.

---

## 11. Installation du projet

### Cloner le dépôt
```bash
git clone URL_DU_DEPOT
```

### Créer l'environnement virtuel
```bash
python -m venv venv
```

### Activer l'environnement virtuel
Windows :
```bash
venv\Scripts\activate
```
Linux/Mac :
```bash
source venv/bin/activate
```

### Installer les dépendances
```bash
pip install -r requirements.txt
```

### Appliquer les migrations
```bash
python manage.py migrate
```

### Lancer le serveur
```bash
python manage.py runserver
```

Le site est ensuite accessible à l'adresse : `http://127.0.0.1:8000/`

---

## 12. Tests

Lancer les tests :
```bash
python manage.py test
```

Les tests permettent de vérifier :
* Authentification.
* Création/modification/suppression des tâches.
* Gestion des catégories.
* Assignation et commentaires.

---

## 13. Démonstration attendue

1. Une Pull Request créée.
2. Une erreur volontaire dans le code.
3. L'échec du pipeline CI.
4. Le blocage automatique de la fusion.
5. La correction du problème.
6. Le succès du pipeline CI.
7. La validation par un membre.
8. La fusion finale.

---

## 14. Membres de l'équipe

| Nom | Responsabilité |
|---|---|
| Masango Alain Blaise | Tests, CI/CD, documentation |
| Iteriteka Ange Chanciella | Authentification |
| Irishura Darlene | Gestion des tâches |
| Akimana Nelly Franck | Collaboration (assignation, commentaires) |
| Ezako Juste Ariel | Gestion des catégories |

---

## 15. Licence

Ce projet utilise la licence Open Source MIT.
