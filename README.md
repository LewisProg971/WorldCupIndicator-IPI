# 🏆 World Cup Indicator (API REST)

**World Cup Indicator** est une API RESTful robuste développée sous Spring Boot. Elle permet de gérer un système complet de pronostics sportifs pour la Coupe du Monde, incluant la gestion des utilisateurs, des matchs, des ligues privées et un calcul automatisé des classements basé sur un moteur de points métier.

## 🚀 Fonctionnalités Principales

* **Gestion des Utilisateurs :** Inscription des supporters.
* **Calendrier des Matchs :** Consultation des rencontres à venir et terminées.
* **Système de Pronostics :** Prise de paris (verrouillée automatiquement dès le coup d'envoi du match pour éviter la triche).
* **Ligues Privées :** Création de vestiaires privés avec génération de code VIP pour inviter des amis.
* **Moteur de Points Automatisé :** Déclenchement automatique du calcul des points lors de la saisie du score final par un administrateur.
* **Classements :** Génération de classements globaux et filtrés par ligue.

## 🛠️ Stack Technique

* **Langage :** Java 21
* **Framework :** Spring Boot 3.2.x (Spring Web, Spring Data JPA)
* **Base de données (Local) :** H2 Database (In-Memory)
* **Base de données (Production) :** PostgreSQL / SQL Server (AWS RDS) - *En cours de déploiement*
* **Build Tool :** Maven
* **Outils complémentaires :** Lombok, Postman (pour les tests API)

## 📐 Règles Métier : Le Moteur de Points

Le barème de points est calculé automatiquement lors de la clôture d'un match :
* **Score Exact (150 pts) :** L'utilisateur a trouvé le score parfait (100 pts de bonne issue + 50 pts de bonus).
* **Bonne Issue (100 pts) :** L'utilisateur a trouvé le bon vainqueur ou le match nul, mais pas le score exact.
* **Échec (0 pt) :** Mauvaise prédiction.

## ⚙️ Installation et Lancement (Environnement Local)

### Prérequis
* JDK 21 installé.
* Maven installé.
* Un IDE (IntelliJ IDEA, VS Code, Eclipse).

### Étapes de lancement

1. Clonez le dépôt Git :
   ```bash
   git clone [https://github.com/votre-pseudo/worldCupIndicator.git](https://github.com/votre-pseudo/worldCupIndicator.git)

### Accédez au répertoire du projet :

``` Bash
cd WorldCupIndicator 
```

### Compilez et lancez l'application avec Maven :

Bash
mvn spring-boot:run
L'API sera accessible sur http://localhost:8080.

(Note : En mode local, la base de données H2 est recréée à chaque lancement).

📖 Documentation de l'API (Endpoints)
⚠️ Authentification Simplifiée (Local) : Pour simuler la connexion d'un utilisateur sans JWT, la plupart des routes nécessitent de passer l'ID de l'utilisateur dans les Headers de la requête HTTP via la clé X-User-Id.

👤 Utilisateurs
POST /api/utilisateurs/inscription : Créer un nouveau joueur.

⚽ Matchs
GET /api/matchs : Lister tous les matchs (Filtre optionnel ?statut=A_VENIR ou TERMINE).

PUT /api/matchs/{id}/score : (Admin) Saisir le score final et déclencher le calcul des points.

POST /api/matchs/creer-test : (Dev) Créer un match manuellement pour les tests.

🔮 Pronostics
POST /api/pronostics : Enregistrer un pari (nécessite le header X-User-Id).

GET /api/pronostics/mes-pronostics : Historique des paris du joueur (nécessite le header X-User-Id).

🛡️ Ligues Privées
POST /api/ligues : Créer une nouvelle ligue (Génère un code VIP, nécessite X-User-Id).

POST /api/ligues/rejoindre?codeSecret=XXXXXX : Rejoindre une ligue existante (nécessite X-User-Id).

GET /api/ligues/mes-ligues : Lister les ligues du joueur (nécessite X-User-Id).

🏆 Classements
GET /api/classements/general : Afficher le classement mondial complet.

GET /api/classements/ligue/{id} : Afficher le classement spécifique à une ligue.

☁️ Déploiement (Phase 2 - À venir)
L'application est configurée pour être déployée sur l'infrastructure Amazon Web Services (AWS) :

Hébergement de l'application sur une instance EC2.

Persistance des données sur une base relationnelle RDS.