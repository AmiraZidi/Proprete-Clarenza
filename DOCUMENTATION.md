# 🧼 Propreté Clarenza — Documentation Technique Complète

> Documentation technique détaillée de la plateforme web de gestion et de vitrine de **Propreté Clarenza**. Ce document décrit l'architecture système, les flux de données, la structure frontend, la conception backend, les schémas de base de données, la sécurité et le déploiement.

---

## 📑 Table des Matières

1. [Vue d'Ensemble du Projet](#1-vue-densemble-du-projet)
2. [Architecture Globale du Système](#2-architecture-globale-du-système)
3. [Architecture Frontend (Client)](#3-architecture-frontend-client)
   - [Technologies & Dépendances](#technologies--dépendances-frontend)
   - [Arborescence & Structure Modulaire](#arborescence--structure-modulaire-frontend)
   - [Diagramme de Flux des Composants React](#diagramme-de-flux-des-composants-react)
   - [Sécurité Frontend & Garde de Route](#sécurité-frontend--garde-de-route)
   - [Couche d'Accès aux Données (Axios)](#couche-daccès-aux-données-axios)
4. [Architecture Backend (Serveur)](#4-architecture-backend-serveur)
   - [Technologies & Dépendances](#technologies--dépendances-backend)
   - [Cycle de Vie d'une Requête (Pipeline Express)](#cycle-de-vie-dune-requête-pipeline-express)
   - [Schéma Relationnel & Modèles Mongoose (ERD)](#schéma-relationnel--modèles-mongoose-erd)
   - [Gestion Serverless de la Connexion MongoDB](#gestion-serverless-de-la-connexion-mongodb)
   - [Système d'Envoi d'Emails (Nodemailer)](#système-denvoi-demails-nodemailer)
   - [Système d'Upload Cloud (Multer & Cloudinary)](#système-dupload-cloud-multer--cloudinary)
5. [Diagrammes de Séquence des Flux Métier](#5-diagrammes-de-séquence-des-flux-métier)
   - [Flux 1 : Soumission et Traitement d'un Devis](#flux-1--soumission-et-traitement-dun-devis)
   - [Flux 2 : Authentification Admin et Accès Sécurisé](#flux-2--authentification-admin-et-accès-sécurisé)
   - [Flux 3 : Réception et Réponse à un Message de Contact](#flux-3--réception-et-réponse-à-un-message-de-contact)
6. [Spécification Complète des API REST](#6-spécification-complète-des-api-rest)
7. [Sécurité & Bonnes Pratiques](#7-sécurité--bonnes-pratiques)
8. [Déploiement & Configuration de Production](#8-déploiement--configuration-de-production)

---

## 1. Vue d'Ensemble du Projet

**Propreté Clarenza** est une solution web complète pour une entreprise de nettoyage professionnel basée au Canada (Québec). La plateforme remplit un double rôle :
1. **Portail Public / Vitrine Commerciale** : Présentation des prestations (résidentiel, commercial, fin de chantier), calculateur interactif de devis en ligne (selon surface en pi²/m² et fréquence), comparateur visuel avant/après intervention, formulaires de devis et de contact réactifs.
2. **Espace d'Administration Sécurisé** : Tableau de bord privé permettant au dirigeant (M. Aldemiro) de visualiser les indicateurs clés en temps réel, gérer et filtrer les demandes de devis, répondre aux clients par email avec mise à jour automatique des statuts, et gérer les messages de contact et les services.

---

## 2. Architecture Globale du Système

L'application repose sur une architecture client-serveur découplée (Single Page Application + API REST Stateless), optimisée pour le déploiement serverless sur **Vercel** et la persistance sur **MongoDB Atlas**.

```mermaid
flowchart TB
    subgraph Clients["Navigateurs & Terminaux Utilisateurs"]
        User["Visiteur / Client Public"]
        AdminUser["Administrateur (M. Aldemiro)"]
    end

    subgraph CDN["Réseau Vercel Edge / CDN"]
        FrontVercel["Frontend SPA (React 19 + Vite 8)<br/>propreteclarenza.ca"]
    end

    subgraph BackendCluster["API REST Serverless (Node.js / Express 5)"]
        APIRoute["Point d'entrée Serverless : server.js"]
        AuthMW["Middleware : auth.js (JWT)"]
        DBCache["Gestionnaire de Connexion DB Cachée"]
        Controllers["Contrôleurs Métier<br/>(Auth, Demandes, Contacts, Services, Dashboard)"]
    end

    subgraph ExternalServices["Services Tiers & Persistance"]
        MongoAtlas[("Base de Données MongoDB Atlas")]
        SMTPMail["Serveur SMTP (Gmail TLS / SSL)"]
        CloudinaryAPI["Stockage Médias Cloudinary"]
    end

    User -->|"HTTPS (Pages Publiques, Devis, Contact)"| FrontVercel
    AdminUser -->|"HTTPS (Espace /pclarenzaadmin & /admindash)"| FrontVercel

    FrontVercel -->|"Requêtes API REST (JSON + JWT Bearer)"| APIRoute
    APIRoute --> AuthMW
    APIRoute --> DBCache
    DBCache --> MongoAtlas
    AuthMW --> Controllers
    Controllers -->|"Lecture / Écriture des Collections"| MongoAtlas
    Controllers -->|"Envoi de Confirmations & Réponses Devis"| SMTPMail
    Controllers -->|"Upload Pièces Jointes / CV"| CloudinaryAPI
```

---

## 3. Architecture Frontend (Client)

### Technologies & Dépendances Frontend

| Technologie | Rôle | Version |
| :--- | :--- | :--- |
| **React** | Bibliothèque UI déclarative basée sur les composants | `^19.2.8` |
| **Vite** | Bundler et serveur de développement ultra-rapide | `^8.2.0` |
| **Tailwind CSS** | Framework CSS utilitaire (compilateur Vite natif) | `^4.3.3` |
| **React Router DOM** | Routage déclaratif côté client | `^7.18.2` |
| **Axios** | Client HTTP avec gestion d'intercepteurs de requêtes/réponses | `^1.19.0` |
| **React Hot Toast** | Système de notifications toast réactives | `^2.6.0` |
| **Framer Motion** | Animations fluides et transitions d'interface | `^12.43.0` |
| **React Icons** | Icônes vectorielles (FontAwesome, HeroIcons) | `^5.7.0` |

---

### Arborescence & Structure Modulaire Frontend

```
client/
├── public/                     # Fichiers statiques servis à la racine
│   ├── Logo.jpeg               # Logo officiel Propreté Clarenza
│   ├── robots.txt              # Règles d'indexation SEO
│   └── sitemap.xml             # Plan du site pour moteurs de recherche
├── src/
│   ├── assets/                 # Images, photos d'interventions, illustrations
│   ├── components/             # Composants réutilisables d'interface
│   │   ├── Navbar.jsx          # Barre de navigation responsive avec menu mobile
│   │   ├── Footer.jsx          # Pied de page riche avec horaires et mentions
│   │   ├── FloatingContact.jsx # Bouton d'action flottant d'appel/contact immédiat
│   │   ├── QuoteEstimator.jsx  # Calculateur interactif de devis (surface & fréquence)
│   │   ├── BeforeAfterSlider.jsx # Curseur interactif Avant / Après
│   │   └── Testimonials.jsx    # Section des avis clients vérifiés
│   ├── pages/                  # Vues complètes routées
│   │   ├── Accueil.jsx         # Vitrine principale et présentation globale
│   │   ├── Services.jsx        # Catalogue détaillé avec filtres et modale
│   │   ├── Devis.jsx           # Formulaire de devis avec intégration de l'estimateur
│   │   ├── Contact.jsx         # Coordonnées complètes et formulaire de message
│   │   ├── Login.jsx           # Authentification sécurisée de l'administrateur
│   │   ├── AdminDashboard.jsx  # Tableau de bord complet de gestion
│   │   └── Construction.jsx    # Page de maintenance (mode travaux)
│   ├── services/
│   │   └── api.js              # Instance Axios centralisée, intercepteurs JWT & endpoints
│   ├── App.jsx                 # Registre des routes, garde ProtectedAdminRoute, Toaster
│   ├── App.css                 # Styles personnalisés et animations d'arrière-plan
│   ├── index.css               # Import Tailwind CSS et typographie de base
│   └── main.jsx                # Point d'entrée de montage React DOM
├── index.html                  # Gabarit HTML avec balises SEO et méta-données
├── package.json                # Dépendances et scripts de build
├── vite.config.js              # Configuration Vite avec plugin React et Tailwind
└── vercel.json                 # Règle de réécriture SPA pour le routage HTML5
```

---

### Diagramme de Flux des Composants React

```mermaid
graph TD
    App["App.jsx (Router & Toaster)"]
    Navbar["Navbar.jsx"]
    Footer["Footer.jsx"]
    FloatingContact["FloatingContact.jsx"]

    App --> Navbar
    App --> MainRoutes["Routes Principales"]
    App --> Footer
    App --> FloatingContact

    subgraph PagesPubliques["Pages Publiques"]
        Accueil["Accueil.jsx"]
        ServicesPage["Services.jsx"]
        DevisPage["Devis.jsx"]
        ContactPage["Contact.jsx"]
        Login["Login.jsx (/pclarenzaadmin)"]
    end

    subgraph PagesProtegees["Espace Protégé"]
        Guard["ProtectedAdminRoute"]
        Dashboard["AdminDashboard.jsx (/admindash)"]
    end

    MainRoutes --> Accueil
    MainRoutes --> ServicesPage
    MainRoutes --> DevisPage
    MainRoutes --> ContactPage
    MainRoutes --> Login
    MainRoutes --> Guard
    Guard -->|"Session Valide"| Dashboard
    Guard -->|"Session Invalide"| Login

    subgraph ComposantsReutilisables["Composants Intégrés"]
        Estimator["QuoteEstimator.jsx"]
        Slider["BeforeAfterSlider.jsx"]
        TestimonialsComp["Testimonials.jsx"]
        DemandeModal["DemandeModal (Admin)"]
        ContactModal["ContactModal (Admin)"]
    end

    Accueil --> Estimator
    Accueil --> Slider
    Accueil --> TestimonialsComp
    DevisPage --> Estimator
    Dashboard --> DemandeModal
    Dashboard --> ContactModal
```

---

### Sécurité Frontend & Garde de Route

L'accès au tableau de bord administrateur (`/admindash`) est protégé par le composant `ProtectedAdminRoute` dans `client/src/App.jsx` :

1. **Vérification Locale** : Contrôle de la présence d'un jeton dans le `localStorage` sous la clé `clarenza_token`.
2. **Validation Serveur** : Appel asynchrone à l'endpoint `/api/auth/verify`.
3. **États du Garde** :
   - `checking` : Affichage d'un indicateur de chargement propre ("Vérification de la session...").
   - `ok` : Rendu du composant enfant `AdminDashboard`.
   - `denied` : Redirection automatique vers la route de connexion `/pclarenzaadmin`.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrateur
    participant Router as React Router
    participant Guard as ProtectedAdminRoute
    participant LocalStorage as Stockage Local
    participant API as /api/auth/verify
    participant Dashboard as AdminDashboard

    Admin->>Router: Accède à /admindash
    Router->>Guard: Active le garde de route
    Guard->>LocalStorage: getItem("clarenza_token")
    alt Aucun jeton trouvé
        LocalStorage-->>Guard: null
        Guard-->>Router: Redirection vers /pclarenzaadmin
    else Jeton présent
        LocalStorage-->>Guard: "Bearer eyJhbGciOi..."
        Guard->>API: GET /api/auth/verify (Header Authorization)
        alt Jeton valide & Admin existant
            API-->>Guard: { authenticated: true, admin: {...} }
            Guard->>Dashboard: Rendu autorisé de l'interface
        else Jeton expiré ou invalide
            API-->>Guard: { authenticated: false }
            Guard-->>Router: Redirection vers /pclarenzaadmin
        end
    end
```

---

### Couche d'Accès aux Données (Axios)

Le fichier `client/src/services/api.js` centralise toutes les requêtes HTTP avec deux intercepteurs fondamentaux :

1. **Intercepteur de Requête (Request Interceptor)** :
   - Inspecte le `localStorage` à chaque appel.
   - Injecte dynamiquement l'en-tête `Authorization: Bearer <token>` si un jeton est présent.
2. **Intercepteur de Réponse (Response Interceptor 401)** :
   - Capture toute réponse avec le code HTTP `401 Unauthorized`.
   - Supprime le jeton obsolète du `localStorage`.
   - Redirige automatiquement l'utilisateur vers la mire de connexion `/pclarenzaadmin` (s'il n'y est pas déjà).

---

## 4. Architecture Backend (Serveur)

### Technologies & Dépendances Backend

| Dépendance | Rôle | Version |
| :--- | :--- | :--- |
| **Node.js** | Environnement d'exécution JavaScript côté serveur | `>= 18.x` |
| **Express** | Framework web HTTP rapide et minimaliste | `^5.2.1` |
| **Mongoose** | ODM (Object Data Modeling) pour MongoDB | `^9.9.1` |
| **JSONWebToken (JWT)** | Création et vérification de jetons de session signés | `^9.0.3` |
| **Bcrypt** | Hachage cryptographique sécurisé des mots de passe avec sel | `^6.0.0` |
| **Nodemailer** | Client SMTP pour l'envoi d'emails transactionnels | `^6.9.16` |
| **Multer** | Gestion des requêtes HTTP multipart/form-data (fichiers) | `^2.2.0` |
| **Cloudinary** | SDK d'hébergement et gestion d'actifs médias dans le cloud | `^2.10.0` |
| **CORS** | Gestion des en-têtes Cross-Origin Resource Sharing | `^2.8.6` |
| **Cookie-Parser** | Analyse et parsing des cookies HTTP signés | `^1.4.7` |
| **Dotenv** | Chargement des variables d'environnement depuis le fichier `.env` | `^17.4.2` |

---

### Cycle de Vie d'une Requête (Pipeline Express)

```mermaid
flowchart TD
    ClientReq["Requête HTTP Entrante"] --> CORS["Middleware CORS<br/>(Origines autorisées : propreteclarenza.ca, Vercel, localhost)"]
    CORS --> BodyParsers["Body Parsers :<br/>express.json(), express.urlencoded(), cookieParser()"]
    BodyParsers --> DBGuard["Serverless DB Connection Guard<br/>(Réutilisation du cache mongoose)"]
    
    DBGuard --> RouteCheck{"Type de Route"}
    
    RouteCheck -->|"Publique<br/>(/api/services, /api/demandes, /api/contacts, /api/auth/login)"| PublicCtrl["Contrôleur Public"]
    RouteCheck -->|"Protégée<br/>(/api/dashboard, /api/services/admin, ...)"| ProtectMW["Middleware protect (auth.js)"]
    
    ProtectMW --> TokenValid{"JWT Valide ?"}
    TokenValid -->|"Non"| Return401["Erreur 401 : Non autorisé"]
    TokenValid -->|"Oui"| AdminLookup["Recherche Admin en DB (sans mot de passe)"]
    AdminLookup --> AdminFound{"Admin Trouvé ?"}
    AdminFound -->|"Non"| Return401Admin["Erreur 401 : Admin introuvable"]
    AdminFound -->|"Oui"| InjectAdmin["req.admin injecté"] --> ProtectedCtrl["Contrôleur Privé"]
    
    PublicCtrl --> SuccessResp["Réponse JSON (200 / 201)"]
    ProtectedCtrl --> SuccessResp
    
    PublicCtrl -.->|"Exception levée"| ErrorHandler["errorHandler.js (500)"]
    ProtectedCtrl -.->|"Exception levée"| ErrorHandler
```

---

### Schéma Relationnel & Modèles Mongoose (ERD)

```mermaid
erDiagram
    ADMIN {
        ObjectId _id PK
        String nom
        String email UK
        String motDePasse "Haché avec bcrypt (10 rounds)"
        Date createdAt
        Date updatedAt
    }

    DEMANDE {
        ObjectId _id PK
        String nom
        String email
        String telephone
        String typeService "Résidentiel, Commercial, Fin de Chantier..."
        String description
        String statut "'nouvelle' | 'traitée'"
        String reponse "Réponse envoyée par l'admin"
        Date dateReponse "Date d'expédition de l'email"
        Date createdAt
        Date updatedAt
    }

    CONTACT {
        ObjectId _id PK
        String nom
        String email
        String message
        Boolean lu "Statut de lecture (défaut: false)"
        Date createdAt
        Date updatedAt
    }

    SERVICE {
        ObjectId _id PK
        String titre
        String description
        String descriptionDetaillee
        String icone "Nom d'icône React (ex: FaHome)"
        String image "URL d'illustration"
        String categorie "Résidentiel, Commercial, Chantier"
        Number ordre "Index de tri d'affichage"
        Boolean actif "Visibilité sur le site public"
        Date createdAt
        Date updatedAt
    }
```

#### Détails des Indexes Optimisés :
- **Demande** : Index composé `{ statut: 1, createdAt: -1 }` pour filtrer instantanément les devis nouveaux/traités, et index `{ createdAt: -1 }`.
- **Contact** : Index composé `{ lu: 1, createdAt: -1 }` pour les requêtes de messages non lus.
- **Service** : Index composé `{ actif: 1, ordre: 1 }` pour un affichage ordonné sur la vitrine.
- **Admin** : Index unique `{ email: 1 }` évitant les doublons de comptes.

---

### Gestion Serverless de la Connexion MongoDB

Dans un environnement serverless comme Vercel, chaque exécution de fonction peut instancier un nouveau conteneur. Pour éviter d'épuiser le pool de connexions de MongoDB Atlas, `server/config/db.js` implémente un système de **cache global** :

```javascript
// Extrait de server/config/db.js
let cached = global.mongoose;

if (!cached) {
  cached = global.mongoose = { conn: null, promise: null };
}

const connectDB = async () => {
  if (cached.conn && mongoose.connection.readyState === 1) {
    return cached.conn; // Réutilisation instantanée de la connexion existante
  }
  // Création d'une nouvelle promesse uniquement si aucune connexion n'est en cours
  if (!cached.promise) {
    cached.promise = mongoose.connect(process.env.MONGO_URI, {
      serverSelectionTimeoutMS: 15000,
    });
  }
  cached.conn = await cached.promise;
  return cached.conn;
};
```

---

### Système d'Envoi d'Emails (Nodemailer)

Le module `server/config/email.js` utilise un **singleton de transport SMTP** qui réutilise la même instance de transport pour toutes les notifications.

Trois flux d'emails principaux sont gérés :
1. **Email d'accusé de réception automatique au client** lors de la création d'une demande de devis.
2. **Email de réponse officielle au devis**, envoyé directement depuis le tableau de bord avec gabarit HTML violet/or stylisé.
3. **Email de réponse à un message de contact**, avec historique du message d'origine inséré en citation.

---

### Système d'Upload Cloud (Multer & Cloudinary)

Le middleware `server/middleware/uploadCV.js` permet la réception sécurisée de candidatures et documents :
- **Stockage en mémoire vive** (`multer.memoryStorage()`) : Aucun fichier n'est écrit sur le disque éphémère du serveur.
- **Filtrage MIME strict** : Seuls les formats PDF, DOC et DOCX sont acceptés (taille maximale de 5 Mo).
- **Stream direct vers Cloudinary** : Le buffer binaire est diffusé directement via l'API Cloudinary dans le dossier `clarenza/candidatures`.

---

## 5. Diagrammes de Séquence des Flux Métier

### Flux 1 : Soumission et Traitement d'un Devis

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client Public
    participant Front as Frontend (Devis.jsx)
    participant API as API Express (/api/demandes)
    participant DB as MongoDB Atlas
    participant Mail as Service Email (SMTP)
    actor Admin as Administrateur

    Client->>Front: Renseigne surface, service, coordonnées et clique "Envoyer"
    Front->>API: POST /api/demandes { nom, email, telephone, typeService, description }
    API->>DB: Demande.create({ statut: 'nouvelle', ... })
    DB-->>API: Demande enregistrée (_id: ...)
    API->>Mail: sendEmail(Accusé de réception client)
    API-->>Front: 201 Created { message, demande }
    Front-->>Client: Notification Toast succès + résumé à l'écran

    Note over Admin,API: Traitement ultérieur dans l'espace Admin
    Admin->>Front: Ouvre la modale de réponse d'un devis
    Front->>API: PUT /api/demandes/:id/reply { reponse: "Bonjour..." }
    API->>DB: Demande.findById(id)
    API->>Mail: sendEmail(Devis personnalisé avec gabarit HTML)
    API->>DB: demande.statut = 'traitée', demande.dateReponse = now()
    DB-->>API: Document mis à jour
    API-->>Front: 200 OK { message: "Réponse envoyée", demande }
    Front-->>Admin: Confirmation Toast + statut mis à jour en vert
```

---

### Flux 2 : Authentification Admin et Accès Sécurisé

```mermaid
sequenceDiagram
    autonumber
    actor Admin as M. Aldemiro (Admin)
    participant UI as Login.jsx (/pclarenzaadmin)
    participant AuthCtrl as authController.js
    participant Model as Admin.js (Bcrypt)
    participant Storage as localStorage (Navigateur)
    participant Dash as AdminDashboard.jsx

    Admin->>UI: Saisit email et mot de passe
    UI->>AuthCtrl: POST /api/auth/login { email, motDePasse }
    AuthCtrl->>Model: Admin.findOne({ email })
    Model-->>AuthCtrl: Données admin (mot de passe haché)
    AuthCtrl->>Model: admin.matchPassword(motDePasse)
    alt Mot de passe incorrect
        AuthCtrl-->>UI: 401 Unauthorized "Email ou mot de passe incorrect"
        UI-->>Admin: Toast d'erreur rouge
    else Mot de passe correct
        AuthCtrl->>AuthCtrl: generateToken(admin._id) (Validité 30j)
        AuthCtrl-->>UI: 200 OK { token, nom, email }
        UI->>Storage: setItem("clarenza_token", token)
        UI->>Dash: navigate("/admindash")
        Dash->>AuthCtrl: GET /api/dashboard/stats (Header Bearer Token)
        AuthCtrl-->>Dash: 200 OK (Statistiques agrégées)
        Dash-->>Admin: Affichage du tableau de bord complet
    end
```

---

### Flux 3 : Réception et Réponse à un Message de Contact

```mermaid
sequenceDiagram
    autonumber
    actor Visiteur as Visiteur
    participant ContactPage as Contact.jsx
    participant API as API Express (/api/contacts)
    participant DB as MongoDB Atlas
    actor Admin as Administrateur

    Visiteur->>ContactPage: Envoie un message via le formulaire
    ContactPage->>API: POST /api/contacts { nom, email, message }
    API->>DB: Contact.create({ lu: false, ... })
    DB-->>API: Message enregistré
    API-->>ContactPage: 201 Created
    ContactPage-->>Visiteur: Toast "Message envoyé avec succès"

    Note over Admin,DB: Consultation et réponse par l'administrateur
    Admin->>API: GET /api/contacts?lu=false
    API->>DB: Contact.find({ lu: false })
    DB-->>API: Liste des messages non lus
    API-->>Admin: Affichage dans l'onglet "Messages"
    Admin->>API: POST /api/contacts/:id/reply { reponse: "Bonjour..." }
    API->>DB: Contact.findById(id)
    API->>API: sendEmail({ to: contact.email, html: ... })
    API->>DB: contact.lu = true
    DB-->>API: Sauvegardé
    API-->>Admin: 200 OK { message: "Réponse envoyée" }
```

---

## 6. Spécification Complète des API REST

Toutes les routes de l'API sont préfixées par `/api`.

### 🔐 Module Authentification (`/api/auth`)

| Méthode | Route | Accès | Description | Corps de Requête |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Public | Authentifie un administrateur et retourne le token JWT | `{ "email": "...", "motDePasse": "..." }` |
| `GET` | `/api/auth/verify` | Public | Vérifie la validité du token actif sans lever d'erreur | Aucun (Token dans Header ou Cookie) |
| `POST` | `/api/auth/setup` | Public | Initialisation du premier compte admin (bloqué si un compte existe déjà) | `{ "nom": "...", "email": "...", "motDePasse": "..." }` |
| `POST` | `/api/auth/logout` | Privé | Déconnexion et purge du cookie de session | Aucun |
| `GET` | `/api/auth/me` | Privé | Retourne le profil de l'administrateur connecté | Aucun |
| `PUT` | `/api/auth/profile` | Privé | Modifie le nom, email ou mot de passe de l'administrateur | `{ "nom": "...", "email": "...", "ancienMotDePasse": "...", "nouveauMotDePasse": "..." }` |

---

### 📋 Module Demandes de Devis (`/api/demandes`)

| Méthode | Route | Accès | Description | Paramètres / Corps |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/demandes` | Public | Enregistre une nouvelle demande de devis et envoie l'accusé de réception | `{ "nom": "...", "email": "...", "telephone": "...", "typeService": "...", "description": "..." }` |
| `GET` | `/api/demandes` | Privé | Récupère les demandes avec filtres optionnels | Query: `?statut=nouvelle&search=alice` |
| `GET` | `/api/demandes/:id` | Privé | Récupère le détail complet d'une demande | Param: `id` |
| `PUT` | `/api/demandes/:id/reply` | Privé | Envoie un email de réponse au client et passe le statut à `traitée` | `{ "reponse": "Texte de la réponse..." }` |
| `PATCH`| `/api/demandes/:id/status`| Privé | Met à jour manuellement le statut | `{ "statut": "traitée" }` |
| `DELETE`| `/api/demandes/:id` | Privé | Supprime définitivement une demande | Param: `id` |

---

### ✉️ Module Messages de Contact (`/api/contacts`)

| Méthode | Route | Accès | Description | Paramètres / Corps |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/contacts` | Public | Envoie un nouveau message de contact depuis le site | `{ "nom": "...", "email": "...", "message": "..." }` |
| `GET` | `/api/contacts` | Privé | Liste tous les messages avec filtres | Query: `?lu=false&search=dupont` |
| `GET` | `/api/contacts/:id` | Privé | Récupère un message individuel | Param: `id` |
| `PATCH`| `/api/contacts/:id/read` | Privé | Inverse ou définit le statut de lecture (`lu`) | `{ "lu": true }` (optionnel) |
| `POST` | `/api/contacts/:id/reply`| Privé | Répond au contact par email et marque le message comme lu | `{ "reponse": "Texte..." }` |
| `DELETE`| `/api/contacts/:id` | Privé | Supprime un message | Param: `id` |

---

### 🧹 Module Catalogue de Services (`/api/services`)

| Méthode | Route | Accès | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/services` | Public | Liste tous les services actifs, triés par champ `ordre` |
| `GET` | `/api/services/admin/all` | Privé | Liste tous les services (actifs et inactifs) pour l'admin |
| `GET` | `/api/services/:id` | Public | Récupère un service par son identifiant unique |
| `POST` | `/api/services` | Privé | Crée un nouveau service |
| `PUT` | `/api/services/:id` | Privé | Met à jour un service existant |
| `DELETE`| `/api/services/:id` | Privé | Supprime un service |

---

### 📊 Module Tableau de Bord (`/api/dashboard`)

| Méthode | Route | Accès | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/dashboard/stats` | Privé | Agrège en une seule requête parallèle : totaux des devis (total, nouveaux, traités), messages (total, non lus), nombre de services et les 5 derniers éléments récents de chaque catégorie. |

---

## 7. Sécurité & Bonnes Pratiques

1. **Hachage Fort des Mots de Passe** : Les mots de passe administrateurs sont salés et hachés via `bcrypt` avec un coût de 10 rounds avant toute écriture en base.
2. **Tokens JWT Signés** : Signés avec une clé secrète robuste (`JWT_SECRET`) et configurés avec une expiration à 30 jours.
3. **Protection ReDoS** : La fonction d'échappement `escapeRegex` prévient les attaques par déni de service basées sur des expressions régulières malveillantes lors des recherches de devis ou de contacts.
4. **CORS Dynamique et Restreint** : Autorise strictement le nom de domaine de production (`propreteclarenza.ca`), les sous-domaines de prévisualisation Vercel et les environnements de développement locaux.
5. **Gestion Centralisée des Erreurs** : Le middleware `errorHandler.js` capture toutes les exceptions non traitées, normalise le format de réponse JSON et évite la fuite de stack traces en production.

---

## 8. Déploiement & Configuration de Production

### 1. Variables d'Environnement Requises

#### Côté Backend (`server/.env` ou Vercel Project Settings) :
```env
PORT=5000
NODE_ENV=production
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/proprete-clarenza?retryWrites=true&w=majority
JWT_SECRET=super_secret_jwt_key_clarenza_2026

# Configuration SMTP (ex: Gmail)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=propreteclarenza@gmail.com
SMTP_PASS=mot_de_passe_application_google
FROM_EMAIL="Propreté Clarenza" <propreteclarenza@gmail.com>

# URL du Client Frontend
CLIENT_URL=https://propreteclarenza.ca

# Cloudinary (optionnel pour upload CV/photos)
CLOUDINARY_CLOUD_NAME=votre_cloud_name
CLOUDINARY_API_KEY=votre_api_key
CLOUDINARY_API_SECRET=votre_api_secret
```

#### Côté Frontend (`client/.env` ou Vercel Project Settings) :
```env
VITE_API_URL=https://proprete-clarenza-back.vercel.app/api
```

---

### 2. Déploiement sur Vercel

- **Backend** : Le fichier `server/vercel.json` délègue l'exécution de toutes les requêtes HTTP vers la fonction serverless `server.js` via le runtime `@vercel/node`.
- **Frontend** : Le fichier `client/vercel.json` applique la règle de réécriture `/(.*) -> /index.html`, garantissant le bon fonctionnement du routeur HTML5 en mode SPA.
- **Initialisation** : À la première mise en route sur une base vierge, l'administrateur peut appeler `POST /api/auth/setup` pour créer l'accès initial, puis exécuter `node seedServices.js` pour charger les prestations par défaut.
