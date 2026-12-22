<div align="center">

# 🐾 Pawfect

**Connecter les propriétaires d’animaux et les pet-sitters.**

Plateforme full stack · React · TypeScript · Express · PostgreSQL · Docker

[Parcours fonctionnel](#-fonctionnalités) · [Démarrage](#-démarrer-sur-windows-powershell) · [Architecture](#-architecture) · [API](#-aperçu-de-lapi)

</div>

---

## En bref

Pawfect est un prototype de marketplace de garde d’animaux, conçu pour illustrer un parcours complet de la recherche d’un profil jusqu’à la réservation, la messagerie et l’avis final.

**Points techniques :** séparation frontend/backend, authentification par cookies HTTP-only, contrôle des droits côté API, requêtes SQL paramétrées, calcul serveur des tarifs et règles métier de réservation.

```mermaid
flowchart LR
    A[React / TypeScript] -->|API HTTP| B[Express]
    B --> C[Authentification et droits]
    B --> D[Règles de réservation]
    C --> E[(PostgreSQL)]
    D --> E
```

Le dépôt propose un environnement local et des comptes fictifs de démonstration ; il ne s’agit pas d’un service commercial en production.

## ✨ Fonctionnalités

- 🐶 Recherche de pet-sitters (ville, type d'animal, budget) ; profils et favoris locaux
- 🔐 Inscription, connexion, mots de passe hachés (`bcryptjs`) et sessions JWT en cookies HTTP-only
- 🐱 Création de profils d'animaux
- 📆 Demandes de réservation, tarifs calculés côté serveur, acceptation/refus et prévention des conflits de dates à l'acceptation
- 💬 Messagerie privée rattachée à une réservation (participation vérifiée côté serveur)
- ⭐ Avis accessibles seulement après une réservation terminée
- 📊 Tableau de bord propriétaire / pet-sitter et modification du profil pet-sitter
- 📱 Interface responsive

## 🚀 Démarrer sur Windows (PowerShell)

### Pré-requis

- **Node.js 20 ou 22** (`node --version`)
- **Git** (`git --version`)
- **Docker Desktop** (avec le moteur Docker démarré) pour PostgreSQL

Dans PowerShell, à la racine du projet :

```powershell
Copy-Item .env.example .env
# Édite .env : remplace JWT_SECRET par une longue valeur secrète aléatoire

docker compose up -d
npm.cmd install
npm.cmd run db:init
npm.cmd run db:seed
npm.cmd run dev
```

Puis ouvre **http://localhost:5173**. Conserve la fenêtre PowerShell ouverte.

**Pour voir uniquement le design sans Docker :** après `npm.cmd install`, lance `npm.cmd run dev:preview` ; la page affiche alors des **profils fictifs en mode aperçu** tant que PostgreSQL est indisponible. La connexion et les réservations exigent la base de données.

> ⚠️ La commande `npm.cmd` évite le blocage de scripts PowerShell (`npm.ps1`).
>
> Pour vérifier que PostgreSQL tourne : `docker compose ps`.

### Connexion démo

Une fois le seed exécuté :

- **Propriétaire** : `demo@pawfect.app` / `Demo123!`
- **Pet-sitter** : `lea@pawfect.app` / `Demo123!`

Comptes de démonstration **pour la machine locale uniquement**. Ne déploie jamais le jeu de données de démonstration ni ces identifiants en production.

**Parcours de test** : connecte-toi en propriétaire, sélectionne un profil, ajoute/choisis un animal, demande une réservation. Déconnecte-toi et connecte-toi avec le compte de Léa pour accepter la demande. Les deux comptes peuvent ensuite échanger des messages.

### Si le dossier GitHub existe déjà

Si tu as déjà cloné ce dépôt :

```powershell
git pull
npm.cmd install
npm.cmd run dev
```

Si `npm install` indique que `package.json` est introuvable, tu n'es pas dans le bon dossier. Vérifie avec : `Get-ChildItem`.

## 🧩 Architecture

```
pawfect/
├── apps/
│   ├── web/                  React + Vite + TypeScript
│   │   └── src/              UI, styles, client API
│   └── api/                  Node.js + Express + TypeScript
│       └── src/              Routes, auth, SQL, seed et tests
├── docs/                     Feuille de route
├── docker-compose.yml        PostgreSQL local
├── .env.example              Exemple de configuration
└── package.json              npm workspaces
```

L'application React tourne sur **5173** et appelle `/api`. Vite transmet les requêtes au serveur Express sur **4000**, qui communique avec PostgreSQL sur **5433** (port local). Toutes les requêtes SQL utilisent des paramètres ; les autorisations d'accès sont vérifiées côté API.

## 📡 Aperçu de l'API

| Méthode | Route | Usage |
|---|---|---|
| POST | `/api/auth/register` | Inscription |
| POST | `/api/auth/login` | Connexion |
| GET | `/api/auth/me` | Session en cours |
| GET | `/api/sitters` | Recherche de pet-sitters |
| GET | `/api/sitters/:id` | Profil et avis |
| GET/POST | `/api/pets` | Animaux du propriétaire |
| GET/POST | `/api/bookings` | Réservations |
| PATCH | `/api/bookings/:id/status` | Gérer une réservation |
| GET/POST | `/api/bookings/:id/messages` | Conversation |
| POST | `/api/bookings/:id/review` | Avis après une garde |
| PATCH | `/api/sitter/profile` | Édition du profil |

## 🧪 Commandes utiles

```powershell
npm.cmd run build     # Compile le frontend et le backend
npm.cmd run test -w @pawfect/api
npm.cmd run db:seed   # Ré-exécutable, ne duplique pas les profils

docker compose down   # Arrête PostgreSQL, conserve les données
```

## 🔒 À savoir

Projet pédagogique, pas un service de garde réel : pas de paiement, pas de contrôle d'identité, pas de géolocalisation ni de vérification des pet-sitters. Avant une mise en production, ajouter une protection CSRF dédiée, le HTTPS, un processus de vérification, une politique de confidentialité, des confirmations email, du monitoring et davantage de tests.

Ne commite jamais le fichier `.env` ni les vrais mots de passe.

## 🗺️ Suite du projet

Voir [docs/ROADMAP.md](docs/ROADMAP.md).

---

**Portfolio technique · [Chaimae Baraki / ZulemaX](https://github.com/ZulemaX)**
