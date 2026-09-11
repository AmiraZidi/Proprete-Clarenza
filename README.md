# 🧹 Propreté Clarenza — Plateforme Web Complète (Frontend & Backend)

<div align="center">

![Propreté Clarenza Logo](client/public/Logo.jpeg)

**Plateforme web moderne de services de nettoyage et d'entretien professionnel**  
*Vitrine commerciale interactive, calculateur de devis dynamique et espace d'administration sécurisé.*

[![Frontend: React](https://img.shields.io/badge/Frontend-React%2019%20%7C%20Vite%208-61dafb.svg?style=for-the-badge&logo=react)](client/)
[![Backend: Node/Express](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express%205-68a063.svg?style=for-the-badge&logo=node.js)](server/)
[![Database: MongoDB](https://img.shields.io/badge/Database-MongoDB%20Atlas-47a248.svg?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)
[![Styling: Tailwind](https://img.shields.io/badge/Style-Tailwind%20CSS%20v4-38b2ac.svg?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![Deploy: Vercel](https://img.shields.io/badge/Deploy-Vercel%20Serverless-black.svg?style=for-the-badge&logo=vercel)](https://vercel.com/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg?style=for-the-badge)](LICENSE)

[📖 Documentation Technique Détaillée](DOCUMENTATION.md) • [💻 Guide Frontend](client/README.md) • [⚙️ Guide Backend](server/README.md)

</div>

---

## 🌟 Présentation Générale

**Propreté Clarenza** est une solution logicielle sur-mesure conçue pour une entreprise de nettoyage professionnel au Canada (Québec). Le projet est structuré sous forme de monorepo contenant :

1. **Une Application Client (Frontend)** : Interface utilisateur réactive, élégante et fluide (React 19 + Vite + Tailwind CSS v4) offrant aux visiteurs la découverte des prestations, un comparateur visuel avant/après, un estimateur interactif de tarifs, ainsi que des formulaires de contact et de devis.
2. **Une API REST & Serveur (Backend)** : Architecture Node.js / Express 5 connectée à MongoDB Atlas, capable de fonctionner soit comme un serveur traditionnel (Node), soit comme des fonctions Serverless sur Vercel, avec authentification JWT, hachage bcrypt, envoi d'emails transactionnels (Nodemailer SMTP) et gestion d'uploads (Cloudinary).

---

## 🏛️ Architecture Globale du Système

```mermaid
flowchart TB
    subgraph Users["Utilisateurs"]
        Visitor["Client Public / Visiteur"]
        Admin["Administrateur (M. Aldemiro)"]
    end

    subgraph Frontend["Frontend SPA (React 19 + Vite 8)"]
        UI["Pages Publiques<br/>(Accueil, Services, Devis, Contact)"]
        AdminUI["Espace Admin Protégé<br/>(/pclarenzaadmin & /admindash)"]
        AxiosClient["Client Axios & Intercepteurs JWT"]
    end

    subgraph Backend["API REST (Node.js / Express 5 - Vercel Serverless)"]
        Router["Routeur Express & CORS Guard"]
        AuthMW["Middleware JWT Protect"]
        DBCache["Gestionnaire de Connexion DB Cachée"]
        Controllers["Contrôleurs Métier<br/>(Demandes, Contacts, Services, Dashboard)"]
    end

    subgraph Services["Services Externes & Persistance"]
        Atlas[("MongoDB Atlas (Cloud)")]
        SMTP["Serveur SMTP (Gmail / TLS)"]
        Cloudinary["Stockage Fichiers Cloudinary"]
    end

    Visitor -->|"Navigation Web"| UI
    Admin -->|"Connexion Sécurisée"| AdminUI
    UI --> AxiosClient
    AdminUI --> AxiosClient

    AxiosClient -->|"Requêtes HTTPS / JSON / Bearer Token"| Router
    Router --> DBCache
    Router --> AuthMW
    AuthMW --> Controllers
    DBCache --> Atlas
    Controllers -->|"Lecture / Écriture"| Atlas
    Controllers -->|"Notifications & Devis"| SMTP
    Controllers -->|"Upload Pièces Jointes"| Cloudinary
```

---

## ✨ Fonctionnalités Clés

### 🌐 Espace Public & Vitrine Commerciale
- **Catalogue Dynamique de Services** : Consultation des services de nettoyage résidentiel, commercial et fin de chantier avec filtrage interactif par catégorie et fiches détaillées en fenêtre modale.
- **Calculateur de Devis en Temps Réel (`QuoteEstimator`)** : Estimation tarifaire instantanée basée sur la superficie (en pi² ou m²), le type d'intervention et la fréquence. L'estimation s'injecte directement dans le formulaire de devis.
- **Comparateur Visuel Avant / Après (`BeforeAfterSlider`)** : Curseur interactif permettant d'apprécier la qualité du nettoyage réalisé.
- **Formulaires Réactifs** : Demandes de devis détaillées et formulaires de contact directs avec accusé de réception automatique par courriel.
- **Widget de Contact Flottant (`FloatingContact`)** : Accès rapide en un clic par téléphone ou message rapide sur toutes les pages.

### 🛡️ Espace d'Administration Sécurisé
- **Authentification Sécurisée** : Connexion via mot de passe haché (bcrypt 10 rounds) et distribution de jeton JWT d'une validité de 30 jours.
- **Garde de Route Asynchrone (`ProtectedAdminRoute`)** : Vérification en temps réel de la validité du jeton auprès de `/api/auth/verify`.
- **Tableau de Bord KPI (`AdminDashboard`)** : Statistiques agrégées en temps réel (total devis, nouveaux devis, devis traités, messages non lus, nombre de services).
- **Traitement Intégré des Devis** : Recherche textuelle, filtrage par statut, modale de rédaction de devis avec envoi direct de l'email au client et passage automatique de la demande au statut "traitée".
- **Boîte de Réception des Messages** : Consultation des contacts, bascule lu/non lu, et réponse personnalisée par email avec historique du message d'origine.

---

## 🗂️ Structure du Monorepo

```
proprete-clarenza/
├── client/                     # Application Frontend (React 19, Vite, Tailwind v4)
│   ├── public/                 # Assets statiques, logo officiel, robots.txt, sitemap
│   ├── src/
│   │   ├── assets/             # Photographies et illustrations
│   │   ├── components/         # Navbar, Footer, QuoteEstimator, BeforeAfterSlider...
│   │   ├── pages/              # Accueil, Services, Devis, Contact, Login, AdminDashboard
│   │   ├── services/           # Client API Axios avec intercepteurs
│   │   ├── App.jsx             # Routage et garde d'accès
│   │   └── main.jsx            # Montage React
│   ├── package.json            # Dépendances du frontend
│   ├── vite.config.js          # Configuration Vite
│   ├── vercel.json             # Configuration SPA Vercel
│   └── README.md               # Guide dédié du frontend
├── server/                     # API Backend (Node.js, Express 5, MongoDB)
│   ├── config/                 # Connexions MongoDB (cache serverless), Nodemailer, Cloudinary
│   ├── controllers/            # Logique métier (Auth, Demande, Contact, Service, Dashboard)
│   ├── middleware/             # Authentification JWT, gestionnaire d'erreurs, upload Multer
│   ├── models/                 # Schémas Mongoose (Admin, Demande, Contact, Service)
│   ├── routes/                 # Définition des endpoints REST (/api/*)
│   ├── seedServices.js         # Script d'injection des données de services initiales
│   ├── server.js               # Entrée Express et configuration CORS
│   ├── package.json            # Dépendances du backend
│   ├── vercel.json             # Configuration Serverless Vercel
│   ├── .env.example            # Gabarit des variables d'environnement
│   └── README.md               # Guide dédié du backend
├── DOCUMENTATION.md            # Documentation technique complète avec diagrammes détaillés
└── README.md                   # Ce document (Vue d'ensemble)
```

---

## 💻 Technologies & Stack Logicielle

| Couche | Outils & Bibliothèques |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4 (`@tailwindcss/vite`), React Router v7, Framer Motion, React Icons, React Hot Toast, Axios |
| **Backend** | Node.js, Express 5, Mongoose 9, JWT (`jsonwebtoken`), Bcrypt 6, Nodemailer 6, Multer 2, Cloudinary 2, Cookie-Parser, CORS |
| **Base de Données** | MongoDB Atlas (Cluster Cloud avec index optimisés) |
| **Hébergement & Infra** | Vercel (Frontend SPA + Backend Serverless `@vercel/node`), Gmail SMTP |

---

## 🚀 Démarrage Rapide en Local

### 1. Cloner le Répertoire
```bash
git clone https://github.com/<votre-organisation>/proprete-clarenza.git
cd proprete-clarenza
```

### 2. Configurer et Lancer le Backend
Dans un premier terminal :
```bash
cd server
npm install
cp .env.example .env
```
Renseignez les variables dans `server/.env` :
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/proprete-clarenza
JWT_SECRET=cle_secrete_de_developpement_2026
CLIENT_URL=http://localhost:5173

# Configuration SMTP (optionnel pour tests locaux)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=votre-email@gmail.com
SMTP_PASS=votre-mot-de-passe-d-application
FROM_EMAIL="Propreté Clarenza" <no-reply@propreteclarenza.ca>
```
Lancez l'API :
```bash
npm run dev
# L'API s'exécute sur http://localhost:5000
```

### 3. Configurer et Lancer le Frontend
Dans un second terminal :
```bash
cd client
npm install
```
Créez le fichier `client/.env` :
```env
VITE_API_URL=http://localhost:5000/api
```
Lancez l'interface utilisateur :
```bash
npm run dev
# L'application est disponible sur http://localhost:5173
```

---

## 📡 Aperçu des Endpoints REST

| Domaine | Méthode | URL | Accès | Utilité |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/auth/login` | Public | Authentification de l'administrateur |
| **Auth** | `GET` | `/api/auth/verify` | Public | Contrôle de validité du jeton de session |
| **Auth** | `POST` | `/api/auth/setup` | Public | Création du premier compte admin (bloqué si 1+ existe) |
| **Auth** | `GET` | `/api/auth/me` | 🔒 Privé | Profil de l'administrateur connecté |
| **Devis** | `POST` | `/api/demandes` | Public | Dépôt d'une demande de devis + accusé de réception |
| **Devis** | `GET` | `/api/demandes` | 🔒 Privé | Consultation et recherche des devis |
| **Devis** | `PUT` | `/api/demandes/:id/reply`| 🔒 Privé | Réponse par courriel + marquage "traitée" |
| **Contacts** | `POST` | `/api/contacts` | Public | Envoi d'un message depuis le formulaire |
| **Contacts** | `GET` | `/api/contacts` | 🔒 Privé | Consultation des messages |
| **Contacts** | `POST` | `/api/contacts/:id/reply`| 🔒 Privé | Réponse par courriel au contact |
| **Services** | `GET` | `/api/services` | Public | Liste des prestations pour le site vitrine |
| **Services** | `POST` | `/api/services` | 🔒 Privé | Création d'une nouvelle prestation |
| **Dashboard**| `GET` | `/api/dashboard/stats` | 🔒 Privé | Agrégation des métriques en temps réel |

---

## 🚀 Guide de Déploiement en Production (Vercel)

1. **Base de Données** : Créez un cluster gratuit ou dédié sur [MongoDB Atlas](https://www.mongodb.com/cloud/atlas). Autorisez l'accès depuis toutes les adresses IP (`0.0.0.0/0`) nécessaires pour Vercel.
2. **Déploiement Backend (Vercel)** :
   - Importez le dossier `server/`.
   - Définissez les variables d'environnement dans le projet Vercel (`MONGO_URI`, `JWT_SECRET`, `SMTP_*`, `CLIENT_URL`).
   - L'API sera exposée sur `https://proprete-clarenza-back.vercel.app`.
3. **Déploiement Frontend (Vercel)** :
   - Importez le dossier `client/`.
   - Définissez `VITE_API_URL=https://proprete-clarenza-back.vercel.app/api`.
   - Liez votre domaine personnalisé (ex: `https://propreteclarenza.ca`).

---

## 📚 Documents Associés

- **[DOCUMENTATION.md](DOCUMENTATION.md)** : Spécifications complètes avec diagrammes de séquence, schéma relationnel Mongoose (ERD), pipeline middleware et modèle de sécurité.
- **[client/README.md](client/README.md)** : Manuel de l'application cliente React 19.
- **[server/README.md](server/README.md)** : Manuel de l'API Node.js / Express 5.

---

## 📄 Licence

Ce projet est sous licence ISC. Tous droits réservés à **Propreté Clarenza**.
